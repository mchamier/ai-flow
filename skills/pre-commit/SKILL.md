---
name: pre-commit
description: Use when changes are about to be committed and the configured pre-commit gates and mandatory doc-sync must run first in a repo that adopted the kit (ai-config.yaml).
---

# Pre-commit gate

Invoke before every commit (Land phase). Work from the consuming repository root.

## Goal

Prove the exact commit slice is checked, documented, and safe to hand to `commit`.

## Completion

- Required `{gates.precommit}` commands pass for the changed scope, `doc-sync` is
  complete, and `skills-sync` ran when workflow contracts changed.
- This gate does not itself mean **landed**.

## Stop / Ask

- Stop on a missing target, failed check, doc-sync gap, or ambiguous staging.
- If the slice requires a gate and `{gates.precommit}` is empty: fail closed
  (`environment-blocked`, `next_owner: user`).
- Ask only when resolving the failure requires a material scope choice.

## Required (Inspect)

- Load `ai-config.yaml`
- `git status` / `git diff` / `git diff --cached`
- Owning domain card if handoff may be stale

## Conditional

- `doc-sync` — mandatory on the same diff
- `skills-sync` — when workflow/skills changed
- `validation-gates` — execute `{gates.precommit}`

## Do not preload

- Domain history, full PLAYBOOK, full requirements, full schema

## Workflow

1. Classify the slice (docs-only vs implementation vs process).
2. Run `doc-sync`.
3. Run every `{gates.precommit}` command via `validation-gates` (fail closed).
4. Confirm intended files are the ones that will be staged.
5. Hand off to `commit` only when the user asked to commit.
