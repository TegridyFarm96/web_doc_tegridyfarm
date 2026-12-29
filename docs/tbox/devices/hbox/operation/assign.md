---
title: Assign devices
sidebar_position: 10
description: Telling the panel what is connected where
---

import HBoxStatus from '@site/docs/tbox/devices/hbox/_hbox-status.mdx';

# Assign devices

<HBoxStatus />

The panel detects which boxes are connected. It cannot know what is plugged into a socket, what a sensor measures and where it hangs. You enter that here.

## Sockets

![Assigning sockets](/img/tbox/hbox/assign-plugs.png)

Tap the button of a socket and choose the device. Socket 7 is meant for dimming, but [does not work reliably yet](../../../known-limitations.md#outputs). If a device is listed twice, automation uses the first one.

If a dimmer controls the device, it is still plugged into its socket, because the power comes from there. The panel switches the socket along with the dimmer.

If it says **in use by the automation**, the panel asks before a change. Afterwards you have to let the plant be checked again.

## Pumps and valves

![Assigning pumps and valves](/img/tbox/hbox/assign-water.png)

Each pump gets a task: **Not used**, **Waters** or **Lowers the pH**. Each valve gets a zone from 1 to 5. Without valves the pump waters everything at once, with valves the panel waters the zones one after the other.

You can set up both before the box is connected.

## Sensors

![Assigning sensors](/img/tbox/hbox/assign-sensors.png)

| Question | Why |
|---|---|
| **What does it measure?** | Appears if the panel does not know the reading for certain, for example with analogue sensors |
| **Where is it?** | Decides whether the control may use the sensor |

The current value is shown next to it. Touch a sensor or breathe on it to see which one it is. If you are unsure, choose **I do not know**. The sensor then still shows values but controls nothing.

:::info[No place, no control]

A sensor without a place is never used for climate control. It could be hanging outside.

:::
