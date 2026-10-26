---
name: atomic-functions
description: Use when writing or refactoring code so each function stays small, single-purpose, and delegates to at most a few helpers (ideally up to 4 subfunctions), in any language.
---

# Atomic Functions

Write code as small, composable functions. A reader should grasp one function
without scrolling or holding a deep call tree in memory.

## When to use

- Implementing a feature or bugfix.
- Refactoring a long or nested function.
- Reviewing your own draft before handing it to `review` or a PR/MR review.

## Hard limits

| Rule | Target |
|------|--------|
| Function length | ≤ ~40 lines (body, excluding blank lines and doc comments) |
| Direct helper calls | ≤ **4** named project/local helpers per function |
| Nesting depth | ≤ 2 levels (`if` / `match` / loop inside one block) |
| Responsibility | One verb — parse, validate, map, publish, render, … |

If a function exceeds any limit, **stop and extract** before adding more logic.

## What counts as a subfunction

**Counts toward the limit of 4:**

- Calls to local `fn` / `def` / `function` helpers in the same module or a sibling helper module.
- Calls to private methods extracted for one concern (`self.build_payload()`, `parse_order_id()`).

**Does not count:**

- Standard library and framework APIs (`serde_json::from_str`, `z.parse`, `tokio::spawn`).
- Single-expression closures passed to `map` / `filter` / `then` (prefer named helpers when the closure grows).
- Getters, setters, and one-line constructors.
- Macro invocations (but prefer a named helper when the macro expands to divergent logic).

## Workflow

### 1. Plan before typing

1. Name the top-level entry function after its **outcome** (`publish_order_status`, `validate_request`).
2. List 2–4 steps; each step becomes one helper unless trivial (≤ 3 lines).
3. If you need more than 4 helpers, add an intermediate orchestrator or split the module.

### 2. Write top-down

1. Implement the entry function as a **short sequence** of helper calls plus glue (early returns, error propagation).
2. Implement helpers bottom-up; each helper obeys the same limits recursively.
3. Prefer **flat** control flow: validate → transform → act → respond.

### 3. Self-check before finishing

Run this checklist on every new or changed function:

- [ ] Name describes one action, not a paragraph.
- [ ] ≤ 4 direct local/helper calls.
- [ ] No block nested more than two levels deep.
- [ ] Magic values extracted to named constants.
- [ ] Errors carry context (`.with_context`, message with offending field/id).

If any box fails, extract a helper **before** moving on.

## Refactor triggers

Extract a helper immediately when you see:

- `// step 1` … `// step 4` comments inside one function.
- A branch duplicated in two arms of `match` / `if`.
- A loop body longer than ~10 lines.
- More than one `?` / `await` chain segment with different concerns.
- A function you cannot summarize in one sentence.

## Language notes

- **Rust:** prefer `fn` helpers over inline closures; use `macro_rules!` only for 10+ identical shapes.
- **Python:** one concern per `def`; extract nested logic from long scripts the same way.
- **TypeScript:** validate inputs with a schema library (for example Zod) at boundaries; keep UI event handlers thin — delegate to hooks/helpers.
- **Other languages:** the same limits apply; standard library and framework calls do not count toward the four.

## Comments vs doc comments

An **inline** comment exists only where the code cannot carry the intent: a
constraint, a trade-off, or a number the type system cannot express. Delete
comments that narrate the next line, the change history, or the plan.

An **API doc comment** (`///`, docstring) must add what the signature cannot:
failure modes, units, invariants, side effects, trade-offs. Delete a doc comment
that only restates the name. When doc comments feed generated API docs (OpenAPI
generators), treat them as user-facing text.

Keep change history and plan references out of the code. Put that context in the
commit message (`commit`), in the message's own words.

When the task is a structure-only change, follow `refactoring` (one hat) before
extracting helpers.

## Handoff

- Code for an approved design slice: `implementation`.
- Structure-only change / two hats: `refactoring`.
- Numbered commit plan: `plan-change-steps`.
- Gates for the changed code: `validation-gates`.
- Skill packs and orchestrators: `skills-sync` (a different meaning of “atomic”: workflow skills, not functions).

## Do not

- Split purely to satisfy the count while hiding coupled logic in opaque helpers.
- Extract one-liners used once unless they clarify a named step.
- Refactor unrelated functions in the same edit.

## Resources

- Examples and anti-patterns: [reference.md](reference.md)
