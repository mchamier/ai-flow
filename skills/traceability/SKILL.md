---
name: traceability
description: Use when mapping changes to requirement IDs, design elements, implementation paths, gate commands, and verification levels in the traceability matrix of a repo that adopted the kit (ai-config.yaml).
---

# Traceability

Maintain the matrix: every in-scope requirement → design element → implementation path
→ gate command → verification level.

## Goal

Keep the matrix aligned for affected requirement IDs after docs/tools/gate changes.

## Completion

- Each affected in-scope requirement has design → gate → verification level (or blocked).
- Evidence: updated/verified rows cited with gate commands.
- **step complete**. Does not mark a requirement satisfied without gate evidence.

## Stop / Ask

- Stop before inventing requirement IDs — use the SRS only.
- Stop and mark blocked when implementation or gate targets are not wired yet.
- Ask before changing verification levels that alter increment DoD.

## Required (Inspect)

- Load `ai-config.yaml`
- Owning domain card
- Matrix beside `{docs.requirements}` / `{docs.requirements_dir}`
- Changed artifacts / affected ID list

## Conditional

- Gate catalogue in design docs
- `verify-requirements` / `review-gate` after updates

## Do not preload

- Domain history, full schema, full requirements body, full PLAYBOOK

## Workflow

1. List affected IDs from the diff (do not invent).
2. Fill or correct: design element, implementation path, exact gate command, level.
3. Empty `{gates.precommit}` / missing command → `blocked`, not pass.
4. Hand off to `doc-sync` if human docs cite the same commands.
