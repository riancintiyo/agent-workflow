# Universal Engineering Workflow (UEW) — Core Specification

**Specification ID:** UEW-CORE-001  
**Version:** 0.1  
**Status:** Draft for validation  
**Applies to:** All UEW projects and governance profiles

## 1. Purpose

Universal Engineering Workflow (UEW) defines a reusable, harness-agnostic foundation for planning, building, verifying, releasing, and maintaining software.

It is intended for projects ranging from solo experiments and MVPs to production systems, embedded software, and multi-team products. UEW provides a common engineering foundation while allowing governance to scale with project risk, complexity, and collaboration needs.

UEW is independent of any specific AI model, coding harness, IDE, task tracker, hosting provider, programming language, or version-control platform. It can be followed by human developers, AI agents, or mixed teams.

UEW is a methodology, not a mandatory toolchain.

## 2. Design philosophy

UEW follows these rules:

- **Practical before ceremonial:** introduce a process or artifact only when it provides a clear engineering benefit.
- **Progressive governance:** increase controls in response to risk, production obligations, and collaboration complexity.
- **One source of truth:** each kind of project knowledge has a clear authoritative location.
- **Explicit ownership:** product and engineering decisions have accountable owners.
- **Traceable execution:** implementation work connects to approved outcomes and can be verified.
- **Preserved context:** project knowledge and development state survive interruptions and agent changes.
- **Tool independence:** tools implement the workflow; they do not define its principles.

## 3. Core principles

### UEW-001 — Single Source of Truth

Each category of project information MUST have a clear authoritative source.

Projects MUST avoid competing copies of requirements, decisions, technical contracts, and operational instructions. Other documents may summarize or link to an authoritative source, but must not silently become competing authorities.

### UEW-002 — Product Integrity

Implementation MUST remain within the approved product direction and scope.

An agent or contributor MUST NOT silently add features, remove requirements, change intended behavior, or reinterpret product goals as authorization for scope expansion.

Material scope changes require explicit approval from the designated product owner. Approved changes MUST be reflected in the canonical product specification before or as part of implementation planning.

### UEW-003 — Technical Integrity

Implementation MUST respect approved architecture, technical contracts, security constraints, and documented decisions.

When a task reveals a conflict or a consequential missing decision, the contributor MUST identify the issue and seek resolution from the responsible owner rather than inventing an authoritative decision.

### UEW-004 — Traceable Work

Meaningful implementation work MUST be connected to an identifiable task, approved requirement, defect, or explicitly authorized maintenance activity.

A task MUST communicate enough context for a contributor to understand the intended outcome and verify completion. Traceability should be useful, not ceremonial.

### UEW-005 — Isolated Execution

Work MUST be isolated sufficiently to prevent unrelated or concurrent changes from overwriting, corrupting, or obscuring one another.

The isolation mechanism is project-dependent. It may use branches, worktrees, separate checkouts, environments, containers, or other suitable mechanisms.

Isolation MUST be proportionate to concurrency and risk. A separate worktree is not mandatory for every task.

### UEW-006 — Verified Integration

Changes MUST be verified against their acceptance criteria and relevant quality requirements before they are treated as complete or integrated.

Verification MUST be proportionate to the change's behavior, risk, and affected system boundaries. A successful tool invocation alone is not proof that the intended outcome was achieved.

### UEW-007 — Progressive Governance

Governance MUST scale with project risk, production obligations, system criticality, and collaboration complexity.

A project MUST select a governance profile. Profiles inherit the Core and add controls; they MUST NOT weaken or replace Core requirements.

Projects may enable stronger controls early when their risk warrants them.

### UEW-008 — Context Efficiency

Contributors and agents SHOULD load only the context needed for the current task while preserving durable project knowledge.

Documentation SHOULD be concise, navigable, and non-duplicative. Task decomposition, reviews, handoffs, and repeated context loading SHOULD be used when they improve outcomes, not as mandatory ceremony.

Critical project knowledge MUST NOT exist only in a chat transcript, agent memory, or temporary session.

### UEW-009 — Harness Agnosticism

Project rules, requirements, decisions, and development state MUST remain independent of a particular AI harness, model, vendor, or session.

A compatible new agent or human contributor MUST be able to reconstruct the relevant project context from the repository and configured project systems without relying on the previous agent's conversation.

Harness-specific instruction files are adapters. They MUST point to canonical project instructions and MUST NOT create competing project policy.

## 4. Authority and information hierarchy

Projects SHOULD maintain the following authority model:

| Information | Authoritative source |
|---|---|
| Product purpose, users, scope, outcomes, requirements | Approved product specification |
| Shared interfaces, schemas, compatibility and technical constraints | Approved technical contracts |
| System structure and component responsibilities | Architecture documentation |
| Consequential technical choices and rationale | Architecture Decision Records (ADRs) or decision log |
| Implementation intent and acceptance criteria | Task record |
| Actual behavior | Source code and executable tests |
| Repository operating rules and navigation | `AGENTS.md` or equivalent canonical project instructions |
| Temporary investigation and session notes | Temporary working context, promoted when consequential |

The approved product specification defines **what** the product should do. Technical contracts define shared constraints and interfaces. Architecture describes **how** the system is structured. Decisions explain why consequential choices were made. Tasks define bounded implementation work. Source code and tests express and verify implementation.

`AGENTS.md` provides operating instructions and navigation. It MUST NOT override approved product requirements, technical contracts, or project decisions.

### 4.1 Conflict resolution

When authoritative sources conflict, the contributor MUST:

1. Identify the conflicting sources and affected work.
2. Inspect relevant history and decision records.
3. Stop the affected implementation or integration decision.
4. Ask the responsible owner to resolve the conflict.
5. Record the resolution in the appropriate authoritative source.

Unaffected work may continue when it does not depend on the unresolved conflict.

No contributor or agent may resolve an authority conflict by silently choosing whichever instruction is easiest to implement.

## 5. Minimum project artifacts

A UEW project SHOULD maintain the following artifacts, using equivalent existing files when appropriate:

| Artifact | Purpose |
|---|---|
| `AGENTS.md` | Canonical repository operating instructions and navigation for agents and contributors |
| `README.md` | Project overview, setup, development, and usage |
| `docs/PRODUCT.md` | Canonical product purpose, scope, requirements, and outcomes |
| `docs/ARCHITECTURE.md` | System structure, boundaries, and important technical constraints |
| `docs/DECISIONS.md` | Index or record of consequential technical and product decisions |

Additional documents—such as API contracts, security model, threat model, deployment, operations, data model, or contribution guidance—SHOULD be created when justified by the project.

Projects MUST NOT create empty documents or duplicate content solely to match a template. Existing equivalent documents may be mapped to these roles.

### 5.1 Repository instructions

The canonical project instruction file SHOULD be concise. It should explain:
- Applicable UEW version, profile, and extensions.
- Project-specific rules and constraints.
- Documentation authority and navigation.
- How to identify and execute tasks.
- Verification expectations.
- Where durable development state is recorded.

Harness-specific files (for example `CLAUDE.md`, Cursor rules, or harness configuration) SHOULD reference the canonical project instructions rather than copy and diverge from them.

## 6. Product integrity and scope management

Every project MUST have an identifiable product owner or authorized decision-maker, even when that person is also the sole developer.

Before substantial implementation, the project SHOULD establish:
- Product purpose and intended users.
- Problem or need being addressed.
- Scope and key capabilities.
- Explicit non-goals.
- Intended outcomes or success criteria.
- Important constraints.

A contributor may clarify requirements, correct defects in documentation, and make implementation-level decisions within approved scope.

A new feature, material behavior change, removal of a requirement, or change to product direction requires explicit owner approval. The approval mechanism may be lightweight or formal according to the selected profile.

Deferred ideas and backlog items are not automatically approved implementation scope.

## 7. Universal engineering lifecycle

UEW defines the following lifecycle. It is a logical sequence, not a requirement that every task use separate documents, meetings, or agent handoffs.

1. **Identify** — establish the problem, request, defect, or opportunity.
2. **Define** — clarify expected outcome, scope, constraints, and acceptance criteria.
3. **Track** — create or update the task record when work needs traceability.
4. **Understand** — inspect relevant requirements, architecture, code, dependencies, and existing behavior.
5. **Plan** — choose an implementation and verification approach proportionate to complexity and risk.
6. **Implement** — make the smallest coherent change that achieves the approved outcome.
7. **Verify** — run relevant tests, checks, and manual validation.
8. **Review** — inspect correctness, maintainability, security, scope, and unintended effects at a risk-appropriate level.
9. **Integrate** — merge or otherwise incorporate verified changes using the project's integration controls.
10. **Record** — update durable documentation, decisions, task state, and remaining work where relevant.

For a trivial change, several steps may be performed together. High-risk changes may require explicit plans, independent review, or additional evidence.

## 8. Task management

Projects SHOULD use a task-management system appropriate to their scale. GitHub Issues is a supported default implementation, not a UEW dependency. Other trackers, local files, or project-management systems may be used.

A meaningful task SHOULD include:

- **Context:** why the work is needed and relevant background.
- **Expected Outcome:** what should be true when the task is complete.
- **Acceptance Criteria:** observable conditions for completion.
- **Verification:** how the outcome will be checked.
- **Dependencies:** when applicable.
- **References:** relevant requirements, designs, contracts, decisions, code, or related tasks.

Tasks SHOULD be sized by complexity, uncertainty, risk, and coordination needs. UEW does not prescribe a universal line count, point scale, or fixed number of subtasks.

EARS, Gherkin, or other structured requirement formats SHOULD be used selectively when they improve precision, testability, or shared understanding. They are not mandatory for every task.

Objectives and key results (OKRs), where useful, belong at product or feature outcome level rather than being mechanically assigned to every implementation task.

## 9. Execution isolation and interruption handling

Contributors MUST avoid overwriting or discarding another contributor's work. They MUST NOT discard uncommitted changes without authorization.

The project selects isolation mechanisms based on:
- Whether work is concurrent.
- Whether contributors touch overlapping files or interfaces.
- Whether urgent work must proceed independently.
- Whether changes need separate environments or credentials.
- The cost and risk of integration conflicts.

When work is interrupted, the contributor SHOULD preserve:
- Current branch, worktree, or environment.
- Completed work and relevant commits.
- Uncommitted changes.
- Remaining work and next action.
- Findings, verification performed, and blockers.
- Pending decisions and dependencies.

A handoff note is useful when work changes hands or context cannot be reconstructed easily. A handoff note does not replace preserving the actual code, files, environment, or task state.

## 10. Universal quality gates

Before work is considered complete, the contributor MUST establish that:

1. The agreed acceptance criteria are satisfied.
2. Relevant tests and checks have been run, or their omission and reason are recorded.
3. The resulting changes have been inspected.
4. No unauthorized product scope or requirement change was introduced.
5. Relevant documentation and decisions have been updated.
6. Known blockers, limitations, and remaining work are visible.

Projects SHOULD define applicable build, test, lint, static analysis, formatting, and security checks. The specific checks depend on the technology and risk.

Review depth MUST be proportionate to impact and uncertainty. Self-review is a valid baseline; independent review is appropriate when complexity, security, data integrity, architecture, or production impact justifies it.

## 11. Context continuity and harness portability

Project context is divided into three categories:

### 11.1 Persistent Project Knowledge

Long-lived knowledge that defines the project:
- Product specification and approved requirements.
- Architecture and technical contracts.
- Decisions and rationale.
- Security and operational constraints.
- Canonical project instructions.

This information belongs in version-controlled project documentation or another explicitly designated durable system.

### 11.2 Operational Development State

Information needed to understand current execution:
- Active tasks and their status.
- Branches, worktrees, and relevant commits.
- Completed and remaining work.
- Dependencies and blockers.
- Verification performed and results.
- Pending decisions and integration state.

This information belongs in task records, version control, and concise durable development notes as appropriate.

### 11.3 Temporary Agent Context

Short-lived reasoning, exploration, intermediate hypotheses, and session notes. It may remain in a session when not consequential, but MUST be promoted to durable project records when it affects requirements, decisions, implementation, or future work.

### 11.4 Agent switching

A new compatible agent SHOULD be able to:
1. Read canonical project instructions.
2. Identify the pinned UEW version and selected profile.
3. Locate the active task and its acceptance criteria.
4. Read relevant product and technical documentation.
5. Inspect repository state and recent changes.
6. Determine completed work, remaining work, verification, and blockers.

A project MUST NOT depend on a specific agent's hidden memory to continue safely.

### 11.5 Handoff

A handoff SHOULD be created when transferring incomplete work, pausing a complex investigation, or changing harnesses where the current state is not obvious.

A useful handoff includes task, branch/worktree, completed work, remaining work, findings, verification, blockers, pending decisions, uncommitted changes, and the next recommended action.

### 11.6 Harness adapters

Harness-specific instruction files and configurations are adapters to the canonical project instructions. They MUST NOT become independent sources of project policy.

### 11.7 Portability validation

Projects SHOULD periodically test whether a fresh agent or human contributor can reconstruct project context without access to previous chat sessions. The test should use repository state and configured project systems.

## 12. Extensibility and governance profiles

UEW consists of four layers:

1. **Core Foundation** — universal engineering principles and lifecycle.
2. **Governance Profiles** — cumulative controls for different risk and collaboration levels.
3. **Domain Extensions** — technology-specific engineering practices.
4. **Project Configuration** — selected profile, extensions, tools, and project constraints.

Profiles inherit cumulatively:

`Core → Profile A → Profile B → Profile C`

- **Profile A — Solo / MVP:** minimal, practical governance for an owner-led project.
- **Profile B — Production / Small Team:** production and collaboration controls for shared, customer-facing systems.
- **Profile C — Multi-team / High Assurance:** advanced coordination, assurance, and audit controls.

Profiles add requirements. They MUST NOT remove, weaken, or contradict the Core.

Domain extensions are independent of governance profiles. A project may combine, for example, Profile A with Android and embedded extensions, or Profile B with backend and infrastructure extensions.

Project configuration records the selected profile, enabled extensions, and relevant implementation providers.

## 13. Harness-neutral validation scenarios

A UEW implementation SHOULD be evaluated against these scenarios:

1. A solo developer can build an MVP without unnecessary enterprise governance.
2. A project can switch between compatible AI harnesses without losing durable context.
3. Multiple agents can work concurrently without overwriting one another's changes.
4. An urgent fix can be handled without destroying or silently abandoning ongoing work.
5. An agent cannot silently expand approved product scope.
6. A project can use UEW without GitHub Actions, GitHub Issues, or a particular harness.
7. A project can move from Profile A to B without restructuring its product documentation or rewriting task history.
8. A human developer can follow UEW without AI assistance.

These are validation scenarios, not claims that testing has already occurred.

## 14. Compliance and acceptance

A project conforms to UEW Core when it can demonstrate that:

- It has identifiable authoritative sources for product and technical knowledge.
- Product scope changes are owner-controlled.
- Meaningful work is traceable and has verifiable outcomes.
- Execution is isolated sufficiently for the project's concurrency and risk.
- Integration and quality checks are appropriate to the change.
- Governance is selected and scaled through a cumulative profile.
- Critical project knowledge and operational state are durable and portable.
- Harness-specific configuration does not override canonical project policy.

A project may document justified deviations or non-applicable controls. Such deviations MUST NOT be used to silently weaken a mandatory Core requirement.

## 15. Specification governance

UEW specifications are versioned. Changes to normative requirements MUST be reviewed for effects on profiles, extensions, templates, skills, adapters, and consuming projects.

Clarifications that do not change intended requirements SHOULD be distinguished from normative changes.

Consuming projects SHOULD pin a UEW version or immutable commit. Upgrades MUST be explicit and SHOULD include a comparison of changed requirements and migration impact.

This specification is a draft until its validation scenarios and distribution model have been exercised against representative projects.
