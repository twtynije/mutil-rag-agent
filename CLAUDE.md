# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

### Setup

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
copy .env.example .env
# Edit .env: set DASHSCOPE_API_KEY and KB_ADMIN_TOKEN
```

### Start Services (Windows)

Startup order: **Docker Compose (Milvus/Redis/open-websearch) → run.ps1 (FastAPI + MCP servers)**.

```powershell
# Start infrastructure + all application services
powershell -NoProfile -ExecutionPolicy Bypass -File .\run.ps1

# Start just infrastructure (Milvus, Redis, open-websearch)
docker compose up -d

# Stop everything
powershell -NoProfile -ExecutionPolicy Bypass -File .\run.ps1 -Stop
```

`run.ps1` launches: FastAPI (:9900), system MCP (:8005), websearch MCP (:8006), winlog MCP (:8008), network MCP (:8009), docker MCP (:8011).

### Knowledge Base

```powershell
python scripts\ingest_kb_corpus.py --dry-run    # preview chunks
python scripts\ingest_kb_corpus.py --reset       # write to Milvus
```

### Testing Alerts

```powershell
python scripts\mock_alert.py --scenario redis
python scripts\mock_alert.py --list-history
```

## Architecture

### Agent Graph (5 nodes)

Skill-first Plan-Execute-Replan with fork support. Defined in `app/agents/graph.py`:

```
START → skill_router → planner → executor → replanner → executor (loop) or END
                       ↑                                    │
                       └── reroute ─────────────────────────┘
```

**Skill Router** (`app/agents/skill_router.py`): Classifies user input, picks a skill from the registry. Falls back to `generic_oncall` if unsure. Non-OnCall input exits early with a rejection message.

**Planner** (`app/agents/planner.py`): Generates 2-3 step diagnosis plan from the selected skill's playbook. Uses `ainvoke_structured` to output a `Plan` schema (list of step strings).

**Executor** (`app/agents/executor.py`): Pops `plan[0]`, filters tools via `filter_tools_for_skill` (skill allowlist + permission mode), then runs. Two modes:
- `parallel` (default): `run_parallel_agent` batches read-only/concurrency-safe tools via `asyncio.gather`
- `serial` (fallback): `langchain.agents.create_agent` for troubleshooting

Agent/tool/decision combos are cached by `(skill, tool_names, runner_mode, perm_mode)`.

**Replanner** (`app/agents/replanner.py`): Evaluates evidence. Pre-LLM guard (`evaluate_replanner_pre_llm`) enforces max steps, repeated-step detection, and fast-path (skip LLM when enough plan remains and last step didn't fail). LLM outputs an `Act` with `is_finished` discriminator.

**Fork Mode** (`app/agents/fork_runner.py`): Skills with `context=fork` run in an isolated subgraph — the main graph only sees the final answer. Prevents context pollution for long-running skills.

### AgentHarness (V2 Control Plane)

`app/runtime/agent_harness.py` centralizes all prompts, model selection, budgets, and fallback logic. Every node sources its prompts and model choice from the harness singleton.

**Model layering** (each stage has a dedicated model entry):
| Stage | Model config key | Default |
|---|---|---|
| Router | `dashscope_router_model` | `qwen-turbo` |
| Planner / Replanner | `agent_planner_model` | falls back to router |
| Executor | `agent_executor_model` | falls back to `dashscope_chat_model` |
| Report | `agent_report_model` | falls back to `dashscope_chat_model` |
| RAG Chat | `dashscope_chat_model` | `qwen-max` |
| RAG Rewrite / Compact | router / chat model respectively | |

**Budget enforcement**: `harness_max_total_tokens` / `harness_max_total_ms` with `harness_budget_warn_ratio` (default 0.8) for warning events before hard cutoff.

**Degradation fallbacks**: `rag_fallback()` and `web_fallback()` return stable degraded context so callers don't need their own try/except.

**Error classification**: `classify_error()` maps exceptions to `ErrorKind` (transient, llm_recoverable, user_fixable, tool_unavailable, code_bug, unexpected).

### Skill System

Skills live as Markdown files with YAML frontmatter in `app/skills/definitions/<name>/SKILL.md`:

```yaml
name: host_resource_diagnosis
display_name: 主机资源诊断 (CPU/内存/磁盘)
description: 主机/容器 CPU 高、内存高/OOM、磁盘满等资源类故障
triggers: [cpu 高, 内存高, 磁盘满, oom]
allowed_tools: [search_knowledge_base, get_local_cpu_memory, get_local_disk_usage]
risk_level: low
context: inline   # or "fork" for isolated subgraph execution
```

**SkillRegistry** (`app/skills/registry.py`): Scans `definitions/` at startup, provides `to_router_menu()` for the Router LLM. `generic_oncall` is the mandatory fallback skill.

**Key constraints**:
- `agent_max_reroutes` (default 1) limits skill switching
- `agent_reroute_min_past_steps` (default 2) requires evidence before allowing reroute
- `tried_skills` list in state tracks rejected skills with reasons (NeurIPS 2025 "failure memory")

### Tool System

**ToolMeta** (`app/tools/meta.py`): Central registry declaring each tool's `read_only`, `concurrency_safe`, `destructive`, `risk_level`, and `max_result_chars`. Unregistered tools get conservative defaults (fail-closed).

**Permission system** (`app/runtime/permissions.py`): 4 modes — `read_only`, `normal`, `ask_destructive`, `bypass`. Controlled by `permission_mode` config or per-session override.

**Tool filtering** (`app/runtime/tool_filter.py`): 3-layer defense:
1. Skill `allowed_tools` list (hard wall) — plus auto-include all read-only tools
2. Permission mode check — evaluates each tool to allow/ask/deny
3. Guardrails blacklist — high-risk tools and notification tools

Tools visible to LLM = allow + ask; deny tools are hidden entirely.

### MCP Servers (Real Data Sources)

All are FastMCP-based, streamable-http transport, started by `run.ps1`:

| Server | Port | Tools |
|---|---|---|
| `system_server.py` | 8005 | `get_local_system_overview`, `get_local_cpu_memory`, `get_local_disk_usage`, `list_top_processes` |
| `websearch_server.py` | 8006 | `web_search` (via open-webSearch daemon) |
| `winlog_server.py` | 8008 | `query_windows_event` |
| `network_server.py` | 8009 | `ping_host`, `http_check`, `dns_lookup`, `check_port` |
| `docker_server.py` | 8011 | `docker_ps`, `docker_stats`, `docker_logs`, `docker_inspect`, `docker_restart` |

### RAG Pipeline

**Retrieval** (`app/services/rag/retrieval.py`): Hybrid search (BM25 + Vector + RRF fusion) → Reranker (DashScope `gte-rerank-v2`) → top-K to LLM. Each stage degrades gracefully on failure.

Config: `rag_hybrid_enabled` (default true), `rag_rerank_enabled` (default true), `rag_retrieve_k=20` (candidates before reranking), `rag_hybrid_bm25_weight=0.4`.

**Vector store**: DashScope `text-embedding-v4` (1024 dims) → Milvus collection `multi_agent_kb`. BM25 index is in-process memory, rebuilt on upload (configurable via `rag_bm25_refresh_on_upload`).

### LLM Routing

`app/core/llm.py` — `get_chat_llm()` routes to DashScope, DeepSeek, or local Ollama based on model name prefix and config:

- Model starts with `deepseek` → `https://api.deepseek.com` with thinking disabled by default
- `local_llm_force=true` → Ollama at `local_llm_base_url`
- `local_llm_enabled=true` + DashScope unreachable → auto-fallback to Ollama
- Everything else → DashScope OpenAI-compatible API

### State

`app/agents/state.py` defines `PlanExecuteState` (TypedDict). Key fields beyond the basic plan-execute pattern:

| Field | Type | Purpose |
|---|---|---|
| `selected_skill` | `str` | Skill Router's choice |
| `skill_reason` | `str` | Why that skill was chosen |
| `reroute_count` | `int` | Number of skill switches so far |
| `tried_skills` | `List[TriedSkill]` | Blacklist with reasons (operator.add reducer) |
| `pending_reroute` | `bool` | Replanner signals "switch skill, go back to Planner" |
| `inside_fork` | `bool` | Prevents infinite fork recursion |
| `transition_history` | `List[StateTransition]` | Structured timeline of every node exit |
| `permission_mode` | `str` | Per-session override of tool permission level |

### API Routes (all under `/api/v1`)

| Method | Path | Description |
|---|---|---|
| `POST` | `/aiops/diagnose` | SSE streaming fault diagnosis |
| `POST` | `/chat/stream` | SSE streaming RAG chat |
| `GET` | `/skills` | List available skills |
| `POST` | `/documents/upload` | Upload + index a document (requires `X-KB-Admin-Token`) |
| `GET` | `/documents` | List indexed documents |
| `DELETE` | `/documents/{source}` | Delete documents by source |
| `POST` | `/webhook/alertmanager` | Alertmanager webhook trigger |
| `GET` | `/health` | Health check |
| `GET` | `/health/ready` | Readiness check (includes Milvus status) |

### Web Search

Configured via `.env`:

```env
WEB_SEARCH_PROVIDER=open_websearch   # or mock
OPEN_WEBSEARCH_BASE_URL=http://127.0.0.1:3210
```

The `open_websearch` provider calls a local daemon (no API key needed). Docker Compose includes it as a service; `run.ps1` falls back to `npm run serve` if Docker is unavailable.

### Webhook Flow

Alertmanager pushes to `/api/v1/webhook/alertmanager` → enqueued for background AIOps diagnosis. Results stored and retrievable. Concurrency gated by `agent_max_concurrency` (default 2).
