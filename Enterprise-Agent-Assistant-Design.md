# Enterprise Agent Assistant 项目设计文档

> 面向企业内部场景的智能体应用系统:知识库构建 · RAG 智能问答 · 智能体编排 · 运行轨迹与评估。
> 作者:曾宏蔚 · 校招项目 · 目标完成时间 2026-08 底

---

## 1. 项目定位与亮点

**一句话定位**:一个让企业能「上传文档建知识库 → 配置智能体 → 多轮 RAG 问答 → 全链路可观测可评估」的端到端 Agent 平台。

**六个技术亮点(对应简历 bullet)**:

1. **LangGraph 工作流编排** —— 用 `StateGraph` 把「意图识别→检索→工具调用→生成」串成可条件路由、可持久化、可观测的有向图,而非裸 LangChain chain。
2. **混合检索 + Rerank 的 RAG** —— 向量(Milvus)+ 关键词(BM25)召回,BGE-Reranker 重排,带引用与拒答兜底,降低幻觉。
3. **MCP 工具中心** —— 独立部署的 Model Context Protocol Server,以统一协议向 Agent 暴露文档搜索 / DB 查询 / 企业 API,工具可插拔。
4. **全链路 Agent Trace** —— Langfuse 记录 input / node / tool / output / 耗时 / Token,每次问答可回放,定位 bad case。
5. **离线 Evaluator** —— 评测集驱动,量化检索召回率、答案相关性、幻觉率、工具选择准确率,迭代有据可依。
6. **生产级工程结构** —— FastAPI + 分层架构 + 配置中心 + 迁移 + Docker compose 编排,API-first,Swagger 自文档。

---

## 2. 技术栈与选型理由

> 面试常问「为什么选它」。每项都给得出理由。

### 后端
| 技术 | 选型理由 |
|------|---------|
| **Python 3.11+** | AI 生态一等公民,LangGraph/LangChain/dashscope 原生支持 |
| **FastAPI** | 异步、Pydantic 校验、自动 OpenAPI 文档,API-first 项目首选 |
| **SQLAlchemy 2.0 + Alembic** | 异步 ORM + 迁移,类型注解友好 |
| **Pydantic v2** | 配置与 DTO 校验,Rust 内核性能好 |
| **Redis** | 会话记忆 / 任务队列 / 限流 |

### AI / Agent
| 技术 | 选型理由 |
|------|---------|
| **通义千问 Qwen(Plus/Max)** | 国内直连、合规、OpenAI 兼容、性价比高,dashscope SDK |
| **dashscope text-embedding-v3** | 同厂商、中文效果好、1024 维、国内直连 |
| **LangGraph** | 显式状态图、条件边、checkpointer,比 chain 更适合多步 Agent |
| **LangChain(轻量)** | 复用其 Document/Loader/TextSplitter 抽象,不依赖其 agent 黑盒 |
| **MCP(Model Context Protocol)** | Anthropic 开放协议,工具调用标准化、可跨客户端复用 |

### 数据 / 检索
| 技术 | 选型理由 |
|------|---------|
| **MySQL 8** | 存 Agent 配置、知识库元数据、评测记录等结构化数据 |
| **Milvus 2.4** | 国产开源向量库,IVF/HNSW 索引、标量过滤、集群可扩 |
| **BGE-Reranker-v2-m3** | 中英双语 cross-encoder rerank,显著提升 RAG 精度 |

### 可观测 / 评估
| 技术 | 选型理由 |
|------|---------|
| **Langfuse** | 开源 LLM 可观测,trace/span/评分一体,自托管合规 |
| **RAGAS-style 自研评估** | 检索召回率/答案相关性/幻觉率/工具准确率,离线报告 |

### 前端(Phase 7 后置)
| 技术 | 选型理由 |
|------|---------|
| **Vue3 + Element Plus** | 组件齐全、企业后台风格、上手快 |

### 工程化
| 技术 | 选型理由 |
|------|---------|
| **Docker / docker-compose** | 一键编排 FastAPI/MySQL/Redis/Milvus/Langfuse |
| **pytest + httpx** | 异步测试 + API 集成测试 |
| **Ruff + mypy** | lint + 静态类型 |

---

## 3. 系统架构

```mermaid
flowchart TB
    subgraph Client["客户端"]
        UI["Vue3 + Element Plus<br/>(Phase 7 后置)"]
        SWAG["Swagger / OpenAPI"]
    end

    subgraph API["API 层 FastAPI"]
        GW["API Router<br/>(agents/kb/chat/eval)"]
    end

    subgraph Runtime["Agent Runtime"]
        LG["LangGraph StateGraph<br/>意图→检索→工具→生成"]
        MEM["会话记忆<br/>Redis checkpointer"]
    end

    subgraph Tools["能力层"]
        RAG["RAG 引擎<br/>hybrid 检索 + rerank + 引用"]
        MCP["MCP Client"]
        KB["知识库管线<br/>解析→切片→Embedding→入库"]
    end

    subgraph MCPServer["MCP Server(独立部署)"]
        T1["文档搜索"]
        T2["DB 查询"]
        T3["企业 API"]
    end

    subgraph Data["数据层"]
        MY["MySQL<br/>配置/元数据/评测"]
        MI["Milvus<br/>向量"]
        RD["Redis<br/>记忆/队列"]
    end

    subgraph Obs["可观测旁路"]
        LF["Langfuse Trace"]
        EV["Evaluator 离线"]
    end

    UI --> GW
    SWAG --> GW
    GW --> LG
    LG <--> MEM
    LG --> RAG
    LG --> MCP
    GW --> KB
    MCP -- stdio/SSE --> MCPServer
    RAG --> MI
    KB --> MI
    LG --> MY
    KB --> MY
    MEM --> RD
    LG -.trace.-> LF
    RAG -.trace.-> LF
    MCPServer -.trace.-> LF
    EV --> MY
    EV -.读 trace.-> LF
```

**分层职责**:API 层只做路由与 DTO;Runtime 编排 Agent;能力层封装 RAG/MCP/知识库;数据层独立;Trace/Eval 是旁路,不污染主链路。

---

## 4. 项目结构

```
enterprise-agent-assistant/
├── app/
│   ├── api/                  # FastAPI 路由(agents/kb/chat/eval)
│   ├── core/                 # 配置中心、依赖注入、异常、日志
│   ├── db/                   # SQLAlchemy 模型、session、Alembic 迁移
│   ├── agents/               # Agent 配置 schema + LangGraph 图定义
│   ├── rag/                  # 文档解析/切片/Embedding/检索/rerank/生成
│   ├── mcp/                  # MCP Client + 独立 MCP Server
│   ├── trace/                # Langfuse 集成、trace schema
│   ├── eval/                 # 评测集、指标、报告
│   └── main.py               # FastAPI 入口
├── tests/                    # pytest(unit + integration + eval fixtures)
├── evalsets/                 # 离线评测集(yaml/jsonl)
├── docker/                   # Dockerfile 与 compose
├── docs/                     # 设计文档、API、架构图
├── .env.example
├── pyproject.toml
├── CLAUDE.md / AGENTS.md / README.md
└── .claude/                  # Claude Code 配置与斜杠命令
```

---

## 5. 核心模块详细设计

### 5.1 Agent 管理
配置 schema(Pydantic):
```python
class AgentConfig(BaseModel):
    id: str
    name: str
    system_prompt: str
    knowledge_base_ids: list[str] = []
    tool_ids: list[str] = []            # 绑定的 MCP 工具
    llm: LLMParams                       # model/temperature/max_tokens
    retrieval: RetrievalParams | None    # top_k/rerank_threshold
    guardrails: GuardrailParams          # 拒答阈值/敏感词
```
支持 CRUD + 启用/停用 + 版本快照(便于回滚与评测对比)。

### 5.2 知识库管线
```
上传 → 解析 → 切片 → Embedding → 入库(Milvus)
```
- **解析**:unstructured 支持 PDF/Word/Markdown/HTML,保留标题层级与表格。
- **切片**:递归字符切片(默认)→ 语义切片(可选),chunk 携带 `doc_id/源/页码/标题路径` 元数据,可追溯。
- **Embedding**:dashscope `text-embedding-v3`(1024 维),批量 + 限速。
- **入库**:Milvus collection 按 KB 隔离,IVF_FLAT 索引,标量字段过滤(doc_id/source)。

### 5.3 RAG 智能问答
- **混合检索**:向量(Milvus topK=20)+ 关键词(BM25 topK=20)→ RRF 融合。
- **Rerank**:BGE-Reranker-v2-m3 cross-encoder 重排,取 top5。
- **生成**:System Prompt + 检索片段(带编号)→ LLM,要求引用 `[1][2]`。
- **拒答兜底**:最高相关度低于阈值时回「知识库未覆盖」,不硬编。
- **引用回传**:答案 + 命中片段元数据(源/页码/分数)给前端高亮。

### 5.4 LangGraph Workflow
```python
StateGraph(AgentState):
    intent   → classify(闲聊/检索/工具/混合)
    retrieve → hybrid + rerank        (条件边:需检索时)
    toolcall → MCP 工具调用            (条件边:需工具时)
    generate → LLM 带引用生成
    (checkpointer: Redis,按 thread_id 持久化多轮)
```
- 状态用 `TypedDict`,节点尽量纯函数,副作用(DB/外部调用)隔离到边界。
- 条件边路由由 intent 节点输出决定,支持「仅检索」「仅工具」「检索+工具」「闲聊直答」四条路径。

### 5.5 MCP 工具中心
独立进程,双协议(stdio 本地、SSE 远程)。工具:
- `search_documents(kb_id, query, top_k)` —— 走 RAG 检索。
- `query_database(sql, params)` —— 受限只读 SQL,白名单表。
- `call_enterprise_api(name, payload)` —— 预注册企业内部 API 代理。
工具 schema 用 Pydantic 定义,自动生成 MCP tool spec。Agent 按配置绑定工具子集。

### 5.6 Agent Trace
Langfuse SDK 装饰每个节点:
- `trace`:一次问答(session_id/agent_id/input/output/总耗时/总 token)。
- `span`:图节点(intent/retrieve/toolcall/generate),含输入输出与耗时。
- `generation`:LLM 调用(model/prompt/usage/cost)。
- `tool_call`:MCP 工具调用(工具名/参数/结果/耗时)。
trace schema 落 MySQL 副本,便于离线查询与评测关联。

### 5.7 Evaluator
离线评测集(`evalsets/*.jsonl`):每条含 `query / 期望命中文档 / 参考答案 / 期望工具`。
指标:
- **检索**:Recall@k、MRR、NDCG(对命中文档集)。
- **生成**:答案相关性(LLM-as-judge)、忠实度(对检索片段)、幻觉率。
- **工具**:工具选择准确率、参数匹配率。
跑一次生成报告(Markdown + JSON),存 `eval_runs` 表,支持 A/B 对比不同 Agent 版本。

---

## 6. 数据模型(关键表)

```mermaid
erDiagram
    agents ||--o{ agent_versions : has
    knowledge_bases ||--o{ documents : contains
    documents ||--o{ chunks : splits
    agents }o--o{ knowledge_bases : binds
    agents }o--o{ tools : binds
    eval_runs ||--o{ eval_results : has

    agents {
        string id PK
        string name
        text system_prompt
        json knowledge_base_ids
        json tool_ids
        json llm_params
        bool enabled
        datetime created_at
    }
    knowledge_bases {
        string id PK
        string name
        string embedding_model
        int dim
        string milvus_collection
        datetime created_at
    }
    documents {
        string id PK
        string kb_id FK
        string source_path
        string source_type
        int chunk_count
        datetime created_at
    }
    chunks {
        string id PK
        string doc_id FK
        int index
        text content
        json metadata
    }
    eval_runs {
        string id PK
        string agent_version_id
        string evalset
        json metrics
        datetime created_at
    }
```

---

## 7. API 设计(核心端点)

| 分组 | 方法 | 路径 | 说明 |
|------|------|------|------|
| agents | GET/POST | `/api/agents` | 列表/创建 |
| agents | GET/PUT/DELETE | `/api/agents/{id}` | 详情/更新/删除 |
| kb | POST | `/api/kbs` | 创建知识库 |
| kb | POST | `/api/kbs/{id}/documents` | 上传文档(异步管线) |
| kb | GET | `/api/kbs/{id}/documents` | 文档列表与状态 |
| chat | POST | `/api/chat/{agent_id}` | 多轮问答(SSE 流式) |
| chat | GET | `/api/chat/{agent_id}/history` | 会话历史 |
| eval | POST | `/api/eval/runs` | 触发评测 |
| eval | GET | `/api/eval/runs/{id}` | 评测报告 |

> 全部 `/api` 前缀,版本化 `/api/v1`(Phase 1 起加)。DTO 用 Pydantic,响应统一信封 `{code,data,msg}`。

---

## 8. 开发阶段与里程碑

> 绑定 8 月底校招时间线。每 Phase 末:跑测试 + 更新文档 + git tag。

| Phase | 周次 | 内容 | 里程碑 |
|-------|------|------|--------|
| **0** | W0 | 文档 + 工程规范 + git | 本回合 |
| **1** | W1 | FastAPI 骨架 + 配置中心 + DB 模型 + Agent CRUD + pytest | API 可跑、Swagger 可看 |
| **2** | W1-2 | 知识库:上传/解析/切片/Embedding/Milvus 入库 + 检索 | 文档可入库、可向量检索 |
| **3** | W2 | RAG 问答:hybrid + rerank + 引用 + LangGraph 基础图 | 单轮 RAG 问答可用 |
| **4** | W2-3 | LangGraph 完整 workflow + MCP Server | 多步 Agent + 工具调用 |
| **5** | W3 | Trace(Langfuse)+ Evaluator | 全链路可观测 + 评测报告 |
| **6** | W3-4 | Docker compose + 联调 + 文档打磨 + 简历定稿 | 可一键部署、简历定稿 |
| **7** | 后置 | Vue3 + Element Plus 前端 | 时间允许 |

---

## 9. 部署

`docker/docker-compose.yml` 编排:
- `api`:FastAPI(uvicorn,gunicorn 多 worker)
- `mysql` / `redis` / `milvus`(含 etcd/minio 依赖)
- `langfuse`(自托管)
- `mcp-server`:独立服务
- `worker`(可选):异步文档管线(后期可换 Celery)

环境变量见 `.env.example`。生产用 `.env` 注入,不进库。

---

## 10. 简历亮点提炼

**可直接粘贴简历的 bullet**:

- 设计并实现企业级 Agent 平台,基于 **LangGraph StateGraph** 编排「意图识别→混合检索→MCP 工具调用→带引用生成」的多步工作流,支持条件路由与会话记忆。
- 构建 **混合检索 + Rerank** 的 RAG 管线(Milvus 向量 + BM25 + BGE-Reranker),带引用回传与拒答兜底,降低幻觉风险。
- 以 **MCP(Model Context Protocol)** 标准化工具调用,独立部署 MCP Server 暴露文档搜索/DB 查询/企业 API,工具可插拔复用。
- 集成 **Langfuse** 实现全链路 Trace(节点/工具/LLM 耗时与 Token),并自研离线 Evaluator 量化检索召回率、答案忠实度与工具选择准确率,驱动迭代。
- 采用 **FastAPI + 分层架构 + Docker compose** 生产级工程结构,API-first,编排 MySQL/Redis/Milvus/Langfuse 一键部署。

**可讲深的点(面试展开)**:
- 为什么用 LangGraph 而非裸 chain(显式状态、条件边、可观测、可持久化)。
- hybrid 检索的 RRF 融合原理、rerank 为何用 cross-encoder。
- MCP 与传统 function calling 的区别(协议化、跨客户端、解耦)。
- 幻觉如何度量、拒答阈值如何定。
- Agent 版本快照 + 评测 A/B 对比如何支撑迭代决策。

---

## 附:Claude Code 开发规范摘要

1. 按阶段开发,不一次生成全部代码;每模块先 `/design-module` 再编码。
2. 每个 Phase 末跑测试 + 更新本文档 + git tag。
3. 生产级工程结构,Agent 逻辑用 LangGraph,MCP Server 独立部署。
4. 详见 `CLAUDE.md` / `AGENTS.md`。
