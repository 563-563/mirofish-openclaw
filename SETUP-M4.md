# MiroFish-Offline — Mac Mini M4 Setup

Forked from [nikmcfly/MiroFish-Offline](https://github.com/nikmcfly/MiroFish-Offline).
Tuned for **Mac Mini M4 (24GB unified memory)**.

## Prerequisites

- [Docker Desktop for Mac](https://www.docker.com/products/docker-desktop/) (Apple Silicon build)
- ~30GB free disk (Neo4j + Ollama models + app)

## Install

```bash
git clone https://github.com/563-563/mirofish-openclaw.git
cd mirofish-openclaw

# Start everything (Neo4j, Ollama, MiroFish app)
docker compose up -d

# Pull models into Ollama container (~9GB for 14b, ~300MB for embeddings)
docker exec mirofish-ollama ollama pull qwen2.5:14b
docker exec mirofish-ollama ollama pull nomic-embed-text
```

First model pull takes a while. After that:

- **MiroFish UI**: http://localhost:3000
- **Neo4j Browser**: http://localhost:7474 (neo4j / mirofish)
- **Ollama API**: http://localhost:11434

## Memory Budget (24GB)

| Service     | Allocation |
|-------------|-----------|
| Neo4j heap  | 1 GB      |
| Neo4j page cache | 512 MB |
| Ollama + Qwen 14b | ~12 GB |
| MiroFish app | ~500 MB  |
| macOS + Docker overhead | ~4 GB |
| **Headroom** | **~6 GB** |

If memory gets tight, drop to `qwen2.5:7b` (~5GB) by editing `.env`:
```
LLM_MODEL_NAME=qwen2.5:7b
```

## Usage: OpenClaw Feedback Loop

Feed research outputs into MiroFish as documents to simulate market participant reactions:

1. Open http://localhost:3000
2. Upload a research output (vault synthesis, atlas brief, or draft article)
3. Run **Graph Build** → **Env Setup** → **Simulation**
4. Read the generated report for sentiment, counterarguments, and blind spots
5. Chat with individual simulated agents to probe specific reactions

## Stopping / Starting

```bash
# Stop all services (data persists in Docker volumes)
docker compose down

# Start again
docker compose up -d

# Full reset (deletes Neo4j data and downloaded models)
docker compose down -v
```

## Upgrading Models

To try the 32b model (uses ~20GB, leaves little headroom):
```bash
docker exec mirofish-ollama ollama pull qwen2.5:32b
# Then edit .env: LLM_MODEL_NAME=qwen2.5:32b
docker compose restart mirofish
```
