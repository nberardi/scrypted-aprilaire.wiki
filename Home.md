# Aprilaire WiFi Thermostat Protocol

Working reference for home-automation integrators, derived from:

**Aprilaire WiFi Thermostat for Home Automation — Programmer’s Guide V1.00**  
(HCT ≥ v1.1.0.53 · Thermostat ≥ v1.04 · Radio ≥ v4.1)

This wiki is the project’s protocol documentation for [scrypted-aprilaire](https://github.com/nberardi/scrypted-aprilaire). The manufacturer `.docx` is **not** stored in the git repository.

## Contents

### Protocol fundamentals
| Page | Guide sections |
|------|----------------|
| [Overview & Provisioning](Protocol-Overview) | A, C, D, E |
| [Packet Frame](Packet-Frame) | F, G |
| [Actions & Transactions](Actions-and-Transactions) | H, I |
| [Temperature Encoding](Temperature-Encoding) | G, appendix conversion table |
| [NACK Codes](NACK-Codes) | H.5 |
| [Best Practices](Best-Practices) | J |
| [Attribute Table](Attribute-Table) | K |
| [Temperature Conversion Table](Temperature-Conversion-Table) | Appendix |

### Functional domains (full attribute payloads)
| Page | Domain | Byte |
|------|--------|-----:|
| [Setup](Domain-Setup) | Setup | `0x01` |
| [Control](Domain-Control) | Control | `0x02` |
| [Scheduling](Domain-Scheduling) | Scheduling | `0x03` |
| [Alerts](Domain-Alerts) | Alerts | `0x04` |
| [Sensors](Domain-Sensors) | Sensors | `0x05` |
| [Lockout](Domain-Lockout) | Lockout | `0x06` |
| [Status](Domain-Status) | Status | `0x07` |
| [Identification](Domain-Identification) | Identification | `0x08` |
| [Messaging & Display](Domain-Messaging-Display) | Messaging / Display | `0x09` / `0x0A` |

### Project-specific
| Page | Notes |
|------|--------|
| [Codebase Mapping](Codebase-Mapping) | Guide → scrypted-aprilaire `src/` |
| [Implementation Backlog](Implementation-Backlog) | Ranked GitHub issues |

## Scope notes

- Packet layout is the **same for all models** listed in the guide; unsupported fields are ignored per equipment capabilities.
- Community extensions (e.g. S86, 6000-series ports, extra model IDs) are called out under [Codebase Mapping](Codebase-Mapping) and are **not** in V1.00.
- This is a developer transcription of the guide for integration work; official Partners install manuals remain authoritative for hardware installation.
