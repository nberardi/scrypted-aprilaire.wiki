# A.  Introduction

> **Source:** Aprilaire WiFi Thermostat for Home Automation — Programmer’s Guide **V1.00**  
> Complete guide text, tables, and diagram text (converted from the official document; not summarized).  
> Project: [scrypted-aprilaire](https://github.com/nberardi/scrypted-aprilaire)



This guide has been assembled to help explain the Aprilaire WiFi thermostat protocol to home automation software engineers.  This guide defines the protocol, the data content of the communications, and explanations of specific functions of the thermostats and HVAC/ IAQ equipment needed to implement remote access.


Model information:


8810 Universal, Multistage, Programmable WiFi Thermostat with Event-Based™ Air Cleaning


8820 Universal, Multistage, Programmable WiFi Touchscreen Thermostat with Event-Based™ Air Cleaning and Humidity or Ventilation Control, includes Outdoor Temperature Sensor, compatible with Support Modules


8830 Universal, Multistage, Programmable WiFi Touchscreen 2-Piece Thermostat with Event-Based™ Air Cleaning, Humidity, Dehumidification and Ventilation Control, includes Outdoor Temperature Sensor, compatible with Support Modules and Wireless Outdoor Temperature Sensor


8840 Universal 7” Color Touchscreen 2-Piece WiFi Thermostat with Event-Based™ Air Cleaning, Humidity, Dehumidification and Ventilation Control, includes Outdoor Temperature Sensor, compatible with Support Modules and Wireless Outdoor Temperature Sensor


8081 Support Module, Remote Temperature Sensor


8082 Support Module, Remote Temperature and Humidity Sensor


See Aprilaire/Partners.com for Thermostat Installer and Owners Manuals


# C.  Application Notes


The data packets of this protocol will remain the same for all thermostat models; 8840, 8830, 8820, and 8810. The individual fields will be ignored depending on the thermostat’s capabilities.


The thermostat will periodically connect to the Aprilaire cloud on a separate port for firmware updates and in the case of the 8840 weather and pollen information.


Time synchronization will come from the automation system.
