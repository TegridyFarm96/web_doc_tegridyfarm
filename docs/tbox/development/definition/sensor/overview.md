---
title: Sensor
sidebar_position: 1
---

## Overview

The TBox sensor system is based on four different numbering systems. Each serves a different purpose within the firmware and communication protocol.

- **Sensor Function** – Defines the measured process value (temperature, humidity, power, etc.).
- **Sensor Type** – Defines the physical sensor hardware and the number of process values it provides.
- **Home Assistant Device Class** – Defines how a value is interpreted inside Home Assistant.
- **Hardware Configuration** – Defines the fixed hardware position used by the communication protocol.

:::note

The tables on this page only define numbers. A listed sensor or value is **not necessarily supported** by the firmware. See [Supported Sensors](../../../devices/sbox/overview.md#supported-sensors).

:::

---

## Sensor Functions

A sensor function describes the meaning of a measured value. The numbers match the firmware code of version 2026.12.14.

| Function ID | Description |
|------------:|-------------|
| 0 | Not Used |
| 1 | NTC Temperature |
| 2 | Power (W) |
| 3 | Energy Total (kWh) |
| 4 | Energy Today (kWh) |
| 5 | Energy Yesterday (kWh) |
| 6 | Current (A) |
| 7 | Voltage (V) |
| 8 | Capacitive Sensor |
| 9 | Reserved |
| 10-14 | DS18B20 Temperature, Sensors 1-5 |
| 15 | pH Value |
| 16 | Reserved |
| 17 | Level Sensor (0-10 V) - Level (L) |
| 18 | Level Sensor (0-10 V) - Level (%) |
| 19 | Reserved |
| 20 | SHTx Temperature |
| 21 | SHTx Humidity |
| 22 | SHTx Pressure |
| 23 | SHTx Dew Point |
| 24 | Reserved |
| 25 | BME280 / BMP280 Temperature |
| 26 | BME280 Humidity |
| 27 | BME280 / BMP280 Pressure |
| 28 | BME280 Dew Point |
| 29 | Reserved |
| 30 | BME680 Temperature |
| 31 | BME680 Humidity |
| 32 | BME680 Pressure |
| 33 | BME680 Gas Resistance |
| 34 | BME680 Dew Point |
| 35-39 | Reserved |
| 40 | BH1750 Illuminance |
| 41-44 | Reserved |
| 45 | MLX90614 Object Temperature |
| 46 | MLX90614 Ambient Temperature |
| 47-49 | Reserved |
| 50 | VEML6075 UVA |
| 51 | VEML6075 UVB |
| 52 | VEML6075 UV Index |
| 53-54 | Reserved |
| 55 | SCD30 CO₂ |
| 56 | SCD30 Temperature |
| 57 | SCD30 Humidity |
| 58-59 | Reserved |
| 60 | SCD40 / SCD41 CO₂ |
| 61 | SCD40 / SCD41 Temperature |
| 62 | SCD40 / SCD41 Humidity |
| 63-64 | Reserved |
| 65 | SGP30 VOC |
| 66 | SGP30 CO₂ Equivalent |
| 67-69 | Reserved |
| 70 | SGP40 VOC Raw Signal |
| 71-74 | Reserved |
| 75 | EZO ORP Redox Potential |
| 76-79 | Reserved |
| 80 | T6703 / T6793 CO₂ |
| 81-89 | Reserved |
| 90 | HM3301 PM1.0 |
| 91 | HM3301 PM2.5 |
| 92 | HM3301 PM10 |
| 93-94 | Reserved |
| 95 | SEN0322 Oxygen |
| 96-99 | Reserved |

---

## Sensor Types

A sensor type identifies the physical sensor hardware. The numbers match the firmware code of version 2026.12.14. Earlier versions of this page showed other numbers for some sensors.

| Type ID | Sensor | Process Values |
|---------:|--------|---------------:|
| 0 | Not Used | 0 |
| 1 | NTC Resistor | 1 |
| 2 | Energy Measurement IC | 5 |
| 8 | Capacitive Sensor | 1 |
| 10 | DS18B20 | 1 |
| 15 | Analog pH Sensor | 1 |
| 17 | 0-10 V Level Sensor | 2 |
| 20 | SHT3x / SHT4x | 3 |
| 25 | BME280 / BMP280 | 4 / 2 |
| 30 | BME680 | 5 |
| 40 | BH1750 | 1 |
| 45 | MLX90614 | 2 |
| 50 | VEML6075 | 3 |
| 55 | SCD30 | 3 |
| 60 | SCD40 / SCD41 | 3 |
| 65 | SGP30 | 2 |
| 70 | SGP40 | 1 |
| 75 | EZO ORP | 1 |
| 80 | T6703 / T6793 | 1 |
| 90 | HM3301 | 3 |
| 95 | DFRobot SEN0322 | 1 |

The **SCD40** and **SCD41** are not supported with the SBox V1.3, see [SCD40 and SCD41](./i2c.md#scd40-and-scd41). Other sensors must not be connected to it because of their [current](../../../devices/sbox/overview.md#do-not-connect-to-the-sbox-v13).

---

## Home Assistant Device Classes

These device classes are used when publishing sensor values to Home Assistant. Classes 16 and higher are used from version 2026.12.12 or 2026.12.13. How values without a device class are sent is described under [MQTT Sensors](../../communication/mqtt/sensors.md#additional-keys).

| Device Class ID | Home Assistant Device Class |
|----------------:|----------------------------|
| 0 | Not Used |
| 1 | temperature |
| 2 | humidity |
| 3 | pressure |
| 4 | temperature (dew point) |
| 5 | aqi, no longer used from version 2026.12.12 |
| 6 | ph |
| 7 | illuminance |
| 8 | carbon_dioxide |
| 9 | volume |
| 10 | energy |
| 11 | power |
| 12 | current |
| 13 | voltage |
| 14 | power_factor |
| 15 | battery |
| 16 | irradiance |
| 17 | None (UV index) |
| 18 | pm1 |
| 19 | pm25 |
| 20 | pm10 |
| 21 | ozone, not used by any sensor |
| 22 | None (gas resistance) |
| 23 | None (VOC raw signal) |
| 24 | None (oxygen) |
| 25 | voltage (redox potential in mV) |
| 26 | volatile_organic_compounds_parts |
| 40 | None (binary sensor) |

---

## Hardware Configuration

The hardware configuration defines where each sensor value is located inside the communication telegram.

| Hardware No. | Description | Location |
|-------------:|-------------|----------|
| 1 | NTC TBOX | TBOX |
| 2 | Power | TBOX |
| 3 | Energy | TBOX |
| 4 | Energy Today | TBOX |
| 5 | Energy Yesterday | TBOX |
| 6 | Current | TBOX |
| 7 | Voltage | TBOX |
| 10 | NTC Power Supply, from version 2026.12.12 | TBOX |
| 15 | P Analog Level (L) | TBOX / PBOX |
| 16 | P Analog Level (%) | TBOX / PBOX |
| 19 | Analog pH (mV) | SBOX |
| 20 | Analog pH | SBOX |
| 21-25 | OneWire Sensors 1-5 | SBOX |
| 26-29 | Analog Universal Inputs | SBOX |
| 40-43 | Capacitive / Analog Level Sensors | VBOX |
| 61-65 | I²C Port 1 | SBOX |
| 66-70 | I²C Port 2 | SBOX |
| 71-75 | I²C Port 3 | SBOX |
| 76-80 | I²C Port 4 | SBOX |
| 81-85 | I²C Port 5 | SBOX |
| 86-90 | I²C Port 6 | SBOX |
| 91-95 | I²C Port 7 | SBOX |
| 96-100 | I²C Port 8 | SBOX |

For the connector, pinout and wiring of the I²C ports, see [I²C Sensors](./i2c.md).
