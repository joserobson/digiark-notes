# The Engineering of AI Agents: Context, Harnessing, and Autonomy (InfoQ / QCon)

> **Resumo em 1 frase:** Como equilibrar engenharia de contexto (skills com carregamento progressivo e subagentes), *harnessing* determinístico e gestão de risco/segurança ("tríade letal") ao escalar a autonomia de agentes.

- 🎥 **Vídeo (Resumo):** [Assistir no YouTube](https://www.youtube.com/watch?v=UUXtCUDmUO4)
- 🎬 **Vídeo (Estendido):** [Assistir no YouTube](https://www.youtube.com/watch?v=71PLl6kvdcg)
- 🌐 **Palestra Original:** [InfoQ / QCon](https://youtu.be/_R83pFpUWyM)
- 📰 **Substack:** *(em breve)*
- 🗓️ **Publicado em:** 2026-12-30
- 🏷️ **Tags:** `InfoQ`, `QCon`, `Context Engineering`, `Harness Engineering`, `Segurança`

---

## ⚡ TL;DR (Pontos principais)
- **Skills com carregamento progressivo:** em vez de inflar a janela de contexto no início da sessão, modularize instruções em pastas (*skills*) para que o modelo carregue detalhes sob demanda — muitas vezes substituindo servidores [MCP](../../concepts/mcp/README.md) por CLIs e scripts locais mais simples.
- **Subagentes para preservar a sessão principal:** delegue pesquisas amplas e revisões a subagentes em contexto isolado, evitando a [Dumb Zone](../../concepts/dumb-zone/README.md).
- **Matriz de risco para autonomia:** calibre a supervisão por **probabilidade de erro**, **impacto** e **detectabilidade**; enxames de agentes funcionam melhor em problemas com especificação e testes rígidos (como compiladores).
- **Segurança e "tríade letal" (Simon Willison):** exposição a conteúdo não confiável + acesso a dados privados + comunicação externa cria risco grave de vazamento; *sandboxing* é obrigatório mesmo localmente.
- **Harness determinístico contra entropia:** combine IA com linters customizados e testes estruturais (ex.: *Dependency Cruiser*) cujas mensagens de erro ensinam o agente a [refatorar](../../concepts/refactoring/README.md) em vez de fazer gambiarras.

---

## 📝 Artigo Completo

### 1. Engenharia de Contexto: Skills e Subagentes
Retornando ao palco do QCon um ano após sua palestra sobre a transição do autocompletar para agentes, a palestrante organiza o amadurecimento da área em três pilares: **[engenharia de contexto](../../concepts/context-engineering/README.md)**, *harnessing* e gestão da autonomia. Para combater o inchaço inicial de arquivos como `AGENTS.md`, ela destaca as **skills** (popularizadas pela Anthropic): pastas modulares com carregamento progressivo em que o agente vê apenas uma descrição curta e carrega instruções e scripts sob demanda. Para preservar a janela principal, **subagentes** isolados fazem leituras pesadas e devolvem apenas resumos objetivos.

### 2. Autonomia, Custos e a "Tríade Letal"
Com agentes rodando no editor, na nuvem e em CI/CD, surgem desafios de ambiente e segurança. Para decidir quanta autonomia conceder, a palestrante propõe avaliar **probabilidade**, **impacto** e **detectabilidade**. Em segurança, alerta para injeção de prompt e a **tríade letal** descrita por Simon Willison (conteúdo não confiável + dados privados + comunicação externa), exigindo *sandboxing* rigoroso mesmo em máquinas locais. Em custos, fluxos agênticos completos podem escalar para centenas de dólares por dia se não forem monitorados.

### 3. Harnessing para Manutenibilidade de Longo Prazo
Para conter a entropia em bases mantidas por agentes, ela cita o uso de ferramentas determinísticas baseadas em CPU — como o *Dependency Cruiser* em TypeScript, linters customizados e codemods — com mensagens de erro enriquecidas que orientam o agente a corrigir a arquitetura. O desafio em aberto continua sendo construir **[harnesses](../../concepts/agent-harness/README.md)** igualmente sólidos para validar comportamento funcional real, sem sobrecarregar engenheiros com revisões simultâneas.

---

## 🎯 Destaques Práticos
- Use **skills** com carregamento progressivo para evitar encher a janela de contexto no início da sessão.
- Prefira scripts e CLIs locais quando forem mais simples que servidores MCP.
- Delegue pesquisas amplas e revisões a subagentes com contexto isolado.
- Avalie probabilidade, impacto e detectabilidade antes de reduzir a supervisão humana.
- Proteja ambientes locais e em nuvem com *sandboxing* contra injeção de prompt e a tríade letal.
- Adicione linters customizados e testes estruturais com mensagens orientadas ao agente para conter a entropia.

---

## 🔗 Links e Referências
- [Palestra Original — InfoQ / QCon](https://youtu.be/_R83pFpUWyM)
- [Vídeo Resumo (PT-BR)](https://www.youtube.com/watch?v=UUXtCUDmUO4)
- [Vídeo Estendido (PT-BR)](https://www.youtube.com/watch?v=71PLl6kvdcg)
