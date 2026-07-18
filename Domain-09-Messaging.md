# Functional Domain: Messaging (0x09)

> **Source:** Aprilaire WiFi Thermostat for Home Automation — Programmer’s Guide **V1.00**  
> Complete guide text, tables, and diagram text (converted from the official document; not summarized).  
> Project: [scrypted-aprilaire](https://github.com/nberardi/scrypted-aprilaire)


## 9.1  Permanent Messages


The Permanent Message Attribute is used to write up to 4 permanent messages to the Message Center.  The values will be written as Hex values of ASCII characters.  There are a total of 31 characters (16 top row and 15 bottom row) in the message center, blank spaces count as characters.  The characters are limited to alphanumeric characters upper case only.  In addition to the characters for display an additional Null will be sent to signal the end of each line.  Writing 2 Null characters will delete the message.  The total number of bytes will be the characters to be displayed plus the 2 Nulls.


The thermostat will cycle the permanent messages through the Message Center.  Any Null messages will be skipped.


Note:  1.  Use Read Request Data to select a permanent Message number to read. Only one message can be read at a time. See section H. Action Syntax Details: Read request, for details.



**Messaging**

| Permanent Messages | Permanent Messages 1-4. | COS Supported: No |
| --- | --- | --- |
| WiFi Thermostat Protocol Permissions: Read/Write |  |  |
| Message Number | Byte 0 | 0: Permanent Message 1 1: Permanent Message 2 2: Permanent Message 3 3: Permanent Message 4 4-255: Reserved |
| Char1-16+Null | Dependent on size | HEX Values for Character or Null to terminate the line. |
| Char1-15+Null | Dependent on size | HEX Values for Character or Null to terminate the line. |


## 9.2  Temporary Message


The Temporary Message Attribute is used to write a temporary message to the Message Center.  The values will be written as Hex values of ASCII characters.  There are a total of 31 characters (16 top row and 15 bottom row) in the message center, blank spaces count as characters.  The characters are limited to alphanumeric characters upper case only.  In addition to the characters for display an additional Null will be sent to signal the end of each line.  Writing 2 Null characters will delete the message.  The total number of bytes will be the characters to be displayed plus two Nulls.


The temporary message will suspend the display of the permanent messages until the 2 Null only message is used to clear the temporary message.



**Messaging**

| Temporary Messages | Temporary message to display in the Message Center. | COS Supported: No |
| --- | --- | --- |
| WiFi Thermostat Protocol Permissions: Read/Write |  |  |
| Char1-16+Null | Dependent on size | HEX Values for Character or Null to terminate the line. |
| Char1-15+Null | Dependent on size | HEX Values for Character or Null to terminate the line. |
