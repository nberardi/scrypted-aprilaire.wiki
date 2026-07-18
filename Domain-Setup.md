# Domain: Setup (`0x01`)

**Guide:** §1.1–§1.8

Installer packets are large. Below: attributes used daily by HA integrators in full detail; installer specialty fields summarized with guide pointers.

## 1.1 Thermostat Installer Settings

| | |
|--|--|
| COS | Yes |
| Access | **R** |

Very large read-only (to HA) map of installer variables: equipment type, stages, deadband, outdoor sensor mode, Away/Heat Blast enables, service reminder enables, progressive recovery, etc.

### Fields commonly needed by automation

| Concept | Guide use |
|---------|-----------|
| Temperature scale (also in §1.3) | Display consistency |
| **Deadband** | Dual-setpoint Auto enforcement (§J.6) |
| **Outdoor sensor** | 0 Not installed, 1 Installed, 2 **Automation** (host writes ODT) |
| Away feature enable | Gate Away hold UI |
| Heat Blast enable | Gate Heat Blast UI |
| Service reminder enables | Gate reminder monitoring |

Full byte-by-byte installer map is in the manufacturer guide §1.1 (dozens of SV variables). **scrypted-aprilaire** currently parses a **subset** (scale + outdoor sensor mode); expanding is backlog P1.6.

## 1.2 Contractor Information

| | |
|--|--|
| COS | Yes |
| Access | R/W |

Null-terminated ASCII fields for dealer name, phone, email, web (fixed max lengths with null fill). Used for display on some models.

## 1.3 Scale

| | |
|--|--|
| COS | No |
| Access | R/W |

| Byte | Field |
|-----:|-------|
| 0 | **0 = Fahrenheit**, **1 = Celsius** (display scale) |

Does **not** change wire encoding — wire remains Celsius.

## 1.4 Date and Time

| | |
|--|--|
| COS | No |
| Access | R/W |

Host should set clock for schedule accuracy (**≥ monthly** per best practices).

Typical fields (guide): second, minute, hour, day-of-week/date, month, year components — exact layout in §1.4 of manufacturer guide. Automation owns time base (not NTP on the thermostat for HA mode).

## 1.5 Air Cleaning Installer Settings

| | |
|--|--|
| COS | Yes |
| Access | R |

Installer configuration for air cleaner type / service reminder intervals (read by HA for status interpretation).

## 1.6 Humidity Control Installer Settings

| | |
|--|--|
| COS | Yes |
| Access | R |

Includes humidify/dehumidify equipment configuration and **RH deadband** behavior relevant when both hum and dehum exist. See guide for full SV map (modes, limits, lockouts).

## 1.7 Fresh Air Installer Settings

| | |
|--|--|
| COS | Yes |
| Access | R |

Timed vs ASHRAE setup, temperature/RH lockout limits, bedrooms/occupants/home size/CFM/climate for ASHRAE calculation, service reminder months. Many fields ignored unless matching setup mode is selected (guide notes).

## 1.8 Reset (power cycle)

| | |
|--|--|
| COS | No |
| Access | **W** |

| Byte | Field |
|-----:|-------|
| 0 | Write non-zero per guide to reset (behaves like power cycle) |

Non-volatile settings retained. Use carefully from automation.
