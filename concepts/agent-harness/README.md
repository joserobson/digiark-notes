# Agent Harness

> **Definição rápida:** Toda a infraestrutura determinística ao redor de um LLM — loop de execução, ferramentas, guardrails, permissões, gerenciamento de contexto e verificadores — que o transforma em um agente funcional.

## 📖 Explicação Aprofundada
Um modelo de linguagem sozinho apenas gera texto. O **Agent Harness** é o "chassi" que dirige a execução: ele fornece ferramentas (ler/escrever arquivos, rodar bash), impõe limites de passos e orçamento, pede confirmação humana para ações destrutivas e aplica [Context Engineering](../context-engineering/README.md).

Como mostrou Tejas Kumar (IBM), dividir uma tarefa longa de 120 passos em fases isoladas dentro do *harness* (`run_phase`) elevou a taxa de sucesso de **29% para 85%**, permitindo inclusive rodar exatamente o mesmo agente offline com outro modelo.

## 🎬 Onde aparece nos vídeos
- [004 — Agent Loop Engineering](../../topics/004-agent-loop-engineering/README.md) — *Consolidação do Harness Engineering em 2026 ("o harness dirige, os agentes executam").*
- [007 — Coding Agent Harness](../../topics/007-coding-agent-harness/README.md) — *Construção prática de um harness completo em TypeScript do zero por Tejas Kumar.*
- [009 — Engenharia de Harness para Agentes de IA](../../topics/009-harness-engineering-se-radio-730/README.md) — *Birgitta Boeckeler estrutura o harness em guias (preventivos) e sensores (corretivos).*
- [010 — State of Play: AI Coding Assistants](../../topics/010-state-of-play-ai-coding-assistants/README.md) — *Distinção entre ferramentas computacionais e inferenciais no harness.*
- [011 — The Engineering of AI Agents (InfoQ)](../../topics/011-engineering-ai-agents-infoq/README.md) — *Linters customizados, Dependency Cruiser e mensagens orientadas ao agente para conter entropia.*

## 🔗 Conceitos Relacionados
- [Context Engineering](../context-engineering/README.md)
- [Ralph Loop](../ralph-loop/README.md)
- [MCP (Model Context Protocol)](../mcp/README.md)

## 📚 Fontes e Referências
- **[Autor]** *Build a Coding Agent Harness From an Empty Loop* (AI Engineer, 2026) — *Tejas Kumar, IBM*
- **[Relacionado]** [Building Effective Agents](https://www.anthropic.com/engineering/building-effective-agents) — *Anthropic, 2024*
