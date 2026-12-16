# UEW Governance Profile A — Solo / MVP

**Specification ID:** UEW-PROFILE-A-001  
**Version:** 0.1  
**Parent:** UEW-CORE-001  
**Status:** Draft for validation

## 1. Purpose

Profile A defines the minimum practical governance for a project led by one primary owner, including solo developers using AI agents and small numbers of concurrent contributors.

It is intended for prototypes, experiments, MVPs, early products, and projects where the owner retains direct responsibility for product and engineering decisions.

Profile A minimizes overhead while preserving product integrity, technical clarity, traceability, safe execution, verification, and context portability.

## 2. Applicability

Use Profile A when:
- One person is the primary product and engineering decision-maker.
- The project is a prototype, MVP, personal project, or early-stage product.
- A small number of contributors or agents may assist.
- Production obligations and organizational coordination do not yet justify Profile B.

Profile A is the default for a new UEW project unless another profile is explicitly selected or the project's risk requires stronger controls.

A project may adopt individual stronger controls early without formally upgrading its profile.

## 3. Inheritance

Profile A inherits every UEW Core principle and requirement unchanged.

Profile A adds practical defaults and clarifications for owner-led projects. It MUST NOT weaken Core requirements.

When a project has a high-risk feature or boundary—such as sensitive data, destructive operations, exposed authentication, or safety-relevant behavior—the owner MUST apply controls proportionate to that risk even if the project remains on Profile A.

## 4. Project initialization

### 4.1 Minimum repository baseline

A new Profile A project SHOULD include:

- `AGENTS.md`
- `README.md`
- `docs/PRODUCT.md`
- `docs/ARCHITECTURE.md`
- `docs/DECISIONS.md`
- `.gitignore`

Equivalent existing documents may be used. Do not create empty files merely to satisfy this list.

Additional documents are created only when needed by the product, technology, or risk.

### 4.2 Product baseline

Before substantial implementation, the owner and contributor SHOULD establish in `docs/PRODUCT.md`:

- Purpose.
- Intended users.
- Problem or need.
- Initial scope and key capabilities.
- Explicit non-goals.
- Intended outcomes or success criteria.
- Important constraints.

The product specification is the canonical source of product scope. Do not duplicate it in a task tracker or project README as a competing authority.

### 4.3 Architecture baseline

`docs/ARCHITECTURE.md` SHOULD explain the main system structure, major components, boundaries, important dependencies, and relevant constraints.

Keep it lightweight and update it when consequential structural changes occur.

Record consequential technical choices in `docs/DECISIONS.md` or focused ADRs. Do not create an ADR for every ordinary implementation choice.

### 4.4 Agent instructions

Keep `AGENTS.md` concise. It SHOULD describe:
- UEW version, Profile A, and enabled extensions.
- Project-specific constraints and conventions.
- Documentation authority and navigation.
- How to identify active work.
- Relevant verification commands.
- Context-loading expectations.

Harness-specific files SHOULD reference `AGENTS.md` rather than reproduce its rules.

## 5. Operating governance

### 5.1 Ownership

The project owner has final authority over product scope, priorities, and consequential project decisions.

The owner may delegate implementation and investigation to agents or contributors. Delegation does not transfer final product accountability unless explicitly agreed.

### 5.2 Context loading

At the start of a task, a contributor SHOULD read:
1. `AGENTS.md`.
2. The active task and acceptance criteria.
3. Relevant sections of `docs/PRODUCT.md`.
4. Relevant architecture and decisions.
5. Affected code, tests, dependencies, and existing conventions.

Read only what is relevant. Do not reload every project document for every small task.

### 5.3 Task management

GitHub Issues is the default task-management implementation, but it is not mandatory. A project may use another tracker or a lightweight local task list.

A meaningful task SHOULD include:
- Context.
- Expected Outcome.
- Acceptance Criteria.
- Verification.
- Optional Dependencies and References.

Use EARS, Gherkin, or another structured format selectively when it makes requirements clearer or more testable.

Do not create unnecessary subtasks or impose a fixed task size. Decompose work when it reduces uncertainty, improves verification, enables useful parallelism, or makes progress easier to manage.

OKRs may be used for product or feature outcomes. They are not required for individual implementation tasks.

### 5.4 Definition of Ready

A task is ready when:
- Its purpose and expected outcome are understandable.
- The scope is sufficiently clear.
- Important constraints and dependencies are known or identified.
- Acceptance criteria or another suitable verification approach exists.

A task does not need exhaustive detail before investigation can begin. Unknowns may be represented as explicit discovery work.

### 5.5 Definition of Done

A task is complete when:
- Its acceptance criteria are satisfied.
- Relevant tests, builds, and checks pass, or omissions are explained.
- The resulting diff has been inspected.
- Relevant documentation and decisions are updated.
- Known blockers and remaining work are visible.
- No unauthorized scope expansion has occurred.

## 6. Product scope management

The owner is the final authority for product scope.

The following may normally proceed without separate scope approval when they remain within approved intent:
- Clarifying ambiguous wording.
- Correcting documentation errors.
- Choosing implementation details within approved technical constraints.
- Refactoring necessary to deliver an approved outcome.
- Fixing defects that violate an existing requirement.

The following require explicit owner confirmation:
- Introducing a new feature or capability not already approved.
- Materially changing intended user behavior.
- Removing or materially changing an approved requirement.
- Changing product direction or intended users.
- Expanding scope in a way that materially changes effort, risk, or commitments.

Approval may be a clear confirmation in the normal project conversation or task workflow. Profile A does not require a formal change-request document or committee.

After approval, update `docs/PRODUCT.md` before or as part of planning the affected implementation.

Ideas in a backlog, notes, or agent suggestions are not automatically approved scope.

## 7. Git and execution strategy

### 7.1 Branching

The default integration branch is `main`.

Use short-lived branches when they provide useful isolation, for example:
- `feat/issue-123-description`
- `fix/issue-456-description`
- `chore/description`

A separate `dev` or `staging` branch is not required by default. Add long-lived branches only when the deployment or collaboration model justifies them.

Direct commits to `main` MAY be acceptable for trivial, low-risk changes when there is no meaningful parallel work or integration risk. Meaningful behavioral changes SHOULD use an isolated branch.

### 7.2 Worktrees and parallel work

Worktrees are optional, not mandatory for every task.

Use a separate worktree or equivalent isolated checkout when:
- Multiple agents or contributors work concurrently.
- Tasks touch overlapping files or shared interfaces.
- An urgent fix must proceed independently.
- Switching tasks would otherwise risk losing or mixing changes.
- Separate environments are needed for safe verification.

A sibling directory such as `../worktrees/` is a practical default when using Git worktrees, but projects may choose another location.

### 7.3 Preservation

Never discard uncommitted work without authorization. Before switching tasks or cleaning a working directory, inspect its state and preserve changes that may belong to ongoing work.

## 8. Interruption handling

When an urgent task interrupts ongoing work:

1. Classify urgency, scope, risk, and independence.
2. Inspect and preserve the current task's branch, worktree, and uncommitted changes.
3. Choose a separate branch, worktree, or environment if work must proceed concurrently.
4. Implement and verify the urgent task.
5. Integrate it using the project's normal lightweight process.
6. Reconcile the original task and update its recorded state.

Do not silently abandon, overwrite, or misrepresent the original work.

A written handoff is useful when the next action or state would otherwise be unclear. It is not mandatory for every short interruption.

## 9. Quality and verification

### 9.1 Verification

Use checks appropriate to the changed behavior and affected components. Typical checks may include:
- Build or compilation.
- Unit tests.
- Relevant integration or end-to-end tests.
- Linting, formatting, or static analysis.
- Manual verification for behavior not adequately covered by automation.

Do not run unrelated or excessively expensive checks without a reason. Do not claim a check passed unless it was actually run and its result observed.

### 9.2 Review

Self-review is the default.

Independent or cold review is RECOMMENDED for:
- Complex or uncertain changes.
- Authentication, authorization, or security-sensitive work.
- Data migrations or destructive operations.
- Architecture or shared-contract changes.
- High-impact user-facing behavior.
- Changes where the implementer has limited confidence.

Profile A does not require an independent reviewer or a fixed number of approvals for every change.

### 9.3 Security baseline

Every Profile A project MUST:
- Keep secrets out of source control and ordinary logs.
- Avoid exposing sensitive configuration or personal data unnecessarily.
- Use dependencies responsibly and address known material vulnerabilities.
- Protect user data according to the product's actual data sensitivity.
- Add safeguards for destructive or irreversible operations.
- Apply stronger controls when risk warrants them.

A formal compliance framework, mandatory threat-model document, or enterprise security program is not required for every Profile A project.

## 10. Context continuity and harness switching

Project knowledge MUST remain in project documentation and configured project systems, not solely in an AI session.

A compatible new agent SHOULD be able to reconstruct:
- Project purpose and approved scope.
- Architecture and important decisions.
- Active task and acceptance criteria.
- Current branch or worktree state.
- Completed and remaining work.
- Verification already performed.
- Blockers and pending owner decisions.

When switching harnesses during incomplete work, create a concise handoff if the state is not otherwise clear. Preserve the actual files, patches, branches, and uncommitted work; a handoff note alone is not sufficient.

Harness adapters MUST reference the canonical project instructions and MUST NOT introduce competing policy.

## 11. Automation

Use automation when it reduces repeated effort or catches meaningful errors.

Useful baseline automation may include:
- Build and test execution.
- Linting, formatting, and static checks.
- Dependency and secret hygiene checks.
- A lightweight CI workflow where the project benefits from it.

GitHub Actions is optional. UEW does not require a particular CI provider or a complex pipeline for every MVP.

Do not add automation that creates more maintenance than value.

## 12. Profile A completion criteria

A Profile A project is operating in accordance with this profile when:

- The project has an identifiable owner and approved product baseline.
- Canonical product and technical knowledge can be located.
- Repository instructions explain the applicable workflow.
- Meaningful work is tracked with enough context and verification.
- Scope changes are explicitly owner-approved.
- Git isolation is appropriate to concurrency and risk.
- Changes receive relevant verification and diff inspection.
- Security safeguards are proportionate to actual risk.
- Project state can survive interruptions and harness changes.
- The workflow remains lightweight and does not impose unnecessary enterprise controls.

These criteria describe the expected operating state. They are not evidence that a particular project has already passed practical validation.

## 13. Relationship with other profiles

Profile A inherits UEW Core. Profile B adds production and small-team controls without replacing Profile A or requiring the project to restructure its product documentation, architecture, task history, or decisions.

Profile C adds further controls for multi-team and high-assurance contexts.

A project may adopt an individual Profile B or C control early when risk justifies it. Formal profile selection should reflect the project's overall operating context, not prevent sensible safeguards.
