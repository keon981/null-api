# System Architecture

## 技術棧對照

| 關注點 | new-api (Go) | any-runner (Python/Next.js) |
|--------|-------------|---------------------------|
| Web Framework (Backend) | Gin | FastAPI + Uvicorn |
| ORM | GORM v2 | SQLModel (SQLAlchemy + Pydantic) |
| Database | MySQL / PostgreSQL / SQLite | PostgreSQL (asyncpg) |
| Migration | GORM AutoMigrate | Alembic |
| HTTP Client | net/http | httpx (async) |
| SSE Streaming | 手動實作 | sse-starlette |
| 排程任務 | goroutine + ticker | APScheduler |
| 環境設定 | os.Getenv + common.OptionMap | pydantic-settings |
| 套件管理 | Go modules | UV |
| Frontend Framework | React 18 + Vite | Next.js 16 (App Router, Turbopack) |
| UI Library | Semi-UI | shadcn/ui + Base UI React |
| CSS | Tailwind CSS | TailwindCSS v4 |
| Routing | React Router DOM v6 | Next.js App Router |
| State Management | React Context | React Context / Zustand（視需求） |
| API Client | Axios | fetch (Next.js 內建) |
| i18n | i18next | next-intl（視需求） |
| Theme | CSS custom properties + Semi | next-themes |
| Icons | — | Remixicon |
| Language | Go + JavaScript | Python 3.11 + TypeScript 5.9 |

---

## 系統架構圖

```mermaid
graph TB
    subgraph Clients
        Browser[Browser / Web UI]
        APIClient[API Client / SDK]
    end

    subgraph "web/ — Next.js 16 (Frontend)"
        NextApp[App Router]
        Pages[Pages: Dashboard, Channels, Tokens, Users, Logs, Settings]
        AuthUI[Auth UI: Login, Register]
        Components[Shared Components]
    end

    subgraph "api/ — FastAPI (Backend)"
        Router[Router Layer]
        Middleware[Middleware: CORS, Auth, RateLimit]
        Controllers[Controller Layer]
        Services[Service Layer]
        Models[Model Layer - SQLModel]
        RelayEngine[Relay Engine]
    end

    subgraph "Database"
        PostgreSQL[(PostgreSQL)]
    end

    subgraph "Upstream LLM Providers"
        OpenAI[OpenAI API]
        Claude[Anthropic Claude]
        Gemini[Google Gemini]
        Others[Other Providers...]
    end

    Browser --> NextApp
    NextApp --> Pages
    NextApp --> AuthUI
    Pages --> Components

    %% 管理請求流程
    NextApp -->|"管理 API /api/*"| Router
    Router --> Middleware
    Middleware --> Controllers
    Controllers --> Services
    Services --> Models
    Models --> PostgreSQL

    %% AI 代理請求流程
    APIClient -->|"AI API /v1/*"| Router
    Router -->|TokenAuth| RelayEngine
    RelayEngine -->|"Channel 選擇 + 格式轉換"| OpenAI
    RelayEngine --> Claude
    RelayEngine --> Gemini
    RelayEngine --> Others
```

---

## 請求流程

### 管理請求（瀏覽器操作）

```
Browser
  → Next.js Page (CSR/SSR)
  → fetch("/api/...")
  → FastAPI Router
  → Middleware (CORS → UserAuth)
  → Controller
  → Service (業務邏輯)
  → SQLModel (DB 操作)
  → PostgreSQL
  → Response JSON
  → Next.js 渲染
```

### AI 代理請求（SDK/API 呼叫）

```
API Client (SDK / curl)
  → POST /v1/chat/completions
  → FastAPI Router
  → Middleware (TokenAuth → RateLimit → Distribute)
  → Relay Engine
    1. 解析請求，識別模型
    2. 透過 Ability 表查詢可用 Channel（按 group + model）
    3. 按 priority + weight 選擇 Channel
    4. PreConsume: 預扣額度
    5. 轉換請求格式（若非 OpenAI 格式）
    6. 轉發至上游 Provider
    7. Settle: 根據實際 token 用量結算
    8. 記錄 Log
  → Response (JSON / SSE stream)
```

---

## 資料庫 Schema

### ER 關聯圖

```mermaid
erDiagram
    User ||--o{ Token : "擁有"
    User ||--o{ Log : "產生"
    User ||--o{ Redemption : "建立"
    Channel ||--o{ Ability : "提供能力"
    Channel ||--o{ Log : "被使用"
    Token ||--o{ Log : "被記錄"

    User {
        int id PK
        string username UK
        string password
        string display_name
        int role "1=普通, 10=管理員, 100=超級管理員"
        int status "1=啟用, 2=停用"
        string email
        string access_token UK "系統管理 token"
        int quota "可用額度"
        int used_quota "已用額度"
        int request_count "請求總數"
        string group "default"
        string aff_code UK "推薦碼"
        int inviter_id FK
    }

    Channel {
        int id PK
        int type "Provider 類型常數"
        string key "API keys"
        int status "1=啟用, 2=停用, 3=自動停用"
        string name
        int weight "負載均衡權重"
        string base_url "API endpoint 覆寫"
        string models "逗號分隔的模型列表"
        string group "default"
        int priority "選擇優先級"
        int auto_ban "1=啟用自動停用"
        text model_mapping "請求模型→上游模型 JSON"
        bigint used_quota
    }

    Token {
        int id PK
        int user_id FK
        string key UK "sk-xxx 格式"
        int status "1=啟用, 2=停用, 3=額度耗盡, 4=過期"
        string name
        bigint expired_time "-1=永不過期"
        int remain_quota
        bool unlimited_quota
        bool model_limits_enabled
        text model_limits "JSON 模型白名單"
        string allow_ips "IP 白名單"
        int used_quota
        string group "覆寫使用者群組"
    }

    Ability {
        string group PK "使用者/Channel 群組"
        string model PK "模型名稱"
        int channel_id PK_FK
        bool enabled
        bigint priority
        int weight
        string tag
    }

    Log {
        int id PK
        int user_id FK
        bigint created_at
        int type
        string model_name
        int quota "消耗額度"
        int prompt_tokens
        int completion_tokens
        int use_time "請求耗時 ms"
        bool is_stream
        int channel_id FK
        int token_id FK
        string group
        string request_id
    }

    Redemption {
        int id PK
        int user_id FK "建立者"
        string key UK "兌換碼"
        int status "1=啟用, 2=已兌換, 3=過期"
        int quota "額度數量"
        bigint expired_time
        int used_user_id "兌換者"
    }

    Option {
        string key PK
        string value
    }
```

### 表定義詳細

#### User 表

| 欄位 | 型別 | 約束 | 說明 |
|------|------|------|------|
| id | Integer | PK, AUTO_INCREMENT | |
| username | String(20) | UNIQUE, INDEX, NOT NULL | 登入帳號 |
| password | String | NOT NULL | bcrypt 雜湊 |
| display_name | String(20) | INDEX | 顯示名稱 |
| role | Integer | DEFAULT 1 | 1=普通, 10=管理員, 100=超級管理員 |
| status | Integer | DEFAULT 1 | 1=啟用, 2=停用 |
| email | String | INDEX | |
| access_token | String(32) | UNIQUE, INDEX | 管理 API token |
| quota | Integer | DEFAULT 0 | 可用額度 |
| used_quota | Integer | DEFAULT 0 | 已消耗額度 |
| request_count | Integer | DEFAULT 0 | 總請求數 |
| group | String(64) | DEFAULT 'default' | Channel 路由群組 |
| aff_code | String(32) | UNIQUE, INDEX | 推薦碼 |
| aff_count | Integer | DEFAULT 0 | 推薦人數 |
| aff_quota | Integer | DEFAULT 0 | 推薦獲得額度 |
| inviter_id | Integer | INDEX | 邀請人 ID |

#### Channel 表

| 欄位 | 型別 | 約束 | 說明 |
|------|------|------|------|
| id | Integer | PK, AUTO_INCREMENT | |
| type | Integer | DEFAULT 0 | Provider 類型（1=OpenAI, 14=Anthropic, 24=Gemini...） |
| key | Text | NOT NULL | API keys（多個用換行分隔） |
| status | Integer | DEFAULT 1 | 1=啟用, 2=手動停用, 3=自動停用 |
| name | String | INDEX | 顯示名稱 |
| weight | Integer | DEFAULT 0 | 負載均衡權重（同優先級內加權隨機） |
| created_time | BigInteger | | 建立時間戳 |
| test_time | BigInteger | | 最後測試時間戳 |
| response_time | Integer | | 回應時間 ms |
| base_url | String | DEFAULT '' | 自訂 API endpoint |
| balance | Float | | 上游餘額（USD） |
| models | Text | | 支援的模型（逗號分隔） |
| group | String(64) | DEFAULT 'default' | Channel 群組 |
| used_quota | BigInteger | DEFAULT 0 | 已消耗額度 |
| model_mapping | Text | | 模型名稱映射 JSON |
| priority | BigInteger | INDEX, DEFAULT 0 | 選擇優先級（高優先） |
| auto_ban | Integer | DEFAULT 1 | 錯誤時自動停用 |
| tag | String | INDEX | Channel 標籤 |

#### Token 表

| 欄位 | 型別 | 約束 | 說明 |
|------|------|------|------|
| id | Integer | PK, AUTO_INCREMENT | |
| user_id | Integer | INDEX, FK→User.id | 所屬使用者 |
| key | String(48) | UNIQUE, INDEX | API 憑證（sk-xxx 格式） |
| status | Integer | DEFAULT 1 | 1=啟用, 2=停用, 3=額度耗盡, 4=過期 |
| name | String | INDEX | 顯示名稱 |
| created_time | BigInteger | | 建立時間戳 |
| accessed_time | BigInteger | | 最後存取時間戳 |
| expired_time | BigInteger | DEFAULT -1 | 過期時間（-1=永不過期） |
| remain_quota | Integer | DEFAULT 0 | 剩餘額度 |
| unlimited_quota | Boolean | DEFAULT false | 無限額度 |
| model_limits_enabled | Boolean | DEFAULT false | 啟用模型白名單 |
| model_limits | Text | | 模型限制 JSON |
| allow_ips | Text | DEFAULT '' | IP 白名單（換行分隔） |
| used_quota | Integer | DEFAULT 0 | 已消耗額度 |
| group | String | DEFAULT '' | 覆寫使用者群組 |

#### Ability 表（複合主鍵）

| 欄位 | 型別 | 約束 | 說明 |
|------|------|------|------|
| group | String(64) | PK | 使用者/Channel 群組 |
| model | String(255) | PK | 模型名稱 |
| channel_id | Integer | PK, INDEX, FK→Channel.id | Channel ID |
| enabled | Boolean | | 是否啟用 |
| priority | BigInteger | INDEX, DEFAULT 0 | 選擇優先級 |
| weight | Integer | INDEX, DEFAULT 0 | 負載均衡權重 |
| tag | String | INDEX | Channel 標籤 |

#### Log 表

| 欄位 | 型別 | 約束 | 說明 |
|------|------|------|------|
| id | Integer | PK | |
| user_id | Integer | INDEX | 使用者 ID |
| created_at | BigInteger | INDEX | 建立時間戳 |
| type | Integer | INDEX | 日誌類型 |
| content | Text | | 日誌內容 |
| username | String | INDEX | 使用者名稱（冗餘） |
| token_name | String | INDEX | Token 名稱（冗餘） |
| model_name | String | INDEX | 模型名稱 |
| quota | Integer | DEFAULT 0 | 消耗額度 |
| prompt_tokens | Integer | DEFAULT 0 | Prompt token 數 |
| completion_tokens | Integer | DEFAULT 0 | Completion token 數 |
| use_time | Integer | DEFAULT 0 | 請求耗時 ms |
| is_stream | Boolean | | 是否串流請求 |
| channel_id | Integer | INDEX | Channel ID |
| token_id | Integer | INDEX | Token ID |
| group | String | INDEX | 使用者群組 |
| ip | String | INDEX | Client IP |
| request_id | String(64) | INDEX | 請求追蹤 ID |

#### Redemption 表

| 欄位 | 型別 | 約束 | 說明 |
|------|------|------|------|
| id | Integer | PK | |
| user_id | Integer | | 建立者 ID |
| key | String(32) | UNIQUE, INDEX | 兌換碼 |
| status | Integer | DEFAULT 1 | 1=啟用, 2=已兌換, 3=過期 |
| name | String | INDEX | 顯示名稱 |
| quota | Integer | DEFAULT 100 | 額度數量 |
| created_time | BigInteger | | 建立時間戳 |
| redeemed_time | BigInteger | | 兌換時間戳 |
| used_user_id | Integer | | 兌換者 ID |
| expired_time | BigInteger | | 過期時間（0=永不過期） |

#### Option 表

| 欄位 | 型別 | 約束 | 說明 |
|------|------|------|------|
| key | String | PK | 設定鍵 |
| value | Text | | 設定值 |

---

## 目錄結構規劃

### 後端 `api/`

```
api/
├── main.py                    # FastAPI app 入口、startup/shutdown events
├── config.py                  # pydantic-settings 環境設定
├── database.py                # AsyncSession engine、get_session dependency
│
├── models/                    # SQLModel 資料模型
│   ├── __init__.py
│   ├── user.py                # User model
│   ├── channel.py             # Channel model
│   ├── token.py               # Token model
│   ├── ability.py             # Ability model（複合主鍵）
│   ├── log.py                 # Log model
│   ├── redemption.py          # Redemption model
│   └── option.py              # Option model
│
├── schemas/                   # Pydantic request/response schemas
│   ├── __init__.py
│   ├── user.py                # UserCreate, UserUpdate, UserResponse...
│   ├── channel.py
│   ├── token.py
│   ├── log.py
│   └── common.py              # Pagination, ErrorResponse...
│
├── routers/                   # FastAPI APIRouter 路由
│   ├── __init__.py
│   ├── auth.py                # /api/user/register, login, logout
│   ├── user.py                # /api/user/ CRUD
│   ├── channel.py             # /api/channel/ CRUD
│   ├── token.py               # /api/token/ CRUD
│   ├── log.py                 # /api/log/
│   ├── option.py              # /api/option/
│   ├── statistics.py          # /api/data/
│   └── relay.py               # /v1/chat/completions, /v1/models
│
├── services/                  # 業務邏輯
│   ├── __init__.py
│   ├── auth.py                # JWT 簽發/驗證、密碼雜湊
│   ├── user.py                # User 業務邏輯
│   ├── channel.py             # Channel 選擇演算法、Ability 同步
│   ├── token.py               # Token 驗證、額度檢查
│   ├── billing.py             # PreConsume / Settle / Refund
│   ├── relay.py               # Relay 請求處理、串流轉發
│   ├── log.py                 # 日誌寫入、統計聚合
│   └── option.py              # Option 快取、讀寫
│
├── middleware/                 # FastAPI middleware & dependencies
│   ├── __init__.py
│   ├── auth.py                # token_auth, user_auth dependencies
│   ├── rate_limit.py          # 速率限制
│   └── distribute.py          # Channel 分配 dependency
│
├── relay/                     # AI Provider 轉接器
│   ├── __init__.py
│   ├── base.py                # BaseAdapter 抽象類
│   ├── openai.py              # OpenAI adapter
│   ├── claude.py              # Claude adapter（進階）
│   └── gemini.py              # Gemini adapter（進階）
│
└── alembic/                   # DB migration
    ├── alembic.ini
    ├── env.py
    └── versions/
```

### 前端 `web/`

```
web/
├── app/                       # Next.js App Router
│   ├── layout.tsx             # Root layout（ThemeProvider, AuthProvider）
│   ├── page.tsx               # 首頁 / 重導
│   │
│   ├── (auth)/                # Auth 路由群組（無 sidebar layout）
│   │   ├── login/page.tsx
│   │   └── register/page.tsx
│   │
│   └── (dashboard)/           # Dashboard 路由群組（有 sidebar layout）
│       ├── layout.tsx         # Sidebar + Header layout
│       ├── page.tsx           # Dashboard 首頁
│       ├── channels/
│       │   └── page.tsx       # Channel 管理
│       ├── tokens/
│       │   └── page.tsx       # Token 管理
│       ├── users/
│       │   └── page.tsx       # User 管理（Admin）
│       ├── logs/
│       │   └── page.tsx       # 日誌檢視
│       ├── settings/
│       │   └── page.tsx       # 系統設定
│       └── profile/
│           └── page.tsx       # 個人資料
│
├── components/                # 共用元件
│   ├── ui/                    # shadcn/ui 元件（自動生成）
│   ├── data-table.tsx         # 通用資料表格
│   ├── status-badge.tsx       # 狀態標籤
│   ├── confirm-dialog.tsx     # 確認對話框
│   ├── sidebar.tsx            # 側邊欄
│   ├── header.tsx             # 頂部導覽
│   └── loading.tsx            # 載入狀態
│
├── hooks/                     # 自訂 hooks
│   ├── use-auth.ts            # 認證狀態
│   ├── use-api.ts             # API 呼叫封裝
│   └── use-pagination.ts     # 分頁邏輯
│
├── lib/                       # 工具函式
│   ├── api-client.ts          # fetch 封裝、攔截器、錯誤處理
│   ├── auth.ts                # JWT 存取、token 管理
│   └── utils.ts               # 通用工具
│
├── contexts/                  # React Context
│   ├── auth-context.tsx       # AuthProvider
│   └── status-context.tsx     # 系統狀態
│
└── types/                     # TypeScript 型別定義
    ├── user.ts
    ├── channel.ts
    ├── token.ts
    └── api.ts                 # 通用 API 型別
```

---

## 開發階段規劃

### 核心功能（Phase 1–4）

| 階段 | 目標 | 後端 | 前端 | API 文檔 |
|------|------|------|------|----------|
| **Phase 1** | 專案骨架 + 系統設定 | FastAPI 結構、DB 連線、Alembic、Option CRUD | Next.js layout、API client、Settings 頁 | `core-api.md` §設定 |
| **Phase 2** | 認證 + 使用者管理 | JWT、password hash、UserAuth middleware、User CRUD | 登入/註冊頁、User 管理頁、AuthProvider | `core-api.md` §認證 §User |
| **Phase 3** | Channel + Token | Channel CRUD、Ability 同步、Token CRUD | Channel 管理頁、Token 管理頁 | `core-api.md` §Channel §Token |
| **Phase 4** | AI Relay + 計費 + 日誌 | Relay Engine (OpenAI)、計費、日誌寫入 | Dashboard、日誌檢視頁 | `core-api.md` §AI Proxy §日誌 §統計 |

### 進階功能（Phase 5+，選修）

| 階段 | 目標 | 參考文檔 |
|------|------|----------|
| **Phase 5** | 多 Provider Relay | `backend/advanced-prd.md` §1, `api/advanced-api.md` §5 |
| **Phase 6** | OAuth 第三方登入 | `backend/advanced-prd.md` §2, `frontend/advanced-prd.md` §1 |
| **Phase 7** | 兌換碼 + 2FA | `backend/advanced-prd.md` §4-5, `frontend/advanced-prd.md` §2-3 |
| **Phase 8** | 背景排程任務 | `backend/advanced-prd.md` §7 |
| **Phase 9** | 訂閱制 + 速率限制 | `backend/advanced-prd.md` §6,8 |

---

## 文檔索引

| 文檔 | 路徑 | 說明 |
|------|------|------|
| 系統架構總覽 | `docs/00-overview/system-architecture.md` | 本文件 |
| 核心後端 PRD | `docs/backend/core-prd.md` | 9 個核心模組的後端實作規格 |
| 進階後端 PRD | `docs/backend/advanced-prd.md` | 9 個進階模組的後端實作規格 |
| 核心前端 PRD | `docs/frontend/core-prd.md` | 9 個核心頁面/功能的前端實作規格 |
| 進階前端 PRD | `docs/frontend/advanced-prd.md` | 5 個進階頁面/功能的前端實作規格 |
| 核心 API 文檔 | `docs/api/core-api.md` | 核心 API endpoint 規格（表格格式） |
| 進階 API 文檔 | `docs/api/advanced-api.md` | 進階 API endpoint 規格（表格格式） |
| API 格式範本 | `docs/API-Example.md` | API 文檔格式參考 |
