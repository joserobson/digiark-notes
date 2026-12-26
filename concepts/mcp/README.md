# MCP (Model Context Protocol)

> **Definição rápida:** Protocolo aberto padronizado pela Anthropic que permite conectar modelos e agentes de IA a fontes de dados e ferramentas externas de forma consistente.

## 📖 Explicação Aprofundada
O **MCP** funciona como uma interface padrão entre o agente de IA e o ambiente externo (repositórios, APIs, analisadores estáticos, bancos de dados). Em vez de cada ferramenta exigir uma integração customizada, um **servidor MCP** expõe ferramentas e contexto que qualquer cliente compatível consegue consumir.

No contexto de engenharia de software com IA, Adam Tornhill utiliza o **CodeHealth MCP** para dar ao agente feedback objetivo sobre a qualidade ([Code Health](../code-health/README.md)) do código que ele acabou de gerar, criando um ciclo de [refatoração](../refactoring/README.md) autocorretiva antes da revisão humana.

## 🎬 Onde aparece nos vídeos
- [001 — AI-Friendly Code](../../topics/001-ai-friendly-code/README.md) — *Usado como salvaguarda para conectar métricas de Code Health ao agente e guiar a refatoração de Street Fighter 3.*

## 🔗 Conceitos Relacionados
- [Code Health](../code-health/README.md)
- [Refactoring](../refactoring/README.md)

## 📚 Fontes e Referências
- **[Autor]** *CodeScene CodeHealth MCP* — *Adam Tornhill / CodeScene*
- **[Canônico]** [Model Context Protocol — Documentação Oficial](https://modelcontextprotocol.io/) — *Anthropic / MCP*
- **[Canônico]** [github.com/modelcontextprotocol](https://github.com/modelcontextprotocol) — *Especificação e SDKs Oficiais*
