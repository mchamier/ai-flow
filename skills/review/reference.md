# Review pack — reference

## Review package

```yaml
package_id: "<date>-<short-scope>"
vmodel_phase: P1 | P2 | P3 | P4 | P3' | P2' | P1'
author: "<not a reviewer>"
scope:
  files: []
  layers: []
requirements: []
compatibility: []
test_evidence: []
assumptions: []
exclusions: []
criticality: low | medium | high
complexity: low | medium | high
bootstrap_note: "<what exists vs planned>"
```

Material changes invalidate prior persona verdicts.

## Persona selection

Baseline: sceptic + domain expert.  
+1 specialist when either dimension is medium (neither high).  
+2 when either dimension is high.

| Trigger | Example specialist |
|---------|-------------------|
| Validators / CI / build | tooling |
| Security / auth / privacy / safety | safety-security |
| Persistence / migrations / data contracts | data |
| Latency / throughput / resource use | performance |
| Runtime / deployment / operations | runtime |

## Persona model assignment

Use `{models.*}` / PLAYBOOK §2.1. Pass the slug through the agent tool's subagent model
parameter; where the tool has none, run each persona in a separate session.

| Slot | Skill | Config key |
|------|-------|------------|
| Assess / checklist / adjudicate / gate | matching skill | `{models.planning}` |
| Sceptic | `review-skeptic` | `{models.review_skeptic}` |
| Domain | `review-domain` | `{models.review_domain}` |
| First specialist | assess-selected | `{models.review_specialist}` |

Do not put two mandatory personas on the same slug; prefer different model families.

## Report template

```yaml
package_id: "<same as freeze>"
persona: sceptic | domain | specialist | checklist
verdict: pass | changes-requested | blocked
requirements_checked: []
findings:
  - id: F1
    severity: blocker | major | minor
    claim: ""
    evidence: ""
independence: true
```

## Phase evidence

Use `{gates.precommit}` and `validation-gates` for the consuming repo. Missing command
→ **blocked**. Never treat a planned command as green.

## Adjudication

1. Confirm shared `package_id`.
2. List conflicting findings.
3. Resolve with new evidence or document a conditional with owner.
4. Never majority-vote a sceptic blocker without new evidence.
