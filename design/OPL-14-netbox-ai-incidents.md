# OPL-14. AI incident register (`netbox-ai-incidents`)

- Package: `netbox-ai-incidents`
- Status: Proposal; nothing is built
- NetBox: 4.7.6

## Problem

When a high-risk AI system is involved in a serious incident, its provider may have to report it to the authorities within 2 to 15 days. The facts that decide who to tell and how fast (which site, which host, which version, when the team first knew) are scattered across a ticket tool, a chat thread and a monitoring system. NetBox already holds the *where*: sites, devices, virtual machines, services, tenants and contacts. Ticketing and governance tools hold the workflow but not the link to the infrastructure. The plugin makes that link and keeps a deadline clock beside it. It stays small on purpose: a register and a clock, not an incident-response tool.

**What this is and is not.** The plugin records AI incidents, links them to the infrastructure they touched, and computes reporting deadlines from dates and facts that a person enters. It is not legal advice. It does not decide whether an incident is serious, whether it is reportable, who must report, or to whom. A person decides each of these, and the plugin stores who decided, when and why. Every period and date from the law is a row in an editable rule table. Every incident page shows: "A record and a deadline clock. It does not confirm that a legal duty is met."

## Standards

**EU AI Act, Regulation (EU) 2024/1689** ("the Act"), as amended by **Regulation (EU) 2026/1744** ("Digital Omnibus on AI") of 8 July 2026, in force since 27 July 2026. The amendment did not change Art. 73 itself; it added Art. 75(1a).

- **Art. 73(1):** providers of high-risk AI systems report a serious incident to the market surveillance authorities of the Member States where it occurred.
- **Art. 73(2):** immediately after a causal link, or its reasonable likelihood, is established, and not later than **15 days** after the provider or, where applicable, the deployer becomes aware of the incident.
- **Art. 73(3):** not later than **two days** after awareness for a widespread infringement or an incident under Art. 3(49)(b).
- **Art. 73(4):** not later than **10 days** after awareness when a person has died.
- **Art. 73(5):** an incomplete initial report may be submitted to report in time, followed by a complete one.
- **Art. 73(6):** the provider investigates, and performs no investigation that alters the system in a way that may affect a later evaluation of the causes before informing the authorities.
- **Art. 73(9) and (10):** for some Annex III systems under equivalent reporting duties, and for medical devices, only incidents under Art. 3(49)(c) are notified; for medical devices to the national competent authority chosen for that purpose.
- **Art. 75(1) and (1a):** some systems are supervised by the AI Office, for example those built on a general-purpose model of the same provider, with exceptions. Their providers report serious incidents to the **AI Office** instead; Art. 73(2) to (9) apply correspondingly.
- **Art. 26(5):** a deployer that identifies a serious incident immediately informs first the provider, then the importer or distributor and the market surveillance authorities. If it cannot reach the provider, Art. 73 applies to it correspondingly.
- **Art. 60(7):** an incident during a test in real world conditions is reported under Art. 73 as well.
- **Art. 3(49):** a serious incident leads directly or indirectly to (a) the death of a person or serious harm to a person's health; (b) a serious and irreversible disruption of the management or operation of critical infrastructure; (c) the infringement of obligations under Union law intended to protect fundamental rights; (d) serious harm to property or the environment. **Art. 3(61)** defines a widespread infringement.

**Date of application.** Art. 113 applies the Act from 2 August 2026. Its later dates, 2 December 2027 for Annex III systems and 2 August 2028 for Annex I systems, cover Chapter III Sections 1 to 3, among them the classification in Art. 6 and the deployer duties in Art. 26. Art. 73 is in Chapter IX and is not among them. How a reporting duty for high-risk systems works before their classification applies is a legal question. The rule table is therefore seeded with 2 August 2026, the earliest reading, and an administrator changes the date when the organisation works with another one.

**Systems outside Art. 73.** For high-risk systems tied to products in Section B of Annex I, only Art. 6(1), Art. 60a and Arts. 102 to 112 apply, and Arts. 57 to 59 under a condition (Art. 2(2)); Art. 73 does not. A high-risk system that was on the market before the Chapter III date is covered only after a significant change in design, and one intended to be used by public authorities in any case by 2 August 2030 (Art. 111(2)). Whether either case applies is the operator's decision. It is recorded as `not_reportable` with its rationale, which stops the clocks.

**Counting days.** Regulation (EEC, Euratom) No 1182/71 sets the general rules for periods in acts of the Council and the Commission. The day of the event is not counted (Art. 3(1)); the period ends with the last hour of its last day (Art. 3(2)(b)); a last day on a public holiday, Sunday or Saturday moves to the next working day (Art. 3(4)); a period of two days or more includes at least two working days (Art. 3(5)). The Act does not say how its days are counted. The plugin does not decide it: the counting is a field of each rule, and the default is the shorter one.

**Commission draft guidance and reporting template** of 26 September 2025. Both are drafts; no final version was found on 25 December 2026. The draft guidance reads Art. 26(5) "immediately" as within 24 hours and a provider as unreachable when it does not answer within 24 hours (points 47 and 48). It names an initial report as the way to keep the two-day period when facts are still unclear (point 22). The plugin shows these readings as help texts marked "draft" and builds no rule on them.

## Data model

The plugin has eight models. All extend `NetBoxModel`. A foreign key is `PROTECT` unless stated otherwise. A "text" field may be empty unless marked required. All times carry a time zone and are stored in UTC.

Plugin settings:

- `reminder_hours`: list of whole hours before a deadline at which a reminder is sent, default empty (no reminders).
- `reminder_group`: name of the NetBox notification group that receives them, default empty.

The choice of Member States is the 27 EU Member States by ISO 3166-1 alpha-2 code. It is a NetBox `ChoiceSet` with a key, so an operator can extend it through `FIELD_CHOICES`.

**ReportingRule**: the editable rule table.

- `code` (required, unique), `name` (required), `legal_basis` (required): text.
- `trigger`: `any_serious_incident`, `widespread_infringement_or_limb_b` or `death`; required.
- `deadline_value`: positive integer, required. `deadline_unit`: `hours` or `days`; required.
- `counting`: `elapsed_time` or `calendar_days_end_of_day`; default `elapsed_time` (rule 4).
- `valid_from`, `valid_to`: optional dates. A rule without `valid_from` is not in use.
- `source_url`: URL, optional. `note`: text.
- `verified`: boolean, default false; `verified_by`: FK to `tenancy.Contact`, optional; `verified_on`: optional date. They record who compared the row with the law. A change of the trigger, the period, the counting or the validity dates sets `verified` back to false and empties the other two; confirming the row again is a separate save. An unverified rule works, and its deadlines are marked "not confirmed".

A migration seeds three rows with `valid_from` 2 August 2026, `elapsed_time` and `verified = false`:

| Code | Trigger | Period | Basis |
| --- | --- | --- | --- |
| `AIA-73-2` | `any_serious_incident` | 15 days | Art. 73(2) |
| `AIA-73-3` | `widespread_infringement_or_limb_b` | 2 days | Art. 73(3) |
| `AIA-73-4` | `death` | 10 days | Art. 73(4) |

**ReportingAuthority**: a directory kept by hand.

- `name`: text, required. `kind`: `market_surveillance_authority`, `national_competent_authority`, `ai_office` or `other`; required.
- `member_state`: Member State. Required for the first two kinds, empty for `ai_office`, optional for `other`.
- `competence_note`: text, for example "medical devices". An authority without a Member State of its own, such as the European Data Protection Supervisor for Union bodies (Art. 74(9)), is entered as a market surveillance authority for the state in question. `reporting_url`, `source_url`: URLs, optional. `reporting_email`: e-mail address, optional.
- `contact`: FK to `tenancy.Contact`, optional. `last_checked_on`: optional date.
- The pair (`name`, `member_state`) is unique; two rows without a Member State may not share a name either.

**AIIncident**: the central record. It also takes `netbox.models.features.ContactsMixin`, so that legal advisers, data-protection officers and others can be attached with contact roles. The people a rule depends on are explicit foreign keys.

- `reference`: read-only, unique, `AII-<year>-<number>`. The year is that of creation; the number is one more than the highest of that year, taken under a PostgreSQL advisory lock. The reference of a deleted incident can be given out again when it was the highest.
- `title`: text, required. `description`: text. `tenant`: FK to `tenancy.Tenant`, optional. `owner_contact`: FK to `tenancy.Contact`, optional.
- `status`: `draft`, `assessing`, `reporting_due`, `reported_initial`, `reported_complete`, `investigating`, `not_reportable` or `closed`; default `draft`.
- `system_name`: text, required. `system_version`: text.
- `ai_system_type`, `ai_system_id`: optional generic relation to the `AISystem` model of `netbox-ai-register` (OPL-08). Both fields are set together, and only while that plugin is installed; an unchanged reference is accepted later even when its record is gone. `system_name` keeps the incident readable when the record is deleted or the plugin is removed.
- `role`: `provider`, `deployer` or `both`; optional.
- `provider_contact`: FK to `tenancy.Contact`, optional. `provider_notified_at`: optional time. `provider_unreachable`: boolean, default false; `provider_unreachable_note`: text.
- `member_states`: a set of Member States, the places where the incident occurred; empty by default.
- `ai_office_competent`: boolean, default false: a person's finding that Art. 75(1a) sends the report to the AI Office.
- `site`: FK to `dcim.Site`, optional.
- `occurred_at`: optional time. `occurred_at_precision`: `exact`, `approximate` or `unknown`; default `unknown`.
- `awareness_at`: optional time. `awareness_basis`: text: who knew, how, and why this is the moment of awareness. `awareness_change_reason`: text (rule 9).
- `day_time_zone`: IANA time-zone name, optional; empty means NetBox's `TIME_ZONE`. Used for counting in calendar days.
- `limb_a_health`, `limb_b_critical_infrastructure`, `limb_c_fundamental_rights`, `limb_d_property_environment`: booleans, default false, after Art. 3(49)(a) to (d).
- `death_involved`, `widespread_infringement`: booleans, default false.
- `reporting_scope_limited`: boolean, default false; `limited_basis`: `equivalent_union_instrument` (Art. 73(9)) or `medical_device` (Art. 73(10)); optional.
- `causal_link`: `under_assessment`, `suspected`, `established` or `not_established`; default `under_assessment`. `causal_link_at`: optional time. `causal_link_note`: text.
- `reportable_decision`: `undecided`, `reportable` or `not_reportable`; default `undecided`. `decided_by`: FK to `tenancy.Contact`, optional. `decided_at`: optional time. `decision_rationale`: text.
- `system_altered_before_notice`: boolean, default false; `alteration_note`: text.
- `closed_at`: optional time, set if and only if the status is `closed`. `closing_note`: text.

**IncidentClock**: one row per rule applied to an incident. The plugin writes it; it is read-only in the UI and the REST API and has no import.

- `incident`: FK, `CASCADE`. `rule`: FK to `ReportingRule`. The pair is unique.
- `starts_at`: time, a copy of `awareness_at`. `due_at`: time. `state`: `running`, `met`, `missed` or `void`; computed when the row is created. `met_at`: optional time. `void_reason`: text.
- `reminders_sent`: array of integers, default empty: the offsets for which a reminder has gone out.

**IncidentReport**: one submission to one authority.

- `incident`: FK, required. `authority`: FK to `ReportingAuthority`, required.
- `kind`: `initial_incomplete`, `initial_complete`, `follow_up` or `final`; required. Art. 73(5) knows an incomplete initial report and a complete one; the other two are labels of this plugin.
- `status`: `draft`, `submitted` or `acknowledged`; default `draft`.
- `submitted_at`: optional time. `submitted_by`: FK to `tenancy.Contact`, optional. `channel`: `portal`, `email`, `post` or `other`; optional.
- `authority_reference`: text, the authority's case number. `template_label`: text, the form that was used. `document_url`: URL, optional, a link to the stored report. `late_reason`, `note`: text.

"Submitted" below means a report at `submitted` or `acknowledged`. An "initial report" is one of kind `initial_incomplete` or `initial_complete`.

**IncidentAffectedAsset**: the link this plugin exists for.

- `incident`: FK, `CASCADE`. `asset_type`, `asset_id`, required: a generic relation to `dcim.Device`, `dcim.Site`, `virtualization.VirtualMachine`, `virtualization.Cluster`, `ipam.Service` or `ipam.Prefix`.
- `involvement`: `origin`, `affected`, `evidence_source` or `mitigation`; required. `note`: text.
- `asset_label`: text, read-only, the asset's name copied on save. When the asset no longer exists, `save()` leaves it as stored and `clean()` accepts the unchanged reference.
- An asset appears once per incident and involvement.

**IncidentEvidence**: a pointer to a piece of evidence, never the evidence itself.

- `incident`: FK, `CASCADE`. `kind`: `object_change`, `agent_run`, `log_link`, `ticket_link`, `document_link` or `other`; required.
- `change_id`: optional positive integer, the id of a NetBox change-log row. `change_time` (time), `change_user`, `change_action`, `change_object` (text): read-only copies of its fields.
- `url`: URL, optional. `reference`: text, for example the id of a run in the agent action ledger (OPL-07). `description`: text. `collected_at`: optional time. `sha256`: text, the digest of an external file.

The change-log row is copied and not linked, because NetBox deletes change-log rows after its retention period.

**OtherRegimeNotice**: a report the same incident may need under another law.

- `incident`: FK, `CASCADE`. `regime`: `data_protection`, `network_and_information_security`, `financial_sector_resilience`, `product_safety`, `medical_device`, `sector_specific` or `other`; required.
- `authority_name`, `reference`, `note`: text. `status`: `to_assess`, `not_applicable`, `due` or `submitted`; default `to_assess`. `deadline_at`, `submitted_at`: optional times, entered by a person. The plugin computes no deadline of another law.

## Rules enforced on save

The rules sit in each model's `clean()`, so the UI form, CSV import and the REST API refuse the same input. A *warning* appears on the incident page and blocks nothing. Clocks are written in `save()`, in the same transaction.

**The rule table**

1. `deadline_value` is at least 1, `valid_to` is not before `valid_from`, and `calendar_days_end_of_day` is accepted only with the unit `days`. Two rules in use with the same trigger do not overlap in validity. To replace a rule, its `valid_to` is set first. `verified` needs `verified_by` and `verified_on`. A rule that a clock uses cannot be deleted.

**Clocks**

2. The clocks of an incident are computed again whenever the incident or one of its reports is saved or deleted, when a rule is saved, and by the scheduled job. After a deleted report this runs in a `post_delete` receiver. The clocks of a closed incident stay as they were at closing (rule 12). The same input always gives the same result:
   - A rule applies when `awareness_at` is set, the decision is not `not_reportable` (or a report has already been submitted), the rule is valid on the date of `awareness_at` in NetBox's `TIME_ZONE`, and its trigger holds. `any_serious_incident`: at least one limb is set. `widespread_infringement_or_limb_b`: one of the two is set. `death`: `death_involved` is set.
   - A rule that applies gets one clock. A clock whose rule no longer applies becomes `void` with the reason; it is not deleted, and it runs again when the rule applies again.
   - The incident is *reported* when `member_states` is not empty and an initial report has been submitted for each of them, to an authority of that state. The authority is of kind `market_surveillance_authority`, or of kind `national_competent_authority` when `limited_basis` is `medical_device`. With `ai_office_competent`, only an initial report to an authority of kind `ai_office` is needed, whatever `member_states` holds. An incident without any addressee is not reported. The first report to each counts, and the moment is the `submitted_at` of the last one needed.
   - A clock is `met` when the incident was reported at or before `due_at`. It is `missed` when it was reported later, or not yet and `due_at` has passed. Otherwise it is `running`. `met_at` is the moment of reporting and is set only for `met`.
   - Every change of `due_at` or `state` of an existing clock writes a journal entry on the incident.
3. The effective deadline of an incident is the earliest `due_at` of its running clocks. An incident to which no rule applies shows "no applicable rule", never a default deadline.
4. `due_at` depends on the counting:
   - `elapsed_time`: `awareness_at` plus the hours, or plus the days times 24 hours.
   - `calendar_days_end_of_day`: the local date of `awareness_at` in `day_time_zone`, plus the days, at the end of that day. This follows Art. 3(1) and 3(2)(b) of Regulation 1182/71 and leaves out weekends and holidays, so it is never later than the full rules of that Regulation would give.

   Elapsed time ends before the end of the same calendar day. The one exception is an awareness in the last hour of a day when the clocks go forward within the period; it can then end up to an hour after midnight.

An incomplete initial report counts as an initial report. This follows from the purpose Art. 73(5) gives it, "to ensure timely reporting"; rule 12 makes sure that each authority also gets the complete one.

**The incident**

5. `awareness_at`, `occurred_at`, `causal_link_at`, `provider_notified_at`, `decided_at`, `closed_at` and `submitted_at` are not in the future. `awareness_at` is not before `occurred_at` when the precision is `exact`. `provider_notified_at` is not before `awareness_at`.
6. An incident that is not a `draft` has `awareness_at`, `awareness_basis`, `owner_contact`, `role`, and at least one Member State or `ai_office_competent`. With the role `deployer` it also has `provider_contact`. An incident with a submitted report cannot go back to `draft`.
7. `death_involved` needs `limb_a_health`. The decision `reportable` needs at least one limb or `widespread_infringement`. The plugin never sets any of them.
8. A decision other than `undecided` has `decided_by`, `decided_at` and `decision_rationale`. With the decision `not_reportable` the status is `not_reportable` or `closed`; any other status is replaced by `not_reportable` before the other rules are checked. Without that decision the status `not_reportable` is refused, except that withdrawing the decision turns it into `assessing`.
9. Once a report has been submitted, a change of `awareness_at` needs a new text in `awareness_change_reason`, different from the stored one. The old value, the new value and the reason are written to a journal entry, which outlives the change log. NetBox's own change message cannot serve here: the edit view hands it over only after validation. `awareness_at` cannot be moved after the `submitted_at` of a submitted report.
10. `system_altered_before_notice` needs `alteration_note`, `provider_unreachable` needs `provider_unreachable_note`, and `reporting_scope_limited` and `limited_basis` are set together.

**Status and closing**

11. The statuses `reported_initial` and `reported_complete` need a submitted report of a fitting kind. Submitting an `initial_incomplete` report moves an incident from `assessing` or `reporting_due` to `reported_initial`; submitting an `initial_complete` or `final` report moves it from these or from `reported_initial` to `reported_complete`. The status follows the first such report, while the clocks follow all Member States. Every other status is set by a person.
12. `closed` needs `closed_at` and either the decision `not_reportable` or a submitted report of kind `initial_complete` or `final`. No clock may be running, computed from the values being saved. An authority that received an `initial_incomplete` report has also received a later `initial_complete` or `final` one, whatever the decision. An incident with a missed clock can be closed although a Member State has no report; the page keeps naming that state. While an incident is closed, the fields rule 2 uses do not change, no further report is submitted, and no `submitted_at` is corrected. To do any of this, a person first sets another status, which empties `closed_at` and computes the clocks again.

**Reports**

13. A submitted report has `submitted_at` and `submitted_by`, belongs to an incident that is not a `draft`, and is not dated before `awareness_at`. The first report submitted to each authority is an initial one. Its status does not go back to `draft`, and its `kind`, `authority` and `incident` no longer change; a wrong `submitted_at` can be corrected while the incident is open. The `kind` and `member_state` of an authority do not change once a submitted report names it.
14. An initial report submitted after the `due_at` of a clock that is not void needs `late_reason`. This is checked when the report is saved; a clock that appears or moves later gives a warning instead.
15. A report to an authority that has a Member State which is not among those of the incident needs a `note`. It does not count for rule 2.
16. A submitted report cannot be deleted, and neither can an incident that has reports. The first is refused by a `pre_delete` receiver that looks only at the status of the report itself and raises `AbortRequest`, the second by the foreign key (`PROTECT`).

**Assets, evidence and other notices**

17. An asset is of one of the six listed types. An incident has at most one asset with the involvement `origin`.
18. Evidence of kind `object_change` has a `change_id` that exists when the row is created; its fields are copied then, and the id no longer changes. The three link kinds need a `url`, and `agent_run` needs a `url` or a `reference`. `sha256` is 64 hexadecimal characters.
19. A notice at `due` has `deadline_at`; one at `submitted` has `submitted_at` and `authority_name`.

**Warnings**

20. The incident page warns when:
    - a rule in use is not verified;
    - a Member State of the incident has no initial report that counts for rule 2, while a report has been submitted elsewhere or a clock is missed;
    - a submitted initial report does not count for rule 2 because of the kind of its authority;
    - `widespread_infringement` is set without a limb. The draft guidance (point 32) reads Art. 73(3) as speaking of a serious incident only;
    - the role is `deployer` and neither `provider_notified_at` nor `provider_unreachable` is set (Art. 26(5));
    - `reporting_scope_limited` is set and `limb_c_fundamental_rights` is not. The clocks keep running, because the scope is a legal judgement;
    - `system_altered_before_notice` is set (Art. 73(6));
    - a submitted report has no `authority_reference`, or lacks a `late_reason` it would now need;
    - a report is submitted while the decision is still `undecided`.

**Related objects.** Deleting an affected asset or an AI system record is not blocked by an incident. Both are generic relations, so NetBox neither empties nor saves the rows that refer to them: the row keeps `asset_label`, and the incident keeps `system_name`. A site, tenant, contact or authority that a record of this plugin names by foreign key cannot be deleted (`PROTECT`); this holds for a site named in `site` even when it is also an affected asset.

## UI, API and integrations

- **Standard views:** list, detail, add, edit, CSV import, bulk edit and bulk delete for every model except `IncidentClock`, which has list and detail only. REST and GraphQL for every model, clocks read-only. Filters: status, decision, role, Member State, tenant, site, clock state, due date range and affected asset. Search on reference, title and system name. An import is checked like any other save: a reported status, or `closed` without the decision `not_reportable`, is refused, because the reports do not exist yet.
- **Incident page:** the facts, the effective deadline with rule code, counting and source, the clocks, the reports, the Member States still without a report, assets, evidence, other notices, contacts and the journal. `causal_link_at` stands beside the deadline with the note that the Act asks for a report *immediately*: once the causal link or its reasonable likelihood is established (Art. 73(2)), once it is suspected in case of a death (Art. 73(4)), and without that condition under Art. 73(3). The countdown is computed in the browser from `due_at`.
- **Overview page:** open incidents by effective deadline with missed ones first, incidents without a decision, open notices by `deadline_at`, and rules that are not verified.
- **Tabs:** an "AI incidents" tab on the six asset types. On a site it also lists the incidents whose `site` it is.
- **Scheduled job:** a system job every 15 minutes computes the clocks of all incidents with a running clock. For each running clock it sends a reminder when an offset of `reminder_hours` has been reached and is not in `reminders_sent`; of several offsets reached at once only one reminder goes out. The reminder is a NetBox notification on the incident to the members of `reminder_group`, with an event type of the plugin's own, "AI incident deadline". NetBox keeps one notification per user and object, so a new reminder marks the existing one as unread. Without a group of that name the job logs a warning and sends nothing. When a `due_at` moves, `reminders_sent` is emptied.
- **Webhooks:** NetBox event rules on the incident, for a ticket tool or a messenger. The plugin never sends anything to an authority.
- **Export:** `GET /api/plugins/ai-incidents/incidents/<id>/export/?as=json` or `as=csv`, with a button on the page. The JSON holds the incident with its clocks, reports, assets, evidence and notices under the plugin's own field names, and the plugin version. The CSV holds the fields of the incident itself in two columns, name and value. It needs the view permission on the incident and leaves out rows the user may not see.

## Design risks

- **The law and its reading may change.** Periods, dates and counting are data. The triggers and the test for "reported" in rule 2 are code and follow Art. 73 and Art. 75(1a) as in force on 25 December 2026.
- **One date per rule.** The rule table does not distinguish Annex III from Annex I systems. An organisation that works with different dates for the two uses the earlier one.
- **The Act's soft terms are not computed.** "Immediately", "becomes aware" and the severity that shortens the period in Art. 73(2) are judgements. The plugin computes only the latest moment, from the dates a person enters.
- **Personal data.** Incident texts can hold personal data and security detail. The plugin stores links instead of documents, and access is limited with NetBox object permissions. It deletes nothing by itself; how long incidents are kept is the operator's decision.
- **Authority directory.** The Commission publishes a web page with the single points of contact of the Member States, some still pending. It is not a full list of authorities by sector and has no file format, so the directory is kept by hand with `source_url` and `last_checked_on`.
- **Taken out:** a mapping to the Commission's reporting template, because only a draft of the template exists; and direct links to run records of the agent action ledger (OPL-07), which does not exist yet. A text reference takes their place.
- **Demand.** Ticketing and governance tools already hold incident workflow, and none was compared. Whether teams want the link to the infrastructure in NetBox has not been tested with users.

### Overlap with other plugins

- **OPL-08 (`netbox-ai-register`)** says where a system runs. This plugin says what an incident touched, and only refers to the system.
- **`netbox-incidents-plugin`** registers network incidents and outages by its description; its code was not opened. No NetBox plugin for AI incidents was found on GitHub on 21 December 2026.

## Sources

Read on 21 December 2026: the GitHub repository search for "netbox ai incident", "netbox plugin incident" and "netbox incident" (names and descriptions only).

Read on 25 December 2026:

- Regulation (EU) 2024/1689, consolidated text of 27 July 2026: Articles 2(2), 3 (points 3, 4, 26, 48, 49, 61), 26, 60, 73, 74, 75, 111 and 113: <https://eur-lex.europa.eu/eli/reg/2024/1689/2026-07-27/eng>. EUR-Lex states that a consolidated text has no legal effect; the Official Journal is authentic.
- Regulation (EU) 2026/1744, Official Journal text: Article 1 where it amends the provisions above, Article 4 and recital 40: <https://eur-lex.europa.eu/eli/reg/2026/1744/oj/eng>.
- Regulation (EEC, Euratom) No 1182/71: <https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=CELEX:31971R1182>.
- Commission consultation page of 26 September 2025 with the draft guidance on Art. 73 (points 20 to 22, 31 to 63 and 67) and the draft reporting template, version 1.0.0: <https://digital-strategy.ec.europa.eu/en/consultations/ai-act-commission-issues-draft-guidance-and-reporting-template-serious-ai-incidents-and-seeks>.
- Commission page on market surveillance authorities, last updated 25 November 2026: <https://digital-strategy.ec.europa.eu/en/policies/market-surveillance-authorities-under-ai-act>.
- NetBox 4.7.6 code: `netbox/views/generic/object_views.py`, `extras/models/notifications.py`, `core/jobs.py`, `netbox/jobs.py`, `utilities/choices.py`, `ipam/api/views.py`, `docs/plugins/development/event-types.md`.
