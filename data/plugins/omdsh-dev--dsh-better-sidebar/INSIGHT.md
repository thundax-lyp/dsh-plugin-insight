# DSH Better Sidebar

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

源码版本：[f035f4b](https://github.com/omdsh-dev/DSH-better-sidebar/tree/f035f4bc4d8b2761b6004455335a436dc4bf40dc)

<!-- BEGIN META -->
[![GitHub ★ 5,439](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=5%2C439&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/omdsh-dev/DSH-better-sidebar) [![npm 30d 339,756](https://img.shields.io/static/v1?label=npm+30d&message=339%2C756&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-better-sidebar) [![最新发布 2026-11-24](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-24&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-better-sidebar)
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
  - [Q04 · 提交建议的修复在哪一层，重复挂载如何发现？](#detail-section-14)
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
| 可选侧聊 | 把选区草稿交给插件线程或官方会话 | 官方分支需可用的官方插件，预填不等于发送 |
| 增强时间线 | 在原页签布局中查看官方投影 | 依赖官方数据和槽位，设置可以退出覆盖 |
| 提交建议 | 基于所选改动生成候选信息 | 需要模型路由和变更，结果需人确认 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| 匹配 DSH alpha 与对应客户端服务 | 是 | 加载宿主 API 与槽位 | 改回匹配宿主或旧配置 |
| 会话与连接许可 | 文件操作必需 | 定位工作树和受理请求 | 先核对权限与来源 |
| 官方时间线或侧聊 | 对应分支才需 | 提供时间线投影和官方 fork | 关闭增强或用插件侧聊 |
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
| 首次 | 宿主资源未知 | 核对依赖、加载顺序和权限 | alpha 组合未执行 |
| 持续 | 预览、模型及本地读取开销未测 | 核对目录、内容和建议 | 供应商费用未知 |
| 失败恢复 | 再次加载和模型重试成本未知 | 回编辑器复核文件及草稿 | 共享写入需独立检查 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 文件定位 | 按会话与工作树解析资源 | 同名误开和用时 |
| 官方界面复用 | 侧聊 fork 和时间线投影在原生位显示 | 目标宿主显示及回退完整性 |
| 提交建议 | 提交候选带当前会话调用模型，空返回有原因 | 各供应商真实路由和输出质量 |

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

固定源码支持双端挂载、文件和工作树解析、两种侧聊与官方投影覆盖。目标 alpha 宿主的运行组合、远端模型和并发写入保留为未知。

- 已检查：作者 README、包清单、源码路径 src/client/index.tsx、src/index.ts、src/fs-operations.ts、CHANGELOG.md、src/client/sidechat-official.tsx、src/client/timeline/official-cover.tsx、src/client/timeline/projection.ts、src/client/service.ts、cordis.patch.yml、package.json 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定根组件的工作树文件、侧聊、时间线覆盖、提交建议和注册链路。线索文件搜索、分享和 Windows 安装修复为作者声明，未逐项跟踪；未执行真实安装或目标模型。
- 下一步：用两个临时工作树的同名文件做只读对照，分开验证会话归属、侧聊预填和覆盖退出；写入和模型实验需按独立场景确认。[Q05](#research-q05) [Q06](#research-q06)

**分析版本**

- **仓库**：[omdsh-dev/DSH-better-sidebar](https://github.com/omdsh-dev/DSH-better-sidebar)
- **版本号**：0.34.0-alpha.3（[固定提交 f035f4b](https://github.com/omdsh-dev/DSH-better-sidebar/tree/f035f4bc4d8b2761b6004455335a436dc4bf40dc)）
- **版本日期**：2026-12-04（固定提交日期，北京时间；不是包发布日期）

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
| .md | source | 159 | 21172 | — | — | 478284 |
| .mjs | source | 10 | 1385 | 1095 | 237 | — |
| .js | source | 1 | 95 | 59 | 33 | — |
| .ts | source | 273 | 94990 | 66008 | 24678 | — |
| .tsx | source | 127 | 47510 | 35416 | 10215 | — |
| .ts | test | 234 | 64040 | 50507 | 9576 | — |
| .tsx | test | 168 | 53024 | 42009 | 7297 | — |
| .mjs | test | 1 | 227 | 150 | 56 | — |
| .js | example | 1 | 4 | 1 | 3 | — |
| .ts | example | 2 | 137 | 107 | 19 | — |
| .md | example | 1 | 57 | — | — | 240 |

</details>

**活跃度**

[![Issue 未关闭 168](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=168&color=737b86&logo=github)](https://github.com/omdsh-dev/DSH-better-sidebar/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 98](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=98&color=737b86&logo=github)](https://github.com/omdsh-dev/DSH-better-sidebar/issues?q=is%3Aissue+created%3A2026-11-07T02%3A09%3A08.030Z..2026-12-07T02%3A09%3A08.030Z) [![近30天关闭 95](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=95&color=737b86&logo=github)](https://github.com/omdsh-dev/DSH-better-sidebar/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-07T02%3A09%3A08.030Z..2026-12-07T02%3A09%3A08.030Z)



统计日期：2026-12-07。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：切换 DSH 会话和工作树后，开发者怎样准确核对资源与任务，并区分侧聊、提交建议与真实写入？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 会话工作台相对编辑器和原生侧栏增加了什么？

**研究主题**：场景与需求、贡献与相对优势

#### 完整回答

同时回看多个会话的开发者，需要确认一个同名文件究竟位于哪个项目或工作树，再对照该会话的文件和改动。独立编辑器已能查看文件和 Git，DSH 原生侧栏已经有宿主槽位。插件将自己的文件、变更与窗口整合进宿主槽位，并提供第三方共用的标签及预览注册服务。实际文件请求从 sessionId 出发，宿主的实时工作目录优先于会话头，固定工作树解析再决定文件定位。合格的打开结果应能确认来源及文件内容，不能以眼前标签已出现为依据。该机制可减少在会话与文件面之间反复转换，但工作树语义和当前会话归属仍需要用户确认。

#### 证据与依据

**依据 1 · 源码核查**：[src/client/index.tsx:161-172](https://github.com/omdsh-dev/DSH-better-sidebar/blob/f035f4bc4d8b2761b6004455335a436dc4bf40dc/src/client/index.tsx#L161-L172)

Web 入口提供共享注册服务。

<details>
<summary>查看原文（12行）</summary>

```text
  // then hands it to the mounted panel and closes over it in the slot
  // registrations (the official createXXXStore() factory rule — no
  // module-level singleton).
  const sidebarStore = createSidebarStore()
  // The sidebar registry service: external plugins register tab types and
  // file previewers through `ctx.betterSidebar.registerTab/registerFileViewer`.
  // Published before the panel mounts so consumers injecting 'betterSidebar'
  // are ready by the time the sidebar renders.
  const service = createBetterSidebarService(sidebarStore)
  ctx.provide('betterSidebar', service)
  ctx.effect(() => () => { disposeSidechatSurfaces(service) }, 'dsh-better-sidebar: sidechat surface adapters')
  ctx.effect(() => registerChatMarkdownMentions(ctx), 'dsh-better-sidebar: chat Markdown mentions')
```

</details>

**依据 2 · 源码核查**：[src/client/index.tsx:245-259](https://github.com/omdsh-dev/DSH-better-sidebar/blob/f035f4bc4d8b2761b6004455335a436dc4bf40dc/src/client/index.tsx#L245-L259)

把原生槽位及独立窗口接到面板布局。

<details>
<summary>查看原文（15行）</summary>

```text
  // host slots by closure, the plugin's own React tree through the provider,
  // and the native tab bodies through the native surface's deps). On a
  // deployment without dsh-context it reports `available: false` and every
  // entry point stays absent.
  const diagnostics = createContextDiagnosticsHost(ctx)
  ctx.effect(
    () => registerNativeSurface({
      ctx, store: sidebarStore, service, records: nativeRecords, diagnostics,
      guideCatalog: nativeGuide.catalog,
      reportFailure: (phase, error) => { fail(`native ${phase}`, error) },
    }),
    'dsh-better-sidebar: native right-Sidebar registrations',
  )
  ctx.effect(
    () => registerWindowSidebarSurface(ctx, service.windowHost),
```

</details>

**依据 3 · 源码核查**：[src/index.ts:253-269](https://github.com/omdsh-dev/DSH-better-sidebar/blob/f035f4bc4d8b2761b6004455335a436dc4bf40dc/src/index.ts#L253-L269)

实时 cwd 优先于会话头，存档 cwd 校验为绝对路径。

<details>
<summary>查看原文（17行）</summary>

```text
async function sessionCwdOf(ctx: Context, sessionId: string, clientCwd?: string): Promise<string> {
  const session = ctx.sessions.get(sessionId)
  // The immutable header here is the fallback, not the authority: the host's
  // committed value tracks `cd` and wins whenever it is available.
  if (session !== undefined) {
    const cwd = ctx.get('workingDirectory')?.get(session) ?? session.header.cwd
    if (cwd !== undefined && cwd !== '') return cwd
  }
  const stored = await storedHeaderCwdOf(ctx, sessionId)
  if (stored !== undefined) {
    // A corrupt relative cwd must be refused here: resolving it against the
    // host process cwd is exactly the "outside workspace" misclassification
    // the header read exists to avoid.
    try {
      return requireAbsolute(stored)
    } catch {
      throw new SidebarError('bad-request', `invalid working directory "${stored}"`)
```

</details>

**依据 4 · 源码核查**：[src/index.ts:573-584](https://github.com/omdsh-dev/DSH-better-sidebar/blob/f035f4bc4d8b2761b6004455335a436dc4bf40dc/src/index.ts#L573-L584)

按会话解析当前工作树。

<details>
<summary>查看原文（12行）</summary>

```text
  const cwdInFlight = new Map<string, Promise<{ sessionId: string; cwd: string }>>()
  const cwdOf = async (payload: unknown): Promise<{ sessionId: string; cwd: string }> => {
    const sessionId = requireString(payload, 'sessionId')
    const record = payload as { cwd?: unknown } | null
    const clientCwd = typeof record?.cwd === 'string' && record.cwd !== '' ? record.cwd : undefined
    const key = `${sessionId}\u0000${clientCwd ?? ''}`
    const pending = cwdInFlight.get(key)
    if (pending !== undefined) return pending
    const resolved = (async (): Promise<{ sessionId: string; cwd: string }> => ({
      sessionId,
      cwd: await activeWorktreeRootOf(ctx, sessionId, await sessionCwdOf(ctx, sessionId, clientCwd)),
    }))()
```

</details>

**依据 5 · 源码核查**：[src/index.ts:707-715](https://github.com/omdsh-dev/DSH-better-sidebar/blob/f035f4bc4d8b2761b6004455335a436dc4bf40dc/src/index.ts#L707-L715)

读取按所选仓库或当前工作目录定位。

```text
    'fs.read': async (payload) => {
      const { cwd } = await cwdOf(payload)
      // File links are session-relative. Git callers must provide an absolute
      // path or explicitly select a repository; missing files never change base.
      const selected = selectedRepoOf(payload)
      const base = selected === undefined ? cwd : await git.repoRoot(cwd, selected)
      const path = resolveTarget(base, requireString(payload, 'path'))
      return await readText(path)
    },
```

#### 缺口

- 未实际比较同一开发者在多个工作树间使用侧栏和编辑器的切换次数。
  **影响**：可解释的增量停留在接线与工作流。
  **进一步探讨**：准备两个内容不同的同名文件，用相同任务核对最终目录和内容。

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 会话路径、连接许可和写入版本各保护什么？

**研究主题**：功能与机制、缺陷与关键质疑

#### 完整回答

会话目录解决目标相对路径和工作树选择；它并未构成工作区内文件权限边界。宿主路由声明由插件自身检查连接，拒绝时返回 403。公开的作者历史说明更早版本已移除全面的工作区 containment，当前文件读取确实委托路径解析后直接读取。写入路由在提供原文件 mtime 时做乐观检查；未提供有限数字时不加版本条件。写实现先核对目标最新 mtime，再为每个请求预留唯一临时文件并重命名。若两个请求都在替换前通过检查，临时文件不会混写，但后替换者仍可能覆盖先写结果。试用只在本地低权限环境做只读，真实共享文件或协作保存要另证操作系统权限和不同客户端的行为。

#### 证据与依据

**依据 1 · 源码核查**：[src/index.ts:1292-1301](https://github.com/omdsh-dev/DSH-better-sidebar/blob/f035f4bc4d8b2761b6004455335a436dc4bf40dc/src/index.ts#L1292-L1301)

连接许可委托宿主认证服务。

<details>
<summary>查看原文（10行）</summary>

```text
  let admit: ((req: SidebarHttpRequest) => boolean) | undefined
  ctx.inject(['connection.authentication'], (providerCtx) => {
    const connection = (providerCtx as Context).connection
    const call = connection.admit
    admit = (req) => admitted(call.call(connection, req))
  })
  const fence = (req: SidebarHttpRequest): boolean => {
    if (admit !== undefined) return admit(req)
    throw new TypeError('connection admission requires the injected authentication provider')
  }
```

</details>

**依据 2 · 源码核查**：[src/fs-operations.ts:221-255](https://github.com/omdsh-dev/DSH-better-sidebar/blob/f035f4bc4d8b2761b6004455335a436dc4bf40dc/src/fs-operations.ts#L221-L255)

mtime 门槛与独立临时文件和替换分开，检查未与替换做同一原子条件。

<details>
<summary>查看原文（35行）</summary>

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
  } catch (error) {
    await rm(tmp, { force: true }).catch(() => {})
    throw new SidebarError('fs-error', `cannot write "${absolute}": ${error instanceof Error ? error.message : String(error)}`, 400)
  }
```

</details>

**依据 3 · 源码核查**：[src/index.ts:1537-1554](https://github.com/omdsh-dev/DSH-better-sidebar/blob/f035f4bc4d8b2761b6004455335a436dc4bf40dc/src/index.ts#L1537-L1554)

宿主 API 连接检查先于正常受理。

<details>
<summary>查看原文（18行）</summary>

```text
  ctx.effect(() => ctx.webServer.register({
    auth: 'anonymous',
    kind: 'prefix',
    path: '/sidebar/api',
    handler: async (req, res) => {
      if (!fence(req)) {
        writeJson(res, 403, { ok: false, error: { code: 'forbidden', message: 'forbidden' } })
        return
      }
      if (req.method !== 'POST') {
        writeJson(res, 405, { ok: false, error: { code: 'method-error', message: 'method not allowed' } })
        return
      }
      const pathname = new URL(req.url ?? '/', 'http://dsh.internal').pathname
      const method = pathname.startsWith('/sidebar/api/') ? pathname.slice('/sidebar/api/'.length) : undefined
      if (method === undefined || method.includes('/')) {
        writeError(res, new SidebarError('not-found', 'unknown sidebar API method', 404))
        return
```

</details>

**依据 4 · 源码核查**：[src/index.ts:694-715](https://github.com/omdsh-dev/DSH-better-sidebar/blob/f035f4bc4d8b2761b6004455335a436dc4bf40dc/src/index.ts#L694-L715)

搜索和读取所用目标解析并非权限判据。

<details>
<summary>查看原文（22行）</summary>

```text
    'fs.search': async (payload) => {
      // The editor side panel's global search. Name queries stay rooted at
      // the session cwd (not caller-targetable — the walk is unbounded by
      // design), budgeted inside searchFiles. A query carrying a path
      // separator can never match a NAME, so searchFiles routes it
      // differently: an absolute query stats its target (the same
      // any-host-path reach fs.read has had since the workspace fence came
      // off) and a relative fragment matches by path.
      const { cwd } = await cwdOf(payload)
      const record = payload as { exclude?: unknown }
      const query = requireString(payload, 'query')
      return searchFiles(cwd, query, { exclude: compileExcludePatterns(record.exclude, cwd) })
    },
    'fs.read': async (payload) => {
      const { cwd } = await cwdOf(payload)
      // File links are session-relative. Git callers must provide an absolute
      // path or explicitly select a repository; missing files never change base.
      const selected = selectedRepoOf(payload)
      const base = selected === undefined ? cwd : await git.repoRoot(cwd, selected)
      const path = resolveTarget(base, requireString(payload, 'path'))
      return await readText(path)
    },
```

</details>

**依据 5 · 源码核查**：[src/index.ts:1696-1729](https://github.com/omdsh-dev/DSH-better-sidebar/blob/f035f4bc4d8b2761b6004455335a436dc4bf40dc/src/index.ts#L1696-L1729)

写入另有连接检查并交给写入实现，mtime 可选。

<details>
<summary>查看原文（34行）</summary>

```text
  ctx.effect(() => ctx.webServer.register({
    auth: 'anonymous',
    kind: 'exact',
    path: '/sidebar/write',
    handler: async (req, res) => {
      if (!fence(req)) {
        writeJson(res, 403, { ok: false, error: { code: 'forbidden', message: 'forbidden' } })
        return
      }
      if (req.method !== 'POST') {
        writeJson(res, 405, { ok: false, error: { code: 'method-error', message: 'method not allowed' } })
        return
      }
      try {
        const url = new URL(req.url ?? '/', 'http://dsh.internal')
        const sessionId = url.searchParams.get('sessionId')
        const path = url.searchParams.get('path')
        if (sessionId === null || path === null || path === '') {
          throw new SidebarError('bad-request', 'sessionId and path are required')
        }
        const cwd = await activeWorktreeRootOf(ctx, sessionId, await sessionCwdOf(ctx, sessionId, url.searchParams.get('cwd') ?? undefined))
        // Optimistic concurrency: the client sends the mtime its draft was
        // based on. Absent = no gate (a brand-new file has no baseline).
        const raw = url.searchParams.get('expectedMtimeMs')
        const parsed = raw === null ? Number.NaN : Number(raw)
        const expectedMtimeMs = Number.isFinite(parsed) ? parsed : undefined
        const content = await readTextBody(req, WRITE_BODY_GUARD_BYTES)
        const result = await writeWorkspaceText({
          cwd,
          path,
          content,
          ...(expectedMtimeMs === undefined ? {} : { expectedMtimeMs }),
        })
        writeOk(res, { ok: true, ...result })
```

</details>

**依据 6 · 作者声明**：[CHANGELOG.md:634-636](https://github.com/omdsh-dev/DSH-better-sidebar/blob/f035f4bc4d8b2761b6004455335a436dc4bf40dc/CHANGELOG.md#L634-L636)

作者明确历史上移除工作区包含性限制。

```text
> 🧭 **开发线版本（从未发布到 npm，全部内容随 v0.24.1 一并发布）**：文件页与文件变动页的整体 UI/UX 重构，加上一轮性能与交互打磨。文件页新增 **Ctrl/Cmd 与 Shift 多选**（VS Code 语义）、批量操作条、**Git 变更着色**（与 VS Code 同色的新增/修改/删除/冲突，目录带汇总点）、**新建文件夹**、拖拽上传体验重做；**多选可右键「压缩并下载」**，打包在宿主侧成为带进度的任务（`archive.build` / `archive.status`，逐条目回调，4 并发 + 5 分钟 TTL + sessionId 绑定）。「打开方式」改为**双源并存**：宿主探测到的本机关联应用（资源管理器 / VS Code / Cursor / Zed / 自定义编辑器，含 SSH 远端）与插件自研目标，可用设置开关 `openWithPluginTargets` 强制并存；右键菜单收敛层级（一级只留默认动作，应用列表进子菜单）。文件变动页**重构为层级树**，Git 视角（工作区 / 暂存 / 历史）与 Agent 视角（会话内改动）各自保留，目录行可暂存/取消暂存。交互与性能：`/sidebar/api/fs.tree` 实测 **22.8ms → 3.8ms**（10k 条目，readdir 一次取回 + 只为 cap 建行 + 小写比较排序 + 1.5s 目录级缓存，由写操作与 fs-watch 失效），新增批量路由 `fs.trees`（挂载/刷新的 N+1 请求变 1 个），右键菜单打开不再重列目录、行不再随 git 轮询重渲染。修掉「在侧边打开」没有效果（原来只写未展开的底部工作台，现按承载面分流到宿主 `openResource(preferNewPane)` 真正分栏）。

- ⚠️ **行为变更（安全相关）**：**删除工作区路径检测**——插件 fs 路由（tree/read/write/rename/remove/mkdir/媒体/HTML/upload/archive）不再做包含性检查，可读写宿主用户能访问的任意路径（仅受 OS 权限约束），`workspaceFence` 设置与围栏提示一并移除。
```

#### 缺口

- 未在目标宿主核对身份配置，也没有两个客户端并发保存的实际结果。
  **影响**：无法给共享工作区提供隔离和覆盖保证。
  **进一步探讨**：用低权限测试账号及两个临时文件核对允许范围，再用合成并发保存检查覆盖。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 官方侧聊和增强时间线如何沿用宿主数据？

**研究主题**：功能与机制、依赖、兼容与流程

#### 完整回答

侧聊入口依据用户选择以及官方侧聊是否安装走两个实现。官方实现调用宿主 fork，预填子会话输入框，再打开官方页签；插件实现请求 sidechatStart，写自己的草稿位置并打开侧聊。预填和完成发送不同，慢挂载下是否显示仍需宿主验收。当前新增时间线覆盖注册到官方页签 key，以更高排序优先取得页体；从 slot 拿会话 timeline 投影，读不到时再用会话绑定和该会话已有投影，呈现继续依赖官方数据。设置变化会注册或释放覆盖，关闭后原位退回的前提是官方组件实际存在；浏览到一个时间线视图不能证明计划和报告已生成。

#### 证据与依据

**依据 1 · 源码核查**：[src/client/sidechat-official.tsx:101-106](https://github.com/omdsh-dev/DSH-better-sidebar/blob/f035f4bc4d8b2761b6004455335a436dc4bf40dc/src/client/sidechat-official.tsx#L101-L106)

启用官方分支需选择对应偏好及检测到官方插件。

```text
/** Whether the plugin should use the official engine for a new side chat. */
export function sidechatUsesOfficialEngine(ctx: Context): boolean {
  const service = ctx.get('betterSidebar')
  if (service === undefined) return false
  return sidechatEngineOf(service.getSnapshot().prefs) === 'official' && officialSidechatInstalled(ctx)
}
```

**依据 2 · 源码核查**：[src/client/sidechat-official.tsx:151-184](https://github.com/omdsh-dev/DSH-better-sidebar/blob/f035f4bc4d8b2761b6004455335a436dc4bf40dc/src/client/sidechat-official.tsx#L151-L184)

两种实现各自管理 fork 与草稿预填。

<details>
<summary>查看原文（34行）</summary>

```text
export async function openOfficialSidechat(ctx: Context, sessionId: string, draft = ''): Promise<string> {
  const sessions = ctx.get('sessions') as unknown as OfficialSessions | undefined
  const right = ctx.get('sidebarRight') as unknown as OfficialSidebarRight | undefined
  if (sessions?.fork === undefined || right?.openResourceIn === undefined) {
    throw new Error('the official side conversation API is unavailable')
  }
  const mounted = right.mounted?.getSnapshot()
  const main = mounted !== undefined && mounted !== '' ? mounted : sessionId
  const childId = await sessions.fork({ sessionId, origin: 'side', increaseTitle: true })
  seedOfficialDraft(ctx, childId, draft)
  right.openResourceIn(main, `${OFFICIAL_SIDECHAT_ADDRESS}${encodeURIComponent(childId)}`)
  return childId
}

/**
 * Start a side conversation for a draft-bearing entry point (selection, clue,
 * rewrite) on the engine the user chose.
 *
 * Both branches hand the same text to the new conversation: the subagent branch
 * seeds the thread's draft and opens the plugin's own tab (or floating window),
 * the official branch seeds the host composer of the fork.
 * @param ctx - the client context.
 * @param sessionId - the parent conversation.
 * @param text - the draft to pre-fill (empty opens an empty side chat).
 * @returns the created thread/fork id, or undefined when the open failed.
 */
export async function startSideConversation(ctx: Context, sessionId: string, text: string): Promise<string | undefined> {
  if (sidechatUsesOfficialEngine(ctx)) {
    return openOfficialSidechat(ctx, sessionId, text)
  }
  const { childId } = await api.sidechatStart(sessionId)
  seedSidechatDraft(childId, text)
  openSelectionSidechat(ctx, sessionId, childId)
  return childId
```

</details>

**依据 3 · 源码核查**：[src/client/timeline/official-cover.tsx:45-68](https://github.com/omdsh-dev/DSH-better-sidebar/blob/f035f4bc4d8b2761b6004455335a436dc4bf40dc/src/client/timeline/official-cover.tsx#L45-L68)

页体消费当前会话投影和可见状态。

<details>
<summary>查看原文（24行）</summary>

```text
}: OfficialTimelineSlotProps): ReactNode {
  const hostView = useProjection?.('timeline')
  const hostRunning = useSession?.(session => session.running === true)
  const tabInfo = useTabInfo?.()
  const active = tabInfo?.tab?.visible ?? true
  const dockOpen = (tabInfo?.sidebar?.expanded ?? true) && active

  return (
    <RenderBoundary className={sidebarCss.tabBoundaryError}>
      <div
        className={[design.surface, sidebarCss.nativeTabHost].join(' ')}
        data-dsh-native-tab-host=""
        data-better-timeline-cover=""
      >
        <TimelinePanel
          ctx={ctx}
          store={store}
          sessionId={sessionId}
          hostView={hostView}
          hostRunning={hostRunning}
          active={active}
          dockOpen={dockOpen}
          viewStore={viewStore}
        />
```

</details>

**依据 4 · 源码核查**：[src/client/timeline/official-cover.tsx:89-129](https://github.com/omdsh-dev/DSH-better-sidebar/blob/f035f4bc4d8b2761b6004455335a436dc4bf40dc/src/client/timeline/official-cover.tsx#L89-L129)

按官方 key 覆盖并随设置切换、释放。

<details>
<summary>查看原文（41行）</summary>

```text
export function registerOfficialTimelineCover(ctx: Context, store: SidebarStore): () => void {
  const viewStore = createTimelineViewStore()
  let disposeSlot: (() => void) | undefined

  const mountSlot = (): void => {
    if (disposeSlot !== undefined) return
    try {
      disposeSlot = ctx.slots.inject('sidebar.right.pane.tab', () => ctx.slots.register({
        name: 'sidebar.right.pane.tab',
        key: OFFICIAL_TIMELINE_PLUGIN_ID,
        priority: -1,
        inject: (sessionId: string) => ({ ctx, store, sessionId, viewStore }),
      }, OfficialTimelineCover))
    } catch (error) {
      console.error('[dsh-better-sidebar] official timeline cover registration failed:', error)
      disposeSlot = undefined
    }
  }

  const unmountSlot = (): void => {
    const dispose = disposeSlot
    disposeSlot = undefined
    if (dispose === undefined) return
    try {
      dispose()
    } catch (error) {
      console.error('[dsh-better-sidebar] official timeline cover release failed:', error)
    }
  }

  const sync = (enabled: boolean): void => {
    if (enabled) mountSlot()
    else unmountSlot()
  }

  sync(timelineTakeoverOf(store.getSnapshot().prefs))
  const unsub = subscribeTakeover(store, sync)

  return () => {
    unsub()
    unmountSlot()
```

</details>

**依据 5 · 源码核查**：[src/client/timeline/projection.ts:75-100](https://github.com/omdsh-dev/DSH-better-sidebar/blob/f035f4bc4d8b2761b6004455335a436dc4bf40dc/src/client/timeline/projection.ts#L75-L100)

从宿主值、会话 live 和列表投影中按顺序取值。

<details>
<summary>查看原文（26行）</summary>

```text
export function useTimelineView(
  ctx: Context,
  sessionId: string,
  hostView?: unknown,
): { view: TimelineView | null; available: boolean } {
  const list = ctx.sessions.list
  const listSnapshot = useSyncExternalStore(
    useCallback((listener: () => void) => list.subscribe(listener), [list]),
    useCallback(() => list.getSnapshot(), [list]),
  )
  const face = useMemo(
    () => (hostView !== undefined ? undefined : timelineFaceOf(ctx, sessionId)),
    // eslint-disable-next-line react-hooks/exhaustive-deps -- listSnapshot triggers re-resolution when bindings appear.
    [ctx, sessionId, hostView, listSnapshot],
  )
  const subscribe = useCallback(
    (listener: () => void) => (face === undefined ? () => {} : face.subscribe(listener)),
    [face],
  )
  const getSnapshot = useCallback(() => (face === undefined ? undefined : face.getSnapshot()), [face])
  const live = useSyncExternalStore(subscribe, getSnapshot)
  const published = (listSnapshot as unknown as ListProjections).projectionsBySession?.[sessionId]?.values?.timeline
  const raw = hostView ?? live ?? published
  const view = useMemo(() => parseTimelineView(raw), [raw])
  return { view, available: raw !== undefined || officialTimelineInstalled(ctx) }
}
```

</details>

#### 缺口

- 未启动带两个官方插件的指定 alpha 宿主验证覆盖、退出和草稿恢复。
  **影响**：不能确认替换优先级在实际组合中符合作者描述。
  **进一步探讨**：隔离测试中切换设置并核对同一会话的投影和两个侧聊引擎草稿。

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 提交建议的修复在哪一层，重复挂载如何发现？

**研究主题**：工程质量与复用、缺陷与关键质疑

#### 完整回答

生成提交消息先选择固定模型路由、会话路由或宿主默认路由；无路由或无变更时明确失败。根据暂存、未暂存或仅未跟踪文件组建提示，截断差异，并把 sessionId 随宿主 LLM 流式请求传递；这针对依赖会话路由元数据的供应商。流只返回建议及模型信息，没有在该请求提交 Git。空生成附带失败原因有利于区别请求失败和没有返回正文，也意味着生成会把选中的改动摘要交给配置的模型。客户端标签和预览器注册拒绝重复 ID，释放只删仍归属自身的描述符；平台聚合包若已先挂载，官方补丁才看到冲突并退让。两层保护各自有作用，改变顺序仍可能影响宿主路由重复注册。

#### 证据与依据

**依据 1 · 源码核查**：[src/index.ts:941-968](https://github.com/omdsh-dev/DSH-better-sidebar/blob/f035f4bc4d8b2761b6004455335a436dc4bf40dc/src/index.ts#L941-L968)

会话模型选路、差异选择和返回的只是建议。

<details>
<summary>查看原文（28行）</summary>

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
```

</details>

**依据 2 · 源码核查**：[src/index.ts:438-455](https://github.com/omdsh-dev/DSH-better-sidebar/blob/f035f4bc4d8b2761b6004455335a436dc4bf40dc/src/index.ts#L438-L455)

sessionId 进入真实的 LLM 流式请求。

<details>
<summary>查看原文（18行）</summary>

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
      messages: [createUserMessage({
        content: [{ type: 'text', text: user }],
        // The plugin's producer-owned source kind (0.1.7 removed the shared
        // `plugin` catch-all): see SIDE_INJECTION_SOURCE_KIND.
        source: { kind: 'plugin:dsh-better-sidebar' },
      })],
      system,
      maxTokens: SUGGEST_MAX_TOKENS,
      signal: AbortSignal.timeout(SUGGEST_TIMEOUT_MS),
```

</details>

**依据 3 · 源码核查**：[src/index.ts:470-486](https://github.com/omdsh-dev/DSH-better-sidebar/blob/f035f4bc4d8b2761b6004455335a436dc4bf40dc/src/index.ts#L470-L486)

空内容保留供应商失败消息。

<details>
<summary>查看原文（17行）</summary>

```text
  const message = cleanSuggestion(assembler.blocks()
    .map(block => (block.type === 'text' ? block.text : ''))
    .join(''))
  if (message === '') {
    // The finish reason separates "the model stopped without text" (often a
    // reasoning model that spent its budget thinking) from a transport
    // failure, so the panel's error line stays actionable. A FAILING finish
    // also carries the provider's own text in `failure.message`; dropping it
    // left every rejected request reading `finish=error` and nothing else, so
    // the user could not even tell a missing routing header from a bad key
    // (#1278).
    const finish = assembler.finish as
      | { kind?: unknown; failure?: { message?: unknown } }
      | undefined
    const kind = typeof finish?.kind === 'string' ? finish.kind : 'unknown'
    const failure = typeof finish?.failure?.message === 'string' ? finish.failure.message.trim() : ''
    throw new SidebarError(
```

</details>

**依据 4 · 源码核查**：[src/client/service.ts:1218-1244](https://github.com/omdsh-dev/DSH-better-sidebar/blob/f035f4bc4d8b2761b6004455335a436dc4bf40dc/src/client/service.ts#L1218-L1244)

描述符去重和所有权释放。

<details>
<summary>查看原文（27行）</summary>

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
  }
```

</details>

**依据 5 · 源码核查**：[cordis.patch.yml:26-42](https://github.com/omdsh-dev/DSH-better-sidebar/blob/f035f4bc4d8b2761b6004455335a436dc4bf40dc/cordis.patch.yml#L26-L42)

双挂载保护只检查此前已启用项。

<details>
<summary>查看原文（17行）</summary>

```text
# Aggregate double-mount guard: aggregate bundles (e.g. @linxin666/dsh-web-ui-all)
# may already mount this package under their own entry id (e.g.
# `web-ui-better-sidebar`). Two mounts register /sidebar/api twice and fail the
# whole plugin tree at boot ("duplicate prefix route"). The `!!js` disabled
# expression backs THIS row off when another *enabled* entry already mounts
# `dsh-better-sidebar`; the aggregate instance then owns the sidebar. The
# loader evaluates it when this row is processed (entry-list order, only rows
# before this one are visible), so the aggregate bundle must precede this one
# in `dsh.profile.bundles` — the standard install order, since `dsh plugin add`
# appends new bundles last. The reverse order (this bundle before the
# aggregate) is a known limitation: the guard cannot see rows that come after
# it, and no runtime singleton guard is added. Same-id manual duplicates still
# fail loudly at the loader as before.
- insert:
    - id: better-sidebar
      name: 'dsh-better-sidebar'
      disabled: !!js "[...ctx.loader.entries()].some((e) => e.options.name === 'dsh-better-sidebar' && e.options.id !== 'better-sidebar' && !e.disabled)"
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

建议已经使用对应 DSH alpha 宿主且频繁切换项目的开发者，先在独立低权限配置只读打开一个熟悉测试仓的文件。核对会话、工作树与实际文件内容后，再检查一个侧聊草稿；必要时关闭时间线覆盖回到官方界面。若实际目录不可确认、出现两个实例或宿主接口与包要求不一致，停止在侧栏编辑，退回原生 DSH 和编辑器。首次投入是依赖线、挂载顺序与权限确认；持续投入有大型文件预览和模型建议消耗及人工复核；恢复需清理试验里的标签和草稿，写入操作带来的文件改动须独立回看。以每次正确找到并打开文件的总耗时比较，资源与实际费用未知。

#### 证据与依据

**依据 1 · 源码核查**：[package.json:41-60](https://github.com/omdsh-dev/DSH-better-sidebar/blob/f035f4bc4d8b2761b6004455335a436dc4bf40dc/package.json#L41-L60)

版本、宿主与 Web 客户依赖。

<details>
<summary>查看原文（20行）</summary>

```text
  "engines": {
    "dsh": ">=0.2.3-alpha.3 <0.3.0",
    "node": ">=20"
  },
  "packageManager": "pnpm@11.8.0",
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

**依据 2 · 源码核查**：[src/client/timeline/official-cover.tsx:108-129](https://github.com/omdsh-dev/DSH-better-sidebar/blob/f035f4bc4d8b2761b6004455335a436dc4bf40dc/src/client/timeline/official-cover.tsx#L108-L129)

覆盖有显式撤回路径。

<details>
<summary>查看原文（22行）</summary>

```text
  const unmountSlot = (): void => {
    const dispose = disposeSlot
    disposeSlot = undefined
    if (dispose === undefined) return
    try {
      dispose()
    } catch (error) {
      console.error('[dsh-better-sidebar] official timeline cover release failed:', error)
    }
  }

  const sync = (enabled: boolean): void => {
    if (enabled) mountSlot()
    else unmountSlot()
  }

  sync(timelineTakeoverOf(store.getSnapshot().prefs))
  const unsub = subscribeTakeover(store, sync)

  return () => {
    unsub()
    unmountSlot()
```

</details>

**依据 3 · 源码核查**：[src/index.ts:720-730](https://github.com/omdsh-dev/DSH-better-sidebar/blob/f035f4bc4d8b2761b6004455335a436dc4bf40dc/src/index.ts#L720-L730)

大文件读可按页，资源收益需测。

<details>
<summary>查看原文（11行）</summary>

```text
    'fs.readPage': async (payload) => {
      const { cwd } = await cwdOf(payload)
      const selected = selectedRepoOf(payload)
      const base = selected === undefined ? cwd : await git.repoRoot(cwd, selected)
      const path = resolveTarget(base, requireString(payload, 'path'))
      const record = payload as { offset?: unknown } | null
      const offset = typeof record?.offset === 'number' && Number.isFinite(record.offset) && record.offset >= 0
        ? Math.floor(record.offset)
        : 0
      return await readPage(path, offset)
    },
```

</details>

**依据 4 · 源码核查**：[src/index.ts:953-968](https://github.com/omdsh-dev/DSH-better-sidebar/blob/f035f4bc4d8b2761b6004455335a436dc4bf40dc/src/index.ts#L953-L968)

差异及模型建议确有额外资料和费用边界。

<details>
<summary>查看原文（16行）</summary>

```text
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
```

</details>

**依据 5 · 作者声明**：[CHANGELOG.md:13-20](https://github.com/omdsh-dev/DSH-better-sidebar/blob/f035f4bc4d8b2761b6004455335a436dc4bf40dc/CHANGELOG.md#L13-L20)

作者描述线索与 Windows 修复和 alpha.3 宿主下限；未将其当作已验运行。

```text
- ✨ **opencode-go 这类按会话路由的供应商下，「生成提交信息」不再恒失败**（[#1278](https://github.com/omdsh-dev/DSH-better-sidebar/issues/1278)）：`git.suggest-message` 调用 `ctx.llm.stream` 时没有传 `sessionId`，而适配器只在它存在时才写传输层元数据——opencode.ai 的网关要求 `x-opencode-session` 头，缺了就直接回 `400 MissingSessionID`，这条辅助调用因此必现失败（直连 OpenAI / DeepSeek 不校验该头，所以一直没被发现）。现在路由把会话 id 透传进 `llm.stream`；同时空消息分支会带上 `finish.failure.message`，报错不再只剩一句 `finish=error`，400 的真实原因能直接看到。
  - 🧪 测试：`tests/git-suggest-route.spec.ts` 新增两例——`llm.stream` 收到请求自己的会话 id；失败的 finish 把供应商原文带进错误文案（`finish=error: …`）。

- **修复线索文件搜索、分享导入和 Windows 工具安装**。文件搜索还有下一页时不再提前显示最终总数。线索存储路径被普通文件占用时，导入预览会报告存储错误。Windows 安装依赖时优先使用系统自带的 tar，以支持带盘符的归档路径和 ZIP 包。[#1271](https://github.com/omdsh-dev/DSH-better-sidebar/issues/1271)

### v0.34.0-alpha.2

- 🧪 **DSH 0.2.3-alpha.3（alpha 线）适配**：14 条 DSH peer 与 `engines.dsh` 抬到 `0.2.3-alpha.3`，Cordis 依赖线同步到 `4.2.0-alpha.2`。宿主把 Client 包的浏览器实现移到了 `./client` 子路径，插件的组件引入与构建外部表随之上移；子会话描述符只接受 `mode/provider/label`，侧边对话的模型选择改由子会话自己的 `model/selection` 事件承载。这一版只服务 0.2.3-alpha.3+，仍在 0.2.3-alpha.2 的宿主请固定 v0.34.0-alpha.1。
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

**依据 1 · 源码核查**：[src/index.ts:573-584](https://github.com/omdsh-dev/DSH-better-sidebar/blob/f035f4bc4d8b2761b6004455335a436dc4bf40dc/src/index.ts#L573-L584)

源头可获得会话 ID 和解析工作树。

<details>
<summary>查看原文（12行）</summary>

```text
  const cwdInFlight = new Map<string, Promise<{ sessionId: string; cwd: string }>>()
  const cwdOf = async (payload: unknown): Promise<{ sessionId: string; cwd: string }> => {
    const sessionId = requireString(payload, 'sessionId')
    const record = payload as { cwd?: unknown } | null
    const clientCwd = typeof record?.cwd === 'string' && record.cwd !== '' ? record.cwd : undefined
    const key = `${sessionId}\u0000${clientCwd ?? ''}`
    const pending = cwdInFlight.get(key)
    if (pending !== undefined) return pending
    const resolved = (async (): Promise<{ sessionId: string; cwd: string }> => ({
      sessionId,
      cwd: await activeWorktreeRootOf(ctx, sessionId, await sessionCwdOf(ctx, sessionId, clientCwd)),
    }))()
```

</details>

**依据 2 · 源码核查**：[src/index.ts:707-715](https://github.com/omdsh-dev/DSH-better-sidebar/blob/f035f4bc4d8b2761b6004455335a436dc4bf40dc/src/index.ts#L707-L715)

实际读取可用显式仓库，验收需区分工作树和仓库。

```text
    'fs.read': async (payload) => {
      const { cwd } = await cwdOf(payload)
      // File links are session-relative. Git callers must provide an absolute
      // path or explicitly select a repository; missing files never change base.
      const selected = selectedRepoOf(payload)
      const base = selected === undefined ? cwd : await git.repoRoot(cwd, selected)
      const path = resolveTarget(base, requireString(payload, 'path'))
      return await readText(path)
    },
```

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)
