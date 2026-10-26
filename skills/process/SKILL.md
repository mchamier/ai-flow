---
name: process
description: Use when starting work in a repo that adopted the kit (ai-config.yaml), or when deciding which atomic workflow applies to stories, ADRs, requirements, design, implementation, review, validation, or landing.
---

# Process (orchestrator)

Route kit work to one atomic skill. Do not implement atomic workflows here.

## Goal

Select one owning domain and atomic workflow for the authorized task without
preloading or implementing unrelated concerns.

## Completion

- Repository, scope, domain, atomic skill, and required model class are explicit.
- This routing step alone is only **step complete**.

## Stop / Ask

- Stop when `ai-config.yaml` is missing (`environment-blocked`, `next_owner: user`).
- Stop and report a routing gap when no registered skill or domain owns the task.
- Ask before expanding repository scope, crossing a material contract, or an external write.

## Start every session

1. Work from the consuming git repository root. Load `ai-config.yaml` (PLAYBOOK §2).
2. **Route:** classify the task; **emit a Route card** before the first edit. Open
   **one** atomic skill below. Resolve domain via `{context.index}` when paths are known.
   Pick `model:` per PLAYBOOK §2.1 / `{models.*}`.
3. **Inspect:** one domain card under `{context.dir}` (metadata + Open work +
   **Must not claim**). Open `{docs.portfolio}` only when the domain is unclear or
   cross-domain.
4. Do **not** preload full requirements, schema, architecture, design, or the full
   PLAYBOOK. History (`{context.history}`) is out of Inspect budget.
5. Follow the skill's **Required** / **Conditional** / **Do not preload**. Context-miss
   and Decide / Ask / Stop: PLAYBOOK §2.
6. Tracker Story: parent key + approval per PLAYBOOK §3. Formal ADR implementation:
   Task under that parent per §3.1.

## Route to atomic skills

| Task | Skill |
|------|-------|
| V-model phase review | `review` |
| Requirement ↔ gate matrix | `traceability` |
| ADR → requirements + schema waves | `adr-rollout` |
| User outcome / unkeyed draft | `user-stories` |
| Tracker Story create / key / transitions | `issue-delivery` |
| Epic + 3+ child issues, or gap audit → tickets | `issue-program` |
| PR/MR, tracker, or team-chat reply in the user's name | `outward-replies` |
| Layer choice + trace wiring | `requirements-tracing` |
| SRS / global requirements (P1) | `requirements` |
| Architecture / layer map (P2) | `architecture` |
| Decision discussion or formal ADR | `decision-records` |
| Schema / interface design (P3) | `design` |
| Production code + tests for an approved slice, or a bug fix (P4) | `implementation` |
| Function size / helper count while writing code | `atomic-functions` |
| Numbered change plan / one Kind per step | `plan-change-steps` |
| Structure-only change (two hats) | `refactoring` |
| Validators / repo tooling | `validator-development` |
| Configured executable gates | `validation-gates` |
| Post-impl vs design | `verify-design` |
| Post-impl vs requirements | `verify-requirements` |
| Pre-commit | `pre-commit` |
| Documentation sync | `doc-sync` |
| Tighten existing prose (explicit) | `simplify-prose` |
| Skill pack alignment | `skills-sync` |
| Git commit | `commit` |
| ADR Task under user-named parent | PLAYBOOK §3.1 |

## V-model boundary

- Left: P1 → P2 → P3 → P4 (`implementation`, plus repo-specific atomics when present).
- Right: P3' / P2' / P1' via `validation-gates`.
- Missing or empty required gate = **blocked**, not green.

## Do not

- Copy atomic steps into this orchestrator.
- Cite private or local-only notes in tickets or PR/MR text.
- Allocate a local ID for a new User Story or invent a tracker key.
- Implement a formal ADR without its tracker Task when `{tracker.require_parent_epic}`.
- Invent the parent epic/parent key.
- Preload history or the full normative tree “for safety”.
- Route work that a repo-local skill pack owns (domain models, runtime or deployment
  handoffs) through this kit — defer to that pack.
