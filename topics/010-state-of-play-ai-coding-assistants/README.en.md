# State of Play: AI Coding Assistants (Birgitta Böckeler — AI Native DevCon June 2026)

> **1-sentence summary:** A panoramic view of models, coding harnesses (computational vs. inferential guides and sensors), real costs of autonomy, and how to avoid "cognitive surrender".

- 🎥 **Video (Summary - PT-BR):** [Watch on YouTube](https://www.youtube.com/watch?v=YDod8ZVQQpw)
- 🎬 **Video (Extended - PT-BR):** [Watch on YouTube](https://www.youtube.com/watch?v=0qAoHLfZiWU)
- 🌐 **Original Talk:** [Birgitta Böckeler • AI Native DevCon June 2026](https://youtu.be/tFffUnSq7VA)
- 📰 **Substack:** *(coming soon)*
- 🗓️ **Published:** 2026-12-29
- 🏷️ **Tags:** `Birgitta Böckeler`, `ThoughtWorks`, `Harness Engineering`, `State of Play`

---

## ⚡ TL;DR (Key Takeaways)
- **Models are stateless with finite attention:** the *harness* resends history every turn; stuffing the context window dilutes attention ([Dumb Zone](../../concepts/dumb-zone/README.en.md)). Pick models by complexity, blast radius, and uncertainty—small local models (Qwen, Gemma 4) already handle short scripts well.
- **Guides and Sensors (Computational vs. Inferential):** turn recurring mistakes into deterministic rules (linters, layer checks, codemods like OpenRewrite) instead of bloated prompts; keep inferential sensors (AI review) for periodic tech-debt sweeps, not blocking main CI.
- **Real costs of autonomy:** moving from *vibe coding* to cloud agents brought security risks (requiring sandboxing), negative stability signals (DORA), fast-growing tech debt (e.g., a simple change touching 41 files), review bottlenecks, and cognitive overload.
- **Risk matrix for autonomy:** calibrate supervision by **error probability**, **impact**, and **detectability**.
- **Avoid "cognitive surrender":** do not outsource critical thinking, mentoring juniors, sandboxing, or intentional model selection just for raw code volume.

---

## 📝 Full Article

### 1. The Model: Stateless, Finite Attention, and Intentional Selection
Closing *AI Native DevCon June 2026*, Birgitta Böckeler (ThoughtWorks) aims to show "the forest behind the trees". Models are not magic and are **stateless**: the *[harness](../../concepts/agent-harness/README.en.md)* must resend history and manage caching. Because larger windows dilute attention, teams should pick models based on complexity, blast radius, and tool-calling needs—she notes small local models (Qwen, Gemma 4) work surprisingly well for short utility scripts.

### 2. Coding Harness and Harness Engineering (Guides vs. Sensors)
For Birgitta, *harness engineering* is **[context engineering](../../concepts/context-engineering/README.en.md)** for coding agents (rules, skills, [MCP](../../concepts/mcp/README.en.md), subagents, and hooks). She organizes them into:
- **Guides (preventive):** normative conventions, product context, and workflow instructions before action.
- **Sensors (corrective):** immediate feedback for self-correction before human review.

The key distinction is **computational** tools (linters, architecture checks, codemods like OpenRewrite—fast and deterministic) versus **inferential** ones (one model judging another). Instead of banning `console.log` in a prompt, add a lint rule pointing to the right logger. Run deterministic sensors locally/pre-commit, keep unstable inferential checks out of blocking CI, and use inferential reviews in periodic drift-detection sweeps.

### 3. Costs of Autonomy, Risk, and "Cognitive Surrender"
Progress from autocomplete to background agents and swarms brought second-order effects: secret leaks, stability drops, rapid tech debt, high token bills, review crises, and flow bottlenecks. To calibrate autonomy, evaluate **probability**, **impact**, and **detectability** of errors. Finally, Birgitta warns against **cognitive surrender**—giving up active thinking, mentoring juniors, or security discipline under pressure for raw code output.

---

## 🎯 Practical Takeaways
- Remember models are stateless and larger windows dilute attention.
- Pick models by complexity, blast radius, and requirement uncertainty.
- Turn recurring mistakes into computational guides and sensors (lint rules, layer checks, codemods).
- Keep inferential sensors out of blocking CI pipelines, using them in periodic reviews instead.
- Calibrate agent autonomy by error probability, impact, and detectability.
- Protect critical thinking, sandboxing, and team mentoring against cognitive surrender.

---

## 🔗 Links & References
- [Original Talk — Birgitta Böckeler (AI Native DevCon June 2026)](https://youtu.be/tFffUnSq7VA)
- [Summary Video (PT-BR)](https://www.youtube.com/watch?v=YDod8ZVQQpw)
- [Extended Video (PT-BR)](https://www.youtube.com/watch?v=0qAoHLfZiWU)
