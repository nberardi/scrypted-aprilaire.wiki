# Implementation Backlog

Project tracking (not part of the manufacturer guide). Epic: https://github.com/nberardi/scrypted-aprilaire/issues/37

## P0 — Completed

- Temperature sign/magnitude encoding
- Thermostat Name attribute `0x05`
- Schedule Hold 10-byte layout / date fields
- Thermostat error field population
- Structured `NackResponse`

## P1 — Stability

| Rank | Issue | Topic |
|------|-------|--------|
| P1.1 | #14 | Date/time write |
| P1.2 | #15 | Deadband enforcement |
| P1.3 | #16 | NACK retry queue |
| P1.4 | #17 | TCP frame reassembly |
| P1.5 | #18 | Complete setHold path |
| P1.6 | #19 | Expand installer settings parse |

## P2 — Feature parity

Issues #20–#27.

## P3 — Specialty

Issues #28–#36.
