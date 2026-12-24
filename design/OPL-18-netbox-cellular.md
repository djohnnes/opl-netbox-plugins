# OPL-18. Wireless-WAN subscription inventory (`netbox-cellular`)

- Package: `netbox-cellular`
- Status: Proposal; nothing is built
- NetBox: 4.7.6

## Problem

A network that uses cellular or satellite links for branch uplinks, backup paths or out-of-band management must know which modem sits in which device, which SIM card or eSIM profile is in it, which subscription and data plan that profile carries, when the contract ends, and which devices can still be reached through it when the wired network is down.

NetBox 4.7.6 holds only the radio interface. The interface types `gsm`, `cdma`, `lte`, `4g` and `5g` exist under the group "Cellular" (`dcim/choices.py:1100-1105, 1437-1445`). They are listed in `WIRELESS_IFACE_TYPES` and therefore in `NONCONNECTABLE_IFACE_TYPES` (`dcim/constants.py:63-85`), so a cable cannot end on them (`dcim/models/cables.py:777-782`). A `circuits.CircuitTermination` attaches to a region, site group, site, location or provider network (`circuits/constants.py:4-6`) and reaches an interface only through a cable, so a carrier service cannot be terminated on a cellular interface. A `wireless.WirelessLink` joins exactly two interfaces of wireless type (`wireless/models.py:132-146, 207-217`), and the carrier's side has no interface in NetBox. The out-of-band address of a device is `Device.oob_ip`, a one-to-one field to `ipam.IPAddress` that must be assigned to an interface of that device or of its virtual chassis, or be the NAT outside address of such an address (`dcim/models/devices.py:667-674, 969-977`); it says nothing about the path behind it.

The nearest existing things, and what they lack:

- **Core wireless** models wireless LANs and point-to-point links. It has no SIM, subscriber or subscription object.
- **Inventory items** (`dcim.InventoryItem`: `part_id`, `serial`, `asset_tag`, `role`, `status`) are what the author of the one community thread on the subject uses today (discussion #22045). Inventory items have been deprecated since NetBox 4.3 and are planned for removal (`docs/models/dcim/inventoryitem.md`; issue #21943, milestone v5.0.0), so the author asks how to represent SIM cards without them. The one reply uses a custom object type for SIM and eSIM, with a PIN code among its fields, and calls it "not the best way"; no answer is accepted. Inventory items carry no identifier checks, no profile and no subscription.
- **`netbox-inventory`** (MIT, declared for NetBox 4.7.0 and later) tracks assets, purchases and deliveries. Its asset and delivery models have no SIM, ICCID, IMSI, IMEI, eSIM or subscription field.
- **Core request #20235**, to terminate circuits on wireless interfaces, is open; the related request #23257 was closed as not planned.
- **A Nautobot app** (`nautobot-wireless-cellular-sot-app`) covers cellular routers, SIM cards and carrier profiles on the sister project. It does not run on NetBox.

No NetBox plugin for SIM or eSIM inventory was found.

## Standards

- **ICCID:** ITU-T E.118 (09/2025), sections 1, 6 and 8.
- **IMSI:** ITU-T E.212 (06/2024), sections 3.2 to 3.5; 3GPP TS 23.003 version 19.8.0, clauses 2.1 and 2.2.
- **MSISDN:** 3GPP TS 23.003, clauses 3.1 and 3.3; ITU-T E.164 (02/2026), section 6.1.
- **IMEI and IMEISV:** 3GPP TS 23.003, clauses 6.1 to 6.3 and Annex B.
- **APN and DNN:** 3GPP TS 23.003, clauses 9, 9.1, 9.1.1, 9.1.2 and 9A.
- **EID:** GSMA SGP.29 version 1.1, sections 7 to 10.
- **eSIM profiles (consumer):** GSMA SGP.22 version 3.1, the definitions and sections 2.12, 3.2.3, 3.4.1, 4.1, 5.7.15 and 5.7.16.
- **eSIM for IoT:** GSMA SGP.32 version 1.3, the definitions and sections 2.11.1.1.1 and 3.4.6.

The standards separate four things that everyday speech calls "the SIM". The **eUICC** is a chip, identified by its EID: "The central purpose of the EID is to uniquely identify an individual eUICC" (SGP.29, EID.P02). A **profile** is identified by its ICCID, and one eUICC "includes multiple profiles, identified by PANs" (E.118 section 8.1). A **removable SIM card** is a UICC with one ICCID, printed on the card and stored in it (E.118 section 8). A **subscription** is identified by its IMSI (E.212 section 3.2). The model keeps them apart.

Not read:

- ISO/IEC 7812-1 Annex B, the text of the Luhn formula that E.118 refers to (open question Q1);
- GSMA SGP.02, the EID scheme based on E.118 (open question Q3);
- ETSI TS 102 221, for card form factors and eSIM ports (open questions Q4 and Q5);
- SGP.22 version 2.7, which is also active (open question Q6);
- any official document on identifiers of satellite terminals (open question Q8).

## Data model

All models extend `PrimaryModel`. Identifiers (IMEI, ICCID, EID, IMSI, MSISDN) are character fields that hold digits, never integers, so leading zeros survive. Each foreign key is given with its deletion behaviour. Every `status` list is the plugin's own.

**CellularModem**: the radio equipment.

- `device`: FK to `dcim.Device`, CASCADE.
- `module`: optional FK to `dcim.Module`, SET_NULL, for a modem that is a pluggable module. There is no link to inventory items, which core is removing.
- `interface`: optional one-to-one to `dcim.Interface`, SET_NULL, whose `type` is `gsm`, `cdma`, `lte`, `4g` or `5g`.
- `imei`: 15 digits, unique: the Type Allocation Code (8 digits), the serial number (6 digits) and the check digit.
- `software_version_number`: 2 digits, optional. The IMEISV (16 digits) is derived from the first 14 digits of the IMEI and this number; it is not entered separately, because the two "shall duplicate" the same TAC and serial number (TS 23.003 clause 6.3).
- `firmware_version`, `supported_bands` (free text).
- `status`: `stock`, `active`, `retired`.

**SimSlot**: a place in a modem that holds a card or a chip.

- `modem`: FK to `CellularModem`, CASCADE; `position`: positive integer, unique per modem.
- `kind`: `removable` or `embedded`.
- `role`: `primary` or `backup`.

**SimCard**: a removable UICC.

- `slot`: optional one-to-one to `SimSlot`, SET_NULL; empty for a card in stock.
- `form_factor`: the plugin's own list (open question Q4).
- `tenant`: optional FK to `tenancy.Tenant`, PROTECT.
- `status`: `stock`, `active`, `suspended`, `retired`.
- A card has no ICCID column of its own. It carries exactly one `SimProfile` from the moment it is created, and that profile holds the ICCID, so a card in stock is found by its ICCID like any other. `iccid` (with `legacy_format`) is a write field of the card in the UI form, the CSV import and the REST serializer alike. Saving the card creates or updates its profile in the same database transaction, and rule 3 is run on that ICCID before anything is written. This is done in the card's `save()`, the one place in this design where a rule is enforced outside `clean()`. A profile cannot be added to a card or removed from it in any other way.

**Euicc**: an embedded or removable eUICC chip.

- `eid`: 32 digits, unique.
- `slot`: optional one-to-one to `SimSlot`, SET_NULL.
- `removable`: whether the chip can be taken out of the device.
- `mep_mode`: empty, `mep-a1`, `mep-a2` or `mep-b`, the three options of SGP.22 section 2.12 for Multiple Enabled Profiles. Empty means a Single Enabled Profile eUICC.
- `esim_ports`: the number of eSIM ports, set together with `mep_mode`. How a device reports it has not been read (open question Q5).
- `tenant`: optional FK to `tenancy.Tenant`, PROTECT.
- `status`: `stock`, `active`, `retired`.

**SimProfile**: the object an ICCID identifies.

- `iccid`: 19 digits; `legacy_format`: a flag for an ICCID issued in an earlier format (rule 3). The ICCID is unique among profiles whose `status` is not `deleted`; whether an ICCID can return after deletion is open (open question Q7).
- `card`: one-to-one to `SimCard`, CASCADE; `euicc`: FK to `Euicc`, CASCADE. Exactly one of the two is set.
- `status`: the plugin's own record state: `planned`, `installed`, `deleted`. Deletion is an operation, not a profile state, in the specifications; the record of a deleted profile is kept, with `deleted_on`.
- `state`: `enabled` or `disabled`, the two values of `ProfileState` (SGP.22 section 5.7.15); set only on an eUICC profile whose `status` is `installed`.
- For the profile of a card, `status` is always `installed` and `state` is empty; the card's own `status` stands for it.
- `profile_class`: `test`, `provisioning` or `operational`, the values of `ProfileClass`.
- `nickname` (up to 64 characters), `service_provider_name` (up to 32), `profile_name` (up to 64): the `profileNickname`, `serviceProviderName` and `profileName` elements of `ProfileInfo`.
- `profile_owner_mcc` (3 digits), `profile_owner_mnc` (2 or 3 digits), `gid1`, `gid2` (hexadecimal strings): the `profileOwner` element, whose `mccMnc` is three octets and whose `gid1` and `gid2` are octet strings.
- `enabled_on_esim_port`: optional integer, from `enabledOnEsimPort`.
- `fallback_allowed`, `fallback`: the `fallbackAllowed` flag and the Fallback Attribute of SGP.32, "an attribute of a Profile which, when set, identifies the Profile to be enabled by the Fallback Mechanism".
- `smdp_address`: the FQDN of the SM-DP+ the profile was or will be downloaded from.
- `activation_code_issued`: yes or no. The activation code itself is not stored (see "Secrets" below).

All elements of `ProfileInfo` are optional in the specification, so every field except `iccid` may be empty. The other elements (icon, notification configuration, policy rules, remote-management and enterprise configuration, profile size) are not modelled in the first version.

**MobileSubscription**: what the carrier bills. It takes `ContactsMixin`.

- `profile`: optional one-to-one to `SimProfile`, SET_NULL; empty for a subscription not yet assigned. Profiles that carry more than one IMSI are not covered (open question Q9).
- `imsi`: up to 15 digits, unique; `mnc_length`: 2 or 3 (the length depends on the country code and cannot be derived from the digits).
- `msisdn`: optional, up to 15 digits.
- `provider`: FK to `circuits.Provider`, PROTECT; `provider_account`: optional FK to `circuits.ProviderAccount`, PROTECT.
- `circuit`: optional FK to `circuits.Circuit`, SET_NULL, for operators who also record the service as a circuit.
- `data_plan`: optional FK to `DataPlan`, PROTECT; `access_point_names`: many-to-many to `AccessPointName`.
- `static_address`: optional FK to `ipam.IPAddress`, SET_NULL.
- `tenant`: optional FK to `tenancy.Tenant`, PROTECT.
- `status`: `ordered`, `active`, `suspended`, `terminated`.
- `contract_start`, `contract_end` (dates), `secret_reference` (text).

A subscription has no site field. Reports take the site from the device whose modem holds the profile; an unassigned subscription has none.

**DataPlan**: `provider` (FK to `circuits.Provider`, PROTECT), `name` (unique per provider), `allowance_mb`, `allowance_period`, `pooled`, `roaming_allowed`. These fields come from no standard; they are the plugin's own.

**AccessPointName**: `provider` (FK to `circuits.Provider`, PROTECT), `network_identifier`, `operator_identifier` (optional), `address_family` (IPv4, IPv6 or both; the plugin's own list), `vrf` (optional FK to `ipam.VRF`, SET_NULL). The pair of identifiers is unique per provider, compared without regard to case. In 5G the Data Network Name "is equivalent to an APN", and the APN requirements apply to it (TS 23.003 clause 9A), so one model serves both.

**OutOfBandPath** (later): one way to reach a device when its normal path is down.

- `device`: FK to `dcim.Device`, CASCADE: the device reached.
- `modem` (FK to `CellularModem`, CASCADE) or `satellite_terminal` (FK to `SatelliteTerminal`, CASCADE): what carries the path; exactly one.
- `console_server_port`: optional FK to `dcim.ConsoleServerPort`, SET_NULL, when the modem sits in a console server and not in the device itself.
- `management_address`: optional FK to `ipam.IPAddress`, SET_NULL.
- `priority`, `last_tested`, `status` (`planned`, `active`, `retired`).

The page of a path shows whether `management_address` equals the device's `oob_ip`.

**SatelliteTerminal** (later): `device` (FK to `dcim.Device`, CASCADE), `interface` (optional FK to `dcim.Interface`, SET_NULL), `provider` (FK to `circuits.Provider`, PROTECT), `service_identifier` (free text), `e164_number` (optional), `subscription_reference`, `status` (`stock`, `active`, `retired`). A satellite terminal that takes a SIM is recorded as a `CellularModem`. Which identifiers a terminal carries beyond that is not established (open question Q8), so the model stays this thin.

**EuiccManager** (later): the IoT remote manager (eIM) of an eUICC, from `EimConfigurationData`: `euicc` (FK to `Euicc`, CASCADE), `eim_id` (1 to 128 characters, the only mandatory element; unique per eUICC), `eim_fqdn`, `eim_id_type` (OID, FQDN or proprietary). The eIM's keys and certificates are not stored.

### Secrets

The plugin stores no PIN, PUK, subscriber authentication key (Ki), APN password or activation-code token, and has no field for them. The token in an activation code is the MatchingID, which the SM-DP+ uses to match a request with the pending download order (SGP.22 sections 3.1.3 and 4.1.1), so the plugin treats it as a credential. Every field of a `NetBoxModel` is written to the change log and is readable through the REST API and exports, and the change log keeps old values for the retention period. Such data belongs in the organisation's secrets manager or stays in the carrier's portal. `secret_reference` holds a pointer to that place (a path or URL), never the value.

## Rules enforced on save

The rules sit in each model's `clean()`, so the UI form, CSV import and the REST API refuse the same input; the one exception is the card's ICCID, described under `SimCard`. The uniqueness stated in the data model is also a database constraint. A "warning" below does not refuse the save and is not raised by `clean()`: it is a finding shown on the object's page and listed in the findings report, which the REST API serves as well.

1. **IMEI.** 15 decimal digits. The last digit equals the check digit computed over the first 14 by the three steps of TS 23.003 Annex B.2; the example of Annex B.3 (26053179311383, check digit 7) is a test case. A 14-digit entry is completed with the computed digit. A 15-digit value whose last digit is not the check digit is refused; that includes an IMEI copied from network records with the spare digit 0 of clause 6.2.1, which is entered as its first 14 digits. The IMEI is unique across modems (clauses 6.1, 6.2.1).
2. **Software version number.** Exactly 2 decimal digits; the value 99 is refused, as it "is reserved for future use" (clauses 6.2.2, 6.3).
3. **ICCID.** 19 decimal digits, beginning with 89, the last digit being the Luhn check digit over the first 18 (E.118 section 6). The computation is the three steps of TS 23.003 Annex B.2 applied to the 18 digits D18 to D1, doubling D1, D3 and so on to D17; Annex B.1 names the same ISO/IEC 7812 formula that E.118 refers to (open question Q1). Test case: 891253836001000000 gives check digit 5. The ICCID is unique (E.118 section 1: "a unique number") among profiles not marked `deleted`. A profile flagged `legacy_format` may hold digits only, at most 20, without the check; E.118 says earlier assignments are not affected, and which lengths they have is open (open question Q2).
4. **EID.** 32 decimal digits (SGP.29 EID.R01). Read as a decimal integer, the remainder on division by 97 is 1 (section 10). The EID is unique (EID.R02). Values beginning with 89 "are reserved for the ITU-T E.118 based scheme" (AE.R02); such an EID is saved with a warning and its check digits are not judged, because whether EIDs of that form were issued and how their check digits are formed is open (open question Q3).
5. **IMSI.** Decimal digits only, at most 15 (E.212 section 3.2; TS 23.003 clause 2.2). The first three digits are the MCC; `mnc_length` is 2 or 3 (E.212 sections 3.3, 3.4); the remaining MSIN has at least 1 and at most 10 digits (section 3.5), within the total of 15. The IMSI is unique (TS 23.003 clause 2.1).
6. **MSISDN.** Optional: a subscription for GPRS or EPS data may have none (TS 23.003 clause 3.1). When set: decimal digits only, without prefix, at most 15 (E.164 section 6.1). The dummy value of fifteen zeros (clause 3.3) is refused.
7. **APN.** The Network Identifier consists of labels of letters, digits and hyphens, each beginning and ending with a letter or digit; it has at least one label and at most 63 octets when encoded (one length octet per label plus the label); it does not start with `rac`, `lac`, `sgsn` or `rnc`, does not end in `.gprs` and is not `*` (clauses 9.1, 9.1.1). An Operator Identifier, when set, consists of three labels of the same syntax, the last being `gprs` (clause 9.1.2). When it has the default form `mnc<MNC>.mcc<MCC>.gprs`, both codes have 3 digits, a two-digit MNC being padded with a leading 0. The Operator Identifier of a Data Network Name in a standalone non-public network may instead have the four-label form `nid<NID>.mnc<MNC>.mcc<MCC>.gprs` (clause 9A). Both identifiers together stay within 100 octets (clause 9.1). Comparison ignores case.
8. **Container.** A profile has exactly one of `card` and `euicc`. A card has exactly one profile at all times; an eUICC has any number.
9. **Slot.** A slot holds at most one card or one eUICC, never both. An `embedded` slot takes only an eUICC that is not removable; a card goes only into a `removable` slot. `mep_mode` and `esim_ports` are set together or not at all, and only on an eUICC that is not removable: "MEP is only defined for non-removable eUICCs" (SGP.22 sections 2.12 and 3.4.1, NOTE 2).
10. **Enabled profiles.** On an eUICC whose `mep_mode` is empty, at most one installed profile is `enabled`. SGP.22 defines a MEP-Capable eUICC as one "where more than one Profile can be in Enabled state at the same point in time" and names the other kind Single Enabled Profile; enabling a profile there "disables implicitly the Profile currently enabled on the Target Port, if any" (section 5.7.16). On an eUICC with `mep_mode` set and `esim_ports` = n, every enabled profile has `enabled_on_esim_port`, and no two share a port: "Each eSIM Port SHALL be assigned to at most one Enabled Profile at any point in time" (section 2.12). The port lies between 0 and n−1 for `mep-b`, and between 1 and n−1 for `mep-a1` and `mep-a2`, where port 0 carries the ISD-R only. A disabled profile has no port.
11. **Deletion.** A profile on an eUICC moves to `deleted` only from `disabled`; the eUICC refuses to delete an enabled profile (SGP.22 section 3.2.3, step 3). The profile of a card cannot be set to `deleted`; the card is retired instead.
12. **Fallback.** `fallback` may be set only on a profile on an eUICC, of class `operational` (SGP.32 definitions: "Fallback Profile: An Operational Profile having the Fallback Attribute set"), with `fallback_allowed` true (section 3.4.6, step 4). At most one profile of an eUICC has `fallback` set: setting the attribute on a second profile takes it from the first (section 3.4.6, step 6).
13. **Subscription and profile.** When the profile has `profile_owner_mcc` and `profile_owner_mnc`, a subscription whose IMSI does not begin with those digits is saved with a warning.
14. **Placement.** A modem's `module` and `interface` belong to its `device`. The interface type is one of `gsm`, `cdma`, `lte`, `4g`, `5g`.
15. **One provider.** When `provider_account`, `data_plan`, `circuit` or any of `access_point_names` is set, its provider equals the subscription's provider. A `static_address`, when set and assigned, is assigned to the interface of the modem that holds the profile.
16. **No activation code.** `smdp_address` is a host name; a value containing `$`, the delimiter of an activation code (SGP.22 section 4.1), is refused, so a pasted activation code cannot be saved.
17. **Out-of-band path** (later). A path moves to `active` only when its modem has a slot that holds an active card, or an eUICC with an enabled profile, and the profile in question carries an active subscription. The check runs at that status change, because the related rows are created after the path.

## UI, API and integrations

- **Device tab:** a "Cellular" tab on devices, showing modems, slots, cards or chips, profiles and subscriptions in one tree.
- **Interface panel:** the subscription and provider behind a cellular interface.
- **Provider and tenant tabs:** subscriptions per provider and per tenant, with plan and contract end.
- **Contract report:** subscriptions ending within a chosen period; subscriptions without a profile; active profiles without a subscription.
- **Findings report:** the warnings of rules 4 and 13.
- **Search:** by ICCID, EID, IMEI, IMSI and MSISDN.
- **Import:** CSV in the plugin's own format for cards, profiles and subscriptions, with the checks of rules 1 to 7 reported per row.
- **API:** REST and GraphQL as the common design rules prescribe.

## First version and later

**First version:** CellularModem, SimSlot, SimCard, Euicc, SimProfile, MobileSubscription, DataPlan, AccessPointName; rules 1–16; the device tab, the contract report, CSV import.
**Later:** OutOfBandPath and rule 17; SatelliteTerminal; EuiccManager; the remaining `ProfileInfo` elements; 5G subscription identifiers that are not IMSI-based (open question Q10).

What the first version does not do:

- **No carrier synchronisation.** It does not read subscriptions, usage or state from carrier portals or router-management platforms. No official interface description of such a platform has been read (open question Q11), and each carrier's interface would be a separate integration.
- **No usage data.** Data consumed against the allowance is not stored; it changes continuously and belongs to monitoring.
- **No eSIM operations.** The plugin records the state of a profile; it does not download, enable, disable or delete profiles on a device.
- **No secrets.** See "Secrets" above.

## Design risks

- **Thin demand.** The recorded demand is one community thread with one upvote, which asks how to represent SIM cards once inventory items are removed, and one sister-project app. No regulatory driver is known. The plugin should be built only after users confirm they want it (open question Q12).
- **A small model.** A custom object type, or a custom field on modules, may satisfy a team that needs only a list of ICCIDs; the reply in the community thread does exactly that. The plugin is worth building for what that lacks: the split between chip, profile and subscription, the identifier checks, and the contract and out-of-band views.
- **Core may move.** If request #20235 is accepted, circuits may reach wireless interfaces in core; `MobileSubscription.circuit` is kept optional so the plugin can follow.
- **Unverified parts.** Satellite terminals and out-of-band paths rest on no standard read so far, which is why they are deferred.

## Sources

Read on 24 December 2026:

- 3GPP TS 23.003 version 19.8.0 (ETSI TS 123 003 V19.8.0, 2026-10), clauses 2.1, 2.2, 3.1, 3.3, 6.1 to 6.3, 9, 9.1, 9.1.1, 9.1.2, 9A and Annex B: `https://www.etsi.org/deliver/etsi_ts/123000_123099/123003/19.08.00_60/ts_123003v190800p.pdf`.
- ITU-T E.118 (09/2025), sections 1, 6, 8 and 8.1: `https://www.itu.int/rec/T-REC-E.118`.
- ITU-T E.212 (06/2024), sections 3.2 to 3.5: `https://www.itu.int/rec/T-REC-E.212`.
- ITU-T E.164 (02/2026), sections 6.1 and 6.2.5: `https://www.itu.int/rec/T-REC-E.164`.
- GSMA SGP.29 version 1.1 (22 March 2024), sections 7 to 10: `https://www.gsma.com/solutions-and-impact/technologies/esim/wp-content/uploads/2024/03/SGP.29-v1.1.docx`.
- GSMA SGP.22 version 3.1 (1 December 2023), the definitions and sections 2.12, 3.1.3 (step on the MatchingID), 3.2.3, 3.4.1 (NOTE 2), 4.1, 4.1.1, 5.7.15 and the description of 5.7.16: `https://www.gsma.com/solutions-and-impact/technologies/esim/wp-content/uploads/2023/12/SGP.22-v3.1.docx`.
- GSMA SGP.32 version 1.3 (22 May 2026), the definitions and sections 2.11.1.1.1 and 3.4.6: `https://www.gsma.com/solutions-and-impact/technologies/esim/wp-content/uploads/2026/05/SGP.32-v1.3.docx`.
- NetBox 4.7.6 source, `https://github.com/netbox-community/netbox/tree/v4.7.6/netbox`: `dcim/choices.py`, `dcim/constants.py`, `dcim/models/cables.py`, `dcim/models/devices.py`, `dcim/models/device_components.py`, `dcim/models/modules.py`, `circuits/constants.py`, `circuits/models/circuits.py`, `circuits/models/providers.py`, `wireless/models.py`; and `docs/models/dcim/inventoryitem.md` of the same tag.
- NetBox documentation, `docs/features/wireless.md`; discussion #22045 (`https://github.com/netbox-community/netbox/discussions/22045`); issues #19004, #20235, #21943 and #23257 (`https://github.com/netbox-community/netbox/issues/21943`).
- The repository pages of `netbox-inventory` and `nautobot-wireless-cellular-sot-app`; the code of the latter was not read.

Not read: ISO/IEC 7812-1 (Q1); GSMA SGP.02 (Q3); ETSI TS 102 221 (Q4, Q5); SGP.22 version 2.7 (Q6).

## Open questions

Q1. Does Annex B of ISO/IEC 7812-1 define the Luhn formula exactly as TS 23.003 Annex B.2 applies it to the IMEI? E.118 refers to the ISO text for the ICCID check digit. Reading ISO/IEC 7812-1 would settle it; rule 3 depends on it.

Q2. Which ICCID lengths exist on cards issued before E.118 (09/2025) fixed 19 digits? Reading the earlier editions of E.118 would settle the bounds of `legacy_format` in rule 3.

Q3. Were EIDs beginning with 89 issued under the scheme based on E.118, and how are their check digits computed? Reading GSMA SGP.02 would settle whether rule 4 can judge them.

Q4. Which card form factors does ETSI TS 102 221 name? Reading it would settle the choices of `SimCard.form_factor`.

Q5. How does a device or eUICC report its MEP mode and its number of eSIM ports? Reading the capability data of SGP.22 and ETSI TS 102 221 would settle whether `mep_mode` and `esim_ports` can be imported.

Q6. Does `ProfileInfo` in SGP.22 version 2.7 differ from version 3.1 in the elements used here? Reading version 2.7 would settle it.

Q7. Can a profile with the same ICCID be installed again after it was deleted, or on another eUICC? The device-change procedures of SGP.22 have not been read. They would settle whether the uniqueness of rule 3 should also cover profiles marked `deleted`.

Q8. Which identifiers does a satellite terminal carry that an inventory should hold? Only the number structure for Global Satellite Services (E.164 section 6.2.5: a three-digit country code, a three-digit identification code and a nine-digit subscriber number) has been read. Official documents of the satellite operators would settle the fields of `SatelliteTerminal`.

Q9. How should a profile that carries several IMSIs be recorded? No specification of such profiles has been read; operators who use them would settle whether `MobileSubscription.profile` must become many-to-one.

Q10. How should a 5G subscription whose permanent identifier is not IMSI-based be recorded? TS 23.003 clauses 2.2A and 2.2B have not been read beyond their headings.

Q11. Which fields and operations do carrier and router-management platforms expose? Their interface descriptions have not been read; they decide whether synchronisation is feasible later.

Q12. Do users want this plugin over a custom object type or custom fields on modules? Confirmation from prospective users that the chip, profile and subscription split, the identifier checks and the contract view are wanted would settle it.
