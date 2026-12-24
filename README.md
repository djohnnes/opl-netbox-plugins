# OPL NetBox plugins

OPL is an independent open-source project that builds eighteen plugins for
[NetBox](https://github.com/netbox-community/netbox) 4.7, each covering a domain NetBox core
does not model today. This repository is the project's front page: the overview, the
designs, the roadmap and the community place (Discussions) for all the plugin repositories.
It holds no plugin code.

Independent project, not affiliated with or endorsed by NetBox Labs. NetBox is a trademark of NetBox Labs.

**Status: design phase.** No plugin has a data model or a release yet. The designs live in
[`design/`](design/) and the plan in [`ROADMAP.md`](ROADMAP.md).

## The plugins

Each plugin is its own repository and Python package, identified by its OPL id.

<!-- plugins-table:start -->
| OPL id | Repository | Scope | Status |
| --- | --- | --- | --- |
| OPL-01 | [`netbox-segment-routing`](https://github.com/djohnnes/netbox-segment-routing) | Segment routing: SR-MPLS and SRv6 | design phase |
| OPL-02 | [`netbox-timing`](https://github.com/djohnnes/netbox-timing) | Network timing: PTP and SyncE | design phase |
| OPL-03 | [`netbox-pon`](https://github.com/djohnnes/netbox-pon) | Passive optical networks | design phase |
| OPL-04 | [`netbox-dc-sustainability`](https://github.com/djohnnes/netbox-dc-sustainability) | Data centre sustainability | design phase |
| OPL-05 | [`netbox-cbom`](https://github.com/djohnnes/netbox-cbom) | Cryptography bill of materials | design phase |
| OPL-06 | [`netbox-agent-registry`](https://github.com/djohnnes/netbox-agent-registry) | Agent registry | design phase |
| OPL-07 | [`netbox-agent-ledger`](https://github.com/djohnnes/netbox-agent-ledger) | Agent ledger | design phase |
| OPL-08 | [`netbox-ai-register`](https://github.com/djohnnes/netbox-ai-register) | AI system register | design phase |
| OPL-09 | [`netbox-mlbom`](https://github.com/djohnnes/netbox-mlbom) | Machine learning bill of materials | design phase |
| OPL-10 | [`netbox-gpu-partitions`](https://github.com/djohnnes/netbox-gpu-partitions) | GPU partitions | design phase |
| OPL-11 | [`netbox-mcp-inventory`](https://github.com/djohnnes/netbox-mcp-inventory) | MCP server inventory | design phase |
| OPL-12 | [`netbox-a2a-registry`](https://github.com/djohnnes/netbox-a2a-registry) | Agent-to-agent endpoint registry | design phase |
| OPL-13 | [`netbox-ai-threats`](https://github.com/djohnnes/netbox-ai-threats) | AI threat catalogue | design phase |
| OPL-14 | [`netbox-ai-incidents`](https://github.com/djohnnes/netbox-ai-incidents) | AI incident records | design phase |
| OPL-15 | [`netbox-ai-spend`](https://github.com/djohnnes/netbox-ai-spend) | AI spend tracking | design phase |
| OPL-16 | [`netbox-ict-register`](https://github.com/djohnnes/netbox-ict-register) | ICT asset and service register | design phase |
| OPL-17 | [`netbox-power-distribution`](https://github.com/djohnnes/netbox-power-distribution) | High-density power distribution | design phase |
| OPL-18 | [`netbox-cellular`](https://github.com/djohnnes/netbox-cellular) | Wireless-WAN subscription inventory | design phase |
<!-- plugins-table:end -->

How the plugins relate is described in
[`design/how-the-plugins-fit-together.md`](design/how-the-plugins-fit-together.md); the rules
every design follows are in [`design/common-design-rules.md`](design/common-design-rules.md).

## Community and contributions

The project does not accept contributions (pull requests or patches); the code is
maintained by its author alone. See [CONTRIBUTING.md](CONTRIBUTING.md).

- **Questions and news:** [Discussions](https://github.com/djohnnes/opl-netbox-plugins/discussions)
  in this repository serve all the plugin repositories ([SUPPORT.md](SUPPORT.md)).
- **Bugs:** use the bug report form of the repository concerned; the maintainer fixes
  confirmed bugs.
- **Security:** report privately, as described in [SECURITY.md](SECURITY.md).

The [code of conduct](CODE_OF_CONDUCT.md) applies in issues and discussions. Governance is
described in [GOVERNANCE.md](GOVERNANCE.md).

## Professional services

The plugins are maintained by David Johnnes. Available for hire: installation and
integration with your systems, data migration into a plugin, custom extensions, and
upgrades to new NetBox versions. See [SERVICES.md](SERVICES.md), or write to
<David.johnnes@gmail.com>.

## Licence

Apache License 2.0, see [LICENSE](LICENSE) and [NOTICE](NOTICE). Maintainer: David Johnnes.
