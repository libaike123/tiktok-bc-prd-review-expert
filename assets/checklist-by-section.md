# 按 PRD 模板章节的评审检查清单（可粘贴进 PRD 或评审备注）

模板章节见 `references/mapping.md` 中「零」。在 PRD 对应章节下粘贴本清单逐项打勾；缺失项对应修复建议或 Pre-Mortem。

---

## Summary（摘要）

- [ ] 一句话包含：Users X、problem Y、solution Z，且与后文一致
- [ ] 与「What is the proposed solution?」中的 Success metrics 可对应

---

## Basic info（基础信息）

- [ ] Change Log 有维护（Date / Description / By）
- [ ] Relevant Links 表：PM / RD（Tech Design）/ QA / DS / Compliance（Legal Ticket）/ Security 等 POC 与链接已填
- [ ] 涉及跨团队时，xFNs、Partnerships 等链接已填

---

## Rough Sizing（粗估规模）

- [ ] Engineering Effort / Revenue Impact / Impact on User Experience 三档已各选一
- [ ] 选 X-Large 时，已说明「>1 month」或「extensive XFN coordination」等依据
- [ ] 与后续 GTM plan、依赖排期可对齐

---

## What are we building?（我们在做什么）

- [ ] **Problem statement** 清晰，可验证
- [ ] **Target users**：Segment、Agency or direct clients、Business line 已写
- [ ] **User problems** 至少覆盖一类：client needs / UX enhancement / Issue fix
- [ ] **How do we know this is important**：有 user research、market size 或 direct feedback 支撑
- [ ] **How many clients**：Feature request、Feedback、Commitment、Test results 有数量或客户说明
- [ ] **Opportunity size**：Market timing 或 Revenue 有量化或定性说明

---

## What is the proposed solution?（方案概述）

- [ ] **Success metrics**：Key metrics、Adopted clients、Revenue uplift/type、Technical improvement 已写
- [ ] **[Optional] Guardrail Metrics** 已填或明确不适用
- [ ] **Data and Dashboards**：数据定义、澄清、看板链接已提供或标注待补
- [ ] **Frequently asked questions** 已列关键 Q&A（或标注 N/A）

---

## Requirement details（需求详述）

- [ ] **Process flow** 有图或步骤，含主路径与关键异常/回退
- [ ] **User interaction & design**：Scenarios、Screenshots、Details 覆盖核心流程与边界
- [ ] 若涉及权限/角色/资产：权限主体、角色矩阵、1:1/1:N、context BC 已说明
- [ ] **Activity log requirements** / **User behavior event logging** 已写或引用
- [ ] **Platform experiment design**：已与 DS 对齐，或引用 Best practices / Example

---

## GTM plan（上线计划）

- [ ] Alpha / Beta / GA 的 Timeline、Target、Client list 已填或标注 TBD
- [ ] 与 Rough Sizing、依赖排期一致
- [ ] 有回滚或监控口径说明（或在 Checklist / 附录中）

---

## Checklist（检查清单）

- [ ] **Compliance & Safety**：合规评估适用场景、Platform/Product(s)、Objectives & Buying Type 等已按模板勾选或链接
- [ ] Legal Ticket、Security Ticket 已填或标注不适用

---

## Sign-off（签收）

- [ ] Business Stakeholders / xFNs / PM / DS / UED / RD / QA / PMM 参与方式与确认状态清晰
- [ ] 评审通过后各角色可据此签收

---

## Appendix（附录）

- [ ] Brainstormed Ideas、Competitors & Product Inspiration、Future Work、Meeting Notes 按需更新
- [ ] 若有数据/权限/术语表，已放此处或引用

---

**说明**：与 10 类关注点、Pre-Mortem 8 维的映射见 `references/mapping.md`。
