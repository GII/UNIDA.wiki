This document describes the format of the UniDA Protocol messages managed by the UniDA library. This protocol is based on the Simple Message Protocol contained in [Mytechia Commons](https://github.com/GII/mytechia_commons) which will be also explained.

Contents:

1. [Simple Message Protocol](#simple-message-protocol)
1. [Message types](#message-types)
1. [Message relationships](#message-relationships)
1. [UniDA Gateway Messages:](#unida-gateway-messages)
    1. [Discover Gateway Devices, Request](#unida-message-discover-gateway-devices-request)
    1. [Discover Gateway Devices, Reply](#unida-message-discover-gateway-devices-reply)
    1. [Heartbeat](#unida-message-heartbeat)
    1. [Gateway Status Report, Request](#unida-message-gateway-status-report-request)
    1. [Gateway Status Report, Reply](#unida-message-gateway-status-report-reply)
    1. [Autonomous Behaviour Add Rule](#unida-message-autonomous-behaviour-add-rule)
    1. [Autonomous Behaviour Remove Rule](#unida-message-autonomous-behaviour-remove-rule)
    1. [Autonomous Behaviour Query, Request](#unida-message-autonomous-behaviour-query-request)
    1. [Autonomous Behaviour Query, Reply](#unida-message-autonomous-behaviour-query-reply)
1. [UniDA Device Messages:](#unida-device-messages)
    1. [ACK](#unida-device-message-ack)
    1. [Query Device States, Request](#unida-device-message-query-device-states-request)
    1. [Query Device States, Reply](#unida-device-message-query-device-states-reply)
    1. [Query Device State, Request](#unida-device-message-query-device-state-request)
    1. [Query Device State, Reply](#unida-device-message-query-device-state-reply)
    1. [Write Device State](#unida-device-message-write-device-state)
    1. [Execute Command](#unida-device-message-execute-command)
    1. [Device Subscription](#unida-device-message-subscription)
    1. [Device Unsubscription](#unida-device-message-unsubscription)
    1. [Device Notification](#unida-device-message-notification)


### Simple Message Protocol

Simple Message Protocol messages have always a fixed size header (8 bytes) and optionally a payload of variable length whose content structure is different for each kind of message.

Format:

<table align="center">
 <tr>
  <td align="center">Init</td>
  <td align="center">Message type</td>
  <td align="center">Sequence number</td>
  <td align="center">Error code</td>
  <td align="center" colspan="2">Data size</td>
  <td align="center">Header checksum</td>
  <td align="center" colspan="2">Payload</td>
  <td align="center">Payload checksum</td>
 </tr>
 <tr>
  <td align="center"><i>1 byte</i></td>
  <td align="center"><i>1 byte</i></td>
  <td align="center"><i>1 byte</i></td>
  <td align="center"><i>1 byte</i></td>
  <td align="center" colspan="2"><i>2 bytes</i></td>
  <td align="center"><i>1 byte</i></td>
  <td align="center" colspan="2"><i>variable</i></td>
  <td align="center"><i>1 byte</i></td>
 </tr>
</table>

Fields:

* Init byte: special byte that just marks the beginning of a message.
* Message type: identifies the [type of the message](#message-types). 
* The sequence number is used to relate messages of the request/reply kind: the reply carries the same sequence number of the request message it is answering. It s auto-incremental, and cyclic.
* Error code: can be used to signal different states of error or non-normal execution.
* Data size: in number of bytes.
* Header checksum: calculated using a XOR with all the header bytes.
* Payload: actual content of the message, in case it s needed (some types of message don t use payload).
* Payload checksum: calculated using a XOR with all the payload bytes.

### Message types

These are the types of messages handle by the UniDA Protocol:

<table align="center">
 <tr>
  <td align="left">Generic ACK</td><td align="right">0x001</td>
 </tr>
 <tr>
  <td align="left">Discover Gateway Devices, Request</td><td align="right">0x002</td>
 </tr>
 <tr>
  <td align="left">Discover Gateway Devices- Reply</td><td align="right">0x003</td>
 </tr>
 <tr>
  <td align="left">Gateway Heartbeat</td><td align="right">0x004</td>
 </tr>
 <tr>
  <td align="left">Gateway Status Report, Request</td><td align="right">0x005</td>
 </tr>
 <tr>
  <td align="left">Gateway Status Report, Reply</td><td align="right">0x006</td>
 </tr>
 <tr>
  <td align="left">Query Device State, Request</td><td align="right">0x007</td>
 </tr>
 <tr>
  <td align="left">Query Device State, Reply</td><td align="right">0x008</td>
 </tr>
 <tr>
  <td align="left">Query Device States, Request</td><td align="right">0x009</td>
 </tr>
 <tr>
  <td align="left">Query Device States, Reply</td><td align="right">0x010</td>
 </tr>
 <tr>
  <td align="left">Send Command to Device</td><td align="right">0x011</td>
 </tr>
 <tr>
  <td align="left">Subscribe, Request</td><td align="right">0x012</td>
 </tr>
 <tr>
  <td align="left">Unsubscribe, Request</td><td align="right">0x013</td>
 </tr>
 <tr>
  <td align="left">Notification</td><td align="right">0x014</td>
 </tr>
 <tr>
  <td align="left">Write Device State, Request</td><td align="right">0x015</td>
 </tr>
 <tr>
  <td align="left">Autonomous Behaviour: Add Rule</td><td align="right">0x017</td>
 </tr>
 <tr>
  <td align="left">Autonomous Behaviour: Remove Rule</td><td align="right">0x018</td>
 </tr>
 <tr>
  <td align="left">Autonomous Behaviour: Query, Request</td><td align="right">0x019</td>
 </tr>
 <tr>
  <td align="left">Autonomous Behaviour: Query, Reply</td><td align="right">0x020</td>
 </tr>
 <tr>
  <td align="left">Debug Init</td><td align="right">0x101</td>
 </tr>
 <tr>
  <td align="left">Debug Data</td><td align="right">0x106</td>
 </tr>
</table>


### Message relationships

[![Protocol Messages Diagram](https://raw.github.com/wiki/GII/UNIDA/design_images/protocolMessages.png)](https://raw.github.com/wiki/GII/UNIDA/design_images/protocolMessages.png)


### UniDA Gateway Messages

All UniDA messages share the need to hold the information about the source and destination of the message. So it can be considered like a second header, common to any UniDA message.

<table border="1" cellpadding="2" cellspacing="0">
 <tr> 
  <td width="12%" align="center"><center>Header</center></td>
  <td width="10%" align="center"><center>Src</center></td>
  <td width="10%" align="center"><center>Dest</center></td>
  <td width="60%" align="center">Message payload</td>
  <td width="8%" align="center"><center>Checksum</center></td>
 </tr>
 <tr> 
  <td width="12%" align="center"><center><i>7 bytes</i></center></td>
  <td width="10%" align="center"><center><i>6 bytes</i></center></td>
  <td width="10%" align="center"><center><i>6 bytes</i></center></td>
  <td width="60%" align="center"><i>Variable size</i></td>
  <td width="8%" align="center"><center><i>1 byte</i></center></td>
 </tr>
</table>

Fields:
* The [Simple Message Protocol](#simple-message-protocol) header, already explained.
* UniDA address for the source.
* UniDA address for the destination.
* UniDA message payload, of variable size (some messages don t need payload at all).
* Simple Message Protocol checksum.

All gateway messages follow this format (the device messages do the same, but contain also a small additional "header").


#### UniDA message: Discover Gateway Devices, Request

This message is sent to ask an UniDA gateway for the information about the devices it handles.

<table border="1" cellpadding="2" cellspacing="0" align="center">
 <tr> 
  <td width="35%" align="center"><center>Header</center></td>
  <td width="55%" align="center"><center>Addresses</center></td>
  <td width="10%" align="center"><center>Checksum</center></td>
 </tr>
 <tr> 
  <td width="35%" align="center"><center><i>7 bytes</i></center></td>
  <td width="55%" align="center"><center><i>12 bytes</i></center></td>
  <td width="10%" align="center"><center><i>1 byte</i></center></td>
 </tr>
</table>

This message needs no additional payload.


#### UniDA message: Discover Gateway Devices, Reply

This message contains the full information about the gateway, its device IOs and the devices the gateway contains. Its size is variable: the gateway data and each device chunk include string fields and both the IOs and device lists have a number of elements.

<table border="1" cellpadding="2" cellspacing="0" align="center">
 <tr> 
  <td width="12" align="center"><center>Header</center></td>
  <td width="21%" align="center"><center>Addresses</center></td>
  <td width="21%" align="center"><center>Gateway</center></td>
  <td width="2%" align="center"><center>N</center></td>
  <td width="21%" align="center"><center>Device IOs</center></td>
  <td width="2%" align="center"><center>N</center></td>
  <td width="21%" align="center"><center>Devices</center></td>
  <td width="2%" align="center"><center>Checksum</center></td>
 </tr>
 <tr> 
  <td width="12%" align="center"><center><i>7 bytes</i></center></td>
  <td width="21%" align="center"><center><i>12 bytes</i></center></td>
  <td width="21%" align="center"><center><i>Variable size</i></center></td>
  <td width="2%" align="center"><center><i>2 bytes</i></center></td>
  <td width="21%" align="center"><center><i>Variable size</i></center></td>
  <td width="2%" align="center"><center><i>2 bytes</i></center></td>
  <td width="21%" align="center"><center><i>Variable size</i></center></td>
  <td width="2%" align="center"><center><i>1 byte</i></center></td>
 </tr>
</table>

The gateway chunk contains the following fields:

<table border="0" cellpadding="2" cellspacing="0" align="center">
 <tr> 
  <td colspan="4" align="center"><center>Gateway data</center></td>
 </tr>
 <tr> 
  <td width="25%" align="center"><center>Class</center></td>
  <td width="35%" align="center"><center>Model</center></td>
  <td width="35%" align="center"><center>Manufacturer</center></td>
  <td width="15%" align="center"><center>Op. State</center></td>
 </tr>
 <tr> 
  <td width="25%" align="center"><center><i>4 bytes</i></center></td>
  <td width="35%" align="center"><center><i>Variable size</i></center></td>
  <td width="35%" align="center"><center><i>Variable size</i></center></td>
  <td width="15%" align="center"><center><i>2 bytes</i></center></td>
 </tr>
</table>

Each device IO contains the following fields:

<center>
<table border="0" cellpadding="2" cellspacing="0" align="center">
 <tr> 
  <td colspan="3" align="center"><center>Device IO</center></td>
 </tr>
 <tr> 
  <td width="20%" align="center"><center>IO id</center></td>
  <td width="20%" align="center"><center>N</center></td>
  <td width="60%" align="center"><center>Manufacturer</center></td>
 </tr>
 <tr> 
  <td width="20%" align="center"><center><i>2 bytes</i></center></td>
  <td width="20%" align="center"><center><i>2 bytes</i></center></td>
  <td width="60%" align="center"><center><i>Variable size</i></center></td>
 </tr>
</table>
</center>


And each UniDA device contains the following fields:

<table border="0" cellpadding="2" cellspacing="0" align="center">
 <tr> 
  <td colspan="8" align="center"><center>Device</center></td>
 </tr>
 <tr> 
  <td width="10%" align="center"><center>Id</center></td>
  <td width="10%" align="center"><center>Class</center></td>
  <td width="15%" align="center"><center>Model</center></td>
  <td width="15%" align="center"><center>Manufacturer</center></td>
  <td width="15%" align="center"><center>Description</center></td>
  <td width="10%" align="center"><center>Op. State</center></td>
  <td width="10%" align="center"><center>N</center></td>
  <td width="15%" align="center"><center>IOs</center></td>
 </tr>
 <tr> 
  <td width="10%" align="center"><center><i>2 bytes</i></center></td>
  <td width="10%" align="center"><center><i>4 bytes</i></center></td>
  <td width="15%" align="center"><center><i>Variable size</i></center></td>
  <td width="15%" align="center"><center><i>Variable size</i></center></td>
  <td width="15%" align="center"><center><i>Variable size</i></center></td>
  <td width="10%" align="center"><center><i>2 bytes</i></center></td>
  <td width="10%" align="center"><center><i>2 bytes</i></center></td>
  <td width="15%" align="center"><center><i>Variable size</i></center></td>
 </tr>
</table>


#### UniDA message: Gateway Heartbeat

Every UniDA gateway must send heartbeat messages periodically, as the way to announce its presence. An UniDA Heartbeat Message does not contain information regarding the neither gateway, nor its rules nor its devices. That information is sent only when requested. 

<table border="1" cellpadding="2" cellspacing="0" align="center">
 <tr> 
  <td width="35%" align="center"><center>Header</center></td>
  <td width="55%" align="center"><center>Addresses</center></td>
  <td width="10%" align="center"><center>Checksum</center></td>
 </tr>
 <tr> 
  <td width="35%" align="center"><center><i>7 bytes</i></center></td>
  <td width="55%" align="center"><center><i>12 bytes</i></center></td>
  <td width="10%" align="center"><center><i>1 byte</i></center></td>
 </tr>
</table>

This message needs no additional payload.


#### UniDA message: Gateway Status Report, Request

This message is a request to a gateway: the client asks about the status of the gateway itself and the status of its devices.

<table border="1" cellpadding="2" cellspacing="0" align="center">
 <tr> 
  <td width="35%" align="center"><center>Header</center></td>
  <td width="55%" align="center"><center>Addresses</center></td>
  <td width="10%" align="center"><center>Checksum</center></td>
 </tr>
 <tr> 
  <td width="35%" align="center"><center><i>7 bytes</i></center></td>
  <td width="55%" align="center"><center><i>12 bytes</i></center></td>
  <td width="10%" align="center"><center><i>1 byte</i></center></td>
 </tr>
</table>

This message needs no additional payload.


#### UniDA message: Gateway Status Report, Reply

This message is sent as a reply to an UniDA Gateway Status Request, and contains the information about the current states (error code) of the gateway and each of its devices.

<table border="1" cellpadding="2" cellspacing="0" align="center">
 <tr> 
  <td width="12%" align="center"><center>Header</center></td>
  <td width="20%" align="center"><center>Addresses</center></td>
  <td width="8%" align="center"><center>Gw code</center></td>
  <td width="10%" align="center"><center>N</center></td>
  <td width="42%" align="center"><center>Devices codes</center></td>
  <td width="8%" align="center"><center>Checksum</center></td>
 </tr>
 <tr> 
  <td width="12%" align="center"><center><i>7 bytes</i></center></td>
  <td width="20%" align="center"><center><i>12 bytes</i></center></td>
  <td width="8%" align="center"><center><i>1 byte</i></center></td>
  <td width="10%" align="center"><center><i>2 bytes</i></center></td>
  <td width="42%" align="center"><center><i>Variable size</i></center></td>
  <td width="8%" align="center"><center><i>1 byte</i></center></td>
 </tr>
</table>

For each device:

<table border="0" cellpadding="2" cellspacing="0" align="center">
 <tr> 
  <td colspan="2" align="center"><center>Device status</center></td>
 </tr>
 <tr> 
  <td width="60%" align="center"><center>Device Id</center></td>
  <td width="40%" align="center"><center>Device code</center></td>
 </tr>
 <tr> 
  <td width="60%" align="center"><center><i>2 bytes</i></center></td>
  <td width="40%" align="center"><center><i>1 byte</i></center></td>
 </tr>
</table>


#### UniDA message: Autonomous Behaviour Add Rule 

TBD.


#### UniDA message: Autonomous Behaviour Remove Rule

TBD.


#### UniDA message: Autonomous Behaviour Query, Request

TBD.


#### UniDA message: Autonomous Behaviour Query, Reply

TBD.


### UniDA Device Messages

The UniDA messages sent to an specific device have the same overall structure of the other messages, but carry also the information about the device id to which the message is intended, and an operation id also.

<table border="1" cellpadding="2" cellspacing="0">
 <tr> 
  <td width="12%" align="center"><center>Header</center></td>
  <td width="10%" align="center"><center>Src</center></td>
  <td width="10%" align="center"><center>Dest</center></td>
  <td width="8%" align="center"><center>Device Id</center></td>
  <td width="12%" align="center"><center>Operation Id</center></td>
  <td width="40%" align="center">Message payload</td>
  <td width="8%" align="center"><center>Checksum</center></td>
 </tr>
 <tr> 
  <td width="12%" align="center"><center><i>7 bytes</i></center></td>
  <td width="10%" align="center"><center><i>6 bytes</i></center></td>
  <td width="10%" align="center"><center><i>6 bytes</i></center></td>
  <td width="8%" align="center"><center><i>2 bytes</i></center></td>
  <td width="12%" align="center"><center><i>8 bytes</i></center></td>
  <td width="40%" align="center"><i>Variable size</i></td>
  <td width="8%" align="center"><center><i>1 byte</i></center></td>
 </tr>
</table>

Fields:
* The [Simple Message Protocol](#simple-message-protocol) header.
* UniDA address for the source.
* UniDA address for the destination.
* UniDA device identification.
* Operation id, used by the UniDA library to get hold of which request messages haven t still been answered.
* UniDA message payload, of variable size (some messages don t need payload at all).
* Simple Message Protocol checksum.


#### UniDA device message: ACK

The ACK message is used as a response to several device operation messages. It contains the operation id that relates it to the original operation message.

<table border="1" cellpadding="2" cellspacing="0">
 <tr> 
  <td width="25%" align="center"><center>Header</center></td>
  <td width="20%" align="center"><center>Src</center></td>
  <td width="20%" align="center"><center>Dest</center></td>
  <td width="5%" align="center"><center>Device Id</center></td>
  <td width="25%" align="center"><center>Operation Id</center></td>
  <td width="5%" align="center"><center>Checksum</center></td>
 </tr>
 <tr> 
  <td width="25%" align="center"><center><i>7 bytes</i></center></td>
  <td width="20%" align="center"><center><i>6 bytes</i></center></td>
  <td width="20%" align="center"><center><i>6 bytes</i></center></td>
  <td width="5%" align="center"><center><i>2 bytes</i></center></td>
  <td width="25%" align="center"><center><i>8 bytes</i></center></td>
  <td width="5%" align="center"><center><i>1 byte</i></center></td>
 </tr>
</table>


#### UniDA device message: Query Device States, Request

This message asks for the current values of all the states of the specified device. 

<table border="1" cellpadding="2" cellspacing="0">
 <tr> 
  <td width="25%" align="center"><center>Header</center></td>
  <td width="20%" align="center"><center>Src</center></td>
  <td width="20%" align="center"><center>Dest</center></td>
  <td width="5%" align="center"><center>Device Id</center></td>
  <td width="25%" align="center"><center>Operation Id</center></td>
  <td width="5%" align="center"><center>Checksum</center></td>
 </tr>
 <tr> 
  <td width="25%" align="center"><center><i>7 bytes</i></center></td>
  <td width="20%" align="center"><center><i>6 bytes</i></center></td>
  <td width="20%" align="center"><center><i>6 bytes</i></center></td>
  <td width="5%" align="center"><center><i>2 bytes</i></center></td>
  <td width="25%" align="center"><center><i>8 bytes</i></center></td>
  <td width="5%" align="center"><center><i>1 byte</i></center></td>
 </tr>
</table>


#### UniDA device message: Query Device States, Reply

This message sends the information about the current values of all the states of a device. It is always a reply to an UniDA Query Device States Request.

<table border="1" cellpadding="2" cellspacing="0">
 <tr> 
  <td width="20%" align="center"><center>Header</center></td>
  <td width="15%" align="center"><center>Src</center></td>
  <td width="15%" align="center"><center>Dest</center></td>
  <td width="5%" align="center"><center>Device Id</center></td>
  <td width="20%" align="center"><center>Operation Id</center></td>
  <td width="5%" align="center"><center>N</center></td>
  <td width="15%" align="center"><center>State values</center></td>
  <td width="5%" align="center"><center>Checksum</center></td>
 </tr>
 <tr> 
  <td width="20%" align="center"><center><i>7 bytes</i></center></td>
  <td width="15%" align="center"><center><i>6 bytes</i></center></td>
  <td width="15%" align="center"><center><i>6 bytes</i></center></td>
  <td width="5%" align="center"><center><i>2 bytes</i></center></td>
  <td width="20%" align="center"><center><i>8 bytes</i></center></td>
  <td width="5%" align="center"><center><i>2 bytes</i></center></td>
  <td width="15%" align="center"><center><i>Variable size</i></center></td>
  <td width="5%" align="center"><center><i>1 byte</i></center></td>
 </tr>
</table>

For each state value:

<table border="0" cellpadding="2" cellspacing="0" align="center">
 <tr> 
  <td colspan="3" align="center"><center>Device state value</center></td>
 </tr>
 <tr> 
  <td width="30%" align="center"><center>State Id</center></td>
  <td width="30%" align="center"><center>Value Id</center></td>
  <td width="40%" align="center"><center>Value (raw)</center></td>
 </tr>
 <tr> 
  <td width="30%" align="center"><center><i>4 bytes</i></center></td>
  <td width="30%" align="center"><center><i>4 bytes</i></center></td>
  <td width="40%" align="center"><center><i>Variable size</i></center></td>
 </tr>
</table>


#### UniDA device message: Query Device State, Request

This request message asks for the current value of the specified state (of the specified device).

<table border="1" cellpadding="2" cellspacing="0">
 <tr> 
  <td width="20%" align="center"><center>Header</center></td>
  <td width="15%" align="center"><center>Src</center></td>
  <td width="15%" align="center"><center>Dest</center></td>
  <td width="5%" align="center"><center>Device Id</center></td>
  <td width="20%" align="center"><center>Operation Id</center></td>
  <td width="20%" align="center"><center>State Id</center></td>
  <td width="5%" align="center"><center>Checksum</center></td>
 </tr>
 <tr> 
  <td width="20%" align="center"><center><i>7 bytes</i></center></td>
  <td width="15%" align="center"><center><i>6 bytes</i></center></td>
  <td width="15%" align="center"><center><i>6 bytes</i></center></td>
  <td width="5%" align="center"><center><i>2 bytes</i></center></td>
  <td width="20%" align="center"><center><i>8 bytes</i></center></td>
  <td width="20%" align="center"><center><i>4 bytes</i></center></td>
  <td width="5%" align="center"><center><i>1 byte</i></center></td>
 </tr>
</table>


#### UniDA device message: Query Device State, Reply

This message is sent as reply to an UniDA Query Device State Request message. It contains the values for a device state (both id and raw value).

<table border="1" cellpadding="2" cellspacing="0">
 <tr> 
  <td width="20%" align="center"><center>Header</center></td>
  <td width="15%" align="center"><center>Src</center></td>
  <td width="15%" align="center"><center>Dest</center></td>
  <td width="5%" align="center"><center>Device Id</center></td>
  <td width="20%" align="center"><center>Operation Id</center></td>
  <td width="5%" align="center"><center>Value Id</center></td>
  <td width="15%" align="center"><center>Value (raw)</center></td>
  <td width="5%" align="center"><center>Checksum</center></td>
 </tr>
 <tr> 
  <td width="20%" align="center"><center><i>7 bytes</i></center></td>
  <td width="15%" align="center"><center><i>6 bytes</i></center></td>
  <td width="15%" align="center"><center><i>6 bytes</i></center></td>
  <td width="5%" align="center"><center><i>2 bytes</i></center></td>
  <td width="20%" align="center"><center><i>8 bytes</i></center></td>
  <td width="5%" align="center"><center><i>4 bytes</i></center></td>
  <td width="15%" align="center"><center><i>Variable size</i></center></td>
  <td width="5%" align="center"><center><i>1 byte</i></center></td>
 </tr>
</table>


#### UniDA device message: Write Device State

This message informs a device to modify the specified state with the given value (both id and raw value are passed).

<table border="1" cellpadding="2" cellspacing="0">
 <tr> 
  <td width="20%" align="center"><center>Header</center></td>
  <td width="15%" align="center"><center>Src</center></td>
  <td width="15%" align="center"><center>Dest</center></td>
  <td width="5%" align="center"><center>Device Id</center></td>
  <td width="20%" align="center"><center>Operation Id</center></td>
  <td width="5%" align="center"><center>State Id</center></td>
  <td width="5%" align="center"><center>Value Id</center></td>
  <td width="10%" align="center"><center>Value (raw)</center></td>
  <td width="5%" align="center"><center>Checksum</center></td>
 </tr>
 <tr> 
  <td width="20%" align="center"><center><i>7 bytes</i></center></td>
  <td width="15%" align="center"><center><i>6 bytes</i></center></td>
  <td width="15%" align="center"><center><i>6 bytes</i></center></td>
  <td width="5%" align="center"><center><i>2 bytes</i></center></td>
  <td width="20%" align="center"><center><i>8 bytes</i></center></td>
  <td width="5%" align="center"><center><i>4 bytes</i></center></td>
  <td width="5%" align="center"><center><i>4 bytes</i></center></td>
  <td width="10%" align="center"><center><i>Variable size</i></center></td>
  <td width="5%" align="center"><center><i>1 byte</i></center></td>
 </tr>
</table>


#### UniDA device message: Execute Command

With this message, a device is indicated to perform a command specified by its functionality id and command id. Optionally, the message can carry arguments valid for the given command.

<table border="1" cellpadding="2" cellspacing="0">
 <tr> 
  <td width="15%" align="center"><center>Header</center></td>
  <td width="15%" align="center"><center>Src</center></td>
  <td width="15%" align="center"><center>Dest</center></td>
  <td width="5%" align="center"><center>Device Id</center></td>
  <td width="15%" align="center"><center>Operation Id</center></td>
  <td width="5%" align="center"><center>Func Id</center></td>
  <td width="5%" align="center"><center>Cmd Id</center></td>
  <td width="5%" align="center"><center>N</center></td>
  <td width="10%" align="center"><center>Params</center></td>
  <td width="5%" align="center"><center>Checksum</center></td>
 </tr>
 <tr> 
  <td width="15%" align="center"><center><i>7 bytes</i></center></td>
  <td width="15%" align="center"><center><i>6 bytes</i></center></td>
  <td width="15%" align="center"><center><i>6 bytes</i></center></td>
  <td width="5%" align="center"><center><i>2 bytes</i></center></td>
  <td width="15%" align="center"><center><i>8 bytes</i></center></td>
  <td width="5%" align="center"><center><i>4 bytes</i></center></td>
  <td width="5%" align="center"><center><i>4 bytes</i></center></td>
  <td width="5%" align="center"><center><i>2 bytes</i></center></td>
  <td width="15%" align="center"><center><i>Variable size</i></center></td>
  <td width="5%" align="center"><center><i>1 byte</i></center></td>
 </tr>
</table>


#### UniDA device message: Subscription

TBD.


#### UniDA device message: Unsubscription

TBD.


#### UniDA device message: Notification

TBD.