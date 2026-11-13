# Batteries

Battery devices get a **Battery** tab, and the tracker keeps a daily battery reading for each one for 400 days.

## Battery type

Each battery device can have a battery type and count, for example `CR2032` or `2× AAA`. The tracker takes it from the first of these that has one:

1. **What you entered** on the device's Battery tab (or when pairing it).
2. **[Battery Notes](https://github.com/andrew-codechimp/HA-Battery-Notes)**, if you use that integration and it has a type for the device.
3. **The built-in library**, a copy of the Battery Notes device library, matched on the device's manufacturer and model. Shown as "suggested by the Battery Notes library".

The Battery tab says which one it used. The type also appears as the **Battery type** entity (see [Home Assistant entities](Home-Assistant-Entities)) and in the [CSV export](Backup-and-Data#csv-export).

You can also note the date the batteries were first installed.

## Replacement records

Each battery device keeps a list of battery replacements, with the date, where the record came from and an optional note. A replacement is recorded when:

- you add one on the device's Battery tab (any date);
- you press the device's **Battery replaced** button entity in Home Assistant (today's date);
- you tick its battery type on the [battery to-do list](Integration-and-Card#battery-to-do-list), or call the `z2m_tracker.battery_replaced` [action](Integration-and-Card#actions) (needs the integration);
- the tracker sees the battery level jump by 25 points or more, recorded as "Detected".

If the device is also set up in Battery Notes, recording a replacement in the tracker also sets **Battery last replaced** in Battery Notes, so the two stay in step. The newer of the two dates is shown as last replaced.

You can delete a replacement record from the Battery tab.

## Estimates

Once a battery has at least five daily readings spread over two weeks since its last replacement, the tracker fits a straight line to the last 120 days and estimates the days until it reaches 10%. The estimate:

- shows on the device's Battery tab and as the **Battery days left** entity;
- raises **Battery running down** on the Health tab when it's 45 days or less;
- drives the shopping list below.

No estimate is made while the level is flat or rising, because many devices report in coarse steps.

The device's [Trends](Devices-and-History#trends) tab draws the battery level over up to 90 days, with each replacement and the projection to 10%.

## Shopping list

![Batteries to buy on the Health tab](https://raw.githubusercontent.com/tempus2016/z2m-device-tracker/main/docs/images/batteries.png)

**Batteries to buy** on the Health tab groups devices whose batteries will need changing soon by battery type, with the total number of cells for each. A device counts when:

- its estimate is 60 days or less; or
- it reports low battery; or
- its level is 25% or less and there isn't an estimate yet.

When you record a replacement (in the app, from Home Assistant, or in Battery Notes), the device leaves the list until it next reports a battery level. If that reading is still low, it comes back. Replacements the tracker detected from a jump in the level don't count, because the new reading is already there.

The [weekly summary](Alerts-and-Notifications#weekly-summary) and the [summary card](Integration-and-Card#summary-card) include the same list. With the integration, it's also a Home Assistant [to-do list](Integration-and-Card#battery-to-do-list): tick an item when you've changed those batteries. A [calendar](Integration-and-Card#battery-calendar) shows each device's predicted replacement date.

Devices without a battery type are grouped as **Unknown type**, so add types to make the list useful.
