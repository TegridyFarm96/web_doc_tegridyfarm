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

The TBox gets the time from the internet. The country you select has **no effect**: the time for Germany is always used.

:::

## 3. Search for Sensors

When you need a search depends on the firmware. The **Information** page shows which version is installed.

| Firmware | I²C sensors | 1-Wire sensors |
|:---|:---|:---|
| Before 2026.12.1 | Search after every restart | Search after every restart |
| From 2026.12.1 | Search after every restart | Search once. The first three should be kept after a restart |
| From 2026.12.7 | Found automatically | Search once. The first three should be kept after a restart |
| From 2026.12.12 | Found automatically | Found automatically if none is saved yet. All five should be kept after a restart |

The newer versions have **not been tested on the device yet**.

**Automatic search (2026.12.7):** It starts 2 seconds after the SBox is detected, for example after a restart or when the SBox is connected again. If you connect another sensor while the SBox is running, start the search yourself.

**1-Wire sensors:** Before version 2026.12.12, none are found on the TBox V2.5.5 and newer, including V2.6, see [1-Wire Ports](../devices/sbox/overview.md#1-wire-ports). From version 2026.12.12, a saved sensor that is connected again later is found by itself. For an additional or a replaced sensor, start the search yourself.

**Start the search yourself:**

1. Open `http://<address-of-your-TBox>/console`. This page is not in the menu.
2. Type `scan_bus` and tap **Send**.
3. Wait about 10 seconds.
4. Type `sensor_value` and tap **Send** to see all values.

No values? Check whether your sensor is [supported](../devices/sbox/overview.md#supported-sensors). With older firmware, some sensors are found by the search but do not deliver values.

## 4. Check the Settings

- **Fill level sensors:** enter the sensor and tank data on the [PBox](../devices/tbox/webserver.md#pbox) or [VBox](../devices/tbox/webserver.md#vbox) page.
- **Pumps (newer firmware):** set the [maximum run time](../devices/pbox/overview.md#maximum-run-time) of each pump on the [PBox](../devices/tbox/webserver.md#pbox) page.
- **Capacitive sensors:** select NC or NO on the [VBox](../devices/tbox/webserver.md#vbox) page.

## 5. Choose How to Operate the Outputs

| Mode | External Control (MQTT) | You operate the outputs |
|:---|:---:|:---|
| Standard | Not ticked (default) | Only on the display |
| External control | Ticked | Only through MQTT, for example from Home Assistant |

You find the tick box on the [MQTT page](../devices/tbox/webserver.md#mqtt). Without the tick, commands from Home Assistant switch **nothing**, but they are remembered and take effect as soon as you set the tick. To use external control, continue with [Home Assistant](../home-assistant.md).

## Update the Firmware

1. **Switch off all pumps and valves.** With firmware before 2026.12.7, outputs stay on during the update, and the maximum run time of the pumps is not monitored. From version 2026.12.10, relays, dimmers and socket 7 are all switched off during the update, so connected devices such as lamps go off too.
2. Open the **Firmware** page.
3. Upload the `.bin` file. The TBox then restarts.
4. [Search for the sensors](#3-search-for-sensors) again, if your firmware needs it.
5. When you change to the newer firmware for the first time, enter the pump flow rates again and check the maximum run times on the [PBox](../devices/tbox/webserver.md#pbox) page. Otherwise 90 ml/min and 60 seconds apply.
6. If you use Home Assistant and update to version 2026.12.12 or newer, [delete the old entries](../home-assistant.md#after-an-update-to-20261212-or-newer) once.

The URL field on this page has no function.

## Factory Reset

No factory reset was found in the firmware.
