# Context Engineering (Engenharia de Contexto)

> **Definição rápida:** Disciplina de gerenciar dinamicamente tudo o que entra na janela de contexto de um LLM (instruções, ferramentas, estado, memória e saídas) para maximizar a qualidade do próximo passo.

## 📖 Explicação Aprofundada
Andrej Karpathy popularizou a analogia em que o LLM é a CPU de um novo sistema operacional e a janela de contexto é a **memória RAM**. Já Dex Horthy (HumanLayer), no *12-Factor Agents* (Fator 3: *Own Your Context Window*), formalizou a **Context Engineering** como o fator decisivo para agentes em produção.

Em vez de depender de prompts estáticos, a engenharia de contexto envolve:
- Evitar a [Dumb Zone](../dumb-zone/README.md) mantendo o contexto enxuto;
- Truncar saídas ruidosas (como logs gigantes de testes que passaram);
- Estabilizar o prefixo do prompt para aproveitar o **cache de KV**;
- Persistir estado em arquivos externos (como `progress.md`) e isolar tarefas em subagentes.

## 🎬 Onde aparece nos vídeos
- [004 — Agent Loop Engineering](../../topics/004-agent-loop-engineering/README.md) — *Evolução histórica do Prompt Engineering para Context Engineering (2024–2025).*
- [006 — No Vibes Allowed](../../topics/006-no-vibes-allowed/README.md) — *Aplicação prática de pesquisa, planejamento e compactação intencional por Dex Horthy.*
- [007 — Coding Agent Harness](../../topics/007-coding-agent-harness/README.md) — *Truncamento, compactação aos 90k tokens e cache efêmero de prompt.*

## 🔗 Conceitos Relacionados
- [Dumb Zone](../dumb-zone/README.md)
- [Agent Harness](../agent-harness/README.md)
- [Ralph Loop](../ralph-loop/README.md)

## 📚 Fontes e Referências
- **[Autor]** [12-Factor Agents (Factor 3: Own Your Context Window)](https://github.com/humanlayer/12-factor-agents) — *Dex Horthy / HumanLayer, 2025*
- **[Relacionado]** *Context Engineering* ("filling the context window with just the right information for the next step") — *Andrej Karpathy, 2025*
- **[Relacionado]** [Building Effective Agents](https://www.anthropic.com/engineering/building-effective-agents) — *Anthropic, 2024*
