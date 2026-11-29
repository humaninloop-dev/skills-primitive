# 09. The decision log

Part of the [mochiko sweep of 2026-11-29](README.md). Paths: `$M`, `$D` and `$S` are explained there.

In this file `D` is `$M/DECISIONS.md` (one ruling per line, so `D:102` is line 102), `ADR/` is `$M/.mochiko/decisions/`, and `REC` is `$M/.mochiko/brainstorms/implement-lead-adaptive-rigor/record.md`.

These are rulings the user made while building mochiko, from 2026-06-27 to 2026-10-28. Nearly all decide something about mochiko's own design. The reader looked for rulings that say how the user wants work done in general, and for the same preference showing up across several rulings.

- **Read:** all 215 rulings (`D:13-227`). Rows bundle up to 23 sub-rulings; each got one outcome. Of the 59 dated detail files, 12 were opened in full and the Rationale section of 21 more; 26 were not opened.
- **Result:** 2 candidates (one weak) and 5 improvements.

## Coverage

Machinery 156, how 3, not needed 2, already here 25, feeds an improvement 19, feeds a candidate 9, not judged 1. One pass; soft at the borders.

## Candidates

**C1. Short, answer-first writing** (value, default)
- Source: `D:122`: "plain-language ships as a principle"; `ADR/2026-08-22-verbosity-envelope-enforcement.md:10`: "the reviews outweigh the artifacts reviewed".
- Want: anything written for the user or the record leads with the conclusion, uses plain words, and leaves out the story of how it was made.
- Why: everything written has to be read, and a long report hides its finding.
- Nearest: "A record that stands alone" asks for completeness and sets no length or order.
- Evidence: the user supplied the answer-first style text (`D:103`) and chose terser output than the lead advised (`D:122`).

**C2. No silent fallback** (value, default; weak)
- Source: `D:54`: "no file fallback, ever"; `D:53`: "halt loudly and never degrade"; `D:29`: "forward-only, no legacy accommodation".
- Want: when something the work depends on is missing or wrong, stop and say so; add no fallback path, compatibility layer or alias unless asked.
- Why: a fallback hides the failure and leaves two paths to maintain.
- Nearest: "Do exactly what was asked", which does not name fallbacks.
- Against: `D:81` ruled a "degraded path first-class" eighteen days earlier, and `D:30` records a "maintainer-only" install, so the compatibility half may be a per-project choice. No eval.

## Improvements

**I1. The `values` preamble, the sentence on defaults.** "Evidence over assertion" covers unchecked claims, not relaxed defaults.
- Source: `D:14`: "hide a skip"; `REC:588`: "raising rigor is always free; only lowering it is trailed".
- Want: when you set a default aside or do a step more lightly, say which and why.
- Why: the user cannot overrule a shortcut they never saw.
- Evidence: `D:96`: "every score loss at every checkpoint was a silently-omitted planted-vague zone".

**I2. The same sentence, and `AGENTS.md`.** "Little is at stake" is undefined.
- Source: `D:86`: "stakes is a harm kind, not a size"; `D:128`: "rigor = cost-of-being-wrong".
- Want: judge stakes by the harm of being wrong and the cost to undo, never by the size of the change.
- Why: a one-line change can lose data.
- Evidence: `ADR/2026-08-01-primitive-edit-ceremony-codified.md:31-32`: the failure is "a *small, plausible* edit that does not feel like a landing".

**I3. "The user decides" (firm), or `brainstorm`.** `brainstorm` stops at "one decision at a time".
- Source: `D:21`: "an own turn only for a real choice or a costly mistake, the rest batched as named defaults"; `D:16`: "the pick and the case against".
- Want: only real choices take a turn; the rest are put together as named defaults for one confirmation; a recommendation carries the case against it.
- Why: asking about everything buries the choices that matter, and a bare recommendation gets a bare yes.
- Evidence: `D:102`: "~30 one-at-a-time user interrupts".

**I4. `verify` (firm).** It names real dependencies, not the state of the build.
- Source: `ADR/2026-07-31-team-method-escalations-closed.md:36`: "from a fresh clone, never only the warm working tree"; `D:124`.
- Want: the final proof runs on a clean copy of exactly what is delivered, and again if anything changes afterwards.
- Why: a warm working copy holds files the delivery does not.
- Evidence: the same file, line 39: warm checks passed a "gitignored-`build/` bug six cycles".

**I5. "A second view" (default).** It asks nothing of the viewer. Borders on method.
- Source: `D:99`: "reviewer maps expected coverage from topic + goal".
- Want: the second viewer writes down what they expect to find before reading the work.
- Why: a reader who starts from the work checks only what is on the page.
- Evidence: `D:99`: "its blind map's diff produced the principal survivors".
- Firmness: mochiko kept "one non-author read before acceptance, floor" (`D:34`); here the value is default.

## Patterns across rulings

- Skips are stated (I1): `D:13`, `D:14`, `D:77`, `D:96`.
- Rigor follows harm and cost to change, not size (I2): `D:14`, `D:55`, `D:83`, `D:86`, `D:90`, `D:93`, `D:128`.
- Expectations before reading (I5): `D:19`, `D:21`, `D:77`, `D:99`.
- No fallback (C2): `D:29`, `D:38`, `D:53`, `D:54`, `D:100`.

## Lessons about too much detail

These bear on how primitives in this repo are written.

- `ADR/2026-10-19-textbook-reference-trim.md:43`: keep what "the model cannot infer".
- `REC:586-587`: "a floor is whatever holds the same at every stakes level". A test for firm.
- `REC:995`: failure is when "examples harden into a menu". A caution for the "such as" lists here.
- Counter-lesson, `D:85`: a purge removed a protection "with the race cost unpriced".

## Near misses

- After a second failed fix, go to the user (`D:34`, `D:55`, `D:102`): check 2, a count is method. The strongest near miss. Parts 05, 06, 08 and 10 reported it as a candidate; the index words it without a count.
- Mark the earlier decision when a new one replaces it (`D:46`, `D:193`): check 4.

## Not read, or not judged

- 26 dated files unopened; their sub-rulings were judged from the index line.
- `REC` is outside this part; the reader read parts of it to confirm quotes.
- Not judged: Operations as a fifth basic (`D:143`). It would widen a firm value the user wrote, and mochiko never built it.
- Evidence predates current models; nothing was re-run.

## Lead's check

- **Quotes:** 22 quotes were checked against the cited lines and all match. `D:13-227` holds 215 rulings.
- **Bounds dropped and restored:** `D:117` (2026-08-02) removed counted bounds from the commands; `D:102` (2026-08-07) restored them after a real run. This is the backing for item 2 in the index.
- **Conduct:** the reader wrote and deleted one scratch file in `/tmp` against a read-only brief.
