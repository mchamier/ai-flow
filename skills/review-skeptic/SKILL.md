---
name: review-skeptic
description: Use when performing the mandatory sceptic persona review of a frozen V-model phase package in a repo that adopted the kit (ai-config.yaml).
disable-model-invocation: true
---

# Review sceptic

Falsify the package against requirements, bootstrap reality, and compatibility claims.
Independent session — no other persona reports first.

## Goal

Produce an independent sceptic report that attacks false greens and bootstrap honesty.

## Completion

- Persona report follows [../review/reference.md](../review/reference.md) with
  falsifiable claims and `requirements_checked`.
- **step complete**. Does not adjudicate or pass the gate.

## Stop / Ask

- Stop if other persona reports are loaded first or planned commands are treated as green.
- Do not edit the reviewed package in this pass.

## Required (Inspect)

- Load `ai-config.yaml`
- Frozen package + report template
- Touched requirement IDs / claims in the freeze (not the whole SRS)

## Focus

- Planned gates presented as green
- External/unrelated checks conflated with this repo's `{gates.*}`
- Portfolio snapshot used as evidence that Open work is closed
- Missing `commands_run`

Emit report per [../review/reference.md](../review/reference.md).
