# Packet Frame

## Layout

Every message (host or thermostat) uses the same frame:

| Field | Size | Description |
|-------|------|-------------|
| **REV** | 1 byte | Protocol revision (typically `0x01`) |
| **SEQ** | 1 byte | Sequence number (see ranges below) |
| **CNT** | 2 bytes | Payload length, **big-endian** |
| **PAYLOAD** | CNT bytes | Action + domain + attribute + data (or NACK layout) |
| **CRC** | 1 byte | 8-bit CRC over REV + SEQ + CNT + PAYLOAD |

```
Offset:  0     1     2     3     4 .............. 4+CNT-1   4+CNT
Field:  REV   SEQ   CNT_H CNT_L  [ PAYLOAD ........ ]       CRC
```

Example (guide §G — Write setpoint/mode, CNT = 7):

```
01 00 00 07 01 02 01 00 01 15 5A [CRC]
│  │  │     │  │  │  └─ data: mode=Null, fan=On, heat=21.0°C, cool=26.5°C
│  │  │     │  │  └─ attribute 0x01 (Setpoint & Mode)
│  │  │     │  └─ domain 0x02 (Control)
│  │  │     └─ action 0x01 (Write)
│  │  └─ count 0x0007
│  └─ sequence 0x00
└─ revision 0x01
```

## Sequence numbers

| Source | Range |
|--------|--------|
| Home automation / cloud | **0–127** |
| Thermostat | **128–255** |
| Read Response | **Same SEQ** as the Read Request that triggered it |
| Retries | **Same SEQ** as the original attempt |

## CRC

- Covers: `REV || SEQ || CNT || PAYLOAD`
- 8-bit algorithm using the project’s lookup table in `AprilaireClient.ts` (`generateCrc` / `crcMap`)
- Must match for a frame to be accepted

> Note: Early narrative in the guide sometimes labels the trailer “Reserved `0xFF`”; the formal frame table defines it as **CRC**. Implementations (this project and pyaprilaire) use CRC.

## Normal payload structure (non-NACK)

| Field | Size | Description |
|-------|------|-------------|
| Action | 1 | See [Actions and Transactions](Actions-and-Transactions) |
| Functional domain | 1 | Attribute group (Setup=1 … Display=10) |
| Attribute | 1 | Attribute within domain |
| Data | 0…N | Attribute-specific |

`CNT = 3 + data_length` for normal messages.

## NACK payload structure

NACK has **no** domain/attribute:

| Field | Size |
|-------|------|
| Action = `0x06` | 1 |
| Status code | 1 |

`CNT = 2`. See [NACK Codes](NACK-Codes).
