# OPL-02. Network timing: PTP and SyncE (`netbox-timing`)

- Package: `netbox-timing`
- Status: Proposal; nothing is built
- NetBox: 4.7.6

## Problem

A 5G/O-RAN network, a power utility or a broadcaster needs to know which grandmaster each clock follows, through which boundary clocks, with which profile, domain and priorities. It also needs to know whether the chain stays inside its time-error budget. NetBox holds none of this today.

## Standards

- ITU-T G.8275.1 (full timing support) and G.8275.2 (partial timing support). The current edition of G.8275.2 is 02/2026 with Amendment 1 of 08/2026.
- G.8273.2: boundary and slave clock performance. The base edition is 06/2023, with amendments.
- G.8271.1: network limits. G.8265.1: the frequency profile.
- G.8264, with G.781 for SyncE quality levels.
- IEEE 1588-2019.
- The IETF enterprise profile, now RFC 9760.
- SMPTE ST 2059-2:2021, IEEE C37.238-2017 and IEEE 802.1AS-2020.

The ITU clause texts could not be read; only contents pages were available. Several values below rest on vendor documentation (Calnex, Nokia, IP Infusion), linuxptp configurations and RFC 9760, and are identified as such. Every number must be checked against the current ITU editions before the specification is frozen (open question Q1).

## Data model

**TimingDomain**:

- `name`, `tenant`.
- `profile`, one of:
  - G.8275.1
  - G.8275.2
  - G.8265.1
  - IEEE 1588 default delay request-response
  - IEEE 1588 default peer-to-peer
  - IEEE 1588 high accuracy
  - IETF enterprise (RFC 9760)
  - SMPTE ST 2059-2
  - IEEE C37.238
  - IEEE 802.1AS (gPTP)
- `domain_number`: G.8275.1 uses 24–43 (default 24) and G.8275.2 uses 44–63 (default 44). The ranges come from vendor documentation and the defaults from linuxptp; the clause text has not been read. The ranges of the other profiles have not been established (open question Q2).
- `transport`: fixed by profile.
  - G.8275.1 runs over Ethernet multicast. linuxptp uses 01-80-C2-00-00-0E; whether 01-1B-19-00-00-00 is also allowed is open (open question Q3).
  - G.8275.2 runs over IP unicast.
- `delay_mechanism`: fixed by profile. G.8275.1 and RFC 9760 use E2E; 802.1AS and the power profiles use P2P.
- `network_limit_ns`: the G.8271.1 limit at reference point C is ±1100 ns, which sits inside the ±1500 ns end-to-end figure. It applies with full timing support only.

**ClockNode**: one per device per domain.

- `device`, `domain`.
- `role`, from the ITU-T telecom profile clock types:
  - T-GM
  - T-BC, T-TSC
  - T-BC-P, T-BC-A, T-TSC-P, T-TSC-A (the G.8275.2 assisted and partial types)
  - T-TC
  - For non-telecom profiles: IEEE 1588 ordinary clock, boundary clock or transparent clock, with `slave_only`.

  Whether T-TC is a G.8275.1 node type is open (open question Q4).
- `clock_class`: the G.8275.1 values, taken from vendor documentation (open question Q5):

  | clockClass | Meaning |
  | --- | --- |
  | 6 | T-GM locked to a PRTC |
  | 7 | T-GM in holdover, within specification |
  | 140 | T-GM in holdover, out of specification |
  | 150, 160 | the SSU-A and SSU-B equivalents |
  | 135 | T-BC in holdover, within specification |
  | 165 | T-BC in holdover, out of specification |
  | 248 | default (never locked) |
  | 255 | slave-only |

- `priority1`, `priority2`: 0–255 under IEEE 1588. G.8275.1 fixes priority1 at 128 (the clause text has not been read; open question Q6), so the field is read-only for that profile.
- `local_priority`: default 128 (linuxptp); range 1–255 (open question Q7).
- `performance_class`: G.8273.2 Class A, B, C or D.
- `holdover_spec`: free text, for example "1.5 µs for 4 h". This is an example, not a standard value.
- `primary_reference`: GNSS, PRTC-A, PRTC-B, ePRTC (time clocks per G.8272 and G.8272.1), an upstream PTP port, or none.

**TimingPort**: one per interface carrying PTP or SyncE.

- `clock`, `interface` (on the clock's device).
- `master_only`: per port. Slave-only is a property of the clock.
- The IEEE 1588 log intervals:
  - `logAnnounceInterval`
  - `logSyncInterval`
  - `logMinDelayReqInterval`
  - `logMinPdelayReqInterval` (P2P only)
- `asymmetry_ns`.
- `synce_enabled`, `synce_ql_option` (option 1 or option 2), `synce_ql_out`, `synce_ql_in_expected`.
  - Option 1 levels: PRC, SSU-A, SSU-B, SEC, DNU.
  - Enhanced levels: ePRC, eEEC. PRTC and ePRTC are time clocks (G.8272 and G.8272.1), not SyncE quality levels.
  - The option 2 levels and their SSM codes have not been established (open question Q8).
- `upstream`: FK to another `TimingPort`, holding the planned master port.

**TimingSourcePlan**: an ordered list of fallback upstreams per clock.

Further technical points of the model:

- Clock names follow IEEE usage; fields use the IEEE names (`logAnnounceInterval` and the others; `masterOnly` per port).
- Transport and delay mechanism are fixed per profile.
- The enterprise profile is RFC 9760; the three IEEE 1588 default profiles are listed separately.
- The PTP domain ranges and defaults are vendor-sourced, and G.8275.1's full-support requirement is confirmed in vendor documentation.

## Rules enforced on save

The rules sit in each model's `clean()`, so the UI form, CSV import and the REST API refuse the same input.

1. A domain number lies inside its profile's range (open question Q2). Transport and delay mechanism match the profile.
2. Under G.8275.1, every node on the planned path from the T-GM to a T-TSC is PTP-aware and runs SyncE. G.8275.1 is the profile for full timing support, which needs every hop.
3. Following the upstream links never returns to the start (no timing loop), and every chain ends at a T-GM.
4. Two T-GMs in one domain must not tie on the attributes the profile's best-master algorithm compares. Under G.8275.1 the alternate algorithm uses clockClass, accuracy and localPriority, not priority1. The algorithm details come from vendor documentation (open question Q9).
5. The constant time error of the clocks on a path is summed and compared with the network limit. This is a warning, not a refusal. The G.8273.2 limits per boundary clock are Class A 50 ns, Class B 20 ns, Class C 10 ns. Class D has no constant time error limit, only a filtered 5 ns limit, so a path containing Class D clocks is marked "not judged". Constant error adds along a chain while dynamic error does not, so the sum is a coarse upper bound and is labelled as such.
6. A SyncE port's expected incoming quality level is not worse than what its upstream sends.

## UI, API and integrations

- **Timing tree:** a page per domain showing the tree from the grandmaster, coloured by remaining budget.
- **Device tab:** a "Timing" tab on every device.
- **Failure question:** "which clocks fall back to holdover if GM-1 fails", answered from the source plans.
- **Config generation:** templates for linuxptp (`ptp4l.conf`, `ts2phc`) and router PTP settings.
- **Drift check:** a script comparing the configured master per port with exported device state.

## First version and later

**First version:** TimingDomain, ClockNode, TimingPort; rules 1–4; the tree view.
**Later:** budget (rule 5), SyncE (rule 6), source plans, drift check.

## Design risks

The main open point is that the ITU-T clause texts have not been read: several values rest on vendor documentation (Calnex, Nokia, IP Infusion), linuxptp configurations and RFC 9760, and every number must be checked against the current ITU editions before the specification is frozen (open question Q1). For this reason timing comes fourth of the five network and datacenter plugins in the suggested build order.

## Sources

Read on 21 December 2026:

- ITU-T G.8275.1, G.8275.2, G.8273.2, G.8271.1, G.8265.1, G.8264, G.781, G.8272, G.8272.1 (contents pages only; clause texts not read, open question Q1).
- IEEE 1588-2019, IEEE C37.238-2017, IEEE 802.1AS-2020; SMPTE ST 2059-2:2021; RFC 9760.
- Vendor documentation (Calnex, Nokia, IP Infusion) and linuxptp configurations, for the values identified as vendor-sourced.

## Open questions

Q1. Do the numbers in this document match the current ITU-T editions (G.8275.1, G.8275.2, G.8273.2, G.8271.1 and the others listed in Sources)? Reading the clause texts of the current editions would settle it, and must be done before the specification is frozen.

Q2. What are the domain number ranges and defaults of G.8275.1 (24–43, default 24) and G.8275.2 (44–63, default 44) in the clause text, and what are the ranges of the non-telecom profiles (IEEE 1588 defaults, high accuracy, RFC 9760, SMPTE ST 2059-2, IEEE C37.238, IEEE 802.1AS)? The profile documents settle it; rule 1 depends on it.

Q3. Is 01-1B-19-00-00-00 allowed as a G.8275.1 transport address in addition to 01-80-C2-00-00-0E? The clause text of G.8275.1 would settle it.

Q4. Is T-TC a G.8275.1 node type? The clause text of G.8275.1 would settle it; the `role` choices depend on it.

Q5. Are the clockClass values in the table (6, 7, 140, 150, 160, 135, 165, 248, 255) and their meanings those of the G.8275.1 clause text? They come from vendor documentation; the ITU text would settle it.

Q6. Does G.8275.1 fix priority1 at 128? The clause text would settle it; the read-only state of `priority1` for that profile depends on it.

Q7. What is the range of `local_priority`? The default 128 comes from linuxptp and the range 1–255 is unconfirmed; the G.8275.1 clause text would settle it.

Q8. What are the SyncE option 2 quality levels and their SSM codes? The SyncE clause texts (G.781, G.8264) would settle it; `synce_ql_option` and rule 6 depend on it.

Q9. What are the details of the best-master algorithm under each profile, in particular the alternate algorithm of G.8275.1 that rule 4 relies on? The clause texts would settle it.
