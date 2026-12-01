# DSH-better-sidebar

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

源码版本：[6e2d7f6](https://github.com/omdsh-dev/DSH-better-sidebar/tree/6e2d7f6dd48502b2a1559aeae82f1ac73826e1f4)

<!-- BEGIN META -->
[![GitHub ★ 5,396](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=5%2C396&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/omdsh-dev/DSH-better-sidebar) [![npm 30d 355,467](https://img.shields.io/static/v1?label=npm+30d&message=355%2C467&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-better-sidebar) [![最新发布 2026-11-24](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-24&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-better-sidebar)
<!-- END META -->

> **功能**：为 DSH 会话提供文件树、编辑器、变更、任务和侧聊工作台，并允许其他插件注册标签和文件预览。

> **亮点**：[Q01](#research-q01) 将会话文件定位、原生侧栏和底部工作台连到同一服务。[Q03](#research-q03) 为同一入口提供官方 fork 与插件线程两条路径，沿用现有宿主能力。

> **主要限制**：[Q02](#research-q02) 的连接许可和会话路径承担不同职责。写入范围受宿主账号权限影响，mtime 检查与文件替换之间仍有并发窗口；重要文件和共享环境需单独核对。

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
  - [Q01 · 同一次会话里怎样沿原生侧栏或底部工作台定位当前工作树的文件？](#detail-section-11)
  - [Q02 · 连接鉴权、工作目录和文件保存分别能保证什么？](#detail-section-12)
  - [Q03 · 官方侧聊和原有子 Agent 路径何时采用，草稿会怎样衔接？](#detail-section-13)
  - [Q04 · 扩展服务和原生插件在新版宿主下如何装配，撤销的范围到哪？](#detail-section-14)
  - [Q05 · 哪些小范围任务足以决定是否继续用工作台，怎样验证显示来源是否有价值？](#detail-section-15)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：需要在 DSH 会话与同一工作树文件、变更或侧聊间反复切换的开发者，可在会话内查找对应资源和状态。

原生右侧栏、原生侧聊和独立编辑器已可处理局部任务。该工作台把来自会话的路径、标签和预览连起来，仍需要根据文件内容与实际工作树复核。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 原生侧栏与底部工作台 | 会话内打开文件、变更与其他工作区视图 | 依赖宿主槽位及正常挂载 |
| 文件读写 | 查看或保存会话工作树文件 | OS 权限生效，保存条件依赖已知 mtime |
| 双引擎侧聊 | 从当前会话派生侧谈 | 官方选项依赖宿主类型和 fork；插件线程走独立路径 |
| 预览与标签扩展 | 其他插件复用注册服务 | 描述符 ID 独占，可释放本项 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| DSH >=0.2.3-alpha.3 <0.3.0 与客户端槽位 | 是 | 加载新版宿主与 Web 入口 | 无法确认挂载 |
| 会话目录与连接许可 | 文件操作必需 | 定位资源并通过宿主检查 | 退出文件操作，回到编辑器 |
| 官方侧聊注册 | 官方引擎才需 | 走宿主 fork 与侧栏打开 | 使用插件可用引擎或回原生入口 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 准备 | 用户在独立 profile 核对包版本、挂载和账号 | 启动成功且工作台只出现一次 |
| 定位 | 从同一会话打开两个不同工作树的测试文件 | 路径和标记内容一致才计入合格 |
| 退出 | 用户关闭工作台或撤回扩展 | 路径或权限不清时用编辑器复核 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次 | 宿主和浏览器资源未知 | 核对版本、载入顺序及低权限账号 | 宿主验证未执行 |
| 持续 | 预览与文件读取负载未知 | 确认路径及侧聊起点 | 省时未测 |
| 失败恢复 | 重试资源未知 | 退出并在编辑器复查文件 | 共享权限另行核查 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 定位 | 工作区解析和会话内视图 | 同名文件误开率 |
| 侧聊 | 两种引擎和草稿接线 | 慢挂载草稿恢复与历史对齐 |
| 保存 | 版本条件与临时文件替换 | 并发保存覆盖范围 |

> **思考**：[Q02](#research-q02) 的连接许可和会话路径承担不同职责。写入范围受宿主账号权限影响，mtime 检查与文件替换之间仍有并发窗口；重要文件和共享环境需单独核对。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01) 将会话文件定位、原生侧栏和底部工作台连到同一服务。[Q03](#research-q03) 为同一入口提供官方 fork 与插件线程两条路径，沿用现有宿主能力。

注册项的所有权绑定到描述符，退订时只删除仍归属该注册的项。宿主双挂载保护有顺序依赖，不能只观察客户端是否亮起界面判断成功。

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q02](#research-q02) 的连接许可和会话路径承担不同职责。写入范围受宿主账号权限影响，mtime 检查与文件替换之间仍有并发窗口；重要文件和共享环境需单独核对。

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q05](#research-q05) 在单独低权限环境先做只读文件定位，再核对侧聊草稿。文件目标与权限边界无法解释时，退回编辑器和原生宿主。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

已检查固定提交的装载、工作台注册、文件路由和两路侧聊机制。共享权限、切换收益与慢挂载草稿仍未验证。

- 已检查：作者 README、包清单、源码路径 cordis.patch.yml、package.json、src/client/index.tsx、src/client/service.ts、src/client/sidechat-official.tsx、src/fs-operations.ts、src/index.ts、src/path-security.ts、tsdown.config.ts 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定根组件，重点核查工作台、文件路径、鉴权边界、侧聊及加载生命周期。线索来源、所有窗口类型与第三方注册组合未逐一审计。
- 下一步：用有唯一内容标记的工作树、已完成轮次的源会话和低权限测试账号核对同名文件、侧聊截点与草稿；未实际执行插件或测试。

**分析版本**

- **仓库**：[omdsh-dev/DSH-better-sidebar](https://github.com/omdsh-dev/DSH-better-sidebar)
- **版本号**：0.34.0-alpha.2（[固定提交 6e2d7f6](https://github.com/omdsh-dev/DSH-better-sidebar/tree/6e2d7f6dd48502b2a1559aeae82f1ac73826e1f4)）
- **版本日期**：2026-11-29（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q05](#research-q05) 推导在文件旁显示会话和工作树出处能否减少同名误开。验证需用两个同名但内容不同的安全样本，比较正确率与总耗时，当前未验证。

用有唯一内容标记的工作树、已完成轮次的源会话和低权限测试账号核对同名文件、侧聊截点与草稿；未实际执行插件或测试。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 159 | 21156 | — | — | 477067 |
| .mjs | source | 10 | 1385 | 1095 | 237 | — |
| .js | source | 1 | 95 | 59 | 33 | — |
| .ts | source | 267 | 90660 | 62043 | 24519 | — |
| .tsx | source | 119 | 43662 | 31872 | 10104 | — |
| .ts | test | 232 | 63181 | 49728 | 9544 | — |
| .tsx | test | 167 | 52654 | 41678 | 7278 | — |
| .mjs | test | 1 | 227 | 150 | 56 | — |
| .js | example | 1 | 4 | 1 | 3 | — |
| .ts | example | 2 | 137 | 107 | 19 | — |
| .md | example | 1 | 57 | — | — | 240 |

</details>

**活跃度**

[![Issue 未关闭 154](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=154&color=737b86&logo=github)](https://github.com/omdsh-dev/DSH-better-sidebar/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 113](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=113&color=737b86&logo=github)](https://github.com/omdsh-dev/DSH-better-sidebar/issues?q=is%3Aissue+created%3A2026-11-01T04%3A48%3A20.777Z..2026-12-01T04%3A48%3A20.777Z) [![近30天关闭 114](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=114&color=737b86&logo=github)](https://github.com/omdsh-dev/DSH-better-sidebar/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-01T04%3A48%3A20.777Z..2026-12-01T04%3A48%3A20.777Z)



统计日期：2026-12-01。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：判断新版 DSH 会话工作台对文件定位和侧边分支有什么实际增量，并确定安全试用边界。

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 同一次会话里怎样沿原生侧栏或底部工作台定位当前工作树的文件？

**研究主题**：场景与需求、功能与机制、贡献与相对优势

#### 完整回答

目标用户是需要从当前 DSH 会话来回查看文件和差异的开发者。客户端在宿主右侧栏注册原生视图，并用同一个服务的 windowHost 注册留存窗口目的地；底部工作台另在会话标题栏注册展开控制。内建标签和预览也走同一注册服务，因此开发者可在原生侧栏或工作台内复查文件，避免仅凭外部编辑器里已经打开的同名项目猜测路径。宿主先用已附着会话的工作目录服务或会话头，再用存档头和默认路径，一部分文件处理还把路径解释到活跃 worktree。启动多个并行工作树时，应以实际解析路径和当前文件内容为验收标准，不能把会话标签名当文件身份。与外部编辑器和原生槽位相比，增量是同一会话中的入口和资源联动，编辑器仍是独立核对手段。

#### 证据与依据

**依据 1 · 源码核查**：[src/client/index.tsx:249-265](https://github.com/omdsh-dev/DSH-better-sidebar/blob/6e2d7f6dd48502b2a1559aeae82f1ac73826e1f4/src/client/index.tsx#L249-L265)

原生侧栏、窗口目标和侧聊覆盖注册在独立 effect。

<details>
<summary>查看原文（17行）</summary>

```text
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
    'dsh-better-sidebar: retained window native destinations',
  )
  // Cover the OFFICIAL side-conversation tab's content area (the public
  // `sidechat.conversation` slot). `inject` waits for the declaration, so this
  // stays inert on deployments without the official plugin.
  ctx.effect(
    () => registerOfficialSidechatCover(ctx),
```

</details>

**依据 2 · 源码核查**：[src/client/index.tsx:316-339](https://github.com/omdsh-dev/DSH-better-sidebar/blob/6e2d7f6dd48502b2a1559aeae82f1ac73826e1f4/src/client/index.tsx#L316-L339)

底部工作台控制和内建组件使用服务。

<details>
<summary>查看原文（24行）</summary>

```text
  // The bottom workbench's expand/collapse button in DSH's session header
  // (the header's corner seat belongs to the native sidebar's own control).
  ctx.effect(
    () => registerBottomToggle(ctx, sidebarStore),
    'dsh-better-sidebar: bottom-workbench toggle',
  )
  ctx.effect(
    () => () => { nativeSurface.dispose(); service.setSurface(undefined) },
    'dsh-better-sidebar: native right-Sidebar surface',
  )
  ctx.effect(
    () => registerContextDiagnosticsUI(ctx, diagnostics),
    'dsh-better-sidebar: context diagnostics surfaces',
  )
  // The controller holds a child fiber (its runtime-face integration) and a
  // pending-open timer; releasing both is what keeps a disabled plugin — and a
  // hot reload that activates a fresh one — from leaving the old one behind.
  ctx.effect(() => () => { diagnostics.dispose() }, 'dsh-better-sidebar: context diagnostics controller')
  // Register the plugin's own built-in tabs and viewers through the same
  // service (eating our own dogfood). The disposer unregisters them on
  // fiber disposal (HMR-safe).
  ctx.effect(
    () => registerBuiltins(ctx, service),
    'dsh-better-sidebar: register built-in tabs and viewers',
```

</details>

**依据 3 · 源码核查**：[src/index.ts:253-281](https://github.com/omdsh-dev/DSH-better-sidebar/blob/6e2d7f6dd48502b2a1559aeae82f1ac73826e1f4/src/index.ts#L253-L281)

会话工作目录的取值顺序。

<details>
<summary>查看原文（29行）</summary>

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
    }
  }
  const defaultDirectory = ctx.get('workingDirectory')?.defaultDirectory
  if (defaultDirectory !== undefined && defaultDirectory !== '') return requireAbsolute(defaultDirectory)
  if (clientCwd !== undefined && clientCwd !== '') {
    try {
      return requireAbsolute(clientCwd)
    } catch {
      throw new SidebarError('bad-request', `invalid working directory "${clientCwd}"`)
    }
  }
  return process.cwd()
```

</details>

**依据 4 · 源码核查**：[src/index.ts:1689-1709](https://github.com/omdsh-dev/DSH-better-sidebar/blob/6e2d7f6dd48502b2a1559aeae82f1ac73826e1f4/src/index.ts#L1689-L1709)

写入从会话目录继续定位活跃 worktree。

<details>
<summary>查看原文（21行）</summary>

```text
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
```

</details>

#### 缺口

- 未衡量在两工作树同名文件场景的实际误开率。
  **影响**：当前增量限于可追踪联动，不能宣称减少了误开。
  **进一步探讨**：在两个可丢弃工作树中用不同标记内容核对界面和磁盘目标。

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 连接鉴权、工作目录和文件保存分别能保证什么？

**研究主题**：功能与机制、缺陷与关键质疑、依赖、兼容与流程、工程质量与复用

#### 完整回答

新版挂载把浏览器请求许可交给宿主注入的 connection.authentication，连接提供者不存在时抛错，请求被拒后写路由返回拒绝。通过请求层检查后，文件处理先解析会话与 worktree，再把目标正规化。目标解析只保证绝对形式，不实施工作树包含校验，实际可达范围受宿主 OS 用户权限约束。保存路由根据客户端是否给出有限数字 mtime 决定是否带版本条件。保存函数在写前检查旧时间，随后用临时文件和改名替换，能避免常见半写，并报告已发现的外部更新。先检查再改名之间没有原子版本锁，不能保证同时编辑者的后到写入被识别。只读试用并不能证明共享开发环境的写入隔离。

#### 证据与依据

**依据 1 · 源码核查**：[src/index.ts:1270-1282](https://github.com/omdsh-dev/DSH-better-sidebar/blob/6e2d7f6dd48502b2a1559aeae82f1ac73826e1f4/src/index.ts#L1270-L1282)

连接提供者负责批准，无提供者抛错。

<details>
<summary>查看原文（13行）</summary>

```text
  /** `admit` refuses by carrying `rejection`; nothing else counts as a refusal. */
  const admitted = (verdict: unknown): boolean =>
    !(verdict !== null && typeof verdict === 'object' && 'rejection' in verdict)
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

**依据 2 · 源码核查**：[src/index.ts:1677-1715](https://github.com/omdsh-dev/DSH-better-sidebar/blob/6e2d7f6dd48502b2a1559aeae82f1ac73826e1f4/src/index.ts#L1677-L1715)

写路由连接检查、工作树解析和可选 mtime。

<details>
<summary>查看原文（39行）</summary>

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
      } catch (error) {
        writeError(res, error)
      }
    },
  }), 'dsh-better-sidebar: /sidebar/write route')
```

</details>

**依据 3 · 源码核查**：[src/path-security.ts:24-41](https://github.com/omdsh-dev/DSH-better-sidebar/blob/6e2d7f6dd48502b2a1559aeae82f1ac73826e1f4/src/path-security.ts#L24-L41)

路径正规化和输入范围。

<details>
<summary>查看原文（18行）</summary>

```text
/**
 * The single resolution primitive: session-relative targets resolve under the
 * session cwd, absolute targets stay absolute, and the result is `resolve()`d
 * (lexical `..` collapse). Throws fs-error for a non-absolute result.
 */
export function resolveTarget(cwd: string, target: string): string {
  // #713: `~` names the user's home directory, not a session-relative path —
  // expand it before the join so it is not pasted after the cwd (ENOENT).
  const homeExpanded = target === '~' || target.startsWith('~/') || target.startsWith('~\\')
    ? join(homedir(), target.slice(1))
    : target
  // #646: the ecosystem passes session-relative targets (e.g. `openFile(scope,
  // 'pastes/x.txt')` keeps `pastes/x.txt` in the tab). Join them onto the
  // session cwd before the absolute check so every entry point (fs.read /
  // write / rename / remove / upload, media, html) shares ONE contract.
  const joined = isAbsolute(homeExpanded) ? homeExpanded : join(cwd, homeExpanded)
  return requireAbsolute(resolveSessionPath(cwd, joined))
}
```

</details>

**依据 4 · 源码核查**：[src/fs-operations.ts:221-259](https://github.com/omdsh-dev/DSH-better-sidebar/blob/6e2d7f6dd48502b2a1559aeae82f1ac73826e1f4/src/fs-operations.ts#L221-L259)

版本检查与临时文件改名分步执行。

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
  } catch (error) {
    await rm(tmp, { force: true }).catch(() => {})
    throw new SidebarError('fs-error', `cannot write "${absolute}": ${error instanceof Error ? error.message : String(error)}`, 400)
  }
  invalidateDirectoryCache(dirname(absolute))
  // The fresh baseline the client adopts after a successful save.
  const mtimeMs = await stat(absolute).then(info => info.mtimeMs).catch(() => undefined)
  return { ...(mtimeMs !== undefined ? { mtimeMs } : {}) }
```

</details>

#### 缺口

- 未运行特定部署的认证中间件或多写者演练。
  **影响**：对共享部署或重要文件无法宣称安全写入。
  **进一步探讨**：先核对宿主连接策略与账号读写范围，再使用可丢弃文件验证冲突提示。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 官方侧聊和原有子 Agent 路径何时采用，草稿会怎样衔接？

**研究主题**：功能与机制、贡献与相对优势、缺陷与关键质疑

#### 完整回答

新版可用官方侧聊须同时选中官方偏好，并从宿主右侧栏注册表确认官方侧聊类型的登记者。启用后调用宿主 sessions.fork，标记为 side，并用宿主面板资源打开子会话。要预填草稿时，定时等待宿主会话作用域存在且输入面可设置，至多尝试 40 次，每次间隔 50 毫秒；不额外保留一份子会话引用。该分支欠缺 fork 或打开能力时抛错，没有同调用内的自动改道。没有选择可用的官方引擎时，本插件通过自身 sidechatStart 开子 Agent 线程、预填草稿并打开插件视图。官方分支沿用宿主 fork 和 composer，旧分支由插件管理线程，不能把两者截点、草稿持久性或后续执行当成一样。已见源码只支持条件切换和可见入口，宿主实际选取的历史截点需独立核对。

#### 证据与依据

**依据 1 · 源码核查**：[src/client/sidechat-official.tsx:86-105](https://github.com/omdsh-dev/DSH-better-sidebar/blob/6e2d7f6dd48502b2a1559aeae82f1ac73826e1f4/src/client/sidechat-official.tsx#L86-L105)

官方注册类型和用户偏好共同决定启用。

<details>
<summary>查看原文（20行）</summary>

```text
export function officialSidechatInstalled(ctx: Context): boolean {
  // Unit harnesses build partial contexts (the settings rows read this through
  // the descriptor closure); a context without the service registry simply has
  // no official plugin.
  if (typeof ctx.get !== 'function') return false
  const tabs = ctx.get('sidebarRightTabs') as unknown as OfficialTabRegistry | undefined
  if (tabs === undefined || typeof tabs.get !== 'function') return false
  try {
    return tabs.get('sidechat')?.id === OFFICIAL_SIDECHAT_PLUGIN_ID
    /* v8 ignore next 3 -- a registry that throws on `get` can never be trusted */
  } catch {
    return false
  }
}

/** Whether the plugin should use the official engine for a new side chat. */
export function sidechatUsesOfficialEngine(ctx: Context): boolean {
  const service = ctx.get('betterSidebar')
  if (service === undefined) return false
  return sidechatEngineOf(service.getSnapshot().prefs) === 'official' && officialSidechatInstalled(ctx)
```

</details>

**依据 2 · 源码核查**：[src/client/sidechat-official.tsx:117-135](https://github.com/omdsh-dev/DSH-better-sidebar/blob/6e2d7f6dd48502b2a1559aeae82f1ac73826e1f4/src/client/sidechat-official.tsx#L117-L135)

有界等待宿主子会话后的草稿写入。

<details>
<summary>查看原文（19行）</summary>

```text
function seedOfficialDraft(ctx: Context, childId: string, text: string): void {
  if (text === '') return
  let attempts = 0
  const attempt = (): void => {
    attempts += 1
    const sessions = ctx.get('sessions') as unknown as OfficialSessions | undefined
    const conversation = ctx.get('conversation')
    const scope = sessions?.scope?.(childId)
    if (scope !== undefined && conversation?.input?.for !== undefined) {
      try {
        conversation.input.for(scope).setDraft(text)
        return
      } catch {
        // Not retained YET (the tab has not mounted): retry below.
      }
    }
    if (attempts < 40) globalThis.setTimeout(attempt, 50)
  }
  globalThis.setTimeout(attempt, 0)
```

</details>

**依据 3 · 源码核查**：[src/client/sidechat-official.tsx:151-184](https://github.com/omdsh-dev/DSH-better-sidebar/blob/6e2d7f6dd48502b2a1559aeae82f1ac73826e1f4/src/client/sidechat-official.tsx#L151-L184)

对照宿主 fork 与插件线程创建。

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

**依据 4 · 源码核查**：[src/client/index.tsx:261-267](https://github.com/omdsh-dev/DSH-better-sidebar/blob/6e2d7f6dd48502b2a1559aeae82f1ac73826e1f4/src/client/index.tsx#L261-L267)

覆盖官方侧聊内容区走独立宿主槽位。

```text
  // Cover the OFFICIAL side-conversation tab's content area (the public
  // `sidechat.conversation` slot). `inject` waits for the declaration, so this
  // stays inert on deployments without the official plugin.
  ctx.effect(
    () => registerOfficialSidechatCover(ctx),
    'dsh-better-sidebar: official side-chat cover',
  )
```

#### 缺口

- 未观测从子会话打开到客户端草稿出现的实际结果。
  **影响**：宿主接线可追踪，但不能承诺慢挂载时草稿仍保留。
  **进一步探讨**：以会话确有完成轮次的场景对照两种引擎，分别记截点、草稿和重新打开行为。

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 扩展服务和原生插件在新版宿主下如何装配，撤销的范围到哪？

**研究主题**：依赖、兼容与流程、工程质量与复用、缺陷与关键质疑

#### 完整回答

包主入口和 Web 子入口由独立构建导出，清单要求 DSH >=0.2.3-alpha.3 <0.3.0，原先 0.2.2-rc.2 兼容判断不适用于该版。客户端注册动作把 dispose 回传给宿主 effect；服务拒绝重复的扩展 ID，只删除当前仍指向本描述符的项，从而可让独立插件收回自己的标签或预览。包级重复挂载另由 Cordis patch 的有序查询处理：当前行只能观察已处理的其他启用挂载。应区分扩展释放和宿主双挂载，后者受堆栈顺序影响，不能仅靠前者解决。未复核所有外部扩展组合，新窗口与官方侧聊各有独立注册点。

#### 证据与依据

**依据 1 · 源码核查**：[package.json:13-61](https://github.com/omdsh-dev/DSH-better-sidebar/blob/6e2d7f6dd48502b2a1559aeae82f1ac73826e1f4/package.json#L13-L61)

主入口、客户端、配置范围及补丁声明。

<details>
<summary>查看原文（49行）</summary>

```text
  "main": "lib/index.js",
  "types": "lib/types/index.d.ts",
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
    "./client/api": {
      "types": "./lib/types/client/service.d.ts",
      "default": "./lib/client.js"
    },
    "./src/*": "./src/*",
    "./icon": "./icon.svg",
    "./package.json": "./package.json",
    "./locale/*.json": "./locale/*.json"
  },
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
  },
```

</details>

**依据 2 · 源码核查**：[tsdown.config.ts:385-424](https://github.com/omdsh-dev/DSH-better-sidebar/blob/6e2d7f6dd48502b2a1559aeae82f1ac73826e1f4/tsdown.config.ts#L385-L424)

宿主及两个客户端分发目标的构建映射。

<details>
<summary>查看原文（40行）</summary>

```text

export default [
  {
    entry: { index: 'src/index.ts' },
    outDir: 'lib',
    format: ['esm'],
    platform: 'node',
    target: 'es2024',
    fixedExtension: false,
    dts: false,
    // clean stays off: the build script removes lib/ wholesale before tsc, so
    // a tsdown clean here would wipe the lib/types declarations tsc just
    // emitted (and `watch` must never touch them).
    clean: false,
    // Share the clue ERROR class with the published `./clues` artifact
    // instead of inlining a second copy; the rest of the clue code stays
    // inlined so it shares the host's fs module state (see cluesSharedError).
    plugins: [cluesSharedError()],
  },
  // Public clue entry (package subpath `./clues`): the node-only host vocabulary
  // + service + built-in local source other plugins register against. It is a
  // separate artifact so a consumer never has to load the whole sidebar host.
  {
    entry: { clues: 'src/clues/index.ts' },
    outDir: 'lib',
    format: ['esm'],
    platform: 'node',
    target: 'es2024',
    fixedExtension: false,
    dts: false,
    clean: false,
  },
  // Official profile channel: bundle id = package name (package.json `name`).
  clientBundle('dsh-better-sidebar', 'client.js'),
  // Third-party registry channel: bundle id = the market manifest's id
  // (dsh.plugin.json). DSH never reads that file — the official profile
  // channel is the package-name bundle above, declared through
  // package.json's `dsh.bundle.patch`.
  clientBundle('dsh-external/dsh-better-sidebar', 'client-registry.js'),
  // Lazy chunks: shared by both channels, fetched on first use through the
```

</details>

**依据 3 · 源码核查**：[cordis.patch.yml:26-42](https://github.com/omdsh-dev/DSH-better-sidebar/blob/6e2d7f6dd48502b2a1559aeae82f1ac73826e1f4/cordis.patch.yml#L26-L42)

重复挂载条件和依赖顺序。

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

**依据 4 · 源码核查**：[src/client/service.ts:1218-1244](https://github.com/omdsh-dev/DSH-better-sidebar/blob/6e2d7f6dd48502b2a1559aeae82f1ac73826e1f4/src/client/service.ts#L1218-L1244)

扩展描述符独占和身份绑定释放。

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

**依据 5 · 源码核查**：[src/client/index.tsx:316-339](https://github.com/omdsh-dev/DSH-better-sidebar/blob/6e2d7f6dd48502b2a1559aeae82f1ac73826e1f4/src/client/index.tsx#L316-L339)

插件退出时释放工作台相关注册。

<details>
<summary>查看原文（24行）</summary>

```text
  // The bottom workbench's expand/collapse button in DSH's session header
  // (the header's corner seat belongs to the native sidebar's own control).
  ctx.effect(
    () => registerBottomToggle(ctx, sidebarStore),
    'dsh-better-sidebar: bottom-workbench toggle',
  )
  ctx.effect(
    () => () => { nativeSurface.dispose(); service.setSurface(undefined) },
    'dsh-better-sidebar: native right-Sidebar surface',
  )
  ctx.effect(
    () => registerContextDiagnosticsUI(ctx, diagnostics),
    'dsh-better-sidebar: context diagnostics surfaces',
  )
  // The controller holds a child fiber (its runtime-face integration) and a
  // pending-open timer; releasing both is what keeps a disabled plugin — and a
  // hot reload that activates a fresh one — from leaving the old one behind.
  ctx.effect(() => () => { diagnostics.dispose() }, 'dsh-better-sidebar: context diagnostics controller')
  // Register the plugin's own built-in tabs and viewers through the same
  // service (eating our own dogfood). The disposer unregisters them on
  // fiber disposal (HMR-safe).
  ctx.effect(
    () => registerBuiltins(ctx, service),
    'dsh-better-sidebar: register built-in tabs and viewers',
```

</details>

#### 缺口

- 未在所有宿主分发渠道和聚合包顺序进行真实装载。
  **影响**：升级时不能沿用旧宿主或任意顺序的安装结论。
  **进一步探讨**：用干净 profile 和真实包核对已有挂载，再确认卸载后的原生入口。

<a id="research-q05"></a>

<a id="detail-section-15"></a>

### Q05 · 哪些小范围任务足以决定是否继续用工作台，怎样验证显示来源是否有价值？

**研究主题**：采用判断、新假设与验证、效果与总成本

#### 完整回答

先在独立低权限 profile 对两个同名测试文件做只读定位，同时记下会话、worktree 与实际路径。合格结果是两种入口打开同一个预期文件，且可以退回编辑器复核。另用已完成轮次的个人会话试侧聊，核查引擎、继承范围以及草稿。官方 fork 能力不可用，或文件目标无法确认时回到原生工具和编辑器。初次需要额外核对宿主版本、重复安装和默认引擎；持续成本取决于预览加载、路径复查及标签维护，尚未测量。可验证假设是把会话与 worktree 来源标在文件旁能减少同名文件误开。对照现有界面记录打开正确文件的比例与耗时，若提示没有提高正确率或复核步骤抵消收益，就放弃这个改动。

#### 证据与依据

**依据 1 · 源码核查**：[src/index.ts:253-281](https://github.com/omdsh-dev/DSH-better-sidebar/blob/6e2d7f6dd48502b2a1559aeae82f1ac73826e1f4/src/index.ts#L253-L281)

工作目录状态有不同来源，可形成待核验的来源标记。

<details>
<summary>查看原文（29行）</summary>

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
    }
  }
  const defaultDirectory = ctx.get('workingDirectory')?.defaultDirectory
  if (defaultDirectory !== undefined && defaultDirectory !== '') return requireAbsolute(defaultDirectory)
  if (clientCwd !== undefined && clientCwd !== '') {
    try {
      return requireAbsolute(clientCwd)
    } catch {
      throw new SidebarError('bad-request', `invalid working directory "${clientCwd}"`)
    }
  }
  return process.cwd()
```

</details>

**依据 2 · 源码核查**：[src/client/index.tsx:249-265](https://github.com/omdsh-dev/DSH-better-sidebar/blob/6e2d7f6dd48502b2a1559aeae82f1ac73826e1f4/src/client/index.tsx#L249-L265)

可以分别试原生工作台和新版侧聊接线。

<details>
<summary>查看原文（17行）</summary>

```text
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
    'dsh-better-sidebar: retained window native destinations',
  )
  // Cover the OFFICIAL side-conversation tab's content area (the public
  // `sidechat.conversation` slot). `inject` waits for the declaration, so this
  // stays inert on deployments without the official plugin.
  ctx.effect(
    () => registerOfficialSidechatCover(ctx),
```

</details>

**依据 3 · 源码核查**：[src/client/sidechat-official.tsx:151-184](https://github.com/omdsh-dev/DSH-better-sidebar/blob/6e2d7f6dd48502b2a1559aeae82f1ac73826e1f4/src/client/sidechat-official.tsx#L151-L184)

引擎区分及官方分支能力条件。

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

#### 缺口

- 没有同任务的耗时、误开率或持续资源成本记录。
  **影响**：只支持有独立回退的小范围试用。
  **进一步探讨**：用同一组文件及会话交替开展两种流程，保存路径判据、总耗时和异常退出。

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)
