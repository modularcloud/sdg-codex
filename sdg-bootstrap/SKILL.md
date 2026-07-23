---
name: sdg-bootstrap
description: Bootstrap or install the modularcloud/sdg-codex Spec-Driven Generation scaffold into a new or existing software project. Use when the user asks to set up, initialize, install, or scaffold SDG; mentions sdg-codex, sdg-claude in a Codex context, or Spec-Driven Generation; or asks to make a repository run the full SDG process in Codex or ChatGPT coding mode.
---

# SDG Bootstrap

Install the Codex-native SDG scaffold so future tasks automatically run the specification, test-specification, certification, harness, and product workflow. After installation, root `AGENTS.md` governs project work through SDG.

## 1. Inspect the target and runtime safety

Treat the current working directory as the target project root. Inspect:

- `AGENTS.md`
- `.codex/`
- `.sdg/`
- `specs/`
- Git status, current branch, and remotes

Record whether any scaffold root exists, but do not claim an exact collision set until the source snapshot has been fetched and inventoried. SDG is intentionally all-or-nothing; do not silently merge existing Codex instructions/configuration or specifications. Never overwrite `.gitignore`; the template's ignore file is repository-only.

Surface these defaults **before** copying:

- GPT-5.6 Sol only: Orchestrator/Liaison Max; Reviewer Ultra; Driver, Ralph Engineer, Engineer workers, and Specialist Extra High; phase-owning Ultra Engineer Ultra. No economy profile or Pro mode.
- `engineering: ralph` by default. `ultra` uses one Ultra Engineer until the phase is done, without Ralph or FIX_PLAN.md. Neither needs a Codex goal.
- `liaison-mode: cto`; optional `pm`. `observer: none`; optional fail-open `tracker`.
- `.codex/config.toml` uses `approval_policy = "never"` and `sandbox_mode = "danger-full-access"`. On a primary machine or unsuitable environment, require the user to choose safer values before installation.
- If Ultra is unavailable, require an explicit choice to set Reviewer to Max and use Ralph. Do not silently downgrade.

## 2. Fetch and pin one source snapshot

Create a temporary directory with `mktemp -d`; use the absolute path it returns, not a fixed child such as `.sdg-tmp`. Clone `https://github.com/modularcloud/sdg-codex.git` into that directory at depth 1 and record the exact source commit with `git rev-parse HEAD` before copying.

Stop immediately if the clone, commit resolution, or source inventory check fails. Do not copy a partial source. If retrying within the same installation, fetch the recorded commit rather than silently changing snapshots. Before deleting the temporary directory, verify its resolved path is inside the system temporary root and contains the expected clone; never clean an unresolved variable or broad path.

## 3. Validate the source and obtain replacement approval

Before touching the target, confirm the source snapshot contains exactly the required scaffold families:

- `AGENTS.md` and `.sdg/ENGINEERING.md`
- `specs/PROCESS.md`, `specs/CODEX-PROCESS.md`, `specs/PHILOSOPHY.md`, `specs/GOALS.md`, `specs/tmp/`, and `specs/patches/`
- `.codex/config.toml`, `.codex/sdg-config.md`, all six history-free custom-agent TOMLs, the full-history Liaison charter, mode variants, and reviewer/driver/engineer/specialist mission directories

Build and retain an exact, NUL-safe manifest of every source file that would be installed after excluding `.git`, `.gitignore`, README, LICENSE, and `sdg-bootstrap`. Compare that manifest with the target and show:

- every existing file that would be overwritten;
- every existing file under `AGENTS.md`, `.codex/`, `.sdg/`, or `specs/` that is not in the source manifest and would be removed by whole-root replacement;
- any pre-existing uncommitted changes at those paths.

Obtain explicit approval for that exact replacement set. If replacement is declined, stop and offer installation in a new repository, branch/worktree, or user-chosen backup location. Do not merge or retain stale files within a scaffold root.

## 4. Back up and replace transactionally

Create a second verified temporary directory for rollback. Move any existing `AGENTS.md`, `.codex/`, `.sdg/`, and `specs/` into it while preserving their relative paths. Record the backup path and do not delete it during installation. If any later copy or validation step fails, remove only the newly installed scaffold roots, restore the backup immediately, report the failure, and retain the source clone for diagnosis.

Only after that check passes, copy from the pinned clone with a scoped operation equivalent to:

```sh
rsync -a \
  --exclude .git \
  --exclude .gitignore \
  --exclude README.md \
  --exclude LICENSE \
  --exclude sdg-bootstrap \
  <validated-clone>/ ./
```

Run fetch, inventory, approval, backup, copy, and validation as separate fail-fast steps. Preserve the target's `.gitignore`, README, and license. Do not clean the source clone until the target copy and validation succeed. On success, tell the user where the rollback backup is and ask before removing it; if the target had no prior scaffold roots, no rollback backup is needed.

## 5. Validate the installed scaffold

Confirm these exact agent files exist:

- `.codex/agents/sdg-reviewer.toml`
- `.codex/agents/sdg-driver.toml`
- `.codex/agents/sdg-engineer.toml`
- `.codex/agents/sdg-engineer-ultra.toml`
- `.codex/agents/sdg-engineer-worker.toml`
- `.codex/agents/sdg-specialist.toml`

Parse `.codex/config.toml` and every agent TOML. Each agent requires non-empty `name`, `description`, and `developer_instructions`, model `gpt-5.6-sol`, and the documented effort. Confirm that Liaison has no custom-agent TOML and that its charter requires a default-agent `fork_turns: all` spawn, no agent-type override, inherited Max, and relevant-history/input checks. Confirm every concrete `.codex/` and `.sdg/` path referenced by the installed instructions exists. Search for forbidden legacy runtime references: `.claude/`, `CLAUDE-PROCESS.md`, Claude model names, `sdg-build.js`, and the removed dynamic-workflows binding. Confirm PROCESS.md matches the pinned source exactly.

When available and after the project is trusted, run Codex's strict configuration diagnostics. Treat unrelated machine-health warnings separately from scaffold validation.

## 6. Wire Git and GitHub deliberately

SDG requires GitHub push access and Actions.

- Initialize `main` only if the target is not already a repository.
- Re-check `git status -sb` and the current branch after installation.
- Build an explicit NUL-safe staging manifest containing the copied source files plus tracked files removed from the explicitly approved replacement roots. Inspect it, then stage only those exact paths (for example with `git add --pathspec-from-file=<manifest> --pathspec-file-nul`). Never stage whole directories or use broad staging in a dirty existing project.
- Commit the scaffold as `sdg: bootstrap scaffold` only after validation.
- Verify GitHub authentication through `gh auth status` or the GitHub connector/app.
- Creating a remote repository or pushing is an external write. Do it only when the user's request authorizes it; otherwise ask for repository name, visibility, and permission to push.
- Do not add CI speculatively. Phase 8 creates workflows from the eventual TEST-SPEC.md.

## 7. Hand off

Project-scoped instructions and custom agents load after the project is trusted and a new task starts. If installation occurred inside an existing task, do not pretend root `AGENTS.md` was auto-loaded: read it plus both process documents explicitly, adopt the Orchestrator contract, run Phase 0, and route the seed. Recommend a fresh task from the project root for the cleanest activation.
