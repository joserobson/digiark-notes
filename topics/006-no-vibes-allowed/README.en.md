# No Vibes Allowed: Solving Hard Problems in Complex Codebases

> **1-sentence summary:** How the *Research → Plan → Implement* workflow and intentional compaction below 40% context eliminate AI *slop* in legacy systems.

- 🎥 **Video (Summary - PT-BR):** [Watch on YouTube](https://www.youtube.com/watch?v=Kqsjocc788E)
- 🎬 **Video (Extended - PT-BR):** [Watch on YouTube](https://www.youtube.com/watch?v=2wJb94qZ_kw)
- 🌐 **Original Talk:** [Dex Horthy, HumanLayer • AI Engineer](https://www.youtube.com/watch?v=rmvDxxNubIg)
- 📰 **Substack:** *(coming soon)*
- 🗓️ **Published:** 2026-12-25
- 🏷️ **Tags:** `HumanLayer`, `Context Engineering`, `Legacy`, `Subagents`

---

## ⚡ TL;DR (Key Takeaways)
- **The 40% *dumb zone*:** past ~40% context window usage, response quality drops sharply (made worse by MCPs dumping huge JSON payloads).
- **Don't argue in the same window:** repeatedly correcting an agent in one thread biases it to keep failing. Use **frequent intentional compaction**.
- ***Research → Plan → Implement*:**
  - **Research:** subagents inspect vertical slices and return only exact files and line numbers.
  - **Plan:** turns research into an explicit step-by-step plan with verification criteria.
  - **Implement:** any model executes with high precision on a clean, noise-free context.
- **Where to review:** a 1-line bug is cheap; a bad plan costs dozens of lines; bad research derails everything.

---

## 📝 Full Article

### 1. Why AI Struggles in Complex Codebases
LLMs have no persistent memory between calls. Accumulating corrections in a bloated window past 40% (*dumb zone*) degrades output into *slop*.

### 2. *Research → Plan → Implement*
1. **Research:** subagents isolate long reads and return exact file/line references.
2. **Plan:** aligns exact steps and verification criteria before touching code.
3. **Implement:** clean execution in a lean context.

### 3. Limits
For deep architectural problems (e.g., untangling legacy Java dependencies), teams still need to step back to the whiteboard—never outsource thinking.

---

## 🎯 Practical Takeaways
1. Keep context usage below **40%** via Markdown compaction.
2. Use **subagents** to isolate long searches and file reads.
3. Scale *Research → Plan → Implement* rigor to task size.
4. Focus human review on **research** and **planning**.

---

## 🔗 Links & References
- [Original Talk — Dex Horthy (AI Engineer)](https://www.youtube.com/watch?v=rmvDxxNubIg)
- [Summary Video in Portuguese (Digiark)](https://www.youtube.com/watch?v=Kqsjocc788E)
- [Extended Video in Portuguese (Digiark)](https://www.youtube.com/watch?v=2wJb94qZ_kw)
