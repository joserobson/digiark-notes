# Ralph Loop (Ralph Wiggum Loop)

> **Quick definition:** An autonomous coding methodology created by Geoffrey Huntley that repeatedly feeds the same *prompt* to an agent in a loop until a task or spec is completed.

## 📖 Deep Dive
Named after Ralph Wiggum (*The Simpsons*), the **Ralph Loop** started in July 2025 as a simple Bash loop (`while :; do cat PROMPT.md | agent ; done`). The philosophy is that the agent never gets discouraged by past failures and keeps iterating frame after frame until tests pass.

Rather than letting a single session grow indefinitely into the [Dumb Zone](../dumb-zone/README.en.md), the original pattern starts a **fresh session on every iteration**, using persistent Markdown files (specs and plans) as memory and tests/linters as deterministic backpressure. Anthropic also released an official Claude Code plugin using a *hook* to re-feed the prompt until a completion promise or `--max-iterations` is reached.

## 🎬 Where it appears in videos
- [003 — The Great Loops Debate](../../topics/003-the-great-loops-debate/README.en.md) — *Geoffrey Huntley debates the pros, costs, and practical limits of the Ralph Loop in production.*
- [004 — Agent Loop Engineering](../../topics/004-agent-loop-engineering/README.en.md) — *Cited as a milestone in the 2026 shift toward Harness Engineering.*
- [008 — Ralph Loop Explained](../../topics/008-ralph-loop-explained/README.en.md) — *Step-by-step walkthrough of the original loop and Anthropic's official plugin.*

## 🔗 Related Concepts
- [Dumb Zone](../dumb-zone/README.en.md)
- [Context Engineering](../context-engineering/README.en.md)
- [Agent Harness](../agent-harness/README.en.md)

## 📚 Sources & References
- **[Author]** [Ralph Wiggum as a "software engineer"](https://ghuntley.com/ralph/) — *Geoffrey Huntley, 2025*
- **[Author]** [ghuntley/how-to-ralph-wiggum](https://github.com/ghuntley/how-to-ralph-wiggum) — *Geoffrey Huntley (GitHub)*
- **[Related]** *Ralph Wiggum Plugin for Claude Code* — *Anthropic*
