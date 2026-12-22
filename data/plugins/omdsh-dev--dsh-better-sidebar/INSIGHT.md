# DSH Better Sidebar

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

源码版本：[d5582dd](https://github.com/omdsh-dev/DSH-better-sidebar/tree/d5582dd7677aea30b1147b33e96883887d6a71df)

<!-- BEGIN META -->
[![GitHub ★ 5,545](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=5%2C545&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/omdsh-dev/DSH-better-sidebar) [![npm 30d 319,100](https://img.shields.io/static/v1?label=npm+30d&message=319%2C100&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-better-sidebar) [![最新发布 2026-12-13](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-13&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-better-sidebar)
<!-- END META -->

> **功能**：为 DeepSeek Harness 提供会话侧栏和底部工作台，集中查看文件、Git 变更、任务与侧聊，并支持插件扩展标签与预览。

> **亮点**：将会话目录、文件定位和原生侧栏接到共享注册服务，并在可用时复用官方侧聊与时间线投影，减少多入口交接的组织负担。[Q01](#research-q01) [Q03](#research-q03)

> **主要限制**：连接检查、会话目录解析和文件写入版本条件承担不同职责。路径来源无法确认或涉及共享写入时，要独立确认账号权限及写入结果。[Q02](#research-q02)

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
  - [Q01 · 会话工作台相对编辑器和原生侧栏增加了什么？](#detail-section-11)
  - [Q02 · 会话路径、连接许可和写入版本各保护什么？](#detail-section-12)
  - [Q03 · 官方侧聊和增强时间线如何沿用宿主数据？](#detail-section-13)
  - [Q04 · 提交建议、扩展注册与线索交接各有哪些边界？](#detail-section-14)
  - [Q05 · 谁适合先试，如何退出？](#detail-section-15)
  - [Q06 · 可否通过可见来源降低同名文件误开？](#detail-section-16)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：频繁切换 DSH 会话的开发者可用侧栏核对当前工作树中的文件和变更，并决定是否另开侧聊。[Q01](#research-q01)

编辑器可独立查文件和 Git，原生宿主已提供侧栏、时间线和官方侧聊。插件集中这些入口，同时允许复用现有宿主数据。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 文件与变更工作台 | 同屏查看工作树文件与当前改动 | 路径解析与连接校验分别确认；共享写入需另验 |
| 可选侧聊 | 把选区草稿交给官方子会话 | 官方分支需可用的官方插件，预填不等于发送 |
| 增强时间线 | 在原页签布局中查看官方投影 | 依赖官方数据和槽位，设置可以退出覆盖 |
| 提交建议 | 基于所选改动生成候选信息 | 需要模型路由和变更，结果需人确认 |
| 线索来源 | 连接 GitHub 与飞书来源并交接提示 | 依赖连接与目标会话，外部读取未验证 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| 匹配 DSH 0.3 系列 与对应客户端服务 | 是 | 加载宿主 API 与槽位 | 改回匹配宿主或旧配置 |
| 会话与连接许可 | 文件操作必需 | 定位工作树和受理请求 | 先核对权限与来源 |
| 官方时间线或侧聊 | 对应分支才需 | 提供时间线投影和官方 fork | 关闭增强并回到主对话 |
| 模型服务 | 生成提交建议才需 | 基于改动生成候选文本 | 手写提交信息 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 准备 | 开发者使用低权限测试 profile 配匹配依赖 | 确认只有一个挂载实例 |
| 定位 | 在两个会话打开不同工作树的同名文件 | 核对路径和实际内容 |
| 交接 | 按需测试侧聊草稿和时间线切换 | 草稿未提交并能恢复原生页体 |
| 结束 | 关闭测试页体并回到原生入口 | 异常时保留测试文件供复核 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次 | 宿主资源未知 | 核对依赖、加载顺序和权限 | 宿主 组合未执行 |
| 持续 | 预览、模型及本地读取开销未测 | 核对目录、内容和建议 | 供应商费用未知 |
| 失败恢复 | 再次加载和模型重试成本未知 | 回编辑器复核文件及草稿 | 共享写入需独立检查 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 文件定位 | 按会话与工作树解析资源 | 同名误开和用时 |
| 官方界面复用 | 侧聊 fork 和时间线投影在原生位显示 | 目标宿主显示及回退完整性 |
| 提交建议 | 提交候选带当前会话调用模型，无变更时明确拒绝 | 各供应商真实路由和输出质量 |

> **思考**：连接检查、会话目录解析和文件写入版本条件承担不同职责。路径来源无法确认或涉及共享写入时，要独立确认账号权限及写入结果。[Q02](#research-q02)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：将会话目录、文件定位和原生侧栏接到共享注册服务，并在可用时复用官方侧聊与时间线投影，减少多入口交接的组织负担。[Q01](#research-q01) [Q03](#research-q03)

客户端注册项按描述符所有权注销，增强时间线覆盖可随设置退出。宿主双挂载防护依赖顺序，模型建议与实际 Git 提交是两次不同动作。[Q03](#research-q03) [Q04](#research-q04)

<a id="detail-section-5"></a>

### 1.4 主要限制

连接检查、会话目录解析和文件写入版本条件承担不同职责。路径来源无法确认或涉及共享写入时，要独立确认账号权限及写入结果。[Q02](#research-q02)

<a id="detail-section-6"></a>

### 1.5 使用建议

先在隔离的低权限 DSH profile 中做两个同名文件的只读定位，再检查侧聊草稿和关闭增强时间线后的回退；任何路径或授权无法确认时从原生 DSH 或编辑器继续。[Q05](#research-q05)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

已核对宿主文件路由、客户端注册、官方侧聊与时间线覆盖。目标宿主的运行表现、远端模型与并发保存尚未验证。

- 已检查：作者 README、包清单、源码路径 package.json、tsdown.config.ts、src/index.ts、src/client/index.tsx、src/host/routes/api-dispatch.ts、src/host/session-cwd.ts、src/host/routes/http-routes.ts、src/host/fs/fs-operations.ts、src/client/sidechat/sidechat-official.tsx、src/client/timeline/projection.ts、src/client/timeline/official-cover.tsx、src/host/git/git-suggest.ts、src/client/service.ts、cordis.patch.yml、src/clues/install-stack.ts 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：检查根组件双端、文件、官方侧聊、时间线、模型建议及线索接线。未执行安装、实际读写、分享、模型请求或外部授权。
- 下一步：用两个临时工作树的同名文件做只读对照，分开验证会话归属、侧聊预填和覆盖退出；写入和模型实验需按独立场景确认。[Q05](#research-q05) [Q06](#research-q06)

**分析版本**

- **仓库**：[omdsh-dev/DSH-better-sidebar](https://github.com/omdsh-dev/DSH-better-sidebar)
- **版本号**：0.35.1（[固定提交 d5582dd](https://github.com/omdsh-dev/DSH-better-sidebar/tree/d5582dd7677aea30b1147b33e96883887d6a71df)）
- **版本日期**：2026-12-20（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

在文件和重要辅助动作旁展示实际会话与工作树来源，可能减少切换导致的同名资源误开，需用两套会话交替任务对照。[Q06](#research-q06)

用两个临时工作树的同名文件做只读对照，分开验证会话归属、侧聊预填和覆盖退出；写入和模型实验需按独立场景确认。[Q05](#research-q05) [Q06](#research-q06)

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 206 | 15604 | — | — | 215110 |
| .mjs | source | 9 | 1113 | 850 | 209 | — |
| .js | source | 1 | 59 | 58 | 0 | — |
| .ts | source | 284 | 103924 | 75059 | 24547 | — |
| .tsx | source | 131 | 56961 | 44399 | 10581 | — |
| .ts | test | 250 | 81928 | 68500 | 9545 | — |
| .tsx | test | 148 | 60632 | 51560 | 5712 | — |
| .mjs | test | 1 | 268 | 189 | 58 | — |
| .js | example | 1 | 4 | 1 | 3 | — |
| .ts | example | 2 | 137 | 107 | 19 | — |
| .md | example | 1 | 57 | — | — | 240 |

</details>

**活跃度**

[![Issue 未关闭 139](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=139&color=737b86&logo=github)](https://github.com/omdsh-dev/DSH-better-sidebar/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 91](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=91&color=737b86&logo=github)](https://github.com/omdsh-dev/DSH-better-sidebar/issues?q=is%3Aissue+created%3A2026-11-22T03%3A19%3A54.695Z..2026-12-22T03%3A19%3A54.695Z) [![近30天关闭 87](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=87&color=737b86&logo=github)](https://github.com/omdsh-dev/DSH-better-sidebar/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-22T03%3A19%3A54.695Z..2026-12-22T03%3A19%3A54.695Z)



统计日期：2026-12-22。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：切换 DSH 会话和工作树后，开发者怎样准确核对资源与任务，并区分侧聊、提交建议与真实写入？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 会话工作台相对编辑器和原生侧栏增加了什么？

**研究主题**：场景与需求、贡献与相对优势

#### 完整回答

同时回看多个会话的开发者，需要确认一个同名文件究竟位于哪个项目或工作树，再对照该会话的文件和改动。独立编辑器已能查看文件和 Git，DSH 原生侧栏已经有宿主槽位。插件将自己的文件、变更与窗口整合进宿主槽位，并提供第三方共用的标签及预览注册服务。实际文件请求从 sessionId 出发，宿主的实时工作目录优先于会话头，固定工作树解析再决定文件定位。合格的打开结果应能确认来源及文件内容，不能以眼前标签已出现为依据。该机制可减少在会话与文件面之间反复转换，但工作树语义和当前会话归属仍需要用户确认。 若无法获取会话目录，解析还会尝试宿主默认目录、客户端目录和进程目录。读取指定仓库时会改用选定的仓库根。这些分支使同名文件的内容核对尤其重要。

#### 证据与依据

**依据 1 · 源码核查**：[package.json:15-53](https://github.com/omdsh-dev/DSH-better-sidebar/blob/d5582dd7677aea30b1147b33e96883887d6a71df/package.json#L15-L53)

声明补丁和两个入口。

<details>
<summary>查看原文（39行）</summary>

```text
  "exports": {
    ".": {
      "types": "./lib/types/index.d.ts",
      "default": "./lib/index.js"
    },
    "./client": {
      "types": "./lib/types/client/index.d.ts",
      "default": "./lib/client.js"
    },
    "./client/service": {
      "types": "./lib/types/client/service.d.ts",
      "default": "./lib/client.js"
    },
    "./clues": {
      "types": "./lib/types/clues/index.d.ts",
      "default": "./lib/clues.js"
    },
    "./src/*": "./src/*",
    "./icon": "./icon.svg",
    "./package.json": "./package.json",
    "./locale/*.json": "./locale/*.json"
  },
  "main": "lib/index.js",
  "types": "lib/types/index.d.ts",
  "dsh": {
    "bundle": {
      "patch": "./cordis.patch.yml"
    },
    "client": {
      "inject": [
        "@deepseek-ai/dsh-client-locale",
        "@deepseek-ai/dsh-client-ui-slots",
        "@deepseek-ai/dsh-client-ui-conversation",
        "@deepseek-ai/dsh-client-ui-sidebar-right",
        "@deepseek-ai/dsh-client-modules"
      ],
      "platform": "web"
    },
    "manifestVersion": 1
```

</details>

**依据 2 · 源码核查**：[tsdown.config.ts:108-113](https://github.com/omdsh-dev/DSH-better-sidebar/blob/d5582dd7677aea30b1147b33e96883887d6a71df/tsdown.config.ts#L108-L113)

客户端构建入口。

```text
 */
function clientBundle(pluginId: string, entryFile: string): UserConfig {
  return {
    entry: { client: 'src/client/index.tsx' },
    outDir: 'lib',
    format: 'cjs',
```

**依据 3 · 源码核查**：[tsdown.config.ts:415-420](https://github.com/omdsh-dev/DSH-better-sidebar/blob/d5582dd7677aea30b1147b33e96883887d6a71df/tsdown.config.ts#L415-L420)

宿主构建入口。

```text
export default [
  {
    entry: { index: 'src/index.ts' },
    outDir: 'lib',
    format: ['esm'],
    platform: 'node',
```

**依据 4 · 源码核查**：[src/index.ts:198-205](https://github.com/omdsh-dev/DSH-better-sidebar/blob/d5582dd7677aea30b1147b33e96883887d6a71df/src/index.ts#L198-L205)

注册路由。

```text
  registerSidebarRoutes({
    ctx,
    fence,
    api,
    archiveTasks,
    agentOpenRegistry,
    disposeOpenTools: settings.disposeOpenTools,
  })
```

**依据 5 · 源码核查**：[src/client/index.tsx:187-195](https://github.com/omdsh-dev/DSH-better-sidebar/blob/d5582dd7677aea30b1147b33e96883887d6a71df/src/client/index.tsx#L187-L195)

向其他插件提供 betterSidebar 服务。

```text
  // file previewers through `ctx.betterSidebar.registerTab/registerFileViewer`.
  // Published before the panel mounts so consumers injecting 'betterSidebar'
  // are ready by the time the sidebar renders.
  const service = createBetterSidebarService(sidebarStore)
  ctx.provide('betterSidebar', service)
  ctx.effect(() => service.agentCardBadges.dispose, 'dsh-better-sidebar: agent card badges')
  ctx.effect(() => registerChatMarkdownMentions(ctx), 'dsh-better-sidebar: chat Markdown mentions')
  // The shared draft-insert helpers (file tree / Tab) report refusals through
  // the plugin's ONE visible notice sink. Without this wiring they fell back
```

**依据 6 · 源码核查**：[src/client/index.tsx:275-285](https://github.com/omdsh-dev/DSH-better-sidebar/blob/d5582dd7677aea30b1147b33e96883887d6a71df/src/client/index.tsx#L275-L285)

挂载原生界面。

<details>
<summary>查看原文（11行）</summary>

```text
  ctx.effect(
    () => registerNativeSurface({
      ctx,
      store: sidebarStore,
      service,
      records: nativeRecords,
      diagnostics,
      guideCatalog: nativeGuide.catalog,
      hostTabs: nativeHostTabs.catalog,
      reportFailure: (phase, error) => { fail(`native ${phase}`, error) },
    }),
```

</details>

**依据 7 · 源码核查**：[src/host/routes/api-dispatch.ts:104-116](https://github.com/omdsh-dev/DSH-better-sidebar/blob/d5582dd7677aea30b1147b33e96883887d6a71df/src/host/routes/api-dispatch.ts#L104-L116)

会话目录再经工作树选择。

<details>
<summary>查看原文（13行）</summary>

```text
    const clientCwd = typeof record?.cwd === 'string' && record.cwd !== ''
      ? record.cwd
      : undefined
    const key = `${sessionId}\u0000${clientCwd ?? ''}`
    const pending = cwdInFlight.get(key)
    if (pending !== undefined)
      return pending
    const resolved = (async (): Promise<{ sessionId: string, cwd: string }> => ({
      sessionId,
      cwd: await activeWorktreeRootOf(ctx, sessionId, await sessionCwdOf(ctx, sessionId, clientCwd)),
    }))()
    cwdInFlight.set(key, resolved)
    try {
```

</details>

**依据 8 · 源码核查**：[src/host/session-cwd.ts:99-132](https://github.com/omdsh-dev/DSH-better-sidebar/blob/d5582dd7677aea30b1147b33e96883887d6a71df/src/host/session-cwd.ts#L99-L132)

实时、存储、默认与后备目录的次序。

<details>
<summary>查看原文（34行）</summary>

```text
export async function sessionCwdOf(ctx: Context, sessionId: string, clientCwd?: string): Promise<string> {
  const session = ctx.sessions.get(sessionId)
  // The immutable header here is the fallback, not the authority: the host's
  // committed value tracks `cd` and wins whenever it is available.
  if (session !== undefined) {
    const cwd = ctx.get('workingDirectory')?.get(session) ?? session.header.cwd
    if (cwd !== undefined && cwd !== '')
      return cwd
  }
  const stored = await storedHeaderCwdOf(ctx, sessionId)
  if (stored !== undefined) {
    // A corrupt relative cwd must be refused here: resolving it against the
    // host process cwd is exactly the "outside workspace" misclassification
    // the header read exists to avoid.
    try {
      return requireAbsolute(stored)
    }
    catch {
      throw new SidebarError('bad-request', `invalid working directory "${stored}"`)
    }
  }
  const defaultDirectory = ctx.get('workingDirectory')?.defaultDirectory
  if (defaultDirectory !== undefined && defaultDirectory !== '')
    return requireAbsolute(defaultDirectory)
  if (clientCwd !== undefined && clientCwd !== '') {
    try {
      return requireAbsolute(clientCwd)
    }
    catch {
      throw new SidebarError('bad-request', `invalid working directory "${clientCwd}"`)
    }
  }
  return process.cwd()
}
```

</details>

**依据 9 · 源码核查**：[src/host/routes/api-dispatch.ts:297-307](https://github.com/omdsh-dev/DSH-better-sidebar/blob/d5582dd7677aea30b1147b33e96883887d6a71df/src/host/routes/api-dispatch.ts#L297-L307)

使用会话或显式仓库定位并读文件。

<details>
<summary>查看原文（11行）</summary>

```text
    'fs.read': async (payload) => {
      const { cwd } = await cwdOf(payload)
      // File links are session-relative. Git callers must provide an absolute
      // path or explicitly select a repository; missing files never change base.
      const selected = selectedRepoOf(payload)
      const base = selected === undefined
        ? cwd
        : await git.repoRoot(cwd, selected)
      const path = resolveTarget(base, requireString(payload, 'path'))
      return await readText(path)
    },
```

</details>

#### 缺口

- 未实际比较同一开发者在多个工作树间使用侧栏和编辑器的切换次数。
  **影响**：可解释的增量停留在接线与工作流。
  **进一步探讨**：准备两个内容不同的同名文件，用相同任务核对最终目录和内容。

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 会话路径、连接许可和写入版本各保护什么？

**研究主题**：功能与机制、缺陷与关键质疑

#### 完整回答

会话目录解决目标相对路径和工作树选择；它并未构成工作区内文件权限边界。宿主路由声明由插件自身检查连接，拒绝时返回 403。当前文件读取确实委托路径解析后直接读取。写入路由在提供原文件 mtime 时做乐观检查；未提供有限数字时不加版本条件。写实现先核对目标最新 mtime，再为每个请求预留唯一临时文件并重命名。若两个请求都在替换前通过检查，临时文件不会混写，但后替换者仍可能覆盖先写结果。试用只在本地低权限环境做只读，真实共享文件或协作保存要另证操作系统权限和不同客户端的行为。 提供基准时间后，文件若已删除，检查也会报 409，避免保存时无声重建。

#### 证据与依据

**依据 1 · 源码核查**：[src/index.ts:60-66](https://github.com/omdsh-dev/DSH-better-sidebar/blob/d5582dd7677aea30b1147b33e96883887d6a71df/src/index.ts#L60-L66)

注入连接、会话、工具与 Web 服务。

```text
/** Services required before mounting: routes, sessions, native request admission, and tools. */
export const inject = [
  'webServer',
  'sessions',
  'connection',
  'tools',
]
```

**依据 2 · 源码核查**：[src/index.ts:98-107](https://github.com/omdsh-dev/DSH-better-sidebar/blob/d5582dd7677aea30b1147b33e96883887d6a71df/src/index.ts#L98-L107)

没有身份验证服务时检查抛错。

<details>
<summary>查看原文（10行）</summary>

```text
  ctx.inject(['connection.authentication'], (providerCtx) => {
    const connection = (providerCtx as Context).connection
    const call = connection.admit
    admit = req => admitted(call.call(connection, req))
  })
  const fence = (req: SidebarHttpRequest): boolean => {
    if (admit !== undefined)
      return admit(req)
    throw new TypeError('connection admission requires the injected authentication provider')
  }
```

</details>

**依据 3 · 源码核查**：[src/host/routes/http-routes.ts:118-130](https://github.com/omdsh-dev/DSH-better-sidebar/blob/d5582dd7677aea30b1147b33e96883887d6a71df/src/host/routes/http-routes.ts#L118-L130)

请求拒绝返回 403。

<details>
<summary>查看原文（13行）</summary>

```text
    kind: 'prefix',
    path: '/sidebar/api',
    handler: async (req, res) => {
      if (!fence(req)) {
        writeJson(res, 403, {
          ok: false,
          error: { code: 'forbidden', message: 'forbidden' },
        })
        return
      }
      if (req.method !== 'POST') {
        writeJson(res, 405, {
          ok: false,
```

</details>

**依据 4 · 源码核查**：[src/host/routes/api-dispatch.ts:286-307](https://github.com/omdsh-dev/DSH-better-sidebar/blob/d5582dd7677aea30b1147b33e96883887d6a71df/src/host/routes/api-dispatch.ts#L286-L307)

文件路径解析与读取范围。

<details>
<summary>查看原文（22行）</summary>

```text
      // separator can never match a NAME, so searchFiles routes it
      // differently: an absolute query stats its target (the same
      // any-host-path reach fs.read has had since the workspace fence came
      // off) and a relative fragment matches by path.
      const { cwd } = await cwdOf(payload)
      const record = payload as { exclude?: unknown }
      const query = requireString(payload, 'query')
      return searchFiles(cwd, query, {
        exclude: compileExcludePatterns(record.exclude, cwd),
      })
    },
    'fs.read': async (payload) => {
      const { cwd } = await cwdOf(payload)
      // File links are session-relative. Git callers must provide an absolute
      // path or explicitly select a repository; missing files never change base.
      const selected = selectedRepoOf(payload)
      const base = selected === undefined
        ? cwd
        : await git.repoRoot(cwd, selected)
      const path = resolveTarget(base, requireString(payload, 'path'))
      return await readText(path)
    },
```

</details>

**依据 5 · 源码核查**：[src/host/routes/http-routes.ts:295-315](https://github.com/omdsh-dev/DSH-better-sidebar/blob/d5582dd7677aea30b1147b33e96883887d6a71df/src/host/routes/http-routes.ts#L295-L315)

仅有限数字进入版本检查。

<details>
<summary>查看原文（21行）</summary>

```text
        }
        const cwd = await activeWorktreeRootOf(ctx, sessionId, await sessionCwdOf(ctx, sessionId, url.searchParams.get('cwd') ?? undefined))
        // Optimistic concurrency: the client sends the mtime its draft was
        // based on. Absent = no gate (a brand-new file has no baseline).
        const raw = url.searchParams.get('expectedMtimeMs')
        const parsed = raw === null
          ? Number.NaN
          : Number(raw)
        const expectedMtimeMs = Number.isFinite(parsed)
          ? parsed
          : undefined
        const content = await readTextBody(req, WRITE_BODY_GUARD_BYTES)
        const result = await writeWorkspaceText({
          cwd,
          path,
          content,
          ...(expectedMtimeMs === undefined
            ? {}
            : { expectedMtimeMs }),
        })
        writeOk(res, { ok: true, ...result })
```

</details>

**依据 6 · 源码核查**：[src/host/fs/fs-operations.ts:229-267](https://github.com/omdsh-dev/DSH-better-sidebar/blob/d5582dd7677aea30b1147b33e96883887d6a71df/src/host/fs/fs-operations.ts#L229-L267)

提供时间戳时原文件缺失也报冲突，独立临时文件随后替换。

<details>
<summary>查看原文（39行）</summary>

```text
export async function writeWorkspaceText(input: WorkspaceWriteInput): Promise<{ mtimeMs?: number }> {
  const { cwd, path, content, expectedMtimeMs } = input
  const absolute = resolveTarget(cwd, path)
  // Detect the byte encoding AND the line ending BEFORE the temp write, so the
  // save round-trips what the file already used.
  const { encoding, eol } = await fileFormatOf(absolute)
  if (expectedMtimeMs !== undefined) {
    const current = await stat(absolute).then(info => info.mtimeMs).catch(() => undefined)
    // A NUMERIC baseline can only come from a successful read of a file that
    // existed, so "no stat" is not "nothing to compare" — it means the path was
    // removed (or renamed away) while the draft was open. Reading that as "no
    // gate" wrote the draft back over the user's own deletion and re-created
    // the file (and its parent directory) with no prompt. Creating a file is a
    // different intent with its own entry points (`fs.createFile`, the upload
    // writer), so refusing here costs nothing.
    if (current !== expectedMtimeMs) {
      const why = current === undefined
        ? `no longer exists on disk (expected mtime ${expectedMtimeMs})`
        : `changed on disk since it was loaded (expected mtime ${expectedMtimeMs}, found ${current})`
      throw new SidebarError('fs-conflict', `"${absolute}" ${why}`, 409)
    }
  }
  // Per-request temp name (same pattern as writeWorkspaceUpload): a
  // pid-suffixed name is shared by every concurrent save to the same path,
  // letting two writers interleave into one temp file — and the failure-path
  // rm could delete the other writer's in-flight temp.
  const tmp = join(dirname(absolute), `.${basename(absolute)}.dsh-sidebar-tmp-${randomUUID()}.tmp`)
  try {
    await mkdir(dirname(absolute), { recursive: true })
    await writeFile(tmp, encodeText(restoreEol(content, eol), encoding), { flag: 'wx' })
    await rename(tmp, absolute)
  }
  catch (error) {
    await rm(tmp, { force: true }).catch(() => {})
    throw new SidebarError('fs-error', `cannot write "${absolute}": ${error instanceof Error
      ? error.message
      : String(error)}`, 400)
  }
  invalidateDirectoryCache(dirname(absolute))
```

</details>

#### 缺口

- 未在目标宿主核对身份配置，也没有两个客户端并发保存的实际结果。
  **影响**：无法给共享工作区提供隔离和覆盖保证。
  **进一步探讨**：用低权限测试账号及两个临时文件核对允许范围，再用合成并发保存检查覆盖。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 官方侧聊和增强时间线如何沿用宿主数据？

**研究主题**：功能与机制、依赖、兼容与流程

#### 完整回答

从选区启动侧聊时，入口统一转向官方侧聊。它通过宿主 fork 创建子会话，再预填草稿、打开右栏。如果右栏接口缺失，打开过程直接报错。若宿主已创建子会话却未能挂接工作区，代码仍可使用返回的子会话 ID 预填草稿。因此看到草稿时还需核对目录与挂载结果，不能推断已发送。时间线覆盖使用官方页签标识，依赖会话投影，槽位没有数据时还能从绑定或已发布值获取。用户关闭接管时释放覆盖，能否恢复原视图仍取决于官方组件。

#### 证据与依据

**依据 1 · 源码核查**：[src/client/index.tsx:292-311](https://github.com/omdsh-dev/DSH-better-sidebar/blob/d5582dd7677aea30b1147b33e96883887d6a71df/src/client/index.tsx#L292-L311)

注册侧聊和时间线界面。

<details>
<summary>查看原文（20行）</summary>

```text
  // Cover the OFFICIAL side-conversation tab's content area (the public
  // `sidechat.conversation` slot). `inject` waits for the declaration, so this
  // stays inert on deployments without the official plugin.
  ctx.effect(
    () => registerOfficialSidechatCover(ctx),
    'dsh-better-sidebar: official side-chat cover',
  )
  // The side-conversation menu in the host composer's tool row: new /
  // switch / save, rebuilt on `sessions.fork` and the `sideConversations`
  // projection (see sidechat-header.tsx). Inert on every other Session.
  ctx.effect(
    () => registerSidechatComposerMenu(ctx),
    'dsh-better-sidebar: side-chat composer menu',
  )
  // Cover the OFFICIAL Timeline tab's body (`sidebar.right.pane.tab` keyed at
  // `@deepseek-ai/dsh-timeline`, priority -1) when enabled in settings.
  ctx.effect(
    () => registerOfficialTimelineCover(ctx, sidebarStore),
    'dsh-better-sidebar: official timeline cover',
  )
```

</details>

**依据 2 · 源码核查**：[src/client/sidechat/sidechat-official.tsx:296-310](https://github.com/omdsh-dev/DSH-better-sidebar/blob/d5582dd7677aea30b1147b33e96883887d6a71df/src/client/sidechat/sidechat-official.tsx#L296-L310)

草稿入口调用官方侧聊。

<details>
<summary>查看原文（15行）</summary>

```text
 * Start a side conversation for a draft-bearing entry point (selection, clue,
 * rewrite, the hub's new button).
 *
 * There is ONE backend now: the official plugin's `sidechat.fork`. A
 * deployment without that plugin has no side conversations at all, and the
 * entry point's caller (the hub) offers the install action instead of falling
 * back to the retired subagent engine.
 * @param ctx - the client context.
 * @param sessionId - the conversation the entry point saw on screen.
 * @param text - the draft to pre-fill (empty opens an empty side chat).
 * @returns the forked child id.
 */
export async function startSideConversation(ctx: Context, sessionId: string, text: string): Promise<string | undefined> {
  return openOfficialSidechat(ctx, sidechatSourceOf(ctx, sessionId), text)
}
```

</details>

**依据 3 · 源码核查**：[src/client/sidechat/sidechat-official.tsx:240-265](https://github.com/omdsh-dev/DSH-better-sidebar/blob/d5582dd7677aea30b1147b33e96883887d6a71df/src/client/sidechat/sidechat-official.tsx#L240-L265)

分支处理挂接失败、草稿预填与打开。

<details>
<summary>查看原文（26行）</summary>

```text
  const forked = await remote.fork({ sessionId })
  if (!forked.ok) {
    const partial = forked.error.details?.sessionId
    if (forked.error.code === 'session/workspace-attach-failed' && partial !== undefined) {
      // Published child whose Workspace attachment failed: still return it.
      seedOfficialDraft(ctx, partial, draft)
      return partial
    }
    throw new Error(forked.error.code ?? 'sidechat/fork failed')
  }
  const childId = forked.value.sessionId
  seedOfficialDraft(ctx, childId, draft)
  return childId
}

export async function openOfficialSidechat(ctx: Context, sessionId: string, draft = ''): Promise<string> {
  const right = ctx.get('sidebarRight') as unknown as OfficialSidebarRight | undefined
  if (right?.openResourceIn === undefined) {
    throw new Error(OFFICIAL_SIDECHAT_API_UNAVAILABLE)
  }
  const childId = await forkOfficialSidechat(ctx, sessionId, draft)
  const mounted = right.mounted?.getSnapshot()
  const main = mounted !== undefined && mounted !== ''
    ? mounted
    : sessionId
  right.openResourceIn(main, officialSidechatAddress(childId))
```

</details>

**依据 4 · 源码核查**：[src/client/timeline/projection.ts:74-108](https://github.com/omdsh-dev/DSH-better-sidebar/blob/d5582dd7677aea30b1147b33e96883887d6a71df/src/client/timeline/projection.ts#L74-L108)

从会话读取投影及后备数据。

<details>
<summary>查看原文（35行）</summary>

```text
 * Subscribe to one session's `timeline` projection.
 * Uses the host slot's `hostView` when passed by `useProjection('timeline')`,
 * falling back to `sessions.binding(sessionId)` and `sessions.list` published values.
 */
export function useTimelineView(
  ctx: Context,
  sessionId: string,
  hostView?: unknown,
): { view: TimelineView | null, available: boolean } {
  const list = ctx.sessions.list
  const listSnapshot = useSyncExternalStore(
    useCallback((listener: () => void) => list.subscribe(listener), [list]),
    useCallback(() => list.getSnapshot(), [list]),
  )
  const face = useMemo(
    () => (hostView !== undefined
      ? undefined
      : timelineFaceOf(ctx, sessionId)),
    [ctx, sessionId, hostView, listSnapshot],
  )
  const subscribe = useCallback(
    (listener: () => void) => (face === undefined
      ? () => {}
      : face.subscribe(listener)),
    [face],
  )
  const getSnapshot = useCallback(() => (face === undefined
    ? undefined
    : face.getSnapshot()), [face])
  const live = useSyncExternalStore(subscribe, getSnapshot)
  const published = (listSnapshot as unknown as ListProjections).projectionsBySession?.[sessionId]?.values?.timeline
  const raw = hostView ?? live ?? published
  const view = useMemo(() => parseTimelineView(raw), [raw])
  return { view, available: raw !== undefined || officialTimelineInstalled(ctx) }
}
```

</details>

**依据 5 · 源码核查**：[src/client/timeline/official-cover.tsx:90-108](https://github.com/omdsh-dev/DSH-better-sidebar/blob/d5582dd7677aea30b1147b33e96883887d6a71df/src/client/timeline/official-cover.tsx#L90-L108)

槽位注册失败会记录错误。

<details>
<summary>查看原文（19行）</summary>

```text
export function registerOfficialTimelineCover(ctx: Context, store: SidebarStore): () => void {
  const viewStore = createTimelineViewStore()
  let disposeSlot: (() => void) | undefined

  const mountSlot = (): void => {
    if (disposeSlot !== undefined)
      return
    try {
      disposeSlot = ctx.slots.inject('sidebar.right.pane.tab', () => ctx.slots.register({
        name: 'sidebar.right.pane.tab',
        key: OFFICIAL_TIMELINE_PLUGIN_ID,
        priority: -1,
        inject: (sessionId: string) => ({ ctx, store, sessionId, viewStore }),
      }, OfficialTimelineCover))
    }
    catch (error) {
      console.error('[dsh-better-sidebar] official timeline cover registration failed:', error)
      disposeSlot = undefined
    }
```

</details>

**依据 6 · 源码核查**：[src/client/timeline/official-cover.tsx:111-136](https://github.com/omdsh-dev/DSH-better-sidebar/blob/d5582dd7677aea30b1147b33e96883887d6a71df/src/client/timeline/official-cover.tsx#L111-L136)

设置切换决定挂载或释放。

<details>
<summary>查看原文（26行）</summary>

```text
  const unmountSlot = (): void => {
    const dispose = disposeSlot
    disposeSlot = undefined
    if (dispose === undefined)
      return
    try {
      dispose()
    }
    catch (error) {
      console.error('[dsh-better-sidebar] official timeline cover release failed:', error)
    }
  }

  const sync = (enabled: boolean): void => {
    if (enabled)
      mountSlot()
    else unmountSlot()
  }

  sync(timelineTakeoverOf(store.getSnapshot().prefs))
  const unsub = subscribeTakeover(store, sync)

  return () => {
    unsub()
    unmountSlot()
  }
```

</details>

#### 缺口

- 未在匹配宿主运行官方侧聊和时间线组合。
  **影响**：不能确认替换优先级在实际组合中符合作者描述。
  **进一步探讨**：在隔离会话核查工作区挂接失败后的草稿归属、投影与退出。

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 提交建议、扩展注册与线索交接各有哪些边界？

**研究主题**：工程质量与复用、缺陷与关键质疑

#### 完整回答

生成提交消息先选择固定模型路由、会话路由或宿主默认路由；无路由或无变更时明确失败。根据暂存、未暂存或仅未跟踪文件组建提示，截断差异，并把 sessionId 随宿主 LLM 流式请求传递；这针对依赖会话路由元数据的供应商。流只返回建议及模型信息，没有在该请求提交 Git。这意味着生成会把选中的改动摘要交给配置的模型。客户端标签和预览器注册拒绝重复 ID，释放只删仍归属自身的描述符；平台聚合包若已先挂载，官方补丁才看到冲突并退让。两层保护各自有作用，改变顺序仍可能影响宿主路由重复注册。 宿主还注册 GitHub 和飞书的线索依赖及连接，客户端配套注册来源。线索操作可将提示交给目标会话并返回会话标识。这一交接不证明外部授权、内容读取或模型任务成功。可借鉴按描述符释放资源的策略，移植时需适配宿主生命周期和连接权限。

#### 证据与依据

**依据 1 · 源码核查**：[src/host/routes/api-dispatch.ts:574-602](https://github.com/omdsh-dev/DSH-better-sidebar/blob/d5582dd7677aea30b1147b33e96883887d6a71df/src/host/routes/api-dispatch.ts#L574-L602)

选路、差异取舍及候选返回。

<details>
<summary>查看原文（29行）</summary>

```text
    'git.suggest-message': async (payload) => {
      const { cwd, sessionId } = await gitCwdOf(payload)
      const repoRoot = selectedRepoOf(payload)
      const language = normalizeLanguage((payload as { language?: unknown }).language)
      // Pinned first, then the conversation's own route, then the harness
      // default: a session that has not sent its first message has no
      // `request/header` yet, but the default selection is still usable.
      const route = pinnedCommitRouteOf(getSettings)
        ?? conversationModelRoute(ctx, sessionId)
        ?? defaultModelRoute(ctx)
      if (route === undefined) {
        throw new SidebarError('git-suggest-error', 'cannot resolve a model route for this conversation', 503)
      }
      const status = await git.status(cwd, repoRoot)
      const staged = status.entries.filter(entry => entry.xy[0] !== ' ' && entry.xy[0] !== '?')
      const untracked = status.entries.filter(entry => entry.xy === '??')
      const unstaged = status.entries.filter(entry => entry.xy !== '??' && entry.xy[1] !== ' ' && entry.xy[1] !== '?')
      if (staged.length === 0 && unstaged.length === 0 && untracked.length === 0) {
        throw new SidebarError('git-suggest-empty', 'no pending changes', 400)
      }
      const focus = staged.length > 0
        ? { diff: await git.diff(cwd, undefined, true, repoRoot), files: staged }
        : unstaged.length > 0
          ? { diff: await git.diff(cwd, undefined, false, repoRoot), files: unstaged }
          : { diff: '', files: untracked }
      const prompt = buildCommitPrompt(language, focus.files.map(entry => entry.path), truncateDiff(focus.diff))
      const message = await streamCommitMessage(ctx, route, sessionId, prompt.system, prompt.user)
      return { message, provider: route.provider, model: route.model }
    },
```

</details>

**依据 2 · 源码核查**：[src/host/git/git-suggest.ts:218-234](https://github.com/omdsh-dev/DSH-better-sidebar/blob/d5582dd7677aea30b1147b33e96883887d6a71df/src/host/git/git-suggest.ts#L218-L234)

流式调用携带会话标识。

<details>
<summary>查看原文（17行）</summary>

```text
  const effort = await commitReasoningEffort(llm, route)
  const assembler = new BlockAssembler()
  try {
    for await (const chunk of llm.stream({
      provider: route.provider,
      model: route.model,
      // Branded at the type level only: the route already carries the plain
      // session id string the request arrived with.
      sessionId: sessionId as GenerateOptions['sessionId'],
      messages: [
        createUserMessage({
          content: [
            { type: 'text', text: user },
          ],
          // The plugin's producer-owned source kind (0.1.7 removed the shared
          // `plugin` catch-all): see LLM_REQUEST_SOURCE_KIND.
          source: { kind: LLM_REQUEST_SOURCE_KIND, form: 'catalog' },
```

</details>

**依据 3 · 源码核查**：[src/client/service.ts:1455-1480](https://github.com/omdsh-dev/DSH-better-sidebar/blob/d5582dd7677aea30b1147b33e96883887d6a71df/src/client/service.ts#L1455-L1480)

重复项与释放所有权检查。

<details>
<summary>查看原文（26行）</summary>

```text
  const registerTab = (descriptor: TabDescriptor): (() => void) => {
    if (tabs.has(descriptor.id)) {
      throw new Error(`[dsh-better-sidebar] tab type "${descriptor.id}" already registered`)
    }
    tabs.set(descriptor.id, descriptor)
    notify()
    return () => {
      if (tabs.get(descriptor.id) === descriptor) {
        tabs.delete(descriptor.id)
        notify()
      }
    }
  }

  const registerFileViewer = (descriptor: FileViewerDescriptor): (() => void) => {
    if (viewers.has(descriptor.id)) {
      throw new Error(`[dsh-better-sidebar] file viewer "${descriptor.id}" already registered`)
    }
    viewers.set(descriptor.id, descriptor)
    notify()
    return () => {
      if (viewers.get(descriptor.id) === descriptor) {
        viewers.delete(descriptor.id)
        notify()
      }
    }
```

</details>

**依据 4 · 源码核查**：[cordis.patch.yml:39-42](https://github.com/omdsh-dev/DSH-better-sidebar/blob/d5582dd7677aea30b1147b33e96883887d6a71df/cordis.patch.yml#L39-L42)

已有其他启用实例时禁用该条。

```text
- insert:
    - id: better-sidebar
      name: dsh-better-sidebar
      disabled: !!js "[...ctx.loader.entries()].some((e) => e.options.name === 'dsh-better-sidebar' && e.options.id !== 'better-sidebar' && !e.disabled)"
```

**依据 5 · 源码核查**：[src/clues/install-stack.ts:150-158](https://github.com/omdsh-dev/DSH-better-sidebar/blob/d5582dd7677aea30b1147b33e96883887d6a71df/src/clues/install-stack.ts#L150-L158)

两类来源的依赖和连接注册。

```text
  ctx.effect(() => {
    const disposers: Array<() => void> = []
    try {
      disposers.push(runtime!.dependencies.register(github.dependency))
      disposers.push(runtime!.dependencies.register(feishu.dependency))
      disposers.push(runtime!.connections.register(github.connection))
      disposers.push(runtime!.connections.register(feishu.connection))
      disposers.push(() => { github.dispose() })
    }
```

**依据 6 · 源码核查**：[src/client/index.tsx:208-222](https://github.com/omdsh-dev/DSH-better-sidebar/blob/d5582dd7677aea30b1147b33e96883887d6a71df/src/client/index.tsx#L208-L222)

客户端来源接入。

<details>
<summary>查看原文（15行）</summary>

```text
  // structured format renderers and the two `@` trigger sources through the
  // ONE face on the service. Every registration owns its effect disposer, so an
  // HMR reload cannot leave a duplicate display or renderer behind.
  ctx.effect(
    () => registerGithubSourceClient(service.clues),
    'dsh-better-sidebar: github clue client',
  )
  ctx.effect(
    () => registerFeishuSourceClient(service.clues, {
      // The live getter keeps every visible label following the locale without
      // a re-registration; `subscribe` additionally re-registers the renderers
      // so an open window re-renders with the new copy.
      labels: feishuClientLabels,
      formatDateTime: value => appDateTime(value),
      subscribe: listener => ctx.locale.subscribe(listener),
```

</details>

**依据 7 · 源码核查**：[src/index.ts:183-196](https://github.com/omdsh-dev/DSH-better-sidebar/blob/d5582dd7677aea30b1147b33e96883887d6a71df/src/index.ts#L183-L196)

交付只回传会话标识。

<details>
<summary>查看原文（14行）</summary>

```text
  installClueActions(ctx, {
    clues: clueStack.clues,
    runtime: clueStack.runtime,
    deliver: async (operation) => {
      const receipt = await deliverClueOperation({
        sessionId: operation.sessionId,
        target: operation.target,
        requestId: operation.requestId,
        prompt: operation.prompt,
        signal: operation.signal,
      })
      return { deliveryId: receipt.sessionId }
    },
  })
```

</details>

#### 缺口

- 没有发起真实供应商请求，也未重放聚合包先后顺序。
  **影响**：准确路由和重复挂载行为只确认到固定源码。
  **进一步探讨**：仅用不含项目机密的临时差异核对供应商选择，另用隔离 profile 检查挂载结果。

<a id="research-q05"></a>

<a id="detail-section-15"></a>

### Q05 · 谁适合先试，如何退出？

**研究主题**：效果与总成本、采用判断

#### 完整回答

建议已经使用DSH 0.3 系列匹配宿主且频繁切换项目的开发者，先在独立低权限配置只读打开一个熟悉测试仓的文件。核对会话、工作树与实际文件内容后，再检查一个侧聊草稿；必要时关闭时间线覆盖回到官方界面。若实际目录不可确认、出现两个实例或宿主接口与包要求不一致，停止在侧栏编辑，退回原生 DSH 和编辑器。首次投入是依赖线、挂载顺序与权限确认；持续投入有大型文件预览和模型建议消耗及人工复核；恢复需清理试验里的标签和草稿，写入操作带来的文件改动须独立回看。以每次正确找到并打开文件的总耗时比较，资源与实际费用未知。 清单要求 Node 至少 20，DSH 从 0.3.0-rc.1 起且低于 0.4.0。未授权向模型发送变更时保留手写提交说明。

#### 证据与依据

**依据 1 · 源码核查**：[package.json:77-82](https://github.com/omdsh-dev/DSH-better-sidebar/blob/d5582dd7677aea30b1147b33e96883887d6a71df/package.json#L77-L82)

运行版本和构建脚本。

```text
  "engines": {
    "dsh": ">=0.3.0-rc.1 <0.4.0",
    "node": ">=20"
  },
  "scripts": {
    "build": "node scripts/build-mermaid-frame-asset.mjs && node -e \"require('node:fs').rmSync('lib',{recursive:true,force:true})\" && tsc -p tsconfig.build.json && tsdown",
```

**依据 2 · 源码核查**：[package.json:100-112](https://github.com/omdsh-dev/DSH-better-sidebar/blob/d5582dd7677aea30b1147b33e96883887d6a71df/package.json#L100-L112)

配套客户端和宿主依赖。

<details>
<summary>查看原文（13行）</summary>

```text
  "peerDependencies": {
    "@deepseek-ai/cordis": "^4.2.0",
    "@deepseek-ai/dsh-agent": "^0.3.0-rc.1",
    "@deepseek-ai/dsh-client-locale": "^0.3.0-rc.1",
    "@deepseek-ai/dsh-client-ui-conversation": "^0.3.0-rc.1",
    "@deepseek-ai/dsh-client-ui-input-trigger": "^0.3.0-rc.1",
    "@deepseek-ai/dsh-client-ui-primitives": "^0.3.0-rc.1",
    "@deepseek-ai/dsh-client-ui-settings": "^0.3.0-rc.1",
    "@deepseek-ai/dsh-client-ui-sidebar-right": "^0.3.0-rc.1",
    "@deepseek-ai/dsh-client-ui-slots": "^0.3.0-rc.1",
    "@deepseek-ai/dsh-host-webserver": "^0.3.0-rc.1",
    "@deepseek-ai/dsh-llm": "^0.3.0-rc.1",
    "@deepseek-ai/dsh-session": "^0.3.0-rc.1",
```

</details>

**依据 3 · 源码核查**：[src/client/timeline/official-cover.tsx:124-136](https://github.com/omdsh-dev/DSH-better-sidebar/blob/d5582dd7677aea30b1147b33e96883887d6a71df/src/client/timeline/official-cover.tsx#L124-L136)

关闭接管与退出清理。

<details>
<summary>查看原文（13行）</summary>

```text
  const sync = (enabled: boolean): void => {
    if (enabled)
      mountSlot()
    else unmountSlot()
  }

  sync(timelineTakeoverOf(store.getSnapshot().prefs))
  const unsub = subscribeTakeover(store, sync)

  return () => {
    unsub()
    unmountSlot()
  }
```

</details>

**依据 4 · 源码核查**：[cordis.patch.yml:39-42](https://github.com/omdsh-dev/DSH-better-sidebar/blob/d5582dd7677aea30b1147b33e96883887d6a71df/cordis.patch.yml#L39-L42)

检查挂载状态。

```text
- insert:
    - id: better-sidebar
      name: dsh-better-sidebar
      disabled: !!js "[...ctx.loader.entries()].some((e) => e.options.name === 'dsh-better-sidebar' && e.options.id !== 'better-sidebar' && !e.disabled)"
```

#### 缺口

- 未执行目标宿主组合安装，缺真实资源和换会话耗时。
  **影响**：现有依据只支持范围可控的试用。
  **进一步探讨**：在低权限隔离环境记录一次配置退出和一组同名文件正确打开的时间。

<a id="research-q06"></a>

<a id="detail-section-16"></a>

### Q06 · 可否通过可见来源降低同名文件误开？

**研究主题**：新假设与验证

#### 完整回答

未验证的办法是为已打开的文件和重要辅助操作显露当前 session 与实际工作树的简短来源，并在切换后对照。当前源码可辨认解析出的 cwd 和用户选择的仓库，但没有根据本轮代表性链路证明该提示会降低误开。用两个内容不同的同名文件和两个会话，随机切换目录，记录正常侧栏和新提示两组的正确率、确认时间和中止次数；若误开率没有下降，或者额外确认耗时高于原有错误返工，应撤销或缩到高风险切换时出现。

#### 证据与依据

**依据 1 · 源码核查**：[src/host/session-cwd.ts:120-131](https://github.com/omdsh-dev/DSH-better-sidebar/blob/d5582dd7677aea30b1147b33e96883887d6a71df/src/host/session-cwd.ts#L120-L131)

工作目录可来自多个后备来源。

<details>
<summary>查看原文（12行）</summary>

```text
  const defaultDirectory = ctx.get('workingDirectory')?.defaultDirectory
  if (defaultDirectory !== undefined && defaultDirectory !== '')
    return requireAbsolute(defaultDirectory)
  if (clientCwd !== undefined && clientCwd !== '') {
    try {
      return requireAbsolute(clientCwd)
    }
    catch {
      throw new SidebarError('bad-request', `invalid working directory "${clientCwd}"`)
    }
  }
  return process.cwd()
```

</details>

**依据 2 · 源码核查**：[src/host/routes/api-dispatch.ts:297-306](https://github.com/omdsh-dev/DSH-better-sidebar/blob/d5582dd7677aea30b1147b33e96883887d6a71df/src/host/routes/api-dispatch.ts#L297-L306)

仓库选择改变相对路径基准。

<details>
<summary>查看原文（10行）</summary>

```text
    'fs.read': async (payload) => {
      const { cwd } = await cwdOf(payload)
      // File links are session-relative. Git callers must provide an absolute
      // path or explicitly select a repository; missing files never change base.
      const selected = selectedRepoOf(payload)
      const base = selected === undefined
        ? cwd
        : await git.repoRoot(cwd, selected)
      const path = resolveTarget(base, requireString(payload, 'path'))
      return await readText(path)
```

</details>

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)
