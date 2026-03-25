# Core Frontend PRD

> **Tech Stack**: Next.js 16 (App Router, Turbopack) / shadcn/ui (base-maia style) + Base UI React / TailwindCSS v4 / next-themes / Remixicon / TypeScript 5.9 / pnpm
>
> **Reference**: 本專案是 [new-api](https://github.com/songquanpeng/new-api)（Go + React）的 Next.js + FastAPI 重新實作。
>
> **API Spec**: `docs/api/core-api.md`
>
> **System Architecture**: `docs/00-overview/system-architecture.md`

---

## Table of Contents

- [Module 1: Project Skeleton & Infrastructure](#module-1-project-skeleton--infrastructure)
- [Module 2: Authentication Pages](#module-2-authentication-pages)
- [Module 3: Dashboard](#module-3-dashboard)
- [Module 4: Channel Management](#module-4-channel-management)
- [Module 5: Token Management](#module-5-token-management)
- [Module 6: User Management](#module-6-user-management)
- [Module 7: Log Viewer](#module-7-log-viewer)
- [Module 8: Settings Page](#module-8-settings-page)
- [Module 9: Shared Components](#module-9-shared-components)

---

## Module 1: Project Skeleton & Infrastructure

### 1.1 Overview

建立前端的基礎架構，包含 App Router layout 結構、API client 封裝、認證基礎設施、路由保護、和主題切換。

**對應 new-api 元件**:
- `web/src/App.jsx` — 根路由 + layout（React Router DOM v6）
- `web/src/helpers/api.js` — Axios instance + interceptors
- `web/src/context/User/` — UserContext + reducer
- `web/src/context/Theme/` — ThemeContext

### 1.2 App Router Layout 結構

> **App Router vs React Router**: new-api 使用 React Router DOM v6 在 `App.jsx` 中集中定義所有 `<Route>`，是一個 SPA。App Router 則是 **file-based routing** — 每個 `page.tsx` 自動成為一個路由，不需要手動註冊。Layout 檔案 (`layout.tsx`) 會自動包裹該目錄下所有頁面，在頁面切換時 **不會重新渲染**（React Router 沒有這個特性）。
>
> **Route Groups**: 用 `(parentheses)` 命名的目錄是 route group，**不影響 URL 路徑**，但可以套用不同的 layout。例如 `(auth)` 和 `(dashboard)` 共享同一個 root layout，但各自有獨立的 sub-layout。
>
> **Server Components vs Client Components**: App Router 預設所有元件都是 Server Component。需要使用 `useState`、`useEffect`、event handlers、browser API 時，必須在檔案頂部加 `"use client"` 指令。本專案因為是 API Gateway 管理介面（重互動、重 client state），絕大多數頁面元件都需要 `"use client"`。

```
app/
├── layout.tsx              # Root Layout
├── page.tsx                # "/" → redirect to /login or /dashboard
│
├── (auth)/                 # Route Group: Auth pages (no sidebar)
│   ├── layout.tsx          # Minimal centered layout
│   ├── login/page.tsx
│   └── register/page.tsx
│
└── (dashboard)/            # Route Group: Admin pages (with sidebar)
    ├── layout.tsx          # Sidebar + Header layout
    ├── page.tsx            # "/dashboard" → Dashboard home
    ├── channels/page.tsx
    ├── tokens/page.tsx
    ├── users/page.tsx
    ├── logs/page.tsx
    ├── settings/page.tsx
    └── profile/page.tsx
```

#### Root Layout (`app/layout.tsx`)

已存在，目前包含 `ThemeProvider`（next-themes）和字型設定。需要增加 `AuthProvider` 和 `Toaster`（shadcn/ui toast 元件）。

```
<html>
  <body>
    <ThemeProvider>
      <AuthProvider>
        {children}
        <Toaster />
      </AuthProvider>
    </ThemeProvider>
  </body>
</html>
```

#### Auth Layout (`app/(auth)/layout.tsx`)

最簡 layout — 無 sidebar，頁面置中。用於 login / register。

```
<main className="flex min-h-screen items-center justify-center">
  {children}
</main>
```

#### Dashboard Layout (`app/(dashboard)/layout.tsx`)

帶有 Sidebar + Header 的管理介面 layout。

```
"use client"

<SidebarProvider>
  <Sidebar />
  <div className="flex flex-1 flex-col">
    <Header />
    <main className="flex-1 p-6">
      {children}
    </main>
  </div>
</SidebarProvider>
```

> 需要 `"use client"` 因為 Sidebar 需要 collapse/expand 的互動 state。

### 1.3 API Client (`lib/api-client.ts`)

**對應 new-api**: `web/src/helpers/api.js`（Axios instance + interceptors）

封裝 `fetch` 作為統一 API client，取代 new-api 的 Axios：

```typescript
// lib/api-client.ts

const BASE_URL = process.env.NEXT_PUBLIC_API_BASE_URL ?? ""

interface ApiResponse<T = unknown> {
  success: boolean
  message?: string
  data?: T
  errors?: string[]
}

interface RequestOptions extends Omit<RequestInit, "body"> {
  body?: unknown
}
```

**核心功能**:

| 功能 | new-api (Axios) | any-runner (fetch) |
|------|----------------|--------------------|
| Base URL | `axios.create({ baseURL })` | 手動前綴 `BASE_URL` |
| Auth header | `interceptors.request` 注入 | 從 `localStorage` 取 token，加入 `Authorization: Bearer xxx` |
| 401 攔截 | `interceptors.response` | response status 401 → 清除 token → `window.location.href = "/login"` |
| Error 統一處理 | interceptors | 解析 `{ success, message, errors }` 格式，拋出自訂 `ApiError` |
| Request body | Axios 自動 JSON.stringify | 手動 `JSON.stringify` + `Content-Type: application/json` |

**匯出的方法**:

- `apiClient.get<T>(path, params?)` — GET with query string
- `apiClient.post<T>(path, body?)` — POST with JSON body
- `apiClient.put<T>(path, body?)` — PUT with JSON body
- `apiClient.delete<T>(path)` — DELETE

所有方法回傳 `Promise<ApiResponse<T>>`，統一處理 error toast。

### 1.4 Auth Infrastructure

#### AuthContext (`contexts/auth-context.tsx`)

**對應 new-api**: `web/src/context/User/UserContext.js` + `UserReducer.js`

```typescript
// contexts/auth-context.tsx
"use client"

interface User {
  id: number
  username: string
  display_name: string
  role: number        // 1=普通, 10=管理員, 100=超級管理員
  status: number      // 1=啟用, 2=停用
  email: string
  quota: number
  used_quota: number
  group: string
}

interface AuthContextType {
  user: User | null
  token: string | null
  isAuthenticated: boolean
  isAdmin: boolean           // role >= 10
  isLoading: boolean         // 初始化時讀取 localStorage 的 loading 狀態
  login: (token: string, user: User) => void
  logout: () => void
  refreshUser: () => Promise<void>   // GET /api/user/self 刷新 user 資料
}
```

**JWT Storage**: `localStorage`。

- `login()`: 存 token 到 `localStorage`，設定 user state
- `logout()`: 清除 `localStorage`，重設 user state，導向 `/login`
- 初始化: `useEffect` 中讀取 `localStorage` 的 token，若存在則呼叫 `GET /api/user/self` 驗證並取得最新 user 資料；若 401 則自動 logout

#### useAuth Hook (`hooks/use-auth.ts`)

```typescript
// hooks/use-auth.ts
export function useAuth() {
  const context = useContext(AuthContext)
  if (!context) throw new Error("useAuth must be used within AuthProvider")
  return context
}
```

### 1.5 Route Protection

#### 方案: Client-side AuthGuard

> **為什麼不用 Next.js middleware.ts**: Middleware 運行在 Edge Runtime，無法存取 `localStorage`。JWT 存在 `localStorage` 的情況下，middleware 無法驗證認證狀態。若未來改用 httpOnly cookie 存 JWT，可以遷移到 middleware 方案。

在 `(dashboard)/layout.tsx` 中實作 AuthGuard 邏輯:

```
如果 isLoading → 顯示全頁 loading skeleton
如果 !isAuthenticated → redirect("/login")
如果頁面需要 admin 權限且 !isAdmin → redirect("/dashboard") 或顯示 403
否則 → 渲染 children
```

**Admin-only 頁面**: `channels`, `users`, `settings`。在各自的 `page.tsx` 中檢查 `isAdmin`。

### 1.6 Theme

已實作（`components/theme-provider.tsx`）。使用 next-themes，支援 light/dark/system，快捷鍵 `D` 切換。

Header 中需要一個 theme toggle 按鈕（light/dark/system 三態切換），使用 Remixicon 的 `RiSunLine` / `RiMoonLine` / `RiComputerLine`。

### 1.7 TypeScript Types (`types/`)

```typescript
// types/api.ts
interface ApiResponse<T = unknown> {
  success: boolean
  message?: string
  data?: T
  errors?: string[]
}

interface PaginatedResponse<T> {
  success: boolean
  data: {
    [key: string]: T[]  // "users" | "channels" | "tokens" | "logs"
    total: number
  }
}

interface PaginationParams {
  p?: number
  page_size?: number
}

// types/user.ts
interface User { /* 同 AuthContext 中的定義 */ }

// types/channel.ts
interface Channel {
  id: number
  type: number
  name: string
  key: string            // masked: "sk-****abcd"
  base_url: string
  models: string         // comma-separated
  group: string
  weight: number
  priority: number
  model_mapping: string  // JSON string
  auto_ban: number
  tag: string
  status: number         // 1=啟用, 2=手動停用, 3=自動停用
  balance: number
  response_time: number
  created_time: number
  test_time: number
  used_quota: number
}

// types/token.ts
interface Token {
  id: number
  name: string
  key: string            // masked: "sk-****wxyz"
  status: number         // 1=啟用, 2=停用, 3=額度耗盡, 4=過期
  expired_time: number   // -1=永不過期
  remain_quota: number
  unlimited_quota: boolean
  model_limits_enabled: boolean
  model_limits: string   // JSON array
  group: string
  used_quota: number
  created_time: number
}

// types/log.ts
interface Log {
  id: number
  user_id: number
  username: string
  channel_id: number
  channel_name: string
  token_id: number
  token_name: string
  model_name: string
  type: number
  prompt_tokens: number
  completion_tokens: number
  quota: number
  created_at: number
  use_time: number
  is_stream: boolean
  group: string
  request_id: string
}
```

### 1.8 File Structure

```
web/
├── app/
│   ├── layout.tsx                    # [修改] 加入 AuthProvider, Toaster
│   ├── page.tsx                      # [修改] redirect 邏輯
│   ├── (auth)/
│   │   └── layout.tsx                # [新增]
│   └── (dashboard)/
│       └── layout.tsx                # [新增] Sidebar + Header + AuthGuard
│
├── components/
│   ├── theme-provider.tsx            # [已存在]
│   └── ui/                           # [shadcn/ui 自動生成]
│
├── contexts/
│   └── auth-context.tsx              # [新增]
│
├── hooks/
│   └── use-auth.ts                   # [新增]
│
├── lib/
│   ├── api-client.ts                 # [新增]
│   ├── auth.ts                       # [新增] JWT localStorage helpers
│   └── utils.ts                      # [已存在]
│
└── types/
    ├── api.ts                        # [新增]
    ├── user.ts                       # [新增]
    ├── channel.ts                    # [新增]
    ├── token.ts                      # [新增]
    └── log.ts                        # [新增]
```

---

## Module 2: Authentication Pages

### 2.1 Overview

登入與註冊頁面。使用者登入後取得 JWT，存入 localStorage 並導向 Dashboard。

**對應 new-api 元件**:
- `web/src/pages/Login/LoginForm.jsx`
- `web/src/pages/Login/RegisterForm.jsx`

### 2.2 Routes

| Route | File | Description |
|-------|------|-------------|
| `/login` | `app/(auth)/login/page.tsx` | 登入頁 |
| `/register` | `app/(auth)/register/page.tsx` | 註冊頁 |

### 2.3 Page Layout & Components

#### Login Page

```
┌─────────────────────────────────────┐
│          (auth) layout              │
│   ┌─────────────────────────────┐   │
│   │         Card                │   │
│   │  ┌─────────────────────┐    │   │
│   │  │  System Logo/Title  │    │   │
│   │  ├─────────────────────┤    │   │
│   │  │  Form               │    │   │
│   │  │  ├─ Label: Username  │   │   │
│   │  │  ├─ Input            │   │   │
│   │  │  ├─ Label: Password  │   │   │
│   │  │  ├─ Input (password) │   │   │
│   │  │  └─ Button [Login]   │   │   │
│   │  ├─────────────────────┤    │   │
│   │  │  Link → Register     │   │   │
│   │  └─────────────────────┘    │   │
│   └─────────────────────────────┘   │
└─────────────────────────────────────┘
```

**shadcn/ui 元件**: `Card`, `CardHeader`, `CardTitle`, `CardContent`, `CardFooter`, `Form`, `FormField`, `FormItem`, `FormLabel`, `FormControl`, `FormMessage`, `Input`, `Button`

**表單驗證**: react-hook-form + zod

```typescript
const loginSchema = z.object({
  username: z.string().min(1, "Username is required"),
  password: z.string().min(1, "Password is required"),
})
```

#### Register Page

同 Login 的 Card layout，多出:
- Confirm Password 欄位
- Email 欄位 (optional)

```typescript
const registerSchema = z.object({
  username: z.string().min(1, "Username is required"),
  password: z.string().min(8, "Password must be at least 8 characters"),
  confirmPassword: z.string(),
  email: z.string().email().optional().or(z.literal("")),
}).refine((data) => data.password === data.confirmPassword, {
  message: "Passwords do not match",
  path: ["confirmPassword"],
})
```

### 2.4 Data Flow

#### Login

```
User submits form
  → POST /api/user/login { username, password }
  → Success: { data: { token, user } }
    → authContext.login(token, user)
    → redirect to "/"（再由 root page redirect 到 dashboard）
  → Error 400: toast "wrong username or password"
  → Error 403: toast "account has been disabled"
```

**API Reference**: `docs/api/core-api.md` §1 POST `/api/user/login`

#### Register

```
User submits form
  → POST /api/user/register { username, password, email? }
  → Success: { data: { id, username, ... } }
    → 自動呼叫 login flow（POST /api/user/login）
    → redirect to dashboard
  → Error 400: toast "username already exists"
  → Error 422: toast validation errors
```

**API Reference**: `docs/api/core-api.md` §1 POST `/api/user/register`

### 2.5 State Management

- **Form state**: react-hook-form 管理（local state）
- **Loading state**: 表單 submit 時 button 顯示 loading spinner，disable 輸入
- **Auth state**: login 成功後寫入 AuthContext

### 2.6 Interactions

| Action | Behavior |
|--------|----------|
| 點擊 Login 按鈕 | 表單驗證 → API 呼叫 → 成功則 redirect |
| 點擊 "Don't have an account? Register" 連結 | 導向 `/register` |
| 點擊 "Already have an account? Login" 連結 | 導向 `/login` |
| 已登入狀態造訪 `/login` | redirect to `/` |
| Enter 按鍵 | submit form |

### 2.7 File Structure

```
app/(auth)/
├── layout.tsx                     # [新增] 置中 layout
├── login/
│   └── page.tsx                   # [新增] "use client"
└── register/
    └── page.tsx                   # [新增] "use client"
```

**額外依賴**: `react-hook-form`, `@hookform/resolvers`, `zod`（需安裝）

**shadcn/ui 元件需安裝**: `card`, `form`, `input`, `button`, `label`

---

## Module 3: Dashboard

### 3.1 Overview

Dashboard 首頁，顯示系統總覽的 KPI 指標、用量圖表、各模型使用統計。Admin 看到系統級統計（用戶數、Channel 數等），普通使用者看到個人用量。

**對應 new-api 元件**:
- `web/src/pages/Dashboard/Dashboard.jsx`

### 3.2 Routes

| Route | File | Description |
|-------|------|-------------|
| `/` | `app/(dashboard)/page.tsx` | Dashboard 首頁 |

### 3.3 Page Layout & Components

```
┌─────────────────────────────────────────────────┐
│  PageHeader: "Dashboard"                        │
├─────────────────────────────────────────────────┤
│  KPI Cards Row (admin only)                     │
│  ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌─────┐│
│  │ Users    │ │ Channels │ │ Tokens   │ │Quota││
│  │ 50       │ │ 5        │ │ 120      │ │35%  ││
│  └──────────┘ └──────────┘ └──────────┘ └─────┘│
├─────────────────────────────────────────────────┤
│  ┌──────────────────────────────────┐  Time     │
│  │                                  │  Range    │
│  │         Usage Chart              │  ┌──────┐ │
│  │    (line/bar chart)              │  │Select│ │
│  │                                  │  └──────┘ │
│  └──────────────────────────────────┘           │
├─────────────────────────────────────────────────┤
│  Model Usage Table                              │
│  ┌─────────────┬────────┬───────┐               │
│  │ Model       │ Quota  │ Count │               │
│  ├─────────────┼────────┼───────┤               │
│  │ gpt-4       │ 120000 │ 400   │               │
│  │ gpt-3.5     │ 30000  │ 800   │               │
│  └─────────────┴────────┴───────┘               │
└─────────────────────────────────────────────────┘
```

**shadcn/ui 元件**: `Card`, `CardHeader`, `CardTitle`, `CardContent`, `Select`, `SelectTrigger`, `SelectValue`, `SelectContent`, `SelectItem`, `Table`, `TableHeader`, `TableRow`, `TableHead`, `TableBody`, `TableCell`, `Skeleton`

**Chart Library**: recharts（需安裝）— 用於 usage chart（BarChart or LineChart），shadcn/ui 有 chart 整合範例。

### 3.4 Data Flow

#### KPI Cards (Admin only)

```
GET /api/data/dashboard
→ Response: {
    user_count: 50,
    channel_count: 5,
    token_count: 120,
    total_quota: 10000000,
    total_used_quota: 3500000
  }
```

**API Reference**: `docs/api/core-api.md` §6 GET `/api/data/dashboard`

顯示 4 張 Card:
| Card | 值 | Icon |
|------|----|------|
| Total Users | `user_count` | `RiUserLine` |
| Active Channels | `channel_count` | `RiServerLine` |
| API Tokens | `token_count` | `RiKeyLine` |
| Quota Usage | `total_used_quota / total_quota` (百分比 + progress bar) | `RiPieChartLine` |

> 非 admin 使用者不呼叫此 API，改為顯示個人 quota 資訊（從 `AuthContext.user` 取得）。

#### Usage Chart + Model Breakdown

```
GET /api/data/?start_timestamp={start}&end_timestamp={end}
→ Response: {
    quota: 150000,
    request_count: 1200,
    token_count: 500000,
    models: [
      { model_name: "gpt-4", quota: 120000, count: 400 },
      { model_name: "gpt-3.5-turbo", quota: 30000, count: 800 }
    ]
  }
```

**API Reference**: `docs/api/core-api.md` §6 GET `/api/data/`

#### Loading / Error / Empty States

| State | 顯示 |
|-------|------|
| Loading | KPI cards 顯示 `Skeleton`；chart 區域顯示 `Skeleton` 矩形 |
| Error | toast 顯示錯誤訊息；KPI cards 顯示 "--" |
| Empty | chart 顯示 "No data for selected period"；model table 顯示 EmptyState |

### 3.5 State Management

| State | 類型 | 說明 |
|-------|------|------|
| `timeRange` | URL search params (`start_timestamp`, `end_timestamp`) | 時間範圍篩選 |
| KPI data | local state (useState) | 從 `/api/data/dashboard` 取得 |
| Chart data | local state (useState) | 從 `/api/data/` 取得 |
| isLoading | local state | fetch 中的 loading 狀態 |

> **URL Search Params**: 使用 `useSearchParams()` 讀寫 time range，讓使用者可以分享帶有篩選條件的連結。
>
> **App Router 注意**: `useSearchParams()` 需要 `"use client"` 且需要 `<Suspense>` boundary 包裹（Next.js 要求），否則 build 時會報錯。

### 3.6 Interactions

| Action | Behavior |
|--------|----------|
| 選擇 time range (Today / 7 days / 30 days / Custom) | 更新 URL search params → 重新 fetch `/api/data/` |
| 頁面載入 | 並行 fetch dashboard + data API |

### 3.7 File Structure

```
app/(dashboard)/
└── page.tsx                       # [新增] "use client", Dashboard 首頁

components/
├── dashboard/
│   ├── kpi-cards.tsx              # [新增] KPI Card 群組
│   ├── usage-chart.tsx            # [新增] recharts 圖表
│   └── model-table.tsx            # [新增] 模型用量表格
```

**額外依賴**: `recharts`（需安裝）

**shadcn/ui 元件需安裝**: `card`, `select`, `table`, `skeleton`, `chart`

---

## Module 4: Channel Management

### 4.1 Overview

Channel（上游 LLM Provider 連線）的 CRUD 管理頁面。Admin only。每個 Channel 代表一個 API 連線（如 OpenAI, Anthropic, Gemini），包含 API key、支援的模型列表、負載均衡權重等設定。

**對應 new-api 元件**:
- `web/src/pages/Channel/ChannelTable.jsx` — Channel 列表
- `web/src/pages/Channel/EditChannel.jsx` — 新增/編輯 Channel
- `web/src/pages/Channel/ChannelTag.jsx` — Channel tag 顯示

### 4.2 Routes

| Route | File | Description |
|-------|------|-------------|
| `/channels` | `app/(dashboard)/channels/page.tsx` | Channel 列表 + CRUD |

### 4.3 Page Layout & Components

```
┌─────────────────────────────────────────────────┐
│  PageHeader: "Channels"    [+ Add Channel]      │
├─────────────────────────────────────────────────┤
│  Filter Bar                                     │
│  ┌──────────┐ ┌────────────┐ ┌────────────┐    │
│  │ Search   │ │ Status ▾   │ │ Tag ▾      │    │
│  └──────────┘ └────────────┘ └────────────┘    │
├─────────────────────────────────────────────────┤
│  DataTable                                      │
│  ☐ │ Name    │ Type  │ Status │ Priority │ ... │
│  ──┼─────────┼───────┼────────┼──────────┼──── │
│  ☐ │ OpenAI  │ [OAI] │ 🟢    │ 0        │ ... │
│  ☐ │ Claude  │ [ANT] │ 🔴    │ 1        │ ... │
├─────────────────────────────────────────────────┤
│  Pagination                                     │
│  ← 1 2 3 ... →       Showing 1-20 of 45        │
└─────────────────────────────────────────────────┘
```

**DataTable 欄位**:

| Column | Description | 元件 |
|--------|-------------|------|
| checkbox | 多選 | Checkbox |
| Name | Channel 名稱 | 文字 |
| Type | Provider 類型 | Badge（顏色按 type） |
| Status | 啟用狀態 | StatusBadge（1=green, 2=red, 3=yellow） |
| Priority | 優先級數值 | 文字 |
| Weight | 負載權重 | 文字 |
| Models | 支援模型數量 | Badge count |
| Response Time | 回應時間 ms | 文字，null 顯示 "--" |
| Balance | 上游餘額 USD | 格式化數字 |
| Actions | 操作按鈕 | DropdownMenu |

**Actions DropdownMenu**:
- Edit（開啟編輯 Dialog）
- Test（測試連線）
- Enable / Disable（切換狀態）
- Delete（確認後刪除）

#### Create / Edit Channel Dialog

使用 `Sheet`（從右側滑入），因為欄位較多，Dialog 空間不足。

```
┌──────────────────────────────────┐
│  Sheet: "Add Channel"            │
├──────────────────────────────────┤
│  Name          [____________]    │
│  Type          [Select ▾    ]    │
│  API Key       [textarea    ]    │
│                [             ]   │
│  Base URL      [____________]    │
│  Models        [multi-input ]    │
│  Group         [____________]    │
│  Weight        [___0________]    │
│  Priority      [___0________]    │
│  Tag           [____________]    │
│  Auto Ban      [toggle      ]    │
│  Model Mapping [JSON editor ]    │
│                                  │
│  [Cancel]              [Save]    │
└──────────────────────────────────┘
```

**shadcn/ui 元件**: `Sheet`, `SheetTrigger`, `SheetContent`, `SheetHeader`, `SheetTitle`, `Form`, `FormField`, `Input`, `Textarea`, `Select`, `Switch`, `Button`, `Badge`, `DropdownMenu`, `Checkbox`, `Table`

**Provider Type Select 選項**（核心，Phase 1）:

| type | name |
|------|------|
| 1 | OpenAI |
| 14 | Anthropic |
| 24 | Google Gemini |

> 進階 Provider 在 Phase 5 加入。

### 4.4 Data Flow

#### List

```
GET /api/channel/?p={page}&page_size={size}&status={status}&tag={tag}
→ Response: { channels: Channel[], total: number }
```

**API Reference**: `docs/api/core-api.md` §3 GET `/api/channel/`

#### Create

```
POST /api/channel/
Body: { type, name, key, base_url?, models?, group?, weight?, priority?, model_mapping?, auto_ban?, tag? }
→ Response: { data: Channel }
→ 成功: toast "Channel created" + refresh list
```

#### Edit

```
先 GET /api/channel/{id} 取得完整資料填入表單
PUT /api/channel/
Body: { id, ...updatedFields }
→ 成功: toast "Channel updated" + refresh list
```

#### Delete

```
DELETE /api/channel/{id}
→ ConfirmDialog 確認 → 成功: toast "Channel deleted" + refresh list
```

#### Batch Delete

```
POST /api/channel/batch_delete
Body: { ids: number[] }
→ ConfirmDialog 確認 → 成功: toast "Deleted N channels" + refresh list
```

#### Test

```
GET /api/channel/{id}/test
→ Loading toast → 成功: toast "Response time: 150ms"
→ 失敗: toast error message（如 "connection timeout"）
```

**API Reference**: `docs/api/core-api.md` §3 GET `/api/channel/{id}/test`

#### Update Balance

```
POST /api/channel/update_balance
Body: { id }
→ 成功: 更新該行的 balance 欄位
```

#### Loading / Error / Empty States

| State | 顯示 |
|-------|------|
| Loading | DataTable skeleton（rows with animated placeholders） |
| Error | toast + 表格顯示 error message |
| Empty | EmptyState "No channels found. Add your first channel." |

### 4.5 State Management

| State | 類型 | 說明 |
|-------|------|------|
| Channel list | local state | 從 API fetch |
| Pagination | URL search params (`p`, `page_size`) | 分頁參數 |
| Filters | URL search params (`status`, `tag`) | 篩選條件 |
| Selected rows | local state (Set<number>) | 多選 checkbox |
| Sheet open | local state (boolean) | 控制 Sheet 開關 |
| Edit target | local state (Channel \| null) | 編輯中的 Channel |
| isLoading | local state | fetch loading |

### 4.6 Interactions

| Action | Behavior |
|--------|----------|
| 點擊 "Add Channel" | 開啟 Sheet（create 模式） |
| 點擊 row actions → Edit | fetch 該 channel 完整資料 → 開啟 Sheet（edit 模式） |
| 點擊 row actions → Test | 呼叫 test API → 顯示 loading toast → 結果 toast |
| 點擊 row actions → Enable/Disable | PUT 更新 status → refresh row |
| 點擊 row actions → Delete | ConfirmDialog → DELETE → refresh list |
| 勾選多個 checkbox → batch delete | ConfirmDialog → batch_delete → refresh list |
| 修改 filter | 更新 URL search params → 重新 fetch（p reset 為 1） |
| 換頁 | 更新 URL search params `p` → 重新 fetch |

### 4.7 File Structure

```
app/(dashboard)/channels/
└── page.tsx                       # [新增] "use client"

components/channels/
├── channel-table.tsx              # [新增] DataTable 配置 + columns
├── channel-sheet.tsx              # [新增] Create/Edit Sheet form
├── channel-type-badge.tsx         # [新增] Provider type badge
└── channel-filters.tsx            # [新增] Filter bar
```

**shadcn/ui 元件需安裝**: `sheet`, `form`, `input`, `textarea`, `select`, `switch`, `button`, `badge`, `dropdown-menu`, `checkbox`, `table`, `skeleton`, `toast`

---

## Module 5: Token Management

### 5.1 Overview

API Token 管理頁面。使用者可以建立、管理自己的 API Token（`sk-xxx` 格式），用於呼叫 AI Proxy API。每個 Token 可設定額度、過期時間、模型限制等。

**對應 new-api 元件**:
- `web/src/pages/Token/TokensTable.jsx` — Token 列表
- `web/src/pages/Token/EditToken.jsx` — 新增/編輯 Token

### 5.2 Routes

| Route | File | Description |
|-------|------|-------------|
| `/tokens` | `app/(dashboard)/tokens/page.tsx` | Token 列表 + CRUD |

### 5.3 Page Layout & Components

```
┌─────────────────────────────────────────────────┐
│  PageHeader: "API Tokens"    [+ Add Token]      │
├─────────────────────────────────────────────────┤
│  Filter Bar                                     │
│  ┌────────────────┐                             │
│  │ Status ▾       │                             │
│  └────────────────┘                             │
├─────────────────────────────────────────────────┤
│  DataTable                                      │
│  Name │ Status │ Key         │ Quota │ Used │...│
│  ─────┼────────┼─────────────┼───────┼──────┼── │
│  Prod │ 🟢    │ sk-***xyz 📋│ 500K  │ 1.2K │...│
│  Test │ 🔴    │ sk-***abc 📋│ ∞     │ 300  │...│
├─────────────────────────────────────────────────┤
│  Pagination                                     │
└─────────────────────────────────────────────────┘
```

**DataTable 欄位**:

| Column | Description | 元件 |
|--------|-------------|------|
| Name | Token 名稱 | 文字 |
| Status | 狀態 | StatusBadge（1=green 啟用, 2=red 停用, 3=orange 額度耗盡, 4=gray 過期） |
| Key | masked key + copy 按鈕 | `sk-****wxyz` + IconButton (`RiFileCopyLine`) |
| Remain Quota | 剩餘額度 | 格式化數字，`unlimited_quota=true` 時顯示 "Unlimited" |
| Used Quota | 已用額度 | 格式化數字 |
| Expired Time | 過期時間 | `-1` 顯示 "Never"；其他格式化日期 |
| Created Time | 建立時間 | 格式化日期 |
| Actions | 操作 | DropdownMenu |

**Actions DropdownMenu**:
- Edit（開啟 Dialog）
- Copy Key（複製 masked key）
- Enable / Disable（切換 status）
- Delete（確認後刪除）

#### Create Token Dialog

```
┌──────────────────────────────────┐
│  Dialog: "Create Token"          │
├──────────────────────────────────┤
│  Name            [____________]  │
│  Expired Time    [DatePicker  ]  │
│                  ☐ Never expire  │
│  Quota           [____________]  │
│                  ☐ Unlimited     │
│  Model Limits    [toggle      ]  │
│    └─ Models     [multi-select]  │
│  Group           [____________]  │
│                                  │
│  [Cancel]              [Create]  │
└──────────────────────────────────┘
```

#### Create Success Dialog

**重要**: Token 的完整 key (`sk-xxxxxxxx...`) 只在建立時回傳一次，之後所有 API 都只回傳 masked key。必須在建立成功後彈出一個 Dialog，讓使用者複製完整 key。

```
┌──────────────────────────────────┐
│  Dialog: "Token Created"         │
├──────────────────────────────────┤
│  ⚠ Please copy your token now.  │
│  You won't be able to see it    │
│  again.                          │
│                                  │
│  ┌──────────────────────────┐    │
│  │ sk-xxxxxxxxxxxxxxxxxx 📋│    │
│  └──────────────────────────┘    │
│                                  │
│                        [Done]    │
└──────────────────────────────────┘
```

**shadcn/ui 元件**: `Dialog`, `DialogContent`, `DialogHeader`, `DialogTitle`, `DialogDescription`, `DialogFooter`, `Form`, `Input`, `Button`, `Switch`, `Badge`, `DropdownMenu`, `Table`

### 5.4 Data Flow

#### List

```
GET /api/token/?p={page}&page_size={size}&status={status}
→ Response: { tokens: Token[], total: number }
```

**API Reference**: `docs/api/core-api.md` §4 GET `/api/token/`

#### Create

```
POST /api/token/
Body: { name, expired_time?, remain_quota?, unlimited_quota?, model_limits_enabled?, model_limits?, group? }
→ Response: { data: Token }   ← data.key 是完整 key！
→ 成功: 關閉 create dialog → 開啟 success dialog 顯示完整 key → refresh list
```

**API Reference**: `docs/api/core-api.md` §4 POST `/api/token/` — 注意 response 的 key 是 **full key**，只在 create 時可見。

#### Edit

```
PUT /api/token/
Body: { id, name?, expired_time?, remain_quota?, unlimited_quota?, model_limits_enabled?, model_limits?, status?, group? }
→ 成功: toast + refresh list
```

> Edit 時不顯示 key 欄位（無法修改 key）。

#### Delete

```
DELETE /api/token/{id}
→ ConfirmDialog → 成功: toast + refresh list
```

### 5.5 State Management

| State | 類型 | 說明 |
|-------|------|------|
| Token list | local state | 從 API fetch |
| Pagination | URL search params (`p`, `page_size`) | 分頁 |
| Status filter | URL search params (`status`) | 篩選 |
| Create dialog open | local state | 控制 Dialog |
| Edit dialog open | local state | 控制 Dialog |
| Success dialog open | local state | 顯示新建立的 key |
| Created key | local state (string) | 暫存完整 key 供複製 |

### 5.6 Interactions

| Action | Behavior |
|--------|----------|
| 點擊 "Add Token" | 開啟 Create Dialog |
| Create form submit | POST → 成功 → 開啟 Success Dialog 顯示 full key |
| 點擊 copy icon (列表) | 複製 masked key → toast "Copied" |
| 點擊 Success Dialog 的 copy | 複製 full key → toast "Token copied" |
| 點擊 Success Dialog "Done" | 關閉 Dialog + refresh list |
| Enable/Disable | PUT 更新 status → refresh |
| Delete | ConfirmDialog → DELETE → refresh |

### 5.7 File Structure

```
app/(dashboard)/tokens/
└── page.tsx                       # [新增] "use client"

components/tokens/
├── token-table.tsx                # [新增] DataTable 配置
├── token-create-dialog.tsx        # [新增] Create form dialog
├── token-edit-dialog.tsx          # [新增] Edit form dialog
├── token-success-dialog.tsx       # [新增] 顯示完整 key 的 dialog
└── token-filters.tsx              # [新增] Status filter
```

**shadcn/ui 元件需安裝**: `dialog`, `form`, `input`, `switch`, `button`, `badge`, `dropdown-menu`, `table`

---

## Module 6: User Management

### 6.1 Overview

分兩個頁面:
1. **User List** (admin only) — 管理所有使用者
2. **Profile** (所有使用者) — 查看和編輯自己的資料

**對應 new-api 元件**:
- `web/src/pages/User/UsersTable.jsx` — 使用者列表
- `web/src/pages/User/EditUser.jsx` — 編輯使用者
- `web/src/pages/User/PersonalSetting.jsx` — 個人設定

### 6.2 Routes

| Route | File | Description |
|-------|------|-------------|
| `/users` | `app/(dashboard)/users/page.tsx` | Admin 使用者列表 |
| `/profile` | `app/(dashboard)/profile/page.tsx` | 個人資料頁 |

### 6.3 Page Layout & Components

#### Admin User List (`/users`)

```
┌─────────────────────────────────────────────────┐
│  PageHeader: "Users"           [+ Add User]     │
├─────────────────────────────────────────────────┤
│  Filter Bar                                     │
│  ┌──────────────┐ ┌────────────┐                │
│  │ Search...    │ │ Group ▾    │                │
│  └──────────────┘ └────────────┘                │
├─────────────────────────────────────────────────┤
│  DataTable                                      │
│  Username │ Display │ Email │ Role │ Status │...│
│  ─────────┼─────────┼───────┼──────┼────────┼── │
│  admin    │ Admin   │ ...   │ 👑   │ 🟢     │...│
│  johndoe  │ John    │ ...   │ 👤   │ 🟢     │...│
├─────────────────────────────────────────────────┤
│  Pagination                                     │
└─────────────────────────────────────────────────┘
```

**DataTable 欄位**:

| Column | Description | 元件 |
|--------|-------------|------|
| Username | 登入帳號 | 文字 |
| Display Name | 顯示名稱 | 文字 |
| Email | 電子郵件 | 文字 |
| Role | 角色 | Badge（1="User", 10="Admin", 100="Super Admin"） |
| Status | 狀態 | StatusBadge |
| Quota | 可用額度 | 格式化數字 |
| Used Quota | 已用額度 | 格式化數字 |
| Group | 群組 | Badge |
| Actions | 操作 | DropdownMenu |

**Actions DropdownMenu**:
- Edit（開啟 Dialog）
- Enable / Disable（POST `/api/user/manage` action=enable/disable）
- Promote / Demote（POST `/api/user/manage` action=promote/demote）
- Delete（POST `/api/user/manage` action=delete，或 DELETE `/api/user/{id}`）

#### Profile Page (`/profile`)

```
┌─────────────────────────────────────────────────┐
│  PageHeader: "Profile"                          │
├─────────────────────────────────────────────────┤
│  Card: Account Info                             │
│  ┌─────────────────────────────────────────┐    │
│  │  Username:     johndoe  (read-only)     │    │
│  │  Role:         User     (read-only)     │    │
│  │  Group:        default  (read-only)     │    │
│  │  Quota:        500,000                  │    │
│  │  Used Quota:   1,200                    │    │
│  │  Request Count: 350                     │    │
│  └─────────────────────────────────────────┘    │
├─────────────────────────────────────────────────┤
│  Card: Edit Profile                             │
│  ┌─────────────────────────────────────────┐    │
│  │  Display Name [____________]            │    │
│  │  Email        [____________]            │    │
│  │                           [Save]        │    │
│  └─────────────────────────────────────────┘    │
├─────────────────────────────────────────────────┤
│  Card: Change Password                          │
│  ┌─────────────────────────────────────────┐    │
│  │  New Password     [____________]        │    │
│  │  Confirm Password [____________]        │    │
│  │                           [Update]      │    │
│  └─────────────────────────────────────────┘    │
└─────────────────────────────────────────────────┘
```

**shadcn/ui 元件**: `Card`, `Form`, `Input`, `Button`, `Badge`, `DropdownMenu`, `Table`, `Dialog`

### 6.4 Data Flow

#### User List (Admin)

```
GET /api/user/?p={page}&page_size={size}
→ Response: { users: User[], total: number }
```

**API Reference**: `docs/api/core-api.md` §2 GET `/api/user/`

#### User Search (Admin)

```
GET /api/user/search?keyword={keyword}&group={group}
→ Response: { users: User[] }
```

**API Reference**: `docs/api/core-api.md` §2 GET `/api/user/search`

> 搜尋時切換到 search API，清空搜尋時回到 list API。

#### Admin Create User

```
POST /api/user/
Body: { username, password, display_name?, role?, status?, email?, quota?, group? }
→ 成功: toast + refresh list
```

#### Admin Edit User

```
PUT /api/user/
Body: { id, display_name?, password?, email?, quota?, group? }
→ 成功: toast + refresh list
```

#### Admin Manage Actions

```
POST /api/user/manage
Body: { id, action: "enable" | "disable" | "delete" | "promote" | "demote" }
→ 成功: toast + refresh list
```

**API Reference**: `docs/api/core-api.md` §2 POST `/api/user/manage`

#### Profile (Self)

```
GET /api/user/self
→ Response: { data: User }
```

```
PUT /api/user/
Body: { id: self.id, display_name?, password?, email? }
→ 成功: toast + refreshUser()（更新 AuthContext）
```

### 6.5 State Management

#### User List

| State | 類型 | 說明 |
|-------|------|------|
| User list | local state | 從 API fetch |
| Pagination | URL search params | `p`, `page_size` |
| Search keyword | URL search params (`keyword`) | 搜尋關鍵字 |
| Group filter | URL search params (`group`) | 群組篩選 |
| Edit dialog | local state | 控制 Dialog + 目標 user |

#### Profile

| State | 類型 | 說明 |
|-------|------|------|
| User data | AuthContext.user | 個人資料 |
| Profile form | react-hook-form | display_name, email |
| Password form | react-hook-form | password, confirmPassword |

### 6.6 Interactions

#### User List

| Action | Behavior |
|--------|----------|
| 輸入搜尋關鍵字 | debounce 300ms → 呼叫 search API（keyword 非空時）或 list API（keyword 空時） |
| 選擇 group filter | 與 keyword 組合搜尋 |
| Enable/Disable | POST manage → refresh |
| Promote/Demote | POST manage → refresh |
| Delete | ConfirmDialog → POST manage action=delete → refresh |

#### Profile

| Action | Behavior |
|--------|----------|
| 修改 display_name / email → Save | PUT → toast → refreshUser() |
| 修改 password → Update | PUT (含 password) → toast → 清空密碼欄位 |

### 6.7 File Structure

```
app/(dashboard)/
├── users/
│   └── page.tsx                   # [新增] "use client", Admin only
└── profile/
    └── page.tsx                   # [新增] "use client"

components/users/
├── user-table.tsx                 # [新增] DataTable 配置
├── user-edit-dialog.tsx           # [新增] Admin edit/create Dialog
└── user-filters.tsx               # [新增] Search + group filter

components/profile/
├── account-info.tsx               # [新增] 唯讀資訊 Card
├── edit-profile-form.tsx          # [新增] 編輯個人資料 form
└── change-password-form.tsx       # [新增] 修改密碼 form
```

---

## Module 7: Log Viewer

### 7.1 Overview

顯示 AI Proxy 請求日誌。Admin 看到所有日誌並可按 username/channel 篩選；普通使用者只看到自己的日誌。

**對應 new-api 元件**:
- `web/src/pages/Log/LogsTable.jsx`

### 7.2 Routes

| Route | File | Description |
|-------|------|-------------|
| `/logs` | `app/(dashboard)/logs/page.tsx` | 日誌檢視 |

### 7.3 Page Layout & Components

```
┌─────────────────────────────────────────────────────────┐
│  PageHeader: "Logs"                                     │
├─────────────────────────────────────────────────────────┤
│  Filter Bar                                             │
│  ┌───────────┐ ┌───────────┐ ┌───────────┐ ┌─────────┐│
│  │ Model ▾   │ │ Username  │ │ Channel ▾ │ │Date Range││
│  └───────────┘ └───────────┘ └───────────┘ └─────────┘│
│  (Username, Channel: admin only)                        │
├─────────────────────────────────────────────────────────┤
│  DataTable                                              │
│  Time    │ User │ Model │ Prompt │ Compl. │ Quota │ ...│
│  ────────┼──────┼───────┼────────┼────────┼───────┼──  │
│  12:30   │ john │ gpt-4 │ 100    │ 50     │ 1500  │ ...│
│  12:28   │ jane │ gpt-4 │ 200    │ 0      │ 0     │ ...│
├─────────────────────────────────────────────────────────┤
│  Pagination                                             │
└─────────────────────────────────────────────────────────┘
```

**DataTable 欄位**:

| Column | Description | 元件 |
|--------|-------------|------|
| Time | `created_at` 格式化日期時間 | 文字 |
| Username | 使用者名稱 | 文字（admin 才看到其他人的） |
| Model | 模型名稱 | Badge |
| Prompt Tokens | prompt_tokens | 格式化數字 |
| Completion Tokens | completion_tokens | 格式化數字 |
| Quota | 消耗額度 | 格式化數字 |
| Channel | channel 名稱（admin only） | 文字 |
| Token | token 名稱 | 文字 |
| Duration | `use_time` ms | 文字 |
| Stream | 是否串流 | Badge（yes/no） |
| Request ID | 請求追蹤 ID | monospace 文字，可 copy |

> 欄位較多，考慮在窄螢幕隱藏部分欄位（Channel, Token, Request ID），或使用 horizontal scroll。

**shadcn/ui 元件**: `Table`, `Badge`, `Select`, `Input`, `Button`, `Popover`（日期範圍選擇器）, `Calendar`

### 7.4 Data Flow

```
GET /api/log/?p={page}&page_size={size}&model_name={model}&username={user}&channel_id={channel}&start_timestamp={start}&end_timestamp={end}&type={type}
→ Response: { logs: Log[], total: number }
```

**API Reference**: `docs/api/core-api.md` §5 GET `/api/log/`

> Admin 可使用所有 filter params。普通使用者的 `username` 和 `channel_id` 由 backend 忽略（backend 自動限定為該使用者的日誌）。

#### Loading / Error / Empty States

| State | 顯示 |
|-------|------|
| Loading | DataTable skeleton rows |
| Error | toast + empty table |
| Empty | EmptyState "No logs found for the selected filters." |

### 7.5 State Management

所有 filter 和分頁狀態都存在 **URL search params** 中:

| Param | Type | 說明 |
|-------|------|------|
| `p` | integer | 頁碼 |
| `page_size` | integer | 每頁筆數 |
| `model_name` | string | 模型篩選 |
| `username` | string | 使用者篩選（admin only） |
| `channel_id` | integer | Channel 篩選（admin only） |
| `start_timestamp` | integer | 開始時間 |
| `end_timestamp` | integer | 結束時間 |
| `type` | integer | 日誌類型 |

> 全部用 URL search params 的好處: 使用者可以書籤/分享篩選結果；瀏覽器前進後退可以 undo filter 變更。

### 7.6 Interactions

| Action | Behavior |
|--------|----------|
| 修改任何 filter | 更新 URL search params → p reset 為 1 → 重新 fetch |
| 換頁 | 更新 `p` → 重新 fetch |
| 清除 filters | 重設所有 search params → 重新 fetch |
| 點擊 Request ID | 複製到剪貼簿 → toast |

### 7.7 File Structure

```
app/(dashboard)/logs/
└── page.tsx                       # [新增] "use client"

components/logs/
├── log-table.tsx                  # [新增] DataTable 配置 + columns
├── log-filters.tsx                # [新增] Filter bar
└── date-range-picker.tsx          # [新增] 日期範圍選擇器
```

**shadcn/ui 元件需安裝**: `table`, `select`, `input`, `popover`, `calendar`, `badge`, `button`

---

## Module 8: Settings Page

### 8.1 Overview

系統設定頁面，Admin only。以 section 分類的表單，修改全域設定（Option 表）。

**對應 new-api 元件**:
- `web/src/pages/Setting/SystemSetting.jsx`
- `web/src/pages/Setting/OperationSetting.jsx`
- `web/src/pages/Setting/OtherSetting.jsx`

### 8.2 Routes

| Route | File | Description |
|-------|------|-------------|
| `/settings` | `app/(dashboard)/settings/page.tsx` | 系統設定 (Admin only) |

### 8.3 Page Layout & Components

```
┌─────────────────────────────────────────────────┐
│  PageHeader: "Settings"                         │
├─────────────────────────────────────────────────┤
│  Card: General Settings                         │
│  ┌─────────────────────────────────────────┐    │
│  │  System Name    [____________]          │    │
│  │  Server Address [____________]          │    │
│  │                            [Save]       │    │
│  └─────────────────────────────────────────┘    │
├─────────────────────────────────────────────────┤
│  Card: Registration Settings                    │
│  ┌─────────────────────────────────────────┐    │
│  │  Registration Enabled  [toggle]         │    │
│  │  Default Quota         [____________]   │    │
│  │                            [Save]       │    │
│  └─────────────────────────────────────────┘    │
├─────────────────────────────────────────────────┤
│  Card: Operation Settings                       │
│  ┌─────────────────────────────────────────┐    │
│  │  Top-up Link          [____________]    │    │
│  │  Chat Link            [____________]    │    │
│  │  Quota Per Unit       [____________]    │    │
│  │  Retry Times          [____________]    │    │
│  │  Display Currency     [toggle]          │    │
│  │  Display Token Stats  [toggle]          │    │
│  │                            [Save]       │    │
│  └─────────────────────────────────────────┘    │
├─────────────────────────────────────────────────┤
│  Card: Model Pricing                            │
│  ┌─────────────────────────────────────────┐    │
│  │  ┌──────────┬─────────┬────────────┐    │    │
│  │  │ Model    │ Prompt  │ Completion │    │    │
│  │  ├──────────┼─────────┼────────────┤    │    │
│  │  │ gpt-4    │ [_0.03_]│ [_0.06___] │    │    │
│  │  │ gpt-3.5  │ [_0.001]│ [_0.002__] │    │    │
│  │  └──────────┴─────────┴────────────┘    │    │
│  │  [+ Add Model]            [Save]        │    │
│  └─────────────────────────────────────────┘    │
└─────────────────────────────────────────────────┘
```

**shadcn/ui 元件**: `Card`, `Form`, `Input`, `Switch`, `Button`, `Table`, `Separator`

### 8.4 Data Flow

#### Load Settings

```
GET /api/option/
→ Response: {
    data: {
      "ServerAddress": "https://api.example.com",
      "TopUpLink": "",
      "ChatLink": "",
      "QuotaPerUnit": "500000",
      "RetryTimes": "0",
      "DisplayInCurrencyEnabled": "true",
      "DisplayTokenStatEnabled": "true",
      "RegisterEnabled": "true",
      "DefaultQuota": "100000",
      "ModelPricing": "{...}"   // JSON string
    }
  }
```

**API Reference**: `docs/api/core-api.md` §7 GET `/api/option/`

> 所有值都是 **string**（Option 表的 value 欄位是 Text）。前端需要做型別轉換: "true"/"false" → boolean，數字字串 → number。

#### Save Settings

每個 section 獨立儲存:

```
PUT /api/option/
Body: { "ServerAddress": "https://...", "SystemName": "My API" }
→ Response: { success: true, message: "settings updated" }
```

**API Reference**: `docs/api/core-api.md` §7 PUT `/api/option/`

> 只送出該 section 修改過的 key-value pairs，不需要送出所有設定。

### 8.5 State Management

| State | 類型 | 說明 |
|-------|------|------|
| Settings data | local state (Record<string, string>) | 從 GET /api/option/ 取得的原始 key-value |
| Form state | 每個 section 各自的 react-hook-form | 獨立表單，獨立 submit |
| isLoading | local state | 初始載入 loading |
| isSaving | local state (per section) | 各 section 儲存 loading |

### 8.6 Interactions

| Action | Behavior |
|--------|----------|
| 頁面載入 | GET /api/option/ → 填充所有表單欄位 |
| 點擊某 section 的 Save | PUT /api/option/ (只含該 section 的 key-value) → toast |
| Toggle switch | 立即更新 form state（不自動 save） |
| Model Pricing: Add Model | 在表格底部新增一行（空的 model name + 0 price） |
| Model Pricing: 修改價格 | 更新 form state |
| Model Pricing: Save | PUT → 將整個 pricing JSON 作為一個 option 存入 |

### 8.7 File Structure

```
app/(dashboard)/settings/
└── page.tsx                       # [新增] "use client", Admin only

components/settings/
├── general-settings.tsx           # [新增] 一般設定 section
├── registration-settings.tsx      # [新增] 註冊設定 section
├── operation-settings.tsx         # [新增] 營運設定 section
└── model-pricing.tsx              # [新增] 模型定價 section
```

**shadcn/ui 元件需安裝**: `card`, `form`, `input`, `switch`, `button`, `table`, `separator`

---

## Module 9: Shared Components

### 9.1 Overview

跨所有頁面共用的可重用元件。

**對應 new-api 元件**:
- `web/src/components/SideBar.jsx`
- `web/src/components/HeaderBar.jsx`
- `web/src/components/LogsTable.jsx`（通用 table 邏輯）

### 9.2 DataTable (`components/data-table.tsx`)

通用資料表格元件，封裝 shadcn/ui 的 `Table` + 分頁 + 排序 + 多選。所有管理頁面（channels, tokens, users, logs）共用。

**Props**:

```typescript
interface DataTableProps<T> {
  columns: ColumnDef<T>[]        // 欄位定義（使用 @tanstack/react-table 格式）
  data: T[]                       // 資料陣列
  total: number                   // 總筆數（用於分頁）
  loading?: boolean               // 載入中
  pagination?: {                  // 分頁設定
    page: number
    pageSize: number
  }
  onPageChange?: (page: number) => void
  onPageSizeChange?: (size: number) => void
  selectable?: boolean            // 啟用 checkbox 多選
  selectedRows?: Set<number>      // 已選 row IDs
  onSelectionChange?: (ids: Set<number>) => void
  emptyMessage?: string           // 無資料時的提示訊息
}
```

**內部結構**:

```
┌─────────────────────────────────────────┐
│  Table                                  │
│  ┌─ TableHeader ──────────────────────┐ │
│  │ ☐ │ Col1 │ Col2 │ Col3 │ Actions │ │ │
│  └────────────────────────────────────┘ │
│  ┌─ TableBody ────────────────────────┐ │
│  │ (loading=true → Skeleton rows)     │ │
│  │ (data.length=0 → EmptyState)       │ │
│  │ (otherwise → data rows)            │ │
│  └────────────────────────────────────┘ │
├─────────────────────────────────────────┤
│  Pagination footer                      │
│  Showing 1-20 of 100   ← 1 2 3 ... →  │
│                    Page size: [20 ▾]    │
└─────────────────────────────────────────┘
```

**shadcn/ui 元件**: `Table`, `TableHeader`, `TableRow`, `TableHead`, `TableBody`, `TableCell`, `Checkbox`, `Select`, `Button`, `Skeleton`

**依賴**: `@tanstack/react-table`（需安裝）

### 9.3 StatusBadge (`components/status-badge.tsx`)

根據 status 值顯示不同顏色和文字的 Badge。支援多種 entity 類型。

**Props**:

```typescript
interface StatusBadgeProps {
  status: number
  type: "user" | "channel" | "token"
}
```

**Status 對照表**:

| Type | Status | Label | Variant |
|------|--------|-------|---------|
| user | 1 | Enabled | green/success |
| user | 2 | Disabled | red/destructive |
| channel | 1 | Enabled | green/success |
| channel | 2 | Disabled | red/destructive |
| channel | 3 | Auto-disabled | yellow/warning |
| token | 1 | Enabled | green/success |
| token | 2 | Disabled | red/destructive |
| token | 3 | Depleted | orange/warning |
| token | 4 | Expired | gray/secondary |

**shadcn/ui 元件**: `Badge`（使用不同 variant 或自訂 className）

### 9.4 ConfirmDialog (`components/confirm-dialog.tsx`)

執行破壞性操作前的確認對話框。

**Props**:

```typescript
interface ConfirmDialogProps {
  open: boolean
  onOpenChange: (open: boolean) => void
  title: string
  description: string
  onConfirm: () => void | Promise<void>
  confirmText?: string          // 預設 "Confirm"
  cancelText?: string           // 預設 "Cancel"
  variant?: "danger" | "warning" // danger: 紅色 confirm 按鈕
  loading?: boolean             // confirm 按鈕 loading 狀態
}
```

```
┌──────────────────────────────────┐
│  Dialog: "{title}"               │
├──────────────────────────────────┤
│  {description}                   │
│                                  │
│  [Cancel]        [Delete ⚠️]     │
└──────────────────────────────────┘
```

**shadcn/ui 元件**: `AlertDialog`, `AlertDialogContent`, `AlertDialogHeader`, `AlertDialogTitle`, `AlertDialogDescription`, `AlertDialogFooter`, `AlertDialogCancel`, `AlertDialogAction`

### 9.5 PageHeader (`components/page-header.tsx`)

頁面標題 + 可選的 action 按鈕區域。

**Props**:

```typescript
interface PageHeaderProps {
  title: string
  description?: string
  children?: React.ReactNode   // action buttons slot
}
```

```
┌─────────────────────────────────────────┐
│  Title                     [Action Btn] │
│  Description (optional)                 │
└─────────────────────────────────────────┘
```

### 9.6 EmptyState (`components/empty-state.tsx`)

無資料時的佔位元件。

**Props**:

```typescript
interface EmptyStateProps {
  icon?: React.ReactNode        // Remixicon，如 RiInboxLine
  title: string                 // "No channels found"
  description?: string          // "Add your first channel to get started."
  action?: React.ReactNode      // 可選 Button，如 "Add Channel"
}
```

```
┌─────────────────────────────────────────┐
│              [Icon]                     │
│         No channels found              │
│   Add your first channel to start.     │
│          [+ Add Channel]               │
└─────────────────────────────────────────┘
```

### 9.7 Sidebar (`components/sidebar.tsx`)

導航側邊欄，放在 `(dashboard)/layout.tsx` 中。

**結構**:

```
┌─────────────────┐
│ System Logo     │
├─────────────────┤
│ Navigation      │
│ ├─ Dashboard    │  RiDashboardLine
│ ├─ Channels *   │  RiServerLine       (admin only)
│ ├─ Tokens       │  RiKeyLine
│ ├─ Users *      │  RiUserLine         (admin only)
│ ├─ Logs         │  RiFileListLine
│ └─ Settings *   │  RiSettingsLine     (admin only)
├─────────────────┤
│ [Collapse btn]  │
└─────────────────┘
```

**行為**:
- 當前頁面的 nav item 加 active 樣式（比對 `usePathname()`）
- Admin-only 項目（標 *）只在 `isAdmin` 時顯示
- 可收合/展開（collapsed state → 只顯示 icon）
- 手機版: 使用 Sheet 作為 mobile drawer

> **`usePathname()`**: App Router 提供的 hook，回傳當前路徑（如 `/channels`）。需要 `"use client"`。等同於 React Router 的 `useLocation().pathname`。

**shadcn/ui 元件**: 可使用 shadcn sidebar 元件（`Sidebar`, `SidebarContent`, `SidebarMenu`, `SidebarMenuItem`, `SidebarMenuButton`），或自行建構。

### 9.8 Header (`components/header.tsx`)

頂部導覽列，放在 `(dashboard)/layout.tsx` 中。

**結構**:

```
┌─────────────────────────────────────────────────┐
│ [☰ Toggle]   System Name          🌙  👤 Menu  │
└─────────────────────────────────────────────────┘
```

**元素**:
- 左: Sidebar toggle 按鈕（mobile: hamburger menu）
- 中: System name（可從 Option 取得，或 hardcoded）
- 右:
  - Theme toggle（`RiSunLine` / `RiMoonLine`）
  - User menu（DropdownMenu）:
    - Display name + role badge
    - Profile 連結
    - Logout 按鈕

**shadcn/ui 元件**: `Button`, `DropdownMenu`, `DropdownMenuTrigger`, `DropdownMenuContent`, `DropdownMenuItem`, `DropdownMenuSeparator`

### 9.9 LoadingSkeleton (`components/loading-skeleton.tsx`)

通用 skeleton 元件，提供幾種預設 pattern:

```typescript
// Card skeleton — 用於 Dashboard KPI
<SkeletonCard />

// Table skeleton — 用於所有 DataTable 的 loading 狀態
<SkeletonTable rows={5} columns={6} />

// Form skeleton — 用於 Sheet/Dialog 的表單載入
<SkeletonForm fields={8} />
```

**shadcn/ui 元件**: `Skeleton`

### 9.10 File Structure

```
components/
├── ui/                            # [shadcn/ui 自動生成]
│   ├── button.tsx                 # [已存在]
│   ├── card.tsx                   # [需安裝]
│   ├── dialog.tsx                 # [需安裝]
│   ├── alert-dialog.tsx           # [需安裝]
│   ├── sheet.tsx                  # [需安裝]
│   ├── form.tsx                   # [需安裝]
│   ├── input.tsx                  # [需安裝]
│   ├── label.tsx                  # [需安裝]
│   ├── textarea.tsx               # [需安裝]
│   ├── select.tsx                 # [需安裝]
│   ├── switch.tsx                 # [需安裝]
│   ├── checkbox.tsx               # [需安裝]
│   ├── table.tsx                  # [需安裝]
│   ├── badge.tsx                  # [需安裝]
│   ├── dropdown-menu.tsx          # [需安裝]
│   ├── popover.tsx                # [需安裝]
│   ├── calendar.tsx               # [需安裝]
│   ├── separator.tsx              # [需安裝]
│   ├── skeleton.tsx               # [需安裝]
│   ├── toast.tsx                  # [需安裝]
│   ├── toaster.tsx                # [需安裝]
│   ├── sidebar.tsx                # [需安裝]
│   └── chart.tsx                  # [需安裝]
│
├── data-table.tsx                 # [新增] Generic DataTable
├── status-badge.tsx               # [新增] Status badge
├── confirm-dialog.tsx             # [新增] Confirm dialog
├── page-header.tsx                # [新增] Page title + actions
├── empty-state.tsx                # [新增] Empty state placeholder
├── sidebar.tsx                    # [新增] App sidebar (wraps shadcn sidebar)
├── header.tsx                     # [新增] Top bar
├── loading-skeleton.tsx           # [新增] Skeleton patterns
└── theme-provider.tsx             # [已存在]
```

---

## Appendix A: Full File Tree (All Modules)

```
web/
├── app/
│   ├── layout.tsx                          # [修改] + AuthProvider, Toaster
│   ├── page.tsx                            # [修改] redirect 邏輯
│   │
│   ├── (auth)/
│   │   ├── layout.tsx                      # [新增] 置中 layout
│   │   ├── login/page.tsx                  # [新增]
│   │   └── register/page.tsx               # [新增]
│   │
│   └── (dashboard)/
│       ├── layout.tsx                      # [新增] Sidebar + Header + AuthGuard
│       ├── page.tsx                        # [新增] Dashboard
│       ├── channels/page.tsx               # [新增]
│       ├── tokens/page.tsx                 # [新增]
│       ├── users/page.tsx                  # [新增]
│       ├── logs/page.tsx                   # [新增]
│       ├── settings/page.tsx               # [新增]
│       └── profile/page.tsx                # [新增]
│
├── components/
│   ├── ui/                                 # shadcn/ui（約 20+ 元件）
│   ├── theme-provider.tsx                  # [已存在]
│   ├── data-table.tsx                      # [新增]
│   ├── status-badge.tsx                    # [新增]
│   ├── confirm-dialog.tsx                  # [新增]
│   ├── page-header.tsx                     # [新增]
│   ├── empty-state.tsx                     # [新增]
│   ├── sidebar.tsx                         # [新增]
│   ├── header.tsx                          # [新增]
│   ├── loading-skeleton.tsx                # [新增]
│   │
│   ├── dashboard/
│   │   ├── kpi-cards.tsx                   # [新增]
│   │   ├── usage-chart.tsx                 # [新增]
│   │   └── model-table.tsx                 # [新增]
│   │
│   ├── channels/
│   │   ├── channel-table.tsx               # [新增]
│   │   ├── channel-sheet.tsx               # [新增]
│   │   ├── channel-type-badge.tsx          # [新增]
│   │   └── channel-filters.tsx             # [新增]
│   │
│   ├── tokens/
│   │   ├── token-table.tsx                 # [新增]
│   │   ├── token-create-dialog.tsx         # [新增]
│   │   ├── token-edit-dialog.tsx           # [新增]
│   │   ├── token-success-dialog.tsx        # [新增]
│   │   └── token-filters.tsx              # [新增]
│   │
│   ├── users/
│   │   ├── user-table.tsx                  # [新增]
│   │   ├── user-edit-dialog.tsx            # [新增]
│   │   └── user-filters.tsx                # [新增]
│   │
│   ├── profile/
│   │   ├── account-info.tsx                # [新增]
│   │   ├── edit-profile-form.tsx           # [新增]
│   │   └── change-password-form.tsx        # [新增]
│   │
│   ├── logs/
│   │   ├── log-table.tsx                   # [新增]
│   │   ├── log-filters.tsx                 # [新增]
│   │   └── date-range-picker.tsx           # [新增]
│   │
│   └── settings/
│       ├── general-settings.tsx            # [新增]
│       ├── registration-settings.tsx       # [新增]
│       ├── operation-settings.tsx          # [新增]
│       └── model-pricing.tsx               # [新增]
│
├── contexts/
│   └── auth-context.tsx                    # [新增]
│
├── hooks/
│   ├── use-auth.ts                         # [新增]
│   ├── use-api.ts                          # [新增] API 呼叫 helper hooks
│   └── use-pagination.ts                   # [新增] 分頁 URL search params
│
├── lib/
│   ├── api-client.ts                       # [新增]
│   ├── auth.ts                             # [新增]
│   ├── constants.ts                        # [新增] Provider types, status maps
│   └── utils.ts                            # [已存在]
│
└── types/
    ├── api.ts                              # [新增]
    ├── user.ts                             # [新增]
    ├── channel.ts                          # [新增]
    ├── token.ts                            # [新增]
    └── log.ts                              # [新增]
```

---

## Appendix B: Dependencies to Install

```bash
# Form validation
pnpm add react-hook-form @hookform/resolvers zod

# Table
pnpm add @tanstack/react-table

# Charts (Dashboard)
pnpm add recharts

# Date utilities (Log date range, Token expiry)
pnpm add date-fns
```

**shadcn/ui 元件（一次安裝）**:

```bash
pnpm dlx shadcn@latest add card dialog alert-dialog sheet form input label textarea select switch checkbox table badge dropdown-menu popover calendar separator skeleton toast sidebar chart
```

---

## Appendix C: API Endpoints Quick Reference

所有 API 詳細規格見 `docs/api/core-api.md`。

| Module | Endpoint | Method | Auth | Description |
|--------|----------|--------|------|-------------|
| Auth | `/api/user/register` | POST | - | 註冊 |
| Auth | `/api/user/login` | POST | - | 登入，回傳 JWT + User |
| Auth | `/api/user/logout` | GET | Bearer | 登出 |
| User | `/api/user/self` | GET | Bearer | 取得自身資料 |
| User | `/api/user/` | GET | Admin | 使用者列表（分頁） |
| User | `/api/user/search` | GET | Admin | 搜尋使用者 |
| User | `/api/user/` | POST | Admin | 建立使用者 |
| User | `/api/user/` | PUT | Bearer | 更新使用者 |
| User | `/api/user/{id}` | DELETE | Admin | 刪除使用者 |
| User | `/api/user/manage` | POST | Admin | 管理操作 (enable/disable/promote/demote/delete) |
| Channel | `/api/channel/` | GET | Admin | Channel 列表（分頁 + filter） |
| Channel | `/api/channel/{id}` | GET | Admin | 取得單一 Channel |
| Channel | `/api/channel/` | POST | Admin | 建立 Channel |
| Channel | `/api/channel/` | PUT | Admin | 更新 Channel |
| Channel | `/api/channel/{id}` | DELETE | Admin | 刪除 Channel |
| Channel | `/api/channel/{id}/test` | GET | Admin | 測試 Channel 連線 |
| Channel | `/api/channel/update_balance` | POST | Admin | 更新上游餘額 |
| Channel | `/api/channel/batch_delete` | POST | Admin | 批次刪除 |
| Token | `/api/token/` | GET | Bearer | Token 列表（分頁 + filter） |
| Token | `/api/token/{id}` | GET | Bearer | 取得單一 Token |
| Token | `/api/token/` | POST | Bearer | 建立 Token（回傳完整 key） |
| Token | `/api/token/` | PUT | Bearer | 更新 Token |
| Token | `/api/token/{id}` | DELETE | Bearer | 刪除 Token |
| Log | `/api/log/` | GET | Bearer | 日誌列表（分頁 + filter） |
| Log | `/api/log/search` | GET | Admin | 搜尋日誌 |
| Statistics | `/api/data/` | GET | Bearer | 用量統計（時間範圍） |
| Statistics | `/api/data/dashboard` | GET | Admin | Dashboard KPI |
| Settings | `/api/option/` | GET | Admin | 取得所有設定 |
| Settings | `/api/option/` | PUT | Admin | 更新設定 |

---

## Appendix D: Role Constants

```typescript
// lib/constants.ts

export const USER_ROLES = {
  USER: 1,
  ADMIN: 10,
  SUPER_ADMIN: 100,
} as const

export const USER_STATUS = {
  ENABLED: 1,
  DISABLED: 2,
} as const

export const CHANNEL_STATUS = {
  ENABLED: 1,
  DISABLED: 2,
  AUTO_DISABLED: 3,
} as const

export const TOKEN_STATUS = {
  ENABLED: 1,
  DISABLED: 2,
  DEPLETED: 3,
  EXPIRED: 4,
} as const

export const CHANNEL_TYPES = {
  OPENAI: 1,
  ANTHROPIC: 14,
  GEMINI: 24,
} as const

export const CHANNEL_TYPE_LABELS: Record<number, string> = {
  1: "OpenAI",
  14: "Anthropic",
  24: "Google Gemini",
}
```
