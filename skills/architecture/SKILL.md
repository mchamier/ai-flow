---
name: architecture
description: Use when editing P2 architecture — layer map, increment scope, and requirement mapping before detailed design in a repo that adopted the kit (ai-config.yaml).
---

# Architecture (P2)

Architecture before schema and implementation.

**V-model phase:** `P2`

## Goal

Map in-scope requirements to increment boundaries and architecture elements before
detailed design or implementation.

## Completion

- `{docs.architecture}` updates for the slice: layers in scope, ownership, mappings.
- Matrix architecture column filled for in-scope requirement IDs.
- P2 exit still requires `review-gate`.

## Stop / Ask

- Stop when an in-scope requirement, architecture mapping, or required review artifact
  is missing.
- Ask before moving increment boundaries or changing compatibility, authority, or layer ownership.

## Required (Inspect)

- Load `ai-config.yaml`
- `{docs.architecture}` — sections you will edit
- Touched requirement rows in the traceability matrix (architecture column)

## Conditional

- Assumptions / increment plan when boundaries move
- `review` with `vmodel_phase: P2`
- `{docs.portfolio}` when portfolio architecture claims change

## Do not preload

- Domain history, full schema, full requirements, full PLAYBOOK, unrelated implementation

## Workflow

1. Name layers, components, and ownership for the increment slice.
2. Map each in-scope requirement to an architecture element.
3. Record bootstrap honesty: what exists vs planned.
4. Exit via `review` before `design` on the same slice.
