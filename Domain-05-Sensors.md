# Functional Domain: Sensors (0x05)

> **Source:** Aprilaire WiFi Thermostat for Home Automation — Programmer’s Guide **V1.00**  
> Complete guide text, tables, and diagram text (converted from the official document; not summarized).  
> Project: [scrypted-aprilaire](https://github.com/nberardi/scrypted-aprilaire)


## 5.1  Sensor Values & Status


The Sensor Values Attribute is read only and used to communicate the status of the temperature and RH sensors to the Home Automation System.



**Sensors**

| Sensor Values & Status |  | COS Supported: No |
| --- | --- | --- |
| WiFi Thermostat Protocol Permissions: Read |  |  |
|  |  |  |
| Built in Temperature Sensor Status | Byte 0 | 0: No Error 1: Out of Range Low 2: Out of Range High 3: Reserved 4: Open 5: Short 6-255 Reserved |
| Built In Temperature Sensor Value | Byte 1 | bits 7: Built-in Sensor Sign 0: Positive 1: Reserved bits 6: Built-in Sensor ½ Celsius Indicator 0: “.0” Celsius 1: “.5” Celsius bits 5-0: Built-in Sensor value in Celsius 0-40: Value (refer to appendix 1 for C / F conversion) 40-63: Reserved (out of range) |
| Wired Remote Temperature Sensor Status | Byte 2 | 0: No Error 1: Out of Range Low 2: Out of Range High 3: Reserved 4: Open 5: Short 6-255 Reserved |
| Wired Remote Temperature Sensor Value | Byte 3 | bits 7: Wired Remote Sensor Sign 0: Positive 1: Reserved bits 6: Wired Sensor ½ Celsius Indicator 0: “.0” Celsius 1: “.5” Celsius bits 5-0: Built-in Sensor value in Celsius 0-40: Value (refer to appendix 1 for C / F conversion) 41: Reserved 42-63: Reserved (out of range) |
| Wired Outdoor Temperature Sensor Status | Byte 4 | 0: No Error 1: Out of Range Low 2: Out of Range High 3: Reserved 4: Open 5: Short 6-255 Reserved Note: This status is for wired and wireless sensor values only |
| Wired Outdoor Temperature Sensor Value | Byte 5 | bits 7 Outdoor Sensor Sign 0: Positive 1: Negative bits 6 Outdoor Sensor ½ Celsius Indicator 0: “.0” Celsius 1: “.5” Celsius bits 5-0: Outdoor Sensor Value 0-55: Value (refer to appendix 1 for C / F conversion) 56-63 : Reserved (out of range) Note: This value is for wired and wireless sensor values only |
| Built in Humidity Sensor Status (except 8810) | Byte 6 | 0: No Error1: Reserved 2: Reserved 3: Not Installed 4: Error 5-255: Reserved |
| Built in Humidity Sensor Value (except 8810) | Byte 7 | 0: Reserved 1-99: %RH 100-255: Reserved |
| RAT Sensor Status (except 8810,8820) | Byte 8 | 0: No Error 1: Out of Range Low 2: Out of Range High 3: Reserved 4: Open 5: Short 6-255 Reserved |
| RAT Sensor Value (except 8810,8820) | Byte 9 | bits 7 RAT Sensor 0: Positive 1: Negative bits 6 Outdoor Sensor ½ Celsius Indicator 0: “.0” Celsius 1: “.5” Celsius bits 5-0: Outdoor Sensor Value 0-55: Value (refer to appendix 1 for C / F conversion) 56-63 : Reserved (out of range) |
| LAT Sensor Status (except 8810,8820) | Byte 10 | 0: No Error 1: Out of Range Low 2: Out of Range High 3: Reserved 4: Open 5: Short 6-255 Reserved |
| LAT Sensor Value (except 8810,8820) | Byte11 | bits 7 LAT Sensor 0: Positive 1: Negative bits 6 Outdoor Sensor ½ Celsius Indicator 0: “.0” Celsius 1: “.5” Celsius bits 5-0: Outdoor Sensor Value 0-55: Value (refer to appendix 1 for C / F conversion) 56-63 : Reserved (out of range) |
| Wireless Outdoor Temperature Sensor Status (except 8810,8820) | Byte 12 | 0: No Error 1: Out of Range Low 2: Out of Range High 3: Reserved 4: Open 5: Short 6-255 Reserved Note: This status is for wired and wireless sensor values only |
| Wireless Outdoor Temperature Sensor Value (except 8810,8820) | Byte 13 | bits 7 Outdoor Sensor Sign 0: Positive 1: Negative bits 6 Outdoor Sensor ½ Celsius Indicator 0: “.0” Celsius 1: “.5” Celsius bits 5-0: Outdoor Sensor Value 0-55: Value (refer to appendix 1 for C / F conversion) 56-63 : Reserved (out of range) Note: This value is for wired and wireless sensor values only |
| Wireless Outdoor Humidity Sensor Status (except 8810,8820) | Byte 14 | 0: No Error1: Reserved 2: Reserved 3: Not Installed 4: Error 5-255: Reserved |
| Wireless Outdoor Humidity Sensor Value (except 8810,8820) | Byte 15 | 0: Reserved 1-99: %RH 100-255: Reserved |


## 5.2  Controlling Sensors Status and Value



**Sensors**

| Controlling Sensors Status and Value | Status and Values of controlling sensors | COS Supported: Yes |
| --- | --- | --- |
| WiFi Thermostat Protocol Permissions: Read |  |  |
| COS Caused By: A Sensor Status Changes (Low, High, Open, Short, No Error ect.). Built in Sensor value changes. Remote Sensor value changes. Wired Outdoor Sensor value changes. Humidity Sensor value changes. |  |  |
| Indoor Temperature Controlling Sensor Status | Byte 0 | 0: No Error 1: Out of Range Low 2: Out of Range High 3: Not Installed 4: Open 5: Short 6-255 Reserved |
| Indoor Temperature Controlling Sensor Value | Byte 1 | bits 7      Sensor Value 0: Positive 1: Negative bits 6 Outdoor Sensor ½ Celsius Indicator 0: “.0” Celsius 1: “.5” Celsius bits 5-0: Outdoor Sensor Value 0-55: Value (refer to appendix 1 for C / F conversion) 56-63 : Reserved (out of range) |
| Outdoor Temperature Controlling Sensor Status | Byte 2 | 0: No Error 1: Out of Range Low 2: Out of Range High 3: Not Installed 4: Open 5: Short 6-255 Reserved |
| Outdoor Temperature Controlling Sensor Value | Byte 3 | bits 7  Sensor Value 0: Positive 1: Negative bits 6 Outdoor Sensor ½ Celsius Indicator 0: “.0” Celsius 1: “.5” Celsius bits 5-0: Outdoor Sensor Value 0-55: Value (refer to appendix 1 for C / F conversion) 56-63 : Reserved (out of range) |
| Indoor Humidity Controlling Sensor Status | Byte 4 | 0: No Error1: Reserved 2: Reserved 3: Not Installed 4: Error 5-255: Reserved |
| Indoor Humidity Controlling Sensor Value (except 8810) | Byte 5 | 0: Reserved 1-99: %RH 100-255: Reserved |
| Outdoor Humidity Controlling Sensor Status (except 8810) | Byte 6 | 0: No Error1: Reserved 2: Reserved 3: Not Installed 4: Error 5-255: Reserved |
| Outdoor Humidity Controlling Sensor Value (except 8810) | Byte 7 | 0: Reserved 1-99: %RH 100-255: Reserved |


## 5.3  Support Modules


Notes:


1. Use Read Request Data to select a support module number to read. Only one support module can be read at a time. See section H. Action Syntax Details: Read request, for details.



**Sensors**

| Support Module (except 8810) | Support Module Sensor Values Note: Use Read Request data to select module number for Read Requests | COS Supported: Yes |
| --- | --- | --- |
| WiFi Thermostat Protocol Permissions: Read |  |  |
| Module Address | Byte 0 | 0: Reserved 1:1 2:2 3:3 4:4 5-255: Reserved |
| Sensor 1 Status | Byte 1 | 0: Normal 1-2: Reserved 3: Not Installed 4: Error 3-255: Reserved |
| Sensor 1 Mode | Byte 2 | 0: Control 1: Monitor 2: Absent 3-255: Reserved |
| Sensor 1 Temp Value | Byte 3 | bits 7:  Sensor 1 Temp 0: Positive 1: Reserved bits 6: Wired Sensor ½ Celsius Indicator 0: “.0” Celsius 1: “.5” Celsius bits 5-0: Built-in Sensor value in Celsius 0-40: Value (refer to appendix 1 for C / F conversion) 41-63: Reserved (out of range) |
| Sensor 2 Status | Byte 4 | 0: Normal 1-2: Reserved 3: Not Installed 4: Error 3-255: Reserved |
| Sensor 2 Mode | Byte 5 | 0: Control 1: Monitor 2: Absent 3-255: Reserved |
| Sensor 2 Temp  Value | Byte 6 | bits 7:  Sensor 2 Temp 0: Positive 1: Reserved bits 6: Wired Sensor ½ Celsius Indicator 0: “.0” Celsius 1: “.5” Celsius bits 5-0: Built-in Sensor value in Celsius 0-40: Value (refer to appendix 1 for C / F conversion) 41-63: Reserved (out of range) |
| Sensor 2 RH Value | Byte 7 | 0: Reserved 1-99: %RH 100-255: Reserved |


## 5.4  Written Outdoor Temperature Value


The Outdoor Temp Value Attribute allows the Home Automation System to write an outdoor temperature value to the Thermostat.  If the Thermostat has not received an update to the outdoor value in 10 minutes it will assume the current value is no longer valid.



**Sensors**

| Written Outdoor Temperature Value | Written value for the Outdoor Temp Sensor (available for home automation configured thermostats only) | COS Supported: Yes |
| --- | --- | --- |
| WiFi Thermostat Protocol Permissions: Read/Write | Debug Permissions: Read/Write |  |
| COS Caused By: The Outdoor Temp Sensor status changes to Timed Out. |  |  |
| Outdoor Sensor Status | Byte 0 | 0: No Error1-3: Reserved 4: Timed Out 5-255: Reserved Note: This byte is Read/COS only.  Writes to this attribute should use 0 for this byte.  Writing 0 will not overwrite the actual status.  If Outdoor Sensor, Variable 15, is set to Automation System the default status value will be timed out, otherwise it will be set to not installed. |
| Outdoor Sensor | Byte 1 | bits 7 Outdoor Sensor Sign 0: Positive 1: Negative bits 6 Outdoor Sensor ½ Celsius Indicator 0: Positive 1: Negative bits 5-0: Outdoor Sensor Value 0-55: Value (refer to appendix 1 for C / F conversion) 56-63: : Reserved (out of range) Notes: Writes to this byte will not generate a COS message. For negative sensor values the value is limited to 40. |
