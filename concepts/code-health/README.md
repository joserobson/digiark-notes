# Code Health

> **Definição rápida:** Métrica automatizada de **1,0 a 10,0** criada por Adam Tornhill (CodeScene) que avalia o quão fácil é para humanos e agentes de IA entenderem, manterem e evoluírem uma base de código.

## 📖 Explicação Aprofundada
Diferente de linters tradicionais que verificam apenas estilo ou sintaxe, o **Code Health** agrega mais de 25 biomarcadores estruturais e *design smells* ligados a gargalos reais de manutenção — como [God Classes](../god-class/README.md), funções excessivamente longas (*Brain Methods*), aninhamento profundo e duplicação de lógica.

Combinado com a [Behavioral Code Analysis](../behavioral-code-analysis/README.md), o Code Health prioriza a dívida técnica nos arquivos que realmente mudam com frequência (*hotspots*). Na era dos agentes de IA, o estudo *Code for Machines* mostra que, embora humanos consigam trabalhar com Code Health ~9,0, agentes de IA sofrem aumento de quase 60% na taxa de quebra de testes nesse nível — exigindo **Code Health ≥ 9,5** (idealmente **10**) para [refatoração](../refactoring/README.md) e evolução seguras.

## 🎬 Onde aparece nos vídeos
- [001 — AI-Friendly Code](../../topics/001-ai-friendly-code/README.md) — *Apresentado como pré-requisito para velocidade sustentável com agentes de IA e usado via MCP no experimento com Street Fighter 3.*

## 🔗 Conceitos Relacionados
- [Behavioral Code Analysis](../behavioral-code-analysis/README.md)
- [God Class](../god-class/README.md)
- [MCP (Model Context Protocol)](../mcp/README.md)
- [Refactoring](../refactoring/README.md)

## 📚 Fontes e Referências
- **[Autor]** *Code Red: The Business Impact of Code Quality* (`arXiv:2203.04374`) — *Adam Tornhill & Markus Borg, 2022*
- **[Autor]** *Code for Machines, Not Just Humans: Quantifying AI-Friendliness with Code Health Metrics* (FORGE / CodeScene) — *Adam Tornhill et al.*
- **[Autor]** [CodeScene Whitepapers Library](https://codescene.com/hubfs/whitepapers/) — *Adam Tornhill / CodeScene*
