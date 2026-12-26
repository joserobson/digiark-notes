# Spec: Base de Conhecimento em Hipertexto (`digiark-notes`)

## 1. Estrutura de Diretórios
Manter `topics/` para os artigos dos vídeos e criar `concepts/` para os termos e conceitos aprofundados:

```text
digiark-notes/
├── topics/
│   └── 008-ralph-loop-explained/
│       ├── README.md          # Artigo com links para ../../concepts/<slug>/README.md
│       └── README.en.md       # Artigo com links para ../../concepts/<slug>/README.en.md
├── concepts/
│   ├── README.md              # Índice alfabético / por categoria dos conceitos (PT-BR)
│   ├── README.en.md           # Índice (EN)
│   └── <concept-slug>/
│       ├── README.md          # Definição + aprofundamento + referências (PT-BR)
│       └── README.en.md       # (EN)
```

---

## 2. Hierarquia de Fontes (Regra de Prioridade)
Toda definição e explicação deve ser ancorada em material verificável, seguindo estritamente esta ordem:

1. **Nível 1 — Próprio Palestrante / Autor Original (Prioridade Máxima)**
   - Blogs pessoais, artigos no Substack/Medium, papers, repositórios GitHub, documentações escritas por ele ou outras palestras/entrevistas do mesmo autor.
2. **Nível 2 — Pessoas Diretamente Relacionadas (Fallback Primário)**
   - Coautores, colegas da mesma equipe/empresa/projeto, colaboradores citados na palestra ou autores que ele referencia diretamente como base do seu trabalho.
3. **Nível 3 — Referências Canônicas da Área (Fallback Secundário)**
   - Livros clássicos, RFCs, documentações oficiais ou papers fundacionais — usado **apenas** quando não houver material suficiente nos Níveis 1 e 2.

> **Regra anti-alucinação:** Nenhuma definição deve ser escrita sem ao menos uma fonte de Nível 1, 2 ou 3. Cada referência listada no conceito deve carregar uma tag explícita de origem: `[Autor]`, `[Relacionado]` ou `[Canônico]`.

---

## 3. Template de cada Conceito (`concepts/<slug>/README.md`)

```markdown
# <Nome do Termo>

> **Definição rápida:** <1 a 2 frases diretas e precisas.>

## 📖 Explicação Aprofundada
<Explicação detalhada baseada nas fontes consultadas, conectando o conceito à prática e usando links em hipertexto para [outros conceitos](../outro-slug/README.md) sempre que um termo técnico aparecer.>

## 🎬 Onde aparece nos vídeos
- [008 — Ralph Loop Explained](../../topics/008-ralph-loop-explained/README.md) — *contexto breve de como o palestrante usou o termo.*

## 🔗 Conceitos Relacionados
- [Outro Conceito](../outro-conceito/README.md)

## 📚 Fontes e Referências
- **[Autor]** [Título do Artigo/Repo/Livro](url) — *Autor, Ano*
- **[Relacionado]** [Título da Referência](url) — *Nome (relação com o palestrante), Ano*
```

---

## 4. Regras de Hipertexto nos Artigos (`topics/`)
Para que a leitura flua sem poluição visual:
- **Primeira ocorrência:** Linkar o termo na **primeira vez** que ele aparece no `📝 Artigo Completo` (ou no `⚡ TL;DR`), apontando para `../../concepts/<slug>/README.md`.
- **Ocorrências seguintes:** Não repetir o link no mesmo artigo.
- **Aprofundamento em cascata:** Dentro de `concepts/<slug>/README.md`, novos termos técnicos também são linkados para seus respectivos conceitos, criando o grafo de conhecimento.

---

## 5. Fluxo de Construção (Pipeline)
1. **Extração:** Ler o artigo/roteiro em `topics/<NNN>-<slug>/` e listar os termos-chave.
2. **Pesquisa Priorizada:**
   - Identificar o palestrante original (via `videos.json` / `Palestra Original`).
   - Buscar material dele sobre o termo (Nível 1).
   - Se não encontrar, buscar pessoas ligadas a ele (Nível 2) e, por último, literatura canônica (Nível 3).
3. **Criação/Atualização do Conceito:** Gerar `concepts/<slug>/README.md` e `README.en.md` (ou atualizar se o conceito já existir e um novo vídeo trouxer um ângulo novo).
4. **Linkagem:** Atualizar os arquivos em `topics/` inserindo os links de hipertexto na primeira ocorrência de cada termo.
5. **Indexação:** Atualizar `concepts/README.md` e `concepts/README.en.md`.
