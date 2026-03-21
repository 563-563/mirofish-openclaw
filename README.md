<div align="center">

<img src="./static/image/mirofish-offline-banner.png" alt="MiroFish Offline" width="100%"/>

# MiroFish-Offline — OpenClaw Fork

**Fully local multi-agent simulation engine. No cloud APIs. English throughout.**

*Feed it a document — research brief, press release, policy draft — and hundreds of AI personas simulate the public reaction. Posts, arguments, sentiment shifts, hour by hour.*

[![License: AGPL-3.0](https://img.shields.io/badge/License-AGPL--3.0-blue?style=flat-square)](./LICENSE)

</div>

## What This Fork Does

This is a deployment-tested fork of [MiroFish-Offline](https://github.com/nikmcfly/MiroFish-Offline) (itself a fork of the original [MiroFish](https://github.com/666ghj/MiroFish)). It applies bug fixes and configuration changes discovered during real deployment on Apple Silicon hardware.

### Changes from upstream

| Area | What changed | Why |
|---|---|---|
| **Ollama compatibility** | Disabled `response_format: json_object` for Ollama backends | Causes hangs and 500 errors on Ollama's OpenAI-compatible API |
| **Report generation** | Added `GraphToolsService` dependency injection to `ReportAgent` | Missing DI caused report generation to crash with `ValueError` |
| **Flask threading** | Wrapped background report thread in `app.app_context()` | Thread had no Flask context, causing `Working outside of application context` |
| **Frontend API routing** | Set axios `baseURL` to `''` (relative URLs) | Hardcoded `localhost:5001` broke access from remote browsers on LAN |
| **Interview timeout** | Increased from 180s to 600s | Local LLMs need more time than cloud APIs for multi-agent interviews |
| **English output** | Translated all LLM prompts and UI strings from Chinese to English | Upstream defaults to Chinese; see patch notes for full list |
| **Model config** | Default model changed to `qwen3:8b` | Tested stable on Ollama + Apple M4; `qwen3.5` models caused inference hangs on Ollama 0.18.x |
| **Docker config** | Added `host.docker.internal` bridge + Neo4j memory tuning | Containers need to reach native Ollama; Neo4j capped to leave memory for inference |
| **Context window** | Added `OLLAMA_NUM_CTX=16384` env var | Ollama default (2048) truncates long prompts silently |

Full patch-by-patch details are in [PATCH_NOTES.md](./PATCH_NOTES.md).

## Workflow

1. **Graph Build** — Upload a document. Entities and relationships are extracted into a Neo4j knowledge graph.
2. **Env Setup** — AI generates hundreds of agent personas, each with unique personality, opinion bias, and influence level.
3. **Simulation** — Agents interact on a simulated social platform: posting, replying, arguing, shifting opinions.
4. **Report** — A ReportAgent interviews focus-group agents, searches the knowledge graph, and generates a structured analysis.
5. **Interaction** — Chat with any agent from the simulation. Full memory and personality persists.

## Quick Start

**Prerequisites:** Docker Desktop + Ollama installed natively on macOS.

```bash
# 1. Clone
git clone https://github.com/563-563/mirofish-openclaw.git
cd mirofish-openclaw

# 2. Pull models
ollama pull qwen3:8b
ollama pull nomic-embed-text

# 3. Configure Ollama for Docker access
export OLLAMA_HOST=0.0.0.0:11434
# (Add to ~/.zshrc to persist across reboots)

# 4. Copy env and start
cp .env.example .env
docker compose up -d
```

Open `http://localhost:3000` — that's it. Everything runs on this one machine.

**Optional remote access:** You can also open `http://<mac-ip>:3000` from any other device on the same network to upload files and view reports — no software needed on the remote device, all inference stays on the Mac.

For detailed step-by-step instructions, see [SETUP-M4.md](./SETUP-M4.md).

## Configuration

All settings are in `.env` (copy from `.env.example`):

```bash
LLM_API_KEY=ollama
LLM_BASE_URL=http://host.docker.internal:11434/v1
LLM_MODEL_NAME=qwen3:8b

NEO4J_URI=bolt://neo4j:7687
NEO4J_USER=neo4j
NEO4J_PASSWORD=mirofish

EMBEDDING_MODEL=nomic-embed-text
EMBEDDING_BASE_URL=http://host.docker.internal:11434

OLLAMA_NUM_CTX=16384
```

Works with any OpenAI-compatible API — swap Ollama for any other provider by changing `LLM_BASE_URL` and `LLM_API_KEY`.

## Hardware

Tested on Mac Mini M4 (24GB unified memory, 512GB SSD).

| Component | Minimum | Tested |
|---|---|---|
| RAM | 16 GB | 24 GB (unified) |
| Disk | 20 GB | 512 GB SSD |
| GPU | Apple Silicon or 10 GB VRAM | M4 (Metal) |

`qwen3:8b` uses ~5.2GB for inference. Neo4j is capped at ~1.7GB. Leaves headroom for the OS and the simulation app.

For machines with more memory, `qwen3:14b` or `qwen3:30b` will produce better results.

## Known Issues

- **Graph memory updater DI:** `SimulationRunner` has the same missing-storage issue as the report generator. Simulation still completes; only in-simulation graph memory updates are affected.
- **Neo4j stale PID on crash:** If the host shuts down unexpectedly, Neo4j may fail to start. Fix: `docker compose down -v && docker compose up -d` (wipes simulation data).
- **Some Chinese log strings remain:** Cosmetic only — backend log messages and docstrings. Does not affect output.

## License

AGPL-3.0 — same as the original MiroFish. See [LICENSE](./LICENSE).

## Credits

- [MiroFish](https://github.com/666ghj/MiroFish) by [666ghj](https://github.com/666ghj), supported by [Shanda Group](https://www.shanda.com/)
- [MiroFish-Offline](https://github.com/nikmcfly/MiroFish-Offline) by [nikmcfly](https://github.com/nikmcfly) — local Neo4j + English translation
- Simulation engine: [OASIS](https://github.com/camel-ai/oasis) by CAMEL-AI
