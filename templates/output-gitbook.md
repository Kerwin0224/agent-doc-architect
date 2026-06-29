# GitBook 输出适配层

> **仅当 Step 5 选定输出目标为 GitBook 时加载本文件。** 纯 Markdown / GitHub Pages
> 等其他目标无需本文件，直接用 SKILL.md 主流程产出的 Markdown 即可。
>
> 本文件是 GitBook 这一输出目标专属的脚手架规则、task-closure 检查与失败模式，
> 从 SKILL.md 主流程解耦而来。主流程产通用 Markdown；本文件负责把那堆 Markdown
> 包装成 GitBook 能识别的文档库。内容级别的 GitBook 特性（hints、tabs、annotated
> code blocks）由 `gitbook-compat` skill 单独审计——本文件只管结构脚手架。

## 何时用 GitBook

GitBook 适合：文档要同步到 GitBook 空间、需要侧边栏导航分组、需要旧路径重定向。
不适合：只要一堆 `.md` 给内部 wiki 或 review 用（那用纯 Markdown 默认即可，别引入
GitBook 脚手架负担）。

## 脚手架：`.gitbook.yaml`

GitBook 只读这一个配置文件。放在仓库根目录（单空间仓库）或空间配置的 Project 目录
（monorepo）。官方 spec 定义这些字段：

```yaml
root: ./docs          # 文档文件存放位置，相对 .gitbook.yaml 的位置
structure:
  readme: README.md   # 首页——必填。GitBook 用它作 landing page
  summary: SUMMARY.md # TOC 文件——可选。省略时 GitBook 从目录树推断
redirects:            # 可选：旧路径 → 新路径
  old/page: new/page.md
```

规则，对照 [官方文档](https://gitbook.com/docs/getting-started/git-sync/content-configuration) 验证：

| 规则 | 来源 |
|------|------|
| `structure` 只接受两个属性：`readme` 和 `summary` | 官方 spec: "The structure accepts two properties" |
| `readme` 必填——作文档首页 | 官方 troubleshooting: "This file is required and is used as the homepage" |
| `summary` 可选——省略时 GitBook 从目录树自动推断 TOC，首次 sync 自动创建 | 官方: "Providing a custom summary file is optional" |
| `.gitbook.yaml` 中所有路径相对 `root`（若设了 `root`） | 官方: "All other options that specify paths will be relative to this root folder" |
| `redirects` 条目：source 不加前导 `/` | 官方 troubleshooting: "do not add any leading slashes" |
| monorepo 中，`.gitbook.yaml` 放在空间配置的 Project 目录，非仓库根 | 官方 monorepo 文档 |

## 脚手架：`SUMMARY.md`

放在 `root` 下。虽可选，但从 content map 生成它能让你掌控导航——GitBook 从目录树
自动推断可能把页面排序/分组得不如预期，且可能跳过深层嵌套文件。

```markdown
# Summary

## {Section Name}
* [Page Title](relative/path.md)
    * [Child Page](relative/path/nested.md)

## {Next Section}
* [Another Page](another/path.md)
```

规则：
- 第一行精确为 `# Summary`
- 章节分组用 `## Group Name`（在侧边栏渲染为带标签的分隔条）
- 页面用 `* [Display Title](path.md)`——每级嵌套 4 空格（非 tab）
- 页面链接标题（`[Display Title]` 部分）可选——省略时 GitBook 用页面自身标题。当侧
  边栏文字需要不同于页面标题时用显式标题
- 单个 Markdown 文件不能在 SUMMARY.md 出现两次——GitBook 把每个文件映射到一个 URL
- **SUMMARY.md 一旦存在的重要事项**：GitBook sync 后，未在 SUMMARY.md 列出的文件不
  会出现在导航里，即使它们在 `root` 下存在。官方 troubleshooting 确认："your
  modified file(s) is probably not listed in your `SUMMARY.md` file" 是新文件不显示
  的原因

## 目录布局

GitBook 识别的目录结构：

```
repo/
├── .gitbook.yaml       ← 告诉 GitBook 文档在哪（仓库根）
└── docs/               ← 在 .gitbook.yaml 中配为 `root`
    ├── README.md       ← 首页——必填，必须在 git 仓库中直接创建（非通过 GitBook UI）
    ├── SUMMARY.md      ← 侧边栏导航——可选（省略时 GitBook 从目录树自动推断，首次 sync 自动创建）
    ├── quickstart/
    ├── {core-operations}/
    ├── {reference}/
    └── troubleshooting/
```

关键事实，对照 [官方文档](https://gitbook.com/docs/getting-started/git-sync/content-configuration) 验证：

- **`.gitbook.yaml` 是 GitBook 唯一读取的脚手架。** 定义 `root`（文档位置）、
  `structure.readme`（首页）、`structure.summary`（TOC 文件，可选）、`redirects`（可选）。
- **SUMMARY.md 可选但值得生成。** 没有它，GitBook 从目录树自动推断 TOC——对扁平结构
  正确，但深层嵌套不可靠（深层文件可能被跳过），且不支持自定义章节分组。从 content
  map 生成它以获得可预测的导航。
- **README.md 是首页且必填。** GitBook troubleshooting 文档指明它必须存在于配置的
  `root`，且必须在 git 仓库中直接创建（非通过 GitBook 编辑器——那会导致重复）。
- **Monorepo 细节**：monorepo 中，`.gitbook.yaml` 放在空间配置的 Project 目录，未必
  是仓库根。`root` 相对该 Project 目录解析。

## GitBook 专属 task-closure 检查

在 SKILL.md Step 8 通用 Markdown 检查之外，GitBook 目标追加这些（对照官方文档验证）：

- **SUMMARY 覆盖**：若 `SUMMARY.md` 已存在，本文档是否列在其中？GitBook 创建/sync
  SUMMARY.md 后，未引用的文件不进导航——这是"我的文件没显示"的头号原因。若
  SUMMARY.md 尚不存在，此检查延后（GitBook 自动推断）。
- **无重复引用**：SUMMARY.md 是否引用同一 `.md` 文件超过一次？单个文件只能住在一个
  URL——重复会被静默忽略。
- **交叉引用解析**：文档中每个 `[text](relative/path.md)` 链接是否指向 `root` 下存
  在的文件？GitBook change-request UI 对无法解析的链接显示断链图标。
- **README.md 是仓库创建**：首页文件（`structure.readme`）必须直接在 git 仓库中创建，
  非通过 GitBook UI。GitBook 警告不要通过编辑器创建 README——会导致重复 README 和渲
  染冲突。见 [Troubleshooting](https://gitbook.com/docs/getting-started/git-sync/troubleshooting)。

完整审计清单交给 `gitbook-compat` skill——它是权威审计。本文件只列结构脚手架检查。

## GitBook 专属失败模式

这些只在选了 GitBook 输出目标时出现：

| 症状 | 可能原因 | 修复 |
|------|----------|------|
| 文件在仓库里但 GitBook 侧边栏没有 | 未列入 SUMMARY.md（一旦它存在）或 `root` 配错 | 加入 SUMMARY.md 或验证 `.gitbook.yaml` 的 `root` 路径 |
| Git Sync 报错，找不到内容 | 缺失或无效的 `.gitbook.yaml` | 在 Step 5 生成 `.gitbook.yaml`；验证 `root` 指向已存在目录 |
| GitBook 编辑后仓库出现重复 README | README 通过 GitBook UI 创建/修改而非在 git 仓库中 | 始终在 git 仓库中直接创建 README.md |
| change-request UI 显示断链图标 | 交叉引用未解析到已存在文件 | 验证目标文件在 `root` 下解析路径存在 |
