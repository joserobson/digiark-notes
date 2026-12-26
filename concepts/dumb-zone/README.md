# Dumb Zone (Zona Burra)

> **Definição rápida:** Termo popularizado por Dex Horthy (HumanLayer) para descrever a degradação severa do raciocínio de um LLM quando a janela de contexto ultrapassa ~40% a 60% de saturação.

## 📖 Explicação Aprofundada
Mesmo em modelos com janelas de contexto gigantes (200k a 1M de tokens), a atenção do modelo degrada conforme logs de terminal, saídas de ferramentas e arquivos irrelevantes se acumulam. Na **Dumb Zone**, o modelo sofre do problema *lost in the middle*, ignora instruções do sistema e passa a gerar gambiarras ou respostas bajuladoras.

Para evitar a Dumb Zone, práticas de [Context Engineering](../context-engineering/README.md) recomendam:
- Limpar o contexto entre tarefas ou usar [Ralph Loops](../ralph-loop/README.md) com sessões novas;
- Aplicar **compactação intencional** em arquivos Markdown (`progress.md`) antes de atingir ~40% da janela (~60k–100k tokens);
- Delegar buscas e explorações ruidosas a subagentes isolados.

## 🎬 Onde aparece nos vídeos
- [003 — The Great Loops Debate](../../topics/003-the-great-loops-debate/README.md) — *Dex Horthy aponta que a zona burra começa por volta de 100k tokens (evitando passar de 60k em problemas difíceis).*
- [004 — Agent Loop Engineering](../../topics/004-agent-loop-engineering/README.md) — *Relacionada ao fenômeno de context rot acima de 40% da janela.*
- [005 — Workflow for AI Coding](../../topics/005-workflow-for-ai-coding/README.md) — *Matt Pocock limpa o contexto antes de atingir a zona burra.*
- [006 — No Vibes Allowed](../../topics/006-no-vibes-allowed/README.md) — *Conceito central da palestra de Dex Horthy sobre Context Engineering.*

## 🔗 Conceitos Relacionados
- [Context Engineering](../context-engineering/README.md)
- [Ralph Loop](../ralph-loop/README.md)
- [Agent Harness](../agent-harness/README.md)

## 📚 Fontes e Referências
- **[Autor]** *12-Factor Agents* / *No Vibes Allowed* — *Dex Horthy (HumanLayer, 2025)*
- **[Relacionado]** *Context Rot* (pesquisas sobre degradação de atenção em janelas longas)
