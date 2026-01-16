# Phase 1 Context: Portfolio Implementation

**Date:** January 9-15, 2026
**Agent:** Claude Code (Sonnet 4.5)
**Sub-Phases:** 1.0 (Workspace Gating), 1.1 (Core Portfolio), 1.2 (Derived Pricing), 1.3 (Advanced DeFi)

---

## Agent Transition: GitHub Copilot → Claude Code

### Why the Switch?

**Limitations of GitHub Copilot for Phase 1:**
- No autonomous task execution
- Manual file-by-file editing
- No architecture-level planning
- Limited context window

**Claude Code Advantages:**
- Autonomous multi-file refactoring
- Can read/write/execute code
- Better architectural reasoning
- Longer context window (200K tokens)
- Task-oriented workflow

**Transition Date:** January 11, 2026 (between scaffolding and implementation)

---

## Phase 1.0: Workspace Gating & Module Structure

### Key Decision: Module Registry Pattern

**Problem:**
Sidebar needs to show/hide modules based on:
- Network capabilities (has_etcswap_v3, has_brale_stablecoin)
- Consensus type (PoW vs. PoS)
- Feature flags (beta features)

**Decision:**
Build centralized module registry with visibility logic.

**Implementation:**
```typescript
type Module = {
  id: string;
  label: string;
  path: string;
  icon: React.ComponentType;
  requiredCapability?: NetworkCapability;
  consensusType?: 'pow' | 'pos';
};

const visibleModules = modules.filter(module => {
  if (module.consensusType && network.consensus !== module.consensusType) {
    return false;
  }
  if (module.requiredCapability && !hasCapability(module.requiredCapability)) {
    return false;
  }
  return true;
});
```

---

### Key Decision: Workspace State Management

**Problem:**
Need to persist state (network, wallet, UI preferences) across:
- Page reloads
- Tab switches
- Browser sessions

**Decision:**
Use localStorage + BroadcastChannel for multi-tab sync.

**Schema:**
```typescript
type WorkspaceState = {
  activeNetwork: { chainId: number; name: string };
  wallet?: { address: string; provider: string };
  sidebarCollapsed: boolean;
  currency: CurrencyCode;  // Added in Phase 1.3
  lastUpdated: number;
};
```

---

## Phase 1.1: Core Portfolio

### Key Decision: Three-Layer Architecture

**Pattern:**
Every data-fetching feature follows: **Adapter → Hook → UI**

**Rationale:**
1. **Testability:** Adapters are pure functions (easy to unit test)
2. **Reusability:** Hooks can be used by multiple components
3. **Type Safety:** TypeScript enforced at each layer
4. **Separation of Concerns:** Each layer has single responsibility

**Example:**
```typescript
// 1. Adapter (pure function)
export async function getNativeBalance(
  client: PublicClient,
  address: Address
): Promise<bigint> {
  return await client.getBalance({ address });
}

// 2. Hook (React Query wrapper)
export function useNativeBalance(address?: Address) {
  return useQuery({
    queryKey: ['native-balance', address],
    queryFn: () => getNativeBalance(publicClient, address!),
    enabled: !!address,
    staleTime: 30_000,  // 30 seconds
  });
}

// 3. UI (component with states)
export function NativeBalanceDisplay({ address }: Props) {
  const { data, isLoading, error } = useNativeBalance(address);

  if (!address) return <RequirementGate message="Connect wallet" />;
  if (isLoading) return <Spinner />;
  if (error) return <ErrorPanel error={error} />;
  if (data === 0n) return <div>0 ETC</div>;
  return <div>{formatEther(data)} ETC</div>;
}
```

**Applied To:**
- Native balance
- ERC20 tokens
- V2 LP positions
- V3 LP positions

---

### Key Decision: CoinGecko API Integration (Scope Expansion)

**Original Plan:**
Quantity-only portfolio tracking (no USD values).

**Actual Implementation:**
Full USD valuations with CoinGecko API integration.

**Why the Change:**
User testing revealed that quantity-only tracking wasn't useful. Users need USD context for decision-making.

**Implementation Challenges:**

**Challenge 1: CORS Restrictions**
- CoinGecko API doesn't allow browser requests
- **Solution:** Next.js API route as proxy (`/api/coingecko`)

**Challenge 2: Rate Limiting**
- Free tier: 10 calls/minute
- **Solution:** React Query caching (60-second staleTime) + conservative refetch intervals

**Challenge 3: Missing Tokens**
- Testnet tokens lack CoinGecko listings
- **Solution:** Derived pricing system (Phase 1.2)

---

### Key Decision: LP Position Discovery Without Subgraph

**Problem:**
Uniswap typically uses The Graph subgraph for position discovery. ETC subgraph infrastructure is limited.

**Decision:**
Query known pool addresses from token registry, check user's LP balance.

**Process:**
```typescript
// 1. Get list of known pools from registry
const knownPools = TOKEN_REGISTRY.flatMap(token =>
  token.pairs?.map(pair => pair.poolAddress) || []
);

// 2. Check user's LP balance for each pool
const balances = await Promise.all(
  knownPools.map(pool =>
    publicClient.readContract({
      address: pool,
      abi: erc20Abi,
      functionName: 'balanceOf',
      args: [userAddress],
    })
  )
);

// 3. Filter pools with non-zero balance
const activePools = knownPools.filter((_, i) => balances[i] > 0n);

// 4. Fetch pool metadata for active pools
const positions = await Promise.all(
  activePools.map(pool => getPoolMetadata(pool))
);
```

**Trade-off:**
Only discovers positions for known pools (requires manual registry updates).

**Future Enhancement:**
Integrate with ETCswap subgraph when available, or implement event log scanning.

---

## Phase 1.2: Derived Pricing (Breakthrough Feature)

### Key Decision: Derive Token Prices from Pool Ratios

**Problem:**
- CoinGecko only lists major tokens (ETC, WETC, USC)
- Testnet tokens have no listings
- Ecosystem tokens (new launches) lack API coverage
- Result: Can't show USD values for most tokens

**Breakthrough Insight:**
LP pools encode price information in reserve ratios!

**Formula:**
```typescript
// Given: Pool with token A (known price) and token B (unknown price)
priceB = (reserveA * priceA) / reserveB

// Example: WETC/USDC pool
// WETC reserve: 1000, WETC price: $20 (known from CoinGecko)
// USDC reserve: 20000
// → USDC price = (1000 * $20) / 20000 = $1.00
```

**Impact:**
- All tokens in LP pools can now be priced
- Enables testnet development with real USD values
- New tokens immediately priceable if paired with WETC/USC
- Reduces reliance on external APIs

---

### Key Decision: Multiple-Pool Aggregation (Median)

**Problem:**
Token may appear in multiple pools with slightly different prices due to arbitrage lag.

**Decision:**
Use **median** price (not mean) from all available pools.

**Why Median:**
- Robust against outliers (low-liquidity pools with stale prices)
- More accurate for thin markets
- Industry standard (DEX aggregators use median)

**Confidence Scoring:**
```typescript
const confidence =
  poolCount >= 3 ? 'high' :   // 3+ pools = high confidence
  poolCount === 2 ? 'medium' : // 2 pools = medium confidence
  'low';                       // 1 pool = low confidence
```

---

### Key Decision: Price Source Attribution

**Rationale:**
Users need to know where prices come from to assess reliability.

**Implementation:**
Every price displays its source inline:
- "CoinGecko" for API prices (ETC, WETC, USC)
- "ETCswap V2 (WETC/USDC)" for derived prices
- "ETCswap V2 (3 pools median)" for aggregated prices

**User Trust:**
Transparency builds confidence. Users can evaluate price reliability themselves.

---

## Phase 1.3: Advanced DeFi Features

### Key Decision: Multi-Fiat Currency Support

**Rationale:**
International users need local currency views (EUR, JPY, GBP, etc.).

**Implementation:**
- Exchange rate API (exchangerate-api.io)
- 1-hour caching (free tier: 1500 calls/month)
- Currency preference in workspace state (persists across sessions)
- Locale-aware formatting (e.g., "€1.234,56" for EUR)

**Currencies:**
USD, EUR, GBP, JPY, CNY, KRW, INR

---

### Key Decision: V3 Q64.96 Fixed-Point Arithmetic

**Problem:**
Uniswap V3 uses Q64.96 format (64.96 fixed-point) for price precision. JavaScript's `Number` type has insufficient precision (53 bits), causing errors in V3 calculations.

**Decision:**
Implement proper Q64.96 calculations using BigInt, convert to Number only at final step.

**Implementation:**
```typescript
const Q96 = 2n ** 96n;  // Use BigInt for exact calculation

function getSqrtRatioAtTick(tick: number): bigint {
  // Complex bit-shifting logic for 1.0001^tick
  // Returns BigInt in Q96 format
  // ...
}

function tickToPrice(tick: number): number {
  const sqrtRatio = getSqrtRatioAtTick(tick);
  const ratio = Number(sqrtRatio) / Number(Q96);  // Convert at final step
  return ratio ** 2;
}
```

**Why BigInt:**
- Exact arithmetic (no floating-point errors)
- Can represent 160-bit values (Q64.96 format)
- Standard approach in Uniswap V3 SDK

---

### Key Decision: Arbitrage Detection Threshold (1%)

**Question:**
What price deviation constitutes an arbitrage opportunity?

**Decision:**
1% threshold (adjustable per user in future).

**Rationale:**
- <0.5%: Too small (gas costs eat profit)
- 0.5-1%: Marginal (depends on position size)
- >1%: Clear opportunity
- >5%: Likely data error or manipulation

**Formula:**
```typescript
const deviationPercent = ((dexPrice - fmvPrice) / fmvPrice) * 100;

if (Math.abs(deviationPercent) >= 1.0) {
  // Flag as arbitrage opportunity
}
```

---

### Key Decision: Terminal-Style Arbitrage Alerts

**Rationale:**
Arbitrage opportunities are high-value, actionable insights. They deserve prominent display.

**Design:**
- Emerald green background (#10b981)
- Monospace font for price precision
- Expandable details section
- Actionable links: "Trade on ETCswap", "View on CoinGecko", "Mint/Redeem via Brale"

**User Feedback:**
Terminal-style design resonates with target audience (miners, developers). Green = "opportunity" (positive connotation).

---

## Cross-Cutting Patterns

### Pattern: Honest Empty States

**Rule:**
Never show "Coming Soon" or speculative features. Only show what actually exists.

**States:**
1. **Disconnected:** "Connect wallet to view" + Connect button
2. **Loading:** Spinner + "Loading..." message
3. **Error:** Red panel + error message + retry button
4. **Empty:** "No positions found" + helpful guidance
5. **Data:** Actual content

**Example:**
```tsx
if (!address) return <RequirementGate message="Connect wallet" />;
if (isLoading) return <Spinner message="Loading positions..." />;
if (error) return <ErrorPanel error={error} onRetry={refetch} />;
if (positions.length === 0) return <EmptyState message="No positions found" />;
return <PositionsList positions={positions} />;
```

---

### Pattern: Conservative Refetch Intervals

**Rationale:**
Balance UX (seeing updates) with performance (avoiding excessive RPC calls and rate limits).

**Intervals:**
- Native balance: 30 seconds
- ERC20 balances: 30 seconds
- LP positions: 45 seconds
- Prices: 60 seconds

**Why Conservative:**
- RPC providers rate-limit (100 req/sec)
- CoinGecko rate-limits (10 req/min on free tier)
- Blockchain state doesn't change that fast (15-second block time)
- Manual refresh button for immediate updates

---

### Pattern: Price Fallback Chain

**Hierarchy:**
1. **CoinGecko API:** Authoritative for major tokens (ETC, WETC, USC)
2. **Derived from Pools:** Calculated from LP ratios
3. **Null:** Show "-" or hide USD value (graceful degradation)

**Never:**
- Never show $0 when price unknown (confusing)
- Never show stale prices without indicator
- Never fail entire UI if price API down

---

## Key Technical Learnings

### 1. React Query is Essential for DeFi

**Why:**
- Automatic caching (reduces RPC calls)
- Background refetching (data stays fresh)
- Loading/error states (built-in)
- Request deduplication (multiple components share data)

**Pattern:**
Every blockchain query wrapped in React Query hook.

---

### 2. Structural Types Prevent Vendor Lock-In

**Anti-Pattern:**
```typescript
// BAD: Direct dependency on Wagmi types
function MyComponent({ account }: { account: UseAccountReturnType }) {
  // Now tightly coupled to Wagmi
}
```

**Best Practice:**
```typescript
// GOOD: Structural type
function MyComponent({ address }: { address?: Address }) {
  // Can work with any wallet library
}
```

**Benefit:**
Easy to switch Web3 libraries (Wagmi → Viem → custom) without refactoring UI components.

---

### 3. TypeScript Strict Mode Catches Bugs Early

**Enabled:**
```json
{
  "compilerOptions": {
    "strict": true,
    "noUncheckedIndexedAccess": true,
    "noImplicitReturns": true
  }
}
```

**Examples:**
- Caught potential `undefined` access: `prices[address]` → `prices[address] || 0`
- Caught missing return statements in conditional logic
- Forced explicit error handling

**Trade-off:**
Slower initial development, but fewer runtime bugs.

---

## Development Velocity Insights

### Why Phase 1 Took Longer Than Estimated

**Original Estimate:** 8-12 hours
**Actual Time:** ~27 hours

**Reasons:**
1. **Scope Expansion:** Added USD valuations (not originally planned)
2. **Derived Pricing:** Breakthrough feature took iteration to get right
3. **CoinGecko Integration:** CORS workaround and rate limiting
4. **Wagmi v3 Migration:** Mid-phase breaking changes
5. **V3 Math:** Q64.96 arithmetic more complex than expected
6. **Polish:** Empty states, error handling, UX refinement

**Lessons:**
- Financial data requires more precision than generic apps
- External APIs introduce complexity (CORS, rate limits, errors)
- Math-heavy features (V3 tick calculations) need careful implementation
- User testing reveals gaps in original plan (quantity-only → USD values)

---

### What Went Well

1. **Three-Layer Pattern:** Established early, used consistently, paid off
2. **Capability Registry:** Prevented scattered network checks throughout code
3. **Claude Code:** Autonomous refactoring accelerated multi-file changes
4. **Derived Pricing Breakthrough:** Unlocked testnet development and ecosystem tokens

---

### What Could Be Improved

1. **Earlier User Testing:** Would have identified USD valuation need sooner
2. **Subgraph Dependency:** LP position discovery is limited without subgraph
3. **More Unit Tests:** Relied heavily on manual testing
4. **Documentation Lag:** Wrote docs after implementation (should be concurrent)

---

## Future Phase Considerations

### Phase 2: Deploy (Strategy Execution)

**Key Challenges Anticipated:**
1. **Transaction Signing:** Move from read-only to write operations
2. **Gas Estimation:** Need to calculate gas costs accurately
3. **Transaction Monitoring:** Track pending/confirmed/failed states
4. **Error Handling:** Handle reverts, insufficient balance, etc.
5. **Multi-Step Transactions:** Approve + execute patterns

**Recommendations:**
- Build transaction queue system
- Add simulation before signing (prevent reverts)
- Clear transaction status UI (pending → confirmed → settled)
- Gas price estimator with low/medium/high presets

---

### Phase 3: Produce (Mining OS)

**Key Challenges Anticipated:**
1. **Mining Pool Integration:** Each pool has different API
2. **Payout Detection:** Monitor incoming transactions from pool addresses
3. **Hashrate Monitoring:** Requires pool API access or rig-level monitoring
4. **Strategy Automation:** Auto-deploy mined ETC into LP/yield

**Recommendations:**
- Start with single mining pool (Ethermine or 2Miners)
- Use RPC transaction monitoring for payout detection
- Build pool adapter pattern (similar to protocol adapters)

---

## Summary

Phase 1 exceeded expectations, delivering a comprehensive DeFi portfolio tracker with USD valuations, derived pricing, multi-fiat support, V3 position tracking, and arbitrage detection. The three-layer architecture pattern and capability registry system provide a solid foundation for future phases.

**Key Outcomes:**
- ✅ Complete portfolio view (native + ERC20 + V2 + V3)
- ✅ USD/fiat valuations for all assets
- ✅ Derived pricing breakthrough (enables testnet + ecosystem tokens)
- ✅ Arbitrage opportunity detection
- ✅ Multi-currency support (7 currencies)
- ✅ Scalable architecture patterns

**Total Development Time:** ~27 hours (Jan 9-15, 2026)

---

## References

- **Completion Reports:** `/docs/completion-reports/phase-1/`
- **Three-Layer Pattern:** `/docs/architecture/patterns.md`
- **Capability Registry:** `/src/lib/capabilities/registry.ts`
- **Derived Pricing:** `/src/lib/portfolio/derived-prices.ts`
- **V3 Math:** `/src/lib/portfolio/v3-math.ts`
- **Commit Range:** Phase 1.0-1.3 (`59d775d` → `5f4d469`)
