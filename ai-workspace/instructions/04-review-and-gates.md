# 04 — Phase-end review and gates

The owner's rule: implementers build; at the end of every phase a **stronger, fresh** model reviews each track's work against the spec and the checklists, fixes what is missing, and only then does the phase gate run. The same applies to any later change (a follow-up branch gets a fresh review and a full regression before its PR).

## The review

| Aspect | Rule |
| --- | --- |
| Who | one reviewer per track that had tasks in the phase; model at least as strong as the implementer (Opus-class) |
| Context | **a new agent with no conversation history** — never a model switch inside the implementer's session. It gets only: the spec, the plan, the track checklist, the phase diff, the previous phase's review (so it does not re-report closed items) |
| Scope | `git diff <previous tag>..HEAD -- <track's owned folders>`; only that track. The previous tag is the newest tag of the phase before (`phase/P<n-1>`, or its latest `-r<k>`; `phase/PD` before P0 in a UI project); the first phase of a run diffs from the commit the feature branch was created at |
| Weight | backend reviewers are usually **medium** (infra containers, no browsers, no expensive tests — the gate runs those); frontend reviewers are **heavy** (one dev server, one browser). Schedule them within the machine budget (08 §1) |
| Method | re-derive from the spec what *should* exist **before** reading the code; verify every `Do` / `Tests` / `Done when` in the diff; re-run the checks and the track's suites itself **in its own instance**; do a **live walk** of the phase's main flow in mock mode (backend: real API + worker against curl; frontend: own screenshots, light/dark, smallest and largest width, compared with the approved designs); treat ticked boxes as claims to verify, and **re-measure** any performance or resource claim (memory, timing, throughput) instead of trusting the report's numbers or rationale |
| Hunt list | spec sentences with never / always / exactly / verbatim / before / immediately; error paths; concurrency (locks, semaphores, idempotency, races between two jobs or a job and a timeout); side effects on safe methods (HEAD, range requests); paid calls in any test path, including harnesses that read a live `.env`; model output that can set prompts, URLs or parameters it was not offered; secrets leaving their provider's host; contract drift (hand-built responses); mock-only behaviour and backend-only behaviour; focus and keyboard on every dialog; placeholders; oversized files |
| Severity | S1 blocks the gate (spec violation, missing task item, absent/failing test, safety, money) · S2 must close before the next phase (contract drift, error path, missing state, parity gap) · S3 quality |
| Fix vs hand back | **Fix directly** when ≤ ~40 lines, unambiguous, inside the track's folders, keeps the check green — commit `review(P<n>/<track>): …` with a test that fails without the fix. **Hand back** anything larger, judgment-laden, cross-track or contract-changing as `<task-id>r<k>` in the track file **and** its checklist, with the options written out when the architect must decide |
| Output | `ai-workspace/reviews/P<n>-<track>.md` (06 T7): scope, commands re-run, verdict GATE-READY / BLOCKED, findings table, checklist audit ("boxes ticked without evidence"), decisions needed, notes |
| Limits | no feature work, no refactors beyond fixes, no edits outside the track's folders (except rulings the architect hands it), no paid calls, never loosen a test or schema |
| Size | if a track's phase diff exceeds ~3,000 changed lines, or a task is still in flight, split the review into parts (part 1 now, part 2 for the late tasks) rather than let one reviewer skim or wait |
| Concurrent reviewers | each brief reserves a disjoint id range for new register rows and tasks (`TD-<n>` onwards, a task-id suffix) and declares the fix scope ("fixes outside `<folders>` are handed back, not made"), so two reviewers running at once never number the same row or fix the same issue twice (06 T6) |
| Evidence files | probes, test clients and generators a reviewer or QA agent keeps are committed as text (`.txt`) or under a path the project excludes from lint, type check and coverage; the reviewer runs the check before its final commit |

**The same defect found twice.** When two independent reviewers find the same defect, treat it as confirmed, and reconcile the two fixes into one implementation that keeps both sets of tests.

**Name the suspicion.** When the architect suspects a specific weakness (a fail-open fallback, a test over a fake, a number that looks too good), the brief names the question; a named question is answered, a hoped-for discovery often is not.

**Architect rulings.** The reviewer's "decisions needed" are answered by the architect the same day as one `REVIEW ·` decisions line (accept / reject / option chosen), and the plan, contract and design files are edited to match. A ruling the reviewer can implement in ≤ 40 lines may be handed to the next reviewer or the gate fixer as part of its prompt.

**A ruling is checked before it is accepted, not after review** (the evidence rule, 05 "Process"):
- a ruling that changes how a gate metric is computed (coverage, timing, budgets) names the counter-example test that proves it does not inflate the metric — for coverage, a line that must stay uncovered;
- a ruling that changes protocol, connection, timeout or limit behaviour names the client-side test that must pass: a real client, a realistic size, repeated runs;
- a ruling that sets a number or accepts a bound cites the spec line it rests on.
A ruling without its test is recorded as "unverified" and is not handed to an implementer.

**Re-check (how a verdict changes).** A BLOCKED (track or security), NOT ACCEPTED or NOT READY verdict is never edited away. When the hand-backs are closed, the architect verifies each against its `Done when`, and appends `## Re-check <date> — <model>` to the report with the evidence (commands, counts) and the new verdict. A **fresh re-review agent** scoped to the follow-up diffs is mandatory when an S1 touched money, security or the contract, or when the report had more than two S1s; the plan reviewer (12 §2) is re-spawned on the changed plan files whenever it found S1s. A report's effective verdict is its last Re-check section, or its Verdict section when it has none; only a passing effective verdict satisfies gate step 3. **Credential and money findings are re-checked until one fresh re-check comes back clean:** each re-check tends to find a further instance of the same class, so budget for it; a third fresh re-check that still finds one is an escalation (12 §3).

Implementers close S1/S2 hand-backs before any pull-forward work. "Boxes ticked without evidence" is a process failure, named in the report.

## The gate

Gates run on the phase branch after all reviews read GATE-READY, **with no other agent running**.

- **The tagged commit has itself passed every step.** Any code change made after a gate step has started — a static-analysis fix, a one-line correction — re-runs the architect's whole re-run (step 2, from its first bullet) on the new commit. A gate is never "finished" by patching its last step. This repeat is not a gate-fixer round on the escalation ladder (12 §3) unless the gate fixer has to be spawned again.
- **Before a gate that follows late changes**, the static-analysis scan (or the lint profile that mirrors its rules) runs on the tip first; the gate starts only when it is clean, so new code does not meet the analysis for the first time at the gate's last step.
- **When the gate runs in a new place** (a fresh clone, another machine, a new script derived from the previous gate's), dry-run its setup steps once before the timed run.
- **A change request after a gate** (11 §1, post-gate changes): stop any gate already running and gate once, after the last requested change is merged.

1. **Gate fixer** (00 roles, 06 T12): a fresh strong agent, alone, in its own instance. It makes every phase spec run on the real stack: converts tests that only ran against the mock (own data via API helpers, settings restored, real-stack branches for not-yet-built features — 02 Step 5 "test strategy"); a spec that can only run against the mock (it tests mock-only fixtures or providers) stays mock-only with the reason in the decisions log; fixes integration bugs in code with a test that would have caught them, never loosens a real assertion, then proves every step below and reports per-spec times. For each gate line that names a real dependency (a store, a queue, a cache), it states which store the assertion ran against — a test over an in-memory fake does not satisfy such a line. It runs the full integration suite three times under deliberate CPU load (a busy loop on every core for the length of the run); for a flake it finds which newer rule or limit the old test now meets and gives the old test the budget it needs, never a tolerance for the new error. It runs the static-analysis scan and projects the new-code coverage from the same reports the scanner reads; a coverage or analysis scope that disagrees with the spec is a gate defect, not a coverage shortfall. Changes only tests? Fine. Changes app code? Each fix has its own commit, a progress line and a decisions line (root cause + why).
2. **Architect re-run** on freshly rebuilt images from a clean state (the project's standard up command brings everything healthy), in the architect's own instance (`instance gate`), in this order (02 Step 5 "Gate order"; adapt the names to the project's suites):
   - the check (lint, types, unit);
   - build images **one service at a time**;
   - stack E2E (through the mock-forced stack); grep the service logs for deprecation warnings and errors;
   - **wait until no background work is queued or running** (query the stack's job store) — leftover work from E2E fights the next suite for the CPU;
   - integration suite;
   - contract check;
   - stack down; **expensive tests alone** (infra containers only);
   - mock E2E with retries disabled.
   - **trace-audit** (`tools/trace-audit.py … --milestone M<k>`, k = the highest milestone this phase delivers; the final gate runs without `--milestone`): every requirement in scope has a task and a non-skipped test;
   - **performance**: measure the plan's metrics on the idle machine, append to `docs/perf.csv`, run `tools/perf-compare.py`; over budget blocks unless ruled (10 §4); a soak whose series is still rising at its last sample is not a pass (10 §4).
   - **static analysis** (10 §10, unless the kickoff said none): scan the tip with the coverage reports of the suites just run, versioned by phase; the quality gate must be green. An issue is fixed (task `S<n>.<k>`), never suppressed without a ruling — and the fix re-runs the architect's re-run from its first bullet (above).
   - A phase that delivers no milestone (PD) records `trace-audit: n/a (no milestone)`; a gate before the plan's first measurable metric records `perf: n/a (first metric at P<k>)`; a run without the analysis step records `static analysis: n/a (kickoff)` — all in the gate line, nowhere silently skipped.
   A failure that passes alone under load is still investigated: either fix the cause (wider timing margins, a missing wait, an isolation gap) as a gate-run fix, or make it deterministic before tagging. Gates are binary. A gate that still fails after a second gate-fixer round is escalated, not retried (12 §3).
3. Review reports present for every active track, GATE-READY; no S1 open; S2 closed or scheduled with an id. Where the plan schedules them: the security report SECURE-FOR-GATE and the acceptance QA report ACCEPTED, with every S1/S2 `Q<n>.<k>` fixed (10 §2–§3).
4. Checklists for the phase fully ticked, including `…r<k>` follow-ups: `tools/checklist-audit.py ai-workspace/plan docs/PROGRESS.md --phase P<n>` prints `RESULT: PASS` (every task of the phase has a progress line; an honestly open box carries a ` — ` note; roll-up lines agree with the log).
5. Owner's click-through of the phase's main flow (minutes, not hours) at autonomy L1; at L2/L3 the acceptance-QA demo recording in `ai-workspace/reviews/demos/P<n>/` stands in for it and the owner reviews asynchronously (12 §1); when the owner is away at L1 and has said to keep going, record it as deferred to the hand-over.
6. Short retro (11 §4): 2–5 `PROCESS ·` lines; metrics row in `ai-workspace/metrics.md` (11 §3).
7. **Retro file:** every learning of the phase that generalises is an entry in `ai-workspace/retro.md` (06 T27), or the gate block there says "nothing new, because …". The gate is not closed without one of the two.
8. Gate line in `docs/PROGRESS.md` (every count, the trace-audit summary, perf verdict, static-analysis verdict), status flipped in the plan's `00-README.md`, `START_PROMPT.md` State updated, the phase branch tagged `phase/P<n>` (annotated, same commit identity), pushed. A tag never moves: a re-gate after post-gate changes tags the new tip `phase/P<n>-r<k>` (11 §1). Then the phase close (03): phase PR, next phase branch, status page.

## The last phase and the hand-over

- **Before the final gate starts**, run the spec's final self-check against the tip (every `R-VER` row recorded, every dependency and version row present, every required document) and land what it finds; a documentation gap found while the gate's expensive steps run costs a restart.
- The final gate re-runs **every earlier gate** (full regression), plus whatever the spec's last milestone adds (e.g. a load test, backup/restore), and a check that the owner-run smoke scripts are listed in BLOCKERS.
- Owner-facing docs (README, run and cost instructions) are read against the code at the final gate: every safety or cost statement must match what the guards actually do. A cost warning written before a later guard landed was wrong in the first project.
- The hand-over (06 T15) goes to the owner as `ai-workspace/HANDOVER_PR.md`, which becomes the description of the final PR (01 "Branching"): what was built, the final gate table, safety fixes found by reviews, owner to-dos (review the README, click through, run paid smokes, open decisions), the open `retro.md` proposals, what to copy out of `ai-workspace/` before removing it, known notes, where to look.
- **Fresh-clone bring-up:** a fresh agent (light/medium) clones the repository into a new directory and, following only the README, brings the product up in mock mode in a new instance, runs the check and the main flow. Any step the README does not say is S1; the first project's environment surprises (09) would otherwise reach the owner. A light version (install, start, smoke) also runs at the **first gate that ships the README's start modes**: README rot is cheapest to catch when the README is first written.
- **Dependencies at hand-over:** re-check outdated packages and the repository's dependency alerts on the hand-over tip, not only on the default branch; list what is behind and why (05 "Boundaries", release age).
- **Leave nothing running:** stop the watchdog; stop every agent of the run; confirm with the process list (`ps`) that no process of the run remains — shells and wait loops included — as well as no container and no lock (08 §4a). "Nothing running" is said only after that check.

## Per-task review (continuous)

Separate from the phase review: the architect reads every agent diff against the task block before merge (03 "Merging"). This catches drift early; the phase review catches what the per-task read misses.

CHANGELOG
- 2026-10-11 created from the Content Studio planning session.
- 2026-10-12 reviewers and gate runs use their own Docker instance.
- 2026-10-18 retro: reviewer weight classes and live walks; previous review as input; expanded hunt list (HEAD side effects, live `.env` in harnesses, model-controlled parameters, secrets to other hosts, focus); fix-with-a-failing-test rule; split reviews when tasks are in flight; same-day architect rulings; the gate fixer as gate step 1; architect re-run order (images one at a time, wait for idle, expensive tests alone); load flakes investigated, not waved through; checklist audit at gates; deferred click-through; last-phase full regression and hand-over.
- 2026-10-18 review: reviewers re-measure performance/resource claims; mock-only-by-design specs recorded instead of forced onto the stack; architect re-run starts from a clean state and adapts the step names; last-phase extras come from the spec; owner-facing docs checked against the guards; fixed the test-strategy reference.
- 2026-10-18 gate adds trace-audit and performance checks, security and QA verdicts where scheduled, demo review as a click-through option, a short retro and metrics row.
- 2026-10-18 click-through per autonomy level; a third gate-fixer round is an escalation.
- 2026-10-18 review: Re-check procedure for verdicts; trace-audit milestone rule; binary checklist-audit; fresh-clone bring-up at the final gate; stack-neutral wording.
- 2026-10-19 review 2: effective-verdict rule; n/a records for trace-audit and perf at early gates; checklist-audit --phase at step 4.
- 2026-12-19 v2.0 (retro 1): reserved id ranges and fix scope for concurrent reviewers; evidence files as text; reconcile a defect found twice; name the suspicion; rulings carry their counter-example or client-side test; credential and money re-checks until clean (three, then escalate); gates run on the phase branch; any late change re-runs the whole gate; scan before a gate after late changes; dry-run a gate in a new place; post-gate requests gate once; gate fixer states the store, runs under load and projects coverage; static-analysis gate step; retro-file step; tags never move; final self-check before the final gate; early fresh-clone bring-up; dependency re-check and process check at hand-over.
