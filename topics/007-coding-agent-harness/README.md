# Build a Coding Agent Harness From an Empty Loop (Tejas Kumar, IBM)

> **Resumo em 1 frase:** Workshop prático construindo um *harness* completo em TypeScript do zero — ferramentas, guardrails, cache de prompt, fases com contexto limpo e execução offline com Granite 4.

- 🎥 **Vídeo (Resumo):** [Assistir no YouTube](https://www.youtube.com/watch?v=eCoNFZ4zUnQ)
- 🎬 **Vídeo (Estendido):** [Assistir no YouTube](https://www.youtube.com/watch?v=ZhtdPD0XwVA)
- 🌐 **Palestra Original:** [Tejas Kumar, IBM • AI Engineer](https://www.youtube.com/watch?v=hUCn9ZnXujQ)
- 📰 **Substack:** *(em breve)*
- 🗓️ **Publicado em:** 2026-12-25
- 🏷️ **Tags:** `Harness Engineering`, `IBM`, `Coding Agents`, `Guardrails`

---

## ⚡ TL;DR (Pontos principais)
- **O modelo só gera texto:** toda a inteligência operacional de ferramentas como Claude Code, Codex ou Cursor vem do *harness* (ferramentas, primitivas de contexto e guardrails).
- **Guardrails contra destruição e gastos:** limite rígido de passos (ex.: 25) e tokens (ex.: 300k), além de confirmação humana antes de comandos destrutivos como `bash` ou escrita.
- **Economia real com contexto e cache:** truncar saídas gigantes, compactar aos 90k tokens (antes da barreira de 100k onde o preço sobe 5x) e usar cache efêmero de prompt reduziu o custo em 2–3x.
- **Fases em longo horizonte + portabilidade:** dividir uma tarefa de 120 passos em 10 fases de 12 passos com `run_phase` (contexto limpo) elevou o sucesso de **29% para 85%**, e o mesmo *harness* rodou offline com Granite 4 via Ollama.

---

## 📝 Artigo Completo

### 1. Do Loop Vazio às Ferramentas Escaláveis
Tejas Kumar (IBM, agente *Bob* e modelos *Granite*) parte de um loop de 10 linhas em TypeScript com a API Haiku da Anthropic. Separando o loop externo do *[harness](../../concepts/agent-harness/README.md)* do loop interno do agente, ele evolui para um array escalável de ferramentas (ler arquivos, listar diretórios, escrever arquivos e rodar bash) com nome, descrição e esquema de argumentos.

### 2. Guardrails e Controle de Contexto
Ao demonstrar que um agente sem freios apaga todo o repositório se solicitado, Tejas adiciona um orçamento máximo (25 passos e 300k tokens) e portões de confirmação humana. Em seguida, cria um módulo de [contexto](../../concepts/context-engineering/README.md) com três proteções: truncamento de saídas grandes (como lockfiles), compactação automática aos 90k tokens (evitando o salto de 5x no preço acima de 100k) e cache efêmero de prompt, reduzindo o custo em 2–3x.

### 3. Tarefas Longas em Fases e Execução Offline
Em experimentos internos, uma tarefa de 120 passos em conversa única teve apenas **29% de sucesso**; dividida em 10 fases de 12 passos via `run_phase` (subagente com contexto limpo devolvendo apenas uma nota resumida), o sucesso saltou para **85%**. Por fim, Tejas desconecta a internet e roda exatamente o mesmo *harness* offline com o modelo Granite 4 da IBM via Ollama.

---

## 🎯 Destaques Práticos
- O modelo apenas gera linguagem; é o *harness* que fornece ferramentas, gerencia o contexto e garante segurança.
- Proteja suas execuções com limites rígidos de passos, orçamento de tokens e confirmação humana para comandos destrutivos.
- Use cache de prompt, truncamento de saídas e compactação antes dos limites de preço para manter o custo sob controle.
- Divida tarefas longas em fases com contexto limpo para elevar drasticamente a taxa de sucesso.
- Construa seu *harness* de forma desacoplada para poder trocar de modelo ou rodar localmente quando necessário.

---

## 🔗 Links e Referências
- [Palestra Original — Tejas Kumar, IBM (AI Engineer)](https://www.youtube.com/watch?v=hUCn9ZnXujQ)
- [Vídeo Resumo (PT-BR)](https://www.youtube.com/watch?v=eCoNFZ4zUnQ)
- [Vídeo Estendido (PT-BR)](https://www.youtube.com/watch?v=ZhtdPD0XwVA)
