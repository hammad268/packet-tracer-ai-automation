<!-- Header banner -->
<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=6,11,20&height=230&section=header&text=AI-Powered%20Packet%20Tracer%20Automation&fontSize=38&fontColor=ffffff&animation=fadeIn&fontAlignY=36&desc=Hermes%20Agent%20%2B%20Model%20Context%20Protocol%20%2B%20Cisco%20Packet%20Tracer&descSize=18&descAlignY=58" alt="AI-Powered Packet Tracer Automation banner" />

<!-- Typing animation -->
<div align="center">

<a href="https://github.com/hammad268/packet-tracer-ai-automation">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=20&pause=1100&color=00BCEB&center=true&vCenter=true&width=760&height=50&lines=Lab+PDF+%E2%86%92+proposed+topology;Plan+%E2%86%92+Approve+%E2%86%92+Build+%E2%86%92+Verify;VLANs+%7C+OSPF+%7C+DHCP+%7C+DNS+%7C+ACLs+%7C+SSH;Save+the+.pkt+and+report+honestly" alt="Typing animation describing the workflow" />
</a>

<br/>

![Status](https://img.shields.io/badge/status-working%20prototype-orange?style=for-the-badge)
![Cisco Packet Tracer](https://img.shields.io/badge/Cisco-Packet%20Tracer-1BA0D7?style=for-the-badge&logo=cisco&logoColor=white)
![MCP](https://img.shields.io/badge/Model%20Context%20Protocol-MCP-7c3aed?style=for-the-badge)
![Platform](https://img.shields.io/badge/platform-Windows-0078D6?style=for-the-badge&logo=windows&logoColor=white)
![License](https://img.shields.io/badge/license-MIT-green?style=for-the-badge)

</div>

---

## Overview

An educational AI-assisted networking automation project using **Hermes Agent**, **Cisco Packet Tracer**, and **Model Context Protocol (MCP)**.

The workflow turns networking lab instructions into a **proposed topology, device configurations, verification steps, and a saved Packet Tracer project**.

> **Project status:** Working prototype. Capabilities depend on the Packet Tracer MCP tools and Packet Tracer itself. This repository documents the workflow; it does not include Hermes credentials, private configuration, or the user's local installation.

<div align="center">
  <img src="assets/pipeline.svg" alt="Animated pipeline: Lab PDF to Hermes Agent to MCP Tools to Packet Tracer to Verification to .pkt and Report" width="100%" />
</div>

---

## What it does

| | Capability |
|---|---|
| 📄 | Analyzes lab PDFs or written networking requirements |
| ❓ | Identifies missing information and proposes a topology and addressing plan |
| 🛠️ | Builds and configures supported network devices in Packet Tracer |
| 🔀 | Automates supported switching and routing tasks, such as VLANs, trunks, static routing, and OSPF |
| 🔐 | Configures supported services and security policies, such as DHCP, DNS, ACLs, and SSH |
| ✅ | Runs verification checks and reports observed results |
| 💾 | Saves the resulting `.pkt` project |

> Only claim a feature is supported after testing it with your current MCP integration.

---

## Architecture

```mermaid
flowchart LR
    A[Lab PDF / Instructions] --> B[Hermes Agent]
    B --> C[Packet Tracer MCP]
    C --> D[Cisco Packet Tracer]
    D --> E[Verification]
    E --> F[.pkt + Report]
    E -. troubleshoot and retest .-> B
```

The exact MCP tools and supported operations depend on the installed integration and versions. Do not assume every Packet Tracer GUI feature is controllable through MCP.

More detail: [docs/architecture.md](docs/architecture.md)

---

## Workflow

1. **Open** Cisco Packet Tracer on the Windows machine.
2. **Connect** Hermes Agent to the configured Packet Tracer MCP integration.
3. **Provide** a lab PDF or written requirements.
4. **Review** the agent's proposed topology, addressing, and configuration plan.
5. **Approve** the plan before deployment.
6. **Build**: the agent creates and configures the topology.
7. **Verify** and troubleshoot.
8. **Confirm**: open the saved `.pkt` file in Packet Tracer and manually check important results.

See [docs/workflow.md](docs/workflow.md) and [docs/setup-guide.md](docs/setup-guide.md).

<details>
<summary><b>Example verification commands</b> (click to expand)</summary>

<br/>

```text
show ip interface brief
show ip route
show ip ospf neighbor
show vlan brief
show interfaces trunk
show etherchannel summary
show spanning-tree
```

Plus DHCP bindings, DNS tests, ping and traceroute, and ACL permit/deny tests. Use commands appropriate to the device and Packet Tracer model.

</details>

<details>
<summary><b>Sample automation prompt</b> (click to expand)</summary>

<br/>

See [examples/sample-automation-prompt.md](examples/sample-automation-prompt.md). The key rules are: ask about missing details instead of inventing them, wait for approval, save under a new `.pkt` filename, and never fabricate command output or test results.

</details>

---

## Honest reporting

Every requirement is classified using only these four statuses:

| Status | Meaning |
|---|---|
| ![PASS](https://img.shields.io/badge/PASS-2ea44f?style=flat-square) | Tested successfully, with evidence |
| ![FAIL](https://img.shields.io/badge/FAIL-d73a49?style=flat-square) | Tested and failed |
| ![PARTIAL](https://img.shields.io/badge/PARTIAL-dbab09?style=flat-square) | Some parts work, others do not |
| ![NOT TESTED](https://img.shields.io/badge/NOT%20TESTED-6a737d?style=flat-square) | No valid test was performed |

Configuration being present is not the same as end-to-end behavior working. See [examples/sample-verification-report.md](examples/sample-verification-report.md) and [docs/supported-features.md](docs/supported-features.md).

---

## Demonstration projects

Add your verified Packet Tracer files under `projects/`:

| Project | Demonstrates | Status |
|---|---|---|
| First Test Lab | Basic device and connectivity automation | Add verified file |
| Smart Campus | VLANs, inter-VLAN routing, DHCP | Add verified file |
| Enterprise Multi-Branch | Multi-router routing and network segmentation | Add verified file |
| University Campus | OSPF, EtherChannel, RSTP, ACLs and failover | Add verified file; document limitations |

> Do not describe untested features as working. For example, the University Campus build's WPA2 configuration and wireless-client testing were reported as incomplete; keep that limitation visible unless you later verify a fix. See [docs/limitations.md](docs/limitations.md).

---

## Repository layout

```text
.
├── README.md
├── LICENSE
├── .gitignore
├── assets/          # animated pipeline diagram
├── docs/            # workflow, setup, architecture, limitations
├── examples/        # sample prompt, requirements, verification report
├── projects/        # verified .pkt files
└── screenshots/     # real screenshots of your sessions
```

---

## Requirements

- Windows
- Cisco Packet Tracer (document the version used for each demonstration)
- Hermes Agent
- The Packet Tracer MCP integration/extension used by your setup

Installation and MCP configuration can change between versions. Follow the official documentation for the versions you install.

---

## Evidence and reproducibility

For each project, include:

- [ ] The `.pkt` file, if you are allowed to share it
- [ ] A short description of the topology and addressing plan
- [ ] Screenshots of the topology and key verification output
- [ ] A test table showing PASS, FAIL, PARTIAL, or NOT TESTED
- [ ] Known limitations and the Packet Tracer/Hermes versions used

---

## Security

Before publishing:

- Remove passwords, API keys, tokens, and private MCP settings.
- Review device configurations for reusable credentials.
- Remove personal information and local file paths.
- Check that you have permission to redistribute any included lab PDFs, diagrams, or other materials.

---

## Author

<table>
  <tr>
    <td align="center">
      <a href="https://github.com/hammad268">
        <img src="https://github.com/hammad268.png" width="90" style="border-radius:50%" alt="Hammad Kamran" /><br/>
        <b>Hammad Kamran</b>
      </a><br/>
      <sub>@hammad268</sub>
    </td>
  </tr>
</table>

---

## Disclaimer

This project is for educational networking simulation. Packet Tracer results are simulated and do not replace testing in a real network.

<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=6,11,20&height=120&section=footer" alt="footer" />
