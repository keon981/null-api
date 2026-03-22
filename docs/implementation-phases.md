# 實作階段

## Phase 1: 專案骨架 + Settings CRUD

**後端**：建立 `app/` 結構、config.py、database.py、settings model + router（DB 版）、Alembic 初始化

**前端**：next.config.mjs rewrites、api-client.ts、dashboard layout + sidebar、settings 頁面

**新套件**：`pydantic-settings`, `sqlmodel`, `asyncpg`, `alembic`

**基礎建設**：Docker Compose 啟動 PostgreSQL

---

## Phase 2: Sites + Accounts + Auth

**後端**：auth middleware、login endpoint、sites model + CRUD、accounts model + CRUD（FK + cascade）

**前端**：login 頁面 + auth 狀態、sites 頁面（卡片 + Dialog）、accounts 頁面（表格 + masked text）

---

## Phase 3: Token Routes + 路由引擎

**後端**：account_tokens / token_routes / route_channels models、token_router service（加權選擇 + cooldown）、routes CRUD

**前端**：token-routes 頁面（route + channels 管理 UI）

---

## Phase 4: Proxy Gateway + Logging

**後端**：`/v1/chat/completions` proxy endpoint、proxy_service（httpx + SSE streaming）、proxy_logs + events models、stats API

**前端**：dashboard（KPI + 圖表）、proxy-logs 頁面（分頁 + 篩選）

**新套件**：`httpx`, `sse-starlette`

---

## Phase 5: Downstream Keys + Models

**後端**：downstream_keys model + CRUD + key generation、proxy auth 支援 downstream key（過期/額度/模型檢查）、`GET /v1/models`

**前端**：models 頁面、settings 內 API Key 管理區

---

## Phase 6: Background Tasks

**後端**：APScheduler + FastAPI lifespan、balance refresh job、checkin service + logs、proxy log retention、health endpoint

**前端**：settings 排程狀態 + 手動觸發、dashboard checkin/餘額趨勢

**新套件**：`apscheduler`
