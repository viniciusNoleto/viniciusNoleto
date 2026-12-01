# Hi, I'm Vinícius Nolêto 👋

**Mid-Level Full Stack Developer** · Vue / Nuxt · Next.js / React · Laravel · TypeScript · PostgreSQL<br/>
Boa Vista, Roraima, Brazil · Portuguese (native) · English (intermediate)

Coding since 2018 and working professionally as a developer since 2022. I build web products end to end: typed frontends in **Nuxt** and **Next.js**, REST APIs in **Laravel** and Nitro/Node, **PostgreSQL** schemas, and the Docker setup that ships them. Most recently, I was a full stack developer at [Mercado Eletrônico](https://institucional.me.com.br/), working on a large enterprise platform with Vue/Nuxt, React/Next.js and **Go**, and building **MCP servers** and AI chat features. Before that, I grew from intern to mid-level Vue/Nuxt developer at [A&3 Tecnologia](https://ae3tecnologia.com.br/). My public repos are where I go deeper on the full stack: real-time updates with Server-Sent Events, signed webhooks with retries, cookie-based auth with token rotation, a double-entry ledger in Go, and unit + E2E test suites.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/vinícius-nolêto-de-araújo/)
[![Email](https://img.shields.io/badge/noleto.vinicius.a@gmail.com-EA4335?style=flat&logo=gmail&logoColor=white)](mailto:noleto.vinicius.a@gmail.com)
[![Medium](https://img.shields.io/badge/Medium-000000?style=flat&logo=medium&logoColor=white)](https://medium.com/@noleto.vinicius.a)

---

## Featured projects

| Project | What it is | Stack |
|---|---|---|
| **[GoMoney](https://github.com/viniciusNoleto/erp-go-example)** | A small ERP covering sales, purchases, inventory and accounting, where every cent goes through a **double-entry ledger in TigerBeetle**. The API uses hexagonal architecture, and each type of ledger entry has its own animation. | **Go** · TigerBeetle · PostgreSQL · Next.js 16 · Mantine · TanStack Query |
| **[Mocked Payment Gateway](https://github.com/viniciusNoleto/mocked-payment-gateway)** | A fake **Pix** provider for testing payment integrations: charges with BR Code, HMAC-signed webhooks with retries, and a live dashboard over SSE. | Nuxt 4 (Nitro) · PostgreSQL · Drizzle · Vitest · Playwright |
| **[White Label Stock](https://github.com/viniciusNoleto/white-label-stock-api)** ([API](https://github.com/viniciusNoleto/white-label-stock-api) + [Web](https://github.com/viniciusNoleto/white-label-stock-web)) | An inventory system whose API is built as Controller → FormRequest → DTO → Action. It uses httpOnly cookie sessions with refresh-token rotation and locks rows while consuming stock. The web app is in three languages (pt-BR, es-MX, en-US). | **Laravel 13** · PHP 8.3+ · **Pest** · PostgreSQL · Angular SSR (signals) |
| **[White Label Utility List](https://github.com/viniciusNoleto/white-label-utility-list)** | Admins define the data model at runtime, and the app generates the forms, filters and `.xlsx` export. Includes role-based access. | **Next.js 16** · TanStack Query · Zustand · Drizzle · Vitest |
| **[Cross Poker](https://github.com/viniciusNoleto/cross-poker)** | An online card game for two teams of two, where plays are scored like poker hands with chips and multipliers. Partners can swap cards in secret, and all four players stay in sync over SSE. No login: you join with a nickname and a room code. It ships with full **observability**: OpenTelemetry traces, metrics and logs go through Grafana Alloy to Tempo, Prometheus and Loki, with game metrics, Grafana dashboards and alert rules. | **Next.js 16** · React 19 · PostgreSQL · Drizzle · Redis · OpenTelemetry · Grafana LGTM · Playwright |
| **[Storyweaver](https://github.com/viniciusNoleto/storyweaver)** | A tabletop RPG manager with two screens. The game master sees every number, and the shared TV gets real-time updates over SSE. | **Next.js 16** · React 19 · PostgreSQL · Drizzle · Playwright |

### Research

- **[form-validation-bench](https://github.com/viniciusNoleto/form-validation-bench)**: the code, benchmarks and experiments behind a paper called schema-driven granular form validation i'm working on. It applies one incremental pattern to **React, Vue and Angular** and compares **Yup and Zod**. Every number in the paper comes from this repo.

### Developer tools (Claude Code)

- **[interviewers-against-you](https://github.com/viniciusNoleto/interviewers-against-you)**: a plugin that runs a mock tech interview with a four-person panel and ends with a hiring verdict and a study plan.
- **[reviewers-against-you](https://github.com/viniciusNoleto/reviewers-against-you)**: a plugin for adversarial peer review. An editorial board of four reviewers and a devil's advocate critiques your manuscript and issues a decision before you submit.

### Also on my GitHub

- **[Portfolio](https://github.com/viniciusNoleto/portfolio)** ([live](https://vinicius-noleto-portfolio.vercel.app/)): a one-page portfolio in Nuxt with a Three.js scene rendered as ASCII.
- **[Code Grimoire](https://github.com/viniciusNoleto/code-grimoire)**: my study notes for Laravel, React, Vue, Nuxt, Next.js, Go and SQL, written like a book with one page per chapter. Built with Nuxt 4 + Nuxt Content, and all the content is Markdown.

---

## Tech stack

| | |
|---|---|
| **Frontend** | ![Vue](https://img.shields.io/badge/Vue-4FC08D?logo=vuedotjs&logoColor=white) ![Nuxt](https://img.shields.io/badge/Nuxt-00DC82?logo=nuxt&logoColor=white) ![Pinia](https://img.shields.io/badge/Pinia-FFD859?logo=pinia&logoColor=black) ![Next.js](https://img.shields.io/badge/Next.js-000000?logo=nextdotjs&logoColor=white) ![React](https://img.shields.io/badge/React-149ECA?logo=react&logoColor=white) ![TanStack Query](https://img.shields.io/badge/TanStack_Query-FF4154?logo=reactquery&logoColor=white) ![Mantine](https://img.shields.io/badge/Mantine-339AF0?logo=mantine&logoColor=white) ![Tailwind CSS](https://img.shields.io/badge/Tailwind-06B6D4?logo=tailwindcss&logoColor=white) ![Angular](https://img.shields.io/badge/Angular-DD0031?logo=angular&logoColor=white) |
| **Backend** | ![Laravel](https://img.shields.io/badge/Laravel-FF2D20?logo=laravel&logoColor=white) ![PHP](https://img.shields.io/badge/PHP-777BB4?logo=php&logoColor=white) ![Go](https://img.shields.io/badge/Go-00ADD8?logo=go&logoColor=white) ![Node.js](https://img.shields.io/badge/Node.js-339933?logo=nodedotjs&logoColor=white) ![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white) ![REST](https://img.shields.io/badge/REST_APIs-555555) ![SSE](https://img.shields.io/badge/Server--Sent_Events-555555) |
| **Data** | ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white) ![MySQL](https://img.shields.io/badge/MySQL-4479A1?logo=mysql&logoColor=white) ![Drizzle](https://img.shields.io/badge/Drizzle_ORM-C5F74F?logo=drizzle&logoColor=black) ![Eloquent](https://img.shields.io/badge/Eloquent-FF2D20?logo=laravel&logoColor=white) ![TigerBeetle](https://img.shields.io/badge/TigerBeetle-000000) |
| **Testing** | ![Pest](https://img.shields.io/badge/Pest-F472B6?logo=pest&logoColor=white) ![Vitest](https://img.shields.io/badge/Vitest-6E9F18?logo=vitest&logoColor=white) ![Testing Library](https://img.shields.io/badge/Testing_Library-E33332?logo=testinglibrary&logoColor=white) ![Playwright](https://img.shields.io/badge/Playwright-2EAD33?logo=playwright&logoColor=white) ![Zod](https://img.shields.io/badge/Zod-3E67B1?logo=zod&logoColor=white) |
| **DevOps & tools** | ![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white) ![nginx](https://img.shields.io/badge/nginx-009639?logo=nginx&logoColor=white) ![Linux](https://img.shields.io/badge/Linux-FCC624?logo=linux&logoColor=black) ![Git](https://img.shields.io/badge/Git-F05032?logo=git&logoColor=white) ![Figma](https://img.shields.io/badge/Figma-F24E1E?logo=figma&logoColor=white) |

---

## Experience

- **[Mercado Eletrônico](https://institucional.me.com.br/)**: Mid-level Full Stack Developer
- **[A&3 Tecnologia](https://ae3tecnologia.com.br/)**: Laravel / Vue intern → Junior III Vue developer → Mid-level I Vue / Nuxt developer
- **[ITERAIMA](http://www.iteraima.rr.gov.br/)**, Roraima's state land and colonization institute: Full Stack Developer

## Education

- Postgraduate in Software Engineering Applied to AI, [UNIPDS](https://unipds.com.br/) *(in progress)*
- Systems Analysis and Development, [Estácio](https://estacio.br/) *(completed)*

## Writing

- [*Uma proposta para uma arquitetura BFF (Backend for Front-End) mais célere para aplicações Vue.js robustas*](https://medium.com/@noleto.vinicius.a/uma-proposta-para-uma-arquitetura-bff-backend-for-front-end-mais-c%C3%A9lere-para-aplica%C3%A7%C3%B5es-vue-js-cf9b29f987ec) (Medium, PT-BR)
- [*Como fazer uma aplicação completamente protegida com Nuxt*](https://medium.com/@noleto.vinicius.a/como-fazer-uma-aplica%C3%A7%C3%A3o-completamente-protegida-com-nuxt-4d68f059ce5c) (Medium, PT-BR)

## Awards

- 🏆 **1st place overall, NASA Space Apps Boa Vista 2023** (Oct 2023, NASA and Boa Vista City Hall): *Safe Dive*, built with team In Water. A prototype app for checking water quality, reporting problems and raising awareness about the extinction of aquatic animals.
- 🏆 **1st place, Agrotech Expoferr 2023** (Nov 2023, Sebrae and the Government of Roraima): *Green Eye*. In 32 hours, I built a Laravel API connected to WhatsApp: a farmer sends a photo of a plant and gets back the pest identified by Google Vertex.
- 🏆 **1st place, Hackatur 2024** (May 2024, Sebrae, Salão Internacional de Turismo): *Tourism Flow*. Tourist routes as overlapping graphs: OpenLayers maps that filter itineraries from several agencies and build each visitor's path. I built the front end and the Docker deploy.

<details>
<summary>University projects</summary>

- **[NAV processor](https://github.com/viniciusNoleto/Processor_NAV-LOGISIM-CIRC)**: an 8-bit processor designed and simulated in Logisim, my final project for Computer Architecture at UFRR. Also from that course: a [bus evaluation](https://github.com/viniciusNoleto/Electronic_Components_Example-LOGISIM-CIRC) of an 8-bit processor.
- **[Compreendendo Circuitos Digitais](https://github.com/viniciusNoleto/Compreendendo_Circuitos_Digitais-WEB)**: an educational web game for learning digital circuits, built for a project shared by three courses.

</details>

<details>
<summary>Just for fun</summary>

- **[Space Engineer](https://tic80.com/play?cart=1911)** ([source](https://github.com/viniciusNoleto/Space_Engeneer-Tic-80-JS)): my first game, made in JavaScript on TIC-80. A 16-bit-style space game mixed with Tetris, with five ships that each have their own power.
- **[F\*ck This Image](https://github.com/viniciusNoleto/fuck-this-image)**: a 2000s-style static site that ruins the quality of images and GIFs in the browser with JPEG recompression, deep fry and GIF frame re-encoding. Nothing is uploaded.

</details>
