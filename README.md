# ai-factory-instruction

The **canonical copy** of the universal instructions an AI team follows to plan, build, review and hand over a product from a build spec. Projects copy the folder from here; improvements flow back here as reviewed pull requests, and the version is bumped (see `ai-workspace/instructions/README.md`, "Keeping this folder universal").

Current version: see the first line of `ai-workspace/instructions/README.md`.

## Start a new project

1. Write the build spec. If you only have a product discussion so far, paste `ai-workspace/instructions/BUILD-SPEC-PROMPT.md` into that chat; it interviews you and writes the spec.
2. In the new repository (default branch created and pushed), copy this repository's `ai-workspace/instructions/` folder **whole and unchanged, at the same path**:
   ```bash
   git clone --depth 1 git@github.com:sbc-labs/ai-factory-instruction.git /tmp/ai-factory-instruction
   mkdir -p ai-workspace && cp -r /tmp/ai-factory-instruction/ai-workspace/instructions ai-workspace/instructions
   rm -rf /tmp/ai-factory-instruction
   ```
3. Put the spec at `product-documents/BUILD_SPEC.md`. Commit and push both. `ai-workspace/`, `product-documents/` and `docs/` must be tracked, never git-ignored: isolated agent sessions see only tracked files.
4. Decide the run settings (the "run settings" block in `ai-workspace/instructions/README.md`, "Kickoff prompts"):
   - the autonomy level (`12-autonomy-and-escalation.md` §1): L1 (you approve plan, designs and gates), L2 (you approve the plan once; recommended for a first run), L3 (spec to hand-over without stopping);
   - the run name (default `v1`) — the build happens on `feature/<run>`, one branch and one pull request per phase, and a single hand-over pull request into the default branch;
   - who merges the phase pull requests (you by default; the run never waits for a merge);
   - static analysis: a local SonarQube server at every gate is the default — have it running, with a token in an environment variable;
   - the project's hard rules.
5. Open a session with the strongest available model (Opus 5.5 or stronger) in the repository root and paste **one** kickoff prompt from `ai-workspace/instructions/README.md`: "Kickoff prompt for a new project" (L1) or "Kickoff for a fully autonomous project" (L2/L3), with the run-settings block and every `<…>` placeholder filled in.
6. Answer its batched questions. When it shows the plan (L1/L2): merge the planning pull request, then reply "Plan approved" — at L1 by pasting the "Kickoff prompt to start building". If you approve without merging, the build branches from the planning branch and does not wait. At L3 it continues on its own. From then on, follow the run on its status page (a standalone `ai-workspace/status-page/status.html`, plus a hosted page where the tool offers one).
7. To resume in a later session, paste §1 of the project's `START_PROMPT.md`, not the kickoff.
8. At hand-over, copy `ai-workspace/retro.md` out of the project (see "Improving it") before you remove the build-time folder.

These instructions cover a project started from scratch and built mostly autonomously, up to its hand-over. Continuing a project after hand-over is a separate set of instructions.

## What is in here

| Path | Content |
| --- | --- |
| `ai-workspace/instructions/README.md` | the index, the 20-rule digest, the tools table and the kickoff prompts |
| `ai-workspace/instructions/BUILD-SPEC-PROMPT.md` | the prompt that turns a product discussion into a complete build spec |
| `ai-workspace/instructions/00-…12-….md` | the standing rules: roles, repo conventions and branching, planning, execution, reviews and gates, quality rules, templates (incl. the owner status page and the retro file), writing for weaker models, resources and recovery, environment, quality system (incl. static analysis at every gate), change and release, autonomy and escalation |
| `ai-workspace/instructions/tools/` | the audit tools (plan, checklists, traceability, performance, diff review, log merge) with a self-test |

## Improving it

A project never edits its copy of the instructions. Instead, every project keeps `ai-workspace/retro.md` from its first day: the architect writes a generic, ready-to-apply proposal there at every gate, whenever the owner gives a new standing rule, and after anything surprising, and lists the open proposals in the hand-over.

The owner then collects those retro files and improves the instructions **here**:

1. Go through each learning against the current instructions and decide: include, tighten, already covered, rework, or leave out.
2. Write the agreed changes generically — no project name, product detail or project id is carried over.
3. Make them in a pull request that a fresh model cold-reads before merge, with the version line in `ai-workspace/instructions/README.md` bumped and a `CHANGELOG` line in each edited file.
4. After editing any tool: `python3 -I ai-workspace/instructions/tools/selftest.py` must print `SELFTEST: PASS`.

Origin: extracted from the first AI-built project (Content Studio, sbc-labs) after its Phase 1 retro and four fresh-review rounds (v1.3–v1.7, 2026-10-18/19). v2.0 (2026-12-19) is the first update made from a project's retro file.
