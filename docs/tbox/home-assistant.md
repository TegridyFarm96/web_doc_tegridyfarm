---
title: Home Assistant
sidebar_position: 2.3
description: Connect the TBox to Home Assistant through MQTT and switch its outputs.
---

import Status from '@site/docs/tbox/_status.mdx';
import Safety from '@site/docs/tbox/_safety.mdx';

# Home Assistant

The TBox connects to Home Assistant through **MQTT**. Its outputs and sensors are added there automatically.

<Status />

<Safety />

## Connect the TBox

1. In Home Assistant, set up an MQTT broker, for example the **Mosquitto broker** add-on, and the **MQTT** integration.
2. Open the **MQTT** page of the TBox. Enter the address of the broker, the port (normally `1883`), the user and the password.
3. Tick **External Control (MQTT)** if you want to switch outputs from Home Assistant. Without the tick, its commands have no effect.
4. Tap **Apply**. Have your details ready: the page reloads every minute and discards unsaved entries.

The **MQTT-Thing** field does not change the MQTT topics.

## Be Patient the First Time

- The **outputs** appear after about 1 minute.
- The **sensors** follow one by one, at most one per minute. *Expected:* it takes more than 20 minutes until all of them are listed.

Outputs are updated about every 1.25 seconds, sensors about every 33 seconds.

## What You See

| Output | In Home Assistant | Function |
|:---|:---|:---|
| Sockets 1–6 | Switch | On / off |
| Socket 7 | Fan | In development, not confirmed on the device |
| Pumps 1–5 | Switch | On / off, no dosing |
| Valves 1–5 | Switch | On / off |
| Dimmers 1–4 | Light | Only dimmer 1 is driven, with the value from the display. Brightness from Home Assistant has no effect |

Sensor values use the units °C, %, hPa, lx, ppm, L, kWh, W, A and V. The fill level in % appears as **battery**.

*Expected:* The capacitive sensors do not appear, and the percentages shown for the dimmers and the fan are not correct.

:::warning[Old values stay visible]

The TBox does not report when it goes offline. Home Assistant then keeps showing the **last values** as if they were current. Do not rely on them as your only protection against damage.

:::

## Send Your Own Commands

You only need this if you use another MQTT program or send MQTT messages in your own automations.

Commands go to the `set` topic of an output, for example for pump 1:

```text
homeassistant/switch/tbox<MAC>/pump01/set
```

Send only `ON`, `OFF` or a whole number from `0` to `100`. To switch something off, use `OFF`.

:::danger[An empty message switches the output ON]

Never send an empty message or any other text to a `set` topic. An empty message **switches the output on**, including pumps and valves. Deleting a retained message in an MQTT program also sends an empty message.

:::

All topics and names are listed in the [MQTT reference](./development/communication/mqtt/mqtt_api.md).
