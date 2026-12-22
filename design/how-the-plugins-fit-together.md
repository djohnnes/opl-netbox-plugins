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
