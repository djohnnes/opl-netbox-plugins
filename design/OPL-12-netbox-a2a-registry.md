# OPL-12. A2A agent registry (`netbox-a2a-registry`)

- Package: `netbox-a2a-registry`
- Status: Proposal; nothing is built
- NetBox: 4.7.6

## Problem

In the Agent2Agent (A2A) protocol, each agent describes itself in a JSON document called an *AgentCard*. The card names the agent's interfaces, skills and the security schemes a caller must use. A card can be found at `https://{server_domain}/.well-known/agent-card.json` (section 8.2; the suffix is registered in section 14.3), through a registry, or by direct configuration. A network or security team that wants to know "which agents exist, on which hosts, behind which addresses, with which authentication" has to fetch every card by hand. NetBox already knows the hosts, addresses and services, but has no object that holds a card, checks it, or notices when the live card differs from what was approved. This plugin stores a declared record of each agent's card, links its interfaces to NetBox services and addresses, and compares the declared record with the card the agent actually serves.

## Standards

- A2A protocol specification, version 1.0. Release `v1.0.0` was published on 12 March 2026 and `v1.0.1` on 28 May 2026 (GitHub releases of the A2A project). The protocol version is identified by Major.Minor only; patch numbers do not affect compatibility and should not appear in Agent Cards (section 3.6). The plugin therefore records `1.0`, not `1.0.0` or `1.0.1`.
- Field names, required flags and the security-scheme shapes in this document were read in the A2A Protocol Buffer definition (`specification/a2a.proto`) at tag `v1.0.0` and on `main`, which are identical for every message used here, and in the specification text (`docs/specification.md` on `main`), sections 3.2.6, 3.6, 4.4, 4.5, 5.5, 5.7, 5.8, 7.1, 8.2, 8.4, 8.6 and 14.3, on 21 December 2026. Sections 4.4 and 4.5 of the specification are generated from the `.proto` file, so the `.proto` file is the source for field names.
- JSON serialisations use camelCase field names (section 5.5), for example `supportedInterfaces`, `defaultInputModes`, `securitySchemes`. The Python model fields below use snake_case; the importer maps between them.
- RFC 7515 (JSON Web Signature, JWS) and RFC 8785 (JSON Canonicalization Scheme, JCS), used for card signatures (section 8.4).
- Hosting by the Linux Foundation since 23 June 2025 has not been confirmed in a primary A2A or Linux Foundation page. A statement that A2A "is joining the Agentic AI Foundation" was not found in `docs/specification.md` on `main` (open question Q1). The plugin depends on neither.
- Not followed in version 1: the Internet-Drafts for DNS discovery of agents (DNS-AID) and for workload identity (WIMSE). They are drafts, and their current status has not been checked (open question Q2); the plugin stores only a free-text `workload_identity` field.

## Data model

The plugin keeps two layers apart: the *declared* card (what the owner says the agent is) and the *observed* card (what a fetch returned). Mixing them would make drift invisible. All models extend `NetBoxModel`.

**A2AAgent**: one logical agent.

- `name` (required, string, unique), `slug` (required, unique), `description` (optional).
- `tenant`: FK to `tenancy.Tenant`, optional.
- `status`: required choice `planned` (default), `active`, `deprecated`, `decommissioned`.
- `environment`: required choice `production`, `staging`, `development`, `lab`. The plugin's own list; no standard defines it.
- `device`: FK to `dcim.Device`, optional. `virtual_machine`: FK to `virtualization.VirtualMachine`, optional. `cluster`: FK to `virtualization.Cluster`, optional. `site`: FK to `dcim.Site`, optional.
- `card_url`: optional URL from which the card is fetched. When empty, the fetch job does not fetch this agent.
- `workload_identity`: optional string, max 255, for example a SPIFFE ID. No validation beyond length, because the WIMSE drafts are not stable.
- `external_reference`: optional string, max 255, for a reference to an AI system or MCP server record in another tool (for example OPL-11, `netbox-mcp-inventory`).
- Owners and reviewers use NetBox's own contact assignments: the model includes NetBox's `ContactsMixin`, so contacts are attached through `tenancy.ContactAssignment` with a `tenancy.ContactRole`. The role that counts as owner is the plugin setting `OWNER_CONTACT_ROLE` (default slug `owner`).

**A2AAgentCard**: one card, declared or observed.

- `agent`: required FK to `A2AAgent`, on delete CASCADE.
- `source`: required choice `declared` (typed in or imported from JSON) or `observed` (created by a fetch).
- `is_current`: boolean, default false. Only a declared card can be current. A database constraint allows one current card per agent (unique `agent` where `is_current` is true).
- Fields that mirror `AgentCard` (section 4.4.1). R marks a field the `.proto` file marks REQUIRED; a REQUIRED list must hold at least one element (section 5.7):
  - `card_name` (R, string; JSON `name`), `card_description` (R, text; JSON `description`), `card_version` (R, string; JSON `version`; the agent's own version, not the protocol version);
  - `default_input_modes` (R, list of strings), `default_output_modes` (R, list of strings);
  - `documentation_url` (optional), `icon_url` (optional);
  - `provider_organization` and `provider_url`: the `AgentProvider` object (section 4.4.2). The provider is optional; when it is given, both fields are required;
  - `streaming`, `push_notifications`, `extended_agent_card`: optional booleans from `AgentCapabilities` (section 4.4.3; JSON `streaming`, `pushNotifications`, `extendedAgentCard`). The `capabilities` object itself is required. Its `extensions` list (section 4.4.4: `uri`, `description`, `required`, `params`) is kept in `raw_json` only in version 1.
  - The other REQUIRED lists of the card, `supportedInterfaces` and `skills`, are the child rows below.
- `raw_json`: the whole card as received or imported.
- `digest_sha256`: SHA-256 of the card with the `signatures` field removed, canonicalised with JCS. Section 8.4.1 also requires field-presence handling before JCS (unset `optional` fields and default values omitted, REQUIRED fields always present). The plugin applies those rules using the field-presence marks of the `.proto` file, but uses the digest only for change detection and does not claim it equals the input of a signature.
- `signature_present`: boolean, set by the importer when `signatures` is a non-empty list. `signing_key_ref`: optional string; the importer fills it from the `kid` parameter of the first signature's protected header, which section 8.4.2 says must be present. The plugin does not verify signatures in version 1.

**A2AInterface**: one row per entry of `supportedInterfaces` (section 4.4.6).

- `card`: required FK to `A2AAgentCard`, on delete CASCADE.
- `url` (R, URL), `protocol_binding` (R, string), `protocol_version` (R, string, Major.Minor such as `1.0`), `tenant_id_param` (optional string; the spec's `tenant` field, renamed to avoid confusion with `tenancy.Tenant`).
- `protocol_binding`: the spec's examples use the core values `JSONRPC`, `GRPC` and `HTTP+JSON`; section 5.8 says a custom binding should be identified by a URI. The form offers the three core values and accepts any string; it is not a closed choice list.
- `service`: FK to `ipam.Service`, optional. `ip_address`: FK to `ipam.IPAddress`, optional. `dns_name`: optional string. `prefix`: FK to `ipam.Prefix`, optional (the segment the interface sits in).
- `exposure`: required choice `internal`, `partner`, `internet` (the plugin's own list).
- `insecure_transport`: boolean, computed on save: true when the URL scheme is `http` or `ws`. It is not editable.

**A2ASkill**: one row per entry of `skills` (section 4.4.5).

- `card`: required FK to `A2AAgentCard`, on delete CASCADE.
- `skill_id` (R, string; JSON `id`), `name` (R), `description` (R), `tags` (R, list of strings, at least one).
- Optional: `examples`, `input_modes`, `output_modes` (lists of strings).

**A2ASecurityScheme**: one row per entry of the card's `securitySchemes` map (section 4.5).

- `card`: required FK, on delete CASCADE. `scheme_name`: required string, the map key.
- `scheme_type`: required choice. `SecurityScheme` holds exactly one of five messages (a `oneof`, section 4.5.1); the JSON key of each and the plugin's choice value are:
  - `apiKeySecurityScheme` → `api_key`: required `location` and `name` (section 4.5.2);
  - `httpAuthSecurityScheme` → `http`: required `scheme`, optional `bearerFormat` (4.5.3);
  - `oauth2SecurityScheme` → `oauth2`: required `flows`, optional `oauth2MetadataUrl` (4.5.4);
  - `openIdConnectSecurityScheme` → `openid_connect`: required `openIdConnectUrl` (4.5.5);
  - `mtlsSecurityScheme` → `mtls`: `description` only (4.5.6).
- `description`: optional, the scheme's own `description`.
- `details`: JSON object with the scheme's other fields as received (for OAuth2, the flow's URLs and `scopes` map). Rule 4 checks that the REQUIRED fields named above are present.
- `oauth_flow`: choice, required when `scheme_type` is `oauth2`, empty otherwise. `OAuthFlows` is itself a `oneof` (section 4.5.7), so a scheme carries exactly one flow: `authorizationCode`, `clientCredentials`, `deviceCode`, `implicit` or `password`. The `.proto` file marks `implicit` and `password` as deprecated (`[deprecated = true]`, with the comments "Use Authorization Code + PKCE instead" and "Use Authorization Code + PKCE or Device Code"); they are not removed.
- `credential_reference`: optional string naming a vault path or secret name, never the secret.
- `certificate_reference`: optional string, for `mtls`.

**A2ASecurityRequirement**: one row per entry of `securityRequirements`, at card level or skill level.

- `card`: required FK, on delete CASCADE. `skill`: FK to `A2ASkill`, optional (empty for card level).
- `requirement`: JSON object of the `SecurityRequirement` shape: `{"schemes": {"<scheme name>": {"list": ["<scope>", ...]}}}` (a map of scheme name to `StringList`).

**A2ACardFetch**: one row per live fetch, written only by the fetch job.

- `agent` (FK, on delete CASCADE), `url_fetched`, `fetched_at`, `http_status` (integer, optional), `tls_verified` (boolean), `error` (text, optional), `digest_sha256` (optional), `matches_declared` (boolean, optional: empty when there is no current declared card or the fetch failed), `diff` (JSON list of changed paths), `card` (FK to the observed `A2AAgentCard` created by this fetch, empty when the fetch failed or the digest equals the previous fetch's).

## Rules enforced on save

Rules that depend on child rows run when the parent is changed after the children exist. A card is therefore built in two steps: it is created with `is_current = false`, its interfaces and skills are added, and then it is set current. An agent is created as `planned` and set `active` after its contact assignment exists. The JSON import action does both steps in one transaction.

1. A card can be set `is_current = true` only when it is declared and complete: `card_name`, `card_description`, `card_version`, at least one input mode, at least one output mode, at least one interface and at least one skill. (The required `capabilities` object has no required field, so it is always satisfiable.)
2. Each interface has a non-empty `url`, `protocol_binding` and `protocol_version`; `url` parses as an absolute URL with a scheme and a host; `protocol_version` matches `^\d+\.\d+$`.
3. Section 7.1 says production deployments must use encrypted communication (HTTPS for HTTP-based bindings, TLS for gRPC). A card cannot be current for an agent with `environment = production` while any of its interfaces has `insecure_transport = true`. The plugin can see only the URL scheme, so a gRPC endpoint without TLS whose URL carries no `http` or `ws` scheme is not detected.
4. A security scheme has the REQUIRED fields of its type in `details` (rule list in the data model above). `oauth_flow` is set exactly when `scheme_type` is `oauth2`.
5. A scheme with `oauth_flow` `implicit` or `password` saves with `uses_deprecated_flow = true` (computed boolean). When the setting `REJECT_DEPRECATED_FLOWS` is true, the save is refused instead.
6. A scheme of type `mtls` on a card that is current needs a non-empty `certificate_reference`. This is a plugin policy; the spec defines no field for it.
7. A card with `signature_present = true` needs a non-empty `signing_key_ref`.
8. Skill ids are unique within a card. (`url`, `protocol_binding`, `protocol_version`) is unique within a card, because section 3.6.2 allows several interfaces for one transport with different versions.
9. A security requirement's `requirement` has the shape given above, and every scheme name in it exists as a scheme of the same card.
10. At most one of `device` and `virtual_machine` is set on an agent. When `cluster` and `virtual_machine` are both set, the VM's cluster equals `cluster`.
11. An agent can be set to `active` only when it has a tenant, one of `device`, `virtual_machine` or `cluster`, a current card, and at least one contact assignment whose role is the owner role.
12. Setting a card current clears `is_current` on the agent's previous current card in the same transaction (done in `save()`; the database constraint is the safety net).
13. `credential_reference` and `details` are refused when they contain a key or value that looks like a secret: a key named `secret`, `password`, `client_secret` or `token`, case-insensitive. This catches pasted secrets; it cannot catch every one.

Rules 1 to 11 and 13 are in each model's `clean()`, so the UI form, the REST API and the CSV import give the same errors. Rule 12 is in `save()`. Removing the last interface or skill of a current card is not blocked; the "incomplete current cards" report lists such cards.

## UI, API and integrations

- **Agent page:** current card summary, interface table with links to the NetBox service, address and device, skill list, security schemes, last fetch result, and a drift banner when `matches_declared` is false.
- **Device and VM tab:** an "A2A agents" tab on `dcim.Device` and `virtualization.VirtualMachine` pages (registered views, the documented plugin pattern).
- **Service panel:** a panel on `ipam.Service` pages showing the interfaces attached to that service (a documented template extension).
- **Fetch job:** a NetBox background job (the documented plugin `JobRunner`) fetches `card_url` of each `active` agent with an HTTPS GET, stores an `A2ACardFetch`, and when the digest changed creates an observed card. Frequency is a plugin setting. The fetcher sends no credentials and does not fetch the extended card (section 3.1.11, which needs authentication).
- **Import:** an action "import AgentCard JSON" (paste or upload) that validates the whole document, then creates the card and its child rows in one transaction as a non-current declared card.
- **REST and GraphQL:** all models, nested brief objects, filters by status, environment, binding, protocol version, scheme type, OAuth flow, exposure, tenant, site, device. Search index on name, skill id, tags, URL.
- **Reports:** agents with an internet-exposed interface; agents with a deprecated OAuth flow; agents without a successful fetch in N days; agents whose live card differs from the declared one; incomplete current cards.
- **Events:** standard NetBox event rules on card changes and on `A2ACardFetch` rows with `matches_declared = false`.

## First version and later

**First version:** A2AAgent, A2AAgentCard, A2AInterface, A2ASkill, A2ASecurityScheme, A2ASecurityRequirement, A2ACardFetch; JSON import; rules 1 to 13; the device, VM and service views; the fetch job with digest drift; the five reports.

**Later:** signature verification (JWS over the JCS form, section 8.4.3); extended-card fetch with stored credentials; an `A2AExtension` child table; links to records of other AI plugins through a generic relation; links to DNS records (`netbox-dns`) if DNS discovery is standardised; links to workload identity records.

## Design risks

- **Source of truth.** Agents publish their own cards, so the plugin is a reconciliation point, not the origin. The design treats the declared card as the approved state and the observed card as evidence. This is a plugin choice, not an A2A rule.
- **Discovery may move.** Section 8.2 already allows registries and direct configuration beside the well-known URI. Because the card is stored as JSON as well as rows, a different discovery source can feed the same tables.
- **Spec on `main` moves.** The `.proto` messages used here are identical at `v1.0.0` and on `main` (21 December 2026). A later 1.x release may add fields; unknown fields are kept in `raw_json` (section 5.7 says implementations should ignore unrecognised fields).
- **Digest equality.** The field-presence rules of section 8.4.1 depend on whether a field was explicitly set, which a JSON document read from the wire shows only by its presence. Another serialiser could give a different digest for the same card. Use it only for change detection.
- **Older cards.** Version 0.3 cards use different field names, and a request without an `A2A-Version` header is treated as 0.3 (section 3.6.2). Whether a 1.0 agent may still serve a 0.3-shaped card is an open question (Q3). The importer accepts 1.0 cards only and names the missing 1.0 fields otherwise.
- **Secrets.** Only references are stored. Rule 13 is a name check, not a guarantee.
- **Fetch safety.** Fetching URLs typed into a database is a server-side request forgery risk. The job allows HTTPS only and refuses loopback, link-local and other non-routable addresses after DNS resolution.
- **Who acts on a failed fetch.** A certificate error or timeout is often a network finding rather than the agent owner's; routing of these notifications is open (open question Q4).
- **Coverage claim.** "No NetBox plugin or NetBox Labs feature stores AgentCards" rests on GitHub searches with zero results on 21 December 2026, which is a shallow check.

## Sources

- A2A specification text: <https://github.com/a2aproject/A2A/blob/main/docs/specification.md> (rendered at <https://a2a-protocol.org/latest/specification/>)
- A2A Protocol Buffer definition: <https://github.com/a2aproject/A2A/blob/v1.0.0/specification/a2a.proto>
- A2A releases: <https://github.com/a2aproject/A2A/releases>

## Open questions

Q1. Which foundation hosts A2A, and since when? The Linux Foundation hosting date (23 June 2025) has not been confirmed in a primary A2A or Linux Foundation page, and the statement that A2A "is joining the Agentic AI Foundation" was not found in the specification on `main`. No field or rule depends on the answer.

Q2. What is the current status of the Internet-Drafts for DNS discovery of agents (DNS-AID) and for workload identity (WIMSE)? Their status decides whether `workload_identity` can later be validated and whether DNS-based discovery can be added.

Q3. May a 1.0 agent still serve a 0.3-shaped card? The answer decides how the importer behaves for such a card: refuse it and name the missing 1.0 fields (the current design) or map the 0.3 field names.

Q4. Who acts on a failed fetch, and how are notifications routed? A certificate error or timeout is often a network finding rather than the agent owner's; the answer decides which event rule and which contact role the fetch job reports to.
