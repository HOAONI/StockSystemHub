# 三仓库从零安装指南

这是整套系统的主安装文档。

适用范围：

- 适用于把 `Frontend_stock`、`Backend_stock`、`Agent_stock` 这 3 个 GitHub 仓库克隆到同一父目录后的本地开发联调。
- 适用于 `macOS` / `Linux`。`Windows` 建议使用 `WSL2`，原生 PowerShell 未验证。
- 本文档不依赖额外的聚合工作区脚本。即使你手里只有 3 个业务仓库，也可以按这份文档完成安装与联调。

已验证链路（2026-03-24）：

- `Backend_stock` 空库初始化：`pnpm prisma:deploy` -> `pnpm db:constraints` -> `pnpm db:check:runtime`
- `Agent_stock` 空库初始化：`.venv/bin/python scripts/migrate_agent_storage.py`
- 三服务联调启动：`Agent_stock` 服务模式 + `Backend_stock` `pnpm start:dev:all` + `Frontend_stock` `pnpm dev`

## 1. 目录结构

建议 3 个仓库放在同一父目录下，例如：

```text
stock-system/
  Frontend_stock/
  Backend_stock/
  Agent_stock/
```

后文默认你就在这个目录结构下操作。

## 2. 系统前置

至少准备好以下工具：

- `git`
- `Node.js 22+`
- `pnpm 10+`
- `Python 3.11`
- `PostgreSQL 16/17`
- `psql`
- `curl`
- `openssl`

可用下面的命令先自检：

```bash
git --version
node -v
pnpm -v
python3 --version
psql --version
curl --version
openssl version
```

如果你是 `macOS + Homebrew`，一条比较省事的安装路线是：

```bash
brew install git node python@3.11 postgresql@17
brew services start postgresql@17
corepack enable
```

说明：

- 本项目声明的 Node 要求是 `22+`。
- `Backend_stock` 当前脚本默认按本机 `PostgreSQL` 走。
- `Agent_stock` 依赖 `python3 -m venv`，所以不要省略 Python 的 venv 支持。
- `wkhtmltopdf` 不是启动必需项，只在 Agent 需要图片导出时才用得到。

## 3. 克隆仓库

```bash
mkdir -p stock-system
cd stock-system

git clone https://github.com/HOAONI/Frontend_stock.git
git clone https://github.com/HOAONI/Backend_stock.git
git clone https://github.com/HOAONI/Agent_stock.git
```

## 4. 安装依赖

### 4.1 Frontend_stock

```bash
cd Frontend_stock
pnpm install
cd ..
```

### 4.2 Backend_stock

```bash
cd Backend_stock
pnpm install
cd ..
```

### 4.3 Agent_stock

```bash
cd Agent_stock
python3 -m venv .venv
source .venv/bin/activate
pip install --upgrade pip
pip install -r requirements.txt
pip install -r requirements-dev.txt
deactivate
cd ..
```

注意：后面如果你要运行 `Agent_stock/scripts/*.py`，请优先使用 `.venv/bin/python`，不要直接用系统 `python3`。

## 5. 创建数据库

下面按“本机 PostgreSQL、数据库名分别为 `backend_stock` / `agent_stock`”说明。

```bash
psql -d postgres -c "CREATE DATABASE backend_stock;"
psql -d postgres -c "CREATE DATABASE agent_stock;"
```

如果库已经存在，PostgreSQL 会报“已存在”；这不影响后续继续。

## 6. 配置环境变量

### 6.1 先准备 3 个随机值

你至少要准备：

- 1 个共享的 Agent Token
- 1 个 `BROKER_SECRET_KEY`
- 1 个 `PERSONAL_SECRET_KEY`

可以直接执行 3 次：

```bash
openssl rand -hex 20
openssl rand -hex 32
openssl rand -hex 32
```

把生成结果先记下来，下面会用到。

### 6.2 Backend_stock/.env

```bash
cd Backend_stock
cp .env.example .env
```

至少确认或修改下面这些键：

```bash
DATABASE_URL=postgresql://<你的数据库用户名>@localhost:5432/backend_stock?schema=public

AGENT_BASE_URL=http://127.0.0.1:8001
AGENT_SERVICE_AUTH_TOKEN=<与 Agent_stock 完全一致的 token>

BACKTRADER_AGENT_BASE_URL=http://127.0.0.1:8001
BACKTRADER_AGENT_TOKEN=<与 Agent_stock 完全一致的 token>

BACKTEST_AGENT_BASE_URL=http://127.0.0.1:8001
BACKTEST_AGENT_TOKEN=<与 Agent_stock 完全一致的 token>

RUN_WORKER_IN_API=true
BROKER_SECRET_KEY=<openssl rand -hex 32 生成的值>
PERSONAL_SECRET_KEY=<openssl rand -hex 32 生成的值>

ADMIN_AUTH_ENABLED=false
ADMIN_SELF_REGISTER_ENABLED=true
ADMIN_REGISTER_SECRET=123123
```

说明：

- `AGENT_SERVICE_AUTH_TOKEN`、`BACKTRADER_AGENT_TOKEN`、`BACKTEST_AGENT_TOKEN` 这 3 个值请统一成同一个 token。
- `RUN_WORKER_IN_API=true` 表示开发环境直接用 `pnpm start:dev:all` 在一个进程里同时跑 API + Worker。
- `PERSONAL_SECRET_KEY` 不是启动必需，但如果你要在系统里保存“个人 AI API Key”，它必须配置。
- 如果你准备开启后台登录鉴权，把 `ADMIN_AUTH_ENABLED` 改成 `true`，并额外设置：

```bash
ADMIN_INIT_USERNAME=admin
ADMIN_INIT_PASSWORD=<强密码>
```

否则空库首次启动会因为缺少初始管理员密码而失败。

### 6.3 Agent_stock/.env

```bash
cd ../Agent_stock
cp .env.example .env
```

至少确认或修改下面这些键：

```bash
DATABASE_URL=postgresql+psycopg://<你的数据库用户名>@localhost:5432/agent_stock

AGENT_SERVICE_MODE=true
AGENT_SERVICE_HOST=127.0.0.1
AGENT_SERVICE_PORT=8001
AGENT_SERVICE_AUTH_TOKEN=<与 Backend_stock 完全一致的 token>
```

建议保留或按需补充：

```bash
LOG_DIR=./logs
AGENT_TASK_MAX_WORKERS=3
```

可选增强配置：

- 至少配置一组 LLM Key，Agent 的 AI 分析功能才有实际意义：
  - `GEMINI_API_KEY`
  - 或 `OPENAI_API_KEY`
  - 或 `ANTHROPIC_API_KEY`
- `TUSHARE_TOKEN` 可选；不填也能启动，只是会走降级数据源。
- 搜索类 Key（`TAVILY_API_KEYS` / `SERPAPI_API_KEYS` / `BRAVE_API_KEYS` / `BOCHA_API_KEYS`）不影响启动，只影响新闻/搜索效果。

### 6.4 Frontend_stock/.env

```bash
cd ../Frontend_stock
cp .env.example .env
```

默认情况下只需要确认以下配置：

```bash
VITE_BASE_URL=/
VITE_APP_NAME=股票智能分析与模拟交易平台
VITE_ROUTE_MODE=web
VITE_HOME_PATH=/home
VITE_API_BASE_URL=/
VITE_API_TIMEOUT=30000
VITE_COPYRIGHT_INFO=
VITE_PROXY_TARGET=http://127.0.0.1:8002
VITE_DATA_MODE=hybrid
VITE_ENABLE_MOCK_BADGE=true
VITE_BACKTEST_RUN_TIMEOUT=150000
```

说明：

- 开发环境建议 `VITE_API_BASE_URL=/`，让 Vite 代理把 `/api`、`/docs`、`/openapi.json` 转给后端。
- `VITE_PROXY_TARGET` 必须指向 `Backend_stock`，默认就是 `http://127.0.0.1:8002`。
- 如果你想强制前端只用真实接口、不走任何派生/模拟数据，可把 `VITE_DATA_MODE` 改成 `api`。

## 7. 初始化数据库

### 7.1 Backend_stock

推荐使用这套更直白、跨机器更稳妥的初始化方式：

```bash
cd ../Backend_stock
pnpm prisma:deploy
pnpm db:constraints
pnpm db:check:runtime
```

执行成功时，`pnpm db:check:runtime` 应该输出：

```text
status=ok summary=运行时数据库检查通过。
```

说明：

- `pnpm db:init` 也能用，但它默认假设你连的是“本机 `localhost:5432`、当前系统用户名、无密码”的 PostgreSQL，并且会直接改写 `.env` 里的 `DATABASE_URL`。
- 所以对空白机器首次安装，我更推荐你用上面这组显式命令。

### 7.2 Agent_stock

先手动做一次建表，能更早暴露数据库配置错误：

```bash
cd ../Agent_stock
.venv/bin/python scripts/migrate_agent_storage.py
```

成功时应看到类似输出：

```text
Base metadata ensured
PostgreSQL migrations applied
Migration completed
```

## 8. 启动顺序

建议开 3 个终端，按下面顺序启动。

### 终端 1：启动 Agent_stock

```bash
cd Agent_stock
bash scripts/system/start.sh
```

健康检查：

```bash
curl http://127.0.0.1:8001/api/health/ready
```

### 终端 2：启动 Backend_stock

```bash
cd Backend_stock
pnpm start:dev:all
```

健康检查：

```bash
curl http://127.0.0.1:8002/api/health
curl http://127.0.0.1:8002/openapi.json
```

### 终端 3：启动 Frontend_stock

```bash
cd Frontend_stock
pnpm dev
```

访问：

```text
http://127.0.0.1:5173
```

## 9. 运行成功的判断标准

满足下面 4 条，就可以认为“从空白机器启动成功”：

1. `curl http://127.0.0.1:8001/api/health/ready` 返回 `status=ok`
2. `curl http://127.0.0.1:8002/api/health` 返回 `status=ok`
3. 浏览器能打开 `http://127.0.0.1:5173`
4. 前端页面发起的 `/api/*` 请求能正确被代理到 `8002`

如果你开启了后台鉴权：

- 首次空库启动后，使用 `ADMIN_INIT_USERNAME` / `ADMIN_INIT_PASSWORD` 登录。

如果你保持 `ADMIN_AUTH_ENABLED=false`：

- 系统可以直接进入本地联调状态，不需要先创建管理员账号。

## 10. 停止服务

### 停止 Agent_stock

```bash
cd Agent_stock
bash scripts/system/stop.sh
```

### 停止 Backend_stock / Frontend_stock

- 如果你是用前台命令启动的：直接在各自终端 `Ctrl+C`
- 如果前端用的是 `pnpm start` 后台模式：执行 `pnpm stop`

## 11. 常见问题

### 1. Backend 调 Agent 报 401 / 502

优先检查这几个值是否完全一致：

- `Backend_stock/.env` 的 `AGENT_SERVICE_AUTH_TOKEN`
- `Backend_stock/.env` 的 `BACKTRADER_AGENT_TOKEN`
- `Backend_stock/.env` 的 `BACKTEST_AGENT_TOKEN`
- `Agent_stock/.env` 的 `AGENT_SERVICE_AUTH_TOKEN`

只要其中一个不一致，后端内部调用 Agent 就会失败。

### 2. Agent 迁移脚本报 `ModuleNotFoundError`

说明你用了系统 Python，而不是虚拟环境。

请改用：

```bash
.venv/bin/python scripts/migrate_agent_storage.py
```

或者先执行：

```bash
source .venv/bin/activate
python scripts/migrate_agent_storage.py
```

### 3. Backend 数据库初始化失败

先确认：

- PostgreSQL 已启动
- `DATABASE_URL` 指向的数据库真实存在
- `psql -d postgres -c "\\l"` 能看到 `backend_stock`

然后再执行：

```bash
pnpm prisma:deploy
pnpm db:constraints
pnpm db:check:runtime
```

### 4. 前端能打开，但接口全是 404 / 代理失败

检查 `Frontend_stock/.env`：

```bash
VITE_API_BASE_URL=/
VITE_PROXY_TARGET=http://127.0.0.1:8002
```

并确认你是用 `pnpm dev` 启动的，而不是直接打开静态文件。

### 5. 端口被占用

默认端口：

- Frontend: `5173`
- Backend: `8002`
- Agent: `8001`
- PostgreSQL: `5432`

可用下面命令排查：

```bash
lsof -i :5173
lsof -i :8002
lsof -i :8001
lsof -i :5432
```

### 6. 没配 LLM Key 能不能启动

能启动。

但从 `Agent_stock` 的配置逻辑来看，LLM Key 不属于服务模式硬性必填项，只是 AI 分析能力的核心依赖。也就是说：

- 健康检查、数据库初始化、基础接口可以跑起来
- 真正的 AI 分析、新闻解读、部分增强能力建议至少配置一组可用的 LLM Key

## 12. 推荐启动顺序总结

```bash
# 1. 安装依赖
# 2. 建 backend_stock / agent_stock 两个库
# 3. 配 3 个仓库的 .env
# 4. Backend_stock: pnpm prisma:deploy && pnpm db:constraints && pnpm db:check:runtime
# 5. Agent_stock: .venv/bin/python scripts/migrate_agent_storage.py
# 6. Agent_stock: bash scripts/system/start.sh
# 7. Backend_stock: pnpm start:dev:all
# 8. Frontend_stock: pnpm dev
```
