# MiroFish-Offline — Mac Mini M4 Setup

Forked from [nikmcfly/MiroFish-Offline](https://github.com/nikmcfly/MiroFish-Offline).
Tuned for **Mac Mini M4 (24GB unified memory)**.

## Architecture

**Hybrid setup** — Ollama runs natively on macOS for full Metal GPU acceleration.
Neo4j and the MiroFish app run in Docker. Containers reach Ollama via `host.docker.internal`.

## Prerequisites

- [Docker Desktop for Mac](https://www.docker.com/products/docker-desktop/) (Apple Silicon build)
- [Ollama](https://ollama.com/) installed natively (`brew install ollama`)
- ~30GB free disk (Neo4j data + Ollama models + app)

## Install

```bash
# 1. Pull models into native Ollama (~9GB for 14b, ~300MB for embeddings)
ollama pull qwen2.5:14b
ollama pull nomic-embed-text

# 2. Make sure Ollama is serving
ollama serve &   # skip if Ollama is already running as a service

# 3. Clone and start Docker services (Neo4j + MiroFish app)
git clone https://github.com/563-563/mirofish-openclaw.git
cd mirofish-openclaw
docker compose up -d
```

After containers are healthy:

- **MiroFish UI**: http://localhost:3000
- **Neo4j Browser**: http://localhost:7474 (neo4j / mirofish)
- **Ollama API**: http://localhost:11434

## Memory Budget (24GB unified)

| Service     | Allocation |
|-------------|-----------|
| Neo4j heap (Docker) | 1 GB |
| Neo4j page cache (Docker) | 512 MB |
| Ollama + Qwen 14b (native) | ~12 GB |
| MiroFish app (Docker) | ~500 MB |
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
# Stop Docker services (Neo4j data persists in volumes)
docker compose down

# Start again (make sure Ollama is running first)
docker compose up -d

# Full reset (deletes Neo4j data)
docker compose down -v
```

## Upgrading Models

```bash
# Try 32b (uses ~20GB, leaves little headroom)
ollama pull qwen2.5:32b
# Edit .env: LLM_MODEL_NAME=qwen2.5:32b
docker compose restart mirofish
```
