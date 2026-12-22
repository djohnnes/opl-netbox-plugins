# OPL-13. AI threat exposure map (`netbox-ai-threats`)

- Package: `netbox-ai-threats`
- Status: Proposal; nothing is built.
- NetBox version: 4.7.6.

## Problem

Security teams map AI threats (an attacker poisons training data, injects a prompt, abuses an agent's tools) to a taxonomy, but the mapping usually lives in a slide or a GRC (governance, risk and compliance) tool that does not know where the AI system runs. The question that matters is: "which of our systems are exposed to technique X, on which hosts, in which tenant and site, and what have we done about it?" NetBox holds the hosts, addresses, tenants and services. This plugin adds a versioned catalogue of threat techniques imported from the official data, and an assessment record that ties each technique to a concrete NetBox object, with a status, an owner and an expiry for accepted risk.

## Standards

- **MITRE ATLAS** (Adversarial Threat Landscape for Artificial-Intelligence Systems), distributed as YAML by the `atlas-data` repository; the format is the Pydantic model `atlas.schemas.AtlasExport`. ID formats: tactic `AML.TA####`, technique `AML.T####`, sub-technique `AML.T####.###`, mitigation `AML.M####`, case study `AML.CS####`. Since release 2026.05 the content version (the release tag) and the format version (`format-version`, semantic versioning, 6.0.0 at that release) are separate; release 2026.11 is in format 6.2.0. Relationships are a separate top-level section keyed by source id; each entry is a list of `{source, target, relationship-type}`. The types in 2026.11 are `achieves` (technique to tactic), `specializes` (sub-technique to parent), `mitigates` (mitigation to technique), `employs` (case study to technique), `sequences` (matrix to tactic), `uses`, `implements`, `attributed-to` and `reported-by`.
  - The latest ATLAS data release read on 21 December 2026 is tag `v2026.11`, published 2026-11-27 (GitHub releases API). Its data file `ATLAS-2026.11.yaml` is 1,277,908 bytes with SHA-256 `e35c866d6a8758643a81c0bb78b83516d96d60eb4f0a7044379ea9e4d500d3ce`. The file was downloaded and parsed: `format-version` 6.2.0; collection `version` 2026.11; top-level keys `format-version`, `collection`, `matrix`, `tactics`, `techniques`, `mitigations`, `case-studies`, `entities`, `software`, `relationships`.
  - The release carries one Attack Flow JSON file per case study, AML.CS0000 to AML.CS0084 (85 files).
  - The `atlas-data` README gives the ID formats, the object types and their fields, and the distribution layout. The repository is licensed under Apache 2.0.
- **OWASP Top 10 for LLM Applications 2025**: LLM01:2025 Prompt Injection, LLM02:2025 Sensitive Information Disclosure, LLM03:2025 Supply Chain, LLM04:2025 Data and Model Poisoning, LLM05:2025 Improper Output Handling, LLM06:2025 Excessive Agency, LLM07:2025 System Prompt Leakage, LLM08:2025 Vector and Embedding Weaknesses, LLM09:2025 Misinformation, LLM10:2025 Unbounded Consumption. Read on genai.owasp.org/llm-top-10/ on 21 December 2026. The site states that its content is CC BY-SA 4.0 unless otherwise specified.
- **OWASP Top 10 for Agentic Applications**, published 9 December 2025 (read on the OWASP GenAI release post): ASI01 Agent Goal Hijack, ASI02 Tool Misuse, ASI03 Identity & Privilege Abuse, ASI04 Agentic Supply Chain Vulnerabilities, ASI05 Unexpected Code Execution, ASI06 Memory & Context Poisoning, ASI07 Insecure Inter-Agent Communication, ASI08 Cascading Failures, ASI09 Human-Agent Trust Exploitation, ASI10 Rogue Agents. The release post shows the ids as `ASI01` to `ASI10` without a year suffix; the plugin stores that form. The navigation label "Agentic Top 10 2026" has not been confirmed (open question Q1).
- **NIST AI 100-2 E2025**, adversarial machine learning taxonomy. Used in version 1 only as optional free-text tags; the document has not been read (open question Q2).
- Not used as a source of record: secondary articles that report counts of ATLAS techniques. They conflict, so the plugin stores only counts computed from an imported file.

## Data model

All models extend `NetBoxModel`.

**ThreatFramework**: one row per catalogue family.

- `name` (required, unique), `slug` (required, unique).
- `kind`: required choice `atlas`, `owasp-llm`, `owasp-agentic`, `custom`.
- `homepage_url`: optional URL.

**ThreatCatalogRelease**: one imported release of a framework.

- `framework`: required FK to `ThreatFramework`, on delete PROTECT.
- `release_tag`: required string. For ATLAS the GitHub tag, such as `v2026.11`; for OWASP lists a label such as `LLM-2025` or `Agentic-2025`.
- `source_url` (optional URL), `published_at` (optional date), `file_sha256` (required string, 64 hex characters), `format_version` (optional string, as read from the file; empty for OWASP fixtures).
- `imported_at` (date-time, set by the importer), `imported_by` (FK to the NetBox user, set by the importer, on delete SET_NULL).
- `counts`: JSON, computed by the importer from the file (tactics, techniques, sub-techniques, mitigations, case studies); not editable.
- `is_current`: boolean, default false; one current release per framework (conditional unique constraint).
- `status`: required choice `imported`, `failed`, `superseded`.
- `import_log`: text.

**ThreatTactic**, **ThreatTechnique**, **ThreatMitigation**, **ThreatCaseStudy**: catalogue entries. All four share:

- `release`: required FK to `ThreatCatalogRelease`, on delete CASCADE (a release with assessments cannot be deleted, rule 11).
- `external_id`: required string, the id as published (`AML.T0096`, `LLM01`, `ASI01`). Unique per release, not globally, because ids can be retired or renamed between releases. For OWASP LLM entries the year suffix (`:2025`) is kept in the release, not in the id, so that an entry can be matched across releases (rule 5).
- `name` (required), `description` (optional text).
- `raw`: JSON, the entry as read from the file, so fields the plugin does not model are kept.
- Technique fields (ATLAS field names as in the 2026.11 file):
  - `parent_technique`: FK to `ThreatTechnique`, optional; set from the `specializes` relationship.
  - `tactics`: many-to-many to `ThreatTactic`; set from the `achieves` relationships.
  - `platforms`: list of strings; values in 2026.11 are `Predictive AI`, `Generative AI`, `Agentic AI`, `Cyber`, `Hardware`.
  - `maturity`: optional choice `Feasible`, `Demonstrated`, `Realized`.
- Mitigation fields: `techniques` (many-to-many to `ThreatTechnique`, from `mitigates`), `categories` (list; values `Policy`, `Technical - AI`, `Technical - Cyber`), `lifecycle_phases` (list; file key `lifecycle-phases`).
- Case-study fields: `techniques` (many-to-many, from `employs`), `case_type` (optional choice `Incident`, `Exercise`, `Research`; file key `type`), `attack_flow_url` (optional URL of the release's Attack Flow file).
- The ATLAS file holds no per-entry web address. A link to the ATLAS website is built from a URL pattern in the plugin settings; the site's URL scheme for entries has not been read (open question Q3).
- OWASP lists have no machine-readable file that was found. They are loaded from a fixture file shipped with the plugin (id and name only), entered by hand for each new list. Descriptions are not copied; the entry links to the OWASP page.

**ThreatRelationship**: one row per relationship entry of an ATLAS release (`release`, `relationship_type`, `source_id`, `target_id`, all required strings), kept so that later versions can follow links the plugin does not yet model.

**ExposureAssessment**: the core record.

- Target, as a generic relation: `target_type` (FK to `ContentType`, limited to `dcim.Device`, `virtualization.VirtualMachine`, `ipam.Service`, `ipam.Prefix`, `dcim.Site`), `target_id` (positive integer), `target` (`GenericForeignKey`). Both are empty only after the target was deleted (rule 12).
- `target_label`: string, set from the target's display name on every save, so the row stays readable after the target is gone.
- `technique`: required FK to `ThreatTechnique` (ATLAS, OWASP LLM or OWASP agentic entry), on delete PROTECT.
- `release`: FK to `ThreatCatalogRelease`, set from `technique.release` on save; kept as its own column for filtering.
- `status`: required choice `not_assessed` (default), `not_applicable`, `applicable`, `mitigated`, `accepted`.
- `likelihood`, `impact`: optional choices `low`, `medium`, `high`, `critical`. The plugin's own scale; none of the sources defines one.
- `rationale`: optional text.
- `control_references`: optional list of strings (internal control ids).
- `reviewer`: FK to `tenancy.Contact`, optional. `reviewed_at`: optional date.
- `approver`: FK to `tenancy.Contact`, optional. `accepted_until`: optional date. Both required when status is `accepted` (rule 3).
- `needs_rereview`: boolean, default false; set by the importer (rule 5) and on target deletion (rule 12); cleared by a user.
- `tenant`: FK to `tenancy.Tenant`, optional. Copied from the target on save when the target model has a `tenant` field (in NetBox 4.7.6 `Device`, `VirtualMachine`, `Prefix` and `Site` have one; `Service` has not); editable otherwise.

**ExposureMitigation**: one row per mitigation applied to an assessment.

- `assessment`: required FK to `ExposureAssessment`, on delete CASCADE. `mitigation`: required FK to `ThreatMitigation`, on delete PROTECT.
- `evidence`: required text. `evidence_url`: optional URL.

**Infrastructure in scope** (computed, not stored): for an assessment, the infrastructure reached through the target. For a VM: its cluster, site and tenant, its services and IP addresses; for a device: its site, services and IP addresses; for a service: its parent device or VM; for a prefix: its site or scope and its IP addresses. The detail page lists them; reports aggregate them. The walk is one function per target model, so adapters for other plugins can be added later.

## Rules enforced on save

1. An assessment's `release` equals its technique's release. It is set from the technique; a request that sends a different release is refused.
2. `status = mitigated` can be set only on an assessment that already has at least one `ExposureMitigation`. Each `ExposureMitigation` names a mitigation of the assessment's release and has non-empty `evidence`.
3. `status = accepted` needs an `approver` and an `accepted_until` date after today. The date check runs when the status changes to `accepted` or when `accepted_until` changes; other edits of an accepted row whose date has passed are allowed. Such a row is shown as expired and counted by a report; it is not changed silently.
4. `status = not_applicable` needs a `rationale` of at least 20 characters after trimming spaces.
5. **Release import.** Importing a release creates a new `ThreatCatalogRelease` and its entries; it never edits rows of an older release. For each assessment on the framework's previous current release, the importer looks for an entry with the same `external_id` in the new release. When there is none, the name differs, or (for ATLAS) the set of tactics differs, the assessment is flagged `needs_rereview` and the difference is written to the import log. Assessments are not moved to the new release; a user re-creates them. Example: AML.T0019 and AML.T0058 are absent from the 2026.11 file, and AML.T0115 is present as "Publish Poisoned AI Artifacts"; assessments of the two absent ids would be flagged. Whether they were merged into AML.T0115 is unknown, because no release before 2026.11 has been read (open question Q4).
6. An import is one transaction. A file is refused, the release is kept with `status = failed` and the log names the cause, when: `format-version` is missing or its major version is not 6; `collection`, `tactics`, `techniques` or `relationships` is missing; an id does not match the pattern of its kind; or a relationship names an id that is not in the file.
7. `file_sha256` is unique per framework; importing the same file twice is refused as "already imported".
8. External ids match the pattern of their framework and kind: ATLAS tactic `^AML\.TA\d{4}$`, technique `^AML\.T\d{4}(\.\d{3})?$`, mitigation `^AML\.M\d{4}$`, case study `^AML\.CS\d{4}$`; OWASP LLM `^LLM\d{2}$`; OWASP agentic `^ASI\d{2}$`. Entries of a `custom` framework are not pattern-checked.
9. A technique's `parent_technique` belongs to the same release, has no parent itself, and its id is the prefix of the child's id (`AML.T0000` for `AML.T0000.000`).
10. One assessment per (`target_type`, `target_id`, `technique`), as a unique constraint. Because `release` follows the technique, this also makes it unique per release.
11. A release that has assessments cannot be deleted (the technique foreign key is PROTECT); a release is retired by `status = superseded`.
12. Not a save rule, but part of the design: when a target object is deleted, a `post_delete` handler for the five target models empties `target_type` and `target_id` of its assessments, keeps `target_label` and sets `needs_rereview`. Django generic relations do not do this by themselves.

Rules 1 to 4, 8 to 10 are in each model's `clean()`, so the UI form, the REST API and the CSV import give the same errors. Rules 5 to 7 are in the importer. Deleting the last `ExposureMitigation` of a mitigated assessment is not blocked; the report "mitigated without evidence" lists such rows.

## UI, API and integrations

- **Catalogue pages:** list and detail for tactics, techniques (with sub-techniques and mitigations), mitigations and case studies, filtered by release and framework.
- **Matrix view:** ATLAS techniques grouped by tactic, in the order of the matrix's `sequences` relationships, with a colour per assessment status for a chosen target or tenant.
- **Target tab:** an "AI threats" tab on `dcim.Device`, `virtualization.VirtualMachine`, `ipam.Service`, `ipam.Prefix` and `dcim.Site` (registered views, the documented plugin pattern). The site tab also lists assessments of devices, VMs and prefixes at that site.
- **Reports:** techniques applicable and not mitigated; accepted risks expiring in the next 30 days or already expired; assessments needing re-review; mitigated without evidence.
- **Import:** a management command and a UI action "import release". The operator gives the release tag; the importer downloads the YAML from a URL pattern in the plugin settings, or the operator uploads the file (for sites without internet access). Nothing is fetched on install.
- **REST and GraphQL:** all models, filters by release, framework, tactic, platform, status, target type, tenant, expiry.
- **Events:** standard NetBox event rules on assessment changes, including `needs_rereview` becoming true.

## First version and later

**First version:** catalogue models, the ATLAS importer and the OWASP fixture import, `ExposureAssessment` and `ExposureMitigation` with the five core targets, rules 1 to 12, the target tabs, the four reports, the matrix view.

**Later:** targets from other AI plugins (OPL-08 (`netbox-ai-register`), OPL-11 (`netbox-mcp-inventory`), OPL-12 (`netbox-a2a-registry`)) with infrastructure adapters; NIST AI 100-2 classes; bulk assessment ("assess all targets of a tenant against these techniques"); scheduled expiry notifications; export of an assessment snapshot for auditors; a diff view between two releases.

## Riskiest part

The importer and its re-review diff are the riskiest part.

## Design risks

- **Format drift.** Format 6.2.0 was read for release 2026.11. A minor format change may add fields (kept in `raw`); a new major format is refused (rule 6) until the importer is updated. The README says `dist/v6/` keeps older releases migrated to format 6, so the importer can read earlier releases in the same format.
- **Ids change.** The plugin stores the release with every assessment and flags changes, but cannot decide whether a removed id means "same risk, new name". A human review step is the design; there is no automatic carry-over.
- **Counts.** Secondary sources give conflicting counts. The plugin shows only counts from its own import. For a test, the 2026.11 file gives 16 tactics, 235 techniques (98 of them sub-techniques), 44 mitigations and 85 case studies.
- **OWASP data.** No machine-readable OWASP file was found, so the OWASP lists are a hand-maintained fixture. Whether a 2026 LLM list exists, and a report that "Excessive Agency" rose in it, rest on one secondary source (open question Q5). OWASP site content is CC BY-SA 4.0 unless otherwise specified; the plugin stores ids and names only and links to OWASP for text. Whether storing names alone needs attribution in the plugin's documentation is open (open question Q6).
- **ATLAS licence.** The `atlas-data` repository carries an Apache 2.0 licence. Whether it covers the content of the ATLAS website as well as the repository is open (open question Q7).
- **Subjectivity.** `likelihood` and `impact` are the operator's judgement. The plugin does not compute a risk score; a score would suggest precision that no source gives.
- **Target depth.** With only core targets, the map covers where AI workloads run, not which AI system they are. The value grows when the other AI plugins exist; until then `target_label` and the tenant carry the context.
- **Coverage claim.** "No NetBox plugin covers ATLAS" rests on one GitHub search (29 hits, 15 viewed, none about ATLAS); ATLAS's own tools and GRC products have not been compared (open question Q8).
- **ISO/IEC 27090** (security threats to AI systems) is not a source here, because its publication as of 21 December 2026 is not confirmed (open question Q9).

## Sources

- ATLAS data latest release (API): <https://api.github.com/repos/mitre-atlas/atlas-data/releases/latest>
- ATLAS data file 2026.11: <https://github.com/mitre-atlas/atlas-data/releases/download/v2026.11/ATLAS-2026.11.yaml>
- ATLAS data repository and README: <https://github.com/mitre-atlas/atlas-data>
- OWASP Top 10 for LLM Applications 2025: <https://genai.owasp.org/llm-top-10/>
- OWASP Top 10 for Agentic Applications release post: <https://genai.owasp.org/2025-12-09/owasp-top-10-for-agentic-applications-the-benchmark-for-agentic-security-in-the-age-of-autonomous-ai/>
- NIST AI 100-2 E2025 (not read): <https://csrc.nist.gov/pubs/ai/100/2/e2025/final>
- NetBox 4.7.6 code, read on 21 December 2026.

## Open questions

Q1. Is the navigation label "Agentic Top 10 2026" the current name of the OWASP agentic list? The release post of 9 December 2025 shows the ids `ASI01` to `ASI10`, which the plugin stores; the label has not been confirmed. Reading the OWASP navigation and the list page would settle it.

Q2. What are the class names of the NIST AI 100-2 E2025 taxonomy? The document has not been read, so the optional free-text tags of version 1 and the later NIST classes have no confirmed names. Reading the document would settle it.

Q3. What is the URL scheme of the ATLAS website for tactics, techniques, mitigations and case studies? The data file holds no per-entry address, and the link is built from a URL pattern in the plugin settings. Reading the site's entry URLs would settle the default pattern.

Q4. Were AML.T0019 and AML.T0058 merged into AML.T0115 ("Publish Poisoned AI Artifacts")? They are absent from release 2026.11 and AML.T0115 is present; no earlier release has been read. Reading earlier releases (kept migrated under `dist/v6/` for the format) would settle whether the re-review flag of rule 5 needs a mapping hint.

Q5. Does a 2026 OWASP Top 10 for LLM Applications exist, and did "Excessive Agency" rise in it? This rests on one secondary source. The OWASP site would settle it, and decides whether a second LLM fixture is needed.

Q6. Does storing OWASP ids and names alone, under CC BY-SA 4.0, need attribution in the plugin's documentation? Legal advice is needed.

Q7. Does the Apache 2.0 licence of the `atlas-data` repository also cover the content of the ATLAS website? Legal advice, or a statement from the ATLAS maintainers, is needed before website content is quoted by the plugin.

Q8. Do ATLAS's own tools or GRC products already offer the mapping of techniques to concrete infrastructure objects? Only one GitHub search has been made. A comparison of those tools would settle the coverage claim.

Q9. Has ISO/IEC 27090 (security threats to AI systems) been published? It is not used as a source until its publication is confirmed on the standards body's catalogue.
