---
name: review-architecture
description: Use when reviewing a frozen P2 architecture package — layer map and requirement mapping — before sceptic and domain reviews in a repo that adopted the kit (ai-config.yaml).
disable-model-invocation: true
---

# Review architecture (P2)

## Goal

Run the P2 checklist on one frozen architecture package.

## Completion

- Checklist IDs pass/fail/blocked with evidence from `{docs.architecture}` and matrix
  architecture column. Report `authority: architecture`. **step complete**.

## Stop / Ask

- Stop on an unfrozen package or bootstrap-honesty failures that block P2.
- Do not edit architecture in the same pass.

## Required (Inspect)

- Load `ai-config.yaml`
- Frozen P2 package; `{docs.architecture}` sections under review
- Touched matrix architecture-column rows

## Checklist

| ID | Criterion | Fail when |
|----|-----------|-----------|
| KIT-P2-01 | Layers and ownership named | Ambiguous owner |
| KIT-P2-02 | In-scope requirements mapped | Matrix architecture column empty |
| KIT-P2-03 | Increment boundary | Out-of-scope layers treated as in-scope |
| KIT-P2-04 | Bootstrap note | Planned components claimed as present |
| KIT-P2-05 | Compatibility / authority | Silent contract change |

`pass` → sceptic + domain; else → `architecture`.
