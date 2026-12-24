# OPL-16. Regulated ICT asset and service-dependency register (`netbox-ict-register`)

- **Package:** `netbox-ict-register`
- **Status:** Proposal; nothing is built.
- **NetBox:** 4.7.6.

## Problem

Several regimes ask for the same three records: which business functions or services an organisation runs, which ICT assets and suppliers each depends on, and under which contracts the suppliers deliver. The EU's Digital Operational Resilience Act (DORA) fixes the supplier record as a register of information of fifteen templates with predefined columns and prescribes a list of facts to record for every ICT asset. The NIS2 implementing regulation asks its entity types for an asset inventory, a service list and a supplier registry. Two UK texts ask for comparable records without a field list. NetBox already holds sites, devices, virtual machines, clusters, services, circuits, providers, tenants and contacts. It has no business function, no contractual arrangement, no legal entity identified by LEI and no supply-chain rank.

The plugin adds the missing objects, joins them to the core objects, and writes the fifteen template tables in the regulation's column order. Which fields are mandatory under which regime, the closed code lists and the reporting dates are data rows, so a rule change is a data change.

**What this is and is not.** A register and a set of checks, not legal advice. Whether a regime applies and whether a function is critical or important are a person's decisions, which the plugin stores. It files nothing with an authority.

## Standards

- **Regulation (EU) 2022/2554 (DORA)**, applicable from 17 January 2025 (Art. 64). Art. 8(4): financial entities "shall map the configuration of the information assets and ICT assets and the links and interdependencies between the different information assets and ICT assets". Art. 8(6): inventories are maintained and updated periodically and at every major change. Art. 28(3): a register of information on all contractual arrangements on the use of ICT services provided by ICT third-party service providers, kept at entity, sub-consolidated and consolidated level; financial entities report at least yearly to the competent authorities on the number of new arrangements.
- **Commission Implementing Regulation (EU) 2024/2956** (templates of the register of information; OJ L, 2.12.2024). Art. 4(1): each template is "a table with a predefined number of columns and an indefinite number of rows". Art. 4(2): a data element holds one value, and a further valid value takes a further row. Art. 2: the direct provider has rank 1, a subcontractor a higher rank. Art. 3(5): providers that are legal persons are identified by a valid and active LEI or by the EUID. Art. 6(2): a consolidated register includes all financial entities and ICT intra-group service providers of the group. Annex I holds fifteen templates (B_01.01, B_01.02, B_01.03, B_02.01, B_02.02, B_02.03, B_03.01, B_03.02, B_03.03, B_04.01, B_05.01, B_05.02, B_06.01, B_07.01, B_99.01) with 102 columns in all; Annex II the licensed activities by type of entity; Annex III nineteen types of ICT services, S01 to S19; Annex IV the instruction for the value of total assets.
- **Corrigendum to 2024/2956** (OJ L, 2025/90725, 19.9.2025). It renumbers six columns of B_06.01 (0060 to 0110 become 0050 to 0100), replaces the code list of B_05.01.0020 by six plain values (LEI, EUID, CRN, VAT, PNR, NIN), corrects the heading of B_05.01.0090 and renumbers the third option of B_07.01.0110 from 7 to 3. This specification uses the corrected codes. B_99.01, which the corrigendum does not touch, still names the old code B_06.01.0110 (open question Q1).
- **Commission Delegated Regulation (EU) 2024/1774**, Art. 4(2)(b): the asset-management policy prescribes that records are kept of (i) the unique identifier of each ICT asset; (ii) its location, physical or logical; (iii) its classification; (iv) the identity of ICT asset owners; (v) the business functions or services supported; (vi) the ICT business continuity requirements, including recovery time and recovery point objectives; (vii) whether the asset can be or is exposed to external networks, including the internet; (viii) the links and interdependencies among ICT assets and the business functions using each asset; (ix) where applicable, the end dates of the provider's regular, extended and custom support services. Art. 4(2)(c) adds, for entities other than microenterprises, the records needed for a risk assessment of legacy ICT systems. Art. 5 holds no field list.
- **Decision ESA 2024 22** of the three European Supervisory Authorities (consolidated version of 22 January 2025), Arts. 4 and 5: competent authorities submit the registers to the ESAs every year by 31 March with reference date 31 December of the preceding year. The date binds competent authorities; the national windows for financial entities were not read (open question Q3).
- **Commission Implementing Regulation (EU) 2024/2690** (NIS2), which applies to eleven entity types (Art. 1), among them DNS, cloud computing, data centre, content delivery network, managed service, managed security service and trust service providers. Annex 12.4.1: "a complete, accurate, up-to-date and consistent inventory of their assets", with changes recorded "in a traceable manner"; 12.4.2: the list of operations and services, and the list of network and information systems and other associated assets supporting them; 12.4.3: a documented history of changes; 12.1.2(b): a classification level per asset based on confidentiality, integrity, authenticity and availability requirements; 5.2: a registry of direct suppliers and service providers with contact points and the ICT products, services and processes provided. Providers of public electronic communications networks and services are not named in Art. 1; Directive (EU) 2022/2555 covers them through national transposition, without an EU-level field list.
- **FCA Handbook, SYSC 15A** (UK). SYSC 15A.4.1R: "A firm must identify and document the people, processes, technology, facilities and information necessary to deliver each of its important business services." SYSC 15A.4.3R: a review on a material change to the business, the important business services or the impact tolerances, and in any event no later than one year after the last assessment. The rule prescribes no fields and no format (open question Q6).
- **Telecommunications Security Code of Practice, version 1.1** (UK, issued 14 July 2026), guidance for Tier 1 and Tier 2 public telecoms providers. Para 2.92: providers "shall maintain their own asset management records"; 2.95: records include equipment "out of mainline support, along with any limitations of any extended support contracts"; 2.98: providers "shall identify what equipment is in their exposed edge". The record measures M1.01, M4.03 and M8.05 were due by 31 March 2024 or 2025; M10.01 (records of third-party suppliers, their third parties and the major components) applies to all contracts by 31 March 2027. Section 3 groups the measures under eight deadlines from 31 March 2024 to 31 December 2029.

## Data model

All models extend `NetBoxModel`. No plugin field is named `owner`. In the NetBox 4.7.6 code, `circuits.Provider`, `dcim.Site`, `dcim.Region`, `virtualization.Cluster` and `tenancy.Tenant` carry `ContactsMixin`; neither `Site` nor `Region` has a country field; `dcim.DeviceType` has `end_of_life`; the parent of an `ipam.Service` is a device, a virtual machine or an FHRP group, and a service has no tenant.

Notation used below. "list: X" is a foreign key to `CodeListEntry`, limited to the entries of code list X, `PROTECT`. "Generic" is a `ContentType` plus an object id, limited to the types named by `limit_choices_to`. A date is a date field, a text a text field, a name or code a character field. Every field is required unless marked optional. The first version seeds the two DORA rule sets only; everything marked *(later)* is not in it.

### Rule data

**RuleSet**: one row per regime and version.

- `code`: character, unique with `valid_from`. Seeded: `EU-DORA-ROI` (the register, with the corrected column codes) and `EU-DORA-ASSET` (Art. 4(2)(b)). *(later)* `EU-NIS2-2690`, `UK-FCA-SYSC15A`, `UK-TSA-COP-1.1`.
- `name`, `jurisdiction`, `legal_basis`: character; `source_url`: URL; `valid_from`: date; `valid_to`: date, optional.
- `verified`: boolean, false when seeded; `verified_by`: FK `tenancy.Contact`, optional, `PROTECT`; `verified_on`: date, optional.

**RuleSetActivation**: which rule sets an organisation follows.

- `rule_set`: FK `RuleSet`, `PROTECT`.
- `tenant`: FK `tenancy.Tenant`, optional, `PROTECT`; empty means the whole installation.
- `active_from`: date; `active_to`: date, optional.
- Unique on (`rule_set`, `tenant`); at most one row per rule set with an empty tenant.
- The rule sets *in force* for an object on a date are those with an activation covering that date for the tenant of the object's legal entity, plus those activated for the installation. The legal entity is `BusinessFunction.entity`, `ArrangementService.using_entity`, `ArrangementUse.entity` or `AssetRecord.owning_entity`; an asset record without one uses the tenant of its device, virtual machine or cluster, or of a service's parent.

**CodeList**: `code` (character, unique), `name`, `rule_set` (FK `RuleSet`, optional, `PROTECT`), `official` (boolean: entries come from a legal text). **CodeListEntry**: `code_list` (FK, `CASCADE`), `value` (character, unique per list), `label`, `description` (text, optional), `sort_order` (integer), `valid_from`/`valid_to` (dates, optional).

Seeded from Annex I as corrected and Annex III: type of ICT services (S01 to S19); type of entity (the 24 options of B_01.02.0040); type of maintaining entity (the 22 options of B_01.01.0040, which lack "non-financial entity: ICT intra-group service provider" and "non-financial entity: other"); hierarchy in the group (5); type of arrangement (3); termination reason (6); data sensitiveness (3); level of reliance (4); provider code type (6); type of person (2); criticality assessment (3); impact of discontinuing (4); substitutability (4); reason for non-substitutability (3); reintegration (3); alternatives identified (3). Country (ISO 3166-1 alpha-2) and currency (ISO 4217) are lists of the same kind. Licensed activity and asset classification are lists the operator fills (open question Q5).

**FieldRequirement**: one row per column or recorded point.

- `rule_set`: FK, `PROTECT`; `column_code` (for example `B_02.02.0120`), `column_name`: character; `sort_order`: integer. Unique on (`rule_set`, `column_code`).
- `model`: character, a model of this plugin; then either `field` (a field of that model) or `check`, one of a fixed list for points that are not a field: `has_location`, `has_function_dependency`, `has_dependency`.
- `level`: choice `mandatory`, `optional`.
- `condition`: choice from a fixed vocabulary; `condition_field`: character, optional, used by `other_field_set`. The conditions and what each reads: `always`; `in_case_of_reporting` (the row is exported); `supports_critical_function` (the service's function has criticality "yes"); `stores_data`, `processes_data` (the booleans of `ArrangementService`); `terminated` (the arrangement's status); `rank_above_one`; `is_direct_provider` (rank 1); `not_ultimate_parent` (`hierarchy`); `is_financial_entity` (the entity's type occurs in the list of maintaining-entity types); `is_branch` (the `ArrangementUse` has a `branch`); `other_field_set`.
- Seeded with the 102 columns and their fill-in options as printed in Annex I, and with the nine points of Art. 4(2)(b), of which (ii), (v) and (viii) use the three checks. A new kind of condition or check needs code; which column carries which does not.

**RuleDeadline**: `rule_set` (FK, `PROTECT`), `name`, `due_month` and `due_day` (integers, optional), `due_date` (date, optional, for one-off dates), `reference_rule` (text), `addressee`, `source`. Seeded: the ESA date (31 March, reference date 31 December of the preceding year, addressee "competent authorities"). A national filing window is a row the administrator adds; the eight deadline groups of the UK code are *(later)*.

### The register of information

**LegalEntity**

- `tenant`: FK `tenancy.Tenant`, optional, unique, `PROTECT`.
- `lei`: character (20), optional, unique when set; `euid`: character, optional.
- `name`; `country` (list: country); `entity_type` (list: type of entity); `hierarchy` (list: hierarchy in the group).
- `parent_entity`: FK to self, optional, `PROTECT`.
- `integrated_on`, `deleted_on`: dates, optional; `currency` (list: currency, optional); `total_assets`: decimal, optional.

**EntityBranch**: `entity` (FK `LegalEntity`, `CASCADE`), `code` (character; unique with `entity`), `name`, `country` (list: country), `site` (FK `dcim.Site`, optional, `SET_NULL`).

**IctProvider** (with `ContactsMixin`; its contact assignments are the contact points of NIS2 Annex 5.2(a))

- `provider`: FK `circuits.Provider`, optional, unique when set, `SET_NULL`, so a carrier already in NetBox is one object.
- `group_entity`: FK `LegalEntity`, optional, `PROTECT`; set for an ICT intra-group provider.
- `identification_code`: character; `code_type` (list: provider code type); unique together.
- `additional_code`: character, optional; `additional_code_type` (list: provider code type, optional).
- `legal_name`; `latin_name` (optional); `person_type` (list: type of person); `headquarters_country` (list: country).
- `ultimate_parent`: FK to self, optional, `PROTECT`.
- `currency` (list: currency, optional); `annual_expense`: decimal, optional.

**BusinessFunction**

- `entity`: FK `LegalEntity`, `PROTECT`; `identifier`: character, unique with `entity`.
- `licensed_activity` (list: licensed activity); `name`; (`entity`, `licensed_activity`, `name`) unique; `description`: text, optional.
- `criticality` (list: criticality assessment); `criticality_reason`: character (300), optional; `last_assessed_on`: date, optional.
- `rto_hours`, `rpo_hours`: non-negative integers.
- `discontinuation_impact` (list: impact of discontinuing); `responsible_contact`: FK `tenancy.Contact`, optional, `PROTECT`.
- *(later)* `mapping_documented` (boolean), `mapping_gap_reason` (text). Under `UK-FCA-SYSC15A` the model is shown as "important business service"; under `EU-NIS2-2690` it is the list of operations and services of Annex 12.4.2(a).

**ContractualArrangement**

- `reference_number`: character, unique; `arrangement_type` (list: type of arrangement).
- `overarching`: FK to self, optional, `PROTECT`.
- `currency` (list: currency, optional); `annual_expense`: decimal, optional.
- `status`: choice `draft`, `active`, `terminated`, `expired`.
- `signing_entities` (many-to-many `LegalEntity`), `signing_providers` (many-to-many `IctProvider`), `intra_group_links` (many-to-many to self: the arrangement between the intra-group provider and its own direct provider).

**ArrangementUse**: `arrangement` (FK, `CASCADE`), `entity` (FK `LegalEntity`, `PROTECT`), `branch` (FK `EntityBranch`, optional, `PROTECT`); the three unique together.

**ArrangementService**: one ICT service under an arrangement for one using entity, provider and function.

- `arrangement`: FK, `CASCADE`; `using_entity` (FK `LegalEntity`), `provider` (FK `IctProvider`), `function` (FK `BusinessFunction`): each `PROTECT`; `service_type` (list: type of ICT services). The five are unique together.
- `start_date`: date; `end_date`: date, optional (empty for indefinite); `termination_reason` (list: termination reason, optional).
- `notice_days_entity`, `notice_days_provider`: non-negative integers, optional.
- `governing_law_country`, `provision_country` (list: country, optional).
- `stores_data`, `processes_data`: booleans, optional (empty means not answered).
- `data_sensitiveness` (list: data sensitiveness, optional); `reliance_level` (list: level of reliance, optional).

**ServiceDataLocation**: `service` (FK `ArrangementService`, `CASCADE`), `kind` (choice `storage`, `processing`), `country` (list: country), `derived` (boolean), `site` (FK `dcim.Site`, optional, `SET_NULL`: the site a derived row comes from). Unique on (`service`, `kind`, `country`, `derived`).

**SupplyChainLink**: `arrangement` (FK, `CASCADE`), `service_type` (list: type of ICT services), `provider` (FK `IctProvider`, `PROTECT`), `rank` (positive integer), `recipient` (FK `IctProvider`, optional, `PROTECT`; empty at rank 1). Unique on (`arrangement`, `service_type`, `provider`, `recipient`).

**ServiceAssessment**

- `arrangement`: FK, `CASCADE`; `provider`: FK `IctProvider`, `PROTECT`; `service_type` (list: type of ICT services); the three unique together.
- `substitutability` (list: substitutability), `non_substitutable_reason` (list: reason for non-substitutability), `reintegration` (list: reintegration), `discontinuation_impact` (list: impact of discontinuing), `alternatives_identified` (list: alternatives identified): all optional.
- `last_audit_on`: date, optional; `exit_plan`: boolean, optional; `alternative_providers`: text, optional.

**RegisterReport**: one register at one reference date.

- `maintainer`: FK `LegalEntity`, `PROTECT`; `rule_set`: FK `RuleSet`, `PROTECT` (the version the report is validated and exported with).
- `level`: choice `entity`, `sub_consolidated`, `consolidated`; `reference_date`, `reporting_date`: dates; unique on (`maintainer`, `level`, `reference_date`).
- `competent_authority`: character; `status`: choice `draft`, `validated`, `submitted`.
- `scope_entities`: many-to-many `LegalEntity`.
- `validation_result`, `frozen_rows`: JSON; the second holds the exported tables, stored at submission, so later deletions elsewhere never alter a submitted report.

**OptionDefinition**: the entity's own meaning of a closed-list option, one row of B_99.01. `report` (FK, `CASCADE`), `column_code` (character: a `FieldRequirement` of the report's rule set), `entry` (FK `CodeListEntry`, `PROTECT`), `definition` (text). Unique on (`report`, `column_code`, `entry`).

### Where each template column lives

"Key" marks a column that repeats another row's identifier and is written at export from the relation named.

| Template | Columns | Model and field |
| --- | --- | --- |
| B_01.01 | 0010 LEI, 0020 name, 0030 country, 0040 type | `RegisterReport.maintainer` → `LegalEntity.lei`, `name`, `country`, `entity_type` |
| B_01.01 | 0050 competent authority, 0060 date of the reporting | `RegisterReport.competent_authority`, `reporting_date` |
| B_01.02 | 0010 to 0050 LEI, name, country, type, hierarchy | `LegalEntity.lei`, `name`, `country`, `entity_type`, `hierarchy` |
| B_01.02 | 0060 LEI of direct parent | `LegalEntity.parent_entity.lei` |
| B_01.02 | 0070 date of last update | the latest `last_updated` among the entity and its branches, functions, uses and services (the plugin's reading of the instruction) |
| B_01.02 | 0080, 0090 integration, deletion | `integrated_on`, `deleted_on` (empty written as `9999-12-31`) |
| B_01.02 | 0100 currency, 0110 total assets | `currency`, `total_assets` |
| B_01.03 | 0010 branch code, 0020 head office LEI, 0030 name, 0040 country | `EntityBranch.code`, `entity.lei`, `name`, `country` |
| B_02.01 | 0010 reference number, 0020 type, 0030 overarching reference | `ContractualArrangement.reference_number`, `arrangement_type`, `overarching.reference_number` |
| B_02.01 | 0040 currency, 0050 annual expense | `currency`, `annual_expense` |
| B_02.02 | 0010 to 0050 | key: `ArrangementService.arrangement`, `using_entity.lei`, `provider` code and code type, `function.identifier` |
| B_02.02 | 0060 type of ICT services | `service_type` |
| B_02.02 | 0070 start, 0080 end, 0090 termination reason | `start_date`, `end_date` (empty written as `9999-12-31`), `termination_reason` |
| B_02.02 | 0100, 0110 notice periods | `notice_days_entity`, `notice_days_provider` |
| B_02.02 | 0120 governing law, 0130 country of provision | `governing_law_country`, `provision_country` |
| B_02.02 | 0140 storage of data | `stores_data` |
| B_02.02 | 0150 data at rest, 0160 processing | `ServiceDataLocation.country` with `kind` `storage` (when `stores_data`), `processing` (when `processes_data`) |
| B_02.02 | 0170 sensitiveness, 0180 reliance | `data_sensitiveness`, `reliance_level` |
| B_02.03 | 0010, 0020 | `ContractualArrangement.reference_number` and each of `intra_group_links` |
| B_03.01 | 0010, 0020 | arrangement and each of `signing_entities` (`lei`, else `euid`) |
| B_03.02 | 0010 to 0030 | arrangement and each of `signing_providers` (code, code type) |
| B_03.03 | 0010, 0020 | arrangement and each signing provider whose `group_entity` is set (`group_entity.lei`) |
| B_04.01 | 0010, 0020, 0040 | `ArrangementUse.arrangement`, `entity.lei`, `branch.code` |
| B_04.01 | 0030 nature of the entity | derived: branch set or not |
| B_05.01 | 0010 to 0040 | `IctProvider.identification_code`, `code_type`, `additional_code`, `additional_code_type` |
| B_05.01 | 0050 to 0080 | `legal_name`, `latin_name`, `person_type`, `headquarters_country` |
| B_05.01 | 0090, 0100 | `currency`, `annual_expense` |
| B_05.01 | 0110, 0120 | `ultimate_parent` code and code type (the provider's own when it has no parent) |
| B_05.02 | 0010 to 0040 | `SupplyChainLink.arrangement`, `service_type`, `provider` code and code type |
| B_05.02 | 0050 rank, 0060, 0070 recipient | `rank`, `recipient` code and code type |
| B_06.01 | 0010 to 0040 | `BusinessFunction.identifier`, `licensed_activity`, `name`, `entity.lei` |
| B_06.01 | 0050 to 0070 | `criticality`, `criticality_reason`, `last_assessed_on` |
| B_06.01 | 0080, 0090, 0100 | `rto_hours`, `rpo_hours`, `discontinuation_impact` |
| B_07.01 | 0010 to 0040 | key: `ServiceAssessment.arrangement`, `provider` code and code type, `service_type` |
| B_07.01 | 0050, 0060, 0070 | `substitutability`, `non_substitutable_reason`, `last_audit_on` (empty written as `9999-12-31`) |
| B_07.01 | 0080, 0090, 0100 | `exit_plan`, `reintegration`, `discontinuation_impact` |
| B_07.01 | 0110, 0120 | `alternatives_identified`, `alternative_providers` |
| B_99.01 | C0010 to C0040 | `OptionDefinition.column_code`, the column's name from its `FieldRequirement`, `entry`, `definition` |

### Assets and dependencies

**AssetRecord**: one per asset. `asset` is generic (`dcim.Device`, `virtualization.VirtualMachine`, `virtualization.Cluster`, `ipam.Service`), unique on type and id; deleting the asset deletes its record (in a `pre_delete` receiver, since the core models carry no reverse relation to it).

| Art. 4(2)(b) | Field or source |
| --- | --- |
| (i) unique identifier | `asset_identifier`: character, unique; pre-filled from the device's `asset_tag` where set |
| (ii) location | derived: a device's site, location and rack; a virtual machine's site, else its cluster's; a cluster's scope; a service's parent device or virtual machine. A service whose parent is an FHRP group has no derived location. Plus `logical_location`: text, optional |
| (iii) classification | `classification` (list: asset classification, optional) |
| (iv) asset owner | `owner_contact`: FK `tenancy.Contact`, optional, `PROTECT`; `owning_entity`: FK `LegalEntity`, optional, `PROTECT` |
| (v) functions supported | `Dependency` rows from a `BusinessFunction`, direct or through other assets |
| (vi) continuity requirements | `rto_hours`, `rpo_hours`: non-negative integers, optional |
| (vii) external exposure | `external_exposure`: choice `not_exposed`, `can_be_exposed`, `is_exposed`, optional |
| (viii) links and interdependencies | `Dependency` rows |
| (ix) support end dates | `regular_support_end`, `extended_support_end`, `custom_support_end`: dates, optional; `support_provider`: FK `IctProvider`, optional, `PROTECT`; `support_by_manufacturer`: boolean. The device type's core `end_of_life` is shown beside them |

Art. 4(2)(c) is covered by `legacy_system` (boolean) and `legacy_risk_note` (text, optional). *(later)* for the UK code, `out_of_mainline_support` (boolean) and `extended_support_limits` (text) follow para 2.95.

**Dependency**

- `source`: generic (`BusinessFunction`, `ArrangementService` or one of the four asset types); `target`: generic (the four asset types, `circuits.Circuit`, `dcim.Site`, `dcim.Location`, `dcim.PowerFeed`, `tenancy.Contact`, `ArrangementService`). Unique on source, target and `kind`. Deleting either end deletes the row (`pre_delete` receiver).
- `kind`: choice `depends_on`, `hosted_on`, `delivered_through`.
- `holds_data`: boolean, default false: the target stores the service's data at rest.
- `resource_kind`: choice `people`, `processes`, `technology`, `facilities`, `information` (the five words of SYSC 15A.4.1R), optional.
- `label`: character, optional, for a process or an information set that is no NetBox object; `note`: text, optional.

**LocationCountry**: `scope` (generic: `dcim.Region` or `dcim.Site`, unique), `country` (list: country). A site's country is its own row, else that of its nearest region ancestor that has one; `Region` is a tree (`NestedLtreeGroupModel`) (open question Q10).

**ProviderOffering** *(later)*: `provider` (FK `IctProvider`, `CASCADE`), `kind` (choice `product`, `service`, `process`), `name`, `manufacturer` (FK `dcim.Manufacturer`, optional, `SET_NULL`); the list of NIS2 Annex 5.2(b), which also holds the major components of the UK measure M10.01.

**AssetDesignation** *(later)*: `asset` (generic, the four asset types and `dcim.Interface`), `rule_set` (FK, `PROTECT`), `category` (a list of the rule set, for example the UK code's security critical function, network oversight function, exposed edge), `basis` (text).

## Rules enforced on save

Rules sit in each model's `clean()` unless the rule says otherwise. "Refused" means a `ValidationError`; "finding" means a line in a stored validation result that blocks the status change; "warning" blocks nothing. Checks that read related rows or many-to-many fields run at a status change, which is a save of an object that already exists, and again when a `RegisterReport` moves to `validated`; that report-level run uses the report's `rule_set`, stores its result in `validation_result` and is not a `clean()`.

1. **Identifiers have their printed form.** An LEI is 20 alphanumeric characters. An entity has `lei` or `euid`; an entity that maintains a report, is in its scope, uses a service or holds a function has `lei`. Check digits and the EUID's form are not verified (open question Q4).
2. **Provider code types.** A provider whose `person_type` is "legal person" has `code_type` LEI or EUID; CRN, VAT, PNR and NIN are accepted only for an individual acting in a business capacity. `additional_code` requires `additional_code_type`. The further instruction of the regulation's template, LEI only for legal persons not established in the Union, is not checked, because establishment is not recorded.
3. **Function identifiers.** `identifier` is the capital letter F followed by a natural number. It cannot change once a report holding it is `submitted`.
4. **Function facts.** An objective under one hour is stored as 1 and an undefined one as 0, as the template instructs. `criticality` "yes" or "no" requires `last_assessed_on`; with "assessment not performed" the date is empty and written as `9999-12-31`.
5. **Arrangement types.** A "subsequent or associated" arrangement names an `overarching` arrangement whose own type is "overarching"; the other two types name none; an arrangement is not its own overarching arrangement. A new arrangement is created as `draft`. When it moves to `active`: it has at least one signing entity and one signing provider, and it is not among its own `intra_group_links` (finding).
6. **Reference numbers are stable.** `reference_number` cannot change after a submitted report has carried it.
7. **Dates and termination.** On `ArrangementService`: `end_date` is not before `start_date`; `termination_reason` is refused while the arrangement's status is not `terminated`. When a `ContractualArrangement` moves to `terminated`, each of its services has a `termination_reason` and an `end_date`, which is then the termination date (finding). Where a renewal is foreseen, `end_date` holds the renewal date, as the template instructs; the plugin cannot check that.
8. **Conditional columns.** For every `FieldRequirement` row of a rule set in force whose condition holds, the field is filled or the check passes. With the seeded rows: an `ArrangementService` whose function has `criticality` "yes" carries both notice periods, the governing-law country, the country of provision, `stores_data` and `reliance_level`; `stores_data` true requires at least one `storage` location and, for a critical function, `data_sensitiveness`; `processes_data` true requires at least one `processing` location. Checked when the arrangement becomes `active`; a gap is a finding.
9. **Supply-chain rank.** Read from the saved arrangement: a link at rank 1 has no recipient and its provider is one of the arrangement's `signing_providers`. A link at rank n above 1 names a recipient that holds a link at rank n − 1 for the same arrangement and service type.
10. **Assessments exist where required.** Each combination of arrangement, provider and service type that supports a critical function has one `ServiceAssessment` (finding when the arrangement becomes `active`). "Not substitutable" or "highly complex substitutability" requires `non_substitutable_reason`. `alternative_providers` is filled only when `alternatives_identified` is "yes" (the plugin's rule; the template only allows the column after "Yes").
11. **Users of a service.** An `ArrangementUse.branch` belongs to its `entity`. Every `using_entity` of an `ArrangementService` has an `ArrangementUse` row for that arrangement.
12. **Entities.** `deleted_on` is not before `integrated_on`. `total_assets` requires `currency`. The parent chain has no loop. An entity whose `hierarchy` is not "ultimate parent" or "not part of a group" names a `parent_entity`; this is the plugin's reading of B_01.02.0050 and 0060 (open question Q2). The `entity_type` of a report's `maintainer` has a value in the list of maintaining-entity types (finding at validation).
13. **Providers.** The `ultimate_parent` chain has no loop. `annual_expense` requires `currency`. A provider that signs an arrangement has `annual_expense` (finding at validation).
14. **Derived data locations.** This is the plugin's design, not a requirement of the regulation, and it runs outside `clean()`. For each `delivered_through` dependency of an `ArrangementService` on a device, virtual machine, cluster, service, site or location, the plugin takes the site of the target and that site's country and writes a `processing` row with `derived = true`, and a `storage` row as well when the dependency has `holds_data`. The rows are recomputed in `post_save` and `post_delete` receivers of `Dependency` and `LocationCountry`, by a "recompute" action on the arrangement page, and at every report validation, which also picks up a device moved to another site. A hand-entered row stays beside a derived one and the page shows both. A target with no site (a service on an FHRP group, a cluster scoped to a region or site group) and a site without a country are findings, never a guessed country.
15. **Asset records.** The fields and checks of Art. 4(2)(b) are required as the `FieldRequirement` rows of the rule sets in force say; a gap is listed in the asset inventory view and is a finding at report validation. A support end date requires `support_provider` or `support_by_manufacturer`.
16. **Dependencies.** Source and target differ. A `BusinessFunction` source with `resource_kind` `people` targets a contact or carries a `label`; `processes` and `information` carry a `label`. `holds_data` is allowed only with `delivered_through`. A cycle among assets is a warning.
17. **Rule data stays coherent.** A `FieldRequirement` names an existing model and either one of its fields or a check of the list. Two rule sets with the same code do not overlap in validity; nor do two activations of one rule set for one tenant. An entry of an `official` list cannot be deleted while a record uses it: every foreign key to `CodeListEntry` is `PROTECT`. Every change to rule data writes a journal entry on the rule set, in `save()` and `delete()`. An `OptionDefinition`'s entry belongs to the code list of the field its `column_code` maps to.
18. **A submitted report is frozen.** A report moves to `validated` only with no finding, and its `rule_set` is in force for the maintainer on the reference date. Moving it to `submitted` stores the fifteen tables as exported; after that its fields cannot be edited, and it cannot be deleted (refused in `delete()`).
19. *(later)* **Objectives agree (warning).** An asset on which a critical function depends, with an `rto_hours` greater than the function's, is listed. No text read requires this check.
20. *(later)* **UK mapping is complete.** Under `UK-FCA-SYSC15A`, a function with `mapping_documented` has at least one dependency of each of the five resource kinds, or a `mapping_gap_reason`; a `last_assessed_on` older than one year is a warning (SYSC 15A.4.3R).
21. *(later)* **Support state.** `extended_support_end` on an asset with `out_of_mainline_support` requires `extended_support_limits` (para 2.95).

## UI, API and integrations

- **Function page:** the facts of B_06.01, the supporting arrangements and providers, and the dependency tree down to devices, circuits, sites and power feeds, with resources shared by several critical functions marked.
- **Arrangement page:** services, users, supply chain by rank, assessments, and entered and derived data locations.
- **Tabs on core objects:** an "ICT register" tab on devices, virtual machines, clusters and services (the asset record and the functions that depend on the object), and on `circuits.Provider` (the linked `IctProvider` and its arrangements).
- **Report page:** the validation result per template and column code, and the fifteen tables as CSV files in the regulation's column order, with dates as `yyyy-mm-dd`; each file names the rule set and version it was made with.
- **Asset inventory view:** the nine points of Art. 4(2)(b) per asset, filterable by missing point.
- **REST and GraphQL:** every model, nested brief objects, filters on entity, provider, service type, criticality, country and rank.
- **Import:** CSV import per model, so an existing spreadsheet register can be loaded template by template.

## First version and later

**First version:** `RuleSet`, `RuleSetActivation`, `CodeList`, `CodeListEntry`, `FieldRequirement` and `RuleDeadline` with the rows of `EU-DORA-ROI` and `EU-DORA-ASSET`; `LegalEntity`, `EntityBranch`, `IctProvider`, `BusinessFunction`, `ContractualArrangement`, `ArrangementUse`, `ArrangementService`, `ServiceDataLocation`, `SupplyChainLink`, `ServiceAssessment`, `RegisterReport`, `OptionDefinition`, `AssetRecord`, `Dependency`, `LocationCountry`; rules 1 to 18; the pages, tabs, views, API and import listed above; the CSV export of the fifteen tables.

**Later:**

- the rule sets `EU-NIS2-2690` (with `ProviderOffering`), `UK-FCA-SYSC15A` (with the two mapping fields and rule 20) and `UK-TSA-COP-1.1` (with `AssetDesignation`, the two support fields, rule 21 and a table of the code's measures with their deadlines);
- rule 19;
- a group view across entities;
- a copy of the change history that outlives NetBox's change-log retention;
- the xBRL-CSV filing package, once the taxonomy is read;
- plugin 8's AI system model as a further `Dependency` target when that plugin is installed.

**What the first version does not do, and why.**

- **No xBRL-CSV filing package.** The EBA's taxonomy and data point model for the register were not read (open question Q2). The first version writes plain CSV per template.
- **No national filing windows or portals.** Only the ESA-level date is seeded (open question Q3).
- **No licensed-activity code list.** Annex II points to other legal acts for the activities (open question Q5).
- **No NIS2 or UK rule rows.** The models can hold a NIS2 asset inventory and supplier list from the first version, but no NIS2 or UK requirement is checked. Only five of the UK code's measures were read word for word (open questions Q6 and Q7).
- **No zones.** NIS2 Annex 6.8.1 asks for segmentation into networks or zones; `netbox-ot` models zones and this plugin does not repeat it.
- **No long-term change history.** NIS2 Annex 12.4.3 asks for a documented history of changes. The first version relies on NetBox's change log, which deletes rows after `CHANGELOG_RETENTION` days (default 90), and shows a warning while that setting is not 0.

## Design risks

1. **A schema file can do part of this.** NetBox Labs' Custom Objects plugin exports object-type definitions as portable JSON schema documents, so a register schema can be shipped without a plugin. A schema file cannot give the cross-field rules, the columns derived from infrastructure, the dependency tree or the template export (open question Q9).
2. **The accepted file format is unknown.** A register that is complete here can still be rejected by a filing system for reasons the taxonomy holds and the regulation does not. One known case: how rows are formed when two columns of B_02.02 (data at rest and processing) each have several values is not stated in the text read; the first version writes one row per pair (open question Q2).
3. **Column codes moved once.** The corrigendum renumbered six columns. Column codes are therefore `FieldRequirement` data of a rule-set version (open question Q1).
4. **Derived countries can be incomplete.** Data replicated outside the modelled hosts is not seen. Derived rows are marked, and a person confirms the list before validation.
5. **Personal data.** A provider who is an individual may be identified by a passport or national identity number. Those fields need restricted object permissions; retention was not examined (open question Q8).
6. **Three meanings of "function".** A DORA function, a NIS2 operation or service and a UK important business service share one model. Whether one row may stand for two of them is the operator's decision.
7. **Rule data can drift from the law.** Seeded rows are `verified = false` until a named person confirms them.

### Where this data already lives

- `nbservice` holds services, applications, a generic assignment and a relation edge; its declared compatibility ends at NetBox 4.2.x, so it does not load on 4.7.
- `netbox-data-flows` (NetBox 4.7.1 to 4.7.99) holds applications and data flows.
- `netbox-service-canvas`, `netbox-dependencies` and `netbox-service-dependency-plugin` describe service or device dependencies; only their README files were read.
- `netbox-contract` (NetBox 4.7.0 and later) holds contracts, contract lines and invoices; `netbox-lifecycle` holds support contracts and end-of-sale, end-of-maintenance, end-of-security and end-of-support dates per hardware type.
- `netbox-inventory` holds assets with an asset tag and an owning tenant.
- `netbox-access-paths` holds access routes; its README names a NIS2 supplier questionnaire as its motive.
- NetBox Validation checks existing data against rules, with a NIS2/DORA pack of 21 rules, and adds no object types.

None of them holds a business function with recovery objectives, a contractual arrangement with the regulation's columns (supply-chain rank, countries of provision and of data location), legal entities by LEI, or an export in the template layout. Repository, topic, package-name, issue and discussion searches for "DORA", "NIS2" and "register of information" found no NetBox plugin for such a register; code search was not possible. NetBox core closed the request "New functionality: Business Systems" (#11213) as not planned.

## Sources

Read on 24 December 2026:

- Commission Implementing Regulation (EU) 2024/2956, Official Journal text, Articles 1 to 7 and Annexes I to IV in full: <http://publications.europa.eu/resource/celex/32024R2956> (ELI <https://eur-lex.europa.eu/eli/reg_impl/2024/2956/oj>).
- Corrigendum to 2024/2956, OJ L, 2025/90725, 19.9.2025, in full: <http://publications.europa.eu/resource/celex/32024R2956R%2801%29> (ELI <http://data.europa.eu/eli/reg_impl/2024/2956/corrigendum/2025-09-19/oj>).
- Commission Delegated Regulation (EU) 2024/1774, Articles 4 and 5: <http://publications.europa.eu/resource/celex/32024R1774>.
- Regulation (EU) 2022/2554, Articles 8, 28(3) and 64: <http://publications.europa.eu/resource/celex/32022R2554>.
- Commission Implementing Regulation (EU) 2024/2690, Article 1 and Annex points 5.2, 6.8, 12.1, 12.4: <http://publications.europa.eu/resource/celex/32024R2690>; Directive (EU) 2022/2555, Articles 2, 3, 21 and Annex I: <http://publications.europa.eu/resource/celex/32022L2555>.
- Decision ESA 2024 22, consolidated version of 22 January 2025: <https://www.esma.europa.eu/sites/default/files/2024-11/ESA_2024_22_Decision_on_reporting_of_information_for_CTPP_designation.pdf>.
- FCA Handbook, SYSC 15A.4 (15A.4.1R, 15A.4.2G, 15A.4.3R, as shown on 24 December 2026): <https://handbook.fca.org.uk/handbook/sysc15a/sysc15as4>.
- Telecommunications Security Code of Practice, version 1.1, paras 0.12, 0.14, 2.84, 2.92 to 2.98 and Section 3: <https://www.gov.uk/government/publications/revised-telecommunications-security-code-of-practice-2026-version-11/telecommunications-security-code-of-practice-2026-version-11>.
- NetBox v4.7.6 source, `circuits/models/providers.py`, `circuits/models/circuits.py`, `dcim/models/sites.py`, `dcim/models/devices.py`, `dcim/models/power.py`, `dcim/constants.py` (`LOCATION_SCOPE_TYPES`), `tenancy/models/tenants.py`, `tenancy/models/contacts.py`, `virtualization/models/virtualmachines.py`, `virtualization/models/clusters.py` (`Cluster(ContactsMixin, CachedScopeMixin, PrimaryModel)`), `ipam/constants.py` (`SERVICE_ASSIGNMENT_MODELS`): <https://github.com/netbox-community/netbox/tree/v4.7.6/netbox>; release notes of 4.7 (`end_of_life` on device types).
- Plugin repositories on GitHub (model files and README files of the plugins named above); <https://netboxlabs.com/docs/custom-objects/>, <https://netboxlabs.com/docs/validation/>.

## Open questions

Q1. Which column codes does the filing system expect after the corrigendum of 19 September 2025? The corrigendum renumbers B_06.01 but leaves B_99.01 naming "B_06.01.0110", the fill-in option of B_07.01.0060 naming "B_07.01.0041" and the instruction of B_02.01.0050 naming "B_01.02.0040" as the currency column. Reading the EBA data point model settles which codes the seeded `FieldRequirement` rows carry.

Q2. What do the EBA taxonomy, its validation rules and the ESAs' decision on the submission format require? None was read. It decides the xBRL-CSV package, how rows are formed when two columns have several values, the format of B_01.01.0050 (competent authority), what B_01.02.0060 holds for an entity without a parent undertaking, and whether further checks belong in rule 8.

Q3. Which filing windows and portals do the national competent authorities set for financial entities, and was Decision ESA 2024 22 amended after 22 January 2025? Neither was read. It decides the `RuleDeadline` rows beyond the ESA-level date.

Q4. What are the exact formats of the LEI check digits (ISO 17442) and of the EUID (Article 9 of Implementing Regulation (EU) 2021/1042)? Neither text was read. Reading them decides whether rule 1 can verify more than length and character set.

Q5. What is the closed list behind "Licenced activity" (B_06.01.0020)? Annex II names the legal acts that list the activities per type of entity, and "support functions" for the rest; the acts were not read. Reading them, or the taxonomy's list, decides whether the licensed-activity list can be seeded.

Q6. Do the PRA's operational-resilience rules ask for records beyond SYSC 15A.4.1R, and from which dates did the FCA rule's transitional provisions apply? The PRA rulebook and SYSC TP 10 were not read. It decides the content of the UK financial rule set.

Q7. What do the individual measures of the UK code say? Section 3's eight deadline groups were read, and five measures word for word (M1.01, M4.03, M8.05, M10.01, M16.04). Reading each measure decides the rows of the later measures table and of `AssetDesignation`.

Q8. Which retention and access rules apply to the personal identifiers of individual providers and to the change history NIS2 Annex 12.4.3 asks for? No retention period was read. Legal advice, including data-protection advice, is needed.

Q9. Do users want a plugin over a Custom Objects schema file with a rule pack? The plugin is worth building only for the cross-field rules, the derived columns, the dependency tree and the template export. Confirmation from prospective users settles it.

Q10. Should a site's country come from a plugin table (`LocationCountry`) or from a convention on the region tree? NetBox 4.7.6 has no country field on `Site` or `Region`. A look at how existing installations name their top-level regions settles the default.
