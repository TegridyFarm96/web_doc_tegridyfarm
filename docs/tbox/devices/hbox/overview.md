---
title: HBox
sidebar_position: 1
description: The touch display that shows, controls and automates the TBox.
---

import HBoxStatus from '@site/docs/tbox/devices/hbox/_hbox-status.mdx';
import Status from '@site/docs/tbox/_status.mdx';
import Safety from '@site/docs/tbox/_safety.mdx';

# HBox

The HBox is the 7-inch touch display of the TBox. It shows readings and states, switches the outputs and runs the automation for light, air, climate, watering, CO₂ and pH.

![Start page of the HBox with readings and devices](/img/tbox/hbox/overview.png)

<HBoxStatus />

Which board and firmware each function needs is listed under [Versions and Compatibility](../../versions.md#hbox).

<Safety />

## How HBox and TBox Work Together

1. The **TBox** measures and switches. A cable connects it to the HBox.
2. The **HBox** calculates every 500 ms which outputs should be on and sends this to the TBox.
3. **Programs made of blocks** define what is calculated. When you start a plant, the HBox creates these programs itself.
4. If you set a device **by hand**, that takes priority. Pumps, valves, CO₂, heater and humidifier then only run for a [limited time](./operation/protection.md#maximum-run-times).

Automatic control, timers and alarms run in the HBox. The TBox firmware itself has no active automation, see [Known Limitations](../../known-limitations.md#not-active-yet).

## First Steps

| You want to | Page |
|---|---|
| connect the HBox | [Hardware](./hardware.md) |
| tell it what is plugged in where | [Assign devices](./operation/assign.md) |
| start a plant | [Plant](./operation/plant.md) |
| switch a device by hand | [Devices](./operation/devices.md) |
| understand a message | [Messages and Limits](./operation/messages.md) |
| back up your data | [Backups](./operation/backup.md) |

## Operating the Outputs Through MQTT

In standard mode, the TBox follows the display. If **External Control (MQTT)** is ticked on the [MQTT page](../tbox/webserver.md#mqtt), you operate the outputs through MQTT instead. According to the TBox firmware, the commands of the HBox, including its automation, then have no effect on them.

**Dimmers:** From version 2026.12.9 of the TBox firmware, on / off and brightness of all four dimmers follow the same rule. This has not been tested on the device yet. With older versions, only dimmer 1 is driven, always with the value from the display, and on / off has no effect.

**Socket 7:** Switched on from the display, it always gets 100 %, whatever value is set. When you switch it off, TBox firmware before 2026.12.9 still sends a setpoint of 10 %. Before version 2026.12.10, the socket may not switch off at all. See [Known Limitations](../../known-limitations.md#outputs).

<Status />

## Interface

The [Serial Interface HMI](../../development/communication/serial/hmi/overview.md) section describes the telegrams between HBox and TBox. With version 2.21, the HBox does not evaluate all fields yet, see [Known Limitations](../../known-limitations.md#hbox-display).
