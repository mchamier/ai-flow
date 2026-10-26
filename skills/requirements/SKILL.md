---
name: requirements
description: Use when editing the SRS, global requirement IDs, acceptance criteria, or the traceability matrix (P1) in a repo that adopted the kit (ai-config.yaml).
---

# Requirements (P1)

Edit the SRS apex — testable global requirements with matrix rows. No production
implementation in this skill.

**V-model phase:** `P1`

## Goal

Produce testable, increment-scoped requirements with acceptance criteria and complete
traceability rows, without entering design or implementation.

## Completion

- Every changed global requirement has unique identity, acceptance, increment tag, and
  a matrix row.
- Scoped P1 package passes `review-requirements`; broader P1 exit requires `review-gate`.

## Stop / Ask

- Stop when shape is undecided; route to `decision-records`.
- Ask before changing increment scope, compatibility, authority, or other material contracts.

## Required (Inspect)

- Load `ai-config.yaml`
- Owning domain card
- `{docs.requirements}` index then **only** the topic file that owns the IDs

## Conditional

- Increment / out-of-scope notes
- `{docs.decisions_todo}` for residual waves
- `requirements-tracing` before authoring
- `review` before P2 on the same slice

## Do not preload

- Domain history, full schema, full PLAYBOOK, unrelated topic files, entire implementation tree

## Workflow

1. Unique ID matching `{requirement_ids.global}` + acceptance criterion.
2. Update the traceability matrix (requirement → design → gate → verification level).
3. State out-of-scope when expanding increment boundary.
4. Run `review` (P1) before P2 architecture on the same slice.
5. Hand off to `design` only after that wave's Must rows exist.

## Do not

- Start `design` for a wave before Must requirements exist.
- Cite private or local-only notes in exported artifacts.
