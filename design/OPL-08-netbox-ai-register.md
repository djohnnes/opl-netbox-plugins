# OPL-08. AI system register (`netbox-ai-register`)

- Package: `netbox-ai-register`
- Status: Proposal; nothing is built
- NetBox: 4.7.6

## Problem

An organisation that provides or uses AI systems must be able to answer, for each system: what it is for, who is accountable, which hosts and sites it runs on, which regulatory class the organisation assigned to it, and which registration, assessment and log records exist. Today this is kept in spreadsheets or in a governance tool that knows nothing about hosts. NetBox already knows the hosts, sites, tenants and contacts. The plugin joins the AI Act's record structure to those objects. An auditor can follow a system to the server and site it runs on, and a platform team can see which recorded system a decommissioning would touch.

**Scope statement.** The plugin stores records and checks them against rules. It does not decide whether a system is high-risk, whether an obligation applies, or whether a registration is lawful. Those are legal judgements for the operator. Every rule below tests only that a record is complete and consistent with the choices the operator has recorded. Article numbers tell the reader where a field comes from; they are not a statement that the duty applies to the operator.

## Standards

**EU AI Act, Regulation (EU) 2024/1689** ("the Act"), as amended by **Regulation (EU) 2026/1744** ("Digital Omnibus on AI") of 8 July 2026, published on 24 July 2026 and in force since 27 July 2026. EUR-Lex listed no other amending act on 25 December 2026. Provisions used:

- Art. 2(2): for high-risk systems tied to products in Section B of Annex I, only Art. 6(1), Art. 60a and Arts. 102 to 112 apply, and Arts. 57 to 59 under a condition. Art. 26 does not.
- Art. 3(3), 3(4), 3(8): provider, deployer and "operator".
- Art. 6: classification. 6(1) is the product route (Annex I), 6(2) the Annex III route. 6(3) lists four conditions, any one of which can take an Annex III system out of the high-risk class; a system that performs profiling of natural persons always stays in it. 6(4) asks the provider to document that conclusion.
- Art. 26: deployer duties. 26(2) human oversight, 26(6) logs, 26(8) registration by public authorities.
- Art. 27: fundamental rights impact assessment ("FRIA"). Since the amendment, 27(4) lets the FRIA refer to, or include parts of, the data protection impact assessment ("DPIA").
- Art. 49: registration. 49(1) providers of Annex III systems, except point 2; 49(2) systems concluded not to be high-risk under Art. 6(3); 49(3) public-authority deployers, except point 2; 49(4) the secure non-public section and its shorter item lists; 49(5) point 2 systems, registered at national level.
- Art. 60(4)(c): registration of a test in real world conditions.
- Annex III (high-risk areas), Annex VIII (registration data, Sections A, B and C) and Annex IX (registration data for real-world tests). Regulation 2026/1744 deleted items 7 and 9 of Annex VIII Section B.

**Dates in force on 25 December 2026** (Art. 113 as amended, and Art. 111(2)):

| Provisions | Apply from |
| --- | --- |
| The Act in general | 2 August 2026 |
| Chapter III Sections 1 to 3 (Art. 6, 26 and 27 among them) for Annex III systems | 2 December 2027 |
| The same Sections for Annex I systems | 2 August 2028 |
| High-risk systems already on the market or in service before those dates | only after a significant change in design; those intended to be used by public authorities in any case by 2 August 2030 |

Art. 49 is in Section 5 of Chapter III, which the deferral does not name. By the wording its date is therefore 2 August 2026, while the classification it rests on (Art. 6) applies later. How the two fit together is a legal question. The plugin keeps every date in an editable table and refuses nothing on the strength of a date that an administrator has not confirmed.

**ISO/IEC 42005:2025** (AI system impact assessment) is used only as a label for a kind of assessment. No rule rests on it.

## Data model

The plugin has eight models. All extend `NetBoxModel`. A foreign key is `PROTECT` unless stated otherwise. A "text" field may be empty unless marked required.

`AISystem` also takes `netbox.models.features.ContactsMixin`. Accountable people are `tenancy.Contact` rows assigned with a `tenancy.ContactRole`; the plugin adds no contact fields of its own.

Plugin settings:

- `oversight_role`: slug of the contact role that stands for human oversight, default `human-oversight`.
- `minimum_log_retention_months`: default 6 (Art. 26(6)).

**AISystem**: one AI system as the organisation records it.

- `name` (required, unique), `slug` (required, unique), `version`, `description`, `comments`: text.
- `tenant`: FK to `tenancy.Tenant`, required: the business unit accountable for the record.
- `intended_purpose`: text, required.
- `roles`: a set, at least one of `provider`, `deployer`, `product_manufacturer`, `authorised_representative`, `importer`, `distributor` (Art. 3(8)). These are the roles the organisation itself holds. Only the first two are used by rules.
- `provider_tenant`, `deployer_tenant`: optional FKs to `tenancy.Tenant`; `provider_name_external`, `deployer_name_external`: text, for a party outside the organisation (rule 2).
- `risk_class`: `prohibited`, `high_risk`, `not_high_risk` or `unclassified`; default `unclassified`. "Limited" and "minimal" risk are common usage, not terms the Act defines, so they are not offered.
- `high_risk_route`: `annex_i` (Art. 6(1)), `annex_iii` (Art. 6(2)) or `none`; default `none`. For a system that falls under both routes the operator records the one it works with.
- `annex_i_section_b`: boolean, default false: the operator's statement that the product falls under Section B of Annex I (Art. 2(2)). Accepted only with the route `annex_i`.
- `annex_iii_area`: optional integer 1–8: 1 biometrics; 2 critical infrastructure; 3 education and vocational training; 4 employment, workers' management and access to self-employment; 5 essential private and public services and benefits; 6 law enforcement; 7 migration, asylum and border control management; 8 administration of justice and democratic processes.
- `annex_iii_point`: optional letter `a`–`e` (rule 4).
- `in_law_enforcement_or_migration_area`: boolean, default false. The operator's statement that the system is used in the areas named in Art. 49(4).
- `art_6_3_conditions`: a set of `a`, `b`, `c`, `d`, empty by default: narrow procedural task; improves the result of a completed human activity; detects decision-making patterns without replacing or influencing the human assessment; preparatory task. The labels are paraphrases.
- `performs_profiling`: boolean, default false.
- `classification_rationale`: text (rule 5).
- `deployer_is_public_authority`: boolean, default false. The operator's statement that the deployer is a public authority, a Union body or a person acting on its behalf (Art. 49(3)). It sits on the system because one tenant may act as a public authority for one system and not for another.
- `transitional`: boolean, default false: the operator's statement that the system was on the market or in service before its date and has not changed significantly since (Art. 111(2)); `transitional_rationale`: text (rule 6).
- `intended_for_public_authorities`: boolean, default false: the operator's statement that the system is intended to be used by public authorities, for which the transition ends on a fixed date.
- `fria_not_required`, `dpia_not_applicable`: booleans, default false; `fria_not_required_reason`, `dpia_not_applicable_reason`: text (rule 6).
- `status`: `draft`, `in_assessment`, `active`, `suspended` or `retired`; default `draft`.
- `placed_on_market_on`, `put_into_service_on`: optional dates.
- `external_identifier`: text, the identifier the EU database gave the system.

**AISystemDependency**: one system that relies on another, for example on a shared speech or scoring service.

- `system`: FK to `AISystem`, required, `CASCADE`. `depends_on`: FK to `AISystem`, required. `note`: text.
- The pair (`system`, `depends_on`) is unique.

**AISystemDeployment**: where a system runs.

- `ai_system`: FK, required, `CASCADE`.
- `assigned_object_type` and `assigned_object_id`, required: a generic relation to `dcim.Device`, `virtualization.VirtualMachine`, `virtualization.Cluster` or `ipam.Service`.
- `environment`: `production`, `staging`, `development` or `test`; required.
- `role_in_system`: `inference`, `training`, `gateway`, `data_store`, `monitoring` or `other`; required.
- `start_date`: date, required. `end_date`: optional date. A deployment without an end date is "open".
- `site`: FK to `dcim.Site`, `SET_NULL`, read-only, computed in `save()`: the device's site; the VM's site, else the cached site of its cluster; the cluster's cached site, which is empty when its scope is a region or a site group; for a service, the site of its parent device or VM. A service on an FHRP group has none. It is empty again when the site itself is deleted.
- `host_label`: text, read-only, the host's name copied in `save()`, so that an ended deployment stays readable after its host is deleted.
- `save()` computes `site` and `host_label` when the row is created, while the deployment is open, and in the save that ends it. Every later save of an ended deployment leaves both as they are, so the record of the past does not follow a host that has moved.

**AIAssessment**: an impact assessment record.

- `ai_system`: FK, required. `kind`: `fria`, `dpia`, `iso_42005` or `other`; required.
- `status`: `planned`, `in_progress`, `complete` or `outdated`; default `planned`.
- `completed_on`: optional date. `reference_url`: URL, optional. `document_reference`, `summary`: text.
- `fria_processes`, `fria_period_and_frequency`, `fria_affected_persons`, `fria_risks_of_harm`, `fria_human_oversight`, `fria_measures`: text, the elements of Art. 27(1)(a)–(f). A reference to a section of the DPIA is a valid entry (Art. 27(4)).
- `notified_authority_on`: optional date (Art. 27(3)).

**AIRegistration**: one registration of a system.

- `ai_system`: FK, required.
- `section`, required:
  - `a_provider`: Art. 49(1), Annex VIII Section A.
  - `b_not_high_risk`: Art. 49(2), Section B.
  - `c_deployer`: Art. 49(3), Section C.
  - `testing`: Art. 60(4)(c), Annex IX.
  - `national`: Art. 49(5). The Act names no item list for it, and none is applied.
- `status`: `not_started`, `prepared`, `submitted`, `registered` or `withdrawn`; default `not_started`.
- `registered_on`: optional date. `database_url`: optional URL. `non_public`: boolean, default false (Art. 49(4)).
- A system has at most one registration per section that is not withdrawn. The section `testing` is exempt, because a system may be tested more than once.

**AIRegistrationItem**: the value of one item of the Annex for one registration.

- `registration`: FK, required, `CASCADE`. `item_number`: positive integer, required. `value`: text, required. The pair is unique. For a certificate, a declaration or instructions for use the value is a link or a document reference; the plugin stores no files.
- The item lists are a constant in the plugin, summarised below; the text of the Annex is the reference. "Non-public" is the shorter list of Art. 49(4).

| Section | Items | Required | Non-public list |
| --- | --- | --- | --- |
| `a_provider` | 1 provider name, address and contact details; 2 the same of a person submitting on its behalf; 3 the same of the authorised representative; 4 trade name and reference for identification; 5 intended purpose, components and functions; 6 information used and operating logic; 7 status of the system; 8 notified body certificate; 9 copy of that certificate; 10 Member States; 11 EU declaration of conformity; 12 electronic instructions for use; 13 URL for more information | 1, 4, 5, 6, 7, 10, 11, 12 | 1–5, 7, 10 |
| `b_not_high_risk` | 1–4 as in Section A; 5 intended purpose; 6 the condition or conditions of Art. 6(3); 8 status of the system | 1, 4, 5, 6, 8 | 1–5, 8 |
| `c_deployer` | 1 deployer name, address and contact details; 2 the same of the person submitting on its behalf; 3 URL of the provider's entry; 4 summary of the FRIA; 5 summary of the DPIA | 1, 2, 3; 4 unless `fria_not_required`; 5 unless `dpia_not_applicable` | 1–3 |
| `testing` | 1 Union-wide identification number of the test; 2 provider and deployers involved; 3 description of the system; 4 summary of the test plan; 5 suspension or termination | 1, 2, 3, 4 | 1, 2, 3, 5 |

Items that are not required are those the Annex words "where applicable" or "optional", or that exist only in some cases (a person submitting on someone's behalf, the end of a test). Section C item 2 carries no such words and is required; a deployer that submits for itself repeats its own details. In a non-public registration only the items on both lists are required.

**AILogStore**: where a system's logs are kept (Art. 26(6)).

- `ai_system`: FK, required, `CASCADE`. `location_description`: text, required.
- `assigned_object_type`, `assigned_object_id`: optional generic relation to a `dcim.Device`, `virtualization.VirtualMachine` or `ipam.Service` that holds the logs.
- `under_deployer_control`: boolean, required. `retention_months`: positive integer, required.
- `other_law_retention`: text, another Union or national rule that sets the period; `other_law_retention_months`: optional positive integer.

**RegulatoryCalendar**: the dates, one row each.

- `key`: slug, required, unique. `title`: text, required. `date`: date, required. `source_url`: URL, optional. `verified`: boolean, default false. `note`: text.
- The command `ai_register_seed_calendar` creates the rows below when their key is missing and never changes an existing row. All are created with `verified = false`.

| Key | Date | Governs |
| --- | --- | --- |
| `deployer_annex_iii` | 2 December 2027 | rules 7 and 8 for the route `annex_iii` |
| `deployer_annex_i` | 2 August 2028 | rules 7 and 8 for the route `annex_i` |
| `registration` | 2 August 2026 | rules 9 and 10 |
| `public_authority_existing_systems` | 2 August 2030 | rules 7 to 10 for systems with `transitional` and `intended_for_public_authorities` |

An administrator compares a date with the Official Journal, changes it when the organisation works with another one, and sets `verified`. A changed `date` sets `verified` back to false; confirming it again is a separate save. Rows with other keys may be added; they are shown and govern nothing.

## Rules enforced on save

The rules sit in each model's `clean()`, so the UI form, CSV import and the REST API refuse the same input. A *warning* blocks nothing; it appears on the readiness panel and in the readiness API.

**The system record**

1. `risk_class = prohibited` cannot be combined with `status = active`.
2. When `roles` contains `provider`, `provider_tenant` is set and `provider_name_external` is empty. When it does not, `provider_tenant` is empty, and `provider_name_external` may name the outside provider. The same holds for `deployer` with its two fields.
3. `risk_class = high_risk` needs a route other than `none`. The route `annex_i` needs the class `high_risk` or `prohibited`. The route `annex_iii` needs one of these too, unless `art_6_3_conditions` is set.
4. `annex_iii_area` is set if and only if the route is `annex_iii`. `annex_iii_point`, when set, is a point of that area: area 1 a–c; area 2 none; area 3 a–d; area 4 a–b; area 5 a–d; area 6 a–e; area 7 a–d; area 8 a–b.
5. `art_6_3_conditions` may be set only for the route `annex_iii`. When it is set, `risk_class` is `not_high_risk`, `performs_profiling` is false and `classification_rationale` is not empty.
6. `transitional`, `fria_not_required` and `dpia_not_applicable` each need their rationale or reason when true. `transitional` needs `risk_class = high_risk`, because Art. 111(2) speaks of high-risk systems only. `annex_i_section_b` needs the route `annex_i`.

**Activation**

Rules 7 to 10 look at related rows, which can only be created after the system. They are checked when a save sets `status` to `active`, or changes `roles`, `risk_class`, the route, the area, `art_6_3_conditions`, `annex_i_section_b`, `deployer_is_public_authority`, `transitional` or `intended_for_public_authorities` of an active system. Other edits of an active system do not repeat them.

Each of them is governed by a calendar row. It refuses the save only when that row exists, is `verified` and its date has been reached. Otherwise the same finding is a warning. Two statements of the operator change this:

- With `transitional`, the governing row is `public_authority_existing_systems` when `intended_for_public_authorities` is true. When it is false, rules 7 to 10 only warn.
- With `annex_i_section_b`, rules 7 and 8 only warn.

7. A `high_risk` system with the role `deployer` has at least one contact assigned with the role named in `oversight_role` (Art. 26(2)). If no such contact role exists, the message says so.
8. A `high_risk` system with the role `deployer` has at least one `AILogStore` (Art. 26(6)). Each store with `under_deployer_control = true` and an empty `other_law_retention` has a `retention_months` of at least `minimum_log_retention_months`.
9. A system with the role `provider` and the route `annex_iii` has a registration at `submitted` or `registered` in the right section: `b_not_high_risk` when `art_6_3_conditions` is set; otherwise `national` for area 2 and `a_provider` for every other area. Art. 49(2) has no exception for point 2, so the conditions are looked at first.
10. A `high_risk` system with the role `deployer`, the route `annex_iii`, an area other than 2 and `deployer_is_public_authority = true` has a `c_deployer` registration at `submitted` or `registered`.

**Registrations**

11. When a registration is created or its section changes, the section fits the system: `a_provider`, `b_not_high_risk` and `c_deployer` need the route `annex_iii`; `b_not_high_risk` needs `art_6_3_conditions`, the other two need it empty; `a_provider`, `c_deployer` and `testing` are refused for area 2; `national` is accepted only for area 2. The section cannot change once the registration has items.
12. An item number exists in the list of its section. For a non-public registration it is on the non-public list, and `non_public` cannot be set to true while the registration has items that are not on that list.
13. A registration that is created at `submitted` or `registered`, or moved to one of them from any other status, has every required item. A section with required items is therefore created first and submitted after its items. A public `c_deployer` registration then also needs a `complete` FRIA with a `summary` unless `fria_not_required`, and a `complete` DPIA with a `summary` unless `dpia_not_applicable`.
14. A registration at `registered` has `registered_on`, and a `database_url` unless its section is `national` or it is non-public.
15. `non_public = true` needs area 1, 6 or 7 and `in_law_enforcement_or_migration_area = true`.

**Assessments, logs, deployments and dependencies**

16. A `complete` assessment has `completed_on`. A `complete` FRIA has all six elements filled. The six fields are empty for every other kind.
17. `other_law_retention` and `other_law_retention_months` are set together. The number of months is stored and not compared with `retention_months`, because another law may set a minimum or a maximum.
18. A deployment and a log store accept only the listed host types, and `end_date` is not before `start_date`. A `retired` system takes no open deployment.
19. A dependency does not point at its own system and does not close a circle.

**Warnings**

20. The readiness panel also shows:
    - an active system with `risk_class = unclassified`;
    - an active system without an open production deployment. It is no refusal, because a system used as an outside service runs on no recorded host;
    - an open deployment whose host is not `active` (a service is judged by its parent device or VM, and not at all on an FHRP group), or that has no site;
    - a system with `transitional` and `deployer_is_public_authority` but without `intended_for_public_authorities`;
    - a system without the role `provider` whose `provider_name_external` is empty;
    - a log store with `under_deployer_control = false`: who holds the logs is to be recorded in `location_description`;
    - a registration that no longer satisfies rules 11 to 15, for example after an item was deleted, an assessment became outdated or the system's area changed;
    - a system in area 1, 6 or 7 with `in_law_enforcement_or_migration_area = true` and a registration that is not non-public;
    - an active system that depends on one that is suspended, retired or prohibited;
    - an active system for which rules 7 to 10 no longer hold.

**Side effects.** Both run in the same transaction as the change and write a journal entry on the system. The first runs in the `save()` of the system. The second runs in the `save()` of the system or the deployment, and in a `post_delete` receiver for a deleted deployment.

- Setting a system to `retired` closes its open deployments. The end date is today, or the start date when that lies in the future.
- For a `high_risk` system, a changed `intended_purpose`, a new or deleted deployment, or a deployment with another host, environment or role sets the `complete` FRIA and DPIA assessments to `outdated`. For the FRIA, Art. 27(2) asks the deployer to update what has changed; treating the DPIA the same way is a choice of this plugin. An end date alone does not. A submitted registration keeps its status.

**Deletion**

- A device, virtual machine, cluster or service cannot be deleted while an open deployment or a log store points at it. A `pre_delete` receiver raises `AbortRequest` with the names of the systems. It still finds these rows, because they refer to the host by a generic relation, which NetBox's own receiver does not empty. An ended deployment does not block the deletion and keeps `host_label` and `site`; `clean()` accepts its unchanged host reference when the host no longer exists, but the deployment cannot be opened again.
- Deleting a site is not blocked by a deployment. NetBox empties `site` and saves the row; an ended deployment then keeps only `host_label`.
- A system with assessments or registrations, or on which another system depends, cannot be deleted. Its deployments, log stores and own dependencies are deleted with it.
- Deleting a contact assignment, a log store or an item is not blocked. The readiness panel shows the rule that then fails.

## UI, API and integrations

- **Standard views:** list, detail, add, edit, CSV import, bulk edit and bulk delete for every model, with REST, GraphQL and search on system name, intended purpose and external identifier. Filters: risk class, status, role, route, area, tenant and site. Menu group "AI governance". A system imported as `active` is checked like any other activation. Once the dates are confirmed and reached, a system to which rules 7 to 10 apply is therefore imported as `draft` and activated after its related rows exist.
- **System page:** deployments, registrations, assessments, log stores and dependencies in both directions, the contacts tab, and a readiness panel that lists every failing rule by number with its calendar date. A date with `verified = false` is marked "not confirmed" wherever it is shown.
- **Hardware tab** on the system page: one row per open deployment with role, environment, host and site, followed by the `dcim.Module` rows of the device concerned (the device itself, the device a VM is pinned to, or the parent device of a service). Modules whose type uses the "GPU" profile come first. It lists the hardware that Annex IV 1(e) and 2(c) ask about; it does not produce the technical documentation.
- **Host tabs:** an "AI systems" tab on devices, virtual machines, clusters and services with the systems deployed there, and on `dcim.Module` with the systems deployed on the module's device.
- **Readiness overview:** a list of systems with the number of refusals and warnings each has, filtered by tenant, site, status and risk class.
- **Deadlines page:** the calendar rows in date order. Under each governing row it lists the systems that are not retired and whose rules it can turn into a refusal, with the rules that still fail and the days left.
- **Readiness API:** `GET /api/plugins/ai-register/systems/<id>/readiness/` returns `rules`, a list of objects with `rule` (number), `level` (`refusal` or `warning`), `passed`, `message`, `calendar_key` and `date`. It needs the view permission on the system and changes nothing. The result is computed from all rows; a message names only rows the user may view.
- **Registration pack:** `GET /api/plugins/ai-register/registrations/<id>/pack/?as=json` or `as=csv`, with a button on the page. It returns the section, `non_public`, the items (number, title, value) and a list `missing` of required items without a value. It needs the view permission on the registration, contains only items the user may view, and refuses the section `national`, which has no item list. The pack is for manual entry; the plugin uploads nothing.
- **Refresh sites:** a bulk action on deployments that computes `site` and `host_label` again and reports how many rows changed. Ended deployments are skipped.
- **Permissions:** NetBox object permissions. Who may see non-public registrations is set with a constraint on both models: `{"non_public": false}` on registrations and `{"registration__non_public": false}` on their items. The system page shows only rows the user may view. Only administrators should hold the change permission on the calendar.

## Design risks

- **The law may change again.** Dates and the minimum retention are data. The item lists and the structure of rules 9, 10 and 13 follow Art. 49 and Annexes VIII and IX as in force on 25 December 2026, and a change to them needs a plugin release.
- **Classification is the operator's act.** The plugin offers no function that suggests a class. Prohibited practices (Art. 5) are a label only.
- **EU database.** Art. 71 describes public data that is machine-readable but no interface for submitting registrations, and no documentation of one was found. The pack therefore stays an export.
- **Stale sites.** `site` is a snapshot. Moving a VM changes it only when the deployment is saved again or refreshed.
- **Taken out:** general-purpose AI model records (Arts. 51 and 53), which belong to the model registry (OPL-09, `netbox-mlbom`); a link from a system to a model record, because OPL-09 names the system by text on its own side; and imports from governance tools, each of which would need its own format. CSV import and the REST API take their place.
- **Demand.** Governance tools may already serve the same compliance officers. The value of this plugin is the join to hosts and sites, which has not been tested with users.

### Overlap with other plugins and NetBox

- **[`netbox-ai`](https://github.com/JamesonRGrieve/netbox-ai)** (AGPL-3.0; its README names NetBox 4.6 and 4.7) models deployment intent: model catalogue, GPU devices, inference deployments and gateway routes. Its README shows no risk class, registration, assessment or log-retention object. This plugin imports nothing from it and copies none of its code.
- **NetBox Custom Objects** can hold such records but cannot enforce the cross-field rules above.
- **OPL-14 (`netbox-ai-incidents`)** can point an incident at an `AISystem`. This plugin does not depend on it.

## Sources

Read on 21 December 2026:

- <https://www.iso.org/standard/42005> (catalogue page).
- NetBox 4.7.6 code: `netbox/models/__init__.py`, `netbox/models/features.py`, `tenancy/models/contacts.py`, `dcim/choices.py`, `ipam/constants.py`, `dcim/migrations/initial_data/module_type_profiles/gpu.json`, `docs/plugins/development/models.md`.

Read on 25 December 2026:

- The README of the `netbox-ai` project: <https://github.com/JamesonRGrieve/netbox-ai>.
- Regulation (EU) 2026/1744, Official Journal text: Article 1 where it amends the provisions listed below, Article 4 and recital 40: <https://eur-lex.europa.eu/eli/reg/2026/1744/oj/eng>.
- Regulation (EU) 2024/1689, consolidated text of 27 July 2026: Articles 2(2), 3 (points 3, 4, 5, 8), 6, 26, 27, 49, 60, 71, 111 and 113 and Annexes I (Section B), III, IV, VIII and IX: <https://eur-lex.europa.eu/eli/reg/2024/1689/2026-07-27/eng>. EUR-Lex states that a consolidated text has no legal effect; the Official Journal is authentic.
- The EUR-Lex list of acts that amend or correct Regulation (EU) 2024/1689.
- NetBox 4.7.6 code: `dcim/models/mixins.py`, `virtualization/models/virtualmachines.py`, `ipam/models/services.py`, `virtualization/choices.py`.
