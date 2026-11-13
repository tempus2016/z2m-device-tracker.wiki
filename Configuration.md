# Configuration

Most settings live on the app's **Settings** tab in the sidebar. The firmware update options are on the **Updates** tab. Changes there take effect straight away and are saved back to the app's configuration, so the two always match.

Two options can only be set on the app's **Configuration** tab (**Settings → Apps → Z2M Device Tracker → Configuration**): `base_topics` and `z2m_panels`. Restart the app after changing either.

## Networks

| Option | Default | What it does |
| --- | --- | --- |
| `base_topics` | `zigbee2mqtt` | The MQTT base topic of each Zigbee2MQTT instance to track. Add one line per instance. |
| `z2m_panels` | empty | Links to each Zigbee2MQTT app's web interface, one per network, as `base_topic=app_slug`. |

A network's name in the tracker comes from its base topic. `zigbee2mqtt` shows as **Main**. Others drop the `zigbee2mqtt_` prefix, so `zigbee2mqtt_garage` shows as **Garage**.

The app slug for `z2m_panels` is in the Zigbee2MQTT app's address bar, after `/app/`. For example:

```yaml
base_topics:
  - zigbee2mqtt
  - zigbee2mqtt_garage
z2m_panels:
  - zigbee2mqtt=45df7312_zigbee2mqtt
  - zigbee2mqtt_garage=45df7312_zigbee2mqtt_garage
```

With panels set, **Settings → Networks** shows a button that opens each Zigbee2MQTT interface.

## Notifications

| Option | Default | Settings tab | What it does |
| --- | --- | --- | --- |
| `alerts_enabled` | `true` | Send alerts | Master switch. Off sends nothing, including the weekly summary, but keeps your other choices. |
| `persistent_notifications` | `true` | Home Assistant notifications | Shows alerts in Home Assistant's notification panel. They clear themselves when the problem is fixed. |
| `fire_events` | `true` | Automation event | Fires a `z2m_tracker_alert` event for each alert. |
| `notify_service` | empty | Mobile notifications | Also sends alerts to a notify action, for example `notify.mobile_app_your_phone`. |
| `alert_on_join` | `true` | (Device joined check) | Alerts when a new device joins. Same as setting **Device joined** to **Notify**. |

See [Alerts and notifications](Alerts-and-Notifications) for what each alert contains.

## Checks

![Settings → Checks: Off, Show in Health, or Show and notify for each check](https://raw.githubusercontent.com/tempus2016/z2m-device-tracker/main/docs/images/checks.png)

| Option | Default | What it does |
| --- | --- | --- |
| `disabled_checks` | empty | Checks to turn off completely. |
| `notify_checks` | see below | Checks that send an alert. Checks not listed here (and not disabled) still show on the **Health** tab. |

On the Settings tab each check has one dropdown: **Off**, **Show in Health** or **Show and notify**. Event checks (joined, left, interview failed) only have **Off** and **Notify**.

The default `notify_checks` are `battery_low`, `frozen`, `interview_failed`, `joined`, `left`, `network_offline`, `offline`, `silent`, `unidentified` and `weak_signal`. Every other check shows on the Health tab only. The check keys are listed on [Health checks](Health-Checks#the-checks).

## Thresholds

| Option | Default | Range | What it does |
| --- | --- | --- | --- |
| `offline_alert_minutes` | `60` | 0–10080 | How long Zigbee2MQTT must report a device unavailable before it's flagged. |
| `frozen_alert_hours` | `24` | 0–720 | How long a reading can stay identical, while the device keeps reporting, before it counts as frozen. `0` turns the check off. |
| `battery_alert_percent` | `15` | 0–100 | Battery level at or below which a device is flagged. |
| `chatty_per_hour` | `1200` | 60–36000 | Messages an hour, averaged over 6 hours, above which a device is flagged as chatty. |

## Routing scan and radio

| Option | Default | What it does |
| --- | --- | --- |
| `networkmap_hour` | `3` | Hour (0–23, local time) of the nightly routing scan. `-1` turns the nightly scan off; you can still run one by hand. |
| `wifi_channels` | empty | Your 2.4 GHz Wi-Fi channels, for example `1, 6`. Up to six channels from 1 to 14. Used to check your Zigbee channels for overlap. |

See [Network map](Network-Map).

## Firmware updates

Set these under **Schedule** on the **Updates** tab.

| Option | Default | Updates tab | What it does |
| --- | --- | --- | --- |
| `ota_window` | empty | Overnight updates | Time window for installing firmware updates automatically, as `HH:MM-HH:MM` in local time, for example `02:00-05:00`. It can cross midnight. Empty turns automatic updates off. |
| `ota_min_battery` | `30` | Minimum battery | Battery level (0–100) below which battery devices are skipped by **Update now**, **Update all** and the overnight run. **Update anyway** overrides it for one device. |

A start and end time that are the same aren't a valid window. See [Firmware updates](Firmware-Updates).

## Home Assistant entities

| Option | Default | What it does |
| --- | --- | --- |
| `ha_entities` | `true` | Adds tracker entities to each Zigbee2MQTT device through MQTT discovery. Turning it off removes them. |

See [Home Assistant entities](Home-Assistant-Entities).

## Weekly summary

| Option | Default | What it does |
| --- | --- | --- |
| `weekly_summary` | `true` | Sends one message a week. |
| `summary_day` | `0` | Day to send it, `0` = Monday to `6` = Sunday. |
| `summary_hour` | `9` | Hour to send it, 0–23, local time. |

See [Alerts and notifications](Alerts-and-Notifications#weekly-summary).

## Settings that stay in your browser

These are on the Settings tab but are stored per browser, not in the app:

- **Theme**
- **Language** (in **Appearance & data**): see below.
- **Device details**: open a device in a side panel next to the list (wide screens) or in a pop-up dialog. Phones always use the dialog.

The Map tab also remembers, per browser, whether you last used **Graph** or **Floor plan** and which legend groups you were showing.

## Language

![Settings → Appearance & data → Language, set to Automatic](https://raw.githubusercontent.com/tempus2016/z2m-device-tracker/main/docs/images/settings-language.png)

The sidebar uses the language in your Home Assistant profile. To use a different one, pick it in **Settings → Appearance & data → Language**. **Automatic** goes back to following your profile. The choice is saved in your browser, so each browser can have its own.

Dates, times and "2 days ago" follow the same language.

English is the only language that ships so far. If your language isn't there, the sidebar stays in English. Any text a translation leaves out also shows in English.

Some text always stays in English: Home Assistant notifications, the weekly summary, alert events, and names and data that come from Zigbee2MQTT, such as models.

### Adding a language

Translations are JSON files in the app, one per language. To add one, copy `z2m_tracker/app/www/i18n/en.json`, name it after Home Assistant's language code (for example `de.json` or `pt-BR.json`), translate the values, and open a pull request. [CONTRIBUTING.md](https://github.com/tempus2016/z2m-device-tracker/blob/main/CONTRIBUTING.md#translating-the-sidebar) has the details, including plurals and placeholders.
