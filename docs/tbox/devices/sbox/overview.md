---
title: SBox
sidebar_position: 1
description: Which sensors you can connect to the SBox and which ones deliver values.
---

import Status from '@site/docs/tbox/_status.mdx';
import Scd40 from '@site/docs/tbox/_scd40.mdx';

# SBox

The SBox (sensor box) connects your sensors to the TBox. It has **8 I²C channels**, each for **one sensor**.

<Status />

Which board and firmware each sensor needs is listed under [Versions and Compatibility](../../versions.md#sbox-and-sensors).

## Supported Sensors

The firmware reads these sensors:

| Sensor | Connection | Values |
|:---|:---|:---|
| SHT3x | I²C, `0x44` | Temperature, humidity, dew point |
| BME280 | I²C, `0x76` or `0x77` | Temperature, humidity, pressure, dew point |
| BH1750 | I²C, `0x23` | Light in lx |
| SGP40 | I²C, `0x59` | Raw gas value, **not** an air quality index |
| DS18B20 | 1-Wire | Temperature. Up to 5 are planned, but numbers 4 and 5 show the value of number 3 |

### In Development

| Sensor | Intended values | Current state |
|:---|:---|:---|
| SCD40, SCD41 (`0x62`) | CO₂, temperature, humidity | **Not supported**, see the note below. The measurement is not started after a normal start. *Expected:* no values |
| BME680 (`0x76` or `0x77`) | Like BME280, plus gas | Older firmware never triggers the measurement. *Expected:* no values. Version 2026.12.7 reads it, but this has not been tested on the device. The pressure is 100 times too high |
| pH and 2 analog inputs | – | Not read |

<Scd40 />

### Found, but No Values

The sensor search recognizes these sensors, but the TBox shows no values for them: SGP30 (`0x58`), SCD30 (`0x61`), MLX (`0x5A`, `0x33`), VEML6075 (`0x10`), T6703 (`0x15`), HM3301 (`0x40`) and SEN0322 (must be set to `0x70`).

### Not Available

EC and soil moisture sensors are not supported. The water meter is only a placeholder.

## Sensor Ports

The I²C ports of the SBox V1.3 are 4-pin, A-coded M12 connectors. The pinout was taken from the schematic:

| Pin | Wire color | Signal |
|----:|:---|:---|
| 1 | Red | VCC (3.3 V) |
| 2 | Black | GND |
| 3 | Yellow | SCL |
| 4 | Green | SDA |

<div style={{display: 'flex', flexWrap: 'wrap', gap: '1rem', marginBottom: '1rem'}}>
  <img
    src="/img/tbox/i2c/m12-sbox-socket.svg"
    alt="Socket on the SBox, front view, notch at the top: pin 1 VCC red upper left, pin 2 GND black upper right, pin 3 SCL yellow lower right, pin 4 SDA green lower left"
    style={{flex: '1 1 280px', minWidth: 0, maxWidth: '420px'}}
  />
  <img
    src="/img/tbox/i2c/m12-sbox-plug.svg"
    alt="Plug on the cable, front view, nose at the top: pin 1 VCC red upper right, pin 2 GND black upper left, pin 3 SCL yellow lower left, pin 4 SDA green lower right"
    style={{flex: '1 1 280px', minWidth: 0, maxWidth: '420px'}}
  />
</div>

Both pictures look at the side that is plugged in. Socket and plug are therefore **mirror images** of each other. Seen from the wiring side, each one is mirrored again.

:::warning[The pin number counts, not the color]

Ready-made M12 cables often have other wire colors. Then connect the wires by **pin number**, see [Cable](../../development/definition/sensor/i2c.md#cable).

:::

:::warning[50 mA for all sensors together]

All sensors share one self-resetting fuse with a holding current of **50 mA**. Add up the current of your sensors, including short peaks, before you connect them.

:::

### 1-Wire Ports

The 1-Wire ports are 3-pin M8 connectors:

| Pin | Signal |
|----:|:---|
| 1 | 3.3 V |
| 2 | GND |
| 3 | Data |

## Connect a Sensor

1. Disconnect the TBox from the mains supply.
2. Connect one sensor per channel. Wiring and cable are described under [I²C Sensors](../../development/definition/sensor/i2c.md).
3. Switch the TBox on and [search for the sensors](../../installation/overview.md#3-search-for-sensors). From version 2026.12.7, I²C sensors are found automatically.

:::warning[Many sensors at once]

According to the developer, the sensor bus can fail when many I²C sensors are connected. It then only works again after the TBox has been disconnected from power. The cause is being investigated. Version 2026.12.7 tries to release the bus, but this does not work in every case.

:::

If an I²C sensor fails, its **last value stays**. From version 2026.12.7, an [alarm](../tbox/alarms.md) is reported as well.

The **Sensor Box** page always shows 1-Wire and analog sensors as offline. Use the command `sensor_value` in the [console](../tbox/webserver.md#console) to see all values.
