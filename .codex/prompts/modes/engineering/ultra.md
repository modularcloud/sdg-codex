# Engineering mode — ultra (Phases 9–10 binding)

Selected by `engineering: ultra` in `.codex/sdg-config.md`. It replaces the Ralph binding in `specs/CODEX-PROCESS.md` §7 under PROCESS.md's custom-workflow allowance. Phase 9 and Phase 10 always run separately.

## Binding

The Orchestrator spawns **one** `sdg_engineer_ultra` for the phase, with `fork_turns: none`, and waits for its terminal `OUTCOME:`. The prompt names `.codex/prompts/engineer/ultra.md` and supplies:

- phase: 9 or 10;
- goal scope and module filenames;
- active patch path/type/stage, if any;
- accepted Bug Report harness fixes that must be included;
- final Stage flip: `Tested`, `Implemented`, or none.

The Ultra Engineer owns the phase until the completion standard holds. Internal delegations, implementation units, test runs, compliance panels, CI waits, and code-review rounds are not terminal milestones and must not return control to the Orchestrator.

## State and recovery

There is no Ralph loop and no `specs/tmp/FIX_PLAN.md`. The Engineer keeps short-lived coordination state in its thread; durable work is committed code, specs, `.sdg/ENGINEERING.md`, git history, branch/PR metadata, and CI state.

If an old FIX_PLAN exists because the project switched modes, the Ultra Engineer reads it only as a set of leads, verifies every item against current specs, and deletes it in the first commit. It never creates another.

No Codex goal is required. If the agent thread or session dies, apply `CODEX-PROCESS.md` §4 recovery. A replacement Ultra Engineer re-derives remaining work from the repository and phase goal.

## Completion standard

The Engineer may use `sdg_engineer_worker` for bounded implementation work and `sdg_specialist` for independent compliance panels. It must integrate and verify all work itself. It exits successfully only when:

1. every phase-scoped spec requirement is implemented;
2. multiple independent compliance reviews find no gaps;
3. Phase 9 harness self-tests and certifications are green, or Phase 10 all tests are green;
4. required CI is green;
5. red-green separation remains intact;
6. every unresolved PR comment is accepted and fixed or rejected with a rationale, and its thread is resolved;
7. the required patch Stage flip or initial-build next-phase pointer is committed; and
8. all changes are pushed.

## Outcomes

- `OUTCOME: DONE — phase complete` → proceed to the next phase.
- `OUTCOME: PROBLEM — <file>` → jump by `CODEX-PROCESS.md` §8.
- `OUTCOME: ERROR — <evidence>` → apply infrastructure recovery; after three failures, run a Liaison consult episode.

Engineer never asks Developer. Intent-blocking spec defects become problems files and route back through refinement.
