# Ralph Loop Explained: The Simplest Agent Loop for Claude Code

> **1-sentence summary:** How the Ralph Loop works—the minimalist cycle that re-sends the same prompt until tasks are objectively done within a strict iteration cap.

- 🎥 **Video (Summary - PT-BR):** [Watch on YouTube](https://www.youtube.com/watch?v=nGb0jmF-tP0)
- 🎬 **Video (Extended - PT-BR):** [Watch on YouTube](https://www.youtube.com/watch?v=6SArQtwzXNo)
- 🌐 **Original Talk:** [The AI Toolbox • YouTube](https://www.youtube.com/watch?v=Ae2SG6du3G0)
- 📰 **Substack:** *(coming soon)*
- 🗓️ **Published:** 2026-12-26
- 🏷️ **Tags:** `Ralph Loop`, `Claude Code`, `AI Agents`, `Hooks`

---

## ⚡ TL;DR (Key Takeaways)
- **Core idea:** feed the exact same prompt repeatedly until all tasks are complete or a user-defined iteration limit is reached.
- **Original version (Geoffrey Huntley):** a one-liner in the terminal starting a fresh session per iteration from a `prompt.md` file.
- **Official Anthropic plugin:** adds a *hook* that intercepts Claude Code session exit and re-injects the same prompt in the same session.
- **Cost control:** always set `max-iterations` (e.g., 10) and a completion promise (e.g., `done`), watching the first few iterations closely.

---

## 📝 Full Article

### 1. What is the Ralph Loop
Created by Geoffrey Huntley in July 2025, the Ralph Loop is the simplest way to run a continuous agent: define tasks in `prompt.md` and let an external loop re-send the instruction until done.

### 2. Official Claude Code Plugin vs. Terminal
Whereas the original starts a clean session each turn, Anthropic's official open-source plugin uses a *hook* to intercept session exit and feed the prompt back into the same session.

### 3. Limits, Costs & Best Practices
- Set **max iterations** and a **completion promise** (`done`).
- Watch the **first few passes** to cancel early if it drifts.
- Prefer **greenfield projects** over existing legacy codebases.

---

## 🎯 Practical Takeaways
1. The Ralph Loop automates repeating a single prompt until a task list is objectively complete.
2. Always set a max-iterations cap and clear stop condition to avoid runaway costs.
3. Monitor the first few passes to ensure the agent stays on track.
4. Prefer applying this simple technique to new projects where legacy risk is low.

---

## 🔗 Links & References
- [Original Talk — The AI Toolbox](https://www.youtube.com/watch?v=Ae2SG6du3G0)
- [Summary Video in Portuguese (Digiark)](https://www.youtube.com/watch?v=nGb0jmF-tP0)
- [Extended Video in Portuguese (Digiark)](https://www.youtube.com/watch?v=6SArQtwzXNo)
