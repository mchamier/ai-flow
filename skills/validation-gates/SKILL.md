---
name: validation-gates
description: Use when running the configured executable gates (unit, integration, or system) from ai-config.yaml as evidence for a slice, a phase exit, or pre-commit.
---

# Validation gates

Run `{gates.precommit}` (and any extra commands the user named) as evidence for
P3' / P2' / P1' or pre-commit. Do not invent commands.

## Goal

Produce `commands_run` for the authorized slice using only configured, existing commands.

## Completion

- Each required command was executed; exit codes recorded.
- Missing binary or empty required list → **blocked**, not green.
- **step complete**.

## Stop / Ask

- Stop if `{gates.precommit}` is empty **and** the slice requires a gate (`evidence-blocked`
  or `environment-blocked`, `next_owner: user` to fill `ai-config.yaml`).
- Stop if a command is documented as planned but the file/target does not exist.
- Ask before adding new gate commands that change increment DoD.

## Required (Inspect)

- Load `ai-config.yaml`
- `git diff` / changed paths
- `{gates.precommit}` list

## Conditional

- `traceability` when mapping a new command into the matrix
- `validator-development` when the check itself must change

## Do not preload

- Full PLAYBOOK, unrelated tests, domain history

## Workflow

1. Select commands that match the changed paths (run all listed precommit commands
   when unsure).
2. Execute from the consuming repo root. Record exact command + exit code.
3. Fail closed: do not substitute a weaker command as a green gate.
4. Hand off to `verify-design` / `verify-requirements` / `pre-commit` as appropriate.
