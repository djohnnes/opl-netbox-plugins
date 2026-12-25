# OPL-06. Agent authority registry (`netbox-agent-registry`)

- Package: `netbox-agent-registry`
- Status: Proposal; nothing is built
- NetBox: 4.7.6
- Requires no other plugin. The agent action ledger (OPL-07, `netbox-agent-ledger`) requires this one.

## Problem

An AI agent that writes to NetBox is a non-human identity. Today the only boundary around it is the NetBox API token and the `ObjectPermission` rules of the user behind it. NetBox does not record which agent a token belongs to, who is responsible for that agent, what it may touch, for how long, or whether it is suspended. The plugin adds one record per agent and a narrowing scope on top of NetBox's own permissions, and refuses the writes it can see that fall outside the scope; the section "What is not seen" names the others. The scope never widens what NetBox permissions already allow. OWASP lists Identity & Privilege Abuse (ASI03) and Tool Misuse (ASI02) among its ten agentic risks.

**Related products.** NetBox Labs documents NetBox Agents as a public preview for NetBox Cloud customers, with tool permissions that allow an action, require approval or block it. Its Platform MCP Server is available on NetBox Cloud, runs under the permissions of the API token that connects, and can work in a branch. This plugin runs on any self-hosted NetBox and keeps a register of agents that other plugins can query. It offers no conversation with an agent, no agent runtime and no diff review.

## Standards

A plugin cannot implement these standards. It stores their identifiers and applies their rules where NetBox can see them.

- **MCP authorization, specification revision 2026-07-28** (MCP = Model Context Protocol, the protocol by which an AI client calls tools on a server). Authorization is optional. A protected MCP server is an OAuth 2.1 resource server and must accept only tokens issued for itself ("Token Handling"). Clients send the RFC 8707 `resource` parameter with the canonical URI of the MCP server ("Resource Parameter Implementation"). A NetBox API token is not such an OAuth token, so the registry does not treat the two as the same thing.
- **MCP tools, revision 2026-07-28.** Clients must treat tool annotations as untrusted unless the server is trusted ("Data Types", "Tool"). The registry's `action_class` is therefore the operator's own classification and is never copied from `readOnlyHint`, `destructiveHint` or the other hints.
- **IETF `draft-ietf-wimse-aims-01`**, "AI Identity Management System", intended status Informational, dated 2 Nov 2026, expires 6 May 2027. It is a draft and may change.
  - §6: an agent has exactly one WIMSE identifier, which may be a SPIFFE ID (`spiffe://<trust-domain>/<path>`). The identifier of a retired agent is not given to another one.
  - §7: credentials carry an explicit expiry; static API keys are called an antipattern for agent identity.
  - §8: deprovisioning covers retirement and suspected compromise.
- **OpenTelemetry GenAI semantic conventions** (`gen_ai.agent.id`, `gen_ai.agent.name`, `gen_ai.agent.version`). All have stability `development`, so their names can change.
- **OWASP Top 10 for Agentic Applications**, published 9 Dec 2025: ASI02, ASI03 and ASI10 Rogue Agents. They explain why the rules exist; the plugin stores no OWASP value.

## Data model

The plugin has seven models. `Agent`, `AgentCredentialPolicy` and `AgentScope` extend NetBox's `PrimaryModel`, which adds `description`, `comments` and the optional `owner` to `NetBoxModel`. The others extend `NetBoxModel`. "Optional" text fields are blank by default, other optional fields are null.

### Agents and credentials

**Agent** (also takes `ContactsMixin`, so further contacts can be assigned)

- `name`: text, 100, required, unique. `slug`: slug, 100, required, unique.
- `status`: `draft`, `active`, `suspended` or `retired`. Default `draft`.
- `credential_mode`, required, default `dedicated_token`:
  - `dedicated_token`: the agent writes with NetBox tokens of its own service user. Only this mode can be enforced.
  - `user_token_forwarded`: the agent's requests arrive with the token of a human.
  - `oauth_gateway`: a gateway in front of NetBox authenticates the agent and writes with a credential of its own.
- `external_identifier`: text, 512; blank only in a draft; unique among non-blank values. It holds a WIMSE or SPIFFE identifier or, where the operator has none, any identifier of the operator's own. Its format is not checked, because the draft may change.
- `trust_domain`: text, 255, set by the plugin and not editable: for an identifier that begins with `spiffe://` the part up to the next `/`, otherwise blank.
- `responsible_contact`: FK to `tenancy.Contact`, `PROTECT`, optional in a draft.
- `tenant`: FK to `tenancy.Tenant`, `PROTECT`, optional in a draft.
- `user`: one-to-one to `users.User`, `PROTECT`, optional. The agent's own service user.
- `credential_policy`: FK to `AgentCredentialPolicy`, `PROTECT`, optional.
- `version` (50), `model_name` (100), `model_version` (100): optional text, the agent's own release label and the model it runs on.
- `otel_agent_name` (100), `otel_agent_id` (255): optional text, the values the agent sends as `gen_ai.agent.name` and `gen_ai.agent.id`.
- `mcp_resource_uri`: optional URL, the canonical URI of the MCP server the agent calls. It is documentation; the plugin validates no OAuth token.
- `activated_at`, `suspended_at`, `retired_at`: date and time, set by the plugin, not editable. `activated_at` keeps the first activation.
- `suspended_reason`: optional text.
- `last_confirmed`, `confirmation_requested`: date and time, set by the plugin, not editable (see "Confirmation").

**AgentCredentialPolicy**

- `name`: text, 100, required, unique.
- `max_token_lifetime_days`: integer, 1 or higher, required. A policy therefore always demands an expiry.
- `require_allowed_ips`: boolean, default false.
- `allow_write_tokens`: boolean, default true.
- `require_v2_token`: boolean, default true. A version 1 token is stored in clear in the database, a version 2 token only as a digest (`users/models/tokens.py`).

**AgentToken**: binds an existing NetBox token to an agent. The plugin creates no tokens and never reads, stores or returns a token's plaintext or digest. It shows a token by NetBox's own label, which is the public key of a version 2 token and the masked value of a version 1 token.

- `agent`: FK to `Agent`, `CASCADE`, required.
- `token`: one-to-one to `users.Token`, `CASCADE`, required. A deleted token takes its binding with it.
- `purpose`: text, 200, optional.

### Scopes

**ChangeWindow**

- `name`: text, 100, required, unique.
- `weekdays`: list of integers 0 to 6, 0 being Monday; at least one, no duplicates.
- `start_time`, `end_time`: times, required, not equal. An end before the start means that the window crosses midnight; it then belongs to the weekday on which it starts. The end itself is outside the window.
- `timezone`: text, 63, required, a time zone name known to Python's `zoneinfo`.

**AgentScope**: what one agent may do in one period. An agent may have several.

- `agent`: FK to `Agent`, `CASCADE`, required. `name`: text, 100, required, unique per agent.
- `status`: `active` or `disabled`. Default `active`.
- `valid_from`: date and time, default now. `expires`: date and time, required.
- `change_window`: FK to `ChangeWindow`, `PROTECT`, optional. Empty means at any time.
- `max_objects_per_request`: integer, 1 or higher, required.
- `max_objects_per_run`: integer, 1 or higher, optional. Empty means no limit. This plugin does not use it; the ledger does.
- `place_limit`: `anywhere` or `listed`, required, no default. `sites`: many-to-many to `dcim.Site`. `locations`: many-to-many to `dcim.Location`.
- `tenant_limit`: `any` or `listed`, required, no default. `tenants`: many-to-many to `tenancy.Tenant`.

The two limit fields exist because an empty list must not mean "no limit": when the only listed site is deleted from NetBox, the scope then allows nothing instead of everything.

**AgentScopeRule**: one object type and one verb inside a scope.

- `scope`: FK to `AgentScope`, `CASCADE`, required.
- `object_type`: FK to `contenttypes.ContentType`, `PROTECT`, required.
- `verb`: `add`, `change` or `delete`, required.
- `action_class`: `reversible`, `hard_to_reverse` or `destructive`, required, no default; chosen by the operator.
- `approval_required`: boolean, default false.
- Unique together: `scope`, `object_type`, `verb`.

Reads are not part of a scope, because the plugin cannot refuse them.

**ApprovalGrant**: a person's permission for one request under a rule that needs approval.

- `rule`: FK to `AgentScopeRule`, `PROTECT`, required.
- `object_id`: positive big integer, optional: the one object of the rule's type that may be changed or deleted.
- `max_objects`: integer, 1 or higher, default 1.
- `valid_until`: date and time, required.
- `reason`: text, 500, required.
- `approver`: FK to `users.User`, `PROTECT`. The form and the API set it to the user who creates the grant; it cannot be entered or changed.
- `used_at`: date and time, and `used_request_id`: UUID. Both are set by the plugin when the grant is used and are not editable.

## Rules enforced on save

Rules 1 to 11 sit in each model's `clean()`, so the UI form, CSV import and the REST API refuse the same input. The values that the plugin fills or empties (`trust_domain`, the times, `suspended_reason`, the approver) are set in `save()`, and `clean()` applies the same step first. Where a rule must also hold for a NetBox object or for a deletion, a signal receiver raises `AbortRequest`; the rule says so.

**Agents**

1. An agent is created as `draft`. The permitted changes of status are draft to active, active to suspended, suspended to active, and active or suspended to retired. A retired agent does not change status again.
2. An `active` or `suspended` agent has a `responsible_contact`, a `tenant` and an `external_identifier`. With `dedicated_token` it also has a `user` and a `credential_policy`, and it needs at least one bound token at the moment it becomes active. With the other modes these three do not apply: `user` and `credential_policy` are empty and no token is bound. The order of work is: create the draft, choose user and policy, bind tokens, activate.
3. `external_identifier`, `user` and `credential_mode` cannot change once the agent has left `draft`, so that old records keep their meaning. In a draft, `user` and `credential_mode` cannot change while tokens are bound, and `credential_mode` cannot change while the agent has scopes.
4. Only a draft can be deleted. A receiver on `pre_delete` refuses any other agent. A retired agent therefore keeps its row, and the uniqueness of `external_identifier` prevents its reuse.
5. The agent's `user` has no usable password and is not a superuser. This is checked when the agent is saved. A `pre_save` receiver on `users.User` refuses an edit that would break it later.
6. Changing to `suspended` requires `suspended_reason` and sets `suspended_at`; changing to `retired` sets `retired_at`. Either change sets `enabled` to false on every token of the agent's `user`, bound or not, in the same transaction. NetBox keeps no change log for tokens, so the plugin adds a journal entry to the agent that names the disabled tokens. A return to `active` clears `suspended_at` and `suspended_reason`, whose old values stay in the change log, and does not enable the tokens; an operator does that afterwards.

**Tokens**

7. A bound token belongs to the agent's `user`, and the agent's mode is `dedicated_token`.
8. Every enabled bound token of an agent with a policy satisfies that policy: `expires` is set and is at most `max_token_lifetime_days` after `created`; with `require_allowed_ips` the token's `allowed_ips` is not empty; without `allow_write_tokens` its `write_enabled` is false; with `require_v2_token` its version is 2. This is checked when a token is bound, when the agent's policy is chosen and when the policy is changed; a policy change that an enabled token would fail is refused with the list of those tokens. A `pre_save` receiver on `users.Token` applies rules 7 and 8 to later edits of a bound token. It also refuses an enabled token, new or edited, for the user of a suspended or retired agent.

**Scopes and grants**

9. A scope belongs to an agent with `dedicated_token`, because in the other modes NetBox cannot tell the agent from the human or the gateway. `expires` is later than `valid_from`. `sites` and `locations` may be filled only with `place_limit` `listed`, and `tenants` only with `tenant_limit` `listed`. This last check sits in the form and the serializer, because many-to-many values are saved after the object; if it is bypassed the extra values have no effect.
10. A rule names an object type with NetBox's change logging that is not private to NetBox. It cannot name a type that rule 17 refuses in any case, or one that is exempt (see "Which writes are checked"). A rule with verb `delete` is `hard_to_reverse` or `destructive`. A `destructive` rule has `approval_required` set. The scope, object type and verb of a rule cannot change while it has grants.
11. A grant belongs to a rule with `approval_required`. Its approver is not the user of any agent. `valid_until` lies in the future when the grant is created. With `object_id`, the verb is not `add`, the object exists and `max_objects` is 1. A used grant cannot be changed, and a `pre_delete` receiver refuses its deletion. A rule or a scope that has grants cannot be deleted; a scope that is no longer wanted is disabled.

## Rules enforced on a write by an agent

The rules hold for the checked types named below.

12. **Who is writing.** A write in a request whose user is the `user` of an agent is a write by that agent. It is refused unless the agent is `active` and the request was authenticated with a token bound to it. A web session, or another token of the same user, is therefore refused. In a worker, where the token is not known, the agent must be `active` and have at least one enabled, unexpired bound token; both are read again at every checked write, so a suspension stops a job that is already running. Revoking one of several tokens does not.
13. **What is written.** The write needs a rule with its object type and verb in a scope of the agent that is `active`, whose period contains the present time and whose change window, if any, is open.
14. **Where.** With `place_limit` `listed`, the object is in one of the sites, or in or below one of the locations. With `tenant_limit` `listed`, its tenant is one of the tenants. A change must satisfy this with the stored values and with the new ones, so an agent can neither take an object out of its scope nor bring one in. The next section says how place and tenant are found.
15. **How many.** A scope admits at most `max_objects_per_request` different objects in one request. A bulk call is one request. The run of a script counts for itself, apart from the request that started it.
16. **Approval.** A rule with `approval_required` admits a write only with an unused, unexpired grant for that rule. The grant is used by that request: it admits up to `max_objects` objects of the rule in it, and nothing in any other request. In a worker no grant can be used, so a script or a background bulk call cannot write under such a rule.
17. **Refused whatever the scope says**, because the plugin cannot judge the effect:
    - creating, changing or deleting an object of this plugin or of the `users` app, except the agent's own `UserConfig` preferences and the `last_login` time that NetBox writes at a sign-in; an agent can thus not give itself a token, a permission, a scope or a grant;
    - creating, changing or deleting a custom field (`extras.customfield`), which writes to all objects of its types, or a script file (`core.ManagedFile` and its proxies);
    - changing the site of a location that holds child locations, racks, devices or power panels; changing the site or location of a rack that holds devices; changing the `scope` of a cluster that has virtual machines. NetBox moves the contents with queryset updates, without a signal or a change-log row (`dcim/signals.py`, `virtualization/signals.py`);
    - creating a `core.Job` that belongs to an object other than a script, for example a data source synchronisation or a branch merge, and creating a script job with a start time or an interval. A recurring job would reuse one request id for every run.

When several scopes fit, they are tried in order of name: first the rules without `approval_required`, then those with it. The first one with room admits the object, and the object counts for that scope only. When none admits it the write is refused with a message that names the agent, the object type, the verb and, for each scope considered, the rule number that failed.

A refusal undoes everything written in the same database transaction. NetBox's REST views and generic UI views put one object or one bulk call in one transaction, and a script run in one. A script that catches the refusal and goes on keeps what it wrote before.

Four conditions are shown and not refused, because they arise with time or outside the plugin:

- **No usable scope:** an active agent without a scope that is active and current.
- **Unbacked rule:** no enabled `ObjectPermission` gives the agent's user the rule's verb on the object type, directly, through a group or through `DEFAULT_PERMISSIONS`. The rule then has no effect, because NetBox's own permission check still runs. Constraints on a permission are not evaluated.
- **No enabled token:** an active agent whose bound tokens are all disabled, expired or deleted.
- **Unbound token:** the agent's user has an enabled token that is not bound. It cannot write, but it can read, and no policy applies to it.

### Which writes are checked

- **Checked types:** every model with NetBox's `change_logging` feature that is not marked private (`_netbox_private`).
- **Also checked, without a change log of their own:** the types of the `users` app, `core.ManagedFile` and the creation of a `core.Job`, for rule 17.
- **Jobs:** creating a job that rule 17 allows needs rule 12 only. The writes of a script and of a background bulk call are checked when it runs.
- **Exempt types:** a model class with the attribute `agent_scope_exempt = True` is not checked at all. It is meant for plugins that record what agents do, such as the ledger, and is documented for plugin authors. NetBox's object permissions still apply.
- **Everything else** is not checked, for example bookmarks and notifications.

One action can write several objects, and each needs its rule. Creating a device also creates the interfaces and other components of its device type (`add` on each component type). Deleting it removes them (`delete` on each) together with its journal entries, contact assignments and other attached objects that have a change log (`delete` on each type), and clears most references to it (`change` on the referring type). Connecting a cable needs `add` on `dcim.cable` and `dcim.cabletermination` and `change` on the type of each end, for example `dcim.interface`, and each end must pass the place and tenant limits; removing it needs `delete` and `change` in the same way. Creating a wireless link needs `change` on `dcim.interface` as well. Installing a module in a way that adopts existing components, or moving a module, needs `change` on the type of every component that goes with it. A site, location or tenant that any scope lists cannot be deleted by an agent, because NetBox would remove it from that scope and rule 17 refuses this. Further writes to an object that the same request created count as part of its creation.

### How place and tenant are found

The first line that applies is used:

| Object | Place | Tenant |
| --- | --- | --- |
| A site, a location or a tenant itself | the site; the location with its site | the tenant itself, otherwise its `tenant` field |
| Has a `site` or `location` field | those fields | its `tenant` field |
| Has NetBox's `scope` field (prefix, cluster and others) | the scope, when it is a site or a location | its `tenant` field |
| Has a `device` or `virtual_machine` field | those of the device or virtual machine | its own `tenant` field if it has one, otherwise that of the device or virtual machine |
| Anything else | none | its `tenant` field if it has one |

An object without a place fails `listed` places, and one without a tenant fails `listed` tenants. IP addresses, cables and their terminations, journal entries and contact assignments, for example, have no place field in NetBox, so an agent that manages them needs a scope with `place_limit` `anywhere` for them. A region or site group as `scope` counts as no place, because it is wider than any listed site.

### How enforcement works

These points were read in the NetBox 4.7.6 source code.

- **The hook.** NetBox's plugin documentation describes a `pre_save` receiver that raises `AbortRequest` (`docs/plugins/development/exceptions.md`). The plugin connects receivers for `pre_save`, `pre_delete`, `m2m_changed` (`pre_add`, `pre_remove` and `pre_clear`, checked as `change`) and `post_save`. The last one is needed because NetBox creates device components with `bulk_create()` and sends only `post_save` for them (`dcim/models/devices.py`, `_instantiate_components`), and does the same after a `bulk_update()` when a module adopts or moves components (`dcim/models/modules.py`, `module_moves.py`). The receiver checks every object, created or changed, that `pre_save` did not see. For a changed one it checks the new place and tenant; the old ones are those of the device the module came from, which the check of the module itself has already judged.
- **The answer.** A single REST write answers 400 with the message, a bulk write lists it per object with 400 and is rolled back as a whole, and the UI shows it.
- **The request.** `netbox.context.current_request` holds the request while it is processed (`netbox/context_managers.py`). Its `user` is the authenticated user, also under token authentication, because Django REST framework writes both `user` and `auth` back to the Django request (`rest_framework/request.py`).
- **Bulk calls in the background.** `?background=true` runs the same view method in a worker (`netbox/jobs.py`, `AsyncAPIJob`). The worker sets `current_request` to a rebuilt request with the user and the original request id but without the token. The writes are therefore checked by the user, with the worker's part of rule 12.
- **Scripts.** A script run by an agent, and a script that an event rule starts because of an agent's write, get a copy of the request with the same user and id (`extras/jobs.py`, `extras/event_rules.py`). Their writes are checked in the same way. An event-rule script that should write more than the agent may needs its own rules in the agent's scope.
- **Telling the two apart.** In a normal request `current_request` is Django's own request, and the plugin reads the token with `getattr(request, "auth", None)`. In a worker it is a REST framework `Request` or a `NetBoxFakeRequest`; there the plugin must not read `auth`, because on a REST framework request without authentication that read starts a new authentication, which fails and replaces the user with the anonymous one.
- **Requests that are not from a client.** The plugin's own middleware marks every request that NetBox serves. A Django request in `current_request` without the mark was made up by code. `netbox-branching` does this when it merges or reverts a branch: it replays each change with a made-up request under the user who made the change. Such writes are not judged, because they were judged when they were made in the branch, and the person who merges decides now. An agent cannot start a merge or a revert (rule 17). Other code that sets a made-up Django request under an agent's user is not checked either.
- **Order and cost.** A receiver first looks at the model class, then at `current_request`, then at the agent of the user. The agent is looked up once per request, in a worker at every checked write, and kept on the request object together with the admitted objects. A request that is not by an agent costs one additional query, at its first checked write.
- **Using a grant.** The grant row is locked with `select_for_update()` in the transaction of the write and marked with a query update, which sends no signal. When the write is rolled back, the grant is unused again.
- **Branches.** With the `netbox-branching` plugin, a request in a branch reads and writes the branch's copy of most change-logged models. A copied registry would go on using an agent or a scope as it was when the branch was made. When that plugin is installed, this one therefore registers a branching resolver (`register_branching_resolver`) that keeps its own models in the main schema. The checks then apply in a branch as they do outside it. A grant used in a branch is marked in the main schema, so it stays used even when the write in the branch is rolled back. Deleting a listed site in a branch removes it from the scope in the main schema at once, which can only narrow the scope.
- **What other plugins can read.** The plugin sets `agent_registry` on the object in `current_request`, with `agent_id`, `refused` (boolean), `message` and `action_class` (the highest class of the rules that admitted a write, or of the rule that lacked a grant; empty when no rule applied) and `job_started` (true when the request created a script job).

### What is not seen

The operator documentation repeats this list.

- **Writes with no request:** management commands, scripts started on the command line, system jobs, and jobs that belong to no object and do not set `current_request`, as other plugins may have.
- **Writes without a signal,** such as `QuerySet.update()` in a script or in another plugin.
- **What NetBox itself changes without a signal inside a permitted write.** The moves of contents are refused by rule 17. The rest is not judged and has no change-log row: an interface's primary MAC address is cleared when that address is deleted, a device bay is emptied when its installed device is deleted, both interfaces lose their wireless link when the link is deleted, channel subinterfaces follow the cable of their parent, and computed values such as the disk size of a virtual machine or the counters of a prefix are updated. The components of a device follow it to a new site.
- **Reads,** including those of a draft or of an unbound token.

NetBox's GraphQL API has no mutations in 4.7.6, so nothing can be written through it.

## UI, API and integrations

- **Standard views** (list, detail, add, edit, delete, bulk edit and bulk delete) for every model, within the rules above. Token bindings and grants have no bulk edit. REST under `/api/plugins/agent-registry/`, GraphQL, filter sets (status, responsible contact, tenant, trust domain, expiry before a date), a search index on name, external identifier and description, and a menu "Agents".
- **CSV import** for agents (status `draft` only), policies, change windows, scopes and scope rules. Related objects are named by name or slug, object types as `app_label.model`, and lists are comma-separated. Token bindings and grants have no import: a binding is made by hand, and a grant is one person's decision.
- **Service user:** NetBox demands a password whenever a user is created in the UI or by REST. The action "Prepare service user" on a draft agent without a user therefore creates the user `agent-<slug>` with no usable password, or takes an existing user named in the request and removes that user's password; it then sets the agent's `user`. It needs the permission to add or change users, and refuses a superuser, the acting user's own account, a user of another agent and, when creating, a user name that exists. The same action exists in the REST API.
- **Agent page:** status, contact, bound tokens with version, expiry and last use, scopes with their rules, the four conditions above, and the buttons Activate, Suspend (asks for the reason), Reinstate, Retire and Confirm. Each button has a REST action with the same checks; each needs the `change` permission on the agent.
- **Approvals:** the scope page has "Grant approval" for each rule that needs one, and lists open, used and expired grants.
- **Expiring soon:** a list of bound tokens and scopes that expire within `expiry_warning_days`, and of enabled bound tokens that were not used for that many days or never.
- **Confirmation:** an active agent is due when `last_confirmed` is older than `confirmation_interval_days`. Activation and the action Confirm set `last_confirmed` and clear `confirmation_requested`. A list shows the agents that are due. With `confirmation_mail` on, a daily system job sends one e-mail through NetBox's mail settings to each responsible contact with an address, listing the due agents whose `confirmation_requested` is empty or older than the interval, and sets that field. A failed or impossible mail is written to the job log, leaves the field unchanged and is tried again the next day. An unconfirmed agent is not suspended.
- **User tab:** a tab "Agent" on the page of a `users.User` that belongs to an agent.
- **Event rules and webhooks** work as for any NetBox object, so a suspension can notify a chat channel.

| Setting | Default | Meaning |
| --- | --- | --- |
| `expiry_warning_days` | 14 | period of the "Expiring soon" list |
| `confirmation_interval_days` | 30 | period between confirmations; 0 turns them off |
| `confirmation_mail` | false | send the e-mails |

## Design risks

- The enforcement path was read in the source and has not been run. The tests that decide it are a REST create, update and delete, a bulk call with and without `background=true`, a script, a suspension while a job runs, a refused UI edit, a device with components, a module that adopts and one that moves, a cable, a rack and a location with contents, a cascaded delete, and the merge and revert of a branch.
- Reads are not controlled. An agent that copies data out through reads is not stopped here; that stays the job of NetBox's object permissions.
- The per-request limit does not stop an agent that sends many requests. The ledger reports a run that goes above `max_objects_per_run`.
- A NetBox token is a static API key, which the AIMS draft calls an antipattern. Expiry, lifetime, source networks and suspension limit the harm; they do not make it a short-lived credential.
- An agent with a forwarded human token cannot be told from the human. The public NetBox MCP server has such an option (`TOKEN_PASSTHROUGH`). Whether it, or that of another server, conflicts with the MCP rule on foreign tokens is for its operator to judge; the plugin only records the mode.
- Single sign-on can sign in a user without a password. Rule 12 still refuses that user's writes.
- The receivers run on every save in NetBox. The added time has not been measured.
- Overlap with NetBox Labs would grow if NetBox Agents or the Platform MCP Server were offered on self-hosted NetBox with scopes per agent. Their documents describe permissions for an agent; limits by place, tenant or time were not found in them.
- Left out: a scale of autonomy levels, because it would enforce nothing and the scopes already state what an agent may do alone; an import of SPIFFE registrations, because no documented exchange file for them is known to this design and the CSV import covers the need; a check of OAuth audiences, which belongs to a gateway in front of NetBox.

## Sources

Read on 21 December 2026:

- <https://modelcontextprotocol.io/specification/2026-07-28/basic/authorization>
- <https://modelcontextprotocol.io/specification/2026-07-28/server/tools>
- <https://raw.githubusercontent.com/modelcontextprotocol/modelcontextprotocol/main/schema/2026-07-28/schema.ts> (`ToolAnnotations`)
- <https://datatracker.ietf.org/doc/html/draft-ietf-wimse-aims> (revision -01)
- <https://raw.githubusercontent.com/open-telemetry/semantic-conventions-genai/main/model/gen-ai/registry.yaml>
- <https://genai.owasp.org/2025/12/09/owasp-top-10-for-agentic-applications-the-benchmark-for-agentic-security-in-the-age-of-autonomous-ai/>
- NetBox 4.7.6 source code: `docs/plugins/development/` (`exceptions.md`, `models.md`, `index.md`).

Read on 25 December 2026:

- NetBox 4.7.6 source code: `netbox/middleware.py`, `netbox/context_managers.py`, `netbox/jobs.py`, `netbox/api/authentication.py`, `netbox/api/viewsets/`, `core/signals.py`, `core/models/change_logging.py`, `users/models/tokens.py`, `core/models/jobs.py`, `dcim/signals.py`, `virtualization/signals.py`, `wireless/signals.py`, `ipam/signals.py`, and parts of `dcim/models/`, `extras/jobs.py`, `extras/event_rules.py`, `users/forms/` and `users/api/`; Django REST framework `request.py` as installed with it.
- `draft-ietf-wimse-aims-01`, section 6.
- <https://netboxlabs.com/docs/agents/>, <https://netboxlabs.com/docs/platform-mcp/> and <https://netboxlabs.com/docs/copilot/>
- <https://raw.githubusercontent.com/netboxlabs/netbox-mcp-server/main/README.md>
- `netbox-branching` source code, version 1.2.5: `database.py`, `utilities.py`, `constants.py`, `middleware.py`, `models/branches.py`, `models/changes.py` and `merge_strategies/` at <https://github.com/netboxlabs/netbox-branching>.
