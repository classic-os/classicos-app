# Agent Handoff Checklist

Checklist for starting a new Claude Code chat before beginning a new phase or sub-phase.

---

## Why Start New Chats?

**Claude Code Recommendation:** Start fresh chats at milestone boundaries instead of one continuous long chat.

**Benefits:**
1. **Faster Performance:** Shorter context = faster responses
2. **Cleaner Context:** No accumulated cruft from previous phases
3. **Better Focus:** Agent focuses on current phase (not distracted by old context)
4. **Natural Boundaries:** Phases are natural stopping points

**When to Start New Chat:**
- Before major phases (Phase 2, Phase 3, etc.)
- Before complex sub-phases (Phase 1.1, 1.2, 1.3, etc.)
- After completing documentation for previous phase
- When current chat reaches 100+ messages or 150K+ tokens

---

## Pre-Handoff: Completing Current Phase

Before starting new chat, complete current phase documentation:

### 1. Finalize Code

- [ ] All features for current phase merged to main branch
- [ ] Build passes (`npm run build`)
- [ ] Linter passes (`npm run lint`)
- [ ] Type check passes (`npm run typecheck`)
- [ ] Smoke testing complete (manual or automated)

### 2. Document Current Phase

- [ ] Completion report written (see `/docs/processes/phase-completion-workflow.md`)
- [ ] Context log written
- [ ] READMEs updated
- [ ] Documentation committed to git

### 3. Clean Working Directory

- [ ] All changes committed
- [ ] Working directory clean (`git status` shows nothing)
- [ ] Main branch up-to-date
- [ ] No uncommitted experiments or WIP code

---

## Handoff: Starting New Chat

### 1. Create New Claude Code Chat

**Action:** Start fresh chat in Claude Code (VS Code extension or CLI).

**Naming:** If using Claude Code with chat history, name the chat:
- Format: `Phase X.Y: [Short Description]`
- Example: `Phase 2.1: Deploy Module`

---

### 2. Initial Context Message

**First message in new chat should provide:**

**Template:**
```
Starting work on Phase X.Y: [Name]

**Previous Phase Context:**
- Phase [X-1].Y completed: [Brief description]
- See completion report: /docs/completion-reports/phase-[X-1]/
- See context log: /docs/context-logs/phase-[X-1]/

**Current Phase Objectives:**
[List 3-5 main objectives]

**Key Patterns to Follow:**
- Three-layer architecture (Adapter → Hook → UI)
- Capability-based feature gating
- Structural types (avoid vendor lock-in)
- Honest empty states (no "coming soon" speculation)
- [Any phase-specific patterns]

**Protected Files:**
[List any files that shouldn't be modified without explicit approval]

**Validation Required:**
- npm run lint (must pass)
- npm run typecheck (must pass)
- npm run build (must pass)

Please confirm understanding of context and patterns before we begin implementation.
```

**Example (Phase 2.1):**
```
Starting work on Phase 2.1: Deploy Module (Liquidity Provision)

**Previous Phase Context:**
- Phase 1.3 completed: Multi-fiat, V3 positions, arbitrage detection
- See completion report: /docs/completion-reports/phase-1/phase-1.3_advanced-defi.md
- See context log: /docs/context-logs/phase-1/phase-1_combined-context.md

**Current Phase Objectives:**
1. Build liquidity provision UI for ETCswap V2/V3
2. Implement transaction signing with wallet connectors
3. Add transaction status tracking (pending → confirmed → settled)
4. Create gas estimation with low/medium/high presets
5. Build transaction simulation (prevent reverts)

**Key Patterns to Follow:**
- Three-layer architecture (Adapter → Hook → UI)
- Add "Executor" layer for transaction signing (new pattern)
- Capability-based feature gating (hide V3 on networks without it)
- Read-only by default (explicit opt-in for transactions)
- Structural types (avoid vendor lock-in)

**Protected Files:**
- src/components/layout/AppShell.tsx
- src/components/layout/Sidebar.tsx
- src/lib/capabilities/registry.ts
- src/lib/state/workspace.ts

**Validation Required:**
- npm run lint (must pass)
- npm run typecheck (must pass)
- npm run build (must pass)

Please confirm understanding of context and patterns before we begin implementation.
```

---

### 3. Agent Confirms Understanding

**Agent Should:**
- Acknowledge phase objectives
- Confirm understanding of patterns
- Ask clarifying questions if needed
- Read referenced documentation (completion reports, context logs)

**Agent Should NOT:**
- Start coding immediately
- Skip reading context
- Ignore protected files
- Deviate from established patterns without discussion

---

## During Phase: Maintaining Context

### 1. Reference Documentation Frequently

**When to Read:**
- Before implementing new feature
- When encountering architectural decision
- When unsure about pattern to follow
- When considering deviation from established approach

**What to Read:**
- `/docs/context-logs/` for architectural decisions
- `/docs/completion-reports/` for detailed implementation examples
- `/docs/architecture/patterns.md` for deep dives on patterns

---

### 2. Maintain Checklist (Use TodoWrite)

**Agent Should:**
- Use TodoWrite tool to track phase tasks
- Mark tasks as in_progress when starting
- Mark tasks as completed when done
- Add new tasks if scope expands
- Keep only ONE task as in_progress at a time

**Example:**
```typescript
TodoWrite({
  todos: [
    { content: "Build liquidity provision UI", status: "in_progress", activeForm: "Building liquidity provision UI" },
    { content: "Implement transaction signing", status: "pending", activeForm: "Implementing transaction signing" },
    { content: "Add transaction status tracking", status: "pending", activeForm: "Adding transaction status tracking" },
  ]
})
```

---

### 3. Communicate Major Decisions

**Agent Should:**
- Explain architectural decisions before implementing
- Present alternatives when multiple approaches exist
- Ask for user approval on scope changes
- Document trade-offs for review

**Example:**
```
**Decision Point: Transaction Queue System**

I'm considering two approaches for transaction handling:

**Option A: Single Transaction at a Time**
- Simpler implementation
- Prevents concurrent transaction conflicts
- Limited UX (user must wait for each transaction)

**Option B: Transaction Queue**
- Complex implementation (queue management, error handling)
- Better UX (batch multiple transactions)
- Risk of race conditions if not implemented carefully

**Recommendation:** Start with Option A (simpler), add Option B in Phase 2.2 if needed.

Do you agree with this approach?
```

---

## Post-Phase: Preparing for Next Handoff

### 1. Complete Documentation

- [ ] Write completion report (see phase-completion-workflow.md)
- [ ] Write context log with key decisions
- [ ] Update READMEs
- [ ] Commit documentation

### 2. Create Summary for Next Agent

**Action:** Write 1-page summary for next agent at end of context log.

**Include:**
- What was accomplished
- Key patterns established
- Challenges encountered
- Recommended approach for next phase
- Files to read for context

**Example:**
```markdown
## Summary for Next Agent

**Phase 1.3 Accomplished:**
- Multi-fiat currency support (7 currencies)
- V3 position tracking with Q64.96 math
- Arbitrage detection (DEX vs CEX)
- V3 APY calculations

**Key Patterns Established:**
- Q64.96 fixed-point arithmetic for V3 math
- Arbitrage detection with 1% threshold
- Terminal-style alert UI (emerald green background)
- Currency preference in workspace state

**Challenges to Note:**
- V3 tick math is complex (use existing v3-math.ts utilities)
- Exchange rate API has 1500 calls/month limit (cache aggressively)
- Arbitrage detection needs decimal adjustments for V3

**Recommended Approach for Phase 2:**
Add "Executor" layer to three-layer pattern:
- Adapter (RPC calls)
- Hook (React Query)
- Executor (transaction signing) ← NEW
- UI (component)

**Key Files to Read:**
- /docs/context-logs/phase-1/phase-1_combined-context.md
- /src/lib/portfolio/v3-math.ts (Q64.96 utilities)
- /src/lib/state/workspace.ts (state management)
```

---

## Common Pitfalls

### 1. Starting Without Reading Context

**Problem:** Agent starts coding without reading previous phase documentation.

**Result:** Inconsistent patterns, missed architectural decisions, duplicated work.

**Fix:** Require agent to confirm reading context logs before beginning.

---

### 2. Deviating from Patterns Without Discussion

**Problem:** Agent changes established patterns without explaining why.

**Result:** Codebase inconsistency, confusion for future developers/agents.

**Fix:** Require architectural decisions to be discussed before implementation.

---

### 3. Not Using TodoWrite

**Problem:** Agent doesn't track tasks, loses track of progress.

**Result:** Incomplete phases, missed requirements, poor visibility.

**Fix:** Enforce TodoWrite usage at phase start and throughout.

---

### 4. Skipping Documentation

**Problem:** Agent completes phase but doesn't write completion report/context log.

**Result:** Knowledge loss, next agent has no context, patterns not documented.

**Fix:** Documentation is part of phase completion (not optional).

---

## Agent Instructions for Handoff

**Prompt for Agent (at phase start):**
```
You are starting a new phase of Classic OS development. Before beginning implementation:

1. Read the initial context message carefully
2. Review previous phase context log: [path]
3. Review previous phase completion report: [path]
4. Confirm understanding of:
   - Phase objectives
   - Architectural patterns (three-layer, capability gating, etc.)
   - Protected files
   - Validation requirements
5. Use TodoWrite to create task checklist
6. Ask clarifying questions if needed

Only after confirming understanding should you begin implementation.

Remember:
- Follow established patterns (don't invent new approaches without discussion)
- Use TodoWrite to track progress
- Communicate major decisions before implementing
- Document as you go (don't wait until end)

Ready? Please confirm you've read the context and understand the phase objectives.
```

---

## Validation

Before proceeding to next phase, verify:

### Technical
- [ ] All code merged to main
- [ ] Build passes
- [ ] Lint passes
- [ ] Typecheck passes

### Documentation
- [ ] Completion report written
- [ ] Context log written
- [ ] READMEs updated
- [ ] Summary for next agent written

### Knowledge Transfer
- [ ] Key decisions documented
- [ ] Patterns explained
- [ ] Challenges noted
- [ ] Recommendations provided

---

## Time Investment

**Per Phase Handoff:**
- Initial context message: 5-10 minutes
- Agent reads context: 15-20 minutes
- Clarifying questions: 5-10 minutes
- Post-phase documentation: 2-3 hours
- Summary for next agent: 15-20 minutes

**Total:** ~3 hours per phase

**ROI:**
- Clean context for each phase
- Faster agent onboarding
- Consistent pattern application
- Knowledge preservation

---

## References

- **Phase Completion Workflow:** `/docs/processes/phase-completion-workflow.md`
- **Context Log Examples:** `/docs/context-logs/`
- **Completion Report Examples:** `/docs/completion-reports/`
- **Architecture Patterns:** `/docs/architecture/patterns.md`
