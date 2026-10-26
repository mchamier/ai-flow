# AGENTS — universal V-model kit

Work from the **consuming git repository root**. Load `ai-config.yaml` before the first
edit. Missing config = Stop (`environment-blocked`, `next_owner: user`).

If the repository already owns a process skill pack, that pack wins for the work it
owns. Do not mix skill names from two packs in one workflow.

## Every session

1. Confirm repo root and load `ai-config.yaml`.
2. Open **`process`** → one atomic skill. Emit a **Route card** (PLAYBOOK §2) before Edit.
3. Inspect one domain card under `{context.dir}` (metadata + Open work + **Must not claim**).
4. Edit only the skill **Required** set plus at most 1–2 Conditional sections.
5. Verify with `{gates.*}` / matching tests; claim green only with `commands_run`.
6. Land only when the user asks: `doc-sync` → `pre-commit` → `commit`.

## Hard rules

- One atomic skill per workflow (do not merge edit + review + commit).
- No Route card = Stop (do not edit).
- Decide / Ask / Stop per PLAYBOOK §2. External writes need current-turn approval.
- Do not invent tracker keys, parent epics, or requirement IDs.
- Do not post tracker or PR/MR replies that claim the user's agreement; use `outward-replies`.
- Do not cite private or local-only notes (personal vaults, scratch folders) in tickets,
  PR/MR bodies, or commits.
- Missing gate command or empty `{gates.precommit}` when a gate is required = **blocked**, not green.

## Load map

| Need | Open |
|------|------|
| Local edit | PLAYBOOK §2 + one atomic skill |
| Stories / tickets | PLAYBOOK §3 + `user-stories` / `issue-delivery` / `issue-program` |
| Implementation (P4) | PLAYBOOK §4.1 + `implementation` |
| Numbered steps / refactor hat | `plan-change-steps` / `refactoring` |
| Phase review | PLAYBOOK §5 + `review` |
| Land | PLAYBOOK §8 + `pre-commit` → `commit` |
| Models | PLAYBOOK §2.1 or `{models.*}` |
