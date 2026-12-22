# OPL-14. AI incident register (`netbox-ai-incidents`)

- Package: `netbox-ai-incidents`
- Status: Proposal; nothing is built.
- NetBox version: 4.7.6.

## Problem

When a high-risk AI system is involved in a serious incident, its provider must report it to the market surveillance authority of the Member State where the incident occurred, within a few days. The facts that decide who to tell and how fast (which site, which host, which model version, when the team first knew) are scattered across a ticket tool, a chat thread and a monitoring system. NetBox already holds the *where*: sites, devices, virtual machines, services, tenants and contacts. Ticketing and governance tools hold the workflow but not the infrastructure join. The plugin makes the join and keeps a deadline clock beside it. It stays small on purpose: a register and a clock, not an incident-response tool.

**What this is and is not.** The plugin records AI incidents, links them to the infrastructure they touched, and computes reporting deadlines from dates and facts that a person enters. It is not legal advice. It does not decide whether an incident is a serious incident, whether it is reportable, who must report, or to whom. A person decides each of these, and the plugin stores who decided, when and why. Every legal value below is a default stored in an editable rule table (rule 3), so a change in law, or a different reading by legal advisers, is a data change. The plugin shows on every incident page: "A record and a deadline clock. It does not confirm that a legal duty is met."

## Standards

- **EU AI Act, Regulation (EU) 2024/1689, Article 73** ("Reporting of serious incidents"). Read word for word on 21 December 2026 on artificialintelligenceact.eu, which states that it reproduces the text as published in the Official Journal; EUR-Lex returned an empty page when fetched, so the text has not been compared with EUR-Lex (open question Q1).
  - Para 1: providers of high-risk AI systems placed on the Union market report any serious incident to the market surveillance authorities of the Member States where that incident occurred.
  - Para 2: the report is made immediately after the provider has established a causal link between the AI system and the serious incident, or the reasonable likelihood of such a link, and in any event not later than **15 days** after the provider or, where applicable, the deployer becomes aware of the serious incident. The period "shall take account of the severity of the serious incident".
  - Para 3: in the event of a widespread infringement or a serious incident as defined in Article 3, point (49)(b), the report is provided immediately, and not later than **two days** after the provider or, where applicable, the deployer becomes aware of that incident.
  - Para 4: in the event of the death of a person, the report is provided immediately after the provider or the deployer has established, or as soon as it suspects, a causal relationship between the high-risk AI system and the serious incident, but not later than **10 days** after the date on which the provider or, where applicable, the deployer becomes aware of the serious incident.
  - Para 5: where necessary to ensure timely reporting, the provider or, where applicable, the deployer may submit an initial report that is incomplete, followed by a complete report.
  - Para 6: following the report, the provider investigates without delay (including a risk assessment and corrective action), cooperates with the competent authorities, and does not alter the AI system in a way that may affect any subsequent evaluation of the causes before informing the competent authorities of such action.
  - Para 7: on receiving a notification about a serious incident under Article 3, point (49)(c), the market surveillance authority informs the national public authorities or bodies referred to in Article 77(1). The Commission develops dedicated guidance, to be issued by 2 August 2025.
  - Para 8: the market surveillance authority takes measures under Article 19 of Regulation (EU) 2019/1020 within seven days of receiving the notification. This is the authority's duty, not a clock on the reporter.
  - Para 9: for high-risk AI systems referred to in **Annex III** placed on the market or put into service by providers subject to Union instruments with equivalent reporting obligations, notification is limited to serious incidents under Article 3, point (49)(c).
  - Para 10: for high-risk AI systems that are safety components of devices, or are themselves devices, covered by Regulations (EU) 2017/745 and (EU) 2017/746, notification is limited to serious incidents under Article 3, point (49)(c), and is made to the **national competent authority** chosen for that purpose by the Member States where the incident occurred.
  - Para 11: national competent authorities notify the Commission of any serious incident, whether or not they have taken action on it, under Article 20 of Regulation (EU) 2019/1020.
- **Article 3 definitions**, read word for word on the same site: point (3) provider, point (4) deployer, point (26) market surveillance authority ("the national authority carrying out the activities and taking the measures pursuant to Regulation (EU) 2019/1020"), point (49) serious incident: "an incident or malfunctioning of an AI system that directly or indirectly leads to any of the following: (a) the death of a person, or serious harm to a person's health; (b) a serious and irreversible disruption of the management or operation of critical infrastructure; (c) the infringement of obligations under Union law intended to protect fundamental rights; (d) serious harm to property or the environment", and point (61) **widespread infringement** (an act or omission contrary to Union law protecting the interest of individuals that harms, or is likely to harm, the collective interests of individuals in at least two Member States other than the one where it originated or where the provider, its representative or the deployer is established, or that has common features and occurs concurrently in at least three Member States; summarised, read the definition in full before relying on it).
- **Regulation (EEC, Euratom) No 1182/71** (periods, dates and time limits), Article 3, read word for word on legislation.gov.uk ("as adopted by EU" version) on 21 December 2026: for a period in days calculated from an event, the day of the event is not counted (Art. 3(1)); the period starts at the beginning of the first hour of the first day and ends with the expiry of the last hour of the last day (Art. 3(2)(b)); it includes public holidays, Sundays and Saturdays unless expressly excepted (Art. 3(3)); if the last day is a public holiday, Sunday or Saturday the period ends with the expiry of the last hour of the following working day (Art. 3(4)); any period of two days or more includes at least two working days (Art. 3(5)). Whether this Regulation governs Article 73 periods is open (open question Q2); it is cited because it is the EU's general rule, not because a source applies it to the AI Act.
- **Commission draft guidance and reporting template**, published for consultation on 26 September 2025, comments to 7 November 2025. The consultation page and the template file have not been read, and whether a final version exists was not found (open question Q3). The plugin uses its own field set and maps to the Commission template only after a final version is read.
- **Application dates are uncertain, and the plugin does not hard-code them.** The Article 73 page read on 21 December 2026 states that the article applies from 2 August 2026 under Article 113. Regulation (EU) 2026/1744 (the "Digital Omnibus on AI") is reported to move Annex III high-risk obligations to 2 December 2027 and Annex I obligations to 2 August 2028. The text of 2026/1744 could not be read (EUR-Lex returned an empty page, the EFTA page refused the request), so these dates and how the Omnibus treats Article 73 are open (open question Q4). Each rule row has a `valid_from` date that an administrator sets, and the plugin shows the date and its source on every incident.
- **Other regimes** an incident may also trigger (data protection, network and information security, financial-sector resilience, product safety, medical-device vigilance) are recorded as notices with user-entered deadlines. The plugin computes none of them, because none has been read for this specification.

## Data model

All models extend `NetBoxModel`, so each has change logging, journal entries, tags and custom fields. In the NetBox 4.7.6 code (read on 21 December 2026): `dcim.Device`, `dcim.Site`, `ipam.Service` (its parent is a generic relation, `parent_object_type` + `parent_object_id`), `ipam.Prefix`, `virtualization.VirtualMachine`, `virtualization.Cluster`, `tenancy.Tenant`, `tenancy.Contact`, `tenancy.ContactAssignment` (generic `object_type` + `object_id`, with `role` and `priority`), `users.Token` and `core.ObjectChange` all exist. `NetBoxModel` does **not** include `ContactsMixin` in 4.7.6, so `AIIncident` also mixes in `netbox.models.features.ContactsMixin`; further people (legal advisers, data-protection officer, communications) are attached through `tenancy.ContactAssignment` with roles, while the people a rule depends on stay explicit foreign keys. No plugin field is called `owner`, because NetBox's `PrimaryModel` uses that name (`OwnerMixin`). Generic relations use `ContentType` plus an object id, limited by `limit_choices_to` to the listed models.

**ReportingRule** (the editable rule table; the defaults are seeded by a migration with `verified = false` until an administrator confirms them).

- `code` (unique, for example `AIA-73-2`), `name`, `legal_basis` (text: instrument, article, paragraph), `trigger` (choice `any_serious_incident`, `widespread_infringement_or_limb_b`, `death`), `deadline_value` (positive integer), `deadline_unit` (choice `hours`, `days`), `counting` (choice `elapsed_time`, `calendar_days_end_of_day`; see rule 4 and open question Q2), `valid_from`, `valid_to` (nullable dates), `source_url`, `verified` (boolean), `verified_by` (FK `tenancy.Contact`, nullable), `verified_on` (nullable date), `note`.
- Seeded rows, values from Article 73 as read: `AIA-73-2` trigger `any_serious_incident`, 15 days; `AIA-73-3` trigger `widespread_infringement_or_limb_b`, 2 days; `AIA-73-4` trigger `death`, 10 days. All three use `counting = elapsed_time`. `valid_from` is left empty on purpose, so a seeded rule starts no clock until an administrator sets it.

**ReportingAuthority** (a hand-kept directory; no official machine-readable directory was found, and whether one exists is open, open question Q5).

- `name`, `kind` (choice `market_surveillance_authority`, `national_competent_authority`, `other`; Article 73 para 10 sends some reports to a national competent authority), `member_state` (choice: the 27 EU Member States, ISO 3166-1 alpha-2), `competence_note` (for example "medical devices"), `reporting_url`, `reporting_email`, `contact` (FK `tenancy.Contact`, nullable), `last_checked_on`, `source_url`.

**AIIncident**: the central record.

- Identity: `reference` (generated, `AII-<year>-<number>`, unique, read-only), `title`, `description`, `tenant` (FK `tenancy.Tenant`, nullable), `owner_contact` (FK `tenancy.Contact`, nullable while `draft`), `status` (choice, below).
- System link: `ai_system` (generic relation, limited to the AI system model of `netbox-ai-register` (OPL-08) when that plugin is installed; otherwise unused), `system_name` (text, required, kept so the incident survives deletion of the register object), `system_version` (text), `deployment` (generic relation to `dcim.Device`, `virtualization.VirtualMachine`, `virtualization.Cluster` or `ipam.Service`, nullable).
- Role: `role` (choice `provider`, `deployer`, `both`; terms of Article 3(3) and 3(4); a recorded choice, not a determination), `provider_contact` (FK `tenancy.Contact`, nullable), `provider_notified_at` (datetime, nullable).
- Place and time: `member_state` (the country where the incident occurred, same 27-value choice), `site` (FK `dcim.Site`, nullable), `occurred_at` (datetime, nullable), `occurred_at_precision` (choice `exact`, `approximate`, `unknown`), `awareness_at` (timezone-aware datetime, stored in UTC), `awareness_basis` (text: who knew, how, and why this is the moment of awareness; a legal judgement the person writes down), `day_time_zone` (IANA time-zone name, required when a matching rule uses `calendar_days_end_of_day`).
- Classification, entered by a person: `limb_a_health`, `limb_b_critical_infrastructure`, `limb_c_fundamental_rights`, `limb_d_property_environment` (four booleans following Article 3(49)(a) to (d)); `death_involved` (boolean); `widespread_infringement` (boolean, the person's own finding under Article 3(61)); `reporting_scope_limited` (boolean) with `limited_basis` (choice `equivalent_union_instrument`, `medical_device`, nullable) for Article 73 paras 9 and 10.
- Causal link: `causal_link` (choice `under_assessment`, `suspected`, `established`, `not_established`), `causal_link_at` (datetime, nullable), `causal_link_note`.
- Decision: `reportable_decision` (choice `undecided`, `reportable`, `not_reportable`), `decided_by` (FK `tenancy.Contact`, nullable), `decided_at` (nullable), `decision_rationale` (text).
- Preservation: `system_altered_before_notice` (boolean) and `alteration_note` (Article 73 para 6).
- Closing: `closed_at` (nullable), `closing_note`.

**Status choices:** `draft`, `assessing`, `reporting_due`, `reported_initial`, `reported_complete`, `investigating`, `closed`, `not_reportable`. A person sets the status; the plugin sets it only where rules 6 and 7 say so.

**IncidentClock**: one row per rule applied to an incident, created and updated by the plugin in `save()` and read-only in forms, CSV import and the REST API.

- `incident` (FK, CASCADE), `rule` (FK `ReportingRule`, PROTECT), `starts_at` (copied from `awareness_at`), `due_at` (computed), `status` (choice `running`, `met`, `missed`, `void`), `met_at` (nullable), `void_reason` (text).
- The effective deadline of an incident is the earliest `due_at` among its `running` clocks.

**IncidentReport**: one row per submission to an authority.

- `incident` (FK, PROTECT, so an incident with reports cannot be deleted), `kind` (choice `initial_incomplete`, `initial_complete`, `follow_up`, `final`), `authority` (FK `ReportingAuthority`, PROTECT), `status` (choice `draft`, `submitted`, `acknowledged`), `submitted_at` (nullable), `submitted_by` (FK `tenancy.Contact`, nullable), `channel` (choice `portal`, `email`, `post`, `other`), `authority_reference` (the authority's own case number), `template_label` (text such as "Commission draft of 26 Sep 2025"), `document_url` (a link to the stored report, never the document body), `late_reason` (text), `note`.
- Article 73 para 5 names only an incomplete initial report and a complete report. `follow_up` and `final` are the plugin's own labels for later updates.

**IncidentAffectedAsset**: the join this plugin exists for.

- `incident` (FK, CASCADE), `asset` (generic relation to `dcim.Device`, `virtualization.VirtualMachine`, `virtualization.Cluster`, `ipam.Service`, `ipam.Prefix` or `dcim.Site`), `involvement` (choice `origin`, `affected`, `evidence_source`, `mitigation`), `note`.

**IncidentEvidence** (later version)

- `incident` (FK, CASCADE), `kind` (choice `object_change`, `agent_run`, `log_link`, `ticket_link`, `document_link`, `other`), `object_change` (FK `core.ObjectChange`, nullable, SET_NULL), `agent_run` (generic relation to the run or action model of `netbox-agent-ledger` (OPL-07), when installed), `url`, `description`, `collected_at`, `sha256` (optional digest of an external file).

**OtherRegimeNotice** (later version; the "other incident obligations" the Commission draft template asks about).

- `incident` (FK, CASCADE), `regime` (choice `data_protection`, `network_and_information_security`, `financial_sector_resilience`, `product_safety`, `medical_device`, `sector_specific`, `other`), `authority_name`, `reference`, `deadline_at` (entered by a person), `status` (choice `not_applicable`, `to_assess`, `due`, `submitted`), `note`.

## Rules enforced on save

Validation sits in each model's `clean()`, so the UI, REST API and CSV import reject the same input. Derived rows (clocks) are written in `save()` inside the same transaction, after `clean()` has passed. "Refused" means a `ValidationError`; "warning" means a message on the page that blocks nothing.

1. **Times are consistent.** `awareness_at`, `occurred_at`, `causal_link_at`, `provider_notified_at` and `submitted_at` carry a time zone. `awareness_at` is not before `occurred_at` unless `occurred_at_precision = unknown`. No time lies more than 24 hours after the moment of saving.
2. **Leaving draft needs the facts a deadline depends on.** An incident whose status is not `draft` has `awareness_at`, `member_state`, `owner_contact` and `role`.
3. **The rule table is data.** `deadline_value` is at least 1; `valid_to` is not before `valid_from`; two `verified` rules with the same `trigger` do not overlap in validity. Changing `deadline_value`, `deadline_unit` or `counting` of a rule recomputes the `running` clocks that use it and writes a journal entry on each affected incident.
4. **Clocks are computed, not typed.** When an incident is saved with `awareness_at` set and `reportable_decision` other than `not_reportable`, the plugin keeps exactly one clock per rule that is valid on `awareness_at` (`valid_from` set and not after it, `valid_to` empty or not before it) and whose trigger holds: `any_serious_incident` when at least one limb is set; `widespread_infringement_or_limb_b` when `widespread_infringement` or `limb_b_critical_infrastructure` is set; `death` when `death_involved` is set. `due_at` is computed as follows. `elapsed_time`: `awareness_at` plus the value in hours, or the value × 24 hours. `calendar_days_end_of_day` (days only): the date of `awareness_at` in `day_time_zone`, plus the value in days, at 23:59:59.999999 in that zone; this follows Articles 3(1) and 3(2)(b) of Regulation 1182/71 but does **not** apply its Articles 3(4) and 3(5) (weekends, public holidays, two working days), so it can be earlier than the 1182/71 result and never later. An incident for which no rule matches shows "no applicable rule", never a default deadline. A clock whose trigger no longer holds is set to `void` with the reason "trigger no longer holds", never deleted.
5. **Classification does not contradict itself (refused).** `death_involved` requires `limb_a_health`, because Article 3(49)(a) names the death of a person. `reportable_decision = reportable` requires at least one limb. The plugin never sets a limb or `widespread_infringement` itself.
6. **A decision has an author.** `reportable_decision` other than `undecided` requires `decided_by`, `decided_at` and a non-empty `decision_rationale`. `not_reportable` sets the status to `not_reportable` and voids running clocks with the reason "decided not reportable".
7. **Timeliness is recorded, not judged.** When the first `IncidentReport` of kind `initial_incomplete` or `initial_complete` reaches `status = submitted`, every running clock of the incident stops: `met` with `met_at = submitted_at` if `submitted_at` is not after its `due_at`, otherwise `missed`. A `missed` clock requires `late_reason` on that report. The plugin's reading that an incomplete initial report stops the clock rests on Article 73 para 5 ("where necessary to ensure timely reporting"); it is an interpretation (open question Q6). A `submitted_at` before `awareness_at` is refused. A submitted report sets the incident status to `reported_initial` or `reported_complete` if it was earlier in the list.
8. **An incomplete initial report is followed up.** An incident cannot move to `closed` while its latest submitted report is `initial_incomplete`.
9. **Closing needs an outcome.** `closed` requires `closed_at` and either a submitted report of kind `initial_complete` or `final` with an `authority_reference`, or `reportable_decision = not_reportable`. A report with `status` other than `draft` cannot be deleted (refused in `delete()`), and an incident with reports cannot be deleted (PROTECT), so the register keeps the record of what was told to whom.
10. **The right authority (refused unless explained).** An `IncidentReport` whose `authority.member_state` differs from the incident's `member_state` requires a non-empty `note`. When `limited_basis = medical_device`, an authority of kind `market_surveillance_authority` shows a warning that Article 73 para 10 names the national competent authority.
11. **Alteration before notice.** `system_altered_before_notice = true` requires `alteration_note`, and the incident shows a warning (Article 73 para 6).
12. **Limited scope.** `reporting_scope_limited = true` requires `limited_basis`. When it is true and `limb_c_fundamental_rights` is false, the incident shows the warning "paras 9 and 10 limit notification to Article 3(49)(c) incidents". The plugin does not refuse and does not void clocks: scope is a legal judgement.
13. **Deployer role.** `role = deployer` requires `provider_contact`; `provider_notified_at`, when set, is not before `awareness_at`.
14. **Awareness is not rewritten silently.** After a report is submitted, a change to `awareness_at` requires a change message (`changelog_message`, available on NetBox 4.7 forms and REST writes), and the change log keeps old and new values. Whether `changelog_message` can be made required for one field change has not been confirmed (open question Q7).
15. **Evidence is typed.** An `IncidentEvidence` row of kind `object_change` names an `object_change`; of kind `log_link`, `ticket_link` or `document_link` names a `url`; `sha256`, when given, is exactly 64 hexadecimal characters.
16. **Assets belong to a known type.** `IncidentAffectedAsset.asset` accepts only the six listed core types; `involvement = origin` appears at most once per incident.

## UI, API and integrations

- **Incident page:** facts, the effective deadline with its counting mode, rule code and `valid_from` source, the clock rows, reports, affected assets with their sites, contacts, and the journal. A countdown is computed in the browser from `due_at`.
- **Dashboard:** open incidents ordered by effective deadline, overdue ones in red, incidents with `reportable_decision = undecided`, and seeded rules still `verified = false`.
- **Tabs on core objects:** an "AI incidents" tab on `dcim.Device`, `virtualization.VirtualMachine`, `dcim.Site` and `ipam.Service`, so an engineer sees past incidents on a host before touching it.
- **REST and GraphQL:** every model, nested brief objects, filters on status, member state, trigger, due date range and affected asset. Clock rows are read-only.
- **Notifications:** a scheduled NetBox job marks clocks `missed` after `due_at`. NetBox event rules on the incident can send a webhook; a reminder before a deadline is sent by that job at an offset the administrator sets (default none). The plugin never sends anything to an authority.
- **Export:** JSON and CSV of an incident in the plugin's own field names. A mapping to the Commission template is built after a final template is read.
- **Integrations:** optional generic relations to the AI system register (`netbox-ai-register`, OPL-08) and to run records of the agent action ledger (`netbox-agent-ledger`, OPL-07); with neither installed the plugin works from `system_name`. Exchange with a ticket tool through a webhook or a script; no ticket tool has been examined.

## First version and later

**First version:** `ReportingRule`, `ReportingAuthority`, `AIIncident` (with `ContactsMixin`), `IncidentClock`, `IncidentReport`, `IncidentAffectedAsset`; rules 1 to 11 and 13; the dashboard and the device tab.

**Later:** `IncidentEvidence`, `OtherRegimeNotice`, rules 12 and 14 to 16, reminders, the other core-object tabs, the mapping to the Commission template.

## Design risks

1. **Legal start date (high).** Article 73 applies from 2 August 2026 on the page read; the Omnibus may move high-risk obligations to 2 December 2027 and 2 August 2028, but its text has not been read (open question Q4). Every rule has an administrator-set `valid_from`, and the plugin shows "legal date not confirmed" while a rule is `verified = false`.
2. **How days are counted (high).** The Act says "days". Regulation 1182/71 (read) excludes the day of awareness and extends a period ending on a weekend or public holiday, but whether it governs Article 73 is not confirmed (open question Q2), and public holidays differ by Member State. The plugin defaults to `elapsed_time` (awareness plus N × 24 hours), which is never later than the 1182/71 result, and offers `calendar_days_end_of_day` without holiday extension. A holiday calendar is out of scope.
3. **"Immediately" is not computable.** Paras 2 to 4 also require reporting "immediately" after a causal link is established or suspected. The plugin shows `causal_link_at` next to the deadline and computes nothing from it.
4. **Awareness is a legal judgement.** When a provider or deployer "becomes aware" is not defined in the text read. The plugin stores the person's date and written basis and does not infer it from tickets or alerts.
5. **Who must report.** Paras 2 to 5 name the deployer "where applicable"; when that applies is not settled (open question Q8). `role` is recorded, not determined.
6. **Severity shortens the period.** Para 2 says the period "shall take account of the severity". The plugin computes only the maximum periods of the rule table.
7. **Template churn.** The Commission template was a draft in September 2025 and a final version was not found (open question Q3). Exports carry `template_label` and the plugin version.
8. **Authority directory.** No official list of market surveillance or national competent authorities per sector and country was found (open question Q5). `last_checked_on` and `source_url` make the age visible.
9. **Personal data and secrets.** Incident descriptions can contain personal data and security detail. The plugin stores links to documents, not documents, and its object permissions should be limited to a compliance group. Retention is not specified here (open question Q9).
10. **Deadline accuracy is only as good as the dates entered.** The page text in "What this is and is not" says so on every incident.
11. **Overlap with the AI system register.** Which plugin owns "deployment" and "affected infrastructure" must be decided once; this specification keeps affected assets in the incident and only references the system.

### Where this data already lives

- Incident workflow, assignment and communication sit in IT service management and governance, risk and compliance tools. No product has been named or compared (open question Q10).
- The AI Act gives the provider (and, where applicable, the deployer) a duty to report; it names no tool.
- **GitHub search (api.github.com/search/repositories, unauthenticated, 21 December 2026):** "netbox ai incident" returned one repository, a network-automation demo that is not a plugin; "netbox plugin incident" returned `netbox-incidents-plugin`, described as registering and tracking network incidents and outages; "netbox incident" returned eight repositories, none an AI incident or Article 73 register by its description. Only names and descriptions were read; no code was opened. So no existing NetBox plugin for AI incidents was found, and one plugin for network incidents exists that a team might extend instead.

## Sources

- <https://artificialintelligenceact.eu/article/73/> (Article 73, read word for word, 21 December 2026)
- <https://artificialintelligenceact.eu/article/3/> (definitions 3(3), 3(4), 3(26), 3(49), 3(61), read word for word)
- <https://www.legislation.gov.uk/eur/1971/1182/article/3/adopted> (Regulation 1182/71, Article 3, as adopted, read word for word)
- <https://eur-lex.europa.eu/eli/reg/2026/1744/oj> and the EUR-Lex HTML pages for 2024/1689 and 1182/71 (empty answer when fetched); <https://www.efta.int/eea-lex/32026R1744> (HTTP 403)
- <https://digital-strategy.ec.europa.eu/en/consultations/ai-act-commission-issues-draft-guidance-and-reporting-template-serious-ai-incidents-and-seeks> (draft guidance and template, 26 September 2025; not read)
- NetBox 4.7.6 code, model lookup (21 December 2026)
- <https://api.github.com/search/repositories> (queries listed above)

## Open questions

Q1. Does the text of Articles 73 and 3 of Regulation (EU) 2024/1689 on artificialintelligenceact.eu equal the text in the Official Journal? EUR-Lex returned an empty page when fetched. A word-for-word comparison with the Official Journal text would settle it, and it decides whether the seeded values (15, 2 and 10 days) can be marked confirmed.

Q2. Does Regulation 1182/71 govern the "days" of Article 73, and how are they counted? The seeded rules use `counting = elapsed_time`, and `calendar_days_end_of_day` applies only Articles 3(1) and 3(2)(b) of 1182/71. Legal advice is needed to decide whether Articles 3(4) and 3(5) also apply and how public holidays of the Member State are to be handled.

Q3. What are the content and status of the Commission's reporting template for serious incidents? The draft of 26 September 2025 and its consultation page have not been read, and a final version was not found. Reading the draft, and finding out whether a final version exists, would settle `template_label`, the field set of `IncidentReport` and the later mapping and export.

Q4. What does Regulation (EU) 2026/1744 (the "Digital Omnibus on AI") say about Article 73 and about application dates? Its text could not be read. Reading it in the Official Journal would settle the `valid_from` values and the "legal date not confirmed" display, and whether Article 73 itself changed.

Q5. Does an official machine-readable directory of market surveillance authorities and national competent authorities, per country and sector, exist? None was found. An official directory would replace the hand-kept `ReportingAuthority` rows or give them an import source.

Q6. Does an incomplete initial report (Article 73 para 5) stop the reporting clock? Rule 7 assumes it does, based on the words "where necessary to ensure timely reporting". Legal advice is needed; the answer decides whether rule 7 stops all running clocks at the first submitted initial report.

Q7. Can NetBox's `changelog_message` be made required for a change to one field only (`awareness_at` after a report is submitted)? This has not been confirmed in the NetBox 4.7.6 code. A test on a form and a REST write would settle it, and decides how rule 14 is built.

Q8. When does the duty to report apply to the deployer rather than the provider ("where applicable" in paras 2 to 5)? It is not settled in the text read. Legal advice is needed; until then `role` is recorded, and rule 13 only requires a provider contact for the deployer role.

Q9. What retention period applies to incident records, which can hold personal data and security detail? None is specified. Legal advice, including data-protection advice, is needed.

Q10. Which IT service management and governance, risk and compliance tools hold incident workflow today, and how should the plugin exchange data with them? None has been examined. Examining at least one such tool and its webhook or API would settle the integration design.
