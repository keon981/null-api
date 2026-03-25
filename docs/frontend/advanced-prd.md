# Advanced Frontend PRD

Optional features that extend the core frontend. Each module should only be implemented **after** its listed prerequisites are complete.

**Tech Stack**: Next.js 16 (App Router), shadcn/ui + Base UI React, TailwindCSS v4, next-themes, Remixicon, TypeScript 5.9

**Reference**: All API contracts follow `docs/api/advanced-api.md`

---

## Module 1: OAuth Login & Callback

**Difficulty**: Medium

### 1.1 Overview

Extend the existing login page with third-party OAuth authentication. Users can sign in via GitHub, Discord, OIDC, or Lark without creating a local password. This mirrors `web/src/pages/Login/` and `web/src/components/OAuth2Callback.jsx` in new-api.

### 1.2 Prerequisites

| Dependency | Description |
|---|---|
| Core Module 1 — Skeleton | App shell, layout, sidebar, auth context must exist |
| Core Module 2 — Auth Pages | Login / Register pages with password-based flow working |

### 1.3 Routes

| Route | Type | Description |
|---|---|---|
| `app/(auth)/login/page.tsx` | **Modify** | Add OAuth provider buttons below the password form |
| `app/(auth)/oauth/[provider]/page.tsx` | **New** | Callback page that receives the OAuth authorization code |

### 1.4 Page Layout & Components

#### Login Page Additions

```
existing login form
─────────────────────────
  visual divider: "or continue with"
─────────────────────────
  [ GitHub icon button ]  [ Discord icon button ]  [ OIDC icon button ]  [ Lark icon button ]
```

- Divider: a horizontal rule with centered text "or continue with"
- Provider buttons: icon-only `Button` variant=outline in a horizontal row
- Icons: use Remixicon (`ri-github-fill`, `ri-discord-fill`, etc.)
- Which providers to show should be driven by a config/env check (not hardcoded visible); if the backend returns available providers, render only those
- Click any provider button: `window.location.href = /api/oauth/{provider}` (full-page redirect, the backend handles the 302 to the external OAuth provider)

#### Callback Page (`/oauth/[provider]`)

```
centered card
  loading spinner + "Signing in..."     ← initial state
  OR
  error icon + error message            ← error state
  + "Back to Login" link
```

**Component tree**:

```
OAuthCallbackPage
  Card (shadcn)
    CardContent
      LoadingSpinner        ← while processing
      OR
      Alert (variant=destructive) + link to /login
```

**shadcn/ui components**: `Button`, `Card`, `CardContent`, `Alert`, `Separator`

### 1.5 Data Flow

| Step | Method | Endpoint | Notes |
|---|---|---|---|
| 1. User clicks provider button | Redirect | `GET /api/oauth/{provider}` | Backend returns 302 to external OAuth URL |
| 2. User authorizes on provider | External | Provider's OAuth page | User is redirected back to callback URL |
| 3. Callback page loads | `GET` | `GET /api/oauth/{provider}/callback?code=xxx&state=xxx` | Frontend reads `code` and `state` from URL search params, calls backend |
| 4. On success | — | — | Store `data.token` in auth context (same as password login), redirect to dashboard |
| 5. On error | — | — | Display `message` from error response |

**Response shape** (success):

```json
{
  "success": true,
  "data": {
    "token": "eyJ...",
    "user": { "id": 42, "username": "octocat", "email": "octocat@github.com", "role": 1 }
  }
}
```

**Error codes**: 400 (invalid/expired code), 403 (registration disabled for this provider), 500.

### 1.6 Interactions

1. **Login page**: user sees OAuth buttons only if provider config exists. Clicking GitHub button triggers full-page redirect to `/api/oauth/github`.
2. **External flow**: user authenticates on GitHub, GitHub redirects to `/oauth/github?code=xxx&state=xxx`.
3. **Callback page**: on mount, extract `code` and `state` from `useSearchParams()`, call the backend callback endpoint via `fetch`.
4. **Success**: store JWT + user object in auth context, `router.replace('/dashboard')`.
5. **Error**: show destructive Alert with the error message and a "Back to Login" link.
6. **Edge case**: if `code` or `state` is missing from URL params, immediately show error without calling the API.

### 1.7 File Structure

```
app/(auth)/
  login/
    page.tsx                        ← MODIFY: add OAuthButtons section
  oauth/
    [provider]/
      page.tsx                      ← NEW: callback handler

components/auth/
  oauth-buttons.tsx                 ← NEW: row of provider icon buttons
  oauth-callback-handler.tsx        ← NEW: client component with callback logic
```

---

## Module 2: 2FA Setup & Verification UI

**Difficulty**: Medium

### 2.1 Overview

Add two-factor authentication (TOTP) support in two areas: (a) a settings panel inside the user profile for enabling/disabling 2FA, and (b) a 2FA verification step during login when the user has 2FA enabled. This mirrors `web/src/components/TwoFAVerification.jsx` in new-api.

### 2.2 Prerequisites

| Dependency | Description |
|---|---|
| Core Module 2 — Auth Pages | Login flow must be functional |
| Core Module 6 — User Management (Profile) | Profile / settings page must exist to host the 2FA settings panel |

### 2.3 Routes

| Route | Type | Description |
|---|---|---|
| `app/(dashboard)/settings/page.tsx` (or profile page) | **Modify** | Add 2FA settings section |
| `app/(auth)/login/page.tsx` | **Modify** | Add 2FA verification step in login flow |

No new routes; both features integrate into existing pages.

### 2.4 Page Layout & Components

#### 2FA Settings Section (Profile / Settings Page)

```
Card: "Two-Factor Authentication"
  status: Badge "Enabled" (green) or "Disabled" (muted)

  IF disabled:
    Button "Enable 2FA"
      → opens EnableTwoFADialog (multi-step)

  IF enabled:
    Button "Disable 2FA" (variant=destructive)
      → opens DisableTwoFADialog
```

**EnableTwoFADialog** (multi-step dialog):

```
Step 1: Password Verification
  PasswordInput + "Continue" button
  → POST /api/user/2fa/enable

Step 2: QR Code Setup
  QR code image (rendered from qr_url)
  + manual secret key with CopyButton
  + "I've scanned the code" → go to Step 3

Step 3: Code Verification
  6-digit input (InputOTP)
  + "Verify" button
  → POST /api/user/2fa/verify

Step 4: Backup Codes
  List of 8 backup codes in monospace font
  + "Copy All" button
  + "Download as .txt" button
  + "I've saved my backup codes" → close dialog
```

**DisableTwoFADialog**:

```
Dialog
  PasswordInput
  6-digit TOTP input (InputOTP)
  "Disable 2FA" button (variant=destructive)
  → DELETE /api/user/2fa
```

#### Login 2FA Verification Step

When password login response contains a `requires_2fa: true` flag (or equivalent), the login form transitions to a 2FA step:

```
Card: "Two-Factor Verification"
  6-digit input (InputOTP, auto-focus)
  "Verify" button

  link: "Use a backup code instead"
    → toggles input to a single text field for backup code entry
```

**Component tree**:

```
TwoFASettings
  Card
    Badge (status indicator)
    EnableTwoFADialog
      Dialog → DialogContent
        Step1: PasswordInput + Button
        Step2: QRCodeDisplay + CopyButton
        Step3: InputOTP + Button
        Step4: BackupCodesList + CopyButton
    DisableTwoFADialog
      Dialog → DialogContent
        PasswordInput + InputOTP + Button

TwoFALoginStep
  Card
    InputOTP (6 digits)
    Button
    Toggle link for backup code mode
```

**shadcn/ui components**: `Dialog`, `DialogContent`, `DialogHeader`, `DialogTitle`, `DialogDescription`, `DialogFooter`, `Button`, `Input`, `InputOTP`, `InputOTPGroup`, `InputOTPSlot`, `Badge`, `Card`, `CardHeader`, `CardContent`, `Alert`

**Third-party**: `qrcode.react` (for rendering QR code from `otpauth://` URI)

### 2.5 Data Flow

| Action | Method | Endpoint | Request | Response (success) |
|---|---|---|---|---|
| Check 2FA status | `GET` | `/api/user/2fa/status` | — | `{ data: { enabled: boolean } }` |
| Begin enable | `POST` | `/api/user/2fa/enable` | `{ password }` | `{ data: { secret, qr_url } }` |
| Verify setup | `POST` | `/api/user/2fa/verify` | `{ code }` (6-digit) | `{ data: { backup_codes: string[] } }` |
| Disable 2FA | `DELETE` | `/api/user/2fa` | `{ password, code }` | `{ message: "2FA disabled" }` |
| Login with 2FA | `POST` | `/api/user/login` | `{ username, password, code }` | Same as normal login response |

**Error codes**:
- Enable: 400 (already enabled), 401 (wrong password)
- Verify: 400 (invalid TOTP code)
- Disable: 400 (invalid code), 401 (wrong password)

### 2.6 Interactions

**Enable flow**:
1. User clicks "Enable 2FA" on profile page.
2. Dialog opens at Step 1: enter current password, click Continue.
3. Backend returns `secret` + `qr_url`. Dialog advances to Step 2.
4. User scans QR code with authenticator app (Google Authenticator, Authy, etc.), clicks "I've scanned the code".
5. Dialog advances to Step 3: enter the 6-digit code shown in the authenticator app.
6. Backend verifies the code, returns backup codes. Dialog advances to Step 4.
7. User copies/downloads backup codes, clicks "I've saved my backup codes" to close.
8. Status badge updates to "Enabled".

**Disable flow**:
1. User clicks "Disable 2FA".
2. Dialog asks for current password + a valid TOTP code (or backup code).
3. On success, dialog closes, badge updates to "Disabled".

**Login with 2FA**:
1. User enters username + password on login page.
2. Backend responds with `requires_2fa: true` (but no token yet).
3. Login form transitions to 2FA step: 6-digit TOTP input.
4. User can toggle to "Use backup code" mode (single text field instead of 6-slot OTP).
5. Submit sends the original credentials + code to the login endpoint.
6. On success, store JWT and redirect to dashboard.

### 2.7 File Structure

```
app/(auth)/login/
  page.tsx                          ← MODIFY: add 2FA step to login flow

app/(dashboard)/settings/
  page.tsx                          ← MODIFY: add TwoFASettings section

components/auth/
  two-fa-login-step.tsx             ← NEW: 2FA verification step for login

components/settings/
  two-fa-settings.tsx               ← NEW: 2FA enable/disable card
  enable-two-fa-dialog.tsx          ← NEW: multi-step enable dialog
  disable-two-fa-dialog.tsx         ← NEW: disable confirmation dialog
  backup-codes-display.tsx          ← NEW: backup codes list with copy/download
  qr-code-display.tsx               ← NEW: renders QR from otpauth:// URI
```

---

## Module 3: Redemption Code Management

**Difficulty**: Easy

### 3.1 Overview

Admin interface for generating, listing, and managing redemption codes that grant quota to users. Plus a simple redemption form in the user profile. This mirrors `web/src/pages/Redemption/` in new-api.

### 3.2 Prerequisites

| Dependency | Description |
|---|---|
| Core Module 4 or 5 — any CRUD page | DataTable pattern, pagination, status badges, and action menus should already be established from a prior CRUD module (Channels, Tokens, etc.) |

### 3.3 Routes

| Route | Type | Description |
|---|---|---|
| `app/(dashboard)/redemptions/page.tsx` | **New** | Admin-only redemption code management page |
| `app/(dashboard)/settings/page.tsx` (or profile) | **Modify** | Add "Redeem Code" section for regular users |

### 3.4 Page Layout & Components

#### Admin Redemption Page (`/redemptions`)

```
PageHeader: "Redemption Codes"
  top-right: Button "Generate Codes"

Toolbar:
  Select filter: status (All / Active / Used / Disabled)

DataTable:
  columns: Name, Code (masked), Status, Quota, Created, Redeemed At, Expired, Actions
  pagination (same pattern as other CRUD pages)

  Code column:
    masked display: "PROMO-****D4"
    CopyButton to copy full code

  Status column:
    Badge variant by status:
      0 (active)   → green / default
      1 (used)     → muted / secondary
      2 (disabled) → destructive

  Actions column:
    DropdownMenu
      Delete → confirmation AlertDialog
```

**Generate Codes Dialog**:

```
Dialog: "Generate Redemption Codes"
  Form fields:
    Name (text input, required) — batch name / prefix
    Quota (number input, required, min=1) — quota amount per code
    Count (number input, 1-100, default=1) — how many codes to generate
    Expiration (DatePicker or "Never" toggle)

  "Generate" button
    → POST /api/redemption/

  On success:
    replace form with generated codes list:
      each code in monospace with individual CopyButton
      "Copy All" button at top
```

#### User Redemption Section (Profile / Settings Page)

```
Card: "Redeem Code"
  Input (placeholder: "Enter redemption code")
  Button "Redeem"
  → POST /api/user/redeem
  on success: toast "Gained {quota} quota!"
```

**Component tree**:

```
RedemptionsPage (admin)
  PageHeader + Button("Generate Codes")
  StatusFilter (Select)
  DataTable
    columns: name, code+CopyButton, StatusBadge, quota, dates, ActionsDropdown
    Pagination
  GenerateCodesDialog
    Form: name, quota, count, expiration
    OR
    GeneratedCodesList + CopyAllButton
  DeleteConfirmDialog (AlertDialog)

RedeemCodeCard (user profile)
  Card
    Input + Button
```

**shadcn/ui components**: `Button`, `Card`, `CardHeader`, `CardContent`, `DataTable` (custom), `Badge`, `Input`, `Dialog`, `DialogContent`, `DialogHeader`, `DialogTitle`, `DialogFooter`, `Select`, `SelectTrigger`, `SelectContent`, `SelectItem`, `DropdownMenu`, `DropdownMenuTrigger`, `DropdownMenuContent`, `DropdownMenuItem`, `AlertDialog`, `AlertDialogAction`, `AlertDialogCancel`, `AlertDialogContent`, `AlertDialogDescription`, `AlertDialogFooter`, `AlertDialogHeader`, `AlertDialogTitle`, `Pagination`, `DatePicker` (custom or from registry), `Sonner` (toast)

### 3.5 Data Flow

| Action | Method | Endpoint | Request | Response (success) |
|---|---|---|---|---|
| List codes (admin) | `GET` | `/api/redemption/?p={page}&page_size={size}&status={status}` | query params | `{ data: { redemptions: [...], total } }` |
| Generate codes (admin) | `POST` | `/api/redemption/` | `{ name, quota, count, expired_time }` | `{ data: { codes: string[] } }` |
| Delete code (admin) | `DELETE` | `/api/redemption/{id}` | — | `{ message: "redemption deleted" }` |
| Redeem code (user) | `POST` | `/api/user/redeem` | `{ code }` | `{ data: { quota: number } }` |

**Error codes**:
- List/Generate/Delete: 401, 403 (admin required), 422 (validation)
- Redeem: 400 (invalid, already used, or expired code)

**Pagination**: server-driven via `p` and `page_size` query params. Response includes `total` for calculating page count.

### 3.6 Interactions

1. **Admin opens /redemptions**: fetches page 1 with default page_size. DataTable renders.
2. **Filter by status**: selecting a status re-fetches with `status` param. Resets to page 1.
3. **Generate codes**: click "Generate Codes" button, fill out form, submit. On success, the dialog switches to show the generated codes list. User copies codes, closes dialog. Table auto-refreshes.
4. **Delete code**: click Actions > Delete, confirm in AlertDialog, send DELETE request. On success, remove row from table or re-fetch.
5. **User redeems code**: on profile page, enter code in the input, click "Redeem". On success, show toast with the quota amount gained.

### 3.7 File Structure

```
app/(dashboard)/
  redemptions/
    page.tsx                        ← NEW: admin redemption management

components/redemptions/
  redemptions-table.tsx             ← NEW: DataTable with columns definition
  redemptions-toolbar.tsx           ← NEW: status filter
  generate-codes-dialog.tsx         ← NEW: generation form + results display
  generated-codes-list.tsx          ← NEW: list of codes with copy buttons

components/settings/
  redeem-code-card.tsx              ← NEW: user-facing redemption input
```

---

## Module 4: Advanced Dashboard Charts

**Difficulty**: Medium

### 4.1 Overview

Extend the basic dashboard with richer analytics visualizations: multi-model usage comparison, channel utilization, token trends, latency distribution, and admin leaderboards. This mirrors the extended chart views in `web/src/pages/Dashboard/` from new-api.

### 4.2 Prerequisites

| Dependency | Description |
|---|---|
| Core Module 3 — Dashboard | Basic dashboard with summary stats must be working. The advanced charts extend this page or live in a sub-section. |

### 4.3 Routes

| Route | Type | Description |
|---|---|---|
| `app/(dashboard)/dashboard/page.tsx` | **Modify** | Add advanced charts section below existing summary cards |
| OR `app/(dashboard)/dashboard/analytics/page.tsx` | **New** (alternative) | Dedicated analytics sub-page if the dashboard becomes too heavy |

Choose one approach. The recommended approach is to add a tabbed section to the existing dashboard: "Overview" (existing summary) and "Analytics" (new charts).

### 4.4 Page Layout & Components

#### Layout

```
existing summary cards (from Core Module 3)
───────────────────────────────────────────

Tabs: [ Overview | Analytics ]

Analytics tab content:
  TimeRangePicker (top-right): Last 24h / 7 Days / 30 Days / Custom

  Row 1 (2 columns on desktop, stacked on mobile):
    Card: "Usage by Model" — BarChart (horizontal)
    Card: "Channel Utilization" — PieChart / DonutChart

  Row 2 (2 columns):
    Card: "Token Usage Trend" — AreaChart (daily or hourly)
    Card: "Request Latency Distribution" — BarChart (histogram)

  Row 3 (full width, admin only):
    Card: "Top Users" — Table (rank, username, requests, tokens, quota)
```

#### Chart Details

**Usage by Model (BarChart)**:
- Horizontal bar chart
- Y-axis: model names (gpt-4, claude-sonnet, etc.)
- X-axis: quota consumed
- Color-coded by model family
- Tooltip: model name, total quota, request count

**Channel Utilization (PieChart)**:
- Donut chart
- Segments: one per channel
- Legend below the chart
- Tooltip: channel name, request count, percentage

**Token Usage Trend (AreaChart)**:
- Time series area chart
- X-axis: time (hourly for 24h, daily for 7d/30d)
- Y-axis: token count
- Two areas: prompt_tokens (lighter) and completion_tokens (darker)
- Tooltip: date/time, prompt tokens, completion tokens, total

**Request Latency Distribution (BarChart / Histogram)**:
- Vertical bar chart
- X-axis: latency buckets (0-100ms, 100-500ms, 500ms-1s, 1-5s, 5s+)
- Y-axis: request count
- Single color with hover highlight

**Top Users Table (admin only)**:
- Simple table (not the full DataTable pattern)
- Columns: Rank, Username, Requests, Tokens Used, Quota Consumed
- Show top 10 users
- Conditionally rendered: only visible to admin role users

**Component tree**:

```
DashboardAnalytics
  TimeRangePicker (Select or DateRangePicker)
  Grid (responsive 2-col)
    ChartCard title="Usage by Model"
      ModelUsageBarChart (recharts BarChart)
    ChartCard title="Channel Utilization"
      ChannelPieChart (recharts PieChart)
    ChartCard title="Token Usage Trend"
      TokenTrendAreaChart (recharts AreaChart)
    ChartCard title="Latency Distribution"
      LatencyHistogram (recharts BarChart)
  ConditionalRender (admin only)
    ChartCard title="Top Users"
      TopUsersTable
```

**shadcn/ui components**: `Card`, `CardHeader`, `CardTitle`, `CardContent`, `Tabs`, `TabsList`, `TabsTrigger`, `TabsContent`, `Select`, `SelectTrigger`, `SelectContent`, `SelectItem`, `Table`, `TableHeader`, `TableRow`, `TableHead`, `TableBody`, `TableCell`, `Skeleton` (for loading states)

**Third-party**: `recharts` (BarChart, PieChart, AreaChart, Tooltip, Legend, ResponsiveContainer, XAxis, YAxis, CartesianGrid, Area, Bar, Pie, Cell)

### 4.5 Data Flow

All chart data comes from `GET /api/data/` with varying query parameters:

| Chart | Endpoint | Key Params | Notes |
|---|---|---|---|
| Usage by Model | `GET /api/data/` | `group_by=model`, `time_range={range}` | Returns array of `{ model, quota, count }` |
| Channel Utilization | `GET /api/data/` | `group_by=channel`, `time_range={range}` | Returns array of `{ channel, count, percentage }` |
| Token Usage Trend | `GET /api/data/` | `group_by=time`, `interval=hour|day`, `time_range={range}` | Returns time series of `{ time, prompt_tokens, completion_tokens }` |
| Latency Distribution | `GET /api/data/` | `group_by=latency`, `time_range={range}` | Returns buckets of `{ range, count }` |
| Top Users (admin) | `GET /api/data/` | `group_by=user`, `order_by=quota_desc`, `limit=10` | Returns top N user summaries |

**Time ranges**: `24h`, `7d`, `30d`, or custom `start`/`end` ISO timestamps.

Fetch strategy:
- All 4-5 charts can be fetched in parallel when the tab mounts or when the time range changes.
- Use loading skeletons for each card while data loads.
- Cache data per time range to avoid re-fetching when switching tabs.

### 4.6 Interactions

1. **Page load**: summary cards load as part of the existing dashboard. Analytics tab is lazy; data fetches only when user clicks the Analytics tab.
2. **Time range change**: selecting a different range (e.g., "7 Days" to "30 Days") triggers a re-fetch of all chart data. Show skeleton loading states during fetch.
3. **Chart hover**: each chart shows a tooltip with detailed values on hover.
4. **Responsive**: on viewports below 768px, charts stack in a single column. Charts use `ResponsiveContainer` from recharts to fill their parent width.
5. **Admin guard**: the "Top Users" card is only rendered if the current user's role is admin. Non-admins never see it (not even a hidden/disabled version).
6. **Empty state**: if a chart has no data for the selected range, show a centered "No data for this period" message inside the card.

### 4.7 File Structure

```
app/(dashboard)/dashboard/
  page.tsx                          ← MODIFY: add Tabs with Analytics tab

components/dashboard/
  dashboard-analytics.tsx           ← NEW: analytics tab container
  time-range-picker.tsx             ← NEW: time range selector
  chart-card.tsx                    ← NEW: reusable Card wrapper for charts
  model-usage-chart.tsx             ← NEW: horizontal BarChart by model
  channel-pie-chart.tsx             ← NEW: donut chart by channel
  token-trend-chart.tsx             ← NEW: area chart for token usage over time
  latency-histogram.tsx             ← NEW: histogram of request latencies
  top-users-table.tsx               ← NEW: admin-only top users ranking table
```

---

## Module 5: Midjourney / Suno Task Management

**Difficulty**: Hard

### 5.1 Overview

A task management interface for AI media generation tasks (Midjourney image generation, Suno music generation, video generation). Users can submit tasks, monitor progress, view outputs (images, audio, video), and perform follow-up actions (upscale, variation). This mirrors `web/src/pages/Midjourney/` and `web/src/pages/Task/` in new-api.

### 5.2 Prerequisites

| Dependency | Description |
|---|---|
| Core Module 3 — Dashboard | Basic app shell and navigation must work |
| Backend Module 9 — Midjourney/Suno | The backend task submission and polling endpoints must be implemented and functional |

### 5.3 Routes

| Route | Type | Description |
|---|---|---|
| `app/(dashboard)/tasks/page.tsx` | **New** | Task list with filtering |
| `app/(dashboard)/tasks/[id]/page.tsx` | **New** (optional) | Full task detail page, or use a dialog/sheet from the list page |

### 5.4 Page Layout & Components

#### Task List Page (`/tasks`)

```
PageHeader: "Tasks"

Toolbar:
  Select: Type filter (All / Midjourney / Suno / Video)
  Select: Status filter (All / Pending / Processing / Completed / Failed)
  Button: "New Task" (opens SubmitTaskSheet)

DataTable:
  columns:
    Type        → icon + label (image/music/video)
    Status      → TaskStatusBadge (with animated spinner for processing)
    Input       → truncated prompt preview (max ~60 chars)
    Output      → thumbnail preview (image), waveform icon (audio), or video icon
    Created     → relative time ("2 min ago")
    Duration    → elapsed time or "—" if not completed
    Actions     → View Detail, Retry (if failed), Cancel (if pending/processing)

  row click → opens TaskDetailDialog/Sheet or navigates to /tasks/[id]
  pagination
```

#### TaskStatusBadge

| Status | Badge | Visual |
|---|---|---|
| `pending` | outline / muted | Clock icon |
| `processing` | blue / info | Animated spinner icon |
| `completed` | green / default | Check icon |
| `failed` | destructive | X icon |
| `cancelled` | secondary | Slash icon |

#### Task Detail (Dialog, Sheet, or Page)

```
Sheet / Dialog (or full page for /tasks/[id]):

Header:
  Task type icon + "Task #{id}"
  TaskStatusBadge
  created time, duration

Body:
  Section: Input
    full prompt text
    parameters (if Midjourney: aspect ratio, quality, style version, etc.)

  Section: Output
    IF image (Midjourney):
      ImageGallery — grid of generated images, click to enlarge (Lightbox)
      Action buttons row: [U1] [U2] [U3] [U4] [V1] [V2] [V3] [V4]
    IF audio (Suno):
      AudioPlayer — HTML5 audio element with custom controls
      Download button
    IF video:
      VideoPlayer — HTML5 video element
      Download button

  Section: Progress (if processing)
    Progress bar (percentage)
    status message text

  Section: Error (if failed)
    Alert (variant=destructive) with error message
    "Retry" button

  Section: Metadata
    model, channel, tokens used, quota consumed
```

#### Submit Task Sheet (Midjourney-specific)

```
Sheet: "New Midjourney Task"
  Textarea: prompt (required)
  Select: Aspect Ratio (1:1, 16:9, 9:16, 4:3, 3:4)
  Select: Quality (low, medium, high)
  Select: Style (default, raw)
  Number input: Style version (optional)
  "Submit" button
```

For Suno tasks, the form fields would differ (genre, lyrics, instrumental flag, etc.), but the pattern is the same.

**Component tree**:

```
TasksPage
  PageHeader + "New Task" Button
  TasksToolbar
    TypeFilter (Select)
    StatusFilter (Select)
  TasksDataTable
    columns definition
    TaskStatusBadge
    OutputPreview (thumbnail / icon)
    ActionsDropdownMenu
    Pagination
  TaskDetailSheet (or Dialog)
    TaskInput display
    TaskOutput
      ImageGallery (for Midjourney)
      AudioPlayer (for Suno)
      VideoPlayer (for video)
    MidjourneyActions (U1-U4, V1-V4 buttons)
    Progress (bar + message)
    ErrorAlert + RetryButton
    MetadataTable
  SubmitTaskSheet
    PromptTextarea
    ParameterSelects
    SubmitButton
```

**shadcn/ui components**: `Button`, `Card`, `CardHeader`, `CardContent`, `Badge`, `DataTable` (custom), `Select`, `SelectTrigger`, `SelectContent`, `SelectItem`, `Sheet`, `SheetContent`, `SheetHeader`, `SheetTitle`, `SheetDescription`, `Dialog`, `DialogContent`, `Textarea`, `Input`, `Progress`, `Alert`, `DropdownMenu`, `DropdownMenuTrigger`, `DropdownMenuContent`, `DropdownMenuItem`, `Pagination`, `Skeleton`, `Separator`, `Tooltip`, `TooltipTrigger`, `TooltipContent`, `AspectRatio`, `Sonner` (toast)

### 5.5 Data Flow

The advanced API doc (`docs/api/advanced-api.md`) does not yet define task management endpoints (they depend on backend Module 9). Below is the expected endpoint contract based on the new-api reference:

| Action | Method | Endpoint (expected) | Request | Response |
|---|---|---|---|---|
| List tasks | `GET` | `/api/tasks/?p={page}&type={type}&status={status}` | query params | `{ data: { tasks: [...], total } }` |
| Get task detail | `GET` | `/api/tasks/{id}` | — | `{ data: { task object } }` |
| Submit task | `POST` | `/api/tasks/` | `{ type, prompt, params: {...} }` | `{ data: { id, status: "pending" } }` |
| Cancel task | `POST` | `/api/tasks/{id}/cancel` | — | `{ message: "task cancelled" }` |
| Retry task | `POST` | `/api/tasks/{id}/retry` | — | `{ data: { id, status: "pending" } }` |
| Midjourney action | `POST` | `/api/tasks/{id}/action` | `{ action: "upscale", index: 1 }` | `{ data: { id (new task), status: "pending" } }` |

**Task object shape** (expected):

```json
{
  "id": 1,
  "type": "midjourney",
  "status": "completed",
  "prompt": "a futuristic city at sunset",
  "params": { "aspect_ratio": "16:9", "quality": "high" },
  "output": {
    "images": ["https://cdn.example.com/img1.png", "..."],
    "audio_url": null,
    "video_url": null
  },
  "progress": 100,
  "progress_message": "Done",
  "error_message": null,
  "model": "midjourney-v6",
  "channel_id": 5,
  "tokens_used": 0,
  "quota_consumed": 500,
  "created_at": "2026-03-25T10:00:00Z",
  "completed_at": "2026-03-25T10:01:23Z"
}
```

### 5.6 Interactions

1. **Page load**: fetch task list page 1. DataTable renders with current tasks.
2. **Filter**: selecting type or status re-fetches with updated params, resets to page 1.
3. **Submit task**: click "New Task", fill out prompt + parameters in the Sheet, submit. On success, close Sheet, show toast "Task submitted", refresh table. New task appears with "pending" status.
4. **Polling**: when any task on the current page has status `pending` or `processing`, set up a polling interval (`setInterval` inside `useEffect`, every 3-5 seconds) to re-fetch the task list or individual task statuses. Stop polling when no tasks are in-progress.
5. **View detail**: click a row or the "View" action to open the detail Sheet/Dialog.
6. **Image output**: Midjourney completed tasks show an image gallery. Click an image to view it full-size in a lightbox overlay. Action buttons (U1-U4 for upscale, V1-V4 for variation) each submit a new follow-up task via the action endpoint.
7. **Audio output**: Suno completed tasks show an inline audio player. The user can play, pause, seek, and download the audio file.
8. **Retry failed**: click "Retry" on a failed task. Creates a new task with the same input. Original task remains in the list as "failed".
9. **Cancel**: click "Cancel" on a pending/processing task. Status updates to "cancelled".
10. **Empty state**: if no tasks exist, show a centered illustration + "No tasks yet. Create your first task!" with a CTA button.

### 5.7 File Structure

```
app/(dashboard)/
  tasks/
    page.tsx                        ← NEW: task list page
    [id]/
      page.tsx                      ← NEW (optional): full detail page

components/tasks/
  tasks-table.tsx                   ← NEW: DataTable with task columns
  tasks-toolbar.tsx                 ← NEW: type + status filters
  task-status-badge.tsx             ← NEW: status badge with icon + color
  task-detail-sheet.tsx             ← NEW: task detail view (Sheet or Dialog)
  task-output-display.tsx           ← NEW: routes to ImageGallery / AudioPlayer / VideoPlayer
  submit-task-sheet.tsx             ← NEW: task submission form

components/tasks/output/
  image-gallery.tsx                 ← NEW: grid of images with lightbox
  audio-player.tsx                  ← NEW: custom audio player controls
  video-player.tsx                  ← NEW: video player wrapper
  midjourney-actions.tsx            ← NEW: U1-U4, V1-V4 action buttons

hooks/
  use-task-polling.ts               ← NEW: custom hook for polling task status
```

---

## Summary

| Module | Difficulty | Key New Dependencies | Estimated Scope |
|---|---|---|---|
| 1. OAuth Login & Callback | Medium | None | 2-3 components, 1 new route |
| 2. 2FA Setup & Verification | Medium | `qrcode.react` | 6-7 components, multi-step dialog |
| 3. Redemption Code Management | Easy | None | 4-5 components, 1 new route, follows existing CRUD pattern |
| 4. Advanced Dashboard Charts | Medium | `recharts` | 7-8 components, extends existing dashboard |
| 5. Midjourney / Suno Tasks | Hard | None (HTML5 media APIs) | 10+ components, 1-2 new routes, polling logic, media players |

**Recommended implementation order**: Module 3 (easiest, follows existing patterns) > Module 1 (independent OAuth flow) > Module 2 (depends on auth + profile) > Module 4 (visualization layer) > Module 5 (most complex, depends on backend Module 9).
