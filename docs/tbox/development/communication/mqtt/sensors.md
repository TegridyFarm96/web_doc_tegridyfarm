---
title: Sensors
sidebar_position: 4
---

import Status from '@site/docs/tbox/_status.mdx';

## Overview

The TBox publishes its sensor values to the MQTT broker. The values are registered in Home Assistant as `sensor` entities through MQTT Discovery. From version 2026.12.12, the two capacitive sensors are registered as `binary_sensor`.

<Status />

## Topics

```text
homeassistant/sensor/tbox<MAC>/sensor_<number>_<class>/config
homeassistant/sensor/tbox<MAC>/sensor_<number>_<class>/state
```

Capacitive sensors, from version 2026.12.12:

```text
homeassistant/binary_sensor/tbox<MAC>/sensor_40_state/<config|state>
homeassistant/binary_sensor/tbox<MAC>/sensor_41_state/<config|state>
```

| Element | Description |
|---------|-------------|
| `<MAC>` | MAC address of the TBox |
| `<number>` | Number of the sensor value |
| `<class>` | Key of the value: the Home Assistant device class, for example `temperature`, or one of the [additional keys](#additional-keys) |

## Payload

State messages are JSON. The key is the same as `<class>` in the topic:

```json
{"temperature": 23.5}
```

From version 2026.12.12, a value without a valid measurement is sent as `null`. Home Assistant should then show **unknown**:

```json
{"temperature": null}
```

### Additional Keys

Home Assistant has no matching device class for some values, or the TBox uses its own key:

| Key | Value | From firmware |
|-----|-------|---------------|
| `state` | Capacitive sensor, `ON` or `OFF` | 2026.12.12 |
| `gas_resistance` | Gas resistance of the BME680. Before: `aqi` | 2026.12.12 |
| `raw_signal` | VOC raw signal of the SGP40. Before: `aqi` | 2026.12.12 |
| `uv_index` | UV index of the VEML6075 | 2026.12.13 |
| `oxygen` | Oxygen of the SEN0322 | 2026.12.13 |
| `orp` | Redox potential of the EZO ORP, device class `voltage` | 2026.12.13 |

The old entries have to be [deleted once](../../../home-assistant.md#after-an-update-to-20261212-or-newer).

## Units

| Measurement | Unit |
|-------------|------|
| Temperature, dew point | °C |
| Humidity | % |
| Pressure | hPa |
| Illuminance | lx |
| CO₂, CO₂ equivalent | ppm |
| VOC (SGP30) | ppb |
| VOC raw signal (SGP40), UV index | No unit |
| Gas resistance (BME680) | kOhm |
| UVA, UVB | W/m² |
| Particulate matter PM1.0, PM2.5, PM10 | µg/m³ |
| Oxygen | % |
| Redox potential (ORP) | mV |
| Fill level | L and % |
| Energy | kWh |
| Power | W |
| Current | A |
| Voltage | V |

The fill level in % appears as `battery`.

## Timing

- State messages are retained and published about every 33 seconds.
- At most one sensor per minute is registered through Discovery. *Expected:* it takes more than 20 minutes until all sensors are registered.
- There is no offline message. If the TBox is offline, the last values stay visible.
- If an I²C sensor is missing, its last value is still published before version 2026.12.12. From that version, `null` is published after 3 failed attempts in a row.
- Before version 2026.12.12, the pressure of the BME680 is published in Pa, although the unit is hPa.

*Expected:* Before version 2026.12.12, capacitive sensors do not appear in Home Assistant.

Which sensors deliver values is listed under [SBox](../../../devices/sbox/overview.md#supported-sensors).
