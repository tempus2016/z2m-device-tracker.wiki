# Z2M Device Tracker

History, health checks and alerts for every device on your Zigbee2MQTT networks.

Ever had a device show up as `0x30eb5affff5cf5ca` and had no idea what it used to be? The tracker records every name, model, area and change, and keeps the record after the device is gone. It also watches each device's signal, battery and readings, and tells you when something needs attention.

It comes in two parts, both in the [same repository](https://github.com/tempus2016/z2m-device-tracker):

| Part | What it does |
| --- | --- |
| **App** | Listens to Zigbee2MQTT over MQTT, keeps the history, runs the health checks and sends alerts. Opens as **Zigbee Tracker** in the sidebar. Required. |
| **Integration** | Optional. Adds summary sensors, a battery to-do list and calendar, actions for automations, dashboard cards and Repairs issues you can fix from Home Assistant. |

## Start here

| I want to… | Read |
| --- | --- |
| Install it | [Installation](Installation) |
| Change a setting | [Configuration](Configuration) |
| Find a device or see what it used to be | [Devices and history](Devices-and-History) |
| Understand a health warning | [Health checks](Health-Checks) |
| Get alerts on my phone or in automations | [Alerts and notifications](Alerts-and-Notifications) |
| See which router each device uses | [Network map](Network-Map) |
| Update device firmware, or let it happen overnight | [Firmware updates](Firmware-Updates) |
| Pair a device, or move it to a closer router | [Pairing and moving devices](Pairing-and-Moving-Devices) |
| Swap a dead device for a new one | [Replacing a device](Replacing-a-Device) |
| Know which batteries to buy | [Batteries](Batteries) |
| Use tracker data in automations | [Home Assistant entities](Home-Assistant-Entities) |
| Add a dashboard card, the battery to-do list or actions | [Integration and card](Integration-and-Card) |
| Use the sidebar in my language | [Configuration](Configuration#language) |
| Back up or export the history | [Backup and data](Backup-and-Data) |
| Fix something that isn't working | [Troubleshooting](Troubleshooting) |

## What it needs

- Home Assistant OS or a Supervised install, because the app is a Home Assistant app (add-on). A plain container install of Home Assistant can't run apps.
- Zigbee2MQTT, one or more instances, publishing to the MQTT broker Home Assistant uses (normally the Mosquitto broker app).
- For the optional integration: Home Assistant 2025.1 or newer, and HACS.

## The sidebar at a glance

![The Devices tab in dark mode: every device with its area, model, status, battery and signal](https://raw.githubusercontent.com/tempus2016/z2m-device-tracker/main/docs/images/devices-dark.png)

| Tab | What's on it |
| --- | --- |
| **Devices** | Every device, current and removed, with search and filters. Open one for its details, history, long-range trends, battery and notes. |
| **Health** | Everything that needs attention, plus coordinator health, radio channels and batteries to buy. |
| **Updates** | Every device with a firmware update, installed one at a time, with an optional overnight window. See [Firmware updates](Firmware-Updates). |
| **Activity** | A day-by-day log of joins, leaves, renames, removals, outages and battery changes. |
| **Map** | Interactive mesh map from the routing scan, or a floor plan grouped by Home Assistant floor and area, with advice and before/after comparison. |
| **Settings** | Notifications, checks, thresholds, routing scan, entities, language, backup, import and export. |
