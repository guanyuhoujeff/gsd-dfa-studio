# Architecture Research

**Domain:** AI-agent-native collaborative spec-design web app with DFA state-machine visualization
**Researched:** 2026-04-15
**Confidence:** MEDIUM (HIGH on well-trod layers — Next.js/Postgres/Yjs/React Flow; MEDIUM on Claude Agent SDK V2 session/interrupt semantics which are still in preview; MEDIUM on reverse-channel injection pattern which is novel for this product shape)

## Standard Architecture

### System Overview

```
┌─────────────────────────────────────────────────────────────────────────┐
│                        CLIENT (Browser)                                  │
│  ┌─────────────────────────────────────────────────────────────────┐    │
│  │ Next.js App Router — React 19 RSC shell                         │    │
│  │                                                                  │    │
│  │  ┌───────────────┐   ┌────────────────────────────────────────┐ │    │
│  │  │ Chat Pane     │   │ Canvas Pane                            │ │    │
│  │  │ (left)        │   │  - ROADMAP view  (Mermaid, read-only)  │ │    │
│  │  │  - streaming  │   │  - DFA Graph     (React Flow + Yjs)    │ │    │
│  │  │    assistant  │   │  - StateEvent matrix (editable table)  │ │    │
│  │  │  - tool-call  │   │  - Behavior tree (React Flow)          │ │    │
│  │  │    timeline   │   │  - Verification gaps (list)            │ │    │
│  │  └──────┬────────┘   └──────────────┬─────────────────────────┘ │    │
│  │         │                           │                            │    │
│  │         ▼                           ▼                            │    │
│  │  ┌─────────────────────────────────────────────────────────┐    │    │
│  │  │ Realtime Client: WebSocket + Yjs awareness/provider     │    │    │
│  │  └─────────────────────────────────────────────────────────┘    │    │
│  └──────────────────────────────┬──────────────────────────────────┘    │
└──────────────────────────────────┼──────────────────────────────────────┘
                                   │ WSS (session channel + y-websocket)
┌──────────────────────────────────┼──────────────────────────────────────┐
│                       EDGE / BFF (Next.js server)                        │
│  ┌────────────────────────────────────────────────────────────────┐     │
│  │ Route Handlers / Server Actions                                │     │
│  │  - /api/auth/github         (NextAuth — GitHub OAuth)          │     │
│  │  - /api/projects            (CRUD, tenant-scoped)              │     │
│  │  - /api/sessions/:id/stream (WS upgrade → Agent Gateway)       │     │
│  │  - /api/yjs/:docId          (WS upgrade → Yjs provider)        │     │
│  │  - /api/export/:projectId   (materialize .planning/*.md zip)   │     │
│  └────────────────────────────────────────────────────────────────┘     │
│                                   │                                      │
│                                   │ internal RPC / queue                 │
└───────────────────────────────────┼─────────────────────────────────────┘
                                    │
┌───────────────────────────────────┼─────────────────────────────────────┐
│                       AGENT RUNTIME (separate Node service)              │
│  ┌────────────────────────────────────────────────────────────────┐     │
│  │ Session Supervisor                                             │     │
│  │  - per-user long-lived process pool                            │     │
│  │  - streaming-input async-generator held open                   │     │
│  │  - inbound mailbox (user msgs + UI events)                     │     │
│  │  - outbound stream (deltas, tool calls, subagent events)       │     │
│  └────────────┬───────────────────────────────────┬───────────────┘     │
│               │                                   │                      │
│               ▼                                   ▼                      │
│  ┌────────────────────────┐          ┌──────────────────────────┐       │
│  │ Claude Agent SDK V2    │          │ Custom Tools             │       │
│  │  createSession()       │──uses───▶│  - fs_read / fs_write    │       │
│  │  resumeSession(id)     │          │    (scoped to project    │       │
│  │  stream() / send()     │          │     virtual FS in DB)    │       │
│  │  interrupt()           │          │  - ui_event (inbound     │       │
│  │                        │          │    from canvas → agent)  │       │
│  │  Subagent configs:     │          │  - dfa_write, btree_write│       │
│  │   gsd-planner          │          │  - verify_run            │       │
│  │   gsd-executor         │          └──────────────────────────┘       │
│  │   gsd-verifier         │                                              │
│  │   gsd-phase-researcher │                                              │
│  │   gsd-dfa-modeler      │                                              │
│  └────────────────────────┘                                              │
└───────────────────────────┬──────────────────────────────────────────────┘
                            │
┌───────────────────────────┼──────────────────────────────────────────────┐
│                        DATA LAYER                                         │
│  ┌──────────────────┐  ┌──────────────────┐  ┌────────────────────┐     │
│  │ Postgres         │  │ Object Storage   │  │ Redis              │     │
│  │ (Neon/Supabase)  │  │ (S3 / R2)        │  │ - pub/sub          │     │
│  │  - workspaces    │  │  - export zips   │  │ - session resume   │     │
│  │  - projects      │  │  - large blobs   │  │   queue            │     │
│  │  - files (rows)  │  │  - snapshots     │  │ - rate-limit state │     │
│  │  - dfa_*         │  └──────────────────┘  └────────────────────┘     │
│  │  - sessions      │                                                    │
│  │  - messages      │                                                    │
│  │  - yjs_docs      │  RLS enforces tenant isolation on every query.    │
│  │  (RLS enabled)   │                                                    │
│  └──────────────────┘                                                    │
└──────────────────────────────────────────────────────────────────────────┘
```

### Component Responsibilities

| Component | Responsibility | Typical Implementation |
|-----------|----------------|------------------------|
| **Web Client** | Renders chat + canvas; emits UI events; subscribes to realtime streams | Next.js 15 App Router, React 19, Tailwind, React Flow 12, y-websocket provider |
| **BFF (Next.js server)** | Auth, project/tenant CRUD, WS upgrade, token encryption, export materialization. No agent logic lives here. | Next.js route handlers + server actions, Drizzle ORM, NextAuth |
| **Agent Runtime** | Hosts long-lived Claude Agent SDK sessions; spawns subagents; executes custom tools that write to project virtual FS | Dedicated Node service (Fly.io / Railway machine / Cloud Run), Claude Agent SDK V2 TS |
| **Realtime Layer** | Two channels: (a) session channel carries agent deltas + UI→agent events; (b) Yjs channel carries collaborative canvas edits | WebSocket server co-located with Agent Runtime; Redis pub/sub for fan-out across replicas |
| **Postgres** | Canonical store for project state, files, DFA rows, session transcripts, Yjs doc snapshots. RLS enforces workspace isolation. | Neon or Supabase Postgres; Drizzle schema with RLS policies |
| **Object Storage** | Export artifacts (zipped `.planning/`), periodic Yjs snapshots, large attachments | S3 / Cloudflare R2 |
| **Redis** | Pub/sub for cross-replica realtime fan-out; session resume queue; rate-limit counters | Upstash Redis |
| **Secret Store** | Encrypts per-user Claude OAuth tokens and BYOK API keys at rest | Postgres column encrypted with KMS/libsodium; never logged |

## Recommended Project Structure

```
gsd-dfa-studio/
├── apps/
│   ├── web/                        # Next.js app (client + BFF)
│   │   ├── app/
│   │   │   ├── (auth)/             # GitHub OAuth flow
│   │   │   ├── (dashboard)/        # workspace list, project list
│   │   │   └── projects/[id]/
│   │   │       ├── page.tsx        # chat + canvas shell
│   │   │       └── api/            # route handlers (CRUD, WS upgrade)
│   │   ├── components/
│   │   │   ├── chat/               # ChatPane, MessageList, InputBox
│   │   │   ├── canvas/
│   │   │   │   ├── RoadmapView/
│   │   │   │   ├── DfaGraph/       # React Flow + Yjs binding
│   │   │   │   ├── StateEventMatrix/
│   │   │   │   ├── BehaviorTree/
│   │   │   │   └── VerificationGaps/
│   │   │   └── realtime/           # WS client, Yjs provider wrapper
│   │   └── lib/
│   │       ├── db/                 # Drizzle schema + RLS policies
│   │       ├── auth/               # NextAuth config
│   │       └── projection/         # DB rows → .planning/*.md renderers
│   │
│   └── agent-runtime/              # separate Node service
│       ├── src/
│       │   ├── supervisor/         # session pool, resume, interrupt
│       │   ├── sdk/                # Claude Agent SDK V2 wrapper
│       │   ├── subagents/          # configs mirroring gsd-dfa agents
│       │   │   ├── planner.ts
│       │   │   ├── executor.ts
│       │   │   ├── verifier.ts
│       │   │   ├── phase-researcher.ts
│       │   │   └── dfa-modeler.ts
│       │   ├── tools/              # custom tools backed by virtual FS
│       │   │   ├── fs.ts           # read/write against DB, not disk
│       │   │   ├── ui-event.ts     # inbound canvas events
│       │   │   ├── dfa.ts
│       │   │   └── verify.ts
│       │   ├── vfs/                # virtual filesystem over Postgres
│       │   └── transport/          # WS ↔ BFF bridge
│       └── package.json
│
├── packages/
│   ├── shared-types/               # DTOs shared by web + agent-runtime
│   ├── planning-parser/            # parse/serialize .planning/*.md ↔ rows
│   │                               # (ported/imported from gsd-dfa templates)
│   ├── dfa-model/                  # pure TS model: State, Event, Transition
│   └── gsd-compat/                 # compatibility layer for .planning/ format
│
└── infra/
    ├── migrations/                 # Drizzle migrations incl. RLS policies
    └── docker-compose.dev.yml
```

### Structure Rationale

- **Monorepo with two deployables (`apps/web`, `apps/agent-runtime`)**: Web is stateless and autoscales behind a CDN; agent runtime is sticky per session (holds an open SDK generator) and scales differently. Splitting them lets you scale and redeploy independently and stops agent crashes from taking down the UI.
- **`packages/planning-parser` and `packages/dfa-model` as pure libs**: They must be usable both server-side (for DB projection / export) and potentially in workers. Keep them free of Next.js and SDK imports.
- **`packages/gsd-compat`**: Guarantees byte-compatible round-trip with gsd-dfa CLI's `.planning/` layout. This is a hard PROJECT constraint — factor it out so it gets its own test suite.
- **`apps/agent-runtime/vfs`**: The agent thinks it's writing files; it's actually writing DB rows. Centralize that illusion in one module so every subagent tool goes through it.

## Architectural Patterns

### Pattern 1: Virtual Filesystem Over Postgres (Canonical = DB rows)

**What:** `.planning/**/*.md` paths map 1:1 to rows in a `files` table. DB is the canonical store; markdown is a bidirectional projection. Export and "git-writeback" both re-serialize from rows.

**When to use:** Always in this product. Rationale:
- Row-level queries (`SELECT * FROM dfa_states WHERE project_id=… AND phase=2`) are how the canvas renders — you cannot parse markdown on every keystroke.
- RLS on `files.workspace_id` gives tenant isolation for free.
- Round-trip compatibility with gsd-dfa CLI is achieved by a deterministic serializer, not by storing raw markdown (raw markdown invites drift between rendered DB state and the text).

**Trade-offs:**
- (+) Fast queries, clean RLS, no "which is truth, file or row?" confusion.
- (+) Collaborative edits map naturally to row updates.
- (−) Serializer must be byte-stable to keep git diffs clean on export. This is tested as a golden-file suite in `packages/gsd-compat`.
- (−) If gsd-dfa CLI evolves its markdown format, the parser has to track it. Pin the format version in project metadata.

**Alternative considered:** S3-canonical markdown with Postgres index. Rejected — every keystroke-level DFA edit would become an S3 read+parse+mutate+write, and multi-user merge becomes a text-diff problem rather than a structured CRDT problem.

**Example:**
```typescript
// packages/planning-parser/src/dfa.ts
export function serializeDfa(rows: DfaRows): string { /* deterministic */ }
export function parseDfa(md: string): DfaRows { /* tolerant */ }

// apps/agent-runtime/src/tools/fs.ts — agent-facing "file write" tool
export const fsWrite = tool('fs_write', async ({ path, content }, ctx) => {
  const parsed = routeByPath(path, content); // .planning/phases/02/2-DFA-*.md → dfa rows
  await db.transaction(async tx => {
    await tx.update(files).set({ content, updatedAt: now() }).where(...);
    await applyProjection(tx, parsed); // writes dfa_states, dfa_transitions, etc.
    await emitChange(ctx.sessionId, path); // → Redis pub/sub → canvas re-render
  });
});
```

### Pattern 2: UI → Agent Reverse Channel via Streaming-Input Injection

**What:** Canvas edits become structured `ui_event` messages that are injected into the already-open Claude Agent SDK streaming input. The agent sees them interleaved with the normal user turn.

**When to use:** Every canvas action that should change what the agent asks next. E.g. user clicks a blank cell in the State×Event matrix → `{type: "ui_event", kind: "matrix_cell_focus", state: "Connecting", event: "timeout", currentValue: null}` is pushed into the streaming input. The agent's next turn then proactively asks "What should happen when Connecting receives timeout?"

**Mechanism (concrete):**
1. Canvas dispatches an action to a local Zustand store; store emits over WebSocket to the BFF.
2. BFF validates, attaches `workspaceId` + `sessionId`, and forwards to the Agent Runtime.
3. Agent Runtime's per-session async generator receives on its inbound mailbox and `yield`s the event as a user-role message wrapped in a small wrapper prompt ("User edited the canvas: <event>. Continue the conversation accordingly.").
4. Claude Agent SDK V2's streaming input accepts this as a mid-session user message (documented: "UserMessage … also emitted for any user inputs you stream mid-loop" — [Streaming Input docs](https://platform.claude.com/docs/en/agent-sdk/streaming-vs-single-mode)).

**Why not a custom tool result instead of a user message?** Tool results have to be in response to a tool call the model made. UI events are *unsolicited*. Injecting them as user-role messages matches the SDK's intended escape hatch.

**Trade-offs:**
- (+) Works today on V2 SDK without custom infra.
- (+) Event log is linear and auditable — the conversation *is* the truth.
- (−) High-frequency edits (drag-resize a node) must be coalesced before they hit the mailbox; otherwise the agent is spammed. Debounce 500ms and only flush semantically meaningful events (cell focus, new state added, transition committed), not pixel-level movement.
- (−) If the agent is mid-tool-call, the event isn't seen until the tool completes. Usually fine; if it's a long research tool call, user can also press "Interrupt" (Pattern 3).

**Example:**
```typescript
// apps/agent-runtime/src/supervisor/session.ts
async function* sessionInput(mailbox: Mailbox): AsyncGenerator<SDKUserMessage> {
  while (!mailbox.closed) {
    const msg = await mailbox.next();          // blocks until user or UI event arrives
    if (msg.kind === 'chat')     yield { role:'user', content: msg.text };
    if (msg.kind === 'ui_event') yield { role:'user', content: renderUiEventPrompt(msg) };
  }
}
const session = await createSession({ agents: subagentConfigs, tools: customTools });
session.stream(sessionInput(mailbox)); // held open for entire project session
```

### Pattern 3: Pauseable / Resumable Sessions via SDK-Native Primitives (Not Temporal)

**What:** Use `createSession()` / `resumeSession(id)` / `interrupt()` from Claude Agent SDK V2. Persist `session_id` in Postgres. On UI "pause", call `interrupt()`; on "continue", re-stream into the same session. Full workflow engines (Temporal, Durable Objects) are over-engineered for this scope.

**When to use:** Always for interactive sessions. Reach for a queue/worker only for truly async batch work (e.g. nightly verification sweep of all projects), which is out of MVP scope.

**Persistence model:**
- `sessions` table: `(id, project_id, sdk_session_id, status, last_activity_at, checkpoint_at)`.
- On each assistant turn boundary, snapshot `sdk_session_id` + last message offset. SDK holds conversation history server-side; we only need the id to resume.
- If the Node process dies: supervisor restarts, reads all `status='active'` sessions, calls `resumeSession(sdk_session_id)` to reattach.
- Idle reaper: after N minutes idle, serialize final state, transition to `status='paused'`, release worker slot. Resume lazily on next user message.

**Known caveat:** [Issue #120 in claude-agent-sdk-typescript](https://github.com/anthropics/claude-agent-sdk-typescript/issues/120) flags that `session.close()` on V2 can require manual re-resume with a new id and lose in-progress context. Mitigation: never call `close()` for user-initiated pauses — only `interrupt()`. Reserve `close()` for hard session termination.

**Trade-offs:**
- (+) Zero extra infra; matches SDK's design intent.
- (+) One less place for state drift (SDK owns history, we own metadata).
- (−) Process-affinity required — a session lives on one runtime node. Use sticky WS routing or a (project_id → node_id) assignment table. This caps horizontal scale until we need more than one agent-runtime replica, which is fine for MVP small-team use.
- (−) If the SDK's V2 session semantics shift (still preview as of 2026-04), we may need an adapter. Wall off SDK usage behind `apps/agent-runtime/src/sdk/` so the blast radius is small.

### Pattern 4: Collaborative Canvas via Yjs, Decoupled From Agent Channel

**What:** The DFA graph and behavior tree canvases are backed by Yjs documents (one `Y.Doc` per project). Multiple humans collaborate via y-websocket. The *agent* does NOT edit the Yjs doc directly — it writes to the DB via `fs_write`/`dfa_write` tools, and a DB→Yjs projection applies the change to the Y.Doc server-side. This avoids the agent needing CRDT awareness.

**When to use:** For any canvas surface that multiple humans edit concurrently. Read-only views (Mermaid roadmap) don't need Yjs.

**Trade-offs:**
- (+) Human↔human conflicts resolved by Yjs automatically.
- (+) Agent writes stay simple ("overwrite these rows"); server-side applier reconciles into Y.Doc.
- (−) Two sync mechanisms (WS-chat + y-websocket) — keep them as separate WS endpoints, don't multiplex.
- (−) Need periodic Y.Doc snapshots to Postgres/S3 to bound replay cost.

### Pattern 5: Subagent Preservation via SDK Subagent Configs

**What:** Each gsd-dfa subagent (`gsd-planner`, `gsd-executor`, `gsd-verifier`, `gsd-phase-researcher`, `gsd-dfa-modeler`) becomes a `subagent config` passed to the Agent SDK with its own system prompt, tool allowlist, and (optionally) model. The orchestrator (main session) still uses the Task-equivalent mechanism — in V2, this is the SDK's built-in subagent spawning, which gives context isolation and parallel execution out of the box ([SDK Subagents docs](https://platform.claude.com/docs/en/agent-sdk/subagents)).

**Porting rules:**
- Lift the prompt text from `agents/gsd-*.md` (in the forked gsd-dfa repo) straight into a subagent config.
- Map each agent's `allowed-tools` frontmatter to the SDK's `tools` parameter.
- Tools that were shell-backed in CLI (Bash, git) are re-implemented as custom tools backed by the virtual FS / DB. `execute-phase`'s wave-based Task dispatch maps to parallel SDK subagent spawns — the SDK supports concurrent subagents natively.

**Trade-offs:**
- (+) Satisfies the PROJECT constraint "Agent 協定: 必須保留 gsd-dfa 的 subagent dispatching 模型".
- (−) Token cost scales with subagent count — keep the planner/verifier prompts aggressively pruned (the 47K cap in gsd-dfa CLAUDE.md already enforces this).

## Data Flow

### Primary Flow: User Chat → Agent → File Write → Canvas Update

```
[User types in ChatPane]
    │
    ▼
WebSocket (session channel) ──▶ BFF ──▶ Agent Runtime mailbox
                                              │
                                              ▼
                                  SDK streaming input yields user msg
                                              │
                                              ▼
                          Claude thinks, calls custom tool `dfa_write`
                                              │
                                              ▼
                        Tool handler (in Agent Runtime):
                         1. BEGIN TX
                         2. UPDATE dfa_states / dfa_transitions
                         3. UPDATE files (projection to markdown)
                         4. COMMIT
                         5. PUBLISH to Redis: `project:{id}:changed`
                                              │
                                              ▼
                          Redis fan-out to all BFF replicas
                                              │
                                              ▼
                          BFF pushes delta over WS to every subscribed client
                                              │
                                              ▼
                          Canvas re-renders from fresh DB query
                          (Yjs doc is updated by server-side applier in same step)
```

### Reverse Flow: Canvas Edit → Agent Reacts

```
[User drags new transition on DFA graph]
    │
    ▼
Local Yjs mutation ──▶ y-websocket ──▶ Yjs server persists to `yjs_docs`
    │                                       │
    │                                       ▼
    │                      Server-side applier derives row delta,
    │                      writes to dfa_transitions, publishes `project:{id}:changed`
    │
    └──▶ Client *also* emits a semantic UI event
         ("user added transition S1→S2 on event E")
         ──▶ session WS ──▶ Agent Runtime mailbox
                                  │
                                  ▼
                     SDK streaming input yields wrapped user message
                                  │
                                  ▼
                     Agent's next turn: "I see you added S1→S2 on E.
                     What should S2's behavior be on the next event?"
```

### Export Flow (git writeback / zip download)

```
[User clicks Export]
    │
    ▼
BFF: SELECT all files + dfa_* rows for project
    │
    ▼
planning-parser serializes rows → .planning/**/*.md (deterministic bytes)
    │
    ▼
Zip to S3, return signed URL  (or push commit via GitHub App)
```

## Multi-Tenancy Model

**Hierarchy:** `user` → `workspace_member` → `workspace` → `project` → `session / files / dfa_*`.

**Isolation strategy:** Shared-schema + Postgres RLS.

- Every tenant-scoped table has `workspace_id uuid not null`.
- RLS policy: `USING (workspace_id = current_setting('app.workspace_id')::uuid)`.
- BFF sets `app.workspace_id` via `SET LOCAL` at the start of every request transaction after verifying membership.
- Drizzle RLS integration ([Drizzle RLS docs](https://orm.drizzle.team/docs/rls)) declares policies alongside schema so they're versioned with migrations.

**Agent Runtime RLS posture:** Agent Runtime connects with a role that has RLS bypass OFF; it receives the `workspaceId` as part of the session startup handshake and sets `app.workspace_id` per query. An agent that somehow asks to read another workspace's files gets zero rows — no app-layer enforcement needed.

**Secret storage:** Per-user `claude_oauth_token` and `byok_api_key` live in `user_credentials` with column-level encryption (pgcrypto or KMS-wrapped key). Decrypted only in-memory in Agent Runtime, never logged, never returned to client.

## Scaling Considerations

| Scale | Architecture Adjustments |
|-------|--------------------------|
| 0-50 concurrent sessions (MVP) | Single agent-runtime node, single Postgres, single Redis. Sticky WS by `sessionId → node`. No sharding. |
| 50-500 concurrent sessions | Multiple agent-runtime nodes behind a session-affinity router (e.g. consistent-hash on `projectId`). Redis pub/sub fans out canvas updates across nodes. Yjs doc persistence moves from in-process to a Redis-backed provider. |
| 500+ concurrent sessions | Shard Postgres by `workspace_id`. Introduce a proper queue (BullMQ / SQS) for idle-session hydration. Consider splitting "hot" agent-runtime (interactive) from "cold" (idle/resume) pools. |

### Scaling Priorities

1. **First bottleneck: Agent Runtime per-node memory and Claude API concurrency**, because each open session pins a streaming generator + accumulated context. Fix by aggressively pausing idle sessions (SDK `interrupt()` + mark row paused; resume on next activity). Claude API rate limits per-token will bite before CPU does.
2. **Second bottleneck: WebSocket fan-out**. Two channels (session + Yjs) per user. Moves to Redis pub/sub or a dedicated realtime service (e.g. Soketi / Pusher) once you exceed one node.
3. **Third bottleneck: Yjs doc snapshot size** for long-lived projects. Schedule periodic compaction to a new root snapshot in `yjs_docs`.

## Anti-Patterns

### Anti-Pattern 1: Treating markdown files on disk as canonical

**What people do:** Mount a per-project directory, have the agent write real files, have the server watch the filesystem and re-parse.
**Why it's wrong:** No RLS, no transactional multi-writer safety, impossible to scale horizontally (who owns the disk?), markdown parsing on every keystroke is absurd for the matrix view.
**Do this instead:** Virtual FS over Postgres (Pattern 1). Export is the only time markdown becomes real bytes.

### Anti-Pattern 2: Letting the agent hold Yjs awareness directly

**What people do:** Give the agent a `yjs_mutate` tool and make it participate as a CRDT peer.
**Why it's wrong:** Couples agent tool surface to CRDT internals. Debugging becomes horrible. The agent "fighting" a human user in the Y.Doc produces weird races.
**Do this instead:** Agent writes to DB rows; server-side applier translates into Y.Doc mutations. Humans edit Y.Doc directly. One-way arrow from agent, two-way arrow from humans, converging on DB as truth.

### Anti-Pattern 3: Reaching for Temporal / Durable Objects for session pause/resume

**What people do:** Assume "long-running AI session = workflow engine".
**Why it's wrong:** The Claude Agent SDK already provides durable session IDs and `resumeSession()`. Wrapping it in Temporal adds a state machine on top of a state machine.
**Do this instead:** Use SDK primitives (Pattern 3). Add Temporal only when you have a provably async batch use-case.

### Anti-Pattern 4: Multiplexing chat + Yjs + presence over one WebSocket

**What people do:** One mega-WS with a `type:` field.
**Why it's wrong:** Yjs expects its own binary protocol; chat deltas are JSON; mixing them forces custom framing and breaks y-websocket's off-the-shelf providers.
**Do this instead:** Two separate WS endpoints under different paths (`/ws/session/:id`, `/ws/yjs/:docId`). Share an auth cookie but not a connection.

### Anti-Pattern 5: Injecting UI events as fake tool-call results

**What people do:** Synthesize a tool-call response to poke the agent with UI state.
**Why it's wrong:** Tool results must correspond to a tool call the model actually made. Faking one confuses the model and breaks the conversation log's auditability.
**Do this instead:** Inject as mid-session user-role messages via streaming input (Pattern 2).

## Integration Points

### External Services

| Service | Integration Pattern | Notes |
|---------|---------------------|-------|
| **Anthropic Claude API** | Via Claude Agent SDK V2 TS, OAuth token (`claude setup-token`) primary, BYOK API key fallback | V2 is preview — wall off behind `apps/agent-runtime/src/sdk/`. Monitor [CHANGELOG](https://github.com/anthropics/claude-agent-sdk-typescript/blob/main/CHANGELOG.md). |
| **GitHub OAuth** | NextAuth GitHub provider; store `access_token` scoped to `repo` if export-to-git is enabled | Use GitHub App (not personal OAuth app) for future org-install flows. |
| **Postgres (Neon/Supabase)** | Drizzle ORM with RLS policies declared in schema | Prefer Neon for branching per-PR environments; Supabase if you want Realtime as a built-in. |
| **Object Storage** | S3 SDK / R2 compatible client for export zips and Y.Doc snapshots | Presigned URLs for downloads; never proxy through BFF. |
| **Redis** | pub/sub for cross-node fan-out; optional Yjs persistence backend | Upstash is sufficient at MVP scale. |

### Internal Boundaries

| Boundary | Communication | Notes |
|----------|---------------|-------|
| Web ↔ BFF | HTTP + WSS | Same Next.js process; no network hop. |
| BFF ↔ Agent Runtime | WSS + internal HTTP | Bridge session WS → agent mailbox. Token-auth the internal hop. |
| Agent Runtime ↔ Postgres | Drizzle client with RLS role | Runtime runs per-query `SET LOCAL app.workspace_id`. |
| Agent Runtime ↔ Claude | Agent SDK V2 | One SDK session = one project-user session. |
| BFF ↔ Redis | ioredis | Publish on tool-write; subscribe per-client-WS. |

## Suggested Build Order / Dependency Graph

Dependencies shown as `X → Y` meaning "Y depends on X". Group Z labels a phase.

```
[Z0 Foundations]
  monorepo skeleton → shared-types → planning-parser + dfa-model (pure libs)
                                   → gsd-compat (golden-file tests vs gsd-dfa output)

[Z1 Data plane]                                         (depends on Z0)
  Drizzle schema + migrations + RLS policies → seed workspaces/projects CRUD
                                             → virtual FS module (vfs) in agent-runtime

[Z2 Auth + tenancy]                                     (depends on Z1)
  NextAuth GitHub OAuth → workspace invite flow → RLS end-to-end tests

[Z3 Agent runtime MVP — single-turn]                    (depends on Z1)
  Claude Agent SDK V2 wrapper (createSession, stream) → fs_read / fs_write custom tools
    → minimal chat WS (no UI events yet) → round-trip: user types → agent writes a file → DB row appears

[Z4 Subagent config port]                               (depends on Z3)
  Port gsd-planner, gsd-phase-researcher, gsd-verifier, gsd-executor, gsd-dfa-modeler
  configs from gsd-fork/agents/*.md → SDK subagent configs → parallel dispatch test

[Z5 Canvas read-only]                                   (depends on Z1)
  ROADMAP Mermaid view → DFA graph React Flow (read-only from DB) → BehaviorTree view
  → Verification gaps list
  (Canvas renders from DB; no editing yet. Ships a "useful viewer" milestone.)

[Z6 Realtime fan-out]                                   (depends on Z3 + Z5)
  Redis pub/sub on tool-write → BFF WS push → Canvas re-query on change
  (After this: agent writes → canvas updates live. Core demo works.)

[Z7 Session pause/resume]                               (depends on Z3)
  sessions table + sdk_session_id persistence → interrupt()/resume() wiring
  → idle reaper → reconnect-after-restart supervisor
  (Critical before exposing long research/execute-phase flows.)

[Z8 Canvas edit → agent reverse channel]                (depends on Z6 + Z7)
  Zustand local store → semantic UI event coalescing → ui_event stream to mailbox
  → agent streaming-input injection → prompt wrapping
  (This is the differentiating feature. Gate behind a feature flag initially.)

[Z9 Multi-user collaborative canvas]                    (depends on Z5)
  Yjs doc per project → y-websocket endpoint → server-side DB↔Y.Doc applier
  → awareness (cursors, selections) → conflict test matrix

[Z10 Export / git writeback]                            (depends on Z1 + Z0)
  Deterministic serializer golden tests vs gsd-dfa CLI output → zip download
  → GitHub App for commit writeback (later)

[Z11 Hardening]                                         (depends on all)
  Token encryption at rest, rate limiting per workspace, audit log,
  observability (OpenTelemetry), error boundaries, session cost dashboard
```

**Critical path for first demo-able product:** Z0 → Z1 → Z3 → Z5 → Z6. At that point you can show "chat with agent, canvas updates live". Z7 and Z8 make it actually useful; Z9 makes it collaborative; Z10 closes the gsd-dfa CLI interop loop.

**Risk-front-loaded order:** Z3 and Z7 prove out Claude Agent SDK V2's session model, which is the single biggest unknown (V2 is preview). Do those before investing heavily in canvas polish.

## Sources

- [Claude Agent SDK TypeScript V2 preview](https://platform.claude.com/docs/en/agent-sdk/typescript-v2-preview) — HIGH confidence, official docs
- [Agent SDK Sessions](https://platform.claude.com/docs/en/agent-sdk/sessions) — HIGH, official
- [Streaming Input mode](https://platform.claude.com/docs/en/agent-sdk/streaming-vs-single-mode) — HIGH, official; confirms mid-session user-message injection
- [Agent SDK Subagents](https://platform.claude.com/docs/en/agent-sdk/subagents) — HIGH, official; confirms native parallel subagent support
- [claude-agent-sdk-typescript CHANGELOG](https://github.com/anthropics/claude-agent-sdk-typescript/blob/main/CHANGELOG.md) — HIGH
- [Issue #120: V2 interrupt without closing session](https://github.com/anthropics/claude-agent-sdk-typescript/issues/120) — MEDIUM, flags preview caveat
- [Building agents with the Claude Agent SDK (Anthropic)](https://www.anthropic.com/engineering/building-agents-with-the-claude-agent-sdk) — HIGH
- [React Flow Collaborative example](https://reactflow.dev/examples/interaction/collaborative) — HIGH
- [React Flow Multiplayer guide](https://reactflow.dev/learn/advanced-use/multiplayer) — HIGH
- [Yjs repo](https://github.com/yjs/yjs) — HIGH
- [Synergy Codes: Real-time collaboration in React Flow with Yjs](https://www.synergycodes.com/blog/real-time-collaboration-for-multiple-users-in-react-flow-projects-with-yjs-e-book) — MEDIUM, vendor but detailed
- [Drizzle ORM RLS](https://orm.drizzle.team/docs/rls) — HIGH, official
- [Multi-Tenant Architecture Patterns in Next.js (Achromatic)](https://www.achromatic.dev/blog/multi-tenant-architecture-nextjs) — MEDIUM
- [Neon RLS announcement](https://dev.to/neon-postgres/introducing-neon-authorize-simplifying-row-level-security-for-postgres-14fp) — MEDIUM

---
*Architecture research for: AI-agent-native collaborative spec-design web app with DFA visualization*
*Researched: 2026-04-15*
