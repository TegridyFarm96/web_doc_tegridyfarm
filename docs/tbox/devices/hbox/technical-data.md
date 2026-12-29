---
title: Technical Data
sidebar_position: 3
description: Technical data of the HBox.
---

# Technical Data

The values were read from a running HBox. Points marked with * come from the documentation of the TBox and have not been measured.

| Property | Value |
|---|---|
| **Display** | 7-inch touch display, 1280 × 800 pixels |
| **Processor** | Rockchip RK3566, 4 cores, 64-bit |
| **Memory** | 4 GB |
| **Storage** | about 27 GB usable |
| **Operating system** | Debian 11 |
| **Network** | Wi-Fi and network port |
| **Supply** | +24 V through the TBox* |
| **Connector** | M12, 5-pin, A-coded* |

## Communication with the TBox

| Property | Value |
|---|---|
| **Interface** | Serial (UART) |
| **Speed** | 28800 baud |
| **Telegram length** | 124 bytes, about 43 ms |
| **Start byte** | `0xAA` |
| **Checksum** | Sum of all previous bytes, lowest byte only |
| **Connection lost** | Message after 30 seconds without a valid telegram |

The fields are described under [Serial Interface HMI](../../development/communication/serial/hmi/overview.md).

## Data Storage

| Data | Kept for |
|---|---|
| Single readings | about 3 days, then condensed for the [history](./operation/history.md) |
| Nightly backups | the last 7 |
| Manual backups | the last 5 |

Power consumption, dimensions, protection class and temperature range are not documented yet.
