# God Class

> **Definição rápida:** Antipadrão de design em que uma única classe concentra responsabilidades, atributos e métodos em excesso, monopolizando a lógica do sistema.

## 📖 Explicação Aprofundada
Catalogada por Martin Fowler como *Large Class*, uma **God Class** apresenta **baixa coesão** (agrupa comportamentos sem relação clara) e **alto acoplamento** (acessa dados internos de muitas outras classes).

Na perspectiva de [Behavioral Code Analysis](../behavioral-code-analysis/README.md) e [Code Health](../code-health/README.md), *god classes* são ímãs de defeitos e conflitos de merge: como grande parte da lógica mora ali, múltiplos desenvolvedores ou agentes de IA acabam alterando o mesmo arquivo ao mesmo tempo. A correção envolve técnicas de [Refactoring](../refactoring/README.md) como *Extract Class* e *Move Method*.

## 🎬 Onde aparece nos vídeos
- [001 — AI-Friendly Code](../../topics/001-ai-friendly-code/README.md) — *Citada na análise da base Folly (Meta) como ponto de colisão entre dezenas de autores/agentes.*

## 🔗 Conceitos Relacionados
- [Code Health](../code-health/README.md)
- [Behavioral Code Analysis](../behavioral-code-analysis/README.md)
- [Refactoring](../refactoring/README.md)

## 📚 Fontes e Referências
- **[Autor]** *Software Design X-Rays* / *Code Health Biomarkers* — *Adam Tornhill*
- **[Canônico]** *Refactoring: Improving the Design of Existing Code* (seção *Large Class*) — *Martin Fowler & Kent Beck*
