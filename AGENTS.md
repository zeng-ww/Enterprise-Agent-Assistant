# AGENTS.md — Enterprise Agent Assistant

> 通用 AI 编码 Agent 协作规范(AGENTS.md 开放标准)。适用于 Claude Code 及任何遵循该标准的 Agent。
> 与 `CLAUDE.md` 互补:本文件描述「做什么/不做什么」的边界,`CLAUDE.md` 描述本项目具体技术规范。

## 1. 项目心智模型

这是一个**为校招简历服务**的企业级 Agent 平台,卖点是把 agent 开发的专业环节(RAG / LangGraph / MCP / Trace / Eval)做扎实并讲得清楚。代码要能向面试官逐行解释。

- 不是 demo 堆砌:每个模块有设计、有理由、有测试。
- 不是一次性产物:分 7 个 Phase 逐步推进,每 Phase 可独立验收。
- 优先把后端 Agent/RAG/Trace/Eval 做深,前端后置。

## 2. 工作边界

### 必须做
- 动手前确认当前 Phase 与目标模块(读 `Enterprise-Agent-Assistant-Design.md` §8)。
- 新模块先设计(接口、数据流、测试点)再编码。
- 改动后跑相关测试;涉及 API/数据模型则更新设计文档对应章节。
- 提交信息用约定式:`feat/fix/docs/refactor/test/chore(scope): desc`。

### 禁止做
- 跨 Phase 提前实现(如 Phase 1 阶段写 MCP Server)。
- 一次性生成多模块代码。
- 引入未在设计文档技术栈内的新依赖(需先更新 §2 并说明理由)。
- 提交 `.env`、密钥、`data/`、`uploads/`。
- 用裸 LangChain agent 替代 LangGraph 显式图。

## 3. 模块职责速查

| 模块 | 职责 | 关键依赖 |
|------|------|----------|
| `app/api` | 路由 + DTO | FastAPI |
| `app/core` | 配置/DI/异常/日志 | pydantic-settings |
| `app/db` | 模型/session/迁移 | SQLAlchemy, Alembic |
| `app/agents` | Agent schema + LangGraph 图 | langgraph, dashscope |
| `app/rag` | 解析/切片/Embedding/检索/rerank/生成 | unstructured, milvus, BGE |
| `app/mcp` | MCP Client + Server | mcp |
| `app/trace` | Langfuse 装饰 | langfuse |
| `app/eval` | 评测集/指标/报告 | pytest, 自研 |

## 4. 质量门禁(每 Phase 末)

- [ ] `pytest` 全绿。
- [ ] `ruff check .` 无错。
- [ ] 设计文档状态表更新。
- [ ] `git tag phase-N`。
- [ ] 简历亮点(§10)如有新可讲点则补充。

## 5. 与 Claude Code 协作

- 斜杠命令:`/next-phase`(推进阶段)、`/design-module`(模块设计)、`/eval-rag`(跑 RAG 评估)。
- 长任务用 TodoWrite 拆步。
- 不确定的技术选型先问用户,不擅自换栈。
