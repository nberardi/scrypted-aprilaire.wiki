# Functional Domain: Scheduling (0x03)

> **Source:** Aprilaire WiFi Thermostat for Home Automation — Programmer’s Guide **V1.00**  
> Complete guide text and tables (converted from the official document; not summarized).  
> Project: [scrypted-aprilaire](https://github.com/nberardi/scrypted-aprilaire)


## 3.1  Schedule Settings


The Schedule Settings Attribute is used to enable or disable the thermostat programmed schedule.   When the Program is enabled it will run the schedule based on the program settings and the thermostat’s date and time.  If the program is disabled while the schedule is running the thermostat will maintain the current setpoints until they are adjusted either over the protocol or at the thermostat.



**Scheduling**

| Schedule Settings | Enables/Disables and selects the program schedule type | COS Supported: Yes |
| --- | --- | --- |
| WiFi Thermostat Protocol Permissions: Read/Write |  |  |
| SV41.Type | Byte0 | 0: Programmable 1: Non-Programmable 2-255: Reserved |


## 3.2  Away Settings



**Scheduling**

| Away Settings | COS Supported: Yes |  |
| --- | --- | --- |
| WiFi Thermostat Protocol Permissions: Read/Write |  |  |
| Away(button) Fan Mode | Byte 0 | 0: Reserved 1: On 2: Auto 3: Circ 4-255: Reserved |
| Away(button) Heat Setpoint | Byte 1 | 0: 60F or 15.5C 1: 61F or 16C 2: 62F or 16.5C 3: 63F or 17C 4: 64F or 17.5C 5: 65F or 18.5C 6-255: Reserved |
| Away(button) Cool Setpoint | Byte 2 | 0: 80F or 26.5C 1: 81F or 27C 2: 82F or 27.5C 3: 83F or 28.5C 4: 84F or 29C 5: 85F or 29.5C 6-255: Reserved |


## 3.3  Schedule Day


The Schedule day Attribute is used to determine the fan and setpoint settings for each event.


Notes:

- The Thermostat will accept and update heat and cool setpoints even if the mode is off or set to a mode where the setpoint would not be used.  For example if the mode is set to heat the cool setpoint can still be written to and the new setpoint will be used when the thermostat is set to cool or auto.
- If the thermostat is set to auto and the setpoints create a deadband violation the write will be rejected with a Nack indicating that the values are out of range.
- Event occur in order by their start time, not event name.
- Use Read Request Data to select a day to read. Only one day can be read at a time. See section H. Action Syntax Details: Read request, for details.


**Scheduling**

| Schedule Day | Used to program an individual schedule for each day of the week. | COS Supported: Yes |
| --- | --- | --- |
| WiFi Thermostat Protocol Permissions: Read/Write |  |  |
| Day | Byte 0 | 0: Sunday 1: Monday 2: Tuesday 3: Wednesday 4: Thursday 5: Friday 6: Saturday 7: Week days (value is not valid during a read request) 8: Weekend days (value is not valid during a read request) 9: All Days (7) (value is not valid during a read request) 10-255: Reserved |
| Wake Start Minute | Byte 1 | 0 – 59: Minute 60-255: Reserved |
| Wake Start Hour | Byte 2 | 0-23: Hour 24-255: Reserved |
| Wake Fan | Byte 3 | 0: Reserved            1: On 2: Auto 3: Circ 4-255: Reserved |
| Wake Heat Setpoint | Byte 4 | bits 7: Heat Setpoint Sign 0: Positive 1: Negative bits 6: Heat Setpoint ½ Celsius Indicator 0: “.0” Celsius 1: “.5” Celsius bits 5-0: Heat Setpoint in Celsius (refer to appendix on for C / F conversion) 0-3: Reserved (out of range) 4-32: Heat Setpoint 32-63: Reserved (out of range) |
| Wake Cool Setpoint | Byte 5 | bits 7: Cool Setpoint Sign 0: Positive 1: Negative bits 6: Cool Setpoint ½ Celsius Indicator 0: “.0” Celsius 1: “.5” Celsius bits 5-0: Cool Setpoint in Celsius (refer to appendix on for C / F conversion) 0-9: Reserved (out of range) 10-37: Cool Setpoint 38-63: Reserved (out of range) |
| Leave Start Minute | Byte 6 | 0 – 59: Minute           60-255: Reserved |
| Leave Start Hour | Byte 7 | 0-23: Hour 24-255: Reserved |
| Leave Fan | Byte 8 | 0: Reserved            1: On 2: Auto 3: Circ 4-255: Reserved |
| Leave Heat Setpoint | Byte 9 | bits 7: Heat Setpoint Sign 0: Positive 1: Negative bits 6: Heat Setpoint ½ Celsius Indicator 0: “.0” Celsius 1: “.5” Celsius bits 5-0: Heat Setpoint in Celsius (refer to appendix on for C / F conversion) 0-3: Reserved (out of range) 4-32: Heat Setpoint 32-63: Reserved (out of range) |
| Leave Cool Setpoint | Byte 10 | bits 7: Cool Setpoint Sign 0: Positive 1: Negative bits 6: Cool Setpoint ½ Celsius Indicator 0: “.0” Celsius 1: “.5” Celsius bits 5-0: Cool Setpoint in Celsius (refer to appendix on for C / F conversion) 0-9: Reserved (out of range) 10-37: Cool Setpoint 38-63: Reserved (out of range) |
| Return Start Minute | Byte 11 | 0 – 59: Minute           60-255: Reserved |
| Return Start Hour | Byte 12 | 0-23: Hour 24-255: Reserved |
| Return Fan | Byte 13 | 0: Reserved            1: On 2: Auto 3: Circ 4-255: Reserved |
| Return Heat Setpoint | Byte 14 | bits 7: Heat Setpoint Sign 0: Positive 1: Negative bits 6: Heat Setpoint ½ Celsius Indicator 0: “.0” Celsius 1: “.5” Celsius bits 5-0: Heat Setpoint in Celsius (refer to appendix on for C / F conversion) 0-3: Reserved (out of range) 4-32: Heat Setpoint 32-63: Reserved (out of range) |
| Return Cool Setpoint | Byte 15 | bits 7: Cool Setpoint Sign 0: Positive 1: Negative bits 6: Cool Setpoint ½ Celsius Indicator 0: “.0” Celsius 1: “.5” Celsius bits 5-0: Cool Setpoint in Celsius (refer to appendix on for C / F conversion) 0-9: Reserved (out of range) 10-37: Cool Setpoint 38-63: Reserved (out of range) |
| Sleep Start Minute | Byte 16 | 0 – 59: Minute           60-255: Reserved |
| Sleep Start Hour | Byte 17 | 0-23: Hour 24-255: Reserved |
| Sleep Fan | Byte 18 | 0: Reserved            1: On 2: Auto 3: Circ 4-255: Reserved |
| Sleep Heat Setpoint | Byte 19 | bits 7: Heat Setpoint Sign 0: Positive 1: Negative bits 6: Heat Setpoint ½ Celsius Indicator 0: “.0” Celsius 1: “.5” Celsius bits 5-0: Heat Setpoint in Celsius (refer to appendix on for C / F conversion) 0-3: Reserved (out of range) 4-32: Heat Setpoint 32-63: Reserved (out of range) |
| Sleep Cool Setpoint | Byte 20 | bits 7: Cool Setpoint Sign 0: Positive 1: Negative bits 6: Cool Setpoint ½ Celsius Indicator 0: “.0” Celsius 1: “.5” Celsius bits 5-0: Cool Setpoint in Celsius (refer to appendix on for C / F conversion) 0-9: Reserved (out of range) 10-37: Cool Setpoint 38-63: Reserved (out of range) |


## 3.4  Schedule Hold


The Schedule Hold Attribute is used to set the hold type, fan mode, setpoints and in the case of temporary hold the hold end time.    To disable the active hold a value of disabled can be written to the hold type/state field with all other fields set to Null.  For COS and read if Hold is set to disabled the packet will contain a hold type/status value of disabled with all other fields set to Null.  If Hold is set to any value other than off all applicable fields should be populated.


Notes:

- If the setpoints create a deadband violation the write will be rejected with a Nack indicating that the values are out of range.
- The packet will be NACK'd if the DEH setpoint is written and Dehumidification is not installed or set as AC with no dehumidification in vacation


**Scheduling**

| Schedule Hold | Used to create, modify or cancel Temporary, Permanent, Away, and Vacation holds. | COS Supported: Yes |
| --- | --- | --- |
| WiFi Thermostat Protocol Permissions: Read/Write |  |  |
| COS Caused By: COS Caused By: A schedule hold time expires at the thermostat. A Timed Lockout expires, canceling a schedule hold, at the thermostat A user creates, modifies, or cancels a schedule hold at the thermostat. The Incremental Setpoint attribute is used to create, modify, or cancel a schedule hold over the protocol. The Thermostat Setpoint & Mode attribute is used to create, modify, or cancel a schedule hold over the protocol. The Lockout settings are changed, cancelling a schedule hold, over the protocol or at the thermostat. |  |  |
| Hold | Byte 0 | 0: Disabled 1: Temporary 2:  Permanent 3: Away 4: Vacation 5-255: Reserved Note: In the  case of Away mode the setpoints and fan are already set |
| Fan | Byte 1 | 0: Reserved 1: On 2: Auto 3: Circ 4-255: Reserved |
| Heat Setpoint | Byte 2 | bits 7: Heat Setpoint Sign 0: Positive 1: Negative bits 6: Heat Setpoint ½ Celsius Indicator 0: “.0” Celsius 1: “.5” Celsius bits 5-0: Heat Setpoint in Celsius (refer to appendix 1 for C / F conversion) 0: Reserved 1-3: Reserved (out of range) 4-32: Heat Setpoint 32-63: Reserved (out of range) |
| Cool Setpoint | Byte 3 | bits 7: Cool Setpoint Sign 0: Positive 1: Negative bits 6: Cool Setpoint ½ Celsius Indicator 0: “.0” Celsius 1: “.5” Celsius bits 5-0: Cool Setpoint in Celsius (refer to appendix 1 for C / F conversion) 0: Reserved 1-9: Reserved (out of range) 10-37: Cool Setpoint 38-63: Reserved (out of range) |
| DEH Vacation | Byte 4 | 0: Off  1-49: Reserved 50-70: %RH setpoint 71-255: Reserved |
| End Minute | Byte 5 | 0-59: Minute 60-255: Reserved |
| End Hour | Byte 6 | 0-23: Hour 24-255: Reserved |
| End Date | Byte 7 | 0: Reserved 1-31: date 32-255: Reserved |
| End Month | Byte 8 | 0: Reserved 1-12: month 13-255: Reserved |
| End Year | Byte 9 | 0-99: Year 100-255: Reserved Note: This value is added to 2000 to determine the year.  A value of 0 is assumed to be 2000. |


## 3.5  Heat Blast TM



**Scheduling**

| Heat Blast | COS Supported: Yes |  |
| --- | --- | --- |
| WiFi Thermostat Protocol Permissions: Read/Write |  |  |
| COS Caused By: A Heat Blast  is started A Heat Blast is ended |  |  |
| Heat BlastTM | Byte 0 | 0: OFF 1: ON 2-255: Reserved Note: Heat Blast cannot be activated if the room temperature is over 85F, an out of range NACK will be returned. |
