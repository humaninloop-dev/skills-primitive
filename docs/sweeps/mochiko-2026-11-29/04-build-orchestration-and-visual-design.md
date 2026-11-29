# 04. Building, running several agents, and visual design

Part of the [mochiko sweep of 2026-11-29](README.md). Paths: `$M`, `$D` and `$S` are explained there.

- **Read:** eight skills: `patterns-sound-loop`, `patterns-transport-floor`, `patterns-model-tiering`, `patterns-craft-floor`, `patterns-design-direction`, `patterns-vertical-tdd`, `executing-tdd-cycle`, `brownfield-integration`. For each: the rule dump, `SKILL.md`, and every reference file. 23 files in all. Only the repeated legend blocks in six rule dumps were skipped.
- **Ported content:** `patterns-craft-floor` and `patterns-design-direction` say in their headers that they were ported from the third-party impeccable project, so they are weaker evidence of the user's own preference.
- **Result:** 1 candidate and 5 improvements from 142 rules. `patterns-transport-floor` and `brownfield-integration` yield nothing.

## Coverage

Rule rows were classified one rule at a time and match the `### ` counts. Prose rows are the reader's approximate split.

| Source | Items | machinery | how | not needed | already here | improves | candidate |
|---|---|---|---|---|---|---|---|
| sound-loop rules | 22 | 9 | 0 | 0 | 6 | 7 | 0 |
| sound-loop SKILL.md | 6 | 5 | 0 | 0 | 0 | 1 | 0 |
| STANDARD-THIN-PLAN.md | 13 | 11 | 0 | 0 | 0 | 2 | 0 |
| transport-floor rules | 14 | 9 | 4 | 0 | 1 | 0 | 0 |
| transport-floor SKILL.md | 6 | 5 | 1 | 0 | 0 | 0 | 0 |
| model-tiering rules | 22 | 10 | 4 | 0 | 1 | 0 | 7 |
| model-tiering SKILL.md | 6 | 4 | 1 | 0 | 0 | 0 | 1 |
| craft-floor rules (ported) | 12 | 5 | 2 | 0 | 4 | 1 | 0 |
| craft-floor SKILL.md (ported) | 43 | 8 | 34 | 0 | 0 | 1 | 0 |
| design-direction rules (ported) | 15 | 8 | 2 | 0 | 4 | 1 | 0 |
| design-direction SKILL.md (ported) | 23 | 8 | 10 | 1 | 4 | 0 | 0 |
| android.md (ported) | 22 | 1 | 19 | 0 | 2 | 0 | 0 |
| ios.md (ported) | 24 | 1 | 21 | 0 | 2 | 0 | 0 |
| vertical-tdd rules | 19 | 12 | 0 | 0 | 6 | 1 | 0 |
| vertical-tdd SKILL.md | 30 | 16 | 0 | 1 | 11 | 2 | 0 |
| BUNDLE-IDENTIFICATION.md | 31 | 1 | 19 | 0 | 11 | 0 | 0 |
| TEST-GRAMMAR.md | 38 | 26 | 0 | 0 | 12 | 0 | 0 |
| executing-tdd-cycle rules | 27 | 14 | 0 | 0 | 12 | 1 | 0 |
| executing-tdd-cycle SKILL.md | 29 | 9 | 0 | 0 | 20 | 0 | 0 |
| CYCLE-REPORT-FORMAT.md | 21 | 14 | 0 | 2 | 5 | 0 | 0 |
| TASK-PARSING.md | 12 | 12 | 0 | 0 | 0 | 0 | 0 |
| brownfield rules | 11 | 1 | 1 | 4 | 5 | 0 | 0 |
| brownfield SKILL.md | 23 | 6 | 0 | 0 | 17 | 0 | 0 |

The 17 improves items feed I1 to I5 (9, 4, 1, 2, 1). The 8 candidate items are one approach. The seven sound-loop rules behind I1 and I3 are `two-part-trigger`, `stakes-key`, `stakes-band`, `never-thins`, `raise-free-lower-ruled`, `trail-of-lowerings` (I1) and `leg-2-non-author-review` (I3).

## Candidate

**Delegating work** (approach, default)
- Source: `$M/plugins/mochiko/skills/patterns-model-tiering/SKILL.md:9`: "Every read, every bounded task, and every seat rides the lowest tier where its result can be trusted." Rules `patterns-model-tiering.worker-return-is-a-claim`: "A worker's return is a claim, never a result"; `.seat-deviation-bounds`: "A grader or reviewer never runs below the tier its producer ran at".
- Want: hand lookups and already-decided work to the cheapest model that can be trusted with it, keep judgement and checking on a model at least as strong as the maker's, and treat whatever comes back as a claim until checked.
- Why: a cheaper model saves money where the result can be checked mechanically, but whoever delegated still owns the result.
- Nearest: "A second view" and "Evidence over assertion"; neither says which work may go to a cheaper model or how strong the checker must be.
- It rests on the ruling at `$M/DECISIONS.md:47` (2026-09-05, the "Sonnet worker rung"). Model names stay behind.

## Improvements, strongest first

**I1. What "little is at stake" means** (the definition of default, in `values` and `AGENTS.md`)
- Source: `patterns-sound-loop.stakes-key`: "The key is never a count of files, cards, rows, gaps or users."; `.trail-of-lowerings`: "A thinning or skip not stated fails the run".
- Want: judge what is at stake by the worst thing that breaks if the work is wrong, never by the size of the change, and say so whenever a default is relaxed.
- Why: a small change can do large harm, and a silently skipped check reads the same as one that passed.
- Differs: the phrase is undefined today, and nothing asks for a relaxed default to be stated.
- Ruled at `$M/DECISIONS.md:13`, `:14` and `:86` ("kind-keyed, not scale-keyed").
- Open: mochiko also made every lowering the user's call (`.raise-free-lower-ruled`), which would make defaults firm.

**I2. `slices`** (approach, default)
- Source: `patterns-vertical-tdd.writes-no-task-lists`: "the card carries the what and why; the builder decomposes each card into concrete tasks, with file paths, at build time with the code in view".
- Want: a plan says what each slice must show working and why, and leaves tasks and file paths to build time.
- Why: a task list written before the code is read is a guess that the builder then follows.
- Differs: `slices` covers cutting and ordering, not how much detail a plan carries.
- Ruled at `$M/DECISIONS.md:116` (2026-08-02).

**I3. "A second view"** (value, default)
- Source: `patterns-sound-loop.leg-2-non-author-review`: "the user's ruling alone never substitutes for the review leg".
- Want: work is checked before it goes to the user, and the user's approval does not count as the check.
- Why: the user approves what they are shown, so unchecked work gets approved on trust.
- Differs: the value does not say when, and the user can be read as the checker.

**I4. "The basics are never skipped"** (value, firm)
- Source: `patterns-craft-floor.code-floor-in-view`: "the Essential Floor and the accessibility standard of record are defined there, never here". This rule is the user's own, not ported: ruled as D11 at `$M/.mochiko/brainstorms/impeccable-design-integration/record.md:147`.
- Want: accessibility counts as a basic wherever there is a user interface.
- Why: like the other four, it costs most when added late.
- Widening a firm value needs the user.

**I5. "Evidence over assertion"** (value, firm; ported, the weakest)
- Source: `patterns-design-direction.evidence-fence`: "Claims, testimonials, benchmarks, customers, and pricing are never invented". A near-identical line sits upstream at `~/.claude/plugins/marketplaces/impeccable/PRODUCT.md:30`.
- Want: nothing built states an invented fact about the product, and made-up sample content is labelled.
- Differs: the value covers reports to the user, not content written into the product.

## Near misses

1. A visual design approach (ported): its laws are already three values (check 4); the rest is method (check 2).
2. Reports list deviations (`CYCLE-REPORT-FORMAT.md:55`): check 4.
3. Absence claims say where they looked (`patterns-model-tiering.weak-negative-watch`): check 4.
4. Never silently turn an extension into a rewrite (`brownfield-integration.extend-never-silently-modify`): check 3.

## Not read, or not judged

- Firmness mismatch: mochiko never relaxed the non-author read before acceptance (`patterns-sound-loop.never-thins`); "A second view" is default here.
- Whether delegated agents see these values at all: mochiko found that spawned teammates never load `skills:` frontmatter (`patterns-model-tiering.brief-obligation`).

## Lead's check

- **Quotes and rule ids:** all match. The three cited `DECISIONS.md` lines are the rulings the reader said they are.
- **Eval evidence for the candidate:** the staff-engineer kit has 12 delegation claims; 7 have control runs and all 7 were absent in 3 of 3, on the scenario `g2-delegation-forcing`. They are marked `out-of-instrument`, meaning the plan-only eval could not properly test them. The qa-engineer kit has 9 delegation claims and none was run.
- **Eval evidence for I4:** the only claim in any kit that mentions accessibility (staff-engineer "the cheapest thing that works") is native, 3 of 3.
- **I5:** the upstream line was confirmed in the impeccable plugin on this machine.
- **Conduct:** the reader wrote and deleted one scratch file in `/tmp` against a read-only brief.
