---
name: tech-content-pack
description: >-
  Creates a complete, didactic Portuguese technical content pack in minimalist
  dark-mode style, step-by-step with user review gates: first the slide-by-slide
  lesson script/mini-article, second the slide presentation (Google Slides,
  PPTX, Slidev, or Marp), and optionally (only after the slides are finalized
  and reviewed) social media assets for YouTube (titles, description, 16:9
  thumbnails), LinkedIn (3:4 infographic + post), and Instagram (7-slide 3:4
  carousel). Use this skill whenever the user asks to plan a technical
  talk/lesson, create minimalist dark-mode slides, or build a video + social
  media pack for a programming or computer science topic.
---

# Tech Content Pack (Roteiro → Slides Dark-Mode → Redes Sociais Opcionais)

Workflow didático em **etapas com pausa para revisão**, para transformar qualquer tema técnico (algoritmos, compiladores, arquitetura, ferramentas, engenharia de software) em aula, slides e — opcionalmente — assets de divulgação em **português do Brasil (PT-BR)** (ou no idioma solicitado pelo usuário).

> **Guias de referência (carregar apenas na etapa correspondente):**
> - Design system universal (paleta, tipografia, passos iterativos, syntax highlighting One Dark e zona livre para câmera): [design-system.md](./references/design-system.md)
> - Backend opcional para Google Slides via CLI (`gslides`): [gslides-backend.md](./references/gslides-backend.md)
> - Templates de YouTube, LinkedIn e Carrossel do Instagram (7 slides): [social-assets.md](./references/social-assets.md)

## Regra de Ouro — Fluxo Passo a Passo com Aprovação

**Nunca pule direto para gerar tudo de uma vez** (a menos que o usuário peça explicitamente para pular etapas). Siga rigorosamente a ordem:

1. **Etapa 1 — Roteiro da Aula** → *revisar e aprovar com o usuário*
2. **Etapa 2 — Apresentação de Slides** → *revisar e aprovar com o usuário*
3. **Etapa 3 — Assets de Redes Sociais (Opcional)** → *perguntar e gerar apenas após os slides finalizados*

* **Integração com código local:** antes de iniciar a Etapa 1, verifique se o workspace atual contém um projeto relacionado ao tema. Se existir, alinhe o roteiro, os exemplos e eventuais demonstrações diretamente com o código real do workspace.

---

## Etapa 1 — Roteiro & Mini Artigo da Aula *(Sempre Primeiro)*

Antes de montar os slides, ajude o usuário a estruturar o conteúdo com clareza didática e progressão visual limpa:

1. **Alinhar o recorte** (se algo estiver em aberto, pergunte rapidamente antes de redigir: linguagem dos exemplos — padrão JavaScript/TypeScript —, nível do público, se haverá live coding e se haverá câmera picture-in-picture na gravação).
2. **Criar o arquivo `<tema>_roteiro.md`** (no workspace ou no diretório de saída/documentos do agente) contendo:
   - **Mapa slide a slide (preferir 25 a 42 slides leves e rápidos a 15 slides cheios)** seguindo um arco didático com **passos iterativos**:
     1. **Capa ultra-clean com ilustração minimalista:** título + barrinha teal + ilustração conceitual limpa (sem poluir a capa com subtítulo de stack/tecnologias).
     2. Diagrama "caixa preta" (`Entrada → [ Conceito/Algoritmo ] → Saída`) limpo, direto e inicialmente agnóstico à linguagem (deixando a stack/linguagem específica para o slide de transição antes dos exemplos práticos).
     3. Problema/exemplo inicial fechado ou provocação visual para engajar a audiência.
     4. Motivação / armadilha intuitiva (por que a abordagem ingênua falha).
     5. **Exemplos em passos iterativos (1 micro-mudança por clique):** nunca comprimir uma execução inteira em 1 slide. Quebrar em sequência fluida (ex.: mostrar entrada → revelar 1 elemento/linha/nó por vez → mostrar comparação/condição → revelar decisão/regra → aplicar descarte ou mudança visual no estado → próximo passo).
     6. Pseudocódigo (quando aplicável) revelado 1 linha/bloco por slide + código real na **linguagem escolhida pelo usuário** (padrão: JavaScript/TypeScript) em janela limpa estilo macOS.
     7. Construção visual incremental de diagramas/escalas (1 barra, 1 nível ou 1 card de destaque por slide até o slide síntese comparativo).
     8. Fechamento com frase técnica marcante + referências (e ponte para live coding apenas se o usuário quiser).
   - **Mini artigo explicativo** aprofundando cada seção (com diagramas Mermaid, ganchos interativos para engajar a audiência e seção de **Perguntas Frequentes — Q&A**).
3. **⏸️ Pausa obrigatória para revisão:** apresente o roteiro ao usuário e pergunte se quer ajustar exemplos, profundidade, linguagem ou ordem antes de avançar para a criação dos slides.

---

## Etapa 2 — Apresentação de Slides *(Após Aprovação do Roteiro)*

Leia [design-system.md](./references/design-system.md) e escolha o melhor backend disponível no ambiente atual:

- **Google Slides via `gslides` CLI (ou MCP do Google Slides):** se disponível no ambiente, carregue também [gslides-backend.md](./references/gslides-backend.md) e crie o deck diretamente no Google Slides.
- **Deck portátil local (fallback universal para qualquer coding agent):** se não houver integração de Google Slides configurada, gere o deck usando o formato preferido do usuário (ou `.pptx` via `python-pptx`/`pptxgenjs`, que importa direto no Google Slides/PowerPoint/Keynote, ou **Slidev** / **Marp** / **HTML**), preservando exatamente a paleta, tipografia e ritmo definidos em [design-system.md](./references/design-system.md).

Regras essenciais na criação dos slides:

1. **Ultra-clean & espaço negativo:** muito respiro em `#212121`, zero parágrafos ou poluição de badges. Se um elemento não ajuda a explicar o passo atual, remova.
2. **Zona livre para câmera (quando for aula gravada):** se o usuário for gravar com webcam em picture-in-picture (ex.: canto inferior direito, ~20% × 25%), mantenha conteúdos importantes, números-chave e rodapés fora dessa área.
3. **Ilustrações na capa e slides conceituais:**
   - Se o agente possuir uma ferramenta/MCP de geração de imagem, gere ilustração minimalista 16:9 com fundo sólido 100% uniforme `#212121` e **ZERO texto** (inserindo os textos vetoriais por cima).
   - Se o agente **não** possuir gerador de imagem, gere um **SVG vetorial minimalista** equivalente (fundo `#212121`) ou entregue o prompt pronto para o usuário gerar externamente.
4. **Passos iterativos que simulam animação:** cada exemplo prático, algoritmo, contagem de passos ou gráfico deve avançar **1 micro-etapa por slide** (pensado para transição Dissolver ~0,3s), usando formas vetoriais nativas sempre que possível.
5. **Notas do apresentador** em todos os slides.
6. **Validação Visual Obrigatória (Nunca Pular):**
   - Exporte ou renderize os slides (ex.: PDF ou PNGs por slide) e inspecione visualmente **todas as páginas** usando a ferramenta de leitura de imagem/PDF disponível no agente.
   - Corrija qualquer quebra de linha indesejada, overflow, sobreposição ou invasão da área da câmera antes de entregar.
7. **⏸️ Pausa obrigatória para revisão:** entregue o link/arquivo da apresentação (lembrando a dica da transição **Dissolver/Fade ~0,3s**), itere em qualquer ajuste que o usuário pedir (mantendo o roteiro sincronizado) e **só então** pergunte se ele quer avançar para a Etapa 3 (assets de redes sociais).

---

## Etapa 3 — Assets de Redes Sociais *(Opcional — Somente Após Slides Finalizados)*

Quando os slides estiverem revisados e aprovados, pergunte ao usuário quais canais/assets deseja criar (ele pode escolher um, alguns ou todos) e leia [social-assets.md](./references/social-assets.md):

* **YouTube:**
  - 3 opções de título (ângulos distintos: curiosidade/armadilha, contraste/escala, mão na massa/intuitivo) + descrição pronta com capítulos (`00:00`) alinhados aos slides finais.
  - 3 thumbnails `16:9` (modo escuro alto CTR, sem rosto humano aleatório) — geradas em paralelo se houver ferramenta de imagem disponível (com revisão visual obrigatória de cada imagem), ou entregues como prompts prontos + layout se não houver gerador de imagem no ambiente.
* **LinkedIn:**
  - Infográfico vertical `3:4` resumindo o fluxo/conceito central (revisão visual obrigatória se gerado como imagem; ou SVG/prompt pronto como fallback).
  - Texto pronto com gancho forte, etapas escaneáveis, aviso de que o **link do vídeo está nos comentários** + sugestão de 1º comentário.
* **Instagram (Carrossel de 7 Slides `3:4`):**
  - 7 imagens `3:4` com identidade visual unificada (`#16181F` dot-grid, rodapé `01 / 07`..`07 / 07`), revisadas visualmente uma a uma (ou prompts prontos / exportação via HTML+Playwright se não houver gerador de imagem).
  - Arquivo Markdown de preview com os 7 slides em ordem + legenda pronta.
  - Se o usuário pedir para exportar/baixar, copiar os 7 arquivos numerados (`01-...jpg` a `07-...jpg`) para `~/Downloads/<slug-do-tema>/`.
