# Tech Content Pack (Agent Skill)

Agent Skill para transformar qualquer tema técnico em um pacote didático completo em **português do Brasil (PT-BR)** em formato dark-mode minimalista, seguindo um fluxo rigoroso em **3 etapas com revisão humana**:

1. **Etapa 1 — Roteiro & Mini Artigo da Aula:** estrutura slide a slide (25–40 slides leves com 1 micro-mudança por clique) + mini artigo didático com diagramas Mermaid e Q&A.
2. **Etapa 2 — Apresentação no Google Slides (`gslides` CLI):** deck dark-mode (`#212121`), ilustrações minimalistas sem texto, janelas de código estilo macOS com syntax highlighting **One Dark**, notas do apresentador em todos os slides e validação visual obrigatória via PDF.
3. **Etapa 3 — Assets de Redes Sociais *(opcional)*:**
   - **YouTube:** 3 opções de título (ângulos diferentes), descrição pronta com capítulos (`00:00`) e 3 thumbnails `16:9` de alto CTR.
   - **LinkedIn:** infográfico vertical `3:4` + post pronto + sugestão de 1º comentário.
   - **Instagram:** carrossel de 7 slides `3:4` com identidade visual unificada + legenda pronta.

---

## Estrutura do Repositório

```text
skills/
└── tech-content-pack/
    ├── SKILL.md
    └── references/
        ├── design-system.md
        └── social-assets.md
```

---

## Como Instalar

### Via Skills CLI (`npx skills`)

```bash
npx skills add pedromtec/tech-content-pack
```

### Instalação Manual (Antigravity)

Copie a pasta `skills/tech-content-pack` para o diretório global de skills:

```bash
git clone https://github.com/pedromtec/tech-content-pack.git /tmp/tech-content-pack
mkdir -p ~/.gemini/config/skills
cp -r /tmp/tech-content-pack/skills/tech-content-pack ~/.gemini/config/skills/
```

---

## Pré-requisitos Recomendados

- **Plugin `gslides`** (Google Slides CLI) autenticado para criar, estilizar e exportar apresentações na Etapa 2.
- **Ferramenta/subagente de geração de imagens** (ex.: `image-generator` / Nano Banana) para a capa minimalista, thumbnails 16:9, infográfico 3:4 e carrossel do Instagram.

---

## Como Usar

Após instalar a skill, invoque no seu agente com `/tech-content-pack` ou peça naturalmente:

> *"Use a skill tech-content-pack para criar uma aula sobre Busca Binária em JavaScript."*

O agente sempre pausa entre uma etapa e outra para você revisar o roteiro antes de gerar os slides, e revisar os slides antes de gerar os assets de divulgação.

---

## Créditos e Inspirações

- **Design visual e didática dos slides:** inspirado nas aulas do canal **[CS50 (Harvard)](https://www.youtube.com/@cs50)** — foco em espaço negativo, dark mode limpo e revelação progressiva (1 micro-mudança por clique).
- **Syntax highlighting dos blocos de código:** baseado na paleta **One Dark**.
