# OPL-07. Agent action ledger (`netbox-agent-ledger`)

- Package: `netbox-agent-ledger`
- Status: Proposal; nothing is built
- NetBox: 4.7.6
- Requires OPL-06 (`netbox-agent-registry`). It cannot run without it.

## Problem

NetBox's change log (`core.ObjectChange`) records who changed what: the user, the time, the request id, the object and its data before and after. When an AI agent makes the change, the log shows only the service user. It does not show which agent run it belonged to, which model was used, which human the agent acted for, which ticket or plan, or which trace in the agent's own telemetry. The plugin joins each agent run to the change-log rows it caused, so an auditor can answer "which agent changed this prefix, for whom, and was it allowed to". It also lists every change-log row under an agent's user that no recorded request explains. A change for which NetBox writes no change-log row is not shown (see "What the ledger does not show").

**Related products.** NetBox Labs' Changes covers approval and diff review of proposed changes, `netbox-branching` isolates changes in a branch, and the Platform MCP Server can let agents work in a branch. The ledger does not repeat them: it records approvals but does not enforce them. The NetBox Labs documents read for this design do not mention an agent identity in the change log; the Copilot guide says that changes are logged under the user's name.

## Standards

The plugin stores identifiers from these sources and does not implement them.

- **IETF `draft-ietf-wimse-aims-01`** (AI Identity Management System, intended status Informational, 2 Nov 2026, expires 6 May 2027; a draft that may change). §11 asks for durable, tamper-evident audit logs, kept as the deployment's security policy demands. Its minimum fields are the agent identifier; the delegated subject, when present; the resource or tool; the action requested and the authorization decision; a timestamp and a correlation identifier; the posture or risk state that influenced the decision; and remediation or revocation events with their cause. §10.3 carries the delegating subject in the `sub` claim.
- **MCP (Model Context Protocol), revision 2026-07-28.** Clients should log tool usage for audit ("Security Considerations"). The specification passes trace context in the `_meta` keys of MCP messages; the pages read here do not require a server to pass it on in a later call to NetBox.
- **W3C Trace Context**, Recommendation of 23 Nov 2021. The `traceparent` header is version (2 hex characters, `ff` forbidden), trace-id (32, not all zeros), parent-id (16, not all zeros) and flags (2), in lower case and separated by dashes. An invalid header is ignored. For a version above `00` the first four fields are read in the same positions (§4.3).
- **OpenTelemetry GenAI semantic conventions**: `gen_ai.conversation.id`, `gen_ai.request.model`, `gen_ai.tool.name`, `gen_ai.tool.call.id` and `gen_ai.tool.call.arguments_ref`. All have stability `development` and can be renamed.
- **OWASP Top 10 for Agentic Applications**, published 9 Dec 2025: ASI02 Tool Misuse, ASI03 Identity & Privilege Abuse, ASI08 Cascading Failures, ASI10 Rogue Agents. Used as labels on findings.
- **Regulation (EU) 2024/1689 (AI Act), Article 26(6)**: deployers of high-risk AI systems keep the logs that the system generates automatically, as far as they control them, for a period that suits its purpose and for at least six months, unless other Union or national law provides otherwise. Whether this applies to an agent or to this ledger is the operator's decision. The plugin sets no period of its own.

## Data model

The plugin has five models. `AgentRun`, `ApprovalRecord` and `LedgerFinding` extend `NetBoxModel`. `AgentAction` and `AgentActionChange` are plain Django models with NetBox's restricted queryset, as `core.ObjectChange` itself is: they have no change log, tags, custom fields or journal, because their rows never change. "Optional" text fields are blank by default, other optional fields are null. `Agent` is the model of the agent authority registry.

**AgentRun**: one task an agent carries out. A client creates it by REST or a person in the UI; the plugin never opens a run itself.

- `agent`: FK to `Agent`, `PROTECT`, required.
- `principal`: FK to `users.User`, `PROTECT`, required: the human the agent acts for. For a scheduled task this is the person who answers for the schedule. The value is what the creator of the run states.
- `status`: `open` or `closed`. Default `open`.
- `started`: date and time, default now. `ended`: date and time, optional.
- `outcome`: `succeeded`, `partial`, `failed`, `aborted` or `refused`; blank while the run is open.
- `ticket_reference`: optional text, 200, a change or ticket id.
- `trace_id`: optional text, 32, indexed: the W3C trace-id of the agent's trace.
- `conversation_id`: optional text, 255: `gen_ai.conversation.id`, when the runtime has a real one.
- `model_name`, `model_version`: optional text, 100 each, as the run reports them.
- `plan_hash`: optional text, 64: SHA-256 of the plan or prompt. The text itself is never stored.
- `stated_reason`: optional text, at most 2000 characters: the reason the agent gave.
- `chain_index`: positive integer; `previous_hash` and `chain_hash`: text, 64; `hash_version`: small integer. All are set by the plugin when the run is closed (rule 10) and are not editable; while the run is open they are null or blank. `chain_index` is unique per agent.
- Unique: `agent` and `trace_id` among open runs with a trace id. One trace may hold several runs, but only one at a time.

**AgentAction** (append-only): one write request of an agent. Only the plugin creates it.

- `agent`: FK to `Agent`, `PROTECT`, required. `run`: FK to `AgentRun`, `PROTECT`, optional: empty when no run was found.
- `request_id`: UUID, required, unique: NetBox's request id, which every `ObjectChange` row of the request carries.
- `occurred`: date and time, required.
- `http_method`: text, 10. `path`: text, 255, without the query string. `http_status`: integer. All required.
- `attribution`: `trace_match`, `single_open_run` or `none`, required.
- `decision`, required; the first that applies:
  - `refused_by_scope`: the registry refused a write in this request, whatever the status.
  - `deferred`: status 202, with which NetBox accepts a bulk call for the background, or a request that started a script (`job_started` in the registry's request data), which NetBox answers with 200. The work runs later. Whether it was refused then is in NetBox's job, not in the ledger, and NetBox deletes old jobs.
  - `allowed`: any other status below 400. Nothing refused the request; it need not have changed anything.
  - `refused_by_permission`: status 403.
  - `rejected`: any other status from 400 to 499.
  - `error`: status 500 or higher.
- `action_class`: `reversible`, `hard_to_reverse`, `destructive` or `unclassified`, required: the class the registry reports for the request, copied so that later edits of the scope do not alter it. It is `unclassified` when no rule applied and for a deferred call.
- `resource`: text, 255, required: `app_label.model` of the view's model, or the path when the view has none.
- `branch`: optional text, 8: the schema id of the `netbox-branching` branch in which the request ran. Such a change is not in the main data until the branch is merged.
- `tool_name` (128), `tool_call_id` (255), `delegated_subject` (255), `correlation_id` (255), `posture` (255): optional text, and `tool_arguments_ref`: optional URL. They come from request headers (see "Request headers").

**AgentActionChange** (append-only): what an audit needs from one change-log row. Only the plugin creates it.

- `action`: FK to `AgentAction`, `PROTECT`, required.
- `object_change_id`: positive big integer, required, unique: the id of the `core.ObjectChange` row. It is a plain number, because NetBox deletes change-log rows after `CHANGELOG_RETENTION` days (default 90) and the ledger outlives them. `netbox-branching` lets branches share the id sequence of the main change log, so the number is unique with branches too.
- `time`: date and time, required. `change_action`: `create`, `update` or `delete`, required.
- `changed_object_type`: FK to `contenttypes.ContentType`, `PROTECT`, required. `changed_object_id`: positive big integer, required. `object_repr`: text, 200.
- `prechange_digest`, `postchange_digest`: text, 64, blank when the row has no such data: SHA-256 of the canonical JSON of `prechange_data` and `postchange_data`. A copy of the data kept elsewhere can later be checked against them.
- `late`: boolean, default false: true when the row was added after its run was closed. Such a row is not covered by the hash.

**ApprovalRecord** (append-only): an approval or rejection given by a person, in NetBox or elsewhere.

- `run`: FK to `AgentRun`, `PROTECT`, required. `action`: FK to `AgentAction`, `PROTECT`, optional.
- `decision`: `approved` or `rejected`, required.
- `approver`: FK to `users.User`, `PROTECT`, required. `recorded_by`: FK to `users.User`, `PROTECT`, set by the form and the API to the user who saves the record, not editable.
- `decided`: date and time, default now.
- `policy`: optional text, 200, the name of the approval policy. `comment`: optional text.
- `branch_reference`: optional text, 8: the `schema_id` of a `netbox-branching` branch. It is text, not a foreign key, because that plugin is optional and a branch can be deleted.

A grant of the registry (`ApprovalGrant`) needs no record here. A used grant holds the request id, so the ledger shows it, with its approver, beside the action of the same `request_id`.

**LedgerFinding**: something to look at. Only the plugin creates it; a person closes it.

- `kind`, required; it decides which reference is set:

  | Kind | Meaning | Reference |
  | --- | --- | --- |
  | `token_without_run` | a write request for which no run was found | `action` |
  | `closed_run_activity` | activity that belongs to a closed run | `action`, `run` |
  | `agent_not_active` | a write request of an agent that is not active | `action` |
  | `refused_with_changes` | a request that was not allowed but left changes | `action` |
  | `unattributed_change` | a change under an agent's user without a recorded request | `object_change_id` |
  | `run_limit_exceeded` | a run above its limit (rule 9) | `run` |
  | `chain_broken` | a closed run that no longer matches its hash (rule 10) | `run` |

- `agent`: FK to `Agent`, `PROTECT`, required. `run`: FK to `AgentRun`, `PROTECT`, optional. `action`: FK to `AgentAction`, `PROTECT`, optional. `object_change_id`: positive big integer, optional.
- `detected`: date and time, set by the plugin.
- `status`: `open`, `acknowledged` or `resolved`. Default `open`. `resolution_note`: optional text.
- `owasp_label`: optional, `ASI02`, `ASI03`, `ASI08` or `ASI10`; chosen by a person.
- Unique: `kind` with `action` when an action is set; `kind` with `object_change_id` when that is set; `kind` with `run` when only a run is set. The same fact is therefore reported once, also after it was resolved.

## Rules enforced on save

Rules 1 to 8 sit in the models' `clean()`, so the UI form and the REST API refuse the same input. Rule 2 also sits in `save()`, `delete()` and a `pre_delete` receiver that raises `AbortRequest`. Rules 9 and 10 are carried out by the plugin. The values that the plugin fills (`ended`, `recorded_by`, the hash fields) are set in `save()`, and `clean()` applies the same step first.

**Runs**

1. A run is created `open`, for an agent that is `active` and has the credential mode `dedicated_token`; the requests of other agents cannot be recognised. The `principal` is not the user of any agent. When the request comes from an agent's user, `agent` is that agent, for a new run and for an edit. A run that is open when its agent is suspended or retired stays open and can be closed by a person.
2. **Append-only.** `AgentAction`, `AgentActionChange` and `ApprovalRecord` rows cannot be changed or deleted. A closed run cannot be changed, reopened or deleted; that includes its tags and custom fields, which are saved with the object. Journal entries can still be added to it, and a tag or custom field that is deleted in NetBox also disappears from it; neither is part of the hash. An open run without actions, approvals and findings can be deleted. A wrong approval record is corrected by a second one whose comment says so. The only exception is the retention job.
3. `agent`, `principal` and `started` cannot change after creation, and a `trace_id` cannot change once it is set. `started` is not in the future.
4. `trace_id` is 32 lower-case hex characters and not all zeros. `plan_hash` is 64 lower-case hex characters.
5. Closing a run requires an `outcome`. An empty `ended` is set to the present time. `ended` is not in the future, not before `started` and not before the last action of the run. An open run has neither `ended` nor `outcome`.

**Approvals and findings**

6. The `approver` of a record is not the user of any agent and, while the setting `approval_separation_of_duties` is on, not the run's `principal`. An `action`, when given, belongs to the run. `decided` is not in the future. The run may be open or closed.
7. In a finding only `status`, `resolution_note`, `owasp_label` and the tags and custom fields can be edited. `resolved` requires a note. A finding cannot be deleted.
8. An agent's user cannot create an approval record or edit a finding.

**Carried out by the plugin**

9. **Run limit.** The changed objects of a run are counted, each object once. When the count is above the largest `max_objects_per_run` of the agent's scopes that are active and current at that moment, the run gets a `run_limit_exceeded` finding. A scope without a value means no limit, and so does the lack of any current scope. The check runs whenever change rows are added. Nothing is refused, because the changes have already happened.
10. **Chain hash.** A run is closed in one transaction. The plugin locks the agent's row, so that two runs of one agent are closed one after the other, and then the run's row, which the recording and the collection job lock too, so that nothing is added while the hash is computed. It first collects the change-log rows that already exist for the request ids of the run's actions. It sets `hash_version` to 1, `chain_index` to one more than the agent's highest, `previous_hash` to the `chain_hash` of the run with the highest index, or blank for the first, and `chain_hash` to the SHA-256 of the canonical JSON of the object described below. A daily job recomputes all hashes.

Text from an agent (`stated_reason`, `ticket_reference` and all header values) is untrusted. It is stored as given, always shown escaped, and never rendered as Markdown or HTML.

### The hashed object

Canonical JSON means UTF-8, keys in alphabetical order, no white space between tokens, times in UTC with six decimals and a final `Z`, nulls written out, non-ASCII characters not escaped, and numbers as Python's `json` module writes them. For hash version 1 the object has three keys, and "every field" means the fields listed in this document; a field added later needs a new version:

- `run`: every field of the run except `chain_hash`, tags, custom fields, `created` and `last_updated`.
- `actions`: every field of the run's actions, in order of id.
- `changes`: every field of their change rows with `late` false, in order of `object_change_id`.

A foreign key is written as the id of its target, a content type as `app_label.model`. The daily job reports every run whose own hash is wrong, whose `previous_hash` differs from the `chain_hash` of the run before it, or before which an index is missing after an earlier run that exists; each run is reported once. Missing runs at the beginning of a chain are accepted, because the retention job removes them. The removal of the earliest or the latest runs of an agent is therefore not detected. The hash covers neither late rows, actions without a run, approvals nor findings.

## How a change is attributed

The plugin adds a middleware through `PluginConfig.middleware`. NetBox appends it after its own, so it runs after `CoreMiddleware` has set `request.id` and while the change-log rows of the request can be read (`netbox/middleware.py`, `netbox/settings.py`). On the way out of a request:

1. **Which requests.** Only POST, PUT, PATCH and DELETE are looked at. Requests to `/graphql/` are skipped, because NetBox's GraphQL API only reads, and so are requests to the ledger's own API. If the request's user is the `user` of an agent in the registry, the agent is known; otherwise nothing is recorded. The user is known for token requests too, because REST framework writes it back to the Django request.
2. **Trace.** A valid `traceparent` header selects the agent's open run with that `trace_id` (`trace_match`). If there is none but a closed run of the agent has it, the action is stored without a run and a `closed_run_activity` finding names the closed run.
3. **Single run.** Otherwise, if the agent has exactly one open run, that run is used (`single_open_run`), unless a valid header was sent and the run has a different `trace_id`. In all remaining cases the action is stored without a run (`none`) and gets a `token_without_run` finding.
4. **Recording.** The change-log rows are read from the main change log and, when the request ran in a branch, from the branch's. In one transaction the plugin locks the run, checks that it is still open (if not, it continues as for a closed run in step 2), and stores the action and one `AgentActionChange` for each `ObjectChange` row with this request id. Rows of the ledger's own types are left out. It then creates the findings that apply and checks rule 9. Facts are recorded even where they are odd: if a request with a decision other than `allowed` or `deferred` left changes, the rows are kept and a `refused_with_changes` finding is added.

If recording fails, the error is logged and the response is sent unchanged. The collection job then finds the changes.

A client that wants exact attribution creates the run first, with its own `trace_id`, and sends `traceparent` with every call. Whether an MCP server passes a trace on to NetBox depends on that server; the README of the public NetBox MCP server does not mention it. The design does not need it, because step 3 works without a header and `attribution` shows which way was used. An auditor should treat `single_open_run` as weaker evidence.

**Work done after the response.** A bulk call with `?background=true` and a script both run in a worker, and NetBox gives their change-log rows the id of the original request (`netbox/jobs.py`, `AsyncAPIJob`; `extras/jobs.py`). The same holds for a script that an event rule starts because of the request. The middleware does not see them, so an hourly system job collects them:

- It takes all `ObjectChange` rows whose user is an agent's `user`, which are not older than the agent's `activated_at`, not of a ledger type and not yet in `AgentActionChange`. While a retention period is set, rows older than that period are left out, so that the job does not report again what the retention job deleted.
- When an action with the same request id exists, the row is added to it. If its run is closed, the row is marked `late` and the action gets a `closed_run_activity` finding.
- When there is no such action and the row is at least one hour old, an `unattributed_change` finding is created. The hour leaves time for a request that is still running.
- With `netbox-branching` installed, the job does the same for the change log of each branch that is ready or merged. A merge or a revert writes the changes once more to the main change log, with the original request id and, depending on the merge strategy, the original user. A row in the main change log is therefore left out when its action ran in a branch and its type is one that branches hold a copy of. The ledger shows the change in the branch; whether the branch was merged is shown by that plugin.

A client should close a run only when its background work is finished. Rows that a job writes afterwards are kept as `late`, with the finding. The registry refuses scheduled and recurring jobs to an agent, so one request id belongs to one run of a script, apart from scripts started by event rules.

A `CHANGELOG_RETENTION` of one day leaves little time for this if the worker stops; the documentation recommends at least seven days.

### What the ledger does not show

- **Changes without a change-log row.** NetBox makes some changes with queryset updates. Examples are an interface's primary MAC address that is cleared when the address is deleted, an emptied device bay, and the wireless link of two interfaces when the link is deleted. The registry refuses the larger ones, such as moving a rack with its devices, to an agent.
- **Refusals in a worker.** They are in NetBox's job.
- **Requests with a disabled or expired token.** NetBox rejects them before a user is known. `agent_not_active` findings therefore come from drafts, from a web session of a suspended agent's user, and from agents suspended while a request was running.
- **Rows deleted before collection.** Change-log rows of a background job in a branch are lost to the ledger when the branch is archived or deleted before the next collection.

### Request headers

| Setting key in `header_names` | Default header | Field |
| --- | --- | --- |
| `tool_name` | `X-Agent-Tool-Name` | `tool_name` |
| `tool_call_id` | `X-Agent-Tool-Call-Id` | `tool_call_id` |
| `tool_arguments_ref` | `X-Agent-Tool-Arguments-Ref` | `tool_arguments_ref` |
| `delegated_subject` | `X-Agent-Delegated-Subject` | `delegated_subject` |
| `correlation_id` | `X-Agent-Correlation-Id` | `correlation_id` |
| `posture` | `X-Agent-Posture` | `posture` |

The header names are this plugin's own; no standard defines them. All are optional. A value that is too long is cut to the length of its field. A `tool_arguments_ref` that is not a valid `http` or `https` URL, that contains a user name or password, or that is too long is left out. The arguments themselves are never stored.

## Working with the registry

OPL-07 cannot run without OPL-06. It has foreign keys to `Agent`, and its migrations depend on those of the registry. When `netbox_agent_registry` is not in `PLUGINS`, the plugin stops NetBox's start with an `ImproperlyConfigured` error that names the missing plugin. The registry runs without the ledger.

- The ledger reads `agent_registry` from the request (`refused`, `action_class`, `job_started`), and `Agent`, `AgentScope` and `ApprovalGrant` from the database. It writes nothing in the registry.
- `AgentRun`, `AgentAction`, `AgentActionChange` and `LedgerFinding` carry `agent_scope_exempt = True`, so an agent with a narrow scope can still open and close its runs and the middleware can record. The agent's user needs NetBox's `add`, `change` and `view` permission on `AgentRun`, and nothing else of the ledger.
- `ApprovalRecord` is not exempt, and rule 8 refuses it to an agent in any case.
- With `netbox-branching`, the plugin registers a resolver that keeps its models in the main schema, as the registry does.

## UI, API and integrations

- **Views:** list and detail for all five models; add and edit for runs; add for approval records; edit and bulk edit for findings; delete for runs that rule 2 allows. There is no CSV import for any model, because the ledger records what happened in this NetBox. REST under `/api/plugins/agent-ledger/` offers the same operations and answers 405 for the others. GraphQL, filter sets (agent, principal, trace id, time range, outcome, attribution, decision, finding kind and status, changed object type) and a search index on ticket reference and trace id.
- **Run page:** agent, principal, model, ticket and trace id; the actions in order of time with attribution, decision and class; the changes with links to each object and to its change-log row while these exist; approvals and used grants; findings. The button Close asks for the outcome.
- **Agent history tab** on core objects: the actions that changed the object, with their run, time and approvals. The setting `history_tab_models` lists the object types; a type that does not exist stops the start with an error.
- **Findings:** a list, and a dashboard widget with the number of open findings per kind.
- **Trace link:** with `trace_url_template` set, the trace id links to the operator's trace viewer. The template must contain `{trace_id}` and begin with `http://` or `https://`. The plugin sends no data anywhere.
- **Export of a run:** one table as CSV or JSON, with a row for each change and one row for an action without changes. Columns: agent name, external identifier, run id, principal, delegated subject, ticket, trace id, request id, correlation id, time, method, path, tool name, tool call id, resource, decision, action class, attribution, posture, branch, change action, object type, object id, object name, both digests, late, approvers, agent status, suspension time and reason. The last three are the agent's present values and answer the AIMS field for remediation. In CSV a value that begins with `=`, `+`, `-` or `@` is preceded by an apostrophe, so that a spreadsheet does not run it. The user needs the `view` permission on the run, its actions and their changes.
- **Event rules and webhooks** work for runs, approval records and findings.

**System jobs:** the collection job every hour, the chain check and the retention job every day. They are `JobRunner` classes registered with `@system_job` (`netbox/jobs.py`).

**Retention job.** With `ledger_retention_days` above 0 it deletes, for each agent, the closed runs whose `ended` and change rows are all older, starting with the lowest `chain_index`, together with their actions, changes, approvals, findings and journal entries. It stops at the first run that is younger or has a finding that is not resolved, so the rest of the chain stays whole; the next run keeps its `previous_hash`. It also deletes actions without a run, with their change rows and findings, when all of them are older and no finding is unresolved, and resolved findings without a run or action that are older. Open runs are never deleted. The job log states the numbers and the last deleted `chain_index` per agent. An export must be made before; the job does not make one.

| Setting | Default | Meaning |
| --- | --- | --- |
| `approval_separation_of_duties` | true | the principal of a run cannot approve it |
| `ledger_retention_days` | 0 | 0 keeps everything |
| `trace_url_template` | empty | link to a trace viewer |
| `header_names` | table above | names of the request headers |
| `history_tab_models` | `dcim.site`, `dcim.rack`, `dcim.device`, `dcim.interface`, `ipam.prefix`, `ipam.ipaddress`, `ipam.vlan`, `virtualization.virtualmachine`, `circuits.circuit` | object types with the history tab |

## Design risks

- Attribution was read in the source and has not been run. The tests that decide it are those of the registry, with a background bulk call and a script whose change rows must be found under the original request id, a run closed while requests arrive, and a branch that is merged and reverted.
- `principal`, the model, the reason and all header values are statements of the client. An agent could name the wrong person; a run opened by the system that starts the agent is better evidence.
- Agents that write with a forwarded human token or through a gateway are not recorded, because NetBox cannot recognise them.
- Reads are not recorded.
- Append-only holds in the application. A database administrator, or code that uses `QuerySet.update()`, can change rows. The chain hash shows a change of a closed run and a run missing between two others, not the removal of the first or last runs, and someone who can write to the database can also compute new hashes. Real protection is a copy of the export in a write-once store outside NetBox.
- The ledger grows by one row per write request and one per changed object, and the daily check reads all closed runs. Neither has been measured.
- `principal`, `stated_reason`, `ticket_reference` and `object_repr` can hold personal data. The plugin cannot remove a single value from an append-only row; retention is its only deletion. The operator settles this before use.
- Overlap with NetBox Labs would grow if its products put an agent identity into the change log.
- Left out: an export as OpenTelemetry log records, because the GenAI attribute names are still in development. The JSON export can be converted by the operator's collector.

## Sources

Read on 21 December 2026:

- <https://datatracker.ietf.org/doc/html/draft-ietf-wimse-aims> (revision -01)
- <https://modelcontextprotocol.io/specification/2026-07-28/server/tools>
- <https://modelcontextprotocol.io/specification/2026-07-28/changelog>
- <https://www.w3.org/TR/trace-context/>
- <https://raw.githubusercontent.com/open-telemetry/semantic-conventions-genai/main/model/gen-ai/registry.yaml>
- <https://genai.owasp.org/2025/12/09/owasp-top-10-for-agentic-applications-the-benchmark-for-agentic-security-in-the-age-of-autonomous-ai/>
- NetBox 4.7.6 source code: `docs/plugins/development/background-jobs.md`.

Read on 25 December 2026:

- Regulation (EU) 2024/1689, Article 26(6), in the Official Journal: <https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=OJ:L_202401689>. Later amendments were not looked for.
- `draft-ietf-wimse-aims-01`, sections 6 and 11, and W3C Trace Context, sections 3 and 4.3.
- NetBox 4.7.6 source code: `netbox/middleware.py`, `netbox/context_managers.py`, `netbox/jobs.py`, `netbox/plugins/__init__.py`, `netbox/api/viewsets/`, `core/signals.py`, `core/models/change_logging.py`, `dcim/signals.py`, `wireless/signals.py`, and parts of `extras/api/views.py`, `extras/jobs.py` and `extras/event_rules.py`; Django REST framework `request.py` as installed with it.
- <https://netboxlabs.com/docs/agents/>, <https://netboxlabs.com/docs/platform-mcp/>, <https://netboxlabs.com/docs/copilot/usage-guide/>, <https://netboxlabs.com/docs/extensions/changes/> and <https://netboxlabs.com/docs/extensions/branching/>
- <https://raw.githubusercontent.com/netboxlabs/netbox-mcp-server/main/README.md>
- `netbox-branching` source code, version 1.2.5: `database.py`, `utilities.py`, `constants.py`, `models/branches.py`, `models/changes.py` and `merge_strategies/` at <https://github.com/netboxlabs/netbox-branching>.
