# Functional Domain: Lockout (0x06)

> **Source:** Aprilaire WiFi Thermostat for Home Automation — Programmer’s Guide **V1.00**  
> Complete guide text, tables, and diagram text (converted from the official document; not summarized).  
> Project: [scrypted-aprilaire](https://github.com/nberardi/scrypted-aprilaire)


## 6.1  Lockout Settings


The Lockout Settings Attribute allows the Home Automation System to lock out Mode, Fan and Setpoint control at the thermostat. The Home Automation System may only wish to write certain values.



**Lockouts**

| Lockout Settings | Mode, Fan and Setpoint Lockout at the thermostat | COS Supported: Yes |
| --- | --- | --- |
| WiFi Thermostat Protocol Permissions: Read/Write |  |  |
| COS Caused By:   A change in lockout settings at the thermostat. |  |  |
| SV29.Lockout Type | Byte 0 | 0: None 1: Full 2: Partial 3-255: Reserved Full: Enables the Mode, Fan and Dehumidification lockouts and sets the Setpoint lockout to Full. None: Disables the Mode, Fan and Dehumidification lockouts and sets the Setpoint lockout to None Partial: Each lockout is configured individually based on its setting. |
| SV30.Mode | Byte 1 | 0: Lockout Disabled 1: Lockout Enabled 2-255: Reserved Note: Mode should be ignored if Lockout Type is set to Full or None. |
| SV31.Fan | Byte 2 | 0: Lockout Disabled 1: Lockout Enabled 2-255: Reserved Note: Fan should be ignored if Lockout Type is set to Full or None |
| SV32.Dehumidifier | Byte 3 | 0: Lockout Disabled 1: Lockout Enabled 2-255: Reserved Note: Dehumidifier should be ignored if Lockout Type is set to Full or None |
| SV35.Menu Screen Lockout | Byte 4 | 0: Disabled            1: Enabled             3-255: Reserved Note: This is set by default if any other item is set in a partial hold |
| SV33.Setpoint | Byte 5 | 0: Lockout Disabled 1: Lockout – Range; Changes within a limited setpoint range allowed 2:  Lockout – Timed and Range; Changes within limited setpoint range allowed 3: Lockout – Full; No changes to setpoint allowed 4-255: Reserved Note: Setpoint should be ignored if Lockout Type is set to Full or None |
| SV34.Setpoint Range | Byte 6 | 0: 1F or 0.5C 1: 2F or 1C 2: 3F or 1.5C 3: 4F or 2C 4: 5F or 2.5C 5: 6F or 3C 6: 7F or 3.5C 7: 8F or 4C 8: 9F or 4.5C 9: 10F or 5C 10: 11F of 5.5C 11: 12F or 6C 12: 13F or 6.5C 13: 14F or 7C 14: 15F or 7.5C 15: 16F or 8C 16: 17F or 8.5C 17: 18F or 9C 18: 19F of 9.5C 19: 20F or 10C 20-255: Reserved Note: Setpoint Range should be ignored if Lockout Type is set to Full or None OR Setpoint is set to Full or Disabled. |
| SV36.Setpoint Time | Byte 7 | 0: 15 minutes 1: 30 minutes 2: 45 minutes 3: 60 minutes 4: 75 minutes 5: 90 minutes 6: 105 minutes 7: 120 minutes 8: 135 minutes 9: 150 minutes 10: 165 minutes 11: 180 minutes 12: 195 minutes 13: 210 minutes 14: 225 minutes 15: 240 minutes 16: 255 minutes 17: 270 minutes 18: 285 minutes 19: 300 minutes 20: 315 minutes 21: 330 minutes 22: 345 minutes 23: 360 minutes 24: 375 minutes 25: 390 minutes 26: 405 minutes 27: 420 minutes 28: 435 minutes 29: 450 minutes 30: 465 minutes 31: 480 minutes 32: -255: Reserved Note: Setpoint Time should be ignored if Lockout Type is set to Full or None OR Setpoint is set to Full, Range or Disabled. |
