---
description: 跑 RAG 离线评估,生成召回率/忠实度/幻觉率/工具准确率报告
---

# /eval-rag

步骤:
1. 确认 `evalsets/` 下评测集存在(每条含 query / 期望命中文档 / 参考答案 / 期望工具)。
2. 确认 `.env` 的 dashscope / Milvus / Langfuse 已配置。
3. 触发评测:
   ```bash
   uv run python -m app.eval.run --evalset evalsets/default.jsonl --agent <agent_version_id>
   ```
4. 解析报告(存 `eval_runs` 表 + `docs/eval/<run_id>.md`):
   - 检索:Recall@k / MRR / NDCG
   - 生成:答案相关性 / 忠实度 / 幻觉率
   - 工具:选择准确率 / 参数匹配率
5. 与上一 run 做 A/B 对比(若存在同 agent 不同版本),指出回归点。
6. 把关键结论回传给用户,并建议下一步迭代方向(调 top_k / rerank 阈值 / prompt)。

注意:评测不污染主链路,只读 trace 与跑离线集。
