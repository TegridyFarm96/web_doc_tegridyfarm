---
title: Known Limitations
sidebar_position: 2.6
description: What the TBox cannot do yet and what to watch out for.
---

import Status from '@site/docs/tbox/_status.mdx';
import Safety from '@site/docs/tbox/_safety.mdx';

# Known Limitations

The TBox is still in development. This page lists what does not work yet or behaves differently than you might expect. Which board and firmware a function needs is listed under [Versions and Compatibility](./versions.md).

<Status />

<Safety />

## Not Active Yet

Timers, automatic control, recipes and clouds are not active in the TBox firmware. From version 2026.12.7, there are first [alarms](./devices/tbox/alarms.md), as messages in the console only. The [HBox](./devices/hbox/overview.md) has its own automation and alarms.

## Outputs

- **Valves have no maximum run time.** Pumps only have one with the [newer firmware](./devices/pbox/overview.md#maximum-run-time).
- **The maximum run time of the pumps is not exact.** A pump can run longer if the program of the TBox is held up, and a new `ON` starts it again immediately.
- **Socket 7 does not work reliably yet.** Before version 2026.12.10, the message to the [phase control](./development/communication/serial/stm32/overview.md) is incomplete. *Expected:* almost all values are rejected. Single values such as 34 % are accepted, and after that **the socket can no longer be switched off**. Before version 2026.12.9, the TBox also still sends a setpoint of 10 % when the socket is switched off on the display. Version 2026.12.10 sends the complete message, but this has **not been tested on the device yet**.
- *Expected:* **Socket 7 can ignore 67 % and 81 %** with version 2026.12.10 and then keeps the previous value. This can happen if the phase control has missed part of a message. All other values and off still arrive. From version 2026.12.11, the TBox sends these two values 0.4 % lower to avoid this. Both were only checked with a calculation model.
- *Expected:* **The phase control of socket 7 has more faults** that are not fixed by a new TBox firmware. At off and up to 10 %, it can still switch through for a moment. At 100 %, the output is switched off again immediately. After a reception error, it keeps the last value, and then **even off no longer works**. This was found by reading the program of the phase control and has not been measured.
- **Socket 7 ignores the value from the display.** `ON` on the display always means 100 %. Through MQTT, `ON` after `OFF` or after a restart means 0 % until a new number is sent.
- **Dimmers 1–4 cannot be controlled separately** with firmware before 2026.12.9. Only the output of dimmer 1 is driven, with the value for dimmer 1 from the display, even if **External Control (MQTT)** is on. `ON` and `OFF` have no effect.
- **Dimmers from version 2026.12.9 are not tested on the device yet.** Each dimmer has its own on / off and brightness. It is still open whether the display sends both for every dimmer. If not, the dimmers stay at 0 when they are operated on the display.
- **During a firmware update**, outputs keep their state and the maximum run time of the pumps is not monitored. From version 2026.12.7, all relays are switched off when the update starts, from version 2026.12.10 also the dimmers and socket 7. If the update fails, these outputs return to their previous state. This has **not been tested on the device yet**.
- **Relays can stay off until the next restart** if the relay chip in the TBox does not answer at startup. The newer firmware tries again every 5 seconds. Once the chip answers, the relays switch to their last commanded state, so a pump can start with a delay. If the chip is reset during operation, for example by a voltage drop, the relays stay off until the restart there too.
- *Expected:* **Relays, including those of the pumps, can switch on by themselves at power-on** if the connection to the relay chip is disturbed at that moment. The newer firmware only activates the relay outputs after the chip has confirmed that all relays are off. This has **not been tested on the device yet**.
- **Pumps, sockets and valves can switch on again after a restart.** The TBox does not save the last command, but the display sends its commands continuously. Through MQTT, this only happens if the command was sent with retain. There is deliberately no lock for the pumps, so after **every** restart a pump can run once more up to its maximum run time.
- **If the I²C bus stays blocked, no relay can be switched.** A running pump then keeps running, even beyond its maximum run time. Version 2026.12.7 tries to release the bus and otherwise reports alarm [E002](./devices/tbox/alarms.md). The only remedy is to disconnect the TBox from power. A reliable solution needs a change to the hardware.
- **The last command has no time limit.** This is intended. If MQTT fails while **External Control (MQTT)** is on, or the display stops sending while it is off, the outputs keep their state. The other side cannot switch them off in this [operating mode](./devices/tbox/overview.md#operating-modes). Only pumps stop after their maximum run time, with the newer firmware.
- **The manual mode of the display switches nothing in the TBox.** Only **External Control (MQTT)** decides whether the display or MQTT switches the outputs.

## Sensors

- **The sensor bus can fail.** According to the developer, this can happen with many I²C sensors and lasts until the TBox has been disconnected from power. The cause is being investigated. *Expected:* outputs then stay in their last state. Version 2026.12.7 tries to release the bus, but this does not work in every case.
- **A search is needed after every restart** with firmware before 2026.12.7. Run [`scan_bus`](./installation/overview.md#3-search-for-sensors) again. From version 2026.12.1, the first three 1-Wire sensors should be kept. From version 2026.12.7, the I²C sensors are searched automatically.
- **The last value of a missing I²C sensor stays** with firmware before 2026.12.12 and is still sent to Home Assistant. Newer firmware sends no value, see [When a Sensor Fails](./devices/sbox/overview.md#when-a-sensor-fails). The **display still keeps the last value**, because it cannot show that a value is invalid.
- **BME680:** Before version 2026.12.12, the pressure is sent in Pa, but labeled as hPa. The number is therefore 100 times too high.
- **1-Wire sensors are not found** on the TBox V2.5.5 and newer, including V2.6, with firmware before 2026.12.12. Newer firmware finds none on boards up to V2.5.4 instead, see [1-Wire Ports](./devices/sbox/overview.md#1-wire-ports).
- **1-Wire sensors 4 and 5** show the value of sensor 3 with firmware before 2026.12.12.
- **The housing temperature is too high** with firmware before 2026.12.12: 25 °C is shown as about 39 °C. The newer calculation assumes a certain sensor type (10 kΩ, beta 3434), which is not confirmed.
- **The fill level is about 5 % too high** with firmware before 2026.12.12. With all versions, the input only measures up to about 9.5 V.
- **An open fill level input looks like an empty tank.** If the sensor is missing or its cable is broken, the TBox shows 0 L. This needs a change to the hardware.
- **1-Wire sensors slow the TBox down** with firmware before 2026.12.7. *Expected:* reading them pauses the program for up to 0.75 seconds per sensor. Commands, and the automatic stop of a pump, can then be delayed.
- **With many sensors, values are updated less often** from version 2026.12.7, because only one I²C sensor is read per pass. *Expected:* with 8 I²C sensors, each one is read about every 10 seconds.
- **pH and the two analog inputs of the SBox** are not read. **Do not use the pH input** of the SBox V1.3: according to a calculation, its voltage can be [too high for the TBox](./devices/sbox/overview.md#ph-input).
- **All sensors on the SBox together** may only draw [50 mA](./devices/sbox/overview.md#sensor-ports). T6703, T6793, HM3301, SCD30 and SGP30 must therefore [not be connected](./devices/sbox/overview.md#do-not-connect-to-the-sbox-v13) to the SBox V1.3.
- **The CO₂ sensors SCD40 and SCD41 are not supported** with the SBox V1.3 and currently not available, see [SCD40 and SCD41](./versions.md#scd40-and-scd41).
- **Some sensors deliver no values with older firmware**, although the search finds them. Which version reads which sensor is listed under [Supported Sensors](./devices/sbox/overview.md#supported-sensors).

## HBox (Display)

With software 2.21, the HBox reads part of [telegram 2](./development/communication/serial/hmi/esp_senddata.md#telegram-02) differently from how the TBox firmware sends it. This was found by comparing both programs. Only the point about the levels has also been seen in stored readings.

- **1-Wire sensors, pH and the levels of the VBox** do not show reliable values. Do not use them for control, in particular **no heater controlled by a 1-Wire sensor**, no pH dosing and no watering that relies on the empty tank protection.
- **Level 1 and 2** can show the water amount of the PBox instead.
- **pH calibration:** *Expected:* the calibration values do not arrive correctly in the TBox.

Temperature, humidity and light from I²C sensors are not affected by this.

## Energy Values

- **Energy yesterday** shows the total up to yesterday with firmware before 2026.12.14, not the consumption of that day. After the update, it stays **unknown** until the first change of day.
- **When everything is switched off**, the last electrical values stay on display with firmware before 2026.12.12. Versions 2026.12.12 and 2026.12.13 send power and current as **unknown**, from version 2026.12.14 they are 0 W and 0 A. This has **not been tested on the device yet**.
- **The change of day is not noticed** if the TBox is off at that time or has no internet time. The consumption of both days is then counted as today.
- **Gaps are not counted.** From version 2026.12.12, consumption is not counted if the measurement fails for more than 10 seconds.
- The error rate shown by the console command `dia_energy` is not correct.
- The energy counter cannot be reset.

## Web Pages

- **I/O Status** shows wrong units from the third sensor value on with firmware before 2026.12.12. It also lists a **Valve 06** that does not exist. Before version 2026.12.10, its state is random, after that it is always off.
- **Sensor Box** always shows 1-Wire sensors as offline with firmware before 2026.12.12.
- *Expected:* **Firmware:** Before version 2026.12.11, a rejected file can block the next update until the TBox is restarted.
- **MQTT** and **Sensor Box** reload every minute. Unsaved entries are lost.
- **PBox:** With older firmware, saving sets all pump flow rates to 0. After a restart they are back to 90 ml/min. The newer firmware saves them.
- **WiFi:** The selected country has no effect. The time for Germany is always used.
- *Expected:* The TBox can hang briefly while its own Wi-Fi network is open or when the MQTT broker cannot be reached. Version 2026.12.7 is meant to fix this.
- *Expected:* If a browser disconnects while a page is loading, the TBox can hang for up to 10 seconds. The maximum run time of the pumps is not checked during this time.

## Home Assistant

- There is no offline message, so old values stay visible if the TBox is offline.
- After an update to version 2026.12.12 or newer, some [old entries](./home-assistant.md#after-an-update-to-20261212-or-newer) have to be deleted once.
- Brightness from Home Assistant has no effect with firmware before 2026.12.9.
- *Expected:* The percentages of dimmers and fan are missing or not correct. Before version 2026.12.12, the capacitive sensors do not appear.
