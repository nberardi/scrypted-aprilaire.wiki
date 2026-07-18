# E.  Transaction types

> **Source:** Aprilaire WiFi Thermostat for Home Automation — Programmer’s Guide **V1.00**  
> Complete guide text, tables, and diagram text (converted from the official document; not summarized).  
> Project: [scrypted-aprilaire](https://github.com/nberardi/scrypted-aprilaire)



COS:   The thermostat can initiate a COS (if enabled) to notify the Automation System of changes at the thermostat.  The COS eliminates the need for the Automation System to poll the thermostat.


Read Request / Response: The Home Automation System can send read requests that will be answered with a read response packet from the Thermostat.


Write: The Home Automation System can send a write to the Thermostat. A NAck is returned if the packet is rejected.
