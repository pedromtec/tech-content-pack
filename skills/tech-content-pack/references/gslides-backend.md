# Backend Google Slides (`gslides` CLI)

Carregue este guia **apenas** quando o ambiente tiver o CLI `gslides` instalado e autenticado. Para regras visuais gerais (cores, fontes, ritmo e zona livre de câmera), siga [design-system.md](./design-system.md).

## 1. Fluxo em 2 Passos (Criação + Syntax Highlighting One Dark)

Como `add-textbox` não retorna placeholder ID dentro do mesmo batch, execute em **2 passos**:

1. **Pass 0 (opcional, se houver imagens full-bleed):** crie os slides em branco (`#212121`), delete os placeholders padrão `i0` e `i1` da capa (`p`) e insira primeiro as imagens via `gslides mutate insert-image-from-file` (`--x 0 --y 0 --width 720 --height 405`) para garantir que fiquem no fundo do z-order.
2. **Pass 1:** adicione todos os shapes, conectores, caixas de texto e notas do apresentador (`set-notes`) via `gslides mutate batch <PRES_ID> -f pass1.json --json` (dividindo em lotes de ~250–350 ops em apresentações grandes).
3. **Pass 2:** leia `gslides readonly info <PRES_ID> --json` para obter os `objectId` criados e aplique:
   - `style-shape` para bordas finas (`#3A404D` `1.0pt` em editores/cards escuros; `#009688` / `#E65100` / `#2E7D32` / `#F07178` `1.2pt` em cards de destaque).
   - `style-text` token a token (índices `start`/`end`) para syntax highlighting One Dark nas janelas de código e destaque de número de linha ativo no gutter.

## 2. Pegadinhas e Boas Práticas do `gslides`

* **Sempre deletar placeholders padrão da capa (`p`):** comece com `delete-element` em `i0` e `i1`.
* **Nunca usar `resize-element` nem `move-element` em shapes/textboxes existentes:** ambos aplicam transformações que distorcem a escala/dimensão real do elemento no Slides API. Para mover ou redimensionar, sempre faça `delete-element` + `add-shape`/`add-textbox` nas coordenadas exatas.
* **Janela de editor estilo macOS sem "orelhas" nos cantos:** em `ROUND_RECTANGLE`, um retângulo reto no topo vaza pelos cantos arredondados. Prefira um único `ROUND_RECTANGLE` (`#1A1D24`, borda `#3A404D`), 3 bolinhas `ELLIPSE` (`8×8`), o nome do arquivo centralizado e uma **linha divisória fina horizontal** (`add-line`, `#2E3440`, `1pt`, com folga de `12pt` nas laterais).
* **Números de linha alinhados ao código:** use dois `add-textbox` lado a lado (gutter `align: "right"` e código `align: "left"`) com exatamente os mesmos `y`, `height`, `font_size`, `line_spacing`, `font_family: "Roboto Mono"` e `content_alignment: "TOP"`.
* **Caixinhas de vetores, matrizes e tabelas:** use `add-textbox` individuais com `"content_alignment": "MIDDLE"` e `"alignment": "center"` em vez de `add-table`, garantindo alinhamento vertical perfeito.
* **Conectores ortogonais:** prefira `add-line` com `width: 0` ou `height: 0` para setas retas limpas.
* **Reordenação de slides (`reorder-slide`):** `position` é avaliado *antes* da remoção do slide de origem. Ao mover para uma posição anterior (`source > target`), passe `position = target`; ao mover para uma posição posterior (`source < target`), passe `position = target + 1`.
* **Validação visual obrigatória:** exporte o deck completo em PDF com `gslides readonly export <PRES_ID> <tmp>/deck.pdf --format pdf` e inspecione visualmente todas as páginas (evite depender de `export-thumbnail` em ambientes com proxy restrito).
