---
description: 推进到下一个开发阶段(Phase),更新设计文档状态并规划该阶段任务
---

# /next-phase

按 `Enterprise-Agent-Assistant-Design.md` §8 的阶段表推进。

步骤:
1. 读取设计文档 §8,确认当前 Phase 与下一 Phase。
2. 与用户确认是否进入下一 Phase(当前 Phase 的质量门禁是否已过:测试绿、文档更新、tag 已打)。
3. 在 `README.md` 阶段表把上一 Phase 标 ✅,下一 Phase 标 🔄。
4. 用 TodoWrite 把下一 Phase 的内容拆成可执行步骤。
5. 提醒:每个模块先 `/design-module` 再编码,不大批量生成。
6. 不直接写代码——只规划。等用户确认后逐模块推进。

输出:下一 Phase 的任务清单 + 第一个要做的模块。
