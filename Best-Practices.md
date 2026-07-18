# Best Practices (Guide §J)

On **every connect**, synchronize host and thermostat. After initial sync, rely on **COS** (and occasional reads).

> **Sync attribute** can replace many individual reads: write Sync `0x01` to dump all subscribed COS data.

## Checklist

| # | Action | Attribute |
|---|--------|-----------|
| 1 | Manage COS subscriptions (read optional, write desired set) | Status / COS |
| 2 | Temperature scale for display | Setup / Scale |
| 3 | Set date and time (≥ monthly) | Setup / Date and Time |
| 4 | Read available thermostat & IAQ modes | Control / IAQ Available |
| 5 | Read current setpoints & mode | Control / Setpoint & Mode |
| 6 | Deadband for Auto dual setpoints | Installer Settings |
| 7 | Hum/dehum setpoints if available | Control / 3–4 |
| 8 | Fresh air if available | Control / 5 |
| 9 | Air cleaning if available | Control / 6 |
| 10 | Schedule enable / program | Scheduling / 1, 3 |
| 11 | Hold status | Scheduling / 4 |
| 12 | Thermostat equipment status | Status / 6 |
| 13 | IAQ equipment status | Status / 7 |
| 14 | Support modules | Sensors / 3 |
| 15 | Controlling sensors; multi-stat ODT write | Sensors / 2, 4 |
| 16 | Away enable + Away settings | Installer + Scheduling / 2 |
| 17 | Heat Blast if enabled | Scheduling / 5 |
| 18 | Service reminders | Alerts / 1 |
| 19 | Hi/Lo temp & RH alerts | Alerts / 2 |
| 20 | Name / permanent messages | Identification / 5, Messaging |

## Multi-thermostat outdoor temperature

1. Find which stats have real outdoor sensors vs **Automation** mode (installer outdoor sensor field).
2. Read controlling outdoor temp from a source stat.
3. Write **Written Outdoor Temperature** to Automation stats **more often than every 10 minutes**.

## Deadband (Auto)

Minimum separation between heat and cool setpoints (default 3 °F). If host adjusts one setpoint inside the deadband, either:

- Adjust the opposing setpoint, or  
- Receive NACK / thermostat auto-correction + COS.

## This plugin’s current bootstrap

`AprilaireClient.connect` currently:

1. Read MAC, Revision/Model, Name, IAQ Available  
2. Write COS subscription vector  
3. Plugin writes **Sync** after device discovery  

See [Codebase Mapping](Codebase-Mapping) and [Implementation Backlog](Implementation-Backlog) for gaps vs this checklist.
