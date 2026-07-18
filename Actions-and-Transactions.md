# Actions & Transactions

**Guide:** §H Payload Actions · §I Packet Examples

## Action codes

| Value | Name | Direction | Notes |
|------:|------|-----------|--------|
| 0 | None | — | Invalid / unused |
| 1 | **Write** | Host → Tstat | Apply attribute data |
| 2 | **Read Request** | Host → Tstat | Query attribute |
| 3 | **Read Response** | Tstat → Host | Successful read result |
| 5 | **COS** | Tstat → Host | Subscribed change-of-state |
| 6 | **NACK** | Tstat → Host | Error / rejection |

## 1. Write

- **All-or-nothing:** every value in the write must be acceptable or the thermostat NACKs and **applies nothing**.
- Writing the same variable more than once in one operation may not behave like writing it once.
- Use Null (0) sub-fields to leave values unchanged.

## 2. Read Request

- Success → asynchronous **Read Response** with the **same sequence number**.
- Failure → **NACK**.
- Reading never causes COS by itself.

### Read request data (1 extra byte)

These attributes require a selector byte after Action/Domain/Attribute:

| Attribute | Data | Selects |
|-----------|-----:|---------|
| Permanent Messages | 0–3 | Message 1–4 |
| Schedule Day | 0–6 | Sunday–Saturday |
| Support Module | 0–3 | Module 1–4 |

## 3. Read Response

- Only after a successful Read Request.
- Data layout matches the attribute’s definition (same bytes as COS for that attribute).

## 4. COS (Change of State)

- Sent when a subscribed attribute’s state changes.
- **Same data layout as Read Response**, action = COS.
- Asynchronous; may interleave with host traffic.
- Configured via **Status / COS Subscriptions** (`0x07` / `0x01`). See [Domain Status](Domain-Status).

## 5. NACK

- Layout: Action `0x06` + **status code** only (`CNT = 2`). **No** domain/attribute.
- Full codes: [NACK Codes](NACK-Codes).

## Guide packet examples (§I)

### Example 1 — Write fan On + heat/cool setpoints

As in [Packet Frame](Packet-Frame) (70 °F / 80 °F → 21.0 / 26.5 °C).

### Example 2 — Out-of-range heat setpoint → NACK

Write heat 43.5 °C (`0x6B`) out of range → NACK status **`0x10`** (value out of range).

### Example 3 — COS indoor temperature 21.5 °C

COS on Sensors / Controlling Sensors with indoor temp status OK and value `0x55` (21.5 °C / 71 °F).

### Example 4 — Read hold status

Read Request Scheduling / Schedule Hold → Read Response with hold type and fields (disabled → hold=0, others Null).

## Correlation model

This is **not** HTTP-style blocking RPC. The host enqueues writes/reads and later receives unmatched packets (responses, COS, NACK). Correlate by domain/attribute (and SEQ for matching read responses).
