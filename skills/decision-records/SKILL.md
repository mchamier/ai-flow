---
name: decision-records
description: Use when discussing, drafting, revising, reviewing, accepting, deferring, or promoting a design decision, ADR, or ADR-like proposal in a repo that adopted the kit (ai-config.yaml), including requests to talk a decision through, write it down, or prepare an ADR.
---

# Decision records

Capture one architectural decision without silently turning discussion into
implementation or a formal ADR.

## Goal

Record one decision's options, evidence, ownership, and independent
decision/review/implementation states without authorizing downstream work implicitly.

## Completion

- The owning proposal or formal ADR records scope, alternatives, status, invariants,
  verified traces, unresolved choices, and the next owning skill.
- Recorded/accepted is **step complete**; promotion, phase exit, impl, and landing are separate.

## Stop / Ask

- Stop on invented requirement IDs, missing cited evidence, unclear ownership, or
  edits to requirements/schema/implementation in this workflow.
- Stop formal promotion when no accepted User Story exists or reciprocal
  `User stories:` / `Decisions:` headers disagree.
- Ask before accepting a material choice, promoting, creating its tracker Task, or
  authorizing implementation.
- Route through `user-stories` when the outcome is missing or not accepted.

## Required (Inspect)

- Load `ai-config.yaml`
- `{docs.decisions_readme}` + `{docs.decisions_todo}`
- `{docs.stories_readme}` and the linked accepted story when promoting
- Existing proposal under `{docs.proposals_dir}` if it owns the concern
- [../../templates/proposal.md](../../templates/proposal.md) and [../../templates/adr.md](../../templates/adr.md)

## Conditional

- `{docs.documentation}` when promoting
- Cited evidence files (requirements / architecture / schema **sections**) — read-only
- PLAYBOOK §3.1 when implementation is authorized
- `requirements-tracing` / `review` / `doc-sync` after promotion

## Do not preload

- Domain history, full PLAYBOOK, full schema, full requirements
- Implementation trees as edit targets

## Storage

| Intent | Record |
|--------|--------|
| Discuss / ADR-like / later | `{docs.proposals_dir}/<topic>-proposal.md` |
| Explicit formal ADR | `{docs.adr_dir}/<topic>/NNNN-<slug>.md` |
| Implement accepted decision | Stop; route to P1–P4 owner |
| Requirement shape changes | Hand off to `requirements-tracing` |

ADR filename: zero-padded 4-digit id, hyphen, kebab slug (topic, not ticket).
H1: `# ADR NNNN — Title`. Ticket ids belong in `Context ticket:`, not the filename.

Formal promotion: at least one accepted story; ADR lists story keys; each story lists
`Decisions: ADR NNNN`.

## Workflow

1. Frame one question, scope, non-goals, evidence, owner. Reuse an existing record when the subject exists.
2. Compare options; ask on material contract/compatibility/authority/failure semantics.
3. Record three states: decision / review / implementation (see proposal template).
4. Verify cited requirement IDs; never invent them.
5. Promote only on explicit instruction after reciprocal traces.
6. After promotion, if shape is fixed, hand off to `requirements-tracing`.
7. Before implementation: PLAYBOOK §3.1 (tracker Task under user-named parent).

## Do not

- Edit schema or production implementation in this workflow.
- Invent passing gates or implementation status.
