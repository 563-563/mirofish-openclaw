# MiroFish-Offline — Setup Guide

Two machines involved:
- **Mac Mini M4** (24GB) — runs MiroFish + Ollama
- **Main machine** (Windows) — runs OpenClaw, accesses MiroFish via browser

---

## Part 1: Mac Mini Setup

### Step 1 — Install Ollama

```bash
brew install ollama
```

If Ollama is already installed, skip this.

### Step 2 — Pull models

```bash
ollama pull qwen3.5:27b
ollama pull nomic-embed-text
```

This downloads ~17GB. Let it finish.

### Step 3 — Make sure Ollama is running

```bash
ollama serve
```

If you get "already running", that's fine — it auto-starts on macOS.

### Step 4 — Install Docker Desktop

Download from https://www.docker.com/products/docker-desktop/ (Apple Silicon).
Install and launch it.

### Step 5 — Clone and start

```bash
git clone https://github.com/563-563/mirofish-openclaw.git
cd mirofish-openclaw
docker compose up -d
```

Wait ~2 minutes for Neo4j health check to pass.

### Step 6 — Verify

Open a browser on the Mac Mini and go to:

- http://localhost:3000 — you should see the MiroFish UI
- http://localhost:7474 — Neo4j browser (neo4j / mirofish)

### Step 7 — Find your Mac Mini's IP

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

e.g. `http://192.168.1.50:3000`

That's it. No software to install on the Windows machine. MiroFish runs entirely on the Mac Mini — you just use the web UI from here.

### Step 2 — Run a feedback session

1. After a research cycle, grab the output you want to test:
   - Vault synthesis: `workspace-research/agents/vault/outputs/`
   - Atlas brief: `workspace-research/agents/atlas/outputs/`
   - Or any draft `.md` / `.pdf` / `.txt` file

2. In the MiroFish UI (`http://<mac-mini-ip>:3000`):
   - Click to upload your file
   - Enter a simulation requirement, e.g.:
     > Simulate how institutional PMs, retail traders, macro analysts, and risk managers would react to this research. Focus on pushback, blind spots, and counterarguments.
   - Run through: **Graph Build** → **Env Setup** → **Simulation** → **Report**

3. Read the report. Interview individual agents if you want to drill into specific reactions.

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
- Check Docker is running: `docker ps` should show `mirofish-offline` and `mirofish-neo4j`

**Ollama not responding:**
- `ollama list` — should show qwen3.5:27b and nomic-embed-text
- `ollama serve` — restart if needed

**Out of memory / slow:**
- Edit `mirofish-openclaw/.env`, change `LLM_MODEL_NAME=qwen3.5:27b` to `qwen3.5:9b`
- Then: `docker compose restart mirofish`

**Full reset (wipes all simulation data):**
```bash
cd mirofish-openclaw
docker compose down -v
docker compose up -d
```
