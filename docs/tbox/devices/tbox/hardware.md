---
title: Hardware
sidebar_position: 3
---

import Unverified from '@site/docs/tbox/_unverified.mdx';

<Unverified />

## Overview

The TBOX hardware consists of a **Main PCB** and a **Side PCB**.

The Main PCB contains the control electronics, power supply and mains switching circuitry. The Side PCB provides all external field connections for sensors, actuators and expansion devices.

### Board Versions

The latest versions of all boards are listed under [Versions and Compatibility](../../versions.md#boards).

### Supply Voltages

Internally, the TBOX operates with three supply voltages:

- **24 VDC**
- **5 VDC**
- **3.3 VDC**

The mains section is electrically isolated from the low-voltage electronics using optocouplers.

![TBOX Hardware Architecture](/drawio/hw_tbox.svg)

---

## Power Outputs

### Switched Sockets

| Output | Specification |
|---------|---------------|
| Socket 1 – 6 | 230 VAC, max. **10 A** each |

> **Note**
>
> Although each socket is rated for **10 A**, the total current drawn by all switched sockets together is limited to **10 A**.

### Phase-Controlled Socket

| Parameter | Value |
|-----------|-------|
| Output | Socket 7 |
| Type | Phase-angle control |
| Load Type | Resistive loads only |
| Maximum Power | **200 W** |
| Fuse | **1 A** |

:::note

Socket 7 is still in development and has [known faults](../../known-limitations.md#outputs). Its behavior has not been confirmed on the device.

:::

:::warning

The phase-controlled output is designed **exclusively for resistive loads**.

Connecting inductive or capacitive loads may result in **unpredictable behavior**, incorrect dimming operation, excessive electrical stress, or permanent damage to the TBOX and/or the connected device.

:::

---

# Connectors

## Sensor Connector

*Used to connect the **SBOX** sensor expansion module.*

> **Picture here**

| Pin | Signal | Description |
|----:|--------|-------------|
| 1 | 5 V | Supply |
| 2 | +3.3 V | Supply |
| 3 | SCL | I²C Clock |
| 4 | SDA | I²C Data |
| 5 | AO1 | Analog Input 1 |
| 6 | AO2 | Analog Input 2 |
| 7 | OneWire | OneWire Bus |
| 8 | GND | Ground |

:::danger[Do not use the pH input of the SBox V1.3]

According to a calculation, the SBox V1.3 can put about **4.9 V** on the input of the ESP32 (GPIO11), which only allows about 3.6 V. This can damage the TBox. See [pH Input](../sbox/overview.md#ph-input).

:::

:::note[1-Wire pin of the ESP32]

The 1-Wire bus is connected to **GPIO21** on the TBox V2.5.5 and newer, including V2.6. Up to V2.5.4, it is **GPIO42**.

- Firmware **before 2026.12.12** uses GPIO42, so it finds no 1-Wire sensors on a TBox V2.5.5 or newer.
- Firmware **from 2026.12.12** uses GPIO21. For a TBox up to V2.5.4, swap the two `ONEWIRE` lines in `src/config.h` and build the firmware again.

:::

:::warning

Only use the **shielded connection cable supplied by TegridyFarm**.

Using unshielded or third-party cables may cause electromagnetic interference (EMI), resulting in communication errors, unpredictable system behavior, or malfunction of connected sensors.

Avoid routing the cable alongside mains wiring, switching power supplies, motor cables, or other sources of electromagnetic interference.

:::

---

## Pump Connector

*Connection for the external PBOX.*

> **Picture here**

| Pin | Signal | Description |
|----:|--------|-------------|
| 1 | Pump 1 | Digital Output |
| 2 | GND | Ground |
| 3 | Levelsensor Signal | Analog Input |
| 4 | Pump 5 | Digital Output |
| 5 | Pump 4 | Digital Output |
| 6 | Pump 3 | Digital Output |
| 7 | Pump 2 | Digital Output |
| 8 | Levelsensor +24 V | Power Supply |

---

## Valve Connector

*Connection for the external VBOX. M12, 12-pin, connector J19 on the Side PCB.*

This pinout was taken from the schematic of the **TBox_Side V2.6**. It has not been measured on a device.

> **Picture here**

| Pin | Signal | Description |
|----:|--------|-------------|
| 1 | +24 V | Power Supply, fused |
| 2 | 5 V | Power Supply |
| 3 | FeedbackLoop | Function not described yet |
| 4 | Valve 5 | Digital Output |
| 5 | Valve 4 | Digital Output |
| 6 | Valve 3 | Digital Output |
| 7 | Valve 2 | Digital Output |
| 8 | Valve 1 | Digital Output |
| 9 | GND | Ground |
| 10 | A04 | Analog Input, fill level sensor |
| 11 | VBOX_PRS1 | Digital Input, capacitive sensor PRS1 |
| 12 | VBOX_PRS2 | Digital Input, capacitive sensor PRS2 |

:::warning[The VBox numbers its pins differently]

On the VBox itself, the pins are numbered in **mirrored order**, see [VBox connector](../vbox/overview.md#connector-to-the-tbox). It is not clear yet how the cable has to be wired. Do not make your own cable from these tables: a wrong connection can put 24 V on a signal pin.

:::

---

## HMI Connector

*Connection for the DWIN HMI display.*

> **Picture here**

| Pin | Signal | Description |
|----:|--------|-------------|
| 1 | HMI RX | UART Receive |
| 2 | HMI TX | UART Transmit |
| 3 | +24 V | Supply |
| 4 | Reserved | -- |
| 5 | GND | Ground |

---

## Programming Connector

*USB-C programming interface.*

| Connector | Purpose |
|-----------|---------|
| USB-C 1 | ESP32 Programming |
| USB-C 2 | ESP32 Programming / Debug |

:::warning

Do **not** connect the USB programming interfaces while the TBOX is powered from the mains supply.

:::

## RJ12 Dimmer Outputs

The TBOX provides **four independent RJ12 connectors** for controlling external **0–10 V dimmable devices**.

Each connector has the same pin assignment and is electrically identical.

:::note

From version 2026.12.9, the firmware drives **all four dimmers** separately, with on / off and brightness. This has **not been tested on the device yet**. Older firmware only drives **dimmer 1**, with the value from the display and without on / off.

:::

The output assignment can be modified internally by changing the **2.54 mm jumper configuration** on the PCB. By default, the connectors are configured as shown below.

| Pin | Default Signal | Description |
|----:|----------------|-------------|
| 1 | Not connected | -- |
| 2 | Not connected | -- |
| 3 | **0–10 V Output** | Analog dimming output |
| 4 | **GND** | Signal ground |
| 5 | Not connected | -- |
| 6 | Not connected | -- |

The default configuration is suitable for the majority of commercially available **0–10 V dimming interfaces**.

:::warning

Changing the jumper configuration requires opening the TBOX enclosure.

- Opening the enclosure **voids the warranty**.
- **Always disconnect the TBOX completely from the mains supply before opening the enclosure.**
- Wait until all internal capacitors have discharged before touching the electronics.
- An incorrect jumper configuration or accidental short circuit may permanently damage the output operational amplifier (op-amp).

Only qualified personnel should modify the jumper configuration.

:::

### Available Connectors

| Connector | Function |
|-----------|----------|
| Dimmer 1 | 0–10 V Output |
| Dimmer 2 | 0–10 V Output |
| Dimmer 3 | 0–10 V Output |
| Dimmer 4 | 0–10 V Output |