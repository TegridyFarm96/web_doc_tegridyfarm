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

:::danger[There is no standard for I²C wire colors]

Always check the **datasheet of your sensor or cable** before you connect it. Only the **pin number** and the **signal name** count, not the color. A wrong connection can destroy the sensor.

:::

| Pin | Signal | Description |
|----:|--------|-------------|
| 1 | VCC | Sensor supply, **3.3 V** |
| 2 | GND | Ground |
| 3 | SCL | I²C clock |
| 4 | SDA | I²C data. The color differs a lot between manufacturers, see the note above |

The wire colors used for the SBox are listed under [Sensor Ports](../../../devices/sbox/overview.md#sensor-ports). They are for orientation only. The connections of each sensor are listed under [Pinouts by Sensor](#pinouts-by-sensor).

![M12 A-coded 4-pin pinout, male and female mating face](/img/tbox/i2c/m12-a-coded-pinout.svg)

The colors in this picture are only an example. When wiring the connector, follow the pin numbers printed on the insert. Seen from the wiring side, the pin arrangement is mirrored.

:::warning[The pinout on this page has changed]

Earlier versions of this page showed a different order (pin 1 SCL, pin 2 VCC, pin 3 GND). Check cables that were made from it **before** you connect them.

:::

### Supply Current

All sensors on the SBox share one self-resetting fuse with a holding current of **50 mA**. Add up the current of all connected sensors, including short peaks during a measurement.

---

## Cable

![Sensor cable cross-section and stripped end](/img/tbox/i2c/i2c-cable.svg)

:::warning

The colors in the picture are only an example. Wire colors are **not standardized**, see [Pinout](#pinout). Connect by **signal**, not by color.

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

The type ID refers to the [Sensor Types](./overview.md#sensor-types) table. Addresses are 7-bit.

:::warning[Not every listed sensor delivers values]

This table describes the sensors themselves. Which firmware version reads which sensor is listed under [Supported Sensors](../../../devices/sbox/overview.md#supported-sensors). Many sensors are only read from version 2026.12.13, which has not been tested on the device yet.

:::

:::danger[Too much current for the SBox V1.3]

Do **not** connect **T6703, T6793, HM3301, SCD30 and SGP30** to the SBox V1.3, see [Supply Current](#supply-current). The **SCD40** and **SCD41** are [not supported](#scd40-and-scd41) either.

:::

| Type ID | Sensor | Measures | I²C Address |
|--------:|--------|----------|-------------|
| 20 | SHT3x / SHT4x | Temperature, humidity | `0x44` or `0x45` |
| 25 | BME280 | Temperature, humidity, pressure | `0x76` or `0x77` |
| 25 | BMP280 | Temperature, pressure | `0x76` or `0x77` |
| 30 | BME680 | Temperature, humidity, pressure, gas resistance | `0x76` or `0x77` |
| 40 | BH1750 | Illuminance | `0x23` or `0x5C` |
| 45 | MLX90614 | Object and ambient temperature | `0x5A` |
| 50 | VEML6075 | UVA, UVB, UV index | `0x10` |
| 55 | SCD30 | CO₂, temperature, humidity | `0x61` |
| 60 | SCD40 / SCD41 | CO₂, temperature, humidity | `0x62`. [Not supported](#scd40-and-scd41) |
| 65 | SGP30 | VOC, CO₂ equivalent | `0x58` |
| 70 | SGP40 | VOC raw signal | `0x59` |
| 75 | EZO ORP | Redox potential (ORP) | `0x62` |
| 80 | T6703 / T6713 / T6723 / T6793 | CO₂ | `0x15` |
| 90 | HM3301 | Particulate matter | `0x40` |
| 95 | DFRobot SEN0322 | Oxygen | `0x73`, see [SEN0322](#sen0322) |

:::warning

The SBox ports supply **3.3 V**. Before connecting a sensor, check in its datasheet that it works with a 3.3 V supply and 3.3 V logic level. This can differ between a bare sensor and a module with its own voltage regulator.

:::

### BME280

No manufacturer document with wire colors was found for a BME280 with a cable, so no colors are given here. The chip and common modules are listed under [Pinouts by Sensor](#pinouts-by-sensor). On many modules, SCL is labeled **SCK** and SDA is labeled **SDI**.

### EZO ORP

The EZO circuit is delivered in **UART mode** and must be switched to I²C mode before use.

It has the same address as the SCD40 (`0x62`). From version 2026.12.13, the TBox tells them apart by their answer.

### SEN0322

Leave the module at its factory address **`0x73`**. The firmware looks for it there from version 2026.12.13. Older versions look for it at `0x70`, but do not read its values.

:::warning[Never set the address to 0x72]

`0x72` is already used by the I²C switch of the SBox.

:::

### SGP40

The firmware sends the **VOC raw signal** of the sensor. A higher value means cleaner air. It is not an air quality index.

From version 2026.12.12, the TBox gives the sensor the temperature and humidity of the first I²C sensor that measures both. If there is none, it uses 25 °C and 50 %.

### SCD30

According to the firmware project, the SCD30 needs up to 75 mA. This is more than the [50 mA](#supply-current) of the SBox V1.3, so do not connect it.

### SCD40 and SCD41

<Scd40 />

### T67xx

The T67xx supports I²C Standard Mode only (100 kbit/s). The T6703, T6713 and T6793 require a 4.5–5.5 V supply, so they **cannot be powered directly** from the 3.3 V port. Their peak current of up to 200 mA is also far above the [50 mA](#supply-current) of the SBox. Do not connect them to the SBox V1.3.

From version 2026.12.13, the firmware can read the T6703 and T6793, but it cannot tell them apart. Values follow after a warm-up time of 120 seconds.

For I²C, pin 6 of the module must be connected to GND ([application note](https://www.amphenol-sensors.com/hubfs/Documents/AAS-916-142A-Telaire-T67xx-CO2-Sensor-022719-web.pdf)).

The only datasheet found for the **T6723** describes the alarm module [T6723-8K5](https://amphenol-sensors.com/hubfs/Documents/AAS-920-678B-Telaire-T6723-8K5-022719-web.pdf). It has alarm outputs, but **no I²C pins** are listed. An I²C pinout for the T6723 is therefore not documented.

### HM3301

The bare sensor needs 5 V. The Grove module also accepts 3.3 V. The datasheet of the sensor gives an average current of up to 75 mA and peaks of up to 120 mA (at 5 V). This is more than the [50 mA](#supply-current) of the SBox, so do not connect it to the SBox V1.3. From version 2026.12.13, the firmware can read the sensor. Values follow after 30 seconds.

:::note[For a new PCB version of the SBox]

The supply of the **SBox V1.3** is too weak for the HM3301. A new PCB version needs the following for this sensor:

- a **5 V** supply for the bare sensor (5 V ± 3 %). The Grove module also accepts 3.3 V
- enough current for peaks of **120 mA**, in addition to the other sensors

:::

### SGP30

The SGP30 is used on a **development board with its own voltage regulator**. The **voltage** of the 3.3 V port is suitable for this board. Only the bare chip runs on **1.8 V** and must not be connected to the port directly.

**Do not connect it to the SBox V1.3 anyway:** during a measurement, the chip draws about 49 mA, almost the full [50 mA](#supply-current) for all sensors together.

From version 2026.12.13, the firmware can read the sensor. Values follow after 15 seconds.

### MLX90614

The MLX90614 uses SMBus, which is limited to 100 kbit/s. It is available in 3 V and 5 V versions. Use the **3 V version**.

### MH-Z19B

The MH-Z19B is **not an I²C sensor**. It communicates over UART or PWM, so this pinout does not apply. The firmware does not support it.

---

## Pinouts by Sensor

The columns show which connection of the sensor goes to which **M12 pin of the SBox**. The information comes from the linked documents and has not been tested on the SBox.

The four-wire connection on this page is meant for **modules** and **sensors with a cable**. It is not recorded which exact products are used with the TBox, so the tables show common examples. Other products can have a different order or different labels.

### Sensors with a Cable

Colors are only given if the manufacturer states them.

| Sensor | Pin 1 (VCC) | Pin 2 (GND) | Pin 3 (SCL) | Pin 4 (SDA) | Supply | Source |
|--------|-------------|-------------|-------------|-------------|--------|--------|
| SHT30, Adafruit 4099 | Brown or red | Black | Yellow | Green or blue | 3–5 V | [Adafruit](https://www.adafruit.com/product/4099) |
| SHT30, Adafruit 5064 | Red | Black | Yellow | White | 2.15–5.5 V | [Adafruit](https://www.adafruit.com/product/5064) |
| SHT31, DFRobot SEN0385 | Red | Black | Yellow | Green | 3.3–5 V | [DFRobot](https://wiki.dfrobot.com/sen0385/) |
| BH1750, DFRobot SEN0562 | Red | **Blue** | Yellow | Green | **5 V**, not suitable for the 3.3 V port | [DFRobot](https://wiki.dfrobot.com/sen0562/) |

For a BME280 with a cable, no manufacturer document was found. For the other sensors, versions with a cable are **not documented** here.

### Modules

The names are the labels on the module. Numbers in brackets are the pin numbers of the module, **not** of the M12 connector.

| Sensor | Module | Pin 1 (VCC) | Pin 2 (GND) | Pin 3 (SCL) | Pin 4 (SDA) | Supply | Source |
|--------|--------|-------------|-------------|-------------|-------------|--------|--------|
| SHT3x | Adafruit SHT31-D | Vin | GND | SCL | SDA | 2.5–5 V | [Adafruit](https://learn.adafruit.com/adafruit-sht31-d-temperature-and-humidity-sensor-breakout/pinouts) |
| SHT4x | Adafruit SHT40 | VIN | GND | SCL | SDA | 3–5 V | [Adafruit](https://learn.adafruit.com/adafruit-sht40-temperature-humidity-sensor/pinouts) |
| BME280 | Adafruit BME280 | Vin | GND | SCK | SDI | 3–5 V | [Adafruit](https://learn.adafruit.com/adafruit-bme280-humidity-barometric-pressure-temperature-sensor-breakout/pinouts) |
| BME280 | DFRobot SEN0236 | + (1) | - (2) | C (3) | D (4) | 3.3–5 V | [DFRobot](https://wiki.dfrobot.com/sen0236/) |
| BME680 | Adafruit BME680 | Vin | GND | SCK | SDI | 3–5 V | [Adafruit](https://learn.adafruit.com/adafruit-bme680-humidity-temperature-barometic-pressure-voc-gas/pinouts) |
| BH1750 | Adafruit BH1750 | VIN | GND | SCL | SDA | 3–5 V | [Adafruit](https://learn.adafruit.com/adafruit-bh1750-ambient-light-sensor/pinouts) |
| MLX90614 | DFRobot SEN0206 | VCC (1) | GND (2) | SCL (3) | SDA (4) | 3.3–5 V | [DFRobot](https://wiki.dfrobot.com/SEN0206) |
| VEML6075 | Adafruit VEML6075 | Vin | GND | SCL | SDA | 3–5 V | [Adafruit](https://learn.adafruit.com/adafruit-veml6075-uva-uvb-uv-index-sensor/pinouts) |
| SCD40 / SCD41 | Adafruit SCD-40 / SCD-41 | VIN | GND | SCL | SDA | 3–5 V, but [not supported](#scd40-and-scd41) | [Adafruit](https://learn.adafruit.com/adafruit-scd-40-and-scd-41/pinouts) |
| SGP30 | Adafruit SGP30 | Vin | GND | SCL | SDA | 3–5 V | [Adafruit](https://learn.adafruit.com/adafruit-sgp30-gas-tvoc-eco2-mox-sensor/pinouts) |
| SGP40 | Adafruit SGP40 | Vin | GND | SCL | SDA | 3–5 V | [Adafruit](https://learn.adafruit.com/adafruit-sgp40/pinouts) |
| EZO ORP | Atlas Scientific EZO-ORP | VCC | GND | RX/SCL | TX/SDA | 3.3–5.5 V | [Datasheet](https://files.atlas-scientific.com/ORP_EZO_Datasheet.pdf) |
| T6703 | Telaire T6703 | V+ (3) | V-/GND (4) | RX/I2C_SCL (2) | TX/I2C_SDA (1) | **4.5–5.5 V**, not suitable for the 3.3 V port | [Datasheet](https://amphenol-sensors.com/hubfs/Documents/AAS-920-640E-Telaire-T6703-020619-web.pdf) |
| T6713 | Telaire T6713 | V+ (3) | V-/GND (4) | RX/I2C_SCL (2) | TX/I2C_SDA (1) | **4.5–5.5 V**, not suitable for the 3.3 V port | [Datasheet](https://amphenol-sensors.com/hubfs/Documents/AAS-920-634G-Telaire-T6713-Series-011321-web.pdf) |
| T6793 | Telaire T6793 | V+ (3) | V-/GND (4) | RX/I2C_SCL (2) | TX/I2C_SDA (1) | **4.5–5.5 V**, not suitable for the 3.3 V port | [Datasheet](https://www.amphenol-sensors.com/hubfs/AAS-920-685J-Telaire-T6793-Series-050322-web.pdf) |
| T6723 | – | – | – | – | – | I²C pinout **not documented**, see [T67xx](#t67xx) | – |
| HM3301 | Seeed Grove HM3301 | VCC, red | GND, black | SCL, yellow | SDA, white | 3.3 V or 5 V, see [HM3301](#hm3301) | [Seeed](https://wiki.seeedstudio.com/Grove-Laser_PM2.5_Sensor-HM3301/) |
| Oxygen | DFRobot SEN0322 | VCC (4) | GND (3) | SCL (2) | SDA (1) | 3.3–5.5 V | [DFRobot](https://wiki.dfrobot.com/sen0322/) |

The colors of the HM3301 belong to the Grove cable.

The plug-in cables of the module manufacturers have different colors too:

| Cable | VCC | GND | SCL | SDA | Source |
|-------|-----|-----|-----|-----|--------|
| Adafruit STEMMA QT | Red | Black | Yellow | Blue | [Adafruit](https://learn.adafruit.com/introducing-adafruit-stemma-qt/technical-specs) |
| DFRobot Gravity 4-pin | Red | Black | **Blue** | Green | [DFRobot](https://www.dfrobot.com/product-2261.html) |

### Bare Sensors

This table is for building your own sensor board. Do not connect a bare chip directly to the cable. It also needs the parts named in its datasheet, such as pull-up resistors and capacitors.

| Sensor | Pin 1 (VCC) | Pin 2 (GND) | Pin 3 (SCL) | Pin 4 (SDA) | Supply | Source |
|--------|-------------|-------------|-------------|-------------|--------|--------|
| SHT3x | VDD (5) | VSS (8) | SCL (4) | SDA (1) | 2.15–5.5 V | [Sensirion](https://sensirion.com/file/datasheet_sht3x_digital) |
| SHT4x | VDD (3) | VSS (4) | SCL (2) | SDA (1) | 1.08–3.6 V | [Sensirion](https://sensirion.com/media/documents/33FD6951/6A7C10A0/HT_DS_Datasheet_SHT4x_V7.3.pdf) |
| BME280 | VDD (8), VDDIO (6) | GND (1, 7) | SCK (4) | SDI (3) | VDD 1.71–3.6 V | [Bosch](https://www.bosch-sensortec.com/media/boschsensortec/downloads/datasheets/bst-bme280-ds002.pdf) |
| BME680 | VDD (8), VDDIO (6) | GND (1, 7) | SCK (4) | SDI (3) | VDD 1.71–3.6 V | [Bosch](https://www.bosch-sensortec.com/media/boschsensortec/downloads/datasheets/bst-bme680-ds001.pdf) |
| BH1750 | VCC (1) | GND (3) | SCL (6) | SDA (4) | 2.4–3.6 V | [ROHM, copy at Wemos](https://wemos-docs.readthedocs.io/en/latest/_static/files/bh1750fvi-tr.pdf) |
| MLX90614 | VDD (3) | VSS (4) | SCL/Vz (1) | SDA/PWM (2) | Bxx, Dxx: 2.6–3.6 V, Axx: 4.5–5.5 V | [Melexis](https://media.melexis.com/-/media/files/documents/datasheets/mlx90614-datasheet-melexis.pdf) |
| VEML6075 | VDD (4) | GND (1) | SCLK (3) | SDAT (2) | 1.7–3.6 V | [Vishay, copy at the retailer Direnc](https://pdf.direnc.net/upload/veml6075-datasheet.pdf) |
| SCD40 / SCD41 | VDD, VDDH | GND | SCL | SDA | 2.4–5.5 V, but [not supported](#scd40-and-scd41) | [Sensirion](https://sensirion.com/media/documents/48C4B7FB/64C134E7/Sensirion_SCD4x_Datasheet.pdf) |
| SGP30 | VDD (1), VDDH (5) | VSS (2), R (4) | SCL (6) | SDA (3) | **1.62–1.98 V**, not suitable for the 3.3 V port | [Sensirion](https://sensirion.com/file/datasheet_sgp30) |
| SGP40 | VDD (1), VDDH (5) | VSS (2), pin 4 | SCL (6) | SDA (3) | 1.7–3.6 V | [Sensirion](https://sensirion.com/file/datasheet_sgp40) |
| HM3301 | VCC (1) | GND (2) | IIC_SCL (8) | IIC_SDA (7) | **5 V ± 3 %**, not suitable for the 3.3 V port | [Datasheet at Seeed](https://files.seeedstudio.com/wiki/Grove-Laser_PM2.5_Sensor-HM3301/res/HM-3300%263600_V2.1.pdf) |

For I²C, some chips need further connections:

- **BME280, BME680:** CSB (2) to VDDIO. SDO (5) to GND gives the address `0x76`, to VDDIO `0x77`.
- **SHT3x:** ADDR (2) to VSS gives the address `0x44`.
- **BH1750:** ADDR (2) low gives the address `0x23`. DVI (5) must be held low for a short time after power-on.

---

## Test Status

See also [Versions and Compatibility](../../../versions.md#sbox-and-sensors).

According to the developer, the SBox with sensors works in general with the TBox V2.6. It is not recorded which sensors were connected, so no single sensor type has a documented test yet. The SHT30 and BME280 were marked as tested earlier, but there is no record of it.

| Type ID | Sensor | Status | Remarks |
|--------:|--------|--------|---------|
| 20 | SHT3x / SHT4x | ❔ Unclear | SHT30: earlier test not documented |
| 25 | BME280 | ❔ Unclear | Earlier test not documented |
| 30 | BME680 | ⬜ Open | – |
| 40 | BH1750 | ⬜ Open | – |
| 45 | MLX90614 | ⬜ Open | – |
| 50 | VEML6075 | ⬜ Open | – |
| 55 | SCD30 | ⬜ Open | Needs more current than the SBox V1.3 supplies, see [SCD30](#scd30) |
| 60 | SCD40 / SCD41 | ⬜ Open | [Not supported](#scd40-and-scd41) with the SBox V1.3 |
| 65 | SGP30 | ⬜ Open | Needs almost all the current of the SBox V1.3, see [SGP30](#sgp30) |
| 70 | SGP40 | ⬜ Open | – |
| 75 | EZO ORP | ⬜ Open | – |
| 80 | T6703 / T6713 / T6723 / T6793 | ⬜ Open | Needs more current than the SBox V1.3 supplies, see [T67xx](#t67xx) |
| 90 | HM3301 | ⬜ Open | Needs more current than the SBox V1.3 supplies, see [HM3301](#hm3301) |
| 95 | DFRobot SEN0322 | ⬜ Open | – |

---

## Troubleshooting

| Problem | Possible Cause |
|---------|----------------|
| Sensor not detected | No [sensor search](../../../installation/overview.md#3-search-for-sensors) since the last restart (firmware before 2026.12.7) or since the sensor was connected, SDA and SCL swapped, no supply voltage, fuse tripped because the sensors need more than 50 mA, wrong address, or sensor not in I²C mode |
| Sensor gets hot | VCC and GND swapped. Disconnect the sensor immediately |
| Values drop out | Cable too long, interference, loose contact, or missing pull-ups |
