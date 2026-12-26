# Agent Loop Engineering: A História Completa (ReAct → Context → Harness → Loops)

> **Resumo em 1 frase:** A evolução de 4 anos da engenharia de agentes (2022–2026): por que o loop central nunca mudou, mas tudo ao redor dele determinou o sucesso em produção.

- 🎥 **Vídeo (Resumo):** [Assistir no YouTube](https://www.youtube.com/watch?v=8qIF7gsGhW4)
- 🎬 **Vídeo (Estendido):** [Assistir no YouTube](https://www.youtube.com/watch?v=lcquSjGgiFQ)
- 🌐 **Palestra Original:** [Agent Loop Engineering • little five flower starfish](https://www.youtube.com/watch?v=2j6At1UBwV8)
- 📰 **Substack:** *(em breve)*
- 🗓️ **Publicado em:** 2026-12-25
- 🏷️ **Tags:** `ReAct`, `Context Engineering`, `Harness Engineering`, `Agentes`

---

## ⚡ TL;DR (Pontos principais)
- **O coração não mudou:** objetivo + ferramentas → resposta ou chamada de ferramenta → execução → retorno ao modelo. O que evoluiu foi o entorno.
- **2022–2023 (ReAct & AutoGPT):** *Chain of Thought* e *ReAct* uniram pensamento e ação, mas agentes sem verificadores externos travavam em loops infinitos. O *function calling* em JSON trouxe estrutura.
- **2024–2025 (Workflows, MCP & Contexto):** Anthropic padronizou conexões com **MCP** e recomendou simplicidade. Pesquisas sobre *context rot* mostraram degradação acima de **40% da janela** (*dumb zone*), popularizando compactação e prefixos estáveis para cache de KV.
- **2026 (Harness & Loop Engineering):** *"o harness dirige, os agentes executam"* — combinando `AGENTS.md`, sandbox, testes, linters e avaliadores independentes com teto de orçamento.

---

## 📝 Artigo Completo

### 1. Dos primeiros ingredientes ao ReAct (2021–2022)
WebGPT, robótica em ciclo fechado e *Chain of Thought* prepararam o terreno para o paper **ReAct** (outubro/2022), que uniu pensamento, ação e observação — mas já evidenciou o problema clássico de loops repetitivos.

### 2. A explosão e os limites de 2023
Toolformer, Reflexion, AutoGPT e BabyAGI mostraram que modelos sem verificador externo não sabem quando parar. Em junho de 2023, o *function calling* em JSON substituiu regex frágeis.

### 3. Workflows, Benchmarks e MCP (2024–2025)
Andrew Ng popularizou workflows agênticos, Karpathy comparou o LLM ao kernel de um novo SO, e benchmarks (SWE-Bench, OSWorld) expuseram baixa confiabilidade. A Anthropic lançou o **MCP** e o guia *Building Effective Agents*, defendendo começar simples.

### 4. Engenharia de Contexto e Harness (2025–2026)
Com a descoberta do *context rot* (queda de performance acima de 40% da janela), surgiram a compactação em Markdown e o **Harness Engineering** (impulsionado pelo *Ralph Wiggum* de Geoffrey Huntley e consolidado por Mitchell Hashimoto e OpenAI): loop + memória (`AGENTS.md`) + sandbox + verificadores independentes.

---

## 🎯 Destaques Práticos
1. Comece com um loop simples e poucas ferramentas bem desenhadas.
2. Trate o contexto como orçamento limitado (prefixo estável para cache + estado em arquivos).
3. Nunca use o mesmo modelo que gerou o código como único verificador.
4. Defina condições de parada verificáveis por máquina e teto de orçamento.
5. Esteja pronto para remover peças do *harness* conforme os modelos evoluem.

---

## 🔗 Links e Referências
- [Palestra Original — Agent Loop Engineering](https://www.youtube.com/watch?v=2j6At1UBwV8)
- [Vídeo Resumo em Português (Digiark)](https://www.youtube.com/watch?v=8qIF7gsGhW4)
- [Vídeo Estendido em Português (Digiark)](https://www.youtube.com/watch?v=lcquSjGgiFQ)
