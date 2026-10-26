---
name: requirements-tracing
description: Use when choosing the requirement layer (global vs interface) and wiring traces (requirement↔ADR, implementation↔requirement) in a repo that adopted the kit (ai-config.yaml).
---

# Requirements tracing

Decide *where* a requirement belongs and *how* its trace is wired. Does not replace
file-edit atomics — routes to them.

## Goal

Choose the correct requirement layer and wire traces for one change.

## Completion

- Layer choice is explicit; IDs live in the correct home; declared links match the
  consuming repo's convention.
- **step complete**. Does not replace `requirements` SRS edits or P4 implementation.

## Stop / Ask

- Stop when interface behaviour would be placed in the global SRS, or grammar/NFR in
  an interface-only home.
- Ask before inventing IDs or reverse-link automation.
- Do not edit unrelated interfaces or ADR trees.

## Required (Inspect)

- Load `ai-config.yaml`
- Owning domain card
- Target home for the requirement (`{docs.requirements_dir}` or interface README)
- Governing ADR if the shape was decided

## Conditional

- Traceability matrix (via `traceability`)
- Schema traces grammar when the repo declares implementation→requirement links
- `requirements` / `decision-records` handoffs

## Do not preload

- Domain history, full schema, full requirements, full PLAYBOOK

## Choose the layer

| The requirement is about… | Layer | ID pattern |
|---------------------------|-------|------------|
| System-wide / how the system is constructed / NFR | Global SRS | `{requirement_ids.global}` |
| What a specific interface must do | Interface | `{requirement_ids.interface}` |

If unsure: behaviour tied to one interface → interface layer; a rule any interface must
obey → global.

## Author then wire

- Unique ID in the correct namespace; one testable statement + acceptance (Must/Should/May).
- Declare links one direction; reverse links stay manual unless the repo has a generator:

| Link | Typical direction |
|------|-------------------|
| derives | interface requirement → global requirement |
| implements | implementation → interface requirement |
| verifies | test/gate → requirement |
| governed-by | requirement → ADR |

This skill **verifies** cited IDs; it does **not** invent them. Global SRS prose is
`requirements`. Open decisions go to `decision-records` first.
