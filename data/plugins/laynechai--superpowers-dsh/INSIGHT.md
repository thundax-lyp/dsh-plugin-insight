# Superpowers DSH

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

源码版本：[5c57d32](https://github.com/LayneChai/superpowers-dsh/tree/5c57d32ef9b15a2d8256a794c273a10d40503a21)

<!-- BEGIN META -->
[![GitHub ★ 178](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=178&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/LayneChai/superpowers-dsh) [![npm 30d 12,100](https://img.shields.io/static/v1?label=npm+30d&message=12%2C100&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/superpowers-dsh) [![最新发布 2026-11-08](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-08&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/superpowers-dsh)
<!-- END META -->

> **功能**：为 DeepSeek Harness 提供移植自 Superpowers 的规划、调试、测试驱动和协作技能。

> **亮点**：把上游技能体系通过宿主 Provider 交付，并适配资源路径及工具词汇。[Q01](#research-q01) [Q02](#research-q02)

> **主要限制**：技能是一组模型可读流程。是否遵守、是否有项目路径和审批权限，仍需另行核对。[Q02](#research-q02)

**本文目录**

- [1 插件分析](#detail-section-1)
  - [1.1 用途与适用场景](#detail-section-2)
  - [1.2 能力、流程与成本](#detail-section-3)
  - [1.3 工程亮点](#detail-section-4)
  - [1.4 主要限制](#detail-section-5)
  - [1.5 使用建议](#detail-section-6)
  - [1.6 核查说明与分析版本](#detail-section-7)
- [2 未来设计假设（未验证）](#detail-section-8)
- [3 辅助信息](#detail-section-9)
- [4 研究问题与完整回答](#detail-section-10)
  - [Q01 · 技能集通过宿主能给哪些工程任务增添东西？](#detail-section-11)
  - [Q02 · 上游 v7.0.2 的修改在哪层，DSH 适配有没有改变授权或工作目录？](#detail-section-12)
  - [Q03 · 怎样判断技能值得保留，什么情况下应该回退？](#detail-section-13)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：反复进行设计、实现和检查的 DSH 开发者希望复用工作方式及验收提醒。[Q01](#research-q01)

仓库规则和手工检查清单已有同样的职责约束。插件为特定技能提供发现和加载路径。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 技能 Provider | 发现包内技能 | 需宿主 skills 服务 |
| 技能资源定位 | 读取正文和引用文件 | 插件目录与项目目录独立 |
| 流程指导 | 提供工程任务检核与步骤 | 仍需用户实际授权和结果验收 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| DSH skills 服务和固定 bundle | 是 | 发现技能和读取正文 | 无法交付 |
| 明确的项目规则 | 对使用判断必需 | 控制实际动作 | 以用户规则为准 |
| 已获准的外部工具与工作目录 | 某些辅助流程 | 检验方案或运行脚本 | 回手工流程 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 选择 | 就实际任务选择一个技能 | 确认源与版本匹配 |
| 执行 | 独立核对目录和权限 | 有冲突暂停工具，保留已知要求 |
| 验收 | 比较实际产物和任务条件 | 按已有工程规则交付 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次 | 未测 | 理解技能选择与触发 | 可能有同名技能 |
| 持续 | 上下文或子任务开销未知 | 复核变更和上游版本 | 部分流程需额外授权 |
| 退出 | 未知 | 回归已有仓库规则 | 只保留实际生成的项目材料 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 技能加载 | 宿主 Provider 与已声明资源 | 真实模型服从程度 |
| 工作流迁移 | 工具词汇和资源定位 | 跨宿主实测结果 |
| 减少返工 | 尚有可比较设计 | 实际时间与质量 |

> **思考**：技能是一组模型可读流程。是否遵守、是否有项目路径和审批权限，仍需另行核对。[Q02](#research-q02)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：把上游技能体系通过宿主 Provider 交付，并适配资源路径及工具词汇。[Q01](#research-q01) [Q02](#research-q02)

Provider 读取、发现和加载的职责明确；新文档可按资源目录定位 helper，但宿主不会由此授予外部操作权限。[Q01](#research-q01)

<a id="detail-section-5"></a>

### 1.4 主要限制

技能是一组模型可读流程。是否遵守、是否有项目路径和审批权限，仍需另行核对。[Q02](#research-q02)

<a id="detail-section-6"></a>

### 1.5 使用建议

先在非生产任务中仅使用匹配的一项技能，按仓库规则复核实际行为。发生权限冲突时回手工流程。[Q03](#research-q03)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

有宿主技能接线和上游同步的源码证据。未实际加载、执行 helper 或复做上游比较。

- 已检查：作者 README、包清单、源码路径 lib/index.js、package.json、skills/using-superpowers/SKILL.md、skills/using-superpowers/references/dsh-tools.md、README.md、skills/brainstorming/SKILL.md 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：核查根 Provider、代表技能与版本迁移。未运行目标插件、辅助命令或宿主测试。
- 下一步：用单次有明确验收的任务比较用了同一技能前后的返工、提问和实际动作。

**分析版本**

- **仓库**：[LayneChai/superpowers-dsh](https://github.com/LayneChai/superpowers-dsh)
- **版本号**：0.5.0（[固定提交 5c57d32](https://github.com/LayneChai/superpowers-dsh/tree/5c57d32ef9b15a2d8256a794c273a10d40503a21)）
- **版本日期**：2026-12-01（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

仅在明确存在设计取舍的任务里启用相关技能，比较能否减少返工且不增加多余确认或未经授权的动作。[Q03](#research-q03)

用单次有明确验收的任务比较用了同一技能前后的返工、提问和实际动作。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .js | source | 3 | 483 | 355 | 73 | — |
| .md | source | 62 | 9364 | — | — | 58262 |
| .mjs | source | 3 | 729 | 536 | 136 | — |
| .cjs | source | 1 | 723 | 575 | 76 | — |
| .ts | source | 1 | 158 | 74 | 71 | — |

</details>

**活跃度**

Issue 活跃度数据暂未获取（查询日期：2026-12-04），可前往 [GitHub Issues](https://github.com/LayneChai/superpowers-dsh/issues) 查看。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：在 DSH 中装配上游开发技能后，实际提供哪些发现、定位和工作流增量？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 技能集通过宿主能给哪些工程任务增添东西？

**研究主题**：场景与需求、贡献与相对优势、功能与机制

#### 完整回答

使用 DSH 反复做有设计、调试和验收步骤的开发者，可将各阶段提问与检查说明封装成可复用技能。普通仓库 AGENTS.md 已可下达任务规则，插件的增长是技能发现目录和按选择交付正文。Provider 读取同包技能目录并解析候选元数据，声明可由用户或模型调用；调用时重新读文档并提供资源目录，缺文件会返回空结果。技能的流程提示仍需模型选择、接受和遵循，装上 bundle 不等于检查已按序完成。

#### 证据与依据

**依据 1 · 源码核查**：[lib/index.js:62-78](https://github.com/LayneChai/superpowers-dsh/blob/5c57d32ef9b15a2d8256a794c273a10d40503a21/lib/index.js#L62-L78)

读取并解析技能 Markdown，读取失败或取消时返回未提供结果。

<details>
<summary>查看原文（17行）</summary>

```text
async function parseSkillFile(skillFile, signal) {
  let text
  try {
    text = await readFile(skillFile, 'utf8')
  } catch {
    return undefined
  }
  if (signal?.aborted) return undefined
  const parsed = parseFrontmatter(text)
  if (parsed === null) return undefined
  return {
    name: parsed.metadata.name ?? '',
    description: parsed.metadata.description ?? '',
    whenToUse: parsed.metadata.whenToUse,
    metadata: parsed.metadata,
    content: parsed.body
  }
```

</details>

**依据 2 · 源码核查**：[lib/index.js:88-116](https://github.com/LayneChai/superpowers-dsh/blob/5c57d32ef9b15a2d8256a794c273a10d40503a21/lib/index.js#L88-L116)

扫描目录、解析候选以及宿主可信排序入口。

<details>
<summary>查看原文（29行）</summary>

```text
async function discoverCandidates(skillsRoot, signal) {
  let entries
  try {
    entries = await readdir(skillsRoot, { withFileTypes: true })
  } catch {
    return []
  }
  const candidates = []
  for (const entry of entries) {
    if (signal?.aborted) break
    if (!entry.isDirectory()) continue
    const skillDir = join(skillsRoot, entry.name)
    const skillFile = join(skillDir, 'SKILL.md')
    const parsed = await parseSkillFile(skillFile, signal)
    if (parsed === undefined) continue
    candidates.push({
      name: parsed.name,
      description: parsed.description,
      ...(parsed.whenToUse !== undefined ? { whenToUse: parsed.whenToUse } : {}),
      invocation: { modelInvocable: true, userInvocable: true },
      source: SOURCE,
      provider: name,
      rank: PACKAGED_SKILL_RANK,
      locator: skillDir,
      path: skillFile,
      ...(Object.keys(parsed.metadata).length > 0 ? { metadata: parsed.metadata } : {})
    })
  }
  return candidates
```

</details>

**依据 3 · 源码核查**：[lib/index.js:119-143](https://github.com/LayneChai/superpowers-dsh/blob/5c57d32ef9b15a2d8256a794c273a10d40503a21/lib/index.js#L119-L143)

Provider list/get 与独立 resourceBase 的具体接线。

<details>
<summary>查看原文（25行）</summary>

```text
/** Register the packaged superpowers provider on `ctx.skills`. */
function apply(ctx) {
  const skillsRoot = join(dirname(fileURLToPath(import.meta.url)), '..', 'skills')
  ctx.skills.registerProvider((control) => ({
    name,
    async list(options) {
      return discoverCandidates(skillsRoot, options.signal)
    },
    async get(candidate, options) {
      const parsed = await parseSkillFile(candidate.path, options.signal)
      if (parsed === undefined) return undefined
      return {
        name: parsed.name,
        description: parsed.description,
        ...(parsed.whenToUse !== undefined ? { whenToUse: parsed.whenToUse } : {}),
        invocation: { modelInvocable: true, userInvocable: true },
        source: SOURCE,
        provider: name,
        resourceBase: { kind: 'directory', path: candidate.locator },
        path: candidate.path,
        ...(Object.keys(parsed.metadata).length > 0 ? { metadata: parsed.metadata } : {}),
        content: parsed.content
      }
    }
  }))
```

</details>

#### 缺口

- 尚无该固定版本的实际宿主加载和同任务合格率
  **影响**：不能从发现条目推出采用成果
  **进一步探讨**：核对发现、实际加载版本和最终任务产物

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 上游 v7.0.2 的修改在哪层，DSH 适配有没有改变授权或工作目录？

**研究主题**：工程质量与复用、依赖、兼容与流程、缺陷与关键质疑

#### 完整回答

固定包清单明确同步 obra/superpowers v7.0.2，新版改动主要是上游流程文本与辅助脚本，不应将作者上游评估归作 DSH 独立收益。技能文本中要求在设计批准后开展后续步骤，也明确用户与仓库规则优先。DSH 适配提供工具名与资源定位，解决技能目录和项目工作目录相异的情况；执行辅助脚本时还需宿主开放命令和正确工作区，不能以提示词写了 Git、计划或子 Agent 就认为已有授权。入口没有另行构造审批外壳，发布包包含的脚本和技能仍须逐任务确认其适用性。

#### 证据与依据

**依据 1 · 源码核查**：[package.json:47-52](https://github.com/LayneChai/superpowers-dsh/blob/5c57d32ef9b15a2d8256a794c273a10d40503a21/package.json#L47-L52)

Bundle 和上游引用绑定于固定发布数据。

```text
  "dsh": {
    "bundle": {
      "patch": "./cordis.patch.yml"
    },
    "superpowersUpstream": "v7.0.2"
  }
```

**依据 2 · 源码核查**：[skills/using-superpowers/SKILL.md:48-68](https://github.com/LayneChai/superpowers-dsh/blob/5c57d32ef9b15a2d8256a794c273a10d40503a21/skills/using-superpowers/SKILL.md#L48-L68)

宿主适配及优先级在技能内容中体现。

<details>
<summary>查看原文（21行）</summary>

```text
## Platform Adaptation

This package is the DeepSeek Harness port. Its platform reference is
`references/dsh-tools.md`: the Claude-Code → DSH tool mapping plus the
DSH-specific mechanisms these skills rely on (`skill`, `subagent` /
`subagent_fork`, `workflow`, `goal`, and the Windows `pwsh` notes).

## Invoking skills on DSH

Call the `skill` tool with the exact skill name from the catalog before
acting on a task that names or clearly matches that skill:

- Load applicable skills FIRST, then follow their full instructions.
- Skills are addressable by bare name: `brainstorming`, `writing-plans`,
  `systematic-debugging`, `test-driven-development`, `using-git-worktrees`,
  `subagent-driven-development`, `dispatching-parallel-agents`, and the rest.
- `using-superpowers` itself is discoverable the same way.

## User Instructions

User instructions (CLAUDE.md, AGENTS.md, GEMINI.md, etc, direct requests) take precedence over skills, which in turn override default behavior. Only skip skill workflows or instructions when your human partner has explicitly told you to.
```

</details>

**依据 3 · 源码核查**：[skills/using-superpowers/references/dsh-tools.md:62-79](https://github.com/LayneChai/superpowers-dsh/blob/5c57d32ef9b15a2d8256a794c273a10d40503a21/skills/using-superpowers/references/dsh-tools.md#L62-L79)

区分可执行辅助脚本路径与项目工作目录。

<details>
<summary>查看原文（18行）</summary>

```text
executable bits, so a bare `scripts/task-brief` fails with `Permission denied`.

**Call them by absolute path, from the repository you are working in.** The
skill texts say this, and it matters more on DSH than elsewhere: a plugin's
skills live inside the plugin installation, not in your project. The five
execution helpers resolve the repository from the *current directory* (via
`git rev-parse --show-toplevel`, like `git` itself), so:

- Resolve the helper from the skill's own directory (the `resourceBase` the
  `skill` tool returns) and pass that absolute path to `bash`.
- Run it with the project as the working directory, or pass `-C DIR`.
- `cd`-ing into the plugin directory first is the failure mode these helpers now
  guard against: they would act on the plugin's own files, and outside a
  repository they stop with exit 2 rather than writing a workspace into a cache
  directory.
- A brand-new project with no commits yet needs `git init` plus a first commit
  before `task-start`/`task-brief` can work.

```

</details>

**依据 4 · 作者声明**：[README.md:263-276](https://github.com/LayneChai/superpowers-dsh/blob/5c57d32ef9b15a2d8256a794c273a10d40503a21/README.md#L263-L276)

作者引用上游提问表现与来源版本，未独立执行。

<details>
<summary>查看原文（14行）</summary>

```text
本次同步带来的上游变更（**v7.0.2**，2026-11-03；技能数仍为 15 个，文件 78 → 74）：

- **`brainstorming` 第三次调音——问得更少**（#2644）：现在的规则是「**只有当答案
  会改变要做什么、而现有信息又答不了时**才提问」；否则直接把它自己的判断作为
  「可纠正的提议」讲出来。它也不再问你流程问题（怎么写文档、文件放哪、要不要再看
  点别的、怎么给你看），这些它自己定并告诉你结果。
- **没说你为什么想要，它就第一个问这个**：开放问法，不给可选项。
- **有明确取舍时给选项＋推荐**：某个测试场景里 spec 把 Ctrl+K 给了两个功能，
  v7.0.1 每次都发现了冲突，但 8/8 次只问了句「要哪个？」；v7.0.2 在 8/8 次里都
  把选项摆出来并推荐一个。
- **从你的说话方式判断你想不想聊技术选型**；请求本身没有留下开放问题时，它的
  第一条消息就是一份简短设计供你批准。
- 上游盲测数据：无意义提问从 v7.0.1 的 41 个降到 23 个；「理由先于方案」在 33/33
  次对话中成立（改前 28/33）；批准前不动手也做到了（改前有 4 次违规）。
```

</details>

#### 缺口

- 没有实际测试所有宿主工作目录、权限以及新版 helper
  **影响**：无法将上游任务结果外推到本包环境
  **进一步探讨**：只对获准的任务读取实际技能、核对目录与宿主授权再验证

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 怎样判断技能值得保留，什么情况下应该回退？

**研究主题**：采用判断、新假设与验证、效果与总成本

#### 完整回答

仅有一个小型、允许范围清楚的任务时，可与原有仓库规则对照，用相同验收条件测试问题数量、返工、证据引用和实际权限。发现缺关键需求时技能可能帮到设计，但任务已清楚仍进行流程化澄清会增加沟通。维护中还要注意同名技能选择与版本更新、可选 helper 的兼容和模型上下文成本。若技能提示与真实授权冲突、会读取工作区外内容、或评审无法独立核对，应停止继续装配工程流程，保留原仓规则和人工验收。待验证假设是固定一个需要取舍的变更，小范围选用技能即可减少返工，若复核工时无改善或未授权动作增加则推翻。

#### 证据与依据

**依据 1 · 源码核查**：[skills/brainstorming/SKILL.md:270-281](https://github.com/LayneChai/superpowers-dsh/blob/5c57d32ef9b15a2d8256a794c273a10d40503a21/skills/brainstorming/SKILL.md#L270-L281)

说明该技能的设计批准条件。

<details>
<summary>查看原文（12行）</summary>

```text
Nothing gets built until your human partner approves the design doc:
the short one for a small change, the full one for a project.
Building includes writing product code, scaffolding, installing
dependencies, creating projects, and invoking an implementation skill.
Reading and exploring are fine.

Two exceptions. If they opted out of the questions, the skill is done
and the gate goes with it. A spike they said yes to may be built; it
stays labeled throwaway, and keeping what it produced is a new request
that comes back through this gate.

After the design doc is approved, the next step is the plan: invoke
```

</details>

**依据 2 · 源码核查**：[skills/using-superpowers/SKILL.md:14-27](https://github.com/LayneChai/superpowers-dsh/blob/5c57d32ef9b15a2d8256a794c273a10d40503a21/skills/using-superpowers/SKILL.md#L14-L27)

建议触发顺序和流程先后。

<details>
<summary>查看原文（14行）</summary>

```text
## The Rule

**Invoke relevant or requested skills BEFORE any response or action** — including clarifying questions, exploring the codebase, or checking files. If it turns out wrong for the situation, you don't have to use it.

**Before entering plan mode:** if you haven't already brainstormed, invoke the brainstorming skill first.

Then announce "Using [skill] to [purpose]" and follow the skill exactly. If it has a checklist, create a todo per item.

## Skill Priority

When multiple skills apply, process skills come first — they set the approach, then implementation skills (frontend-design, etc.) carry it out. Brainstorming and systematic-debugging are Superpowers' most common process skills, but the rule holds for any of them.

- "Let's build X" → brainstorming first, then implementation skills.
- "Fix this bug" → systematic-debugging first, then domain skills.
```

</details>

**依据 3 · 源码核查**：[lib/index.js:88-115](https://github.com/LayneChai/superpowers-dsh/blob/5c57d32ef9b15a2d8256a794c273a10d40503a21/lib/index.js#L88-L115)

候选来源及 rank 固定，须核对实际选中的版本。

<details>
<summary>查看原文（28行）</summary>

```text
async function discoverCandidates(skillsRoot, signal) {
  let entries
  try {
    entries = await readdir(skillsRoot, { withFileTypes: true })
  } catch {
    return []
  }
  const candidates = []
  for (const entry of entries) {
    if (signal?.aborted) break
    if (!entry.isDirectory()) continue
    const skillDir = join(skillsRoot, entry.name)
    const skillFile = join(skillDir, 'SKILL.md')
    const parsed = await parseSkillFile(skillFile, signal)
    if (parsed === undefined) continue
    candidates.push({
      name: parsed.name,
      description: parsed.description,
      ...(parsed.whenToUse !== undefined ? { whenToUse: parsed.whenToUse } : {}),
      invocation: { modelInvocable: true, userInvocable: true },
      source: SOURCE,
      provider: name,
      rank: PACKAGED_SKILL_RANK,
      locator: skillDir,
      path: skillFile,
      ...(Object.keys(parsed.metadata).length > 0 ? { metadata: parsed.metadata } : {})
    })
  }
```

</details>

#### 缺口

- 没有固定源与普通规则的同任务时间、权限和结果数据
  **影响**：节省返工只是尚待对照的假设
  **进一步探讨**：用现成非生产变更逐条比较批准、实际操作和验收

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)
