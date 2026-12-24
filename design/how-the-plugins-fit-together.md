# How the plugins fit together

In this section "plugin N" means OPL-0N or OPL-N (for example, plugin 7 is OPL-07, the agent action ledger).

Every link below is optional unless stated: each plugin works on its own, and a link to another plugin is a text reference, a generic relation used only when the other plugin is installed, or a later-version item.

**Agents (6, 7, 11, 12, 15).**

- Plugin 7 (agent action ledger) **requires** plugin 6 (agent authority registry). It reads `Agent`, the scopes and their rules to stamp each action with its blast-radius class, reads `max_objects_per_run` for its run-limit finding, and reads the refusal marker the registry sets on a request. Plugin 6 has no dependency on plugin 7.
- Plugin 11 (MCP server inventory): the later `McpToolGrant` links an MCP server to an agent record of plugin 6, naming the tools that agent may call. Plugins 6 and 11 rest on the same MCP authorization revision (2026-07-28).
- Plugin 12 (A2A agent registry) holds `external_reference` as free text for a reference to an AI system or MCP server record; generic links to records of other AI plugins are a later item.
- Plugin 15 (AI spend allocation): `CredentialOwner.agent` is a generic relation to plugin 6's agent model; rule 9 (later) checks the contact against the agent's `responsible_contact`, and the agent page shows its credentials and spend (later).

**AI systems and models (8, 9, 10).**

- Plugin 9 (model supply-chain registry) refers to a system of plugin 8 by text (`ModelDeployment.ai_system_reference`); a real foreign key across the two optional plugins is a later item. Plugin 8 is the consumer of plugin 9's records for Annex IV 2(a) and 2(d), and general-purpose AI model records belong with plugin 9. Plugin 8's later `AISystemDependency` links systems to plugin 9's `ModelArtifact`. Whether the two ship separately or together is open.
- Plugin 8's later Annex IV hardware view and plugin 10 (GPU partition allocation) both read the core "GPU" module-type profile on `dcim.Module`; no link between them is specified.

**Risk, incidents and spend around the AI system register (8, 13, 14).**

- Plugin 13 (AI threat exposure map): targets from plugins 8, 11 and 12, with infrastructure adapters, are a later item; until then assessments target the five core models.
- Plugin 14 (AI incident register): `AIIncident.ai_system` is a generic relation to plugin 8's AI system model when installed, with `system_name` kept so the incident works without it; the later `IncidentEvidence.agent_run` links to plugin 7's run or action records. Which of plugins 8 and 14 owns "deployment" and "affected infrastructure" must be decided once; plugin 14 keeps affected assets itself and only references the system.

**Plugins 1 to 5.** Plugins 1 to 5 have no links to each other. Plugin 5 (cryptographic inventory) and plugin 9 both write CycloneDX documents; a shared export library is a design option. Plugin 5 also references `netbox-ssl`'s certificate model when that plugin is installed.

**Regulated register (16).**

- Plugin 16 (regulated ICT asset and service-dependency register) needs no other plugin and no other plugin needs it.
- Its asset records sit on `dcim.Device`, `virtualization.VirtualMachine`, `virtualization.Cluster` and `ipam.Service`. Plugin 8's deployments and plugin 14's affected assets use the same four core models, and plugin 5's protocol endpoints use all of them except clusters, so one device page can show all four tabs; no foreign key joins them.
- Later item of plugin 16: a `Dependency` target that is plugin 8's AI system model when that plugin is installed, so that an AI system can be listed among the resources a business function depends on.
- A proposal for plugin 14's later version, not in its design: a line on the incident page naming the business functions that depend on an affected asset.
- Plugin 4's reporting facilities and plugin 16's `LocationCountry` rows both hang on `dcim.Site`; no link between them is specified.

**Power distribution (17).** Plugin 17 (high-density power distribution) hangs off NetBox's own power panels, power feeds, power ports, power outlets, racks, devices and modules, and reads no other plugin's models. One link is possible and not yet specified: a plugin 4 meter point can take a `dcim.PowerFeed` as its `source`, and a plugin 17 tap-off is tied to exactly one feed, so a meter on a tap-off needs nothing new; whether a meter point should also be able to name a `Busway` or a `PowerShelf` directly is open. The redundancy scheme of plugin 17's shelves and backup units uses the same kind of scheme names (N+1; plugin 4 writes 2N where plugin 17 writes N+N) as plugin 4's `power_redundancy` field, but plugin 4 records that value by hand on the reporting facility and plugin 17 does not write it. Plugin 10's GPU hosts are among the loads on a rack busbar only because they are ordinary devices with power ports; plugins 10 and 17 have no link to each other.

**Wireless WAN (18).** Plugin 18 (wireless-WAN subscription inventory) needs no other plugin and no other plugin needs it. It has no links to plugins 1 to 15 or to plugin 17. Plugin 16's `IctProvider.provider` points at `circuits.Provider`, the core object that plugin 18's subscriptions, data plans and access point names also point at, so a mobile carrier is one provider object for both and its page can show both tabs; no foreign key joins the two plugins. Plugin 16's `Dependency` can name a `circuits.Circuit` as a target, and a subscription of plugin 18 can name the same circuit in its optional `circuit` field; a `Dependency` target that is plugin 18's subscription itself is not specified by either design.
