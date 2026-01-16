# Phase 0.2 Context: Next.js App Shell

**Date:** January 8, 2026
**Agent:** GitHub Copilot
**Commits:** `fc63421` → `d6ec33a`

---

## Key Architectural Decisions

### Decision: App Router (Not Pages Router)

**Context:**
Next.js 13+ offers two routing systems: Pages Router (legacy) and App Router (new).

**Decision:**
Use App Router with Server Components as default.

**Rationale:**
1. **Future-Proof:** App Router is Next.js direction
2. **Performance:** Server Components reduce JavaScript bundle size
3. **Better DX:** Nested layouts, streaming, better data fetching
4. **Industry Momentum:** New tutorials and libraries target App Router

**Trade-offs:**
- Smaller ecosystem (some libraries still Pages Router only)
- Learning curve (Server vs. Client Components)
- Breaking changes between Next.js versions (13 → 14 → 15 → 16)

**Key Pattern:**
```tsx
// Default: Server Component (no 'use client')
export default async function Page() {
  const data = await fetchData();  // Server-side only
  return <div>{data}</div>;
}

// Client Component when needed
'use client';
export function InteractiveButton() {
  const [count, setCount] = useState(0);
  return <button onClick={() => setCount(count + 1)}>{count}</button>;
}
```

---

### Decision: Terminal-Inspired UI Design

**Visual Elements:**
- **Colors:**
  - Background: Pure black (`#000000`)
  - Primary text: Green (`#22c55e` - Tailwind green-500)
  - Accent: Bright green (`#4ade80` - Tailwind green-400)
  - Muted: Gray (`#9ca3af` - Tailwind gray-400)

- **Typography:**
  - Primary font: JetBrains Mono (monospace)
  - Fallback: Courier New, monospace
  - All text rendered in monospace (even prose)

- **Layout:**
  - Fixed sidebar (240px width, left-aligned)
  - Fluid content area (flex-grow)
  - Fixed status bar (32px height, bottom-aligned)
  - No rounded corners on main shell (straight edges)

**Rationale:**
1. **Brand Consistency:** "Operating System" concept needs OS-style UI
2. **Technical Audience:** Miners and developers appreciate terminal aesthetics
3. **Differentiation:** Stands out from colorful consumer DeFi apps
4. **Readability:** Monospace fonts improve number alignment (important for financial data)

**Inspiration:**
- HiveOS (mining dashboard)
- VS Code terminal
- Classic UNIX/Linux terminal emulators

---

### Decision: Sidebar Navigation Structure

**Layout:**
```
╔══════════════════════╗
║  Classic OS          ║  ← Header
║─────────────────────║
║  ⌘ Dashboard         ║  ← Navigation items
║  ▣ Portfolio         ║
║  ⚡ Deploy           ║
║  ⊞ Markets           ║
║  ⚙ Produce           ║  ← Conditional (PoW only)
╚══════════════════════╝
```

**Design Choices:**
1. **Icon + Label:** Icons provide visual anchors, labels ensure clarity
2. **Vertical Stack:** Industry standard, scalable to more modules
3. **Active State:** Bold text + accent color for current page
4. **Collapsible (Future):** Sidebar can collapse on mobile (hamburger menu)

**Module Order Rationale:**
1. Dashboard - Overview/home
2. Portfolio - Observe (most common action)
3. Deploy - Execute strategies
4. Markets - Access liquidity
5. Produce - Mining OS (PoW-specific, appears last)

---

### Decision: Status Bar (Footer)

**Purpose:**
Persistent display of system state without taking main content space.

**Information Displayed:**
- App version
- Network name (e.g., "ETC Mainnet", "Mordor Testnet")
- Connection status (e.g., "Not Connected", "Connected via MetaMask")
- Wallet address (when connected, truncated)

**Why Bottom (Not Top):**
- Top area reserved for page headers
- Bottom is persistent across navigation
- Matches terminal/IDE status bar patterns (VS Code, tmux)

**Design:**
- Dark gray background (`bg-gray-900`)
- Single line, 32px height
- Pipe-separated fields (e.g., `v0.1  |  ETC Mainnet  |  Not Connected`)
- Right-aligned connection status

---

## Component Architecture

### AppShell Pattern

**Purpose:**
Persistent layout wrapper that appears on every page.

**Structure:**
```tsx
// app/layout.tsx
export default function RootLayout({ children }) {
  return (
    <html>
      <body>
        <div className="flex h-screen">
          <Sidebar />
          <main className="flex-1 overflow-auto">
            {children}  {/* Page content */}
          </main>
        </div>
        <StatusBar />
      </body>
    </html>
  );
}
```

**Benefits:**
- Sidebar and status bar never re-render on navigation
- Consistent layout across all pages
- Easy to add global UI elements (modals, toasts, etc.)

---

### Page Structure Convention

**Every page follows this pattern:**
```tsx
export default function Page() {
  return (
    <div className="p-8">
      <PageHeader
        title="Portfolio"
        description="View your assets, LP positions, and activity"
      />

      <div className="mt-8 space-y-6">
        {/* Page content */}
      </div>
    </div>
  );
}
```

**Benefits:**
- Consistent spacing and layout
- Clear visual hierarchy
- Easy to scan and navigate

---

## Responsive Design Strategy

### Breakpoints (Tailwind Defaults)

- **Mobile:** `< 768px` (sidebar collapses to hamburger menu)
- **Tablet:** `768px - 1024px` (sidebar visible, content adjusted)
- **Desktop:** `> 1024px` (full layout)

### Mobile Considerations (Future)

**Phase 0.2 Decision:** Build desktop-first, optimize for mobile later.

**Rationale:**
- Primary users (miners) use desktop for monitoring
- DeFi interfaces are complex (better on larger screens)
- Mobile optimization is separate effort (Phase 2+)

**Mobile Strategy (When Implemented):**
- Collapsible sidebar (hamburger menu)
- Simplified charts and tables
- Touch-friendly buttons (larger hit areas)
- Bottom navigation bar (alternative to sidebar)

---

## Empty State Pattern

**Purpose:**
Communicate unimplemented features clearly without "coming soon" speculation.

**Pattern:**
```tsx
export default function EmptyPage() {
  return (
    <div className="flex items-center justify-center h-full">
      <div className="text-center text-gray-400">
        <div className="text-6xl mb-4">▢</div>
        <div>This feature requires Web3 connectivity</div>
        <div className="text-sm mt-2">Connect wallet to continue</div>
      </div>
    </div>
  );
}
```

**Rules:**
1. **No "Coming Soon":** Don't promise features not yet built
2. **Explain Prerequisites:** If wallet needed, say so
3. **Simple Icon:** Single emoji or Unicode character
4. **Clear Messaging:** 1-2 sentences max

---

## Development Workflow

### Hot Module Reload

**Next.js 16 Turbopack:**
- Extremely fast hot reload (<50ms)
- Preserves React state during file changes
- CSS changes apply instantly

**Developer Experience:**
Edit code → See changes immediately (no manual refresh needed)

### TypeScript Integration

**Strict Mode Enabled:**
```json
{
  "compilerOptions": {
    "strict": true,
    "noUncheckedIndexedAccess": true,
    "noImplicitReturns": true
  }
}
```

**Benefits:**
- Catch errors at compile time
- Better IDE IntelliSense
- Self-documenting code (types serve as inline docs)

**Trade-off:**
- Slower initial development (need to type everything)
- Pays off long-term (fewer runtime bugs)

---

## Challenges Encountered

### Challenge: Next.js 16 Breaking Changes

**Problem:**
Next.js 16 was recently released (Dec 2024) with breaking changes from Next.js 15.

**Breaking Changes:**
1. `metadata` API changes
2. Font loading API updates
3. Turbopack becomes default (replaced Webpack)

**Solution:**
- Read Next.js 16 migration guide carefully
- Updated all deprecated APIs
- Tested build locally before committing
- Documented patterns for consistency

---

### Challenge: Tailwind CSS Purging

**Problem:**
Tailwind CSS purges unused classes in production, causing classes added dynamically (via JavaScript) to disappear.

**Solution:**
- Use `safelist` in `tailwind.config.ts` for dynamic classes
- Prefer static class names (e.g., `className="text-green-500"` over `className={\`text-\${color}-500\`}`)
- Document purge gotchas for future developers

---

## Design Patterns Established

### 1. Component Co-location

**Pattern:**
Keep components close to where they're used.

```
app/portfolio/
├── page.tsx                  # Portfolio page
├── components/
│   ├── BalanceCard.tsx       # Only used in portfolio
│   └── PositionList.tsx      # Only used in portfolio
```

**Benefits:**
- Easier to find components
- Clearer ownership (portfolio-specific vs. shared)
- Reduces cognitive load

### 2. Shared Components in `/components/`

**Pattern:**
Global components (used across multiple pages) live in `/src/components/`.

```
src/components/
├── layout/
│   ├── AppShell.tsx          # Used everywhere
│   ├── Sidebar.tsx           # Used everywhere
│   └── StatusBar.tsx         # Used everywhere
└── ui/
    ├── Button.tsx            # Reusable button
    └── Card.tsx              # Reusable card
```

---

## Lessons for Future Phases

### 1. Terminal Aesthetic Works Well

User feedback (internal testing) confirmed terminal design resonates with target audience (miners, developers).

**Continue:** Maintain terminal aesthetic throughout app.

### 2. AppShell Pattern is Solid

Having persistent sidebar + status bar improves UX (no layout shift on navigation).

**Continue:** All future pages use AppShell wrapper.

### 3. Empty States Need More Guidance

Initial empty states were too minimal ("This section is under construction").

**Improve:** Add prerequisites, helpful links, and clear next steps.

---

## References

- **Next.js 16 Docs:** https://nextjs.org/docs
- **Tailwind CSS:** https://tailwindcss.com/docs
- **JetBrains Mono Font:** https://www.jetbrains.com/lp/mono/
- **Commit Range:** `fc63421` → `d6ec33a`
