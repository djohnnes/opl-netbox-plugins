# OPL-13. AI threat exposure map (`netbox-ai-threats`)

- Package: `netbox-ai-threats`
- Status: Proposal; nothing is built
- NetBox: 4.7.6

## Problem

Security teams map AI threats (an attacker poisons training data, injects a prompt, abuses an agent's tools) to a taxonomy, but the mapping usually lives in a slide or a governance tool that does not know where the AI system runs. The question that matters is: "which of our systems are exposed to technique X, on which hosts, in which tenant and site, and what have we done about it?" NetBox holds the hosts, addresses, tenants and services.

This plugin adds a versioned catalogue of threat techniques imported from the published data. An assessment record ties a technique to a NetBox object, with a status, the evidence for a mitigation, and an approver and an expiry date for an accepted risk.

## Standards

- **MITRE ATLAS** (Adversarial Threat Landscape for AI Systems), distributed as one YAML file per release by the `atlas-data` repository, under the Apache License 2.0.
  - The content version (`collection.version`, form `YYYY.MM` or `YYYY.MM.N`) and the format version (`format-version`, semantic versioning) are separate since release 2026.05 with format 6.0.0. Releases are monthly.
  - Release 2026.12 of 23 December 2026 is in format 6.2.0 and holds 17 tactics, 240 techniques (99 of them sub-techniques), 44 mitigations and 85 case studies.
  - Identifiers: tactic `AML.TA####`, technique `AML.T####`, sub-technique `AML.T####.###`, mitigation `AML.M####`, case study `AML.CS####`.
  - Top-level keys: `format-version`, `collection`, `matrix`, `tactics`, `techniques`, `mitigations`, `case-studies`, `entities`, `software`, `relationships`. The object sections are maps keyed by id.
  - `relationships` is keyed by source id, then by relationship type; each entry holds at least `source`, `target` and `relationship-type`. The plugin reads five types: `sequences` (matrix to tactic, with `position`), `achieves` (technique to tactic), `specializes` (sub-technique to parent), `mitigates` (mitigation to technique) and `employs` (case study to technique).
- **OWASP Top 10 for LLM Applications**, editions 2025 and 2026. The 2026 edition was published on 4 August 2026. It reuses the ids for other entries: LLM03 is Supply Chain in 2025 and Excessive Agency in 2026.

  | Id | 2025 | 2026 |
  | --- | --- | --- |
  | LLM01 | Prompt Injection | Prompt Injection |
  | LLM02 | Sensitive Information Disclosure | Sensitive Information Disclosure |
  | LLM03 | Supply Chain | Excessive Agency |
  | LLM04 | Data and Model Poisoning | Supply Chain |
  | LLM05 | Improper Output Handling | Data and Model Poisoning |
  | LLM06 | Excessive Agency | Unbounded Consumption |
  | LLM07 | System Prompt Leakage | Misinformation |
  | LLM08 | Vector and Embedding Weaknesses | Hidden Context Exposure |
  | LLM09 | Misinformation | Vector and Embedding Weaknesses |
  | LLM10 | Unbounded Consumption | Improper Output Handling |

- **OWASP Top 10 for Agentic Applications for 2026**, published on 9 December 2025: ASI01 Agent Goal Hijack, ASI02 Tool Misuse, ASI03 Identity & Privilege Abuse, ASI04 Agentic Supply Chain Vulnerabilities, ASI05 Unexpected Code Execution, ASI06 Memory & Context Poisoning, ASI07 Insecure Inter-Agent Communication, ASI08 Cascading Failures, ASI09 Human-Agent Trust Exploitation, ASI10 Rogue Agents. These are the names in OWASP's release post; another OWASP file writes ASI02 as "Tool Misuse & Exploitation" and ASI05 with the suffix "(RCE)".
- The OWASP GenAI site and the repository of the LLM list state the licence CC BY-SA 4.0.

## Data model

The plugin has eight models. All extend `NetBoxModel`. "Text" without a length is unlimited; "string" is at most 255 characters.

### Catalogue

The catalogue is written by the importer only. Releases and entries have list and detail pages and are read-only in forms and in the API, except that a release can be deleted (rule 8). Text fields that the source leaves out are empty, and lists are empty lists.

**ThreatFramework**: one row per catalogue family.

- `name`: string, required, unique. `slug`: required, unique.
- `kind`: required; `atlas`, `owasp-llm`, `owasp-agentic` or `custom`. At most one framework of each kind except `custom`. It cannot change once the framework has a release.
- `homepage_url`: URL, optional.

The three non-custom frameworks are created when the plugin is installed, with the slugs `atlas`, `owasp-llm` and `owasp-agentic`. They cannot be deleted, and their slug and kind cannot be changed. A custom framework is created by a user and filled from a list file.

**ThreatCatalogRelease**: one imported release of a framework.

- `framework`: FK to `ThreatFramework`, required, PROTECT.
- `release_tag`: string. For ATLAS `v` plus the content version, such as `v2026.12`, which is also the tag of the GitHub release; for a list the edition, such as `2026`. Empty only on a failed import whose file did not yield it. Unique per framework among releases that did not fail.
- `status`: `current`, `superseded` or `failed`. At most one `current` release per framework.
- `published_at`: date, optional; for ATLAS the `modified-date` of the collection.
- `source_url`: URL, optional. `licence`: string, optional.
- `file_name`: string, required. `file_sha256`: 64 hexadecimal characters, required.
- `format_version`: string; empty for a list file.
- `counts`: JSON object, empty on a failed import, with the numbers of tactics, techniques, sub-techniques, mitigations and case studies, counted from the file.
- `import_log`: text. `imported_at`: date and time, required. `imported_by`: FK to the NetBox user, optional, SET_NULL.

**ThreatTactic**, **ThreatTechnique**, **ThreatMitigation** and **ThreatCaseStudy** share these fields:

- `release`: FK to `ThreatCatalogRelease`, required, CASCADE.
- `external_id`: string, required, the id as published. Unique per release and model. The OWASP year is held by the release, not by the id; pages show `LLM03:2026`.
- `name`: string, required. `description`: text, optional.
- `raw`: JSON, the entry as read, so that fields the plugin does not model are kept.

Further fields:

- `ThreatTactic`: `position`, integer, optional, from `sequences`.
- `ThreatTechnique`:
  - `parent`: FK to `ThreatTechnique`, optional, CASCADE, from `specializes`.
  - `tactics`: many-to-many to `ThreatTactic`, from `achieves`.
  - `platforms`: list of strings. Release 2026.12 uses `Predictive AI`, `Generative AI`, `Agentic AI`, `Cyber` and `Hardware`.
  - `maturity`: string, optional. The release uses `Feasible`, `Demonstrated` and `Realized`.
- `ThreatMitigation`: `techniques`, many-to-many from `mitigates`; `categories` and `lifecycle_phases`, lists of strings.
- `ThreatCaseStudy`: `techniques`, many-to-many from `employs`, each technique once even when several steps use it; `case_type`, string, optional.

Platforms, maturity, categories, phases and case types are stored as published and not checked against a list, because a minor format version may add values. OWASP and custom entries are techniques without tactics, mitigations or case studies.

ATLAS holds no web address per entry. The detail page links to `https://atlas.mitre.org/techniques/<id>`, with `tactics`, `mitigations` or `studies` for the other kinds, the pattern used by the repository's own STIX converter. The base address is a plugin setting. An OWASP entry links to the framework's `homepage_url`.

### Assessments

**ExposureAssessment**: one technique on one target.

- `target_type`, `target_id`, `target`: a generic relation to `dcim.Device`, `virtualization.VirtualMachine`, `ipam.Service`, `ipam.Prefix` or `dcim.Site`. Required; empty only after the target was deleted (rule 9).
- `target_label`: string, read-only, the target's display name.
- `technique`: FK to `ThreatTechnique`, required, PROTECT.
- `release`: FK to `ThreatCatalogRelease`, PROTECT, read-only, always the technique's release; kept for filtering.
- `status`: `not_assessed` (default), `not_applicable`, `applicable`, `mitigated` or `accepted`.
- `likelihood`, `impact`: optional; `low`, `medium`, `high` or `critical`. This is the plugin's own scale; none of the sources defines one. No score is computed from them.
- `rationale`: text, optional.
- `reviewer`: FK to `tenancy.Contact`, optional, SET_NULL. `reviewed_at`: date, optional.
- `approver`: FK to `tenancy.Contact`, optional, PROTECT. `accepted_until`: date, optional.
- `needs_rereview`: boolean, default false. `rereview_note`: text, read-only, the reasons; a new reason is added to those already there. A user clears the flag, which empties the note.
- `tenant`: FK to `tenancy.Tenant`, SET_NULL, read-only, copied from the target. A service has no tenant, so the tenant of its parent device or virtual machine is used; for a service on an FHRP group it is empty.

One assessment per target and technique entry, so the same technique of two releases counts as two.

**ExposureMitigation**: one measure applied to an assessment.

- `assessment`: FK to `ExposureAssessment`, required, CASCADE.
- `mitigation`: FK to `ThreatMitigation`, optional, PROTECT.
- `control_reference`: string, optional, the organisation's own control id or name.
- `evidence`: text, required. `evidence_url`: URL, optional.

At least one of `mitigation` and `control_reference` is set. The second exists because the OWASP lists carry no mitigation entries. A mitigation occurs once per assessment.

## Rules enforced on save

Rules 1 to 7 sit in the models' `clean()`, so the UI form, CSV import and the REST API refuse the same input. Rules 8 and 9 are enforced on deletion and by signal receivers.

1. **Current release.** A new assessment names a technique of its framework's current release, and so does an assessment whose technique is changed. An assessment that keeps its technique stays editable after its release was superseded.
2. **Same release.** A mitigation of an assessment belongs to the release of the assessment's technique. It need not be one that ATLAS links to the technique. An ordinary edit that would leave the assessment with a mitigation of another release is refused; the action "move to current release" changes both together.
3. **Mitigated needs evidence.** The status can change to `mitigated` only when the assessment has at least one `ExposureMitigation`. An assessment is therefore created with another status first. Evidence contains more than spaces.
4. **Accepted needs a person and a date.** Status `accepted` needs an `approver` and an `accepted_until`. The date lies after today when the status changes to `accepted` or the date changes; other edits of an accepted row whose date has passed are allowed.
5. **Not applicable needs a reason.** Status `not_applicable` needs a `rationale` of at least 20 characters, not counting spaces at either end.
6. **Target.** The target exists and is of one of the five types. An assessment whose target was deleted can be edited without one, or be given a new target.
7. **Copied fields.** `release`, `target_label` and `tenant` are set on save. Once the target was deleted, a save leaves `target_label` and `tenant` as they are. A different value in a request is ignored, as for any read-only field.
8. **Deletion of catalogue rows.** A release with assessments cannot be deleted, because `technique`, `release` and `mitigation` are PROTECT keys, which Django checks before any signal is sent. When the current release of a framework is deleted, a `post_delete` receiver makes the newest remaining release that did not fail `current`. Without one the next successful import does. The deletion of one of the three installed frameworks is refused by a `pre_delete` receiver that raises `AbortRequest`; it looks only at the `kind` of the framework itself.
9. **Later changes of the target.**
   - When a target is deleted, its assessments keep `target_label`, `tenant` and all other values, lose the target and are flagged `needs_rereview` with the note "target deleted". Generic relations do not do this by themselves, so the plugin has a `post_delete` receiver for the five models.
   - When a target is saved, a `post_save` receiver computes `target_label` and `tenant` of its assessments again and writes them if they differ. For a service this covers a change of its parent. When a device or virtual machine is saved, the same is done for the assessments of its services.

Two conditions are reported and not refused:

- A mitigated assessment whose last `ExposureMitigation` was deleted appears in the report "mitigated without evidence".
- An accepted assessment whose date has passed is shown as expired. Its status does not change by itself.

## Release import

An import takes one file and runs as a NetBox background job. It needs the permission to add a `ThreatCatalogRelease`. There are three ways to start it, each also as a REST action:

- **Download an ATLAS release.** The user gives the tag. The job fetches `https://github.com/mitre-atlas/atlas-data/releases/download/<tag>/ATLAS-<version>.yaml` through NetBox's configured proxies. The pattern is a plugin setting. Releases before 2026.05 have no such file; the repository keeps them converted to format 6 under `dist/v6/`, from where they can be uploaded.
- **Upload a file**, an ATLAS file or a list file, for sites without internet access.
- **Load a shipped list.** The plugin ships list files for the LLM editions 2025 and 2026 and for the agentic list 2026.

A management command `import_threat_release` offers the same three choices and takes `--user`, to whom the changes are attributed. The job and the command run inside NetBox's event tracking with the acting user, so that the change log and event rules see the changes to releases and assessments. Catalogue entries are written in bulk without change-log rows. Nothing is fetched on installation or on a schedule.

A **list file** is a YAML file with these keys:

- `framework`: the slug of a framework that is not of kind `atlas`;
- `release`: the edition; `published`: a date; both required;
- `source-url`, `licence`: optional;
- `entries`: a list of `id`, `name` and an optional `description`.

The shipped files contain ids and names only and state source and licence.

The import works in this order:

1. The file is read with a safe YAML loader. A file with the top-level key `format-version` or `collection` is an ATLAS file, one with `framework` a list file. When the download fails, the file is not readable YAML, it has none of these keys, or a list file names an unknown slug or that of the ATLAS framework, the job fails with the reason and no release is created. The same holds for a file above the size limit (plugin setting, default 10 MB; the ATLAS file of 2026.12 has 1.3 MB); an upload of that size is refused before a job is started.
2. A file whose digest or release tag already exists in the framework, on a release that did not fail, is refused as "already imported", and no further release is created. A failed import can be repeated. Every refusal in steps 3 and 4 and every error in step 5 keeps a release with status `failed` and the reason in `import_log`.
3. An ATLAS file is refused when:
   - `format-version` is missing or its major version is not 6;
   - `collection`, `matrix`, `tactics`, `techniques`, `mitigations`, `case-studies` or `relationships` is missing;
   - for a download, `v` followed by `collection.version` differs from the tag that was asked for;
   - an id in one of the four imported sections does not match its pattern;
   - a relationship of one of the five types names an id that is not in the file;
   - a sub-technique has no parent, has a parent that is itself a sub-technique, or has a parent whose id is not the beginning of its own.

   Entities, software, the other relationship types and unknown keys are not imported; the log states how many there were.
4. A list file is refused when a required key is missing, an id or a name occurs twice, or an id does not match `^LLM\d{2}$` for kind `owasp-llm` or `^ASI\d{2}$` for kind `owasp-agentic`. Ids of a custom framework are not checked against a pattern.
5. All entries are written in one transaction. On an error none of them remains.
6. The new release becomes `current` and the former one `superseded`, unless the new one is older. ATLAS versions are compared as numbers, lists by their publication date. An older release is stored as `superseded` and step 7 does not run.
7. Every assessment of the framework whose technique belongs to another release is compared with the new release. It is flagged `needs_rereview`, with the difference in its note, when its technique has no counterpart in the new release, has another name, or, for ATLAS, achieves another set of tactic ids.

The **counterpart** of a technique is the entry with the same id for ATLAS and custom frameworks, and the entry with the same name for the OWASP lists, whose ids are renumbered between editions. By this rule "Excessive Agency" is followed from LLM06 of 2025 to LLM03 of 2026, while "System Prompt Leakage" has no counterpart and is flagged. A changed description is not detected.

ATLAS sometimes moves a technique to a new id. "Publish Poisoned Datasets" (AML.T0019) and "Publish Poisoned Models" (AML.T0058) became AML.T0115.000 and AML.T0115.001 in release 2026.07. The repository's changelog says so in prose, but the data file does not, so the plugin flags such an assessment and leaves the choice of the new technique to a person.

## UI, API and integrations

- **Standard views:** list, detail, add, edit, CSV import, bulk edit and bulk delete for `ThreatFramework`, `ExposureAssessment` and `ExposureMitigation`; list and detail for the catalogue models. REST and GraphQL for all eight. In a CSV file an assessment names its technique by framework slug and external id, looked up in the current release; when a row updates an existing assessment, in that assessment's own release. A mitigation is named by its external id in the release of the assessment. NetBox's own CSV export of the assessment list serves as the snapshot for an auditor.
- **Filters:** framework, release, tactic, platform, status, target type, target, site, tenant, reviewer, `needs_rereview`, `accepted_until`, `expired` (accepted, and `accepted_until` lies before today), `has_mitigation` (whether an `ExposureMitigation` exists) and `expires_within` (a number of days from today; finds accepted assessments whose `accepted_until` is not after that day, expired ones included).
- **Assess action:** creates assessments with status `not_assessed` for a set of techniques and a set of targets of one type. The targets are picked by hand or by tenant or site. A pair that already exists is skipped, and so is one whose target has an assessment of an older release with this technique as its counterpart; that one is to be moved instead. The answer lists what was created and skipped. More than 5000 pairs in one call are refused.
- **Move to current release:** takes a selection of assessments. Each one that is not flagged gets the counterpart of its technique, and each named mitigation the entry with the same id in the current release. One that is flagged, lacks a counterpart for the technique or a mitigation, or would duplicate an existing assessment is left unchanged and listed with the reason. The answer also names the mitigations that have another name in the current release. For a single assessment the user can choose a technique of the same framework's current release and mitigations of that release instead, which also works for a flagged one and clears the flag. The action writes an assessment and its rows in one transaction and checks rules 1 and 2 on the result. No import and no job moves an assessment.
- **Matrix view:** the ATLAS techniques of the current release under their tactics, in the order of `position`, with sub-techniques below their parent. The user chooses a target or a tenant, and each technique is coloured by its status there. When a tenant has several assessments of a technique, the first of this order counts: applicable, accepted and expired, not assessed, accepted, mitigated, not applicable. Assessments of older releases are not shown; the page states their number.
- **Release comparison:** a page for two releases of one framework that lists entries added, without counterpart, renamed, and with other tactics.
- **Target tab:** an "AI threats" tab on the five target models. The site tab also lists the assessments of devices, virtual machines and prefixes at the site, and of the services on those devices and virtual machines.
- **Infrastructure in scope:** a panel on the assessment, computed when shown. It lists each group with its number and a link to the filtered NetBox list:
  - device: its site, services and IP addresses;
  - virtual machine: its cluster, site, services and IP addresses;
  - service: its parent and its IP addresses;
  - prefix: its scope and the IP addresses inside it;
  - site: its devices, virtual machines and prefixes.
- **Reports:** four menu links to the assessment list with fixed filters:
  - applicable and not mitigated: `status=applicable`;
  - accepted and expired, or expiring within 30 days: `status=accepted`, `expires_within=30`;
  - needing re-review: `needs_rereview=true`;
  - mitigated without evidence: `status=mitigated`, `has_mitigation=false`.
- **Events:** NetBox event rules work on assessments, including the updates made by an import or by the deletion of a target.
- **Attribution:** the detail page of a release shows its source and licence, and the plugin's documentation names MITRE ATLAS and the OWASP lists with their links and licences.

## Design risks

- **Format drift.** A new major format version is refused until the importer is updated. New fields of a minor version are kept in `raw`.
- **Monthly releases.** Each of the last three ATLAS releases removed and renamed techniques: between 2026.11 and 2026.12 one id disappeared and seven techniques were renamed. Somebody has to work through the flagged assessments, or stay on a release on purpose.
- **Counterpart by name.** An OWASP entry that keeps its name may still have changed in scope. The plugin does not see this.
- **Licences.** The plugin copies nothing from the ATLAS website, only from the repository, and only ids and names from OWASP. Attribution is given in any case; what a licence requires of an operator who republishes the data is the operator's decision.
- **Target depth.** The targets are core objects, so the map shows where AI workloads run and not which AI system they are. Records of other AI plugins are not targets, because those plugins do not exist yet.
- **NIST AI 100-2 E2025** is not shipped as a catalogue: its publication page offers a PDF and no machine-readable list. An operator can enter its classes as a custom framework.
- **ISO/IEC 27090:2026**, on security threats to AI systems, was published on 14 October 2026 and is sold, not freely readable. It is not used here.
- **No expiry message.** An accepted risk that expires changes nothing in the database, so no event is sent. The report shows it, and an external scheduler can read the same filter through the API.
- **Overlap.** No NetBox plugin for ATLAS was found in a GitHub search. Governance products and ATLAS's own tools may cover part of the purpose.

## Sources

Read on 21 December 2026:

- ATLAS data release 2026.11 and the README of the repository: <https://github.com/mitre-atlas/atlas-data>
- OWASP Top 10 for LLM Applications 2025: <https://genai.owasp.org/llm-top-10/>
- OWASP release post for the agentic list: <https://genai.owasp.org/2025-12-09/owasp-top-10-for-agentic-applications-the-benchmark-for-agentic-security-in-the-age-of-autonomous-ai/>
- NetBox 4.7.6 source code.

Read on 25 December 2026:

- `atlas-data`: README, licence, changelog (extracts), release list, `atlas/schemas.py` (in part), `atlas/enums.py`, the link pattern in `tools/atlas_to_stix.py`, and the data files 2026.05, 2026.09, 2026.10, 2026.11 and 2026.12 in format 6.
- The README of the OWASP LLM list with the 2026 edition: <https://github.com/GenAI-Security-Project/GenAI-LLM-Top10>, and its file `2026/final/mappings/asi-2026.json`.
- The OWASP pages above again, and the resource page of the agentic list: <https://genai.owasp.org/resource/owasp-top-10-for-agentic-applications-for-2026/>
- The publication page of NIST AI 100-2 E2025, not the document: <https://csrc.nist.gov/pubs/ai/100/2/e2025/final>
- The catalogue entry of ISO/IEC 27090:2026, not the standard: <https://webstore.iec.ch/en/publication/117332>
