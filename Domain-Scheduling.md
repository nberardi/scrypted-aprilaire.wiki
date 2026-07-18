# Domain: Scheduling (`0x03`)

**Guide:** §3.1–§3.5

## 3.1 Schedule Settings

| | |
|--|--|
| COS | Yes |
| Access | R/W |

| Byte | Field | Values |
|-----:|-------|--------|
| 0 | Program type | 0 Programmable, 1 Non-programmable |

Disabling the program keeps current setpoints until changed via protocol or UI.

## 3.2 Away Settings

| | |
|--|--|
| COS | Yes |
| Access | R/W |

| Byte | Field | Values |
|-----:|-------|--------|
| 0 | Away fan | 1 On, 2 Auto, 3 Circ |
| 1 | Away heat index | 0→15.5 °C … 5→18.5 °C (see table) |
| 2 | Away cool index | 0→26.5 °C … 5→29.5 °C |

### Heat index map (guide)

| Index | °C | approx °F |
|------:|----|----------:|
| 0 | 15.5 | 60 |
| 1 | 16 | 61 |
| 2 | 16.5 | 62 |
| 3 | 17 | 63 |
| 4 | 17.5 | 64 |
| 5 | 18.5 | 65 |

### Cool index map

| Index | °C | approx °F |
|------:|----|----------:|
| 0 | 26.5 | 80 |
| 1 | 27 | 81 |
| 2 | 27.5 | 82 |
| 3 | 28.5 | 83 |
| 4 | 29 | 84 |
| 5 | 29.5 | 85 |

Defaults (guide best practices): Heat 62 °F, Cool 85 °F, Fan Auto.

## 3.3 Schedule Day

| | |
|--|--|
| COS | Yes |
| Access | R/W |
| Read selector | **Required** — day index 0–6 (Sun–Sat) as Read Request data |

Large payload: day selector + four events (Wake / Leave / Return / Sleep), each with start minute/hour, fan, heat SP, cool SP (packed temps).

| Day byte (write) | Meaning |
|-----------------:|---------|
| 0–6 | Sunday–Saturday |
| 7 | Weekdays (write only) |
| 8 | Weekend (write only) |
| 9 | All days (write only) |

Per event (pattern repeats for Wake, Leave, Return, Sleep):

- Start minute 0–59  
- Start hour 0–23  
- Fan: 1 On, 2 Auto, 3 Circ  
- Heat setpoint (packed °C)  
- Cool setpoint (packed °C)  

Events ordered by start time, not name. Deadband rules apply on write in Auto.

## 3.4 Schedule Hold

| | |
|--|--|
| COS | Yes |
| Access | R/W |
| Data length | **10 bytes** |

| Byte | Field | Values |
|-----:|-------|--------|
| 0 | Hold | 0 Disabled, 1 Temporary, 2 Permanent, 3 Away, 4 Vacation |
| 1 | Fan | 1 On, 2 Auto, 3 Circ |
| 2 | Heat SP | Packed temp (or Null when disabled) |
| 3 | Cool SP | Packed temp |
| 4 | DEH vacation | 0 Off; 50–70 %RH when used |
| 5 | End minute | 0–59 |
| 6 | End hour | 0–23 |
| 7 | End **date** | **1–31** (day of month) |
| 8 | End **month** | **1–12** |
| 9 | End year | Year − **2000** (0 = 2000) |

**Cancel hold:** Hold = Disabled; all other fields Null.

**COS causes:** hold expire; timed lockout; user hold change; incremental SP; setpoint/mode write; lockout change cancelling hold.

NACK if DEH written when dehumidification not installed / wrong vacation config, or deadband violation.

## 3.5 Heat Blast™

| | |
|--|--|
| COS | Yes |
| Access | R/W |

| Byte | Field |
|-----:|-------|
| 0 | 0 Off, 1 On |

Raises room temperature by installer offset (default **3 °**), then returns to normal setpoint. NACK if room already too warm (guide: over **85 °F**). Cancel via Heat Blast off, cancel hold, or new hold.
