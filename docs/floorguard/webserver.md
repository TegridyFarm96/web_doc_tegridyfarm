---
title: Web Server
sidebar_position: 3
description: Connect the FloorGuard to Wi-Fi and adjust its settings in the browser.
---

# Web Server

You set up the FloorGuard in your browser, on a phone, tablet or computer.

## First Start

1. Power on the FloorGuard. It opens its own Wi-Fi network.
2. Connect your phone or computer to this network:

   - **Network:** `FloorGuard_XXXXXX` *(the last 6 characters are different on every device)*
   - **Password:** not listed in this documentation

3. Open `http://192.168.4.1` in your browser. If your phone reports that the network has no internet, stay connected.
4. Tap **WiFi**, select your home network, enter its password and tap **Save WiFi**. The connection to the FloorGuard may drop for a moment.
5. Open the **WiFi** page again. When it shows **WiFi connected: Yes**, write down the **WiFi IP**.
6. Connect your phone or computer to your home network again and open the address you wrote down, for example `http://192.168.1.50`.

:::tip

Set your router to always give the FloorGuard the same IP address, so you can bookmark it.

:::

## Overview

The start page shows:

- **Room climate:** temperature, humidity, air pressure and dew point
- **Circuits:** supply, return, dew point and dew point margin for each circuit, plus the warning if it is enabled
- **Ports:** status and temperature of each connected sensor

The page does not update by itself. Tap **Refresh** for new values.

## Settings

Here you can correct each temperature sensor with an **offset** from -5.0 to +5.0 °C. The offset is added to the measured value.

For example, if a sensor shows 21.5 °C and a reliable thermometer at the same spot shows 21.0 °C, enter `-0.5`. Tap **Save settings** when you are done.

If you replace a sensor, check the offset of its port. It is stored for the port, not for the sensor.

## Warning

The condensation warning is **disabled** when the device is new. Enable it if you use your floor for cooling.

| Setting | Meaning | Default |
|:---|:---|:---:|
| Enable warning | Switches the warning on or off for all circuits | Disabled |
| Margin (K) | Warns when the coldest pipe of a circuit is this close to the dew point, or closer. 0 to 10 K. | 2.0 K |

The overview page then shows **OK** or **Condensation risk** for each circuit. [Dew Point](./dew-point.md#choose-your-warning-limit) explains how to choose the margin.

## MQTT

MQTT sends the values to Home Assistant or another smart home system.

| Setting | What to enter |
|:---|:---|
| MQTT Server | IP address or name of your MQTT broker. With the Home Assistant Mosquitto add-on, this is the IP address of Home Assistant. |
| MQTT Port | Normally `1883` |
| Username / Password | The login for your MQTT broker |
| Publish Interval | How often values are sent: 5, 10 *(default)*, 30 or 60 seconds |
| Enable MQTT | Enabled, or Disabled if you only use the web pages |

Some fields may already be filled in. Replace them with your own details. After saving, reload the page: the status should be **Connected**.

## System

Shows the network details and lets you:

- **Reboot** the device. Your settings are kept.
- Do a **Factory reset**. This deletes Wi-Fi, MQTT, warning and offset settings. Tap **Reboot** afterwards to complete it, then start again with [First Start](#first-start).

## Good to Know

- **Wi-Fi not available:** The FloorGuard's own network stays on and the device keeps trying to reconnect to your Wi-Fi. It pauses these attempts while a phone or computer is connected to its own network.
- **Switching off its own network:** Once the FloorGuard is connected to your Wi-Fi, you can switch off its own network with the **Access Point** switch in Home Assistant. It comes back on after a restart or when your Wi-Fi is lost.
- **Security:** The web pages have no login. Anyone in the same network can open them and see the saved passwords. Use the FloorGuard only in a network you trust and never make it reachable from the internet.
