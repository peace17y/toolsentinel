# ToolSentinel

**A local-first policy gateway for MCP tool calls.**

ToolSentinel is an open-source project exploring a simple question:

> What if developers could define, test, and inspect what an AI agent is allowed to do before its tool calls reach the tools?

ToolSentinel is intended to sit between an MCP client and one or more upstream MCP servers. It evaluates tool calls against explicit policies and returns an auditable decision: **allow**, **deny**, or **ask**.

> **Status: pre-alpha / design-and-scaffold stage.** This repository is not yet a security product. Do not rely on it to protect production systems or sensitive data. The initial implementation will be developed and tested before any security claims are made.

## Why ToolSentinel?

AI agents can invoke tools that read files, modify repositories, execute commands, or access external services. Model instructions alone are not a reliable security boundary. ToolSentinel aims to put deterministic policy enforcement at the tool-call boundary.

### Initial goals

- A local MCP stdio gateway.
- Explicit, human-readable YAML policies.
- Default-deny policy behavior.
- Clear allow / deny / ask decisions.
- Interactive approval for supported terminal sessions.
- Local, structured audit events with secret-conscious logging.
- Policy validation and a dry-run/simulation mode.
- Compatibility testing across multiple MCP-capable clients.

### Non-goals for the first release

- An operating-system sandbox or endpoint security product.
- A guarantee that an agent cannot bypass the gateway.
- A cloud control plane or hosted service.
- Automatic trust in model-generated policies.
- Universal support for every agent framework or tool protocol.
- A replacement for filesystem permissions, container isolation, network controls, or backups.

## How it is intended to work

```text
MCP client
   |
   | MCP over stdio
   v
ToolSentinel gateway
   |
   +--> request validation
   +--> policy evaluation
   +--> optional human approval
   +--> redacted audit event
   |
   | MCP over stdio
   v
Upstream MCP server
   |
   +--> filesystem / Git / database / other tools
```

The gateway should expose the upstream server's tool catalogue to the client and evaluate each tool invocation before forwarding it. Denied calls must not be forwarded. The first implementation will focus on MCP stdio transport.

## Planned compatibility approach

ToolSentinel will target multiple MCP-capable clients through the same standard protocol boundary rather than implementing a separate policy engine for each client.

Initial compatibility test targets:

- Claude Code
- Cursor
- VS Code with MCP support
- OpenAI Codex, where the user's installed version supports the required MCP transport/configuration

Compatibility is **planned, not yet certified**. Each client needs a reproducible setup guide and a passing end-to-end test before being listed as supported.

## Quick start

There is no published runnable release yet. The repository scaffold is intentionally minimal:

```bash
git clone https://github.com/REPLACE_WITH_ORG/toolsentinel.git
cd toolsentinel
npm install
npm run build
npm test
```

Commands will become usable as the MVP is implemented. Do not configure an agent to depend on this scaffold for security enforcement.

## Example policy (proposed v1 schema)

```yaml
version: 1
defaults:
  decision: deny

rules:
  - name: allow-project-reads
    tools:
      - filesystem.read_file
    paths:
      - "./project/**"
    decision: allow

  - name: deny-environment-file-access
    tools:
      - filesystem.read_file
      - filesystem.write_file
      - filesystem.delete_file
    paths:
      - "**/.env"
      - "**/.env.*"
    decision: deny

  - name: ask-before-delete
    tools:
      - filesystem.delete_file
    decision: ask
```

This is a design example, not a guarantee that these exact tool names or path patterns are supported yet. The schema, matching semantics, precedence, path normalization, and symlink behavior must be specified and tested before enforcement is considered reliable.

## Security model

ToolSentinel is a **policy gateway**, not a sandbox. It can only mediate calls that pass through it. It cannot stop an agent from using another route to access a resource, nor can it replace OS-level permissions or network isolation.

Read [docs/SECURITY_THREAT_MODEL.md](docs/SECURITY_THREAT_MODEL.md) before experimenting with sensitive resources. Please report suspected vulnerabilities privately using [SECURITY.md](SECURITY.md).

## Project documents

- [Product brief](docs/PRODUCT_BRIEF.md)
- [Architecture](docs/ARCHITECTURE.md)
- [Security threat model](docs/SECURITY_THREAT_MODEL.md)
- [Contribution guide](CONTRIBUTING.md)
- [Initial issue backlog](docs/ISSUES.md)
- [Development plan](docs/ROADMAP.md)
- [Security policy](SECURITY.md)

## Development

Requirements: Node.js 22 LTS or newer compatible LTS, npm, and Git. Exact supported versions will be pinned in CI.

```bash
npm install
npm run typecheck
npm test
npm run build
```

## Principles

1. **Default deny:** unknown tools and unmatched requests are denied by default.
2. **Deterministic enforcement:** policy decisions must not depend on an LLM.
3. **Fail closed:** policy errors, approval timeouts, and unavailable approval channels must not silently allow an action.
4. **Least privilege:** expose only the tools and resources required.
5. **Local-first:** no telemetry or cloud dependency in the initial edition.
6. **Explainability:** every decision should have a machine-readable reason.
7. **Honest security claims:** document what the gateway does not protect against.

## License

Apache-2.0. See [LICENSE](LICENSE).

## Project status

This project is in its foundation stage. Stars, downloads, and compatibility badges will only be claimed from verifiable public data and passing tests. Contributions and design feedback are welcome once the contribution workflow is enabled.
