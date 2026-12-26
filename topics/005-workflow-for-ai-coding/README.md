# Full Walkthrough: Workflow para AI Coding (Matt Pocock)

> **Resumo em 1 frase:** Workshop prático de 2 horas mostrando como ir de uma ideia de produto até a execução com agentes usando entrevista *Grill Me*, PRD e fatias verticais.

- 🎥 **Vídeo (Resumo):** [Assistir no YouTube](https://www.youtube.com/watch?v=qr3DFs6noK0)
- 🎬 **Vídeo (Estendido):** [Assistir no YouTube](https://www.youtube.com/watch?v=HI3Vml7Nzhk)
- 🌐 **Palestra Original:** [Matt Pocock • AI Engineer](https://www.youtube.com/watch?v=-QFHIoCo-Ko)
- 📰 **Substack:** *(em breve)*
- 🗓️ **Publicado em:** 2026-12-25
- 🏷️ **Tags:** `AI Coding`, `TDD`, `Workflow`, `Matt Pocock`

---

## ⚡ TL;DR (Pontos principais)
- **Proteja a zona inteligente:** por volta de 40% da janela (~100 mil tokens), o raciocínio degrada; Matt prefere limpar o contexto e recomeçar com um plano claro em vez de compactar sessões longas.
- **Skill *Grill Me* antes do código:** o agente explora o repositório em um subagente isolado e entrevista o humano uma pergunta por vez para alinhar regras de negócio e casos extremos.
- **PRD como documento de destino:** consolida problema, 18 histórias de usuário, decisões de implementação, módulos afetados e estratégia de testes.
- **Fatias verticais (balas traçantes):** evite planos horizontais (todo o banco → todo o serviço → UI); exija entregas ponta a ponta testáveis desde a primeira tarefa.

---

## 📝 Artigo Completo

### 1. Duas Limitações Estruturais dos LLMs
Matt Pocock inicia explicando a divisão entre zona inteligente e [zona burra](../../concepts/dumb-zone/README.md) (~40% ou ~100 mil tokens, mesmo em janelas de 1M) e o efeito "Amnésia" (modelos não mantêm memória entre sessões limpas e retornam ao prompt de sistema). Por isso, ele mantém o prompt de sistema mínimo e limpa o contexto entre tarefas.

### 2. Da Demanda Real ao PRD via *Grill Me*
Usando uma plataforma de cursos em TypeScript e um pedido da cliente Sarah Chen por gamificação, Matt critica gerar código direto de especificações ignorando o código-fonte. Ele invoca a skill **Grill Me**: um subagente mapeia o repositório sem poluir o contexto principal e o agente faz perguntas sequenciais com recomendações técnicas (ex.: evitar pontos por visualização de vídeo fácil de manipular, retroatividade e curva de níveis). Essa fase exige humano no loop. Ao final, gera-se um PRD com 18 histórias de usuário e critérios de teste.

### 3. Kanban Local e Fatias Verticais
Ao quebrar o PRD em um quadro Kanban local com dependências, a IA tende a planejar em camadas horizontais. Matt corrige o agente exigindo **[fatias verticais](../../concepts/vertical-slices/README.md)** (*balas traçantes*): a primeira tarefa já inclui mudança mínima no banco, serviço e exibição no painel do aluno, garantindo feedback imediato para delegar as próximas tarefas a agentes autônomos. Nas perguntas finais, ele reforça: entenda sua própria pilha de planejamento, lembre que bases ruins geram agentes ruins e mantenha tarefas de código perto de 100 mil tokens.

---

## 🎯 Destaques Práticos
- Proteja a zona inteligente mantendo prompts de sistema enxutos e limpando o contexto entre tarefas.
- Use uma entrevista estruturada antes de planejar para alinhar regras de negócio e casos extremos com o agente.
- Transforme o alinhamento em um documento de destino claro com histórias de usuário e critérios de teste.
- Exija fatias verticais no plano de execução para garantir feedback de ponta a ponta desde a primeira entrega.
- Mantenha o humano no controle das decisões de produto e arquitetura, usando autonomia apenas na execução bem definida.

---

## 🔗 Links e Referências
- [Palestra Original — Matt Pocock (AI Engineer)](https://www.youtube.com/watch?v=-QFHIoCo-Ko)
- [Vídeo Resumo (PT-BR)](https://www.youtube.com/watch?v=qr3DFs6noK0)
- [Vídeo Estendido (PT-BR)](https://www.youtube.com/watch?v=HI3Vml7Nzhk)
