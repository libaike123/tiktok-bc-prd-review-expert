# Pre-Mortem 填空模板（可直接复制到 PRD 附录或评审文档）

- **使用时机**：PRD 命中任意 ★★★ 类，或涉及财务/合规/跨系统/不可逆变更时。
- **填写要求**：失败场景具体可观测；原因至少 10 条；Top 3 必须有可执行动作（含 owner/截止时间）；每条 H/H 或 Top 3 至少 1 条预警信号。

---

## Pre-Mortem（失败预演）

- **PROJECT**：（项目名称）
- **FAILURE SCENARIO**：（例：在 YYYY-MM，本项目已失败，表现为：_______ [可观测现象，如投诉量、完成率、工单类型]）

---

### WHY IT FAILED（至少 10 条，按维度填写）

🔐 **PERM（权限与账号关系）**

- （原因） - L×I: _/_ | Prevent: （动作） | Warning: （预警信号/阈值）
- 

💰 **FIN（财务与责任归属）**

- （原因） - L×I: _/_ | Prevent: （动作） | Warning: （预警信号/阈值）
- 

⚖️ **COMP（合规/法务/风控）**

- （原因） - L×I: _/_ | Prevent: （动作） | Warning: （预警信号/阈值）
- 

🧩 **DEP（依赖与跨团队协作）**

- （原因） - L×I: _/_ | Prevent: （动作） | Warning: （预警信号/阈值）
- 

🧭 **E2E（端到端场景与边界）**

- （原因） - L×I: _/_ | Prevent: （动作） | Warning: （预警信号/阈值）
- 

🪧 **UX（体验一致性与可理解性）**

- （原因） - L×I: _/_ | Prevent: （动作） | Warning: （预警信号/阈值）
- 

🗃️ **DATA（数据与迁移）**

- （原因） - L×I: _/_ | Prevent: （动作） | Warning: （预警信号/阈值）
- 

🧯 **REL（发布、灰度与可靠性）**

- （原因） - L×I: _/_ | Prevent: （动作） | Warning: （预警信号/阈值）
- 

---

### TOP 3 PRIORITIES（必须可执行）

1. （风险描述） → （具体动作；Owner：___；截止：___）
2. （风险描述） → （具体动作；Owner：___；截止：___）
3. （风险描述） → （具体动作；Owner：___；截止：___）

---

### WARNING SIGNS TO MONITOR（监控面板）

- □ （Leading indicator 1）（阈值：___；触发动作：___）
- □ （Leading indicator 2）（阈值：___；触发动作：___）
- □ （Leading indicator 3）（阈值：___；触发动作：___）

---

**L×I**：Likelihood × Impact，取 H/M/L。  
**Prevent**：上线前或设计阶段可做的预防动作。  
**Warning**：上线后用于提前发现该风险的信号与阈值。
