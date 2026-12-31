# Agent Harness

> **Quick definition:** All the deterministic infrastructure wrapped around an LLM—execution loop, tools, guardrails, permissions, context management, and verifiers—that turns it into a working agent.

## 📖 Deep Dive
A language model alone only generates text. The **Agent Harness** is the chassis that steers execution: it provides tools (file read/write, bash), enforces step and token budgets, gates destructive commands with human confirmation, and applies [Context Engineering](../context-engineering/README.en.md).

As Tejas Kumar (IBM) demonstrated, splitting a 120-step task into isolated phases inside the *harness* (`run_phase`) boosted success rates from **29% to 85%**, while keeping the architecture portable enough to run offline on a different model.

## 🎬 Where it appears in videos
- [004 — Agent Loop Engineering](../../topics/004-agent-loop-engineering/README.en.md) — *Consolidation of Harness Engineering in 2026 ("the harness steers, the agents execute").*
- [007 — Coding Agent Harness](../../topics/007-coding-agent-harness/README.en.md) — *Hands-on build of a full TypeScript harness from scratch by Tejas Kumar.*
- [009 — Harness Engineering for AI Agents](../../topics/009-harness-engineering-se-radio-730/README.en.md) — *Birgitta Boeckeler structures harnesses into guides (preventive) and sensors (corrective).*
- [010 — State of Play: AI Coding Assistants](../../topics/010-state-of-play-ai-coding-assistants/README.en.md) — *Distinction between computational and inferential tools in the harness.*
- [011 — The Engineering of AI Agents (InfoQ)](../../topics/011-engineering-ai-agents-infoq/README.en.md) — *Custom linters, Dependency Cruiser, and agent-oriented error messages to contain entropy.*

## 🔗 Related Concepts
- [Context Engineering](../context-engineering/README.en.md)
- [Ralph Loop](../ralph-loop/README.en.md)
- [MCP (Model Context Protocol)](../mcp/README.en.md)

## 📚 Sources & References
- **[Author]** *Build a Coding Agent Harness From an Empty Loop* (AI Engineer, 2026) — *Tejas Kumar, IBM*
- **[Related]** [Building Effective Agents](https://www.anthropic.com/engineering/building-effective-agents) — *Anthropic, 2024*
