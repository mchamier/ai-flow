---
name: refactoring
description: Use when restructuring existing code without changing observable behavior, wearing a refactoring hat vs a feature hat, applying named Fowler catalog moves, or deciding whether a cleanup is refactoring, a rewrite, or out of scope.
---

# Refactoring

A refactoring changes internal structure and **does not** change observable behavior.
If behavior changes, it is not a refactoring. Name it `feat` / `fix` and treat it as such.

**Hat rule:** wear exactly one hat per edit and per commit. Never both.

| Hat | Allowed | Forbidden |
|-----|---------|-----------|
| Refactoring | structure, names, extract/move/inline | new behavior, bugfixes |
| Feature | add or change behavior | unrelated restructure |

`atomic-functions` owns function size and helper count. This skill owns **when**
structure may change and how to prove behavior did not.

## Preconditions

Refactor only when all hold:

1. Fast, self-checking tests cover the code you will touch.
2. You can run those tests on demand.
3. Unrelated work is committed or stashed. Do not refactor on mixed state.
4. You can revert (git; small steps).

If a precondition is missing, add tests or land pending work first. Do not start.

## When to refactor

Valid reasons: **preparatory** (make the next change easy), **comprehension**
(encode what you just understood), **litter-pickup** (touched code, leave it
slightly better), **planned** tracked cleanup, **review** suggestion.

Do not refactor code you will delete, code you do not need to change, or the day
before a release unless it unblocks the release.

**Rule of three:** duplication twice is allowed. On the third occurrence, extract.

## Small steps

Each step must be small enough that you are confident behavior is preserved.

1. Name the catalog move (see [reference.md](reference.md)).
2. Apply it.
3. Compile / typecheck.
4. Run the tests for the area.
5. If red, undo the step. Do not debug a half-finished refactoring.

## Proof

Behavior is preserved when:

1. The test suite for the area stays green after each step.
2. Public signatures, return shapes, error contract, and observable side effects
   are unchanged, or the change is the explicit purpose of a **feature** step.

If tests do not cover a behavior you will touch, add a **test-only** step first
(`plan-change-steps`). Then refactor.

Crossing a published API: expand, keep the old form, deprecate, remove later.
A renamed public symbol is a behavior change for callers.

## Stop

Stop when the next feature is easy, the motivating smell is gone, the time budget
is spent, or you can no longer take green small steps.

If you cannot get the code into a tested small-step state, plan a rewrite or
strangle — do not call an unbounded restructure a refactoring.

## Red flags

- One commit with extract + new endpoint
- "While I am here" rename of an unrelated module
- Skipping tests because "it is only a move"
- Optimizing during the refactor
- Mixing `refactor` and `feat` types in one commit

| Excuse | Reality |
|--------|---------|
| Tiny behavior tweak with the extract | That is two hats. Split. |
| Tests are slow so I will run them at the end | Red mid-step is un-debuggable. |
| Same PR, separate files, fine | Same commit still mixes kinds. |

## Handoff

| Need | Skill |
|------|-------|
| Numbered steps / one Kind each | `plan-change-steps` |
| Function size after extract | `atomic-functions` |
| Behavior change for an approved slice | `implementation` |
| Commit title, recipe body, land | `commit` (do not commit from this skill) |
