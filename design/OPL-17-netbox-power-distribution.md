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
  - *Open Rack V3 Base Specification*, Revision 1.1, 5 March 2024. Section 6.3.1 gives the 48 V busbar as a figure. Section 12.1: IT gear accepts a nominal 51 V DC within 46 V to 52 V, or a nominal 54 V DC within 52 V to 56 V. Section 12.2: the IT gear input connector's power path has a minimum rating of "100A continuous". The text gives no current rating for the busbar itself (open question Q1).
  - *Open Rack V3 Power Shelf*, cover "Rev: 1.0" of 10 November 2022; OCP's download address names it rev 1.0.1. Section 2: "The power shelves shall house several rectifiers with minimum of N+1 redundancy". Section 3.1: "6x 3kW rectifier slots. Output power: 15kW with N+1 and dual cords. Direct connect to tap-boxes/facility – no intermediate PDU." Section 4.2: output is a "Narrow-range 48V system". The rectifier is the *Open Rack V3 48V PSU Specification*, Rev 1.0, of the same date: 3 kW, peak efficiency above 97.5 %, output "51V @NL and 50.5V @FL", or 3 V lower on command.
  - *Open Rack V3 BBU Shelf*, Rev 1.1, 13 September 2022. Section 4: "The BBU shelf shall house 6 BBU Modules with 5+1 redundancy", each of 3 kW. Section 5.1: output power up to 18 kW (27 kW peak); battery backup time at least 240 seconds, stated at 15 kW ("15KW discharge time >240s"); BBU life 8 years. Section 5.3: the busbar stays above 46 V during the transition from the power shelf. The module is the *Open Rack V3 48V BBU*, Rev 1.4, 12 September 2023: a lithium-ion pack that provides 3 kW for at least 4 minutes (section 4.2).
  - *Open Rack V3 HPR V2 72kW Power Shelf*, Rev 1.0.0, 12 June 2026: "6x 12kW PSU slots. Output power: 60kW with N+1 and dual cords".
  - *Open Rack V3 HVDC-LVDC 100kW Power Shelf Design Specification*, Version 1.0.0, 20 February 2026. Section 3.1: "1 OU shelf with 2 DC power inputs. 6x 18kW PSU slots. Input power: 100kW (limited by input connector)". Section 4.1: input "+/- 400Vdc to +/- 410Vdc nominal". Section 4.2: output a "Narrow-range 48V system". Its supply is the *Open Rack V3 +/- 400V to 50V 18kW PSU Design Specification*, Version 1.0.0, of the same date (full-load efficiency above 97.5 %). Neither text states the shelf's redundancy scheme (open question Q3).
  - *Mt. Diablo Disaggregated Power Rack Specification 1.0.0*, effective 8 October 2026 (authors Microsoft, Meta, Google). Section 5: a power rack ("sidecar") scalable "from 800kW to 1MW+". Section 7.1.1: three-phase AC input at 480, 415 or 400 V, single feed or "dual AC input for N+N redundancy". Section 7.2: battery backup of "45 to 90 seconds holdup at 100% loading", or a capacitor bank. Section 7.3.1: output of +400 V and −400 V to common, or 800 V, at full load. Section 8.1.1: "The AC PDU takes in the AC power from the overhead busway". Section 8.1.3: output cables of 50 kW or 100 kW each. Section 8.1.4: ±400 V routed to the IT rack with three wires or with two (no midpoint), or 800 V with two wires; high-resistance or solid grounding. Section 8.3: a vertical busbar "designed to support up to 1.1MW average load power".
- **DMTF Redfish schemas**, read as JSON schema files on redfish.dmtf.org:
  - `PowerDistribution` v1.7.0: `EquipmentType` takes `RackPDU`, `FloorPDU`, `ManualTransferSwitch`, `AutomaticTransferSwitch`, `Switchgear`, `PowerShelf`, `Bus` ("An electrical bus") and `BatteryShelf` ("A battery shelf or battery-backed unit (BBU)"); there is no value named "Busway". Properties used: `Mains`, `Branches`, `PowerCapacityVA`, `PowerSupplyRedundancy`, `PowerSupplies`.
  - `Circuit` v1.10.0: `CircuitType` (`Mains`, `Branch`, `Subfeed`, `Feeder`, `Bus`), `RatedCurrentAmps`, `NominalVoltage` (an enumeration; its values include `DC48V`, `DCNeg48V`, `OpenRackV3`, `DC400V` and `DC800V`), `VoltageType` (`AC`, `DC`), `PhaseWiringType`.
  - `PowerSupply` v1.8.0: `PowerCapacityWatts`, `PowerSupplyType`, `InputNominalVoltageType`, `OutputNominalVoltageType`.
  - `Battery` v1.5.0: `CapacityRatedWattHours`, `NominalOutputVoltage`, `StateOfHealthPercent`, `ProductionDate`, `BatteryChemistryType` (`LeadAcid`, `LithiumIon`, `NickelCadmium`) and `EnergyStorageType` (`Battery`, `Supercapacitor`).
  - The Redfish specification itself was not read (open question Q5).
- **IEC 61439-6:2012**, edition 1.0, published 23 May 2012: "Low-voltage switchgear and controlgear assemblies - Part 6: Busbar trunking systems (busways)". The IEC catalogue page says it covers busbar trunking systems rated up to 1 000 V AC or 1 500 V DC and is read together with IEC 61439-1:2011. The page shows edition 2.0 as under development (stage "Preparation of RVD"), with a forecast publication date of 22 January 2027. The text is sold, not public, and was not read (open question Q4).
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

**Core models used.** `dcim.Site`, `dcim.Location`, `dcim.Rack`, `dcim.Device`, `dcim.Module`, `dcim.ModuleType`, `dcim.ModuleTypeProfile`, `dcim.PowerPanel`, `dcim.PowerFeed`, `dcim.PowerPort`, `dcim.PowerOutlet` and `tenancy.Tenant`. `Busway` and `RackBusbar` extend `PrimaryModel`; the other plugin models extend `NetBoxModel`. Every generic relation is a `ContentType` foreign key plus a `PositiveBigIntegerField` object id; the database does not cascade through it, so rule 14 states how such rows are removed. Currents are whole amperes, voltages whole volts and powers whole watts, as in core.

The design decision that shapes everything below: **every circuit stays a core `PowerFeed`, every box a core `Device`, every rectifier a core `Module`, and every draw figure stays on a core `PowerPort`.** The plugin adds the shared conductors between them and the capacity facts core has no field for.

### Busways

**Busway**: one run of busbar trunking.

- Hangs off `dcim.PowerPanel` (`power_panel`, PROTECT). The panel is the busway's source and gives its site. Core is not enough because a panel supplies feeds directly: nothing between the panel and the feeds can hold one rating that many feeds share.
- `location`: optional FK to `dcim.Location` (PROTECT, as on a core power panel), the hall or row the run passes through.
- `name`: unique per power panel.
- `status` and `type`: the values of core's feed status (offline, active, planned, failed) and feed type (primary, redundant).
- `supply` (ac, dc), `phase` (single-phase, three-phase), `voltage` (line to line for a three-phase run), `line_neutral_voltage` (optional).
- `rated_current`: amperes.
- `max_utilization`: percentage, 1 to 100, default 80; the derating, with the meaning core gives the same field on a feed.
- `length`: metres, optional. `tenant`: optional (PROTECT, as on a core feed).
- `paired_busway`: optional self-referencing one-to-one (SET_NULL) to the busway that backs this one up.
- Computed: capacity (rule 2).

**TapOff**: one tap-off position on a busway.

- `busway` (PROTECT), `position` (a label, unique per busway).
- `power_feed`: optional one-to-one to `dcim.PowerFeed` (SET_NULL), the circuit this tap-off delivers. Empty means the position is unused. The feed keeps its own supply, voltage, amperage and rack and stays the cable end for a device's power port, so cable tracing and core's rack utilisation keep working. The tap-off adds only the busway, the position and the breaker.
- `device`: optional one-to-one to `dcim.Device` (SET_NULL), the tap-off box itself when it is metered or managed.
- `breaker_rating`: amperes. `legs`: A, B, C, AB, BC or CA for a single-phase tap-off on a three-phase busway.

### Rack busbars

**RackBusbar**: a DC busbar inside one rack.

- Hangs off `dcim.Rack` (`rack`, PROTECT); `name` unique per rack. Core is not enough because a busbar joins several sources and many loads without a cable, and core allows a power port exactly one cable to one outlet or feed.
- `voltage_class`: `48v` (the Open Rack V3 narrow-range system), `pm400v-3w` (±400 V with the midpoint routed) or `800v-2w` (two conductors 800 V apart: 800 V to return, or ±400 V without a routed midpoint).
- `nominal_voltage`: volts; on a `48v` busbar any value from 46 to 56 (51 and 54 are the two nominal values of the base specification), 800 for the other two classes.
- `rated_current`: amperes, optional; entered from the busbar's own data sheet (open question Q1).
- `status`: planned, active, offline.

**BusbarConnection**: one thing attached to a busbar.

- `busbar` (CASCADE), `role`: `source`, `storage` or `load`.
- `component`: generic relation limited to `dcim.poweroutlet` (for a source or a storage unit: the shelf's DC output) and `dcim.powerport` (for a load: the device's power input). The load's budgeted and maximum draw are read from the port's own `allocated_draw` and `maximum_draw`; the plugin stores no draw figure. The plugin assumes that each port's `allocated_draw` is the share that port carries in normal operation, so a device with two inputs has its draw split between them, not entered twice.
- `connector_count` (default 1) and `connector_rating` in amperes, optional. Its default on a `48v` busbar is 100, the minimum rating that section 12.2 of the base specification requires of the IT gear input connector; on the other two classes it has no default.

### Shelves and backup

**PowerShelf**: the capacity facts of one power shelf.

- One-to-one to `dcim.Device` (`device`, CASCADE). The shelf is an ordinary core device with module bays; each rectifier or converter is a core `dcim.Module` whose module type uses the core "Power supply" profile, and its output power is that profile's `wattage`. Core is not enough because neither the device nor the profile says how many supplies the shelf takes or how many of them are spare.
- `status`: planned, active, offline. An *active source* in the rules below is a `source` connection whose device has a `PowerShelf` with status `active`.
- `kind`: `ac-48v` (rectifier shelf), `hvdc-48v` (converter shelf fed at ±400 V or 800 V DC), `ac-hvdc` (shelf of a power rack).
- `supply_slots`: positive integer. `supply_rating`: watts per supply, the design figure used while no module is installed.
- `redundancy`: `n`, `n-plus-k` or `n-plus-n`; `redundant_units`: the k of N+k.
- `input_limit`: watts of input power, optional; such as the 100 kW input connector limit of the HVDC-LVDC shelf.
- `efficiency`: percent, 1 to 100, optional; output power divided by input power at full load. While it is empty the rules take 100 and say so beside the result.
- Computed: installed and usable capacity (rule 11).

**BackupUnit**: one battery or capacitor shelf.

- One-to-one to `dcim.Device` (`device`, CASCADE); its modules are core `dcim.Module` rows with their own serial numbers and status. Core is not enough because it has no energy, backup-time, chemistry or service-life field and no battery profile.
- `status`: planned, active, offline. *Active storage* is a `storage` connection whose device has a `BackupUnit` with status `active`.
- `storage_type`: `battery` or `supercapacitor`; `chemistry`: `lead-acid`, `lithium-ion`, `nickel-cadmium`, `other`; the values follow the Redfish `Battery` schema.
- `module_slots`, `module_power` (watts), `redundancy`, `redundant_units`: as on a power shelf.
- `rated_output`: watts, optional; the most the unit can deliver with every module working (18 kW for the Open Rack V3 BBU shelf, section 5.1).
- `backup_power` (watts) and `backup_time` (seconds): the power at which the backup time is stated, and that time (15 kW and 240 s for the same shelf).
- `rated_energy`: watt-hours, optional. `charge_power`: watts drawn from the busbar while charging (open question Q2).
- `install_date`, `design_life_years`; computed `replace_by`.
- *(later, with the Redfish import)* `state_of_health` (percent, 0 to 100) and `observed_at`: last observed values, written only by that import.

**PowerFinding**: one stored result of a check (rule 15): `kind`, the object it concerns (generic relation to a plugin model), the two compared values, `status` (`open`, `resolved`), `first_seen`, `computed_at`, `resolved_at`. (`kind`, object) is unique.

### Later objects

**PowerRack**: a disaggregated power rack serving several racks. One-to-one to `dcim.Rack`; its shelves are `PowerShelf` rows of kind `ac-hvdc`, its storage `BackupUnit` rows, its vertical busbar a `RackBusbar`. Fields: `input_voltage`, `input_redundancy` (single feed, N+N), `output_wiring` (three-wire ±400 V, two-wire ±400 V, two-wire 800 V), `rated_output` in watts, `grounding` (high-resistance or solid) and `output_panel`, a `dcim.PowerPanel`. The power rack's DC output is represented in core by that panel: each output cable is an ordinary core feed with supply `dc`, cabled to the power port of an IT rack's converter shelf, and a row-level DC busway is a `Busway` on the same panel. How a three-wire output is written in a feed's single `voltage` field is undecided (open question Q7).

**RackPowerBudget**: one-to-one to `dcim.Rack`, with `design_power` and `reserved_power` in watts, shown beside the computed source capacity and the allocated draw.

## Rules enforced on save

Rules 1 to 13 are raised in the plugin model's `clean()`, so the form, CSV import and the REST API refuse the same input. The exceptions: rule 6 also writes the partner's link in `save()`; rule 12 is checked in `PowerShelf.clean()` when the shelf is moved to status `active`, because cables are created after the shelf; rule 14 is deletion behaviour, part of it carried out by signal receivers and not in `clean()`; rule 15 is computed by a job and stored.

**Rules that a core edit can break.** Rules 1, 3 to 6, 8 to 10 and 12 read values held on core objects (a feed's supply, voltage and amperage; a cable; a port's `maximum_draw`; a device's rack, site and modules). An edit of the core object does not save the plugin row, so `clean()` keeps these rules only at the plugin row's own save. The plugin does not refuse the core edit. The job of rule 15 runs the same checks against current core data and stores each breach as a finding.

1. **Busway sanity.** The busway's location is in its panel's site. The voltage is positive on an AC busway. A DC busway is single-phase. `line_neutral_voltage` is allowed only on a three-phase AC busway and is below `voltage`.
2. **Busway capacity.** Capacity in volt-amperes = `voltage` × `rated_current` × `max_utilization` / 100, multiplied by 1.732 when three-phase, rounded: the formula core applies to a feed. Example: 415 V, 400 A, three-phase, 80 % gives 230 010 VA.
3. **Tap-off agrees with its feed.** The feed's power panel is the busway's panel and its supply is the busway's supply. A three-phase feed needs a three-phase busway and has the busway's voltage. A single-phase feed on a three-phase busway has `legs` set: one leg with the feed at `line_neutral_voltage` (so a one-leg tap-off needs that field set on the busway), two legs with the feed at `voltage`. In every other case `legs` is empty and the voltages are equal.
4. **Rating chain.** Feed `amperage` ≤ tap-off `breaker_rating` ≤ busway `rated_current`.
5. **One feed, one tap-off.** A feed belongs to at most one tap-off. A tap-off's device is in the busway's site.
6. **Busway pair.** A busway is not paired with itself; the partner has no pair or is already paired with this busway; both have the same site, supply, phase and voltage; one is `primary` and the other `redundant`. The pair is mutual: `save()` sets the partner's link and empties the link of a former partner.
7. **Busbar voltage.** On a `48v` busbar, 46 ≤ `nominal_voltage` ≤ 56 (the outer limits of the two options of section 12.1 of the base specification; the range also admits the 48 V a rectifier gives on command). On a `pm400v-3w` or `800v-2w` busbar, `nominal_voltage` is 800.
8. **Connection shape.** A `load` connection points at a power port; a `source` or `storage` connection at a power outlet. The component's device is in the busbar's rack. The component has no cable. A component is on at most one busbar. The device of a `source` connection has a `PowerShelf` record, the device of a `storage` connection a `BackupUnit` record.
9. **Connector limit.** For a load whose port has a `maximum_draw` and whose connection has a `connector_rating`: `maximum_draw` ≤ `nominal_voltage` × `connector_rating` × `connector_count`; without either value the rule is not judged. Example: one connector at the default 100 A on a 51 V busbar allows 5 100 W. The default is the specification's minimum; where the connector's data sheet allows more, the operator enters that rating.
10. **Shelf shape.** The number of the device's modules with the "Power supply" profile is at most `supply_slots`. `n` needs `redundant_units` = 0; `n-plus-k` needs 1 ≤ `redundant_units` < `supply_slots`; `n-plus-n` needs an even `supply_slots`. The redundancy checks apply to a backup unit with `module_slots` in place of `supply_slots`; a backup unit's module count is not checked, because core has no battery profile to tell its modules by.
11. **Unit capacity.** Take the `wattage` of each active supply module of the shelf, or `supply_slots` times `supply_rating` while no module is installed. Installed capacity is their sum. Usable capacity is the sum without the k largest (`n-plus-k`), the sum of the smaller half (`n-plus-n`), or the whole sum (`n`), and never more than `input_limit` × `efficiency` / 100. A module without a `wattage` makes the result "not judged". The rule reproduces the published figures: six 3 kW rectifiers at N+1 give 15 kW (power shelf specification, section 3.1); six 12 kW supplies at N+1 give 60 kW (HPR V2 shelf); six 3 kW battery modules at 5+1 give 15 kW, the power at which section 5.1 states the 240 s backup time (BBU shelf, sections 4 and 5.1).
12. **Shelf kind agrees with its feeds and its busbar.** When a `PowerShelf` is moved to status `active`: the feeds cabled to its device's power ports are `ac` for kinds `ac-48v` and `ac-hvdc`, and `dc` for `hvdc-48v`; its `source` connection is on a `48v` busbar for the two `-48v` kinds and on a `pm400v-3w` or `800v-2w` busbar for `ac-hvdc`.
13. **Backup unit sanity.** `backup_power` is at most the usable capacity of rule 11 computed from `module_slots`, `module_power` and the redundancy. `rated_output` is at most `module_slots` × `module_power` and at least `backup_power`. The Open Rack V3 BBU shelf passes with 18 000 W as `rated_output` and 15 000 W as `backup_power`; 18 000 W entered as `backup_power` is refused, with a message that names `rated_output` as the field for that figure. Where `rated_energy` is set, `rated_energy` × 3 600 ≥ `backup_power` × `backup_time`; a unit stated at 15 000 W for 240 s needs at least 1 000 Wh.
14. **Deletion.** By foreign key: a power panel with busways, a busway with tap-offs, a rack with busbars, and a location or tenant named by a busway cannot be deleted (PROTECT). Deleting a core feed or a tap-off's device empties that link on the tap-off; deleting a busway's partner empties `paired_busway` (SET_NULL). Deleting a core device removes its `PowerShelf` or `BackupUnit`; deleting a busbar removes its connections (CASCADE). By receiver, because a generic relation has no database cascade: a `post_delete` receiver on `dcim.PowerPort` and on `dcim.PowerOutlet` deletes the `BusbarConnection` rows that name the deleted component, and a `post_delete` receiver on each plugin model deletes the findings that name the deleted row. Django sends `post_delete` for every row removed by a cascade, so deleting a device removes the connections of its ports and outlets as well.
15. **Findings are computed, stored and shown, not refused.** A system job (`@system_job(interval=60)`, in minutes; the interval is chosen, not measured) and a button on each page recompute them, because the figures change on core objects the plugin does not save. A breach found for the first time creates a finding with status `open`; one still found has its values and `computed_at` updated; one no longer found is set to `resolved` with `resolved_at`; one found again is reopened. **The reason:** NetBox records what is installed; refusing the record of an overloaded busway would hide the overload.
    - *Busway load.* For each tap-off feed, the allocated draw of the port cabled to it, from core's `get_power_draw()`. Where that port belongs to a device with a `PowerShelf`, has no `allocated_draw` of its own and no cabled downstream port, core returns 0 although the shelf feeds a busbar. The plugin then derives the port's draw: the busbar load (below) × the shelf's usable capacity ÷ the usable capacity of all active sources on that busbar, ÷ `efficiency` / 100, split equally over the shelf's cabled power ports. The page marks each figure as entered or derived. A shelf port with neither an entered draw nor a busbar connection makes the busway "not judged"; it is never counted as 0.
    - *Busbar load.* The allocated draw of the busbar's loads plus the `charge_power` of its active storage.
    - `busway-over-capacity`: the busway load exceeds the capacity of rule 2.
    - `pair-cannot-carry`: the busway load of both busways of a pair exceeds the smaller capacity of the two.
    - `busbar-over-source`: the busbar load exceeds the usable capacity of its active sources.
    - `busbar-over-rating`: the busbar load exceeds `nominal_voltage` × `rated_current`; not judged while `rated_current` is empty.
    - `shelf-input-short`: a shelf's usable capacity ÷ `efficiency` / 100 exceeds the sum of `available_power` of the feeds cabled to its power ports.
    - `backup-short`: the `backup_power` of the busbar's active storage is below the allocated draw of its loads.
    - Breaches of save rules after a core edit: `busway-mismatch` (rules 1 and 6), `tapoff-mismatch` (rules 3 to 5), `connection-invalid` (rule 8; for example a cable added to a busbar load's port, which would make core count that load a second time), `connector-exceeded` (rule 9), `shelf-overfilled` (rule 10), `shelf-mismatch` (rule 12).
16. *(later)* **Leg balance.** A finding when the allocated draw of a busway's largest and smallest leg differ by more than a configured percentage.
17. *(later)* **Power rack output.** Every feed of a power rack's `output_panel` has supply `dc`; the sum of their `available_power` is at most `rated_output`.
18. *(later)* **Rack budget.** `design_power` ≥ allocated draw + `reserved_power`; a breach is a finding.
19. *(later)* **Imports never overwrite entered values.** The Redfish import writes `state_of_health` (0 to 100) and `observed_at` and proposes differences for entered fields.

## UI, API and integrations

- **Power panel page:** its busways with capacity, allocated draw and free capacity; a pair shown side by side with the "one side lost" figure.
- **Busway page:** the tap-off positions in order, each with its feed, breaker, legs, rack and allocated draw; unused positions.
- **Rack tab "Power distribution":** the rack's busbars, each with its sources, storage and loads; installed, usable and allocated power; backup power and the shortest `backup_time` of its units, labelled "at rated backup power" (open question Q9).
- **Device tab:** on a shelf, its slots, installed modules, redundancy and usable capacity; on any device, the busbar its ports are attached to.
- **Findings list:** the findings of rule 15, open ones by default, filtered by status, site, rack and kind.
- **Standard views:** list, detail, edit, CSV import, bulk edit and bulk delete for every model, and a "Power distribution" menu.
- **REST and GraphQL:** all models, nested brief objects, filters by site, location, rack, power panel, status and voltage class; search on names and positions.
- **Redfish import** *(later)*: a command that reads a saved Redfish response and maps `PowerDistribution` resources of `EquipmentType` `Bus`, `PowerShelf` and `BatteryShelf` to `Busway`, `PowerShelf` and `BackupUnit`; `Circuit.RatedCurrentAmps` and `NominalVoltage` to ratings; `PowerSupply.PowerCapacityWatts` to a comparison with the module's `wattage`; `Battery.CapacityRatedWattHours` and `StateOfHealthPercent` to the backup unit. `Bus` can describe a busway or a rack busbar, so the operator chooses the target; `NominalVoltage` is an enumeration and needs a table to whole volts. The other equipment types are not imported.
- **Not done:** no writes to any power equipment; no live readings; no change to any core field. The plugin does not set `allocated_draw` on a shelf's power port, so core's own rack utilisation sees the loads on a busbar only if the operator enters that figure; the shelf page shows the derived value of rule 15 beside it.

## First version and later

**First version:** `Busway`, `TapOff`, `RackBusbar`, `BusbarConnection`, `PowerShelf`, `BackupUnit`, `PowerFinding`; rules 1 to 15; the standard views and the panel, busway, rack and device views; REST and GraphQL.

**Later:** `PowerRack` with its output panel and rule 17; `RackPowerBudget` and rule 18; leg balance (rule 16); the Redfish import with `state_of_health`, `observed_at` and rule 19; a row view across the racks one power rack serves.

**What the first version does not do, and why:**

- **No power rack object.** Its specification reached 1.0.0 in October 2026, and the row-level 800 V DC equipment above it is known only from one vendor's page, which gives 2027 as that vendor's forecast of availability (open question Q6). A power rack's shelves, busbars and backup units can already be recorded.
- **No power factor.** Core adds port watts and compares them with feed volt-amperes; the plugin does the same so that its figures agree with core's (open question Q8).
- **No rating taken from IEC 61439-6.** Short-circuit rating, protection degree and the standard's derating rules are not modelled, because the text was not read and a second edition is in preparation (open question Q4). The one derating figure is `max_utilization`.
- **No per-leg check.** Until rule 16 exists, a three-phase busway's total capacity is compared with its total load, so one overloaded leg is not seen.
- **No measured conversion loss.** `efficiency` is one entered figure per shelf; without it the input checks assume no loss.
- **No discharge curve.** Backup time is the rated time at the rated power.
- **No transfer switches, UPS units or generators.** They sit upstream of the panel, where core's model begins.

## Design risks

1. **Core may grow into this ground.** A maintainer's reply of 27 June 2019 on the netbox-discuss list placed what lies beyond the feed "in the realm of facilities power management, which is well out of scope for NetBox". The announcement of NetBox 4.7 of 3 September 2026 says "The cooling model deliberately mirrors the power model", so core's physical model is still being extended and the 2019 statement may no longer hold. Because every circuit, device and module stays a core object, a later core busway or busbar model would replace the busway and busbar tables and their child tables, not the data (open question Q12).
2. **Nearest existing things, and what they lack.**
   - Core power model: panel, feed, port, outlet; no shared conductor, no shelf redundancy, no energy storage. The open core request #18048 "Recursive Power Calculation" (5 thumbs-up) and the closed request #18709 "Allow Devices to be added to Power panels" (closed as not planned) concern its edges.
   - Core "Power supply" module-type profile: output power per module; no slot count and no redundancy.
   - `netbox-cabinet-view`: a busbar is one of its mount types, with mechanical subtypes and positions for placing devices; its models hold no voltage, current rating or feed.
   - `netbox-wyesim`: its README calls it a "Thin, read-only" plugin that analyses three-phase failover and phase balance over core objects; it stores no busway, shelf or battery model.
   - `netbox-pdu-control` and `axians-netbox-plugin-pdu` concern managed PDUs; their models were not read (open question Q10).
   - Demand shown in core's discussions is small: #12902 "How to handle many to one power connections (DC bus bar)" (2 upvotes) and #20402 "How to model batteries and rectifiers for each site in NetBox?".
3. **Reference values move.** Open Rack supplies went from 3 kW to 12 kW and 18 kW between 2022 and 2026 (see also open question Q11), so the plugin seeds no shelf catalogue: slot counts and ratings are entered per shelf or come from core module types. The IEC catalogue shows edition 2.0 of IEC 61439-6 under development, with the IEC's forecast of publication on 22 January 2027; it may change the rating characteristics a busway record should hold.
4. **Two sums of load.** Core computes rack utilisation from cabled ports; the plugin computes busbar load from connections and derives a shelf's input draw from it (rule 15). Core's own figure agrees only if the operator keeps the shelf port's `allocated_draw` in step. The derived figure assumes that sources share a busbar's load in proportion to their usable capacity (open question Q13).
5. **The 48 V voltage limits come from one specification.** Rule 7's range fits Open Rack V3; a −48 V telecom plant (Redfish has `DCNeg48V` for it) or another busbar system needs a further voltage class.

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
- NVIDIA, "Why Scaling AI Compute Performance Requires a New Power Architecture", 11 August 2026 (cited only for the vendor's own forecast and dates): <https://blogs.nvidia.com/blog/800-vdc-power-architecture-ai-factory/>

Not read: the text of IEC 61439-6 (Q4); the Redfish specification (Q5); the 800 V DC white paper (Q6); the Open Rack Wide specifications (Q11); the Open Rack V3 HPR and Open Rack Wide output connector specifications (Q1).

## Open questions

Q1. What current is an Open Rack V3 busbar rated for? The base specification gives the busbar as a figure and states no ampere rating. OCP lists output connector specifications named for 2000 A and 4000 A, which were not read. Reading them settles a default for `RackBusbar.rated_current`.

Q2. What does a BBU shelf draw while charging? Section 5.2 of the shelf specification lists an input power of "1650(275/BBUx6)" under a unit column that reads KW. Revision 0.92 of the module specification lowered the maximum charger input from 275 W to 250 W, and its current table gives a charger input of 0 to 250 W and a total draw from the busbar of 265 W at 5 A per module. Confirmation of the shelf figure settles the default of `charge_power`.

Q3. Which redundancy does the 100 kW HVDC-LVDC shelf run with? Neither the shelf specification nor the specification of its 18 kW supply was found to state one. The answer gives the test figure for that shelf under rule 11.

Q4. What does IEC 61439-6 require of a busway's ratings and tap-off units, and what will its second edition change? The text is sold and was not read. No second edition is published; the IEC catalogue page shows edition 2.0 under development (stage "Preparation of RVD"). Reading the standard, and the new edition once published, settles whether `Busway` needs further rating fields and whether one derating percentage is adequate.

Q5. Where do Redfish services publish these resources, and what do real busways, shelves and battery shelves return? The Redfish specification on dmtf.org could not be opened. A saved response from each kind of equipment settles the import mapping.

Q6. What do the joint 800 V DC white paper of March 2026 and the row-level power unit specify? They are known only from one vendor's page of 11 August 2026. Reading the white paper settles the fields of `PowerRack` and whether a row-level unit needs its own model.

Q7. How is a ±400 V output written in a core power feed, whose `voltage` is one signed number: as 800 with the wiring (three-wire or two-wire) held by the plugin, or, for three wires, as two feeds of +400 and −400? The answer fixes rule 17.

Q8. Should an AC busway carry a power factor? Core compares watts with volt-amperes without one. The answer decides whether the plugin's figures may differ from core's.

Q9. How does backup time change with load? The specifications read give one time at one load. A manufacturer's discharge curve settles whether the time can be scaled to the allocated draw.

Q10. What do `netbox-pdu-control` and `axians-netbox-plugin-pdu` store? Only their descriptions are known. Reading their models settles whether a managed tap-off box should link to their records.

Q11. Do the Open Rack Wide specifications (base specification, 160 kW HVDC-LVDC power shelf) need a further voltage class or shelf kind? They are listed by OCP and were not read.

Q12. Do the NetBox maintainers intend to add busway, busbar or battery objects to core? Asking them before building settles design risk 1.

Q13. How do several shelves on one busbar share its load, and what is a shelf's efficiency at its usual load? The supply specifications read give efficiency at peak or full load and describe current sharing between the supplies of a shelf. Measured input and output power of shelves in service settle the derived draw of rule 15 and a default for `efficiency`.
