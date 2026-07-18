# H.  Payload Actions

> **Source:** Aprilaire WiFi Thermostat for Home Automation — Programmer’s Guide **V1.00**  
> Complete guide text and tables (converted from the official document; not summarized).  
> Project: [scrypted-aprilaire](https://github.com/nberardi/scrypted-aprilaire)



The payload has five possible actions. Each action will have one to three sections that contain the details for the action.   This chart shows the payload structure for each action:


## 1.  Write


All of the values must be able to be successfully written for any to be applied at all or a NAck will be sent back.  Writing the same variable more than once may not give the same result as if it were written once.


## 2.  Read Request


A successful read action will generate a Read Response Action.  An unsuccessful read action will generate a NAck with a suitable status code in response.  Reading an attribute will never cause a change of state on the receiver.


Note: The following attributes require Read Request Data to specify details of the Read Request.


| Attribute Read Request | Read Request Data 1 byte | Description |
| --- | --- | --- |
| Permanent Messages | 0x00 | Permanent Message 1 |
| Permanent Messages | 0x01 | Permanent Message 2 |
| Permanent Messages | 0x02 | Permanent Message 3 |
| Permanent Messages | 0x03 | Permanent Message 4 |
| Schedule Day | 0x00 | Schedule Day Sunday |
| Schedule Day | 0x01 | Schedule Day Monday |
| Schedule Day | 0x02 | Schedule Day Tuesday |
| Schedule Day | 0x03 | Schedule Day Wednesday |
| Schedule Day | 0x04 | Schedule Day Thursday |
| Schedule Day | 0x05 | Schedule Day Friday |
| Schedule Day | 0x06 | Schedule Day Saturday |
| Support Module | 0x00 | Support Module 1 |
| Support Module | 0x01 | Support Module 2 |
| Support Module | 0x02 | Support Module 3 |
| Support Module | 0x03 | Support Module 4 |


## 3.  Read Response


A Read Response action is only sent in response to a successful Read Request action. Read Requests that cannot be successfully carried out are replied to with a NAck Action with a suitable status code


## 4.  COS


A Change of state action is sent whenever a subscribe function group/attribute state is detected that complies with the subscription configuration for that attribute.  Note:  COS Actions are asynchronous events, a COS transaction may happen in parallel with a Write, Read request action happening in the other direction.


## 5.  NACK


A NAck is sent in response to any unhandled, corrupt, or un-parse-able action received with a suitable status code indicating the error. A NAck action will contain one of the following status codes.  Note: Status Codes are one byte, with the exception of the Extended Status Code 0xFF, which may be one or more bytes (TBD, see below).  The status code may be followed by relevant status code data, dependent on the meaning/context of the status code.


| Status Code | Description | Data | Action in Case of NACK |
| --- | --- | --- | --- |
| Generic |  |  |  |
| 0x00 | Reserved |  |  |
| 0x01 | Generic Error – details not specified.  Send this error when no other error status applies. | none | Retry 2 additional times with 0.5 to 1 second delay between retries and then clear the transaction from the queue. |
| 0x02 | Reserved |  |  |
| 0x03 | Buffer Full or Device Busy – try again | none | Retry 2 additional times with 0.5 to 1 second delay between retries and then clear the transaction from the queue. |
| 0x04 | Unsupported protocol revision | none | Clear the transaction from the queue. |
| 0x05 | Unknown Action | none | Clear the transaction from the queue. |
| 0x06 | Unknown Functional Domain | none | Clear the transaction from the queue. |
| 0x07 | Unknown Attribute | none | Clear the transaction from the queue. |
| 0x08 | Thermostat cannot accept writes in current application mode. (includes error and test modes) | none | Clear the transaction from the queue. |
| 0x09 | Timed out waiting for response | none | Retry 2 additional times with 0.5 to 1 second delay between retries and then clear the transaction from the queue. |
| 0x0A | Unsupported Model | none | Clear the transaction from the queue. |
| Write |  |  |  |
| 0x10 | Value out of range | none | Clear the transaction from the queue. |
| 0x11 | Attribute Read Only | none | Clear the transaction from the queue. |
| 0x12 | Attribute not writeable in current configuration. | none | Clear the transaction from the queue. |
| 0x13 | Incorrect number or data bytes for the defined attribute in the payload | none | Clear the transaction from the queue. |
| Read |  |  |  |
| 0x20 | Attribute not readable (write only) | none | Clear the transaction from the queue. |
| 0x21 | Attribute not available – try later | none | Clear the transaction from the queue. |
| 0x22 | Incorrect number or data bytes for the defined attribute in the payload | none | Clear the transaction from the queue. |
| Extended |  |  |  |
| 0xFF | reserved |  |  |
