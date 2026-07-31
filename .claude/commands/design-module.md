---
description: 对指定模块先做设计再编码(接口、数据流、测试点、依赖)
---

# /design-module

参数:`$ARGUMENTS` = 模块名(如 `rag/retrieval`、`agents/graph`、`mcp/server`)。

步骤:
1. 读 `Enterprise-Agent-Assistant-Design.md` 对应章节与 `CLAUDE.md` 规范。
2. 产出该模块设计(写到 `docs/<module>.md` 或直接在对话给出,由用户定):
   - **职责**:一句话。
   - **接口**:函数/类/端点签名(Pydantic schema)。
   - **数据流**:输入 → 处理 → 输出,标注副作用边界。
   - **依赖**:用到的库与已有模块(优先复用)。
   - **测试点**:unit / integration / eval fixture。
   - **风险**:外部调用失败、阈值边界、并发等。
3. 与用户评审设计,确认后再进入编码。
4. 编码遵循分层规范,小步提交。

禁止:跳过设计直接写代码。
