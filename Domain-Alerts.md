# Domain: Alerts (`0x04`)

**Guide:** §4.1–§4.3

## 4.1 Service Reminders Status

| | |
|--|--|
| COS | Yes |
| Access | R/W |

Service reminders only apply if **enabled by installer**.

### Write semantics (guide)

| Value | Meaning |
|------:|---------|
| 0 | **Clear** — clear this reminder if active |
| 1 | **Set** — no effect as “force active”; use for fields you do **not** want cleared |

### Layout (10 bytes)

| Byte | Field |
|-----:|-------|
| 0 | HVAC reminder clear/set |
| 1 | Air filter |
| 2 | Water panel |
| 3 | Dehumidifier (except 8810) |
| 4 | Fresh air |
| 5 | HVAC time till service 0–100 % |
| 6 | Air filter % |
| 7 | Water panel % |
| 8 | Dehumidifier % |
| 9 | Fresh air % |

**COS:** reminder becomes active/inactive; cleared at thermostat; feature uninstalled.

## 4.2 Alerts Status

| | |
|--|--|
| COS | Yes |
| Access | R |

| Byte | Field | Values |
|-----:|-------|--------|
| 0 | Indoor temperature | 0 None, 1 High, 2 Low |
| 1 | Indoor RH (except 8810) | 0 / 1 High / 2 Low |
| 2–3 | Reserved | |
| 4 | Service reminders alert | 0 / 1 |
| 5 | Heat pump fault | 0 / 1 |
| 6 | Built-in sensor fault | 0 / 1 |
| 7 | Remote sensor fault | 0 / 1 |
| 8 | RH sensor fault | 0 / 1 |
| 9 | OS fault | 0 / 1 |
| 10 | 3-wire communication fault | 0 / 1 (not 8810/8820) |
| 11 | 8056 wireless outdoor | 0 None, 1 ECM error, 2 Wireless error, 3 Low battery |
| 12 | Update complete | 0 / 1 |

Default alert limits (adjustable via §4.3): High temp 90 °F, Low 45 °F, High RH 65%, Low RH 30%.

## 4.3 Alerts Settings

| | |
|--|--|
| COS | Yes (8840 when saved) |
| Access | R/W |

Enable flags + **indexed** limit settings for high/low indoor temperature and RH (and related). Indices map to °F/°C pairs in the guide (e.g. high temp index 0 = 70 °F / 21 °C …). Full index tables: manufacturer guide §4.3.
