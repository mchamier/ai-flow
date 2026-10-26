---
name: review-domain
description: Use when performing the mandatory domain-expert persona review of a frozen V-model phase package in a repo that adopted the kit (ai-config.yaml).
disable-model-invocation: true
---

# Review domain expert

Validate domain meaning against the SRS and increment scope. Independent session —
no other persona reports first.

## Goal

Produce an independent domain-expert report on meaning, actors, and invariants for the freeze.

## Completion

- Persona report follows the template with `requirements_checked` and concrete findings.
- **step complete**. Does not adjudicate or pass the gate.

## Stop / Ask

- Stop if other persona reports are loaded first or the package is unfrozen.
- Ask only when domain semantics expose a material product decision.
- Do not edit implementation or requirements in this pass.

## Required (Inspect)

- Load `ai-config.yaml`
- Frozen package + [../review/reference.md](../review/reference.md)
- Touched domain semantics / requirement IDs in the freeze

## Focus

- Actor and outcome match the linked stories
- Terms used consistently with `{docs.schema}` / architecture
- Silent widening of authority, identity, or failure semantics
