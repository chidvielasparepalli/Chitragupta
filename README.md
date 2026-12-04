# CHITRAGUPTA

**An autonomous personal intelligence for memory, action, and accountability.**

> Inspired by Chitragupta, the keeper of records in Hindu mythology. This project takes the ideas of memory, traceability, and precise reporting into a user-controlled digital assistant.

**Status:** Early architecture and migration planning. This repository is **not yet a working assistant**.

## Vision

A personal AI system that can understand natural-language instructions, remember useful context with user control, plan multi-step work, securely invoke applications and devices, and report what actually happened.

**CHITRAGUPTA is not a rebranding of CHIDVI-556.** It is a new project intended to learn from the predecessor while preserving its existing working code.

## Intended capabilities

| System | Goal | Current status |
| --- | --- | --- |
| Intelligence and task planning | Understand intent, plan, ask when genuinely necessary | Planned |
| Memory | Searchable, persistent, inspectable and erasable user memories | Planned |
| MCP hub | Discover, connect and safely call stdio and streamable HTTP MCP tools | Planned |
| Plugins | Installable, permissioned application integrations | Planned |
| Desktop control | Observe and interact with supported desktop apps with approval gates | Migration candidate |
| Android control | ADB and an optional authenticated companion integration | Migration candidate |
| Agent orchestration | Delegate specialist tasks, monitor progress and recover from failure | Planned |
| Execution log | Show actual tool calls, results, approvals and errors | Planned |
| Voice and interface | Natural speech, wake-word flow and desktop UI | Migration candidate |

*“Migration candidate” means functionality needs source review, integration and real tests. It does not mean it currently works in this repository.*

## Product principles

1. **Verifiable action:** Never claim work is complete without a supporting tool result or test.
2. **User authority:** Permission-gate sensitive, destructive and externally visible operations.
3. **Least privilege:** Each MCP server and plugin receives only necessary access.
4. **Local-first where practical:** Keep sensitive data on-device by default; encrypt stored secrets.
5. **No silent execution:** Make the execution trail inspectable and interruptible.
6. **Provider independence:** Support configurable models without assuming any subscription includes API usage.
7. **Resilience:** Use timeouts, cancellation, retries with limits, and recoverable task state.
8. **Respect licenses:** Review licenses and notices before incorporating third-party code.

## Architecture (proposed)

```text
Desktop UI / Voice / CLI
          |
   Conversation Gateway
          |
  Intent + Policy Engine
          |
    Task Orchestrator -------- Memory and Task Journal
          |
  Capability Registry
   /       |        \
 MCP Hub  Plugins  Device Adapters
           |        /      \
       Applications Desktop Android
```

## Proposed repository layout

```text
apps/
  desktop/        # future desktop UI
packages/
  core/           # orchestration and policy
  memory/         # context storage and retrieval
  mcp/            # MCP transport and tool discovery
  plugins/        # plugin registry and permissions
  devices/        # desktop and Android adapters
  agents/         # specialist-agent coordination
tests/
docs/
  ARCHITECTURE.md
  ROADMAP.md
```

Directories will be created only as implementation begins. Empty placeholders are intentionally avoided.

## Migration approach

1. Inventory and test CHIDVI-556 functionality.
2. Establish a minimal executable CHITRAGUPTA core and automated tests.
3. Implement MCP registration, discovery, permission checks and tool execution.
4. Port proven desktop and Android adapters behind consistent interfaces.
5. Build inspectable memory and agent orchestration.
6. Integrate UI/voice and end-to-end tests on actual devices.
7. Audit security, third-party licenses and distribution.

No live device control, model integration, or runtime testing has yet been performed for CHITRAGUPTA.

## Reference project

- [CHIDVI-556](https://github.com/chidvielasparepalli/CHIDVI-556), the existing assistant to audit for reusable components.

## License

**Not yet selected.** All rights remain with the respective authors. Do not assume this repository or third-party projects grant a license to reuse their source without reviewing the applicable terms.

---

**Project:** CHITRAGUPTA  
**Mission:** Remember responsibly. Act precisely. Prove every result.
