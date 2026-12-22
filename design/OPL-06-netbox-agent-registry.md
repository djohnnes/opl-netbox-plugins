# OPL-06. Agent authority registry (`netbox-agent-registry`)

- **Package:** `netbox-agent-registry`
- **Status:** Proposal; nothing is built.
- **NetBox:** 4.7.6.

## Problem

An AI agent that writes to NetBox is a non-human identity. Today the only boundary around it is the NetBox API token (and the `ObjectPermission` rules of the user behind it). NetBox does not record which agent a token belongs to, who is responsible for that agent, what it may touch, for how long, or whether it is suspended. The plugin adds one record per agent and a narrowing scope on top of NetBox's own permissions, and refuses writes that fall outside the scope. The scope never widens what NetBox permissions already allow. It matters because OWASP lists Identity & Privilege Abuse (ASI03) and Tool Misuse (ASI02) among the ten agentic risks, and says of ASI03 that leaked credentials let agents "operate far beyond their intended scope".

**Competition.** The plugin competes with a paid NetBox Labs feature. NetBox Agents (public preview on NetBox Cloud) sets per-action allow, approve or block, and Labs' Platform MCP Server and Copilot run writes under a NetBox user's own session and permissions. These facts about NetBox Labs products have not been confirmed in a primary source (open question Q2). This plugin differs in two ways: it works on Community and self-hosted NetBox, and it keeps a per-agent register that other plugins can query. It does not match Labs' approval interface.

## Standards

A plugin cannot implement these standards; it stores their identifiers and applies their rules where NetBox can see them. Every item below was read on the primary source on 21 Dec 2026; section names are the headings of those pages.

- **MCP authorization, specification revision 2026-07-28** (MCP = Model Context Protocol, the protocol by which an AI client calls tools on a server).
  - Authorization is **OPTIONAL**. Implementations on the STDIO transport SHOULD NOT follow the authorization specification and retrieve credentials from the environment instead ("Protocol Requirements").
  - A protected MCP server acts as an OAuth 2.1 resource server ("Roles"). OAuth 2.1 is cited as the IETF draft `draft-ietf-oauth-v2-1-13` ("Standards Compliance").
  - MCP servers MUST implement OAuth 2.0 Protected Resource Metadata, RFC 9728 ("Overview", item 4).
  - Clients MUST send the RFC 8707 `resource` parameter in both authorization and token requests, holding the canonical URI of the MCP server ("Resource Parameter Implementation").
  - Servers MUST validate that access tokens were issued specifically for them as the intended audience, and "MCP servers MUST NOT accept or transit any other tokens" ("Token Handling"). A NetBox API token is not an OAuth access token issued by an MCP authorization server, so the registry does not treat the two as the same thing.
  - Clients and authorization servers SHOULD support OAuth Client ID Metadata Documents (`draft-ietf-oauth-client-id-metadata-document-00`) ("Overview", item 2); Dynamic Client Registration (RFC 7591) MAY be supported but is deprecated and kept for backwards compatibility ("Overview", item 3).
  - Servers SHOULD include a `scope` parameter in the `WWW-Authenticate` header ("Scope Selection Strategy").
- **MCP tools, revision 2026-07-28.** "Clients MUST consider tool annotations to be untrusted unless they come from trusted servers" ("Data Types" → "Tool"). There SHOULD always be a human in the loop with the ability to deny tool invocations ("User Interaction Model"). The annotation fields, from the revision's `schema.ts` (`ToolAnnotations`), all optional: `title` (string), `readOnlyHint` (default false), `destructiveHint` (default true), `idempotentHint` (default false), `openWorldHint` (default true). The registry's `action_class` is the operator's own classification and is never copied from these hints, because they are untrusted.
- **IETF `draft-ietf-wimse-aims-01`**, "AI Identity Management System", WIMSE working group (Workload Identity in Multi-System Environments), intended status Informational, dated 2 Nov 2026, expires 6 May 2027. It is a draft and may change.
  - §6 "Agent Identifier": an agent MUST be assigned exactly one WIMSE identifier, which MAY be a SPIFFE ID (SPIFFE = Secure Production Identity Framework for Everyone, for example `spiffe://<trust-domain>/<path>`). The sentence that a retired agent's identifier must not be reassigned to another agent is written in lower case, so it is not a BCP 14 requirement; the plugin enforces it anyway (rule 2).
  - §7 "Agent Credentials": credentials MUST include an explicit expiration time; the section calls static API keys an antipattern for agent identity (see risk 10).
  - §8 "Agent Credential Provisioning": at a minimum, deprovisioning stops renewal so that outstanding short-lived credentials expire; deprovisioning covers retirement, posture that no longer satisfies policy, and suspected compromise. The same section says the large language model MUST NOT have access to an agent's credentials.
  - §10.3 "Use of OAuth 2.0 Access Tokens": the access token carries the agent identity in `client_id` (per RFC 9068 §2.2) and the user or system the agent acts for in `sub`. The draft does not define or mention an `act` claim.
- **OpenTelemetry (OTel) GenAI semantic conventions**, repository `open-telemetry/semantic-conventions-genai`, file `model/gen-ai/registry.yaml`, read on 21 Dec 2026. The attributes `gen_ai.agent.id`, `gen_ai.agent.name`, `gen_ai.agent.description`, `gen_ai.agent.version` and `gen_ai.main_agent.id` all have stability `development`, so their names can change. `gen_ai.agent.id` identifies a hosted agent resource; recording a transient in-memory instance id there is NOT RECOMMENDED. `gen_ai.agent.name` MUST have low cardinality and, where no such name exists, MUST NOT be captured by default.
- **OWASP Top 10 for Agentic Applications**, published 9 Dec 2025: ASI02 Tool Misuse, ASI03 Identity & Privilege Abuse, ASI10 Rogue Agents. The plugin tags its controls with these ids as labels only. That a control "mitigates" an item is the operator's judgement, not a claim of the list.

## Data model

Primary objects (`Agent`, `AgentCredentialPolicy`, `AgentScope`) extend NetBox's `PrimaryModel`, which is `NetBoxModel` (change log, journal, tags, custom fields, custom validation, event rules) plus `description`, `comments` and NetBox's optional `owner` (FK to `users.Owner`). The other objects extend `NetBoxModel`. Because `owner` is taken by NetBox (`netbox/models/mixins.py:15-25`, `netbox/models/__init__.py:147`), the responsible person is held in `responsible_contact`. "FK" means a Django foreign key; `PROTECT` means the target cannot be deleted while referenced. Every field with listed values is a `ChoiceSet`.

**Agent** (`PrimaryModel` + `ContactsMixin` (`netbox/models/features.py:423-431`), so further contacts can be assigned through `tenancy.ContactAssignment`)

- `name` (CharField 100, unique), `slug` (unique).
- `status`: `draft`, `active`, `suspended`, `retired`. Default `draft`.
- `version` (CharField 50, blank): the agent's own release label (fed to `gen_ai.agent.version`).
- `external_identifier` (CharField 512, blank only while `draft`; unique over all rows, retired ones included, enforced by a partial unique constraint on non-blank values): free text holding a WIMSE or SPIFFE identifier. Free text because the draft may change; the plugin does not parse it.
- `trust_domain` (CharField 255, blank): for a SPIFFE ID, the part after `spiffe://` up to the first `/`.
- `otel_agent_name` (CharField 100, blank): low-cardinality name used for `gen_ai.agent.name`. `otel_agent_id` (CharField 255, blank): provider-assigned id for `gen_ai.agent.id`, set only when a hosting provider assigns one.
- `model_name`, `model_version` (CharField 100, blank).
- `autonomy_level` (PositiveSmallIntegerField, choices 0–4, the plugin's own scale, documented in the field's help text): 0 suggests only, 1 acts after approval of every write, 2 acts alone inside a scope with approval for hard-to-reverse changes, 3 acts alone inside a scope, 4 may create other agents. Informational; it enforces nothing. A mapping to any industry scale is not known (open question Q1). A design option: operators may leave the field out, since it enforces nothing.
- `credential_mode`: `dedicated_token`, `user_token_forwarded`, `oauth_gateway`. Only `dedicated_token` can be enforced by this plugin (rule 7).
- `credential_policy`: FK to `AgentCredentialPolicy`, `PROTECT`, null (required when `active`).
- `responsible_contact`: FK to `tenancy.Contact`, `PROTECT`, null (required when `active`). `tenant`: FK to `tenancy.Tenant`, `PROTECT`, null (required when `active`).
- `user`: one-to-one to `users.User`, `PROTECT`, null. The dedicated service user of the agent.
- `suspended_at` (datetime, null), `suspended_reason` (TextField, blank), `retired_at` (datetime, null).
- `mcp_resource_uri` (URLField, blank): the canonical URI of the MCP server the agent calls, as sent in the RFC 8707 `resource` parameter. Stored for documentation; the plugin does not validate OAuth tokens.

**AgentCredentialPolicy** (`PrimaryModel`)

- `name` (CharField 100, unique).
- `max_token_lifetime_days` (PositiveIntegerField, null). Null means no limit; a policy with null cannot be attached to an `active` agent (rule 1).
- `require_allowed_ips` (boolean, default false), `allow_write_tokens` (boolean, default true), `require_token_expiry` (boolean, default true).
- `require_v2_token` (boolean, default true). NetBox 4.7.6 has two token versions, `1` (v1) and `2` (v2, the default) (`users/choices.py:10-16`, `users/models/tokens.py:35-39`): a v1 token stores its 40-character value in the column `plaintext`, a v2 token stores only a key and an HMAC-SHA256 digest made with a configured pepper (`users/models/tokens.py:75-104`, check constraint at 126-145; v2 needs `API_TOKEN_PEPPERS`, `netbox/settings.py:84, 252-255`). The policy can therefore refuse tokens whose secret is stored in clear.

**AgentToken** (`NetBoxModel`): binds an existing NetBox token to an agent. The plugin never creates tokens, never reads or returns the token's `plaintext`, `key` or `hmac_digest`, and stores none of them; its serializer nests the token as a brief object (id, display, url).

- `agent`: FK to `Agent`, `CASCADE`.
- `token`: one-to-one to `users.Token`, `CASCADE` (a deleted token removes its binding; the change log keeps the fact).
- `purpose` (CharField 200, blank).

**ChangeWindow** (`NetBoxModel`)

- `name` (CharField 100, unique), `weekdays` (ArrayField of PositiveSmallIntegerField 0–6, 0 = Monday, at least one value, no duplicates), `start_time`, `end_time` (TimeField), `timezone` (CharField 63, a valid IANA name checked with `zoneinfo`). `end_time` earlier than `start_time` means the window crosses midnight and belongs to the weekday on which it starts; `end_time` equal to `start_time` is refused.

**AgentScope** (`PrimaryModel`): what one agent may do for one period. An agent may have several scopes at once; a request is allowed when at least one active scope allows it.

- `agent`: FK, `CASCADE`. `name` (CharField 100; unique together with `agent`). `status`: `active`, `disabled`. Default `active`.
- `valid_from` (datetime), `expires` (datetime, required).
- `change_window`: FK to `ChangeWindow`, `PROTECT`, null (null means at any time).
- `max_objects_per_request` (PositiveIntegerField, required): objects saved or deleted inside one request above this are refused. `max_objects_per_run` (PositiveIntegerField, null): read by the action ledger (OPL-07, `netbox-agent-ledger`), which flags a run that goes above it.
- `sites`: many-to-many to `dcim.Site`; `locations`: many-to-many to `dcim.Location`; `tenants`: many-to-many to `tenancy.Tenant`. All three empty means no site or tenant limit. Non-empty means the written object must belong to one of them (rule 9).

**AgentScopeRule** (`NetBoxModel`): one object type inside a scope.

- `scope`: FK, `CASCADE`.
- `object_type`: FK to `contenttypes.ContentType`, `PROTECT` (the same target NetBox's `ObjectPermission.object_types` uses, `users/models/permissions.py:35-36`).
- `verbs`: ArrayField of choices `view`, `add`, `change`, `delete`; at least one value, no duplicates.
- `action_class`: `reversible`, `hard_to_reverse`, `destructive`. Chosen by the operator per object type and verb set; the plugin supplies no default beyond rule 8.
- `approval_required` (boolean, default false).
- Unique together: `scope`, `object_type`.

## Rules enforced on save

Rules 1–8 sit in each model's `clean()`. In NetBox 4.7.6 a model's `clean()` runs for the UI form, for CSV import (both through model forms) and for the REST API, whose serializers call `full_clean()` on the instance (`netbox/api/serializers/base.py:142`), so the three ways in give the same answer. Rules 9–13 are runtime checks on writes by an agent, described under "How enforcement works". Rule 14 is a report.

1. An `Agent` with status `active` needs a `responsible_contact`, a `tenant`, a `credential_policy` whose `max_token_lifetime_days` is set, a non-blank `external_identifier`, a `user` and at least one `AgentToken`. Because tokens are bound after the agent exists, the order is: create as `draft`, bind tokens, then set `active`.
2. `external_identifier` is unique across all agents, including retired ones, and a retired agent's identifier is never reused (AIMS §6 says so in non-normative words; the plugin makes it a hard rule).
3. `user` is used by no other agent; the user must have an unusable password (`has_usable_password()` is false) so that the agent cannot sign in to the web interface; and `is_superuser` must be false.
4. For every `AgentToken`, `token.user` equals `agent.user`. A token cannot be bound to two agents (one-to-one).
5. For every `AgentToken` of an agent with a policy: with `require_token_expiry`, the token's `expires` is set; with `max_token_lifetime_days`, `expires − created` does not exceed it; with `require_allowed_ips`, the token's `allowed_ips` is neither null nor empty (in 4.7.6 an empty or null list means no source restriction: `users/models/tokens.py:105-113, 308-309`; the check is made at authentication, `netbox/api/authentication.py:74-84`); without `allow_write_tokens`, `write_enabled` is false; with `require_v2_token`, `version` is `2`. The same checks run when the policy or the token changes; a token edited in NetBox's own UI after binding is caught by a `pre_save` receiver on `users.Token` that raises `AbortRequest` (see below).
6. `AgentScope.expires` is later than `valid_from`. An `active` agent without at least one scope that is `active` and current is shown with the computed state "no usable scope" in its list and detail page (not an error, since scopes expire on their own).
7. A scope rule with `add`, `change` or `delete` in `verbs` is refused unless the agent's `credential_mode` is `dedicated_token`. Reason: in the other modes the write arrives under a human's token or an OAuth gateway, and the plugin cannot tell the agent from the human. Those agents may still be recorded, but with `view`-only rules.
8. A rule with `delete` in `verbs` has `action_class` `hard_to_reverse` or `destructive`. A rule with `action_class` `destructive` has `approval_required` true. Changing status to `suspended` sets `suspended_at` and requires `suspended_reason`; changing to `retired` sets `retired_at`, and a retired agent cannot change status again.
9. **Scope check on write.** For a write whose request is authenticated by a token bound to an agent, the object's type and verb must match a rule of an active, current scope; the time, in the window's time zone, must lie in the scope's change window; and the object must lie in the scope's sites, locations and tenants when those are set. "Lies in" is read from the object's own `site`, `location` or `tenant` field, or its `scope` field (prefixes, VLAN groups, clusters); an object type with none of these fields fails a scope that sets the corresponding limit. Otherwise the write is refused with a message that names the agent, the object type and verb that had no rule, and the scopes that were considered. Objects deleted by a cascade are checked as `delete` of their own type, so deleting a device needs rules for the component types it removes.
10. **Approval-required rules refuse the agent's own write** in the first version. The agent must propose the change in another way (a branch, a ticket, a human doing the write). Pre-approved grants come later.
11. **Per-request limit.** Objects saved or deleted within one request (one NetBox `request.id`) beyond the smallest `max_objects_per_request` of the matching scopes are refused; the whole request is rolled back. A bulk call is one request.
12. **Suspension reaches the token.** Setting an agent to `suspended` or `retired` sets `enabled` to false on every bound token in the same transaction, through the token's normal `save()` so the change is change-logged. NetBox refuses a disabled token at authentication (`netbox/api/authentication.py:86-88`). Setting the agent back to `active` does **not** re-enable tokens; an operator does that on purpose. Whether the plugin may change `users.Token` rows at all is open question Q6.
13. **Session writes.** Any write by an agent's `user` whose request is not authenticated by a token bound to that agent (a session, or an unbound token of the same user) is refused.
14. **No dead rules (report, not a refusal).** A scope rule for which no enabled `ObjectPermission` grants the verbs to the agent's user (directly or through a group) is flagged "unbacked" on the scope page. It is a warning, because permissions can change later. The scope can only narrow: NetBox's own permission check still runs and the plugin never adds a permission.

### How enforcement works

Read in the NetBox 4.7.6 source code (file paths relative to the `netbox/` folder of the source tree):

- **The documented hook.** NetBox's plugin documentation (`docs/plugins/development/exceptions.md`) describes exactly this pattern: a plugin connects a receiver to Django's `pre_save` signal and raises `utilities.exceptions.AbortRequest` with a message to cleanly abort a create, update or delete, single or bulk.
- **REST answer.** `NetBoxModelViewSet.dispatch()` turns `AbortRequest` into HTTP 400 with `{"detail": <message>}` (`netbox/api/viewsets/__init__.py:271-278`). Bulk create, bulk update and bulk delete catch it per object and report it in the error list with 400 (`netbox/api/viewsets/mixins.py:521, 667, 819`); the surrounding transaction is rolled back and queued webhook events are discarded (`mixins.py:245-270`).
- **UI and CSV import.** The generic edit, delete and bulk views catch `AbortRequest` and show its message (`netbox/views/generic/object_views.py:354, 503, 643`; `netbox/views/generic/bulk_views.py:466, 776, 1009, 1171, 1281, 1426`).
- **Who is writing.** `CoreMiddleware` gives every request a UUID `request.id` (`netbox/middleware.py:70`) and the request processor `event_tracking` stores the Django request in the context variable `netbox.context.current_request` for the whole request (`netbox/context_managers.py:18`; `netbox/context.py`). NetBox's `TokenAuthentication` returns `(user, token)` (`netbox/api/authentication.py:126`), and Django REST framework 3.18.3 copies the authenticated `auth` onto the wrapped Django request (`rest_framework/request.py:264-270`). So, during a REST save, `getattr(current_request.get(), "auth", None)` is the `users.Token`; for a session request the attribute is absent. Writes outside a request (scripts, jobs, management commands) see `current_request` as `None`.
- **Plugin middleware**, if needed later, is supported: `PluginConfig.middleware` (`netbox/plugins/__init__.py:79`) is appended after NetBox's own middleware (`netbox/settings.py:1027-1030`).

The plugin therefore connects, in its `AppConfig.ready()`, receivers to `pre_save`, `pre_delete` and `m2m_changed` (action `pre_add`/`pre_remove`/`pre_clear`) for all senders. Each receiver returns at once unless `current_request.get()` is set and the request's `auth` is a token bound to an agent, or the request user is an agent's user (rule 13); bindings are cached per request. It then applies rules 9–11 and 13 and raises `AbortRequest` on a refusal. The per-request counter for rule 11 is kept on the request object. The `CUSTOM_VALIDATORS` setting (run on `post_clean`, `extras/signals.py:116-123`) is not used, since it belongs to the administrator's configuration.

What has been read but not yet run end to end (open questions Q3 and Q4): that the receivers see `auth` on the request for every REST path (single, bulk, and the background bulk jobs of `netbox/jobs.py:414-424`, which run outside the request and so have no `current_request`), and that a cascaded delete raises inside the same transaction in the UI bulk delete view. These become the first acceptance tests of the build.

## UI, API and integrations

- **Standard generic views** for every object: list, detail, add/edit, import, bulk edit, bulk delete. A REST API with nested brief objects under `/api/plugins/agent-registry/`; GraphQL types; filter sets (by status, responsible contact, tenant, trust domain, expiry before a date); search index on name, external identifier and description; a menu "Agents".
- **Agent detail page:** status, responsible contact, bound tokens with their version, expiry and `last_used` time, active scopes and their rules, a button to suspend and one to reinstate (both go through the status rules above). The identity fields are shown next to the OTel and MCP names they feed.
- **Expiring soon list:** agents' tokens and scopes that expire within N days (`PLUGINS_CONFIG` setting `expiry_warning_days`, default 14), and bound tokens whose `last_used` is older than N days or null.
- **Agent tab on users:** a tab on `users.User` pages that shows the owning agent, if any.
- **Webhooks and event rules** work as for any `NetBoxModel`, so a suspension can notify a chat channel.
- **Ledger link:** the action ledger (OPL-07, `netbox-agent-ledger`) reads `Agent`, scopes and rules to stamp each action with its blast-radius class, and reads a refusal marker the registry sets on the request. The registry has no dependency on the ledger.
- **Not built:** OAuth, token issuing, MCP traffic, an enforcement proxy in front of NetBox. A gateway is a better enforcement point for MCP traffic; this plugin covers what reaches NetBox itself.

## First version and later

**First version:** `Agent`, `AgentCredentialPolicy`, `AgentToken`, `ChangeWindow`, `AgentScope`, `AgentScopeRule`; rules 1–9, 11, 12, 13; rule 10 as refusal; the suspend and reinstate buttons; REST, GraphQL, UI. The enforcement path is the documented `pre_save`/`AbortRequest` pattern; its acceptance tests (REST create, update, delete, bulk delete; a UI edit; a CSV import; a cascaded delete) are written first.
**Later:** pre-approved grants (`ApprovalGrant`: a named approver, one scope rule, an expiry, single use) so that rule 10 can allow an approved write; rule 14 as a computed report; an import from a SPIFFE registration list; a check of OAuth audience claims through an optional gateway integration; a monthly confirmation task (a plugin system job, see OPL-07) that asks the responsible contact to confirm each active agent.

## Design risks

1. **The enforcement path is read, not yet executed.** The hook, the 400 answers and the token on the request are confirmed in the 4.7.6 source (see above). What remains is behaviour under load and on every write path; the acceptance tests decide it (open question Q3). If a path does not carry `auth`, that path is listed as not enforced, not silently allowed.
2. **Writes outside a request are not seen.** Scripts, management commands, jobs (including REST bulk calls a client asks NetBox to run in the background) and event-rule actions have no `current_request`. Rule 13 covers the agent's own user only inside a request. State this to operators. Whether the background bulk jobs can be enforced at all is open question Q4.
3. **Bulk in one call.** Rule 11 counts per request; an agent can make many requests. The run-level maximum is only a flag in the ledger.
4. **Reads are not controlled.** The scope limits writes. Reading NetBox stays the job of `ObjectPermission`; an agent that exfiltrates data through reads is not stopped here.
5. **Passthrough tokens.** In `user_token_forwarded` mode the agent is invisible to NetBox. Whether a given MCP server's optional passthrough setting is the passthrough the MCP specification forbids ("MUST NOT accept or transit any other tokens") is not known for any specific server (open question Q7).
6. **Drafts move.** AIMS is an Informational draft that expires 6 May 2027, and the OTel attributes are in `development`. The plugin therefore stores identifiers as free text.
7. **Overlap with NetBox Labs.** If NetBox Agents or Platform MCP gain per-agent scopes on the Community edition, most of this plugin is redundant. The unique parts would be the register of responsible contacts, expiry and credential policy. The product facts are open question Q2.
8. **Autonomy scale.** The 0–4 scale is the plugin's own. Operators may prefer to leave it out; it is informational and enforces nothing (open question Q1).
9. **Disabling tokens on suspension.** Rule 12 changes core objects (`users.Token`) outside the plugin's own tables, through the same change-logged save path. Whether the plugin may do this is open question Q6.
10. **A NetBox token is a static API key.** AIMS §7 calls static API keys an antipattern for agent identity. The registry reduces the harm (mandatory expiry, lifetime cap, source networks, v2 storage, suspension) but does not make NetBox tokens short-lived credentials in the AIMS sense.
11. **Cost of receivers on every save.** The receivers run for every model save in NetBox; the early return for requests without a bound token must stay cheap (one attribute read and a per-request cache). Not measured (open question Q5).

## Sources

Fetched on 21 December 2026:

- <https://modelcontextprotocol.io/specification/2026-07-28/basic/authorization>
- <https://modelcontextprotocol.io/specification/2026-07-28/server/tools>
- <https://raw.githubusercontent.com/modelcontextprotocol/modelcontextprotocol/main/schema/2026-07-28/schema.ts> (`ToolAnnotations`)
- <https://datatracker.ietf.org/doc/html/draft-ietf-wimse-aims>
- <https://raw.githubusercontent.com/open-telemetry/semantic-conventions-genai/main/model/gen-ai/registry.yaml>
- <https://genai.owasp.org/2025/12/09/owasp-top-10-for-agentic-applications-the-benchmark-for-agentic-security-in-the-age-of-autonomous-ai/>

Read in the NetBox 4.7.6 source code: the files and lines cited above, and `docs/plugins/development/{exceptions,models,index}.md`.

Not checked against primary pages: NetBox Labs documents on NetBox Agents, Platform MCP and Copilot (open question Q2).

## Open questions

Q1. Does the 0–4 `autonomy_level` scale map to any industry autonomy scale? No mapping is known. The scale is informational and enforces nothing, so operators may also leave it out. A published scale with matching definitions settles the mapping; otherwise the field stays the plugin's own.

Q2. What do NetBox Labs' NetBox Agents (public preview on NetBox Cloud), Platform MCP Server and Copilot actually offer today? The competition statement in the Problem section rests on documents that have not been checked against primary pages. Reading the current NetBox Labs documentation settles whether per-agent scopes exist on the Community edition and how much of this plugin overlaps.

Q3. Does the enforcement path work end to end on every write path? The receivers on `pre_save`, `pre_delete` and `m2m_changed` must see the bound token as `auth` on the request for REST create, update, delete and bulk operations, and a cascaded delete must raise inside the same transaction in the UI bulk delete view. This has been read in the 4.7.6 source and not run. The acceptance tests written first (REST create, update, delete, bulk delete; a UI edit; a CSV import; a cascaded delete) settle it; a path that does not carry `auth` is listed as not enforced.

Q4. Can the REST background bulk jobs (`netbox/jobs.py:414-424`) be enforced at all? They run outside the request and have no `current_request`. A test of a background bulk call by an agent token settles whether the request context or the job's data allows the agent to be identified; if not, the limit is documented for operators.

Q5. What does running a receiver on every model save cost? The early return for requests without a bound token must stay cheap (one attribute read and a per-request cache); this has not been measured. A benchmark of bulk saves with and without the receivers settles it.

Q6. May the plugin set `enabled` to false on bound `users.Token` rows when an agent is suspended or retired (rule 12)? It changes core objects outside the plugin's own tables, through the same change-logged save path. A decision of the project maintainers settles it; if the answer is no, rule 12 becomes a warning and suspension relies on the receivers' scope refusal alone.

Q7. Is any specific MCP server's optional passthrough setting the passthrough that the MCP specification forbids ("MUST NOT accept or transit any other tokens")? It matters for the `user_token_forwarded` credential mode. Reading the documentation and behaviour of the MCP servers in use settles it for each server.
