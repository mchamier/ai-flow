# Universal V-model agent playbook

> **Audience:** agents and humans using this kit in any consuming repository  
> **Status:** living kit document — update when kit skills change  
> **Language:** English for kit docs, Route cards, and (by default) repo artifacts; `{language}` in `ai-config.yaml` may override repo prose

Do **not** open this whole file at session start. Open only the section the task needs.

| Need | Open only |
|------|-----------|
| Every session / local edit | §2 + one atomic skill |
| User Story / tracker | §3 |
| Epic + child issues | §3.2 + `issue-program` |
| Formal ADR Task | §3.1 |
| Implementation (P4) | §4.1 + `implementation` |
| Phase exit / review | §5 + `review` |
| Land / commit / PR/MR | §8 |
| Refuse anti-pattern | §9 |
| Model selection | §2.1 or `{models.*}` |
| Skill catalogue | §11 |

A repo-local process pack wins over this playbook for the work it owns. Do not mix
skill names from two packs in one workflow.

---

## 1. Purpose

How agents produce increment-ready work using the V-model, atomic skills, multi-persona
review, executable gates, and requirement traceability.

1. **Phase** — which deliverables and exit criteria apply  
2. **Skill** — one atomic skill per concern (`process` routes)  
3. **Model** — per task (§2.1 / `{models.*}`)  
4. **Done** — review gate + verify audits + green configured gates + traceability +
   required tracker items Done  
5. **Never** — false greens, skipped review, promoting a formal ADR without accepted
   Story intent, implementing an ADR without its tracker Task, inventing parent keys

---

## 2. Agent session bootstrap

Load only what the current phase needs. Do **not** preload full requirements, schema,
architecture, design, documentation, or this whole playbook before a local edit.

### Config load (every skill)

1. Confirm the consuming **git repository root**.
2. Load `<repo-root>/ai-config.yaml`. If missing: Stop `environment-blocked`,
   `next_owner: user` — copy the kit's `CONFIG.example.yaml` and fill real values.
3. Resolve `{docs.*}`, `{context.*}`, `{gates.*}`, `{tracker.*}`, `{models.*}`.
4. Example values in `CONFIG.example.yaml` are **not** live paths. A value still in
   `<…>` placeholder form counts as unset.

### Knowledge map

| Layer | Path key | Role |
|-------|----------|------|
| Portfolio snapshot | `{docs.portfolio}` | Cross-domain summary; open only when domain is unclear |
| Machine router | `{context.index}` | Path globs → owning domain → default skill |
| Inspect cards | `{context.dir}/*.md` | Current state, Open work, **Must not claim** |
| Normative SoT | `{docs.requirements}`, `{docs.architecture}`, `{docs.schema}`, `{docs.adr_dir}`, this playbook | Authority |
| History | `{context.history}` | Inspect-out-of-scope |

### Progressive phases

| Phase | Action | Open | Done when |
|-------|--------|------|-----------|
| **Route** | Confirm repo; classify; **emit Route card** | `process` → one atomic skill; resolve domain via `{context.index}` | Repo, domain, skill, model, scope explicit |
| **Inspect** | Read current domain state | One card (metadata + Open work + **Must not claim**). Portfolio only if domain unclear or cross-domain | Enough evidence to edit; gaps classified Decide/Ask/Stop; `must_not_claim_reviewed: true` |
| **Edit** | Change code/docs | Skill **Required** + at most 1–2 **Conditional** sections. **No Route card = Stop** | Authorized scope implemented; assumptions stated |
| **Verify** | Prove the change | Matching `{gates.*}` / tests | `commands_run` or typed blocked |
| **Land** | Sync and commit (user-requested) | `doc-sync` → `pre-commit` → `commit` | Docs synchronized; every external write current-turn approved |

### Route card (required before Edit)

Missing Route card = **Stop**. Template: [`templates/route-card.yaml`](templates/route-card.yaml).

```yaml
route:
  repo: <ai-config.repo_name>
  domain: <from index>
  skill: <atomic name>
  model: <slug for the task's model class>
  inspect: <context.dir>/<domain>.md
  budget:
    - <context.index>
    - <context.dir>/<domain>.md
    - <kit_root>/skills/<skill>/SKILL.md
  open_questions: []
  completion_target: step_complete | slice_complete
  must_not_claim_reviewed: true
```

### Completion levels

| Level | Meaning |
|-------|---------|
| **step complete** | One atomic workflow met its Completion criteria |
| **slice complete** | All planned steps for one scoped deliverable, including verify + doc-sync |
| **phase passed** | `review-gate` approved the frozen package |
| **increment done** | In-scope slices and right-arm gates meet DoD; traces complete; required tickets Done |
| **landed** | Approved push succeeded and remote tracking verified |

Default budget: 1 router + 1 domain card + 1 atomic skill + max 1–2 normative sections.
**Zero history.** Exceptions (still section-scoped): ADR rollout, phase review,
architecture authoring, full phase gate.

### Context-miss protocol

1. Name the missing fact.  
2. Find the owner via the domain card, Grep, or `{context.dir}` README.  
3. Open **only** the hit section.  
4. Ask the user only for **decisions**, not repository facts.

### Decision matrix (Decide / Ask / Stop)

| Category | Required response |
|----------|-------------------|
| **Repository fact** | Decide/check yourself via context-miss |
| **Reversible local detail** | Decide: smallest conventional option; state the assumption |
| **Material contract, compatibility, authority, scope, or safety** | Ask: recommend an option; wait |
| **External write** | Ask: tracker writes, commit, push, PR/MR comments need current-turn approval. One approval for an active §3 / §3.1 delivery loop covers create, description restore, sprint, transitions, and approved links unless narrowed. Commit and push are separate. |
| **Missing evidence or target** | Stop: blocked; name the missing item |

Blocked reports keep `status: blocked` and include:

| `blocker_type` | Typical `next_owner` |
|----------------|----------------------|
| `evidence-blocked` | `agent` or `infra` |
| `decision-blocked` | `user` |
| `environment-blocked` | `agent` (local setup) or `infra` |

`next_owner` is exactly one of `agent` | `user` | `infra`.

### Hard rules

- One atomic skill per workflow; do not merge edit + review + commit  
- Choose the model **per task** before editing or dispatching  
- Emit a Route card before the first edit  
- Every `green` / `satisfied` / `landed` / gate pass **Must** include `commands_run`  
- Domain **Must not claim** overrides the portfolio snapshot  
- Missing or empty required gate = **blocked**, not pass  
- Do not cite private or local-only notes in tickets, PR/MR bodies, or commits  
- Use `atomic-functions` when writing implementation code  
- Structure-only edits: `refactoring` (one hat). Numbered commit plans: `plan-change-steps`  
- Repo documentation language follows `{language}` (kit default: English)  
- New Stories receive canonical identity **only** from the tracker create (§3); never allocate a local replacement ID  
- Formal ADR promotion requires at least one accepted linked Story with reciprocal traces  
- Every formal ADR that authorizes implementation has **exactly one** tracker Task under the user-provided parent (when `{tracker.require_parent_epic}` is true)

### 2.1 Model selection

Models are chosen **per task** by **class**. `ai-config.yaml` maps each class to a slug
of the agent tool in use; the kit itself names no vendor or model.

| Task class | Config key | Pick a model that is… |
|------------|------------|------------------------|
| Default / coding / tests / CI / doc-sync | `{models.default}` | fast and reliable at routine code edits |
| User Story / planning / ADR / architecture / design / checklists / assess / adjudicate / gate | `{models.planning}` | the strongest available at reasoning and planning |
| Requirements prose | `{models.requirements}` | strong at precise, testable prose |
| Hard / ambiguous coding | `{models.hard_coding}` | the strongest available at code reasoning |
| Review sceptic | `{models.review_skeptic}` | different from the domain reviewer |
| Review domain | `{models.review_domain}` | strong at reasoning; another model family than the sceptic when possible |
| Review specialist | `{models.review_specialist}` | different from both mandatory personas when possible |

Rules:

- Use only slugs from `{models.allowlist}`; never invent one.
- A class that is missing or still a `<…>` placeholder falls back to `{models.default}`.
  Say so in the Route card.
- If `{models.default}` is unset too, work in the current session's model, say so, and
  do not guess slugs for subagents.
- Do not use a fast, completion-tuned coding model for planning or requirements prose.
- Review mix: sceptic and domain **Must** use **different** slugs; prefer different
  model families. Never run all personas on one model. If the config cannot provide two
  slugs, report the review as `environment-blocked`, `next_owner: user`.
- If the session rejects a slug, say so and use the nearest allowlisted model of the
  same class.

---

## 3. Intent and tracker delivery

**User Stories** own outcome and value (`user-stories`).  
**ADRs** own solution decisions (`decision-records`).  
**Requirements** own testable norms (`requirements` / `requirements-tracing`).  
**Tracker** owns board identity (`issue-delivery` for one Story; `issue-program`
for one Epic plus child issues).

### 3.0 User Story intent

1. Draft without a tracker id (`{tracker.draft_prefix}-<slug>.md` under `{docs.stories}`).  
2. Acceptance is user-visible; no schema/wire/package mechanics.  
3. Ask before `accepted`.  
4. Hand off to `issue-delivery` only after parent key (if required) and current-turn write approval.
   Epic + 3+ children, or a gap audit turned into tickets, is `issue-program`.

### 3.0a Story delivery loop

Write through the tracker's own API or CLI for `{tracker.kind}` (`jira` | `github` |
`gitlab`), always with current-turn approval. With `none`, keep drafts local and
allocate no keys.

1. Create the Story under the user-named parent.  
2. Re-read the created issue. If a project template replaced the description, restore
   the approved body.  
3. Write the returned key into `{docs.stories}/<KEY>-<slug>.md`.  
4. Transitions follow the project's board; do not skip required ready states.  
5. Story Done requires accepted linked ADR coverage and related Tasks Done.

### 3.1 ADR delivery loop

1. Ask for the parent epic/parent key; never invent it.  
2. One Task per formal ADR.  
3. Plain-language tracker text (no ADR ids, repo path dumps, private notes).  
4. Board status follows branch evidence.  
5. Commit messages use the **Task** key, not the Story or epic key.  
6. Push (when approved) before marking the Task Done.

### 3.2 Epic + children (issue-program)

1. Search the tracker for a related epic before drafting. Do not invent keys.
2. Ask whether to create a new Epic or parent children under a user-named existing epic.
3. Epic body stays general (program outcome). Child issues hold per-gap AC and fields.
   Epic / Story Dependencies list only external issues, never that issue's own Tasks.
4. On write approval, create the Epic first, then children with that parent.
   Restore descriptions after create. Link Relates to related existing epics.
5. Trackers without a native Epic type use `{tracker.epic_type}` (for example a parent
   issue type or a label) in the same role.

---

## 4. V-model phases

Left arm (authoring): **P1** requirements → **P2** architecture → **P3** design /
interface contracts → **P4** implementation (`implementation`, plus repo-specific
atomics when the consuming repo has them).

Right arm (verification): **P3'** unit / contract gates → **P2'** integration gates →
**P1'** system / acceptance gates — all via `validation-gates` reading `{gates.*}`.

Do not start P4 implementation until P3 review-gate passes for that slice (unless the
consuming repo's increment explicitly allows a documented exception).

### 4.1 Implementation loop (P4)

1. Confirm the slice's P3 `review-gate` passed and its requirement IDs are in scope.
2. More than one step, or mixed Kinds: write the numbered plan first (`plan-change-steps`).
3. Per step: failing test first (bug: reproduce it) → smallest code that passes
   (`atomic-functions`) → targeted tests → `validation-gates`.
4. Structure-only steps run under `refactoring`, never inside a functional step.
5. After the last step: `traceability` implementation column → `verify-design` →
   `verify-requirements` → `doc-sync`.

---

## 5. Multi-persona review

Use **`review`** at every left-arm phase exit and before major merge.

Freeze a package first (see `skills/review/reference.md`):

```yaml
package_id: "<date>-<short-scope>"
vmodel_phase: P1 | P2 | P3 | P4 | P3' | P2' | P1'
author: "<not a reviewer>"
scope:
  files: []
requirements: []
test_evidence: []
```

Material changes **invalidate** prior persona verdicts.

| Step | Skill | Model |
|------|-------|-------|
| 1 | `review-assess` | planning |
| 2 | Phase checklist | planning |
| 3 | `review-skeptic` (always) | `{models.review_skeptic}` |
| 4 | `review-domain` (always) | `{models.review_domain}` |
| 5 | Specialist (optional) | `{models.review_specialist}` |
| 6 | `review-adjudicate` if conflict | planning |
| 7 | `review-gate` G0–G5 | planning |
| 8 | `traceability` if mappings changed | default |
| 9 | `doc-sync` if command/layout/workflow changed | default |

Independence: personas read the **frozen package only**, not each other's reports first.
Never majority-vote over sceptic blockers without new evidence.

| Gate | Pass when |
|------|-----------|
| G0 Intake | Package frozen |
| G1 Selection | Assess matches dispatched personas |
| G1a Checklist | Phase checklist pass when applicable |
| G2 Independent | All reports submitted |
| G3 Resolution | No open blocker/major; conditionals documented |
| G4 Evidence | Phase-appropriate commands with recorded results |
| G5 Exit | Traceability complete; blocked items explicit |

---

## 6. Post-implementation compliance

| Skill | Authority |
|-------|-----------|
| `verify-design` | `{docs.schema}` / `{docs.design}` |
| `verify-requirements` | Requirement IDs + traceability matrix |

Order: verify-design → verify-requirements → `doc-sync` → `review-gate` or `pre-commit`.

Row status: `satisfied` | `partial` | `missing` | `not_applicable` | `blocked`.

---

## 7. Traceability

**Skill:** `traceability`

Keep one matrix (usually beside `{docs.requirements}`):

```text
requirement  →  design element  →  implementation path  →  gate command  →  verification level
```

Update whenever files, gates, or increment scope change. Missing gates = blocked rows,
not invented greens.

---

## 8. Land in git

| Step | Skill |
|------|-------|
| Validate + doc sync | `pre-commit` (includes `doc-sync`) |
| Skill pack drift | `skills-sync` |
| Stage + commit | `commit` |
| Push | only with current-turn approval |

Commit title: conventional type, optional `[TRACKER-KEY]` from `{tracker.story_id_pattern}`
when a Task is active. Body is a recipe (current state, then prescription). No
trailers unless asked. No private or local-only note paths. One Kind per commit
(`plan-change-steps` / `refactoring`).

`{gates.precommit}`: run every listed command. If the slice requires a gate and the list
is empty, **fail closed** (blocked) — do not invent a substitute.

Work only inside the consuming git repo; never commit from a parent workspace root unless
that root **is** the git repo.

---

## 9. Anti-patterns (refuse)

| Anti-pattern | Correct action |
|--------------|----------------|
| Edit without Route card | Emit card; open skill Required |
| Green from portfolio memory | Re-read domain card; `commands_run` |
| Ignore **Must not claim** | Stop or blocked |
| Skip P3 review, implement early | `review-design` first |
| Merge edit + review + commit | One atomic skill |
| “CI will catch it” | Run gate locally; record output |
| Planned/missing command as green | blocked |
| Non-configured language in repo docs | Follow `{language}` |
| Sceptic + domain blended | Separate sessions |
| All personas on one model | §2.1 mix |
| Code before a failing test | `implementation`: failing test first |
| Refactor and feature in one step or commit | Split per `plan-change-steps`; `refactoring` hat |
| Promote ADR without accepted Story | `user-stories` + reciprocal headers |
| Invent tracker / parent keys | Ask; keep DRAFT until create returns the key |
| Solution mechanics in Story tracker text | Outcome-only; traces in repo headers |
| Treat accepted Story as impl approval | Continue through ADR, requirements, §3.1 |
| Commit without doc-sync when norms changed | `doc-sync` then `pre-commit` |
| Skill works but not in kit index | `skills-sync` |

---

## 10. Knowledge maintenance

| When | Skill |
|------|-------|
| End of implementation slice | `doc-sync` |
| Human guides stale | `doc-sync` |
| Before every commit | `pre-commit` |
| Skill/process change | `skills-sync` |

---

## 11. Skill index

Orchestrator: `process`. All atomics live under `{kit_root}/skills/<name>/`.

| Category | Skills |
|----------|--------|
| Orchestration | `process`, `adr-rollout` |
| Intent | `user-stories`, `issue-delivery`, `issue-program`, `outward-replies` |
| Decisions | `decision-records` |
| Requirements | `requirements-tracing`, `requirements`, `traceability` |
| P2 / P3 authoring | `architecture`, `design` |
| P4 implementation | `implementation`, `plan-change-steps`, `atomic-functions`, `refactoring` |
| Tooling | `validator-development` |
| Review | `review`, `review-assess`, `review-requirements`, `review-architecture`, `review-design`, `review-skeptic`, `review-domain`, `review-adjudicate`, `review-gate` |
| Verify | `verify-design`, `verify-requirements` |
| Gates | `validation-gates` |
| Docs | `doc-sync`, `skills-sync`, `simplify-prose` |
| Land | `pre-commit`, `commit` |

**Not in this kit:** product- or domain-specific atomics (domain model generators,
runtime or deployment handoffs, build-system-specific targets). Keep them in the
consuming repo and list them in its `AGENTS.md` load map; `implementation` defers to
them for the code they own.

---

## 12. Living document

Update this playbook when kit skills, model classes, or the config schema change.
Consuming repos override paths, gates, and model slugs in `ai-config.yaml`, not by
forking this file unless they need a local process fork.
