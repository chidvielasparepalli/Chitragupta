# CHITRAGUPTA Implementation Roadmap

All items below are planned unless marked complete.

## Phase 0: repository baseline
- [x] Create initial project README and architecture outline
- [x] Record a staged implementation roadmap
- [ ] Choose runtime, package boundaries and dependency strategy after predecessor audit
- [ ] Review third-party license obligations
- [ ] Add minimum runnable application and CI tests

## Phase 1: trust and execution kernel
- [ ] Define typed capability manifests and execution result envelopes
- [ ] Implement allow/deny/approval decisions
- [ ] Implement audit journal, timeouts and cancellation
- [ ] Write mock-provider end-to-end tests

## Phase 2: MCP-first capability hub
- [ ] Load configurable stdio MCP servers
- [ ] Add streamable HTTP MCP transport
- [ ] Implement tool discovery, permissions, health checks and failure isolation
- [ ] Secure credentials and server configuration
- [ ] Test success, timeout, malformed response and untrusted tool metadata

## Phase 3: device integration
- [ ] Audit CHIDVI-556 desktop and Android implementations
- [ ] Port ADB adapter with deterministic command handling
- [ ] Assess companion-based Android integration and network security
- [ ] Add real-device test matrix (offline, disconnected, multi-device, locked screen)

## Phase 4: intelligence and automation
- [ ] Provider-agnostic conversational orchestration
- [ ] Explicit multi-step plans, delegation, retries and state recovery
- [ ] Searchable, opt-in long-term memory with deletion controls
- [ ] Verified action reports and human-readable task timelines

## Phase 5: user experience and release
- [ ] Desktop UI and voice integration
- [ ] Plugin marketplace with reviewed permission manifests
- [ ] Security, privacy, performance and accessibility audits
- [ ] Release build and setup documentation

## Acceptance criteria for calling a feature “working”

A feature is working only when the implementation exists in CHITRAGUPTA, its relevant automated tests pass, any required device/service is actually connected, and a real end-to-end action completes successfully. Documentation alone is not verification.
