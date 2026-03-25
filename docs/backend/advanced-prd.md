# Advanced Backend PRD

> 本文件涵蓋 9 個**進階/選修**後端模組，建議在核心功能（Core Modules 1-9）完成後再實作。
> 每個模組標注難度與前置依賴，可按需選擇實作順序。

**技術棧**: FastAPI, SQLModel, PostgreSQL, Alembic, httpx, sse-starlette, APScheduler, pydantic-settings

**參考來源**: [new-api](https://github.com/songquanpeng/new-api) (Go + React LLM API Gateway)

---

## Table of Contents

1. [Module 1: Multi-Provider Relay (Hard)](#module-1-multi-provider-relay)
2. [Module 2: OAuth Integration (Medium)](#module-2-oauth-integration)
3. [Module 3: Passkeys / WebAuthn (Hard)](#module-3-passkeys--webauthn)
4. [Module 4: Two-Factor Authentication (Medium)](#module-4-two-factor-authentication)
5. [Module 5: Redemption Code System (Easy)](#module-5-redemption-code-system)
6. [Module 6: Subscription Billing (Hard)](#module-6-subscription-billing)
7. [Module 7: Background Scheduled Tasks (Medium)](#module-7-background-scheduled-tasks)
8. [Module 8: Advanced Rate Limiting (Medium)](#module-8-advanced-rate-limiting)
9. [Module 9: Midjourney / Suno / Video Generation (Hard)](#module-9-midjourney--suno--video-generation)

---

## Module 1: Multi-Provider Relay

| 項目 | 說明 |
|------|------|
| **難度** | Hard |
| **前置依賴** | Core Module 6 (Relay Engine) |
| **new-api 原始碼** | `relay/channel/claude/`, `relay/channel/gemini/` |

### 1.1 Overview

核心 Relay Engine 只處理 OpenAI 格式的請求/回應。本模組將 BaseAdapter 模式擴展到多個 LLM Provider（Anthropic Claude、Google Gemini 等），每個 Provider 有獨立的 Adapter 負責：

- 請求格式轉換（OpenAI format --> Provider-specific format）
- 回應格式轉換（Provider format --> OpenAI format）
- 串流格式轉換（Provider SSE --> OpenAI SSE chunk format）

### 1.2 Concepts

#### Adapter Pattern（轉接器模式）

**JS/TS 對比**: 就像你在前端用不同的 API client（fetch、axios）但對外暴露相同的 interface 一樣。Adapter pattern 讓不同的 Provider API 都對內呈現統一的介面。

```python
# Python 的抽象基類 = TypeScript 的 abstract class / interface
from abc import ABC, abstractmethod

class BaseAdapter(ABC):
    """所有 Provider adapter 都必須實作這些方法"""

    @abstractmethod
    async def convert_request(self, openai_request: dict) -> dict:
        """將 OpenAI 格式轉成 Provider 格式"""
        ...

    @abstractmethod
    async def convert_response(self, provider_response: dict) -> dict:
        """將 Provider 回應轉成 OpenAI 格式"""
        ...

    @abstractmethod
    async def convert_stream_chunk(self, chunk: str) -> str:
        """將 Provider SSE chunk 轉成 OpenAI chunk 格式"""
        ...
```

```typescript
// TypeScript 對照
interface BaseAdapter {
  convertRequest(openaiRequest: object): Promise<object>;
  convertResponse(providerResponse: object): Promise<object>;
  convertStreamChunk(chunk: string): Promise<string>;
}
```

#### Protocol/Format Conversion（協議轉換）

每個 LLM Provider 的 API 格式不同，Relay Engine 要做的就是**中間翻譯層**：

```
Client (OpenAI format) --> Relay Engine --> Adapter --> Provider API
                                                    <-- Adapter <-- Provider API
Client (OpenAI format) <-- Relay Engine <--
```

### 1.3 Data Models

不需要新的 DB model。利用已有的 `Channel.type` 和 `Channel.model_mapping` 來決定使用哪個 Adapter。

**Channel.type 常數對照**:

| type 值 | Provider |
|---------|----------|
| 1 | OpenAI |
| 14 | Anthropic Claude |
| 24 | Google Gemini |

### 1.4 API Endpoints

無新的 endpoint。所有請求仍走 `/v1/chat/completions`，Relay Engine 根據 channel.type 選擇 Adapter。

### 1.5 Service Layer Logic

#### RelayFormat Dispatcher

```python
# api/relay/__init__.py
from api.relay.openai import OpenAIAdapter
from api.relay.claude import ClaudeAdapter
from api.relay.gemini import GeminiAdapter

ADAPTER_MAP: dict[int, type[BaseAdapter]] = {
    1: OpenAIAdapter,
    14: ClaudeAdapter,
    24: GeminiAdapter,
}

def get_adapter(channel_type: int) -> BaseAdapter:
    adapter_cls = ADAPTER_MAP.get(channel_type)
    if adapter_cls is None:
        raise ValueError(f"Unsupported channel type: {channel_type}")
    return adapter_cls()
```

#### Claude Adapter 核心邏輯

1. **訊息轉換**: OpenAI messages --> Anthropic messages
   - 提取 `system` role message，放到頂層 `system` 參數
   - 將 `assistant` / `user` role 保留
   - `tool_calls` 格式差異：OpenAI 用 `function.name` + `function.arguments`，Anthropic 用 `type: "tool_use"` + `name` + `input`
2. **模型名稱映射**: 透過 `channel.model_mapping` JSON，例如 `{"gpt-4": "claude-sonnet-4-20250514"}`
3. **串流格式轉換**: Anthropic 的 SSE event 類型：
   - `message_start` --> 建立 OpenAI chunk（含 model、id）
   - `content_block_delta` --> 轉為 `choices[0].delta.content`
   - `message_delta` --> 提取 `usage` 資訊
   - `message_stop` --> 發送 `[DONE]`

```python
# api/relay/claude.py — 訊息轉換核心邏輯草稿
class ClaudeAdapter(BaseAdapter):
    async def convert_request(self, openai_req: dict) -> dict:
        messages = openai_req.get("messages", [])

        # 1. 提取 system message
        system_text = ""
        converted_msgs = []
        for msg in messages:
            if msg["role"] == "system":
                system_text = msg["content"]
            else:
                converted_msgs.append({
                    "role": msg["role"],
                    "content": msg["content"],
                })

        # 2. 組裝 Anthropic 格式
        anthropic_req = {
            "model": self._map_model(openai_req["model"]),
            "max_tokens": openai_req.get("max_tokens", 4096),
            "messages": converted_msgs,
        }
        if system_text:
            anthropic_req["system"] = system_text

        return anthropic_req
```

#### Gemini Adapter 核心邏輯

1. **訊息轉換**: OpenAI messages --> Gemini contents
   - `assistant` role --> `model` role
   - `user` role 保留
   - `system` message --> `system_instruction` 參數
2. **工具轉換**: OpenAI `tools` --> Gemini `function_declarations`
3. **串流格式轉換**: Gemini 返回 JSON array chunks --> 逐一轉為 OpenAI SSE chunk

### 1.6 File Structure

```
api/relay/
├── __init__.py          # ADAPTER_MAP + get_adapter()（修改）
├── base.py              # BaseAdapter ABC（修改：新增 convert_stream_chunk）
├── openai.py            # 已有
├── claude.py            # 新增
└── gemini.py            # 新增
```

### 1.7 Difficulty Assessment

| 面向 | 評估 |
|------|------|
| 概念複雜度 | 高 — 需要深入理解三種不同的 API 格式 |
| 串流處理 | 高 — 每個 Provider 的 SSE 格式都不同，需要逐 chunk 轉換 |
| 測試難度 | 中 — 可以用 mock 模擬 Provider 回應 |
| 除錯難度 | 高 — 串流中的格式錯誤很難定位 |

---

## Module 2: OAuth Integration

| 項目 | 說明 |
|------|------|
| **難度** | Medium |
| **前置依賴** | Core Module 2 (Auth) |
| **new-api 原始碼** | `oauth/`, `controller/user.go` |

### 2.1 Overview

讓使用者能用 GitHub、Discord、或通用 OIDC（OpenID Connect）帳號登入/註冊，不需要設定密碼。

### 2.2 Concepts

#### OAuth 2.0 Authorization Code Flow

**JS/TS 對比**: 前端常見的「Login with GitHub」按鈕背後的流程。你在前端只看到 redirect，但後端要處理 code exchange 和 token 管理。

```
使用者點擊「Login with GitHub」
  → 前端 redirect 到 GitHub authorize URL
  → 使用者在 GitHub 授權
  → GitHub redirect 回 callback URL（帶 code 參數）
  → 後端收到 code
  → 後端用 code + client_secret 向 GitHub 換 access_token
  → 後端用 access_token 向 GitHub 取得 user info
  → 後端比對/建立帳號，簽發 JWT
```

```python
# OAuth 2.0 核心流程（概念草稿）
# Step 1: 產生 authorize URL
authorize_url = (
    f"https://github.com/login/oauth/authorize"
    f"?client_id={CLIENT_ID}"
    f"&redirect_uri={REDIRECT_URI}"
    f"&scope=user:email"
    f"&state={random_state}"  # CSRF 防護
)

# Step 2: callback 收到 code 後，exchange for token
async with httpx.AsyncClient() as client:
    resp = await client.post(
        "https://github.com/login/oauth/access_token",
        json={
            "client_id": CLIENT_ID,
            "client_secret": CLIENT_SECRET,
            "code": code,
        },
        headers={"Accept": "application/json"},
    )
    access_token = resp.json()["access_token"]

# Step 3: 用 token 取得 user info
    user_resp = await client.get(
        "https://api.github.com/user",
        headers={"Authorization": f"Bearer {access_token}"},
    )
    github_user = user_resp.json()
```

### 2.3 Data Models

**User 表擴展** — 新增 OAuth ID 欄位：

| 欄位 | 型別 | 約束 | 說明 |
|------|------|------|------|
| github_id | String | UNIQUE, INDEX, nullable | GitHub OAuth user ID |
| discord_id | String | UNIQUE, INDEX, nullable | Discord OAuth user ID |
| oidc_id | String | UNIQUE, INDEX, nullable | Generic OIDC subject ID |

```python
# api/models/user.py — 新增欄位
class User(SQLModel, table=True):
    # ... 既有欄位 ...
    github_id: str | None = Field(default=None, unique=True, index=True)
    discord_id: str | None = Field(default=None, unique=True, index=True)
    oidc_id: str | None = Field(default=None, unique=True, index=True)
```

> Alembic migration: `alembic revision --autogenerate -m "add oauth id columns to user"`

### 2.4 API Endpoints

詳見 `docs/api/advanced-api.md` Section 2。

| Method | Path | 說明 |
|--------|------|------|
| GET | `/api/oauth/{provider}/authorize` | 回傳 redirect URL |
| GET | `/api/oauth/{provider}/callback` | 處理 OAuth callback |
| POST | `/api/oauth/{provider}/bind` | 綁定 OAuth 到現有帳號 |
| DELETE | `/api/oauth/{provider}/unbind` | 解除綁定 |

### 2.5 Service Layer Logic

#### OAuthProvider 抽象

```python
# api/services/oauth.py
from abc import ABC, abstractmethod

class OAuthProvider(ABC):
    @abstractmethod
    def get_authorize_url(self, state: str) -> str: ...

    @abstractmethod
    async def exchange_code(self, code: str) -> str: ...  # returns access_token

    @abstractmethod
    async def get_user_info(self, access_token: str) -> OAuthUserInfo: ...

class GitHubOAuth(OAuthProvider):
    def get_authorize_url(self, state: str) -> str:
        return (
            f"https://github.com/login/oauth/authorize"
            f"?client_id={self.client_id}&state={state}"
            f"&redirect_uri={self.redirect_uri}&scope=user:email"
        )
    # ... exchange_code, get_user_info 實作

class DiscordOAuth(OAuthProvider): ...
class OIDCProvider(OAuthProvider): ...
```

#### Account Binding 邏輯

```
OAuth callback 收到 user info:
  1. 查詢 DB: 是否已有帳號綁定此 OAuth ID？
     ├─ 是 → 直接登入，簽發 JWT
     └─ 否 → 檢查使用者是否已登入（帶 JWT）
              ├─ 是 → 綁定 OAuth ID 到現有帳號
              └─ 否 → 建立新帳號（自動產生 username）+ 簽發 JWT
```

### 2.6 File Structure

```
api/
├── models/user.py               # 修改：新增 github_id, discord_id, oidc_id
├── schemas/oauth.py             # 新增：OAuthUserInfo, OAuthCallbackResponse
├── routers/oauth.py             # 新增：OAuth 路由
├── services/oauth.py            # 新增：OAuthProvider, GitHubOAuth, DiscordOAuth, OIDCProvider
└── config.py                    # 修改：新增 OAuth 相關環境變數
```

**config.py 新增設定**:

```python
class Settings(BaseSettings):
    # ... 既有設定 ...

    # OAuth — GitHub
    github_client_id: str = ""
    github_client_secret: str = ""

    # OAuth — Discord
    discord_client_id: str = ""
    discord_client_secret: str = ""

    # OAuth — OIDC (generic)
    oidc_issuer_url: str = ""        # e.g. https://accounts.google.com
    oidc_client_id: str = ""
    oidc_client_secret: str = ""
```

### 2.7 Difficulty Assessment

| 面向 | 評估 |
|------|------|
| 概念複雜度 | 中 — OAuth 2.0 flow 是標準協議，文件齊全 |
| 實作複雜度 | 中 — 主要是 HTTP 呼叫 + 資料庫操作 |
| 安全注意 | 高 — state 參數防 CSRF、secret 不可洩漏、redirect_uri 白名單 |

---

## Module 3: Passkeys / WebAuthn

| 項目 | 說明 |
|------|------|
| **難度** | Hard |
| **前置依賴** | Core Module 2 (Auth) |
| **new-api 原始碼** | `model/passkey.go` |

### 3.1 Overview

WebAuthn（Web Authentication）讓使用者用裝置的生物辨識（Touch ID、Face ID）或硬體安全金鑰登入，取代傳統密碼。使用 `py_webauthn` 函式庫實作。

### 3.2 Concepts

#### WebAuthn Challenge-Response

**JS/TS 對比**: 前端有 `navigator.credentials.create()` 和 `navigator.credentials.get()` 這兩個瀏覽器 API，但後端要負責產生 challenge、驗證 response、儲存公鑰。

```
[註冊流程]
1. 後端產生 registration challenge（隨機 bytes）
2. 前端呼叫 navigator.credentials.create({ publicKey: options })
3. 使用者觸摸 Touch ID / 插入安全金鑰
4. 瀏覽器回傳 credential（包含公鑰）
5. 後端驗證 credential + 儲存公鑰到 DB

[登入流程]
1. 後端產生 authentication challenge
2. 前端呼叫 navigator.credentials.get({ publicKey: options })
3. 使用者觸摸 Touch ID
4. 瀏覽器用私鑰簽署 challenge
5. 後端用儲存的公鑰驗證簽章 → 簽發 JWT
```

### 3.3 Data Models

**新增 PasskeyCredential 表**:

| 欄位 | 型別 | 約束 | 說明 |
|------|------|------|------|
| id | Integer | PK, AUTO_INCREMENT | |
| user_id | Integer | FK→User.id, INDEX | 所屬使用者 |
| credential_id | LargeBinary | UNIQUE | WebAuthn credential ID (bytes) |
| public_key | LargeBinary | NOT NULL | COSE 格式公鑰 (bytes) |
| sign_count | Integer | DEFAULT 0 | 簽章計數器（防重放攻擊） |
| name | String | NOT NULL | 使用者自訂名稱（e.g. "MacBook Touch ID"） |
| created_at | BigInteger | | 建立時間戳 |

```python
# api/models/passkey.py
class PasskeyCredential(SQLModel, table=True):
    __tablename__ = "passkey_credentials"

    id: int | None = Field(default=None, primary_key=True)
    user_id: int = Field(foreign_key="user.id", index=True)
    credential_id: bytes = Field(sa_column=Column(LargeBinary, unique=True))
    public_key: bytes = Field(sa_column=Column(LargeBinary, nullable=False))
    sign_count: int = Field(default=0)
    name: str
    created_at: int = Field(default_factory=lambda: int(time.time()))
```

### 3.4 API Endpoints

詳見 `docs/api/advanced-api.md` Section 3。

| Method | Path | 說明 |
|--------|------|------|
| POST | `/api/user/passkey/register/begin` | 產生 registration options |
| POST | `/api/user/passkey/register/complete` | 驗證並儲存 credential |
| POST | `/api/user/passkey/auth/begin` | 產生 authentication options |
| POST | `/api/user/passkey/auth/complete` | 驗證簽章，簽發 JWT |
| GET | `/api/user/passkeys` | 列出使用者的所有 passkeys |
| DELETE | `/api/user/passkey/{id}` | 刪除 passkey |

### 3.5 Service Layer Logic

```python
# api/services/passkey.py — 概念草稿
from webauthn import (
    generate_registration_options,
    verify_registration_response,
    generate_authentication_options,
    verify_authentication_response,
)
from webauthn.helpers.structs import (
    RegistrationCredential,
    AuthenticationCredential,
)

RP_ID = "localhost"      # Relying Party ID（production 用域名）
RP_NAME = "Any-Runner"
ORIGIN = "http://localhost:3000"

async def begin_registration(user: User) -> dict:
    """產生 registration options，存 challenge 到 session/cache"""
    options = generate_registration_options(
        rp_id=RP_ID,
        rp_name=RP_NAME,
        user_id=str(user.id).encode(),
        user_name=user.username,
        user_display_name=user.display_name or user.username,
    )
    # 暫存 challenge（可用 in-memory cache / Redis）
    challenge_store[user.id] = options.challenge
    return options

async def complete_registration(
    user: User,
    credential: RegistrationCredential,
    name: str,
) -> PasskeyCredential:
    """驗證 registration response，儲存公鑰"""
    challenge = challenge_store.pop(user.id)
    verification = verify_registration_response(
        credential=credential,
        expected_challenge=challenge,
        expected_rp_id=RP_ID,
        expected_origin=ORIGIN,
    )
    # 儲存到 DB
    passkey = PasskeyCredential(
        user_id=user.id,
        credential_id=verification.credential_id,
        public_key=verification.credential_public_key,
        sign_count=verification.sign_count,
        name=name,
    )
    return passkey
```

### 3.6 File Structure

```
api/
├── models/passkey.py            # 新增：PasskeyCredential model
├── schemas/passkey.py           # 新增：registration/auth request/response schemas
├── routers/passkey.py           # 新增：Passkey 路由
└── services/passkey.py          # 新增：WebAuthn 註冊/驗證邏輯
```

**新增依賴**: `uv add py-webauthn`

### 3.7 Difficulty Assessment

| 面向 | 評估 |
|------|------|
| 概念複雜度 | 高 — WebAuthn 規格複雜，涉及密碼學概念 |
| 前後端整合 | 高 — 前端需要配合 navigator.credentials API |
| 函式庫支援 | 中 — py_webauthn 封裝了大部分複雜度 |
| 測試難度 | 高 — 需要模擬瀏覽器 credential API |

---

## Module 4: Two-Factor Authentication

| 項目 | 說明 |
|------|------|
| **難度** | Medium |
| **前置依賴** | Core Module 2 (Auth) |
| **new-api 原始碼** | `controller/user.go` (2FA sections) |

### 4.1 Overview

TOTP（Time-based One-Time Password）二步驟驗證。使用者用 Google Authenticator / Authy 等 app 掃描 QR code，登入時除了密碼還需輸入 6 位數動態驗證碼。

### 4.2 Concepts

#### TOTP 運作原理

**JS/TS 對比**: 你在前端表單加一個 input field 收驗證碼，但「驗證碼怎麼產生」和「怎麼驗證」是後端的事。

```
TOTP 的核心公式：
  OTP = HMAC-SHA1(secret, floor(current_time / 30)) 取後 6 位

每 30 秒換一次驗證碼。因為 server 和 authenticator app 用同一個 secret + 同一個時間，
所以兩邊會產生一樣的驗證碼。
```

#### 啟用流程

```
1. 使用者點擊「啟用 2FA」
2. 後端產生隨機 secret（base32 字串，e.g. "JBSWY3DPEHPK3PXP"）
3. 後端用 secret 產生 otpauth:// URI → 轉成 QR code image
4. 使用者用 authenticator app 掃描 QR code
5. 使用者輸入 app 顯示的 6 位數驗證碼
6. 後端驗證驗證碼正確 → 儲存 secret 到 DB + 產生 backup codes
```

#### 登入流程（啟用 2FA 後）

```
1. 使用者輸入帳號密碼 → 後端驗證密碼
2. 後端檢查該使用者是否啟用 2FA
   ├─ 否 → 直接簽發 JWT
   └─ 是 → 回傳 requires_2fa: true + 暫時 token
3. 前端顯示 TOTP 輸入欄位
4. 使用者輸入 6 位數驗證碼（或 backup code）
5. 後端驗證 → 簽發正式 JWT
```

### 4.3 Data Models

**新增 TwoFA 表**:

| 欄位 | 型別 | 約束 | 說明 |
|------|------|------|------|
| id | Integer | PK | |
| user_id | Integer | FK→User.id, UNIQUE | 一個使用者只有一筆 |
| secret | String | NOT NULL | TOTP secret (base32) |
| enabled | Boolean | DEFAULT false | 是否已啟用 |
| created_at | BigInteger | | 建立時間戳 |

**新增 TwoFABackupCode 表**:

| 欄位 | 型別 | 約束 | 說明 |
|------|------|------|------|
| id | Integer | PK | |
| user_id | Integer | FK→User.id, INDEX | |
| code | String(16) | NOT NULL | 8 位數 backup code |
| used | Boolean | DEFAULT false | 是否已使用 |

```python
# api/models/two_fa.py
class TwoFA(SQLModel, table=True):
    __tablename__ = "two_fa"

    id: int | None = Field(default=None, primary_key=True)
    user_id: int = Field(foreign_key="user.id", unique=True)
    secret: str  # base32 encoded TOTP secret
    enabled: bool = Field(default=False)
    created_at: int = Field(default_factory=lambda: int(time.time()))

class TwoFABackupCode(SQLModel, table=True):
    __tablename__ = "two_fa_backup_codes"

    id: int | None = Field(default=None, primary_key=True)
    user_id: int = Field(foreign_key="user.id", index=True)
    code: str  # 8-digit backup code
    used: bool = Field(default=False)
```

### 4.4 API Endpoints

詳見 `docs/api/advanced-api.md` Section 4。

| Method | Path | 說明 |
|--------|------|------|
| POST | `/api/user/2fa/setup` | 產生 secret + QR code URI |
| POST | `/api/user/2fa/verify` | 驗證首次 code，正式啟用 |
| POST | `/api/user/2fa/disable` | 停用 2FA |
| POST | `/api/user/2fa/validate` | 登入時驗證 TOTP code |

### 4.5 Service Layer Logic

```python
# api/services/two_fa.py — 概念草稿
import pyotp
import secrets

def generate_secret() -> str:
    """產生 TOTP secret"""
    return pyotp.random_base32()

def get_qr_uri(secret: str, username: str) -> str:
    """產生 otpauth:// URI，前端轉成 QR code 顯示"""
    totp = pyotp.TOTP(secret)
    return totp.provisioning_uri(name=username, issuer_name="Any-Runner")

def verify_code(secret: str, code: str) -> bool:
    """驗證 TOTP code（容許前後 30 秒的時間偏差）"""
    totp = pyotp.TOTP(secret)
    return totp.verify(code, valid_window=1)

def generate_backup_codes(count: int = 10) -> list[str]:
    """產生 backup codes（每個 8 位數字）"""
    return [f"{secrets.randbelow(100_000_000):08d}" for _ in range(count)]

async def validate_backup_code(user_id: int, code: str, session) -> bool:
    """驗證 backup code，驗證成功後標記為已使用"""
    stmt = select(TwoFABackupCode).where(
        TwoFABackupCode.user_id == user_id,
        TwoFABackupCode.code == code,
        TwoFABackupCode.used == False,
    )
    backup = (await session.execute(stmt)).scalar_one_or_none()
    if backup is None:
        return False
    backup.used = True
    session.add(backup)
    await session.commit()
    return True
```

### 4.6 File Structure

```
api/
├── models/two_fa.py             # 新增：TwoFA, TwoFABackupCode models
├── schemas/two_fa.py            # 新增：SetupResponse, VerifyRequest 等
├── routers/two_fa.py            # 新增：2FA 路由
├── services/two_fa.py           # 新增：TOTP 產生/驗證邏輯
└── services/auth.py             # 修改：login flow 加入 2FA 檢查
```

**新增依賴**: `uv add pyotp`

### 4.7 Difficulty Assessment

| 面向 | 評估 |
|------|------|
| 概念複雜度 | 中 — TOTP 原理簡單，pyotp 封裝良好 |
| 實作複雜度 | 中 — 主要挑戰在 login flow 的分支處理 |
| 安全注意 | 高 — secret 必須加密儲存、backup codes 只顯示一次 |

---

## Module 5: Redemption Code System

| 項目 | 說明 |
|------|------|
| **難度** | Easy |
| **前置依賴** | Core Module 3 (User Management) |
| **new-api 原始碼** | `controller/redemption.go`, `model/redemption.go` |

### 5.1 Overview

管理員建立兌換碼，使用者輸入兌換碼獲得額度。Redemption model 已在核心 schema 中定義，本模組實作 CRUD 和兌換邏輯。

### 5.2 Concepts

#### State Machine Pattern（狀態機）

**JS/TS 對比**: 就像前端 UI 元件的狀態管理（idle → loading → success/error），每個兌換碼有明確的狀態轉換規則。

```
Redemption 狀態流轉：
  ┌─────────┐     兌換      ┌──────────┐
  │ enabled │ ──────────→  │ redeemed │
  │  (1)    │              │   (2)    │
  └────┬────┘              └──────────┘
       │ 過期
       ▼
  ┌──────────┐
  │ expired  │
  │   (3)    │
  └──────────┘

規則：
- 只有 status=1 (enabled) 且未過期的碼可以兌換
- 兌換後 status=2，記錄 used_user_id 和 redeemed_time
- 過期時間到了 status=3（由排程任務或兌換時檢查）
```

### 5.3 Data Models

使用已定義的 `Redemption` model（見 `docs/00-overview/system-architecture.md`），不需新增表。

### 5.4 API Endpoints

詳見 `docs/api/advanced-api.md` Section 5。

| Method | Path | Auth | 說明 |
|--------|------|------|------|
| GET | `/api/redemption/` | Admin | 列出兌換碼（分頁） |
| POST | `/api/redemption/` | Admin | 建立兌換碼（單筆或批次） |
| DELETE | `/api/redemption/{id}` | Admin | 刪除兌換碼 |
| POST | `/api/redemption/redeem` | User | 兌換（輸入 code） |

### 5.5 Service Layer Logic

#### 建立兌換碼

```python
# api/services/redemption.py
import secrets
import string

def generate_redemption_key(length: int = 32) -> str:
    """產生隨機兌換碼（32 位英數字）"""
    alphabet = string.ascii_letters + string.digits
    return "".join(secrets.choice(alphabet) for _ in range(length))

async def create_batch(
    session: AsyncSession,
    user_id: int,           # 建立者（admin）
    quota: int,             # 每個碼的額度
    count: int,             # 批次數量
    name: str = "",
    expired_time: int = 0,  # 0 = 永不過期
) -> list[Redemption]:
    """批次建立兌換碼"""
    codes = []
    for _ in range(count):
        redemption = Redemption(
            user_id=user_id,
            key=generate_redemption_key(),
            status=1,
            quota=quota,
            name=name,
            created_time=int(time.time()),
            expired_time=expired_time,
        )
        session.add(redemption)
        codes.append(redemption)
    await session.commit()
    return codes
```

#### 兌換邏輯

```python
async def redeem(
    session: AsyncSession,
    user_id: int,
    key: str,
) -> int:
    """
    兌換流程：
    1. 查詢 code
    2. 驗證狀態（enabled）+ 未過期
    3. 加額度到使用者
    4. 更新 code 狀態
    回傳獲得的額度
    """
    redemption = await session.exec(
        select(Redemption).where(Redemption.key == key)
    )
    redemption = redemption.one_or_none()

    if redemption is None:
        raise HTTPException(404, "Redemption code not found")
    if redemption.status != 1:
        raise HTTPException(400, "Code already used or expired")
    if redemption.expired_time > 0 and redemption.expired_time < int(time.time()):
        redemption.status = 3  # 標記過期
        await session.commit()
        raise HTTPException(400, "Code has expired")

    # 加額度到使用者
    user = await session.get(User, user_id)
    user.quota += redemption.quota

    # 更新兌換碼狀態
    redemption.status = 2
    redemption.used_user_id = user_id
    redemption.redeemed_time = int(time.time())

    session.add(user)
    session.add(redemption)
    await session.commit()

    return redemption.quota
```

### 5.6 File Structure

```
api/
├── models/redemption.py         # 已有
├── schemas/redemption.py        # 新增：CreateRequest (含 count), RedeemRequest
├── routers/redemption.py        # 新增：Redemption 路由
└── services/redemption.py       # 新增：generate, create_batch, redeem
```

### 5.7 Difficulty Assessment

| 面向 | 評估 |
|------|------|
| 概念複雜度 | 低 — 標準 CRUD + 簡單狀態轉換 |
| 實作複雜度 | 低 — Model 已定義，只需寫 service + router |
| 注意事項 | 確保兌換操作的原子性（避免同一碼被重複兌換） |

---

## Module 6: Subscription Billing

| 項目 | 說明 |
|------|------|
| **難度** | Hard |
| **前置依賴** | Core Module 7 (Billing) |
| **new-api 原始碼** | `model/subscription.go`, `controller/subscription.go` |

### 6.1 Overview

實作訂閱制：管理員建立訂閱方案（月繳/年繳），使用者購買方案後自動獲得對應額度，到期後需續訂。可整合 Stripe 等支付閘道。

### 6.2 Concepts

#### Subscription Lifecycle（訂閱生命週期）

**JS/TS 對比**: 像前端 SaaS 應用的 pricing page 背後的邏輯。你在前端顯示方案卡片，但「建立訂單 → 支付 → 啟用 → 到期」的完整生命週期由後端管理。

```
使用者選擇方案
  → 建立 SubscriptionOrder (status=pending)
  → 導向支付頁面 / 呼叫支付 API
  → 支付成功 callback
  → Order status → paid
  → 建立 UserSubscription (status=active, 計算 end_time)
  → 分配額度到 user.quota
  → ...時間經過...
  → 到期檢查（排程任務）
    ├─ auto_renew=true → 自動建立新 Order → 扣款
    └─ auto_renew=false → UserSubscription status → expired
```

#### Recurring Billing Pattern

```
                    ┌──────────────────────────────────────────┐
                    │          Subscription Lifecycle          │
                    │                                          │
  ┌─────────┐  pay ┌────────┐ activate ┌────────┐   expire   │
  │ pending │─────→│  paid  │─────────→│ active │──────────→ expired
  └─────────┘      └────────┘          └───┬────┘            │
       │                                   │                  │
       │ cancel                            │ auto_renew       │
       ▼                                   ▼                  │
  ┌───────────┐                     ┌────────────┐            │
  │ cancelled │                     │ new order  │────────────┘
  └───────────┘                     │  (pending) │
                                    └────────────┘
```

### 6.3 Data Models

**新增 SubscriptionPlan 表**:

| 欄位 | 型別 | 約束 | 說明 |
|------|------|------|------|
| id | Integer | PK | |
| name | String | NOT NULL | 方案名稱 |
| description | Text | | 方案描述 |
| price | Float | NOT NULL | 價格 (USD) |
| quota | Integer | NOT NULL | 包含的額度 |
| duration_days | Integer | NOT NULL | 有效天數（30=月繳, 365=年繳） |
| features | Text | | JSON: 方案特色列表 |
| status | Integer | DEFAULT 1 | 1=上架, 2=下架 |
| created_at | BigInteger | | 建立時間戳 |

**新增 SubscriptionOrder 表**:

| 欄位 | 型別 | 約束 | 說明 |
|------|------|------|------|
| id | Integer | PK | |
| user_id | Integer | FK→User.id, INDEX | |
| plan_id | Integer | FK→SubscriptionPlan.id | |
| amount | Float | NOT NULL | 實付金額 |
| status | String | DEFAULT 'pending' | pending / paid / cancelled / refunded |
| payment_method | String | | stripe / manual |
| payment_id | String | | 第三方支付 ID（e.g. Stripe PaymentIntent ID） |
| created_at | BigInteger | | |
| paid_at | BigInteger | | 付款時間 |

**新增 UserSubscription 表**:

| 欄位 | 型別 | 約束 | 說明 |
|------|------|------|------|
| id | Integer | PK | |
| user_id | Integer | FK→User.id, INDEX | |
| plan_id | Integer | FK→SubscriptionPlan.id | |
| order_id | Integer | FK→SubscriptionOrder.id | |
| start_time | BigInteger | NOT NULL | 生效時間 |
| end_time | BigInteger | NOT NULL | 到期時間 |
| auto_renew | Boolean | DEFAULT false | 自動續訂 |
| status | String | DEFAULT 'active' | active / expired / cancelled |

```python
# api/models/subscription.py
class SubscriptionPlan(SQLModel, table=True):
    __tablename__ = "subscription_plans"

    id: int | None = Field(default=None, primary_key=True)
    name: str
    description: str = ""
    price: float
    quota: int
    duration_days: int
    features: str = "[]"  # JSON array
    status: int = Field(default=1)
    created_at: int = Field(default_factory=lambda: int(time.time()))

class SubscriptionOrder(SQLModel, table=True):
    __tablename__ = "subscription_orders"

    id: int | None = Field(default=None, primary_key=True)
    user_id: int = Field(foreign_key="user.id", index=True)
    plan_id: int = Field(foreign_key="subscription_plans.id")
    amount: float
    status: str = Field(default="pending")
    payment_method: str = ""
    payment_id: str = ""
    created_at: int = Field(default_factory=lambda: int(time.time()))
    paid_at: int | None = None

class UserSubscription(SQLModel, table=True):
    __tablename__ = "user_subscriptions"

    id: int | None = Field(default=None, primary_key=True)
    user_id: int = Field(foreign_key="user.id", index=True)
    plan_id: int = Field(foreign_key="subscription_plans.id")
    order_id: int = Field(foreign_key="subscription_orders.id")
    start_time: int
    end_time: int
    auto_renew: bool = Field(default=False)
    status: str = Field(default="active")
```

### 6.4 API Endpoints

詳見 `docs/api/advanced-api.md` Section 6。

| Method | Path | Auth | 說明 |
|--------|------|------|------|
| GET | `/api/subscription/plans` | Public | 列出上架方案 |
| POST | `/api/subscription/plans` | Admin | 建立方案 |
| PUT | `/api/subscription/plans/{id}` | Admin | 更新方案 |
| POST | `/api/subscription/subscribe` | User | 建立訂閱訂單 |
| POST | `/api/subscription/webhook` | — | 支付 callback |
| GET | `/api/subscription/my` | User | 查詢我的訂閱 |
| POST | `/api/subscription/cancel` | User | 取消自動續訂 |

### 6.5 Service Layer Logic

```python
# api/services/subscription.py — 核心邏輯草稿
import time

async def create_order(
    session: AsyncSession,
    user_id: int,
    plan_id: int,
    payment_method: str = "stripe",
) -> SubscriptionOrder:
    """建立訂閱訂單"""
    plan = await session.get(SubscriptionPlan, plan_id)
    if plan is None or plan.status != 1:
        raise HTTPException(404, "Plan not found or not available")

    order = SubscriptionOrder(
        user_id=user_id,
        plan_id=plan.id,
        amount=plan.price,
        payment_method=payment_method,
    )
    session.add(order)
    await session.commit()
    return order

async def activate_subscription(
    session: AsyncSession,
    order_id: int,
) -> UserSubscription:
    """
    支付成功後啟用訂閱：
    1. 更新 order status
    2. 建立 UserSubscription
    3. 分配額度到使用者
    """
    order = await session.get(SubscriptionOrder, order_id)
    order.status = "paid"
    order.paid_at = int(time.time())

    plan = await session.get(SubscriptionPlan, order.plan_id)

    now = int(time.time())
    subscription = UserSubscription(
        user_id=order.user_id,
        plan_id=plan.id,
        order_id=order.id,
        start_time=now,
        end_time=now + plan.duration_days * 86400,
    )

    # 分配額度
    user = await session.get(User, order.user_id)
    user.quota += plan.quota

    session.add_all([order, subscription, user])
    await session.commit()
    return subscription

async def check_expired_subscriptions(session: AsyncSession):
    """排程任務：檢查並標記過期訂閱"""
    now = int(time.time())
    stmt = select(UserSubscription).where(
        UserSubscription.status == "active",
        UserSubscription.end_time < now,
    )
    expired = (await session.execute(stmt)).scalars().all()
    for sub in expired:
        if sub.auto_renew:
            # 自動續訂：建立新 order
            await create_order(session, sub.user_id, sub.plan_id)
        else:
            sub.status = "expired"
            session.add(sub)
    await session.commit()
```

### 6.6 File Structure

```
api/
├── models/subscription.py       # 新增：SubscriptionPlan, SubscriptionOrder, UserSubscription
├── schemas/subscription.py      # 新增：PlanCreate, OrderResponse, SubscriptionResponse
├── routers/subscription.py      # 新增：Subscription 路由
├── services/subscription.py     # 新增：訂閱業務邏輯
└── services/payment.py          # 新增：支付閘道整合（Stripe）
```

**新增依賴**: `uv add stripe`（如果用 Stripe）

### 6.7 Difficulty Assessment

| 面向 | 評估 |
|------|------|
| 概念複雜度 | 高 — 訂閱生命週期管理、支付整合 |
| 實作複雜度 | 高 — 多表關聯、狀態機、webhook 處理 |
| 金流安全 | 極高 — 涉及真實金錢，需要嚴格的冪等性和錯誤處理 |
| 測試難度 | 高 — 需要 Stripe test mode + webhook 模擬 |

---

## Module 7: Background Scheduled Tasks

| 項目 | 說明 |
|------|------|
| **難度** | Medium |
| **前置依賴** | Core Modules 4 (Channel), 7 (Billing), 8 (Logging) |
| **new-api 原始碼** | `main.go` (goroutine initialization) |

### 7.1 Overview

使用 APScheduler (AsyncIOScheduler) 執行定時背景任務，替代 new-api 中的 Go goroutine + ticker 模式。

### 7.2 Concepts

#### Task Scheduling（任務排程）

**JS/TS 對比**: 前端有 `setInterval()` 做定時執行，但那只在瀏覽器開著時有效。後端排程器是在 server 背景持續執行的 `setInterval`，即使沒有使用者請求也會觸發。

```typescript
// 前端：setInterval（概念對照）
setInterval(() => {
  checkExpiredTokens();
}, 60 * 60 * 1000); // 每小時
```

```python
# 後端：APScheduler（實際做法）
from apscheduler.schedulers.asyncio import AsyncIOScheduler
from apscheduler.triggers.interval import IntervalTrigger

scheduler = AsyncIOScheduler()

# 等同於 setInterval，但功能更強（cron 語法、錯過執行的補償等）
scheduler.add_job(
    check_expired_tokens,
    trigger=IntervalTrigger(hours=1),
    id="check_expired_tokens",
)
```

#### Cron vs Interval

| 類型 | 說明 | 範例 |
|------|------|------|
| **Interval** | 每隔 N 時間執行一次 | 每 5 分鐘同步額度 |
| **Cron** | 在特定時間點執行 | 每天凌晨 3:00 清理日誌 |

### 7.3 Data Models

不需要新的 DB model。排程任務操作的都是既有的表（Channel、User、Token、Log）。

### 7.4 Tasks to Implement

#### Task 1: Channel Auto-Test

| 項目 | 說明 |
|------|------|
| 觸發間隔 | 1 小時 |
| 邏輯 | 對所有 `status=1` 的 Channel 發送測試請求，回應失敗的標記 `status=3`（自動停用） |

```python
async def task_channel_auto_test():
    """定期測試所有啟用的 Channel"""
    async with get_session_context() as session:
        channels = await session.exec(
            select(Channel).where(Channel.status == 1)
        )
        for channel in channels:
            try:
                # 發送簡單的 chat completion 測試
                adapter = get_adapter(channel.type)
                test_req = {
                    "model": channel.models.split(",")[0],
                    "messages": [{"role": "user", "content": "hi"}],
                    "max_tokens": 5,
                }
                async with httpx.AsyncClient(timeout=30) as client:
                    resp = await client.post(
                        f"{channel.base_url}/chat/completions",
                        json=await adapter.convert_request(test_req),
                        headers={"Authorization": f"Bearer {channel.key}"},
                    )
                    resp.raise_for_status()
                # 更新測試時間和回應時間
                channel.test_time = int(time.time())
                channel.response_time = int(resp.elapsed.total_seconds() * 1000)
            except Exception:
                if channel.auto_ban == 1:
                    channel.status = 3  # 自動停用
            session.add(channel)
        await session.commit()
```

#### Task 2: Balance Refresh

| 項目 | 說明 |
|------|------|
| 觸發間隔 | 6 小時 |
| 邏輯 | 查詢各 Channel 上游 API 的餘額，更新 `Channel.balance` |

#### Task 3: Quota Sync

| 項目 | 說明 |
|------|------|
| 觸發間隔 | 5 分鐘 |
| 邏輯 | 批次同步 pending 的額度異動（如果使用了非同步額度扣減） |

#### Task 4: Log Cleanup

| 項目 | 說明 |
|------|------|
| 觸發間隔 | 每天 (cron: 03:00) |
| 邏輯 | 刪除或歸檔超過保留期限的 Log 記錄 |

```python
async def task_log_cleanup():
    """清理超過保留期限的日誌"""
    retention_days = settings.log_retention_days  # 預設 90 天
    cutoff = int(time.time()) - retention_days * 86400
    async with get_session_context() as session:
        stmt = delete(Log).where(Log.created_at < cutoff)
        await session.execute(stmt)
        await session.commit()
```

#### Task 5: Token Expiry Check

| 項目 | 說明 |
|------|------|
| 觸發間隔 | 1 小時 |
| 邏輯 | 檢查 `expired_time` 已過的 Token，標記 `status=4`（過期） |

```python
async def task_check_expired_tokens():
    """標記過期的 Token"""
    now = int(time.time())
    async with get_session_context() as session:
        stmt = (
            update(Token)
            .where(
                Token.status == 1,
                Token.expired_time > 0,    # -1 表示永不過期
                Token.expired_time < now,
            )
            .values(status=4)
        )
        await session.execute(stmt)
        await session.commit()
```

### 7.5 Service Layer Logic

#### Scheduler 初始化

```python
# api/services/scheduler.py
from apscheduler.schedulers.asyncio import AsyncIOScheduler
from apscheduler.triggers.interval import IntervalTrigger
from apscheduler.triggers.cron import CronTrigger

scheduler = AsyncIOScheduler()

def init_scheduler():
    """在 FastAPI startup event 中呼叫"""
    scheduler.add_job(
        task_channel_auto_test,
        trigger=IntervalTrigger(hours=1),
        id="channel_auto_test",
        name="Channel auto-test",
    )
    scheduler.add_job(
        task_balance_refresh,
        trigger=IntervalTrigger(hours=6),
        id="balance_refresh",
        name="Balance refresh",
    )
    scheduler.add_job(
        task_quota_sync,
        trigger=IntervalTrigger(minutes=5),
        id="quota_sync",
        name="Quota sync",
    )
    scheduler.add_job(
        task_log_cleanup,
        trigger=CronTrigger(hour=3, minute=0),
        id="log_cleanup",
        name="Log cleanup",
    )
    scheduler.add_job(
        task_check_expired_tokens,
        trigger=IntervalTrigger(hours=1),
        id="token_expiry_check",
        name="Token expiry check",
    )
    scheduler.start()

def shutdown_scheduler():
    """在 FastAPI shutdown event 中呼叫"""
    scheduler.shutdown(wait=False)
```

#### FastAPI Lifespan 整合

```python
# api/main.py
from contextlib import asynccontextmanager

@asynccontextmanager
async def lifespan(app: FastAPI):
    # startup
    init_scheduler()
    yield
    # shutdown
    shutdown_scheduler()

app = FastAPI(lifespan=lifespan)
```

### 7.6 File Structure

```
api/
├── main.py                      # 修改：加入 lifespan（scheduler init/shutdown）
├── config.py                    # 修改：新增 scheduler 相關設定
├── services/scheduler.py        # 新增：scheduler 初始化 + 所有 task 函式
└── services/channel.py          # 修改：新增 test_channel() 輔助函式
```

**config.py 新增設定**:

```python
class Settings(BaseSettings):
    # ... 既有設定 ...

    # Scheduler
    channel_test_interval_hours: int = 1
    balance_refresh_interval_hours: int = 6
    quota_sync_interval_minutes: int = 5
    log_retention_days: int = 90
    token_expiry_check_interval_hours: int = 1
```

### 7.7 Difficulty Assessment

| 面向 | 評估 |
|------|------|
| 概念複雜度 | 中 — 排程概念直觀，APScheduler API 簡單 |
| 實作複雜度 | 中 — 每個 task 邏輯獨立且不複雜 |
| 注意事項 | 確保 task 內正確管理 DB session lifecycle，避免 connection leak |

---

## Module 8: Advanced Rate Limiting

| 項目 | 說明 |
|------|------|
| **難度** | Medium |
| **前置依賴** | Core Module 2 (Auth middleware) |
| **new-api 原始碼** | `middleware/rate_limit.go` |

### 8.1 Overview

在核心的全域速率限制之上，加入 **per-model** 粒度的限制：每個使用者/Token 對每個模型有獨立的請求頻率上限。

### 8.2 Concepts

#### Rate Limiting 演算法

**JS/TS 對比**: 前端做 debounce/throttle 是在 client 端限制觸發頻率。Rate limiting 是在 server 端限制請求頻率，超過限制的請求會收到 HTTP 429 回應。

##### Sliding Window Counter（滑動視窗計數器）

```
假設限制：每分鐘最多 10 次請求

  時間軸 →
  |--- 前一個視窗 (已 8 次) ---|--- 當前視窗 (已 3 次) ---|
  |__________________________|__________|_______________|
  T-60s                      T-20s      T（現在）       T+40s

  滑動視窗估算 = 前視窗 * 重疊比例 + 當前視窗
               = 8 * (20/60) + 3
               = 2.67 + 3
               = 5.67 → 未超過 10，允許請求

比固定視窗更平滑，避免在視窗邊界爆量。
```

##### Token Bucket vs Sliding Window

| 演算法 | 特點 | 適用場景 |
|--------|------|----------|
| **Token Bucket** | 允許短時間的突發（burst），桶中有 token 就放行 | 允許偶爾突發但長期平均要控制 |
| **Sliding Window** | 嚴格控制任意時間段內的請求數 | 需要精確控制頻率 |

本模組採用 **Sliding Window Counter**，實作簡單且效果好。

### 8.3 Data Models

不需要新的 DB model。使用 in-memory dict（或 Redis）儲存計數器。

**Option 表新增設定**:

| key | value 範例 | 說明 |
|-----|-----------|------|
| `model_rate_limit` | `{"gpt-4": 10, "claude-sonnet-4-20250514": 5}` | 每個模型每分鐘最大請求數 |
| `global_rate_limit` | `60` | 全域每分鐘最大請求數 |

### 8.4 API Endpoints

無新的 endpoint。Rate limiting 作為 middleware/dependency 注入到既有的 `/v1/*` 路由。

**回應格式**（超過限制時）:

```
HTTP/1.1 429 Too Many Requests
Retry-After: 23
Content-Type: application/json

{
    "error": {
        "message": "Rate limit exceeded for model gpt-4. Please retry after 23 seconds.",
        "type": "rate_limit_error",
        "code": "rate_limit_exceeded"
    }
}
```

### 8.5 Service Layer Logic

```python
# api/middleware/rate_limit.py
import time
from collections import defaultdict

class SlidingWindowCounter:
    """
    滑動視窗速率限制器

    結構：
    _counters = {
        "user:123:gpt-4": {
            "current_count": 3,
            "previous_count": 8,
            "current_window_start": 1710000060,
        }
    }
    """

    def __init__(self, window_seconds: int = 60):
        self.window = window_seconds
        self._counters: dict[str, dict] = defaultdict(
            lambda: {"current_count": 0, "previous_count": 0, "current_window_start": 0}
        )

    def _get_key(self, identifier: str, model: str) -> str:
        return f"{identifier}:{model}"

    def is_allowed(self, identifier: str, model: str, limit: int) -> tuple[bool, int]:
        """
        檢查是否允許請求。
        回傳 (allowed, retry_after_seconds)
        """
        key = self._get_key(identifier, model)
        now = time.time()
        counter = self._counters[key]

        current_window = int(now // self.window) * self.window

        # 視窗切換
        if current_window != counter["current_window_start"]:
            counter["previous_count"] = counter["current_count"]
            counter["current_count"] = 0
            counter["current_window_start"] = current_window

        # 計算滑動視窗估算值
        elapsed = now - current_window
        weight = 1 - (elapsed / self.window)
        estimated = counter["previous_count"] * weight + counter["current_count"]

        if estimated >= limit:
            retry_after = int(self.window - elapsed) + 1
            return False, retry_after

        counter["current_count"] += 1
        return True, 0

# 全域 instance
rate_limiter = SlidingWindowCounter(window_seconds=60)
```

#### FastAPI Dependency 整合

```python
# api/middleware/rate_limit.py（續）
from fastapi import Request, HTTPException, Depends

async def check_rate_limit(request: Request):
    """
    作為 FastAPI dependency 注入到 relay 路由。
    在 TokenAuth 之後執行（此時已知 user_id 和 model）。
    """
    user_id = request.state.user_id      # 由 TokenAuth middleware 設定
    model = request.state.model_name     # 由請求解析設定

    # 從 Option 快取取得限制值
    model_limits = get_option("model_rate_limit", {})
    limit = model_limits.get(model, 0)   # 0 表示不限制

    if limit > 0:
        allowed, retry_after = rate_limiter.is_allowed(
            identifier=f"user:{user_id}",
            model=model,
            limit=limit,
        )
        if not allowed:
            raise HTTPException(
                status_code=429,
                detail={
                    "error": {
                        "message": f"Rate limit exceeded for model {model}. "
                                   f"Please retry after {retry_after} seconds.",
                        "type": "rate_limit_error",
                        "code": "rate_limit_exceeded",
                    }
                },
                headers={"Retry-After": str(retry_after)},
            )
```

### 8.6 File Structure

```
api/
├── middleware/rate_limit.py      # 修改：新增 SlidingWindowCounter + per-model 檢查
├── routers/relay.py             # 修改：注入 check_rate_limit dependency
└── services/option.py           # 修改：確保 model_rate_limit option 可讀取
```

### 8.7 Difficulty Assessment

| 面向 | 評估 |
|------|------|
| 概念複雜度 | 中 — 滑動視窗演算法需要理解，但不複雜 |
| 實作複雜度 | 中 — in-memory 版本簡單，Redis 版本需要額外設定 |
| 注意事項 | in-memory 限制：重啟後計數器歸零、多 worker 時不共享。Production 建議用 Redis |

---

## Module 9: Midjourney / Suno / Video Generation

| 項目 | 說明 |
|------|------|
| **難度** | Hard |
| **前置依賴** | Core Module 6 (Relay Engine) |
| **new-api 原始碼** | `relay/channel/midjourney/`, `controller/task.go` |

### 9.1 Overview

不同於 Chat Completion 的即時回應模式，Midjourney、Suno（音樂生成）、Video Generation 是**任務型 API**：提交任務 → 後台處理 → 輪詢或 webhook 取得結果。

### 9.2 Concepts

#### Async Task Processing（非同步任務處理）

**JS/TS 對比**: Chat API 像 `await fetch()` 直接拿到結果。Task API 像你提交了一個 form 後收到「申請編號」，之後要用這個編號去查進度。

```typescript
// 前端的對比

// Chat API — 同步（等待回應）
const response = await fetch("/v1/chat/completions", { body: ... });
const result = await response.json(); // 直接拿到結果

// Task API — 非同步（提交 + 輪詢）
const submit = await fetch("/v1/task/submit", { body: ... });
const { task_id } = await submit.json(); // 拿到任務 ID

// 輪詢直到完成
let task;
do {
  await new Promise(r => setTimeout(r, 5000)); // 等 5 秒
  const status = await fetch(`/v1/task/${task_id}`);
  task = await status.json();
} while (task.status === "processing");
// task.output 就是結果
```

#### Polling vs Webhook

| 模式 | 說明 | 優缺 |
|------|------|------|
| **Polling** | Client 定期查詢 task 狀態 | 簡單但浪費資源（很多無意義的請求） |
| **Webhook** | Server 主動通知 Client（HTTP callback） | 即時但 Client 需要有 public URL 接收通知 |

本模組兩者都支援：預設用 Polling，可選配 Webhook。

### 9.3 Data Models

**新增 Task 表**:

| 欄位 | 型別 | 約束 | 說明 |
|------|------|------|------|
| id | String(36) | PK | UUID |
| user_id | Integer | FK→User.id, INDEX | |
| token_id | Integer | FK→Token.id, INDEX | 使用的 API Token |
| channel_id | Integer | FK→Channel.id, INDEX | 使用的 Channel |
| type | String | INDEX, NOT NULL | midjourney / suno / video |
| action | String | NOT NULL | imagine / upscale / variation / describe / generate |
| status | String | INDEX, DEFAULT 'pending' | pending / processing / completed / failed |
| input | Text | NOT NULL | 請求參數 JSON |
| output | Text | | 結果 JSON（含圖片 URL、音頻 URL 等） |
| progress | Integer | DEFAULT 0 | 進度百分比 0-100 |
| error | Text | | 失敗原因 |
| quota | Integer | DEFAULT 0 | 消耗額度 |
| webhook_url | String | | Webhook callback URL |
| created_at | BigInteger | INDEX | 建立時間 |
| updated_at | BigInteger | | 最後更新時間 |

```python
# api/models/task.py
import uuid

class Task(SQLModel, table=True):
    __tablename__ = "tasks"

    id: str = Field(default_factory=lambda: str(uuid.uuid4()), primary_key=True)
    user_id: int = Field(foreign_key="user.id", index=True)
    token_id: int = Field(foreign_key="token.id", index=True)
    channel_id: int = Field(foreign_key="channel.id", index=True)
    type: str = Field(index=True)           # midjourney / suno / video
    action: str                              # imagine / upscale / variation / etc.
    status: str = Field(default="pending", index=True)
    input: str                               # JSON
    output: str | None = None                # JSON
    progress: int = Field(default=0)
    error: str | None = None
    quota: int = Field(default=0)
    webhook_url: str | None = None
    created_at: int = Field(default_factory=lambda: int(time.time()), index=True)
    updated_at: int = Field(default_factory=lambda: int(time.time()))
```

### 9.4 API Endpoints

詳見 `docs/api/advanced-api.md` Section 9。

| Method | Path | Auth | 說明 |
|--------|------|------|------|
| POST | `/v1/task/submit` | TokenAuth | 提交任務 |
| GET | `/v1/task/{task_id}` | TokenAuth | 查詢任務狀態 |
| GET | `/v1/task/list` | TokenAuth | 列出使用者任務（分頁） |
| POST | `/v1/task/{task_id}/cancel` | TokenAuth | 取消任務 |
| POST | `/v1/task/webhook` | — | 上游 Provider webhook callback |

**提交任務的 request body**:

```json
{
    "type": "midjourney",
    "action": "imagine",
    "input": {
        "prompt": "a cat sitting on a rainbow, watercolor style",
        "aspect_ratio": "16:9"
    },
    "webhook_url": "https://example.com/webhook/task"
}
```

### 9.5 Service Layer Logic

#### Task Lifecycle

```
提交任務:
  1. TokenAuth 驗證
  2. 額度預扣（PreConsume）
  3. 建立 Task record (status=pending)
  4. 選擇 Channel（按 type + model 查 Ability）
  5. 轉發到上游 Provider API
  6. 收到上游 task_id → 更新 Task (status=processing)
  7. 啟動背景輪詢（或等待 webhook）
  8. 結果返回 → 更新 Task (status=completed, output=...)
  9. 最終額度結算（Settle）
  10. 如果有 webhook_url → POST 通知 client
```

```python
# api/services/task.py — 核心邏輯草稿
import json
import asyncio

async def submit_task(
    session: AsyncSession,
    user_id: int,
    token_id: int,
    task_input: TaskSubmitRequest,
) -> Task:
    """提交任務"""
    # 1. 選擇 Channel
    channel = await select_channel_for_task(session, task_input.type)

    # 2. 預扣額度
    estimated_quota = estimate_task_quota(task_input.type, task_input.action)
    await pre_consume(session, user_id, estimated_quota)

    # 3. 建立 Task
    task = Task(
        user_id=user_id,
        token_id=token_id,
        channel_id=channel.id,
        type=task_input.type,
        action=task_input.action,
        input=json.dumps(task_input.input),
        quota=estimated_quota,
        webhook_url=task_input.webhook_url,
    )
    session.add(task)
    await session.commit()

    # 4. 非同步啟動任務處理
    asyncio.create_task(process_task(task.id, channel))

    return task

async def process_task(task_id: str, channel: Channel):
    """背景處理任務（非同步執行）"""
    async with get_session_context() as session:
        task = await session.get(Task, task_id)

        try:
            # 轉發到上游
            provider = get_task_provider(channel.type)
            upstream_result = await provider.submit(
                channel=channel,
                action=task.action,
                input=json.loads(task.input),
            )

            # 輪詢上游狀態
            while True:
                status = await provider.check_status(channel, upstream_result["task_id"])
                task.progress = status.get("progress", 0)
                task.updated_at = int(time.time())

                if status["status"] == "completed":
                    task.status = "completed"
                    task.output = json.dumps(status["output"])
                    break
                elif status["status"] == "failed":
                    task.status = "failed"
                    task.error = status.get("error", "Unknown error")
                    break

                session.add(task)
                await session.commit()
                await asyncio.sleep(5)  # 每 5 秒查一次

            session.add(task)
            await session.commit()

            # Webhook 通知
            if task.webhook_url:
                await send_webhook(task)

        except Exception as e:
            task.status = "failed"
            task.error = str(e)
            session.add(task)
            await session.commit()
            # 額度退回
            await refund(session, task.user_id, task.quota)
```

#### Midjourney-Specific Actions

| Action | 說明 | Input 參數 |
|--------|------|-----------|
| `imagine` | 文字生圖 | prompt, aspect_ratio, style |
| `upscale` | 放大圖片 | task_id (原任務), index (1-4) |
| `variation` | 圖片變體 | task_id, index |
| `describe` | 圖片描述 | image_url |

### 9.6 File Structure

```
api/
├── models/task.py               # 新增：Task model
├── schemas/task.py              # 新增：TaskSubmitRequest, TaskResponse, TaskListResponse
├── routers/task.py              # 新增：Task 路由
├── services/task.py             # 新增：任務提交、處理、輪詢邏輯
├── relay/midjourney.py          # 新增：Midjourney provider adapter
├── relay/suno.py                # 新增：Suno provider adapter
└── relay/video.py               # 新增：Video generation provider adapter
```

### 9.7 Difficulty Assessment

| 面向 | 評估 |
|------|------|
| 概念複雜度 | 高 — 非同步任務生命週期、背景處理 |
| 實作複雜度 | 高 — 多 Provider adapter + 輪詢/webhook 雙模式 |
| 可靠性 | 高 — 背景任務失敗處理、額度退回、重試邏輯 |
| 測試難度 | 高 — 需要模擬長時間的 Provider 回應 |

---

## Appendix: Module Dependencies Graph

```mermaid
graph TD
    C2[Core Module 2: Auth]
    C3[Core Module 3: User Mgmt]
    C4[Core Module 4: Channel]
    C6[Core Module 6: Relay Engine]
    C7[Core Module 7: Billing]
    C8[Core Module 8: Logging]

    M1[Module 1: Multi-Provider Relay]
    M2[Module 2: OAuth]
    M3[Module 3: Passkeys]
    M4[Module 4: 2FA]
    M5[Module 5: Redemption]
    M6[Module 6: Subscription]
    M7[Module 7: Scheduled Tasks]
    M8[Module 8: Rate Limiting]
    M9[Module 9: MJ/Suno/Video]

    C6 --> M1
    C2 --> M2
    C2 --> M3
    C2 --> M4
    C3 --> M5
    C7 --> M6
    C4 --> M7
    C7 --> M7
    C8 --> M7
    C2 --> M8
    C6 --> M9

    style M1 fill:#f66,color:#fff
    style M3 fill:#f66,color:#fff
    style M6 fill:#f66,color:#fff
    style M9 fill:#f66,color:#fff
    style M2 fill:#f90,color:#fff
    style M4 fill:#f90,color:#fff
    style M7 fill:#f90,color:#fff
    style M8 fill:#f90,color:#fff
    style M5 fill:#6c6,color:#fff
```

**圖例**: 紅色 = Hard, 橙色 = Medium, 綠色 = Easy

---

## Appendix: Recommended Implementation Order

如果你打算全部實作，建議順序（由易到難，且盡量減少未完成的依賴）：

| 順序 | 模組 | 難度 | 理由 |
|------|------|------|------|
| 1 | Module 5: Redemption | Easy | 最簡單，快速建立信心 |
| 2 | Module 8: Rate Limiting | Medium | 獨立性高，不需要新 model |
| 3 | Module 4: 2FA | Medium | 概念清晰，pyotp 封裝好 |
| 4 | Module 7: Scheduled Tasks | Medium | 提升系統自動化，受益大 |
| 5 | Module 2: OAuth | Medium | 使用者體驗提升大 |
| 6 | Module 1: Multi-Provider | Hard | 核心功能擴展，但串流轉換複雜 |
| 7 | Module 3: Passkeys | Hard | WebAuthn 規格複雜 |
| 8 | Module 9: MJ/Suno/Video | Hard | 全新的任務模式 |
| 9 | Module 6: Subscription | Hard | 涉及金流，建議最後做 |

---

## Appendix: New Dependencies Summary

| 模組 | 新增套件 | 用途 |
|------|---------|------|
| Module 3 | `py-webauthn` | WebAuthn registration/authentication |
| Module 4 | `pyotp` | TOTP generation/verification |
| Module 6 | `stripe` | Payment gateway (optional) |
