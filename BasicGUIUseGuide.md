# UniDA BasicGUI Use Guide


## About

The purpose of this document is to provide a simple guide for the UniDA BasicGUI application. This Java Swing based GUI acts both as a simple generic GUI that can interact with any available UniDA device and as a demo that shows how to use the UniDA API.

This guide covers mainly the first aspect so it explains every feature that UniDA BasicGUI provides. It also serves as a good entry point to learn the ideas of the UniDA protocol, which is fully available from this app.


## Main Window and Gateways

The main window shows two areas that contain both data and actions. First block shows the detected UniDA gateways and second block contains info and actions for the devices that the selected gateway contains.

The gateways area contains:
* A grid that shows the detected UniDA gateways. For each one, its UniDA address and current registered state.
* A button to launch an UniDA Announce Request message ("Force Announce").
* A button that opens a dialog window to manage the autonomous behavior rules for the selected UniDA gateway.
 
A more user friendly focused UniDA based application would not show the gateways however, and it would be device-centers. This is because the intent is that UniDA clients interact with UniDA devices, so UniDA gateways are just mediators that handle UniDA devices (and something UniDA clients don t need to worry about).

![found gateways](https://raw.github.com/wiki/GII/UNIDA/basicgui_images/found_gateways.png)

The second block of main window contains the data and actions for the UniDA devices announced by the selected gateway:
* A grid that shows