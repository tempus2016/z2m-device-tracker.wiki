# Integration and card

The integration is optional. It reads from the app every 15 seconds and adds summary sensors, an action, a dashboard card and Repairs issues. The app keeps working, and keeps sending alerts, without it. See [Installation](Installation#the-integration-optional) to set it up.

## Sensors

All five belong to a **Z2M Device Tracker** service device. The coordinator isn't counted.

| Sensor | State | Attributes |
| --- | --- | --- |
| **Active devices** | Devices on a network | |
| **Offline devices** | Active devices Zigbee2MQTT reports unavailable | `devices`: their names |
| **Removed devices** | Devices no longer on any network | |
| **Issues** | Number of [warnings](Health-Checks) | `warnings`: up to 25, each with `device`, `issue` and `detail`; `info_count`: number of info items |
| **Last event** | The latest event, for example `joined: Hall motion` | The full event: `time`, `kind`, `ieee`, `name`, `instance`, `detail` |

They go unavailable if the app can't be reached.

### Example: a daily nudge if anything needs attention

```yaml
triggers:
  - trigger: time
    at: "18:00:00"
conditions:
  - condition: numeric_state
    entity_id: sensor.z2m_device_tracker_issues
    above: 0
actions:
  - action: notify.mobile_app_your_phone
    data:
      title: "Zigbee: {{ states('sensor.z2m_device_tracker_issues') }} need attention"
      message: >
        {% for w in state_attr('sensor.z2m_device_tracker_issues', 'warnings') %}
        {{ w.device }}: {{ w.issue }}
        {% endfor %}
```

Check the sensor's real entity ID under the service device.

## Action: `z2m_tracker.import_history`

Asks the app to scan Zigbee2MQTT's files and Home Assistant's registries again for older devices and names. It's the same as **Settings → Import history** in the app. See [Importing older history](Backup-and-Data#importing-older-history).

It can return a response with `devices_found`, `new_devices` and `new_events`.

```yaml
action: z2m_tracker.import_history
```

## The card

The integration loads the card for you; there's no dashboard resource to add. Add it from the card picker (**Zigbee Tracker summary**) or in YAML:

```yaml
type: custom:z2m-tracker-card
title: Zigbee devices
max_items: 5
```

| Option | Default | What it does |
| --- | --- | --- |
| `title` | `Zigbee devices` | The card's heading. |
| `max_items` | `5` | How many problems to list before "and N more". |
| `panel` | the app's sidebar page | Where the card links to. Only needed if the link is wrong. |

The card shows:

- four counts: **Active**, **Offline**, **Need attention** and **Batteries due**;
- the devices that need attention, with the problem and the area;
- the [batteries to buy](Batteries#shopping-list) for devices running low in the next 60 days;
- a link to open the Zigbee Tracker. Clicking a count opens it too.

It updates on its own when anything changes.

## Repairs

The integration copies the app's warnings, and every check you've set to **Show and notify**, into **Settings → Repairs**, next to the rest of your system's issues. Each one is titled `Zigbee: <device> - <problem>` and links to the Zigbee Tracker. It clears itself when the problem is fixed.

It's on by default. To turn it off, go to **Settings → Devices & services → Z2M Device Tracker → Configure** and turn off **Show problems in Settings > Repairs**. Turning it off removes the issues it created.

## Changing the app's address

The integration finds the app automatically. If you need to change the address (for example, after reinstalling the app from a fork), go to **Settings → Devices & services → Z2M Device Tracker → Configure**. The address looks like `http://<app hostname>:8099`; the default is `http://local-z2m-tracker:8099`.

The app only answers Home Assistant itself and the sidebar, so the integration must run on the same Home Assistant as the app.
