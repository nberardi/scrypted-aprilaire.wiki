# Functional Domain: Identification (0x08)

> **Source:** Aprilaire WiFi Thermostat for Home Automation — Programmer’s Guide **V1.00**  
> Complete guide text, tables, and diagram text (converted from the official document; not summarized).  
> Project: [scrypted-aprilaire](https://github.com/nberardi/scrypted-aprilaire)


## 8.1  Revision & Model


The Revision & Model Attribute is used to read the revision information for the product.



**Identification**

| Revision & Model | Revision & Model information for HW,  Firmware, and Protocol Revision | COS Supported: Yes |
| --- | --- | --- |
| WiFi Thermostat Protocol Permissions: Read |  |  |
| COS Caused By: (This Attribute COS is only used during a SYNC) |  |  |
| Hardware Revision | Byte 0 | ASCII Revisions prior to production will be numeric starting with 1.  Beginning with the first production build the revision will be a letter beginning with A. |
| Firmware Major Revision | Byte 1 | 0-255: Major Firmware Revision |
| Firmware Minor Revision | Byte 2 | 0-255: Minor Firmware Revision |
| Protocol Major Revision | Byte 3 | 0-255: Protocol Revision |
| Model Number | Byte 4 | 0: 8476W 1: 8810 2: 8620W 3: 8820 4: 8910W 5: 8830 6: 8920W 7:8840          8-255: Reserved |
| Gainspan Firmware Major Revision | Byte 5 | 0-255: Major Firmware Revision |
| Gainspan Firmware Minor Revision | Byte 6 | 0-255: Minor Firmware Revision |


## 8.2  MAC Address



**Identification**

| MAC Address | COS Supported: No |  |
| --- | --- | --- |
| WiFi Thermostat Protocol Permissions: Read (A read request of this packet will also return an Alerts COS) |  |  |
| 1st two digits | Byte 0 | 0-179: reserved 180: (Hex B4) Default           181-255:  Reserved Octet value |
| 2nd two digits | Byte 1 | 0-129: reserved 130: (Hex 82) Default           131-255:  Reserved Octet value |
| 3rd two digits | Byte 2 | 0-84: reserved 85: (Hex 55) Default           86-255:  Reserved Octet value |
| 4th two digits | Byte 3 | 0-255:  Octet value |
| 5th two digits | Byte 4 | 0-255:  Octet value |
| 6th two digits | Byte 5 | 0-255:  Octet value |
| Force Connection | Byte 6 | 0: No alert/Reminders 1: Alerts/Reminders active 2: Weather update required 3-255: Reserved Note: All forced connections require the connection to be kept open minimum of 5s |
| HVAC/Automation Setting | Byte 7 | 0: HVAC 1: Automation 2-255: Reserved |


## 8.5  Thermostat Name



**Identification**

| Thermostat Name (Except 8810,8820,8830) | Thermostat name (or thermostat name) | COS Supported: No |
| --- | --- | --- |
| WiFi Thermostat Protocol Permissions: Read/Write |  |  |
| Char 7+Null | Dependent on size | bits 7-0: Character Alphanumeric Zip/postal code HEX Values for Character or Null to terminate the line. Ex. 12345\0\0\0 US zip, 1234567\0 Canada Default: 00000\0\0\0 (first 5 0’s are ASCII last 3 are nulls) |
| Char 15 + Null | Dependent on size | bits 7-0: Character HEX Values for Character or Null to terminate the line. Default: Aprilaire_Model number    (ex. Aprilaire_8920W) |
