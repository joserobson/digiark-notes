# Code Health

> **Quick definition:** An automated **1.0 to 10.0** metric created by Adam Tornhill (CodeScene) that evaluates how easy a codebase is for humans and AI agents to understand, maintain, and evolve.

## 📖 Deep Dive
Unlike traditional linters that only check style or syntax, **Code Health** aggregates over 25 structural biomarkers and design smells tied to real maintenance bottlenecks—such as [God Classes](../god-class/README.en.md), overly long functions (*Brain Methods*), deep nesting, and duplicated logic.

Combined with [Behavioral Code Analysis](../behavioral-code-analysis/README.en.md), Code Health prioritizes technical debt in files that actually change frequently (*hotspots*). In the AI agent era, the *Code for Machines* study shows that while humans can work with Code Health ~9.0, AI agents experience nearly a 60% jump in test-breakage rates at that level—requiring **Code Health ≥ 9.5** (ideally **10**) for safe [refactoring](../refactoring/README.en.md) and evolution.

## 🎬 Where it appears in videos
- [001 — AI-Friendly Code](../../topics/001-ai-friendly-code/README.en.md) — *Presented as a prerequisite for sustainable speed with AI agents and used via MCP in the Street Fighter 3 experiment.*

## 🔗 Related Concepts
- [Behavioral Code Analysis](../behavioral-code-analysis/README.en.md)
- [God Class](../god-class/README.en.md)
- [MCP (Model Context Protocol)](../mcp/README.en.md)
- [Refactoring](../refactoring/README.en.md)

## 📚 Sources & References
- **[Author]** *Code Red: The Business Impact of Code Quality* (`arXiv:2203.04374`) — *Adam Tornhill & Markus Borg, 2022*
- **[Author]** *Code for Machines, Not Just Humans: Quantifying AI-Friendliness with Code Health Metrics* (FORGE / CodeScene) — *Adam Tornhill et al.*
- **[Author]** [CodeScene Whitepapers Library](https://codescene.com/hubfs/whitepapers/) — *Adam Tornhill / CodeScene*
