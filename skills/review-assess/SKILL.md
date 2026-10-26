---
name: review-assess
description: Use when classifying review criticality and selecting sceptic, domain, and optional specialist personas for a frozen V-model package in a repo that adopted the kit (ai-config.yaml).
disable-model-invocation: true
---

# Review assess

Classify criticality/complexity and select personas per [reference.md](../review/reference.md).
Assign `model:` slugs per PLAYBOOK §2.1 / `{models.*}`.

## Goal

Select checklist, sceptic, domain, and optional specialist personas for one freeze.

## Completion

- Assess output lists `next_skills` and `persona_models`.
- **step complete**. Does not run personas or pass the gate.

## Stop / Ask

- Stop on an unfrozen package or missing phase identity.
- Ask only when criticality depends on a material user scope decision.
- Do not invent model slugs outside the allowlist.

## Required (Inspect)

- Load `ai-config.yaml`
- Frozen package + [reference.md](../review/reference.md)
- PLAYBOOK §2.1 (section only)

## Do not preload

- Other persona reports, full PLAYBOOK, full schema, all requirements

## Phase checklist routing

| `vmodel_phase` | Checklist skill |
|----------------|-----------------|
| P1 | `review-requirements` |
| P2 | `review-architecture` |
| P3 | `review-design` |
| P4 / right-arm | skip checklist; personas + `validation-gates` evidence |
