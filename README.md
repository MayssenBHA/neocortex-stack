# NeoCortex Stack

Full-stack deployment of the NeoCortex AI platform — 5 microservices, pull-only (no build required).

## Architecture

| Service | Port | Description |
|---|---|---|
| **neocortex-ui** | 3000 | React/Vite frontend |
| **context-adapter** | 8500 | JIT context broker (FastAPI + LangGraph + MCP) |
| **bpi-agent** | 7777 | BPI France ReAct agent |
| **cognee-mcp** | 8001 | Cognee MCP server (memory + graph) |
| **mcp-wrapper** | 8002 | Unified MCP gateway |
| **cognee-web** | 8003 | Cognee FastAPI service |
| **ontology-api** | 7778 | Ontology extraction API |
| **redis** | 6379 | Session cache |
| **PostgreSQL** | 5432 | BPI agent database |

## Prerequisites

- [Docker Desktop](https://www.docker.com/products/docker-desktop/) installed and running
- At least 8 GB RAM available for Docker

## Quick Start

```bash
# 1. Clone this repo
git clone https://github.com/MayssenBHA/neocortex-stack.git
cd neocortex-stack

# 2. Configure your environment
cp .env.example .env
# Open .env and fill in your API keys (Azure OpenAI, Cohere, etc.)

# 3. Start everything
docker compose up -d

# 4. Open the app
# http://localhost:3000
```

## Minimum required variables in `.env`

```
AZURE_OPENAI_API_KEY=   # Azure OpenAI key
AZURE_OPENAI_ENDPOINT=  # Azure OpenAI endpoint URL
COHERE_API_KEY=         # Cohere API key (for reranking)
JWT_SECRET=             # Any long random string
```

## Useful commands

```bash
# Check all services are running
docker compose ps

# View logs for a specific service
docker compose logs -f context-adapter
docker compose logs -f bpi-agent

# Stop everything
docker compose down

# Stop and remove all data (volumes)
docker compose down -v
```

## Health checks

```bash
curl http://localhost:8500/healthz   # context-adapter
curl http://localhost:7777/health    # bpi-agent
curl http://localhost:8002/health    # mcp-wrapper
```
