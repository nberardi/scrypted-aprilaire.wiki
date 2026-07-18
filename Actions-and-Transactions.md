# Actions and Transactions

## Action codes

| Value | Name | Direction | Notes |
|------:|------|-----------|--------|
| 0 | None | — | Unused / invalid |
| 1 | **Write** | Host → Tstat | Apply attributes; all fields must be valid |
| 2 | **Read Request** | Host → Tstat | Never causes COS by itself |
| 3 | **Read Response** | Tstat → Host | Success answer to Read Request |
| 5 | **COS** | Tstat → Host | Change of state for subscribed attributes |
| 6 | **NACK** | Tstat → Host | Error / rejection |

## Write

- All values in the write must succeed or **none** are applied → NACK.
- Writing the same variable more than once in one operation may not behave like writing it once.
- Use **0 / Null** for multi-field attributes to leave a sub-field unchanged.

## Read Request

- Success → later **Read Response** with same sequence number.
- Failure → **NACK**.
- Some attributes need **1 byte of read-request data**:

| Attribute | Data byte | Meaning |
|-----------|-----------|---------|
| Permanent Messages | 0–3 | Message 1–4 |
| Schedule Day | 0–6 | Sunday–Saturday |
| Support Module | 0–3 | Module 1–4 |

## Read Response

- Only in response to a successful Read Request.
- Payload data matches the attribute’s read layout (same as COS for that attribute).

## COS (Change of State)

- Asynchronous; can interleave with host writes/reads.
- Payload **same data as Read Response** for that attribute, action = COS.
- Controlled by **Status / COS Subscriptions** (attribute 0x01).
- Defaults: most COS outputs enabled; disable unused ones to reduce traffic.

## Sync

- **Status / Sync** write `0x01` prompts thermostat to emit all subscribed COS messages, thermostat error status, and a final Sync-complete COS (`0x01`).
- Preferred way to catch up after connect.

## Ordering expectations

Protocol is **not** request/response RPC in the HTTP sense: host fires requests and later receives unmatched packets (responses, COS, NACK). Integrators should correlate by domain/attribute (and optionally sequence for reads).
