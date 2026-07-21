# Diátaxis × Runbook — 双框架概念真源

> 本文件是 skill 的**概念单一真源**。SKILL.md 只保留可执行指针；定义、两轴、
> 路由表、常见误区以本文件为准。加载时机：Pass 1 建目录前；类型边界争议时；
> 用户问「Diátaxis / runbook / 对 Agent 友好」时。

## 第一性

文档系统要回答的根问题只有一个：

> **读者此刻处在什么状态？他需要什么类型的帮助？**

拆成两个**正交**问题（不同抽象层级，不可互相替代）：

| 问题 | 框架 | 解决什么 |
|------|------|----------|
| **该写哪几类、放在哪？**（分类 / 架构） | **Diátaxis** | 信息架构：内容、风格、目录结构 |
| **一篇「做事」的文档怎样才能被冷启动读者跑完？**（执行形态） | **Runbook**（+ **Recipe**） | 可执行闭环与可复用步骤 |

类比：

- **Diátaxis** = 厨房的**分区设计**（菜谱区 / 操作区 / 规格表 / 原理区）——决定「放什么、别混放」
- **Runbook** = 某一道菜的**标准操作剧本**——决定「这一页如何从触发跑到收尾」
- **Recipe** = 剧本里可复用的**最小步骤块**（最小命令、验证表、故障恢复行、前置检查、收尾确认）

**Agent-friendly** = Diátaxis 把文档**路由对** + Runbook 把操作页**跑得通** + Recipe 让步骤**可组合**。

---

## Diátaxis（地图层）

来源：[diataxis.fr](https://diataxis.fr/)（Daniele Procida）。同时约束写什么、怎么写、怎么组织。

### 两轴（比四个名字更重要）

| 轴 | 两端 | 含义 |
|----|------|------|
| **Action ↔ Cognition** | 做 ↔ 知 | 要步骤，还是要信息/理解 |
| **Study ↔ Work** | 习得 ↔ 应用 | 在学习，还是在干活 |

### 四象限

```text
                 STUDY（习得）          WORK（应用）
              ┌──────────────────┬──────────────────┐
   ACTION     │   Tutorials      │   How-to guides  │
   （做）     │   教程           │   操作指南       │
              ├──────────────────┼──────────────────┤
   COGNITION  │   Explanation    │   Reference      │
   （知）     │   解释           │   参考           │
              └──────────────────┴──────────────────┘
```

| 形态 | 用户状态 | 目的 | 风格要点 |
|------|----------|------|----------|
| **Tutorial 教程** | 在学习 | 一次成功体验，建立基本能力 | 线性、安全、无分叉、老师负责 |
| **How-to 指南** | 在工作 | 完成某个真实任务 | 目标导向、可分叉、准备意外、用户负责 |
| **Reference 参考** | 在工作 | 查准确信息（字段/状态/错误/限制） | 客观、完整、可检索、少叙事 |
| **Explanation 解释** | 在学习 | 理解为什么这样设计 | 概念、权衡、心智模型 |

### 关键边界

- **Tutorial ≠ How-to 的「简单版」**。差别不是初级/高级，而是 **Study vs Work**。
- Tutorial：**消除意外**；How-to：**准备意外**。
- 混写（一边教、一边查表、一边讲原理）是文档与 Agent 路由失败的主因。

### Diátaxis 回答 / 不回答

- **回答**：体系里应有哪些类型的页面？每类服务哪种需要？边界在哪？
- **不回答**：每条命令是否要有 `# expected:`、验证几个维度、如何回滚——那是 Runbook 层。

---

## Runbook（执行层）

### 运维本义

Runbook（操作剧本）是 IT/SRE 的**标准化、可执行、可重复**流程文档：绑定触发条件，给出可复制命令与期望结果，并规定失败恢复与回滚。可半自动 / 全自动化。

### 与 Diátaxis How-to 的关系

| | Diátaxis How-to | Runbook |
|--|-----------------|---------|
| **出身** | 文档信息架构 | 运维 / SRE 实操 |
| **核心** | 帮已具备能力的人完成任务 | 在压力下一致、安全、可验证地执行 |
| **触发** | 用户自知「我要做 X」 | 常由告警/症状/状态触发，且写清「不要用」 |
| **失败路径** | 建议准备意外 | **强制**内联诊断与恢复 |
| **闭环** | 做到目标即可 | 做到 + 验过 + 能回滚 + 确认任务结束 |

> Runbook **在 Diátaxis 地图上通常落在 How-to 象限**，  
> 但它是 How-to 的**强化执行契约**（trigger / verify / recover / rollback / confirm），  
> **不是** Diátaxis 的第五个象限，也**不是**「随便一篇 How-to 换个名字」。

### 本 skill 的七动作（操作页形状）

仅对 **how-to / fused-runbook / quickstart（最短 runbook）** 强制；  
**overview / concept / reference / production** 不套完整七动作——各跟自己的模板。

| # | 动作 | 段头 | 读者/Agent 要能回答 |
|:-:|------|------|---------------------|
| 1 | Trigger | 触发条件 | 要不要启动这篇？ |
| 2 | Prepare | 准备工作 | 现在能不能跑？（可执行检查） |
| 3 | Execute (+ Decide) | 操作步骤（决策依据） | 复制什么？写操作为何选这个值？ |
| 4 | Verify | 验证 | 怎样算成功？（多维度） |
| 5 | Recover | 故障恢复 | 挂了往下滚就能修？ |
| 6 | Rollback | 清理/回滚 | 如何回到干净状态？（与 Confirm 终态正交） |
| 7 | Confirm | 收尾确认 | 整任务是否结束？（保留且完成 ≠ 删掉） |

Runbook 同时是 **Cookbook**：页内步骤由可复用 **Recipe** 组成。  
`runbook` 锚定闭环；`recipe` 锚定可组合（P9）。定义与索引见 SKILL.md 顶部与 Recipe index。

### 九原则挂点

P1–P9 每条服务至少一个 runbook 动作（或全体 enabler）。完整表见 SKILL.md First Principles。满足九条 = 仅有 Fetch→Execute 的 Agent 可无人值守完成任务。

---

## 本 skill 文档类型 ↔ Diátaxis

| skill 类型 | 模板 | 主落点 | 是否 runbook 形 |
|------------|------|--------|:---------------:|
| 概览 Overview | `overview.md` | Explanation 边缘 + 产品入口 | 否（可有轻量 Trigger） |
| 概念 Concept | `concept.md` | Explanation | 否 |
| 快速入门 Quickstart | `quickstart.md` | Tutorial **精神**（最短成功路径，非长教程） | **是**（最短七动作子集） |
| 操作指南 How-to | `how-to.md` | How-to | **是**（完整七动作；常 fused） |
| 参考 Reference | `reference.md` | Reference | 否 |
| 生产就绪 Production | `production.md` | How-to / Explanation 交叉（运维责任） | 按页：有操作则局部 runbook 化 |
| 故障排查 Troubleshooting | `troubleshooting.md` | How-to 失败侧 | 诊断路径形（非创建闭环） |

### Fused Runbook 与「分模式」不矛盾

- **目录级**：坚持 Diátaxis 分模式（别把参考糊进概念、别把教程写成 API 表）。
- **操作页级**：当单操作参数多、失败模式多、一次会话只做一个操作时，允许 **Fused Runbook**——How-to + Reference + Troubleshooting **共址一页**，换零切页与任务闭环（P4）。
- 融合条件与结构见 `patterns.md` → Fused Runbook；决策树见 `decision-tree.md`。

---

## Agent 路由层（何时读哪类）

Agent 能力模型通常是：**Fetch → 判定 → 执行 → 再判定**。缺产品默契，故需要可判定边界。

| 层 | 文档 | Agent 何时读 |
|----|------|--------------|
| **规划/选型** | Overview + Concept（Explanation） | 任务模糊、要架构/选型、要对象生命周期 |
| **最短成功路径** | Quickstart | 环境从零冷启动；证明「能跑通」 |
| **执行（主投喂面）** | How-to / **Fused Runbook** | 用户下达明确操作指令 |
| **查表** | Reference（或 fused 页内关键字段表） | 精确参数、错误码、限制 |
| **排障** | Troubleshooting 或 runbook 内 Recover | exit≠0 或状态不对 |

> Agent 较少需要「老师带路、消除意外」的长 Tutorial；**Quickstart** 才是 Agent 友好的 Study+Action 落点。  
> **Explanation** 服务规划，**不**替代执行页。

---

## 组合心智图

```text
                    Diátaxis（地图 / Pass 1）
         ┌─────────────────────────────────────┐
         │ Overview  Quickstart  Core Ops  ... │
         │     │          │          │         │
         │  Explanation Tutorial* How-to*      │
         │              (quickstart) │         │
         └───────────────────────────┼─────────┘
                                     │ 仅操作页
                                     ▼
                    Runbook 形态（执行契约 / Pass 2）
         Trigger→Prepare→Execute→Verify→Recover→Rollback→Confirm
                                     │
                           由 Recipe 拼装（可复用）
```

---

## 常见误区（一票纠正）

| 误区 | 纠正 |
|------|------|
| 「每篇文档都是 runbook」 | **操作页**是 runbook 形；概念/参考/概览跟各自模板 |
| 「Runbook = How-to 别名」 | Runbook 是 How-to 象限上的**强化执行契约**，含验证/恢复/回滚/确认 |
| 「Tutorial = 简单 How-to」 | Study vs Work，不是初级/高级 |
| 「Fused 否定 Diátaxis」 | 目录分模式；页内可共址——层级不同 |
| 「向导层 = Tutorial + Explanation 一锅」 | Agent：**Explanation 规划** + **Quickstart 最短路径** + **Runbook 执行** |
| 「有步骤就够」 | 缺 Trigger/Verify/Recover/Rollback/Confirm 任一，对 Agent 即死胡同 |
| 「Confirm = 再验一次」 | Confirm = 整任务结束且资源**保留**；Rollback = 资源**清除** |

---

## 加载指针

| 需要… | 打开 |
|-------|------|
| 读者问题 → 类型 | `decision-tree.md` |
| 操作页骨架 | `how-to.md` / `quickstart.md` |
| 融合与压力点模式 | `patterns.md` |
| 逐节门禁 | `gate.md`（仅对 runbook 形文档跑满七动作节） |
| 原则与输出约定 | `../SKILL.md` First Principles + Output Conventions |
