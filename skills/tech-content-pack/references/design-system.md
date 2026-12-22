# Design System & Padrões Técnicos (`gslides` CLI)

## 0. Filosofia Visual: Slides Ultra-Clean & Passos Iterativos

> **Estilo de referência:** deck minimalista dark-mode estilo Harvard CS50 (1 micro-mudança por clique, muito espaço negativo em `#212121` e zero parágrafos).

* **Regra da 1 micro-mudança por clique:** prefira **25 a 40 slides extremamente limpos** (que fluem como uma animação ao apertar a seta com transição *Dissolver*) em vez de 15 slides densos.
  * **Exemplos passo a passo:** nunca pule do passo 1 para o resultado final. Mostre cada iteração individualmente (ex.: abrir uma caixa/nó por slide; separar em cliques distintos *estado inicial → ponteiros/foco → observação (`15 < 19`) → decisão (`L = M + 1`) → ação visual de descarte (`✕`)*).
  * **Gráficos e diagramas incrementais:** sempre que possível, construa barras, níveis de árvore ou fluxos **1 elemento por slide** com formas vetoriais nativas (ex.: `N` → `N/2` → `N/4` → `N/8` → `1` com a parte descartada apenas contornada em cinza escuro) em vez de colar uma imagem pronta com tudo de uma vez.
  * **Comparações em 3 tempos (suspense → contraste → síntese):**
    1. Slide só com o card da Abordagem A (ex.: `ROUND_RECTANGLE` com fundo escuro levemente tingido de âmbar + borda fina `#E65100` e número gigante).
    2. Slide só com o card da Abordagem B (ex.: `ROUND_RECTANGLE` com fundo escuro tingido de teal + borda fina `#009688` e número gigante).
    3. Slide síntese combinando gráfico limpo dentro de container arredondado à esquerda + os dois cards arredondados empilhados à direita.
* **Zero poluição visual:**
  * Muito espaço negativo em `#212121`.
  * **Zero parágrafos** nos slides — apenas títulos curtos, expressões, fórmulas, rótulos de 2–6 palavras ou blocos de código limpos.
  * **Estados visuais inequívocos:** fechado/neutro (`#2E2E2E` com `?`), foco atual (azul `#1565C0` ou laranja `#E65100`), descartado (`✕` coral `#EF5350` com borda fina coral sobre a caixa), histórico apagado (`#252525` com texto `#555555`), sucesso/encontrado (verde `#2E7D32`).

## 1. Canvas e Paleta Dark Mode (Estilo CS50 + One Dark)

* **Dimensões Google Slides (16:9):** `720 x 405` PT.
* **Fundos e superfícies:**
  * Canvas principal: `#212121`
  * Janela de código / card escuro: `#1A1D24`
  * Barra superior do editor (macOS): `#252932` (3 bolinhas `ELLIPSE` `8x8` em `#FF5F56`, `#FFBD2E`, `#27C93F`)
  * Borda sutil de editor: `#3A404D` (`outline_weight: 1.0`)
  * Superfície neutra / pílula: `#2A2D36` ou `#2E2E2E`
  * Estado inativo/apagado: `#252525` (texto `#616161`)
* **Cores de destaque (semântica):**
  * **Teal (principal/destaque):** `#009688` | texto claro `#4DD0E1` (Cyan)
  * **Blue (Etapa 1 / passo ativo):** `#1565C0` | texto claro `#82AAFF`
  * **Purple (Walker / ESLint / Keywords):** `#6A1B9A` | texto claro `#C792EA`
  * **Amber (Alertas / Regras / Ponteiros):** `#E65100` | fundo escuro `#3B2412` | texto claro `#FFAB40`
  * **Green (Sucesso / Encontrado / Strings):** `#2E7D32` | fundo escuro `#1E3A2F` | texto claro `#81C784`
  * **Coral/Red (Erro / SyntaxError):** fundo escuro `#3A2222` | texto claro `#F07178`
* **Texto:**
  * Primário: `#FFFFFF`
  * Secundário/muted: `#9E9E9E` ou `#CFD8DC`
  * Código base: `#EEFFFF`

## 2. Tipografia

* **Títulos e corpo:** `Roboto`
  * Capa título: `46–52pt` bold
  * Seção divisória: `50–52pt` bold + barrinha divisória `120x4` + subtítulo `20pt`
  * Tag superior do slide (`add_top_tag`): `20pt` bold, `y: 18–24`, centralizado
  * Corpo de cards: `12.5–14pt`, `line_spacing: 135–155`
* **Código, tokens, índices e nós AST:** `Roboto Mono`
  * Janelas de código: `10–16pt` conforme número de linhas (sempre conferir folga vertical de pelo menos `15pt` acima e abaixo no PDF exportado!)
  * Pseudocódigo progressivo (1 bloco/linha por slide): `21–22pt`, linhas antigas em `#6E7681`, linhas novas em `#FFFFFF` bold.

## 3. Syntax Highlighting One Dark (via `style-text`)

Como o `add-textbox` não retorna placeholder ID em batch, execute em **2 passos**:
1. **Pass 1:** Criar todos os slides, shapes, conectores, textboxes e `set-notes` em um único `gslides mutate batch ... --json`.
2. **Pass 2:** Ler `gslides readonly info <PRES_ID> --json` para obter o `objectId` de cada caixa de código e aplicar `style-shape` (borda `#3A404D`) + `style-text` token a token:
   * Keywords (`const`, `let`, `var`, `function`, `if`, `else`, `return`, `while`, `for`, `import`, `from`): `#C792EA` bold
   * Funções/métodos: `#82AAFF` bold
   * Objetos globais (`Math`, `console`, `walk`): `#FFCB6B`
   * Propriedades / chaves JSON: `#F07178` (chaves JSON em bold)
   * Strings (`"..."`): `#C3E88D`
   * Números: `#F78C6C`
   * Operadores / pontuação (`===`, `==`, `<=`, `+`, `-`, `{ }`, `[ ]`): `#89DDFF`
   * Comentários (`// ...`): `#676E95` italic

## 4. Regras Técnicas e Pegadinhas do `gslides`

* **Sempre deletar placeholders padrão na capa (`p`):** comece o batch com `delete-element` em `i0` e `i1`.
* **Caixinhas de vetores / tokens:** usar `add-textbox` individuais com `"content_alignment": "MIDDLE"` e `"alignment": "center"` — **nunca** `add-table`, pois a API via batch não centraliza células verticalmente.
* **Conectores de árvores/fluxos:** preferir linhas ortogonais (`add-line` com `width: 0` ou `height: 0`) para evitar setas invertidas ou ângulos tortos.
* **Nunca usar `resize-element` em textboxes:** ele aplica escala e distorce tamanho/fonte. Para redimensionar um textbox já existente, use `delete-element` + `add-textbox` nas coordenadas exatas.
* **Ilustrações via `image-generator` (Nano Banana) — Capa e Slides Conceituais:**
  * **Capa padrão:** título à esquerda + barrinha teal (sem subtítulo de stack) sobre uma ilustração vetorial minimalista 16:9 gerada via `image-generator` com espaço negativo à esquerda e arte conceitual à direita.
  * **Quando usar nos demais slides:** sempre que um conceito abstrato, analogia ou abertura de bloco ganhar clareza com uma ilustração editorial limpa (enquanto fluxos passo a passo, código, tabelas e gráficos incrementais continuam em formas vetoriais nativas).
  * **Regras obrigatórias da imagem:** fundo sólido 100% uniforme `#212121` (sem gradientes, vinhetas ou bordas, para fundir no canvas), **ZERO texto/letras/números** (evita typos) e inserção via `gslides mutate insert-image-from-file` preservando exatamente a proporção 16:9 (`--x 0 --y 0 --width 720 --height 405` em capas full-bleed), sempre **antes** de adicionar caixas de texto por cima (respeitando o z-order).
* **Validação visual no sandbox:** `export-thumbnail` pode ser bloqueado por proxy em sandbox; use `gslides readonly export <PRES_ID> <scratch>/deck.pdf --format pdf` (funciona dentro do sandbox!) e inspecione **todas as páginas** com `read_file`.
