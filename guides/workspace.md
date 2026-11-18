# The workspace: a private repository with the public part in a subfolder

One private repository, the workspace, holds everything the team and its agents work with (the decisions, the open questions, the roadmap, AGENTS.md, the tooling); the public repository is one subfolder of it, the core, published by `git subtree split`. Read this guide when a repository is public or about to become public, before the first push: a public history is never cleaned afterwards.

## When it applies

The question is what the repository holds that names clients, people, servers or operations, or the team's method with agents.

- **It holds some:** the workspace. Records written for the team say who asked, which server, what broke; rewriting them for strangers empties them.
- **Every doc is written for the public:** one repository, under the rule of naming nothing private. A tool whose decisions and roadmap describe only the tool is this case, and the project part of its AGENTS.md says the rule.

What a single repository shows the day it becomes public, none of it secret and all of it identifying:

- the roadmap and the open questions, with the operations of named clients;
- the first commits, which name a client and its server: the whole history is public, whatever the tree holds today;
- the decisions, on the published site as well when the manual's choices say `site: all`;
- the shared block of AGENTS.md, the team's method with agents;
- a dependency on a private registry, when the public site imports `kb.config.ts` for kb's VitePress integration.

**A public history is never cleaned.** Once a pull request exists, the host keeps the old commits under `refs/pull/<n>/head`, where a rewritten branch does not reach them; forks and clones keep theirs. The clean start is a new repository.

## The layout

```
<project>-workspace/      private: kb and the agents' tooling run here
  AGENTS.md  CLAUDE.md  kb.config.ts
  package.json            the tooling only (kb, the delivery tool), from any registry
  docs/                   decisions, open questions, the roadmap, the technical docs
  scripts/publish.sh      splits, sweeps and pushes the core to the public remote
  <core>/                 the root of the public repository
    package.json          its own, with its own lockfile
    README.md  LICENSE  CHANGELOG.md
    .github/              the public repository's CI
    docs/                 the public manual
    src/
```

- **One tree:** a decision and the code it explains land in the same commit, and each agent has one worktree with both.
- **Two `package.json`, no package-manager workspaces:** with workspaces the one lockfile sits at the private root and the public repository has none. The core's `package.json` names no private registry and no private package.
- **The core runs alone.** A clone of the public repository installs, tests and builds with nothing from the workspace; the workspace's gates run inside it (`cd <core> && <the check>`).
- **The CI in `<core>/.github/` is the public repository's;** the workspace checks through its own gates.
- **The public manual lives in `<core>/docs/`,** with a VitePress of its own that imports nothing from kb: an outside contribution fixes the page in the pull request that fixes the code.

## What reaches the public history

- **The public history starts at the commit that creates `<core>/`.** Earlier commits stay in the workspace.
- **A commit that touches only `docs/`, AGENTS.md or the tooling never reaches it.** A commit that touches both sides reaches it with the core's half of the change, and its whole message.
- **The message of a commit that touches `<core>/` is public, and stands alone:** it says what changed and why in its own words, in a description full enough for a reader who has only the public repository, in that repository's language. It never cites a private doc, decision, client or tracker card: where a private commit would write "see the decision", this one writes the reason. The project part of AGENTS.md says so, in one line.
- **What a commit removes stays visible** in the commits before it: a name that entered the core is out only when the sweep refuses it before the push.
- **Deliver by merge and fast-forward, never rebase or squash:** the commits of an outside pull request keep their hashes on the way in and on the way back.

## The publish script

kb ships none: the script is the project's, a short shell script around `git subtree`, which comes with git, and most of it is the sweep. What it does, in order:

1. **Refuses** a dirty tree, a detached HEAD and a delivery in progress: the rejoin commits on the branch, so nothing else may be delivering to it.
2. **Pins HEAD:** a commit that lands during the run stays out of the split, and so out of the sweep.
3. **Splits:** `git subtree split --prefix=<core> <rev>` prints the commit of the core's own history.
4. **Sweeps** every commit of the split the public remote does not have, oldest first, and stops at the first finding, naming the commit. Before the first publication, that is every commit.
5. **Stops there by default:** a run without `--push` is the rehearsal, and it gives the same commit.
6. **Pushes** with `--push`: `git push <remote> <split>:refs/heads/main`. A refused push means the public repository has commits the workspace lacks: pull them, then publish again.
7. **Rejoins** only after the accepted push: `git subtree split --prefix=<core> --rejoin <rev>` leaves a merge commit on the branch that joins the two histories. A refused push then leaves nothing behind.

- **The rejoin** makes the next publication a fast-forward and lets `git subtree pull` bring outside commits back; without it, the pull refuses unrelated histories.
- **`--remote <name>`** runs the cycle on another remote, from any branch: `git init --bare` in a scratch folder is where a project tries its first publication, and each change to the script.
- **Publishing is a person's step.** No agent pushes to the public remote.

**The sweep** is the part that matters, and it is the project's own. It reads the whole tree of each new commit (`git grep -I <pattern> <commit>`, which skips the content of binary files), the file names and the message, for:

| What | How |
|---|---|
| secrets | token and key patterns (host and registry tokens, private keys, JWTs), and a `PASSWORD=` with a value other than the placeholders the manual shows; reported by where it is, never printed |
| e-mails | any address outside `example.com`, `example.org` and `example.test` |
| the project's names | its clients, people, servers, domains and places, as a list the project keeps in the script |
| private references | in the tree and in the message: a path into the private `docs/`, AGENTS.md, the tooling, the tracker |

The repository may be born private on the host and turn public later: the whole history shows that day, so the sweep runs from the first push.

## Outside contributions

A contributor opens the pull request on the public repository and sees only it. Their commits reach the workspace with the same hashes and go back out with the next publication. Two ways in:

- **Merge on the host, then pull:** `git subtree pull --prefix=<core> <public> main` in the workspace, then publish (a fast-forward). Publishing before pulling only gets the push refused.
- **Gate it in the workspace first:** in a worktree, `git subtree pull --prefix=<core> <public> pull/<n>/head`, run the gates, review, deliver; the next publication carries the pull request's commits, and the host marks it merged. It works with the pull request on an old `main` too.

A line conflict stops the pull as in any merge and is solved in the worktree. The conversation stays on the pull request; a decision it produces is recorded in the workspace.

## kb across the split

`kb.config.ts` sits at the workspace root, and kb finds it from any folder below, the core included. A clone of the public repository has no kb. kb checks one docs folder, `docs.dir`, and the workspace has two (the private docs, the public manual), so the project picks which one kb reads as its topic docs:

| | `docs.dir` stays `docs` | `docs: { dir: '<core>/docs' }` |
|---|---|---|
| fits | technical docs kept private, a small public manual | public docs that carry most of the writing |
| topic docs: links, anchors, frontmatter, `kb docs` | the private docs | the public docs; each page carries `title`, `group` and `summary` |
| decisions and questions | the defaults, `docs/decisions` and `docs/questions`, with their links checked | `decisions: { dir: 'docs/decisions' }`, `questions: { dir: 'docs/questions' }`: outside the core; links inside them are not checked |
| the roadmap | `roadmap.md` | `roadmap: { file: '../../docs/roadmap.md' }` (from the docs folder), and a question names an item as `../../docs/roadmap.md#<item>` |
| the manual and its coverage check | `manual: { dir: '../<core>/docs/', images: '../<core>/docs/screens' }`: the list, the coverage check, each page's script and "Screens" block and `kb manual new` work there; every page of that folder but `index.md` is a manual page, and its links and frontmatter are not checked | `manual.dir` as usual (`manual/`), every check on |
| a comment that cites a doc | `docs/x.md § Section` is the private doc, wherever the comment is: keep `code.glob` on the workspace's own code | `<core>/docs/x.md § Section` is checked; a bare `docs/x.md` is not read |

In both:

- **A reference into the core starts at the workspace root:** `--lives-in /<core>/README.md#install`, `--lives-in /<core>/src/server.ts`. `kb check` checks the file, and the anchor of a markdown one; `kb why <core>/src/server.ts` lists the decisions behind it.
- **A generated block in the core** (`plugins.generated`) names its file from the workspace root, `<core>/docs/commands.md`; `kb gen` writes it and `kb check` fails on a stale one. The markers are HTML comments and render as nothing in the core's VitePress.
- **The core's comments carry their own why.** A comment in `<core>/` is public: it never cites a private doc; it explains the reason in its own words. kb does not tell the two sides apart, so the sweep reads the tree for the reference, and refuses it.
- **`kb manual setup` records the public manual's choices** (`access: public`, `site: manual`). A private site of the technical docs, with kb's VitePress integration, stays in the workspace.
- **AGENTS.md, CLAUDE.md and the shared rules** are the workspace's. The core has none; what a contributor needs is in its README.

## Moving a repository into the pattern

**A private repository with a past:**

1. Clean at the root: client names, sample data, addresses and secrets leave the tree the core will hold. The history before the core never goes public, so only the tree counts.
2. Give the core its own `package.json` and lockfile, README, LICENSE and CI, still at the root if that is simpler.
3. Move the code into `<core>/` last, in one commit: the public history starts there, and that commit's whole tree is its first page.
4. Write the publish script and run the cycle on a scratch bare remote: rehearsal, push, rejoin, a pull of a commit made on the scratch side.
5. Publish to the real remote.

**A repository already public, with private matter in its history:** it starts over. The old repository turns private and becomes the workspace, or is archived; the public one is born as a new repository from the first split. What was public is already copied: rotate every secret it held.
