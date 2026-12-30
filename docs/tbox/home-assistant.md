---
title: Home Assistant
sidebar_position: 2.3
description: Connect the TBox to Home Assistant through MQTT and switch its outputs.
---

import Status from '@site/docs/tbox/_status.mdx';
import MqttCommands from '@site/docs/tbox/_mqtt_commands.mdx';
import Safety from '@site/docs/tbox/_safety.mdx';

# Home Assistant

The TBox connects to Home Assistant through **MQTT**. Its outputs and sensors are added there automatically.

<Status />

Which board and firmware each function needs is listed under [Versions and Compatibility](./versions.md).

<Safety />

## Connect the TBox

1. In Home Assistant, set up an MQTT broker, for example the **Mosquitto broker** add-on, and the **MQTT** integration.
2. Open the **MQTT** page of the TBox. Enter the address of the broker, the port (normally `1883`), the user and the password.
3. Tick **External Control (MQTT)** if you want to switch outputs from Home Assistant. Without the tick, its commands switch nothing, but the TBox remembers them and carries them out as soon as you set the tick. With the tick, commands from the display switch nothing.
4. Tap **Apply**. Have your details ready: the page reloads every minute and discards unsaved entries.

The **MQTT-Thing** field does not change the MQTT topics.

## Be Patient the First Time

- The **outputs** appear after about 1 minute. *Expected:* from version 2026.12.7, they appear within a few seconds after the connection.
- The **sensors** follow one by one, at most one per minute. *Expected:* it takes more than 20 minutes until all of them are listed.

Outputs are updated about every 1.25 seconds, sensors about every 33 seconds.

## What You See

| Output | In Home Assistant | Function |
|:---|:---|:---|
| Sockets 1–6 | Switch | On / off |
| Socket 7 | Fan | In development, with [known faults](./known-limitations.md#outputs) |
| Pumps 1–5 | Switch | On / off, no dosing. Newer firmware: off after the [maximum run time](./devices/pbox/overview.md#maximum-run-time) |
| Valves 1–5 | Switch | On / off |
| Dimmers 1–4 | Light | From version 2026.12.9: on / off and brightness. With older versions, only dimmer 1 is driven, with the value from the display, and commands from Home Assistant have no effect |

Sensor values use the units °C, %, hPa, lx, ppm, L, kWh, W, A and V. Newer sensors add further units, see [Sensors](./development/communication/mqtt/sensors.md#units). The fill level in % appears as **battery**.

*Expected:* The percentages for the dimmers and the fan are missing or not correct. Before version 2026.12.12, the capacitive sensors do not appear.

:::warning[Old values stay visible]

The TBox does not report when it goes offline. Home Assistant then keeps showing the **last values** as if they were current. Do not rely on them as your only protection against damage.

If a single sensor fails, Home Assistant should show **unknown** from version 2026.12.12. With older versions, the last value of an I²C sensor stays here too.

:::

:::warning[Outputs stay on if MQTT fails]

If the connection fails while **External Control (MQTT)** is ticked, the outputs keep their last state, and the display cannot switch them off. Only pumps stop after their [maximum run time](./devices/pbox/overview.md#maximum-run-time), with the newer firmware.

:::

## After an Update to 2026.12.12 or Newer

Some entries get a new name. The old ones do not disappear by themselves, so delete them **once**:

| Old entry | Where to delete it | New entry |
|:---|:---|:---|
| Capacitive sensors: topics with `sensor_40_` and `sensor_41_` below `homeassistant/sensor/` | In the MQTT broker, for example with an MQTT program | Two binary sensors with `ON` and `OFF` |
| SGP40 and BME680: entries that end in `_aqi` | In Home Assistant | SGP40: **VOC raw signal**, BME680: **gas resistance** |

Only delete these `sensor` topics. Never send an empty message to a `set` topic, see [Send Your Own Commands](#send-your-own-commands).

**Energy yesterday** shows **unknown** until the first change of day after an update to version 2026.12.14 or newer.

## Send Your Own Commands

You only need this if you use another MQTT program or send MQTT messages in your own automations.

Commands go to the `set` topic of an output, for example for pump 1:

```text
homeassistant/switch/tbox<MAC>/pump01/set
```

<MqttCommands />

All topics and names are listed in the [MQTT reference](./development/communication/mqtt/mqtt_api.md).
