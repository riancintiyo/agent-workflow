# UEW Distribution Validation Scenarios

**Document ID:** UEW-TEST-DIST-001  
**Version:** 0.1.0  
**Status:** Tabletop simulation — execution pending

## 1. Purpose

Exercise initialization and adoption against representative project situations before treating the distribution architecture as stable.

This document distinguishes:
- **Tabletop simulation:** reasoned walkthrough of the written procedure.
- **Fixture test:** test using a controlled sample repository.
- **Live test:** execution against a real project repository and harness.

A tabletop simulation is not evidence that a skill, harness, or repository operation has actually executed successfully.

## 2. Scenario A — Initialize a new Android MVP

### Starting conditions

- A new, empty Git repository.
- One primary project owner.
- Android application, early MVP.
- No existing source code, product documents, task tracker, or CI.
- Owner selects Profile A, Android extension, and GitHub Issues.
- No stable UEW release has been published yet.

### Expected procedure

1. Agent reads UEW README and MANIFEST.
2. Agent reads the pinned Core and Profile A specifications, distribution architecture, applicable Android extension if available, and `uew-init`.
3. Agent inspects the target repository and confirms it is empty.
4. Agent proposes project configuration with Profile A, Android, GitHub Issues, and a full immutable UEW commit reference.
5. Agent generates concise `AGENTS.md`, `.uew/config.yml`, and applicable local policy snapshot.
6. Agent creates only relevant starter documents.
7. Agent guides the owner through product purpose, users, problem, scope, non-goals, outcomes, and constraints.
8. Agent reports created files and unresolved decisions without starting substantial implementation.

### Expected project result

```text
project/
├── AGENTS.md
├── README.md
├── .gitignore
├── .uew/
│   ├── config.yml
│   ├── MANIFEST.md
│   └── policy/
│       ├── CORE.md
│       └── PROFILE.md
└── docs/
    ├── PRODUCT.md
    ├── ARCHITECTURE.md
    └── DECISIONS.md
```

Architecture and decision documents may contain concise initial context or remain pending owner input; they must not contain invented decisions. The Android extension is included only when its specification exists and applies.

### Acceptance checks

- [ ] Correctly identifies the repository as new.
- [ ] Pins a full immutable UEW commit SHA or published release tag.
- [ ] Selects Core + Profile A and only relevant extensions.
- [ ] Generates concise project instructions.
- [ ] Keeps product scope in the canonical product document.
- [ ] Does not invent product requirements or architecture.
- [ ] Does not create external issues or services without authorization.
- [ ] Does not start substantial implementation during initialization.
- [ ] Project can be understood without the initialization chat.

### Tabletop result

**Outcome:** The written procedure is conceptually sufficient for the basic path.

**Gaps identified:**
- Project templates do not yet exist.
- Android extension does not yet exist.
- No stable UEW release tag exists; until one is published, initialization must pin a full commit SHA and label the policy as draft.
- No executable initializer or harness has been tested.

## 3. Scenario B — Adopt UEW into an existing project

### Starting conditions

Use Moment Companion as a representative existing product based on previously established project decisions. This is a scenario fixture, not a live repository inspection.

Known project context includes:
- Android-first personal memory logging product.
- Local-first storage and privacy-oriented design.
- SQLCipher selected for V1.
- Portable export containing JSON and attachments.
- Optional cloud backup considered separately.
- Product scope and design decisions already established.
- Existing product and technical work may be distributed across documents, discussions, and implementation artifacts.

Assume the actual repository may also contain source code, build configuration, task records, design assets, and harness-specific instructions. Their actual presence and condition must be inspected during live adoption.

### Expected procedure

1. Agent reads UEW MANIFEST, Core, Profile A, distribution architecture, and `uew-adopt`.
2. Agent inventories the actual repository, Git state, instructions, documentation, tasks, tests, and implementation.
3. Agent maps existing product requirements and decisions to UEW authority roles.
4. Agent identifies duplicate sources, gaps, conflicts, and unknowns.
5. Agent proposes a staged adoption plan with preservation notes.
6. Agent waits for approval before changing project policy or restructuring files.
7. After approval, agent adds the smallest required UEW integration artifacts.
8. Agent preserves existing requirements, decisions, code, task identifiers, and useful conventions.
9. Agent validates that existing build and test workflows remain intact.

### Example artifact mapping

| Existing project knowledge | UEW role | Adoption approach |
|---|---|---|
| Existing product requirements / PRD | Canonical product specification | Keep as canonical or map to `docs/PRODUCT.md`; do not duplicate |
| Existing technical architecture | Architecture | Retain and link from `AGENTS.md` |
| Recorded SQLCipher and export decisions | Technical decisions | Preserve and map to decision records |
| Existing GitHub Issues or other tasks | Task management | Keep identifiers and history |
| Existing agent instructions | Project operating instructions | Reconcile with UEW; preserve valid project-specific rules |
| Existing code and tests | Implementation and verification | Do not rewrite as part of adoption |

This is an intended mapping. The actual repository must be inspected before asserting that any artifact exists.

### Expected adoption result

- A pinned UEW configuration.
- A concise project-level instruction entry point.
- Existing project documents mapped to UEW authority roles.
- Only genuinely missing artifacts added.
- A gap register and staged migration plan.
- No unapproved changes to product scope, implementation, task history, or repository structure.

### Acceptance checks

- [ ] Existing repository and Git state inspected.
- [ ] Existing product requirements preserved.
- [ ] Existing technical decisions preserved.
- [ ] Existing task identifiers and history preserved.
- [ ] Conflicting sources identified rather than silently reconciled.
- [ ] No mass documentation rewrite.
- [ ] No destructive restructuring without approval.
- [ ] Existing build and test workflows remain intact.
- [ ] Project policy pins the selected UEW version and immutable reference.
- [ ] Fresh agent can identify project instructions and active work without the previous chat.

### Tabletop result

**Outcome:** The written procedure supports the intended non-destructive approach.

**Gaps identified:**
- No actual repository was supplied or inspected for this test.
- A standard adoption assessment report template is needed.
- A project's canonical PRD may live outside `docs/PRODUCT.md`; adoption must permit explicit mapping instead of forcing a rename.
- Prior conversation context must be reconciled against current repository artifacts; memory is not proof of current project state.

## 4. Cross-scenario findings

| Requirement | New project | Existing project |
|---|---|---|
| Pinned UEW version and immutable reference | Required | Required |
| Core + selected profile | Required | Required |
| Local project instructions | Generate | Add or reconcile |
| Local policy snapshot | Generate | Add or reconcile |
| Product documentation | Establish with owner | Preserve and map |
| Architecture and decisions | Establish only as known | Preserve and map |
| Task history | Start selected tracker if approved | Preserve |
| External side effects | Explicit authorization | Explicit authorization |
| Implementation changes | Not part of initialization | Not part of adoption unless separately approved |

## 5. Changes prompted by simulation

1. Project configuration must require an immutable `ref` in addition to the semantic version.
2. Before the first stable release, consuming projects must pin a full commit SHA and treat the policy as draft.
3. Existing project adoption must support mapping a canonical product document without requiring a filename change.
4. An adoption assessment report template is needed before live adoption testing.
5. Skills and templates remain unvalidated until exercised in real repositories and harnesses.

## 6. Execution status

No live initialization, adoption, harness execution, or project repository migration has been performed by this document.

Remaining:
- Create reusable project templates.
- Create an adoption assessment report template.
- Validate JSON Schema using a schema validator.
- Execute initialization against an empty test repository.
- Execute adoption against a real existing project after owner authorization.
- Test a cold start in at least two harnesses.
- Record actual results and evidence.
