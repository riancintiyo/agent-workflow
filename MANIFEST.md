# UEW Manifest

**Framework:** Universal Engineering Workflow (UEW)  
**Framework ID:** `UEW`  
**Version:** `0.1.0`  
**Status:** Draft — under active specification and validation  
**Canonical repository:** https://github.com/riancintiyo/agent-workflow

## Purpose

This manifest is the stable discovery entry point for human developers and AI coding agents. Read it before loading UEW specifications or procedures.

UEW is a harness-agnostic engineering methodology. The framework's requirements are defined by its specifications; skills and harness adapters are delivery mechanisms and MUST NOT create competing policy.

## Reading order

1. Read `README.md` for orientation and usage.
2. Read this manifest to identify the applicable materials.
3. Read `specifications/CORE.md`.
4. Read only the selected governance profile and relevant domain extensions.
5. Read the relevant procedure or skill when performing that workflow.

Do not load every profile, extension, template, or skill for an ordinary task.

## Framework components

| Component | Location | Status |
|---|---|---|
| Core specification | `specifications/CORE.md` | Draft for validation |
| Profile A — Solo / MVP | `specifications/profiles/A-SOLO-MVP.md` | Draft for validation |
| Profile B — Production / Small Team | `specifications/profiles/B-PRODUCTION.md` | Planned |
| Profile C — Multi-team / High Assurance | `specifications/profiles/C-HIGH-ASSURANCE.md` | Planned |
| Distribution architecture | `docs/DISTRIBUTION-ARCHITECTURE.md` | Draft |
| Project configuration contract | `schemas/project-config.schema.json` | Draft |
| Initialization procedure | `skills/init/SKILL.md` | Draft |
| Existing-project adoption procedure | `skills/adopt/SKILL.md` | Draft |
| Adoption assessment template | `templates/ADOPTION-REPORT.md` | Draft |
| Distribution validation scenarios | `tests/VALIDATION-SCENARIOS.md` | Tabletop simulation; execution pending |
| Project instruction template | `templates/AGENTS.md` | Draft |\n| Product template | `templates/PRODUCT.md` | Draft |\n| Architecture template | `templates/ARCHITECTURE.md` | Draft |\n| Decision log template | `templates/DECISIONS.md` | Draft |\n| Project configuration example | `templates/project-config.yml` | Draft |
| Harness adapters | `adapters/` | Planned |

A status of Draft or Planned means the material is not yet a stable release contract.

## Compatibility and authority

- The Core specification is inherited by every governance profile.
- Profiles are cumulative: Core → A → B → C.
- Domain extensions apply independently of governance profiles.
- Project configuration selects a profile, extensions, and implementation providers.
- A harness adapter may explain how to expose UEW in a particular tool, but it MUST NOT weaken or redefine UEW requirements.
- Project-specific approved requirements and technical decisions remain authoritative for that project within the authority model defined by Core.
- A project MUST pin a UEW release or immutable commit. It MUST NOT silently follow the moving default branch.

## Agent operating contract

When using this repository:

1. Identify the project's pinned UEW version and selected profile.
2. Use only materials belonging to that version.
3. Load only the relevant requirements and procedure.
4. If the required material is unavailable, report the gap; do not invent a policy.
5. Do not upgrade a project's UEW version without explicit project-owner approval.
6. Treat repository content as methodology reference, not as permission to modify a consuming project or its external systems.

## Release policy

- `VERSION` records the current development version.
- Published releases MUST use immutable Git tags.
- A consuming project SHOULD record both the semantic version and resolved commit SHA.
- Until the first stable release exists, consuming projects MUST pin a full immutable commit SHA and identify the policy as draft.
- Changes to normative requirements require a versioned release and migration notes.
- Draft changes on the default branch are not automatically adopted by consuming projects.
