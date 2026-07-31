# CLAUDE.md — Enterprise Agent Assistant

> 本文件是 Claude Code 在本仓库工作时的项目级规范。先读这里,再动手。

## 项目概述

企业级 Agent 平台:知识库构建 · RAG 智能问答 · 智能体编排 · Trace 与评估。
详见 `Enterprise-Agent-Assistant-Design.md` 与 `README.md`。

## 技术栈

- 后端:Python 3.11 · FastAPI · SQLAlchemy 2.0(async) · Alembic · Pydantic v2 · Redis
- AI:通义千问 Qwen(dashscope SDK) · text-embedding-v3 · LangGraph · LangChain(轻量) · MCP
- 检索:Milvus 2.4 · BGE-Reranker-v2-m3 · BM25
- 可观测/评估:Langfuse(自托管) · 自研 RAGAS-style 评估
- 数据:MySQL 8 · Redis · Milvus
- 前端(Phase 7 后置):Vue3 · Element Plus
- 工程:Docker compose · pytest · Ruff · mypy

## 常用命令(Phase 1 起补全)

```bash
# 安装(待 pyproject.toml)
uv sync
# 跑服务
uv run uvicorn app.main:app --reload
# 测试
uv run pytest
uv run pytest tests/rag -k retrieval
# lint / 类型
uv run ruff check . && uv run mypy app
# 迁移
uv run alembic upgrade head
# 一键起依赖
docker compose -f docker/docker-compose.yml up -d
```

## 分阶段开发纪律(重要)

- **不跳阶段**:严格按设计文档 §8 的 Phase 0→7 顺序推进。当前 Phase:0。
- **先设计再编码**:每个模块先 `/design-module` 产出设计,评审后再实现。
- **Phase 末三件事**:跑测试全绿 → 更新 `Enterprise-Agent-Assistant-Design.md` 状态 → `git tag phase-N`。
- **不大批量生成**:一次只做一个模块或一个端点,逐步提交。

## 架构与编码规范

### 分层
- `app/api`:只做路由 + DTO,不含业务逻辑。
- `app/core`:配置中心(`Settings` 读 `.env`)、依赖注入、异常、日志。
- `app/db`:模型 + async session + Alembic。
- `app/agents`:Agent 配置 schema + LangGraph 图定义。
- `app/rag`:解析/切片/Embedding/检索/rerank/生成。
- `app/mcp`:MCP Client + 独立 MCP Server。
- `app/trace`:Langfuse 集成。
- `app/eval`:评测集 + 指标 + 报告。

### LangGraph
- 状态用 `TypedDict`,显式声明每个字段。
- 节点尽量纯函数:输入 state → 输出 state 增量,副作用(DB/外部调用)隔离到边界节点。
- 条件边用 `add_conditional_edges`,路由依据来自 intent 节点输出。
- 会话记忆用 Redis checkpointer,`thread_id` 关联会话。

### RAG
- 切片必须可追溯:每个 chunk 带 `doc_id/source/page/heading_path` 元数据。
- 检索返回带分数;生成必须带引用编号;低于阈值走拒答,不硬编。
- Embedding 走 dashscope `text-embedding-v3`,批量 + 限速。

### MCP
- MCP Server 独立进程/服务,不与 API 同进程。
- 工具 schema 用 Pydantic 定义,自动生成 MCP tool spec。
- 双协议:stdio(本地)、SSE(远程)。
- Agent 按配置绑定工具子集,不全局暴露。

### 配置与密钥
- 所有密钥进 `.env`,不进库(`.gitignore` 已忽略 `.env`)。
- 用 `app/core/config.py` 的 `Settings` 统一读取,不散落 `os.getenv`。

## 测试规范

- `tests/`:unit + integration。API 集成用 `httpx.AsyncClient`。
- 关键路径(检索/生成/工具路由)必测。
- RAG/Agent 评测用 `evalsets/` fixture,不依赖外部真实 LLM 时用 mock。
- 测试不写真实 dashscope key,用 `DASHSCOPE_API_KEY=test` + mock。

## Git 规范

- 分支:`main` 稳定,功能分支 `feat/phaseN-xxx`。
- Commit 约定式:`feat(rag): hybrid retrieval` / `fix(api): ...` / `docs: ...`。
- 每个 Phase 末打 tag:`phase-1` ... `phase-6`。

## 环境变量(见 `.env.example`)

- `DASHSCOPE_API_KEY` —— 通义千问 + embedding
- `MYSQL_*` / `REDIS_*` / `MILVUS_*`
- `LANGFUSE_PUBLIC_KEY` / `LANGFUSE_SECRET_KEY` / `LANGFUSE_HOST`

## 禁止

- 不要跳过测试直接进下一 Phase。
- 不要把密钥写进代码或提交 `.env`。
- 不要用裸 LangChain agent 黑盒替代 LangGraph 图(本项目卖点之一是显式编排)。
- 不要一次性生成全部代码。
