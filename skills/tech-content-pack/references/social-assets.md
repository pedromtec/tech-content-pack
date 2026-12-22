# Templates de Conteúdo Social (YouTube, LinkedIn e Instagram)

Este guia é agnóstico de agente. Sempre que uma etapa envolver geração de imagens:
- **Se houver ferramenta ou MCP de geração de imagem disponível:** gere as imagens em paralelo e **inspecione visualmente cada arquivo gerado** (usando o visualizador de imagem do agente) para validar ortografia, acentuação em PT-BR e legibilidade antes de entregar.
- **Se não houver gerador de imagem configurado no ambiente:** entregue os **prompts completos prontos para copiar** (e, quando útil, arquivos SVG ou templates HTML renderizáveis) mantendo exatamente a direção visual abaixo.

---

## 1. YouTube

### Títulos (entregar sempre 3 ângulos)
1. **Curiosidade / Armadilha / Por baixo dos panos:** `Por Que [Armadilha/Mito Real]? [Conceito] Explicado de Forma Intuitiva`
2. **Contraste / Ecossistema / "O Segredo":** `[Contraste Forte ou Conceito]: O Segredo Por Trás de [Ferramenta/Exemplo Real]`
3. **Mão na massa / Didático direto:** `A Aula Mais Didática Sobre [Conceito] (Na Prática em [Linguagem])`

### Descrição
* **Linhas 1–2 (gancho acima da dobra):** pergunta ou dor real do dev + promessa clara do vídeo.
* **Bloco `🧠 O que você vai aprender neste vídeo:`** 5–7 bullets objetivos.
* **Bloco `⏱️ Capítulos:`** timestamps a partir de `00:00` seguindo exatamente os blocos finais dos slides.
* **Bloco `🔗 Referências / Links citados no vídeo:`** links reais discutidos na aula (ou placeholder `[COLE O LINK DO REPOSITÓRIO AQUI]` quando houver código).
* **Chamada para comentários + 6–8 hashtags relevantes.**

### 3 Thumbnails (`16:9`)
Estilo dark tech de alto CTR (Fireship / ByteByteGo / Linear), **zero rosto humano aleatório**, máximo 3–6 palavras grandes por thumb, acentuação PT-BR perfeita:
1. **Opção 1 (Curiosidade / Intuitiva):** manchete grande à esquerda + visual código ou gráfico/curvas à direita.
2. **Opção 2 (Armadilha / Ecossistema):** manchete de impacto no topo + split visual código com alerta/destaque → seta brilhante → solução otimizada ou diagrama.
3. **Opção 3 (Contraste de escala):** manchete curta no topo + comparação dramática em 2 cards (ex.: abordagem lenta em âmbar vs rápida em teal).

Salvar o resultado em `youtube_<tema>_pack.md` com os 3 títulos, descrição pronta para copiar e links/preview das 3 thumbnails.

---

## 2. LinkedIn

### Infográfico Vertical (`3:4`)
* Estilo ByteByteGo/Linear dark mode (`#14161D` com dot-grid sutil), baseado no fluxo/etapas principais da apresentação.
* Estrutura vertical de cima para baixo:
  * Tag superior (`CONCEITO NA PRÁTICA`) + Título grande branco + subtítulo teal.
  * Pílula de entrada/código no topo.
  * 3 ou 4 cards horizontais empilhados com barras laterais coloridas (Azul → Teal → Roxo → Âmbar), números em círculos, descrição em 1 linha e mini ícone/visual à direita, ligados por setas para baixo.
  * Rodapé resumindo a aplicação prática ou onde o conceito aparece no dia a dia.

### Texto do Post
* **Gancho forte nas 2 primeiras linhas** (sem clichês corporativos; conectar o tema à engenharia moderna e decisões práticas de código).
* Resumo escaneável das etapas (`1️⃣`, `2️⃣`, `3️⃣`, `4️⃣`) espelhando o infográfico.
* Fechamento explícito avisando que **o link do vídeo completo está nos comentários** + pergunta aberta para gerar discussão + 6–8 hashtags.
* Incluir bloco separado: **Sugestão para o 1º comentário** com placeholders para link do YouTube e referências.

---

## 3. Carrossel do Instagram (7 Slides `3:4`)

### Identidade Visual Compartilhada (obrigatória nos 7 slides)
* Proporção `3:4` portrait, fundo uniforme `#16181F` com textura dot-grid muito sutil.
* Paleta: Teal `#00BFA5`/`#26E6D0`, Cyan `#4DD0E1`, Blue `#3B82F6`, Purple `#A855F7`, Amber `#FFAB40`, Green `#4ADE80`, White `#FFFFFF`, Muted `#9CA3AF`.
* Rodapé minimalista consistente em todos os slides: `01 / 07` .. `07 / 07` em monospace discreto à esquerda e seta cyan `→` à direita (no Slide 01 usar pílula `Deslize →`; no Slide 07 centralizar `07 / 07`).
* **Zero rosto humano aleatório**, zero marcas d'água, acentuação PT-BR exata.

### Estrutura Padrão dos 7 Cards
* **Slide 01/07 (Capa):** Título forte focado no conceito/dor + subtítulo curto + micro visual central (código → diagrama/gráfico).
* **Slide 02/07 (Motivação / Armadilha):** Janela macOS com código One Dark mostrando por que a solução ingênua falha + card de takeaway.
* **Slide 03/07 (Etapa 1):** Entrada → blocos coloridos centralizados e rotulados + card de resumo.
* **Slide 04/07 (Ponte Didática / Contraste):** Comparação visual clara (lento vs rápido, ou antes vs depois).
* **Slide 05/07 (Etapa 2 / Estrutura Central):** Diagrama vetorial limpo e brilhante + card explicativo curto.
* **Slide 06/07 (Código Prático):** Janela macOS com trecho curto e real na linguagem escolhida + 2 cards curtos de conclusão.
* **Slide 07/07 (Resumo + CTA):** 3 pontos práticos ou mapa comparativo + botão pill CTA (`Salve este post • Vídeo completo no YouTube`).

### Entrega e Revisão
1. Gerar os 7 slides (em paralelo, quando suportado) e inspecionar visualmente **cada um dos 7 arquivos** (regenerando qualquer slide com typo ou erro de código).
2. Criar `carrossel_<tema>_instagram.md` exibindo os 7 slides em ordem em Markdown padrão (`![Slide 01](./...)`) + **legenda pronta para copiar** (com CTA para salvar e ir ao YouTube/link da bio).
3. Se o usuário pedir para baixar/salvar, copiar os 7 arquivos numerados (`01-...jpg` a `07-...jpg`) para `~/Downloads/<slug-do-tema>/`.
