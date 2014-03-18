This document describes the format of the UniDA Protocol messages managed by the UniDA library. This protocol is based on the Simple Message Protocol contained in [Mytechia Commons].(https://github.com/GII/mytechia_commons) which will be also explained.

Contents:

1. [Simple Message Protocol](#simple-message-protocol)
1. [Message types](#message-types)
1. [Message relationships](#message-relationships)
1. Format of UniDA Messages:
    1. [Heartbeat](#unida-message-heartbeat)


### Simple Message Protocol

Simple Message Protocol messages have always a fixed size header (8 bytes) and optionally a payload of variable length whose content structure is different for each kind of message.

Format:

<table border="3" width="50%" align="center">
 <tr>
  <td width="10%" align="center">1 byte</td>
  <td width="10%" align="center">1 byte</td>
  <td width="10%" align="center">1 byte</td>
  <td width="10%" align="center">1 byte</td>
  <td width="15%" align="center">2 bytes</td>
  <td width="10%" align="center">1 byte</td>
  <td width="25%" align="center">variable</td>
  <td width="10%" align="center">1 byte</td>
 </tr>
</table>


### Message types



### Message relationships



### UniDA message: Heartbeat