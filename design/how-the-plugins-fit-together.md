# How the plugins fit together

In this section "plugin N" means OPL-0N or OPL-N (for example, plugin 7 is OPL-07, the agent action ledger).

Each plugin works on its own, with one exception: plugin 7 needs plugin 6. Every other link below is optional and is a text reference or a relation used only when the other plugin is installed.

**Agents (6, 7, 11, 12, 15).**

- Plugin 7 (agent action ledger) **requires** plugin 6 (agent authority registry). It reads `Agent`, reads the refusal, the action class and the script-start flag from the registry's request data, and reads `max_objects_per_run` from the scopes for its run-limit finding. Plugin 6 has no dependency on plugin 7.
- Plugin 11 (MCP server inventory): `McpToolGrant` names the tools of an MCP server that an agent may call. It refers to the agent by text and shows a link to the agent record of plugin 6 when that plugin is installed. Plugins 6 and 11 rest on the same MCP authorization revision (2026-07-28).
- Plugin 12 (A2A agent registry) holds `external_reference` as free text for a reference to an AI system or MCP server record.
- Plugin 15 (AI spend allocation): `CredentialOwner` names the agent of plugin 6 as free text (`agent_reference`).

**AI systems and models (8, 9, 10).**

- Plugin 9 (model supply-chain registry) refers to a system of plugin 8 by text (`ModelDeployment.ai_system_reference`), so the two ship separately. Records of general-purpose AI models belong to plugin 9. Plugin 8's `AISystemDependency` links AI systems to each other, not to plugin 9's records.
- Plugin 8's hardware tab and plugin 10 (GPU partition allocation) both read the core "GPU" module-type profile on `dcim.Module`; no link between them is specified.

**Risk, incidents and spend around the AI system register (8, 13, 14).**

- Plugin 13 (AI threat exposure map): assessments target the five core models only, not records of other plugins.
- Plugin 14 (AI incident register): `AIIncident.ai_system` is a generic relation to plugin 8's AI system model when installed, with `system_name` kept so the incident works without it; `IncidentEvidence.agent_run` refers to a run of plugin 7 by text. Plugin 8 records where a system runs; plugin 14 records what an incident touched.

**Plugins 1 to 5.** Plugins 1 to 5 have no links to each other. Plugin 5 (cryptographic inventory) and plugin 9 both write CycloneDX documents, each with its own code. Plugin 5 finds a certificate of `netbox-ssl` by comparing SHA-256 fingerprints when that plugin is installed, and holds no foreign key to it.

**Regulated register (16).**

- Plugin 16 (regulated ICT asset and service-dependency register) needs no other plugin and no other plugin needs it.
- Its asset records sit on `dcim.Device`, `virtualization.VirtualMachine`, `virtualization.Cluster` and `ipam.Service`. Plugin 8's deployments and plugin 14's affected assets use the same four core models, and plugin 5's protocol endpoints use all of them except clusters, so one device page can show all four tabs; no foreign key joins them.
- Plugin 4's reporting facilities and plugin 16's `LocationCountry` rows both hang on `dcim.Site`; no link between them is specified.

**Power distribution (17).** Plugin 17 (high-density power distribution) hangs off NetBox's own power panels, power feeds, power ports, power outlets, racks, devices and modules, and reads no other plugin's models. A plugin 4 meter point can take a `dcim.PowerFeed` as its source, and a plugin 17 tap-off is tied to exactly one feed, so a meter on a tap-off needs no link between the two. A meter point cannot name a `Busway` or a `PowerShelf`. Both plugins record redundancy, plugin 4 by hand on the reporting facility and plugin 17 on its shelves and backup units; neither writes the other's value. Plugin 10's GPU hosts are among the loads on a rack busbar only because they are ordinary devices with power ports; plugins 10 and 17 have no link to each other.

**Wireless WAN (18).** Plugin 18 (wireless-WAN subscription inventory) needs no other plugin and no other plugin needs it. It has no links to plugins 1 to 15 or to plugin 17. Plugin 16's `IctProvider.provider` points at `circuits.Provider`, the core object that plugin 18's subscriptions, data plans and access point names also point at, so a mobile carrier is one provider object for both and its page can show both tabs; no foreign key joins the two plugins. Plugin 16's `Dependency` can name a `circuits.Circuit` as a target, and a subscription of plugin 18 can name the same circuit in its optional `circuit` field; a `Dependency` target that is plugin 18's subscription itself is not specified by either design.
