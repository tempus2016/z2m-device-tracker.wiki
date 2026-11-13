# Devices and history

The **Devices** tab lists every device the tracker knows about, including ones that have left the network.

## The device list

![The device list with search, filter chips and area grouping](https://raw.githubusercontent.com/tempus2016/z2m-device-tracker/main/docs/images/devices.png)

Search matches names, former names, models, manufacturers, areas and IEEE addresses. The filter chips narrow the list:

| Filter | Shows |
| --- | --- |
| **All** | Every device still on a network. |
| **Needs attention** | Devices that are offline, unidentified or have a warning. |
| **Offline** | Devices Zigbee2MQTT reports as unavailable. |
| **Unidentified** | Devices that joined but whose interview never completed. |
| **Battery** | Devices that report a battery level. |
| **Removed** | Devices that are no longer on any network. |

**Group by area** splits the list by room. Click a column heading to sort by name, area, model, status, battery, signal or last seen. On a wide screen, the arrow keys move up and down the list while the side panel is open.

## A device's details

![A device's History tab: its names and logbook](https://raw.githubusercontent.com/tempus2016/z2m-device-tracker/main/docs/images/device-history.png)

Open a device to see its tabs:

| Tab | What's on it |
| --- | --- |
| **Info** | Model, manufacturer, firmware, power source, network, area, IEEE address, radio maker (worked out from the address, useful for devices Zigbee2MQTT couldn't identify), its traffic (messages an hour over the last 6 hours, its usual rate, messages in the last 24 hours, and Zigbee2MQTT's own message, leave and address-change counters), its current and lost bindings, and the device's capabilities. |
| **Health** | Current problems, signal over the last 7 days, availability and 30-day uptime, monitored readings, and routing from the last scan. |
| **History** | Every name the device has had, and its logbook: joins, leaves, renames, interviews, reconfigures, firmware updates, battery changes, and bindings added, removed, restored or unbound. |
| **Battery** | Only for battery devices. See [Batteries](Batteries). |
| **Notes** | Free-text notes and asset details. |

### Actions

From a device you can:

- **Reconfigure** it. Asks Zigbee2MQTT to re-send the device's reporting setup. This is the first fix for a [frozen reading](Health-Checks#frozen-reading).
- **Rename or set area.** Renames the device in Zigbee2MQTT (and its Home Assistant entities with it), and sets its area in Home Assistant. Names can't contain `+` or `#` or end with `/`.
- **Check for a firmware update** and **update** it over the air. See [Pairing and moving devices](Pairing-and-Moving-Devices#firmware-updates).
- **Move** it to another router. See [Pairing and moving devices](Pairing-and-Moving-Devices#moving-a-device-to-another-router).
- **Forget** it. Deletes the device and all its history from the tracker. Only use this for a device you never want to see again: if it's still on the network, it's added back as new.

## What is recorded

For each device the tracker keeps:

- **Names.** The current Zigbee2MQTT name, every earlier name with the date it changed, and the Home Assistant name if you renamed it there.
- **Hardware.** Model, manufacturer, firmware version and date, power source, device type (router or end device).
- **Membership.** First seen, last seen, joins, leaves and the date it was removed.
- **Availability.** Online and offline changes, and outages used for the 30-day uptime.
- **Signal.** Hourly averages of link quality (LQI), kept for 14 days.
- **Battery.** One reading a day, kept for 400 days, plus your replacement records.
- **Bindings.** The current bindings Zigbee2MQTT reports, and any that disappeared. A binding removed with Zigbee2MQTT's Unbind is logged as unbound rather than lost. See [Binding lost](Health-Checks#binding-lost).
- **Traffic.** Hourly message counts, for the message rates and the [chatty device](Health-Checks#chatty-device) check.
- **Readings.** For temperature, humidity, pressure, CO₂, VOC, PM2.5 and soil moisture: the last value and when it last changed, for the frozen-reading check.

The **Activity** tab shows the same events across all devices, newest first, grouped by day. It keeps the latest 3000 events.

## Notes and asset details

The **Notes** tab has a free-text note (up to 2000 characters) and asset fields: purchase date, shop, price, warranty end date, location and serial number. Notes are a good place for "what is this, where is it, why was it removed?". They are included in the [CSV export](Backup-and-Data#csv-export).

## Replacements

![A re-paired sensor offered as a possible replacement for the removed device with the same name](https://raw.githubusercontent.com/tempus2016/z2m-device-tracker/main/docs/images/device-link.png)

When you replace a broken device and give the new one the same name, the tracker notices that a removed device had that name and shows **Possibly replaces …** with a **Link** button. Linking:

- shows the old device's history on the new one;
- copies the note and asset details across if the new device has none;
- adds a "linked" entry to both logbooks.

You can unlink them again from the new device.

## Removed devices

![The Activity tab, a day-by-day log of joins, renames, removals and outages](https://raw.githubusercontent.com/tempus2016/z2m-device-tracker/main/docs/images/activity.png)

A device that leaves stays in the tracker with status **removed**, along with its names, notes and history. That's how a device that rejoins later as `0x…` can still be recognised: its IEEE address doesn't change, so it picks up its old record.
