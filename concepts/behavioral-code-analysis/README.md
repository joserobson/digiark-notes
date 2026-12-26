# Behavioral Code Analysis

> **Definição rápida:** Prática criada por Adam Tornhill que analisa um sistema de software pela forma como ele **evolui ao longo do tempo** e como a **organização/autores interagem com ele**, usando dados do controle de versão (Git).

## 📖 Explicação Aprofundada
Enquanto a análise estática tradicional olha apenas para uma "fotografia" isolada do código, a **Behavioral Code Analysis** adiciona a dimensão temporal e humana. Inspirada em técnicas de psicologia forense, ela minera o histórico de commits para revelar:
- **Hotspots:** arquivos com baixa [Code Health](../code-health/README.md) que mudam com alta frequência — onde a dívida técnica realmente custa caro.
- **Acoplamento Lógico:** módulos que sempre mudam juntos no histórico, mesmo sem dependência explícita no código.
- **Colisões e Lei de Conway:** pontos como [God Classes](../god-class/README.md) onde dezenas de desenvolvedores ou agentes de IA editam o mesmo arquivo simultaneamente, gerando conflitos de merge e gargalos arquiteturais.

## 🎬 Onde aparece nos vídeos
- [001 — AI-Friendly Code](../../topics/001-ai-friendly-code/README.md) — *Usada para analisar a base Folly (Meta) e mostrar colisões de múltiplos autores/agentes em god classes.*

## 🔗 Conceitos Relacionados
- [Code Health](../code-health/README.md)
- [God Class](../god-class/README.md)
- [Refactoring](../refactoring/README.md)

## 📚 Fontes e Referências
- **[Autor]** *Your Code as a Crime Scene: Use Forensic Techniques to Arrest Defects, Bottlenecks, and Bad Design in Your Programs* — *Adam Tornhill (Pragmatic Bookshelf, 2015 / 2ª ed.)*
- **[Autor]** *Software Design X-Rays: Fix Technical Debt with Behavioral Code Analysis* — *Adam Tornhill (Pragmatic Bookshelf, 2018)*
