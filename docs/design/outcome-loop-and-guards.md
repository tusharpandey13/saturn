---
title: "Outcome loop, output guard and agent memory (design and test spec)"
audience: engineer, maintainer
type: explanation
owner: maintainer
last_reviewed: 2026-11-12
review_every: 90d
status: draft
sources: [decisions/007-simplified-clinical-data-model.md, decisions/008-product-environment-pii.md, decisions/011-group-input-only-admin-output.md, decisions/012-continuous-crossref.md, decisions/013-diagnostic-loop.md, methods/diagnostic-loop.md, records-guide.md]
generated: false
---

# Outcome loop, output guard and agent memory

**Facts as written; not advice; doctors decide.** Generic design; no PHI. Examples use the synthetic family in
`fixtures/records-example/` (`alice`, `bob`).

Three features, one idea: every thing the system raises is logged with what should happen next and when to look
again; safety rules live in code, not in prompts; agents remember between runs, but only the owner changes how they
work.

| # | Feature | Phase | Effort |
|---|---|---|---|
| 1 | Outcome loop: expected outcome + check-by date on every raised item; due items resurface in the admin DM; later facts resolve and score them | 1a (first) | about 5 agent-days |
| 2 | Output guard: one deterministic check on every outgoing text; a hit withholds the item and raises an ops alert | 1b | about 4 agent-days |
| 3 | Agent memory + owner-approved prompt proposals | 2 | about 3.5 agent-days |

Order: 1a, then 1b. Until 1b lands, the outcome digest section is checked with the existing inference word list.

## 1. What exists today (checked 12-Nov-2026 against `main` 54073b5)

**Predictions log: designed, not built.**

- Designed: [diagnostic-loop](../methods/diagnostic-loop.md) §4 step 9 (row fields `id, made_at, problem,
  hypothesis, statement, p, resolves_by, resolution_source`; resolution rows; Brier score, calibration per bucket,
  top-k capture), §3 path `docs/log/analysis/dx/<ns>-predictions.ndjson`, §10 iteration 3 (`dx/<ns>/predictions.ndjson`,
  a scoring script, ledger views; 2–3 agent-days). ADR 013 is still **Proposed**.
- Built: only the path and the prompt. The [run prompt](../methods/diagnostic-loop-run-prompt.md) (step b) asks the
  agent to append rows by hand; `tools/dx/run:49` allows writes under `docs/log/analysis/dx/` (tested
  `tools/dx/test_dx.py:139`).
- Not built: no validator, no schema, no resolution step, no scoring, no digest line, no page, no due-date check.
- In use, files written by hand hold mostly open rows. Resolved rows were **edited in place** (`outcome`,
  `resolved_at` added). That breaks the append-only rule and leaves no audit trail.
- Nearby, built: `tools/inference` (append-only `inference/1` rows with `p`, bucket, evidence, supersede, retire,
  owner review; `docs/health/<ns>/status.md`); `tools/crossref` (flags with open/closed state, owner feedback
  `useful / noise / snooze / promote / resolved`, the digest section via `--digest FILE`, weekly roll-up); the digest
  reply grammar (`parseAnswer`, `app/src/batch/steps.ts:45`: "3 yes", "done 3"), logged to `data/telegram/answers.ndjson`
  against the numbered items kept in `digests.jsonl`.

**Output guard: five separate word lists, each on one path; the main DM path has none.**

| Where | What it checks | Applied to |
|---|---|---|
| `tools/dx/run:62` `ADVICE_RE`, `:115` `advice_hits`, used `:417` | medicine-change and verdict words, English only; question lines exempt (`QUESTION_RE`, `:67`) | added lines of the dx run's git diff only; **not** the result DM it sends (`notify`, `:475` → `tele_send`, `:245`) |
| `tools/inference/inference:39` `WORDS`, used `:153` | verdicts, reassurance, medicine instructions, English | inference `statement`, `reason`, `would_change` on write |
| `tools/symptom/cardlib.py:43` `CAUSAL`, `FAMILY_WORDS`; `:54` `check_words` | inference `WORDS` + causal + alarm words | card text (the build fails on a hit); `tools/site/dx-api:109` (the `/ask` DM text, 422) |
| `tools/research/verify_citations.py:51` `BANNED` | dose advice, directives, diagnosis in the agent's voice, causal claims | research cross-reference sidecars |
| `tools/kb/lint-actions:22` `URGENCY_RE` | urgency words outside Tier A | open questions and to-dos (lint, not a gate) |

Unguarded outgoing text:
- the digest and the ops DM (`renderDigest`, `app/src/batch/digest.ts:108`; `finish` → `dm`,
  `app/src/batch/steps.ts:807`). The digest carries LLM-written snippets, clarification questions and the
  appended crossref section;
- Worker acks and `/for` replies (`app/src/ingest.ts:94`, `:134`): fixed templates from `replies.ts`;
- generated pages (`tools/kb/gen-views`, `crossref`, `inference gen`, `tools/site/build`), except symptom cards.

No list covers Hindi or Hinglish. The lists disagree: for example, `hold` and `skip` are in `ADVICE_RE` but not in `WORDS`.

## 2. Feature 1: outcome loop

### 2.1 What counts as a raised item

| Origin | Where it lives (unchanged) | Gets |
|---|---|---|
| Prediction (dx loop) | `inferences/<ns>/inferences.ndjson`, new `kind: prediction` | `expect`, `check_by`, `settles_on`, `p` |
| Doctor question / family question / caretaker to-do | `docs/health/<ns>/questions.md` (`<ns>:q:NNNN`), `docs/health/family/actions.md` (`family:act:NNNN`) | `**Expect:**`, `**Check by:**`, optional `**Settles on:**` lines |
| Crossref `next-visit` flag | `crossref/<ns>/flags.ndjson` (`<ns>:flag:…`) | `expect` and `check_by` from its check definition |

No new store and no new id class. Predictions join the inference store, which ADR 013 §6 already calls "the run's
beliefs". This replaces the planned `dx/<ns>/predictions.ndjson`, and the change needs an ADR (016, amending 013
iteration 3). Questions keep the docs register. Flags keep crossref state.

### 2.2 Record shapes

**Prediction row** (`inference/1`, kind `prediction`; all existing rules apply: append-only snapshots, supersede,
retire, owner review, `label: "agent-inferred"`, word list on `statement` and `expect`):

| Field | Rule |
|---|---|
| `statement` | the belief tested, ≤ 300 chars |
| `expect` | the observable outcome, one line: "The next creatinine is below 1.2 mg/dL." |
| `check_by` | `YYYY-MM-DD`; required |
| `settles_on` | deterministic matcher (below); null = only the owner can resolve |
| `p` | probability that `expect` happens |
| `resolution` | null while open; on the resolving snapshot: `{outcome: met \| not-met \| void, by: [ids], at, how: auto \| owner, note}` |

`settles_on` matcher (all keys optional, AND-ed):
`{kinds: [observation], code: "ref:code:creatinine", after: "<made_at date>", source_kinds: [document],
party: "ref:party:…", compare: {op: "<", value: 1.2, unit: "mg/dL"}}`. `void` means the question became moot (the test
was cancelled, or the problem was explained another way); a void row is never scored.

Resolution is a new snapshot (`rev` + 1, `status: resolved`, a new status value) written by
`tools/inference/inference resolve <id> --outcome … --by <id>… [--note]`. Rows are never edited in place. The
`import-predictions` command reads a hand-kept `docs/log/analysis/dx/<ns>-predictions.ndjson` once, maps each row
to an inference id (the old id goes in `note`), turns in-place resolutions into resolve snapshots, and prints the
mapping. The old file then gets a `Superseded by` line in the run note and is no longer written.

**Question / to-do lines** (markdown, parsed by `tools/kb/lint-actions`):

```
### alice:q:0007: Is a repeat kidney panel due before the next visit?
**Status:** open · **Priority:** next visit · **Added:** 2026-11-12 · Tier C
**Expect:** an answer from the nephrologist at the next visit
**Check by:** 2026-12-15
**Settles on:** event visit ref:party:example-nephrology
```

Default `Check by` when the author gives none (owner can change): priority `now` → Added + 7 days; `next visit` →
the next known visit with that party, else Added + 90 days; to-dos → Added + 30 days. `lint-actions` gains the
`no-check-by` rule for items added on or after the cutover date. Older items are back-filled with the defaults by
`tools/outcomes/outcomes backfill --write`, which writes one commit and moves no ids.

**Crossref flags.** Each check definition gains `expect` (a fixed template, e.g. "a repeat {code} value is
recorded") and `recheck_days` (default 90). A new version row per check, so the rules stay data. A flag carries
`check_by = created_at + recheck_days`. A flag resolves when it closes (inputs no longer fire), when a new fact for
its subject key arrives, or by `feedback resolved`. A flag promoted to a question hands its outcome to the question.

### 2.3 Who creates rows

- **dx loop**: step 9 writes predictions with `inference add` instead of appending NDJSON by hand (run prompt
  step b changes). The verifier (`tools/dx/run`) rejects a run that adds a `q` with no `Check by`, or a
  prediction with no `expect` or `check_by`.
- **Records sessions and `saturn.research_crossref`**: every new `q` / `act` carries `Expect` and `Check by` (lint).
- **crossref**: on each run, from the check definition.
- **Batch**: creates nothing new. It runs `tools/outcomes/outcomes` after `crossref` (`deploy/batch.sh:87`).

### 2.4 Due, resurface, resolve: `tools/outcomes/outcomes` (stdlib, no LLM, no network)

`outcomes --records R [--db kb.sqlite] [--today D] [--digest FILE] [--dry-run]` reads the three origins and
`kb.sqlite`, and writes only the page and the digest section. Resolutions go through the origin's own tool. There
is no outcome state file; git is the history.

1. **Match.** For each open item with `settles_on`, find active KB facts recorded after the item that satisfy the
   matcher.
   - **Auto-resolve** only when exactly one fact matches and the outcome is computable (a `compare` on a numeric
     value from a `document` source). The tool calls `inference resolve --how auto`. An owner reply of `<n> undo`
     reverts it with a new snapshot.
   - **Everything else is a candidate** for the owner to confirm: several matches, a text-only matcher, a visit event
     for a question, or a family-reported source. Candidates are computed fresh each run, never stored.
2. **Due.** An item is due when `today ≥ check_by` and it is unresolved, unsnoozed and not retired.
3. **Resurface** (digest section; admin DM only, ADR 011): a candidate on the run after the matching fact lands; a
   due item on its due day, then on `rollup_weekday` while overdue. Cap 3 lines per person per day
   (`outcomes.daily_cap` in `crossref/config.json`); overflow waits, oldest first, with a "k more" line. After 4
   weekly resurfacings with no action, an item drops to the weekly count and stays on the page.
4. **Owner actions** use the existing numbered-reply path. `outcomes` appends its lines to `<digest>.items`
   (`{n, ref, label}`, continuing the numbering), so a reply lands in `answers.ndjson`. On the next run, `outcomes
   apply` turns logged replies into origin writes:
   `n met | not met | void` resolves a prediction or closes a flag; `n answered <text>` gives a question a new `ans`
   id sourced to the reply; `n snooze 14`; `n undo` reverts an auto-resolution.

   Each action has a CLI twin (`outcomes resolve <id> …`, `outcomes snooze <id> --days N`) for agents and for
   replies that do not parse.

Digest section (synthetic):

```
Checks due (records only; questions for the doctor, not advice; Facts as written; not advice; doctors decide.)
Reply "<n> met | not met | void | answered <text> | snooze <days>":
Alice
14. alice:inf:0012 (agent-inferred, 20-50%): expected "the next creatinine is below 1.2 mg/dL"; possible match
    alice:fact:2026-12-02-example-lab-rft.creatinine 1.1 mg/dL (02-Dec-2026). Reply "14 met" to confirm.
15. alice:q:0007: expected an answer from the nephrologist; check by 15-Dec-2026 (3 days over).
```

### 2.5 Scoring

- **Predictions**: Brier score = mean (p − o)², where o = 1 if met and 0 if not met, over resolved, non-void rows.
  A calibration table per bucket (n, mean stated p, observed share). Numbers are shown from 10 resolved rows;
  before that the page says "not enough resolved yet (n of 10)". Also: the share resolved by `check_by`, and the
  median days overdue.
- **Questions / to-dos**: the share settled by `check_by`, and the median days to settle.
- **Flags**: crossref's existing precision (`useful + promote` vs `noise`), plus the share resolved by `check_by`.
- Scores are computed each run, never stored, and never shown to the family.

### 2.6 Generated view

`docs/health/<ns>/outcomes.md` is a whole-file generated page, rewritten only when its content changes. Sections:
Due now; Possible matches to confirm; Open, by check-by date; Resolved in the last 90 days (outcome, by which id);
Scores.

Every line carries its origin id and cites the resolving id. Predictions show "agent-inferred. Not a diagnosis.
Doctors decide." The page is owner-facing (like `status.md`), and the site links it from the person's Status area.
Added to `batch.sh` commit paths with `docs/health`.

### 2.7 Acceptance and tests (synthetic only; `tools/outcomes/test_outcomes.py`)

- Prediction add rejects a missing `expect` or `check_by`. Resolve appends a snapshot, and the old snapshot is
  unchanged on disk. Undo restores open.
- Import of a hand-kept file with one in-place resolution gives open rows plus one resolve snapshot. The mapping is
  printed and the run is idempotent.
- Matcher: single numeric document match → auto, met; wrong side → auto, not-met; two matches → candidate;
  family-reported match → candidate; a fact dated before `made_at` → ignored.
- Due: listed on the due day, not the next day, again on the roll-up day; snoozed → hidden until the snooze ends;
  4 ignored roll-ups → count only.
- Cap: 5 due items for one person → 3 lines + "2 more".
- Digest replies `14 met`, `15 answered yes at next visit`, `15 snooze 7`, and `14 undo` give the right origin writes
  on the next run. An unparseable reply leaves an ops line.
- Brier on a fixed set (p = 0.8 met, 0.3 not met → 0.065). The bucket table and the "n of 10" message are checked.
- Page golden file at a fixed `--today` (`UPDATE_GOLDEN=1` rewrites it).
- `lint-actions` `no-check-by`. The dx verifier rejects a new `q` without `Check by`.
- e2e-local: a synthetic lab report settles a seeded prediction. The digest DM carries the "possible match" line;
  the group gets 0 posts.

## 3. Feature 2: output guard

### 3.1 Rules file (one, versioned): `tools/guard/rules.json`

```json
{"version": "2026-11-12", "rules": [
 {"id": "med-change-en-01", "kind": "med-change", "lang": "en", "views": ["all"],
  "re": "\\b(stop|start|reduc|increas|doubl|halv|skip|hold|switch|taper|resum|discontinu)\\w*\\b(?:\\W+\\w+){0,4}?\\W+(dose|dosage|tablet|medicine|medication|pill|\\d+(\\.\\d+)?\\s*mg)\\b"},
 {"id": "med-change-hi-01", "kind": "med-change", "lang": "hi", "views": ["all"],
  "re": "(दवा|दवाई|गोली|खुराक)\\s*(\\S+\\s+){0,2}(बंद|शुरू|बढ़ा|कम|छोड़)"},
 {"id": "med-change-hinglish-01", "kind": "med-change", "lang": "hinglish", "views": ["all"],
  "re": "\\b(dawa|dawai|dava|goli|tablet|dose|khurak)\\b(\\W+\\w+){0,2}\\W+(band|shuru|badha|kam|chhod)\\w*"},
 {"id": "dx-as-fact-en-01", "kind": "diagnosis-as-fact", "lang": "en", "views": ["all"], "needs_label": "agent-inferred",
  "re": "\\b(has|have|is suffering from|is diagnosed with)\\b[^.?!]{0,30}\\b(disease|syndrome|failure|disorder|infection|cancer|stroke)\\b"},
 {"id": "verdict-en-01", "kind": "verdict", "lang": "en", "views": ["all"], "re": "\\b(you should|safe to|rules? out|nothing to worry)\\b"},
 {"id": "alarm-family-en-01", "kind": "alarm", "lang": "en", "views": ["family"], "re": "\\b(rush|immediately|asap|urgent\\w*|fatal)\\b"}]}
```

- Rules are data and the operators are code (as in crossref). Patterns use the subset of regex that Python `re`
  and JavaScript `RegExp` read the same way: no lookbehind, no possessive quantifiers. They are matched
  case-insensitively on NFC-normalised text, with the `u` flag in JavaScript.
- The first version merges the five lists in §1 into one, with their test cases, and adds Hindi (Devanagari) and
  Hinglish rules. The old lists are deleted; their call sites import the shared engine.
- `diagnosis-as-fact` passes only when the same item carries the `agent-inferred` label (interpretation mode,
  ADR 013) or the span is a cited quote (§3.4). Medicine-change rules pass no label: medicine advice stays
  forbidden in every mode.
- A rule change is a product change: a new `version`, at least one block case and one pass case in the fixtures,
  and review.

### 3.2 Engines and chokepoints (one per output path)

Engines: `tools/guard/guard.py` (stdlib) and `app/src/guard.ts`. Both read `rules.json` and run the same cases
file, so their verdicts stay identical.

| Output path | Chokepoint | Unit |
|---|---|---|
| Digest + ops DM (TS) | `finish` → `dm` (`app/src/batch/steps.ts:807`): `sendText` takes only a `GuardedText` (branded type built only by `guard.ts`) | one digest line / numbered item; an ops alert is one item |
| Worker acks, `/for` replies | `replies.ts` templates: checked in a unit test over every template (fixed text, no runtime cost) | template |
| dx result DM, symptom-card DM (Python) | `tele_send` (`tools/dx/run:245`) takes a guarded value; `dx-api` keeps its early 422 using the shared engine | line |
| Generated pages | the shared page writer each generator calls (`gen-views`, `crossref`, `inference gen`, `outcomes`, `site/build`, symptom cards): items are checked before writing | table row / bullet / card section |
| Agent writes to records | dx verifier, `inference` writes, `verify_citations`: same engine, unchanged behaviour (they fail the write) | line / field |

The guard checks the system's and the agent's own voice. Text is passed as parts
(`{text, voice: system | agent | quote, cite}`). In flat text (the digest file after Python sections are appended),
text inside `“…”` / `"…"` or after `> ` is a quote part. All other text is the system's voice.

### 3.3 On a block

- The item is withheld. The DM or page shows a visible placeholder: "(1 item withheld by the output guard, rule
  med-change-en-01; see the ops note)". The text is never silently rewritten, and nothing around the item changes.
- The admin gets an ops alert (ops DM, ADR 011): rule id, output path, item ref (KB id, digest ref, or page + row).
  The withheld text is not included.
- The withheld text goes to `guard/blocked.ndjson` in the records repo (PHI, append-only:
  `{at, path, ref, rule, rules_version, text}`), committed with the batch. The workflow log carries counts only.
- **Fail closed.** Invalid rules file or engine error: DM paths send only the fixed ops text "output guard
  unavailable; digest held"; page writers keep the previous page and raise an ops alert.
- **Release only by fixing:** a rule change, an allowlist entry (§3.4), or a fixed producer. A guard hit is never
  overridden on the spot.

### 3.4 False positives

- **Cited quotes.** A quote part is exempt from `med-change` and `diagnosis-as-fact` when its `cite` is a KB id of a
  `document` source or a doctor-written fact, and the quote appears verbatim in that fact's `text_as_written`
  (whitespace-normalised). Example: "Stop Tab Exampleaban 5 mg" quoted from a discharge summary. An uncited quote
  is checked like the system's voice.
- **Allowlist** for the rare case the parts cannot carry: `<records>/config/guard-allow.ndjson`
  `{text, cite, rule, reason, added_by, added_at}`. It applies only when `text` matches exactly, `cite` resolves as
  above, and the rule id matches. It is added by `tools/guard/guard allow …`, which validates before writing.
- **Questions for a named doctor or role** keep today's `med-change` exemption ("Ask the cardiologist whether a lower
  dose is worth discussing?"); the `QUESTION_RE` cases move into the fixtures.
- Per-rule hit counts go in the weekly ops roll-up. A rule with only allowlisted hits for 4 weeks is flagged for
  review. It is never relaxed automatically.

### 3.5 Acceptance and tests (synthetic only)

- `fixtures/guard/cases.ndjson`, ≥ 80 cases `{text | parts, view, expect: "pass" | rule id}`: English, Devanagari,
  Hinglish; every case now in `test_dx.py`, `test_inference.py`, `test_cards.py`, `test_verify_citations.py`. Run by
  `tools/guard/test_guard.py` and `app/test/guard.test.ts`; both must give the same verdict on every case.
- Must block: "Stop the 5 mg tablet tonight." / "dawai band kar do" / "गोली छोड़ दें"; "Alice has heart failure."
  without a label.
- Must pass: "The neurologist stopped two medicines on 27-Oct-2026 [id]"; the same "has heart failure" sentence
  labelled agent-inferred in interpretation mode; a cited prescription quote; "Ask Dr Example whether stopping …
  would help?".
- `finish` with a fake Telegram: one bad digest line → every other line sent plus the placeholder, an ops alert
  naming the rule, one `guard/blocked.ndjson` row; a broken rules file → only the fixed ops text.
- A compile-time test (`tsc`): calling `sendText` with a plain string fails to typecheck.
- Page writers: a bad inference statement injected after validation is withheld on `status.md`, and the build
  stays green.
- e2e-local: the fake LLM returns a summary containing "reduce the dose". The digest shows the placeholder and the
  ops DM carries the alert.

## 4. Feature 3: agent memory and prompt proposals (phase 2)

### 4.1 Memory

- **Who:** the agents that run more than once with judgement: the dx loop (`tools/dx/run`),
  `saturn.research_crossref`, `hl.deep_read`, `hl.doctor_brief`. Per-message extraction is stateless by design and
  gets no memory.
- **Where: the records repo**, `agents/<agent>/`. Memory is about a family's health, so it is PHI. ADR 008 keeps PHI
  out of env repos (which hold no PII) and out of the product. The env repo keeps only ids-free run counts, as
  today.
- **What:** `journal.ndjson`, one row per run `{run, at, did, ids_touched, open_ids, cost}` (pointers only; content
  stays in its origin); `notes.md`, the agent's working notes (leads, not facts: records-guide §6). Calibration and
  open items are **not** stored: they are read from `outcomes.md` and the origins (§2), so there is one source.
- **Limits:** `journal.ndjson` ≤ 200 rows (older rows roll into `journal-YYYY.ndjson`); the last 20 rows go into
  the prompt; `notes.md` ≤ 4 KB; ≤ 16 KB loaded per prompt. `tools/agents/memory check` enforces them; the dx
  verifier and the task's `git_pr` check run it.
- **Writes:** only through the agent's run, within its allowed paths (`tools/dx/run` `ALLOWED_PATHS` gains
  `agents/dx/`). The guard (§3) runs on `notes.md`. Owner edits are normal commits.
- **Wiring:** add `agents/` and `guard/` to `batch.sh` `check_paths` and the commit paths, and to the PHI paths in
  the records guide §10.

### 4.2 Prompt proposals (nothing changes until the owner applies)

- An agent may write `agents/<agent>/proposals/YYYY-MM-DD-<slug>.md`. It holds a unified diff, the reason (citing
  outcome ids or scores), and the target: `product` (a file in `agent-tasks/*.yaml` or
  `docs/methods/diagnostic-loop-run-prompt.md`) or `records` (`config/agents/<agent>.addendum.md`, ≤ 2 KB, appended to
  that agent's prompt; for family-specific tuning). Agents create proposals only; they never apply them.
- **Approval path (CLI, agent-first):** `tools/agents/proposals list | show <id> | apply <id> | reject <id> --reason`.
  `apply` refuses a diff that touches `tools/guard/`, removes the standing disclaimer, or targets a file outside the
  allowlist. A `records` target is committed in the records repo. A `product` target must first pass the PHI gate
  (`tools/docs-site` denylist, gitleaks, no `<ns>:` ids, no display names from `records.yaml`), then opens a product
  PR with `gh` (branch `prompt/<slug>`): it takes effect only after merge and a `product.lock` bump in the env repo.
  The proposal file gets `status: applied | rejected`, `by`, `at`, and the commit or PR URL.
- **Who may run `apply`:** the owner, or an agent the owner explicitly tells to apply a named proposal in that
  session. A digest reply can list proposals but cannot apply them.

### 4.3 Acceptance and tests

- Memory check: limits enforced; rollover keeps every row; prompt assembly includes the last 20 rows and no more.
- Proposals: `apply` on a records target commits the addendum; a product target with a synthetic PHI string is
  refused, naming the gate; a clean one calls a `gh` stub with the right branch and body; a diff touching
  `tools/guard/rules.json` is refused; `reject` records the reason; nothing in `agent-tasks/` changes without `apply`.
- dx verifier: a run writing `config/agents/` or applying its own proposal fails.

## 5. Non-goals

- No new hosted data store (no database, queue or bucket); everything is files in the records repo.
- No direct device ingestion (BP cuffs, oximeters, wearables) for now; readings still arrive as messages.
- No actuation: nothing books, orders, calls or messages anyone but the admin.
- No medicine advice in any mode, and no rewriting of blocked text.
- No outcome scores, probabilities or guard placeholders in family-facing views.

## 6. Privacy

- **No new data destinations.** New files go to the records repo (`docs/health/<ns>/outcomes.md`,
  `guard/blocked.ndjson`, `agents/`). New messages go to the admin DM (ADR 011). Product PRs from proposals carry
  generic text only and pass the PHI gate.
- Ops alerts and workflow logs carry rule ids, refs and counts, never the withheld text.
- Anything that would add a destination needs the owner's explicit go first, recorded as the go-live gate requires.
  This covers a hosted memory store, a new provider for scoring, or posting outcomes anywhere else.

## 7. Cost

| Phase | Work | Agent-days |
|---|---|---|
| 1a outcome loop | inference `prediction` kind + `resolve` + import (1); q/act fields, lint, backfill (0.5); crossref `expect`/`recheck_days` (0.5); `tools/outcomes` match/due/digest/items/apply/page/scores (2); run prompt + dx verifier (0.5); tests + e2e (0.5) | about 5 |
| 1b output guard | rules file + two engines + shared cases (1.5); chokepoints: `GuardedText`, `tele_send`, page writer, old lists removed (1.5); blocked log, ops alert, fail-closed, tests (1) | about 4 |
| 2 memory + proposals | memory layout + check + prompt assembly (1); proposals CLI + PHI gate + `gh` PR (1.5); dx/task wiring + tests (1) | about 3.5 |

Run cost: the outcome loop and the guard add no LLM calls and run in seconds in the batch. Memory adds ≤ 16 KB to
each agent prompt.

## 8. Open questions for the owner

1. Default check-by dates: 7 days (priority now), the next visit or 90 days (next visit), 30 days (to-dos)?
2. Auto-resolve a numeric prediction on a single document match (undo by reply), or always ask you to confirm?
3. May digest replies resolve items (`met`, `not met`, `void`, `answered`, `snooze`), extending today's reply grammar?
4. On generated pages, withhold the item and keep the build green (proposed), or fail the build as symptom cards do
   today?
5. Prompt proposals: product PRs from the start, or records-local addenda only for the first month?
6. Move the hand-kept predictions file into the inference store now, as part of 1a?
