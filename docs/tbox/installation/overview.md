---
title: Installation
sidebar_position: 2
description: Set up the TBox step by step – Wi-Fi, sensors, settings and firmware update.
---

import Status from '@site/docs/tbox/_status.mdx';
import Safety from '@site/docs/tbox/_safety.mdx';

# Installation

This guide takes you from the first start to a TBox that shows its sensors and, if you like, works with Home Assistant.

<Status />

<Safety />

## 1. Connect the Devices

1. Disconnect the TBox from the mains supply.
2. Connect the boxes you use: [SBox](../devices/sbox/overview.md) for sensors, [PBox](../devices/pbox/overview.md) for pumps, [VBox](../devices/vbox/overview.md) for valves and [HBox](../devices/hbox/overview.md) as display. The connectors are described under [Hardware](../devices/tbox/hardware.md#sensor-connector).
3. Connect the sensors to the SBox, one I²C sensor per channel.
4. Switch the TBox on.

## 2. Connect to Wi-Fi

You need a Wi-Fi network **with a password**. Open networks do not work.

1. After it starts, the TBox opens its own password-protected Wi-Fi network for **10 minutes**, or longer while a device is connected to it. Connect your phone or computer to this network.
2. You are redirected to the Wi-Fi page. If it does not open, look up the *router* or *gateway* address of this connection on your phone or computer and enter it in the browser.
3. Enter the name and password of your home network and tap **Connect**.
4. Connect your phone or computer to your home network again and open the address of the TBox in the browser. Your router normally lists the addresses of all connected devices.

If the TBox's own network is gone before you are done, restart the TBox.

:::note[Time and country]

The TBox gets the time from the internet. The country you select is **not saved**: after every restart, Germany is used again.

:::

## 3. Search for Sensors

The TBox has to search for the I²C sensors on the SBox **after every restart**, because it does not store their addresses in a usable way.

1. Open `http://<address-of-your-TBox>/console`. This page is not in the menu.
2. Type `scan_bus` and tap **Send**.
3. Wait about 10 seconds.
4. Type `sensor_value` and tap **Send** to see all values.

No values? Check whether your sensor is [supported](../devices/sbox/overview.md#supported-sensors). Some sensors are found by the search but do not deliver values.

**Newer firmware:** The first three 1-Wire sensors are stored during the search and should still be there after a restart. I²C sensors still need a new search.

## 4. Check the Settings

- **Fill level sensors:** enter the sensor and tank data on the [PBox](../devices/tbox/webserver.md#pbox) or [VBox](../devices/tbox/webserver.md#vbox) page.
- **Pumps (newer firmware):** set the [maximum run time](../devices/pbox/overview.md#maximum-run-time) of each pump on the [PBox](../devices/tbox/webserver.md#pbox) page.
- **Capacitive sensors:** select NC or NO on the [VBox](../devices/tbox/webserver.md#vbox) page.

## 5. Choose How to Operate the Outputs

| Mode | External Control (MQTT) | You operate the outputs |
|:---|:---:|:---|
| Standard | Not ticked | On the display |
| External control | Ticked | Through MQTT, for example from Home Assistant |

You find the tick box on the [MQTT page](../devices/tbox/webserver.md#mqtt). Without the tick, commands from Home Assistant switch **nothing**, but they are remembered and take effect as soon as you set the tick. To use external control, continue with [Home Assistant](../home-assistant.md).

## Update the Firmware

1. **Switch off all pumps and valves.** Outputs stay on during the update, and the maximum run time of the pumps is not monitored.
2. Open the **Firmware** page.
3. Upload the `.bin` file. The TBox then restarts.
4. [Search for the sensors](#3-search-for-sensors) again.
5. When you change to the newer firmware for the first time, enter the pump flow rates again and check the maximum run times on the [PBox](../devices/tbox/webserver.md#pbox) page. Otherwise 90 ml/min and 60 seconds apply.

The URL field on this page has no function.

## Factory Reset

No factory reset was found in the firmware.
