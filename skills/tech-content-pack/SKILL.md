---
name: tech-content-pack
description: >-
  Creates a complete, didactic Portuguese technical content pack in minimalist
  dark-mode style, step-by-step with user review gates: first the slide-by-slide
  lesson script/mini-article, second the Google Slides presentation (gslides
  CLI), and optionally (only after the slides are finalized and reviewed)
  social media assets for YouTube (titles, description, 16:9 thumbnails),
  LinkedIn (3:4 infographic + post), and Instagram (7-slide 3:4 carousel). Use
  this skill whenever the user asks to plan a technical talk/lesson, create
  slides in their standard model, or build a video + social media pack for a
  programming or computer science topic.
---

# Tech Content Pack (Roteiro → Slides Dark-Mode → Redes Sociais Opcionais)

Workflow didático em **etapas com pausa para revisão**, para transformar qualquer tema técnico (algoritmos, compiladores, arquitetura, ferramentas JS/TS, engenharia de software) em aula, slides e — opcionalmente — assets de divulgação em **português do Brasil (PT-BR)**.

> **Guias de referência (carregar apenas na etapa correspondente):**
> - Design system, paleta, tipografia, syntax highlighting e pegadinhas do `gslides`: [design-system.md](./references/design-system.md)
> - Templates de YouTube, LinkedIn e Carrossel do Instagram (7 slides): [social-assets.md](./references/social-assets.md)

## Regra de Ouro — Fluxo Passo a Passo com Aprovação

**Nunca pule direto para gerar tudo de uma vez** (a menos que o usuário peça explicitamente para pular etapas). Siga rigorosamente a ordem:

1. **Etapa 1 — Roteiro da Aula** → *revisar e aprovar com o usuário*
2. **Etapa 2 — Apresentação no Google Slides** → *revisar e aprovar com o usuário*
3. **Etapa 3 — Assets de Redes Sociais (Opcional)** → *perguntar e gerar apenas após os slides finalizados*

* **Integração com código local:** antes de iniciar a Etapa 1, verifique se o workspace atual contém um projeto relacionado ao tema. Se existir, alinhe o roteiro, os exemplos e a transição para live coding diretamente com o código real do workspace.

---

## Etapa 1 — Roteiro & Mini Artigo da Aula *(Sempre Primeiro)*

Antes de abrir o Google Slides, ajude o usuário a estruturar o conteúdo com clareza didática e progressão visual limpa:

1. **Alinhar o recorte** (se algo estiver em aberto, pergunte rapidamente antes de redigir: foco/nível do público, exemplo principal, se haverá live coding).
2. **Criar o artefato `<tema>_roteiro.md`** (`UserFacing: true`) contendo:
   - **Mapa slide a slide (preferir 25 a 40 slides leves e rápidos a 15 slides cheios)** seguindo um arco didático com **passos iterativos**:
     1. **Capa ultra-clean com ilustração (Nano Banana):** apenas **título + barrinha teal + ilustração conceitual minimalista** (sem poluir a capa com subtítulo de stack/tecnologias).
     2. Diagrama "caixa preta" (`entrada → [ ferramenta/conceito ] → saída`) limpo, direto e inicialmente agnóstico a marca/stack (deixando a stack específica para o slide de transição antes dos exemplos práticos).
     3. Problema/exemplo inicial fechado ou provocação visual para engajar a plateia.
     4. Motivação / armadilha intuitiva (por que a abordagem ingênua falha).
     5. **Exemplos em passos iterativos (1 micro-mudança por clique):** nunca comprimir uma execução inteira em 1 slide. Quebrar em sequência fluida (ex.: mostrar entrada → revelar 1 elemento/nó por vez → mostrar comparação/condição → revelar decisão/regra → aplicar descarte ou mudança visual no estado → próximo passo).
     6. Pseudocódigo (quando aplicável) revelado 1 linha/bloco por slide + código real em **JavaScript/TypeScript** em janela limpa estilo macOS.
     7. Construção visual incremental de diagramas/escalas (1 barra, 1 nível ou 1 card de destaque por slide até o slide síntese final comparativo).
     8. Fechamento / ponte para o código ao vivo (com links `file://` para os arquivos do workspace, se existir).
   - **Mini artigo explicativo** aprofundando cada seção (com diagramas Mermaid, ganchos interativos para engajar a audiência e seção de **Perguntas Frequentes da Plateia — Q&A**).
3. **⏸️ Pausa obrigatória para revisão:** apresente o roteiro ao usuário e pergunte se quer ajustar exemplos, profundidade ou ordem antes de avançar para a criação dos slides.

---

## Etapa 2 — Apresentação no Google Slides (`gslides` CLI) *(Após Aprovação do Roteiro)*

Leia [design-system.md](./references/design-system.md) e siga também as instruções da skill `gslides` (sempre via CLI `gslides`, nunca scraping de URL).

1. **Criar a apresentação fiel ao roteiro aprovado** (`gslides mutate create` + `gslides mutate batch`):
   - **Ultra-clean & espaço negativo:** muito respiro em `#212121`, zero parágrafos ou poluição de badges. Se um elemento não ajuda a explicar o passo atual, remova.
   - **Ilustrações via `image-generator` (Nano Banana) na capa e slides conceituais:** gerar ilustração minimalista (16:9, fundo sólido uniforme `#212121`, **ZERO texto**) para a capa (deixando espaço negativo à esquerda para o título + barrinha teal) e também sempre que um slide conceitual ou metáfora visual se beneficiar de uma imagem editorial limpa. Inserir com `gslides mutate insert-image-from-file` **antes** de adicionar os textos por cima.
   - **Passos iterativos que simulam animação:** cada exemplo prático, algoritmo, transformação ou gráfico deve avançar **1 micro-etapa por slide** (como quadros de animação ao clicar com transição Dissolver), preferindo formas vetoriais nativas do Google Slides (caixas, `ROUND_RECTANGLE` com borda fina colorida, barras incrementais, `✕` de descarte) para diagramas, fluxos e código.
   - Manter `Roboto` + `Roboto Mono`, caixas `add-textbox` centralizadas (`content_alignment: "MIDDLE"`, `alignment: "center"`), janelas de editor estilo macOS com syntax highlighting One Dark e **notas do apresentador (`set-notes`)** em todos os slides.
2. **Validação Visual Obrigatória (Nunca Pular):**
   - Exportar o deck em PDF via `gslides readonly export <PRES_ID> <scratch>/deck.pdf --format pdf` e inspecionar **todas as páginas** com `read_file`.
   - Corrigir qualquer quebra de linha indesejada, overflow ou desalinhamento antes de entregar (usando `delete-element` + `add-textbox`, nunca `resize-element`).
3. **⏸️ Pausa obrigatória para revisão:** entregar o link editável do Google Slides (lembrando a dica da transição **Dissolver/Fade** `~0,3s`), iterar em qualquer ajuste que o usuário pedir (mantendo o roteiro sincronizado se houver mudanças) e **só então** perguntar se ele quer avançar para a Etapa 3 (assets de redes sociais).

---

## Etapa 3 — Assets de Redes Sociais *(Opcional — Somente Após Slides Finalizados)*

Quando os slides estiverem revisados e aprovados, pergunte ao usuário quais canais/assets deseja criar (ele pode escolher um, alguns ou todos) e leia [social-assets.md](./references/social-assets.md):

* **YouTube:**
  - 3 opções de título (curiosidade, ecossistema, mão na massa) + descrição pronta com capítulos (`00:00`) alinhados aos slides finais.
  - 3 thumbnails `16:9` em paralelo via `image-generator` (modo escuro alto CTR, sem rosto humano aleatório, revisão obrigatória com `read_file` + artefato de preview).
* **LinkedIn:**
  - Infográfico vertical `3:4` via `image-generator` resumindo o slide principal de etapas (revisão obrigatória com `read_file`).
  - Texto pronto conectando o tema à engenharia moderna / controle determinístico na era da IA (quando fizer sentido), avisando que o **link do vídeo está nos comentários** + sugestão de 1º comentário.
* **Instagram (Carrossel de 7 Slides `3:4`):**
  - 7 imagens `3:4` geradas em paralelo via `image-generator` com identidade visual unificada (`#16181F` dot-grid, rodapé `01 / 07`..`07 / 07` + `Deslize →`), todas revisadas individualmente com `read_file`.
  - Artefato com preview interativo ````carousel` + legenda pronta.
  - Se o usuário pedir para exportar/baixar, copiar os 7 arquivos numerados (`01-...jpg` a `07-...jpg`) para `~/Downloads/<slug-do-tema>/`.
