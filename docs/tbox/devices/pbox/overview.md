---
title: PBox
sidebar_position: 1
description: Connect pumps and a fill level sensor to the TBox.
---

import Status from '@site/docs/tbox/_status.mdx';
import Safety from '@site/docs/tbox/_safety.mdx';

# PBox

The PBox (pump box) connects up to **5 pumps** and **one analog fill level sensor** to the TBox.

<Status />

Which board and firmware each function needs is listed under [Versions and Compatibility](../../versions.md#pbox).

<Safety />

## Pumps

Pumps are only switched **on and off**. The TBox does not dose: it does not stop a pump after a certain amount, even if a flow rate is entered.

### Maximum Run Time

*Newer firmware only, not tested on the device yet. With older firmware, a pump runs until it is switched off.*

The TBox is meant to switch each pump off once it has run for its maximum time without a break. This applies to operation on the display and through MQTT.

:::warning[Not an exact or guaranteed switch-off]

- **The pump can run longer than set.** The TBox cannot check the time while its program is held up, for example because the MQTT broker does not answer, while sensors are read or during a Wi-Fi search. In a simulation, a pump set to 60 seconds ran for up to 92 seconds. This has not been measured on a device. Version 2026.12.7 is meant to remove most of these causes.
- **If the I²C bus is blocked, the TBox cannot switch the pump off at all.** It then runs until you disconnect the TBox from power. Version 2026.12.7 reports this as alarm [E002](../tbox/alarms.md).
- **A restart resets the time.** If the display still commands `ON`, the pump runs once more for the full time after every restart.
- **There is no pause.** After the stop, a new `ON` starts the pump again immediately, for the full time.

:::

- **Set the time:** on the [PBox page](../tbox/webserver.md#pbox) under **Pump Max. Runtime (s)**, separately for each pump. Allowed are 1 to 3600 seconds, the default is 60 seconds.
- **It cannot be switched off:** invalid entries such as `0` keep the previous value.
- **Start again on the display:** switch the pump off and then on again.
- **Start again through MQTT:** send a new `ON`.
- Another `ON` while the pump is running does **not** extend the time.

When a pump is stopped this way, the [console](../tbox/webserver.md#console) shows `Pump 1 stopped, max. runtime reached` with the number of the pump. From version 2026.12.7, one of the alarms [E031 to E035](../tbox/alarms.md) is reported as well.

The maximum run time is not monitored during a firmware update. Switch the pumps off first. From version 2026.12.7, the TBox also switches all relays off when the update starts.

## Fill Level

The fill level is shown in **liters and percent**. For correct values, enter the maximum voltage and measuring range of your sensor and the height and volume of your tank on the [PBox page](../tbox/webserver.md#pbox).

The fill level does not protect against dry running or overflow.

:::warning[An open input looks like an empty tank]

If the sensor is not connected or its cable is broken, the TBox shows **0 L**. It cannot tell this apart from an empty tank.

:::

- Before version 2026.12.12, the level is shown about 5 % too high.
- The input measures up to about **9.5 V**. A sensor with 0–10 V therefore does not reach its full range.
- From version 2026.12.12, there is no value if the voltage, range, height or volume is set to 0.
