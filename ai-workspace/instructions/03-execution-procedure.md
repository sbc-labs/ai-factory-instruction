# 03 — Execution procedure (running the phases)

## Set-up (once, after plan approval)

1. Create the feature branch `feature/<run>` from **the commit that holds the approved plan** — the default branch's tip when the planning PR is merged, otherwise the planning branch's tip; never wait for that merge (01 "Branching") — then the first phase branch `build/<run>/p0` (or `…/pd`) from it; push both (the only push the feature branch ever gets); the architect's session works on the phase branch (in its own worktree when sessions are isolated). If the kickoff prompt and the written plan disagree on anything (branch names, who merges, rules added at kickoff), the first commit aligns the plan with the kickoff.
2. Apply the approved (or owner-delegated, 12 §1) spec amendments as a new spec version; commit on the phase branch — like every spec, plan and docs change from now until the hand-over.
3. Set the plan's `00-README.md` status table to the first phase "in progress", with the models and the machine budget (08 §1).
4. Start the watchdog (08 §6) and record the autonomy level (12 §1), who merges phase PRs and whether per-task PRs are in force (01 "Branching") in the decisions log and START_PROMPT State.
5. **Build the owner status page** (06 T26) from the plan and the tracking files, before the first implementer is spawned: the standalone `ai-workspace/status-page/status.html` with its generator and data, committed; also published as a hosted live page where the harness offers one (one address for the whole run). Tell the owner the file path and the link.

## Per phase

```
spawn implementers within the budget ─▶ each commits per green step ─▶ architect reviews each diff, merges, pushes
  ─▶ phase reviews (04) + security review when in scope (10 §3) ─▶ follow-ups closed
  ─▶ acceptance QA (10 §2) ─▶ Q-fixes ─▶ hygiene tasks H<n>.<k> (10 §6)
  ─▶ gate fixer (heavy slot) ─▶ architect gate re-run (whole machine; trace-audit, perf-compare, static analysis)
  ─▶ short retro + retro.md entries + metrics row (11) ─▶ tag ─▶ phase close (below) ─▶ next phase
                                                                  (overlaps on larger machines: 12 §5)
```

### Phase close (after the gate passes; the run does not wait for the owner)

1. The gate's last step has tagged the gate-passed tip `phase/P<n>` and pushed the branch and the tag (04 "The gate", step 8).
2. Open the phase PR (01 "Branching"): base = the previous phase's branch while its PR is open, otherwise `feature/<run>`; the body is the gate report (06 T14 fields, review verdicts, decisions taken on the owner's behalf in this phase).
3. Create the next phase branch `build/<run>/p<n+1>` from the tagged tip and continue on it; steps 4–7 are committed there. **After the last phase there is no next branch:** commit the final status page, the final retro and `ai-workspace/HANDOVER_PR.md` to the last phase branch as documentation-only commits while its PR is open (no re-gate, the tag stays; 01 "Branching").
4. Check the earlier phase PRs: retarget any whose predecessor has been merged; turn new review comments into follow-up tasks `<id>r<k>` of the current phase; if phase PRs are delegated, merge them in order.
5. Refresh the status page (06 T26: every section from its source, rebuilt, checked, `status.html` committed, republished to the same address) and send the owner the 3–5 line what-changed note.
6. Stop every agent of the closed phase and confirm none of its processes remains (08 §4a).
7. Tell the owner "phase P<n> is closed — a good moment to compact" (12 §4), without pausing.

### Spawning implementers

- **Within the machine budget** (08 §1): at most the budgeted number of agents, heavy slots and stacks. Prefer pairing one heavy agent (e.g. frontend with a browser) with one medium (e.g. backend with infra containers only). Register every agent in `ai-workspace/in-flight.md` when it is spawned, with the start time written by the clock inside the command that writes the line (06 T16) — never typed.
- **Push the register line only after the agent has fetched.** A tracking commit pushed between "the brief says HEAD is `<sha>`" and the agent's fetch moves the tip past the base it was told to expect. The brief's base check therefore reads: "HEAD is `<sha>`, or a later commit whose only changes since `<sha>` are under `ai-workspace/` or `docs/`" (06 T5).
- **One agent per track per batch** by default, each in its own git worktree/branch. Never more agents than independent streams of work; no swarm. A batch is a run of consecutive tasks of one track (e.g. B4.1–B4.6); keep batches to a few hours so reviews stay small.
- **Parallel implementers on one track** — allowed only for task groups the plan marks independent (02 Step 4), within the budget:
  1. before spawning, list each task's `Owns:` files and group the tasks so that two groups share only composition or wiring files;
  2. each brief names those shared files and says "additive edits only — add, never reorder or reformat";
  3. each brief says "before your final check, fetch and merge the phase branch if it moved (no rebase, no force)";
  4. after the second merge the architect runs the full check on the combined tip, not only each branch's own check;
  5. a merge-time size or quality finding becomes a small `r` task for whichever slot is idle, in parallel with the next batch, provided the two share no files.
- **Each agent is its own container instance** (`01` "Shared-machine isolation"): it runs `instance <name>` before any container command and `instance down` when finished.
- Models per `00-operating-model.md`.
- The kickoff prompt follows `06-templates.md` T5 exactly: the **hard-limits block** (weight class, budget, instance, PIDs only, checkpoint rule, push rule, paid-API rule), setup (sync to the phase-branch tip and verify the commit, install, `PATH` line, commit identity and trailers), the reading list, the ordered task list with the stop point, and the final report contents. Weaker models follow what is written, so write it all.
- **Duplicate guard:** the first step of every implementer is the check in 08 §4 (does any branch already hold commits for my task ids?).
- Implementers report per batch (commits, counts, deviations, what other tracks must change). A report that says "contract ready" or "X landed" is the architect's cue to merge it promptly so a waiting track can continue.

### Merging (the architect, every time)

1. Read the agent's report; run `tools/diff-review.py` on its branch (ownership, banned patterns, oversized files, binaries); read the diff against each task's `Do` / `Tests` / `Done when`. (Per-task-PR mode, 01 "Branching": the same steps, with the review written into the PR and the merge done by whoever the mode names.)
2. Merge with `--no-ff` (or `--ff-only` when the branch is a straight continuation). Log conflicts resolve with the union driver or `tools/log-union-resolve.py`; anything else is resolved by reading both sides.
3. Record rulings for everything the report asked (deviations accepted or not, contract changes approved, hand-backs created with ids, follow-ups folded into later tasks) as one `ARCHITECT ·` or `REVIEW ·` line in the decisions log, and edit the plan/contract/checklists accordingly (regenerate checklists; `plan-audit.py` must PASS).
4. Run the check **yourself on the merged tip** — an agent's "green" is a claim, and an exit code printed after a pipe is the pipe's, not the command's; push only if green (`check && git push`), through the pre-push hook (01 "Commits and pushing"). Before pushing to a branch that has a PR, check that the PR is still open (01 "Branching"). After a merge that touches the contract package or lands work from two tracks, also run the mock E2E subset for the affected flows on the phase-branch tip, so contract/mock drift is found at the merge, not at the gate. After a merge that adds or grows source files, run the coverage command with the project thresholds on the merged tip, not only the fast check; and grep the merged diff for the static-analysis rules mirrored in the lint or in `tools.json` `banned` (10 §10) — a rule on the avoid list must not wait for the gate to be found.
5. Update `in-flight.md` and `START_PROMPT.md` §2 (one `state:` commit; times from the clock or git, never typed — 01); tell any waiting agent what landed (one short message: what, where, what to do next).
6. **Stop the agent** whose work is now merged (the harness's stop tool) — a finished agent can leave shells and wait loops running for hours (08 §4a).
7. Merge a single finished task **mid-batch** when another track is blocked on it; do not wait for the batch to end.

**Spec tables that a test parses** (event names, metric names, schemas, variable lists): the spec edit and the code change land in one commit. The architect hands the exact spec edit to the implementer instead of pushing a spec-only change the contract test would reject.

### Parallel-safety rules (enforced, not advisory)

- **Contract freeze:** endpoints tagged `Frozen: P<n>` change only via a contract change approved by the architect that updates the schema package, the contract document and the mock in one go. Additive changes are allowed any time but still go through the contract owner (02 Step 3).
- **Ownership:** a diff touching folders outside its track is questioned; the only accepted exceptions are named in the task, a ruling, or a minimal stopgap the report calls out (e.g. a one-line mock fill so the other track still compiles).
- **Mock-server parity:** every endpoint the frontend uses has a mock handler that behaves like the backend (02 Step 3). Behaviour that exists only in the mock is a bug.
- **Contract test:** an automated check that every route serialises through a shared schema; part of `check`.
- **Pull-forward:** a track with no remaining tasks pulls its own next-phase first task, provided its contract slice is frozen and the budget allows; a pulled-forward task that changes runtime behaviour (startup, configuration, routes) waits for the current phase's end-to-end tasks or lands together with what it needs (02 Step 4). Nothing else.
- **Phase branch always runnable** in mock mode via the project's standard up command.

### When an implementer is blocked or idle

Per the playbook: ambiguity → simplest spec-consistent choice + decisions entry; missing contract field → request to the contract owner; cross-track need → BLOCKERS; third-party drift → follow current docs + decisions entry; nothing to do → stop and report. Never skip a failing test, loosen a schema, or comment out a check. A permission denial is reported, never worked around; a sandbox's refusal of a command's *form* may be split into plain commands or put in a script file (05 "Process" says how to tell the two apart).

**While a task waits on the owner**, the rest of the phase keeps moving to the gate: finish every independent task, run the phase reviews, and run a pre-gate fixer over every gate line except the blocked one, so that the owner's answer unlocks only the blocked task, its re-check and the final gate run. State the blocked requirement as the only gap.

### Design agent (UI projects)

- Spawned first, at the start of the Design phase PD, alongside design-independent foundation work (within the budget); strong model; owns `ai-workspace/design/**` and the design tool; never edits app code; the **only** agent allowed to call the design tool's connector.
- PD closes with a design review pass (what each approved screen displays → contract findings), the contract DTOs finalised, and the owner's (or delegate's) "design finalised"; only then do frontend screen tasks start.
- Works screen by screen: markdown spec → planned, batched publish → approval request → stop; revisions only after feedback, batched.
- Keeps the connector budget ledger (connector mode); stops at the soft cap and tells the design authority; never crosses the hard stop.
- Implementation deviations from approved designs are proposed by the frontend in `approvals.md`, accepted or rejected by the design authority with a dated line; the frontend reviewer checks screens against the approved design plus accepted deviations.

## Rate-limited external tools (general rule)

Any connector with a quota (free MCP tiers, API trial limits) gets, in the plan: the limit, a soft cap (~70 %) that triggers an owner notification, a hard stop (~90 %) that is never crossed, a ledger file logging every call **before** it is made with a running per-period total, batching rules, and a no-peeking rule. Agents never discover a quota by hitting it.

## Money and external services

- All development, tests and gates run in the project's offline/mock mode. No paid API is called by any agent, ever, including "just to check".
- Live adapters are built from the provider's current official docs and tested against fakes (local fake servers bound to localhost, injected fetch); record doc URLs and dates.
- Scripts that exercise live services are written, type-checked, refuse to run without an explicit flag (e.g. `--yes`), print the expected cost, and are **left for the owner to run**, listed in BLOCKERS with exact commands.
- CI that costs minutes is proposed to the owner, not enabled by default.

## Reporting to the owner

- At every gate: tasks shipped, review verdicts, gate results table, open BLOCKERS, what the next phase starts with, and an updated estimate (00 "Communication rules", status reports).
- Between gates: when blocked on the owner, when a decision would change scope, when the watchdog found something wrong, or when asked.
- Status lives in the owner status page (06 T26), the plan's `00-README.md` status table, `docs/PROGRESS.md` and `START_PROMPT.md`; the owner should be able to see progress without asking. The status page is refreshed at every gate (phase close, step 5) and on every status request — every section from its source, even when only the design changed — and never by replaying earlier refresh scripts: each refresh reads the current data file and writes the next state from the sources of record.
- At the end of a run: the hand-over text committed as `ai-workspace/HANDOVER_PR.md` (06 T15) with the command that opens the PR from `feature/<run>` into the default branch (01 "Branching").

CHANGELOG
- 2026-10-11 created from the Content Studio planning session.
- 2026-10-11 added the design agent and the rate-limited external tools rule.
- 2026-10-11 design agent starts in phase PD (design first); PD closes with contract finalisation.
- 2026-10-12 each agent runs as its own Docker instance (namespaced containers, volumes, ports).
- 2026-10-12 size agent concurrency to the machine RAM (two crashes from memory exhaustion on a 9 GB machine).
- 2026-10-18 retro: budget and recovery moved to 08 and referenced; batches, in-flight register, duplicate guard, kickoff hard-limits block; the architect's merge routine (diff-review tool, union logs, rulings line, green-check push, mid-batch merges to unblock tracks, relaying "landed" messages); ownership exceptions; design-deviation acceptance; live adapters against fakes; smoke scripts need an explicit flag and print costs; end-of-run hand-over.
- 2026-10-18 review: merge routine notes how it applies in per-task-PR mode.
- 2026-10-18 per-phase diagram matches 02 Step 4 (security, QA, hygiene, retro); set-up records the autonomy level.
- 2026-10-18 review: integration branch from the planning tip; mock E2E subset after contract or cross-track merges; heading reference fixed.
- 2026-10-19 review 2: hygiene ids `H<n>.<k>`; owner-delegated amendments.
- 2026-10-19 review 3: designer reports to the design authority.
- 2026-12-19 v2.0 (retro 1): set-up creates the feature branch and the first phase branch and builds the owner status page; new "Phase close" (tag, phase PR, next branch from the tagged tip, retargeting, status refresh, stop agents, compaction notice); register line after spawn with clock times and a tolerant base check; parallel implementers on one track (five rules); merge routine re-runs the check itself, checks the PR state, pushes through the hook, runs coverage and the mirrored analysis rules, updates START_PROMPT and stops the agent; spec tables change with the code; pull-forward tightened; refusal kinds; keep the phase moving while one task waits on the owner; status-page refresh rule; hand-over as a committed file.
