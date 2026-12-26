# ReAct (Reasoning + Acting)

> **Quick definition:** An LLM execution paradigm published in 2022 that interleaves natural-language reasoning (*Thought*), tool calls (*Action*), and environment feedback (*Observation*).

## 📖 Deep Dive
Before **ReAct**, models either reasoned purely internally (*Chain-of-Thought*, prone to hallucinations) or acted without explicit planning. By alternating `Thought → Action → Observation` in a loop, the model can query external sources, revise plans on errors, and leave an auditable reasoning trace.

This simple loop became the foundation of all modern agent architectures, later evolving into structured JSON *function calling* and [Agent Harnesses](../agent-harness/README.en.md).

## 🎬 Where it appears in videos
- [004 — Agent Loop Engineering](../../topics/004-agent-loop-engineering/README.en.md) — *Presented as the 2022 starting point behind modern agent loops.*

## 🔗 Related Concepts
- [Agent Harness](../agent-harness/README.en.md)
- [Context Engineering](../context-engineering/README.en.md)

## 📚 Sources & References
- **[Canonical]** *ReAct: Synergizing Reasoning and Acting in Language Models* (`arXiv:2210.03629`, ICLR) — *Shunyu Yao et al., Princeton & Google Research, 2022*
