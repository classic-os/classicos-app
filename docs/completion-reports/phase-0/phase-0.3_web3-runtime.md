# Phase 0.3: Web3 Runtime & Network Support

**Date:** January 9, 2026
**Commit Range:** `1ff088f` → `b280163`
**Development Time:** ~4 hours

---

## Overview

Integrated Wagmi 3 and Viem 2 for Web3 connectivity, implemented wallet connection flow, and built multi-EVM network support with capability registry system. This phase completed the foundation by making Classic OS a functional Web3 application with intelligent network gating.

## Objectives

1. Integrate Wagmi 3 + Viem 2 for Web3 interactions
2. Implement wallet connection (MetaMask, WalletConnect, Coinbase Wallet)
3. Add multi-chain support (ETC mainnet, ETC testnet, Ethereum, Arbitrum)
4. Build capability registry system for network-specific features
5. Create workspace status display (network, wallet, connection state)
6. Implement intelligent feature gating based on network capabilities

## Commits

### `1ff088f` - Web3 runtime and workspace gating
**Timestamp:** 2026-01-09 12:22:38
**Message:** "feat(core): complete Phase 0 — stable web3 runtime and workspace gating"

**Changes:**
- Installed and configured Wagmi 3 + Viem 2
- Set up Web3 providers (WagmiProvider, QueryClientProvider)
- Configured wallet connectors:
  - MetaMask (Injected)
  - WalletConnect (with project ID)
  - Coinbase Wallet
- Added multi-chain configuration:
  - Ethereum Classic mainnet (chain ID: 61)
  - Ethereum Classic testnet - Mordor (chain ID: 63)
  - Ethereum mainnet (chain ID: 1)
  - Arbitrum One (chain ID: 42161)
- Built capability registry system for feature gating
- Created workspace status display component
- Implemented wallet connection modal/flow

**Key Files:**
- `/src/lib/web3/config.ts` - Wagmi configuration
- `/src/lib/web3/chains.ts` - Chain definitions
- `/src/lib/web3/connectors.ts` - Wallet connectors
- `/src/lib/capabilities/registry.ts` - Capability registry
- `/src/components/web3/ConnectWallet.tsx` - Connection UI
- `/src/components/workspace/WorkspaceStatus.tsx` - Status display

**Package Additions:**
```json
{
  "dependencies": {
    "wagmi": "^3.0.0",
    "viem": "^2.0.0",
    "@tanstack/react-query": "^5.0.0",
    "@rainbow-me/rainbowkit": "^2.0.0"
  }
}
```

### `ff3aa8d` - Multi-chain network selector
**Timestamp:** 2026-01-09 14:11:47
**Message:** "Phase 1: multi-chain active network selector + footer connectivity status"

**Changes:**
- Built active network selector component
- Added network switching functionality (Wagmi `useSwitchChain`)
- Enhanced footer status bar with connectivity indicators
- Added real-time connection status monitoring
- Implemented network badge display (ETC, ETH, ARB)
- Created responsive network selector (dropdown on desktop, modal on mobile)

**Key Components:**
- `NetworkSelector.tsx` - Network switching UI
- `ConnectionStatus.tsx` - Real-time status indicator
- Enhanced `StatusBar.tsx` with network info

### `525bb7e` - Ecosystem registry and capability-driven modules
**Timestamp:** 2026-01-09 15:52:13
**Message:** "phase1: ecosystem registry and capability-driven modules"

**Changes:**
- Built comprehensive capability registry system
- Defined capabilities per network:
  - `has_etcswap_v2` - ETCswap V2 DEX support
  - `has_etcswap_v3` - ETCswap V3 concentrated liquidity
  - `has_brale_stablecoin` - Brale USC stablecoin
  - `has_launchpad` - ETCswap Launchpad
  - `has_mining_os` - PoW mining integration
- Implemented feature gating hooks (`useCapability`)
- Created network-aware module system
- Added capability-based UI visibility (show/hide features)
- Built fallback patterns for unsupported features

**Key Patterns:**
```typescript
// Check if current network supports a capability
const hasV3 = useCapability('has_etcswap_v3');

// Conditionally render features
{hasV3 && <V3LiquidityPanel />}
{!hasV3 && <ComingSoonMessage />}
```

### `b280163` - Workspace status UI refinement
**Timestamp:** 2026-01-10 12:54:05
**Message:** "Refactor workspace status UI: clarify network identity vs execution state"

**Changes:**
- Clarified distinction between:
  - **Network identity** (which chain you're viewing)
  - **Execution state** (whether wallet is connected)
- Improved status bar messaging:
  - "Viewing ETC Mainnet" (read-only mode)
  - "Connected to ETC Mainnet via MetaMask" (wallet connected)
- Enhanced visual hierarchy in status indicators
- Added tooltips explaining read-only vs. connected states
- Refined color coding (gray for read-only, green for connected)

**Key Insight:**
Users don't need a wallet to *view* portfolio data (read-only RPC), but need wallet to *execute* transactions. UI now clearly communicates this distinction.

---

## Achievements

### 1. Web3 Integration
- ✅ Wagmi 3 configured with TypeScript
- ✅ Viem 2 for low-level RPC interactions
- ✅ React Query for data fetching and caching
- ✅ Wallet connectors (MetaMask, WalletConnect, Coinbase)

### 2. Multi-Chain Support
- ✅ ETC Mainnet (chain 61) - Primary network
- ✅ ETC Testnet Mordor (chain 63) - Testing
- ✅ Ethereum Mainnet (chain 1) - Future expansion
- ✅ Arbitrum One (chain 42161) - L2 expansion

### 3. Capability Registry System
- ✅ Network capability definitions
- ✅ Feature gating hooks
- ✅ Graceful degradation for unsupported features
- ✅ Clear "Coming Soon" messaging

### 4. Workspace Status Display
- ✅ Active network indicator
- ✅ Wallet connection status
- ✅ Real-time updates
- ✅ Network switching UI
- ✅ Clear read-only vs. connected states

### 5. Developer Patterns
- ✅ Consistent Web3 hook usage (Wagmi v3 patterns)
- ✅ Structural typing (avoid direct wagmi types in components)
- ✅ Capability-based feature gating
- ✅ Read-only by default (wallet optional)

---

## Key Design Decisions

### Decision: Wagmi 3 + Viem 2 (Not Ethers.js)

**Context:**
Web3 library ecosystem has multiple options: Ethers.js, Wagmi, Viem.

**Decision:**
Use Wagmi 3 (React hooks) + Viem 2 (low-level primitives) as the Web3 stack.

**Rationale:**
- **Type Safety:** Viem has superior TypeScript support
- **Performance:** Viem is smaller and faster than Ethers.js
- **React Integration:** Wagmi 3 provides excellent React hooks
- **Modern:** Wagmi v3 released late 2024, represents latest best practices
- **EVM Compatibility:** Works with any EVM chain (ETC, ETH, ARB, etc.)

**Trade-offs:**
- Smaller community than Ethers.js
- Some protocol SDKs still use Ethers.js (require adapters)

**Alternatives Considered:**
- Ethers.js → Rejected (larger bundle, older patterns)
- RainbowKit only → Rejected (Wagmi is more flexible)

### Decision: Capability Registry System

**Context:**
Not all DeFi protocols exist on all networks. ETC has ETCswap, Ethereum has Uniswap, etc.

**Decision:**
Build capability registry that maps networks to available features, with graceful degradation.

**Rationale:**
- **Prevents Errors:** Don't show V3 UI if network doesn't have V3
- **Clear UX:** "Coming Soon" messaging when feature unavailable
- **Scalable:** Easy to add new networks and capabilities
- **Type Safe:** TypeScript enforces capability checks

**Implementation:**
```typescript
// Define capabilities
type Capability = 'has_etcswap_v2' | 'has_etcswap_v3' | 'has_brale_stablecoin';

// Map networks to capabilities
const capabilities: Record<number, Capability[]> = {
  61: ['has_etcswap_v2', 'has_etcswap_v3', 'has_brale_stablecoin'], // ETC mainnet
  1: [], // Ethereum (no ETC-native protocols)
};

// Hook for components
const hasV3 = useCapability('has_etcswap_v3');
```

### Decision: Read-Only by Default

**Context:**
Many DeFi dashboards require wallet connection before showing any data.

**Decision:**
Show portfolio data via read-only RPC queries. Wallet connection only required for transactions.

**Rationale:**
- **Better UX:** Users can explore before connecting wallet
- **Privacy:** Don't force wallet exposure for browsing
- **Security:** Fewer wallet interactions = fewer phishing vectors
- **Transparency:** Show real data without commitment

**Implementation:**
- Use public RPC endpoints for read operations
- Wallet connector only activates for write operations (swap, stake, etc.)
- Clear UI distinction: "Viewing" vs. "Connected"

---

## Technical Details

### Wagmi Configuration

**Chains:**
```typescript
import { defineChain } from 'viem';

export const ethereumClassic = defineChain({
  id: 61,
  name: 'Ethereum Classic',
  nativeCurrency: { name: 'ETC', symbol: 'ETC', decimals: 18 },
  rpcUrls: {
    default: { http: ['https://etc.rivet.link'] },
    public: { http: ['https://etc.rivet.link'] },
  },
  blockExplorers: {
    default: { name: 'BlockScout', url: 'https://blockscout.com/etc/mainnet' },
  },
});
```

**Connectors:**
```typescript
import { injected, walletConnect, coinbaseWallet } from 'wagmi/connectors';

const connectors = [
  injected({ target: 'metaMask' }),
  walletConnect({ projectId: process.env.NEXT_PUBLIC_WALLETCONNECT_PROJECT_ID }),
  coinbaseWallet({ appName: 'Classic OS' }),
];
```

### Capability Registry

**Type Definitions:**
```typescript
type NetworkCapability =
  | 'has_etcswap_v2'
  | 'has_etcswap_v3'
  | 'has_brale_stablecoin'
  | 'has_launchpad'
  | 'has_mining_os';

type NetworkCapabilities = {
  [chainId: number]: NetworkCapability[];
};
```

**Registry:**
```typescript
export const NETWORK_CAPABILITIES: NetworkCapabilities = {
  61: [ // ETC Mainnet
    'has_etcswap_v2',
    'has_etcswap_v3',
    'has_brale_stablecoin',
    'has_launchpad',
    'has_mining_os',
  ],
  63: [ // ETC Testnet (Mordor)
    'has_etcswap_v2',
    'has_etcswap_v3',
  ],
  1: [], // Ethereum - no ETC-native protocols yet
  42161: [], // Arbitrum - no ETC-native protocols yet
};
```

**Hook:**
```typescript
export function useCapability(capability: NetworkCapability): boolean {
  const { chain } = useNetwork();
  if (!chain) return false;

  const capabilities = NETWORK_CAPABILITIES[chain.id] || [];
  return capabilities.includes(capability);
}
```

### Application Architecture

```
src/
├── lib/
│   ├── web3/
│   │   ├── config.ts           # Wagmi configuration
│   │   ├── chains.ts           # Chain definitions (ETC, ETH, ARB)
│   │   └── connectors.ts       # Wallet connectors
│   └── capabilities/
│       ├── registry.ts         # Capability definitions
│       └── hooks.ts            # useCapability hook
├── components/
│   ├── web3/
│   │   ├── ConnectWallet.tsx   # Wallet connection UI
│   │   └── NetworkSelector.tsx # Network switching
│   └── workspace/
│       └── WorkspaceStatus.tsx # Status bar with network info
└── app/
    └── providers.tsx           # Web3 providers wrapper
```

---

## Timeline

| Commit | Time | Duration | Activity |
|--------|------|----------|----------|
| `1ff088f` | 12:23 | - | Initial Web3 integration |
| `ff3aa8d` | 14:12 | ~1h 49min | Network selector and status |
| `525bb7e` | 15:52 | ~1h 40min | Capability registry system |
| `b280163` | 12:54 (next day) | - | Status UI refinement |

**Total active development:** ~4 hours (Jan 9)
**Follow-up refinement:** ~30 minutes (Jan 10)

**Note:** ~21-hour gap between `525bb7e` (15:52 Jan 9) and `b280163` (12:54 Jan 10) likely overnight + morning.

---

## Outcomes

1. **Functional Web3 App:** Users can connect wallets and switch networks
2. **Multi-Chain Ready:** ETC, ETH, ARB networks configured
3. **Intelligent Gating:** Features show/hide based on network capabilities
4. **Clear UX:** Read-only vs. connected states clearly communicated
5. **Scalable Foundation:** Easy to add new networks and protocols

---

## Challenges & Solutions

### Challenge: Wagmi v3 Breaking Changes

**Problem:**
Wagmi v3 introduced breaking changes from v2 (hook signatures, provider setup).

**Solution:**
- Read migration guide carefully
- Updated all hooks to v3 patterns
- Tested wallet connection flow thoroughly
- Documented patterns for team consistency

### Challenge: ETC Chain Configuration

**Problem:**
ETC not included in Viem's default chain list.

**Solution:**
- Used `defineChain()` to create custom chain definition
- Configured RPC endpoints (Rivet, BlockScout)
- Tested chain switching between ETC and ETH
- Verified transactions on testnet

### Challenge: Capability Complexity

**Problem:**
Managing which features are available on which networks is complex.

**Solution:**
- Built centralized capability registry
- Created `useCapability` hook for easy checking
- Enforced capability checks via TypeScript
- Added clear "Coming Soon" UI for missing features

---

## Phase 0 Complete

With Phase 0.3 complete, Classic OS now has:
- ✅ **Monorepo workspace** (Turborepo)
- ✅ **Next.js 16 app** (React 19, TypeScript 5)
- ✅ **Terminal-inspired UI** (OS shell layout)
- ✅ **Web3 runtime** (Wagmi 3, Viem 2)
- ✅ **Multi-chain support** (ETC, ETH, ARB)
- ✅ **Capability system** (network-aware features)
- ✅ **Wallet connection** (MetaMask, WalletConnect, Coinbase)

**Foundation is complete. Ready for Phase 1: Portfolio Implementation.**

---

## Next Phase

**Phase 1.0: Workspace Gating & Module Structure**
Implement sidebar module system with capability-based visibility and workspace state management.
