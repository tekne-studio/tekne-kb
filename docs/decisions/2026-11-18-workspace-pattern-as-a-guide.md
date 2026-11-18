---
date: 2026-11-18
lives_in:
  - /guides/workspace.md#the-publish-script
  - /README.md#commands
---

# kb carries the private workspace pattern as a guide and pointers, with no publish script and no check

**Decision:** The pattern of a private workspace with the public part in a subfolder, published by git subtree split, lives in kb as a guide (kb guide workspace), one line of the shared rules, the last line of kb init and a warning of kb manual setup for a public manual or one on GitHub Pages. kb ships no publish script and checks nothing over the network.

**Why:** An agent has to think of the pattern before the first push, since a public history is never cleaned: the shared rule reaches every session, and init and manual setup are the two commands run when the choice comes up. A repository published as it was showed what leaks: a roadmap with the operations of named clients, first commits naming a client and its server, decisions on the public site, the team's method in AGENTS.md.

**Rejected:** Shipping a publish script: the sweep is the part that matters and it is the project's own (its client names, its placeholders), and the script hangs on the project's delivery tool · a kb check warning in a repository whose remote is public and holds decisions, questions or a roadmap: it needs the network at every check, and a public repository whose docs are all written for the public is a legitimate case it would flag · an interactive question in kb init: init creates only what is missing and runs without a terminal; the line in its output and the shared rule reach the agent.
