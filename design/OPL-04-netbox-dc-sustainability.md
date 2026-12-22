# OPL-04. Datacenter energy and water reporting (`netbox-dc-sustainability`)

- **Package:** `netbox-dc-sustainability`
- **Status:** Proposal; nothing is built.
- **NetBox:** 4.7.6.

## Problem

Commission Delegated Regulation (EU) 2024/1364 requires each data centre with installed IT power of at least 500 kW to report the information of its Annexes I and II for the previous calendar year. The first report was due 15 Sep 2024; reports are due on 15 May from 2025, every year. Reports go to the European database, through a national reporting system where the Member State has set one up (Art. 3(1)). The parent obligation is Article 12 of Directive (EU) 2023/1791 (the Energy Efficiency Directive). Germany's Energieeffizienzgesetz (EnEfG) adds binding limits.

## Standards

- **Commission Delegated Regulation (EU) 2024/1364**: Annexes I and II (the reported fields), Annex III (the indicator formulas), Art. 2(14) (installed IT power), Art. 3 (reporting channel and first-period omissions).
- **Directive (EU) 2023/1791** (Energy Efficiency Directive), Article 12: the parent obligation.
- **Energieeffizienzgesetz (EnEfG)**, §§ 11 and 12: German limits and the management-system duty.
- **ISO/IEC 30134 and EN 50600-4-x**: referred to by the regulation's measurement rules; paywalled and not read (open question Q2).

The regulation was read in the Official Journal text (Spanish language copy via the BOE), because EUR-Lex returned an empty page when fetched. The EnEfG was read on gesetze-im-internet.de. The ISO/IEC 30134 and EN 50600-4-x standards are paywalled and were not read (open question Q2); the formulas below are those of Annex III of the regulation itself. The corrigendum of 31 Oct 2024 concerns only Annex II 1(k), Figure 3, and was not read (open question Q3).

## Data model

**ReportingFacility**: one per physically separate data centre, and one per data centre inside a campus (recitals 6 and 7). A NetBox site with two data centres has two facilities.

- `site`: FK to `dcim.Site`; `location`: optional FK to `dcim.Location`.
- **Annex I, the reporting data centre:**
  - `name`
  - `owner_contact` and `operator_contact`, each FK to `tenancy.Contact` (the Annex I owner and operator; not named `owner`, because `PrimaryModel` already has a field of that name)
  - `lau_code`: Eurostat local administrative unit
  - `dc_type`: enterprise, colocation or co-hosting, combined with single structure or group of structures
  - `operation_start`: year and month
- **Annex I, operation:**
  - `power_redundancy`: level (high-voltage, low-voltage or rack) and scheme (N+1, 2N and so on)
  - `cooling_redundancy`: level (room or rack) and scheme
- `installed_it_power_kw`: Art. 2(14) defines this as the nominal power of network, server and storage equipment in the computer room floor area. Where it changed during the year, the weighted average is used (Annex II 1(a)).
- `in_scope_eu_2024_1364`: computed, true at 500 kW or more.
- **EnEfG:**
  - `enefg_applicable`, `enefg_new_facility`: true for operation from 1 Jul 2026
  - `nonredundant_load_kw`, `public_body`: for § 12

**MeterPoint**:

- `facility`, `scope` (the facility, or a `dcim.Location`).
- `kind`:
  - total energy (EDC) and backup-generator energy (EDC-BG)
  - IT energy (EIT, PUE category 1 at the UPS output; category 2 or another point where there is no UPS)
  - renewable energy from guarantees of origin (ERES-GOO), from PPAs (ERES-PPA), produced on site (ERES-OS)
  - reused heat (EREUSE, outside the boundary, net of heat used to cool the site)
  - total water (WIN) and potable water (WIN-POT)
  - incoming and outgoing bandwidth and traffic
- `unit`: stored as reported, kWh for energy and m³ for water. Other units are converted on input.
- `source`: manual, or a link to a `dcim.PowerFeed`, `dcim.CoolingFeed`, a PDU, or a building-management point by name.
- `measurement_device`: Annex II requires a record of measurement points and devices, kept for at least ten years.

**MeterReading**: summed quantities, monthly or daily totals.

- `meter`, `period_start`, `period_end`, `value`.
- `quality`: measured, estimated or calculated.
- `source_reference`.

Readings are kept at least ten years.

**AnnualReport**: one per facility and year. The 24 Annex II fields are stored as entered or computed values, each tied to its source.

| Annex II | Field | Unit | How it is formed |
| --- | --- | --- | --- |
| 1(a) | PDIT installed IT power demand | kW | weighted average |
| 1(b) | SDC total floor area | m² | entered |
| 1(c) | SCR computer room floor area | m² | entered |
| 1(d) | EDC total energy, with EDC-BG backup generation | kWh | sum of readings |
| 1(e) | EIT IT energy | kWh | sum |
| 1(f) | grid functions provided | text | entered |
| 1(g) | CBtG average battery capacity offered to the grid | kW | average |
| 1(h) | WIN total water | m³ | sum, with the WUE category used |
| 1(i) | WIN-POT potable water | m³ | sum |
| 1(j) | EREUSE reused heat | kWh | sum |
| 1(k) | TWH average waste-heat temperature | °C | yearly average |
| 1(l) | TIN average IT inlet set-point | °C | average over rooms and the year |
| 1(m) | refrigerant types | list of names (Regulation 517/2014) | entered |
| 1(n) | cooling degree days, base 21 °C | degree-days | entered |
| 1(o) | ERES-TOT total renewable energy | kWh | ERES-GOO + ERES-PPA + ERES-OS |
| 1(p) | ERES-GOO | kWh | sum; counts only if owned and cancelled |
| 1(q) | ERES-PPA | kWh | sum; counts only if owned and cancelled |
| 1(r) | ERES-OS | kWh | sum; counts only if owned and cancelled |
| 2(a) | CSERV server capacity (SERT active-state performance) | SERT score | state at 31 Dec, with the floor-area share covered |
| 2(b) | CSTOR storage capacity | petabytes | state at 31 Dec, with the floor-area share covered |
| 3(a) | BIN incoming bandwidth | gigabytes per second | yearly average |
| 3(b) | BOUT outgoing bandwidth | gigabytes per second | yearly average |
| 3(c) | incoming data traffic | exabytes | yearly sum (the regulation reuses the symbol TIN here) |
| 3(d) | TOUT outgoing data traffic | exabytes | yearly sum |

The report also holds `status` (draft, checked, submitted, accepted), `submitted_on`, `submission_channel` (national system or European database), and an `omitted` record with reasons. Art. 3(2) and 3(3) allowed some fields to be left out with reasons, or estimated, in the first reference periods.

The upload format of the European database was not found (open question Q6). Export is to CSV and JSON in the Annex order until it is.

**DerivedIndicator**, from the regulation's own Annex III formulas:

- PUE = EDC / EIT;
- WUE = WIN / EIT, with EIT in MWh, so m³/MWh (numerically equal to litres per kWh);
- ERF = EREUSE / EDC;
- REF = ERES-TOT / EDC.

The regulation's measurement rules refer to EN 50600-4-2, -3, -6 and -9, which have not been read (open question Q2).

**EnEfGTracker**, values held in a table because a government bill would change them. The content of that bill is reported by a law firm and has not been confirmed as law (open question Q1):

- **PUE** (§ 11(1)): facilities in operation before 1 Jul 2026 reach 1.5 from 1 Jul 2027 and 1.3 from 1 Jul 2030, as an annual average. New facilities from 1 Jul 2026 reach 1.2, within two years of operation (§ 11(2)).
- **Energy reuse factor** (§ 11(2) No. 2), measured per DIN EN 50600-4-6 (Nov 2020), for new facilities: at least 10 % from 1 Jul 2026, 15 % from 1 Jul 2027, 20 % from 1 Jul 2028.
- **Renewable electricity** (§ 11(5)): 50 % from 2024, 100 % from 1 Jan 2027.
- **Management system** (§ 12): an energy or environmental management system by 1 Jul 2025. From 1 Jan 2026, validation or certification applies at 1 MW non-redundant load, or 300 kW for public bodies.

## Rules enforced on save

1. A report covers one calendar year; a facility operating less than a year reports the part-year. Summed fields are covered by readings over the whole period, without gap or overlap.
2. EIT ≤ EDC, so PUE ≥ 1.
3. A report cannot be marked submitted while a field is empty without a recorded reason, or while an estimated reading has no reason.
4. For EnEfG facilities, PUE, ERF and the renewable share are compared with the limits for the year, including the two-year period for new facilities. A breach is stored and shown, not refused. **The reason:** NetBox records the facts, and a breach of § 11 is a breach of a substantive duty to build and operate to the values, which the operator must act on. It is not only a reporting matter.

## UI, API and integrations

- **Facility page:** reading coverage per meter and month, the current indicators beside the EnEfG limits, and the report in Annex order.
- **Import:** CSV imports of meter and building-management exports; `netbox-pdu-plugin` data where installed; Redfish power readings as an optional collector (the Redfish fields have not been read; open question Q5).
- **Dashboards:** Grafana through NetBox Labs' data source.

## First version and later

**First version:** facilities with the Annex I fields, meters, readings, the annual report with all 24 fields, Annex III indicators, rules 1–3.
**Later:** the EnEfG tracker and rule 4, collectors, and the European database format once known.

## Design risks

- The draft regulation of 21 Sep 2026 on a Union rating scheme (Council document ST-13444-2026) amends 2024/1364 and may add fields. The document has not been read (open question Q4).
- The upload format of the European database was not found; export is to CSV and JSON in the Annex order until it is (open question Q6).
- The EnEfG limits are held in a table because a government bill would change them; the bill's content is reported only by a law firm (open question Q1).

## Sources

Read on 21 December 2026:

- Commission Delegated Regulation (EU) 2024/1364, Official Journal text (Spanish-language copy via the BOE; EUR-Lex returned an empty page).
- Energieeffizienzgesetz (EnEfG), gesetze-im-internet.de.

Not read: ISO/IEC 30134 and EN 50600-4-x (Q2), the corrigendum of 31 Oct 2024 (Q3), Council document ST-13444-2026 (Q4).

## Open questions

Q1. What does the German government bill that would amend the EnEfG limits actually contain? It is known only from a law firm's report, so the `EnEfGTracker` values and rule 4 rest on the current text of §§ 11 and 12. Reading the bill or the amended law settles it.

Q2. What do EN 50600-4-2, -3, -6 and -9 (and ISO/IEC 30134, to which the regulation's measurement rules also refer) require for the measurement points, categories and boundaries of the meter kinds? They are paywalled and have not been read. Reading them settles whether the `MeterPoint` kinds and the Annex III indicator definitions need further fields.

Q3. What does the corrigendum of 31 Oct 2024 to Annex II 1(k), Figure 3, change? It concerns the waste-heat temperature field `TWH`. Reading the corrigendum settles whether that field's definition or unit changes.

Q4. Does Council document ST-13444-2026 (the draft regulation of 21 Sep 2026 on a Union rating scheme, which amends 2024/1364) add fields to the annual report? Reading the document settles whether the `AnnualReport` field set must grow.

Q5. Which Redfish power fields can the optional collector read? They have not been read. Reading the Redfish schema and a sample device response settles which readings can be collected and mapped to `MeterPoint` kinds.

Q6. What is the upload format of the European database? It was not found. Until it is known, export is to CSV and JSON in the Annex order. A published format specification from the Commission settles it.
