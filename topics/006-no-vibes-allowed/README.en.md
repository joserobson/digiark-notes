# No Vibes Allowed: Solving Hard Problems in Complex Codebases

> **1-sentence summary:** How HumanLayer achieved 2–3x delivery in legacy systems using *Research → Plan → Implement*, context-focused subagents, and intentional compaction below 40%.

- 🎥 **Video (Summary - PT-BR):** [Watch on YouTube](https://www.youtube.com/watch?v=Kqsjocc788E)
- 🎬 **Video (Extended - PT-BR):** [Watch on YouTube](https://www.youtube.com/watch?v=2wJb94qZ_kw)
- 🌐 **Original Talk:** [Dex Horthy, HumanLayer • AI Engineer](https://www.youtube.com/watch?v=rmvDxxNubIg)
- 📰 **Substack:** *(coming soon)*
- 🗓️ **Published:** 2026-12-25
- 🏷️ **Tags:** `HumanLayer`, `Context Engineering`, `Legacy`, `Subagents`

---

## ⚡ TL;DR (Key Takeaways)
- **The 40% *dumb zone*:** in a ~168k-token window, quality drops past ~40% occupancy; context failure severity is: incorrect info > missing info > excess noise.
- **Subagents are for context, not job titles:** don't create "frontend" or "QA" agents; fork a clean window to read heavy files and return only a concise synthesis.
- **Intentional compaction + *Research → Plan → Implement*:** consolidate findings (with file paths and line numbers) into Markdown, review, and restart in a clean window.
- **Human leverage at review time:** one bad line in research pollutes the plan, and one bad line in the plan generates 100 bad lines of code—review research and plans before implementing.

---

## 📝 Full Article

### 1. Why Agents Fail in Legacy Systems
Dex Horthy shares how his 3-person team spent 8 weeks restructuring their agent workflow, reaching 2–3x delivery in complex legacy codebases. Surveys of 100k devs show AI speeds up greenfield projects, but in legacy systems naive usage (pushing the same thread until context overflows with negative trajectories and huge MCP JSON dumps) creates rework.

### 2. Dumb Zone, Subagents, and Intentional Compaction
To stay in the smart zone (<40% of ~168k tokens, avoiding the [dumb zone](../../concepts/dumb-zone/README.en.md)), HumanLayer uses [Context Engineering](../../concepts/context-engineering/README.en.md) with **context-focused subagents** (reading whole files in isolation and returning only where relevant code lives) and **intentional compaction** (saving paths and line numbers to Markdown and restarting clean). This powers **Research → Plan → Implement**, always mapping real code instead of stale docs.

### 3. Real Experiments, Mental Alignment, and Leadership
Dex shares real extremes: in a 300k-line Rust codebase, he landed a CTO-approved fix overnight and 35k lines in a 7-hour Saturday; yet removing Hadoop in old Java stalled and forced a return to the whiteboard. Critiquing the "semantic diffusion" of *spec-driven development*, he champions **mental alignment**: tech leads review research and plans before code, and attach agent threads to PRs (like Mitchell Hashimoto).

---

## 🎯 Practical Takeaways
- Avoid the dumb zone by keeping context lean and restarting sessions with intentional Markdown compaction.
- Use subagents exclusively to isolate heavy reads and return precise syntheses.
- Prefer on-demand compressed context from real code over static docs that rot quickly.
- Review research and plans before implementing—that is where mental alignment and architectural quality live.
- Calibrate process rigor to task size, remembering real mastery comes from repeated practice with one primary tool.

---

## 🔗 Links & References
- [Original Talk — Dex Horthy, HumanLayer (AI Engineer)](https://www.youtube.com/watch?v=rmvDxxNubIg)
- [Summary Video (PT-BR)](https://www.youtube.com/watch?v=Kqsjocc788E)
- [Extended Video (PT-BR)](https://www.youtube.com/watch?v=2wJb94qZ_kw)
