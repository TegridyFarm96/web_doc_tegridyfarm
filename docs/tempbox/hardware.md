---
title: Hardware
sidebar_position: 3
---

## Overview

![TempBox front view](/img/tempbox/front.webp)

The TempBox is built around an **ESP32-S3** and provides:

- **16 × RJ9 (4P4C)** sensor ports (A1–D4), 8 on each side of the enclosure
- **4 independent OneWire buses** (A–D) for DS18B20 temperature sensors
- **USB-C** for power supply and programming

---

# Sensor Buses

The sensor ports are grouped into four independent OneWire buses. Each bus supports up to **4 DS18B20 sensors**, one per port.

| Bus | Ports | ESP32-S3 GPIO |
|:---|:---|:---:|
| A | A1, A2, A3, A4 | GPIO 5 |
| B | B1, B2, B3, B4 | GPIO 4 |
| C | C1, C2, C3, C4 | GPIO 2 |
| D | D1, D2, D3, D4 | GPIO 1 |

All four ports of a bus share the same OneWire data line. Splitting the sensors across four buses keeps cable lengths per bus short and allows, for example, one bus per heating circuit manifold.

## Sensor Assignment

**The buses are always correct.** Each bus has its own GPIO, so a sensor plugged into a B port always appears on bus B, never on A, C or D.

**The port within a bus is not.** All four ports of a bus share the same data line, so the TempBox cannot detect **which jack** (1–4) a sensor is plugged into. Each DS18B20 is identified only by its unique 64-bit ROM address. New sensors are assigned to the first free port of their bus in the order in which the bus finds them, which has nothing to do with the physical jack.

:::warning[Check the port order]

This applies whenever a bus has **two, three or four sensors**: their order is not guaranteed, and a sensor plugged into A1 may show up as A2 and vice versa. You have to check the assignment and correct it in the [web server](./webserver.md#settings) if needed. The assignment is stored permanently.

Even a **single sensor** on a bus is always assigned to port 1 first. If it is plugged into A3, for example, move it to A3 in the web server.

:::

There are two ways to assign the sensors correctly:

### Option 1: Connect the sensors port by port

1. Connect only the sensors for **A1, B1, C1 and D1**.
2. Press **Rescan** in the web server. Each bus has exactly one sensor, so it is assigned to port 1.
3. Connect the sensors for **A2, B2, C2 and D2** and press **Rescan** again. Already assigned sensors keep their port, the new sensors are assigned to port 2.
4. Repeat for ports 3 and 4.

### Option 2: Connect all sensors and identify them by warming

1. Connect all sensors and press **Rescan**.
2. With all sensors at room temperature, warm up **one** sensor in your hand.
3. On the [overview page](./webserver.md#overview-page), the warmed sensor shows a clearly higher value than the others on its bus.
4. If it is not shown at the port it is plugged into, select its address for the correct port on the [settings page](./webserver.md#settings).
5. Repeat for every bus with more than one sensor.

Do this **before** mounting the sensors on the heating system, while all of them are still at the same temperature.

---

# Connectors

## Sensor Ports (RJ9 4P4C)

*Connection for the DS18B20 temperature sensors.*

![RJ9 plug pinout for the DS18B20: GND on pin 1, pin 2 not used, data on pin 3 and VCC on pin 4](/img/tempbox/rj9-pinout.svg)

| Pin | Signal | Wire color |
|:---:|:---|:---|
| 1 | GND | Black |
| 2 | Not used | – |
| 3 | DATA (bus signal) | Yellow |
| 4 | VCC (3.3 V) | Red |

:::warning[If you wire a plug yourself]

Wire colors can differ between manufacturers. Check the datasheet of your sensor and connect by **signal**, not by color. Swapping VCC and GND can destroy the sensor.

:::

:::tip

Mount the sensors with good thermal contact to the pipe or manifold and insulate them from the ambient air to get accurate readings.

:::

:::warning

The sensor ports are **not** telephone or network ports. Do not connect telephones, modems or Ethernet equipment.

:::

---

## USB-C

| Function | Description |
|:---|:---|
| Power Supply | 5 V DC |
| Programming | Firmware flashing via USB |

Firmware can also be updated **over the air (OTA)**, so the USB connection is not required for regular updates.
