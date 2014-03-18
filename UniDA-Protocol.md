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

<table border="3" width="90%" align="center">
 <tr>
  <td width="11%" align="center">1 byte</td>
  <td width="11%" align="center">1 byte</td>
  <td width="11%" align="center">1 byte</td>
  <td width="11%" align="center">1 byte</td>
  <td width="15%" align="center">2 bytes</td>
  <td width="11%" align="center">1 byte</td>
  <td width="19%" align="center">variable size</td>
  <td width="11%" align="center">1 byte</td>
 </tr>
 <tr>
  <td width="11%" align="center">Init byte (0x45)</td>
  <td width="11%" align="center">Message type</td>
  <td width="11%" align="center">Sequence number</td>
  <td width="11%" align="center">Error code</td>
  <td width="15%" align="center">Data size</td>
  <td width="11%" align="center">Header checksum</td>
  <td width="19%" align="center">PAYLOAD</td>
  <td width="11%" align="center">Payload checksum</td>
 </tr>
</table>


### Message types



### Message relationships



### UniDA message: Heartbeat