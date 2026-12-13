<div align="center">
<img width="1200" height="475" alt="GHBanner" src="https://ai.google.dev/static/site-assets/images/share-ais-513315318.png" />
</div>

# Kalyan Portfolio — Gemini-powered React App

[![GitHub repository](https://img.shields.io/badge/GitHub-kalyan870%2Fkalyanportfolio-181717?style=flat-square&logo=github)](https://github.com/kalyan870/kalyanportfolio) [![Primary language](https://img.shields.io/badge/Primary%20language-TypeScript-2563eb?style=flat-square)](https://github.com/kalyan870/kalyanportfolio)

An AI Studio-generated React and Vite application scaffold with a small Express development server. Gemini-backed features require a private `GEMINI_API_KEY`; the repository does not include credentials.

View your app in AI Studio: https://ai.studio/apps/82ca899e-1cac-4648-a0f2-50e07e290542

## Run Locally

**Prerequisites:**  Node.js


1. Install the locked dependencies:
   `npm ci`
2. Copy [.env.example](.env.example) to `.env.local` and set `GEMINI_API_KEY` there. Keep `.env.local` private and out of Git.
3. Run the app:
   `npm run dev`

Create a production frontend bundle with `npm run build`, preview it with `npm run preview`, and check TypeScript with `npm run lint`.

## Configuration and limits

The app depends on a valid Google Gemini API key for model-backed features. Keep the key server-side, never commit it, and expect those features to remain unavailable until the local environment is configured.

## Architecture


![kalyanportfolio architecture map](docs/images/kalyanportfolio-architecture.png)

[Architecture notes](docs/architecture.md) · [Editable SVG](docs/images/kalyanportfolio-architecture.svg)
