# Ralph Loop Explained: The Simplest Agent Loop for Claude Code (The AI Toolbox)

> **1-sentence summary:** How the Ralph Loop works—the simplest agent loop for Claude Code, its origin with Geoffrey Huntley, Anthropic's official plugin, and practical limits and safety practices.

- 🎥 **Video (Summary - PT-BR):** [Watch on YouTube](https://www.youtube.com/watch?v=nGb0jmF-tP0)
- 🎬 **Video (Extended - PT-BR):** [Watch on YouTube](https://www.youtube.com/watch?v=6SArQtwzXNo)
- 🌐 **Original Talk:** [The AI Toolbox • YouTube](https://www.youtube.com/watch?v=Ae2SG6du3G0)
- 📰 **Substack:** *(coming soon)*
- 🗓️ **Published:** 2026-12-26
- 🏷️ **Tags:** `Ralph Loop`, `Claude Code`, `Agent Loops`, `Anthropic`

---

## ⚡ TL;DR (Key Takeaways)
- **Core idea:** feed the exact same prompt to the agent repeatedly until all tasks are completed or a user-defined iteration limit is reached.
- **Origin (Geoffrey Huntley, Jul 2025):** named after Ralph Wiggum (The Simpsons), the original version is a one-liner in the terminal that starts a fresh session on every iteration.
- **Official Anthropic plugin:** uses a Claude Code hook that intercepts session exit and re-injects the same prompt within the same session.
- **Cost & safety control:** always set a max-iterations cap (e.g. 10), a completion promise word (e.g. `done`), and watch the first few iterations closely—avoiding existing/legacy codebases.

---

## 📝 Full Article

### 1. What Is the Ralph Loop
An agent is a model using tools in a loop until it completes a goal. In the practical example from the video, an empty folder is created with a `prompt.md` file containing three tasks for a new mug product page: research the product, write the page, and verify the result. Claude Code executes one task at a time and tracks progress in a plan file.

### 2. From Terminal One-Liner to Official Plugin
Created by Geoffrey Huntley in July 2025, the [Ralph Loop](../../concepts/ralph-loop/README.en.md) started as a simple external terminal loop launching a fresh agent each turn. Anthropic's official open-source plugin for Claude Code adds a hook that intercepts the model's attempt to exit and feeds the same prompt back into the same session.

### 3. Limits, Costs, and Practical Guardrails
Because each iteration consumes credits, setting a maximum iteration count and a completion keyword (such as `done`) is essential, along with using the cancel command if the loop drifts. Always verify plugin authorship before installing, as extensions can execute local code.

---

## 🎯 Practical Takeaways
- Automate repeating the same prompt until a task list reaches objective completion.
- Always set a maximum iteration limit and a clear stop condition to prevent runaway costs.
- Watch the first few iterations to ensure the agent stays on track.
- Prefer applying the Ralph Loop to greenfield projects where the risk of breaking legacy code is lower.

---

## 🔗 Links & References
- [Original Video — The AI Toolbox](https://www.youtube.com/watch?v=Ae2SG6du3G0)
- [Summary Video (PT-BR)](https://www.youtube.com/watch?v=nGb0jmF-tP0)
- [Extended Video (PT-BR)](https://www.youtube.com/watch?v=6SArQtwzXNo)
