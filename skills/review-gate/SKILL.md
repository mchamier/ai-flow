---
name: review-gate
description: Use when deciding whether a V-model phase may exit after persona reviews and traceability evidence are complete in a repo that adopted the kit (ai-config.yaml).
disable-model-invocation: true
---

# Review gate

Adjudicate G0–G5 with traceability from `traceability`.

## Goal

Issue one evidence-based phase-exit decision for the frozen package.

## Completion

- G0–G5 and applicable phase minimums are passed, failed, or blocked with cited evidence.
- **Phase passed** only for a passing gate.

## Stop / Ask

- Stop on missing evidence, persona report, traceability, or unresolved adjudication.
- Include `blocker_type`, `next_owner`, and the missing item.
- Ask only when the gate depends on a material user decision — not to waive evidence.

## Required (Inspect)

- Load `ai-config.yaml`
- Adjudicated persona / checklist reports for the freeze
- Phase evidence minimums (commands / checklist)

## Gates

| Gate | Pass when |
|------|-----------|
| G0 Intake | Package frozen, phase + scope recorded |
| G1 Selection | Assess matches dispatched personas |
| G1a Checklist | P1/P2/P3 checklist pass when applicable |
| G2 Independent | All reports submitted with independence |
| G3 Resolution | No open blocker/major; conditionals documented |
| G4 Evidence | Phase-appropriate `commands_run` |
| G5 Exit | Traceability complete; blocked items explicit |

Do not skip G4 by citing CI memory. Empty required `{gates.precommit}` = G4 blocked.
