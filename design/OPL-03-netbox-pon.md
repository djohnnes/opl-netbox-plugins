# OPL-03. Fibre to the home and PON networks (`netbox-pon`)

- Package: `netbox-pon`
- Status: Proposal; nothing is built
- NetBox: 4.7.6

## Problem

An FTTH operator must know, for every customer line, which OLT port and splitter chain serve it. It must also know how many subscribers share that port, and whether the optical loss stays inside the class, including when GPON, XGS-PON and 50G-PON share one fibre plant.

## Standards

- **GPON:** ITU-T G.984.1 (requirements), G.984.2 (optics), G.984.3 (transmission convergence), G.984.5 (wavelength bands).
- **XG-PON:** G.987.1, G.987.2, G.987.3.
- **XGS-PON:** G.9807.1.
- **50G-PON:** G.9804.1, G.9804.2, G.9804.3.
- **Coexistence:** G.9805.
- **Optical components:** G.671.
- **Fibre:** G.652.
- **25GS-PON:** the specification of the 25GS-PON multi-source agreement (MSA), version 4.0 of 13 March 2026. It is not an ITU-T Recommendation; its optics build on IEEE 802.3ca.

The standards use "ONU", so the plugin uses ONU for what operators also call an ONT.

## Data model

The plugin has eleven models: five reference tables and six models for the plant. All extend `PrimaryModel`, so `description`, `comments`, `owner` and tags are not repeated below. A field is required unless it is marked optional. Losses are decimals with two places, distances decimals in kilometres with three places, wavelengths decimals in nanometres with one place.

### Reference tables

The rows below are created once, when the plugin is installed. An operator can edit and delete them and add rows. A later release can add further rows, once and only if the name is not taken; it never changes a row or brings a deleted one back.

**PONTechnology**

- `name`, `slug`: each unique.
- `standard_body`: `itu-t`, `ieee` or `msa`; `standard_reference`: text. The shipped rows have `itu-t` and the Recommendations listed under "Standards", 25GS-PON has `msa` and its specification; their slugs are the names in lower case.
- `line_rate_down`, `line_rate_up`: optional text, for display only.
- `max_onu_id`: integer, the highest ONU-ID; the lowest is 0.
- `max_split`: integer, the number of outputs the transmission layer supports.
- `fibre_distance_km`, `fibre_distance_limit_km`: the default for a port and the highest value a port may be given.
- `differential_distance_km`, `differential_distance_limit_km`: the same for the difference between the nearest and the farthest ONU.
- `accepts_onus_of`: optional, many-to-many to `PONTechnology`: technologies whose ONUs an OLT port of this one can also serve.

| Technology | `max_onu_id` | `max_split` | Fibre km (default / limit) | Differential km (default / limit) | Source |
| --- | --- | --- | --- | --- | --- |
| GPON | 253 | 128 | 20 / 60 | 20 / 20 | G.984.3; G.984.1 clauses 8 to 10 and 12; G.984.2 Table 2a and Appendix V |
| XG-PON | 1022 | 256 | 20 / 60 | 20 / 40 | G.987.3 (05/2025); G.987.1 clause 8.5 |
| XGS-PON | 1020 | 256 | 20 / 60 | 20 / 40 | G.9807.1 clauses C.11.2.1, A.8.5 and A.8.6 |
| 50G-PON | 1019 | 256 | 20 / 60 | 20 / 40 | G.9804.2 clause 11.2.1; G.9804.1 clauses 9.4.1 and 9.5 |
| 25GS-PON | 1018 | 256 | 20 / 40 | 20 / 40 | MSA 4.0: clause C.11.2.1 reserves 1019 and 1020 on top of the values G.9807.1 reserves; Annex B1. The split is taken over from G.9807.1 |

A fibre distance above the default needs optics, or a reach extender, made for it. For 50G-PON, G.9804.3 (Table 6-3) still leaves the optics for 40 km of differential distance for further study. The 1:256 split is what the Recommendations ask the transmission layer to support "or possibly more"; the loss budget sets the real limit.

`accepts_onus_of` is shipped for one case: an XGS-PON port accepts XG-PON ONUs. With the basic wavelength set, G.9807.1 clause A.5.2.3 requires the system to serve both on one port by sharing time.

**WavelengthPlan**: a pair of downstream and upstream bands of a technology.

- `technology`, `name`: unique together.
- `down_min_nm`, `down_max_nm`, `up_min_nm`, `up_max_nm`: each minimum is below its maximum.
- `source`: text.

| Technology | Plan | Downstream nm | Upstream nm | Source |
| --- | --- | --- | --- | --- |
| GPON | regular | 1480–1500 | 1260–1360 | G.984.5 Table 1 |
| GPON | reduced | 1480–1500 | 1290–1330 | G.984.5 Table 1 |
| GPON | narrow | 1480–1500 | 1300–1320 | G.984.5 Table 1 |
| XG-PON | standard | 1575–1580 | 1260–1280 | G.987.2 |
| XGS-PON | basic | 1575–1580 | 1260–1280 | G.9807.1 clause A.8.2 |
| XGS-PON | optional | 1480–1500 | 1300–1320 | G.9807.1 clause A.8.2 |
| 50G-PON | option 1 | 1340–1344 | 1260–1280 | G.9804.3 Tables 9-5, 9-7 and 9-8 |
| 50G-PON | option 2, wideband | 1340–1344 | 1290–1310 | as above |
| 50G-PON | option 2, narrowband | 1340–1344 | 1298–1302 | as above |
| 50G-PON | option 3 | 1340–1344 | 1284–1288 | as above |
| 25GS-PON | UW0 | 1356–1360 | 1260–1280 | upstream: MSA 4.0 Annex B2 |
| 25GS-PON | UW1 | 1356–1360 | 1290–1310 | see the note |
| 25GS-PON | UW1 narrowband | 1356–1360 | 1298–1302 | upstream: MSA 4.0 Annex B1, exception 3b |
| 25GS-PON | UW3 | 1356–1360 | 1284–1288 | upstream: MSA 4.0 Annex B1, exception 3 |

Note: the 25GS-PON downstream band and the UW1 band come from IEEE 802.3ca. The published standard was not read for them; the values are those of the task force's public motions (1358 ± 2 nm and 1300 ± 10 nm), and the `source` field of these rows says so. For outdoor OLTs, G.987.1 and G.9807.1 allow the 10-Gigabit downstream band to reach 1581 nm; an operator who needs that adds a plan.

**OpticalClass**: an optical path loss class of a technology.

- `technology`, `name`: unique together.
- `min_loss_db`, `max_loss_db`: the minimum is below the maximum.
- `source`: text.

| Technology | Classes (minimum–maximum loss in dB) | Source |
| --- | --- | --- |
| GPON | A 5–20, B 10–25, C 15–30, B+ 13–28, C+ 17–32, D 20–35 | G.984.2 Table 2a, Annex A, Appendix V (C+ and D are informative) |
| XG-PON | N1 14–29, N2 16–31, E1 18–33, E2 20–35 | G.987.2 Table 6-1 |
| XG-PON, multi-PON module | B+ 13–28, C+ 17–32, D 20–35 | G.9805 Table 6-1 |
| XGS-PON | N1 14–29, N2 16–31, E1 18–33, E2 20–35, B+ 13–28, C+ 17–32 | G.9807.1 Table B.6.1, which gives B+ and C+ for the optional wavelength set; with the basic set they apply to a multi-PON module (G.9805 Table 6-1) |
| XGS-PON, multi-PON module | D 20–35 | G.9805 Table 6-1 |
| 50G-PON | N1 14–29, N2 16–31, E1 18–33, E2 20–35, C+ 17–32 | G.9804.3 Tables 6-1 and 6-2 |
| 50G-PON, multi-PON module | B+ 13–28, D 20–35 | G.9805 Table 6-1 |
| 25GS-PON | N1 14–29, N2 16–31, E1 18–33, E2 20–35, B+ 13–28, C+ 17–32, D 20–35 | MSA 4.0 Annex B1: the maxima; the N1 minimum; the other minima follow from the 15 dB range it keeps, and for B+ this is an assumption |

Amendment 3 of G.9804.3 (02/2026) supplies the optical levels of the 50G-PON classes E1 and E2 that earlier texts left for further study.

**FibreAttenuation**: the loss of fibre per kilometre in a wavelength region.

- `name`: unique.
- `min_nm`, `max_nm`: the minimum is below the maximum. Two rows may share an end point but not overlap further.
- `attenuation_db_km`: decimal with three places.
- `source`: text.

| Region nm | dB/km | Source |
| --- | --- | --- |
| 1260–1310 | 0.47 | G.652 Table 2 (G.652.D), note 2: 0.40 plus 0.07 |
| 1310–1530 | 0.40 | G.652 Table 2: maximum from 1310 to 1625 nm |
| 1530–1565 | 0.30 | G.652 Table 2: maximum from 1530 to 1565 nm |
| 1565–1625 | 0.40 | G.652 Table 2: maximum from 1310 to 1625 nm |

These are cable maxima of G.652.D, so the 1577 nm band is covered at 0.40 dB/km. G.652 Table I.1 also gives typical values for concatenated links: 0.5 dB/km for 1260–1360 nm, 0.275 for 1530–1565 nm and 0.35 for 1565–1625 nm. They are not shipped, because they leave out the GPON downstream band at 1490 nm. An operator with measured values or another fibre edits the rows.

**SplitterType**

- `name`: unique.
- `inputs`: 1 or 2; `outputs`: integer, 2 or more.
- `max_loss_db`; `min_loss_db`: optional, not above the maximum.
- `source`: text.

The shipped rows are those of G.671 clause 6.6, normal reach, wavelength range WR1 (1260–1360 and 1480–1625 nm), minimum–maximum in dB:

| | 2 | 4 | 8 | 16 | 32 | 64 |
| --- | --- | --- | --- | --- | --- | --- |
| 1 input | 2.8–3.9 | 5.4–7.4 | 8.2–10.6 | 10.8–14.1 | 13.3–17.5 | 16.1–20.9 |
| 2 inputs | 2.6–4.2 | 5.1–7.7 | 7.6–11.2 | 10.1–14.7 | 12.7–18.2 | 15.2–21.7 |

The rows are named by inputs and outputs, from "1:2" to "2:64", with "G.671 clause 6.6, WR1" as source. G.671 has no row for 128 outputs. An operator who uses such a splitter adds a type with the values of its datasheet. Splitters whose outputs have unequal losses are not covered.

### Plant

**ODN**: one passive fibre plant, from the head end to the customers (optical distribution network).

- `name`, `slug`: each unique.
- `site`: FK to `dcim.Site`, the head end.
- `tenant`: optional FK to `tenancy.Tenant`.
- `status`: `planned`, `active` (default) or `retired`. The status is information; no rule reads it.

**ODNSegment**: a length of fibre, from the head end or a splitter output downwards.

- `name`: unique in the whole plant, so that imports can refer to it and a branch can move to another ODN.
- `odn`: FK to `ODN`. It is entered for a feeder. For any other segment the plugin sets it on save to the ODN of the upstream splitter.
- `upstream_splitter`: optional FK to `Splitter`, and `upstream_output`: optional integer. Both are empty for a segment that starts at the head end (a feeder), and both are set for any other.
- `length_km`: 0 or more.
- `connectors`, `splices`: integers, default 0.
- `extra_loss_db`: default 0, for example an attenuator.
- `cable`: optional FK to `dcim.Cable`. It is a reference only: length and end points are not compared with the cable.

A segment does not name its lower end. The splitter or ONU at that end names the segment.

**Splitter**

- `name`: unique in the whole plant. A splitter has no ODN field; its ODN is that of its input segment.
- `splitter_type`.
- `input_segment`: one-to-one to `ODNSegment`.
- `second_input_segment`: optional one-to-one to `ODNSegment`, for a splitter with two inputs that joins two feeders. G.9805 clause 6.3 describes this as a way to run two PON generations on one plant.
- `insertion_loss_db`: optional, the measured or datasheet value. It replaces both the minimum and the maximum of the type.
- `site`: FK to `dcim.Site`; `location`: optional FK to `dcim.Location` of that site.
- `device`: optional one-to-one to `dcim.Device`, so that the splitter can also be a NetBox device with front and rear ports and keep core cable tracing.

**CoexistenceElement**: a wavelength filter (WDM1r or CEx of G.9805) that puts several OLT ports on one feeder. It is attached to the feeder and not to the ports: every port of the feeder then passes through it.

- `name`: unique.
- `feeder`: one-to-one to `ODNSegment`.
- `site`, `location`, `device`: as for `Splitter`.

**PONPort**: one PON technology on an OLT interface. A multi-PON module has one row per technology on the same interface.

- `interface`: FK to `dcim.Interface`; `technology`: unique together.
- `wavelength_plan`, `optical_class`: both of the port's technology.
- `feeder`: optional FK to `ODNSegment`.
- `coexistence_loss_db`: optional, the loss from this port through the coexistence element of the feeder. It counts only while the feeder has an element, so it can be entered before the element is recorded. The loss is taken from the element's datasheet; G.9805 Appendix I gives only examples, between 0.8 and 1.5 dB for PON bands.
- `max_onus`: integer, the operator's limit; filled on save when left empty, with the smaller of the technology's `max_split` and `max_onu_id` plus 1.
- `max_fibre_distance_km`, `max_differential_distance_km`: filled from the technology on save when left empty.
- `tx_power_dbm`, `rx_sensitivity_dbm`: optional, for information. No rule reads them, because the class already states the permitted loss.

A port without a feeder is free.

**ONU**

- `serial_number`: optional, unique, twelve characters: the four-character vendor ID and the vendor-specific serial number as eight hexadecimal digits. G.984.3, G.987.3, G.9807.1 and G.9804.2 define both parts with four bytes each. It is changed to upper case on save.
- `status`: `planned` (default), `active`, `offline` or `retired`.
- `technology`: FK to `PONTechnology`.
- `pon_port`: FK to `PONPort`; `drop_segment`: one-to-one to `ODNSegment`. Both are required unless the ONU is retired.
- `onu_id`: optional integer, assigned by the OLT.
- `device`: optional one-to-one to `dcim.Device`.
- `site`: optional FK to `dcim.Site`; `customer_reference`: optional text, for example an order or line number.
- `service_profile`: optional text, the name of the profile on the OLT.
- `tenant`: optional FK to `tenancy.Tenant`.

Saving an ONU as retired empties `pon_port`, `drop_segment` and `onu_id`, so that the output and the ONU-ID can be used again. When the port of an ONU changes and the same save gives no new `onu_id`, the old one is emptied, because the new port assigns its own.

### Settings

| Setting | Default | Meaning |
| --- | --- | --- |
| `connector_loss_db` | 0.50 | loss per connector; the G.671 maximum for a single fibre (6.7.1) |
| `splice_loss_db` | 0.10 | loss per splice; a planning value. G.671 gives 0.08 as typical and 0.30 as maximum for an actively aligned fusion splice, 0.15 and 0.50 for passively aligned and mechanical ones (6.14 and note 9) |
| `olt_device_roles` | empty | slugs of the device roles that count as OLT; empty means no check |

## How loss, split and distance are calculated

The path of an ONU runs from its drop segment upwards through splitters to a feeder. At a splitter with two inputs it continues to the feeder of the ONU's port. If the path does not lead to that feeder, the ONU is **not connected to its port**: its loss, split and distance are unknown, and it is left out of the port's differential distance.

- **Highest loss**, calculated once for the downstream and once for the upstream band, the larger one counting: fibre length times attenuation, connectors, splices and extra loss of every segment, the maximum loss of every splitter, and the port's `coexistence_loss_db` if the feeder has a coexistence element. When a band touches several rows of `FibreAttenuation`, the highest value counts.
- **Lowest loss**: the same sum with the minimum loss of every splitter (the maximum where the type has no minimum), the smaller direction counting. Fibre, connectors and splices count with the same values as before, so a short line can in reality have somewhat less loss than shown.
- **Split**: the product of the outputs of all splitters on the path.
- **Fibre distance**: the sum of the segment lengths. The differential distance of a port is the difference between its farthest and its nearest ONU, retired ones left out.

If a part of a band is in no row of `FibreAttenuation`, or the feeder has a coexistence element and the port has no `coexistence_loss_db`, the loss is shown as unknown and rule 9 is not applied.

A multi-PON module needs no loss for its internal filter, because the classes of G.9805 apply at its output (clause 6.2).

## Rules enforced on save

The rules sit in each model's `clean()`, so the UI form, CSV import and the REST API refuse the same input. Values that the plugin fills, empties or changes on save are set in `save()`, and `clean()` applies the same step first. Rows are created from the head end downwards: ODN, feeder, port, splitter, segment, ONU. A coexistence element can be added to its feeder at any time.

**Structure**

1. A segment starts either at the head end or at a numbered splitter output. The output is between 1 and the number of outputs of its type, and each output has at most one segment. An ODN has at most two feeders.
2. A segment has at most one lower end: one input of one splitter, or one ONU. A feeder with a splitter, an ONU, a port or a coexistence element cannot be given another ODN by hand. A segment with a port, an element or a splitter that uses both inputs stays a feeder.
3. The location and the device of a splitter or coexistence element are at its site when it is saved. A second input is allowed only on a type with two inputs. Both input segments are then feeders of the same ODN, and different ones. Following the input segments upwards from any splitter ends at a feeder; a change that would make a loop is refused. The type of a splitter cannot change to one with fewer outputs than the highest one used, or to one input while two are connected; the same holds for an edit of the type itself. When a splitter or segment is connected to a place in another ODN, all segments below it get the new ODN in the same transaction.
4. The feeder of a port, and that of a coexistence element, is a segment that starts at the head end. The interface of a port is on a device whose role is in `olt_device_roles`, when that setting is not empty.
5. Coexistence: the wavelength bands of two ports on the same ODN do not overlap, downstream or upstream, in any combination, and a shared end point counts as overlap. A filter cannot separate two signals on the same wavelength, so this holds with and without a coexistence element. Ports that share one upstream wavelength by time are not covered (see "Design risks"). For example, XGS-PON (basic) fits beside GPON with the reduced or narrow plan but not the regular one, and a third generation fits as 50G-PON option 3, as G.9804.1 clause 7.3 describes. The rule is applied when a port or a wavelength plan is saved. Two feeders of one ODN count together, whether or not they meet in a splitter.

**ONUs**

6. An ONU that is not retired is connected to its port: its path leads to the feeder of that port. This is checked when the ONU is created and when its port, drop segment or status changes. A change to a segment, splitter or port above it is not refused; the ONUs that lose their port get a warning until they are given the right one.
7. The technology of an ONU is that of its port. It may also be one listed in the port technology's `accepts_onus_of`, if that technology has a plan with exactly the bands of the port's plan. A change of a port's technology or wavelength plan is refused if one of its ONUs would then break this rule or rule 8. A wavelength plan or class that a port uses cannot move to another technology.
8. An ONU-ID is unique per port and not above `max_onu_id` of the port's technology. A port has at most `max_onus` ONUs that are not retired, planned ones included. `max_onus` is at least 1, not below the number of ONUs present and not above `max_onu_id` plus 1. The distance values of a port are not above the limits of its technology. `max_onu_id` of a technology cannot be set below an ONU-ID in use on its ports.

**Limits of the optical plan**

9. The highest loss is not above the maximum of the port's class.
10. The split is not above the technology's `max_split`.
11. The fibre distance and the differential distance of the port are not above the port's values.

Rules 9 to 11 are refusals for an ONU with the status planned, checked when it is created and when its status, port, drop segment or technology changes. For an active or offline ONU they are warnings, because the line exists and the record must be able to say so. When a new ONU raises the differential distance of a port, only the new one is refused.

**Warnings**

A warning never blocks a save. It is shown on the page of the ONU, port and ODN, and in the read-only REST field `findings`:

- an ONU that is not connected to its port;
- an ONU whose technology no longer suits its port, because `accepts_onus_of` or the bands of a wavelength plan were changed;
- a feeder without a coexistence element whose ports are on more than one interface, and an interface whose ports are on more than one feeder. Both are normal for a moment while a plant is changed;
- an ONU that breaks rule 9, 10 or 11 because of its status, or because a segment, splitter, port or reference row was changed later. Such changes are not refused, so that measured values can always be entered;
- a lowest loss below the minimum of the class: the line needs an attenuator;
- a loss that is unknown;
- an ODN with two feeders that do not meet in one splitter;
- a splitter or coexistence element whose device or location has been moved to another site in NetBox.

**Deletion.** Foreign keys to an interface, a site or a tenant, and those between the models of the plugin, use `on_delete=PROTECT`. A branch is therefore removed from the ONUs upwards, and a device with a used OLT interface cannot be deleted. The keys to a cable, a location or a device use `SET_NULL`: the field becomes empty. A coexistence element can be deleted while the feeder has ports, because no object refers to it. An entry in `accepts_onus_of` does not keep a technology from being deleted.

**Usual changes to a plant.** They need no special action:

- *Add a second technology on the same feeder:* change the GPON plan to reduced or narrow if needed, add the coexistence element to the feeder, enter the loss on the existing port, and add the new port. The ONUs keep their port. With a multi-PON module only the new port row is added.
- *Add it on a second feeder:* change the GPON plan if needed, give the first splitter a type with two inputs, add the second feeder and connect it, and add the new port to it.
- *Replace XG-PON by XGS-PON:* change the technology, plan and class of the port in one save. XG-PON ONUs suit it as before.
- *Move ONUs to another technology:* change the port and technology of each ONU. The drop segment stays.
- *Move a splitter to another tree:* change its input segment. Everything below follows. Then set the new port on its ONUs with bulk edit; the list of ONUs can be filtered by "not connected to its port".
- *Take a technology out:* move or retire its ONUs, delete the port, then delete the coexistence element, or disconnect and delete the second feeder.

## UI, API and integrations

- **Standard views:** list, detail, add, edit, CSV import, bulk edit and bulk delete for every model, with REST and GraphQL.
- **ODN tree:** a tab on the ODN with every feeder, splitter, segment and ONU. Each splitter output and each ONU shows its loss per port technology. An output is free when it has no segment, or a segment without a splitter or an ONU at its end.
- **Device tab:** a "PON" tab on `dcim.Device` pages with the ports of an OLT, or the splitter, coexistence element or ONU the device stands for.
- **Capacity report:** a page, also as CSV, with one row per port: device, interface, technology, ODN, ONUs by status, `max_onus`, free splitter outputs below it, highest split, and the smallest margin to the class maximum. Free ports are listed at the end. It can be filtered by site, ODN and technology.
- **Planning action:** `POST` on a REST action "find free output", with the same form in the UI.
  - The technology is that of the planned ONU. Input: `latitude`, `longitude`, `technology`; optional `drop_length_km`, `connectors` (default 2), `splices` (default 0) and `limit` (default 10).
  - Result: free splitter outputs whose path leads to a port that suits this technology under rule 7, nearest first by straight line, each with splitter, output, port, distance, highest loss and margin. The splitter's position is that of its device if that has coordinates, otherwise that of its site.
  - Only outputs where a planned ONU would pass rules 8 to 11 are listed. For a free output that already has a segment, the values of that segment are used instead of the input. Otherwise, without `drop_length_km`, the straight line is used and the result is marked as estimated, because the real route is longer. The number of splitters without coordinates is reported.
  - It refuses missing or invalid coordinates and an unknown technology. It creates nothing.
- **ONU comparison:** a script that compares an inventory exported from the OLTs with the plan.
  - Input: a CSV or JSON file with `device`, `interface`, `technology` (the slug of the port's technology), `serial_number` and, where known, `onu_id`; and a switch "write", off by default.
  - Result: ONUs missing in the plan, ONUs missing on the OLT, a different port, and a different ONU-ID.
  - With "write" it sets only the `onu_id` of ONUs found on the planned port, and the status of a planned ONU to active. It never creates an ONU, because the file does not say which drop serves it.
  - It refuses the whole file if a column is missing, a serial number appears twice, or a device, interface or technology is unknown. Fetching the data from the OLTs is left to the operator's own collector.
  - The ONU-IDs of a port are written together: those that change are emptied first, so that two ONUs can exchange theirs. An ID that rule 8 refuses is reported and nothing is written for that port.
- **Export for field crews:** a CSV file per ODN with one row per ONU: customer reference, serial number, status, OLT, interface, ONU-ID, the splitters and outputs in order from the head end, drop segment, fibre distance, and the highest loss per direction.

## Design risks

- The reference tables hold values from Recommendations that are still amended. A changed value reaches existing installations through the release notes, because an upgrade does not overwrite rows.
- The calculated loss rests on maxima and planning values. It is a planning figure and does not replace a measurement.
- Rule 5 compares wavelength bands only. The isolation a filter or receiver needs depends on the components (G.9805 leaves it to the application) and is not checked.
- Two generations that share one upstream wavelength by time, as in G.9804.1 clause 7.3, Figure 7-6 (for example XGS-PON and 50G-PON option 1), cannot be recorded; rule 5 refuses them. The one exception is XG-PON ONUs on an XGS-PON port.
- A second OLT port that protects the first one on the same fibre is not recorded; rule 5 refuses it. EPON, 10G-EPON, NG-PON2, video overlay and reach extenders are not covered.

## Sources

Read on 21 December 2026:

- ITU-T G.984.x (including G.984.2, G.984.3, G.984.5), G.987.x, G.9807.1, G.9804.x (including G.9804.2), G.9805, G.671, G.652 and G.988.

Read on 25 December 2026, the clauses and tables named in the text, as free downloads from itu.int:

- G.984.1 (03/2008), G.984.2 (08/2019), G.984.3 (2014) with Amendment 2 (11/2025), G.984.5 (02/2022).
- G.987.1 (03/2016), G.987.2 (2023) with Amendment 1 (06/2023), G.987.3 (05/2025).
- G.9807.1 (2023) with Amendment 1 (05/2025).
- G.9804.1 (2019) with Amendment 3 (05/2025), G.9804.2 (2021) with Amendment 3 (11/2025), G.9804.3 (2021) with Amendment 3 (02/2026). Each contains the earlier amendments.
- G.9805 (2022) with Amendment 2 (11/2025), G.671 (11/2025), G.652 (08/2024).

Read on 25 December 2026 elsewhere:

- 25GS-PON Specification, version 4.0, 13 March 2026 (25gspon-msa.org).
- IEEE P802.3ca task force, public list of motions (wavelength plan).
