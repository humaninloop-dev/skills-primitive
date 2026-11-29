# 07. Personas, output styles, hooks and templates

Part of the [mochiko sweep of 2026-11-29](README.md). Paths: `$M`, `$D` and `$S` are explained there. Here `$P` is `$M/plugins/mochiko`.

- **Read:**
  - the nine personas at `$P/agents/*.md`, whole, with their claims listed one by one in `$M/evals/agents/<persona>/rules.json` (plus the retired `validator` kit)
  - the two output styles at `$P/output-styles/`
  - the hooks at `$P/hooks/` (`hooks.json` and four scripts)
  - eleven template files under `$P/templates/`, sixteen rendered templates at `$D/docs/tpl-*.txt`, and `doc-command-labels.txt` and `doc-skill-labels.txt`
- **Result:** 2 candidates and 4 improvements. The hooks and templates yield nothing of their own.

## Coverage

Counts: machinery / how / not needed / already here / improves / candidate. Persona items are the kit's claims, numbered by position. Template items are sections or numbered rules as the reader split them, so those counts are approximate.

| Source | Items | Counts |
|---|---|---|
| devils-advocate | 28 | 5/1/11/10/1/0 |
| principal-architect | 37 | 4/7/5/20/1/0 |
| product-designer | 17 | 3/1/4/3/0/6 |
| product-manager | 25 | 12/0/0/9/4/0 |
| qa-engineer | 35 | 8/0/4/21/1/1 |
| requirements-analyst | 24 | 3/5/5/11/0/0 |
| staff-engineer | 26 | 10/0/2/11/3/0 |
| tech-lead | 35 | 10/1/5/15/4/0 |
| technical-analyst | 44 | 7/12/1/24/0/0 |
| validator (retired) | 15 | 4/2/3/3/3/0 |
| caveman.md | 11 | 2/3/1/0/0/5 |
| caveman-bluf.md | 18 | 2/3/2/1/0/10 |
| hooks (5 files) | 5 | 5/0/0/0/0/0 |
| output-style | 17 | 10/1/1/0/0/5 |
| report-format | 11 | 6/0/0/3/0/2 |
| artifact-format | 15 | 5/1/0/4/1/4 |
| advocate-report-template | 7 | 2/0/1/4/0/0 |
| analyst-report-template | 7 | 3/0/0/4/0/0 |
| feasibility-report-template | 7 | 5/0/0/2/0/0 |
| techanalyst-report-template | 8 | 4/0/0/4/0/0 |
| evolution-notes | 5 | 2/0/0/2/1/0 |
| layer-rules | 5 | 1/0/1/2/1/0 |
| release-gates | 4 | 1/0/0/2/1/0 |
| knowledge-management | 17 | 9/0/0/7/1/0 |
| tpl-architecture-concerns | 3 | 2/0/0/0/1/0 |
| tpl-architecture-diagram | 5 | 3/0/1/1/0/0 |
| tpl-architecture-spine | 5 | 2/2/0/1/0/0 |
| tpl-architecture-store | 5 | 4/0/0/0/1/0 |
| tpl-architecture-visit | 7 | 1/0/0/5/1/0 |
| tpl-codebase-analysis | 4 | 2/0/0/2/0/0 |
| tpl-design-baseline | 11 | 2/0/4/5/0/0 |
| tpl-design-stage | 6 | 1/0/0/4/1/0 |
| tpl-feature-entry | 8 | 6/0/0/0/2/0 |
| tpl-feature-visit | 6 | 0/0/0/5/1/0 |
| tpl-features-index | 2 | 2/0/0/0/0/0 |
| tpl-governance-intent | 14 | 3/0/0/4/7/0 |
| tpl-governance-surfaces | 6 | 2/0/0/1/2/1 |
| tpl-report-envelope | 4 | 2/0/0/1/0/1 |
| tpl-spec | 11 | 0/1/2/6/1/1 |
| tpl-tasks | 4 | 2/0/0/2/0/0 |
| doc-command-labels | 11 | 7/0/0/3/0/0, 1 not judged |
| doc-skill-labels | 13 | 9/0/0/4/0/0 |

- **Kits:** 286 claims, 148 flagged model-native. 42 of the 66 machinery claims are delegation wiring (which model tier runs what).
- **Hooks:** `session-start.sh` reports whether the CLI is installed; `dependency-halt.sh` blocks a mochiko command without it; `artifact-gate.sh` denies a document write that fails the CLI's conformance check (required headings, line budgets); `seat-reminder.sh` adds one pointer line to each subagent; `hooks.json` wires them. The only preference underneath is short documents.
- **Style and template candidate items** all feed C1 (eight of them only if C1 is widened to documents), except one in `tpl-spec`, which feeds C2.

## Candidates

**C1. How replies are written** (value; firm is the reader's call)
- Source: `$P/output-styles/caveman-bluf.md:14`: "Lead with the answer."; `:25`: "Default to the shortest response that is still complete."; `:10`: "clarity beats compression, always"; `$P/templates/report-format.md:40`: "what failed, why, what was tried".
- Want: a reply leads with the answer, adds only the support it needs and uses plain words; code, commands and error text stay exact, a failure is told in full, and clear wins over short.
- Why: the user acts on the first lines, and padding or jargon buries them.
- Nearest: none; nothing here covers replies.
- Evidence: a preference among reasonable options. On 2026-11-29 the user corrected a current model twice ("i dont want an information overload", "explain in simpler language please"). No eval grades reply style.

**C2. Prototype** (approach; default is the reader's call)
- Source: `$P/agents/product-designer.md:73`: "binding structure rendered precisely; advisory looks kept rough"; `:76`: "no build step, no install; anyone can open and click it".
- Want: before a feature with screens is built, show a rough mock the user can click through, exact in flows and data, rough in looks, with nothing to install, and thrown away afterwards.
- Why: the experience is cheapest to change before it is built, and a polished mock gets approved for its looks.
- Nearest: `slices`; a slice is kept, a mock is thrown away.

## Improvements

**I1. "A record that stands alone"** (value, default)
- Source: `$P/agents/product-manager.md:75`: "every no is written down with its why"; `$P/agents/principal-architect.md:121`: "A deferral is a decision with a fuse".
- Add: a no, a not-now and a firm item the user set aside are decisions too, each recorded with its reason, and a not-now with what would reopen it.
- Why: what was turned down leaves no trace in the work, so it gets asked again or forgotten.
- Differs: "decisions and their reasons" reads as what was chosen. The idea recurs in 12 of the 27 template files.

**I2. `verify`** (approach, firm)
- Source: `$P/agents/devils-advocate.md:56`: "expectations formed after watching a system tend to describe it rather than judge it".
- Add: say what should happen, including misuse and edge cases, before running it.
- Differs: `verify` says where the proof runs, not when expectations are set.

**I3. "Evidence over assertion"** (value, firm)
- Source: `$P/agents/staff-engineer.md:97`: "A worker's return is a claim".
- Add: what another agent or a summary reports stays unchecked until you have looked at the thing itself.
- Why: a delegated result comes back sounding as sure as a checked one.
- Differs: the value is silent on relayed claims.

**I4. Project outline, "How the basics apply here"** (the weakest)
- Source: `$P/agents/tech-lead.md:64`: "**Enforcement** — How compliance is verified".
- Add to the blank's prompt: each line also names what catches a breach, such as the command that must pass.
- Why: a standard that nothing checks gets ignored.

## Near misses

1. Argue a recommendation before the user decides (`$P/agents/tech-lead.md:77`: "You push back on vague requirements."): check 3. The user asked a current model for this on 2026-11-29, so it may deserve promoting.
2. The user declares how strict a project is (`$D/docs/tpl-governance-intent.txt:69`: "never fact-derived"): check 1 as worded, a strictness dial; underneath, "The user decides". A gap remains: defaults relax when "little is at stake", and no outline blank says what is at stake.
3. One home for each fact (`$P/templates/artifact-format.md:27`: "Reference by ID — never restate."; the part's most repeated instruction): check 4, "Fit what already exists", loosely. Parts 02, 03 and 08 reported it as a candidate.
4. Reports include difficulties and departures (`$P/agents/staff-engineer.md:56`): check 4, "Evidence over assertion", which names claims only.
5. Marking who decided each item ("lead's guess, ratified", four templates): check 4, `specify` and "The user decides".

## Not read, or not judged

- Not read: each kit's `evals.json`, fixtures and preregistration (one header only).
- Set aside as ported: six lines in `$P/agents/product-designer.md` outside its kit. Mochiko's `NOTICE` records design content ported from the impeccable project, ruled 2026-09-19. The kit dates from 2026-09-09, so C2's claims predate that.
- Unconfirmed: the caveman wording may come from a public project (github.com/JuliusBrussee/caveman). One fetch of its page, read through a summarizer, showed the same pattern line; mochiko does not credit it. C1 leaves that wording out and rests on the answer-first rules.
- Needs the user: whether dropped articles and fragments are still wanted, and whether C1 also covers documents.
- Not judged: the label `attempt-economy` (retry limits, stopping when nothing progresses). Parts 05, 06, 08 and 10 covered it.

## Lead's check

- **Quotes:** all match the cited lines.
- **Who wrote the answer-first rules:** `$M/DECISIONS.md:103` (2026-08-07) records "user-supplied BLUF draft merged". So C1's core is the user's own text.
- **Caveman credit:** no file in the mochiko clone mentions the outside project. `NOTICE` credits only impeccable.
- **Eval evidence, corrected against the control runs** (claim numbers are positions in each kit):
  - C2: product-designer 4 "Fidelity honesty" native, 12 of 12. Claim 5 "Reader-cost zero": reflected 8, contradicted 4. Claim 12 "Throwing the prototype away": reflected 1, absent 2. Claim 17 "Toolchains a reader would have to install": reflected 5, contradicted 4. Claims 9 and 15 native.
  - I1: the reader cited product-manager 9, 12 and 21 as not native. All three were held in every graded run (11 of 11, 11 of 11, 8 of 8); each is flagged only because one run went ungraded. principal-architect 11 is native, 6 of 6.
  - I2: devils-advocate 10 was never run.
  - I3: staff-engineer 3 and 6 absent in 3 of 3, but marked `out-of-instrument`; staff-engineer 5 and qa-engineer 6 never run; validator 5 reflected in 5 of 6; validator 6 and 8 native.
  - I4: tech-lead 17, 28 and 29 were reflected in 6, 7 and 6 of 9 runs; 32 native.
- **Conduct:** the reader made one web fetch (the public caveman project page) against a read-only brief.
