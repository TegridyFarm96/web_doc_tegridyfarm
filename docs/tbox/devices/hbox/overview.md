---
title: HBox
sidebar_position: 1
description: The display of the TBox.
---

import Status from '@site/docs/tbox/_status.mdx';

# HBox

The HBox is the display of the TBox. According to the firmware, it shows values and states and operates the outputs. This has not been verified on the device.

<Status />

Which board and firmware each function needs is listed under [Versions and Compatibility](../../versions.md#hbox).

## Operating the Outputs

In standard mode, you operate the outputs on the display. If **External Control (MQTT)** is ticked on the [MQTT page](../tbox/webserver.md#mqtt), you operate them through MQTT instead.

Dimmer 1 uses the value from the display. On / off has no effect on the dimmers, and neither has brightness sent through MQTT.

When you switch **socket 7** off on the display, the TBox still sends a setpoint of 10 %. See [Known Limitations](../../known-limitations.md#outputs).
