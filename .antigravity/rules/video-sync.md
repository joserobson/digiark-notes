# Digiark Notes — Guia de Sincronização de Vídeos

## Fonte dos Dados
Os vídeos e roteiros gerados ficam no workspace irmão:
- **Índice mestre:** `d:\claude-worspace\youtubeconverter\youtube-transcriber-skill\videos.json`
- **Pasta dos roteiros:** `d:\claude-worspace\youtubeconverter\youtube-transcriber-skill\output\` (caminho relativo em `local_script` dentro do `videos.json`)

## Fluxo ao pedir "sincronizar vídeos" ou "atualizar artigos"
1. Ler `d:\claude-worspace\youtubeconverter\youtube-transcriber-skill\videos.json`.
2. Para cada vídeo em `videos`:
   - Verificar se já existe uma pasta correspondente em `topics/<NNN>-<slug>/`.
   - Ler o roteiro completo da versão `extended` (`local_script`).
   - Se o vídeo for novo ou o roteiro/links tiverem sido atualizados, criar/atualizar:
     - `topics/<NNN>-<slug>/README.md` (PT-BR)
     - `topics/<NNN>-<slug>/README.en.md` (EN)
3. Seguir o padrão dos artigos existentes:
   - Título, resumo em 1 frase, links (`Vídeo (Resumo)`, `Vídeo (Estendido)`, `Palestra Original`, `Substack`), data e tags.
   - Seções: `⚡ TL;DR`, `📝 Artigo Completo`, `🎯 Destaques Práticos` e `🔗 Links e Referências`.
4. Atualizar a tabela de índice no topo de `README.md` e `README.en.md` na raiz (mais recentes no topo).
5. Fazer `git add -A`, `git commit` e `git push origin master` (após confirmação do usuário).
