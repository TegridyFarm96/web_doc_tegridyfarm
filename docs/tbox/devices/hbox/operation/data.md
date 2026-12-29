---
title: Data
sidebar_position: 8
description: See whether everything is being stored, and export values as a table
---

import HBoxStatus from '@site/docs/tbox/devices/hbox/_hbox-status.mdx';

# Data

<HBoxStatus />

**Open** next to **Data** in the [settings](./settings.md) leads to this page. Expert mode is not needed.

![Data state and export](/img/tbox/hbox/data.png)

## Data state

The top line sums everything up. The panel checks when you open the page and every 30 seconds after that. It only reads.

| Row | Stands out when |
|---|---|
| **Values** | no value arrived for two minutes, or the last one lies in the future |
| **Last 24 hours** | ten minutes or more are missing in total. Less than that is a normal restart |
| **History** | there are no hourly values yet |
| **Clean-up** | single values are older than four days. Three days is normal |
| **Databases** | one of the files cannot be opened |
| **Last backup** | there is none, the last one failed, or last night's is missing |
| **Free storage** | less than 2 GB is free, red below 1 GB |

A gap does not tell you why values are missing: the panel may have been off, or the control box not connected.

Whether a database is intact inside is not checked by this page but every night by the [backup](./backup.md).

## Exporting values

Choose a period and tap **Export**. The panel writes two tables that Excel and LibreOffice can open:

| File | Content |
|---|---|
| `messwerte.csv` | one row per minute, one column per value, each the average. With **Everything** one row per hour |
| `schaltungen.csv` | one row whenever something changes on a device, as reported by the control box. The start lists what was already running |

Columns carry the names used on the panel. Values that no longer exist today keep their technical name. With the panel set to English, numbers use a point instead of a comma.

:::info[Empty cells]

An empty cell means: no value, or the value was 0 for the whole minute. The history does not keep plain zeros, to save space.

:::

## Where the tables are

Each export gets its own folder with date and time under `tegridy_data/export`. The last ten are kept.

If the system has mounted a USB stick, a copy goes into the folder `TegridyFarm` on the stick. The message at the end tells you whether that worked.
