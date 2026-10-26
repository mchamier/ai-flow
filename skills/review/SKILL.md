---
name: review
description: Use when closing a V-model phase and running independent multi-persona review before the next phase or merge in a repo that adopted the kit (ai-config.yaml).
---

# Phase review (orchestrator)

Coordinate persona reviews. Route only.

**Exception budget:** phase review may Inspect more than a local edit, but stay
**section-scoped**.

## Goal

Freeze one phase package and coordinate independent checklist, sceptic, domain, and
gate decisions without editing the reviewed work in the same pass.

## Completion

- Package frozen; required persona/checklist reports complete; conflicts adjudicated;
  `review-gate` records the exit decision.
- Claim **phase passed** only when the gate passes; individual reports are **step complete**.

## Stop / Ask

- Stop on an unfrozen package, missing mandatory persona, unresolved disagreement, or
  missing phase evidence.
- Ask only when review exposes a material scope/contract decision.

## Required (Inspect)

- Load `ai-config.yaml`
- Owning domain card
- Freeze steps in [reference.md](reference.md)
- Phase checklist inputs only (see Route)

## Conditional

- `{docs.portfolio}` when portfolio claims are under review
- PLAYBOOK §2.1 when selecting persona models
- Design / architecture / schema **sections** cited by the freeze
- `traceability` when matrix mapping is part of the exit

## Do not preload

- Domain history unless falsifying a historical claim
- Full PLAYBOOK, full schema, all requirement files
- Unrelated domain cards

## Start

1. Freeze the review package ([reference.md](reference.md)).
2. Route to atomics; each persona opens only its Required set.
3. Missing gate commands = **blocked**.

## Route

| Step | Skill |
|------|-------|
| Persona selection | `review-assess` |
| P1 checklist | `review-requirements` |
| P2 checklist | `review-architecture` |
| P3 checklist | `review-design` |
| Sceptic | `review-skeptic` |
| Domain expert | `review-domain` |
| Resolve disagreements | `review-adjudicate` |
| Phase exit | `review-gate` |
| Matrix mapping | `traceability` |

## Hand off

| After | Skill |
|-------|-------|
| P3 approved | `implementation` |
| P4 approved | `verify-design` then `verify-requirements` |
| Land | `pre-commit` |
