# OPL-16. Regulated ICT asset and service-dependency register (`netbox-ict-register`)

- Package: `netbox-ict-register`
- Status: Proposal; nothing is built
- NetBox: 4.7.6

## Problem

Two EU regimes ask for the same three records: which business functions or services an organisation runs, which ICT assets and suppliers each depends on, and under which contracts the suppliers deliver. The Digital Operational Resilience Act (DORA) fixes the supplier record as a register of information of fifteen templates with predefined columns, and prescribes a list of facts to record for every ICT asset. The NIS2 implementing regulation asks its entity types for an asset inventory, a list of operations and services and a registry of suppliers. NetBox already holds sites, devices, virtual machines, clusters, services, circuits, providers, tenants and contacts. It has no business function, no contractual arrangement, no legal entity identified by LEI and no supply-chain rank.

The plugin adds the missing objects, joins them to the core objects, checks them, and writes the fifteen tables in the regulation's columns and as the file package the European supervisory authorities describe. Which fields are mandatory, the closed code lists and the file codes are data rows, so most rule changes are data changes.

**What this is and is not.** A register and a set of checks, not legal advice. Whether a regime applies and whether a function is critical or important are a person's decisions, which the plugin stores. It files nothing with an authority.

## Standards

- **Regulation (EU) 2022/2554 (DORA)**, applicable from 17 January 2025 (Art. 64). Art. 8(1), (4) and (6): ICT-supported business functions and the assets supporting them are identified and documented, with their links and interdependencies, in inventories that are kept up to date. Art. 28(3): a register of information on all contractual arrangements on the use of ICT services, kept at entity, sub-consolidated and consolidated level.
- **Commission Implementing Regulation (EU) 2024/2956**, the templates of the register. Art. 4(2): a data element holds one value, and each further valid value takes a further row. Art. 2: the direct provider has rank 1, a subcontractor a higher rank. Art. 3(5): providers that are legal persons are identified by LEI or EUID. Art. 5(2): the register may hold additional information. Annex I holds fifteen templates with 102 columns; Annex II the licensed activities by type of entity; Annex III the ICT service types S01 to S19.
- **Corrigendum to 2024/2956** (OJ L, 2025/90725, 19.9.2025). It renumbers the columns of B_06.01, reduces B_05.01.0020 to six plain values, and corrects a heading and an option number. This design uses the corrected codes. They are the codes of the authorities' reporting package, which question and answer 2025_7313 tells entities to use.
- **Commission Delegated Regulation (EU) 2024/1774**, Art. 4(2)(b): the nine points to record for each ICT asset. They are listed under `AssetRecord`.
- **Material of the European supervisory authorities (ESAs)**, published by the EBA: the data model of the register (key and reference columns), the lists of possible values with their codes, the list of licensed activities, the checks applied on receipt, the instructions and sample for the plain-CSV package, the frequently asked questions of 28 March 2025, and the published questions and answers. Where the text says "data model", "FAQ" or "Q&A", it means these.
- **Decision ESA 2024 22**, consolidated version, Arts. 4 and 5: competent authorities send the registers to the ESAs by 31 March each year, with reference date 31 December of the year before. The dates for financial entities are set earlier by each competent authority, and the ESAs keep no list of them (FAQ 11 and 12).
- **Commission Implementing Regulation (EU) 2024/2690** (NIS2), for the entity types in its Art. 1, such as DNS, cloud, data centre and managed service providers. Annex point 5.2: a registry of direct suppliers with contact points and the ICT products, services and processes they provide. Point 12.1.2(b): a classification level for every asset. Point 12.4.2: the list of operations and services with their description, and the list of supporting systems and assets. Points 12.4.1 and 12.4.3: changes are recorded traceably and their history is documented. The legal basis is Directive (EU) 2022/2555, Art. 21(2)(d) and (i) and Art. 21(5). Other NIS2 entities follow national law, for which this design has no rows.

## Data model

The plugin has twenty-three models. All extend `NetBoxModel`; `IctProvider` also takes `ContactsMixin`.

Notation: "list: X" is a foreign key to `CodeListEntry`, `PROTECT`, limited to the entries of code list X. "Generic" is a `ContentType` plus an object id, limited to the types named. A field is required unless marked optional. Many fields that DORA makes mandatory are optional in the model, because the NIS2 records do not need them and because a register is filled in step by step; the checks report what is missing. In a uniqueness rule an empty value counts as a value (`nulls_distinct=False`), except where the text says "unique when set".

### Rule data

**RuleSet**: one row per regime and version.

- `code`: character; `valid_from`: date; unique together. `valid_to`: date, optional.
- `name`, `legal_basis`: character; `source_url`: URL.
- `kind`: `register` (its requirements are template columns) or `inventory` (its requirements are points of an object).
- `framework_code`, `module_code`: character; `entry_point`: URL. They go into the file package. Required for `register`, empty for `inventory`.
- `confirmed_by`: FK `tenancy.Contact`, optional, `PROTECT`; `confirmed_on`: date, optional. Set together, by the operator, when a person has compared the rows with the law. Empty when delivered.

Delivered rows:

| Code | Kind | Valid from | Content |
| --- | --- | --- | --- |
| `EU-DORA-ROI` | register | 2025-01-17 | the 102 columns of Annex I as corrected; framework code `DORA010100`, module `DORA`, entry point `http://www.eba.europa.eu/eu/fr/xbrl/crr/fws/dora/4.0/mod/dora.json` |
| `EU-DORA-ASSET` | inventory | 2025-01-17 | the nine points of 2024/1774 Art. 4(2)(b) |
| `EU-NIS2-2690` | inventory | 2024-11-07 | the points of 2024/2690 listed under `FieldRequirement` |

**RuleSetActivation**: which rule sets are followed.

- `rule_set`: FK `RuleSet`, `PROTECT`; `entity`: FK `LegalEntity`, optional, `CASCADE`. Empty means the whole installation.
- `active_from`: date; `active_to`: date, optional. `rule_set`, `entity` and `active_from` are unique together. No activation is delivered; the operator creates them.

A rule set is *in force* for an object on a date when the date lies in the validity of the rule set and in an activation that is for the whole installation or for the object's legal entity. That entity is `RegisterReport.maintainer`, `BusinessFunction.entity` or `AssetRecord.owning_entity`. For an `IctProvider` it is any entity that uses one of its services directly. An activation does not pass to subsidiaries. An object without an entity follows the activations for the whole installation only.

**CodeList**: `code` (character, unique), `name`, `source` (character), `official` (boolean, default false: the entries come from a legal text or the ESAs' lists).

**CodeListEntry**:

- `code_list`: FK `CodeList`, `CASCADE`; `value`: character; unique together. `label`: character; `description`: text, optional; `sort_order`: integer, default 0.
- `export_code`: character, optional: the code written into the file package.
- `selectable`: boolean, default true. False marks an entry that only the export writes.

Delivered lists. The entry values are the numbers or codes of the regulation; the export codes are those of the ESAs' list of 3 March 2025.

| List | Entries, with the export code |
| --- | --- |
| `entity_type` | the 24 options of B_01.02.0040. 1 `eba_CT:x12`, 2 `x300`, 3 `x301`, 4 `x302`, 5 `x599`, 6 `x303`, 7 `x310`, 8 `x304`, 9 `x643`, 10 `x305`, 11 `x306`, 12 `x307`, 13 `x639`, 14 `x308`, 15 `x309`, 16 `x320`, 17 `x311`, 18 `x312`, 19 `x313`, 20 `x314`, 21 `x315`, 22 `x316`, 23 `x317`, 24 `x318`. Entries 1 to 22 are the financial types |
| `hierarchy` | 1 ultimate parent `eba_RP:x53`; 2 parent of a sub-consolidated part `eba_RP:x551`; 3 subsidiary `eba_RP:x56`; 4 not part of a group `eba_RP:x21`; 5 outsourcing service provider `eba_RP:x210` |
| `arrangement_type` | 1 standalone `eba_CO:x1`; 2 overarching `eba_CO:x2`; 3 subsequent or associated `eba_CO:x3` |
| `service_type` | S01 to S19, `eba_TA:S01` to `eba_TA:S19` |
| `termination_reason` | 1 to 6, `eba_CO:x4` to `eba_CO:x9` in the same order |
| `sensitiveness` | 1 low `eba_ZZ:x791`; 2 medium `eba_ZZ:x792`; 3 high `eba_ZZ:x793` |
| `reliance` | 1 not significant `eba_ZZ:x794`; 2 low `eba_ZZ:x795`; 3 material `eba_ZZ:x796`; 4 full `eba_ZZ:x797` |
| `code_type` | LEI `eba_qCO:qx2000`; EUID `eba_qCO:qx2002`; CRN `eba_qCO:qx2003`; VAT `eba_qCO:qx2004`; PNR `eba_qCO:qx2005`; NIN `eba_qCO:qx2001` |
| `person_type` | 1 legal person `eba_CT:x212`; 2 individual acting in a business capacity `eba_CT:x213` |
| `criticality` | 1 yes `eba_BT:x28`; 2 no `eba_BT:x29`; 3 assessment not performed `eba_BT:x21` |
| `impact` | 1 low `eba_ZZ:x791`; 2 medium `eba_ZZ:x792`; 3 high `eba_ZZ:x793`; 4 assessment not performed `eba_ZZ:x799` |
| `substitutability` | 1 not substitutable `eba_ZZ:x959`; 2 highly complex `eba_ZZ:x960`; 3 medium complexity `eba_ZZ:x961`; 4 easily substitutable `eba_ZZ:x962` |
| `non_substitutable_reason` | 1 lack of alternatives `eba_ZZ:x963`; 2 difficult migration or reintegration `eba_ZZ:x964`; 3 both `eba_ZZ:x965` |
| `reintegration` | 1 easy `eba_ZZ:x798`; 2 difficult `eba_ZZ:x966`; 3 highly complex `eba_ZZ:x967`; `x0` not applicable `eba_ZZ:x0`, not selectable |
| `alternatives` | 1 yes `eba_BT:x28`; 2 no `eba_BT:x29`; 3 assessment not performed `eba_BT:x21` |
| `yes_no` | yes `eba_BT:x28`; no `eba_BT:x29`; written for boolean fields, not selectable |
| `branch_use` | 1 a branch `eba_ZZ:x838`; 2 not a branch `eba_ZZ:x839`; not selectable |
| `licensed_activity` | the 131 activities of the ESAs' list, the number of the code as the value, for example `x276` supporting function `eba_TA:x276` |
| `country` | the ISO 3166-1 alpha-2 codes of the ESAs' list, for example DE `eba_GA:DE`; `x28` other countries `eba_GA:x28`; `qx2007` not applicable `eba_GA:qx2007`, not selectable |
| `currency` | the ISO 4217 codes of the ESAs' list, for example EUR `eba_CU:EUR` |
| `asset_classification` | delivered empty and not official: neither regulation gives levels, so the operator enters its own |

Two entries need care. The ESAs' list has no entry labelled "National Identity Number"; it has "National code", and this design maps NIN to it as its own reading. The list of licensed activities lacks the non-life insurance classes 16 to 18; FAQ 122 names `eba_TA:x192` as a possible substitute.

**FieldRequirement**: one row per column or recorded point.

- `rule_set`: FK `RuleSet`, `CASCADE`; `code`: character, for example `B_02.02.0120`; unique together. `name`: character; `sort_order`: integer.
- `level`: `mandatory` or `optional`. An optional point is shown and never reported as missing.
- `condition`: choice, default `always`; `condition_column`: character, optional, used by `other_column_set` only.
- `model`, `field`, `check`: character, optional. Empty for a `register` rule set, whose columns the export knows by their code. For an `inventory` rule set, `model` and exactly one of `field` and `check` are set.

The conditions, for template rows only:

| Condition | True when |
| --- | --- |
| `always` | always; the only one allowed for an `inventory` rule set |
| `critical_function` | the function of the service has criticality "yes" |
| `stores_data`, `processes_data` | the boolean of the service is true |
| `stores_data_critical` | `stores_data` and `critical_function` |
| `ended` | the arrangement is `terminated` or `expired` |
| `subsequent_arrangement` | the arrangement type is 3 |
| `is_financial_entity` | the entity type is one of 1 to 22 |
| `is_branch` | the use row names a branch |
| `is_direct_provider` | the provider has a service of its own in the report |
| `extra_group_provider` | the provider has no `group_entity` |
| `rank_above_one` | the rank is above 1 |
| `not_substitutable` | the substitutability is 1 or 2 |
| `other_column_set` | the column named in `condition_column` is filled in the same row |

The delivered rows of the two inventory rule sets:

| Rule set | Code | Tests | Level |
| --- | --- | --- | --- |
| `EU-DORA-ASSET` | (i) identifier | `AssetRecord.asset_identifier` | mandatory |
| | (ii) location | check `has_location` | mandatory |
| | (iii) classification | `AssetRecord.classification` | mandatory |
| | (iv) owner | `AssetRecord.owner_contact` | mandatory |
| | (v) functions supported | check `has_function` | mandatory |
| | (vi) recovery time objective | `AssetRecord.rto_hours` | mandatory |
| | (vi) recovery point objective | `AssetRecord.rpo_hours` | mandatory |
| | (vii) external exposure | `AssetRecord.external_exposure` | mandatory |
| | (viii) links | check `has_dependency` | mandatory |
| | (ix) support end dates | `AssetRecord.regular_support_end` | optional: the text says "where applicable" |
| `EU-NIS2-2690` | 5.2(a) contact points | `IctProvider`, check `has_contact` | mandatory |
| | 5.2(b) products, services, processes | `IctProvider`, check `has_offering` | mandatory |
| | 12.1.2(b) classification level | `AssetRecord.classification` | mandatory |
| | 12.4.2(a) description of the operation or service | `BusinessFunction.description` | mandatory |
| | 12.4.2(b) supports an operation or service | `AssetRecord`, check `has_function` | mandatory |

The checks: `has_location` is true when the location of the asset can be derived (see `AssetRecord`) or `logical_location` is filled; `has_function` when at least one function reaches the asset (see `Dependency`); `has_dependency` when the asset is the source or target of a `Dependency`; `has_contact` when the provider, or the `circuits.Provider` it is linked to, has a contact assignment; `has_offering` when it has a `ProviderOffering` or provides an `ArrangementService`. The two rows for `IctProvider` are not tested on a provider that is named as subcontractor or ultimate parent and has neither an offering nor a service of its own, because point 5.2 covers direct suppliers. A new condition or check needs code; which row carries which does not.

### The register of information

**LegalEntity**

- `name`: character (255). `tenant`: FK `tenancy.Tenant`, optional, unique when set, `SET_NULL`.
- `lei`: character (20), optional, unique when set; `euid`: character (255), optional.
- `country` (list: country, optional); `entity_type` (list: entity_type, optional); `hierarchy` (list: hierarchy, optional).
- `parent_entity`: FK to self, optional, `PROTECT`: the direct parent undertaking.
- `integrated_on`, `deleted_on`: dates, optional.
- `currency` (list: currency, optional); `total_assets`: decimal (20, 2), optional, not negative.

**EntityBranch**, a branch outside the home country of its entity: `entity` (FK `LegalEntity`, `CASCADE`), `code` (character (255)), unique together; `name` (character (255)); `country` (list: country); `site` (FK `dcim.Site`, optional, `SET_NULL`).

**IctProvider**

- `legal_name`: character (255); `latin_name`: character (255), optional.
- `provider`: FK `circuits.Provider`, optional, unique when set, `SET_NULL`, so that a carrier already in NetBox is linked and not entered twice.
- `group_entity`: FK `LegalEntity`, optional, unique when set, `PROTECT`: set for an ICT intra-group service provider.
- `identification_code`: character (255), optional, unique when set, because the data model uses the code alone as the key; `code_type` (list: code_type, optional).
- `additional_code`: character (255), optional; `additional_code_type` (list: code_type, optional).
- `person_type` (list: person_type, optional); `headquarters_country` (list: country, optional).
- `ultimate_parent`: FK to self, optional, `PROTECT`; empty means that the provider is its own ultimate parent.

**ProviderExpense**: the yearly expense for one provider, as one register counts it. It is a model of its own because the same provider has a different total in the register of a subsidiary and in that of the group.

- `provider`: FK `IctProvider`, `CASCADE`; `maintainer`: FK `LegalEntity`, `CASCADE`; `level`: as in `RegisterReport`; the three unique together.
- `currency` (list: currency); `amount`: decimal (20, 2), not negative.

**ProviderOffering**: `provider` (FK `IctProvider`, `CASCADE`), `kind` (`product`, `service`, `process`), `name` (character (255)), the three unique together; `description` (text, optional). It lets a NIS2 supplier registry be kept without contractual arrangements.

**BusinessFunction**

- `entity`: FK `LegalEntity`, `PROTECT`; `identifier`: character (20); unique together.
- `name`: character (255); `licensed_activity` (list: licensed_activity, optional); (`entity`, `licensed_activity`, `name`) unique. A function that belongs to no licensed activity takes the entry `x276` supporting function; empty means "not answered". `description`: text, optional.
- `criticality` (list: criticality, optional); `criticality_reason`: character (300), optional; `last_assessed_on`: date, optional.
- `rto_hours`, `rpo_hours`: non-negative integers, optional. As in the template, 0 means "not defined" and 1 also stands for less than one hour. Empty means "not answered".
- `discontinuation_impact` (list: impact, optional); `responsible_contact`: FK `tenancy.Contact`, optional, `PROTECT`.

For a NIS2 entity a row is an entry in its list of operations and services.

**ContractualArrangement**

- `reference_number`: character (255), unique; `arrangement_type` (list: arrangement_type).
- `overarching`: FK to self, optional, `PROTECT`.
- `status`: `draft` (default), `active`, `terminated`, `expired`.
- `currency` (list: currency, optional); `annual_expense`: decimal (20, 2), optional, not negative.
- `intra_group_links`: many-to-many to self, not symmetrical, optional. A link names the arrangement between the intra-group provider of this arrangement and that provider's own direct provider.

**ArrangementSignatory**: `arrangement` (FK `ContractualArrangement`, `CASCADE`), `entity` (FK `LegalEntity`, optional, `PROTECT`), `provider` (FK `IctProvider`, optional, `PROTECT`); the three unique together. A row with `entity` is a signing entity, a row with `provider` a signing provider.

**ArrangementUse**: `arrangement` (FK `ContractualArrangement`, `CASCADE`), `entity` (FK `LegalEntity`, `PROTECT`), `branch` (FK `EntityBranch`, optional, `PROTECT`); the three unique together. An empty branch means that the entity itself uses the services.

**ArrangementService**: one ICT service under an arrangement for one using entity, direct provider and function.

- `arrangement`: FK, `CASCADE`; `using_entity`: FK `LegalEntity`, `PROTECT`; `provider`: FK `IctProvider`, `PROTECT`; `function`: FK `BusinessFunction`, `PROTECT`; `service_type` (list: service_type). The five are unique together.
- `start_date`: date; `end_date`: date, optional (empty for indefinite). As the template instructs, it holds the renewal date where a renewal is foreseen and the termination date after a termination.
- `termination_reason` (list: termination_reason, optional).
- `notice_days_entity`, `notice_days_provider`: non-negative integers, optional.
- `governing_law_country` (list: country, optional).
- `stores_data`, `processes_data`: booleans, optional (empty means not answered).
- `data_sensitiveness` (list: sensitiveness, optional); `reliance_level` (list: reliance, optional).

**ServiceLocation**: `service` (FK `ArrangementService`, `CASCADE`), `kind` (`provision`, `storage`, `processing`), `country` (list: country); the three unique together. A service may be provided from, and its data held in, several countries (FAQ 37 and 117).

**SupplyChainLink**: one subcontractor. The direct provider at rank 1 is not entered here; it is `ArrangementService.provider`.

- `arrangement`: FK, `CASCADE`; `service_type` (list: service_type); `provider`: FK `IctProvider`, `PROTECT`; `rank`: integer, 2 or higher; `recipient`: FK `IctProvider`, `PROTECT`, the provider that receives the subcontracted service. The five are unique together.

**ServiceAssessment**

- `arrangement`: FK, `CASCADE`; `provider`: FK `IctProvider`, `PROTECT`; `service_type` (list: service_type); the three unique together.
- `substitutability` (list: substitutability), `non_substitutable_reason` (list: non_substitutable_reason), `reintegration` (list: reintegration), `discontinuation_impact` (list: impact), `alternatives_identified` (list: alternatives): all optional.
- `last_audit_on`: date, optional (empty means no audit was performed); `exit_plan`: boolean, optional; `alternative_providers`: character (255), optional.

**OptionDefinition**: what an entity means by an option, for B_99.01.

- `entity`: FK `LegalEntity`, `CASCADE`: the maintainer; `option`: choice; unique together. `definition`: text.
- `option` is one of the nineteen rows R0010 to R0190 that Annex I prints: arrangement type (3), sensitiveness of data (3), impact of discontinuing the function (3), substitutability (4), reintegration (3) and impact of discontinuing the service (3).

**RegisterReport**: one register at one reference date.

- `maintainer`: FK `LegalEntity`, `PROTECT`; `rule_set`: FK `RuleSet` of kind `register`, `PROTECT`.
- `level`: `entity`, `sub_consolidated`, `consolidated`; `reference_date`: date; `revision`: positive integer, default 1. `maintainer`, `level`, `reference_date` and `revision` are unique together.
- `scope_entities`: many-to-many `LegalEntity`, optional. The maintainer always belongs to the scope and need not be entered; at level `entity` the field is ignored.
- `competent_authority`: character (255), optional; `reporting_date`: date, optional.
- `due_on`: date, optional: the date set by the operator's own competent authority. It is shown on the report and checked by nothing.
- `base_currency` (list: currency).
- `gap_statement`: text, optional: why the register is made final although mandatory values are missing.
- `status`: `draft` or `final`, default `draft`. Written only by the actions, and empty until then: `findings` (JSON), `checked_on` and `finalised_on` (date-times), `tables` (JSON), `package_name` (character). Forms, imports and the REST API show these fields and `status` read-only.

### Assets and dependencies

**AssetRecord**: one per ICT asset. Information assets that are no NetBox object are not recorded.

- `asset`: generic (`dcim.Device`, `virtualization.VirtualMachine`, `virtualization.Cluster`, `ipam.Service`), unique.
- `asset_identifier`: character (100), unique; the form offers the device's `asset_tag`.
- `logical_location`: text, optional. The physical location is derived and not stored: a device's site, location and rack; a virtual machine's site, else that of its cluster, else that of its device; the site of a cluster's scope; for a service that of its parent. A service on an FHRP group and a cluster scoped to a region or site group have no site.
- `classification` (list: asset_classification, optional).
- `owner_contact`: FK `tenancy.Contact`, optional, `PROTECT`; `owning_entity`: FK `LegalEntity`, optional, `PROTECT`.
- `rto_hours`, `rpo_hours`: non-negative integers, optional, with the meaning they have in `BusinessFunction`.
- `external_exposure`: `not_exposed`, `can_be_exposed`, `is_exposed`, optional.
- `regular_support_end`, `extended_support_end`, `custom_support_end`: dates, optional; `support_provider`: FK `IctProvider`, optional, `PROTECT`; `support_by_manufacturer`: boolean, default false. The device type's core `end_of_life` is shown beside them.
- `legacy_system`: boolean, default false; `legacy_risk_note`: text, optional. They support Art. 4(2)(c) of 2024/1774, which names no fields, so nothing checks them.

**Dependency**: the source depends on the target.

- `source`: generic (`BusinessFunction`, `ArrangementService` or one of the four asset types).
- `target`: generic (the four asset types, `circuits.Circuit`, `dcim.Site`, `dcim.Location`, `dcim.PowerFeed`, `ArrangementService`). Unique on source and target.
- `holds_data`: boolean, default false: the target stores the data of the contracted service at rest.
- `note`: text, optional.

A row whose source is an `ArrangementService` says through which infrastructure the contracted service is delivered. A function *reaches* an object when a chain of `Dependency` rows leads from the function to it; the chain also passes from a function to the `ArrangementService` rows that name it. An object already visited is not followed again, so a loop ends.

**LocationCountry**: `scope` (generic: `dcim.Region` or `dcim.Site`, unique), `country` (list: country). NetBox has no country field on either. The country of a site is its own row, else the row of the nearest region above it, else unknown. It is never guessed from a name.

## Rules enforced on save

The rules sit in each model's `clean()`, so the UI form, CSV import and the REST API refuse the same input. They refuse or accept; none of them fills, normalises or empties a field. They use only the row itself and rows that must exist before it. Everything that depends on rows created later, or on a many-to-many field, is a check of the next section.

**Rule data**

1. Two rule sets with the same code do not overlap in validity, and an end date is not before its start date; the same holds for the activations of one rule set for the same entity. The three file fields of a `RuleSet` are filled for kind `register` and empty for `inventory`; `confirmed_by` and `confirmed_on` are both filled or both empty. A `FieldRequirement` of an `inventory` rule set names `AssetRecord`, `BusinessFunction` or `IctProvider`, and an existing field or a check for that model. One of a `register` rule set has one of the 102 column codes.
2. `value` cannot be changed on an entry of an official list, and neither such an entry nor its list can be deleted, because the rules refer to them. An entry that is not selectable is refused in every field. Labels and export codes may be edited.

**Entities and providers**

3. An LEI has the form the authorities check: eighteen characters A–Z or 0–9 and two digits. An EUID begins with a two-letter country code and contains a dot between register and registration number (FAQ 45). LEI check digits are not calculated and no public register is asked, so a well-formed LEI can still be wrong. The rule applies to `lei`, `euid` and to provider codes of these two types.
4. `identification_code` and `code_type` are set together, and so are `additional_code` and `additional_code_type`. PNR and NIN are refused for a legal person.
5. The chain of `parent_entity` has no loop. An `ultimate_parent` is another provider that itself has none, and a provider named as ultimate parent cannot be given one.
6. `deleted_on` is not before `integrated_on`. An amount requires its currency. The country of a branch differs from that of its entity, also when the country of the entity is changed later.

**Functions**

7. `identifier` is the capital letter F followed by a natural number without leading zeros. It and `entity` cannot change while a final report holds the function.
8. Criticality "yes" or "no" requires `last_assessed_on`; with any other value a date is refused.

**Arrangements**

9. An arrangement of type 3 names an `overarching` arrangement of type 2; the other types name none. The type of an arrangement cannot change from 2 while others name it. `reference_number` cannot change while a final report holds it.
10. An `ArrangementSignatory` names either an entity or a provider, not both. The function of an `ArrangementService` belongs to its `using_entity`, and the branch of an `ArrangementUse` to its `entity`. The entity of a function or branch cannot change while such a row uses it.
11. `end_date` is not before `start_date`. `termination_reason` is accepted only when the arrangement is `terminated` or `expired`; the status is therefore changed first. An arrangement whose services carry a reason cannot go back to `draft` or `active`. The status changes to `terminated` or `expired` only when every service of the arrangement has an `end_date`, and a service of such an arrangement requires one. The order is therefore: end dates, status, reasons.
12. In a `SupplyChainLink`, provider and recipient differ. For the same arrangement and service type, the recipient at rank 2 is the provider of an `ArrangementService`, and at a higher rank the provider of a link one rank lower. Links are therefore entered in the order of their rank.
13. The provider of a `ServiceAssessment` provides the service type under that arrangement, directly or as a subcontractor. `non_substitutable_reason` is accepted only with substitutability 1 or 2, `alternative_providers` only with `alternatives_identified` "yes", and `reintegration` only for a provider outside the group.

**Reports**

14. `rule_set` is of kind `register`. `reporting_date` is not before `reference_date`. At most one report of the same maintainer, level and reference date is a draft. On a final report every change of a field of the model, `scope_entities` included, is refused, and so is its deletion; journal entries and tags remain possible.

**Assets and dependencies**

15. A support end date requires `support_provider` or `support_by_manufacturer`.
16. Source and target of a `Dependency` differ. An `ArrangementService` as source takes any target except another `ArrangementService`. As a target it is accepted only from an asset, because its function is already named in its own field. `holds_data` is accepted only with an `ArrangementService` as source.

**Deleting related objects.**

- *Refused by the database keys:* every use held in a `PROTECT` key. This includes an entity or provider that signs an arrangement, because the signatories are rows with such keys.
- *Refused by a `pre_delete` receiver* that raises `AbortRequest`: an entry of an official list, an official list, and a final report. The receiver looks only at the object itself and, for an entry, at its list. It does not look for uses in other rows, because NetBox may have emptied those before the receiver runs.
- *Allowed, and the link is emptied:* a tenant, a site named by a branch, and a `circuits.Provider`. The entity, branch or ICT provider stays. A deleted arrangement disappears from `intra_group_links`, and a deleted entity from `scope_entities`, also on a final report, whose `tables` still list it.
- *Allowed, and dependent rows go too:* when a device, virtual machine, cluster, service, circuit, site, region, location, power feed, function or contracted service is deleted, a `post_delete` receiver deletes the `AssetRecord`, `Dependency` and `LocationCountry` rows that point at it. It finds them by object type and id, which NetBox does not empty.
- Deleting a service or link on which a supply chain rests is allowed; the next check reports the broken chain. The tables of a final report never change, because it holds its own copy.

## Checks of a report

The action "check" builds the fifteen tables from the current data and stores the findings. A finding has a severity, a template and column, the object and a text.

- **Error**: the package would be refused on receipt or would contradict itself. The report cannot be made final.
- **Gap**: a mandatory value is missing or an instruction is not met. The authorities accept an empty mandatory value outside the key columns and report it as a quality issue (Q&A 2024_7285), so a report with gaps can be made final, but only with a `gap_statement`.
- **Warning**: blocks nothing.

**Which rows a report holds**

- The scope is the maintainer alone at level `entity`, and the maintainer plus `scope_entities` at the other levels. B_01.02 lists the scope and B_01.03 its branches.
- A service is included when its using entity is in the scope, its arrangement is not a draft, it started on or before the reference date and it has no end date before the reference date. FAQ 52 says that ended contracts are not reported; one that ended after the reference date is included.
- An arrangement is included when one of its services is. An arrangement that an included one names as overarching is included whatever its dates, because column B_02.01.0030 must refer to a row that exists. One named in `intra_group_links` is included too, unless it has services and all of them ended before the reference date; then the link is left out as well.
- The other templates follow from these: signatories, uses by entities in the scope, supply-chain links and functions of the included services; assessments whose arrangement and service type support a critical function; the providers named in any of them, with their ultimate parents.

**Errors**

1. The rule set is not in force for the maintainer on the reference date, or the maintainer's type is not a financial type.
2. An entity in the scope has no LEI, or an included provider has no identification code. The maintainer has no country, or the country "other countries", so that the file cannot be named.
3. The using entity of a service has no `ArrangementUse` for that arrangement.
4. Above level `entity`, an entity that signs an arrangement is outside the scope.
5. A supply chain is broken: among the included services and links, a link does not satisfy rule 12.
6. An arrangement links to itself, or names a draft arrangement as overarching or linked.
7. Two rows of a template have the same key.
8. A list entry used in the tables, or the base currency, has no `export_code`.

**Gaps**

9. A cell is empty although its `FieldRequirement` is mandatory and the condition holds. This is tested on the finished row, after the fill values of the next section. A country column that holds "not applicable" only because no `ServiceLocation` was entered counts as empty.
10. An included arrangement has no signing entity or no signing provider, or the provider of a service is not among its signing providers.
11. A legal person is identified by CRN or VAT. The regulation allows only LEI or EUID; FAQ 40 accepts another identifier in practice when a provider outside the Union has no LEI, and says it is flagged.
12. A service supporting a critical function has no `ServiceAssessment` for its direct provider, or, when that provider belongs to the group, has none for the first subcontractor outside the group in each entered chain.
13. An option of the nineteen occurs in the tables and the maintainer has no `OptionDefinition` for it.

**Warnings**

14. An active arrangement in the scope has only services that ended before the reference date, so it is left out; a renewal date may be out of date.
15. At level `entity`, an arrangement is signed by another entity than the maintainer.
16. The hierarchy does not fit the parent: a subsidiary or parent of a part without `parent_entity`, or an ultimate parent or an entity outside a group with one. A parent is outside the scope, so that B_01.02.0060 holds the entity's own LEI.
17. An intra-group provider signs an included arrangement and its `group_entity` is outside the scope.
18. An arrangement has `intra_group_links` but no signing provider of the group.
19. A text is longer than the 255 characters of the data model. The regulation itself allows 300 for the reasons of criticality.
20. The infrastructure points to a country that was not entered. For each `Dependency` of a service, the site of the target gives a country for `processing`, and with `holds_data` also for `storage`. The site is that of the asset (see `AssetRecord`), of the location or of the power feed's panel, or the site itself. A target without a site, or a site without a country, is named in a warning too. A circuit runs between places and gives no country and no warning.
21. The rule set has no `confirmed_by`.
22. The direct provider of an included service belongs to the group and no subcontractor outside the group is entered. B_05.02 asks for the first one, also when the function is not critical, but the provider may have none.

Not checked, because the needed fact is not recorded: whether a legal person outside the Union uses an EUID (only LEI is allowed there), whether an LEI is active, whether expenses are counted twice between an overarching and its subsequent arrangements, and whether every relevant subcontractor was entered beyond check 22.

## Export of a report

### Where each template column lives

"Key" marks a key column of the data model. "M" is mandatory, "O" optional; a condition is given in brackets. This table is the delivered content of `EU-DORA-ROI`.

| Template | Column | Source | Level |
| --- | --- | --- | --- |
| B_01.01 | 0010 (key), 0020, 0030, 0040 | maintainer: `lei`, `name`, `country`, `entity_type` | M |
| | 0050, 0060 | `competent_authority`, `reporting_date` | M |
| B_01.02 | 0010 (key), 0020 to 0050 | `lei`, `name`, `country`, `entity_type`, `hierarchy` | M |
| | 0060 | `parent_entity.lei`; the entity's own LEI when it has no parent (Q&A 2024_7278). It is written also when the parent is outside the scope: this is the design's decision, because the data model refers from this column to a row of B_01.02 | M |
| | 0070 | date of `last_updated` of the entity (FAQ 92) | M |
| | 0080, 0090 | `integrated_on`; `deleted_on`, empty written as 9999-12-31 | M |
| | 0100 | `currency` | M (`other_column_set` 0110) |
| | 0110 | `total_assets` | M (`is_financial_entity`) |
| B_01.03 | 0010 (key), 0020 (key), 0030, 0040 | `code`, `entity.lei`, `name`, `country` | M |
| B_02.01 | 0010 (key), 0020 | `reference_number`, `arrangement_type` | M |
| | 0030 | `overarching.reference_number`; for types 1 and 2 the text `Not Applicable` (FAQ 124) | M (`subsequent_arrangement`) |
| | 0040, 0050 | `currency`, `annual_expense` | M |
| B_02.02 | 0010, 0020, 0030, 0050, 0060 (keys) | `arrangement`, `using_entity.lei`, provider code, `function.identifier`, `service_type` | M |
| | 0040 | provider code type | M |
| | 0070, 0080 | `start_date`; `end_date`, empty written as 9999-12-31 | M |
| | 0090 | `termination_reason` | M (`ended`) |
| | 0100, 0110, 0120 | `notice_days_entity`, `notice_days_provider`, `governing_law_country` | M (`critical_function`) |
| | 0130 (key) | `ServiceLocation` of kind `provision`; "not applicable" when the function is not critical (Q&A 2024_7279) and, by this design's decision, when its criticality is not assessed | M (`critical_function`) |
| | 0140 | `stores_data` | M (`critical_function`) |
| | 0150 (key) | locations of kind `storage`; "not applicable" when `stores_data` is not true (Q&A 2024_7280) | M (`stores_data`) |
| | 0160 (key) | locations of kind `processing`; "not applicable" when `processes_data` is not true (Q&A 2024_7281) | M (`processes_data`) |
| | 0170 | `data_sensitiveness` | M (`stores_data_critical`) |
| | 0180 | `reliance_level` | M (`critical_function`) |
| B_02.03 | 0010, 0020 (keys) | the arrangement and each of its `intra_group_links` | M |
| B_03.01 | 0010, 0020 (keys) | the arrangement and the LEI of each signing entity. At level `entity` the maintainer's LEI, for the arrangements it uses, as the instruction of the template says | M |
| B_03.02 | 0010, 0020 (keys), 0030 | the arrangement and each signing provider: code, code type | M |
| B_03.03 | 0010, 0020 (keys) | the arrangement and the LEI of `group_entity` of each signing provider whose group entity is in the scope. Empty at level `entity` | M |
| B_04.01 | 0010, 0020 (keys) | `ArrangementUse`: arrangement, `entity.lei` | M |
| | 0030 | `branch_use` 1 or 2, from whether a branch is set | M |
| | 0040 (key) | `branch.code`; without a branch the text `Not Applicable` (Q&A 2024_7282) | M (`is_branch`) |
| B_05.01 | 0010 (key), 0020 | `identification_code`, `code_type` | M |
| | 0030 | `additional_code` | O |
| | 0040 | `additional_code_type` | M (`other_column_set` 0030) |
| | 0050, 0070, 0080 | `legal_name`, `person_type`, `headquarters_country` | M |
| | 0060 | `latin_name`; when it is empty and every letter of `legal_name` is Latin, `legal_name`, as the instruction says | M |
| | 0090 | `ProviderExpense.currency` for the maintainer and level | M (`other_column_set` 0100) |
| | 0100 | `ProviderExpense.amount` for the maintainer and level | M (`is_direct_provider`) |
| | 0110, 0120 | code and code type of `ultimate_parent`, else the provider's own | M |
| B_05.02 | 0010, 0020, 0030, 0050 (keys), 0040 | rank 1: one row per arrangement, service type and direct provider, from the included services; higher ranks: `SupplyChainLink` | M |
| | 0060 (key), 0070 | code and code type of the recipient; at rank 1 the provider's own (Q&A 2024_7284 for 0060; 0070 is filled the same way) | M (`rank_above_one`) |
| B_06.01 | 0010, 0040 (keys), 0020, 0030 | `identifier`, `entity.lei`, `licensed_activity`, `name` | M |
| | 0050 | `criticality` | M |
| | 0060 | `criticality_reason` | O |
| | 0070 | `last_assessed_on`; 9999-12-31 with "assessment not performed" | M |
| | 0080, 0090, 0100 | `rto_hours`, `rpo_hours`, `discontinuation_impact` | M |
| B_07.01 | 0010, 0020, 0040 (keys), 0030 | arrangement, provider code, `service_type`, code type | M |
| | 0050 | `substitutability` | M |
| | 0060 | `non_substitutable_reason` | M (`not_substitutable`) |
| | 0070, 0080 | `last_audit_on`, empty written as 9999-12-31; `exit_plan` | M |
| | 0090 | `reintegration`; "not applicable" for a provider of the group | M (`extra_group_provider`) |
| | 0100, 0110 | `discontinuation_impact`, `alternatives_identified` | M |
| | 0120 | `alternative_providers` | O |
| B_99.01 | C0010 to C0040 | column code, column name, option, `OptionDefinition.definition` | M |

C0010 holds the corrected column codes; the impact of discontinuing the function is therefore B_06.01.0100.

A service with several countries is written as one row for every combination of its provision, storage and processing countries, with all other columns repeated. The fill values come first: a kind that the table above writes as "not applicable" counts as that one value, whatever locations are entered. The authorities ask for a further row per value and for distinct keys (FAQ 36, 37 and 117) but do not say how several columns with several values combine; the combination is this design's decision.

### Files

- **Readable tables:** each table as a CSV file in the regulation's column order, with the full column codes and names as headings, the labels of the lists, and dates as `yyyy-mm-dd`. Available for a draft after a check, and for a final report.
- **File package**, for a final report only: a ZIP file as the ESAs describe it.
  - Name: `<LEI>.<IND or CON>_<country>_<framework_code>_<module_code>_<reference date>_<timestamp>.zip`. `IND` is written for level `entity`, `CON` for the other two. The country is that of the maintainer. The timestamp is the time the report was made final, `yyyymmddhhmmss` followed by `000`.
  - It holds one folder with the name of the file without `.zip`. In it, `META-INF/reportPackage.json` names the document type `https://xbrl.org/report-package/2023`, and `reports/report.json` names the document type `https://xbrl.org/2021/xbrl-csv` and extends the `entry_point` of the rule set.
  - `reports/parameters.csv` has the headings `name,value` and the rows `entityID` (`rs:<LEI>.<IND or CON>`), `refPeriod`, `baseCurrency` (`iso4217:<code>`), `decimalsInteger` (0) and `decimalsMonetary` (plugin setting, default -3 as in the ESAs' sample).
  - `reports/FilingIndicators.csv` has the headings `templateID,reported` and all fifteen templates with `true`, also the empty ones (check 808).
  - One file per template, `reports/b_01.01.csv` and so on, in lower case, with the headings `c0010`, `c0020` and so on. An empty table has only its headings. The files are UTF-8; list values are written as `export_code`, booleans as the codes of `yes_no`, amounts in units.
  - The sample has a further column that always holds `true`: `c0030` in B_02.03 and B_03.01, `c0031` in B_03.03. It is written as in the sample, although FAQ 35 says that it may be ignored, because at least one competent authority requires it.
  - B_99.01 is one row with the columns `c0010` to `c0190`, which hold the definitions of the options R0010 to R0190. It is not in the regulation's layout.

The plugin builds the package but does not run the authorities' taxonomy over it. The check on receipt remains with the authority.

## UI, API and integrations

- **Standard views:** list, detail, add, edit, CSV import, bulk edit and bulk delete for every model, with REST and GraphQL, nested brief objects, and filters on entity, provider, service type, criticality, country and rank. A final report is left out of bulk edit and bulk delete.
- **Report actions**, on the report page and in the REST API, for users with the change permission on reports:
  - *Check*: runs a background job on a draft and stores `findings` and `checked_on`. It refuses a final report.
  - *Make final*: runs a background job that checks again and, in the same database transaction, stores `tables`, `package_name` and the status. The job fails, the findings are stored and the report stays a draft when there is an error, or a gap without `gap_statement`. `tables` holds each cell as text and, for a list value, its export code at that time, so later changes to data or codes do not alter the report. It also keeps the file parameters and the ids of the functions and arrangements it holds, which rules 7 and 9 look up.
  - *New revision*: from a final report, creates a draft with the same fields and scope and the next free revision number, for a corrected filing. It refuses when a draft for the same maintainer, level and date exists.
  - *Download*: a readable table by template code, or the package.
- **Function page:** the facts of B_06.01, the supporting arrangements and providers, and the dependency tree down to devices, circuits, sites and power feeds. Objects reached by several critical functions are marked. Loops are named in a warning. An asset whose `rto_hours` or `rpo_hours` is greater than that of a critical function that reaches it is named in a warning, when the function's value is above 0; no text read requires this comparison.
- **Arrangement page:** services, users, supply chain by rank, assessments and service locations, with the countries the infrastructure points to (check 20). The action *Adopt countries*, also in the REST API for one service, creates the missing `ServiceLocation` rows a user has selected from that list. It never deletes a row and refuses a country that is not in the list.
- **Tabs on core objects:** an "ICT register" tab on devices, virtual machines, clusters and services with the asset record and the functions that reach the object, and on `circuits.Provider` with the linked `IctProvider` and its arrangements. Without a record the tab offers to create one.
- **Inventory view:** per asset, function and provider, the points of the `inventory` rule sets in force today, with a filter by missing point and a CSV export. A missing point is shown here only; it refuses nothing and does not touch a report. The view also counts the devices, virtual machines, clusters and services that have no `AssetRecord`. While `EU-NIS2-2690` is in force and NetBox's `CHANGELOG_RETENTION` is not 0, it says that the change history required by point 12.4.3 is deleted after that number of days.
- **Import:** NetBox's CSV import per model. Rows refer to an entity by `lei`, a provider by `identification_code`, an arrangement by `reference_number`, a list entry by `value`, and a function or branch by its code within the entity named in the same row. An object without such a code is referred to by its id. The order is: entities (parents first), branches, providers (ultimate parents first), expenses, functions, arrangements (overarching ones first), signatories, uses, services, locations, links by rank, assessments, definitions, asset records, countries of sites and regions, dependencies. `intra_group_links` are set by a second import of the arrangements as an update, once all of them exist. An asset, or the source, target or scope of a row, is given by object type and id. Arrangements that have already ended are imported with their final status, and their services with end date and reason.
- **Delivered rule data:** a migration creates the rule sets, lists and requirements. A later release adds missing rows and never overwrites a row that exists; changed codes are listed in its release notes.

## Design risks

- **The file format changes with the authorities' releases.** The codes and the entry point are those of reporting framework 4.0. The EBA's page for framework 4.2 says that its DORA version will not be used and will be replaced by version 4.3. De Nederlandsche Bank states that the taxonomy for the 2027 filing is unchanged. The operator confirms the values with its own competent authority before filing; a new release may need new `export_code` values, and a new column needs code.
- **Demand.** NetBox Labs' Custom Objects plugin can carry a register schema without a plugin. It cannot give the cross-field rules, the dependency tree, the checks or the file package. Whether users want that more than a schema file is not known.
- **Countries read from the infrastructure can be incomplete.** Data replicated outside the modelled hosts is not seen. The plugin therefore only points to a country and a person enters it.
- **Personal data.** An individual provider may be identified by a passport or national identity number. NetBox object permissions can limit who sees such providers, for example by `person_type`, but NetBox's change log keeps earlier values until its retention ends. The regulation sets no retention period, and FAQ 53 refers entities to their usual retention policies.
- **One model for two meanings.** A DORA function and a NIS2 operation or service share `BusinessFunction`. Whether one row may stand for both is the operator's decision.
- **Delivered rule data can contain mistakes or fall behind the law.** That is why a rule set names the person who confirmed it.
- **Left out:** the UK rules (FCA Handbook SYSC 15A and the Telecommunications Security Code of Practice). SYSC 15A.4.1R prescribes no fields that a rule could check, and the code is a catalogue of security measures, which is a separate product. AI systems are not a dependency target. Network segmentation, which NIS2 Annex point 6.8 asks for, is a subject of its own.

### Where this data already lives

- `nbservice` holds services, applications, a generic assignment and a relation edge; its declared compatibility ends at NetBox 4.2.x, so it does not load on 4.7.
- `netbox-data-flows` (NetBox 4.7.1 to 4.7.99) holds applications and data flows.
- `netbox-service-canvas`, `netbox-dependencies` and `netbox-service-dependency-plugin` describe service or device dependencies according to their README files.
- `netbox-contract` (NetBox 4.7.0 and later) holds contracts, contract lines and invoices; `netbox-lifecycle` holds support contracts and end-of-sale, end-of-maintenance, end-of-security and end-of-support dates per hardware type.
- `netbox-inventory` holds assets with an asset tag and an owning tenant.
- `netbox-access-paths` holds access routes; its README names a NIS2 supplier questionnaire as its motive.
- NetBox Validation checks existing data against rules, with a NIS2/DORA pack of 21 rules, and adds no object types.

None of them holds a business function with recovery objectives, a contractual arrangement with the regulation's columns, legal entities by LEI, or an export in the template layout. Searches of repositories, topics, package names, issues and discussions for "DORA", "NIS2" and "register of information" found no NetBox plugin for such a register. NetBox core closed the request "New functionality: Business Systems" (#11213) as not planned.

## Sources

Read on 24 December 2026:

- FCA Handbook, SYSC 15A.4: <https://handbook.fca.org.uk/handbook/sysc15a/sysc15as4>, and the Telecommunications Security Code of Practice, version 1.1, paras 0.12, 0.14, 2.84, 2.92 to 2.98 and Section 3: <https://www.gov.uk/government/publications/revised-telecommunications-security-code-of-practice-2026-version-11/telecommunications-security-code-of-practice-2026-version-11> (both for the decision to leave them out).
- Plugin repositories on GitHub (model files and README files of the plugins named above); <https://netboxlabs.com/docs/custom-objects/>, <https://netboxlabs.com/docs/validation/>.
- NetBox v4.7.6 source, models of `circuits`, `dcim`, `tenancy`, `virtualization` and `ipam`: <https://github.com/netbox-community/netbox/tree/v4.7.6/netbox>.

Read on 25 December 2026:

- Commission Implementing Regulation (EU) 2024/2956, Articles 1 to 7 and Annexes I to IV: <http://publications.europa.eu/resource/celex/32024R2956>, and its corrigendum, OJ L, 2025/90725: <http://publications.europa.eu/resource/celex/32024R2956R%2801%29>.
- Regulation (EU) 2022/2554, Articles 8, 28(1) to (5) and 64: <http://publications.europa.eu/resource/celex/32022R2554>.
- Commission Delegated Regulation (EU) 2024/1774, Articles 4 and 5: <http://publications.europa.eu/resource/celex/32024R1774>.
- Commission Implementing Regulation (EU) 2024/2690, Articles 1 and 2 and Annex points 5.2, 6.8, 12.1 and 12.4: <http://publications.europa.eu/resource/celex/32024R2690>; Directive (EU) 2022/2555, Article 21: <http://publications.europa.eu/resource/celex/32022L2555>.
- Commission Implementing Regulation (EU) 2021/1042, Annex section 9 (structure of the EUID): <http://publications.europa.eu/resource/celex/32021R1042>.
- EBA, "Preparations for reporting of DORA registers of information", <https://www.eba.europa.eu/activities/direct-supervision-and-oversight/digital-operational-resilience-act/preparation-dora-application>, and from it: the data model; the slides on preparing the plain-CSV package; the list of possible values (3 March 2025); the list of licensed activities for DPM 4.0; the overview of technical checks and validation rules (28 April 2025); the observations on common issues (16 May 2025); the FAQ (28 March 2025); the annotated table layout and the sample package of framework 4.0; Decision ESA 2024 22, consolidated version.
- EBA questions and answers 2024_7277 to 2024_7282, 2024_7284, 2024_7285 and 2025_7313: <https://www.eba.europa.eu/single-rule-book-qa/qna/view/publicId/2024_7285> and the same address with the other numbers.
- EBA pages of reporting frameworks 4.0, 4.2 and 4.3: <https://www.eba.europa.eu/risk-and-data-analysis/reporting-frameworks/reporting-framework-42>.
- CSSF, guide for the submission of the register of information (sections on file names, columns and key values): <https://cssf.lu/wp-content/uploads/CSSF-guide-for-submission-of-RoI.pdf>; De Nederlandsche Bank, notice on the register for the first quarter of 2027: <https://www.dnb.nl/nieuws-voor-de-sector/toezicht-2026/q4/dora-uitvraag-dora-informatieregister-1ste-kwartaal-2027/>.
- NetBox v4.7.6 source: `netbox/api/serializers/base.py`, `netbox/models/ltree.py`, `netbox/models/features.py`, `netbox/jobs.py`, `core/signals.py`, `dcim/models/mixins.py`, `virtualization/models/`, `ipam/models/services.py`.
