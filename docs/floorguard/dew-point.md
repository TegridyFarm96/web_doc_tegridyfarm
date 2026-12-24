---
title: Dew Point
sidebar_position: 4
description: What the dew point is, how the FloorGuard uses it and how to choose the warning limit.
---

# Dew Point

## What Is the Dew Point?

Air always contains some water. The **dew point** is the temperature at which this water starts to condense. You know the effect from a cold bottle in summer: the glass is colder than the dew point of the air, so it gets wet.

The same can happen to the pipes, the manifold and the floor when you cool with your underfloor system. When heating, the pipes are normally much warmer than the dew point.

The dew point rises with temperature and humidity:

| Room temperature | 40 % humidity | 50 % | 60 % | 70 % | 80 % |
|:---:|:---:|:---:|:---:|:---:|:---:|
| **20 °C** | 6.0 °C | 9.3 °C | 12.0 °C | 14.4 °C | 16.4 °C |
| **22 °C** | 7.8 °C | 11.1 °C | 13.9 °C | 16.3 °C | 18.4 °C |
| **24 °C** | 9.6 °C | 12.9 °C | 15.7 °C | 18.2 °C | 20.3 °C |
| **26 °C** | 11.3 °C | 14.8 °C | 17.6 °C | 20.1 °C | 22.3 °C |
| **28 °C** | 13.1 °C | 16.6 °C | 19.5 °C | 22.0 °C | 24.2 °C |

So a supply temperature of 18 °C is fine at 24 °C and 50 % humidity, but too cold at 24 °C and 70 %.

## How the FloorGuard Uses It

1. The BME280 measures the temperature and humidity of the room. From these, the FloorGuard calculates the dew point. It is the same for all circuits, because there is one room sensor.
2. For each circuit, the FloorGuard takes the **lower** temperature of supply and return.
3. It subtracts the dew point from this temperature. The result is the **dew point margin** of the circuit in kelvin (K). A difference of 1 K is the same as a difference of 1 °C.

### Example

The room has 24 °C and 60 % humidity, so the dew point is 15.7 °C. The warning limit is 2 K.

| Circuit | Supply | Return | Lowest | Margin | Result |
|:---:|:---:|:---:|:---:|:---:|:---|
| 01 | 19.0 °C | 21.5 °C | 19.0 °C | 3.3 K | OK |
| 02 | 17.2 °C | 20.0 °C | 17.2 °C | 1.5 K | Condensation risk |
| 03 | 15.0 °C | 18.5 °C | 15.0 °C | -0.7 K | Condensation risk, pipe is already below the dew point |

## The Lowest Temperature Counts

Condensation starts at the coldest point. When cooling, this is normally the supply. When heating, it is normally the return. The FloorGuard picks the lower value for you, so you do not have to switch between heating and cooling.

If a circuit has only one working sensor, the FloorGuard uses that one. With only a return sensor, the supply pipe can be colder than the margin suggests.

## Choose Your Warning Limit

**2 K** is a good starting point. It leaves room for sensor tolerances and for small differences between the rooms.

- **Choose a higher limit**, for example 3 K, if your rooms differ in humidity, if humidity rises quickly, or if your system reacts slowly.
- **Be careful with a lower limit.** At 0 K, the warning only comes when condensation can already form.

You set the limit on the [Warning](./webserver.md#warning) page. It applies to all circuits.

:::warning[What the warning cannot see]

The FloorGuard measures the pipes where you attached the sensors and the air at the room sensor. A more humid room or a colder pipe elsewhere can already be below the dew point. Use the warning in addition to the protection built into your heating and cooling system, not instead of it.

:::
