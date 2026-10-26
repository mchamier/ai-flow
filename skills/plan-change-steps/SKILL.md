---
name: plan-change-steps
description: Use when splitting a ticket or implementation into a numbered sequence of commits, writing a change plan file, ordering tests before refactors, or keeping chore/refactor/test/functional kinds from mixing in one step.
---

# Plan change steps

Write a sequence of **shippable** steps that reach the ticket goal. Save the plan
under `{docs.plans}` in the consuming repo (default `.plans/` when the key is absent;
create the directory if needed). Do not edit product code in this skill.

Each step is exactly one **Kind**:

| Kind | Meaning | Conventional `type` |
|------|---------|---------------------|
| chore | no structure or behavior (style, dead imports, unused files, pipeline) | `chore`, `docs`, or `ci` |
| refactor | structure change, behavior preserved | `refactor` |
| test | tests / test helpers only | `test` |
| functional | observable behavior change | `feat` or `fix` |

Do not map chore to `style`. Title grammar stays in `commit`.

## Ordering

1. Test coverage for the area **before** refactor when coverage is weak.
2. Preparatory refactor and chore **before** functional when they shrink the feature diff.
3. **Expand** the new path before **removing** the old (separate steps).
4. No new red reason on main. A pre-existing ticket failure may remain until the
   fixing functional step.
5. Cross-cutting: seam → migrate callers in slices → delete old.

## Step fields

Numbered, small, one logical change (may map to 1+ commits of the same Kind):

- **Kind**
- **Intent** — one sentence WHAT
- **Motivation** — one sentence WHY (ticket, smell, or "preparatory for step N")
- **Done when** — tests or commands to run
- **Risk** (optional) — public API, persistence, concurrency

## Workflow

1. Research the codebase. Scratch exploration is not a numbered step.
2. List smells / seams relevant to the goal (brief).
3. Propose ordered steps. Every refactor step must satisfy `refactoring`
   preconditions. If there is no seam and no tests, plan a spike or rewrite, not
   a refactor chain.
4. Check each step: one hat; does not exceed the ticket; preparatory refactors
   cite a later step number; Kind matches the `commit` type table.

## Artifact

Markdown under `{docs.plans}` with: Goal, ticket id(s), optional smells note,
numbered steps. Do not cite private or local-only notes.

## Handoff

Implement one numbered step at a time (`implementation`; structure-only steps under
`refactoring`). If Kind is wrong mid-work, **stop** and update the plan before mixing
hats. Do not commit unless the user asked (`commit`).
