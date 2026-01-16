# Phase 0.1 Context: Monorepo Foundation

**Date:** January 5, 2026
**Agent:** ChatGPT (initial), transitioned to GitHub Copilot
**Commits:** `70e4c1a` → `096ac89`

---

## Key Architectural Decisions

### Decision: Monorepo Structure (Turborepo)

**Why:**
- Planning for multiple products (Classic OS app, potential marketing site, shared libraries)
- Turborepo provides caching and parallel builds
- Keeps related code in single repository

**Structure:**
```
etc-suite/
├── products/         # Application packages
│   └── classicos-app/
├── packages/         # Shared libraries (future)
└── docs/             # Workspace-level docs
```

**Rationale:**
- Easier dependency management across products
- Shared UI components, utilities, brand assets
- Single version control for entire ecosystem

---

### Decision: ETCswap V2 + V3 as Primary DEX

**Context:**
Ethereum Classic has several DEX options, but limited liquidity and development activity.

**Decision:**
Integrate both ETCswap V2 (simple AMM) and V3 (concentrated liquidity).

**Why ETCswap:**
1. **Native to ETC:** Built specifically for Ethereum Classic
2. **Active Development:** Regular updates and maintenance
3. **Meaningful Liquidity:** Largest DEX on ETC by TVL
4. **Uniswap Architecture:** V2/V3 are well-documented, proven designs
5. **Community Support:** Active Discord and developer resources

**Why Both V2 and V3:**
- V2 for simple liquidity provision (50/50 pools)
- V3 for advanced users (concentrated liquidity, capital efficiency)
- Different user bases and use cases

**Alternatives Considered:**
1. **Build Custom DEX**
   - Rejected: Massive scope, reinventing wheel, liquidity fragmentation
2. **Wait for DeFi Aggregator**
   - Rejected: Doesn't exist on ETC yet, would delay launch
3. **V2 Only**
   - Rejected: V3 is the future of DEX liquidity
4. **V3 Only**
   - Rejected: V2 still has significant liquidity and simpler UX

**Document:** `/docs/architecture/decisions/001-etcswap-integration.md`

---

### Decision: "Architect" Role as Decision-Maker

**Why:**
- Clear ownership of architectural decisions
- Prevents design-by-committee paralysis
- Enables rapid iteration during early development

**Responsibility:**
- System architecture and technology choices
- Protocol integration decisions
- Data patterns and component structure

**Not Responsible For:**
- Day-to-day code review
- Feature prioritization (product owner role)
- Business strategy (executive role)

---

## Product Vision

### Economic Operating System

**Core Concept:**
Classic OS is not just a DeFi dashboard. It's an **operating system for on-chain capital** — a control plane for capital flows on Ethereum Classic.

**Four Modules:**
1. **Produce** (Mining OS) - Convert PoW mining into capital inflows
2. **Portfolio** - Observe capital and positions
3. **Deploy** - Allocate capital into strategies
4. **Markets** - Access liquidity and stablecoins

**Capital Loop:**
```
Mine ETC (Produce)
  → Hold in wallet (Portfolio)
  → Deploy into LP/yield (Deploy)
  → Trade/bridge (Markets)
  → Loop back
```

---

### ETC-First, Multi-Chain Expansion

**Primary Focus:**
Ethereum Classic is the primary network. All features optimized for ETC first.

**Why ETC:**
1. **Proof-of-Work:** Unique positioning (largest PoW smart contract platform)
2. **Miner Community:** Built-in capital producer base
3. **Underserved:** Lacks modern DeFi tooling (opportunity to differentiate)
4. **Ideological Fit:** Decentralization, immutability, code-is-law ethos

**Multi-Chain Support:**
Support Ethereum, Arbitrum, and other EVM chains for:
- Cross-chain liquidity bridging
- Portfolio aggregation
- Multi-chain users who want ETC exposure

**Principle:**
ETC features get built first. Multi-chain features are secondary.

---

## Brand Identity

### Terminal/OS Aesthetic

**Visual Language:**
- Monospace fonts (JetBrains Mono, Courier New)
- Terminal color palette (greens, blacks, grays)
- OS-style shell layout (sidebar, status bar, content area)
- Command-line inspired copy ("execute", "deploy", "status")

**Why This Aesthetic:**
1. **Differentiation:** Consumer DeFi apps use rounded, colorful designs. Classic OS feels more technical/professional.
2. **User Alignment:** Miners and developers (target users) appreciate terminal aesthetics.
3. **Brand Consistency:** "Operating System" concept reinforced by visual design.
4. **Timeless:** Terminal design doesn't date quickly (unlike trendy gradients).

### Naming Convention

**Product Name:** "Classic OS" (two words, capital O, capital S)

**Repository/Code:** `classicos-app` (lowercase, single word)

**Why the Distinction:**
- "Classic OS" is user-facing brand name
- `classicos-app` is technical identifier (easier for code, URLs, packages)
- Prevents confusion in documentation

---

## Technology Stack Direction

**Frontend Framework:** Next.js (latest version at time, expect v16+)

**UI Library:** React (latest version, expect v19+)

**Styling:** Tailwind CSS (utility-first, rapid iteration)

**Web3 Stack:** Wagmi + Viem (modern, type-safe, EVM-compatible)

**State Management:** React Query (for server state), React Context (for UI state)

**Typescript:** Required (strict mode enabled)

**Why These Choices:**
- **Modern Stack:** Latest versions, best practices
- **Type Safety:** TypeScript + Viem = fewer runtime errors
- **Performance:** Server Components, Tailwind JIT, React Query caching
- **Developer Experience:** Hot reload, TypeScript IntelliSense, auto-formatting

---

## Agent Workflow Evolution

### Initial Agent: ChatGPT

**Used For:**
- Initial architecture planning
- Workspace structure decisions
- Technology stack selection
- Brand identity concepts

**Limitations:**
- Cannot execute code
- No direct file access
- Requires copy/paste workflow

### Transition to GitHub Copilot

**When:** After initial planning complete

**Why:**
- In-editor code completion
- Faster iteration
- Better for implementation phase

**Retained ChatGPT For:**
- Architectural discussions
- Planning sessions
- Documentation writing

---

## Open Questions (Resolved Later)

### 1. Which Stablecoin Integration?

**Question:** Should we integrate Brale USC (native ETC stablecoin) or bridge USDC/USDT?

**Resolution (Phase 1.2):** Integrate Brale USC as primary, treat USDC/USDT as secondary (bridged tokens).

### 2. Mining OS Integration Depth

**Question:** Should Classic OS integrate directly with mining software (HiveOS-style) or just track payouts?

**Status:** Deferred to Phase 3. Phase 1 focuses on portfolio (payout tracking only).

### 3. Transaction Signing UX

**Question:** Should Classic OS support transaction signing (swap, stake, etc.) or remain read-only with external links?

**Status:** Phase 1 is read-only. Transaction signing planned for Phase 2 (Deploy module).

---

## Lessons for Future Phases

### 1. Start with Clear Architectural Principles

Having documented principles (ETC-first, protocol-agnostic, security-first) prevented scope creep and inconsistent decisions.

### 2. Monorepo Pays Off Early

Even with single product, monorepo structure made sense. Easy to add shared packages later without refactoring.

### 3. Brand Guidelines Prevent Rework

Establishing brand identity (terminal aesthetic, naming conventions) early avoided UI redesigns later.

### 4. Technology Choices Should Be Forward-Looking

Choosing latest versions (Next.js 16, React 19, Wagmi 3) meant dealing with breaking changes, but resulted in more modern codebase.

---

## References

- **Architecture Decisions:** `/docs/architecture/decisions/001-etcswap-integration.md`
- **Product Vision:** `/README.md`
- **Brand Guidelines:** `/docs/brand/guidelines.md` (created later)
- **Commit Range:** `70e4c1a` → `096ac89`
