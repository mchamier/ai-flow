---
name: validator-development
description: Use when adding or changing validators, schema rules, or repo tooling that enforces design in a repo that adopted the kit (ai-config.yaml).
---

# Validator development

Maintain executable checks that enforce `{docs.schema}` / design rules.

## Goal

Add or change a validator so a design rule is fail-closed in `{gates.*}` without
broadening product implementation.

## Completion

- New/changed check exists on disk; `{gates.precommit}` or `validation-gates` lists the
  **current** command; matrix row updated via `traceability`.
- **step complete**. Does not mark requirements satisfied.

## Stop / Ask

- Stop if the command does not exist yet — label **planned**, never present as green.
- Ask before changing public schema grammar or increment DoD.

## Required (Inspect)

- Load `ai-config.yaml`
- Touched `{docs.schema}` / design sections
- Existing gate scripts or test targets in the repo

## Conditional

- `validation-gates` to run the command
- `traceability` when mapping changes
- `doc-sync` when operator commands change

## Do not preload

- Unrelated implementation, full PLAYBOOK, domain history

## Workflow

1. Name the rule and the requirement IDs it protects.
2. Implement the smallest check; keep it hermetic when the repo requires that.
3. Register the exact command in `ai-config.yaml` `{gates.precommit}` (or document why
   it is a non-precommit gate).
4. Run it; record `commands_run`. Missing binary = blocked.
