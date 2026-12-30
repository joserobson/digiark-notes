# Engenharia de Harness para Agentes de IA (Birgitta Boeckeler — SE Radio 730)

> **Resumo em 1 frase:** Como projetar guias e sensores eficazes em um *harness* de programação com IA sem cair em excesso de regras nem abrir mão da responsabilidade humana.

- 🎥 **Vídeo (Resumo):** [Assistir no YouTube](https://www.youtube.com/watch?v=HnM7f_DRmnI)
- 🎬 **Vídeo (Estendido):** [Assistir no YouTube](https://www.youtube.com/watch?v=oVD-Z0Pz8rE)
- 🌐 **Palestra Original:** [SE Radio 730: Birgitta Boeckeler on Harness Engineering for AI Agents (IEEE Computer Society)](https://www.youtube.com/watch?v=aixBcj90lGU)
- 📰 **Substack:** *(em breve)*
- 🗓️ **Publicado em:** 2026-12-26
- 🏷️ **Tags:** `Harness Engineering`, `Birgitta Boeckeler`, `SE Radio`, `Qualidade`

---

## ⚡ TL;DR (Pontos principais)
- **Comece sem excesso de regras:** experimente o agente puro antes de encher o repositório de arquivos de configuração; instruções antigas devem ser podadas conforme os modelos evoluem.
- **Guias (antes da ação):** instruções normativas/informativas (`AGENTS.md`, `CLAUDE.md`) e guias computacionais (como [refatoração](../../concepts/refactoring/README.md) automática em massa) aumentam a chance de acerto na primeira tentativa.
- **Sensores (depois da ação):** análise estática, testes unitários, cobertura, análise de mutação ou subagentes revisores com contexto limpo dão feedback rápido antes da revisão humana.
- **Legibilidade continua essencial:** mesmo que a IA escreva código, modelos também erram mais diante de funções longas e alta complexidade ciclomática.
- **Accountability é humano:** agentes não têm responsabilidade; o engenheiro deve avaliar riscos, revisar especificações em nível de aceitação e equilibrar velocidade com estabilidade.

---

## 📝 Artigo Completo

### 1. O que é Harness Engineering na Prática
Em conversa com Priyanka Raghavan no *Software Engineering Radio 730*, Birgitta Boeckeler define um **[harness](../../concepts/agent-harness/README.md)** como tudo o que envolve um modelo de linguagem e orquestra o que queremos fazer com ele (prompt de sistema, ferramentas e regras). A engenharia de *harness* é a prática de melhorar essa estrutura — tanto para quem constrói o agente quanto para times que estendem um *harness* pronto com contexto do próprio repositório. Ela recomenda não começar com configurações pesadas: teste o agente puro primeiro e adicione regras apenas onde houver necessidade real.

### 2. Guias e Sensores
Para estruturar um *harness* eficiente, Birgitta divide os mecanismos em dois grupos:
- **Guias (preventivos):** atuam antes da ação do modelo, como `AGENTS.md` ou `CLAUDE.md` (normativos para convenções e informativos para arquitetura) e ferramentas determinísticas de migração em massa.
- **Sensores (corretivos):** fornecem feedback imediato após a geração — desde análise estática, testes e análise de mutação até um subagente revisor em janela limpa.

Ela alerta que modelos ainda produzem funções longas, alta complexidade ciclomática e expressões booleanas difíceis de manter. Manter código claro e modularizado ([Code Health](../../concepts/code-health/README.md)) reduz o risco tanto para humanos quanto para futuras edições da própria IA.

### 3. Testes, Observabilidade e Responsabilidade Humana
Quando o agente escreve o código e os testes ao mesmo tempo, testes verdes podem apenas validar um comportamento errado. Por isso, Birgitta recomenda revisar especificações em nível mais alto (como testes de aceitação com entradas e saídas claras) e decidir onde cada verificação roda (pré-commit, PR, CI ou manutenção periódica) conforme custo e tempo. Por fim, lembra que máquinas não têm *accountability*: o papel do engenheiro evolui para avaliação de risco, definição de qualidade e criação de mecanismos equilibrados.

---

## 🎯 Destaques Práticos
- Comece usando o agente sem customizações excessivas para entender sua capacidade real.
- Combine **guias** claros antes da execução com **sensores** rápidos depois da execução.
- Preserve simplicidade, baixa complexidade e modularidade para reduzir riscos em futuras edições por IA.
- Valide a correção funcional em nível de aceitação em vez de confiar cegamente em testes verdes gerados pela máquina.
- Mantenha a responsabilidade humana apoiada por métricas de estabilidade, não apenas velocidade bruta.

---

## 🔗 Links e Referências
- [Episódio Original — SE Radio 730 (IEEE Computer Society)](https://www.youtube.com/watch?v=aixBcj90lGU)
- [Vídeo Resumo (PT-BR)](https://www.youtube.com/watch?v=HnM7f_DRmnI)
- [Vídeo Estendido (PT-BR)](https://www.youtube.com/watch?v=oVD-Z0Pz8rE)
