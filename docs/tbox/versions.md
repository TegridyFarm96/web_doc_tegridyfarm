---
title: Versions and Compatibility
sidebar_position: 2.5
description: Which board and firmware version of the TBox each function and sensor needs.
---

import Scd40 from '@site/docs/tbox/_scd40.mdx';

# Versions and Compatibility

This page shows which board and which firmware a function or sensor needs. It only covers the latest version of each board.

{/*
  Adding a new version:
  - New board: change the version under "Boards". Under "Functions", change "From board" only for functions that need the new board.
  - New firmware: add new functions with that version under "From firmware". Leave existing rows as they are.
  - Firmware that is not released yet: describe it under "Working Versions" and mark its number with * in the tables.
  - Set a status to "Works" only after a test on the device that the developer has confirmed. Code alone means "Not yet checked".
*/}

## Boards

These are the latest designs according to the KiCad files:

| Board | Latest version |
|:---|:---|
| TBox (Main PCB) | V2.6 |
| TBox_Side (Side PCB) | V2.6 |
| SBox | V1.3 |
| PBox | V2.1 |
| VBox | V1.3 |
| HBox | V2.0 |

## Functions

| Status | Meaning |
|:---|:---|
| **Works** | Tested on the device, according to the developer |
| **Not yet checked** | Included in the firmware, but there is no documented test on the device |
| **Not supported** | Does not work with the versions listed on this page |

With the **TBox V2.6**, the developer has tested the **SBox with sensors** (without SCD40), the **PBox with pumps** and the **VBox with valves** on the device. The firmware version used for this was **not recorded**. **Works** only applies to these general functions, not to single sensors, alarms or the maximum run time of the pumps.

- **From board** names the versions this overview is based on.
- **From firmware** starts with **2026.08.1**, the first firmware that names the TBox V2.6. Some functions already existed before that.
- Versions marked with **\*** are [working versions](#working-versions) that are not released.
- The **Information** page of the TBox shows which firmware is installed.

### TBox

| Function | From board | From firmware | Status |
|:---|:---|:---|:---|
| Housing temperature | TBox V2.6 | 2026.08.1 | Not yet checked |
| Power, energy, current and voltage | TBox V2.6 | 2026.08.1 | Not yet checked |
| Sockets 1–6, on / off | TBox V2.6 | 2026.08.1 | Not yet checked |
| Socket 7, adjustable | TBox V2.6 | 2026.08.1 | Not yet checked, [known faults](./known-limitations.md#outputs) |
| Dimmer 1, value from the display | TBox V2.6 | 2026.08.1 | Not yet checked |
| Dimmers 2–4 | – | – | Not supported |
| [Web pages](./devices/tbox/webserver.md) and console | TBox V2.6 | 2026.08.1 | Not yet checked |
| Firmware update in the browser | TBox V2.6 | 2026.08.1 | Not yet checked |
| [Home Assistant](./home-assistant.md) through MQTT | TBox V2.6 | 2026.08.1 | Not yet checked |
| Empty and invalid MQTT commands are ignored | TBox V2.6 | 2026.12.1 | Not yet checked |
| Relays are switched off before Wi-Fi starts, with new attempts if the relay chip does not answer | TBox V2.6 | 2026.12.1 | Not yet checked |
| First alarms, as messages only | TBox V2.6 | 2026.12.2\* | Not yet checked |
| Watchdog for the main program | TBox V2.6 | 2026.12.3\* | Not yet checked |
| Pumps, sockets and valves resume their last saved command after a restart | TBox V2.6 | 2026.12.6\* | Not yet checked |
| Timers, automatic control, recipes and clouds in the TBox firmware | – | – | Not supported. The [HBox](#hbox) has its own automation and alarms |

### SBox and Sensors

| Function or sensor | From board | From firmware | Status |
|:---|:---|:---|:---|
| **SBox with sensors**, in general | SBox V1.3 | Tested version not recorded | **Works** |
| Automatic search of the I²C channels | SBox V1.3 | 2026.12.2\* | Not yet checked |
| SHT3x (`0x44`) | SBox V1.3 | 2026.08.1 | Not yet checked |
| BME280 | SBox V1.3 | 2026.08.1 | Not yet checked |
| BH1750 (`0x23`) | SBox V1.3 | 2026.08.1 | Not yet checked |
| SGP40, raw gas value | SBox V1.3 | 2026.08.1 | Not yet checked |
| DS18B20, sensors 1–3 | SBox V1.3 | 2026.08.1 | Not yet checked |
| DS18B20, sensors 1–3 are kept after a restart | SBox V1.3 | 2026.12.1 | Not yet checked |
| DS18B20, sensors 4 and 5 | – | – | Not supported, they show the value of sensor 3 |
| BME680 | SBox V1.3 | 2026.08.1 | Not yet checked. *Expected:* no values |
| **SCD40, SCD41** | – | – | **Not supported** with the SBox V1.3 and currently not available, see [SCD40 and SCD41](#scd40-and-scd41) |
| SGP30, SCD30, MLX90614, VEML6075, T6703, HM3301, SEN0322 | – | – | Not supported, [found but no values](./devices/sbox/overview.md#found-but-no-values) |
| EZO ORP, pH and the 2 analog inputs | – | – | Not supported |
| EC, soil moisture and water meter | – | – | Not supported |

### PBox

| Function | From board | From firmware | Status |
|:---|:---|:---|:---|
| **PBox with pumps**, in general | PBox V2.1 | Tested version not recorded | **Works** |
| [Maximum run time](./devices/pbox/overview.md#maximum-run-time) of the pumps | PBox V2.1 | 2026.12.1 | Not yet checked |
| Pump flow rates are saved | PBox V2.1 | 2026.12.1 | Not yet checked |
| Dosing by amount | – | – | Not supported |
| Fill level sensor | PBox V2.1 | 2026.08.1 | Not yet checked |

### VBox

| Function | From board | From firmware | Status |
|:---|:---|:---|:---|
| **VBox with valves**, in general | VBox V1.3 | Tested version not recorded | **Works** |
| Fill level sensor | VBox V1.3 | 2026.08.1 | Not yet checked |
| Capacitive sensors 1 and 2 | VBox V1.3 | 2026.08.1 | Not yet checked |

### HBox

| Function | From board | From firmware | Status |
|:---|:---|:---|:---|
| Show values and operate outputs on the display | HBox V2.0 | 2026.08.1 | Not yet checked |
| [Automation and alarms](./devices/hbox/overview.md) of the HBox | HBox V2.0 | HBox software 2.21 | Not yet checked |

The HBox has its own software. **2.21** is the version described in this documentation, earlier versions have not been assessed. It does not show reliable values for 1-Wire sensors, pH and the fill level of the VBox, see [Known Limitations](./known-limitations.md#hbox-display).

## Working Versions

:::warning[Not released and not tested on the device]

These firmware versions are **working versions**. They are not part of the main branch of the firmware and have **not been tested on the device**. The descriptions are based on the titles of the changes, the code has not been checked for this page.

:::

| Version | Changes |
|:---|:---|
| 2026.12.2 | <ul><li>A blocked I²C bus is released at startup and during operation.</li><li>Only one I²C channel is handled per program cycle, without waiting for missing sensors.</li><li>The I²C channels are searched automatically, once each time the SBox is detected.</li><li>Time, MQTT and DS18B20 no longer hold up the main program.</li><li>The HBox is included in the availability status, and its telegram is prepared.</li><li>First alarms from existing states, as messages only.</li></ul> |
| 2026.12.3 | <ul><li>Watchdog for the main program.</li><li>The relays are switched off first at startup.</li><li>Releasing the I²C bus can no longer switch on relays.</li></ul> |
| 2026.12.6 | <ul><li>Pumps, sockets and valves resume their last saved command after a restart.</li><li>The check for the SBox at startup no longer sends on a blocked bus.</li></ul> |

:::danger[2026.12.6: pumps and valves can switch on after a restart]

If the last saved command was `ON`, the output switches on again after a restart. This also applies to pumps and valves.

A last command sent through **MQTT is not saved**. These outputs stay off until Home Assistant switches them again.

:::

## SCD40 and SCD41

<Scd40 />
