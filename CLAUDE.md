# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Build & Run

- **Dev server:** `npm run dev` (Vite dev server with HMR)
- **Build:** `npm run build` (production build to `dist/`)
- **Preview:** `npm run preview` (serve production build locally)
- **Lint:** `npm run lint` (ESLint)

## Architecture

React 19 SPA bootstrapped with Vite. Entry point is `index.html` → `src/main.jsx` → `src/App.jsx`. Uses ES modules. No test framework configured yet.
