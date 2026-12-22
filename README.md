# Tech Content Pack (Agent Skill)

Agent Skill portável para transformar qualquer tema técnico em um pacote didático completo em **português do Brasil (PT-BR)** em formato dark-mode minimalista, seguindo um fluxo rigoroso em **3 etapas com revisão humana**:

1. **Etapa 1 — Roteiro & Mini Artigo da Aula:** estrutura slide a slide (25–42 slides leves com 1 micro-mudança por clique) + mini artigo didático com diagramas Mermaid e Q&A.
2. **Etapa 2 — Apresentação de Slides:** deck dark-mode (`#212121`), janelas de código estilo macOS com syntax highlighting **One Dark**, área segura opcional para câmera em gravações, notas do apresentador em todos os slides e validação visual obrigatória. Funciona com **Google Slides (`gslides` CLI / MCP)** ou gera deck portátil local (**PPTX**, **Slidev**, **Marp** ou **HTML**).
3. **Etapa 3 — Assets de Redes Sociais *(opcional)*:**
   - **YouTube:** 3 opções de título (ângulos diferentes), descrição pronta com capítulos (`00:00`) e 3 thumbnails `16:9` de alto CTR.
   - **LinkedIn:** infográfico vertical `3:4` + post pronto + sugestão de 1º comentário.
   - **Instagram:** carrossel de 7 slides `3:4` com identidade visual unificada + legenda pronta.

---

## Compatibilidade

Compatível com qualquer agente que siga o padrão aberto **Agent Skills**: **Claude Code**, **Cursor**, **OpenAI Codex**, **Antigravity**, **Windsurf**, entre outros.

- **Sem plugin de Google Slides?** O agente usa o mesmo design system para gerar `.pptx` (que pode ser importado no Google Slides, PowerPoint ou Keynote) ou slides em Markdown/HTML (Slidev/Marp).
- **Sem gerador de imagens configurado?** O agente cria SVGs minimalistas para diagramas/capas e entrega os prompts prontos para gerar thumbnails, infográficos e carrosséis externamente.

---

## Estrutura do Repositório

```text
skills/
└── tech-content-pack/
    ├── SKILL.md
    └── references/
        ├── design-system.md     # Paleta, tipografia, One Dark e ritmo didático (agnóstico)
        ├── gslides-backend.md   # Guia opcional para criação direta via gslides CLI
        └── social-assets.md     # Templates de YouTube, LinkedIn e Carrossel Instagram
```

---

## Como Instalar

### Universal via Skills CLI (`npx skills`)

```bash
npx skills add pedromtec/tech-content-pack
```

### Instalação Manual por Agente

Clone o repositório e copie `skills/tech-content-pack` para o diretório de skills do seu agente:

```bash
git clone https://github.com/pedromtec/tech-content-pack.git /tmp/tech-content-pack
```

| Agente | Diretório de destino |
|:---|:---|
| **Claude Code** | `~/.claude/skills/tech-content-pack` *(ou `.claude/skills/` no projeto)* |
| **Cursor** | `~/.cursor/skills/tech-content-pack` *(ou `.cursor/skills/` no projeto)* |
| **Codex** | `~/.codex/skills/tech-content-pack` *(ou `.agents/skills/` no projeto)* |
| **Antigravity** | `~/.gemini/config/skills/tech-content-pack` |

Exemplo para Claude Code:

```bash
mkdir -p ~/.claude/skills
cp -r /tmp/tech-content-pack/skills/tech-content-pack ~/.claude/skills/
```

---

## Integrações Opcionais (Recomendadas)

- **Google Slides (`gslides` CLI ou MCP):** para criar e estilizar a apresentação diretamente na sua conta Google na Etapa 2.
- **Tool/MCP de geração de imagens** (ex.: Gemini/Imagen, OpenAI Image ou gerador nativo do agente): para gerar ilustrações da capa, thumbnails 16:9, infográfico 3:4 e carrossel de 7 slides automaticamente.

---

## Como Usar

Após instalar a skill, invoque com `/tech-content-pack` (quando suportado) ou peça naturalmente:

> *"Use a skill tech-content-pack para criar uma aula sobre Notação Big O em JavaScript."*

O agente sempre pausa entre uma etapa e outra para você revisar o roteiro antes de gerar os slides, e revisar os slides antes de gerar os assets de divulgação.

---

## Créditos e Inspirações

- **Design visual e didática dos slides:** inspirado nas aulas do canal **[CS50 (Harvard)](https://www.youtube.com/@cs50)** — foco em espaço negativo, dark mode limpo e revelação progressiva (1 micro-mudança por clique).
- **Syntax highlighting dos blocos de código:** baseado na paleta **One Dark**.
