# F.  Packet Frame

> **Source:** Aprilaire WiFi Thermostat for Home Automation — Programmer’s Guide **V1.00**  
> Complete guide text, tables, and diagram text (converted from the official document; not summarized).  
> Project: [scrypted-aprilaire](https://github.com/nberardi/scrypted-aprilaire)



The Packet Frame consists of the Protocol Revision, Sequence Number, Count, Payload, and a Reserved byte. In the example the protocol revision is 1.  The sequence number is 0, but can be any number from 0-127 for writes from the automation system.  The count is 7 because the size of the payload is 7 bytes, which includes the Action, Functional Domain, Attribute and Data for the corresponding attribute.  The reserved byte should always be a value of 0xFF and always be included in packets sent to thermostat.  The return value of the reserved byte will vary (it is development function).



Packet Example




```
Protocol Rev.
```




```
Sequence
```




Count




Action




Funct. Domain




Attribute




Data (Mode,Fan,HeatSP,CoolSP)




Reserved




First Rev




None




```
Bytes in Payload
```




```
Write
```




Control




Setpoint&Mode




Null,ON,70F=21C,80F=26.5C




```
0x01
```




```
0x00
```




```
0x00 0x07
```




```
0x01
```




```
0x02
```




```
0x01
```




```
0x00 0x01 0x15 0x5A
```




```
0xFF
```




```
Payload
```




Packet Example




```
Protocol Rev.
```




```
Sequence
```




Count




Action




Funct. Domain




Attribute




Data (Mode,Fan,HeatSP,CoolSP)




Reserved




First Rev




None




```
Bytes in Payload
```




```
Write
```




Control




Setpoint&Mode




Null,ON,70F=21C,80F=26.5C




```
0x01
```




```
0x00
```




```
0x00 0x07
```




```
0x01
```




```
0x02
```




```
0x01
```




```
0x00 0x01 0x15 0x5A
```




```
0xFF
```




```
Payload
```



Example 1.


The communication packet frame is the same for both Thermostat and Home Automation System.  The frame has five parts as detailed in the following table.


| Label | Size | Description | Value |
| --- | --- | --- | --- |
| REV | 1 Byte | Protocol revision of the packet | 1-255 |
| SEQ | 1 Byte | Message counter1, 2, 3 | 0-255 |
| CNT | 2 Bytes | Byte count (payload only) 4 | 0-65535 |
| PAYLOAD | 0-65535 Bytes | Frame payload | See Attribute and Command Definition Section |
| RSV. | 1 Byte | 8-Bit CRC5 | 0-255 |


Notes:


1. Messages sent by the Thermostat will use sequence numbers 128 to 255.  Messages sent by the Aprilaire Cloud / Home Automation System will use sequence numbers 0 to 127.


2. The Read Response packets will use the same sequence number as the packet that initiated that response.


3. Retries of a packet will use the same sequence number as the initial packet.


4: CNT value is sent High byte first and then followed by low byte. Eg: Count = 512 (0x200). The packet will be


REV – SEQ – 0x02 – 0x00 – PAYLOAD -- CRC


5: CRC will include the REV, SEQ, CNT, and PAYLOAD.


# G.  Packet Payload


The Packet Payload consists of an action and the supporting attribute information.



Packet Example




```
Protocol Rev.
```




```
Sequence
```




Count




Action




Funct. Domain




Attribute




Data (Mode,Fan,HeatSP,CoolSP)




Reserved




First Rev




None




```
Bytes in Payload
```




```
Write
```




Control




Setpoint&Mode




Null,ON,70F=21C,80F=26.5C




```
0x01
```




```
0x00
```




```
0x00 0x07
```




```
0x01
```




```
0x02
```




```
0x01
```




```
0x00 0x01 0x15 0x5A
```




```
0xFF
```




```
Payload
```




Packet Example




```
Protocol Rev.
```




```
Sequence
```




Count




Action




Funct. Domain




Attribute




Data (Mode,Fan,HeatSP,CoolSP)




Reserved




First Rev




None




```
Bytes in Payload
```




```
Write
```




Control




Setpoint&Mode




Null,ON,70F=21C,80F=26.5C




```
0x01
```




```
0x00
```




```
0x00 0x07
```




```
0x01
```




```
0x02
```




```
0x01
```




```
0x00 0x01 0x15 0x5A
```




```
0xFF
```




```
Payload
```



Example: To set the Fan Mode and Setpoints at the thermostat, we will refer to Section J 2.1 (Thermostat and Mode Settings) attribute. The Write Action has a value of 0x01, the Control Functional Domain is set by a value of 0x02 and the Setpoint & Mode, Attribute is set by the value of 0x01.   We are not setting the HVAC mode, so the first byte is being written with NULL (0x00).  When NULL is written the corresponding value will not be modified by the write.  The Fan is set to ON (0x01).  To generate the setpoints the Fahrenheit values must first be converted to Celsius.  Use the Temperature Conversion Table to convert these temperature values.  In this case the Heat Setpoint 70F and Cool Setpoint 80F will be converted to 21.0C and 26.5C respectively.  21C is represented by 0x15 and 26.5C is represented by 0x5A.



**Heat Setpoint Example from Section 2.1**

| Heat Setpoint | Byte2 | bits 7: Heat Setpoint Sign 0: Positive (Use positive when sending a null value) 1: Negative bits 6: Heat Setpoint ½ Celsius Indicator 0: “.0” Celsius (Use “.0” when sending a null value) 1: “.5” Celsius bits 5-0: Heat Setpoint in Celsius (refer to appendix 1 for C / F conversion) 0: Null 1-3: Reserved 4-32: Heat Setpoint 32-63: Reserved |
| --- | --- | --- |


The Payload consists of up to 4 parts as detailed in the following table.


| Label | Size | Description | Value |
| --- | --- | --- | --- |
| ACTION | 1 Byte | Action Type | 0-6 |
| FUNCTIONAL DOMAIN / STATUS CODE | 1 Byte | Attribute Group | 0-255 |
| ATTRIBUTE | 1 Byte | Attribute Being Affected | 0-255 |
| DATA / NEW ATTRIBUTE STATE | 0-TBD Bytes | Command data | See Attribute and Command Definition Section |
