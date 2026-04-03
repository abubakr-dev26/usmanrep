# Masjid-e-Usman Prayer Times App

## Overview

A mobile-optimized prayer times app for Masjid-e-Usman. Fetches real-time prayer data from the masjid website and displays it with a countdown to the next prayer.

## Features

- Real-time prayer times scraped from https://masjid-e-usman.org/digital-screen/
- Countdown to next prayer (live, updates every second)
- Current prayer highlighted in green
- Begins and Jama'ah times for each prayer
- Islamic and Gregorian date display
- 5-tab bottom navigation: Time, Calendar, Donate, Live, Feed
- Green theme throughout
- Mobile-optimized layout (Samsung + iOS compatible)

## Architecture

- **Frontend**: React + Vite at `artifacts/masjid-e-usman/`
- **Backend**: Express API server at `artifacts/api-server/`
- **Prayer times route**: `GET /api/prayer-times` — scrapes live data from mosque website

# Workspace

## Overview

pnpm workspace monorepo using TypeScript. Each package manages its own dependencies.

## Stack

- **Monorepo tool**: pnpm workspaces
- **Node.js version**: 24
- **Package manager**: pnpm
- **TypeScript version**: 5.9
- **API framework**: Express 5
- **Database**: PostgreSQL + Drizzle ORM
- **Validation**: Zod (`zod/v4`), `drizzle-zod`
- **API codegen**: Orval (from OpenAPI spec)
- **Build**: esbuild (CJS bundle)

## Key Commands

- `pnpm run typecheck` — full typecheck across all packages
- `pnpm run build` — typecheck + build all packages
- `pnpm --filter @workspace/api-spec run codegen` — regenerate API hooks and Zod schemas from OpenAPI spec
- `pnpm --filter @workspace/db run push` — push DB schema changes (dev only)
- `pnpm --filter @workspace/api-server run dev` — run API server locally

See the `pnpm-workspace` skill for workspace structure, TypeScript setup, and package details.
