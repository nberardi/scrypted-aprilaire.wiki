# I.  Packet Examples

> **Source:** Aprilaire WiFi Thermostat for Home Automation — Programmer’s Guide **V1.00**  
> Complete guide text and tables (converted from the official document; not summarized).  
> Project: [scrypted-aprilaire](https://github.com/nberardi/scrypted-aprilaire)



The following examples are of typical transactions that occur in the application.


Example 1: The Setpoint & Mode attribute is used to change the Fan Mode to On, set the Heat Setpoint to 70F and the Cool Setpoint to 80F.


Example 2: Write a Setpoint above range.  A NAck Out of Range value is returned.


Example 3: Room Temp COS: This would be sent from the thermostat if the room temperature changed from 70F to 71F (and the COS was enabled)


Example 4: Read Request for hold status and its Read Response
