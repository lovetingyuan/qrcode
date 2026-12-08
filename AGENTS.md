# AGENTS.md

This file provides guidance to Codex (Codex.ai/code) when working with code in this repository.

## Project Overview

Vite-based web app for QR code scanning and generation. The app runs entirely in the browser and is deployed as a static site to GitHub Pages.

## Commands

```bash
# Development
npm run dev

# Build
npm run build

# Preview production build
npm run preview

# Type checking
npm run compile
```

## Architecture

This project follows standard Vite conventions:

- **`src/`** — Main web application source
  - `main.ts` — App bootstrap and UI behavior
  - `templates.ts` — HTML template rendering
  - `style.css` — Tailwind and app-specific styles
  - `components/` — QR generation and scanning logic
  - `utils/` — i18n, storage, and browser helpers
- **`public/`** — Static assets copied as-is (icons, `CNAME`, etc.)
- **`assets/`** — Repository assets such as screenshots
- **`.github/workflows/deploy.yml`** — GitHub Actions workflow deploying `dist/` to GitHub Pages

## Tech Stack

- TypeScript (strict mode) with ESNext target
- Vite
- Vanilla TS (no JS framework currently)
- CSS & UI, using tailwindcss and daisyui which is a UI library based on tailwindcss
- GitHub Actions & GitHub Pages for static deployment
