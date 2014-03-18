This document describes the format of the UniDA Protocol messages managed by the UniDA library. This protocol is based on the Simple Message Protocol contained in [Mytechia Commons](https://github.com/GII/mytechia_commons) which will be also explained.

Contents:

1. [Simple Message Protocol](#simple-message-protocol)
1. [Message types](#message-types)
1. [Message relationships](#message-relationships)
1. Format of UniDA Messages:
    1. [Heartbeat](#unida-message-heartbeat)


### Simple Message Protocol

Simple Message Protocol messages have always a fixed size header (8 bytes) and optionally a payload of variable length whose content structure is different for each kind of message.

Format:

<table align="center">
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
  <td align="left">Gateway Heartbeat</td><td align="right">0x005</td>
 </tr>
 <tr>
  <td align="left"></td><td align="right"></td>
 </tr>
 <tr>
  <td align="left"></td><td align="right"></td>
 </tr>
 <tr>
  <td align="left"></td><td align="right"></td>
 </tr>
 <tr>
  <td align="left"></td><td align="right"></td>
 </tr>
 <tr>
  <td align="left"></td><td align="right"></td>
 </tr>
 <tr>
  <td align="left"></td><td align="right"></td>
 </tr>
 <tr>
  <td align="left"></td><td align="right"></td>
 </tr>
 <tr>
  <td align="left"></td><td align="right"></td>
 </tr>
 <tr>
  <td align="left"></td><td align="right"></td>
 </tr>
 <tr>
  <td align="left"></td><td align="right"></td>
 </tr>
 <tr>
  <td align="left"></td><td align="right"></td>
 </tr>
 <tr>
  <td align="left"></td><td align="right"></td>
 </tr>
 <tr>
  <td align="left"></td><td align="right"></td>
 </tr>
 <tr>
  <td align="left"></td><td align="right"></td>
 </tr>
 <tr>
  <td align="left"></td><td align="right"></td>
 </tr>
 <tr>
  <td align="left"></td><td align="right"></td>
 </tr>
 <tr>
  <td align="left"></td><td align="right"></td>
 </tr>
 <tr>
  <td align="left"></td><td align="right"></td>
 </tr>
 <tr>
  <td align="left"></td><td align="right"></td>
 </tr>
</table>


### Message relationships



### UniDA message: Heartbeat