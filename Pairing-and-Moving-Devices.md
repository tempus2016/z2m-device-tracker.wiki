# Pairing and moving devices

## Pairing a new device

The pairing button on the **Devices** tab opens **Pair a new device**. Pick the network and how long to keep pairing open (2, 3 or 4 minutes), then **Start pairing**. Each device that joins is listed with how its interview is going.

You can open pairing on the whole network, or **through one router only**. Pairing through the router nearest the new device gives it a strong first connection, instead of whatever router happens to answer first. Routers in the list are grouped by area.

Once a device has been identified, set its name, its area and (for a battery device) its battery type right there, and choose **Save**. You don't have to wait to set the area: the tracker asks Home Assistant for the new device directly. If Home Assistant hasn't added the device yet, you get an error saying so; try again a moment later. **Stop pairing** closes pairing early.

Pairing a device to replace a dead one? Pair it here without naming it, then use [Replacing a device](Replacing-a-Device) on the old one.

## Moving a device to another router

Battery devices pick their own router, so they can't be told to switch. Moving re-pairs the device with pairing open **only through the router you choose**. It keeps its name, history and Home Assistant entities, because its IEEE address doesn't change.

1. Open the device and choose **Change router**, or choose **Move** on a [map advice](Network-Map#advice) line.
2. Pick the router. Routers in the same room are marked, and the tracker preselects the strongest one in the device's area.
3. Choose how long to keep pairing open, then **Start**.
4. Put the device into pairing mode. Usually that's holding its button for about 5 seconds until the light flashes; the dialog links to the device's page on zigbee2mqtt.io for the exact steps. Keep it close to the router.
5. The dialog shows **Rejoined** when the device comes back through the chosen router.

Run a routing scan a few minutes later to see the new connection on the map.

## Reconfiguring

**Reconfigure** asks Zigbee2MQTT to set up the device's reporting again. It's the first thing to try for a [frozen reading](Health-Checks#frozen-reading) or a device that has gone quiet. Battery devices are asleep most of the time, so press a button on one just before you reconfigure it.

Reconfigure is also available as a button entity on each Zigbee device in Home Assistant. See [Home Assistant entities](Home-Assistant-Entities).

## Firmware updates

When Zigbee2MQTT knows of a firmware update for a device, the device shows a **Firmware update** item on the Health tab and its Info tab, and is listed on the **Updates** tab.

- **Check for firmware update** on the Info tab asks Zigbee2MQTT to check now.
- **Update** installs it. Updates go through one queue, one device at a time. They can take an hour or more on battery devices.

[Firmware updates](Firmware-Updates) covers the Updates tab, updating everything at once, and the overnight window.

## Renaming and areas

**Rename or set area** renames the device in Zigbee2MQTT, with **Home Assistant rename** on so its entities follow, and sets its area in Home Assistant. The old name is kept in the device's history.
