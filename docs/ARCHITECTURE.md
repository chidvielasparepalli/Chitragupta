# CHITRAGUPTA Architecture (Draft)

## Contract: intent to auditable action

1. An **input adapter** receives text or voice and assigns a request ID.
2. The **planner** generates proposed steps with explicit expected outcomes.
3. A **policy engine** categorizes each action (read-only, local write, external communication, device action, privileged/destructive action) and asks for appropriate authorization.
4. The **capability registry** resolves installed MCP tools, plugins, and device adapters.
5. The **executor** calls the selected capability with bounded timeouts and safe parameter validation.
6. The **task journal** records permission decisions, tool names, outcomes, timestamps, and recoverable state without leaking secrets.
7. The **response composer** distinguishes verified results from plans, guesses, and errors.

## Security boundaries

- Treat model output, web content, plugin manifests, and MCP tool descriptions as untrusted.
- Permit tool calls only through the policy engine; never execute free-form commands because model text requested it.
- Secret references must resolve through OS credential storage or encrypted secret storage, never plaintext commits.
- Require explicit user approval for system modification, file deletion, financial actions, credential use, and external communication where appropriate.
- Isolate plugins and MCP server permissions and support revocation.
- Device pairing must be authenticated, revokeable, and preferably encrypted in transit.
- Cap retries and use cancellation, output-size limits, and timeout budgets.
- Expose provenance and error details in the journal without disclosing protected information.

## Proposed package responsibilities

| Package | Owns | Does not own |
| --- | --- | --- |
| `core` | planner, execution state, authorization flow | device-specific commands |
| `memory` | storage, retrieval, deletion, data retention | autonomous tool privileges |
| `mcp` | transport, discovery, capability metadata | policy bypass |
| `plugins` | plugin lifecycle, registry, manifest validation | unreviewed arbitrary execution |
| `devices` | desktop and Android adapters | interpreting broad user intent |
| `agents` | task delegation and coordination | bypassing central authorization |

## Design checkpoints

- Compare the existing CHIDVI-556 MCP configuration and plugin loader before changing the contract.
- Audit Dodaios and other candidate integrations for applicable licenses and actual tested functionality before reuse.
- Prefer an adapter approach over copying another project's entire application.
- Build automated tests against simulated capabilities before using a real phone or desktop.

This document is a **design proposal**. No executable services are installed by this commit.
