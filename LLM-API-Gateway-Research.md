# LLM API 閘道開源專案研究報告

> 研究日期：2026-03-21
> 研究對象：new-api、done-hub、sub2api、metapi
> 研究方法：Grok web search + DeepWiki 原始碼分析，多源交叉驗證
> 信賴度：高

---

## 一、堆疊層級總覽

這四個專案分別在 LLM API 管理堆疊的不同層級運作：

```
┌─────────────────────────────────────────────────┐
│  下游客戶端（Cursor、Claude Code、Open WebUI）      │
├─────────────────────────────────────────────────┤
│  Layer 3: 元聚合層 — metapi                       │  ← 聚合多個閘道，統一入口
│  （聚合 new-api / done-hub / sub2api 等）           │
├─────────────────────────────────────────────────┤
│  Layer 2: API 閘道層 — new-api / done-hub         │  ← 聚合供應商，統一 API 格式
│  （聚合 OpenAI / Claude / Gemini 等供應商）          │
├─────────────────────────────────────────────────┤
│  Layer 2b: 訂閱轉 API — sub2api                  │  ← 把網頁訂閱轉成 API
│  （Claude Pro / OpenAI Plus 訂閱 → API）           │
├─────────────────────────────────────────────────┤
│  Layer 1: LLM 供應商                              │
│  （OpenAI、Anthropic、Google、DeepSeek 等）         │
└─────────────────────────────────────────────────┘
```

### 血統關係

四個專案中有三個源自 **songquanpeng/one-api** 生態系：

```
songquanpeng/one-api（原版，MIT）
├── QuantumNous/new-api（直接 fork one-api）
└── MartialBE/one-hub（fork one-api，強化統計/函數調用）
    └── deanxv/done-hub（fork one-hub，強化批量操作/UI）

Wei-Shaw/sub2api — 獨立專案（訂閱轉 API）
cita-777/metapi  — 獨立專案（元聚合層，聚合上述所有閘道）
```

---

## 二、四個專案統一總覽

| 面向 | **new-api** | **done-hub** | **sub2api** | **metapi** |
|---|---|---|---|---|
| **層級** | API 閘道 | API 閘道 | 訂閱轉 API | 元聚合（閘道的閘道） |
| **核心用途** | 聚合多個 LLM 供應商，統一 API + 多租戶管理 | 聚合多個 LLM 供應商，強化批量操作和原生路由 | 把網頁訂閱帳號轉 API，多人拼車分攤成本 | 聚合多個 API 閘道平台，一個入口統一管理 |
| **上游來源** | LLM 供應商 API | LLM 供應商 API | 網頁訂閱帳號（OAuth/Cookie） | new-api / done-hub / sub2api 等閘道 |
| **後端** | Go 1.22+, Gin, GORM v2 | Go 1.25+, Gin, GORM | Go 1.25+, Gin, Ent | Node.js 20+, Fastify, TS 5.x |
| **前端** | React 18 + Vite + Semi Design | 繼承 one-hub 前端 | Vue 3.4 + Vite 5 + TailwindCSS | React 18 + Vite + TailwindCSS v4 |
| **ORM** | GORM v2 | GORM | Ent | Drizzle |
| **資料庫** | SQLite / MySQL / PG + Redis | SQLite / MySQL / PG + Redis | PG + Redis（必要） | SQLite（輕量） |
| **授權** | AGPLv3 | 未明確（基於 one-hub） | — | — |
| **GitHub** | [QuantumNous/new-api](https://github.com/QuantumNous/new-api) | [deanxv/done-hub](https://github.com/deanxv/done-hub) | [Wei-Shaw/sub2api](https://github.com/Wei-Shaw/sub2api) | [cita-777/metapi](https://github.com/cita-777/metapi) |

---

## 三、共同功能

所有四個專案都具備以下功能：

- OpenAI 相容 API 端點（`/v1/chat/completions`）
- API Key 分發與管理（下游使用者各自持 Key）
- 用量統計 / 消費追蹤
- 負載均衡 / 智慧路由
- 故障轉移 / 自動停用
- 速率限制
- Web 管理後台 / 儀表板
- Docker 一鍵部署

---

## 四、各專案獨有功能

### new-api 獨有功能

- 單渠道多 Key 管理（每個 key 獨立狀態追蹤、停用原因）
- 三階段計費（預估 → 預扣 → 結算）
- WebAuthn / Passkeys 無密碼認證
- 敏感操作二次驗證（`SecureVerificationRequired`）
- 多種 OAuth（GitHub、Discord、Telegram、OIDC、可從 DB 載入自訂 OAuth）
- 敏感詞過濾（請求內容檢查）
- Pyroscope 效能 profiling 整合
- `/performance` 端點（即時 stats、GC 管理、disk cache）
- 多語言 UI（中英文完整）
- Reasoning Effort 支援（OpenAI / Claude / Gemini 推理力度調整）
- Ability 映射表（`(group, model) → channel_id` 精細路由）
- 記憶體快取開關
- 支援 40+ LLM 供應商

### done-hub 獨有功能

- 批量刪除渠道
- 批量為多渠道新增 / 刪除模型
- 批量新增使用者群組到渠道
- 原生 Claude 路由（ClaudeCode 整合，不轉格式）
- 原生 Gemini 路由（GeminiCli 整合，不轉格式）
- BaseURL `{model}` 變數替換（動態 API 位址）
- 模型名稱不區分大小寫
- 多區域 VertexAI 支援
- Token IP 白名單
- 群組優先級鏈（`token_group > backup_group > user_group`）
- LinuxDo OAuth + 信任等級檢查
- 邀請返利系統
- 額度低於閾值自動寄信提醒（`quotaRemindThreshold`）
- RPM / TPM / CPM 指標
- 深色模式跟隨系統設定
- 空回應計費設定
- VertexAI 認證快取
- 與 one-hub 資料庫 100% 相容（零遷移）

### sub2api 獨有功能

- **網頁訂閱 → API 轉換**（核心差異化：把 Claude Pro / OpenAI Plus 等訂閱帳號轉成 API）
- OAuth 上游帳號類型（不只是 API Key，還支援 OAuth 登入上游服務）
- 粘性會話（同一對話固定走同一上游帳號，保持上下文）
- 每使用者 / 每帳號併發控制
- 訂閱方案管理 + 額度重置機制
- 拼車共享模型（多人分攤高階訂閱成本）
- 24 小時用量圖表 + 消費排行
- 搭配 [sub2apipay](https://github.com/touwaeriol/sub2apipay) 支付閘道（微信 / 支付寶 / Stripe）
- Anthropic beta 策略設定
- Claude Code 版本限制支援

### metapi 獨有功能

- **元聚合架構**（核心差異化：聚合 new-api、done-hub、sub2api 等多個閘道平台）
- 平台適配器系統（內建 NewApiAdapter、OneApiAdapter、OneHubAdapter、DoneHubAdapter）
- 自動同步上游模型清單、餘額、倍率
- 模型廣場（跨平台價格、上下文長度、實測速度對比 + 互動測試器）
- 自動簽到 + 餘額告警通知
- 加密憑證儲存 + 自動 Token 續期
- 格式自動轉換（OpenAI ↔ Claude 雙向）
- CSV 批量匯入帳號
- 下游 Key 獨立設定：模型白名單、限額、過期時間、站點倍率
- node-cron 排程任務（簽到、餘額刷新）

---

## 五、new-api vs done-hub 深入比較

由於 new-api 和 done-hub 同屬 API 閘道層，以下針對三個面向做細部比較。

### 5.1 渠道管理與路由

| 面向 | **new-api** | **done-hub** |
|---|---|---|
| **渠道分組** | `Group` 欄位（逗號分隔多組），透過 `Ability` 表映射 `(group, model) → channel_id` | 透過 `token_group` → `backup_group` → `user_group` 建立 fallback 階層鏈 |
| **負載均衡** | 加權隨機 + 輪詢（Polling），每個渠道可設 `Weight` | 優先級 + 加權隨機，高優先級優先使用，同優先級才做加權隨機 |
| **故障切換** | 自動停用失敗的 key（AutoDisabled 狀態），multi-key 渠道中自動切換到其他 key | 失敗後凍結一段時間，根據優先級和權重重試；可設定回應超時閾值自動停用 |
| **優先級** | 有 `Priority` 欄位，選渠道時按優先級降序排列 | 同樣有優先級，且整合進 `ChannelsChooser`（`model/balancer.go`） |
| **Multi-key** | 支援單渠道多 key，獨立追蹤每個 key 的狀態和停用原因 | 未特別強調 multi-key |
| **原生路由** | 透過 Relay/Adaptor 層統一轉換格式 | 支援**原生 Claude 路由**（ClaudeCode）和**原生 Gemini 路由**（GeminiCli），不需轉換格式 |
| **批量操作** | 標準 CRUD | 批量刪除渠道、批量刪除 / 新增模型、批量新增使用者群組 |
| **BaseURL 變數** | 無 | 支援 `{model}` 變數替換，動態生成 API 位址 |
| **健康監控閾值** | 自動停用機制，但閾值設定較少描述 | `channelDisableThreshold`（秒），超時自動停用，成功後自動重啟 |

> **小結**：new-api 的 multi-key 管理和分組映射表更細膩；done-hub 在批量操作、原生協議路由（ClaudeCode / GeminiCli）和動態 BaseURL 上更靈活。

### 5.2 認證與多租戶

| 面向 | **new-api** | **done-hub** |
|---|---|---|
| **使用者角色** | Root User / Admin User / Normal User 三層 | common / admin / super-admin 三層 |
| **OAuth** | GitHub, Discord, LinuxDO, Telegram, OIDC 統一認證，支援從 DB 載入自訂 OAuth | LinuxDo OAuth（含信任等級檢查），其餘繼承 one-hub |
| **進階認證** | JWT + **WebAuthn/Passkeys** + 敏感操作需二次驗證 | 標準 token-based 認證 |
| **Token 管理** | Token 分組 + 模型限制 | Token 可設模型限制、IP 白名單、自訂群組，群組優先級：token_group > backup_group > user_group |
| **多租戶隔離** | API Key 隔離 + multi-key 狀態獨立追蹤 + Key 列表時隱藏敏感欄位 | 透過群組鏈（group chain）實現隔離 |
| **額度提醒** | 用量分析儀表板 | `quotaRemindThreshold` 低於閾值自動寄信提醒 |
| **邀請系統** | 無特別提及 | 邀請返利系統 |

> **小結**：new-api 在認證安全性上更強（WebAuthn、二次驗證）；done-hub 的 token 群組鏈和 IP 白名單在實際運營管理上更實用。

### 5.3 部署與維運

| 面向 | **new-api** | **done-hub** |
|---|---|---|
| **Docker 映像** | `calciumion/new-api:latest` | `deanxv/done-hub:latest` |
| **Docker Compose** | 官方提供完整 compose（new-api + Redis + PostgreSQL） | 需參考 one-hub 文件，替換映像即可 |
| **資料庫遷移** | GORM 自動 schema 遷移，支援 SQLite / MySQL / PostgreSQL | **與 one-hub 資料庫完全相容**，可直接換映像遷移，零停機 |
| **Redis** | 必要（多機部署需設 `CRYPTO_SECRET`） | 選用 |
| **監控** | 整合 **Pyroscope**（效能 profiling）+ 內建 `/performance` 端點 | 渠道回應超時閾值監控 + 額度提醒，無 profiling 工具 |
| **效能調優** | `STREAMING_TIMEOUT`、`MAX_REQUEST_BODY_MB`、記憶體快取開關 | 負載均衡 + 重試機制 + VertexAI 認證快取 |
| **從 one-hub 遷移** | 需要資料遷移（不同上游） | **零成本遷移**，直接換映像 |
| **文件** | 較完整，官方 README 詳細 | 依賴 one-hub 文件，增量功能需看 README diff |

> **小結**：new-api 部署更「全家桶」（Redis 必要、Pyroscope 監控），適合正式環境；done-hub 部署極簡，特別適合現有 one-hub 使用者無痛遷移。

---

## 六、架構比較

### new-api 架構（6 層）

```
1. Client Layer        — Web UI + API 客戶端
2. API Gateway Layer   — 路由、認證、限流、渠道分配
3. Controller Layer    — 請求處理、敏感詞檢查、預消費計費
4. Service Layer       — token 計數、計費、內容過濾
5. Relay/Adaptor Layer — 供應商適配器（OpenAI、Claude、Gemini...）
6. Data Layer          — DB（SQLite/MySQL/PG）+ Redis + 記憶體快取
```

### done-hub 架構（3 層）

```
1. Gateway Layer              — HTTP 路由、認證、請求分派
2. Business Logic Layer       — 渠道管理、計費、重試、格式轉換
3. Provider Abstraction Layer — AI 服務整合、供應商協議實作
```

### sub2api 架構

```
1. Admin Dashboard  — Vue 3 管理後台
2. API Gateway      — Gin 路由、認證、速率限制
3. Account Manager  — 訂閱帳號管理、OAuth 登入上游、健康檢查
4. Scheduler        — 粘性會話、併發控制、負載均衡
5. Data Layer       — PostgreSQL + Redis
```

### metapi 架構

```
1. Frontend         — React 18 管理後台 + 模型廣場
2. Proxy Gateway    — Fastify 路由、PROXY_TOKEN 認證、格式轉換
3. Token Router     — 智慧路由引擎（成本/餘額/用量加權）
4. Platform Adapters — NewApi / OneApi / OneHub / DoneHub 適配器
5. Background Tasks  — node-cron 排程（簽到、餘額刷新、告警）
6. Data Layer        — SQLite + Drizzle ORM
```

---

## 七、選擇建議

| 你的情境 | 推薦 |
|---|---|
| 需要企業級多租戶、進階認證（WebAuthn）、完整計費 | **new-api** |
| 需要批量渠道 / 模型操作、輕量快速部署 | **done-hub** |
| 需要原生 Claude / Gemini 路由（ClaudeCode, GeminiCli） | **done-hub** |
| 現在用 one-hub，想無痛升級 | **done-hub**（零遷移成本） |
| 需要效能 profiling 和進階監控 | **new-api** |
| 想把 Claude Pro / OpenAI Plus 訂閱轉成 API 分享 | **sub2api** |
| 已經有多個 API 閘道站點，想統一管理 | **metapi** |
| 社群規模、文件完整度 | **new-api** 較大 |
| 穩定性優先、最大社群 | **one-api**（原版） |

---

## 八、Next.js + FastAPI 開發參考建議

### 各專案參考價值

| 專案 | 主要參考什麼 |
|---|---|
| **new-api** | 後端架構分層（最清晰）、多租戶設計、三階段計費邏輯、認證安全（WebAuthn） |
| **done-hub** | 批量操作 UI 設計、原生 Claude / Gemini 路由邏輯、群組優先級鏈 |
| **sub2api** | 訂閱帳號管理邏輯、粘性會話、併發控制模式、拼車計費 |
| **metapi** | **前端技術棧最接近**（React + Vite + TS + Tailwind）、平台適配器模式、智慧路由引擎 |

### 架構對應

```
參考專案 (Go / Node.js)              →  目標專案 (Python / TS)
──────────────────────────────────────────────────────────────
Web UI (React + Vite + Semi/Tailwind) →  Next.js (App Router + shadcn/ui)
API Gateway (Gin / Fastify middleware) →  FastAPI middleware (auth, rate limit)
Controller (Gin handlers / Fastify)    →  FastAPI router / endpoint
Service (business logic)               →  Python service layer
Relay/Adaptor (provider SDK)           →  litellm 或自建 provider adaptor
Data Layer (GORM / Drizzle + Redis)    →  SQLAlchemy / SQLModel + Redis (redis-py)
```

> metapi 的前端（React 18 + Vite + TailwindCSS）和目標（Next.js + TS）最接近，前端程式碼可直接參考移植。後端是 Fastify 而非 FastAPI，但架構概念可對應。
