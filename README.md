<div align="center">

# SX System

Português | [English](README.en.md)

Site de apresentação pessoal com blog e contato, acompanhado de um **painel administrativo desktop** e de uma **API própria** que alimenta os dois.

![Next.js](https://img.shields.io/badge/Next.js_15-000000?style=for-the-badge&logo=nextdotjs&logoColor=white)
![Tauri](https://img.shields.io/badge/Tauri-24C8DB?style=for-the-badge&logo=tauri&logoColor=white)
![React](https://img.shields.io/badge/React-61DAFB?style=for-the-badge&logo=react&logoColor=black)
![NestJS](https://img.shields.io/badge/NestJS-E0234E?style=for-the-badge&logo=nestjs&logoColor=white)
![Prisma](https://img.shields.io/badge/Prisma-2D3748?style=for-the-badge&logo=prisma&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)

</div>

## Sobre o projeto

O SX System é um sistema completo para uma presença pessoal na web. Ele tem três partes que trabalham juntas:

- **sx-web**: o site público, feito em Next.js, com página inicial, blog e página de contato.
- **sx-desktop**: um aplicativo desktop em Tauri + React para o administrador publicar no blog, ler as mensagens recebidas e editar o conteúdo do site sem tocar em código.
- **sx-api**: a API em NestJS que concentra autenticação, usuários, blog, mensagens e configurações do site, com PostgreSQL via Prisma.

A ideia é que tudo o que aparece no site (avatar principal, links de redes sociais, posts) seja gerenciado pelo painel, e que o site apenas consuma esses dados.

## Funcionalidades

### Site público (sx-web)

- Página inicial dividida em seções, com o avatar principal vindo da API.
- Blog que lista as publicações feitas no painel; o HTML dos posts é sanitizado com DOMPurify antes de ser renderizado.
- Página de contato com os links de redes sociais configurados no painel e um formulário que envia mensagens para a API.
- Tema claro e escuro com `next-themes` e menu mobile em drawer (`vaul`).

### Painel administrativo (sx-desktop)

- Login, recuperação de senha, redefinição por token e verificação de e-mail.
- Rotas protegidas e rota exclusiva para visitantes não autenticados.
- Dashboard com resumo do blog e das mensagens.
- Editor de texto rico (React Quill, com suporte a emojis) para escrever posts.
- Leitura das mensagens enviadas pelo formulário de contato.
- Configurações: conta, alteração de senha, avatar, preferências, contatos e conteúdo do site (avatar principal e links de Gmail, Instagram, Facebook e WhatsApp).
- Renovação automática da sessão: um interceptor do Axios detecta `401` e chama `/refresh` antes de repetir a requisição.

### API (sx-api)

- Autenticação com Passport (Local, JWT e JWT de refresh), senhas com bcrypt e controle de acesso por papéis (`User` e `Admin`) com guards e decorators próprios.
- E-mails transacionais com templates Handlebars para confirmação de conta e recuperação de senha.
- CRUD de usuários, posts do blog, mensagens de contato e configuração do site.
- Upload de imagens com Multer e duas estratégias de gravação: imagens acima de 1 MB passam por um compressor em Python (Pillow), as demais são salvas direto.

## Arquitetura

```mermaid
flowchart LR
    Visitor["Visitante"] --> Web["sx-web<br/>Next.js 15"]
    Admin["Administrador"] --> Desktop["sx-desktop<br/>Tauri + React"]

    Web -- "fetch: site, blog, message" --> API["sx-api<br/>NestJS :3003"]
    Desktop -- "Axios + JWT / refresh" --> API

    API --> DB[("PostgreSQL<br/>Prisma")]
    API --> Mail["SMTP<br/>Nest Mailer + Handlebars"]
    API --> Img["Compressor de imagem<br/>Python / Pillow"]
```

## Tecnologias

### Site (sx-web)

| Tecnologia | Para quê |
|---|---|
| Next.js 15 (App Router) + React 19 | Páginas do site, com dados buscados no servidor |
| TypeScript | Tipagem dos serviços e componentes |
| Tailwind CSS + Sass | Estilização |
| shadcn/ui (Radix UI) | Dialog, dropdown, toast, tooltip |
| tailwind-variants, CVA, tailwind-merge | Variantes de componentes |
| Iconify (Tailwind plugin) + Lucide | Ícones |
| next-themes | Tema claro/escuro |
| vaul | Drawer no mobile |
| DOMPurify | Sanitização do HTML dos posts |

### Painel (sx-desktop)

| Tecnologia | Para quê |
|---|---|
| Tauri (Rust) | Empacotamento como aplicativo desktop |
| React 18 + Vite + TypeScript | Interface do painel |
| React Router | Rotas públicas, protegidas e de login |
| TanStack Query | Busca e cache dos dados da API |
| Redux Toolkit | Estado global (avatar do usuário) |
| Axios com interceptors | Token de acesso e renovação automática da sessão |
| React Hook Form + Zod | Formulários e validação |
| React Quill + quill-emoji | Editor dos posts do blog |
| shadcn/ui (Radix UI), react-day-picker, @react-input/mask | Componentes de interface, datas e máscaras |
| Tailwind CSS + Sass | Estilização |

### API (sx-api)

| Tecnologia | Para quê |
|---|---|
| NestJS 10 | Módulos, controllers, guards, pipes e decorators |
| Prisma + PostgreSQL | Modelagem e acesso aos dados (`users`, `blogMessages`, `message`, `siteConfig`) |
| Passport (local, jwt) + @nestjs/jwt | Login, token de acesso e token de refresh |
| bcrypt | Hash de senhas |
| class-validator + class-transformer | Validação dos DTOs |
| @nestjs-modules/mailer + Handlebars | E-mails de confirmação e recuperação de senha |
| Multer + fs-extra | Upload e armazenamento de imagens |
| Python + Pillow (PyInstaller) | Redimensionamento e compressão de imagens, inclusive GIFs animados |
| cookie-parser, date-fns-tz, uuid | Cookies, fuso horário e identificadores |
| Jest + Supertest | Testes |

### Infraestrutura

| Tecnologia | Para quê |
|---|---|
| Docker + Docker Compose | API, banco e painel (versão web) em uma rede própria |
| PostgreSQL | Banco de dados |
| Nginx e Oracle Cloud | Proxy reverso e hospedagem |

## Destaques técnicos

**Strategy para gravação de imagens.** O serviço de usuários escolhe a estratégia de gravação pelo tamanho do arquivo: `CompressImageSaveStrategy` para imagens acima de 1 MB e `DefaultImageSaveStrategy` para as demais. A compressão roda um script Python com Pillow, empacotado com PyInstaller, que redimensiona mantendo a proporção e trata cada quadro de GIFs animados.

**Sessão com refresh token.** A API emite token de acesso e token de refresh com estratégias separadas no Passport. No painel, um interceptor do Axios intercepta respostas `401`, renova a sessão em `/refresh` e repete a requisição original sem o usuário perceber.

**Autorização por papéis.** Um decorator `@Roles()` e um `RolesGuard` combinados com o `JwtAuthGuard` restringem rotas: listar e criar usuários é exclusivo de `Admin`, enquanto publicar no blog e editar o site vale para `User` e `Admin`. Decorators próprios também extraem o usuário autenticado (`@ReqUser`) e cookies.

**Fluxos por e-mail.** Confirmação de conta e recuperação de senha usam tokens com validade de 1 hora e templates Handlebars enviados pelo Nest Mailer.

**Conteúdo gerenciável.** O site busca avatar, redes sociais e posts na API a cada acesso, então qualquer alteração feita no painel aparece no site sem novo deploy.

## Estrutura do projeto

```
sx-system/
├── sx-web/                 # site público (Next.js)
│   └── src/
│       ├── app/            # (home), blog, contato
│       ├── components/
│       └── services/       # blog, message, siteConfig
├── sx-desktop/             # painel administrativo (Tauri + React)
│   ├── src/
│   │   ├── pages/          # auth, dashboard, blog, message, configuracoes
│   │   ├── routers/        # rotas protegidas e de login
│   │   ├── services/       # chamadas à API e interceptors do Axios
│   │   └── stores/         # Redux Toolkit
│   └── src-tauri/          # projeto Rust do Tauri
├── sx-api/                 # API (NestJS)
│   ├── prisma/             # schema e migrations
│   ├── src/
│   │   ├── entities/       # user, blog, message, site-config
│   │   ├── security/       # auth, guards, bcrypt
│   │   └── utils/          # imagens (strategies) e compressor Python
│   └── templates/          # e-mails Handlebars
├── docker-compose.yml
└── .env.template
```

## Como executar

### Com Docker

1. Copie `.env.template` para `.env` e preencha as variáveis (URL da API, banco de dados e transporte de e-mail).
2. Suba os serviços:

```bash
docker compose up -d --build
```

| Serviço | Porta |
|---|---|
| sx-api | 3003 |
| sx-desktop (versão web, servida com `serve`) | 9002 |
| PostgreSQL | 5436 |

### Em desenvolvimento

```bash
# API
cd sx-api
pnpm install
npx prisma migrate dev
pnpm start:dev

# Site
cd sx-web
pnpm install
pnpm dev

# Painel desktop (requer Rust para o Tauri)
cd sx-desktop
pnpm install
pnpm tauri dev
```

## Autor

**Gabriel Valentim Xavier de Arruda**, desenvolvedor de software Full Stack e Tech Lead, com foco em Frontend.

[![Portfólio](https://img.shields.io/badge/Portfólio-valentim.software-8B6CF0?style=flat-square)](https://valentim.software)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-valentim--gab-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/valentim-gab)
[![GitHub](https://img.shields.io/badge/GitHub-Valentim--Gab-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/Valentim-Gab)
