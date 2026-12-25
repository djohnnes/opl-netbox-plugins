# OPL-12. A2A agent registry (`netbox-a2a-registry`)

- Package: `netbox-a2a-registry`
- Status: Proposal; nothing is built
- NetBox: 4.7.6

## Problem

In the Agent2Agent (A2A) protocol, each agent describes itself in a JSON document called an *AgentCard*. The card names the agent's interfaces, skills and the security schemes a caller must use. A network or security team that wants to know "which agents exist, on which hosts, behind which addresses, with which authentication" has to fetch every card by hand. NetBox already knows the hosts, addresses and services, but has no object that holds a card, checks it, or notices when the live card differs from what was approved. This plugin stores the approved card of each agent, links its interfaces to NetBox services and addresses, and compares it with the card the agent actually serves.

## Standards

- **A2A protocol specification, version 1.0** (release `v1.0.0` of 12 March 2026, `v1.0.1` of 28 May 2026). The protocol version is written `Major.Minor`; patch numbers SHOULD NOT be used in cards (section 3.6).
- **The Protocol Buffer definition** `specification/a2a.proto` is the source of the field names and of the REQUIRED and `optional` marks. The card messages have the same fields and marks at `v1.0.0`, at `v1.0.1` and on `main`.
- **JSON form:** field names are camelCase (section 5.5). A REQUIRED field must be present, a REQUIRED list has at least one element, and unknown fields should be ignored (section 5.7).
- **Discovery:** a card is found at `https://{server_domain}/.well-known/agent-card.json`, through a registry, or by direct configuration (section 8.2). The resource at the well-known address MUST be an AgentCard as defined in section 4.4.1 (section 14.3).
- **Signatures:** JSON Web Signature (RFC 7515) over the card in the JSON Canonicalization Scheme (RFC 8785), section 8.4.

## Data model

The plugin has nine models. All extend `NetBoxModel`; `A2AAgent` also uses `ContactsMixin`. A field is optional and empty by default unless the text says otherwise.

A card is stored as one JSON document. The plugin reads the interfaces, skills, extensions, security schemes and security requirements out of it and stores them as rows, so that they can be searched and linked. Values that come from the document are read-only in every way in; a changed card is a new card. This keeps rows, document and digest in agreement at all times.

### Agents and cards

**A2AAgent**: one logical agent.

- `name`: required, at most 100 characters, unique. `slug`: required, unique. `description`: at most 200 characters.
- `status`: required; `planned` (default), `active`, `deprecated` or `decommissioned`.
- `environment`: required; `production`, `staging`, `development` or `lab`. The list is the plugin's own.
- `tenant`: FK to `tenancy.Tenant`. `site`: FK to `dcim.Site`.
- `device`, `virtual_machine`, `cluster`: FKs to `dcim.Device`, `virtualization.VirtualMachine` and `virtualization.Cluster`.
- `card_url`: `https` URL, at most 500 characters. An agent without it is never fetched.
- `workload_identity`: at most 255 characters, for example a SPIFFE ID. It is stored without a check, because the IETF work on workload identity is not a finished standard.
- `external_reference`: at most 255 characters, for a reference to a record in another tool, for example an AI system or an MCP server. It is not checked.

**A2AAgentCard**: one card.

- `agent`: required FK to `A2AAgent`; deleted with it.
- `source`: required; `declared` (entered or imported, the approved state) or `observed` (stored by a fetch). It is set by the plugin.
- `is_current`: boolean, default false. A database constraint allows one current card per agent.
- `document`: required JSON object, the whole card as received. It cannot be changed after creation.
- Read from the document: `card_name`, `card_description`, `card_version` (the agent's own version), `documentation_url`, `icon_url`, `provider_organization`, `provider_url`, `default_input_modes`, `default_output_modes` (lists of strings), and `streaming`, `push_notifications`, `extended_agent_card` (booleans, empty when the card does not state them).
- `digest_sha256`: SHA-256 of the canonical form described below. The signatures are not part of it.
- `signatures_sha256`: SHA-256 of the `signatures` value, written by RFC 8785; empty for a card without signatures.
- `signature_status`: `unsigned`, `verified`, `invalid`, `unknown_key` or `unsupported`.
- `signature_kid`: the key id of the signature that decided the status.
- `signing_key`: FK to `A2ASigningKey`, `SET_NULL`: the key that verified the card; emptied when the key is deleted.

Both kinds of card satisfy rules 1 to 5; a fetched document that does not is not stored. Rows are created for declared cards only; an observed card is shown from its document.

**A2AInterface**: one entry of `supportedInterfaces`.

- `card`: required FK; deleted with it. `position`: integer from 0; the first interface is the preferred one (section 8.3.1).
- Read from the document: `url`, `protocol_binding`, `protocol_version`, and `tenant_id_param` (the card's `tenant`, renamed to avoid confusion with a NetBox tenant).
- Computed: `host` (the name or address in the URL) and `transport_security`: `encrypted` for the schemes `https` and `wss`, `unencrypted` for `http` and `ws`, otherwise `unknown`.
- Entered by the operator: `service` (FK to `ipam.Service`), `ip_address` (FK to `ipam.IPAddress`), `prefix` (FK to `ipam.Prefix`, the segment the interface sits in), and `exposure`: required; `unknown` (default), `internal`, `partner` or `internet`.

**A2ASkill**: one entry of `skills`: `card` (required FK; deleted with it), `skill_id`, `name`, `description` (texts), and `tags`, `examples`, `input_modes`, `output_modes` (lists of strings). All are read from the document. `skill_id` is unique per card.

**A2AExtension**: one entry of `capabilities.extensions`: `card` (required FK; deleted with it), `uri`, `description`, `required` (boolean, default false) and `params` (JSON object). All are read from the document.

### Security

**A2ASecurityScheme**: one entry of the `securitySchemes` map.

- `card`: required FK; deleted with it.
- Read from the document: `scheme_name` (the map key, unique per card), `description`, `details` (JSON object with the other fields) and `scheme_type`:

  | JSON key | `scheme_type` | Required fields |
  | --- | --- | --- |
  | `apiKeySecurityScheme` | `api_key` | `location` (`query`, `header` or `cookie`), `name` |
  | `httpAuthSecurityScheme` | `http` | `scheme` |
  | `oauth2SecurityScheme` | `oauth2` | `flows` |
  | `openIdConnectSecurityScheme` | `openid_connect` | `openIdConnectUrl` |
  | `mtlsSecurityScheme` | `mtls` | none |

- `oauth_flow`: read from `flows`, for `oauth2` only. `flows` holds exactly one flow (section 4.5.7):

  | Flow | Required fields |
  | --- | --- |
  | `authorizationCode` | `authorizationUrl`, `tokenUrl`, `scopes` |
  | `clientCredentials` | `tokenUrl`, `scopes` |
  | `deviceCode` | `deviceAuthorizationUrl`, `tokenUrl`, `scopes` |
  | `implicit`, `password` | none |

- `uses_deprecated_flow`: computed; true for `implicit` and `password`, which the protocol definition marks as deprecated.
- Entered by the operator: `credential_reference` and `certificate_reference`, each at most 255 characters: the name or path in the operator's vault. They are not places for the secret or the key itself, but only a private key is recognised and refused (rule 13).

**A2ASecurityRequirement**: one entry of `securityRequirements` of the card or of a skill: `card` (required FK; deleted with it), `skill` (FK to `A2ASkill`, `CASCADE`; empty for the card itself) and `schemes`, a JSON object that maps each scheme name to its list of scopes, read from `schemes.<name>.list` of the document. All are read from the document. Several requirements on one level are alternatives, and the schemes inside one apply together; the page shows them so. The A2A text does not state this; it is the meaning in OpenAPI 3.2, on which A2A bases its security schemes.

**A2ASigningKey**: a public key the operator trusts.

- `name`: required, at most 100 characters, unique.
- `kid`: required, at most 255 characters. `agent`: FK to `A2AAgent`; deleted with it; empty means that the key is valid for all agents. `kid` is unique per agent and unique among the keys without an agent.
- `algorithm`: required; `ES256` or `RS256`, the two algorithms the plugin supports. Section 8.4.2 gives them as examples.
- `public_key`: required JSON Web Key.
- `valid_until`: date. `revoked`: boolean, default false.

### Fetches

**A2ACardFetch**: one live fetch, written only by the plugin and read-only in the UI and the API.

- `agent`: required FK; deleted with it. `url`, `fetched_at`: required.
- `result`: required; `success`, `address_refused`, `dns_error`, `tls_error`, `timeout`, `connection_error`, `http_error`, `too_large`, `invalid_json` or `invalid_card`.
- `http_status`: integer. `error`: text. `validation_errors`: JSON list of path and rule, for `invalid_card`.
- `digest_sha256`, and `card`: FK to the observed card this fetch saw, `SET_NULL`: emptied when that card is deleted. Both are set only for `success`.
- `matches_declared`: boolean; empty when the result is not `success` or the agent has no current card. `diff`: JSON list, default empty.

### Canonical form, digest and comparison

The canonical form of a card follows section 8.4.1:

1. Remove `signatures`.
2. Remove a field that is `null`. Remove a field with its default value (empty string, `false`, 0, empty list or empty map), unless the protocol definition marks it REQUIRED or `optional`. An object that is present is kept, also when it is empty. Entries of a map (`securitySchemes`, `scopes`, `schemes`) and elements of a list are never removed. The content of an extension's `params` is not changed.
3. Keep fields the protocol definition does not know, so that a change in them is noticed.
4. Write the result by RFC 8785.

Two cards match when their digests are equal. When they differ, the plugin compares the canonical forms and lists each difference as a JSON Pointer with `added`, `removed` or `changed`, at most 200 entries. Skills are matched by `id` when the ids are unique; every other list is compared by position.

### Settings

| Setting | Default | Meaning |
| --- | --- | --- |
| `OWNER_CONTACT_ROLE` | `owner` | slug of the contact role that counts as owner |
| `REJECT_DEPRECATED_FLOWS` | false | refuse declared cards with a deprecated OAuth flow |
| `FETCH_ENABLED` | false | whether cards are fetched |
| `FETCH_INTERVAL_MINUTES` | 1440 | interval of the job, at least 60 |
| `FETCH_USER` | empty | NetBox user under whose name the job writes; required when fetching is enabled |
| `FETCH_ALLOWED_PREFIXES` | empty list | non-public prefixes the job may connect to |
| `FETCH_ALLOWED_PORTS` | list with 443 | permitted ports |
| `FETCH_CA_BUNDLE` | empty | path of a CA file for private certificates |
| `FETCH_RETENTION_DAYS` | 90 | age at which old fetches are deleted; 0 keeps them |
| `FETCH_STALE_DAYS` | 7 | age at which an agent counts as not fetched |

## Rules enforced on save

The rules sit in each model's `clean()`, so the UI form, CSV import and the REST API refuse the same input. Where a rule is checked elsewhere, it says so. Rules 1 to 5 are checked when a card is added, and the document cannot change afterwards. The fetch applies the same rules, except `REJECT_DEPRECATED_FLOWS`, before it stores an observed card.

**Card document**

1. The document is a JSON object of at most 1 MiB, without repeated keys and without `\u0000` or an unpaired surrogate, which cannot be stored. Every REQUIRED field is present and is not an empty string, every REQUIRED list has an element, and every known field has the type of the protocol definition. `capabilities` and `scopes` are objects and may be empty. Unknown fields are kept and listed as a warning. A card in the shape of version 0.3 fails this rule, and the message names the missing 1.0 fields; it is not converted, because section 14.3 requires the 1.0 form.
2. Each interface has a `protocolVersion` of the form `Major.Minor`. This may be `0.3`: a 1.0 card can list an interface of an older version. The `url` is an absolute URL with a host. For the binding `GRPC`, `host:port` is also accepted. The core bindings are `JSONRPC`, `GRPC` and `HTTP+JSON`; any other value is accepted, with a warning when it is not a URI (section 5.8).
3. Within a card, skill ids are unique, and so is the combination of URL, binding, protocol version and tenant of an interface. Every scheme name in a security requirement exists in `securitySchemes`. The second and third conditions are rules of this plugin.
4. Each security scheme has exactly one type, and `flows` exactly one flow, with the required fields of the tables above. When `signatures` is present, each entry has `protected` and `signature`, and the decoded protected header has `alg` and `kid` (section 8.4.2).
5. Secrets are refused where their form shows them; any other secret in a card is not found:
   - a text with `-----BEGIN` followed by `PRIVATE KEY-----`, anywhere;
   - inside `securitySchemes`, a key named `secret`, `password`, `client_secret`, `clientSecret` or `token`, in any letter case. The flow name `password` and the names of schemes and scopes are exempt;
   - in a URL field of the protocol definition, a user name or password, or a query parameter named `key`, `api_key`, `token`, `access_token`, `secret` or `password`, in any letter case, that has a value.

   With `REJECT_DEPRECATED_FLOWS`, a declared card with a deprecated flow is refused too. Cards that are already stored stay.

**Current card**

6. Only a declared card can be current, and an agent has at most one. Setting a second one is refused; the action "Make current" moves the mark in one transaction.
7. For an agent in `production`, no interface of the current card has `transport_security` `unencrypted` (section 7.1 requires encryption). This is checked when a card is made current and when the environment of the agent changes. `unknown` is a warning, because a gRPC address does not show whether TLS is used.
8. Each `mtls` scheme of the current card has a `certificate_reference`. This is a rule of this plugin. It is checked when the card is made current and when the reference is changed.

**Agent**

9. At most one of `device` and `virtual_machine` is set. When `cluster` is set together with one of them, it equals the cluster of that device or VM.
10. `card_url` uses `https`, has a host, has no fragment, and has no user name, password or query parameter that rule 5 refuses.
11. An agent can be `active` only with a tenant, a device, VM or cluster, a current card and a contact assignment with the owner role. It is therefore created as `planned`, completed, and then set to `active`.

**Keys and references**

12. A signing key is a public key that fits its algorithm: an EC key on curve P-256 for `ES256`, an RSA key of at least 2048 bits for `RS256`. A key with a private part (`d`, `p`, `q`, `dp`, `dq`, `qi`, `oth` or `k`) is refused.
13. `credential_reference` and `certificate_reference` do not contain a private key, as in rule 5.

**Changes to rows an active agent depends on.** These are refused with a message that names the agent, by signal receivers: the deletion of its current card or the removal of the current mark other than by "Make current", and the deletion of its last owner assignment or a change of that assignment's role or object. The deletion of the agent itself, which removes these rows, is not blocked: for a deletion the receivers act only when it started from the cards or the assignments (the signal's `origin`). The card check reads only the card's own mark and the status of its agent. The owner check runs on `post_delete`, inside the transaction, and looks for an owner that is left. On `pre_delete`, two owners deleted together would each still see the other.

**Warnings.** These are shown on the page and are never refused:

- on the current card or the newest observed card, a signature that is not `verified`, or whose key has expired or was revoked;
- a newest observed card that is `unsigned` while the current card or an older stored observed card is signed;
- an agent whose site differs from the site of its host, or whose host was changed so that rule 9 no longer holds;
- an interface whose `ip_address` does not lie in its `prefix`, or is not among the addresses of its `service` when that service has any.

A device, VM, cluster, site, tenant, service, IP address or prefix that the plugin uses cannot be deleted while it is used. These foreign keys are `PROTECT`, also where they are optional; no receiver is involved. This includes the interfaces of older declared cards: the operator empties the field there or deletes the old card, which is possible for every card that is not the current one of an active agent.

## UI, API and integrations

- **Standard views:** agents and signing keys have list, detail, add, edit, CSV import, bulk edit and bulk delete. Cards have list, detail, add (the document is pasted or uploaded), tag editing and delete. Interfaces and security schemes have list, detail, edit and bulk edit for the operator's fields. Skills, extensions, requirements and fetches have list and detail. The REST API allows the same writes, and GraphQL covers all models. Filters cover status, environment, tenant, site, host, binding, protocol version, exposure, transport security, scheme type, OAuth flow, signature status and fetch result. The search index covers agent name, skill id, tags and interface URL.
- **Adding a card:** a form and a REST action.
  - Input: the agent, the document, and whether to make the card current.
  - Output: a declared card with its rows, created in one transaction.
  - Interfaces with the same URL, binding, protocol version and tenant as one of the agent's current card take over its service, address, prefix and exposure. Security schemes with the same name and type take over its references. The result lists what was taken over.
  - Refused: a broken rule, with the JSON path. Nothing is saved.
- **Make current:** a button and a REST action on a declared card. It checks rules 6 to 8 and answers with the card, or with the rule that is broken.
- **Agent page:** the current card, its interfaces with their service, address and exposure, skills, extensions, security schemes and requirements, the last fetch, and the drift state: `no_card`, `never_fetched`, `fetch_failed`, `match` or `drift`. The state compares the newest fetch with the card that is current now.
- **Tab and panel:** an "A2A agents" tab on `dcim.Device` and `virtualization.VirtualMachine`, and a panel on `ipam.Service` with the interfaces of current cards that use the service.
- **Findings page:** five lists, each also available as a REST filter: active agents with an interface whose exposure is `internet`; agents whose current card has a deprecated OAuth flow; active agents with a `card_url` and no successful fetch within `FETCH_STALE_DAYS`; agents with drift; agents with a signature warning on the current or the newest observed card.
- **Signature check:** done when a card is stored, and again when a signing key is added, changed or deleted, for all cards with any signature of that `kid`, or of the former one when it was changed. The cards are found by their document and not by `signing_key`, which NetBox has already emptied when a key is deleted; the check runs after the deletion.
  - Keys come only from `A2ASigningKey`: first those of the agent, then those without an agent. A `jku` address in a signature is shown but never fetched, because the card itself supplies it.
  - The signature is checked over the canonical form. The algorithm in the header must be the one of the key.
  - One signature that verifies with a key that is neither expired nor revoked gives `verified`. Otherwise the first signature decides: `unsupported` (another algorithm), `unknown_key` (also for an expired or revoked key) or `invalid`.
  - A key that expires later does not change the stored status; the page shows the warning.
- **Fetch job:** a system job that is registered only when `FETCH_ENABLED` is set. It also reads the setting when it starts and ends without a request when it is false, because NetBox keeps repeating a job that is already scheduled.
  - A button "Fetch now" and a REST action fetch the card of one agent. They need the change permission on the agent, work for `planned` and `active` agents, and are refused when fetching is disabled. They use a job class with a name of its own, because NetBox finds the schedule of a system job by its name.
  - It fetches `card_url` of every `active` agent that has one and writes an `A2ACardFetch` for each. Agents never fetched come first, then those whose last fetch is oldest.
  - It has a time limit of its own of 60 minutes, set by overriding `enqueue()`, because NetBox's default is 300 seconds. It starts no fetch after 50 minutes and then does the clean-up below; the next run begins with the agents left out.
  - A body that is not a JSON object, or has repeated keys or text that cannot be stored, gives `invalid_json`. A document that breaks rules 1 to 5 gives `invalid_card`. In both cases nothing of the body is stored or shown, and the drift state is `fetch_failed`. For `invalid_card` the fetch lists the broken rules and paths. A path holds only field names of the protocol definition and list positions; any other name is written as `*`.
  - When `digest_sha256` or `signatures_sha256` differs from that of the agent's newest observed card, or there is none, a new observed card is stored. A changed signature is thus noticed, although it is not drift. Otherwise the fetch points to the existing one.
  - One failed agent does not stop the others. Only the job's own time limit ends the run.
  - At the end it deletes fetches older than `FETCH_RETENTION_DAYS`, except the newest of each agent and its newest successful one, and observed cards that no fetch refers to any more.
  - It writes under `FETCH_USER` and inside NetBox's event tracking, so that the change log and event rules work. Without a valid user it fails with a message.
- **Notifications:** ordinary NetBox event rules on the creation of an `A2ACardFetch`, with conditions on `result` or `matches_declared`, or of an observed `A2AAgentCard`, with a condition on `signature_status`. The operator can so send `tls_error` and `timeout` to the network team, and drift and `invalid_card` to the owners. The plugin itself notifies nobody.

**Limits of the fetch.** The address is typed in by users, so the fetch must not become a way to read other content of the internal network. Whoever may change `card_url` can still read every AgentCard at an allowed address, and can learn from the result whether such an address answers:

- Off by default.
- `https` only, on the ports in `FETCH_ALLOWED_PORTS`, with certificate check. The check cannot be turned off; private certificates need `FETCH_CA_BUNDLE`.
- The host name is resolved once, every returned address is checked, and the connection goes to a checked address, with the original name for TLS and the `Host` header. A second name lookup can so not lead elsewhere.
- Loopback, link-local (which includes the usual IPv4 metadata address of cloud providers), multicast, unspecified and reserved addresses are always refused, and so is `fd00:ec2::254`, the IPv6 metadata address of Amazon EC2. An allowed prefix should not contain the metadata address of another provider. Private and other non-public addresses are refused unless they lie in `FETCH_ALLOWED_PREFIXES`. An operator with internal agents lists their networks there. An IPv6 address that contains an IPv4 address is judged by both. One refused address refuses the whole fetch.
- Redirects are not followed; a 3xx answer is an `http_error`. Proxy settings are not used, because a proxy would resolve the name itself.
- At most 1 MiB, counted while reading and without content compression; 5 seconds to connect and 30 seconds in total.
- `GET` only, with `Accept: application/json` and `A2A-Version: 1.0`, without credentials or cookies. Only status 200 is a success.
- Only a document that satisfies rules 1 to 5 is stored or shown. The error text names the kind of failure and not the resolved address.

## Design risks

- **Source of truth.** Agents publish their own cards. The plugin treats the declared card as the approved state and the observed card as evidence. This is a choice of this design, not an A2A rule.
- **Canonical form.** Section 8.4.1 lets signers and verifiers differ in details, for example in unknown fields or empty objects. A valid signature could then show as `invalid`. The status is therefore a warning and never refuses a card.
- **Later protocol versions.** A later 1.x release may add fields. They are kept in the document and compared, but are not shown as rows until the plugin knows them.
- **Not included: the extended card** (section 3.1.11). Fetching it needs a credential for each agent, and the plugin has no protected place to hold one.
- **Not included: discovery through DNS and checks of workload identities.** Both rest on unfinished IETF work.
- **Not included: links to records of other AI plugins.** `external_reference` holds a text instead, so that the plugin needs no other one.
- **Secrets.** Rules 5, 10 and 13 recognise private keys, a few key names and credentials in URLs. A secret in a description, in the parameters of an extension or in a reference field is stored, can be read by everyone who may see the card, and enters the change log.
- **Proxy.** The fetch uses no proxy. Agents that can be reached only through a proxy cannot be fetched.
- **Overlap.** Overlap with other plugins was not examined in depth.

## Sources

Read on 21 December 2026:

- A2A specification text (`docs/specification.md` on `main`), sections 3.2.6, 3.6, 4.4, 4.5, 5.5, 5.7, 5.8, 7.1, 8.2, 8.4, 8.6 and 14.3.
- A2A Protocol Buffer definition at `v1.0.0` and on `main`.

Read on 25 December 2026:

- [A2A specification text](https://github.com/a2aproject/A2A/blob/main/docs/specification.md), sections 3.1.11, 3.6, 4.4, 4.5, 5.5, 5.7, 5.8, 7.1, 8.1 to 8.6, 14.3 and Appendix A.
- [A2A Protocol Buffer definition](https://github.com/a2aproject/A2A/blob/v1.0.1/specification/a2a.proto) at `v1.0.0`, at `v1.0.1` and on `main` (card and security messages).
- [A2A releases](https://github.com/a2aproject/A2A/releases) (dates of `v1.0.0` and `v1.0.1`).
- [OpenAPI 3.2.0](https://spec.openapis.org/oas/v3.2.0.html), Security Requirement Object.
- Amazon EC2 user guide, access to instance metadata (IPv6 address).
- NetBox 4.7.6 source: `core/models/jobs.py`, `netbox/settings.py`, `netbox/jobs.py`, `netbox/context_managers.py`, `core/signals.py`, `extras/events.py`, `tenancy/models/contacts.py`, `virtualization/models/virtualmachines.py`.
