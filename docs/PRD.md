# Stepwise — Product Requirements Document

> **Working name**: Stepwise  
> **Status**: v0.1 — Concept & Research Phase  
> **Date**: 2026-05-18  
> **Author**: Abhigyan + Hermes  

---

## 1. Executive Summary

Stepwise applies the **debugger interface metaphor** to codebase exploration and learning, powered by AI. Just as a debugger lets you pause a running program, inspect state, step through execution, and trace the call stack — Stepwise lets you pause on any piece of code, interrogate it with AI, trace its relationships, and build a mental model of the system.

### The Insight

Every developer knows how to use a debugger. It's a universally understood mental model for "I need to understand what's happening here." No AI coding tool has adopted this metaphor. They're all chat-first. Chat is great for "build me X." Chat is terrible for "help me understand this 50,000-line codebase I've never seen before."

### One-Liner

**A debugger for your codebase, powered by AI — pause, step, and ask "why?" on any piece of code.**

---

## 2. Problem Statement

### Current State

- Developers spend **58% of their time understanding code**, not writing it
- New hires take **3–6 months** to reach full productivity on a codebase
- When exploring unfamiliar code, developers use "Find References" and grep — flat lists with no narrative
- Existing AI coding tools optimize for **generation**, not **comprehension**

### The "Pause and Ask Why" Gap

When a developer opens an unfamiliar file and sees:
```python
def calculate_risk_score(user, transaction, context=None):
    weights = _load_weights(transaction.merchant_category)
    score = sum(w * f for w, f in zip(weights, _extract_features(user, transaction)))
    return _apply_decay(score, context.get('time_decay', 0.95) if context else 0.95)
```

They have questions: *Who calls this? What are the weight values? What's the feature vector? Why does context default to None? What would break if I changed the default?*

Today, answering these takes **5 separate searches, cross-referencing, and mental mapping**. Stepwise answers them in one click.

---

## 3. Core Product Concept

### The Metaphor

| Debugger Concept | Stepwise Equivalent |
|:-----------------|:--------------------|
| **Breakpoint** | Pin any function, class, or line. "Pause" to examine it. |
| **Step Into** | Drill into a function call — see its implementation, its callers, its tests. |
| **Step Over** | Skip what you already understand. AI summarizes the body. |
| **Step Out** | Zoom back up to the caller. "How did I get here?" |
| **Call Stack** | "Code Trail" — the path from entry point to current code, with context at each level. |
| **Variables Panel** | "Context Inspector" — types, values, schema, dependents, and history at cursor position. |
| **Watch Expression** | "Live Query" — define a pattern ("everywhere User.email is modified") and get real-time results. |
| **Conditional Breakpoint** | "Pattern Trigger" — notify when a specific code pattern appears in the codebase. |
| **Time Travel** | "Code Evolution" — step through git history for a function; AI narrates what changed and why. |
| **Console / REPL** | "Ask Anything" panel — natural language queries about the current context. |

### Three Modes

1. **Explore Mode** — Navigate an unfamiliar codebase. Point at anything, ask "what does this do?" Build understanding incrementally.
2. **Design Mode** — Plan a new feature. Step through where it fits, what patterns to follow, what will break. AI validates against codebase patterns.
3. **Review Mode** — Understand a PR in full context. Step through the diff with AI calling out implications, missing tests, and pattern violations.

---

## 4. User Experience

### 4.1 The Interface

```
┌─────────────────────────────────────────────────────────────────┐
│  File: src/services/risk/scoring.py        [Explore] [Design]  │
├───────────────────────────────┬─────────────────────────────────┤
│                               │                                 │
│   Code View                   │   Context Panel                 │
│                               │                                 │
│   12│ def calculate_risk_score │   ┌─────────────────────────┐   │
│   13│     ...                  │   │ 📍 Breakpoints          │   │
│   14│     weights = _load...   │   │  • scoring.py:12        │   │
│   15│     score = sum(...)    │   │  • auth.py:47           │   │
│   16│     return _apply_decay  │   │                         │   │
│   17│                          │   │ 📞 Code Trail           │   │
│                               │   │  api/v2/checkout.py:89  │   │
│   [Pin @ L12] [Step Into ▸]   │   │    └─ risk.py:112       │   │
│   [Step Over ▸] [Step Out ◂]  │   │       └─ scoring.py:12  │   │
│                               │   │                         │   │
│   ┌─ Inline AI ────────────┐  │   │ 🔍 Context Inspector    │   │
│   │ This function computes  │  │   │  Type: float           │   │
│   │ a fraud risk score...   │  │   │  Callers: 3            │   │
│   │                         │  │   │  Modified: 2w ago     │   │
│   │ ▶ What weights are used?│  │   │  Tests: 4 passing      │   │
│   └─────────────────────────┘  │   │                         │   │
│                               │   │ 💬 Ask Anything          │   │
│                               │   │  > what happens if...    │   │
│                               │   └─────────────────────────┘   │
└───────────────────────────────┴─────────────────────────────────┘
```

### 4.2 Key Interactions

#### Breakpoint / Pin
- Click the gutter next to any line
- AI immediately loads context: what it does, who calls it, what it depends on
- Pin stays until removed — building a "mental map" of the codebase

#### Step Into
- Click on any function call in the code
- View slides to that function's definition
- Code Trail grows deeper — "you are here" marker
- AI explains the function's role in the larger system

#### Code Trail (Call Stack equivalent)
- Breadcrumb path from entry point to current position
- Each level shows: file, function, and one-line AI summary
- Click any level to jump back — AI restores context

#### Context Inspector (Variables panel equivalent)
- Hover or click any symbol
- Shows: type, value if constant, definition location, dependents, test coverage, last modified
- Powered by static analysis + AI synthesis

#### Live Queries (Watch expressions equivalent)
- Type: "show me all places where User.role determines behavior"
- Real-time results as you navigate
- Persists across sessions — "always show me auth logic"

#### Time Travel (Reverse execution equivalent)
- With a function selected: "Show me how this evolved"
- Steps through git history commits that touched this function
- AI narrates: "3 weeks ago, Alice added caching. 1 week ago, Bob fixed the null check."

#### Ask Anything (Console equivalent)
- Floating chat panel
- Always aware of current pin/position/Code Trail
- Natural language: "What's the performance implication?" / "Are there tests for edge case X?" / "Sketch a refactor that removes the global state."

---

## 5. Feature Roadmap

### Phase 0: Foundation (MVP — 4 weeks)
- [ ] Codebase indexing (AST, call graphs, type info, git history)
- [ ] Code View with gutter pins
- [ ] Step Into / Step Out navigation
- [ ] Code Trail breadcrumb
- [ ] Context Inspector (type, callers, git blame)
- [ ] Ask Anything chat panel
- [ ] VS Code extension
- [ ] Support: Python, TypeScript, JavaScript

### Phase 1: Deep Understanding (4 weeks)
- [ ] Inline AI annotations (explain, predict, warn)
- [ ] Time Travel mode (git history narration)
- [ ] Live Queries (watch expressions)
- [ ] Multi-file Code Trail
- [ ] Dependency graph visualization
- [ ] Support: Go, Rust, Java

### Phase 2: Design Mode (4 weeks)
- [ ] Design Mode: propose feature, AI maps impact
- [ ] "What would break?" analysis
- [ ] Pattern compliance checking ("follow the existing strategy pattern")
- [ ] Architecture overview — auto-generated from codebase
- [ ] Test coverage overlay on Code Trail

### Phase 3: Collaboration (4 weeks)
- [ ] Share a Code Trail (like sharing a debugger session)
- [ ] PR Review Mode — step through diffs with AI narration
- [ ] Team annotations on pins
- [ ] Code Trail to documentation exporter
- [ ] CI integration — "trail failing" alerts

---

## 6. Technical Architecture

### 6.1 Core Components

```
┌──────────────┐  ┌──────────────┐  ┌──────────────┐
│   IDE Plugin │  │  Indexer     │  │  AI Service  │
│  (VS Code)   │  │  (Backend)   │  │  (LLM/RAG)   │
└──────┬───────┘  └──────┬───────┘  └──────┬───────┘
       │                 │                 │
       └────────┬────────┴────────┬────────┘
                │                 │
         ┌──────┴─────────────────┴──────┐
         │       Codebase Graph DB        │
         │  (AST, call graphs, deps, git) │
         └───────────────────────────────┘
```

### 6.2 Indexer
- **Input**: Git repository
- **Processing**:
  - Tree-sitter AST parsing (multi-language)
  - Call graph construction (who calls whom)
  - Type inference and symbol resolution
  - Git history extraction per-symbol
  - Dependency graph (imports, requires, package.json, etc.)
- **Output**: Graph database (Neo4j or SQLite with graph extensions)
- **Incremental**: Re-indexes only changed files on git push/pull

### 6.3 AI Service
- **Context Assembly**: When user pins or steps, assembles relevant graph nodes + file contents
- **RAG Pipeline**: Graph-aware retrieval — "what's relevant to this function?" (not just embedding similarity, but structural proximity in the call/dependency graph)
- **LLM Integration**: API to Claude, GPT-4, or local models
- **Caching**: Memoize explanations; invalidate on file change

### 6.4 IDE Plugin
- **Code View**: Decorated editor with gutter pins, inline annotations
- **Side Panel**: Code Trail, Context Inspector, Live Queries, Ask Anything
- **Commands**: Step Into/Over/Out, Toggle Pin, Time Travel
- **State**: Session state (pins, trails, queries) persisted locally

---

## 7. Competitive Moat

| Moat Element | Description |
|:-------------|:------------|
| **Metaphor** | Debugger is universally understood; no competitor uses it |
| **Graph-native context** | Call graph + dependency graph for AI context assembly, not just embeddings |
| **Session state** | Pins, trails, and queries persist — building a reusable mental model over time |
| **Multi-language** | Tree-sitter supports 40+ languages from day one |
| **Design Mode** | Unique: using the debugger metaphor for forward-looking feature design |

---

## 8. Monetization

- **Free tier**: Public repos, 50 AI queries/day, 5 pins
- **Pro ($15/month)**: Unlimited AI, private repos, all features
- **Team ($25/seat/month)**: Shared Code Trails, team annotations, admin dashboard
- **Enterprise (custom)**: On-prem indexer, SSO, audit logs

---

## 9. Success Metrics

| Metric | Target (Month 3) | Target (Month 12) |
|:-------|:-----------------|:------------------|
| Weekly active users | 1,000 | 25,000 |
| Pins created per session | 3 | 8 |
| Avg session duration | 15 min | 25 min |
| AI query rate (queries/session) | 5 | 12 |
| Conversion to paid | 3% | 8% |
| NPS | 40 | 55 |

---

## 10. Risks & Open Questions

| Risk | Mitigation |
|:-----|:-----------|
| LLM cost at scale | Caching, local models for simple queries, tiered model selection |
| Indexing performance on large monorepos | Incremental indexing, parallel parsing, smart skip of node_modules |
| VS Code lock-in | Extensible plugin architecture; JetBrains support in Phase 2 |
| "Yet another AI tool" fatigue | The debugger metaphor is the differentiator — lean hard into it |
| Accuracy of AI explanations | Always ground in static analysis facts; show provenance ("from tests", "from docs") |

**Open Questions**:
- Should the indexer run locally or as a cloud service?
- Should we support non-git VCS repositories?
- How should we handle very large files (10K+ lines)?
- Can we use smaller/cheaper models for most queries and reserve large models for complex ones?

---

## 11. Appendix: How We'll Demo This

The `mock.html` file demonstrates the core interaction model:

1. **A simulated codebase** — a Python risk-scoring service with 4 files
2. **Debugger-like UI** — Code View, Code Trail, Context Inspector, Ask Anything
3. **Live interactions** — click to pin, step into functions, inspect variables
4. **AI responses** — pre-scripted but realistic: the AI answers in context of the current pin/trail
5. **Walkthrough path**: Open checkout.py → Pin on calculate_risk_score → Step Into → Inspect weights → Time Travel → Ask "what breaks if..."

See: `mock.html`
