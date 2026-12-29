---
title: TBox
sidebar_position: 1
description: What the TBox measures, what it switches and how you operate it.
---

import Status from '@site/docs/tbox/_status.mdx';
import Safety from '@site/docs/tbox/_safety.mdx';

# TBox

The TBox is the central unit. It reads the connected sensors, measures power and energy, and switches sockets, pumps and valves.

<Status />

Which board and firmware each function needs is listed under [Versions and Compatibility](../../versions.md#tbox).

<Safety />

## What It Can Do

- Measure its housing temperature, power, voltage, current and energy
- Read sensors on the [SBox](../sbox/overview.md), [PBox](../pbox/overview.md) and [VBox](../vbox/overview.md)
- Switch outputs from the display or through MQTT
- Show values and settings in the [browser](./webserver.md)
- Exchange data with [Home Assistant](../../home-assistant.md)

Timers, automatic control, recipes and clouds are **not active**. From version 2026.12.7, the TBox reports some faults as [alarms](./alarms.md) in the console.

## Outputs

| Output | Function |
|:---|:---|
| 6 switched sockets | On / off |
| 5 pumps (PBox) | On / off, no dosing. Newer firmware: off after the [maximum run time](../pbox/overview.md#maximum-run-time) |
| 5 valves (VBox) | On / off |
| Dimmer 1 | Driven with the value from the display. On / off and brightness through MQTT have no effect |
| Dimmers 2–4 | Planned, not driven yet |
| Socket 7 (adjustable) | In development, with [known faults](../../known-limitations.md#outputs) |

Observe the electrical limits under [Hardware](./hardware.md#power-outputs).

## Operating Modes

Only the tick at **External Control (MQTT)** on the [MQTT page](./webserver.md#mqtt) decides who switches the sockets, pumps and valves:

| External Control (MQTT) | Who switches | Without effect |
|:---|:---|:---|
| Not ticked (default) | The display | Commands through MQTT, for example from Home Assistant |
| Ticked | MQTT, for example Home Assistant | Commands from the display |

- The TBox saves this setting.
- Commands sent through MQTT without the tick are remembered. They take effect as soon as you set the tick.
- **Exception:** The brightness of dimmer 1 always comes from the display.
- If the side that switches fails, the outputs **keep their last state**, see [Known Limitations](../../known-limitations.md#outputs).

## Status LED

"WLED" on the TBox only means a blinking green status LED. It has nothing to do with the WLED software for LED strips.
