# Aprilaire WiFi Thermostat Protocol

Protocol reference for the [scrypted-aprilaire](https://github.com/nberardi/scrypted-aprilaire) Scrypted plugin.

Binary TCP protocol for Aprilaire / AprilAire Wi‑Fi thermostats used in home automation integrations.

## Contents

### Protocol fundamentals
| Page | Topics |
|------|--------|
| [Overview & Provisioning](Protocol-Overview) | Models, transport, provisioning, design rules |
| [Packet Frame](Packet-Frame) | Frame layout, sequence numbers, CRC, payload header |
| [Actions & Transactions](Actions-and-Transactions) | Write, Read, COS, NACK, examples |
| [Temperature Encoding](Temperature-Encoding) | Packed Celsius byte format |
| [Temperature Conversion Table](Temperature-Conversion-Table) | °C ↔ °F conversion pairs |
| [NACK Codes](NACK-Codes) | Error status codes and retry policy |
| [Best Practices](Best-Practices) | Connect-time sync checklist |
| [Attribute Table](Attribute-Table) | Domains and attribute numbers |
| [Guide Errata](Guide-Errata) | Known defects in the source guide and how the wiki handles them |

### Functional domains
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

### Project
| Page | Notes |
|------|--------|
| [Codebase Mapping](Codebase-Mapping) | Protocol → `src/` files and coverage |
| [Implementation Backlog](Implementation-Backlog) | Ranked open work items |

## Notes

- Packet layout is the same across thermostat models; unsupported fields are ignored based on equipment capabilities.
- Additional model IDs and alternate ports used in the field are documented under [Codebase Mapping](Codebase-Mapping).
