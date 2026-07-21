# 快速入门模板

从零到首次成功的最短路径。读者的目标是"让它跑起来，证明它成功了，清理干净。"

**Diátaxis**：Tutorial *精神*（Study + Action 的最短成功路径），**不是**多课长教程。
对 Agent 而言，Quickstart 是冷启动主入口；长 Tutorial 价值有限。见
[`diataxis-runbook.md`](diataxis-runbook.md)。

快速入门是七动作 runbook 的最短组合：Prepare（准备）→ Execute（步骤）→ Verify（验证）
→ Rollback（清理）→ Confirm（收尾），Trigger 隐含为"首次上手"。各步骤是 SKILL.md
Recipe index 中 **minimal create recipe** 的最短组合——recipe 定义见 SKILL.md 顶部。

```markdown
# {操作 + 对象}

> {一句话：读者完成本文后将拥有什么能力。}

## 准备工作

{每项准备工作必须是可检查的——一条读者可以运行来验证是否就绪的命令，而不是一句需要信任的陈述。}

- `{检查命令}` — {成功的样子}
- `{检查命令}` — {成功的样子}

## 步骤 1：{动词 + 对象}

{最多一段话。然后是命令。}

```bash
{带 <UPPER_SNAKE_CASE> 占位符的命令——不要用抽象名称}
```

预期输出：

```json
{真实的输出结构——不是伪代码，不是 "..."，而是真实字段}
```

## 步骤 2：{动词 + 对象}

{同样的模式。每个步骤是一个可直接复制的代码块。}

## 步骤 N：验证

```bash
{证明操作生效的命令}
```

{在输出中需要关注的内容——具体的字段、状态或值。}

## 清理

```bash
{删除或撤销所有创建内容的命令}
```

{一句话确认已删除的内容。}

## 收尾确认

```bash
{一条确认无残留资源的命令——通常是带 filter 的 Describe 返回空}
# expected: {TotalCount: 0 或 ResourceNotFound——证明 runbook 闭环无残留}
```

{一句话：快速入门 runbook 闭环——从零跑通、验证成功、清理干净。}

## 下一步

- [{下一篇文档}](link) — {为什么接下来读这篇}
- [{相关概念}](link) — {什么时候需要了解}
```

硬性规则：
- 3~5 个步骤。超过说明快速入门目标过大，应拆分为两个（P6）。
- 预期输出是经过验证的结构，不是抽象描述（P2）。
- 清理部分必不可少。绝不让读者留下孤立资源（P4）。
- 准备工作是可检查的，不是陈述式的。"需要 Python" → `python3 --version` 应显示 `Python 3.10+`（P1）。
- 占位符风格、`# expected:` 注释、代码块禁字符、虚构 ID、禁止内容、中文正文——
  统一遵循 SKILL.md [Output Conventions](../SKILL.md#output-conventions)，本模板不重述。
