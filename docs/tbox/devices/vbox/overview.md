---
title: VBox
sidebar_position: 1
description: Connect valves, a fill level sensor and capacitive sensors to the TBox.
---

import Status from '@site/docs/tbox/_status.mdx';
import Safety from '@site/docs/tbox/_safety.mdx';

# VBox

The VBox (valve box) connects up to **5 valves**, **one analog fill level sensor** and **2 capacitive sensors** to the TBox.

<Status />

Which board and firmware each function needs is listed under [Versions and Compatibility](../../versions.md#vbox).

<Safety />

## Valves

Valves are only switched **on and off**. The **I/O Status** page also lists a "Valve 06", which does not exist.

## Fill Level

The fill level is shown in **liters and percent**. Enter the data of your sensor and tank on the [VBox page](../tbox/webserver.md#vbox). The fill level does not protect against overflow.

:::warning[An open input looks like an empty tank]

If the sensor is not connected or its cable is broken, the TBox shows **0 L**. It cannot tell this apart from an empty tank.

:::

- Before version 2026.12.12, the level is shown about 5 % too high.
- The input measures up to about **9.5 V**. A sensor with 0–10 V therefore does not reach its full range.
- From version 2026.12.12, there is no value if the voltage, range, height or volume is set to 0.

## Capacitive Sensors

Capacitive sensors report **on or off**. On the [VBox page](../tbox/webserver.md#vbox), select the type that matches your sensor:

- **NC** (normally closed): default for sensor 1
- **NO** (normally open): default for sensor 2

*Expected:* Before version 2026.12.12, these sensors do not appear in Home Assistant. From that version, they are registered as binary sensors, see [Home Assistant](../../home-assistant.md#after-an-update-to-20261212-or-newer).

## Connector to the TBox

The VBox V1.3 is connected through a 12-pin M12 connector. This pinout of connector J4 **on the VBox** was taken from the schematic and has not been measured on a device:

| Pin | Signal |
|----:|:---|
| 1 | GND |
| 2 | Valve 1 |
| 3 | Valve 2 |
| 4 | Valve 3 |
| 5 | Valve 4 |
| 6 | Valve 5 |
| 7 | FeedbackLoop |
| 8 | 5 V |
| 9 | +24 V |
| 10 | Fill level sensor, analog |
| 11 | Capacitive sensor PRS2 |
| 12 | Capacitive sensor PRS1 |

:::warning[Mirrored pin numbers]

The [valve connector on the TBox](../tbox/hardware.md#valve-connector) numbers the same signals in a different order. It is not clear yet whether the cable is crossed or whether only the numbering of the parts differs. Do not make your own cable from these tables: a wrong connection can put 24 V on a signal pin.

:::
