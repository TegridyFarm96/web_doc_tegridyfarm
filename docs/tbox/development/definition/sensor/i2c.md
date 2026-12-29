---
title: I²C Sensors
sidebar_position: 2
description: Connector, pinout, cable and sensor-specific notes for I²C sensors.
---

import Scd40 from '@site/docs/tbox/_scd40.mdx';

## Overview

All I²C sensors use the same connector and the same pinout, regardless of sensor type. They connect to one of the eight I²C ports of the **SBox**.

The pinout and supply on this page were taken from the schematic of the **SBox V1.3** and have not been measured on a device.

The first part of this page applies to every I²C sensor. Addresses and special cases are listed under [Sensor-Specific Information](#sensor-specific-information).

---

## Connector

| Parameter | Value |
|-----------|-------|
| Type | M12 circular connector, field-installable |
| Pins | 4 |
| Coding | A |
| Example part | [M12 connector, 4-pin, A-coded (Amazon)](https://www.amazon.de/-/en/M12-Connector-Installable-Waterproof-Industrial/dp/B0C8DQV4NQ?th=1) |

:::note

The linked product is available in several variants. Select **4-pin, A-coded**.

:::

### Pinout

| Pin | Signal | Wire Color | Description |
|----:|--------|------------|-------------|
| 1 | VCC | Red | Sensor supply, **3.3 V** |
| 2 | GND | Black | Ground |
| 3 | SCL | Yellow | I²C clock |
| 4 | SDA | White or green | I²C data |

![M12 A-coded 4-pin pinout, male and female mating face](/img/tbox/i2c/m12-a-coded-pinout.svg)

When wiring the connector, follow the pin numbers printed on the insert. Seen from the wiring side, the pin arrangement is mirrored.

:::warning[The pinout on this page has changed]

Earlier versions of this page showed a different order (pin 1 SCL, pin 2 VCC, pin 3 GND). Check cables that were made from it **before** you connect them.

:::

### Supply Current

All sensors on the SBox share one self-resetting fuse with a holding current of **50 mA**. Add up the current of all connected sensors, including short peaks during a measurement.

---

## Cable

![Sensor cable cross-section and stripped end](/img/tbox/i2c/i2c-cable.svg)

:::warning

The wire colors are **not standardized**. They are only what manufacturers of I²C sensors typically use. Always check the sensor's datasheet and connect by **signal**, not by color.

Pre-assembled M12 sensor cables often use a different scheme: pin 1 brown, pin 2 white, pin 3 blue, pin 4 black. With such a cable, **black is SDA, not GND**, **white is GND, not SDA**, and brown is VCC.

:::

- Keep the cable short. I²C is designed for short distances, and long cables cause communication errors.
- Do not route the cable alongside mains wiring, switching power supplies or motor cables.

### Wiring the Connector

1. Disconnect the TBox from the mains supply.
2. Slide the connector's nut, seal and housing onto the cable.
3. Strip the outer jacket and the four wires.
4. Connect each wire to its pin according to the [pinout](#pinout).
5. Check with a multimeter that each wire reaches the correct pin and that VCC and GND are not shorted.
6. Close the housing and tighten the cable gland.

---

## Sensor PCB Schematic

![Typical I²C sensor board schematic](/img/tbox/i2c/i2c-sensor-schematic.svg)

| Part | Typical Value | Purpose |
|------|---------------|---------|
| R1, R2 | 4.7 kΩ | Pull-up resistors for SCL and SDA |
| C1 | 100 nF | Decoupling capacitor, placed close to the sensor |

This is a general example, not the schematic of a specific TegridyFarm board. Pull-ups are needed only once per bus segment, so check whether the sensor module already includes them.

---

## Sensor-Specific Information

The type ID refers to the [Sensor Types](./overview.md#sensor-types) table. Addresses are 7-bit factory defaults, except for the SEN0322.

:::warning[Not every listed sensor delivers values]

This table describes the sensors themselves. According to the firmware code (commit `37be213`), only SHT3x at `0x44`, BME280, BH1750 at `0x23` and SGP40 are read at the moment. Version 2026.12.7 also reads the BME680, not tested on the device yet. See [Supported Sensors](../../../devices/sbox/overview.md#supported-sensors).

The SEN0322 **must be set to `0x70`**, because the firmware only looks for it there. `0x72` is already used by the I²C switch of the SBox. The firmware does not read its values yet.

:::

| Type ID | Sensor | Measures | I²C Address |
|--------:|--------|----------|-------------|
| 20 | SHTx | Temperature, humidity | SHT3x / SHT4x: `0x44`, SHT2x: `0x40` |
| 25 | BME280 | Temperature, humidity, pressure | `0x76` or `0x77` |
| 30 | BME680 | Temperature, humidity, pressure, air quality | `0x76` or `0x77` |
| 40 | BH1750 | Illuminance | `0x23` or `0x5C` |
| 45 | MLX90614 | Object and ambient temperature | `0x5A` |
| 50 | VEML6075 | UVA, UVB, UV index | `0x10` |
| 55 | SCD40 / SCD41 | CO₂ | `0x62`. [Not supported](#scd40-and-scd41) |
| 60 | SGP30 / SGP40 | Air quality (VOC) | SGP30: `0x58`, SGP40: `0x59` |
| 65 | EZO ORP | Redox potential (ORP) | `0x62` |
| 70 | T6703 / T6713 / T6723 / T6793 | CO₂ | `0x15` |
| 75 | HM3301 | Particulate matter | `0x40` |
| 80 | DFRobot SEN0322 | Oxygen | Must be set to `0x70` on the module |

:::warning

The SBox ports supply **3.3 V**. Before connecting a sensor, check in its datasheet that it works with a 3.3 V supply and 3.3 V logic level. This can differ between a bare sensor and a module with its own voltage regulator.

:::

### BME280

According to earlier notes, one BME280 sensor had different wire colors: **green for SCL and yellow for SDA**. This has not been verified, so check the datasheet of your sensor. The pinout of the connector stays the same.

| Pin | Signal | Wire Color (BME280) |
|----:|--------|---------------------|
| 1 | VCC | Red |
| 2 | GND | Black |
| 3 | SCL | **Green** |
| 4 | SDA | **Yellow** |

### EZO ORP

The EZO circuit is delivered in **UART mode** and must be switched to I²C mode before use.

### SCD40 and SCD41

<Scd40 />

### T67xx

The T67xx supports I²C Standard Mode only (100 kbit/s). The T6793 requires a 4.5–5.5 V supply, so it **cannot be powered directly** from the 3.3 V port. Check the datasheet of the other variants before connecting them.

### MLX90614

The MLX90614 uses SMBus, which is limited to 100 kbit/s. It is available in 3 V and 5 V versions. Use the **3 V version**.

### MH-Z19B

The MH-Z19B (type ID 35) is **not an I²C sensor**. It communicates over UART or PWM, so this pinout does not apply.

---

## Test Status

See also [Versions and Compatibility](../../../versions.md#sbox-and-sensors).

According to the developer, the SBox with sensors works in general with the TBox V2.6. It is not recorded which sensors were connected, so no single sensor type has a documented test yet. The SHT30 and BME280 were marked as tested earlier, but there is no record of it.

| Type ID | Sensor | Status | Remarks |
|--------:|--------|--------|---------|
| 20 | SHTx | ❔ Unclear | SHT30: earlier test not documented |
| 25 | BME280 | ❔ Unclear | Earlier test not documented. For wire colors, see [BME280](#bme280) |
| 30 | BME680 | ⬜ Open | – |
| 40 | BH1750 | ⬜ Open | – |
| 45 | MLX90614 | ⬜ Open | – |
| 50 | VEML6075 | ⬜ Open | – |
| 55 | SCD40 / SCD41 | ⬜ Open | [Not supported](#scd40-and-scd41) with the SBox V1.3 |
| 60 | SGP30 / SGP40 | ⬜ Open | – |
| 65 | EZO ORP | ⬜ Open | – |
| 70 | T6703 / T6713 / T6723 / T6793 | ⬜ Open | – |
| 75 | HM3301 | ⬜ Open | – |
| 80 | DFRobot SEN0322 | ⬜ Open | – |

---

## Troubleshooting

| Problem | Possible Cause |
|---------|----------------|
| Sensor not detected | No [sensor search](../../../installation/overview.md#3-search-for-sensors) since the last restart (firmware before 2026.12.7) or since the sensor was connected, SDA and SCL swapped, no supply voltage, fuse tripped because the sensors need more than 50 mA, wrong address, or sensor not in I²C mode |
| Sensor gets hot | VCC and GND swapped. Disconnect the sensor immediately |
| Values drop out | Cable too long, interference, loose contact, or missing pull-ups |
