---
title: Messages and Limits
sidebar_position: 6
description: Where messages come from, when they appear and when they go
---

import HBoxStatus from '@site/docs/tbox/devices/hbox/_hbox-status.mdx';

# Messages and Limits

<HBoxStatus />

Messages have two sources: limits that you set, and automation itself.

## Limits

There are up to four limits per reading: two downwards and two upwards. Each is either a warning or an alarm. They are set under [Sensors and devices](./expert-tools.md#sensors-and-devices).

| Limit | Appears | Goes |
|---|---|---|
| upwards | the value reaches or exceeds the limit | the value is below it by the margin |
| downwards | the value reaches or falls below the limit | the value is above it by the margin |

The margin (hysteresis) prevents a message from constantly appearing and disappearing when the value hovers around the limit. Limits are checked with every new reading, at most once per second.

Limits only report. They do not switch any device.

Devices that only report on or off have no limits: sockets 1 to 6, pumps and valves. Old entries for them no longer count.

Below each message a third line says what it means or what to do. You can hide this in the [settings](./settings.md).

## Messages from automation

| Number | Type | Meaning |
|---|---|---|
| 9101 | Alarm | Far too hot, the exhaust runs at full power |
| 9102 | Warning | The target cannot be reached with the current intake air |
| 9103 | Warning | A planned climate sensor gives no valid reading, the schedule applies |
| 9104 | Alarm | A program could not be run, or two wanted to switch the same device |
| 9105 | Warning | The phase change failed, the old phase keeps running |
| 9106 | Warning | The doser has reached its daily limit and the reading is still off. Clears at midnight |
| 9107 | Warning | Watering has been blocked for at least a minute: tank empty or level missing |
| 9108 | Warning | The automatic backup has been missing for two nights. Clears with the next one |
| 9109 | Warning | For 10 seconds the control box has reported something other than what was switched for a device. Clears only once the same command works again |
| 9110 | Warning | The pH sensor has not been calibrated for three months. Clears once the calibration has been sent |
| 9111 | Warning | The program crashed and was restarted. It is over at once but stays listed until you have seen it |
| 9112 | Alarm | A plant should be running, but automation is off. Clears as soon as it runs again |
| 9113 | Alarm | The controller is stuck: no control cycle has finished for 30 seconds. Clears with the next finished cycle |
| 9114 | Alarm | Custom programs should have continued after the start, but their check failed. Clears as soon as something runs again |

Warning 9108 appears one hour after the second missed night. After the panel is switched on it waits up to 70 minutes, because the panel first catches up on the backup. Details under [Backups](./backup.md).

Warning 9110 only exists if the control box reports a pH sensor. If the panel knows of no calibration, the three months count from the day it first sees the sensor. If the sensor drops out for less than ten minutes, the warning stays.

Alarm 9112 appears after a restart with damaged programs and after restoring a backup while automation stays off. The overview then shows an alarm as well.

If the controller is stuck (9113), no more commands go to the control box. What the box then does with its outputs has not been checked here. Alarm 9114 does not appear if you stop custom programs yourself. At the start, the panel checks programs for damage only if they are saved as a package.

Warning 9109 checks the output of the control box, not the device behind it. It very probably does not notice a broken pump or a pulled plug. Devices that run for less than 10 seconds, such as dosing pumps, go unnoticed too. Without fresh data from the control box the panel does not check.

## The sentence in the header

The panel sums up its state in one sentence. It only ever shows the most important thing. The order:

1. **No connection to the control box**
2. an existing alarm
3. **Controller fault**
4. an existing warning
5. **Device does not respond**
6. **Manual mode**
7. **Time to harvest** when the plan has ended
8. **Harvest time is near** three days before the end
9. **Devices set by hand**
10. **Everything is fine**
11. **Ready** if nothing is running yet

## How long messages stay

- **Current** lists everything that still exists or has not been seen yet. Finished messages disappear there after a day.
- **History** shows the last 60 entries.
- Finished messages are deleted after a year.

Messages only appear on the screen. The panel sends no notifications and makes no sound.
