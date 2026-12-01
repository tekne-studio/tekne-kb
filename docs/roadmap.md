---
title: Roadmap
group: Project
summary: What comes next, in order, and the wishes for later
order: 1
---

# Roadmap

What comes next, in order: each item says when it is done and leaves the page in the commit that does it. What waits on someone is an open question that names the item; what was built lives in the topic docs.

Agents: `kb roadmap` shows it with what blocks each item; `kb guide roadmap` has the method.

## Now

### kb upgrade

A project moves to the newest kb in one command, and learns when one is out.

**Done when:** `kb upgrade` installs the newest published kb and rewrites the generated blocks, and a kb command says, at most once a day, when a newer version is published.

### kb review

The checkpoint ([the roadmap guide](../guides/roadmap.md#the-checkpoint)) on one screen.

**Done when:** `kb review --since <day>` shows what left the roadmap, the open questions by group with when each was last reviewed, and the decisions whose revisit date has come.

## Later

### Decisions

- `kb check` warns on a Rejected line that says no alternative was recorded: worth it only if such filler shows up again ([the decision](decisions/2026-10-22-empty-rejected-warning-states-the-criterion.md)).

- `kb decision move <id> --lives-in <old> --to <new>` (or a rename that `kb check` offers to apply): when a doc section a decision lives in is renamed, the only way out today is editing the frontmatter by hand, which the rules forbid (one project hit it twice in one day, 2026-11-09).

### Questions

- `unblocks` takes a list, for a question that blocks several items.
- A question or decision title with a markdown link shows as a link on the site (`inline()` in `vitepress/key.ts` turns only code spans into markup).
- A command points an open question at a roadmap item (`--unblocks roadmap.md#item`): today only `kb question add` writes `unblocks`, so a question older than its item keeps free text and no item shows it.

### Milestones

- `## Now` comes in several parts, one queue in order; a part with a `**Target:**` date (a `target` label in the config) is a milestone, and its done line says what arrives. An item belongs to the part it sits in, so membership needs no field: `--json` gives each item its part and adds `parts` (`now` keeps its shape), and `kb roadmap done` gives the part each item left from, read from git, and lists a part that left as a milestone reached, with the items that moved to the next part. Work that serves no milestone sits in a part without a target. A project with monthly milestones is proving the format with a page built from `--json` (2026-12-01); `kb roadmap --page` waits for that proof.

### With wf

- `kb roadmap --json` feeds the orchestrator's choice of the next task, and `wf spawn` names the item a task meets.

### Site

- The VitePress theme draws task lists (`- [x]`) as checkboxes; today a step shows as "[x] staging" (seen in the platform's docs on 2026-10-22).

### Plans

- A plan for a roadmap item that spans several tasks: `docs/plans/<slug>.md`, linked from the item, holding the design the task files share; it leaves the repo in the commit that takes the item off Now, its result living in the topic docs by then, and `kb check` fails on a plan whose item is gone. A front of one task keeps its design in the task file (Marlus, 2026-10-26).

### Workspace

- `kb.config.ts` names the public core (the subfolder a workspace publishes, [the workspace guide](../guides/workspace.md)), and `kb check` names what would leak: a decision, a question, the roadmap or an AGENTS.md inside the core, a comment or a doc in the core that cites a private doc, a public manual with `site: all`.
- With the core named, a comment in the core that cites `docs/x.md` resolves inside the core, as its public reader sees it; today it reads as the private doc, or is not read when `docs.dir` is in the core.
- `kb check` reads the workspace's second docs folder (links, anchors, frontmatter): today either the private docs or the public manual go unchecked.
- `manual.dir` and `roadmap.file` take a path from the repo root; today a workspace writes `../<core>/docs/`, and a question names an item as `../../docs/roadmap.md#<item>`.

### Release

- The version bump runs `bun kb gen`, so the block in AGENTS.md names the version and `kb check` passes on kb's own repo.
