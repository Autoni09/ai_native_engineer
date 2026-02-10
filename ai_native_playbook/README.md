# AI Native 协作执行方案（v0.2）

本目录提供一套可执行的 AI Native 小团队协作机制。所有流程以最小闭环为目标：需求 -> 方案 -> 开发 -> 审核 -> 发布 -> 沉淀。

## 如何使用

- **人类**：先阅读 `human_guide.md`，这是为你写的完整使用指南。
- **AI**：先阅读 `00_入口与执行路径.md`，按统一路径进入任务。

## 文件清单

### 流程与机制（按顺序阅读）

| 文件 | 内容 | 读者 |
|------|------|------|
| `00_入口与执行路径.md` | 统一入口与执行路径 | AI 为主 |
| `01_协作总流程.md` | 端到端流程与交付物 | 人 + AI |
| `02_角色职责与检查点.md` | 角色职责与四大关口 | 人 + AI |
| `03_Git与PR规范.md` | Git/PR 规范总览（详见 policies） | 人 + AI |
| `04_测试与质量规范.md` | 测试规范总览（详见 policies） | 人 + AI |
| `05_知识库与文档规范.md` | 文档规范总览（详见 policies） | 人 + AI |
| `06_AI_工作机制与提示规范.md` | AI 参与方式与提示规范 | AI 为主 |
| `07_上下文组装规则.md` | AI 自动拼上下文原则 | AI 为主 |
| `08_人机分工与责任边界.md` | AI 与人的职责边界（强约束） | 人 + AI |
| `human_guide.md` | 人类使用指南 | 人为主 |

### 角色包（`roles/`）

| 文件 | 角色 |
|------|------|
| `roles/product.md` | 产品负责人 |
| `roles/dev.md` | 开发负责人 |
| `roles/qa.md` | 测试负责人 |
| `roles/reviewer.md` | 代码审核人 |
| `roles/pair_programmer.md` | 编码协作者 |

### 规则包（`policies/`）— 可执行细则，冲突时以此为准

| 文件 | 内容 |
|------|------|
| `policies/git.md` | Git 协作规范 |
| `policies/pr.md` | PR 审核规范 |
| `policies/testing.md` | 测试与回归规范 |
| `policies/doc.md` | 文档沉淀规范 |

### 任务卡（`tasks/`）

| 文件 | 场景 |
|------|------|
| `tasks/任务卡_需求拆解.md` | 需求拆解 |
| `tasks/任务卡_方案评审.md` | 方案评审 |
| `tasks/任务卡_PR审核.md` | PR 审核 |
| `tasks/任务卡_测试建议.md` | 测试建议 |
| `tasks/任务卡_编码协作.md` | 编码协作 |

### 输出模板（`templates/`）

| 文件 | 用途 |
|------|------|
| `templates/PR_总结模板.md` | PR 总结 |
| `templates/方案评审模板.md` | 方案评审 |
| `templates/测试建议模板.md` | 测试建议 |
| `templates/执行记录模板.md` | 执行记录 |

### 图表（`diagrams/`）

| 文件 | 内容 |
|------|------|
| `diagrams/v2_全景示意图.md` | v0.2 全景 Mermaid 图表（6 张图） |

## Cursor 内嵌推荐用法

最小输入 = 角色包 + 任务卡 + 当前材料（需求/PR/代码）
需要更严格控制时再追加规则包与历史约束，遵循渐进式披露（见 `07_上下文组装规则.md`）。

### 示例（PR 审核）

```
@ai_native_playbook/roles/reviewer.md
@ai_native_playbook/tasks/任务卡_PR审核.md
@ai_native_playbook/policies/pr.md
@ai_native_playbook/templates/PR_总结模板.md
@<你的PR描述或变更说明>
```

### 示例（编码协作）

```
@ai_native_playbook/roles/pair_programmer.md
@ai_native_playbook/tasks/任务卡_编码协作.md
@<你的任务描述或相关代码>
```

## 版本日志

- **v0.2**：新增编码协作场景、AI 自检清单、人类使用指南；统一措辞、减少文件重叠、增加冲突解决规则
- **v0.1**：初始版本
