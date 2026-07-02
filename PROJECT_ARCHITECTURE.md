# 智能 OnCall Agent 系统 — 技术架构文档

## 一、项目概述

基于 LangGraph + MCP 协议构建的 **Skill-first 多智能体 AIOps 平台**，通过"先选 Skill 再规划、先收敛上下文再调用工具"的核心思路，整合知识库检索、实时系统诊断、联网搜索三大能力，实现从告警触发到诊断报告生成的全自动化闭环。

**核心指标：**

| 指标 | 优化结果 |
|---|---|
| Planner prompt tokens | 9098 → 575，下降 93.5% |
| 全链路 prompt tokens | 10526 → 2450，下降 76.7% |
| 全链路 total tokens | 11889 → 3988，下降 66.5% |
| 工具 catalog prompt tokens | 下降 55.3% |
| 只读工具并行执行 | 1.06s → 0.22s，加速 4.88x |
| RAG 文档规模 | 954 个文档 / 4080 个 chunks |
| RAG R@1 | 83.33% → 91.67% |
| RAG MRR | 0.882 → 0.938 |

---

## 二、技术栈

### 后端核心
| 类别 | 技术 | 版本 |
|---|---|---|
| Web 框架 | FastAPI + Uvicorn | 0.115+ / 0.32+ |
| 流式传输 | SSE (sse-starlette) | 2.1+ |
| Agent 编排 | LangGraph (StateGraph) | 1.0+ |
| LLM 框架 | LangChain | 1.0+ |
| LLM 调用 | langchain-openai (ChatOpenAI) | 1.0+ |
| LLM 服务 | DashScope (通义千问) / DeepSeek / Ollama | — |
| 结构化输出 | Pydantic | 2.9+ |
| 配置管理 | Pydantic-Settings + python-dotenv | 2.5+ |

### 向量检索 (RAG)
| 类别 | 技术 | 说明 |
|---|---|---|
| 向量数据库 | Milvus (pymilvus + langchain-milvus) | 2.4+ / 0.3.3+ |
| Embedding | DashScope text-embedding-v4 | 1024 维 |
| 关键词检索 | BM25 (rank_bm25) | 进程内存索引 |
| 融合算法 | RRF (Reciprocal Rank Fusion) | BM25 权重 0.4 |
| 精排模型 | DashScope gte-rerank-v2 | Cross-Encoder |

### MCP 工具协议
| 类别 | 技术 | 说明 |
|---|---|---|
| 服务端框架 | FastMCP | 2.14+ |
| 客户端适配 | langchain-mcp-adapters | 0.2.1+ |
| 传输协议 | streamable-http | — |
| 系统监控 | psutil | 5.9+ |
| Docker API | docker-py | — |

### 基础设施
| 类别 | 技术 |
|---|---|
| 容器化 | Docker + Docker Compose |
| 元数据存储 (Milvus 依赖) | etcd v3.5.5 |
| 对象存储 (Milvus 依赖) | MinIO |
| 会话记忆 | Redis 7 (可选) |
| Milvus UI | Attu v2.4 |

### 其他依赖
| 类别 | 技术 |
|---|---|
| 日志 | Loguru |
| HTTP 客户端 | httpx |
| Token 计数 | tiktoken |
| 文档解析 | PyYAML (SKILL.md 解析) |
| 文档切分 | langchain-text-splitters |

### 前端
| 类别 | 技术 |
|---|---|
| 页面结构 | HTML5 |
| 样式 | TailwindCSS (CDN) |
| 交互 | Vanilla JavaScript |
| 流式消费 | EventSource API (SSE) |

---

## 三、整体架构

```
用户输入 / Alertmanager Webhook
              │
              ▼
┌──────────────────────────────────────────────────────────┐
│                  FastAPI API 层 (:9900)                   │
│                                                          │
│  POST /api/v1/aiops/diagnose    SSE 流式故障诊断          │
│  POST /api/v1/chat/stream       SSE 流式 RAG 对话         │
│  POST /api/v1/webhook/alertmanager  Alertmanager 告警接入  │
│  POST /api/v1/documents/upload  知识库文档上传            │
│  GET  /api/v1/documents         文档列表                 │
│  DELETE /api/v1/documents/{src} 删除文档                 │
│  GET  /api/v1/skills            技能列表                 │
│  GET  /api/v1/health            健康检查                 │
│  GET  /api/v1/health/ready      就绪检查 (含 Milvus)     │
└──────────────────────┬───────────────────────────────────┘
                       │
                       ▼
┌──────────────────────────────────────────────────────────┐
│               AgentHarness 集中控制面                      │
│                                                          │
│  统一管理: Prompt · 模型路由 · 预算控制 · 降级策略 · 错误分类  │
└──────────────────────┬───────────────────────────────────┘
                       │
          ┌────────────┴────────────┐
          │                         │
┌─────────▼────────┐    ┌───────────▼──────────┐
│  AIOps 诊断链路    │    │   RAG Chat 对话链路    │
│  5 节点 LangGraph  │    │  检索 → 工具 → 回答    │
│                   │    │                       │
│  SkillRouter      │    │  Query Rewrite        │
│      ↓            │    │  (指代消解)            │
│  Planner          │    │       ↓               │
│      ↓            │    │  Hybrid Search        │
│  Executor         │    │  (BM25 + Vector)      │
│      ↓            │    │       ↓               │
│  Replanner        │    │  Reranker             │
│      ↓            │    │  (gte-rerank-v2)      │
│  Report           │    │       ↓               │
│                   │    │  LLM 回答 + 工具调用    │
└─────────┬─────────┘    └───────────┬──────────┘
          │                         │
          └────────────┬────────────┘
                       ▼
┌──────────────────────────────────────────────────────────┐
│                     工具 / 数据层                          │
│                                                          │
│  ┌────────┐ ┌────────┐ ┌────────┐ ┌────────┐ ┌────────┐ │
│  │ System │ │ WinLog │ │Network │ │ Docker │ │WebSrch │ │
│  │ :8005  │ │ :8008  │ │ :8009  │ │ :8011  │ │ :8006  │ │
│  │ psutil │ │EventLog│ │ping/   │ │ps/     │ │本地    │ │
│  │ 实时   │ │Windows │ │dns/    │ │stats/  │ │daemon  │ │
│  │ 采集   │ │事件    │ │http/   │ │logs/   │ │        │ │
│  │        │ │        │ │port    │ │inspect │ │        │ │
│  └────────┘ └────────┘ └────────┘ └────────┘ └────────┘ │
│                                                          │
│  ┌──────────────────────────────────────────────────┐   │
│  │               RAG 知识库 (Milvus)                  │   │
│  │  DashScope text-embedding-v4 → multi_agent_kb     │   │
│  │  Hybrid Search (BM25 + Vector RRF) → Reranker     │   │
│  └──────────────────────────────────────────────────┘   │
└──────────────────────────────────────────────────────────┘
```

---

## 四、AIOps 诊断链路（核心）

### 4.1 LangGraph 图结构

```
START → skill_router → planner → executor → replanner ──→ executor (loop)
                         ↑                               │
                         └── reroute ────────────────────┘
                                          │
                                     is_finished=true
                                          │
                                          ▼
                                         END
```

图定义在 `app/agents/graph.py`，编译一次全局复用：

```python
workflow = StateGraph(PlanExecuteState)

workflow.add_node("skill_router", skill_router_node)
workflow.add_node("planner", plan_node)
workflow.add_node("executor", execute_node)
workflow.add_node("replanner", replan_node)
workflow.add_node("fork_skill", fork_skill_node)

workflow.add_edge(START, "skill_router")
workflow.add_conditional_edges("skill_router", route_after_skill, {
    "planner": "planner",
    "fork_skill": "fork_skill",
    END: END,
})
workflow.add_edge("planner", "executor")
workflow.add_edge("executor", "replanner")
workflow.add_conditional_edges("replanner", should_end, {
    "executor": "executor",
    "planner": "planner",  # reroute 时回 Planner
    END: END,
})
```

### 4.2 State 定义（状态管理）

状态是一个 `TypedDict`，在 5 个节点之间流转。LangGraph 负责在每个节点执行完后把返回值合并进去。

```python
class PlanExecuteState(TypedDict, total=False):
    # ===== 核心字段 =====
    input: str                              # 用户原始问题（不变）
    selected_skill: str                     # SkillRouter 选定的 Skill 名
    skill_reason: str                       # 为什么选这个 Skill
    plan: List[str]                         # 待执行步骤列表（覆盖写入）
    past_steps: Annotated[List[Tuple[str, str]], operator.add]  # 已完成步骤（追加）
    response: str                           # 最终报告（有值即触发 END）
    iteration: int                          # 已执行步数

    # ===== Skill Reroute =====
    reroute_count: int                      # 已触发的 Skill 切换次数
    tried_skills: Annotated[List[TriedSkill], operator.add]  # 失败 Skill 黑名单（追加）
    pending_reroute: bool                   # 是否要回 Planner 重新规划

    # ===== Fork 模式 =====
    inside_fork: bool                       # 是否在子图内（防无限递归）

    # ===== 权限 & 审计 =====
    permission_mode: str                    # 当前权限模式
    transition_history: Annotated[List[StateTransition], operator.add]  # 节点出口记录（追加）
```

**合并策略：**
- 普通字段（`plan`, `response`, `selected_skill`）：覆盖，新值替换旧值
- `Annotated[List, operator.add]` 字段（`past_steps`, `tried_skills`, `transition_history`）：追加，不删除旧数据

### 4.3 节点 1：SkillRouter（技能路由器）

**文件：** `app/agents/skill_router.py`

**职责：** 判断用户输入是否属于 OnCall 运维范围，从 Skill 菜单中选择一个最匹配的。

**模型：** `dashscope_router_model` (默认 `qwen-turbo`)，temperature=0

**结构化输出 Schema：**
```python
class SkillChoice(BaseModel):
    is_oncall: bool       # 是否属于运维诊断范围
    skill_name: str       # 选中的 Skill 名 (snake_case)
    confidence: float     # 0~1 置信度
    reason: str           # 一句话理由
```

**处理流程：**
1. 构建 Router 消息：50 行 System Prompt + Skill 菜单（4 个 Skill 卡片） + 用户输入
2. 调 LLM 结构化输出 `SkillChoice`
3. 如果 `is_oncall=false`：直接返回 rejection 消息，设 `response` 触发 END，不跑后续链路
4. 如果 LLM 返回的 skill 名不存在：回退到 `generic_oncall`
5. 如果 LLM 调用完全失败：走规则兜底——关键词匹配判断是否 OnCall，是则放行到 `generic_oncall`

**三层兜底：**
```
LLM 正常 + 匹配到 → 使用选中的 Skill
LLM 正常 + 未匹配 → generic_oncall
LLM 返回不存在的 Skill → generic_oncall
LLM 调用异常 + 关键词命中 OnCall → generic_oncall
LLM 调用异常 + 关键词未命中 → 拒绝（直接 END）
```

**关于 rejection 的详细设计：**
当 Router 判断输入不在 OnCall 范围时（如闲聊、天气、美食），系统会生成一段结构化的拒绝回复：
```markdown
# 无法启动 OnCall 诊断
你输入的内容是：`<原始输入>`。
它看起来不是运维告警、故障现象、监控指标异常、日志异常、
发布变更或系统稳定性问题，因此我没有继续调用知识库、监控工具或日志工具。

如果你想进行故障诊断，请补充类似下面的信息：
- 服务/实例：例如 redis-master-01、web-api
- 异常现象：例如 CPU 高、内存 98%、5xx 升高
- 持续时间：例如持续 10 分钟、最近 1 小时
- 影响范围：例如部分用户失败、核心接口不可用
```

### 4.4 节点 2：Planner（计划生成器）

**文件：** `app/agents/planner.py`

**职责：** 基于 SkillRouter 选中的 Skill Playbook，生成 2-3 步诊断计划。

**模型：** `agent_planner_model`（默认 fallback 到 router_model），temperature=0

**结构化输出 Schema：**
```python
class Plan(BaseModel):
    steps: List[str]  # 按顺序执行的步骤列表，每步对应一次工具调用
```

**Prompt 设计（Skill-first 的核心）：**

System Prompt 固定（约 200 字符）：
```
你是一名资深 SRE，负责把用户告警/运维问题拆成可执行诊断计划。

# 计划要求
1. 基于用户输入和当前 Skill Playbook 生成 2-3 步，每步一句话。
2. 每一步必须能用一次工具调用完成。
3. 顺序必须是: 收集关键证据 → 汇总结论。
4. 最后一步必须是: "汇总诊断结论，输出根因 + 处置建议"。
5. 不要编造工具名；优先使用 Playbook 中出现的工具名。
```

User Template 只注入一个 Skill 的 Playbook：
```
# 用户输入
{input}

# 选定的 Skill: {skill_display_name}
以下是该故障类型的标准 Playbook。请基于它生成具体可执行的步骤。

{skill_playbook}    ← 只这一份，不是全量 SOP

# 输出要求
按 Plan schema 输出 2-3 步计划。
```

**为什么 tokens 从 9098 降到 575：**
- V1：Planner 收到全量 SOP（5 份 × 1500+ 字）+ 全量工具列表（20+ 个工具描述）
- V2：Router 先选方向，Planner 只收一份 Playbook（~512 字符）

**失败兜底：**
```python
def planner_fallback_plan(reason):
    if reason == "empty_plan":
        return ["汇总现有信息，给出诊断结论"]
    return [
        "查询知识库，寻找类似问题的处理经验",
        "汇总现有信息，给出诊断结论",
    ]
```

### 4.5 节点 3：Executor（执行器）

**文件：** `app/agents/executor.py`

**职责：** 取 plan 的第一条步骤，经过三层工具过滤后，调用工具采集数据。

**模型：** `agent_executor_model`（默认 fallback 到 `dashscope_chat_model`），temperature=0

**两种执行模式：**

#### 并行模式（默认，`executor_parallel_enabled=true`）

`app/runtime/tool_runner.py` — `run_parallel_agent()`：

1. LLM 决定调用哪些工具 → 得到一组 tool_calls
2. `partition_tool_calls()` 按 `ToolMeta.concurrency_safe` 切批：
   - 相邻的 `concurrency_safe=True` 工具合并到同一批 → `asyncio.gather` 并行跑
   - 遇到 `concurrency_safe=False` 的工具 → 单独一批串行执行
   - 写操作后面的读操作自动切新批（保护顺序）
3. 单批最大并发 6（`executor_max_parallel`）
4. 每步最多 4 轮 LLM↔Tool 往返（`executor_max_iters`）
5. 每个工具调用做：
   - 异常隔离（一个工具失败不影响同批其他工具）
   - 结果截断（按 `ToolMeta.max_result_chars`）
   - 流式 token 推送（`astream` 替代 `ainvoke`，前端实时显示 LLM 输出）

**效果：** 5 个独立只读工具 1.06s → 0.22s，加速 4.88x

#### 串行模式（回退，`executor_parallel_enabled=false`）

使用 `langchain.agents.create_agent` 默认串行执行，用于排错对比。

**Agent 缓存：**

key = `(skill, tool_names_tuple, runner_mode, perm_mode)`，相同组合复用，避免重复构建 LLM + 工具绑定。

### 4.6 节点 4：Replanner（复盘决策器）

**文件：** `app/agents/replanner.py`

**职责：** 评估已收集的证据，决定下一步动作。

**模型：**
- 决策：`agent_planner_model`（默认 fallback 到 router_model），temperature=0
- 报告合成：`agent_report_model`（默认 fallback 到 chat_model），temperature=0.2

**结构化输出 Schema：**
```python
class Act(BaseModel):
    is_finished: bool       # 是否已完成诊断（核心 discriminator）
    plan: List[str] = []    # is_finished=false 时的剩余步骤
    response: str = ""      # is_finished=true 时的完整报告 Markdown
    should_reroute: bool = False   # 是否建议切换 Skill
    new_skill: str = ""            # 要切换到的新 Skill 名
    reroute_reason: str = ""       # 切换原因
```

**Pre-LLM Guard（前置保护）：**

进入 LLM 之前，Harness 做三道硬检查，满足条件直接跳过 LLM 调用：

```python
def evaluate_replanner_pre_llm(state):
    # 检查 1：已达最大步数？（agent_max_steps=5）
    if iteration >= 5:
        return force_report  # 强制收尾

    # 检查 2：最近 3 步是否同一操作？
    if 最近 3 步的 fp 相同:
        return force_report  # 防死循环

    # 检查 3：剩余 plan >= 2 且上一步成功？→ 快路径
    if 剩余步数 >= 2 and 上一步未失败:
        return continue_fast_path  # 跳过 LLM，直接下一步

    # 都不满足 → 调 LLM
    return allow_llm
```

**Fast Path 逻辑：**
```
如果 plan 剩余 >= agent_replanner_fast_path_threshold（默认 2）
且上一步执行成功
→ 直接跳过 Replanner LLM，pop plan[0] 进入下一步
```

**Reroute 机制（Supervisor + Handoff 保守版）：**

当方向错误时（如查 CPU 发现是容器问题），LLM 可以提议切换 Skill。代码层 6 道校验：

```
门槛 1: past_steps >= agent_reroute_min_past_steps (默认 2)
         → 至少 2 步才能说"方向错了"
门槛 2: reroute_count < agent_max_reroutes (默认 1)
         → 最多切 1 次，防止反复横跳
门槛 3: new_skill ≠ 当前 selected_skill
         → 不能自己切自己
门槛 4: new_skill 不在 tried_skills 黑名单
         → 防止回环（NeurIPS 2025 "failure memory"）
门槛 5: new_skill 在 SkillRegistry 中真实存在
         → 防 LLM 幻觉编名字
门槛 6: LLM 必须填写 reroute_reason
         → 有据可查
```

通过后：`selected_skill` 更新为新 Skill，旧 Skill 写入 `tried_skills`（含失败原因），`plan` 清空，标记 `pending_reroute=True`，图路由回 Planner 用新 Skill 的 Playbook 重新生成步骤。

**分阶段报告合成：**

Replanner LLM（flash 模型）决定 `is_finished=true` 后，再用 `report_model`（默认 qwen-max）单独写一份高质量 5 段 SRE 报告。如果两个模型是同一个，直接复用 draft 省一次调用。

**三层防死循环：**
1. Prompt 层：强调"尽快收尾，控制在 5 步以内"
2. Pre-LLM Guard 层：超步数/重复步骤直接 force_report
3. 兜底层：LLM 失败/空返回 → `_force_summary()` 模板生成简单报告

**force_summary 模板（硬兜底）：**
```markdown
# 故障诊断报告
**生成时间**: 2026-06-12 15:30 CST

## 问题
<用户原始输入>

## 收集到的信息
**1. <步骤1描述>**
<结果前300字符>

**2. <步骤2描述>**
<结果前300字符>

## 结论
基于以上信息，建议进一步人工确认根因和处置方案。
```

### 4.7 Fork 模式（子图隔离执行）

**文件：** `app/agents/fork_runner.py`

**用途：** 标记 `context: fork` 的 Skill 在独立子图中跑完整的 plan-execute-replan，最终只将 `response` 写回主线。

**设计动机：** 长任务（报告生成、联网研究）如果 inline 执行，中间过程的完整对话历史会污染主图上下文，影响后续判断。fork 子图隔离上下文 + Token 独立预算。

**防无限递归：** 子图的 `inside_fork=True`，`route_after_skill` 看到此标记退化为 inline 模式（planner→executor→replanner），不会再 fork。

**异常兜底：** 子图异常时返回 fallback 提示，不中断整个 SSE 流。

### 4.8 SSE 流式推送

**文件：** `app/services/aiops_service.py`

**设计：** 主循环同时消费两个来源：
- `graph.astream()` 的节点事件（skill_router/planner/executor/replanner 出口）
- Executor 内部 `emit_stream()` 旁路推送的 token/工具调用/usage 事件

通过 `asyncio.Queue` 合并，统一 yield 给 `EventSourceResponse`。

**事件类型：**

| 事件 | 来源节点 | 携带数据 |
|---|---|---|
| `start` | 服务入口 | query, session_id |
| `skill_selected` | skill_router | skill_name, reason |
| `plan` | planner | plan 步骤列表 |
| `step_complete` | executor | 步骤名, 结果预览 |
| `replan` | replanner | 新 plan |
| `report` | replanner / fork_skill | Markdown 报告全文 |
| `step_token` | executor (astream) | LLM 输出的 token 片段 |
| `tool_call` | tool_runner | 工具名, 耗时, 状态 |
| `usage` | executor | input/output/total tokens |
| `transition` | 所有节点 | 节点出口记录 (审计) |
| `complete` | 服务出口 | 汇总统计 |
| `error` | 异常 | 错误类型, 消息 |

---

## 五、AgentHarness 集中控制面

**文件：** `app/runtime/agent_harness.py`

### 5.1 设计动机

V1 中每个 Agent 节点各自管理自己的 prompt、模型选择、异常处理。改一个 prompt 要翻 6 个文件，模型切换容易不一致。Harness 把所有运行时策略集中到一个单例：

```
                  ┌──────────────────────┐
                  │     AgentHarness      │
                  │     (全局单例)         │
                  │                       │
                  │  1. Prompt 管理       │
                  │  2. 模型分层路由       │
                  │  3. 预算双重控制       │
                  │  4. 降级 Fallback     │
                  │  5. 错误分类          │
                  │  6. 前置保护          │
                  │  7. 配额控制          │
                  └──────┬──┬──┬──┬──────┘
                         │  │  │  │
              ┌──────────┘  │  │  └──────────┐
              ▼              ▼  ▼              ▼
          Router        Planner  Executor   Replanner
```

### 5.2 Prompt 管理

所有阶段的 System Prompt 和 User Template 都在 Harness 里定义为类常量：

| Prompt | 使用者 | 字符数 |
|---|---|---|
| `_SKILL_ROUTER_SYSTEM_PROMPT` | SkillRouter | ~700 |
| `_SKILL_ROUTER_USER_TEMPLATE` | SkillRouter | ~150 |
| `_PLANNER_SYSTEM_PROMPT` | Planner | ~250 |
| `_PLANNER_USER_TEMPLATE` | Planner | ~200 |
| `_EXECUTOR_SYSTEM_PROMPT` | Executor | ~200 |
| `_EXECUTOR_TASK_TEMPLATE` | Executor | ~100 |
| `_REPLANNER_SYSTEM_PROMPT` | Replanner | ~800 |
| `_REPLANNER_USER_TEMPLATE` | Replanner | ~500 |
| `_REPORT_SYSTEM_PROMPT` | Report | ~200 |
| `_REPORT_USER_TEMPLATE` | Report | ~100 |
| `_RAG_SYSTEM_PROMPT` | RAG Chat | ~250 |
| `_RAG_USER_TEMPLATE` | RAG Chat | ~250 |
| `_RAG_REWRITE_TEMPLATE` | Query Rewrite | ~250 |
| `_RAG_COMPACT_TEMPLATE` | Memory Compact | ~200 |
| `_RAG_TOOL_APPENDIX` | RAG Chat (工具模式) | ~250 |

每个节点通过 `harness.build_xxx_messages()` 方法获取拼装好的消息列表，不自己写死 prompt。

### 5.3 分阶段模型路由

每个阶段独立模型入口 + fallback 链：

```
Router 模型:
  dashscope_router_model (qwen-turbo) → dashscope_chat_model

Planner / Replanner 模型:
  agent_planner_model → dashscope_router_model → dashscope_chat_model

Executor 模型:
  agent_executor_model → dashscope_chat_model

Report 模型:
  agent_report_model → dashscope_chat_model

RAG Chat 模型:
  dashscope_chat_model

RAG Rewrite 模型:
  dashscope_router_model

RAG Compact 模型:
  dashscope_chat_model
```

**设计意图：**
- Router 用最快的模型（选择题不需要强模型）
- Executor 建议用 flash（每步都要调，频率最高）
- Report 用最强模型（最终报告质量最重要）
- Replanner 用 flash 做决策，决策后再用 pro 写报告（质量/速度两头兼顾）

### 5.4 预算控制

**配置：**
```env
harness_max_total_tokens=50000    # Token 硬上限，0=不限
harness_max_total_ms=120000       # 耗时硬上限，0=不限
harness_budget_warn_ratio=0.8     # 预警比例
```

**机制：**
- 诊断过程中累计追踪 input/output/total tokens 和 wall-clock 时间
- 达到 80% 时 SSE 推送 `budget_warning` 事件
- 达到 100% 时 SSE 推送 `budget_exceeded` 事件，硬终止

### 5.5 降级 Fallback

```python
def rag_fallback(stage, exc):
    # 知识库不可用 → 返回降级上下文
    # "(知识库检索暂不可用，已降级为无知识库上下文回答...)"
    # 同时返回 event_data 给前端展示降级事件

def web_fallback(stage, exc):
    # 联网搜索不可用 → 返回降级上下文
    # "(联网补充暂不可用，已跳过联网上下文。)"
```

调用方不需要自己写 try/except，直接调 Harness 的 fallback 方法即可。

### 5.6 错误分类

`classify_error()` 将异常映射到 5 种 `ErrorKind`：

| ErrorKind | 触发条件 | 例子 |
|---|---|---|
| `transient` | timeout / connection reset / temporary | 网络抖动 |
| `llm_recoverable` | tool argument/schema/validation error | LLM 输出格式错，可重试 |
| `user_fixable` | api key / unauthorized / 401 / permission | 配置问题 |
| `tool_unavailable` | mcp / milvus / connection refused | 外部服务挂了 |
| `code_bug` | TypeError / AttributeError / ImportError / KeyError | 代码 bug |
| `unexpected` | 兜底 | 未知异常 |

用于日志分级、告警策略和降级决策。

### 5.7 其他控制

```python
# Reroute 配额
agent_max_reroutes: int = 1          # 最多切 1 次 Skill
agent_reroute_min_past_steps: int = 2  # 至少 2 步才允许切

# Replanner 快路径
agent_replanner_fast_path_threshold: int = 2  # 剩余 >=2 步+上步成功→跳过 LLM

# Executor 并行
executor_parallel_enabled: bool = True
executor_max_iters: int = 4          # 单步内 LLM↔Tool 往返上限
executor_max_parallel: int = 6       # 单批并发上限

# 并发控制
agent_max_concurrency: int = 2       # AIOps 诊断并发数
rag_max_concurrency: int = 5         # RAG Chat 并发数

# Replanner 上下文截断
agent_replanner_past_step_chars: int = 2000  # 每条 past_step result 截断长度
```

---

## 六、Skill 技能系统

### 6.1 文件结构

每个 Skill 是一个带 YAML frontmatter 的 Markdown 文件，放在 `app/skills/definitions/<name>/SKILL.md`：

```
app/skills/definitions/
├── host_resource_diagnosis/SKILL.md
├── network_diagnosis/SKILL.md
├── container_diagnosis/SKILL.md
└── generic_oncall/SKILL.md
```

### 6.2 Skill 数据模型

**文件：** `app/skills/models.py`

```python
class Skill(BaseModel):
    # ===== frontmatter 字段 =====
    name: str              # 唯一标识，snake_case，如 host_resource_diagnosis
    display_name: str      # 人类可读，如 "主机资源诊断 (CPU/内存/磁盘)"
    description: str       # 适用场景一句话，给 Router 判断用
    triggers: List[str]    # 触发关键词，20-30 个
    allowed_tools: List[str]  # 工具白名单（硬墙）
    risk_level: RiskLevel  # low / medium / high
    context: SkillContextMode  # "inline" 或 "fork"

    # ===== Markdown body =====
    playbook: str          # 完整 SOP，直接注入 Planner prompt
    source_path: Optional[str]  # 源文件路径
```

### 6.3 Skill 加载流程

**文件：** `app/skills/loader.py` + `app/skills/registry.py`

```
启动时
  → get_skill_registry() 单例
    → _scan_definitions() 扫描 definitions/*/SKILL.md
      → load_skill_from_file() 逐个解析
        → _split_frontmatter(): 正则匹配 ^---\n(fm)\n---\n(body)$
        → yaml.safe_load(fm) 解析 YAML
        → Skill(**fm, playbook=body) Pydantic 校验
    → SkillRegistry(skills) 构造
```

**容错：** 单个文件解析失败记录 ERROR 日志并跳过，不阻塞其他 Skill 加载。

### 6.4 当前 4 个 Skill 详解

#### host_resource_diagnosis（主机资源诊断）

```yaml
name: host_resource_diagnosis
display_name: 主机资源诊断 (CPU/内存/磁盘)
risk_level: low
context: inline
allowed_tools:
  - search_knowledge_base
  - get_current_time
  - get_local_system_overview
  - get_local_cpu_memory
  - get_local_disk_usage
  - list_top_processes
  - query_windows_event
  - web_search
```

**Playbook 结构：**
- Phase 1: 先拍快照（`get_local_system_overview` 一次判断方向）
- Phase 2-A: CPU 分支（`get_local_cpu_memory` → `list_top_processes(cpu)`）
- Phase 2-B: 内存分支（`get_local_cpu_memory` → `list_top_processes(memory)`）
- Phase 2-C: 磁盘分支（`get_local_disk_usage` → 判断空间/inode）
- Phase 3: 输出报告（现状快照 + 问题判断 + 根因 + 止损建议 + 优化方向）

**关键约束：** 数据来自 psutil 实时采集（真实），禁止编造；知识库 SOP 仅作思路参考；任何写操作只建议不执行。

#### network_diagnosis（网络连通性诊断）

```yaml
name: network_diagnosis
risk_level: low
context: inline
allowed_tools:
  - search_knowledge_base
  - get_current_time
  - ping_host
  - http_check
  - dns_lookup
  - check_port
  - web_search
```

**Playbook 结构：** 从下往上分层排查
- 第 1 层：DNS 解析（`dns_lookup`）
- 第 2 层：网络连通性（`ping_host`）
- 第 3 层：端口可达性（`check_port`）
- 第 4 层：应用层（`http_check`）
- Phase 3: 决策矩阵（DNS/Ping/Port/HTTP 四维组合推断根因）
- Phase 4: 处置建议

**安全约束：** 拒绝扫描内网（工具内置黑名单）、不批量扫 IP 段、单次 ping ≤10 次、http_check ≤3 个 URL。

#### container_diagnosis（Docker 容器诊断）

```yaml
name: container_diagnosis
risk_level: medium  # 因为 docker_restart 在白名单里
context: inline
allowed_tools:
  - search_knowledge_base
  - get_current_time
  - docker_ps
  - docker_stats
  - docker_logs
  - docker_inspect
  - docker_restart    # ← 唯一包含危险操作的 Skill
  - web_search
```

**Playbook 结构：**
- Phase 1: 摸底（`docker_ps`，容器存在吗？Up/Restarting/Exited？）
- Phase 2: 健康度（`docker_stats` + `docker_logs`，在跑但表现差？）
- Phase 3: 死亡分析（`docker_inspect`，退出码 0/137/139 含义）
- Phase 4: 处置建议

**安全约束：** `docker_restart` 默认被 `DOCKER_ALLOW_RESTART=false` 全局拦截，需显式开启；禁止 rm/rmi（工具未提供）。

#### generic_oncall（通用 OnCall 兜底）

```yaml
name: generic_oncall
risk_level: low
context: inline
allowed_tools:  # 全量只读工具（15 个）
  - search_knowledge_base
  - get_current_time
  - get_local_system_overview
  - get_local_cpu_memory
  - get_local_disk_usage
  - list_top_processes
  - web_search
  - query_windows_event
  - ping_host
  - http_check
  - dns_lookup
  - check_port
  - docker_ps
  - docker_stats
  - docker_logs
  - docker_inspect
```

**Playbook：RAIL 法则**
- R - Recent changes（近期变更）：确认发布/配置/容量变化
- A - Alerts（相关告警）：用可用工具采集真实状态
- I - Issues（业务影响）：根据证据判断影响范围
- L - Logs（日志深挖）：事件日志/Docker 日志中找线索，本地不够再 web_search（最多 2 次）

**核心约束：** 明确区分本机 vs 远程（"我电脑"不用远程数据）；信息不足时诚实说明；不确定时优先建议回滚而非追根因。

### 6.5 SkillRegistry 单例

```python
@lru_cache(maxsize=1)
def get_skill_registry() -> SkillRegistry:
    skills = _scan_definitions(Path("app/skills/definitions"))
    return SkillRegistry(skills)
```

**关键方法：**
- `get_or_generic(name)` — 取指定 Skill，不存在/空返回 `generic_oncall`
- `to_router_menu()` — 生成所有 Skill 的 Markdown 菜单卡片给 Router LLM

**系统约束：** `generic_oncall` 必须存在，否则启动就报 `RuntimeError`。

---

## 七、工具安全系统

### 7.1 ToolMeta 注册表

**文件：** `app/tools/meta.py`

每个工具都必须在 `TOOL_META` 字典里登记元数据，设计原则是 **fail-closed**（未登记的工具按保守默认处理）。

```python
class ToolMeta(BaseModel):
    read_only: bool = False           # 是否只读
    concurrency_safe: bool = False    # 多实例并发是否安全
    destructive: bool = False         # 是否破坏性操作
    side_effect: Literal["none", "external", "filesystem", "network"] = "none"
    risk_level: Literal["low", "medium", "high"] = "low"
    is_notification: bool = False     # 是否是外发通知类
    max_result_chars: int = 16000     # 结果截断上限
    search_hint: Optional[str] = None # 未来的 ToolSearch 关键字
    is_read_only_for_input: Optional[Callable] = None  # 参数级只读感知（占位）
```

**已注册工具：**

| 类别 | 工具数 | 示例 |
|---|---|---|
| 本地工具 | 2 | `search_knowledge_base`, `get_current_time` |
| 系统监控 | 4 | `get_local_system_overview` (low) |
| 网络诊断 | 4 | `ping_host`, `http_check`, `dns_lookup`, `check_port` (low) |
| Windows 日志 | 1 | `query_windows_event` (low) |
| 联网搜索 | 1 | `web_search` (medium, 不可并发) |
| Docker | 5 | 4 个只读 (low) + 1 个 `docker_restart` (high) |
| Lazy MCP | 2 | `mcp_search_tools` (low) + `mcp_execute_tool` (medium) |
| 子 Agent | 3 | `delegate_to_evidence_collector` / `kb_researcher` / `report_writer` |

### 7.2 三层过滤防线

**文件：** `app/runtime/tool_filter.py` + `app/runtime/permissions.py`

```
传入：全量工具列表 + Skill 名 + PermissionMode

Layer 0: Skill 白名单（硬墙）
  ├─ 工具在 Skill.allowed_tools 中？ → 继续
  ├─ 不在但 ToolMeta.read_only=True？ → 继续（2026-05 调整：只读工具跨 Skill 豁免）
  └─ 都不是 → deny（reason_type=skill_allowlist）

Layer 1: 权限模式
  ├─ BYPASS → 全放（仅 dev，生产不打开）
  ├─ READ_ONLY → 拒绝所有非只读工具
  ├─ ASK_DESTRUCTIVE → 写/通知工具走人工审批（MVP 转 deny）
  └─ NORMAL → 继续下一层

Layer 2: Guardrails 黑名单
  ├─ 高危工具 (risk=high / destructive) → deny
  └─ 通知工具 (is_notification) → deny（可配置开启）

输出：
  - visible_tools: 给 LLM bind_tools（allow + ask）
  - decisions: 给 tool_runner 运行时决策（ask 转友好拒绝消息）
```

**deny 工具直接不给 LLM 看到**——LLM 想都想不到去调。

### 7.3 权限模式

```python
class PermissionMode(str, Enum):
    READ_ONLY = "read_only"           # 只允许只读工具
    NORMAL = "normal"                 # Skill 白名单 + 高危黑名单（默认）
    ASK_DESTRUCTIVE = "ask_destructive"  # 写操作走审批（MVP 转 deny）
    BYPASS = "bypass"                 # 跳过非硬墙检查（仅 dev）
```

**控制粒度：** 通过 `settings.permission_mode`（全局默认）或 `state.permission_mode`（单次会话覆盖）。

### 7.4 并行编排引擎

**文件：** `app/runtime/tool_runner.py`

```
LLM 返回 N 个 tool_calls
    │
    ▼
partition_tool_calls() 按 concurrency_safe 切批
    │
    ├── Batch 1: [get_local_cpu_memory, get_local_disk_usage, list_top_processes]
    │       └── asyncio.gather() 并行执行
    │
    ├── Batch 2: [docker_restart]  ← unsafe 单开一批，串行
    │
    └── Batch 3: [docker_logs, docker_stats]  ← 写后面的读开新批，并行
```

**设计原则：** 读工具可并发，写工具穿行隔离，顺序受保护。

---

## 八、MCP 工具服务

### 8.1 架构

所有 MCP 服务基于 FastMCP + streamable-http，由 `run.ps1` 启动：

```powershell
Start-PythonServer "system_server"  "mcp_servers\system_server.py"   8005
Start-PythonServer "websearch_server" "mcp_servers\websearch_server.py" 8006
Start-PythonServer "winlog_server"  "mcp_servers\winlog_server.py"   8008
Start-PythonServer "network_server" "mcp_servers\network_server.py"  8009
Start-PythonServer "docker_server"  "mcp_servers\docker_server.py"   8011
```

### 8.2 system_server (:8005)

**数据源：** psutil 实时采集

**工具：**

| 工具 | 说明 |
|---|---|
| `get_local_system_overview` | CPU/内存/磁盘/系统信息整体快照 |
| `get_local_cpu_memory` | CPU 总使用率 + 每核心 + 内存详情 |
| `get_local_disk_usage` | 磁盘分区表格（设备/挂载点/已用/可用/使用率） |
| `list_top_processes(sort_by, limit)` | Top N 进程（按 CPU 或 内存排序，1-30） |

### 8.3 websearch_server (:8006)

**数据源：** 本地 open-webSearch daemon（Docker 容器或 npm serve），无 API Key 依赖

**工具：** `web_search(query)` — 返回搜索结果摘要

**回退：** Docker 不可用时 `run.ps1` 自动回退到 `npm run serve`

### 8.4 winlog_server (:8008)

**数据源：** Windows Event Log

**工具：** `query_windows_event` — 查询系统事件日志（蓝屏/崩溃等）

### 8.5 network_server (:8009)

**工具：**

| 工具 | 说明 |
|---|---|
| `ping_host(host)` | ICMP Ping 连通性检测 |
| `http_check(url)` | HTTP 状态码/响应时间/重定向链 |
| `dns_lookup(domain)` | DNS 解析 |
| `check_port(host, port)` | TCP 端口可达性 |

**安全：** 内置内网 IP 黑名单（10.*/192.168.*/127.*），拒绝扫描。

### 8.6 docker_server (:8011)

**工具：**

| 工具 | 安全性 |
|---|---|
| `docker_ps()` | 只读，low |
| `docker_stats(name)` | 只读，low |
| `docker_logs(name, tail, since_minutes)` | 只读，low（结果 20000 字符上限） |
| `docker_inspect(name)` | 只读，low |
| `docker_restart(name)` | 写操作，high，默认禁用 |

### 8.7 工具加载与合并

**文件：** `app/tools/mcp_loader.py`

```
get_all_tools():
  local = [search_knowledge_base, get_current_time, 4 个 psutil 工具]
  mcp = mcp_client_manager.tools  (5 个 MCP 服务端的工具)
  subagents = [delegate_to_*]

  同名去重: 本地 > MCP > Subagent
  完整性检查: warn_unregistered_tools()
```

**本地工具优先级最高** ——即使 MCP system_server 挂了，psutil 本地实现也能干活。

---

## 九、RAG 检索管道

### 9.1 管道流程

```
用户问题
    │
    ▼
┌──────────────┐    ┌──────────────┐
│ Step 1: 向量  │    │ Step 2: BM25 │
│ Milvus       │    │ 进程内存索引  │
│ text-embedding│    │ rank_bm25    │
│ -v4, COSINE  │    │              │
│ top-20       │    │ top-20       │
└──────┬───────┘    └──────┬───────┘
       │                   │
       └────────┬──────────┘
                ▼
         Step 3: RRF 融合
         BM25 权重 0.4
         Vector 权重 0.6
         取前 20
                │
                ▼
         Step 4: Reranker
         gte-rerank-v2
         Cross-Encoder
         精排 top-3
                │
                ▼
         送入 LLM 上下文
```

### 9.2 配置项

```env
# 检索
rag_top_k=3                # 最终送给 LLM 的文档数
rag_retrieve_k=20          # 送进 Reranker 前的候选数

# Hybrid Search
rag_hybrid_enabled=true    # 是否启用 BM25 + Vector 融合
rag_hybrid_bm25_weight=0.4 # BM25 权重

# Reranker
rag_rerank_enabled=true    # 是否启用精排
rag_rerank_model=gte-rerank-v2
rag_rerank_timeout_sec=8.0
```

### 9.3 降级策略

```
Milvus 不可用 → 返回空 → 知识库上下文为 "(知识库未命中相关内容)"
BM25 索引未构建 → 跳过 Hybrid → 直接返回向量结果
Reranker 超时 → 跳过 Rerank → 返回 RRF/向量 top-3
```

任一环节故障不中断服务，自动降级到上一级结果。

### 9.4 文档处理

**切分策略：**

1. H1/H2/H3 语义切分（保留文档结构，按标题分章）
2. 大块字符数细切（800 字符/块，100 字符重叠）
3. DashScope text-embedding-v4 向量化（1024 维）
4. Milvus 存储（collection: `multi_agent_kb`，索引: HNSW + COSINE）

**BM25 索引：** 进程内存构建，上传文档后自动增量刷新（`rag_bm25_refresh_on_upload=true`），大规模时可改定时刷新。

---

## 十、LLM 路由

### 10.1 路由逻辑

**文件：** `app/core/llm.py` — `get_chat_llm()`

```
get_chat_llm(model="xxx", temperature=0, streaming=True)
    │
    ├─ local_llm_force=true → Ollama (强制本地)
    │
    ├─ 模型名以 "deepseek" 开头 → DeepSeek API
    │   ├─ 默认关 thinking mode（Agent loop 不维护 reasoning_content）
    │   └─ streaming 时开 stream_usage=True
    │
    ├─ local_llm_enabled=true → 探测 DashScope 是否可达
    │   ├─ API Key 为空/"sk-your" → Ollama
    │   ├─ TCP 探测不可达 → Ollama
    │   └─ 可达 → DashScope
    │
    └─ 默认 → DashScope OpenAI 兼容 API
        ├─ Qwen3/QwQ 非流式关 thinking
        └─ streaming 时开 stream_usage=True
```

### 10.2 Token 统计

流式调用时通过 `stream_usage=True`（映射为 OpenAI `stream_options={"include_usage": true}`），在最后一个 chunk 的 `usage_metadata` 中拿到真实的 input/output/total tokens，前端实时展示。

**DeepSeek 特殊处理：** 额外采集 `prompt_cache_hit_tokens` / `prompt_cache_miss_tokens` 缓存命中指标。

---

## 十一、RAG Chat 对话链路

### 11.1 与 AIOps 的区别

| | AIOps 链路 | RAG Chat 链路 |
|---|---|---|
| 编排模式 | Plan-Execute-Replan 多智能体 | 单 Agent ReAct 循环 |
| 入口 | Router → 选 Skill → 诊断 | 直接检索 + 工具 + 回答 |
| 工具 | Skill 白名单过滤 | 全量只读工具 |
| 会话记忆 | 无（一次诊断即结束） | Redis 持久化，多轮对话 |
| 模型 | 分阶段（Router flash + Report pro） | 单模型（dashscope_chat_model） |

### 11.2 多轮对话功能

**Query Rewrite（指代消解）：**
```
用户第1轮：Redis 内存使用率过高怎么办？
用户第2轮：刚刚说的那个阈值是多少？
              ↓
Query Rewrite: Redis 内存使用率过高的告警阈值是多少？
```

**Memory Compact（会话摘要压缩）：**
- 消息数 > `rag_chat_max_messages`（默认 12）时触发
- 把较早的消息压缩成摘要（`rag_chat_summary_max_chars`=1200 字符）
- 保留最近 `rag_chat_compact_keep_messages`（默认 6）条原文消息
- 摘要 + 最近消息 + 知识库上下文 + 新问题 → LLM

**Redis 会话记忆：**
- 可选功能（`rag_chat_memory_enabled=false` 默认关闭）
- 开启后按 `session_id` 持久化对话历史
- TTL: `rag_chat_memory_ttl_sec`（默认 7 天）

### 11.3 工具模式

RAG Chat 对话中可按需调用只读工具实时查询系统状态：

```
用户：现在的 CPU 还高吗？
Agent：调 get_local_cpu_memory() → "当前 CPU 25%，已恢复正常"
```

**触发条件：** 用户问"现在/还在/好了没/是否解决"等实时状态词 → 先调工具确认。
**限制：** 最多 `rag_chat_max_tool_rounds`（默认 3）轮工具调用。

---

## 十二、Alertmanager Webhook 流程

```
Alertmanager → POST /api/v1/webhook/alertmanager
    │
    ▼
解析告警 JSON
    │
    ▼
入队 (asyncio.Queue)
    │  concurrency gate: agent_max_concurrency=2
    ▼
后台异步诊断 (stream_diagnose with session_id=alert_id)
    │
    ▼
结果存储 (chat_memory.append_diagnosis_report)
    │
    ▼
可查询历史 (GET /api/v1/chat/session/{alert_id})
```

**测试模拟：**
```powershell
python scripts\mock_alert.py --scenario redis     # 发送 Redis 告警
python scripts\mock_alert.py --scenario cpu        # 发送 CPU 告警
python scripts\mock_alert.py --list-history        # 查看历史
```

---

## 十三、前端监控面板

### 13.1 技术选型

纯静态页面，无框架依赖：
- HTML5 结构
- TailwindCSS CDN 样式
- Vanilla JavaScript 交互
- EventSource API 消费 SSE 流

### 13.2 SSE 事件消费

```javascript
const es = new EventSource("/api/v1/aiops/diagnose", {method: "POST", body: ...});
es.addEventListener("message", (e) => {
    const event = JSON.parse(e.data);
    switch (event.type) {
        case "skill_selected": // 显示选中的 Skill
        case "plan":           // 显示诊断步骤列表
        case "step_token":     // 实时追加 LLM 输出 token
        case "tool_call":      // 显示工具调用卡片（工具名/耗时/状态）
        case "usage":          // 更新 token 计数器
        case "report":         // 渲染 Markdown 最终报告
        case "complete":       // 显示汇总统计
    }
});
```

### 13.3 知识库管理

前端提供文档上传界面，需要输入 `KB_ADMIN_TOKEN`（与 `.env` 中的一致），通过后调 `/api/v1/documents/upload`。

---

## 十四、启动流程

### 14.1 启动顺序

```
1. Docker Compose: Milvus (etcd + minio + standalone + attu) + Redis + open-websearch
2. MCP 服务器 (5 个 FastMCP 进程，端口 8005/8006/8008/8009/8011)
3. FastAPI 应用 (uvicorn app.main:app --port 9900)
4. 知识库导入 (python scripts\ingest_kb_corpus.py --reset)
```

### 14.2 run.ps1 自动检测

```powershell
# 自动检测 conda 环境
$Python = if ($env:CONDA_PREFIX) { "$env:CONDA_PREFIX\python.exe" }
          elseif (.venv exists)  { ".venv\Scripts\python.exe" }
          else { "python" }

# 自动启动 Docker 服务
docker compose up -d standalone    # Milvus (如果没有在跑)
docker compose up -d redis         # Redis (如果没有在跑)

# 自动启动 MCP 服务器
Start-PythonServer "system_server" ...
Start-PythonServer "websearch_server" ...

# 启动 FastAPI
uvicorn app.main:app --host 0.0.0.0 --port $AppPort --reload
```

---

## 十五、文件结构总览

```
mutil-rag-agent-main/
├── app/
│   ├── main.py                   # FastAPI 入口，lifespan 管理
│   ├── config.py                 # 60+ 配置项（Pydantic Settings）
│   ├── exceptions.py             # 业务异常类
│   ├── logging_config.py         # Loguru 日志配置
│   │
│   ├── agents/                   # LangGraph Agent 节点
│   │   ├── graph.py              # 图编排（5节点 + 条件边）
│   │   ├── skill_router.py       # SkillRouter 节点
│   │   ├── planner.py            # Planner 节点
│   │   ├── executor.py           # Executor 节点
│   │   ├── replanner.py          # Replanner 节点
│   │   ├── fork_runner.py        # Fork 子图执行器
│   │   ├── state.py              # PlanExecuteState + 结构化 Schema
│   │   ├── stream_sink.py        # SSE 事件发射器（contextvars）
│   │   └── subagents/runner.py  # 子 Agent 委派工具
│   │
│   ├── api/                      # HTTP 接口
│   │   ├── middleware.py         # CORS/限流中间件
│   │   └── v1/
│   │       ├── aiops.py          # POST /aiops/diagnose
│   │       ├── chat.py           # POST /chat/stream
│   │       ├── documents.py      # 知识库 CRUD
│   │       ├── health.py         # 健康检查
│   │       ├── skills.py         # GET /skills
│   │       └── webhook.py        # Alertmanager Webhook
│   │
│   ├── core/                     # 基础设施层
│   │   ├── llm.py                # LLM 工厂（DashScope/DeepSeek/Ollama 路由）
│   │   ├── llm_health.py         # LLM 可用性 TCP 探测
│   │   ├── embedding.py          # DashScope 向量化
│   │   ├── vector_store.py       # Milvus VectorStore + advanced_search
│   │   ├── hybrid_retriever.py   # BM25 + Vector RRF 融合
│   │   ├── reranker.py           # gte-rerank-v2 精排
│   │   ├── web_search.py         # 联网搜索（open-webSearch/mock）
│   │   ├── mcp_client.py         # MCP 客户端管理器
│   │   ├── milvus.py             # Milvus 连接管理
│   │   └── structured.py         # ainvoke_structured 封装
│   │
│   ├── runtime/                  # V2 AgentHarness 控制面
│   │   ├── agent_harness.py      # 集中管理 Prompt/模型/预算/降级
│   │   ├── permissions.py        # 4 级权限模式决策
│   │   ├── tool_filter.py        # 三层工具过滤
│   │   ├── tool_runner.py        # 并行/串行工具执行器
│   │   └── transitions.py        # 状态转换记录
│   │
│   ├── skills/                   # 技能系统
│   │   ├── models.py             # Skill Pydantic 模型
│   │   ├── registry.py           # SkillRegistry 单例
│   │   ├── loader.py             # SKILL.md 解析器
│   │   └── definitions/          # 4 个 SKILL.md 文件
│   │
│   ├── tools/                    # 工具系统
│   │   ├── meta.py               # ToolMeta 注册中心（20+ 工具元数据）
│   │   ├── mcp_loader.py         # MCP + 本地工具合并
│   │   ├── lazy_mcp_tools.py     # 两阶段 MCP 发现
│   │   ├── knowledge_tool.py     # search_knowledge_base
│   │   ├── time_tool.py          # get_current_time
│   │   └── system_tool.py        # 本地系统工具（psutil）
│   │
│   ├── services/                 # 业务服务层
│   │   ├── aiops_service.py      # SSE 流式诊断编排
│   │   ├── rag_service.py        # RAG Chat 服务
│   │   ├── chat_memory.py        # Redis 会话记忆
│   │   ├── document_service.py   # 文档上传/索引/删除
│   │   └── rag/
│   │       ├── retrieval.py      # 检索管道（Hybrid → Rerank → TopK）
│   │       ├── memory.py         # 会话摘要压缩
│   │       ├── utils.py          # 上下文格式化
│   │       └── web_context.py    # 联网上下文补充
│   │
│   ├── schemas/                  # API 请求/响应模型
│   │   ├── aiops.py              # DiagnosisRequest
│   │   ├── chat.py               # ChatRequest
│   │   ├── document.py           # UploadResponse
│   │   └── common.py             # ApiResponse 通用包装
│   │
│   └── utils/                    # 工具函数
│       └── splitter.py           # 文档切分器
│
├── mcp_servers/                  # 5 个独立 MCP 工具服务
│   ├── system_server.py          # :8005 — psutil 系统监控
│   ├── websearch_server.py       # :8006 — 联网搜索
│   ├── winlog_server.py          # :8008 — Windows 事件日志
│   ├── network_server.py         # :8009 — 网络诊断
│   └── docker_server.py          # :8011 — Docker 管理
│
├── frontend/                     # 静态前端
├── scripts/                      # 脚本
│   ├── ingest_kb_corpus.py       # 知识库导入
│   ├── mock_alert.py             # 告警模拟
│   └── convert_prometheus_alerts.py
├── data/kb_corpus/               # RAG 语料
├── docs/sop/                     # 内置 SOP 文档
├── docker-compose.yml            # Milvus/Redis/open-websearch
├── run.ps1                       # Windows 一键启动
├── requirements.txt
├── .env.example
└── CLAUDE.md
```
