# OPL-03. Fibre to the home and PON networks (`netbox-pon`)

- Package: `netbox-pon`
- Status: Proposal; nothing is built
- NetBox: 4.7.6

## Problem

An FTTH operator must know, for every customer line, which OLT port and splitter chain serve it. It must also know how many subscribers share that port, and whether the optical loss stays inside the class, including when GPON and XGS-PON (or later 50G-PON) share one fibre plant.

## Standards

- **GPON:** ITU-T G.984.x. G.984.5 covers enhancement bands.
- **XG-PON:** G.987.x.
- **XGS-PON:** G.9807.1.
- **50G-PON:** G.9804.x.
- **Coexistence:** G.9805, the coexistence element.
- **Optical components:** G.671.
- **Fibre:** G.652.
- **ONU management:** G.988 (OMCI).

25GS-PON is a multi-source agreement (MSA) specification. It is not an ITU-T Recommendation, and its optics are based on IEEE 802.3ca. The standards use "ONU", so the model uses ONU, with "ONT" as a display alias.

Not read:

- the amendments to G.9804.x and the 2025 amendment to G.9807.1 (open question Q1);
- the 25GS-PON MSA text (open question Q2);
- the 2025 edition of G.987.3 (open question Q3).

## Data model

**PONTechnology**: a reference table shipped with the plugin.

- `name`, `standard_body` (ITU-T, IEEE or MSA), `standard_reference`.
- Wavelength **bands**, not points: `down_min_nm`, `down_max_nm`, `up_min_nm`, `up_max_nm`, `nominal_down_nm`, `nominal_up_nm`.

  | Technology | Downstream | Upstream | Source |
  | --- | --- | --- | --- |
  | GPON | 1480–1500 nm | 1260–1360 nm | ITU-T; 1290–1330 nm is a reduced option of G.984.5 |
  | XG-PON / XGS-PON basic set | 1575–1580 nm | 1260–1280 nm | ITU-T; nominal 1577/1270; an optional set reuses the GPON wavelengths |
  | 50G-PON | 1340–1344 nm | two options: 1260–1280 nm and 1290–1310 nm | ITU-T |
  | 25GS-PON | 1358 nm | 1270, 1300 or 1320 nm | from IEEE 802.3ca; the MSA text has not been read (open question Q2) |

- `line_rate_down`, `line_rate_up`.
- `max_onu_id`: the transmission-layer ceiling.

  | Technology | ONU-ID range |
  | --- | --- |
  | GPON | 0–253 |
  | XG-PON | 0–1022 (2014 edition of G.987.3; 2025 edition not read, open question Q3) |
  | XGS-PON | 0–1020 |
  | 50G-PON | 0–1019 |

- `max_logical_split`: GPON 1:128; XG-PON, XGS-PON and 50G-PON 1:256. 1:64 is the minimum physical requirement.
- `max_fibre_distance_km`, `max_differential_distance_km`: GPON 20/20, XGS-PON 20 or 40, 50G-PON 60 with differential up to 40.
- `optical_classes`: each class has a **minimum and a maximum** loss.

  | Technology | Class | Loss range |
  | --- | --- | --- |
  | GPON | B+ | 13–28 dB |
  | GPON | C+ | 17–32 dB (informative appendix of G.984.2) |
  | XGS-PON | N1 | 14–29 dB |
  | XGS-PON | N2 | 16–31 dB |
  | XGS-PON | E1 | 18–33 dB |
  | XGS-PON | E2 | 20–35 dB |
  | 50G-PON | N1, N2, E1, E2, C+ | maxima 29, 31, 33, 35 and 32 dB |

  For 50G-PON, the optical parameters of N2, E1 and E2 were still "for further study" in the 2021 base text; later amendments have not been read (open question Q4).

**PONPort**: a port on an OLT.

- `interface`: FK to `dcim.Interface`, on a device whose role is OLT.
- `technology`, `optical_class`, `tx_power_dbm`, `rx_sensitivity_dbm`.
- `max_onus`: the operator's limit, at most the technology's ONU-ID ceiling.
- `coexistence_group`: optional.

**CoexistenceElement**: a WDM1r or G.9805 CEx on the plant.

- `location`, `insertion_loss_db`.
- `ports`: the PON ports it combines.

Its insertion loss is deducted from each combined system's budget.

**Splitter**:

- `ratio`: 1:2 to 1:128.
- `insertion_loss_db`, defaulting to the **G.671 maximum** for the ratio: 1:2 3.9 dB, 1:4 7.4 dB, 1:8 10.6 dB, 1:16 14.1 dB, 1:32 17.5 dB, 1:64 20.9 dB. G.671 has no 1:128 row, so that default must be entered from the component's datasheet. Operators may enter the measured or datasheet value instead.
- `stage`, `location` (`dcim.Site`, `dcim.Location` or `dcim.Rack`).
- `device`: optional, so the splitter can be a NetBox device with front and rear ports and keep core cable tracing.

**ODNSegment**:

- `upstream`, `downstream`.
- `cable`: optional FK to `dcim.Cable`.
- `length_km`, `connectors`, `splices`, `extra_loss_db`.

Fibre attenuation is per wavelength region, from plugin settings. Defaults are the G.652 typical link values of 0.5, 0.35 and 0.275 dB/km by region. The G.652.D maxima are 0.40 dB/km over 1310–1625 nm and 0.30 dB/km at 1530–1565 nm; 1577 nm lies outside the 1530–1565 range, so the region table must cover it. The mapping of regions to values has not been checked against the G.652 table (open question Q5). Connectors default to 0.5 dB, the G.671 maximum. Splices default to 0.1 dB as a typical value; the standard's worst case is 0.3 dB, and 0.5 dB for passive-alignment and mechanical splices.

**ONU**:

- `serial_number`: 4-byte ASCII vendor ID plus 4-byte vendor serial (G.984.3, G.9804.2, G.988 ONU-G).
- `device`, `pon_port`.
- `onu_id`: assigned by the OLT, unique per PON port only.
- `service_profile`, `customer_location`, `tenant`, `status`.

Further technical points of the model:

- Classes do not limit the split; the loss budget does. The logical maximum is 1:128 for GPON and 1:256 for the others.
- Every class has a minimum and a maximum loss.
- The GPON B+ and C+ maxima, the XGS-PON N1, N2 and E1 maxima and the ONU serial format are confirmed in the cited Recommendations.

## Rules enforced on save

The rules sit in each model's `clean()`, so the UI form, CSV import and the REST API refuse the same input.

1. The tree from a PON port to each ONU has no cycle, and every ONU is reachable from exactly one PON port.
2. The total loss to each ONU lies **between the class minimum and maximum**. This is the sum of splitters, segments and any coexistence element. Above the maximum, a planned line is refused and an existing line is warned. Below the minimum, the line is warned, since an attenuator is needed. The per-region fibre attenuation values depend on open question Q5.
3. The ONU count on a port does not exceed `max_onus`. The ONU-ID is unique per port and within the technology's range.
4. The product of split ratios on a path does not exceed the technology's maximum logical split. The loss budget, not the class, limits the physical split, and rule 2 checks that.
5. Fibre distance and differential distance stay within the technology's limits.
6. Coexistence: wavelength bands of different technologies on one optical distribution network (ODN) may not overlap, unless a coexistence element separates them. XG-PON and XGS-PON share wavelengths by design and cannot coexist on one ODN without separation. The exact coexistence cases must be taken from G.9805 (open question Q6).

## UI, API and integrations

- **Tree view:** a tree per port with the loss at every node.
- **Capacity report:** ports used and free, ONUs per port, split ratios.
- **Planning action:** "nearest splitter with a free output and enough margin".
- **Import and export:** ONU inventory import (CSV or JSON in the plugin's own format), and an export for field crews.

## First version and later

**First version:** technologies, ports, splitters, segments, ONUs; rules 1–3; the tree with loss figures.
**Later:** coexistence elements and rule 6, distance (rule 5), planning, capacity report.

## Design risks

The open points are the documents not read (the amendments to G.9804.x, the 2025 amendment to G.9807.1, the 25GS-PON MSA text, the 2025 edition of G.987.3; open questions Q1, Q2 and Q3) and the exact coexistence cases of G.9805, which rule 6 depends on (open question Q6).

## Sources

Read on 21 December 2026, as free downloads:

- ITU-T G.984.x (including G.984.2, G.984.3, G.984.5), G.987.x, G.9807.1, G.9804.x (including G.9804.2), G.9805, G.671, G.652 and G.988.
- IEEE 802.3ca, as the basis of the 25GS-PON optics.

Not read: the amendments to G.9804.x, the 2025 amendment to G.9807.1, the 25GS-PON MSA text, the 2025 edition of G.987.3 (open questions Q1, Q2 and Q3).

## Open questions

Q1. Do the amendments to G.9804.x and the 2025 amendment to G.9807.1 change any value used here (wavelength bands, ONU-ID ceilings, classes, distances)? Reading those amendments would settle it.

Q2. What does the 25GS-PON MSA text give for downstream and upstream wavelengths (1358 nm; 1270, 1300 or 1320 nm are taken from IEEE 802.3ca)? Reading the MSA text would settle it; the 25GS-PON row of the reference table depends on it.

Q3. What is the XG-PON ONU-ID range in the 2025 edition of G.987.3? The table shows 0–1022 from the 2014 edition; reading the 2025 edition would settle it.

Q4. What are the optical parameters and loss limits of the 50G-PON classes N2, E1 and E2 in the amendments to G.9804.x? They were "for further study" in the 2021 base text; reading the later amendments would settle it.

Q5. Which fibre attenuation value applies to which wavelength region (including 1577 nm, which lies outside 1530–1565 nm)? Comparing the plugin's region table with the G.652 table would settle it; the loss total of rule 2 depends on it.

Q6. Which technology combinations does G.9805 allow on one ODN with and without a coexistence element, in particular for XG-PON and XGS-PON? Reading G.9805 would settle it; rule 6 depends on it.
