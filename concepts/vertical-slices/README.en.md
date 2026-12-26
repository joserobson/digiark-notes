# Vertical Slices (Tracer Bullets)

> **Quick definition:** A planning strategy that delivers features in thin end-to-end slices (database → service → UI + tests), avoiding isolated horizontal layers.

## 📖 Deep Dive
When planning on their own, AI agents tend to produce horizontal plans ("first all database tables, then all services, then all UI"), delaying integration and real feedback.

Matt Pocock and Kent Beck advocate **vertical slices** (also known as *tracer bullets* in *The Pragmatic Programmer*): every task cuts through all necessary layers to produce something testable by the user. This gives immediate feedback, reduces integration risk, and preserves [Optionality](../optionality/README.en.md).

## 🎬 Where it appears in videos
- [002 — The Augmented Forest](../../topics/002-the-augmented-forest/README.en.md) — *Kent Beck recommends small vertical steps followed by refactoring and testing.*
- [005 — Workflow for AI Coding](../../topics/005-workflow-for-ai-coding/README.en.md) — *Matt Pocock corrects the agent's Kanban plan by requiring vertical slices (tracer bullets).*

## 🔗 Related Concepts
- [Optionality](../optionality/README.en.md)
- [Refactoring](../refactoring/README.en.md)

## 📚 Sources & References
- **[Author]** *Full Walkthrough: Workflow for AI Coding* — *Matt Pocock, AI Engineer*
- **[Related]** *Extreme Programming Explained* — *Kent Beck*
- **[Canonical]** *The Pragmatic Programmer* (*Tracer Bullets*) — *Andrew Hunt & David Thomas*
