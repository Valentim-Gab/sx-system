<div align="center">

# SX System

[Português](README.md) | English

A personal presentation website with blog and contact page, backed by a **desktop admin panel** and a **custom API** that powers both.

![Next.js](https://img.shields.io/badge/Next.js_15-000000?style=for-the-badge&logo=nextdotjs&logoColor=white)
![Tauri](https://img.shields.io/badge/Tauri-24C8DB?style=for-the-badge&logo=tauri&logoColor=white)
![React](https://img.shields.io/badge/React-61DAFB?style=for-the-badge&logo=react&logoColor=black)
![NestJS](https://img.shields.io/badge/NestJS-E0234E?style=for-the-badge&logo=nestjs&logoColor=white)
![Prisma](https://img.shields.io/badge/Prisma-2D3748?style=for-the-badge&logo=prisma&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)

</div>

## About

SX System is a complete system for a personal web presence. It has three parts that work together:

- **sx-web**: the public website, built with Next.js, with a home page, blog and contact page.
- **sx-desktop**: a Tauri + React desktop app where the administrator writes blog posts, reads incoming messages and edits the site's content without touching code.
- **sx-api**: the NestJS API that handles authentication, users, blog, messages and site settings, with PostgreSQL through Prisma.

Everything shown on the site (main avatar, social links, posts) is managed from the panel, and the site only consumes that data.

## Features

### Public website (sx-web)

- Home page split into sections, with the main avatar loaded from the API.
- Blog listing the posts published from the panel; post HTML is sanitized with DOMPurify before rendering.
- Contact page with the social links set in the panel and a form that sends messages to the API.
- Light and dark theme with `next-themes` and a mobile drawer menu (`vaul`).

### Admin panel (sx-desktop)

- Login, password recovery, token-based password reset and email verification.
- Protected routes and a route only for signed-out visitors.
- Dashboard summarizing the blog and the messages.
- Rich text editor (React Quill, with emoji support) for writing posts.
- Reading the messages sent through the contact form.
- Settings: account, password change, avatar, preferences, contacts and site content (main avatar and Gmail, Instagram, Facebook and WhatsApp links).
- Automatic session renewal: an Axios interceptor catches `401`, calls `/refresh` and retries the request.

### API (sx-api)

- Authentication with Passport (Local, JWT and refresh JWT), bcrypt password hashing and role-based access (`User` and `Admin`) with custom guards and decorators.
- Transactional emails with Handlebars templates for account confirmation and password recovery.
- CRUD for users, blog posts, contact messages and site settings.
- Image upload with Multer and two saving strategies: images over 1 MB go through a Python (Pillow) compressor, the rest are saved as is.

## Architecture

```mermaid
flowchart LR
    Visitor["Visitor"] --> Web["sx-web<br/>Next.js 15"]
    Admin["Administrator"] --> Desktop["sx-desktop<br/>Tauri + React"]

    Web -- "fetch: site, blog, message" --> API["sx-api<br/>NestJS :3003"]
    Desktop -- "Axios + JWT / refresh" --> API

    API --> DB[("PostgreSQL<br/>Prisma")]
    API --> Mail["SMTP<br/>Nest Mailer + Handlebars"]
    API --> Img["Image compressor<br/>Python / Pillow"]
```

## Tech stack

### Website (sx-web)

| Technology | Used for |
|---|---|
| Next.js 15 (App Router) + React 19 | Site pages, with data fetched on the server |
| TypeScript | Typing for services and components |
| Tailwind CSS + Sass | Styling |
| shadcn/ui (Radix UI) | Dialog, dropdown, toast, tooltip |
| tailwind-variants, CVA, tailwind-merge | Component variants |
| Iconify (Tailwind plugin) + Lucide | Icons |
| next-themes | Light/dark theme |
| vaul | Mobile drawer |
| DOMPurify | Sanitizing post HTML |

### Panel (sx-desktop)

| Technology | Used for |
|---|---|
| Tauri (Rust) | Packaging as a desktop app |
| React 18 + Vite + TypeScript | Panel UI |
| React Router | Public, protected and login routes |
| TanStack Query | Fetching and caching API data |
| Redux Toolkit | Global state (user avatar) |
| Axios with interceptors | Access token and automatic session renewal |
| React Hook Form + Zod | Forms and validation |
| React Quill + quill-emoji | Blog post editor |
| shadcn/ui (Radix UI), react-day-picker, @react-input/mask | UI components, dates and input masks |
| Tailwind CSS + Sass | Styling |

### API (sx-api)

| Technology | Used for |
|---|---|
| NestJS 10 | Modules, controllers, guards, pipes and decorators |
| Prisma + PostgreSQL | Data modeling and access (`users`, `blogMessages`, `message`, `siteConfig`) |
| Passport (local, jwt) + @nestjs/jwt | Login, access token and refresh token |
| bcrypt | Password hashing |
| class-validator + class-transformer | DTO validation |
| @nestjs-modules/mailer + Handlebars | Confirmation and password recovery emails |
| Multer + fs-extra | Image upload and storage |
| Python + Pillow (PyInstaller) | Image resizing and compression, including animated GIFs |
| cookie-parser, date-fns-tz, uuid | Cookies, time zones and identifiers |
| Jest + Supertest | Testing |

### Infrastructure

| Technology | Used for |
|---|---|
| Docker + Docker Compose | API, database and panel (web build) on their own network |
| PostgreSQL | Database |
| Nginx and Oracle Cloud | Reverse proxy and hosting |

## Technical highlights

**Strategy pattern for saving images.** The user service picks the saving strategy by file size: `CompressImageSaveStrategy` for images over 1 MB and `DefaultImageSaveStrategy` for the rest. Compression runs a Python script with Pillow, packaged with PyInstaller, that resizes while keeping the aspect ratio and handles every frame of animated GIFs.

**Session with refresh token.** The API issues access and refresh tokens with separate Passport strategies. In the panel, an Axios interceptor catches `401` responses, renews the session at `/refresh` and retries the original request without the user noticing.

**Role-based authorization.** A `@Roles()` decorator and a `RolesGuard` combined with `JwtAuthGuard` restrict routes: listing and creating users is `Admin` only, while posting to the blog and editing the site is allowed for `User` and `Admin`. Custom decorators also extract the authenticated user (`@ReqUser`) and cookies.

**Email flows.** Account confirmation and password recovery use tokens valid for 1 hour and Handlebars templates sent with Nest Mailer.

**Manageable content.** The site fetches the avatar, social links and posts from the API on each visit, so any change made in the panel shows up on the site without a new deploy.

## Project structure

```
sx-system/
├── sx-web/                 # public website (Next.js)
│   └── src/
│       ├── app/            # (home), blog, contato
│       ├── components/
│       └── services/       # blog, message, siteConfig
├── sx-desktop/             # admin panel (Tauri + React)
│   ├── src/
│   │   ├── pages/          # auth, dashboard, blog, message, configuracoes
│   │   ├── routers/        # protected and login routes
│   │   ├── services/       # API calls and Axios interceptors
│   │   └── stores/         # Redux Toolkit
│   └── src-tauri/          # Tauri Rust project
├── sx-api/                 # API (NestJS)
│   ├── prisma/             # schema and migrations
│   ├── src/
│   │   ├── entities/       # user, blog, message, site-config
│   │   ├── security/       # auth, guards, bcrypt
│   │   └── utils/          # images (strategies) and Python compressor
│   └── templates/          # Handlebars emails
├── docker-compose.yml
└── .env.template
```

## Getting started

### With Docker

1. Copy `.env.template` to `.env` and fill in the variables (API URL, database and email transport).
2. Start the services:

```bash
docker compose up -d --build
```

| Service | Port |
|---|---|
| sx-api | 3003 |
| sx-desktop (web build, served with `serve`) | 9002 |
| PostgreSQL | 5436 |

### For development

```bash
# API
cd sx-api
pnpm install
npx prisma migrate dev
pnpm start:dev

# Website
cd sx-web
pnpm install
pnpm dev

# Desktop panel (requires Rust for Tauri)
cd sx-desktop
pnpm install
pnpm tauri dev
```

## Author

**Gabriel Valentim Xavier de Arruda**, Full Stack software developer and Tech Lead, focused on Frontend.

[![Portfolio](https://img.shields.io/badge/Portfolio-valentim.software-8B6CF0?style=flat-square)](https://valentim.software)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-valentim--gab-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/valentim-gab)
[![GitHub](https://img.shields.io/badge/GitHub-Valentim--Gab-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/Valentim-Gab)
