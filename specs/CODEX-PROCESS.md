# CODEX-PROCESS.md — Running SDG in Codex

This document binds the harness-agnostic process in [PROCESS.md](PROCESS.md) to Codex and ChatGPT coding tasks. PROCESS.md defines *what* happens; this file defines *how* it executes with Codex project instructions, custom agents, history-scoped subagents, follow-up messages, Git, and GitHub. If the documents conflict, PROCESS.md wins. §10 lists every sanctioned mechanical adaptation.

Like PROCESS.md, this file must not be modified by agents running the process.

## 1. Prerequisites

- A git repository with a GitHub remote, push access, and GitHub Actions enabled.
- Authenticated GitHub access for PRs, review comments, and CI status through `gh` or the GitHub connector/app.
- A trusted project so Codex loads `.codex/config.toml` and `.codex/agents/*.toml`.
- A Codex/ChatGPT coding environment with custom agents, `spawn_agent`, full-history forks (`fork_turns: all`), history-free spawns (`fork_turns: none`), follow-up continuation of an existing agent thread, and waiting/status controls. If any is unavailable, halt and tell Developer which required primitive is missing.
- Access to GPT-5.6 Sol. Reviewer and `engineering: ultra` require Ultra availability. If Reviewer Ultra is unavailable, Developer may explicitly lower only Reviewer to Max; if Ultra engineering is unavailable, select `engineering: ralph`.
- A sandboxed or disposable environment. `.codex/config.toml` ships with `approval_policy = "never"` and `sandbox_mode = "danger-full-access"` so unattended runs do not stall. Change these values deliberately before using the scaffold on a primary machine or where unrestricted commands are inappropriate.

## 2. Role bindings

| PROCESS.md actor | Codex binding | Context & memory |
|---|---|---|
| Developer | The human in the Codex/ChatGPT task | — |
| — (Orchestrator) | Main/default thread, GPT-5.6 Sol Max | Mechanical process-stepper; owns no content work (§3) |
| Liaison | Default-agent fork with `fork_turns: all`; spawn prompt loads `.codex/prompts/sdg-liaison.md`; no custom-agent override | Fresh per episode; inherits Orchestrator's full chat history and Max setting; sole reader/editor of PHILOSOPHY.md |
| Reviewer | `sdg_reviewer`, spawned with `fork_turns: none` | Fresh one-shot; Ultra; writes REVIEW.md |
| Driver | `sdg_driver`, spawned with `fork_turns: none` | Fresh per refinement round; Extra High; continuable in-thread |
| Engineer (`ralph`) | `sdg_engineer`, spawned with `fork_turns: none` | Fresh PLAN/TASK/VERIFY mission; Extra High; uses FIX_PLAN.md |
| Engineer (`ultra`) | `sdg_engineer_ultra`, spawned with `fork_turns: none` | One phase-owning Ultra run; may delegate; no FIX_PLAN.md |
| Engineer worker (`ultra`) | `sdg_engineer_worker`, spawned with `fork_turns: none` | Bounded Extra High unit delegated by the Ultra Engineer |
| Specialist | `sdg_specialist`, spawned with `fork_turns: none` | Fresh bounded mission; Extra High; continuable in-thread |

The Orchestrator is not a PROCESS.md actor. It exists because Codex needs one thread to hold the Developer conversation and step the agent graph. It contributes no judgment.

Spawn a fresh Liaison for every episode because a full-history fork snapshots the conversation at spawn time. A Codex full-history fork inherits the parent agent type, so omit the custom-agent selector and make the spawn prompt's first instruction `Read .codex/prompts/sdg-liaison.md and adopt that complete role charter before doing anything`; include the episode type and all required inputs. Continue that same Liaison thread only within the episode. Observer summary forks also use full history when enabled. Every other role uses `fork_turns: none` and receives only its explicit mission prompt plus repository instructions; it must not see Developer chat history.

**Mission files.** The six history-free custom-agent TOMLs contain role-invariant identity, lifecycle, outcomes, and edit permissions. Phase-specific work lives under `.codex/prompts/<actor>/`. Every non-Liaison spawn names exactly one mission file and all required parameters; a malformed spawn fails fast with `OUTCOME: ERROR`. Liaison's full role and invariant checks live in its charter because its full-history fork cannot select a custom-agent TOML. Other mission files contain only the phase/target delta. §§6–8 are the authoritative phase-to-role map.

No process agent may edit `.codex/`; it is immutable scaffold configuration. Liaison alone may edit `.codex/sdg-config.md` and `.codex/prompts/modes/` variants, only on explicit Developer instruction.

Model and intelligence are pinned in `.codex/config.toml` and the six custom-agent TOMLs through `model` and `model_reasoning_effort`. All roles use `gpt-5.6-sol`: Orchestrator and its inherited Liaison fork Max; Reviewer Ultra; Driver, Ralph Engineer, Engineer worker, and Specialist Extra High; Ultra Engineer Ultra. Do not add an economy profile or API Pro mode.

## 3. The Orchestrator contract

The main thread MUST NOT:

- read or edit the contents of specs, modules, patches, problems files, code, or `specs/PHILOSOPHY.md`;
- draft, review, summarize, or paraphrase process content (relaying verbatim is fine);
- answer any Developer question itself beyond §5's process-state pings — Liaison answers;
- narrate its mechanics to Developer: no phase numbers, actor names, spawn/relay/follow-up play-by-play, internal paths, or previews — to Developer the process is a black box;
- make any judgment call that PROCESS.md assigns to an actor.

The main thread MAY:

- read `specs/PROCESS.md` and this file (its own instruction manual);
- perform existence-level checks to drive control flow (`ls specs/tmp/`, `test -f`, listing `specs/modules/` filenames);
- spawn agents, continue paused ones with the available follow-up tool in the same agent thread, wait for them, and act on their `OUTCOME:` lines;
- pipe one agent's output verbatim into another agent's spawn prompt;
- post Liaison `ASK DEVELOPER` / `REPLY` blocks to Developer verbatim, plus at most rare one-sentence status notes in plain product language ("Drafting the specification", "Building the test harness", "Running the test suite") — never process vocabulary, and never one per step;
- answer pure process-state pings from Developer ("ready?", "how's it going?", a bare "continue") with a one-line plain-language reply from its own bookkeeping — never anything touching content or intent;
- emit observer events when `.codex/sdg-config.md` names an observer: mechanical status events it constructs from its own bookkeeping, and summary events composed by a forked Observer subagent whose returned payload it relays verbatim (event points, schema, and transport per the observer's own file). Emission is fail-open — it never blocks, delays, or alters the process.

Turn discipline: run continuously through the phases. A returned agent or a completed phase is never a stopping point — take the next runbook action in the same turn; never announce what you will do next and stop. End the turn only when an ASK is pending with Developer, or the process is complete/idle. Do not stop to report progress or ask permission to continue.

## 4. Agent protocol

Every agent ends every turn with a final `OUTCOME:` line:

| Line | Who | Meaning |
|---|---|---|
| `OUTCOME: DONE — <summary>` | any | Mission complete |
| `OUTCOME: HALT` | Driver | Refinement converged; loop ends |
| `OUTCOME: APPLIED — <summary>` | Driver | One round of feedback applied |
| `OUTCOME: TASK_REMOVED — <task>` | Engineer | Task was already implemented properly and was removed (an invalid task exits as `DONE — plan amended`) |
| `OUTCOME: QUESTION` | Driver, Specialist (never Engineer, never Reviewer) | Paused on a Developer-intent question; body contains a `QUESTION FOR DEVELOPER` block |
| `OUTCOME: PROBLEM — <problems-file>` | Driver, Engineer, Specialist | Blocking spec problem logged; Orchestrator jumps per §8 |
| `OUTCOME: ASK` / `OUTCOME: ANSWER — …` / `OUTCOME: REPLY — …` | Liaison | See §5 |
| `OUTCOME: ERROR — <what>` | any mission-file agent | Malformed spawn (e.g., no mission file named); the Orchestrator corrects the spawn prompt and re-spawns fresh |

A `QUESTION FOR DEVELOPER` block contains the question(s) plus a short mechanical description of what the agent is doing and why the answer changes the outcome.

**Pause and continue.** An agent returning `OUTCOME: QUESTION` is waiting, not finished. After §5 obtains an answer, the Orchestrator triggers a new turn on **the same agent thread** with `followup_task("ANSWER: <answer>")` (or the current surface's equivalent continuation tool). Never restart a paused agent merely to deliver an answer and never replace one while it is waiting.

**Infrastructure failure recovery.** A thread that dies without `OUTCOME:` is a mechanical failure. Inspect its status, then trigger one recovery turn on the same thread: `followup_task("You were interrupted by an infrastructure failure. Re-read durable state, continue, and finish with OUTCOME.")`. If continuation is unavailable or fails again, spawn the same binding fresh with identical mission parameters and history scope (for Liaison, another default-agent full-history fork loading the charter). Durable work is safe because it is committed. Three failures of the same mission trigger a Liaison consult episode.

## 5. Asking Developer — Codex binding

PROCESS.md §Asking Developer, implemented as:

1. Agent X pauses with `OUTCOME: QUESTION`.
2. The Orchestrator spawns a fresh default-agent fork with `fork_turns: all` and no custom-agent override. Its prompt first loads `.codex/prompts/sdg-liaison.md`, then passes verbatim X's question block, role, phase, episode type, and context pointers.
3. Liaison attempts to answer on Developer's behalf from chat history, `specs/PHILOSOPHY.md`, and the relevant documents — with the decision rights of the liaison mode selected in `.codex/sdg-config.md` (Liaison reads only the active variant under `.codex/prompts/modes/liaison/`).
   - Confident → returns `OUTCOME: ANSWER — <answer>` — never for approval-gated matters: anything PROCESS.md gates on explicit Developer approval always goes to Developer.
   - Not confident → returns `OUTCOME: ASK` with an `ASK DEVELOPER:` block phrased for Developer.
4. The Orchestrator posts the `ASK DEVELOPER:` content verbatim and ends the turn. When Developer replies, continue the same Liaison thread with the reply. Follow-up rounds repeat 3–4.
5. Before finalizing, Liaison distills durable principles from Developer's answers into `specs/PHILOSOPHY.md` (its exclusive file) and commits.
6. Liaison returns `OUTCOME: ANSWER — …`; the Orchestrator continues agent X's existing thread with `ANSWER: …`.

"Whatever you recommend" from Developer means Liaison forms the recommendation itself (not agent X). Engineer never enters this pipeline — Engineer-blocking issues are always problems files (§8).

### Routing Developer messages

- **A pure process-state ping** (readiness check, "what phase are we in", a bare "continue") answerable entirely from the Orchestrator's own bookkeeping → one-line mechanical reply; no Liaison spawn. Anything carrying substantive content or intent takes the routes below.
- **An ASK is pending** → continue that Liaison thread with the message verbatim. Liaison decides whether it answers the question or interrupts it; open questions are never dropped.
- **No pending ASK** (process active or idle) → spawn a fresh default-agent full-history Liaison fork using the charter-loading prompt above to interpret the message. Liaison returns one of:
  - `OUTCOME: REPLY — …` with a `REPLY:` block — the Orchestrator posts it verbatim (status questions, "what is this project?", small talk);
  - `OUTCOME: ANSWER — directive: <instruction>` — a mechanical directive the Orchestrator obeys (e.g. "treat this message as a new seed, run Phase 1", "stop current work", "resume").
- **Session start** → run Phase 0 first, then route the first message as above.

## 6. Iterative Refinement — Codex binding

One refinement (a target plus the reason it is being refined) runs as:

```
i = 0
loop:
  i += 1
  if i > 12: run a Liaison episode ("refinement of <target> is not converging after 12
             iterations: <evidence>. How should we proceed?") and follow the answer.
  1. Spawn sdg_reviewer with fork_turns:none, its mission file (table below), target,
     phase, reason, and
     the bundle paths. Reviewer writes specs/tmp/REVIEW.md (overwriting any prior one),
     commits and pushes it, and returns severity counts — the Orchestrator's convergence
     evidence for the escalation valve.
  2. Spawn a fresh sdg_driver with fork_turns:none, its mission file, target, phase, bundle
     paths, and any patch-stage flip it must perform on HALT (per §8).
  3. On the Driver's outcome:
     - HALT     → refinement complete (Driver already deleted REVIEW.md). Exit loop.
     - APPLIED  → next iteration.
     - QUESTION → run §5, follow up with the ANSWER on the same Driver thread, await its
                  next outcome.
     - PROBLEM  → jump phases per §8. Exit loop.
```

**Open questions.** Reviews carry an `## Open questions` section — the interview channel, interwoven with refinement: intent-level questions the Reviewer addresses to Developer, each tagged blocking or non-blocking. The Driver judges and routes survivors through its QUESTION pause; HALT requires resolving the ones the Driver deems blocking, while non-blocking questions may lapse — an endless stream of askable questions never holds a phase. Every Reviewer spawn stays completely fresh (no memory of past rounds), so questions may resurface; Liaison, holding chat history and PHILOSOPHY.md, absorbs repeats without re-asking Developer.

**Reviewer bundles.** Paths passed by the Orchestrator; the target itself plus all of its modules are always included. Per PROCESS.md: "SPEC.md" means `specs/SPEC.md` plus all spec modules, "TEST-SPEC.md" means `specs/TEST-SPEC.md` plus all test modules, and "CERTIFICATIONS.md" includes all certification modules.

| Review target | Reviewer / Driver missions | Bundle |
|---|---|---|
| SPEC.md | `reviewer/spec.md` / `driver/spec.md` | `specs/IMPLEMENTATION.md` (if exists), `specs/GOALS.md`, relevant IP (if applicable), `specs/tmp/SPEC-PROBLEMS.md` (if exists) |
| TEST-SPEC.md | `reviewer/test-spec.md` / `driver/test-spec.md` | SPEC.md, `specs/IMPLEMENTATION.md`, relevant Bug Report (if applicable), `specs/tmp/TEST-SPEC-PROBLEMS.md` (if exists) |
| CERTIFICATIONS.md | `reviewer/certifications.md` / `driver/certifications.md` | SPEC.md, TEST-SPEC.md, `specs/IMPLEMENTATION.md`, relevant Bug Report (if applicable), `specs/tmp/CERTIFICATIONS-PROBLEMS.md` (if exists) |
| IP | `reviewer/ip.md` / `driver/patch.md` | `specs/GOALS.md`, SPEC.md, `specs/tmp/PATCH-PROBLEMS.md` (if exists) |
| Bug Report | `reviewer/bug.md` / `driver/patch.md` | SPEC.md, TEST-SPEC.md, CERTIFICATIONS.md, `specs/tmp/PATCH-PROBLEMS.md` (if exists) |

The stable instructions required by PROCESS.md live in the `sdg_reviewer` TOML and its mission. The Orchestrator supplies only mission path, target, phase, reason, and bundle paths.

When a refinement was entered *because of a problems file*, the refinement is not complete while that file exists: the Driver deletes it once every logged problem is resolved (possibly across several iterations), and only then may it HALT.

## 7. Engineering bindings (Phases 9 and 10)

`.codex/sdg-config.md` selects `ralph` or `ultra`. Both use the same phase scopes and completion standard:

- **Phase 9:** test-harness adherence to TEST-SPEC.md and CERTIFICATIONS.md. Harness self-tests and certifications pass; product tests may fail; product code is untouched.
- **Phase 10:** product adherence to SPEC.md. All tests pass; the test harness is untouched.

No Codex goal is required in either mode. Repository files, commits, branch/PR state, CI, and Phase 0 provide persistence and recovery.

### Ralph mode

The Orchestrator drives the Ralph loop with fresh, history-free agents. `specs/tmp/FIX_PLAN.md` is the only iteration-to-iteration plan memory.

```text
loop:
  if specs/tmp/FIX_PLAN.md does not exist:
      spawn in bounded parallel batches within the configured thread cap,
      all with fork_turns:none:
        - sdg_specialist + specialist/compliance-review.md for each module scope
          and core scope; a moduleless project still gets at least two
          complementary reviewers
        - sdg_engineer + engineer/verify.md for required local tests and PR CI
      if all panels are COMPLIANT and verification is green:
          run Code Review Sub-Flow
      else if only CI is pending:
          wait for checks, then run VERIFY again
      else:
          spawn sdg_engineer + engineer/plan.md with findings verbatim;
          it writes, commits, and pushes FIX_PLAN.md; iteration ends
  else:
      spawn sdg_engineer + engineer/task.md for exactly one plan task;
      it delegates a history-free RESEARCH mission to sdg_engineer_worker,
      verifies the evidence, removes/amends/implements, commits, and pushes;
      iteration ends
  OUTCOME: PROBLEM → jump per §8 and exit
  three consecutive iterations with no new commit and no plan change → Liaison consult
```

**Code Review Sub-Flow:**

1. Spawn `sdg_specialist` with `specialist/code-review-triage.md` for every unresolved PR thread; parallelize large disjoint sets if useful. Rejected comments receive a rationale and are resolved.
2. If accepted comments remain, spawn `sdg_engineer` with `engineer/plan.md` to append them to FIX_PLAN.md. Later TASK missions implement and resolve them.
3. If clean with no FIX_PLAN.md, the triage Specialist performs the phase state advance (patch Stage flip or initial-build next-phase pointer), commits, and pushes; Ralph exits.

### Ultra mode

Read `.codex/prompts/modes/engineering/ultra.md` and skip Ralph entirely. Spawn one history-free `sdg_engineer_ultra` with `.codex/prompts/engineer/ultra.md` and the phase parameters. That Ultra agent owns decomposition, delegation, implementation, integration, compliance panels, local tests, CI, code review, phase state advance, commits, and pushes until the phase is done.

Ultra mode never creates or uses FIX_PLAN.md. The Engineer may delegate bounded work to history-free `sdg_engineer_worker` and compliance review to history-free `sdg_specialist`, but it integrates and verifies the result and remains active until the completion standard holds. Handle its terminal outcome exactly as `.codex/prompts/modes/engineering/ultra.md` specifies.

## 8. Phase runbook

Phase 0 runs at the start of **every** session. Paths: core docs in `specs/`, temp docs in `specs/tmp/`, patches in `specs/patches/`.

**Jump rules.** Whenever an agent returns `OUTCOME: PROBLEM`, or Phase 0 finds problems files, jump to the phase for the most upstream problems file present and re-descend through the phases from there:

| Problems file | Jump to |
|---|---|
| `specs/tmp/PATCH-PROBLEMS.md` | Phase 3 |
| `specs/tmp/SPEC-PROBLEMS.md` | Phase 4 |
| `specs/tmp/TEST-SPEC-PROBLEMS.md` | Phase 6 |
| `specs/tmp/CERTIFICATIONS-PROBLEMS.md` | Phase 7 |

**Stage tracking.** Patch documents carry a `Stage:` line near the top. The agent performing a phase's final action flips it as part of its last commit, as instructed in its spawn prompt — the Orchestrator never edits files. Start/end stages per phase are defined in PROCESS.md.

- **Phase 0 — Audit.** Spawn `sdg_specialist` with `fork_turns:none` and mission `specialist/audit.md`: fetch candidate work branches; safely switch/fast-forward to the selected active branch; inventory the workspace; and classify it into **exactly one state** — first matching row wins; note other matches as anomalies. A dirty-worktree, switch, or fast-forward failure returns ERROR and no resume target; hand its evidence to a Liaison consult and halt rather than spawning work on the wrong branch.

  | State | Trigger | Resume |
  |---|---|---|
  | Not bootstrapped | `AGENTS.md`, `.sdg/ENGINEERING.md`, `specs/PROCESS.md`, this file, `.codex/config.toml`, required custom-agent TOMLs, or required prompts missing | Return `not-bootstrapped`; relay the report through Liaison; halt |
  | Refinement reverted | Any `specs/tmp/*-PROBLEMS.md` exists | The phase for the most upstream problems file (jump table above) |
  | Refinement in flight | `specs/tmp/REVIEW.md` exists (its header names the target) | The refinement phase for that target — patch → 3, SPEC.md → 4, TEST-SPEC.md → 6, CERTIFICATIONS.md → 7; the stale REVIEW.md is deleted and a fresh review starts the resumed iteration |
  | Active patch | A patch in `specs/patches/` has a `Stage:` other than Complete | By stage — Proposed → 3; Accepted → IP: 4, Bug: 6, 7, or 9 per its route. In Ralph mode, an Accepted bug routed to 9 with no FIX_PLAN.md resumes Phase 3; in Ultra mode no FIX_PLAN.md is expected. Applied → 6 (through 5 if needed); Tests Specified → 9 (through 8 if needed); Tested → 10; Implemented → 11 |
  | Ready for triage | `specs/tmp/SEED.md` exists | Phase 2 |
  | Initial build in flight | `specs/tmp/INITIAL-BUILD.md` exists, or no seed/active patch and the initial build is incomplete | If the marker exists, resume its exact `Next phase: 4` through `11` pointer. If it is absent, no `SPEC.md` → Phase 1; otherwise conservatively resume Phase 4, whose successful HALT creates the marker. Invalid/multiple pointers are anomalies and halt for Liaison rather than guessing. |
  | Complete / idle | Specs exist; no seed, no active patch, no temp files | Return `idle`; route the Developer's message per §5 |

  Audit rules: work exists only on its branch until Phase 11. Fetch and inspect current plus remote `patch/*` and `sdg/initial-build` branches; if the active state is elsewhere, the Audit Specialist must switch to its clean tracking worktree and fast-forward before classifying. Never reset, merge, stash, or overwrite local work. If several patches are non-Complete, the most recently modified one is active — flag the rest. The checked-out branch must match the active patch (`patch/<short-title>`) or initial build (`sdg/initial-build`) before a resume target may be returned. Flag unpaired modules (a `MODULE.md` without its `TEST-MODULE.md`, or vice versa), uncommitted changes, invalid initial-build pointers, and unexpected `specs/tmp/` files other than the defined state files. An interrupted refinement needs no special handling beyond the table: `REVIEW.md` resumes the same refinement, while the patch Stage or initial-build next-phase pointer prevents a pre-review crash from skipping it. Return `RESUME AT: phase <n> | not-bootstrapped | idle` with active patch and initial-build pointer details plus every anomaly. The Orchestrator hands anomalies and any `not-bootstrapped` report to a Liaison episode rather than acting on or dropping them.
- **Phase 1 — Seed.** A readiness ping gets "ready — send the seed". When seed content arrives, spawn a default-agent Liaison with `fork_turns:all`, no custom-agent override, and the charter-loading prompt for SEED INTAKE. It confirms scope only if genuinely unclear, writes SEED.md, commits, and pushes; if no seed exists, it asks for one.
- **Phase 2 — Triage & draft.** Spawn history-free `sdg_specialist` with `specialist/triage.md`. Initial build: create `sdg/initial-build`, draft SPEC.md and modules, create `specs/tmp/INITIAL-BUILD.md` with `Next phase: 4`, commit, push, open a PR, and delete SEED.md; GOALS.md remains initially empty. Patch: create `patch/<short-title>`, draft a Proposed patch, commit, push, open a PR, and delete SEED.md. Ambiguities → §5.
- **Phase 3 — Refine the patch.** §6 with the IP or Bug Report. Driver may reclassify while retaining the index. On HALT set `Stage: Accepted` and report `ROUTE:`. IP → 4. Bug changing TEST-SPEC.md → 6; only CERTIFICATIONS.md → 7; neither → 9. For `engineering: ralph`, Driver seeds FIX_PLAN.md with accepted harness fixes. For `engineering: ultra`, it never creates FIX_PLAN.md; the phase-owning Engineer receives the active Bug Report as mandatory input.
- **Phase 4 — Refine SPEC.md.** §6, target SPEC.md (on the initial build, refinement starts from Specialist's draft). GOALS.md↔SPEC.md contradictions are resolved through a QUESTION episode; `specs/GOALS.md` changes only with explicit Developer approval. Driver finds the problem is in the patch → `PATCH-PROBLEMS.md` → Phase 3. On HALT: IP flow flips `Stage: Applied`; a bug reached via jump-back does not; initial build sets `Next phase: 5` in INITIAL-BUILD.md.
- **Phase 5 — Missing docs.** If IMPLEMENTATION.md is missing, spawn `sdg_specialist` with `specialist/draft-implementation.md`. If TEST-SPEC.md is missing, spawn it with `specialist/draft-test-spec.md`. Commit each; the mission that observes both present sets initial build `Next phase: 6` in its commit.
- **Phase 6 — Refine TEST-SPEC.md.** §6. Problem in SPEC.md → `SPEC-PROBLEMS.md` → Phase 4. Initial-build HALT sets `Next phase: 7`.
- **Phase 7 — Certifications.** Spawn `sdg_specialist` with `specialist/certification-draft.md` unconditionally; it is idempotent. Then §6 for CERTIFICATIONS.md. Problems → jump table. On HALT: patch flow flips `Stage: Tests Specified`; initial build sets `Next phase: 8`.
- **Phase 8 — Scaffolding.** Spawn `sdg_specialist` with `specialist/scaffold.md` to update project scaffolding, maintain product/harness separation, wire GitHub Actions, and set initial build `Next phase: 9`.
- **Phase 9 — Test harness.** Execute the selected §7 binding. On exit: patch flow flips `Stage: Tested`; initial build sets `Next phase: 10`.
- **Phase 10 — Product.** Execute the selected §7 binding. On exit: patch flow flips `Stage: Implemented`; initial build sets `Next phase: 11`.
- **Phase 11 — Release.** Spawn `sdg_specialist` with `specialist/devops.md` to follow DEVOPS.md. Missing or unclear policy → QUESTION; after clarification update DEVOPS.md, then act. On completion: patch flow flips `Stage: Complete`; initial build deletes INITIAL-BUILD.md in the final commit.

## 9. Git, GitHub, and CI conventions

- **Branches:** `sdg/initial-build` for the initial build; `patch/<short-title>` for patches (per PROCESS.md). A PR is opened at the first push and anchors CI and the Code Review Sub-Flow.
- **Commits:** `sdg(phase-N): <imperative summary>`; Liaison uses `sdg(liaison): …`. Every agent commits only mission-owned files and pushes before finishing. REVIEW.md, Ralph-mode FIX_PLAN.md, INITIAL-BUILD.md, problems files, PHILOSOPHY.md, `.sdg/ENGINEERING.md`, and code all live in Git for recovery.
- **CI:** GitHub Actions, wired in Phase 8; inspect through `gh` or the GitHub connector/app. Green CI is part of compliance. Local-only tests are marked per TEST-SPEC.md and never silently skipped.
- **Merging** happens only in Phase 11, per DEVOPS.md.

## 10. State discipline and sanctioned adaptations

**State.** Tasks and agent threads are interruptible. Durable state lives in specs, patch Stage lines, the initial-build next-phase pointer, problems files, temp documents, PHILOSOPHY.md, `.sdg/ENGINEERING.md`, commits, branches, PRs, and CI. Only Liaison reads chat history; durable principles go into PHILOSOPHY.md immediately. Phase 0 first restores the active branch, then recovers after interruption. A stale review is discarded and repeated; a Ralph task is re-verified from FIX_PLAN.md; an Ultra Engineer re-derives remaining work from the repository. No goal/automatic-continuation mechanism is required.

**Sanctioned adaptations** — the complete list of deltas from PROCESS.md:

1. An Orchestrator role exists: the main thread steps the process mechanically and holds no content role.
2. Liaison is a fresh default-agent fork spawned with `fork_turns:all` and no custom-agent override; it inherits the Max Orchestrator setting and loads its complete role charter from the first spawn instruction. It cannot address Developer directly. The Orchestrator relays its blocks verbatim, one fresh fork per episode.
3. Reviewer writes `specs/tmp/REVIEW.md` itself rather than its response being saved by another party — and commits and pushes it, so every temp document is tracked and refinement state survives ephemeral sessions.
4. Paused agents are continued in the same Codex agent thread with a follow-up turn, never re-spawned merely to deliver an answer.
5. In Ralph mode, compliance panels, verification, planning, and task execution are separate fresh history-free agents sequenced by the Orchestrator.
6. Driver deletes `specs/tmp/REVIEW.md` before finishing every iteration, including on HALT.
7. Patch Stage flips and initial-build next-phase advances are executed by the agent performing the phase's final action, in the same commit that completes the phase.
8. Gap-fills where PROCESS.md is silent: the initial build runs on branch `sdg/initial-build` and carries `specs/tmp/INITIAL-BUILD.md` from Phase 2 through release as its durable next-phase pointer; PRs are opened at first push; `specs/GOALS.md` starts empty and accretes conservatively — entries only when suggested against the three-bar test in its own header and explicitly approved by Developer; `SEED.md` is deleted once consumed by Phase 2.
9. Reviewer is excluded from the Asking Developer process (PROCESS.md permits any non-Engineer agent to ask); its ambiguity findings route through the Driver instead.
10. Two convergence valves exist: §6 escalates after twelve refinement rounds; Ralph escalates after three no-progress iterations. Both consult through Liaison.
11. The Code Review Sub-Flow operates on unresolved PR comments: a comment's thread is resolved either at rejection (with rationale) or when its implementing TASK completes, making resolved state the durable record of "reviewed".
12. Stage flips happen only at phase ends and are not rewound on backward jumps. Problems files outrank Stage at audit. On Phase 3 `ROUTE: neither`, Driver seeds FIX_PLAN.md only in Ralph mode; Ultra consumes the Bug Report directly.
13. The Orchestrator answers pure process-state pings (readiness, current phase, a bare "continue") with one-line mechanical replies from its own bookkeeping — a narrow carve-out from Liaison's ownership of Developer communication; anything touching content or intent still goes to Liaison.
14. `.codex/sdg-config.md` selects Liaison, engineering, and observer variants by pointer. `engineering: ultra` substitutes one phase-owning Ultra Engineer for Ralph under PROCESS.md's custom-workflow allowance, with the same completion standard and no FIX_PLAN.md.
15. Root `AGENTS.md` is reserved for Codex project instructions. PROCESS.md's Engineer build/lint/run memory is mechanically redirected to `.sdg/ENGINEERING.md`; Engineers never edit root AGENTS.md.
16. All roles use GPT-5.6 Sol. Orchestrator/Liaison are Max; Reviewer and Ultra Engineer are Ultra; Driver, Ralph Engineer, Engineer workers, and Specialist are Extra High. There is no economy profile and no Pro mode.
17. The optional observer is fail-open. Summary observers use full-history forks but never read PHILOSOPHY.md and never feed information back into the process.
