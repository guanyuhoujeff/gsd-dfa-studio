# Requirements: gsd-dfa-studio

**Defined:** 2026-04-15
**Core Value:** 讓 DFA 規格的「補完性強制」不再靠使用者盯著 markdown 填矩陣,而是靠 UI 即時視覺化缺口 + 雙向同步對話。

## v1 Requirements

v1 MVP 的目標是**證明 UI × DFA 互動價值**。小團隊能登入、建立專案、跟 agent 對話完成一次完整的規劃循環(research → DFA model → plan → execute → verify),並在 UI 上互動編輯 DFA 狀態表。

### Authentication & Tenancy

- [ ] **AUTH-01**: 使用者可用 GitHub OAuth 登入
- [ ] **AUTH-02**: 使用者 session 能跨瀏覽器重新整理保持登入
- [ ] **AUTH-03**: 使用者可登出,登出後清除所有本機 session 資料
- [ ] **TENANT-01**: 每個使用者自動擁有個人 workspace
- [ ] **TENANT-02**: 使用者可邀請他人加入 workspace(team sharing),被邀請者收到 email / 通知
- [ ] **TENANT-03**: Workspace 下的專案僅限該 workspace 成員可見,透過 Postgres RLS 強制隔離

### Credentials & AI Access

- [ ] **CRED-01**: 使用者可在設定頁貼入 Claude OAuth token(透過本機 `claude setup-token` 產出)
- [ ] **CRED-02**: 使用者可替代方案輸入 Anthropic API key(BYOK)
- [ ] **CRED-03**: Token 與 API key 採信封加密儲存,不以明文落盤或寫入 log
- [ ] **CRED-04**: Token 解密僅在 agent-runtime process 內發生,不經 SSR、不寫 Sentry
- [ ] **CRED-05**: 使用者可隨時撤銷或輪換 token

### Project & Storage

- [ ] **PROJ-01**: 使用者可建立新專案,指定專案名稱與描述
- [ ] **PROJ-02**: 使用者可列出 workspace 內所有專案並選取進入
- [ ] **PROJ-03**: 每個專案擁有獨立的 `.planning/` 虛擬檔案結構,存於 Postgres,與 gsd-dfa CLI 格式 byte-compatible
- [ ] **PROJ-04**: 使用者可將專案 `.planning/` 目錄匯出為 zip(markdown 檔案),下載到本機
- [ ] **PROJ-05**: 使用者可刪除專案(軟刪除 + 30 天復原窗)
- [ ] **STORE-01**: Markdown 序列化具備 byte-level determinism,golden-file CI gate 保證與 CLI 來回不失真

### Chat & Agent Runtime

- [ ] **CHAT-01**: 使用者可在專案內看到持久化的對話紀錄(跨 session 保留)
- [ ] **CHAT-02**: Agent 回應以 streaming 方式逐字顯示
- [ ] **CHAT-03**: 使用者可按「停止」按鈕中斷 agent 當前回應,AbortController 正確傳播到 SDK `query()`
- [ ] **CHAT-04**: 每個專案 session 對應一個長效 agent worker,重用 prompt cache(非 per-request `query()`)
- [ ] **CHAT-05**: 使用者關閉分頁時,agent 會自動收到中斷訊號(不會繼續燒 token)
- [ ] **AGENT-01**: 後端使用 Claude Agent SDK V2,包在 `apps/agent-runtime/src/sdk/` adapter 後
- [ ] **AGENT-02**: gsd-dfa 的 subagent 編排模型(planner、phase-researcher、executor、verifier、plan-checker)完整移植到 SDK subagent config,保留平行派送能力
- [ ] **AGENT-03**: 使用者每個 session 的成本在 UI 上可見(輸入/輸出 tokens、累計費用估算)

### gsd-dfa Workflow Integration

- [ ] **FLOW-01**: 使用者可在 UI 上觸發 `/gsd-new-project` 等效流程(問答式建立 PROJECT.md)
- [ ] **FLOW-02**: 使用者可觸發 `/gsd-research-phase` 等效流程,前端顯示 4 個平行研究 agent 的進度
- [ ] **FLOW-03**: 使用者可觸發 `/gsd-dfa-model` 為指定子系統產生 DFA 狀態表
- [ ] **FLOW-04**: 使用者可觸發 `/gsd-dfa-verify` 檢查 DFA 完整性,結果呈現為 UI 上的缺口清單(非純 markdown)
- [ ] **FLOW-05**: 使用者可觸發 `/gsd-plan-phase`,plan-checker 的修訂迴圈在 UI 上可見
- [ ] **FLOW-06**: 使用者可觸發 `/gsd-execute-phase`,多個 executor 的平行 wave 在 UI 上以進度條呈現

### Session Lifecycle

- [ ] **SESS-01**: 長時間跑的 agent 任務(research、execute-phase)會將 `sdk_session_id` 持久化到 DB
- [ ] **SESS-02**: 使用者可暫停任務(`interrupt()`),之後從暫停點恢復(`resumeSession`),期間不可 `close()`
- [ ] **SESS-03**: Agent-runtime process 重啟後,supervisor 能依 DB session 狀態重新附掛進行中的任務
- [ ] **SESS-04**: 成本超過使用者設定上限時觸發 circuit breaker,自動中斷並告知

### Canvas: Roadmap & Read-only DFA View

- [ ] **VIEW-01**: 使用者可看到專案 roadmap 視覺化(以 Mermaid 或 React Flow 呈現所有階段、依賴、目前進度)
- [ ] **VIEW-02**: 使用者可開啟任一 DFA 狀態表,以 React Flow 渲染狀態節點與轉移箭頭(唯讀模式)
- [ ] **VIEW-03**: 使用者可看到行為樹(DFA-BTREE)以階層圖呈現,支援 L0/L1/L2 層級切換
- [ ] **VIEW-04**: 使用者可看到 verification 缺口以顏色標註(紅=未覆蓋轉移、黃=死狀態、綠=已驗證)
- [ ] **VIEW-05**: Agent 寫入檔案時,UI 即時(< 2s)透過 WebSocket 更新對應視圖

### Interactive DFA Editor (differentiator)

- [ ] **EDIT-01**: 使用者可在 DFA 狀態表以表格 UI 編輯 State × Event 矩陣:新增狀態、新增事件、填寫轉移
- [ ] **EDIT-02**: 使用者可在 React Flow 上拖拉狀態節點、拉新轉移,編輯結果即時寫回 `{phase_num}-DFA-*.md`
- [ ] **EDIT-03**: 未填寫的 State × Event 格子以醒目視覺標示(缺口提示)
- [ ] **EDIT-04**: 使用者可為任一格選擇「拒絕/忽略」並填寫理由,寫入 DFA 檔案的 `<ignored>` 或 `F-XX` 區段

### UI → Agent Reverse Channel (differentiator)

- [ ] **REV-01**: 使用者在 DFA 編輯器的操作轉成 typed UI event(新增狀態、拉轉移、選格子等),透過 WebSocket 送到 agent-runtime
- [ ] **REV-02**: Agent-runtime 將 UI event 以 user-role message 注入 SDK streaming-input generator(**非**偽造 tool result)
- [ ] **REV-03**: UI event 採 debounce 與語意 coalescing(例:拖曳 500ms 後才送一次終態),避免 token 爆炸
- [ ] **REV-04**: Agent 下一輪回應能引用「使用者剛剛改了 X」並延續對話
- [ ] **REV-05**: UI event 協定為 TypeScript 型別,前後端共用 shared types package

### Collaboration (scoped)

- [ ] **COLLAB-01**: 同一 workspace 的成員可同時開啟同一專案,看到彼此的最新存檔狀態(非即時光標)
- [ ] **COLLAB-02**: 當 agent 正在跑時,僅 session 擁有者可中斷,其他成員唯讀觀看

### Git Integration (minimum)

- [ ] **GIT-01**: 使用者可將專案連結到 GitHub repo(透過 GitHub App 安裝,非 OAuth App `repo` scope)
- [ ] **GIT-02**: 使用者可手動觸發「write back」將當前 `.planning/` 內容 commit 並 push 到指定分支
- [ ] **GIT-03**: GitHub App 安裝權限為 per-repo 遞增,非一次授權全部 repo

### Observability & Safety

- [ ] **OBS-01**: 使用者可檢視任一檔案的版本歷史與 diff(per-file snapshot)
- [ ] **OBS-02**: 使用者可看到當前 session 的 subagent 派送樹(哪個子代理在跑什麼)
- [ ] **SAFE-01**: 使用者可設定月度成本上限,達上限時自動停止新 agent 任務
- [ ] **SAFE-02**: 所有 log 自動濾除 token、API key、OAuth 憑證(Sentry / console / server logs)

## v2 Requirements

延後到 v1.0 後釋出。

### Real-time Collaboration

- **RT-01**: Yjs 協作編輯(多使用者同時拖拉同一 DFA)
- **RT-02**: Awareness indicator(其他成員的游標、選取狀態)
- **RT-03**: CRDT-backed canvas with conflict resolution rules

### Multi-Provider

- **PROV-01**: OpenAI adapter(GPT-4/5 via Assistants API)
- **PROV-02**: Gemini adapter
- **PROV-03**: Kimi / Qwen adapter(OpenAI-compatible endpoint)
- **PROV-04**: 本地模型 adapter(Ollama)
- **PROV-05**: Per-agent model routing(planner 用 Opus、executor 用 Sonnet)

### Advanced Workflow

- **ADV-01**: 專案範本(template)— 從既有專案一鍵建立新專案
- **ADV-02**: 自定義 subagent(使用者可新增自己的 agent prompt)
- **ADV-03**: Session 時間旅行(回到任一歷史 session 狀態)
- **ADV-04**: CI/CD 整合(專案每次 commit 自動跑 verification)

### Enterprise

- **ENT-01**: SSO(SAML、OIDC)
- **ENT-02**: 審計 log 與合規匯出
- **ENT-03**: 使用量計費與訂閱管理

## Out of Scope

| Feature | Reason |
|---------|--------|
| 本機 Electron / self-hosted 版本 | 雲端優先,本機部署視需求再評估(PROJECT.md) |
| 非 DFA 的普通 todo/CRUD 規劃 | 差異化在 DFA 視覺化,普通任務管理競品太多 |
| 取代 gsd-dfa CLI | UI 是增強,CLI 必須持續能用(PROJECT.md) |
| 多 AI provider(MVP) | 架構預留但 MVP 只做 Claude adapter,避免抽象層拖慢 |
| Rich-text WYSIWYG markdown 編輯 | markdown 原文編輯即可,WYSIWYG 是 scope trap |
| 即時協作光標(MVP) | v2 再做,MVP 同步到檔案存檔粒度即可 |
| SaaS 多租戶計費 | 小團隊使用,不做 Stripe/訂閱 |
| 影片 / 圖片原生嵌入 | 不在核心價值路徑 |
| 公開 gallery / 專案展示 | 防止 scope creep,等有用戶需求再說 |
| 完整 session 時間旅行 | v2,MVP 先做 per-file 版本歷史即可 |

## Traceability

Which phases cover which requirements. Populated during roadmap creation.

| Requirement | Phase | Status |
|-------------|-------|--------|
| AUTH-01 | Phase 1 | Pending |
| AUTH-02 | Phase 1 | Pending |
| AUTH-03 | Phase 1 | Pending |
| TENANT-01 | Phase 1 | Pending |
| TENANT-02 | Phase 1 | Pending |
| TENANT-03 | Phase 1 | Pending |
| CRED-01 | Phase 1 | Pending |
| CRED-02 | Phase 1 | Pending |
| CRED-03 | Phase 1 | Pending |
| CRED-04 | Phase 1 | Pending |
| CRED-05 | Phase 1 | Pending |
| PROJ-01 | Phase 1 | Pending |
| PROJ-02 | Phase 1 | Pending |
| PROJ-03 | Phase 1 | Pending |
| PROJ-04 | Phase 1 | Pending |
| PROJ-05 | Phase 1 | Pending |
| STORE-01 | Phase 1 | Pending |
| CHAT-01 | Phase 2 | Pending |
| CHAT-02 | Phase 2 | Pending |
| CHAT-03 | Phase 2 | Pending |
| CHAT-04 | Phase 2 | Pending |
| CHAT-05 | Phase 2 | Pending |
| AGENT-01 | Phase 2 | Pending |
| AGENT-02 | Phase 2 | Pending |
| AGENT-03 | Phase 2 | Pending |
| FLOW-01 | Phase 2 | Pending |
| FLOW-02 | Phase 2 | Pending |
| FLOW-03 | Phase 2 | Pending |
| FLOW-04 | Phase 2 | Pending |
| FLOW-05 | Phase 2 | Pending |
| FLOW-06 | Phase 2 | Pending |
| VIEW-01 | Phase 2 | Pending |
| VIEW-02 | Phase 2 | Pending |
| VIEW-03 | Phase 2 | Pending |
| VIEW-04 | Phase 2 | Pending |
| VIEW-05 | Phase 2 | Pending |
| SESS-01 | Phase 3 | Pending |
| SESS-02 | Phase 3 | Pending |
| SESS-03 | Phase 3 | Pending |
| SESS-04 | Phase 3 | Pending |
| SAFE-01 | Phase 3 | Pending |
| SAFE-02 | Phase 3 | Pending |
| EDIT-01 | Phase 4 | Pending |
| EDIT-02 | Phase 4 | Pending |
| EDIT-03 | Phase 4 | Pending |
| EDIT-04 | Phase 4 | Pending |
| REV-01 | Phase 4 | Pending |
| REV-02 | Phase 4 | Pending |
| REV-03 | Phase 4 | Pending |
| REV-04 | Phase 4 | Pending |
| REV-05 | Phase 4 | Pending |
| COLLAB-01 | Phase 5 | Pending |
| COLLAB-02 | Phase 5 | Pending |
| GIT-01 | Phase 5 | Pending |
| GIT-02 | Phase 5 | Pending |
| GIT-03 | Phase 5 | Pending |
| OBS-01 | Phase 5 | Pending |
| OBS-02 | Phase 5 | Pending |

**Coverage:**
- v1 requirements: 58 total
- Mapped to phases: 58 (100%) ✓
- Unmapped: 0

> Note: Initial requirement summary listed "55 total" — the actual enumeration yields 58 IDs. Count corrected here during roadmap creation.

---
*Requirements defined: 2026-04-15*
*Last updated: 2026-04-15 during roadmap creation*
