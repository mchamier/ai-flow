---
name: user-stories
description: Use when discussing, drafting, accepting, deferring, or backfilling a user story before a proposal, formal ADR, or requirements work in a repo that adopted the kit (ai-config.yaml).
---

# User stories

Capture one outcome and its user value before solution decisions or requirements.

## Goal

Record one concrete user outcome, motivation, boundaries, and user-facing acceptance
without choosing architecture, wire shape, or implementation.

## Completion

- One unkeyed `{tracker.draft_prefix}-<slug>.md` or keyed `<TRACKER-KEY>-<slug>.md`
  under `{docs.stories}` follows the template.
- An accepted story has concrete user-facing acceptance and no unresolved material
  outcome choice.
- **step complete** only. Acceptance does not authorize ADR, requirements, impl, tracker writes, or landing.

## Stop / Ask

- Stop on invented ADR, requirement, actor, motivation, or acceptance claims.
- Stop if a draft file allocates a tracker id as its own identity (H1 or `id` field)
  before `issue-delivery` returns the real key.
- Ask when outcomes change scope, value, compatibility, or success criteria.
- Ask before status `accepted` (except authorized retrospective backfill from an
  already accepted ADR).
- Ask for parent key + tracker-write approval before handing to `issue-delivery`.
- Do not edit proposals, ADRs, requirements, schema, or implementation here.

## Required (Inspect)

- Load `ai-config.yaml` (PLAYBOOK §2)
- `{context.process_card}` or owning domain card — metadata + Open work
- `{docs.stories_readme}`
- [../../templates/story.md](../../templates/story.md)

## Conditional

- Existing accepted ADR Context/Decision — read-only for authorized backfill
- `{docs.documentation}` when the story contract changes
- `issue-delivery` when the Story needs its tracker key
- `issue-program` when the user wants an Epic plus 3+ issues (do not write the Epic here)
- `decision-records` after the keyed outcome is accepted

## Do not preload

- Full PLAYBOOK, full requirements, full schema, domain history, unrelated ADRs

## Workflow

1. Frame one outcome (actor, problem, value, non-goals).
2. Ask on material choices; keep reversible wording assumptions explicit.
3. Write English (or `{language}`) using the story template. Keep `DRAFT` until tracker create.
4. Retrospective path: derive only from accepted ADR Context/Decision; do not copy solution text.
5. Identity through `issue-delivery` after parent + approval.
6. Trace: `Decisions: none yet` until ADRs exist; reciprocal headers when linked.
7. Hand off: keyed accepted outcome may go to `decision-records`. State that acceptance
   alone authorizes no downstream work.

## Hard boundaries

- Stories own intent; requirements own IDs matching `{requirement_ids.*}`; ADRs own trade-offs.
- This skill never performs external writes.
