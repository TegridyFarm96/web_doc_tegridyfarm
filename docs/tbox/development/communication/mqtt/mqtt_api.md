---
title: MQTT API
sidebar_position: 5
---

import Status from '@site/docs/tbox/_status.mdx';
import MqttCommands from '@site/docs/tbox/_mqtt_commands.mdx';

## Overview

This page lists the MQTT topics of the TBox. `<MAC>` is the MAC address of the TBox.

<Status />

## Outputs

```text
homeassistant/<component>/tbox<MAC>/<name>/<set|state|config>
```

| Output | Component | Names |
|--------|-----------|-------|
| Sockets 1–6 | `switch` | `socket01` – `socket06` |
| Socket 7 | `fan` | `socket07` |
| Pumps 1–5 | `switch` | `pump01` – `pump05` |
| Dimmers 1–4 | `light` | `dimmer01` – `dimmer04` |
| Valves 1–5 | `switch` | `valve01` – `valve05` |

| Type | Direction | Content |
|------|-----------|---------|
| `set` | To the TBox | Command |
| `state` | From the TBox | Current state, retained, about every 1.25 seconds |
| `config` | From the TBox | Home Assistant Discovery, after about 1 minute. *Expected:* from version 2026.12.7, within a few seconds after the connection |

## Commands

Commands only switch outputs if **External Control (MQTT)** is enabled. On / off and brightness only have an effect on the dimmers from version 2026.12.9.

<MqttCommands />

## Sensors

```text
homeassistant/sensor/tbox<MAC>/sensor_<number>_<class>/<state|config>
```

State payload:

```text
{"<class>": 23.5}
```

From version 2026.12.12, a value without a valid measurement is sent as `null`, and the capacitive sensors use the component `binary_sensor`:

```text
homeassistant/binary_sensor/tbox<MAC>/sensor_<40|41>_state/<state|config>
```

State messages are retained and published about every 33 seconds. Units and timing are described under [Sensors](./sensors.md).
