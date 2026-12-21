# Learn when a charger is busy

**The situation:** you want to know *when* a charger is usually free. Is it
always taken on weekday evenings? Is Saturday morning quiet? With a few weeks of
data you can plan your charging instead of hoping.

The availability sensor is an *enum* sensor, so Home Assistant records every
change in its history. All you need to do is display it.

## 1. Timeline of the last days

The built-in history graph shows occupied and free periods as coloured bars:

```yaml
type: history-graph
title: Charger near the flat
hours_to_show: 168   # one week
entities:
  - entity: sensor.zurich_bahnhofstrasse_availability
    name: Bahnhofstrasse
```

Patterns like "busy every weekday from 17:00 to 21:00" are visible after a few
days.

## 2. How many hours a day was it free?

A `history_stats` sensor turns the history into numbers. This one counts the
hours the charger was free today:

```yaml
sensor:
  - platform: history_stats
    name: Bahnhofstrasse free today
    entity_id: binary_sensor.zurich_bahnhofstrasse_is_free
    state: "on"
    type: time
    start: "{{ today_at() }}"
    end: "{{ now() }}"
```

Or as a share of the last 7 days, in percent:

```yaml
sensor:
  - platform: history_stats
    name: Bahnhofstrasse free last 7 days
    entity_id: binary_sensor.zurich_bahnhofstrasse_is_free
    state: "on"
    type: ratio
    end: "{{ now() }}"
    duration:
      days: 7
```

## 3. Long-term trend

`history_stats` sensors have long-term statistics, so a statistics graph shows
the trend over months, for example whether a charger gets busier as more people
drive electric:

```yaml
type: statistics-graph
title: Free share per day
chart_type: line
period: day
days_to_show: 90
stat_types:
  - mean
entities:
  - sensor.bahnhofstrasse_free_last_7_days
```

## 4. Compare several chargers

Put the history graphs of a few chargers next to each other to find the one
that is free most often at the time you usually charge:

```yaml
type: history-graph
title: Which charger is free in the evening?
hours_to_show: 72
entities:
  - sensor.zurich_bahnhofstrasse_availability
  - sensor.zurich_lowenplatz_availability
  - sensor.zurich_sihlpost_availability
```

## Tip: keep the history long enough

By default Home Assistant keeps detailed history for 10 days. To look at
patterns over a longer time, raise `purge_keep_days` in the
[`recorder`](https://www.home-assistant.io/integrations/recorder/) settings, for
example to 30. Long-term statistics (section 3) are kept forever anyway.
