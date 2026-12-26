# Agent Loop Engineering: The Full Story (ReAct → Context → Harness → Loops)

> **1-sentence summary:** Four years of AI agent evolution (2022–2026): why the core loop never changed, while everything built around it determined production success.

- 🎥 **Video (Summary - PT-BR):** [Watch on YouTube](https://www.youtube.com/watch?v=8qIF7gsGhW4)
- 🎬 **Video (Extended - PT-BR):** [Watch on YouTube](https://www.youtube.com/watch?v=lcquSjGgiFQ)
- 🌐 **Original Talk:** [Agent Loop Engineering • little five flower starfish](https://www.youtube.com/watch?v=2j6At1UBwV8)
- 📰 **Substack:** *(coming soon)*
- 🗓️ **Published:** 2026-12-25
- 🏷️ **Tags:** `ReAct`, `Context Engineering`, `Harness Engineering`, `Agents`

---

## ⚡ TL;DR (Key Takeaways)
- **The core never changed:** goal + tools → response or tool call → execute → append result → repeat. Everything around the loop is what evolved.
- **2022–2023 (ReAct & AutoGPT):** *Chain of Thought* and *ReAct* unified reasoning and action, but agents without external verifiers got stuck in loops. JSON *function calling* brought structure.
- **2024–2025 (Workflows, MCP & Context):** Anthropic standardized connections with **MCP** and advocated simplicity. *Context rot* research showed degradation past **40% context usage** (*dumb zone*), driving compaction and stable prompt prefixes for KV caching.
- **2026 (Harness & Loop Engineering):** *"the harness steers, agents execute"*—combining `AGENTS.md`, sandboxes, tests, linters, independent evaluators, and hard budget caps.

---

## 📝 Full Article

### 1. Early Ingredients to ReAct (2021–2022)
WebGPT, closed-loop robotics, and *Chain of Thought* led to **ReAct** (Oct 2022), uniting thought, action, and observation—while already exposing repetitive loop failures.

### 2. 2023 Boom & Limits
Toolformer, Reflexion, AutoGPT, and BabyAGI showed that models without external verifiers don't know when to stop. JSON *function calling* replaced brittle regex parsing.

### 3. Workflows, Benchmarks & MCP (2024–2025)
Andrew Ng popularized agentic workflows, Karpathy compared LLMs to an OS kernel, and Anthropic launched **MCP** alongside *Building Effective Agents*, advising teams to start simple.

### 4. Context & Harness Engineering (2025–2026)
With *context rot* (degradation above 40% window usage), engineers adopted Markdown compaction and **Harness Engineering**: loop + memory (`AGENTS.md`) + sandbox + independent verifiers.

---

## 🎯 Practical Takeaways
1. Start with a simple loop and a few well-designed tools.
2. Treat context as a limited budget (stable prefix for caching + state in files).
3. Never use the same model that generated code as its sole verifier.
4. Set machine-verifiable stop conditions and hard budget caps.
5. Be ready to strip away harness pieces as newer models absorb those capabilities.

---

## 🔗 Links & References
- [Original Talk — Agent Loop Engineering](https://www.youtube.com/watch?v=2j6At1UBwV8)
- [Summary Video in Portuguese (Digiark)](https://www.youtube.com/watch?v=8qIF7gsGhW4)
- [Extended Video in Portuguese (Digiark)](https://www.youtube.com/watch?v=lcquSjGgiFQ)
