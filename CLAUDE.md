# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

@AGENTS.md

## Commands

```bash
npm run dev      # Start development server at http://localhost:3000
npm run build    # Production build
npm run lint     # Run ESLint
```

No test suite is configured.

## Stack

- **Next.js 16.2.3** (App Router) with **React 19.2.4**
- **TypeScript**
- **Tailwind CSS v4** (via `@tailwindcss/postcss`)

## Architecture

This is a fresh Next.js App Router project. All application code lives under `src/app/`:

- `layout.tsx` — root layout with Geist font variables and full-height flex body
- `page.tsx` — home page (Server Component by default)
- `globals.css` — global styles including Tailwind imports

New routes go in `src/app/` as folders with `page.tsx` files. Shared UI components should be placed in `src/components/` (does not exist yet — create as needed).

## Next.js Version Notes

This project uses **Next.js 16**, which differs from widely-known v13–15 APIs. Always read `node_modules/next/dist/docs/` before using routing, data fetching, or rendering APIs — conventions may have changed.
