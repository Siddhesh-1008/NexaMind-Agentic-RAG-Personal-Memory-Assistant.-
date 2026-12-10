# NexaMind — Agentic RAG & Personal Memory Assistant

**NexaMind** is a stateful AI assistant designed to answer complex questions by combining multi-step reasoning, tool-based information retrieval, and persistent conversational memory.

Instead of treating every request as a single document search, NexaMind is structured around an agent workflow: understand the request, create an execution plan, gather relevant evidence from connected tools, use available memory, and synthesize a grounded response.

> **Project owner:** Siddhesh Sawant  
> **GitHub:** [Siddhesh-1008](https://github.com/Siddhesh-1008)

---

## What NexaMind is designed to do

- **Break down complex requests:** Convert a high-level question into smaller, ordered steps.
- **Plan and execute tasks:** Use a graph-based workflow to coordinate planning, tool execution, evidence collection, and response generation.
- **Connect external tools:** Use the Model Context Protocol (MCP) as a standardized boundary for integrations such as Jira and Notion.
- **Remember useful context:** Maintain short-term conversation history and retrieve longer-term semantic facts.
- **Recover from tool errors:** Represent execution failures in workflow state and support bounded retries or replanning.
- **Stream execution updates:** Send status and tool-activity events to the client over WebSockets.
- **Inspect execution:** Integrate LangSmith tracing to inspect graph, model, and tool activity.

## Architecture overview

```mermaid
flowchart TD
    U[User request] --> API[FastAPI gateway]
    API --> G[LangGraph workflow]
    G --> P[Planner and query decomposition]
    P --> E[Tool executor]
    E --> M[MCP connector layer]
    M --> J[Jira adapter]
    M --> N[Notion adapter]
    J --> EV[Evidence collection]
    N --> EV
    EV --> E
    E --> S[Response synthesizer]
    S --> API
    API --> UI[Web client]
    G <--> MEM[Memory manager]
    MEM --> SQL[(SQLite session memory)]
    MEM --> V[(ChromaDB semantic memory)]
    G -. tracing .-> LS[LangSmith]
    API <-->|WebSocket events| UI
```

## Main components

| Component | Role |
|---|---|
| React interface | Chat workspace and real-time execution presentation |
| FastAPI | HTTP API and WebSocket gateway |
| LangGraph | Stateful orchestration, planning, execution, and routing |
| Planner | Structures a complex request into executable steps |
| Executor | Runs the current planned step through available tools |
| MCP layer | Defines the boundary for external tool integrations |
| Synthesizer | Produces a response grounded in collected evidence |
| SQLite | Stores session conversation history and workflow checkpoints |
| ChromaDB | Stores and retrieves long-term semantic facts |
| Sentence Transformers | Generates local text embeddings |
| LangSmith | Traces workflow and model execution |
| Docker Compose | Runs the application services locally |

## Repository structure

```text
NexaMind/
├── backend/
│   ├── app/
│   │   ├── agent/
│   │   │   ├── nodes/
│   │   │   │   ├── executor.py
│   │   │   │   ├── planner.py
│   │   │   │   └── synthesizer.py
│   │   │   ├── tools/
│   │   │   ├── graph.py
│   │   │   ├── llm.py
│   │   │   └── state.py
│   │   ├── memory/
│   │   │   ├── long_term.py
│   │   │   ├── manager.py
│   │   │   └── short_term.py
│   │   ├── schemas/
│   │   ├── config.py
│   │   ├── main.py
│   │   └── ws_manager.py
│   ├── tests/
│   ├── Dockerfile
│   ├── requirements.txt
│   └── .env.example
├── frontend/
│   ├── src/
│   ├── Dockerfile
│   ├── package.json
│   └── vite.config.js
├── docker-compose.yml
└── README.md
```

## Technology stack

- **Backend:** Python, FastAPI
- **Agent orchestration:** LangGraph
- **Frontend:** React, Vite, Tailwind CSS
- **Memory:** SQLite, ChromaDB
- **Embeddings:** Sentence Transformers
- **Tool integration:** Model Context Protocol (MCP)
- **Observability:** LangSmith
- **Deployment:** Docker Compose, Nginx

## Getting started

The commands below describe the expected local workflow once the application source files and configuration are present in this repository.

### 1. Clone the repository

```bash
git clone https://github.com/Siddhesh-1008/NexaMind-Agentic-RAG-Personal-Memory-Assistant.-.git
cd NexaMind-Agentic-RAG-Personal-Memory-Assistant.-
```

### 2. Configure environment variables

Create your backend environment file from the supplied example:

```bash
cp backend/.env.example backend/.env
```

Add the required model-provider, connector, and optional LangSmith credentials to the environment file. Do not commit secrets or API keys.

### 3. Run with Docker Compose

```bash
docker compose up --build -d
```

Expected local service endpoints, depending on the Compose configuration:

- Frontend: `http://localhost:3000`
- Backend health: `http://localhost:8000/health`

### 4. Run locally for development

Backend:

```bash
cd backend
python -m venv .venv
# Activate the virtual environment, then:
pip install -r requirements.txt
uvicorn app.main:app --reload
```

Frontend, in a second terminal:

```bash
cd frontend
npm install
npm run dev
```

## Configuration

Typical configuration areas include:

| Area | Purpose |
|---|---|
| LLM provider | Model endpoint and API credentials |
| Memory storage | SQLite and ChromaDB persistence paths |
| MCP connectors | Connector commands, transport, and credentials |
| LangSmith | Trace enablement, API key, and project name |
| WebSocket | Client connection and streaming configuration |

Use environment variables for secrets and deployment-specific settings. Keep local environment files out of version control.

## Observability

LangSmith can be used to inspect the steps involved in a request, including:

- Planner and query decomposition activity
- Graph transitions and execution state
- Tool invocation and tool results
- Retry and recovery paths
- Response synthesis

A trace makes it easier to understand how a response was produced and where latency or tool failures occurred.

## Development roadmap

- [ ] Verify the end-to-end local setup
- [ ] Connect and validate live MCP integrations
- [ ] Add explicit source-level citations to synthesized answers
- [ ] Validate session memory and long-term memory across restarts
- [ ] Add multi-source multi-hop query scenarios
- [ ] Add automated backend and frontend test coverage
- [ ] Document deployment and security practices
- [ ] Add screenshots and a recorded end-to-end demonstration

## Author

**Siddhesh Sawant**  
GitHub: [@Siddhesh-1008](https://github.com/Siddhesh-1008)

---

NexaMind brings together agentic workflows, retrieval, connected tools, and persistent memory in one extensible assistant architecture.
