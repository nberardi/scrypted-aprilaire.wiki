# K.  Attribute Table

> **Source:** Aprilaire WiFi Thermostat for Home Automation — Programmer’s Guide **V1.00**  
> Complete guide text, tables, and diagram text (converted from the official document; not summarized).  
> Project: [scrypted-aprilaire](https://github.com/nberardi/scrypted-aprilaire)



| Functional Domain | Byte | Attribute | Byte | COS | R/W |
| --- | --- | --- | --- | --- | --- |
| Set-up | 0x01 | Thermostat Installer Settings | 0x01 | Yes | R |
|  | Contractor Information | 0x02 | Yes | R/W |  |
|  | Scale | 0x03 | No | R/W |  |
|  | Date and Time | 0x04 | No | R/W |  |
|  | Air Cleaning Installer Settings | 0x05 | Yes | R |  |
|  | Humidity Control Installer Settings | 0x06 | Yes | R |  |
|  | Fresh Air Installer Settings | 0x07 | Yes | R |  |
|  | Reset/Power cycle | 0x08 | No | W |  |
| Control | 0x02 | Thermostat Setpoint & Mode Settings | 0x01 | Yes | R/W |
|  | Increment Setpoint | 0x02 | No | W |  |
|  | Dehumidification Setpoint | 0x03 | Yes | R/W |  |
|  | Humidification Setpoint | 0x04 | Yes | R/W |  |
|  | Fresh Air Setting | 0x05 | Yes | R/W |  |
|  | Air Cleaning Setting | 0x06 | Yes | R/W |  |
|  | Thermostat & IAQ Available | 0x07 | Yes | R |  |
| Scheduling | 0x03 | Schedule Settings | 0x01 | Yes | R/W |
|  | Away Settings | 0x02 | Yes | R/W |  |
|  | Schedule Day | 0x03 | Yes | R/W |  |
|  | Schedule Hold | 0x04 | Yes | R/W |  |
|  | Heat Blast | 0x05 | Yes | R/W |  |
| Alerts | 0x04 | Service Reminders Status | 0x01 | Yes | R/W |
|  | Alerts Status | 0x02 | Yes | R |  |
|  | Alerts Settings | 0x03 | Yes | R/W |  |
| Sensors Values | 0x05 | Sensor Values | 0x01 | No | R |
|  | Controlling Sensor Values | 0x02 | Yes | R |  |
|  | Support Modules | 0x03 | Yes | R |  |
|  | Written Outdoor Temp Value | 0x04 | Yes | R/W |  |
| Lockout | 0x06 | Lockout Settings | 0x01 | Yes | R/W |
| Status | 0x07 | COS | 0x01 | No | R/W |
|  | Sync | 0x02 | No | W |  |
|  | Off line | 0x05 | Yes | NA |  |
|  | Thermostat Status | 0x06 | Yes | R |  |
|  | IAQ Status | 0x07 | Yes | R |  |
|  | Thermostat Error | 0x08 | Yes | R |  |
| Identification | 0x08 | Revision & Model | 0x01 | Yes | R |
|  | MAC Address | 0x02 | No | R |  |
|  | Thermostat Name | 0x05 | No | R/W |  |
| Messaging | 0x09 | Permanent Messages | 0x01 | No | R/W |
|  | Temporary Message | 0x02 | No | R/W |  |
| Display | 0x0A | LCD Backlight Settings | 0x01 | No | R/W |


# J.  Attributes
