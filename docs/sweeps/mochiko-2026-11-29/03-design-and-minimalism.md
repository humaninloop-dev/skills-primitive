# 03. Design choices and keeping things small

Part of the [mochiko sweep of 2026-11-29](README.md). Paths: `$M`, `$D` and `$S` are explained there. Here `$K` is `$M/plugins/mochiko/skills`.

- **Read:** nine skills: `patterns-adopt-first`, `patterns-code-minimalism`, `patterns-plan-minimalism`, `patterns-map-minimalism`, `patterns-technical-decisions`, `patterns-system-design`, `patterns-architecture-shelves`, `patterns-api-contracts`, `patterns-entity-modeling`. For each: the rule dump, `SKILL.md`, every reference file, and the shelf document `$D/docs/doc-architecture-shelf-backend.txt`. Four of the nine are prose only.
- **Result:** 2 candidates and 6 improvements from 249 items.

## Coverage

M machinery, H how, N not needed, A already here, I improves, C candidate. Rule-dump totals equal the `### ` counts (17, 10, 10, 13, 17). The prose split is the reader's.

```
$D/patterns-adopt-first.txt            17: M5 N1 A10 I1
$D/patterns-code-minimalism.txt        10: M5 H1 A3 I1
$D/patterns-plan-minimalism.txt        10: M5 H2 A3
$D/patterns-map-minimalism.txt         13: M8 H2 A3
$D/patterns-architecture-shelves.txt   17: M10 A4 I3
$D/docs/doc-architecture-shelf-backend.txt  18: M2 H16
$K/patterns-adopt-first/SKILL.md        2: M1 A1
$K/patterns-code-minimalism/SKILL.md    3: M1 A2
$K/patterns-plan-minimalism/SKILL.md    8: M2 A4 I2
$K/patterns-map-minimalism/SKILL.md     4: M2 H2
$K/patterns-architecture-shelves/SKILL.md  6: M4 A1 I1
$K/patterns-technical-decisions/SKILL.md  10: M1 H3 A6
  references/EVALUATION-MATRIX.md       5: H4 A1
  references/DECISION-RECORD.md         8: M1 H5 A2
$K/patterns-system-design/SKILL.md     13: M4 H4 A3 I1 C1
  references/DIAGRAM-CONVENTIONS.md    17: M2 H14 A1
$K/patterns-api-contracts/SKILL.md     17: M5 H8 A3 I1
  references/PAGINATION-PATTERNS.md 7, ERROR-PATTERNS.md 6, OPENAPI-TEMPLATE.yaml 1: all H
  scripts/validate-openapi.py           1: M1
$K/patterns-entity-modeling/SKILL.md   18: M6 H10 A1 C1
  references/VALIDATION-RULES.md 14, RELATIONSHIP-PATTERNS.md 7: all H
  references/DATA-SENSITIVITY.md        9: M5 H3 C1
  references/STATE-MACHINES.md          7: M1 H6
  scripts/validate-model.py             1: M1
```

Total: M72 H115 N1 A48 I10 C3. The 3 candidate items make 2 candidates and the 10 improvement items make 6 improvements. Both scripts lint format only.

## Candidates

**C1. One home for each fact** (value, default)
- Source: `$K/patterns-system-design/SKILL.md:81`: "Link, never restate the decision."; `$K/patterns-entity-modeling/references/DATA-SENSITIVITY.md:5`: "stated **once per `data-model.md`**"; `$K/patterns-entity-modeling/SKILL.md:129`: "Never repeat the level-default aspects (encryption, audit, masking) per attribute."
- Want: write each fact, decision or definition in one place and point to it from everywhere else.
- Why: two copies drift apart, and the reader cannot tell which is right.
- Nearest: "Fit what already exists" covers a second mechanism, not a restated fact. "A record that stands alone" pulls the other way; the user has to draw the line.
- Evidence: no eval claim; the reader's reasoning that models restate freely across documents.

**C2. Say how sensitive the data is** (approach, default; a sentence in `system-design`)
- Source: `$K/patterns-entity-modeling/SKILL.md:93`: "Every attribute carries a **sensitivity classification**."; `:122`: "When in doubt → CONFIDENTIAL (classify up, not down)".
- Want: say how sensitive each piece of stored data is, and take the higher level when unsure.
- Why: who may read it, how long it is kept and whether it may be logged all follow from that level.
- Nearest: "The basics are never skipped" names security but not this. The four levels and handling tables stay behind as how.

## Improvements

**I1. "Evidence over assertion"** (firm): when a step, section or concern does not apply, say so in a line, because the user cannot tell "not needed" from "forgotten".
- Sources: rule `patterns-architecture-shelves.na-reason-axis`; `$K/patterns-system-design/SKILL.md:104-106`: "The no-delta judgment is always shown, never made silently"; `$K/patterns-api-contracts/SKILL.md:176-178`: "record the null path as one line ... never a stub entry"; shortest wording in `patterns-adopt-first.disclosure-floor`: "silence is not neutral".
- Differs: the value now covers only unchecked claims.

**I2. "A record that stands alone"** (default): a decision to put something off records what would reopen it.
- Source: `patterns-architecture-shelves.not-now-carries-trigger`: "a deferral with no trigger is a row nobody will look at again".

**I3. `system-design`** (default): give every standing concern an answer, including "does not apply", before a feature forces it.
- Source: `patterns-architecture-shelves.breadth-invariant`; `$K/patterns-architecture-shelves/SKILL.md:9`: "Cheap to say "not a concern"; expensive to never have asked." Lines 67-69 record that the user declined "fact-triggered rows".
- Conflicts with `brainstorm`'s "no fixed list of angles".

**I4. `system-design`** (default): fix detail and build ahead only where a mistake is costly to undo, because detail fixed early is decided with the least knowledge.
- Source: `$K/patterns-plan-minimalism/SKILL.md:57-61`: "future-proof only where the retrofit is expensive".
- Differs: the existing sentence orders decisions; this sets their depth.

**I5. "The basics are never skipped"** (firm): simpler also never means less accessible.
- Source: `patterns-code-minimalism.lazy-not-negligent`: "or accessibility (named explicitly because the floor carries no a11y card yet"; also `patterns-plan-minimalism.floor-both-ways`.
- The user's choice of what counts as a basic.

**I6. `tech-decisions`** (default): judge what is being built, not how the decision is worded.
- Source: `$K/patterns-adopt-first/SKILL.md:22`: "a storage engine framed as a serialization choice, and the shelf question never got asked"; rule `patterns-adopt-first.framing-never-gates`.
- Evidence: a recorded real miss; no eval claim.

## Near misses

1. `patterns-adopt-first.constraint-challenge-finding` (raise a constraint that rules out the better option): check 4, "The user decides".
2. `patterns-map-minimalism` capability tests: check 1, they only fit mochiko's feature map. Worth another look if the user keeps a feature list.
3. Tracing each endpoint and entity to a requirement: check 2; the want is "Do exactly what was asked".
4. Diagram taste: check 2, and `DIAGRAM-CONVENTIONS.md:14` says it is "drawn from an editorial diagram practice".
5. Shelf defaults such as "Modular monolith first": check 1; per-project choices for "Choices made here".

Six routing rules sat on the line between machinery and already here ("The user decides"): adopt-first `in-process-scope-bound`, `never-reopen-ruled-mechanism`, `two-sided-limb`; map-minimalism `fewness-never-hides`; architecture-shelves `floor-asserted-rows`, `card-shelf-conflict-users`. None changes a finding.

## Not read, or not judged

- `OPENAPI-TEMPLATE.yaml` (880 lines): about 145 read, the rest scanned for keys and comments.
- Scripts: docstrings, function lists and one check each.

## Lead's check

- **Quotes:** all match the files, including the extra lines in the reader's addendum.
- **C1's sources are thin on their own.** Two of the three lines are about how one mochiko document avoids repeating a table. Parts 02 and 08 found stronger sources for the same preference.
- **Eval evidence for C2:** technical-analyst "Classified: every data element has a sensitivity level" was absent in 9 of 11 graded runs. "Data requirements without sensitivity classification" (a thing to reject) was reflected in 9 of 11. So the bare model objects to missing classification when reviewing but mostly does not classify when writing.
- **Eval evidence against I2:** principal-architect "A deferral is a decision with a fuse" is native, reflected in 6 of 6 runs, though the test material already showed trigger fields.
- **Eval evidence against I4:** principal-architect "Speculative components built for the future" is native (9 of 9).
- **Other claims checked:** technical-analyst `technology-choices-disguised-requirements` native (3 of 3); principal-architect `breadth-whole-shelf-no-silent-pass` native (3 of 3), but the bare model was handed the rows; product-manager `silent-rejections-story-dropped` flagged not native yet reflected in 8 of 8 graded runs.
