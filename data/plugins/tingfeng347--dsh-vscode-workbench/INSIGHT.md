# DSH VS Code Workbench

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

源码版本：[a47cd0e](https://github.com/tingfeng347/dsh-vscode-workbench/tree/a47cd0e959136ad9eb049c7fa11e7abfd6e83d02)

<!-- BEGIN META -->
[![GitHub ★ 28](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=28&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/tingfeng347/dsh-vscode-workbench) [![npm 30d 7,628](https://img.shields.io/static/v1?label=npm+30d&message=7%2C628&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-vscode-workbench) [![最新发布 2026-11-28](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-28&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-vscode-workbench)
<!-- END META -->

> **功能**：在 DSH Web 中整合会话、工作区文件、编辑器、Git 和终端的工作台。

> **亮点**：[Q01](#research-q01) 宿主注册工作区 API，浏览器将工作台挂进主视图与侧栏。 相对原生聊天配独立编辑器和终端。，可以在宿主任务中集中完成入口选择和结果复核。

> **主要限制**：[Q02](#research-q02) 未确认宿主部署的会话授权及失败后远端实际文件。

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
  - [Q01 · 工作台真实从哪里加载，能少切换什么？](#detail-section-11)
  - [Q02 · 远端副作用与浏览器请求的认证、取消如何区分？](#detail-section-12)
  - [Q03 · 哪些宿主依赖和清理可能影响试用？](#detail-section-13)
  - [Q04 · 怎样验证工作区同屏能改善一次文件复核？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：开发者在同一 DSH 会话定位并核对一份项目文件。

原生聊天配独立编辑器和终端。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| DSH VS Code Workbench 入口 | 开发者在同一 DSH 会话定位并核对一份项目文件。 | 试用前先固定宿主与本地无敏感样本，确认活动会话和项目根，先只读预览；无法回读就退回原生聊天和独立编辑器。 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| 固定宿主与对应入口服务 | 是 | 挂载和验证本次操作 | 接线降级或者无法打开，先回原生入口 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 1 | 用户准备隔离样本并核对固定入口 | 能回查宿主、目标和原始材料 |
| 2 | 对照原生路径 | 出现错归属立即停止并保留原件 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次 | 未测 | 检查宿主与隔离配置 | 发布产物和环境须另验 |
| 持续 | 未测 | 回查会话、目标或结果 | 缺真实任务记录 |
| 失败恢复 | 未测 | 退回原路径并核对状态 | 退出成本未量化 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 同会话操作 | 宿主注册工作区 API，浏览器将工作台挂进主视图与侧栏。 | 是否减少真实人工耗时 |

> **思考**：[Q02](#research-q02) 未确认宿主部署的会话授权及失败后远端实际文件。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01) 宿主注册工作区 API，浏览器将工作台挂进主视图与侧栏。 相对原生聊天配独立编辑器和终端。，可以在宿主任务中集中完成入口选择和结果复核。

[Q02](#research-q02) 通用 API 要求宿主连接认证和 POST，按操作决定是否加额外截止，断连尝试中止调用。远程读写还需要会话、连接和路径，保存接收修订字段。客户端错误、超时或断连不能证明目标未改动。独立 SSH 以及权限与主机身份核对仍是不同防线。

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q02](#research-q02) 未确认宿主部署的会话授权及失败后远端实际文件。

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q04](#research-q04) 试用前先固定宿主与本地无敏感样本，确认活动会话和项目根，先只读预览；无法回读就退回原生聊天和独立编辑器。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

已核查固定版本的入口和状态。运行结果、适用性及业务收益未验证。

- 已检查：作者 README、包清单、源码路径 cordis.patch.yml、src/client/index.tsx、src/index.ts 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定提交 a47cd0e959136ad9eb049c7fa11e7abfd6e83d02 的公开源码和作者材料。
- 下一步：未运行目标插件、宿主或外部服务。没有同任务对照和时延数据。

**分析版本**

- **仓库**：[tingfeng347/dsh-vscode-workbench](https://github.com/tingfeng347/dsh-vscode-workbench)
- **版本号**：0.6.0（[固定提交 a47cd0e](https://github.com/tingfeng347/dsh-vscode-workbench/tree/a47cd0e959136ad9eb049c7fa11e7abfd6e83d02)）
- **版本日期**：2026-12-01（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q04](#research-q04) 用两个可丢弃工作区中的同名文件做对照，分别用工作台和独立编辑器找指定来源，记录正确路径、原文件内容与人工总耗时。假设显式并列会话标识与工作区根能降低误读；若未降低误读或需要更多人工核对，继续独立编辑器。先不启用 SSH 写入、替换或 Git 写操作。

未运行目标插件、宿主或外部服务。没有同任务对照和时延数据。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .cjs | source | 1 | 86 | 84 | 2 | — |
| .md | source | 14 | 902 | — | — | 17047 |
| .mjs | source | 2 | 169 | 151 | 14 | — |
| .ts | source | 68 | 13127 | 11330 | 1037 | — |
| .tsx | source | 35 | 8696 | 8061 | 300 | — |
| .ts | test | 84 | 7929 | 7078 | 212 | — |
| .tsx | test | 12 | 4566 | 4244 | 65 | — |
| .mjs | example | 1 | 40 | 37 | 0 | — |
| .mjs | test | 1 | 96 | 88 | 1 | — |

</details>

**活跃度**

[![Issue 未关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/tingfeng347/dsh-vscode-workbench/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 10](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=10&color=737b86&logo=github)](https://github.com/tingfeng347/dsh-vscode-workbench/issues?q=is%3Aissue+created%3A2026-11-01T06%3A13%3A18.235Z..2026-12-01T06%3A13%3A18.235Z) [![近30天关闭 10](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=10&color=737b86&logo=github)](https://github.com/tingfeng347/dsh-vscode-workbench/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-01T06%3A13%3A18.235Z..2026-12-01T06%3A13%3A18.235Z)



统计日期：2026-12-01。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：判断开发者在同一 DSH 会话定位并核对一份项目文件时，固定版本是否提供可核查的入口、结果和退出。

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 工作台真实从哪里加载，能少切换什么？

**研究主题**：场景与需求、功能与机制、贡献与相对优势

#### 完整回答

Cordis 补丁插入工作台并启用浏览器侧栏；客户端登记主面板入口与会话周边控件。相较独立聊天和编辑器，它提供同一浏览器界面的文件与会话入口。有效结果是侧栏或面板确实对应当前会话工作区，不能以显示面板为文件归属证据。

#### 证据与依据

**依据 1 · 源码核查**：[cordis.patch.yml:1-5](https://github.com/tingfeng347/dsh-vscode-workbench/blob/a47cd0e959136ad9eb049c7fa11e7abfd6e83d02/cordis.patch.yml#L1-L5)

挂载工作台并启用宿主侧栏。

```text
- insert:
    - id: vscode-workbench
      name: dsh-vscode-workbench
- id: ui-sidebar-browser
  disabled: false
```

**依据 2 · 源码核查**：[src/client/index.tsx:276-289](https://github.com/tingfeng347/dsh-vscode-workbench/blob/a47cd0e959136ad9eb049c7fa11e7abfd6e83d02/src/client/index.tsx#L276-L289)

注册主面板和侧栏入口。

<details>
<summary>查看原文（14行）</summary>

```text
    try { ctx.layout?.selectPanel(panelId as MainPanelId) } catch { /* panel no longer registered */ }
  }
  const closeDshPanel = () => { ctx.layout?.selectPanel(null) }
  ctx.slots.inject('main', () => ctx.slots.inject('sidebar.panellist', () => {
    const disposeMain = ctx.slots.register({ name: 'main', key: WORKBENCH_PANEL_ID, inject: () => ({ service, restoreConversation }) }, WorkbenchPanel)
    const disposeIcon = ctx.slots.register({ name: 'sidebar.panellist', id: WORKBENCH_PANEL_ID, order: 60, label: () => 'VS Code 工作台' }, WorkbenchPanelIcon)
    return () => { disposeIcon(); disposeMain() }
  }))
  ctx.slots.inject('shell.overlay', () => ctx.slots.register({
    name: 'shell.overlay', id: 'dsh-vscode-workbench-overlay',
    inject: () => ({
      service, browser, rightSidebar, nativeConversation, navigation, openDshPanel, restoreConversation, closeDshPanel, openSettings,
      conversationMenus: toolbarServices().menus,
    }),
```

</details>

#### 缺口

- 宿主版本、目标文件定位和加载表现未运行。
  **影响**：采用范围须保留该验证缺口。
  **进一步探讨**：在隔离会话用两个同名文件核对实际打开路径。

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 远端副作用与浏览器请求的认证、取消如何区分？

**研究主题**：功能与机制、缺陷与关键质疑、工程质量与复用

#### 完整回答

通用 API 要求宿主连接认证和 POST，按操作决定是否加额外截止，断连尝试中止调用。远程读写还需要会话、连接和路径，保存接收修订字段。客户端错误、超时或断连不能证明目标未改动。独立 SSH 以及权限与主机身份核对仍是不同防线。

#### 证据与依据

**依据 1 · 源码核查**：[src/index.ts:508-530](https://github.com/tingfeng347/dsh-vscode-workbench/blob/a47cd0e959136ad9eb049c7fa11e7abfd6e83d02/src/index.ts#L508-L530)

检查连接、方法及断连和请求期限。

<details>
<summary>查看原文（23行）</summary>

```text
  ctx.effect(() => ctx.webServer.register({
    kind: 'prefix', path: '/dsh-vscode/api', handler: async (req, res) => {
      if (!authorize(req, res, ctx.connection)) return
      if (req.method !== 'POST') return send(res, 405, { ok: false, error: { code: 'method', message: 'POST required' } })
      try {
        const controller = new AbortController()
        req.once('aborted', () => controller.abort())
        res.once('close', () => { if (!res.writableEnded) controller.abort() })
        const path = new URL(req.url ?? '/', 'http://dsh.local').pathname
        const method = path.slice('/dsh-vscode/api/'.length)
        const body = await readBody(req)
        // Only calls that wait on something external get a deadline. A directory picker waits for
        // the user and an LSP install waits for npm, so one shared 8 second cap used to 504 them
        // while the work kept running in the background. Everything else is bounded inside itself.
        const deadline = API_DEADLINES[method]
        const value = deadline === undefined
          ? await dispatch(ctx, method, body, controller.signal, site, sshChat)
          : await withDeadline(dispatch(ctx, method, body, controller.signal, site, sshChat), deadline, method)
        send(res, 200, { ok: true, value })
      } catch (error) { sendError(res, error) }
    },
    auth: 'required',
  }), 'dsh-vscode-workbench: API')
```

</details>

**依据 2 · 源码核查**：[src/index.ts:316-346](https://github.com/tingfeng347/dsh-vscode-workbench/blob/a47cd0e959136ad9eb049c7fa11e7abfd6e83d02/src/index.ts#L316-L346)

SSH 操作以会话和连接作为目标，保存带修订字段。

<details>
<summary>查看原文（31行）</summary>

```text
    case 'ssh.chat.status': return sshChat?.status(sessionId) ?? { available: false }
    case 'ssh.chat.select': {
      if (!sshChat) throw new WorkbenchError('ssh-chat-unavailable', '当前 DSH 没有提供 SSH 对话接口。', 503)
      return sshChat.select(sessionId, body.connectionId === null ? null : stringField(body, 'connectionId'))
    }
    case 'ssh.hosts': return listSshHosts()
    case 'ssh.connections': return liveSshConnections(sessionId)
    case 'ssh.connect': return connectSsh(sessionId, {
      host: stringField(body, 'host'),
      ...(typeof body.user === 'string' && body.user !== '' ? { user: body.user } : {}),
      ...(typeof body.password === 'string' && body.password !== '' ? { password: body.password } : {}),
      ...(body.savePassword === true ? { savePassword: true } : {}),
      ...(body.useSavedPassword === true ? { useSavedPassword: true } : {}),
      ...(typeof body.port === 'number' || typeof body.port === 'string' ? { port: Number(body.port) } : {}),
      ...(typeof body.identityFile === 'string' && body.identityFile !== '' ? { identityFile: body.identityFile } : {}),
      ...(typeof body.workspace === 'string' && body.workspace !== '' ? { workspace: body.workspace } : {}),
      ...(typeof body.label === 'string' && body.label !== '' ? { label: body.label } : {}),
    })
    case 'ssh.status': return sshStatus(sessionId, stringField(body, 'connectionId'))
    case 'ssh.disconnect': return disconnectSsh(sessionId, stringField(body, 'connectionId'))
    case 'ssh.workspace': {
      const connectionId = stringField(body, 'connectionId')
      const keepCurrent = sshChat?.status(sessionId).target?.id === connectionId
      return switchSshWorkspace(sessionId, connectionId, stringField(body, 'path'), keepCurrent)
    }
    case 'ssh.list': return sshListFiles(sessionId, stringField(body, 'connectionId'), stringField(body, 'path'), signal)
    case 'ssh.read': return sshReadDocument(sessionId, stringField(body, 'connectionId'), stringField(body, 'path'), signal)
    case 'ssh.save': return sshSaveDocument(sessionId, stringField(body, 'connectionId'), stringField(body, 'path'), stringField(body, 'content'), stringField(body, 'revision'), signal)
    case 'ssh.search': return sshSearchWorkspace(sessionId, stringField(body, 'connectionId'), body as unknown as SearchRequest, signal)
    case 'ssh.search.replace': return sshReplaceSearchResults(sessionId, stringField(body, 'connectionId'), body.files as SearchFileEdits[], signal)
    case 'ssh.git': return sshGit(sessionId, stringField(body, 'connectionId'), stringField(body, 'action'), typeof body.path === 'string' ? body.path : undefined, typeof body.value === 'string' ? body.value : undefined, signal)
```

</details>

#### 缺口

- 未确认宿主部署的会话授权及失败后远端实际文件。
  **影响**：采用范围须保留该验证缺口。
  **进一步探讨**：采用授权低权限的可丢弃目标，只读核对归属，写入另行验收。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 哪些宿主依赖和清理可能影响试用？

**研究主题**：依赖、兼容与流程、效果与总成本、缺陷与关键质疑

#### 完整回答

入口注入 Web 服务、会话、连接和工作目录。文件或工具增强还依赖可选服务，SSH Chat 和工作区注册在相应依赖出现才连接；卸载释放相应作用域及工作区站点。首次搭配宿主版本和项目，持续需核对终端连接和文件归属，恢复成本暂未知。卸载页面不是远端进程退出证据。

#### 证据与依据

**依据 1 · 源码核查**：[src/index.ts:37-41](https://github.com/tingfeng347/dsh-vscode-workbench/blob/a47cd0e959136ad9eb049c7fa11e7abfd6e83d02/src/index.ts#L37-L41)

基础宿主服务注入。

```text
// DSH services used by the workbench when present; resolved through optional injection, never a hard dependency.
let dshDirectoryPicker: import('./host/context.ts').DirectoryPickerLike | undefined
let dshWorkspaceRegistry: import('./host/context.ts').WorkspaceRegistryLike | undefined
export const inject = ['webServer', 'sessions', 'connection', 'workingDirectory']

```

**依据 2 · 源码核查**：[src/index.ts:428-447](https://github.com/tingfeng347/dsh-vscode-workbench/blob/a47cd0e959136ad9eb049c7fa11e7abfd6e83d02/src/index.ts#L428-L447)

可选增强和工作区站点的释放。

<details>
<summary>查看原文（20行）</summary>

```text
export function apply(ctx: HostContext): void {
  const site = new WorkspaceSite(ctx)
  const sshChat = new SshChat()
  ctx.effect(() => {
    if (typeof ctx.inject !== 'function') return
    const fiber = ctx.inject(['tools', 'agents', 'sandboxPolicy', 'fileReferences'], child => sshChat.install(child as unknown as ChatServices))
    return () => { void fiber.dispose?.() }
  }, 'dsh-vscode-workbench: optional SSH chat tools')
  ctx.effect(() => () => site.dispose(), 'dsh-vscode-workbench: workspace sites')
  ctx.effect(() => {
    if (typeof ctx.inject !== 'function') return
    // Optional injection: the callback runs once both services are active, and never if a profile omits them.
    const fiber = ctx.inject(['directoryPicker', 'workspaceRegistry'], (child) => {
      const services = child as unknown as { directoryPicker: import('./host/context.ts').DirectoryPickerLike; workspaceRegistry: import('./host/context.ts').WorkspaceRegistryLike }
      dshDirectoryPicker = services.directoryPicker
      dshWorkspaceRegistry = services.workspaceRegistry
      return () => { dshDirectoryPicker = undefined; dshWorkspaceRegistry = undefined }
    })
    return () => { void fiber.dispose?.() }
  }, 'dsh-vscode-workbench: optional DSH services')
```

</details>

#### 缺口

- 未测退出后仍存在的会话、连接和运行状态。
  **影响**：采用范围须保留该验证缺口。
  **进一步探讨**：退出后分别检查宿主面板、原会话、已连接目标及原始文件。

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 怎样验证工作区同屏能改善一次文件复核？

**研究主题**：新假设与验证、采用判断、效果与总成本

#### 完整回答

用两个可丢弃工作区中的同名文件做对照，分别用工作台和独立编辑器找指定来源，记录正确路径、原文件内容与人工总耗时。假设显式并列会话标识与工作区根能降低误读；若未降低误读或需要更多人工核对，继续独立编辑器。先不启用 SSH 写入、替换或 Git 写操作。

#### 证据与依据

**依据 1 · 源码核查**：[src/client/index.tsx:276-289](https://github.com/tingfeng347/dsh-vscode-workbench/blob/a47cd0e959136ad9eb049c7fa11e7abfd6e83d02/src/client/index.tsx#L276-L289)

工作台和原会话视图都有入口。

<details>
<summary>查看原文（14行）</summary>

```text
    try { ctx.layout?.selectPanel(panelId as MainPanelId) } catch { /* panel no longer registered */ }
  }
  const closeDshPanel = () => { ctx.layout?.selectPanel(null) }
  ctx.slots.inject('main', () => ctx.slots.inject('sidebar.panellist', () => {
    const disposeMain = ctx.slots.register({ name: 'main', key: WORKBENCH_PANEL_ID, inject: () => ({ service, restoreConversation }) }, WorkbenchPanel)
    const disposeIcon = ctx.slots.register({ name: 'sidebar.panellist', id: WORKBENCH_PANEL_ID, order: 60, label: () => 'VS Code 工作台' }, WorkbenchPanelIcon)
    return () => { disposeIcon(); disposeMain() }
  }))
  ctx.slots.inject('shell.overlay', () => ctx.slots.register({
    name: 'shell.overlay', id: 'dsh-vscode-workbench-overlay',
    inject: () => ({
      service, browser, rightSidebar, nativeConversation, navigation, openDshPanel, restoreConversation, closeDshPanel, openSettings,
      conversationMenus: toolbarServices().menus,
    }),
```

</details>

**依据 2 · 源码核查**：[src/index.ts:336-346](https://github.com/tingfeng347/dsh-vscode-workbench/blob/a47cd0e959136ad9eb049c7fa11e7abfd6e83d02/src/index.ts#L336-L346)

会话、连接和路径是组合目标。

<details>
<summary>查看原文（11行）</summary>

```text
    case 'ssh.workspace': {
      const connectionId = stringField(body, 'connectionId')
      const keepCurrent = sshChat?.status(sessionId).target?.id === connectionId
      return switchSshWorkspace(sessionId, connectionId, stringField(body, 'path'), keepCurrent)
    }
    case 'ssh.list': return sshListFiles(sessionId, stringField(body, 'connectionId'), stringField(body, 'path'), signal)
    case 'ssh.read': return sshReadDocument(sessionId, stringField(body, 'connectionId'), stringField(body, 'path'), signal)
    case 'ssh.save': return sshSaveDocument(sessionId, stringField(body, 'connectionId'), stringField(body, 'path'), stringField(body, 'content'), stringField(body, 'revision'), signal)
    case 'ssh.search': return sshSearchWorkspace(sessionId, stringField(body, 'connectionId'), body as unknown as SearchRequest, signal)
    case 'ssh.search.replace': return sshReplaceSearchResults(sessionId, stringField(body, 'connectionId'), body.files as SearchFileEdits[], signal)
    case 'ssh.git': return sshGit(sessionId, stringField(body, 'connectionId'), stringField(body, 'action'), typeof body.path === 'string' ? body.path : undefined, typeof body.value === 'string' ? body.value : undefined, signal)
```

</details>

#### 缺口

- 没有同任务对照和时延数据。
  **影响**：采用范围须保留该验证缺口。
  **进一步探讨**：记录来源、跳转失败、人工复核和退出恢复。

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)
