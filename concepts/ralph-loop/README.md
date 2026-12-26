# Ralph Loop (Ralph Wiggum Loop)

> **Definição rápida:** Metodologia de codificação autônoma criada por Geoffrey Huntley que alimenta repetidamente o mesmo *prompt* a um agente em loop até que uma tarefa ou especificação seja concluída.

## 📖 Explicação Aprofundada
Batizado em homenagem ao personagem Ralph Wiggum (*Os Simpsons*), o **Ralph Loop** nasceu em julho de 2025 como um loop simples em Bash (`while :; do cat PROMPT.md | agent ; done`). A filosofia é que o agente não desanima com falhas anteriores e continua iterando quadro a quadro até passar nos testes.

Em vez de deixar uma única sessão crescer indefinidamente até cair na [Dumb Zone](../dumb-zone/README.md), a versão original inicia uma **sessão limpa a cada iteração**, usando arquivos persistentes em Markdown (specs e planos) como memória e testes/linters como *backpressure* determinístico. A Anthropic também lançou um plugin oficial para o Claude Code que usa um *hook* para reenviar o mesmo prompt na sessão atual até atingir uma palavra de conclusão ou `--max-iterations`.

## 🎬 Onde aparece nos vídeos
- [003 — The Great Loops Debate](../../topics/003-the-great-loops-debate/README.md) — *Geoffrey Huntley debate os prós, custos e limites práticos do Ralph Loop em produção.*
- [004 — Agent Loop Engineering](../../topics/004-agent-loop-engineering/README.md) — *Citado como marco na transição para Harness Engineering em 2026.*
- [008 — Ralph Loop Explained](../../topics/008-ralph-loop-explained/README.md) — *Explicação passo a passo do loop original e do plugin oficial da Anthropic.*

## 🔗 Conceitos Relacionados
- [Dumb Zone](../dumb-zone/README.md)
- [Context Engineering](../context-engineering/README.md)
- [Agent Harness](../agent-harness/README.md)

## 📚 Fontes e Referências
- **[Autor]** [Ralph Wiggum as a "software engineer"](https://ghuntley.com/ralph/) — *Geoffrey Huntley, 2025*
- **[Autor]** [ghuntley/how-to-ralph-wiggum](https://github.com/ghuntley/how-to-ralph-wiggum) — *Geoffrey Huntley (GitHub)*
- **[Relacionado]** *Ralph Wiggum Plugin for Claude Code* — *Anthropic*
