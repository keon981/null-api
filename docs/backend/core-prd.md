# Core Backend PRD

> 本文件定義 any-runner 後端 9 個核心模組的實作規格。
> 技術棧：FastAPI + SQLModel + PostgreSQL (asyncpg) + Alembic + httpx + sse-starlette + pydantic-settings + UV
> 參考來源：[new-api](https://github.com/songquanpeng/one-api)（Go + Gin + GORM）

---

## Table of Contents

- [Module 1: Project Setup & Configuration](#module-1-project-setup--configuration)
- [Module 2: Authentication System](#module-2-authentication-system)
- [Module 3: User Management](#module-3-user-management)
- [Module 4: Channel System](#module-4-channel-system)
- [Module 5: Token Management](#module-5-token-management)
- [Module 6: AI Relay Engine (OpenAI Only)](#module-6-ai-relay-engine-openai-only)
- [Module 7: Billing System](#module-7-billing-system)
- [Module 8: Logging & Statistics](#module-8-logging--statistics)
- [Module 9: System Settings](#module-9-system-settings)

---

## Module 1: Project Setup & Configuration

### 1.1 Overview

建立整個後端的骨架：FastAPI 應用程式入口、環境設定、資料庫連線、Migration 工具、CORS 中間件。

**對應 new-api 原始碼：** `main.go`（應用啟動、路由註冊、DB 初始化）、`common/config.go`（環境變數讀取）

### 1.2 Concepts

#### ASGI 是什麼？

在前端世界，你用 Vite dev server 來跑開發環境。後端也需要一個 "server" 來接收 HTTP 請求。

- **WSGI**：Python 傳統的同步 server 介面（像是用 `XMLHttpRequest` 的年代）
- **ASGI**：非同步版本（像是 `fetch` + `async/await` 的年代）

FastAPI 是一個 ASGI 框架，搭配 **Uvicorn**（ASGI server）運行。類比：FastAPI 像是 React（框架），Uvicorn 像是 Vite dev server（執行環境）。

```
前端：React app → Vite dev server → 瀏覽器
後端：FastAPI app → Uvicorn server → HTTP 客戶端
```

#### Dependency Injection（依賴注入）是什麼？

在 React 裡，你用 `useContext` 來讓子元件取得共享的資料（例如 AuthContext）。FastAPI 的 **Depends** 機制類似，但用在函式參數上：

```typescript
// React：透過 Context 取得共享資料
function MyComponent() {
  const auth = useContext(AuthContext); // 框架自動注入
}
```

```python
# FastAPI：透過 Depends 取得共享資源
async def get_users(session: AsyncSession = Depends(get_session)):
    # FastAPI 自動呼叫 get_session()，把結果注入到 session 參數
    ...
```

核心概念：你不自己建立依賴的物件，而是「宣告我需要什麼」，框架自動提供。

#### Middleware 和 Express middleware 的差異？

如果你用過 Express（或聽過），middleware 概念相同：一個函式攔截每個請求，在到達路由處理之前/之後做事。

```
Request → [CORS middleware] → [Auth middleware] → Route handler → Response
          ↑ 類似 React 的 layout 包裝，每層都可以攔截/修改
```

FastAPI 的 middleware 有兩種方式：
1. **ASGI Middleware**（全域）：像是 `CORSMiddleware`，攔截所有請求
2. **Depends**（路由級）：只作用在特定路由，更像是 React 的 HOC 或 layout

### 1.3 Data Models

本模組不定義資料模型，但建立資料庫連線基礎設施。

### 1.4 API Endpoints

本模組無 API endpoint。提供 app 啟動入口與基礎設施。

### 1.5 Service Layer Logic

#### 環境設定（pydantic-settings）

```python
# api/config.py
from pydantic_settings import BaseSettings

class Settings(BaseSettings):
    """
    pydantic-settings 會自動從環境變數或 .env 檔讀取設定值。
    類比：就像前端的 import.meta.env，但有型別驗證。
    """
    # 資料庫
    DATABASE_URL: str = "postgresql+asyncpg://postgres:password@localhost:5432/any_runner"

    # JWT
    JWT_SECRET: str = "change-me-in-production"
    JWT_ALGORITHM: str = "HS256"
    JWT_EXPIRE_HOURS: int = 24 * 7  # 7 天

    # 應用
    APP_NAME: str = "Any Runner"
    DEBUG: bool = False
    CORS_ORIGINS: list[str] = ["http://localhost:3000"]

    # 初始 root 使用者
    ROOT_USERNAME: str = "root"
    ROOT_PASSWORD: str = "123456"

    model_config = {"env_file": ".env", "env_file_encoding": "utf-8"}

settings = Settings()
```

#### 資料庫連線（async engine + session dependency）

```python
# api/database.py
from sqlalchemy.ext.asyncio import create_async_engine, AsyncSession, async_sessionmaker
from sqlmodel import SQLModel
from api.config import settings

engine = create_async_engine(settings.DATABASE_URL, echo=settings.DEBUG)

async_session_factory = async_sessionmaker(engine, class_=AsyncSession, expire_on_commit=False)

async def get_session():
    """
    FastAPI dependency：每個請求取得一個 DB session，請求結束自動關閉。
    類比：像是 React 的 useEffect cleanup，確保資源被釋放。
    """
    async with async_session_factory() as session:
        yield session
        # yield 之後的程式碼在請求結束時執行（cleanup）
```

#### FastAPI App 入口

```python
# api/main.py
from contextlib import asynccontextmanager
from fastapi import FastAPI
from fastapi.middleware.cors import CORSMiddleware
from api.config import settings
from api.database import engine

@asynccontextmanager
async def lifespan(app: FastAPI):
    """
    Startup/Shutdown lifecycle。
    類比：React 的 useEffect(() => { setup(); return cleanup; }, [])
    - yield 之前 = componentDidMount（啟動時執行）
    - yield 之後 = componentWillUnmount（關閉時執行）
    """
    # --- Startup ---
    # 1. 初始化 Option 快取（Module 9）
    # 2. 建立 root 使用者（如果不存在）
    # 3. 啟動排程任務（進階）
    yield
    # --- Shutdown ---
    await engine.dispose()  # 關閉 DB 連線池

app = FastAPI(title=settings.APP_NAME, lifespan=lifespan)

# CORS middleware — 允許前端跨域請求
app.add_middleware(
    CORSMiddleware,
    allow_origins=settings.CORS_ORIGINS,
    allow_credentials=True,
    allow_methods=["*"],
    allow_headers=["*"],
)

# 掛載路由（各 module 實作後逐步加入）
# app.include_router(auth_router)
# app.include_router(user_router, prefix="/api")
# ...
```

#### Alembic Migration 設定

Alembic 是 Python 的 DB migration 工具。類比：前端沒有直接對應，但概念類似 git——追蹤資料庫結構的變更歷史，可以前進（upgrade）或回退（downgrade）。

```python
# api/alembic/env.py（關鍵片段）
from api.models import *  # 匯入所有 SQLModel，Alembic 才能偵測 schema 變更
from api.database import engine

# 使用 async engine
async def run_async_migrations():
    async with engine.connect() as connection:
        await connection.run_sync(do_run_migrations)
```

常用指令：
```bash
# 建立新 migration
alembic revision --autogenerate -m "add user table"
# 執行 migration（更新 DB）
alembic upgrade head
# 回退一步
alembic downgrade -1
```

#### Uvicorn 入口

```python
# api/main.py 底部（開發用）
if __name__ == "__main__":
    import uvicorn
    uvicorn.run("api.main:app", host="0.0.0.0", port=8000, reload=True)
```

生產環境用指令：
```bash
uvicorn api.main:app --host 0.0.0.0 --port 8000 --workers 4
```

### 1.6 File Structure

```
api/
├── main.py           # FastAPI app 入口、lifespan、CORS、路由掛載
├── config.py         # pydantic-settings 環境設定
├── database.py       # async engine、session factory、get_session dependency
├── models/
│   └── __init__.py   # 匯出所有 model（供 Alembic 偵測）
├── alembic/
│   ├── alembic.ini   # Alembic 設定檔
│   ├── env.py        # Migration 環境設定（使用 async engine）
│   └── versions/     # Migration 檔案目錄
├── routers/
│   └── __init__.py
├── services/
│   └── __init__.py
├── schemas/
│   └── __init__.py
├── middleware/
│   └── __init__.py
└── relay/
    └── __init__.py
```

---

## Module 2: Authentication System

### 2.1 Overview

實作 JWT 登入驗證和兩種認證 dependency：`user_auth`（管理後台）和 `token_auth`（AI API 代理）。

**對應 new-api 原始碼：** `middleware/auth.go`（認證中間件）、`controller/user.go`（login/register）

### 2.2 Concepts

#### JWT 是什麼？

**JSON Web Token**——一種自包含的認證機制。

在前端，你可能用過 `localStorage.setItem("token", "xxx")` 來存登入狀態。JWT 就是那個 `"xxx"` 的標準格式。

```
JWT 結構（三段，用 . 分隔）：

Header.Payload.Signature
  ↓       ↓        ↓
演算法   使用者資料  防篡改簽名
```

```typescript
// 前端存取 JWT 的常見做法
localStorage.setItem("token", "eyJhbGciOiJIUzI1NiJ9.eyJ1c2VyX2lkIjoxfQ.xxxxx");

// 每次 API 請求帶上
fetch("/api/users", {
  headers: { Authorization: "Bearer eyJhbGciOiJIUzI1NiJ9..." }
});
```

**JWT vs Session 的差異：**

| | Session-based | JWT |
|---|---|---|
| 狀態存在哪 | Server 端（記憶體/DB） | Client 端（token 本身包含資料） |
| 類比 | 餐廳給你號碼牌，對照後台名單 | 餐廳給你一張蓋了章的入場券 |
| 擴展性 | 多台 server 要共享 session | 任何 server 都能驗證 token |
| 登出 | 刪除 server 端 session | 需要額外機制（黑名單/短效期） |

本專案使用 JWT，和 new-api 一致。

#### FastAPI "Dependency" 是什麼？

FastAPI 的 dependency 系統是它最強大的特性之一。dependency 是一個函式，FastAPI 會自動呼叫它，並把結果注入到你的路由處理函式中。

```python
# 定義一個 dependency
async def get_current_user(token: str = Header(...)):
    user = verify_jwt(token)
    return user

# 使用 dependency（FastAPI 自動呼叫 get_current_user）
@app.get("/api/profile")
async def get_profile(user: User = Depends(get_current_user)):
    return user  # user 已經是驗證過的使用者了
```

這就像 React 的 custom hook：
```typescript
// React custom hook
function useAuth() {
  const user = useContext(AuthContext);
  if (!user) throw new Error("Not authenticated");
  return user;
}

function ProfilePage() {
  const user = useAuth(); // 自動取得已驗證的使用者
}
```

### 2.3 Data Models

認證系統本身不定義獨立的資料表，使用 User model（Module 3）和 Token model（Module 5）。

### 2.4 API Endpoints

| Method | Path | 說明 | 詳細規格 |
|--------|------|------|----------|
| POST | `/api/user/register` | 註冊新使用者 | `docs/api/core-api.md` |
| POST | `/api/user/login` | 登入，回傳 JWT | `docs/api/core-api.md` |
| GET | `/api/user/logout` | 登出（前端清除 token） | `docs/api/core-api.md` |

### 2.5 Service Layer Logic

#### 密碼雜湊（passlib + bcrypt）

```python
# api/services/auth.py
from passlib.context import CryptContext

pwd_context = CryptContext(schemes=["bcrypt"], deprecated="auto")

def hash_password(password: str) -> str:
    """
    將明文密碼轉成 bcrypt 雜湊。
    重要：永遠不存明文密碼。bcrypt 自帶 salt，同樣的密碼每次雜湊結果不同。
    """
    return pwd_context.hash(password)

def verify_password(plain: str, hashed: str) -> bool:
    """驗證密碼是否匹配。"""
    return pwd_context.verify(plain, hashed)
```

#### JWT 簽發與驗證

```python
# api/services/auth.py（續）
from datetime import datetime, timedelta, timezone
from jose import jwt, JWTError
from api.config import settings

def create_jwt_token(user_id: int, username: str, role: int) -> str:
    """
    建立 JWT token。payload 包含使用者基本資訊 + 過期時間。
    """
    expire = datetime.now(timezone.utc) + timedelta(hours=settings.JWT_EXPIRE_HOURS)
    payload = {
        "sub": str(user_id),       # subject：使用者 ID
        "username": username,
        "role": role,
        "exp": expire,             # expiration：過期時間
    }
    return jwt.encode(payload, settings.JWT_SECRET, algorithm=settings.JWT_ALGORITHM)

def verify_jwt_token(token: str) -> dict:
    """
    驗證並解碼 JWT token。
    過期或簽名無效會拋出例外。
    """
    try:
        payload = jwt.decode(token, settings.JWT_SECRET, algorithms=[settings.JWT_ALGORITHM])
        return payload
    except JWTError:
        raise HTTPException(status_code=401, detail="Invalid or expired token")
```

#### 兩種認證 Dependency

系統有兩條認證路徑，服務不同用途：

```python
# api/middleware/auth.py
from fastapi import Depends, HTTPException, Header
from sqlalchemy.ext.asyncio import AsyncSession
from api.database import get_session
from api.services.auth import verify_jwt_token

# --- 1. user_auth：管理後台 API 使用 ---
async def user_auth(
    authorization: str = Header(...),
    session: AsyncSession = Depends(get_session),
) -> "User":
    """
    驗證 JWT token，回傳完整 User 物件。
    用於管理 API（/api/* 路徑）。

    流程：
    1. 從 Authorization header 提取 Bearer token
    2. 解碼 JWT，取得 user_id
    3. 從 DB 查詢使用者
    4. 檢查使用者狀態（status == 1 才放行）
    """
    scheme, _, token = authorization.partition(" ")
    if scheme.lower() != "bearer" or not token:
        raise HTTPException(status_code=401, detail="Invalid authorization header")

    payload = verify_jwt_token(token)
    user_id = int(payload["sub"])

    user = await session.get(User, user_id)
    if not user or user.status != 1:
        raise HTTPException(status_code=401, detail="User disabled or not found")

    return user


# --- 2. token_auth：AI API 代理使用 ---
async def token_auth(
    authorization: str = Header(...),
    session: AsyncSession = Depends(get_session),
) -> "Token":
    """
    驗證 API key（sk-xxx 格式），回傳 Token 物件。
    用於 AI 代理 API（/v1/* 路徑）。

    流程：
    1. 從 Authorization header 提取 Bearer sk-xxx
    2. 用 key 查詢 Token 表
    3. 檢查 Token 狀態（是否啟用、是否過期、額度是否充足）
    4. 查詢對應 User，檢查 User 狀態
    """
    scheme, _, key = authorization.partition(" ")
    if scheme.lower() != "bearer" or not key:
        raise HTTPException(status_code=401, detail="Invalid authorization header")

    token = await session.exec(select(Token).where(Token.key == key))
    token = token.first()
    if not token:
        raise HTTPException(status_code=401, detail="Invalid API key")

    # 檢查 token 狀態
    if token.status != 1:
        raise HTTPException(status_code=403, detail="Token is disabled/expired/exhausted")

    # 檢查過期時間
    if token.expired_time > 0 and token.expired_time < int(datetime.now(timezone.utc).timestamp()):
        token.status = 4  # 標記為過期
        session.add(token)
        await session.commit()
        raise HTTPException(status_code=403, detail="Token has expired")

    # 檢查額度
    if not token.unlimited_quota and token.remain_quota <= 0:
        token.status = 3  # 標記為額度耗盡
        session.add(token)
        await session.commit()
        raise HTTPException(status_code=403, detail="Token quota exhausted")

    return token
```

#### 登入流程

```python
# api/services/auth.py（續）

async def login(username: str, password: str, session: AsyncSession) -> dict:
    """
    登入流程：
    1. 查詢使用者
    2. 驗證密碼
    3. 簽發 JWT
    4. 回傳 token + 使用者資訊
    """
    user = await session.exec(select(User).where(User.username == username))
    user = user.first()

    if not user or not verify_password(password, user.password):
        raise HTTPException(status_code=401, detail="Invalid credentials")

    if user.status != 1:
        raise HTTPException(status_code=403, detail="User is disabled")

    jwt_token = create_jwt_token(user.id, user.username, user.role)

    return {
        "token": jwt_token,
        "user": {
            "id": user.id,
            "username": user.username,
            "display_name": user.display_name,
            "role": user.role,
        }
    }
```

#### 錯誤處理

| 狀況 | HTTP Status | 錯誤訊息 |
|------|-------------|----------|
| 缺少 Authorization header | 401 | "Missing authorization header" |
| JWT 過期 | 401 | "Token has expired" |
| JWT 簽名無效 | 401 | "Invalid or expired token" |
| 使用者被停用 | 403 | "User is disabled" |
| API key 不存在 | 401 | "Invalid API key" |
| Token 額度耗盡 | 403 | "Token quota exhausted" |

### 2.6 File Structure

```
api/
├── services/
│   └── auth.py          # hash_password, verify_password, create_jwt_token, verify_jwt_token, login
├── middleware/
│   └── auth.py          # user_auth dependency, token_auth dependency
└── routers/
    └── auth.py          # POST /api/user/register, POST /api/user/login, GET /api/user/logout
```

---

## Module 3: User Management

### 3.1 Overview

使用者 CRUD 操作，含角色權限控制（RBAC）和額度追蹤。

**對應 new-api 原始碼：** `controller/user.go`（路由處理）、`model/user.go`（ORM 模型與 DB 操作）

### 3.2 Concepts

#### RBAC（Role-Based Access Control）是什麼？

角色型存取控制。類似前端的路由守衛（route guard），但更系統化。

```typescript
// 前端路由守衛（你可能做過類似的事）
function AdminRoute({ children }) {
  const { user } = useAuth();
  if (user.role !== "admin") return <Navigate to="/403" />;
  return children;
}
```

在後端，RBAC 決定「誰能做什麼」：

| 角色值 | 名稱 | 能做什麼 |
|--------|------|----------|
| 1 | 普通使用者 | 只能管理自己的 profile、token |
| 10 | 管理員 | 管理所有使用者、channel、查看日誌 |
| 100 | 超級管理員（root） | 所有權限 + 系統設定 |

```python
# 用 Depends 實現 RBAC
async def require_admin(user: User = Depends(user_auth)):
    if user.role < 10:
        raise HTTPException(status_code=403, detail="Admin access required")
    return user
```

#### ORM Relationship 是什麼？

ORM（Object-Relational Mapping）讓你用 Python 物件操作資料庫，不用寫 SQL。

```typescript
// 前端類比：你習慣操作 JS 物件
const user = { id: 1, name: "Keon", tokens: [...] };
const tokenCount = user.tokens.length;
```

```python
# 後端 ORM：同樣操作 Python 物件，但資料來自資料庫
user = await session.get(User, 1)
# user.tokens 會自動從 Token 表查詢出來（透過 relationship）
```

Relationship 定義了表之間的關聯：`User` 一對多 `Token`，`User` 一對多 `Log`。

### 3.3 Data Models (SQLModel)

```python
# api/models/user.py
from sqlmodel import SQLModel, Field, Relationship
from typing import Optional

class User(SQLModel, table=True):
    """
    使用者模型。
    SQLModel 同時扮演兩個角色：
    1. SQLAlchemy ORM model（定義 DB 表結構）
    2. Pydantic model（資料驗證和序列化）
    """
    __tablename__ = "users"

    id: Optional[int] = Field(default=None, primary_key=True)
    username: str = Field(max_length=20, unique=True, index=True)
    password: str = Field(exclude=True)  # 雜湊後的密碼，排除在 API response 之外
    display_name: str = Field(default="", max_length=20, index=True)
    role: int = Field(default=1)  # 1=普通, 10=管理員, 100=root
    status: int = Field(default=1)  # 1=啟用, 2=停用
    email: str = Field(default="", index=True)
    access_token: Optional[str] = Field(default=None, max_length=32, unique=True, index=True)
    quota: int = Field(default=0)  # 可用額度
    used_quota: int = Field(default=0)  # 已消耗額度
    request_count: int = Field(default=0)  # 總請求數
    group: str = Field(default="default", max_length=64)  # Channel 路由群組
    aff_code: Optional[str] = Field(default=None, max_length=32, unique=True, index=True)
    aff_count: int = Field(default=0)
    aff_quota: int = Field(default=0)
    inviter_id: Optional[int] = Field(default=None, index=True)

    # Relationships（不存在 DB 裡，是 ORM 層的關聯）
    tokens: list["Token"] = Relationship(back_populates="user")
    logs: list["Log"] = Relationship(back_populates="user")
```

#### Request/Response Schemas

```python
# api/schemas/user.py
from pydantic import BaseModel
from typing import Optional

class UserCreate(BaseModel):
    """註冊用"""
    username: str
    password: str
    email: Optional[str] = None

class UserUpdate(BaseModel):
    """更新個人資料用（普通使用者）"""
    display_name: Optional[str] = None
    password: Optional[str] = None

class UserAdminUpdate(BaseModel):
    """管理員更新使用者用"""
    username: Optional[str] = None
    display_name: Optional[str] = None
    password: Optional[str] = None
    role: Optional[int] = None
    status: Optional[int] = None
    quota: Optional[int] = None
    group: Optional[str] = None

class UserResponse(BaseModel):
    """API 回傳用（不含密碼）"""
    id: int
    username: str
    display_name: str
    role: int
    status: int
    email: str
    quota: int
    used_quota: int
    request_count: int
    group: str
```

### 3.4 API Endpoints

| Method | Path | 說明 | Auth | 詳細規格 |
|--------|------|------|------|----------|
| GET | `/api/user/self` | 取得自己的資訊 | user_auth | `docs/api/core-api.md` |
| PUT | `/api/user/self` | 更新自己的資訊 | user_auth | `docs/api/core-api.md` |
| GET | `/api/user/` | 列出所有使用者（分頁） | require_admin | `docs/api/core-api.md` |
| GET | `/api/user/{id}` | 取得指定使用者 | require_admin | `docs/api/core-api.md` |
| POST | `/api/user/` | 新增使用者（管理員） | require_admin | `docs/api/core-api.md` |
| PUT | `/api/user/` | 更新使用者（管理員） | require_admin | `docs/api/core-api.md` |
| DELETE | `/api/user/{id}` | 刪除使用者 | require_admin | `docs/api/core-api.md` |

### 3.5 Service Layer Logic

#### CRUD 操作

```python
# api/services/user.py
from sqlmodel import select
from sqlalchemy.ext.asyncio import AsyncSession
from api.models.user import User
from api.services.auth import hash_password

async def create_user(session: AsyncSession, data: "UserCreate") -> User:
    """
    建立使用者。
    1. 檢查 username 是否重複
    2. 雜湊密碼
    3. 寫入 DB
    """
    existing = await session.exec(select(User).where(User.username == data.username))
    if existing.first():
        raise HTTPException(status_code=400, detail="Username already exists")

    user = User(
        username=data.username,
        password=hash_password(data.password),
        email=data.email or "",
    )
    session.add(user)
    await session.commit()
    await session.refresh(user)
    return user


async def get_user_list(
    session: AsyncSession,
    page: int = 1,
    per_page: int = 20,
    keyword: str = "",
) -> tuple[list[User], int]:
    """
    分頁查詢使用者列表。
    keyword 可搜尋 username、display_name、email。
    """
    query = select(User)
    if keyword:
        query = query.where(
            (User.username.contains(keyword))
            | (User.display_name.contains(keyword))
            | (User.email.contains(keyword))
        )

    # 計算總數
    count_query = select(func.count()).select_from(query.subquery())
    total = (await session.exec(count_query)).one()

    # 分頁查詢
    query = query.offset((page - 1) * per_page).limit(per_page)
    users = (await session.exec(query)).all()

    return users, total


async def update_user_self(session: AsyncSession, user: User, data: "UserUpdate") -> User:
    """
    普通使用者更新自己的資料。只能改 display_name 和 password。
    """
    if data.display_name is not None:
        user.display_name = data.display_name
    if data.password is not None:
        user.password = hash_password(data.password)

    session.add(user)
    await session.commit()
    await session.refresh(user)
    return user


async def update_user_admin(session: AsyncSession, user_id: int, data: "UserAdminUpdate", operator: User) -> User:
    """
    管理員更新使用者。
    規則：
    - 不能修改比自己角色高的使用者
    - 不能把使用者角色設為比自己高
    - root 角色不能被降級
    """
    target = await session.get(User, user_id)
    if not target:
        raise HTTPException(status_code=404, detail="User not found")

    if target.role >= operator.role and target.id != operator.id:
        raise HTTPException(status_code=403, detail="Cannot modify user with higher or equal role")

    if data.role is not None and data.role >= operator.role:
        raise HTTPException(status_code=403, detail="Cannot set role higher than or equal to your own")

    # 套用更新（只更新有值的欄位）
    update_dict = data.model_dump(exclude_unset=True)
    if "password" in update_dict:
        update_dict["password"] = hash_password(update_dict["password"])

    for key, value in update_dict.items():
        setattr(target, key, value)

    session.add(target)
    await session.commit()
    await session.refresh(target)
    return target


async def delete_user(session: AsyncSession, user_id: int, operator: User) -> None:
    """
    刪除使用者。
    規則：不能刪除自己、不能刪除角色 >= 自己的使用者。
    """
    if user_id == operator.id:
        raise HTTPException(status_code=400, detail="Cannot delete yourself")

    target = await session.get(User, user_id)
    if not target:
        raise HTTPException(status_code=404, detail="User not found")

    if target.role >= operator.role:
        raise HTTPException(status_code=403, detail="Cannot delete user with higher or equal role")

    await session.delete(target)
    await session.commit()
```

#### 額度追蹤

使用者的額度由 Billing System（Module 7）在每次 AI 請求時更新：
- `quota`：可用額度，每次請求 PreConsume 時扣減
- `used_quota`：已消耗額度，每次請求 Settle 時累加
- `request_count`：請求計數器，每次成功請求 +1

### 3.6 File Structure

```
api/
├── models/
│   └── user.py          # User SQLModel
├── schemas/
│   └── user.py          # UserCreate, UserUpdate, UserAdminUpdate, UserResponse
├── routers/
│   └── user.py          # /api/user/* 路由
└── services/
    └── user.py          # create_user, get_user_list, update_user_self, update_user_admin, delete_user
```

---

## Module 4: Channel System

### 4.1 Overview

Channel 代表一個上游 AI Provider 的 API 連線設定。系統核心是 **Ability 表**——它建立 `(group, model) → channel` 的映射，決定每個請求要被轉發到哪個上游 provider。

**對應 new-api 原始碼：** `controller/channel.go`（CRUD）、`model/channel.go`（Channel ORM）、`model/ability.go`（Ability ORM 與選擇演算法）

### 4.2 Concepts

#### Load Balancing（負載均衡）是什麼？

前端常遇到的 CDN 就是一種負載均衡：同樣的圖片可以從多個節點取得，CDN 會選一個最快的。

這個系統的負載均衡策略：

```
使用者請求「gpt-4o」模型
    ↓
系統有 3 個 Channel 都支援 gpt-4o
    ↓
選擇策略：
  1. 先按 priority（優先級）分組 → 取最高優先級那組
  2. 在同優先級內，按 weight（權重）加權隨機 → 選一個

例：
  Channel A: priority=10, weight=5  ← 優先級最高
  Channel B: priority=10, weight=3  ← 優先級最高
  Channel C: priority=0,  weight=10 ← 優先級低，A/B 都掛了才用

  結果：A 被選中的機率 = 5/(5+3) = 62.5%
        B 被選中的機率 = 3/(5+3) = 37.5%
        C 只在 A、B 都不可用時才被選
```

#### Composite Primary Key（複合主鍵）是什麼？

通常資料表用一個 `id` 欄位當主鍵。複合主鍵是用**多個欄位組合**來唯一識別一筆資料。

```typescript
// 前端類比：用物件當 Map 的 key
// 單一 key
const map = new Map<number, Data>(); // key = id
map.set(1, data);

// 複合 key（概念上）
const key = `${group}:${model}:${channelId}`;
const map = new Map<string, Data>(); // key = group+model+channelId
map.set("default:gpt-4o:1", data);
```

Ability 表用 `(group, model, channel_id)` 三個欄位的組合當主鍵，因為同一個 group + model + channel 的組合只會有一筆記錄。

### 4.3 Data Models (SQLModel)

```python
# api/models/channel.py
from sqlmodel import SQLModel, Field, Relationship
from typing import Optional

class Channel(SQLModel, table=True):
    __tablename__ = "channels"

    id: Optional[int] = Field(default=None, primary_key=True)
    type: int = Field(default=0)  # Provider 類型（1=OpenAI, 14=Anthropic, 24=Gemini...）
    key: str = Field(sa_type=Text)  # API keys（多個用換行分隔）
    status: int = Field(default=1)  # 1=啟用, 2=手動停用, 3=自動停用
    name: str = Field(default="", index=True)
    weight: int = Field(default=0)  # 負載均衡權重
    created_time: int = Field(default=0)  # Unix timestamp
    test_time: int = Field(default=0)  # 最後測試時間
    response_time: int = Field(default=0)  # 回應時間 ms
    base_url: str = Field(default="")  # 自訂 API endpoint
    balance: float = Field(default=0.0)  # 上游餘額（USD）
    models: str = Field(default="", sa_type=Text)  # 支援的模型（逗號分隔）
    group: str = Field(default="default", max_length=64)
    used_quota: int = Field(default=0)  # 已消耗額度
    model_mapping: Optional[str] = Field(default=None, sa_type=Text)  # 模型名稱映射 JSON
    priority: int = Field(default=0, index=True)  # 選擇優先級
    auto_ban: int = Field(default=1)  # 1=啟用自動停用
    tag: Optional[str] = Field(default=None, index=True)

    # Relationships
    abilities: list["Ability"] = Relationship(back_populates="channel")
```

```python
# api/models/ability.py
from sqlmodel import SQLModel, Field, Relationship

class Ability(SQLModel, table=True):
    """
    Ability 表：映射「哪個 Channel 能服務哪個 group 的哪個 model」。
    複合主鍵：(group, model, channel_id)
    """
    __tablename__ = "abilities"

    group: str = Field(max_length=64, primary_key=True)
    model: str = Field(max_length=255, primary_key=True)
    channel_id: int = Field(foreign_key="channels.id", primary_key=True, index=True)
    enabled: bool = Field(default=True)
    priority: int = Field(default=0, index=True)
    weight: int = Field(default=0, index=True)
    tag: Optional[str] = Field(default=None, index=True)

    # Relationship
    channel: "Channel" = Relationship(back_populates="abilities")
```

### 4.4 API Endpoints

| Method | Path | 說明 | Auth | 詳細規格 |
|--------|------|------|------|----------|
| GET | `/api/channel/` | 列出所有 Channel（分頁） | require_admin | `docs/api/core-api.md` |
| GET | `/api/channel/{id}` | 取得指定 Channel | require_admin | `docs/api/core-api.md` |
| POST | `/api/channel/` | 新增 Channel | require_admin | `docs/api/core-api.md` |
| PUT | `/api/channel/` | 更新 Channel | require_admin | `docs/api/core-api.md` |
| DELETE | `/api/channel/{id}` | 刪除 Channel | require_admin | `docs/api/core-api.md` |
| GET | `/api/channel/test/{id}` | 測試 Channel 連通性 | require_admin | `docs/api/core-api.md` |
| PUT | `/api/channel/status/{id}` | 啟用/停用 Channel | require_admin | `docs/api/core-api.md` |

### 4.5 Service Layer Logic

#### Ability 同步

當 Channel 被建立或更新時，需要同步 Ability 表。這是「Channel 支援哪些模型」到「查詢表」的展開。

```python
# api/services/channel.py

async def sync_abilities(session: AsyncSession, channel: Channel) -> None:
    """
    將 Channel 的 models 欄位展開到 Ability 表。

    channel.models = "gpt-4o,gpt-3.5-turbo,gpt-4"
    channel.group  = "default"

    展開後 Ability 表會有：
      (default, gpt-4o,         channel.id, enabled=True, priority=channel.priority, weight=channel.weight)
      (default, gpt-3.5-turbo,  channel.id, enabled=True, priority=channel.priority, weight=channel.weight)
      (default, gpt-4,          channel.id, enabled=True, priority=channel.priority, weight=channel.weight)

    步驟：
    1. 刪除該 channel 舊的所有 Ability 記錄
    2. 解析 channel.models（逗號分隔字串）
    3. 為每個 model 建立新的 Ability 記錄
    """
    # 1. 刪除舊記錄
    await session.exec(
        delete(Ability).where(Ability.channel_id == channel.id)
    )

    # 2. 解析模型列表
    if not channel.models:
        await session.commit()
        return

    model_list = [m.strip() for m in channel.models.split(",") if m.strip()]

    # 3. 建立新記錄
    # Channel 的 group 可能包含多個群組（逗號分隔）
    groups = [g.strip() for g in channel.group.split(",") if g.strip()]

    for group in groups:
        for model_name in model_list:
            ability = Ability(
                group=group,
                model=model_name,
                channel_id=channel.id,
                enabled=channel.status == 1,
                priority=channel.priority,
                weight=channel.weight,
                tag=channel.tag,
            )
            session.add(ability)

    await session.commit()
```

#### Channel 選擇演算法

這是 Relay Engine（Module 6）的核心依賴。當 AI 請求來到時，系統需要從 Ability 表中選出一個可用的 Channel。

```python
# api/services/channel.py（續）
import random

async def select_channel(
    session: AsyncSession,
    group: str,
    model: str,
) -> Channel:
    """
    Channel 選擇演算法。

    流程：
    1. 查詢 Ability 表：WHERE group=? AND model=? AND enabled=true
    2. JOIN Channel 表：確保 Channel.status == 1（啟用）
    3. 按 priority 降序排序
    4. 取最高 priority 的那組
    5. 在該組內按 weight 加權隨機選擇

    加權隨機演算法：
    例：A(weight=5), B(weight=3)
    總權重 = 8
    隨機 [0, 8) → 如果 < 5 選 A，否則選 B
    """
    # 查詢可用的 abilities（已 join Channel）
    query = (
        select(Ability, Channel)
        .join(Channel, Ability.channel_id == Channel.id)
        .where(
            Ability.group == group,
            Ability.model == model,
            Ability.enabled == True,
            Channel.status == 1,
        )
        .order_by(Ability.priority.desc())
    )

    results = (await session.exec(query)).all()

    if not results:
        raise HTTPException(status_code=503, detail=f"No available channel for model: {model}")

    # 取最高 priority 的那組
    max_priority = results[0][0].priority  # results[0] = (Ability, Channel)
    top_group = [(a, c) for a, c in results if a.priority == max_priority]

    # 加權隨機選擇
    total_weight = sum(a.weight for a, c in top_group)
    if total_weight <= 0:
        # 所有 weight 為 0 時，等權隨機
        _, selected_channel = random.choice(top_group)
    else:
        rand = random.randint(0, total_weight - 1)
        cumulative = 0
        selected_channel = top_group[0][1]  # fallback
        for ability, channel in top_group:
            cumulative += ability.weight
            if rand < cumulative:
                selected_channel = channel
                break

    return selected_channel


async def get_model_name_after_mapping(channel: Channel, requested_model: str) -> str:
    """
    如果 Channel 有設定 model_mapping，將請求的模型名稱轉換為上游實際使用的名稱。

    例：channel.model_mapping = '{"gpt-4o": "gpt-4o-2024-08-06"}'
    請求 "gpt-4o" → 實際發送 "gpt-4o-2024-08-06" 到上游

    用途：某些 provider 用不同的模型 ID，或要固定使用特定版本。
    """
    if not channel.model_mapping:
        return requested_model

    import json
    mapping = json.loads(channel.model_mapping)
    return mapping.get(requested_model, requested_model)
```

#### Channel 測試

```python
async def test_channel(session: AsyncSession, channel_id: int) -> dict:
    """
    測試 Channel 連通性。
    發送一個簡單請求到上游 Provider，回傳回應時間和結果。
    """
    channel = await session.get(Channel, channel_id)
    if not channel:
        raise HTTPException(status_code=404, detail="Channel not found")

    import httpx
    import time

    # 根據 provider 類型建構測試請求
    # 核心版只處理 OpenAI 格式
    base_url = channel.base_url or "https://api.openai.com"
    test_model = channel.models.split(",")[0].strip() if channel.models else "gpt-3.5-turbo"

    start = time.time()
    try:
        async with httpx.AsyncClient(timeout=30.0) as client:
            # 取第一個 API key
            api_key = channel.key.split("\n")[0].strip()

            resp = await client.post(
                f"{base_url}/v1/chat/completions",
                headers={"Authorization": f"Bearer {api_key}"},
                json={
                    "model": test_model,
                    "messages": [{"role": "user", "content": "hi"}],
                    "max_tokens": 5,
                },
            )
            elapsed = int((time.time() - start) * 1000)

            # 更新測試結果
            channel.test_time = int(time.time())
            channel.response_time = elapsed
            session.add(channel)
            await session.commit()

            if resp.status_code == 200:
                return {"success": True, "time": elapsed, "message": "Channel is working"}
            else:
                return {"success": False, "time": elapsed, "message": f"HTTP {resp.status_code}: {resp.text[:200]}"}

    except Exception as e:
        elapsed = int((time.time() - start) * 1000)
        return {"success": False, "time": elapsed, "message": str(e)}
```

#### Auto-Ban 邏輯

```python
async def auto_ban_channel(session: AsyncSession, channel_id: int) -> None:
    """
    自動停用 Channel。
    當 Relay Engine 偵測到 Channel 連續出錯時呼叫。
    只有 channel.auto_ban == 1 時才生效。
    """
    channel = await session.get(Channel, channel_id)
    if not channel or channel.auto_ban != 1:
        return

    channel.status = 3  # 3 = 自動停用
    session.add(channel)

    # 同時停用相關 Ability
    await session.exec(
        update(Ability)
        .where(Ability.channel_id == channel_id)
        .values(enabled=False)
    )

    await session.commit()
```

### 4.6 File Structure

```
api/
├── models/
│   ├── channel.py       # Channel SQLModel
│   └── ability.py       # Ability SQLModel（複合主鍵）
├── schemas/
│   └── channel.py       # ChannelCreate, ChannelUpdate, ChannelResponse
├── routers/
│   └── channel.py       # /api/channel/* 路由
└── services/
    └── channel.py       # sync_abilities, select_channel, test_channel, auto_ban_channel
```

---

## Module 5: Token Management

### 5.1 Overview

Token（API Key）是使用者用來存取 AI API 的憑證。每個使用者可以建立多個 Token，每個 Token 有獨立的額度限制和模型白名單。

**對應 new-api 原始碼：** `controller/token.go`（CRUD）、`model/token.go`（ORM 模型）

### 5.2 Concepts

#### API Key Authentication 是什麼？

你可能用過第三方 API（例如 Google Maps），需要在請求帶上一個 key：

```typescript
// 前端呼叫第三方 API
fetch("https://maps.googleapis.com/maps/api/geocode/json?key=AIzaSy...");
```

這個 `key` 就是 API Key。它和 JWT 的用途不同：

| | JWT | API Key (Token) |
|---|---|---|
| 用途 | 管理後台登入驗證 | AI API 代理請求驗證 |
| 有效期 | 短（7天） | 可設定，可永久 |
| 格式 | `eyJhbGciOi...`（Base64 編碼的 JSON） | `sk-xxxxx`（隨機字串） |
| 誰使用 | 瀏覽器（管理界面） | 程式/SDK（呼叫 AI API） |
| 類比 | 公司門禁卡（進辦公室用） | API 月票（呼叫 AI 服務用） |

在本系統中：
- **JWT** → 用於 `/api/*` 路徑（管理後台）
- **Token (sk-xxx)** → 用於 `/v1/*` 路徑（AI API 代理）

### 5.3 Data Models (SQLModel)

```python
# api/models/token.py
from sqlmodel import SQLModel, Field, Relationship
from typing import Optional

class Token(SQLModel, table=True):
    __tablename__ = "tokens"

    id: Optional[int] = Field(default=None, primary_key=True)
    user_id: int = Field(foreign_key="users.id", index=True)
    key: str = Field(max_length=48, unique=True, index=True)  # sk-xxx 格式
    status: int = Field(default=1)  # 1=啟用, 2=停用, 3=額度耗盡, 4=過期
    name: str = Field(default="", index=True)
    created_time: int = Field(default=0)  # Unix timestamp
    accessed_time: int = Field(default=0)  # 最後存取時間
    expired_time: int = Field(default=-1)  # -1=永不過期
    remain_quota: int = Field(default=0)  # 剩餘額度
    unlimited_quota: bool = Field(default=False)
    model_limits_enabled: bool = Field(default=False)
    model_limits: Optional[str] = Field(default=None, sa_type=Text)  # JSON 模型白名單
    allow_ips: str = Field(default="", sa_type=Text)  # IP 白名單（換行分隔）
    used_quota: int = Field(default=0)  # 已消耗額度
    group: str = Field(default="")  # 覆寫使用者群組

    # Relationship
    user: "User" = Relationship(back_populates="tokens")
```

### 5.4 API Endpoints

| Method | Path | 說明 | Auth | 詳細規格 |
|--------|------|------|------|----------|
| GET | `/api/token/` | 列出當前使用者的 Token（分頁） | user_auth | `docs/api/core-api.md` |
| GET | `/api/token/{id}` | 取得指定 Token | user_auth | `docs/api/core-api.md` |
| POST | `/api/token/` | 新增 Token | user_auth | `docs/api/core-api.md` |
| PUT | `/api/token/` | 更新 Token | user_auth | `docs/api/core-api.md` |
| DELETE | `/api/token/{id}` | 刪除 Token | user_auth | `docs/api/core-api.md` |
| PUT | `/api/token/status/{id}` | 啟用/停用 Token | user_auth | `docs/api/core-api.md` |

### 5.5 Service Layer Logic

#### Key 生成

```python
# api/services/token.py
import secrets
import string

def generate_token_key() -> str:
    """
    產生 API key，格式為 "sk-" + 45 個隨機字元。
    使用 secrets 模組確保密碼學安全的隨機性。

    結果範例："sk-aBcDeFgHiJkLmNoPqRsTuVwXyZ0123456789abcdefghi"
    """
    charset = string.ascii_letters + string.digits
    random_part = "".join(secrets.choice(charset) for _ in range(45))
    return f"sk-{random_part}"
```

#### Token 狀態管理

```python
# Token 狀態常數
class TokenStatus:
    ENABLED = 1       # 啟用中
    DISABLED = 2      # 手動停用
    EXHAUSTED = 3     # 額度耗盡
    EXPIRED = 4       # 已過期

# 狀態轉換規則：
#
#  ENABLED ─── 手動操作 ───→ DISABLED
#     │                          │
#     │── 時間到期 ──→ EXPIRED   │
#     │                          │
#     │── 額度歸零 ──→ EXHAUSTED │
#     │                          │
#     ←─── 手動重新啟用 ─────────┘
```

#### CRUD 操作

```python
# api/services/token.py（續）

async def create_token(session: AsyncSession, user: "User", data: "TokenCreate") -> Token:
    """
    建立新 Token。
    1. 產生唯一的 sk-xxx key
    2. 設定所屬使用者
    3. 設定額度和過期時間
    """
    token = Token(
        user_id=user.id,
        key=generate_token_key(),
        name=data.name,
        remain_quota=data.remain_quota,
        unlimited_quota=data.unlimited_quota,
        expired_time=data.expired_time,
        model_limits_enabled=data.model_limits_enabled,
        model_limits=data.model_limits,
        group=data.group or user.group,  # 未指定時繼承使用者的群組
        created_time=int(datetime.now(timezone.utc).timestamp()),
    )
    session.add(token)
    await session.commit()
    await session.refresh(token)
    return token


async def get_user_tokens(session: AsyncSession, user: "User", page: int, per_page: int) -> tuple[list[Token], int]:
    """
    列出使用者的 Token 列表。
    普通使用者只能看自己的；管理員可以看所有的。
    """
    query = select(Token)
    if user.role < 10:
        query = query.where(Token.user_id == user.id)

    # 計算總數
    count_query = select(func.count()).select_from(query.subquery())
    total = (await session.exec(count_query)).one()

    # 分頁
    tokens = (await session.exec(
        query.offset((page - 1) * per_page).limit(per_page)
    )).all()

    return tokens, total


async def validate_token_for_relay(token: Token, model: str) -> None:
    """
    在 AI 代理請求時驗證 Token。
    由 token_auth dependency（Module 2）呼叫基本狀態檢查後，
    此函式進一步檢查模型限制。

    模型白名單邏輯：
    - model_limits_enabled=False → 允許所有模型
    - model_limits_enabled=True → 只允許 model_limits JSON 中列出的模型
    """
    if token.model_limits_enabled and token.model_limits:
        import json
        allowed_models = json.loads(token.model_limits)
        if model not in allowed_models:
            raise HTTPException(
                status_code=403,
                detail=f"Model '{model}' is not allowed by this token"
            )
```

### 5.6 File Structure

```
api/
├── models/
│   └── token.py         # Token SQLModel
├── schemas/
│   └── token.py         # TokenCreate, TokenUpdate, TokenResponse
├── routers/
│   └── token.py         # /api/token/* 路由
└── services/
    └── token.py         # generate_token_key, create_token, get_user_tokens, validate_token_for_relay
```

---

## Module 6: AI Relay Engine (OpenAI Only)

### 6.1 Overview

Relay Engine 是整個系統的核心——它接收 AI API 請求，選擇適當的上游 Channel，轉發請求並回傳結果。核心版只實作 **OpenAI 格式**（最常見的格式，大部分 provider 都兼容）。

**對應 new-api 原始碼：** `relay/` 目錄（整個轉發引擎）、`controller/relay.go`（路由入口）

### 6.2 Concepts

#### SSE（Server-Sent Events）是什麼？

你在前端可能用過或聽過 WebSocket。SSE 是類似但更簡單的技術——server 單向推送資料給 client。

```typescript
// 前端接收 SSE（你可能在 ChatGPT 的打字效果中見過）
const eventSource = new EventSource("/v1/chat/completions");
eventSource.onmessage = (event) => {
  const chunk = JSON.parse(event.data);
  // 每收到一個 chunk 就即時更新 UI
  appendToChat(chunk.choices[0].delta.content);
};
```

SSE 的特點：
- **單向**：server → client（不像 WebSocket 是雙向）
- **基於 HTTP**：不需要特殊協議
- **文字格式**：`data: {...}\n\n` 這樣的格式

在本系統中，當使用者請求 `stream: true` 時：
```
Client → [本系統] → [上游 OpenAI]
Client ← [本系統] ← [上游 OpenAI]  （SSE 逐 chunk 轉發）
```

#### Abstract Class / Adapter Pattern 是什麼？

```typescript
// 前端類比：你可能定義過 interface
interface PaymentMethod {
  charge(amount: number): Promise<boolean>;
  refund(amount: number): Promise<boolean>;
}

class CreditCard implements PaymentMethod { ... }
class PayPal implements PaymentMethod { ... }

// 使用時不關心具體實作
function processPayment(method: PaymentMethod, amount: number) {
  return method.charge(amount); // 統一呼叫介面
}
```

```python
# Python 的 Abstract Base Class（ABC）是同樣概念
from abc import ABC, abstractmethod

class BaseAdapter(ABC):
    @abstractmethod
    async def send_request(self, ...): ...

class OpenAIAdapter(BaseAdapter):
    async def send_request(self, ...):
        # OpenAI 的具體實作
        ...
```

Adapter Pattern 的好處：未來加新的 Provider（Claude、Gemini）時，只需新增一個 Adapter 類別，不用修改核心邏輯。

#### Async Streaming 是什麼？

同步程式就像排隊買咖啡——你必須站在櫃台等做好才能離開。非同步就像外送——你下單後可以做其他事，咖啡做好了通知你。

Streaming 則是另一個維度：不是等整杯咖啡做好，而是一口一口端給你。

```python
# 同步、非串流：等整個回應回來
response = requests.post(url, json=body)  # 等 10 秒
result = response.json()  # 一次拿到完整結果

# 非同步、串流：逐 chunk 接收
async with httpx.AsyncClient() as client:
    async with client.stream("POST", url, json=body) as response:
        async for chunk in response.aiter_lines():
            yield chunk  # 每收到一小塊就立即轉發給 client
```

### 6.3 Data Models

Relay Engine 不定義獨立的資料表。它使用：
- `Token` model（身份驗證）
- `Channel` model（上游設定）
- `Ability` model（Channel 選擇）
- `Log` model（請求日誌，Module 8）

以下是 Relay 內部使用的資料結構（不存 DB）：

```python
# api/relay/base.py
from pydantic import BaseModel

class RelayContext(BaseModel):
    """
    請求上下文——貫穿整個 relay 生命週期的資料容器。
    類比：React 的 Context，在元件樹中傳遞共享資料。
    """
    user_id: int
    token_id: int
    token_key: str
    group: str
    model: str                    # 使用者請求的模型名稱
    actual_model: str = ""        # model_mapping 後的實際名稱
    channel_id: int = 0
    channel_type: int = 0
    is_stream: bool = False
    request_body: dict = {}
    pre_consumed_quota: int = 0   # 預扣額度（用於 refund）
    prompt_tokens: int = 0
    completion_tokens: int = 0
    request_id: str = ""          # 請求追蹤 ID
    start_time: float = 0.0      # 請求開始時間
```

### 6.4 API Endpoints

| Method | Path | 說明 | Auth | 詳細規格 |
|--------|------|------|------|----------|
| POST | `/v1/chat/completions` | AI 聊天補全（核心） | token_auth | `docs/api/core-api.md` |
| GET | `/v1/models` | 列出可用模型 | token_auth | `docs/api/core-api.md` |

### 6.5 Service Layer Logic

#### 請求生命週期（核心流程）

```
POST /v1/chat/completions
  │
  ├─ 1. TokenAuth：驗證 API key (sk-xxx) → 取得 Token + User
  │
  ├─ 2. ParseRequest：解析請求 body，提取 model、stream 等參數
  │
  ├─ 3. ValidateToken：檢查 Token 的模型白名單
  │
  ├─ 4. SelectChannel：透過 Ability 表選擇一個可用 Channel
  │       ↳ services/channel.py::select_channel()
  │
  ├─ 5. PreConsume：預扣額度（樂觀扣款）
  │       ↳ services/billing.py::pre_consume()
  │
  ├─ 6. ForwardRequest：轉發請求到上游 Provider
  │       ├─ 非串流 (stream=false)：
  │       │   ↳ httpx.post() → 等待完整回應 → 解析 usage → 回傳 JSON
  │       └─ 串流 (stream=true)：
  │           ↳ httpx.stream() → 逐 chunk 用 SSE 轉發 → 最後 chunk 解析 usage
  │
  ├─ 7. Settle：根據實際 token 用量結算
  │       ↳ services/billing.py::settle()
  │
  ├─ 8. Log：記錄請求日誌
  │       ↳ services/log.py::create_log()
  │
  └─ 9. Error Handling：
          ├─ Refund：退回預扣額度 → services/billing.py::refund()
          ├─ AutoBan：標記失敗 Channel → services/channel.py::auto_ban_channel()
          └─ Retry：換一個 Channel 重試（最多 N 次）
```

#### Provider Adapter（BaseAdapter）

```python
# api/relay/base.py
from abc import ABC, abstractmethod
from typing import AsyncIterator
import httpx

class BaseAdapter(ABC):
    """
    Provider adapter 抽象基底類別。
    每個上游 Provider 實作一個子類別。
    核心版只有 OpenAIAdapter。
    """

    @abstractmethod
    def convert_request(self, ctx: RelayContext) -> tuple[str, dict, dict]:
        """
        將統一格式轉換為 Provider 特定格式。
        回傳 (url, headers, body)
        """
        ...

    @abstractmethod
    async def send_request(self, ctx: RelayContext) -> httpx.Response:
        """
        發送非串流請求，回傳完整回應。
        """
        ...

    @abstractmethod
    async def handle_stream(self, ctx: RelayContext) -> AsyncIterator[str]:
        """
        處理串流請求，yield 每個 SSE chunk。
        """
        ...

    @abstractmethod
    def convert_response(self, ctx: RelayContext, response: dict) -> dict:
        """
        將 Provider 回應轉換為統一的 OpenAI 格式。
        """
        ...

    @abstractmethod
    def extract_usage(self, response: dict) -> tuple[int, int]:
        """
        從回應中提取 token 用量。
        回傳 (prompt_tokens, completion_tokens)
        """
        ...
```

#### OpenAI Adapter（核心版唯一 Adapter）

```python
# api/relay/openai.py
import httpx
from typing import AsyncIterator
from api.relay.base import BaseAdapter, RelayContext

class OpenAIAdapter(BaseAdapter):
    """
    OpenAI 格式的 adapter。
    因為 OpenAI 格式是本系統的標準格式，大部分方法是 passthrough（直接透傳）。
    """

    def convert_request(self, ctx: RelayContext) -> tuple[str, dict, dict]:
        """OpenAI 格式無需轉換，直接透傳。"""
        channel = ctx._channel  # 內部引用，由 relay service 注入
        base_url = channel.base_url or "https://api.openai.com"
        api_key = channel.key.split("\n")[0].strip()  # 取第一個 key

        url = f"{base_url}/v1/chat/completions"
        headers = {
            "Authorization": f"Bearer {api_key}",
            "Content-Type": "application/json",
        }

        # 使用 model_mapping 後的模型名稱
        body = ctx.request_body.copy()
        body["model"] = ctx.actual_model

        return url, headers, body

    async def send_request(self, ctx: RelayContext) -> httpx.Response:
        """
        非串流請求。
        """
        url, headers, body = self.convert_request(ctx)

        async with httpx.AsyncClient(timeout=120.0) as client:
            response = await client.post(url, headers=headers, json=body)

        if response.status_code != 200:
            raise UpstreamError(response.status_code, response.text)

        return response

    async def handle_stream(self, ctx: RelayContext) -> AsyncIterator[str]:
        """
        串流請求。逐行讀取上游 SSE，直接轉發給 client。

        上游 SSE 格式：
          data: {"id":"chatcmpl-xxx","choices":[{"delta":{"content":"Hello"}}]}
          data: {"id":"chatcmpl-xxx","choices":[{"delta":{"content":" world"}}]}
          data: [DONE]
        """
        url, headers, body = self.convert_request(ctx)
        body["stream"] = True

        async with httpx.AsyncClient(timeout=120.0) as client:
            async with client.stream("POST", url, headers=headers, json=body) as response:
                if response.status_code != 200:
                    error_body = await response.aread()
                    raise UpstreamError(response.status_code, error_body.decode())

                async for line in response.aiter_lines():
                    if not line.startswith("data: "):
                        continue

                    data = line[6:]  # 去掉 "data: " 前綴

                    if data == "[DONE]":
                        yield "data: [DONE]\n\n"
                        break

                    # 嘗試從最後一個 chunk 提取 usage
                    try:
                        chunk = json.loads(data)
                        if "usage" in chunk:
                            ctx.prompt_tokens = chunk["usage"].get("prompt_tokens", 0)
                            ctx.completion_tokens = chunk["usage"].get("completion_tokens", 0)
                    except json.JSONDecodeError:
                        pass

                    yield f"data: {data}\n\n"

    def convert_response(self, ctx: RelayContext, response: dict) -> dict:
        """OpenAI 格式無需轉換。"""
        return response

    def extract_usage(self, response: dict) -> tuple[int, int]:
        """從 OpenAI 回應中提取 usage。"""
        usage = response.get("usage", {})
        return usage.get("prompt_tokens", 0), usage.get("completion_tokens", 0)
```

#### Relay Service（核心流程實作）

```python
# api/services/relay.py
import json
import time
import uuid
from fastapi import Request
from fastapi.responses import JSONResponse
from sse_starlette.sse import EventSourceResponse
from sqlalchemy.ext.asyncio import AsyncSession

from api.relay.base import RelayContext
from api.relay.openai import OpenAIAdapter
from api.services.channel import select_channel, get_model_name_after_mapping, auto_ban_channel
from api.services.billing import pre_consume, settle, refund
from api.services.log import create_relay_log
from api.services.token import validate_token_for_relay

MAX_RETRY = 3  # 最大重試次數

async def handle_chat_completions(
    request: Request,
    token: "Token",
    session: AsyncSession,
) -> JSONResponse | EventSourceResponse:
    """
    處理 /v1/chat/completions 請求的核心函式。

    完整生命週期：
    1. 解析請求 → 2. 驗證 Token → 3. 選擇 Channel → 4. 預扣額度
    → 5. 轉發請求 → 6. 結算 → 7. 記錄日誌
    錯誤時：退款 → 自動停用 → 重試
    """
    # --- 1. 解析請求 ---
    body = await request.json()
    model = body.get("model", "")
    is_stream = body.get("stream", False)

    if not model:
        raise HTTPException(status_code=400, detail="Model is required")

    # --- 2. 驗證 Token 模型限制 ---
    await validate_token_for_relay(token, model)

    # 確定使用者群組（Token 的 group 優先，否則用 User 的 group）
    user = await session.get(User, token.user_id)
    group = token.group if token.group else user.group

    # 建立請求上下文
    ctx = RelayContext(
        user_id=token.user_id,
        token_id=token.id,
        token_key=token.key,
        group=group,
        model=model,
        is_stream=is_stream,
        request_body=body,
        request_id=str(uuid.uuid4()),
        start_time=time.time(),
    )

    # --- 重試迴圈 ---
    last_error = None
    tried_channel_ids: set[int] = set()

    for attempt in range(MAX_RETRY):
        try:
            # --- 3. 選擇 Channel（排除已嘗試的） ---
            channel = await select_channel(session, group, model, exclude_ids=tried_channel_ids)
            tried_channel_ids.add(channel.id)

            ctx.channel_id = channel.id
            ctx.channel_type = channel.type
            ctx.actual_model = await get_model_name_after_mapping(channel, model)

            # --- 4. 預扣額度 ---
            ctx.pre_consumed_quota = await pre_consume(session, user, token, ctx)

            # 建立 adapter
            adapter = OpenAIAdapter()
            adapter._channel = channel  # 注入 channel 引用

            if is_stream:
                # --- 5a. 串流請求 ---
                async def stream_generator():
                    try:
                        async for chunk in adapter.handle_stream(ctx):
                            yield chunk

                        # --- 6. 結算 ---
                        await settle(session, user, token, channel, ctx)
                        # --- 7. 記錄日誌 ---
                        await create_relay_log(session, ctx)

                    except Exception as e:
                        # 串流中出錯：退款 + 記錄
                        await refund(session, user, token, ctx)
                        await create_relay_log(session, ctx, error=str(e))
                        yield f"data: {json.dumps({'error': {'message': str(e)}})}\n\n"
                        yield "data: [DONE]\n\n"

                return EventSourceResponse(stream_generator())

            else:
                # --- 5b. 非串流請求 ---
                response = await adapter.send_request(ctx)
                result = response.json()

                # 提取 usage
                ctx.prompt_tokens, ctx.completion_tokens = adapter.extract_usage(result)

                # --- 6. 結算 ---
                await settle(session, user, token, channel, ctx)

                # --- 7. 記錄日誌 ---
                await create_relay_log(session, ctx)

                return JSONResponse(content=result)

        except HTTPException:
            raise  # 不重試客戶端錯誤（400, 403 等）

        except Exception as e:
            last_error = e
            # --- 退款 ---
            if ctx.pre_consumed_quota > 0:
                await refund(session, user, token, ctx)
                ctx.pre_consumed_quota = 0
            # --- 自動停用 ---
            if channel:
                await auto_ban_channel(session, channel.id)
            # 繼續重試...

    # 所有重試都失敗
    raise HTTPException(status_code=502, detail=f"All channels failed: {last_error}")


async def list_available_models(token: "Token", session: AsyncSession) -> list[dict]:
    """
    GET /v1/models — 列出此 Token 可用的模型。
    根據 Token 的 group 和 model_limits 過濾。
    """
    group = token.group or (await session.get(User, token.user_id)).group

    # 查詢 Ability 表中該 group 可用的所有模型
    query = (
        select(Ability.model)
        .where(Ability.group == group, Ability.enabled == True)
        .distinct()
    )
    models = (await session.exec(query)).all()

    # 如果 Token 有模型白名單，進一步過濾
    if token.model_limits_enabled and token.model_limits:
        allowed = json.loads(token.model_limits)
        models = [m for m in models if m in allowed]

    # 回傳 OpenAI 格式
    return [
        {
            "id": model_name,
            "object": "model",
            "created": 0,
            "owned_by": "any-runner",
        }
        for model_name in sorted(models)
    ]
```

#### 錯誤處理策略

| 錯誤類型 | HTTP Status | 處理方式 |
|----------|-------------|----------|
| 請求格式錯誤（缺 model） | 400 | 直接回傳錯誤，不重試 |
| Token 驗證失敗 | 401/403 | 直接回傳錯誤，不重試 |
| 無可用 Channel | 503 | 直接回傳錯誤，不重試 |
| 上游 Provider 錯誤 | 502 | 退款 + 自動停用 Channel + 重試 |
| 網路超時 | 502 | 退款 + 自動停用 Channel + 重試 |
| 額度不足 | 403 | 直接回傳錯誤，不重試 |

### 6.6 File Structure

```
api/
├── relay/
│   ├── __init__.py
│   ├── base.py          # BaseAdapter ABC, RelayContext dataclass
│   └── openai.py        # OpenAIAdapter（核心版唯一 adapter）
├── services/
│   └── relay.py         # handle_chat_completions, list_available_models
└── routers/
    └── relay.py         # POST /v1/chat/completions, GET /v1/models
```

---

## Module 7: Billing System

### 7.1 Overview

三階段計費系統：預扣（PreConsume）→ 結算（Settle）→ 退款（Refund）。管理使用者和 Token 的額度消耗。

**對應 new-api 原始碼：** `service/billing.go`（計費邏輯）

### 7.2 Concepts

#### Optimistic Deduction（樂觀扣款）是什麼？為什麼要預扣？

想像你去餐廳吃飯：

1. **悲觀扣款**：吃完飯算好帳才從信用卡扣錢。問題：如果信用卡額度不足，飯已經吃了怎麼辦？
2. **樂觀扣款（本系統）**：先從信用卡授權一筆預估金額，吃完再結算實際金額。

```
┌─────────┐    ┌──────────┐    ┌─────────┐
│ PreConsume│───→│ AI 請求  │───→│ Settle  │
│ 預扣 $10 │    │ 實際花 $7│    │ 退差 $3 │
└─────────┘    └──────────┘    └─────────┘

如果 AI 請求失敗：
┌─────────┐    ┌──────────┐    ┌─────────┐
│ PreConsume│───→│ AI 請求  │───→│ Refund  │
│ 預扣 $10 │    │  失敗 ✗  │    │ 退全 $10│
└─────────┘    └──────────┘    └─────────┘
```

為什麼不等結果出來再扣？因為：
- AI 請求可能需要幾十秒
- 在這段時間內，使用者可能發起多個請求
- 如果不先扣，可能會「超額消費」

#### 額度單位

額度使用「最小單位」，類似貨幣的「分」。例如 `quota = 500000` 代表 500000 個最小單位。

模型定價存在 Option 表中，格式為 JSON：
```json
{
  "gpt-4o": {"prompt": 2.5, "completion": 10.0},
  "gpt-3.5-turbo": {"prompt": 0.5, "completion": 1.5}
}
```

### 7.3 Data Models

計費系統不定義獨立的資料表。它操作以下 model 的額度欄位：
- `User.quota`（可用額度）、`User.used_quota`（已消耗額度）
- `Token.remain_quota`（剩餘額度）、`Token.used_quota`（已消耗額度）
- `Channel.used_quota`（Channel 消耗額度）

模型定價儲存在 `Option` 表（Module 9）。

### 7.4 API Endpoints

計費系統沒有獨立的 API endpoint。它作為 Service Layer 被 Relay Engine 內部呼叫。

### 7.5 Service Layer Logic

#### 完整計費邏輯

```python
# api/services/billing.py
from sqlalchemy.ext.asyncio import AsyncSession
from api.services.option import get_model_pricing

# --- 定價相關 ---

def estimate_quota(model: str, prompt_tokens_estimate: int) -> int:
    """
    預估額度消耗。
    在 PreConsume 階段呼叫，此時還不知道 completion tokens。
    使用預設估計（例如 prompt tokens 的 2 倍作為總 tokens）。
    """
    pricing = get_model_pricing(model)
    if not pricing:
        return 0

    # 預估 completion tokens = prompt tokens（保守估計）
    estimated_completion = prompt_tokens_estimate
    quota = int(
        prompt_tokens_estimate * pricing["prompt"]
        + estimated_completion * pricing["completion"]
    )
    return max(quota, 1)  # 至少消耗 1 單位


def calculate_quota(model: str, prompt_tokens: int, completion_tokens: int) -> int:
    """
    計算實際額度消耗。
    在 Settle 階段呼叫，此時知道精確的 token 用量。
    """
    pricing = get_model_pricing(model)
    if not pricing:
        return 0

    quota = int(
        prompt_tokens * pricing["prompt"]
        + completion_tokens * pricing["completion"]
    )
    return max(quota, 1)


# --- 三階段計費 ---

async def pre_consume(
    session: AsyncSession,
    user: "User",
    token: "Token",
    ctx: "RelayContext",
) -> int:
    """
    Phase 1: PreConsume — 預扣額度。

    流程：
    1. 估算 prompt tokens（從 request body 的 messages 長度粗估）
    2. 計算預估額度
    3. 檢查使用者額度是否足夠
    4. 檢查 Token 額度是否足夠（非無限額度時）
    5. 扣減額度
    6. 回傳預扣金額（供後續 refund 使用）
    """
    # 粗估 prompt tokens（每個字元約 0.25 tokens，取 messages 總字元數）
    messages = ctx.request_body.get("messages", [])
    char_count = sum(len(str(m.get("content", ""))) for m in messages)
    estimated_prompt_tokens = max(char_count // 4, 1)

    # 計算預估額度
    estimated_quota = estimate_quota(ctx.model, estimated_prompt_tokens)

    if estimated_quota <= 0:
        return 0

    # 檢查使用者額度
    if user.quota < estimated_quota:
        raise HTTPException(status_code=403, detail="User quota is insufficient")

    # 檢查 Token 額度
    if not token.unlimited_quota and token.remain_quota < estimated_quota:
        raise HTTPException(status_code=403, detail="Token quota is insufficient")

    # 扣減使用者額度
    user.quota -= estimated_quota
    session.add(user)

    # 扣減 Token 額度
    if not token.unlimited_quota:
        token.remain_quota -= estimated_quota
        session.add(token)

    await session.commit()

    return estimated_quota


async def settle(
    session: AsyncSession,
    user: "User",
    token: "Token",
    channel: "Channel",
    ctx: "RelayContext",
) -> None:
    """
    Phase 2: Settle — 結算實際消耗。

    流程：
    1. 根據實際 prompt_tokens + completion_tokens 計算真實額度
    2. 計算差額（pre_consumed - actual）
    3. 如果預扣多了，退回差額；如果預扣少了，再扣差額
    4. 累加 used_quota
    5. 累加 request_count
    """
    actual_quota = calculate_quota(ctx.model, ctx.prompt_tokens, ctx.completion_tokens)
    diff = ctx.pre_consumed_quota - actual_quota

    if diff > 0:
        # 預扣多了，退回差額
        user.quota += diff
        if not token.unlimited_quota:
            token.remain_quota += diff
    elif diff < 0:
        # 預扣少了，再扣差額
        user.quota += diff  # diff 是負數，所以 += 等於扣減
        if not token.unlimited_quota:
            token.remain_quota += diff

    # 累加已消耗額度
    user.used_quota += actual_quota
    user.request_count += 1
    token.used_quota += actual_quota
    channel.used_quota += actual_quota

    session.add(user)
    session.add(token)
    session.add(channel)
    await session.commit()

    # 檢查 Token 額度是否耗盡
    if not token.unlimited_quota and token.remain_quota <= 0:
        token.status = 3  # EXHAUSTED
        session.add(token)
        await session.commit()


async def refund(
    session: AsyncSession,
    user: "User",
    token: "Token",
    ctx: "RelayContext",
) -> None:
    """
    Phase 3: Refund — 退回預扣額度（請求失敗時呼叫）。

    完整退回 pre_consumed_quota 給使用者和 Token。
    """
    if ctx.pre_consumed_quota <= 0:
        return

    user.quota += ctx.pre_consumed_quota
    session.add(user)

    if not token.unlimited_quota:
        token.remain_quota += ctx.pre_consumed_quota
        session.add(token)

    await session.commit()
```

### 7.6 File Structure

```
api/
└── services/
    └── billing.py       # estimate_quota, calculate_quota, pre_consume, settle, refund
```

---

## Module 8: Logging & Statistics

### 8.1 Overview

記錄每個 AI 代理請求的詳細資訊，提供查詢和統計功能。

**對應 new-api 原始碼：** `model/log.go`（Log ORM）、`controller/log.go`（查詢 API）

### 8.2 Concepts

#### Data Aggregation（資料聚合）是什麼？

前端類比：你用 `Array.reduce()` 或 `Array.groupBy()` 來統計資料。

```typescript
// 前端：統計每個模型的使用量
const logs = [
  { model: "gpt-4o", quota: 100 },
  { model: "gpt-4o", quota: 200 },
  { model: "gpt-3.5", quota: 50 },
];

const byModel = logs.reduce((acc, log) => {
  acc[log.model] = (acc[log.model] || 0) + log.quota;
  return acc;
}, {}); // { "gpt-4o": 300, "gpt-3.5": 50 }
```

後端在資料庫層做同樣的事，但用 SQL 的 `GROUP BY`：

```sql
-- SQL：統計每個模型的使用量
SELECT model_name, SUM(quota), COUNT(*)
FROM logs
WHERE created_at BETWEEN ? AND ?
GROUP BY model_name
```

在 Python 中用 SQLModel/SQLAlchemy 表達：

```python
# Python ORM 對應
query = (
    select(
        Log.model_name,
        func.sum(Log.quota).label("total_quota"),
        func.count().label("request_count"),
    )
    .where(Log.created_at.between(start, end))
    .group_by(Log.model_name)
)
```

`GROUP BY` 就是 SQL 版的 `Array.groupBy()` + `reduce()`。

### 8.3 Data Models (SQLModel)

```python
# api/models/log.py
from sqlmodel import SQLModel, Field
from typing import Optional

class Log(SQLModel, table=True):
    __tablename__ = "logs"

    id: Optional[int] = Field(default=None, primary_key=True)
    user_id: int = Field(index=True)
    created_at: int = Field(index=True)  # Unix timestamp
    type: int = Field(default=1, index=True)  # 日誌類型
    content: str = Field(default="", sa_type=Text)  # 日誌內容/錯誤訊息
    username: str = Field(default="", index=True)  # 冗餘欄位，方便查詢
    token_name: str = Field(default="", index=True)  # 冗餘欄位
    model_name: str = Field(default="", index=True)
    quota: int = Field(default=0)  # 消耗額度
    prompt_tokens: int = Field(default=0)
    completion_tokens: int = Field(default=0)
    use_time: int = Field(default=0)  # 請求耗時 ms
    is_stream: bool = Field(default=False)
    channel_id: int = Field(default=0, index=True)
    token_id: int = Field(default=0, index=True)
    group: str = Field(default="", index=True)
    ip: str = Field(default="", index=True)  # Client IP
    request_id: str = Field(default="", max_length=64, index=True)
```

> **為什麼有冗餘欄位（username、token_name）？** 日誌查詢頻率高，如果每次都 JOIN User 表和 Token 表會很慢。把常用的顯示欄位直接存在 Log 表裡，用「空間換時間」。前端類比：React 中的 denormalize state——把嵌套資料攤平方便渲染。

### 8.4 API Endpoints

| Method | Path | 說明 | Auth | 詳細規格 |
|--------|------|------|------|----------|
| GET | `/api/log/` | 查詢日誌列表（分頁 + 過濾） | user_auth | `docs/api/core-api.md` |
| GET | `/api/log/self` | 查詢自己的日誌 | user_auth | `docs/api/core-api.md` |
| GET | `/api/log/search` | 搜尋日誌 | require_admin | `docs/api/core-api.md` |
| GET | `/api/data/dashboard` | Dashboard 統計摘要 | require_admin | `docs/api/core-api.md` |
| GET | `/api/data/model_stat` | 模型使用量統計 | user_auth | `docs/api/core-api.md` |

### 8.5 Service Layer Logic

#### 日誌寫入

```python
# api/services/log.py
from api.models.log import Log

async def create_relay_log(
    session: AsyncSession,
    ctx: "RelayContext",
    error: str = "",
) -> None:
    """
    在 Relay 請求完成後（不論成功或失敗）建立日誌記錄。

    參數來自 RelayContext，在請求生命週期中逐步填入。
    """
    user = await session.get(User, ctx.user_id)
    token = await session.get(Token, ctx.token_id)
    elapsed = int((time.time() - ctx.start_time) * 1000)  # 毫秒

    log = Log(
        user_id=ctx.user_id,
        created_at=int(time.time()),
        type=2 if error else 1,  # 1=成功, 2=失敗
        content=error,
        username=user.username if user else "",
        token_name=token.name if token else "",
        model_name=ctx.model,
        quota=ctx.pre_consumed_quota if not error else 0,
        prompt_tokens=ctx.prompt_tokens,
        completion_tokens=ctx.completion_tokens,
        use_time=elapsed,
        is_stream=ctx.is_stream,
        channel_id=ctx.channel_id,
        token_id=ctx.token_id,
        group=ctx.group,
        request_id=ctx.request_id,
    )
    session.add(log)
    await session.commit()
```

#### 日誌查詢（分頁 + 過濾）

```python
# api/services/log.py（續）

async def get_logs(
    session: AsyncSession,
    user: "User",
    page: int = 1,
    per_page: int = 20,
    model_name: str = "",
    channel_id: int = 0,
    start_time: int = 0,
    end_time: int = 0,
    token_name: str = "",
) -> tuple[list[Log], int]:
    """
    查詢日誌列表，支援多種過濾條件。
    普通使用者只能看自己的日誌。
    """
    query = select(Log)

    # 普通使用者只能看自己的
    if user.role < 10:
        query = query.where(Log.user_id == user.id)

    # 過濾條件
    if model_name:
        query = query.where(Log.model_name == model_name)
    if channel_id:
        query = query.where(Log.channel_id == channel_id)
    if start_time:
        query = query.where(Log.created_at >= start_time)
    if end_time:
        query = query.where(Log.created_at <= end_time)
    if token_name:
        query = query.where(Log.token_name.contains(token_name))

    # 計算總數
    count_query = select(func.count()).select_from(query.subquery())
    total = (await session.exec(count_query)).one()

    # 分頁（按時間倒序）
    query = query.order_by(Log.created_at.desc())
    query = query.offset((page - 1) * per_page).limit(per_page)
    logs = (await session.exec(query)).all()

    return logs, total
```

#### 統計聚合

```python
# api/services/log.py（續）

async def get_model_statistics(
    session: AsyncSession,
    user: "User",
    start_time: int,
    end_time: int,
) -> list[dict]:
    """
    按模型統計使用量。
    回傳每個模型在時間範圍內的總額度、總請求數、token 用量。
    """
    query = (
        select(
            Log.model_name,
            func.sum(Log.quota).label("total_quota"),
            func.count().label("request_count"),
            func.sum(Log.prompt_tokens).label("total_prompt_tokens"),
            func.sum(Log.completion_tokens).label("total_completion_tokens"),
        )
        .where(Log.created_at.between(start_time, end_time))
        .group_by(Log.model_name)
    )

    # 普通使用者只看自己的
    if user.role < 10:
        query = query.where(Log.user_id == user.id)

    results = (await session.exec(query)).all()

    return [
        {
            "model": row.model_name,
            "quota": row.total_quota or 0,
            "count": row.request_count or 0,
            "prompt_tokens": row.total_prompt_tokens or 0,
            "completion_tokens": row.total_completion_tokens or 0,
        }
        for row in results
    ]


async def get_dashboard_stats(session: AsyncSession) -> dict:
    """
    Dashboard 統計摘要（僅管理員）。
    回傳系統總覽數據。
    """
    user_count = (await session.exec(select(func.count()).select_from(User))).one()
    channel_count = (await session.exec(select(func.count()).select_from(Channel))).one()
    token_count = (await session.exec(select(func.count()).select_from(Token))).one()
    total_quota = (await session.exec(select(func.sum(User.used_quota)))).one() or 0

    return {
        "user_count": user_count,
        "channel_count": channel_count,
        "token_count": token_count,
        "total_quota_used": total_quota,
    }
```

### 8.6 File Structure

```
api/
├── models/
│   └── log.py           # Log SQLModel
├── schemas/
│   └── log.py           # LogQuery（過濾參數）, LogResponse, StatisticsResponse
├── routers/
│   ├── log.py           # /api/log/* 路由
│   └── statistics.py    # /api/data/* 路由
└── services/
    └── log.py           # create_relay_log, get_logs, get_model_statistics, get_dashboard_stats
```

---

## Module 9: System Settings

### 9.1 Overview

Key-Value 格式的系統設定表，搭配記憶體快取。控制系統行為（是否開放註冊、預設額度、模型定價等）。

**對應 new-api 原始碼：** `model/option.go`（Option ORM + 快取）、`controller/option.go`（CRUD API）

### 9.2 Concepts

#### KV Store（Key-Value 存儲）是什麼？

前端開發者每天都在用 KV Store：

```typescript
// 前端的 KV Store
localStorage.setItem("theme", "dark");    // key="theme", value="dark"
localStorage.getItem("theme");            // "dark"

// 更複雜的值用 JSON
localStorage.setItem("settings", JSON.stringify({ fontSize: 14, lang: "zh" }));
```

後端的 Option 表就是一個持久化的 KV Store：

```
Option 表：
| key               | value                                           |
|--------------------|-------------------------------------------------|
| system_name        | "Any Runner"                                    |
| register_enabled   | "true"                                          |
| default_quota      | "100000"                                        |
| model_pricing      | '{"gpt-4o":{"prompt":2.5,"completion":10.0}}' |
```

#### 為什麼要 In-Memory Cache？

資料庫查詢需要網路往返（通常 1-5ms），而記憶體存取只需要幾奈秒。系統設定被頻繁讀取（每個 AI 請求都要查模型定價），所以用記憶體快取避免大量 DB 查詢。

```
沒有快取：
每個請求 → 查 DB → 1-5ms 延遲

有快取：
啟動時 → 載入所有 Option 到 dict
每個請求 → 查 dict → 幾乎 0 延遲
修改 Option → 更新 DB + 更新 dict
```

```typescript
// 前端類比：React 的 useMemo 或 state cache
const [settings, setSettings] = useState<Record<string, string>>({});

// 初始載入
useEffect(() => {
  fetch("/api/options").then(res => res.json()).then(setSettings);
}, []);

// 讀取設定（直接從 state 讀，不重新 fetch）
const theme = settings["theme"];
```

### 9.3 Data Models (SQLModel)

```python
# api/models/option.py
from sqlmodel import SQLModel, Field

class Option(SQLModel, table=True):
    """
    系統設定表。簡單的 Key-Value 結構。
    key 為主鍵，value 存為 Text（JSON 字串也存這裡）。
    """
    __tablename__ = "options"

    key: str = Field(primary_key=True)
    value: str = Field(default="", sa_type=Text)
```

### 9.4 API Endpoints

| Method | Path | 說明 | Auth | 詳細規格 |
|--------|------|------|------|----------|
| GET | `/api/option/` | 取得所有系統設定 | require_admin | `docs/api/core-api.md` |
| PUT | `/api/option/` | 更新系統設定 | require_admin | `docs/api/core-api.md` |

### 9.5 Service Layer Logic

#### In-Memory Cache

```python
# api/services/option.py
from sqlmodel import select
from sqlalchemy.ext.asyncio import AsyncSession

# --- 全域快取 ---
# 類比：全域的 React state，但不是 reactive 的
_option_cache: dict[str, str] = {}


# --- 預設系統設定 ---
DEFAULT_OPTIONS: dict[str, str] = {
    "system_name": "Any Runner",
    "register_enabled": "true",
    "default_quota": "0",
    "model_pricing": "{}",
    "retry_times": "3",
    "display_token_stat": "true",
}


async def init_option_cache(session: AsyncSession) -> None:
    """
    啟動時載入所有 Option 到記憶體快取。
    在 FastAPI lifespan 的 startup 階段呼叫。

    流程：
    1. 先用 DEFAULT_OPTIONS 初始化快取
    2. 從 DB 讀取所有 Option，覆蓋預設值
    3. 如果 DB 中缺少某些預設項目，寫入 DB
    """
    global _option_cache

    # 1. 載入預設值
    _option_cache = DEFAULT_OPTIONS.copy()

    # 2. 從 DB 讀取
    results = (await session.exec(select(Option))).all()
    for opt in results:
        _option_cache[opt.key] = opt.value

    # 3. 補齊缺少的預設值
    existing_keys = {opt.key for opt in results}
    for key, value in DEFAULT_OPTIONS.items():
        if key not in existing_keys:
            session.add(Option(key=key, value=value))

    await session.commit()


def get_option(key: str, default: str = "") -> str:
    """
    從快取讀取設定值。
    不存取 DB，零延遲。
    """
    return _option_cache.get(key, default)


def get_option_as_bool(key: str, default: bool = False) -> bool:
    """讀取布林值設定。"""
    value = _option_cache.get(key, str(default).lower())
    return value.lower() in ("true", "1", "yes")


def get_option_as_int(key: str, default: int = 0) -> int:
    """讀取整數值設定。"""
    try:
        return int(_option_cache.get(key, str(default)))
    except ValueError:
        return default


async def update_options(session: AsyncSession, updates: dict[str, str]) -> None:
    """
    批次更新系統設定。
    同時更新 DB 和記憶體快取。

    這裡的順序很重要：先寫 DB，成功後才更新快取。
    如果反過來（先更新快取再寫 DB），DB 寫入失敗時會導致快取和 DB 不一致。
    """
    for key, value in updates.items():
        # 更新或建立 DB 記錄
        existing = await session.get(Option, key)
        if existing:
            existing.value = value
            session.add(existing)
        else:
            session.add(Option(key=key, value=value))

    await session.commit()

    # 寫入成功後才更新快取
    _option_cache.update(updates)


# --- 模型定價的便利方法 ---

def get_model_pricing(model: str) -> dict | None:
    """
    取得模型定價。

    Option 表中 key="model_pricing" 的值是 JSON：
    {
      "gpt-4o": {"prompt": 2.5, "completion": 10.0},
      "gpt-3.5-turbo": {"prompt": 0.5, "completion": 1.5}
    }

    回傳 {"prompt": 2.5, "completion": 10.0} 或 None。
    """
    import json
    pricing_str = _option_cache.get("model_pricing", "{}")
    try:
        pricing = json.loads(pricing_str)
        return pricing.get(model)
    except json.JSONDecodeError:
        return None
```

#### 與 Lifespan 的整合

```python
# api/main.py（補充 Module 1 的 lifespan）
@asynccontextmanager
async def lifespan(app: FastAPI):
    # Startup
    async with async_session_factory() as session:
        await init_option_cache(session)       # 載入系統設定到快取
        await ensure_root_user_exists(session)  # 確保 root 使用者存在
    yield
    # Shutdown
    await engine.dispose()
```

#### 常用系統設定一覽

| Key | 型別 | 預設值 | 說明 |
|-----|------|--------|------|
| `system_name` | string | "Any Runner" | 系統名稱（顯示在 UI） |
| `register_enabled` | bool | "true" | 是否開放註冊 |
| `default_quota` | int | "0" | 新使用者預設額度 |
| `model_pricing` | JSON | "{}" | 模型定價表 |
| `retry_times` | int | "3" | AI 請求重試次數 |
| `display_token_stat` | bool | "true" | 是否在前端顯示 Token 統計 |

### 9.6 File Structure

```
api/
├── models/
│   └── option.py        # Option SQLModel
├── routers/
│   └── option.py        # GET /api/option/, PUT /api/option/
└── services/
    └── option.py        # init_option_cache, get_option, update_options, get_model_pricing
```

---

## Appendix: Complete File Structure

```
api/
├── main.py                    # FastAPI app 入口、lifespan、CORS、路由掛載
├── config.py                  # pydantic-settings 環境設定
├── database.py                # async engine、session factory、get_session
│
├── models/                    # SQLModel 資料模型
│   ├── __init__.py            # 匯出所有 model
│   ├── user.py                # User
│   ├── channel.py             # Channel
│   ├── token.py               # Token
│   ├── ability.py             # Ability（複合主鍵）
│   ├── log.py                 # Log
│   └── option.py              # Option
│
├── schemas/                   # Pydantic request/response schemas
│   ├── __init__.py
│   ├── user.py                # UserCreate, UserUpdate, UserResponse
│   ├── channel.py             # ChannelCreate, ChannelUpdate, ChannelResponse
│   ├── token.py               # TokenCreate, TokenUpdate, TokenResponse
│   ├── log.py                 # LogQuery, LogResponse, StatisticsResponse
│   └── common.py              # PaginatedResponse, ErrorResponse
│
├── routers/                   # FastAPI APIRouter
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
│   ├── auth.py                # JWT、密碼雜湊
│   ├── user.py                # User CRUD
│   ├── channel.py             # Channel 選擇、Ability 同步
│   ├── token.py               # Token 驗證、key 生成
│   ├── billing.py             # PreConsume / Settle / Refund
│   ├── relay.py               # Relay 請求處理
│   ├── log.py                 # 日誌寫入、統計聚合
│   └── option.py              # Option 快取
│
├── middleware/                 # FastAPI dependencies
│   ├── __init__.py
│   └── auth.py                # token_auth, user_auth, require_admin
│
├── relay/                     # AI Provider adapters
│   ├── __init__.py
│   ├── base.py                # BaseAdapter ABC, RelayContext
│   └── openai.py              # OpenAIAdapter
│
└── alembic/                   # DB migration
    ├── alembic.ini
    ├── env.py
    └── versions/
```
