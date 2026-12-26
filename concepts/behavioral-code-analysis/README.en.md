# Behavioral Code Analysis

> **Quick definition:** A practice coined by Adam Tornhill that analyzes a software system through how it **evolves over time** and how the **organization/authors interact with it**, using version-control (Git) data.

## 📖 Deep Dive
While traditional static analysis only looks at an isolated snapshot of code, **Behavioral Code Analysis** adds the temporal and human dimension. Inspired by forensic psychology techniques, it mines commit history to reveal:
- **Hotspots:** files with low [Code Health](../code-health/README.en.md) that change frequently—where technical debt actually hurts.
- **Logical Coupling:** modules that consistently change together in history, even without explicit code dependencies.
- **Collisions & Conway's Law:** bottlenecks such as [God Classes](../god-class/README.en.md) where dozens of developers or AI agents edit the same file concurrently, causing merge conflicts and architectural friction.

## 🎬 Where it appears in videos
- [001 — AI-Friendly Code](../../topics/001-ai-friendly-code/README.en.md) — *Used to analyze Meta's Folly codebase and expose multi-author/agent collisions in god classes.*

## 🔗 Related Concepts
- [Code Health](../code-health/README.en.md)
- [God Class](../god-class/README.en.md)
- [Refactoring](../refactoring/README.en.md)

## 📚 Sources & References
- **[Author]** *Your Code as a Crime Scene: Use Forensic Techniques to Arrest Defects, Bottlenecks, and Bad Design in Your Programs* — *Adam Tornhill (Pragmatic Bookshelf, 2015 / 2nd ed.)*
- **[Author]** *Software Design X-Rays: Fix Technical Debt with Behavioral Code Analysis* — *Adam Tornhill (Pragmatic Bookshelf, 2018)*
