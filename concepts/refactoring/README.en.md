# Refactoring

> **Quick definition:** The disciplined process of restructuring internal code organization to make it more readable and maintainable **without changing its observable behavior**.

## 📖 Deep Dive
Cataloged by Martin Fowler and Kent Beck, **refactoring** turns complex code into clean design through small, verifiable steps (such as *Extract Method*, *Extract Class* to break up [God Classes](../god-class/README.en.md), and removing duplication).

With AI agents, Adam Tornhill shows that **agentic refactoring** only scales when guided by two pillars: strict regression tests and objective [Code Health](../code-health/README.en.md) feedback via [MCP](../mcp/README.en.md). This prevents the agent from degrading architecture or introducing silent regressions.

## 🎬 Where it appears in videos
- [001 — AI-Friendly Code](../../topics/001-ai-friendly-code/README.en.md) — *Applied in the self-correcting MCP loop and in refactoring the legacy Street Fighter 3 codebase.*

## 🔗 Related Concepts
- [Code Health](../code-health/README.en.md)
- [God Class](../god-class/README.en.md)
- [MCP (Model Context Protocol)](../mcp/README.en.md)

## 📚 Sources & References
- **[Author]** *AI-Ready Code / CodeHealth MCP* — *Adam Tornhill / CodeScene*
- **[Canonical]** *Refactoring: Improving the Design of Existing Code* — *Martin Fowler & Kent Beck*
