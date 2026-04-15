# Feature Research

**Domain:** AI-agent-native collaborative spec-design web app (chat + interactive DFA diagram editor)
**Researched:** 2026-04-15
**Confidence:** MEDIUM-HIGH (competitor feature sets verified from official docs / 2026 comparisons; user-expectation claims calibrated against three adjacent product categories)

## Feature Landscape

Three distinct adjacent categories set user expectations for gsd-dfa-studio:

1. **Chat-with-artifacts AI tools** — Claude Projects/Artifacts, ChatGPT Canvas, v0.dev, Lovable, Replit Agent, Cursor
2. **Collaborative diagram editors** — tldraw, Excalidraw, Stately Studio, Eraser, Whimsical, draw.io
3. **Spec / planning / doc tools** — Linear, Notion AI, Height, Mission Control

Users arriving from any of these three worlds will project expectations onto gsd-dfa-studio. The table stakes section captures the intersection of all three.

### Table Stakes (Users Expect These)

Features users assume exist. Missing these = product feels incomplete / "toy demo."

| Feature | Why Expected | Complexity | Notes |
|---------|--------------|------------|-------|
| **Persistent chat history per project** | Every AI-artifacts tool (Claude Projects, Canvas, Cursor) persists the conversation; without it, users cannot resume yesterday's planning session | S | Thread-per-project model; store messages + tool-use + artifact refs. Must survive page reload and agent restart |
| **GitHub OAuth login** | Listed in PROJECT Active reqs; developer audience treats "log in with GitHub" as table stakes | S | Use NextAuth / Auth.js; scope: `read:user`, `repo` (for later git write-back) |
| **Project / workspace concept** | Claude Projects, ChatGPT Projects, Linear, Notion — all products group related artifacts under a named container | S | `Project` entity = owner + members + `.planning/` tree + chat threads |
| **Team sharing (invite collaborators)** | PROJECT explicitly lists "專案團隊共享"; Stately Studio, Linear, Notion all have it | M | Role model (owner/editor/viewer); invite by email or GitHub handle. Multiplayer live-cursor can defer — async sharing is table stakes, real-time editing is a differentiator |
| **File-tree view of `.planning/`** | Users know the gsd-dfa CLI output; the UI must show the same structure or they won't trust it | S | Read-only tree with badges for modified / new files |
| **Markdown rendering with syntax highlighting** | Cursor, Claude, Canvas all render markdown/code blocks; gsd-dfa artifacts ARE markdown | S | react-markdown + shiki; GFM (tables, task lists) required because `.planning/` uses them heavily |
| **File diff view** | When the agent modifies `{phase_num}-DFA-*.md`, the user must see what changed. Every artifacts tool has this (Canvas diff, Cursor inline diff, Claude Artifacts version diff) | M | Use monaco-diff or react-diff-view; show inline in chat AND in right panel when file is open |
| **Version history / undo for artifacts** | Stately version history, Claude Artifacts versions, Canvas revert — users expect a safety net when AI modifies their spec | M | Append-only snapshot per agent turn; restore = write new snapshot. Per-file is sufficient for MVP; per-project tag is v1.x |
| **Export to markdown / download `.planning/`** | Users must be able to get their data out — mandatory for any spec tool; also doubles as "commit to git" pathway | S | ZIP of `.planning/` tree. PROJECT constraint: format must be byte-identical to CLI |
| **Streaming agent responses** | Every LLM chat product streams tokens; non-streaming feels broken in 2026 | S | SSE from Claude Agent SDK; render partial tool-use blocks too |
| **Stop / interrupt generation button** | PROJECT explicitly lists "可暫停/恢復 session"; Cursor, Claude all have stop button | M | Needs Agent SDK cancel hook + server-side session state that survives cancel |
| **Copy message / copy code block** | Trivial but absent = feels amateur | XS | Standard clipboard API |
| **Dark mode** | Developer-tool table stakes | XS | Tailwind `dark:` classes; respect `prefers-color-scheme` |
| **Keyboard shortcuts for chat send / stop** | Cursor, Claude, Canvas — all have Cmd+Enter to send | XS | — |
| **Search within project (chat + files)** | Notion, Linear, Claude Projects all have cross-document search; essential once a project has >5 phases | M | Postgres full-text over chat messages + `.planning/` file contents |
| **Error toasts + graceful agent failure** | Agent calls fail (rate limit, token expired, tool error). Silent failure = lost trust | S | Surface tool errors in chat with retry affordance; never hide a failed write |
| **Render DFA as visual diagram (read-only minimum)** | Anyone seeing "DFA studio" in the name expects a diagram, not markdown. Stately, XState, Mermaid Chart all render automatically | M | React Flow for interactive, Mermaid for fallback/export (matches PROJECT decision) |
| **Render ROADMAP as visual (phases + progress)** | Linear roadmap view, Height milestones — users expect "where are we" at a glance | M | Horizontal phase bar with status colors; click to drill into phase files |
| **Mobile-readable (not mobile-editable)** | Users check project status on phone; full editing can be desktop-only | S | Responsive read-only mode; disable edit affordances below tablet breakpoint |
| **Auto-save (no "save" button)** | Notion, Linear, tldraw, Canvas — nothing in this space has an explicit save button | S | Debounced write on every edit; show sync indicator |

### Differentiators (Competitive Advantage)

Features that set the product apart. These align with PROJECT Core Value and must be where engineering effort concentrates.

| Feature | Value Proposition | Complexity | Notes |
|---------|-------------------|------------|-------|
| **Interactive State×Event matrix editor** | Core differentiator. Stately has a state diagram; nobody has the **transition matrix** as a first-class editable grid with completeness visualization (empty cells highlighted). Directly realizes PROJECT Core Value | L | React grid component; each cell = transition + effects; writes back to `{phase_num}-DFA-TRANSITIONS.md`. Empty/unreachable cells flagged. This IS the product — do it well |
| **UI → agent reverse channel (structured events)** | Not present in any competitor. Claude Artifacts / Canvas are one-way (agent writes, user reads). Here, every UI edit becomes a typed event (`dfa.cell.filled`, `btree.node.added`, `phase.marked_done`) injected into agent context so next turn is grounded in what the user just did | L | Event schema + queue; agent system-prompt pre-pends "User just did X in UI"; crucial for "bidirectional sync" value prop |
| **DFA completeness gap visualization** | Verifier output (uncovered transitions, missing terminal states, unreachable states) rendered as overlay on the diagram/matrix, not buried in `VERIFICATION.md` | M | Parse `VERIFICATION.md` + DFA files; tint cells/nodes red. Subtly teaches the methodology |
| **Phase progress visualization** | ROADMAP.md + phase status files rendered as progress timeline with live agent-activity indicator ("planner is working on Phase 3…") | M | Derived from `.planning/phases/XX/STATUS.md` + active agent session state |
| **Pausable / resumable long-running agent tasks** | PROJECT explicit. Research/execute-phase can run 5–30 min. Competitors mostly treat chat turn as atomic; here the user can pause, edit the diagram, and resume — and the agent sees the edit | L | Agent SDK session persistence + checkpoint + UI-event replay on resume. High technical risk, high differentiation |
| **`.planning/` format 100% compatible with gsd-dfa CLI** | No competitor interops with a CLI spec-driven workflow. Users can switch between `/gsd-*` commands in terminal and this UI on same project without conversion | M | Enforced by integration tests; no proprietary DB-only fields in artifacts |
| **Subagent orchestration visibility** | Claude Code hides subagents; here show a live panel: "planner spawned phase-researcher (running), verifier (pending)" with per-agent logs and per-agent tool usage | M | Taps Agent SDK hooks for subagent lifecycle; read-only panel for MVP, interactive (cancel individual subagent) in v1.x |
| **Click-to-ask: select diagram element → ask agent about it** | Selecting a state node or matrix cell pre-fills chat with structured context ("About state `AWAITING_CONFIRM`, transition on `TIMEOUT`: …"). Couples UI and agent tightly | M | Selection state → structured prompt prefix; smaller version of reverse-channel |
| **Behavior-tree (BT) view alongside DFA** | gsd-dfa's DFA-BTREE.md exists; visualizing it gives planners a second lens. Stately and others don't have BT | M | React Flow with BT-specific node types (sequence/selector/action); same bidirectional edit model as DFA |
| **Verification coverage "health score" per phase** | Numeric completeness % per phase derived from DFA transition coverage × scenario coverage × BT leaf coverage. Makes "done-ness" objective | S | Simple aggregation of verifier outputs; displayed on phase card |
| **BYOK with Claude OAuth token as default** | PROJECT explicit. Differentiator vs v0/Lovable/Cursor which bill per-seat or per-token. Here user's Claude Max subscription pays for it | M | Encrypted token storage (PROJECT constraint), env switch OAuth ↔ API key |
| **Mermaid / React Flow dual-render** | PROJECT decision. Read-only embed (docs, exports, print) uses Mermaid; interactive editor uses React Flow. Users get shareable diagrams for free | S | Single canonical DFA model → two renderers |

### Anti-Features (Commonly Requested, Often Problematic)

Features that seem good but create problems — deliberately NOT in MVP.

| Feature | Why Requested | Why Problematic | Alternative |
|---------|---------------|-----------------|-------------|
| **Rich-text WYSIWYG editor for spec files** | "Notion-like editing feels nicer than markdown" | Breaks PROJECT constraint of `.planning/` CLI compatibility; serialization round-trips lose data; markdown IS the source of truth for gsd-dfa agents | Monaco/CodeMirror with live markdown preview pane. Users see rendered output without WYSIWYG lossy roundtrip |
| **Real-time multiplayer cursors / simultaneous editing** | Figma / tldraw set the expectation | CRDTs on top of `.planning/` markdown + agent-driven writes is a huge engineering project. Editing conflicts with the agent's own writes need resolution. Wrong problem to solve in MVP when agent-driven edits are 90% of writes | Optimistic locking + "someone else is editing" indicator + async refresh. Revisit after MVP validates core loop |
| **Video / voice chat / audio recording** | Collaboration tool creep; "we added Zoom huddles" | Zero alignment with spec-driven DFA methodology; massive infra (WebRTC, storage, transcription); distracts from the chat+diagram loop | Out of scope. Users can use their existing video tool |
| **Analytics / usage dashboards** | PM instinct; "track feature adoption" | Premature — MVP is validating the core loop, not optimizing it. Adds privacy/consent surface. Drains focus | Manual session observation for early users. Add PostHog/Amplitude only after v1.0 when metrics questions are specific |
| **Multi-AI-provider support (OpenAI/Gemini/Kimi/Qwen)** | "Don't lock users to Claude" | PROJECT explicit out-of-scope. Loses Claude-specific features (prompt cache, extended thinking, subagents). Abstraction layer slows MVP | Provider-agnostic adapter interface reserved but unused. Deferred to v1.0+ |
| **SaaS billing / Stripe / usage metering** | "Need revenue path" | PROJECT explicit out-of-scope. Premature monetization before PMF. Adds tax/compliance surface | BYOK pushes inference cost to user's own Claude subscription. Small-team free tier indefinitely during MVP |
| **Generic task/todo management (non-DFA flows)** | "Make it a full project manager" | PROJECT explicit out-of-scope. "普通 todo list 有太多競品." Dilutes DFA differentiation | Users who want Linear/Height should use those. We own the DFA-spec niche |
| **AI model selector in UI ("pick opus/sonnet/haiku per message")** | Power-user request | Most users make bad choices; gsd-dfa already routes agent→model deliberately. Exposing this invites "why is it slow? oh I picked opus for the linter" support tickets | Hide per-message; expose only as workspace default in settings. Agent routing stays server-side |
| **Browser-based code execution / sandbox** | v0, Lovable, Replit have it; "my spec should be runnable" | gsd-dfa outputs specs, not runnable apps. Massive sandbox infra (containers, quotas, security). Off-mission | Out of scope. Generated code lives in user's own repo via `.planning/` + git write-back |
| **Custom agent authoring UI** | "Let me add my own subagent types" | Security surface (prompt injection via shared agents); dilutes the curated planner/executor/verifier/researcher set that embodies the methodology | Code-level fork for now; UI-level agent authoring is v2+ once core methodology is stable |
| **Public artifact gallery / community templates** | Claude has artifact remix gallery | Premature network effect; moderation burden; most users' specs are private | Export/import as ZIP is enough. Gallery is v2+ |
| **"Undo" across agent turns (time-travel debugging)** | "I want to revert to 3 turns ago including agent state" | Agent state rollback is hard (tool calls have side-effects, file writes, external API calls). Partial undo is worse than no undo | Per-file version history (table stakes) + "start new branch from this turn" (v1.x). No full session time-travel |
| **Offline mode / PWA** | Excalidraw has it | Agents require network (Claude API); offline is meaningless for 95% of the workflow | Out of scope. Read-only offline cache of last-viewed files might come in v1.x |
| **Plugin / MCP marketplace** | Claude Artifacts added MCP support | MCP integration for agents is valuable (planned, not marketplace). A marketplace is premature distribution; focus on core tools first | Ship built-in tools in MVP; expose MCP server config in v1.x; marketplace only at scale |

## Feature Dependencies

```
GitHub OAuth login
    └──requires──> (nothing; foundational)

Project / workspace concept
    └──requires──> GitHub OAuth login

File-tree view of .planning/
    └──requires──> Project / workspace concept
    └──requires──> .planning/ storage model (DB-backed mirror)

Persistent chat history per project
    └──requires──> Project / workspace concept
    └──requires──> Streaming agent responses (for live write path)

Streaming agent responses
    └──requires──> Claude Agent SDK backend integration
    └──requires──> Stop / interrupt generation

Stop / interrupt generation
    └──requires──> Server-side session state (so cancel is clean)
    └──enables──> Pausable/resumable long-running agent tasks

File diff view
    └──requires──> Version history / undo for artifacts
    └──requires──> Markdown rendering

Version history / undo for artifacts
    └──requires──> .planning/ storage model with snapshot capability

Render DFA as visual diagram (read-only)
    └──requires──> DFA markdown parser (reads {phase_num}-DFA-*.md)
    └──enables──> Interactive State×Event matrix editor
    └──enables──> DFA completeness gap visualization
    └──enables──> Click-to-ask: select diagram element

Interactive State×Event matrix editor
    └──requires──> Render DFA as visual diagram
    └──requires──> .planning/ write-back pipeline
    └──requires──> UI → agent reverse channel   (to make edits agent-aware)

UI → agent reverse channel
    └──requires──> Persistent chat history
    └──requires──> Event schema definition
    └──enables──> Pausable/resumable agent tasks (edit-during-pause becomes useful)
    └──enables──> Click-to-ask feature

DFA completeness gap visualization
    └──requires──> Render DFA
    └──requires──> Verifier output parsing (VERIFICATION.md)

Phase progress visualization
    └──requires──> ROADMAP.md parser
    └──requires──> Phase STATUS.md parser

Subagent orchestration visibility
    └──requires──> Agent SDK subagent hooks
    └──requires──> Streaming responses

Pausable / resumable long-running agent tasks
    └──requires──> Stop / interrupt generation
    └──requires──> UI → agent reverse channel
    └──requires──> Server-side session state durability

Team sharing
    └──requires──> Project / workspace concept
    └──requires──> Role model in DB
    └──conflicts──> Real-time multiplayer editing (anti-feature) — stick to async

BYOK + Claude OAuth token
    └──requires──> Encrypted secret storage (PROJECT security constraint)
    └──enables──> Claude Agent SDK integration

Behavior-tree (BT) view
    └──requires──> DFA-BTREE.md parser
    └──reuses──> React Flow infrastructure from DFA view

Verification health score
    └──requires──> Verifier output parsing
    └──requires──> Phase progress visualization
```

### Dependency Notes

- **Reverse channel is the backbone.** Every differentiator (interactive matrix, click-to-ask, pausable agents, BT editor) funnels through the UI→agent event pipeline. Ship this early; half the product hinges on it.
- **`.planning/` storage model is foundational.** The DB schema that mirrors `.planning/` on disk (while round-tripping to markdown) is the hardest invisible piece. Every artifact feature requires it. Do not skip designing it properly.
- **Stop + resume are coupled.** A clean stop that preserves session state is 80% of the work for full pause/resume. Don't ship stop as "kill the process" — do it as checkpoint-and-halt from day one.
- **Team sharing (async) conflicts with multiplayer (anti-feature).** Keep a hard line: invites, roles, and "last editor" indicators yes; CRDT real-time no.
- **Version history enables diff view.** You get both for the price of one snapshot pipeline.

## MVP Definition

### Launch With (v1.0 / first usable)

Minimum viable product — what's needed to validate the core hypothesis: **"Interactive DFA matrix + reverse-channel agent dialogue makes spec-driven planning 10x better than CLI."**

**Foundation:**
- [ ] GitHub OAuth login — foundational
- [ ] Project / workspace concept — foundational
- [ ] `.planning/` DB storage with markdown round-trip — data layer; blocks everything
- [ ] BYOK + Claude OAuth token (encrypted) — required to actually call the agent

**Core chat-with-artifacts loop:**
- [ ] Persistent chat history per project — can't validate anything without resume
- [ ] Streaming agent responses — 2026 baseline
- [ ] Stop / interrupt generation — required for agent-heavy flows
- [ ] File-tree view + markdown rendering + syntax highlighting — must see artifacts
- [ ] File diff view — must see what the agent changed
- [ ] Version history (per-file snapshot) — safety net + diff source
- [ ] Export to markdown (ZIP `.planning/`) — data-out guarantee
- [ ] Error toasts + graceful agent failure — trust foundation

**DFA differentiators (the reason to exist):**
- [ ] Render DFA as React Flow diagram (read + basic drag) — without this, "DFA studio" is a lie
- [ ] Interactive State×Event matrix editor with write-back — Core Value realization
- [ ] UI → agent reverse channel (event schema + injection) — the other half of Core Value
- [ ] DFA completeness gap visualization (red cells) — makes the methodology legible
- [ ] Render ROADMAP + phase progress — users need orientation

**Basics no one forgives missing:**
- [ ] Dark mode — XS cost, huge perception impact
- [ ] Keyboard shortcuts (Cmd+Enter send, Esc stop) — XS
- [ ] Copy message / copy code — XS
- [ ] Auto-save — S
- [ ] Mobile-readable responsive layout — S

**Single-user scope only** — team sharing deferred; see v1.x.

### Add After Validation (v1.x)

Features to add once the core loop is proven to create value for at least one small team.

- [ ] **Team sharing (invite + roles)** — trigger: first user asks "how do I show this to my teammate?"
- [ ] **Project-wide search (chat + files)** — trigger: projects exceed ~5 phases; findability breaks down
- [ ] **Behavior-tree (BT) view** — trigger: users start engaging with DFA-BTREE.md output; extends same React Flow foundation
- [ ] **Subagent orchestration visibility panel** — trigger: users ask "what is it doing?" during long runs; shipping-without-this is viable but suboptimal
- [ ] **Pausable / resumable long-running agent tasks** — trigger: users complain about "restarting research from scratch" after accidental tab close. High-complexity; defer unless the pain is real
- [ ] **Click-to-ask: select element → structured prompt** — trigger: users manually quote DFA cells in chat; this formalizes the pattern
- [ ] **Verification health score per phase** — trigger: first request for "how complete is my spec?"
- [ ] **Git write-back to user's repo** — trigger: users ask to commit from UI directly
- [ ] **Mermaid export for docs/print** — trigger: first "can I put this diagram in our Notion?" request
- [ ] **MCP server configuration UI** — trigger: advanced users want custom tools in their agents
- [ ] **Per-project AI model default selector** — trigger: users want to default to Haiku for cheaper explorations
- [ ] **Cross-turn branching ("start new branch from this message")** — trigger: users want to explore alternate planning paths

### Future Consideration (v2+)

Features to defer until product-market fit is established and a specific case justifies the investment.

- [ ] **Real-time multiplayer editing (CRDT cursors)** — defer: massive eng investment; async sharing covers 90% of team use cases
- [ ] **Offline / PWA mode** — defer: agents are network-bound; minimal value
- [ ] **Public artifact gallery + remix** — defer: needs user base + moderation; premature network effect
- [ ] **Multi-provider AI support (OpenAI/Gemini/Kimi/Qwen)** — defer: PROJECT-level decision; MVP stays Claude-only
- [ ] **SaaS billing / metered plans** — defer: BYOK funds inference; monetization is post-PMF
- [ ] **Electron / self-hosted edition** — defer: cloud-first covers the target audience
- [ ] **Custom user-authored subagents** — defer: security + methodology risks
- [ ] **Full session time-travel / replay** — defer: agent-state rollback is a hard research problem
- [ ] **Browser-based code execution sandbox** — defer: off-mission; spec tool, not runtime
- [ ] **Analytics / usage dashboards** — defer: add only when specific metric questions exist

## Feature Prioritization Matrix

| Feature | User Value | Implementation Cost | Priority |
|---------|------------|---------------------|----------|
| Interactive State×Event matrix editor | HIGH | HIGH (L) | P1 |
| UI → agent reverse channel | HIGH | HIGH (L) | P1 |
| `.planning/` DB + markdown round-trip | HIGH (enabler) | HIGH (L) | P1 |
| Persistent chat history | HIGH | LOW (S) | P1 |
| Streaming agent responses | HIGH | LOW (S) | P1 |
| Stop / interrupt generation | HIGH | MEDIUM (M) | P1 |
| File diff view | HIGH | MEDIUM (M) | P1 |
| Version history per file | HIGH | MEDIUM (M) | P1 |
| GitHub OAuth login | MEDIUM (foundational) | LOW (S) | P1 |
| BYOK + Claude OAuth token | HIGH | MEDIUM (M) | P1 |
| Render DFA as React Flow | HIGH | MEDIUM (M) | P1 |
| DFA completeness gap visualization | HIGH | MEDIUM (M) | P1 |
| Render ROADMAP + phase progress | MEDIUM | MEDIUM (M) | P1 |
| Markdown rendering + syntax highlighting | HIGH | LOW (S) | P1 |
| File-tree view | HIGH | LOW (S) | P1 |
| Export to markdown ZIP | MEDIUM | LOW (S) | P1 |
| Error toasts + graceful failures | HIGH | LOW (S) | P1 |
| Auto-save | MEDIUM | LOW (S) | P1 |
| Dark mode | MEDIUM | XS | P1 |
| Keyboard shortcuts | MEDIUM | XS | P1 |
| Team sharing (invite + roles) | HIGH | MEDIUM (M) | P2 |
| Pausable / resumable agent tasks | HIGH | HIGH (L) | P2 |
| Behavior-tree view | MEDIUM | MEDIUM (M) | P2 |
| Subagent orchestration visibility | MEDIUM | MEDIUM (M) | P2 |
| Click-to-ask selection → prompt | MEDIUM | MEDIUM (M) | P2 |
| Project-wide search | MEDIUM | MEDIUM (M) | P2 |
| Verification health score | MEDIUM | LOW (S) | P2 |
| Git write-back to user's repo | MEDIUM | MEDIUM (M) | P2 |
| Mermaid read-only export | LOW | LOW (S) | P2 |
| MCP server config UI | LOW | MEDIUM (M) | P3 |
| Cross-turn branching | LOW | MEDIUM (M) | P3 |
| Real-time multiplayer cursors | LOW (MVP) | HIGH (L) | P3 / anti |
| Multi-provider AI support | LOW (now) | HIGH (L) | P3 |
| SaaS billing | LOW (now) | HIGH (L) | P3 |
| Public artifact gallery | LOW | HIGH (L) | P3 |

**Priority key:**
- **P1** — Must ship in MVP (v1.0)
- **P2** — v1.x after core loop validates
- **P3** — v2+, only if specific demand emerges

**T-shirt size key:** XS < 1 day · S ≈ 1–3 days · M ≈ 1–2 weeks · L ≈ 3+ weeks / cross-cutting

## Competitor Feature Analysis

| Feature | Claude Projects/Artifacts | Stately Studio | tldraw / Excalidraw | v0 / Lovable / Cursor | Our Approach |
|---------|---------------------------|----------------|---------------------|-----------------------|--------------|
| Chat with AI | Yes, native | Partial (AI assist) | No | Yes, native | Yes, native — Claude Agent SDK with subagent orchestration preserved |
| Artifact/document pane alongside chat | Yes (Artifacts) | N/A (diagram-only) | N/A | Yes (code preview) | Yes — file tree + DFA diagram + matrix editor |
| State machine diagram editor | No | Yes (core) | No (generic) | No | Yes, with DFA-specific transition matrix on top |
| **State × Event transition matrix (editable grid)** | No | No (has diagram only) | No | No | **Yes — core differentiator** |
| Completeness / gap analysis | No | Partial (validation) | No | No | Yes — transitions, reachability, terminals visualized |
| UI → AI reverse channel (structured edit events) | No (artifacts edits don't feed back structured) | No | No | Partial (code edits are re-fed to AI in Cursor) | Yes — typed event schema, core to Core Value |
| Version history per artifact | Yes | Yes | Yes (tldraw) | Yes (Cursor git) | Yes — per-file snapshots |
| File diff view | Yes | No | No | Yes (Cursor) | Yes — inline in chat + dedicated pane |
| Team sharing | Yes (Projects share) | Yes (teams, premium) | Yes (rooms) | Yes | Yes — async invites + roles (no live cursors in MVP) |
| Real-time multiplayer | Partial | "Coming soon" | Yes | No | **No (anti-feature in MVP)** |
| CLI / file-system compatibility | No | Partial (VS Code ext) | No | Yes (Cursor = IDE) | **Yes — 100% `.planning/` compat with gsd-dfa CLI** |
| Subagent orchestration | Hidden | N/A | N/A | Hidden | Visible (read-only panel MVP, controls in v1.x) |
| BYOK / bring your own AI | No | No | N/A | Mixed | Yes — Claude OAuth default, API key fallback |
| Pausable long-running agent tasks | Limited | N/A | N/A | Limited | Yes — first-class, drives reverse-channel value |
| Export data | Yes | Yes (code gen) | Yes | Yes | Yes — ZIP of `.planning/` markdown |

**Strategic takeaway:** No adjacent product owns the intersection of (a) AI-native spec-driven chat, (b) interactive DFA/state-machine matrix editing, (c) structured UI→AI reverse channel, and (d) CLI-compatible file format. That four-way intersection is the defensible moat. Every P1 in the priority matrix serves it directly.

## Sources

**Competitor products analyzed:**
- [Claude Projects & Artifacts overview (MindStudio)](https://www.mindstudio.ai/blog/what-is-claude-generative-ui-vs-canvas-artifacts)
- [ChatGPT Canvas vs Claude Artifacts deep-dive (XsOne)](https://xsoneconsultants.com/blog/chatgpt-canvas-vs-claude-artifacts/)
- [Claude Artifacts + ChatGPT Canvas + Perplexity Spaces comparison (altar.io)](https://altar.io/next-gen-of-human-ai-collaboration/)
- [Stately Studio docs (official)](https://stately.ai/docs/studio)
- [Stately.ai platform overview](https://stately.ai/)
- [statelyai/xstate (GitHub)](https://github.com/statelyai/xstate)
- [Excalidraw vs tldraw 2026 comparison (openalternative.co)](https://openalternative.co/compare/excalidraw/vs/tldraw)
- [tldraw vs Excalidraw (Oreate AI blog)](https://www.oreateai.com/blog/tldraw-vs-excalidraw-finding-your-digital-sketchpad-sweet-spot/60b6daa05d25787c2db0675d5f7d9471)
- [excalidraw vs drawio vs tldraw vs miro vs lucidchart vs figma (Ritza)](https://ritza.co/articles/gen-articles/excalidraw-vs-drawio-vs-tldraw-vs-miro-vs-lucidchart-vs-figma/)
- [Claude Artifacts evolution / microapp dev environment (Tom's Guide)](https://www.tomsguide.com/ai/claude-just-made-two-of-its-best-features-free-heres-how-to-use-projects-and-artifacts)

**Project-internal sources:**
- `/home/barai/external_disk/barai/gsd-dfa-studio/.planning/PROJECT.md` — Active requirements, Out of Scope, Constraints, Key Decisions
- gsd-dfa methodology reference (this repo's `/home/barai/external_disk/barai/gsd-fork/CLAUDE.md`, `docs/DFA-METHODOLOGY.md`)

---
*Feature research for: AI-agent-native collaborative spec-design web app with DFA state machine visualization*
*Researched: 2026-04-15*
