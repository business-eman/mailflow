# AGENTS.md — Mandatory Architecture & Safety Rules for AI Coding Agents

Read this entire file BEFORE analyzing, editing, testing, or committing any code in this repository (`business-eman/mailflow`). Every rule below is strictly enforced.

---

## 1. LIVE PRODUCTION OVERVIEW (DO NOT BREAK)
- **Live URL:** `https://emanbakery.online` (hosted on AWS Lightsail Ubuntu 24.04 via Docker Compose).
- **CI/CD Pipeline:**
  - Every Pull Request runs `.github/workflows/ci.yml` (automated backend + frontend test suite).
  - Every push/merge to `main` automatically triggers `.github/workflows/deploy-aws.yml`, which builds `ghcr.io/business-eman/mailflow-frontend:latest` and `ghcr.io/business-eman/mailflow-backend:latest` (both using root `context: .`) and performs a zero-downtime `docker compose up -d` on the live AWS server.
- **Branching Rule:** NEVER push untested work directly to `main`. Always work on a feature branch (e.g., `feat/ui-...` or `fix/...`), verify all tests/builds pass locally in your sandbox, and open a Pull Request against `main`.

---

## 2. EXACT TECH STACK (DO NOT INTRODUCE WRONG FRAMEWORKS)
This codebase is **MailFlow** (a monorepo split cleanly into `frontend/` and `backend/`):

### Frontend (`frontend/`)
- **Framework:** **React 18 + Vite** Single-Page Application (plain JavaScript `.jsx` files inside `frontend/src/`).
- **CRITICAL:** This is **NOT Next.js** and **NOT TypeScript**. Never add Next.js imports (`next/*`), Server Components, or `.tsx` files unless explicitly configuring Vite for them.
- **Styling:** CSS custom properties / theme variables in `frontend/src/index.css`, inline React `style={{...}}` objects, and configured Tailwind utility classes. Always support **both Light Mode and Dark Mode** cleanly without hardcoded unreadable contrast.
- **State & UI Libraries:** **Zustand** (`frontend/src/stores/`), **Lucide React** (icons), and **Tiptap** (rich-text email composer).
- **Web Server / Proxy:** **Caddy 2** (`frontend/caddy/`).

### Backend (`backend/`)
- **Runtime:** **Node.js 22 + Express 4 + WebSockets (`ws`) + PostgreSQL 16**.
- **Core Integrations Live in Production:**
  - **Microsoft 365 / Exchange Online OAuth2** (`IMAP.AccessAsUser.All` via persistent `IMAP IDLE` real-time push + `SMTP.Send` + `offline_access`).
  - **AES-256 Credential Encryption at Rest** (`ENCRYPTION_KEY`) & session auth (`SESSION_SECRET`).
  - **Built-in AI Assistant** (connected via OpenAI / Codex subscription) & scoped API Tokens.

---

## 3. STRICT DIRECTORY & TASK BOUNDARIES (BLAST-RADIUS CONTROL)

### Rule A: When Asked for UI / UX / Branding / Visual Changes
- **ONLY touch files inside `frontend/src/` and `frontend/public/`.**
- **STRICTLY FORBIDDEN during UI tasks:**
  - Do NOT touch `backend/**` (never risk breaking Microsoft 365 OAuth, IMAP IDLE real-time sync, database migrations, or encryption).
  - Do NOT touch `frontend/caddy/**`, `frontend/Dockerfile`, `backend/Dockerfile`, or `.github/workflows/**`.
  - Do NOT rename or break API request payloads/endpoints expected by `backend/`.
- **UI & UX Enterprise Quality Bar:**
  - Executive, high-density, crystal-clear webmail design (Linear / Superhuman / Apple Mail caliber).
  - Desktop 3-pane responsiveness (`1440x900`), Tablet (`768x1024`), and Mobile iOS Safari PWA (`390x844` with proper touch targets, scrollable lists, and safe-area insets).
  - Keep micro-animations lightweight, GPU-accelerated (`transform`, `opacity`), and fast (`150ms–220ms`). Never add heavy, laggy, or juvenile effects.

### Rule B: When Asked for Backend / API / MCP / WhatsApp / Automation Changes
- Scope changes cleanly to the relevant module or standalone sidecar/service without breaking existing Microsoft 365 OAuth callback routes (`/oauth/microsoft/callback`), IMAP IDLE workers, WebSocket broadcasts, or PostgreSQL schemas.
- Any database schema change MUST use backward-compatible migrations (never drop or corrupt existing `users`, `accounts`, or `messages` tables).

### Rule C: Docker & CI/CD Integrity
- Both `frontend/Dockerfile` and `backend/Dockerfile` expect the **repository root (`.`)** as their Docker build context (`COPY frontend/...` and `COPY backend/...`). Never change paths assuming `./frontend` or `./backend` is the build root.

---

## 4. MANDATORY SELF-VERIFICATION GATE BEFORE OPENING A PR
Never hand off broken code or ask the user to manually debug UI/build errors. Before committing and opening a PR, you MUST execute and pass:
1. **Frontend Build & Tests (for any `frontend/` change):**
   - `cd frontend && npm ci && npm run build` (must exit `0` with zero missing imports or syntax errors).
   - Run existing frontend unit/integration tests (`npm test` if defined).
   - Visually and functionally verify in a real headless browser (**Playwright** across Desktop `1440x900` and Mobile `390x844`, in both **Light Mode** and **Dark Mode**): zero `console.error`, zero uncaught `pageerror`, zero horizontal overflow, proper sidebar scrolling, and working clicks.
2. **Backend Tests (if `backend/` was explicitly requested):**
   - `cd backend && npm ci && npm test` (must exit `0`).
