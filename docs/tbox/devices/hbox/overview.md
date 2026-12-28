---
title: HBox
sidebar_position: 1
description: The display of the TBox.
---

import Status from '@site/docs/tbox/_status.mdx';

# HBox

The HBox is the display of the TBox. According to the firmware, it shows values and states and operates the outputs. This still has to be confirmed on the device.

<Status />

## Operating the Outputs

In standard mode, you operate the outputs on the display. If **External Control (MQTT)** is ticked on the [MQTT page](../tbox/webserver.md#mqtt), you operate them through MQTT instead.

Dimmer 1 uses the value from the display. Brightness sent through MQTT has no effect.
