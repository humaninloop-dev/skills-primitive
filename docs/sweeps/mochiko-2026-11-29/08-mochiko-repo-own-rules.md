# 08. The rules the user set for the mochiko repo itself

Part of the [mochiko sweep of 2026-11-29](README.md). Paths: `$M`, `$D` and `$S` are explained there.

This part is not what mochiko shipped to others. It is how the user governed their own project. Most of it only makes sense inside mochiko and stays behind as project content. The reader looked for the few rules that say how the user wants any work done.

- **Read:**
  - `$M/CLAUDE.md`
  - `$M/.claude/rules/mochiko/*.md` (four files; `primitive-edits.md` is the long one)
  - `$M/.claude/skills/compressing-skills/SKILL.md`
  - `$M/GLOSSARY.md`
  - `$M/.mochiko/memory/governance-ledger.md`, `governance-intent.md` and `knowledge-management.md`
  - `$M/.mochiko/memory/primitive-cost-budgets.md`: every heading and roughly 3,000 of its 19,392 words (the opening, the first rows of each table, the last two sections). The rest is per-primitive measurements.
- **Result:** 2 candidates and 3 improvements from about 325 items.

## Coverage

The item split is the reader's, so the counts are approximate.

| Source | Items | machinery | how | not needed | already here | improves | candidate |
|---|---|---|---|---|---|---|---|
| `CLAUDE.md` | 66 | 49 | 4 | 2 | 5 | 1 | 5 |
| `.claude/rules/mochiko/operating-docs.md` | 8 | 7 | 0 | 0 | 0 | 1 | 0 |
| `.claude/rules/mochiko/output-style.md` | 3 | 1 | 0 | 1 | 0 | 0 | 1 |
| `.claude/rules/mochiko/rust-cli.md` | 11 | 9 | 0 | 0 | 2 | 0 | 0 |
| `.claude/rules/mochiko/primitive-edits.md` | 65 | 55 | 0 | 0 | 6 | 3 | 1 |
| `.claude/skills/compressing-skills/SKILL.md` | 27 | 14 | 7 | 0 | 4 | 2 | 0 |
| `GLOSSARY.md` (plus 1 not judged) | 10 | 9 | 0 | 0 | 0 | 1 | 0 |
| `governance-ledger.md`, principles | 11 | 6 | 0 | 0 | 4 | 1 | 0 |
| `governance-ledger.md`, other sections | 25 | 17 | 0 | 3 | 5 | 0 | 0 |
| `governance-intent.md`, beyond those principles | 57 | 33 | 0 | 5 | 19 | 0 | 0 |
| `knowledge-management.md` | 30 | 27 | 1 | 0 | 0 | 2 | 0 |
| `primitive-cost-budgets.md`, the part read | 13 | 11 | 0 | 0 | 1 | 1 | 0 |

The ledger's principles section holds 11 principles: GI-003, 004, 005, 006, 009, 010, 012, 017, 019, 020 and 022. The 7 candidate items make 2 candidates, and the 12 improves items make 3 improvements.

## Candidates

**C1. Short, plain replies** (value, firm: `$M/CLAUDE.md:6` says "Off only when the user says")
- Source: `$M/CLAUDE.md:8`: "All technical substance stay. Only fluff die." Its limit, `$M/.claude/rules/mochiko/output-style.md:13`: "plain English beats terse every time the two pull apart."
- Want: replies are short and plain, and the clearer wording wins where shortness would blur the meaning.
- Why (the reader's): the user reads everything written, and filler hides the part that matters.
- Nearest: none. No value covers how replies are written.
- Evidence: unmeasured; a preference among reasonable options. The caveman grammar stays behind as how.

**C2. Work that fails review twice goes to the user** (value, default; the source is firm but covers only audited edits)
- Source: `$M/.claude/rules/mochiko/primitive-edits.md:86-87`: "A second FAIL halts the landing and goes to the user with both fix lists; the user rules — fix again, or drop the edit."
- Want: when work fails its review again after a fix, stop and bring both sets of findings to the user, who chooses between another fix and dropping the work.
- Why (the reader's): a third try on the same understanding tends to fail the same way, and whether the work is still worth it is the user's call.
- Nearest: `verify` sends unclear results to the user; this covers repeated clear failures.
- Evidence: unmeasured, no matching claim.

## Improvements

All three improve a value and leave its firmness unchanged.

**I1. "Evidence over assertion"**: a result reported by someone else, such as a subagent, counts as unchecked until you check it yourself.
- Sources: `primitive-edits.md:52`: "A pre-pass result quoted from the brief is not evidence"; `primitive-cost-budgets.md:41`: "a figure reported mid-fix-round is a snapshot".
- Why: in a report, a relayed result reads the same as a checked one.
- Differs: the value can be read as satisfied by naming the subagent as the source.

**I2. "A record that stands alone"**: each decision is written in one place that everything else points to, and when it is replaced, the old wording is changed in the same move.
- Sources: `governance-ledger.md:369-370` (GI-017): "a second home for any rule is where drift starts"; `knowledge-management.md:52`: "A landing that only adds is incomplete."
- Why: copies drift apart, and a record that says two things cannot be acted on.
- Differs: the value says to write decisions down, and nothing about where or about replaced ones. The preference recurs in at least six of these files.

**I3. "Doubt by default"** (the weakest of the three): what will count as ready is settled before the result is seen, and not by the maker alone.
- Sources: `compressing-skills/SKILL.md:100-101`: "the compressor never sets the bar it is graded against"; `primitive-edits.md:174-175`: "a one-line goal **and its explicit done condition**".
- Why (the reader's): a bar set after the result tends to fit the result.
- Differs: `test-first` gives this reason for code only.

## Near misses

- Protected content leaves only by ruling (`primitive-edits.md:382`, GI-005): check 4, covered by "The user decides" and "Do exactly what was asked". The closest call.
- Exceptions and deferrals carry a revisit trigger (ledger waivers, exception registry): check 3. The bare model did this in 6 of 6 runs.
- Minor questions batched into one ruling (`governance-intent.md:329-330`: "more depth than needed"): check 3, one remark is too thin. It pulls against `brainstorm`'s "one decision at a time". Part 09 found more support for it.

One firmness difference: mochiko's independent audit was non-negotiable (GI-004), and "A second view" is default here.

## Not read, or not judged

- About 16,000 words of `primitive-cost-budgets.md`.
- `rules.json` files: keyword-searched only.
- Not judged: "evidence fence" (`GLOSSARY.md:10`), which forbids inventing testimonials, customers, benchmarks or pricing. The glossary only names it; the rule sits in the ported design skills (part 04, I5).
- The Why lines for C1, C2 and I3 are the reader's wording; the sources state no reason.

## Lead's check

- **Quotes:** all match the cited lines.
- **Eval evidence for I1:** `staff-engineer.delegating-bounded-work.readback-before-counts` was absent in 3 of 3 runs, but it is marked `out-of-instrument`: the plan-only eval could not properly test it. A sibling claim, `readback-actually-done`, was never run.
- **I2 gave "one home" its strongest source.** Part 03's sources for the same preference were thin; GI-017 is a principle the user ruled for their own project.
