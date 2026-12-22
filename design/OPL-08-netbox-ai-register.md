# OPL-08. AI system register (`netbox-ai-register`)

- Package: `netbox-ai-register`
- Status: Proposal; nothing is built
- NetBox: 4.7.6

## Problem

An organisation that provides or uses AI systems must be able to answer, for each system: what it is for, who is accountable, which hosts and sites it runs on, which regulatory class the organisation assigned to it, and which registration, assessment and log records exist. Today this is kept in spreadsheets or in a governance tool that knows nothing about hosts. NetBox already knows the hosts, sites, tenants and contacts. The plugin joins the AI Act's record structure to those objects, so an auditor can follow a system to the server and site it runs on, and a platform team can see which recorded system a decommissioning would touch. It also enforces cross-field completeness rules that NetBox Custom Objects cannot express.

**Scope statement.** The plugin stores records and checks them against rules. It does not decide whether a system is high-risk, whether an obligation applies, or whether a registration is lawful. Those are legal judgements for the operator's legal advisers. Every rule below tests only that a record is complete and consistent with the choices the operator has recorded. Article numbers are given so a reader can find the text a field refers to; they are not a statement that the duty applies to the operator.

## Standards

- **EU AI Act, Regulation (EU) 2024/1689** ("the Act"). Provisions used:
  - Art. 3(3), 3(4), 3(8): provider, deployer, and "operator" (provider, product manufacturer, deployer, authorised representative, importer or distributor).
  - Art. 6: classification. 6(1) safety-component route (Annex I); 6(2) Annex III route; 6(3) the four exception conditions (a)–(d) and the final subparagraph (an Annex III system that performs profiling of natural persons is always high-risk); 6(4) documentation of a "not high-risk" conclusion and registration under Art. 49(2).
  - Art. 26: deployer duties. 26(2) human oversight; 26(5) monitoring; 26(6) log retention; 26(8) registration by public-authority deployers.
  - Art. 27: fundamental rights impact assessment ("FRIA").
  - Art. 49: registration. 49(1) providers of Annex III systems, except point 2; 49(2) systems concluded not high-risk under Art. 6(3); 49(3) public-authority deployers; 49(4) points 1, 6 and 7 in the areas of law enforcement, migration, asylum and border control management are registered in a secure non-public section; 49(5) point 2 systems are registered at national level.
  - Annex III (high-risk areas), Annex IV (technical documentation), Annex VIII (registration data, Sections A, B, C).
  - Source: artificialintelligenceact.eu pages, read 21 Dec 2026. Whether these pages reproduce the consolidated Official Journal text exactly is unknown (open question Q1).
- **Regulation (EU) 2026/1744 ("Digital Omnibus on AI")**: adopted 8 July 2026, OJ L 2026/1744, 24.7.2026, per the EFTA EEA-Lex page. Per secondary sources and the Art. 113 and Art. 27 pages, it defers the Annex III high-risk obligations to 2 December 2027 and the Annex I obligations to 2 August 2028. Entry into force on 27 July 2026 rests on a secondary source. The regulation's own text has not been read (open question Q2). The plugin therefore keeps all such dates in a data table, never in code.
- **ISO/IEC 42001:2023** (AI management system), Annex A.4.5 "System and computing resources", read only on a secondary page; the control wording is unconfirmed (open question Q3). Not used by any rule.
- **ISO/IEC 42005:2025** (AI system impact assessment; a process standard; ISO catalogue page). Used only as an assessment `kind` label.
- **NIST AI 600-1** (generative AI profile): an inventory action under GOVERN 1.6. The action ID `GV-1.6-001` is from a secondary source; the NIST PDF has not been read (open question Q3). Not used by any rule.

## Data model

All models extend `NetBoxModel`. `AISystem` also takes `netbox.models.features.ContactsMixin`, which is documented for plugins in the 4.7.6 plugin documentation (`docs/plugins/development/models.md`). In 4.7.6 the mixin adds a generic relation to `tenancy.ContactAssignment`, registers the "contacts" model feature and its Contacts tab, and `ContactAssignment.clean()` refuses an object type without that feature (read in `netbox/models/features.py` and `tenancy/models/contacts.py`). Accountable people are therefore `tenancy.Contact` rows assigned with a `tenancy.ContactRole`; the plugin adds no contact fields of its own. The role names it reads are plugin settings (default `human_oversight`).

**AISystem**: one AI system as the organisation records it.

- `name` (required, unique), `slug` (required, unique), `version` (optional text), `description` (optional), `comments`.
- `tenant`: FK to `tenancy.Tenant`, required: the owning business unit.
- `intended_purpose`: text, required. Art. 6 and Annex VIII both turn on intended purpose.
- `roles`: multi-choice of `provider`, `deployer`; at least one. Art. 3(8) names four further operator roles (product manufacturer, authorised representative, importer, distributor); the first version stores only the two roles the rules use.
- `provider_tenant`, `deployer_tenant`: each an optional FK to `tenancy.Tenant`; `provider_name_external`, `deployer_name_external`: optional text for a party outside the organisation (rule 2).
- `risk_class`: choice `prohibited`, `high_risk`, `not_high_risk`, `unclassified`; required, default `unclassified`. These are the operator's own labels. The Act defines prohibited practices (Art. 5) and high-risk systems (Art. 6); "limited" and "minimal" risk are common usage, not defined terms, so the plugin does not offer them as classes.
- `high_risk_route`: choice `annex_i` (Art. 6(1)), `annex_iii` (Art. 6(2)), `none`; required, default `none`.
- `annex_iii_area`: optional integer choice 1–8, labelled with the Annex III area titles: 1 biometrics; 2 critical infrastructure; 3 education and vocational training; 4 employment, workers' management and access to self-employment; 5 access to essential private and public services and benefits; 6 law enforcement; 7 migration, asylum and border control management; 8 administration of justice and democratic processes. The titles are abbreviated from the Annex III page.
- `annex_iii_point`: optional one-letter choice (`a`–`e`), validated against the area (rule 4).
- `in_law_enforcement_or_migration_area`: boolean, default false. The operator's statement, used only by rule 10 (Art. 49(4)).
- `art_6_3_exception`: optional choice `a`, `b`, `c`, `d`, labelled with paraphrases of Art. 6(3)(a)–(d) (narrow procedural task; improves the result of a completed human activity; detects decision-making patterns or deviations without replacing or influencing the human assessment without proper human review; preparatory task). The statutory wording is the reference.
- `performs_profiling`: boolean, default false.
- `classification_rationale`: optional text (required by rule 5).
- `fria_not_required`: boolean, default false; `fria_not_required_reason`: optional text (required by rule 9).
- `dpia_not_applicable`: boolean, default false; `dpia_not_applicable_reason`: optional text (required by rule 9).
- `status`: choice `draft`, `in_assessment`, `active`, `suspended`, `retired`; required, default `draft`.
- `placed_on_market_on`, `put_into_service_on`: optional dates.
- `external_identifier`: optional text, the identifier the EU database gave the system.

**AISystemDeployment**: where a system runs.

- `ai_system`: FK, required, `CASCADE`.
- `assigned_object_type` (FK to `ContentType`) and `assigned_object_id`, with a `GenericForeignKey`; required. Allowed types: `dcim.Device`, `virtualization.VirtualMachine`, `virtualization.Cluster`, `ipam.Service`.
- `environment`: choice `production`, `staging`, `development`, `test`; required.
- `role_in_system`: choice `inference`, `training`, `gateway`, `data_store`, `monitoring`, `other`; required. Annex IV 1(e) asks for the hardware on which the system is intended to run and 2(c) for the computational resources used to develop, train, test and validate it; the role lets one table serve both.
- `start_date` (required), `end_date` (optional, not before `start_date`).
- `site`: FK to `dcim.Site`, read-only, set in `save()` from the host as the 4.7.6 models allow: `Device.site`; `VirtualMachine.site`, else the VM's cluster's cached `_site`; `Cluster._site` (null when the cluster's scope is a region or site group); `Service.parent`, whose allowed types in 4.7.6 are `dcim.Device`, `virtualization.VirtualMachine` and `ipam.FHRPGroup` (an FHRP group gives no site). It is a snapshot taken at save time; a "refresh sites" bulk action recomputes it (design risk 4).
- Hardware is not stored. The host tab and the later Annex IV view read the host's `dcim.Module` rows, including those whose module type uses the "GPU" profile that NetBox 4.7.6 ships.

**AIAssessment**: an impact assessment record.

- `ai_system`: FK, required. `kind`: choice `fria` (Art. 27), `dpia` (GDPR Art. 35, referred to by Art. 27(4)), `iso_42005`, `other`; required.
- `status`: choice `planned`, `in_progress`, `complete`, `outdated`; required, default `planned`.
- `completed_on` (optional date, required when `complete`), `reference_url`, `document_reference`, `summary` (all optional text).
- For `kind = fria` only, six optional text fields for Art. 27(1)(a)–(f), titles paraphrased from the article page: processes in which the system is used; period and frequency of use; categories of persons and groups likely affected; specific risks of harm; implementation of human oversight; measures if risks materialise, including internal governance and complaint mechanisms.
- `notified_authority_on`: optional date (Art. 27(3): notification of the results to the market surveillance authority).

**AIRegistration**: one registration of a system, in the EU database or nationally.

- `ai_system`: FK, required.
- `section`: choice `a_provider` (Art. 49(1), Annex VIII Section A), `b_not_high_risk` (Art. 49(2), Section B), `c_deployer` (Art. 49(3), Section C), `national` (Art. 49(5), Annex III point 2; no Annex VIII item list is applied); required.
- `status`: choice `not_started`, `prepared`, `submitted`, `registered`, `withdrawn`; required.
- `registered_on` (optional date), `database_url` (optional URL), `non_public`: boolean, default false (Art. 49(4)).

**AIRegistrationItem**: the value of one Annex VIII item for one registration.

- `registration`: FK, required, `CASCADE`. `item_number`: positive integer, required. `value`: text, required. Unique together (`registration`, `item_number`).
- The item list per section is a constant in the plugin code, read from the Annex VIII page on 21 Dec 2026. Each item carries a "required" or "conditional" flag:
  - **Section A** (13 items): 1 provider name, address and contact details (required); 2 details of a person submitting on the provider's behalf (conditional: only where another person submits); 3 authorised representative's name, address and contact details (conditional; whether the Annex words it "where applicable" is open question Q4); 4 trade name and any additional unambiguous reference allowing identification and traceability (required); 5 description of the intended purpose and of the components and functions supported (required); 6 basic and concise description of the information used (data, inputs) and the operating logic (required); 7 status: on the market or in service; no longer placed on the market or in service; recalled (required); 8 type, number and expiry date of the notified body's certificate and the body's name or identification number (conditional; whether the Annex words it "where applicable" is open question Q4); 9 scanned copy of that certificate (conditional: "where applicable"); 10 Member States in which the system has been placed on the market, put into service or made available (required); 11 copy of the EU declaration of conformity (Art. 47) (required); 12 electronic instructions for use (conditional: not provided for systems in the areas of law enforcement and migration, asylum and border control management); 13 URL for additional information (optional).
  - **Section B**: items 1–6 and 8. Items 1–5 as in Section A; 6 the condition or conditions under Art. 6(3) on which the system is considered not high-risk; 8 status, with the same values as A7. The page marks items 7 (summary of grounds) and 9 (Member States) as deleted by an amendment; which act deleted them is unknown (open question Q5). Required: 1, 4, 5, 6, 8; conditional: 2, 3.
  - **Section C** (5 items): 1 deployer name, address and contact details; 2 name, address and contact details of the person submitting on the deployer's behalf; 3 URL of the provider's entry of the system in the EU database; 4 summary of the findings of the FRIA under Art. 27; 5 summary of the data protection impact assessment under GDPR Art. 35 or Directive (EU) 2016/680 Art. 27, "where applicable". Required: 1–4; conditional: 5.
  - Item wording is summarised; the page text, not this list, is the reference.

**AILogStore**: where a deployer keeps a system's logs (Art. 26(6)).

- `ai_system`: FK, required. `location_description`: text, required. `assigned_object_type`/`assigned_object_id`: optional generic reference to a `dcim.Device`, `virtualization.VirtualMachine` or `ipam.Service` holding the logs.
- `under_deployer_control`: boolean, required. `retention_months`: positive integer, required.
- `other_law_retention`: optional text naming another Union or national rule; `other_law_retention_months`: optional positive integer.
- Art. 26(6), read 21 Dec 2026: deployers keep the logs automatically generated by a high-risk system, to the extent the logs are under their control, for at least six months, unless applicable Union or national law provides otherwise.

**RegulatoryCalendar**: one row per dated rule, edited by administrators only.

- `key` (unique slug, for example `annex_iii_application`), `date`, `source_url`, `verified` (boolean, default false), `note`.
- Seeded by a management command (not a data migration) with 2 August 2026 (general date of application), 2 December 2027 (Annex III) and 2 August 2028 (Annex I), each with `verified = false` until an administrator has compared it with the Official Journal.

## Rules enforced on save

Validation sits in each model's `clean()`, so the UI form, the REST API and the CSV import refuse the same input. A rule marked *warning* does not block the save; it is listed on the system's readiness panel and in the readiness API. Rules that look at related rows (contact assignments, deployments, registrations, assessments) are checked when the `AISystem` is saved with `status = active`; a later deletion of the related row is not blocked, and the readiness panel shows the rule as failing from then on. Because the related rows need the system to exist first, an `AISystem` is created at `draft` and moved to `active` afterwards; an import that creates a system directly as `active` is refused by rules 6–8, 11 and 15.

1. `risk_class = prohibited` cannot be combined with `status = active`. The Act's list of prohibited practices (Art. 5) is not modelled.
2. When `roles` contains `provider`, exactly one of `provider_tenant` and `provider_name_external` is set; otherwise both are empty. The same holds for `deployer` with `deployer_tenant` and `deployer_name_external`.
3. `risk_class = high_risk` requires `high_risk_route` other than `none`. `high_risk_route = annex_iii` without `art_6_3_exception` requires `risk_class` to be `high_risk` or `prohibited`.
4. `annex_iii_area` is set if and only if `high_risk_route = annex_iii`. `annex_iii_point` must be a sub-point of that area: area 1 a–c; area 2 none (the point must be empty); area 3 a–d; area 4 a–b; area 5 a–d; area 6 a–e; area 7 a–d; area 8 a–b (read on the Annex III page).
5. `art_6_3_exception` may be set only when `high_risk_route = annex_iii`. When it is set: `performs_profiling` must be false (refusal text "profiling of natural persons: Art. 6(3) final subparagraph"); `risk_class` must not be `high_risk`; `classification_rationale` must be non-empty.
6. `status = active` with `risk_class = high_risk` and `roles` containing `deployer` requires at least one `ContactAssignment` on the system whose role is the oversight role (Art. 26(2)).
7. `status = active` with `risk_class = high_risk` and `roles` containing `deployer` requires an `AILogStore`. When `under_deployer_control` is true and `other_law_retention` is empty, `retention_months` must be at least 6. When `other_law_retention` is set, `other_law_retention_months` is required and no minimum is tested. When `under_deployer_control` is false, no minimum is tested and the rule gives a *warning* asking who holds the logs.
8. `status = active` with `roles` containing `provider` and `high_risk_route = annex_iii` requires an `AIRegistration`: section `national` when `annex_iii_area = 2` (Art. 49(5)); otherwise section `b_not_high_risk` when `art_6_3_exception` is set (Art. 49(2)), else section `a_provider` (Art. 49(1)). Its status must be `submitted` or `registered`.
9. `fria_not_required = true` requires `fria_not_required_reason`; `dpia_not_applicable = true` requires `dpia_not_applicable_reason`.
10. An `AIRegistration` with `non_public = true` requires its system's `annex_iii_area` to be 1, 6 or 7 and `in_law_enforcement_or_migration_area` to be true (Art. 49(4)).
11. `status = active` with `roles` containing `deployer`, `risk_class = high_risk`, `high_risk_route = annex_iii`, and a `deployer_tenant` whose custom field `public_authority` (created by the plugin on `tenancy.Tenant`) is true, requires a section `c_deployer` `AIRegistration` at `submitted` or `registered` (Art. 26(8), Art. 49(3)). Whether Art. 49(3) also excludes Annex III point 2 is unknown (open question Q6); the rule applies to all eight areas until it is settled. Whether an organisation is a public authority is the operator's statement.
12. An `AIRegistration` at `submitted` or `registered` (any section but `national`) needs an `AIRegistrationItem` for every item its section marks required. A section `c_deployer` registration in those states also needs, for the same system, an `AIAssessment` of kind `fria` at `complete` with non-empty `summary` unless `fria_not_required` is true, and one of kind `dpia` at `complete` with non-empty `summary` unless `dpia_not_applicable` is true (Annex VIII Section C items 4 and 5).
13. An `AIRegistration` at `registered` needs `registered_on` and `database_url`; `database_url` is not required for section `national`.
14. An `AIAssessment` with `kind = fria` and `status = complete` needs all six element fields non-empty and `completed_on` set. An `AIRegistrationItem.item_number` must exist in its registration's section list.
15. `status = active` requires at least one `AISystemDeployment` in `production` with no `end_date` and a non-null `site`.
16. `AISystemDeployment.assigned_object` must be of an allowed type, and `end_date` must not precede `start_date`.
17. *Warning:* a deployment whose host has a `status` other than `active` (a `Service` is judged by its parent device or VM; a cluster by its own status) is listed on the system page.
18. A `RegulatoryCalendar` row with `verified = false` is shown with a "not confirmed" marker wherever its date is displayed.

Two save-time side effects, in `save()` and not in `clean()`, each with a journal entry on the affected object: setting a system to `retired` sets `end_date` to today on its open deployments in the same transaction; a change of `intended_purpose`, or a new or changed deployment, of a `high_risk` system sets its `complete` FRIA and DPIA assessments to `outdated` (Art. 27(2) asks the deployer to update the information when an element changes).

Facts about the rules' construction: contacts use `ContactsMixin`, so there is no separate oversight-assignment model; Annex III point 2 is registered nationally (Art. 49(1) excepts it, Art. 49(5)); Art. 49(4) covers points 1, 6 and 7 only in the areas of law enforcement, migration, asylum and border control management; the DPIA summary is conditional (Annex VIII C5 "where applicable"); human oversight is a deployer duty (Art. 26), so rule 6 applies when `roles` contains `deployer`; NetBox 4.7.6 devices and VMs have no `retired` status, so rule 17 warns on any status other than `active`; hiding non-public records is a constrained object permission, not a save rule; the two side effects are `save()` effects; rules on related rows are checked on activation and can be broken later (design risk 5).

## UI, API and integrations

- **Generic views** for every model: list, detail, add/edit, CSV/YAML import, bulk edit, bulk delete, export, changelog, journal; Contacts tab on `AISystem` from `ContactsMixin`.
- **System page**: panels or tabs "Deployments", "Registrations", "Assessments", "Logs", and a readiness panel listing every failing rule and warning by number.
- **Host tab**: an "AI systems" tab on `dcim.Device`, `virtualization.VirtualMachine`, `virtualization.Cluster` and `ipam.Service`, registered with `register_model_view`, listing the systems deployed on that object.
- **Registration pack**: per registration, a JSON and a CSV export of its Annex VIII items, for manual entry. Whether the EU database has a machine interface is unknown (open question Q7); nothing is uploaded.
- **REST API**: `NetBoxModelSerializer` and `NetBoxModelViewSet` for all models, nested brief objects, filter sets for risk class, status, route, area, tenant and site. `GET /api/plugins/ai-register/systems/<id>/readiness/` returns each rule's result.
- **GraphQL**: types and filters in the documented strawberry pattern. **Search indexes** on system name, intended purpose, external identifier and registration URL. Menu group "AI governance".
- **Permissions**: standard NetBox object permissions. Records with `non_public = true` are ordinary objects; restricting who sees them is done with NetBox's constrained object permissions (for example a constraint `{"non_public": false}`), not a custom permission.
- **Integrations (optional)**: OPL-09 (`netbox-mlbom`) and `netbox-ai`, by text reference only in the first version (below). Branching and change logging work through NetBox core because every model is a `NetBoxModel`.

## First version and later

**First version:** `AISystem`, `AISystemDeployment`, `AIAssessment`, `AIRegistration`, `AIRegistrationItem`, `AILogStore`, `RegulatoryCalendar`; rules 1–18; the two side effects; the host tabs; the registration pack; the readiness API.
**Later:** a `dcim.Module` tab and an Annex IV hardware view (hosts, sites and their GPU modules); an `AISystemDependency` table linking systems to systems and to OPL-09's (`netbox-mlbom`) `ModelArtifact`, with an acyclic check; Annex IX records (registration of real-world testing under Art. 60); general-purpose AI model records (Arts. 51, 53), which belong with OPL-09; the further Art. 3(8) operator roles; readiness dashboards by tenant and site; a deadline view driven by the calendar; imports from GRC tools.

## Design risks

1. **The law may move again.** The high-risk dates changed once in 2026. The calendar keeps dates out of code, but rules 8, 11 and 12 assume Art. 49, Art. 26(8) and Annex VIII keep their present shape. Regulation 2026/1744 must be read in the Official Journal before building (open question Q2); legal advice is needed on whether it changed Art. 6(3), Art. 26 or Art. 49 beyond dates.
2. **Annex VIII is summarised, not copied.** The item list is a code constant, so a change to the Annex needs a plugin release. The conditional status of A3 and A8 and the Section B deletion are unconfirmed (open questions Q4 and Q5); the Annex must be read in the Official Journal before the first release.
3. **Classification is the operator's act.** The plugin records a class and a rationale; it must not offer a "suggest risk class" function that reads as advice.
4. **Stale site snapshots.** `AISystemDeployment.site` is set on save; moving a VM to another cluster does not update it until the deployment is saved again or refreshed. Computing it at read time instead would make site filtering expensive.
5. **Rules on related rows can be broken afterwards.** Deleting a contact assignment or a log store does not re-run the system's `clean()`; the readiness panel is the only signal. Blocking such deletions would need signal handlers on a core model, which was judged too intrusive for the first version.
6. **Public-authority flag.** A tenant custom field is a blunt instrument; a body may be a public authority for one system and not for another. Moving the flag to the system is an option.
7. **Retention rule scope.** Rule 7 tests six months only where logs are under the deployer's control; a provider-held log gives no measurable check, so the warning is the honest result.
8. **Prohibited practices (Art. 5)** are a class label only; a screening list would need legal drafting.
9. **Buyers.** GRC tools may already serve the same compliance officers; the plugin's value is the join to hosts and sites. This has not been tested with users.

### Overlap with other plugins and NetBox

- **`netbox-ai`** (AGPL-3.0; targets NetBox 4.6; 0 stars; 43 commits as read on 21 Dec 2026; its README says live verification is outstanding). It models deployment intent: `ModelCatalog`, `ModelVariant`, `GpuDevice`, `InferenceDeployment`, `GatewayRoute`. The README shows no risk class, registration, assessment or log-retention object. The two are complementary. This plugin imports nothing from `netbox-ai`, copies none of its code, and refers to an `InferenceDeployment` only by URL or text. Whether importing an AGPL-3.0 plugin's models would bind this plugin's licence is a question for legal advice (open question Q8); the reference-only design avoids it.
- **NetBox Custom Objects** can hold such records but cannot enforce the cross-field rules above.
- **NetBox Labs products** (Copilot, MCP server, Agents) are about AI operating NetBox, not about governing AI systems, per the documents read; a Labs page titled "Govern" has not been opened (open question Q9).
- **OPL-09 (`netbox-mlbom`)** holds model-level records. The link between the two is a later item.

## Sources

- <https://artificialintelligenceact.eu/article/3/>
- <https://artificialintelligenceact.eu/article/6/>
- <https://artificialintelligenceact.eu/article/26/>
- <https://artificialintelligenceact.eu/article/27/>
- <https://artificialintelligenceact.eu/article/49/>
- <https://artificialintelligenceact.eu/article/51/>
- <https://artificialintelligenceact.eu/article/53/>
- <https://artificialintelligenceact.eu/article/113/>
- <https://artificialintelligenceact.eu/annex/3/>
- <https://artificialintelligenceact.eu/annex/4/>
- <https://artificialintelligenceact.eu/annex/8/>
- <https://artificialintelligenceact.eu/annex/9/>
- <https://eur-lex.europa.eu/eli/reg/2026/1744/oj/eng> (fetched 21 Dec 2026; no text returned)
- <https://www.efta.int/eea-lex/32026R1744>
- <https://www.iso.org/standard/42005>
- <https://www.isms.online/iso-42001/annex-a-controls/a-4-resources-for-ai-systems/a-4-5-system-and-computing-resources/> (secondary)
- <https://myctrl.tools/frameworks/nist-ai-600-1/gv-1-6-1> (secondary)
- The `netbox-ai` project's README on GitHub (read 21 Dec 2026)
- NetBox 4.7.6 code: `netbox/models/__init__.py`, `netbox/models/features.py`, `tenancy/models/contacts.py`, `dcim/choices.py`, `virtualization/models/virtualmachines.py`, `virtualization/models/clusters.py`, `dcim/models/mixins.py`, `ipam/constants.py`, `dcim/migrations/initial_data/module_type_profiles/gpu.json`, `docs/plugins/development/models.md`

Articles 51 and 53 are listed for the later general-purpose AI model records; the exponent in Art. 51(2) has not been read (open question Q10).

## Open questions

Q1. Do the artificialintelligenceact.eu pages reproduce the consolidated Official Journal text of Regulation (EU) 2024/1689 exactly? It would be settled by comparing the Articles and Annexes used (3, 6, 26, 27, 49, Annexes III, IV, VIII) with the Official Journal text; every rule that cites an Article depends on it.

Q2. What are the text, adoption date, entry-into-force date and application dates of Regulation (EU) 2026/1744, and did it change Art. 6(3), Art. 26 or Art. 49 beyond dates? It would be settled by reading the regulation in the Official Journal (the EUR-Lex page returned no text); legal advice is needed on whether any change affects rules 8, 11 and 12. The `RegulatoryCalendar` dates stay unconfirmed until then.

Q3. What is the exact wording of the ISO/IEC 42001:2023 Annex A.4.5 control, and what is the exact action ID in NIST AI 600-1 for the inventory action under GOVERN 1.6 (`GV-1.6-001` is from a secondary source)? It would be settled by reading the standards' own texts; no rule uses either.

Q4. Does Annex VIII Section A use the words "where applicable" for items 3 (authorised representative) and 8 (notified body certificate)? It would be settled by reading Annex VIII in the Official Journal; it decides whether these items are flagged conditional in the item list behind rule 12.

Q5. Which act deleted Annex VIII Section B items 7 (summary of grounds) and 9 (Member States)? It would be settled by reading Annex VIII in the Official Journal; the Section B item list and its required flags depend on it.

Q6. Does Art. 49(3) except Annex III point 2 from registration by public-authority deployers? It would be settled by reading Art. 49 in the Official Journal and, if unclear, by legal advice; rule 11 applies to all eight areas until then.

Q7. Does the EU database for high-risk AI systems have a machine interface that accepts registrations? It would be settled by reading the database's published documentation; until then the registration pack is an export for manual entry.

Q8. Would importing the models of an AGPL-3.0 plugin (`netbox-ai`) bind this plugin's licence? It would be settled by legal advice; the reference-only design avoids the question.

Q9. Does the NetBox Labs page titled "Govern" describe a product that overlaps with this plugin? It would be settled by opening and reading the page.

Q10. What is the exponent in Art. 51(2) of the Act? It would be settled by reading Art. 51 in the Official Journal; it matters only for the later general-purpose AI model records.
