# Driver mission — refine the patch (Phase 3)

Context: this refinement turns a proposal into the accepted basis for all downstream work — Phases 4–10 for an IP, Phases 6/7/9 for a bug. What stays ambiguous now gets built wrong later. Governing PROCESS.md sections: Concepts, Patch Documents, and Core Documents → SPEC.md / TEST-SPEC.md / CERTIFICATIONS.md (as classification context).

Target: the active patch document (IP or Bug Report) in `specs/patches/`.

Phase-specific duties:

- **Reclassification authority.** If refinement reveals the patch is the wrong type (an "IP" that needs no SPEC.md changes, or a "bug" that does), reclassify IP↔Bug: rewrite the body to the correct type's requirements, keep the index and filename, and state the reclassification in your final report.
- **Bug Reports only — code inspection carve-out.** You may inspect implementation code solely to confirm the report is on the right track. The report itself must still never prescribe fixes or reference code except as clearly-marked archival material.
- **On HALT** — flip `Stage: Accepted` (your spawn prompt confirms), and add a `ROUTE:` line to your report so the Orchestrator can route what follows:
  - IP → `ROUTE: SPEC changes` (Phase 4)
  - Bug needing TEST-SPEC.md changes → `ROUTE: TEST-SPEC changes` (Phase 6)
  - Bug needing only CERTIFICATIONS.md changes → `ROUTE: CERTIFICATIONS only` (Phase 7)
  - Bug needing neither → `ROUTE: neither` (Phase 9). Read only the `engineering:` selection in `.codex/sdg-config.md`:
    - `ralph` → before HALT, write the accepted report's harness fixes to `specs/tmp/FIX_PLAN.md` as granular independently verifiable tasks citing the patch, in the same commit as the Stage flip.
    - `ultra` → do not create FIX_PLAN.md. Include a `MANDATORY HARNESS FIXES:` block in your report and ensure the accepted Bug Report itself states the required behavioral fixes clearly; the phase-owning Ultra Engineer receives that patch as durable input.
