# MSNS 2.0 — M. S. Naz High School Web Platform

[![CI](https://github.com/H410M-H/msns2.0/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/H410M-H/msns2.0/actions/workflows/ci.yml) [![Release](https://img.shields.io/github/v/release/H410M-H/msns2.0?include_prereleases&style=flat-square)](https://github.com/H410M-H/msns2.0/releases) [![Discussions](https://img.shields.io/github/discussions/H410M-H/msns2.0?style=flat-square)](https://github.com/H410M-H/msns2.0/discussions)

Second-generation full-stack web application for **M. S. Naz High School** built with the **T3 Stack** (Next.js, Prisma ORM, NextAuth, Tailwind CSS, Radix UI, and Google Maps Services). Later evolved into the live production portal at [msns.edu.pk](https://www.msns.edu.pk) (`H410M-H/msns-home`).

## 📸 Visual Preview (Live Production Evolution — `msns.edu.pk`)

![MSNS Live Production Portal](docs/screenshots/msns-production.png)

## ✨ Core Features

- **Institutional Showcase**: Home hero, academic programs, faculty profiles, campus facilities, and school news/events.
- **Admissions & Inquiries**: Guided admissions overview and interactive contact/inquiry forms (`react-hook-form`).
- **Location & Maps Integration**: Campus mapping via `@googlemaps/google-maps-services-js`.
- **Document & PDF Tooling**: `@pdf-lib/fontkit` support and responsive navigation across desktop and mobile viewports.

## 🛠️ Tech Stack

| Layer | Technology |
| :--- | :--- |
| Framework | Next.js, React, TypeScript |
| Database & Auth | Prisma ORM (`@auth/prisma-adapter`), PostgreSQL |
| UI & Styling | Tailwind CSS, Radix UI, Framer Motion, Lucide Icons |
| Maps & Docs | Google Maps Services JS, `@pdf-lib/fontkit` |

## 🚀 Getting Started

```bash
git clone https://github.com/H410M-H/msns2.0.git
cd msns2.0
npm ci
./start-database.sh
npx prisma db push
npm run dev
```

### Scripts

- `npm run dev` — Start local development server
- `npm run build` — Production Next.js build
- `npm run typecheck` / `npm run lint` — Static verification
- `npm run db:studio` — Inspect database via Prisma Studio
