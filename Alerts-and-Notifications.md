# Alerts and notifications

When a check finds a new problem, or a device joins or leaves, the app sends an alert. Each alert goes to every channel you've turned on in **Settings → Notifications**:

| Channel | Setting | Notes |
| --- | --- | --- |
| Home Assistant notification | **Home Assistant notifications** | Clears itself when the problem goes away. |
| Automation event | **Automation event** | Fires `z2m_tracker_alert`. On by default. |
| Notify action | **Mobile notifications** | Any notify action, for example `notify.mobile_app_your_phone`. |

**Send test notification** sends one alert through every channel that's on, so you can check they work.

Which problems send alerts is set per check in **Settings → Checks**. See [Health checks](Health-Checks#the-checks).

## When alerts are sent

- A problem alerts **once**, when it first appears. It doesn't repeat while the problem lasts.
- When the problem clears, its Home Assistant notification is dismissed. If it comes back later, it alerts again.
- Problems that already exist when the app first starts don't alert. The same goes for existing problems when you turn a check's alerts on: you're only told about new ones.
- [Ignored](Health-Checks#ignoring-a-problem) problems don't alert.
- **Send alerts** off stops everything, including the weekly summary notification. Your other choices are kept.

## The `z2m_tracker_alert` event

Every alert fires this event (unless **Automation event** is off), with this data:

| Field | Example | What it is |
| --- | --- | --- |
| `kind` | `battery_low` | The check key, or `joined`, `left`, `interview failed`, `test`. |
| `ieee` | `0x00158d0001a2b3c4` | The device's IEEE address. For a network problem, `network:<base topic>`. |
| `name` | `Hall motion` | The device's name. |
| `title` | `Zigbee: Hall motion - Low battery` | The notification title. |
| `message` | `Battery at 12%.` | The notification text. |
| `network` | `zigbee2mqtt` | The base topic of the device's network. |
| `key` | `battery_low:0x00158d0001a2b3c4` | A unique key for this problem. |

### Example: flash a light when a device goes offline

```yaml
triggers:
  - trigger: event
    event_type: z2m_tracker_alert
    event_data:
      kind: offline
actions:
  - action: light.turn_on
    target:
      entity_id: light.hall
    data:
      flash: short
```

### Example: send only some alerts to your phone

Leave **Mobile notifications** empty and pick the alerts in an automation instead:

```yaml
triggers:
  - trigger: event
    event_type: z2m_tracker_alert
conditions:
  - condition: template
    value_template: "{{ trigger.event.data.kind in ['offline', 'network_offline', 'joined'] }}"
actions:
  - action: notify.mobile_app_your_phone
    data:
      title: "{{ trigger.event.data.title }}"
      message: "{{ trigger.event.data.message }}"
```

## Weekly summary

Once a week the app sends a short summary:

- how many devices are active;
- what needs attention (up to eight, by name);
- batteries to buy for the next 60 days;
- devices that joined or were removed this week;
- how many times each network went offline this week.

Set the day and hour in **Settings → Weekly summary**, or **Send one now** to see it. It goes to the same notification channels as alerts, and also fires a `z2m_tracker_summary` event with `title` and `message`, so you can send it anywhere:

```yaml
triggers:
  - trigger: event
    event_type: z2m_tracker_summary
actions:
  - action: notify.mobile_app_your_phone
    data:
      title: "{{ trigger.event.data.title }}"
      message: "{{ trigger.event.data.message }}"
```
