---
name: adr-rollout
description: Use when expanding formal ADRs into requirements and schema design in dependency-ordered waves in a repo that adopted the kit (ai-config.yaml).
---

# ADR → requirements rollout (orchestrator)

Route a wave campaign that turns formal ADRs into testable requirements and schema
design. Do not implement atomic edit or review workflows here.

## Goal

Route one ADR→requirements→schema wave in `{docs.decisions_todo}` dependency order
without merging edit, review, or commit into this orchestrator.

## Completion

- Active wave has increment tags, matrix / ADR Requirements headers, and schema
  updates for authored Must requirements (or explicit deferred scope).
- Evidence: wave status row in `{docs.decisions_todo}` plus cited requirement/schema paths.
- **step complete**. Does not authorize P4 implementation, phase exit, or commit.

## Stop / Ask

- Stop when shape is still open — route to `decision-records` first.
- Stop before inventing requirements for a later ADR while earlier Must rows are unstable.
- Ask before treating later-increment authoring as current-increment Must execution.

## Required (Inspect)

- Load `ai-config.yaml`
- `{docs.decisions_todo}` wave status
- Target formal ADR(s) under `{docs.adr_dir}`
- `{docs.requirements}` index only

## Conditional

- Owning domain card when the wave owns that domain
- Atomic skills in Route — open each skill's Required only
- `pre-commit` → `commit` when the user asks to land

## Do not preload

- Domain history, full PLAYBOOK, full schema, all requirement topic files

## Route (one wave)

| Step | Skill |
|------|-------|
| Shape still open | `decision-records` |
| Gap vs ADR Must consequences | `requirements-tracing` |
| Author SRS / matrix | `requirements` |
| Schema section for the wave | `design` (after Must rows exist) |
| Phase exit | `review` |
| Land docs | `pre-commit` → `commit` |

## Wave discipline

1. Follow `{docs.decisions_todo}` order.
2. Authoring ≠ authorizing later-increment execution.
3. After each wave: update ADR `Requirements:` header, matrix rows, TODO status.
4. Implementation stays unauthorized until the governing ADR's review + increment allow it.

## Do not

- Copy atomic steps from `requirements` / `design` / `review` into this file.
- Claim gates green when commands are missing.
- Mix commit or tracker upload into the rollout.
