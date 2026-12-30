# State of Play: AI Coding Assistants (Birgitta Böckeler — AI Native DevCon June 2026)

> **Resumo em 1 frase:** Uma visão panorâmica sobre modelos, *coding harnesses* (guias e sensores computacionais vs. inferenciais), custos reais da autonomia e como evitar a "rendição cognitiva".

- 🎥 **Vídeo (Resumo):** [Assistir no YouTube](https://www.youtube.com/watch?v=YDod8ZVQQpw)
- 🎬 **Vídeo (Estendido):** [Assistir no YouTube](https://www.youtube.com/watch?v=0qAoHLfZiWU)
- 🌐 **Palestra Original:** [Birgitta Böckeler • AI Native DevCon June 2026](https://youtu.be/tFffUnSq7VA)
- 📰 **Substack:** *(em breve)*
- 🗓️ **Publicado em:** 2026-12-29
- 🏷️ **Tags:** `Birgitta Böckeler`, `ThoughtWorks`, `Harness Engineering`, `State of Play`

---

## ⚡ TL;DR (Pontos principais)
- **Modelos são sem estado e têm atenção finita:** o *harness* reenvia o histórico a cada turno; encher a janela de contexto dilui a atenção ([Dumb Zone](../../concepts/dumb-zone/README.md)). Escolha o modelo pela complexidade, raio de impacto e incerteza — modelos menores locais (Qwen, Gemma 4) já resolvem scripts curtos.
- **Guias e Sensores (Computacionais vs. Inferenciais):** transforme erros recorrentes em regras determinísticas (linters, checagem de camadas, codemods como OpenRewrite) em vez de lotar prompts; deixe sensores inferenciais (revisão por IA) para ciclos periódicos de deriva técnica, não bloqueando o CI principal.
- **Custos reais da autonomia:** o avanço do *vibe coding* aos agentes em nuvem trouxe riscos de segurança (exigindo *sandboxing*), sinais negativos de estabilidade (DORA), dívida técnica rápida (ex.: mudança simples tocando 41 arquivos), crise de revisão e esgotamento cognitivo.
- **Matriz de risco para autonomia:** calibre a supervisão por **probabilidade de erro**, **impacto** e **detectabilidade**.
- **Evite a "rendição cognitiva":** não terceirize o pensamento crítico, a formação de juniores, o *sandboxing* ou a escolha consciente de modelos apenas por pressa ou volume de código.

---

## 📝 Artigo Completo

### 1. O Modelo: Sem Estado, Atenção Finita e Escolha Consciente
Encerrando a *AI Native DevCon June 2026*, Birgitta Böckeler (ThoughtWorks) propõe enxergar "a floresta por trás das árvores". Modelos não são mágica e são **sem estado**: cabe ao *[harness](../../concepts/agent-harness/README.md)* reenviar o histórico e otimizar cache. Como janelas maiores diluem a atenção, o segredo é escolher o modelo conforme complexidade, raio de impacto e necessidade de ferramentas — ela relata bons resultados com modelos locais menores (Qwen, Gemma 4) para utilitários curtos.

### 2. Coding Harness e Harness Engineering (Guias vs. Sensores)
Para Birgitta, *harness engineering* é **[engenharia de contexto](../../concepts/context-engineering/README.md)** aplicada a agentes de código (regras, skills, [MCP](../../concepts/mcp/README.md), subagentes e hooks). Ela organiza o ecossistema em:
- **Guias (preventivos):** convenções normativas, contexto de produto e instruções de fluxo antes da ação.
- **Sensores (corretivos):** feedback imediato para autocorreção antes da revisão humana.

A distinção-chave está entre ferramentas **computacionais** (linters, verificadores de arquitetura, codemods como OpenRewrite — rápidas e determinísticas) e **inferenciais** (um modelo julgando outro). Em vez de proibir `console.log` no prompt, crie uma regra de lint direcionando ao logger correto. Rode sensores determinísticos localmente/pré-commit, mantenha o CI livre de sensores inferenciais instáveis e use revisões inferenciais em ciclos periódicos de manutenção.

### 3. Custos da Autonomia, Risco e "Rendição Cognitiva"
A evolução do autocomplete para agentes em segundo plano e enxames trouxe efeitos de segunda ordem: vazamento de segredos, queda de estabilidade, dívida técnica acelerada, contas altas de tokens, crise de revisão e gargalos de fluxo. Para decidir o nível de autonomia, avalie **probabilidade**, **impacto** e **detectabilidade** do erro. Por fim, Birgitta alerta contra a **rendição cognitiva** — abrir mão de pensar, ensinar juniores ou cuidar da segurança sob pressão por volume bruto de código.

---

## 🎯 Destaques Práticos
- Lembre-se de que modelos são sem estado e que janelas maiores reduzem a atenção.
- Escolha o modelo pela complexidade, raio de impacto e incerteza dos requisitos.
- Converta erros recorrentes em guias e sensores computacionais (lint, checagem de camadas, codemods).
- Mantenha sensores inferenciais fora do bloqueio principal do CI, usando-os em revisões periódicas.
- Calibre a autonomia do agente por probabilidade de erro, impacto e detectabilidade.
- Proteja o pensamento crítico, o *sandboxing* e a formação da equipe contra a rendição cognitiva.

---

## 🔗 Links e Referências
- [Palestra Original — Birgitta Böckeler (AI Native DevCon June 2026)](https://youtu.be/tFffUnSq7VA)
- [Vídeo Resumo (PT-BR)](https://www.youtube.com/watch?v=YDod8ZVQQpw)
- [Vídeo Estendido (PT-BR)](https://www.youtube.com/watch?v=0qAoHLfZiWU)
