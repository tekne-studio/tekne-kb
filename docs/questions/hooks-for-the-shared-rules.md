---
group: open
owner: Marlus
unblocks: a shorter AGENTS.md, and rules that are enforced instead of asked
since: 2026-11-18
context:
  - /templates/agents/core.md
---

# Do Claude Code hooks, written into the project's settings by kb gen, help the shared rules hold?

A hook in the project's .claude/settings.json is versioned with the repository and needs no install per person. Two uses were raised: a session-start hook that hands the agent the rules of its role, so they leave AGENTS.md; and a pre-tool hook that refuses mechanically what a rule only asks, such as a commit with an attribution trailer or a push without a yes.

The doubt: hooks reach Claude Code only. Every other agent reads AGENTS.md alone, so no rule can leave the block for a hook, and the block would not shrink; what is left is enforcement for one harness, of rules kb check and the CI cannot see.

Options: 1. nothing: AGENTS.md stays the one home and kb check the one enforcer. 2. kb gen writes the refusing hooks only, as a second guard, with every rule still in the block. 3. the role's rules move to a session-start hook, for projects that run Claude Code only.

Recommendation: 1 until a rule is seen broken that a hook would have stopped; then 2 for that rule.
