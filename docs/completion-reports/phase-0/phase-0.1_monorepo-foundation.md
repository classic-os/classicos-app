# Phase 0.1: Monorepo Foundation

**Date:** January 5-8, 2026
**Commit Range:** `70e4c1a` → `d8c9a9e` (etc-suite workspace)
**Development Time:** ~0.5 hours (30 minutes)
**Architect:** Christopher Mercer

---

## Ecosystem Context

**See:** [Phase 0 README](README.md) for complete ecosystem overview.

This phase documents the foundational workspace setup for a **three-product coordinated launch**:
1. **EthereumClassic.com** - Primary funnel (brings users to ETC ecosystem)
2. **ClassicOS Landing Site** - Product marketing (converts to Classic OS users)
3. **Classic OS App** - DeFi interface (actual product, this repo)

**Architect Background:**
Christopher Mercer is the founder of ETCswap V2/V3/Launchpad, primary organizer of Classic USD (USC), Ethereum Classic core developer, and contributor to the Fukuii ETC client. This unique position enables **vertical integration**—building both the DeFi protocols (ETCswap, USC) and the interface layer (Classic OS) that connects users to them.

---

## Overview

Established the `etc-suite` monorepo workspace structure and foundational architectural principles for the Classic OS ecosystem. This phase laid the groundwork for a multi-product launch strategy with shared tooling, documentation, and brand assets across three coordinated products.

## Objectives

1. Initialize monorepo workspace with Turborepo
2. Establish architectural principles and decision-making framework
3. Document core product strategy (ETC-first DeFi OS)
4. Make critical technology decisions (ETCswap V2/V3 integration)
5. Set up brand reference materials

## Commits

### `70e4c1a` - Initialize workspace structure
**Timestamp:** 2026-01-05 08:06:09
**Message:** "chore: initialize etc-suite workspace structure"

**Changes:**
- Created `etc-suite` monorepo with Turborepo configuration
- Established `/products/` directory for application packages
- Set up `/packages/` directory for shared libraries (future)
- Created workspace-level configuration files
- Initialized git repository with appropriate `.gitignore`

**Key Files:**
- `package.json` - Root workspace configuration
- `turbo.json` - Turborepo pipeline configuration
- `.gitignore` - Workspace-level ignore rules
- `README.md` - Workspace overview

### `096ac89` - Establish principles and architecture
**Timestamp:** 2026-01-05 08:25:12
**Message:** "docs: establish principles, architect role, and ETCswap decision"

**Changes:**
- Documented "architect" role as primary decision-maker for system design
- Established architectural principles:
  - ETC-first (Ethereum Classic as primary network)
  - Multi-chain compatible (EVM-based networks)
  - Protocol-agnostic (integrate with existing DeFi protocols)
  - Security-focused (read-only by default, explicit opt-in for transactions)
- Made critical technology decision: **ETCswap V2 + V3 integration**
  - Rationale: Native ETC DEX with established liquidity
  - V2 for simple AMM pairs
  - V3 for concentrated liquidity positions
- Defined product vision: "Economic Operating System for on-chain capital"

**Key Documents:**
- `/docs/architecture/principles.md` - Core architectural principles
- `/docs/architecture/decisions/001-etcswap-integration.md` - ETCswap decision rationale
- `/docs/project/roles.md` - Team roles and responsibilities

### `dc4f4ba` - Ignore standalone product repos
**Timestamp:** 2026-01-05 09:31:03
**Message:** "chore: ignore standalone product repos"

**Changes:**
- Updated `.gitignore` to exclude standalone product repositories
- Added ignores for:
  - `products/ethereumclassic-com/` - EthereumClassic.com website (separate git repo)
  - `products/classicos/` - ClassicOS marketing site (separate git repo)
- Established pattern: product repos are standalone (nested git repositories)

**Rationale:**
- Multiple product teams may work independently
- Each product has its own git history and deployment
- Monorepo is organizational structure, not version control coupling

### `f8527de` - Brand reference materials
**Timestamp:** 2026-01-05 12:03:55
**Message:** "chore: clean control-plane repo and add brand reference materials"

**Changes:**
- Added brand reference materials (colors, typography, voice/tone)
- Established "Classic OS" naming convention
- Defined visual identity inspired by terminal/command-line aesthetics
- Set up design system foundation (monospace fonts, terminal colors)
- Cleaned up control-plane repository structure

**Key Assets:**
- Brand guidelines document
- Color palette definitions
- Typography specifications
- Voice and tone guidelines

### `283fb63` - Update monorepo gitignore
**Timestamp:** 2026-01-07 11:38:22
**Message:** "Chore: update monorepo gitignore"

**Changes:**
- Refined gitignore rules for nested product repos
- Added pattern: `products/*/.git/` (hide nested .git directories from parent repo)
- Ensures clean workspace structure

### `d8c9a9e` - Ignore ClassicOS site repo
**Timestamp:** 2026-01-08 09:50:16
**Message:** "Ignore standalone ClassicOS site repo"

**Changes:**
- Added `products/classicos-site/` to gitignore
- Clarified that marketing site is separate from app
- Product naming:
  - `classicos-app` - Main DeFi application (this repo)
  - `classicos-site` - Marketing/landing page (separate repo)
  - `ethereumclassic-com` - EthereumClassic.com website (separate repo)

---

## Achievements

### 1. Monorepo Infrastructure
- ✅ Turborepo workspace configured
- ✅ Product directory structure (`/products/classicos-app/`)
- ✅ Shared packages directory (`/packages/`) for future use
- ✅ Workspace-level dependency management

### 2. Architectural Foundation
- ✅ "Architect" role defined as primary decision-maker
- ✅ ETC-first, multi-chain compatible architecture
- ✅ Protocol-agnostic integration strategy
- ✅ Security-first principles (read-only by default)

### 3. Technology Decisions
- ✅ **ETCswap V2 + V3** selected as primary DEX integration
- ✅ Multi-chain EVM support planned (ETC mainnet, testnets, Ethereum, Arbitrum)
- ✅ Web3 stack direction set (Viem, Wagmi)

### 4. Brand Identity
- ✅ "Classic OS" name established
- ✅ Terminal/OS-inspired visual aesthetic
- ✅ Monospace typography and command-line color palette
- ✅ Voice/tone guidelines (technical, precise, no-nonsense)

---

## Key Decisions

### Decision: ETCswap Integration (V2 + V3)

**Context:**
Ethereum Classic has multiple DEX options, but ETCswap is the most established with meaningful liquidity.

**Decision:**
Integrate both ETCswap V2 (simple AMM) and ETCswap V3 (concentrated liquidity) as the primary DEX protocols.

**Rationale:**
- Native to ETC ecosystem
- Uniswap V2/V3 architecture is well-documented
- Active development and community support
- Supports both simple LP positions (V2) and advanced concentrated liquidity (V3)

**Alternatives Considered:**
- Building a custom DEX → Rejected (too much scope, reinventing wheel)
- Aggregating multiple DEXs → Deferred to future phase

**Document:** `/docs/architecture/decisions/001-etcswap-integration.md`

---

## Technical Details

### Workspace Structure
```
etc-suite/
├── package.json          # Root workspace config
├── turbo.json           # Turborepo pipeline
├── products/            # Application packages
│   └── classicos-app/   # Classic OS main app (created in Phase 0.2)
├── packages/            # Shared libraries (future)
└── docs/                # Workspace-level docs
```

### Key Configuration

**Turborepo Pipeline:**
- `build` - Build all products
- `dev` - Run development servers
- `lint` - Lint all packages
- `test` - Run test suites (future)

**Package Manager:** npm (Node.js v22.13.0)

---

## Timeline

| Commit | Date | Time | Duration | Activity |
|--------|------|------|----------|----------|
| `70e4c1a` | Jan 5 | 08:06 | - | Initialize workspace |
| `096ac89` | Jan 5 | 08:25 | 19 min | Document principles and decisions |
| `dc4f4ba` | Jan 5 | 09:31 | - | Ignore standalone repos (gap: likely other work) |
| `f8527de` | Jan 5 | 12:04 | - | Add brand materials (gap: lunch break) |
| `283fb63` | Jan 7 | 11:38 | - | Update gitignore (gap: 2-day weekend) |
| `d8c9a9e` | Jan 8 | 09:50 | - | Ignore classicos-site repo |

**Total active development:** ~30 minutes (0.5 hours)

**Note:** Gaps between commits include weekend (Jan 6-7) and meal breaks. Only ~19 minutes of continuous work documented in git history.

---

## Outcomes

1. **Workspace Ready:** Monorepo infrastructure ready for product development
2. **Multi-Product Strategy:** Established pattern for standalone product repos within monorepo
3. **Vision Clear:** ETC-first DeFi OS with multi-chain expansion path
4. **Technology Decided:** ETCswap V2/V3 integration as DEX foundation
5. **Brand Established:** Terminal-inspired visual identity and naming conventions
6. **Documentation Started:** Architecture decision log initiated

### Multi-Product Ecosystem

The `etc-suite` monorepo was designed to host multiple products:

**Active Products:**
- **classicos-app** - Main DeFi application (this repo, Phase 0.2+)
- **ethereumclassic-com** - EthereumClassic.com website (separate git repo)
- **classicos-site** - ClassicOS marketing/landing page (separate git repo)

**Future Products:**
- Shared UI component libraries (`packages/ui`)
- Shared Web3 utilities (`packages/web3-utils`)
- Shared brand assets (`packages/brand`)

**Pattern:**
Each product is a standalone git repository nested within the monorepo structure. This allows:
- Independent versioning and deployment
- Team autonomy
- Shared workspace tooling (Turborepo)
- Organizational cohesion without coupling

---

## Next Phase

**Phase 0.2: Next.js App Shell**
Build the Next.js 16 application with React 19, TypeScript 5, and terminal-inspired UI shell.
