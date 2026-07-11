[English](./unicornio_dev.md) | [简体中文](./unicornio_dev.zh-CN.md) · [← 返回](../README.zh-CN.md)

# 接入 Unicornio Dev

Unicornio Dev 是一款开源的 AI 开发助手，覆盖架构设计、重构、调试、安全与性能优化。其 FastAPI 后端通过 Anthropic **Messages API** 端点调用模型，且端点地址与模型名称均可配置——因此你可以将其指向 [DeepSeek Anthropic 兼容 API](https://api.deepseek.com/anthropic)，用 DeepSeek V4 驱动整个助手。

- **GitHub：** <https://github.com/wcalmels/unicornio-dev>

#### 1. 安装 Unicornio Dev

克隆仓库并安装后端与前端。需要 Python 3.11+ 与 Node.js 20+。

```bash
git clone https://github.com/wcalmels/unicornio-dev
cd unicornio-dev

# 后端
cd backend
cp .env.example .env
pip install -r requirements/dev.txt
```

在 [DeepSeek 开放平台](https://platform.deepseek.com/api_keys) 获取你的 API Key。

#### 2. 配置 DeepSeek 供应商

Unicornio Dev 从 `backend/.env` 读取模型配置。后端使用 Anthropic 风格的 Messages 客户端，其基础地址（`CLAUDE_API_URL`）与模型（`CLAUDE_MODEL`）都是环境变量，因此无需改动代码——只需将它们指向 DeepSeek 的 Anthropic 兼容端点即可。

编辑 `backend/.env`：

```bash
# 通过 Anthropic 兼容端点接入 DeepSeek
CLAUDE_API_KEY=<你的 DeepSeek API Key>
CLAUDE_API_URL=https://api.deepseek.com/anthropic/v1/messages
CLAUDE_MODEL=deepseek-v4-pro[1m]
CLAUDE_MAX_TOKENS=8192
```

- 模型名称后的 `[1m]` 后缀会在 Anthropic 兼容端点上启用 DeepSeek V4 完整的 **100 万 token** 上下文窗口。
- 追求最强的编码与推理质量时使用 `deepseek-v4-pro[1m]`；追求更快、更省时使用 `deepseek-v4-flash[1m]`。
- DeepSeek V4 Pro 默认开启深度思考。处理复杂编码任务时，请保留 Pro 模型并给足 `CLAUDE_MAX_TOKENS` 预算，避免长推理与回答被截断。

#### 3. 运行应用

在 `backend/` 目录启动后端：

```bash
uvicorn app.main:app --reload
```

API 地址为 `http://localhost:8000`，交互式文档为 `http://localhost:8000/docs`。

在另一个终端启动前端：

```bash
cd frontend
npm install
npm run dev
```

UI 地址为 `http://localhost:5173`。打开后，向任意 AI 功能（架构、重构、调试、安全或性能）发送请求——现在它将由 DeepSeek V4 应答。

想用 Docker？在仓库根目录执行：

```bash
docker compose up --build
```

#### 4. 可选：验证端点

在运行应用前，先确认你的 Key 与模型可在 DeepSeek Anthropic 兼容端点上正常工作：

```bash
curl https://api.deepseek.com/anthropic/v1/messages \
  -H "content-type: application/json" \
  -H "anthropic-version: 2023-06-01" \
  -H "x-api-key: <你的 DeepSeek API Key>" \
  -d '{"model":"deepseek-v4-flash[1m]","max_tokens":64,"messages":[{"role":"user","content":"hi"}]}'
```

返回 `200` 且包含 `content` 数组，即表示 Key、端点与模型名称均有效。

#### 常见问题

- `503 CLAUDE_API_KEY no configurada`：后端未读取到 Key。请确认 `backend/.env` 中已设置 `CLAUDE_API_KEY` 并重启 `uvicorn`。
- `401` / 鉴权错误：检查 `CLAUDE_API_KEY` 是否为真实的 DeepSeek API Key，且 `CLAUDE_API_URL` 指向 `https://api.deepseek.com/anthropic/v1/messages`。后端使用标准的 Anthropic `x-api-key` 请求头进行鉴权。
- `404` / 模型不存在：确认 `CLAUDE_MODEL` 恰好为 `deepseek-v4-pro[1m]` 或 `deepseek-v4-flash[1m]`。
- 回答被截断：增大 `backend/.env` 中的 `CLAUDE_MAX_TOKENS`。
