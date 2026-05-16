# MonBot — Landing Page

Site de présentation Discord bot complet avec 4 pages publiques et un panel d'administration protégé par OAuth2 Discord.

## Run & Operate

- `pnpm --filter @workspace/api-server run dev` — run the API server (port 8080)
- `pnpm --filter @workspace/monbot run dev` — run the frontend (port assigned by Replit)
- `pnpm run typecheck` — full typecheck across all packages
- `pnpm run build` — typecheck + build all packages
- `pnpm --filter @workspace/api-spec run codegen` — regenerate API hooks and Zod schemas from the OpenAPI spec
- `pnpm --filter @workspace/db run push` — push DB schema changes (dev only)

## Stack

- pnpm workspaces, Node.js 24, TypeScript 5.9
- Frontend: React + Vite + Tailwind CSS, dark Discord blurple theme
- API: Express 5 + express-session (in-memory store)
- DB: PostgreSQL + Drizzle ORM
- Validation: Zod (`zod/v4`), `drizzle-zod`
- API codegen: Orval (from OpenAPI spec)
- Auth: Discord OAuth2 (`guilds.members.read` scope)
- Build: esbuild (CJS bundle)

## Where things live

- `artifacts/monbot/src/pages/` — 4 public pages + admin page
- `artifacts/monbot/src/components/layout/` — Navbar, Footer, PageShell
- `artifacts/api-server/src/routes/` — auth.ts, config.ts, stats.ts, health.ts
- `artifacts/api-server/src/lib/` — discord-oauth.ts, config-defaults.ts, logger.ts
- `lib/db/src/schema/` — site-config.ts, index.ts
- `lib/api-spec/openapi.yaml` — source of truth for API contracts
- `lib/api-client-react/src/generated/` — generated React Query hooks

## Architecture decisions

- Config is stored in `site_config` table as key/value pairs with JSON values; defaults live in `config-defaults.ts`
- Session auth uses express-session (in-memory). All admin routes require `req.session.user` presence
- Role check happens at OAuth2 callback time: `DISCORD_ROLE_OWNER` and `DISCORD_ROLE_STAFF` env vars (comma-separated role IDs)
- Public pages fetch config from `/api/config` on each render; defaults are returned when DB has no override
- `.d.ts` session type augmentation (`session-types.d.ts`) must NOT be imported at runtime — it's picked up automatically by TypeScript

## Product

- **Accueil** — Hero section with live bot stats, feature grid, profile card
- **Fonctionnalités** — 6 feature cards with descriptions and bullet points
- **Commandes** — 35 slash commands in 6 categories with search
- **Statut** — Live bot online/offline status and latency
- **Admin** (`/admin`) — Discord OAuth2 login, then a tabbed editor for hero text, feature cards, and commands

## Environment Variables Required

- `DATABASE_URL` — PostgreSQL connection string (auto-provisioned)
- `SESSION_SECRET` — Random secret for express-session
- `DISCORD_CLIENT_ID` — Bot application ID
- `DISCORD_CLIENT_SECRET` — Bot OAuth2 secret (in secrets)
- `DISCORD_BOT_TOKEN` — Bot token (in secrets)
- `DISCORD_GUILD_ID` — ID of the server to check membership
- `DISCORD_ROLE_STAFF` — Role ID(s) that grant staff access (comma-separated)
- `DISCORD_ROLE_OWNER` — Role ID(s) that grant owner access (comma-separated)

## Discord Developer Portal Setup (REQUIRED)

Add this redirect URL in Discord Dev Portal → OAuth2 → Redirects:
```
https://<your-replit-domain>/api/auth/callback
```
The domain is the value in `REPLIT_DOMAINS` env var.

## User Preferences

- Language: French UI
- Theme: Dark Discord blurple (`#5865F2`)
- Bot ID: `1486398705551806636`
- Staff role: `1504554418425565354`
- Owner roles: `1398425974227337330`, `1296503985443835947`
- Guild ID: set in `DISCORD_GUILD_ID` env var

## Gotchas

- `express-session` uses in-memory store; sessions are lost on server restart
- Do NOT import `.d.ts` files at runtime (esbuild will fail to resolve them)
- The Orval codegen output location is `lib/api-client-react/src/generated/`
- The `/api/auth/discord` route generates a CSRF state stored in session — must hit this route first before `/api/auth/callback`
- The session cookie is `secure: true` only in production; in dev it uses HTTP which is fine behind Replit's HTTPS proxy
