# Mochiko sweep, 2026-11-29

A record of one full pass over mochiko, kept so the pass does not have to be repeated. Each numbered file in this folder is the detailed record of one part of the sweep.

- **Question asked:** should more skills be added from mochiko into this repo?
- **Answer:** add three values, change three existing items, add no new skills. Thirteen more items are held, and six questions are the user's to settle.
- **Status:** the sweep itself changed nothing in `skills/`. Afterwards, on 2026-11-29, the user asked for items 1 to 6 to be drafted ("lets draft the six items"). They are written into `skills/values/SKILL.md`, `skills/verify/SKILL.md` and `AGENTS.md` and the user confirmed the draft the same day: items 1 and 2 firm, item 3 at the judgement level, item 2 with no attempt count. All six questions are answered below. Items 7 to 19 are untouched, apart from item 9.
- **Version swept:** mochiko v0.124.0, commit `e8a6547` (2026-10-28), at `~/.claude/plugins/marketplaces/mochiko`, with `mochiko-cli` 0.4.0. Retired content came from the July 2026 snapshot at `~/repos/GitHub/mochiko-main`.
- **Cost:** ten parallel readers plus the lead session, about four hours.

**A word that changed after the sweep:** these files call the lower firmness level "default", as it was named on the day. On 2026-11-29 the user renamed it "judgement". Read "default" in this folder as "judgement".

"The lead" in these files is the Claude session that ran the sweep. "The reader" is the subagent that read one part. The sorting of items and the strength given to each are the lead's judgement, not the user's ruling.

## Before sweeping again

1. Check mochiko's version: `grep '"version"' ~/.claude/plugins/marketplaces/mochiko/plugins/mochiko/.claude-plugin/plugin.json`. If it still says 0.124.0, there is nothing new to sweep.
2. To see why an item was left behind, open the numbered file for the part it came from. Each file lists its near misses and the check each one failed.
3. The parts that were not read are listed under "What was not swept" below. A further pass should start there and nowhere else.

## Findings

The four checks are in `AGENTS.md`. "Found in" gives the numbered files that reported the item independently.

### Strong: several readers found it, and a ruling or a real run backs it

| # | Item | Kind, firmness | Found in | Backing |
|---|---|---|---|---|
| 1 | Writing leads with the answer, is short and plain, and clear wins over short | New value; firm in mochiko | 01, 07, 08, 09 | The user supplied the answer-first text (`DECISIONS.md:103`, 2026-08-07) |
| 2 | When another attempt has not changed the result, stop and bring the user what was tried | New value; firm in mochiko | 05, 06, 08, 10 | A real run reclassified its improvised "3 attempts" limit past four times (`DECISIONS.md:102`) |
| 3 | Each fact or decision is written in one place and pointed to from elsewhere | New value; default | 02, 03, 08 | 34 rules carry mochiko's `single-home` label; ledger principle GI-017 |
| 4 | "Little at stake" is judged by the harm of being wrong, never the size of the change, and a relaxed default is named | Fix to the definition of default in `values` and `AGENTS.md` | 04, 05, 06, 09 | Rulings: "stakes is a harm kind, not a size" (`DECISIONS.md:86`) |
| 5 | The final proof runs on a clean copy of what is delivered, and again if anything changes | Addition to `verify`; firm | 09 | A real run passed a build bug for six cycles on a warm working copy |
| 6 | The checker writes down what should happen before looking at the work | Addition to "A second view"; default | 05, 06, 07, 09 | A review run this way "produced the principal survivors" (`DECISIONS.md:99`) |

Notes:
- Item 2 is worded without a count on purpose. File 09 rated a fixed count as method (check 2).
- Item 3 pulls against "A record that stands alone". The line between them is the user's to draw.
- Item 6 absorbs the "gap hunt" approach the lead proposed before the sweep.

### Held: the preference is clear, the need is not shown

These seven were listed to the user on the day.

| # | Item | Where it would go | Found in | Evidence |
|---|---|---|---|---|
| 7 | How the user would know the work is done is agreed before it starts | New value, default | 06, 08, 10 | Bare model already defined success in 12 of 12 control runs |
| 8 | Anything skipped, left out, put off or still open is named | "Evidence over assertion" or "Do exactly what was asked" | 01, 02, 03, 10 | Bare model mostly did this already |
| 9 | What a subagent or a summary reports stays unchecked until looked at (now written in `skills/delegate/SKILL.md`, 2026-11-29) | "Evidence over assertion" | 04, 07, 08 | Missed 3 of 3, but in an eval that could not properly test it |
| 10 | Prototype: a rough clickable mock, nothing to install, thrown away afterwards | New approach, default | 01, 07 | Mixed: "nothing to install" held in 8 of 12 runs |
| 11 | A plan says what each slice must show and leaves tasks and file paths to build time | `slices` | 04 | Ruling of 2026-08-02 (`DECISIONS.md:116`); no eval |
| 12 | A recommendation comes with the case against it | `brainstorm` | 01, 06, 09 | No eval |
| 13 | Say how sensitive each piece of stored data is | `system-design` | 03 | Missing in 9 of 11 control runs |

These six were reported by a reader but left out of the list the lead gave the user on the day. They are held too.

| # | Item | Where it would go | Found in | Evidence |
|---|---|---|---|---|
| 14 | How far each basic goes is the user's call per project, never below the part that is costly to add later; a basic set aside is written down | "The basics are never skipped" and the outline blank | 02 | Bare model covered all four basics in 4 of 6 runs |
| 15 | Brainstorm: each frame line is marked as the user's words or a guess; nothing is decided before the user replies to the frame; a stopped session says the destination was not reached | `brainstorm` | 06 | Unmeasured |
| 16 | On larger work the user confirms a short outline before the detail is written | "The user decides" | 06 | Unmeasured; arguably already covered |
| 17 | A review brings the few findings that matter most, with related ones grouped | A review approach, or item 1 | 05 | No eval |
| 18 | Judge what is being built, not how the decision is worded | `tech-decisions` | 03 | One recorded real miss; no eval |
| 19 | Work is checked before it goes to the user, and the user's approval does not count as the check | "A second view" | 04 | Mixed |

### Only the user can settle

Answers the user gave on 2026-11-29 are marked. Unmarked questions are still open.

1. Should mechanical work go to cheaper models? If so, a "delegating" approach is waiting (file 04). **Answered yes:** written as `skills/delegate/SKILL.md`, default.
2. Is accessibility a fifth basic? (files 03, 04) **Answered yes:** added to "The basics are never skipped", wherever there is a user interface.
3. Should "A second view" be firm? Mochiko never relaxed it; here it is default (files 04, 08, 09, 10). **Answered no:** the user wants it judgement based, and renamed the level itself from "default" to "judgement" across the repo.
4. Should decisions that are not real choices be batched as named defaults? This pulls against brainstorm's "one decision at a time" (file 09). **Answered yes:** added to `skills/brainstorm/SKILL.md`. A decision gets its own turn only when it is a real choice or a wrong pick would be costly to undo.
5. Should the project outline gain blanks for who works on the project and what is at stake in it? (files 02, 07) **Set aside by the user,** who will revisit the project outline later.
6. For item 1: replies only, or documents too? Is the clipped "caveman" wording still wanted? It may come from an outside project (file 07). **Answered:** replies, reports and documents; the clipped wording is not wanted.

### Stays behind

| Item | Reported in | Why it stays |
|---|---|---|
| The checker reports and never fixes | 02, 05 | "Do exactly what was asked" covers it. The eval behind it asked the checker to fix, and a refusal would clash with the user's right to set a firm item aside |
| Something put off records what would reopen it | 03, 07 | Bare model did it in 6 of 6 control runs |
| No silent fallback or compatibility layer | 09 | The user's rulings go both ways |
| A claimed quality carries its conditions and source | 01 | Bare model already supplied numbers; evidence cited for the rest was wrong |
| A target number comes only from the user | 06 | Covered by `specify` ("mark anything assumed") and "The user decides" |
| Project standards name their check, pass/fail and reason | 02, 07 | Bare model gave check and pass/fail in 6 or 7 of 9 runs; only the reason was usually missing |
| Nothing built states an invented fact about the product | 04 | Ported from the impeccable plugin, not the user's own rule |
| A brainstorm frame line changes only by the user's word | 06 | Conflicts with the user's confirmed view that angles improve the frame |
| Every standing design concern gets an answer from a fixed list | 03 | Conflicts with brainstorm's "no fixed list of angles" |
| Fix detail ahead only where a mistake is costly to undo | 03 | Bare model held it in 9 of 9 runs |
| Facts are looked up, not asked | 10 | Mochiko dropped its own rule for this on 2026-08-02; `brainstorm` already says facts first |
| Everything else | all | Mochiko's own wiring, general knowledge, or content ported from other projects |

### For `AGENTS.md`, not primitives

These come from the user's own rulings and bear on how this repo is written.

- "A floor is whatever holds the same at every stakes level": a test for firm (file 09). Added to `AGENTS.md` on 2026-11-29.
- "Examples harden into a menu": a caution for the "such as" lists in the skills here (file 09). Added to `AGENTS.md` on 2026-11-29; the existing lists were not reviewed.
- Check 3 names no standard of evidence. Mochiko's rule was to add an instruction "only if dogfooding shows a gate being rationalized" (file 10). Added to `AGENTS.md` on 2026-11-29: check 3 now needs a real run or the user's preference.
- "Written once, nowhere else" pulls against mochiko's "each skill readable on its own" (file 10).

## What was swept

| File | Part | Size |
|---|---|---|
| [01](01-analysis-and-specification.md) | Six skills on analysis and specification | 140 rules, about 194 prose items |
| [02](02-governance-and-feature-map.md) | Ten skills on governance, the feature map and upkeep | 235 rules, 11 reference files |
| [03](03-design-and-minimalism.md) | Nine skills on design choices and keeping things small | 67 rules, 249 items in all |
| [04](04-build-orchestration-and-visual-design.md) | Eight skills on building, running several agents, and visual design | 142 rules, 23 files |
| [05](05-review-and-testing.md) | Ten skills on reviewing and testing | 275 rules, 242 prose items |
| [06](06-commands.md) | The six commands | 435 rules, six prose files |
| [07](07-personas-styles-hooks-templates.md) | Nine personas, two output styles, hooks, templates | 286 persona claims, 27 template files |
| [08](08-mochiko-repo-own-rules.md) | The rules the user set for the mochiko repo itself | about 325 items |
| [09](09-decision-log.md) | The decision log | 215 rulings |
| [10](10-retired-content.md) | Content retired before v0.124.0 | 357 items from the July snapshot |
| [11](11-lead-checks.md) | The lead's own checks and the eval evidence | see file |

Files 01 to 05 together cover all 43 skills and all 859 of their CLI-delivered rules. With the 435 command rules that is all 1,294 rules mochiko-cli reports.

## What was not swept

- **Primitives created and retired between July 2026 and v0.124.0.** They exist in neither the current clone nor the July snapshot, and survive only as stripped text in `.mochiko/strips/`. The lead found this gap while writing this record. By name: `slice`, `authoring-slices`, `slices-template`, `slicer-report-template`, `review-slices`, `review-task-artifacts`, `command-shape`, `validation-command-shape`, `authoring-commands`, `authoring-architecture`, `system-architect`, `command-architect`, `architect-report-template`, `sized-end-stage-review`, `explorer`, `converting-command-to-schema`. Their strip notes run to about 60,000 words in 147 entries. The lead read only the entry that retired each one. Those entries say where the content went:
  - Folded into something that was read: `slice`, `slices-template` and `review-slices` into the `specify` command and `review-specifications`; `authoring-slices` into `authoring-feature-map`; `review-task-artifacts` into `review-plan-artifacts`; `authoring-architecture` into `authoring-architecture-store`; `system-architect` into `principal-architect`; `command-shape` into the six commands; `sized-end-stage-review` into the `brainstorm` and `setup` commands; `explorer` into `patterns-model-tiering`.
  - Deleted with no successor: `authoring-commands`, `command-architect`, `validation-command-shape` (all three were for maintaining mochiko's own commands), `slicer-report-template`, `architect-report-template`.
  - Not checked: whether anything was lost in each fold.
- **Superseded strip entries.** About 1,000 entries in `.mochiko/strips/`, each holding text a later ruling replaced. Only the 48 entries deleted outright were read (file 11).
- **Brainstorm session records.** 85 records, about 1.4 million words, in `.mochiko/brainstorms/`. The decision log indexes 82 of them. Readers opened a few to confirm quotes.
- **Decision detail files.** 26 of the 59 files in `.mochiko/decisions/` were not opened; their rulings were judged from the index line.
- **Size budgets.** About 16,000 of the 19,392 words in `.mochiko/memory/primitive-cost-budgets.md`, which are per-primitive measurements.
- **Two memory files in nobody's part:** `.mochiko/memory/codebase-analysis.md` and `governance-trace-summary.md`. The lead read their headings only; they describe mochiko's own code and trace.
- **`CHANGELOG.md`** (33,796 words): searched by name, never read through.
- **`ARCHITECTURE.md` and `README.md`:** headings and two sections each.
- **`.mochiko/schema-views/`** (97,300 words): by its file names, a derived YAML form of the rules already read.
- **`.mochiko/archive/`** (35,938 words): two sections of the archived roadmap; the rest searched by name.
- **`.mochiko/benchmarks/`:** only the README and the final verdict.
- **Eval scenarios and fixtures** under `evals/`, apart from the three scenario cards quoted in file 11.
- **Scripts:** readers read headers and function lists only. **The Rust crate** (37 files) was not read; it is code, not primitives.
- **The predecessor, human-in-loop:** not on this machine.

## How the sweep was run

1. The lead rendered every rule with `mochiko-cli` into one file per skill and command (see below), and checked the total against `mochiko-cli migrate status`: 1,294 rules both ways.
2. Ten readers each got one part, this repo's `AGENTS.md` and eight skills, and the same instructions: give every item one outcome (machinery, how, not needed, already here, improves, candidate), strip mochiko's wording before judging, and expect zero to three candidates.
3. Each reader reported coverage counts, candidates, improvements, near misses, and what it did not read.
4. The lead checked every quoted source line and every cited eval result against the files. Corrections are recorded in each numbered file under "Lead's check".

Things to know about the readers' reports:
- The "machinery" and "already here" counts are approximate. Several readers said so, and one (file 01) twice claimed a recount it had not done.
- Five readers wrote and deleted a scratch file in `/tmp` despite a read-only brief, and two made one web fetch each. `git status` showed no change in this repo or the mochiko clone afterwards. Next time the brief should say "no writes anywhere, including `/tmp`, and no web requests".

## Rebuilding the rule dump

Mochiko's rules are not in its skill files; `mochiko-cli` renders them from a migration log. The sweep read them from a dump in `/tmp`, which will not survive. This rebuilds it in a few seconds (tested 2026-11-29: 49 files, 1,294 rules):

```sh
P=~/.claude/plugins/marketplaces/mochiko/plugins/mochiko
OUT=$(mktemp -d)
sections() { mochiko-cli rules "$1" --section __none__ --plugin-root "$P" 2>&1 | sed -n 's/^available: //p'; }
for n in $(ls "$P/skills"); do
  for s in $(sections "$n"); do mochiko-cli rules "$n" --section "$s" --plugin-root "$P"; done > "$OUT/$n.txt"
done
for n in architecture brainstorm feature implement setup specify; do
  for s in $(sections "$n"); do mochiko-cli rules "$n" --section "$s" --plugin-root "$P"; done > "$OUT/cmd-$n.txt"
done
grep -h '^### ' "$OUT"/*.txt | wc -l   # expect 1294
echo "$OUT"
```

Each rule is a `### <id>` heading, a line of fields in square brackets (`class: floor` marks a firm rule), then the text. Seven skills have no rules and are prose only. Templates and shelf documents render with `mochiko-cli template <name>` and `mochiko-cli doc <name>`.

In the numbered files, `$M` is the mochiko clone, `$D` is this dump, and `$S` is the July snapshot.

## How far to trust the eval evidence

Mochiko's persona eval kits (`$M/evals/agents/*/rules.json`) flag each claim `model_native` true or false. False does not mean "the bare model does not do this". Of the 138 claims flagged false, only 21 were missed in half or more of their graded runs; 48 were never run. File 11 has the breakdown, the list of 21, and two cases where the test itself asked for the behaviour being measured. All runs were plan-only, on Opus, in September 2026, and nothing was re-run.

So almost every finding above rests on the user's preference as mochiko recorded it, not on a measured gap in a current model.
