---
name: design
description: Use when editing interface contracts (schema), design notes, or P3 detailed design before implementation in a repo that adopted the kit (ai-config.yaml).
---

# Design (P3)

Design before implementation — scoped `{docs.schema}` / `{docs.design}` for the slice.

**V-model phase:** `P3`

## Goal

Turn approved requirements and architecture into scoped schema and interface design
ready for implementation, without editing production implementation.

## Completion

- Every changed design element traces to an in-scope requirement and has a validator
  or gate mapping where applicable.
- `review-design` passes for the frozen package; **phase passed** still requires `review-gate`.

## Stop / Ask

- Stop when Must requirements, architecture ownership, or review evidence is missing;
  do not begin P4 implementation.
- Ask before changing public grammar, compatibility, authority, or increment scope.

## Required (Inspect)

- Load `ai-config.yaml`
- `{docs.requirements}` index + owning topic file for this slice
- `{docs.design}` overview + matching `{docs.design_dir}/<topic>` only
- Target `{docs.schema}` sections for the slice (not the whole file)
- Governing ADR when touching trace conventions

## Conditional

- `{docs.architecture}` when layer disputes affect design
- `{docs.decisions_todo}` for residual waves
- `review` before implementation
- `doc-sync` on Land

## Do not preload

- Domain history, full schema, full requirements, full PLAYBOOK, unrelated interfaces

## Workflow

1. Confirm Must requirements exist in the matrix for this wave.
2. Specify grammar, invariants, and negative cases for the slice.
3. Map validator/gate rules to design elements (planned vs current — never fake current).
4. Freeze and `review` before P4 (`implementation`).
