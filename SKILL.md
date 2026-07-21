---
name: agent-doc-architect
description: >
  Design and write agent-friendly documentation for an API or CLI surface —
  directory architecture AND per-document content. Any CLI/API input → Chinese
  doc output. Dual framework: Diátaxis (what types of docs, where they live) ×
  Runbook (how an operations page executes end-to-end). Use when the user wants
  to design docs for an API/CLI (organize directory layout, write a runbook /
  operations guide / how-to, audit a doc for agent-friendliness), or mentions
  "命令行文档", "CLI 文档", "API 文档", "操作手册", "runbook", "Diátaxis",
  "diataxis", "文档分类", "文档架构", "对 Agent 友好", "tccli 操作", "aws-cli",
  "kubectl", "helm", "文档标准", "操作指南". Output target defaults to plain
  Markdown; GitBook is an optional adapter — mention "GitBook 文档" or
  "gitbook-compat" only when that target is wanted.
---

## Dual framework (load first)

Agent-friendly docs rest on **two orthogonal layers**. Full definitions, the
2×2 map, agent routing, fused-vs-split, and common misconceptions live in
[`templates/diataxis-runbook.md`](templates/diataxis-runbook.md) — load it
before Pass 1, on type-boundary disputes, or when the user asks about Diátaxis
/ runbook / agent-friendly docs. Do not redefine those concepts elsewhere.

| Layer | Framework | Answers | Unit |
|-------|-----------|---------|------|
| **Map** (Pass 1) | **Diátaxis** | Which doc types exist, which user need each serves, do not mix modes | Tutorial / How-to / Reference / Explanation on Action↔Cognition × Study↔Work |
| **Execution shape** (Pass 2 ops pages) | **Runbook** (+ **Recipe**) | How one task page is driven cold-start to done | Seven actions + reusable step units |

**One-line test**: Diátaxis routes the reader (or agent) to the right page;
Runbook makes an operations page runnable without human rescue; Recipe keeps
shared steps composable (P9).

### Scope rule — not every document is a runbook

| Document class | Shape | Templates |
|----------------|-------|-----------|
| **Operations** (how-to, fused-runbook, quickstart) | **Runbook-shaped** — full or shortest seven-action loop | `how-to.md`, `quickstart.md` |
| **Cognition / entry** (overview, concept, reference, production) | **Mode-native** — follow that template; do **not** force Trigger→…→Confirm | `overview.md`, `concept.md`, `reference.md`, `production.md`, `troubleshooting.md` |

`runbook` is the leading word for **operations** work in this skill — when you
see an ops task, reach for the closed-loop behaviour. When a step can be
factored as a reusable unit, reach for `recipe`. When choosing directory
layout or primary type, reach for **Diátaxis** via the decision tree.

### Runbook shape (operations pages only)

Design every **operations** document as a **runbook** — a self-contained
trigger→prepare→execute→verify→recover→rollback→confirm loop that a
**cold-start** reader (human or agent, arriving with zero product knowledge,
only a CLI/API in hand, no console, no product context) can follow from first
line to completed task without external lookups.

A runbook is also a **cookbook**: it is built from **recipes** — reusable,
composable step units a reader can lift and recompose rather than reinvent. A
**recipe** is the smallest self-contained step unit another document could
borrow whole: a minimal command block, a verification table, a failure-recovery
row, a prerequisite check, a closing-confirm block. Each recipe carries its
own适用边界 — the placeholders another task must swap to reuse it — so a
reader encountering a familiar stress point can 照方抓药 (reach for the recipe
by scenario) instead of rewriting. `runbook` anchors the closed executable
loop; `recipe` anchors that the steps inside it are reusable and composable.

A reader opening an **operations** doc moves through seven actions, each
mapping to one template section header (动作 = 段头, one-to-one, no phantom
actions):

1. **Trigger** — 触发条件：whether to start this runbook at all (a judgeable
   condition, not a marketing "applicable scene")
2. **Prepare** — 准备工作：readiness checks (permissions, env, quota,
   dependencies), each an executable verification command, not a trust statement
3. **Execute** — 操作步骤：the command (minimal runnable → enhanced config,
   layered); _Decide_ — 决策依据 — is the sub-action run before each write
   command inside this section (why this value over alternatives, per P3)
4. **Verify** — 验证：success (multi-dimension, not just "Running")
5. **Recover** — 故障恢复：from failure (a diagnostic path, not an error-code
   table)
6. **Rollback** — 清理/回滚：return to a clean pre-task state. **Fork by whether
   an independent delete doc exists** (project rule D67): if yes, use the
   **pointer recipe** only (link to delete doc + one `Delete*` + verify-gone) —
   **do not** restate the side-effect inventory (CBS/EIP/CLB…) in the create
   doc's cleanup section; P8 lives in the delete doc. If no independent delete
   doc, use side-effect warning → pre-check → delete → verify-deleted. Cleanup
   and Confirm are **orthogonal end-states** (gone vs kept-and-done).
7. **Confirm** — 收尾确认：the whole task is done (a closing check, not just
   per-step verify; must not be a subset of Verify)

Every paragraph of an ops page asks: _can the reader tell whether to start?
whether ready to execute? run the command? verify success? recover when it
breaks? roll back to clean state? confirm the task complete?_ A doc that closes
this loop is **runbook-shaped**.

**Relationship to Diátaxis How-to**: a runbook usually lands in the How-to
quadrant, but it is a **strengthened execution contract** (mandatory trigger,
verify, recover, rollback, confirm) — not a fifth Diátaxis mode and not a
rename of a casual how-to. **Fused Runbook** (how-to + reference +
troubleshooting co-located on one ops page) does **not** cancel Diátaxis:
directory-level mode separation still holds; page-level co-location is a P4
trade-off. See `templates/diataxis-runbook.md` and Patterns.

Every design decision traces to one of nine **first principles**, each grounded
in a user-observable behavior and each serving a runbook action (ops pages) or
an enabler for all types. The work is **evidence-driven** (P7). Operations
documents achieve **task-closure** (P4); cognition pages achieve their mode
goal (mental model / lookup / entry) and still end with a concrete next link.

Work in two sequential passes. Complete Pass 1 before starting Pass 2 — the
per-document design depends on the architecture being settled. Pass 1 is the
**Diátaxis map**; Pass 2 is **type-native fill** (runbook shape only where the
type demands it). Pass 2 covers both **designing** each document (type,
template) and **writing** it to the Output Conventions — this skill is the
single entry point for any agent-friendly documentation work, from whole-repo
scaffolding down to a single operations page.

Templates and the decision tree live in [`templates/`](templates/); load them
when the pointer fires. Concept map: [`templates/diataxis-runbook.md`](templates/diataxis-runbook.md).

## First Principles

These nine principles are the root of every design decision. On **operations**
pages each principle primarily serves a runbook action; on cognition pages they
still apply as enablers (P1, P7) or as partial checks (P2 when commands appear).
When in doubt about a structure choice, trace it back to the principle and —
for ops pages — the action it serves.

| # | Principle | Runbook action | Test |
|:--:|-----------|----------------|------|
| P1 | **Zero-Context** | All (enabler) | Can a reader with zero product knowledge understand every term without leaving the page? |
| P2 | **Executable Truth** | Execute + Verify | Has every command/code example been executed against the target system? Are outputs verified, not fabricated? |
| P3 | **Decision-Before-Action** | Execute (Decide sub-action) | Before any write command, does the document explain _why_ this choice over alternatives? Can the reader decide without guessing? |
| P4 | **Task-Closure** | Rollback + Confirm + Loop closure | Does every create/update **operations** document form a closed loop: trigger → prepare → execute → verify → recover → rollback → confirm? No dead ends. Cognition pages: concrete next link, not a fake seven-action loop. |
| P5 | **Failure-Path** | Recover | Does every operation document what failure looks like AND how to recover? Is recovery inline — scroll down, not to another page? |
| P6 | **Progressive Capability** | Execute | Are documents ordered simplest→most complex? Can the reader stop at any level and have accomplished something useful? |
| P7 | **Spec-as-Source** | All (enabler) | Do parameter names, enum values, and data shapes come from the API spec/CLI skeleton? Never from prose or memory? |
| P8 | **Contract-Transparency** | Execute (Decide) + Recover + Rollback | Does every operation disclose: cost, side effects, irreversibility, and required permissions? Is the document the contract? |
| P9 | **Composability** | Execute (cookbook) | Is each step a reusable recipe (as defined above) another document could lift and recompose? Are shared steps factored out, not copy-pasted? |

An **operations** document that satisfies all nine is **agent-friendly**: an
agent with only Fetch→Execute capabilities can complete the task without human
intervention — a runbook an agent can drive end-to-end, composed of recipes
another task can reuse. A **cognition** document is agent-friendly when it is
mode-pure (Diátaxis), zero-context (P1), and ends with a concrete next action
into the learning or ops path — not when it fakes a seven-action loop.

## Output Language

All generated documents use **Simplified Chinese (zh-CN)** for every
user-visible element; identifiers (commands, parameters, API names, error
codes, JSON keys, file paths) stay in their original language. The templates in
`templates/` already use Chinese section headers — follow them directly.

The full, authoritative language rule — what is Chinese, what stays original,
the judgement law, the boundary table, and the one-veto failure signal — lives
in [Output Conventions → Language Rule](#language-rule-p1-p7) below. This
section is the policy; that Convention is not redefined here.

## Pass 1 — Directory Architecture (Diátaxis map)

Answer: what documents should exist, in what order, and **which user need**
each serves?

Pass 1 is the **Diátaxis map layer**. Before inventing section names, load
[`templates/diataxis-runbook.md`](templates/diataxis-runbook.md) if the dual
framework is not already in context. Assign every planned page a primary
Diátaxis mode (or skill type mapped to a mode) so agents and humans can route:
planning → overview/concept; shortest success → quickstart; execute → how-to /
fused runbook; lookup → reference; fail → troubleshooting / inline Recover.

### Step 1: Surface inventory

Extract every publicly reachable operation from the API spec (OpenAPI, protobuf,
or API reference pages) or CLI `--help` output. Do not read source code unless
no spec exists — the spec _is_ the **public boundary** (P7).

For each operation, record: verb (what it does), noun (what it acts on), inputs,
outputs, and side effects (what changes in the system — P8).

**Completion criterion**: Every API endpoint or CLI command/subcommand accounted
for in a flat inventory. No operation omitted. No internal-only operation
included. Each entry has verb, noun, inputs, outputs, side effects.

### Step 2: Noun clustering

Group operations by the **noun** they act on. A noun is a user-visible resource
or concept — the thing a user thinks about when they reach for the tool. Map
each noun to the **object model**: what are the core objects, their
relationships, and their lifecycles?

Cluster these nouns into **sections** — the top-level directories. A section
answers one user question: "I need to manage X." Derive section names from user
tasks, not code package names. If a user would never say "I want to work with
the FooManager," don't create a `foo-manager/` section.

**Completion criterion**: Every operation assigned to exactly one section.
Section count between 5 and 18 — fewer means under-differentiated, more means
over-fragmented. Each section named by the user-facing noun. Object model
documented: core objects, their relationships, and lifecycles.

### Step 3: Section ordering

Order sections to match the reader's **progressive capability** (P6) and the
Diátaxis journey (study → work, entry → execute → recover):

1. **Overview** — what this thing is, who it's for, when not to use it (1–3 docs)
   — Explanation-edge / product entry; **not** a full runbook
2. **Quickstart** — shortest path from zero to first success (1–2 docs) —
   Tutorial *spirit* as a **shortest runbook** (not a long multi-lesson tutorial)
3. **Core operations** — the nouns users touch most, one section per noun —
   How-to / **fused runbook** (primary agent execution surface)
4. **Integration surfaces** — SDK, API reference, CLI reference — Reference mode
5. **Cross-cutting concerns** — auth, networking, observability, quotas, cost —
   Production / mixed; runbook-shape only where the page is operational
6. **Troubleshooting** — error codes, common failures, diagnostic commands —
   How-to failure side (or leave recovery inline on fused ops pages)

Within each section, order pages from simplest to most complex. The path from
Quickstart to Troubleshooting must form a complete **task-closure** journey
(P4) for the product: start → succeed → deepen → operate → recover. That is a
**journey** requirement, not a demand that every page on the path is itself a
seven-action runbook.

**Completion criterion**: Section order documented with a one-line rationale per
section (include Diátaxis mode or skill type). Every section has at least one
planned document. The path from Quickstart to Troubleshooting covers the full
user journey: start → succeed → deepen → operate → recover.

### Step 4: Content map

For each section, list the documents it will contain and assign each a
**document type** (see [`templates/decision-tree.md`](templates/decision-tree.md)).
Every document gets exactly one primary type — no orphan operations, no document
assigned more than one type. Record the **Diátaxis mode** (or skill-type → mode
mapping from `templates/diataxis-runbook.md`) next to each entry so the map is
routable for agents.

For CLI/API tools with rich per-operation documentation, consider the
**fused-runbook** pattern (see Patterns below): merge how-to + reference +
troubleshooting into a single document per operation, rather than splitting
across three type-specific pages. Directory-level Diátaxis separation still
holds; fusion is page-level co-location for ops sessions (P4).

As the map takes shape, mark **shared recipes** — minimal command blocks,
verification patterns, prerequisite checks, failure-recovery rows that recur
across documents (P9). A recipe that appears in two places is factored once and
referenced, not copy-pasted. Record the reuse link in the content map so Pass 2
writes it once and points to it, rather than reinventing it per document.

Optionally add a machine-readable index plan (`llms.txt` or `agent-index.json`)
listing path, type, mode, goal, and trigger hints so agents can discover pages
without full-text scan.

**Completion criterion**: A written content map: section → document list → type
assignment → Diátaxis mode. Every operation from Step 1 traces to at least one
document. Fused vs. split decision explicitly recorded with rationale. Shared
recipes across documents identified, each with a single home and reuse links.

### Step 5: Output target selection

The architecture so far is output-agnostic: it produces a directory of Markdown
documents. Where those docs _live_ — a GitBook space, a GitHub Pages site, or a
plain Markdown repo — is a separate, **optional** concern. Pick the output
target now, or defer; the per-document work in Pass 2 does not depend on it.

| Target | When to pick | Extra scaffolding |
|--------|--------------|-------------------|
| **Plain Markdown** (default) | The reader just needs the `.md` files — internal wiki, repo `docs/`, review-only | None |
| **GitBook** | The docs will sync to a GitBook space and need sidebar navigation + redirects | `.gitbook.yaml` + `SUMMARY.md` — load [`templates/output-gitbook.md`](templates/output-gitbook.md) and follow it |
| **GitHub Pages / other** | A static-site generator with its own config | That generator's config; out of scope here |

**Default is plain Markdown.** Only load the GitBook adapter when the user names
GitBook as the target — do not force `.gitbook.yaml` on a CLI/API doc set that
will never sync to GitBook. This is what keeps the skill general: any CLI/API
input → Markdown doc output works without an output-platform commitment.

**Completion criterion**: Output target recorded (or explicitly deferred to
"plain Markdown, no scaffolding"). If GitBook: `.gitbook.yaml` validates —
`root` exists, `readme` resolves from `root`, `summary` resolves from `root` (if
configured), YAML is well-formed — and `SUMMARY.md` (if generated) starts with
`# Summary` with every planned document listed once. If plain Markdown: no
scaffolding produced, criterion satisfied by the content map alone.

## Pass 2 — Per-Document Design

For each document in the content map, in priority order: quickstart first, then
core operations, then reference, then cross-cutting.

Every document produced in this pass MUST satisfy the [Output Conventions](#output-conventions)
below — the operationalization of the nine First Principles at the
sentence-and-code-block level. They govern how
placeholders, expected outputs, code blocks, and language look; templates
reference them here and never redefine them.

### Output Conventions

These conventions are how P1–P9 manifest in the actual text of a document — how
the runbook's trigger/execute/verify/recover/confirm actions hold up at copy-paste time. A
document can satisfy the nine First Principles in spirit yet still fail an
agent at execution time if these micro-norms are violated — an agent copies a
command, the placeholder syntax breaks the shell, and the task stalls. Treat
each as a hard constraint, not a recommendation. Templates and the gate point
here; do not redefine any of these elsewhere.

#### Placeholder Convention (P1, P7)

All placeholder values inside code blocks use `<UPPER_SNAKE_CASE>`:

```bash
tccli tke CreateCluster --region <REGION> --ClusterName <CLUSTER_NAME>
kubectl get pods -n <NAMESPACE>
curl https://<ENDPOINT>/api/v1/status
```

Rationale:
- **Angle brackets** make placeholders grep-able and visually distinct from
  literals in a monospace font.
- **UPPER_SNAKE_CASE** never collides with API field names, which use
  camelCase (`ClusterId`, `VpcId`) — `<CLUSTER_ID>` vs. `ClusterId` is
  unambiguous.
- **Shell-safe** — no ambiguity with shell metacharacters, unlike `{}` or `[]`.

The
cold-start audit checks against this convention; templates point here; do not redefine it
elsewhere.

**Two layers, do not confuse them.** A template file carries two kinds of
markup that look similar but live at different layers:
- **Document content placeholder** — a value the final document fills in, shown
  to end readers inside a code block. MUST be `<UPPER_SNAKE_CASE>`
  (`<CLUSTER_ID>`, `<REGION>`).
- **Template fill instruction** — a direction to the agent filling the template
  ("one sentence: who this is for"), never shown to end readers, never inside a
  code block. Uses `{中文描述}` braces. This is template meta-layer, not
  document content; the brace style is intentional and matches the agent's
  pretraining for fill-here markers.

#### Executable Output Block (P2)

Every read command (`Describe*`, `Get*`, `List*`, query) MUST be followed by,
in order:
1. A `# expected:` comment **inside the same code block** — the success signal
   in one line
2. An output block (`json` / `text`) showing the verified output structure

Write commands (`Create*`, `Modify*`, `Delete*`, apply/update) MUST be followed
by the output block showing what the command returns — the created resource's
ID, the modified fields, or the request ID — so the reader can capture the
handle the next step needs. A write command that returns only a request ID
still gets an output block; the reader needs the ID for verification and
cleanup.

Coverage target: **≥80%** of all get/describe/list/apply/create commands. Output
blocks use fictional IDs (`cls-example`, `vpc-example`, `np-example`) — never
real resource IDs (see Fictional-ID Convention).

```bash
tccli tke DescribeClusters --region <REGION> --ClusterIds '["<CLUSTER_ID>"]'
# expected: exit 0, ClusterStatus contains "Running"
```
```json
{
    "ClusterId": "cls-example",
    "ClusterStatus": "Running"
}
```

The `# expected:` comment lives **inside** the command's code block, not above
or below it, so a reader who copies only the command does not also copy a
stray comment line into their shell.

#### Placeholder Table Rule (P1, P3)

Any command with **≥2 placeholders** MUST have a placeholder table immediately
below the command block. Each row answers four questions the reader (or agent)
must not guess at:

| 占位符 | 含义 | 约束 | 获取方式 |
|--------|------|------|---------|
| `<CLUSTER_NAME>` | 集群名称 | 1-60 字符，字母开头 | 自定义 |
| `<REGION>` | 地域 | 如 `ap-guangzhou` | `tccli tke DescribeRegions` |

The `获取方式` column is the decision-before-action lever (P3): it tells the
reader exactly how to obtain the value — a concrete query command, or `自定义`
when the reader supplies it. "联系管理员" is not a valid entry.

#### Code-Block Hygiene (P2)

- **NO `[] {} |` inside command code blocks** — they break copy-paste. Optional
  parameters belong in prose, not in bracketed notation inside the command.
- **Line continuation**: `\` at end of line, 4-space indent on the next line.
  No trailing whitespace after `\` (it becomes a shell argument).
- **External reference inline**: when a command loads parameters from an
  external file (`file://...`, `@file`, heredoc, `-f config.yaml`), the
  referenced file's **full content** MUST appear in the immediately following
  code block. Never reference a file the reader cannot see — a hidden input is
  an unverifiable command (P2).
- **Parameter-count readability threshold**: when a single command's inline
  parameters grow long enough to harm copy-paste reliability or bury the
  required fields among optional ones, move the parameters into an inline
  config file (see above rule) rather than stacking ever-longer inline flags.
  Use this to keep the **Minimal** variant genuinely minimal (required fields
  only) and push bulk into the **Enhanced** variant.
- **Verify by execution**: after writing any command, the agent MUST copy it to
  a shell and run it — not eyeball it. This is the P2 contract.

#### Fictional-ID Convention (P1, P7)

All example outputs use fictional IDs, never real ones: `cls-example`,
`vpc-example`, `np-example`, `crs-example`. Real resource IDs are a security
leak AND they break the reader's ability to distinguish a placeholder from a
literal value in the output.

#### Forbidden Content (P1, P7, P8)

These five categories MUST NOT appear in generated documents:

| # | 禁止 | 原因 |
|---|------|------|
| 1 | 真实资源 ID、IP 地址、账号信息 | 泄露生产资源 |
| 2 | 验证元数据（billing 标签、DryRun、勿动他人标记） | 读者不需要，属于作者验证流程 |
| 3 | 日期、session ID、会话编号 | 验证元数据，非文档内容 |
| 4 | 截图引用（"如上图所示"） | Agent 无法读图，用文字描述或控制台链接替代 |
| 5 | `--generate-cli-skeleton` | 作者探索工具，终端用户不需要 |

#### Language Rule (P1, P7)

**铁律：正文 = 中文，命令/参数/API 名 = 原文。** 这是文档语言的单一真源；模板与
gate 指向此处，不重述。

**判定法则**（遇到下表未列的元素时用它判断，不要猜、不要默认中文化）："这段文字是给人读的叙述，还是给系统读的标识符？"

- **给人读的自然语言叙述 → 中文。** 文档标题、**段头**（section headings）、描述、说明、指引、表头、callout、占位符表的"含义/约束/获取方式"列、表格数据值与叙述标签（`是`/`否` 非 `yes`/`no`，`**可能原因**` 非 `Likely cause`）。读者靠母语零门槛理解"做什么、为什么、怎么排错"——这是"中文文档"第一性的落点。段头须与模板段头逐字一致（模板段头为中文权威）。
- **给系统读的标识符 → 原文。** 命令、参数名、枚举值、错误码、JSON key、shell 注释、文件路径、技术缩写。这些是**系统定义的契约**，改了就不对应系统、grep 不到、复制进 shell 不工作。中文化标识符 = 破坏 P2（可执行）与 P8（契约透明）。文件名与路径用小写英文（消除跨平台链接编码歧义）。

`# expected:` 用英文而非 `# 预期：`，就是这条法则的实例：它是代码块内的 shell 注释，属系统标识层，不是叙述层。下表没列也能判得出——历史上 `# 预期：` 漂移的根因，正是只查表、没用法则。

| 必须用中文 | 保留原文 |
|-----------|---------|
| 描述、说明、注释、前置指引 | 命令/代码块内容（bash/json/text） |
| 表格列头（占位符、含义、约束、获取方式、现象、诊断、根因、修复） | 参数名、API Action 名、JSON key、错误码 |
| 占位符表的"含义/约束/获取方式"列正文 | `# expected:` 注释 |
| `> **注意**` 等 Callout 文字 | 章节标题里的技术缩写（VPC、CIDR、YAML） |

**边界速查**：

| 位置 | 语言 | 示例 |
|------|:--:|------|
| 占位符表"占位符"列 | 原文 | `<CLUSTER_NAME>` |
| 占位符表"含义/约束/获取方式"列 | 中文 | 集群名称，长度 1-60 |
| 参数映射表"控制台操作"列 | 中文 | 查看集群列表 |
| 参数映射表"CLI/API 等效"列 | 原文 | `DescribeClusters` |
| 排障"现象/根因"列 | 中文 | 参数枚举错误 |
| 排障"修复"列的命令 | 原文 | `tccli tke ... --ClusterType "MANAGED_CLUSTER"` |
| 命令代码块内注释标记 | 原文 | `# expected: exit 0, ...` |
| `SUMMARY.md` 链接显示名 | 中文 | `[创建集群](tke/clusters/create.md)` |
| `SUMMARY.md` 链接路径 / 文件名 | 原文(小写) | `tke/clusters/create.md` |

**一票否决**：操作步骤下的自然段落、参数说明表内容、排障列头——出现大段
英文描述 → 不合格。

### Step 6: Type selection

Load [`templates/decision-tree.md`](templates/decision-tree.md). Route the
document through the reader's question: "What is this?" → Overview, "How do I
do X?" → How-to, "What went wrong?" → Troubleshooting, etc. The tree maps each
answer to a Diátaxis mode and an agent when-to-read hint — use both when
recording the type choice.

If the document falls between two types, pick the one closer to the reader's
task — err toward the operational. If the fused-runbook pattern applies, note
which types are being merged and why (page-level co-location; directory still
mode-separated).

**Completion criterion**: Template selected with a one-line justification that
names the Diátaxis mode (or fused modes). If fused, the rationale for merging
types is recorded.

### Step 7: Template population

Load the selected template from `templates/`. For each section in the template,
determine _what evidence_ fills it — sourced per P7 (spec or `--help`, never
source code or memory).

Apply these conventions so the output is Markdown-native (and GitBook-ready if
that target was chosen in Step 5):

- **Internal links**: use standard markdown `[text](relative/path.md)`. GitBook
  resolves these exactly as the filesystem does — no special syntax is required.
- **Headings**: use `#` (H1, page title) through `####` (H4). GitBook's sidebar
  TOC auto-renders H1 and H2. Deeper headings stay on-page. All six levels work.
- **File naming**: prefer lowercase, no spaces, `.md` extension — not because
  GitBook requires it, but because it eliminates encoding ambiguity in links
  across platforms.

Identify **gaps** — template sections that cannot be filled from the current
surface scan. Mark each gap as:
- `fillable` — can be verified by running a command or checking a spec field
- `blocked` — requires access to a running system or human confirmation

**Completion criterion** — every item below is a hard gate, not a suggestion.
The document is NOT done at Step 7 until each box is checked:

- [ ] Every template section annotated with either its evidence source or a gap
      marker — no section left blank without a marker
- [ ] All fillable gaps have a concrete verification plan

The six Output Conventions (placeholder style, executable output block,
code-block hygiene, fictional-ID, forbidden content, language rule) are NOT
re-checked here — they are tested once, by section, at the
[Step 10 gate](#step-10-verification-gate). This step owns only evidence sourcing and gap handling.

### Step 8: Task-closure check

Verify the document meets **its type's** closure bar — not a one-size-fits-all
seven-action loop. For **operations** documents (how-to, fused-runbook,
quickstart), the runbook must close its loop (P4). For **cognition** documents
(overview, concept, reference, production, standalone troubleshooting), apply
only the rows that match the type; do **not** invent fake Confirm/Rollback
sections to "pass" a runbook checklist.

| If the document... | Check |
|---|---|
| Is an operations or how-to page (incl. quickstart) | Does it open with a judgeable **trigger condition** — when to start this runbook — not a marketing "applicable scene"? (Trigger). Quickstart may treat trigger as implicit "first success path" per template. |
| Has commands or touches resources | Does the **准备** section give executable readiness checks (permissions, env, quota, dependencies), each a command + `# expected:`, not trust statements? (Prepare) |
| Creates or modifies resources | Does the **清理/回滚** section follow the **D67 fork**? With an independent delete doc: pointer recipe only (link + Delete + verify-gone), **no** side-effect inventory restated. Without: side-effect warning (named resources) → pre-check → delete → verify-deleted. End-state must be orthogonal to Confirm (gone vs kept). (Rollback) |
| Queries or reads | Does it state explicitly that the operation is read-only? |
| Explains a concept (concept / overview) | Does it end with a concrete next action into how-to or quickstart, not a summary paragraph? (mode-native closure, not runbook Confirm) |
| Is pure reference | Can the reader look up a field/error and act without narrative digression? Does it link to the ops page that uses those fields? |
| Contains commands | Does every command have an expected output block? Is the output verified (P2)? |
| Has destructive operations | Are cascading side effects warned about BEFORE the command? |
| Repeats a step found in another document | Is the shared step factored as a recipe and referenced, not copy-pasted? (P9) |
| Is operations (how-to / quickstart / fused) | Does it end with a **closing confirm** — one line + one command proving the whole task done — before "Next Steps"? (Confirm). **Not** required for concept/reference/overview. |
| Any type | Does it link to the _next_ logical document in the learning or ops path? |

Then run these Markdown-level cross-reference checks (output-target-agnostic;
GitBook adds its own in [`templates/output-gitbook.md`](templates/output-gitbook.md)
when that target is chosen):

- **Cross-reference resolve**: does every `[text](relative/path.md)` link in the
  document point to a file that exists under the doc root? A broken link is a
  dead end in the journey (ops: dead end in the runbook).
- **README.md is repo-created**: if a homepage file is needed, create it
  directly in the git repository, not through a hosted-doc editor UI — that
  causes duplicate homepage files and rendering conflicts.

**Completion criterion**: Every document passes all **applicable** checks for
its type. Failures recorded with the specific missing element, which principle
it violates, and whether the page is ops vs cognition.

### Step 9: Cold-start audit

Read the document as a **cold-start** reader (P1): someone who has never seen
this system before and has _only_ this document. For each command, code block,
or configuration example, ask: can the reader execute this without looking
anything up elsewhere?

Flag violations:
- `missing-prereq` — the reader needs something the document doesn't explain how to obtain
- `guess-required` — a parameter, flag, or value requires the reader to guess (P3 violation)
- `dead-end` — the document ends without telling the reader what to do next (P4 violation)
- `internal-leak` — the document exposes an implementation name, path, or concept (public boundary violation)
- `unverifiable-output` — a command lacks an expected output block (P2 violation)

Step 9 owns the _semantic_ violations above — the ones only a cold-start read
catches. Convention-level defects (placeholder style, `# expected:` placement,
forbidden chars, real-ID leak, missing placeholder table) are tested once at
the [Step 10 gate](#step-10-verification-gate); they are not re-flagged here.

**Completion criterion**: All flags resolved or explicitly deferred with
tracking issue. A cold-start reader can follow the document from first line to
completed task without external lookups, except for explicitly linked
prerequisites whose document _does_ provide the missing context.

### Step 10: Verification gate

Step 9 flags **violation types**; this step closes the loop with a
**section-by-section pass/fail gate**. Load
[`templates/gate.md`](templates/gate.md) and run every check listed there
that applies to the document **type**. The gate is organized by document
section (structure, prerequisites, parameters, procedure, verification,
cleanup, failure recovery, links, Output Conventions). Full seven-action
sections are mandatory for **operations** pages; cognition pages skip
ops-only sections (see gate scope banner) so nothing is falsely failed for
lacking a runbook Confirm on a reference page.

The gate operationalizes the Output Conventions and Patterns above: each
check cites the principle it enforces and the SKILL.md section that defines the
rule. Nothing in the gate redefines a convention — it only tests against the
conventions already in this file.

**Completion criterion**: Every **applicable** gate check is ✅. Any ❌ sends
the document back to the Pass 2 step that owns the failing section (Step 7
population, Step 8 task-closure, or the relevant Output Convention / Pattern),
not around it. The document is publishable only when the applicable gate is
clean.

## Patterns

These are composable design patterns — _options_, not requirements — each a way
to make an **operations** runbook hold together at a specific stress point (or,
for Fused Runbook, to co-locate modes on one ops page without abandoning
directory-level Diátaxis). Load
[`templates/patterns.md`](templates/patterns.md) when a stress point matches; the
full When/What/Structure/Trade-off for each lives there. Quick index:

- **Fused Runbook** — merge how-to + reference + troubleshooting into one page per operation, so a single-session reader never switches pages. Directory stays mode-separated; the page is co-located. (Origin: co-location + P4; see `diataxis-runbook.md`.)
- **Decision-Before-Action** — a why-this-value block before every write command with ≥2 valid choices. (Origin: P3 + P8.)
- **Minimal-Then-Enhanced** — minimal working command first, enhanced variants as labelled, distinguishable blocks. (Origin: P6.)
- **Multi-Dimension Verification** — verify N ≥ 4 dimensions, not just the status field. (Origin: P2.)
- **Two-Group Failure Recovery** — split failures by exit ≠ 0 vs exit = 0 + wrong state. (Origin: P5.)

The gate and templates reference these by name; do not redefine them elsewhere.

### Recipe index (P9)

The five Patterns above are operation-level recipes (each a labeled
composable shape for a specific stress point). Beyond them, these are the
cross-document **recipes** — the definition of _recipe_ lives at the top of
this file (a smallest self-contained step unit another document could borrow
whole); this section is its index. When a new document needs one, point to its
home rather than copy it:

- **Minimal create command** — the required-fields-only block in each how-to;
  the skeleton any "create X" recipe inherits. Boundary: swap the placeholders
  marked as the recipe's适用边界.
- **Multi-dimension verification table** — the ≥4-dimension verify block; the
  same shape serves every async operation, only the dimension rows change.
- **Two-group failure-recovery table** — the exit≠0 / exit=0 split; the
  highest-reuse recipe, lifted into any operation's recovery section.
- **Prerequisite check recipe** — the env-check + resource-check pair with
  executable `# expected:` per item; reused across every operations page.
- **Closing-confirm block** — one line + one command proving the whole task
  done; the runbook's tail recipe, reused across how-to and quickstart.

A recipe that appears in two documents is factored once: write it in its home
document, reference it elsewhere. The content map (Step 4) records each shared
recipe's home and reuse links.

## Failure Modes

Diagnose by **layer** first: map (Diátaxis) vs execution (runbook action).
Ops-page rows below assume a how-to / quickstart / fused runbook.

| Broken layer / action | Symptom | Likely cause | Fix |
|-----------------------|---------|--------------|-----|
| **Map (mode mix)** | Reader/agent cannot tell if page teaches, directs work, or looks up facts | Tutorial prose + API tables + theory in one undifferentiated dump | Split by Diátaxis mode; or fuse **only** as labelled Fused Runbook on an ops page (`diataxis-runbook.md`) |
| **Map (wrong type)** | Agent reads explanation when user asked to create a resource | Content map missing mode / agent-routing hints | Re-run decision tree; record mode + when-to-read on content map |
| **Map (fake runbook)** | Concept/reference page stuffed with empty Trigger/Confirm sections | Applied seven actions to cognition docs | Use mode-native template; seven actions only for ops types |
| **Trigger** | Reader unsure whether to start this runbook | Marketing "applicable scene" not a judgeable condition | Replace with a boolean-triggerable condition (P1, P3) |
| **Prepare** | Reader runs command, fails on missing prereq | 准备工作 is a trust statement, not an executable check | Replace each prereq with a command + `# expected:` (P1, P2) |
| **Execute (Decide)** | Reader asks "which parameter should I use?" | Missing decision-before-action (P3) | Add decision rationale before the write command |
| **Execute (Decide)** | Reader deletes production data by accident | Missing contract-transparency (P8) | Add side-effect warning before destructive commands |
| **Execute** | Reader copies command, it fails on placeholder syntax | Placeholder style drift | See [Output Conventions](#output-conventions) — uniform `<UPPER_SNAKE_CASE>` placeholders, no `[]{}` in code blocks |
| **Execute** | Parameter name in doc doesn't match API | Spec-as-source violation (P7) | Regenerate from API skeleton, never from memory |
| **Verify** | Reader's resource shows "Running" but is misconfigured | Single-dimension verification | Add multi-dimension verification table (≥4 dimensions) |
| **Recover** | Reader's command fails, they open a support ticket | Missing failure-path (P5) | Add inline diagnose→fix for that error |
| **Rollback** | Reader creates resource, can't clean it up; **or** create cleanup restates the delete doc's side-effect table after saying "see delete.md" | Missing cleanup, **or** contradictory rules (thin pointer + mandatory side-effect list) | Apply D67 fork: independent delete doc → pointer recipe only; else full side-effect → delete → verify-gone. Never both "don't copy delete.md" and a full CVM/CBS/EIP inventory in create cleanup (P4, P8) |
| **Confirm** | Document ends, reader doesn't know if task is done; **or** Confirm looks like cleanup | Missing closing confirm; **or** Confirm confused with Rollback | Confirm = resource **kept** and task closed (≥1 dimension beyond Verify). Cleanup = resource **gone**. Never merge the two (P4). Ops pages only. |
| **All (enabler)** | Document references a concept never defined | Zero-context violation (P1) | Define or link the concept at first use |
| **All (enabler)** | Agent can't discover the docs | Missing machine-readable index | Add `agent-index.json` or `llms.txt` (path, type, mode, goal, triggers) |

Output-target-specific failures (GitBook sidebar missing, `.gitbook.yaml`
invalid, duplicate README after editor edits) live in
[`templates/output-gitbook.md`](templates/output-gitbook.md) — they surface
only when that output target is chosen.
