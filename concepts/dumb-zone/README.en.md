# Dumb Zone

> **Quick definition:** A term popularized by Dex Horthy (HumanLayer) describing severe degradation in LLM reasoning once the context window exceeds ~40% to 60% saturation.

## 📖 Deep Dive
Even in models with massive context windows (200k to 1M tokens), attention degrades as terminal logs, tool outputs, and irrelevant files pile up. In the **Dumb Zone**, the model suffers from the *lost in the middle* effect, drops system instructions, and starts producing hacks or sycophantic replies.

To stay out of the Dumb Zone, [Context Engineering](../context-engineering/README.en.md) practices recommend:
- Clearing context between tasks or using [Ralph Loops](../ralph-loop/README.en.md) with fresh sessions;
- Applying **intentional compaction** into Markdown files (`progress.md`) before hitting ~40% of the window (~60k–100k tokens);
- Delegating noisy searches and exploration to isolated subagents.

## 🎬 Where it appears in videos
- [003 — The Great Loops Debate](../../topics/003-the-great-loops-debate/README.en.md) — *Dex Horthy notes the dumb zone starts around 100k tokens (staying under 60k on hard problems).*
- [004 — Agent Loop Engineering](../../topics/004-agent-loop-engineering/README.en.md) — *Linked to context rot above 40% of the window.*
- [005 — Workflow for AI Coding](../../topics/005-workflow-for-ai-coding/README.en.md) — *Matt Pocock clears context before hitting the dumb zone.*
- [006 — No Vibes Allowed](../../topics/006-no-vibes-allowed/README.en.md) — *Core concept of Dex Horthy's Context Engineering talk.*

## 🔗 Related Concepts
- [Context Engineering](../context-engineering/README.en.md)
- [Ralph Loop](../ralph-loop/README.en.md)
- [Agent Harness](../agent-harness/README.en.md)

## 📚 Sources & References
- **[Author]** *12-Factor Agents* / *No Vibes Allowed* — *Dex Horthy (HumanLayer, 2025)*
- **[Related]** *Context Rot* (research on attention degradation in long context windows)
