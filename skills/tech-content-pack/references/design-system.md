# Design System & Padrões Visuais (Agnóstico de Ferramenta)

Este guia define a identidade visual, tipografia, estados visuais e ritmo didático dos slides — aplicável tanto no Google Slides quanto em PowerPoint/PPTX, Slidev, Marp ou Reveal.js.

## 0. Filosofia Visual: Slides Ultra-Clean & Passos Iterativos

* **Regra da 1 micro-mudança por clique:** prefira **25 a 42 slides extremamente limpos** (que fluem como uma animação ao apertar a seta com transição *Dissolver ~0,3s*) em vez de 15 slides densos.
  * **Exemplos passo a passo:** nunca pule do passo 1 para o resultado final. Mostre cada iteração individualmente (ex.: abrir 1 linha de código ou 1 elemento por slide; separar em cliques distintos *estado inicial → foco/ponteiro → observação (`16 < 50`) → decisão → ação visual de descarte (`✕`)*).
  * **Contagem de passos em código:** quando explicar linha a linha, inclua números de linha discretos na margem esquerda do editor e acenda **1 linha + 1 badge por slide**, atualizando a fórmula acumulada no rodapé.
  * **Gráficos e diagramas incrementais:** sempre que possível, construa barras, cortes pela metade (`n → n/2 → n/4 → n/8 = 1`) ou níveis de escala **1 etapa por slide** com formas vetoriais nativas (mantendo a parte descartada apenas contornada em cinza escuro) em vez de colar uma imagem pronta com tudo de uma vez.
  * **Comparações em 3 tempos (suspense → contraste → síntese):**
    1. Card da Abordagem A (superfície escura tingida de âmbar `#2B2118` + borda fina `#E65100` e número grande).
    2. Card da Abordagem B (superfície escura tingida de teal `#172B2A` + borda fina `#009688` e número grande).
    3. Slide síntese combinando visualização comparativa + os dois cards.
* **Zero poluição visual:**
  * Muito espaço negativo em `#212121`.
  * **Zero parágrafos** nos slides — apenas títulos curtos, expressões, fórmulas, rótulos de 2–6 palavras ou blocos de código limpos.
  * **Estados visuais inequívocos:**
    * Neutro / fechado: `#2E2E2E`
    * Foco atual: azul `#1565C0` ou laranja `#E65100`
    * Descartado: fundo apagado `#252525` (texto `#555555`) + `✕` coral `#EF5350`
    * Histórico apagado: `#252525` (texto `#616161`)
    * Sucesso / encontrado: verde `#2E7D32`
* **Zona livre para câmera (aulas gravadas para YouTube):**
  * Se a aula for gravada com webcam em picture-in-picture no canto inferior direito, reserve aproximadamente os últimos **20% de largura × 25% de altura** no canto inferior direito (em canvas `720 × 405`: `x ≥ 565`, `y ≥ 290`) livre de números importantes, badges, última linha de tabela ou referências.

---

## 1. Canvas e Paleta Dark Mode (Minimalista + One Dark)

* **Proporção 16:9:** referência `720 × 405 PT` (ou `1920 × 1080 px`).
* **Fundos e superfícies:**
  * Canvas principal: `#212121`
  * Janela de código / card escuro: `#1A1D24`
  * Divisória sutil da barra do editor (macOS): `#2E3440` (`1px`) + 3 bolinhas `8×8` em `#FF5F56`, `#FFBD2E`, `#27C93F`
  * Borda sutil de editor/card: `#3A404D` (`1pt`)
  * Superfície neutra / pílula: `#2A2D36` ou `#2E2E2E`
  * Estado inativo/apagado: `#252525` (texto `#616161`)
* **Cores de destaque (semântica):**
  * **Teal (principal/destaque):** `#009688` | fundo `#172B2A` | texto claro `#4DD0E1`
  * **Blue (passo ativo / linear):** `#1565C0` | texto claro `#82AAFF`
  * **Purple (keywords / estrutura):** `#6A1B9A` | fundo `#25202E` | texto claro `#C792EA`
  * **Amber (alertas / pior caso / ponteiros):** `#E65100` | fundo `#2B2118` ou `#3B2412` | texto claro `#FFAB40`
  * **Green (sucesso / encontrado / `O(1)`):** `#2E7D32` | fundo `#1E3A2F` | texto claro `#81C784`
  * **Coral/Red (erro / armadilha / `O(n²)` / `O(2^n)`):** fundo `#3A2222` | texto claro `#F07178`
* **Texto:**
  * Primário: `#FFFFFF`
  * Secundário/muted: `#9E9E9E` ou `#CFD8DC`
  * Código base: `#EEFFFF`

---

## 2. Tipografia

* **Títulos e corpo:** `Roboto` (ou sans-serif geométrica equivalente como `Inter`)
  * Capa título: `46–52pt` bold
  * Seção divisória: `48–52pt` bold + barrinha divisória `120×4` em `#009688` + subtítulo `18–20pt`
  * Tag superior do slide: `20pt` bold, centralizado no topo (`y ≈ 18–24`)
  * Corpo de cards: `12.5–14pt`, `line-height: 1.35–1.55`
* **Código, fórmulas, índices e métricas:** `Roboto Mono` (ou `JetBrains Mono`)
  * Janelas de código: `11–15pt` conforme número de linhas (sempre garantir folga vertical de pelo menos `15pt` acima e abaixo)
  * Pseudocódigo progressivo (1 linha/bloco por slide): `20–22pt`, linhas antigas em `#6E7681`, linhas novas em `#FFFFFF` bold.

---

## 3. Paleta de Syntax Highlighting (One Dark)

Aplicar a qualquer linguagem escolhida pelo usuário:

* **Keywords** (`function`, `const`, `let`, `for`, `while`, `if`, `else`, `return`, `new`, `class`, `def`, `int`, `bool`, etc.): `#C792EA` bold
* **Funções e métodos:** `#82AAFF` bold
* **Tipos / Objetos globais** (`Math`, `Set`, `Array`, `console`, `std`, `vector`, etc.): `#FFCB6B`
* **Propriedades / chaves** (`.length`, chaves JSON): `#F07178`
* **Strings e caracteres:** `#C3E88D`
* **Números:** `#F78C6C`
* **Operadores e pontuação** (`===`, `<=`, `+=`, `++`, `{ }`, `[ ]`, `( )`): `#89DDFF`
* **Comentários (`// ...`, `# ...`):** `#676E95` italic

---

## 4. Ilustrações na Capa e Slides Conceituais

* **Capa padrão:** título à esquerda + barrinha teal `#009688` sobre uma ilustração vetorial minimalista 16:9 com espaço negativo à esquerda (~45–50%) e arte conceitual à direita.
* **Regras obrigatórias de qualquer ilustração:**
  * Fundo sólido 100% uniforme `#212121` (sem gradientes, vinhetas ou bordas, para fundir perfeitamente no canvas).
  * **ZERO texto, letras ou números embutidos na imagem** (evita typos; adicione rótulos ou títulos como texto vetorial nativo do slide por cima da imagem).
* **Fallback sem gerador de imagem:** caso o agente não disponha de ferramenta/MCP de geração de imagem, crie um **SVG minimalista** limpo com as cores desta paleta ou entregue o prompt pronto ao usuário.
