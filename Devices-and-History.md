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
| **Critical** | Devices marked as [critical](#critical-devices). |
| **Removed** | Devices that are no longer on any network. |

**Group by area** splits the list by room. Click a column heading to sort by name, area, model, status, battery, signal or last seen. On a wide screen, the arrow keys move up and down the list while the side panel is open.

On a phone, the battery and signal columns are hidden and shown in each row's second line instead, and the sidebar's tabs (Devices, Health and the rest) move to a bar at the bottom of the screen.

## A device's details

![A device's History tab: its names and logbook](https://raw.githubusercontent.com/tempus2016/z2m-device-tracker/main/docs/images/device-history.png)

Open a device to see its tabs:

| Tab | What's on it |
| --- | --- |
| **Info** | Model, manufacturer, firmware, power source, network, area, IEEE address, radio maker (worked out from the address, useful for devices Zigbee2MQTT couldn't identify), its traffic (messages an hour over the last 6 hours, its usual rate, messages in the last 24 hours, and Zigbee2MQTT's own message, leave and address-change counters), its current and lost bindings (with **Restore** for lost ones), and the device's capabilities. The **Critical device** switch and, for mains devices, the **Ping** button are at the top. |
| **Health** | Current problems, signal over the last 7 days, availability and 30-day uptime, monitored readings, routing from the last scan, **When this device alerts**, **Expected reporting** and **Limits for this device**. |
| **Trends** | Link quality and battery over 24 hours, 7, 30 or 90 days, and for routers the nightly reply time. See [Trends](#trends). |
| **History** | Every name the device has had, and its logbook: joins, leaves, renames, interviews, reconfigures, firmware updates, battery changes, and bindings added, removed, restored or unbound. For an end device, also the router it connected through in each recent routing scan, and the one with the best link. |
| **Battery** | Only for battery devices. See [Batteries](Batteries). |
| **Notes** | Free-text notes and asset details. |

### Actions

From a device you can:

- **Reconfigure** it. Asks Zigbee2MQTT to re-send the device's reporting setup. This is the first fix for a [frozen reading](Health-Checks#frozen-reading).
- **Rename or set area.** Renames the device in Zigbee2MQTT (and its Home Assistant entities with it), and sets its area in Home Assistant. Names can't contain `+` or `#` or end with `/`.
- **Check for firmware update** and **Update** it over the air. See [Firmware updates](Firmware-Updates).
- **Ping** it (mains devices only). See [Ping](#ping).
- **Change router**: move it to another router. See [Pairing and moving devices](Pairing-and-Moving-Devices#moving-a-device-to-another-router).
- **Replace…** it with a new device, when it's offline, silent, unidentified or removed. See [Replacing a device](Replacing-a-Device).
- **Forget** it. Deletes the device and all its history from the tracker. Only use this for a device you never want to see again: if it's still on the network, it's added back as new.

### Restoring lost bindings

A device's **Bindings** list on the Info tab shows its current bindings and any it has lost. Each lost binding has a **Restore** button, and **Restore all** appears when there are several. The same button is on the [Binding lost](Health-Checks#binding-lost) problem.

Restoring asks Zigbee2MQTT to re-create the binding. It works for bindings to another device, to a group, or to the coordinator (which it does with a reconfigure). It asks you first, and can take up to a minute per binding. A battery device may be asleep, so press a button on it just before you confirm. The result shows at the bottom of the screen.

## Critical devices

![A critical device's Info tab, with the Critical tag, the Ping button and the Critical device switch](https://raw.githubusercontent.com/tempus2016/z2m-device-tracker/main/docs/images/device-info.png)

Turn on **Critical device** on the Info tab for devices that must never fail quietly, such as smoke and leak sensors or the freezer plug. A critical device alerts sooner when it goes offline (after `critical_offline_minutes`, default 5), sends high-priority phone alerts, and alerts straight away during quiet hours. It has a red **Critical** tag and its own filter in the device list. See [Critical devices](Alerts-and-Notifications#critical-devices).

## Expected reporting

![A device's Health tab: when it alerts, Expected reporting and Limits for this device](https://raw.githubusercontent.com/tempus2016/z2m-device-tracker/main/docs/images/device-health.png)

Zigbee2MQTT decides when a device is offline: by default after 10 minutes for mains devices and 25 hours for battery devices. For a device that should report more often, set your own limit on its **Health** tab under **Expected reporting**, from 30 seconds to 7 days, in seconds, minutes or hours. If the device sends nothing for that long, the [Stopped reporting](Health-Checks#stopped-reporting) check flags it, even while Zigbee2MQTT still shows it online.

The tab shows how often the device usually reports ("Usually one message every …"). Set the limit a little above that. **Turn off** clears it.

The check is off for every device until you set a limit. It is skipped while that device's Zigbee2MQTT is offline, so a network outage raises one alert, not one per device. To set it for many devices at once, see [Expected reporting for many devices](Configuration#expected-reporting-for-many-devices).

## When this device alerts

The Health tab's **When this device alerts** shows how long this device takes to alert, step by step: its last message, when Zigbee2MQTT marks it offline (with where that timeout comes from: the mains or battery default, set in Zigbee2MQTT, or set for this device), the offline alert delay, and Expected reporting if set. See [When a device alerts](Alerts-and-Notifications#when-a-device-alerts).

## Limits for one device

A device can have its own **Low battery at** level (battery devices) and **Reading unchanged for** time (devices with monitored readings), under **Limits for this device** on its Health tab. Each row shows the value from Settings for comparison. **Use Settings values** removes the device's own limits.

## Ping

Mains devices have a **Ping** button on the Info tab. It reads one attribute (the Basic cluster's ZCL version, the same read Zigbee2MQTT's availability check uses) and shows how long the reply took, for example "Replied in 42 ms", or "No reply in 10 s". Nothing is written to the device. Battery devices sleep, so they have no Ping button.

Every night, the hour after the [routing scan](Network-Map#routing-scans) (04:00 when `networkmap_hour` is `-1`), the app pings each online router once, one at a time, 2 seconds apart. A router's **Trends** tab shows the last 14 nights as **Nightly reply time, last 14 days**, and the [Router getting slower](Health-Checks#router-getting-slower) check uses them. 30 nights are kept.

Ping uses Zigbee2MQTT's `bridge/request/action` API, so it needs Zigbee2MQTT 2.7 or newer. The time includes the trip through MQTT and Zigbee2MQTT, a few milliseconds.

## Trends

![A device's Trends tab: link quality over 30 days with a daily min–max band, and battery with a replacement and a projection to 10 %](https://raw.githubusercontent.com/tempus2016/z2m-device-tracker/main/docs/images/trends.png)

The **Trends** tab shows how a device's signal and battery have changed. Pick **24 h**, **7 d**, **30 d** or **90 d**.

- **Link quality (LQI)**: the hourly average for 24 h and 7 d, or the daily average for 30 d and 90 d, over a shaded band from each day's lowest to highest reading. A line marks the weak level (below 50).
- **Battery** (battery devices only): the daily readings, a mark for each battery replacement, and a dashed projection to when it reaches 10 %. The 24 h range shows the last 7 days of battery, because devices report it about once a day.

![A Trends chart showing the date and value under the pointer](https://raw.githubusercontent.com/tempus2016/z2m-device-tracker/main/docs/images/chart-hover.png)

Point at a chart, or touch it on a phone, to see the date and value at that spot. This works on every chart in the sidebar, including the signal chart on the Health tab and the memory chart under Coordinators.

Under the charts are the average LQI for the range, the LQI trend (change per month, or **Steady**), and for battery devices the drain per month and the month it reaches 10 %. The projection uses the same [estimate](Batteries#estimates) as the Battery tab, so it needs two weeks of falling readings since the last battery change.

## Names and areas from Home Assistant

The tracker links each Zigbee device to its device in Home Assistant. For a linked device, the area and the name you gave it in Home Assistant come from Home Assistant.

The tracker follows Home Assistant's device, area and entity registries as they change. Rename a device or change its area in Home Assistant, or pair a new one, and the tracker shows it within about 5 seconds. You don't need to restart the app.

A device you've only just paired can have its area set straight away, from **Rename or set area** or the pairing dialog.

## What is recorded

For each device the tracker keeps:

- **Names.** The current Zigbee2MQTT name, every earlier name with the date it changed, and the Home Assistant name if you renamed it there.
- **Hardware.** Model, manufacturer, firmware version and date, power source, device type (router or end device).
- **Membership.** First seen, last seen, joins, leaves and the date it was removed.
- **Availability.** Online and offline changes, and outages used for the 30-day uptime.
- **Signal.** Hourly averages of link quality (LQI), kept for 14 days, and a daily average, minimum and maximum, kept for 90 days.
- **Battery.** One reading a day, kept for 400 days, plus your replacement records.
- **Bindings.** The current bindings Zigbee2MQTT reports, and any that disappeared. A binding removed with Zigbee2MQTT's Unbind is logged as unbound rather than lost. See [Binding lost](Health-Checks#binding-lost).
- **Traffic.** Hourly message counts, for the message rates, the [chatty device](Health-Checks#chatty-device) check and the usual gap used by [Expected reporting](#expected-reporting).
- **Reply times.** For routers, the nightly [ping](#ping) time, kept for 30 nights.
- **Readings.** For temperature, humidity, pressure, CO₂, VOC, PM2.5 and soil moisture: the last value and when it last changed, for the frozen-reading check.

The **Activity** tab shows the same events across all devices, newest first, grouped by day. It keeps the latest 3000 events.

## Notes and asset details

The **Notes** tab has a free-text note (up to 2000 characters) and asset fields: purchase date, shop, price, warranty end date, location and serial number. Notes are a good place for "what is this, where is it, why was it removed?". They are included in the [CSV export](Backup-and-Data#csv-export).

## Replacements

![A re-paired sensor offered as a possible replacement for the removed device with the same name](https://raw.githubusercontent.com/tempus2016/z2m-device-tracker/main/docs/images/device-link.png)

The easiest way to swap a dead device for a new one is the [replacement wizard](Replacing-a-Device). It moves the name, area, bindings and notes for you, and links the two histories.

If you replace a device yourself and give the new one the same name, the tracker notices that a removed device had that name and shows **Possibly replaces …** with a **Link** button. Linking:

- shows the old device's history on the new one;
- copies the note and asset details across if the new device has none;
- adds a "linked" entry to both logbooks.

You can unlink them again from the new device.

## Removed devices

![The Activity tab, a day-by-day log of joins, renames, removals and outages](https://raw.githubusercontent.com/tempus2016/z2m-device-tracker/main/docs/images/activity.png)

A device that leaves stays in the tracker with status **removed**, along with its names, notes and history. That's how a device that rejoins later as `0x…` can still be recognised: its IEEE address doesn't change, so it picks up its old record.
