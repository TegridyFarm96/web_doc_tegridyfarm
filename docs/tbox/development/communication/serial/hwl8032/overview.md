---
title: HLW8032
sidebar_position: 3
---

import Unverified from '@site/docs/tbox/_unverified.mdx';

<Unverified />

## Overview

The TBox uses the **HLW8032** energy measurement IC to monitor mains voltage, current, active power and accumulated energy.

The IC continuously transmits measurement telegrams over an asynchronous UART interface. No commands are required from the TBox. The firmware continuously receives and validates each telegram before updating the process values.

## Serial Interface

| Parameter | Value |
|-----------|-------|
| Interface | UART |
| Communication | Unidirectional (HLW8032 → TBox) |
| Baud Rate | **4800 Baud** |
| Data Bits | **8** |
| Parity | **None** |
| Stop Bits | **1** |
| Bit Order | LSB First |
| Frame Format | **8N1** |
| Transmission | Continuous |

## Telegram Structure

Each telegram consists of **24 bytes**. This table shows how the firmware code (version 2026.12.14) reads them:

| Byte | Description |
|------:|-------------|
| 0 | Start byte: `0x55` = normal, `0xF2` = no load |
| 1 | Always `0x5A` |
| 2–4 | Voltage parameter |
| 5–7 | Voltage register |
| 8–10 | Current parameter |
| 11–13 | Current register |
| 14–16 | Power parameter |
| 17–19 | Power register |
| 20–22 | Not evaluated, only part of the checksum |
| 23 | Checksum: sum of bytes 2–22, lower 8 bits |

Values with 3 bytes start with the highest byte. Each measured value is calculated from the parameter divided by the register.

The meaning of `0xF2` is taken from the Tasmota and ESPHome projects, not from the datasheet. Firmware before 2026.12.14 rejects these telegrams.

## Measured Values

The following process values are calculated from the received telegram.

| Value | Unit |
|--------|------|
| Voltage | V |
| Current | A |
| Active Power | W |
| Energy | kWh |

## Data Validation

Before a telegram is processed, the firmware verifies:

- Correct header
- Valid checksum
- Valid register values
- No UART framing errors

Invalid telegrams are discarded.

## No Load and Missing Telegrams

According to the firmware code, not tested on the device yet:

| Case | Result |
|------|--------|
| Start byte `0xF2`, valid checksum and plausible voltage, from version 2026.12.14 | 0 W and 0 A, the voltage is still measured |
| No valid telegram for 10 seconds, from version 2026.12.12 | Power, current and voltage are invalid. The energy counters stay |
| Gap of more than 10 seconds between two valid telegrams, from version 2026.12.12 | The gap is not counted as consumption |

**Energy yesterday** is the consumption of the previous day from version 2026.12.14. Before, it is the total up to yesterday. See also [Known Limitations](/docs/tbox/known-limitations#energy-values).

## Firmware Implementation

The HLW8032 driver is implemented as a dedicated firmware module.

Functions:

- Continuous UART reception
- Telegram parsing
- CRC / checksum verification
- Conversion to engineering units
- Energy accumulation
- Peak filtering before database update