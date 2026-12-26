# Agent Loop Engineering: A História Completa (ReAct → Context → Harness → Loops)

> **Resumo em 1 frase:** A evolução de 4 anos da engenharia de agentes (2022–2026): por que o loop central nunca mudou, mas tudo ao redor dele determinou o sucesso em produção.

- 🎥 **Vídeo (Resumo):** [Assistir no YouTube](https://www.youtube.com/watch?v=2Ec9y0BGHcA)
- 🎬 **Vídeo (Estendido):** [Assistir no YouTube](https://www.youtube.com/watch?v=CHdH3e74nJk)
- 🌐 **Palestra Original:** [Agent Loop Engineering • little five flower starfish](https://www.youtube.com/watch?v=2j6At1UBwV8)
- 📰 **Substack:** *(em breve)*
- 🗓️ **Publicado em:** 2026-12-25
- 🏷️ **Tags:** `ReAct`, `Context Engineering`, `Harness Engineering`, `Agentes`

---

## ⚡ TL;DR (Pontos principais)
- **O coração não mudou:** objetivo + ferramentas → resposta ou chamada de ferramenta → execução → retorno ao modelo. O que mudou radicalmente foi o entorno desse loop.
- **2022–2023 (ReAct → AutoGPT):** ideias pioneiras falhavam por falta de verificadores externos e critérios de parada; o *function calling* em JSON (jun/2023) trouxe o primeiro grande conserto.
- **2024–2025 (MCP & Context Engineering):** benchmarks revelaram baixa confiabilidade em execuções repetidas; o foco migrou para evitar a *dumb zone* (>40% da janela), manter prefixos estáveis para cache de KV e salvar estado em Markdown.
- **2026 (Harness & Loop Engineering):** "o *harness* dirige, os agentes executam" — separar planejador, gerador e avaliador com navegador real transforma protótipos quebrados em apps funcionais.

---

## 📝 Artigo Completo

### 1. Dos Primeiros Ingredientes à Explosão do AutoGPT (2021–2023)
Entre 2021 e 2022, WebGPT, projetos de robótica em ciclo fechado e *Chain of Thought* prepararam o terreno para o paper **[ReAct](../../concepts/react-pattern/README.md)** (out/2022), que uniu pensamento, ação e observação — mas já documentava o erro clássico de loops repetitivos. Em 2023, Toolformer, Reflexion, AutoGPT e BabyAGI geraram enorme entusiasmo, mas falhavam em tarefas reais porque o modelo criava subtarefas sem verificador externo nem critério de parada. Em junho de 2023, o *function calling* da OpenAI substituiu regex frágeis por JSON estruturado.

### 2. Workflows Agênticos, Benchmarks e Minimalismo (2024–2025)
Em 2024, Andrew Ng popularizou workflows agênticos e Andrej Karpathy comparou o LLM ao kernel de um novo SO cuja RAM é a janela de contexto. Benchmarks como SWE-Bench, WebArena, OSWorld e Tau-Bench expuseram baixa confiabilidade, enquanto estudos de interface agente-computador mostraram que limitar saídas de busca e executar código Python aumentava o sucesso. Entre o fim de 2024 e 2025, a Anthropic lançou o [MCP](../../concepts/mcp/README.md) e o guia *Building Effective Agents*, pregando minimalismo (como no Claude Code).

### 3. Context Engineering, Harness Engineering e Loops (2025–2026)
Em meados de 2025, pesquisas sobre *context rot* em 18 modelos levaram à [engenharia de contexto](../../concepts/context-engineering/README.md): evitar a *[dumb zone](../../concepts/dumb-zone/README.md)* (>40%), aplicar compactação intencional, persistir estado em Markdown e estabilizar o prefixo para cache de KV (destacado pela Manus). Em fevereiro de 2026, impulsionados pelo [Ralph Wiggum](../../concepts/ralph-loop/README.md) de Geoffrey Huntley, Mitchell Hashimoto e a OpenAI consolidaram o **[Harness Engineering](../../concepts/agent-harness/README.md)**: loop, `AGENTS.md`, sandbox, permissões, testes, linters e verificadores. Estudos da Anthropic mostraram que separar planejador, gerador e avaliador com navegador real transformava um protótipo quebrado de US$ 9 em uma aplicação jogável. Nos capítulos finais, a engenharia de loops coloca o humano como arquiteto de gatilhos, objetivos mensuráveis e tetos de custo.

---

## 🎯 Destaques Práticos
- Comece com um loop simples e poucas ferramentas bem desenhadas.
- Trate o contexto como um orçamento limitado, mantendo o prefixo estável para cache e o estado em arquivos.
- Projete ferramentas pensadas para o agente, com saídas enxutas e erros claros.
- Nunca use o mesmo modelo que gerou o código como único verificador.
- Defina condições de parada verificáveis por máquina e teto de orçamento.
- Esteja pronto para remover peças do seu *harness* sempre que novos modelos absorverem aquela capacidade.

---

## 🔗 Links e Referências
- [Palestra Original — little five flower starfish](https://www.youtube.com/watch?v=2j6At1UBwV8)
- [Vídeo Resumo (PT-BR)](https://www.youtube.com/watch?v=2Ec9y0BGHcA)
- [Vídeo Estendido (PT-BR)](https://www.youtube.com/watch?v=CHdH3e74nJk)
