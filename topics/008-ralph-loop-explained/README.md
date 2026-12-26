# Ralph Loop Explained: O Loop de Agente Mais Simples para o Claude Code

> **Resumo em 1 frase:** Como funciona o Ralph Loop — o ciclo minimalista que reenvia o mesmo prompt até a conclusão objetiva das tarefas com limite de iterações.

- 🎥 **Vídeo (Resumo):** [Assistir no YouTube](https://www.youtube.com/watch?v=S_QBJmFfeH4)
- 🎬 **Vídeo (Estendido):** [Assistir no YouTube](https://www.youtube.com/watch?v=PPL_OoiHHQ4)
- 🌐 **Palestra Original:** [The AI Toolbox • YouTube](https://www.youtube.com/watch?v=Ae2SG6du3G0)
- 📰 **Substack:** *(em breve)*
- 🗓️ **Publicado em:** 2026-12-26
- 🏷️ **Tags:** `Ralph Loop`, `Claude Code`, `Agentes de IA`, `Hooks`

---

## ⚡ TL;DR (Pontos principais)
- **A ideia central:** reenviar exatamente o mesmo prompt repetidas vezes até que todas as tarefas sejam concluídas ou atinja um limite definido.
- **Versão original (Geoffrey Huntley):** uma linha no terminal iniciando uma sessão limpa a cada iteração a partir de um arquivo `prompt.md`.
- **Plugin oficial da Anthropic:** adiciona um *hook* que intercepta o encerramento da sessão do Claude Code e devolve o mesmo prompt na mesma sessão.
- **Controle de custo:** configure sempre `max-iterations` (ex: 10) e uma palavra de parada (ex: `done`), acompanhando as primeiras iterações de perto.

---

## 📝 Artigo Completo

### 1. O que é o Ralph Loop
Criado por Geoffrey Huntley em julho de 2025, o Ralph Loop é a forma mais simples de rodar um agente em ciclo contínuo: você define uma lista de tarefas em `prompt.md` e um loop externo reenvia a instrução até a conclusão.

### 2. Plugin Oficial no Claude Code vs. Terminal
Enquanto a versão original inicia uma sessão limpa a cada volta, o plugin oficial mantido pela Anthropic usa um *hook* que intercepta a saída do Claude Code e reinjeta o mesmo prompt dentro da mesma sessão.

### 3. Limites, Custos e Boas Práticas
- Defina um **limite máximo de iterações** e uma **promessa de conclusão** (`done`).
- Acompanhe as **primeiras passagens** para cancelar cedo se o agente sair dos trilhos.
- Prefira usar em **projetos novos** (greenfield) em vez de bases legadas.

---

## 🎯 Destaques Práticos
1. O Ralph Loop automatiza a repetição de um mesmo prompt até a conclusão objetiva de uma lista de tarefas.
2. Sempre defina um limite máximo de iterações e uma condição clara de parada para evitar gastos excessivos.
3. Observe as primeiras passagens do agente para garantir que ele não esteja se desviando do objetivo.
4. Prefira aplicar essa técnica simples em projetos novos, onde o risco de quebrar código legado é menor.

---

## 🔗 Links e Referências
- [Palestra Original — The AI Toolbox](https://www.youtube.com/watch?v=Ae2SG6du3G0)
- [Vídeo Resumo em Português (Digiark)](https://www.youtube.com/watch?v=S_QBJmFfeH4)
- [Vídeo Estendido em Português (Digiark)](https://www.youtube.com/watch?v=PPL_OoiHHQ4)
