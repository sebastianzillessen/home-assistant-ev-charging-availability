# Typical use cases

Ready-to-copy recipes for the most common ways people use Swiss EV Charging.
Each page explains the problem, the settings to use, and the YAML for
automations and dashboard cards.

| Use case | You want to... |
| --- | --- |
| [Get notified when "your" charger is free](charger-becomes-free.md) | know the moment the charger near your flat or office becomes available |
| [No wallbox at home](no-wallbox-at-home.md) | see at a glance which public chargers around your home are free right now |
| [Check a charger before you leave](check-before-departure.md) | know whether the fast charger on your route is free before you set off |
| [Learn when a charger is busy](occupancy-statistics.md) | find out at which times a charger is usually occupied, so you can plan |

## About the entity ids in the examples

Entity ids are built from the station name, so yours will differ. The examples
use placeholders like `binary_sensor.zurich_bahnhofstrasse_is_free`. Find your
own under **Settings > Devices & services > Swiss EV Charging**: every charging
point is a device with these entities:

| Entity | Example id | State |
| --- | --- | --- |
| Availability | `sensor.<station>_availability` | `available`, `occupied`, `reserved`, `out_of_service`, `maintenance`, `unknown` |
| Is free | `binary_sensor.<station>_is_free` | `on` when available |
| Power | `sensor.<station>_power` | rated power in kW |
| Connector | `sensor.<station>_connector` | e.g. `CCS Combo 2 · DC` |

To find the `EvseID` of a charger you want to pin, open the availability sensor
and look at its `evse_id` attribute, or click the station on
[ich-tanke-strom.ch](https://www.ich-tanke-strom.ch).

Have a use case that is not listed here? Open an issue and share it.
