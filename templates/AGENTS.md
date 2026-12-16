# Project Engineering Instructions

This project follows the Universal Engineering Workflow (UEW).

## UEW configuration

- Version: [UEW version]
- Immutable reference: [Git commit SHA or release tag]
- Governance profile: [A / B / C]
- Domain extensions: [List applicable extensions]
- Task management: [Provider or none]

Read `.uew/MANIFEST.md` and the applicable policy files under `.uew/policy/` before making workflow-sensitive decisions.

## Project authority

- Product requirements: [Canonical product specification path]
- Architecture: [Canonical architecture document path]
- Technical decisions: [Decision log / ADR location]
- Active work: [Task tracker or local task location]

These paths are authoritative. Do not create competing copies.

## Operating rules

1. Follow the pinned UEW Core and selected cumulative profile.
2. Preserve approved product scope. Obtain owner approval for material scope changes.
3. Inspect relevant requirements, architecture, decisions, code, and tests before implementation.
4. Keep changes focused on the approved task.
5. Isolate concurrent or conflicting work appropriately.
6. Verify changes against acceptance criteria and inspect the resulting diff.
7. Preserve incomplete work and uncommitted changes.
8. Record consequential decisions and update affected documentation.
9. Do not rely on chat history or harness-specific memory as the only project context.

## Context loading

At the start of a task, read this file, the active task, and only the relevant sections of the canonical project documentation. Load additional UEW references when the task requires them.

## Verification

- Build: [Command or not applicable]
- Tests: [Command or not applicable]
- Lint/static checks: [Command or not applicable]
- Other relevant checks: [Describe]

Do not claim a check passed unless it was actually executed and its result observed.

## Project-specific constraints

[Add concise project-specific conventions, safety constraints, and workflow details. Do not copy the entire UEW specification here.]
