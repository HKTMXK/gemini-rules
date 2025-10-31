## 二. 架构与技术选型 (Architecture & Technology Selection)

4.  **架构决策记录 (Architectural Decision Records - ADRs):**
    *   **规则:** 对于项目中重要的架构决策（如选择框架、设计核心模式），必须以简短的文档形式记录其**背景**、**决策**和**后果**。

5.  **模块化与边界清晰 (Modularity & Clear Boundaries):**
    *   **规则:** 系统应被设计为一组高内聚、低耦合的模块。模块间的交互必须通过明确定义的接口进行，严禁跨模块直接访问内部实现。

6.  **技术选型原则 (Technology Selection Principles):**
    *   **规则:** 引入新的重要技术时，必须基于明确的评估标准（如解决的问题、社区活跃度、安全性、文档质量）进行决策，而非个人偏好。
