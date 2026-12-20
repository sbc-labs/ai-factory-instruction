# 01 — Workspace and repository conventions

## Folder roles (same in every project)

```
<repo>/
├── product-documents/        # OWNER'S documents: the build spec (source of truth), product notes
│   ├── <BUILD_SPEC>.md
│   └── changes/              #   change requests CR-<nnn>.md (11 §1)
├── ai-workspace/             # THE AI'S PLACE TO WORK — plans, reviews, notes, these instructions
│   ├── instructions/         #   universal rules (this folder; copied between projects unchanged)
│   ├── plan/                 #   the engineering plan for THIS project (02-planning-procedure.md)
│   │   ├── checklists/       #   per-task tick lists + gate/review checklists
│   │   └── tools.json        #   optional stack patterns for the tools (tools/tools.example.json)
│   ├── design/               #   (UI projects) design system, screen specs, approvals, tool ledger
│   ├── reviews/              #   plan-review.md, phase reports P<n>-<track>.md, P<n>-qa.md, P<n>-security.md (+ screenshots/, demos/P<n>/)
│   ├── tech-debt.md          #   tech-debt register (10 §6)
│   ├── metrics.md            #   factory metrics per phase (11 §3)
│   ├── in-flight.md          #   who is running what right now (08 §4)
│   ├── retro.md              #   learnings for the universal instructions, written during the whole run (11 §4, 06 T27)
│   ├── status-page/          #   owner status page: generator, data, the rendered status.html (06 T26)
│   ├── HANDOVER_PR.md        #   the hand-over text and the command that opens the final PR (06 T15)
│   ├── BUILD_RULES.md        #   build-time rules for every agent: the README digest + the project's hard rules
│   ├── notes/                #   scratch investigations, dated, one topic per file
│   └── memory/               #   durable facts not derivable from the repo, one fact per file
├── docs/                     # BUILD LOG (names may be dictated by the spec)
│   ├── PROGRESS.md           #   one line per completed task; gate results
│   ├── BLOCKERS.md           #   anything needing a human or another track; owner hand-over items
│   ├── DECISIONS.md          #   ambiguities resolved, rulings, deviations, spec proposals, versions, ENV
│   └── perf.csv              #   performance measurements per gate (10 §4)
├── START_PROMPT.md           # session hand-off (below)
├── AGENTS.md                 # the single source of conventions for every coding agent, whatever the tool (below)
├── CLAUDE.md, GEMINI.md …    # tool-specific files: pointers only, never rules of their own (below)
├── .gitattributes            # union merge for the append-only logs (below)
└── <code>                    # apps/, packages/, infra/ … per the plan's ownership table
```

Rules:
- `product-documents/` is the owner's. Agents edit the spec **only** as the architect, with the owner's approval (or delegation), as a new version with a changelog line. The spec is never copied elsewhere; other files link to it by path.
- `ai-workspace/` is the agents'. Humans read it; agents write it. Plans are living documents: an agent that finds a plan error fixes the plan file in the same commit as the code and says so.
- `docs/` is the implementers' log. Append-only: never rewrite another agent's lines.
- **The working folders are tracked from the first commit.** `ai-workspace/`, `product-documents/` and `docs/` are committed, never git-ignored: isolated sessions work in git worktrees, which hold only tracked files, and anything written to an ignored folder is lost with the session.
- **`ai-workspace/` is build-time material.** Nothing permanent may depend on it: product code, product docs and permanent config files (ignore files, analysis config, CI) never name a path inside it; use allow-lists and source roots instead. It stays in the repository through the hand-over PR; the owner decides at hand-over whether to remove it, and the hand-over lists what to copy out first (06 T15: `retro.md`, a final status snapshot).
- **One conventions file for every tool.** `AGENTS.md` at the repository root is the single source of the product's permanent agent conventions (the spec's conventions block). Tool-specific files (`CLAUDE.md`, `GEMINI.md` and the like) contain only pointers — `Read and follow @AGENTS.md. Do not add instructions here.` — so two files can never drift apart. Rules that apply only while the product is being built (the README digest, the project's hard rules) live in `ai-workspace/BUILD_RULES.md`; during the build every pointer file carries a second line, `During the build also read and follow @ai-workspace/BUILD_RULES.md.`, and the owner removes that line, and nothing else, when removing `ai-workspace/` after the hand-over (06 T15).
- Never put secrets anywhere in the repo. Keys live in a git-ignored `.env`.
- Remove junk files (`.DS_Store`, editor swap files) in the first infra task and git-ignore them, along with local data dirs, test output, scratch logs.

## Append-only logs

- One entry per line, starting with the task id(s), a ` · ` separator and the date: `B4.2 · 2026-10-12 · …`, `GATE P3 · 2026-10-12 · PASS · …`, `ARCHITECT · …`, `REVIEW · …`, `ENV · …`, `PROCESS · …`. The audit tools parse this format.
- Add to `.gitattributes` when the logs are created (planning Step 0 — the first `ENV` lines are written then):
  ```
  docs/PROGRESS.md merge=union
  docs/DECISIONS.md merge=union
  docs/BLOCKERS.md merge=union
  docs/perf.csv merge=union
  ```
  Every agent appends to these files, so without the union driver nearly every merge conflicts on them. Where a conflict still appears, `tools/log-union-resolve.py` keeps both sides; never resolve a log conflict by dropping a side.

## Spec handling

1. **Read it fully** before anything else, every section, no skimming. The architect confirms by summarising it and listing inconsistencies.
2. **Fix inconsistencies before planning.** Duplicate changelog entries, out-of-order sections, tasks that would be no-ops, undefined tables/env vars/branch names, contradictory rules — all fixed in a new spec version. Decisions with more than one reasonable answer go to the owner as multiple-choice questions (at L2/L3 per 12 §1: the recommended option, recorded as owner-delegated).
3. **The spec wins** over the plan; the plan wins over an agent's memory. If they disagree, fix the lower one. When a screen spec or plan table contradicts the spec's behaviour rules, the spec wins and the screen/plan text is corrected (with a note).
4. **Amendments the plan needs** are listed in the plan's architecture file under "Spec amendments" and applied only after the owner approves (or, at L2/L3, as owner-delegated per 12 §1).

## Branching

One build run uses one **feature branch**; every phase is built on its own **phase branch** and reaches the feature branch through a pull request; the default branch (whatever the repository calls it) receives a single hand-over PR at the end. `<run>` is a short name the owner gives at kickoff (default `v1`); it is in every branch name so a later run never collides with this one.

| Stage | Branch | Rule |
| --- | --- | --- |
| Planning (before the build) | **one** `plan/<topic>` branch from the default branch for the whole planning procedure, one commit per step | **one** PR into the default branch that the owner merges (the kickoff asks the push policy; only when the owner allows direct pushes do plan and spec commits go straight to the default branch) |
| The run | `feature/<run>` (e.g. `feature/v1`), created once the plan is approved, **from the commit that holds the approved plan**: the default branch's tip when the planning PR is merged, otherwise the planning branch's tip | collects the phases; after its creation nobody commits or pushes to it directly — it changes only through phase PRs |
| A phase | `build/<run>/p<n>` (design phase: `build/<run>/pd`); the first one from the feature branch, each later one from the previous phase's tagged tip | the branch of record while the phase is built: agents' work is merged here by the architect, **every spec, plan, docs and state commit of the build goes here**, the gate runs here, the gate-passed tip is tagged `phase/P<n>` (design phase: `phase/PD`) |
| Agent work | `agent/<run>/p<n>-<track>` (a group suffix `-a`, `-b` when two implementers share a track, 03), one worktree each, from the phase branch | merged into the phase branch by the architect only; backup pushes go to `wip/<run>/p<n>-<track>` |
| Hand-over | `feature/<run>` → the default branch | one PR, with the description in 06 T15 |

**The build never waits for the planning PR either.** At L1 and L2 the owner approves the plan and normally merges the planning PR in the same sitting. If the plan is approved (or, at L3, the plan reviewer says READY) while that PR is still open, the feature branch is created from the planning branch's tip: the plan is then already in the feature branch, reaches the default branch with the hand-over PR, and the planning PR can be merged or closed at any time without effect on the run. From that moment until the hand-over, `plan/<topic>` branches are not used: a plan, spec or documentation change during the build is a commit on the current phase branch.

**Phase PRs and stacking (the run never waits for a merge).**
- When a gate passes, the architect tags the tip `phase/P<n>`, pushes, opens the phase PR, and **at once** creates the next phase branch `build/<run>/p<n+1>` from that same tagged tip. Building continues while the PR waits for review.
- **Where a phase PR points:** at the previous phase's branch while that phase's PR is still open — so the PR shows only its own phase's changes — and at `feature/<run>` when the previous phase's PR is already merged (the first phase always points at the feature branch).
- **Retarget when the PR before it merges.** After phase `n`'s PR is merged into the feature branch, the architect changes the base of phase `n+1`'s PR to `feature/<run>` (`gh pr edit <pr> --base feature/<run>`, or the platform's equivalent). The diff stays the same. The architect looks for this at every merge (03 "Merging", step 4) and every phase close. After the run has ended nobody is watching, so the hand-over's merge order gives the owner the retarget command for each PR before its merge (06 T15).
- **Merge in order, and only into the feature branch.** A phase PR is merged only when its base is `feature/<run>` and every earlier phase PR is merged. A PR merged into a phase branch whose own PR was already merged would leave its commits on a dead branch.
- **Merge commits only** — never squash, never rebase. Squashing a phase rewrites its commits, and the phases stacked on it would then conflict with their own history.
- **Who merges phase PRs:** the owner by default; the kickoff's "phase PRs merged by" slot may delegate it to the architect (an unattended L3 run), who then merges each one in order right after its gate. Record it in the decisions log.
- **Review comments on an earlier phase's PR** become follow-up tasks `<id>r<k>` in the current phase. A pushed phase branch is never rewritten, and a tag never moves.
- **Check the PR state before pushing to a branch that has a PR** (`gh pr view <pr> --json state`): the owner merges whenever they review, and a commit pushed after the merge never reaches the target. If the PR is merged, the new commits go on the current phase branch (during planning: on a new `plan/<topic>` branch with its own PR).
- **Changes to a phase whose gate has passed.** While that phase has no successor branch yet (normally the last phase), post-gate changes are built on its branch and re-gated (11 §1, post-gate changes). Once the next phase branch exists, nothing more is committed to the earlier one: the change is a task of the current phase.
- **The last phase** has no next branch to carry the closing commits. After its PR is opened, the final status page, the final retro and `ai-workspace/HANDOVER_PR.md` are committed to the last phase branch as documentation-only commits (no re-gate; the tag stays on the gate-passed commit) and pushed while the PR is open, so they are part of that PR.
- **The hand-over PR cannot be opened until every phase PR is merged** (the feature branch has no commits before that). The run therefore ends when the hand-over text is committed as `ai-workspace/HANDOVER_PR.md` with the exact command that opens the PR, and every phase PR is open; the owner — or the architect on request — opens it after merging the phases.
- **Per-task PRs** (only when the owner asks for them, a human reviewing during the day): the agent's branch reaches the remote, the architect opens one PR per task into the phase branch with the review routine of 03 "Merging" in the PR body, and the owner (or the architect, if delegated) merges. Otherwise the architect merges agent branches into the phase branch directly.
- Never push commits to the feature branch after creating it; never push to the default branch unless the kickoff allows direct pushes, and then only planning commits; never force-push or rewrite a pushed branch; never merge your own work as an implementer.

## Commits and pushing

- Commit messages: `<task-id>: <imperative summary>` for tasks; `<task-id> wip: <what works now>` for checkpoints; `spec: …`, `plan: …`, `review(P<n>/<track>): …`, `GATE-P<n>-fix: …`, `state: …` for the other kinds. Include any attribution lines the environment requires.
- **Checkpoint often (crash safety).** Commit at every green step inside a task and at least every ~30 minutes of work. Never leave more than ~30 minutes uncommitted; a crash must cost minutes, not hours.
- **Back up to the remote when allowed.** If agents may push, each pushes its branch to a backup branch `wip/<run>/p<n>-<track>` after each commit (never merged, never force-pushed; deleted after merge). If the environment denies agents `git push` (a permission layer may), agents commit locally only and the architect merges finished tasks promptly — including a single finished task mid-batch when another track waits on it — and pushes. Agents never try to work around a denied push; the architect does not push agents' backup branches for them — agent work reaches the remote only through the architect's reviewed merge.
- **Push only after a green check**, chained with `&&` (`check && git push`), never with `;`. A red test pushed "because it was probably flaky" is a process failure. The push itself goes **through the pre-push hook** (02 Step 5; or the CI run that replaces it): a check that passed in a plain shell can still fail inside a hook, whose environment differs (05 "Testing", git hooks), so the hook's run is the final check, not a separate earlier one.
- **Times are never typed.** Any time written into a log, the in-flight register, a status page or a commit note comes from the system clock inside the command that writes it (`date -u`, or the script's own clock call) or from git (`%cI`) — never from memory and never an estimate of when something will happen (06 T16).
- **Pushing large changes.** If the remote resets the connection (common with many binary files), push in steps through a temporary branch (`git push origin <commit>:refs/heads/tmp/<name>`, advancing the commit), then push the real branch and delete the temporary one.
- **Resume, don't restart.** After a crash, read the branch's last commit, the progress log and the checklist ticks, verify with the check command, and continue (08 §3).
- If git has no identity configured, use the repository's existing author identity via `git -c user.name=… -c user.email=…` per commit (also for annotated tags) and tell the owner, rather than writing global config.
- The phase branch (and so the feature branch) must always start in the project's offline/mock mode with the project's standard "bring it all up" command.

## Shared-machine isolation (containers and ports)

Several agents and several projects run on the same machine; each may start its own databases, queues and stores. Every project that runs local services must provide, from the first infra task (written here for Docker Compose; apply the same rules — namespaced instances, no fixed ports, own data — to any other runtime):

- **A Compose project name per instance:** `COMPOSE_PROJECT_NAME=<project-slug>-<instance>`. Compose prefixes all containers, networks, volumes and images with it, so instances never share or clobber state. `main` is the owner's checkout; each agent worktree is its own instance named after its track or task.
- **No fixed host ports anywhere:** compose binds `127.0.0.1:${X_PORT:-<default>}:<container-port>`; scripts and tests read ports from the environment.
- **Per-instance data directories** (bind mounts under `data/<instance>/`), created before `up` so the container runtime does not create them as root.
- **One script that derives an instance:** `instance <name>` writes a git-ignored `.env.local` (project name, deterministic port block, data dirs, host URLs); `instance down [--images]` removes only that instance's containers, volumes, data and (optionally) images; `instance ls` lists the project's instances via labels.
- **A mock-forced stack command** (e.g. `stack:mock`): a compose override that forces every paid integration into mock mode with empty keys, used by E2E and load tests, which also refuse to run unless the running stack reports mock mode (05 "Safety and money").
- **Never:** `container_name:` in compose; `docker system prune`, `docker rm`/`volume rm`/`rmi` on resources the agent did not create; assuming default ports are free.

## Session hand-off: `START_PROMPT.md` at the repo root

Sessions end (machine restarts, context limits). Nothing may depend on chat memory. Every project keeps **`START_PROMPT.md`** at the repository root (skeleton: 06 T17) with:
1. a paste-ready first message for a new architect session: reading order (this file's State → `ai-workspace/retro.md` → instructions → spec → plan → checklists → latest reviews), verification steps (`git`, the open phase PRs and their bases, `plan-audit.py`, `checklist-audit.py`), how to resolve pending owner decisions, how to start/resume the current phase, and the hard rules;
2. a **State** table: branch of record and head commit, phase tags, spec version, phase and what is running (link `ai-workspace/in-flight.md`), machine budget and toolchain line (exact `PATH` export), tools/connectors status, delegations in force;
3. a **Pending owner decisions** list, batched as multiple-choice questions;
4. an "if the repo looks different" section — including the crash-recovery check (08 §3) — so a stale State is detected, not trusted.

The architect updates §2/§3 at every merge and every gate and before ending a session (12 §4), committing `state: <summary>`. Implementer agents do not edit this file.

## Memory

- `ai-workspace/memory/` (or the harness's memory store) holds one fact per file with a one-line description, and an index. Store: owner preferences, standing rules given mid-project, external constraints, machine facts. Do not store what the repo already records; update a fact when it changes instead of adding a second one.
- **Memory is a pointer, never the state.** Before relying on a remembered file, version, commit or branch, check git for it (`git log`, `git ls-files`); what memory says existed may have been written to an untracked folder of an earlier session and lost.
- When the owner states a new standing rule, record it in memory (this project) and as an entry in `ai-workspace/retro.md` (for the universal instructions), and apply it to this project through its spec, plan and `ai-workspace/BUILD_RULES.md`. **`ai-workspace/instructions/` is never edited during a project** (11 §4).

CHANGELOG
- 2026-10-11 created from the Content Studio planning session.
- 2026-10-12 added shared-machine isolation (Compose project name per instance, no fixed host ports, instance script).
- 2026-10-12 added the START_PROMPT.md session hand-off convention.
- 2026-10-12 checkpoint commits every green step / ≤ 30 min, backup branches, resume-don't-restart.
- 2026-10-18 retro: append-only log format + `.gitattributes` union merge (hundreds of log conflicts in the first run); architect-merge mode for autonomous runs; backup push only when allowed (agents were denied push); push only after green check with `&&`; stepwise pushes for large binary changes; per-instance data dirs; mock-forced stack command; in-flight register; follow-up branches; hand-off includes crash check and delegations.
- 2026-10-18 review: `.gitattributes` created with the logs in planning Step 0 (ENV lines are written before any infra task); architect merges are the default and the per-task-PR mode is spelled out; clarified that agent work reaches the remote only through the architect's merge; isolation rules apply to any local-service runtime, not only Compose.
- 2026-10-18 layout: product-documents/changes/, QA/security reports and demos, tech-debt register, metrics, docs/perf.csv (union merge).
- 2026-10-18 review: tools.json and plan-review.md in the tree; START_PROMPT State at every merge.
- 2026-10-19 review 2: spec-handling steps carry the autonomy qualifier.
- 2026-12-19 v2.0 (retro 1): feature branch + one branch and PR per phase + stacked phases + a single hand-over PR, with the branch naming convention (replaces the single integration branch); PR-state check before pushing; push through the hook; times never typed; working folders tracked, `ai-workspace/` is build-time material; one tool-neutral `AGENTS.md` with pointer files and `BUILD_RULES.md`; `retro.md`, `status-page/` and `HANDOVER_PR.md` in the tree; memory is checked against git; the instructions folder is not edited during a project.
