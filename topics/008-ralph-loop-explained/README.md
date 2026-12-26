# Ralph Loop Explained: The Simplest Agent Loop for Claude Code (The AI Toolbox)

> **Resumo em 1 frase:** Como funciona o Ralph Loop — o ciclo de agente mais simples para o Claude Code, sua origem com Geoffrey Huntley, o plugin oficial da Anthropic e boas práticas de limites e segurança.

- 🎥 **Vídeo (Resumo):** [Assistir no YouTube](https://www.youtube.com/watch?v=nGb0jmF-tP0)
- 🎬 **Vídeo (Estendido):** [Assistir no YouTube](https://www.youtube.com/watch?v=6SArQtwzXNo)
- 🌐 **Palestra Original:** [The AI Toolbox • YouTube](https://www.youtube.com/watch?v=Ae2SG6du3G0)
- 📰 **Substack:** *(em breve)*
- 🗓️ **Publicado em:** 2026-12-26
- 🏷️ **Tags:** `Ralph Loop`, `Claude Code`, `Agent Loops`, `Anthropic`

---

## ⚡ TL;DR (Pontos principais)
- **A ideia central:** enviar exatamente o mesmo *prompt* repetidas vezes ao agente até que todas as tarefas sejam concluídas ou um limite máximo de iterações seja atingido.
- **Origem (Geoffrey Huntley, jul/2025):** batizado em homenagem a Ralph Wiggum (Os Simpsons), na versão original basta uma linha no terminal iniciando uma sessão limpa a cada iteração.
- **Plugin oficial da Anthropic:** usa um *hook* no Claude Code que intercepta a tentativa de encerramento da sessão e reenvia o mesmo *prompt* dentro da mesma sessão.
- **Controle de custos e segurança:** sempre defina `--max-iterations` (ex.: 10), uma palavra de promessa de conclusão (ex.: `done`) e acompanhe as primeiras passagens de perto, evitando rodar em bases legadas.

---

## 📝 Artigo Completo

### 1. O que é o Ralph Loop
Um agente é um modelo que utiliza ferramentas em ciclo até concluir um objetivo. No exemplo prático apresentado no vídeo, cria-se uma pasta vazia com um arquivo `prompt.md` contendo três tarefas para a página de uma nova caneca de loja virtual: pesquisar o produto, escrever a página e verificar o resultado. O Claude Code executa uma tarefa por vez e registra o progresso em um arquivo de plano.

### 2. Da Linha de Comando ao Plugin Oficial
Criado por Geoffrey Huntley em julho de 2025, o [Ralph Loop](../../concepts/ralph-loop/README.md) nasceu como um loop externo simples no terminal que inicia um agente novo a cada volta. Já o plugin oficial e gratuito de código aberto mantido pela Anthropic para o Claude Code adiciona um *hook* (script executado automaticamente em um evento específico) que intercepta a saída quando o modelo tenta encerrar e devolve o mesmo *prompt* na mesma sessão.

### 3. Limites, Custos e Cuidados Práticos
Como cada iteração consome créditos, é fundamental configurar um limite máximo de iterações e uma palavra de conclusão (como `done`), além de usar o comando de cancelamento caso o agente saia dos trilhos. Antes de instalar qualquer plugin, verifique sempre a autoria, pois extensões executam código na máquina local.

---

## 🎯 Destaques Práticos
- Automatize a repetição de um mesmo *prompt* até a conclusão objetiva de uma lista de tarefas.
- Sempre defina um limite máximo de iterações e uma condição clara de parada para evitar gastos excessivos.
- Observe as primeiras passagens do agente para garantir que ele não esteja se desviando do objetivo.
- Prefira aplicar o Ralph Loop em projetos novos (*greenfield*), onde o risco de quebrar código legado é menor.

---

## 🔗 Links e Referências
- [Vídeo Original — The AI Toolbox](https://www.youtube.com/watch?v=Ae2SG6du3G0)
- [Vídeo Resumo (PT-BR)](https://www.youtube.com/watch?v=nGb0jmF-tP0)
- [Vídeo Estendido (PT-BR)](https://www.youtube.com/watch?v=6SArQtwzXNo)
