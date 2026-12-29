---
title: Backups
sidebar_position: 13
description: Back up every night, back up by hand and restore an earlier state
---

import HBoxStatus from '@site/docs/tbox/devices/hbox/_hbox-status.mdx';

# Backups

<HBoxStatus />

You reach this page with the button **Backups** on the [System](./expert-tools.md#system) page.

![List of backups](/img/tbox/hbox/backup.png)

## What is backed up

Every night at 3:30 the panel backs up all its data: settings, assignments, programs, the running plant, alarms, readings and history. If it was off at night, it catches up about ten minutes after the start. The controller keeps running meanwhile.

The last seven nights and the last five manual backups are kept. **Back up now** creates one, for example before larger changes to the programs.

If the backup is missing two nights in a row, warning 9108 appears under [Alarms](./alarms.md). It clears with the next automatic backup. A manual one protects your data but does not clear the warning, because the automatic backup is still not working.

The program itself and the Wi-Fi of the panel are not included.

:::warning[On the same storage]

The backups are on the panel. Only a copy on another device helps against failed storage.

:::

## Restoring

![Choice when restoring](/img/tbox/hbox/backup-restore.png)

| Choice | What happens |
|---|---|
| **Settings and programs only** | Settings, programs, alarms and the state of the plant come from the backup. Readings and history stay |
| **Restore everything** | Everything comes from the backup. Whatever was measured afterwards disappears from the history |

The panel checks the backup first. If it is damaged, nothing is changed. Otherwise the panel switches all outputs off and restarts the program.

After that the automation stays off until you answer. First check that the [assignment](./assign.md) still matches what is really connected. If plugs were moved since the backup, the wrong device would be switched.

Devices that were permanently switched on by hand at the time of the backup stay off as well. Devices switched off by hand stay off.

| Answer | Effect |
|---|---|
| **Continue automation** | The programs continue at once |
| **Leave it off for now** | Everything stays off. The automation resumes at the next program start |

The state from before restoring stays on the panel until two newer ones have been added.
