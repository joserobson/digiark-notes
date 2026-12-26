# Build a Coding Agent Harness From an Empty Loop (Tejas Kumar, IBM)

> **1-sentence summary:** A hands-on workshop building a full TypeScript coding agent harness from scratch—tools, guardrails, prompt caching, clean-context phases, and offline execution with Granite 4.

- 🎥 **Video (Summary - PT-BR):** [Watch on YouTube](https://www.youtube.com/watch?v=7sLbhU4z6FQ)
- 🎬 **Video (Extended - PT-BR):** [Watch on YouTube](https://www.youtube.com/watch?v=IikKAHpG1rI)
- 🌐 **Original Talk:** [Tejas Kumar, IBM • AI Engineer](https://www.youtube.com/watch?v=hUCn9ZnXujQ)
- 📰 **Substack:** *(coming soon)*
- 🗓️ **Published:** 2026-12-25
- 🏷️ **Tags:** `Harness Engineering`, `IBM`, `Coding Agents`, `Guardrails`

---

## ⚡ TL;DR (Key Takeaways)
- **The model only generates text:** all operational intelligence in tools like Claude Code, Codex, or Cursor comes from the harness (tools, context primitives, and guardrails).
- **Guardrails against destruction & runaway cost:** hard caps on steps (e.g., 25) and tokens (e.g., 300k), plus human confirmation before destructive commands like `bash` or file writes.
- **Real savings with context & caching:** truncating huge outputs, compacting at 90k tokens (before the 100k 5x price cliff), and ephemeral prompt caching cut costs by 2–3x.
- **Long-horizon phases + portability:** splitting a 120-step task into 10 phases of 12 steps via `run_phase` (clean context) boosted success from **29% to 85%**, and the same harness ran offline on IBM Granite 4 via Ollama.

---

## 📝 Full Article

### 1. From an Empty Loop to Scalable Tools
Tejas Kumar (IBM, *Bob* coding agent & *Granite* models) starts with a 10-line TypeScript loop calling Anthropic's Haiku API. Separating the outer [harness](../../concepts/agent-harness/README.en.md) loop from the inner agent loop, he builds a scalable tool array (read files, list dirs, write files, run bash) with names, descriptions, and argument schemas.

### 2. Guardrails and Context Control
After showing an unguarded agent will delete the entire repo on request, Tejas adds a budget cap (25 steps, 300k tokens) and human permission gates. He then adds a [context](../../concepts/context-engineering/README.en.md) module with three protections: truncating large outputs (like lockfiles), auto-compacting at 90k tokens (avoiding the 5x price jump above 100k), and ephemeral prompt caching—cutting costs 2–3x.

### 3. Long-Horizon Phases and Offline Execution
In internal experiments, a 120-step task in a single thread achieved only **29% success**; split into 10 phases of 12 steps via `run_phase` (clean-context subagent returning a summary note), success jumped to **85%**. Finally, Tejas disconnects from the internet and runs the exact same harness offline using IBM's Granite 4 via Ollama.

---

## 🎯 Practical Takeaways
- The model only generates language; the harness provides tools, manages context, and enforces safety.
- Protect runs with hard step limits, token budgets, and human confirmation for destructive commands.
- Use prompt caching, output truncation, and compaction before pricing cliffs to control costs.
- Split long tasks into clean-context phases to dramatically boost success rates.
- Build your harness decoupled so you can swap models or run locally whenever needed.

---

## 🔗 Links & References
- [Original Talk — Tejas Kumar, IBM (AI Engineer)](https://www.youtube.com/watch?v=hUCn9ZnXujQ)
- [Summary Video (PT-BR)](https://www.youtube.com/watch?v=7sLbhU4z6FQ)
- [Extended Video (PT-BR)](https://www.youtube.com/watch?v=IikKAHpG1rI)
