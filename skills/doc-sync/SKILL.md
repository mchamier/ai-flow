---
name: doc-sync
description: Use when repo documentation, domain handoff cards, the portfolio snapshot, or human how-to guides must follow a change during implementation, after review, or before commit in a repo that adopted the kit (ai-config.yaml).
---

# Documentation sync

Keep repo docs, human guides, and agent handoff aligned with the diff. Mandatory
inside `pre-commit`.

## Goal

Synchronize every documentation artifact mandated by the change class without
broadening implementation scope.

## Completion

- Every mandatory sync target is updated or recorded N/A with a concrete reason.
- `doc_sync` verdict is `complete` for this slice only.

## Stop / Ask

- Stop with `gaps` when a mandatory target is missing or stale.
- Ask when scope ambiguity prevents a truthful sync.

## Required (Inspect)

- Load `ai-config.yaml`
- `git diff` / change list
- Owning `{context.dir}` card
- `{docs.documentation}` sync matrix when it exists; else [reference.md](reference.md)

## Conditional

- `{docs.portfolio}` only when the summary row changes
- `{context.human_guides}` when commands, layout, workflow, or consumer contracts change
- `traceability` when matrix rows change
- `skills-sync` when skill pack / process registration changed

## Do not preload

- Domain history (append only when recording a historical event)
- Full PLAYBOOK, full requirements, full schema

## Workflow

1. Classify the diff: requirements | architecture | design | process | implementation |
   gates | user-guides | bootstrap-only.
2. Update matching targets (see reference default matrix).
3. Emit `doc_sync` YAML (reference).
