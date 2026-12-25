# OPL-09. Model supply-chain registry (`netbox-mlbom`)

- Package: `netbox-mlbom`
- Status: Proposal; nothing is built
- NetBox: 4.7.6

## Problem

An **ML-BOM** (machine-learning bill of materials) is a structured list of a model, the datasets used with it, its licences, digests and lineage. Security and legal teams are asked supply-chain questions about models: where did these weights come from, which base model was fine-tuned, which dataset was used, is the licence one the organisation allows, and which production host runs this exact file. Models and datasets live in registries and file stores that NetBox does not know; the hosts that run them are in NetBox. The plugin keeps the model record in standard-aligned fields, ties it to the hosts, storage services and tenants it is used on, checks it for completeness, and reads and writes CycloneDX and SPDX documents.

**Scope statement.** The plugin stores records about machine-learning models and datasets and checks them for completeness. It does not scan model files, compute or verify digests or signatures, or judge whether a licence permits a use, and it gives no legal advice. Its licence check compares the licence class the operator recorded with the classes the operator allowed.

## Standards

- **CycloneDX 1.7**, released on 21 October 2025 and published as ECMA-424, 2nd edition, December 2025. The plugin bundles the schema files of the maintenance release 1.7.2 (`bom-1.7.schema.json` and the three files it refers to: `spdx.schema.json`, `cryptography-defs.schema.json`, `jsf-0.82.schema.json`). Against the first 1.7 release, 1.7.2 changes only descriptions and comments in `bom-1.7.schema.json`. The plugin also bundles the 1.6 schema, for import. Parts used:
  - a component of type `machine-learning-model` with its `modelCard`, and a component of type `data` with its `data` array, which is meant for `data` components only;
  - `hash`: an object with the two required properties `alg` and `content`;
  - `licenses`: each entry may carry `acknowledgement`, which is `declared` or `concluded`;
  - `pedigree.ancestors`: an array of whole components, not of references.
- **SPDX 3.0.1**, AI and Dataset profiles, in the JSON-LD form described by the published JSON schema (`spdx-json-schema.json` for 3.0.1), which the plugin bundles.
  - `AIPackage` needs `creationInfo`, `downloadLocation`, `name`, `packageVersion`, `primaryPurpose`, `releaseTime`, `spdxId` and `suppliedBy`.
  - `DatasetPackage` needs `builtTime`, `creationInfo`, `datasetType` (one or more), `downloadLocation`, `name`, `originatedBy` (exactly one), `primaryPurpose`, `releaseTime` and `spdxId`.
  - Both profiles ask for exactly one `hasConcludedLicense` and exactly one `hasDeclaredLicense` relationship per package. The published JSON schema does not check these rules, nor most of the mandatory properties, so the plugin checks them itself.
- **Package URL** (ECMA-427), clause 5.6: the rules for each component of a purl.
- **SPDX License List** 3.29.0: the ids in the `spdx.schema.json` of CycloneDX 1.7.2, and `exceptions.json` of the same list release, which names the licence exceptions. The plugin bundles both.
- **EU AI Act** (Regulation (EU) 2024/1689), context only, no rule rests on it: Annex IV 2(a) (use of pre-trained systems or tools from third parties) and 2(d) (datasheets describing training data and their provenance), and Art. 53 for providers of general-purpose AI models.
- **OWASP Top 10 for LLM Applications 2025**, LLM03:2025 Supply Chain; used as a label in reports only.

## Data model

The plugin has twelve models, and one link table that has no pages of its own. All extend `NetBoxModel`. `ModelArtifact` and `Dataset` also take `netbox.models.features.ContactsMixin`, so owners and custodians are `tenancy.Contact` rows assigned with a `tenancy.ContactRole`, not plugin fields. The slugs of the two roles are plugin settings (`owner_role`, default `owner`; `custodian_role`, default `custodian`). A generic relation is a `ContentType` foreign key plus an object id, as in NetBox core.

A field is optional and empty by default unless it is marked required or has a default. "List of text" is a JSON array of strings; an empty list is the default.

### Models

**ModelArtifact**: one model at one version. It is one CycloneDX component of type `machine-learning-model` and one SPDX `AIPackage`.

- `name` (text, required), `slug` (required), `version` (text, required). Unique together: `slug`, `version`.
- `description`: text.
- `status`: `draft`, `approved`, `restricted`, `deprecated` or `withdrawn`; required, default `draft`.
- `supplier_tenant` (FK to `tenancy.Tenant`, `PROTECT`) or `supplier_name` (text), not both. The supplier's name is the tenant's name or the text.
- `originator`: text, the organisation that created the model.
- `package_url`: text (rule 11).
- `download_location`, `homepage`, `model_card_url`, `signature_url`: URI (rules 10 and 11). `signature_url` points at a detached signature; the plugin does not verify it.
- `release_time`, `built_time`: date and time.
- `primary_purpose`: one of the 29 SPDX `SoftwarePurpose` values; required, default `model`.
- `model_format`: `safetensors`, `gguf`, `onnx`, `pytorch_pickle`, `tensorflow_savedmodel` or `other`. This is the plugin's own list. The page of a `pytorch_pickle` artefact shows a notice that loading a pickle file can execute code.
- `quantization`: text; no naming standard was found.
- `parameter_count`: positive big integer.
- `declared_license`, `concluded_license`: FK to `ModelLicense`, `PROTECT`.
- Model card:
  - `approach`: `supervised`, `unsupervised`, `reinforcement-learning`, `semi-supervised` or `self-supervised`, spelled as in the CycloneDX schema.
  - `task`, `architecture_family`, `model_architecture`: text.
  - `input_formats`, `output_formats`: list of text.
  - `intended_users`, `use_cases`, `performance_tradeoffs`: list of text.
  - `limitation`, `information_about_training`, `information_about_application`: text.
  - `type_of_model`, `domain`, `standard_compliance`, `model_explainability`, `model_data_preprocessing`: list of text.
  - `autonomy_type`, `use_sensitive_personal_information`: `yes`, `no` or `noAssertion`.
  - `safety_risk_assessment`: `serious`, `high`, `medium` or `low`.
  - `hyperparameters`: JSON object whose values are text, default empty.
- `properties_unmapped`: JSON, default empty, read-only in the form; what an import found and the plugin has no field for.

**ModelMetric**: one performance figure.

- `artifact`: FK to `ModelArtifact`, required, `CASCADE`.
- `name`, `value`: text, required.
- `data_slice`: text, the part of the data the figure was computed on.
- `decision_threshold`, `confidence_lower`, `confidence_upper`: text.
- Unique together: `artifact`, `name`, `data_slice`.

**ModelEnergyUse**: energy used for one activity.

- `artifact`: FK, required, `CASCADE`.
- `activity`: `design`, `data-collection`, `data-preparation`, `training`, `fine-tuning`, `validation`, `deployment`, `inference` or `other`; required.
- `energy_kwh`: decimal with six decimal places, 0 or higher, required.
- `provider_name`: text, required.
- `energy_source`: `coal`, `oil`, `natural-gas`, `nuclear`, `wind`, `solar`, `geothermal`, `hydropower`, `biofuel`, `unknown` or `other`; required, default `unknown`.
- Unique together: `artifact`, `activity`, `provider_name`, `energy_source`.

CycloneDX requires a provider and a source for each energy figure, so both are required here; `unknown` is one of its values for the source.

**ModelLineage**: how one artefact came from another.

- `child`: FK to `ModelArtifact`, required, `CASCADE`. `parent`: FK to `ModelArtifact`, required, `PROTECT`.
- `kind`: `fine_tune`, `quantization`, `distillation`, `merge`, `adapter`, `conversion` or `other`; required. This is the plugin's own list.
- `method_note`: text. `date`: date.
- Unique together: `child`, `parent`.

**ModelFileLocation**: where the bytes are stored.

- `artifact`: FK, required, `CASCADE`.
- `kind`: `registry`, `object_store`, `file_share`, `local_disk` or `container_image`; required.
- `url`: URI. `path`: text. At least one of the two.
- `assigned_object`: optional generic relation to `dcim.Device`, `virtualization.VirtualMachine` or `ipam.Service`.
- `tenant`: FK to `tenancy.Tenant`, `PROTECT`.
- `verified_on`: date and time, written by an external collector after it checked a digest.

**ModelDeployment**: an artefact running somewhere.

- `artifact`: FK, required, `PROTECT`.
- `assigned_object`: required generic relation to `dcim.Device`, `virtualization.VirtualMachine`, `virtualization.Cluster` or `ipam.Service`.
- `environment`: `production`, `staging`, `development` or `test`; required.
- `tenant`: FK to `tenancy.Tenant`, `PROTECT`.
- `start_date`: date, required. `end_date`: date. A deployment without an end date is **running**.
- `loaded_digest_algorithm` (values as in `ArtifactHash`), `loaded_digest` (text, stored in lower case), `loaded_digest_on` (date and time): the digest a collector found on the host. Algorithm and digest are set together.
- `ai_system_reference`: text naming a system in OPL-08 (`netbox-ai-register`). It is text and is not checked, because a foreign key would make OPL-08 a requirement of this plugin.
- Unique together while running: `artifact`, `assigned_object`, `environment`.

### Datasets

**Dataset**: one CycloneDX component of type `data`; one SPDX `DatasetPackage`.

- `name` (text, required), `slug` (required), `version` (text, required). Unique together: `slug`, `version`.
- `description`: text.
- `data_type`: `source-code`, `configuration`, `dataset`, `definition` or `other`; required, default `dataset`.
- `dataset_types`: list with values from `audio`, `categorical`, `graph`, `image`, `noAssertion`, `numeric`, `other`, `sensor`, `structured`, `syntactic`, `text`, `timeseries`, `timestamp`, `video`.
- `originator`, `supplier_name`: text. `download_location`: URI. `release_time`, `built_time`: date and time.
- `declared_license`, `concluded_license`: FK to `ModelLicense`, `PROTECT`.
- `classification`: text.
- `collection_process`: text, how the data was collected. `source_info`: text, where it came from.
- `contains_personal_data`: `yes`, `no` or `noAssertion`; required, default `noAssertion`. SPDX words its property as sensitive personal information; the operator decides what counts.
- `sensitive_data_notes`: list of text.
- `intended_use`, `noise`, `update_mechanism`: text.
- `known_bias`, `anonymization_methods`, `preprocessing`: list of text.
- `confidentiality_level`: `clear`, `green`, `amber` or `red`.
- `availability`: `clickthrough`, `directDownload`, `query`, `registration` or `scrapingScript`.
- `size_bytes`: big integer, 0 or higher. SPDX measures the size in bytes.
- `properties_unmapped`: as on `ModelArtifact`.

**DatasetUse**: a model's use of a dataset.

- `artifact`: FK to `ModelArtifact`, required, `CASCADE`. `dataset`: FK to `Dataset`, required, `PROTECT`.
- `role`: `training`, `fine_tuning`, `evaluation`, `validation` or `reference`; required.
- Unique together: `artifact`, `dataset`, `role`.

### Digests and licences

**ArtifactHash**: one digest.

- `artifact`: FK to `ModelArtifact`, `CASCADE`. `dataset`: FK to `Dataset`, `CASCADE`. Exactly one is set.
- `algorithm`: `MD5`, `SHA-1`, `SHA-256`, `SHA-384`, `SHA-512`, `SHA3-256`, `SHA3-384`, `SHA3-512`, `BLAKE2b-256`, `BLAKE2b-384`, `BLAKE2b-512`, `BLAKE3`, `Streebog-256` or `Streebog-512`; required.
- `value`: text, required, stored in lower case.
- `scope`: `weights_file`, `file_manifest`, `archive` or `unspecified`; required, default `unspecified`.
- `scope_note`: text, which file or manifest.
- Unique together: `artifact`, `algorithm`, `value`, and `dataset`, `algorithm`, `value`.

**ModelLicense**: reference table, filled by the operator and by imports. The plugin ships no rows.

- `slug`: unique, required; letters, digits and hyphens only, because the SPDX export uses it in `LicenseRef-<slug>`.
- `spdx_id` (text, unique when set) or `custom_name` (text, unique when set); exactly one.
- `license_class`: `permissive`, `weak_copyleft`, `strong_copyleft`, `restricted_use` (use-limited "responsible AI" or non-commercial terms), `proprietary` or `unknown`; required, default `unknown`. The class is the operator's classification; SPDX defines no such classes.
- `url`: URI. `text`: text of the licence.

**LicensePolicy**: which licences may be deployed.

- `name`: unique, required. `enabled`: boolean, default true.
- `tenant`: FK to `tenancy.Tenant`, `CASCADE`; empty means every deployment.
- `environments`: list of `ModelDeployment.environment` values; empty means all.
- `allowed_classes`: list of `license_class` values, at least one.
- `include_training_data`: boolean, default false.
- `enforcement`: `refuse` or `warn`; required, default `warn`.
- `blocked_licenses`: many-to-many to `ModelLicense`; these are not allowed even when their class is. The link table `BlockedLicense` has `policy` (FK, `CASCADE`) and `license` (FK, `PROTECT`), unique together, so that a blocked licence cannot be deleted.

### Exchange

**ExchangeRecord**: one export or import, kept for audit. The plugin writes it; users can view and delete it, not add or edit it.

- `direction`: `export` or `import`; required.
- `document_format`: `cyclonedx-1.6-json` (import only), `cyclonedx-1.7-json` or `spdx-3.0.1-json`; empty when an imported file is none of them.
- `scope`: text, the artefacts exported, or the name of the imported file.
- `document_digest`: text, the SHA-256 of the document; empty when none was produced.
- `status`: `succeeded`, `refused` or `failed`; required.
- `messages`: list of text.
- The time is the `created` field of `NetBoxModel`; the user is in the change log. The document itself is not kept.

## Rules enforced on save

The rules sit in each model's `clean()`, so the UI form, CSV import and the REST API refuse the same input. An artefact is created as a draft, gets its related rows, and is then approved. Values that are stored in another form than entered (digests in lower case, `spdx_id` in the spelling of the list) are changed in `save()`, and `clean()` applies the same step before it checks. A deletion is refused by `PROTECT` where the use is a foreign key; rules 2 and 5 use a `pre_delete` receiver that raises `AbortRequest`. That receiver also fires for rows deleted by cascade, so it refuses only when the deletion was started on the digest or lineage row itself, which the `origin` argument of the signal tells.

**Artefacts**

1. An artefact can be saved as `approved` only when it is **complete**: `download_location`, `release_time`, a supplier, `declared_license` and `concluded_license` are set, the class of the concluded licence is not `unknown`, and it has at least one **qualifying digest**. That is an `ArtifactHash` with scope `weights_file` or `file_manifest` and an algorithm other than MD5 and SHA-1. The first three come from the mandatory properties of the SPDX `AIPackage`; the licences come from its AI profile; the digest is a policy of this plugin.
2. An approved artefact stays complete. Its last qualifying digest cannot be deleted, moved or changed so that it no longer qualifies. The class of a licence cannot be set to `unknown` while the licence is the concluded licence of an approved artefact. Deleting the artefact itself still deletes its digests.
3. An artefact with a running production deployment cannot go back to `draft`. It can become `restricted`, `deprecated` or `withdrawn`; its running deployments are then not changed, and a report lists them.
4. A digest is hexadecimal and has the length of its algorithm: 32 characters for MD5; 40 for SHA-1; 64 for SHA-256, SHA3-256, BLAKE2b-256, BLAKE3 and Streebog-256; 96 for SHA-384, SHA3-384 and BLAKE2b-384; 128 for SHA-512, SHA3-512, BLAKE2b-512 and Streebog-512. BLAKE3 can produce other lengths; the plugin accepts 64 only. The same check applies to `loaded_digest`.
5. An artefact is not its own ancestor, directly or through other artefacts. A child with a `quantization`, `conversion` or `adapter` row has no other parent row. A child with a `merge` row has at least two parent rows, of any kind; this last check runs when the child is approved. While the child is approved, a lineage row cannot be added, deleted, moved to another child or changed when the child would then have a `merge` row and only one parent. Rows that are deleted together with their child are not refused.

**Deployments**

6. The status of the artefact limits a running deployment: none for `withdrawn` or `restricted`; in `production` only `approved`. The rule is checked when a running deployment is created, when an ended one loses its end date, and when the artefact, the host, the environment or the tenant of a running one changes. Other edits, such as setting the end date, are always possible. A deployment entered with an end date is history and is not checked.
7. A licence policy applies to a running deployment when it is enabled, its tenant is empty or equal to the deployment's tenant, and its environments are empty or contain the deployment's environment. The licence judged is the concluded licence, else the declared one; without either the class counts as `unknown`. The deployment breaks the policy when the class is not in `allowed_classes` or the licence is in `blocked_licenses`. With `include_training_data` the same test is made for each dataset the artefact uses for `training` or `fine_tuning`. With `refuse` the deployment is refused, naming the policy and the licence, at the same moments as in rule 6; with `warn` it is saved and flagged. A policy, licence or dataset use that changes later never changes a deployment; the report lists the deployments that now break a policy.
8. `end_date` is not before `start_date`. The generic relations accept only the listed types, and the object must exist.

**Licences, locations and identifiers**

9. `spdx_id` is a value of the bundled SPDX licence list, compared without regard to case and stored as the list writes it. A licence that is not on the list, or an expression such as `MIT OR Apache-2.0`, is entered as `custom_name`. The bundled list of ids also contains licence exceptions, such as `Classpath-exception-2.0`; they are not licences on their own and are refused as `spdx_id`.
10. A URI field, and the qualifiers of `package_url`, are refused when they carry a user name or password, or a query key from the setting `secret_query_keys` (default `token`, `access_token`, `api_key`, `sig`, `signature`, `x-amz-signature`, `x-amz-credential`), so that credentials are not stored.
11. A URI field has a scheme; schemes such as `s3` and `oci` are allowed, `javascript` and `data` are not, and only `http` and `https` are shown as links. `package_url` follows ECMA-427 clause 5.6: the scheme `pkg`, a type that starts with a letter and holds only letters, digits, `.` and `-`, a name, and correctly formed qualifiers. The rules of each single purl type are not checked, because the list of types changes outside the standard.

Conditions shown as warnings on the object page, in the list filter "has warnings" and in the reports:

- a dataset with `contains_personal_data` = `yes` and either no `collection_process` and no `source_info`, or no contact in the custodian role; and every artefact that uses such a dataset for `training` or `fine_tuning`;
- a running deployment whose `loaded_digest` equals no `ArtifactHash` of the artefact with the same algorithm ("unverified weights"). It is a warning because the collector reports what it found;
- a running deployment that breaks rule 6 or 7 because something changed after it was saved;
- an approved artefact without a contact in the owner role.

**Deletion.** An artefact with deployments, or that is the parent of another artefact, cannot be deleted; neither can a dataset that an artefact uses, a licence that an artefact, a dataset or a policy names, or a tenant that a supplier, location or deployment field names. The policies of a tenant are deleted with it. When a device, virtual machine, cluster or service is deleted, a `pre_delete` receiver deletes its deployment rows one by one, so that each is in the change log, and empties `assigned_object` of the file locations stored there, which keep their URL or path. Without either field a location cannot exist, so none becomes invalid.

## Documents: mapping, export and import

### Field mapping

One mapping serves export and import. "–" means the format has no place for the value: it is not exported, and the export says so in its messages.

| Plugin | CycloneDX 1.7 | SPDX 3.0.1 |
| --- | --- | --- |
| Artefact | component `machine-learning-model` | `ai_AIPackage` |
| Dataset | component `data` with one `data` entry | `dataset_DatasetPackage` |
| `name`, `version`, `description` | same names | `name`, `software_packageVersion`, `description` |
| `slug` | property `slug` | in the `spdxId` |
| supplier | `supplier.name` | `suppliedBy`, an `Organization` |
| `originator` | `manufacturer.name` | `originatedBy`, an `Organization` |
| `package_url` | `purl` | `software_packageUrl` |
| `download_location` | external reference `distribution`; for a dataset also `data[0].contents.url` | `software_downloadLocation` |
| `homepage` | external reference `website` | `software_homePage` |
| `model_card_url` | external reference `model-card` | external reference `documentation` |
| `signature_url` | external reference `digital-signature` | external reference `other`, comment `digital-signature` |
| `release_time`, `built_time` | properties `release-time`, `built-time` | `releaseTime`, `builtTime`, in UTC, whole seconds |
| `primary_purpose` | – | `software_primaryPurpose` (always `data` for a dataset) |
| `model_format`, `quantization`, `parameter_count` | properties `model-format`, `quantization`, `parameter-count` | – |
| licences | `licenses`, with `acknowledgement`; `id` for an SPDX id, else `name`; with `url` | one `hasDeclaredLicense` and one `hasConcludedLicense` relationship to a `simplelicensing_LicenseExpression` |
| digests | `hashes` (`alg`, `content`); scope and note in the property `hash-scope` | `verifiedUsing`, a `Hash`; scope and note in its `comment` |
| `approach`, `task`, `architecture_family`, `model_architecture`, input and output formats | `modelCard.modelParameters` | – |
| `intended_users`, `use_cases`, `performance_tradeoffs` | `modelCard.considerations`: `users`, `useCases`, `performanceTradeoffs` | – |
| `limitation` | `considerations.technicalLimitations`, one entry | `ai_limitation` |
| the other model-card fields | – | the `ai_` property of the same meaning; `hyperparameters` as `DictionaryEntry` items |
| `ModelMetric` | `quantitativeAnalysis.performanceMetrics`: `type`, `value`, `slice`, `confidenceInterval`; threshold – | `ai_metric`, and `ai_metricDecisionThreshold` with the same key; the key is the name, with the slice in brackets when set; confidence interval – |
| `ModelEnergyUse` | `considerations.environmentalConsiderations.energyConsumptions`: one entry per activity, its rows as `energyProviders`, their sum as `activityEnergyCost` | `ai_energyConsumption` in `kilowattHour`: the sum per activity for `training`, `fine-tuning` and `inference`; other activities, provider and source – |
| `DatasetUse` | `modelParameters.datasets`, one `ref` per dataset; roles in the property `dataset-role` | `trainedOn` for `training` and `fine_tuning`, `testedOn` for `evaluation` and `validation`; `reference` – |
| `ModelLineage` | `pedigree.ancestors`; kind, note and date in the properties `lineage-kind`, `lineage-note` and `lineage-date` of the ancestor | `descendantOf`; kind and note in the `comment` of the relationship; date – |
| dataset `data_type`, `classification`, `sensitive_data_notes` | `data[0]`: `type`, `classification`, `sensitiveData` | – |
| the other dataset fields | – | the `dataset_` property of the same meaning; `source_info` as `software_sourceInfo` |

File locations, deployments, policies, `status` and `properties_unmapped` are never exported. The CycloneDX properties carry the prefix `netbox-mlbom:`. `hash-scope` has the value `<algorithm>:<digest>:<scope>:<note>` and `dataset-role` the value `<role>:<bom-ref>`, one property per digest or use.

For SPDX, algorithm names are written as SPDX spells them (`sha256`, `sha3_256`, `blake2b256`); SPDX has no value for Streebog, which is written as `other`. The comment of a `Hash` is `<algorithm>:<scope>:<note>` with the plugin's name of the algorithm, and the comment of a `descendantOf` relationship is `<kind>:<note>`. A missing licence of a dataset or parent is written as `expandedlicensing_NoAssertionLicense`. A custom licence becomes the expression `LicenseRef-<slug>`, with `simplelicensing_customIdToUri` pointing to a `simplelicensing_SimpleLicensingText` element that holds `text`, or the name when there is no text.

### Export

`POST /api/plugins/mlbom/artifacts/export/` and a button on the artefact page and list. Input:

- `format`: `cyclonedx-1.7-json` or `spdx-3.0.1-json`;
- `artifacts` (ids), or a filter by `tenant` and `environment` that selects the artefacts with a matching running deployment;
- `include_lineage`: default true, all ancestors;
- `include_contacts`: default false. When true, the names of owners and custodians are written to `governance` of the CycloneDX data components. Names are personal data, so they are left out unless asked for. The contacts of artefacts are never written, because the model card has no place for them, and SPDX exports carry no contacts.

The answer is one document and the messages; the document holds the artefacts, their datasets and, with `include_lineage`, their ancestors. The datasets of an ancestor that was not selected itself are left out, and so are its references to them. It is written as follows:

- **CycloneDX:** `serialNumber` is a new UUID, `version` is 1, `metadata.timestamp` is the time of the export. A single artefact is `metadata.component`; several artefacts are in `components`, as are all datasets. An ancestor is written whole inside `pedigree.ancestors`, with its own ancestors inside it and without a `bom-ref`, because the same ancestor can occur more than once. Every other component has the `bom-ref` `model:<slug>@<version>` or `dataset:<slug>@<version>`, which is unique because `slug` and `version` are.
- **SPDX:** one `@graph` with `CreationInfo` (`specVersion` 3.0.1), one `SpdxDocument` that lists all elements, has the artefacts as `rootElement` and names the profiles `core`, `software`, `simpleLicensing`, `ai` and, with datasets, `dataset`. Element ids are `<spdx_namespace>/<new UUID>#<bom-ref>`, with the `bom-ref` percent-encoded; other elements have a running number after the `#`. The settings `spdx_namespace` (a URI) and `spdx_creator` (the name of the creating organisation) have no default.

An export is refused, with every missing field named, when

12. a selected artefact is not complete in the sense of rule 1, whatever its status;
13. for SPDX, `spdx_namespace` or `spdx_creator` is not set; or a dataset in the document lacks `originator`, `download_location`, `release_time`, `built_time` or `dataset_types`; or an ancestor in the document lacks a supplier, `download_location` or `release_time`. The user can complete the record or export without lineage;
14. the selection is empty or larger than the setting `export_max_artifacts` (default 500).

Every document is then validated against the bundled schema. If that fails, nothing is returned and the `ExchangeRecord` has the status `failed` with the schema messages. Every export writes one `ExchangeRecord`, also a refused one.

### Import

`POST /api/plugins/mlbom/import/`, a form in the UI and the management command `import_mlbom <file>`. Input: a JSON file, `dry_run` (default true) and `on_existing` (`skip` or `fill`, default `skip`).

1. The file is refused when it is larger than the setting `import_max_bytes` (default 10 MB), is not JSON, is none of the three formats, or fails the bundled schema of its format. An SPDX file must be in the compact form the published JSON schema describes; other JSON-LD forms are refused.
2. The import reads CycloneDX components of the types `machine-learning-model` and `data`, wherever they stand in the document, and inline `componentData` with a name; or SPDX elements of the types `ai_AIPackage` and `dataset_DatasetPackage` with their relationships. Other components are ignored and counted in the messages.
3. The name is `<group>/<name>` when the component has a group. The slug is the one the document carries in the places the mapping names, when it is there and valid. Otherwise it is made from the name: `/`, `.`, `:` and `_` are replaced by `-`, Django's `slugify` is applied and the result is cut to 100 characters; a name that leaves nothing gives `x-` and the first eight digits of its SHA-256. A missing version becomes `unspecified`. Two components that lead to the same slug and version are the same object when their digests are equal or one of them has none; otherwise the file is refused.
4. An object whose slug and version exist already is left unchanged with `skip`. With `fill` its empty fields are filled; a value that is present is never overwritten. The supplier counts as one value: when `supplier_tenant` or `supplier_name` is set, the supplier of the file is not used. A related row is added only when the object has none for the same digest, metric name and slice, activity, dataset or parent, so that a second import does not count energy twice or add a second role.
5. New artefacts are created as `draft`. A licence is found by `spdx_id`, else by `custom_name`, without regard to case. One that is not in `ModelLicense` is created with the class `unknown` and a slug made from that value as in step 3, with a number added when it is taken. A CycloneDX licence without `acknowledgement` is taken as declared. An expression that is a single SPDX id is read as that id; any other expression becomes a `custom_name`. A digest without a scope gets `unspecified`, a dataset use without a role becomes `reference` and a lineage row without a kind becomes `other`. SPDX `trainedOn` is read as `training` and `testedOn` as `evaluation`.
6. An energy provider without a name, and every SPDX energy figure, gets the provider `unspecified`; an SPDX figure gets the source `unknown`. `megajoule` is divided by 3.6, and a figure in the unit `other` is kept as unmapped. Figures are rounded to six decimal places, and those with the same activity, provider and source are added. When the figures of the providers of one CycloneDX activity do not add up to its total at that precision, the entry is kept as unmapped. Several technical limitations are joined into one text, one per line.
7. Everything in a component that has no field is kept in `properties_unmapped` and named in the messages. This includes ethical considerations, fairness assessments, graphics, CO2 figures, governance contacts, sensors, a metric without a name or value or with the name and slice of an earlier one, a digest with an algorithm the plugin does not have, a second value where the plugin has one field (such as a second declared licence), and a URI that rule 10 refuses, which is named without its value and not stored.
8. All rules above apply to the imported rows. The import is one transaction: when one row is refused, nothing is stored and all refusals are listed.

A dry run returns the same list of objects to create, fill or skip, stores nothing and writes no `ExchangeRecord`. A real import writes one, also when it is refused. A test per format exports a full record, imports it into an empty database and compares every field that the format can carry; the known differences for SPDX are the dataset roles it merges and the provider and source of energy figures.

## UI, API and integrations

- **Standard views:** list, detail, add, edit, CSV import, bulk edit and bulk delete for every model except `ExchangeRecord`, which has list, detail and delete; with REST, GraphQL and the Contacts tab on artefacts and datasets.
- **Artefact page:** model card, metrics, energy, digests, licences, lineage (parents and children), datasets with their roles, file locations, deployments, warnings, and for each format "ready" or the list of missing fields. The same list is `GET /api/plugins/mlbom/artifacts/<id>/completeness/`.
- **Host tab:** a "Models" tab on device, virtual machine, cluster and service pages, with the artefacts deployed there and, except on clusters, the artefacts whose files are stored there.
- **Filters and search:** filters by licence class, status, environment, tenant and warnings; a search index on names, purls and digests, so that a search for a SHA-256 value finds the artefact.
- **Reports**, each a page with CSV download: deployed models by licence class; running deployments that break rule 6 or a licence policy; datasets with personal data and the models trained on them; artefacts without a qualifying digest; running deployments with unverified weights.
- **Collectors** write `verified_on` and the `loaded_digest` fields through the REST API with their own token. The plugin does not contact any host.

## Design risks

- **What a digest covers.** A model is often many files. No standard that was read defines one digest for a model directory, so the operator chooses between a manifest digest and per-file digests, and records it in `scope`.
- **Two formats that differ.** CycloneDX and SPDX do not map one to one. The plugin converts each format to its own model and never one format into the other; the table above shows what each cannot carry.
- **Not modelled.** Ethical considerations, fairness assessments, graphics and CO2 figures of the CycloneDX model card are kept from an import but cannot be edited or exported. Signatures are recorded as a link only.
- **Licence classification** is subjective. `restricted_use` is the plugin's own class.
- **Licence list.** A licence added to the SPDX list after version 3.29.0 is entered as a custom name until a plugin release bundles a newer list, because the CycloneDX schema refuses an unknown id.
- **Legal usefulness is unproven.** No source that was read says that a regulator accepts either format as documentation for the EU AI Act. The plugin is an inventory and security record, not compliance evidence.
- **Not a model registry.** Model registries and CI systems remain the sources of truth for artefacts, NetBox for hosts.
- **Secrets.** Rule 10 catches the common forms of a credential in a URI, not every form.
- **Confidential descriptions.** Object permissions apply, but NetBox cannot hide single fields.
- **Other plugins.** This plugin ships on its own. OPL-08 (`netbox-ai-register`) is linked by text only. OPL-05 (`netbox-cbom`) also writes CycloneDX; the two share no code.
- **Overlap with [`netbox-ai`](https://github.com/JamesonRGrieve/netbox-ai)** (AGPL-3.0; its README names NetBox 4.6 and 4.7). Its `ModelCatalog`, `ModelVariant` and `InferenceDeployment` also record which model runs where, to place models on GPUs. Its README names no digests, datasets, lineage, licence policies or document exchange. This plugin uses none of its code and does not depend on it.
- NetBox Custom Objects can hold the same fields without the rules and the document exchange.

## Sources

Read on 21 December 2026:

- SPDX 3.0.1: `AIPackage`, the AI profile and the vocabularies `PresenceType`, `SafetyRiskAssessmentType`, `DatasetType`, `SoftwarePurpose` and `RelationshipType`.
- EU AI Act, Annex IV and Art. 53 (artificialintelligenceact.eu).
- OWASP Top 10 for LLM Applications 2025 (genai.owasp.org).
- NetBox 4.7.6 code: `netbox/models/features.py`, `tenancy/models/contacts.py`, `ipam/constants.py`.

Read on 25 December 2026:

- The README of the `netbox-ai` project: <https://github.com/JamesonRGrieve/netbox-ai>.
- CycloneDX specification repository: `bom-1.7.schema.json` at the tags 1.7, 1.7.1 and 1.7.2, `bom-1.6.schema.json` at the tag 1.6.2 (the definitions used here) and `spdx.schema.json` at the tag 1.7.2; the list of releases.
- The ECMA-424 page of Ecma International and the CycloneDX overview page.
- SPDX 3.0.1: the published JSON schema; `DatasetPackage` and its properties; the AI and Dataset profile pages; `LicenseExpression`, `customIdToUri`, `ElementCollection` and `SpdxDocument`; the annex on licence expressions.
- Package URL specification, clause 5 (published as ECMA-427), and the type definitions `huggingface` and `mlflow`.
- SPDX License List 3.29.0, `exceptions.json`.
- NetBox 4.7.6 code: `netbox/models/deletion.py`, `core/signals.py`, `requirements.txt` (`jsonschema` is part of NetBox).
