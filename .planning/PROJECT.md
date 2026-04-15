# gsd-dfa-studio

## What This Is

一個雲端 web app,把 gsd-dfa 的規格驅動開發流程變成**對話 + 互動式圖表雙向同步**的工作介面。小團隊用它一起規劃有狀態系統:左邊跟 AI agent 對話補齊需求,右邊直接拖拉編輯 DFA 狀態圖、行為樹、路線圖;UI 上的每次修改都會變成結構化 event 送回 agent,agent 下一輪回應基於「使用者剛剛改了什麼」繼續。

## Core Value

**讓 DFA 規格的「補完性強制」不再靠使用者盯著 markdown 填矩陣,而是靠 UI 即時視覺化缺口 + 雙向同步對話**——當使用者在 State×Event 矩陣點下一格,agent 馬上知道「你卡在這裡」並接著問對的問題。

## Requirements

### Validated

(None yet — ship to validate)

### Active

- [ ] GitHub OAuth 登入 + 專案團隊共享
- [ ] 雲端 DB 儲存專案(`.planning/` 檔案結構可匯出 markdown 或回寫 git)
- [ ] 左欄:對話介面,後端用 Claude Agent SDK 跑 gsd-dfa 的 agents(planner/executor/verifier 等)
- [ ] 右欄:即時渲染 `.planning/` 檔案——ROADMAP 視覺化、DFA 狀態圖(React Flow)、行為樹、verification 缺口
- [ ] 互動式 DFA 編輯器:State×Event 矩陣 + 節點拖拉,編輯結果寫回 `{phase_num}-DFA-*.md`
- [ ] UI → agent 反向通道:使用者在圖表上的編輯轉成結構化 event 注入 agent 對話
- [ ] AI 接法:Claude OAuth token(`claude setup-token`)為主,BYOK API key 為備
- [ ] 可暫停/恢復的 session 狀態:agent 進行中時使用者能中斷、改圖、繼續
- [ ] 與 gsd-dfa CLI 共存:`.planning/` 格式相容,使用者可在 CLI 與 UI 之間切換

### Out of Scope

- **多 AI provider(OpenAI/Gemini/Kimi/Qwen)支援** — 架構預留 provider-agnostic adapter,但 MVP 只實作 Claude adapter。v1.0+ 再擴充,避免早期失去 Claude 的 prompt cache、extended thinking、subagent orchestration 等獨家優勢
- **SaaS 多租戶計費系統** — 初期小團隊使用,不做 Stripe、訂閱、用量計費
- **取代 gsd-dfa CLI** — UI 是增強不是取代,CLI 照常能用
- **本機執行版本(Electron / self-hosted)** — 先雲端,本機部署視需求再加
- **非 DFA 流程(純 CRUD 任務管理)** — 本 UI 的差異化在 DFA 視覺化,普通 todo list 有太多競品

## Context

- 本專案源自與 gsd-dfa(`/home/barai/external_disk/barai/gsd-fork`)的深度使用經驗。gsd-dfa 本身是 CLI + Claude Code 對話介面,DFA 狀態表是 markdown 填寫,對使用者來說視覺化與編輯摩擦大
- gsd-dfa 已輸出結構化產物:`.planning/phases/XX/{num}-DFA-*.md`、`.planning/dfa/DFA-BTREE.md`、`ROADMAP.md`、`VERIFICATION.md`——這些是 UI 天然的資料來源
- gsd-dfa 的 agent 編排模型是「主 session 當 orchestrator,派專業 sub-agent 做研究/規劃/驗證」——雲端版本要保留這個架構,後端用 Claude Agent SDK 程式化控制 agent 對話流
- Anthropic 未公開第三方 OAuth flow,但 `claude setup-token` 可讓訂閱使用者產長效 token,使用者免 API key、免開發者付費

## Constraints

- **Tech stack**: TypeScript 全端(前端 Next.js/Vite + React Flow;後端 Node + Claude Agent SDK;DB 待定 Postgres)
- **AI 接口**: 只支援 Claude(claude-opus-4-6 / claude-sonnet-4-6 / claude-haiku-4-5),透過 OAuth token 或 BYOK API key
- **資料相容性**: `.planning/` 目錄結構必須與 gsd-dfa CLI 完全相容,雙向可用
- **Agent 協定**: 必須保留 gsd-dfa 的 subagent dispatching 模型(planner/executor/verifier/phase-researcher 等),不能壓縮成單 agent
- **Provider 預留**: Agent 編排層設計要 provider-agnostic,即使 MVP 只實作 Claude
- **安全**: 使用者的 OAuth token 與 API key 必須加密儲存,不得以明文落盤
- **可暫停性**: Agent 進行長任務(research、execute-phase)時,UI 必須能中斷、接收 UI event、恢復

## Key Decisions

| Decision | Rationale | Outcome |
|----------|-----------|---------|
| 雲端 web app(非 Electron 或本機) | 小團隊協作、專案共享最自然;使用者開瀏覽器即用 | — Pending |
| `.planning/` 檔案結構與 gsd-dfa 100% 相容 | UI 與 CLI 共存、使用者無鎖定、降低測試負擔 | — Pending |
| Claude OAuth token 為主、BYOK 為備 | 使用者用自己訂閱跑、你零模型成本;API key 流程當備援 | — Pending |
| 多 provider 延到 v1.0+ | MVP 專注驗證 UI×DFA 互動,不被抽象層拖慢 | — Pending |
| 後端用 Claude Agent SDK(非 Claude Code CLI) | 需要程式化注入 UI event、控制對話暫停/恢復 | — Pending |
| 前端圖表用 React Flow + Mermaid 並用 | React Flow 處理互動編輯,Mermaid 處理唯讀渲染 | — Pending |
| GitHub OAuth 為登入方式 | 未來與 git repo 整合順暢,開發者族群熟悉 | — Pending |
| Fork gsd-dfa(非純消費套件) | 需要修改 agent prompts 與 workflow 來支援 UI event 反向通道 | — Pending |

## Evolution

This document evolves at phase transitions and milestone boundaries.

**After each phase transition** (via `/gsd-transition`):
1. Requirements invalidated? → Move to Out of Scope with reason
2. Requirements validated? → Move to Validated with phase reference
3. New requirements emerged? → Add to Active
4. Decisions to log? → Add to Key Decisions
5. "What This Is" still accurate? → Update if drifted

**After each milestone** (via `/gsd-complete-milestone`):
1. Full review of all sections
2. Core Value check — still the right priority?
3. Audit Out of Scope — reasons still valid?
4. Update Context with current state

---
*Last updated: 2026-04-15 after initialization*
