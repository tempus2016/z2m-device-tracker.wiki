# Health checks

The app runs its checks every minute. Everything it finds is listed on the **Health** tab: warnings under **Needs attention**, info under **Worth a look**. The tab's badge shows how many there are, and turns amber when any are warnings.

Each problem has a severity:

- **Warning**: something is wrong now. Warnings count towards the integration's **Issues** sensor and the device's **Needs attention** entity.
- **Info**: worth knowing, nothing broken yet.

Checks skip the coordinator and removed devices.

## The checks

![The Health tab: Needs attention and Worth a look lists, each with its fix](https://raw.githubusercontent.com/tempus2016/z2m-device-tracker/main/docs/images/health-issues.png)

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
| `flapping` | Flapping | Warning | It went offline 4 or more times, or left the network twice, in the last 24 hours, even if each drop was too short for the Offline check. |
| `chatty` | Chatty device | Warning or Info | Warning when it averages more than `chatty_per_hour` messages an hour (default 1200) over 6 hours. Info when it sends 5 times its usual rate, and at least 360 an hour. |
| `battery_drain` | Battery draining fast | Warning | Its battery fell at least 3 times faster over the last 14 days than its rate since the last battery change. Needs about 5 weeks of history. |
| `binding_lost` | Binding lost | Warning | A binding (to another device, a group, or the coordinator for reporting) disappeared and didn't come back within 10 minutes. |
| `single_point` | Single point of failure | Info | In the latest routing scan, it's a router that is the only path to the coordinator for other routers. |
| `coordinator_backup` | Coordinator backup | Warning | Zigbee2MQTT's `coordinator_backup.json` is missing, has no network key, doesn't match the running channel or PAN ID, or is more than 3 days old while Zigbee2MQTT has been running for over a day. Only checked when the Zigbee2MQTT data folder is inside the Home Assistant config folder. |

Three more are events rather than ongoing problems. They never show on the Health tab, only as alerts:

| Key | Name | Fires when… |
| --- | --- | --- |
| `joined` | Device joined | A device joins one of your networks. The alert names the radio maker, so a stranger joining stands out. |
| `left` | Device left | A device leaves one of your networks. |
| `interview_failed` | Interview failed | A newly joined device couldn't be identified. |

Turn checks off, or choose which send alerts, on **Settings → Checks**. See [Configuration](Configuration#checks). The last six in the first table (flapping to coordinator backup) show on the Health tab but don't send alerts until you set them to **Show and notify**.

## What to do about each

### Offline

Check the device has power. For a battery device, check the battery. If it's a router, devices that route through it may go offline too. If it comes back and drops again, look at its signal on the [network map](Network-Map). If it has died, [replace it](Replacing-a-Device).

If the tracker has no record of when a device went offline, it counts from when it first sees the device offline, so the alert still comes. A recorded time is kept across app restarts.

### Not heard from

Battery devices without availability tracking only show up as silent. Press a button on the device or replace its battery. If it still says nothing, re-pair it, or [replace it](Replacing-a-Device) with a new one.

### Frozen reading

The device is still talking but one reading has stopped changing. That usually means its reporting setup was lost. Choose **Reconfigure** on the problem. For a battery device, wake it first (press its button) so it hears the request. Reconfiguring resets the report count, so the warning clears and the check starts again.

### Weak signal and signal dropping

The device is too far from its router, or something has changed nearby. The [network map](Network-Map#advice) suggests a better router where it can. You can [move the device](Pairing-and-Moving-Devices#moving-a-device-to-another-router) to it, or add a mains-powered Zigbee plug closer by.

### Unidentified device

The interview didn't finish. Remove the device in Zigbee2MQTT and pair it again, close to the coordinator or a router.

### Firmware update

Install it from the **Updates** tab, or let the overnight run do it. See [Firmware updates](Firmware-Updates).

### Possible replacement

Choose **Link** if the new device really does replace the removed one. Otherwise **Ignore** it.

### Network offline

![Coordinator health for each network: version, firmware, channel, uptime and last outage](https://raw.githubusercontent.com/tempus2016/z2m-device-tracker/main/docs/images/coordinators.png)

Every device on that network is unreachable. Check the Zigbee2MQTT app is running and the coordinator has power and, for a network coordinator, a network connection. The alert clears itself when Zigbee2MQTT comes back.

### Flapping

A device that keeps dropping out usually has a weak or unstable link, a failing power supply, or a router nearby that keeps restarting. Check its signal on the [network map](Network-Map), and check whether the router it uses is flapping too.

### Chatty device

A device sending hundreds of messages an hour slows the whole mesh. Raise its reporting interval, or set `debounce` or `throttle` for it in Zigbee2MQTT. If it's only chattier than usual, something changed: a stuck sensor, a reporting setting, or an automation sending it commands in a loop.

### Battery draining fast

The problem names the router the device connects through and its link quality. A weak link makes the device keep retrying, which drains the battery. Move it to a closer router, or check for a sensor stuck reporting.

### Binding lost

A switch or remote that stopped controlling its light has usually lost its binding. Choose **Restore** to re-create it. That works for bindings to another device, to a group, or to the coordinator (re-created with a reconfigure). If the device runs on battery, press a button on it just before you confirm. You can also restore one binding at a time from the device's Bindings list; see [Restoring lost bindings](Devices-and-History#restoring-lost-bindings). If you removed it on purpose, choose **It was intended** to dismiss it. Bindings you remove with Zigbee2MQTT's Unbind are logged but never flagged.

### Single point of failure

Other routers reach the coordinator only through this one. If it loses power, they and the battery devices behind them have to find another way in. A router placed between them and the rest of the mesh gives them a second path. The same advice is on the [network map](Network-Map#advice).

### Coordinator backup

Without a current `coordinator_backup.json`, a replacement coordinator can't take over the network and every device has to be re-paired. Zigbee2MQTT writes the file itself and normally refreshes it at least daily, so an old one means writing it is failing: check the Zigbee2MQTT log. A backup for a different channel or PAN ID is left over from an older network. Restarting Zigbee2MQTT writes a fresh one.

## Ignoring a problem

Choose **Ignore** on a problem to stop flagging it for that device, for 1 day, 7 days, 30 days or forever. Other devices and other checks aren't affected. **Settings → Ignored alerts** lists everything you've ignored, with a button to stop ignoring each one.

## The rest of the Health tab

Above the list of problems, the Health tab has:

- **Network health**: how alerts are being sent, your thresholds, and when each network was last scanned, with buttons for the alert settings and a routing scan.
- **Coordinators**: for each network, whether Zigbee2MQTT is online, its version, the coordinator type and firmware, channel and PAN ID, how long Zigbee2MQTT has been running, memory use, outages and restarts in the last 7 days, the last outage, and the coordinator backup's age and device count.
- **Radio channels**: your Zigbee channels against the Wi-Fi channels you've entered. See [Network map](Network-Map#radio-channels).
- **Batteries to buy**: see [Batteries](Batteries#shopping-list).

Zigbee2MQTT updates, restarts and outages are also written to the **Activity** tab.

## Uptime

A device's uptime is the share of the last 30 days (or since it was first seen, if that's sooner) that it wasn't offline. It's shown on the device's Health tab and as the **Uptime (30 days)** entity.
