# Skilline — Single Page

A single-page landing page for a fictional online learning platform, built with HTML and CSS from a simulated client brief.

**English** · [Português](#português)

## Overview

Live version: <https://wendelljca.github.io/skilline-single-page/>.

Skilline is a marketing one-pager for an edtech product. The page walks a visitor from the value proposition to social proof, product pillars, features, integrations, testimonials and news, ending with a newsletter call to action. Everything lives in one HTML document with anchor-based navigation and a single stylesheet. The focus is on layout, typography and reusable UI sections in a single HTML file.

## Page sections

1. **Hero and navigation** — logo, anchor links to Careers, Features, Feedback and About Us, Login / Sign Up buttons, the headline "Studying Online is now much easier", a "Join for free" call to action and a "Watch how it works" button.
2. **Social proof** — "Trusted by 5,000+ Companies Worldwide" with Google, Netflix, Airbnb, Amazon, Facebook and Grab logos.
3. **Careers / product pillars** — three cards: online billing, invoicing and contracts; easy scheduling and attendance tracking; customer tracking.
4. **About Skilline** — "What is Skilline?" with separate calls to action for instructors and students.
5. **Virtual classroom** — split section with an illustration and a "Learn more" link.
6. **Features** — five alternating image/text rows covering classroom UI, teaching tools, assessments and quizzes, class management and one-on-one discussions.
7. **Integrations** — a "200+ educational tools and platforms" message with OneDrive, Box, Google Drive and Teams icons.
8. **Feedback / testimonials** — rating copy and a "Write your assessment" call to action.
9. **Latest news and resources** — one featured article plus three secondary items.
10. **Footer** — newsletter subscription form, legal links, copyright and a back-to-top button.

## Features

- One-page layout with anchor navigation (`#home`, `#career`, `#about_us`, `#features`, `#feedback`, `#rodape`).
- Reusable visual language: white cards, soft shadows, rounded corners, orange accents and navy headings.
- Alternating feature rows that create a zig-zag reading rhythm.
- Google Fonts (Poppins) applied across the whole page.
- Centered, desktop-oriented layout with a large hero area.
- All buttons and forms are static placeholders — there is no JavaScript or backend.

## Tech stack

HTML5 and CSS3 (Flexbox, positioning, hover transitions) with Google Fonts Poppins via CDN. No JavaScript, framework or build step.

## Project structure

```text
skilline-single-page/
├── index.html   # All page sections and anchor navigation
└── estilo.css   # Layout, colors, typography and component styles
```

> **Asset note:** the HTML references images under `imagens/` (logo, hero illustration, company logos and icons). Those binary files are not part of this code-only repository, so images will appear as empty placeholders until the folder is restored.

## Getting started

No build or server is required.

1. Clone the repository:

   ```bash
   git clone https://github.com/Wendelljca/skilline-single-page.git
   ```

2. Open `index.html` in a browser — or serve the folder locally:

   ```bash
   python3 -m http.server 8000
   # http://localhost:8000
   ```

## Notes

- The stylesheet is desktop-first and does not define responsive breakpoints, so narrow screens may crop or overlap content.
- Login, Sign Up and Join buttons submit GET forms that scroll to sections or do nothing; there is no authentication.
- All copy is in English, while the source comments are in Portuguese.
- Without the `imagens/` folder the hierarchy and colors remain, but illustrations and company logos are missing.

## Course context

Course project (November 2026) built from a simulated client brief, focused on semantic HTML structure and CSS layout.

---

## Português

### Visão geral

Versão publicada: <https://wendelljca.github.io/skilline-single-page/>.

Skilline é uma landing page de marketing para um produto de educação online. A página conduz o visitante da proposta de valor até prova social, pilares do produto, recursos, integrações, depoimentos e notícias, terminando com uma chamada para assinar a newsletter. Tudo está em um único documento HTML, com navegação por âncoras e uma folha de estilos. O projeto foi feito como atividade de curso a partir de um brief de cliente.

### Seções da página

1. **Hero e navegação** — logo, links de âncora para Careers, Features, Feedback e About Us, botões de Login / Sign Up, título "Studying Online is now much easier", chamada "Join for free" e botão "Watch how it works".
2. **Prova social** — "Trusted by 5,000+ Companies Worldwide" com logos de Google, Netflix, Airbnb, Amazon, Facebook e Grab.
3. **Pilares do produto** — três cartões: cobrança, faturamento e contratos online; agendamento e controle de presença; acompanhamento de clientes.
4. **Sobre a Skilline** — "What is Skilline?" com chamadas separadas para instrutores e alunos.
5. **Sala de aula virtual** — seção dividida com ilustração e link "Learn more".
6. **Recursos** — cinco linhas alternadas de imagem e texto sobre interface da sala, ferramentas de ensino, avaliações e quizzes, gestão de turma e discussões individuais.
7. **Integrações** — mensagem de "200+ ferramentas e plataformas educacionais" com ícones de OneDrive, Box, Google Drive e Teams.
8. **Depoimentos** — texto sobre avaliações e chamada "Write your assessment".
9. **Últimas notícias e recursos** — uma matéria em destaque e três itens secundários.
10. **Rodapé** — formulário de newsletter, links legais, copyright e botão de voltar ao topo.

### Funcionalidades

- Layout de página única com navegação por âncoras (`#home`, `#career`, `#about_us`, `#features`, `#feedback`, `#rodape`).
- Linguagem visual reutilizável: cartões brancos, sombras suaves, cantos arredondados, destaques em laranja e títulos em azul-escuro.
- Linhas de recursos alternadas, criando um ritmo de leitura em zigue-zague.
- Google Fonts (Poppins) aplicada em toda a página.
- Layout centralizado e orientado para desktop, com uma área de destaque ampla.
- Todos os botões e formulários são placeholders estáticos — não há JavaScript nem backend.

### Tecnologias

HTML5 e CSS3 (Flexbox, posicionamento e transições de hover) com Google Fonts Poppins via CDN. Sem JavaScript, framework ou build.

### Estrutura

```text
skilline-single-page/
├── index.html   # Todas as seções e a navegação por âncoras
└── estilo.css   # Layout, cores, tipografia e estilos dos componentes
```

> **Observação sobre assets:** o HTML referencia imagens em `imagens/` (logo, ilustração do hero, logos das empresas e ícones). Esses arquivos binários não fazem parte deste repositório somente de código, então as imagens aparecerão como espaços vazios até a pasta ser restaurada.

### Como executar

Não precisa de build nem de servidor.

1. Clone o repositório:

   ```bash
   git clone https://github.com/Wendelljca/skilline-single-page.git
   ```

2. Abra `index.html` no navegador — ou sirva a pasta localmente:

   ```bash
   python3 -m http.server 8000
   # http://localhost:8000
   ```

### Observações

- A folha de estilos é orientada para desktop e não define breakpoints, então telas estreitas podem cortar ou sobrepor conteúdo.
- Os botões Login, Sign Up e Join enviam formulários GET que rolam para seções ou não fazem nada; não há autenticação.
- Todo o texto está em inglês, enquanto os comentários do código estão em português.
- Sem a pasta `imagens/`, a hierarquia e as cores permanecem, mas as ilustrações e os logos das empresas ficam ausentes.

### Contexto do projeto

Projeto de curso (novembro de 2026) com brief de cliente simulado, com foco em estrutura HTML semântica e layout em CSS.
