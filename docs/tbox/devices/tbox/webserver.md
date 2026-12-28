---
title: Web Server
sidebar_position: 2
description: All pages and settings of the TBox in the browser.
---

import Status from '@site/docs/tbox/_status.mdx';

# Web Server

You set up the TBox in your browser, on a phone, tablet or computer. For the first connection, follow the [installation guide](../../installation/overview.md#2-connect-to-wi-fi).

<Status />

:::warning

Use the TBox only in your own, trusted network and never make it reachable from the internet.

:::

![Main menu](/img/tbox/webserver/Webserver_Main.png)

*The pictures on this page are examples. Your values can differ.*

## WiFi

Enter the name and password of your home network. Open networks do not work.

The country you select is not saved. After a restart, Germany is used again.

## MQTT

| Setting | What to enter |
|:---|:---|
| External Control (MQTT) | Tick this to operate the outputs through MQTT instead of the display |
| Broker IP-Addr | Address of your MQTT broker |
| Port | Port of your MQTT broker, default `1883` |
| User / Password | Login for your MQTT broker |
| MQTT-Thing | Does not change the MQTT topics |

This page reloads every minute. Unsaved entries are lost, so have your details ready. More under [Home Assistant](../../home-assistant.md).

## I/O Status

Shows the state of the outputs and the sensor values.

- From the third sensor value on, the **units are wrong**.
- **Valve 06** does not exist.

![I/O Status](/img/tbox/webserver/Webserver_iostatus.png)

## Sensor Box

| Setting | Meaning | Default |
|:---|:---|:---:|
| Disable Communication | When ticked, the sensors on the SBox are not read. The **old values stay on display** | Off |
| pH High / Low / Offset | No effect | 3.0 / 2.5 / 0.2 |

1-Wire and analog sensors are always shown as offline here. This page also reloads every minute, and unsaved entries are lost.

![Sensor Box](/img/tbox/webserver/Webserver_Sbox1.png)

## PBox

| Setting | Options | Default |
|:---|:---|:---:|
| Pump flow rate | Whole number in ml/min for each pump | 90 |
| Pump Max. Runtime (s), newer firmware | 1–3600 seconds for each pump | 60 |
| Level sensor, maximum voltage | 3.3 / 5 / 10 V | 5 V |
| Level sensor, measuring range | 1 / 2 / 3 / 5 / 10 m | 2 m |
| Tank height | From 1 cm | 25 cm |
| Tank volume | From 1 L | 20 L |

Tap **Apply** to save. How the maximum run time works is described under [PBox](../pbox/overview.md#maximum-run-time).

:::note[Pump flow rates]

- **Older firmware:** Saving sets all pump flow rates to 0. After a restart they are back to 90 ml/min.
- **Newer firmware:** The flow rates are saved permanently. Enter them once again after the update, otherwise 90 ml/min applies. Fill in all five fields with a number above 0: the TBox does not check them, and an empty field is saved as 0.

The pumps are only switched on and off, the TBox does not dose.

:::

![PBox settings](/img/tbox/webserver/Webserver_Pbox1.png)

## VBox

| Setting | Options | Default |
|:---|:---|:---:|
| Capacitive sensor 1 | NC / NO | NC |
| Capacitive sensor 2 | NC / NO | NO |
| Level sensor, maximum voltage | 3.3 / 5 / 10 V | 5 V |
| Level sensor, measuring range | 1 / 2 / 3 / 5 / 10 m | 2 m |
| Tank height | From 1 cm | 25 cm |
| Tank volume | From 1 L | 20 L |

![VBox settings](/img/tbox/webserver/Webserver_Vbox1.png)

## Information

Shows details of your TBox, such as hardware and firmware version, network and time. Do not share screenshots of this page: they contain details of your network.

## Firmware

Upload a `.bin` file here to update the TBox. It then restarts. The URL field has no function.

:::danger[Switch off pumps and valves first]

Outputs **stay on** during the update, and the maximum run time of the pumps is not monitored. After the restart, all relays are off until they receive a command.

:::

![Firmware update](/img/tbox/webserver/Webserver_Firmware.png)

## Console

The console is not in the menu. Open it with `http://<address-of-your-TBox>/console`.

| Command | What it is for |
|:---|:---|
| `help` | List of commands |
| `ping` | Test whether the console responds |
| `scan_bus` | Search for sensors, takes about 10 seconds. Needed after every restart for I²C sensors, see [Search for Sensors](../../installation/overview.md#3-search-for-sensors) |
| `sensor_address` | Sensor addresses |
| `sensor_value` | All values |
| `dia_energy` | Error rate of the energy measurement chip |
| `dia_system` | Memory, up to 1 minute old |

![Console](/img/tbox/webserver/Webserver_Console.png)
