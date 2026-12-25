# Roadmap

This roadmap is a proposal. Nothing has been built. Milestone 1 of each plugin is its first version; milestone 2 and later hold the items the design defers. OPL-01 is not split; its whole design is one milestone. No durations are given.

## Milestones per plugin

### OPL-01. Segment Routing and SRv6 plan (`netbox-segment-routing`)

**Full design, built as one milestone:** the SRv6 plan with compressed SIDs, flexible algorithms, SR-MPLS and SR Policies; rules 1–14 and the two warnings; allocation; the domain view and the device tab; config-template examples; the drift check.

### OPL-02. Network timing: PTP and SyncE (`netbox-timing`)

**Milestone 1 (first version):** TimingDomain, ClockNode, TimingPort; rules 1–4; the tree view.

**Milestone 2 and later:** budget (rule 5), SyncE (rule 6), source plans, drift check.

### OPL-03. Fibre to the home and PON networks (`netbox-pon`)

**Milestone 1 (first version):** technologies, ports, splitters, segments, ONUs; rules 1–3; the tree with loss figures.

**Milestone 2 and later:** coexistence elements and rule 6, distance (rule 5), planning, capacity report.

### OPL-04. Datacenter energy and water reporting (`netbox-dc-sustainability`)

**Milestone 1 (first version):** facilities with the Annex I fields, meters, readings, the annual report with all 24 fields, Annex III indicators, rules 1–3.

**Milestone 2 and later:** the EnEfG tracker and rule 4, collectors, and the European database format once known.

### OPL-05. Cryptographic inventory for post-quantum readiness (`netbox-cbom`)

**Milestone 1 (first version):** algorithms, cipher suites, endpoints, platform support, migration items; rules 1–3; CBOM import.

**Milestone 2 and later:** export, scanner converters, rule 4.

### OPL-06. Agent authority registry (`netbox-agent-registry`)

**Milestone 1 (first version):** `Agent`, `AgentCredentialPolicy`, `AgentToken`, `ChangeWindow`, `AgentScope`, `AgentScopeRule`; rules 1–9, 11, 12, 13; rule 10 as refusal; the suspend and reinstate buttons; REST, GraphQL, UI. The enforcement path is the documented `pre_save`/`AbortRequest` pattern; its acceptance tests (REST create, update, delete, bulk delete; a UI edit; a CSV import; a cascaded delete) are written first.

**Milestone 2 and later:** pre-approved grants (`ApprovalGrant`: a named approver, one scope rule, an expiry, single use) so that rule 10 can allow an approved write; rule 14 as a computed report; an import from a SPIFFE registration list; a check of OAuth audience claims through an optional gateway integration; a monthly confirmation task (a plugin system job, see OPL-07) that asks the responsible contact to confirm each active agent.

### OPL-07. Agent action ledger (`netbox-agent-ledger`)

**Milestone 1 (first version):** `AgentRun`, `AgentAction`, `AgentActionChange`, `LedgerFinding` (kinds `unattributed_change`, `token_without_run`, `run_limit_exceeded`, `closed_run_activity`); rules 1–8, 10, 11; attribution steps 1, 3, 4 and 5; the unattributed scan as a daily system job; the run page and the unattributed view; REST, GraphQL, UI.

**Milestone 2 and later:** `traceparent` matching (step 2); `ApprovalRecord` with the branching reference and rule 9; the chain hash with its nightly check (rule 12); `agent_not_active` findings; the object history tab; export; OTLP export.

### OPL-08. AI system register (`netbox-ai-register`)

**Milestone 1 (first version):** `AISystem`, `AISystemDeployment`, `AIAssessment`, `AIRegistration`, `AIRegistrationItem`, `AILogStore`, `RegulatoryCalendar`; rules 1–18; the two side effects; the host tabs; the registration pack; the readiness API.

**Milestone 2 and later:** a `dcim.Module` tab and an Annex IV hardware view (hosts, sites and their GPU modules); an `AISystemDependency` table linking systems to systems and to OPL-09's (`netbox-mlbom`) `ModelArtifact`, with an acyclic check; Annex IX records (registration of real-world testing under Art. 60); general-purpose AI model records (Arts. 51, 53), which belong with OPL-09; the further Art. 3(8) operator roles; readiness dashboards by tenant and site; a deadline view driven by the calendar; imports from GRC tools.

### OPL-09. Model supply-chain registry (`netbox-mlbom`)

**Milestone 1 (first version):** `ModelArtifact`, `ModelMetric`, `ArtifactHash`, `ModelLicense`, `Dataset`, `DatasetUse`, `ModelLineage`, `ModelDeployment`, `ModelFileLocation`, `ExportJob`; rules 1–14; host tabs; CycloneDX 1.7 JSON export.

**Milestone 2 and later:** CycloneDX 1.6 and 1.7 import with dry run and a round-trip test (import, export, compare every mapped field; unmapped fields kept in `properties_unmapped`); SPDX 3.0.1 JSON-LD export and import; per-tenant licence policies (allowed classes, blocked SPDX ids, environments) applied to deployments and to training datasets; a `loaded_digest` field on deployments with an "unverified weights" warning when it matches no hash; signature records; SPDX License List validation; `energyConsumption` and the remaining model-card fields (`considerations`, graphics); a real FK to OPL-08 (`netbox-ai-register`) systems.

### OPL-10. GPU partition allocation (`netbox-gpu-partitions`)

**Milestone 1 (first version):** `MigGpuModel`, `MigProfile`, `MigPlacement` with the import command; `GpuPartitionPlan`, `PartitionInstance` with rules 1 to 11; the GPU tab; the suggest action; REST and GraphQL. Seeded with the H100 80GB, A100 40GB, A30 24GB and B200 180GB profile rows and the A100 40GB placement rows from the guide.

**Milestone 2 and later:** `DeviceIdentity` and `GpuNodePolicy` (rules 12 to 14) and the collector format; `TenantGpuQuota` (rule 15) and the tenant view; the drift report; a DRA partitionable-device view (counter sets); further GPU models.

### OPL-11. MCP server inventory (`netbox-mcp-inventory`)

**Milestone 1 (first version):** `McpServer`, `McpPackage`, `McpRemote`, `McpInput`, `McpDeployment`, `McpExposedSystem`; rules 1 to 14; `server.json` import, export and the validate action for schema 2025-12-11; the device, VM and site tabs.

**Milestone 2 and later:** registry mirroring; icons; the reports; the tool-grant link to the agent authority registry (OPL-06, `netbox-agent-registry`), whose timing depends on that plugin (open question Q6); further schema versions as the registry publishes them; tool annotations once their names are checked (open question Q1).

### OPL-12. A2A agent registry (`netbox-a2a-registry`)

**Milestone 1 (first version):** A2AAgent, A2AAgentCard, A2AInterface, A2ASkill, A2ASecurityScheme, A2ASecurityRequirement, A2ACardFetch; JSON import; rules 1 to 13; the device, VM and service views; the fetch job with digest drift; the five reports.

**Milestone 2 and later:** signature verification (JWS over the JCS form, section 8.4.3); extended-card fetch with stored credentials; an `A2AExtension` child table; links to records of other AI plugins through a generic relation; links to DNS records (`netbox-dns`) if DNS discovery is standardised; links to workload identity records.

### OPL-13. AI threat exposure map (`netbox-ai-threats`)

**Milestone 1 (first version):** catalogue models, the ATLAS importer and the OWASP fixture import, `ExposureAssessment` and `ExposureMitigation` with the five core targets, rules 1 to 12, the target tabs, the four reports, the matrix view.

**Milestone 2 and later:** targets from other AI plugins (OPL-08 (`netbox-ai-register`), OPL-11 (`netbox-mcp-inventory`), OPL-12 (`netbox-a2a-registry`)) with infrastructure adapters; NIST AI 100-2 classes; bulk assessment ("assess all targets of a tenant against these techniques"); scheduled expiry notifications; export of an assessment snapshot for auditors; a diff view between two releases.

### OPL-14. AI incident register (`netbox-ai-incidents`)

**Milestone 1 (first version):** `ReportingRule`, `ReportingAuthority`, `AIIncident` (with `ContactsMixin`), `IncidentClock`, `IncidentReport`, `IncidentAffectedAsset`; rules 1 to 11 and 13; the dashboard and the device tab.

**Milestone 2 and later:** `IncidentEvidence`, `OtherRegimeNotice`, rules 12 and 14 to 16, reminders, the other core-object tabs, the mapping to the Commission template.

### OPL-15. AI spend allocation (`netbox-ai-spend`)

**Milestone 1 (first version):** `SpendSource`, `CredentialOwner`, `CostAllocationRule`, `AllocationShare`, `AllocationRun`, `AllocationResult`; rules 1 to 7 and 10 to 13; the CSV allocation command; the tenant spend view.

**Milestone 2 and later:** agent registry link and rule 9, rule 8, `SelfHostedInferenceCost` and rule 14, the FOCUS-shaped export, Parquet, the worklist, webhooks.

### OPL-16. Regulated ICT asset and service-dependency register (`netbox-ict-register`)

**Milestone 1 (first version):** the rule data models (`RuleSet`, `RuleSetActivation`, `CodeList`, `CodeListEntry`, `FieldRequirement`, `RuleDeadline`) with the rows of the two DORA rule sets; `LegalEntity`, `EntityBranch`, `IctProvider`, `BusinessFunction`, `ContractualArrangement`, `ArrangementUse`, `ArrangementService`, `ServiceDataLocation`, `SupplyChainLink`, `ServiceAssessment`, `RegisterReport`, `OptionDefinition`, `AssetRecord`, `Dependency`, `LocationCountry`; rules 1 to 18; the function, arrangement and report pages; the core-object tabs; the asset inventory view; the CSV export of the fifteen tables.

**Milestone 2 and later:** the NIS2 rule set with `ProviderOffering`; the UK rule sets with `AssetDesignation`, rules 20 and 21 and a table of the code's measures with their deadlines; rule 19; a group view across entities; a copy of the change history that outlives NetBox's change-log retention; the xBRL-CSV filing package once the taxonomy is read; plugin 8's AI system model as a `Dependency` target.

### OPL-17. High-density power distribution (`netbox-power-distribution`)

**Milestone 1 (first version):** `Busway`, `TapOff`, `RackBusbar`, `BusbarConnection`, `PowerShelf`, `BackupUnit`, `PowerFinding`; rules 1 to 15; the standard views and the power panel, busway, rack and device views; REST and GraphQL.

**Milestone 2 and later:** `PowerRack` with its output panel (rule 17); `RackPowerBudget` (rule 18); leg balance per busway (rule 16); import of saved Redfish responses with observed battery health (rule 19); a row view across the racks one power rack serves.

### OPL-18. Wireless-WAN subscription inventory (`netbox-cellular`)

**Milestone 1 (first version):** CellularModem, SimSlot, SimCard, Euicc, SimProfile, MobileSubscription, DataPlan, AccessPointName; rules 1–16; the device tab, the contract report, CSV import.

**Milestone 2 and later:** OutOfBandPath and rule 17; SatelliteTerminal; EuiccManager; the remaining `ProfileInfo` elements; 5G subscription identifiers that are not IMSI-based.

## Suggested build order

In this section "plugin N" means OPL-0N or OPL-N. The order is a proposal. It weighs how settled each plugin's standard is, which plugins depend on others, and how strong the overlap with existing products is. It can change when an open question is answered.

**Plugins 1 to 5** are proposed in this order:

1. **PON (plugin 3).** The clearest gap, recorded demand, and a validation anchored in G.671, G.652 and the PON Recommendations.
2. **Energy reporting (plugin 4).** A yearly legal deadline, and its field list is complete.
3. **SRv6 (plugin 1).** Mature RFCs.
4. **Timing (plugin 2).** Its numbers still need the ITU clause texts.
5. **Cryptographic inventory (plugin 5).** It competes with a free recipe; build only after users confirm they want it.

**Plugins 6 to 15** are proposed in this order:

1. **AI threat exposure map (plugin 13).** Its source is a versioned, machine-readable data release with a known licence (ATLAS 2026.11, format 6.2.0, Apache 2.0); it needs no other plugin; no NetBox plugin covering ATLAS was found.
2. **Agent authority registry (plugin 6).** Plugin 7 depends on it, and plugins 11 and 15 link to it. Its enforcement path is confirmed in the NetBox 4.7.6 code, with the acceptance tests written first. Overlap with NetBox Labs Agents is real but limited to Cloud.
3. **Agent action ledger (plugin 7).** Built directly after plugin 6, on the same facts; its identity and trace join is strongest on Community NetBox.
4. **A2A agent registry (plugin 12).** The A2A protocol 1.0 is released and its `.proto` definition is identical at `v1.0.0` and on `main`; no competing record was found.
5. **Model supply-chain registry (plugin 9).** CycloneDX 1.7 is released; the exported schema must first be pinned to the released file. It can ship before plugin 8, since the two link by text.
6. **MCP server inventory (plugin 11).** The registry it follows is still in preview, so it comes after plugins with stable formats; its schema version is stored per record.
7. **GPU partition allocation (plugin 10).** Before building, the NetBox Labs/NVIDIA plugin's models must be read, and placement tables captured from real cards of the GPU models in scope.
8. **AI system register (plugin 8).** Regulation (EU) 2026/1744 must be read in the Official Journal and Annex VIII confirmed first; the high-risk dates already moved once in 2026.
9. **AI incident register (plugin 14).** It waits for the same reading of Regulation 2026/1744 and for legal advice on day counting and on whether an incomplete initial report stops the clock; it gains from plugin 8 being in place.
10. **AI spend allocation (plugin 15).** FOCUS 1.5 was published on 3 December 2026 and providers' support is not confirmed; overlap with FinOps platforms is high. Build only after a FinOps user confirms the join is wanted.

**Plugins 16 to 18** are not yet ranked against each other:

- **Regulated ICT register (plugin 16).** Its template columns are read in the Official Journal as corrected on 19 September 2025, and it needs no other plugin. It competes with a schema file for NetBox Labs' Custom Objects plugin, and the accepted filing format is not yet read. Build only after users confirm they want the rules, the derived columns and the template export over a schema file.
- **High-density power distribution (plugin 17).** It needs no other plugin, and its reference documents are released (Open Rack V3 specifications, Mt. Diablo 1.0.0 of October 2026, Redfish schemas). Before building, the maintainers' intention for core's power model must be asked, since core's physical model is still being extended; the busbar's current rating and the power rack's row-level equipment are open questions. Build the busway and rack busbar models first; the power rack waits for the 800 V DC documents to be read.
- **Wireless-WAN subscription inventory (plugin 18).** Its identifier rules are anchored in 3GPP TS 23.003, ITU-T E.118, E.212 and E.164 and GSMA SGP.22, SGP.29 and SGP.32, but the recorded demand is one community thread. Build only after users confirm they want it.
