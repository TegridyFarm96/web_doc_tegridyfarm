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

<Safety />

## Pumps

Pumps are only switched **on and off**. The TBox does not dose: it does not stop a pump after a certain amount, even if a flow rate is entered.

## Fill Level

The fill level is shown in **liters and percent**. For correct values, enter the maximum voltage and measuring range of your sensor and the height and volume of your tank on the [PBox page](../tbox/webserver.md#pbox).

The fill level does not protect against dry running or overflow.
