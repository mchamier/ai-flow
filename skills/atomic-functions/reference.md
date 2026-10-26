# atomic-functions — reference

## Good: orchestrator with 3 helpers

```rust
pub fn handle_refund_request(req: RefundRequest, bus: &EventBus) -> Result<()> {
    let order = parse_order_id(&req.order_id)?;
    let refund = build_refund(order, req.amount)?;
    publish_refund(bus, refund)?;
    Ok(())
}
```

Four local calls would still be OK; five means split into two orchestrators or group related steps.

## Bad: everything inline

```rust
pub fn handle_refund_request(req: RefundRequest, bus: &EventBus) -> Result<()> {
    let order = match req.order_id.as_str() {
        "legacy-17" => 1017,
        // ... 20 lines of mapping ...
    };
    let topic = format!("PAYMENTS_REFUND_REQUESTED");
    // ... validation, serde, bus send, logging ...
    Ok(())
}
```

→ Extract `parse_order_id`, `build_refund`, `publish_refund`.

## Good: flatten nesting

```rust
fn validate_account(id: &str, accounts: &AccountIndex) -> Result<&Account> {
    let account = accounts.get(id).with_context(|| format!("unknown account {id}"))?;
    ensure_account_has_active_plan(account)?;
    Ok(account)
}
```

## Bad: deep nesting

```rust
fn validate_account(id: &str, accounts: &AccountIndex) -> Result<&Account> {
    if let Some(account) = accounts.get(id) {
        if !account.plans.is_empty() {
            for plan in &account.plans {
                if plan.active {
                    return Ok(account);
                }
            }
        }
    }
    bail!("invalid");
}
```

→ Early returns + `ensure_account_has_active_plan`.

## Python

```python
def handle_log_line(line: str, parser: LogParser, sink: EventSink) -> None:
    event = parser.parse_line(line)
    if event is None:
        return
    formatted = format_log_event(event)
    sink.write(formatted)
```

## TypeScript

```typescript
export function applyCartUpdate(raw: unknown, store: CartStore): void {
  const payload = cartUpdateSchema.parse(raw);
  const normalized = normalizeCartPayload(payload);
  store.merge(normalized);
}
```

Two calls count (`normalizeCartPayload`, `store.merge`); the schema `parse` is a
library boundary and does not.

## Self-check table

| Function | Lines | Local helpers | Max depth | Pass? |
|----------|-------|---------------|-----------|-------|
| `handle_refund_request` | 6 | 3 | 1 | yes |
| `process_import` | 58 | 7 | 3 | **no** — split |

## When >4 helpers is honest

Some gates are intentionally sequential audits (e.g. compliance verify skills). For **application code**, prefer:

```
orchestrator_a()  // steps 1–2 via 2 helpers
orchestrator_b()  // steps 3–4 via 2 helpers
```

rather than one function with eight helpers.
