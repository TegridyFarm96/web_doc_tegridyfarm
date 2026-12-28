---
title: Known Limitations
sidebar_position: 2.6
description: What the TBox cannot do yet and what to watch out for.
---

import Status from '@site/docs/tbox/_status.mdx';
import Safety from '@site/docs/tbox/_safety.mdx';

# Known Limitations

The TBox is still in development. This page lists what does not work yet or behaves differently than you might expect.

<Status />

<Safety />

## Not Active Yet

Timers, automatic control, recipes, clouds and alarms are not active.

## Sensors

- **The sensor bus can fail.** According to the developer, this can happen with many I²C sensors and lasts until the TBox has been disconnected from power. The cause is being investigated. *Expected:* outputs then stay in their last state.
- **A search is needed after every restart.** Run [`scan_bus`](./installation/overview.md#3-search-for-sensors) again.
- **1-Wire sensors 4 and 5** show the value of sensor 3.
- **pH and the two analog inputs of the SBox** are not read.
- **All sensors on the SBox together** may only draw [50 mA](./devices/sbox/overview.md#sensor-ports).
- Some sensors are [found but deliver no values](./devices/sbox/overview.md#found-but-no-values).

## Energy Values

- **Energy yesterday** shows the total up to yesterday, not the consumption of that day.
- Below **0.1 W**, the last electrical values stay on display.
- The energy counter cannot be reset.

## Web Pages

- **I/O Status** shows wrong units from the third sensor value on. It also lists a **Valve 06** that does not exist.
- **Sensor Box** always shows 1-Wire and analog sensors as offline.
- **MQTT** and **Sensor Box** reload every minute. Unsaved entries are lost.
- **PBox:** Saving currently sets all pump flow rates to 0. After a restart they are back to 90 ml/min.
- *Expected:* The TBox can hang briefly while its own Wi-Fi network is open or when the MQTT broker cannot be reached.

## Home Assistant

- There is no offline message, so old values stay visible.
- Brightness from Home Assistant has no effect.
- *Expected:* Capacitive sensors do not appear, and the percentages of dimmers and fan are not correct.

## Open Questions

These points still have to be clarified:

- Does an SCD40 deliver CO₂ values on the device?
- What does socket 7 do on the device?
- Fill levels and capacitive sensors appear even without a PBox or VBox. Is this intended?
- How is the cable between TBox and VBox wired? The two connectors [number their pins differently](./devices/vbox/overview.md#connector-to-the-tbox).
- Which [board versions](./devices/tbox/hardware.md#board-versions) have been tested with the current firmware?
- Have the SHT30 and BME280 been tested on the SBox? There is no record of it.
