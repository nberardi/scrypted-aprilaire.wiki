# Aprilaire WiFi Protocol Documentation

Protocol and integration notes for the [scrypted-aprilaire](https://github.com/nberardi/scrypted-aprilaire) Scrypted plugin.

## Protocol documentation

Derived from **Aprilaire WiFi Thermostat for Home Automation — Programmer’s Guide V1.00** (HCT ≥1.1.0.53, Thermostat ≥v1.04, Radio ≥v4.1). The manufacturer `.docx` is **not** stored in this repository; these pages are the project’s working protocol reference (also publishable to the GitHub Wiki).

| Page | Contents |
|------|----------|
| [Protocol Overview](Protocol-Overview) | Models, transport, connection model |
| [Packet Frame](Packet-Frame) | Binary frame, sequence numbers, CRC |
| [Actions and Transactions](Actions-and-Transactions) | Write, Read, COS, NACK |
| [Temperature Encoding](Temperature-Encoding) | Celsius wire format, bit layout, examples |
| [Attribute Table](Attribute-Table) | Functional domains and attribute numbers |
| [Functional Domains](Functional-Domains) | Payload summaries by domain |
| [Best Practices](Best-Practices) | Connect-time sync checklist (§J) |
| [NACK Codes](NACK-Codes) | Status codes and retry policy |
| [Codebase Mapping](Codebase-Mapping) | Guide → `src/` files and implementation status |
| [Implementation Backlog](Implementation-Backlog) | Ranked GitHub issues (P1–P3) |

## Related

- Repository: https://github.com/nberardi/scrypted-aprilaire
- Unit tests: `npm test` (guide-aligned protocol tests under `tests/`)
- Epic backlog: https://github.com/nberardi/scrypted-aprilaire/issues/37
- Community reference: [pyaprilaire](https://github.com/chamberlain2007/pyaprilaire) / Home Assistant `aprilaire` component

## License note

Protocol documentation here is a **developer summary** for implementing home-automation integrations. Manufacturer product names and trademarks belong to their owners. Prefer the official Partners documentation when available for installer wiring and product manuals.
