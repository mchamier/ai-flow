# Refactoring — catalog and smells

Prefer named moves over ad-hoc edits. If the IDE can perform the move, use the IDE.

## Catalog (common)

- Extract Function / Inline Function
- Extract Variable / Inline Variable
- Change Function Declaration (rename, reorder, add, remove parameters)
- Rename Variable / Rename Field
- Encapsulate Variable / Record / Collection
- Replace Magic Literal with Constant
- Replace Conditional with Polymorphism
- Replace Loop with Pipeline
- Split Phase
- Move Function / Move Field
- Combine Functions into Class / into Transform
- Replace Primitive with Object
- Introduce Parameter Object
- Remove Dead Code

## Smells (hint, not a verdict)

Refactor smells in code you are **about to change**, not every smell in the tree.

Mysterious Name · Duplicated Code · Long Function · Long Parameter List ·
Global / Mutable Data · Divergent Change · Shotgun Surgery · Feature Envy ·
Data Clumps · Primitive Obsession · Repeated Switches · Loops that should be
pipelines · Lazy Element · Speculative Generality · Temporary Field ·
Message Chains · Middle Man · Large Class · Alternative Classes with Different
Interfaces · Data Class · Refused Bequest · Comments that apologize for the code

## Checklists

**Before**

1. Tests cover the area and pass.
2. Working tree is clean for this concern.
3. Named catalog move.
4. Named reason (preparatory / comprehension / litter-pickup / planned / review).
5. Exactly one hat.

**After each step**

1. Compiles.
2. Tests green.
3. Diff is small and named by the move.
4. No behavior or feature leaked in.
5. Ready to commit as `refactor` only, or take the next small step.

## Performance

Do not optimize during refactoring. Do not refuse to refactor for fear of
performance. Measure hotspots later.

Source of the catalog: Fowler, *Refactoring* (with Beck). This file does not
replace the book.
