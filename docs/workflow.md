# Automation Workflow

## 1. Analyze

Provide the lab PDF or written requirements. Ask the agent to extract:
- Required devices and links
- VLANs and IP networks
- Routing protocols and static routes
- Services and security policies
- Required verification tests
- Missing or ambiguous information

## 2. Plan and approve

Require a proposed device inventory, topology, addressing table, and configuration plan before deployment. Resolve ambiguities rather than allowing the agent to invent assignment-specific requirements.

## 3. Build

Ask the agent to create the topology and configure only supported features. Save to a new filename; do not overwrite source projects.

## 4. Verify

Request evidence such as:
- `show ip interface brief`
- `show ip route`
- `show ip ospf neighbor` (when applicable)
- `show vlan brief`
- `show interfaces trunk`
- `show etherchannel summary` (when applicable)
- `show spanning-tree` (when applicable)
- DHCP bindings and DNS tests
- Ping and traceroute tests
- ACL permit/deny tests

Use commands appropriate to the device and Packet Tracer model.

## 5. Report honestly

Classify every requirement:
- **PASS** — tested successfully with evidence.
- **FAIL** — tested and failed.
- **PARTIAL** — some parts work, others do not.
- **NOT TESTED** — no valid test was performed.

Distinguish configuration presence from successful end-to-end behavior.

## 6. Save and preserve

Save the final project under a new filename, reopen it, and verify that important configurations persist.
