# GIT-for-AI-crash-course: instructions for AI coding agents

## Scope
- This file is the canonical contract for coding agents (Claude Code, Codex, Copilot, Aider).
  Tool adapters (`CLAUDE.md`, `.github/copilot-instructions.md`) only point here.
- Purpose and non-goals: `intent.md`. Architecture: `docs/architecture.md`. Decisions: `docs/adr/`.

## Stack and current phase
- Local implementation approved by the user on 2026-11-15, following docs/analysis/implementation-proposal.md. The user authorized commits, pushing feature branches and opening pull requests on 2026-11-15. Public account setup, secrets, infrastructure, publishing and merging remain separate actions.
- Frontend: React, Vite, TypeScript, Zustand, Zundo, i18next. Use the approved dependency candidates and generated lockfile.
- Product context and unresolved decisions: `docs/analysis/README.md` and `docs/analysis/decision-tree.md`.
- This repository is exclusively for the public, independent course. Do not introduce company-specific references, private deployment profiles or corporate infrastructure plans.
- Hard constraints: zero service cost, complete Italian and English content at launch, GitHub Pages frontend and phased social providers that fit the free setup.
- The window manager must support accessible stacking, arranging, minimizing and maximizing across viewports. Page visibility and focus telemetry only estimate study pauses and must not alter server elapsed time or penalize window switching.
- Retained local skills and consulted upstream skills: `docs/analysis/skills.md`.
- Do not describe a proposed design, an unconfirmed GTM step or an unrun audit as completed implementation.
- Zundo history must never undo server-confirmed completions. Git simulation must not execute arbitrary shell commands.

## Commands
- Verify everything: `scripts/verify`

## Language
- Write repository-authored developer documentation, code comments, variable names and other identifiers in English.
- Write pull request titles, descriptions and review comments, and commit subjects and bodies, in English. Commit messages must also follow Conventional Commits.
- Learner-facing UI and course material must remain complete in both Italian and English. Localized strings and explicitly labelled bilingual product examples are intentional exceptions to the documentation language rule.
- Preserve commands, URLs, external API identifiers and quoted source material when translating surrounding prose.

## Verification
- Run `scripts/verify` before handing work back; it must pass. CI runs the same command and is the authoritative gate.
- Add or update tests for behaviour you change. Live or state-changing tests must be opt-in.

## Constraints
- Commit messages follow Conventional Commits (see `.gitmessage.txt`). Keep changes small and focused.
- Do not reformat unrelated code. Do not edit generated files, lockfiles by hand, or the single version source.
- Never commit secrets or `.env` files. `.env.example` holds names and safe placeholders only.

## Approval boundaries
Ask the user before: adding or upgrading a dependency, changing CI/CD or infrastructure, changing a data
schema or public contract, deleting files, touching secrets or credentials, pushing or opening a PR.

## Hand-off
Summarise what changed and why, which checks you ran with their result, and any open risk or follow-up.

## CI pipeline efficiency (assess first, then optimize)
Goal: fast PR feedback, minimal wasted runner minutes, no loss of safety. Applies to any project type. Ask the user before changing workflows, unless they asked for CI optimization.

### 1. Assess (read-only, before editing anything)
- **Project type** from manifests: `Cargo.toml` (Rust), `package.json` + lockfile (Node), `pyproject.toml`/`uv.lock` (Python), `go.mod`, `pom.xml`/`build.gradle` (JVM), `*.csproj` (.NET), `Package.swift`/`*.xcodeproj` (Apple), `Dockerfile` (image build), docs/static site, monorepo workspaces. Note: build/test commands, dependency cache location, whether multi-OS/version support is a real promise, and release/deploy steps.
- **Inventory**: `.github/workflows/*` triggers (`push`, `pull_request`, `schedule`, `workflow_dispatch`), matrices, runner types, repo visibility (public = free minutes; private = macOS x10, Windows x2 multipliers).
- **Measure**: `gh run list -L 100 --json workflowName,event,createdAt,updatedAt --jq 'group_by(.workflowName+"|"+.event)|.[]|[.[0].workflowName,.[0].event,length,((map((.updatedAt|fromdate)-(.createdAt|fromdate))|add)/length|floor)]|@tsv'` gives runs and average seconds per workflow and event. Use `gh run view <id> --json jobs` for per-job timing.
- **Look for waste**: same checks on `pull_request` and `push` to the default branch; no `concurrency`; no dependency cache; the same build repeated in several jobs; full-history scans on every PR; full OS matrix on every push; heavy jobs on docs-only changes; missing `timeout-minutes`.

### 2. Rules
- **PR vs push to default branch**: the PR run is the gate. With squash merge, the push run tests a *new* commit (different SHA), so it is only a post-merge safety net against semantic conflicts. Drop the duplicate gate only if the safeguard exists: merge queue (`merge_group` trigger) or required status checks with "require branches to be up to date". Otherwise keep a slim push run (one OS, fast tests, baseline scans) and keep release/deploy/baseline-analysis jobs there. Never remove it without the safeguard.
- **Concurrency**: `concurrency: { group: ${{ github.workflow }}-${{ github.ref }}, cancel-in-progress: ${{ github.event_name == 'pull_request' }} }`. Never cancel runs on the default branch, release or deploy.
- **Cache** dependencies keyed on the lockfile (`setup-*` cache inputs, `Swatinem/rust-cache`, uv cache, Docker buildx cache). Do not cache build output across toolchain versions blindly.
- **Build once**: share artifacts between jobs with `upload-artifact`/`download-artifact` instead of rebuilding.
- **Fail fast order**: format/lint/typecheck first (`needs`), then tests, then the expensive matrix.
- **Matrix**: full OS/version matrix on PR only for platforms the project promises; extra platforms on `schedule` or release. Use expensive runners (macOS, Windows, arm) only where platform-specific code exists.
- **Path filters**: skip heavy jobs for docs-only changes with a `changes` job (e.g. `dorny/paths-filter`) and job-level `if`, not workflow-level `paths` (that leaves required checks pending forever). Expose one aggregate job (`ci-ok`, `if: always()`, `needs: [...]`) as the single required check.
- **Scans**: PR runs scan only the diff or commit range; full-history secret scans, deep SAST and dependency audits run on `schedule` and on the default branch.
- **Hygiene**: `timeout-minutes` on every job, least-privilege `permissions`, actions pinned to commit SHAs.
- **After changes**: update the ruleset's required status checks if job names or matrix entries changed (a job skipped by `if` counts as passed), then re-measure and report before/after run time and minutes per merged PR.
<!-- hardening:ci:end -->
