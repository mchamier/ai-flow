---
name: issue-delivery
description: Use when creating, synchronizing, transitioning, migrating, or linking one User Story in the configured tracker and {docs.stories} in a repo that adopted the kit (ai-config.yaml).
---

# Issue delivery

Deliver one outcome-focused User Story through the configured tracker and write the
returned key into the repository. The tracker owns identity and board state; repo
files own ADR traces.

## Goal

Create or reconcile one Story under the user-named parent, preserve the outcome-focused
description, write the returned key into `{docs.stories}`, and maintain Story ↔ Task links.

## Completion

- Tracker Story exists under the user-named parent with the approved description intact.
- `{docs.stories}/<KEY>-<slug>.md`, H1, index, and reciprocal ADR traces agree.
- Related ADR Tasks are linked in the tracker when `{tracker.kind}` supports links.
- **step complete**; does not authorize ADR implementation, commit, or push.

## Stop / Ask

- Ask for parent key and current-turn write approval before create/update/transition/link.
  Never invent the parent.
- If the user wants a new Epic plus 3+ children, or tickets from a gap audit,
  stop and open `issue-program`. Do not flatten that set into one Story.
- Stop if the draft contains solution/ADR ids, repo path dumps, private notes, or
  unverified keys.
- Stop if a remaining DRAFT still allocates a tracker id as its identity.
- Ask before migrating a legacy local id.
- Commit and push always need separate approval.
- When `{tracker.kind}` is `none`, keep the Story as a local DRAFT; there is no key to write.

## Required (Inspect)

- Load `ai-config.yaml`
- PLAYBOOK §3 / §3.0a
- `{docs.stories_readme}` and the target draft
- The tracker's API or CLI for `{tracker.kind}` (create, read, transition, link)

## Conditional

- Linked ADR headers / Task keys when adding traces
- `user-stories` when intent is incomplete
- `decision-records` after a keyed Story is accepted

## Do not preload

- Full PLAYBOOK, requirements, schema, unrelated stories/ADRs

## Workflow

1. Validate outcome-focused draft (story template).
2. Confirm parent key + current-turn approval. Resolve active sprint/iteration if any.
3. Create Story. Re-read it and restore the description if a project template replaced it.
4. Rename/create `{docs.stories}/<KEY>-<slug>.md`; remove DRAFT only after the keyed file exists.
5. Transition using the project's required ready state; do not skip it.
6. Keep reciprocal Story ↔ ADR headers. Link Story to ADR Tasks in the tracker; do not
   put ADR ids in tracker Story text.
7. Story Done: accepted ADR coverage and related Tasks Done.

## Attribution

Commits for ADR implementation use the **Task** key (§3.1), never the Story or parent key.

## Handoff

Intent → `user-stories`. Program / audit → `issue-program`. Accepted keyed Story →
`decision-records`. ADR impl delivery → PLAYBOOK §3.1. Docs → `doc-sync`.
