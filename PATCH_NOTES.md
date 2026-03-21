# MiroFish-Offline — Patch Notes for `563-563/mirofish-openclaw`

This document describes every change made to the upstream `nikmcfly/MiroFish-Offline` repository to produce the `563-563/mirofish-openclaw` fork. Changes are organized by file and include the rationale for each modification. These notes are intended for use with Claude Code or any developer applying the patches manually.

---

## Overview of Changes

| Category | Files Affected |
|---|---|
| Network / Ollama config | `.env.example`, `docker-compose.yml` |
| Frontend API routing | `frontend/src/api/index.js`, `frontend/vite.config.js`, `frontend/.env` |
| LLM client — Ollama compatibility | `backend/app/utils/llm_client.py` |
| Report generation — dependency injection | `backend/app/api/report.py` |
| Language — English output | `backend/app/services/report_agent.py`, `backend/app/services/graph_tools.py`, `backend/app/services/ontology_generator.py`, `backend/app/services/oasis_profile_generator.py`, `backend/app/services/simulation_config_generator.py` |
| Interview timeout | `backend/app/services/graph_tools.py` |

---

## 1. `.env.example`

**Purpose:** Configure MiroFish to use a local Ollama instance instead of a cloud LLM API, with Neo4j credentials and embedding model settings suitable for the Mac Mini M4 setup.

**Changes:**

```env
# LLM — point to local Ollama via host.docker.internal
LLM_API_KEY=ollama
LLM_BASE_URL=http://host.docker.internal:11434/v1
LLM_MODEL_NAME=qwen3:8b

# Neo4j
NEO4J_URI=bolt://neo4j:7687
NEO4J_USER=neo4j
NEO4J_PASSWORD=mirofish

# Embeddings — also via Ollama
EMBEDDING_MODEL=nomic-embed-text
EMBEDDING_BASE_URL=http://host.docker.internal:11434

# OASIS/CAMEL-AI compatibility — mirrors LLM config
OPENAI_API_KEY=ollama
OPENAI_API_BASE_URL=http://host.docker.internal:11434/v1

# Ollama context window — prevents prompt truncation
OLLAMA_NUM_CTX=16384
```

**Rationale:** The upstream repo is configured for cloud APIs (Alibaba DashScope / qwen-plus). This fork targets fully local inference via Ollama on Apple Silicon. `host.docker.internal` is the Docker bridge hostname that lets containers reach the macOS host where Ollama runs natively for Metal GPU acceleration.

---

## 2. `docker-compose.yml`

**Purpose:** Add `host.docker.internal` bridge so containers can reach Ollama on the Mac host; tune Neo4j memory for the M4 24GB unified memory constraint.

**Changes — add to `mirofish` service:**

```yaml
extra_hosts:
  - "host.docker.internal:host-gateway"
```

**Changes — Neo4j memory tuning:**

```yaml
environment:
  - NEO4J_server_memory_heap_initial__size=256m
  - NEO4J_server_memory_heap_max__size=1g
  - NEO4J_server_memory_pagecache_size=512m
```

**Rationale:** Without `host-gateway`, containers cannot reach the host's Ollama server. Neo4j defaults are aggressive — capping it keeps enough unified memory free for Ollama model inference (qwen3:8b needs ~9.5GB).

---

## 3. `frontend/.env`

**Purpose:** Override the axios base URL so API calls route through the Vite proxy rather than hardcoding `localhost:5001` on the client side.

**File to create** (does not exist in upstream):

```env
VITE_API_BASE_URL=
```

**Rationale:** When accessing MiroFish from a remote machine (e.g. Windows browser hitting the Mac Mini's IP), the browser would resolve `localhost:5001` as the Windows machine's own localhost, not the Mac Mini. Setting `VITE_API_BASE_URL` to empty string was insufficient due to JavaScript falsy evaluation — see fix in `frontend/src/api/index.js` below.

---

## 4. `frontend/src/api/index.js`

**Purpose:** Fix API base URL so remote browsers route requests through the Vite proxy correctly.

**Change:**

```js
// BEFORE
baseURL: import.meta.env.VITE_API_BASE_URL || 'http://localhost:5001',

// AFTER
baseURL: '',
```

**Rationale:** The original fallback `|| 'http://localhost:5001'` means any falsy value (including empty string) still falls back to the hardcoded localhost URL. Setting `baseURL: ''` forces axios to use relative URLs (`/api/...`), which the Vite dev server proxy then forwards to the backend at `localhost:5001` on the server side — correctly regardless of which machine's browser is making the request.

---

## 5. `backend/app/utils/llm_client.py`

**Purpose:** Fix two Ollama compatibility issues that caused all LLM calls to hang or return 500 errors.

**Change 1 — Disable `response_format` for Ollama:**

```python
# BEFORE
response_format={"type": "json_object"}

# AFTER
response_format=(None if self._is_ollama() else {"type": "json_object"})
```

**Rationale:** Ollama's OpenAI-compatible API does not support `response_format: {"type": "json_object"}` for all models. Passing it causes the request to hang indefinitely and ultimately return a 500. Detecting Ollama via the port number in `base_url` and skipping this parameter fixes all JSON generation calls.

**Change 2 — Increase default context window:**

The `OLLAMA_NUM_CTX` env var (set in `.env` to `16384`) is read by the client and passed via `extra_body`. Ensure this is present in `.env` — the client code already supports it.

---

## 6. `backend/app/api/report.py`

**Purpose:** Fix two bugs that prevented report generation from ever starting.

### Bug 1 — Missing `GraphToolsService` dependency injection

The `ReportAgent` constructor requires a `GraphToolsService` instance but the `run_generate()` function instantiated `ReportAgent` without it.

**Change — inside `run_generate()`, replace:**

```python
# BEFORE
agent = ReportAgent(
    graph_id=graph_id,
    simulation_id=simulation_id,
    simulation_requirement=simulation_requirement
)

# AFTER
from ..services.graph_tools import GraphToolsService
from flask import current_app
storage = current_app.extensions.get('neo4j_storage')
if not storage:
    raise ValueError('GraphStorage not initialized')
graph_tools = GraphToolsService(storage=storage)
agent = ReportAgent(
    graph_id=graph_id,
    simulation_id=simulation_id,
    simulation_requirement=simulation_requirement,
    graph_tools=graph_tools
)
```

**Rationale:** `ReportAgent.__init__` raises `ValueError` if `graph_tools` is not passed. The debug tool endpoints in the same file already show the correct pattern for getting storage from `current_app.extensions`.

### Bug 2 — Flask app context not available in background thread

`run_generate()` runs in a daemon thread but `current_app` is only available within a Flask request context. The thread inherits no app context, causing `Working outside of application context` errors.

**Change — replace the thread launch block:**

```python
# BEFORE
thread = threading.Thread(target=run_generate, daemon=True)
thread.start()

# AFTER
from flask import current_app
app = current_app._get_current_object()
def run_generate_with_context():
    with app.app_context():
        run_generate()
thread = threading.Thread(target=run_generate_with_context, daemon=True)
thread.start()
```

**Rationale:** Capturing the actual app object (not the proxy) before spawning the thread and wrapping the call in `app.app_context()` makes `current_app` and `current_app.extensions` available inside the thread.

---

## 7. `backend/app/services/report_agent.py` — English language output

**Purpose:** Force all LLM prompts to generate output in English regardless of input document language. The upstream repo defaults to Chinese when input material is Chinese.

### 7a. `PLAN_SYSTEM_PROMPT`

Replace the entire Chinese system prompt with an English equivalent. Key instruction to add at the end:

```
All output must be in English.
```

### 7b. `PLAN_USER_PROMPT_TEMPLATE`

Replace all Chinese field labels and instructions with English equivalents.

### 7c. `SECTION_SYSTEM_PROMPT_TEMPLATE`

**Critical change — replace the language rule:**

```
# BEFORE (Chinese)
- 如果模拟需求和材料原文是中文的，报告必须全部使用中文撰写
- 当你引用工具返回的英文或中英混杂内容时，必须将其翻译为流畅的中文后再写入报告

# AFTER (English)
- The report must be written entirely in English regardless of the language of the input material or simulation requirements
- When citing tool results in any language, translate them into fluent English before writing into the report
```

Replace all other Chinese instructions, section headers, workflow descriptions, and format examples with English equivalents throughout the template.

### 7d. `SECTION_USER_PROMPT_TEMPLATE`

Replace all Chinese instructions with English. Add explicit English instruction at the end:

```
output Final Answer (pure body text, no headings, in English)
```

### 7e. React loop message templates

Replace all Chinese strings:

| Variable | Change |
|---|---|
| `REACT_OBSERVATION_TEMPLATE` | Translate all Chinese labels to English |
| `REACT_INSUFFICIENT_TOOLS_MSG` | Translate to English |
| `REACT_INSUFFICIENT_TOOLS_MSG_ALT` | Translate to English |
| `REACT_TOOL_LIMIT_MSG` | Translate to English |
| `REACT_UNUSED_TOOLS_HINT` | Translate to English |
| `REACT_FORCE_FINAL_MSG` | Translate to English, add "in English" |

### 7f. `CHAT_SYSTEM_PROMPT_TEMPLATE`

```python
# BEFORE
你是一个简洁高效的模拟预测助手。

# AFTER
You are a concise and efficient simulation prediction assistant. Always respond in English.
```

### 7g. Inline strings

```python
# Error message
# BEFORE
return f"未知工具: {tool_name}。请使用以下工具之一: insight_forge, panorama_search, quick_search"
# AFTER
return f"Unknown tool: {tool_name}. Please use one of: insight_forge, panorama_search, quick_search"

# Continue generation message
# BEFORE
messages.append({"role": "user", "content": "请继续生成内容。"})
# AFTER
messages.append({"role": "user", "content": "Please continue generating content in English."})

# Conflict retry messages
# BEFORE
"- 调用一个工具（输出一个 <tool_call> 块，不要写 Final Answer）\n"
"- 输出最终内容（以 'Final Answer:' 开头，不要包含 <tool_call>）\n"
"请重新回复，只做其中一件事。"
# AFTER
"- Call one tool (output a <tool_call> block, do not write Final Answer)\n"
"- Output final content (starting with 'Final Answer:', do not include <tool_call>)\n"
"Please reply again, doing only one of the above."

# Empty response fallback
# BEFORE
final_answer = f"（本章节生成失败：LLM 返回空响应，请稍后重试）"
# AFTER
final_answer = f"(Section generation failed: LLM returned empty response, please try again later)"

# Chat observation suffix
# BEFORE
CHAT_OBSERVATION_SUFFIX = "\n\n请简洁回答问题。"
# AFTER
CHAT_OBSERVATION_SUFFIX = "\n\nPlease answer concisely in English."
```

---

## 8. `backend/app/services/graph_tools.py`

### 8a. Interview timeout

```python
# BEFORE
timeout=180.0

# AFTER
timeout=600.0
```

**Rationale:** 180 seconds is insufficient for a local LLM (qwen3:8b) to process an interview prompt, generate a response, and return it. 600 seconds (10 minutes) gives adequate headroom for multi-agent interview calls.

### 8b. Interview report labels (English)

Replace all Chinese strings in `InterviewResult.to_text()` and related methods:

| Before | After |
|---|---|
| `## 深度采访报告` | `## In-Depth Interview Report` |
| `**采访主题:**` | `**Interview Topic:**` |
| `**采访人数:**` | `**Interviewed:**` |
| `### 采访对象选择理由` | `### Reason for Agent Selection` |
| `### 采访实录` | `### Interview Transcript` |
| `#### 采访 #{i}:` | `#### Interview #{i}:` |
| `（无采访记录）` | `(No interview records)` |
| `### 采访摘要与核心观点` | `### Interview Summary & Key Perspectives` |

### 8c. Interview system prompts (English)

Replace Chinese system/user prompts in `_select_agents_with_llm()`, `_generate_interview_questions()`, and `_generate_interview_summary()`:

```python
# Agent selection system prompt
# BEFORE
你是一个专业的采访策划专家。你的任务是根据采访需求，从模拟Agent列表中选择最适合采访的对象。
# AFTER
You are a professional interview planning expert. Your task is to select the most suitable Agents to interview from the simulated Agent list based on the interview requirements.

# Question generation system prompt
# BEFORE
你是一个专业的记者/采访者。根据采访需求，生成3-5个深度采访问题。
# AFTER
You are a professional journalist/interviewer. Based on the interview requirements, generate 3-5 in-depth interview questions.

# Summary system prompt
# BEFORE
你是一个专业的新闻编辑。请根据多位受访者的回答，生成一份采访摘要。
# AFTER
You are a professional news editor. Based on the responses from multiple interviewees, generate an interview summary in English.
```

### 8d. Error messages (English)

```python
# BEFORE
result.summary = "未找到可采访的Agent人设文件"
# AFTER
result.summary = "No Agent persona files found for interview"

# BEFORE
result.summary = f"采访API调用失败：{error_msg}。..."
# AFTER
result.summary = f"Interview API call failed: {error_msg}. Please check OASIS simulation environment status."

# BEFORE
result.summary = f"采访失败：{str(e)}。..."
# AFTER
result.summary = f"Interview failed: {str(e)}. Simulation environment may be closed, please ensure OASIS is running."

# BEFORE
result.summary = f"采访过程发生错误：{str(e)}"
# AFTER
result.summary = f"Interview process error: {str(e)}"

# BEFORE
return "未完成任何采访"
# AFTER
return "No interviews completed"

# BEFORE
return f"共采访了{len(interviews)}位受访者，包括：" + "、".join(...)
# AFTER
return f"Interviewed {len(interviews)} respondents including: " + ", ".join(...)
```

### 8e. Problem decomposition prompt (English)

```python
# BEFORE
system_prompt = """你是一个专业的问题分析专家。你的任务是将一个复杂问题分解为多个可以在模拟世界中独立观察的子问题。
...
请将以下问题分解为{max_queries}个子问题："""

# AFTER
system_prompt = """You are a professional question analysis expert. Your task is to break down a complex question into multiple sub-questions that can be independently observed in the simulated world.
...
Please break down the following question into {max_queries} sub-questions:"""
```

### 8f. Quote format

```python
# BEFORE
- 引用受访者原话时使用中文引号「」
# AFTER
- Use standard English quotation marks "" when quoting interviewees
```

---

## 9. `backend/app/services/ontology_generator.py`

**Change — analysis summary field instruction:**

```python
# BEFORE
"analysis_summary": "对文本内容的简要分析说明（中文）"

# AFTER
"analysis_summary": "Brief analysis summary of the document content (in English)"
```

---

## 10. `backend/app/services/oasis_profile_generator.py`

**Purpose:** Generate agent personas in English instead of Chinese.

**Changes:**

```python
# Base prompt
# BEFORE
你是社交媒体用户画像生成专家。生成详细、真实的人设用于舆论模拟,...使用中文。
# AFTER
You are a social media user persona generation expert. Generate detailed, realistic personas for opinion simulation... Use English.

# Country field instruction
# BEFORE
6. country: 国家（使用中文，如"中国"）
# AFTER
6. country: Country (in English, e.g. "China")

# Language instruction (Person type)
# BEFORE
- 使用中文（除了gender字段必须用英文male/female）
# AFTER
- Use English throughout (gender field must be male/female)

# Language instruction (Organization type)
# BEFORE
- 使用中文（除了gender字段必须用英文"other"）
# AFTER
- Use English throughout (gender field must be "other")

# Field instructions
# BEFORE
请生成JSON，包含以下字段:
3. age: 年龄数字（必须是整数）
4. gender: 性别，必须是英文: "male" 或 "female"
- 所有字段值必须是字符串或数字，不要使用换行符
- persona必须是一段连贯的文字描述
- age必须是有效的整数，gender必须是"male"或"female"

# AFTER
Please generate JSON with the following fields:
3. age: Age as a number (must be an integer)
4. gender: Gender, must be: "male" or "female"
- All field values must be strings or numbers, do not use newlines
- persona must be a coherent text description
- age must be a valid integer, gender must be "male" or "female"
```

---

## 11. `backend/app/services/simulation_config_generator.py`

**Purpose:** Translate config generation log labels to English.

**Changes:**

```python
# BEFORE
时间配置:
事件配置:

# AFTER
Time configuration:
Event configuration:
```

---

## Ollama Environment — Host Configuration

These are not file changes but required host-level configuration on the Mac running Ollama. Add to `~/.zshrc`:

```bash
export OLLAMA_HOST=0.0.0.0:11434
export OLLAMA_CONTEXT_LENGTH=32768
export OLLAMA_FLASH_ATTENTION=true
```

And restart via brew services or run manually:

```bash
OLLAMA_HOST=0.0.0.0:11434 OLLAMA_CONTEXT_LENGTH=32768 OLLAMA_FLASH_ATTENTION=true ollama serve
```

**Rationale:** By default Ollama listens only on `127.0.0.1`, making it unreachable from Docker containers even via `host.docker.internal`. Binding to `0.0.0.0` exposes it on all interfaces. Flash attention improves inference speed on Apple Silicon.

---

## Required Models

Pull these before starting the stack:

```bash
ollama pull qwen3:8b          # Primary LLM — ~5.2GB
ollama pull nomic-embed-text  # Embeddings — ~274MB
```

**Note:** `qwen3.5:9b` and `qwen3.5:27b` were tested but caused inference hangs on Ollama 0.18.0 with Apple M4. `qwen3:8b` is stable and recommended for this hardware/version combination.

---

## Known Remaining Issues

- **Graph memory updater:** `创建图谱记忆更新器失败: 启用图谱记忆更新时必须提供 storage` — the `SimulationRunner` has the same DI issue as the report generator. The simulation still completes successfully; this only affects in-simulation graph memory updates.
- **Remaining Chinese strings:** Some inline log messages and docstrings remain in Chinese. These are cosmetic and do not affect functionality or output quality.
- **Neo4j stale PID on restart:** If the Mac shuts down unexpectedly, Neo4j may fail to start due to a stale PID file. Fix: `docker compose down -v && docker compose up -d` (note: `-v` wipes simulation data).
