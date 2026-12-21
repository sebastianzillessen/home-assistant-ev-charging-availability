# Check a charger before you leave

**The situation:** you regularly use the same fast charger on a trip, for
example on the motorway to the mountains or near your parents' place. Before
you set off you want to know whether it is free, without opening another app.

## 1. Pin the charger

Add a **separate entry** of the integration for your trip chargers, so they do
not mix with the chargers near home:

- keep your home as the location, so `distance_km` tells you how far the
  charger is from home, and set **Max nearby stations** to `0` so only the pinned
  chargers are tracked
- add the chargers' `EvseID`s to **Pinned EVSE IDs**
- set **Tag** to something like `trip`. Every entity of the entry gets a `tag`
  attribute, which makes them easy to tell apart in templates.
- leave **Notify when a station becomes available** off. You only want the
  status on demand.

## 2. One tap: "is my charger free?"

A script you can start from a dashboard button, your phone's widget or a voice
assistant:

```yaml
script:
  check_trip_charger:
    alias: "Check trip charger"
    sequence:
      - action: notify.mobile_app_my_phone
        data:
          title: "Charger check"
          message: >
            {% set s = 'sensor.move_la_cote_availability' %}
            {{ state_attr(s, 'address') }}:
            {{ states(s) | replace('_', ' ') }},
            {{ states('sensor.move_la_cote_power') }} kW,
            {{ state_attr(s, 'distance_km') }} km from home.
```

Add the button to a dashboard:

```yaml
type: tile
entity: script.check_trip_charger
name: Is the trip charger free?
tap_action:
  action: perform-action
  perform_action: script.check_trip_charger
```

## 3. Automatically before a planned trip

If your trips are in your calendar, send the status shortly before the event:

```yaml
automation:
  - alias: "Charger status before a trip"
    triggers:
      - trigger: calendar
        entity_id: calendar.personal
        event: start
        offset: "-00:30:00"
    conditions:
      - condition: template
        value_template: "{{ 'Trip' in trigger.calendar_event.summary }}"
    actions:
      - action: script.check_trip_charger
```

## 4. Several chargers along the route

Pin several chargers (all tagged `trip`) and get a list of how many are free:

```yaml
script:
  check_route_chargers:
    alias: "Check route chargers"
    sequence:
      - action: notify.mobile_app_my_phone
        data:
          title: "Chargers on the route"
          message: >
            {% for s in integration_entities('swiss_ev_charging')
                        | select('match', 'sensor\..*_availability$')
                        | select('is_state_attr', 'tag', 'trip') %}
            {{ state_attr(s, 'friendly_name') }}: {{ states(s) | replace('_', ' ') }}
            {% endfor %}
```

The live status can change by the time you arrive, so treat this as a good hint,
not a reservation.
