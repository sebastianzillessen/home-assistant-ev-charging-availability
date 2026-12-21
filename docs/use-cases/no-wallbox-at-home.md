# No wallbox at home

**The situation:** you live in a flat without your own charger and depend on
public chargers around your home. You want a dashboard that shows which ones
are free right now, and how far away they are.

## 1. Set up the area

Add the integration with your home as the location (this is the default) and:

| Option | Suggested value | Why |
| --- | --- | --- |
| Display radius | `1500` m | chargers within walking distance |
| Max nearby stations | `10` | enough to always find a free one |
| Minimum power | `0` kW, or `11` to skip slow sockets | |
| Plug type filter | `Type 2` or `CCS` | only plugs that fit your car |
| Map marker style | *Glyph per state* | free and busy chargers stand out on the map |

## 2. A map with live colours

With a map marker style set, markers turn green when a charger is free:

```yaml
type: map
show_all: true
default_zoom: 15
label_mode: state
```

See [Showing the chargers on the map](../../README.md#showing-the-chargers-on-the-map)
for all styles and how to keep the normal icons.

## 3. A list of only the free chargers

The built-in `entity-filter` card hides every charger that is not free. List
the availability sensors of the chargers you care about:

```yaml
type: entity-filter
card:
  type: entities
  title: Free chargers nearby
state_filter:
  - available
show_empty: true
entities:
  - sensor.zurich_bahnhofstrasse_availability
  - sensor.zurich_lowenplatz_availability
  - sensor.zurich_sihlpost_availability
```

Tip: add `secondary_info: last-changed` to each entity to see how long it has
been free.

## 4. "How many are free?" as one number

This template sensor counts all free chargers of the integration, without
listing them one by one. Add it under **Settings > Devices & services >
Helpers > Create helper > Template > Template a sensor**, or in YAML:

```yaml
template:
  - sensor:
      - name: Free chargers nearby
        unique_id: free_chargers_nearby
        unit_of_measurement: chargers
        state_class: measurement
        state: >
          {{ integration_entities('swiss_ev_charging')
             | select('match', 'binary_sensor\.')
             | select('is_state', 'on')
             | list | count }}
```

Show it as a tile card, or use it in an automation, for example *"tell me in the
evening when at least one charger near home is free"*:

```yaml
automation:
  - alias: "Evening: a charger near home is free"
    triggers:
      - trigger: numeric_state
        entity_id: sensor.free_chargers_nearby
        above: 0
    conditions:
      - condition: time
        after: "18:00:00"
        before: "22:00:00"
    actions:
      - action: notify.mobile_app_my_phone
        data:
          message: "{{ states('sensor.free_chargers_nearby') }} charger(s) near home are free."
```

## 5. Show the closest free charger

The availability sensors carry a `distance_km` attribute. This template sensor
names the closest free one:

```yaml
template:
  - sensor:
      - name: Closest free charger
        unique_id: closest_free_charger
        state: >
          {% set free = expand(integration_entities('swiss_ev_charging')
                               | select('match', 'sensor\..*_availability$') | list)
                        | selectattr('state', 'eq', 'available')
                        | selectattr('attributes.distance_km', 'number')
                        | sort(attribute='attributes.distance_km') | list %}
          {{ free[0].name if free else 'none' }}
        attributes:
          distance_km: >
            {% set free = expand(integration_entities('swiss_ev_charging')
                                 | select('match', 'sensor\..*_availability$') | list)
                          | selectattr('state', 'eq', 'available')
                          | selectattr('attributes.distance_km', 'number')
                          | sort(attribute='attributes.distance_km') | list %}
            {{ free[0].attributes.distance_km if free else none }}
```
