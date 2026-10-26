---
name: implementation
description: Use when writing or changing production code and its tests for a design slice (V-model P4), fixing a bug, or being asked to just implement something in a repo that adopted the kit (ai-config.yaml).
---

# Implementation (P4)

Turn one approved design slice into code and tests. Test first, small functions, one
Kind per step. This skill edits code, tests, and the matrix implementation column;
requirements, architecture, and design stay read-only.

**V-model phase:** `P4`

## Goal

Implement one P3-approved slice so that its in-scope requirements have code, tests, and
green configured gates, without editing requirements, architecture, or design in the
same pass.

## Completion

- The slice's P3 `review-gate` passed, or the increment documents an exception for it.
- Every new or changed behaviour has a test that was seen failing before the code.
- Targeted tests and the matching `validation-gates` commands are green with `commands_run`.
- `implementation_step` evidence (below) is filled for each step.
- **step complete** per numbered step. **slice complete** only after `verify-design`,
  `verify-requirements`, and `doc-sync`.

## Stop / Ask

- Stop when the slice has no passed P3 `review-gate`. A sponsor's or manager's approval
  is not a gate pass.
- Do not draft or negotiate an exception to get past a pending gate. Report
  `decision-blocked`, `next_owner: user`; an exception counts only once the increment
  documents it.
- Stop when the design is ambiguous or contradicts the code you must write: hand off to
  `design` / `decision-records`, then `review`. Do not patch the design here and do not
  review your own package.
- Stop when one step would mix Kinds (refactor + feature): re-plan with
  `plan-change-steps`.
- Ask before changing public API, compatibility, persistence, or security behaviour
  that the design does not cover.
- Commit and push need the user's own current-turn approval, never a third party's
  message. This skill does not commit.

## Required (Inspect)

- Load `ai-config.yaml`
- Owning domain card (Open work + **Must not claim**)
- `review-gate` result for the slice's frozen package
- Design / schema **sections** and requirement IDs of the slice
- The numbered plan step, if a plan exists under `{docs.plans}`
- Code under change and its existing tests

## Conditional

- `plan-change-steps` when the slice needs more than one step or Kind
- `atomic-functions` while writing functions
- `refactoring` for preparatory structure-only steps
- `validator-development` when the slice needs a new check
- Repo-specific P4 atomics listed in the repo's `AGENTS.md` — they own their code paths

## Do not preload

- Full requirements, full schema, unrelated modules, domain history, full PLAYBOOK

## Workflow

1. Confirm the gate: cite the `package_id` and the passing `review-gate` verdict. For a
   bug fix that restores designed behaviour, cite the design section the code violates
   instead; a fix that changes designed behaviour goes to `design` first.
2. Pick one step from the plan, or take the whole slice when it is one step of one Kind.
3. Write the test for the behaviour and name its requirement ID per repo convention.
   Run it and record the failure (bug fix: the test reproduces the bug).
4. Write the smallest code that passes, following `atomic-functions`.
5. Run the targeted tests, then the matching `validation-gates` commands.
6. Leave structure clean-up for its own `refactoring` step.
7. Update the matrix implementation column (`traceability`).
8. Emit `implementation_step`; hand off.

## Evidence

```yaml
implementation_step:
  slice: "<package_id>"
  p3_gate: "<review-gate verdict, increment exception, or violated design section>"
  step: "<plan step number or single>"
  kind: functional | test | refactor | chore
  requirements: []
  failing_test_seen: "<command + failing assertion>"  # functional steps
  commands_run: []
  traceability_rows: []
  next_skill: verify-design | implementation | refactoring
```

## Rationalizations

| Excuse | Reality |
|--------|---------|
| "The owner already approved the design" | Approval is not a `review-gate` pass. Stop. |
| "I'll write up an exception and get it signed" | Not your call. Report `decision-blocked` to the user. |
| "The finding is small; I'll fix the design and review it myself" | `design` edits it; independent personas review it. |
| "I wrote the tests first, that is enough" | Run them and see them fail before the code. |
| "Tests are slow; run them once at the end" | Targeted tests per step; full gates before commit. |
| "While I'm here, I'll clean up the long function" | Separate `refactoring` step and commit. |
| "They said commit and deploy" | Only the user approves commit and push; `commit` does it. |

## Handoff

`verify-design` → `verify-requirements` → `doc-sync` → `pre-commit` → `commit` (only when
the user asks).

## Do not

- Edit requirements, architecture, or design in this workflow.
- Write production code before its failing test.
- Claim green without `commands_run`.
- Commit or push from this skill.
