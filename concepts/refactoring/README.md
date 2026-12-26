# Refactoring (Refatoração)

> **Definição rápida:** Processo disciplinado de reestruturar a organização interna do código para torná-lo mais legível e manutenível, **sem alterar seu comportamento observável**.

## 📖 Explicação Aprofundada
Catalogada por Martin Fowler e Kent Beck, a **refatoração** transforma código complexo em design limpo por meio de passos pequenos e verificáveis (como *Extract Method*, *Extract Class* para quebrar [God Classes](../god-class/README.md) e remoção de duplicação).

Com agentes de IA, Adam Tornhill mostra que a **refatoração agêntica** só funciona em escala quando guiada por dois pilares: testes rígidos de regressão e feedback objetivo de [Code Health](../code-health/README.md) via [MCP](../mcp/README.md). Isso evita que o agente degrade a arquitetura ou introduza regressões silenciosas.

## 🎬 Onde aparece nos vídeos
- [001 — AI-Friendly Code](../../topics/001-ai-friendly-code/README.md) — *Aplicada no ciclo autocorretivo via MCP e na refatoração do código legado de Street Fighter 3.*

## 🔗 Conceitos Relacionados
- [Code Health](../code-health/README.md)
- [God Class](../god-class/README.md)
- [MCP (Model Context Protocol)](../mcp/README.md)

## 📚 Fontes e Referências
- **[Autor]** *AI-Ready Code / CodeHealth MCP* — *Adam Tornhill / CodeScene*
- **[Canônico]** *Refactoring: Improving the Design of Existing Code* — *Martin Fowler & Kent Beck*
