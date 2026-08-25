# AGENTS.md

## Cursor Cloud specific instructions

This repo is a **monorepo** with two products. Only the web app is in scope for the Linux cloud environment:

- **JARVIS web app** (repo root) — Next.js 16 + React 19 chat/builder app. Package manager: **pnpm** (Node 22). This is what runs and is tested here.
- **`desktop-agent/`** — a **macOS-only** Python (PyQt6 + Gemini Live voice) app. It depends on macOS frameworks (pyobjc, pyautogui, PortAudio/Homebrew, macOS `say`) and **cannot run on Linux**. Skip all `pnpm desktop:*` scripts and `desktop-agent/Makefile` targets in this environment.

### Standard commands (see `package.json` and `README.md`)
- Dev server: `pnpm dev` → serves `http://127.0.0.1:3141/chat` (port **3141** is fixed).
- Lint: `pnpm lint`; type check: `pnpm exec tsc --noEmit`.
- Unit/integration tests: `pnpm test` (Vitest, jsdom). Fully offline — no external services or real API keys required (see `vitest.setup.ts`).
- E2E: `pnpm test:e2e:iphone` (Playwright, iPhone viewport). Playwright auto-starts its own `pnpm dev` and reuses a running one. Chromium runs headless on Linux with no extra `--with-deps` system packages needed on this image.
- Production build: `pnpm build`.

### Environment / non-obvious caveats
- **`.env.local` is gitignored** (`.env*` except `.env.example`) so it does not persist across fresh checkouts. To run the app/builder, copy `.env.example` → `.env.local`. The two vars that matter for local dev are:
  - `MISTRAL_API_KEY` — powers `/api/chat` and `/api/build/plan`. Without a **real** key these return a Mistral "Invalid API Key" error (HTTP 200 stream that fails); the CI/dev placeholder `ci-placeholder-key` is enough to boot the app and pass E2E/unit tests but **not** to get real chat/builder generation. Add a real key as a secret if live AI output is needed.
  - `BUILDER_UNLOCK_PASSWORD` — required to unlock **Builder mode** (`/api/builder/unlock`). Without it that route returns 503. Set any dev value (e.g. `dev-builder-pass`); optionally set `BUILDER_UNLOCK_RATE_LIMIT_DISABLED=true` to avoid unlock rate limiting during testing.
- **No local database is needed.** Supabase is an *optional*, hosted dependency (cloud auth + session/memory sync); with it absent the app persists to browser `localStorage`/IndexedDB. There is no docker-compose or local Supabase stack in this repo.
- The Builder unlock persists via an httpOnly cookie for the browser session — to re-demo the unlock password dialog, clear site cookies for `127.0.0.1` first.
- `pnpm install` reports an ignored build script for `protobufjs` (a transitive dep); this is expected and harmless for the web app.
