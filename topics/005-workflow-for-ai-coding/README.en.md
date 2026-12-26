# Full Walkthrough: Workflow for AI Coding (Matt Pocock)

> **1-sentence summary:** A 2-hour practical workshop showing how to go from a product idea to agent execution using the *Grill Me* interview, a PRD, and vertical slices.

- 🎥 **Video (Summary - PT-BR):** [Watch on YouTube](https://www.youtube.com/watch?v=34He6LAu7iU)
- 🎬 **Video (Extended - PT-BR):** [Watch on YouTube](https://www.youtube.com/watch?v=A_zOjqdZDSE)
- 🌐 **Original Talk:** [Matt Pocock • AI Engineer](https://www.youtube.com/watch?v=-QFHIoCo-Ko)
- 📰 **Substack:** *(coming soon)*
- 🗓️ **Published:** 2026-12-25
- 🏷️ **Tags:** `AI Coding`, `TDD`, `Workflow`, `Matt Pocock`

---

## ⚡ TL;DR (Key Takeaways)
- **Protect the smart zone:** around 40% of the window (~100k tokens), reasoning degrades; Matt prefers clearing context and restarting with a clear plan over compacting long threads.
- ***Grill Me* skill before coding:** the agent explores the repo in an isolated subagent and interviews the human one question at a time to align business rules and edge cases.
- **PRD as destination doc:** consolidates the problem, 18 user stories, implementation decisions, affected modules, and test strategy.
- **Vertical slices (tracer bullets):** avoid horizontal plans (all DB → all services → UI); require end-to-end testable slices from the very first task.

---

## 📝 Full Article

### 1. Two Structural LLM Limitations
Matt Pocock opens with the smart zone vs. [dumb zone](../../concepts/dumb-zone/README.en.md) split (~40% or ~100k tokens, even on 1M-token windows) and the "Memento" effect (models have no memory across clean sessions and revert to the system prompt). He keeps system prompts minimal and clears context between tasks.

### 2. From Real Demand to PRD via *Grill Me*
Using a TypeScript course platform and a client request from Sarah Chen for gamification, Matt critiques generating code from specs while ignoring the codebase. He invokes the **Grill Me** skill: a subagent maps the repo without polluting main context, and the agent asks sequential questions with technical recommendations (e.g., ignoring easily gamed video-watch events, retroactivity, level curves). This alignment requires a human in the loop and produces a PRD with 18 user stories and test criteria.

### 3. Local Kanban and Vertical Slices
When breaking the PRD into a local Kanban board with dependencies, AI naturally plans in horizontal layers. Matt corrects it to use **[vertical slices](../../concepts/vertical-slices/README.en.md)** (*tracer bullets*): the first task includes minimal DB changes, service logic, and UI display on the student dashboard, giving immediate end-to-end feedback before delegating subsequent tasks to autonomous agents. In Q&A, he emphasizes owning your planning stack, noting bad codebases produce bad agents, and keeping coding tasks near 100k tokens.

---

## 🎯 Practical Takeaways
- Protect the smart zone by keeping system prompts lean and clearing context between tasks.
- Use a structured interview before planning to align business rules and edge cases with the agent.
- Turn alignment into a clear destination document with user stories and test criteria.
- Require vertical slices in the execution plan to guarantee end-to-end feedback from the first delivery.
- Keep humans in control of product and architecture decisions, reserving autonomy for well-defined execution.

---

## 🔗 Links & References
- [Original Talk — Matt Pocock (AI Engineer)](https://www.youtube.com/watch?v=-QFHIoCo-Ko)
- [Summary Video (PT-BR)](https://www.youtube.com/watch?v=34He6LAu7iU)
- [Extended Video (PT-BR)](https://www.youtube.com/watch?v=A_zOjqdZDSE)
