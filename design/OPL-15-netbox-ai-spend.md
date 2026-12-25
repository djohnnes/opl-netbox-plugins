# OPL-15. AI spend allocation (`netbox-ai-spend`)

- Package: `netbox-ai-spend`
- Status: Proposal; nothing is built
- NetBox: 4.7.6

## Problem

An AI provider's bill says which principal or credential spent how much on which model. It does not say which tenant, team or person owns that principal, and a credential that belongs to a gateway or a shared assistant spends for people who never appear in the bill. NetBox holds the ownership: tenants, contacts and hosts.

The plugin keeps a map from provider identifiers to owners, applies it to billing files in the FinOps Foundation's open format, and reports the spend per tenant. It does not store billing rows and does not replace a FinOps platform.

## Standards

**FOCUS** (FinOps Open Cost and Usage Specification) version 1.5 is the FinOps Foundation's open format for cloud, SaaS and AI billing data. It was ratified on 3 December 2026 and is licensed under CC BY 4.0. What the design takes from it:

- **Columns of the Cost and Usage dataset**, by column ID:
  - mandatory, and required by the plugin: `BilledCost`, `EffectiveCost`, `BillingAccountId`, `BillingCurrency`, `ChargeCategory`, `ChargePeriodStart`, `ServiceName`;
  - conditional: `SubAccountId`, `ConsumedQuantity`, `ConsumedUnit` (1.0), `SkuPriceDetails` (1.1), `PrincipalId` and `CredentialId` (1.5);
  - `ServiceProviderName`, mandatory in 1.5 and introduced in 1.3.
- **Principal ID** identifies the principal to which access is granted, such as a user or service account. **Credential ID** identifies the credential presented on the request, such as an API key or a session. Each may be null while the other is set. Both are unique within the service provider, and neither may contain a value that authenticates a request.
- The appendix on requester attribution calls Principal ID the attribution dimension, because credentials rotate, and Credential ID the audit dimension. It states that neither identifies the party that benefits from a charge.
- **SKU Price Details** is a JSON object. Version 1.5 defines six keys for AI models in it: `ModelDeveloper`, `ModelFamily`, `ModelId`, `ModelVersion`, `TokenDirection` ("Input", "Output") and `TokenCacheAction` ("Uncached", "Read", "Write", "Other"). A key that does not apply is left out. `ModelId` is not guaranteed to match across service providers.
- **Charge Category** is "Usage", "Purchase", "Tax", "Credit" or "Adjustment". Costs of every category may be negative.
- **Effective Cost** spreads prepaid purchases over the usage they cover and is commonly used for cost allocation. **Billed Cost** is the invoiced amount and is commonly used for invoice reconciliation.
- **Date/Time Format:** UTC, `YYYY-MM-DDTHH:mm:ssZ`. Charge Period Start is inclusive, Charge Period End exclusive.
- **Numeric Format:** integer, decimal or scientific notation, without thousands separators.
- **String Handling:** the original upper and lower case is kept.
- **Delivery Handling:** a provider either delivers a full snapshot of a period each time (overwrite) or adds files to earlier ones (append). With the second kind only all files together are complete.

**Requester Details** carries names and e-mail addresses. The plugin never reads this column, nor `Tags`.

## Data model

The plugin has seven models. All extend `NetBoxModel`. `SpendSource` also takes `ContactsMixin`, so that finance contacts can be assigned to it. "String" is at most 255 characters and, when optional, empty rather than null. Amounts are decimals with 30 digits, 12 of them after the point.

### Ownership and rules

**SpendSource**: one provider account in one currency.

- `name`: string, required, unique.
- `service_provider_name`, `billing_account_id`: strings, required; the values of `ServiceProviderName` and `BillingAccountId`.
- `sub_account_id`: string, optional; the value of `SubAccountId`. Empty means the whole billing account.
- `billing_currency`: three upper-case letters, required.
- `focus_version`: string of the form `<major>.<minor>`, default `1.5`, at least `1.0`.
- `tenant`: FK to `tenancy.Tenant`, optional, PROTECT; who holds the account. It has no effect on the allocation.
- `keep_unowned_identifiers`: boolean, default true.
- `status`: `active` (default) or `retired`.

**CredentialOwner**: who owns a principal or credential.

- `source`: FK to `SpendSource`, required, CASCADE.
- `principal_id`, `credential_id`: strings; at least one is set.
- `principal_type`, `credential_type`: strings, optional. The form suggests the examples of FOCUS: "User", "Service Account", "API Key", "Session".
- `tenant`: FK to `tenancy.Tenant`, required, PROTECT.
- `contact`: FK to `tenancy.Contact`, optional, SET_NULL.
- `cost_center`: string, optional.
- `agent_reference`: string, optional; free text for a record of the agent, for example in `netbox-agent-registry` (OPL-06). It is not checked.
- `used_by_type`, `used_by_id`, `used_by`: optional generic relation to `dcim.Device`, `virtualization.VirtualMachine`, `virtualization.Cluster` or `ipam.Service`; the host or service that holds the credential, for example an AI gateway.
- `acts_for_others`: boolean, default false; the requester is not the one who benefits.
- `valid_from`: date, required. `valid_to`: date, optional, the last valid day.
- `contains_personal_data`: boolean, default false; set by a person when an identifier is a name or an e-mail address. It serves filtering only.
- `note`: text, optional.

**CostAllocationRule**: how matching spend is split.

- `name`: string, required, unique per source. `source`: FK to `SpendSource`, required, CASCADE.
- `priority`: positive integer, lower runs first; empty for a catch-all rule, required otherwise.
- `status`: `draft` (default), `active` or `retired`.
- `valid_from`: date, required. `valid_to`: date, optional, the last valid day.
- `catch_all`: boolean, default false.
- Match fields, all optional; a row matches when every field that is set matches:
  - `principal_id_match`, `credential_id_match`: strings, compared as `match_kind` says: `exact` (default), `prefix` or `glob`, where `*` stands for any characters and `?` for one;
  - `model_developer`, `model_family`, `model_id`, `model_version`: strings, equal to the key of `SkuPriceDetails`;
  - `token_direction`: `Input` or `Output`; `token_cache_action`: `Uncached`, `Read`, `Write` or `Other`;
  - `service_name`: string, equal to `ServiceName`;
  - `charge_category`: `Usage`, `Purchase`, `Tax`, `Credit` or `Adjustment`.
- `explanation`: text, optional, shown in reports.

Comparisons respect upper and lower case. A row without a value or key does not match a rule that sets it.

**AllocationShare**: one part of a rule's split.

- `rule`: FK to `CostAllocationRule`, required, CASCADE.
- `tenant`: FK to `tenancy.Tenant`, required, PROTECT. `contact`: FK to `tenancy.Contact`, optional, SET_NULL. `cost_center`: string, optional.
- `percent`: decimal with four places, above 0 and at most 100.

### Runs

Rows of these three models are written by the allocation command only. They are read-only in forms and in the API. A run can be deleted, and its rows go with it; a `pre_delete` receiver refuses this while the command holds the lock of that source. Counts and amounts default to 0 and texts to empty.

**AllocationRun**: one application of the rules to the files of one period.

- `source`: FK to `SpendSource`, PROTECT.
- `period_start`, `period_end`: dates; the first day and the day after the last one, both at 00:00 UTC.
- `status`: `running`, `complete`, `failed` or `superseded`. `supersedes`: FK to `AllocationRun`, optional, SET_NULL.
- `started_at`, `finished_at`: date and time, the second optional.
- `input_files`: JSON list, one object per file with `name`, `sha256` and `rows`.
- `focus_version`, `currency`: copied from the source.
- `row_count`: rows of the source, period and currency, the unallocated ones included. `skipped_row_count`: rows of another provider, account or sub-account, or outside the period. `other_currency_row_count`: rows that differ from the source in the currency only.
- `billed_cost_total`, `effective_cost_total`, `unallocated_billed_cost`, `unallocated_effective_cost`: amounts.
- `shadowed_row_count`: rows that a further active rule, other than a catch-all, would also have matched.
- `log`: text.

**AllocationResult**: one row per run and combination of its other text and reference fields.

- `run`: FK to `AllocationRun`, CASCADE.
- `basis`: `rule`, `owner`, `catch_all` or `unallocated`.
- `tenant`: FK to `tenancy.Tenant`, PROTECT, empty exactly for `unallocated`. `contact`: FK to `tenancy.Contact`, optional, SET_NULL. `cost_center`: string.
- `rule`: FK to `CostAllocationRule`, optional, SET_NULL. `rule_name`: string, a copy that survives the rule.
- `service_name`, `charge_category`, `model_developer`, `model_family`, `model_id`, `model_version`, `token_direction`, `token_cache_action`: strings as found in the file, empty when absent.
- `billed_cost`, `effective_cost`: amounts. `consumed_quantity`: amount, optional. `consumed_unit`: string.
- `row_count`: integer, the billing rows behind it. Every share of a split counts them, so it is not summed over tenants.

**UnownedIdentifier**: an identifier whose spend no owner takes.

- `run`: FK to `AllocationRun`, CASCADE.
- `kind`: `principal` or `credential`. `identifier`: string.
- `reason`: `no_owner` or `acts_for_others`. Kind, identifier and reason are unique together per run.
- `billed_cost`, `effective_cost`: amounts. `row_count`: integer.

## Rules enforced on save

Rules 1 to 8 sit in the models' `clean()`, so the UI form, CSV import and the REST API refuse the same input. The refused deletion in rule 7 and the emptied relation in rule 9 are handled by signal receivers, the rest of rule 9 by the foreign keys.

1. **Sources do not overlap.** Among active sources, provider, billing account, sub-account and currency occur once together. A source for the whole billing account and one for a sub-account of it in the same currency are refused side by side, because the same rows would be counted twice. Provider, account, sub-account and currency cannot change while the source has runs.
2. **Periods are in order.** `valid_to` of an owner or a rule is not before `valid_from`.
3. **One owner at a time.** Two owners of one source with the same pair of `principal_id` and `credential_id` have no common valid day.
4. **A rule matches something.** At least one match field is set, or `catch_all` is true and none is. A pattern that consists of wildcards only is refused. `match_kind` has no effect without an identifier to match.
5. **The order is clear.** Two active rules of one source with the same priority have no common valid day, and neither do two active catch-all rules. Rules with different priorities may match the same rows; the first one wins.
6. **Model fields need FOCUS 1.5.** A rule that sets a model or token field needs a source with `focus_version` 1.5 or later, compared as numbers. The version of a source cannot be lowered below 1.5 while it has such a rule. Model names are provider text and are not checked against a list.
7. **Shares add up to 100.** A rule is created as a draft and gets its shares then. It can become active only when it has at least one share and the percentages add up to exactly 100. No two shares of a rule have the same tenant, contact and cost centre; this is checked on save only, so that a contact can still be deleted. A share cannot be moved to another rule. The shares of an active rule cannot be added, changed or deleted; the rule is set back to draft first. The deletion is refused by a `pre_delete` receiver that raises `AbortRequest`; it looks at the status of the share's rule and lets the deletion pass when the rule or its source is being deleted (Django's `origin` argument). The one change an active rule's share can undergo is that its contact is emptied because the contact was deleted; tenant and percentage stay.
8. **No secrets.** An owner's or rule's identifier that matches one of the regular expressions in the plugin setting `refused_identifier_patterns` is refused with the message "enter the provider's identifier of the key, not the key". The message and the log never repeat the value. The list is empty by default, because the formats of keys are vendor values; the operator enters those of the providers in use. The help text of the fields gives the same warning.
9. **Related objects.** When the object in `used_by` is deleted, a `post_delete` receiver empties the relation and the owner stays. A tenant that a source, an owner, a share or a result names cannot be deleted, and neither can a source with runs; these are PROTECT keys, which Django checks before any signal is sent. A deleted contact, or a deleted rule in a result, leaves the field empty; `rule_name` stays. A deleted superseded run leaves `supersedes` of its successor empty.

Editing an owner or a rule does not change past runs. A new run of the period applies the change. To end a rule, set `valid_to`; a rule set to `retired` is ignored by every run, also by a repeated run of an old period.

## Allocation run

The management command `allocate_focus <source> <file> [<file> ...] --start <date> --end <date> --user <name>` reads the files from disk and writes one run. The user is the one to whom the change log attributes the run. The command runs inside NetBox's event tracking with that user, so that event rules see the run; results and identifiers are written in bulk without change-log rows. The source is given by name or id.

**Input.** Each file is a CSV file in UTF-8, plain or compressed with gzip, comma-separated, with a header row of FOCUS column IDs. Further columns are ignored. An empty field is read as null. All files of a period are given in one call: a provider may split an export into several files, and with append delivery the earlier files belong to it.

**Refused before a run is created:**

- the source is not active, or another run of it is in progress (held by a database lock, so a killed command does not block the next one, which marks the abandoned run as `failed`);
- the period is empty or does not lie within one calendar month;
- the period overlaps a complete run of the source without being identical to it;
- a complete run of another source covers some of the same rows: same provider, billing account and currency, an overlapping period, and the same sub-account or an empty one on either side. This happens when a retired source was replaced by others; its run is deleted first;
- the same file, by digest, is given twice.

**Steps for each row:**

1. The row is skipped and counted when its provider, account, sub-account (if the source names one) or `ChargePeriodStart` is not that of the source and period. The provider is not compared when the file has no `ServiceProviderName` column, as before FOCUS 1.3. A remaining row in another currency is counted separately and skipped.
2. The first active, valid rule by priority, catch-all rules aside, that matches takes the row (`rule`).
3. Otherwise the most specific valid owner that matches is looked up: first one with both identifiers, which must both match, then one with only the credential, then one with only the principal. Only this one is considered. It takes the row (`owner`), unless `acts_for_others` is set; then the row goes to step 4, and no less specific owner is asked.
4. Otherwise the active, valid catch-all rule takes it (`catch_all`).
5. Otherwise it is `unallocated`.

Validity is judged on the UTC date of `ChargePeriodStart`. The spend of a gateway is thus never charged to the gateway's own owner unless a rule says so.

**Splitting.** Costs and quantities are added up exactly per group and only then split. The sum of a group is rounded half to even to 12 decimal places, then each part in the same way. The remainder goes to the largest share, and among equal ones to the share created first.

**Unowned identifiers.** A row that reached step 4 or 5 is listed with one of two reasons. When an owner with `acts_for_others` matched, it is listed as `acts_for_others` under that owner's credential, or its principal when it names no credential. Otherwise it is listed as `no_owner` under the row's principal, or its credential when it has no principal, because session identifiers change with every session. A row without an identifier is not listed. With `keep_unowned_identifiers` off nothing is listed. The 10,000 identifiers with the highest effective cost are kept (plugin setting); the log states how many were left out. An identifier that matches a pattern of rule 8 is not stored; the log states how many there were.

**The run fails**, keeps its log and stores no results when:

- one of the seven columns required by the plugin is missing from a file;
- the `ChargePeriodStart` of a row of the source's account is empty or cannot be read;
- a row that step 1 did not skip has an empty or unreadable cost, an empty service name or charge category, an unreadable quantity, a `SkuPriceDetails` that is not a JSON object, or a value of more than 255 characters in a column or key the plugin stores;
- no row belongs to the source and period;
- the results differ from the sum of the rows by more than 0.0001 of the currency unit, for `BilledCost` or for `EffectiveCost`.

For a faulty row the log names the file and line, not the content.

**Completion.** Results, totals and status are written in one transaction. A complete run for the same source and period becomes `superseded`; after a failed run it stays complete. Deleting a complete run does not bring back the one it superseded.

**Shown as warnings on the run:** rows in another currency; rules and owners that could not match because their column is missing from the files; shadowed rows.

The files are streamed, so the memory needed grows with the number of groups and identifiers and not with the number of rows. The command runs outside the web server and has no time limit of its own.

## UI, API and integrations

- **Standard views:** list, detail, add, edit, CSV import, bulk edit and bulk delete for the four ownership and rule models; list, detail and delete for runs; list and detail for the other two. REST and GraphQL for all seven, with filters on source, tenant, contact, period, model family, basis and status.
- **Spend view:** complete runs only, per tenant and month, with the unallocated part on top, and broken down by model family or token direction. `EffectiveCost` is shown by default and `BilledCost` by a switch. Currencies are listed separately and never converted or added.
- **Tabs:** "AI spend" on `tenancy.Tenant` and `tenancy.Contact`; "AI credentials" on `dcim.Device`, `virtualization.VirtualMachine`, `virtualization.Cluster` and `ipam.Service`, listing the owners whose `used_by` is that object.
- **Worklist:** "Who owns this identifier?" lists the unowned identifiers of each source by cost, from its complete run with the latest period. An entry with the reason `no_owner` has a button that opens the form for a new owner with source and identifier filled in; one with `acts_for_others` links to the owners that name it. An entry changes only with a new run.
- **Export:** the results of one run as CSV, from its page or by a REST action. The columns are the source name, period, currency and the fields of `AllocationResult`, with the names of tenant and contact. Runs that are not complete or superseded are refused.
- **Events:** NetBox event rules work on `AllocationRun`, for example to send a webhook when a run completes with an unallocated amount.
- **Rule form:** the model fields suggest the values found in earlier results of the source.

## Design risks

- **Overlap with FinOps tools.** If the organisation already allocates its spend in a FinOps platform, the plugin duplicates it. Its case is ownership that already lives in NetBox. Demand is not confirmed.
- **FOCUS 1.5 is new.** The announcement says that providers adopt versions on their own schedule. The AWS export page read offers FOCUS 1.0 and 1.2. Until an export carries `PrincipalId`, `CredentialId` and the model keys, only rules on service and charge category can match.
- **CSV only.** Parquet files are not read, because that needs a library NetBox does not bring. The export pages of AWS and Microsoft Azure both offer CSV with gzip.
- **Models have different names at each provider.** A rule belongs to one source and therefore to one provider, so no table of aliases is needed. A comparison of one model across providers is not offered.
- **The requester is not the one who benefits.** For a gateway the real consumers are in the gateway's own logs, which the plugin does not read. A rule can only split the amount by fixed percentages.
- **Late corrections.** Providers correct past periods. A period must be run again with its new files; the plugin does not notice by itself.
- **Personal data.** Identifiers can point to persons. Access, purpose and retention are the operator's decision; runs can be deleted, and the list of unowned identifiers can be switched off.
- **Self-hosted models are left out.** This design knows of no representation of self-hosted inference in FOCUS, so there is no public format to follow for their cost.
- **No export in FOCUS form.** FOCUS reserves its `Allocated...` columns for a split that the producer of the billing data has calculated, and the plugin's results are totals, not charges.
- **No existing plugin found.** A GitHub search found no NetBox plugin for this purpose.

## Sources

Read on 21 December 2026:

- FOCUS 1.5, tag `v1.5` of <https://github.com/FinOps-Open-Cost-and-Usage-Spec/FOCUS_Spec>: the definitions of the columns used here and the attribute Unit Format; tag `v1.4` for comparison.
- NetBox 4.7.6 source code.

Read on 25 December 2026:

- FOCUS 1.5, same tag: the columns Principal ID, Credential ID, Requester Details, SKU Price Details, Billed Cost, Effective Cost, Charge Category, Consumed Quantity and Allocated Method ID; the attributes Numeric Format, Null Handling, Date/Time Format, String Handling, Currency Format, Delivery Handling, Correction Handling and Data Generator-Calculated Split Cost Allocation Handling (in part); the feature AI Model Billing (in part); the appendix Requester Attribution; the licence.
- FinOps Foundation, "Introducing FOCUS 1.5": <https://www.finops.org/insights/introducing-focus-1-5/>
- AWS Data Exports, creating a standard export: <https://docs.aws.amazon.com/cur/latest/userguide/dataexports-create-standard.html>
- Microsoft Cost Management, exports tutorial: <https://learn.microsoft.com/en-us/azure/cost-management-billing/costs/tutorial-improved-exports>
