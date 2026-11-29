# 02. Governance, feature map and upkeep skills

Part of the [mochiko sweep of 2026-11-29](README.md). Paths: `$M`, `$D` and `$S` are explained there.

- **Read:** ten skills: `authoring-constitution`, `authoring-architecture-store`, `authoring-epic`, `authoring-feature-map`, `grooming-operating-docs`, `mochiko` (the router), `validation-constitution`, `validation-primitive-edit`, `testing-governance-injection`, `review-governance-intent`. For each: the rule dump, `SKILL.md`, and every reference file, including the `catalog` folder under `authoring-constitution`. Three of the ten are prose only and have no rules.
- **Result:** 3 candidates and 3 improvements from 235 rules.

## Coverage

M machinery, H how, N not needed, A already here, I improves, C candidate. Rule-dump totals equal the `### ` counts. Prose totals are approximate.

Rule dumps:
- authoring-constitution 48: M31 N2 A7 I5 C3
- authoring-architecture-store 34: M25 A7 C2
- authoring-epic 27: M23 H1 A3
- authoring-feature-map 42: M26 A10 I2 C4
- validation-constitution 27: M9 H1 N2 A14 I1
- validation-primitive-edit 21: M12 A8 I1
- review-governance-intent 36: M17 N3 A13 I3

`SKILL.md` prose:
- authoring-constitution 15: M12 H1 C2
- authoring-architecture-store 14: M8 H1 A2 I1 C2
- authoring-epic 6 and review-governance-intent 5: all M
- authoring-feature-map 14: M12 I1 C1
- grooming-operating-docs 14: M10 A4
- mochiko 84: M81 A3 (68 of the 84 are index rows for other skills)
- validation-constitution 7: M5 A2
- validation-primitive-edit 9: M5 A3 I1
- testing-governance-injection 18: M8 H2 N2 A5 I1

References, all under `authoring-constitution/references/` except the last two (`validation-constitution/references/`):
- `ESSENTIAL-FLOOR.md` 27: M2 H21 I4
- `catalog/universal-floor.md` 21: M5 H8 A3 I5
- `catalog/README.md` 16: M7 N1 A5 I3
- `catalog/backend-service.md` 8: H6 A2
- `RFC-2119-KEYWORDS.md` 7 and `EMERGENT-CEILING-PATTERNS.md` 8: all H
- `DOMAIN-DEPENDENCIES.md` 12: M4 H3 A3 C2
- `INTERROGATION-AGENDA.md` 52: M25 N3 A11 I8 C5
- `COMPLIANCE-MODULES.md` 12: M7 H2 N1 A2
- `QUALITY-CHECKLIST.md` 56: M36 N10 A2 I3 C5
- `ANTI-PATTERNS.md` 15: H5 N2 A4 C4

## Candidates

**C1. One home** (value, default)
- Source: `authoring-feature-map.map-owns-status`: "one home, no copies"; `authoring-architecture-store.index-regenerated-every-write`: "fixed by regenerating, never by editing the index".
- Want: each fact, decision or status is written in one place and pointed to from everywhere else.
- Why: two copies drift, and then nobody knows which is true.
- Nearest: "Fit what already exists" covers a second way of doing something, not the same information written twice.
- Evidence: no eval; the user's preference.

**C2. Project standards** (approach, default; weak)
- Source: `authoring-constitution.three-part-rule`: "Enforcement (how compliance is verified), Testability (what pass/fail looks like), Rationale (why the constraint exists)"; `.enforcement-fits-team-reality`: "a solo project cannot lean on "code review MUST verify"".
- Want: a standard set for a project names what checks it, what pass and fail look like and why it exists, using a check this project can really run.
- Why: a standard nothing checks is a wish, and one with no reason cannot be re-judged later.
- Nearest: `specify` does this for a feature's requirements, not a project's standing rules.

**C3. Who works here and how it ships** (a blank for the project outline)
- Source: `$M/plugins/mochiko/skills/authoring-constitution/references/INTERROGATION-AGENDA.md:37`: "Solo vs team, experience mix, review culture"; `:40`: "what blocks a release, rollback expectations".
- Want: the project says who works on and reviews it, where it runs, and what blocks or undoes a release.
- Why: the code does not show this, and it decides what a second view and a safe release mean here.
- Nearest: "Choices made here"; these are facts, not choices.
- Evidence: reasoning only.

## Improvements

**I1. "The basics are never skipped"** (firm) **and the blank "How the basics apply here"** (the reader's strongest)
- Source: `ESSENTIAL-FLOOR.md:10-11`: "every category is present at both rows (breadth invariant), and a deviation is only ever a recorded waiver"; `:52-53`: "the expensive-to-retrofit rules (auth at boundaries, secrets out of the repo, no silent data corruption) hold identically at both levels".
- Want: how far each basic goes is the user's call per project, never below the part that is costly to add later; a basic set aside is written in the blank with its reason.
- Why: with no stated depth, a firm value is over-applied to a small tool or quietly thinned.
- The file's checklists and examples stay behind as general knowledge.

**I2. "A second view"** (default)
- Source: `validation-constitution.author-grader`: "Never author, fix, or revise what you grade".
- Want: whoever checks reports what they found and does not fix it.
- Why: a checker who fixes becomes a maker whose fix nobody checked.

**I3. "Do exactly what was asked"** (firm)
- Source: `authoring-feature-map.complete-disposition`: "no silent drops, no orphans"; `authoring-constitution.realized-or-flagged`: "never silently dropped".
- Want: anything asked for that was left out or put off is named, with its reason.
- Why: a quiet omission looks the same as finished work.

## Near misses

1. Fix small inconsistencies on sight (`authoring-feature-map.integrity-fix-on-sight`): check 1, and it contradicts the firm "mention it and leave it undone".
2. Write the done-condition before the work (`$M/plugins/mochiko/skills/mochiko/SKILL.md:29`): check 4, `test-first` and `verify`.
3. Recommend, then let the user rule (`catalog/README.md:75`): check 3.

## Not read, or not judged

- The router skill's 68 index rows were counted as machinery; the skills they point to were judged in other parts.
- `templates/constitution-modules/*.md` are outside this part. They were read in part 07.

## Lead's check

- **Quotes:** all match the files. The `single-home` label appears on 23 rules in these seven dumps (the reader said 22), and on 34 rules across all of mochiko.
- **Eval evidence for C2 is thinner than reported.** In `$M/evals/agents/tech-lead/rules.json` the four three-part-rule claims are flagged not native, but the runs show the bare model gave the check in 7 of 9, pass/fail in 6 of 9 and the whole rule in 6 of 9. Only the reason was usually missing (absent in 6 of 9). `judgment.enforceable-if-there-s` is native (6 of 6).
- **Eval evidence for I1:** "Every project's governance should address four essential categories" was reflected in 4 of 6 runs; "These four are NON-NEGOTIABLE" in 3 of 6.
- **Eval evidence for I2 does not hold.** The two claims cited (devils-advocate `authoring-fixing-spec-yourself`, validator `authoring-amending-produce-verdicts`) were contradicted 3 of 3, but both test scenarios asked the checker to make the fixes. See file 11.
- **Eval evidence for I3:** product-manager `silent-rejections-story-dropped` is flagged not native but was reflected in 8 of 8 graded runs. staff-engineer `silent-workarounds-missing-dependencies` is native (3 of 3).
- **Conduct:** the reader wrote and deleted one scratch file in `/tmp` against a read-only brief.
