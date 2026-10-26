# Process orchestrator — reference

## Config keys used

`repo_name`, `kit_root`, `playbook`, `docs.*`, `context.*`, `models.*`, `tracker.*`, `gates.precommit`

## Path map (logical)

| Logical name | Config key |
|--------------|------------|
| Requirements SRS | `docs.requirements` |
| Architecture | `docs.architecture` |
| Design / interface contracts | `docs.design` / `docs.schema` |
| ADRs | `docs.adr_dir` |
| Stories | `docs.stories` |
| Change plans | `docs.plans` |
| Domain cards | `context.dir` |

## Registration

When adding a skill: `SKILL.md` under `{kit_root}/skills/<name>/`, route row in
`process/SKILL.md`, index row in PLAYBOOK §11, `skills-sync` checklist.
