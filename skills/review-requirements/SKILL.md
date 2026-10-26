---
name: review-requirements
description: Use when reviewing a frozen P1 requirements package — SRS IDs, acceptance, and traceability matrix — before sceptic and domain reviews in a repo that adopted the kit (ai-config.yaml).
disable-model-invocation: true
---

# Review requirements (P1)

Structured SRS review before personas. Post-implementation audit: `verify-requirements`.

## Goal

Run the P1 checklist on one frozen SRS/matrix package.

## Completion

- Checklist IDs are pass/fail/blocked with cited evidence.
- Report `phase_review` (`authority: requirements`).
- **step complete**. Does not skip personas or pass the gate.

## Stop / Ask

- Stop on an unfrozen package or invented satisfaction without acceptance criteria.
- Do not edit the SRS in the same review pass.

## Required (Inspect)

- Load `ai-config.yaml`
- Frozen package with `vmodel_phase: P1` and its requirement ID list
- Touched topic files only

## Checklist

| ID | Criterion | Fail when |
|----|-----------|-----------|
| KIT-P1-01 | Unique IDs matching `{requirement_ids.global}` | Duplicate or missing ID |
| KIT-P1-02 | Acceptance criterion per requirement | Untestable wording |
| KIT-P1-03 | Matrix row per in-scope ID | Gap or orphan row |
| KIT-P1-04 | Design/gate/verification columns | Empty target with no blocked note |
| KIT-P1-05 | Out-of-scope explicit | Scope creep without exclusion |
| KIT-P1-06 | Increment boundary honest | Later-increment work treated as Must now |
| KIT-P1-07 | NFR testable | Quality req without verification method |
| KIT-P1-08 | Language | Prose not `{language}` |
| KIT-P1-09 | Bootstrap honest | Claims done when gates/impl missing |

## Workflow

Walk checklist; cite section. `pass` → sceptic + domain; else → `requirements`.
