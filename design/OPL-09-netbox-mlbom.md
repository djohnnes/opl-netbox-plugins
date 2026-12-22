# OPL-09. Model supply-chain registry (`netbox-mlbom`)

- Package: `netbox-mlbom`
- Status: Proposal; nothing is built
- NetBox: 4.7.6

## Problem

An **ML-BOM** (machine-learning bill of materials) is a structured list of a model, the datasets used with it, its licences, digests and lineage. Security and legal teams are asked supply-chain questions about models: where did these weights come from, which base model was fine-tuned, which dataset was used, is the licence one the organisation allows, and which production host runs this exact file. Models and datasets live in registries and file stores that NetBox does not know; the hosts that run them are in NetBox. The plugin keeps the model record in standard-aligned fields, ties it to the hosts, storage services and tenants it is used on, checks completeness so an export is valid, and exports a CycloneDX document.

**Scope statement.** The plugin stores records about machine-learning models and datasets and checks them for completeness. It does not scan model files, compute or verify digests or signatures, or judge whether a licence permits a use, and it gives no legal advice. Its licence check compares the licence class the operator recorded with the classes the operator allowed.

## Standards

- **CycloneDX 1.7** (released 21 October 2025 per the CycloneDX overview page; also published as ECMA-424, a publication not confirmed at ecma-international.org, open question Q1). Read in the 1.7 schema file (`bom-1.7.schema.json` on the `master` branch of the CycloneDX specification repository, of which the first 200,000 of 315,716 characters were read; whether it equals the released 1.7 schema is open question Q2):
  - component `type` values: `application`, `framework`, `library`, `container`, `platform`, `operating-system`, `device`, `device-driver`, `firmware`, `file`, `machine-learning-model`, `data`, `cryptographic-asset`;
  - component `supplier` and `manufacturer` (organisational entities), `publisher` (string), `authors` (array of organisational contacts), `hashes`, `externalReferences`, `pedigree` (with `ancestors`, an array of components), and `data` (an array of `componentData`, to be given for `data` components only);
  - `modelCard`: `bom-ref`, `modelParameters`, `quantitativeAnalysis`, `considerations`, `properties`;
  - `modelParameters`: `approach` (an object whose `type` is one of `supervised`, `unsupervised`, `reinforcement-learning`, `semi-supervised`, `self-supervised`), `task`, `architectureFamily`, `modelArchitecture`, `datasets`, `inputs`, `outputs` (each input or output item has one property, `format`);
  - `modelParameters.datasets` items: either an inline `componentData` object or an object with only a `ref` to another element;
  - `componentData`: `type` is required, one of `source-code`, `configuration`, `dataset`, `definition`, `other`; `sensitiveData` is an array of strings; `governance` holds `custodians`, `stewards` and `owners`;
  - hash algorithms: `MD5`, `SHA-1`, `SHA-256`, `SHA-384`, `SHA-512`, `SHA3-256`, `SHA3-384`, `SHA3-512`, `BLAKE2b-256`, `BLAKE2b-384`, `BLAKE2b-512`, `BLAKE3`, `Streebog-256`, `Streebog-512`;
  - external reference type `model-card` exists.
- **SPDX 3.0.1**, AI and Dataset profiles.
  - `AIPackage` (subclass chain `Package` → `SoftwareArtifact` → `Artifact` → `Element`). Properties with minimum count 1: `creationInfo`, `downloadLocation`, `name`, `packageVersion`, `primaryPurpose`, `releaseTime`, `spdxId`, `suppliedBy`. All others are optional, among them `builtTime` and `originatedBy`, and the AI properties `autonomyType`, `domain`, `energyConsumption` (a structured class, not a string), `hyperparameter`, `informationAboutApplication`, `informationAboutTraining`, `limitation` (at most one string), `metric`, `metricDecisionThreshold` (both dictionary entries), `modelDataPreprocessing`, `modelExplainability`, `safetyRiskAssessment`, `standardCompliance`, `typeOfModel`, `useSensitivePersonalInformation`.
  - AI profile conformance: every AI package has exactly one relationship of type `hasConcludedLicense` and exactly one of type `hasDeclaredLicense`.
  - Vocabularies: `PresenceType` = `yes`, `no`, `noAssertion`; `SafetyRiskAssessmentType` = `serious`, `high`, `medium`, `low`; `DatasetType` = `audio`, `categorical`, `graph`, `image`, `noAssertion`, `numeric`, `other`, `sensor`, `structured`, `syntactic`, `text`, `timeseries`, `timestamp`, `video`; `SoftwarePurpose` has 29 values, including `model` and `data`.
  - Relationship types used: `trainedOn`, `testedOn`, `descendantOf`, `hasConcludedLicense`, `hasDeclaredLicense`.
  - `DatasetPackage` mandatory properties: `builtTime`, `creationInfo`, `datasetType` (one or more), `downloadLocation`, `name`, `originatedBy`, `primaryPurpose`, `releaseTime`, `spdxId`. The `DatasetPackage` page has been read once and not read again, so this list is unconfirmed (open question Q3).
- **EU AI Act** (Regulation (EU) 2024/1689), context only, no rule rests on it: Annex IV 2(a) (use of pre-trained systems or tools from third parties) and 2(d) (datasheets describing training data and their provenance); Art. 53(1)(a)–(d) for providers of general-purpose AI models and the Art. 53(2) exemption for free and open-source models (artificialintelligenceact.eu pages). No source read says that a CycloneDX or SPDX file meets any of these duties (open question Q4).
- **OWASP Top 10 for LLM Applications 2025**, LLM03:2025 Supply Chain (genai.owasp.org); used as a label in reports only.
- **Package URL (purl)**: stored as an identifier; the purl specification has not been read, so no purl type is validated (open question Q5).

## Data model

All models extend `NetBoxModel`. `ModelArtifact` and `Dataset` also take `netbox.models.features.ContactsMixin` (documented for plugins in the NetBox 4.7.6 plugin documentation; it adds the Contacts tab and lets `tenancy.ContactAssignment` rows point at the object). Owners and custodians are therefore `tenancy.Contact` rows assigned with a `tenancy.ContactRole` (role names are plugin settings, default `owner` and `custodian`), not plugin fields. Generic relations use a `ContentType` FK plus an object id, as NetBox core does.

**ModelArtifact**: one model at one version; one CycloneDX component of type `machine-learning-model`; one SPDX `AIPackage`.

- `name` (required), `slug` (required), `version` (required text; CycloneDX `version`, SPDX `packageVersion`); unique together (`slug`, `version`).
- `supplier_tenant`: optional FK to `tenancy.Tenant`; `supplier_name`: optional text (CycloneDX `supplier.name`, SPDX `suppliedBy`).
- `originator`: optional text (SPDX `originatedBy`; not exported to CycloneDX in the first version).
- `package_url` (optional text), `download_location` (optional URL; SPDX `downloadLocation`), `homepage` (optional URL).
- `release_time` (optional datetime; SPDX `releaseTime`), `built_time` (optional datetime; SPDX `builtTime`).
- `primary_purpose`: choice of the 29 SPDX `SoftwarePurpose` values; required, default `model`.
- `model_format`: choice `safetensors`, `gguf`, `onnx`, `pytorch_pickle`, `tensorflow_savedmodel`, `other`; optional. The plugin's own list. Pickle-based formats show a notice that loading them can execute code; this is a security note, not a standard field.
- `quantization`: optional free text; no naming standard was found.
- `parameter_count`: optional positive big integer.
- `declared_license`, `concluded_license`: each an optional FK to `ModelLicense`, `PROTECT`.
- `status`: choice `draft`, `approved`, `restricted`, `deprecated`, `withdrawn`; required, default `draft`.
- `properties_unmapped`: JSON, default empty; holds fields of an imported document the plugin does not map (later import).
- **Model card fields**, all optional:
  - `approach`: choice `supervised`, `unsupervised`, `reinforcement-learning`, `semi-supervised`, `self-supervised` (CycloneDX `approach.type`; values stored exactly as the schema spells them).
  - `task`, `architecture_family`, `model_architecture`: text (CycloneDX `task`, `architectureFamily`, `modelArchitecture`).
  - `input_formats`, `output_formats`: lists of text (CycloneDX `inputs[].format`, `outputs[].format`).
  - `type_of_model`, `domain`, `standard_compliance`: lists of text (SPDX `typeOfModel`, `domain`, `standardCompliance`).
  - `autonomy_type`, `use_sensitive_personal_information`: choice `yes`, `no`, `noAssertion` (SPDX `PresenceType`).
  - `safety_risk_assessment`: choice `serious`, `high`, `medium`, `low` (SPDX `SafetyRiskAssessmentType`).
  - `limitation`, `information_about_training`, `information_about_application`: text (SPDX properties of those names). `model_explainability`, `model_data_preprocessing`: lists of text.
  - `hyperparameters`: JSON object of name to value (SPDX `hyperparameter`, dictionary entries).
  - `model_card_url`: URL, exported as a CycloneDX external reference of type `model-card`.

**ModelMetric**: one performance figure of a model.

- `artifact`: FK, required. `name`: text, required. `value`: text, required. `decision_threshold`: optional text. Unique together (`artifact`, `name`). Exported as SPDX `metric` and, where a threshold is set, `metricDecisionThreshold` entries keyed by the same name; CycloneDX `quantitativeAnalysis.performanceMetrics` (`type`, `value`).

**ArtifactHash**: one digest.

- `artifact`: optional FK to `ModelArtifact`; `dataset`: optional FK to `Dataset`; exactly one is set (rule 3).
- `algorithm`: choice of the 14 CycloneDX hash algorithms listed above; required.
- `value`: text, required, stored lowercase.
- `scope`: choice `weights_file`, `file_manifest`, `archive`; required. `scope_note`: optional text (which file or manifest).
- Exported as CycloneDX `hashes` (the property names inside a hash object have not been read, open question Q6) and, later, SPDX `verifiedUsing`.

**ModelFileLocation**: where the bytes are stored.

- `artifact`: FK, required. `kind`: choice `registry`, `object_store`, `file_share`, `local_disk`, `container_image`; required.
- `url`: optional URL (rule 10). `path`: optional text. At least one of `url` and `path`.
- `assigned_object_type`/`assigned_object_id`: optional generic relation to `dcim.Device`, `virtualization.VirtualMachine` or `ipam.Service`.
- `tenant`: optional FK to `tenancy.Tenant`.
- `verified_on`: optional datetime, written by an external collector after it checked a digest; the plugin computes nothing.

**ModelLicense**: reference table.

- `spdx_id`: optional text (for example `Apache-2.0`); `custom_name`: optional text; exactly one of the two. Unique on each when set.
- `license_class`: choice `permissive`, `weak_copyleft`, `strong_copyleft`, `restricted_use` (use-limited "responsible AI" or non-commercial terms), `proprietary`, `unknown`; required. The class is the operator's classification; SPDX defines no such classes.
- `url`, `text_reference`: optional.
- Validation of `spdx_id` against the SPDX License List is a later item; the list has not been read (open question Q7).

**Dataset**: one CycloneDX component of type `data` with one `data` entry; later one SPDX `DatasetPackage`.

- `name`, `slug`, `version` (required); `description` (optional).
- `data_type`: choice `source-code`, `configuration`, `dataset`, `definition`, `other` (CycloneDX `componentData.type`); required, default `dataset`.
- `spdx_dataset_types`: multi-choice of the 14 SPDX `DatasetType` values; optional in the first version (SPDX export later needs one or more).
- `classification`: optional text (CycloneDX `classification`). `provenance`: optional text (SPDX `dataCollectionProcess`, `sourceInfo`).
- `originator`, `supplier_name`, `download_location`, `release_time`, `built_time`: optional, as on `ModelArtifact`.
- `license`: optional FK to `ModelLicense`, `PROTECT`.
- `contains_personal_data`: choice `yes`, `no`, `noAssertion`; required, default `noAssertion` (SPDX `hasSensitivePersonalInformation`, whose type is open question Q8). `sensitive_data_notes`: list of text (CycloneDX `sensitiveData`, an array of strings).
- `intended_use`, `known_bias`, `anonymization_method`, `preprocessing`, `confidentiality_level`, `availability`, `noise`, `update_mechanism`: optional text; `size`: optional non-negative big integer. These are kept for the later SPDX export; their SPDX types and units are open question Q9.
- `properties_unmapped`: JSON, default empty.

**DatasetUse**: a model's use of a dataset.

- `artifact`, `dataset`: FKs, required. `role`: choice `training`, `fine_tuning`, `evaluation`, `validation`, `reference`; required. Unique together (`artifact`, `dataset`, `role`).
- CycloneDX export: one `modelCard.modelParameters.datasets` item `{ "ref": <bom-ref of the data component> }` per dataset. SPDX export (later): `trainedOn` for `training` and `fine_tuning`, `testedOn` for `evaluation` and `validation`; `reference` is not exported to SPDX.

**ModelLineage**: how one artefact came from another.

- `child`, `parent`: FKs to `ModelArtifact`, required. `kind`: choice `fine_tune`, `quantization`, `distillation`, `merge`, `adapter`, `conversion`, `other` (the plugin's own list); required. `method_note`: optional text; `date`: optional date. Unique together (`child`, `parent`).
- A merge has several parents, so a child may have several rows. Exported as CycloneDX `pedigree.ancestors` (the parent component, by reference) and, later, SPDX `descendantOf`. There is no `parent` field on `ModelArtifact`; lineage lives only in this table.

**ModelDeployment**: a model artefact running somewhere.

- `artifact`: FK, required, `PROTECT`.
- `assigned_object_type`/`assigned_object_id`: required generic relation to `dcim.Device`, `virtualization.VirtualMachine`, `virtualization.Cluster` or `ipam.Service` (whose parent in 4.7.6 is a device, a VM or an FHRP group).
- `environment`: choice `production`, `staging`, `development`, `test`; required. `tenant`: optional FK to `tenancy.Tenant`.
- `start_date` (required), `end_date` (optional, not before `start_date`).
- `ai_system_reference`: optional text naming a system in OPL-08 (`netbox-ai-register`). A real FK across two optional plugins is a later item.

**ExportJob**: one export, kept for audit. `format` (choice `cyclonedx-1.7-json`), `scope` (text: the objects exported), `document_digest` (SHA-256 of the document), `status` (`succeeded`, `refused`, `failed`), `errors` (text), `created` (from `NetBoxModel`). Read-only in the UI.

## Rules enforced on save

Validation sits in each model's `clean()`, so the UI form, the REST API and the CSV import refuse the same input. A rule marked *warning* does not block; it shows on the object page and in the completeness API. Rules that look at related rows are checked when the parent object is saved with the status named in the rule; as related rows are created after the parent, an artefact is created at `draft` and approved afterwards.

1. `ModelArtifact.status = approved` requires: `version`, `download_location`, `release_time`, `primary_purpose`, and one of `supplier_tenant` or `supplier_name` (the SPDX `AIPackage` properties with minimum count 1 that the plugin stores; `name` is always required, `spdxId` and `creationInfo` are generated at export; `originator` is not required, because `originatedBy` has minimum count 0); both licences set; at least one `ArtifactHash` with `scope` `weights_file` or `file_manifest` and an algorithm other than `MD5` and `SHA-1` (a plugin policy, not a standard rule).
2. An `ArtifactHash.value` is stored lowercase and must be hexadecimal of the length its algorithm gives: 32 characters for MD5; 40 for SHA-1; 64 for SHA-256, SHA3-256, BLAKE2b-256, Streebog-256, and for BLAKE3 (the plugin accepts only BLAKE3's default 256-bit output); 96 for SHA-384, SHA3-384, BLAKE2b-384; 128 for SHA-512, SHA3-512, BLAKE2b-512, Streebog-512.
3. An `ArtifactHash` has exactly one of `artifact` and `dataset`. Unique together (`artifact` or `dataset`, `algorithm`, `value`).
4. `ModelArtifact.status = approved` is refused when `concluded_license` has `license_class = unknown`.
5. `ModelLineage`: `child` differs from `parent`; the graph is acyclic (a child cannot be its own ancestor); a child linked with `kind` `quantization`, `conversion` or `adapter` has exactly one parent row; a child with `kind = merge` has at least two parent rows, checked when the child is approved.
6. A `ModelDeployment` cannot be created, or moved to another host, for an artefact whose status is `withdrawn` or `restricted`. Existing deployments are not changed; a report lists them.
7. A `ModelDeployment` in `production` requires its artefact to be `approved`.
8. *Warning:* a `Dataset` with `contains_personal_data = yes` and an empty `provenance`, or without a contact assigned in the custodian role, is flagged; so is every `ModelArtifact` with a `training` or `fine_tuning` `DatasetUse` of that dataset.
9. `ModelLicense` has exactly one of `spdx_id` and `custom_name`.
10. A URL field (`download_location`, `homepage`, `model_card_url`, `ModelFileLocation.url`) is refused when it carries user information (`user:password@`) or a query key from a configurable list (default `token`, `access_token`, `api_key`, `sig`, `signature`, `x-amz-signature`, `x-amz-credential`), so credentials are not stored.
11. `end_date` of a deployment is not before its `start_date`; the generic relations accept only the listed types.

Export-time checks (not `clean()`):

12. Each exported component gets a `bom-ref` built from slug and version; the exporter refuses a document in which two `bom-ref` values are equal.
13. An export of an artefact that fails rule 1 is refused, naming each missing field; the refusal is recorded in `ExportJob`.
14. Every exported document is validated against the bundled CycloneDX 1.7 JSON schema before it is returned; a failure is recorded in `ExportJob` and nothing is returned.

## UI, API and integrations

- **Generic views** for each model: list, detail, add/edit, CSV/YAML import, bulk edit, bulk delete, changelog, journal; Contacts tab on `ModelArtifact` and `Dataset`.
- **Artefact page**: model-card panel, metrics, hashes, licences, lineage (parents and children), datasets with roles, file locations, deployments, and a completeness list ("CycloneDX 1.7: ready" or the missing fields).
- **Host tab**: a "Models" tab on `dcim.Device`, `virtualization.VirtualMachine`, `virtualization.Cluster` and `ipam.Service` pages, registered with `register_model_view`, listing artefacts deployed there and, on devices, VMs and services, artefacts whose files are stored there.
- **Export**: `GET /api/plugins/mlbom/artifacts/<id>/export/?format=cyclonedx-1.7-json` returns one document with the artefact, its datasets, its parent artefacts and their hashes and licences; a bulk export by tenant or environment.
- **REST API and GraphQL** in the documented NetBox pattern (`NetBoxModelSerializer`, `NetBoxModelViewSet`, nested brief objects, strawberry types). **Filter sets** for licence class, status, environment and tenant. **Search indexes** on names, purls and hash values, so a search for a SHA-256 value finds the artefact.
- **Reports**: "deployed models by licence class", "datasets with personal data", "withdrawn or restricted but deployed", "artefacts with no digest".
- **Integrations (optional)**: OPL-08 (`netbox-ai-register`) and `netbox-ai` by text reference only (below). External collectors write `verified_on` through the REST API with their own token.

## First version and later

**First version:** `ModelArtifact`, `ModelMetric`, `ArtifactHash`, `ModelLicense`, `Dataset`, `DatasetUse`, `ModelLineage`, `ModelDeployment`, `ModelFileLocation`, `ExportJob`; rules 1–14; host tabs; CycloneDX 1.7 JSON export.
**Later:** CycloneDX 1.6 and 1.7 import with dry run and a round-trip test (import, export, compare every mapped field; unmapped fields kept in `properties_unmapped`); SPDX 3.0.1 JSON-LD export and import; per-tenant licence policies (allowed classes, blocked SPDX ids, environments) applied to deployments and to training datasets; a `loaded_digest` field on deployments with an "unverified weights" warning when it matches no hash; signature records; SPDX License List validation; `energyConsumption` and the remaining model-card fields (`considerations`, graphics); a real FK to OPL-08 (`netbox-ai-register`) systems.

## Largest part

The importers and the SPDX graph writer, with round-trip tests, are the largest part of the work.

## Design risks

1. **What does a digest cover?** A model is often many files or a directory. The plugin records a digest and its `scope`, but no standard read defines one digest for a model directory. Operators must choose between a manifest digest and per-file digests.
2. **Format drift.** The 1.7 schema was read from the `master` branch (open question Q2); a schema change after release would change the export. The bundled schema file is pinned by digest at build time.
3. **Two formats do not map one to one.** A third-party mapping (OWASP AIBOM generator documentation) reports that only 17 of 29 fields share a name between CycloneDX and SPDX; that figure has not been checked again (open question Q10). The plugin therefore converts each format to its own model and never converts one format into the other.
4. **SPDX complexity.** SPDX 3.0.1 is a graph of elements, relationships and creation information, not a flat record; the JSON-LD writer is the most expensive later component.
5. **Licence classification** is subjective. Use-restricted AI licences have no SPDX class; `restricted_use` is the plugin's own class and needs documentation.
6. **Legal usefulness is unproven.** No regulator that accepts either format for AI Act documentation was found (open question Q4). The plugin is an inventory and security record, not compliance evidence.
7. **Scope creep towards a registry.** Model registries and CI systems are the sources of truth for artefacts; NetBox is the source for hosts. The plugin accepts collector input and does not replace a registry.
8. **Secrets.** The plugin never stores model files or credentials; rule 10 catches the common forms of a token in a URL, not every form.
9. **Dataset confidentiality.** Dataset descriptions can themselves be sensitive; object permissions apply, but NetBox has no field-level hiding.
10. **Standalone or part of OPL-08.** Both link by text in the first version, so either can ship alone (open question Q11).

### Overlap with other plugins and NetBox

- **`netbox-ai`** (AGPL-3.0; NetBox 4.6; 0 stars; 43 commits as read on 21 Dec 2026; its README says live verification is outstanding): `ModelCatalog` and `ModelVariant` hold model name and variant records, plus `GpuDevice`, `InferenceDeployment` and gateway routes. The overlap on "which model is deployed where" is real. This plugin adds what that README does not mention: digests, two licences, datasets, lineage and a CycloneDX export. It imports no code from `netbox-ai`, copies none, and refers to an `InferenceDeployment` only by URL or text. Whether depending on an AGPL-3.0 plugin's models would bind this plugin's licence is a question for legal advice (open question Q12).
- **NetBox Custom Objects** can hold the same fields without the cross-field rules or the export.
- **OPL-08 (`netbox-ai-register`)** is the consumer of these records for Annex IV 2(a) and 2(d).
- **OPL-05 (`netbox-cbom`)** uses CycloneDX for cryptographic assets. A design option: a shared export library would reduce work for both plugins.

## Sources

- <https://raw.githubusercontent.com/CycloneDX/specification/master/schema/bom-1.7.schema.json>
- <https://cyclonedx.org/docs/1.7/json/>
- <https://cyclonedx.org/specification/overview/>
- <https://spdx.github.io/spdx-spec/v3.0.1/model/AI/Classes/AIPackage/>
- <https://spdx.github.io/spdx-spec/v3.0.1/model/AI/AI/>
- <https://spdx.github.io/spdx-spec/v3.0.1/model/Core/Vocabularies/PresenceType/>
- <https://spdx.github.io/spdx-spec/v3.0.1/model/AI/Vocabularies/SafetyRiskAssessmentType/>
- <https://spdx.github.io/spdx-spec/v3.0.1/model/Dataset/Vocabularies/DatasetType/>
- <https://spdx.github.io/spdx-spec/v3.0.1/model/Software/Vocabularies/SoftwarePurpose/>
- <https://spdx.github.io/spdx-spec/v3.0.1/model/Core/Vocabularies/RelationshipType/>
- <https://spdx.github.io/spdx-spec/v3.0.1/model/Dataset/Classes/DatasetPackage/>
- <https://artificialintelligenceact.eu/annex/4/>
- <https://artificialintelligenceact.eu/article/53/>
- <https://genai.owasp.org/llm-top-10/>
- <https://securityboulevard.com/2026/11/the-ai-bill-of-materials-how-to-inventory-your-ai-supply-chain/> (secondary)
- OWASP AIBOM Generator field-mapping reference, third-party (the page at huggingface.co/spaces/GenAISecurityProject/OWASP-AIBOM-Generator answered 404 on 21 December 2026; find its current location before relying on it)
- The `netbox-ai` project's README on GitHub (read 21 Dec 2026)
- NetBox 4.7.6 code: `netbox/models/features.py`, `tenancy/models/contacts.py`, `ipam/constants.py`, `docs/plugins/development/models.md`

## Open questions

Q1. Is CycloneDX 1.7 published as ECMA-424, as the CycloneDX overview page states? It would be settled by reading the publication at ecma-international.org; it affects only how the standard is cited.

Q2. Does the `bom-1.7.schema.json` file on the `master` branch of the CycloneDX specification repository equal the released 1.7 schema, and what do the 115,716 characters after the first 200,000 of that file contain? It would be settled by comparing the released schema file with the one read and reading the rest of it; the bundled schema, export rule 14 and the field lists taken from the schema depend on it.

Q3. Are the mandatory properties of the SPDX 3.0.1 `DatasetPackage` class exactly `builtTime`, `creationInfo`, `datasetType`, `downloadLocation`, `name`, `originatedBy`, `primaryPurpose`, `releaseTime` and `spdxId`? It would be settled by reading the `DatasetPackage` page again; the later SPDX dataset export and the `Dataset` fields kept for it depend on it.

Q4. Does any regulator accept a CycloneDX or SPDX file as documentation for the EU AI Act duties (Annex IV 2(a) and 2(d), Art. 53)? It would be settled by reading regulator guidance, with legal advice if needed; until then the plugin is an inventory and security record and makes no compliance claim.

Q5. What does the Package URL (purl) specification define for package types and their validation? It would be settled by reading the specification; `package_url` stays unvalidated until then.

Q6. What are the property names inside a CycloneDX hash object (for example the algorithm and the content value)? It would be settled by reading the `hash` definition in the 1.7 schema; the `ArtifactHash` export depends on it.

Q7. Which SPDX License List identifiers are valid for `ModelLicense.spdx_id`? It would be settled by reading the SPDX License List; the later `spdx_id` validation depends on it.

Q8. What is the type of the SPDX `hasSensitivePersonalInformation` property of a dataset (a `PresenceType` choice or another type)? It would be settled by reading the Dataset profile; the choice list of `Dataset.contains_personal_data` and its later SPDX export depend on it.

Q9. What are the SPDX types and units of the dataset properties kept for the later export (`intended_use`, `known_bias`, `anonymization_method`, `preprocessing`, `confidentiality_level`, `availability`, `noise`, `update_mechanism`, `size`)? It would be settled by reading the `DatasetPackage` property definitions; the field types of those `Dataset` fields depend on it.

Q10. Is the figure that only 17 of 29 fields share a name between CycloneDX and SPDX, as reported by the OWASP AIBOM generator's mapping documentation, correct? It would be settled by checking again that document and counting; it supports the decision never to convert one format into the other.

Q11. Should this plugin ship standalone or as part of OPL-08 (`netbox-ai-register`)? Both link by text in the first version, so either can ship alone; the decision is open and settles packaging and the later foreign key between the two.

Q12. Would depending on the models of an AGPL-3.0 plugin (`netbox-ai`) bind this plugin's licence? It would be settled by legal advice; the reference-only design avoids the question.
