---
title: Alarms
sidebar_position: 5
description: What is going on, since when, and has anyone seen it?
---

import HBoxStatus from '@site/docs/tbox/devices/hbox/_hbox-status.mdx';

# Alarms

<HBoxStatus />

![Alarms page, history](/img/tbox/hbox/alarms.png)

## What you see

Each entry says in one sentence what is going on: which reading, whether too high or too low, the measured value and the limit. Below it says since when, whether it still exists and whether someone has seen it.

| Symbol | Meaning |
|---|---|
| Red triangle | Alarm, still exists |
| Orange triangle | Warning, still exists |
| Grey tick | over |

## What you can do

| Button | Effect |
|---|---|
| **Current** | messages that still exist or have not been seen yet |
| **History** | the last 60 entries |
| **Mark all seen** | marks all as seen |

**Mark all seen** does not remove a cause. If an alarm still exists, it stays in the list and in the header until the value is right again.
