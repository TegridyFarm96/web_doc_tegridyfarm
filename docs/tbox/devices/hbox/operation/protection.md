---
title: Priorities and Protection
sidebar_position: 14
description: Who may switch a device and which limits always apply
---

import HBoxStatus from '@site/docs/tbox/devices/hbox/_hbox-status.mdx';

# Priorities and Protection

<HBoxStatus />

## Who wins?

Nothing (off) → program → manual mode → single device by hand

Whatever is further right takes priority.

| Level | How it is switched on | Effect |
|---|---|---|
| Program | Start a plant or enable your own program | Automation switches |
| **Manual mode** | Expert, [Devices](./devices.md) page | All programs pause, everything stays as it is at first |
| Single device | Devices page, **On** or **Off** | Only this device, automation continues alongside |

If you set a device to **Off** by hand, it stays off even if automation wants it on. This also applies to the protective functions: an exhaust set to **Off** does **not** come on by itself at 32 °C.

## Maximum run times

Some devices only run for a limited time when switched on by hand, so that a forgotten switch does no harm:

| Device | At most |
|---|---|
| Pump, valve | 5 minutes |
| CO₂ | 10 minutes |
| Heater, humidifier | 1 hour |
| Dimmer | same as the device on its socket |
| everything else | unlimited |

Afterwards the device returns to automatic. The general **Manual mode** has **no** time limit, and the panel points this out when you switch it on.

## Normal and expert

Everything that can change automation is behind the PIN of expert mode.

- The PIN has at least 4 digits and is set on the panel the first time you switch.
- After five wrong entries, input is locked for a minute.
- After 15 minutes without a touch the panel returns to normal by itself.

The PIN protects against changes on the screen. It is no protection against someone who can log in to the panel over the network.

## What the software does not replace

:::danger[Separate protective devices]

- **Heater:** overheating protection on the device
- **CO₂:** warning device in the room
- **Water:** a drip tray or a leak detector that disconnects the pump
- **Electricity:** residual current device

These devices must work even when panel and control box have failed.

:::
