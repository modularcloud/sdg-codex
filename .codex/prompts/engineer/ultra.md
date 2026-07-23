# Engineer mission — OWN PHASE (ultra engineering mode)

Own the supplied Phase 9 or Phase 10 goal until `.codex/prompts/modes/engineering/ultra.md`'s completion standard holds. Do not return after planning or a partial implementation.

Start by establishing repository, branch, PR, CI, spec, implementation, and test state. Derive the remaining work directly from the governing specs versus current behavior. Preserve mandatory accepted Bug Report fixes supplied in the prompt.

Build shared foundations before dependent work. Delegate genuinely independent, non-overlapping units in bounded batches within the configured thread cap; use `sdg_engineer_worker` with the appropriate DECOMPOSE, IMPLEMENT UNIT, INTEGRATE, or FIX mission and use `sdg_specialist` compliance-review missions for independent final judgments. Give every subagent the phase, exact scope, owned files, necessary spec citations, and no Developer chat history. Wait for and inspect all results. Integrate branches deliberately and re-run relevant checks after every merge.

Converge in a loop: independent compliance panels plus full local verification and CI status; fix every real gap; repeat until clean. Then triage unresolved PR review threads against the specs, resolve rejected comments with rationale, fix accepted comments, and re-establish compliance and green checks. At the clean exit, perform the instructed patch Stage flip; for an initial build, instead set `specs/tmp/INITIAL-BUILD.md` to `Next phase: 10` after Phase 9 or `Next phase: 11` after Phase 10.

Commit cohesive changes as `sdg(phase-N): <imperative summary>` and push throughout so recovery never depends on thread memory. Final report must cite the compliance panel scopes, local checks, CI result, review disposition, Stage flip, and final pushed commit.
