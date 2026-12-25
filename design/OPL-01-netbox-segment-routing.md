# OPL-01. Segment Routing and SRv6 plan (`netbox-segment-routing`)

- Package: `netbox-segment-routing`
- Status: Proposal; nothing is built
- NetBox: 4.7.6

## Problem

An operator moving to SRv6 needs a plan that hands out address blocks, locators and SIDs without collisions. The plan must also record which SID does what on which router. Today this lives in spreadsheets or as plain prefixes in IPAM. IPAM cannot tell a locator from an ordinary prefix, and it cannot reject a SID function used twice on one locator.

## Standards

- RFC 8402: Segment Routing architecture.
- RFC 8986: SRv6 network programming. It defines the SID structure and the endpoint behaviours.
- RFC 9800: compressed SRv6 segment lists, June 2025.
- RFC 9350: IGP Flexible Algorithm.
- RFC 9352: IS-IS extensions for SRv6. It ties a locator to a topology and an algorithm and defines the anycast property.
- RFC 8660: SR over MPLS.
- RFC 9256: the SR Policy architecture.

The IETF SRv6 YANG work is still a draft. `draft-ietf-spring-srv6-yang` expired and was replaced by `draft-ietf-spring-srv6-yang-base`, revision -03 of 18 Dec 2026, which is active.

## Data model

The plugin has twelve models. One network topology is covered; RFC 9352 also allows locators per topology, which this design leaves out.

### SRv6 plan

**SRDomain**: the administrative domain that owns the address block and the numbering.

- `name`, `slug`, `tenant`.
- `block`: FK to `ipam.Prefix`, the SRv6 locator block. It is an IPv6 prefix whose length equals `block_length`, and the block of at most one domain. It is empty for a domain that uses SR-MPLS only; such a domain has no lengths and no compression, and takes no locators.
- `block_length`, `node_length`, `function_length`, `argument_length`: integers. RFC 8986 §3.1 sets the SID structure as locator (block plus node), function and argument, with a sum of at most 128. With compression the argument length is computed, not entered.
- `compression`: `none`, `next-csid` or `replace-csid`. The last two are the RFC 9800 flavours; RFC 9800 §9.1 advises against mixing them in one routing domain or block, so a domain uses one.
- `csid_length`: 16 or 32, required with compression and empty without it.
- `vendor_format_label`: optional free text for a vendor's name of the format, for example Cisco's "f3216". This is a vendor term, not an RFC term.
- `dynamic_function_range_start`, `dynamic_function_range_end`: optional integers, set together, the start not above the end. This is local policy: RFC 8986 reserves no range for dynamic allocation.

**Locator**: a prefix from which a router's SIDs are taken. A router may have several, for example one per algorithm and an anycast one.

- `domain`, `device` (FK to `dcim.Device`), `prefix` (FK to `ipam.Prefix`).
- `algorithm`: integer. 0 is SPF, 1 is Strict SPF, 128–255 is a flexible algorithm (RFC 9350). A locator has exactly one algorithm, and every SID under it uses that algorithm (RFC 9352 §7.2 and §8).
- `flex_algo`: FK to `FlexAlgoDefinition`, set for algorithms 128–255 and empty for 0 and 1.
- `status`: planned, active or decommissioning.
- `anycast`: boolean. Several routers may advertise the same anycast locator, and all of them must have exactly the same SIDs under it (RFC 9352 §6).

**SID**: an SRv6 endpoint behaviour on a locator.

- `locator`.
- `function_value`: integer. Only an End SID in a domain with 16-bit CSIDs may leave it empty; the SID is then the locator itself. Local CSIDs are recorded in the combined form, node plus function.
- `behavior`: one of
  - End, End.X, End.T
  - End.DX2, End.DX2V, End.DT2U, End.DT2M, End.DX4, End.DX6
  - End.DT4, End.DT6, End.DT46
  - End.B6.Encaps, End.B6.Encaps.Red, End.BM
  - End.LBS, End.XLBS (RFC 9800 §7)
- `flavours`: a set of PSP, USP and USD (RFC 8986 §4.16). The NEXT-CSID or REPLACE-CSID flavour is not entered; it follows from the domain and the behaviour. RFC 9800 §4 does not define the NEXT-CSID flavour for the End.DX and End.DT behaviours, so in a NEXT-CSID domain those SIDs carry none.
- `interface`: FK to `dcim.Interface`.
- `next_hop`: FK to `ipam.IPAddress`.
- `vrf`: FK to `ipam.VRF`; empty means the global table.
- `l2vpn`: FK to `vpn.L2VPN`, standing for the layer 2 table.
- `policy`: FK to `SRPolicy`.
- `encap_source`: FK to `ipam.IPAddress`, the source address of the outer header.
- `target_block`: FK to `ipam.Prefix`, the block an End.LBS or End.XLBS SID changes to.
- `allocation`: static or dynamic.
- `address`: computed, the full IPv6 SID: locator, function and a zero argument; the remaining bits are zero (RFC 8986 §3.1).
- `display_label`: computed vendor label such as uN, uA or uDT, shown only for a domain with NEXT-CSID. These names come from vendor documentation and do not appear in RFC 8986 or RFC 9800.

The headend behaviours (H.Encaps and its variants, RFC 8986 §5) are not SIDs on a locator and are not recorded. The argument of End.DT2M is local to the router (RFC 8986 §4.12) and is not recorded either.

### Flexible algorithms

**Affinity**: `domain`, `name`, `bit_position` (0 or higher). Name and bit position are each unique per domain.

**FlexAlgoDefinition** (the RFC 9350 Flexible Algorithm Definition), one per domain and algorithm:

- `domain`, `algorithm` (128–255).
- `metric_type`: IGP metric (0), minimum unidirectional link delay (1) or traffic engineering default metric (2).
- `calc_type`: 0 for SPF.
- `priority`: 0–255, higher preferred.
- `exclude`, `include_any`, `include_all`: sets of `Affinity` of the same domain, using the RFC terms Exclude, Include-Any and Include-All Admin Group.
- `exclude_srlg`: list of SRLG values.
- `m_flag`: boolean, part of the definition. RFC 9350 states that it does not apply to prefixes advertised as SRv6 locators.

### SR-MPLS

**SRMPLSNode**: one per device and domain.

- `domain`, `device`.
- `srgb` (required), `srlb`: lists of label ranges. RFC 8660 §2.3 allows an SRGB made of several ranges, and it is a property of each node (RFC 8402 §2). The order of the SRGB ranges matters, because it decides which label an index maps to (RFC 8660 §2.4).
- `node_sid_index`: integer, 0 or higher. It is the node SID for algorithm 0; SR-MPLS SIDs for flexible algorithms are not recorded.

The form offers the Cisco IOS XR defaults (SRGB 16000–23999, SRLB 15000–15999) as a preset. They are vendor values, not RFC values. No preset is offered for other vendors.

**AdjacencySID**: `node`, `interface` (on the node's device), `label`.

### SR Policies

**SRPolicy** (RFC 9256), identified by headend, color and endpoint:

- `name`, `domain`, `status` (planned, active or decommissioning).
- `data_plane`: SRv6 or SR-MPLS.
- `headend`: FK to `dcim.Device`.
- `color`: 1–4294967295.
- `endpoint`: IP address, including the null endpoint (0.0.0.0 or ::).

**CandidatePath**: belongs to one policy.

- `policy`, `name`.
- `type`: explicit, dynamic or composite.
- `preference`: 32-bit, default 100, higher preferred.
- `protocol_origin`: PCEP (10), BGP SR Policy (20) or configuration (30), the recommended defaults of RFC 9256 §2.3.
- `originator_asn`, `originator_address`: default 0 and empty.
- `discriminator`: 32-bit, default 0.
- `metric_type`, `exclude`, `include_any`, `include_all`: the objective and the constraints of a dynamic path, with the same values as in `FlexAlgoDefinition`; the affinities are those of the policy's domain.
- `bandwidth`: optional, labelled as a controller or vendor attribute. It is not part of RFC 9256.

**CompositeMember**: `path` (a composite path), `policy` (the constituent policy), `weight` (1 or higher, default 1).

**SegmentList**: `path` (an explicit path), `name`, `weight` (1 or higher, default 1).

**Segment**: `segment_list`, `position`, and exactly one of `sid` (SRv6), `node` (an `SRMPLSNode`) or `adjacency` (an `AdjacencySID`).

## Rules enforced on save

The rules sit in each model's `clean()`, so the UI form, CSV import and the REST API refuse the same input. Rule 14 needs rows that are created after their parent, so it is checked when a policy is saved as active.

**Addressing**

1. A domain's block, node, function and argument lengths sum to at most 128. With compression the argument length is 128 minus the block, node and function length of the SID (RFC 9800 §6.1), and the lengths fit the CSID length:
   - NEXT-CSID, and REPLACE-CSID with 16 bits: the node length and the function length each equal the CSID length. A SID then consists of the block, the node's CSID and the CSID of the local function (RFC 9800 §6.4 and §8).
   - REPLACE-CSID with 32 bits: node length plus function length equal 32.
   - REPLACE-CSID: at least 3 argument bits remain with 16-bit CSIDs and 2 with 32-bit CSIDs, for the index (RFC 9800 §4.2).
2. A locator prefix lies inside its domain block and has the length block plus node. The block, the lengths and the compression cannot change while the domain has locators. With compression the node bits of a locator are not 0, because RFC 9800 §5 reserves the CSID value 0.
3. Locators of one domain never overlap, whatever their status. The one exception is the identical prefix on different devices when all of these locators are marked anycast and have the same algorithm.
4. A locator with algorithm 128–255 names a definition of the same domain with the same algorithm. Algorithms 0 and 1 take no definition; 2–127 are refused. The algorithm of a definition cannot change while locators use it.

**SIDs**

5. A function value is unique per locator and fits in `function_length` bits. When the domain sets a dynamic range, a static SID lies outside it and a dynamic SID inside it. The range cannot be changed when existing SIDs would then break this rule. With compression the value is not 0. A locator has at most one SID without a function value, and the length and range checks do not apply to it.
6. Each behaviour has the context it needs, and a field it does not use is empty:

   | Behaviour | Needs |
   | --- | --- |
   | End | nothing |
   | End.X | an interface on the locator's device; an IPv6 next hop is optional, because NetBox does not record whether a link is point-to-point |
   | End.T, End.DT4, End.DT6, End.DT46 | a VRF, or empty for the global table |
   | End.DX2 | an interface on the locator's device |
   | End.DX2V, End.DT2U, End.DT2M | an L2VPN |
   | End.DX4, End.DX6 | an IPv4 or an IPv6 next hop respectively |
   | End.B6.Encaps, End.B6.Encaps.Red | an SRv6 policy whose headend is the locator's device, and an encapsulation source address (IPv6) |
   | End.BM | an SR-MPLS policy whose headend is the locator's device |
   | End.LBS | a target block (IPv6), in a domain with compression |
   | End.XLBS | as End.X, plus a target block (IPv6), in a domain with compression |

7. PSP, USP and USD may be set only on End, End.X and End.T.

**SR-MPLS**

8. The ranges of an SRGB do not overlap each other, and neither do those of an SRLB; the SRGB and the SRLB of a node do not overlap. No range contains the special-purpose labels 0–15 or a label above 1048575.
9. A node SID index is unique per domain and smaller than the size of the SRGB of every node in the domain (RFC 8660 §2.4). This is checked when a node is saved, for its own index and for the indexes of the other nodes against its SRGB.
10. An adjacency label is unique per node, lies outside the node's SRGB, is not a special-purpose label and is at most 1048575. A changed SRGB that would contain an existing adjacency label is refused.

**Policies**

11. Headend, color and endpoint identify a policy uniquely. Protocol origin, originator and discriminator identify a candidate path uniquely within its policy.
12. Only an explicit path has segment lists, only a dynamic path has an objective and constraints, and only a composite path has members. A member policy has the same headend and endpoint as the parent, a different color, and no composite path of its own. Endpoint, color and the ban on nested composite paths come from RFC 9256 §2.2; the same headend is a rule of this plan. The conditions are checked when the member or either policy is saved, and when a path is added to a member policy.
13. The segments of a list belong to the policy's domain and data plane, and positions are unique within the list.
14. An active policy has at least one candidate path; each explicit path has a segment list, each list a segment, and each composite path a member. Every SRv6 segment of an active policy is on an active locator, and that locator cannot leave the active status while the policy is active. The paths, segment lists, segments and members of an active policy cannot be added, changed or deleted; the policy is set back to planned first.

Two conditions are shown as warnings instead of being refused:

- Anycast locators with the same prefix whose sets of function value, behaviour and flavours differ. SIDs are entered one at a time, so a refusal would make the first entry impossible. Fields that are local to each router are not compared.
- A block or locator prefix that was changed in IPAM afterwards, so that the plan no longer satisfies rule 2 or 3.

A device, interface, VRF, L2VPN, IP address or prefix that the plan uses cannot be deleted while it is used. The same holds for a plan object that another one refers to, such as a SID in a segment list, a policy bound to a SID, an affinity or a definition. All these are foreign keys with `PROTECT`. The sets of affinities are many-to-many fields, which NetBox empties before a plugin could look at them; each set therefore has its own link table, whose key to the affinity is `PROTECT` and whose key to the definition or path is `CASCADE`. The link tables have no views of their own and are not counted as models. The paths, lists, segments and members of a policy that is not active are deleted with it.

## UI, API and integrations

- **Standard views:** list, detail, add, edit, CSV import, bulk edit and bulk delete for every model, with REST and GraphQL.
- **Domain view:** a page per domain with the block usage tree and the next free locator.
- **Device tab:** an "SRv6" tab on every `dcim.Device` page with its locators and SIDs, and its SR-MPLS node and policies when it has any.
- **Allocation:** REST actions "allocate next locator" and "allocate next function", like NetBox's own next-available-prefix and next-available-IP. Each hands out the lowest free value. A locator counts as used whatever its status. For a function the request states `allocation`: dynamic takes the lowest free value inside the domain's dynamic range, static the lowest free value outside it; without a range both take the lowest free value. The value 0 is never handed out, for a function or for the node bits of a locator.
- **Config generation:** config-template examples for IOS XR, Junos and SR OS.
- **Drift check:** a script that compares a JSON file of SIDs exported from the routers with the plan. Each entry holds the device name, the SID, the behaviour, its PSP, USP and USD flavours and, where known, the algorithm. The result lists SIDs missing on the router, SIDs missing in the plan and SIDs that differ. Fetching the data from the routers is left to the operator's own collector.

## Design risks

- The IETF SRv6 YANG model is still a draft (`draft-ietf-spring-srv6-yang-base`, revision -03). The drift check therefore reads a documented file format of its own and does not depend on the YANG model.
- The plan holds the intended state. A SID that a router allocates itself appears only when it is entered or found by the drift check.

## Sources

Read on 21 December 2026:

- RFC 8402, RFC 8986, RFC 9800, RFC 9350, RFC 8660 and RFC 9256 (the RFC texts).
- IETF `draft-ietf-spring-srv6-yang-base`, revision -03 of 18 Dec 2026 (replacing the expired `draft-ietf-spring-srv6-yang`).
- Cisco IOS XR command reference (SRGB and SRLB defaults).

Read on 25 December 2026: RFC 9352 (sections 5 to 8) and RFC 7274.
