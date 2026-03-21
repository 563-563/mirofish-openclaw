# MiroFish-Offline — Setup Guide

Two machines involved:
- **Mac Mini M4** (24GB) — runs MiroFish + Ollama
- **Main machine** (Windows) — runs OpenClaw, accesses MiroFish via browser

---

## Part 1: Mac Mini Setup

### Step 1 — Install prerequisites

```bash
# Ollama (if not already installed)
brew install ollama

# Docker Desktop — download from https://www.docker.com/products/docker-desktop/
# Choose the Apple Silicon version. Install and launch it.
```

### Step 2 — Pull models

```bash
ollama pull qwen3:8b           # Primary LLM (~5.2GB)
ollama pull nomic-embed-text   # Embeddings (~274MB)
```

> **Note:** `qwen3.5` models were tested but caused inference hangs on Ollama 0.18.x with Apple M4. `qwen3:8b` is stable and recommended.

### Step 3 — Configure Ollama for Docker access

By default Ollama listens on `127.0.0.1` only — Docker containers can't reach it. Fix:

```bash
# Add to ~/.zshrc so it persists across reboots
echo 'export OLLAMA_HOST=0.0.0.0:11434' >> ~/.zshrc
echo 'export OLLAMA_FLASH_ATTENTION=true' >> ~/.zshrc
source ~/.zshrc
```

Then restart Ollama:

```bash
# If running as brew service:
brew services restart ollama

# Or manually:
ollama serve
```

### Step 4 — Clone and start

```bash
git clone https://github.com/563-563/mirofish-openclaw.git
cd mirofish-openclaw
cp .env.example .env
docker compose up -d
```

Wait ~2 minutes for Neo4j health check to pass.

### Step 5 — Verify

```bash
# Check containers are running
docker ps
# Should show: mirofish-offline and mirofish-neo4j
```

Open a browser on the Mac Mini:
- http://localhost:3000 — MiroFish UI
- http://localhost:7474 — Neo4j browser (neo4j / mirofish)

### Step 6 — Find your Mac Mini's IP

```bash
ipconfig getifaddr en0
```

Write down the IP (e.g. `192.168.1.50`). You need this for the main machine.

---

## Part 2: Main Machine (Windows / OpenClaw)

### Step 1 — Access MiroFish from your browser

Open Chrome/Edge and go to:

```
http://<mac-mini-ip>:3000
```

That's it. No software to install on the Windows machine.

### Step 2 — Run a feedback session

1. Grab the output you want to test:
   - Vault synthesis: `workspace-research/agents/vault/outputs/`
   - Atlas brief: `workspace-research/agents/atlas/outputs/`
   - Or any draft `.md` / `.pdf` / `.txt` file

2. In the MiroFish UI:
   - Upload your file
   - Enter a simulation requirement, e.g.:
     > Simulate how institutional PMs, retail traders, macro analysts, and risk managers would react to this research. Focus on pushback, blind spots, and counterarguments.
   - Run through: **Graph Build** → **Env Setup** → **Simulation** → **Report**

3. Read the report. Interview individual agents to drill into specific reactions.

---

## Stopping / Starting

On the Mac Mini:

```bash
# Stop MiroFish (keeps data)
cd mirofish-openclaw
docker compose down

# Start again
docker compose up -d

# Ollama stays running as a macOS service — no action needed
```

## Troubleshooting

**MiroFish UI won't load from Windows:**
- Check Mac Mini IP hasn't changed (`ipconfig getifaddr en0`)
- Make sure both machines are on the same network
- Check Docker is running: `docker ps`

**Ollama not responding from Docker:**
- Verify Ollama is bound to all interfaces: `curl http://0.0.0.0:11434/api/tags`
- If it only responds on `localhost`, check `OLLAMA_HOST=0.0.0.0:11434` is set and Ollama was restarted

**Model list:**
- `ollama list` — should show `qwen3:8b` and `nomic-embed-text`

**Out of memory / slow:**
- Edit `.env`, change `LLM_MODEL_NAME=qwen3:8b` to `qwen3:4b`
- Then: `docker compose restart mirofish`

**Report generation fails (500 error):**
- This was a known upstream bug (missing dependency injection). Already fixed in this fork.
- Check `docker logs mirofish-offline` for specifics.

**Full reset (wipes all simulation data):**
```bash
cd mirofish-openclaw
docker compose down -v
docker compose up -d
```
