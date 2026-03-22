# Any-runner

改編 [metapi](https://github.com/cita-777/metapi) 架構，建立 LLM API 元聚合閘道。聚合多個上游 API 平台（new-api、done-hub 等），統一管理帳號、智慧路由、計費，提供 OpenAI 相容 `/v1/chat/completions` 代理端點。

---

## 系統架構

```
┌─────────────────────────────────────────────────────┐
│  Downstream Clients (Cursor, Claude Code, Open WebUI)│
│  Bearer: sk-xxx (downstream key / proxy token)       │
├──────────────────────┬──────────────────────────────┤
│   Next.js 16 (web/)  │   FastAPI (api/)             │
│                      │                               │
│  ┌────────────────┐  │  ┌─────────────────────────┐ │
│  │ App Router      │  │  │ /v1/*  Proxy Gateway    │ │
│  │ (dashboard UI)  │──│─▸│ /api/* Admin API        │ │
│  │ SSR + CSR       │  │  └────────┬────────────────┘ │
│  └────────────────┘  │           │                   │
│                      │  ┌────────▼────────────────┐ │
│                      │  │ Services                 │ │
│                      │  │ ├─ TokenRouter (加權路由) │ │
│                      │  │ ├─ ProxyService (代理)   │ │
│                      │  │ ├─ BalanceService        │ │
│                      │  │ └─ Scheduler (排程)      │ │
│                      │  └────────┬────────────────┘ │
│                      │  ┌────────▼────────────────┐ │
│                      │  │ PostgreSQL + SQLModel     │ │
│                      │  └─────────────────────────┘ │
└──────────────────────┴──────────────────────────────┘
                           │
              ┌────────────▼────────────────┐
              │  Upstream API Platforms      │
              │  (new-api, done-hub, etc.)   │
              └─────────────────────────────┘
```

---

## 技術棧

### Frontend (`web/`)

| 關注點          | 技術                               |
| --------------- | ---------------------------------- |
| Framework       | Next.js 16 (App Router, Turbopack) |
| UI              | shadcn/ui + Base UI React          |
| Styling         | TailwindCSS v4                     |
| Theme           | next-themes                        |
| Icons           | Remixicon                          |
| Language        | TypeScript 5.9                     |
| Package Manager | pnpm                               |

### Backend (`api/`)

| 關注點          | 技術                             |
| --------------- | -------------------------------- |
| Framework       | FastAPI + Uvicorn                |
| Language        | Python 3.11                      |
| ORM             | SQLModel (SQLAlchemy + Pydantic) |
| DB              | PostgreSQL (asyncpg)             |
| Migration       | Alembic                          |
| HTTP Client     | httpx (async)                    |
| SSE Streaming   | sse-starlette                    |
| Scheduling      | APScheduler                      |
| Env Config      | pydantic-settings                |
| Package Manager | UV                               |

---

## Database Schema (PostgreSQL)

```
settings           (key-value config store)
├─ key             PK, VARCHAR
├─ value           TEXT
└─ updated_at      TIMESTAMPTZ

sites              (upstream API platforms)
├─ id              PK, SERIAL
├─ name            VARCHAR
├─ url             VARCHAR
├─ platform        VARCHAR (new-api | one-api | done-hub | sub2api)
├─ api_key         VARCHAR
├─ proxy_url       VARCHAR (nullable)
├─ status          VARCHAR (active | disabled)
├─ global_weight   INTEGER DEFAULT 1
├─ created_at      TIMESTAMPTZ
└─ updated_at      TIMESTAMPTZ

accounts           (user accounts on upstream platforms)
├─ id              PK, SERIAL
├─ site_id         FK → sites.id (CASCADE)
├─ username        VARCHAR
├─ access_token    VARCHAR
├─ balance         DOUBLE PRECISION DEFAULT 0
├─ status          VARCHAR (active | disabled | expired)
├─ created_at      TIMESTAMPTZ
└─ updated_at      TIMESTAMPTZ

account_tokens     (API tokens belonging to accounts)
├─ id              PK, SERIAL
├─ account_id      FK → accounts.id (CASCADE)
├─ name            VARCHAR
├─ token           VARCHAR
├─ enabled         BOOLEAN DEFAULT true
├─ is_default      BOOLEAN DEFAULT false
├─ created_at      TIMESTAMPTZ
└─ updated_at      TIMESTAMPTZ

token_routes       (routing rules by model pattern)
├─ id              PK, SERIAL
├─ model_pattern   VARCHAR
├─ display_name    VARCHAR
├─ enabled         BOOLEAN DEFAULT true
├─ created_at      TIMESTAMPTZ
└─ updated_at      TIMESTAMPTZ

route_channels     (channels within a route, junction table)
├─ id              PK, SERIAL
├─ route_id        FK → token_routes.id (CASCADE)
├─ account_id      FK → accounts.id (CASCADE)
├─ token_id        FK → account_tokens.id (SET NULL)
├─ priority        INTEGER DEFAULT 0
├─ weight          INTEGER DEFAULT 1
├─ enabled         BOOLEAN DEFAULT true
├─ success_count   INTEGER DEFAULT 0
├─ fail_count      INTEGER DEFAULT 0
├─ total_latency   INTEGER DEFAULT 0
├─ total_cost      DOUBLE PRECISION DEFAULT 0
├─ cooldown_until  TIMESTAMPTZ (nullable)
└─ last_used_at    TIMESTAMPTZ (nullable)

downstream_keys    (API keys issued to downstream clients)
├─ id              PK, SERIAL
├─ name            VARCHAR
├─ key             VARCHAR UNIQUE (sk-xxx)
├─ enabled         BOOLEAN DEFAULT true
├─ expires_at      TIMESTAMPTZ (nullable)
├─ max_cost        DOUBLE PRECISION (nullable)
├─ used_cost       DOUBLE PRECISION DEFAULT 0
├─ max_requests    INTEGER (nullable)
├─ used_requests   INTEGER DEFAULT 0
├─ supported_models JSONB (nullable)
├─ created_at      TIMESTAMPTZ
└─ updated_at      TIMESTAMPTZ

proxy_logs         (per-request logging)
├─ id              PK, SERIAL
├─ timestamp       TIMESTAMPTZ
├─ model           VARCHAR
├─ status          VARCHAR (success | error)
├─ latency_ms      INTEGER
├─ tokens_used     INTEGER
├─ estimated_cost  DOUBLE PRECISION
├─ upstream_url    VARCHAR
├─ channel_id      FK → route_channels.id (nullable)
├─ downstream_key  VARCHAR (nullable)
└─ error_message   TEXT (nullable)

events             (system events)
├─ id              PK, SERIAL
├─ type            VARCHAR (proxy_fail | balance_alert | checkin | etc.)
├─ message         TEXT
├─ is_read         BOOLEAN DEFAULT false
└─ created_at      TIMESTAMPTZ

checkin_logs       (daily check-in records)
├─ id              PK, SERIAL
├─ account_id      FK → accounts.id (CASCADE)
├─ status          VARCHAR (success | failed)
├─ message         TEXT
├─ reward          VARCHAR (nullable)
└─ created_at      TIMESTAMPTZ
```

---

## API Design

### Admin API (`/api/*`) — AUTH_TOKEN 認證

| Method  | Endpoint                | 說明                |
| ------- | ----------------------- | ------------------- |
| POST    | `/api/auth/login`       | Token 登入          |
| GET/PUT | `/api/settings`         | 全域設定 CRUD       |
| CRUD    | `/api/sites`            | 上游平台管理        |
| CRUD    | `/api/accounts`         | 帳號管理            |
| CRUD    | `/api/token-routes`     | 路由規則 + channels |
| CRUD    | `/api/downstream-keys`  | 下游 API Key 管理   |
| GET     | `/api/stats/dashboard`  | 聚合統計            |
| GET     | `/api/stats/proxy-logs` | Proxy 日誌分頁查詢  |
| GET     | `/api/events`           | 系統事件            |
| GET     | `/api/health`           | 健康檢查            |

### Proxy API (`/v1/*`) — PROXY_TOKEN 或 downstream key 認證

| Method | Endpoint               | 說明                                         |
| ------ | ---------------------- | -------------------------------------------- |
| POST   | `/v1/chat/completions` | OpenAI 相容代理（streaming + non-streaming） |
| GET    | `/v1/models`           | 可用模型列表                                 |

### Proxy 請求流程

```
Request → Parse body → Auth (PROXY_TOKEN / downstream key)
  → Check model allowed → TokenRouter.select_channel(model)
  → Build upstream request (site.url + account_token)
  → httpx proxy to upstream
  → Stream SSE / Return JSON
  → Log to proxy_logs + record success/failure
  → On failure: cooldown channel, retry (max 2)
  → All fail: 503 + event alert
```

### Token Router 選擇演算法

```
1. 找到 model_pattern 匹配的 route
2. 過濾 enabled + 非 cooldown 的 channels
3. 加權隨機選擇：
   - cost score  (40%) — 單位成本越低分越高
   - balance score (30%) — 餘額越高分越高
   - usage score (30%) — 使用率越低分越高
4. 失敗 → cooldown 10min + exclude → retry
5. MAX_RETRIES = 2
```

---

## 前端頁面

| Route           | 頁面         | 主要功能                           |
| --------------- | ------------ | ---------------------------------- |
| `/login`        | Login        | Token 登入                         |
| `/dashboard`    | Dashboard    | KPI 卡片 + 請求量圖表              |
| `/sites`        | Sites        | 上游平台卡片列表 CRUD              |
| `/accounts`     | Accounts     | 帳號表格（含所屬 site）+ 餘額      |
| `/token-routes` | Token Routes | 路由規則 + channels 管理           |
| `/models`       | Models       | 模型廣場（可用模型 + 來源）        |
| `/proxy-logs`   | Proxy Logs   | 請求日誌分頁 + 篩選                |
| `/settings`     | Settings     | 全域設定 + Downstream API Key 管理 |

---

## 檔案結構

### `api/`

```
api/
  main.py                    # app 入口 + middleware + router 註冊
  pyproject.toml
  alembic.ini
  alembic/versions/
  app/
    config.py                # pydantic-settings
    database.py              # engine + async session
    models/
      setting.py
      site.py
      account.py
      account_token.py
      token_route.py
      route_channel.py
      downstream_key.py
      proxy_log.py
      event.py
      checkin_log.py
    schemas/
      setting.py
      site.py
      account.py
      token_route.py
      proxy.py
      stats.py
    routers/
      auth.py
      settings.py
      sites.py
      accounts.py
      token_routes.py
      downstream_keys.py
      stats.py
      proxy.py
    services/
      site_service.py
      account_service.py
      token_router.py
      proxy_service.py
      balance_service.py
      checkin_service.py
      scheduler.py
    middleware/
      auth.py
```

### `web/`

```
web/
  app/
    layout.tsx
    page.tsx                   # → redirect /dashboard
    (auth)/login/page.tsx
    (dashboard)/
      layout.tsx               # Sidebar layout
      dashboard/page.tsx
      sites/page.tsx
      accounts/page.tsx
      token-routes/page.tsx
      models/page.tsx
      proxy-logs/page.tsx
      settings/page.tsx
  components/
    layout/sidebar.tsx, header.tsx
    sites/site-card.tsx, site-form-dialog.tsx
    accounts/account-card.tsx
    shared/data-table.tsx, masked-text.tsx, status-badge.tsx, confirm-dialog.tsx
  hooks/
    use-api.ts
  lib/
    api-client.ts
    constants.ts
    utils.ts
```

---

## 基礎建設

### Docker Compose（PostgreSQL）

根目錄 `docker-compose.yml`：

```yaml
services:
  db:
    image: postgres:17
    environment:
      POSTGRES_USER: anyrunner
      POSTGRES_PASSWORD: anyrunner
      POSTGRES_DB: anyrunner
    ports:
      - "5432:5432"
    volumes:
      - pgdata:/var/lib/postgresql/data

volumes:
  pgdata:
```

`api/.env`：

```
DATABASE_URL=postgresql+asyncpg://anyrunner:anyrunner@localhost:5432/anyrunner
AUTH_TOKEN=change-me-admin-token
PROXY_TOKEN=sk-change-me-proxy-token
```

### 前後端連接

`web/next.config.mjs`:

```js
const nextConfig = {
  async rewrites() {
    return [
      { source: '/api/:path*', destination: 'http://localhost:8000/api/:path*' },
      { source: '/v1/:path*', destination: 'http://localhost:8000/v1/:path*' },
    ]
  }
}
```

---

## 驗收方式

- 每個 Phase 完成後用 FastAPI `/docs` (Swagger UI) 驗證 API
- 前端 UI 端對端操作驗證
- Phase 4 完成後：用 `curl` 測試 `/v1/chat/completions` streaming + non-streaming
- Phase 5 完成後：用 downstream key 取代 PROXY_TOKEN 測試 proxy
