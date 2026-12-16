# Universal Engineering Workflow (UEW)

A reusable, harness-agnostic engineering methodology for building and maintaining software projects—from solo MVPs to production systems and high-assurance, multi-team environments.

UEW is designed to work with AI coding agents and human developers. It is not tied to a specific model, vendor, IDE, or task-management platform.

## Start here

If you are an AI coding agent or a developer integrating UEW:

1. Read [MANIFEST.md](MANIFEST.md).
2. Read the [Distribution and Implementation Architecture](docs/DISTRIBUTION-ARCHITECTURE.md).
3. For a new repository, use [UEW Init](skills/init/SKILL.md).
4. For an existing repository, use [UEW Adopt](skills/adopt/SKILL.md).

Do not load the entire framework by default. Follow the manifest's reading order and load only the selected profile, relevant domain extensions, and procedure.

## Core idea

UEW separates the engineering methodology from the tools used to execute it:

- **Specifications** define the rules and governance requirements.
- **Profiles** scale governance cumulatively with project risk and organizational complexity.
- **Domain extensions** provide technology-specific practices.
- **Project configuration** selects the applicable profile, extensions, and providers.
- **Skills** package repeatable procedures for compatible agents.
- **Harness adapters** expose project instructions through tool-specific conventions.
- **Project documentation** preserves product knowledge, technical decisions, and development state.

The project repository—not an agent conversation—is the durable source of project context.

## Governance model

Profiles are cumulative:

`Core → Profile A → Profile B → Profile C`

- **A — Solo / MVP:** lightweight governance for an owner-led project.
- **B — Production / Small Team:** additional controls for production operation and shared contribution.
- **C — Multi-team / High Assurance:** stronger coordination, assurance, and auditability for complex or high-risk systems.

Domain extensions (for example Android, embedded, backend, or web) apply independently of governance profile.

## Current status

UEW is under active specification and validation. See [VERSION](VERSION) and [MANIFEST.md](MANIFEST.md) for the current development version and component status. Draft specifications are not yet a stable production standard.

## Repository structure

- `specifications/` — normative Core, profiles, and domain extensions.
- `docs/` — framework architecture and design records.
- `schemas/` — machine-readable project configuration contracts.
- `skills/` — reusable agent procedures.
- `templates/` — project artifact templates.
- `adapters/` — harness-specific integration.
- `examples/` — illustrative consuming projects.
- `tests/` — conformance and portability validation.

## Principles

- Harness and model agnostic.
- Explicit project-owner authority over product scope.
- One clear source of truth for each type of project knowledge.
- Risk-proportionate governance and verification.
- Additive profile upgrades.
- Explicit, reproducible UEW version pinning.
- Non-destructive adoption of existing projects.
- Skills and remote access are conveniences, not runtime dependencies.

## Repository

https://github.com/riancintiyo/agent-workflow
