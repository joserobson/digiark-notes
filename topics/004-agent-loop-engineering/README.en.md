# Agent Loop Engineering: The Full Story (ReAct → Context → Harness → Loops)

> **1-sentence summary:** Four years of agent engineering evolution (2022–2026): why the core loop never changed, while everything built around it determined production success.

- 🎥 **Video (Summary - PT-BR):** [Watch on YouTube](https://www.youtube.com/watch?v=8qIF7gsGhW4)
- 🎬 **Video (Extended - PT-BR):** [Watch on YouTube](https://www.youtube.com/watch?v=lcquSjGgiFQ)
- 🌐 **Original Talk:** [Agent Loop Engineering • little five flower starfish](https://www.youtube.com/watch?v=2j6At1UBwV8)
- 📰 **Substack:** *(coming soon)*
- 🗓️ **Published:** 2026-12-25
- 🏷️ **Tags:** `ReAct`, `Context Engineering`, `Harness Engineering`, `Agents`

---

## ⚡ TL;DR (Key Takeaways)
- **The core never changed:** goal + tools → response or tool call → execution → return to model. What changed radically is everything around that loop.
- **2022–2023 (ReAct → AutoGPT):** early pioneers failed due to missing external verifiers and stop criteria; OpenAI function calling (Jun 2023) brought the first major fix.
- **2024–2025 (MCP & Context Engineering):** benchmarks exposed low reliability on repeated runs; focus shifted to avoiding the *dumb zone* (>40% window), stabilizing prefixes for KV cache, and saving state in Markdown.
- **2026 (Harness & Loop Engineering):** "the harness drives, agents execute"—separating planner, generator, and evaluator with a real browser turns broken $9 prototypes into working apps.

---

## 📝 Full Article

### 1. From Early Ingredients to the AutoGPT Wave (2021–2023)
Between 2021 and 2022, WebGPT, closed-loop robotics, and Chain of Thought paved the way for the **[ReAct](../../concepts/react-pattern/README.en.md)** paper (Oct 2022), uniting thought, action, and observation—while already documenting classic repetitive loops. In 2023, Toolformer, Reflexion, AutoGPT, and BabyAGI sparked hype but failed in real tasks because models generated subtasks without external verifiers or stop criteria. In June 2023, OpenAI function calling replaced brittle regex with structured JSON.

### 2. Agentic Workflows, Benchmarks, and Minimalism (2024–2025)
In 2024, Andrew Ng popularized agentic workflows and Andrej Karpathy compared LLMs to a new OS kernel whose RAM is the context window. Benchmarks like SWE-Bench, WebArena, OSWorld, and Tau-Bench exposed low reliability, while agent-computer interface studies showed limiting search outputs and running Python code boosted success. Between late 2024 and 2025, Anthropic launched [MCP](../../concepts/mcp/README.en.md) and *Building Effective Agents*, advocating minimalism (as seen in Claude Code).

### 3. Context Engineering, Harness Engineering, and Loops (2025–2026)
Mid-2025 *context rot* research across 18 models drove [context engineering](../../concepts/context-engineering/README.en.md): avoiding the *[dumb zone](../../concepts/dumb-zone/README.en.md)* (>40%), intentional compaction, Markdown state files, and stable prompt prefixes for KV cache (highlighted by Manus). In February 2026, sparked by Geoffrey Huntley's [Ralph Wiggum](../../concepts/ralph-loop/README.en.md), Mitchell Hashimoto and OpenAI coined **[Harness Engineering](../../concepts/agent-harness/README.en.md)**: loop, `AGENTS.md`, sandbox, permissions, tests, linters, and verifiers. Anthropic studies showed separating planner, generator, and evaluator with a real browser turned a broken $9 prototype into a playable app. In the final chapters, loop engineering puts humans in charge of triggers, measurable goals, and hard cost caps.

---

## 🎯 Practical Takeaways
- Start with a simple loop and a few well-designed tools.
- Treat context as a limited budget, keeping prefixes stable for caching and state in files.
- Design tools for the agent, with lean outputs and clear errors.
- Never use the same model that generated the code as the sole verifier.
- Define machine-verifiable stop conditions and budget caps.
- Be ready to remove harness pieces whenever newer models absorb that capability.

---

## 🔗 Links & References
- [Original Talk — little five flower starfish](https://www.youtube.com/watch?v=2j6At1UBwV8)
- [Summary Video (PT-BR)](https://www.youtube.com/watch?v=8qIF7gsGhW4)
- [Extended Video (PT-BR)](https://www.youtube.com/watch?v=lcquSjGgiFQ)
