# Domain: Sensors (`0x05`)

**Guide:** §5.1–§5.4

## Temperature / humidity status enums (common)

### Temperature sensor status

| Value | Meaning |
|------:|---------|
| 0 | No error |
| 1 | Out of range low |
| 2 | Out of range high |
| 3 | Not installed |
| 4 | Open / error open |
| 5 | Short / error short |

### Humidity sensor status

| Value | Meaning |
|------:|---------|
| 0 | No error |
| 3 | Not installed |
| 4 | Error |

## 5.1 Sensor Values & Status

| | |
|--|--|
| COS | No |
| Access | R |

Full array of built-in / wired remote / outdoor / humidity / RAT / LAT / wireless outdoor pairs (status + value). Use for monitoring non-controlling sensors. Prefer **5.2** for the sensors that actually drive control.

Typical pairs (status byte then value byte): indoor built-in temp, wired remote temp, outdoor wired temp, indoor humidity, return air temp, leaving air temp, wireless outdoor temp, wireless outdoor humidity.

Values: packed temperature bytes or %RH 0–100.

## 5.2 Controlling Sensors Status and Value

| | |
|--|--|
| COS | Yes |
| Access | R |

The sensors **actually selected** for indoor/outdoor temperature and humidity control.

| Byte | Field |
|-----:|-------|
| 0 | Indoor temperature status |
| 1 | Indoor temperature value (packed °C) |
| 2 | Outdoor temperature status |
| 3 | Outdoor temperature value |
| 4 | Indoor humidity status |
| 5 | Indoor humidity % |
| 6 | Outdoor humidity status |
| 7 | Outdoor humidity % |

**COS causes:** controlling sensor status or value changes.

## 5.3 Support Modules

| | |
|--|--|
| COS | Yes |
| Access | R |
| Read selector | Module index **0–3** as Read Request data |
| Models | Up to 4 modules; not 8810 |

Describes module type and remote sensor values (temp/RH) configured as monitoring or controlling. Full byte map in manufacturer guide; use when averaging/remote sensors are installed (8081/8082).

## 5.4 Written Outdoor Temperature Value

| | |
|--|--|
| COS | Yes (status → Timed Out) |
| Access | R/W |
| Constraint | For **Automation** outdoor-sensor mode only |

| Byte | Field | Notes |
|-----:|-------|--------|
| 0 | Outdoor sensor status | **Read/COS only.** 0 No error; 4 Timed Out. **Writes must send 0** (does not overwrite real status). |
| 1 | Temperature | Packed °C. Writes **do not** generate COS. Negatives limited per guide. |

**Staleness:** if no successful update for **10 minutes**, value is invalid / timed out. Host should refresh **more often than every 10 minutes** when sharing one outdoor sensor across multiple thermostats (§J.15).
