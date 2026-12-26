# Context Engineering

> **Quick definition:** The discipline of dynamically managing everything that enters an LLM's context window (instructions, tools, state, memory, and outputs) to optimize the next step.

## 📖 Deep Dive
Andrej Karpathy popularized the analogy where the LLM is the CPU of a new operating system and the context window is its **RAM**. Dex Horthy (HumanLayer), in *12-Factor Agents* (Factor 3: *Own Your Context Window*), formalized **Context Engineering** as the deciding factor for production agents.

Instead of relying on static prompts, context engineering involves:
- Staying out of the [Dumb Zone](../dumb-zone/README.en.md) by keeping context lean;
- Truncating noisy outputs (such as huge logs of passing tests);
- Stabilizing the prompt prefix to leverage **KV caching**;
- Persisting state in external files (`progress.md`) and isolating tasks in subagents.

## 🎬 Where it appears in videos
- [004 — Agent Loop Engineering](../../topics/004-agent-loop-engineering/README.en.md) — *Historical shift from Prompt Engineering to Context Engineering (2024–2025).*
- [006 — No Vibes Allowed](../../topics/006-no-vibes-allowed/README.en.md) — *Practical application of research, planning, and intentional compaction by Dex Horthy.*
- [007 — Coding Agent Harness](../../topics/007-coding-agent-harness/README.en.md) — *Output truncation, compaction at 90k tokens, and ephemeral prompt caching.*

## 🔗 Related Concepts
- [Dumb Zone](../dumb-zone/README.en.md)
- [Agent Harness](../agent-harness/README.en.md)
- [Ralph Loop](../ralph-loop/README.en.md)

## 📚 Sources & References
- **[Author]** [12-Factor Agents (Factor 3: Own Your Context Window)](https://github.com/humanlayer/12-factor-agents) — *Dex Horthy / HumanLayer, 2025*
- **[Related]** *Context Engineering* ("filling the context window with just the right information for the next step") — *Andrej Karpathy, 2025*
- **[Related]** [Building Effective Agents](https://www.anthropic.com/engineering/building-effective-agents) — *Anthropic, 2024*
