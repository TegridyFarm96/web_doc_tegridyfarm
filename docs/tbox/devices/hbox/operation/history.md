---
title: History
sidebar_position: 4
description: Readings and devices as a chart
---

import HBoxStatus from '@site/docs/tbox/devices/hbox/_hbox-status.mdx';

# History

<HBoxStatus />

History shows one reading over time and, if you like, a second one or a device with it.

![Temperature over one day](/img/tbox/hbox/history.png)

## What you can do

| Control | Effect |
|---|---|
| Name of the reading at the top | choose another reading |
| **Compare** | add a second reading or a device |
| Time range at the bottom | 1 hour to 1 year |
| Arrows | one time range back or forward |
| **Now** | back to the live view |
| Tap into the chart | value and time at this spot |
| Tap, then choose a shorter range | zoom in at exactly this spot |

## What the chart shows

- **Curve:** the mean. For longer ranges a light band shows the smallest and largest value.
- **Horizontal dashed lines:** enabled limits, orange for warning, red for alarm.
- **Fine dashed line:** the target of the plant, separate for day and night.
- **Grey area:** night, meaning light off.
- **Line below the chart:** smallest value, mean and largest value, with the time.

Target and night only appear when a plant is running and the range is at most one week.

## Comparing with a device

![Temperature and heater compared](/img/tbox/hbox/history-compare.png)

This shows whether a device has an effect: below the curve you see when it was running. The line underneath gives the run time and the number of times it switched on.
