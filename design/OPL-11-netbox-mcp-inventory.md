# OPL-11. MCP server inventory (`netbox-mcp-inventory`)

- Package: `netbox-mcp-inventory`
- Status: Proposal; nothing is built
- NetBox: 4.7.6

## Problem

The Model Context Protocol (MCP) is the common way for AI agents to call tools. Organisations now run many MCP servers: some started on a laptop or in a container (reached over standard input and output), some hosted and reached over HTTP. Nobody can answer the basic questions: *which MCP servers exist, who owns them, where do they run, which backend systems can they reach, how do clients authenticate to them, and which version is deployed?* A security team asking "which servers can write to production?" must today search chat threads and repositories.

The official MCP Registry is the natural home for server descriptions, but it is the wrong place for an internal estate. It "**does not** support private servers", and its operators advise keeping those in a private registry. This plugin makes NetBox that private record. It uses the registry's own `server.json` format for the description of a server, and adds what only an infrastructure source of truth knows: the host, the network path, the site, the tenant, the owner, the exposed systems and the authentication mode.

## Standards

- **MCP Registry `server.json`**, schema 2025-12-11. Every field marked *(schema)* below comes from it. The schemas 2025-10-11 and 2025-10-17 have the same fields; they differ only in the check of transport URLs and in not defining the `variables` of a remote. The unreleased draft also allows a URL that begins with a variable, limits a package version to 255 characters and adds `cargo` to the examples.
- **MCP Registry package types**: `npm`, `pypi`, `nuget`, `cargo`, `oci` and `mcpb`. An MCPB package must carry `fileSha256`; an OCI package names its tag or digest inside `identifier`.
- **MCP Registry REST API v0.1**: reading needs no authentication. The plugin only reads. Other registries may implement the same interface.
- **MCP specification, revision 2026-07-28**:
  - authorization is optional; an implementation on the stdio transport SHOULD NOT follow the authorization specification and takes its credentials from the environment;
  - an HTTP server with authorization MUST implement OAuth 2.0 Protected Resource Metadata (RFC 9728), and clients MUST send the RFC 8707 `resource` parameter holding the server's canonical URI;
  - the HTTP+SSE transport is Deprecated in favour of Streamable HTTP;
  - tool annotations (`title`, `readOnlyHint`, `destructiveHint`, `idempotentHint`, `openWorldHint`) are hints, which clients MUST consider untrusted unless they come from a trusted server.
- **RFC 8707 §2**: the `resource` value is an absolute URI without a fragment and SHOULD NOT have a query. **RFC 9728 §1.2**: a protected resource's identifier uses the `https` scheme.

## Data model

The plugin has nine models. All extend `NetBoxModel`; `McpServer` and `McpDeployment` also use `ContactsMixin`. A field is optional and empty by default unless the text says otherwise. Text fields without a stated length have no limit. Fields marked *(schema)* are written to an exported `server.json`; the JSON name is given where it differs. All other fields are the plugin's own and are never exported.

### Server description

**McpServer**: one version of one server. (`name`, `version`) is unique.

- `name` *(schema)*: required, 3 to 200 characters.
- `version` *(schema)*: required, 1 to 255 characters.
- `title` *(schema)*: 1 to 100 characters.
- `description` *(schema)*: required, 1 to 100 characters.
- `repository_url`, `repository_source`, `repository_subfolder`, `repository_id` *(schema `repository`)*: URL and source are set together; the other two need them.
- `website_url` *(schema `websiteUrl`)*: absolute URI.
- `icons` *(schema)*: JSON list, default empty, checked against the schema's `Icon` definition. The pages show the addresses as text and do not load the images.
- `registry_meta` *(schema `_meta`)*: JSON object, default empty. The keys are not checked.
- `schema_version`: `2025-10-11`, `2025-10-17` or `2025-12-11` (default); the version named by the imported document. It is read-only.
- `origin`: required; `internal` (default) or `mirrored` (copied from a registry).
- `source_url`: URL of the registry entry, for mirrored records.
- `registry_status`: `active`, `deprecated` or `deleted`, the status given by the registry. It is read-only and set only by the mirror job.
- `status`: required; `planned` (default), `active`, `deprecated` or `retired`. This is the operator's own status.
- `is_current`: boolean, default false.
- `tenant`: FK to `tenancy.Tenant`.
- `supported_protocol_revisions`: list of MCP revision dates in the form `YYYY-MM-DD`, default empty. Only the form is checked, so that a new revision needs no change to the plugin.
- `data_sensitivity`: the highest classification of data the server can return, one of the values of the setting `DATA_SENSITIVITY_LEVELS`.

**McpPackage** *(schema `packages[]`)*: a way to run the server locally.

- `server`: required FK to `McpServer`; deleted with it.
- `registry_type` *(`registryType`)*: required text, at most 50 characters. The form suggests the six types above and accepts any other, as the schema does.
- `registry_base_url` *(`registryBaseUrl`)*: absolute URI.
- `identifier`: required text: a package name, an OCI reference, or a download URL for MCPB.
- `version`: 1 to 255 characters.
- `transport_type`: required; `stdio`, `streamable-http` or `sse`.
- `transport_url`: text, for the two HTTP transports.
- `runtime_hint` *(`runtimeHint`)*: text, for example `npx`, `uvx`, `docker` or `dnx`.
- `runtime_arguments`, `package_arguments` *(`runtimeArguments`, `packageArguments`)*: JSON lists, default empty, checked against the schema's `Argument` definition.
- `file_sha256` *(`fileSha256`)*: 64 lower-case hexadecimal digits.

**McpRemote** *(schema `remotes[]`)*: a hosted endpoint of the server.

- `server`: required FK to `McpServer`; deleted with it.
- `type`: required; `streamable-http` or `sse`.
- `url`: required text; may contain `{variable}` placeholders.
- `variables`: JSON object, default empty, each value checked against the schema's `Input` definition.

**McpInput** *(schema `environmentVariables[]` and `headers[]`)*: an environment variable of a package, or a header of a remote or of a package with an HTTP transport.

- `package`, `remote`: FKs to `McpPackage` and `McpRemote`; exactly one is set, and the input is deleted with it.
- `kind`: required; `environment_variable` or `header`.
- `name`: required text.
- `description`, `default`, `value`, `placeholder`: text.
- `is_required`, `is_secret` *(`isRequired`, `isSecret`)*: booleans, default false.
- `format`: required; `string` (default), `number`, `boolean` or `filepath`.
- `choices`: list of strings, default empty.
- `variables`: JSON object, default empty, each value checked against the schema's `Input` definition.

The schema sets no uniqueness for packages, remotes and inputs, so the plugin sets none. They are exported in the order in which they were created.

**McpTool**: a tool the server version offers. Tools are not part of `server.json`; they are entered by hand, by CSV import or through the API.

- `server`: required FK to `McpServer`; deleted with it.
- `name`: required, 1 to 128 characters, unique per server, case-sensitive.
- `title`, `description`: text.
- `read_only_hint`, `destructive_hint`, `idempotent_hint`, `open_world_hint`: optional booleans; empty means that the server does not state the hint. The page labels them as the server's own claim, and no rule reads them.

### Operation

**McpDeployment**: where one server version really runs.

- `name`: required, at most 100 characters, unique.
- `server`: required FK to `McpServer`, `PROTECT`: the server cannot be deleted while it is used.
- `package`, `remote`: FKs to `McpPackage` and `McpRemote`, at most one set, both `PROTECT`.
- `environment`: required; `development`, `test` or `production`.
- `status`: required; `planned` (default), `running`, `stopped` or `retired`.
- `device`, `virtual_machine`: FKs to `dcim.Device` and `virtualization.VirtualMachine`, at most one set: the host the server runs on.
- `cluster`: FK to `virtualization.Cluster`, for a server that runs on a container platform.
- `service`: FK to `ipam.Service`, the listening endpoint.
- `site`: FK to `dcim.Site`. `tenant`: FK to `tenancy.Tenant`.
- `endpoint_url`: the `http` or `https` URL clients use, without placeholders, user name or password.
- `auth_mode`: required; `none`, `oauth`, `static_credential_header`, `mutual_tls`, `network_restricted_only`, `stdio_local` or `other`. The names are the plugin's own, not MCP terms.
- `resource_identifier`: the canonical URI clients send as the RFC 8707 `resource` parameter.
- `protected_resource_metadata_url`: the RFC 9728 metadata URL.
- `authorization_server_issuer`: URL.
- `risk_accepted_by` (at most 100 characters), `risk_accepted_on` (date), `risk_reason` (text): set together.
- `last_verified`: date, set by hand or through the API.

The **effective tenant** and **effective site** are the deployment's own, or, when that field is empty, those of its host or, without a host, of the service's parent device or VM.

**McpSecretReference**: where a deployment gets one secret from. It belongs to the deployment because test and production use different secrets.

- `deployment`: required FK to `McpDeployment`; deleted with it.
- `input_name`: required text, unique per deployment.
- `reference`: required, at most 255 characters: the name or path of the secret in the operator's vault. It is not a place for the secret itself, but the plugin can refuse only what rule 7 recognises.

**McpExposedSystem**: a backend the deployment can reach.

- `deployment`: required FK to `McpDeployment`; deleted with it.
- `name`: required, at most 100 characters, unique per deployment.
- `kind`: required; `database`, `api`, `file_store`, `saas`, `infrastructure_controller` or `other`.
- `access_level`: required; `read`, `write` or `administer`.
- `device`, `virtual_machine`, `service`, `cluster`: FKs to the core models, at most one set. They are `SET_NULL`: when that object is deleted, the field is emptied and the record stays.

**McpToolGrant**: records that an agent is meant to call a tool. It documents an intention; it enforces nothing.

- `tool`: required FK to `McpTool`; deleted with it.
- `agent_reference`: required, at most 100 characters; unique per tool. With the agent authority registry (OPL-06) installed, it is the slug of an agent there, and the page links to the agent. A slug that is not found is a warning. Without OPL-06 it is free text.

A grant belongs to a tool of one server version. A new version needs its own tools and grants, because its tools may differ.

### Settings

| Setting | Default | Meaning |
| --- | --- | --- |
| `OWNER_CONTACT_ROLE` | `owner` | slug of the contact role that counts as owner |
| `INTERNAL_NAMESPACES` | empty list | namespaces allowed for internal servers; empty means not checked |
| `DATA_SENSITIVITY_LEVELS` | `public`, `internal`, `confidential`, `restricted` | the operator's classification scale |
| `VERIFICATION_MAX_AGE_DAYS` | 180 | age at which a deployment counts as not verified |
| `MIRROR_ENABLED` | false | whether the mirror job runs |
| `MIRROR_BASE_URL` | `https://registry.modelcontextprotocol.io` | registry to read |
| `MIRROR_SERVERS` | empty list | full names of the servers to mirror |
| `MIRROR_INTERVAL_MINUTES` | 1440 | interval of the job, at least 60 |
| `MIRROR_USER` | empty | NetBox user under whose name the job writes; required when the job is enabled |
| `MIRROR_ALLOWED_PREFIXES` | empty list | non-public prefixes the job may connect to |
| `MIRROR_CA_BUNDLE` | empty | path of a CA file for a private registry |

## Rules enforced on save

The rules sit in each model's `clean()`, so the UI form, CSV import and the REST API refuse the same input. Where a rule is checked elsewhere, it says so.

**Description**

1. `name` matches `^[a-zA-Z0-9.-]+/[a-zA-Z0-9._-]+$`, so it has exactly one slash. The schema describes the name as reverse-DNS but its pattern does not require it; neither does the plugin.
2. A server or package `version` is not a range. A range contains `^`, `~`, `>`, `<`, `=`, `*`, `|` or white space, or has a dot-separated part that is only `x` or `X`. A package version is also not `latest`.
3. At most one version of a name has `is_current` set. Setting a second one is refused; the action "Make current" moves the mark in one transaction.
4. When `INTERNAL_NAMESPACES` is not empty, the part before the slash of an `internal` server is in that list. A `mirrored` server has a `source_url`. A change of the setting is applied at the next save of a record.
5. A package of type `mcpb` has a `file_sha256`.
6. A package with an HTTP transport, and every remote, has a URL that matches `^https?://[^\s]+$`; a `stdio` package has none. A header belongs to a remote or to a package with an HTTP transport, and an environment variable to a package. A package that has headers cannot be changed to `stdio`.
7. Secrets are refused where their marking or their form shows them. A secret in another field, or one that is not marked, is not found.
   - In an input or argument marked as secret, `default` and `choices` are empty. `value` is empty or a template: one or more `{variable}` placeholders, separated by nothing, a colon or a space, optionally after one word of at most 20 letters or hyphens and a space. `Bearer {token}` and `Basic {user}:{password}` are templates.
   - In every variable below such an input or argument, marked or not, and in every other variable marked as secret, `default`, `choices` and `value` are empty.
   - No URL field has a user name or password. This also covers the address of an icon and a package identifier that contains `://`. A query parameter named `key`, `api_key`, `token`, `access_token`, `secret` or `password`, in any letter case, is empty or a placeholder.
   - A text that contains `-----BEGIN` followed by `PRIVATE KEY-----` is refused in every text and JSON field of the plugin.

**Deployment**

8. The package or remote belongs to the deployment's server, and cannot move to another server while it is used. `stdio_local` needs a package with the `stdio` transport, and `service` and `endpoint_url` are then empty. The transport of such a package cannot be changed while the deployment exists.
9. A `production` deployment with `auth_mode` `none` that is reachable over a network needs the three risk fields. Reachable means that it has a service, or an endpoint URL whose host is not `localhost`, a name ending in `.localhost`, or an address in `127.0.0.0/8` or `::1`. MCP leaves authorization optional, so such a server is allowed but must be a recorded decision.
10. `oauth` needs `resource_identifier` and `protected_resource_metadata_url`. Both are absolute `https` URLs, and the identifier has no fragment.
11. A deployment can be `running` only when:
    - its server is not `retired`;
    - every secret of its package or remote has an `McpSecretReference` under the same name. These names are needed: for an input or argument marked as secret and without `value`, its own name (for an argument, its `name` or `valueHint`); for one with a template, the name of each placeholder; and the name of every other variable marked as secret. Secrets of the same name share one reference;
    - in `production`, it has an effective tenant, an effective site, a contact assignment with the owner role, and a service or an endpoint URL. A `stdio_local` deployment needs a device, a VM or a cluster instead of the last item.

    A deployment is therefore created as `planned`, completed, and then set to `running`.
12. When a deployment has a host and a service whose parent is a device or VM, that parent is the host. A `site` or `tenant` that is set equals the one of the host, or without a host of the service's parent, where that object has one. A service whose parent is an FHRP group is not compared.
13. A `running` deployment is not on a host, or a service of a host, with status `decommissioning` or `offline`.
14. A server cannot be set to `retired` while it has a deployment that is `planned` or `running`, and a retired server takes no such deployment.

**Changes to rows a running deployment depends on.** These are refused with a message that names the deployment, by signal receivers:

- the deletion of the last owner assignment of a running production deployment, or a change of its role or of the object it points to;
- the deletion or renaming of a secret reference that rule 11 needs, or its move to another deployment.

Neither receiver blocks the deletion of the deployment itself, which removes its assignments and secret references with it: for a deletion they act only when it started from the assignments or references (the signal's `origin`). The owner check runs on `post_delete`, inside the transaction, and looks for an owner that is left. On `pre_delete`, two owners deleted together would each still see the other.

**Warnings.** These are shown on the object's page and are never refused:

- a `{variable}` in a URL that is not declared. For a remote, the names come from its `variables`; for a package, from the `valueHint` or `name` of its arguments and from its environment variables, as the schema says;
- a secret marked after the deployment started that has no reference;
- a value, default or choice of at least 20 characters without white space or placeholder, in an input whose name contains `key`, `token`, `secret`, `password`, `credential`, `cookie` or `authorization` and that is not marked as secret;
- a `placeholder` text with 20 or more characters without white space in an input marked as secret. It is not refused, because the schema means this field for examples, and an example can look like a secret;
- a resource identifier with a query (RFC 8707 says SHOULD NOT);
- a deployment that no longer satisfies rule 12 or 13, because its host, service or site was changed in NetBox afterwards;
- a classification that is no longer in `DATA_SENSITIVITY_LEVELS`;
- a tool name with characters other than ASCII letters, digits, `_`, `-` and `.`.

A device, VM, cluster, service, site or tenant that a server or deployment uses cannot be deleted while it is used. These foreign keys are `PROTECT`, also where they are optional; no receiver is involved.

## UI, API and integrations

- **Standard views:** list, detail, add, edit, CSV import, bulk edit and bulk delete for every model, with REST and GraphQL. Filters cover every choice field, tenant, site, registry type and whether an owner is assigned. The search index covers server name and title, package identifier, deployment name and endpoint URL.
- **Server page:** description, packages, remotes, inputs, tools with their grants, and deployments.
- **Tabs:** "MCP servers" on `dcim.Device`, `virtualization.VirtualMachine`, `dcim.Site` and `tenancy.Tenant`. It lists the deployments on that host or through its services, or with that effective site or tenant.
- **Import:** a form (paste or file) and a REST action.
  - Input: one `server.json`, the `origin`, and for a mirrored record the `source_url`.
  - The document names one of the three known schemas in `$schema`; without `$schema` it is taken as 2025-12-11. It is checked against the named schema and then against 2025-12-11.
  - Output: a new server with status `planned`, not current, with its packages, remotes and inputs, created in one transaction. Fields the schema does not define are dropped, and the result lists them.
  - Refused: a document larger than 131,072 bytes in compact form (the public registry's own limit), an unknown schema version (the known ones are listed), a schema error, a broken rule, and a name and version that already exist. Every error names the JSON path and the rule, never the refused value; the same holds for the job log. Nothing is saved.
- **Validate:** a REST action that takes the same input as the import, runs the same checks and saves nothing. It answers with `valid`, `errors` and `warnings`, each entry holding a path and a message.
- **Export:** a button and a REST action that return the `server.json` of a server, always in schema 2025-12-11. The result is checked against the schema before it is returned; an error is shown instead of an invalid file. The plugin does not publish to a registry.
- **Findings page:** six lists, each also available as a REST filter: running deployments without owner; production deployments with `auth_mode` `none`; packages and remotes with the deprecated `sse` transport; deployments that reach a system with `write` or `administer`; running deployments whose `last_verified` is empty or older than `VERIFICATION_MAX_AGE_DAYS`; mirrored servers that the registry marks `deprecated` or `deleted` and that still have a running deployment.
- **Mirror job:** a system job that is registered only when `MIRROR_ENABLED` is set. It also reads the setting when it starts and ends without a request when it is false, because NetBox keeps repeating a job that is already scheduled.
  - For each name in `MIRROR_SERVERS` it reads `/v0.1/servers/{name}/versions/latest`, with name and version URL-encoded here and below. The document is in the field `server` of the answer. A version that NetBox does not have is imported as `mirrored`, by the same checks as the import. It never becomes current by itself.
  - For each mirrored version of these names it reads `/v0.1/servers/{name}/versions/{version}?include_deleted=true` and updates `registry_status` from `status` under `_meta` and `io.modelcontextprotocol.registry/official`. A registry that does not send it leaves the field unchanged. Nothing else is changed; a description that differs from the stored one is written to the job log.
  - A name that is not found, a refused document or a failed request is logged, and the job goes on with the next one.
  - The job has a time limit of its own of 60 minutes, set by overriding `enqueue()`, because NetBox's default is 300 seconds. It starts no request after 50 minutes. Names and versions are each taken in random order, so that a run that ends early does not always leave out the same ones. The job log says how many were left out.
  - The job writes under `MIRROR_USER` and inside NetBox's event tracking, so that the change log and event rules work. Without a valid user it fails with a message.

**Limits of the mirror job's requests:**

- Off by default. The address comes only from the configuration file, never from a form or a record.
- `https` only, with certificate check. A base URL with a user name, a password, a query or a fragment is refused.
- The host name is resolved once, every returned address is checked, and the connection goes to a checked address. Loopback, link-local, multicast, unspecified and reserved addresses are always refused. Private and other non-public addresses are refused unless they lie in `MIRROR_ALLOWED_PREFIXES`. One refused address refuses the request. An IPv6 address that contains an IPv4 address is judged by both.
- Redirects are not followed. Proxy settings are not used, because a proxy would resolve the name itself.
- At most 512 KiB per response, counted while reading and without content compression; 5 seconds to connect and 30 seconds in total per request; one request at a time.
- `GET` only, without credentials or cookies.

The plugin does not run, probe or proxy MCP servers and does not call their tools.

## Design risks

- **Registry in preview.** The registry warns of breaking changes before general availability. The three schema files are part of the plugin; a further schema version needs a new release of the plugin.
- **Schema looser than the public registry.** The public registry also checks namespaces, package ownership and permitted package hosts, and keeps only one key of `_meta`. An exported file can therefore be valid and still be refused there.
- **Declared, not measured.** Authentication mode, tools and exposed systems are entered by people. `last_verified` shows how old the statement is.
- **Secrets.** Rule 7 cannot recognise a secret typed into a description, `registry_meta`, an unmarked input or a secret reference. Such a value is stored, enters the change log and, in a schema field, is exported.
- **Proxy.** The mirror job uses no proxy. An installation that reaches the internet only through a proxy cannot read the public registry; it imports the files by hand.
- **Two masters.** An operator whose agent gateway or private registry keeps its own list of servers must decide which one leads. The mirror job reads only registries with the MCP Registry API.
- **Overlap.** Other products may offer an inventory of MCP servers; no comparison was made. How many operators want to mirror public registry entries is not known; the job is therefore off by default.
- **OAuth basis.** The MCP authorization specification rests on an IETF draft of OAuth 2.1.

## Sources

Read on 21 December 2026:

- MCP Registry: "About" and "Package types" pages.
- MCP specification 2026-07-28: authorization page and changelog.
- RFC 8707.

Read on 25 December 2026:

- MCP Registry `server.json` schemas [2025-12-11](https://static.modelcontextprotocol.io/schemas/2025-12-11/server.schema.json), [2025-10-17](https://static.modelcontextprotocol.io/schemas/2025-10-17/server.schema.json) and [2025-10-11](https://static.modelcontextprotocol.io/schemas/2025-10-11/server.schema.json), the draft schema and the schema changelog.
- [MCP Registry repository](https://github.com/modelcontextprotocol/registry): the generic `server.json` format, the requirements of the official registry, the OpenAPI definition (v0.1), and the "About", "Package types" and "Registry aggregators" pages.
- MCP specification 2026-07-28: [authorization](https://modelcontextprotocol.io/specification/2026-07-28/basic/authorization), authorization server discovery, transports, [tools](https://modelcontextprotocol.io/specification/2026-07-28/server/tools), changelog, and `ToolAnnotations` in the revision's `schema.ts`.
- [RFC 8707](https://www.rfc-editor.org/rfc/rfc8707.html) §2 and [RFC 9728](https://www.rfc-editor.org/rfc/rfc9728.html) §1.2 and §3.1.
- NetBox 4.7.6 source: `ipam/models/services.py`, `tenancy/models/contacts.py`, `netbox/jobs.py`, `netbox/settings.py`, `core/models/jobs.py`, `netbox/context_managers.py`, `core/signals.py`.
