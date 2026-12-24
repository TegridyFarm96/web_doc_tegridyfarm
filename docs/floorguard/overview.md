---
id: overview
title: Overview
slug: /floorguard
sidebar_position: 1
description: FloorGuard – temperature and dew point monitoring for up to 8 underfloor heating and cooling circuits.
---

# FloorGuard

The **FloorGuard** monitors **water-based underfloor heating and cooling systems**. It measures the supply and return temperature of up to **8 circuits** and the climate of the room, and shows you for each circuit how close its pipes are to the **dew point**.

This matters most when you **cool** with your floor. If a pipe gets colder than the dew point of the room air, water condenses on it. The FloorGuard can warn you before that happens.

## What You Can Do With It

- See the supply and return temperature of every circuit
- See room temperature, humidity, air pressure and dew point
- Get a **condensation warning** per circuit, with a limit you choose
- Send all values to **Home Assistant**, where the device appears automatically
- Set everything up in the browser, without an app

:::info[The FloorGuard monitors, it does not control]

The FloorGuard does not switch pumps, valves or your heat pump. To react to a warning automatically, use an automation in [Home Assistant](./home-assistant.md#automate-the-warning).

:::

## Get Started

1. [Install the device](./installation.md): connect the pipe sensors and the room sensor.
2. [Set it up in the browser](./webserver.md): connect it to your Wi-Fi and your MQTT broker.
3. [Add it to Home Assistant](./home-assistant.md): show all circuits on your dashboard.

To understand the values and choose a warning limit, read [Dew Point](./dew-point.md). Specifications are listed under [Technical Data](./technical-data.md).
