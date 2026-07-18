# I.  Packet Examples

> **Source:** Aprilaire WiFi Thermostat for Home Automation — Programmer’s Guide **V1.00**  
> Complete guide text, tables, and diagram text (converted from the official document; not summarized).  
> Project: [scrypted-aprilaire](https://github.com/nberardi/scrypted-aprilaire)


The following examples are of typical transactions that occur in the application.

```
Packet Example
Protocol Rev.
Sequence
Count
Action
Funct. Domain
Attribute
Data (Mode,Fan,HeatSP,CoolSP)
Reserved
First Rev
None
Bytes in Payload
Write
Control
Setpoint&Mode
Null,ON,70F=21C,80F=26.5C
0x01
0x00
0x00 0x07
0x01
0x02
0x01
0x00 0x01 0x15 0x5A
0xFF
Payload
Packet Example
Protocol Rev.
Sequence
Count
Action
Funct. Domain
Attribute
Data (Mode,Fan,HeatSP,CoolSP)
Reserved
First Rev
None
Bytes in Payload
Write
Control
Setpoint&Mode
Null,ON,70F=21C,80F=26.5C
0x01
0x00
0x00 0x07
0x01
0x02
0x01
0x00 0x01 0x15 0x5A
0xFF
Payload
```


Packet ExampleProtocol Rev.SequenceCountActionFunct. DomainAttributeData (Mode,Fan,HeatSP,CoolSP)ReservedFirst RevNoneBytes in PayloadWriteControlSetpoint&ModeNull,ON,70F=21C,80F=26.5C0x010x000x00 0x070x010x020x010x00 0x01 0x15 0x5A0xFFPayloadPacket ExampleProtocol Rev.SequenceCountActionFunct. DomainAttributeData (Mode,Fan,HeatSP,CoolSP)ReservedFirst RevNoneBytes in PayloadWriteControlSetpoint&ModeNull,ON,70F=21C,80F=26.5C0x010x000x00 0x070x010x020x010x00 0x01 0x15 0x5A0xFFPayload


### Example 1: The Setpoint & Mode attribute is used to change the Fan Mode to On, set the Heat Setpoint to 70F and the Cool Setpoint to 80F.

```
Packet Example:
Set Out of Range Setpoint
Protocol Rev.
Sequence
Count
Action
Funct. Domain
Attribute
Data (Mode,Fan,HeatSP,CoolSP)
Reserved
First Rev
None
Bytes in Payload
Write
Control
Setpoint&Mode
Null,Null,110F=43.5C,Null
0x01
0x00
0x00 0x07
0x01
0x02
0x01
0x00 0x00 0x6B 0x00
0xFF
Payload
Packet Example:
Set Out of Range Setpoint
Protocol Rev.
Sequence
Count
Action
Funct. Domain
Attribute
Data (Mode,Fan,HeatSP,CoolSP)
Reserved
First Rev
None
Bytes in Payload
Write
Control
Setpoint&Mode
Null,Null,110F=43.5C,Null
0x01
0x00
0x00 0x07
0x01
0x02
0x01
0x00 0x00 0x6B 0x00
0xFF
Payload
```


Packet Example: Set Out of Range SetpointProtocol Rev.SequenceCountActionFunct. DomainAttributeData (Mode,Fan,HeatSP,CoolSP)ReservedFirst RevNoneBytes in PayloadWriteControlSetpoint&ModeNull,Null,110F=43.5C,Null0x010x000x00 0x070x010x020x010x00 0x00 0x6B 0x000xFFPayloadPacket Example: Set Out of Range SetpointProtocol Rev.SequenceCountActionFunct. DomainAttributeData (Mode,Fan,HeatSP,CoolSP)ReservedFirst RevNoneBytes in PayloadWriteControlSetpoint&ModeNull,Null,110F=43.5C,Null0x010x000x00 0x070x010x020x010x00 0x00 0x6B 0x000xFFPayload

```
Packet Example: Nack from
Out of Range Setpoint
Protocol Rev.
Sequence
Count
Action
Data ()
Reserved
First Rev
None
Bytes in Payload
Nack
Value out of range
0x01
0x00
0x00 0x02
0x06
0x10
0x??
Payload
Packet Example: Nack from
Out of Range Setpoint
Protocol Rev.
Sequence
Count
Action
Data ()
Reserved
First Rev
None
Bytes in Payload
Nack
Value out of range
0x01
0x00
0x00 0x02
0x06
0x10
0x??
Payload
```


Packet Example: Nack from Out of Range SetpointProtocol Rev.SequenceCountActionData ()ReservedFirst RevNoneBytes in PayloadNackValue out of range0x010x000x00 0x020x060x100x??PayloadPacket Example: Nack from Out of Range SetpointProtocol Rev.SequenceCountActionData ()ReservedFirst RevNoneBytes in PayloadNackValue out of range0x010x000x00 0x020x060x100x??Payload


### Example 2: Write a Setpoint above range.  A NAck Out of Range value is returned.

```
Packet Example:
COS for indoor temperature change to 71F
Protocol Rev.
Sequence
Count
Action
Funct. Domain
Attribute
Data (ITS,ITV,OTS,OTV,IHS,IHV,OHS,OHV)
Reserved
First Rev
None
Bytes in Payload
COS
Sensor Values
Con. Sen. Values
No Error,71F=21.5C,No Error,_,No Error,_,No Error,_
0x01
0x00
0x00 0x0B
0x05
0x05
0x02
0x00 0x55 0x00 0x_ 0x00 0x_ 0x00 0x_
0xFF
Payload
Packet Example:
COS for indoor temperature change to 71F
Protocol Rev.
Sequence
Count
Action
Funct. Domain
Attribute
Data (ITS,ITV,OTS,OTV,IHS,IHV,OHS,OHV)
Reserved
First Rev
None
Bytes in Payload
COS
Sensor Values
Con. Sen. Values
No Error,71F=21.5C,No Error,_,No Error,_,No Error,_
0x01
0x00
0x00 0x0B
0x05
0x05
0x02
0x00 0x55 0x00 0x_ 0x00 0x_ 0x00 0x_
0xFF
Payload
```


Packet Example: COS for indoor temperature change to 71FProtocol Rev.SequenceCountActionFunct. DomainAttributeData (ITS,ITV,OTS,OTV,IHS,IHV,OHS,OHV)ReservedFirst RevNoneBytes in PayloadCOSSensor ValuesCon. Sen. ValuesNo Error,71F=21.5C,No Error,_,No Error,_,No Error,_0x010x000x00 0x0B0x050x050x020x00 0x55 0x00 0x_ 0x00 0x_ 0x00 0x_0xFFPayloadPacket Example: COS for indoor temperature change to 71FProtocol Rev.SequenceCountActionFunct. DomainAttributeData (ITS,ITV,OTS,OTV,IHS,IHV,OHS,OHV)ReservedFirst RevNoneBytes in PayloadCOSSensor ValuesCon. Sen. ValuesNo Error,71F=21.5C,No Error,_,No Error,_,No Error,_0x010x000x00 0x0B0x050x050x020x00 0x55 0x00 0x_ 0x00 0x_ 0x00 0x_0xFFPayload


### Example 3: Room Temp COS: This would be sent from the thermostat if the room temperature changed from 70F to 71F (and the COS was enabled)

```
Packet Example:
Read Response, Hold Status
Protocol Rev.
Sequence
Count
Action
Funct. Domain
Attribute
Data (Hold, F,H,C,D,M,Hr,Mo,Y)
Reserved
First Rev
None
Bytes in Payload
Read Res.
Scheduling
Schedule Hold
Disabled,_,_,_,_,_,_,_,_
0x01
0x00
0x00 0x0?
0x03
0x03
0x04
0x00 0x_ 0x_ 0x_ 0x_ 0x_ 0x_ 0x_ 0x_
0x??
Payload
Packet Example:
Read Response, Hold Status
Protocol Rev.
Sequence
Count
Action
Funct. Domain
Attribute
Data (Hold, F,H,C,D,M,Hr,Mo,Y)
Reserved
First Rev
None
Bytes in Payload
Read Res.
Scheduling
Schedule Hold
Disabled,_,_,_,_,_,_,_,_
0x01
0x00
0x00 0x0?
0x03
0x03
0x04
0x00 0x_ 0x_ 0x_ 0x_ 0x_ 0x_ 0x_ 0x_
0x??
Payload
```


Packet Example: Read Response, Hold StatusProtocol Rev.SequenceCountActionFunct. DomainAttributeData (Hold, F,H,C,D,M,Hr,Mo,Y)ReservedFirst RevNoneBytes in PayloadRead Res.SchedulingSchedule HoldDisabled,_,_,_,_,_,_,_,_0x010x000x00 0x0?0x030x030x040x00 0x_ 0x_ 0x_ 0x_ 0x_ 0x_ 0x_ 0x_0x??PayloadPacket Example: Read Response, Hold StatusProtocol Rev.SequenceCountActionFunct. DomainAttributeData (Hold, F,H,C,D,M,Hr,Mo,Y)ReservedFirst RevNoneBytes in PayloadRead Res.SchedulingSchedule HoldDisabled,_,_,_,_,_,_,_,_0x010x000x00 0x0?0x030x030x040x00 0x_ 0x_ 0x_ 0x_ 0x_ 0x_ 0x_ 0x_0x??Payload


### Example 4: Read Request for hold status and its Read Response

