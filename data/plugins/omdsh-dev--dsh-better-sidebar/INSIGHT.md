# dsh-better-sidebar

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

源码版本：[4306b05](https://github.com/omdsh-dev/DSH-better-sidebar/tree/4306b053bee98a5e6c5ea6285a4d697adea4f28d)

<!-- BEGIN META -->
[![GitHub ★ 5,511](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=5%2C511&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/omdsh-dev/DSH-better-sidebar) [![npm 30d 326,645](https://img.shields.io/static/v1?label=npm+30d&message=326%2C645&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-better-sidebar) [![最新发布 2026-12-13](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-13&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-better-sidebar)
<!-- END META -->

> **功能**：为 DSH 增加可配置侧栏与底部工作台，提供文件编辑、侧聊和时间线入口。

> **亮点**：侧栏保存会把草稿的修改时间交给宿主核对，切换文档后还会检查迟到回执属于哪个视图。[Q03](#research-q03)

> **主要限制**：连接通过、目标路径正确和文件版本一致是三个条件。无时间基线时少一层检查，共享写入也没有自动合并保证。[Q02](#research-q02) [Q03](#research-q03)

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
  - [Q01 · 为什么要把文件和会话工具放在同一侧栏？](#detail-section-11)
  - [Q02 · 已连接到宿主，保存时就一定对应预想的目录吗？](#detail-section-12)
  - [Q03 · 侧栏能否识别外部改动，切换文件时旧回执会串到新文件吗？](#detail-section-13)
  - [Q04 · 怎样试用才能保留退出路径？](#detail-section-14)
  - [Q05 · 在保存前展示实际根目录来源有帮助吗？](#detail-section-15)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：处理多个会话时，开发者可在 DSH 侧栏查看项目文件、修改草稿并切回任务进度。

独立编辑器适合固定工作区；从多个对话切换时需要手工确认文件所在项目。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 工作台 | 集中标签及查看器 | 要求宿主槽位 |
| 文本编辑 | 保存时核对修改时间 | 取决于草稿基线 |
| 时间线 | 按偏好接管 | 依赖原入口 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| 宿主 Web 服务、会话和连接 | 必需 | 接收文件操作 | 无法按预期写入 |
| Web 界面槽位 | 界面需要 | 显示工作台 | 可能无法接管 |
| 目标文件权限 | 保存需要 | 写入临时文件并替换 | 需恢复草稿 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 准备 | 用户复制测试目录 | 保留可比对版本 |
| 加载 | 宿主挂载工作台 | 核对偏好和标签 |
| 编辑 | 用户核对目标后修改 | 冲突时暂停并比对 |
| 验收 | 从磁盘读回 | 保全未保存内容后退出 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次使用 | 安装资源与副本空间，金额未知 | 检查插件与槽位 | 耗时未测 |
| 持续使用 | 内存及文件读写成本未知 | 复核路径及版本 | 切换频率影响负担 |
| 失败恢复 | 备份空间需求未知 | 比对冲突并恢复草稿 | 恢复时长未知 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 编辑检查 | 可识别部分外部改动 | 并发冲突实际覆盖率 |
| 界面接管 | 时间线可以释放 | 其他插件组合兼容性 |

> **思考**：连接通过、目标路径正确和文件版本一致是三个条件。无时间基线时少一层检查，共享写入也没有自动合并保证。[Q02](#research-q02) [Q03](#research-q03)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：侧栏保存会把草稿的修改时间交给宿主核对，切换文档后还会检查迟到回执属于哪个视图。[Q03](#research-q03)

按实例清理标签、按视图核对保存结果，都能限制过期操作影响新界面。移植仍需宿主提供会话目录和版本信息。[Q01](#research-q01) [Q03](#research-q03)

<a id="detail-section-5"></a>

### 1.4 主要限制

连接通过、目标路径正确和文件版本一致是三个条件。无时间基线时少一层检查，共享写入也没有自动合并保证。[Q02](#research-q02) [Q03](#research-q03)

<a id="detail-section-6"></a>

### 1.5 使用建议

用项目副本分别验证同名文件、外部修改和草稿保留。遇到目录不明或多人并发改动，先保存独立草稿，再回到外部编辑器。[Q04](#research-q04)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

源码支持界面接管和有条件的冲突检查，节时和减少误改尚待验证。

- 已检查：作者 README、包清单、源码路径 README.md、package.json、cordis.patch.yml、src/client/index.tsx、src/client/service.ts、src/client/sidechat/SidechatOfficial.tsx、src/client/timeline/OfficialCover.tsx、src/index.ts、src/host/routes/http-routes.ts、src/host/session-cwd.ts、src/host/fs/active-worktree.ts、src/client/editor/TextEditor.tsx、src/client/shell/api.ts、src/host/fs/fs-operations.ts 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：核查侧栏注册、官方槽位与文本编辑路径，不评价所有内置工具或外部插件。
- 下一步：在可恢复目录交替切换文档，比较提交内容、磁盘差异和时间线退出效果。

**分析版本**

- **仓库**：[omdsh-dev/DSH-better-sidebar](https://github.com/omdsh-dev/DSH-better-sidebar)
- **版本号**：0.35.1（[固定提交 4306b05](https://github.com/omdsh-dev/DSH-better-sidebar/tree/4306b053bee98a5e6c5ea6285a4d697adea4f28d)）
- **版本日期**：2026-12-13（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

在同名标签旁显示根目录来源，检验能否减少跨会话误改，同时避免每次保存都要求确认。[Q05](#research-q05)

在可恢复目录交替切换文档，比较提交内容、磁盘差异和时间线退出效果。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 19 | 5479 | — | — | 174489 |
| .mjs | source | 8 | 942 | 689 | 205 | — |
| .js | source | 1 | 102 | 67 | 32 | — |
| .ts | source | 273 | 88302 | 61055 | 23175 | — |
| .tsx | source | 125 | 45798 | 34208 | 9761 | — |
| .ts | test | 231 | 58920 | 46265 | 9069 | — |
| .tsx | test | 135 | 44474 | 36268 | 5256 | — |
| .mjs | test | 1 | 227 | 150 | 56 | — |
| .js | example | 1 | 4 | 1 | 3 | — |
| .ts | example | 2 | 137 | 107 | 19 | — |
| .md | example | 1 | 57 | — | — | 240 |

</details>

**活跃度**

[![Issue 未关闭 159](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=159&color=737b86&logo=github)](https://github.com/omdsh-dev/DSH-better-sidebar/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 85](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=85&color=737b86&logo=github)](https://github.com/omdsh-dev/DSH-better-sidebar/issues?q=is%3Aissue+created%3A2026-11-17T10%3A54%3A07.468Z..2026-12-17T10%3A54%3A07.468Z) [![近30天关闭 83](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=83&color=737b86&logo=github)](https://github.com/omdsh-dev/DSH-better-sidebar/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-17T10%3A54%3A07.468Z..2026-12-17T10%3A54%3A07.468Z)



统计日期：2026-12-17。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：在多会话中使用侧栏编辑文件，如何确认写入目标和版本？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 为什么要把文件和会话工具放在同一侧栏？

**研究主题**：场景与需求、功能与机制、贡献与相对优势、依赖、兼容与流程

#### 完整回答

同时跟进多个代码任务的人，常从会话中的路径跳到外部编辑器，再回到对话核对修改。若多个目录有同名文件，第一步就要确认编辑器指向正确工作区。这个工作台把界面和查看器接到共用服务，内置标签也走注册流程。重复标识会报错，释放标签时只移除对应实例。相比自建一排独立链接，入口有共同的注册和清理规则。

补丁会考虑同名的已启用实例。Web 客户端注册原生界面，并尝试覆盖官方侧聊与时间线槽位。时间线跟随偏好装载或释放，侧聊注册异常时留下空清理函数。接管只说明入口发生变化，仍需原宿主与对应服务提供会话能力。熟悉外部编辑器且只维护单个项目的人可能不值得迁移。

#### 证据与依据

**依据 1 · 作者声明**：[README.md:3-4](https://github.com/omdsh-dev/DSH-better-sidebar/blob/4306b053bee98a5e6c5ea6285a4d697adea4f28d/README.md#L3-L4)

项目对侧栏和底部工作台的描述

```text
  <h1>dsh-better-sidebar</h1>
  <p><b>A genuinely better sidebar &amp; bottom workbench for DeepSeek Harness — an out-of-the-box dev workbench, deeply customizable with one-click fallback to official tabs</b></p>
```

**依据 2 · 源码核查**：[package.json:42-55](https://github.com/omdsh-dev/DSH-better-sidebar/blob/4306b053bee98a5e6c5ea6285a4d697adea4f28d/package.json#L42-L55)

声明 Web 服务

<details>
<summary>查看原文（14行）</summary>

```text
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
```

</details>

**依据 3 · 源码核查**：[cordis.patch.yml:39-42](https://github.com/omdsh-dev/DSH-better-sidebar/blob/4306b053bee98a5e6c5ea6285a4d697adea4f28d/cordis.patch.yml#L39-L42)

插入条件

```text
- insert:
    - id: better-sidebar
      name: 'dsh-better-sidebar'
      disabled: !!js "[...ctx.loader.entries()].some((e) => e.options.name === 'dsh-better-sidebar' && e.options.id !== 'better-sidebar' && !e.disabled)"
```

**依据 4 · 源码核查**：[src/client/index.tsx:251-258](https://github.com/omdsh-dev/DSH-better-sidebar/blob/4306b053bee98a5e6c5ea6285a4d697adea4f28d/src/client/index.tsx#L251-L258)

原生界面注册

```text
  const diagnostics = createContextDiagnosticsHost(ctx)
  ctx.effect(
    () => registerNativeSurface({
      ctx, store: sidebarStore, service, records: nativeRecords, diagnostics,
      guideCatalog: nativeGuide.catalog,
      hostTabs: nativeHostTabs.catalog,
      reportFailure: (phase, error) => { fail(`native ${phase}`, error) },
    }),
```

**依据 5 · 源码核查**：[src/client/index.tsx:374-375](https://github.com/omdsh-dev/DSH-better-sidebar/blob/4306b053bee98a5e6c5ea6285a4d697adea4f28d/src/client/index.tsx#L374-L375)

内置标签进入共享服务

```text
    () => registerBuiltins(ctx, service),
    'dsh-better-sidebar: register built-in tabs and viewers',
```

**依据 6 · 源码核查**：[src/client/service.ts:1356-1377](https://github.com/omdsh-dev/DSH-better-sidebar/blob/4306b053bee98a5e6c5ea6285a4d697adea4f28d/src/client/service.ts#L1356-L1377)

检查标识与清理

<details>
<summary>查看原文（22行）</summary>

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
```

</details>

**依据 7 · 源码核查**：[src/client/index.tsx:268-270](https://github.com/omdsh-dev/DSH-better-sidebar/blob/4306b053bee98a5e6c5ea6285a4d697adea4f28d/src/client/index.tsx#L268-L270)

挂载侧聊

```text
  ctx.effect(
    () => registerOfficialSidechatCover(ctx),
    'dsh-better-sidebar: official side-chat cover',
```

**依据 8 · 源码核查**：[src/client/sidechat/SidechatOfficial.tsx:282-293](https://github.com/omdsh-dev/DSH-better-sidebar/blob/4306b053bee98a5e6c5ea6285a4d697adea4f28d/src/client/sidechat/SidechatOfficial.tsx#L282-L293)

覆盖失败分支

<details>
<summary>查看原文（12行）</summary>

```text
export function registerOfficialSidechatCover(ctx: Context): () => void {
  try {
    return ctx.slots.inject('sidechat.conversation', () => ctx.slots.register({
      name: 'sidechat.conversation',
      // Lower than the official plugin's default 0: the slot renders the
      // LOWEST priority (shadowing), so this occupant wins.
      priority: -1,
    }, OfficialSidechatConversation))
  } catch (error) {
    console.error('[dsh-better-sidebar] official side-chat cover registration failed:', error)
    return () => {}
  }
```

</details>

**依据 9 · 源码核查**：[src/client/index.tsx:306-308](https://github.com/omdsh-dev/DSH-better-sidebar/blob/4306b053bee98a5e6c5ea6285a4d697adea4f28d/src/client/index.tsx#L306-L308)

挂载时间线

```text
  ctx.effect(
    () => registerOfficialTimelineCover(ctx, sidebarStore),
    'dsh-better-sidebar: official timeline cover',
```

**依据 10 · 源码核查**：[src/client/timeline/OfficialCover.tsx:96-104](https://github.com/omdsh-dev/DSH-better-sidebar/blob/4306b053bee98a5e6c5ea6285a4d697adea4f28d/src/client/timeline/OfficialCover.tsx#L96-L104)

按会话传递状态

```text
      disposeSlot = ctx.slots.inject('sidebar.right.pane.tab', () => ctx.slots.register({
        name: 'sidebar.right.pane.tab',
        key: OFFICIAL_TIMELINE_PLUGIN_ID,
        priority: -1,
        inject: (sessionId: string) => ({ ctx, store, sessionId, viewStore }),
      }, OfficialTimelineCover))
    } catch (error) {
      console.error('[dsh-better-sidebar] official timeline cover registration failed:', error)
      disposeSlot = undefined
```

**依据 11 · 源码核查**：[src/client/timeline/OfficialCover.tsx:119-130](https://github.com/omdsh-dev/DSH-better-sidebar/blob/4306b053bee98a5e6c5ea6285a4d697adea4f28d/src/client/timeline/OfficialCover.tsx#L119-L130)

偏好变化控制释放

<details>
<summary>查看原文（12行）</summary>

```text
  const sync = (enabled: boolean): void => {
    if (enabled) mountSlot()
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

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 已连接到宿主，保存时就一定对应预想的目录吗？

**研究主题**：功能与机制、缺陷与关键质疑、依赖、兼容与流程

#### 完整回答

写入路由先经过连接准入，再检查请求方法，并要求会话标识与文件路径。连接获准只回答当前请求能否继续。宿主优先看活动会话工作目录或头部，随后尝试持久头部。没有可用记录时还有默认目录、客户端给出的绝对目录和进程所在目录，非法的相对持久路径会被拒绝。

写入前还要解析活动工作树。显式绝对覆盖值可优先采用，未附着的会话在没有覆盖时直接返回基础目录。于是同一相对路径在不同会话和运行条件下可能指向不同文件。应核对会话、实际根目录及文件内容，尤其不能仅凭登录成功或同名标签判断写入目标。

#### 证据与依据

**依据 1 · 源码核查**：[src/index.ts:61-61](https://github.com/omdsh-dev/DSH-better-sidebar/blob/4306b053bee98a5e6c5ea6285a4d697adea4f28d/src/index.ts#L61-L61)

宿主依赖

```text
export const inject = ['webServer', 'sessions', 'connection', 'tools']
```

**依据 2 · 源码核查**：[src/index.ts:87-95](https://github.com/omdsh-dev/DSH-better-sidebar/blob/4306b053bee98a5e6c5ea6285a4d697adea4f28d/src/index.ts#L87-L95)

连接准入依赖认证服务

```text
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

**依据 3 · 源码核查**：[src/index.ts:179-186](https://github.com/omdsh-dev/DSH-better-sidebar/blob/4306b053bee98a5e6c5ea6285a4d697adea4f28d/src/index.ts#L179-L186)

传入检查函数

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

**依据 4 · 源码核查**：[src/host/routes/http-routes.ts:238-258](https://github.com/omdsh-dev/DSH-better-sidebar/blob/4306b053bee98a5e6c5ea6285a4d697adea4f28d/src/host/routes/http-routes.ts#L238-L258)

准入、方法与目标解析

<details>
<summary>查看原文（21行）</summary>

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
```

</details>

**依据 5 · 源码核查**：[src/host/session-cwd.ts:92-120](https://github.com/omdsh-dev/DSH-better-sidebar/blob/4306b053bee98a5e6c5ea6285a4d697adea4f28d/src/host/session-cwd.ts#L92-L120)

目录优先级

<details>
<summary>查看原文（29行）</summary>

```text
export async function sessionCwdOf(ctx: Context, sessionId: string, clientCwd?: string): Promise<string> {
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

**依据 6 · 源码核查**：[src/host/fs/active-worktree.ts:504-516](https://github.com/omdsh-dev/DSH-better-sidebar/blob/4306b053bee98a5e6c5ea6285a4d697adea4f28d/src/host/fs/active-worktree.ts#L504-L516)

工作树覆盖与非活动分支

<details>
<summary>查看原文（13行）</summary>

```text
export async function activeWorktreeRootOf(ctx: Context, sessionId: string, base: string): Promise<string> {
  if (base === '') return base
  const override = (process.env[ACTIVE_ROOT_OVERRIDE_ENV] ?? '').trim()
  if (override !== '' && isAbsolute(override)) return requireAbsolute(override)
  // A detached session has no live event log, and folding its STORED one means
  // decoding the whole artifact (39 MB here) for a follow-the-agent nicety the
  // workspace address already answers: while cold, the session's header cwd IS
  // the root. Attaching the session re-enables the fold on the next ask.
  if (ctx.sessions.get(sessionId) === undefined) return base
  // The comparison is on the raw base, so a session whose caller switched base
  // (a committed working_directory change) never reuses the other
  // one's root.
  const directoryEpoch = directoryEpochOf(ctx, sessionId)
```

</details>

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 侧栏能否识别外部改动，切换文件时旧回执会串到新文件吗？

**研究主题**：工程质量与复用、缺陷与关键质疑、贡献与相对优势

#### 完整回答

编辑器保存时提交草稿基于的修改时间。路由仅在解析出有限数值时传入该条件，写入实现会在时间不同或文件已消失时返回冲突。客户端检查当前视图是否仍是发起保存的视图，随后才更新版本或标记冲突。这样能减少切换文件后误显示上一次保存状态的机会。没有基线时缺少这道检查。每次写入使用独立临时文件再改名，比较与改名之间仍有间隔，不能据此认定并发保存会合并内容。

另一个可见变化是拖选时隐藏操作浮窗，松手后按设置重新显示。这改变了选区操作的时机，是否减少遮挡还需在实际窗口验证。浮窗反馈与落盘成功相互独立。

#### 证据与依据

**依据 1 · 源码核查**：[src/client/editor/TextEditor.tsx:905-916](https://github.com/omdsh-dev/DSH-better-sidebar/blob/4306b053bee98a5e6c5ea6285a4d697adea4f28d/src/client/editor/TextEditor.tsx#L905-L916)

传入修改时间并核对视图

<details>
<summary>查看原文（12行）</summary>

```text
    api.fsWrite(scope, path, text, mtimeRef.current ?? null).then((result) => {
      savingRef.current = false
      // A file switch during the write destroys `view` and re-seats viewRef on
      // the NEW document. This result then belongs to the OLD file: write
      // nothing else, or A's text / save state / mtime leak into B. The save
      // lock is already released above so B can still save.
      if (viewRef.current !== view) return
      // Adopt the fresh baseline the host reports (absent on a stat failure —
      // keep the old one, the next save just re-checks).
      if (typeof result.mtimeMs === 'number') mtimeRef.current = result.mtimeMs
      savedTextRef.current = text
      setConflict(false)
```

</details>

**依据 2 · 源码核查**：[src/client/shell/api.ts:341-346](https://github.com/omdsh-dev/DSH-better-sidebar/blob/4306b053bee98a5e6c5ea6285a4d697adea4f28d/src/client/shell/api.ts#L341-L346)

有基线才附加参数

```text
  expectedMtimeMs?: number,
): Promise<{ ok: true; mtimeMs?: number }> {
  const params = new URLSearchParams({ sessionId: scope.sessionId, path })
  if (scope.cwd !== undefined && scope.cwd !== '') params.set('cwd', scope.cwd)
  if (expectedMtimeMs !== undefined) params.set('expectedMtimeMs', String(expectedMtimeMs))
  let response: Response
```

**依据 3 · 源码核查**：[src/host/routes/http-routes.ts:261-271](https://github.com/omdsh-dev/DSH-better-sidebar/blob/4306b053bee98a5e6c5ea6285a4d697adea4f28d/src/host/routes/http-routes.ts#L261-L271)

仅转交有效数值

<details>
<summary>查看原文（11行）</summary>

```text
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

**依据 4 · 源码核查**：[src/host/fs/fs-operations.ts:222-241](https://github.com/omdsh-dev/DSH-better-sidebar/blob/4306b053bee98a5e6c5ea6285a4d697adea4f28d/src/host/fs/fs-operations.ts#L222-L241)

检测变动与删除

<details>
<summary>查看原文（20行）</summary>

```text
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
```

</details>

**依据 5 · 源码核查**：[src/host/fs/fs-operations.ts:247-255](https://github.com/omdsh-dev/DSH-better-sidebar/blob/4306b053bee98a5e6c5ea6285a4d697adea4f28d/src/host/fs/fs-operations.ts#L247-L255)

临时写入后改名

```text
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

**依据 6 · 源码核查**：[src/client/editor/TextEditor.tsx:938-946](https://github.com/omdsh-dev/DSH-better-sidebar/blob/4306b053bee98a5e6c5ea6285a4d697adea4f28d/src/client/editor/TextEditor.tsx#L938-L946)

冲突状态只更新原视图

```text
    }).catch((error: unknown) => {
      savingRef.current = false
      // Same expiry guard as the success path: an error from the OLD file must
      // not raise B's conflict banner or mark B's save failed.
      if (viewRef.current !== view) return
      if (error instanceof SidebarApiError && error.code === 'fs-conflict') {
        setConflict(true)
        setSaveState('idle')
        return
```

**依据 7 · 源码核查**：[src/client/editor/TextEditor.tsx:486-500](https://github.com/omdsh-dev/DSH-better-sidebar/blob/4306b053bee98a5e6c5ea6285a4d697adea4f28d/src/client/editor/TextEditor.tsx#L486-L500)

按下与释放事件

<details>
<summary>查看原文（15行）</summary>

```text
      window.removeEventListener('pointercancel', onWindowPointerUp)
      if (!draggingSelection) return
      draggingSelection = false
      const cmView = viewRef.current
      if (cmView !== null && selectionPopupEnabled) showCodeMirrorSelectionPopup(cmView)
    }
    const onHostPointerDown = (event: globalThis.MouseEvent): void => {
      if (event.button !== 0) return
      draggingSelection = true
      selectionPopup.hide()
      window.addEventListener('mouseup', onWindowPointerUp)
      window.addEventListener('pointercancel', onWindowPointerUp)
    }
    if (selectionPopupEnabled) {
      host.addEventListener('mousedown', onHostPointerDown)
```

</details>

**依据 8 · 源码核查**：[src/client/editor/TextEditor.tsx:554-559](https://github.com/omdsh-dev/DSH-better-sidebar/blob/4306b053bee98a5e6c5ea6285a4d697adea4f28d/src/client/editor/TextEditor.tsx#L554-L559)

拖选时隐藏

```text
            if (draggingSelection) {
              selectionPopup.hide()
              return
            }
            if (!(update.selectionSet || update.docChanged || update.focusChanged)) return
            showCodeMirrorSelectionPopup(update.view)
```

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 怎样试用才能保留退出路径？

**研究主题**：效果与总成本、采用判断

#### 完整回答

先在可恢复的项目副本中比较两套会话的同名文件，只读核对目录后再改一处可辨认文本。从外部改动文件，确认侧栏提示冲突，最后从磁盘读回并比对差异。若缺少版本基线、多方持续写入或无法确认目录，继续使用外部编辑器。

首次接入需要相容的 Web 槽位和文件权限，持续要检查面板偏好、冲突与未保存草稿。设置同步可能让工作台暂停挂载。退出前先保全草稿并检查磁盘差异，关闭时间线接管只释放对应界面，不能撤销文件改动。

#### 证据与依据

**依据 1 · 源码核查**：[src/client/index.tsx:560-570](https://github.com/omdsh-dev/DSH-better-sidebar/blob/4306b053bee98a5e6c5ea6285a4d697adea4f28d/src/client/index.tsx#L560-L570)

偏好控制暂停与装载

<details>
<summary>查看原文（11行）</summary>

```text
        const generation = ++syncGeneration
        const apply = (decision: BootDecision): void => {
          if (disposed || generation < appliedGeneration) return
          appliedGeneration = generation
          sidebarStore.setPrefs(decision.prefs)
          // Mutual exclusion with the dsh-web-ui family right panel: while the
          // aionui-panel provider is selected, the sidebar must not mount at
          // all. Re-evaluated on every settings-document update (live switch).
          sidebarStore.setSuspended(decision.suspended)
          if (decision.suspended) unmount()
          else mount()
```

</details>

**依据 2 · 源码核查**：[src/client/timeline/OfficialCover.tsx:108-125](https://github.com/omdsh-dev/DSH-better-sidebar/blob/4306b053bee98a5e6c5ea6285a4d697adea4f28d/src/client/timeline/OfficialCover.tsx#L108-L125)

释放接管槽位

<details>
<summary>查看原文（18行）</summary>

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
```

</details>

**依据 3 · 源码核查**：[src/client/editor/TextEditor.tsx:917-932](https://github.com/omdsh-dev/DSH-better-sidebar/blob/4306b053bee98a5e6c5ea6285a4d697adea4f28d/src/client/editor/TextEditor.tsx#L917-L932)

保存期间的后续输入仍须保护

<details>
<summary>查看原文（16行）</summary>

```text
      // Keystrokes during the write are NOT the bytes on disk: keep the tab
      // dirty and its durable backup, or the next close/quit drops them.
      // CM's `Text` is immutable: an unchanged doc is the same object, so
      // `text` can be reused instead of stringifying the document again.
      const liveDoc = view.state.doc
      const live = liveDoc === sentDoc ? text : liveDoc.toString()
      if (live !== text) {
        setDraft(live)
        setSaveState('idle')
      } else {
        setDraft(null)
        setDirty(false)
        setSaveState('saved')
        // Saved: nothing is unsaved any more, so the durable backup must not
        // offer itself back on the next open.
        clearDraftBackup(scope.sessionId, path)
```

</details>

**依据 4 · 源码核查**：[src/host/fs/fs-operations.ts:247-252](https://github.com/omdsh-dev/DSH-better-sidebar/blob/4306b053bee98a5e6c5ea6285a4d697adea4f28d/src/host/fs/fs-operations.ts#L247-L252)

写入已改变文件

```text
  const tmp = join(dirname(absolute), `.${basename(absolute)}.dsh-sidebar-tmp-${randomUUID()}.tmp`)
  try {
    await mkdir(dirname(absolute), { recursive: true })
    await writeFile(tmp, encodeText(restoreEol(content, eol), encoding), { flag: 'wx' })
    await rename(tmp, absolute)
  } catch (error) {
```

#### 缺口

- 频繁切换时节省的时间与排障代价未测
  **影响**：无法证明优于熟练使用的外部编辑器
  **进一步探讨**：对照相同的跨会话任务记录打开、比对、恢复用时和误改次数

<a id="research-q05"></a>

<a id="detail-section-15"></a>

### Q05 · 在保存前展示实际根目录来源有帮助吗？

**研究主题**：新假设与验证、工程质量与复用

#### 完整回答

会话目录和活动工作树分两步解析，而文件时间只检查内容版本。可试验在同名标签旁标注当前解析到的根目录及其来源，仅当目标变化时要求复核。与逐次弹窗相比，这保留了常规连续编辑的流畅性预期，但若来源已经容易辨认，提示可能多余。交替打开两个含同名文件的会话，比较开启和关闭提示时的误选数、保存前纠正数及总耗时。若误选不降或总耗时超过团队容忍范围，就不支持上线。

#### 证据与依据

**依据 1 · 源码核查**：[src/host/routes/http-routes.ts:253-259](https://github.com/omdsh-dev/DSH-better-sidebar/blob/4306b053bee98a5e6c5ea6285a4d697adea4f28d/src/host/routes/http-routes.ts#L253-L259)

按会话解析工作树

```text
        const sessionId = url.searchParams.get('sessionId')
        const path = url.searchParams.get('path')
        if (sessionId === null || path === null || path === '') {
          throw new SidebarError('bad-request', 'sessionId and path are required')
        }
        const cwd = await activeWorktreeRootOf(ctx, sessionId, await sessionCwdOf(ctx, sessionId, url.searchParams.get('cwd') ?? undefined))
        // Optimistic concurrency: the client sends the mtime its draft was
```

**依据 2 · 源码核查**：[src/host/fs/fs-operations.ts:227-240](https://github.com/omdsh-dev/DSH-better-sidebar/blob/4306b053bee98a5e6c5ea6285a4d697adea4f28d/src/host/fs/fs-operations.ts#L227-L240)

修改时间检查用途

<details>
<summary>查看原文（14行）</summary>

```text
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
```

</details>

#### 缺口

- 用户能否利用来源提示尚无对照
  **影响**：不计入已有贡献
  **进一步探讨**：分开统计熟练用户与首次使用者的结果

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)
