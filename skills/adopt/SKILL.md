---
name: uew-adopt
description: Assess and incrementally integrate the Universal Engineering Workflow into an existing software project. Use when the repository already contains meaningful code, documentation, task history, or established conventions.
---

# UEW Adopt

## Purpose

Integrate UEW into an existing project without treating adoption as a rewrite or migration of all project conventions.

## Required references

Before acting, read:
1. The UEW `MANIFEST.md`.
2. `specifications/CORE.md`.
3. The selected cumulative governance profile.
4. Relevant domain extensions.
5. `docs/DISTRIBUTION-ARCHITECTURE.md`.
6. `templates/ADOPTION-REPORT.md`.

Resolve references from the version selected or approved by the user.

## Procedure

### Phase 1 — Discovery

1. Inspect repository structure, status, branches, recent history, and existing instructions.
2. Locate product requirements, architecture records, technical decisions, contracts, task tracking, tests, CI, release procedures, operations guidance, and security controls.
3. Identify current harnesses and development workflow only where relevant.
4. Do not assume conventional filenames are required if equivalent artifacts already exist.
5. Distinguish observed repository evidence from information supplied in conversation or prior context.

### Phase 2 — Assessment

Map existing practices to UEW Core and the selected profile.

Classify findings as:
- Compliant or equivalent.
- Partially implemented.
- Missing.
- Conflicting.
- Not applicable.
- Not assessed.

Identify duplicate or competing sources of truth, but do not resolve conflicts by guessing. Record evidence and affected artifacts.

Create an adoption assessment using `templates/ADOPTION-REPORT.md`. If the repository already has an equivalent assessment format, use it instead.

### Phase 3 — Migration proposal

Produce a staged plan containing:
- Existing artifact and its UEW role.
- Gap or conflict.
- Proposed change.
- Risk and impact.
- Whether owner approval is required.
- Preservation or rollback approach.

Prefer mapping and referencing existing documents over copying or rewriting them.

A canonical product specification does not have to be renamed to `docs/PRODUCT.md`. If an existing PRD or equivalent already serves as the authoritative product source, retain it and reference its path from project instructions and configuration as appropriate.

### Phase 4 — Approved integration

After approval:
1. Pin the selected UEW release and immutable reference in project configuration.
2. Add or minimally adapt project-level agent instructions.
3. Add local policy snapshot or pinned local reference.
4. Connect existing documents to UEW authority and navigation.
5. Add only missing minimum artifacts.
6. Integrate selected skills and harness adapters where supported.
7. Preserve existing source code, task identifiers, issue history, decisions, and useful conventions.
8. Record accepted deviations and unresolved gaps.

### Phase 5 — Validation

Check that:
- Existing build and test workflows still work.
- Project requirements and architecture have not been silently changed.
- No existing history or useful project knowledge was lost.
- A compatible agent can identify project rules and active work from repository state.
- The project is pinned to the intended UEW version and immutable reference.

Record actual commands and observed results. Do not mark a validation as passed based only on a plan or tabletop simulation.

## Approval boundaries

Do not perform destructive restructuring, mass documentation rewrites, issue migration, branch-policy changes, CI changes, deployment changes, or security-setting changes without explicit approval.

Do not interpret adoption as authorization to change product scope or implementation behavior.

## Completion criteria

Adoption is complete when the project has an agreed UEW configuration, a documented mapping from existing artifacts to UEW, approved high-priority gaps addressed or tracked, and validation results recorded. Adoption may be staged; incomplete optional controls must be clearly identified rather than represented as complete.
