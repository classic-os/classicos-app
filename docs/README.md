# Classic OS App Documentation

Product-specific documentation for the Classic OS application.

---

## Start Here: Ecosystem Context

**Before reading these docs**, understand the bigger picture:

👉 **Read:** [`/docs/ecosystem/phase-0/`](../../../docs/ecosystem/phase-0/)

Classic OS is part of a **three-product ecosystem launch**:
1. **EthereumClassic.com** - Primary funnel (awareness)
2. **ClassicOS Landing Page** - Product marketing (consideration)
3. **Classic OS App** - The product itself (conversion)

**Architect:** Christopher Mercer
- ETCswap V2/V3/Launchpad founder
- Classic USD (USC) primary organizer
- Ethereum Classic core developer
- Fukuii client contributor

**Strategic Advantage:** Vertical integration (protocols + interface by same architect)

---

## Documentation Structure

### Monorepo Level (`/docs/`)

Cross-product documentation:
- **Ecosystem:** [`/docs/ecosystem/phase-0/`](../../../docs/ecosystem/phase-0/) - Three-product launch strategy
- **Context:** [`/docs/context/phase-0/`](../../../docs/context/phase-0/) - Strategic architectural decisions
- **Processes:** [`/docs/processes/`](../../../docs/processes/) - Workflows (phase completion, agent handoff)
- **Project:** [`/docs/project/`](../../../docs/project/) - Development timeline

### Product Level (This Directory)

Classic OS app-specific documentation:
- **Completion Reports:** [`/completion-reports/`](completion-reports/) - Phase-by-phase implementation details
- **Context Logs:** [`/context-logs/`](context-logs/) - App-specific architectural decisions
- **Architecture:** [`/architecture/`](architecture/) - Technical patterns (three-layer, capability registry)
- **Handoff:** [`/handoff/`](handoff/) - Archived legacy docs

---

## Phase Timeline

### Phase 0: Ecosystem Foundation (~6 hours, Jan 5-9)

**See:** [`/docs/ecosystem/phase-0/`](../../../docs/ecosystem/phase-0/)

Phase 0 was ecosystem orchestration across three products:

- **Phase 0.1:** Monorepo Foundation (0.5h) - Workspace structure, standalone repos
- **Phase 0.2:** App Shell (2.5h) - Next.js 16, terminal UI, app router
- **Phase 0.3:** Web3 Runtime (3h) - Wagmi 3 + Viem 2, capability registry

### Phase 1: Portfolio Module (~27 hours, Jan 9-15)

**See:** [`/completion-reports/phase-1/`](completion-reports/phase-1/)

Phase 1 focused on Classic OS app development:

- **Phase 1.0:** Workspace Gating (6h) - Module registry, workspace state, L2 nav
- **Phase 1.1:** Core Portfolio (12h) - Three-layer architecture, balances, LP positions
- **Phase 1.2:** Derived Pricing (3h) - Breakthrough pool-ratio pricing algorithm
- **Phase 1.3:** Advanced DeFi (6h) - Multi-fiat, V3 positions, arbitrage alerts

---

## For Developers

### Reading Order

1. **Ecosystem context first:** [`/docs/ecosystem/phase-0/README.md`](../../../docs/ecosystem/phase-0/README.md)
   - Understand the three-product strategy
   - Learn architect's background and vertical integration advantage
   - See how EthereumClassic.com funnels to Classic OS app

2. **App architecture patterns:** [`/architecture/`](architecture/)
   - Three-layer data pattern (Adapter → Hook → UI)
   - Capability registry system
   - Network abstraction patterns

3. **Phase implementation details:** [`/completion-reports/`](completion-reports/)
   - Start with Phase 1.0 for foundation
   - Read chronologically to understand evolution
   - See commit-by-commit technical decisions

4. **Architectural context:** [`/context-logs/`](context-logs/)
   - Understand "why" behind decisions
   - Learn what alternatives were considered
   - Avoid repeating past mistakes

### Contributing

See [`/docs/processes/`](../../../docs/processes/) for:
- Phase completion workflow
- Agent handoff checklist
- Documentation standards

---

## For AI Agents

### Starting Work on Classic OS App

**1. Read ecosystem context first** (monorepo level):
   - [`/docs/ecosystem/phase-0/README.md`](../../../docs/ecosystem/phase-0/README.md) - Three-product launch strategy
   - [`/docs/context/phase-0/`](../../../docs/context/phase-0/) - Strategic decisions

**2. Then read app-specific patterns** (product level):
   - [`/architecture/`](architecture/) - Technical patterns
   - [`/context-logs/phase-1/`](context-logs/phase-1/) - App-specific architectural decisions
   - Recent completion reports in [`/completion-reports/`](completion-reports/)

**3. Follow agent instructions:**
   - [`.claude/instructions.md`](../.claude/instructions.md) - Primary instructions for Claude Code
   - [`.github/copilot-instructions.md`](../.github/copilot-instructions.md) - GitHub Copilot instructions

### Why Both Monorepo and Product Docs?

**Monorepo docs** provide:
- Strategic vision and positioning
- Cross-product coordination
- Ecosystem-wide context (ETCswap, USC, vertical integration)
- Shared workflows

**Product docs** provide:
- Implementation patterns specific to Classic OS app
- Technical decisions and trade-offs
- Feature-by-feature development history
- App-specific architectural patterns

**Both are essential** for understanding how to contribute effectively.

---

## References

### Monorepo Level (Cross-Product)
- **Ecosystem:** [`/docs/ecosystem/phase-0/`](../../../docs/ecosystem/phase-0/)
- **Context Logs:** [`/docs/context/`](../../../docs/context/)
- **Processes:** [`/docs/processes/`](../../../docs/processes/)
- **Project History:** [`/docs/project/`](../../../docs/project/)

### Product Level (Classic OS App)
- **Completion Reports:** [`/completion-reports/`](completion-reports/)
- **Context Logs:** [`/context-logs/`](context-logs/)
- **Architecture:** [`/architecture/`](architecture/)
- **Agent Instructions:** [`../.claude/instructions.md`](../.claude/instructions.md)
