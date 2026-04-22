# Workspace

## Overview

pnpm workspace monorepo using TypeScript. Each package manages its own dependencies.

## Artifacts

- **saryu-portal** (`artifacts/saryu-portal`) — Saryu International School Portal. React + Vite + Tailwind. Firebase auth (Google/Email/Phone +91 only) + Firestore role-based dashboards (admin/student), Leaflet map of the Ayodhya campus, fuse.js fuzzy search, Cloudinary uploader for results, 8th–10th-of-month "FEE DUE" alert with browser notification, framer-motion entrance animation. Deep indigo (#1A237E) glassmorphism theme.
- **api-server** (`artifacts/api-server`) — Shared Express API (unused by the portal; portal talks to Firebase directly).
- **mockup-sandbox** (`artifacts/mockup-sandbox`) — Canvas mockup sandbox.

## Stack

- **Monorepo tool**: pnpm workspaces
- **Node.js version**: 24
- **Package manager**: pnpm
- **TypeScript version**: 5.9
- **Frontend (saryu-portal)**: React 18, Vite, Tailwind v4, shadcn/ui, framer-motion, lucide-react, fuse.js, react-leaflet, firebase
- **API framework**: Express 5 (api-server only)
- **Database**: PostgreSQL + Drizzle ORM (api-server only); portal uses Firestore

## Saryu Portal — Required env vars

- `VITE_CLOUDINARY_CLOUD_NAME` — Cloudinary cloud name (admin uploader)
- `VITE_CLOUDINARY_UPLOAD_PRESET` — unsigned upload preset

If not set, the uploader UI shows an inline notice; rest of the app works.

## Key Commands

- `pnpm run typecheck` — full typecheck across all packages
- `pnpm run build` — typecheck + build all packages
- `pnpm --filter @workspace/saryu-portal run dev` — run the portal locally
