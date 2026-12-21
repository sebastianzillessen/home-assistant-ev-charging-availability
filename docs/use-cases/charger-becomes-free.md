# Get notified when "your" charger is free

**The situation:** you charge at the public charger around the corner, at your
office or in your neighbourhood, and it is often taken. Instead of walking over
to check, you want your phone to tell you the moment it becomes free.

## 1. Pin the charger

Open the integration's **Configure** dialog and add the charger's `EvseID` to
**Pinned EVSE IDs** (comma separated if there are several, for example both
plugs of one station). See [how to find the EvseID](README.md#about-the-entity-ids-in-the-examples).

Once at least one charger is pinned, the built-in alert only fires for pinned
chargers, so you will not get messages about every charger nearby.

## 2a. The simple way: built-in notification

In the same dialog:

- turn on **Notify when a station becomes available**
- set **Notify target** to your phone's notify entity, for example
  `notify.mobile_app_my_phone`. Leave it blank to get a persistent notification
  in Home Assistant instead.

That is all. You get *"Zürich Bahnhofstrasse is now available"* whenever a
pinned charger changes from any other state to available.

## 2b. More control: your own automation

Use an automation if you only want the message at certain times, only when your
car actually needs charging, or if you want a nicer message. Leave the built-in
notification off in that case, so you do not get two messages.

```yaml
automation:
  - alias: "Charger near the flat is free"
    triggers:
      - trigger: state
        entity_id: binary_sensor.zurich_bahnhofstrasse_is_free
        from: "off"
        to: "on"
        # Ignore very short gaps between two cars.
        for: "00:02:00"
    conditions:
      # Only during the day.
      - condition: time
        after: "07:00:00"
        before: "22:00:00"
      # Only when I am at home.
      - condition: state
        entity_id: person.me
        state: home
      # Optional: only when the car needs charging (any helper or car sensor).
      - condition: state
        entity_id: input_boolean.car_needs_charging
        state: "on"
    actions:
      - action: notify.mobile_app_my_phone
        data:
          title: "Charger free"
          message: >
            {{ state_attr('sensor.zurich_bahnhofstrasse_availability', 'address') }}
            is free now ({{ states('sensor.zurich_bahnhofstrasse_power') }} kW).
```

### Several chargers, one message

If you pinned several chargers (for example all plugs of one station), list
all their `is_free` sensors as triggers and name the one that became free:

```yaml
automation:
  - alias: "One of the office chargers is free"
    triggers:
      - trigger: state
        entity_id:
          - binary_sensor.office_plug_1_is_free
          - binary_sensor.office_plug_2_is_free
        from: "off"
        to: "on"
    actions:
      - action: notify.mobile_app_my_phone
        data:
          message: "{{ trigger.to_state.name }} is free."
```

## Tips

- The feed is polled every 180 seconds by default. You can lower the
  **Polling interval** to 60 seconds if you want faster alerts.
- Some operators do not report a live status to the federal feed. For eCarUp and
  Move chargers the integration asks the operator directly. If your charger stays
  `unknown`, see [Coverage and known gaps by operator](../../README.md#coverage-and-known-gaps-by-operator).
