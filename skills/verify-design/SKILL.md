---
name: verify-design
description: Use when auditing implemented code against P3 interface contracts and design notes after implementation in a repo that adopted the kit (ai-config.yaml).
---

# Verify design (post-P4)

Implementation vs P3 detailed design. Authority: `{docs.schema}`, `{docs.design}`,
`{docs.architecture}` layer map.

## Goal

Audit in-scope implementation against design/schema without claiming phase exit.

## Completion

- Structured `compliance_audit` (`authority: design`) with verdict
  `pass` | `gaps_found` | `blocked`.
- Evidence: cited design/schema sections plus `commands_run` via `validation-gates`.
- **step complete**. No commit or tracker writes.

## Stop / Ask

- Stop **blocked** when required implementation paths or gate commands are missing.
- Ask before expanding audit scope.
- Do not mark conformance without comparing design → actual files.

## Required (Inspect)

- Load `ai-config.yaml`
- Changed implementation files under audit
- Design/schema **sections** cited by the slice
- [reference.md](reference.md)

## Conditional

- Traceability matrix implementation column
- `{docs.architecture}` when boundaries disputed
- `validation-gates` for evidence

## Do not preload

- Domain history, full schema, full requirements, full PLAYBOOK

## Workflow

1. For each in-scope artifact: design/schema → actual files.
2. Map design elements to gates via the matrix; run `validation-gates`.
3. Emit `compliance_audit` per [reference.md](reference.md).
4. Hand off gaps to `design` or `implementation`; then `verify-requirements`.
