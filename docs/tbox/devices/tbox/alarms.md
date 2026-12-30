---
title: Alarms
sidebar_position: 2.5
description: Alarm numbers of the TBox, what they mean and how to acknowledge them.
---

import Status from '@site/docs/tbox/_status.mdx';

# Alarms

From version **2026.12.7**, the TBox reports some faults as alarms. This has **not been tested on the device yet**.

<Status />

:::warning[Alarms are only messages]

An alarm **never switches an output**. It only appears in the [console](./webserver.md#console), not on the HBox and not in Home Assistant. The HBox has its own [alarms](../hbox/operation/alarms.md).

:::

## Show and Acknowledge

1. Open the [console](./webserver.md#console).
2. Type `alarm` to see all active alarms. `still present` means that the cause still exists.
3. Fix the cause.
4. Type `alarm_ack` to acknowledge the alarms.

An alarm stays active until you acknowledge it, even if the cause is gone. As long as the cause exists, it cannot be acknowledged. A restart of the TBox clears the list, but a cause that still exists can trigger a new alarm.

## Alarm List

| Number | Meaning | What you can do |
|:---|:---|:---|
| E001 | The SBox was connected and does not answer anymore. There is no alarm if no SBox was connected since the start | Check the cable to the SBox |
| E002 | The I²C bus is blocked. **No relay can be switched**, and a running pump keeps running | Disconnect the TBox from power, then check the SBox and its sensors |
| E003 | The relay chip (MCP23017) could not be set up at startup. The TBox tries again every 5 seconds | If the alarm stays, disconnect the TBox from power |
| E011–E018 | I²C sensor 1–8 does not answer anymore, after 3 failed attempts in a row. Newer versions also report [sensors without values](#sensors-without-values) | Check the sensor and its cable |
| E021–E025 | 1-Wire sensor (DS18B20) 1–5 does not answer anymore, after 3 failed attempts in a row | Check the sensor and its cable |
| E031–E035 | Pump 1–5 was stopped by the [maximum run time](../pbox/overview.md#maximum-run-time) | Check why the pump ran for so long |

The command `sensor_address` counts the I²C channels from 0 to 7. Alarm E011 therefore belongs to channel 0.

If the relay chip fails **during operation**, for example because of a voltage drop, E003 is not reported.

## Sensors without Values

Alarms E011–E018 also appear in these cases:

- **From version 2026.12.12:** a BME280 or BME680 answers, but its type cannot be recognized.
- **From version 2026.12.13:** a sensor answers, but delivers no new values for 60 seconds. After the start of the sensor, the limit is 180 seconds, because some sensors need time to warm up.

What happens to the last value is described under [When a Sensor Fails](../sbox/overview.md#when-a-sensor-fails).
