# OPL-17. High-density power distribution (`netbox-power-distribution`)

- **Package:** `netbox-power-distribution`
- **Status:** Proposal; nothing is built.
- **NetBox:** 4.7.6.

## Problem

A data hall built for high-density racks no longer delivers power as one cable from a breaker panel to a rack PDU. Power runs along an overhead busway, leaves it through tap-off boxes, enters a power shelf that holds several rectifiers, and is shared by every device in the rack over a DC busbar; a battery shelf on the same busbar carries the rack through a loss of input. The newest designs move the rectifiers into a separate power rack that feeds several racks at ±400 V DC or 800 V DC. Four questions then have no home in NetBox:

1. *How much can this busway still carry, and can its partner carry the whole load if it fails?*
2. *What may a rack draw, given the rectifiers installed in its shelf and the redundancy they are run with?*
3. *Which devices share one busbar, and does their budgeted draw fit the busbar, its connectors and its sources?*
4. *How much backup power and backup time does a rack have, and when are its batteries due for replacement?*

NetBox core ends upstream at the panel and downstream at a one-to-one cable. Its documentation says "A power panel is the furthest upstream power element modeled in NetBox" and "Only one port can be connected to a feed". Core has no busway, busbar, power shelf or battery object. This plugin adds those objects and the capacity arithmetic between them. It adds no second copy of a circuit, a device, a power supply module or a draw figure: those stay in core, and the plugin's models hang off them.

## Standards

- **Open Compute Project (OCP) specifications**, all on opencompute.org:
  - *Open Rack V3 Base Specification*, Revision 1.1, 5 March 2024. Section 6.3.1 gives the 48 V busbar as a figure. Section 12.1: IT gear accepts a nominal 51 V DC within 46 V to 52 V, or a nominal 54 V DC within 52 V to 56 V. Section 12.2: the IT gear input connector's power path has a minimum rating of "100A continuous". The text gives no current rating for the busbar itself.
  - *Open Rack V3 Power Shelf*, cover "Rev: 1.0" of 10 November 2022; OCP's download address names it rev 1.0.1. Section 2: "The power shelves shall house several rectifiers with minimum of N+1 redundancy". Section 3.1: "6x 3kW rectifier slots. Output power: 15kW with N+1 and dual cords. Direct connect to tap-boxes/facility – no intermediate PDU." Section 4.2: output is a "Narrow-range 48V system". The rectifier is the *Open Rack V3 48V PSU Specification*, Rev 1.0, of the same date: 3 kW, peak efficiency above 97.5 %, output "51V @NL and 50.5V @FL", or 3 V lower on command.
  - *Open Rack V3 BBU Shelf*, Rev 1.1, 13 September 2022. Section 4: "The BBU shelf shall house 6 BBU Modules with 5+1 redundancy", each of 3 kW. Section 5.1: output power up to 18 kW (27 kW peak); battery backup time at least 240 seconds, stated at 15 kW ("15KW discharge time >240s"); BBU life 8 years. Section 5.3: the busbar stays above 46 V during the transition from the power shelf. The module is the *Open Rack V3 48V BBU*, Rev 1.4, 12 September 2023: a lithium-ion pack that provides 3 kW for at least 4 minutes (section 4.2).
  - *Open Rack V3 HPR V2 72kW Power Shelf*, Rev 1.0.0, 12 June 2026: "6x 12kW PSU slots. Output power: 60kW with N+1 and dual cords".
  - *Open Rack V3 HVDC-LVDC 100kW Power Shelf Design Specification*, Version 1.0.0, 20 February 2026. Section 3.1: "1 OU shelf with 2 DC power inputs. 6x 18kW PSU slots. Input power: 100kW (limited by input connector)". Section 4.1: input "+/- 400Vdc to +/- 410Vdc nominal". Section 4.2: output a "Narrow-range 48V system". Its supply is the *Open Rack V3 +/- 400V to 50V 18kW PSU Design Specification*, Version 1.0.0, of the same date (full-load efficiency above 97.5 %). Neither text states the shelf's redundancy scheme.
  - *Open Rack Wide HVDC-LVDC 160kW Power Shelf Design Specification*, Version 1.0.0. Section 4.1: "11x 18kW PSU slots. Input power: 160kW, limited by the 50kW input feeds and the 3/3/3/2 PSU allocation. N+1 PSU redundancy". Section 5.2: output a "Narrow-range 48V system".
  - Output connectors of power shelves are rated in their own specifications: 500 A with airflow (Open Rack V3, Rev 2.0), 2 000 A (Open Rack V3 HPR, Rev 1.0.0) and 3 200 A continuous for the connector named 4000A (Open Rack Wide, Version 1.0.0). These are ratings of the connector, not of the busbar.
  - *Mt. Diablo Disaggregated Power Rack Specification 1.0.0*, effective 8 October 2026 (authors Microsoft, Meta, Google). Section 5: a power rack ("sidecar") scalable "from 800kW to 1MW+". Section 7.1.1: three-phase AC input at 480, 415 or 400 V, single feed or "dual AC input for N+N redundancy". Section 7.2: battery backup of "45 to 90 seconds holdup at 100% loading", or a capacitor bank. Section 7.3.1: output of +400 V and −400 V to common, or 800 V, at full load. Section 8.1.1: "The AC PDU takes in the AC power from the overhead busway". Section 8.1.3: output cables of 50 kW or 100 kW each. Section 8.1.4: ±400 V routed to the IT rack with three wires or with two (no midpoint), or 800 V with two wires; high-resistance or solid grounding. Section 8.3: a vertical busbar "designed to support up to 1.1MW average load power".
- **DMTF Redfish schemas**, read as JSON schema files on redfish.dmtf.org:
  - `PowerDistribution` v1.7.0: `EquipmentType` takes `RackPDU`, `FloorPDU`, `ManualTransferSwitch`, `AutomaticTransferSwitch`, `Switchgear`, `PowerShelf`, `Bus` ("An electrical bus") and `BatteryShelf` ("A battery shelf or battery-backed unit (BBU)"); there is no value named "Busway".
  - `PowerSupply` v1.8.0: `PowerCapacityWatts` and `SerialNumber`.
  - `Battery` v1.5.0: `CapacityRatedWattHours`, `StateOfHealthPercent`, `SerialNumber`, `BatteryChemistryType` (`LeadAcid`, `LithiumIon`, `NickelCadmium`) and `EnergyStorageType` (`Battery`, `Supercapacitor`).
  - `Sensor` v1.14.0, `SensorExcerpt`: `Reading`, the form in which `StateOfHealthPercent` is published.
- **IEC 61439-6:2012**, edition 1.0, published 23 May 2012: "Low-voltage switchgear and controlgear assemblies - Part 6: Busbar trunking systems (busways)". The IEC catalogue page says it covers busbar trunking systems rated up to 1 000 V AC or 1 500 V DC and is read together with IEC 61439-1:2011. The page shows edition 2.0 as under development (stage "Preparation of RVD"), with a forecast publication date of 17 February 2027 (page read on 25 December 2026). The text is sold, not public, and was not read.
- **NetBox 4.7.6** (release of 24 November 2026; code read at tag `v4.7.6`, paths relative to the `netbox/` folder of the source tree):
  - `dcim.PowerPanel` has `site`, `location` (both PROTECT) and `name`; its location must be in its site (`dcim/models/power.py:24-70`).
  - `dcim.PowerFeed` has `power_panel`, `rack`, `name`, `status`, `type`, `supply`, `phase`, `voltage`, `amperage`, `max_utilization`, `available_power` and `tenant` (power.py:73-150). Choices: `status` offline, active, planned, failed; `type` primary, redundant; `supply` ac, dc; `phase` single-phase, three-phase (`dcim/choices.py:2102-2153`). `clean()` refuses a rack in another site than the panel and a negative voltage on an AC feed (power.py:169-187).
  - `PowerFeed.save()` caches `available_power` as |`voltage`| × `amperage` × `max_utilization` / 100, multiplied by 1.732 for a three-phase feed, rounded (power.py:189-198).
  - `dcim.PowerPort` has `type`, `maximum_draw` and `allocated_draw`, both in watts, and refuses an allocated draw above the maximum (`dcim/models/device_components.py:504-546`). `get_power_draw()` returns the entered values, or, when both are empty, the sum over the ports cabled to its outlets, with per-leg sums when its single link peer is a three-phase feed (device_components.py:575-637).
  - `dcim.PowerOutlet` has `status`, `type`, `power_port`, `feed_leg` (A, B, C) and `color`; its power port must belong to the same device (device_components.py:640-694).
  - A cable joins a power port only to a power outlet or a power feed (`COMPATIBLE_TERMINATION_TYPES`, `dcim/constants.py:147-157`), and the models a cable may end on are fixed in core (`CABLE_TERMINATION_MODELS`, constants.py:131-145), so a plugin model cannot be a cable end.
  - `Rack.get_power_utilization()` divides the allocated draw of the ports linked to the rack's feeds by the sum of the feeds' `available_power` (`dcim/models/racks.py:684-703`). Racks have `cooling_capacity` in kW and no power capacity field (racks.py:138-153).
  - Core ships a "Power supply" module-type profile with the attributes `input_current`, `input_voltage`, `wattage` ("Available output power (watts)") and `hot_swappable` (`dcim/migrations/initial_data/module_type_profiles/power_supply.json`), and no battery profile.

## Data model

The plugin has nine models. `Busway`, `RackBusbar` and `PowerRack` extend `PrimaryModel`; the other six extend `NetBoxModel`. A field is required unless it is marked optional.

Core models used: `dcim.Site`, `dcim.Location`, `dcim.Rack`, `dcim.Device`, `dcim.Module`, `dcim.ModuleType`, `dcim.ModuleTypeProfile`, `dcim.PowerPanel`, `dcim.PowerFeed`, `dcim.PowerPort`, `dcim.PowerOutlet` and `tenancy.Tenant`. Currents are whole amperes, voltages whole volts and powers whole watts, as in core; all are positive integers.

**Every circuit stays a core `PowerFeed`, every box a core `Device`, every rectifier a core `Module`, and every entered draw figure stays on a core `PowerPort`.** The plugin adds the shared conductors between them and the capacity facts core has no field for.

### Busways

**Busway**: one run of busbar trunking.

| Field | Type and values |
| --- | --- |
| `power_panel` | FK to `dcim.PowerPanel`, PROTECT; the source of the run, which also gives its site |
| `location` | FK to `dcim.Location`, PROTECT, optional; the hall or row the run passes through |
| `name` | text, 100 characters; unique per power panel |
| `status` | `offline`, `active`, `planned`, `failed`, as on a core feed; default `active` |
| `type` | `primary`, `redundant`, as on a core feed; default `primary` |
| `supply` | `ac`, `dc`; default `ac` |
| `phase` | `single-phase`, `three-phase`; default `three-phase` |
| `voltage` | volts; line to line for a three-phase run, conductor to conductor for a DC run |
| `line_neutral_voltage` | volts, optional |
| `rated_current` | amperes, from the busway's data sheet |
| `max_utilization` | percent, 1 to 100, default 80; the derating, with the meaning core gives the same field on a feed |
| `length` | metres, decimal, optional |
| `paired_busway` | one-to-one to `Busway`, SET_NULL, optional; the run that backs this one up |
| `tenant` | FK to `tenancy.Tenant`, PROTECT, optional |

**TapOff**: one tap-off position on a busway.

| Field | Type and values |
| --- | --- |
| `busway` | FK to `Busway`, PROTECT |
| `position` | text, 50 characters; unique per busway |
| `power_feed` | one-to-one to `dcim.PowerFeed`, SET_NULL, optional; the circuit the tap-off delivers. Empty means the position is unused |
| `device` | one-to-one to `dcim.Device`, SET_NULL, optional; the tap-off box when it is itself a metered or managed device |
| `breaker_rating` | amperes, optional |
| `legs` | `A`, `B`, `C`, `AB`, `BC`, `CA`, or empty; the legs a single-phase tap-off uses on a three-phase busway |

The feed keeps its own supply, voltage, amperage and rack and stays the cable end for a device's power port, so cable tracing and core's rack utilisation keep working.

### Rack busbars

**RackBusbar**: a DC busbar inside one rack.

| Field | Type and values |
| --- | --- |
| `rack` | FK to `dcim.Rack`, PROTECT |
| `name` | text, 100 characters; unique per rack |
| `status` | `planned`, `active`, `offline`; default `active` |
| `voltage_class` | `48v` (the Open Rack V3 narrow-range system), `pm400v-3w` (±400 V with the midpoint on the busbar), `800v-2w` (two conductors 800 V apart: 800 V and return, or ±400 V without a midpoint) |
| `nominal_voltage` | volts; rule 7 |
| `rated_current` | amperes, optional; a manufacturer's value with no default, because the specifications read rate the connectors and not the busbar |

**BusbarConnection**: one thing attached to a busbar.

| Field | Type and values |
| --- | --- |
| `busbar` | FK to `RackBusbar`, CASCADE |
| `role` | `source`, `storage`, `load` |
| `component_type`, `component_id` | generic relation to `dcim.PowerOutlet` (a source or storage unit: the DC output of its shelf) or `dcim.PowerPort` (a load: the power input of the device). Unique together, so a component is on at most one busbar |
| `connector_count` | 1 or higher, default 1 |
| `connector_rating` | amperes, optional; used for loads only |

The plugin stores no draw on the connection: the figures are the port's own `allocated_draw` and `maximum_draw`. Each port's `allocated_draw` is taken as the share that port carries in normal operation, so a device with two inputs has its draw split between them, not entered twice.

### Shelves and backup

**PowerShelf**: the capacity facts of one power shelf. The shelf is an ordinary device; each rectifier or converter is a `dcim.Module` whose module type uses the core "Power supply" profile, and its output power is that profile's `wattage`.

| Field | Type and values |
| --- | --- |
| `device` | one-to-one to `dcim.Device`, CASCADE |
| `status` | `planned`, `active`, `offline`; default `planned` |
| `kind` | `ac-48v` (rectifier shelf), `hvdc-48v` (converter shelf fed at ±400 V or 800 V DC), `ac-hvdc` (shelf of a power rack) |
| `supply_slots` | 1 or higher |
| `supply_rating` | watts per supply; the design figure used while no supply module is recorded |
| `redundancy` | `n`, `n-plus-k`, `n-plus-n`; default `n` |
| `redundant_units` | the k of N+k; default 0 |
| `input_limit` | watts of input power, optional; for example 100 000 for the HVDC-LVDC shelf, whose input connector limits it |
| `efficiency` | percent, decimal, above 0 and up to 100, optional; output divided by input at full load. While it is empty the rules take 100 and the page says so |

**BackupUnit**: one battery or capacitor shelf. Its modules are ordinary `dcim.Module` rows with their own serial numbers.

| Field | Type and values |
| --- | --- |
| `device` | one-to-one to `dcim.Device`, CASCADE |
| `status` | `planned`, `active`, `offline`; default `planned` |
| `storage_type` | `battery`, `supercapacitor` |
| `chemistry` | `lead-acid`, `lithium-ion`, `nickel-cadmium`, `other`; required for a battery, empty for a supercapacitor |
| `module_slots`, `module_power` | 1 or higher; watts per module |
| `redundancy`, `redundant_units` | as on `PowerShelf` |
| `rated_output` | watts, optional; the most the unit delivers with every module working (18 kW for the Open Rack V3 BBU shelf, section 5.1) |
| `backup_power`, `backup_time` | watts, and seconds; the power at which the backup time is stated, and that time (15 kW and 240 s for the same shelf) |
| `rated_energy` | watt-hours, optional |
| `charge_power` | watts drawn from the busbar while charging, optional, no default. It is a manufacturer's value: section 5.2 of the shelf specification prints 1650 in a column headed KW, and the later module specification gives 265 W per module at the highest charge current, which is 1 590 W for six |
| `install_date`, `design_life_years` | date and whole years, optional |
| `replace_by` | date, not editable; stored on save as `install_date` plus `design_life_years`, empty when either is empty |
| `state_of_health`, `observed_at` | percent (0 to 100, decimal) and date-time, not editable; written only by the Redfish file view |

### Power racks and rack budgets

**PowerRack**: a rack that converts AC to ±400 V or 800 V DC for other racks. Its shelves are `PowerShelf` rows of kind `ac-hvdc`, its storage `BackupUnit` rows and its AC distribution unit an ordinary device.

| Field | Type and values |
| --- | --- |
| `rack` | one-to-one to `dcim.Rack`, CASCADE |
| `status` | `planned`, `active`, `offline`; default `planned` |
| `input_voltage` | volts AC, optional; the specification lists 480, 415 and 400 |
| `input_redundancy` | `single`, `n-plus-n`; default `single` |
| `output_wiring` | `pm400v-3w`, `pm400v-2w`, `800v-2w` |
| `grounding` | `high-resistance`, `solid`, optional |
| `rated_output` | watts |
| `busbar` | one-to-one to `RackBusbar`, SET_NULL, optional; the vertical busbar that collects the output of the shelves |
| `output_panel` | one-to-one to `dcim.PowerPanel`, PROTECT, optional; stands for the DC output in core |

Each output cable is an ordinary core feed on `output_panel`: supply `dc`, single-phase, cabled to the power port of the converter shelf in an IT rack. A row-level DC busway is a `Busway` on the same panel. **The voltage of such a feed is written as 800 for all three wirings.** This is a convention of this plugin: core has one signed voltage per feed, ±400 V is 800 V between the outer conductors, and only that figure gives the right power for the cable's current. The wiring itself is held in `output_wiring`.

**RackPowerBudget**: `rack` (one-to-one to `dcim.Rack`, CASCADE), `design_power` (watts), `reserved_power` (watts, 0 or higher, default 0).

### Findings

**PowerFinding**: one stored result of a check of rule 18. Rows are written only by the job; there is no form and no import, and the REST API is read-only for this model.

- `kind`: text, 50 characters; one of the values in rule 18.
- `object_type`, `object_id`: generic relation to one of the eight other models. (`kind`, `object_type`, `object_id`) is unique.
- `site`: FK to `dcim.Site`, CASCADE; `rack`: FK to `dcim.Rack`, CASCADE, empty for a busway or a tap-off. Both are copied from the object, for filtering.
- `measured`, `limit`: the two compared values, integers, empty for a mismatch; `message`: text field that names what was compared.
- `status`: `open`, `resolved`; `first_seen`, `computed_at`, `resolved_at`: date-times, the last one empty while open.

## Computed figures

These figures are computed when they are shown or checked, never stored on the objects.

**Capacity of a busway**, in volt-amperes: `voltage` × `rated_current` × `max_utilization` / 100, multiplied by 1.732 when three-phase, rounded. This is the formula core applies to a feed. Example: 415 V, 400 A, three-phase, 80 % gives 230 010 VA.

**Installed and usable capacity of a shelf.** The supply modules of a shelf are its device's modules whose type has the "Power supply" profile (the name is the plugin setting `power_supply_profile`). Take the `wattage` of each supply module with status `active`; when no supply module is recorded at all, take `supply_slots` times `supply_rating`. Installed capacity is the sum. Usable capacity is the sum without the k largest (`n-plus-k`), the sum of the smaller half, rounded down (`n-plus-n`), or the whole sum (`n`), and never more than `input_limit` × `efficiency` / 100. An active supply module without a `wattage` makes both figures unknown. The method gives the published figures:

| Shelf | Entered | Usable |
| --- | --- | --- |
| Open Rack V3 power shelf, section 3.1 | 6 × 3 kW, N+1 | 15 kW |
| Open Rack V3 HPR V2 shelf | 6 × 12 kW, N+1 | 60 kW |
| Open Rack Wide HVDC-LVDC shelf, section 4.1 | 11 × 18 kW, N+1, input limit 160 kW | 160 kW, the input limit, at an efficiency of 100 |

The 100 kW HVDC-LVDC shelf specification states no redundancy, so the operator enters the one the shelf is run with. The usable capacity of a backup unit is computed in the same way from `module_slots`, `module_power` and the redundancy; its installed modules are not counted, because core has no battery profile to tell them by.

**Active source, active storage.** A `source` connection whose device has a `PowerShelf` with status `active`; a `storage` connection whose device has a `BackupUnit` with status `active`. A shelf or backup unit with several outlets on a busbar counts once. The usable capacities of several shelves are added, and so are the `backup_power` and the `charge_power` of several units.

**Draw of a power port**, the first that applies:

1. its `allocated_draw`, when entered;
2. when its device has a `PowerShelf`: a derived figure. It is 0 when the shelf is not active. Otherwise the input of the shelf is the load of its busbar × the shelf's usable capacity ÷ the usable capacity of all active sources on that busbar, ÷ (`efficiency` / 100). The `allocated_draw` entered on other ports of the shelf is subtracted, not below 0, and the rest is split equally over the shelf's ports without an entry that are cabled or on a busbar. The figure is missing when the shelf is on no busbar or a usable capacity is unknown or the total is 0;
3. when at least one port is cabled to its power outlets (core's `get_downstream_powerports()`): the sum of the draws of those ports;
4. otherwise it is missing.

A sum with a missing part is a lower bound, and so is every figure derived from it. A port that is already on the path being followed is a loop and counts as missing there; a port reached over two different paths, for example through the two cords of one shelf, is not a loop.

This follows core's `get_power_draw()` with three differences. Core returns 0 for a shelf whose load is reached over a busbar (step 2). Core adds up the outlets only when `maximum_draw` is empty too, and otherwise returns 0 for an empty `allocated_draw` (step 3). Core counts a port without figures as 0 (step 4).

**Draw of a feed**: the draw of the port cabled to it; 0 for a feed without a cable.

**Load of a busway**: the sum of the draws of its tap-offs' feeds. In this and the next two figures every feed counts, whatever its status, because a draw is a budget and a planned circuit takes its share.

**Load of a busbar**: the draws of its load ports, plus the `charge_power` of its active storage, plus, when the busbar is the `busbar` of a `PowerRack`, the draws of all feeds on that rack's `output_panel`.

**Draw of a rack**: the sum of the draws of the feeds assigned to the rack. A rack without feeds has none.

A load with a missing part is a **lower bound**. The page shows it as "at least", lists the ports without a figure, and marks each figure as entered or derived. An empty `charge_power` does not make a load a lower bound; the page says that charging is not included.

Example. A `48v` busbar has three loads: 5 600 W, 4 000 W, and a server without figures and without outlets. Its load is at least 9 600 W. Two active shelves with 15 kW usable each and an efficiency of 96 % feed it, so each delivers 4 800 W and takes in 5 000 W. On the first shelf, port A has 3 000 W entered and port B nothing: B draws 2 000 W, and the two feeds together carry the 5 000 W once. On the second shelf neither port has an entry, and each draws 2 500 W. B's figure and both of the second shelf's are marked "at least".

**Leg loads of a three-phase busway.** A one-leg tap-off puts its draw on that leg and a two-leg tap-off half on each. For a three-phase feed whose port's draw comes from step 3, the draw behind each outlet goes to the outlet's `feed_leg`; what comes from an outlet without one, and every other three-phase draw, is split into thirds.

## Rules enforced on save

Rules 1 to 16 sit in each model's `clean()`, so the UI form, CSV import and the REST API refuse the same input. "Refused" below always means that. Rule 17 is deletion behaviour. Rule 18 is computed by a job and refuses nothing.

**Busways**

1. **Busway shape.** The location is in the panel's site. A DC busway is single-phase. `line_neutral_voltage` is allowed only on a three-phase AC busway and is below `voltage`.
2. **Changes to a busway in use.** While a tap-off of the busway has a feed, `power_panel`, `supply`, `phase` and `voltage` cannot change, and neither can a `line_neutral_voltage` once it is set; `rated_current` cannot be set below the highest `breaker_rating` of its tap-offs or the highest amperage of their feeds. `phase` cannot become single-phase while a tap-off has `legs`.
3. **Tap-off agrees with its feed.** The feed's power panel is the busway's panel and its supply is the busway's supply.
   - A three-phase feed needs a three-phase busway of the same voltage, and `legs` is empty.
   - A single-phase feed on a three-phase busway needs `legs`: with one leg the feed has the busway's `line_neutral_voltage`, which must be set; with two legs it has the busway's `voltage`.
   - On a single-phase busway the feed is single-phase, the voltages are equal and `legs` is empty.
   - A tap-off without a feed may keep its `legs` on a three-phase busway, because they describe the position.

   Voltages are compared without their sign, because core allows a negative voltage on a DC feed.
4. **Rating chain.** The feed's `amperage` is at most the `breaker_rating`, and the `breaker_rating` at most the busway's `rated_current`. Without a `breaker_rating`, the feed's `amperage` is compared with the `rated_current`.
5. **Tap-off box.** The device of a tap-off is in the busway's site.
6. **Busway pair.** A busway is not paired with itself. The partner has no pair or is already paired with this busway. Both have the same site, supply, phase and voltage; one is `primary` and the other `redundant`. The pair is mutual: saving one busway writes the link on its partner, and clears the link of a former partner. To change one of the compared fields the pair is dissolved first, which the same save may do.

**Busbars**

7. **Busbar voltage.** On a `48v` busbar, `nominal_voltage` is 46 to 56: the outer limits of the two options of section 12.1 of the base specification. On the other two classes it is 800. `rack` and `voltage_class` cannot change while the busbar has connections.
8. **Connection shape.** A `load` points at a power port, a `source` or `storage` at a power outlet. The component's device is in the busbar's rack. The component has no cable. A power port of a device that is a `source` or `storage` on a busbar is not a `load` on the same busbar: it would feed itself, or count its charging twice. The device of a `source` has a `PowerShelf`, the device of a `storage` connection a `BackupUnit`; these records are therefore created before the connection. All `source` connections of one device are on the same busbar, and so are all its `storage` connections, so that a capacity is not counted twice.
9. **Connector limit.** For a load whose port has a `maximum_draw`: `maximum_draw` ≤ `nominal_voltage` × `connector_rating` × `connector_count`. An empty `connector_rating` counts as 100 A on a `48v` busbar, the minimum that section 12.2 of the base specification requires of the IT gear input connector; on the other classes the rule is then not judged. Example: one connector at 100 A on a 51 V busbar allows 5 100 W. The rule is also checked when the busbar's `nominal_voltage` changes. `connector_rating` is empty for a source or storage connection.

**Shelves and backup units**

10. **Redundancy.** `n` and `n-plus-n` have `redundant_units` 0; `n-plus-k` has 1 ≤ `redundant_units` < the number of slots; `n-plus-n` needs an even number of slots. This holds for `supply_slots` and `module_slots`.
11. **Slots.** The device has at most `supply_slots` supply modules, whatever their status.
12. **Shelf kind.** The shelf's `source` connections are on a `48v` busbar for the kinds `ac-48v` and `hvdc-48v`, and on one of the other classes for `ac-hvdc`. This is checked when either the connection or the shelf is saved. When a shelf is saved with status `active`, every feed cabled directly to one of its power ports has supply `ac` for the kinds `ac-48v` and `ac-hvdc`, and `dc` for `hvdc-48v`. A shelf without cables or connections may be active; its page says what is missing.
13. **Backup unit figures.** `backup_power` is at most the unit's usable capacity. `rated_output`, when set, is at most `module_slots` × `module_power` and at least `backup_power`. When `rated_energy` is set, `rated_energy` × 3 600 ≥ `backup_power` × `backup_time`. The Open Rack V3 BBU shelf, six 3 kW modules at 5+1, passes with 18 000 W as `rated_output` and 15 000 W as `backup_power`; 18 000 W as `backup_power` is refused, with a message that names `rated_output` as the field for that figure. 15 000 W for 240 s needs at least 1 000 Wh.
14. **Chemistry.** Required for a battery, empty for a supercapacitor.

**Power racks and budgets**

15. **Power rack.** `busbar` is in the power rack's own rack and is not of class `48v`; its class need not match `output_wiring`, because a rack may collect ±400 V with a midpoint and route two wires. `output_panel` is in the rack's site. Changing the rack or class of a busbar that a power rack names is refused.
16. **Budget.** `reserved_power` is at most `design_power`.

**Deletion**

17. - *Refused*, by foreign keys with PROTECT: a power panel with busways or named as an output panel, a busway with tap-offs, a rack with busbars, a location or tenant named by a busway.
    - *Link emptied:* the feed or device of a tap-off, the partner of a busway, the busbar of a power rack. NetBox writes no change-log row for this, because these links are one-to-one.
    - *Deleted with their parent:* the `PowerShelf` or `BackupUnit` of a device, the connections of a busbar, the `PowerRack` and `RackPowerBudget` of a rack.
    - *Deleted by a `post_delete` receiver*, because a generic relation has no database cascade: the connections that name a deleted power port or outlet, and the findings that name a deleted plugin object. A receiver on `PowerShelf` and `BackupUnit` deletes the `source` or `storage` connections of that device, which rule 8 would no longer allow. Django sends `post_delete` for each row a cascade removes, so deleting a device reaches the connections of its ports too.

**Findings**

18. Most of the figures sit on core objects, and an edit there does not save a plugin row. The plugin does not refuse such an edit. A system job (`@system_job(interval=60)`, in minutes; the interval is chosen, not measured) computes the checks below. A button on each page queues the same job for the object's site. NetBox records what is installed; refusing the record of an overloaded busway would hide the overload.

    A breach found for the first time creates an `open` finding. One still found gets new values and a new `computed_at`. One no longer found becomes `resolved`. One found again is reopened and keeps its `first_seen`. A check whose limit is unknown is not judged and leaves an existing finding as it is. A load that is a lower bound is a breach when even the lower bound is above the limit; otherwise the check is not judged, and an existing finding stays as it is until the figures are complete.

    *Load checks*, for busways, busbars, shelves and power racks with status `active`:

    | Kind | Breach |
    | --- | --- |
    | `busway-over-capacity` | the load of the busway is above its capacity |
    | `pair-cannot-carry` | the loads of two paired active busways together are above the smaller of their capacities; recorded on the primary one |
    | `leg-imbalance` | the largest and the smallest leg load of a three-phase busway differ by more than `leg_imbalance_percent` of the largest. This is a plugin setting, default 20, a chosen value and not one from a standard. Not judged when a load is a lower bound |
    | `busbar-over-source` | the load of the busbar is above the usable capacity of its active sources. Not judged without an active source |
    | `busbar-over-rating` | the load of the busbar is above `nominal_voltage` × `rated_current`. Not judged without a `rated_current` |
    | `shelf-input-short` | usable capacity ÷ (`efficiency` / 100) is above the sum of `available_power` of the active feeds cabled to the shelf. Not judged when a cabled port of the shelf ends on something other than a feed, or when no port is cabled |
    | `backup-short` | the total `backup_power` of the busbar's active storage is below its load without `charge_power`. Judged only for a busbar with active storage |
    | `powerrack-output` | on `output_panel`, the `available_power` of the active `primary` feeds, or that of the active `redundant` feeds, adds up to more than `rated_output`. The two types are summed apart, because a rack with one feed of each does not need both in full; the larger sum is recorded |
    | `budget-exceeded` | the draw of the rack plus `reserved_power` is above `design_power`. Judged for every `RackPowerBudget` whose rack has feeds |

    *Mismatches after a core edit*, for objects of any status. The object no longer satisfies the rule named, and the message says which part:

    | Kind | Rules |
    | --- | --- |
    | `busway-mismatch` | 1 and 6 |
    | `tapoff-mismatch` | 3, 4 and 5 |
    | `connection-invalid` | 8; for example a cable added to a load's port, which would count that load twice |
    | `connector-exceeded` | 9 |
    | `shelf-overfilled` | 11 |
    | `shelf-mismatch` | 12 |
    | `powerrack-mismatch` | 15, and any feed on `output_panel` that is not DC, single-phase and 800 V |

## UI, API and integrations

- **Standard views:** list, detail, add, edit, CSV import, bulk edit and bulk delete for every model except `PowerFinding`, which has a list and a detail view; a "Power distribution" menu. One-to-one links, `position` and `component` are not offered in bulk edit.
- **CSV import** names related objects as core does. A busway is named by `site`, `power_panel` and `name`; a tap-off's feed by its name within that panel; a rack by `site`, `location` (optional) and `name`, because core keeps rack names unique per location only; a busbar by its rack and `name`; a connection's component by `device` and the name of the port or outlet, with `role` deciding which of the two is looked up. A pair is made by the row of the second busway. The rules above are reported per row.
- **Power panel page:** its busways with capacity, load and free capacity; a pair side by side with the figure for the loss of one side.
- **Busway page:** the tap-off positions, each with its feed, breaker, legs, rack and draw; unused positions; the three leg loads.
- **Rack tab "Power distribution":** the rack's busbars with their sources, storage and loads; installed and usable capacity and load; the total backup power and the shortest `backup_time` of the active units, labelled "at rated backup power"; the earliest `replace_by`; the budget beside the rack's draw.
- **Power rack page:** its shelves, storage and busbar, and its output feeds grouped by the rack they are assigned to, each with its available power and draw. This is the view across the racks one power rack serves.
- **Device tab:** on a shelf or backup unit, its slots, modules, redundancy and usable capacity; on any device, the busbars its ports are attached to.
- **Findings list:** open findings by default, filtered by kind, status, site and rack.
- **REST and GraphQL:** all models, with nested brief objects; filters by site, location, rack, power panel, status and voltage class, and for backup units by `replace_by` before a date; search on names and positions. The serializers of `Busway`, `RackBusbar`, `PowerShelf`, `BackupUnit` and `PowerRack` carry the computed figures read-only, each with a flag for a lower bound; an unknown figure is null.
- **Redfish file view**, on the page of a shelf or a backup unit; it needs the change permission for that object.
  - *Input:* a JSON file with one Redfish resource or an array of them, as saved by the operator's own collector, and the time it was taken (default: now). Resources are recognised by `@odata.type`; where the service published them does not matter. Up to 5 MB, a chosen limit.
  - *Shelf:* reads `PowerSupply` resources. The result compares their number with `supply_slots` and, matched by `SerialNumber`, `PowerCapacityWatts` with the module's `wattage`; it lists supplies without a module and modules without a supply. Nothing is written.
  - *Backup unit:* reads `Battery` resources. The result compares the sum of `CapacityRatedWattHours` with `rated_energy`, when every battery states it, and lists serial numbers without a module. It writes the lowest `StateOfHealthPercent.Reading` to `state_of_health` and the time to `observed_at`, and never an entered field.
  - *Refused:* a file that is not JSON or has no resource of the expected type; the same `@odata.id` twice; a health reading outside 0 to 100; a time in the future or before the stored `observed_at`. Other resource types in the file are counted and ignored.
- **Not done:** no connection to any power equipment, no live readings and no change to any core field. The derived draw of a shelf's port is shown beside the port, not written to it, so core's own rack utilisation includes the loads on a busbar only when the operator enters that figure.

## Design risks

1. **Core may grow into this ground.** A maintainer's reply of 27 June 2019 on the netbox-discuss list placed what lies beyond the feed "in the realm of facilities power management, which is well out of scope for NetBox". The announcement of NetBox 4.7 of 3 September 2026 says "The cooling model deliberately mirrors the power model", so core's physical model is still being extended. Because every circuit, device and module stays a core object, a later core busway or busbar model would replace the plugin's tables, not the data around them.
2. **Demand is small so far.** Core's discussions show #12902 "How to handle many to one power connections (DC bus bar)" (2 upvotes) and #20402 "How to model batteries and rectifiers for each site in NetBox?".
3. **Nearest existing things, and what they lack.** Core's power model has no shared conductor, no shelf redundancy and no energy storage; the open request #18048 and the closed request #18709 concern its edges. In `netbox-cabinet-view` a busbar is a mount type for placing devices, without voltage, current rating or feed. `netbox-wyesim` analyses three-phase failover and phase balance over core objects and stores no busway, shelf or battery.
4. **IEC 61439-6 is not built in.** Its text is sold and was not read. Short-circuit rating, protection degree and the standard's own derating rules are therefore not fields, and the one derating figure is `max_utilization`. The catalogue shows edition 2.0 under development, with a forecast publication date of 17 February 2027 (page read on 25 December 2026).
5. **Load sharing is an assumption.** The derived draw takes several shelves on one busbar to share the load in proportion to their usable capacity. The Mt. Diablo specification asks for droop and active current sharing between shelves (section 8.2), and the HVDC-LVDC shelf has a port for signals between shelves (section 5.3.5); neither guarantees that proportion. An entered `allocated_draw` on the shelf's port always takes its place.
6. **Simplified electricity.** Watts are compared with volt-amperes without a power factor, as core does, so that the figures agree with core's. Leg loads are sums of draws, not line currents, and no single leg is checked against the rating. `busbar-over-source` and `shelf-input-short` add up everything that is active: the loss of one shelf, or of one feed of a shelf with two cords, is not judged. Only a busway pair is. Backup time is the rated time at the rated power, because the specifications give one time at one load and no discharge curve.
7. **Reference values move.** Open Rack supplies went from 3 kW to 12 kW and 18 kW between 2022 and 2026, so the plugin ships no shelf catalogue. The 48 V limits of rule 7 fit Open Rack V3; Open Rack Wide shelves state the same "Narrow-range 48V system" and need no class of their own. A −48 V telecom plant is not covered.
8. **Left out.** The row-level 800 V DC power unit is known only from one vendor's announcement and has no public specification. The Redfish equipment type `Bus` is not imported, because it does not tell a busway from a rack busbar. Transfer switches, UPS units and generators sit upstream of the panel, where core's model begins.

## Sources

Read on 24 December 2026:

- Open Rack V3 Base Specification, Revision 1.1, revision table, sections 6.3, 12.1 and 12.2: <https://www.opencompute.org/documents/open-rack-base-specification-version-3-rev1-1-030524-pdf/>
- Open Rack V3 Power Shelf, cover Rev 1.0 (the download address says rev 1.0.1), sections 2, 3 and 4: <https://www.opencompute.org/documents/ocp-open-rack-v3-power-shelf-rev-1-0-1-pdf/>
- Open Rack V3 48V PSU Specification, Rev 1.0, sections 2 and 3: <https://www.opencompute.org/documents/orv3-48v-psu-spec-rev-1-0-docx-1/>
- Open Rack V3 BBU Shelf, Rev 1.1, revision history (pages 4 and 5) and sections 4 and 5: <https://www.opencompute.org/documents/open-rack-v3-bbu-shelf-spec-rev1-1-pdf-1/>
- Open Rack V3 48V BBU, Rev 1.4, revision history and sections 4.2 and 4.4: <https://www.opencompute.org/documents/open-rack-v3-bbu-module-spec-1-4-pdf/>
- Open Rack V3 HPR V2 72kW Power Shelf, Rev 1.0.0, revision history and section 4 (power shelf options): <https://www.opencompute.org/documents/open-rack-v3-hpr-v2-72kw-power-shelf-spec-v1-0-0-pdf/>
- Open Rack V3 HVDC-LVDC 100kW Power Shelf Design Specification, Version 1.0.0, revision history, sections 3.1, 4.1 and 4.2: <https://www.opencompute.org/documents/orv3-hvdc-lvdc-100kw-power-shelf-spec-1-0-0-pdf/>
- Open Rack V3 +/- 400V to 50V 18kW PSU Design Specification, Version 1.0.0, revision history and overview: <https://www.opencompute.org/documents/hvdc-lvdc-psu-18kw-spec-1-0-0-pdf/>
- Mt. Diablo Disaggregated Power Rack Specification 1.0.0, version history, sections 5 to 8: <https://www.opencompute.org/wp-content/uploads/2026/10/OCP-Specification-Mt.-Diablo-Disaggregated-Power-Rack-Specification-v1.0.0.pdf>
- Open Rack V3 Power Output Connector, Rev 2.0, section 5.2 (the busbar "is defined in the Open Rack Standard V3.0 specification"): <https://www.opencompute.org/documents/ocp-open-rack-v3-power-output-connector-rev2-0-pdf/>
- OCP list of Open Rack specifications (titles and versions): <https://www.opencompute.org/wiki/Open_Rack/SpecsAndDesigns>
- Redfish schema files `PowerDistribution.v1_7_0.json`, `Circuit.v1_10_0.json`, `Circuit.json` (the `NominalVoltageType` values), `PowerSupply.v1_8_0.json`, `Battery.v1_5_0.json`, `Outlet.v1_5_0.json`, `PowerSubsystem.v1_2_0.json`, `PowerEquipment.v1_2_3.json`, under <https://redfish.dmtf.org/schemas/v1/>
- IEC 61439-6:2012, catalogue page (title, edition, date, abstract, the "Under development" banner): <https://webstore.iec.ch/en/publication/5463>
- NetBox 4.7.6 source at tag `v4.7.6` on <https://github.com/netbox-community/netbox>: `netbox/dcim/models/power.py`, `netbox/dcim/models/device_components.py`, `netbox/dcim/models/racks.py`, `netbox/dcim/models/cables.py`, `netbox/dcim/models/modules.py`, `netbox/dcim/choices.py`, `netbox/dcim/constants.py`, `netbox/netbox/config/parameters.py`, `netbox/dcim/migrations/initial_data/module_type_profiles/power_supply.json`, `netbox/release.yaml`
- NetBox 4.7.6 documentation at the same tag: `docs/features/power-tracking.md`, `docs/models/dcim/powerpanel.md`, `powerfeed.md`, `powerport.md`, `poweroutlet.md`
- netbox-discuss, "Power feed with multiple PDU power port conections", reply of 27 June 2019: <https://groups.google.com/g/netbox-discuss/c/BmZCxaEhRdU>
- "NetBox 4.7 is GA: Cooling Joins the Power Model", 3 September 2026: <https://netboxlabs.com/blog/netbox-4-7-is-ga/>
- Django 6.1 documentation, model field reference, `ForeignKey.on_delete`, `CASCADE` ("the pre_delete and post_delete signals are sent for all deleted objects"): <https://docs.djangoproject.com/en/stable/ref/models/fields/>
- NetBox issues #18048 and #18709, discussions #12902 and #20402: <https://github.com/netbox-community/netbox>
- `netbox-cabinet-view`, `netbox_cabinet_view/models.py` and `choices.py`: <https://github.com/TheFlyingCorpse/netbox-cabinet-view>
- `netbox-wyesim`, README: <https://github.com/rahulsanjiv-r/netbox-wyesim>
- NVIDIA, "Why Scaling AI Compute Performance Requires a New Power Architecture", 11 August 2026 (cited only for the existence of a row-level power unit): <https://blogs.nvidia.com/blog/800-vdc-power-architecture-ai-factory/>

Read on 25 December 2026:

- Open Rack V3 HPR 2000A DC Power Output Connector, Rev 1.0.0, section 4: <https://www.opencompute.org/documents/ocp-orv3-hpr-2000a-dc-power-output-connector-rev1-0-0-final-pdf/>
- Open Rack Wide 4000A DC Power Output Connector, Version 1.0.0, sections 4 and 9: <https://www.opencompute.org/wp-content/uploads/2026/12/OCP-ORW-4000A-DC-Power-Output-Connector-REV1.0.0.pdf>
- Open Rack Wide HVDC-LVDC 160kW Power Shelf, Version 1.0.0, sections 4.1 and 5.2: <https://www.opencompute.org/wp-content/uploads/2026/12/OCP-ORW-HVDC_LVDC-160KW-Power-Shelf-REV1.0.0.pdf>
- Again, for single points: the Open Rack V3 Power Output Connector (section 3), the BBU shelf (sections 5.1 and 5.2), the BBU module (section 4.4), the 100 kW HVDC-LVDC shelf (sections 3.1 and 5.3.5, and a search of the text for a redundancy statement) and the Mt. Diablo specification (sections 7.1 to 8.2).
- Redfish schema files `PowerSupply.v1_8_0.json`, `Battery.v1_5_0.json`, `PowerDistribution.v1_7_0.json` and `Sensor.v1_14_0.json`.
- NetBox 4.7.6 source: `dcim/models/power.py`, `dcim/models/device_components.py`, `dcim/models/racks.py`, `dcim/constants.py`, `dcim/choices.py`, `netbox/jobs.py`, `core/signals.py`.
- The IEC catalogue page of IEC 61439-6 again, for the forecast date of edition 2.0.

Not read: the text of IEC 61439-6, which is sold, and the Redfish specification, which this design does not depend on.
