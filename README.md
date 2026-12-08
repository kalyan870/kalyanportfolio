<div align="center">
<img width="1200" height="475" alt="GHBanner" src="https://ai.google.dev/static/site-assets/images/share-ais-513315318.png" />
</div>

# Run and deploy your AI Studio app

This contains everything you need to run your app locally.

View your app in AI Studio: https://ai.studio/apps/82ca899e-1cac-4648-a0f2-50e07e290542

## Run Locally

**Prerequisites:**  Node.js


1. Install dependencies:
   `npm install`
2. Copy [.env.example](.env.example) to `.env.local` and set `GEMINI_API_KEY` there. Keep `.env.local` private and out of Git.
3. Run the app:
   `npm run dev`

## Architecture


![kalyanportfolio architecture map](docs/images/kalyanportfolio-architecture.png)

[Architecture notes](docs/architecture.md) · [Editable SVG](docs/images/kalyanportfolio-architecture.svg)
