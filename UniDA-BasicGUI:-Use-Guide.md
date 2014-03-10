[About](#About)
[Main Window and Gateways](#Main)

<p><b>Index</b> may refer to:</p>
<p></p>
<div id="toc" class="toc">
<div id="toctitle">
<h2>Contents</h2>
</div>
<ul>
<li class="toclevel-1 tocsection-1"><a href="#Business"><span class="tocnumber">1</span> <span class="toctext">Business</span></a></li>
<li class="toclevel-1 tocsection-2"><a href="#Publishing"><span class="tocnumber">2</span> <span class="toctext">Publishing</span></a></li>
<li class="toclevel-1 tocsection-3"><a href="#Sciences"><span class="tocnumber">3</span> <span class="toctext">Sciences</span></a>
<ul>
<li class="toclevel-2 tocsection-4"><a href="#Biological_sciences"><span class="tocnumber">3.1</span> <span class="toctext">Biological sciences</span></a></li>
<li class="toclevel-2 tocsection-5"><a href="#Computer_science"><span class="tocnumber">3.2</span> <span class="toctext">Computer science</span></a></li>
<li class="toclevel-2 tocsection-6"><a href="#Economics"><span class="tocnumber">3.3</span> <span class="toctext">Economics</span></a></li>
<li class="toclevel-2 tocsection-7"><a href="#Geography"><span class="tocnumber">3.4</span> <span class="toctext">Geography</span></a></li>
<li class="toclevel-2 tocsection-8"><a href="#Library_and_information_science"><span class="tocnumber">3.5</span> <span class="toctext">Library and information science</span></a></li>
<li class="toclevel-2 tocsection-9"><a href="#Linguistics"><span class="tocnumber">3.6</span> <span class="toctext">Linguistics</span></a></li>
<li class="toclevel-2 tocsection-10"><a href="#Mathematics"><span class="tocnumber">3.7</span> <span class="toctext">Mathematics</span></a>
<ul>
<li class="toclevel-3 tocsection-11"><a href="#Algebra"><span class="tocnumber">3.7.1</span> <span class="toctext">Algebra</span></a></li>
<li class="toclevel-3 tocsection-12"><a href="#Analysis"><span class="tocnumber">3.7.2</span> <span class="toctext">Analysis</span></a></li>
</ul>
</li>
</ul>
</li>
<li class="toclevel-1 tocsection-13"><a href="#Technologies"><span class="tocnumber">4</span> <span class="toctext">Technologies</span></a>
<ul>
<li class="toclevel-2 tocsection-14"><a href="#Mechanics"><span class="tocnumber">4.1</span> <span class="toctext">Mechanics</span></a></li>
<li class="toclevel-2 tocsection-15"><a href="#Optics"><span class="tocnumber">4.2</span> <span class="toctext">Optics</span></a></li>
</ul>
</li>
<li class="toclevel-1 tocsection-16"><a href="#Other_usages"><span class="tocnumber">5</span> <span class="toctext">Other usages</span></a></li>
</ul>
</div>

### <a name="About">About</a>

The purpose of this document is to provide a simple guide for the UniDA BasicGUI application. This Java Swing based GUI acts both as a simple generic GUI that can interact with any available UniDA device and as a demo that shows how to use the UniDA API.

This guide covers mainly the first aspect so it explains every feature that UniDA BasicGUI provides. It also serves as a good entry point to learn the ideas of the UniDA protocol, which is fully available from this app.


### <a name="Main">Main Window and Gateways</a>

The main window shows two areas that contain both data and actions. First block shows the detected UniDA gateways and second block contains info and actions for the devices that the selected gateway contains.

The gateways area contains:
* A grid that shows the detected UniDA gateways. For each one, its UniDA address and current registered state.
* A button to launch an UniDA Announce Request message ("Force Announce").
* A button that opens a dialog window to manage the autonomous behavior rules for the selected UniDA gateway.

![found gateways](https://raw.github.com/wiki/GII/UNIDA/basicgui_images/found_gateways.png)

The second block of main window contains the data and actions for the UniDA devices announced by the selected gateway:
* A grid that shows the Gateway IOs for the selected gateway. And for each IO, its numeric identification and a list of all the states it supports.
* A grid with info about the devices that the selected gateway manages. For each device, its complete identification (UniDA address plus device id), type and which IO is connected to.
* Buttons for actions related to a selected device (send a command, read its states, write a value for one state and subscribe to changes in one state).

![found gateways](https://raw.github.com/wiki/GII/UNIDA/basicgui_images/gateway_selected_2.png)

A more user friendly focused UniDA based application would not show the gateways however, nor the gateway IOs. It should be device-centered. This is because the intent is that UniDA clients interact with UniDA devices, so UniDA gateways are just mediators that handle UniDA devices (and something UniDA clients don t need to worry about).


### Manage autonomous behavior rules

TBD


### Send commands to a device

For a selected UniDA device, this app allows the user to input the data for a command message that can be sent to that device.

![found gateways](https://raw.github.com/wiki/GII/UNIDA/basicgui_images/device_selected_command_1.png)

An UniDA command message needs at least the functionality ID and command ID that identify the command to be executed on the selected device. The values for both IDs must be OWL axioms taken from a version of the [DogOnt ontology](http://elite.polito.it/dogont) that is used by the UniDA. The currently used descriptors for this ontology are these: [DogOnt "base" ontology](https://github.com/GII/UNIDA/blob/master/devel/src/com/unida/library/device/ontology/dogont/dogont.owl), [classes added for UniDA ](https://github.com/GII/UNIDA/blob/master/devel/src/com/unida/library/device/ontology/dogont/unidado.owl).

![found gateways](https://raw.github.com/wiki/GII/UNIDA/basicgui_images/device_selected_command_2.png)

The "Send Command" buttons sends away the UniDA message, and the GUI shows whether its ACK response message is received. 

For some commands, one or more values are expected. These values can be OWL axioms or literals. If several values are accepted by the command being prepared, ";" will be interpreted as separator.


### Send On/Off commands to a device

There is a kind of command that many devices support: the commands that turn it on and off (these commands are OnCommand and OffCommand, from OnOffFunctionality). A specific dialog is provided to send both to a selected device. 

![found gateways](https://raw.github.com/wiki/GII/UNIDA/basicgui_images/device_selected_OnOffCommand.png)


### Read current values of all device states

Each device can inform of the current values for the states that describe it. To access that information, the BasicGUI app provide the "Read All States" button that sends an UniDA states request message and opens a dialog which shows the data that came with the UniDA states reply message.

![found gateways](https://raw.github.com/wiki/GII/UNIDA/basicgui_images/device_selected_readStates.png)


### Read current value of a single device state

UniDA provides another mechanism to consult the current state values of an UniDA device. Instead of asking for all the device states, a Unida state request message queries for just one state.

![found gateways](https://raw.github.com/wiki/GII/UNIDA/basicgui_images/device_selected_readState_1.png)

For a selected UniDA device, a dialog can be opened by clicking the "Read One State" button. This dialog asks for the URI that identifies the state to be queried. An UniDA state request message is sent by clicking on "Send Request", and the returned information with the current value for that state is shown when the UniDA state reply message is received.

![found gateways](https://raw.github.com/wiki/GII/UNIDA/basicgui_images/device_selected_readState_2.png)


### Write a value for a device state

In some cases, an UniDA device allows a state to be changed using just an UniDA write state message.

![found gateways](https://raw.github.com/wiki/GII/UNIDA/basicgui_images/device_selected_writeState_1.png)

The user must input the ID for the state whose value is to be written, along with the new value (which can be a literal or an URI for an OWL axiom).

![found gateways](https://raw.github.com/wiki/GII/UNIDA/basicgui_images/device_selected_writeState_2.png)

After the "Send Request" button is clicked, an UniDA write state message is sent. The GUI shows whether its ACK is received or not.


### Subscribe to a device state

For a selected device, the BasicGUI app allows the user to create a subscription to any state announced by the device. All that is needed is the ID for that state.

![found gateways](https://raw.github.com/wiki/GII/UNIDA/basicgui_images/device_selected_subscribeToState_1.png)

When the "Subscribe" button is clicked, an UniDA notification subscription message is sent. When that is done, any time the subscribed state is changed, and UniDA notification message reaches the BasicGUI app to inform of its new value, and the subscription dialog shows that new value to the user.

![found gateways](https://raw.github.com/wiki/GII/UNIDA/basicgui_images/device_selected_subscribeToState_2.png)