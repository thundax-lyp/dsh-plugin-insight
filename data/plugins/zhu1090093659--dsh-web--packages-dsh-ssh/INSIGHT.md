# dsh-ssh

[返回分类](../../views/categories/INFRASTRUCTURE.md) · [返回首页](../../../README.md)

源码版本：[3b482bb](https://github.com/zhu1090093659/dsh-web/tree/3b482bb4e36eb031fe10c9eb42c538298ee6cb18/packages/dsh-ssh)

<!-- BEGIN META -->
[![GitHub ★ 10,748](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=10%2C748&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/zhu1090093659/dsh-web) [![npm 30d 68,250](https://img.shields.io/static/v1?label=npm+30d&message=68%2C250&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@linxin666/dsh-ssh) [![最新发布 2026-11-24](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-24&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@linxin666/dsh-ssh)
<!-- END META -->

> **功能**：在 DSH Web 管理已配置的 SSH 主机，查看终端和连接状态，并提供远程文件操作入口。

> **亮点**：[Q01](#research-q01) 的会话活动、面板与目录选择集中展示远程操作的上下文。

> **主要限制**：[Q02](#research-q02) 的无退出状态可能在重连后触发再次执行。[Q03](#research-q03) 的宿主准入与远端授权必须分别核实。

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
  - [Q01 · 维护者如何在 DSH 内检查已授权的远端会话和传输目标？](#detail-section-11)
  - [Q02 · 断开、缺退出码和主动停止分别说明什么？](#detail-section-12)
  - [Q03 · Host 准入、新版依赖和本地配置能保护哪些状态？](#detail-section-13)
  - [Q04 · 怎样衡量集成收益，并减少将无结果误认作未执行？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：适合已有 SSH 运维权限、希望在 DSH 会话旁查看远端状态的维护者。

独立 SSH 客户端可完成同样操作，需自行在终端与 DSH 之间核对上下文。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
|---|---|---|
| 连接和会话状态 | 统一查看已配置主机 | Host 与目标权限独立核对 |
| 目录浏览 | 为传输目标选择远端目录 | 依赖宿主对话框，选择不等于传输 |
| 退出状态 | 核对远端已返回结果 | 无退出码应独立回查 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
|---|---|---|---|
| 当前 DSH、Node 和 SSH 服务 | 必需 | 宿主接入与协议执行 | 插件或连接不能工作 |
| 获授权的测试账号和明确目标 | 远端访问所需 | 限定范围和确认状态 | 保持只读观察 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
|---|---|---|
| 确认目标 | 用户核对已授权别名及身份 | 能独立定位测试机 |
| 查看 | 检查只读目录或状态 | 结果和独立核对一致 |
| 收尾 | 复核退出及连接情况 | 未知时停止重复请求 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
|---|---|---|---|
| 首次 | 测试机、宿主和网络 | 核实目标及授权 | 实际用时未知 |
| 持续及恢复 | 活动连接及核对资料 | 验证结果、检查未知操作 | 重连与恢复负担未知 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
|---|---|---|
| 远端操作集中查看 | 面板、目录和会话状态已接线 | 现场节时 |
| 回查终止状态 | 退出码与取消区分 | 断线后是否完成 |

> **思考**：[Q02](#research-q02) 的无退出状态可能在重连后触发再次执行。[Q03](#research-q03) 的宿主准入与远端授权必须分别核实。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01) 的会话活动、面板与目录选择集中展示远程操作的上下文。

[Q02](#research-q02) 将取消、硬期限和收到远端退出状态分别表示，有利于排障。

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q02](#research-q02) 的无退出状态可能在重连后触发再次执行。[Q03](#research-q03) 的宿主准入与远端授权必须分别核实。

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q04](#research-q04) 先在已授权测试机核对只读状态。退出或身份不明时只做独立回查，不重发。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

已查入口、连接状态与新版客户端接入。未验证真实宿主、远端服务和执行恢复。

- 已检查：作者 README、包清单、源码路径 packages/dsh-ssh/README.md、packages/dsh-ssh/cordis.patch.yml、packages/dsh-ssh/package.json、packages/dsh-ssh/src/client/index.ts、packages/dsh-ssh/src/client/panel/TransferTab.tsx、packages/dsh-ssh/src/engine/connection-pool.ts、packages/dsh-ssh/src/index.ts、packages/dsh-ssh/src/routes.ts、packages/dsh-ssh/src/store.ts、packages/dsh-ssh/tsdown.config.ts 及固定范围 inventory；组件：packages/dsh-ssh。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定子包清单、宿主、面板与正常维护边界。没有读取实际凭据、连接远端或运行任何功能。
- 下一步：在个人测试网络比对已获授权目标的目录及连接状态，另验正常取消和真实回读。

**分析版本**

- **仓库**：[zhu1090093659/dsh-web](https://github.com/zhu1090093659/dsh-web)
- **版本号**：0.4.23（[固定提交 3b482bb](https://github.com/zhu1090093659/dsh-web/tree/3b482bb4e36eb031fe10c9eb42c538298ee6cb18)）
- **版本日期**：2026-12-07（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q04](#research-q04) 提出明确标示未知执行结果是否减少误重试，需用只读任务对照。

在个人测试网络比对已获授权目标的目录及连接状态，另验正常取消和真实回读。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 3 | 345 | — | — | 7845 |
| .ts | source | 32 | 7027 | 5760 | 572 | — |
| .tsx | source | 10 | 2359 | 2084 | 88 | — |
| .ts | test | 26 | 6691 | 5295 | 463 | — |
| .tsx | test | 9 | 2457 | 1868 | 167 | — |

</details>

**活跃度**

[![Issue 未关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/zhu1090093659/dsh-web/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 85](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=85&color=737b86&logo=github)](https://github.com/zhu1090093659/dsh-web/issues?q=is%3Aissue+created%3A2026-11-07T02%3A09%3A08.030Z..2026-12-07T02%3A09%3A08.030Z) [![近30天关闭 86](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=86&color=737b86&logo=github)](https://github.com/zhu1090093659/dsh-web/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-07T02%3A09%3A08.030Z..2026-12-07T02%3A09%3A08.030Z)



统计日期：2026-12-07。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：获授权的 DSH 维护者如何使用 SSH 面板核对目标、会话、传输和退出结果？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 维护者如何在 DSH 内检查已授权的远端会话和传输目标？

**研究主题**：场景与需求、贡献与相对优势、功能与机制

#### 完整回答

为已配置测试机执行维护核查的人，可在 DSH Web 打开 SSH 面板，使用宿主持有的连接与归属状态。相比在外部终端和 DSH 对话间复制信息，新增的是会话内的显示与独立传输界面。当前版本增加会话活动来源，还允许具备目录浏览组件的 Web 壳用对话框选择远端目录。选择会先列表，再填入路径，不能据此认定文件已经传输；缺目录组件时不显示该按钮。挂载会注册宿主路由、终端升级连接及工具，注销时收掉相关终端会话。

#### 证据与依据

**依据 1 · 源码核查**：[packages/dsh-ssh/src/index.ts:229-254](https://github.com/zhu1090093659/dsh-web/blob/3b482bb4e36eb031fe10c9eb42c538298ee6cb18/packages/dsh-ssh/src/index.ts#L229-L254)

宿主与浏览器各有实际接线，注销会清理终端。

<details>
<summary>查看原文（26行）</summary>

```text
    if (disposeRoutes === undefined) {
      disposeRoutes = ctx.effect(
        () => {
          const disposers = routes.map(route => ctx.webServer.register(route))
          const upgradeDisposer = ctx.webServer.registerUpgrade(upgrade)
          return () => {
            for (const dispose of disposers) dispose()
            upgradeDisposer()
            // Ending routes must also end the terminal sessions they exposed.
            terminalSessions.dispose()
          }
        },
        'dsh-ssh: routes',
      )
    }
    if (disposeTools === undefined) {
      disposeTools = ctx.effect(
        () => {
          const disposers = tools.map(tool => ctx.tools.register(tool))
          return () => { for (const dispose of disposers) dispose() }
        },
        'dsh-ssh: tools',
      )
    }
    if (disposeService === undefined && typeof (ctx as { provide?: unknown }).provide === 'function') {
      disposeService = ctx.provide(DSH_SSH_SERVICE, createService(engine))
```

</details>

**依据 2 · 源码核查**：[packages/dsh-ssh/src/client/index.ts:102-112](https://github.com/zhu1090093659/dsh-web/blob/3b482bb4e36eb031fe10c9eb42c538298ee6cb18/packages/dsh-ssh/src/client/index.ts#L102-L112)

设置中挂载 SSH 面板及会话活动。

<details>
<summary>查看原文（11行）</summary>

```text
      return snapshot.status === 'ready' ? snapshot.value?.terminalFontFamily : undefined
    },
    subscribe: (listener) => settings.subscribe(listener),
  }
  ctx.effect(() => () => { settings.dispose() }, 'dsh-ssh: settings binding')
  const disposers: Array<() => void> = []
  try {
    disposers.push(registerSshPanel(ctx, controller, api, terminalFont))
    disposers.push(registerSshSessionActivity(ctx, controller))
    // Reconcile shell panel selection so the controller follows another panel row.
    const layoutFace = (ctx as unknown as { get?(name: string): unknown }).get?.('layout') as { panelInfo?: { subscribe(listener: () => void): () => void; getSnapshot(): { activePanelId: unknown } } } | undefined
```

</details>

**依据 3 · 源码核查**：[packages/dsh-ssh/src/client/panel/TransferTab.tsx:174-190](https://github.com/zhu1090093659/dsh-web/blob/3b482bb4e36eb031fe10c9eb42c538298ee6cb18/packages/dsh-ssh/src/client/panel/TransferTab.tsx#L174-L190)

目录选择按钮取决于宿主可提供对话框和已选别名。

<details>
<summary>查看原文（17行）</summary>

```text
  const ready = alias !== '' && remotePath.trim() !== '' && transfer === null

  return (
    <div className={css.tabBody}>
      <div className={css.controls}>
        <select className={css.input} value={alias} onChange={event => { setAlias(event.target.value) }}>
          <option value="">{tt('transfer.selectHost')}</option>
          {hosts.map(host => <option key={host.alias} value={host.alias}>{host.alias} ({host.host})</option>)}
        </select>
        <input className={css.input} placeholder={tt('transfer.remotePathHint')} value={remotePath} onChange={event => { setRemotePath(event.target.value) }} />
        <button type="button" className={css.ghostButton} disabled={alias === ''} onClick={openBrowse}>{tt('transfer.browseRemote')}</button>
        {renderDirectoryDialog !== undefined && (
          <button type="button" className={css.ghostButton} disabled={alias === ''} onClick={() => { setDialogOpen(true) }}>{tt('transfer.pickDirectory')}</button>
        )}
        <div className={css.toolbarSpacer} />
        <button type="button" className={css.primaryButton} disabled={!ready} onClick={() => { fileRef.current?.click() }}>{tt('transfer.upload')}</button>
        <button type="button" className={css.ghostButton} disabled={!ready} onClick={() => { void handleDownload() }}>{tt('transfer.download')}</button>
```

</details>

**依据 4 · 源码核查**：[packages/dsh-ssh/src/client/panel/TransferTab.tsx:236-249](https://github.com/zhu1090093659/dsh-web/blob/3b482bb4e36eb031fe10c9eb42c538298ee6cb18/packages/dsh-ssh/src/client/panel/TransferTab.tsx#L236-L249)

对话框浏览所选主机路径，最后只更新远程路径。

<details>
<summary>查看原文（14行）</summary>

```text
      {dialogOpen && alias !== '' && renderDirectoryDialog !== undefined && renderDirectoryDialog({
        open: true,
        busy: transfer !== null,
        listDirectory: async (path) => {
          const target = path === undefined ? normalizeRemoteDirPath(remotePath) : normalizeRemoteDirPath(path)
          const list = await api.ls(alias, target)
          return remoteEntriesToDirectoryListing(target, list)
        },
        onOpen: (picked) => {
          setRemotePath(formatRemoteDirectoryPath(picked))
          setDialogOpen(false)
        },
        onClose: () => { setDialogOpen(false) },
      })}
```

</details>

#### 缺口

- 缺同版本实际 SSH、目录对话框和活动视图回读。
  **影响**：不能确认所有兼容宿主均呈现相同功能。
  **进一步探讨**：在已授权测试机只读核对目录名称和宿主状态。

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 断开、缺退出码和主动停止分别说明什么？

**研究主题**：功能与机制、工程质量与复用、缺陷与关键质疑

#### 完整回答

执行通道结束有退出码才可据退出码判断命令状态。硬期限会尝试关闭远端通道并结算本机等待，无法由此确认远端任务已停止。主动取消会保留取消状态并抑制本地重放。损坏连接导致普通执行失败时，连接池可重新连接并再次执行，因此缺退出码的旧操作可能已经生效。遇到结果未知应先用独立只读检查确认目标状态，避免重复有副作用的操作。

#### 证据与依据

**依据 1 · 源码核查**：[packages/dsh-ssh/src/engine/connection-pool.ts:540-568](https://github.com/zhu1090093659/dsh-web/blob/3b482bb4e36eb031fe10c9eb42c538298ee6cb18/packages/dsh-ssh/src/engine/connection-pool.ts#L540-L568)

只在连接损坏且未取消时有重放路径。

<details>
<summary>查看原文（29行）</summary>

```text
export async function withClient<T>(engine: PoolEngine, alias: string, fn: (client: Client) => Promise<T>, attempts = 3, signal?: AbortSignal): Promise<T> {
  let lastError: unknown
  for (let attempt = 1; attempt <= attempts; attempt += 1) {
    if (isAborted(signal)) {
      throw new Error('command cancelled by the caller')
    }
    let record = engine.pool.get(alias)
    if (record === undefined || record.broken) {
      if (record !== undefined) disposeRecord(engine, alias, record)
      record = await waitWithSignal(acquire(engine, alias), signal)
    }
    record.idleAt = Date.now()
    record.inFlight += 1
    try {
      const result = await fn(record.client)
      record.idleAt = Date.now()
      return result
    } catch (error) {
      lastError = error
      // Never replay a cancelled command: it may not be idempotent.
      if (isAborted(signal)) throw error
      // Retry only a connection that broke mid-flight; reconnecting may replay a non-idempotent command.
      if (!record.broken) throw error
      disposeRecord(engine, alias, record)
    } finally {
      record.inFlight -= 1
    }
  }
  throw lastError instanceof Error ? lastError : new Error(String(lastError))
```

</details>

**依据 2 · 源码核查**：[packages/dsh-ssh/src/engine/connection-pool.ts:671-702](https://github.com/zhu1090093659/dsh-web/blob/3b482bb4e36eb031fe10c9eb42c538298ee6cb18/packages/dsh-ssh/src/engine/connection-pool.ts#L671-L702)

区分超时、取消、无退出状态和收到退出码。

<details>
<summary>查看原文（32行）</summary>

```text
            timedOut = true
            try { stream.signal('KILL') } catch { /* channel gone */ }
            try { stream.close() } catch { /* channel gone */ }
            // Settle on the hard deadline even when the peer never acknowledges channel close.
            finish()
          }, budget)
          stream.on('data', (chunk: Buffer) => appendOutput(stdout, chunk, engine.opts.maxOutputBytes, stdoutDecoder))
          stream.stderr.on('data', (chunk: Buffer) => appendOutput(stderr, chunk, engine.opts.maxOutputBytes, stderrDecoder))
          stream.on('close', (code: number | null) => {
            if (settled) return
            settled = true
            if (timer !== undefined) clearTimeout(timer)
            signal?.removeEventListener('abort', onAbort)
            flushDecoders()
            // Report cancellation distinctly so withClient cannot reconnect and replay the stopped command.
            if (aborted) {
              resolve(cancelledResult())
              return
            }
            if (typeof code !== 'number' && !timedOut) {
              // A channel close without exit status means the link broke; reject so withClient can retry.
              reject(new Error('ssh: connection lost mid-flight (channel closed without an exit status)'))
              return
            }
            resolve({
              success: code === 0,
              exitCode: code,
              timedOut,
              stdout: stdout.text,
              stderr: stderr.text,
              durationMs: Date.now() - started,
            })
```

</details>

#### 缺口

- 未实测网络错误后远端是否保留任务或副作用。
  **影响**：不能把本地失败当作远端没有执行。
  **进一步探讨**：只用测试机的无害只读任务验证状态并独立核对远端结果。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · Host 准入、新版依赖和本地配置能保护哪些状态？

**研究主题**：依赖、兼容与流程、缺陷与关键质疑

#### 完整回答

新版 DSH 兼容声明提高到 0.2.3-alpha.4，并列出当前 Node、ssh2 和客户端渲染依赖。宿主管理请求需要按部署验证进入权限，用户还须单独核验远端身份、账号权限和授权范围。配置持久化以仅属主权限写临时文件，再以重命名替换；该权限不同于储存加密。连接配置变化会使该别名的旧连接失效，用户仍要核对新连接使用的目标和身份。远端输出也可能含私有数据，面板与模型使用权应按实际工作区审查。

#### 证据与依据

**依据 1 · 源码核查**：[packages/dsh-ssh/package.json:7-9](https://github.com/zhu1090093659/dsh-web/blob/3b482bb4e36eb031fe10c9eb42c538298ee6cb18/packages/dsh-ssh/package.json#L7-L9)

声明当前 Node 兼容基线。

```text
  "packageManager": "pnpm@11.7.0",
  "engines": {
    "node": "^24.22.3 || >=26.13.1"
```

**依据 2 · 源码核查**：[packages/dsh-ssh/package.json:27-41](https://github.com/zhu1090093659/dsh-web/blob/3b482bb4e36eb031fe10c9eb42c538298ee6cb18/packages/dsh-ssh/package.json#L27-L41)

声明当前 DSH 和客户端服务。

<details>
<summary>查看原文（15行）</summary>

```text
  "dsh": {
    "engines": {
      "dsh": ">=0.2.3-alpha.4"
    },
    "bundle": {
      "patch": "./cordis.patch.yml"
    },
    "client": {
      "inject": [
        "@deepseek-ai/dsh-client-locale",
        "@deepseek-ai/dsh-client-ui-renderer",
        "@deepseek-ai/dsh-client-ui-settings",
        "@deepseek-ai/dsh-client-ui-layout"
      ],
      "platform": "web"
```

</details>

**依据 3 · 源码核查**：[packages/dsh-ssh/package.json:52-74](https://github.com/zhu1090093659/dsh-web/blob/3b482bb4e36eb031fe10c9eb42c538298ee6cb18/packages/dsh-ssh/package.json#L52-L74)

明确 ssh2、当前 DSH peer 与开发环境。

<details>
<summary>查看原文（23行）</summary>

```text
  "dependencies": {
    "@deepseek-ai/schemastery": "~3.20.0-alpha.3",
    "@xterm/addon-fit": "^0.11.0",
    "@xterm/xterm": "^6.0.0",
    "ssh2": "^1.17.0",
    "ws": "^8.18.0"
  },
  "peerDependencies": {
    "@deepseek-ai/dsh": ">=0.2.3-alpha.4",
    "react": "^19.3.1",
    "react-dom": "^19.3.1"
  },
  "devDependencies": {
    "@deepseek-ai/cordis": "~4.2.0-alpha.3",
    "@deepseek-ai/dsh-client-connection": "^0.2.3-alpha.4",
    "@deepseek-ai/dsh-client-locale": "^0.2.3-alpha.4",
    "@deepseek-ai/dsh-client-ui-layout": "^0.2.3-alpha.4",
    "@deepseek-ai/dsh-client-ui-renderer": "^0.2.3-alpha.4",
    "@deepseek-ai/dsh-client-ui-settings": "^0.2.3-alpha.4",
    "@deepseek-ai/dsh-client-ui-sidebar": "^0.2.3-alpha.4",
    "@deepseek-ai/dsh-client-ui-slots": "^0.2.3-alpha.4",
    "@deepseek-ai/dsh-host-webserver": "^0.2.3-alpha.4",
    "@deepseek-ai/dsh-llm": "^0.2.3-alpha.4",
```

</details>

**依据 4 · 源码核查**：[packages/dsh-ssh/src/routes.ts:134-142](https://github.com/zhu1090093659/dsh-web/blob/3b482bb4e36eb031fe10c9eb42c538298ee6cb18/packages/dsh-ssh/src/routes.ts#L134-L142)

解析管理配置后变更连接项会释放旧别名。

```text
            const resolved = store.resolveManagedKey(body as unknown as Partial<HostPayload>)
            const entry = store.update(alias, resolved)
            // Invalidate on every resolved connection change, including managed-key auth, so stale credentials cannot serve later commands.
            const patch = resolved as Record<string, unknown>
            if (['host', 'port', 'user', 'auth', 'proxyJump', 'proxyCommand', 'forwardAgent'].some(key => patch[key] !== undefined)) {
              engine.dropAlias(alias)
            }
            writeJson(res, 200, { host: store.summarizePanel(entry) })
          } catch (error) {
```

**依据 5 · 源码核查**：[packages/dsh-ssh/src/store.ts:562-575](https://github.com/zhu1090093659/dsh-web/blob/3b482bb4e36eb031fe10c9eb42c538298ee6cb18/packages/dsh-ssh/src/store.ts#L562-L575)

配置写为仅属主临时文件再替换，不表示内容加密。

<details>
<summary>查看原文（14行）</summary>

```text
  private save(file: StoreFile): void {
    const dir = dirname(this.path)
    if (!existsSync(dir)) mkdirSync(dir, { recursive: true, mode: 0o700 })
    const tmp = `${this.path}.tmp-${process.pid}-${randomBytes(4).toString('hex')}`
    // Keep secrets owner-only, including through the atomic rename.
    try {
      writeFileSync(tmp, JSON.stringify(file, null, 2) + '\n', { encoding: 'utf8', mode: 0o600 })
      renameSync(tmp, this.path)
    } catch (error) {
      try { unlinkSync(tmp) } catch { /* best effort */ }
      throw error
    }
    this.cache = undefined
  }
```

</details>

#### 缺口

- 缺宿主部署的准入范围、远端认证与文件访问审计。
  **影响**：不能承诺共享环境可安全采用。
  **进一步探讨**：用经授权的个人测试环境独立确认 Host 与目标。

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 怎样衡量集成收益，并减少将无结果误认作未执行？

**研究主题**：效果与总成本、采用判断、新假设与验证

#### 完整回答

在只有一台授权测试机、一个只读任务的条件下，比较插件与用户当前 SSH 客户端能否得到相同的目录或主机状态与退出结果。初次配置、版本与身份核对会消耗时间；持续要维护连接、凭据与排查，失败恢复需独立复核远端，延迟和资源成本未知。先观察，连接不明或退出不可核查就回到现有客户端。一个待验证设计是在请求记录里区分已交付、收到退出码和结果未知，观察是否减少不必要重试。若无法减少重复发起或降低判断成本，就不推广。

#### 证据与依据

**依据 1 · 源码核查**：[packages/dsh-ssh/src/engine/connection-pool.ts:679-702](https://github.com/zhu1090093659/dsh-web/blob/3b482bb4e36eb031fe10c9eb42c538298ee6cb18/packages/dsh-ssh/src/engine/connection-pool.ts#L679-L702)

退出证据可区分未知、取消及完成。

<details>
<summary>查看原文（24行）</summary>

```text
          stream.on('close', (code: number | null) => {
            if (settled) return
            settled = true
            if (timer !== undefined) clearTimeout(timer)
            signal?.removeEventListener('abort', onAbort)
            flushDecoders()
            // Report cancellation distinctly so withClient cannot reconnect and replay the stopped command.
            if (aborted) {
              resolve(cancelledResult())
              return
            }
            if (typeof code !== 'number' && !timedOut) {
              // A channel close without exit status means the link broke; reject so withClient can retry.
              reject(new Error('ssh: connection lost mid-flight (channel closed without an exit status)'))
              return
            }
            resolve({
              success: code === 0,
              exitCode: code,
              timedOut,
              stdout: stdout.text,
              stderr: stderr.text,
              durationMs: Date.now() - started,
            })
```

</details>

**依据 2 · 源码核查**：[packages/dsh-ssh/src/client/panel/TransferTab.tsx:236-249](https://github.com/zhu1090093659/dsh-web/blob/3b482bb4e36eb031fe10c9eb42c538298ee6cb18/packages/dsh-ssh/src/client/panel/TransferTab.tsx#L236-L249)

集中的目录浏览仍要由用户确认选择。

<details>
<summary>查看原文（14行）</summary>

```text
      {dialogOpen && alias !== '' && renderDirectoryDialog !== undefined && renderDirectoryDialog({
        open: true,
        busy: transfer !== null,
        listDirectory: async (path) => {
          const target = path === undefined ? normalizeRemoteDirPath(remotePath) : normalizeRemoteDirPath(path)
          const list = await api.ls(alias, target)
          return remoteEntriesToDirectoryListing(target, list)
        },
        onOpen: (picked) => {
          setRemotePath(formatRemoteDirectoryPath(picked))
          setDialogOpen(false)
        },
        onClose: () => { setDialogOpen(false) },
      })}
```

</details>

#### 缺口

- 缺同条件支持的耗时、回查及错误重试对照。
  **影响**：无法量化净收益。
  **进一步探讨**：记录一次只读成功和一次正常取消的用户判断、连接与独立核对。

[返回分类](../../views/categories/INFRASTRUCTURE.md) · [返回首页](../../../README.md)
