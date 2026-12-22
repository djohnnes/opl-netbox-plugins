# OPL-11. MCP server inventory (`netbox-mcp-inventory`)

- Package: `netbox-mcp-inventory`
- Status: Proposal; nothing is built
- NetBox: 4.7.6

## Problem

The Model Context Protocol (MCP) is the common way for AI agents to call tools. Organisations now run many MCP servers: some started on a laptop or in a container (reached over standard input and output), some hosted and reached over HTTP. Nobody can answer the basic questions: *which MCP servers exist, who owns them, where do they run, which backend systems can they reach, how do clients authenticate to them, and which version is deployed?* A security team asking "which servers can write to production?" must today search chat threads and repositories.

The official MCP Registry is the natural home for server descriptions, but it is the wrong place for an internal estate. It is "the official centralized metadata repository for publicly accessible MCP servers", it "**does not** support private servers", and its codebase "is **not** designed for self-hosting". For private servers it recommends that operators "host your own private MCP registry and add them there". This plugin makes NetBox that private record. It uses the registry's own `server.json` format for the description of a server, and adds what only an infrastructure source of truth knows: the host, the network path, the site, the tenant, the owner, the exposed systems and the authentication mode.

## Standards

Dates are those of the pages read on 21 December 2026.

- **MCP Registry `server.json`**, schema `https://static.modelcontextprotocol.io/schemas/2025-12-11/server.schema.json` (read for every constraint below). The registry "is currently in preview. Breaking changes or data resets may occur before general availability." The registry's `about` page links the `draft` schema in its GitHub repository; for the fields this plugin models, the draft differs from 2025-12-11 only in adding `cargo` to the `registryType` examples and a 255-character limit on a package's `version`. The plugin stores the schema version of each record.
- **MCP Registry package types guide**: the supported registries and `registryType` values `npm`, `pypi`, `nuget`, `cargo`, `oci`, `mcpb`; `fileSha256` "MUST" be present for MCPB packages; an OCI package names its tag or digest inside `identifier`.
- **MCP specification, revision 2026-07-28** (the newest; authorization page and changelog read 21 December 2026):
  - "Authorization is **OPTIONAL** for MCP implementations"; implementations using an STDIO transport "SHOULD NOT follow this specification, and instead retrieve credentials from the environment";
  - it is based on the OAuth 2.1 draft `draft-ietf-oauth-v2-1-13`; MCP servers "MUST implement OAuth 2.0 Protected Resource Metadata (RFC9728)"; clients MUST send the RFC 8707 `resource` parameter, set to the server's canonical URI, in authorization and token requests; servers MUST validate that tokens were issued for them as audience and "MUST NOT accept or transit any other tokens";
  - authorization servers SHOULD include the RFC 9207 `iss` parameter;
  - Dynamic Client Registration (RFC 7591) is deprecated in favour of Client ID Metadata Documents, which clients and authorization servers SHOULD support;
  - the revision removes protocol sessions and the `initialize` handshake (MCP is stateless) and adds `server/discover`, which servers MUST implement;
  - the HTTP+SSE transport is reclassified as Deprecated; migrate to Streamable HTTP.
- **RFC 8707** (February 2020), Section 2: the `resource` value "MUST be an absolute URI", "MUST NOT include a fragment component" and "SHOULD NOT include a query component".
- **MCP tools specification** (2025-11-25; not checked again): clients must treat tool annotations as untrusted unless the server is trusted. The annotation names (for example `readOnlyHint`) were not checked in a schema file (open question Q1) and are not modelled.
- **NetBox 4.7.6** (code read in the NetBox 4.7.6 source, paths relative to the `netbox/` folder of the source tree):
  - plugin models extend `NetBoxModel` (`netbox/models/__init__.py:134`);
  - contact assignments need `ContactsMixin` on the model (`netbox/models/features.py:423`); a `tenancy.ContactAssignment` holds the object through a ContentType and `object_id` and has a `role` (`tenancy/models/contacts.py:130-145`);
  - `ipam.Service` takes its parent through `parent_object_type` and `parent_object_id` (`ipam/models/services.py:162-171`), limited to `dcim.Device`, `ipam.FHRPGroup` and `virtualization.VirtualMachine` (`ipam/constants.py:85-89`), and has no tenant field;
  - NetBox's own `PrimaryModel` adds a field named `owner` (FK to `users.Owner`, `netbox/models/mixins.py:15-25`); the plugin therefore names no field `owner`.
  - Other core models used: `dcim.Site`, `ipam.IPAddress`, `virtualization.Cluster`, `tenancy.Tenant`, `tenancy.Contact`.

## Data model

All models extend `NetBoxModel`; `McpServer` and `McpDeployment` also use `ContactsMixin`. Every generic relation is a `ContentType` foreign key plus a positive big integer object id. Fields marked *(schema)* mirror the 2025-12-11 `server.json` schema, so a record can be exported and validated; JSON names are given where they differ. Fields marked *(plugin)* are the plugin's own and are never written to an exported `server.json`.

**McpServer**: one description of one server version.

- `name` *(schema)*: required, 3 to 200 characters, pattern `^[a-zA-Z0-9.-]+/[a-zA-Z0-9._-]+$` (so exactly one slash). The registry's names "follow a reverse DNS format (like `io.github.username/server` or `com.example/server`)" enforced by namespace verification when publishing; the schema pattern does not itself require reverse-DNS form.
- `title` *(schema)*: optional, 1 to 100 characters.
- `description` *(schema)*: required, 1 to 100 characters.
- `version` *(schema)*: required, at most 255 characters, no pattern in the schema; the schema's description rejects version ranges, which the plugin enforces (rule 2).
- `repository_url`, `repository_source`, `repository_subfolder`, `repository_id` *(schema `repository`)*: optional object; when present, `url` (a URI) and `source` are required.
- `website_url` *(schema `websiteUrl`)*: optional URI.
- `registry_meta` *(schema `_meta`)*: optional JSON object. The schema defines only the key `io.modelcontextprotocol.registry/publisher-provided` (an open object). Whether other keys must be reverse-DNS namespaced is not stated in the schema (open question Q2).
- `schema_version` *(plugin)*: the `$schema` date the record was last validated against (for example `2025-12-11`).
- `origin` *(plugin)*: choice `internal` (made here) or `mirrored` (copied from a public registry).
- `source_url` *(plugin)*: for mirrored records, the registry entry it came from.
- `status` *(plugin)*: choice `planned`, `active`, `deprecated`, `retired`.
- `is_current` *(plugin)*: boolean.
- `tenant`: optional FK to `tenancy.Tenant`.
- Contacts: through NetBox contact assignments; the role that counts as owner is named by the plugin setting `OWNER_CONTACT_ROLE` (default slug `owner`).
- `supported_protocol_revisions` *(plugin)*: list of MCP revision dates the server states it supports (for example `2025-11-25`, `2026-07-28`).
- `data_sensitivity` *(plugin)*: choice from the operator's own scale (plugin setting), the highest classification of data the server can return.

**McpPackage** *(schema `packages[]`)*: a way to run the server locally.

- `server`: FK (CASCADE).
- `registry_type` *(`registryType`)*: required. The schema accepts any string; the plugin offers `npm`, `pypi`, `nuget`, `cargo`, `oci`, `mcpb` (the package types guide) and `other`.
- `registry_base_url` *(`registryBaseUrl`)*: optional URI.
- `identifier`: required (a package name, an OCI reference `registry/namespace/repository:tag`, or for MCPB a download URL).
- `version`: optional; when set, at least 1 character, not `latest` (schema) and not a range (plugin, after the schema's description).
- `transport_type`: required; `stdio`, `streamable-http` or `sse`.
- `transport_url`: required for `streamable-http` and `sse`, pattern `^https?://[^\s]+$`; empty for `stdio` (the schema's stdio transport has only `type`).
- `runtime_hint` *(`runtimeHint`)*: optional text; the schema's examples are `npx`, `uvx`, `docker`, `dnx`.
- `runtime_arguments`, `package_arguments`: JSON lists of arguments. Each is `positional` (needs `value` or `valueHint`) or `named` (needs `name`, such as `--port`), with `isRepeated` and the input fields below. Validated against the schema's `Argument` definition, not modelled as rows.
- `file_sha256` *(`fileSha256`)*: pattern `^[a-f0-9]{64}$`; required by the plugin for `mcpb`, as the package types guide requires.

**McpRemote** *(schema `remotes[]`)*: a hosted endpoint of the server.

- `server`: FK (CASCADE).
- `type`: required; `streamable-http` or `sse` (the schema allows no other).
- `url`: required; may contain `{variable}` placeholders. Whether a remote's URL carries the same `^https?://` pattern as a package transport's was not read in the schema (open question Q3); the plugin applies it.
- `variables`: JSON map of template variables, each an input as below.

**McpInput** *(schema `environmentVariables[]` and `headers[]`, the `KeyValueInput` type)*: an environment variable of a package, or a header of a remote or of a package whose transport is HTTP.

- `package` or `remote`: exactly one FK is set.
- `kind`: choice `environment_variable` or `header`.
- `name`: required.
- `description`, `is_required` (default false), `is_secret` (default false), `default`, `value`, `choices` (list of strings), `placeholder`, `format` (choice `string`, `number`, `boolean`, `filepath`; default `string`), `variables` (JSON).
- `secret_reference` *(plugin)*: the **name** of a secret in the operator's vault or secret manager. The plugin never stores a secret value.

**McpDeployment** *(plugin)*: where one server version really runs.

- `server`: FK (PROTECT); optional `package` or `remote` FK it realises, which must belong to the same server.
- `environment`: choice `development`, `test`, `production`.
- `status`: choice `planned`, `running`, `stopped`, `retired`.
- `site`: optional FK to `dcim.Site`.
- `cluster`: optional FK to `virtualization.Cluster`.
- `service`: optional FK to `ipam.Service`, the listening endpoint; its parent is a device, VM or FHRP group and its addresses are `ipam.IPAddress` rows, so the network path is a NetBox fact.
- `endpoint_url`: optional URL clients use.
- `tenant`: optional FK; owner through contact assignments as on the server.
- `auth_mode`: choice `none`, `oauth`, `static_credential_header`, `mutual_tls`, `network_restricted_only`, `stdio_local`, `other`. The names are the plugin's own, not MCP terms.
- `resource_identifier`: the canonical URI clients put in the RFC 8707 `resource` parameter; required for `oauth`.
- `protected_resource_metadata_url`: the RFC 9728 metadata URL; required for `oauth`.
- `authorization_server_issuer`: optional URL.
- `risk_accepted_by` (text), `risk_accepted_on` (date), `risk_reason` (text): together the recorded acceptance rule 8 asks for.
- `last_verified`: optional date, set by an import or by hand.

**McpExposedSystem** *(plugin)*: a backend the deployment can reach.

- `deployment`: FK (CASCADE).
- `name`; `kind`: choice `database`, `api`, `file_store`, `saas`, `infrastructure_controller`, `other`.
- `access_level`: choice `read`, `write`, `administer`.
- `target_type` (FK to `ContentType`, limited to `dcim.device`, `virtualization.virtualmachine`, `ipam.service`, `virtualization.cluster`) and `target_id`: optional generic relation.

**McpToolGrant** *(plugin, later)*: links a server to an agent record of the agent authority registry (OPL-06, `netbox-agent-registry`), naming the tools that agent may call. Tool names are free text; annotation hints are not modelled.

## Rules enforced on save

Each rule is raised in the model's `clean()` so the form, REST API and CSV import give the same refusal.

1. **Name format.** `McpServer.name` is 3 to 200 characters and matches `^[a-zA-Z0-9.-]+/[a-zA-Z0-9._-]+$`.
2. **Text lengths and versions.** `description` is 1 to 100 characters; `title`, when set, 1 to 100; `version` at most 255 characters and not a range. A range is a version containing any of `^`, `~`, `>`, `<`, `=`, `*`, a space, or an `x`/`X` component (the schema description's examples `^1.2.3`, `~1.2.3`, `>=1.2.3`, `1.x`, `1.*`).
3. **Unique version.** (`name`, `version`) is unique. At most one record per `name` has `is_current = true`.
4. **Internal namespaces.** An `internal` record's namespace (the part before the slash) is one of the namespaces in the plugin setting `INTERNAL_NAMESPACES`. A `mirrored` record has `source_url`. Reason: the registry's namespace verification does not apply to private servers, so the operator decides what counts as theirs. This is plugin policy, not the schema's. Whether internal servers should use reverse-DNS namespaces of the operator's domain, and who owns the `INTERNAL_NAMESPACES` list, are open (open question Q4).
5. **Package completeness.** `registry_type`, `identifier` and `transport_type` are set; `version`, when set, is not `latest` and not a range (as rule 2); `file_sha256` is set for `mcpb` and always matches `^[a-f0-9]{64}$` when set.
6. **Transport and URL.** `streamable-http` and `sse` need a URL matching `^https?://[^\s]+$` (`transport_url` on a package, `url` on a remote; open question Q3 for the remote); `stdio` has none. Every `{variable}` in a URL is declared in `variables` (plugin rule). A header input belongs to a remote or to a package with an HTTP transport; an environment variable belongs to a package.
7. **Secrets are references.** An input with `is_secret = true` has empty `default`, `value` and `choices`; it needs `secret_reference` before a deployment that uses its package or remote has status `running`. Any text field of an input that matches the plugin's secret patterns (private-key blocks, long high-entropy strings after a credential-like name) is refused. The patterns are plugin policy and can miss a short, low-entropy secret.
8. **Authentication is declared.** A `production` deployment reachable over a network (it has a `service`, or an `endpoint_url` whose host is not a loopback address) cannot have `auth_mode = none` unless `risk_accepted_by`, `risk_accepted_on` and `risk_reason` are all set. Reason: MCP leaves authorization optional, so an unauthenticated server is legal but must be a recorded decision. `stdio_local` is allowed only for a deployment whose package transport is `stdio`, and then `endpoint_url` and `service` are empty; this follows the specification's "SHOULD NOT" for STDIO.
9. **OAuth records its audience.** `auth_mode = oauth` requires `resource_identifier` and `protected_resource_metadata_url`. The identifier is an absolute URI without a fragment (RFC 8707 §2; a query is allowed but shown as a warning on the page, since the RFC says SHOULD NOT). The metadata URL uses `https` (plugin policy).
10. **Production is accountable.** A `production` deployment has a tenant, a contact assignment with the `OWNER_CONTACT_ROLE` role, a site, and a service or an endpoint URL. Because contact assignments are saved after the deployment, this rule is checked when the status is set to `running`, and a running production deployment's last owner assignment cannot be removed.
11. **Consistency with NetBox.** When a deployment has a `service` whose parent is a device or VM: `site`, when set, equals the parent's site and `tenant`, when set, equals the parent's tenant (where the parent has them); a `running` deployment's service parent does not have status `decommissioning` or `offline` (choice values in `dcim/choices.py` and `virtualization/choices.py`), checked at save only. A parent that is an FHRP group is not judged.
12. **Retirement.** A server with status `retired` has no deployment with status `planned` or `running`.
13. **Schema validity on import.** An imported `server.json` validates against the stored schema of the version its `$schema` names; an unknown schema version is refused with the list of known ones. The record keeps `schema_version`.
14. **Round trip.** Export of a server produces a `server.json` that validates against its own schema version and contains no plugin-only field.

## UI, API and integrations

- **Server page**: description, packages, remotes, deployments with their service, site and tenant, exposed systems, and the validation state of the `server.json`.
- **Tabs**: an "MCP servers" tab on `dcim.Device` and `virtualization.VirtualMachine` (through their services), `dcim.Site` and `tenancy.Tenant`.
- **Import and export**: `server.json` import (file or paste) and export. *(Later)* a mirror command that reads a registry listing through the registry's REST API and creates or updates `mirrored` records; whether public registry mirroring is wanted early is open (open question Q5). Publishing to the public registry is **not** done by the plugin; export produces the file the registry's publisher tool takes, only for servers the operator has chosen to make public.
- **Reports** *(later)*: servers without owner, production deployments with `auth_mode = none`, deployments using the deprecated `sse` transport, servers reaching `write` or `administer` systems, deployments not verified for a set number of days (a plugin setting).
- **REST and GraphQL**: all models, nested brief objects, filters by tenant, status, site, auth mode, access level, registry type; a REST action that validates a posted `server.json` without saving it.
- **Search and menu**: search index on name, title, identifier and endpoint URL; one menu group.
- **Not done**: the plugin does not run, probe or proxy MCP servers, does not call their tools, and does not store tokens or secret values.

## First version and later

**First version:** `McpServer`, `McpPackage`, `McpRemote`, `McpInput`, `McpDeployment`, `McpExposedSystem`; rules 1 to 14; `server.json` import, export and the validate action for schema 2025-12-11; the device, VM and site tabs.

**Later:** registry mirroring; icons; the reports; the tool-grant link to the agent authority registry (OPL-06, `netbox-agent-registry`), whose timing depends on that plugin (open question Q6); further schema versions as the registry publishes them; tool annotations once their names are checked (open question Q1).

## Design risks

1. **Registry in preview.** The registry warns of breaking changes or data resets before general availability. The schema date is stored per record, old schema files stay in the plugin, and importers accept only known versions. The draft schema already differs from 2025-12-11 in small ways (see Standards).
2. **Schema looser than the registry.** The 2025-12-11 schema accepts any `registryType` string, any `version` text and names without reverse-DNS form. The registry's further checks (namespace verification, MCPB URLs containing "mcp", OCI annotations) happen at publish time. Exports of records that use `other` or an internal namespace validate against the schema but will be refused by the public registry.
3. **Deprecated transport.** The registry schema still accepts `sse`, while MCP 2026-07-28 marks HTTP+SSE as Deprecated. The plugin records it and lists it in a report rather than refusing it, since existing servers use it.
4. **Overlap with NetBox Labs.** Labs' Platform MCP server runs inside NetBox Enterprise at `/mcp`, authenticates with the user's v2 API token and queries any object type, including plugin models (from Labs' documentation, which has not been checked again; open question Q7). The documentation read describes no inventory of MCP servers or agents. Risk: Labs may add one; the plugin's use of the registry's open format keeps migration cheap. Direction matters: Labs' server lets agents read NetBox; this plugin records servers that agents use.
5. **Overlap with other projects.** `netbox-ai` (README read 21 December 2026: AGPL-3.0, NetBox 4.6) mentions no MCP object. The `netbox-mcp` project is described as intent only with no models; its contents have not been read (open question Q8). No code should be copied across licences. Absence is shown by reading READMEs only.
6. **Agent gateways.** Gateways such as agentgateway may keep their own server registries (not read; open question Q9). If the operator uses one, this plugin must either mirror it or declare itself the master; two masters drift.
7. **Secrets in the wrong place.** The heuristic of rule 7 is weak by nature. Defence in depth: no field is meant to hold a secret value; secret scanning of NetBox's database dumps and change log is the operator's task.
8. **Truth of `auth_mode`.** The mode is declared by a person; the plugin cannot see what the server really does. `last_verified` and an optional external probe (not included) are the only controls.
9. **Version drift of the protocol.** 2026-07-28 changed lifecycle and authorization details (stateless protocol, `server/discover`, Client ID Metadata Documents). `supported_protocol_revisions` needs updating whenever a new revision appears, and the OAuth 2.1 basis is still an IETF draft.
10. **Undecided points.** Internal namespaces and the owner of `INTERNAL_NAMESPACES` (Q4), whether public registry mirroring is wanted early (Q5) and whether the tool-grant link should wait for the agent authority registry (Q6) are listed under Open questions.

## Sources

- <https://static.modelcontextprotocol.io/schemas/2025-12-11/server.schema.json> (read 21 December 2026)
- <https://raw.githubusercontent.com/modelcontextprotocol/registry/main/docs/reference/server-json/draft/server.schema.json> (read 21 December 2026)
- <https://modelcontextprotocol.io/registry/about> (read 21 December 2026)
- <https://modelcontextprotocol.io/registry/package-types> (read 21 December 2026)
- <https://raw.githubusercontent.com/modelcontextprotocol/registry/main/docs/reference/server-json/generic-server-json.md> (not checked again; its content has not been checked)
- <https://github.com/modelcontextprotocol/registry> (preview launch 2025-09-08 and v0.1 API freeze 2025-10-24 as reported by a source that has not been checked again; open question Q10)
- <https://modelcontextprotocol.io/specification/2026-07-28/basic/authorization> (read 21 December 2026)
- <https://modelcontextprotocol.io/specification/2026-07-28/changelog> (read 21 December 2026)
- <https://www.rfc-editor.org/rfc/rfc8707.html> (read 21 December 2026)
- <https://modelcontextprotocol.io/specification/2025-11-25/server/tools> (not checked again; open question Q1)
- <https://netboxlabs.com/docs/enterprise/nbe-platform-mcp> (not checked again; open question Q7)
- The `netbox-ai` project README on GitHub (read 21 December 2026)
- The `netbox-mcp` project on GitHub (not checked again; open question Q8)
- NetBox 4.7.6 source: `netbox/models/__init__.py`, `netbox/models/features.py`, `netbox/models/mixins.py`, `tenancy/models/contacts.py`, `ipam/models/services.py`, `ipam/constants.py`, `dcim/choices.py`, `virtualization/choices.py`

## Open questions

Q1. What are the exact names of the MCP tool annotations (for example `readOnlyHint`)? They have not been checked in a schema file of the tools specification. Until they are, annotations are not modelled and the later annotation support cannot be specified.

Q2. Must keys inside the `_meta` object of `server.json` other than `io.modelcontextprotocol.registry/publisher-provided` be reverse-DNS namespaced? The schema does not state it; the registry's documentation or schema comments would settle whether `registry_meta` needs a key check.

Q3. Does the schema require the URL of a remote to match `^https?://[^\s]+$`, as it does for a package transport's URL? Reading the `remotes` definition of the schema settles whether rule 6 may apply that pattern to `McpRemote.url` or whether the plugin adds it as its own policy.

Q4. Should internal servers use reverse-DNS namespaces of the operator's domain, and who owns the `INTERNAL_NAMESPACES` list? The answer fixes the default of the setting and how rule 4 is worded for operators.

Q5. Is public registry mirroring wanted in an early release? It is a later item; the answer decides whether `origin = mirrored` and `source_url` need more than a manual import in the first versions.

Q6. Should the `McpToolGrant` link wait for the agent authority registry (OPL-06, `netbox-agent-registry`)? OPL-06 has to define the agent record the grant refers to before the model can be specified.

Q7. What exactly does NetBox Labs' Platform MCP server document, and does it include any inventory of MCP servers or agents? Its documentation has not been checked again; checking again it settles the overlap described in design risk 4.

Q8. Which models, if any, does the `netbox-mcp` project hold? Its contents have not been read; reading its source settles whether it overlaps this plugin.

Q9. Which registries do agent gateways such as agentgateway keep, and in what format? They have not been read; the answer decides whether the plugin should mirror a gateway's registry or declare itself the master.

Q10. When were the MCP Registry's preview launch and v0.1 API freeze (reported as 2025-09-08 and 2025-10-24)? The dates come from a source that has not been checked again; the registry's repository settles them. No field or rule depends on them.
