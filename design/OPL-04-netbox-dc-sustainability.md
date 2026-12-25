# OPL-04. Datacenter energy and water reporting (`netbox-dc-sustainability`)

- **Package:** `netbox-dc-sustainability`
- **Status:** Proposal; nothing is built.
- **NetBox:** 4.7.6.

## Problem

Commission Delegated Regulation (EU) 2024/1364 requires the operator of a data centre with an installed IT power demand of at least 500 kW to report the information of its Annexes I and II for the previous calendar year. The first report was due on 15 September 2024; since 2025 reports are due on 15 May of every year. They go to the European database, through a national reporting scheme where the Member State has set one up (Art. 3(1)). The parent obligation is Article 12 of Directive (EU) 2023/1791. Germany's Energieeffizienzgesetz (EnEfG) adds binding limits.

The figures come from many meters, certificates and spreadsheets. NetBox knows the sites, feeds and devices, but it has no place for the readings, for the reported values, or for the record of measurement points and devices, which must be kept for ten years.

## Standards

- **Commission Delegated Regulation (EU) 2024/1364**: Art. 2 (definitions), Art. 3 (reporting), Annexes I and II (the reported values), Annex III (the indicators).
- **Corrigendum of 31 October 2024** (OJ L, 2024/90664): it replaces Figure 3 in Annex II, point 1(k), and changes no text.
- **Directive (EU) 2023/1791**, Article 12: the parent obligation.
- **Energieeffizienzgesetz (EnEfG)**, §§ 3, 11 and 12: German limits and the duty to run a management system.
- **European Commission, FAQ and guidance on the European database on data centres**, version of 3 July 2026, and the **Reporter Guide** of the reporting platform, version 3.1.

Annex II refers to the EN 50600-4 series "or equivalent". These standards are sold, not freely readable, and were not read. The design does not need them: the FAQ (Annex II (1), CEN/CENELEC standards) says that the regulation words its requirements so that they can be followed without the standards. The plugin records which measurement category the operator used and does not check it.

## Data model

The plugin has seven models. All extend `PrimaryModel`, so `description`, `comments`, `owner` and tags are not repeated below. A field is required unless it is marked optional. Decimals have 24 digits, nine of them after the point, unless stated otherwise; powers in kW have 12 digits, three after the point. Dates are calendar days in the time zone of the site.

### ReportingFacility

One data centre in the sense of the regulation. A NetBox site can have several. Under the FAQ, data centres at different addresses are always separate, while the operator may report several computer rooms on one site separately or together.

- `name`: unique per site.
- `site`: FK to `dcim.Site`; `location`: optional FK to `dcim.Location` of that site.
- `reference_id`: optional, unique; letters, digits and hyphens. It is the identifier of the data centre in the European database, and stays the same when the operator changes.
- **Annex I, point 1:**
  - `owner_contact`, `operator_contact`: FK to `tenancy.Contact`. They are not named `owner`, because `PrimaryModel` already has a field of that name. The FAQ explains who counts as owner.
  - `lau_code`: text, the local administrative unit code of Eurostat. It is not checked against the Eurostat table, which changes yearly.
  - `dc_type`: `enterprise`, `colocation` or `co-hosting`.
  - `structure`: `structure` or `group-of-structures`.
  - `mixed_services`: boolean, default false: a colocation data centre that also offers co-hosting, or the reverse.
  - `operation_start`: date, the first day of the month in which operation began.
- `operation_end`: optional date, the last day of operation.
- **Annex I, point 2**, each an optional text such as "N+1", "N+2" or "2N":
  - `power_redundancy_high_voltage`, `power_redundancy_low_voltage`, `power_redundancy_rack`
  - `cooling_redundancy_room`, `cooling_redundancy_rack`
- **EnEfG:**
  - `enefg_applicable`: boolean, default false. The operator decides it; § 3 No. 24 sets the lower bound at 300 kW of non-redundant connected power.
  - `nonredundant_load_kw`: optional decimal; `public_body`: boolean, default false: owned by a public body or operated for one.
  - `management_system`: `none` (default), `energy` or `environmental`; `management_system_since`: optional date.
  - `management_system_certified_since`: optional date of validation or certification.
  - `erf_exemption`, `management_system_exemption`: optional text, the operator's ground for an exemption (§ 11(3); § 12(4) and (6)). The operator decides what an exemption covers.

`in_scope_eu_2024_1364` is computed: true when the newest `InstalledPower` row is at least 500 kW, empty when there is none.

### InstalledPower

The installed IT power demand from a date on, so that the weighted average of Annex II, point 1(a), can be formed.

- `facility`, `valid_from`: unique together.
- `power_kw`: decimal, 0 or more.
- `metric`: `installed` (default; the nominal power of the network, server and storage equipment in the computer rooms, Art. 2(14)) or `rated` (what the infrastructure can carry, Art. 2(15)). The regulation allows the second only when the first cannot be determined.

### MeterPoint

A measurement point with its device. When a device is replaced, the old point gets an end date and a new point is created. Together with the deletion rules this keeps the record of points and devices that Annex II requires for at least ten years.

- `facility`, `name`: unique together.
- `kind`: see the table.
- `effect`: `add` (default) or `subtract`, for a meter whose quantity must be deducted, for example the offices on a shared supply, or waste heat used to cool the data centre itself.
- `active_from`: date; `active_to`: optional date.
- `measurement_device`: text, make, model and serial number, or the system a value is taken from.
- `source_type`, `source_id`: optional generic relation to a `dcim.PowerFeed`, `dcim.PowerPort`, `dcim.PowerOutlet`, `dcim.CoolingFeed` or `dcim.Device`.
- `source_name`: optional text, for example the point's name in the building management system.
- `last_reading_on`: optional date, not editable: the latest `period_end` of any reading the point has ever had. The plugin sets it when a reading is saved and does not take it back when a reading is deleted.

| `kind` | Measures | Unit | Over time | Across points | Goes to |
| --- | --- | --- | --- | --- | --- |
| `energy` | energy entering the data centre, except from its generators | kWh | sum | sum | 1(d) |
| `energy-generator` | energy from back-up generators, for maintenance runs too | kWh | sum | sum | 1(d), and its separate figure |
| `energy-it` | IT energy | kWh | sum | sum | 1(e) |
| `energy-heat-upgrade` | electricity of equipment used only to upgrade the waste heat | kWh | sum | sum | EnEfG comparison only |
| `renewable-goo` | cancelled guarantees of origin | kWh | sum | sum | 1(p) |
| `renewable-ppa` | power purchase agreements | kWh | sum | sum | 1(q) |
| `renewable-onsite` | on-site generation | kWh | sum | sum | 1(r) |
| `heat-reused` | waste heat used outside the data centre | kWh | sum | sum | 1(j) |
| `water-other` | water that is not potable | m³ | sum | sum | 1(h) |
| `water-potable` | potable water | m³ | sum | sum | 1(h) and 1(i) |
| `battery-grid` | battery capacity offered to the grid | kW | average | sum | 1(g) |
| `heat-temperature` | temperature of the waste heat | °C | average | average | 1(k) |
| `inlet-setpoint` | set point of the IT intake air | °C | average | lowest | 1(l) |
| `bandwidth-in`, `bandwidth-out` | provisioned bandwidth | GB/s | average | sum | 3(a), 3(b) |
| `traffic-in`, `traffic-out` | data traffic | EB | sum | sum | 3(c), 3(d) |

Generator energy and potable water are parts of the totals 1(d) and 1(h), so no quantity is metered under both kinds of such a pair. IT energy and the electricity for upgrading waste heat are part of the energy already counted under `energy`; their points measure that part again. On-site generation that supplies the data centre is energy entering it. It therefore also needs an `energy` point, while its `renewable-onsite` point states how much of it is renewable. For the inlet set point the regulation speaks of an average over the rooms; the FAQ asks for the lowest set point, averaged over the year, and the plugin follows the FAQ.

### MeterReading

- `meter_point`, `period_start`, `period_end`: the first and the last day covered.
- `value`: decimal, in the unit of the kind: a quantity for kinds that are summed, the mean of the period for kinds that are averaged.
- `quality`: `measured` (default), `calculated` or `estimated`.
- `guarantees`: `not-issued`, `cancelled` or `not-cancelled`; required for the three renewable kinds, empty for all others.
- `reason`: text, required for an estimated reading.
- `source_reference`: optional text, for example an invoice or a certificate number.

The form, CSV import and REST API accept an optional `unit` beside `value` and convert it: Wh, kWh, MWh, GWh, MJ and GJ; litres and m³; W, kW and MW; Mbit/s, Gbit/s, GB/s and TB/s; TB, PB and EB. The factors are decimal (1 EB is 1,000,000 TB). The form and the serializer convert before the model is checked, and only the converted value is stored.

### AnnualReport

One per facility and year.

- `facility`, `year`: unique together. Neither can change after the report is created.
- `period_start`, `period_end`: not entered. While the report is in `draft`, the plugin sets them on every save, and when the operation dates of the facility change: 1 January and 31 December, or the start or end of operation if that lies in the year.
- `status`: `draft` (default), `checked`, `submitted` or `accepted`.
- `power_metric`: optional; `installed` or `rated`, the metric used for 1(a), which Annex II asks the operator to indicate. The compute action sets it; it is entered together with an entered 1(a).
- `it_energy_method`: optional; `category-1` (at the UPS output), `pdu`, `category-2` or `other`, the ways Annex II, point 1(e), allows. `it_energy_method_note`: text, required with `other`.
- `water_category`: optional; `1` or `2`, the WUE category used, point 1(h).
- `server_area_share`, `storage_area_share`: optional decimals from 0 to 100, the share of the computer room floor area that 2(a) and 2(b) cover.
- `submitted_on`: optional date; `submission_channel`: optional, `national` or `european`.
- `snapshots`: JSON list, not editable, written by the plugin (see "Status of a report").

### ReportValue

The values of a report. The plugin creates the rows of the table below with the report; they are edited, never added or deleted by hand.

- `report`, `code`: unique together.
- `value`: optional decimal; `text_value`: optional text, for 1(f) and 1(m) only.
- `origin`: `empty` (default), `computed`, `entered` or `omitted`.
- `reason`: optional text.

Only the compute action sets `computed`. When a value is changed in any other way, the plugin sets `origin` to `entered` on save.

| Code | Value | Unit | How it is formed |
| --- | --- | --- | --- |
| 1(a) | PD<sub>IT</sub>, installed IT power demand | kW | average of `InstalledPower`, weighted by days |
| 1(b) | S<sub>DC</sub>, total floor area | m² | entered |
| 1(c) | S<sub>CR</sub>, computer room floor area | m² | entered |
| 1(d) | E<sub>DC</sub>, total energy | kWh | `energy` plus `energy-generator` |
| 1(d)-BG | E<sub>DC-BG</sub>, back-up generators | kWh | `energy-generator` |
| 1(e) | E<sub>IT</sub>, IT energy | kWh | `energy-it` |
| 1(f) | grid functions provided | text | entered; "none" is a valid answer |
| 1(g) | C<sub>BtG</sub>, battery capacity offered to the grid | kW | `battery-grid` |
| 1(h) | W<sub>IN</sub>, total water | m³ | `water-other` plus `water-potable` |
| 1(i) | W<sub>IN-POT</sub>, potable water | m³ | `water-potable` |
| 1(j) | E<sub>REUSE</sub>, waste heat reused | kWh | `heat-reused` |
| 1(k) | T<sub>WH</sub>, average waste heat temperature | °C | `heat-temperature` |
| 1(l) | T<sub>IN</sub>, average intake air set point | °C | `inlet-setpoint` |
| 1(m) | refrigerant types | text | entered, one common or industrial name per line (Regulation (EU) No 517/2014); not checked against a list |
| 1(n) | cooling degree days, base 21 °C | degree-days | entered |
| 1(o) | E<sub>RES-TOT</sub>, total renewable energy | kWh | always 1(p) + 1(q) + 1(r), set when one of them is saved |
| 1(p) | E<sub>RES-GOO</sub> | kWh | `renewable-goo`, cancelled only |
| 1(q) | E<sub>RES-PPA</sub> | kWh | `renewable-ppa`, without `not-cancelled` |
| 1(r) | E<sub>RES-OS</sub> | kWh | `renewable-onsite`, without `not-cancelled` |
| 2(a) | C<sub>SERV</sub>, server capacity | SERT active state performance | entered, state at 31 December |
| 2(b) | C<sub>STOR</sub>, storage capacity | PB | entered, state at 31 December |
| 3(a) | B<sub>IN</sub>, incoming bandwidth | GB/s | `bandwidth-in` |
| 3(b) | B<sub>OUT</sub>, outgoing bandwidth | GB/s | `bandwidth-out` |
| 3(c) | T<sub>IN</sub>, incoming data traffic | EB | `traffic-in` |
| 3(d) | T<sub>OUT</sub>, outgoing data traffic | EB | `traffic-out` |

These are the 24 points of Annex II and the separate generator figure of 1(d), 25 rows in all. The regulation uses the symbol T<sub>IN</sub> twice, so the plugin always shows the code with it. For 1(l) the FAQ asks for "0" from a site that cannot state a supply air set point; the operator enters it by hand.

**Indicators.** The report page, the API and the exports show the four indicators of Annex III. They are calculated from the values and not stored as fields, and an indicator is empty while a value it needs is empty or omitted, or its divisor is 0:

- PUE = E<sub>DC</sub> / E<sub>IT</sub>
- WUE = W<sub>IN</sub> / E<sub>IT</sub>, with E<sub>IT</sub> in MWh, so in m³/MWh
- ERF = E<sub>REUSE</sub> / E<sub>DC</sub>
- REF = E<sub>RES-TOT</sub> / E<sub>DC</sub>

### EfficiencyLimit

The limits of § 11 EnEfG as an editable reference table, because a bill to change them is before the German parliament. The rows are created once, when the plugin is installed; an upgrade never changes them.

- `name`: unique.
- `indicator`: `pue`, `erf` or `ref`.
- `limit`: decimal with three places; an upper limit for PUE, a lower limit for ERF and REF.
- `operation_from`, `operation_to`: optional dates; the limit concerns facilities whose operation started in this range.
- `applies_from`, `applies_to`: optional dates.
- `grace_years`: integer, default 0, counted from the start of operation.
- `source`: text.

| Indicator | Limit | Start of operation | Applies | Grace | Source |
| --- | --- | --- | --- | --- | --- |
| PUE | 1.5 | before 1 July 2026 | 1 July 2027 to 30 June 2030 | 0 | § 11(1) No. 1 |
| PUE | 1.3 | before 1 July 2026 | from 1 July 2030 | 0 | § 11(1) No. 2 |
| PUE | 1.2 | from 1 July 2026 | from the start | 2 | § 11(2) No. 1 |
| ERF | 0.10 | 1 July 2026 to 30 June 2027 | from the start | 2 | § 11(2) No. 2 |
| ERF | 0.15 | 1 July 2027 to 30 June 2028 | from the start | 2 | § 11(2) No. 2, as a planned share |
| ERF | 0.20 | from 1 July 2028 | from the start | 2 | § 11(2) No. 2, as a planned share |
| REF | 0.50 | any | 1 January 2024 to 31 December 2026 | 0 | § 11(5) No. 1 |
| REF | 1.00 | any | from 1 January 2027 | 0 | § 11(5) No. 2 |

### Settings

| Setting | Default | Meaning |
| --- | --- | --- |
| `retention_years` | 10 | how long submitted reports and their readings cannot be deleted; a smaller value than 10 is refused at start-up |
| `enefg_certification_kw` | 1000 | § 12(3): connected power from which the management system must be validated or certified |
| `enefg_certification_public_kw` | 300 | § 12(3): the same for public bodies |

## Rules enforced on save

The rules sit in each model's `clean()`, so the UI form, CSV import and the REST API refuse the same input. Exceptions are named. Values that the plugin sets on save are set in `save()`, and `clean()` applies the same step first.

**Facilities and meter points**

1. A location belongs to the facility's site. `operation_start` is the first day of a month, and `operation_end` is not before it. A certification date needs a management system and its date, and is not before that date.
2. `active_to` is not before `active_from`. A source belongs to the facility's site: directly, through its device, through the power panel of a power feed or through the cooling source of a cooling feed. `subtract` is allowed only for kinds that are summed over time, and not for the renewable kinds.
3. Once a meter point has readings, its facility, kind, effect and measurement device cannot change, and its dates cannot exclude a reading.

**Readings**

4. A reading lies within one calendar year and within the active dates of its point, does not end in the future, and `period_end` is not before `period_start`. Readings of one point never overlap, except for `renewable-goo`, where each reading is a lot of certificates. A value is 0 or more, except for the two temperature kinds. The unit fits the kind.
5. A `renewable-goo` reading has the value `cancelled` or `not-cancelled` in `guarantees`. An estimated reading has a reason.

**Reports**

6. The facility was in operation on at least one day of the report's year. Its operation dates cannot be changed so that this no longer holds for a report.
7. A computed or entered row has a value, for 1(f) and 1(m) a `text_value`; an empty or omitted row has none. An omitted row has a reason. An entered row has a reason if the facility has meter points of the kind the value is formed from, or if it replaces an average of `InstalledPower`. Values are 0 or more, except 1(k) and 1(l). 1(o) cannot be entered or omitted; it stays empty while a part is empty, parts that are omitted count as 0, and it is omitted when all three are.

**Status of a report.** The status moves from `draft` to `checked`, `submitted` and `accepted`, one step at a time. From any of the last three it can be set back to `draft` for a correction. Because values are filled in after the report is created, the following is checked when it moves from `draft` to `checked`:

8. The period is over, and no row is empty. If 1(a) has a value, `power_metric` is set; if 1(e) has a value, `it_energy_method` is set; if 1(h) has one, `water_category`; if 2(a) or 2(b) has one, its floor area share.
9. E<sub>IT</sub> ≤ E<sub>DC</sub>, E<sub>DC-BG</sub> ≤ E<sub>DC</sub>, W<sub>IN-POT</sub> ≤ W<sub>IN</sub> and S<sub>CR</sub> ≤ S<sub>DC</sub>, wherever both values are present.
10. A computed value still equals the result of its readings or `InstalledPower` rows; if they have changed since, the report must be computed again.

With this step the plugin adds a snapshot to `snapshots`: the time, the Annex I data, the period, the metric and category fields, all rows, the indicators, the meter points with their devices, and the comparison with the EnEfG limits. From then on nothing in the report changes except the status, `submitted_on`, `submission_channel`, the description and the comments.

The step to `submitted` needs `submitted_on`, after the end of the period and not in the future, and the channel; both are also written into the newest snapshot. They cannot be entered before that step. A correction goes through `draft`, `checked` and `submitted` again. It adds a second snapshot and gets its own submission date; earlier snapshots are never changed or removed, and `submitted_on` cannot be emptied.

Whether an omission is still permitted is not judged. Art. 3(2) allowed some for the first reporting period, and Art. 3(3) let colocation operators estimate the floor area share that 2(a) and 2(b) cover for the first two; the plugin asks for a reason and leaves the decision to the operator.

**Warnings.** A warning never blocks a save. It is shown on the page of the object and in the read-only REST field `findings`:

- a checked, submitted or accepted report whose computed values no longer equal the result of the readings or `InstalledPower` rows, because one was added, changed or deleted afterwards;
- a REF above 1;
- a report whose 1(a) is below 500 kW;
- a report for 2024 or later without `submitted_on` after 15 May of the following year;
- a source that was deleted or moved to another site in NetBox;
- the EnEfG findings of the next section.

**Deletion.** The keys to a site and to a contact, from a meter point or report to its facility, and from a reading to its meter point use `on_delete=PROTECT`. The key to a location uses `SET_NULL`. The rows of a report are deleted with it, and `InstalledPower` rows with their facility.

Three deletions wait until `retention_years` have passed since the end of a year. A receiver on `pre_delete` refuses them with `AbortRequest`, so that bulk deletion is covered too:

- a report with `submitted_on`, whatever its status: the end of its year;
- a reading in a year for which its facility has such a report: the end of that year. Until then such a reading can be corrected, if need be to 0, but not moved to another year or facility. It can be moved to another meter point of the facility, for example when a meter replacement is recorded late;
- a meter point with `last_reading_on`: the end of the year of that date. A point that never had a reading can be deleted at once.

After that time reports, readings, meter points and at last the facility can be deleted in this order. The plugin deletes nothing by itself.

## Comparison with the EnEfG limits

For a facility with `enefg_applicable`, each report is compared with the rows of `EfficiencyLimit` that fit the start of operation. The results are shown and stored in each snapshot. A breach is never refused: § 11 is a duty to build and operate to the values, and NetBox records the facts on which the operator must act.

The law sets annual averages but does not say how to treat a year in which a limit begins on 1 July. The plugin therefore compares whole report periods only.

The first of these results that fits is shown:

1. `no value`: the indicator is empty.
2. `exemption recorded`: an ERF limit, and `erf_exemption` is filled in.
3. `not yet applicable`: the limit begins, or the grace period ends, after the first day of the period. The figure is shown beside the limit without a judgement.
4. `met` or `not met`: the limit applied on every day of the period.

A limit that ended before the last day of the period is left out; the row that follows it, if there is one, is then `not yet applicable`.

Two figures differ from the indicators of the regulation:

- For a facility in operation from 1 July 2026, the PUE of this comparison leaves out `energy-heat-upgrade`, as § 11(2) requires. The readings of these points in the period are deducted from E<sub>DC</sub>; without such a point the PUE is the same as in the report. If the readings of such a point have a gap in the period, the result is `no value`.
- § 11(5) speaks of electricity, while E<sub>DC</sub> can contain fuels. The REF is therefore an approximation and is labelled so.

The facility page also shows two findings under § 12: no management system since 1 July 2025, and no validation or certification since 1 January 2026 although `nonredundant_load_kw` reaches the threshold of the settings. Both are left out when `management_system_exemption` is filled in. The second is shown as unknown when the load is empty.

## UI, API and integrations

- **Standard views:** list, detail, add, edit, CSV import, bulk edit and bulk delete for every model, with REST and GraphQL. `ReportValue` has no add and delete, and its CSV import only updates existing rows.
- **Site tab:** a "Sustainability" tab on `dcim.Site` pages with the facilities and their latest reports.
- **Facility page:** the reading coverage as a grid of meter points and months, the indicators of the last reports beside the limits, and the open findings.
- **Report page:** all values in the order of the annexes, each with its origin, reason and the meter points it was formed from.
- **Compute action:** a button and a REST action on a report.
  - Input: the report, and `replace_entered`, off by default.
  - It fills every row that is formed from meter points or `InstalledPower`. Entered and omitted rows stay as they are unless `replace_entered` is on.
  - A value is computed only if the facility has a point of its kind, each of these points has readings without a gap for the days it was active in the period, and on every day of the period at least one point with the effect `add` was active. `renewable-goo` is exempt, because certificates are not issued by day; one reading in the period is enough.
  - Kinds that are summed over time: the readings of all points are added, or subtracted according to `effect`. A reading that crosses the first or last day of the period is not divided; the value is not computed.
  - Kinds that are averaged over time: the points active on a day are combined first, as the column "Across points" says, and the value is the mean of these daily figures. A meter that is replaced within the year is therefore not counted twice.
  - 1(d) needs an `energy` point and 1(h) a point of either water kind. A second kind without any point counts as 0 in the total, while its own row, 1(d)-BG or 1(i), stays empty: the operator enters 0 if there is no generator or no potable water.
  - For 1(a), a row must be valid on the first day of the period, and all rows that apply in the period must have the same metric. The value is weighted by days.
  - A row that was computed before and can no longer be formed becomes `empty`. An entered or omitted row for which there is no data stays as it is, also with `replace_entered`.
  - Result: the rows filled, and for each row left empty the reason, with meter points and missing days.
  - It refuses a report that is not in `draft`.
- **Reading import:** the CSV import of `MeterReading` takes `facility`, `meter_point`, `period_start`, `period_end`, `value`, `unit`, `quality`, `guarantees`, `reason` and `source_reference`. Exports of meters and building management systems are brought into this form by the operator.
- **Counter import:** a script for devices that report a running total.
  - Input: a CSV or JSON file with `facility`, `meter_point`, `timestamp`, `energy_kwh` and optional `reset_time`. The columns correspond to the Redfish properties `EnergykWh.Reading` and `EnergykWh.SensorResetTime` of the resources `EnvironmentMetrics` and `PowerDistributionMetrics`.
  - The timestamps are at midnight in the time zone of the site. Two neighbouring rows of a point give one reading: the difference, for the days between them. A pair that spans a year end is refused; a row at the turn of the year avoids it.
  - It refuses a pair with a falling total or a changed `reset_time`, a point whose kind is not in kWh or is one of the renewable kinds, and a reading that rule 4 refuses. It reports each refusal and imports the rest. A switch "dry run" is on by default.
  - Fetching the data from the devices is left to the operator's own collector.
- **Export:** each report as CSV (code, name, unit, value, origin, reason) and as JSON (Annex I, values, indicators, method fields), in the order of the annexes. A report in `draft` is exported with that status; any other comes from the newest snapshot. Earlier snapshots can be chosen on the report page.

The European database takes manual entry, or an XML file that follows an XSD schema. The schema can be downloaded only inside the reporting platform, after signing in (Reporter Guide 3.2.2.2; FAQ, "Reporting with a file"). It was therefore not read, and the plugin writes no XML. The operator enters the exported values by hand or converts the JSON file.

## Design risks

- The Commission adopted a delegated regulation on 21 September 2026 (C(2026) 3472, Council document ST-13444-2026) that sets up a rating scheme and amends 2024/1364. On 25 December 2026, EUR-Lex showed no amendment in force. The text would replace the LAU code with the NUTS 3 code, measure IT energy at PUE category 3 or 2, replace potable water with freshwater and base the WUE on it, add nuclear and low-emission energy, stricter sub-figures for certificates and contracts, a certification entry and a "waste heat reuse ready" entry, and delete the data traffic values of point 3. This design follows the text in force; if the amendment takes effect, the fields change with a release of the plugin.
- The German government bill (Bundesrat document 388/26 of 25 June 2026) would raise the PUE limits for existing data centres to 1.6 and 1.4, extend the grace period from two to four years, move the 100 % renewable share to 2030 and count a data centre only from 500 kW of installed IT power. The table holds the law in force; the operator edits the rows if the bill becomes law. The bill also adds exemptions, which the free text fields can hold.
- EnEfG § 13 and its Annex 3 require a separate yearly publication with partly different values. The plugin does not produce it.
- The plugin does not fetch readings from devices. They come in by hand, by CSV or by the file import. Links to PDU plugins and dashboards are separate products and not part of this design.
- The plugin holds no measurements of its own. A wrong meter boundary gives a wrong report, and the plugin cannot detect it.

## Sources

Read on 21 December 2026:

- Commission Delegated Regulation (EU) 2024/1364, Official Journal text (Spanish-language copy via the BOE).
- Energieeffizienzgesetz (EnEfG), gesetze-im-internet.de.

Read on 25 December 2026:

- Commission Delegated Regulation (EU) 2024/1364, English text, and its corrigendum of 31 October 2024 (eur-lex.europa.eu). The corrected figure is an image and was not compared.
- Directive (EU) 2023/1791, Article 12 (eur-lex.europa.eu).
- EnEfG, §§ 3, 11 to 15 and 20 and Annex 3 (gesetze-im-internet.de).
- Bundesrat document 388/26, the articles on §§ 2 and 11 to 13 EnEfG with the reasons for § 11 (dserver.bundestag.de).
- Council document ST-13444-2026, Articles 1 to 7, and Annex III of its addendum 1 (data.consilium.europa.eu).
- European Commission: FAQ on the European database on data centres, and Reporter Guide 3.1 of July 2025 (energy.ec.europa.eu).
- DMTF Redfish schemas `EnvironmentMetrics` 1.3.0, `PowerDistributionMetrics` 1.3.1 and `Sensor` 1.9.0 (redfish.dmtf.org).
