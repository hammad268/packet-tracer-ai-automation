# AI-Powered Cisco Packet Tracer Automation

An educational AI-assisted networking automation project using **Hermes Agent**, **Cisco Packet Tracer**, and **Model Context Protocol (MCP)**.

The workflow is designed to turn networking lab instructions into a proposed topology, device configurations, verification steps, and a saved Packet Tracer project.

> **Project status:** Working prototype. Capabilities depend on the Packet Tracer MCP tools and Packet Tracer itself. This repository documents the workflow; it does not include Hermes credentials, private configuration, or the user's local installation.

## What it does

- Analyzes lab PDFs or written networking requirements.
- Identifies missing information and proposes a topology and addressing plan.
- Builds and configures supported network devices in Packet Tracer.
- Automates supported switching and routing tasks, such as VLANs, trunks, static routing, and OSPF.
- Configures supported services and security policies, such as DHCP, DNS, ACLs, and SSH.
- Runs verification checks and reports observed results.
- Saves the resulting `.pkt` project.

Only claim a feature is supported after testing it with your current MCP integration.

## Workflow

1. Open Cisco Packet Tracer on the Windows machine.
2. Start Hermes Agent and connect the configured Packet Tracer MCP integration.
3. Provide a lab PDF or written requirements.
4. Review the agent's proposed topology, addressing, and configuration plan.
5. Approve the plan before deployment.
6. Let the agent build and configure the topology.
7. Request verification and troubleshooting.
8. Open the saved `.pkt` file in Packet Tracer and manually confirm important results.

See [docs/workflow.md](docs/workflow.md) and [docs/setup-guide.md](docs/setup-guide.md).

## Demonstration projects

Add your verified Packet Tracer files under `projects/`:

| Project | Demonstrates | Status |
|---|---|---|
| First Test Lab | Basic device and connectivity automation | Add verified file |
| Smart Campus | VLANs, inter-VLAN routing, DHCP | Add verified file |
| Enterprise Multi-Branch | Multi-router routing and network segmentation | Add verified file |
| University Campus | OSPF, EtherChannel, RSTP, ACLs and failover | Add verified file; document limitations |

Do not describe untested features as working. For example, the University Campus build's WPA2 configuration and wireless-client testing were reported as incomplete; keep that limitation visible unless you later verify a fix.

## Repository layout

```text
.
├── README.md
├── LICENSE
├── .gitignore
├── docs/
├── examples/
├── projects/
└── screenshots/
```

## Requirements

- Windows
- Cisco Packet Tracer (the version used for each demonstration should be documented)
- Hermes Agent
- The Packet Tracer MCP integration/extension used by your setup

Installation and MCP configuration can change between versions. Follow the official documentation for the versions you install. Never publish tokens, passwords, private configuration, or personal machine paths.

## Evidence and reproducibility

For each project, include:
- The `.pkt` file, if you are allowed to share it.
- A short description of the topology and addressing plan.
- Screenshots of the topology and key verification output.
- A test table showing PASS, FAIL, PARTIAL, or NOT TESTED.
- Known limitations and the Packet Tracer/Hermes versions used.

## Security

Before publishing:
- Remove passwords, API keys, tokens, and private MCP settings.
- Review device configurations for reusable credentials.
- Remove personal information and local file paths.
- Check that you have permission to redistribute any included lab PDFs, diagrams, or other materials.

## Author

**Hammad Kamran**  
GitHub: [@hammad268](https://github.com/hammad268)

## Disclaimer

This project is for educational networking simulation. Packet Tracer results are simulated and do not replace testing in a real network.
