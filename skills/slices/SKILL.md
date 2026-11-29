---
name: slices
description: How the user wants a piece of work broken up and ordered for building, which is in thin slices that each work end to end. Use when planning how to build a feature or splitting work into steps.
---

# Slices

Want: build in thin slices that each work from end to end and can be shown working on their own. Make the first slice the thinnest path through every layer. Build supporting infrastructure inside the first slice that needs it, never as a separate step ahead of time.

Why: a slice that runs end to end exposes wrong assumptions early, while layers built one at a time prove nothing until the last one lands.

Firmness: judgement.
