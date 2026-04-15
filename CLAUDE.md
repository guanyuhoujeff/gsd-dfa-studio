<!-- GSD:project-start source:PROJECT.md -->
## Project

**gsd-dfa-studio**

一個雲端 web app,把 gsd-dfa 的規格驅動開發流程變成**對話 + 互動式圖表雙向同步**的工作介面。小團隊用它一起規劃有狀態系統:左邊跟 AI agent 對話補齊需求,右邊直接拖拉編輯 DFA 狀態圖、行為樹、路線圖;UI 上的每次修改都會變成結構化 event 送回 agent,agent 下一輪回應基於「使用者剛剛改了什麼」繼續。

**Core Value:** **讓 DFA 規格的「補完性強制」不再靠使用者盯著 markdown 填矩陣,而是靠 UI 即時視覺化缺口 + 雙向同步對話**——當使用者在 State×Event 矩陣點下一格,agent 馬上知道「你卡在這裡」並接著問對的問題。

### Constraints

- **Tech stack**: TypeScript 全端(前端 Next.js/Vite + React Flow;後端 Node + Claude Agent SDK;DB 待定 Postgres)
- **AI 接口**: 只支援 Claude(claude-opus-4-6 / claude-sonnet-4-6 / claude-haiku-4-5),透過 OAuth token 或 BYOK API key
- **資料相容性**: `.planning/` 目錄結構必須與 gsd-dfa CLI 完全相容,雙向可用
- **Agent 協定**: 必須保留 gsd-dfa 的 subagent dispatching 模型(planner/executor/verifier/phase-researcher 等),不能壓縮成單 agent
- **Provider 預留**: Agent 編排層設計要 provider-agnostic,即使 MVP 只實作 Claude
- **安全**: 使用者的 OAuth token 與 API key 必須加密儲存,不得以明文落盤
- **可暫停性**: Agent 進行長任務(research、execute-phase)時,UI 必須能中斷、接收 UI event、恢復
<!-- GSD:project-end -->

<!-- GSD:stack-start source:research/STACK.md -->
## Technology Stack

## TL;DR — The Prescribed Stack
- **Frontend + server:** Next.js 15 (App Router) on Node runtime, TypeScript 5.6+
- **Graph editor:** `@xyflow/react` v12 (React Flow successor) — NOT Reaflow, NOT Rete
- **State machine model:** XState v5 as the in-memory DFA model; serialize to `{phase_num}-DFA-*.md` (markdown) for gsd-dfa compatibility
- **Markdown + Mermaid:** `react-markdown` + `remark-gfm` + `mermaid` (lazy-loaded)
- **Agent backend:** `@anthropic-ai/claude-agent-sdk` (TypeScript) inside Next.js Route Handlers running on **Node runtime** (not Edge — SDK spawns child process, needs long-lived connection)
- **Streaming chat ↔ UI:** Server-Sent Events (SSE) for agent → client; HTTP POST for client → agent event injection. No WebSocket, no Liveblocks in MVP.
- **DB:** Postgres (Neon serverless) + **Drizzle ORM**
- **Auth:** **Auth.js v5** (formerly NextAuth), GitHub provider, Drizzle adapter
- **Secrets (OAuth tokens + BYOK keys):** AES-GCM with a server-side KEK via `@node-rs/argon2` + `node:crypto` — stored encrypted in Postgres, never in JWT
- **Artifact storage:** Markdown lives as `text` columns in Postgres (small — single digits of KB per file). S3 deferred until v1+.
- **Deployment:** **Fly.io** (preferred) or Railway. NOT Vercel for MVP — long-running agent sessions + SSE + sub-process spawning fight Vercel's execution model.
- **Package manager:** pnpm 9+
- **Node:** 22 LTS
## Recommended Stack
### Core Technologies
| Technology | Version | Purpose | Why Recommended |
|------------|---------|---------|-----------------|
| TypeScript | 5.6+ | Language | End-to-end type safety; Claude Agent SDK + Drizzle + React Flow all push heavy inference |
| Next.js | 15.x (App Router) | Full-stack framework | RSC streaming, Route Handlers, built-in SSE support, Auth.js first-class. Remix/React Router 7 is viable but smaller ecosystem for auth + AI. Vite-only adds a separate backend without winning anything for this app. |
| React | 19.x | UI | Required by Next 15; `use()` hook + Actions simplify chat streaming |
| Node.js | 22 LTS | Runtime | Claude Agent SDK requires Node 18+; stick to LTS. Bun tempting but SDK spawns Claude Code CLI child process — Node is the safe path. |
| `@anthropic-ai/claude-agent-sdk` | ^0.x (latest) | Programmatic agent orchestration | Only SDK that preserves Claude Code's subagent dispatching (required by gsd-dfa's planner/executor/verifier model). `@anthropic-ai/sdk` alone lacks the agent loop; Vercel AI SDK's `@ai-sdk/anthropic` is too thin for multi-agent orchestration. |
| `@xyflow/react` | 12.10.x | Interactive node/edge editor for DFA diagrams | Industry standard for editable node graphs in React. Successor to React Flow 11 (same project, rebranded under xyflow org). Used by Stripe, Typeform, n8n. Handles pan/zoom/selection/drag out of the box; supports custom node types needed for DFA states. |
| XState | 5.x | DFA state model (in-memory) | Canonical JS state machine library; Stately Studio ecosystem. Use XState machine as the source of truth that (a) renders to React Flow nodes/edges, (b) validates transitions, (c) serializes to `{phase_num}-DFA-*.md`. |
| Drizzle ORM | 0.33+ | Postgres schema + queries | SQL-first, TS-native, 7KB bundle, faster serverless cold starts than Prisma. `.planning/` artifacts + session state + encrypted tokens fit relational model cleanly. |
| Postgres | 16 (via Neon) | Primary DB | Proven, transactional, JSON columns when needed for semi-structured DFA metadata. Neon's branching is invaluable for preview envs. |
| Auth.js | 5.x (beta stable) | Authentication | GitHub OAuth in ~20 lines, Drizzle adapter first-class, free. Clerk is faster to ship but adds $0.02/MAU and external dependency; overkill for small-team MVP. |
### Supporting Libraries
| Library | Version | Purpose | When to Use |
|---------|---------|---------|-------------|
| `react-markdown` | 9.x | Render markdown in right panel | Default; pair with `remark-gfm` + `rehype-highlight` |
| `remark-gfm` | 4.x | GitHub-flavored markdown | Tables in `.planning/*.md` require this |
| `mermaid` | 11.x | Render roadmap/behavior trees as diagrams | Lazy-import in a client component; `mermaid.initialize({ securityLevel: 'strict' })` |
| `@tanstack/react-query` | 5.x | Client-side server state | Optimistic updates on DFA edits, background refetch of artifacts |
| `zod` | 3.23+ | Schema validation | Validate UI-event payloads before injecting into agent context; validate agent tool outputs |
| `zustand` | 5.x | Local UI state (panel layout, selection, unsaved diffs) | React Context gets ugly with the two-panel + graph selection model; Zustand is minimal and pairs with React Flow patterns |
| `@auth/drizzle-adapter` | 1.x | Auth.js ↔ Drizzle bridge | Persist OAuth sessions in Postgres |
| `jose` | 5.x | JWT signing for session tokens | Auth.js uses it internally; also used for short-lived presigned diagram URLs |
| `@node-rs/argon2` | 2.x | Key derivation for encrypting BYOK API keys | Hash user-entered passphrase (if added) and derive KEK |
| `drizzle-kit` | 0.24+ | Migrations | `drizzle-kit push` in dev, `drizzle-kit migrate` in CI |
| `pino` | 9.x | Structured logging | Agent sessions are long — need JSON logs for debugging tool calls |
| `@sentry/nextjs` | 8.x | Error tracking | Agent failures are subtle; Sentry's trace view helps |
| `vitest` | 2.x | Unit + integration tests | Faster than Jest, first-class ESM + TS; matches gsd-dfa's `node:test` spirit but with React-friendly utilities |
| `@testing-library/react` | 16.x | Component tests | |
| `playwright` | 1.48+ | E2E | Critical: test the chat ↔ diagram two-way sync flows |
### Development Tools
| Tool | Purpose | Notes |
|------|---------|-------|
| pnpm | Package manager | Monorepo-friendly if `apps/web` + `packages/agent-runtime` emerges; strict peer-dep checking |
| Biome (or ESLint + Prettier) | Lint + format | Biome is faster and single-binary; ESLint stack is safer if you want Next.js recommended plugins |
| tsx | Run TS scripts | For migrations, data-backfill, agent replay tools |
| Docker + docker-compose | Local Postgres | Match prod Postgres major version exactly |
| GitHub Actions | CI | Lint → typecheck → vitest → drizzle migration dry-run → playwright on PRs |
| Fly.io CLI | Deploy | `flyctl deploy` with a Dockerfile; persistent volume not needed (state in Postgres) |
## Installation
# Core
# Agent + AI
# Graph editor + state modeling
# Markdown + Mermaid
# DB + Auth
# State + validation
# Crypto + logging
# Monitoring
# Dev
## Alternatives Considered
| Recommended | Alternative | When to Use Alternative |
|-------------|-------------|-------------------------|
| Next.js 15 App Router | Remix / React Router 7 | If team dislikes RSC and prefers loader/action model. Remix genuinely fits AI chat streaming well, but Auth.js + Next integration + Vercel's RSC-first ecosystem tips it back for MVP. |
| Next.js 15 App Router | Vite + React + separate Hono backend | If you want to deploy the agent backend to Cloudflare Workers or Bun. But Claude Agent SDK spawns the Claude Code CLI — it will NOT run on Workers. Keep backend on Node. |
| `@xyflow/react` | Reaflow | If you want ELK.js auto-layout bundled in. xyflow wins on community size, active maintenance (12.10 recent), and editable-first design. Reaflow leans display-heavy. |
| `@xyflow/react` | Rete.js v2 | Only if you need node-based visual programming (data flowing through sockets). Overkill for DFA state diagrams. |
| `@xyflow/react` | Cytoscape.js | If you need >5000 nodes with physics layouts. For human-editable DFAs (tens of states), xyflow's React ergonomics win. |
| XState v5 | Hand-rolled state dict | Viable if you're already writing your own DFA validator. But XState gives you visualizer compatibility (Stately Studio) for free — free debugging UI for developers. |
| Drizzle ORM | Prisma 7 | If the team already knows Prisma. Prisma 7's new TS/WASM query compiler closed the bundle gap. Still: Drizzle's SQL-first model matches a domain with complex DFA queries better. |
| Server-Sent Events | WebSockets | If you later need truly bidirectional (browser pushing at high frequency). For MVP, chat is turn-taking; SSE down + POST up is simpler, survives proxies, no reconnection gymnastics. |
| Server-Sent Events | Liveblocks / Partykit | Adopt when Phase N introduces multi-user co-editing of the same diagram. Until then it's $$ + vendor for a feature no user has asked for. Design the data model so Yjs CRDT can be dropped in later. |
| Auth.js v5 | Clerk | If you want Stripe-style auth UI out of the box and have budget ($0.02/MAU after 10K). For small-team MVP, Auth.js + GitHub OAuth is 30 lines of code. |
| Auth.js v5 | WorkOS | Only when you need SAML SSO / enterprise B2B. Out of scope per PROJECT.md. |
| Fly.io | Railway | Nearly equivalent. Fly's global regions + persistent volumes are slightly better if you later need sticky agent sessions. Railway has nicer DX. |
| Fly.io | Vercel | Vercel's Node runtime has a 5-min function cap on Pro, 15-min on Enterprise, and fights long-running `claude-agent-sdk` sessions that can run 10+ min on research/execute phases. Use Vercel only for a static marketing site. |
| Postgres `text` for markdown | S3 / R2 | Add S3 when artifacts exceed 1MB each or you need per-file CDN. MVP markdown files are <50KB — Postgres is simpler and transactional with the rest of the schema. |
## What NOT to Use
| Avoid | Why | Use Instead |
|-------|-----|-------------|
| `reactflow` (npm package) | Old name, no longer published; 12.x lives at `@xyflow/react` | `@xyflow/react` v12 |
| `next-auth@4` | Pages Router era, auth flow doesn't play with App Router Server Actions | `next-auth@beta` (v5 / Auth.js) |
| Vercel Edge Runtime for the agent route | Claude Agent SDK spawns the `claude-code` CLI child process — forbidden in Edge | Node runtime on Fly.io / Railway |
| Vercel AI SDK (`ai` package) as the primary agent layer | Good for simple chat with tool calls; does NOT preserve Claude Code's subagent dispatching model that gsd-dfa requires | `@anthropic-ai/claude-agent-sdk` directly. You can use Vercel AI SDK only for rendering chat UI primitives (`useChat`) if desired. |
| MongoDB or Firestore | Semi-structured tempt, but gsd-dfa's DFA matrices are inherently relational (state × event → transition rows); transactional guarantees matter for agent state | Postgres + Drizzle |
| Prisma `json` columns for the whole `.planning/` tree | Loses queryability (find all phases with uncovered transitions); painful migrations | Relational schema: `projects`, `phases`, `dfa_states`, `dfa_events`, `dfa_transitions`, `artifacts(phase_id, kind, content_md)` |
| Plain localStorage for OAuth tokens | XSS = full account takeover | Server-side HTTP-only session cookie; tokens encrypted at rest in Postgres |
| Electron / Tauri | Explicitly out of scope per PROJECT.md | Cloud web app only for MVP |
| `ws` / raw WebSockets for chat | Reconnection, auth, backpressure all DIY | SSE (one-way) + POST (upstream events) |
| Mermaid as the editable diagram surface | Mermaid is render-only; can't drag nodes | Mermaid for read-only views; `@xyflow/react` for editable DFA |
| Reaflow for MVP | Smaller community, less active than xyflow | `@xyflow/react` |
| Bun as the runtime for the agent process | Claude Agent SDK tested against Node; Bun's Node-compat has known child_process edge cases | Node 22 LTS |
## Stack Patterns by Variant
- Keep the UI + "lightweight" routes on Next.js, but extract the agent runtime into a separate Node service (Fly.io) and have Workers proxy to it.
- Do NOT try to port `claude-agent-sdk` to Workers — it spawns subprocesses.
- Introduce Yjs as the authoritative diagram state with a `y-postgres` or Liveblocks Yjs provider.
- `@xyflow/react` has documented Yjs integration patterns; migrate DFA editor first, chat stays SSE.
- Do this only after usage proves collaborative editing is wanted — MVP is single-author-at-a-time with optimistic locking.
- Keep the encryption scheme but add a KMS (AWS KMS / GCP KMS) for the KEK instead of env-var.
- Fly.io + Doppler or Infisical for secret management.
## Version Compatibility
| Package A | Compatible With | Notes |
|-----------|-----------------|-------|
| next@15 | react@19, react-dom@19 | React 18 not supported by Next 15 App Router features you want |
| next-auth@5 (beta) | next@15, @auth/drizzle-adapter@1 | Still beta but stable enough for production per Auth.js team; breaking-change risk is LOW |
| @xyflow/react@12 | react@18 or react@19 | v12 is React 19 ready; do NOT mix with legacy `reactflow` package |
| drizzle-orm@0.33+ | postgres@3.4+, pg@8.12+ | Use `postgres` (porsager) on Fly.io; `pg` on Neon is also fine |
| @anthropic-ai/claude-agent-sdk | node >=18, Claude Code CLI bundled | SDK pins its own CLI version; don't install `@anthropic-ai/claude-code` separately |
| xstate@5 | @xstate/react@5 | v4 API is incompatible; ensure any tutorial you copy is v5 |
| mermaid@11 | Loaded client-only (ESM) | Use `dynamic(() => import('mermaid'), { ssr: false })` inside Next |
## Critical Architecture Implications for Roadmap
## Sources
- [Next.js 15 / App Router — official docs](https://nextjs.org/docs) — HIGH (official)
- [@xyflow/react npm](https://www.npmjs.com/package/@xyflow/react) — HIGH (12.10.2 verified latest)
- [xyflow docs](https://reactflow.dev/) — HIGH
- [Anthropic Claude Agent SDK TypeScript](https://platform.claude.com/docs/en/agent-sdk/typescript) — HIGH (official)
- [claude-agent-sdk-typescript GitHub](https://github.com/anthropics/claude-agent-sdk-typescript) — HIGH
- [Agent SDK hosting guide](https://platform.claude.com/docs/en/agent-sdk/hosting) — HIGH — confirms long-running Node process model
- [XState docs](https://stately.ai/docs/xstate) — HIGH
- [Drizzle vs Prisma 2026 (Makerkit)](https://makerkit.dev/blog/tutorials/drizzle-vs-prisma) — MEDIUM
- [Drizzle vs Prisma 2026 (Bytebase)](https://www.bytebase.com/blog/drizzle-vs-prisma/) — MEDIUM
- [Auth.js v5 + Next 15 guide (WorkOS)](https://workos.com/blog/nextjs-app-router-authentication-guide-2026) — MEDIUM
- [Auth.js / Better-Auth merge discussion](https://github.com/nextauthjs/next-auth/discussions/13252) — HIGH (upstream) — informs v5 stability
- [Hono vs Fastify vs Next Route Handlers (PkgPulse 2026)](https://www.pkgpulse.com/blog/hono-vs-express-vs-fastify-vs-elysia-2026) — MEDIUM
- [Liveblocks Yjs blog](https://liveblocks.io/blog/introducing-liveblocks-yjs) — HIGH (vendor docs for future variant)
- [React Frameworks 2026 (Medium, Jan 2026)](https://medium.com/@pallavilodhi08/react-frameworks-in-2026-next-js-vs-remix-vs-react-router-7-b18bcbae5b26) — LOW (blog, corroborates)
- Cross-checked with PROJECT.md constraints (TypeScript full-stack, Claude-only AI, `.planning/` compatibility, pausable sessions) — all choices satisfy these.
<!-- GSD:stack-end -->

<!-- GSD:conventions-start source:CONVENTIONS.md -->
## Conventions

Conventions not yet established. Will populate as patterns emerge during development.
<!-- GSD:conventions-end -->

<!-- GSD:architecture-start source:ARCHITECTURE.md -->
## Architecture

Architecture not yet mapped. Follow existing patterns found in the codebase.
<!-- GSD:architecture-end -->

<!-- GSD:skills-start source:skills/ -->
## Project Skills

No project skills found. Add skills to any of: `.claude/skills/`, `.agents/skills/`, `.cursor/skills/`, or `.github/skills/` with a `SKILL.md` index file.
<!-- GSD:skills-end -->

<!-- GSD:workflow-start source:GSD defaults -->
## GSD Workflow Enforcement

Before using Edit, Write, or other file-changing tools, start work through a GSD command so planning artifacts and execution context stay in sync.

Use these entry points:
- `/gsd-quick` for small fixes, doc updates, and ad-hoc tasks
- `/gsd-debug` for investigation and bug fixing
- `/gsd-execute-phase` for planned phase work

Do not make direct repo edits outside a GSD workflow unless the user explicitly asks to bypass it.
<!-- GSD:workflow-end -->



<!-- GSD:profile-start -->
## Developer Profile

> Profile not yet configured. Run `/gsd-profile-user` to generate your developer profile.
> This section is managed by `generate-claude-profile` -- do not edit manually.
<!-- GSD:profile-end -->
