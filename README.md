# Saragadam Kalyan | AI & Full-Stack Portfolio

<!-- live-demo:start -->

[![Live Demo](https://img.shields.io/badge/LIVE_DEMO-Open_Studio_Portfolio-087F6D?style=for-the-badge&logo=vercel&logoColor=white)](https://kalyan-portfolio-studio.vercel.app/)
[![Project Source](https://img.shields.io/badge/PROJECT_SOURCE-Open_Repository-087F6D?style=for-the-badge)](https://github.com/kalyan870/kalyanportfolio)

**Live Studio portfolio** — [Open the live app →](https://kalyan-portfolio-studio.vercel.app/)

<!-- live-demo:end -->


[![GitHub repository](https://img.shields.io/badge/GitHub-kalyan870%2Fkalyanportfolio-181717?style=flat-square&logo=github)](https://github.com/kalyan870/kalyanportfolio) [![Primary language](https://img.shields.io/badge/Primary%20language-TypeScript-2563eb?style=flat-square)](https://github.com/kalyan870/kalyanportfolio)

**A responsive portfolio for exploring Kalyan's background, selected AI and full-stack projects, technical writing, and contact options.**

[Open the hosted AI Studio app](https://ai.studio/apps/82ca899e-1cac-4648-a0f2-50e07e290542)

## What is included

- A React portfolio with sections for projects, articles, GitHub activity, résumé, and contact.
- Project and article detail routes with shareable page metadata.
- An Express API layer for selected external content and form integrations.
- Local portfolio artwork, screenshots, and a résumé PDF under `public/assets/aistudio/`.

Some external integrations require credentials or third-party availability. The UI provides fallback content for selected feeds; a live integration should not be assumed available without its configuration.

## Technology

React 19, TypeScript, Vite, Express, Node.js, and the Google GenAI SDK.

## Run locally

**Requirements:** Node.js 20.19+ or 22.12+, and npm.

```bash
npm ci
```

Copy [`.env.example`](.env.example) to `.env.local` and configure only the services you want to use. Keep `.env.local` private and never commit provider credentials.

```bash
npm run dev
```

The development command starts the Express server and serves the app and `/api` routes. Build the production frontend with `npm run build`; run `npm run lint` for the TypeScript check.

## Configuration and security

`GEMINI_API_KEY` is required only for model-backed features. Newsletter and email delivery settings are optional. Configure these values on the server or hosting platform, never in client-side code. Review [`SECURITY.md`](SECURITY.md) for the project's security guidance.

## Project layout

```text
src/components/   Portfolio sections and reusable UI
src/data/         Curated project and article content
src/server/       API routes and external-content helpers
api/              Vercel API entry point
public/assets/    Portfolio visuals and résumé
```

## Architecture

![kalyanportfolio architecture map](docs/images/kalyanportfolio-architecture.png)

[Architecture notes](docs/architecture.md) · [Editable SVG](docs/images/kalyanportfolio-architecture.svg)
