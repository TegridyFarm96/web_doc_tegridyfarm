---
title: Actuator
sidebar_position: 1
---


## Overview

The actuator system defines all controllable outputs of the TBox. Each actuator is assigned a unique hardware number which is used throughout the firmware, communication protocol and Home Assistant integration.

## Hardware Configuration

| Hardware No. | Actuator | Description |
|-------------:|----------|-------------|
| 0 | Not Used | Reserved |
| 1 | Socket 1 | Device Function |
| 2 | Socket 2 | Device Function |
| 3 | Socket 3 | Device Function |
| 4 | Socket 4 | Device Function |
| 5 | Socket 5 | Device Function |
| 6 | Socket 6 | Device Function |
| 7 | Socket 7 | Phase Control Output |
| 8 | Pump 1 | Relay Output |
| 9 | Pump 2 | Relay Output |
| 10 | Pump 3 | Relay Output |
| 11 | Pump 4 | Relay Output |
| 12 | Pump 5 | Relay Output |
| 13 | Dimmer 1 | 0–10 V Output |
| 14 | Dimmer 2 | 0–10 V Output |
| 15 | Dimmer 3 | 0–10 V Output |
| 16 | Dimmer 4 | 0–10 V Output |
| 17 | Valve 1 | Relay Output |
| 18 | Valve 2 | Relay Output |
| 19 | Valve 3 | Relay Output |
| 20 | Valve 4 | Relay Output |
| 21 | Valve 5 | Relay Output |

## Relay Refresh

*Newer firmware (from version 2026.12.1), not tested on the device yet.*

The relays of sockets 1–6, the pumps and the valves are switched by an MCP23017 on the I²C bus. The firmware writes their state:

- immediately when an output changes,
- every second, even without a change,
- again after 250 ms if the MCP23017 reports an error.

If a switching command is lost on the bus, it is therefore repeated after about 1 second. This only works while the main loop is running and the I²C bus is working.