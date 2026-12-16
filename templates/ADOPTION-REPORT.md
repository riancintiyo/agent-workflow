# UEW Adoption Assessment

**Project:** [Project name]  
**Repository:** [Repository URL or local path]  
**Assessment date:** [YYYY-MM-DD]  
**UEW version/ref:** [Version and immutable commit SHA]  
**Target profile:** [A / B / C]  
**Assessment status:** [Draft / Reviewed / Approved]

## 1. Executive summary

[Summarize current workflow maturity, major strengths, important gaps, and recommended adoption approach.]

## 2. Repository baseline

- Default branch:
- Current working-tree status:
- Existing harnesses or contributor workflows:
- Task-management provider:
- Build and test commands:
- Deployment / release process, if applicable:

## 3. Existing artifact mapping

| Existing path or system | Current purpose | UEW role | Action |
|---|---|---|---|
| | | | Keep / Map / Update / Add / Retire (approval required) |

Do not assume that a canonical product document must be named `docs/PRODUCT.md`. Record the existing authoritative path and reference it from project instructions when it already serves the role.

## 4. Compliance and gap assessment

| UEW requirement | Status | Evidence | Gap / risk | Proposed action |
|---|---|---|---|---|
| Core: Single source of truth | | | | |
| Core: Product integrity | | | | |
| Core: Technical integrity | | | | |
| Core: Traceable work | | | | |
| Core: Isolated execution | | | | |
| Core: Verified integration | | | | |
| Core: Progressive governance | | | | |
| Core: Context efficiency | | | | |
| Core: Harness agnosticism | | | | |
| Selected profile controls | | | | |

Allowed statuses: **Compliant/equivalent**, **Partial**, **Missing**, **Conflict**, **Not applicable**, **Not assessed**.

Every compliance claim should cite observable repository or system evidence. Do not use conversation memory as proof that a repository artifact or control exists.

## 5. Conflicts and decisions required

| Conflict / unknown | Affected sources | Impact | Owner decision required |
|---|---|---|---|
| | | | |

Do not silently reconcile conflicting requirements or decisions.

## 6. Proposed staged migration

| Priority | Change | Rationale | Risk / impact | Approval required | Preservation / rollback |
|---|---|---|---|---|---|
| | | | | | |

Prefer small additive changes. Keep existing product requirements, task identifiers, Git history, source code, and useful conventions.

## 7. Proposed UEW configuration

```yaml
uew:
  version: "0.1.0"
  source: "https://github.com/riancintiyo/agent-workflow"
  ref: "<immutable-commit-sha-or-release-tag>"
  profile: A
  extensions: []
  task_management:
    provider: none
  policy_snapshot: vendored
  adapters: []
```

This is a proposal until approved. Use a full immutable commit SHA where possible.

## 8. Validation plan

- [ ] Project instructions identify canonical sources.
- [ ] Product requirements and technical decisions are preserved.
- [ ] Existing task identifiers and history remain intact.
- [ ] Existing build and test workflows still work.
- [ ] UEW version and immutable reference are pinned.
- [ ] A fresh agent can locate the active task and relevant project context.
- [ ] No unapproved scope or implementation changes were introduced.

Record commands, results, dates, and evidence after actual execution.

## 9. Owner approval

**Approved scope of adoption:**  
[Record the exact approved changes.]

**Deferred changes:**  
[Record what is not included.]

**Owner approval:** [Name / identity and date, according to project convention]
