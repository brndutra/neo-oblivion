# Taxsmo Files

A City of Mist RPG companion app for game masters, featuring NPC dossiers, a crew board, and a case investigation board — all in a "classified file" cyber-noir aesthetic.

## Run & Operate

- `PORT=5000 BASE_PATH=/ pnpm --filter @workspace/npc-manager run dev` — run the app (port 5000)
- `pnpm run typecheck` — full typecheck across all packages
- `pnpm run build` — typecheck + build all packages
- `pnpm --filter @workspace/api-spec run codegen` — regenerate API hooks and Zod schemas from the OpenAPI spec
- `pnpm --filter @workspace/db run push` — push DB schema changes (dev only)
- Required env: `DATABASE_URL` — Postgres connection string; `PORT` and `BASE_PATH` for the Vite dev server

## Stack

- pnpm workspaces, Node.js 24, TypeScript 5.9
- Frontend: React 19, Vite, Tailwind CSS 4, Wouter (routing), Framer Motion, Lucide React
- API: Express 5
- DB: PostgreSQL + Drizzle ORM
- Validation: Zod (`zod/v4`), `drizzle-zod`
- API codegen: Orval (from OpenAPI spec)
- Build: esbuild (CJS bundle)

## Where things live

- `artifacts/npc-manager/src/` — main React app source
- `artifacts/npc-manager/src/App.tsx` — root with AppHeader + page routing
- `artifacts/npc-manager/src/npc/AppHeader.tsx` — top navigation header with logo + 3 page tabs
- `artifacts/npc-manager/src/npc/NpcManager.tsx` — The Casefiles page (NPC dossier editor)
- `artifacts/npc-manager/src/npc/Crewboard.tsx` — The Crewboard page (protagonist dossiers)
- `artifacts/npc-manager/src/npc/Caseboard.tsx` — The Caseboard page (case/session investigation board)
- `artifacts/npc-manager/src/npc/TaxsmoLogo.tsx` — animated twin-orbs logo component
- `lib/db/src/schema/` — DB schema (source of truth)
- `lib/api-spec/openapi.yaml` — API contract (source of truth)

## Architecture decisions

- **Sidebar-based navigation (universal)**: All pages now use sidebar-based nav. `AppHeader` is no longer rendered anywhere. `PageSidebar` (`PageSidebar.tsx`) is the shared nav rail for Casefiles and Caseboard. The Crewboard keeps its own full-height sidebar (`CrewSidebar`).
- **PageSidebar** (`PageSidebar.tsx`): collapsible sidebar with logo (→ crew), page nav buttons (trapezoid clip style), and session/logout at bottom. Rendered by `App.tsx` for non-crew pages.
- **CrewSidebar nav**: logo block at top (logo only, no page buttons). Session/logout display moved to below the carousel at the very bottom. No floating circular page nav buttons on the right edge.
- **Dossier panel split**: The paper dossier/handbook panel is 2-column: left image column (88px, portrait fill, clickable to open image panel) + right content area. No more absolute-positioned image frame.
- **pendingExportNpc pattern**: When Caseboard exports a threat as an NPC, App.tsx stores it as `pendingExportNpc` state and navigates to Casefiles. NpcManager picks it up via a `useEffect` prop hook.
- **Page height**: Each page component uses `h-full` (not `h-screen`) since they sit inside a flex container that fills the viewport.

## Product

- **The Crewboard** (homepage): Create and manage player character dossiers with portraits, stats, themes, and session logs. Export as PDF/JPG.
- **The Casefiles**: Create and manage NPC/coadjuvant dossiers in a "classified file" style (front + back pages). Import/export as PDF, JPG, GIF, or `.doc`.
- **The Caseboard**: Visual investigation board for RPG sessions/cases. Drag nodes (evidence, NPCs, locations, objects) across layers (Mundano → Abismo), connect them with strings, and track threat fichas.

## User preferences

_Populate as you build — explicit user instructions worth remembering across sessions._

## Gotchas

- Vite requires `PORT` and `BASE_PATH` env vars at startup (set via the workflow command).
- The `TaxsmoLogo` component uses a canvas animation loop with `requestAnimationFrame` — it renders the twin-orbs logo and must be cleaned up on unmount.
- `html-to-image` and `jsPDF` are used for export; they require the DOM element to be fully rendered before capture.

## Pointers

- See the `pnpm-workspace` skill for workspace structure, TypeScript setup, and package details
