# `.general_ai` — universal V-model agent kit

Process, authoring, and implementation skills for agent-assisted design and programming
in any software repository. The kit carries a full V-model: intent → requirements →
architecture → design → implementation → unit / integration / system verification →
land. Product-specific skills (domain model generators, runtime or deployment handoffs,
build-system targets) stay in the consuming repo.

Kit language: **English**. The adoption note at the end is Polish for humans.

## Adopt in a repository

1. Copy or submodule this directory into the repo root (keep the `.general_ai/` name,
   or set `kit_root`).
2. Copy [`CONFIG.example.yaml`](CONFIG.example.yaml) to **`<repo-root>/ai-config.yaml`**
   and fill real paths, tracker, models, and `{gates.precommit}`.
3. Copy [`templates/`](templates/) into `{context.dir}` / `{docs.stories}` / `{docs.adr_dir}`
   as needed (domain cards, `index.yaml`, story/ADR templates).
4. Expose skills to agents (keep only the directories your tools discover):

```bash
# from consuming repo root
for dir in .cursor/skills .codex/skills .claude/skills; do
  mkdir -p "$dir"
  for s in .general_ai/skills/*/; do
    name=$(basename "$s")
    ln -sfn "../../.general_ai/skills/$name" "$dir/$name"
  done
done
```

5. Point repo `AGENTS.md` / `CLAUDE.md` (or the tool's instructions file) at
   [AGENTS.md](AGENTS.md) and PLAYBOOK §2. Do **not** add always-on rules that steal
   routing from a repo-local process pack.

Agents **Must Stop** (`environment-blocked`, `next_owner: user`) if `ai-config.yaml` is
missing. `CONFIG.example.yaml` is a schema, not live config.

## How agents work

[`AGENTS.md`](AGENTS.md) · [`PLAYBOOK.md`](PLAYBOOK.md) §2.

**Route → Inspect → Edit → Verify → Land.** One atomic skill per workflow. Route card
before the first edit. Green only with `commands_run`.

Orchestrator: [`skills/process/SKILL.md`](skills/process/SKILL.md).

## Relation to other skill packs

- A repo-local process pack wins over this kit for the work it owns. Do not mix skill
  names from two packs in one workflow.
- Install one copy of the kit per repository. Do not link two kit copies into the same
  discovery directory: the skill names collide.

## Pressure scenarios

See [`templates/pressure-scenarios.md`](templates/pressure-scenarios.md).

---

## Po polsku (adopcja)

Skopiuj kit do repo, wypełnij `ai-config.yaml` ścieżkami, trackerem, modelami i bramkami
**tego** repo, a potem podepnij symlinki discovery. Bez `ai-config.yaml` agent ma się
zatrzymać, a nie zgadywać ścieżek z przykładu. Jeśli repo ma własny pack procesu, to on
ma pierwszeństwo.
