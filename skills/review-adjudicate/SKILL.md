---
name: review-adjudicate
description: Use when sceptic and domain persona reports disagree on blockers or verdicts before review-gate may run in a repo that adopted the kit (ai-config.yaml).
disable-model-invocation: true
---

# Review adjudicate

Resolve conflicting sceptic/domain (and checklist) verdicts for one frozen package.

## Goal

Resolve or explicitly defer conflicts with owners before the gate.

## Completion

- Shared `package_id`; adjudication note cites conflicting findings and resolution.
- **step complete**. Does not pass the phase gate.

## Stop / Ask

- Stop when reports lack a shared `package_id` or a mandatory persona is missing.
- Stop treating a missing gate as resolved without command evidence.
- Ask only for material scope disputes the freeze cannot settle.

## Required (Inspect)

- Load `ai-config.yaml`
- Matching `package_id` on assess + persona reports
- [../review/reference.md](../review/reference.md) adjudication workflow

## Workflow

Follow reference **Adjudication**. Never majority-vote a sceptic blocker without new evidence.
Then hand off to `review-gate`.
