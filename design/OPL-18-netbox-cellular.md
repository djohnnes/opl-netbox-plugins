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

- **ICCID:** ITU-T E.118 (09/2025), sections 1, 6 and 8; ETSI TS 102 221 version 18.4.0, clause 13.2, for its place on the card.
- **Card formats, PIN and PUK:** ETSI TS 102 221, clauses 4, 11.1.9 and 11.1.13.
- **Subscriber key:** ETSI TS 135 206 version 19.0.0, sections 2.3 and 4.1; read only to name what is not stored.
- **IMSI:** ITU-T E.212 (06/2024), sections 3.2 to 3.5; 3GPP TS 23.003 version 19.8.0, clauses 2.1 and 2.2. **5G subscriptions without an IMSI:** clauses 2.2A and 28.7.2.
- **MSISDN:** 3GPP TS 23.003, clauses 3.1 and 3.3; ITU-T E.164 (02/2026), section 6.1.
- **IMEI and IMEISV:** 3GPP TS 23.003, clauses 6.1 to 6.3 and Annex B.
- **APN and DNN:** 3GPP TS 23.003, clauses 9, 9.1, 9.1.1, 9.1.2 and 9A.
- **EID:** GSMA SGP.22 version 3.1, section 4.3.1, for both assignment schemes; GSMA SGP.29 version 1.1, sections 7 to 10, for the newer one.
- **eSIM profiles (consumer):** GSMA SGP.22 version 3.1, the definitions and sections 2.4a.1.2, 2.12, 3.2.3, 3.4.1, 3.11.1, 4.1, 4.7, 5.7.15 and 5.7.16.
- **eSIM for IoT:** GSMA SGP.32 version 1.3, the definitions and sections 2.11.1.1.1 and 3.4.6.

The standards separate four things that everyday speech calls "the SIM". The **eUICC** is a chip, identified by its EID: "The central purpose of the EID is to uniquely identify an individual eUICC" (SGP.29, EID.P02). A **profile** is identified by its ICCID, and one eUICC "includes multiple profiles, identified by PANs" (E.118 section 8.1). A **removable SIM card** is a UICC with one ICCID, printed on the card and stored in it (E.118 section 8). A **subscription** is identified by its IMSI (E.212 section 3.2) or, in 5G, by another permanent identifier (TS 23.003 clause 2.2A). The model keeps them apart.

## Data model

The plugin has eleven models, all extending `PrimaryModel`. A field is required unless it is marked optional. Identifiers (IMEI, ICCID, EID, IMSI, MSISDN) are character fields that hold digits, never integers, so leading zeros survive. Every `status` list is the plugin's own, and its first value is the default.

### Equipment

**CellularModem**: the radio equipment.

| Field | Type and values |
| --- | --- |
| `device` | FK to `dcim.Device`, CASCADE |
| `name` | text, 64 characters; unique per device |
| `module` | FK to `dcim.Module`, SET_NULL, optional; for a modem that is a pluggable module. There is no link to inventory items, which core is removing |
| `interface` | one-to-one to `dcim.Interface`, SET_NULL, optional; rule 14 |
| `imei` | 15 digits, optional, unique when set: the Type Allocation Code (8 digits), the serial number (6 digits) and the check digit |
| `software_version_number` | 2 digits, optional; needs an `imei` |
| `firmware_version` | text, 100 characters, optional |
| `supported_bands` | text, 200 characters, optional, not checked |
| `status` | `stock`, `active`, `retired` |

The IMEISV (16 digits) is derived from the first 14 digits of the IMEI and the software version number and is shown, not entered, because the two "shall duplicate" the same TAC and serial number (TS 23.003 clause 6.3).

**SimSlot**: a place in a modem that holds a card or a chip. `modem` (FK to `CellularModem`, CASCADE); `position` (1 or higher, unique per modem); `kind` (`removable`, `embedded`; default `removable`); `role` (`primary`, `backup`; default `primary`).

**SimCard**: a removable UICC with one ICCID.

| Field | Type and values |
| --- | --- |
| `slot` | one-to-one to `SimSlot`, SET_NULL, optional; empty for a card in stock |
| `form_factor` | `id-1`, `plug-in` (2FF), `mini` (3FF), `4ff`, optional; the four formats of a removable UICC in ETSI TS 102 221 clause 4 |
| `tenant` | FK to `tenancy.Tenant`, PROTECT, optional |
| `status` | `stock`, `active`, `suspended`, `retired` |

A card has no ICCID column. It carries exactly one `SimProfile`, which holds the ICCID, so a card in stock is found by its ICCID like any other. `iccid` and `legacy_format` are input fields of the card in the UI form, the CSV import and the REST serializer. On the model they are properties with a setter. `SimCard.clean()` runs `full_clean()` on the profile that will be saved, so rule 3 and the uniqueness of the ICCID are reported on `iccid`; `save()` creates or updates that profile in the same database transaction. A new card without an ICCID is refused; an edit that does not mention the ICCID leaves the profile as it is.

**Euicc**: an embedded or removable eUICC chip.

| Field | Type and values |
| --- | --- |
| `eid` | 32 digits, unique |
| `slot` | one-to-one to `SimSlot`, SET_NULL, optional |
| `removable` | boolean, default false |
| `mep_mode` | empty, `mep-a1`, `mep-a2`, `mep-b`: the options for Multiple Enabled Profiles of SGP.22 section 2.12. Empty means that one profile at a time can be enabled |
| `esim_ports` | the number of eSIM ports, port 0 included, 2 or higher, optional; set together with `mep_mode` |
| `tenant` | FK to `tenancy.Tenant`, PROTECT, optional |
| `status` | `stock`, `active`, `retired` |

The mode in use is agreed between the device and the chip at start-up (the MANAGE LSI command, SGP.22 section 3.4.1.1). It is a property of the pair, so the operator enters it from the device's own output; it is not looked up.

**EuiccManager**: an IoT remote manager (eIM) of an eUICC, from `EimConfigurationData` of SGP.32. `euicc` (FK to `Euicc`, CASCADE); `eim_id` (1 to 128 characters, unique per eUICC); `eim_fqdn` (host name, optional); `eim_id_type` (`oid`, `fqdn`, `proprietary`, optional). The eIM's keys, certificates, counter and association token are not recorded.

### Profiles and subscriptions

**SimProfile**: the object an ICCID identifies.

| Field | Type and values |
| --- | --- |
| `iccid` | 19 digits, or 1 to 20 with `legacy_format`; unique among profiles whose `status` is not `deleted` |
| `legacy_format` | boolean, default false; for an ICCID issued before E.118 (09/2025) fixed 19 digits |
| `card` | one-to-one to `SimCard`, CASCADE, optional |
| `euicc` | FK to `Euicc`, CASCADE, optional; exactly one of `card` and `euicc` is set |
| `status` | `planned`, `installed`, `deleted`: the state of the record. The record of a deleted profile is kept as long as its eUICC is recorded |
| `deleted_on` | date; set when `status` becomes `deleted` (today, unless entered), otherwise empty |
| `state` | `enabled`, `disabled`, the values of `ProfileState` (SGP.22 section 5.7.15); set only on an installed profile of an eUICC, where it is required |
| `profile_class` | `test`, `provisioning`, `operational`, the values of `ProfileClass`, optional |
| `nickname`, `service_provider_name`, `profile_name` | text, optional, up to 64, 32 and 64 characters |
| `profile_owner_mcc`, `profile_owner_mnc` | 3 digits; 2 or 3 digits; optional, set together |
| `gid1`, `gid2` | hexadecimal strings with an even number of digits, optional |
| `enabled_on_esim_port` | 0 or higher, optional; rule 10 |
| `fallback_allowed`, `fallback` | booleans, default false: the `fallbackAllowed` flag and the Fallback Attribute of SGP.32 |
| `smdp_address` | host name, optional; the SM-DP+ the profile was or will be downloaded from |
| `activation_code_issued` | boolean, default false; the code itself is not stored |

For the profile of a card, `status` is always `installed`, `state`, `enabled_on_esim_port`, `fallback_allowed` and `fallback` stay empty or false, and the card's own `status` stands for it. All elements of `ProfileInfo` are optional in SGP.22, so a record needs only its `iccid`.

A deleted profile keeps its ICCID but frees it: in a device change without a new ICCID, the SM-DP+ prepares the same profile again for the new device (SGP.22 section 3.11.1, step 15), so the same number can return on another eUICC.

**MobileSubscription**: what the carrier bills. It takes `ContactsMixin`.

| Field | Type and values |
| --- | --- |
| `name` | text, 100 characters; unique per provider; the carrier's reference or the operator's own label |
| `profile` | FK to `SimProfile`, SET_NULL, optional; empty for a subscription not yet assigned |
| `imsi` | up to 15 digits, optional; when set, unique among subscriptions that are not `terminated` |
| `mnc_length` | 2 or 3, required with `imsi`; the length depends on the country code and cannot be derived from the digits |
| `nai` | text, 255 characters, optional; the network specific identifier of a 5G subscription without an IMSI, in the form `username@realm` (TS 23.003 clauses 2.2A and 28.7.2); when set, unique, ignoring case, among subscriptions that are not `terminated` |
| `msisdn` | up to 15 digits, optional |
| `provider` | FK to `circuits.Provider`, PROTECT |
| `provider_account` | FK to `circuits.ProviderAccount`, PROTECT, optional |
| `circuit` | FK to `circuits.Circuit`, SET_NULL, optional; for operators who also record the service as a circuit |
| `data_plan` | FK to `DataPlan`, PROTECT, optional |
| `access_point_names` | many-to-many to `AccessPointName`, optional |
| `static_address` | FK to `ipam.IPAddress`, SET_NULL, optional |
| `tenant` | FK to `tenancy.Tenant`, PROTECT, optional |
| `status` | `ordered`, `active`, `suspended`, `terminated` |
| `contract_start`, `contract_end` | dates, optional; the start is not after the end |
| `secret_reference` | text, 255 characters, optional; a pointer to a secrets manager, never a secret |

`profile` is a plain foreign key and not one-to-one, because a profile may hold several USIM applications, each with its own IMSI (SGP.22 section 2.4a.1.2), and because a terminated subscription may stay on record beside its successor. A second live subscription on one profile is shown as a finding. A subscription has no site field: reports take the site from the device whose modem holds the profile.

**DataPlan**: `provider` (FK to `circuits.Provider`, PROTECT); `name` (100 characters, unique per provider); `allowance_mb` (0 or higher, optional; empty means unlimited or not stated); `allowance_period` (`day`, `month`, `year`; required with `allowance_mb`); `pooled` and `roaming_allowed` (booleans, default false). These fields come from no standard; they are the plugin's own.

**AccessPointName**: `provider` (FK to `circuits.Provider`, PROTECT); `network_identifier` (text, 63 characters); `operator_identifier` (text, 100 characters, optional); `address_family` (`ipv4`, `ipv6`, `ipv4v6`; default `ipv4v6`; the plugin's own list); `vrf` (FK to `ipam.VRF`, SET_NULL, optional). The pair of identifiers is unique per provider, ignoring case. In 5G the Data Network Name "is equivalent to an APN" (TS 23.003 clause 9A), so one model serves both.

### Satellite and out-of-band

**SatelliteTerminal**: a terminal that has no SIM; one that takes a SIM is a `CellularModem`.

- `device` (FK to `dcim.Device`, CASCADE), `interface` (one-to-one to `dcim.Interface`, SET_NULL, optional), `provider` (FK to `circuits.Provider`, PROTECT).
- `service_identifier`: text, 100 characters, unique per provider. It is the operator's own identifier for the terminal or service. Its form differs by operator and no public standard for it was found, so it is stored without a check.
- `e164_number`: up to 15 digits, optional. `subscription_reference`: text, 100 characters, optional, not checked.
- `status`: `stock`, `active`, `retired`.

**OutOfBandPath**: one way to reach a device when its normal path is down.

- `device`: FK to `dcim.Device`, CASCADE: the device reached.
- `modem` (FK to `CellularModem`, CASCADE) or `satellite_terminal` (FK to `SatelliteTerminal`, CASCADE), both optional; exactly one is set.
- `console_server_port`: FK to `dcim.ConsoleServerPort`, SET_NULL, optional; for a modem that sits in a console server.
- `management_address`: FK to `ipam.IPAddress`, SET_NULL, optional.
- `priority`: 1 or higher, default 1, lower is tried first; `last_tested`: date, optional; `status`: `planned`, `active`, `retired`.

The page of a path shows whether `management_address` equals the device's `oob_ip`; the two may differ.

### Secrets

**The plugin has no field for any of the values below, and none of them is meant to be stored.** It refuses them where their form can be recognised (rule 16), which is not everywhere.

| Value | What it is | Source |
| --- | --- | --- |
| Ki, also written K | the subscriber key held in the SIM and by the carrier, on which the authentication of the subscription rests | ETSI TS 135 206, section 2.3 |
| OP and OPc | the operator value and the value derived from it and K, used with K in every authentication | ETSI TS 135 206, sections 2.3 and 4.1 |
| PIN | the code that unlocks the card | ETSI TS 102 221, clause 11.1.9 |
| PUK, "UNBLOCK PIN" in the standard | the code that resets a blocked PIN | ETSI TS 102 221, clause 11.1.13 |
| Activation code | the text or QR code for downloading a profile. Its token is the MatchingID, by which the SM-DP+ finds the pending download order | SGP.22, sections 3.1.3 and 4.1 |
| Confirmation code | the second code some downloads require | SGP.22, section 4.7 |
| APN user name and password | the login to a private APN | carrier's own |
| Keys and association token of an eIM | the credentials of remote profile management | SGP.32, section 2.11.1.1.1 |

The reason is how NetBox works: every field of a model is written to the change log, which keeps old values for the retention period, and is readable through the REST API and exports. Such values belong in a secrets manager or stay in the carrier's portal, and `secret_reference` holds a path or URL to that place.

What rule 16 does and does not do:

- *Refused in every text field of the plugin's models:* a complete activation code.
- *Refused in `secret_reference`:* a segment with the form of a PIN, a PUK or a key, and a URL with a login or a query.
- *Not caught:* a PIN, PUK, Ki, OPc, password, confirmation code or bare MatchingID typed into any other text field; a password, token or MatchingID, or a key written with hyphens, as a segment of `secret_reference`; and anything in a journal entry, a tag or a custom field, which are not fields of these models.

The forms say this beside `comments` and `secret_reference`. A secret that was saved by mistake stays in the change log after it is removed from the field, so it has to be replaced at its source.

ICCID, EID, IMEI, IMSI and MSISDN are identifiers, not secrets, and are stored because the inventory is about them. They can point to a person, so the documentation tells the operator to grant view permission on these models deliberately.

## Rules enforced on save

The rules sit in each model's `clean()`, so the UI form, CSV import and the REST API refuse the same input. Two parts sit in signal receivers that raise `AbortRequest`, and rules 8 and 15 name them. A value that a rule completes, strips or empties is set in `save()`, and `clean()` applies the same step first (common design rule 12), so all ways in store the same value. For that reason the digit checks of rules 1 and 3 sit in `clean()` and not in field validators, which would refuse the shorter or longer entry before it is put right. The uniqueness stated in the data model is also a database constraint. Conditions that are shown and not refused are listed under "Findings".

**Identifiers**

1. **IMEI.** 15 decimal digits. The last digit equals the check digit computed over the first 14 by the three steps of TS 23.003 Annex B.2; the example of Annex B.3 (26053179311383, check digit 7) is a test case. A 14-digit entry is completed with the computed digit on save. A 15-digit value whose last digit is not the check digit is refused; that includes an IMEI copied from network records with the spare digit 0 of clause 6.2.1, unless its check digit happens to be 0. Such a number is entered as its first 14 digits.
2. **Software version number.** Exactly 2 decimal digits; 99 is refused, as it "is reserved for future use" (clauses 6.2.2, 6.3).
3. **ICCID.** 19 decimal digits, beginning with 89, the last digit being the Luhn check digit over the first 18 (E.118 section 6). The computation is the one of TS 23.003 Annex B.2, applied to 18 digits and doubling every second digit from the right, starting with the last of the 18. Test case: 891253836001000000 gives check digit 5. A profile flagged `legacy_format` holds 1 to 20 digits without further checks: the editions of E.118 from 1988 to 2006 give 19 characters as a maximum and not as a fixed length, and the ICCID file of the card has room for 20 digits (ETSI TS 102 221 clause 13.2). A trailing filler `F` copied from a card reader is removed on save.
4. **EID.** 32 decimal digits which, read as one integer, leave the remainder 1 on division by 97. SGP.22 section 4.3.1 states this for both assignment schemes, so an EID beginning with 89, from the older E.118-based scheme, is checked in the same way. The four examples of that section are test cases, among them 89001012012341234012345678901224.
5. **IMSI.** Decimal digits only, at most 15 (E.212 section 3.2; TS 23.003 clause 2.2). The first three digits are the MCC, the next `mnc_length` digits the MNC, and 1 to 10 digits remain for the MSIN (E.212 sections 3.3 to 3.5).
6. **MSISDN and other numbers.** `msisdn` and `e164_number` hold 1 to 15 decimal digits without a prefix (E.164 section 6.1). A subscription for packet data may have no MSISDN (TS 23.003 clause 3.1); the dummy value of fifteen zeros (clause 3.3) is refused.
7. **APN.** The Network Identifier consists of labels of letters, digits and hyphens, each beginning and ending with a letter or digit. It has at least one label and at most 63 octets when encoded (one length octet per label plus the label). It does not start with `rac`, `lac`, `sgsn` or `rnc`, does not end in `.gprs` and is not `*` (clauses 9.1, 9.1.1). An Operator Identifier is one of:
   - three labels of the same syntax, the last being `gprs` (clause 9.1.2); in the default form `mnc<MNC>.mcc<MCC>.gprs` both codes have 3 digits, a two-digit MNC being padded with a leading 0;
   - `nid<NID>.mnc<MNC>.mcc<MCC>.gprs`, for a standalone non-public network (clause 9A).

   Both identifiers together stay within 100 octets (clause 9.1).

**Cards, chips and profiles**

8. **Container.** A profile has exactly one of `card` and `euicc`, and neither can be changed afterwards. A card has exactly one profile, created and renumbered only through the card. A `pre_delete` receiver refuses the deletion of a card's profile unless the deletion started from an object or queryset of another model, such as the card. Django passes that origin to the receiver. The condition reads only the profile's own `card`, which NetBox does not empty first, and the views and the REST API run a delete in a transaction, so a refused delete leaves nothing changed.
9. **Slot.** A slot holds at most one card or one eUICC, never both. An eUICC that is not removable goes only into an `embedded` slot; a card or a removable eUICC goes only into a `removable` slot. The `kind` of a slot and the `removable` flag of an eUICC cannot be changed to break this. `mep_mode` and `esim_ports` are set together or not at all, and only on an eUICC that is not removable: "MEP is only defined for non-removable eUICCs" (SGP.22 section 3.4.1, NOTE 2).
10. **Enabled profiles.** On an eUICC whose `mep_mode` is empty, at most one installed profile is `enabled`, and no profile has a port. On an eUICC with `mep_mode` set and `esim_ports` = n, every enabled profile has `enabled_on_esim_port`, and no two share a port: "Each eSIM Port SHALL be assigned to at most one Enabled Profile at any point in time" (section 2.12). The port lies between 0 and n−1 for `mep-b`, and between 1 and n−1 for `mep-a1` and `mep-a2`, where port 0 is used by the chip's own management. The port of a profile that is not enabled is emptied on save. A change of `mep_mode` or `esim_ports` that the enabled profiles would then break is refused; they are disabled first. To switch from one profile to another, the first is disabled before the second is enabled.
11. **Profile status.** A profile on an eUICC starts as `planned` or `installed`. It moves to `deleted` from `planned`, or from `installed` when it is `disabled`; the eUICC refuses to delete an enabled profile (section 3.2.3, step 3). Both are judged by the stored record, so an enabled profile is disabled in one save and deleted in the next. `deleted` is final: a profile that returns is a new record. When the status is `deleted`, the save empties `state`, the port and `fallback`, and sets `deleted_on` to today if it is empty; with any other status it empties `deleted_on`.
12. **Fallback.** `fallback` may be set only on an installed profile of an eUICC, of class `operational`, with `fallback_allowed` true (SGP.32, definitions and section 3.4.6, step 4). At most one profile of an eUICC has it. On the chip, setting the attribute on a second profile takes it from the first when the first is disabled, and fails when the first is enabled (step 6). Here it is cleared on the first by hand in both cases, so that a save changes no other record.

**Subscriptions and placement**

13. **Subscription identity.** `imsi` and `nai` are never both set. A subscription with status `active` has one of them, at every save; with another status both may be empty, because the carrier assigns them after the order. `nai` has exactly one `@` with text on both sides. A subscription is not assigned to a profile whose status is `deleted`; a profile deleted later keeps the link, which is a finding.
14. **Placement.** The `module` and `interface` of a modem and the `interface` of a satellite terminal belong to its `device`. An interface is given to one modem or one satellite terminal, not to both. The modem's interface type is one of `gsm`, `cdma`, `lte`, `4g`, `5g`. The type of a satellite terminal's interface is not checked, because core has no satellite type.
15. **One provider.** The provider of `provider_account`, `data_plan` and `circuit` equals the subscription's provider. For `access_point_names` this is checked by a receiver on `m2m_changed` (`pre_add`, from either side), because many-to-many links are written after the subscription is saved. The `provider` of a data plan or access point name cannot change while a subscription uses it.
16. **Recognisable secrets.** What is refused is a form, not a meaning:
    - *Every text field* of the eleven models, `description` and `comments` included, refuses a value that contains an activation code: `LPA:1$` in any case, or `1$`, a host name of at least two labels and `$` (SGP.22 section 4.1).
    - `smdp_address` and `eim_fqdn` are host names of at least two labels, the last of which is not all digits.
    - `secret_reference` is a path or a URL. It has no white space and no `$`, and contains at least one `/`; a URL has no user name, password, query or fragment. No segment of the path consists of 1 to 8 digits, the length of a PIN or PUK, or of 32 or 64 hexadecimal digits with at least one letter, the length of a key; a leading `0x` and the separator `:` are ignored in this test. An ICCID, an EID or a UUID with hyphens is accepted as a segment. A secrets manager that numbers its entries with up to 8 digits needs a named path instead.
17. **Out-of-band path.** Exactly one of `modem` and `satellite_terminal` is set. A `console_server_port` belongs to the device that holds the modem or terminal. A path moves to `active` only when it can carry traffic. With a modem, the modem is `active` and one of its slots holds an `active` card, or an `active` eUICC with an enabled profile, whose profile has an `active` subscription. With a satellite terminal, the terminal is `active`. The check runs at that status change, because the related rows are created separately.

**Deletion.** Deleting a device deletes its modems, slots, satellite terminals and the out-of-band paths to or through it. Cards and chips are kept without a slot; their `status` is not changed. Deleting a card or an eUICC deletes its profiles; deleting a profile leaves its subscriptions without one. A provider, tenant, provider account or data plan that is in use cannot be deleted. An access point name in use can be deleted, which removes it from its subscriptions.

### Findings

Findings are computed when a page, the report or the API asks for them; they are not stored. They cover what a save cannot refuse, because it concerns two records entered one after the other or a later change of a core object.

| Finding | Condition |
| --- | --- |
| `imsi-owner-mismatch` | the profile has `profile_owner_mcc` and `profile_owner_mnc`, and the subscription's IMSI does not begin with them |
| `several-subscriptions` | a profile has more than one subscription that is not `terminated` |
| `profile-without-subscription` | an enabled profile, or the profile of an `active` card, has no `active` subscription |
| `subscription-on-deleted-profile` | a subscription that is not `terminated` names a profile with status `deleted` |
| `duplicate-msisdn` | two subscriptions that are not `terminated` have the same MSISDN |
| `provider-mismatch` | rule 15 no longer holds after the provider of an account, a circuit or the subscription was changed |
| `address-elsewhere` | the `static_address` is assigned to an interface other than that of the modem that holds the profile; not judged while the address, the profile or the modem has no interface |
| `placement-mismatch` | rule 14 no longer holds after a module, an interface or its type was changed |
| `path-not-usable` | an `active` out-of-band path no longer meets rule 17 |

## UI, API and integrations

- **Standard views:** list, detail, add, edit, CSV import, bulk edit and bulk delete for every model, with REST and GraphQL as the common design rules prescribe. Profiles of cards are left out of the profile add form and import. Identifiers and one-to-one links are not offered in bulk edit.
- **Device tab "Cellular":** the modems, slots, cards or chips, profiles and subscriptions of a device in one tree, its satellite terminals, and the out-of-band paths to it in order of priority.
- **Interface panel:** the provider and subscription behind a cellular interface.
- **Provider and tenant tabs:** subscriptions with plan, status and contract end.
- **Contract report:** *input:* a number of days from today (default 90, a chosen value) and optionally provider, tenant, site and status. *Output:* the subscriptions, except terminated ones, whose `contract_end` falls on or before that day, with device, site, plan and contacts; and, as separate lists, those without a `contract_end` and those without a profile. It is a list view with CSV export.
- **Findings report:** all findings, filtered by kind, provider, tenant and site, as a page and as a read-only REST endpoint that returns the kind, the object and a message. A user sees only findings on objects they may view.
- **Search:** by ICCID, EID, IMEI, IMSI, NAI, MSISDN and service identifier.
- **CSV import**, with the rules above reported per row. Related objects are named as follows:
  - a modem by `device` and `name`; a slot by `device`, `modem` and `position`; a satellite terminal by `provider` and `service_identifier`;
  - a card row carries `iccid` and `legacy_format`; a profile row names its eUICC by `eid`;
  - a subscription names its profile by `iccid`, which finds the one that is not deleted, its provider, account, plan and circuit as core does, and its access point names as a comma-separated list of network identifiers. A network identifier that is not unique for the provider is refused.

  Rows are imported in the order modem, satellite terminal, slot, card or eUICC, remote manager, profile, plan and access point name, subscription, path.
- **Not done:** no connection to a carrier portal, a router-management platform or a device. The plugin records the state of a profile; it does not download, enable, disable or delete profiles. Data used against the allowance is not stored; it belongs to monitoring.

## Design risks

- **Thin demand.** The recorded demand is one community thread with one upvote, which asks how to represent SIM cards once inventory items are removed, and one sister-project app. No regulatory driver is known. Prospective users should confirm that they want it before it is built.
- **A small alternative exists.** A custom object type, or a custom field on modules, may satisfy a team that needs only a list of ICCIDs; the reply in the community thread does exactly that. The plugin is worth building for what that lacks: the split between chip, profile and subscription, the identifier checks, and the contract and out-of-band views.
- **Core may move.** If request #20235 is accepted, circuits may reach wireless interfaces in core; `MobileSubscription.circuit` is optional so the plugin can follow.
- **Luhn source.** The text of ISO/IEC 7812-1, which E.118 names for the check digit, is sold and was not read. Rule 3 rests on TS 23.003 Annex B, which names the same ISO formula and prints its steps.
- **Older eSIM chips.** The profile fields follow SGP.22 version 3.1. Version 2.7, also in use, was not read; because only the ICCID is required, a chip that reports fewer elements can still be recorded.
- **Left out.** Synchronisation with carrier and router-management platforms, because each has its own interface and would be a separate product. The remaining `ProfileInfo` elements (icon, notification, policy, remote-management and enterprise configuration, profile size), which serve the operation of a profile and not its inventory. The 5G identifiers for fixed lines and cable (GLI and GCI), which do not identify a wireless subscription.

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

Read on 25 December 2026:

- GSMA SGP.22 version 3.1, sections 2.4a.1.2 (several USIM applications in one profile), 3.4.1.1 (the MANAGE LSI additions for MEP), 3.11.1 (device change), 4.3.1 and 4.3.1.1 (EID, both schemes, with examples).
- GSMA SGP.32 version 1.3, `EimConfigurationData` and section 3.4.6; GSMA SGP.29 version 1.1, the introduction and the note on EIDs that begin with 89.
- ITU-T E.118, the superseded editions of 11/1988, 08/1992, 07/1996, 02/2001 and 05/2006, for the length of the number: `https://www.itu.int/rec/T-REC-E.118`.
- ETSI TS 102 221 version 18.4.0 (2026-05), clauses 4, 11.1.9, 11.1.13 and 13.2: `https://www.etsi.org/deliver/etsi_ts/102200_102299/102221/18.04.00_60/ts_102221v180400p.pdf`.
- ETSI TS 135 206 version 19.0.0 (2025-10), sections 2.3 and 4.1: `https://www.etsi.org/deliver/etsi_ts/135200_135299/135206/19.00.00_60/ts_135206v190000p.pdf`.
- 3GPP TS 23.003 version 19.8.0, clauses 2.2A and 28.7.2.
- NetBox 4.7.6 source: `dcim/choices.py`, `circuits/models/providers.py`, `ipam/models/ip.py`, `netbox/models/features.py`, `netbox/api/serializers/base.py`, `core/signals.py` and the delete code of `netbox/views/generic/` and `netbox/api/viewsets/`; and Django's `db/models/deletion.py` as installed with it (the origin passed to `pre_delete`).

Not read: ISO/IEC 7812-1, which is sold; GSMA SGP.02 and SGP.22 version 2.7.
