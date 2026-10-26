---
name: issue-program
description: Use when decomposing a gap audit or multi-item initiative into one tracker Epic plus child issues (3+ items), or when the user asks for an epic and its tasks from a spec-vs-code report.
---

# Issue program

Turn one audit or initiative into **one general Epic** and **N child issues**.
The Epic owns the program outcome. Children own per-gap delivery.

## Goal

Draft (and on approval, create) a tracker Epic whose body stays above the
children, plus one child issue per unique gap or slice, without inventing
parent keys or restating task AC on the Epic.

## Completion

- Unkeyed drafts exist: one Epic draft + N child issue drafts.
- Epic Scope / Success do not list child field names, gap IDs, or per-task AC.
- Tracker search for a related existing epic is recorded (key or "no hits").
- On write approval: Epic created first, children linked as parent, descriptions
  restored after create, Relates (or equivalent) to related existing epics.
- **step complete**. Does not authorize implementation, commit, or push.

## Stop / Ask

- Ask before any tracker write. Drafting Markdown is always allowed.
- Ask whether to create a **new** Epic or parent children under a **user-named**
  existing epic when search finds a related one.
- Never invent a parent or child tracker key.
- Stop if the Epic draft copies the child issue list into Scope or Success.
- Stop if Epic or Story **Dependencies** / **Related Work** list that issue's own
  children (its Tasks). Parent-child in the tracker already owns that. List only
  **external** issues (other epics, blockers outside this set).
- If `ai-config.yaml` is missing: do not invent `{docs.stories}` from
  `CONFIG.example.yaml`. Report `environment-blocked` for kit story identity;
  Markdown drafts may still go to a location the user names.

## Required (Inspect)

- This skill + [reference.md](reference.md)
- PLAYBOOK §3 (intent vs tracker) — not the full playbook
- Tracker search for related epics/tasks through the tracker's API or CLI
  (`{tracker.kind}`)

## Conditional

- `user-stories` for optional unkeyed `DRAFT-<slug>` outcome files
- `issue-delivery` only for a later single Story under an already-known parent
- Existing audit report or gap table the user named
- `{tracker.epic_type}` when the tracker has no native Epic type

## Do not preload

- Full PLAYBOOK, requirements, schema, unrelated epics

## Workflow

1. Search the tracker for an existing related epic or duplicate children.
   Record keys. Do not treat "related" as the parent unless the user names it.
2. Classify each audit row by the reference **Gap classes**. Only `ours` rows become
   children, one issue per unique gap or slice. `other-owner` rows become Relates
   links, `done` rows stay evidence, `out-of-scope` rows stay out with a reason.
3. Draft the Epic from the project's Epic template, or the reference skeleton:
   users, problem class, capability (close the gaps against the spec), value, In/Out
   at **program** level, Success as "children delivered + ownership boundaries unchanged".
4. Draft each child from the project's Task or Story template, or the reference
   skeleton. Put field names, files, and AC only there.
5. Optional: one umbrella `DRAFT-*` story plus one per child outcome
   (`user-stories` template). Keep `Tracker: none` until create.
6. Upload only after current-turn approval:
   - Create Epic (no parent unless the user named one).
   - Create children with the tracker's parent link to the new (or named) Epic.
   - Re-read each created issue; restore the description if a project template
     replaced it.
   - Link Relates (or equivalent) to **external** related epics mentioned in the body.
     Do not Relates-link the Epic or Story to its own child Tasks, and do not PUT
     those child keys into Dependencies after create.
   - Apply program labels the local program already uses, if any.
7. Write returned keys into the draft files. Do not rename a `DRAFT-*` story
   to a Task key.

## Handoff

Intent for one outcome → `user-stories`. One Story under a known parent →
`issue-delivery`. Implementation → a later Task workflow, not this skill.

## Do not

- Dump the child backlog into the Epic description.
- Put this Epic's or Story's own Tasks in **Dependencies** or **Related Work**.
- Create Stories when the approved drafts are Tasks (or the reverse).
- Parent new work under a searched key without the user naming that parent.
- Skip tracker search and claim "no coverage".
