---
title: MQTT API
sidebar_position: 5
---

import Status from '@site/docs/tbox/_status.mdx';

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
| `config` | From the TBox | Home Assistant Discovery, after about 1 minute |

## Commands

| Payload | Description |
|---------|-------------|
| `ON` | Switch on |
| `OFF` | Switch off |
| `0` – `100` | Whole number as setpoint. Brightness has no effect on the dimmers |

Commands only have an effect if **External Control (MQTT)** is enabled.

:::danger[An empty message switches the output ON]

Never publish an empty payload or any other text to a `set` topic. Clearing a retained message on a `set` topic also publishes an empty payload.

:::

## Sensors

```text
homeassistant/sensor/tbox<MAC>/sensor_<number>_<class>/<state|config>
```

State payload:

```text
{"<class>": 23.5}
```

State messages are retained and published about every 33 seconds. Units and timing are described under [Sensors](./sensors.md).
