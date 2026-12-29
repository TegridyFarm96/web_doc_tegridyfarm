---
title: Actuators
sidebar_position: 3
---

import Status from '@site/docs/tbox/_status.mdx';
import MqttCommands from '@site/docs/tbox/_mqtt_commands.mdx';
import Safety from '@site/docs/tbox/_safety.mdx';

## Overview

The TBox exposes its outputs as MQTT entities for Home Assistant. Every output has its own command topic and state topic.

<Status />

<Safety />

## Outputs

| Hardware No. | Identifier | MQTT Component | Function |
|-------------:|------------|----------------|----------|
| 1–6 | `socket01` – `socket06` | `switch` | Sockets 1–6, on / off |
| 7 | `socket07` | `fan` | Socket 7, in development |
| 8–12 | `pump01` – `pump05` | `switch` | Pumps 1–5, on / off, no dosing. Newer firmware: off after the [maximum run time](../../../devices/pbox/overview.md#maximum-run-time) |
| 13 | `dimmer01` | `light` | Dimmer 1, on / off and brightness from version 2026.12.9. Older versions: only driven with the value from the display |
| 14–16 | `dimmer02` – `dimmer04` | `light` | Dimmers 2–4, on / off and brightness from version 2026.12.9. Older versions: not driven |
| 17–21 | `valve01` – `valve05` | `switch` | Valves 1–5, on / off |

## Topic Structure

```text
homeassistant/<component>/tbox<MAC>/<identifier>/<set|state|config>
```

Example for Socket 1:

```text
homeassistant/switch/tboxAABBCCDDEEFF/socket01/set
homeassistant/switch/tboxAABBCCDDEEFF/socket01/state
homeassistant/switch/tboxAABBCCDDEEFF/socket01/config
```

## Command Payloads

Commands only switch outputs if **External Control (MQTT)** is enabled.

Commands sent to a dimmer only have an effect from version 2026.12.9, which has not been tested on the device yet. Socket 7 has [known faults](../../../known-limitations.md#outputs), and its behavior has not been confirmed on the device.

<MqttCommands />

## State and Discovery

- States are retained and published about every 1.25 seconds.
- Outputs are registered through Home Assistant Discovery after about 1 minute. *Expected:* from version 2026.12.7, within a few seconds after the connection.
- *Expected:* Home Assistant shows no or wrong percentages for the dimmers and the fan. The TBox sends a plain number, but its discovery message announces `value_json.brightness` and `value_json.percentage`.
- There is no offline message. The last states stay visible.

## Example

Switch Pump 1 off:

```text
Topic:
homeassistant/switch/tboxAABBCCDDEEFF/pump01/set

Payload:
OFF
```
