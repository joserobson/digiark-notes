# MCP (Model Context Protocol)

> **Quick definition:** An open protocol standardized by Anthropic that connects AI models and agents to external data sources and tools in a consistent way.

## 📖 Deep Dive
**MCP** acts as a standard interface between an AI agent and external environments (repositories, APIs, static analyzers, databases). Instead of building custom integrations for every tool, an **MCP server** exposes tools and context that any compatible client can consume.

In AI-assisted software engineering, Adam Tornhill uses **CodeHealth MCP** to give agents objective feedback on the [Code Health](../code-health/README.en.md) of code they just generated, creating a self-correcting [refactoring](../refactoring/README.en.md) loop before human review.

## 🎬 Where it appears in videos
- [001 — AI-Friendly Code](../../topics/001-ai-friendly-code/README.en.md) — *Used as a safeguard connecting Code Health metrics to the agent and guiding the Street Fighter 3 refactoring.*

## 🔗 Related Concepts
- [Code Health](../code-health/README.en.md)
- [Refactoring](../refactoring/README.en.md)

## 📚 Sources & References
- **[Author]** *CodeScene CodeHealth MCP* — *Adam Tornhill / CodeScene*
- **[Canonical]** [Model Context Protocol — Official Documentation](https://modelcontextprotocol.io/) — *Anthropic / MCP*
- **[Canonical]** [github.com/modelcontextprotocol](https://github.com/modelcontextprotocol) — *Official Specification & SDKs*
