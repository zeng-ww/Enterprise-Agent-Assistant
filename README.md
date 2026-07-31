# Enterprise Agent Assistant

> 企业级智能体应用平台:知识库构建 · RAG 智能问答 · 智能体编排 · 全链路 Trace 与评估。

[![python](https://img.shields.io/badge/python-3.11+-blue)]()
[![fastapi](https://img.shields.io/badge/FastAPI-0.11+-green)]()
[![langgraph](https://img.shields.io/badge/LangGraph-workflow-orange)]()

## ✨ 核心能力

- **智能体创建与管理** —— 配置 System Prompt、绑定知识库与 MCP 工具、版本快照。
- **企业知识库构建** —— 文档上传 → 解析 → 切片 → Embedding → Milvus 入库。
- **RAG 智能问答** —— 向量 + BM25 混合检索,BGE-Reranker 重排,带引用与拒答兜底。
- **LangGraph 工作流编排** —— 意图识别 → 检索 → 工具调用 → 生成,条件路由 + 会话记忆。
- **MCP 工具中心** —— 独立部署的 MCP Server,标准化暴露文档搜索/DB 查询/企业 API。
- **Agent Trace & Evaluation** —— Langfuse 全链路追踪 + 离线评测(召回率/忠实度/幻觉率/工具准确率)。

## 🧱 技术栈

| 层 | 技术 |
|----|------|
| 后端 | Python 3.11 · FastAPI · SQLAlchemy 2.0 · Alembic · Pydantic v2 · Redis |
| AI/Agent | 通义千问 Qwen(dashscope) · LangGraph · LangChain(轻量) · MCP |
| 检索 | Milvus · BGE-Reranker-v2-m3 · BM25 |
| 可观测/评估 | Langfuse · 自研 RAGAS-style 评估 |
| 数据 | MySQL 8 · Redis · Milvus |
| 前端(后置) | Vue3 · Element Plus |
| 工程化 | Docker · docker-compose · pytest · Ruff · mypy |

完整选型理由见 [Enterprise-Agent-Assistant-Design.md](./Enterprise-Agent-Assistant-Design.md)。

## 🚀 快速开始

> Phase 1 起补全。当前为 Phase 0(文档与规范)。

```bash
# 1. 克隆 & 进目录
git clone <repo> && cd enterprise-agent-assistant

# 2. 环境变量
cp .env.example .env   # 填入 DASHSCOPE_API_KEY 等

# 3. (Phase 1 起)安装 & 启动
# uv sync && docker compose -f docker/docker-compose.yml up -d
# uv run uvicorn app.main:app --reload
```

## 📐 架构一览

```mermaid
flowchart LR
  Client -->|API| FastAPI --> LangGraph --> RAG & MCPClient
  RAG --> Milvus
  MCPClient -.SSE/stdio.-> MCPServer --> EnterpriseData
  LangGraph -.trace.-> Langfuse
  Evaluator --> Langfuse & MySQL
```

详见设计文档 §3。

## 🗂️ 项目结构

```
app/{api,core,db,agents,rag,mcp,trace,eval}  tests/  evalsets/  docker/  docs/
```

详见设计文档 §4。

## 📌 开发阶段

| Phase | 内容 | 状态 |
|-------|------|------|
| 0 | 文档 + 工程规范 | ✅ |
| 1 | FastAPI 骨架 + Agent CRUD | ⬜ |
| 2 | 知识库 + 向量入库 | ⬜ |
| 3 | RAG 问答 + LangGraph 基础 | ⬜ |
| 4 | 完整 workflow + MCP | ⬜ |
| 5 | Trace + Evaluator | ⬜ |
| 6 | Docker 部署 + 简历定稿 | ⬜ |
| 7 | Vue3 前端(后置) | ⬜ |

## 📝 简历亮点

- LangGraph 多步工作流编排(意图→检索→工具→生成,条件路由 + 会话记忆)
- 混合检索 + Rerank 的 RAG(Milvus + BM25 + BGE-Reranker,引用回传 + 拒答兜底)
- MCP 标准化工具中心(独立 Server,工具可插拔复用)
- Langfuse 全链路 Trace + 自研离线 Evaluator 驱动迭代
- FastAPI + Docker compose 生产级工程,一键部署

可讲深的点见设计文档 §10。

## 🤖 AI 协作规范

- [CLAUDE.md](./CLAUDE.md) —— Claude Code 项目规范
- [AGENTS.md](./AGENTS.md) —— 通用 Agent 协作规范
- `.claude/commands/` —— 斜杠命令(`/next-phase` `/design-module` `/eval-rag`)

## 📄 License

MIT
