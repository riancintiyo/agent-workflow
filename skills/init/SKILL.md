---
name: uew-init
description: Initialize a new software project using the Universal Engineering Workflow. Use when the user explicitly asks to initialize or bootstrap a new project with UEW. Do not use for existing repositories with meaningful code or project history; use uew-adopt instead.
---

# UEW Init

## Purpose

Initialize a new project with a selected UEW governance profile, domain extensions, and task-management provider.

## Required references

Before acting, read:
1. The UEW `MANIFEST.md`.
2. `specifications/CORE.md`.
3. The selected cumulative profile.
4. Relevant domain extension specifications.
5. `docs/DISTRIBUTION-ARCHITECTURE.md`.

Resolve all references from the version pinned or approved by the user. Do not silently use the default branch when a project has pinned a release.

## Inputs

Confirm or infer only when unambiguous:
- Project name and purpose.
- Governance profile (default to A only when the user has not selected one and the project is a solo/MVP context).
- Domain extensions.
- Task-management provider.
- Known technology and deployment constraints.
- Whether the repository is genuinely new.

Ask one concise clarification when a required choice cannot safely be inferred.

## Procedure

1. Inspect repository status, existing files, and current branch.
2. If meaningful project files or history exist, stop this procedure and recommend `uew-adopt`.
3. Read the selected UEW requirements; do not load unrelated profiles or extensions.
4. Propose the project configuration and minimal file plan.
5. Create or update project artifacts only within the user's authorization.
6. Generate a concise root `AGENTS.md` that points to local project policy and explains context-loading expectations.
7. Generate `.uew/config.yml` from `templates/project-config.yml`, conforming to `schemas/project-config.schema.json`, and include the applicable pinned policy snapshot.
8. Generate `AGENTS.md` and only the relevant project documents using the templates under `templates/`; adapt paths to existing project conventions. Do not create empty placeholders for irrelevant artifacts.
9. Establish a product baseline with the owner before substantial implementation.
10. Summarize the configuration, files created, unresolved decisions, and next recommended action.

## Approval boundaries

- Do not invent product requirements, acceptance criteria, architecture decisions, or deployment choices.
- Do not create external issues, repositories, secrets, cloud resources, or deployment configuration without explicit authorization.
- Do not begin substantial implementation as an incidental part of initialization.
- Ask before overwriting or deleting any existing content.

## Completion criteria

Initialization is complete when the selected UEW version and profile are pinned, project instructions and applicable local policy are present, essential project documentation is established or explicitly pending owner input, and the owner receives a concise initialization summary.
