# No Vibes Allowed: Resolvendo Problemas Difíceis em Codebases Complexas

> **Resumo em 1 frase:** Como o fluxo *Research → Plan → Implement* e a compactação intencional abaixo de 40% do contexto eliminam o *slop* em sistemas legados.

- 🎥 **Vídeo (Resumo):** [Assistir no YouTube](https://www.youtube.com/watch?v=Kqsjocc788E)
- 🎬 **Vídeo (Estendido):** [Assistir no YouTube](https://www.youtube.com/watch?v=2wJb94qZ_kw)
- 🌐 **Palestra Original:** [Dex Horthy, HumanLayer • AI Engineer](https://www.youtube.com/watch?v=rmvDxxNubIg)
- 📰 **Substack:** *(em breve)*
- 🗓️ **Publicado em:** 2026-12-25
- 🏷️ **Tags:** `HumanLayer`, `Context Engineering`, `Legado`, `Subagentes`

---

## ⚡ TL;DR (Pontos principais)
- **A *dumb zone* dos 40%:** acima de ~40% de ocupação da janela de contexto, a qualidade das respostas cai drasticamente (agravada por MCPs despejando JSON gigante).
- **Não brigue na mesma janela:** corrigir o agente repetidamente na mesma conversa induz o modelo a continuar errando. Use **compactação intencional frequente**.
- **Fluxo *Research → Plan → Implement*:**
  - **Research:** subagentes investigam fatias verticais e devolvem apenas arquivos e linhas exatas.
  - **Plan:** transforma a pesquisa em plano explícito com passos e critérios de verificação.
  - **Implement:** qualquer modelo executa com alta precisão porque o contexto está limpo.
- **Onde revisar:** um erro em 1 linha custa pouco; no plano custa dezenas de linhas; na pesquisa desvia todo o trabalho.

---

## 📝 Artigo Completo

### 1. Por que IA falha em bases complexas
Modelos não têm memória persistente entre chamadas. Quando você acumula correções na mesma janela e estoura 40% do contexto (*dumb zone*), o próprio histórico puxa a qualidade para baixo e gera *slop*.

### 2. O Ciclo *Research → Plan → Implement*
1. **Research:** subagentes isolam buscas longas e entregam um resumo objetivo com arquivos e linhas exatas.
2. **Plan:** equipe e agente alinham os passos exatos e critérios de verificação antes de editar código.
3. **Implement:** execução limpa em janela enxuta.

### 3. Limites da Abordagem
Em problemas arquiteturais profundos (como remover dependências legadas em Java), o time ainda precisa parar e voltar ao quadro branco — não se terceiriza o pensamento.

---

## 🎯 Destaques Práticos
1. Mantenha a janela de contexto abaixo de **40%** usando compactação em Markdown.
2. Use **subagentes** para isolar buscas e leituras longas.
3. Ajuste o rigor do ciclo *Research → Plan → Implement* ao tamanho da tarefa.
4. Concentre a revisão humana na **pesquisa** e no **plano**.

---

## 🔗 Links e Referências
- [Palestra Original — Dex Horthy (AI Engineer)](https://www.youtube.com/watch?v=rmvDxxNubIg)
- [Vídeo Resumo em Português (Digiark)](https://www.youtube.com/watch?v=Kqsjocc788E)
- [Vídeo Estendido em Português (Digiark)](https://www.youtube.com/watch?v=2wJb94qZ_kw)
