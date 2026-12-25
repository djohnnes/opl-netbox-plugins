# Roadmap

This roadmap is a proposal. Nothing has been built. Each plugin is described as one whole design, and each is built as one piece; there are no partial milestones. No durations are given.

## The designs

| Plugin | Design document | Subject | Models | Needs another plugin |
| --- | --- | --- | --- | --- |
| OPL-01 | [`netbox-segment-routing`](design/OPL-01-netbox-segment-routing.md) | Segment Routing and SRv6 plan | 12 | none |
| OPL-02 | [`netbox-timing`](design/OPL-02-netbox-timing.md) | Network timing: PTP and SyncE | 4 | none |
| OPL-03 | [`netbox-pon`](design/OPL-03-netbox-pon.md) | Fibre to the home and PON networks | 11 | none |
| OPL-04 | [`netbox-dc-sustainability`](design/OPL-04-netbox-dc-sustainability.md) | Datacenter energy and water reporting | 7 | none |
| OPL-05 | [`netbox-cbom`](design/OPL-05-netbox-cbom.md) | Cryptographic inventory for post-quantum readiness | 7 | none |
| OPL-06 | [`netbox-agent-registry`](design/OPL-06-netbox-agent-registry.md) | Agent authority registry | 7 | none |
| OPL-07 | [`netbox-agent-ledger`](design/OPL-07-netbox-agent-ledger.md) | Agent action ledger | 5 | plugin 6 |
| OPL-08 | [`netbox-ai-register`](design/OPL-08-netbox-ai-register.md) | AI system register | 8 | none |
| OPL-09 | [`netbox-mlbom`](design/OPL-09-netbox-mlbom.md) | Model supply-chain registry | 12 | none |
| OPL-10 | [`netbox-gpu-partitions`](design/OPL-10-netbox-gpu-partitions.md) | GPU partition allocation | 9 | none |
| OPL-11 | [`netbox-mcp-inventory`](design/OPL-11-netbox-mcp-inventory.md) | MCP server inventory | 9 | none |
| OPL-12 | [`netbox-a2a-registry`](design/OPL-12-netbox-a2a-registry.md) | A2A agent registry | 9 | none |
| OPL-13 | [`netbox-ai-threats`](design/OPL-13-netbox-ai-threats.md) | AI threat exposure map | 8 | none |
| OPL-14 | [`netbox-ai-incidents`](design/OPL-14-netbox-ai-incidents.md) | AI incident register | 8 | none |
| OPL-15 | [`netbox-ai-spend`](design/OPL-15-netbox-ai-spend.md) | AI spend allocation | 7 | none |
| OPL-16 | [`netbox-ict-register`](design/OPL-16-netbox-ict-register.md) | Regulated ICT asset and service-dependency register | 23 | none |
| OPL-17 | [`netbox-power-distribution`](design/OPL-17-netbox-power-distribution.md) | High-density power distribution | 9 | none |
| OPL-18 | [`netbox-cellular`](design/OPL-18-netbox-cellular.md) | Wireless-WAN subscription inventory | 11 | none |

Link tables that only join two models and have no pages of their own are not counted. The design documents hold the models with every field, the rules, the imports and exports, and the views. What a plugin leaves out, and why, is listed there under "Design risks".

## Build order

1. **Timing (OPL-02)** is built first. It has the fewest models, it needs no other plugin, and the values of its telecom profiles come from ITU-T Recommendations that anyone can read.
2. The order of the others is open. Only one dependency is fixed: the agent action ledger (OPL-07) comes after the agent authority registry (OPL-06).

What can change the order:

- **Demand is not confirmed** for the cryptographic inventory (OPL-05), AI spend allocation (OPL-15), the regulated ICT register (OPL-16) and the wireless-WAN inventory (OPL-18). They are built after users confirm that they want them.
- **The law may still change** for energy reporting (OPL-04), the AI system register (OPL-08) and the AI incident register (OPL-14).
- **NetBox itself may grow** into the area of high-density power distribution (OPL-17).
- **Data from real cards is needed** for GPU partition allocation (OPL-10): placement tables exist for one GPU model only.
