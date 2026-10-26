# Issue program — reference

## When this skill owns the work

| Ask | Owner |
|-----|-------|
| One User Story, known parent | `issue-delivery` |
| One unkeyed outcome, no tracker write | `user-stories` |
| Epic + 3+ children, or gap audit → tickets | **this skill** |
| Multi-year roadmap or portfolio narrative | outside this kit; then this skill for the seed set |

## Gap classes

| Class | Meaning | Tracker action |
|-------|---------|----------------|
| `ours` | A gap this program closes | One child issue per unique gap or slice |
| `other-owner` | Another team or component owns the fix | Relates link to their issue or epic; no child |
| `done` | Already delivered | Cite the evidence; no issue |
| `out-of-scope` | Rejected or deferred | Excluded with a one-line reason |

## Epic and child skeletons

Use the project's own issue templates when it has them. Otherwise:

- **Epic:** Users · Problem class · Capability · Value · In / Out (program level) ·
  Success · Dependencies (external only)
- **Child (Task or Story):** Context · Scope · Acceptance criteria · Fields / files ·
  Dependencies (external only)

## Epic body test

The Epic fails this skill if a reader can implement a child from the Epic
alone (field names, predicates, handler files, per-gap AC). Those belong on
the child issue.

Epic In/Out stay in classes: "gaps closed in our component by the children",
"not policy owned by another team", "not generic tooling owned by another epic".

## Dependencies (Epic / Story)

**Dependencies** and **Related Work** are external blockers or siblings **outside**
this issue's child set. Do not list the Epic's or Story's own Tasks (or draft
placeholders for them). The tracker's parent link already shows children.

Allowed: another epic (e.g. a related coverage epic), a Done seed task under a
*different* parent, a true cross-epic blocker.

Forbidden: `PROJ-12` on epic `PROJ-11` because 12 is a child of 11.
Do not Relates-link parent ↔ own children for the same reason.

## Tracker create (after approval)

```text
1. create the Epic                          → returns <NEW-EPIC>
2. create each child with parent <NEW-EPIC>
3. re-read each issue; restore the description if a template replaced it
4. link <NEW-EPIC> Relates <RELATED-EXISTING-EPIC>
```

Run these steps through the tracker's API or CLI. Trackers without a native Epic type
use `{tracker.epic_type}` (a parent issue type or a label) for step 1 and the parent link.

## Example

Without this skill: `process` routed a five-gap audit to `user-stories` /
`issue-delivery` (one Story under a required parent). Missing `ai-config.yaml` stopped
the kit. The Epic draft listed every gap's fields. Search would have shown `PROJ-40`
as related, not as an automatic parent.

With this skill: search first; the new Epic stays general; five Tasks hold one gap
each; Relates to the existing related epic; upload only on ask.
