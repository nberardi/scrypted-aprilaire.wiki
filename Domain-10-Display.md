# Functional Domain: Display (0x0A)

> **Source:** Aprilaire WiFi Thermostat for Home Automation — Programmer’s Guide **V1.00**  
> Complete guide text, tables, and diagram text (converted from the official document; not summarized).  
> Project: [scrypted-aprilaire](https://github.com/nberardi/scrypted-aprilaire)


## 10.1  LCD Backlight Settings


The LCD Backlight Attribute is used to turn on or off the Backlight and set Backlight intensity.



**Display**

| LCD Backlight Settings | LCD Backlight operation and intensity | COS Supported: No |
| --- | --- | --- |
| COS Caused By: Backlight settings change at the thermostat |  |  |
| WiFi Thermostat Protocol Permissions: Read/Write |  |  |
| 44. Constant Backlight (8840 screensaver) | Byte 0 | 0: OFF (8840 screen saver, Blank) 1: Reserved for all except 8840 (8840 screen saver, Clock & Temp) 2: ON (8840 screen saver, Dim*) 3-255: Reserved |
| 45.Active Backlight Level | Byte 1 | 0: Off(except 8840) 1: 10%(except 8840) 2: 20%(except 8840) 3: 30%(except 8840) 4: 40%(except 8840) 5: 50% 6: 60% 7: 70% 8: 80% 9: 90% 10: 100% 11-255: Reserved Note: When constant backlight is selected the minimum setting for Active Backlight is 40%. |
