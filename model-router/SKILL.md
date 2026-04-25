---
name: model-router
description: Routes any task to the cheapest Claude model capable of handling it. Haiku for reads/simple Q&A, Sonnet for standard dev work, Opus for complex architecture. Saves tokens automatically.
argument-hint: <your task description>
---

# Model Router — Token-Optimized Dispatch

Route `$ARGUMENTS` to the cheapest model that can do the job. Never burn Opus tokens on a grep.

## Decision Matrix

### HAIKU — Use when ALL conditions are met
- Task is **read-only** (no file edits, no git, no installs)
- Scope is **one file** or a single factual question
- Expected output is **short** (< 200 words or < 30 lines of code)
- No multi-step reasoning required

**Signal words:** "what does", "where is", "find", "list", "explain", "show me", "read", "search", "grep", "which file", "how many"

**Examples:**
- "What does the `buildDemoData` function return?"
- "Find all files that import framer-motion"
- "Explain what this regex does: `/\S+@\S+\.\S+/`"
- "List all components in src/artisan/"

---

### SONNET — Default for all standard work
- Writing or modifying code (1–8 files)
- Bug fixes, feature implementation, refactoring
- Writing tests, updating configs
- Code review, PR descriptions
- Tasks requiring judgment but not deep architecture

**Signal words:** "fix", "add", "implement", "update", "refactor", "create", "write", "change", "improve", "debug"

**Examples:**
- "Fix the form validation in Contact.jsx"
- "Add a dark mode toggle to the nav"
- "Refactor Services to use a shared hook"
- "Write unit tests for buildDemoData"

---

### OPUS — Reserve for high-complexity only
Use ONLY when at least one is true:
- **10+ files** involved or full system redesign
- Deep **architecture** decision with long-term tradeoffs
- Task is ambiguous and needs extensive reasoning
- Sonnet has already **failed or produced poor results**
- Requires synthesizing across many unknowns simultaneously

**Signal words:** "architect", "design system", "strategy", "migrate", "best approach for", "trade-offs", "large-scale", "across the entire"

**Examples:**
- "Design the auth system for the new multi-tenant version"
- "Plan the migration from Vite to Next.js"
- "What's the best strategy to scale this to 50 templates?"

---

## Execution Protocol

### Step 1 — Classify
Read `$ARGUMENTS`. Apply the matrix. When in doubt → **Sonnet**.

### Step 2 — Announce (one line)
```
→ [HAIKU | SONNET | OPUS] — reason in 5 words max
```
Example: `→ HAIKU — read-only single file question`

### Step 3 — Dispatch via Agent
Launch Agent tool with:
- `model: "haiku"` | `"sonnet"` | `"opus"`
- `prompt`: the full task description from `$ARGUMENTS`
- Include all context the agent needs (file paths, constraints, project context)

### Step 4 — Return result
Pass the agent's output directly to the user without rewrapping it.

---

## Override Rules

| Situation | Action |
|-----------|--------|
| Uncertain between Haiku and Sonnet | → Sonnet |
| Uncertain between Sonnet and Opus | → Sonnet |
| Agent returns incomplete/wrong answer | Re-run one tier up |
| User says "quick" or "fast" | Prefer Haiku/Sonnet |
| User says "careful", "important", "don't mess up" | Prefer Sonnet/Opus |

---

## Cost Reference (relative)

| Model | Speed | Cost | Best For |
|-------|-------|------|----------|
| Haiku | Fastest | ~1x | Lookups, reads, Q&A |
| Sonnet | Fast | ~5x | Standard dev work |
| Opus | Slower | ~15x | Architecture, hard problems |

**Default: Sonnet. Upgrade only when necessary. Downgrade to Haiku for pure reads.**
