# 11 — Change requests, releases and deployment, factory metrics, retros

A product keeps changing after the first plan. Without a defined path, mid-build spec changes arrive as chat messages, land half-way, and leave the plan, contract, designs and tests disagreeing. And anything that is deployed needs a release discipline the local-only build never exercised. This file covers both, plus how the factory measures and improves itself.

## 1. Change requests (CR)

**Any change to product behaviour after the plan is approved** goes through a change request — whether the owner asks in chat or an agent finds the spec wrong. Clarifications that change no behaviour (typos, wording, a missing default that the code already uses) are a spec patch version without a CR.

1. **Capture:** the architect writes `product-documents/changes/CR-<nnn>.md` (06 T20) from the owner's words: what, why, priority, and the owner's exact request quoted. Agents never edit the spec directly for a behaviour change.
2. **Impact analysis** (architect, appended to the CR): affected requirements (R-ids added, changed, removed); spec sections; contract endpoints, DTOs, events and the mock; data model and migrations; designs needing re-approval; tasks already done that must change (become `<id>r<k>`), tasks pending that change, new tasks; tests to change first; effect on the current phase's gate; estimate in phase-days from measured pace; risks; a recommendation (do now / next phase / later).
3. **Decision:** the owner approves, defers or rejects (one multiple-choice question, recommendation first). At autonomy L2/L3 (12 §1) the architect decides CRs that add, remove or change no requirement or `Accept:` criterion and affect neither cost nor data retention (wording, a limit within the spec's stated range, a missing default), recording them as owner-delegated; every other CR goes to the owner (and stops the run per 12 §1).
4. **Apply** (only after approval, in this order): spec new version with a changelog line citing the CR; requirement ids updated; contract and mock in one contract change; designs re-approved if screens change; plan tasks reopened or added with `Covers:` the affected R-ids; checklists regenerated; `plan-audit.py` and `trace-audit.py` pass. The CR file gets a final "Applied in spec v<x>, tasks <ids>" line.
5. **Timing:** an approved CR lands in the next batch, not in the middle of a running agent's task; a safety or money S1 may interrupt. A CR never silently weakens a gate.
6. **Post-gate changes** (late owner scope is normal near hand-over): when the phase whose gate just passed has no successor branch yet (normally the last phase), build the requests as tasks on that phase branch — once the next phase branch exists they are tasks of the current phase instead (01 "Branching"); have a fresh agent review the new tests; **stop any gate that is already running and gate once, after the last requested change is merged**; tag the new tip `phase/P<n>-r<k>` (the earlier tag stays — tags never move); update the phase PR and the hand-over text. Before that gate starts, run the static-analysis scan on the tip (04 "The gate").
7. **A spec clarification that changes no requirement and no public contract** (error codes, schemas, metric and event names) — for example a security finding that changes a mechanism — is ruled owner-delegated at L2/L3 with a changelog entry and a decisions line, fixed inside the phase before a later phase can amplify it, and called out in the phase PR.

## 2. Releases and deployment (when the spec has a deploy target)

The plan adds a **release phase template** for any product that runs anywhere but the owner's machine:

- **Environments:** local (mock), staging (production-like, test data), production. Configuration per environment from the environment, never from code; secrets from the platform's secret store, never from the repo; the mock mode is impossible in production (startup refuses).
- **Versioning:** semantic versions; a user-facing `CHANGELOG.md` per release written from the progress and decisions logs (what changed for users, not task ids); images and artifacts tagged with the version and the commit.
- **Database migrations:** forward-only and **backward compatible for one release** (expand → migrate data → contract in a later release), so the previous app version still runs against the new schema during a rollout or rollback. Every release rehearses the upgrade on a copy of the previous release's database snapshot. A backup is taken immediately before migrating production.
- **Release checklist** (per release): the gate for the release passed; trace-audit and perf-compare clean; security review done for the release scope; changelog written; migration rehearsed; rollback tested on staging (previous image tag + restore point); staging smoke run (the owner runs any paid smoke); monitoring and alerts in place for the new paths; the owner approves the release.
- **Rollout and watch:** deploy to staging, smoke, then production; watch error rates and key metrics for an agreed period; feature flags for risky features so they can be turned off without a redeploy.
- **Rollback:** a documented, tested command path (previous version + database restore point if a migration cannot be reversed) that the owner can run.
- **Hotfixes:** branch from the release tag; a CR-lite (problem, fix, risk); review by a fresh reviewer; the regression subset for the affected area; release as a patch version; merge back into the current feature branch (or the default branch after hand-over).
- **Operations hand-over:** a runbook (how to start, stop, back up, restore, rotate keys, read logs, common alerts and what to do).

## 3. Factory metrics (so the owner can tune cost and quality)

Recorded per phase in `ai-workspace/metrics.md` (one row per closed phase; template: 06 T9 "Metrics row"):

| Metric | Source |
| --- | --- |
| wall-clock duration, from phase start to tag | progress log |
| agents run, per role and model | in-flight register history |
| cost by role (architect, reviews/security/QA/gates, implementers) and by model | **the session transcripts**: every model call's usage, de-duplicated by request id, priced at list prices — the architect's own session included. Never the totals agents report at the end of a run: they leave out the cached context each call re-reads and understate the real cost many times over. The project keeps a small script for this in `ai-workspace/status-page/` |
| the architect's share of spend and its context growth per phase | the same measurement; when its per-turn cost climbs, a compaction at the phase boundary is due (12 §4) |
| static-analysis result per gate (quality gate, new-code and overall coverage, issues fixed) | the server's API (10 §10) |
| review findings per track, by severity (S1/S2/S3), and fixed-by-reviewer vs handed back | review reports |
| QA bugs by severity; security findings by severity | QA / security reports |
| gate-fix commits (integration problems the mock hid) | gate-fixer report |
| crashes, restarts, duplicate agents | decisions log `ENV` / `PROCESS` lines |
| requirements covered / tested; perf metrics over budget | trace-audit, perf-compare |

Use them: many S1/S2 findings for one implementer model → stronger model or smaller tasks for that track; many gate fixes → more real-stack testing earlier; long phases → smaller batches or a bigger machine. Report the trend at each gate (00 "Communication rules", status reports).

## 4. Retros

The retro is a continuous record, not an event at the end. It lives in **`ai-workspace/retro.md`**, created in planning Step 0 (02) with the header and entry format of 06 T27, and holds only learnings that generalise — what should change in these instructions or their tools so the next project starts better. It is not a diary and not the project's decisions (those stay in the decisions log).

- **The architect writes an entry:**
  - at every gate (04 "The gate", step 7) — the gate is not closed without the phase's entries or a "nothing new, because …" line;
  - the same day the owner gives a new standing rule;
  - after anything surprising: a crash, a wrong assumption, a tool bug, a near miss with real resources, a ruling that turned out wrong, an estimate that was far off.
- **Each entry is generic and ready to apply:** what happened, the learning, and the proposed change as a file and section of these instructions with the text to add. Project names, product details and project ids stay in the "what happened" line only, so the proposal can be lifted as it is.
- **During a project, `ai-workspace/instructions/` is never edited.** A new owner rule or a learning is recorded in `retro.md` and applied to *this* project through its spec, plan, `ai-workspace/BUILD_RULES.md` and `START_PROMPT.md`. The owner curates the canonical instructions afterwards; edits made inside a project diverge from the canonical copy and are lost.
- **After every gate — a short retro** (the architect, ~10 minutes): what slowed us down, what broke, what a rule would have prevented. Write 2–5 `PROCESS ·` lines in the decisions log, and the entries above. Apply project-level fixes to the plan immediately.
- **At hand-over — the final retro:** the outcome in numbers (duration against estimate, cost by role, gates and attempts, tests, defects found by fresh reviewers); what worked and should be kept; what was missed; and an index of every open proposal by target instruction file, so the instructions can be updated file by file. The open proposals are listed in the hand-over (06 T15), and `retro.md` is the first thing to copy out before `ai-workspace/` is removed.
- **In the canonical repository:** the owner goes through the collected retro files, decides entry by entry what to include, and the change is made in a reviewed PR (a fresh model cold-reads the folder before merge), with the version bumped (README "Keeping this folder universal").

CHANGELOG
- 2026-10-18 created from the Phase 1 retro discussion: change-request process with impact analysis, release/deployment template (environments, expand-contract migrations, rehearsal, rollback, hotfixes, runbook), factory metrics, per-gate and per-project retros.
- 2026-10-18 CR decisions per autonomy level.
- 2026-10-18 review: CR delegation wording matches 12 §1; metrics row template; reference fixed.
- 2026-12-19 v2.0 (retro 1): post-gate changes gate once and tag `phase/P<n>-r<k>`; owner-delegated spec clarifications that change no requirement and no public contract; cost measured from transcripts with the architect counted; static-analysis metrics; §4 rewritten around `ai-workspace/retro.md` — written at every gate, on every owner rule and after surprises; instructions never edited during a project; final retro and open-proposal index at hand-over.
