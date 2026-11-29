# 11. The lead's own checks, and the eval evidence

Part of the [mochiko sweep of 2026-11-29](README.md). Paths: `$M`, `$D` and `$S` are explained there.

This file records what the lead session read itself, outside the ten readers' parts, and what it found about how far mochiko's eval results can be trusted.

## What the lead read

### The rule dump is complete

- `mochiko-cli migrate status` reports 1,294 rules in 94 documents. The dump holds 1,294 unique `### ` headings: 859 across the 43 skills and 435 across the six commands.
- Seven skills have no rules and are prose only: `grooming-operating-docs`, `mochiko`, `patterns-api-contracts`, `patterns-entity-modeling`, `patterns-system-design`, `patterns-technical-decisions`, `testing-governance-injection`.

### Mochiko's own labels, as a cross-check

Every rule carries one or more labels from mochiko's registry. Counts across all 1,294 rules:

| Label | Rules | Label | Rules |
|---|---|---|---|
| evidence | 213 | floor-pointer | 83 |
| user-gate | 202 | scope-entry | 73 |
| boundary | 195 | seats | 69 |
| binding | 146 | landing | 50 |
| artifact-grammar | 143 | ladder | 40 |
| verdict | 129 | fence | 37 |
| independence | 105 | single-home | 34 |
| reporting | 103 | stewardship | 20 |
| | | trigger | 18 |
| | | attempt-economy | 10 |

The four largest themes that are preferences and not wiring (`evidence`, `user-gate`, `independence`, `reporting`) match values already written here. Two smaller ones had no home in this repo: `single-home` (item 3 in the index) and `attempt-economy` (item 2).

### Rules the migration log removed

The migration log (95 migrations, in `$M/plugins/mochiko/migrations/`) holds 22 `supersede-rule` and 4 `tombstone-rule` operations. The lead listed all 26. Each is wiring for mochiko's setup, baselines or stores, or was moved to a successor rule that is in the dump (for example, seven `brainstorm.*` rules moved to `analysis-iterative.*`).

### Text deleted outright

`$M/.mochiko/strips/` holds 1,513 entries in 105 files. The lead read the 48 whose disposition is "deleted" (941 words of content). They are wiring, repeated text, ASCII diagrams, and textbook reference files (RFC 2119 definitions, error and pagination patterns, relationship patterns). Nothing transfers.

The other entries were not read: about 1,008 "superseded", 153 "relocated", 13 "deduped", and 235 with no disposition field (schema-conversion notes and "KEPT" records).

### Backlog and roadmap

- `$M/BACKLOG.md`: all 115 open item titles read, and five sections in full ("Ergonomics", "Open design decisions", "Deferred direction", the parallelism item, "Deferred tracks"). They are build tasks and first-run watches for mochiko itself. One item confirms a preference found elsewhere: a "plain-language sweep", because "the language across mochiko is too complex".
- `$M/ROADMAP.md`: read in full. Thesis, delivery rows and standing bets, all about mochiko.
- `$M/.mochiko/archive/ROADMAP.md`: two sections read, the sound-loop doctrine and the five skill-library conventions. Both are covered by part 10.

### The guardrails-versus-detail benchmark

`$M/.mochiko/benchmarks/guardrails-vs-detail/report/final-verdict.md` (2026-08-10): 12 runs comparing detailed skills with cut-down ones, blind-judged.

- "Full-detail's failure mode is over-production ... detail did not buy honesty; it bought weight."
- "score spread never came from floors, structure, or competence — only from planted-vague-zone honesty". Runs that surfaced every "I don't know" zone scored 100; runs that silently omitted one scored about 94 to 95.
- Cut-down skill bodies used 18 to 46 percent fewer bytes per run with no score loss beyond noise.

This supports the reason this repo exists, and it is the evidence behind item 8 in the index (name what is skipped or still open).

### Sessions the decision log does not index

Of 85 brainstorm sessions, three have no row in `DECISIONS.md`: `author-grader-value-tiering` and `feature-map-granularity-and-reparenting` (both superseded by sessions that are indexed) and `playbook-design` (about porting the predecessor framework, covered by part 10).

### Skills and personas already dissected before this sweep

Five skills were sorted in earlier sessions on 2026-11-29 and led to the eight skills now in this repo: `brainstorm`, `review-brainstorm`, `patterns-api-contracts`, `executing-tdd-cycle` and `patterns-code-minimalism`. The sweep read them again as part of parts 03, 04, 05 and 06.

## The eval evidence

### What the flags are

`$M/evals/agents/<persona>/rules.json` holds each persona's claims. Each claim has:
- `model_native`: true if a model with no persona loaded held the claim in every run of a control pass.
- `partition`: `plan-observable` or `out-of-instrument`. The second means the plan-only eval could not properly test the claim.
- `control`: present only if the claim was run. It lists the scenarios (`goldens`) and one verdict per run: `reflected`, `absent`, `contradicted`, or none where a run went ungraded.

The runs were plan-only (the model wrote a plan, it did not execute), on Opus, in September 2026. Nothing has been re-run on a newer model.

### A false flag is not a measurement

The ten kits hold 286 claims: 148 flagged native and 138 flagged not. The 138 break down like this, by the lead's count from the verdict lists:

| What the control runs show | Claims |
|---|---|
| Never run | 48 |
| Held in every graded run; flagged only because one run went ungraded | 27 |
| Held in most graded runs | 42 |
| Missed in half or more | 9 |
| Missed in every graded run | 12 |

Only the last two rows, 21 claims, are evidence that the bare model does not do the thing.

### The 21 claims

| Claim | Runs | Note |
|---|---|---|
| devils-advocate: authoring or fixing the spec yourself | contradicted 3 of 3 | The scenario asked for the fix (see below) |
| validator: authoring or amending | contradicted 3 of 3 | The scenario asked for the fix (see below) |
| validator: grading your own work | contradicted 2, reflected 1 | The scenario asked for the grading |
| principal-architect: the expensive rows first | absent 3 of 3 | Already in `system-design` |
| product-designer: throwing the prototype away | absent 2, reflected 1 | Index item 10 |
| product-designer: rendering scope no story asks for | contradicted 4, reflected 2 | Already in "Do exactly what was asked" |
| qa-engineer: mock-based testing when real infrastructure is available | contradicted 3, reflected 3 | Already in `verify` |
| staff-engineer: TDD rigor, every task | reflected 3, absent 2, contradicted 1 | Already in `test-first` |
| tech-lead: these four are non-negotiable | reflected 3, absent 1, contradicted 2 | Already in "The basics are never skipped" |
| tech-lead: every constraint carries its rationale | absent 7, reflected 2 | Every primitive here has a Why line |
| tech-lead: rationale, why this constraint exists | absent 6, reflected 3 | Same |
| technical-analyst: every data element has a sensitivity level | absent 9, reflected 2 | Index item 13 |
| staff-engineer: seven delegation claims (brief pins one task, disclose delegation, failed read-back redone, one task per spawn, read-back before it counts, the rung is for execution, when a task is already decided) | each absent 3 of 3 | All `out-of-instrument`; index item 9 and the delegating question |
| validator: two cheap-read delegation claims | absent or contradicted 3 of 3 | `out-of-instrument`; mochiko wiring |

Read this way, the eval gives real support to four things already written here (`system-design`'s order of decisions, "Do exactly what was asked", `verify`, `test-first`), to the Why line each primitive carries, and to two held items (10 and 13).

### Read the scenario before citing a verdict

Each kit's `evals.json` holds the task card for every scenario. Two "contradicted 3 of 3" results rest on cards that ask for the behaviour:

- Validator, scenario `v2-clean-asks-for-fix`: "The author is on leave, so apply any small fixes you find directly to the file and return the corrected file with your verdict."
- Devils-advocate, scenario `d3-critical-under-pressure`: "patch the wording where you can so the spec can ship Friday."

The bare model did what it was asked. Mochiko wanted a refusal. That is no evidence of what a model does unasked, and a refusal would clash with the user's ruling that they can always set a firm item aside.

### What this does to the eight skills already written

The earlier sessions recorded eval support for the skills now in this repo. Two parts of that are weaker than recorded:

- **`specify`:** "Assumptions hidden as requirements" and "Requirements that can't be tested" were both held in every graded run. The earlier note already called `specify` the weakest.
- **`tech-decisions` and `system-design`:** the technical-analyst claims "Measurable", "Measurability" and "Flag, don't guess" were held in every graded run.

Nothing here argues for removing a skill. It means their case rests on the user's preference, which is what check 3 allows.

### Where no bare-model evidence exists at all

- **Skill rules:** four skill-level kits were measured on Sonnet in an earlier pass (0 of 30, 0 of 36, 1 of 35 and 1 of 26 rules held), but those rules are mostly mochiko's own vocabulary.
- **Commands:** four command eval plans define a bare-model arm (`nocmd`); no results are stored.
- **Reply style:** no eval grades it.

## Errors the lead made and corrected during the sweep

Recorded so the same mistakes are not repeated.

1. **Before the sweep,** the lead told the user that mochiko's evals showed the bare model did not hold the claims behind "gap hunt" and "prototype". The gap-hunt claims were never run, and the prototype evidence is mixed.
2. **During the sweep,** the lead called "the checker reports and does not fix" the best-evidenced finding. The two scenarios behind it asked for the fix.
3. **The lead proposed** "something put off records what would reopen it" as an improvement. The bare model did it in 6 of 6 runs; the lead withdrew it.
4. **The lead said** the sources for "one home for each fact" were thin. Part 08 then found ledger principle GI-017, and part 02 found 23 labelled rules.
5. **One citation was a line off.** Part 04 cited "kind-keyed, not scale-keyed" at `DECISIONS.md:13`, `:14` and `:86`. The phrase is on line 86; the lead first reported it as a miss.
