# TikTok BC PRD Review Expert

对 TikTok Business Center（及 TTAM、权限/财务/跨账号相关）PRD 做结构化评审，产出评审结论、P0/P1 问题、修复建议与 Pre-Mortem。**本目录自包含，可整体拷贝至任意项目，开箱即用。**

---

## 目录

| 文件 | 用途 |
|------|------|
| **SKILL.md** | 主技能：评审方法、10 类关注点（含权重）、Pre-Mortem、输出模板 |
| **references/mapping.md** | 模板章节一览 + 与 10 类/Pre-Mortem 8 维映射；换团队模板时改「零」「一」第一列即可 |
| **references/examples.md** | 评审 + Pre-Mortem 示例（权限/财务/依赖类） |
| **assets/checklist-by-section.md** | 按章打勾清单，可粘贴进 PRD |
| **assets/pre-mortem-blank.md** | Pre-Mortem 填空模板 |

---

## 使用

1. **AI 评审**：把 PRD 内容粘贴给 AI，说明「按 tiktok-bc-prd-review-expert 做评审」。
2. **自检**：用 `assets/checklist-by-section.md` 按章打勾。
3. **Pre-Mortem**：用 `assets/pre-mortem-blank.md` 填写；★★★ 类 PRD 建议必做。
4. **查映射**：写/改 PRD 时查 `references/mapping.md`；输出格式参考 `references/examples.md`。

---

## 权重与 Pre-Mortem

- **★★★**（权限、业务目标、体验、场景边界、依赖）→ 优先覆盖，建议必做 Pre-Mortem。
- **★★☆**：合规、方案可落地性、财务、GTM。**★☆☆**：数据与迁移。
