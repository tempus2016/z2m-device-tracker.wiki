# Health checks

The app runs its checks every minute. Everything it finds is listed on the **Health** tab: warnings under **Needs attention**, info under **Worth a look**. The tab's badge shows how many there are, and turns amber when any are warnings.

Each problem has a severity:

- **Warning**: something is wrong now. Warnings count towards the integration's **Issues** sensor and the device's **Needs attention** entity.
- **Info**: worth knowing, nothing broken yet.

Checks skip the coordinator and removed devices.

## The checks

| Key | Name | Severity | Flags a device when… |
| --- | --- | --- | --- |
| `offline` | Offline | Warning | Zigbee2MQTT reports it unavailable for longer than `offline_alert_minutes` (default 60). |
| `silent` | Not heard from | Warning | It has sent nothing for 2 days, and Zigbee2MQTT doesn't track its availability. |
| `frozen` | Frozen reading | Warning | A temperature, humidity, pressure, CO₂, VOC, PM2.5 or soil moisture reading has stayed the same for `frozen_alert_hours` (default 24) across at least 20 reports. |
| `battery_low` | Low battery | Warning | Its battery is at or below `battery_alert_percent` (default 15), or it reports low battery. |
| `battery_soon` | Battery running down | Info | Its battery is expected to reach 10% within 45 days. See [Batteries](Batteries#estimates). |
| `weak_signal` | Weak signal | Warning | Its average link quality over the last 24 hours is below 30. |
| `signal_drop` | Signal dropping | Info | Its link quality today is below 60% of the previous week's average, and below 80. |
| `unidentified` | Unidentified device | Warning | It joined but its interview never completed, so the model is unknown. |
| `update` | Firmware update | Info | Zigbee2MQTT reports a firmware update is available. |
| `replacement` | Possible replacement | Info | It has the same name as a removed device it isn't linked to. See [Replacements](Devices-and-History#replacements). |
| `network_offline` | Network offline | Warning | Zigbee2MQTT or its coordinator has stopped responding for 2 minutes. |
| `restart_required` | Restart needed | Info | Zigbee2MQTT says it needs a restart to apply a settings change. |

Three more are events rather than ongoing problems. They never show on the Health tab, only as alerts:

| Key | Name | Fires when… |
| --- | --- | --- |
| `joined` | Device joined | A device joins one of your networks. The alert names the radio maker, so a stranger joining stands out. |
| `left` | Device left | A device leaves one of your networks. |
| `interview_failed` | Interview failed | A newly joined device couldn't be identified. |

Turn checks off, or choose which send alerts, on **Settings → Checks**. See [Configuration](Configuration#checks).

## What to do about each

### Offline

Check the device has power. For a battery device, check the battery. If it's a router, devices that route through it may go offline too. If it comes back and drops again, look at its signal on the [network map](Network-Map).

### Not heard from

Battery devices without availability tracking only show up as silent. Press a button on the device or replace its battery. If it still says nothing, re-pair it.

### Frozen reading

The device is still talking but one reading has stopped changing. That usually means its reporting setup was lost. Choose **Reconfigure** on the problem. For a battery device, wake it first (press its button) so it hears the request. Reconfiguring resets the report count, so the warning clears and the check starts again.

### Weak signal and signal dropping

The device is too far from its router, or something has changed nearby. The [network map](Network-Map#advice) suggests a better router where it can. You can [move the device](Pairing-and-Moving-Devices#moving-a-device-to-another-router) to it, or add a mains-powered Zigbee plug closer by.

### Unidentified device

The interview didn't finish. Remove the device in Zigbee2MQTT and pair it again, close to the coordinator or a router.

### Possible replacement

Choose **Link** if the new device really does replace the removed one. Otherwise **Ignore** it.

### Network offline

Every device on that network is unreachable. Check the Zigbee2MQTT app is running and the coordinator has power and, for a network coordinator, a network connection. The alert clears itself when Zigbee2MQTT comes back.

## Ignoring a problem

Choose **Ignore** on a problem to stop flagging it for that device, for 1 day, 7 days, 30 days or forever. Other devices and other checks aren't affected. **Settings → Ignored alerts** lists everything you've ignored, with a button to stop ignoring each one.

## The rest of the Health tab

Above the list of problems, the Health tab has:

- **Network health**: how alerts are being sent, your thresholds, and when each network was last scanned, with buttons for the alert settings and a routing scan.
- **Coordinators**: for each network, whether Zigbee2MQTT is online, its version, the coordinator type and firmware, channel and PAN ID, how long Zigbee2MQTT has been running, memory use, outages and restarts in the last 7 days, and the last outage.
- **Radio channels**: your Zigbee channels against the Wi-Fi channels you've entered. See [Network map](Network-Map#radio-channels).
- **Batteries to buy**: see [Batteries](Batteries#shopping-list).

Zigbee2MQTT updates, restarts and outages are also written to the **Activity** tab.

## Uptime

A device's uptime is the share of the last 30 days (or since it was first seen, if that's sooner) that it wasn't offline. It's shown on the device's Health tab and as the **Uptime (30 days)** entity.
