# Functional Domains (payload summaries)

Summaries of attribute payloads used by integrators. See manufacturer guide for full installer byte maps.

## Control

### 2.1 Setpoint & Mode (4 data bytes)

| Byte | Field | Notes |
|-----:|-------|--------|
| 0 | Mode | 0 Null, 1 Off, 2 Heat, 3 Cool, 4 EmHeat, 5 Auto |
| 1 | Fan | 0 Null/Reserved, 1 On, 2 Auto, 3 Circ |
| 2 | Heat setpoint | Temperature byte or Null |
| 3 | Cool setpoint | Temperature byte or Null |

### 2.2 Increment Setpoint (4 bytes)

Each byte: 0 Decrement, 1 Increment, 2 Null — heat, cool, humidifier, dehumidifier.

### 2.3 Dehumidification setpoint

1 byte: `0` = Off; `40–90` = %RH.

### 2.4 Humidification setpoint

1 byte: `0` = Off; auto mode uses low indices; manual ~`10–50` %RH (see guide).

### 2.5 Fresh Air

| Byte | Field |
|-----:|-------|
| 0 | Mode: 0 Off, 1 Automatic |
| 1 | Event: 0 Off, 2 = 3h, 3 = 24h |

### 2.6 Air Cleaning

| Byte | Field |
|-----:|-------|
| 0 | Mode: 0 Off, 1 Constant, 2 Automatic |
| 1 | Event: 0 Off, 3 = 3h, 4 = 24h |

### 2.7 Thermostat / IAQ Available (read-only)

| Byte | Field |
|-----:|-------|
| 0 | Thermostat modes capability 1–6 |
| 1 | Air cleaning yes/no |
| 2 | Fresh air yes/no |
| 3 | Dehumidification yes/no |
| 4 | Humidification: 0 none, 1 auto, 2 manual |

## Scheduling

### 3.2 Away Settings

| Byte | Field |
|-----:|-------|
| 0 | Fan: 1 On, 2 Auto, 3 Circ |
| 1 | Heat index 0–5 → 15.5…18.5 °C |
| 2 | Cool index 0–5 → 26.5…29.5 °C |

### 3.4 Schedule Hold (10 data bytes)

| Byte | Field |
|-----:|-------|
| 0 | Hold: 0 Disabled, 1 Temporary, 2 Permanent, 3 Away, 4 Vacation |
| 1 | Fan |
| 2 | Heat SP |
| 3 | Cool SP |
| 4 | DEH vacation %RH (50–70 or 0 Off) |
| 5 | End minute 0–59 |
| 6 | End hour 0–23 |
| 7 | End date 1–31 |
| 8 | End month **1–12** |
| 9 | End year = value + 2000 |

Cancel hold: hold = Disabled, other fields Null.

### 3.5 Heat Blast

1 byte: 0 Off, 1 On. NACK if room temp too high (guide: over 85 °F).

## Sensors

### 5.2 Controlling sensors (8 bytes)

Pairs of (status, value) for indoor temp, outdoor temp, indoor humidity, outdoor humidity.

### 5.4 Written outdoor temperature

| Byte | Field |
|-----:|-------|
| 0 | Status (read/COS): 0 OK, 4 Timed Out — **write as 0** |
| 1 | Temperature byte |

## Status

### 7.1 COS subscriptions

29 bytes (0–28), each 0 = not subscribed, 1 = subscribed. See guide for index map (setpoints, sensors, status, name, etc.).

### 7.2 Sync

Write `0x01` to start; COS `0x01` = complete.

### 7.6 Thermostat status (4 bytes)

Heating equipment, cooling equipment, progressive recovery, fan active.

### 7.7 IAQ status (4 bytes)

Dehumidification, humidification, ventilation, air cleaning equipment state.

### 7.8 Thermostat errors

1 byte E-code (0 none, 1–8 sensor/memory/ECM errors per guide).

## Identification

### 8.1 Revision & Model

Hardware ASCII, firmware major/minor, protocol major, model number, radio firmware major/minor.

Model number (guide): 0=8476W … 7=8840.

### 8.2 MAC

6 MAC octets + force connection + HVAC/Automation setting. Forced connections: keep link open ≥5 s.

### 8.5 Name

Postal/location (7 chars + null) + name (15 chars + null) style layout.

## Setup

### 1.3 Scale

0 = °F, 1 = °C (display).

### 1.1 Installer Settings

Large packet; includes outdoor sensor mode, deadband, feature enables, etc. This project currently uses a **subset** (scale + outdoor sensor mode). Full map remains in the manufacturer guide.
