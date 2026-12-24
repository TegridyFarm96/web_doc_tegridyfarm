---
title: Technical Data
sidebar_position: 6
description: Technical specifications of the TegridyFarm FloorGuard.
---

# Technical Data

:::note

The FloorGuard is still in development. These specifications are preliminary.

:::

## Device

| | |
|:---|:---|
| **Circuits** | Up to 8, each with supply and return |
| **Temperature Ports** | 16 × RJ9 (4P4C): V1–V8 and R1–R8 |
| **Climate Port** | 1 × RJ9 (4P4C) for the BME280 |
| **Power Supply** | 5 V DC via USB-C, min. 1 A |
| **Power Consumption** | approx. 0.6 W typical, max. approx. 2 W *(calculated)* |
| **Wi-Fi** | 2.4 GHz, IEEE 802.11 b/g/n |
| **Smart Home** | MQTT, automatic discovery in Home Assistant |
| **Controller** | ESP32-S3 |
| **Enclosure** | PLA |
| **Dimensions (W × D × H)** | 100 × 63 × 19.5 mm |
| **Weight** | approx. 92 g *(without sensors)* |

## Sensor Connectors

All sensors use an **RJ9 (4P4C)** plug. The pinout is different for the two sensor types.

![RJ9 plug pinout: DS18B20 with GND on pin 1, data on pin 3 and VCC on pin 4; BME280 with GND on pin 1, SDA on pin 2, SCL on pin 3 and VCC on pin 4](/img/floorguard/rj9-pinout.svg)

| Pin | DS18B20 | Wire color | BME280 | Wire color |
|:---:|:---|:---|:---|:---|
| 1 | GND | Black | GND | Black |
| 2 | Not used | – | SDA | Yellow |
| 3 | DATA (bus signal) | Yellow | SCL | Green |
| 4 | VCC (3.3 V) | Red | VCC (3.3 V) | Red |

:::warning[If you wire a plug yourself]

Wire colors can differ between manufacturers. Check the datasheet of your sensor and connect by **signal**, not by color. Swapping VCC and GND can destroy the sensor.

:::

## Temperature Sensors

| | |
|:---|:---|
| **Type** | DS18B20 |
| **Accuracy** | ±0.5 °C from -10 °C to +85 °C *(sensor specification)* |
| **Offset** | -5.0 °C to +5.0 °C, adjustable per port |
| **New Values** | approx. every 4 seconds |

## Room Climate Sensor

| | |
|:---|:---|
| **Type** | BME280, external, approx. 2 m cable |
| **Measures** | Temperature, humidity, air pressure |
| **New Values** | every 5 seconds |

## Condensation Warning

| | |
|:---|:---|
| **Limit** | 0 to 10 K above the dew point, default 2 K |
| **Default** | Disabled |
