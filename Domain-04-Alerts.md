# Functional Domain: Alerts (0x04)

> **Source:** Aprilaire WiFi Thermostat for Home Automation — Programmer’s Guide **V1.00**  
> Complete guide text and tables (converted from the official document; not summarized).  
> Project: [scrypted-aprilaire](https://github.com/nberardi/scrypted-aprilaire)


## 4.1  Service Reminders Status


The Service Reminders Status Attribute is used to indicate active service reminders and to clear them.  The Air Filter, Water Panel and Dehumidifier service reminders only apply if the corresponding equipment is installed.



**Alerts**

| Service Reminders Status | HVAC, Humidifier Water Panel, Dehumidifier, and Air Filter Service Reminders Status, Fresh Air. | COS Supported: Yes |
| --- | --- | --- |
| WiFi Thermostat Protocol Permissions: Read/Write Note: Writing CLEAR can be used to clear active reminders, writing SET cannot be used to set a reminder to active so it will have no effect.  SET should be written to any reminder that should NOT be cleared. |  |  |
| COS Caused By: A Service Reminder becomes active. A Service Reminder is cleared by the Installer at the Thermostat. An active reminder becomes inactive because the corresponding IAQ feature is uninstalled. |  |  |
| HVAC (except 8810) | Byte 0 | 0: Clear (Writing this value will clear this service reminder if it is active) 1: Set (Writing this value will have no effect and will be treated as a Null) 2-255: Reserved |
| Air Filter | Byte 1 | 0: Clear (Writing this value will clear this service reminder if it is active) 1: Set (Writing this value will have no effect and will be treated as a Null) 2-255: Reserved |
| Water Panel | Byte 2 | 0: Clear (Writing this value will clear this service reminder if it is active) 1: Set (Writing this value will have no effect and will be treated as a Null) 2-255: Reserved |
| Dehumidifier (except 8810) | Byte 3 | 0: Clear (Writing this value will clear this service reminder if it is active) 1: Set (Writing this value will have no effect and will be treated as a Null) 2-255: Reserved |
| Fresh Air | Byte 4 | 0: Clear (Writing this value will clear this service reminder if it is active) 1: Set (Writing this value will have no effect and will be treated as a Null) 2-255: Reserved |
| HVAC time till service (except 8810) | Byte 5 | 0 – 100: percent complete 101-255: Reserved |
| Air Filter time till service | Byte 6 | 0 – 100: percent complete 101-255: Reserved |
| Water Panel time till service | Byte 7 | 0 – 100: percent complete 101-255: Reserved |
| Dehumidifier time till service (except 8810) | Byte 8 | 0 – 100: percent complete 101-255: Reserved |
| Fresh Air time till service | Byte 9 | 0 – 100: percent complete 101-255: Reserved |


## 4.2  Alerts Status



**Alerts**

| Alerts Status | Thermostat Alerts | COS Supported: Yes |
| --- | --- | --- |
| WiFi Thermostat Protocol Permissions: Read |  |  |
| COS Caused By: Any alert or error below when it becomes active Any alert or error below when it becomes inactive |  |  |
| Indoor Temperature | Byte 0 | 0: No Alert 1: High 2: Low 3-255 Reserved |
| Indoor RH (except 8810) | Byte 1 | 0: No Alert 1: High 2: Low 3-255 Reserved |
| Reserved | Byte 2 |  |
| Reserved | Byte 3 |  |
| Service Reminders Alert | Byte 4 | 0: No Alert 1: Alert 2-255 Reserved |
| Heat Pump Fault Alert | Byte 5 | 0: No Alert 1: Alert 2-255 Reserved |
| Built in Sensor Fault Alert | Byte 6 | 0: No Alert 1: Alert 2-255 Reserved |
| Remote Sensor Fault Alert (except 8810) | Byte 7 | 0: No Alert 1: Alert 2-255 Reserved |
| RH Sensor Fault Alert (except 8810) | Byte 8 | 0: No Alert 1: Alert 2-255 Reserved |
| OS Fault Alert | Byte 9 | 0: No Alert 1: Alert 2-255 Reserved |
| 3 Wire Communication Fault Alert (except 8810,8820) | Byte 10 | 0: No Alert 1: Alert 2-255 Reserved |
| 8056 Wireless outdoor sensor (except 8810,8820) | Byte 11 | 0: No Alert 1: ECM Module Error 2: Wireless Sensor Error 3: Low Battery 4-255 Reserved |
| Update Complete | Byte 12 | 0: No Alert 1: Alert 2-255 Reserved |


## 4.3  Alerts Settings



**Alerts**

| Alerts Settings | Alerts Settings (the user sets values and subscriptions on app or 8840) | COS Supported: Yes (8840 only) |
| --- | --- | --- |
| WiFi Thermostat Protocol Permissions: Read/Write |  |  |
| COS Caused By: When any of the below settings are saved to EEprom |  |  |
| High Indoor Temperature Limit | Byte 0 | 0: Disabled 1: Enabled 2-255 Reserved Note: This setting controls email and alert messages |
| High Indoor Temperature Limit Setting | Byte 1 | 0: 70F or 21C 1: 71F or 21.5C 2: 72F or 22C 3: 73F or 22.5C 4: 74F or 23C 5: 75F or 23.5C 6: 76F or 24C 7: 77F or 24.5C 8: 78F or 25C 9: 79F or 25.5C 10:80F or 26C 11:81F or 26.5C 12:82F or 27C 13:83F or 27.5C 14:84F or 28C 15:85F or 28.5C 16:86F or 29C 17:87F or 29.5C 18:88F or 30C 19:89F or 30.5C 20:90F or 31C 21:91F or 31.5C 22:92F or 32C 23:93F or 32.5C 24:94F or 33C 25:95F or 33.5C 26:96F or 34C 27:97F or 34.5C 28:98F or 35C 29:99F or 35.5C 30:100F or 36C 31:101F or 36.5C 32:102F or 37C 33-255: Reserved Note: This setting controls email and alert messages |
| Low Indoor Temperature Limit | Byte 2 | 0: Disabled 1: Enabled 2-255 Reserved Note: This setting controls email and alert messages |
| Low Indoor Temperature Limit Setting | Byte 3 | 0: 32F or 0C 1: 33F or 0.5C 2: 34F or 1C 3: 35F or 1.5C 4: 36F or 2C 5: 37F or 2.5C 6: 38F or 3C 7: 39F or 3.5C 8: 40F or 4C 9: 41F or 4.5C 10: 42F or 5C 11: 43F or 5.5C 12: 44F or 6C 13: 45F or 6.5C 14: 46F or 7F 15: 47F or 7.5F 16: 48F or 8C 17: 49F or 8.5C 18: 50F or 9C 19: 51F or 9.5C 20: 52F or 10C 21: 53F or 10.5C 22: 54F or 11C 23: 55F or 11.5C 24: 56F or 12C 25: 57F or 12.5C 26: 58F or 13C 27: 59F or 13.5C 28: 60F or 14C 29: 61F or 14.5C 30: 62F or 15C 31: 63F or 15.5C 32: 64F or 16C 33: 65F or 16.5C 34: 66F or 17F 35: 67F or 17.5F 36: 68F or 18C 37: 69F or 18.5C 38: 70F or 19C 39: 71F or 19.5C 40: 72F or 20C 41: 73F or 20.5C 42: 74F or 21C 43-255: Reserved Note: This setting controls email and alert messages |
| High Indoor RH Limit (except 8810) | Byte 4 | 0: Disabled 1: Enabled 2-255 Reserved Note: This setting controls email and alert messages |
| High Indoor RH Limit Setting (except 8810) | Byte 5 | 0-49: Reserved 50-90: %RH Set point 91-255: Reserved Note: This setting controls email and alert messages |
| Low Indoor RH Limit (except 8810) | Byte 6 | 0: Disabled 1: Enabled 2-255 Reserved Note: This setting controls email and alert messages |
| Low Indoor RH Limit Setting (except 8810) | Byte 7 | 0-9: Reserved 10-50: %RH Set Point 51-255: Reserved Note: This setting controls email and alert messages |
| Reserved | Byte 8-20 |  |
