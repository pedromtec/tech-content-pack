# Templates de Conteúdo Social (YouTube, LinkedIn e Instagram)

## 1. YouTube

### Títulos (entregar sempre 3 ângulos)
1. **Curiosidade / Por baixo dos panos:** `Como [Ferramenta/Conceito] Funciona Por Baixo dos Panos? ([Subtemas] na Prática)`
2. **Ecossistema / "O Segredo":** `[Conceito Central]: O Segredo Por Trás de [Ferramenta A], [Ferramenta B] e [Ferramenta C]`
3. **Mão na massa / Do zero:** `Entenda [Conceito] na Prática e Crie Seu Próprio [Projeto] em [Linguagem]`

### Descrição
* **Linhas 1–2 (gancho acima da dobra):** pergunta ou dor real do dev + promessa clara do vídeo.
* **Bloco `🧠 O que você vai aprender neste vídeo:`** 5–7 bullets objetivos.
* **Bloco `⏱️ Capítulos:`** timestamps a partir de `00:00` seguindo exatamente os blocos de slides + live coding.
* **Bloco `🔗 Links citados no vídeo:`** placeholder `[COLE O LINK DO GITHUB AQUI]` + ferramentas interativas/documentação relevante.
* **Chamada para comentários + 6–8 hashtags relevantes.**

### 3 Thumbnails (16:9 via `image-generator`)
Gerar em paralelo com `aspect_ratio` 16:9, estilo dark tech de alto CTR (Fireship / ByteByteGo / Linear), **zero rosto humano aleatório**, máximo 3–6 palavras grandes por thumb, acentuação PT-BR perfeita:
1. **Opção 1 (Curiosidade):** manchete grande à esquerda + visual código → estrutura/diagrama à direita.
2. **Opção 2 (Ecossistema):** manchete à esquerda + hub central conectando 3 ícones/emblemas reconhecíveis à direita.
3. **Opção 3 (Mão na massa):** manchete grande no topo + split visual janela de código com erro/destaque → seta brilhante → diagrama à direita.

---

## 2. LinkedIn

### Infográfico Vertical (`3:4` via `image-generator`)
* Estilo ByteByteGo/Linear dark mode (`#14161D` com dot-grid sutil), baseado no slide de etapas/arquitetura da apresentação.
* Estrutura vertical de cima para baixo:
  * Tag superior (`CONCEITO NA PRÁTICA`) + Título grande branco + subtítulo teal.
  * Pílula de código de entrada no topo.
  * 3 ou 4 cards horizontais empilhados com barras laterais coloridas (Azul → Teal → Roxo → Âmbar), números em círculos, descrição em 1 linha e mini ícone/visual à direita, ligados por setas para baixo.
  * Rodapé resumindo onde o conceito aparece no ecossistema.
* **Sempre revisar a imagem com `read_file`** para validar acentos e ortografia.

### Texto do Post
* **Gancho forte nas 2 primeiras linhas** (sem clichês corporativos; sempre que fizer sentido, conectar o tema a engenharia moderna / qualidade de código / controle determinístico na era da IA).
* Resumo escaneável das etapas (`1️⃣`, `2️⃣`, `3️⃣`, `4️⃣`) espelhando o infográfico.
* Conexão com o ecossistema e menção ao código/demo do vídeo.
* Fechamento explícito avisando que **o link do vídeo completo está nos comentários** + pergunta aberta para gerar discussão + 6–8 hashtags.
* Incluir bloco separado: **Sugestão para o 1º comentário** com placeholders para link do YouTube e GitHub.

---

## 3. Carrossel do Instagram (7 Slides `3:4`)

### Identidade Visual Compartilhada (obrigatória nos 7 prompts)
* Proporção `3:4` portrait, fundo uniforme `#16181F` com textura dot-grid muito sutil.
* Paleta: Teal `#00BFA5`/`#26E6D0`, Cyan `#4DD0E1`, Blue `#3B82F6`, Purple `#A855F7`, Amber `#FFAB40`, Green `#4ADE80`, White `#FFFFFF`, Muted `#9CA3AF`.
* Rodapé minimalista consistente em todos os slides: `01 / 07` .. `07 / 07` em monospace discreto à esquerda e seta cyan `→` à direita (no Slide 01 usar pílula `Deslize →`; no Slide 07 centralizar `07 / 07`).
* **Zero rosto humano aleatório**, zero marcas d'água, acentuação PT-BR exata.

### Estrutura Padrão dos 7 Cards
* **Slide 01/07 (Capa):** Título genérico e forte (focar no conceito/categoria — ex.: *"COMO UM LINTER ENTENDE O SEU CÓDIGO?"* — em vez de restringir a uma única marca) + subtítulo conectando à prática/era da IA + micro visual central (código → diagrama).
* **Slide 02/07 (Motivação / Armadilha):** Janela macOS com código One Dark mostrando por que a solução ingênua falha + card de takeaway.
* **Slide 03/07 (Etapa 1):** Entrada → blocos coloridos centralizados e rotulados + card de resumo.
* **Slide 04/07 (Ponte Didática / Contraste):** Comparação visual clara (ex.: ordem válida vs ordem embaralhada, ou abordagem lenta vs rápida) criando a necessidade da próxima etapa.
* **Slide 05/07 (Etapa 2 / Estrutura Central):** Diagrama vetorial/árvore limpo e brilhante + card explicando como isso existe na memória.
* **Slide 06/07 (Etapas 3 & 4 / Código Prático):** Janela macOS com trecho curto e real em JS/TS + 2 cards curtos destacando biblioteca pronta + padrão de projeto.
* **Slide 07/07 (Ecossistema + Era da IA + CTA):** 3 cards de ferramentas reais + destaque final sobre valor prático/controle determinístico + botão pill CTA (`Salve este post • Vídeo completo no YouTube`).

### Entrega e Revisão
1. Gerar os 7 slides em paralelo via `image-generator`.
2. Inspecionar **cada um dos 7 arquivos com `read_file`** (regenerando qualquer slide com typo ou erro de código).
3. Criar um artefato `carrossel_instagram.md` com bloco ````carousel` exibindo os 7 slides em ordem + **legenda pronta para copiar** (com CTA para salvar e ir ao YouTube/link da bio).
4. Se o usuário pedir para baixar/salvar, copiar os 7 arquivos numerados (`01-...jpg` a `07-...jpg`) para `~/Downloads/<slug-do-tema>/`.
