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
- RFC 8660: SR over MPLS.
- RFC 9256: the SR Policy architecture.

The IETF SRv6 YANG work is still a draft. `draft-ietf-spring-srv6-yang` expired and was replaced by `draft-ietf-spring-srv6-yang-base`, revision -03 of 18 Dec 2026, which is active.

RFC 9352 (per-algorithm locators) has not been read; see open question Q1.

## Data model

**SRDomain**: the administrative domain that owns the address block.

- `name`, `slug`, `tenant`.
- `block`: FK to `ipam.Prefix`. This is the SRv6 locator block.
- `compression`: choice of `none`, `next-csid` or `replace-csid`. These are the RFC 9800 flavours. NEXT-CSID and REPLACE-CSID cannot both be set.
- `block_length`, `node_length`, `function_length`, `argument_length`: integers. RFC 8986 §3.1 sets the SID structure as locator (block plus node) plus function plus argument. Their sum must be at most 128.
- `csid_length`: 16 or 32, used only when compressed. RFC 9800 §4.1 requires that a 32-bit block with a 16-bit CSID be supported for NEXT-CSID. REPLACE-CSID allows 16- or 32-bit CSIDs.
- `vendor_format_label`: optional free text for a vendor's name of the format. An example is Cisco's "f3216". This is a vendor term, not an RFC term.
- `dynamic_function_range_start`, `dynamic_function_range_end`: optional integers. This is a local policy: RFC 8986 reserves no range for dynamic allocation.

**Locator**: one per router, or per router and algorithm.

- `domain`, `device` (FK to `dcim.Device`), `prefix` (FK to `ipam.Prefix`).
- `algorithm`: integer. 0 is SPF, 1 is Strict SPF, 128–255 is a flexible algorithm (RFC 9350). Per-algorithm locators as defined in RFC 9352 (open question Q1).
- `flex_algo`: optional FK to `FlexAlgoDefinition`.
- `status`: planned, active or decommissioning.
- `anycast`: boolean. The RFC 8986 anycast rules are not yet stated here (open question Q2).

**SID**: an SRv6 endpoint behaviour on a locator.

- `locator`, `function_value`.
- `behavior`: the RFC 8986 behaviour name.
  - End, End.X, End.T
  - End.DX2, End.DX2V, End.DT2U, End.DT2M, End.DX4, End.DX6
  - End.DT4, End.DT6, End.DT46
  - End.B6.Encaps, End.B6.Encaps.Red, End.BM
  - H.Encaps and the other headend behaviours, if the plan records them.
- `flavours`: a set, not a single choice.
  - PSP, USP and USD may be combined, and apply only to End, End.X and End.T (RFC 8986 §4.16).
  - NEXT-CSID or REPLACE-CSID come from the domain.
- `display_label`: computed vendor label such as uN, uA or uDT. These names come from vendor uSID documentation and do not appear in RFC 8986 or RFC 9800. They are shown, never stored as the behaviour.
- `interface`: FK to `dcim.Interface`, for End.X.
- `next_hop`: FK to `ipam.IPAddress`, for End.X, End.DX4 and End.DX6.
- `lookup_table`: FK to `ipam.VRF`, null meaning the global table, for End.T and End.DT*.
- `allocation`: static or dynamic.
- `address`: computed, the full IPv6 SID.

**FlexAlgoDefinition** (the RFC 9350 Flexible Algorithm Definition):

- `domain`.
- `algorithm`: 128–255.
- `metric_type`: IGP metric, minimum unidirectional link delay, or TE metric.
- `calc_type`: 0 for SPF.
- `priority`: 0–255, higher preferred.
- `exclude`, `include_any`, `include_all`: affinity sets, using the RFC terms Exclude, Include-Any and Include-All Admin Group. Each affinity object has a name and a bit position, because affinities are carried as bit positions.
- `exclude_srlg`: set of SRLG values.
- `definition_flags`.

**SRMPLSNode**:

- `device`, `domain`.
- `srgb`: a list of label ranges. RFC 8660 §2.3 allows an SRGB made of several ranges, and it is a property of each node (RFC 8402 §2).
- `srlb`: a list of ranges.
- `node_sid_index`: unique in the domain.
- Adjacency SIDs as rows of interface and label.

Vendor defaults are offered as presets, not as RFC values. Examples are Cisco IOS XR's SRGB of 16000–23999 and SRLB of 15000–15999 (from the IOS XR command reference). The defaults of other vendors have not been established (open question Q3).

**SRPolicy** (RFC 9256):

- `domain`.
- `headend`: FK to `dcim.Device`.
- `color`: 1–4294967295.
- `endpoint`: FK to `ipam.IPAddress`, or the null endpoint (0.0.0.0 or ::).
- Candidate paths as child rows:
  - `preference`: 32-bit, default 100.
  - `type`: explicit, dynamic or composite.
  - `protocol_origin`, `originator`, `discriminator`.
  - Segment lists, each an ordered list of SIDs with a `weight`.
  - `bandwidth`: an optional field labelled as a controller or vendor attribute. It is not part of RFC 9256.

Further technical points of the model:

- uN, uA and uDT are vendor labels, not RFC 8986 or RFC 9800 behaviour names; RFC 9800 contains none of them, nor "uSID" or "f3216". f3216 is a Cisco format name.
- The behaviours End.DX2V, End.DT2U and End.DT2M are defined in RFC 8986 §4.10–4.12.
- No RFC reserves a dynamic function range; it is local policy.
- The affinity terms follow RFC 9350. RFC 9350's algorithm range and metric types, and RFC 9256's color range and default preference, are confirmed in the cited texts.

## Rules enforced on save

The rules sit in each model's `clean()`, so the UI form, CSV import and the REST API refuse the same input.

1. A locator prefix lies inside its domain block and has the length the domain's bit widths imply. Block, node, function and argument lengths sum to at most 128.
2. Two active locators in one domain never overlap.
3. A function value is unique per locator, fits in `function_length` bits, and avoids the domain's dynamic range when one is set.
4. Each behaviour has the context it needs:
   - End.X needs an interface on the locator's device, plus a next hop when the link is not point-to-point.
   - End.DX4 and End.DX6 need a next hop.
   - End.T and End.DT* need a lookup table (a VRF or the global table).
5. PSP, USP and USD may be set only on End, End.X and End.T.
6. A FlexAlgo locator names an algorithm the domain defines.
7. A node SID index is unique per domain and stays inside every node's SRGB.
8. Every SID in an explicit segment list exists and is active.

## UI, API and integrations

- **Domain view:** a page per domain with the block usage tree and the next free locator.
- **Device tab:** an "SRv6" tab on every `dcim.Device` page.
- **Allocation:** REST actions "allocate next locator" and "allocate next function", like NetBox's own next-available-prefix and next-available-IP.
- **Config generation:** config-template examples for IOS XR, Junos and SR OS.
- **Drift check:** a script that compares SIDs exported from the routers (IS-IS/BGP-LS through a collector, or YANG operational data) with the plan.

## First version and later

**First version:** SRDomain, Locator, SID and FlexAlgoDefinition; rules 1–6; allocation; the device tab.
**Later:** SR-MPLS, SR Policies, the drift check.

## Design risks

- The IETF SRv6 YANG model is still a draft (`draft-ietf-spring-srv6-yang-base`, revision -03), so the drift check's YANG input may change.
- Per-algorithm locators, anycast rules and vendor defaults other than Cisco IOS XR are unconfirmed (open questions Q1, Q2 and Q3).

## Sources

Read on 21 December 2026:

- RFC 8402, RFC 8986, RFC 9800, RFC 9350, RFC 8660 and RFC 9256 (the RFC texts).
- IETF `draft-ietf-spring-srv6-yang-base`, revision -03 of 18 Dec 2026 (replacing the expired `draft-ietf-spring-srv6-yang`).
- Cisco IOS XR command reference (SRGB and SRLB defaults).

Not read: RFC 9352 (open question Q1).

## Open questions

Q1. Which per-algorithm locator rules does RFC 9352 define, and how do they change `Locator.algorithm`, the one-locator-per-router-and-algorithm shape and rule 6? Reading RFC 9352 would settle it.

Q2. Which anycast rules does RFC 8986 set that `Locator.anycast` must enforce (for example whether two routers may carry the same locator prefix, and what that means for rule 2)? Reading the anycast text of RFC 8986 would settle it.

Q3. What are the default SRGB and SRLB ranges of vendors other than Cisco IOS XR, and should presets be offered for them? The command references of those vendors would settle it.
