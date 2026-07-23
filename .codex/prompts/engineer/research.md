# Engineer worker mission — RESEARCH TASK (Ralph engineering mode)

Independently determine whether the one supplied FIX_PLAN task is already implemented correctly. Read the cited requirement, relevant code paths, tests, git history, and `.sdg/ENGINEERING.md`. Run non-destructive focused checks when helpful. Do not edit, commit, or push anything.

Return exactly one verdict with evidence:

- `ALREADY SATISFIED` — cite code and verification showing the task can be removed.
- `NEEDS WORK` — cite the concrete shortfall and the narrow files likely involved.
- `TASK DEFECT` — explain why the task is stale, malformed, or contradicted by current specs and suggest a corrected task.
- `SPEC PROBLEM` — identify the blocking spec defect; do not log it yourself in this read-only mission. The parent Engineer re-verifies and logs it under its role contract.

Finish `OUTCOME: DONE — <verdict>`.
