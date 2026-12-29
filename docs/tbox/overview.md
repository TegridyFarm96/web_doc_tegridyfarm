---
id: overview
title: Overview
slug: /tbox
sidebar_position: 1
---

import Status from '@site/docs/tbox/_status.mdx';
import Safety from '@site/docs/tbox/_safety.mdx';

## Product Family Overview

![TBOX product family connection overview](/uml/tbox/overview_schematic.svg)

The TBOX product family provides modular control, switching and monitoring solutions.

The **TBOX** is the central control unit. Additional devices can be connected to extend the available sensors, actuators and control functions.

The TBox measures its housing temperature, power, energy and the connected sensors, and switches sockets, pumps and valves. You operate it on the display or through MQTT, for example from Home Assistant.

<Status />

<Safety />

## Get Started

1. [Install the TBox](./installation/overview.md): connect it to your Wi-Fi and search for the sensors.
2. [Check your sensors](./devices/sbox/overview.md#supported-sensors): see which ones deliver values.
3. [Add it to Home Assistant](./home-assistant.md), if you want to switch outputs from there.

All settings are explained under [Web Server](./devices/tbox/webserver.md). Please also read the [Known Limitations](./known-limitations.md). Which board and firmware a function needs is listed under [Versions and Compatibility](./versions.md).

## Available Devices

<div className="device-grid">

  <a className="device-card" href="./tbox/devices/tbox/overview">
    <h3>TBOX</h3>
    <img
      src="/uml/tbox/overview_schematic.svg"
      alt="TBOX"
    />
    <p>
      Central control unit for switching, monitoring and communication.
    </p>
  </a>

  <a className="device-card" href="./tbox/devices/sbox/overview">
    <h3>SBOX</h3>
    <img
      src="/uml/tbox/overview_schematic.svg"
      alt="SBOX"
    />
    <p>
      Sensor extension for digital, analog, OneWire and I²C sensors.
    </p>
  </a>

  <a className="device-card" href="./tbox/devices/pbox/overview">
    <h3>PBOX</h3>
    <img
      src="/uml/tbox/overview_schematic.svg"
      alt="PBOX"
    />
    <p>
      Connects up to five pumps and one fill level sensor.
    </p>
  </a>

  <a className="device-card" href="./tbox/devices/vbox/overview">
    <h3>VBOX</h3>
    <img
      src="/uml/tbox/overview_schematic.svg"
      alt="VBOX"
    />
    <p>
      Connects up to five valves, one fill level sensor and two capacitive sensors.
    </p>
  </a>

  <a className="device-card" href="./tbox/devices/hbox/overview">
    <h3>HBOX</h3>
    <img
      src="/uml/tbox/overview_schematic.svg"
      alt="HBOX"
    />
    <p>
      Human Machine Interface
    </p>
  </a>

</div>