---
title: Block editor
sidebar_position: 11
description: View, change and try out the automation programs
---

import HBoxStatus from '@site/docs/tbox/devices/hbox/_hbox-status.mdx';

# Block editor

<HBoxStatus />

The block editor shows the programs that the [plant](./plant.md) has created. You can change them or build your own.

## All programs

![Overview of the programs](/img/tbox/hbox/editor-overview.png)

Each tile is a program and names the devices it switches. The state is shown at the top:

| State | Meaning |
|---|---|
| **Running like this** | exactly this is running now |
| **Running – changes apply at once** | your own programs without a saved package |
| **Changed – not saved yet** | your change exists only in the editor |
| **Saved, not running** | **Switch on** starts this version |

If a control lacks a device, it is still listed, with a note about what is missing.

## One program

![Program made of blocks](/img/tbox/hbox/editor-program.png)

Values enter on the left, a device is switched on the right. Green lines carry on and off, blue lines carry numbers. Each input shows which reading or fixed number is applied to it.

| You want to | How |
|---|---|
| insert a block | tap an empty field and choose a block |
| connect two blocks | tap an output, then tap an input, or drag from one to the other |
| apply a reading or a fixed number | tap the input |
| remove a connection | tap the input, **Release** |
| change the values of a block | tap the block |
| see what is happening now | **Show values** |

![Choosing a block](/img/tbox/hbox/editor-blocks.png)

![Settings of a block](/img/tbox/hbox/editor-settings.png)

## Trying it out

![Program with current values](/img/tbox/hbox/editor-live.png)

**Show values** calculates the program with the current readings and writes the results next to the lines. Nothing is switched.

**Try for 60 seconds** in the menu **More**, however, really switches and then stops by itself.

:::warning

While trying out, connected devices start running. Check beforehand what is plugged into the sockets.

:::

## Saving

If the program belongs to a running plant, the panel asks what the change applies to:

| Choice | Effect |
|---|---|
| **Only for this phase** | automation applies again from the next phase |
| **For all following phases too** | the change stays until harvest |

Afterwards you can use **Save as template**. The template can then be chosen the next time you start a plant.

Your own programs without a plant get a name when saved, and the panel asks whether they should run right away. If a program is not finished, it is saved but not switched on. The problems button in the program shows what is missing.

## The "More" menu

| Where | Entry | Effect |
|---|---|---|
| Program | **Remove all blocks**, **Delete program** | cleans up, after asking |
| Overview | **Open saved versions** | loads an earlier version into the editor |
| Overview | **Open another phase** | shows the programs of another phase |
| Overview | **Choose devices for the plan** | decides before switching on which of several identical devices is used |
| Overview | **Stop running programs** | switches the running programs off |
| Overview | **Phase by time again** | ends a phase chosen by hand |
| Overview | **Calculate one cycle** | calculates one single time, for troubleshooting |

The menu only shows what is possible at the moment.
