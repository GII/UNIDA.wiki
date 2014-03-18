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

<table border="1" align="center">
 <tr>
  <td align="center">1 byte</td>
  <td align="center">1 byte</td>
  <td align="center">1 byte</td>
  <td align="center">1 byte</td>
  <td align="center" colspan="2">2 bytes</td>
  <td align="center">1 byte</td>
  <td align="center" colspan="2">variable</td>
  <td align="center">1 byte</td>
 </tr>
 <tr>
  <td align="center">Init</td>
  <td align="center">Message type</td>
  <td align="center">Sequence number</td>
  <td align="center">Error code</td>
  <td align="center" colspan="2">Data size</td>
  <td align="center">Header checksum</td>
  <td align="center" colspan="2">PAYLOAD</td>
  <td align="center">Payload checksum</td>
 </tr>
</table>

<table border="3" bordercolor="#c86260" bgcolor="#ffffcc" width="50%" cellspacing="5" cellpadding="3">

<tr><td align="center" colspan="2">MY DAILY MENU</td></tr>

<tr><td valign="top"><b>Breakfast</b></td><td>Orange juice<br>Toast<br>Black coffee</td></tr>

<tr><td valign="top"><b>Lunch</b></td><td>Tuna sandwich<br>Apple</td></tr>

<tr><td valign="top"><b>Dinner</b></td><td>Hamburger steak<br>Mashed potatoes<br>Green beans<br>Jello</td></tr>

</table>

### Message types



### Message relationships



### UniDA message: Heartbeat