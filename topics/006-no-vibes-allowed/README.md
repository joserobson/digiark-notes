# No Vibes Allowed: Resolvendo Problemas Difíceis em Codebases Complexas

> **Resumo em 1 frase:** Como a HumanLayer alcançou 2–3x mais entrega em sistemas legados usando *Research → Plan → Implement*, subagentes de contexto e compactação intencional abaixo de 40%.

- 🎥 **Vídeo (Resumo):** [Assistir no YouTube](https://www.youtube.com/watch?v=XEbV0CJFuUY)
- 🎬 **Vídeo (Estendido):** [Assistir no YouTube](https://www.youtube.com/watch?v=kBrVA83IL3Y)
- 🌐 **Palestra Original:** [Dex Horthy, HumanLayer • AI Engineer](https://www.youtube.com/watch?v=rmvDxxNubIg)
- 📰 **Substack:** *(em breve)*
- 🗓️ **Publicado em:** 2026-12-25
- 🏷️ **Tags:** `HumanLayer`, `Context Engineering`, `Legado`, `Subagentes`

---

## ⚡ TL;DR (Pontos principais)
- **A *dumb zone* dos 40%:** em uma janela de ~168 mil tokens, a qualidade cai acima de ~40% de ocupação; a ordem de gravidade no contexto é: informação incorreta > informação ausente > excesso de ruído.
- **Subagentes são para contexto, não cargos:** não crie agentes de "frontend" ou "QA"; use subagentes para bifurcar uma janela limpa, ler arquivos pesados e devolver apenas uma síntese enxuta.
- **Compactação intencional + *Research → Plan → Implement*:** consolide descobertas (com caminhos e linhas) em Markdown, revise e reinicie em janela limpa para planejar e implementar.
- **Alavancagem humana na revisão:** uma linha ruim na pesquisa contamina o plano, e uma linha ruim no plano gera 100 linhas ruins de código — revise pesquisa e plano antes da implementação.

---

## 📝 Artigo Completo

### 1. Por que Agentes Falham em Sistemas Legados
Dex Horthy relata como sua equipe de 3 pessoas passou 8 semanas reestruturando o fluxo com agentes, alcançando 2–3x de entrega em bases antigas. Pesquisas com 100 mil devs mostram que IA acelera projetos novos, mas em legados gera retrabalho quando usada de forma ingênua (insistindo na mesma conversa até o contexto estourar com trajetórias negativas e JSONs gigantes de MCP).

### 2. Zona Burra, Subagentes e Compactação Intencional
Para manter o agente na zona inteligente (<40% de ~168k tokens, evitando a [zona burra](../../concepts/dumb-zone/README.md)), a HumanLayer usa duas técnicas de [Context Engineering](../../concepts/context-engineering/README.md): **subagentes focados em contexto** (que leem arquivos inteiros isoladamente e devolvem só onde está o código relevante) e **compactação intencional** (salvar descobertas com caminhos e linhas em Markdown e reiniciar em janela limpa). Isso sustenta o fluxo **Pesquisar → Planejar → Implementar**, sempre mapeando o código real em vez de confiar em documentação desatualizada.

### 3. Casos Reais, Alinhamento Mental e Liderança
Dex mostra extremos reais: em 300 mil linhas de Rust, entregou uma correção aceita pelo CTO na manhã seguinte e 35 mil linhas em um sábado de 7 horas; já ao tentar remover Hadoop em Java antigo, o processo travou e exigiu voltar ao quadro branco. Criticando a "difusão semântica" do termo *spec-driven development*, ele defende o **alinhamento mental**: líderes técnicos revisam os documentos de pesquisa e planos antes do código, e anexam threads de agente nos PRs (como faz Mitchell Hashimoto).

---

## 🎯 Destaques Práticos
- Evite a zona burra mantendo o uso da janela de contexto enxuto e reiniciando sessões com compactação intencional em Markdown.
- Use subagentes exclusivamente para isolar leituras pesadas e devolver sínteses precisas.
- Prefira contexto comprimido sob demanda a partir do código real em vez de documentação estática que envelhece rápido.
- Revise pesquisa e plano antes de implementar, pois é ali que se garante alinhamento mental e qualidade arquitetural.
- Calibre o rigor do processo ao tamanho da tarefa, lembrando que domínio real vem da prática repetida com uma ferramenta principal.

---

## 🔗 Links e Referências
- [Palestra Original — Dex Horthy, HumanLayer (AI Engineer)](https://www.youtube.com/watch?v=rmvDxxNubIg)
- [Vídeo Resumo (PT-BR)](https://www.youtube.com/watch?v=XEbV0CJFuUY)
- [Vídeo Estendido (PT-BR)](https://www.youtube.com/watch?v=kBrVA83IL3Y)
