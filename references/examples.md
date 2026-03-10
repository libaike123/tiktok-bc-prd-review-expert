# PRD 评审 + Pre-Mortem 示例

以下为可直接套用的示例：评审结论 + 关键问题 + Pre-Mortem 片段。按 PRD 类型选对应示例参考语气与颗粒度。

---

## 示例 1：权限/账号关系类 PRD（★★★ 权重）

### 场景假设

PRD：BC 内 TikTok 账号与广告账号的「绑定关系」支持多 ADV 共享同一 TT 账号，需明确可见范围与操作权限。

### 评审结论（示意）

```markdown
## 评审结论
- 结论：Conditional Go
- 原因：方案方向正确，但角色矩阵与 context BC 下可见范围未在 PRD 中写清，需补充后再审。

## P0/P1 关键问题
- [P1] 多 ADV 共享同一 TT 账号时，按「当前 context BC」还是「ADV 所属 BC」判断可见？
  - 证据：PRD 仅写「共享」，未定义生效范围（BC 级 / ADV 级）。
  - 影响：RD 实现与产品预期易不一致，易出现越权或看不到该看的账号。
  - 建议修复：在 PRD 中增加「权限与可见范围」小节，明确：按 context BC + 当前选中的 ADV 决定可见 TT 账号集合；并补充角色矩阵（BC Admin / Standard User / 仅 ADV 权限 的差异）。

## Pre-Mortem（失败预演）片段
- PROJECT：BC 内 TT 账号多 ADV 共享
- FAILURE SCENARIO：「上线 3 个月后，代理商投诉：有的成员看不到该看的 TT 账号，有的成员能操作不该操作的 ADV。」

### WHY IT FAILED（节选）
🔐 PERM（权限与账号关系）：
- context BC 与 ADV 切换时，可见 TT 账号集合未与前端状态同步 - L×I: H/H | Prevent: 在 PRD 中约定「可见集合」由服务端按 context BC+ADV 实时计算，前端只读；并在需求中增加多 tab 一致性说明 | Warning: 权限类工单周增 >5 即排查可见范围逻辑
- 角色矩阵缺失，Standard User 与 Admin 对「共享 TT 账号」的操作边界未定义 - L×I: H/H | Prevent: 补充角色×操作矩阵表（谁可绑/解绑/查看/用于投放） | Warning: 出现「误操作」类工单即回溯矩阵

### TOP 3 PRIORITIES
1. 在 PRD 中补充「可见范围」规则与角色矩阵表（Owner: PM，截止：评审通过前）
2. 与 RD 对齐：多 tab 下 context 与权限查询的时序（Owner: RD，截止：技术方案评审）
3. 定义权限相关工单的监控口径与阈值（Owner: PM，截止：上线前）
```

---

## 示例 2：财务/账单类 PRD（★★☆ 权重）

### 场景假设

PRD：BC 侧「Billing Share」能力——广告主添加代理商为 Partner 时可勾选「同步开通 billing share」，由 3M 负责账单与发票逻辑，BC 负责 Partner 流程与透传。

### 评审结论（示意）

```markdown
## 评审结论
- 结论：Conditional Go
- 原因：业务流程清晰，但「BC 与 3M 的触发边界」与「账单责任方在 UI 上的披露」未写清，需补充。

## P0/P1 关键问题
- [P1] Billing share 的「生效时机」是 Partner 关系建立即生效，还是 3M 审批通过后生效？若 3M 拒绝，BC 侧 Partner 关系是否回滚？
  - 证据：PRD 只写「发起 billing share 请求」，未写状态机与回滚。
  - 影响：广告主与代理商对「谁付钱、何时生效」理解不一致，易产生账单争议。
  - 建议修复：在 PRD 中增加「Billing Share 状态与回滚」小节，并约定 BC 与 3M 的接口契约（请求/成功/拒绝/超时）。

## Pre-Mortem（失败预演）片段
- PROJECT：BC Billing Share 与 Partner 流程打通
- FAILURE SCENARIO：「上线 2 个月后，出现多起「Partner 已添加但账单仍开给广告主」的争议，且无清晰审计记录。」

### WHY IT FAILED（节选）
💰 FIN（财务与责任归属）：
- Billing share 请求与 3M 审批异步，但 BC 未展示「待 3M 审批」状态，用户误以为已生效 - L×I: H/H | Prevent: 在 Partner 页与账单相关页展示 billing share 状态（pending/approved/rejected）；PRD 中明确状态枚举与文案 | Warning: 账单争议单 >0 即查状态展示与触达
- 账单责任方在添加 Partner 时未在 UI 明确披露，仅靠后续邮件 - L×I: M/H | Prevent: 在添加 Partner 第三步增加「谁将收到发票」的明确说明与确认勾选 | Warning: 用户反馈「不知道谁付」即优化披露

### TOP 3 PRIORITIES
1. PRD 补充 Billing Share 状态机与 BC/3M 接口契约（Owner: PM + 3M，截止：开发前）
2. 设计「账单责任方」在 Partner 流程中的披露方案（Owner: PM + UED，截止：评审通过前）
3. 与 3M 约定争议单的归因与审计日志口径（Owner: PM，截止：上线前）
```

---

## 示例 3：跨团队/依赖类 PRD（★★★ 权重）

### 场景假设

PRD：Embedded BC 某能力——TTAM 内嵌 BC 的权限申请流程，依赖 TTAM 与 BC 两边的接口与前端配合，由 BC 团队写 PRD、TTAM 团队实现部分页面。

### 评审结论（示意）

```markdown
## 评审结论
- 结论：Hold
- 原因：依赖边界与 owner 未在 PRD 中写清，且无联合技术方案，存在「两边都以为对方做」的风险。

## P0/P1 关键问题
- [P0] 「权限申请结果」由谁写回、谁展示？若 BC 审批通过，TTAM 侧状态何时刷新？接口 owner 与 ETA 未写。
  - 证据：PRD 仅写「调用 BC 接口」，未写接口契约、错误码、超时与重试。
  - 影响：上线后可能出现审批通过但 TTAM 仍显示 pending，或双写不一致。
  - 建议修复：在 PRD 中增加「依赖清单」表：接口名、owner、ETA、阻塞条件；并约定「状态同步」的触发方式（轮询 / 推送 / 页面进入时拉取）。

## Pre-Mortem（失败预演）片段
- PROJECT：Embedded BC 权限申请（BC + TTAM）
- FAILURE SCENARIO：「上线 1 个月后，用户多次反馈：在 BC 已通过审批，回到 TTAM 仍显示待审批，需刷新或重新登录才正常。」

### WHY IT FAILED（节选）
🧩 DEP（依赖与跨团队协作）：
- BC 与 TTAM 对「状态一致性」的职责未在 PRD 中划分，实现时各自缓存 - L×I: H/H | Prevent: PRD 明确「状态以 BC 为准」；TTAM 在关键页面进入时拉取最新状态；并约定 404/5xx 时的降级展示 | Warning: 用户反馈「状态不对」>3 单/周即排查同步逻辑
- 接口 ETA 未写，TTAM 排期依赖 BC 接口，导致延期 - L×I: M/H | Prevent: 在 PRD 依赖清单中写清每个接口的 owner 与承诺时间；联合技术方案评审通过后再开发 | Warning: 依赖项延期 >1 周即升级

### TOP 3 PRIORITIES
1. 产出「依赖清单」与联合技术方案（接口契约 + 状态同步规则）（Owner: BC PM + TTAM PM，截止：Hold 解除前）
2. 约定状态同步策略与降级方案，并写入 PRD（Owner: BC PM，截止：开发前）
3. 联合评审通过后，在 Jira/文档中锁定接口 ETA（Owner: 两团队 TL，截止：排期确定时）
```

---

## 使用说明

- 示例中的「证据 / 影响 / 建议修复」保持具体、可执行，便于直接改 PRD。
- Pre-Mortem 的「Prevent」和「Warning」需在真实评审中替换为该项目实际 owner 与时间。
- **与模板章节对应**：建议修复中「在 PRD 中增加/补充」对应到 [mapping.md](mapping.md) 中模板章节（如 Requirement details、What is the proposed solution?、Basic info、Appendix 等）。
