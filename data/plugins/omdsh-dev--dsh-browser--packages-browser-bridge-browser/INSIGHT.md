# dsh-bridge-browser

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

源码版本：[305efcb](https://github.com/omdsh-dev/dsh-browser/tree/305efcb28799c4fb8515d3ae6f5b53072741bec0/packages/browser/bridge-browser)

<!-- BEGIN META -->
[![GitHub ★ 1,206](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=1%2C206&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/omdsh-dev/dsh-browser)
<!-- END META -->

> **功能**：将 DeepSeek Harness 会话与浏览器扩展连接，提供受控标签页读取、操作、截图和开发者工具。

> **亮点**：[Q01](#research-q01) 用户可复用当前浏览器会话，将结构文本、动作与截图接到一个 DSH 会话里。[Q03](#research-q03) 新版将侧栏会话恢复拆成基线、投影与状态流，并在有订阅时为首条 prompt 先建立跟随。

> **主要限制**：[Q02](#research-q02) 连接通过认证后能驱动宿主会话，页面动作仍依赖扩展侧授权。断线与超时只说明回执未完结，失败后要检查页面是否已经改变。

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
  - [Q01 · 需要在已登录标签页核对结果的 DSH 用户，桥接子包怎样减少页面与会话之间的交接？](#detail-section-11)
  - [Q02 · 连接成立、浏览器动作授权及取消各由谁处理，哪些判断不能从回执推出？](#detail-section-12)
  - [Q03 · 新版 Gateway 分流如何影响第一次 prompt、侧栏重连、工作区和会话清理？](#detail-section-13)
  - [Q04 · 作者报告的浏览器更快是否足以支持常用账号直接采用，安装和退出由谁承担？](#detail-section-14)
  - [Q05 · 怎样验证在浏览器结果不确定时增加动作凭证是否减少错误重试？](#detail-section-15)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：需要在已有浏览器会话中复核表单或页面数据的 DSH 用户，可以把当前标签页交给侧栏会话，完成只读检查或可逆操作后再确认页面结果。

手动浏览配合原生 DSH 聊天适合偶发检查。独立 Playwright 环境适合隔离浏览器状态，涉及登录时可能需要另行配置测试会话。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 桥接与会话订阅 | 同一侧栏处理 DSH 会话和结果 | 需匹配宿主接口；单活动扩展连接 |
| 页面与控件读取 | 获得文本、目标和编号 | 用户须共享合适标签，不能假定页面内容稳定 |
| 页面操作 | 在获准标签导航或操作控件 | 扩展有独立授权，超时和取消未保证回滚 |
| 截图交付 | 转交所控标签图像 | 需宿主附件服务；大小限制时可能复拍 |
| 开发者工具 | 检查浏览器页面与调试信息 | 连接扩展声明支持后才挂载，要求独立许可 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| DSH 0.2.2-rc.5 的 Gateway、Connection 与 Web profile | 是 | 挂载宿主和订阅会话 | 没有要求的方法则入口拒绝加载 |
| 匹配的 Chrome／Firefox 扩展 | 是 | 在受控标签执行浏览器调用 | 未连接或掉线时桥无当前扩展 |
| 宿主附件服务 | 截图等图像路径需要 | 持久保存图片再投影 | 不能交付图像附件 |
| 独立开发者工具同意 | 仅该组调用需要 | 授权高权限浏览器动作 | 扩展侧拒绝未批准或目标变化的调用 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 接入 | 维护者挂载固定子包和扩展 | Web profile 出现桥；同一浏览器窗口连接正确实例 |
| 试用 | 用户共享测试标签，确认被授权的目标，做可逆操作 | 前后状态可回读；超时后先检查页面 |
| 退出 | 用户停止共享与断开，按管理器卸载两端 | 确认后续无桥接权限；另按需求保留会话材料 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次 | 构建与浏览器资源，金额未知 | 核对当前宿主及扩展，选择测试 profile | 接入耗时未知，版本明确 |
| 持续 | 文本、截图、宿主存储与模型上下文 | 目标审核、批准与结果回读 | 调用和人工费用均未测 |
| 失败恢复 | 复核通常需要新读取或模型调用，金额未知 | 区分页面修改、会话重连和本地退出 | 断线不能作为自动重试依据 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 会话共享 | 固定源码有结构文本和截图通道 | 生产页面与真实任务节时 |
| 恢复 | 桥在重连恢复前缀后启动后续事件泵 | 真实宿主重连的消息完整率 |
| 动作结果 | 桥回传工具回应，扩展检查浏览器目标 | 超时或取消后网站是否已改变 |

> **思考**：[Q02](#research-q02) 连接通过认证后能驱动宿主会话，页面动作仍依赖扩展侧授权。断线与超时只说明回执未完结，失败后要检查页面是否已经改变。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01) 用户可复用当前浏览器会话，将结构文本、动作与截图接到一个 DSH 会话里。[Q03](#research-q03) 新版将侧栏会话恢复拆成基线、投影与状态流，并在有订阅时为首条 prompt 先建立跟随。

[Q03](#research-q03) 将恢复快照的前缀和后续流排序，保留投影、状态和会话各自边界。会话写锁保护清理，进入文件删除前的归档恢复范围有限。

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q02](#research-q02) 连接通过认证后能驱动宿主会话，页面动作仍依赖扩展侧授权。断线与超时只说明回执未完结，失败后要检查页面是否已经改变。

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q04](#research-q04) 先在自己的可逆测试页验连接、授权和结果回读。若目标、权限或最终状态有疑问，断开共享并继续手工操作。保留会话时按 profile 卸载组件，不使用会话清理。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定源码支持桥接接线、取消与会话恢复机制。实际浏览器回执、关联清理和任务收益仍需在当前宿主验证，动作阶段回执属于待验证假设。

- 已检查：作者 README、包清单、源码路径 packages/browser/bridge-browser/package.json、packages/browser/bridge-browser/cordis.patch.yml、packages/browser/bridge-browser/src/index.ts、packages/browser/bridge-browser/src/browser-context.ts、packages/browser/bridge-browser/src/screenshot-tools.ts、packages/browser/bridge-browser/src/server.ts、packages/browser/bridge-browser/src/remote-host-api.ts、extensions/dsh-browser/src/background/index.ts、extensions/dsh-browser/src/background/authorization.ts、extensions/dsh-browser/src/background/tools.ts、packages/browser/bridge-browser/src/session-deferral.ts、packages/browser/bridge-browser/src/session-workspace.ts、packages/browser/bridge-browser/src/session-purge.ts、README.md、scripts/install.sh 及固定范围 inventory；组件：packages/browser/bridge-browser。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：覆盖固定子包入口、桥接、会话与权限关键路径，以及受该桥调用的扩展端实现。根工作区、浏览器扩展的其他界面和 DSH 上游实现没有纳入本次组件评分。
- 下一步：[Q05](#research-q05) 用自有测试页核对当前版本的重连、授权、实际页面副作用和回执，再记录模型请求、人工复核时间及失败条件。未运行目标代码或插件。

**分析版本**

- **仓库**：[omdsh-dev/dsh-browser](https://github.com/omdsh-dev/dsh-browser)
- **版本号**：0.0.7（[固定提交 305efcb](https://github.com/omdsh-dev/dsh-browser/tree/305efcb28799c4fb8515d3ae6f5b53072741bec0)）
- **版本日期**：2026-11-22（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q05](#research-q05) 增加经过脱敏的动作阶段回执，并要求重连时只读回查页面，可能减少未知状态下的重复动作。需用同任务和日志验证。

[Q05](#research-q05) 用自有测试页核对当前版本的重连、授权、实际页面副作用和回执，再记录模型请求、人工复核时间及失败条件。未运行目标代码或插件。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 2 | 248 | — | — | 4733 |
| .ts | source | 17 | 4782 | 3626 | 851 | — |
| .js | source | 1 | 180 | 160 | 9 | — |
| .ts | test | 16 | 4485 | 3984 | 122 | — |

</details>

**活跃度**

[![Issue 未关闭 17](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=17&color=737b86&logo=github)](https://github.com/omdsh-dev/dsh-browser/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 5](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=5&color=737b86&logo=github)](https://github.com/omdsh-dev/dsh-browser/issues?q=is%3Aissue+created%3A2026-11-10T01%3A53%3A02.131Z..2026-12-10T01%3A53%3A02.131Z) [![近30天关闭 4](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=4&color=737b86&logo=github)](https://github.com/omdsh-dev/dsh-browser/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-10T01%3A53%3A02.131Z..2026-12-10T01%3A53%3A02.131Z)



统计日期：2026-12-10。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：用户在已有登录的浏览器中交给 DSH 一项可逆操作时，桥接子包如何保持标签、授权、会话与页面结果各自可核对，在哪些条件下值得试用？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 需要在已登录标签页核对结果的 DSH 用户，桥接子包怎样减少页面与会话之间的交接？

**研究主题**：场景与需求、功能与机制、贡献与相对优势

#### 完整回答

适用场景是用户已经在其浏览器里打开一个测试业务页面，需要在侧栏让 DSH 找到同一个标签的控件、完成可逆操作并回读页面结果。合格结果以目标标签和业务对象相符、操作后页面状态能回读为准。相对人工来回复制页面，结构文本与交互对象沿同一会话传送；相对独立 Playwright 实例，现成浏览器登录状态可沿用。独立实例的隔离性在高敏感账户场景仍有价值，单次公开页面查询也未必值得安装两端。

Web profile 启动时从子包补丁加载导出入口。入口检查 DSH 的 Gateway 及 Connection，装入升级路由、浏览器工具、截图和可选开发者工具。DSH 提供会话与模型循环，扩展执行实际页面动作，桥提供运输、宿主映射与回执。显式跟随页面时，桥按会话替换 Inbox 里尚未消费的旧快照，尚未物化的会话只保留最新一份并在 Agent 创建时发送。普通快照走文本，截图经附件存储投影为图片与文字；PNG 入库命中大小限制时重新捕获一次 JPEG，所以可能对应不同瞬间。子包没有因此取得网站交易完成的凭证，仍须检查页面返回。

#### 证据与依据

**依据 1 · 源码核查**：[packages/browser/bridge-browser/package.json:13-43](https://github.com/omdsh-dev/dsh-browser/blob/305efcb28799c4fb8515d3ae6f5b53072741bec0/packages/browser/bridge-browser/package.json#L13-L43)

子包独立声明 DSH 补丁、客户端和宿主导出。

<details>
<summary>查看原文（31行）</summary>

```text
  "dsh": {
    "manifestVersion": 1,
    "bundle": {
      "patch": "./cordis.patch.yml"
    },
    "client": {
      "inject": [
        "@deepseek-ai/dsh-client-locale",
        "@deepseek-ai/dsh-client-ui-slots",
        "@deepseek-ai/dsh-client-ui-settings"
      ],
      "platform": "web"
    }
  },
  "type": "module",
  "main": "lib/index.js",
  "types": "lib/types/index.d.ts",
  "exports": {
    ".": {
      "types": "./lib/types/index.d.ts",
      "default": "./lib/index.js"
    },
    "./protocol": {
      "types": "./lib/types/protocol.d.ts",
      "default": "./lib/protocol.js"
    },
    "./client": "./lib/client.js",
    "./cordis.patch.yml": "./cordis.patch.yml",
    "./src/*": "./src/*",
    "./package.json": "./package.json",
    "./locale/*.json": "./locale/*.json"
```

</details>

**依据 2 · 源码核查**：[packages/browser/bridge-browser/cordis.patch.yml:21-29](https://github.com/omdsh-dev/dsh-browser/blob/305efcb28799c4fb8515d3ae6f5b53072741bec0/packages/browser/bridge-browser/cordis.patch.yml#L21-L29)

Web profile 加载实际的桥接入口及预算配置。

```text
- insert:
    - id: bridge-browser
      name: '@yuxianglin/dsh-bridge-browser'
      config:
        token: !!js process.env.DSH_EXT_TOKEN
        sessionWorkspacePath: !!js process.env.DSH_BROWSER_SESSION_WORKSPACE
        toolTimeoutMs: 90000
        snapshotMaxChars: 32000
        maxInteractiveItems: 60
```

**依据 3 · 源码核查**：[packages/browser/bridge-browser/src/index.ts:135-150](https://github.com/omdsh-dev/dsh-browser/blob/305efcb28799c4fb8515d3ae6f5b53072741bec0/packages/browser/bridge-browser/src/index.ts#L135-L150)

入口先检查宿主 Gateway 和 Connection。

<details>
<summary>查看原文（16行）</summary>

```text
export async function apply(ctx: Context, resolved: ResolvedConfig): Promise<void> {
  if (resolved.beacon && resolved.beaconPorts.length === 0) {
    throw new Error('bridge-browser: beaconPorts must name at least one port when the beacon is enabled')
  }

  const gateway = ctx.get('typertGateway') as unknown as GatewayCandidate | undefined
  const connection = ctx.get('connection') as unknown as HostConnectionLike | undefined
  if (gateway === undefined || !hasRemoteWireStream(gateway)) {
    throw new Error('bridge-browser: dsh 0.2.2-rc.5 is required (Gateway wireStream unavailable)')
  }
  if (connection === undefined || typeof connection.createPeer !== 'function') {
    throw new Error('bridge-browser: dsh 0.2.2-rc.5 is required (connection.createPeer unavailable)')
  }
  const tokenRes = await resolveToken(resolved.token)
  mountBridge(ctx, resolved, tokenRes, createRemoteHostApi(gateway, connection))
}
```

</details>

**依据 4 · 源码核查**：[packages/browser/bridge-browser/src/index.ts:258-269](https://github.com/omdsh-dev/dsh-browser/blob/305efcb28799c4fb8515d3ae6f5b53072741bec0/packages/browser/bridge-browser/src/index.ts#L258-L269)

挂载升级路由和可卸载的桥服务。

<details>
<summary>查看原文（12行）</summary>

```text
    injectBrowserSnapshot: (sessionId, snapshot) => { browserContext.inject(sessionId, snapshot) },
    purgeSession,
    onCapsChange: () => { syncDevToolsTools() },
  })

  const route: WebUpgradeRoute = {
    path: BRIDGE_PATH,
    handler: (req, socket, head) => { server.handleUpgrade(req, socket, head) },
  }
  ctx.effect(() => ctx.webServer.registerUpgrade(route), 'bridge-browser: /ext/bridge upgrade route')
  // 异步 disposer：HMR/卸载时先等桥完全关闭（socket/泵/acceptor 静默）再继续。
  ctx.effect(() => () => server.close(), 'bridge-browser: bridge server')
```

</details>

**依据 5 · 源码核查**：[packages/browser/bridge-browser/src/index.ts:304-317](https://github.com/omdsh-dev/dsh-browser/blob/305efcb28799c4fb8515d3ae6f5b53072741bec0/packages/browser/bridge-browser/src/index.ts#L304-L317)

普通工具与截图一同注册，卸载有 disposer。

<details>
<summary>查看原文（14行）</summary>

```text
  ctx.effect(() => {
    const disposers = registerBrowserTools(ctx, server, {
      toolTimeoutMs: resolved.toolTimeoutMs,
      snapshotMaxChars: resolved.snapshotMaxChars,
      maxInteractiveItems: resolved.maxInteractiveItems,
    })
    const disposeScreenshot = registerScreenshotTool(ctx, server, {
      toolTimeoutMs: resolved.toolTimeoutMs,
    })
    return () => {
      disposeScreenshot()
      for (const dispose of disposers.values()) dispose()
    }
  }, 'bridge-browser: browser tools')
```

</details>

**依据 6 · 源码核查**：[packages/browser/bridge-browser/src/browser-context.ts:49-89](https://github.com/omdsh-dev/dsh-browser/blob/305efcb28799c4fb8515d3ae6f5b53072741bec0/packages/browser/bridge-browser/src/browser-context.ts#L49-L89)

跟随页快照替换既有 Inbox 快照或按尚未物化会话暂存。

<details>
<summary>查看原文（41行）</summary>

```text
/** Supersede pending tab context through the durable Inbox command surface. */
function injectLatestSnapshot(agent: Agent, snapshot: string): void {
  for (const message of agent.inbox.nextStep) {
    if (message.source.kind === BROWSER_CONTEXT_KIND
      && message.source.form === 'snapshot') {
      agent.inbox.remove(message.id)
    }
  }
  agent.inject(createBrowserSnapshotMessage(snapshot))
}

/** Deliver followed-page snapshots to live or not-yet-materialized Agents. */
export class BrowserContextInjector {
  private readonly pending = new Map<string, string>()

  constructor(
    private readonly agents: Pick<AgentRegistry, 'get'>,
    private readonly maxPending = DEFAULT_MAX_PENDING,
  ) {
    if (!Number.isInteger(maxPending) || maxPending < 1) {
      throw new Error('browser context maxPending must be a positive integer')
    }
  }

  /** Inject now when possible; otherwise retain the newest snapshot per session. */
  inject(sessionId: string, snapshot: string): 'injected' | 'queued' {
    const agent = this.agents.get(sessionId as Parameters<AgentRegistry['get']>[0])
    if (agent !== undefined) {
      this.pending.delete(sessionId)
      injectLatestSnapshot(agent, snapshot)
      return 'injected'
    }

    // Refresh insertion order when the same provisional session follows again.
    this.pending.delete(sessionId)
    while (this.pending.size >= this.maxPending) {
      const oldest = this.pending.keys().next().value as string | undefined
      if (oldest === undefined) break
      this.pending.delete(oldest)
    }
    this.pending.set(sessionId, snapshot)
```

</details>

**依据 7 · 源码核查**：[packages/browser/bridge-browser/src/browser-context.ts:93-100](https://github.com/omdsh-dev/dsh-browser/blob/305efcb28799c4fb8515d3ae6f5b53072741bec0/packages/browser/bridge-browser/src/browser-context.ts#L93-L100)

Agent 物化时发送暂存快照。

```text
  /** Flush one provisional session at the supported Agent startup boundary. */
  activate(agent: Agent): boolean {
    const sessionId = String(agent.id)
    const snapshot = this.pending.get(sessionId)
    if (snapshot === undefined) return false
    injectLatestSnapshot(agent, snapshot)
    this.pending.delete(sessionId)
    return true
```

**依据 8 · 源码核查**：[packages/browser/bridge-browser/src/screenshot-tools.ts:130-160](https://github.com/omdsh-dev/dsh-browser/blob/305efcb28799c4fb8515d3ae6f5b53072741bec0/packages/browser/bridge-browser/src/screenshot-tools.ts#L130-L160)

图片入库失败的限额分支重新捕获 JPEG，并投影图像附件。

<details>
<summary>查看原文（31行）</summary>

```text
      const format = a.format ?? 'png'
      const result = await requestScreenshot(exec, wireArgs(format, a.quality))
      let ref: ImageAttachmentRef
      try {
        ref = await storeImage(result.image)
      } catch (error) {
        // A lossless png can exceed the per-image byte limit on large or
        // hidpi viewports; retry once as jpeg before giving up.
        if (format === 'png' && isAdmissionLimit(error)) {
          const fallback = await requestScreenshot(exec, wireArgs('jpeg', 80))
          ref = await storeImage(fallback.image)
        } else {
          throw error
        }
      }

      const summary = `Captured the controlled tab viewport (${ref.width}x${ref.height} ${ref.mediaType}, ${formatBytes(ref.bytes)}).`
      const metadata = {
        attachmentId: ref.attachmentId,
        mediaType: ref.mediaType,
        bytes: ref.bytes,
        width: ref.width,
        height: ref.height,
      }
      projections.set(exec as object, [
        { type: 'image', attachment: ref },
        { type: 'text', text: summary },
      ])
      return { text: summary, image: metadata }
    },
    projectContent: (exec) => projections.get(exec as object),
```

</details>

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 连接成立、浏览器动作授权及取消各由谁处理，哪些判断不能从回执推出？

**研究主题**：功能与机制、依赖、兼容与流程、缺陷与关键质疑

#### 完整回答

桥的升级路由自行验证首帧，再建立 owner 身份、可答交互的宿主 Peer。通常需要 bearer，源码对本机 Chromium 扩展来源有免 token 的分支，判断的是来源类型，粒度并未达到唯一扩展身份。远端连接即便通过握手也受宿主方法的本地限制。这个桥可操作宿主会话，适合信任本机环境和扩展的用户；不能据此把链接当成多租户授权边界。连接替换时旧连接中止并将进行中的调用置为 bridge-closed，流故障也会关闭连接以回到重新订阅路径。

开发者工具只有扩展声明支持才注册，扩展端实际执行独立的同意检查并在批准后复核标签和 frame，普通网页来源信任不代替这道控制；用户仍可在扩展设置或会话授予特定的持续授权，不能按工具在清单上就假定每次都有人工确认。浏览器调用发送请求 ID 和截止时间，预取消不会派发，超时或主动取消发送撤回帧。即便扩展再次检查取消，调用浏览器导航后仍可能收到取消或丢回执，不能由 bridge-closed 推出页面无副作用，应先按页面结果分类再继续。

#### 证据与依据

**依据 1 · 源码核查**：[packages/browser/bridge-browser/src/server.ts:305-332](https://github.com/omdsh-dev/dsh-browser/blob/305efcb28799c4fb8515d3ae6f5b53072741bec0/packages/browser/bridge-browser/src/server.ts#L305-L332)

展示实际握手与本机扩展例外的逻辑。

<details>
<summary>查看原文（28行）</summary>

```text
      }
      if (helloTimer !== undefined) {
        // Pending state: only `hello` is legal.
        if (frame.t !== 'hello') {
          ws.close(1008, 'hello first')
          return
        }
        // Zero-config local mode: loopback sockets skip the token (the
        // extension auto-discovers the bridge and connects without setup).
        // WebSockets have no same-origin policy, so a malicious page could
        // open a cross-origin socket to 127.0.0.1 with a loopback remote —
        // the loopback shortcut therefore requires a chrome-extension://
        // Origin (only extension contexts can present one; pages cannot
        // forge the header). Firefox moz-extension:// origins contain a
        // per-install UUID rather than the manifest's stable Gecko ID, so
        // they are not an identity boundary and must present the bearer token.
        // Non-loopback remotes must also present the bearer token.
        const loopbackNoToken = isLoopbackAddress(remoteAddress)
          && typeof origin === 'string'
          && origin.startsWith('chrome-extension://')
        if (!loopbackNoToken && !verifyToken(this.deps.token, frame.token)) {
          ws.close(4002, 'bad token')
          return
        }
        clearTimeout(helloTimer)
        helloTimer = undefined
        this.promote(ws, remoteAddress, frame.caps)
        return
```

</details>

**依据 2 · 源码核查**：[packages/browser/bridge-browser/src/remote-host-api.ts:140-150](https://github.com/omdsh-dev/dsh-browser/blob/305efcb28799c4fb8515d3ae6f5b53072741bec0/packages/browser/bridge-browser/src/remote-host-api.ts#L140-L150)

宿主 Peer 的身份和交互职责。

<details>
<summary>查看原文（11行）</summary>

```text
  constructor(
    private readonly gateway: TypertGatewayLike,
    connection: HostConnectionLike,
  ) {
    // Interactions default to `answer`; the bridge answers user-question
    // waterfalls for sessions it created, so it names that explicitly.
    this.peer = connection.createPeer({ principal: { kind: 'owner' }, interactions: 'answer' })
    this.fetchHandler = connection.createSharedFetchHandler('/api')
  }

  /**
```

</details>

**依据 3 · 源码核查**：[packages/browser/bridge-browser/src/server.ts:430-439](https://github.com/omdsh-dev/dsh-browser/blob/305efcb28799c4fb8515d3ae6f5b53072741bec0/packages/browser/bridge-browser/src/server.ts#L430-L439)

远端敏感宿主方法在进入执行前拒绝。

<details>
<summary>查看原文（10行）</summary>

```text
  private async handleRpc(frame: Extract<ClientFrame, { t: 'rpc' }>): Promise<void> {
    const conn = this.current
    /* v8 ignore next -- replacement race: a frame can land between a socket
    replacement and the next promotion; the re-check keeps the handler total */
    if (conn === null) return
    const forbidden = PRIVILEGED_METHODS.has(frame.method) && !isLoopbackAddress(conn.remoteAddress)
    if (forbidden) {
      sendFrame(conn.ws, { t: 'rpc.result', id: frame.id, ok: false, error: { code: 'forbidden', message: 'method is loopback-only' } })
      return
    }
```

</details>

**依据 4 · 源码核查**：[packages/browser/bridge-browser/src/server.ts:348-376](https://github.com/omdsh-dev/dsh-browser/blob/305efcb28799c4fb8515d3ae6f5b53072741bec0/packages/browser/bridge-browser/src/server.ts#L348-L376)

流故障主动关闭连接；能力协商与连接绑定。

<details>
<summary>查看原文（29行）</summary>

```text
    const abort = new AbortController()
    const ping = setInterval(() => { sendFrame(ws, { t: 'ping' }) }, this.deps.pingIntervalMs ?? PING_INTERVAL_MS)
    const pump = (async () => {
      try {
        for await (const frame of this.deps.api.events(abort.signal)) {
          if (ws.readyState !== WebSocket.OPEN) break
          sendFrame(ws, {
            t: 'event',
            frame,
          })
        }
      } catch (error: unknown) {
        if (!abort.signal.aborted && ws.readyState === WebSocket.OPEN) {
          sendFrame(ws, { t: 'error', code: 'stream-failed', message: String(error) })
          // An authenticated socket without its Remote streams is unusable but
          // otherwise appears healthy to the extension. Closing the generation
          // activates its bounded reconnect loop and rebuilds every follower.
          ws.close(1011, 'event stream failed')
        }
      }
    })()
    this.current = { ws, remoteAddress, clientCaps, abort, pump, ping }
    sendFrame(ws, { t: 'hello.ok', caps: this.deps.caps })
    // Notify only after the new connection owns the slot, so a listener reading
    // `devToolsSupported()` sees the capability that just arrived.
    this.deps.onCapsChange?.(clientCaps)
    ws.once('close', () => {
      clearInterval(ping)
      abort.abort()
```

</details>

**依据 5 · 源码核查**：[packages/browser/bridge-browser/src/server.ts:525-539](https://github.com/omdsh-dev/dsh-browser/blob/305efcb28799c4fb8515d3ae6f5b53072741bec0/packages/browser/bridge-browser/src/server.ts#L525-L539)

连接替换拒绝并清理旧连接待办。

<details>
<summary>查看原文（15行）</summary>

```text
  /** Close the current connection (if any) and settle its in-flight calls. */
  private replaceConnection(): void {
    const conn = this.current
    if (conn === null) return
    this.current = null
    clearInterval(conn.ping)
    conn.abort.abort()
    if (conn.ws.readyState === WebSocket.OPEN || conn.ws.readyState === WebSocket.CONNECTING) {
      conn.ws.close(4000, 'replaced')
    }
    for (const [id, pending] of this.pendingTools) {
      clearTimeout(pending.timer)
      this.pendingTools.delete(id)
      pending.reject(new BridgeToolError('bridge-closed', 'the extension connection was replaced'))
    }
```

</details>

**依据 6 · 源码核查**：[packages/browser/bridge-browser/src/index.ts:319-343](https://github.com/omdsh-dev/dsh-browser/blob/305efcb28799c4fb8515d3ae6f5b53072741bec0/packages/browser/bridge-browser/src/index.ts#L319-L343)

开发者工具随连接能力动态挂载。

<details>
<summary>查看原文（25行）</summary>

```text
  // High-privilege developer-tools group: registered only while the connected
  // extension advertises the capability (Chrome builds), so a Firefox or older
  // extension never offers tools it cannot serve. The extension keeps its own
  // approval policy in front of every call.
  const devToolsCall = createBrowserToolCall(server, resolved.toolTimeoutMs)
  let devToolsDisposers: Map<string, () => void> | undefined
  const syncDevToolsTools = (): void => {
    const supported = server.devToolsSupported()
    if (supported === (devToolsDisposers !== undefined)) return
    if (!supported) {
      for (const dispose of devToolsDisposers?.values() ?? []) dispose()
      devToolsDisposers = undefined
      ctx.logger.info('browser bridge: extension without developer-tools support; devtools tools unregistered')
      return
    }
    devToolsDisposers = registerBrowserDevTools(ctx, devToolsCall, {
      toolTimeoutMs: resolved.toolTimeoutMs,
      devToolsMaxChars: resolved.devToolsMaxChars,
    })
    ctx.logger.info('browser bridge: developer-tools group registered for the connected extension')
  }
  ctx.effect(() => () => {
    for (const dispose of devToolsDisposers?.values() ?? []) dispose()
    devToolsDisposers = undefined
  }, 'bridge-browser: developer tools')
```

</details>

**依据 7 · 源码核查**：[extensions/dsh-browser/src/background/index.ts:1543-1575](https://github.com/omdsh-dev/dsh-browser/blob/305efcb28799c4fb8515d3ae6f5b53072741bec0/extensions/dsh-browser/src/background/index.ts#L1543-L1575)

扩展侧先独立授权，再复核目标标签和 frame 后执行。

<details>
<summary>查看原文（33行）</summary>

```text
async function dispatchDevToolsTool(call: ToolCall, signal: AbortSignal): Promise<ToolAnswer> {
  if (signal.aborted) return devToolsCancelled()
  const target = await resolveToolTab(call.sessionId)
  if ('ok' in target) return target
  const activeCall = activeToolCalls.get(call.id)
  if (activeCall !== undefined) activeCall.tabId = target.id
  if (signal.aborted) return devToolsCancelled()
  const frames = await listTabFrames(target.id!, target.url)
  const prompt = devToolsApprovalForCall(call, frames)
  const authorization = await authorizeToolCall(prompt, signal, target.windowId ?? 0, call.sessionId)
  if (signal.aborted) return devToolsCancelled()
  if (authorization !== 'approved') {
    return {
      ok: false,
      error: { code: authorization === 'timed-out' ? 'timeout' : 'action-failed', message: approvalFailureMessage(prompt, authorization) },
    }
  }
  try {
    const validate = async (executionTarget: { tabId: number }): Promise<void> => {
      if (signal.aborted) throw new Error('The developer-tools call was cancelled.')
      const current = await resolveToolTab(call.sessionId)
      if ('ok' in current || current.id !== target.id || executionTarget.tabId !== target.id) {
        throw new Error('The controlled tab changed while approval was pending. Request approval again.')
      }
      const currentFrames = await listTabFrames(target.id!, current.url)
      if (signal.aborted || frames.length !== currentFrames.length || frames.some((frame) => {
        const currentFrame = currentFrames.find((candidate) => candidate.frameId === frame.frameId)
        return currentFrame === undefined || frameDocumentKey(frame) !== frameDocumentKey(currentFrame)
      })) {
        throw new Error('The page changed while approval was pending. Request approval again.')
      }
    }
    return { ok: true, result: await devTools.handle(call.name, call.args, call.sessionId, validate) }
```

</details>

**依据 8 · 源码核查**：[extensions/dsh-browser/src/background/authorization.ts:45-71](https://github.com/omdsh-dev/dsh-browser/blob/305efcb28799c4fb8515d3ae6f5b53072741bec0/extensions/dsh-browser/src/background/authorization.ts#L45-L71)

开发者工具独立提示与授权类别。

<details>
<summary>查看原文（27行）</summary>

```text
/**
 * The approval prompt for one developer-tools call.
 *
 * Every devtools call requires its own consent or an explicit developer-tools
 * setting/session grant. Origin trust and unrestricted access never cover it. Only the
 * model-facing presentation differs between read-shaped and action-shaped calls.
 * @param call - the tool call awaiting a decision.
 * @param frames - the controlled tab's frames, for the origin list.
 * @param locale - UI locale for the summary text.
 * @returns the prompt handed to the side panel.
 */
export function devToolsApprovalForCall(
  call: ToolCall,
  frames: TabFrame[],
  locale: UiLocale = getUiLocale(),
): ApprovalPrompt {
  const destructive = call.name === 'browser_devtools_set_element_style'
    || call.name === 'browser_devtools_set_element_attribute'
    || call.name === 'browser_console_eval'
  return {
    kind: destructive ? 'action' : 'read',
    action: call.name,
    summary: summarizeDevToolsAction(call, locale),
    origins: uniqueOrigins(frames.filter((frame) => frame.frameId === 0), frames),
    // Session trust for devtools is granted through the dedicated prompt path,
    // never as a blanket "trust this origin for every browser action".
    canTrust: false,
```

</details>

**依据 9 · 源码核查**：[packages/browser/bridge-browser/src/server.ts:200-241](https://github.com/omdsh-dev/dsh-browser/blob/305efcb28799c4fb8515d3ae6f5b53072741bec0/packages/browser/bridge-browser/src/server.ts#L200-L241)

派发前检查取消并跨桥标记截止、发送撤回。

<details>
<summary>查看原文（42行）</summary>

```text
    const conn = this.current
    if (conn === null) {
      throw new BridgeToolError('bridge-closed', 'no browser extension is connected to the bridge')
    }
    // A caller that already aborted must not dispatch: the abort listener
    // below does not replay for pre-aborted signals, so the call would be
    // sent to the extension and executed despite the cancellation.
    if (signal.aborted) {
      throw new BridgeToolError('bridge-closed', 'tool call cancelled before dispatch')
    }
    const id = randomUUID()
    const expiresAt = Date.now() + timeoutMs
    return new Promise<unknown>((resolve, reject) => {
      let timer: NodeJS.Timeout
      const settle = (error: BridgeToolError): void => {
        clearTimeout(timer)
        this.pendingTools.delete(id)
        signal.removeEventListener('abort', onAbort)
        reject(error)
      }
      const cancel = (error: BridgeToolError): void => {
        // The extension may be paused on a user approval after the caller has
        // stopped waiting. Withdraw that approval before settling locally so
        // a late click cannot execute an expired action.
        sendFrame(conn.ws, { t: 'tool.cancel', id })
        settle(error)
      }
      const onAbort = (): void => {
        cancel(new BridgeToolError('bridge-closed', 'tool call cancelled before the extension answered'))
      }
      timer = setTimeout(() => {
        cancel(new BridgeToolError('timeout', `browser action "${name}" timed out after ${timeoutMs}ms`))
      }, timeoutMs)
      signal.addEventListener('abort', onAbort, { once: true })
      this.pendingTools.set(id, { resolve, reject, timer })
      conn.ws.send(JSON.stringify({
        t: 'tool.call',
        id,
        name,
        args,
        expiresAt,
        ...(sessionId === undefined ? {} : { sessionId }),
```

</details>

**依据 10 · 源码核查**：[extensions/dsh-browser/src/background/tools.ts:255-271](https://github.com/omdsh-dev/dsh-browser/blob/305efcb28799c4fb8515d3ae6f5b53072741bec0/extensions/dsh-browser/src/background/tools.ts#L255-L271)

真实浏览器 API 在完成回执之前开始导航。

<details>
<summary>查看原文（17行）</summary>

```text
  if (call.name === 'browser_snapshot') return tabMetadataSnapshot(tabId, windowId, tabTitle, tabUrl, budget.maxChars)
  if (!TAB_NATIVE_TOOLS.has(call.name)) return undefined
  if (isCancelled(call, signal)) return cancelled()
  if (targetStillAllowed?.() === false) return targetChanged()

  let operation: Promise<unknown>
  let text: string
  try {
    switch (call.name) {
      case 'browser_navigate': {
        const requested = parseHttpUrl(call.args.url)
        if (requested === undefined) {
          return { ok: false, error: { code: 'action-failed', message: 'url must be a complete http or https URL.' } }
        }
        commitAction?.()
        operation = chrome.tabs.update(tabId, { url: requested.href })
        text = `Navigating to ${requested.href}. Call browser_snapshot again after the page loads.`
```

</details>

**依据 11 · 源码核查**：[extensions/dsh-browser/src/background/tools.ts:291-300](https://github.com/omdsh-dev/dsh-browser/blob/305efcb28799c4fb8515d3ae6f5b53072741bec0/extensions/dsh-browser/src/background/tools.ts#L291-L300)

浏览器操作完成后仍检查取消和目标是否变化。

<details>
<summary>查看原文（10行）</summary>

```text
    }
    resetTabSnapshot(tabId)
    await operation
  } catch (error: unknown) {
    const detail = error instanceof Error ? error.message : String(error)
    return unavailable(`The browser-level operation failed: ${detail}`)
  }
  if (isCancelled(call, signal)) return cancelled()
  if (targetStillAllowed?.() === false) return targetChanged()
  return { ok: true, result: { text, navigationPending: true } }
```

</details>

#### 缺口

- 没有验证固定版本及实际浏览器权限组合下的断线和取消。
  **影响**：权限回读和页面最终状态必须作为试用条件。
  **进一步探讨**：在独立浏览器 profile 用自有测试页验证拒绝、断线与状态回读。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 新版 Gateway 分流如何影响第一次 prompt、侧栏重连、工作区和会话清理？

**研究主题**：功能与机制、依赖、兼容与流程、工程质量与复用

#### 完整回答

新版桥需要 0.2.2-rc.5 的 Gateway wireStream 和 connection.createPeer。尚未发送内容的临时会话保存在桥进程，空 content 的继续请求直接返回 provisional-session。首条实际 prompt 共用物化中的 promise，创建真实会话后重放权限预设，再重放模型选择，任何失败会阻止 prompt 继续。真实会话可能已先创建，因此这个失败不能等同于没有持久状态。指定 workspace 会保留，自动分组失败会警告并继续创建未分组会话。

有活跃事件流时，桥在 prompt 调用前等该会话 follower，先建立投影订阅再读取 follow 快照并监听状态；快照带正在生成的前缀时先提交前缀给事件队列，再开后续泵。它处理的是侧栏重连时快照和增量并发的边界，Host 仍负责会话持久化。新版清理在持久层持有独占写句柄后先归档，并等待关联 worktree 清理，再删除文件。若进入文件删除前失败而桥刚归档该会话，会尝试恢复原来的归档状态。进入删除后只报告失败阶段和释放错误，无法承诺恢复已删文件；旧稿的「归档后删除」仍成立，但不应把前置失败和已开始清理合成一个结果。

#### 证据与依据

**依据 1 · 源码核查**：[packages/browser/bridge-browser/src/index.ts:135-150](https://github.com/omdsh-dev/dsh-browser/blob/305efcb28799c4fb8515d3ae6f5b53072741bec0/packages/browser/bridge-browser/src/index.ts#L135-L150)

宿主能力显式前置校验。

<details>
<summary>查看原文（16行）</summary>

```text
export async function apply(ctx: Context, resolved: ResolvedConfig): Promise<void> {
  if (resolved.beacon && resolved.beaconPorts.length === 0) {
    throw new Error('bridge-browser: beaconPorts must name at least one port when the beacon is enabled')
  }

  const gateway = ctx.get('typertGateway') as unknown as GatewayCandidate | undefined
  const connection = ctx.get('connection') as unknown as HostConnectionLike | undefined
  if (gateway === undefined || !hasRemoteWireStream(gateway)) {
    throw new Error('bridge-browser: dsh 0.2.2-rc.5 is required (Gateway wireStream unavailable)')
  }
  if (connection === undefined || typeof connection.createPeer !== 'function') {
    throw new Error('bridge-browser: dsh 0.2.2-rc.5 is required (connection.createPeer unavailable)')
  }
  const tokenRes = await resolveToken(resolved.token)
  mountBridge(ctx, resolved, tokenRes, createRemoteHostApi(gateway, connection))
}
```

</details>

**依据 2 · 源码核查**：[packages/browser/bridge-browser/src/session-deferral.ts:81-119](https://github.com/omdsh-dev/dsh-browser/blob/305efcb28799c4fb8515d3ae6f5b53072741bec0/packages/browser/bridge-browser/src/session-deferral.ts#L81-L119)

先建会话，再按顺序补齐权限、模型，失败返回到调用方。

<details>
<summary>查看原文（39行）</summary>

```text
  async function materialize(sessionId: string, entry: ProvisionalEntry, signal: AbortSignal): Promise<HostRpcResult> {
    if (!entry.materialized) {
      const created = await api.call({
        rpcId: crypto.randomUUID(),
        method: 'session.create',
        payload: { ...entry.payload, sessionId },
        signal,
      })
      if (!created.ok) return created
      entry.materialized = true
    }
    // All prompts share this barrier, including those arriving during selection.
    // A changed choice must also succeed before any queued prompt is admitted:
    // the permission preset first, so the prompt never runs under the wrong
    // sandbox/approval knobs, then the model selection.
    while (entry.pendingPreset !== undefined) {
      const preset = entry.pendingPreset
      const applied = await api.call({
        rpcId: crypto.randomUUID(),
        method: 'session.setPermission',
        payload: { sessionId, preset },
        signal,
      })
      if (!applied.ok) return applied
      if (entry.pendingPreset === preset) delete entry.pendingPreset
    }
    while (entry.selection !== undefined) {
      const selection = entry.selection
      const selected = await api.call({
        rpcId: crypto.randomUUID(),
        method: 'session.selectModel',
        payload: { sessionId, ...selection },
        signal,
      })
      if (!selected.ok) return selected
      if (entry.selection === selection) delete entry.selection
    }
    provisional.delete(sessionId)
    return { ok: true, value: { sessionId } }
```

</details>

**依据 3 · 源码核查**：[packages/browser/bridge-browser/src/session-deferral.ts:199-221](https://github.com/omdsh-dev/dsh-browser/blob/305efcb28799c4fb8515d3ae6f5b53072741bec0/packages/browser/bridge-browser/src/session-deferral.ts#L199-L221)

空继续拒绝及共享物化屏障。

<details>
<summary>查看原文（23行）</summary>

```text
      if (call.method !== 'session.prompt') return api.call(call)
      const sessionId = sessionIdOf(call.payload)
      if (sessionId === undefined) return api.call(call)
      const entry = provisional.get(sessionId)
      if (entry === undefined) return api.call(call)
      if (isRecord(call.payload) && Array.isArray(call.payload.content) && call.payload.content.length === 0) {
        return {
          ok: false,
          error: { code: 'provisional-session', message: 'this session has no generation to continue', details: {} },
        }
      }
      const existing = materializing.get(sessionId)
      const pending = existing ?? materialize(sessionId, entry, call.signal)
      if (existing === undefined) {
        materializing.set(sessionId, pending)
        void pending.then(
          () => { materializing.delete(sessionId) },
          () => { materializing.delete(sessionId) },
        )
      }
      const created = await pending
      if (!created.ok) return created
      return api.call(call)
```

</details>

**依据 4 · 源码核查**：[packages/browser/bridge-browser/src/remote-host-api.ts:178-202](https://github.com/omdsh-dev/dsh-browser/blob/305efcb28799c4fb8515d3ae6f5b53072741bec0/packages/browser/bridge-browser/src/remote-host-api.ts#L178-L202)

存在事件流时，在 prompt 前建立 follower，成功后标记作者会话。

<details>
<summary>查看原文（25行）</summary>

```text
    try {
      // Deferred Sessions have no history call with which to establish the
      // follower. Open it after materialization and before prompt admission,
      // so the first user/turn events cannot race past the extension.
      if (call.method === 'session.prompt') {
        const sessionId = sessionIdOf(call.payload)
        if (sessionId !== undefined) await this.activeEvents?.ensureSessionFollow(sessionId, call.signal)
      }
      const value = await this.invoke({
        namespace: target.namespace,
        method: target.method,
        args: target.args,
        signal: call.signal,
      })
      // Only claim ownership after a successful create/prompt. A failed prompt
      // against a Desktop session must not steal later ask_user_question away
      // from the native waterfall.
      if (call.method === 'session.create' || call.method === 'session.prompt') {
        this.extensionSessions.note(sessionIdOf(call.payload))
        this.extensionSessions.note(sessionIdOf(value))
        if (typeof value === 'string') this.extensionSessions.note(value)
      }
      return { ok: true, value: target.adapt?.(value) ?? value }
    } catch (error: unknown) {
      return { ok: false, error: this.failure(error) }
```

</details>

**依据 5 · 源码核查**：[packages/browser/bridge-browser/src/remote-host-api.ts:629-657](https://github.com/omdsh-dev/dsh-browser/blob/305efcb28799c4fb8515d3ae6f5b53072741bec0/packages/browser/bridge-browser/src/remote-host-api.ts#L629-L657)

建立投影订阅再读取 follow 快照。

<details>
<summary>查看原文（29行）</summary>

```text
        args: { request: { sessionId } },
      }, signal)
      const projectionIterator = projections[Symbol.asyncIterator]()
      iterators.push(projectionIterator)
      const ready = await projectionIterator.next()
      if (ready.done || !isRecord(ready.value) || ready.value.type !== 'ready') {
        throw new TypeError('session/observeProjections did not begin with ready')
      }
      const source = await openWireStream(this.gateway,
        this.peer,
        'session/follow',
        {
          args: {
            request: {
              address: { kind: 'session', sessionId },
              activate: false,
              assistantStream: true,
              ...(maxMessages === undefined ? {} : { maxMessages }),
            },
          },
        },
        signal,
      )
      const iterator = source[Symbol.asyncIterator]()
      iterators.push(iterator)
      const first = await iterator.next()
      if (first.done || !isSessionSnapshot(first.value)) {
        throw new TypeError('session/follow did not begin with a snapshot')
      }
```

</details>

**依据 6 · 源码核查**：[packages/browser/bridge-browser/src/remote-host-api.ts:665-699](https://github.com/omdsh-dev/dsh-browser/blob/305efcb28799c4fb8515d3ae6f5b53072741bec0/packages/browser/bridge-browser/src/remote-host-api.ts#L665-L699)

恢复快照前缀在后续观察者前送入队列；失败关闭已建迭代器。

<details>
<summary>查看原文（35行）</summary>

```text
      const snapshotId = first.value.assistantStream === undefined ? undefined : crypto.randomUUID()
      const snapshot: SessionSnapshot = {
        cursor: first.value.cursor,
        records: first.value.records,
        hasMore: first.value.hasMore,
        ...(first.value.projections === undefined ? {} : { projections: first.value.projections }),
        ...(first.value.assistantStream === undefined ? {} : { assistantStream: first.value.assistantStream }),
        ...(snapshotId === undefined ? {} : { snapshotId }),
      }
      // Publish the reconnect prefix before any suffix chunks. RPC responses
      // and pushed events can otherwise race, dropping the beginning of an
      // already-running attempt when the panel reopens its history.
      if (first.value.assistantStream !== undefined) {
        this.queue.push({
          rpcId: crypto.randomUUID(),
          method: 'session/assistant-stream',
          payload: {
            sessionId,
            snapshotId,
            history: historyValue(snapshot),
            frame: { type: 'snapshot', baseline: first.value.assistantStream },
          },
        })
      }
      const projectionSeq = isRecord(first.value.projections) && typeof first.value.projections.asOfSeq === 'number'
        ? first.value.projections.asOfSeq : first.value.cursor
      this.track(this.pumpSessionObserver(sessionId, follower, projectionIterator, signal, 'projection', projectionSeq))
      this.track(this.pumpSessionObserver(sessionId, follower, stateIterator, signal, 'state'))
      this.track(this.pumpSessionEvents(sessionId, follower, iterator, signal))
      return snapshot
    } catch (error: unknown) {
      controller.abort(error)
      await Promise.all(iterators.map(iterator => iterator.return?.()))
      if (this.followers.get(sessionId) === follower) this.followers.delete(sessionId)
      throw error
```

</details>

**依据 7 · 源码核查**：[packages/browser/bridge-browser/src/session-workspace.ts:58-77](https://github.com/omdsh-dev/dsh-browser/blob/305efcb28799c4fb8515d3ae6f5b53072741bec0/packages/browser/bridge-browser/src/session-workspace.ts#L58-L77)

显式分组保留，自动分组失败回退无默认分组。

<details>
<summary>查看原文（20行）</summary>

```text
      } catch (error: unknown) {
        warn(
          `browser bridge: could not prepare session workspace "${workspacePath}": `
          + `${String(error)}; sessions will remain ungrouped`,
        )
        return undefined
      }
    })()
    return workspacePromise
  }

  return {
    async call(call: HostRpcCall): Promise<HostRpcResult> {
      if (call.method !== 'session.create' || !isRecord(call.payload)) return api.call(call)
      if (call.payload.workspaceId !== undefined) return api.call(call)
      const workspaceId = await ensureWorkspace()
      if (workspaceId === undefined) return api.call(call)
      const payload: Record<string, unknown> = { ...call.payload, workspaceId }
      delete payload.cwd
      return api.call({ ...call, payload })
```

</details>

**依据 8 · 源码核查**：[packages/browser/bridge-browser/src/index.ts:208-243](https://github.com/omdsh-dev/dsh-browser/blob/305efcb28799c4fb8515d3ae6f5b53072741bec0/packages/browser/bridge-browser/src/index.ts#L208-L243)

延迟清理及只在原先未归档时提供恢复。

<details>
<summary>查看原文（36行）</summary>

```text
      archiveSession: async (id) => {
        const workspace = await api.call({
          rpcId: randomUUID(), method: 'workspace.list', payload: {}, signal: new AbortController().signal,
        })
        if (!workspace.ok) throw new Error(workspace.error.message)
        if (!isRecord(workspace.value) || !Array.isArray(workspace.value.archivedSessionIds)) {
          throw new TypeError('workspace.list returned an invalid archive set')
        }
        const wasArchived = workspace.value.archivedSessionIds.includes(id)
        const archived = await api.call({
          rpcId: randomUUID(),
          method: 'workspace.archiveSession',
          payload: { sessionId: id },
          signal: new AbortController().signal,
        })
        if (!archived.ok) throw new Error(archived.error.message)
        if (wasArchived) return
        return async () => {
          const restored = await api.call({
            rpcId: randomUUID(), method: 'workspace.unarchiveSession', payload: { sessionId: id },
            signal: new AbortController().signal,
          })
          if (!restored.ok) throw new Error(restored.error.message)
        }
      },
      waitForArchiveCleanup: async (id) => {
        const worktrees = ctx.get('worktrees')
        if (worktrees === undefined) return
        const query = ctx.get('sessionQuery')
        if (query === undefined) throw new Error('session query is required to finish worktree cleanup')
        const session = await query.inspectSession(id as Parameters<typeof query.inspectSession>[0], session => session)
        const pending = await worktrees.cleanupOf(session, null)
        const cleanup = pending?.status === 'scheduled'
          ? await worktrees.cleanupOf(session, pending.revision) : pending
        if (cleanup?.status === 'failed') throw new Error('worktree cleanup failed')
      },
```

</details>

**依据 9 · 源码核查**：[packages/browser/bridge-browser/src/session-purge.ts:111-166](https://github.com/omdsh-dev/dsh-browser/blob/305efcb28799c4fb8515d3ae6f5b53072741bec0/packages/browser/bridge-browser/src/session-purge.ts#L111-L166)

写句柄、清理阶段、有限恢复和释放错误独立处理。

<details>
<summary>查看原文（56行）</summary>

```text
  let ownership: { close(): Promise<void> }
  try {
    ownership = await deps.acquireOwnership(sessionId)
  } catch (error: unknown) {
    // Match the public error identity across independently loaded runtime
    // copies without depending on a private JSONL lock implementation.
    if (error instanceof Error && error.name === 'SessionAlreadyOwnedError') {
      throw new SessionPurgeError(
        'running',
        'session is still owned by a runtime; release the session or restart that runtime, then retry deletion',
      )
    }
    throw new SessionPurgeError('internal', `could not acquire exclusive session ownership: ${String(error)}`)
  }
  let failure: unknown
  let archived = false
  let restoreArchive: void | (() => Promise<void>) = undefined
  let removing = false
  try {
    // The public archive API checks existence. Calling it after deletion
    // succeeds only accidentally when its header cache already knows this id.
    restoreArchive = await deps.archiveSession(sessionId)
    archived = true
    await deps.waitForArchiveCleanup?.(sessionId)
    removing = true
    for (const target of targets) {
      if (!(await lstat(target)).isDirectory()) throw new Error(`session directory changed: ${target}`)
      // Re-scan after write-open: opening an old log may materialize V3.
      for (const entry of await readdir(target)) {
        if (entry === SESSION_LOCK_FILENAME) continue
        await rm(path.join(target, entry), { recursive: true, force: true })
      }
    }
  } catch (error: unknown) {
    let cause = error
    if (!removing && restoreArchive !== undefined) {
      try {
        await restoreArchive()
        archived = false
      } catch (restoreError: unknown) {
        cause = new AggregateError([error, restoreError], 'worktree cleanup and archive restoration failed')
      }
    }
    failure = new SessionPurgeError('internal', archived
      ? `session was archived, but durable cleanup failed: ${String(cause)}`
      : `session cleanup failed: ${String(cause)}`, { cause })
  } finally {
    try {
      await ownership.close()
    } catch (error: unknown) {
      failure = failure === undefined
        ? new SessionPurgeError('internal', `session was archived and cleared, but ownership release failed: ${String(error)}`, { cause: error })
        : new SessionPurgeError('internal', `${String(failure)}; ownership release also failed: ${String(error)}`, {
          cause: new AggregateError([failure, error], 'session purge and ownership release failed'),
        })
    }
```

</details>

#### 缺口

- 尚无当前版本真实 DSH 在首条消息断线和关联工作区清理失败时的回读记录。
  **影响**：不能据代码断言侧栏流无丢失或删除可整体回滚。
  **进一步探讨**：分别核对会话日志、侧栏消息和工作区状态，保留恢复时的请求顺序。

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 作者报告的浏览器更快是否足以支持常用账号直接采用，安装和退出由谁承担？

**研究主题**：效果与总成本、缺陷与关键质疑、采用判断

#### 完整回答

不宜用作者比较替换本团队的采用验证。根 README 给出六种任务各五个确定性种子，两种后端均 30 次成功，平均 5.32 秒与 6.67 秒。它表明作者在受控页面上测过两套执行后端，不能外推到当前固定版本的真实登录系统、写操作与恢复周期。可控用途是熟悉 DSH profile 的开发者，在本机自有测试站做一次表单填写并保留页面结果，与手动浏览和原生聊天流程比较。

首次需构建并挂载桥、加载浏览器扩展且核对 profile 版本；Firefox 和 Chrome 的连接设置有差异。持续要检查目标标签、批准动作和页面回读；文本、截图与持久附件带来资源负担，现金费用和合格任务耗时没有同条件核算。失败先检查页面是否已改变、侧栏是否重新看到会话，再评估是否继续。退出可以撤销浏览器共享并断开连接，按管理方式卸载扩展和桥，然后手动浏览；会话和附件按自身保留需求处理，退出不是会话 purge，也不会回滚网站已执行动作。

#### 证据与依据

**依据 1 · 作者声明**：[README.md:37-46](https://github.com/omdsh-dev/dsh-browser/blob/305efcb28799c4fb8515d3ae6f5b53072741bec0/README.md#L37-L46)

作者报告受控对照、成功口径和平均延迟。

<details>
<summary>查看原文（10行）</summary>

```text
## Performance

In a paired 60-run end-to-end benchmark on August 18, 2026, both backends completed all 30 assigned runs successfully, while dsh Browser Control required fewer model/tool round trips and finished faster:

| Backend | Success | Mean end-to-end latency | Mean browser tool calls |
|---|---:|---:|---:|
| **dsh Browser Control** | **30/30** | **5.32 s** | **3.4** |
| Matched Playwright baseline | 30/30 | 6.67 s | 4.7 |

The paired Playwright / extension duration ratio was **1.24** (95% CI **1.16–1.34**): Playwright took about 24% longer, or equivalently, dsh Browser Control reduced latency by about 20% and saved 1.35 seconds per task on average. The suite used six browser tasks, five deterministic seeds, the same DSH profile and model (`deepseek-v4-flash`), and independently validated page state. See the [benchmark methodology and reproduction guide](benchmark/README.md).
```

</details>

**依据 2 · 作者声明**：[README.md:109-116](https://github.com/omdsh-dev/dsh-browser/blob/305efcb28799c4fb8515d3ae6f5b53072741bec0/README.md#L109-L116)

作者说明 Firefox 临时加载与认证配置的差异。

````text
Firefox uses a separate MV3 manifest, event-page background, and sidebar. Build it from a checkout, then open `about:debugging#/runtime/this-firefox`, choose **Load Temporary Add-on**, and select `extensions/dsh-browser/dist-firefox/manifest.json`:

```sh
pnpm install
pnpm --filter dsh-browser-extension run build:firefox
```

The bridge address is still auto-discovered. Firefox's `moz-extension://` UUID does not authenticate an add-on, so copy the bearer token from `~/.dsh/ext-bridge-token` into the extension settings (the dsh startup log reports that file's path). Signed distribution can package the same `dist-firefox/` output.
````

**依据 3 · 源码核查**：[scripts/install.sh:302-331](https://github.com/omdsh-dev/dsh-browser/blob/305efcb28799c4fb8515d3ae6f5b53072741bec0/scripts/install.sh#L302-L331)

安装器构建子包并绑定 Web profile。

<details>
<summary>查看原文（30行）</summary>

```text
PLUGIN="$ROOT/packages/browser/bridge-browser"
WEB_PROFILE_MANIFEST="$DSH_HOME_DIR/profiles/web/package.json"
LEGACY_PLUGIN="@deepseek-ai/dsh-bridge-browser"

profile_has_dependency() {
  local manifest="$1"
  local package_name="$2"

  [ -f "$manifest" ] || return 1
  node -e '
    const manifest = require(process.argv[1]);
    process.exit(Object.hasOwn(manifest.dependencies ?? {}, process.argv[2]) ? 0 : 1);
  ' "$manifest" "$package_name"
}

require_command pnpm "未找到 pnpm；请先启用 Corepack 或安装 pnpm。" "pnpm was not found; enable Corepack or install pnpm first."
require_command node "未找到 Node.js；请先安装受支持的 Node.js 版本。" "Node.js was not found; install a supported Node.js version first."
node -e 'const [major, minor] = process.versions.node.split(".").map(Number); process.exit(major > 24 || (major === 24 && minor >= 9) ? 0 : 1)' ||
  fail_pair "需要 Node.js 24.9.0 或更新版本。" "Node.js 24.9.0 or newer is required."
require_command rsync "未找到 rsync；请先安装 rsync。" "rsync was not found; install rsync first."

print_step 1 "构建浏览器桥" "Build the browser bridge"
(cd "$ROOT" && pnpm install --frozen-lockfile >/dev/null 2>&1)
(cd "$ROOT" && pnpm --filter @yuxianglin/dsh-bridge-browser run build >/dev/null 2>&1)

print_step 2 "注册到本机 web profile" "Register with the local web profile"
if profile_has_dependency "$WEB_PROFILE_MANIFEST" "$LEGACY_PLUGIN"; then
  (cd "$ROOT" && pnpm exec dsh plugin --profile web remove "$LEGACY_PLUGIN" >/dev/null)
fi
(cd "$ROOT" && pnpm exec dsh plugin --profile web add -w "@yuxianglin/dsh-bridge-browser@link:$PLUGIN" >/dev/null)
```

</details>

**依据 4 · 作者声明**：[README.md:91-101](https://github.com/omdsh-dev/dsh-browser/blob/305efcb28799c4fb8515d3ae6f5b53072741bec0/README.md#L91-L101)

作者给出卸载入口与应用退出条件。

<details>
<summary>查看原文（11行）</summary>

````text
Open **Settings → Uninstall dsh-browser** in the extension, copy the command, and run it in Terminal.

You can also run it directly. On macOS or Linux:

```sh
curl -fsSL https://raw.githubusercontent.com/Lum1104/dsh-browser/refs/heads/main/scripts/uninstall.sh | bash
```

On Windows:

```powershell
````

</details>

**依据 5 · 源码核查**：[packages/browser/bridge-browser/src/server.ts:525-539](https://github.com/omdsh-dev/dsh-browser/blob/305efcb28799c4fb8515d3ae6f5b53072741bec0/packages/browser/bridge-browser/src/server.ts#L525-L539)

断线结束旧调用，但无法回读网站结果。

<details>
<summary>查看原文（15行）</summary>

```text
  /** Close the current connection (if any) and settle its in-flight calls. */
  private replaceConnection(): void {
    const conn = this.current
    if (conn === null) return
    this.current = null
    clearInterval(conn.ping)
    conn.abort.abort()
    if (conn.ws.readyState === WebSocket.OPEN || conn.ws.readyState === WebSocket.CONNECTING) {
      conn.ws.close(4000, 'replaced')
    }
    for (const [id, pending] of this.pendingTools) {
      clearTimeout(pending.timer)
      this.pendingTools.delete(id)
      pending.reject(new BridgeToolError('bridge-closed', 'the extension connection was replaced'))
    }
```

</details>

#### 缺口

- 缺同版本与现有页面流程对照及其人审、调用、附件成本。
  **影响**：不能从简单任务的平均延迟断言用户获得节时或收益。
  **进一步探讨**：固定相同测试账号和页面，以页面结果合格率、审批耗时和回执重建时间比较。

<a id="research-q05"></a>

<a id="detail-section-15"></a>

### Q05 · 怎样验证在浏览器结果不确定时增加动作凭证是否减少错误重试？

**研究主题**：新假设与验证、采用判断

#### 完整回答

可检验的方向是增加最小的动作阶段回执，仅区分已接收、已授权、已派发和状态待回读，重连时先读取目标页面状态，然后再由人决定是否继续。当前实现已有调用 ID、截止与撤回，但浏览器执行和回执结束是两件事。新增回执不应保存页面正文或凭据，也不能覆盖没有稳定业务幂等信息的网站。

以带操作日志的自有测试页做可逆修改，按相同任务和预算分别比较现协议及阶段回执；在派发前、派发后未收回执、面板重连三个时点记录页面结果和重复动作。若阶段回执未降低误重试、状态仍难判断或增加更多人工补查，就缩小到必须人工回读的操作；继续用手动模式作为退出路径。该方向仅从当前实现推导，本次未实现或执行。

#### 证据与依据

**依据 1 · 源码核查**：[packages/browser/bridge-browser/src/server.ts:210-241](https://github.com/omdsh-dev/dsh-browser/blob/305efcb28799c4fb8515d3ae6f5b53072741bec0/packages/browser/bridge-browser/src/server.ts#L210-L241)

当前 transport 级截止和取消只覆盖等待和传输。

<details>
<summary>查看原文（32行）</summary>

```text
    const id = randomUUID()
    const expiresAt = Date.now() + timeoutMs
    return new Promise<unknown>((resolve, reject) => {
      let timer: NodeJS.Timeout
      const settle = (error: BridgeToolError): void => {
        clearTimeout(timer)
        this.pendingTools.delete(id)
        signal.removeEventListener('abort', onAbort)
        reject(error)
      }
      const cancel = (error: BridgeToolError): void => {
        // The extension may be paused on a user approval after the caller has
        // stopped waiting. Withdraw that approval before settling locally so
        // a late click cannot execute an expired action.
        sendFrame(conn.ws, { t: 'tool.cancel', id })
        settle(error)
      }
      const onAbort = (): void => {
        cancel(new BridgeToolError('bridge-closed', 'tool call cancelled before the extension answered'))
      }
      timer = setTimeout(() => {
        cancel(new BridgeToolError('timeout', `browser action "${name}" timed out after ${timeoutMs}ms`))
      }, timeoutMs)
      signal.addEventListener('abort', onAbort, { once: true })
      this.pendingTools.set(id, { resolve, reject, timer })
      conn.ws.send(JSON.stringify({
        t: 'tool.call',
        id,
        name,
        args,
        expiresAt,
        ...(sessionId === undefined ? {} : { sessionId }),
```

</details>

**依据 2 · 源码核查**：[extensions/dsh-browser/src/background/tools.ts:263-271](https://github.com/omdsh-dev/dsh-browser/blob/305efcb28799c4fb8515d3ae6f5b53072741bec0/extensions/dsh-browser/src/background/tools.ts#L263-L271)

真实导航开始与完成回执分离。

```text
    switch (call.name) {
      case 'browser_navigate': {
        const requested = parseHttpUrl(call.args.url)
        if (requested === undefined) {
          return { ok: false, error: { code: 'action-failed', message: 'url must be a complete http or https URL.' } }
        }
        commitAction?.()
        operation = chrome.tabs.update(tabId, { url: requested.href })
        text = `Navigating to ${requested.href}. Call browser_snapshot again after the page loads.`
```

**依据 3 · 源码核查**：[extensions/dsh-browser/src/background/tools.ts:292-300](https://github.com/omdsh-dev/dsh-browser/blob/305efcb28799c4fb8515d3ae6f5b53072741bec0/extensions/dsh-browser/src/background/tools.ts#L292-L300)

执行结束后可再报告取消，证明不能以回执定页面状态。

```text
    resetTabSnapshot(tabId)
    await operation
  } catch (error: unknown) {
    const detail = error instanceof Error ? error.message : String(error)
    return unavailable(`The browser-level operation failed: ${detail}`)
  }
  if (isCancelled(call, signal)) return cancelled()
  if (targetStillAllowed?.() === false) return targetChanged()
  return { ok: true, result: { text, navigationPending: true } }
```

#### 缺口

- 动作阶段回执及其成本还没有原型数据。
  **影响**：能否降低重复动作仍未知。
  **进一步探讨**：在非敏感自有测试页用独立动作日志核对误重试与人工时间。

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)
