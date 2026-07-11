[English](./unicornio_dev.md) | [简体中文](./unicornio_dev.zh-CN.md) · [← Back](../README.md)

# Integrate with Unicornio Dev

Unicornio Dev is an open-source AI-powered development assistant for architecture, refactoring, debugging, security, and performance. Its FastAPI backend talks to an Anthropic **Messages API** endpoint, and both the endpoint URL and the model name are configurable — so you can point it at the [DeepSeek Anthropic-compatible API](https://api.deepseek.com/anthropic) and drive the whole assistant with DeepSeek V4.

- **GitHub:** <https://github.com/wcalmels/unicornio-dev>

#### 1. Install Unicornio Dev

Clone the repository and install the backend and frontend. You need Python 3.11+ and Node.js 20+.

```bash
git clone https://github.com/wcalmels/unicornio-dev
cd unicornio-dev

# Backend
cd backend
cp .env.example .env
pip install -r requirements/dev.txt
```

Get your API Key from the [DeepSeek Platform](https://platform.deepseek.com/api_keys).

#### 2. Configure the DeepSeek Provider

Unicornio Dev reads its model configuration from `backend/.env`. The backend uses an Anthropic-style Messages client whose base URL (`CLAUDE_API_URL`) and model (`CLAUDE_MODEL`) are environment variables, so no code changes are required — just point them at DeepSeek's Anthropic-compatible endpoint.

Edit `backend/.env`:

```bash
# DeepSeek via the Anthropic-compatible endpoint
CLAUDE_API_KEY=<your DeepSeek API Key>
CLAUDE_API_URL=https://api.deepseek.com/anthropic/v1/messages
CLAUDE_MODEL=deepseek-v4-pro[1m]
CLAUDE_MAX_TOKENS=8192
```

- The `[1m]` suffix on the model name enables DeepSeek V4's full **1 million token** context window on the Anthropic-compatible endpoint.
- Use `deepseek-v4-pro[1m]` for the strongest coding and reasoning quality, or `deepseek-v4-flash[1m]` for a faster, cheaper option.
- DeepSeek V4 Pro runs with deep thinking enabled by default. For the strongest results on complex coding tasks, keep the Pro model and give it a generous `CLAUDE_MAX_TOKENS` budget so long reasoning + answers are not truncated.

#### 3. Run the App

Start the backend from the `backend/` directory:

```bash
uvicorn app.main:app --reload
```

The API is available at `http://localhost:8000`, and interactive docs at `http://localhost:8000/docs`.

In a second terminal, start the frontend:

```bash
cd frontend
npm install
npm run dev
```

The UI is available at `http://localhost:5173`. Open it and send a request to one of the AI-powered features (architecture, refactor, debug, security, or performance) — it will now be answered by DeepSeek V4.

Prefer Docker? From the repository root:

```bash
docker compose up --build
```

#### 4. Optional: Verify the Endpoint

Confirm your key and model work against the DeepSeek Anthropic-compatible endpoint before running the app:

```bash
curl https://api.deepseek.com/anthropic/v1/messages \
  -H "content-type: application/json" \
  -H "anthropic-version: 2023-06-01" \
  -H "x-api-key: <your DeepSeek API Key>" \
  -d '{"model":"deepseek-v4-flash[1m]","max_tokens":64,"messages":[{"role":"user","content":"hi"}]}'
```

A `200` response with a `content` array means the key, endpoint, and model name are valid.

#### Troubleshooting

- `503 CLAUDE_API_KEY no configurada`: The backend did not pick up your key. Make sure `CLAUDE_API_KEY` is set in `backend/.env` and restart `uvicorn`.
- `401` / authentication error: Check that `CLAUDE_API_KEY` is your real DeepSeek API Key and that `CLAUDE_API_URL` points at `https://api.deepseek.com/anthropic/v1/messages`. The backend authenticates with the standard Anthropic `x-api-key` header.
- `404` / model not found: Confirm `CLAUDE_MODEL` is exactly `deepseek-v4-pro[1m]` or `deepseek-v4-flash[1m]`.
- Responses feel truncated: Increase `CLAUDE_MAX_TOKENS` in `backend/.env`.
