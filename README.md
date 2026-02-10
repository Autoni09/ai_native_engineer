# AI Native 协作执行方案 v0.2 — 全景示意图

> 本文件包含 Mermaid 图表，可在支持 Mermaid 的编辑器（VS Code + Mermaid 插件、GitHub、Notion 等）中直接渲染预览。

---

## 一、端到端协作流程（主流水线）

```mermaid
flowchart LR
    subgraph S0["阶段0 需求进入"]
        direction TB
        S0_role["👤 产品负责人"]
        S0_ai["🤖 需求拆解草案\n验收标准草案"]
        S0_gate{{"🚧 需求冻结关"}}
        S0_out["📄 需求卡片"]
        S0_role --> S0_ai --> S0_gate --> S0_out
    end

    subgraph S1["阶段1 方案评审"]
        direction TB
        S1_role["👤 开发负责人"]
        S1_ai["🤖 方案评审草案\n权衡分析"]
        S1_gate{{"🚧 方案评审关"}}
        S1_out["📄 方案评审记录"]
        S1_role --> S1_ai --> S1_gate --> S1_out
    end

    subgraph S2["阶段2 开发实现"]
        direction TB
        S2_role["👤 开发 + 🤖 AI结对"]
        S2_ai["🤖 代码草案\n单测建议\nPR总结草案"]
        S2_gate{{"🚧 开发自检"}}
        S2_out["📄 PR"]
        S2_role --> S2_ai --> S2_gate --> S2_out
    end

    subgraph S3["阶段3 审核合并"]
        direction TB
        S3_role["👤 审核人"]
        S3_ai["🤖 结构化PR总结\n风险标记"]
        S3_gate{{"🚧 合并审核关"}}
        S3_out["📄 合并记录"]
        S3_role --> S3_ai --> S3_gate --> S3_out
    end

    subgraph S4["阶段4 发布验收"]
        direction TB
        S4_role["👤 测试/产品"]
        S4_ai["🤖 回归清单\n变更总结"]
        S4_gate{{"🚧 发布验收关"}}
        S4_out["📄 发布记录"]
        S4_role --> S4_ai --> S4_gate --> S4_out
    end

    subgraph S5["阶段5 沉淀复盘"]
        direction TB
        S5_role["👤 全员"]
        S5_ai["🤖 知识更新建议\n复盘摘要"]
        S5_out["📄 ADR/文档更新"]
        S5_role --> S5_ai --> S5_out
    end

    S0 -->|需求卡片| S1 -->|方案记录| S2 -->|PR| S3 -->|合并版本| S4 -->|发布结果| S5
    S5 -.->|知识反馈| S0
```

---

## 二、上下文渐进式组装（Progressive Disclosure）

```mermaid
flowchart TB
    subgraph PD["上下文组装 — 先小后大，不够再加"]
        L0["🟢 L0：角色包 + 任务卡\n（快速草案，常规任务）"]
        L1["🔵 L1：+ 当前材料\n（需求/PR/代码，基于事实判断）"]
        L2["🟠 L2：+ 规则包\n（PR/测试/文档规范，流程门槛）"]
        L3["🔴 L3：+ 历史决策/架构约束\n（高风险/核心模块场景）"]

        L0 --> L1 --> L2 --> L3
    end

    trigger1["❓ 信息不足"] -.-> L1
    trigger2["❓ 需要流程合规"] -.-> L2
    trigger3["❓ 涉及核心模块/历史决策"] -.-> L3
```

---

## 三、模块化组件体系

```mermaid
flowchart LR
    subgraph Roles["🔵 角色包 roles/"]
        R1["产品负责人"]
        R2["开发负责人"]
        R3["测试负责人"]
        R4["代码审核人"]
        R5["编码协作者 ✨新增"]
    end

    subgraph Tasks["🟢 任务卡 tasks/"]
        T1["需求拆解"]
        T2["方案评审"]
        T3["PR审核"]
        T4["测试建议"]
        T5["编码协作 ✨新增"]
    end

    subgraph Policies["🟠 规则包 policies/"]
        P1["Git协作"]
        P2["PR规范"]
        P3["测试回归"]
        P4["文档沉淀"]
    end

    subgraph Templates["🟣 模板 templates/"]
        M1["PR总结模板"]
        M2["方案评审模板"]
        M3["测试建议模板"]
        M4["执行记录模板"]
    end

    Roles --> |"身份：我是谁"| Combine
    Tasks --> |"任务：做什么"| Combine
    Policies -.-> |"约束：怎么做"| Combine
    Templates -.-> |"格式：输出什么样"| Combine

    Combine["📦 AI 可执行的最小输入"]
```

---

## 四、人机分工与责任边界

```mermaid
flowchart LR
    subgraph AI["🤖 AI 执行层"]
        direction TB
        A1["生成草案"]
        A2["结构化整理"]
        A3["风险提示"]
        A4["一致性检查"]
        A5["AI 自检清单 ✨新增"]
    end

    subgraph Human["👤 人类决策层"]
        direction TB
        H1["需求冻结"]
        H2["方案选型"]
        H3["合并/拒绝"]
        H4["发布验收"]
        H5["最终签字"]
    end

    AI -->|"📋 建议（不是结论）"| Human
    Human -->|"✅ 确认 / ❌ 否决"| AI

    subgraph Rules["⚖️ 责任归属"]
        direction TB
        RU1["AI 产出 = 建议，无决策效力"]
        RU2["关键节点必须有人签字"]
        RU3["出错责任归签字人"]
        RU4["冲突时以负责人为准"]
    end
```

---

## 五、五大协作场景速查

```mermaid
flowchart TB
    subgraph Scenarios["五大协作场景"]
        direction LR

        subgraph SC1["需求拆解"]
            SC1_r["roles/product.md"]
            SC1_t["tasks/任务卡_需求拆解.md"]
        end

        subgraph SC2["方案评审"]
            SC2_r["roles/dev.md"]
            SC2_t["tasks/任务卡_方案评审.md"]
            SC2_p["policies/doc.md"]
        end

        subgraph SC3["编码协作 ✨"]
            SC3_r["roles/pair_programmer.md"]
            SC3_t["tasks/任务卡_编码协作.md"]
        end

        subgraph SC4["PR审核"]
            SC4_r["roles/reviewer.md"]
            SC4_t["tasks/任务卡_PR审核.md"]
            SC4_p["policies/pr.md"]
        end

        subgraph SC5["测试建议"]
            SC5_r["roles/qa.md"]
            SC5_t["tasks/任务卡_测试建议.md"]
            SC5_p["policies/testing.md"]
        end
    end
```

---

## 六、完整协作循环（一张图总览）

```mermaid
flowchart TB
    %% 入口
    Entry["📥 任务进入"] --> ReadEntry["阅读 00_入口与执行路径.md"]
    ReadEntry --> ReadBoundary["阅读 08_人机分工与责任边界.md"]
    ReadBoundary --> PickTask["选择任务卡"]

    %% 任务选择
    PickTask --> |需求| SC1["🔵 需求拆解"]
    PickTask --> |方案| SC2["🔵 方案评审"]
    PickTask --> |编码| SC3["🟢 编码协作"]
    PickTask --> |审核| SC4["🟠 PR 审核"]
    PickTask --> |测试| SC5["🟠 测试建议"]

    %% 上下文组装
    SC1 & SC2 & SC3 & SC4 & SC5 --> Assemble["📦 组装上下文\n角色包 + 任务卡 + 材料"]

    %% AI 执行
    Assemble --> AIWork["🤖 AI 结构化输出\n（遵循模板 + 自检清单）"]

    %% 人工审核
    AIWork --> HumanReview["👤 人工审核"]

    %% 判断
    HumanReview --> |"✅ 通过"| Deliver["📄 交付物归档"]
    HumanReview --> |"❌ 不通过"| Feedback["🔄 补充信息 / 调整"]
    Feedback --> Assemble

    %% 沉淀
    Deliver --> Record["📝 执行记录\n负责人签字"]
    Record --> Knowledge["📚 知识沉淀\nADR / 文档更新"]
    Knowledge -.-> |"反馈到下次任务"| Entry
```
