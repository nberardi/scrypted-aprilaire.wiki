# K.  Attribute Table

> **Source:** Aprilaire WiFi Thermostat for Home Automation — Programmer’s Guide **V1.00**  
> Complete guide text and tables (converted from the official document; not summarized).  
> Project: [scrypted-aprilaire](https://github.com/nberardi/scrypted-aprilaire)



| Functional Domain | Byte | Attribute | Byte | COS | R/W |
| --- | --- | --- | --- | --- | --- |
| Set-up | 0x01 | Thermostat Installer Settings | 0x01 | Yes | R |
| Set-up | 0x01 | Contractor Information | 0x02 | Yes | R/W |
| Set-up | 0x01 | Scale | 0x03 | No | R/W |
| Set-up | 0x01 | Date and Time | 0x04 | No | R/W |
| Set-up | 0x01 | Air Cleaning Installer Settings | 0x05 | Yes | R |
| Set-up | 0x01 | Humidity Control Installer Settings | 0x06 | Yes | R |
| Set-up | 0x01 | Fresh Air Installer Settings | 0x07 | Yes | R |
| Set-up | 0x01 | Reset/Power cycle | 0x08 | No | W |
| Control | 0x02 | Thermostat Setpoint & Mode Settings | 0x01 | Yes | R/W |
| Control | 0x02 | Increment Setpoint | 0x02 | No | W |
| Control | 0x02 | Dehumidification Setpoint | 0x03 | Yes | R/W |
| Control | 0x02 | Humidification Setpoint | 0x04 | Yes | R/W |
| Control | 0x02 | Fresh Air Setting | 0x05 | Yes | R/W |
| Control | 0x02 | Air Cleaning Setting | 0x06 | Yes | R/W |
| Control | 0x02 | Thermostat & IAQ Available | 0x07 | Yes | R |
| Scheduling | 0x03 | Schedule Settings | 0x01 | Yes | R/W |
| Scheduling | 0x03 | Away Settings | 0x02 | Yes | R/W |
| Scheduling | 0x03 | Schedule Day | 0x03 | Yes | R/W |
| Scheduling | 0x03 | Schedule Hold | 0x04 | Yes | R/W |
| Scheduling | 0x03 | Heat Blast | 0x05 | Yes | R/W |
| Alerts | 0x04 | Service Reminders Status | 0x01 | Yes | R/W |
| Alerts | 0x04 | Alerts Status | 0x02 | Yes | R |
| Alerts | 0x04 | Alerts Settings | 0x03 | Yes | R/W |
| Sensors Values | 0x05 | Sensor Values | 0x01 | No | R |
| Sensors Values | 0x05 | Controlling Sensor Values | 0x02 | Yes | R |
| Sensors Values | 0x05 | Support Modules | 0x03 | Yes | R |
| Sensors Values | 0x05 | Written Outdoor Temp Value | 0x04 | Yes | R/W |
| Lockout | 0x06 | Lockout Settings | 0x01 | Yes | R/W |
| Status | 0x07 | COS | 0x01 | No | R/W |
| Status | 0x07 | Sync | 0x02 | No | W |
| Status | 0x07 | Off line | 0x05 | Yes | NA |
| Status | 0x07 | Thermostat Status | 0x06 | Yes | R |
| Status | 0x07 | IAQ Status | 0x07 | Yes | R |
| Status | 0x07 | Thermostat Error | 0x08 | Yes | R |
| Identification | 0x08 | Revision & Model | 0x01 | Yes | R |
| Identification | 0x08 | MAC Address | 0x02 | No | R |
| Identification | 0x08 | Thermostat Name | 0x05 | No | R/W |
| Messaging | 0x09 | Permanent Messages | 0x01 | No | R/W |
| Messaging | 0x09 | Temporary Message | 0x02 | No | R/W |
| Display | 0x0A | LCD Backlight Settings | 0x01 | No | R/W |


# J.  Attributes
