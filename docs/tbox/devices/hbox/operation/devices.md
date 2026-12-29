---
title: Devices
sidebar_position: 2
description: Leave devices to automation or switch them by hand
---

import HBoxStatus from '@site/docs/tbox/devices/hbox/_hbox-status.mdx';

# Devices

<HBoxStatus />

This page lists every assigned device with its state and three buttons.

![Devices](/img/tbox/hbox/devices.png)

## What you can do

| Button | Effect |
|---|---|
| **Auto** | Automation switches the device. Without a program it is off |
| **On** | The device runs until you press **Auto** or the [maximum run time](./protection.md#maximum-run-times) is over |
| **Off** | The device stays off even if automation wants it on |
| Minus and plus | Brightness or power in steps of 10 %, only for dimmable devices |

As soon as a device is set by hand, **All to automatic** appears at the top.

## What it says below the name

- **automatic**: A program is responsible for the device.
- **no program**: It is set to **Auto**, but no program switches it.
- **by hand**: You have set it. If the run time is limited, the remaining time is shown.
- **Not responding – please check the connection**: For more than 6 seconds the control box has reported something other than the command.

## Why is it on or off?

Tap the symbol or name of a device. The window **Why?** says in one or two sentences what applies right now, for example the time from the plan, the reading and target of the heater, why no CO₂ is given right now or that you set it by hand. The sentence is true for the moment you tap. The window closes with the X, by tapping the question mark again or anywhere beside it. Explanations can be hidden completely in the [settings](./settings.md).

The sentence comes from fixed rules, not from an AI.

## In expert mode

![Devices in expert mode](/img/tbox/hbox/devices-expert.png)

All outputs appear as well, including unassigned ones. The button with the sliders opens the [detail view](./expert-tools.md#detail-view) of the device.

**Manual mode** pauses **all** programs. The devices stay as they are until you switch them. There is no time limit. After a restart in manual mode all devices are off.
