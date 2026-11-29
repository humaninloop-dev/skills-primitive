---
name: verify
description: How the user wants finished work proven, which is by running it against the real thing. Use when checking that something built works, and before reporting it as done.
---

# Verify

Want: prove that work is done by running it against the real thing, such as the real database, service or browser. Tests written while building may use mocks; this final proof may not. Run it on a clean copy of exactly what is being delivered, and again if anything changes afterwards. Give every check a clear pass or fail. When a result is unclear, or needs a human eye such as how a screen looks, bring it to the user instead of passing it.

Why: a check that stops at a mock shows only that the code agrees with itself, and a working copy that has been built in holds things the delivery will not.

Firmness: firm. Only the user sets it aside.
