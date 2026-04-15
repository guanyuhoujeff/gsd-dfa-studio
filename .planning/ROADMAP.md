# ROADMAP: gsd-dfa-studio

**Created:** 2026-04-15
**Granularity:** coarse (5 phases)
**Core Value:** 讓 DFA 規格的「補完性強制」不再靠使用者盯著 markdown 填矩陣,而是靠 UI 即時視覺化缺口 + 雙向同步對話。

## Phases

- [ ] **Phase 1: Foundations & Canonical Data Plane** — Auth, tenancy, encrypted token vault, agent-runtime skeleton, Postgres+RLS, `.planning/` byte-compatible serializer
- [ ] **Phase 2: Agent Loop & Read-only Canvas** — Subagent port, streaming chat, gsd-dfa workflow endpoints, read-only roadmap/DFA/behavior-tree viewers with live WebSocket updates
- [ ] **Phase 3: Session Pause/Resume & Cost Safety** — Persistent session IDs, interrupt/resume, supervisor rehydration, cost circuit breaker, log scrubbing
- [ ] **Phase 4: Interactive DFA Editor & Reverse Channel** — Editable State×Event matrix, React Flow drag/drop write-back, typed UI events injected as user-role messages to agent
- [ ] **Phase 5: Collaboration, Git Write-back & Hardening** — Workspace team sharing, GitHub App write-back, per-file version history, subagent dispatch tree, export polish

## Phase Details

### Phase 1: Foundations & Canonical Data Plane
**Goal**: 使用者可用 GitHub 登入、建立 workspace、建立專案,專案資料以 `.planning/` byte-compatible 格式存於 Postgres 且能匯出/下載;token 以信封加密儲存。
**Depends on**: Nothing (foundation)
**Requirements**: AUTH-01, AUTH-02, AUTH-03, TENANT-01, TENANT-02, TENANT-03, CRED-01, CRED-02, CRED-03, CRED-04, CRED-05, PROJ-01, PROJ-02, PROJ-03, PROJ-04, PROJ-05, STORE-01
**Success Criteria** (what must be TRUE):
  1. 使用者可用 GitHub OAuth 登入、session 跨重新整理保持、登出後 session 清除
  2. 使用者擁有個人 workspace,可邀請他人加入;非成員看不到該 workspace 的專案(RLS 強制)
  3. 使用者可貼入 Claude OAuth token 或 Anthropic API key,憑證以信封加密儲存且從不出現在 log / SSR / Sentry
  4. 使用者可建立、列出、刪除(軟刪除)專案,並將 `.planning/` 匯出為與 gsd-dfa CLI byte-identical 的 zip(golden-file CI 通過)
  5. 使用者可隨時撤銷或輪換 token
**Plans**: TBD
**UI hint**: yes

### Phase 2: Agent Loop & Read-only Canvas
**Goal**: 使用者可在專案內與 agent 對話,觸發 gsd-dfa 完整工作流程(new-project / research / dfa-model / dfa-verify / plan-phase / execute-phase);agent 寫檔即時反映到 roadmap / DFA / behavior-tree / verification 缺口視覺化。
**Depends on**: Phase 1
**Requirements**: CHAT-01, CHAT-02, CHAT-03, CHAT-04, CHAT-05, AGENT-01, AGENT-02, AGENT-03, FLOW-01, FLOW-02, FLOW-03, FLOW-04, FLOW-05, FLOW-06, VIEW-01, VIEW-02, VIEW-03, VIEW-04, VIEW-05
**Success Criteria** (what must be TRUE):
  1. 使用者可在專案內看到持久化聊天紀錄、agent streaming 回應逐字顯示、按「停止」能中斷目前回應
  2. 每個 session 有長效 agent worker 重用 prompt cache;使用者當前 session 的 tokens 與成本估算可見
  3. 使用者可從 UI 觸發 gsd-dfa 六大工作流(new-project、research-phase、dfa-model、dfa-verify、plan-phase、execute-phase),平行 subagent 派送在 UI 上以進度呈現
  4. 使用者可在 React Flow 以唯讀模式檢視任一 DFA、roadmap、behavior-tree(L0/L1/L2 切換),並以紅/黃/綠顏色看到 verification 缺口
  5. Agent 寫入 `.planning/` 檔案後,對應 UI 視圖在 2 秒內透過 WebSocket 更新
**Plans**: TBD
**UI hint**: yes
**Research hint**: needs `/gsd-research-phase` (SDK V2 subagent token economics、preview 穩定性)

### Phase 3: Session Pause/Resume & Cost Safety
**Goal**: 長時間任務可被暫停與恢復;agent-runtime 重啟後可重新接手;成本有上限並自動中斷;所有 log 不洩漏憑證。
**Depends on**: Phase 2
**Requirements**: SESS-01, SESS-02, SESS-03, SESS-04, SAFE-01, SAFE-02
**Success Criteria** (what must be TRUE):
  1. 使用者可暫停跑 research / execute-phase 的任務,幾分鐘後回到 UI 能恢復執行(非重跑),`sdk_session_id` 存於 DB
  2. Agent-runtime process 重啟後,supervisor 會從 DB 重新附掛進行中的任務,使用者無感
  3. 使用者可設定月度成本上限,達上限時 circuit breaker 自動停止新 agent 任務並通知
  4. 使用者可在 UI 驗證所有 server / Sentry / console log 均無 token、API key、OAuth 憑證明文
**Plans**: TBD
**Research hint**: needs `/gsd-research-phase` (SDK V2 Issue #120:`resumeSession()` 對進行中 tool call 的行為;per-session 成本遙測粒度)

### Phase 4: Interactive DFA Editor & Reverse Channel
**Goal**: 使用者在 State×Event 矩陣或 React Flow 上的編輯即時寫回 `{phase_num}-DFA-*.md`,並以 typed UI event 注入 agent,agent 下一輪回應能延續「使用者剛剛改了什麼」。
**Depends on**: Phase 3
**Requirements**: EDIT-01, EDIT-02, EDIT-03, EDIT-04, REV-01, REV-02, REV-03, REV-04, REV-05
**Success Criteria** (what must be TRUE):
  1. 使用者可在 State×Event 矩陣 UI 新增狀態、新增事件、填寫轉移;未填格子以醒目視覺標示;可為格子選「拒絕/忽略」並填理由寫入 `<ignored>` / `F-XX`
  2. 使用者可在 React Flow 拖拉狀態節點、拉新轉移,變更即時寫回 `{phase_num}-DFA-*.md` 且通過 byte-compat 序列化
  3. 使用者拖曳等連續操作經 debounce + 語意 coalescing 後才送出,UI event 為前後端共用的 TypeScript 型別
  4. 使用者在圖上改某格後,agent 下一輪回應能明確引用「使用者剛剛改了 X」,並透過 user-role message(非偽造 tool result)注入
**Plans**: TBD
**UI hint**: yes
**Research hint**: needs `/gsd-research-phase` (UI-event coalescing 閾值實證;reverse-channel 無競品先例,需 spike + feature flag + rollback 準則)

### Phase 5: Collaboration, Git Write-back & Hardening
**Goal**: 同 workspace 成員可共同檢視專案狀態;使用者可把專案 `.planning/` 寫回 GitHub repo;有 per-file 版本歷史、subagent 派送可觀測性。
**Depends on**: Phase 4
**Requirements**: COLLAB-01, COLLAB-02, GIT-01, GIT-02, GIT-03, OBS-01, OBS-02
**Success Criteria** (what must be TRUE):
  1. 同 workspace 的成員同時開啟專案時,看到彼此最新存檔狀態(檔案粒度,非即時光標);agent 運行時僅 session 擁有者可中斷,其他人唯讀
  2. 使用者可透過 GitHub App(per-repo 遞增授權,非 OAuth App `repo` scope)將專案連結到 repo,手動觸發 write-back,把 `.planning/` 內容 commit 並 push 到指定分支
  3. 使用者可在 UI 檢視任一檔案的版本歷史與 diff(per-file snapshot)
  4. 使用者可在 UI 看到當前 session 的 subagent 派送樹(哪個子代理在跑什麼)
**Plans**: TBD
**UI hint**: yes
**Research hint**: needs `/gsd-research-phase` (Yjs persistence at scale:y-postgres vs Hocuspocus vs Liveblocks;DB→Y.Doc applier 衝突解決規則設計 + chaos test)

## Progress

| Phase | Plans Complete | Status | Completed |
|-------|----------------|--------|-----------|
| 1. Foundations & Canonical Data Plane | 0/? | Not started | - |
| 2. Agent Loop & Read-only Canvas | 0/? | Not started | - |
| 3. Session Pause/Resume & Cost Safety | 0/? | Not started | - |
| 4. Interactive DFA Editor & Reverse Channel | 0/? | Not started | - |
| 5. Collaboration, Git Write-back & Hardening | 0/? | Not started | - |

## Coverage

- **v1 requirements total:** 58
- **Mapped to phases:** 58 (100%)
- **Orphans:** 0

## Differentiator Ordering (reaffirmed)

Per PROJECT.md 與 research SUMMARY.md 的核心價值命題,互動式 DFA 編輯器 + UI→agent 反向通道(Phase 4)必須在即時協作(Phase 5 COLLAB / v2 RT-*)之前落地。此排序已反映於上表。

## Must-Get-Right-In-Phase-1 (from research SUMMARY.md)

Phase 1 必須達到的五項不可回溯決策:

1. Long-lived agent worker per session(非 per-request `query()`);AbortController 從第一行寫入(在 Phase 1 埋框架,Phase 2 首次驗證)
2. OAuth + BYOK token 信封加密,僅在 agent-runtime IPC 邊界內解密;Sentry scrubbing;`Secret<string>` branded type ← CRED-03, CRED-04, SAFE-02 涵蓋
3. Postgres RLS 透過 Drizzle schema 設定,每 request `SET LOCAL app.workspace_id`;agent-runtime 使用 RLS-enforced role ← TENANT-03, STORE-01 涵蓋
4. GitHub **App**(非 OAuth App)搭配最小 scope(`read:user`, `user:email`);`repo` 安裝 per-repo 遞增 ← AUTH-01 + GIT-03(Phase 5 完成,但 Phase 1 已需決定 App 模式)
5. SDK V2 walled behind `apps/agent-runtime/src/sdk/` adapter;pause 時不呼叫 `close()`;BYOK 備援先於 OAuth 預設上線 ← AGENT-01 + CRED-02 涵蓋

---
*Last updated: 2026-04-15 at initialization*
