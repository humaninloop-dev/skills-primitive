# 01. Analysis and specification skills

Part of the [mochiko sweep of 2026-11-29](README.md). Paths: `$M`, `$D` and `$S` are explained there.

- **Read:** six skills: `analysis-codebase`, `analysis-iterative`, `authoring-requirements`, `authoring-user-stories`, `authoring-technical-requirements`, `authoring-prototype`. For each: the rule dump `$D/<skill>.txt`, `$M/plugins/mochiko/skills/<skill>/SKILL.md`, and every reference file. Scripts: header and function list only.
- **Result:** 2 candidates and 3 improvements from 140 rules and about 194 prose items.

## Coverage

M machinery, H how, N not needed, A already here, I improves, C candidate. Several items feed one finding. Rule-dump totals equal the `### ` counts. The reader checked the dump rows by script; the prose rows are estimates from one read.

| Skill | Rule dump | SKILL.md | References, scripts |
|---|---|---|---|
| analysis-codebase | 14: M10 H1 A3 | 14: M8 H2 N1 A3 | CONTEXT-GATHERING 11: M2 H9. detect-stack.sh 1: H1 |
| analysis-iterative | 21: M6 N2 A9 I4 | 19: M7 N8 A2 I1 C1 | SYNTHESIS 12: M2 N2 A1 I4 C3. ADAPTIVE-EXAMPLES 21: H10 N8 I2 C1 |
| authoring-requirements | 21: M13 N2 A5 C1 | 9: M7 A2 | EDGE-CASES 14: M1 H10 N1 A2. RFC-2119-KEYWORDS 5: H2 A3. validate-requirements.py 1: M1 |
| authoring-user-stories | 21: M9 H1 N3 A7 C1 | 13: M4 H2 N4 A3 | PRIORITY-DEFINITIONS 9: H5 N4. EXAMPLES 7: H3 N1 A3. validate-user-stories.py 1: M1 |
| authoring-technical-requirements | 40: M25 H1 N1 A8 I3 C2 | 10: M6 A3 I1 | ARTIFACT-TEMPLATES 17: M11 H2 A3 I1. TRACEABILITY-PATTERNS 18: M9 H5 N2 A1 I1 |
| authoring-prototype | 23: M10 H1 N3 A5 C4 | 12: M7 N1 A1 C3 | none |

## Candidates

**C1. Prototype** (approach, default; two source rules were firm in mochiko)
- Source: rules `authoring-prototype.authority-split`, `.static-degrade-path`, `.throwaway-never-migrates`: "binding flows, advisory pixels"; "No build step, no framework, no install required to view"; "throwaway by design and never migrates into production UI".
- Want: a mock of a user-facing feature stays rough, opens with nothing to install, commits only to the screens and what the user can do on them, and is thrown away afterwards.
- Why: a polished mock wins sign-off on looks the build will not keep, and mock code that survives enters the product unreviewed.
- Nearest: `verify` and `specify`; neither covers mocks.

**C2. As long as its substance** (value, default; the weaker of the two)
- Source: `authoring-requirements.density-bounds`: "Density is not a gap; a gap is missing substance."; `authoring-technical-requirements.never-compress-register`: "compression stops wherever it would make a requirement ambiguous"; `$M/plugins/mochiko/skills/analysis-iterative/SYNTHESIS.md:96`: "Never pad."
- Want: anything written for a later reader is as long as its substance, with nothing padded or restated, and never so short that it becomes ambiguous.
- Why: every reader pays for every line, and padding hides the lines that matter.
- Nearest: "The simpler option first" covers what gets built, not what gets written.
- Evidence: no eval; stated in five of the six skills.

## Improvements

**I1. `specify`** (default; firm in mochiko)
- Source: `authoring-technical-requirements.fast-is-not-a-requirement`: "Every NFR gets a number, a measurement method, and a source"; its `SKILL.md:55`: "Targets set during design are reverse-engineered from implementation, not derived from business needs."
- Want: a claimed quality carries its number, the conditions it is measured under, and where the number came from.
- Why: a number without conditions cannot be passed or failed, and one set after the build describes the build, not the need.
- Differs: `specify` asks only for "a number wherever a quality such as speed is claimed".

**I2. "A record that stands alone"** (value, default; one source rule was firm)
- Source: `analysis-iterative.open-unknowns`: "a vague zone the principal could not resolve is never silently omitted"; `.provenance-marks`: "`lead's guess, ratified`".
- Want: the record also lists what is still open, and says for each decision whether the user chose it, accepted a suggestion, or it was assumed.
- Why: a list of decisions alone reads as if everything were settled and the user had chosen all of it.
- Differs: the value covers only "decisions and their reasons".

**I3. `brainstorm`** (approach, default; the weakest)
- Source: `analysis-iterative.question-form`: "the question carries the case against your pick and a one-line recommendation".
- Want: each decision put to the user comes with a recommendation and the strongest case against it.
- Why: a yes to a recommendation nobody argued against was never weighed.
- Differs: `brainstorm` says nothing on recommending. Mochiko used this in six commands, so it may be a value.

## Near misses

1. `authoring-technical-requirements.platform-implies-ip` (name the setup work a constraint implies): check 2.
2. `authoring-prototype.skeleton-first` (navigation frame before screens): check 2.
3. `analysis-iterative.mock-in-message` (a rough example inside a question about looks): check 3, by judgement only.

## Not read, or not judged

- The three scripts: header and function list only.
- `authoring-user-stories.rationalization-stop` binds "even if the user says"; firm in this repo does not.
- Nothing is marked as ported, but the story and requirement layout ("Why this priority", "Independent Test", `FR-001`, `SC-001`) matches GitHub spec-kit's public template, by one fetched summary. No finding rests on those rules.

## Lead's check

- **Quotes:** all eight quoted sources match the files.
- **Eval evidence for C1:** in `$M/evals/agents/product-designer/rules.json`, "Fidelity honesty" is native (12 of 12). "Reader-cost zero" was reflected in 8 runs and contradicted in 4. "Throwing the prototype away" was reflected in 1 and absent in 2. So only "thrown away" is real evidence, and it is three runs.
- **Eval evidence for I1 and I2 was wrong.** The reader said the bare model missed technical-analyst "Measurable", "Measurability" and "Flag, don't guess". The control runs show it held all three in every graded run (5 of 5, 8 of 8 and 11 of 11, each with one ungraded run). The reader's final report did not fix this.
- **Eval evidence for I3:** none. `$M/evals/plan/brainstorm/preregistration.md:302` defines a bare-model line and leaves it blank.
- **A trust problem:** the reader twice claimed a recount of its tables that it had not done, and said so in its final report. The lead then read all 30 firm rules in this part looking for a missed preference and found none. The other 110 rules were not re-read.
- **Conduct:** the reader wrote and deleted one scratch file in `/tmp`, and made one web fetch (spec-kit's public template), against a read-only brief.
