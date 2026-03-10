# PRD 模板章节 ↔ 评审关注点 ↔ Pre-Mortem 维度 映射表

写 PRD 时按「一」对章检查；做 Pre-Mortem 时失败原因归「二」、预警参考「三」。**本目录自包含，可迁移至任意项目使用。**

---

## 零、PRD 模板章节一览（可随团队模板替换）

Summary → Basic info（Change Log, Relevant Links）→ Rough Sizing → What are we building?（Problem, Target users, User problems, How do we know…, Opportunity size）→ What is the proposed solution?（Success metrics, Guardrail, Data and Dashboards, FAQ）→ Requirement details（Process flow, User interaction & design, Activity log, Experiment design）→ GTM plan（Alpha/Beta/GA）→ Checklist（Compliance & Safety）→ Sign-off → Appendix（Future Work, Meeting Notes）

---

## 一、模板章节与评审/Pre-Mortem 的对应

| 模板章节 | 对应 10 类关注点（权重） | 对应 Pre-Mortem 平台维度 | 评审时重点看 |
|----------|--------------------------|---------------------------|--------------|
| **Summary** | 1) 业务目标与收益闭环 ★★★ | E2E, REL | 是否一句话说清 problem + solution；与后文目标一致 |
| **Basic info（Relevant Links）** | 7) 依赖与团队分工 ★★★ | DEP | Tech Design/QA/DS/Compliance/Security 等 owner 与链接是否齐全 |
| **Rough Sizing** | 1) 业务目标 ★★★；8) 方案可落地性 ★★☆ | REL, DEP | 三档是否与真实投入/收入/体验影响匹配；是否需 XFN 对齐 |
| **What are we building?（Problem, Target users, User problems）** | 2) 用户与场景边界 ★★★ | E2E, UX | Segment / Agency or direct / Business line 是否写清；痛点是否可验证 |
| **What are we building?（How do we know…, How many clients…, Opportunity size）** | 1) 业务目标与收益闭环 ★★★ | E2E, REL | 是否有数据/反馈/承诺支撑；机会规模是否量化 |
| **What is the proposed solution?（Success metrics, Guardrail, Data and Dashboards）** | 1) 业务目标与收益闭环 ★★★ | E2E, REL | Key metrics、Guardrail、数据定义与看板是否完整 |
| **Requirement details（Process flow, User interaction & design）** | 2) 用户与场景边界 ★★★；10) 体验一致性 ★★★ | E2E, UX | 流程是否 e2e、Scenarios/Screenshots/Details 是否覆盖主路径与异常 |
| **Requirement details（权限/角色/资产若在本节）** | 3) 权限模型与账号关系 ★★★ | PERM, E2E | 权限主体、角色矩阵、1:1/1:N、context BC |
| **Requirement details（Activity log, Experiment design）** | 8) 方案可落地性 ★★☆；6) 数据 ★☆☆ | DATA, REL | 埋点与实验设计是否与 DS 对齐、是否可观测 |
| **GTM plan（Alpha/Beta/GA）** | 9) 发布与 GTM 策略 ★★☆ | REL | Phase/Timeline/Target/Client list 是否明确；是否含回滚/监控 |
| **Checklist（Compliance & Safety）** | 5) 合规、法务与风控 ★★☆ | COMP | 合规评估场景是否勾选、Legal/Security ticket 是否闭环 |
| **Sign-off** | 7) 依赖与团队分工 ★★★ | DEP | xFNs/PM/DS/UED/RD/QA/PMM 是否明确参与与确认方式 |
| **Appendix（Future Work, Meeting Notes）** | 2) 场景边界 ★★★；6) 数据 ★☆☆ | E2E, DATA | out-of-scope、后续迭代、对齐结论是否记录 |

---

## 二、10 类关注点 → Pre-Mortem 8 维（写失败原因时用）

| 10 类关注点 | 主落 Pre-Mortem 维度 | 典型失败原因关键词 |
|-------------|----------------------|---------------------|
| 1) 业务目标与收益闭环 ★★★ | E2E, REL | 指标不可观测、无基线、guardrail 缺失、目标与方案脱节 |
| 2) 用户与场景边界 ★★★ | E2E, UX | 人群漏覆盖、scope 漂移、e2e 断点、eligibility 不清 |
| 3) 权限模型与账号关系 ★★★ | PERM | 越权、context 不一致、级联错误、资产可见性混乱 |
| 4) 财务与责任归属 ★★☆ | FIN | 账单责任不清、billing 触发错误、无审计 |
| 5) 合规、法务与风控 ★★☆ | COMP | 合规未闭环、滥用、opt-in 不足、白名单缺失 |
| 6) 数据与迁移策略 ★☆☆ | DATA | 迁移不可逆、回滚缺失、删除后未定义 |
| 7) 依赖与团队分工 ★★★ | DEP | owner 不清、接口未对齐、排期不可信、上游未承诺 |
| 8) 方案可落地性 ★★☆ | DEP, REL | 接口/状态机缺失、未复用、MVP 边界模糊 |
| 9) 发布与 GTM 策略 ★★☆ | REL | 灰度不清、无回滚、监控缺失 |
| 10) 体验一致性 ★★★ | UX | 同类问题不同处理、错误信息不可行动、通知不全 |

---

## 三、Pre-Mortem 8 维 → 建议预警信号类型

| 维度 | 建议监控的 Leading indicator 类型 | 常见阈值思路 |
|------|-----------------------------------|--------------|
| PERM | 权限相关工单率、授权失败率、误操作/误授权事件数 | 工单 >X/天；失败率 >Y% |
| FIN | billing 配置错误率、发票争议单、支付失败率 | 争议单 >0；失败率 >Z% |
| COMP | 合规投诉、风控拦截率、审批超时率 | 投诉 >0；超时 >N 小时 |
| DEP | 上游接口 4xx/5xx、延期项数、blocker 未关闭数 | 5xx >0；blocker 数 >0 |
| E2E | 关键漏斗 drop rate、主流程完成率、in-scope 用户覆盖率 | drop >X%；完成率 <Y% |
| UX | 关键页跳出率、错误弹窗出现率、引导完成率 | 跳出率 >X%；完成率 <Y% |
| DATA | 迁移失败数、回滚触发次数、数据不一致单数 | 失败 >0；不一致 >0 |
| REL | 线上 incident、回滚次数、SLO 达标率、灰度暂停次数 | incident >0；SLO <99% |

---

## 四、使用说明

- **写 PRD 时**：按「一」表检查，每一章是否覆盖对应「评审时重点看」；按章打勾可用 `assets/checklist-by-section.md`。
- **做评审时**：10 类关注点按权重优先看 ★★★，再结合「一」定位到 PRD 具体章节；示例输出见 `references/examples.md`。
- **做 Pre-Mortem 时**：失败原因先归到「二」的 Pre-Mortem 维度；预警信号参考「三」填 Leading indicator + 阈值 + 触发动作；填空模板用 `assets/pre-mortem-blank.md`。
- **模板**：章节一览见本文件「零」；若团队模板不同，仅改「零」「一」第一列及 `assets/checklist-by-section.md` 章节名即可。
