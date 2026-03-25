# Any-runner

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
