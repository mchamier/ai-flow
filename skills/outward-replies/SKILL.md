---
name: outward-replies
description: Use when drafting or posting a reply in the user's name on a PR/MR review thread, issue tracker, or team chat, especially when the reply could claim the user's agreement or commitments.
---

# Outward replies

Replies on PR/MR threads, trackers, and team chat are the user's voice. Draft first.
Post only the sentences they approved.

## Goal

Produce or post a reply that does not invent the user's agreement, plan, or
timeline.

## Completion

- Chat shows the exact body (or bodies) before any POST.
- Posted text matches an approved draft, or nothing was posted.
- **step complete**. Does not authorize code edits or a new commit.

## Stop / Ask

- Ask before POST / paste to a tracker, PR/MR, or channel.
- Stop if the draft uses the user's voice to agree, commit to a follow-up, or
  accept a reviewer's design, and they have not approved that sentence.
- "Reply", "answer them", or "respond to it", in any language, is not approval of
  wording.

## Required (Inspect)

- The parent comment(s) and who wrote them
- This skill before any PR/MR, tracker, or chat write

## Workflow

1. Draft in chat. Match the parent comment's language.
2. Write as options or third person until the user signs off. Forbidden in a
   posted body unless they approved that exact line: agreement or commitment phrases
   in any language, such as `Agreed`, `We will`, `I will`, `I'll apply`, or
   `follow-up not this commit` as the author's promise.
3. Allowed without extra ask: facts already in the repo or the PR/MR (a documented
   exit-code convention, an existing config value), questions back to the reviewer,
   "possible replies" labeled as drafts.
4. Show the full set. Wait. Then POST only those bodies.
5. Do not POST to bots or automated reviewers that cannot read replies.

## Do not

- Speak as the user (`Agreed.`, `We'll drop the extra step.`) without an approved body.
- Soften a reviewer's ask into the user's plan.
- Cite private or local-only notes.

## Related

| Need | Skill |
|------|-------|
| Text for a new Story | `issue-delivery` |
| Epic + child issue text | `issue-program` |
