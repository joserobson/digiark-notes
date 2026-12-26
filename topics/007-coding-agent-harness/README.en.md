# Build a Coding Agent Harness From an Empty Loop (Tejas Kumar, IBM)

> **1-sentence summary:** Building a coding agent harness from first principles—tools, permissions, and context budget control.

- 🎥 **Video (Summary - PT-BR):** [Watch on YouTube](https://www.youtube.com/watch?v=7sLbhU4z6FQ)
- 🎬 **Video (Extended - PT-BR):** [Watch on YouTube](https://www.youtube.com/watch?v=IikKAHpG1rI)
- 🌐 **Original Talk:** [Tejas Kumar, IBM • AI Engineer](https://www.youtube.com/watch?v=hUCn9ZnXujQ)
- 📰 **Substack:** *(coming soon)*
- 🗓️ **Published:** 2026-12-25
- 🏷️ **Tags:** `Harness Engineering`, `IBM`, `Coding Agents`, `Guardrails`

---

## ⚡ TL;DR (Key Takeaways)
- **Why harness engineering matters:** at enterprise scale, every decision about what enters context and how tools return data has massive cost and quality impact.
- **Layer 1 — Loop + Tools:** start from an empty loop and add functions with clear contracts (list dirs, read slices, edit files, run commands).
- **Layer 2 — Permissions & Guardrails:** sensitive or destructive actions must require confirmation or run in a controlled sandbox.
- **Layer 3 — Context Management:** filter and summarize outputs instead of dumping entire files or huge logs into the thread.

---

## 📝 Full Article

### 1. From First Principles to a Real Agent
Tejas Kumar (IBM, *Bob* coding agent & *Granite* models) walks through turning a bare message loop into a safe repository-operating agent.

### 2. Clean Tool Contracts
Lean, focused tools for reading specific line ranges, applying edits, and running terminal commands.

### 3. Permissions, Guardrails & Context Control
Explicit permission gates before write/terminal access, plus output-size control to save tokens and preserve reasoning quality.

---

## 🎯 Practical Takeaways
1. Start from a simple loop and add tools with clear contracts.
2. Implement **explicit permissions** before granting write or terminal access.
3. **Cap tool output sizes** to save tokens and protect reasoning quality.

---

## 🔗 Links & References
- [Original Talk — Tejas Kumar, IBM (AI Engineer)](https://www.youtube.com/watch?v=hUCn9ZnXujQ)
- [Summary Video in Portuguese (Digiark)](https://www.youtube.com/watch?v=7sLbhU4z6FQ)
- [Extended Video in Portuguese (Digiark)](https://www.youtube.com/watch?v=IikKAHpG1rI)
