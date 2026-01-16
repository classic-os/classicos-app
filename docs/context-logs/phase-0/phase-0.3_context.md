# Phase 0.3 Context: Web3 Runtime & Network Support

**Date:** January 9, 2026
**Agent:** GitHub Copilot (code), ChatGPT (planning)
**Commits:** `1ff088f` → `b280163`

---

## Key Architectural Decisions

### Decision: Wagmi 3 + Viem 2 (Not Ethers.js)

**Context:**
Web3 library ecosystem has three major options in 2026:
1. **Ethers.js** (v6) - Most popular, mature
2. **Web3.js** - Older, larger bundle size
3. **Viem** (v2) - Modern, TypeScript-first
4. **Wagmi** (v3) - React hooks built on Viem

**Decision:**
Use Wagmi 3 (React hooks) + Viem 2 (low-level primitives) as Web3 stack.

**Rationale:**

**Viem Benefits:**
1. **Type Safety:** Best-in-class TypeScript support
   - No `any` types in public APIs
   - Structural types (avoid vendor lock-in)
   - Autocomplete for contract methods
2. **Performance:** Smaller bundle size than Ethers.js
   - Viem: ~30KB gzipped
   - Ethers.js: ~90KB gzipped
3. **Modern API:** Cleaner, more intuitive
4. **EVM Compatibility:** Works with any EVM chain (ETC, ETH, ARB)

**Wagmi Benefits:**
1. **React Integration:** Purpose-built React hooks
2. **Caching:** Built-in React Query integration
3. **Wallet Connectors:** MetaMask, WalletConnect, Coinbase Wallet
4. **Type Inference:** Infers types from ABIs and chains

**Trade-offs:**
- **Smaller Ecosystem:** Fewer libraries and examples than Ethers.js
- **Learning Curve:** Different API than Ethers.js (not drop-in replacement)
- **Breaking Changes:** Wagmi v2 → v3 had significant API changes

**Alternatives Considered:**
1. **Ethers.js**
   - Rejected: Larger bundle, weaker TypeScript, older patterns
2. **RainbowKit alone**
   - Rejected: Built on Wagmi anyway, would still need Wagmi
3. **Web3.js**
   - Rejected: Outdated, poor TypeScript support

**Reference:** [Viem vs Ethers](https://viem.sh/docs/introduction.html#viem-vs-ethers)

---

### Decision: Capability Registry System

**Problem:**
Not all DeFi protocols exist on all networks:
- ETC has ETCswap V2/V3
- Ethereum has Uniswap, Aave, Compound
- Arbitrum has GMX, Camelot, etc.

Showing unavailable features is confusing. Hiding them requires complex logic scattered across codebase.

**Decision:**
Build centralized capability registry that maps networks to available features.

**Structure:**
```typescript
type NetworkCapability =
  | 'has_etcswap_v2'
  | 'has_etcswap_v3'
  | 'has_brale_stablecoin'
  | 'has_launchpad'
  | 'has_mining_os';

const NETWORK_CAPABILITIES: Record<number, NetworkCapability[]> = {
  61: [  // ETC Mainnet
    'has_etcswap_v2',
    'has_etcswap_v3',
    'has_brale_stablecoin',
    'has_launchpad',
    'has_mining_os',
  ],
  63: [  // ETC Testnet (Mordor)
    'has_etcswap_v2',
    'has_etcswap_v3',
  ],
  1: [],  // Ethereum - no ETC-native protocols yet
  42161: [],  // Arbitrum - no ETC-native protocols yet
};
```

**Usage:**
```tsx
// Hook for components
const hasV3 = useCapability('has_etcswap_v3');

// Conditional rendering
{hasV3 && <V3LiquidityPanel />}
{!hasV3 && <ComingSoonMessage feature="V3 Liquidity" />}

// Sidebar module visibility
const modules = ALL_MODULES.filter(module =>
  !module.requiredCapability || hasCapability(module.requiredCapability)
);
```

**Benefits:**
1. **Centralized Logic:** Single source of truth for network capabilities
2. **Type Safety:** TypeScript enforces capability checks
3. **Scalability:** Easy to add new networks and features
4. **Clear UX:** Users only see available features

**Alternative Considered:**
- **Ad-hoc checks throughout code:** `if (chainId === 61)`
  - Rejected: Scattered logic, easy to miss edge cases, hard to maintain

---

### Decision: PoW vs. PoS Mode Detection

**Problem:**
"Produce" module (Mining OS) only makes sense on Proof-of-Work networks (ETC). Showing it on Ethereum or Arbitrum (Proof-of-Stake) is confusing.

**Decision:**
Add consensus type to network metadata and hide Produce module entirely on PoS networks.

**Implementation:**
```typescript
type ConsensusType = 'pow' | 'pos';

const NETWORK_META: Record<number, { consensus: ConsensusType }> = {
  61: { consensus: 'pow' },   // ETC Mainnet
  63: { consensus: 'pow' },   // ETC Testnet
  1: { consensus: 'pos' },    // Ethereum
  42161: { consensus: 'pos' }, // Arbitrum
};

// In Sidebar component
const isPowNetwork = NETWORK_META[activeChainId]?.consensus === 'pow';

{isPowNetwork && <ProduceModule />}
```

**Rationale:**
1. **Clarity:** Mining features only shown where relevant
2. **Positioning:** Reinforces ETC's unique PoW status
3. **Cleaner UI:** Non-miners don't see irrelevant module

**Future Enhancement:**
Add PoS-specific features (staking, validator monitoring) that only show on PoS networks.

---

### Decision: Read-Only by Default

**Pattern:**
Portfolio and Markets modules show data without requiring wallet connection.

**Rationale:**
1. **Better UX:** Users can explore before committing to wallet connection
2. **Privacy:** Don't force wallet exposure for browsing
3. **Security:** Fewer wallet interactions = fewer phishing vectors
4. **Transparency:** Show real data without commitment

**Implementation:**
- Use public RPC endpoints for read operations
- Wallet connector only activates for write operations (swap, stake, etc.)
- Clear UI distinction: "Viewing" vs. "Connected"

**Status Bar Messages:**
- **No Wallet:** "Viewing ETC Mainnet (read-only)"
- **Wallet Connected:** "Connected to ETC Mainnet via MetaMask"

---

### Decision: Multi-Tab State Synchronization

**Problem:**
Users may have multiple Classic OS tabs open. Network switch in Tab A should update Tab B immediately.

**Decision:**
Use BroadcastChannel API for cross-tab communication, with localStorage as fallback.

**Implementation:**
```typescript
// Tab A: User switches network
const channel = new BroadcastChannel('classicos-workspace');
channel.postMessage({
  type: 'network-changed',
  chainId: 61,
  timestamp: Date.now(),
});

// Tab B: Receives update
channel.addEventListener('message', (event) => {
  if (event.data.type === 'network-changed') {
    switchNetwork(event.data.chainId);
  }
});

// Fallback: localStorage events (older browsers)
window.addEventListener('storage', (event) => {
  if (event.key === 'workspace-state') {
    const state = JSON.parse(event.newValue);
    syncWorkspaceState(state);
  }
});
```

**Benefits:**
1. **Consistency:** All tabs show same state
2. **Better UX:** Changes propagate immediately
3. **Browser Native:** No external dependencies
4. **Fallback:** localStorage works in all browsers

**Alternatives Considered:**
1. **localStorage polling:** Inefficient, higher latency
2. **No sync:** Poor UX (confusing state mismatch)

---

## Ethereum Classic Chain Definition

### Challenge: ETC Not in Viem's Default Chain List

**Problem:**
Viem includes common chains (Ethereum, Polygon, Arbitrum) but not Ethereum Classic.

**Solution:**
Use Viem's `defineChain()` to create custom chain definition.

**Implementation:**
```typescript
import { defineChain } from 'viem';

export const ethereumClassic = defineChain({
  id: 61,
  name: 'Ethereum Classic',
  nativeCurrency: {
    name: 'ETC',
    symbol: 'ETC',
    decimals: 18,
  },
  rpcUrls: {
    default: {
      http: ['https://etc.rivet.link'],
    },
    public: {
      http: ['https://etc.rivet.link'],
    },
  },
  blockExplorers: {
    default: {
      name: 'BlockScout',
      url: 'https://blockscout.com/etc/mainnet',
    },
  },
  testnet: false,
});

export const mordor = defineChain({
  id: 63,
  name: 'Ethereum Classic Testnet Mordor',
  nativeCurrency: {
    name: 'METC',
    symbol: 'METC',
    decimals: 18,
  },
  rpcUrls: {
    default: {
      http: ['https://rpc.mordor.etccooperative.org'],
    },
    public: {
      http: ['https://rpc.mordor.etccooperative.org'],
    },
  },
  blockExplorers: {
    default: {
      name: 'BlockScout',
      url: 'https://blockscout.com/etc/mordor',
    },
  },
  testnet: true,
});
```

**Key Fields:**
- `id`: Chain ID (61 for ETC mainnet, 63 for Mordor testnet)
- `nativeCurrency`: ETC (mainnet) or METC (testnet)
- `rpcUrls`: Public RPC endpoints (Rivet for mainnet, ETC Coop for testnet)
- `blockExplorers`: BlockScout for both networks

---

## Wallet Connector Configuration

### Supported Wallets

1. **MetaMask (Injected)**
   - Most popular wallet
   - Browser extension
   - Mobile app with in-app browser

2. **WalletConnect**
   - QR code pairing
   - Works with Trust Wallet, Rainbow, etc.
   - Mobile-first

3. **Coinbase Wallet**
   - Coinbase's self-custody wallet
   - Good for US users

**Implementation:**
```typescript
import { injected, walletConnect, coinbaseWallet } from 'wagmi/connectors';

const connectors = [
  injected({
    target: 'metaMask',
    shimDisconnect: true,
  }),
  walletConnect({
    projectId: process.env.NEXT_PUBLIC_WALLETCONNECT_PROJECT_ID!,
    metadata: {
      name: 'Classic OS',
      description: 'Economic Operating System for ETC',
      url: 'https://classicos.org',
      icons: ['https://classicos.org/icon.png'],
    },
  }),
  coinbaseWallet({
    appName: 'Classic OS',
  }),
];
```

**Configuration Notes:**
- WalletConnect requires project ID (registered at cloud.walletconnect.com)
- MetaMask shimDisconnect prevents auto-reconnect on page load
- Metadata used for WalletConnect pairing modal

---

## Wagmi v3 Migration Challenges

### Breaking Changes from v2

**Hook API Changes:**
```typescript
// v2 (old)
const { data: account } = useAccount();
const balance = useBalance({ address: account?.address });

// v3 (new)
const account = useAccount();
const { data: balance } = useBalance({
  address: account.address,
});
```

**Key Changes:**
1. `useAccount()` returns account directly (not wrapped in `data`)
2. `useBalance()` now requires `query` wrapper for React Query
3. `useContractRead()` renamed to `useReadContract()`
4. `useContractWrite()` split into `useWriteContract()` and `useSimulateContract()`

**Migration Process:**
1. Read Wagmi v3 migration guide
2. Updated all hook usages
3. Fixed TypeScript errors
4. Tested wallet connection flow
5. Verified network switching works
6. Documented new patterns for consistency

---

## RPC Provider Strategy

### Public RPC Endpoints

**ETC Mainnet:**
- Primary: `https://etc.rivet.link` (Rivet)
- Fallback: `https://www.ethercluster.com/etc` (Ethercluster)

**ETC Testnet (Mordor):**
- Primary: `https://rpc.mordor.etccooperative.org` (ETC Cooperative)

**Rationale:**
- Free tier sufficient for Phase 1 (read-only)
- Paid RPC (Alchemy, Infura) not needed yet
- Will upgrade to dedicated RPC when transaction volume increases

### Rate Limiting Considerations

**Public RPC Limits:**
- Rivet: ~100 requests/second
- Ethercluster: ~50 requests/second

**Mitigation:**
1. React Query caching (reduce duplicate requests)
2. Debouncing (don't refetch on every keystroke)
3. Conservative refetch intervals (30-60 seconds, not 1 second)

**Future:**
When transaction signing is added (Phase 2), upgrade to paid RPC tier for reliability.

---

## Component Patterns Established

### RequirementGate Pattern

**Purpose:**
Clearly communicate prerequisites before showing feature.

**Pattern:**
```tsx
export function FeatureComponent({ address }: { address?: Address }) {
  if (!address) {
    return (
      <RequirementGate
        icon="🔌"
        title="Wallet Required"
        description="Connect your wallet to view this feature"
        action={<ConnectWalletButton />}
      />
    );
  }

  // Feature implementation
  return <div>Feature content</div>;
}
```

**Benefits:**
- Consistent UX for prerequisite checks
- Clear calls-to-action
- Reusable across features

---

## Lessons for Future Phases

### 1. Capability Registry Prevents Feature Chaos

Having centralized capability system prevented scattered `if (chainId === 61)` checks throughout code.

**Continue:** Add all new features to capability registry.

### 2. Read-Only Mode is Powerful

Users appreciate being able to explore without wallet connection. Reduces friction.

**Continue:** Keep read-only mode as default for all observation features.

### 3. Multi-Tab Sync is Essential

Users frequently have multiple tabs open (e.g., Portfolio + Markets). State sync prevents confusion.

**Continue:** Ensure all workspace state changes broadcast to other tabs.

### 4. Wagmi v3 Breaking Changes Were Worth It

Despite migration pain, Wagmi v3's improved TypeScript support and cleaner API made development easier.

**Future:** Stay on latest Wagmi/Viem versions, accept breaking change migration as cost of modern stack.

---

## Open Questions (Resolved Later)

### 1. Which Networks to Support?

**Question:** Should we support all EVM chains or limit to specific set?

**Resolution:** Support ETC (primary), Ethereum, Arbitrum (Phase 0). Add Base, Optimism, Polygon later as needed.

### 2. Custom RPC Endpoints?

**Question:** Should users be able to configure custom RPC endpoints?

**Resolution:** Deferred to Phase 2. Use public endpoints for Phase 1 (read-only).

### 3. Wallet Auto-Reconnect?

**Question:** Should wallet auto-reconnect on page load?

**Resolution:** No. Let user explicitly reconnect (privacy-preserving).

---

## References

- **Wagmi v3 Docs:** https://wagmi.sh
- **Viem Docs:** https://viem.sh
- **WalletConnect:** https://walletconnect.com
- **ETC RPC Endpoints:** https://chainlist.org/?search=ethereum+classic
- **Commit Range:** `1ff088f` → `b280163`
