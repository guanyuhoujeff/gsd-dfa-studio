# Pitfalls Research

**Domain:** AI-agent-native collaborative spec-design web app with DFA state machine visualization
**Researched:** 2026-04-15
**Confidence:** MEDIUM-HIGH (based on domain patterns from Cursor, Claude Code, v0, Replit Agent, Figma, Linear, and multi-user editor post-mortems; Claude Agent SDK specifics verified against Anthropic's published constraints)

---

## Critical Pitfalls

### Pitfall 1: Treating Claude Agent SDK like a stateless API

**What goes wrong:**
Developers wrap `query()` calls per HTTP request, discarding the SDK's internal session state between turns. Each "turn" re-sends the entire conversation, loses prompt-cache hits, re-reads every `.planning/` file, and burns 5-10x the tokens. Agent appears slow, expensive, and forgetful — "why does it keep re-reading files I already showed it?"

**Why it happens:**
The SDK's streaming `query()` API looks like fetch; devs model it after REST. They don't realize Claude Agent SDK maintains an in-process session with a file-tool cache, TODO state, and a sub-agent dispatch graph that only works if the process stays warm.

**How to avoid:**
- Run a long-lived agent worker process per session (not per request). Route HTTP/WebSocket messages to the right worker by `session_id`.
- Use a process-pool pattern (1 worker = 1 session) with idle eviction after N minutes.
- Persist session state (message history + tool results) to DB so workers can rehydrate on restart.
- Track prompt-cache breakpoints explicitly; system prompt + `.planning/` snapshot should be the cache prefix, user turns append.

**Warning signs:**
- Input token counts per turn are nearly equal to total conversation size (no caching).
- Agent "forgets" what phase it's on mid-conversation.
- Re-reading the same file 3+ times in one session.
- Cost per conversation >$5 for a 20-turn planning session.

**Phase to address:** Phase 1 (Agent runtime architecture) — must be right before any UI is built.

---

### Pitfall 2: Two-way sync with last-write-wins — agent clobbers user edits

**What goes wrong:**
User drags a state node while agent is mid-stream writing a new DFA table. Agent's final markdown write overwrites the user's drag. Or vice versa — user saves, agent streams an outdated version, and the UI "snaps back." Trust in the tool collapses the first time this happens in a demo.

**Why it happens:**
Markdown files are treated as the source of truth and both sides write to them naively. There's no vector clock, no operation log, no intent capture — just "whoever wrote last wins." The agent's writes are especially dangerous because they're multi-second streams based on a snapshot taken at stream start.

**How to avoid:**
- **Never have agent write the file directly during streaming.** Agent emits structured patch operations (e.g., `addTransition(from, event, to)`) that pass through the same reducer as user edits.
- Single operation log per document with monotonic sequence numbers; both user and agent operations get appended.
- Use a CRDT (Yjs/Automerge) for the DFA graph document — rich-enough data structure, proven conflict resolution. Markdown is a *view* computed from the CRDT, not the source of truth.
- If agent starts streaming based on snapshot v42 and user edits land at v43, rebase or reject the agent's patch and restart its turn.
- Show "agent is editing X" presence indicator — like Google Docs cursor.

**Warning signs:**
- QA finds "ghost edits" that appear and disappear.
- Users complain "I changed it and it changed back."
- Race-condition bug reports that are hard to reproduce.
- You catch yourself writing "lock the UI while agent streams" (don't — that breaks the core value prop).

**Phase to address:** Phase 2 (Document model / sync layer) — before building any editable canvas.

---

### Pitfall 3: OAuth token & BYOK API key stored as encrypted-at-rest-only

**What goes wrong:**
Tokens are AES-encrypted in Postgres with a KMS key, which feels secure. But the decrypted plaintext lives in Node process memory for the lifetime of the session, gets logged in stack traces, appears in Sentry error reports, leaks into Next.js server-component HTML via accidental prop passing, and ends up in a compromised log aggregator. Claude OAuth tokens are **long-lived** (months) and tied to the user's subscription — a single leak lets an attacker burn their Claude quota.

**Why it happens:**
Devs equate "encrypted in DB" with "secure." They don't consider runtime exposure: logging, error reporting, server-rendered HTML, LLM tool outputs echoing env vars, dev-tools network tabs with decrypted tokens in JSON responses.

**How to avoid:**
- Envelope encryption: per-user DEK wrapped by KMS; decrypt only at the moment of Anthropic API call, zero out buffer after.
- Never return decrypted tokens to the client — ever. The client gets a session cookie; server uses it to decrypt and call Anthropic.
- Scrub secrets from Sentry/logs via allowlist serializers. Add a `Secret<string>` branded type that throws on `toString()`/`JSON.stringify`.
- Separate "agent worker" process (has token access) from "web server" process (no token access) via IPC boundary.
- Store token hash (not token) for UI display ("ends in …abc123").
- Rotation: detect 401 from Anthropic → invalidate token, force user re-auth.
- Scope warning: `claude setup-token` is NOT an official third-party OAuth flow. Anthropic can revoke it. Have a BYOK fallback path ready.

**Warning signs:**
- `console.log(user)` anywhere prints a token.
- Token appears in Chrome Network tab JSON.
- Sentry breadcrumb contains "sk-ant-" or "cla-".
- Dev can see another user's token via admin panel.

**Phase to address:** Phase 1 (Auth + token storage) — cannot be retrofitted after launch.

---

### Pitfall 4: No cancellation / abandoned long-running agent tasks billed forever

**What goes wrong:**
User starts a `/gsd-research` sub-agent dispatch (can take 5-10 min, 50+ tool calls), closes the tab, opens a new tab, starts another one. Backend keeps both running. After a day of demos you've burned $200 of Anthropic credits on work nobody sees. Worse: agent enters a tool-use loop, hits max turns, and you billed 100k tokens for nothing.

**Why it happens:**
HTTP-level cancellation doesn't propagate to Claude Agent SDK. Closing a WebSocket doesn't automatically `AbortController.abort()` the in-flight `query()` iterator. Dev forgot to wire the abort signal. Anthropic bills you for every token the model generates, even if the client already left.

**How to avoid:**
- Explicit cancellation channel: WebSocket close → `AbortController.abort()` → SDK `query()` stops mid-stream. Test this with a mock slow agent.
- Per-session cost circuit breaker: if session exceeds $X tokens or N turns, auto-pause with user confirmation to continue.
- Heartbeat from client every 10s; if missing for 60s, pause agent and persist state (don't kill — let user resume).
- Anthropic `stop_reason: max_tokens` / `max_turns` → surface to UI as "agent hit limit, review and continue?" not silent retry.
- Expose per-session cumulative cost to user in the UI. Transparency kills surprise bills.
- Kill switch: admin can terminate any session's agent worker.

**Warning signs:**
- Anthropic dashboard shows activity after 2am when nobody's using the app.
- Active agent worker count > active user count.
- A user's session tops $10 and nobody noticed.

**Phase to address:** Phase 1 (Agent runtime) and Phase 3 (long-running tasks) jointly.

---

### Pitfall 5: UI events → agent as free-form text instead of structured events

**What goes wrong:**
When user drags a node, the backend inserts `"User moved state 'idle' to position (340, 120)"` into the conversation as a user message. Agent starts commenting on positions ("I see you moved idle to the right"). Token waste, weird UX. Or worse: structured events are stringified JSON, which the agent parses unreliably and sometimes hallucinates fields.

**Why it happens:**
Devs think of the agent conversation as the only channel. They don't realize Claude Agent SDK supports tool results and system-injected context distinct from user messages. Also, prompt design is an afterthought — "we'll just tell the model what happened."

**How to avoid:**
- Define a typed event vocabulary: `UserEditedTransition`, `UserSelectedGap`, `UserRejectedProposal`, etc.
- Events go into the session as **tool results** from a virtual `ui_event` tool, not as user messages. Agent's system prompt teaches it to interpret these.
- Debounce high-frequency events (drags, resizes) — only flush `UserPositionedNode` on drag-end, never during drag.
- Not every UI event needs to reach the agent. Position changes? No. State name changes? Yes. Filter aggressively.
- Include enough context in each event that agent doesn't need to re-read the whole file (e.g., include the before/after of the specific cell).

**Warning signs:**
- Agent replies discussing pixel coordinates or UI minutiae.
- Input tokens spike every time user drags.
- Agent contradicts the current file state because it's reasoning off a stale event stream.

**Phase to address:** Phase 2 (Sync protocol) / Phase 3 (Agent integration).

---

### Pitfall 6: Streaming chat + editable canvas get out of sync visually

**What goes wrong:**
Agent is streaming "I'll add a transition from `authenticated` to `error`..." — but the canvas on the right is already showing that transition (from an optimistic tool-call render) OR hasn't rendered it yet (lagging the text). User sees contradictions between left pane and right pane. Trust collapses.

**Why it happens:**
Two rendering pipelines (markdown text vs graph) with different update cadences. Tool-call side-effects (file writes) and text-stream chunks arrive interleaved; naive implementation renders them as they come.

**How to avoid:**
- Single event bus: chat deltas AND document patches both come through one ordered WebSocket stream with sequence numbers.
- Canvas updates are gated on the matching tool-call completion event, not on text hints.
- Optimistic updates are clearly marked ("pending" styling) until confirmed.
- When agent is streaming text that *describes* an edit it hasn't committed yet, don't preview — wait for the tool call.
- E2E test: "agent adds 3 transitions in one turn" — verify canvas and chat agree at every intermediate state.

**Warning signs:**
- Screen recording shows the graph flicker or edits appearing before the chat mentions them / disappearing after chat says they exist.
- Reports of "the diagram doesn't match what the AI said."

**Phase to address:** Phase 4 (Real-time UI integration).

---

### Pitfall 7: Agent-in-progress + user clicks = undefined behavior

**What goes wrong:**
Agent is halfway through a 4-tool-call sequence editing the DFA. User clicks a State×Event cell to add a transition manually. The user's action either (a) gets silently queued and applied after agent finishes (user sees nothing happen, clicks again, duplicate), (b) applies immediately and agent's next tool call clobbers it, or (c) throws an error because the app is in a "locked" state.

**Why it happens:**
Concurrency isn't designed — just happens. Devs put a "agent is thinking" spinner and hope users wait. They don't.

**How to avoid:**
- Explicit concurrency contract: user edits ALWAYS apply immediately (optimistic), become part of the op log, agent sees them as `ui_event` tool results on next iteration.
- If user edit invalidates agent's in-flight tool call (e.g., user deleted the state agent is adding a transition to), abort the current tool call and let agent re-plan.
- "Agent is working" is informational, never blocking.
- If you must block (very rare — only during atomic multi-step ops), show exactly what and why, with a cancel button.
- Test the chaotic case: agent + user editing same cell simultaneously. Define the correct outcome explicitly.

**Warning signs:**
- User clicks produce no visible feedback for >200ms.
- Dev team can't answer "what happens if user clicks during streaming?" the same way twice.
- Bug reports starting with "I think I clicked too fast..."

**Phase to address:** Phase 4 (Real-time UI integration) — ship the concurrency model before the UX polish.

---

### Pitfall 8: GitHub OAuth scope creep / permissions surprise

**What goes wrong:**
Initial OAuth asks for `repo` scope (full read/write private repos) because "we might need it for write-back later." Enterprise users see the consent screen and bail. Or: you ask for only `read:user` at login but need `repo` later, requiring re-auth dance that loses session state. Or: GitHub App vs OAuth App chosen wrong — OAuth App acts as the user (loses audit trail, hits user rate limit, can't be installed org-wide).

**Why it happens:**
OAuth scopes chosen once at login design time. GitHub App vs OAuth App distinction overlooked. Nobody reads GitHub's fine print on fine-grained PAT vs OAuth vs GitHub App.

**How to avoid:**
- **Use a GitHub App, not an OAuth App** — installable per-repo, fine-grained permissions, its own rate limit pool, org admins can approve.
- Minimum scopes at login: `read:user` + `user:email`. Request `repo` access only when user initiates a repo-linked action.
- Implement incremental authorization: "connect this repo" triggers a separate install flow.
- Store installation_id per repo-link, not a single user-level token.
- Document scope justification in the consent screen copy (users need to trust it).

**Warning signs:**
- Consent screen asks for more than users expect for the feature they're signing up for.
- You need a "please re-authenticate" flow that's hard to explain.
- Writing to user repos appears in commit history as the user (no app attribution).

**Phase to address:** Phase 1 (Auth) or Phase 5 (Git integration) depending on when repo write-back ships.

---

### Pitfall 9: Prompt cache leakage / poisoning across users

**What goes wrong:**
To save cost, devs share a common system prompt across all users → great cache hit rate. But then they append per-user data into the "cached" prefix and never realize user A's project context is now the cache prefix for user B's request. Either (a) confidential data leaks across tenants via cache hits (in theory Anthropic isolates, but your *local* cache keys may not), or (b) cache never hits because the prefix is actually user-specific.

**Why it happens:**
Prompt caching is optimized for by copy-paste from a single-user example. Per-user data sneaks into the cached portion (project name, file snapshots). Cache key design isn't thought through.

**How to avoid:**
- Cache prefix = system prompt + agent definition + DFA methodology reference. Static across users.
- User/project-specific content (file snapshots, message history) goes AFTER the cache breakpoint.
- Anthropic's cache is scoped to API-key — BYOK users have their own cache; OAuth users share your app's cache. Verify isolation assumption.
- Never embed user input verbatim in a system prompt (also: prompt injection).
- Log cache hit rates per user; anomaly = investigate.

**Warning signs:**
- Cache hit rate reported by Anthropic API is low despite "shared" prompt design.
- Agent references content from another user's project (catastrophic — stop ship).
- Your cache key design hashes things that change per turn.

**Phase to address:** Phase 1 (Agent runtime) and continuously monitored.

---

### Pitfall 10: CRDT for the wrong document, markdown for the wrong document

**What goes wrong:**
Team picks Yjs for everything, including the agent's chat log, and discovers merging chat turns is nonsensical. Or team picks LWW/markdown for the DFA graph and gets constant conflicts. Or they build a generic "every file is a CRDT" layer that works for nothing well.

**Why it happens:**
CRDT-vs-OT-vs-LWW is treated as a one-size-fits-all architectural choice.

**How to avoid:**
- **DFA graph / State×Event matrix / behavior tree:** CRDT (Yjs). Structured, multi-user editable, conflicts common.
- **Chat / agent session:** Append-only log, single writer per session, no CRDT needed.
- **ROADMAP.md / PROJECT.md / prose sections:** Either single-editor-at-a-time with presence locks, OR Yjs on AST not on text. Character-level CRDT on prose is fine but overkill for phases where only agent edits them.
- **Verification reports:** Agent-generated, read-only on client. Not a sync problem.
- Match sync strategy to edit pattern, not to consistency theater.

**Warning signs:**
- You're deserializing Yjs docs just to compute a markdown diff to send to Claude.
- Chat messages appear out of order after reconnect.
- "Merged" prose has duplicated sentences.

**Phase to address:** Phase 2 (Document model).

---

## Technical Debt Patterns

| Shortcut | Immediate Benefit | Long-term Cost | When Acceptable |
|----------|-------------------|----------------|-----------------|
| Polling instead of WebSocket for agent updates | Simpler infra, no sticky sessions | Latency, cost, doesn't support mid-stream UI events | Prototyping Phase 0 only; replace before user testing |
| Storing markdown as source of truth (not CRDT-of-graph) | Instant `.planning/` compat, no sync lib | Collaborative editing breaks, conflict hell | Single-user MVP only; **never** once multi-user ships |
| Single shared Claude API key for all users instead of per-user OAuth | Skip auth complexity | You pay Anthropic bill for users, rate-limit collisions, no tenant isolation | Internal dev/demo only; **never** in production |
| One Node process handles all sessions | Easy deploy | Process crash = all users logged out mid-agent; can't scale horizontally | Never beyond 10 concurrent users |
| Skipping cancellation plumbing ("users will wait") | Ships Phase 1 faster | Billing surprises, UX feels broken, hard to retrofit | Never — wire `AbortController` from day one |
| Inline token decryption in web request handlers | 10 fewer lines | Massive secret-leak surface | Never |
| Re-reading `.planning/` files fresh every turn | Agent always sees latest | 5-10x token cost, cache miss | Until you verify stale-read bugs exist (they won't if op log is correct) |
| "We'll add provider abstraction later" | MVP ships faster | Hard-coded Claude calls everywhere, huge refactor | Acceptable and recommended — PROJECT.md explicitly defers this |
| Trusting `claude setup-token` as stable | Free for users, no API key prompt | Anthropic could revoke the unofficial flow; users locked out | MVP acceptable WITH a documented BYOK fallback |

---

## Integration Gotchas

| Integration | Common Mistake | Correct Approach |
|-------------|----------------|------------------|
| Claude Agent SDK | Calling `query()` per HTTP request | Long-lived worker per session, AbortController wired from start |
| Claude Agent SDK | Assuming `.planning/` filesystem is accessible | SDK runs in your server — you must provision a per-session scratch dir (or virtual FS) and mount the project there |
| Claude Agent SDK | Using default tools without allowlist | Restrict to Read/Write/Edit within `.planning/`; explicitly deny Bash in multi-tenant context |
| Anthropic prompt cache | Caching user-specific content | Cache static prefix only; user content after breakpoint |
| Anthropic rate limits | Aggregating all users under one API key | Per-user OAuth tokens get per-user limits; BYOK keys get the user's own limits; share-key is a rate-limit trap |
| GitHub OAuth | Using OAuth App with `repo` scope at signup | Use GitHub App + incremental install per repo |
| GitHub API | Polling for repo changes | Use webhooks for push events; poll only as fallback |
| React Flow | Using uncontrolled state for nodes/edges | Controlled mode + external store (Zustand/Yjs) required for sync |
| Next.js | Running agent workers in serverless functions | Workers need long-lived processes; use a dedicated Node server (Fly.io, Railway, bare EC2), not Vercel functions |
| Yjs | Persisting via `Y.encodeStateAsUpdate` naively | Use Yjs server (y-websocket / Hocuspocus) with incremental persistence; naive snapshot-per-update explodes at scale |
| Postgres (sessions) | Using JSON column for agent message history | Use proper normalized table with (session_id, seq, role, content_chunks); indexes matter when history > 100 turns |
| WebSocket | Stateless load balancer | Sticky sessions required, OR pub/sub fan-out (Redis) to route to correct worker process |
| Claude OAuth (`setup-token`) | Treating it as standard OAuth2 | It's not a third-party OAuth flow — read [UPSTREAM-SYNC.md](../../UPSTREAM-SYNC.md)-style caveats; document user-facing risk |

---

## Performance Traps

| Trap | Symptoms | Prevention | When It Breaks |
|------|----------|------------|----------------|
| Re-serializing entire `.planning/` tree per agent turn | Input tokens grow linearly with project size | Only send diffs + small relevant slice; let agent Read on demand | Projects with >20 phase files |
| React Flow rendering all nodes/edges on every update | UI janks when DFA has >50 states | Use React Flow's built-in virtualization + React.memo nodes + selector-based zustand subscriptions | DFAs with >50 states or >200 transitions |
| Yjs awareness broadcasting every cursor move to every client | Bandwidth spike at 5+ concurrent editors | Throttle awareness to 50ms; only broadcast viewport-visible cursors | 5+ simultaneous users on one doc |
| Unbounded agent message history in memory | Worker RSS grows until OOM | Paginate + offload old turns to cold storage; truncate context window deliberately | Sessions >50 turns or >30min |
| Synchronous markdown regeneration from CRDT on every keystroke | Editing feels laggy | Debounce markdown view computation; never block input on it | Docs >500 lines or slow devices |
| Streaming every token to every client collaborator | Bandwidth + render cost | Only stream tokens to the user who triggered the agent; others see "Alice asked: …" + final result | 3+ collaborators watching one agent response |
| Polling Anthropic usage endpoint per render | Rate limit on usage API | Cache usage, update on agent turn completion only | Any production scale |
| Single Redis for pub/sub + queue + cache | Hot-key contention, cascading failures | Separate Redis instances per concern | Beyond 100 concurrent sessions |

---

## Security Mistakes

| Mistake | Risk | Prevention |
|---------|------|------------|
| Prompt injection via user-uploaded markdown / repo content | Agent executes malicious tool calls (e.g., write to arbitrary paths, leak other files) | Sandboxed filesystem per session; tool-call allowlist; content from untrusted sources wrapped in clearly-marked delimiters; never let model-generated paths escape `.planning/` |
| Agent tool calls with unbounded shell access | RCE in your server | Disable Bash tool entirely in cloud context; allowlist Read/Write/Edit with path restrictions |
| Storing Claude OAuth token + GitHub token in same encrypted blob | One key compromise = both stolen | Separate encryption keys per credential type; separate KMS grants |
| Rendering agent-generated markdown without sanitization | XSS via agent-inserted `<script>` or `javascript:` links | Use a safe markdown renderer (react-markdown + rehype-sanitize); forbid raw HTML |
| Showing "agent is running" but not showing cumulative cost | User surprised by bill; motivates fraud claims | Real-time cost meter visible in UI |
| WebSocket auth via URL query param token | Token in proxy logs, referer headers | Use cookies or subprotocol header for auth |
| Trusting `user_id` from client in WebSocket messages | Cross-user action forgery | Bind session to connection at handshake; ignore client-claimed IDs thereafter |
| Letting agent write `.env`, `.git/`, or outside project dir | Exfil / RCE | Path allowlist enforcement at tool wrapper layer, not at prompt layer |
| OAuth state param not verified | CSRF at login | Cryptographically random state, single-use, bound to session |
| Debug logs include agent conversation | PII / IP leakage in logs | Structured logging with content redaction; never log tool inputs/outputs at INFO level |
| No rate limiting on agent-trigger endpoints | One user can drain your Anthropic budget | Per-user + per-IP token-bucket rate limits; daily cost cap |

---

## UX Pitfalls

| Pitfall | User Impact | Better Approach |
|---------|-------------|-----------------|
| "Agent is thinking" spinner with no substance | Users stare at nothing, tab out, forget | Stream intermediate tool-call names ("Reading DFA table...", "Checking gaps..."); show progress per planned step |
| Chat UI takes full focus while canvas updates silently | Users miss important changes on the right | Animate / highlight canvas changes when they come from agent; flash-notify |
| Clicking a DFA gap cell submits it as a question too eagerly | Accidental clicks send wasted prompts | Click = select + show context panel; explicit "ask agent" button |
| No way to "undo" agent actions | One bad agent move = project ruined | Every agent-generated patch is reversible from op log; "revert last agent turn" button |
| Chat history intermixed with system events | Users can't find the conversation | Separate tracks: "conversation" vs "activity log" |
| Users can't see which file the agent edited | Mystery changes = distrust | Inline activity feed linking to the affected artifact |
| Cold-starting a session with "how can I help?" | Ignores DFA-first value prop | Open with the DFA canvas + gaps highlighted; chat is secondary |
| Requiring login before showing the product | Signup friction | Demo mode with a sample DFA, no agent calls |
| Treating DFA editing as a "diagram tool" (like draw.io) | Users expect free-form boxes/arrows; state-machine semantics get ignored | Lean into the constraints: structured State×Event matrix first, graph view as projection |
| Agent writes long prose when user wanted a change | Wall of text when one edit was expected | System prompt: "default to tool calls, keep prose under 2 sentences when action is clear" |
| No differentiation between "agent proposed" and "agent committed" | Users can't tell preview from reality | Pending changes visualized differently (dashed edges, translucent fills) until accepted |

---

## "Looks Done But Isn't" Checklist

- [ ] **Streaming chat:** Often missing mid-stream cancellation — verify closing tab stops Anthropic billing within 5s
- [ ] **DFA editor:** Often missing multi-user cursor presence — verify 2 users editing see each other
- [ ] **Two-way sync:** Often missing conflict visualization — verify what happens when user and agent edit same cell simultaneously
- [ ] **OAuth login:** Often missing token revocation flow — verify "log out everywhere" actually invalidates the stored token
- [ ] **BYOK:** Often missing key-validity check on paste — verify invalid keys caught before first agent call
- [ ] **Session resume:** Often missing mid-turn resume — verify reload during agent streaming picks up where it left off
- [ ] **Agent tool allowlist:** Often missing path sandbox tests — verify agent cannot read `/etc/passwd` or write to `/tmp`
- [ ] **Prompt cache:** Often missing hit-rate telemetry — verify cache metrics are exposed before claiming "cached prompts"
- [ ] **Cost meter:** Often missing per-session breakdown — verify users can see what each turn cost
- [ ] **`.planning/` export:** Often missing round-trip test — verify exported files work in gsd-dfa CLI without modification
- [ ] **`.planning/` import:** Often missing malformed-file handling — verify corrupt DFA files don't crash the renderer
- [ ] **GitHub integration:** Often missing write-back conflict detection — verify pushing while repo has new commits doesn't force-push
- [ ] **Error boundaries:** Often missing agent-crash recovery — verify SDK error doesn't kill the whole session
- [ ] **Rate limit handling:** Often missing 429 backoff — verify Anthropic rate limit shows user-friendly message with retry
- [ ] **Session deletion:** Often missing full cleanup — verify deleting a session removes DB rows, worker process, Yjs docs, and logs
- [ ] **DFA rendering:** Often missing empty-state — verify zero-state DFA renders something useful, not blank canvas
- [ ] **Multi-tab same user:** Often untested — verify two tabs of same user don't duplicate agent workers

---

## Recovery Strategies

| Pitfall | Recovery Cost | Recovery Steps |
|---------|---------------|----------------|
| LWW clobbered user edits | HIGH — trust lost | Announce limitation; add "recent edits" audit log; migrate to CRDT model; offer restore-from-history |
| Token leaked via logs | HIGH — legal/security | Force all users to re-auth; rotate all tokens; notify affected; post-mortem publicly |
| Prompt cache cross-contamination | CRITICAL — stop ship | Disable cache immediately; audit logs for cross-tenant content; notify users; redesign cache keys |
| Abandoned sessions billing | MEDIUM | Add circuit breaker + cost cap retroactively; eat the month's bill; refund BYOK users if your bug |
| Agent + user sync conflicts in production | MEDIUM | Ship manual refresh button as stopgap; collect conflict telemetry; redesign op log |
| GitHub `repo` scope pushback | LOW-MEDIUM | Migrate to GitHub App; existing users re-install; OAuth App deprecated gracefully |
| OAuth token flow broken by Anthropic | HIGH | BYOK fallback path must already exist; switch default to API key; email users |
| React Flow perf collapse at scale | LOW-MEDIUM | Virtualization + memoization retrofit; staged rollout to large DFA users |
| Worker process OOM killing sessions | MEDIUM | Per-worker memory limits; session offload to cold storage; resume mechanism |
| `.planning/` format drift vs CLI | MEDIUM | Automated round-trip test in CI; schema version field; migration tool |

---

## Pitfall-to-Phase Mapping

Assumes roadmap phases roughly: P1 Auth+Agent Runtime, P2 Document/Sync Model, P3 Agent Integration, P4 Interactive UI, P5 Collaboration, P6 Git Integration.

| Pitfall | Prevention Phase | Verification |
|---------|------------------|--------------|
| Claude Agent SDK treated as stateless | P1 | Prompt cache hit rate >70% by turn 3; worker-per-session architecture doc reviewed |
| Last-write-wins clobbering | P2 | Chaos test: agent + user edit same cell 100x, no data loss |
| Token leakage | P1 | Security review; grep logs for token patterns; Sentry redaction verified |
| Abandoned task billing | P1 + P3 | Kill-tab test shows Anthropic call aborted <5s; cost cap triggers at threshold |
| UI events as free-form text | P2 + P3 | Event schema documented; agent input tokens independent of drag frequency |
| Chat/canvas desync | P4 | E2E test: agent multi-edit turn, snapshot chat and canvas at each tick, must agree |
| Concurrency during agent work | P4 | Defined behavior table for every user action × agent state combo; tested |
| GitHub OAuth scope surprise | P1 (if login) / P6 (if repo) | Consent screen reviewed by PM; GitHub App installed per-repo |
| Prompt cache leakage | P1 | Multi-tenant cache audit; synthetic canary project test |
| CRDT for wrong document | P2 | Explicit decision matrix per document type in design doc |
| Prompt injection via user content | P3 | Red-team test with malicious markdown; sandbox enforced |
| Agent unbounded shell | P1 | Bash tool disabled in agent config; path allowlist tested |
| React Flow perf | P4 | Perf budget: DFA with 100 nodes + 300 edges @ 60fps |
| Yjs bandwidth explosion | P5 | Awareness throttling verified; load test with 10 concurrent editors |
| Users can't undo agent | P4 | Op log reversible; UI shows "undo last agent turn" button |
| `.planning/` format drift | P2 | CI test: every UI-saved file passes gsd-dfa CLI parser unchanged |
| Session resume mid-stream | P3 | Reload during streaming resumes without user intervention |
| Cost transparency | P3 + P4 | Cost meter visible in UI; users report no "bill surprise" in UAT |

---

## Sources

- Claude Agent SDK documentation and Anthropic's published constraints on streaming, caching, and rate limits (verified pattern, MEDIUM-HIGH confidence)
- CRDT post-mortems: Figma's multiplayer engineering blog; Yjs vs Automerge comparisons; Notion's conflict resolution history
- AI coding tool observed failures: Cursor / v0 / Replit Agent user reports on sync conflicts and streaming UX
- OAuth security patterns: GitHub App vs OAuth App official docs; OWASP OAuth cheat sheet
- gsd-dfa CLI behavior as reference for `.planning/` compatibility constraint (from `/home/barai/external_disk/barai/gsd-fork` CLAUDE.md)
- gsd-dfa-studio PROJECT.md (Active Requirements, Constraints, Out of Scope)
- Prompt injection / agent sandbox research: Simon Willison's LLM security essays; Anthropic's tool-use safety guidance
- Real-time collaboration scaling: Linear, Hocuspocus, Liveblocks engineering blogs
- Confidence note: Pitfalls 1, 2, 3, 4, 7 are HIGH confidence (directly observed in production AI tools). Pitfalls 9, 10 are MEDIUM (inferred from SDK design). Performance thresholds are estimates requiring validation.

---
*Pitfalls research for: AI-agent-native collaborative spec-design web app with DFA state machine visualization*
*Researched: 2026-04-15*
