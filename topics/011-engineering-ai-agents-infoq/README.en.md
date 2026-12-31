# The Engineering of AI Agents: Context, Harnessing, and Autonomy (InfoQ / QCon)

> **1-sentence summary:** How to balance context engineering (progressive-loading skills and subagents), deterministic harnessing, and risk/security management ("lethal trifecta") when scaling agent autonomy.

- 🎥 **Video (Summary - PT-BR):** [Watch on YouTube](https://www.youtube.com/watch?v=UUXtCUDmUO4)
- 🎬 **Video (Extended - PT-BR):** [Watch on YouTube](https://www.youtube.com/watch?v=71PLl6kvdcg)
- 🌐 **Original Talk:** [InfoQ / QCon](https://youtu.be/_R83pFpUWyM)
- 📰 **Substack:** *(coming soon)*
- 🗓️ **Published:** 2026-12-30
- 🏷️ **Tags:** `InfoQ`, `QCon`, `Context Engineering`, `Harness Engineering`, `Security`

---

## ⚡ TL;DR (Key Takeaways)
- **Progressive-loading skills:** instead of bloating the context window at session start, modularize instructions into folders (*skills*) loaded on demand—often replacing [MCP](../../concepts/mcp/README.en.md) servers with simpler local CLIs and scripts.
- **Subagents to protect the main session:** delegate broad searches and reviews to isolated-context subagents, staying out of the [Dumb Zone](../../concepts/dumb-zone/README.en.md).
- **Risk matrix for autonomy:** calibrate supervision by **error probability**, **impact**, and **detectability**; agent swarms work best on tightly specified, test-backed problems (like compilers).
- **Security and the "lethal trifecta" (Simon Willison):** untrusted content + private data access + external communication creates severe exfiltration risk; sandboxing is mandatory even locally.
- **Deterministic harness against entropy:** pair AI with custom linters and structural tests (e.g., *Dependency Cruiser*) whose error messages teach the agent how to [refactor](../../concepts/refactoring/README.en.md) instead of hacking around rules.

---

## 📝 Full Article

### 1. Context Engineering: Skills and Subagents
Returning to the QCon stage a year after her talk on moving from autocomplete to agents, the speaker frames the field's maturation around three pillars: **[context engineering](../../concepts/context-engineering/README.en.md)**, harnessing, and autonomy management. To fight initial bloat in files like `AGENTS.md`, she highlights **skills** (popularized by Anthropic): modular folders with progressive loading where the agent sees only a short description and loads instructions and scripts on demand. To protect the main window, isolated **subagents** handle heavy reads and return concise summaries.

### 2. Autonomy, Costs, and the "Lethal Trifecta"
With agents running in editors, the cloud, and CI/CD, environment and security challenges grow. To decide how much autonomy to grant, she evaluates **probability**, **impact**, and **detectability**. On security, she warns about prompt injection and Simon Willison's **lethal trifecta** (untrusted input + private data + external communication), requiring strict sandboxing even on local machines. On cost, full agentic loops can reach hundreds of dollars per day if unmonitored.

### 3. Harnessing for Long-Term Maintainability
To contain entropy in agent-maintained codebases, she cites deterministic CPU-based tools—such as *Dependency Cruiser* in TypeScript, custom linters, and codemods—with enriched error messages guiding the agent to fix architecture properly. The open challenge remains building equally strong **[harnesses](../../concepts/agent-harness/README.en.md)** to verify real functional behavior without burning out engineers reviewing parallel sessions.

---

## 🎯 Practical Takeaways
- Use progressive-loading **skills** to avoid filling the context window at session start.
- Prefer local scripts and CLIs when they are simpler than MCP servers.
- Delegate broad searches and reviews to isolated-context subagents.
- Assess probability, impact, and detectability before reducing human supervision.
- Protect local and cloud environments with sandboxing against prompt injection and the lethal trifecta.
- Add custom linters and structural tests with agent-oriented error messages to contain entropy.

---

## 🔗 Links & References
- [Original Talk — InfoQ / QCon](https://youtu.be/_R83pFpUWyM)
- [Summary Video (PT-BR)](https://www.youtube.com/watch?v=UUXtCUDmUO4)
- [Extended Video (PT-BR)](https://www.youtube.com/watch?v=71PLl6kvdcg)
