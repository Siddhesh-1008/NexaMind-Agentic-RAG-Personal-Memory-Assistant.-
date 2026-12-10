# NexaMind — Agentic RAG & Personal Memory Assistant

NexaMind is an agentic AI assistant that turns a user request into a sequence of planned actions, retrieves relevant conversation memory, executes tool steps, and streams progress to a web interface.

## What it does

- **Agentic planning:** breaks a request into steps using a LangGraph workflow.
- **Execution and replanning:** executes the current step, collects evidence, and can return to planning when a step fails.
- **Personal memory:** uses SQLite for session messages and ChromaDB for semantic long-term facts.
- **Streaming UI:** React frontend receives status, tool, token, and completion events over WebSockets.
- **Human review checkpoint:** the graph includes a pause point before executor actions so a human can review the next step.
- **Observability hooks:** supports LangSmith tracing when credentials are configured.
- **Containerized setup:** Docker Compose runs the backend and frontend together.

## End-to-end workflow

1. **User enters a request** in the React chat interface.
2. **Frontend opens a WebSocket** connection to the FastAPI backend and sends the query with user and session identifiers.
3. **Memory retrieval** loads recent session context from SQLite and relevant semantic facts from ChromaDB.
4. **Planner node** creates a structured plan from the user request and retrieved context.
5. **Human-in-the-loop checkpoint** provides a review boundary before the executor proceeds.
6. **Executor node** processes the current plan step through the tool adapter layer.
7. **Retry / replan path** captures execution errors and can send control back to the planner, subject to a bounded retry count.
8. **Synthesizer node** combines gathered evidence into a final response.
9. **WebSocket streaming** sends progress and response events to the frontend, which renders the conversation and execution trace.
10. **Memory persistence** stores the user/assistant exchange for later session context.

## Architecture

```mermaid
flowchart TD
    U[User] --> FE[React + Vite Frontend]
    FE <-->|WebSocket events| API[FastAPI Backend]
    API --> MEM[Memory Manager]
    MEM --> SQL[(SQLite Session Memory)]
    MEM --> VDB[(ChromaDB Semantic Memory)]
    API --> LG[LangGraph Agent]
    LG --> P[Planner]
    P --> H[Human Review Checkpoint]
    H --> E[Executor]
    E --> TOOLS[Tool Adapter Layer]
    TOOLS --> EXT[Jira / Notion Demo Adapters]
    EXT --> E
    E -->|Retry / Replan| P
    E --> S[Synthesizer]
    S --> API
    API --> FE
    LG -. tracing .-> LS[LangSmith Optional]
```

## Technology stack

| Layer | Technologies | Purpose |
|---|---|---|
| Frontend | React 18, Vite, Tailwind CSS, Framer Motion | Chat interface and live execution trace |
| Backend | Python 3.12, FastAPI, WebSockets | API, session handling, event streaming |
| Agent orchestration | LangGraph | Planner, executor, synthesizer and control flow |
| LLM | Groq / OpenAI configuration | Planning and response generation |
| Short-term memory | SQLite | Session conversation storage |
| Long-term memory | ChromaDB, SentenceTransformers | Semantic fact storage and retrieval |
| Tool boundary | MCP-style adapters | External-tool integration boundary |
| Observability | LangSmith (optional) | Traces and debugging |
| Deployment | Docker, Docker Compose, Nginx | Local multi-container execution |

## Key Capabilities — Why NexaMind?

- **Plan before execution:** LangGraph separates planning, execution, and response synthesis instead of treating every request as a single prompt.
- **Context-aware responses:** retrieves session history and semantically relevant facts to ground later interactions.
- **Visible execution progress:** streams planner, executor, tool, and response events to the chat interface over WebSockets.
- **Controlled retries:** failed tool steps can return to the planner, with a bounded retry limit.
- **Human review boundary:** the graph has an interrupt point before execution, allowing a review step in the workflow.
- **Local-first development:** SQLite and ChromaDB provide local persistence; Docker Compose can start the application services together.
- **Traceable runs:** optional LangSmith tracing can help inspect model and graph execution.

## Docker Compose

### 1. Configure the backend environment

From the repository root, create your local environment file:

```bash
cp backend/.env.example backend/.env
```

Add your LLM provider credentials if required by your selected model configuration. Keep `.env` out of Git and never commit API keys.

### 2. Build and start the services

```bash
docker compose up --build
```

The Compose configuration builds the FastAPI backend and the frontend container. The frontend waits for the backend health check before starting.

- Frontend: http://localhost:3000
- Backend health: http://localhost:8000/health

Stop the services with:

```bash
docker compose down
```

## Local Development

### Backend

Open the first terminal at the repository root:

```bash
cd backend
python -m venv .venv
```

Activate the virtual environment:

```powershell
# Windows PowerShell
.\.venv\Scripts\Activate.ps1
```

```bash
# macOS / Linux
source .venv/bin/activate
```

Install dependencies and start the API:

```bash
pip install -r requirements.txt
uvicorn app.main:app --reload --port 8000
```

### Frontend

Open a second terminal at the repository root:

```bash
cd frontend
npm install
npm run dev
```

Vite starts the frontend development server. The Vite configuration and chat hook define the development WebSocket target; use the configured local development URL when opening the app.

## API and WebSocket Surface

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/health` | Returns backend health status |
| POST | `/api/memory/fact` | Stores a user fact in long-term memory |
| GET | `/api/memory/context` | Retrieves session and semantic context |
| WebSocket | `/ws/chat/{session_id}` | Accepts chat requests and streams agent events |

Example WebSocket request payload:

```json
{
  "user_id": "demo-user",
  "query": "Summarize the current project risks"
}
```

The WebSocket handler accepts a JSON request with `user_id` and `query` (or a plain-text query). It streams event messages with types such as `status`, `tool`, `token`, `error`, and `complete`.

## Deterministic Testing

The repository includes backend tests for graph execution, retry behavior, memory handling, and WebSocket behavior, plus frontend component tests.

Run backend tests:

```bash
cd backend
pytest tests/ -v
```

Run frontend tests:

```bash
cd frontend
npm test
```

The graph tests use mocked LLM/tool responses so core planning and retry paths can be exercised without connecting to live Jira or Notion services. These are deterministic test scenarios; run the commands locally to confirm the current environment passes.

## LangSmith Configuration

LangSmith tracing is optional. The backend settings read these environment variables:

| Variable | Purpose |
|---|---|
| `LANGCHAIN_TRACING_V2` | Enables or disables tracing |
| `LANGCHAIN_ENDPOINT` | LangSmith API endpoint |
| `LANGCHAIN_API_KEY` | API key used for tracing |
| `LANGCHAIN_PROJECT` | Project name shown in LangSmith |

Example values in `backend/.env`:

```dotenv
LANGCHAIN_TRACING_V2=true
LANGCHAIN_ENDPOINT=https://api.smith.langchain.com
LANGCHAIN_API_KEY=your_langsmith_api_key
LANGCHAIN_PROJECT=NexaMind-Agent
```

Set `LANGCHAIN_TRACING_V2=false` or leave tracing disabled if you do not want to send traces to LangSmith. Never publish a real API key.

## Repository structure

```text
.
├── assets/                  # Dashboard preview image
├── backend/
│   ├── app/
│   │   ├── agent/
│   │   │   ├── nodes/       # Planner, executor, synthesizer
│   │   │   ├── tools/       # Tool adapter client
│   │   │   ├── graph.py     # LangGraph workflow
│   │   │   ├── llm.py       # LLM setup
│   │   │   └── state.py     # Agent state
│   │   ├── memory/          # SQLite and Chroma memory layers
│   │   ├── schemas/         # API data models
│   │   ├── config.py
│   │   ├── main.py           # FastAPI + WebSocket endpoints
│   │   └── ws_manager.py
│   ├── tests/                # Backend tests
│   ├── Dockerfile
│   ├── requirements.txt
│   └── .env.example
├── frontend/
│   ├── src/
│   │   ├── components/       # Chat and execution trace UI
│   │   ├── hooks/useChat.js  # WebSocket chat hook
│   │   └── App.jsx
│   ├── Dockerfile
│   ├── package.json
│   └── vite.config.js
├── docker-compose.yml
├── verify_repo.sh
└── README.md
```

## Getting started

### Prerequisites

- Python 3.12
- Node.js and npm
- Docker Desktop with Docker Compose (recommended)
- An LLM provider API key (Groq or OpenAI) for model-backed requests

### 1. Configure environment

From the repository root:

```bash
cp backend/.env.example backend/.env
```

Add the provider API key and any optional LangSmith key to `backend/.env`. Do not commit real credentials.

### 2. Run with Docker Compose

```bash
docker compose up --build
```

- Frontend: http://localhost:3000
- Backend health endpoint: http://localhost:8000/health

### 3. Run locally

Backend (terminal 1):

```bash
cd backend
python -m venv .venv
# Windows PowerShell: .\.venv\Scripts\Activate.ps1
# macOS/Linux: source .venv/bin/activate
pip install -r requirements.txt
uvicorn app.main:app --reload
```

Frontend (terminal 2):

```bash
cd frontend
npm install
npm run dev
```

Vite serves the frontend on its configured development port. Check `frontend/vite.config.js` and `frontend/src/hooks/useChat.js` for the WebSocket endpoint configuration.

## Useful endpoints

- `GET /health` — backend health check
- `POST /api/memory/fact` — store a user fact
- `GET /api/memory/context` — retrieve session and semantic context
- `WS /ws/chat/{session_id}` — send chat requests and receive streamed events

Example WebSocket message:

```json
{
  "user_id": "demo-user",
  "query": "Summarize the current project risks"
}
```

The server emits event types such as `status`, `tool`, `token`, and `complete`.

## Testing

Backend tests:

```bash
cd backend
pytest tests/ -v
```

Frontend tests:

```bash
cd frontend
npm test
```

The test files are included in the repository. Test execution and end-to-end deployment have not been independently verified as part of this repository import.

## Current limitations and next steps

- Jira and Notion tool adapters currently return deterministic demo data; configure authenticated MCP servers and real API calls before describing them as live integrations.
- Review the human-approval checkpoint behavior against the intended production safety policy.
- Add authentication and authorization before exposing the service beyond local development.
- Add integration tests for real connector failures, persistence recovery, and multi-user isolation.
- Run the included test suites and verify Docker Compose on the target machine.

## Maintainer

**Siddhesh Sawant** — NexaMind repository maintainer and customization owner.

This repository contains reused and adapted source code. Original project attribution and reuse details are recorded in [CREDITS.md](CREDITS.md).
