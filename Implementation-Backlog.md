# Implementation Backlog

Ranked work tracked as GitHub issues. Epic: [#37](https://github.com/nberardi/scrypted-aprilaire/issues/37).

## P0 — Done

Protocol correctness fixed and covered by unit tests:

- Temperature sign/magnitude encoding
- Thermostat Name attribute `0x05`
- Schedule Hold 10-byte layout
- Thermostat error field
- Structured NACK responses

## P1 — Stability / correctness

| Rank | Issue | Topic |
|------|-------|--------|
| P1.1 | [#14](https://github.com/nberardi/scrypted-aprilaire/issues/14) | Date/time write |
| P1.2 | [#15](https://github.com/nberardi/scrypted-aprilaire/issues/15) | Deadband enforcement |
| P1.3 | [#16](https://github.com/nberardi/scrypted-aprilaire/issues/16) | NACK retry queue |
| P1.4 | [#17](https://github.com/nberardi/scrypted-aprilaire/issues/17) | TCP frame reassembly |
| P1.5 | [#18](https://github.com/nberardi/scrypted-aprilaire/issues/18) | Complete setHold path |
| P1.6 | [#19](https://github.com/nberardi/scrypted-aprilaire/issues/19) | Installer settings parse |

Suggested order: **#17 → #16 → #19 → #15 → #14 → #18**

## P2 — Feature parity

| Rank | Issue | Topic |
|------|-------|--------|
| P2.1–P2.8 | [#20](https://github.com/nberardi/scrypted-aprilaire/issues/20)–[#27](https://github.com/nberardi/scrypted-aprilaire/issues/27) | Fresh air, air cleaning, schedule, increment SP, away, EmHeat, reminder clear, alerts UX |

## P3 — Specialty

| Rank | Issue | Topic |
|------|-------|--------|
| P3.1–P3.9 | [#28](https://github.com/nberardi/scrypted-aprilaire/issues/28)–[#36](https://github.com/nberardi/scrypted-aprilaire/issues/36) | Support modules, lockout, messaging, backlight, installer specialty, alerts settings, name write, COS config, polish |

## Labels

`priority:P1|P2|P3`, `area:protocol|transport|scrypted|bootstrap`, `guide:v1.00`
