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

The country you select has no effect. The time for Germany is always used.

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

- Before version 2026.12.12, the **units are wrong** from the third sensor value on. From that version, sensors 03 to 05 show kWh and sensor 06 shows A.
- From version 2026.12.12, a value without a valid measurement is shown as `n/a`.
- **Valve 06** does not exist. From version 2026.12.10, it is always shown as off. Before, its state is random.

![I/O Status](/img/tbox/webserver/Webserver_iostatus.png)

## Sensor Box

| Setting | Meaning | Default |
|:---|:---|:---:|
| Disable Communication | When ticked, the sensors on the SBox are not read. Before version 2026.12.12, the **old values stay on display**. From version 2026.12.7, removing the tick starts a new search for I²C sensors | Off |
| pH High / Low / Offset | No effect | 3.0 / 2.5 / 0.2 |

This page also reloads every minute, and unsaved entries are lost.

What the page shows depends on the firmware. The newer versions have **not been tested on the device yet**:

| Firmware | 1-Wire | I²C | Analog and pH |
|:---|:---|:---|:---|
| Before 2026.12.12 | Sensors 1–3, always offline | Address | Always offline |
| 2026.12.12 | Sensors 1–5 with their real state | Address | `not used` |
| From 2026.12.13 | Sensors 1–5 with their real state | Address, sensor type and values | `not used` |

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

With older firmware, outputs **stay on** during the update, and the maximum run time of the pumps is not monitored. After the restart, all relays are off until they receive a command. The display sends its commands continuously, so an output that is still on there switches on again.

**From version 2026.12.7**, all relays are switched off when the update starts. **From version 2026.12.10**, this also applies to the dimmers and socket 7. If the update fails, these outputs return to their previous state, so a pump can start again. This has **not been tested on the device yet**.

:::

*Expected:* From version 2026.12.7, the TBox restarts with the old firmware if no data arrives for 15 seconds during the upload.

*Expected:* Before version 2026.12.11, a rejected file can block the next update. Restart the TBox in this case. From version 2026.12.11, you can upload the correct file right away.

![Firmware update](/img/tbox/webserver/Webserver_Firmware.png)

## Console

The console is not in the menu. Open it with `http://<address-of-your-TBox>/console`.

| Command | What it is for |
|:---|:---|
| `help` | List of commands |
| `ping` | Test whether the console responds |
| `scan_bus` | Search for sensors, takes about 10 seconds. When you need it is described under [Search for Sensors](../../installation/overview.md#3-search-for-sensors) |
| `sensor_address` | Sensor addresses. From version 2026.12.7, `Alive: 1` means that the I²C sensor answers and is ready. The channels are counted from 0 to 7 |
| `sensor_value` | All values. From version 2026.12.12, values without a valid measurement are marked with `no valid measurement` |
| `dia_energy` | Number of messages from the energy measurement chip. The error rate shown is not correct |
| `dia_system` | Memory, up to 1 minute old |
| `alarm` | From version 2026.12.7: show active [alarms](./alarms.md) |
| `alarm_ack` | From version 2026.12.7: acknowledge alarms |

### Messages

From version 2026.12.7, the console also shows these messages on its own:

| Message | Meaning |
|:---|:---|
| `S-Box detected, scanning I2C sensors` | The automatic search for I²C sensors starts |
| `Scan of I2C sensors completed` | The search is finished |
| `H-Box connected` | Valid data is arriving from the display |
| `H-Box does not send anymore` | No valid data from the display for 10 seconds |
| `H-Box telegram wrong (checksum or startbyte)` | Faulty data from the display, shown at most once per minute |
| `I2C bus was blocked, released again` | The I²C bus was blocked for a short time and works again |
| `I2C bus is blocked, relays can not be switched. Check S-Box / switch power off` | No relay can be switched, see alarm [E002](./alarms.md) |

![Console](/img/tbox/webserver/Webserver_Console.png)
