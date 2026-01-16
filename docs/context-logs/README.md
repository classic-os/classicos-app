# Context Logs

Long-arc context for AI coding assistants (Claude Code, GitHub Copilot) to understand architectural decisions, key discussions, and project evolution.

---

## Purpose

Context logs provide conversational, decision-focused context for AI assistants. Unlike completion reports (which document what was built), context logs explain **why decisions were made** and **what was learned**.

**Target Audience:** AI coding assistants (Claude Code, GitHub Copilot, future agents)

**Format:** Conversational, less formal than completion reports, focused on architectural reasoning

---

## Structure

```
context-logs/
├── phase-0/
│   ├── phase-0.1_context.md    # Monorepo foundation context
│   ├── phase-0.2_context.md    # App shell context
│   └── phase-0.3_context.md    # Web3 runtime context
├── phase-1/
│   └── phase-1_combined-context.md  # Phase 1 combined context
└── README.md                   # This file
```

---

## What Context Logs Contain

### 1. Architectural Decisions

**Focus:** Why decisions were made, not just what was decided.

**Include:**
- Decision context (problem being solved)
- Alternatives considered and rejected
- Trade-offs evaluated
- Rationale for chosen approach

**Example:**
```markdown
### Decision: Wagmi 3 + Viem 2 (Not Ethers.js)

**Context:** Need Web3 library for EVM interactions.

**Decision:** Use Wagmi 3 (React hooks) + Viem 2 (low-level).

**Rationale:**
- Type safety (Viem has best-in-class TypeScript)
- Performance (smaller bundle than Ethers.js)
- Modern API (cleaner, more intuitive)

**Alternatives Considered:**
- Ethers.js: Rejected (larger bundle, weaker TypeScript)
- Web3.js: Rejected (outdated, poor types)

**Trade-offs:**
- Smaller ecosystem than Ethers.js
- Learning curve (different API)
```

---

### 2. Key Technical Learnings

**Focus:** Insights gained during implementation.

**Include:**
- Patterns that worked well
- Patterns that didn't work
- Libraries/tools that were helpful
- Performance optimizations
- Bug fixes with lessons

**Example:**
```markdown
### Learning: React Query is Essential for DeFi

**Why:**
- Automatic caching (reduces RPC calls)
- Background refetching (data stays fresh)
- Loading/error states (built-in)

**Pattern:**
Every blockchain query wrapped in React Query hook.

**Impact:**
Reduced RPC calls by ~70%, improved UX with loading states.
```

---

### 3. Open Questions & Resolutions

**Focus:** Questions raised during phase and how they were resolved (or deferred).

**Include:**
- Question asked
- Context (why it mattered)
- Resolution (if resolved)
- Status (resolved, deferred, ongoing)

**Example:**
```markdown
### Question: Which stablecoin integration?

**Context:** Need stablecoin for USD trading pairs.

**Options:**
1. Brale USC (native ETC stablecoin)
2. Bridge USDC/USDT from Ethereum

**Resolution (Phase 1.2):**
Integrate Brale USC as primary, treat USDC/USDT as secondary.

**Rationale:** Native USC avoids bridge risk, better for ETC ecosystem.
```

---

### 4. Agent Workflow Evolution

**Focus:** How different AI agents were used and why.

**Include:**
- Which agents used (ChatGPT, Copilot, Claude Code)
- When transitions happened
- Why agent was chosen for specific phase
- Limitations encountered
- Lessons about agent usage

**Example:**
```markdown
### Transition: GitHub Copilot → Claude Code

**When:** January 11, 2026 (Phase 1.0 → 1.1)

**Why:**
- Copilot: Good for in-editor completion, limited autonomy
- Claude Code: Autonomous multi-file refactoring, architecture-level planning

**Impact:**
Accelerated Phase 1.1 implementation (3-layer pattern applied across 20+ files).
```

---

### 5. Scope Changes & Why

**Focus:** When scope changed from original plan and rationale.

**Include:**
- Original plan
- Actual implementation
- Why scope changed
- Impact on timeline

**Example:**
```markdown
### Scope Expansion: USD Valuations Added

**Original Plan:** Quantity-only portfolio tracking.

**Actual:** Full USD valuations with CoinGecko API.

**Why Changed:**
User testing revealed quantity-only not useful. Users need USD context for decisions.

**Impact:**
- Added ~4 hours development time
- Required CoinGecko integration (CORS workaround)
- Enabled derived pricing breakthrough (Phase 1.2)
```

---

## Difference from Completion Reports

| Aspect | Completion Reports | Context Logs |
|--------|-------------------|--------------|
| **Purpose** | Document what was built | Explain why decisions were made |
| **Audience** | Developers, PMs, stakeholders | AI coding assistants |
| **Format** | Structured, formal | Conversational, informal |
| **Focus** | Commits, features, timelines | Decisions, learnings, trade-offs |
| **Length** | Comprehensive (3000+ words) | Concise (1500-2000 words) |
| **Tone** | Technical documentation | Architectural reasoning |

---

## How AI Assistants Use Context Logs

### Claude Code

**Usage:**
- Read context logs when resuming work on existing phase
- Understand architectural patterns before implementing new features
- Learn from past decisions to maintain consistency

**Example Prompt:**
"Before implementing Phase 2 Deploy module, read `/docs/context-logs/phase-1/` to understand established patterns (three-layer architecture, capability gating, etc.)."

---

### GitHub Copilot

**Usage:**
- Less autonomous than Claude Code (doesn't read files proactively)
- Can be directed to context logs in instructions

**Example Instruction (in .github/copilot-instructions.md):**
"When implementing new features, follow patterns from `/docs/context-logs/`. Key patterns: three-layer architecture (Adapter → Hook → UI), capability-based feature gating, structural types (not vendor-specific types)."

---

## Best Practices for Writing Context Logs

### 1. Write for Future Agents

**Assume:**
- Agent has no prior context
- Agent understands code but not project history
- Agent needs to make similar decisions in future phases

**Include:**
- Enough context to understand decision
- Clear rationale (not just "because it works")
- References to relevant code/docs

---

### 2. Focus on "Why" Not "What"

**Bad:**
```markdown
## V3 Math Implementation

Implemented Q64.96 fixed-point arithmetic for V3 calculations.
Files: v3-math.ts
```

**Good:**
```markdown
## Decision: Q64.96 Fixed-Point Arithmetic

**Problem:** JavaScript Number type has insufficient precision (53 bits) for V3 tick math.

**Decision:** Use BigInt for intermediate calculations, convert to Number at final step.

**Why:** Prevents precision loss, matches Uniswap V3 SDK approach.

**Alternative:** Use Number throughout
- Rejected: Causes incorrect position values (tested, failed)
```

---

### 3. Document What Didn't Work

**Include:**
- Failed approaches
- Why they failed
- What was learned

**Example:**
```markdown
## Failed Approach: LP Position Discovery via Event Logs

**Attempt:** Scan Transfer events to find LP tokens sent to user.

**Problem:**
- Too slow (blocks 0 to current = millions of events)
- RPC providers rate-limit historical queries
- Missed positions if user bought LP tokens (not just minted)

**Resolution:** Switch to known-pool registry approach.

**Lesson:** Event scanning requires subgraph or dedicated indexer.
```

---

### 4. Link to Related Documentation

**Always include:**
- Commit SHAs for code references
- Links to completion reports for full details
- Links to architecture docs for deep dives

**Example:**
```markdown
## Three-Layer Architecture Pattern

See [completion report](../completion-reports/phase-1/phase-1.1_core-portfolio.md#three-layer-architecture-pattern) for full explanation.

See [architecture patterns](../architecture/patterns.md#three-layer-data-pattern) for deep dive with examples.

Commits: `b86ea06` (initial), `93d1781` (refined)
```

---

## Maintenance

### Adding New Context Logs

When completing a new phase:

1. Create context log in appropriate phase directory
2. Follow naming convention: `phase-X.Y_context.md` or `phase-X_combined-context.md`
3. Focus on decisions, learnings, and trade-offs (not feature lists)
4. Link to relevant completion reports for details
5. Update this README if new patterns emerge

---

### Updating Existing Context Logs

Context logs are **append-only after finalization**.

If new insights emerge:
1. Add "Update" section at end with date
2. Reference where insight came from
3. Link to follow-up phase that revealed insight

**Example:**
```markdown
## Update (January 20, 2026)

**Insight:** Three-layer pattern worked well for read operations but needs modification for write operations (transactions).

**Discovered During:** Phase 2.1 (transaction signing implementation)

**Modification:** Added "Executor" layer between Hook and UI for transaction signing.

See [Phase 2.1 context](../phase-2/phase-2.1_context.md) for details.
```

---

## Context Log vs. Other Documentation

### vs. Completion Reports

**Context Logs:** Decisions and learnings
**Completion Reports:** Features and commits

**Use Context Logs When:**
- Want to understand why decision was made
- Planning similar feature in future phase
- Evaluating trade-offs for new approach

**Use Completion Reports When:**
- Need exact commit history
- Want feature-by-feature breakdown
- Tracking development time

---

### vs. Architecture Documentation

**Context Logs:** Phase-specific architectural decisions
**Architecture Docs:** Project-wide patterns and principles

**Use Context Logs When:**
- Understanding evolution of architectural patterns
- Learning why specific technology chosen
- Seeing how patterns were applied in practice

**Use Architecture Docs When:**
- Learning project-wide patterns (three-layer, capability gating)
- Understanding deep technical details (Q64.96 math, etc.)
- Seeking reference implementation examples

---

### vs. ADRs (Architecture Decision Records)

**Context Logs:** Conversational, multiple decisions per file
**ADRs:** One decision per file, formal template

**Classic OS uses Context Logs (not ADRs) because:**
- More flexible (can group related decisions)
- Conversational tone (better for AI assistants)
- Phase-scoped (easier to find relevant decisions)

**If we used ADRs:**
Would need 20+ separate files for Phase 1 alone. Context logs group related decisions naturally.

---

## Summary

Context logs provide decision-focused, conversational context for AI coding assistants. They explain **why** decisions were made (not just what was built), enabling future agents to understand project evolution and make consistent decisions in new phases.

**Key Benefits:**
- **Agent Continuity:** New agents can pick up where previous agents left off
- **Architectural Consistency:** Patterns and principles preserved across phases
- **Learning Preservation:** Insights and lessons not lost when agents change
- **Decision Rationale:** Future phases can reference past reasoning

For questions about context log format or content, see `/docs/processes/phase-completion-workflow.md`.
