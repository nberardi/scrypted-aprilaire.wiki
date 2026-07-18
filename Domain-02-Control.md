# Functional Domain: Control (0x02)

> **Source:** Aprilaire WiFi Thermostat for Home Automation — Programmer’s Guide **V1.00**  
> Complete guide text and tables (converted from the official document; not summarized).  
> Project: [scrypted-aprilaire](https://github.com/nberardi/scrypted-aprilaire)


## 2.1  Thermostat Setpoint & Mode Settings


The Thermostat Setpoint & Settings Attribute is used to set the thermostat Mode, Fan, and Setpoints.  The Aprilaire Cloud / Home Automation System may only wish to write certain values in this attribute.  In this case it can send Null for any values it does not wish to alter.


Notes:

- Setting the heat or the cool setpoint while the program is active will result in a Temporary Event Hold.  If a hold is currently active it will merely modify the setpoint for the active hold.
- If the mode set to a mode where the setpoint would not be used, for example if the mode is set to heat, the cool setpoint can still be written.   Writing the cool setpoint while the schedule is active will create a Temporary hold with the same heat setpoint as the current event. If the thermostat is set to Auto and both setpoints are written and the setpoints creates a deadband violation the write will be accepted, the active setpoint will be used, the non-active setpoint will be modified to satisfy the deadband, and a COS will be generated for the modification to the non-active setpoint.  If a write of only one setpoint occurs and the setpoint causes a deadband violation the opposing setpoint, even if it is the active setpoint, will be modified to satisfy the deadband, and a COS will be generated because of the modification of the setpoint.
- If the system mode is Off sending a system mode of Null will cause the setpoint values to be ignored.
- If a system mode of Off is sent the setpoint values are ignored.
- If a thermostat is set to Cool Only or Heat Only operation in the installer variables, It will Nack changes to unused setpoint.


**Control**

| Thermostat Setpoint & Settings | Sets the Thermostat Mode, Fan, and Setpoints | COS Supported: Yes |
| --- | --- | --- |
| WiFi Thermostat Protocol Permissions: Read/Write |  |  |
| COS Caused By: System Mode is changed with the Mode button at the thermostat. Fan Mode is changed with the Fan button at the thermostat. Setpoint is changed using the Setpoint button at the thermostat Setpoint is changed using the Increment Setpoint attribute. Hold is ended at the thermostat using the Hold button. Setpoint or Fan Mode changes because a Hold Ends. Setpoint or Fan Mode changes because of a Next event transition. Program Hold attribute is written over the protocol changing the setpoint or Fan Mode. Timed Lockout expires causing the setpoint or Fan Mode to change. Lockout settings are modified causing the thermostat to revert to the original settings. Setpoint is modified over the protocol causes opposing setpoint to change to satisfy the deadband. Mode changed to auto at the thermostat or over the protocol causing a deadband violation that causes a setpoint to change. Note: The 8810 is not capable of displaying Air Cleaning Permanent Modes, but it can operate in these modes. To synchronize the application display, the 8810 will always update the permanent Air Clean mode and send Air Cleaning COS when the Fan Mode changes. A Fan Mode On will cause a COS for Air Cleaning On. A  Fan Mode Auto will cause a COS for Air Cleaning Off. A  Fan Mode Circ will cause a COS for Air Cleaning Automatic. |  |  |
| Mode | Byte0 | 0: Null 1: Off 2: Heat 3: Cool 4: Emergency Heat 5: Auto 6-255: Reserved |
| Fan | Byte1 | 0: Null 1: On 2: Auto 3: Circ 4-255: Reserved |
| Heat Setpoint | Byte2 | bits 7: Heat Setpoint Sign 0: Positive (Use positive when sending a null value) 1: Negative bits 6: Heat Setpoint ½ Celsius Indicator 0: “.0” Celsius (Use “.0” when sending a null value) 1: “.5” Celsius bits 5-0: Heat Setpoint in Celsius (refer to appendix 1 for C / F conversion) 0: Null 1-3: Reserved (out of range) 4-32: Heat Setpoint 32-63: Reserved (out of range) |
| Cool Setpoint | Byte3 | bits 7: Cool Setpoint Sign 0: Positive (Use positive when sending a null value) 1: Negative bits 6: Cool Setpoint ½ Celsius Indicator 0: “.0” Celsius (Use “.0” when sending a null value) 1: “.5” Celsius bits 5-0: Cool Setpoint in Celsius (refer to appendix 1 for C / F conversion) 0: Null 1-9: Reserved (out of range) 10-37: Cool Setpoint 38-63: Reserved (out of range) |


## 2.2  Increment Setpoint


The Temperature Increment Setpoint Attribute is used by the protocol to increment or decrement the setpoint.  When the thermostat receives this command it will treat it the same as a button press at the thermostat (except these adjustments are not restricted by Lockouts). If System Mode is Off, and a write to either Increment/Decrement the Heat and/or Cool Setpoint is performed, it will generate a NACK.


For humidity deadband violations:

- If humidifier and dehumidifier are both changed and the new setpoints violate RH deadband, a NACK will be generated
- If only humidifier is changed and the new setpoints violate RH deadband, the dehumidifier will be adjusted to maintain deadband.
- If only dehumidifier is changed and the new setpoints violate RH deadband, the humidifier will be adjusted to maintain deadband)
- If a thermostat is set to Cool Only or Heat Only operation in the installer variables, It will Nack changes to unused setpoint.


**Control**

| Increment Setpoint | Used to increase or decrease the setpoint over the protocol. | COS Supported: No |
| --- | --- | --- |
| WiFi Thermostat Protocol Permissions: Write |  |  |
| Heat setpoint | Byte 0 | 0: Decrement 1: Increment 2: Null 3-255: Reserved |
| Cool setpoint | Byte 1 | 0: Decrement 1: Increment 2: Null 3-255: Reserved |
| Humidifier setpoint | Byte 2 | 0: Decrement 1: Increment 2: Null 3-255: Reserved |
| Dehumidifier setpoint | Byte 3 | 0: Decrement 1: Increment 2: Null 3-255: Reserved |


## 2.3  Dehumidification Setpoint


The Dehumidification Setpoint Attribute is used to set the Dehumidification Setpoint.  If Dehumidification is not installed or the value is out of range the Thermostat will respond to a write with a NACK.



**Control**

| Dehumidification Setpoint (except 8810) | Dehumidification Control Setpoint. | COS Supported: Yes |
| --- | --- | --- |
| WiFi Thermostat Protocol Permissions: Read/Write |  |  |
| COS Caused By: User changes the setpoint at the thermostat. Setpoint is changed using the Increment Setpoint attribute. Humidifier Setpoint Change causes deadband violation and a change to Dehumidification setpoint. |  |  |
| Dehumidification Setpoint | Byte 0 | 0: Off 1-39: Reserved 40-90: %RH Set Point 91-255: Reserved |


## 2.4  Humidification Setpoint


The Humidity Setpoint Attribute is used to set the Humidifier Control Setpoint.  If Humidification is not installed or a written value is out of range the Thermostat will respond with a NACK.


Note: The range is different based on the Setting of humidification mode to manual or auto.



**Control**

| Humidification Setpoint (except 8810) | Humidifier Control Setpoint | COS Supported: Yes |
| --- | --- | --- |
| WiFi Thermostat Protocol Permissions: Read/Write |  |  |
| COS Caused By: User changes the setpoint at the thermostat. Setpoint is changed using the Increment Setpoint attribute. Dehumidifier Setpoint change causes a deadband violation and a change to Humidification setpoint. ODT is uninstalled so humidification mode changes from Auto to Manual mode causing a change to the setpoint. |  |  |
| Humidifier Setpoint | Byte 0 | 0: Off 1-7: Auto Mode Setpoint 8-9: Reserved 10-50: %RH Setpoint (Manual mode) 51-255: Reserved |


## 2.5  Fresh Air Setting


The Fresh Air Setting Attribute is used to control the Fresh Air ventilation setting.  If Fresh Air is not installed or a written value is out of range the Thermostat will respond with a NACK.  A Mode is persistent, an Event is temporary. When an Event ends the last Mode will resume.



**Control**

| Fresh Air Setting (except 8810) | Fresh Air Control | COS Supported: Yes |
| --- | --- | --- |
| WiFi Thermostat Protocol Permissions: Read/Write |  |  |
| COS Caused By: User changes the Fresh Air Setting at the thermostat. A 3hour Event expires and control transitions to a persistent mode. A 24hour Event expires and control transitions to a persistent mode. |  |  |
| Mode | Byte 0 | 0: Off 1: Automatic 2-255: Reserved |
| Event | Byte 1 | 0:Off/ Inactive 1: Reserved 2: 3 Hour Event 3: 24 Hour Event 4-255: Reserved |


## 2.6  Air Cleaning Settings


The Air Cleaning Setting Attribute is used to control the Air Cleaning setting.  If Air Cleaning is not installed or a written value is out of range the Thermostat will respond with a NACK.  A Mode is persistent, an Event is temporary. When an Event ends the last Mode will resume.



**Control**

| Air Cleaning Setting | Air Cleaning Control | COS Supported: Yes |
| --- | --- | --- |
| WiFi Thermostat Protocol Permissions: Read/Write |  |  |
| COS Caused By: User changes Air Cleaning Setting at the thermostat. A 3hour Event expires and control transitions to a persistent mode. A 24hour Event expires and control transitions to a persistent mode. Any Fan Mode changes, because you are updating the permanent mode  (8810 only) Note: The 8810 is not capable of displaying Air Cleaning Permanent Modes, but it can operate in these modes. To synchronize the application display, the 8810 will always update the permanent Air Clean mode and send Air Cleaning COS when the Fan Mode changes. A Fan Mode On will cause a COS for Air Cleaning On. A  Fan Mode Auto will cause a COS for Air Cleaning Off. A  Fan Mode Circ will cause a COS for Air Cleaning Automatic. |  |  |
| Mode | Byte 0 | 0: Off 1: Constant Clean 2: Automatic 3-255: Reserved |
| Event | Byte 1 | 0: Off/Inactive 1: Reserved 2: Reserved 3: Event Clean (3Hr) 4: Allergies (24Hr) 5-255: Reserved |


## 2.7  Thermostat/IAQ Available


The Thermostat/IAQ Available Attribute is a read only attribute used by the Home Automation System to determine what Thermostat/IAQ settings are available.



**Control**

| Thermostat/IAQ Available | Used to by the Home Automation System to determine what Thermostat/IAQ Equipment is available | COS Supported: Yes |
| --- | --- | --- |
| WiFi Thermostat Protocol Permissions: Read |  |  |
| Thermostat Modes | Byte 0 | 0: Reserved 1: Heat 2: Cool 3: Heat and Cool 4: Heat, EmHeat and Cool 5: Heat, Cool, and Auto 6: Heat, EmHeat, Cool and Auto 7-255: Reserved |
| Air Cleaning | Byte 1 | 0: No 1: Yes 2-255: Reserved |
| Fresh Air Ventilation (except 8810) | Byte 2 | 0: No 1: Yes 2-255: Reserved |
| Dehumidification (except 8810) | Byte 3 | 0: No 1: Yes 2-255: Reserved |
| Humidification (except 8810) | Byte 4 | 0: None 1: Auto 2: Manual 3-255: Reserved |
