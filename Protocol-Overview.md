# Protocol Overview

## Purpose

Binary TCP protocol between a **home automation host** and Aprilaire **Wi‑Fi thermostats** (8800-series class devices documented in Programmers Guide V1.00). Packet layout is the same across models; unsupported fields are ignored based on equipment capabilities.

## Documented models (Guide V1.00)

| Model | Notes |
|-------|--------|
| 8810 | Multistage programmable; Event-Based™ air cleaning |
| 8820 | Touchscreen; humidity or ventilation; outdoor sensor; support modules |
| 8830 | 2-piece; humidity, dehumidification, ventilation; outdoor + wireless outdoor |
| 8840 | 7″ color; full IAQ; outdoor + wireless outdoor |
| 8081 / 8082 | Support modules (remote temp / temp+humidity) |

**Field extensions** (seen in community / this codebase, not in V1.00 table): model bytes `14` → 8840M, `28` → 6003; ports **7000** for some 6000-series.

## Transport

| Item | Value |
|------|--------|
| Layer | TCP |
| Default port (guide) | **8000** |
| Direction | Client (automation) connects **to** thermostat |
| Concurrent HA sessions | Effectively **one** automation TCP client (community observation; app uses a separate path) |
| Cloud | Separate port for firmware / 8840 weather — not this protocol |

## Time

Automation system is responsible for **date/time** synchronization (Setup attribute Date and Time). Guide recommends updating at least monthly.

## Provisioning (summary)

1. Power with 24VAC (RC & R).
2. Enter Wi‑Fi clear/provision mode on thermostat.
3. Join AP SSID like `APRILAIRE8820A50107`.
4. Browser: `http://192.168.1.99/index.html` — select LAN SSID/password (optional static IP).
5. Connect automation client to assigned LAN IP on port **8000**.

## Transaction types

| Type | Who starts | Role |
|------|------------|------|
| **COS** | Thermostat | Change-of-state push when subscribed |
| **Read Request / Response** | Host → thermostat | Poll attribute; response async |
| **Write** | Host → thermostat | Set attributes; NACK if rejected |
| **NACK** | Thermostat | Error / rejection with status code |

COS removes the need for continuous polling after subscriptions + initial Sync.

## Design principles for integrators

1. Prefer **COS subscriptions** + **Sync** over tight polling.
2. All temperatures on the wire are **Celsius** (½ °C resolution encoding).
3. Multi-field writes are **all-or-nothing** (any invalid field → NACK, none applied).
4. **Null (0)** on many fields means “do not change this field.”
5. Deadband rules apply in Auto mode — invalid dual setpoints NACK or cause opposing SP adjustment + COS.
