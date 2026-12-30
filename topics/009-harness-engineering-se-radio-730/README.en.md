# Harness Engineering for AI Agents (Birgitta Boeckeler — SE Radio 730)

> **1-sentence summary:** How to design effective guides and sensors in an AI coding harness without over-configuring rules or giving up human accountability.

- 🎥 **Video (Summary - PT-BR):** [Watch on YouTube](https://www.youtube.com/watch?v=HnM7f_DRmnI)
- 🎬 **Video (Extended - PT-BR):** [Watch on YouTube](https://www.youtube.com/watch?v=oVD-Z0Pz8rE)
- 🌐 **Original Episode:** [SE Radio 730: Birgitta Boeckeler on Harness Engineering for AI Agents (IEEE Computer Society)](https://www.youtube.com/watch?v=aixBcj90lGU)
- 📰 **Substack:** *(coming soon)*
- 🗓️ **Published:** 2026-12-26
- 🏷️ **Tags:** `Harness Engineering`, `Birgitta Boeckeler`, `SE Radio`, `Quality`

---

## ⚡ TL;DR (Key Takeaways)
- **Start without excessive rules:** try the raw agent first before filling the repo with config files; prune old instructions as models improve.
- **Guides (before action):** normative/informative instructions (`AGENTS.md`, `CLAUDE.md`) and computational guides (like automated bulk [refactoring](../../concepts/refactoring/README.en.md)) raise first-try success.
- **Sensors (after action):** static analysis, unit tests, coverage, mutation testing, or clean-context reviewer subagents provide fast feedback before human review.
- **Readability still matters:** even when AI writes code, models make more mistakes in long functions and high cyclomatic complexity.
- **Accountability is human:** agents have no accountability; engineers must assess risk, review acceptance-level specs, and balance speed with stability.

---

## 📝 Full Article

### 1. What Harness Engineering Means in Practice
Speaking with Priyanka Raghavan on *Software Engineering Radio 730*, Birgitta Boeckeler defines a **[harness](../../concepts/agent-harness/README.en.md)** as everything wrapped around an LLM to orchestrate what we want it to do (system prompt, tools, and rules). Harness engineering is the practice of improving that structure—both for agent builders and for teams extending an off-the-shelf harness with repository context. She advises against heavy upfront configuration: test the base agent first and add rules only where real gaps appear.

### 2. Guides and Sensors
To structure an effective harness, Birgitta splits mechanisms into two groups:
- **Guides (preventive):** act before the model runs, such as `AGENTS.md` or `CLAUDE.md` (normative for conventions, informative for architecture) and deterministic bulk migration tools.
- **Sensors (corrective):** give immediate feedback after generation—from static analysis, tests, and mutation testing to a clean-context reviewer subagent.

She warns that models still produce long functions, high cyclomatic complexity, and hard-to-maintain boolean expressions. Keeping code clear and modular ([Code Health](../../concepts/code-health/README.en.md)) lowers risk for both humans and future AI edits.

### 3. Testing, Observability, and Human Accountability
When an agent writes both code and tests, green tests can simply validate the wrong behavior. Birgitta recommends reviewing higher-level specs (like acceptance tests with clear inputs and outputs) and deciding where each check runs (pre-commit, PR, CI, or periodic maintenance) based on cost and latency. Finally, machines have no accountability: the engineer's role shifts toward risk assessment, defining quality, and designing balanced feedback loops.

---

## 🎯 Practical Takeaways
- Start with the base agent without heavy customization to learn its real capabilities.
- Pair clear **guides** before execution with fast **sensors** after execution.
- Preserve simplicity, low complexity, and modularity to reduce risk in future AI edits.
- Validate functional correctness at the acceptance level instead of blindly trusting machine-written green tests.
- Keep human accountability anchored in stability metrics, not raw speed alone.

---

## 🔗 Links & References
- [Original Episode — SE Radio 730 (IEEE Computer Society)](https://www.youtube.com/watch?v=aixBcj90lGU)
- [Summary Video (PT-BR)](https://www.youtube.com/watch?v=HnM7f_DRmnI)
- [Extended Video (PT-BR)](https://www.youtube.com/watch?v=oVD-Z0Pz8rE)
