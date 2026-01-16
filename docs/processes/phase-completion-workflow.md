# Phase Completion Workflow

Step-by-step guide for documenting completed development phases.

---

## When to Use This Workflow

**Trigger:** A development phase or sub-phase is complete and code is merged to main branch.

**Applies To:**
- Major phases (Phase 0, Phase 1, Phase 2, etc.)
- Sub-phases (Phase 1.1, 1.2, 1.3, etc.)
- Feature milestones (when explicitly requested)

**Does Not Apply To:**
- Individual commits (too granular)
- Work-in-progress (not yet merged)
- Bug fixes (unless they represent milestone)

---

## Workflow Steps

### Step 1: Gather Commit History

**Action:** Extract commit SHAs and timestamps from git history.

**Commands:**
```bash
# Get commit history with timestamps for a phase
git log --oneline --date=format:'%Y-%m-%d %H:%M:%S' \
  --pretty=format:'%h | %ad | %s' \
  <first-commit>^..<last-commit>

# Example for Phase 1.3
git log --oneline --date=format:'%Y-%m-%d %H:%M:%S' \
  --pretty=format:'%h | %ad | %s' \
  0409df5^..5f4d469
```

**Output:**
```
5f4d469 | 2026-01-15 19:09:37 | docs: Update Phase 1 completion report
3631b39 | 2026-01-15 18:46:32 | portfolio: Remove redundant arbitrage badge
c387f1c | 2026-01-15 18:43:14 | portfolio: Terminal-style arbitrage alert
...
```

**Capture:**
- Commit SHA (short hash)
- Timestamp (YYYY-MM-DD HH:MM:SS)
- Commit message

---

### Step 2: Calculate Development Time

**Action:** Estimate active development time from commit timestamps.

**Rules:**
1. **Active Development:**
   - Time between commits < 3 hours = active development
   - Commits < 30 min apart = focused work session
   - Commits 30min - 3 hours apart = normal pace

2. **Excluded Time (Non-Development):**
   - Gaps > 8 hours (overnight sleep)
   - Gaps during meal times (11:30-13:00, 17:30-19:00)
   - Multi-day gaps (weekends, breaks)

3. **Estimation:**
   - Sum inter-commit durations (with exclusions)
   - Round to nearest hour
   - Conservative estimates (when uncertain, round down)

**Example:**
```
Commit A: 10:00 → Commit B: 10:30 = 30min active
Commit B: 10:30 → Commit C: 12:15 = 1h 45min active
Commit C: 12:15 → Commit D: 13:30 = excluded (lunch)
Commit D: 13:30 → Commit E: 15:00 = 1h 30min active
Commit E: 15:00 → Commit F: 02:00 (next day) = excluded (overnight)
---
Total: 3h 45min ≈ 4 hours
```

---

### Step 3: Write Completion Report

**Action:** Create phase completion report in `/docs/completion-reports/phase-X/`.

**Template Structure:**
```markdown
# Phase X.Y: Descriptor

**Date:** YYYY-MM-DD
**Commit Range:** `<first-sha>` → `<last-sha>`
**Development Time:** ~X hours

---

## Overview
[2-3 paragraph summary]

## Objectives
[What was planned]

## Commits
[Chronological list with SHAs, timestamps, changes]

## Achievements
[Checklist of features delivered]

## Key Design Decisions
[Major decisions with context, decision, rationale, alternatives]

## Technical Details
[Implementation specifics, code patterns, formulas]

## Timeline
[Table with commits, times, durations, activities]

## Outcomes
[Impact on product capabilities]

## Challenges & Solutions
[Problems encountered and resolutions]

## Next Phase
[Brief overview of what comes next]
```

**File Naming:**
- Format: `phase-X.Y_short-descriptor.md`
- Example: `phase-1.2_derived-pricing.md`

**Location:**
- `/docs/completion-reports/phase-0/` for Phase 0 sub-phases
- `/docs/completion-reports/phase-1/` for Phase 1 sub-phases
- etc.

---

### Step 4: Write Context Log

**Action:** Create context log in `/docs/context-logs/phase-X/`.

**Focus:** Decisions, learnings, trade-offs (not feature lists).

**Template Structure:**
```markdown
# Phase X.Y Context: Descriptor

**Date:** YYYY-MM-DD
**Agent:** [Agent name/type]
**Commits:** `<first-sha>` → `<last-sha>`

---

## Key Architectural Decisions

### Decision: [Name]

**Context:** [Problem being solved]

**Decision:** [What was decided]

**Rationale:** [Why this approach]

**Alternatives Considered:** [Other options and why rejected]

**Trade-offs:** [What was sacrificed]

---

## Key Technical Learnings

### Learning: [Insight]

**Why:** [Explanation]

**Pattern:** [Code example if applicable]

**Impact:** [Effect on project]

---

## Open Questions & Resolutions

### Question: [Question text]

**Context:** [Why it mattered]

**Resolution:** [How it was resolved or deferred]

---

## Summary

[1-2 paragraph summary of phase context]

## References

[Links to related docs, commits, resources]
```

**File Naming:**
- Format: `phase-X.Y_context.md`
- Or combined: `phase-X_combined-context.md` (for efficiency)

**Location:**
- `/docs/context-logs/phase-0/` for Phase 0
- `/docs/context-logs/phase-1/` for Phase 1
- etc.

---

### Step 5: Update README Files

**Action:** Update README files to reference new phase.

**Files to Update:**

**1. `/docs/completion-reports/README.md`**
```markdown
## Phase Overview

### Phase X: Name (Date Range)

**Total Time:** ~X hours

[2-3 sentence description]

**Sub-Phases:**
- **X.1: Name** - Description
- **X.2: Name** - Description

**Key Outcomes:**
- Outcome 1
- Outcome 2
```

**2. `/docs/context-logs/README.md`** (if needed)
Add reference to new context log in structure section.

---

### Step 6: Archive Old Documentation (If Applicable)

**Action:** If replacing existing monolithic documentation, archive it.

**Process:**
```bash
# Create archive directory
mkdir -p docs/handoff/archive

# Move old files
mv docs/handoff/032-phase1-completion-report.md \
   docs/handoff/archive/032-phase1-completion-report_archived-2026-01-16.md

# Add note in archived file
```

**Archive Note (prepend to archived file):**
```markdown
# ARCHIVED DOCUMENT

**Archived Date:** 2026-01-16
**Reason:** Replaced by phase-specific completion reports
**New Location:** `/docs/completion-reports/phase-1/`

This document has been superseded by:
- [Phase 1.0: Workspace Gating](../completion-reports/phase-1/phase-1.0_workspace-gating.md)
- [Phase 1.1: Core Portfolio](../completion-reports/phase-1/phase-1.1_core-portfolio.md)
- [Phase 1.2: Derived Pricing](../completion-reports/phase-1/phase-1.2_derived-pricing.md)
- [Phase 1.3: Advanced DeFi](../completion-reports/phase-1/phase-1.3_advanced-defi.md)

---

[Original content below]
```

---

### Step 7: Commit Documentation

**Action:** Commit completion report and context log to repository.

**Commit Message Format:**
```
docs: Complete Phase X.Y documentation

- Add completion report (phase-X.Y_descriptor.md)
- Add context log (phase-X.Y_context.md)
- Update documentation READMEs
- Archive old documentation (if applicable)

Phase X.Y: [Brief description]
Development time: ~X hours
Commit range: <first-sha> → <last-sha>
```

**Example:**
```bash
git add docs/completion-reports/phase-1/phase-1.3_advanced-defi.md
git add docs/context-logs/phase-1/phase-1_combined-context.md
git add docs/completion-reports/README.md
git commit -m "docs: Complete Phase 1.3 documentation

- Add completion report (phase-1.3_advanced-defi.md)
- Add context log (phase-1_combined-context.md)
- Update completion reports README

Phase 1.3: Multi-fiat, V3 positions, arbitrage detection, V3 APY
Development time: ~6 hours
Commit range: 0409df5 → 5f4d469"
```

---

## Quality Checklist

Before finalizing documentation, verify:

### Completion Report
- [ ] Commit SHAs and timestamps accurate
- [ ] Development time calculated (excludes sleep/life)
- [ ] All commits documented with changes
- [ ] Key decisions explained with rationale
- [ ] Technical details include code examples
- [ ] Challenges and solutions documented
- [ ] File references use correct paths
- [ ] Links to related docs work

### Context Log
- [ ] Focuses on "why" not just "what"
- [ ] Decisions include alternatives considered
- [ ] Learnings extracted from implementation
- [ ] Open questions documented (resolved or deferred)
- [ ] Agent transitions explained (if applicable)
- [ ] Links to completion report for details
- [ ] References to relevant code/commits

### READMEs
- [ ] New phase added to overview
- [ ] Structure section updated
- [ ] Links to new files work

---

## Time Investment

**Estimated Time:**
- Step 1 (Git history): 5-10 minutes
- Step 2 (Calculate time): 10-15 minutes
- Step 3 (Completion report): 60-90 minutes
- Step 4 (Context log): 30-45 minutes
- Step 5 (Update READMEs): 10-15 minutes
- Step 6 (Archive old docs): 5-10 minutes (if applicable)
- Step 7 (Commit): 5 minutes

**Total:** ~2-3 hours per phase

**ROI:**
- Documentation lasts for lifetime of project
- Enables new developers/agents to onboard quickly
- Preserves architectural reasoning
- Prevents "why did we do this?" questions

---

## Tips for Efficiency

### 1. Write Documentation Concurrently

**Don't Wait:** Start completion report outline at beginning of phase, fill in as you go.

**Benefits:**
- Easier to remember decisions
- Captures challenges in real-time
- Spreads documentation time across phase

---

### 2. Use AI Assistants for Documentation

**Claude Code Can:**
- Extract git commit history
- Calculate development time
- Generate initial completion report outline
- Write first draft of context log

**Human Adds:**
- Decision rationale (why not just what)
- Lessons learned
- Trade-offs evaluated
- Editorial polish

---

### 3. Batch Similar Phases

**When Possible:** Document multiple sub-phases together if they're closely related.

**Example:** Phase 1.1 + 1.2 + 1.3 share context log (architectural patterns apply to all three).

---

### 4. Link Liberally

**Don't Repeat:** If detailed explanation exists elsewhere, link to it.

**Example:**
```markdown
## Three-Layer Architecture

See [architecture patterns](../architecture/patterns.md#three-layer-data-pattern)
for detailed explanation with examples.

**Applied In This Phase:**
- Native balance: adapter + hook + UI
- ERC20 tokens: adapter + hook + UI
- LP positions: adapter + hook + UI
```

---

## Common Pitfalls

### 1. Forgetting to Document Non-Technical Decisions

**Example:** Why scope expanded from quantity-only to USD valuations.

**Fix:** Include scope changes, user feedback, pivot points.

---

### 2. Over-Documenting Implementation Details

**Bad:** Step-by-step code walkthrough

**Good:** High-level approach + link to code + key insights

---

### 3. Missing "What Didn't Work"

**Include:** Failed approaches, why they failed, lessons learned.

**Benefit:** Prevents future phases from repeating mistakes.

---

### 4. Inaccurate Time Estimates

**Common Error:** Including overnight gaps in "development time"

**Fix:** Use Step 2 rules to exclude non-development time.

---

## Agent Instructions

When AI agent is documenting a phase:

**Prompt Template:**
```
Complete documentation for Phase X.Y.

1. Extract commit history from <first-sha> to <last-sha>
2. Calculate development time (exclude overnight gaps and meal times)
3. Write completion report following template in /docs/processes/phase-completion-workflow.md
4. Write context log focusing on decisions and learnings
5. Update /docs/completion-reports/README.md
6. Update /docs/context-logs/README.md (if needed)
7. Commit with message: "docs: Complete Phase X.Y documentation"

Focus on:
- Why decisions were made (not just what)
- Trade-offs evaluated
- Challenges encountered
- Lessons learned
- Architectural patterns established

See existing reports in /docs/completion-reports/phase-1/ for examples.
```

---

## References

- **Completion Report Examples:** `/docs/completion-reports/phase-1/`
- **Context Log Examples:** `/docs/context-logs/phase-1/`
- **README Examples:** `/docs/completion-reports/README.md`
- **Agent Handoff Checklist:** `/docs/processes/agent-handoff-checklist.md`
