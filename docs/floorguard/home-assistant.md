---
title: Home Assistant
sidebar_position: 5
description: Add the FloorGuard to Home Assistant and show all circuits with the FloorGuard Card.
---

# Home Assistant

The FloorGuard is mainly made for use with **Home Assistant**. It connects through MQTT and appears there automatically.

## Connect the FloorGuard

1. In Home Assistant, set up an MQTT broker, for example the **Mosquitto broker** add-on, and the **MQTT** integration.
2. Open the FloorGuard in your browser and enter the broker details on the [MQTT](./webserver.md#mqtt) page.
3. In Home Assistant, open **Settings → Devices & services → MQTT**. The device is called **TF FloorGuard**, followed by its ID.

You get these entities:

| Entity | Description |
|:---|:---|
| Circuit 01–08 Supply / Return | Pipe temperatures |
| Circuit 01–08 Dew Point | Dew point used for this circuit |
| Circuit 01–08 Dew Point Margin | Distance of the coldest pipe to the dew point |
| Circuit 01–08 Warning | Condensation risk, only if the [warning](./webserver.md#warning) is enabled |
| Room Temperature / Humidity / Pressure | Values of the room sensor |
| Dew Point | Dew point of the room air |
| Access Point | Switches the FloorGuard's own Wi-Fi network on or off |

All 8 circuits are always listed. Circuits without sensors are shown as unavailable, and you can disable them in Home Assistant.

## Show Your Circuits: FloorGuard Card

The free [**FloorGuard Card**](https://github.com/Iceman12rico/HA_FloorGuard_Card) shows your manifold on the dashboard, with supply, return and dew point for each circuit. You choose how many circuits it shows and name them after your rooms.

![FloorGuard Card with five heating circuits, each showing supply, return and dew point](/img/floorguard/ha-card-preview.svg)

*Example with sample values*

### Install the Card

With Home Assistant 2026.11 or newer:

1. Open the [FloorGuard Card in the Home Assistant Marketplace](https://my.home-assistant.io/redirect/marketplace_repository/?owner=Iceman12rico&repository=HA_FloorGuard_Card&category=plugin) and confirm adding the repository.
2. Install the card and reload your dashboard.

For a manual installation, follow the [instructions in the repository](https://github.com/Iceman12rico/HA_FloorGuard_Card#readme).

### Set Up the Card

1. Edit your dashboard and choose **Add card → FloorGuard**.
2. Under **Device**, select your **TF FloorGuard**. The card fills in the matching sensors. Check them before you save.
3. Under **Circuits**, choose how many circuits you use. The card removes circuits from the end, so it is easiest to use the ports from 1 upwards without gaps.
4. Open each circuit and enter a **name**, for example *Kitchen*.

No sensors connected yet? Enter a number instead of a sensor to try out the card.

The card shows the dew point, but not the margin or the warning. Add those entities to your dashboard separately if you want to see them there.

## Automate the Warning

[Enable the warning](./webserver.md#warning) first. This example sends a message when circuit 01 is at risk for 5 minutes, or when its values are missing for 5 minutes:

```yaml
alias: FloorGuard circuit 01
triggers:
  - trigger: state
    entity_id: binary_sensor.tf_floorguard_a1b2c3d4e5f6_circuit_01_warning
    to:
      - "on"
      - "unavailable"
    for: "00:05:00"
actions:
  - action: notify.persistent_notification
    data:
      title: FloorGuard
      message: "Circuit 01: condensation risk or missing values. Check your floor cooling."
```

Replace the entity with your own. Instead of a message, you can also raise the supply temperature or stop the cooling, if your system can be controlled from Home Assistant.

:::warning[If the FloorGuard loses power or Wi-Fi]

Home Assistant then keeps showing the **last received values**, and the warning does not change. Do not rely on this automation as your only protection against condensation.

:::

## Other Smart Home Systems

Any system that supports MQTT, such as Node-RED, can use the values. The **MQTT** page of the FloorGuard shows the base topic of your device, for example `tf_floorguard/A1B2C3D4E5F6`. Below it you find:

| Topic | Values |
|:---|:---|
| `V1/state` … `V8/state` | Supply temperature |
| `R1/state` … `R8/state` | Return temperature |
| `circuit_01/state` … `circuit_08/state` | Lowest temperature, dew point, margin and warning |
| `climate/state` | Room temperature, humidity, pressure and dew point |

The values are sent as JSON. The matching `availability` topics, for example `V1/availability`, contain `online` or `offline`.
