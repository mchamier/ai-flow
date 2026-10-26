---
name: skills-sync
description: Use when the kit's workflow, paths, gates, or agent process changed and the skill pack, process route table, or PLAYBOOK index must match reality. Explicit invocation.
disable-model-invocation: true
---

# Skills pack sync

Align `{kit_root}/skills/*` with kit reality after process or tooling changes.

## Goal

Keep the kit skill pack, PLAYBOOK §11, and `process` route table aligned with facts.

## Completion

- Affected skills registered per checklist; orchestrator route table matches.
- Evidence: `skills_sync` YAML with `registration_complete`.
- **step complete**. Does not authorize commit.

## Stop / Ask

- Stop before batch-creating multiple skills without registering each one.
- Ask before rewriting PLAYBOOK §11 beyond the skill index or changing CONFIG schema.

## Required (Inspect)

- Affected `{kit_root}/skills/*/SKILL.md` (+ `process/SKILL.md`)
- `{kit_root}/PLAYBOOK.md` §11

## Workflow

### 1. Classify

| Type | Action |
|------|--------|
| New narrow workflow | Add `skills/<name>/` |
| Existing skill stale | Edit `SKILL.md` / `reference.md` |
| Routing gap | Update `process/SKILL.md` |

### 2. Registration checklist

- [ ] `{kit_root}/skills/<name>/SKILL.md` with frontmatter `name` equal to the directory
- [ ] Frontmatter `description` starts with `Use when` and lists triggers only
- [ ] Goal / Completion / Stop / Ask
- [ ] Optional `reference.md` one level deep
- [ ] `process/SKILL.md` route table
- [ ] PLAYBOOK §11 index
- [ ] `process/reference.md` if path keys changed
- [ ] CONFIG.example.yaml if a new config key is required
- [ ] Discovery links in each consuming repo (README adoption loop) cover the new directory

### 3. Report

```yaml
skills_sync:
  trigger: "<what changed>"
  action: created | improved | registered_only
  skills: []
  registration_complete: true | false
  open_items: []
```

## Do not

- Register a repo-local pack's skills in this kit, or kit skills in that pack.
- Put workflow steps in the orchestrator.
- Cite private or local-only notes inside skills.
