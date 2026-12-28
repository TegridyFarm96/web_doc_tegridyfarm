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

<Safety />

## Valves

Valves are only switched **on and off**. The **I/O Status** page also lists a "Valve 06", which does not exist.

## Fill Level

The fill level is shown in **liters and percent**. Enter the data of your sensor and tank on the [VBox page](../tbox/webserver.md#vbox). The fill level does not protect against overflow.

## Capacitive Sensors

Capacitive sensors report **on or off**. On the [VBox page](../tbox/webserver.md#vbox), select the type that matches your sensor:

- **NC** (normally closed): default for sensor 1
- **NO** (normally open): default for sensor 2

*Expected:* These sensors do not appear in Home Assistant.
