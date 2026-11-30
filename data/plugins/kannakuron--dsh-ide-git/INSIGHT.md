# DSH IDE Git

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

源码版本：[d4871d7](https://github.com/KannaKuron/dsh-ide-git/tree/d4871d71b4ce6da7dae345a752f86604dd0c24d3)

<!-- BEGIN META -->
[![GitHub ★ 41](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=41&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/KannaKuron/dsh-ide-git) [![npm 30d 12,551](https://img.shields.io/static/v1?label=npm+30d&message=12%2C551&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-ide-git) [![最新发布 2026-11-27](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-27&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-ide-git)
<!-- END META -->

> **功能**：在 DeepSeek Harness 侧栏查看仓库、分支、提交与变更，执行 Git 操作，并可生成提交说明。

> **亮点**：[Q01](#research-q01) 和 [Q02](#research-q02) 说明侧栏如何就地读多个仓库，以及概览只取所需状态。

> **主要限制**：[Q03](#research-q03) 的仓库级调度无法约束外部操作。配对或宿主访问边界、推送结果和实际撤销都须单查。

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
  - [Q01 · Git 面板怎样接入，谁会重复用到？](#detail-section-11)
  - [Q02 · 多仓概览如何降低读取负担？](#detail-section-12)
  - [Q03 · 写入、撤销和 AI 提交文案各有什么边界？](#detail-section-13)
  - [Q04 · 开始及退出如何验收，下一步可以验证什么？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：高频在会话与 Git 之间切换的开发者，可在保留终端基线的同时先比对多仓概览。

终端和 IDE 已有状态、差异与分支操作。面板把一部分任务带进会话上下文，复杂或冲突操作仍需核对原工具。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

**能力**

| 能力 | 用途 | 条件与边界 |
|---|---|---|
| 仓库概览 | 看变更分组 | 统计可延后 |
| Git 操作 | 在确认仓库后处理变更 | 需要实际权限与独立退路 |
| AI 文案 | 草拟提交说明 | 核对代码外发、模型及输出 |

**流程与依赖**

#### 启动与依赖

| 依赖 | 是否必需 | 用途 | 缺失时 |
|---|---|---|---|
| DSH Web、侧栏与 Git | 核心能力必需 | 装配 UI 与宿主命令 | 对应界面或 Git 能力不可用 |
| LLM 与会话服务 | 生成提交说明时 | 发送变更文本 | 基本 Git 不受影响 |

#### 启动步骤

| 步骤 | 操作 | 成功判据 |
|---|---|---|
| 打开面板 | 选择测试仓库 | 路径明确、状态可对照 |
| 比较 | 与终端查看相同变更 | 分组吻合再考虑写操作 |

#### 成本

| 阶段 | 现金与资源 | 人工与时间 | 条件 |
|---|---|---|---|
| 首次 | Git 和宿主运行环境 | 核对入口与实际仓库 | 安装时间未知 |
| 持续 | 读状态开销及按需模型 | 核对写入及目标 | 总成本未量化 |
| 失败恢复 | 本地副本与备份 | 检查提交、推送或撤销各自结果 | 不能依赖所有动作可撤销 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
|---|---|---|
| 多仓概览 | 一次状态调用支持分组 | 多仓真实耗时 |
| 操作复核 | 独立写结果和撤销条件 | 实际恢复成功率 |

> **思考**：[Q03](#research-q03) 的仓库级调度无法约束外部操作。配对或宿主访问边界、推送结果和实际撤销都须单查。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01) 和 [Q02](#research-q02) 说明侧栏如何就地读多个仓库，以及概览只取所需状态。

[Q02](#research-q02) 将精简概览与完整状态分支拆开。[Q03](#research-q03) 的撤销前比较可避免部分覆盖误操作。

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q03](#research-q03) 的仓库级调度无法约束外部操作。配对或宿主访问边界、推送结果和实际撤销都须单查。

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q04](#research-q04) 先在非关键仓库用只读结果对账，有版本与权限确认后再决定是否用写功能。遇到不确定状态返回终端。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

源码确认 Git 路由、状态概览和部分撤销。实际节时、部署边界与写前确认的效果未验证。

- 已检查：作者 README、包清单、源码路径 package.json、cordis.patch.yml、src/index.js、src/client.js、README.md、src/host/read.js、CHANGELOG.md、src/host/http.js、src/host/write.js、src/host/undo.js、src/host/commit-message.js 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：只检查固定根插件的核心读写与部分撤销路径。未运行 Git 命令、模型或宿主，服务配置和完整动作集未验收。
- 下一步：测试仓库比较 Git 状态与侧栏；任何写入另行核对提交、推送和真实恢复。

**分析版本**

- **仓库**：[KannaKuron/dsh-ide-git](https://github.com/KannaKuron/dsh-ide-git)
- **版本号**：0.38.2（[固定提交 d4871d7](https://github.com/KannaKuron/dsh-ide-git/tree/d4871d71b4ce6da7dae345a752f86604dd0c24d3)）
- **版本日期**：2026-11-30（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q04](#research-q04) 的未验证设想是展示实际仓库与快照，写入前再次校对，减少操作间状态走偏。

测试仓库比较 Git 状态与侧栏；任何写入另行核对提交、推送和真实恢复。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 5 | 2162 | — | — | 77561 |
| .mjs | source | 10 | 3651 | 2929 | 512 | — |
| .js | source | 11 | 24582 | 20569 | 3330 | — |
| .mjs | test | 5 | 5254 | 3713 | 1286 | — |

</details>

**活跃度**

[![Issue 未关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/KannaKuron/dsh-ide-git/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 12](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=12&color=737b86&logo=github)](https://github.com/KannaKuron/dsh-ide-git/issues?q=is%3Aissue+created%3A2026-10-31T07%3A40%3A10.738Z..2026-11-30T07%3A40%3A10.738Z) [![近30天关闭 16](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=16&color=737b86&logo=github)](https://github.com/KannaKuron/dsh-ide-git/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-10-31T07%3A40%3A10.738Z..2026-11-30T07%3A40%3A10.738Z)



统计日期：2026-11-30。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：在 DSH 会话旁查看并操作 Git，怎样既减少切换又确保状态和实际修改一致？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · Git 面板怎样接入，谁会重复用到？

**研究主题**：场景与需求、功能与机制、依赖、兼容与流程

#### 完整回答

会在 DSH 会话里协作修改代码的开发者，可就地查看多仓库的变更，再与会话任务对应。组合补丁插入根包，宿主挂 Web 前缀，客户端注册 Better Sidebar，源码另有原生右侧标签作为可用时的备选。Web 服务属于加载依赖，模型及会话服务只影响可选提交文案。相较终端或 IDE，增量是减少查看、对话和重复定位的切换，已有 Git 工具仍能完成完整的历史和施工操作。合格结果是仓库范围、变更状态和命令行一致。

#### 证据与依据

**依据 1 · 源码核查**：[package.json:13-37](https://github.com/KannaKuron/dsh-ide-git/blob/d4871d71b4ce6da7dae345a752f86604dd0c24d3/package.json#L13-L37)

双端导出与版本约束

<details>
<summary>查看原文（25行）</summary>

```text
  "main": "src/index.js",
  "exports": {
    ".": "./src/index.js",
    "./client": "./src/client.js",
    "./package.json": "./package.json",
    "./locale/*.json": "./locale/*.json"
  },
  "engines": {
    "node": ">=24.9.0",
    "dsh": ">=0.2.2-rc.1"
  },
  "dsh": {
    "bundle": {
      "patch": "./cordis.patch.yml"
    },
    "client": {
      "inject": [
        "@deepseek-ai/dsh-client-locale",
        "@deepseek-ai/dsh-client-ui-slots",
        "@deepseek-ai/dsh-client-ui-settings",
        "@deepseek-ai/dsh-client-modules",
        "@deepseek-ai/dsh-client-ui-conversation"
      ],
      "platform": "web"
    }
```

</details>

**依据 2 · 源码核查**：[cordis.patch.yml:20-22](https://github.com/KannaKuron/dsh-ide-git/blob/d4871d71b4ce6da7dae345a752f86604dd0c24d3/cordis.patch.yml#L20-L22)

组合装入包

```text
- insert:
    - id: ide-git
      name: 'dsh-ide-git'
```

**依据 3 · 源码核查**：[src/index.js:15-35](https://github.com/KannaKuron/dsh-ide-git/blob/d4871d71b4ce6da7dae345a752f86604dd0c24d3/src/index.js#L15-L35)

路由与可选模型能力接入

<details>
<summary>查看原文（21行）</summary>

```text
export const name = 'dsh-ide-git'
export const inject = ['webServer']

export function apply(ctx) {
  ctx.effect(
    () => ctx.webServer.register({ kind: 'prefix', path: ROUTE_PREFIX, handler: handle }),
    'dsh-ide-git: /dsh-ide-git/api git routes',
  )
  /* AI commit message (issue #6). `llm` and `sessions` are injected HERE and not
     in `export const inject`: a composition without them must still load the
     whole plugin, it just answers commit-message with no-host-service. */
  if (typeof ctx.inject !== 'function') return
  ctx.inject(['llm', 'sessions'], (injected) => {
    const llm = injected.get('llm')
    const sessions = injected.get('sessions')
    if (llm === undefined || llm === null || sessions === undefined || sessions === null) return
    injected.effect(() => {
      setCommitServices({ llm: llm, sessions: sessions })
      return () => { setCommitServices(null) }
    }, 'dsh-ide-git: ai commit message')
  })
```

</details>

**依据 4 · 源码核查**：[src/client.js:21411-21428](https://github.com/KannaKuron/dsh-ide-git/blob/d4871d71b4ce6da7dae345a752f86604dd0c24d3/src/client.js#L21411-L21428)

客户端注册侧栏

<details>
<summary>查看原文（18行）</summary>

```text
        if (betterSidebar === undefined || typeof betterSidebar.registerTab !== 'function') return
        hostedByBetterSidebar = true
        takeNativeDown()
        tabCtx.effect(() => {
          const offTab = betterSidebar.registerTab({
            id: TAB_ID,
            title: () => t('title'),
            description: () => t('description'),
            icon: (size) => E(Icon, { name: 'commit', size: size === undefined ? 16 : size }),
            order: 21,
            single: true,
            component: (tabProps) => E(LocaleLive, {
              ctx: ctx,
              scope: tabProps.scope,
              t: t,
              visible: tabProps.visible,
              /* The base's own diff-tab hand-off (OpenTabSeed type 'diff').
                 Where the diff tab lands — bottom workbench vs right column —
```

</details>

**依据 5 · 作者声明**：[README.md:111-125](https://github.com/KannaKuron/dsh-ide-git/blob/d4871d71b4ce6da7dae345a752f86604dd0c24d3/README.md#L111-L125)

作者描述变更操作与概览

<details>
<summary>查看原文（15行）</summary>

```text
### 变更、暂存与提交

- **变更列表**：冲突 / 已暂存 / 更改 / 未跟踪四组，行内暂存、取消暂存、丢弃；分组头可全部暂存 / 取消暂存；点击行看 diff。
- **文件夹操作**：文件夹头右键可按目录暂存 / 取消 / 丢弃 / 复制路径；含未跟踪内容时可加入 `.gitignore`（冲突文件不参与批量丢弃）。
- **提交框**：多行提交信息，`Ctrl+Enter`（macOS `Cmd+Enter`）提交，也支持提交并推送；`--amend` 可修补上次提交。AI 写提交信息可选模型，模型选择器显示徽章。
- **文件右键**：显示差异、在右侧栏打开文件、暂存 / 取消、丢弃、复制路径、发送到对话；未跟踪文件可加入 `.gitignore`。提交详情里的文件行同样有显示差异 / 在右侧栏打开 / 发送到对话。
- **安全与撤回**：删除分支或贮藏是真删除，但会先记下对象 id，右下角提示条可撤回（一次性，30 分钟内有效），顶栏也有最近撤回入口。删除 `main` / `master` / `trunk` 要输入分支名；有未合并提交时二次确认后强制删除，撤回仍可用。破坏性确认框默认焦点在「取消」；同一仓库的写操作串行执行；仓库里有未结束的 merge / rebase / cherry-pick / revert / bisect 时，相关动作置灰并说明原因。

### 全部仓库

顶栏最左的视图按钮在「当前仓库 / 全部仓库」之间切换，默认当前仓库，选择按浏览器记住。

- 每个仓库一张卡，卡内是自己的变更列表、提交框和 diff：暂存 / 取消、丢弃（带撤回提示）、AI 写提交信息、修补、提交、提交并推送、点文件看 diff、右键菜单。所有操作只作用于该仓，不改变会话绑定的仓库。
- 概要读取并发上限 2；写操作只刷新本卡。
- 干净仓库折叠成一行「没有未提交的变更 + 打开仓库」；读取失败的卡显示原因和「重试」。
```

</details>

#### 缺口

- 宿主组合、浏览器布局未实测
  **影响**：入口可能依赖实际部署的 sidebar
  **进一步探讨**：用已许可示例仓库，比较面板和命令行状态

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 多仓概览如何降低读取负担？

**研究主题**：贡献与相对优势、功能与机制、工程质量与复用

#### 完整回答

固定版 changes 方法对选定仓库读取一次 Git 状态，解析成暂存、更改、未跟踪和冲突分组，明确暂缺统计。与单仓 summary 相比，概览不去额外查询卡片不用的分支、操作和行数数据。它减少每张卡在源码中的读取步骤，但不能从次数断言整个界面的毫秒收益；仓库体积、并行度、文件系统和刷新频率会影响结果。作者在此前版本报告了测试仓库和测量，未在本研究复跑。

#### 证据与依据

**依据 1 · 源码核查**：[src/host/read.js:23-38](https://github.com/KannaKuron/dsh-ide-git/blob/d4871d71b4ce6da7dae345a752f86604dd0c24d3/src/host/read.js#L23-L38)

单仓 summary 可分两阶段

<details>
<summary>查看原文（16行）</summary>

```text
async function summary(payload) {
  const cwd = cwdOf(payload)
  const root = await repoRootOf(cwd, payload)
  /* Two-phase changes (issue #11): with `stats: false` the two `diff
     --numstat` passes — the most expensive step once a tree holds thousands
     of changes — are skipped, `statsDeferred: true` announces that the +/-
     numbers arrive through the `stats` method instead. The rows themselves
     are complete without them; nothing is truncated. */
  const deferStats = payload.stats === false
  /* The branch chain (branch → upstream → ahead/behind) is sequential by
     necessity; everything else is independent and runs concurrently, so a
     large `status` scan no longer serialises behind five cheap calls
     (issue #11: the sum of ~ten sequential commands became the max of two
     chains). */
  const [branchInfo, statusOut, unstagedStat, stagedStat, ignored, stashCount, worktrees, operation, head, originName] = await Promise.all([
    (async () => {
```

</details>

**依据 2 · 源码核查**：[src/host/read.js:86-106](https://github.com/KannaKuron/dsh-ide-git/blob/d4871d71b4ce6da7dae345a752f86604dd0c24d3/src/host/read.js#L86-L106)

概览一次 status 与统计延后

<details>
<summary>查看原文（21行）</summary>

```text
/* Overview cards only need status rows. With an explicit repository root this
   performs one git call, without branch, operation or diffstat reads. */
async function changes(payload) {
  const cwd = cwdOf(payload)
  const root = await repoRootOf(cwd, payload)
  const statusOut = await git(root, ['status', '--porcelain=v1', '-z', '--untracked-files=all'])
  const groups = classify(parsePorcelain(statusOut))
  const emptyStats = new Map()
  return {
    cwd,
    repoRoot: root,
    changes: {
      staged: decorate(groups.staged, emptyStats),
      unstaged: decorate(groups.unstaged, emptyStats),
      untracked: decorate(groups.untracked, emptyStats),
      conflicted: decorate(groups.conflicted, emptyStats),
      ignored: [],
      ignoredTruncated: false,
    },
    statsDeferred: true,
  }
```

</details>

**依据 3 · 作者声明**：[CHANGELOG.md:18-22](https://github.com/KannaKuron/dsh-ide-git/blob/d4871d71b4ce6da7dae345a752f86604dd0c24d3/CHANGELOG.md#L18-L22)

作者历史测量与用例范围

```text
**类型**:chore(全部仓库概览读取优化,PR #40 by @BearBin1215)

- 全部仓库概览改用只读 `changes` 接口,每张卡从 9 个 git 子进程降到 1 次 `status`,省去卡片未使用的分支、上游、HEAD、stash、worktree 与进行中操作查询。PR 实测单卡 111ms→36ms,9 卡 668ms→190ms,总子进程 81→9。
- `changes` 是独立只读方法,不在写队列里;显式传入 `repoRoot` 时不再执行 `rev-parse`,直接校验并使用调用方给的绝对路径。单仓视图的 `summary` / `stats` 行为完全不变,概览卡片只读 `summary.changes`,不会额外补一次 `stats`。
- 补充变更分类、路径校验、错误响应和 Git 调用次数测试,以及概览卡片的交互回归探针(`scripts/overview-probe.mjs`);覆盖一次 `status`、与 `summary(stats:false)` 等价、混合/重命名/二进制/冲突/特殊路径、513 个未跟踪文件、detached HEAD、unborn、显式 root 优先级、信任围栏与超时。
```

#### 缺口

- 真实工作区耗时和大规模状态准确性未知
  **影响**：不应预计固定节时
  **进一步探讨**：测多个仓库打开、刷新与必要上下文读取

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 写入、撤销和 AI 提交文案各有什么边界？

**研究主题**：缺陷与关键质疑、工程质量与复用、效果与总成本

#### 完整回答

允许的路由写操作进入同仓调度队列，读取无需等待同一队列。应用层信任条件还要配合宿主访问控制。丢弃动作检查明确路径，未跟踪操作要求确认，快照无法如实复现时明确不能撤销；存在撤销记录也会检查动作后文件状态，变化时拒绝覆盖。提交并推送是两个效果，提交落盘后推送失败时本地仍有新提交。可选 AI 文案使用变更片段，并调用所选模型；需要核实代码可以发送给哪个模型服务。插件锁无法约束外部终端和其他工具，也不应把快照当作独立备份。

#### 证据与依据

**依据 1 · 源码核查**：[src/host/http.js:205-231](https://github.com/KannaKuron/dsh-ide-git/blob/d4871d71b4ce6da7dae345a752f86604dd0c24d3/src/host/http.js#L205-L231)

请求拒绝和仓库级调度

<details>
<summary>查看原文（27行）</summary>

```text
async function handle(req, res) {
  if (!isTrusted(req)) {
    sendJson(res, 403, {
      ok: false,
      error: {
        code: 'forbidden',
        message: 'forbidden: a non-loopback request must be same-origin (open this host from its own page) or come through the remote pairing proxy',
      },
    })
    return
  }
  if (req.method !== 'POST') {
    sendJson(res, 405, { ok: false, error: { code: 'method-error', message: 'POST required' } })
    return
  }
  const pathname = new URL(req.url === undefined ? '/' : req.url, 'http://dsh.internal').pathname
  const method = pathname.startsWith(ROUTE_PREFIX + '/') ? pathname.slice(ROUTE_PREFIX.length + 1) : ''
  const handler = Object.prototype.hasOwnProperty.call(METHODS, method) ? METHODS[method] : undefined
  if (handler === undefined || method.includes('/')) {
    sendJson(res, 404, { ok: false, error: { code: 'not-found', message: 'unknown method "' + method + '"' } })
    return
  }
  try {
    const payload = await readJsonBody(req)
    const data = WRITE_METHODS.has(method)
      ? await withRepoLock(lockKeyOf(payload), () => handler(payload))
      : await handler(payload)
```

</details>

**依据 2 · 源码核查**：[src/host/write.js:173-194](https://github.com/KannaKuron/dsh-ide-git/blob/d4871d71b4ce6da7dae345a752f86604dd0c24d3/src/host/write.js#L173-L194)

明确路径、确认与可用撤销记录

<details>
<summary>查看原文（22行）</summary>

```text
async function discard(payload) {
  const cwd = cwdOf(payload)
  const root = await repoRootOf(cwd, payload)
  // '.' would discard EVERYTHING in the repository in one go; the panel always
  // discards explicit paths, so the root itself is not a valid target here.
  const paths = optionalPaths(payload, 'paths').filter((entry) => entry !== '.' && entry !== './')
  if (paths.length === 0) throw badRequest('paths is required')
  const untracked = payload.untracked === true
  if (untracked && payload.confirm !== true) throw badRequest('discarding untracked files requires confirm: true')
  // A staged rename needs its source path too; the destination row alone would
  // discard the addition and leave the deletion behind.
  const targets = untracked ? paths : await renameTargetsOf(root, paths)
  // Last chance to keep the bytes: the checkout/clean below is what destroys them.
  const files = snapshotForUndo(root, targets)
  if (untracked) await git(root, ['clean', '-f', '-d', '--', ...paths])
  else await restoreTracked(root, targets)
  // A snapshot the host cannot reproduce faithfully means no handle at all — the
  // panel says so instead of showing an undo that would fail later.
  if (files === null) return { discarded: paths.length, untracked: untracked, undoBlocked: true }
  const label = paths.length === 1 ? paths[0] : paths.length + ' paths'
  const undo = pushUndo(root, { kind: 'discard', label: label, files: files, after: snapshotState(root, files) })
  return { discarded: paths.length, untracked: untracked, undo: undo }
```

</details>

**依据 3 · 源码核查**：[src/host/write.js:197-217](https://github.com/KannaKuron/dsh-ide-git/blob/d4871d71b4ce6da7dae345a752f86604dd0c24d3/src/host/write.js#L197-L217)

提交与推送效果分开

<details>
<summary>查看原文（21行）</summary>

```text
async function commit(payload) {
  const cwd = cwdOf(payload)
  const root = await repoRootOf(cwd, payload)
  const message = requireMessage(payload.message)
  const paths = (payload.paths === undefined || payload.paths === null) ? [] : optionalPaths(payload, 'paths')
  if (paths.length > 0) await git(root, ['add', '-A', '--', ...paths])
  const args = ['commit', '-m', message]
  if (payload.amend === true) args.push('--amend')
  if (payload.signoff === true) args.push('--signoff')
  const out = await git(root, args)
  const result = { output: out.trim() }
  if (payload.push === true) {
    // Commit-and-push is one gesture in the panel, so the commit is published in
    // the same request. A failed push must not hide the commit that did land.
    if (payload.confirm !== true) throw badRequest('pushing requires confirm: true')
    const pushed = await runGit(root, ['push'])
    result.pushed = pushed.code === 0
    if (pushed.code !== 0) result.pushError = (pushed.stderr.trim() || pushed.stdout.trim() || 'push failed')
  }
  return result
}
```

</details>

**依据 4 · 源码核查**：[src/host/undo.js:174-192](https://github.com/KannaKuron/dsh-ide-git/blob/d4871d71b4ce6da7dae345a752f86604dd0c24d3/src/host/undo.js#L174-L192)

撤销前检查动作后状态

<details>
<summary>查看原文（19行）</summary>

```text
  } else if (entry.kind === 'discard') {
    // Refuse to trample anything typed since the discard: every target must
    // still look exactly the way the discard left it.
    const now = snapshotState(root, entry.files)
    for (let position = 0; position < now.length; position += 1) {
      if (now[position].hash !== entry.after[position].hash) {
        throw new PanelError('undo-conflict', 'these files changed after the discard', 409)
      }
    }
    for (const file of entry.files) {
      const target = path.join(root, file.rel)
      if (file.data === null) {
        // The file was absent before the discard: absent is what we restore.
        try { unlinkSync(target) } catch { /* already gone */ }
        continue
      }
      mkdirSync(path.dirname(target), { recursive: true })
      writeFileSync(target, file.data)
    }
```

</details>

**依据 5 · 源码核查**：[src/host/commit-message.js:289-309](https://github.com/KannaKuron/dsh-ide-git/blob/d4871d71b4ce6da7dae345a752f86604dd0c24d3/src/host/commit-message.js#L289-L309)

读取变更并构造模型请求

<details>
<summary>查看原文（21行）</summary>

```text
       exactly what the repo picker exists for. */
    const repoRoot = await repoRootOf(cwd, payload)
    const scope = { cwd: cwd, repoRoot: repoRoot }
    const route = await commitRouteOf(payload)
    const sums = await summary(scope)
    const stagedPatch = sums.changes.staged.length > 0 ? (await diff(Object.assign({}, scope, { staged: true }))).patch : ''
    const input = commitInputOf(stagedPatch, (await diff(scope)).patch)
    if (input.files.length === 0) {
      if (input.dropped > 0) {
        throw new PanelError('only-ignored-changes', 'the only changes are lock files or binary files, which are not sent to the model; stage a source change first')
      }
      throw badRequest('nothing to describe: stage or edit something first')
    }
    const asked = typeof payload.prompt === 'string' ? payload.prompt : ''
    const prompt = asked.slice(0, COMMIT_MAX_PROMPT_CHARS)
    const reasoning = typeof payload.reasoningEffort === 'string' ? payload.reasoningEffort.trim() : ''
    const spoken = commitMessagesOf(input, prompt)
    const options = {
      provider: route.provider,
      model: route.model,
      system: spoken.system,
```

</details>

#### 缺口

- 真实第三方模型数据处理和跨进程竞争未验证
  **影响**：不能把锁或撤销当作共享仓库的完整恢复
  **进一步探讨**：先在副本核对只读，再验证一次受控修改并确认独立备份

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 开始及退出如何验收，下一步可以验证什么？

**研究主题**：采用判断、新假设与验证

#### 完整回答

有多个仓库且频繁要给会话提供改动上下文的人，可先在临时仓库只读比对，再决定是否启用写操作或 AI。仓库身份或变更结果不一致时退出，沿终端及既有备份核对。可检验的改进是把即将写入的仓库、分支与文件快照版本交给管理界面确认，写前重读，发生状态漂移则要求重新查看。模拟外部工具修改，比较错仓写入、拒绝率和完成用时。若重复核对未减少错误或使正常操作过度拒绝，撤回。

#### 证据与依据

**依据 1 · 源码核查**：[src/host/read.js:88-106](https://github.com/KannaKuron/dsh-ide-git/blob/d4871d71b4ce6da7dae345a752f86604dd0c24d3/src/host/read.js#L88-L106)

只读概览可作独立比对

<details>
<summary>查看原文（19行）</summary>

```text
async function changes(payload) {
  const cwd = cwdOf(payload)
  const root = await repoRootOf(cwd, payload)
  const statusOut = await git(root, ['status', '--porcelain=v1', '-z', '--untracked-files=all'])
  const groups = classify(parsePorcelain(statusOut))
  const emptyStats = new Map()
  return {
    cwd,
    repoRoot: root,
    changes: {
      staged: decorate(groups.staged, emptyStats),
      unstaged: decorate(groups.unstaged, emptyStats),
      untracked: decorate(groups.untracked, emptyStats),
      conflicted: decorate(groups.conflicted, emptyStats),
      ignored: [],
      ignoredTruncated: false,
    },
    statsDeferred: true,
  }
```

</details>

**依据 2 · 源码核查**：[src/host/undo.js:174-192](https://github.com/KannaKuron/dsh-ide-git/blob/d4871d71b4ce6da7dae345a752f86604dd0c24d3/src/host/undo.js#L174-L192)

现有状态比较可作为实验基线

<details>
<summary>查看原文（19行）</summary>

```text
  } else if (entry.kind === 'discard') {
    // Refuse to trample anything typed since the discard: every target must
    // still look exactly the way the discard left it.
    const now = snapshotState(root, entry.files)
    for (let position = 0; position < now.length; position += 1) {
      if (now[position].hash !== entry.after[position].hash) {
        throw new PanelError('undo-conflict', 'these files changed after the discard', 409)
      }
    }
    for (const file of entry.files) {
      const target = path.join(root, file.rel)
      if (file.data === null) {
        // The file was absent before the discard: absent is what we restore.
        try { unlinkSync(target) } catch { /* already gone */ }
        continue
      }
      mkdirSync(path.dirname(target), { recursive: true })
      writeFileSync(target, file.data)
    }
```

</details>

#### 缺口

- 没有同任务对照与真实宿主反馈
  **影响**：只支持小范围试用
  **进一步探讨**：在可丢弃仓库把面板和 Git 终端的状态逐项对账

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)
