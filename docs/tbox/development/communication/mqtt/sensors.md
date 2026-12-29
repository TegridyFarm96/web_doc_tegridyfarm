---
title: Sensors
sidebar_position: 4
---

import Status from '@site/docs/tbox/_status.mdx';

## Overview

The TBox publishes its sensor values to the MQTT broker. The values are registered in Home Assistant as `sensor` entities through MQTT Discovery.

<Status />

## Topics

```text
homeassistant/sensor/tbox<MAC>/sensor_<number>_<class>/config
homeassistant/sensor/tbox<MAC>/sensor_<number>_<class>/state
```

| Element | Description |
|---------|-------------|
| `<MAC>` | MAC address of the TBox |
| `<number>` | Number of the sensor value |
| `<class>` | Home Assistant device class, for example `temperature` |

## Payload

State messages are JSON. The key is the device class:

```json
{"temperature": 23.5}
```

## Units

| Measurement | Unit |
|-------------|------|
| Temperature, dew point | °C |
| Humidity | % |
| Pressure | hPa |
| Illuminance | lx |
| CO₂ | ppm |
| Fill level | L and % |
| Energy | kWh |
| Power | W |
| Current | A |
| Voltage | V |

The fill level in % appears as `battery`.

## Timing

- State messages are retained and published about every 33 seconds.
- At most one sensor per minute is registered through Discovery. *Expected:* it takes more than 20 minutes until all sensors are registered.
- There is no offline message. The last values stay visible. If an I²C sensor is missing, its last value is still published.
- The pressure of the BME680 is published in Pa, although the unit is hPa.

*Expected:* Capacitive sensors do not appear in Home Assistant.

Which sensors deliver values is listed under [SBox](../../../devices/sbox/overview.md#supported-sensors).
