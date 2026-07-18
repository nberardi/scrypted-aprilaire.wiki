# NACK Codes

Action = `0x06`. Payload = status code only (`CNT = 2`).

## Status codes (Guide §H.5)

| Code | Name | Host action |
|-----:|------|-------------|
| `0x00` | Reserved | — |
| `0x01` | Generic error | **Retry** 2× @ 0.5–1 s, then clear |
| `0x02` | Reserved | — |
| `0x03` | Buffer full / device busy | **Retry** 2× @ 0.5–1 s, then clear |
| `0x04` | Unsupported protocol revision | Clear |
| `0x05` | Unknown action | Clear |
| `0x06` | Unknown functional domain | Clear |
| `0x07` | Unknown attribute | Clear |
| `0x08` | Thermostat cannot accept writes (error/test mode) | Clear |
| `0x09` | Timed out waiting for response | **Retry** 2× @ 0.5–1 s, then clear |
| `0x0A` | Unsupported model | Clear |
| `0x10` | Write value out of range | Clear |
| `0x11` | Attribute read-only | Clear |
| `0x12` | Attribute not writable in current configuration | Clear |
| `0x13` | Incorrect write payload size | Clear |
| `0x20` | Attribute not readable | Clear |
| `0x21` | Attribute not available — try later | Clear |
| `0x22` | Incorrect read payload size | Clear |
| `0xFF` | Extended (reserved / TBD) | — |

## Implementation notes

- Enum: `NAckError` in `src/AprilaireClient.ts`
- Parsed object: `NackResponse` in `src/BasePayloadResponse.ts` with `shouldRetry`
- **Automatic retry queue** is backlog item P1.3 (#16) — policy helper exists; send queue not yet fully implemented
