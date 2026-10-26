# Compliance audit template

```yaml
compliance_audit:
  package_id:
  repo: "<ai-config.repo_name>"
  vmodel_phase: P4
  scope:
    files_changed: []
  authority: design | requirements
  verdict: pass | gaps_found | blocked
  summary: "<one paragraph>"
  items:
    - id: V1
      authority_ref: "<schema section or requirement ID>"
      design_element: ""
      implementation_evidence: "<path>"
      gate_evidence: "<command + result>"
      status: satisfied | partial | missing | not_applicable | blocked
      gap: ""
      required_action: ""
  open_gaps: []
  blocked_gates: []
```

**Pass:** no `missing` or `partial` for in-scope items.  
**blocked:** required gate or path does not exist — not a pass.
