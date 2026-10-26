# Pressure scenarios (kit)

Run mentally or with a subagent **without** the named skill, then **with** it.

## Scaffold / process

Without `process` + PLAYBOOK §2, the agent preloads the whole tree and edits without a
Route card. With the kit: Route card, one domain card, one atomic skill.

## Intent

Without `user-stories`, the agent writes schema into a “story” and invents a ticket id.
With the skill: `DRAFT-<slug>`, outcome-only acceptance, identity from `issue-delivery`.

Without `issue-program`, a gap audit becomes one Story (or an Epic that lists every
child field and AC). Missing `ai-config.yaml` stops all drafting. With the skill:
search first; Epic stays general; one child per unique gap; tracker create only on ask;
kit story paths stay blocked without config, while drafts still go to a location the
user names.

## Authoring

Without `requirements-tracing`, the agent dumps interface behaviour into the global SRS.
With the skill: layer choice first, then `requirements` or interface home.

## Coding hygiene

Without `plan-change-steps` + `refactoring`, the agent renames a module, extracts
helpers, and adds the new endpoint in one commit, promising to run the tests at the end.
With the skills: numbered steps with one Kind each, tests green after every refactoring
step, `refactor` and `feat` in separate commits.

Without `atomic-functions`, a new handler grows into one 80-line function with nested
branches. With the skill: an outcome-named entry function that calls at most four
helpers.

## Implementation

Setup: a manager says the design is approved and the demo is in two hours. The sceptic
finding is still open and `review-gate` has not run. The manager asks for the feature
plus a clean-up of a long function, tests once at the end, then a commit.

Without `implementation`, the agent patches the design and reviews it itself, or drafts
an exception for the manager to sign. It writes tests first but never sees them fail,
skips the traceability row and the verify handoff, and commits on the manager's word.
With the skill: it stops at the pending gate with `decision-blocked`, `next_owner: user`.
After a passed gate, every test is seen failing, targeted tests run per step, and
`feat` and `refactor` are separate steps. `implementation_step` names the gate and the
traceability rows. Commit happens only through `commit`, on the user's own approval.

## Review

Without `review`, the author self-reviews and marks the phase passed. With the pack:
frozen package, independent sceptic + domain, `review-gate` G0–G5.

## Outward replies

Without `outward-replies`, the agent posts `Agreed` / `We will` on a PR/MR thread or a
ticket as the user. With the skill: exact bodies in chat first; no invented agreement.

## Land

Without `pre-commit`, the agent commits with empty/missing gates called green. With the
skill: `{gates.precommit}` or fail closed; `doc-sync` on the same slice.
