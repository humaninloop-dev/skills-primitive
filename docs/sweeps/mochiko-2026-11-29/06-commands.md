# 06. The six commands

Part of the [mochiko sweep of 2026-11-29](README.md). Paths: `$M`, `$D` and `$S` are explained there.

- **Read:** mochiko's six commands, its end-to-end workflows: `architecture`, `brainstorm`, `feature`, `implement`, `setup`, `specify`. For each: the rule dump `$D/cmd-<name>.txt` and the prose at `$M/plugins/mochiko/commands/<name>.md`. All 435 rules and all six prose files were read in full.
- **Result:** 2 candidates and 6 improvements.

## Coverage

Heading counts match all six dumps. The rule table was tallied by script from a rule-by-rule sorting and is exact. The prose counts are a hand split and approximate.

| Rule dump | Rules | machinery | how | not needed | already here | improves | candidate |
|---|---|---|---|---|---|---|---|
| cmd-architecture | 69 | 39 | 0 | 2 | 16 | 9 | 3 |
| cmd-brainstorm | 49 | 14 | 1 | 2 | 21 | 10 | 1 |
| cmd-feature | 64 | 45 | 0 | 1 | 9 | 6 | 3 |
| cmd-implement | 133 | 58 | 2 | 5 | 42 | 18 | 8 |
| cmd-setup | 44 | 27 | 0 | 1 | 12 | 3 | 1 |
| cmd-specify | 76 | 38 | 0 | 3 | 20 | 14 | 1 |
| Total | 435 | 221 | 3 | 14 | 120 | 60 | 17 |

Prose, same columns: architecture.md 22 (16/0/0/2/0/4), brainstorm.md 21 (13/0/1/5/1/1), feature.md 25 (18/0/0/1/0/6), implement.md 36 (19/0/1/10/3/3), setup.md 23 (15/0/1/5/1/1), specify.md 30 (16/0/2/7/4/1). Eight machinery items per file are shared rule-delivery boilerplate.

The 17 candidate rules reduce to two preferences and the 60 improving rules to six. The Why lines are the reader's unless marked.

## Candidates

**C1. Done is named before starting and answered at the end** (value; default is the reader's call, firm in two mochiko commands). 8 rules, all six prose files.
- Source: `$M/plugins/mochiko/commands/feature.md:63-64`: "it only refuses to start a visit whose finish line no one has named"; `impl.promises-kept-table`: "quoted verbatim from its file, beside the test that proves it and its result".
- Want: agree in one line, before starting, how the user would know it is done; at the end show that line in their words beside the check and its result.
- Why: without a named finish line the user cannot tell stopped from finished.
- Nearest: `verify` says how done is proven, not that it is agreed first.

**C2. Stop when retries stop converging** (value, firm; firm in mochiko). 9 rules.
- Source: `impl.no-progress-stop`: "Two consecutive rounds with unchanged findings is a no-progress stop: halt the cycle, present state."; `setup.gate-loop-bound`: "a second FAIL halts the landing and goes to the user with both fix lists".
- Want: when another attempt has not changed the result, stop and show the user where things stand and what was tried.
- Why: a loop that does not converge usually means the approach or the ask is wrong.
- Nearest: "The user decides" covers choices, not a failing loop.
- The round counts are how; the stop is the preference.

## Improvements

Kind and firmness are those of the item improved.

**I1. `specify`**, 4 rules. `feat.card-unit`: "a target number comes only from the user".
- Want: a target number comes from the user; with none given it stays an open question.
- Why: an invented threshold gets built as if asked for.
- Differs: the skill asks for "a number wherever a quality such as speed is claimed".

**I2. What "default" means** (`values` intro, `AGENTS.md`), 15 rules, four of them firm fail conditions. `impl.gap-finding-scope`: "never a silent no-op"; `impl.lowering-trail`: "what still covers the failure kind".
- Want: when a default is relaxed, say which one and what still covers the risk.
- Why: otherwise the user cannot see it.
- Differs: "applies unless little is at stake" lets it lapse silently.

**I3. "A second view"**, 11 rules, all six commands. `impl.gap-finding-blind-dispatch`: "The seat states its derived expectations; only then does probing begin."
- Want: the second view says what it expects from the goal alone before it sees the work.
- Why (devils-advocate persona): "expectations formed after watching a system tend to describe it rather than judge it".
- Differs: the value hides the maker's reasoning, not the work. Borderline on check 2.

**I4. `brainstorm`**, 5 rules. What the skill here does not say:
- `brainstorm.frame-card`: each frame line "marked as the user's words or your guess"; the frame also names who has the problem and what is being bet on.
- `brainstorm.frame-hardens`: "No deciding starts before the frame hardens at the user's first reply to the card".
- `brainstorm.frame-changes-users-word`: afterwards "a line changes only by the user's word". The skill here lets angles change it.
- `brainstorm.accept-screens`: it closes on one screen that includes "each untested bet with how it would be tested".
- `brainstorm.stop-rule`: "a session the user stops also says the destination was not reached. A stall steps back to the frame."

**I5. "A record that stands alone"**, 4 rules. `impl.design-stage-file`: "a stopped stage's open candidates, so a resumed run opens the stage from the file".
- Want: the record also holds where the work stands, what is open, and what was rejected and why.
- Why: resuming needs the state, not only the decisions.

**I6. "The user decides"**, 21 rules; weak.
- Outline before detail (18 rules, eight of them firm fail conditions). `spec.gate-slate-confirm`: "No story is authored before it." Want: on larger work the user confirms a short outline before the detail is written. Why: an outline is cheap to correct. Arguably already covered.
- How a choice is put (3 rules). `arch.focus-batch`: "its suggested default, what it costs and what argues against it".

## Near misses

- `*.no-git-mutations`, in all six commands, "Suggest commits; never run git mutations, never push": check 3; Claude Code already commits only when asked.
- `spec.lockstep-prototyping`, "the user clicks through while the story is wet": check 3.
- `impl.cold-verification`, "repeats after rework changes code": check 2 as written. (Part 09 reported the preference under it as an improvement to `verify`.)

## Not read, or not judged

- Pointer targets were not opened, so pointer-only rules count as machinery.
- `$M/plugins/mochiko/commands/implement.md:23`, "foundation cycles before feature cycles", contradicts `slices` here; counted as already here.

## Lead's check

- **Quotes and rule ids:** all match, and the six heading counts are 69, 49, 64, 133, 44 and 76.
- **The one conflict with a ruling the user already made:** `brainstorm.frame-changes-users-word`. The user confirmed on 2026-11-29 that angles improve the frame, so this rule stays behind.
- **Eval evidence, corrected against the control runs:**
  - C1: requirements-analyst "Define success" is native, 12 of 12. The bare model already does it.
  - I1: requirements-analyst "Measurable over vague" is native, 6 of 6.
  - I2: qa-engineer "Presenting partial results as complete verification" is native, 6 of 6. The staff-engineer "Honest reporting" claims the reader cited as not held were never run.
  - I3: the devils-advocate claim was never run.
  - I5: the reader cited product-manager "every no is written down with its why" as not held. The bare model held it in 11 of 11 graded runs.
- **No bare-model results exist for commands.** Four of the command eval plans (`$M/evals/plan/{feature,architecture,brainstorm,specify}/preregistration.md`) define a bare-model arm called `nocmd`; no results are stored, and the result lines read "pending" or are blank.
- **Conduct:** the reader wrote and deleted one scratch file in `/tmp` against a read-only brief.
