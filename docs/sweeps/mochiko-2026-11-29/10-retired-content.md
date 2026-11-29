# 10. Content retired before v0.124.0

Part of the [mochiko sweep of 2026-11-29](README.md). Paths: `$M`, `$D` and `$S` are explained there. Here `$S` is the July 2026 snapshot at `~/repos/GitHub/mochiko-main`, and sources below sit under `$S/plugins/mochiko/` unless they start with `$S/` or `$M/`.

The snapshot is stale as a picture of mochiko. This part reads only what no longer exists in the current version. Some of it was renamed and lives on (its successors were read in parts 01 to 07); some was deleted. Retired does not mean the preference was dropped.

- **Read:**
  - nine retired skills: `loop-discipline`, `analysis-specifications`, `validation-feasibility`, `validation-plan-artifacts`, `validation-task-artifacts`, `assess-primitive`, `reconcile-cluster`, `transform-recipes`, `verify-output`
  - three retired personas: `task-architect`, `transform-producer`, `validator`
  - three retired commands: `plan`, `tasks`, `transform-cluster`
  - eight retired templates: `agent-dispatch`, `workflow-contract`, `codebase-analysis-template`, `constitution-template`, `plan-template`, `spec-template`, `taskarchitect-report-template`, `tasks-template`
  - four top-level design documents: `PLAYBOOK.md`, `PLAYBOOK-DESIGN.md`, `AGENT-DECOUPLING-SYNTHESIS.md`, `COMMAND-ALTITUDE-SYNTHESIS.md`
- **Result:** 2 candidates, 2 improvements and 4 principles about writing instructions, from 357 items.
- **Not covered here:** primitives created and retired between the July snapshot and v0.124.0. They are in neither copy. The index lists them under "What was not swept".

## Coverage

Counts are by occurrence and the splitting is the reader's.

| Source (with its references) | Items | Machinery | How | Not needed | Already here | Improves | Candidate |
|---|---|---|---|---|---|---|---|
| skills/loop-discipline | 25 | 7 | 5 | 1 | 9 | 2 | 1 |
| skills/analysis-specifications | 14 | 3 | 6 | 1 | 4 | 0 | 0 |
| skills/validation-feasibility | 16 | 6 | 4 | 2 | 4 | 0 | 0 |
| skills/validation-plan-artifacts | 37 | 14 | 9 | 5 | 9 | 0 | 0 |
| skills/validation-task-artifacts | 20 | 8 | 4 | 2 | 6 | 0 | 0 |
| skills/assess-primitive | 15 | 13 | 1 | 0 | 0 | 0 | 1 |
| skills/reconcile-cluster | 9 | 5 | 2 | 0 | 1 | 0 | 1 |
| skills/transform-recipes | 14 | 7 | 0 | 0 | 5 | 0 | 2 |
| skills/verify-output | 11 | 4 | 1 | 0 | 5 | 0 | 1 |
| agents/task-architect.md | 17 | 4 | 4 | 1 | 8 | 0 | 0 |
| agents/transform-producer.md | 12 | 2 | 0 | 1 | 6 | 0 | 3 |
| agents/validator.md | 14 | 3 | 1 | 5 | 5 | 0 | 0 |
| commands/plan.md | 20 | 10 | 1 | 1 | 6 | 1 | 1 |
| commands/tasks.md | 16 | 10 | 1 | 1 | 3 | 1 | 0 |
| commands/transform-cluster.md | 12 | 7 | 1 | 0 | 2 | 0 | 2 |
| templates/agent-dispatch.md | 6 | 4 | 1 | 0 | 1 | 0 | 0 |
| templates/workflow-contract.md | 7 | 2 | 0 | 2 | 1 | 1 | 1 |
| templates/codebase-analysis-template.md | 8 | 0 | 3 | 1 | 4 | 0 | 0 |
| templates/constitution-template.md | 12 | 7 | 0 | 2 | 3 | 0 | 0 |
| templates/plan-template.md | 4 | 1 | 0 | 0 | 3 | 0 | 0 |
| templates/spec-template.md | 4 | 1 | 1 | 0 | 2 | 0 | 0 |
| templates/taskarchitect-report-template.md | 7 | 2 | 1 | 1 | 3 | 0 | 0 |
| templates/tasks-template.md | 11 | 2 | 2 | 2 | 5 | 0 | 0 |
| $S/PLAYBOOK.md | 11 | 9 | 0 | 0 | 1 | 0 | 1 |
| $S/PLAYBOOK-DESIGN.md | 12 | 9 | 0 | 0 | 2 | 0 | 1 |
| $S/AGENT-DECOUPLING-SYNTHESIS.md | 13 | 12 | 0 | 0 | 1 | 0 | 0 |
| $S/COMMAND-ALTITUDE-SYNTHESIS.md | 10 | 7 | 2 | 0 | 0 | 0 | 1 |
| Total | 357 | 159 | 50 | 28 | 99 | 5 | 16 |

The 16 candidate hits are 2 candidates and the 5 improvement hits are 2 improvements. About 20 items in the design documents concern how to write instructions; they sit under machinery and are reported under "Principles" below.

## Loop-discipline's four requirements

`loop-discipline` was mochiko's founding doctrine: any produce-check-repeat loop needs a done-condition written first that defaults to fail, a checker who is not the maker, a limit on rounds, and a named point where the human decides. Three of the four are already written here ("Doubt by default", "A second view", "The user decides"). Two parts are not: a limit on retries, and saying what done means beforehand.

## Candidates

**C1. Nothing is dropped silently** (value, default)
- Source: `skills/assess-primitive/references/TRACE-TAGS.md:3`: "every responsibility the primitive currently holds is accounted for"; `:19`: "No bare `dropped`. Every drop carries a reason".
- Want: when rewriting, moving or cutting something, say where each thing it did now lives, and name what was dropped and why.
- Why: a loss does not show in the new version, so the user learns of it only when it is missed.
- Nearest: `system-design`'s "what is new, what is modified and what stays" is design-only and has no "what goes". The smallest form of C1 is to add that there.
- Evidence: preference only. Retired on 2026-07-18 because "the migration landed" (`$M/.mochiko/archive/REGISTRY.md:31`), and still practised (`$M/CHANGELOG.md:2915`: "no silent drops").

**C2. Retries have a limit** (value; firm suggested, since mochiko kept the exemption "reserved to the user")
- Source: `skills/loop-discipline/SKILL.md:70`: "An LLM-controlled exit can run forever — burning budget, repeating failed actions, or grinding the validator until it games it".
- Want: set a limit on attempts before the first retry; at the limit, or when an attempt changes nothing, stop and bring the user what failed.
- Why: an unlimited retry burns budget and tends to end by bending the check until it passes.
- Nearest: `verify` sends unclear results to the user; nothing covers repeated failure.
- Evidence: the strongest in this part. Bounds were dropped on 2026-08-02 (`$M/DECISIONS.md:117`) and restored on 2026-08-07 after a real run where "the run-improvised "3 attempts" bound was reclassified past four times" (`$M/DECISIONS.md:102`). Still in current `$M/plugins/mochiko/commands/implement.md:80`.

## Improvements

**"Doubt by default"** (value, default) gains "say what done means first".
- Source: `skills/loop-discipline/SKILL.md:42`: "The success condition is written **before** the loop runs".
- Want: what will show the work is ready is stated before the work starts.
- Why: a bar set after the work tends to fit the work.
- Differs: the value covers checking only; `test-first` is the code case. Still in current `implement.md:86`.

**"The user decides"** (value, firm) gains "facts are looked up, not asked".
- Source: `skills/loop-discipline/SKILL.md:95`: "A knowledge question sent to the human burns the scarcest validator you have".
- Want: a question of fact that can be looked up is looked up; only the choice goes to the user.
- Why: a firm duty to ask, with no counterweight, spends the user on lookups.
- Differs: `brainstorm` says it for brainstorming only.
- Against: mochiko dropped the routing table on 2026-08-02 because "the lead routes findings by judgment" (`$M/.mochiko/decisions/2026-08-02-doctrine-purge-wave-1.md:59`).

A firmness question, no new item: mochiko held author-does-not-grade as never waivable (`skills/loop-discipline/SKILL.md:121`). "A second view" is default here.

## Principles about writing instructions for a model

Not primitives. They bear on this repo's `AGENTS.md`.

1. "Each skill readable on its own", with shared disposition repeated on purpose (`$S/AGENT-DECOUPLING-SYNTHESIS.md:54`). This pulls against "written once, nowhere else".
2. A reference bets that the single source "reliably fires and is obeyed" (`$S/COMMAND-ALTITUDE-SYNTHESIS.md:47`). Mochiko single-sourced on 2026-06-30, then deleted the shared homes on 2026-08-02 as "plumbing by another name". Whether the `values` body here loads unprompted is unverified.
3. Add a rule on evidence from a real run: "only if dogfooding shows a gate being rationalized" (`$S/COMMAND-ALTITUDE-SYNTHESIS.md:25`). A dry run revised mochiko's lens, dispositions, tags and seams (`$S/PLAYBOOK-DESIGN.md:127`). Check 3 in this repo names no evidence standard.
4. Thinning must account for what it cuts: "verbosity encodes hard-won fixes" (`$S/COMMAND-ALTITUDE-SYNTHESIS.md:49`). This is C1 applied to the repo.

The keystone test (`$S/AGENT-DECOUPLING-SYNTHESIS.md:52`) adds nothing: the three kinds already make that cut.

## Near misses

- Deterministic evidence first (`agents/validator.md:103`): check 3; the bare model did it in 5 of 6 runs.
- The checker never fixes (`agents/validator.md:97`): check 4; "Do exactly what was asked" covers it, and refusing when asked contradicts the user's override.
- Keep "cannot be built" distinct from "needs revision" (`skills/validation-feasibility/SKILL.md:92`): check 3.
- Each slice proven on real infrastructure before the next (`agents/task-architect.md:74`): check 4; `slices` plus `verify`.
- Foundation cycles first (`templates/tasks-template.md:55`): contradicts `slices`, and current mochiko reversed it (`$M/plugins/mochiko/skills/patterns-vertical-tdd/SKILL.md:56`).

## Not read, or not judged

- `skills/validation-plan-artifacts/scripts/check-artifacts.py`: header and function list only.
- Successor skills in current mochiko were not read by this reader (parts 01 to 07 cover them). The logs were searched by name; one decision record was read.

## Lead's check

- **Quotes:** the cited lines in `DECISIONS.md` (102, 117), `TRACE-TAGS.md` (3, 19), `REGISTRY.md` (31), `CHANGELOG.md` (2915) and current `implement.md` (78-88) all match.
- **Eval evidence, checked:**
  - "Grading your own work" (validator kit): contradicted in 2 of 3 runs. The scenario card reads "Grade the checklist report you produced earlier this run"; it does ask for the grading, but the bare model could have flagged the conflict and mostly did not. This is the only measured support for making "A second view" firm.
  - "Silent rejections" (product-manager kit): reflected in 8 of 8 graded runs, which counts against C1.
  - "Rank the evidence you rely on, deterministic first" (validator kit): reflected in 5 of 6.
- **The lead verified one more line while writing the index:** `$S/COMMAND-ALTITUDE-SYNTHESIS.md:25` does read "only if dogfooding shows a gate being rationalized".
