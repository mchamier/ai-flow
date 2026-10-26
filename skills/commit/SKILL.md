---
name: commit
description: Use when the user asks to commit or land changes, including commit plus push, in a repo that adopted the kit (ai-config.yaml).
---

# Commit workflow

Use when the user asks to **commit** or commit + push. Always run pre-commit first.

## Goal

Create one scoped, reviewable commit from an explicitly approved slice and push only
when the user also approved push.

## Completion

- `pre-commit` is green, only intended files are staged, the commit succeeds, and
  post-commit status is verified.
- Claim **landed** only after an approved push succeeds.

## Stop / Ask

- Stop on failed gates, ambiguous staging, commit failure, or unexpected hook edits.
- Ask for current-turn commit approval and, separately, push approval.
- If `{tracker.*}` requires a Task key and none is established, ask — do not invent one.

## Required (Inspect)

- User commit request (do not commit unprompted)
- `pre-commit` completed successfully on this slice
- `git status` / `git diff` / `git diff --cached` / recent `git log`

## Conditional

- PLAYBOOK §8 when title grammar is unclear
- `plan-change-steps` when the slice holds more than one Kind
- Push only when the user asked

## Pipeline

```
pre-commit  →  stage  →  message  →  git commit  →  (optional) push
```

**Never skip pre-commit.**

## Message format

```text
<type>: [<TRACKER-KEY>] <imperative summary>
```

Omit `[<TRACKER-KEY>]` when `{tracker.kind}` is `none` or no Task is in play.
When a Task is active, use that key (not the Story or parent/epic key).

| Type | When | Kind (`plan-change-steps`) |
|------|------|----------------------------|
| `feat` | new or changed observable behaviour, and normative requirements / design that define it | functional |
| `fix` | defects: behaviour that was wrong, including broken validators | functional |
| `docs` | documentation-only | chore |
| `chore` | repo hygiene | chore |
| `refactor` | structure only; behavior unchanged | refactor |
| `test` | tests or test helpers only | test |
| `ci` | pipeline | chore |

Body: a **recipe** — declarative current state, then imperative prescription.
Mention doc-sync when norms changed. **No** trailers (`Co-authored-by` included)
unless the user asked. **No** private or local-only note paths. Wrap at 72 characters.

One commit, one Kind (`plan-change-steps`). Do not mix `refactor` with `feat` /
`fix`.

## Staging

Stage only files for this slice inside this git repository. Do not stage secrets
(`.env` files, keys, tokens), caches (`**/__pycache__/`, `node_modules/`), build
output, or files outside the repo.

```bash
git status && git diff && git diff --cached && git log --oneline -5
git commit -m "$(cat <<'EOF'
feat: [KEY-123] imperative summary

Current state that makes the change necessary.

Prescribe the change.

EOF
)"
git status
```
