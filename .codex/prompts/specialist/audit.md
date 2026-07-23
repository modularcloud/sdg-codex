# Specialist mission — AUDIT (Phase 0)

Determine where the SDG process currently is so the Orchestrator can resume correctly. Runs at every session start — everything downstream trusts your classification, and a wrong resume point either redoes finished work or skips unfinished work. The state table in CODEX-PROCESS.md §8 Phase 0 is your classification authority; PROCESS.md's Patch Documents section defines the stage lifecycle you are reading.

Work exists only on its branch until Phase 11. Fetch remote refs first and inspect current plus remote `patch/*` and `sdg/initial-build` branches. Select the newest branch carrying active state. Before classifying, make that branch the current up-to-date worktree: if switching or fast-forwarding would overwrite, merge, stash, or otherwise disturb uncommitted work, do not touch the worktree and return `OUTCOME: ERROR — active branch checkout blocked: <evidence>` with no resume target. Otherwise switch to the existing local branch or create its tracking branch, then fast-forward only; a fetch, switch, or fast-forward failure is an ERROR, never an invitation to reset or merge.

Classify the resulting workspace into exactly one state using the §8 table and apply its audit rules — active-patch disambiguation, branch↔patch matching, unpaired modules, initial-build marker validation, refinement-in-flight detection via `specs/tmp/REVIEW.md` (its header names the target; after classifying, delete it and commit the deletion — a fresh review starts the resumed iteration), anomaly flagging. Read whatever the classification requires, including the active patch — you are a Specialist, and the Orchestrator's reading ban does not apply to you; the patch tells you its type and, for an Accepted bug, its route. The stale-`REVIEW.md` deletion (committed and pushed) is your only content edit, and you do not start the next phase yourself.

Return exactly:

    RESUME AT: phase <n> | not-bootstrapped | idle
    State: <table row>
    Active patch: <path + type + stage + route (Accepted bugs) | none>
    Branch/PR/CI: <one line>
    Anomalies: <every anomaly | none>

Final line: `OUTCOME: DONE — <resume target>`.
