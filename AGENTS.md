# AGENTS.md

Guidance for coding agents working in this repository. `CLAUDE.md` imports this file, so shared guidance is written here only.

## What this repo is

A Claude Code plugin that holds one person's primitives: short skills that tell a model what the user wants and why, and leave the how to the model. It is a from-scratch restart of an earlier framework, mochiko, which became too detailed and rigid for current models. Everything here has to keep its value as models improve.

A primitive captures how the user likes to think about a problem and which dimensions they care about. It never explains a method the model already knows. "Write the test first, because a test written after the code tends to confirm the code" is a primitive. The steps of test-driven development are not.

## The three kinds

- **Value:** what the user cares about in all work. Every value lives in `skills/values/SKILL.md` and is written once, nowhere else.
- **Approach:** how the user wants one activity approached. One skill per activity, each in its own `skills/<name>/SKILL.md`.
- **Project:** what is true for one project and the model could not work out for itself. This repo holds only the empty outline, `project-outline.md`. Each project copies it into its own `CLAUDE.md` and fills it in. Values and approaches travel with the user; project content never lives here.

Every value and approach is marked firm or judgement. Firm means the model never relaxes it on its own judgement, and the user can always set it aside. Judgement means the model weighs it: it applies unless little is at stake, judged by the harm of being wrong and never by the size of the change, and the model says so when it relaxes one. Firmness is the only split. Do not add categories, labels or tags.

To decide the level, ask whether the item should hold the same however little is at stake. If yes, it is firm. If it should bend when little is at stake, it is judgement.

## Adding or changing a primitive

Leaving something out is the default. An item goes in only if it passes all four checks:

1. **Kind:** it is a value, an approach, or a blank in the project outline.
2. **No how:** it says what the user wants and why, and leaves the method to the model.
3. **Needed:** the model would not do it unprompted, or it is the user's preference among reasonable options.
4. **New:** it is not already written here. If it overlaps an existing item, improve that item instead of adding a second one.

For check 3, say which it is: seen in a real run, or the user's preference. A guess that the model would not do it is not enough.

Content from mochiko goes through these checks one item at a time. Never convert a whole mochiko skill into this format.

When proposing a primitive, say which kind it is and how firm it is.

## What not to build

No CLI, no rule-delivery layer, no schemas, no YAML rule files. These are what made mochiko complicated. Its goal of injecting context through a graph of skills is still wanted, but it comes after the primitives and has to be far simpler.

## Skill format

Skills sit flat at `skills/<name>/SKILL.md`. The frontmatter has `name` and `description`. The description is read in every session and the body loads only when the task matches, so the description has to say what the skill is and when to use it.

An approach body is a few sentences under `Want:`, `Why:` and `Firmness:`. The values skill has one section per value, with the firmness in the heading. Use plain everyday wording and keep each skill at the size of the existing ones.

Use examples sparingly, and mark them as examples. A model tends to read a list of examples as the full list.

## Commands

There is no build, lint or test step.

```sh
claude plugin validate .   # check the manifest and skills
claude --plugin-dir .      # start a session with this plugin loaded
```

- In a session started with `--plugin-dir .`, the skills appear as `skills-primitive:<name>`.
- `validate` also prints missing README, LICENSE and icon problems. Those are checks for the public plugin directory and do not fail validation.
- `validate` does not catch a misplaced skill. A skill nested one level deeper, such as `skills/values/<name>/SKILL.md`, is not loaded and validation still passes. After adding a skill, confirm it is listed in a session started with `--plugin-dir .`.
- `CLAUDE.md` and this file guide work on the repo. A `CLAUDE.md` at a plugin root is not loaded for people who install the plugin, so anything they need has to be in a skill. `validate` warns about this and reports "passed with warnings"; that warning is expected.
