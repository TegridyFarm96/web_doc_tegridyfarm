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

The firmware reads these sensors. The changes from version 2026.12.12 on were only checked with simulated sensors, and no single sensor type has a documented test on the device yet.

| Sensor | Connection | Values | From firmware |
|:---|:---|:---|:---|
| SHT3x | I²C, `0x44` | Temperature, humidity, dew point | 2026.08.1 |
| SHT3x | I²C, `0x45` | Temperature, humidity, dew point | 2026.12.13 |
| SHT4x | I²C, `0x44` or `0x45` | Temperature, humidity, dew point | 2026.12.13 |
| BME280 | I²C, `0x76` or `0x77` | Temperature, humidity, pressure, dew point | 2026.08.1 |
| BMP280 | I²C, `0x76` or `0x77` | Temperature, pressure | 2026.12.13 |
| BME680 | I²C, `0x76` or `0x77` | Temperature, humidity, pressure, dew point, gas resistance in kOhm | 2026.12.7, correct pressure from 2026.12.12 |
| BH1750 | I²C, `0x23` | Light in lx | 2026.08.1 |
| BH1750 | I²C, `0x5C` | Light in lx | 2026.12.13 |
| SGP40 | I²C, `0x59` | VOC raw signal. A higher value means cleaner air. It is **not** an air quality index | 2026.08.1 |
| MLX90614 | I²C, `0x5A` | Object and ambient temperature | 2026.12.13 |
| VEML6075 | I²C, `0x10` | UVA and UVB in W/m², UV index | 2026.12.13 |
| SEN0322 | I²C, `0x73` | Oxygen in % | 2026.12.13 |
| EZO ORP | I²C, `0x62` | Redox potential (ORP) in mV | 2026.12.13 |
| DS18B20 | 1-Wire | Temperature, up to 5 sensors | 2026.12.12 on the TBox V2.6, see [1-Wire Ports](#1-wire-ports) |

### Do Not Connect to the SBox V1.3

:::danger[These sensors need too much current]

The fuse of the SBox V1.3 only holds **50 mA** for all 3.3 V sensors together. Do **not** connect the following sensors, even if the firmware can read them. This needs a change to the hardware.

:::

| Sensor | Current | Values in the firmware, from version 2026.12.13 |
|:---|:---|:---|
| T6703, T6793 (`0x15`) | Up to 200 mA, also needs 4.5–5.5 V | CO₂. Needs 120 seconds to warm up. The TBox cannot tell the two types apart |
| HM3301 (`0x40`) | Up to 120 mA | PM1.0, PM2.5 and PM10 in µg/m³, after 30 seconds |
| SCD30 (`0x61`) | Up to 75 mA | CO₂, temperature, humidity |
| SGP30 (`0x58`) | About 48 mA for this sensor alone | VOC in ppb and CO₂ equivalent, after 15 seconds |
| SCD40, SCD41 (`0x62`) | Short current peaks | None, see the note below |

<Scd40 />

### pH Input

:::danger[Do not use the pH input of the SBox V1.3]

According to a calculation, the SBox V1.3 can put about **4.9 V** on the input of the ESP32 in the TBox, which only allows about 3.6 V. This can damage the TBox. It has not been measured on a device.

:::

The firmware does not read pH or the 2 analog inputs of the SBox yet.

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

The firmware can read up to **5 DS18B20**. If more are connected, only the first 5 found are used.

- **Before version 2026.12.12**, the firmware uses the 1-Wire pin of older boards. It finds no 1-Wire sensors on the TBox V2.5.5 and newer, including V2.6. In addition, sensors 4 and 5 show the value of sensor 3.
- **From version 2026.12.12**, it uses the pin of the TBox V2.5.5 and newer. For older boards, the firmware has to be changed, see [Hardware](../tbox/hardware.md#sensor-connector).

## Connect a Sensor

1. Disconnect the TBox from the mains supply.
2. Connect one sensor per channel. Wiring and cable are described under [I²C Sensors](../../development/definition/sensor/i2c.md).
3. Switch the TBox on and [search for the sensors](../../installation/overview.md#3-search-for-sensors). From version 2026.12.7, I²C sensors are found automatically, from version 2026.12.12 also 1-Wire sensors if none is saved yet.

:::warning[Many sensors at once]

According to the developer, the sensor bus can fail when many I²C sensors are connected. It then only works again after the TBox has been disconnected from power. The cause is being investigated. Version 2026.12.7 tries to release the bus, but this does not work in every case.

:::

## When a Sensor Fails

**Before version 2026.12.12**, the last value of an I²C sensor stays and is still sent to Home Assistant.

**From version 2026.12.12** (not tested on the device yet), the last value stays valid until the third failed attempt in a row. After that:

| Where | What you see |
|:---|:---|
| Home Assistant | **unknown** |
| Web pages | `n/a` on **I/O Status**, `no value` or `offline` on **Sensor Box** |
| Display | It cannot show that a value is invalid. The **last value stays**. A failed DS18B20 is sent as **-127** |

From version 2026.12.7, an [alarm](../tbox/alarms.md) is reported as well.

Use the command `sensor_value` in the [console](../tbox/webserver.md#console) to see all values. Before version 2026.12.12, the **Sensor Box** page always shows 1-Wire sensors as offline.
