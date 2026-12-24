---
title: Installation
sidebar_position: 2
description: Connect the FloorGuard, the pipe sensors and the room climate sensor.
---

# Installation

## What You Need

- FloorGuard
- One DS18B20 temperature sensor for each pipe you want to monitor, up to 16
- BME280 room climate sensor with its cable (approx. 2 m)
- USB-C cable and a 5 V power supply with at least 1 A
- A 2.4 GHz Wi-Fi network
- Material to fix and insulate the sensors on the pipes, for example cable ties and pipe insulation

## Know the Ports

The ports are labelled on the enclosure. **V** stands for *Vorlauf* (supply), **R** for *Rücklauf* (return). The number is the circuit.

| Circuit | Supply | Return |
|:---:|:---:|:---:|
| 01 | V1 | R1 |
| 02 | V2 | R2 |
| 03 | V3 | R3 |
| 04 | V4 | R4 |
| 05 | V5 | R5 |
| 06 | V6 | R6 |
| 07 | V7 | R7 |
| 08 | V8 | R8 |

The room climate sensor has its own **climate port**.

:::warning[Similar plugs, different ports]

All ports use the same RJ9 plug. Connect the BME280 only to the climate port and the temperature sensors only to V1–V8 and R1–R8. Never connect telephone handsets or headsets, which use the same plug. The wiring is shown under [Sensor Connectors](./technical-data.md#sensor-connectors).

:::

## Step 1: Place the Box

Put the FloorGuard in a dry place near the manifold, within reach of the sensor cables and a power supply.

The enclosure is made of PLA, which softens when it gets hot. Keep the box off the manifold and the pipes. Only the sensors should touch them.

## Step 2: Attach the Pipe Sensors

1. Choose a circuit and write down which room it belongs to.
2. Fix one sensor to its **supply** pipe and one to its **return** pipe. The metal sleeve should lie flat against the pipe.
3. Cover the sensors with pipe insulation. Otherwise they also measure the surrounding air.
4. Plug the supply sensor into **V** and the return sensor into **R** with the same number.
5. Repeat for the other circuits. Leave unused ports empty.

The FloorGuard knows which port each sensor is plugged into, so there is nothing to assign afterwards. You can also connect or replace sensors while it is running.

:::tip[Fewer sensors than pipes?]

A circuit also works with a single sensor. For cooling, use the **supply** pipe, because it is normally the coldest point. See [Dew Point](./dew-point.md#the-lowest-temperature-counts).

:::

## Step 3: Place the Room Sensor

The dew point is only as good as the air the BME280 measures. Place it in the room, **outside the manifold cabinet**, and plug it into the climate port.

| Good | Avoid |
|:---|:---|
| Open spot with normal air circulation | Inside the manifold cabinet |
| Air that is typical for the cooled rooms | Next to windows or exterior doors |
| | Near radiators, heaters or other heat sources |
| | Direct sunlight |

One room sensor covers all circuits. If your rooms differ in humidity, place it in the **most humid room that you cool**.

## Step 4: Power On and Check

1. Connect the power supply to the USB-C port.
2. Continue with [Web Server → First Start](./webserver.md#first-start) and open the overview page.
3. Check that the room climate and every connected port show **Online**. This can take a few seconds.
4. Warm one sensor in your hand and check that the expected circuit reacts after you refresh the page.

## If Something Is Missing

| What you see | What to do |
|:---|:---|
| A port shows **No sensor** | Check the plug, then try the sensor in another port to see whether the sensor or the port is the cause. |
| Room climate shows **Offline** | Check that the BME280 is in the climate port. It is detected again automatically. |
| Dew point margin shows **-** | The circuit needs the room sensor and at least one pipe sensor. |
| Supply and return seem swapped | Check that the V sensor is on the supply pipe and the R sensor on the return pipe. |
| A temperature is slightly off | Set an [offset](./webserver.md#settings) for this sensor. |
