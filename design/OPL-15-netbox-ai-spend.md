# OPL-15. AI spend allocation (`netbox-ai-spend`)

- Package: `netbox-ai-spend`
- Status: Proposal; nothing is built.
- NetBox version: 4.7.6.

## Problem

An AI provider's bill says which principal or credential spent how much on which model. It does not say which tenant, team, agent or person owns that principal, and a credential that belongs to a gateway or shared assistant spends for people who never appear in the bill. NetBox holds the ownership: tenants, contacts, hosts, and (when installed) agents. The plugin keeps a validated map from provider identifiers to owners, applies it to billing data in the FinOps Foundation's open format, and reports spend per tenant. It does not hold billing rows and does not replace a FinOps platform.

## Standards

- **FOCUS** (FinOps Open Cost and Usage Specification), the FinOps Foundation's open format for cloud, SaaS and AI billing data. **Version 1.5.** The GitHub release `v1.5` of the `FOCUS_Spec` repository was published on 3 December 2026 (GitHub releases API, read 21 December 2026). A FinOps Foundation article is reported to say that the version was ratified that day; the article has not been read again (open question Q1). Support in providers' exports is not confirmed (open question Q2).
- **Column definitions read word for word** from the `v1.5` tag of the repository (`specification/datasets/cost_and_usage/columns/*.md`, 21 December 2026). Column IDs (the dataset header names) and the version that introduced each:
  - New in 1.5: `PrincipalId` (Principal ID), `CredentialId` (Credential ID), `RequesterDetails` (Requester Details), `AllocatedServiceName` (Allocated Service Name).
  - Used from earlier versions: `BilledCost`, `EffectiveCost`, `BillingAccountId`, `SubAccountId`, `BillingCurrency`, `ChargeCategory`, `ChargePeriodStart`, `ChargePeriodEnd`, `ServiceName`, `ResourceId` (all 0.5); `ConsumedQuantity`, `ConsumedUnit` (1.0); `Tags` (1.0-preview); `SkuPriceDetails` (1.1); `AllocatedMethodId`, `AllocatedResourceId`, `AllocatedTags`, `ServiceProviderName` (1.3).
- **What the definitions say, as used here:**
  - **Principal ID** identifies the principal "to which access to a resource or service is granted" (a user or service account). **Credential ID** identifies the credential presented on the request that produced a charge (an API key or a session). Both are strings, null when the charge has no such principal or credential or it has no published identifier, unique within the service provider, and both "MUST NOT contain a value that authenticates a request (e.g., an API key string, an access token, a password)".
  - **Requester Details** is a JSON array of `{key, value}` entries; FOCUS defines the keys `Principal` and `Credential`, and the value properties `Type` (examples "User", "Service Account", "API Key", "Session"), `Name` and `Email`. It must not be null when Principal ID or Credential ID is set. It therefore carries names and e-mail addresses.
  - **SKU Price Details** is a JSON object column. FOCUS 1.5 defines six AI keys inside it (not separate columns; none appears in the 1.4 definition, read on the `v1.4` tag for comparison): `ModelDeveloper`, `ModelFamily`, `ModelId` ("may be namespaced by the service provider and is not guaranteed to match across service providers"), `ModelVersion`, `TokenDirection` with allowed values **"Input", "Output"**, and `TokenCacheAction` with allowed values **"Uncached", "Read", "Write", "Other"**. Each token key is omitted, not null, where it does not apply (for example, a SKU that meters input and output together carries no `TokenDirection`).
  - **Consumed Quantity** must not include tokens counted on a different row whose `TokenCacheAction` is "Read" or "Write" when the row itself carries neither value, so a cached token is counted once.
  - **Charge Category** allowed values: "Usage", "Purchase", "Tax", "Credit", "Adjustment".
  - **Charge Period Start** is the inclusive start bound and **Charge Period End** the exclusive end bound of a charge period.
  - **Unit Format** lists count-based units including `Tokens`, `Characters`, `Images`, `Messages` and `Pages`.
  - **Allocated Service Name** names the consuming service on allocated charges and must be null when `AllocatedMethodId` is null.
- **Not found:** any FOCUS representation for self-hosted inference. It was not found in the files read, and the search was not exhaustive (open question Q3).

## Data model

All models extend `NetBoxModel` (change logging, journal, tags, custom fields). In the NetBox 4.7.6 code (read on 21 December 2026): `tenancy.Tenant`, `tenancy.Contact`, `tenancy.ContactAssignment`, `dcim.Device`, `virtualization.VirtualMachine`, `virtualization.Cluster`, `ipam.Service` (parent through `parent_object_type` + `parent_object_id`) and `users.Token` exist. `NetBoxModel` does not include `ContactsMixin` in 4.7.6; `SpendSource` mixes it in so finance and FinOps contacts attach through `tenancy.ContactAssignment` with roles. No plugin field is called `owner`, because NetBox's `PrimaryModel` uses that name. Generic relations use `ContentType` plus an object id, limited by `limit_choices_to`. The agent registry link is optional (`netbox-agent-registry`, OPL-06).

**SpendSource**: one provider account or billing export that the plugin allocates.

- `name` (unique), `service_provider_name` (text; matches `ServiceProviderName`), `billing_account_id` (text; matches `BillingAccountId`), `sub_account_id` (text, optional; matches `SubAccountId`), `billing_currency` (three upper-case letters; matches `BillingCurrency`), `focus_version` (text of the form `<major>.<minor>`, default `1.5`), `owner_tenant` (FK `tenancy.Tenant`, PROTECT), `unallocated_policy` (choice `report_as_unallocated`, `assign_to_default_tenant`), `default_tenant` (FK `tenancy.Tenant`, nullable, PROTECT), `store_requester_details` (boolean, default false), `status` (choice `active`, `retired`).

**CredentialOwner**: who owns a principal or credential.

- `source` (FK `SpendSource`, CASCADE), `principal_id` (text, optional; matches `PrincipalId`), `credential_id` (text, optional; matches `CredentialId`), `principal_type` and `credential_type` (text, optional; free strings as in the `Type` property of Requester Details, with the FOCUS examples "User", "Service Account", "API Key", "Session" offered as suggestions, not as a fixed list), `tenant` (FK `tenancy.Tenant`, PROTECT), `contact` (FK `tenancy.Contact`, nullable, SET_NULL), `cost_center` (text, optional), `agent` (generic relation to the agent registry's agent model when installed, nullable), `netbox_token` (FK `users.Token`, nullable, SET_NULL; see risk 8), `used_by` (generic relation to `dcim.Device`, `virtualization.VirtualMachine`, `virtualization.Cluster` or `ipam.Service`, nullable: the host or service that holds the credential, for example an AI gateway), `acts_for_others` (boolean: the requester is not the beneficiary), `valid_from` (date), `valid_to` (nullable date), `contains_personal_data` (boolean), `note`.

**CostAllocationRule**: how matching spend is split.

- `name`, `source` (FK, CASCADE), `priority` (positive integer; lower runs first), `status` (choice `draft`, `active`, `retired`), `valid_from` (date), `valid_to` (nullable date).
- Match fields, all optional but at least one required unless `catch_all` is set:
  - `principal_id_match`, `credential_id_match` (text) with `match_kind` (choice `exact`, `prefix`, `glob`; no regular expressions);
  - `model_developer`, `model_family`, `model_id`, `model_version` (exact text, compared with the keys of the same name in `SkuPriceDetails`);
  - `token_direction` (choice blank, `Input`, `Output`), `token_cache_action` (choice blank, `Uncached`, `Read`, `Write`, `Other`); a row without the key does not match a rule that sets it;
  - `service_name` (exact text; `ServiceName`), `charge_category` (choice blank, `Usage`, `Purchase`, `Tax`, `Credit`, `Adjustment`).
- `catch_all` (boolean), `explanation` (text shown in reports).

**AllocationShare**: the split of a rule (child rows).

- `rule` (FK, CASCADE), `tenant` (FK `tenancy.Tenant`, PROTECT), `contact` (FK `tenancy.Contact`, nullable), `cost_center` (text, optional), `percent` (decimal, greater than 0 and at most 100, four decimal places).

**AllocationRun**: one application of the active rules to one billing file.

- `source` (FK, PROTECT), `period_start`, `period_end` (datetimes; rows are in the run when `ChargePeriodStart` ≥ `period_start` and `ChargePeriodStart` < `period_end`, following FOCUS's inclusive start and exclusive end), `input_name`, `input_sha256`, `input_row_count`, `input_focus_version`, `status` (choice `running`, `complete`, `failed`, `superseded`), `supersedes` (FK to itself, nullable), `started_at`, `finished_at`, totals `billed_cost_total`, `effective_cost_total`, `allocated_effective_cost`, `unallocated_effective_cost` (decimals in `source.billing_currency`), `shadowed_row_count`, `unmatched_principal_count`, `log` (text).

**AllocationResult**: aggregated output, one row per run, tenant and grouping.

- `run` (FK, CASCADE), `tenant` (FK, nullable for unallocated), `cost_center`, `rule` (FK `CostAllocationRule`, nullable, SET_NULL), `model_developer`, `model_family`, `model_id` (text copied from `SkuPriceDetails`; blank when absent), `token_direction`, `token_cache_action` (text as found), `charge_category`, `billed_cost`, `effective_cost`, `consumed_quantity` (decimal), `consumed_unit` (text; `ConsumedUnit`), `row_count`.
- **Row-level billing data is never stored.** The run reads a file, aggregates, and keeps totals and the file's name and digest.

**SelfHostedInferenceCost** (later version): cost of running models on the organisation's own hardware, kept apart from FOCUS columns.

- `source` (FK), `host` (generic relation to `dcim.Device`, `virtualization.VirtualMachine`, `virtualization.Cluster`), `period_start`, `period_end`, `amount` (decimal), `currency` (three letters), `method` (text, for example "GPU hours × internal rate"), `tenant` (FK).
- Output is labelled "not FOCUS: no FOCUS representation for self-hosted inference was found".

## Rules enforced on save

Validation sits in each model's `clean()`, so the UI, REST API and CSV import reject the same input. Rules about a run (12 and 13) are enforced by the run code and by making run and result rows read-only in forms, CSV import and the REST API.

1. **Shares add up to 100.** Every `active` rule, `catch_all` included, has at least one `AllocationShare`, and the `percent` values of its shares sum to exactly 100.0000 (decimal arithmetic). A share saved or deleted that would break an active rule's sum is refused; a `draft` rule may be incomplete and cannot become `active` until the sum is 100.
2. **Rules have a start and a sane period.** `valid_from` is required; `valid_to`, when set, is not before `valid_from`.
3. **A rule matches something.** At least one match field is set, or `catch_all` is true. A `catch_all` rule has no match fields and a higher `priority` number than every other active rule of its source. At most one active `catch_all` per source over overlapping validity.
4. **Patterns are limited.** `match_kind = glob` allows `*` and `?` only; a pattern of only wildcards is refused (use `catch_all`); a pattern is at most 255 characters.
5. **No ambiguous order.** Two active rules of one source with the same `priority` and overlapping validity are refused. Rules with different priorities may overlap in what they match: the first by priority wins, and the run counts each row that a later rule would also have matched in `shadowed_row_count` (a count, not an error).
6. **Model filters need a version that has them.** A rule that sets any `model_*`, `token_direction` or `token_cache_action` field requires `source.focus_version` of 1.5 or later (compared as numbers), because those `SkuPriceDetails` keys are new in 1.5. `model_id` is provider-defined text and is not validated against any list.
7. **A credential has an owner.** `CredentialOwner` has `principal_id` or `credential_id` (or both) and a `tenant`; `valid_to`, when set, is not before `valid_from`; no two owners of one source with the same (`principal_id`, `credential_id`) have overlapping validity.
8. **Acting for others is declared.** A `CredentialOwner` with `acts_for_others = true` is accepted only when an active rule of its source matches its identifier with `match_kind = exact`, or the source has `unallocated_policy = report_as_unallocated`, so the spend of a gateway is never silently charged to the gateway's own owner.
9. **Agent and contact agree.** With the agent registry installed and `agent` set, `contact` is the agent's `responsible_contact` (OPL-06), or `note` is not empty. A mismatch without a note is refused.
10. **No secret is stored.** `netbox_token` stores the NetBox token's id only; the plugin never reads, shows or exports a NetBox token key or a provider key. FOCUS already forbids authenticating values in Principal ID and Credential ID; as a second line, a `principal_id` or `credential_id` that matches the plugin's own list of secret-looking patterns (for example a long random string beginning with a known key prefix) is refused with the message "enter the provider's identifier of the key, not the key". The pattern list is the plugin's own heuristic, not taken from FOCUS (open question Q4).
11. **Personal data is marked and dropped by default.** A person flags `contains_personal_data` when a `principal_id` is a name, an e-mail address or a session identifier. With `store_requester_details = false` (the default) the run never reads `RequesterDetails` or `Tags` beyond the keys a rule names, and stores neither.
12. **A run adds up.** A run becomes `complete` only when `allocated_effective_cost + unallocated_effective_cost` equals the sum of `EffectiveCost` over the rows in its period, with a difference of at most 0.0001 of the currency unit. A row whose `BillingCurrency` is not `source.billing_currency` makes the run `failed`, with the count in `log`. A run whose result rows do not add up is saved as `failed`.
13. **Runs are not edited.** `AllocationResult` rows and the totals of a `complete` run are read-only; a re-run creates a new run and sets the old one to `superseded` through `supersedes`.
14. **Self-hosted costs are labelled.** A `SelfHostedInferenceCost` appears in exports only in its own file, never inside FOCUS-shaped columns.

## UI, API and integrations

- **Spend views:** per tenant and month, per `ModelFamily` and per `TokenDirection`, with the unallocated share on top.
- **Tabs:** a "Spend" tab on `tenancy.Tenant` and `tenancy.Contact`; a "Credentials" tab on `dcim.Device`, `virtualization.VirtualMachine` and `ipam.Service` for gateways.
- **Allocation runs:** a management command `allocate_focus <source> <file>` reads a FOCUS CSV export, streams it, and writes an `AllocationRun`. A REST upload is not included: files are large and belong in a NetBox background job (a later option). Parquet reading is a later option (it needs a library; whether providers' FOCUS exports use Parquet is open, open question Q5).
- **Export:** an allocation file with the plugin's own result columns, and later an optional FOCUS-shaped file that fills `AllocatedResourceId`, `AllocatedMethodId` and `AllocatedTags` only where the input file already has those columns. It is called "FOCUS-shaped", never FOCUS-conformant: no conformance check was run.
- **API and GraphQL:** every model, nested brief objects, filters on tenant, source, period, model family and status; run totals read-only.
- **Worklist (later):** "who owns this credential?" lists Principal ID and Credential ID values that appeared in runs and match no owner.
- **Agent registry link (later):** with the plugin installed, the agent page shows its credentials and spend.
- **Webhooks (later):** NetBox event rules on `AllocationRun` can notify the owner when `unmatched_principal_count` is above zero.

## First version and later

**First version:** `SpendSource`, `CredentialOwner`, `CostAllocationRule`, `AllocationShare`, `AllocationRun`, `AllocationResult`; rules 1 to 7 and 10 to 13; the CSV allocation command; the tenant spend view.

**Later:** agent registry link and rule 9, rule 8, `SelfHostedInferenceCost` and rule 14, the FOCUS-shaped export, Parquet, the worklist, webhooks.

## Design risks

1. **Overlap with FinOps tools (high).** If the organisation already allocates spend in a FinOps platform, the plugin duplicates it. Its case is strongest where the credential-to-owner mapping already lives in NetBox (agents, tenants, hosts). Build only after a FinOps user confirms the join is wanted (open question Q6).
2. **FOCUS 1.5 is new.** It was published on 3 December 2026. Providers' exports may not yet carry `PrincipalId`, `CredentialId` or the 1.5 `SkuPriceDetails` keys (open question Q2); all three are conditional columns or optional keys. The plugin runs on earlier files by leaving rules that need them unmatched and says so in the run log.
3. **Provider strings.** `ModelId`, `ModelFamily`, `ServiceName` and `Type` values in Requester Details are provider text. Rules match the literal strings in the file; the rule form offers the distinct values found in recent runs.
4. **Model identifiers differ across providers.** FOCUS says `ModelId` is not guaranteed to match across service providers; one rule per provider or an alias table is needed. An alias table is not specified here (open question Q7).
5. **Requester is not beneficiary.** For shared assistants and gateways, a credential's owner is not the party that benefits. Rule 8 forces an explicit decision; finding the real consumers needs gateway logs the plugin does not hold.
6. **Rounding of splits.** Percent shares can create fractions of a minor unit. Rule 12 accepts a difference of 0.0001 of the unit; whether the remainder goes to the largest share is not decided (open question Q8).
7. **Personal data.** Requester Details carries `Name` and `Email` by definition, and Tags and Principal IDs can be personal. Retention, access and purpose limits are for the data-protection officer; the plugin's default stores none of Requester Details.
8. **Secrets.** A provider key must never be stored. The heuristic in rule 10 can miss secrets and refuse legitimate identifiers; test it on real provider identifier formats before release (open question Q4), and drop the `users.Token` link if no use case needs it.
9. **Self-hosted inference.** No FOCUS representation was found (open question Q3); the later-version model records it outside FOCUS.
10. **Currency and charge types.** Credits, refunds and amortised charges (Charge Category "Credit" and "Adjustment", `EffectiveCost` versus `BilledCost`) complicate sums; rule 12 checks against `EffectiveCost`, and whether that is the right base for chargeback is a FinOps-policy decision (open question Q9). A source with several billing currencies needs one `SpendSource` per currency.
11. **Volume and time.** A month of provider usage can be large. The command streams the file; a time limit per run and a memory bound have not been measured (open question Q10).

### Where this data already lives

- **The bill itself** is produced by the provider or SaaS vendor. FOCUS exists so FinOps platforms and data warehouses can read it in one shape; whether each major provider exports FOCUS 1.5 is open (open question Q2).
- **Allocation by tag, account or credential** is a standard feature of cloud billing consoles and FinOps platforms; no product has been compared (open question Q11). FOCUS's own `AllocatedMethodId`, `AllocatedResourceId`, `AllocatedTags` (1.3) and `AllocatedServiceName` (1.5) carry allocation results produced by the data generator. The plugin's only difference is authoritative ownership: tenant, site, host and agent from NetBox.
- **Row-level cost** (millions of rows) belongs in the FinOps tool or a data warehouse, which is why the plugin stores aggregates only.
- **GitHub search (api.github.com/search/repositories, unauthenticated, 21 December 2026):** "netbox focus finops" and "netbox cost allocation" returned 0 repositories; "netbox finops" returned 1, an article-style repository about a NetBox Labs funding round, not a plugin; "netbox chargeback" returned 1, an IT governance platform that is not a NetBox plugin by its description. Only names and descriptions were read. No existing NetBox plugin for FinOps or FOCUS cost allocation was found.

## Sources

- <https://github.com/FinOps-Open-Cost-and-Usage-Spec/FOCUS_Spec>, tag `v1.5`: `specification/datasets/cost_and_usage/columns/` (principalid, credentialid, requesterdetails, skupricedetails, chargecategory, chargeperiodstart, chargeperiodend, consumedquantity, consumedunit, allocatedservicename, allocatedmethodid, allocatedresourceid, allocatedtags, billedcost, effectivecost, billingaccountid, subaccountid, billingcurrency, servicename, serviceprovidername, resourceid, tags) and `specification/attributes/unit_format.md`, read 21 December 2026; tag `v1.4` `skupricedetails.md` for comparison
- <https://api.github.com/repos/FinOps-Open-Cost-and-Usage-Spec/FOCUS_Spec/releases> (v1.5 published 2026-12-03)
- <https://www.finops.org/insights/introducing-focus-1-5/> (not read again)
- NetBox 4.7.6 code, model lookup (21 December 2026)
- <https://api.github.com/search/repositories> (queries listed above)

## Open questions

Q1. Was FOCUS 1.5 ratified on 3 December 2026, as the FinOps Foundation article is reported to say? The GitHub release `v1.5` of that date was read, but the article has not been read again. Reading the article would settle the wording used in the documentation.

Q2. Do any providers' billing exports already carry FOCUS 1.5, in particular `PrincipalId`, `CredentialId` and the 1.5 `SkuPriceDetails` keys? Not confirmed. Sample exports from the providers in scope would settle which rules can match and whether the plugin works on earlier files only.

Q3. Does a FOCUS representation for self-hosted inference exist? None was found in the files read, and the search was not exhaustive. A search of the FOCUS repository and the Foundation's working groups would settle whether `SelfHostedInferenceCost` stays outside FOCUS.

Q4. Which patterns should the secret-looking identifier check of rule 10 use, and does it refuse legitimate identifiers? The list is the plugin's own heuristic. Testing it on real identifier formats of the providers in scope would settle the list, and whether the `users.Token` link stays.

Q5. Do providers' FOCUS exports use Parquet files? Not confirmed. Sample exports would settle whether Parquet reading, a later option that needs a library, is worth building.

Q6. Does a FinOps user want the join between provider identifiers and NetBox ownership? Overlap with FinOps platforms is high. Confirmation from at least one FinOps user would settle whether the plugin is built.

Q7. Is an alias table for model identifiers needed, so one rule can match the same model under several providers' `ModelId` strings? It is not specified. Examples from real exports would settle it.

Q8. Where does the remainder of a split go when percent shares leave a fraction of a minor currency unit, for example to the largest share? It is not decided. A FinOps user's preference would settle it, and decides the rounding step in rule 12.

Q9. Is `EffectiveCost` the right base for chargeback, given credits, refunds and amortised charges, or is `BilledCost` needed? This is a FinOps-policy decision. A FinOps user's answer would settle the base used by rule 12.

Q10. What time limit per run and memory bound does the allocation command need for a month of provider usage? They have not been measured. A run on a realistic export would settle them.

Q11. Which FinOps platforms and cloud billing consoles already allocate spend by tag, account or credential, and how closely do they cover this plugin's join? No product has been compared. A comparison of at least two products would settle the overlap risk.
