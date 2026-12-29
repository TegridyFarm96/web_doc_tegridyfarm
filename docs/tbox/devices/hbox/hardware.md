---
title: Hardware
sidebar_position: 2
description: Connection of the HBox to the TBox.
---

# Hardware

## Connector to the TBox

The HBox is connected to the [HMI connector of the TBox](../tbox/hardware.md#hmi-connector): M12, 5-pin, A-coded. One cable carries supply and data.

| Pin | Signal | Description |
|----:|--------|-------------|
| 1 | HMI RX | UART receive |
| 2 | HMI TX | UART transmit |
| 3 | +24 V | Supply |
| 4 | Reserved | -- |
| 5 | GND | Ground |

:::warning[Pinout as seen from the TBox]

The table shows the pins on the **TBox**. The pinout on the HBox itself has not been checked. Do not make your own cable from this table: a wrong connection can put 24 V on a signal pin.

:::

## Network

The HBox has Wi-Fi and a network port. It recognises a network cable by itself. You set up Wi-Fi in the [settings](./operation/settings.md#connecting-to-wi-fi).

Control does not need a network. Without internet, however, the clock can be wrong after a power failure, and light and watering depend on the time.
