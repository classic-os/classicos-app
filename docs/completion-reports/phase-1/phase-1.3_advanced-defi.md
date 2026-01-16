# Phase 1.3: Advanced DeFi Features

**Date:** January 15, 2026
**Commit Range:** `0409df5` → `5f4d469`
**Development Time:** ~6 hours

---

## Overview

Extended portfolio capabilities with multi-fiat currency support, ETCswap V3 concentrated liquidity position tracking, arbitrage opportunity detection, and V3-specific APY calculations. This phase transformed Classic OS from a USD-centric portfolio tracker into an international DeFi observation platform with advanced market inefficiency detection.

## Objectives

### Core Features
1. Multi-fiat currency support (USD, EUR, GBP, JPY, CNY, KRW, INR)
2. ETCswap V3 concentrated liquidity position tracking with NFT enumeration
3. Arbitrage opportunity detection (DEX vs. CEX price deviations)
4. V3 APY calculations with concentration factor and in-range probability
5. Terminal-style arbitrage alerts with actionable links

### Technical Challenges
- Q64.96 fixed-point arithmetic for V3 tick math
- V3 position value calculations with tick ranges
- Multi-pool price deviation detection
- V3 arbitrage price derivation with decimal adjustments
- Currency conversion and locale-aware formatting

---

## Commits

### `0409df5` - Multi-fiat currency support
**Timestamp:** 2026-01-15 13:50:03
**Message:** "Portfolio: add multi-fiat currency support (Phase 1.3)"

**Changes:**
- Integrated exchangerate-api.io for real-time exchange rates
- Added currency selector dropdown with 7 major currencies
- Implemented currency conversion utilities
- Built locale-aware formatting (e.g., "€1.234,56" for EUR)
- Persisted currency preference in workspace state (localStorage)
- Added multi-tab synchronization for currency changes
- Updated all USD values to respect selected currency

**Supported Currencies:**
- USD (🇺🇸 United States Dollar) - base currency
- EUR (🇪🇺 Euro)
- GBP (🇬🇧 British Pound Sterling)
- JPY (🇯🇵 Japanese Yen)
- CNY (🇨🇳 Chinese Yuan)
- KRW (🇰🇷 South Korean Won)
- INR (🇮🇳 Indian Rupee)

**Key Files:**
- `src/lib/currencies/exchange-rates.ts` - Exchange rate fetcher
- `src/lib/currencies/format.ts` - Currency formatting utilities
- `src/lib/currencies/useExchangeRates.ts` - React Query hook with caching
- `src/lib/state/workspace.ts` - Added currency preference
- `src/components/ui/CurrencySelector.tsx` - Currency selector UI

**Implementation:**
```typescript
// Fetch exchange rates
const { data: rates } = useExchangeRates();

// Convert USD to selected currency
const convertedValue = usdValue * (rates?.[selectedCurrency] || 1);

// Format with locale awareness
const formatted = formatCurrency(convertedValue, selectedCurrency);
// USD: "$1,234.56"
// EUR: "€1.234,56"
// JPY: "¥123,456"
```

**Caching Strategy:**
- Exchange rates cached for 1 hour
- Reduces API calls (180 calls/day limit on free tier)
- Automatic refresh on cache expiry

### `1fc3fdb` - ETCswap V3 position tracking
**Timestamp:** 2026-01-15 15:07:23
**Message:** "feat(portfolio): Add ETCswap V3 concentrated liquidity position tracking"

**Changes:**
- Implemented V3 position discovery via NFT enumeration
- Built V3 position metadata fetcher (tick ranges, liquidity, fees)
- Added pool state queries (current tick, liquidity)
- Created initial V3 math utilities (tick to price conversion)
- Updated PositionCard component to handle V3 positions
- Added "In Range" / "Out of Range" status indicators
- Displayed fee tier badges (0.01%, 0.05%, 0.30%, 1%)

**Key Files:**
- `src/lib/portfolio/adapters/etcswap-v3-positions.ts` - V3 position fetcher
- `src/lib/portfolio/abis/uniswap-v3-nonfungible-position-manager.ts` - NFT Position Manager ABI
- `src/lib/portfolio/abis/uniswap-v3-pool.ts` - V3 Pool ABI
- `src/lib/portfolio/v3-math.ts` - V3 math utilities (initial version)
- Updated `src/components/portfolio/PositionCard.tsx` - V3 support
- `src/hooks/useETCswapV3Positions.ts` - React Query wrapper

**V3 Position Discovery:**
```typescript
// 1. Get user's position NFT count
const balance = await positionManager.read.balanceOf([userAddress]);

// 2. Enumerate NFT IDs
const tokenIds: bigint[] = [];
for (let i = 0; i < balance; i++) {
  const tokenId = await positionManager.read.tokenOfOwnerByIndex([userAddress, i]);
  tokenIds.push(tokenId);
}

// 3. Fetch position metadata for each NFT
const positions = await Promise.all(
  tokenIds.map(tokenId =>
    positionManager.read.positions([tokenId])
  )
);

// 4. Filter out closed positions (zero liquidity)
const activePositions = positions.filter(pos => pos.liquidity > 0);
```

**V3 Position Display:**
- Token pair logos with V3 badge
- Fee tier (e.g., "0.30%")
- Tick range (e.g., "-887220 to 887220")
- In Range status (green checkmark) or Out of Range (yellow warning)
- Min/Max prices for tick range

### `2dbaf74` - Q64.96 fixed-point arithmetic
**Timestamp:** 2026-01-15 15:53:34
**Message:** "portfolio: Implement proper Q64.96 fixed-point arithmetic for V3 math"

**Changes:**
- Implemented proper Uniswap V3 Q64.96 format calculations
- Built `tickToPrice()` function with precision handling
- Created `getTokenAmountsFromLiquidity()` for position value
- Added `getSqrtRatioAtTick()` for intermediate calculations
- Fixed precision loss issues in tick-to-price conversions

**Key Math:**
```typescript
// Q64.96 Format: price = 1.0001^tick * 2^96
// For tick range -887272 to 887272

function getSqrtRatioAtTick(tick: number): bigint {
  const absTick = Math.abs(tick);

  // Calculate 1.0001^absTick using bit manipulation
  let ratio = /* complex bit-shifting logic */;

  // Apply sign
  if (tick < 0) ratio = Q96 ** 2n / ratio;

  return ratio;
}

function tickToPrice(tick: number): number {
  const sqrtRatio = getSqrtRatioAtTick(tick);
  const ratio = Number(sqrtRatio) / Number(Q96);
  return ratio ** 2;
}
```

**Token Amount Calculation:**
```typescript
function getTokenAmountsFromLiquidity(
  liquidity: bigint,
  currentTick: number,
  tickLower: number,
  tickUpper: number
): { amount0: number; amount1: number } {
  const sqrtPriceCurrent = getSqrtRatioAtTick(currentTick);
  const sqrtPriceLower = getSqrtRatioAtTick(tickLower);
  const sqrtPriceUpper = getSqrtRatioAtTick(tickUpper);

  if (currentTick < tickLower) {
    // Position entirely in token0
    const amount0 = calculateAmount0(liquidity, sqrtPriceLower, sqrtPriceUpper);
    return { amount0, amount1: 0 };
  } else if (currentTick >= tickUpper) {
    // Position entirely in token1
    const amount1 = calculateAmount1(liquidity, sqrtPriceLower, sqrtPriceUpper);
    return { amount0: 0, amount1 };
  } else {
    // Position active (in range)
    const amount0 = calculateAmount0(liquidity, sqrtPriceCurrent, sqrtPriceUpper);
    const amount1 = calculateAmount1(liquidity, sqrtPriceLower, sqrtPriceCurrent);
    return { amount0, amount1 };
  }
}
```

### `3c67243` - Arbitrage opportunity detection
**Timestamp:** 2026-01-15 15:25:46
**Message:** "portfolio: Add arbitrage opportunity detection"

**Changes:**
- Built arbitrage detection system comparing DEX vs. CoinGecko FMV prices
- Implemented V2 spot price calculation from pool ratios
- Added V3 spot price calculation from current tick
- Created deviation percentage calculator with 1% threshold
- Added arbitrage opportunity type classification (premium/discount)
- Displayed arbitrage opportunities in position cards

**Key Files:**
- `src/lib/portfolio/arbitrage-detection.ts` - Core detection logic
- Updated `src/components/portfolio/PositionCard.tsx` - Arbitrage display

**Detection Logic:**
```typescript
// 1. Get DEX spot price (from pool ratio or V3 tick)
const dexPrice = calculateDEXSpotPrice(position);

// 2. Get CoinGecko FMV price (CEX-based)
const fmvPrice = getCoinGeckoPrice(token);

// 3. Calculate deviation
const deviationPercent = ((dexPrice - fmvPrice) / fmvPrice) * 100;

// 4. If |deviation| >= 1%, create opportunity
if (Math.abs(deviationPercent) >= 1.0) {
  opportunities.push({
    tokenSymbol: token.symbol,
    dexPrice,
    fmvPrice,
    deviationPercent,
    type: deviationPercent > 0 ? 'premium' : 'discount',
    mechanism: token.symbol === 'USC' ? 'fiat-backed' : 'cex-trade',
    source: 'ETCswap V2 WETC/USC',
  });
}
```

**Arbitrage Types:**
1. **Premium** (DEX > FMV)
   - Action: Sell on DEX, buy on CEX
   - Profit from DEX overvaluation

2. **Discount** (DEX < FMV)
   - Action: Buy on DEX, sell on CEX
   - Profit from DEX undervaluation

**Arbitrage Mechanisms:**
1. **CEX Trade** (WETC)
   - Buy/sell ETC on centralized exchanges
   - Wrap/unwrap via WETC contract
   - Trade on ETCswap DEX

2. **Fiat-Backed** (USC)
   - Mint USC via Brale (1:1 with USD)
   - Trade on DEX if premium
   - Redeem via Brale if discount

### `9b4a980` - Arbitrage color coding fix
**Timestamp:** 2026-01-15 15:38:33
**Message:** "portfolio: Fix arbitrage color coding to represent DEX action"

**Changes:**
- Fixed color coding logic for arbitrage opportunities
- Green badge for "buy DEX" (discount) opportunities
- Red badge for "sell DEX" (premium) opportunities
- Clarified action messaging in tooltips

### `2273b58` - V3 arbitrage USD price derivation
**Timestamp:** 2026-01-15 16:08:36
**Message:** "portfolio: Fix V3 arbitrage USD price derivation formulas"

**Changes:**
- Fixed V3 spot price USD derivation logic
- Adjusted for decimal differences between token0 and token1
- Corrected formula for deriving USD prices from tick prices
- Added console logging for debugging price calculations

**Decimal Adjustment Formula:**
```typescript
// tickToPrice() returns: (smallest_unit_token1) / (smallest_unit_token0)
// To convert to human-readable: (whole_token1) / (whole_token0)

const rawPriceToken1PerToken0 = tickToPrice(currentTick);
const decimalAdjustment = Math.pow(10, token0.decimals - token1.decimals);
const humanPrice = rawPriceToken1PerToken0 * decimalAdjustment;

// Example: WETC (18 decimals) / USC (6 decimals)
// If tick gives rawPrice = 1.0e-12 (1 smallest USC per 1 smallest WETC)
// Adjusted = 1.0e-12 * 10^(18-6) = 1.0e-12 * 10^12 = 1.0
// Meaning: 1 WETC = 1 USC (in human terms)
```

**USD Price Derivation:**
```typescript
// If token0 has known USD price (e.g., WETC = $20)
// priceToken1PerToken0 = 1.0 (1 WETC = 1 USC)
// token1 USD price = fmv0 / priceToken1PerToken0 = $20 / 1.0 = $20

// If token1 has known USD price (e.g., USC = $1)
// priceToken1PerToken0 = 1.0
// token0 USD price = fmv1 * priceToken1PerToken0 = $1 * 1.0 = $1
```

### `563446b` - V3 APY calculations
**Timestamp:** 2026-01-15 17:48:14
**Message:** "portfolio: Add V3 concentrated liquidity APY calculations"

**Changes:**
- Implemented V3-specific APY estimation logic
- Calculated concentration factor from tick range
- Estimated in-range probability based on tick range width
- Accounted for variable fee tiers (0.01%, 0.05%, 0.30%, 1%)
- Added confidence scoring for V3 APY estimates

**Key Files:**
- Updated `src/lib/portfolio/lp-apy.ts` - Added `estimateV3APY()` function

**V3 APY Formula:**
```typescript
// 1. Calculate concentration factor
const fullRangeTicks = 887272 * 2;  // -887272 to 887272
const tickRange = tickUpper - tickLower;
const concentrationFactor = fullRangeTicks / tickRange;
// Example: 50% of full range = 2x concentration = 2x fees when in range

// 2. Estimate in-range probability
const inRangeProbability = calculateInRangeProbability(
  tickRange,
  fullRangeTicks,
  currentTick,
  tickLower,
  tickUpper
);

// 3. Calculate user's effective share of pool fees
const effectiveShare = (concentrationFactor * inRangeProbability) / estimatedActiveLPs;

// 4. Estimate daily fees
const feeDecimal = feeTier / 1000000;  // e.g., 3000 = 0.003 = 0.3%
const poolDailyFees = estimatedDailyVolume * feeDecimal;
const userDailyFees = poolDailyFees * effectiveShare;

// 5. Calculate APY
const apy = (userDailyFees / positionValue) * 365 * 100;
```

**In-Range Probability Heuristics:**
```typescript
const fullRangeTicks = 887272 * 2;

if (tickRange >= fullRangeTicks * 0.8) {
  // Near full range
  inRangeProbability = 0.95;
} else if (tickRange >= fullRangeTicks * 0.4) {
  // Wide range
  inRangeProbability = 0.80;
} else if (tickRange >= fullRangeTicks * 0.2) {
  // Medium range
  inRangeProbability = 0.60;
} else if (tickRange >= fullRangeTicks * 0.1) {
  // Narrow range
  inRangeProbability = 0.40;
} else {
  // Very narrow range
  inRangeProbability = 0.20;
}

// Adjust if currently out of range
if (!inRange) {
  inRangeProbability *= 0.5;
}
```

### `430faa9` - V3 APY UI improvements
**Timestamp:** 2026-01-15 17:58:09
**Message:** "portfolio: Add V3 APY calculations and improve UI"

**Changes:**
- Integrated V3 APY calculations into PositionCard
- Added color coding (green for in-range, yellow for out-of-range)
- Enhanced tooltips explaining V3 APY methodology
- Displayed confidence levels (high/medium/low)

### `c387f1c` - Terminal-style arbitrage alerts
**Timestamp:** 2026-01-15 18:43:14
**Message:** "portfolio: Terminal-style arbitrage alert with native ETC swap links"

**Changes:**
- Redesigned arbitrage display with terminal-inspired styling
- Emerald green background (#10b981) with monospace font
- Added actionable links:
  - "Trade on ETCswap" - Direct link to ETCswap swap interface
  - "View on CoinGecko" - CEX price discovery
  - "Mint/Redeem via Brale" - USC arbitrage (for fiat-backed tokens)
- Implemented expandable details section
- Fixed WETC swap URL to use correct token addresses
- Added clear action messaging (e.g., "sell DEX, buy CEX")

**Terminal Alert UI:**
```
┏━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━┓
┃ ▸ WETC trading 2.34% above FMV (sell DEX, buy CEX)     ┃
┃   DEX: $20.47 • FMV: $20.00                            ┃
┃   [Trade on ETCswap] [View on CoinGecko]               ┃
┗━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━┛
```

### `3631b39` - Remove redundant arbitrage badge
**Timestamp:** 2026-01-15 18:46:32
**Message:** "portfolio: Remove redundant arbitrage badge from V3 position header"

**Changes:**
- Cleaned up duplicate arbitrage indicators
- Kept terminal-style alert as primary arbitrage display
- Removed badge from position header to avoid redundancy

### `5f4d469` - Documentation update
**Timestamp:** 2026-01-15 19:09:37
**Message:** "docs: Update Phase 1 completion report with Phase 1.3 achievements"

**Changes:**
- Updated Phase 1 completion report with Phase 1.3 features
- Documented multi-fiat support, V3 positions, arbitrage detection, V3 APY
- Added technical implementation details
- Recorded challenges and solutions

---

## Achievements

### 1. Multi-Fiat Currency Support
- ✅ 7 major currencies (USD, EUR, GBP, JPY, CNY, KRW, INR)
- ✅ Real-time exchange rates from exchangerate-api.io
- ✅ Locale-aware formatting (e.g., "€1.234,56" vs. "$1,234.56")
- ✅ Currency selector in Portfolio Summary
- ✅ Preference persists in localStorage
- ✅ Multi-tab synchronization
- ✅ 1-hour API cache to reduce calls

**Impact:**
- Supports international users viewing portfolio in local currency
- Reduces cognitive load (no manual conversion needed)
- Industry standard (all major DeFi dashboards support multi-currency)

### 2. ETCswap V3 Concentrated Liquidity Positions
- ✅ NFT-based position discovery (enumerate user's NFTs)
- ✅ Position metadata fetching (tick ranges, liquidity, fees)
- ✅ Q64.96 fixed-point arithmetic for precise calculations
- ✅ Token amount calculations from liquidity and ticks
- ✅ In Range / Out of Range status indicators
- ✅ Fee tier display (0.01%, 0.05%, 0.30%, 1%)
- ✅ Min/Max price display for tick range
- ✅ V3 position value in USD

**Impact:**
- Users can track V3 concentrated liquidity positions
- Enables capital-efficient liquidity provision strategies
- Differentiates Classic OS from basic portfolio trackers

### 3. Arbitrage Opportunity Detection
- ✅ DEX vs. CEX price deviation detection
- ✅ V2 spot price calculation from pool ratios
- ✅ V3 spot price calculation from current tick
- ✅ 1% deviation threshold for opportunity flagging
- ✅ Premium/Discount classification
- ✅ CEX trade vs. Fiat-backed mechanism identification
- ✅ Terminal-style alert UI with emerald green styling
- ✅ Actionable links (ETCswap, CoinGecko, Brale)

**Impact:**
- Users can identify and capitalize on arbitrage opportunities
- Improves capital efficiency across CEX/DEX markets
- Educational tool for understanding market inefficiencies

### 4. V3 APY Calculations
- ✅ Concentration factor calculation
- ✅ In-range probability estimation
- ✅ Variable fee tier support (0.01% to 1%)
- ✅ Effective share calculation based on concentration
- ✅ Color-coded display (green for in-range, yellow for out-of-range)
- ✅ Confidence scoring (high/medium/low)
- ✅ Detailed methodology tooltips

**Impact:**
- Users understand yield potential of V3 positions
- Enables informed decision-making for liquidity provision
- Helps optimize tick range selection

### 5. Portfolio Summary Enhancements
- ✅ Total value display in selected currency
- ✅ Currency selector integration
- ✅ V3 positions included in total value
- ✅ Separate V2 and V3 position counts
- ✅ Testnet indicators

---

## Key Design Decisions

### Decision: Multi-Fiat Support via Exchange Rate API

**Context:**
International users need to view portfolio values in their local currency, not just USD.

**Decision:**
Integrate exchange rate API (exchangerate-api.io) for real-time currency conversion.

**Rationale:**
- **User Demand:** Global user base (Japan, EU, India, China, South Korea)
- **Industry Standard:** All major DeFi dashboards support multi-currency
- **Simple Integration:** Exchange rate API is straightforward
- **Cost-Effective:** Free tier supports 1500 calls/month (sufficient with 1-hour caching)

**Alternatives Considered:**
1. **Manual rate entry**
   - Rejected: Poor UX, stale data
2. **Blockchain-based oracle (Chainlink)**
   - Rejected: Overkill for simple exchange rates, higher complexity
3. **No multi-currency support**
   - Rejected: Limits international adoption

**Implementation:**
```typescript
// Fetch exchange rates (cached 1 hour)
const { data: rates } = useExchangeRates();

// Convert USD to selected currency
const value = usdValue * (rates?.[selectedCurrency] || 1);

// Format with locale awareness
const formatted = new Intl.NumberFormat(locale, {
  style: 'currency',
  currency: selectedCurrency,
}).format(value);
```

### Decision: Q64.96 Fixed-Point Arithmetic for V3

**Context:**
Uniswap V3 uses Q64.96 format (64.96 fixed-point) for precise price representation. JavaScript's `Number` type has precision limitations that cause errors in tick math.

**Decision:**
Implement proper Q64.96 calculations using BigInt for intermediate calculations, converting to Number only at final step.

**Rationale:**
- **Precision:** Tick calculations require exact arithmetic
- **Correctness:** V3 position values must match on-chain values
- **Standard:** Uniswap V3 SDK uses Q64.96 format
- **Security:** Incorrect calculations could mislead users about position values

**Implementation:**
```typescript
const Q96 = 2n ** 96n;  // Use BigInt for exact calculation

function getSqrtRatioAtTick(tick: number): bigint {
  // Complex bit-shifting logic for 1.0001^tick
  // Returns BigInt in Q96 format
}

function tickToPrice(tick: number): number {
  const sqrtRatio = getSqrtRatioAtTick(tick);
  const ratio = Number(sqrtRatio) / Number(Q96);  // Convert at final step
  return ratio ** 2;
}
```

**Alternatives Considered:**
1. **Use JavaScript Number throughout**
   - Rejected: Precision loss causes incorrect position values
2. **Use external library (e.g., Uniswap SDK)**
   - Rejected: Large bundle size, unnecessary dependencies
3. **Approximate calculations**
   - Rejected: Unacceptable for financial data

### Decision: Terminal-Style Arbitrage Alerts

**Context:**
Arbitrage opportunities are actionable insights that should stand out visually.

**Decision:**
Design terminal-style alerts with emerald green background, monospace font, and actionable links.

**Rationale:**
- **Visual Hierarchy:** Green background draws attention
- **Brand Consistency:** Matches Classic OS terminal aesthetic
- **Actionability:** Links enable immediate execution
- **Clarity:** Monospace font improves number readability
- **Differentiation:** Unique design stands out from generic badges

**Implementation:**
```tsx
<div className="rounded-lg bg-emerald-600/10 border border-emerald-600/30 p-4">
  <div className="font-mono text-emerald-400">
    ▸ WETC trading 2.34% above FMV (sell DEX, buy CEX)
  </div>
  <div className="text-emerald-500/70 text-sm mt-2">
    DEX: $20.47 • FMV: $20.00
  </div>
  <div className="mt-3 flex gap-2">
    <Link href="..." className="btn-primary">Trade on ETCswap</Link>
    <Link href="..." className="btn-secondary">View on CoinGecko</Link>
  </div>
</div>
```

---

## Technical Details

### V3 Position Discovery Flow

```typescript
// 1. Query NonfungiblePositionManager for user's NFTs
const positionManager = getContract({
  address: POSITION_MANAGER_ADDRESS,
  abi: NonFungiblePositionManagerABI,
});

const balance = await positionManager.read.balanceOf([userAddress]);

// 2. Enumerate token IDs
const tokenIds: bigint[] = [];
for (let i = 0; i < Number(balance); i++) {
  const tokenId = await positionManager.read.tokenOfOwnerByIndex([
    userAddress,
    BigInt(i),
  ]);
  tokenIds.push(tokenId);
}

// 3. Fetch position metadata for each NFT
const positions = await Promise.all(
  tokenIds.map(async (tokenId) => {
    const pos = await positionManager.read.positions([tokenId]);
    return {
      tokenId,
      token0: pos.token0,
      token1: pos.token1,
      fee: pos.fee,
      tickLower: pos.tickLower,
      tickUpper: pos.tickUpper,
      liquidity: pos.liquidity,
    };
  })
);

// 4. Query pool contracts for current state
const enrichedPositions = await Promise.all(
  positions.map(async (pos) => {
    const pool = getContract({
      address: computePoolAddress(pos.token0, pos.token1, pos.fee),
      abi: UniswapV3PoolABI,
    });

    const slot0 = await pool.read.slot0();
    return {
      ...pos,
      currentTick: slot0.tick,
      currentSqrtPriceX96: slot0.sqrtPriceX96,
    };
  })
);

// 5. Calculate token amounts
const positionsWithAmounts = enrichedPositions.map((pos) => {
  const { amount0, amount1 } = getTokenAmountsFromLiquidity(
    pos.liquidity,
    pos.currentTick,
    pos.tickLower,
    pos.tickUpper,
    token0Decimals,
    token1Decimals
  );

  return { ...pos, amount0, amount1 };
});
```

### V3 Arbitrage Price Derivation

```typescript
// V3 uses tick-based pricing
const rawPriceToken1PerToken0 = tickToPrice(currentTick);

// Adjust for decimal differences
const decimalAdjustment = 10 ** (token0.decimals - token1.decimals);
const humanPrice = rawPriceToken1PerToken0 * decimalAdjustment;

// Derive USD prices
if (fmv0 !== null) {
  // If token0 has known USD price (e.g., WETC = $20)
  // humanPrice = token1 per token0 (e.g., 1 USC per 1 WETC = 1.0)
  // token1 USD price = fmv0 / humanPrice = $20 / 1.0 = $20
  const token1USDPrice = fmv0 / humanPrice;
}

if (fmv1 !== null) {
  // If token1 has known USD price (e.g., USC = $1)
  // humanPrice = token1 per token0 (e.g., 1.0)
  // token0 USD price = fmv1 * humanPrice = $1 * 1.0 = $1
  const token0USDPrice = fmv1 * humanPrice;
}
```

---

## Timeline

| Commit | Time | Duration | Activity |
|--------|------|----------|----------|
| `0409df5` | 13:50 | - | Multi-fiat currency support |
| `1fc3fdb` | 15:07 | ~1h 17min | V3 position tracking |
| `3c67243` | 15:26 | 19min | Arbitrage detection |
| `9b4a980` | 15:39 | 13min | Arbitrage color fix |
| `2dbaf74` | 15:54 | 15min | Q64.96 math implementation |
| `2273b58` | 16:09 | 15min | V3 arbitrage price derivation |
| `563446b` | 17:48 | ~1h 39min | V3 APY calculations |
| `430faa9` | 17:58 | 10min | V3 APY UI |
| `c387f1c` | 18:43 | 45min | Terminal-style arbitrage alerts |
| `3631b39` | 18:46 | 3min | Remove redundant badge |
| `5f4d469` | 19:10 | 24min | Documentation update |

**Total active development:** ~6 hours (Jan 15 afternoon to evening)

---

## Outcomes

1. **International Support:** Users can view portfolio in 7 major currencies
2. **V3 Position Tracking:** Full support for concentrated liquidity positions
3. **Arbitrage Detection:** Users can identify and act on market inefficiencies
4. **V3 APY Insights:** Users understand yield potential with concentration considerations
5. **Complete Portfolio View:** All DeFi positions (V2 + V3) tracked with USD/fiat values

---

## Challenges & Solutions

### Challenge: Q64.96 Precision in JavaScript

**Problem:**
JavaScript's `Number` type has 53 bits of precision. Q64.96 format uses 160 bits (64 for integer, 96 for fractional), causing precision loss.

**Solution:**
- Use `BigInt` for intermediate calculations
- Convert to `Number` only at final step
- Verify calculations against Uniswap V3 SDK test cases
- Added extensive testing for edge cases (extreme ticks)

### Challenge: V3 Arbitrage Decimal Adjustment

**Problem:**
V3 tick prices are expressed as token1/token0 ratios in smallest units, not human-readable units. WETC (18 decimals) / USC (6 decimals) requires 10^12 adjustment.

**Solution:**
- Calculate decimal difference: `decimals0 - decimals1`
- Apply adjustment: `humanPrice = tickPrice * 10^(decimals0 - decimals1)`
- Extensive console logging to debug formula
- Verified against known market prices

**Example:**
```typescript
// WETC (18 decimals) / USC (6 decimals)
const tickPrice = 1.0e-12;  // 1 smallest USC per 1 smallest WETC
const adjustment = 10 ** (18 - 6);  // 10^12
const humanPrice = tickPrice * adjustment;  // 1.0 (1 USC per 1 WETC)
```

### Challenge: V3 APY Without Historical Data

**Problem:**
Accurate V3 APY requires:
- Historical trading volume
- Time spent in/out of range
- Fee accrual over time

None of this data is available on-chain without subgraph.

**Solution:**
- Built heuristic-based estimation system
- Used concentration factor as multiplier
- Estimated in-range probability from tick range width
- Assigned confidence levels to set user expectations
- Planned future integration with subgraph when available

---

## Next Steps

**Future Enhancements:**
1. **Subgraph Integration:** Historical volume and fee data for accurate APY
2. **Impermanent Loss Tracking:** Calculate IL for V2 and V3 positions over time
3. **Position Optimization:** Suggest optimal tick ranges for V3 positions
4. **Arbitrage Automation:** Execute arbitrage trades via smart contracts
5. **Additional Currencies:** Expand beyond 7 major currencies

**Phase 2: Strategy Deployment**
Build "Deploy" module for executing DeFi strategies (liquidity provision, yield farming, automated rebalancing).

---

## Summary

Phase 1.3 transformed Classic OS from a basic portfolio tracker into an advanced DeFi observation platform. Multi-fiat support enables international adoption. V3 position tracking and APY calculations provide insights for capital-efficient liquidity provision. Arbitrage detection helps users identify and capitalize on market inefficiencies across CEX/DEX markets.

**Total Phase 1 (1.1 + 1.2 + 1.3):** ~21 hours development time
