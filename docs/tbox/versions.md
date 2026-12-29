---
title: Versions and Compatibility
sidebar_position: 2.5
description: Which board and firmware version of the TBox each function and sensor needs.
---

import Scd40 from '@site/docs/tbox/_scd40.mdx';

# Versions and Compatibility

This page shows which board and which firmware a function or sensor needs. It starts with the **TBox V2.6**. Older boards are not covered.

{/*
  Adding a new version:
  - New board: change the version under "Boards". Under "Functions", change "From board" only for functions that need the new board.
  - New firmware: add new functions with that version under "From firmware". Leave existing rows as they are.
  - Set a status to "Works" only after a documented test on the device. Code alone means "Not yet checked".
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

:::note

There is no record that these versions have been built and tested together.

:::

## Functions

| Status | Meaning |
|:---|:---|
| **Works** | Tested on the device, and the test is documented |
| **Not yet checked** | Included in the firmware, but there is no documented test on the device |
| **Not supported** | Does not work with the versions listed on this page |

No function has the status **Works** yet, because no test on the device is documented so far.

- **From board** names the versions this overview is based on. Earlier versions of the SBox, PBox, VBox and HBox have not been assessed, except for the SCD40.
- **From firmware** starts with **2026.08.1**, the first firmware that names the TBox V2.6. Some functions already existed before that.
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
| Timers, automatic control, recipes, clouds and alarms in the TBox firmware | – | – | Not supported. The [HBox](#hbox) has its own automation and alarms |

### SBox and Sensors

| Function or sensor | From board | From firmware | Status |
|:---|:---|:---|:---|
| SHT3x (`0x44`) | SBox V1.3 | 2026.08.1 | Not yet checked |
| BME280 | SBox V1.3 | 2026.08.1 | Not yet checked |
| BH1750 (`0x23`) | SBox V1.3 | 2026.08.1 | Not yet checked |
| SGP40, raw gas value | SBox V1.3 | 2026.08.1 | Not yet checked |
| DS18B20, sensors 1–3 | SBox V1.3 | 2026.08.1 | Not yet checked |
| DS18B20, sensors 1–3 are kept after a restart | SBox V1.3 | 2026.12.1 | Not yet checked |
| DS18B20, sensors 4 and 5 | – | – | Not supported, they show the value of sensor 3 |
| BME680 | SBox V1.3 | 2026.08.1 | Not yet checked. *Expected:* no values |
| **SCD40** | – | – | **Not supported** with SBox V1.1 to V1.3, see [SCD40](#scd40) |
| SGP30, SCD30, MLX90614, VEML6075, T6703, HM3301, SEN0322 | – | – | Not supported, [found but no values](./devices/sbox/overview.md#found-but-no-values) |
| EZO ORP, pH and the 2 analog inputs | – | – | Not supported |
| EC, soil moisture and water meter | – | – | Not supported |

### PBox

| Function | From board | From firmware | Status |
|:---|:---|:---|:---|
| Pumps 1–5, on / off | PBox V2.1 | 2026.08.1 | Not yet checked |
| [Maximum run time](./devices/pbox/overview.md#maximum-run-time) of the pumps | PBox V2.1 | 2026.12.1 | Not yet checked |
| Pump flow rates are saved | PBox V2.1 | 2026.12.1 | Not yet checked |
| Dosing by amount | – | – | Not supported |
| Fill level sensor | PBox V2.1 | 2026.08.1 | Not yet checked |

### VBox

| Function | From board | From firmware | Status |
|:---|:---|:---|:---|
| Valves 1–5, on / off | VBox V1.3 | 2026.08.1 | Not yet checked |
| Fill level sensor | VBox V1.3 | 2026.08.1 | Not yet checked |
| Capacitive sensors 1 and 2 | VBox V1.3 | 2026.08.1 | Not yet checked |

### HBox

| Function | From board | From firmware | Status |
|:---|:---|:---|:---|
| Show values and operate outputs on the display | HBox V2.0 | 2026.08.1 | Not yet checked |
| [Automation and alarms](./devices/hbox/overview.md) of the HBox | HBox V2.0 | HBox software 2.21 | Not yet checked |

The HBox has its own software. **2.21** is the version described in this documentation, earlier versions have not been assessed. It does not show reliable values for 1-Wire sensors, pH and the fill level of the VBox, see [Known Limitations](./known-limitations.md#hbox-display).

## SCD40

<Scd40 />
