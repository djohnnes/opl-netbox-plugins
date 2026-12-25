# OPL-02. Network timing: PTP and SyncE (`netbox-timing`)

- Package: `netbox-timing`
- Status: Proposal; nothing is built
- NetBox: 4.7.6

## Problem

A 5G/O-RAN network, a power utility or a broadcaster needs to know which grandmaster each clock follows, through which boundary clocks, with which profile, domain and priorities. It also needs to know whether the chain stays inside its time-error budget. NetBox holds none of this today.

## Standards

- ITU-T G.8275.1 (02/2026): the PTP profile for full timing support. G.8275.2 (02/2026): the profile for partial timing support.
- ITU-T G.8265.1 (11/2022) with Amendment 1 (08/2024): the frequency profile.
- ITU-T G.8273.2 (06/2023) with Amendments 1 and 2, G.8273.3 (10/2020) with Amendment 1, and G.8273.4 (08/2024): the performance of boundary, slave and transparent clocks.
- ITU-T G.8271.1 (11/2022) with Amendments 1 to 3: network limits and the example time-error budget.
- ITU-T G.8272 (07/2025) and G.8272.1 (01/2024): the accuracy of PRTC-A, PRTC-B and ePRTC.
- ITU-T G.781 (01/2026): the SyncE quality levels and their order.
- RFC 9760: the enterprise profile. RFC 8575: the YANG model of IEEE 1588, used for the value ranges of the PTP attributes.
- IEEE 1588-2019, IEEE C37.238-2017, IEEE 802.1AS-2020 and SMPTE ST 2059-2:2021. These texts are sold, and this design does not rest on their clauses. Domains with these profiles can be recorded, but their values are stored without a check against the standard.

Amendment 1 (08/2026) to G.8275.1 and to G.8275.2 is still restricted to ITU members. The values below are those of the editions of 02/2026.

Current ITU texts say timeTransmitter and timeReceiver. This plugin keeps the older field name `master_only` (`timeTransmitterOnly` in G.8275.1) and the role names T-GM, T-BC, T-TSC and T-TC.

## Data model

The plugin has four models. It holds the planned state, not measured values.

`TimingDomain` and `ClockNode` extend `PrimaryModel`; `TimingPort` and `TimingSource` extend `NetBoxModel`. A field is optional and empty by default unless stated otherwise.

### TimingDomain

A set of clocks that work with one profile and one domain number.

- `name`: text, required, unique.
- `tenant`: FK to `tenancy.Tenant`.
- `profile`: required; one of the ten profiles in the table below.
- `domain_number`: integer 0–255, required. Several domains may use the same number, because separate networks do.
- `transport`: required; `ethernet`, `udp-ipv4` or `udp-ipv6`.
- `delay_mechanism`: required; `e2e` (delay request-response) or `p2p` (peer delay).
- `network_limit_ns`, `dynamic_allowance_ns`: positive integers, only for G.8275.1. They are used by the time-error budget and explained there.
- `synce_option`: `option-1` or `option-2`, the G.781 networking option that decides which quality levels exist.

The form offers the default domain number of the chosen profile. The REST API and the CSV import need the value.

| Profile | Domain number | Transport | Delay mechanism | Source |
| --- | --- | --- | --- | --- |
| `g8275-1` | 24–43, default 24 | Ethernet | E2E | G.8275.1 §6.2.1, §A.3.3, §A.5 |
| `g8275-2` | 44–63, default 44 | UDP over IPv6 or IPv4 | E2E | G.8275.2 Table A.1, §A.3.2, §A.5 |
| `g8265-1` | 4–23, default 4 | UDP over IPv4 or IPv6 | E2E | G.8265.1 Table A.1, §6.4, §A.5 |
| `enterprise` (RFC 9760) | not checked | UDP over IPv4 or IPv6 | E2E | RFC 9760 §5, §6 |
| `ieee1588-e2e` (default profile, delay request-response) | not checked | not checked | E2E | RFC 9760 §14, which cites IEEE 1588-2019 Annex I.3 |
| `ieee1588-p2p` (default profile, peer-to-peer) | not checked | not checked | P2P | RFC 9760 §14, which cites IEEE 1588-2019 Annex I.4 |
| `ieee1588-ha` (high accuracy) | not checked | not checked | not checked | text not read |
| `smpte-2059-2` | not checked | not checked | not checked | text not read |
| `ieee-c37-238` | not checked | not checked | not checked | text not read |
| `ieee-802-1as` (gPTP) | not checked | not checked | not checked | text not read |

"Not checked" and "text not read" mean that any value of the field is accepted. Every value the table names is enforced (rule 1).

G.8275.1 also allows PTP over OTN, MTN and FlexE. Such a domain is recorded with transport `ethernet`; the encapsulation of a single link is not recorded. Under G.8265.1 a domain stands for all packet masters and slaves that share the number, because G.8265.1 §6.7.1.1 separates the masters by the network and not by the number. One-way reception, which G.8265.1 and G.8275.2 allow for a slave, is not recorded.

### ClockNode

One PTP clock. A device has at most one clock per domain. A clock is shown as `<device> (<domain>)`.

- `device`: FK to `dcim.Device`, required.
- `domain`: FK to `TimingDomain`, required.
- `status`: `planned` (default), `active` or `decommissioning`.
- `role`: required; the roles depend on the profile:

  | Profile | Roles |
  | --- | --- |
  | G.8275.1 | `t-gm`, `t-bc`, `t-tsc`, `t-tc` (§6.2.3, Table 1) |
  | G.8275.2 | `t-gm`, `t-bc-p`, `t-bc-a`, `t-tsc-p`, `t-tsc-a` (Table 1). Transparent clocks are for further study (§A.3.1). |
  | G.8265.1 | `packet-master`, `packet-slave` (Table 1). Boundary and transparent clocks are prohibited (§A.3.1). |
  | all others | `grandmaster`, `ordinary`, `boundary`, `transparent` |

  In IEEE 1588, grandmaster is a state and not a type of clock. Here `grandmaster` means an ordinary or boundary clock that the plan uses as the start of the chain.
- `slave_only`: boolean, default false; only for the role `ordinary`. The telecom slave roles are slave-only by definition.
- `primary_reference`: the clock's own time reference: `prtc-a`, `prtc-b`, `eprtc`, `gnss` (a receiver without a stated PRTC class) or `other`. Empty means that the clock has none and follows another PTP clock.
- `clock_class`: integer 0–255.
- `clock_accuracy`: integer 0–255, shown in hexadecimal.
- `offset_scaled_log_variance`: integer 0–65535, shown in hexadecimal.
- `priority1`, `priority2`: integers 0–255.
- `local_priority`: integer 1–255.
- `performance_class`: A, B, C or D.
- `holdover_spec`: free text, for example "1.5 µs for 4 h". This is an example, not a standard value.

The six fields from `clock_class` to `local_priority` hold the values planned for normal operation. The clock changes `clock_class` itself in holdover; that is not recorded. Their meaning in G.8275.1 (Table 6) and G.8275.2 (Table 4) is:

| clockClass | Meaning |
| --- | --- |
| 6 | T-GM connected to a PRTC in locked mode |
| 7 | T-GM in holdover, within specification |
| 140, 150, 160 | T-GM in holdover, out of specification, traceable to a category 1, 2 or 3 frequency source |
| 135 | T-BC in holdover, within specification |
| 165 | T-BC in holdover, out of specification |
| 248 | T-GM or T-BC in free run |
| 255 | T-TSC |

Under G.8275.1, G.8275.2 and G.8265.1 the model's `save()` fills these six fields when they are empty and the table gives a value. A field for which it gives none stays empty.

| Role | clockClass | clockAccuracy | offsetScaledLogVariance | priority1 | priority2 | localPriority |
| --- | --- | --- | --- | --- | --- | --- |
| T-GM with PRTC-A | 6 | 0x21 | 0x4E5D | 128 | 128 | 128 |
| T-GM with PRTC-B | 6 | 0x21 | 0x4932 | 128 | 128 | 128 |
| T-GM with ePRTC | 6 | 0x20 | 0x448D | 128 | 128 | 128 |
| T-GM with another reference or none | – | – | – | 128 | 128 | 128 |
| T-BC, T-BC-P, T-BC-A | 248 | 0xFE | 0xFFFF | 128 | 128 | 128 |
| T-TSC, T-TSC-P, T-TSC-A | 255 | 0xFE | 0xFFFF | 128 | 255 | 128 |
| Packet slave | 255 | – | – | – | – | – |
| Packet master, T-TC | – | – | – | – | – | – |

The values come from G.8275.1 §6.3.3 to §6.3.5 and Table A.1, G.8275.2 §6.7.3 to §6.7.7 and Tables 4 and A.1, and G.8265.1 Table A.1. For the other profiles nothing is filled.

### TimingPort

One interface on which a clock speaks PTP, with or without SyncE.

- `clock`: FK to `ClockNode`, required. The ports are deleted with their clock.
- `interface`: FK to `dcim.Interface`, required. Clock and interface are unique together. Clocks of different domains may use the same interface.
- `master_only`: boolean, required, without a default, because the initial value differs by type of clock (G.8275.1 Table A.5). The form offers true for a T-GM, T-BC, T-BC-P, T-BC-A or packet master, and false otherwise. The CSV import refuses a row without a value.
- `local_priority`: integer 1–255, only under G.8275.1 and G.8275.2, where an empty value is filled with 128 on save. It ranks what is received on this port, before the clock compares it (G.8275.1 §6.3.1).
- `ip_address`: FK to `ipam.IPAddress`, only for the two UDP transports. It is the address with which the port sends and receives PTP.
- `multicast_address`: `01-80-C2-00-00-0E` or `01-1B-19-00-00-00`, only under G.8275.1. The profile supports both, chosen per port, and leaves the default to the operator (§6.2.6).
- `log_announce_interval`, `log_sync_interval`, `log_min_delay_req_interval`, `log_min_pdelay_req_interval`: integers −128 to 127, the base-2 logarithms of the message intervals in seconds. The names follow the IEEE 1588 fields `logAnnounceInterval`, `logSyncInterval`, `logMinDelayReqInterval` and `logMinPdelayReqInterval`.
- `delay_asymmetry_ns`: integer; the correction configured on the port. It is positive when the path from the timeTransmitter to the timeReceiver is the longer one, as in `ptp4l`.
- `synce_enabled`: boolean, default false.
- `synce_ql_out`: the quality level the port is planned to send.
- `synce_ql_in_expected`: the lowest quality level the plan accepts on this port.

The quality levels, best first, come from G.781 Tables 6-1 and 6-2:

- **Option 1:** ePRTC, PRTC, ePRC, PRC, SSU-A, SSU-B, eSEC, SEC, DNU.
- **Option 2:** ePRTC, PRTC, ePRC, PRS, STU, ST2, TNC, ST3E, eSEC, ST3, SMC, PROV, DUS.

ST4 is left out, because G.781 §6.4 limits it to 1.5 Mbit/s signals. The operator may give PROV another place in the order, so a comparison with PROV is not judged. Option 3 networks are not covered. The SSM codes are not stored; each follows from the option and the level (G.781 Tables 6-8, 6-10 and 6-11).

### TimingSource

One planned upstream of a clock. The list of a clock's sources, ordered by rank, is its source plan.

- `clock`: FK to `ClockNode`, required; the clock that receives. The sources are deleted with their clock.
- `rank`: integer, 1 or higher, required, unique per clock. The database checks this at the end of the transaction, so that ranks can be exchanged. Rank 1 is the primary source; higher ranks are fallbacks.
- `port`: FK to `TimingPort`, required; the receiving port. The source is deleted with this port.
- `upstream`: FK to `TimingPort`, required; the sending port on the next PTP clock towards the grandmaster. A transparent clock counts as a clock, so it is entered as a hop with a source of its own.
- `link_time_error_ns`: integer, 0 or higher; the constant time error left on this link after the asymmetry correction. Empty means that it is not known.

A clock with a `primary_reference` uses that reference before its PTP sources. The **primary chain** of a clock starts at the clock, follows the rank 1 sources and ends at the first clock that has a `primary_reference` or no rank 1 source.

## Rules enforced on save

The rules sit in each model's `clean()`, so the UI form, CSV import and the REST API refuse the same input. Rows are created in the order domain, clock, port, source. Rule 12 needs rows that are created after the clock, so it is checked when a clock becomes active.

**Domain**

1. Domain number, transport and delay mechanism match the profile table. `profile`, `transport` and `delay_mechanism` cannot change while the domain has clocks. `network_limit_ns` and `dynamic_allowance_ns` are set together, only under G.8275.1, and the allowance is smaller than the limit. `synce_option` cannot change while a port of the domain has a quality level.

**Clocks**

2. The role belongs to the profile. `domain` and `device` cannot change while the clock has ports. A changed role or `slave_only` is refused when the clock's existing ports or sources would break rule 6 or 9, or when another clock's source would break rule 9. Between roles for which rule 6 asks for opposite values of `master_only`, the ports are deleted first and entered again.
3. The PTP attributes match the profile. An empty value is judged after it has been filled as described above. A value that is still empty then passes; rule 12 says which values an active clock needs.

   | Profile and role | Allowed values |
   | --- | --- |
   | G.8275.1 and G.8275.2, all roles except T-TC | `priority1` is 128 |
   | T-GM | `clock_class` 6, 7, 140, 150, 160 or 248 |
   | T-BC under G.8275.1 | `clock_class` 135, 140, 150, 160, 165 or 248 (Table 6 with its Note 3); accuracy 0xFE; variance 0xFFFF |
   | T-BC-P, T-BC-A | `clock_class` 135, 165 or 248 |
   | T-TSC under G.8275.1 | `clock_class` 255; accuracy 0xFE; variance 0xFFFF; `priority2` 255 |
   | T-TSC-P, T-TSC-A | `clock_class` 255, or 248, which Table A.1 gives to a clock with several ports (the number of ports is not checked, because ports are entered later); `priority2` 255 |
   | Packet master | `clock_class` 80–110 |
   | Packet slave | `clock_class` 255 |
   | T-TC, `transparent` | all six fields empty |
   | G.8265.1 | the other five fields empty; the profile does not use them for the selection of a master |
   | all other profiles | `local_priority` empty; the rest is not checked |

4. `performance_class` is empty or one of: A to D for T-BC and T-TSC (G.8273.2), A to C for T-TC (G.8273.3), A or B for T-BC-P, T-BC-A, T-TSC-P and T-TSC-A (G.8273.4). For all other roles it is empty.
5. `primary_reference` may be set on a T-GM, T-BC, T-BC-A, T-TSC-A, packet master, `grandmaster`, `ordinary` or `boundary` clock without `slave_only`. All other clocks have none. A T-BC may have one because G.8275.1 Annex C allows an external time input.

**Ports**

6. The interface belongs to the clock's device or to a member of the same virtual chassis. `master_only` is false for T-TSC, T-TSC-P, T-TSC-A, packet slave, T-TC, `transparent` and slave-only clocks, and true for a T-GM under G.8275.2 and for a packet master. It cannot become true while the port is the receiving port of a source. A T-TSC has one port (G.8275.1 Table A.1).
7. The message intervals match the profile. `log_min_pdelay_req_interval` is set only with delay mechanism P2P, and `log_min_delay_req_interval` only with E2E.

   | Profile | Announce | Sync | Delay request | Source |
   | --- | --- | --- | --- | --- |
   | G.8275.1 | −3 | −4 | −4 | Table A.5; an empty value is filled on save |
   | G.8275.2 | 0 to −3 | 0 to −7 | 0 to −7 | §A.3.4 |
   | G.8265.1 | 4 to −3 | 4 to −7 | 4 to −7 | §6.5, §A.3.4 |
   | RFC 9760 | 0 | 7 to −7 | 7 to −7 | §7 |
   | all others | not checked | not checked | not checked | – |

8. `ip_address` is assigned to an interface of the clock's device or of a member of its virtual chassis, and has the address family of the transport. The two quality levels are set only when `synce_enabled` is true and the domain has a `synce_option`, and they belong to that option.

**Sources**

9. The receiving port belongs to the clock and is not `master_only`. The upstream port belongs to another clock of the same domain. A T-GM, packet master or `grandmaster` has no sources. A T-TSC, T-TSC-P, T-TSC-A, packet slave or slave-only clock is never an upstream.
10. Following rank 1 sources never leads back to the start. This is checked when a rank 1 source is saved, over all rank 1 sources of the domain, also those of clocks with a `primary_reference`; removing a reference later can therefore not create a loop. A clock with a reference that has only a backup source may enter it with rank 2. Fallback sources may point at each other, as they do in a ring.
11. A source's `clock` cannot change. The `clock` and the `interface` of a port cannot change while a source uses the port.

**Active clocks**

12. A clock can be active only when
    - it has a `primary_reference`, or a rank 1 source whose upstream clock is active; a T-GM or packet master needs the reference, and a `grandmaster` needs neither, because it may run free;
    - a T-GM has `clock_class`, `clock_accuracy` and `offset_scaled_log_variance`, and a packet master has `clock_class`.

    The check runs again when an active clock is saved, and when a source is saved that is, or was before the change, the rank 1 source of an active clock. A change that would leave the clock without what this rule asks for is refused. Make primary is judged by its end result, not by its single steps. It follows that the primary chain of every active clock ends at an active clock with its own reference, or at an active `grandmaster`.
13. A clock cannot leave the active status, and an active clock cannot be deleted, while it is the upstream of the rank 1 source of an active clock without a `primary_reference`. The rank 1 source of an active clock without a `primary_reference`, or its receiving port, cannot be deleted. Deletion is refused by a receiver on `pre_delete` that raises `AbortRequest`; it lets a source pass when its own clock is being deleted.

A device, interface, IP address or tenant that the plan uses, a domain with clocks, and a port that is the upstream of another clock's source cannot be deleted. The foreign keys protect them. A clock whose port is such an upstream can therefore be deleted only after those sources.

## Warnings

These conditions are computed when a page or the REST action is read. They are never refused, because they depend on rows entered later, on data changed elsewhere in NetBox, or on a choice the standard leaves to the operator. Only active and planned clocks are judged.

- **Equal grandmasters.** Two clocks with the role T-GM or `grandmaster` in one domain have the same values in the fields that the best-master algorithm compares.
  - G.8275.1 and G.8275.2 compare clockClass, clockAccuracy, offsetScaledLogVariance and priority2, in this order (Figure 2 of G.8275.1, Figure 3 of G.8275.2). Then each clock compares its own local priorities, which are not transmitted. When these are equal too and the class is 127 or less, each clock follows the nearest T-GM. This may be intended, so the message says so.
  - For the other profiles priority1 is compared as well, and the message says only that the plan prefers neither. The algorithm text of IEEE 1588 was not read.
  - A pair with an empty field is not judged. G.8265.1 is left out, because each slave ranks its masters itself; the rank of the source is that priority.
- **Unusual quality values.** The accuracy or variance of a T-GM with a PRTC-A, PRTC-B or ePRTC differs from the recommended value in the table above. G.8275.1 §6.3.5 allows other values.
- **SyncE missing.** Under G.8275.1, `synce_enabled` is false on one of the two ports of a rank 1 source. The parameters of the profile were chosen for a network with physical layer frequency support; PTP alone is for further study (G.8275.1 §1).
- **Hop without PTP.** Under G.8275.1, NetBox's cabling does not connect the receiving interface of a rank 1 source to its upstream interface (`Interface.connected_endpoints`). Something between them is not in the timing plan, although full timing support needs every node. Patch panels are followed by NetBox and do no harm. An interface without a cable path is shown as "not judged".
- **Quality level too low.** On a rank 1 source with SyncE on both ports, the upstream port's `synce_ql_out` is worse than the receiving port's `synce_ql_in_expected`. Empty values and PROV are not judged.
- **Budget exceeded.** See below.
- **Moved in NetBox.** The interface or IP address of a port no longer satisfies rule 6 or 8.

### Time-error budget

The budget is judged for each clock of a G.8275.1 domain whose two limit fields are set. It is based on G.8271.1 Appendix V, formulas V-5 and V-8a, and differs from the appendix in two points. No term is added for the T-GM, which is taken as built into its reference (G.8272), while the example in V-10 adds one for classes A and B. And a judged T-TSC adds its own limit, while the example counts it with the end application. The constant time error of a clock is the sum of

- the accuracy of the reference at the end of its primary chain: 100 ns for PRTC-A, 40 ns for PRTC-B (G.8272) and 30 ns for ePRTC (G.8272.1). A separate T-GM is assumed to add nothing, so for a separate T-GM of class A or B the sum is 50 ns or 20 ns lower than in the appendix;
- the limit of each clock on the chain, the judged clock included and a T-GM excepted: 50 ns for class A, 20 ns for class B and 10 ns for class C, the same for T-BC, T-TSC and T-TC (G.8273.2 Table 7-3, G.8273.3 Table 7-2);
- `link_time_error_ns` of each rank 1 source on the chain.

The sum may be at most `network_limit_ns` minus `dynamic_allowance_ns`. The form offers 1100 and 200. 1100 ns is the network limit at reference point C (G.8271.1 §7.3), and 200 ns is the dynamic error in the example budget of its Table V.1, which leaves 900 ns. G.8271.1 also has limits of 600 ns (Amendment 3, §7.3.2) and 100 ns (§7.5) on the low-pass filtered time error, for more demanding networks; the operator enters those by hand, with an allowance that suits them.

The result is one of:

- **within budget** or **over budget**, with the sum and what remains;
- **not judged**, with the reason: a clock other than a T-GM without a class, a class D clock (its constant time error is for further study in G.8273.2), a reference `gnss` or `other`, or a chain that does not reach a reference.

An unknown link error counts as 0, and the result then says how many links are missing from the sum. The sum adds limits and not measured values, so it is a planning figure for normal operation. Holdover and rearrangements are not part of it.

## UI, API and integrations

- **Standard views:** list, detail, add, edit, CSV import and export, bulk edit and bulk delete for every model, with REST and GraphQL. In CSV files a clock is named by domain name and device name. A port is named by domain, device and interface name. The interface name is searched on the clock's device first and then on the other members of its virtual chassis; a name found on several of those members is refused. A device name that matches several clocks of the domain is refused as well, and the message names the row. A source row has the columns `domain`, `device`, `rank`, `interface`, `upstream_device`, `upstream_interface` and `link_time_error_ns`. Clocks are normally imported as planned and activated afterwards; rule 12 also holds for a clock imported as active.
- **Timing tree:** a page per domain that shows every clock under its rank 1 upstream. Clocks with a reference and clocks without a rank 1 source stand at the top. Colours show within budget, over budget and not judged. The warnings of the domain are listed below. The REST action `GET .../domains/{id}/tree/` returns the same tree, budget results and warnings.
- **REST actions:** the tree is read with GET. Activate, Make primary, the failure question and the drift check use POST on `activate/`, `make-primary/`, `failure/` and `drift/` below the domain or source; the failure question takes `clock` (an ID), the drift check takes the list as the request body. The failure question and the drift check change nothing and need only the view permission.
- **Device tab:** a "Timing" tab on every `dcim.Device` page with its clocks, ports, sources, budget results and warnings.
- **Activate:** a button and REST action on a domain that sets its planned clocks to active, upstream clocks first, in one transaction. If a clock fails rule 12, nothing is changed and the answer lists every clock that fails, with the reason.
- **Make primary:** a button and REST action on a source that moves it to rank 1 and adds one to the rank of every source that had a lower number, in one transaction. It is refused when the result breaks rule 10 or 12. Activate and Make primary need the change permission on every row they change; without it nothing is changed.
- **Failure question:** a page and a REST action on a domain answer "what happens if this clock fails". The input is one active clock of the domain; any other input is refused. The failed clock is never supplied, in any step, so it supplies no other clock. It is not listed in the result.
  1. All active clocks with a `primary_reference`, and all active `grandmaster` clocks, are supplied, except the failed clock.
  2. As long as an active clock that is not yet supplied has a rank 1 source with a supplied upstream clock, it is supplied through that source. Only when no clock can be supplied through rank 1 are the clocks supplied whose best usable source has the lowest rank among all that remain; then this step starts again.
  3. When no further clock can be supplied, each clock on a fallback moves to its lowest-ranked source whose upstream clock is supplied and whose chain of chosen sources does not pass through this clock. The clocks are taken one at a time, ordered by device name and then by clock ID, and each move counts at once for the next clock. Passes are repeated until one pass moves no clock. This ends, because each move lowers a rank.

  The result lists the clocks that keep their rank 1 source (clocks with their own reference and grandmasters are listed here), those that move to a fallback, with its rank, and those that have no supplied source left and go into holdover. An active `grandmaster` without a reference, and the clocks it supplies, are marked as free running. The answer comes from the source plan; it does not simulate the best-master algorithm.
- **Config generation:** the documentation contains one NetBox config template for linuxptp's `ptp4l.conf`, for domains with G.8275.1 and G.8275.2. It is rendered from the device and reads the clock, its ports and its sources. A device with several clocks gets one section of output per clock, to be saved as separate files. The section of a port is headed by its interface name.

  | Plugin field | ptp4l option |
  | --- | --- |
  | `domain_number` | `domainNumber` |
  | `transport` | `network_transport` (`L2`, `UDPv4`, `UDPv6`) |
  | `delay_mechanism` | `delay_mechanism` |
  | profile | `dataset_comparison G.8275.x` |
  | `clock_class`, `clock_accuracy`, `offset_scaled_log_variance` | `clockClass`, `clockAccuracy`, `offsetScaledLogVariance` |
  | `priority1`, `priority2` | `priority1`, `priority2` |
  | `local_priority` of the clock and of the port | `G.8275.defaultDS.localPriority`, `G.8275.portDS.localPriority` |
  | role | `clientOnly 1` for a T-TSC, T-TSC-P or T-TSC-A; `clock_type E2E_TC` for a T-TC |
  | `master_only` | `serverOnly` |
  | the message intervals | `logAnnounceInterval`, `logSyncInterval`, `logMinDelayReqInterval` |
  | `delay_asymmetry_ns` | `delayAsymmetry` |
  | `multicast_address` | `ptp_dst_mac`, written with colons |
  | the `ip_address` of each upstream port, under G.8275.2 | one `unicast_master_table` section per receiving port, with a `table_id`, `logQueryInterval 2` and one line per source of that port in rank order (`UDPv4` or `UDPv6` and the address without its prefix length); the port's section names the table with `unicast_master_table` |

  An empty field is left out, so that the program's own default applies. Under G.8275.2 the template also writes `inhibit_multicast_service 1`, `unicast_listen 1` and `hybrid_e2e 1`, as linuxptp's own example does, and a comment line for each source whose upstream port has no address.
- **Drift check:** a page and a REST action on a domain compare a JSON file with the plan. Nothing is stored. Fetching the data from the devices is left to the operator's own collector, which also translates PTP port identities into device and interface names.

  The file is a list of entries, one per PTP port, with `device`, `interface`, `domain_number` and `state` (`master`, `slave`, `passive` or `other`). An entry with state `slave` also has `parent_device` and `parent_interface`. A file that is not such a list, an entry with a missing or unknown key, or two entries for the same device, interface and domain number are refused, and the message names the entry. Entries with another domain number are ignored and counted.

  A clock follows a source when an entry with state `slave` names the source's receiving interface and, as parent, the interface of its upstream port. Any other parent is not in the plan. With several such entries the lowest matching rank counts. Interfaces are found as in the CSV import.

  The result puts each active clock without a `primary_reference`, except a `grandmaster`, into one of these groups: follows its rank 1 source; follows a fallback, with the rank; follows a parent that is not in its source plan; has entries but no port in state `slave`; has no entries. Transparent clocks have no such state and are left out, and a parent beyond transparent clocks is compared with the first clock that is not transparent when the rank 1 source of each transparent clock is followed. The result also lists entries whose device or interface is not in the plan.

## Design risks

- The clause texts of IEEE 1588, IEEE C37.238, IEEE 802.1AS and SMPTE ST 2059-2 are sold and were not read. Domains with these profiles are therefore checked much less than the ITU-T profiles.
- Amendment 1 (08/2026) to G.8275.1 and G.8275.2 is not public yet. When it is published, the profile tables must be compared with it.
- SyncE is recorded only on ports that also carry PTP, and SyncE is assumed to follow the PTP links. A network that uses SyncE alone is not covered.
- Config templates for routers are left out, because their syntax belongs to each vendor. An operator can write one against the same fields. A template for `ts2phc` is left out as well, because it needs pin and receiver settings that the plan does not hold.

## Sources

Read on 21 December 2026: RFC 9760; vendor documentation (Calnex, Nokia, IP Infusion) for orientation only. No value in this document rests on the vendor documentation.

Read on 25 December 2026, the clauses and tables named in the text:

- ITU-T G.8275.1 (02/2026): clauses 1, 6.2 to 6.4 and Annex A. ITU-T G.8275.2 (02/2026): clauses 6.2 to 6.11 and Annex A in parts.
- ITU-T G.8265.1 (11/2022): clauses 6.2 to 6.7 in parts and Annex A; Amendment 1 (08/2024) for the domain and class ranges.
- ITU-T G.8273.2 (06/2023) with Amendments 1 (08/2024) and 2 (11/2025), and G.8273.3 (10/2020) with Amendment 1 (08/2024): clause 7.1. ITU-T G.8273.4 (08/2024): clauses 7.2 and 8.2.
- ITU-T G.8271.1 (11/2022): clause 7 and Appendix V; Amendments 1 (06/2023), 2 (01/2024) and 3 (05/2025) for the network limits.
- ITU-T G.8272 (07/2025) and G.8272.1 (01/2024): the time accuracy in locked mode.
- ITU-T G.781 (01/2026): clauses 6.4 and 6.5 in parts.
- RFC 9760, sections 5 to 14; RFC 8575, the YANG module.
- The linuxptp manual page of `ptp4l` and its example configurations for G.8275.1 and G.8275.2.
