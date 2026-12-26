# Build a Coding Agent Harness From an Empty Loop (Tejas Kumar, IBM)

> **Resumo em 1 frase:** Como construir o *harness* de um agente de programação a partir dos primeiros princípios — ferramentas, permissões e controle de contexto.

- 🎥 **Vídeo (Resumo):** [Assistir no YouTube](https://www.youtube.com/watch?v=7sLbhU4z6FQ)
- 🎬 **Vídeo (Estendido):** [Assistir no YouTube](https://www.youtube.com/watch?v=IikKAHpG1rI)
- 🌐 **Palestra Original:** [Tejas Kumar, IBM • AI Engineer](https://www.youtube.com/watch?v=hUCn9ZnXujQ)
- 📰 **Substack:** *(em breve)*
- 🗓️ **Publicado em:** 2026-12-25
- 🏷️ **Tags:** `Harness Engineering`, `IBM`, `Coding Agents`, `Guardrails`

---

## ⚡ TL;DR (Pontos principais)
- **Por que *harness* importa:** em escala corporativa (bilhões de dólares em tokens), cada decisão sobre o que entra no contexto e como ferramentas retornam dados tem impacto financeiro e técnico enorme.
- **Camada 1 — Loop + Ferramentas:** comece de um loop vazio e adicione funções com contratos claros (listar diretórios, ler trechos, editar arquivos, rodar comandos).
- **Camada 2 — Permissões e Guardrails:** ações sensíveis ou destrutivas precisam exigir confirmação ou rodar em ambiente controlado.
- **Camada 3 — Gerenciamento de Contexto:** filtre e resuma saídas em vez de despejar arquivos inteiros ou logs gigantes na conversa.

---

## 📝 Artigo Completo

### 1. Dos Primeiros Princípios ao Agente Real
Tejas Kumar (IBM, projetos como o agente *Bob* e modelos *Granite*) mostra como transformar um loop básico de mensagens em um agente capaz de operar com segurança em um repositório.

### 2. Ferramentas com Contratos Claros
Em vez de ferramentas genéricas ou verbosas, o agente recebe funções enxutas para ler trechos específicos, aplicar edições e executar comandos.

### 3. Permissões, Guardrails e Controle de Contexto
Antes de dar acesso de escrita ou terminal, o *harness* impõe permissões explícitas e controla o tamanho das saídas retornadas ao modelo, mantendo o agente rápido, preciso e econômico.

---

## 🎯 Destaques Práticos
1. Comece de um loop simples e adicione ferramentas com contratos claros.
2. Implemente **permissões explícitas** antes de dar acesso de escrita ou terminal ao agente.
3. **Controle o tamanho das saídas** das ferramentas para economizar tokens e preservar o raciocínio.

---

## 🔗 Links e Referências
- [Palestra Original — Tejas Kumar, IBM (AI Engineer)](https://www.youtube.com/watch?v=hUCn9ZnXujQ)
- [Vídeo Resumo em Português (Digiark)](https://www.youtube.com/watch?v=7sLbhU4z6FQ)
- [Vídeo Estendido em Português (Digiark)](https://www.youtube.com/watch?v=IikKAHpG1rI)
