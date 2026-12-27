# DashIO

So, what is **DashIO**? It is a quick effortless way to connect your IoT device to your phone, tablet or iPad using the free **Dash IoT** app. It allows easy setup of controls such as Dials, Text Boxes, Charts, Graphs, Notifications..., from your IoT device. You can define the look and layout of the controls on your phone from your IoT device. There are three methods to connect to your phone; Bluetooth Low Energy (BLE), TCP or MQTT.

What is **dash** then? **dash** is an IoT platform based on an MQTT server with extra bits added in to allow you to store data, manage your devices, send notifications, share your devices, and save your **Dash** app setup.

## Discord Community

[![](https://img.shields.io/discord/1313341785430429747?color=5865F2&logo=Discord&style=flat-square)](https://discord.gg/fqvhNV3GQB)

Be a part of the DashIO community by joining our [Discord Server](https://discord.gg/fqvhNV3GQB)

## Documentation

For the **DashIO** MKR1500 library documentation: <a href="https://dashio.io/guide-arduino-mkrnb1500">https://dashio.io/guide-arduino-mkrnb1500</a>

For the big picture on **DashIO**, take a look at our website: <a href="https://dashio.io">dashio.io</a>

For all documentation and software guides: <a href="https://dashio.io/documents">dashio.io/documents</a>

## Dash IoT Application

The **Dash** app is free and available for both Apple and Android devices. Use it to create beautiful and powerful user interfaces to your IoT devices.


<img src="https://dashio.io/wp-content/uploads/2020/11/IMG_4154.jpeg" width="200" />

<img src="https://dashio.io/wp-content/uploads/2020/12/IMG_4203.jpeg" width="600" />

## Release Notes

For previous releases, please refer to <a href="https://github.com/dashio-connect/arduino-dashio">github.com/dashio-connect/arduino-dashio</a>, which is now obsolete.

### 1.2.2 (unreleased)

- Added *DashLTE::getTime()*: the time from the LTE network (UTC seconds since 1970), or 0 until the network has given it. The software guide shows when a sketch needs it; time graph points don't.
- The **Dash** app sees a changed layout without the sketch raising its layout revision (*CONFIG_REV*), which is now optional: the device identifies its layout by a hash of it (**Dashio** 1.3.0). Software guide updated.
- From **Dashio** 1.3.0: numbers are sent with 5 significant digits, the same on every board; time graph points are in UTC; *addTableRowColMessage()* updates one cell of a table; with *printMessages* on, passwords in the app's setup messages show as \*\*\*\*.
- Added *enableStoreAndForward()*: at each login the device asks the **Dash** server to hold the app's commands while it's away, and the status callback gets *safEnded* once the held commands have been to the sketch, ready for it to send its states. About 2.4 KB of flash, only in sketches that call it. Software guide updated.
- Added *enableLayoutUpload()*: when the **Dash** server asks a store and forward device for its layout, it goes in pieces the server acknowledges, so a layout of any size gets there (included in *enableStoreAndForward()*). About 1.8 KB of flash, only in sketches that call it.
- Requires **Dashio** 1.3.0 or later.

### 1.2.1 (1 October 2024)

- Updated library properties

### 1.2.0 (30 September 2024)

- Release to Arduino library
