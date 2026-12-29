---
title: Start Page
sidebar_position: 1
description: The start page at a glance
---

import HBoxStatus from '@site/docs/tbox/devices/hbox/_hbox-status.mdx';

# Start Page

<HBoxStatus />

The start page answers one question: is everything fine?

![Overview](/img/tbox/hbox/overview.png)

## What you see

| Area | Content | Tap |
|---|---|---|
| Header | State in one sentence, date, time, button **Normal** or **Expert** | The button switches to [expert mode](./expert.md) |
| Bar at the top | The same state in more detail. Green: good. Orange: warning. Red: alarm | **View** leads to the matching page |
| **Plant** | Strain, phase, progress, day. After the end of the plan **Time to harvest** | opens [Plant](./plant.md) |
| Readings | Up to six tiles with value and curve of the last 6 hours | opens [History](./history.md) with this value |
| Devices at the bottom | Up to seven devices with their state | opens [Devices](./devices.md) |

If there are more than six readings, **More values** pages on.

## What the colours and symbols mean

- **Tile with orange or red border:** The value has crossed a warning or alarm limit.
- **Dash instead of a number:** There is currently no valid value for this sensor.
- **Green device:** It is running. Grey: it is off. Orange: it does not respond to the command.
- **Small hand on the device:** It is set by hand, automation does not switch it.
