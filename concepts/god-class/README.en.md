# God Class

> **Quick definition:** A design anti-pattern where a single class concentrates too many responsibilities, fields, and methods, monopolizing system logic.

## 📖 Deep Dive
Cataloged by Martin Fowler as *Large Class*, a **God Class** exhibits **low cohesion** (grouping unrelated behaviors) and **high coupling** (reaching deep into the internal state of many other classes).

From the perspective of [Behavioral Code Analysis](../behavioral-code-analysis/README.en.md) and [Code Health](../code-health/README.en.md), *god classes* are magnets for defects and merge conflicts: because so much logic lives there, multiple developers or AI agents end up editing the same file concurrently. Fixing them relies on [Refactoring](../refactoring/README.en.md) techniques such as *Extract Class* and *Move Method*.

## 🎬 Where it appears in videos
- [001 — AI-Friendly Code](../../topics/001-ai-friendly-code/README.en.md) — *Cited in the analysis of Meta's Folly codebase as a collision bottleneck for dozens of authors/agents.*

## 🔗 Related Concepts
- [Code Health](../code-health/README.en.md)
- [Behavioral Code Analysis](../behavioral-code-analysis/README.en.md)
- [Refactoring](../refactoring/README.en.md)

## 📚 Sources & References
- **[Author]** *Software Design X-Rays* / *Code Health Biomarkers* — *Adam Tornhill*
- **[Canonical]** *Refactoring: Improving the Design of Existing Code* (*Large Class* smell) — *Martin Fowler & Kent Beck*
