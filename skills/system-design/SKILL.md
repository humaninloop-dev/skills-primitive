---
name: system-design
description: How the user wants a system's structure designed or changed. Use when designing architecture, deciding components and boundaries, or planning a structural change to an existing system.
---

# System design

Want: recover the current state of the system before changing it, and say how sure you are of what you recovered. Settle first the decisions that are hardest to change later, such as tenancy, identity and how data is split. For every dependency and every crossing between components, say how it fails and what happens then. Show the change as what is new, what is modified and what stays.

Why: a design drawn on an assumed starting point fails when it meets the real one, and the decisions that are hardest to change cost the most when they are made late or by accident.

Firmness: judgement.
