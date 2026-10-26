# Doc-sync defaults

Override with `{docs.documentation}` in the consuming repo when that file exists.

| Class | Update |
|-------|--------|
| requirements | `{docs.requirements}` + matrix |
| architecture | `{docs.architecture}` + matrix architecture column |
| design | `{docs.design}` / `{docs.schema}` + matrix design column |
| process | kit PLAYBOOK only if the **kit** changed; else repo process docs + `{context.process_card}` |
| implementation | domain card Open work; matrix implementation paths |
| gates | matrix gate commands; human `{context.human_guides}` if operators run them |
| user-guides | `{context.human_guides}` + root README when entry commands change |
| bootstrap-only | owning domain card; `{docs.portfolio}` only if summary changed |

```yaml
doc_sync:
  classes: []
  targets_updated: []
  not_applicable: []
  verdict: complete | gaps
  gaps: []
```
