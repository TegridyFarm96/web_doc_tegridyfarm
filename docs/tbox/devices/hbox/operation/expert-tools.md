---
title: Tools for experts
sidebar_position: 12
description: Names, limits, recipe catalogue, costs, advanced Wi-Fi and system
---

import HBoxStatus from '@site/docs/tbox/devices/hbox/_hbox-status.mdx';

# Tools for experts

<HBoxStatus />

You reach these pages through the tiles of the [expert page](./expert.md).

## Sensors and devices

![List of sensors and devices](/img/tbox/hbox/names.png)

Each line is a reading, a contact or a device. Below it is the internal name.

| Button | Effect |
|---|---|
| Unit | changes the unit shown. The value is not converted |
| **Name** | your own name with up to 24 characters. Empty means: default name |
| **Hide** / **Show** | removes the entry from the overview or brings it back |
| Slider symbol | opens the [detail view](#detail-view) |

## Detail view

![Detail view of a sensor](/img/tbox/hbox/faceplate.png)

The detail view belongs to one reading or one device. Depending on the kind, it has different tabs:

| Tab | Content |
|---|---|
| Overview | current value, last message, limits. For devices target and actual state |
| Limits | four limits: two low, two high, each a warning or an alarm. Not for devices that only report on or off |
| Level | analogue sensors only: voltage range and height of the tank |
| Calibration | pH only: guides you through three solutions with pH 9.18, 4.06 and 7.00 |
| Setup | position of the sensor, kind of contact or type of device |

Changes only take effect with the apply button.

### pH calibration

1. Start the calibration. From now on the pH sensor counts as not OK for control: the doser adds no pH-down, a running dose stops.
2. Put the probe into pH 9.18, 4.06 and 7.00 one after the other. Each value only counts once it has varied by at most 5 mV for 10 seconds. Otherwise the wait starts again.
3. The panel checks the three values: 9.18 and 4.06 must be at least 100 mV apart, 7.00 must lie between them. If something is wrong it sends nothing and says why.
4. Only with “Send to control box” does the panel store the values and send them to the control box. Then the doser works again.

Leaving the page before that cancels: nothing is stored, control carries on. If the page stays open, the panel releases control after 30 minutes anyway.

## Messages and limits

![All limits as a list](/img/tbox/hbox/limits.png)

All active limits in one list. Tapping opens the detail view of the reading. You create new limits through [Sensors and devices](#sensors-and-devices). When a limit becomes an alarm is described under [Alarms and warnings](./messages.md).

## Recipe catalogue

The catalogue shows all strains with details. The hardware button shows which devices the panel has found for a recipe. The create button leads through three steps: your tent, what the panel should control, preview. Only **Create draft** in the last step saves the programs as a draft.

For a normal start the [Plant](./plant.md) page is enough. It uses the same data.

## Energy and costs

| Field | Origin |
|---|---|
| Power, consumption, voltage, current | measured by the socket box |
| Electricity price, water price, yield | entered by you |
| Energy costs | consumption times electricity price |
| Costs per gram | total costs divided by the yield |
| Total water | stays at 0, because the panel does not calculate the amount of water yet |

## Advanced Wi-Fi

Here you give the panel a fixed IP address or set up the Wi-Fi of the control box. For a simple Wi-Fi connection, [Settings](./settings.md#connecting-to-wi-fi) is enough.

## System

| Entry | Purpose |
|---|---|
| **Control cycle** | cycle, average and longest calculation time |
| **Missed cycles** | should be 0 or hardly rise |
| **Last error** | last error of the control thread |
| **Control box** | when the last telegram arrived |
| **Load**, **Memory**, **Free storage** | state of the panel |
| **Stored values** | size of the stored readings |
| **Panel running for** | time since the last restart |
| **Last backup** | when the data was last backed up |

**Backups** opens the page for [backing up and restoring](./backup.md).

**Exit program** stops automation and switches all outputs off.
