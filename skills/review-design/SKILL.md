---
name: review-design
description: Use when reviewing a frozen P3 design package — scoped interface contracts and design notes — before implementation or persona reviews in a repo that adopted the kit (ai-config.yaml).
disable-model-invocation: true
---

# Review design (P3)

Structured pre-implementation design review. Post-P4: `verify-design`.

## Goal

Run the P3 checklist on one frozen design package.

## Completion

- Checklist IDs pass/fail/blocked with schema/design-note evidence.
- Report `authority: design`. **step complete**. Does not authorize P4 or phase exit.

## Stop / Ask

- Stop when implementation would proceed before P3 pass, or gates are assumed green
  without commands.
- Do not edit schema/design in the same pass.

## Required (Inspect)

- Load `ai-config.yaml`
- Frozen P3 package; `{docs.schema}` / `{docs.design}` **sections** in the freeze
- Package requirement / design-column pointers

## Checklist

| ID | Criterion | Fail when |
|----|-----------|-----------|
| KIT-P3-01 | Must requirements exist | Design without matrix Must rows |
| KIT-P3-02 | Grammar/invariants specified | Ambiguous public contract |
| KIT-P3-03 | Negative cases | Only happy path |
| KIT-P3-04 | Gate mapping | Planned command presented as current |
| KIT-P3-05 | Trace to architecture | Orphan design element |

`pass` → sceptic + domain; else → `design`.
