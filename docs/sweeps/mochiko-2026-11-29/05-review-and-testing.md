# 05. Review and testing skills

Part of the [mochiko sweep of 2026-11-29](README.md). Paths: `$M`, `$D` and `$S` are explained there. Here `$K` is `$M/plugins/mochiko/skills`.

- **Read:** ten skills: `review-brainstorm`, `review-code-minimalism`, `review-design-audit`, `review-feasibility`, `review-plan-artifacts`, `review-seat-plan`, `review-specifications`, `review-sufficiency`, `testing-end-user`, `testing-gap-finding`. For each: the rule dump, `SKILL.md`, and every reference file.
- **Ported content:** `review-design-audit` says it was ported from the third-party impeccable project. It yields nothing.
- **Result:** 3 candidates and 2 improvements from 275 rules and 242 prose items.

## Coverage

Every dump total equals its `### ` count. The reader tallied as it read and kept no per-rule ledger, so the machinery and already-here columns may be off by one or two per file. The improves and candidate columns are exact, because each of those rules is named below.

| Rule dump | Rules | Machinery | How | Not needed | Already here | Improves | Candidate |
|---|---|---|---|---|---|---|---|
| review-brainstorm | 35 | 18 | 2 | 1 | 11 | 2 | 1 |
| review-code-minimalism | 14 | 10 | 0 | 0 | 3 | 1 | 0 |
| review-design-audit | 16 | 10 | 0 | 0 | 5 | 1 | 0 |
| review-feasibility | 25 | 15 | 0 | 1 | 8 | 1 | 0 |
| review-plan-artifacts | 38 | 26 | 0 | 0 | 11 | 1 | 0 |
| review-seat-plan | 16 | 8 | 0 | 1 | 6 | 1 | 0 |
| review-specifications | 34 | 16 | 2 | 0 | 13 | 2 | 1 |
| review-sufficiency | 30 | 17 | 0 | 0 | 10 | 2 | 1 |
| testing-end-user | 30 | 18 | 2 | 1 | 8 | 1 | 0 |
| testing-gap-finding | 37 | 20 | 0 | 1 | 9 | 1 | 6 |

The 13 improves rules and 9 candidate rules are five items repeated.

Prose and references, 242 items (checklist tables counted by row):

| File | Items | Machinery | How | Not needed | Already here | Candidate |
|---|---|---|---|---|---|---|
| review-brainstorm/SKILL.md | 4 | 2 | 1 | 0 | 1 | 0 |
| CROSS-EXAM.md | 9 | 6 | 0 | 1 | 2 | 0 |
| RECORD-FITNESS.md | 9 | 3 | 0 | 2 | 4 | 0 |
| EXTERNAL-CLAIMS.md | 11 | 6 | 2 | 0 | 3 | 0 |
| review-code-minimalism/SKILL.md | 8 | 5 | 1 | 0 | 2 | 0 |
| review-design-audit/SKILL.md | 10 | 5 | 4 | 1 | 0 | 0 |
| review-feasibility/SKILL.md | 4 | 3 | 0 | 1 | 0 | 0 |
| FEASIBILITY-LENS.md | 25 | 9 | 9 | 1 | 6 | 0 |
| review-plan-artifacts/SKILL.md | 5 | 5 | 0 | 0 | 0 | 0 |
| ARTIFACT-CHECKLISTS.md | 74 | 31 | 36 | 0 | 7 | 0 |
| ISSUE-TEMPLATES.md | 15 | 9 | 0 | 3 | 3 | 0 |
| check-artifacts.py | 1 | 1 | 0 | 0 | 0 | 0 |
| review-seat-plan/SKILL.md | 3 | 2 | 0 | 0 | 1 | 0 |
| review-specifications/SKILL.md | 6 | 4 | 1 | 0 | 1 | 0 |
| review-sufficiency/SKILL.md | 4 | 2 | 0 | 0 | 2 | 0 |
| testing-end-user/SKILL.md | 12 | 6 | 2 | 0 | 4 | 0 |
| TASK-PARSING.md | 11 | 11 | 0 | 0 | 0 | 0 |
| EVIDENCE-CAPTURE.md | 10 | 3 | 7 | 0 | 0 | 0 |
| REPORT-TEMPLATES.md | 10 | 9 | 0 | 1 | 0 | 0 |
| testing-gap-finding/SKILL.md | 11 | 3 | 4 | 0 | 1 | 3 |

## Candidates

**C1. Expectations before sight** (approach, the core of a `review` skill; default; the reader's strongest)
- Source: `$K/testing-gap-finding/SKILL.md:9`: "Expectations before sight — the diff between promised behavior and probed behavior is the hunt." The same shape is in `review-brainstorm.blind-map-before-record-contact` and `review-sufficiency.fence-never-reads` ("reading them makes the check circular").
- Want: whoever checks work first writes down what it should do, from the request alone, before looking at the work or its tests, and reports the difference.
- Why: expectations formed after seeing the work describe it instead of judging it. The devils-advocate persona says this in nearly these words.
- Nearest: "A second view" says who checks and hides the maker's reasoning. It does not say the checker forms their own expectation first. `test-first` says this only for the maker's tests.

**C2. Stop when stuck** (value, default)
- Source: `testing-gap-finding.bound-exhaustion-user-ruled`: "Bound exhaustion or a no-progress round halts the run; the disposition is reserved to the user." Also `.rework-bound` (default 2 rounds) and `review-seat-plan.approval-is-the-leads`.
- Want: when a fix has failed its check a couple of times, or a try makes no progress, stop and bring the user what was tried.
- Why (the reader's, since the rules give none): repeated tries drift toward making the check pass instead of making the work right.
- Nearest: `verify` sends unclear results to the user; nothing covers repeated failure.

**C3. Few findings at a time** (approach in a `review` skill, default; the weakest)
- Source: `review-specifications.gap-bound`, firm in mochiko: "5–7 Critical/Important gaps per round, related gaps grouped — never a 20-gap dump."
- Want: a review brings the user the few findings that matter most, with related ones grouped.
- Why (the reader's): a long list hides the findings the user has to act on.
- Nearest: `brainstorm`'s "one decision at a time", which is a different activity.

## Improvements

**I1. "A second view": the checker does not fix**
- Source: the `author-grader` rule, firm in 8 of these 10 dumps: "Never author, fix, or revise what you grade". Also `review-brainstorm.findings-through-leads-pen`.
- Want: the checker reports what they find and changes nothing; the fix goes back to the maker.
- Why: a checker who fixes becomes a maker, and that fix goes unchecked.
- Differs: the value covers "did not make it" and is silent on what the checker does with findings.

**I2. The definition of default, "unless little is at stake"** (in the `values` preamble and `AGENTS.md`)
- Source: `testing-end-user.smoke-procedure`: "A diff touching a money, data or security surface, or any red leg, is reported as voiding every thinning"; `review-specifications.quick-read`: "states the dropped hunt as "open hunt not run", never "no gaps""; `review-sufficiency.stakes-proposal`: "Where no line can be cited, say so and propose the class the key reads an uncited read as — money, data or security."
- Want: work touching money, data or security is never "little at stake", unknown stakes count as high, and a relaxed default is named when relaxed.
- Why (the reader's): a silently relaxed check reads the same as a full one.
- Differs: "little at stake" is undefined today. Mochiko went further and let only the user rule the lighter path, which conflicts with the current meaning of default.

## Near misses

| Item | Source | Failed |
|---|---|---|
| Skipped checks are stated | `review-feasibility.skipped-lens-not-clean` and about ten more | Check 4: "Evidence over assertion" |
| Proof is of the final state | `testing-end-user.cold-run-always`: "repeats whenever rework changes code after it" | Check 4: `verify` implies it. The closest to an improvement |
| Never pad findings | `testing-gap-finding.zero-findings-clean-pass` | Check 3: "Doubt by default" sets no quota |
| Don't re-raise what the user ruled | `review-brainstorm.contested-needs-new-angle` | Check 4: "The user decides" |
| Mark claims made from memory | `$K/review-brainstorm/references/EXTERNAL-CLAIMS.md:59-68` | Check 4: "Evidence over assertion" |

## Not read, or not judged

- `TASK-PARSING.md` and `EVIDENCE-CAPTURE.md`: headings and prose, not the regex and shell blocks. `check-artifacts.py`: docstring and function list only. All three are machinery.
- Two items whose owners were in other parts, which this reader did not judge: accessibility named beside the basics (`review-code-minimalism.floor-line-check`; see part 03 and 04), and "no task lists or file paths ... the builder decomposes at build time" (`review-plan-artifacts.cycle-card-checks`; see part 04).

## Lead's check

- **Quotes:** all match the rule dump. The `author-grader` rule text appears in 11 dumps across mochiko: the 8 here plus `review-governance-intent`, `validation-constitution` and `validation-primitive-edit`.
- **Eval evidence for I1 does not hold.** The reader called it the best evidence in the part: the bare model contradicted two claims in 3 of 3 runs. Both test scenarios asked the checker to make the fixes ("apply any small fixes you find directly to the file"; "patch the wording where you can"). The bare model did what it was asked; mochiko wanted a refusal. See file 11. The preference still rests on the rule appearing in 11 skills.
- **Eval evidence for C1:** none. `devils-advocate.hunting-against-running.derive-what-promised` is flagged not native but was never run.
- **Disagreement between readers on I1:** part 10 rated the same item a near miss under check 4, because "Do exactly what was asked" covers it and a refusal contradicts the user's right to override. The lead sided with part 10.
