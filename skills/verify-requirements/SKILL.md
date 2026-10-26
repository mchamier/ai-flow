---
name: verify-requirements
description: Use when auditing implemented work against SRS acceptance criteria and the traceability matrix after implementation in a repo that adopted the kit (ai-config.yaml).
---

# Verify requirements (post-P4)

Implementation vs P1 SRS. Every in-scope requirement needs implementation and
verification evidence.

## Goal

Audit in-scope work against acceptance criteria and the traceability matrix.

## Completion

- `compliance_audit` (`authority: requirements`) covering every in-scope ID with
  status `satisfied` | `partial` | `missing` | `not_applicable` | `blocked`.
- Pass only when every in-scope row is satisfied or justified N/A with an out-of-scope citation.
- **step complete**.

## Stop / Ask

- Do not mark a requirement satisfied without implementation paths and gate evidence.
- Missing gate = **blocked**, not pass.
- Ask before changing SRS text.

## Required (Inspect)

- Load `ai-config.yaml`
- Touched requirement topic files for the audit scope
- Traceability matrix (+ out-of-scope notes for N/A)
- [../verify-design/reference.md](../verify-design/reference.md) template

## Conditional

- `validation-gates` / `{gates.precommit}`
- `traceability` when matrix rows are stale

## Workflow

1. List in-scope IDs from the freeze or matrix.
2. For each: acceptance → implementation path → gate command result.
3. Emit `compliance_audit`. Then `doc-sync` if claims changed.
