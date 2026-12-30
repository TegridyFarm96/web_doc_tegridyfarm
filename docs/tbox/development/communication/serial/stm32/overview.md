---
title: STM32 Phase Control
sidebar_position: 4
---

import Unverified from '@site/docs/tbox/_unverified.mdx';

<Unverified />

:::note

Socket 7 is still in development. Its behavior has not been confirmed on the device.

:::

:::warning[Known faults in the firmware]

This page describes the intended telegram. According to the firmware code (version 2026.12.14, not tested on the device yet), these faults are known:

- **Incomplete telegram, before version 2026.12.10:** Only the first 4 of the 6 bytes are sent. Byte 4 and the checksum in byte 5 are missing. In a calculation model, the STM32 rejects almost everything, but accepts single values such as 34 % and then no off anymore. From version 2026.12.10, all 6 bytes are sent.
- **67 % and 81 % can be rejected, in version 2026.12.10:** If the STM32 starts receiving in the middle of a telegram or loses a byte, it does not get back in step. It then rejects these two values and keeps the old one, because the setpoint (67 %) or the checksum (81 %) equals the start byte `0xAA`. All other values and off still arrive. This was only found with the model, not seen on the device. From version 2026.12.11, the TBox avoids these two values, see [Setpoint Conversion](#setpoint-conversion). The STM32 still does not get back in step.
- **Value from the display is not used:** On always means 100 % when socket 7 is operated on the display.
- **Off is not off, before version 2026.12.9:** When socket 7 is switched off on the display, a setpoint of 10 % is still sent. From version 2026.12.9, off sends the setpoint 0. How the STM32 reacts to this has not been tested on the device yet.

The model is based on the STM32 program of 2025-05-30. It is not confirmed that this program is on the device.

:::

:::warning[Possible faults in the STM32 program]

These points were only found by reading the STM32 program. They have not been measured and are still open:

- **Off and up to 10 %:** An ignition pulse is possible.
- **100 %:** The output is cleared again immediately.
- **Receive overrun:** After it, the STM32 does not listen anymore and keeps the last value. Off then no longer works either.

:::

## Overview

The STM32 controls the dimmable 230 V AC socket using phase-angle control.

The ESP32 periodically sends the mains frequency and the required output setpoint to the STM32 through a unidirectional serial connection.

```text
ESP32 → STM32
```

The STM32 does not send any data back to the ESP32.

The output is intended exclusively for resistive loads with a maximum permitted power of **200 W**.

## Program Function

The ESP32 firmware performs the following tasks:

- Creates a fixed 6-byte telegram
- Adds the configured mains frequency
- Converts the output setpoint from `0...100 %` to `0...255`
- Calculates the telegram checksum
- Periodically transmits the telegram to the STM32, on every 4th call of the function
- From version 2026.12.10: sends off three times in a row when a firmware update starts, in case the STM32 misses a telegram

The STM32 uses the received frequency and setpoint to control the phase-angle output.

## Communication Direction

| Sender | Receiver | Direction |
|--------|----------|-----------|
| ESP32 | STM32 | Unidirectional |

No acknowledgement or process data is returned by the STM32.

## Serial Interface

| Parameter | Value |
|-----------|-------|
| Interface | UART |
| ESP32 Interface | Serial2 |
| Communication | Unidirectional |
| Sender | ESP32 |
| Receiver | STM32 |
| Telegram Length | 6 bytes |
| Baud Rate | 4800 |
| Data Bits | 8 |
| Parity | Even |
| Stop Bits | 1 |

The ESP32 uses the receive line of the same interface for the energy measurement (HLW8032).

## Telegram Structure

| Byte | Description | Value / Range |
|-----:|-------------|---------------|
| 0 | Start Byte | `0xAA` |
| 1 | Mains Frequency | `50` (`POWER_GRID_FREQUENCY`) |
| 2 | Socket Setpoint | `0...255` |
| 3 | Reserved | `0` |
| 4 | Reserved | `0`, must stay `0`, see [Checksum](#checksum) |
| 5 | Checksum | Sum of bytes `0...4`, lower 8 bits |

## Setpoint Conversion

The requested output setpoint is received internally as a percentage from `0...100 %`.

Before transmission, the ESP32 converts the percentage to an 8-bit value:

```cpp
telegram[2] = (setpoint * 255) / 100;
```

| Setpoint | Transmitted Value |
|---------:|------------------:|
| `0 %` | `0` |
| `25 %` | `63` |
| `50 %` | `127` |
| `75 %` | `191` |
| `100 %` | `255` |

Integer division is used, so intermediate values are rounded down.

From version 2026.12.11, the TBox sends **1 less** (0.4 %) if the setpoint or the checksum would equal the start byte `0xAA`. At 50 Hz, this affects two values:

| Setpoint | Calculated Value | Transmitted Value |
|---------:|-----------------:|------------------:|
| `67 %` | `170` | `169` |
| `81 %` | `206` | `205` |

The setpoint `0` is never changed. The telegram structure is the same as before.

## Checksum

The checksum is calculated by adding bytes `0...4`.

Only the lowest 8 bits of the result are transmitted:

```cpp
uint16_t sum = 0;

for (int i = 0; i < telegramSize - 1; i++) {
    sum += telegram[i];
}

checksum = sum & 0xFF;
```

The STM32 compares its own sum with byte `5`. According to the TBox firmware, it only adds bytes `0...3`. Both results are the same only as long as byte `4` is `0`, so byte `4` must not be used.

## Default Telegram

During initialization, the transmission buffer is prepared with an output setpoint of zero:

| Byte | Initial Value |
|-----:|---------------|
| 0 | `0xAA` |
| 1 | `50` |
| 2 | `0` |
| 3 | `0` |
| 4 | `0` |
| 5 | `0xDC` (calculated checksum) |

This ensures that the initial command represents an inactive output.

## Load Restrictions

| Parameter | Value |
|-----------|-------|
| Supply Voltage | 230 V AC |
| Mains Frequency | 50 Hz, depending on configuration |
| Control Method | Phase-angle control |
| Load Type | Resistive loads only |
| Maximum Permitted Load | 200 W |
| Integrated Fuse | 1 A |