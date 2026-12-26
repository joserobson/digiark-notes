# ReAct (Reasoning + Acting)

> **Definição rápida:** Paradigma de execução para LLMs publicado em 2022 que intercala raciocínio em linguagem natural (*Thought*), chamadas de ferramentas (*Action*) e leitura de resultados (*Observation*).

## 📖 Explicação Aprofundada
Antes do **ReAct**, modelos ou apenas raciocinavam internamente (*Chain-of-Thought*, propenso a alucinações) ou apenas executavam ações sem planejamento explícito. Ao alternar `Thought → Action → Observation` em ciclo, o modelo consegue consultar fontes externas, corrigir planos diante de erros e deixar um rastro auditável do seu raciocínio.

Esse ciclo simples formou a base de todos os loops de agentes modernos, evoluindo depois para *function calling* estruturado em JSON e [Agent Harnesses](../agent-harness/README.md).

## 🎬 Onde aparece nos vídeos
- [004 — Agent Loop Engineering](../../topics/004-agent-loop-engineering/README.md) — *Apresentado como o ponto de partida de 2022 que originou a arquitetura dos loops atuais.*

## 🔗 Conceitos Relacionados
- [Agent Harness](../agent-harness/README.md)
- [Context Engineering](../context-engineering/README.md)

## 📚 Fontes e Referências
- **[Canônico]** *ReAct: Synergizing Reasoning and Acting in Language Models* (`arXiv:2210.03629`, ICLR) — *Shunyu Yao et al., Princeton & Google Research, 2022*
