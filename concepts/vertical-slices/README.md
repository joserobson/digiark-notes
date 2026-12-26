# Vertical Slices (Fatias Verticais / Tracer Bullets)

> **Definição rápida:** Estratégia de planejamento que entrega funcionalidades em fatias finas de ponta a ponta (banco → serviço → interface + testes), evitando planos em camadas horizontais isoladas.

## 📖 Explicação Aprofundada
Quando planejam sozinhos, agentes de IA tendem a gerar planos horizontais ("primeiro todo o banco de dados, depois todos os serviços, depois toda a UI"), adiando a integração e o feedback real.

Matt Pocock e Kent Beck defendem **fatias verticais** (também chamadas de *tracer bullets* em *The Pragmatic Programmer*): cada tarefa já atravessa todas as camadas necessárias para produzir algo testável pelo usuário. Isso garante feedback imediato, reduz riscos de integração e preserva a [Optionality](../optionality/README.md) do sistema.

## 🎬 Onde aparece nos vídeos
- [002 — The Augmented Forest](../../topics/002-the-augmented-forest/README.md) — *Kent Beck recomenda pequenos passos verticais seguidos de refatoração e teste.*
- [005 — Workflow for AI Coding](../../topics/005-workflow-for-ai-coding/README.md) — *Matt Pocock corrige o plano do agente no Kanban exigindo fatias verticais (balas traçantes).*

## 🔗 Conceitos Relacionados
- [Optionality](../optionality/README.md)
- [Refactoring](../refactoring/README.md)

## 📚 Fontes e Referências
- **[Autor]** *Full Walkthrough: Workflow for AI Coding* — *Matt Pocock, AI Engineer*
- **[Relacionado]** *Extreme Programming Explained* — *Kent Beck*
- **[Canônico]** *The Pragmatic Programmer* (capítulo *Tracer Bullets*) — *Andrew Hunt & David Thomas*
