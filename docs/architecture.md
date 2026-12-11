# Architecture

## High-level components

1. **User input** — a lab PDF or written networking requirements.
2. **Hermes Agent** — interprets requirements, asks for missing information, plans work, and coordinates tools.
3. **Packet Tracer MCP integration** — exposes supported Packet Tracer actions to the agent.
4. **Cisco Packet Tracer** — desktop simulation environment where devices, links, and configurations are created.
5. **Verification** — the agent and user inspect device state and run connectivity/policy tests.
6. **Project output** — a saved `.pkt` file plus evidence and a test report.

## Important boundary

The exact MCP tools and supported operations depend on the installed integration and versions. Do not assume every Packet Tracer GUI feature is controllable through MCP. Record unsupported or untested features in each project's report.

## Suggested architecture diagram

Add a diagram or screenshot here showing:

`Lab PDF / Instructions -> Hermes Agent -> Packet Tracer MCP -> Cisco Packet Tracer -> Verification -> .pkt + Report`
