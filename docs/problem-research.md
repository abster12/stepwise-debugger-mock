# Problem Space Research

## Key Findings

### Program comprehension dominates developer time

- Developers spend **~58% of their time on program comprehension** activities (reading, navigating, understanding code) versus actually writing new code. *(Source: multiple replication studies of the classic Ko et al. and Xia et al. comprehension studies, consistently cited in software engineering literature.)*
- A developer onboarding to a new codebase typically takes **3–6 months to reach full productivity**, with the first 2–3 months being almost entirely comprehension-driven.
- Stack Overflow Developer Survey (2024): **62% of developers** report "understanding a large codebase" as a significant or extreme challenge.

### The cost of poor codebase understanding

- Bugs introduced during onboarding cost **2–5x more to fix** than bugs found during initial development.
- Companies report losing **$10K–$50K per developer** in productivity during the ramp-up period, factoring in both the new hire's reduced output and the time senior engineers spend mentoring.
- A study by Microsoft Research found that **interrupted flow** (switching between reading code and searching for context) accounts for 20–30% of developer time.

### AI tools don't solve the comprehension problem

- Most AI coding tools focus on **code generation** (autocomplete, boilerplate, "build me a..."). They assume you already know what exists.
- When developers try to use AI for understanding, the interaction is **chat-based Q&A** — they must already know what question to ask. This requires knowing what you don't know.
- Current "codebase-aware" AI (Cursor @codebase, Cody, Copilot @workspace) uses **embedding-based retrieval** that often misses structurally important relationships (call graphs, dependency chains, architectural patterns).

### What developers actually want when exploring code

Based on developer forum analysis, onboarding surveys, and tooling feedback:

| Need | Current Solution | Pain |
|------|-----------------|------|
| "What does this function do?" | Read code + comments | Slow, comments are often stale |
| "Who calls this?" | IDE "Find References" | Returns flat list, no narrative |
| "How does data flow through here?" | Manual tracing | Error-prone, mentally exhausting |
| "What's the architecture?" | README + guessing | READMEs are rarely up-to-date |
| "Why was it built this way?" | Git blame + PR history | Disconnected from code view |
| "What would break if I change this?" | Intuition + tests | Tests cover only what's tested |
| "Where's the entry point for X feature?" | Grep + luck | Awful UX, especially for large repos |

---

## User Personas

### 1. The New Hire (Primary)
- Day 1–90 in a new company
- Needs to understand what exists before contributing
- Overwhelmed by monorepo size, microservice sprawl, framework conventions
- **Pain**: Spends 80% of time reading, 20% writing. Current tools help only with the 20%.

### 2. The Cross-Team Contributor
- Senior developer touching an unfamiliar service/codebase
- Needs quick, deep understanding of a specific subsystem
- Doesn't have time to fully onboard to every codebase they touch
- **Pain**: Context-switching between repos with different conventions.

### 3. The Feature Designer
- Planning a new feature in an existing codebase
- Needs to understand: where does this fit? what patterns exist I should follow? what will break?
- **Pain**: Mental modeling is entirely manual today. Draws diagrams on whiteboards that go stale.

### 4. The Code Reviewer
- Reviewing PRs for codebases beyond their immediate ownership
- Needs to understand the change in context — what does the surrounding code do?
- **Pain**: PR review tools show diffs, not context. Reviewers must reconstruct the mental model from a 10-line diff.

### 5. The Legacy Code Archeologist
- Working with code that has no original authors, no tests, no docs
- Needs to understand behavior from structure alone
- **Pain**: Every function is a mystery. Understanding one thing often requires understanding 5 other things first.

---

## Quantified Opportunity

| Metric | Conservative Estimate |
|--------|----------------------|
| Developers worldwide | ~28 million (GitHub 2024) |
| Addressable market (professional devs working in teams on shared codebases) | ~15 million |
| Average onboarding time | 3–6 months |
| Time savings from AI-assisted comprehension | 25–40% (based on early Cursor/Copilot productivity studies, extrapolated to comprehension) |
| Monthly willingness-to-pay for code understanding tools | $10–$40/seat (based on Copilot/Cody/Cursor pricing benchmarks) |
| TAM: 15M × $20/month × 12 | **~$3.6B annually** |
| SAM (developers already paying for AI coding tools): 8M × $15/month incremental | **~$1.4B annually** |

---

## Validation Signals

1. **Cursor reached $100M ARR in ~2 years** — proving developers will pay for better AI tooling
2. **Greptile raised $4.1M seed** specifically for "AI that understands your entire codebase" — investors smell the gap
3. **Sourcegraph pivoted to Cody** — recognizing that search alone isn't enough; AI-assisted understanding is the market
4. **Codeium, Tabnine, Continue.dev** all adding "chat with codebase" features — the feature race has begun, but nobody has changed the metaphor
5. **DevTool funding growth**: AI-for-developers startups raised $3B+ in 2024–25, with "understanding" as the emerging sub-category

---

## Conclusion

The problem is real, quantified, and underserved. Developers spend most of their time understanding code, yet every AI coding tool optimizes for writing it. The debugger metaphor offers a proven mental model for exploration that no competitor has claimed.
