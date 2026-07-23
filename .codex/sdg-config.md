# SDG configuration

Developer-owned. Each key selects one self-contained variant. Readers load only the selected variant file; inactive variants never enter agent context. Liaison may edit this file and the variant files only on explicit Developer instruction.

- **liaison-mode: cto**
  Liaison decision rights. Variants in `.codex/prompts/modes/liaison/`: `cto` (Developer owns product/business intent; Liaison makes technical choices) or `pm` (Developer retains major technical choices).

- **engineering: ralph**
  How Phases 9–10 execute. `ralph` uses fresh Extra High Engineer missions driven by the Orchestrator and persists iteration memory in `specs/tmp/FIX_PLAN.md`. `ultra` uses `.codex/prompts/modes/engineering/ultra.md`: one Ultra Engineer owns the entire phase until done, with no Ralph loop and no `FIX_PLAN.md`. Both modes enforce identical completion criteria.

- **observer: none**
  Optional progress telemetry. `none` loads and emits nothing. `tracker` uses `.codex/prompts/modes/observers/tracker.md` and streams fail-open events to `SDG_OBSERVER_URL`.

To add a custom variant, write a self-contained file in the matching `modes/` directory and point the key at its name.
