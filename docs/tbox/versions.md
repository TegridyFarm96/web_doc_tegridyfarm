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
  - Changes of a new firmware: add a section like "Changes in 2026.12.9" for the new version.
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
- What is new is described under [Changes in 2026.12.14](#changes-in-20261214), [Changes in 2026.12.10](#changes-in-20261210), [Changes in 2026.12.9](#changes-in-2026129), [Changes in 2026.12.8](#changes-in-2026128) and [Changes in 2026.12.7](#changes-in-2026127).
- The **Information** page of the TBox shows which firmware is installed.

### TBox

| Function | From board | From firmware | Status |
|:---|:---|:---|:---|
| Housing temperature | TBox V2.6 | 2026.08.1, corrected in 2026.12.12 | Not yet checked |
| Temperature of the power supply | TBox V2.6 | 2026.12.12 | Not yet checked |
| Power, energy, current and voltage | TBox V2.6 | 2026.08.1 | Not yet checked |
| Energy yesterday as the consumption of that day, 0 W and 0 A without a load | TBox V2.6 | 2026.12.14 | Not yet checked |
| Sockets 1–6, on / off | TBox V2.6 | 2026.08.1 | Not yet checked |
| Socket 7, adjustable | TBox V2.6 | 2026.08.1 | Not yet checked, [known faults](./known-limitations.md#outputs) |
| Dimmer 1, value from the display only, without on / off | TBox V2.6 | 2026.08.1 | Not yet checked |
| Dimmers 1–4 separately, on / off and brightness from the display or through MQTT | TBox V2.6 | 2026.12.9 | Not yet checked |
| [Web pages](./devices/tbox/webserver.md) and console | TBox V2.6 | 2026.08.1 | Not yet checked |
| Firmware update in the browser | TBox V2.6 | 2026.08.1 | Not yet checked |
| [Home Assistant](./home-assistant.md) through MQTT | TBox V2.6 | 2026.08.1 | Not yet checked |
| Empty and invalid MQTT commands are ignored | TBox V2.6 | 2026.12.1 | Not yet checked |
| Relays are switched off before Wi-Fi starts, with new attempts if the relay chip does not answer | TBox V2.6 | 2026.12.1 | Not yet checked |
| [Alarms](./devices/tbox/alarms.md), as messages only | TBox V2.6 | 2026.12.7 | Not yet checked |
| Watchdog: restart if the main program hangs for 15 seconds | TBox V2.6 | 2026.12.7 | Not yet checked |
| Relays are switched off when a firmware update starts | TBox V2.6 | 2026.12.7 | Not yet checked |
| Dimmers and socket 7 are switched off when a firmware update starts | TBox V2.6 | 2026.12.10 | Not yet checked |
| A blocked I²C bus is released if possible | TBox V2.6 | 2026.12.7 | Not yet checked |
| An MQTT broker that cannot be reached no longer holds up the TBox | TBox V2.6 | 2026.12.7 | Not yet checked |
| Timers, automatic control, recipes and clouds in the TBox firmware | – | – | Not supported. The [HBox](#hbox) has its own automation and alarms |

### SBox and Sensors

| Function or sensor | From board | From firmware | Status |
|:---|:---|:---|:---|
| **SBox with sensors**, in general | SBox V1.3 | Tested version not recorded | **Works** |
| Automatic search for I²C sensors | SBox V1.3 | 2026.12.7 | Not yet checked |
| Failed sensors are shown as **unknown** in Home Assistant | SBox V1.3 | 2026.12.12 | Not yet checked |
| Several BME280 at the same time, each with its own calibration data | SBox V1.3 | 2026.12.7 | Not yet checked |
| SHT3x (`0x44`) | SBox V1.3 | 2026.08.1 | Not yet checked |
| BME280 | SBox V1.3 | 2026.08.1 | Not yet checked |
| BH1750 (`0x23`) | SBox V1.3 | 2026.08.1 | Not yet checked |
| SGP40, VOC raw signal | SBox V1.3 | 2026.08.1 | Not yet checked |
| DS18B20, up to 5 sensors, kept after a restart | SBox V1.3 with TBox V2.6 | 2026.12.12 | Not yet checked. Older firmware finds none on the TBox V2.6, see [1-Wire Ports](./devices/sbox/overview.md#1-wire-ports) |
| BME680 | SBox V1.3 | 2026.12.7 | Not yet checked. The pressure is correct from version 2026.12.12. *Expected:* no values with firmware before 2026.12.7 |
| SHT3x (`0x45`), SHT4x, BMP280, BH1750 (`0x5C`) | SBox V1.3 | 2026.12.13 | Not yet checked |
| MLX90614, VEML6075, SEN0322 (`0x73`), EZO ORP | SBox V1.3 | 2026.12.13 | Not yet checked |
| **SCD40, SCD41** | – | – | **Not supported** with the SBox V1.3 and currently not available, see [SCD40 and SCD41](#scd40-and-scd41) |
| **SGP30, SCD30, T6703, T6793, HM3301** | – | 2026.12.13 | **Not supported** with the SBox V1.3, they need [too much current](./devices/sbox/overview.md#do-not-connect-to-the-sbox-v13). The firmware can read them |
| pH and the 2 analog inputs | – | – | Not supported. [Do not use the pH input](./devices/sbox/overview.md#ph-input) of the SBox V1.3 |
| EC, soil moisture and water meter | – | – | Not supported |

### PBox

| Function | From board | From firmware | Status |
|:---|:---|:---|:---|
| **PBox with pumps**, in general | PBox V2.1 | Tested version not recorded | **Works** |
| [Maximum run time](./devices/pbox/overview.md#maximum-run-time) of the pumps | PBox V2.1 | 2026.12.1 | Not yet checked |
| Pump flow rates are saved | PBox V2.1 | 2026.12.1 | Not yet checked |
| Dosing by amount | – | – | Not supported |
| Fill level sensor | PBox V2.1 | 2026.08.1, corrected in 2026.12.12 | Not yet checked |

### VBox

| Function | From board | From firmware | Status |
|:---|:---|:---|:---|
| **VBox with valves**, in general | VBox V1.3 | Tested version not recorded | **Works** |
| Fill level sensor | VBox V1.3 | 2026.08.1, corrected in 2026.12.12 | Not yet checked |
| Capacitive sensors 1 and 2 | VBox V1.3 | 2026.08.1 | Not yet checked |
| Capacitive sensors in Home Assistant | VBox V1.3 | 2026.12.12 | Not yet checked |

### HBox

| Function | From board | From firmware | Status |
|:---|:---|:---|:---|
| Show values and operate outputs on the display | HBox V2.0 | 2026.08.1 | Not yet checked |
| [Automation and alarms](./devices/hbox/overview.md) of the HBox | HBox V2.0 | HBox software 2.21 | Not yet checked |

The HBox has its own software. **2.21** is the version described in this documentation, earlier versions have not been assessed. It does not show reliable values for 1-Wire sensors, pH and the fill level of the VBox, see [Known Limitations](./known-limitations.md#hbox-display).

## Changes in 2026.12.14

:::warning[Not tested on the device]

The versions 2026.12.11 to 2026.12.14 have only been **built**, and most changes were checked with a calculation model with simulated sensors. **Nothing has been tested on the device yet**, and no real sensor was used.

:::

These are the changes since version 2026.12.10:

| Area | From version | Changes |
|:---|:---|:---|
| Socket 7 | 2026.12.11 | <ul><li>At 67 % and 81 %, the TBox sends a value that is 0.4 % lower, so that the [phase control](./development/communication/serial/stm32/overview.md) does not reject it.</li></ul> |
| Firmware update | 2026.12.11 | <ul><li>A rejected file no longer blocks the next update in the browser.</li></ul> |
| 1-Wire sensors | 2026.12.12 | <ul><li>The firmware uses the 1-Wire pin of the TBox V2.5.5 and newer. For [older boards](./devices/tbox/hardware.md#sensor-connector), it has to be changed.</li><li>All 5 sensors are saved and have their own value.</li><li>If no sensor is saved yet, the TBox searches by itself. Saved sensors are found again if they are connected later.</li></ul> |
| Invalid values | 2026.12.12 | <ul><li>[When a sensor fails](./devices/sbox/overview.md#when-a-sensor-fails), Home Assistant should show **unknown** instead of 0 or an old value.</li></ul> |
| Corrected values | 2026.12.12 | <ul><li>Housing temperature and fill levels were too high.</li><li>BME680: pressure in hPa, gas resistance in kOhm instead of an air quality index.</li><li>SGP40: named **VOC raw signal**. It uses the temperature and humidity of another sensor, otherwise 25 °C and 50 %.</li></ul> |
| Home Assistant | 2026.12.12 | <ul><li>The capacitive sensors are registered as binary sensors.</li><li>Some [old entries](./home-assistant.md#after-an-update-to-20261212-or-newer) have to be deleted once.</li></ul> |
| Display | 2026.12.12 | <ul><li>The sensor types for the fill levels and pH are correct. Values above 6553.5 are limited.</li></ul> |
| I²C sensors | 2026.12.13 | <ul><li>[More sensors](./devices/sbox/overview.md#supported-sensors) are read. Some of them must [not be connected](./devices/sbox/overview.md#do-not-connect-to-the-sbox-v13) to the SBox V1.3.</li><li>The SEN0322 is now expected at `0x73`, its factory address, instead of `0x70`.</li><li>The address `0x33` (MLX90640) is no longer searched.</li></ul> |
| Alarms | 2026.12.12, 2026.12.13 | <ul><li>Alarms E011–E018 also report [sensors without values](./devices/tbox/alarms.md#sensors-without-values).</li></ul> |
| Web pages | 2026.12.12, 2026.12.13 | <ul><li>**I/O Status** shows the correct units.</li><li>**Sensor Box** shows the real state of the 1-Wire sensors, and the type and values of the I²C sensors.</li></ul> |
| Energy | 2026.12.12, 2026.12.14 | <ul><li>**Energy yesterday** is the consumption of that day and is kept after a restart.</li><li>Without a load, power and current are 0.</li><li>Gaps of more than 10 seconds in the measurement are not counted as consumption.</li></ul> |
| Startup | 2026.12.14 | <ul><li>Pins of the ESP32 that do not belong to an output are no longer switched as outputs for a short time at startup. Before, this also affected the pH input.</li></ul> |

Still open:

- The type of the temperature sensors in the TBox is assumed (10 kΩ, beta 3434).
- That the energy chip reports a missing load with the start byte `0xF2` is taken from the Tasmota and ESPHome projects, not from the datasheet.
- The SCD40 and SCD41 still deliver no values.

## Changes in 2026.12.10

:::warning[Not tested on the device]

Version 2026.12.10 has only been **built**. The changes to socket 7 and the firmware update were also checked with a calculation model. It has **not been tested on the device yet**.

:::

| Area | Changes |
|:---|:---|
| Socket 7 | <ul><li>The message to the [phase control](./development/communication/serial/stm32/overview.md) is now sent completely, with the checksum. In the model, all values from 0 to 100 % and off arrive.</li><li>Other [faults](./known-limitations.md#outputs) remain.</li></ul> |
| Firmware update | <ul><li>When an update starts, all four dimmers and socket 7 are now switched off too. Before, only the relays were.</li><li>If the update fails, the outputs return to their previous state.</li></ul> |
| Web pages | <ul><li>**I/O Status** always shows **Valve 06** as off, because this valve does not exist. Before, the display was random.</li></ul> |

Still to be checked on the device:

- Whether socket 7 follows the values and switches off. The model is based on the phase control program of 2025-05-30. It is not confirmed that this program is on the device.
- Whether all outputs go off when an update starts.

MQTT topics, connections and settings have not changed.

## Changes in 2026.12.9

:::warning[Not tested on the device]

Version 2026.12.9 has only been **built** and checked with a calculation model. It has **not been tested on the device yet**.

:::

| Area | Changes |
|:---|:---|
| Dimmers | <ul><li>Dimmers 1–4 each have their own output and their own value. Before, only the output of dimmer 1 was driven.</li><li>On / off now works: off sets the output to 0.</li><li>The dimmers now follow the [operating mode](./devices/tbox/overview.md#operating-modes) too. With **External Control (MQTT)**, on / off and brightness only come through MQTT, otherwise only from the display.</li><li>Through MQTT, `OFF` keeps the brightness for the next `ON`. If no brightness is stored, `ON` means 100 %.</li></ul> |
| Socket 7 | <ul><li>When it is switched off on the display, the TBox sends the setpoint 0 instead of 10 %. Other [faults](./known-limitations.md#outputs) remain.</li></ul> |

Still to be checked on the device:

- Whether the display sends on / off and a value for every dimmer. If not, the dimmers stay at 0 when they are operated on the display.
- How the phase control of socket 7 reacts to the setpoint 0.

MQTT topics and connections have not changed.

## Changes in 2026.12.8

:::warning[Not tested on the device]

Version 2026.12.8 has only been **built** and checked with a calculation model. It has **not been tested on the device yet**.

:::

This version only changes the program behind the [operating modes](./devices/tbox/overview.md#operating-modes). According to the code, operation stays the same:

- The rule is now fixed: only **External Control (MQTT)** decides whether the display or MQTT switches the outputs. The brightness of the dimmers is still an exception in this version.
- The manual mode sent by the display is now read, but it is only information and switches nothing. Before, it was ignored.

MQTT topics, connections and settings have not changed.

## Changes in 2026.12.7

:::warning[Not tested on the device]

Version 2026.12.7 is on the main branch of the firmware, but it has only been **built**. A few points were also checked with a calculation model. **Nothing has been tested on the device yet.**

:::

These are the changes since version 2026.12.1. The versions 2026.12.4 and 2026.12.5 are not used.

| Area | Changes |
|:---|:---|
| Alarms | <ul><li>First [alarms](./devices/tbox/alarms.md), as messages in the console. They never switch an output.</li></ul> |
| Sensors | <ul><li>I²C sensors are [searched automatically](./installation/overview.md#3-search-for-sensors) each time the SBox is detected.</li><li>One I²C sensor and one 1-Wire sensor are read per pass, so a missing sensor no longer slows down the others.</li><li>Each BME280, BME680 and BH1750 is handled separately. Before, several BME280 shared the same calibration data.</li><li>The BME680 is read.</li></ul> |
| Relays and I²C bus | <ul><li>At startup, switching off the relays is the first step after the serial interface.</li><li>A blocked I²C bus is released if possible, at startup and during operation.</li><li>All relays are switched off when a firmware update starts.</li></ul> |
| Main program | <ul><li>A watchdog restarts the TBox if the main program hangs for 15 seconds.</li><li>The MQTT connection, a missing internet time and the Wi-Fi search no longer hold up the main program.</li></ul> |
| Console | <ul><li>New commands `alarm` and `alarm_ack`.</li><li>Messages from the display are no longer shown continuously, only faulty ones.</li></ul> |

After a restart, there is deliberately **no lock** for the pumps, see [Known Limitations](./known-limitations.md#outputs).

## SCD40 and SCD41

<Scd40 />
