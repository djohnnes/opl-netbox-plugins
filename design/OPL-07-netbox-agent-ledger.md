# OPL-07. Agent action ledger (`netbox-agent-ledger`)

- Package: `netbox-agent-ledger`
- Status: Proposal; nothing is built
- NetBox: 4.7.6
- Requires OPL-06 (`netbox-agent-registry`)

## Problem

NetBox's change log (`core.ObjectChange`) records who changed what: the user, the time, the request id, the object and its data before and after. When an AI agent makes the change, the log shows only the service user. It does not show which agent, which model, which human the agent acted for, which ticket or plan, or which trace in the agent's own telemetry. The plugin joins each agent run to the change-log rows it caused, so an auditor can answer "which agent changed this prefix, for whom, and was it allowed to". It also lists every change made under an agent's user that no run explains, instead of accepting it silently.

**Where it competes with NetBox Labs.** Labs' Changes feature (approval and diff review of proposed changes, on Cloud and Enterprise only) and Branching (also on Community) already cover approval and review of agent writes, and Labs' Platform MCP Server can isolate writes in a branch. These facts have not been read from Labs' own documents (open question Q1). The ledger overlaps with them on approval records (`ApprovalRecord`). It does not overlap on agent identity, trace join and unattributed-change detection, because no Labs document was found that labels a change with an agent; the absence of such a label in Platform MCP or Agents has not been confirmed (open question Q1). Expect the approval part to be the weakest reason to install the plugin on Cloud or Enterprise, and the identity and trace join the strongest reason on Community.

## Standards

The plugin stores identifiers from these sources and does not implement them. Every item below was read on the primary source on 21 Dec 2026.

- **IETF `draft-ietf-wimse-aims-01`** (AI Identity Management System, WIMSE working group, intended status Informational, 2 Nov 2026, expires 6 May 2027; a draft that may change). §11 "Agent Monitoring, Observability and Remediation": deployments MUST produce durable audit logs covering authorization decisions and subsequent remediations, and audit records MUST be tamper-evident and retained according to the security policy of the deployment. The minimum fields are: the authenticated agent identifier; the delegated subject (user or system), when present; the resource or tool accessed; the action requested and the authorization decision; a timestamp and a transaction or request correlation identifier; the posture or risk state that influenced the decision; and any remediation or revocation events and their cause. §10.3 "Use of OAuth 2.0 Access Tokens" carries the agent in `client_id` and the delegating subject in `sub`.
- **MCP (Model Context Protocol), revision 2026-07-28.** The tools page lists, among the things clients SHOULD do, "Log tool usage for audit purposes" ("Security Considerations"). The same page says there SHOULD always be a human in the loop with the ability to deny tool invocations ("User Interaction Model"). The revision's changelog ("Minor changes", item 2, SEP-414) documents OpenTelemetry trace context propagation conventions for the `_meta` keys `traceparent`, `tracestate` and `baggage`; these travel inside MCP messages, not as HTTP headers on the MCP server's later call to NetBox.
- **W3C Trace Context**, W3C Recommendation of 23 Nov 2021 (`https://www.w3.org/TR/2021/REC-trace-context-1-20211123/`). The `traceparent` header has four dash-separated fields of lowercase hex: version (2 characters, `00` here, `ff` forbidden), trace-id (32 characters, all zeros invalid), parent-id (16 characters, all zeros invalid) and trace-flags (2 characters; version 00 defines only the `sampled` bit, the least significant one).
- **OpenTelemetry (OTel) GenAI semantic conventions**, `open-telemetry/semantic-conventions-genai`, file `model/gen-ai/registry.yaml`, read on 21 Dec 2026. All attributes below have stability `development` and can be renamed.
  - `gen_ai.operation.name` values include `create_agent`, `invoke_agent`, `execute_tool`, `invoke_workflow`, `invoke_runner` and `plan` (among others).
  - `gen_ai.agent.id` (a hosted agent resource), `gen_ai.agent.name` (MUST have low cardinality), `gen_ai.agent.version`.
  - `gen_ai.conversation.id`: instrumentations SHOULD NOT populate it when no identifier is available, and a UUID, trace id or request-content hash SHOULD NOT be used as a fallback.
  - `gen_ai.tool.name`; `gen_ai.tool.call.id` (set if and only if the model or provider supplied one); `gen_ai.tool.call.arguments` and `gen_ai.tool.call.result` (may hold sensitive data), with `gen_ai.tool.call.arguments_ref` and `gen_ai.tool.call.result_ref` holding an absolute URI to the content in external storage (no credentials in the URI).
  - `gen_ai.request.model` (the model a request is made to) and `gen_ai.response.model` (the model that answered).
- **OWASP Top 10 for Agentic Applications**, published 9 Dec 2025: ASI02 Tool Misuse, ASI03 Identity & Privilege Abuse, ASI08 Cascading Failures, ASI10 Rogue Agents. Used as labels on findings only. That the ledger addresses any of them is the operator's judgement.
- **EU AI Act Article 26(6)**: deployers of high-risk systems keep automatically generated logs under their control for at least six months, unless other law provides otherwise. Supporting driver only; the primary text has not been read (open question Q2). An agent that edits infrastructure records is not automatically a high-risk system; that is this specification's reading, not a statement of the Act. The plugin sets no retention period itself.

## Data model

`AgentRun`, `ApprovalRecord` and `LedgerFinding` extend `NetBoxModel`. `AgentAction` and `AgentActionChange` extend `NetBoxModel` but are append-only (rule 2). `Agent` and the scope data come from the agent authority registry (OPL-06, `netbox-agent-registry`), which is a required dependency. Every field with listed values is a `ChoiceSet`.

**AgentRun**: one task an agent carried out for a human. Always created by a client (REST API) or a person (UI); the plugin never opens a run by itself.

- `agent`: FK to `netbox_agent_registry.Agent`, `PROTECT`.
- `principal`: FK to `users.User`, `PROTECT`, required: the human the agent acted for.
- `ticket_reference` (CharField 200, blank): an ITSM (IT service management) change or ticket id; free text.
- `trace_id` (CharField 32, blank): the W3C trace-id of the agent's trace. Indexed, not unique, because one trace can hold several runs.
- `conversation_id` (CharField 255, blank): `gen_ai.conversation.id`, only when the agent runtime supplies a real one.
- `model_name`, `model_version` (CharField 100, blank): the model as the run reported it (`gen_ai.request.model`).
- `plan_hash` (CharField 64, blank): SHA-256 of the plan or prompt, lowercase hex. The text is never stored.
- `stated_reason` (TextField, max 2000 characters, blank): the reason the agent gave. Untrusted input.
- `status`: `open`, `closed`. Default `open`.
- `started` (datetime, default now), `ended` (datetime, null).
- `outcome`: `succeeded`, `partial`, `failed`, `aborted`, `refused`; blank while open.
- `chain_hash` (CharField 64, blank): see rule 12.

**AgentAction** (append-only): one request an agent made that reached NetBox.

- `run`: FK to `AgentRun`, `PROTECT`, null: null only for a request the plugin could not tie to a run; such an action also gets a finding.
- `agent`: FK to `Agent`, `PROTECT`.
- `request_id` (UUIDField, unique): the NetBox request id (`request.id`, set by `CoreMiddleware`, `netbox/middleware.py:70`) that every `ObjectChange` row of that request carries (`ObjectChange.request_id`).
- `occurred` (datetime).
- `http_method` (CharField 10), `path` (CharField 255), `http_status` (PositiveSmallIntegerField, null).
- `attribution`: `trace_match` (a `traceparent` header matched an open run's `trace_id`), `single_open_run` (no header; the agent had exactly one open run), `none` (no run found).
- `tool_name` (CharField 128, blank), `tool_call_id` (CharField 255, blank): `gen_ai.tool.name` and `gen_ai.tool.call.id`, when the client sent them in the request headers named in the plugin settings.
- `tool_arguments_ref` (URLField, blank): a pointer to the arguments in external storage, never the arguments.
- `delegated_subject` (CharField 255, blank): the `sub` of the delegating user or system when known (AIMS §10.3).
- `resource` (CharField 255): what was touched, as `<app_label>.<model>`, or the path when no object type applies.
- `decision`: `allowed`, `refused_by_scope`, `refused_by_permission`, `error`, `unknown`. `refused_by_scope` is written when the registry marked the request as refused; `refused_by_permission` for HTTP 403; `error` for 5xx; `unknown` otherwise without changes.
- `correlation_id` (CharField 255, blank): the id the agent runtime or gateway used, if any.
- `posture` (CharField 255, blank): the risk or posture state the caller reported, free text.
- `blast_radius_class`: `reversible`, `hard_to_reverse`, `destructive`, `unclassified`; the highest class of the registry rules that matched, copied when the action is recorded. Later changes to the rule do not rewrite it.
- `change_count` (PositiveIntegerField): number of `AgentActionChange` rows.

**AgentActionChange** (append-only): a copy of the fields of a change-log row that an audit needs.

- `action`: FK to `AgentAction`, `PROTECT`.
- `object_change_id` (PositiveBigIntegerField, unique): the `core.ObjectChange.id`. A plain number, not a foreign key, because NetBox deletes change-log rows older than `CHANGELOG_RETENTION` days (default 90, 0 = keep for ever: `netbox/config/parameters.py:179-185`; pruned by the daily system job in `core/jobs.py:61, 126-140`), and the ledger must survive that.
- `time` (datetime), `change_action` (`create`, `update`, `delete`, the values of `ObjectChangeActionChoices`, `core/choices.py:107-111`).
- `changed_object_type`: FK to `contenttypes.ContentType`, `PROTECT`; `changed_object_id` (PositiveBigIntegerField); `object_repr` (CharField 200, as in `ObjectChange`).
- `prechange_digest`, `postchange_digest` (CharField 64, blank): SHA-256 of the canonical JSON of `prechange_data` and `postchange_data`, so a later claim about the data can be checked without keeping a second copy.

**ApprovalRecord:**

- `run`: FK to `AgentRun`, `PROTECT`. `action`: FK to `AgentAction`, `PROTECT`, null.
- `approver`: FK to `users.User`, `PROTECT`. `decision`: `approved`, `rejected`. `decided` (datetime). `policy` (CharField 200, blank): the approval policy or rule name as text. `comment` (TextField, blank).
- `branch_reference` (CharField 200, blank): the id or name of a `netbox-branching` branch, when that plugin is used. The branch object and its fields have not been examined (open question Q3); the plugin stores the reference as text.

**LedgerFinding**: something to look at. Created by the plugin, closed by a person.

- `kind`: `unattributed_change`, `run_limit_exceeded`, `closed_run_activity`, `token_without_run`, `chain_broken`, `agent_not_active`.
- `agent`: FK, `PROTECT`, null. `run`: FK, `PROTECT`, null. `object_change_id` (PositiveBigIntegerField, null). `detected` (datetime).
- `status`: `open`, `acknowledged`, `resolved`. Default `open`. `resolution_note` (TextField, blank; required when `resolved`).
- `owasp_label`: optional choice (`ASI02`, `ASI03`, `ASI08`, `ASI10`), a label only.
- Unique together: `kind`, `object_change_id` (when set), so a nightly scan does not create the same finding twice.

## Rules enforced on save

Rules 1–10 sit in the models' `clean()` (run by the UI form, CSV import and the REST serializers' `full_clean()`, `netbox/api/serializers/base.py:142`) and, for rule 2, in `save()`/`delete()` and a `pre_delete` receiver.

1. A new `AgentRun` needs an agent with status `active` in the registry and a `principal` who is not the `user` of any agent. A suspended or retired agent cannot open a run. Runs already open when the agent is suspended stay open and can be closed; a request by a suspended agent creates an `agent_not_active` finding (later version).
2. **Append-only.** An `AgentAction` and an `AgentActionChange` cannot be updated or deleted. An open `AgentRun` can be updated; the update that sets `status` to `closed` is the last one allowed, and a closed run cannot be updated or deleted. The model's `save()` refuses an update of an existing append-only row, its `delete()` and a `pre_delete` receiver refuse deletion (also as part of a cascade), and the UI and REST API offer no edit or delete for these objects. Tags, journal entries and custom field values may still be added to them, since they are stored outside the row. A direct database write or `QuerySet.update()`/`QuerySet.delete()` bypasses this; rule 12 detects it.
3. `trace_id`, when set, is 32 lowercase hex characters and not all zeros (W3C Trace Context). `plan_hash`, when set, is 64 lowercase hex characters.
4. `ended` is not earlier than `started`. A closed run has `ended` and `outcome`. An open run has neither.
5. `AgentAction.request_id` is unique. An action's `occurred` is not earlier than its run's `started`. An action cannot be added to a closed run; a request that would match only a closed run is stored with no run and creates a `closed_run_activity` finding.
6. An `AgentAction` and its run name the same agent.
7. `decision` `refused_by_scope` or `refused_by_permission` requires `change_count` 0.
8. `AgentActionChange.object_change_id` is unique, so one change belongs to one action.
9. `ApprovalRecord.approver` is not an agent's user and, while the plugin setting `approval_separation_of_duties` is true (default), not the run's `principal`.
10. `ticket_reference` and `stated_reason` keep their length limits (200 and 2000 characters). They are stored as given and always rendered escaped; no template marks them safe. No other field accepts free text from the agent beyond `posture` and `correlation_id` (255 characters each).
11. **Run limit.** When a run's total `AgentActionChange` rows exceed the largest `max_objects_per_run` among the agent's active scopes (scopes with null are ignored; no limit when all are null), the plugin creates one `run_limit_exceeded` finding for the run. It does not refuse, because the changes already happened.
12. **Chain hash.** When a run is closed, `chain_hash` is set to SHA-256 over the previous closed run's `chain_hash` for the same agent (empty for the first) followed by the run, its actions and its change rows as canonical JSON (keys sorted, UTF-8, no whitespace). A nightly job recomputes the chain and creates a `chain_broken` finding at the first mismatch. This detects edits made outside the application. It does not prevent them.

### How a change gets attributed

Read in the NetBox 4.7.6 source code (paths relative to the `netbox/` folder of the source tree):

- A plugin can add middleware: `PluginConfig.middleware` (`netbox/plugins/__init__.py:79`), appended after NetBox's own (`netbox/settings.py:1027-1030`), so it runs inside `CoreMiddleware`, after `request.id` is set and while `netbox.context.current_request` holds the request (`netbox/context_managers.py:18`).
- After the view has run, the REST token is on the Django request: Django REST framework 3.18.3 copies `auth` onto the wrapped request (`rest_framework/request.py:264-270`) and NetBox's `TokenAuthentication` returns `(user, token)` (`netbox/api/authentication.py:126`).
- NetBox writes `ObjectChange` rows during the request with `request_id` set to `request.id` (`core/signals.py:93-117`; field `request_id`, `core/models/change_logging.py`). NetBox does not run requests in one transaction (`ATOMIC_REQUESTS` is not set in `netbox/settings.py`), so the rows of a successful request are committed when the middleware reads them.

The steps:

1. The plugin's middleware lets the request pass, then, on the way out, reads `getattr(request, "auth", None)`. If it is a token bound to an agent (`AgentToken`), the agent is known; otherwise nothing is recorded.
2. It reads a `traceparent` header. When the agent runtime or the MCP server forwards one, its trace-id selects the agent's open run with that `trace_id` (`attribution = trace_match`). Whether any MCP server forwards trace context as an HTTP header to NetBox is unknown (open question Q5); MCP's `_meta` keys travel in the protocol message.
3. Without a matching header, if the agent has exactly one open run, that run is used (`single_open_run`). If it has none or several, the action is stored with no run (`none`) and a `token_without_run` finding is created.
4. It records the `AgentAction` (decision from the registry's refusal marker on the request and the HTTP status) and, from the `core.ObjectChange` rows with that `request_id`, the `AgentActionChange` rows. Rows whose `changed_object_type` belongs to the ledger's own app are skipped: the ledger's own rows are change-logged too and carry the same request id.
5. Clients that can do better create the run first through the REST API with their own `trace_id`, `principal` and `plan_hash`, and send `traceparent` on every call.

Because each API call has its own request id, a run with ten calls has ten actions. Web UI and script writes carry a session user and no token. They are not attributed to an agent unless the agent's user wrote them, which the registry refuses (OPL-06, `netbox-agent-registry`, rule 13); the nightly scan reports any change-log row of an agent's user without an action as `unattributed_change`.

The nightly jobs (chain check, unattributed scan) are plugin system jobs: a `JobRunner` subclass registered with `@system_job(interval=...)` (`netbox/jobs.py:45-58, 74`), imported in the plugin's `ready()` so that it is registered, and scheduled automatically when the RQ worker starts (`docs/plugins/development/background-jobs.md:96-123`; `core/management/commands/rqworker.py:19`).

## UI, API and integrations

- **Standard generic views** (list, detail) for `AgentRun`, `AgentAction`, `ApprovalRecord` and `LedgerFinding`; add and edit only where the rules allow (runs while open, approvals, a finding's status and note). No edit, delete or bulk delete on append-only objects. A REST API with nested brief objects under `/api/plugins/agent-ledger/`; GraphQL types; filter sets (agent, principal, trace id, time range, outcome, attribution, finding kind, changed object type); search index on ticket reference, trace id and object representation; a menu "Agent ledger".
- **Run detail page:** header with agent, principal, model, ticket and trace id; a table of actions in time order with attribution, decision and blast-radius class; a table of changes with links to each core object and to the matching change-log row while it still exists; approvals; findings.
- **Agent history tab** on any core object that appears in a change row: which runs touched it, when, and under which approval.
- **Unattributed changes view:** change-log rows of every agent user not tied to an action, from the nightly job. A dashboard widget shows the count of open findings.
- **Trace link:** the trace id is shown with a configurable URL template (`PLUGINS_CONFIG` setting `trace_url_template`, containing `{trace_id}`) to the operator's trace viewer. No data is sent anywhere by the plugin.
- **Export:** a CSV or JSON export of one run with the AIMS §11 minimum audit fields in one table. A design option: an export of each action as an OTLP (OpenTelemetry Protocol) log record; it is not specified here.
- **Webhooks and event rules** fire on a new finding or a closed run as for any `NetBoxModel`.

## First version and later

**First version:** `AgentRun`, `AgentAction`, `AgentActionChange`, `LedgerFinding` (kinds `unattributed_change`, `token_without_run`, `run_limit_exceeded`, `closed_run_activity`); rules 1–8, 10, 11; attribution steps 1, 3, 4 and 5; the unattributed scan as a daily system job; the run page and the unattributed view; REST, GraphQL, UI.
**Later:** `traceparent` matching (step 2); `ApprovalRecord` with the branching reference and rule 9; the chain hash with its nightly check (rule 12); `agent_not_active` findings; the object history tab; export; OTLP export.

## Design risks

1. **Shared dependency on OPL-06's acceptance tests.** Attribution by token uses the same facts as enforcement (token on the request, request id, plugin middleware), read in the 4.7.6 source but not yet executed end to end (open question Q4). If a write path lacks the token, the ledger still finds those writes through `ObjectChange.user` in the nightly scan, without the decision of refused writes.
2. **Reads are not logged.** The change log holds writes only. The middleware could record reads too, at a privacy and volume cost; not in the first version.
3. **Trace join depends on clients.** If neither the agent runtime nor the MCP server sends a `traceparent` to NetBox, attribution falls back to the agent's single open run and may be wrong when runs overlap. The `attribution` field says which was used; auditors should treat `single_open_run` as weaker.
4. **Append-only is software, not hardware.** A database administrator can change rows. The chain hash detects it; it does not stop it. Real protection is a copy to an external, write-once store.
5. **Storage growth.** One row per request and per changed object can grow quickly for bulk agents. A retention setting for ledger rows and an archive step are needed; the plugin must not choose the period (see Article 26(6) above). Note that NetBox's own change log is pruned after 90 days by default (`CHANGELOG_RETENTION`), so the ledger's copy may become the only record.
6. **Personal data.** `principal`, `stated_reason`, `ticket_reference` and `object_repr` can hold personal data. A deletion request (GDPR, the EU General Data Protection Regulation) conflicts with append-only rows. The operator needs a documented procedure; the plugin offers none yet.
7. **Prompt text.** Only a hash is stored. A hash proves a later copy of the plan is the same, but cannot be read. If auditors need the plan, it must live in a separate store referenced by a pointer.
8. **OTel names will change.** The GenAI attributes are in `development`; the plugin stores them as plain fields and never as the standard's own schema.
9. **Overlap with NetBox Labs Changes and Branching.** If Labs adds an agent identity to the change log, the plugin's core value shrinks to the trace join and the unattributed view. `ApprovalRecord` is already out of the first version for this reason.
10. **Background REST jobs.** NetBox can run a bulk REST call as a background job (`netbox/jobs.py:281-424`); such writes carry no request in the middleware's sense, and whether their `ObjectChange` rows carry the original request id is unknown (open question Q6). They are found by the nightly scan as `unattributed_change`.

## Sources

Read on 21 December 2026:

- <https://datatracker.ietf.org/doc/html/draft-ietf-wimse-aims>
- <https://modelcontextprotocol.io/specification/2026-07-28/server/tools>
- <https://modelcontextprotocol.io/specification/2026-07-28/changelog>
- <https://www.w3.org/TR/trace-context/>
- <https://raw.githubusercontent.com/open-telemetry/semantic-conventions-genai/main/model/gen-ai/registry.yaml>
- <https://genai.owasp.org/2025/12/09/owasp-top-10-for-agentic-applications-the-benchmark-for-agentic-security-in-the-age-of-autonomous-ai/>

Read in the NetBox 4.7.6 source code: the files and lines cited above and `docs/plugins/development/background-jobs.md`.

Not read from the primary source (open questions Q1 and Q2): EU AI Act Article 26; NetBox Labs documents on Changes, Branching, Platform MCP and Agents.

## Open questions

Q1. What do NetBox Labs' own documents say about Changes, Branching, Platform MCP Server and Agents (availability by edition, approval and diff review, branch isolation of agent writes), and does any of them label a change with an agent identity? It would be settled by reading those documents; the answer decides how much of `ApprovalRecord` and of the unattributed-change view duplicates Labs' features.

Q2. What is the exact wording of EU AI Act Article 26(6) on the retention of automatically generated logs? It would be settled by reading the Article in the Official Journal; it affects the retention guidance given for ledger rows (design risk 5), not any rule.

Q3. Which object and fields does `netbox-branching` use for a branch, so that `ApprovalRecord.branch_reference` can point at one reliably? It would be settled by reading that plugin's models; until then the reference is stored as text.

Q4. Does the attribution path work end to end (token on the request after the view, request id on `ObjectChange` rows, plugin middleware order) on every write path, in an executed test on NetBox 4.7.6? It would be settled by the acceptance tests shared with OPL-06; rules 7 and 11 and attribution steps 1, 3 and 4 depend on it.

Q5. Does any MCP server forward trace context as an HTTP `traceparent` header on its call to NetBox, rather than only in the `_meta` keys of the protocol message? It would be settled by testing the MCP server implementations in use; attribution step 2 (`trace_match`) depends on it.

Q6. Do `ObjectChange` rows written by NetBox's background REST bulk jobs carry the request id of the original request? It would be settled by running such a job and reading the rows; it decides whether those writes can be tied to an action or are always reported as `unattributed_change`.
