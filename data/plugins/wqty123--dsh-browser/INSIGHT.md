# dsh-builtin-browser

[返回分类](../../views/categories/RESEARCH-KNOWLEDGE.md) · [返回首页](../../../README.md)

源码版本：[4399a6d](https://github.com/wqty123/dsh-browser/tree/4399a6df2396657d1e68154d9291efd81411f64b)

<!-- BEGIN META -->
[![GitHub ★ 224](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=224&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/wqty123/dsh-browser) [![npm 30d 32,295](https://img.shields.io/static/v1?label=npm+30d&message=32%2C295&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-builtin-browser) [![最新发布 2026-12-04](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-04&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-builtin-browser)
<!-- END META -->

> **功能**：在 DSH 中提供侧栏浏览、页面引用、后台浏览任务及可选人工接手与远程观看。

> **亮点**：引用消费绑定会话，连续浏览任务在宿主有独立进度和交付检查，减少人工搬运与去重。[Q01](#research-q01) [Q03](#research-q03)

> **主要限制**：载体支持需逐项确认。观看可能显示敏感画面，持久日志与完成后的真实交付文件应分别核对。[Q02](#research-q02) [Q03](#research-q03)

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
  - [Q01 · 现在怎样把页面选区绑定到 DSH 会话并接手？](#detail-section-11)
  - [Q02 · 开启浏览或观看前应核对什么权限？](#detail-section-12)
  - [Q03 · 后台工作何时才算完成？](#detail-section-13)
  - [Q04 · 怎样以较低代价试用并退出？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：需要在 DSH 中反复浏览公开资料并保留引用出处的用户。

使用独立浏览器保存页面信息，再解释来源并贴入当前 DSH 任务。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 浏览与引用 | 保存可跟踪的网页选区 | 确认载体与会话归属 |
| 后台状态 | 查看任务进度及交付 | 进程恢复未验证 |
| 可选观看 | 显示已授权浏览画面 | 逐帧开关，画面可能含敏感内容 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| 兼容 DSH 与可用浏览器表面 | 核心能力必需 | 加载工具和客户端 | 未知时先验证载体 |
| 配对与适合的 Host | 观看必需 | 授权逐帧 | 拒绝或不可用 |
| 包管理器及网络 | 部分独立载体需要 | 供应运行时 | 回退既有载体或外部浏览器 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 确认 | 用户选择现有兼容载体和公开测试页 | 能加载并可人工接手 |
| 保存 | 用户核对引用所归会话和实际内容 | 来源与选区一致 |
| 退出 | 用户关观看并终止无用任务 | 在宿主核对任务和画面状态 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次 | 运行时资源未知 | 检查版本和载体 | 可能下载独立运行时 |
| 持续 | 浏览实例资源未知 | 核对会话和交付 | 未知持续内存行为 |
| 失败恢复 | 代价未知 | 回到独立浏览器重新整理来源 | 日志不保证任务自动恢复 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 引用 | 保存会话所有者 | 真实多端接手 |
| 后台交付 | 可读修订、文件及缺失错误 | 进程恢复与时间收益 |

> **思考**：载体支持需逐项确认。观看可能显示敏感画面，持久日志与完成后的真实交付文件应分别核对。[Q02](#research-q02) [Q03](#research-q03)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：引用消费绑定会话，连续浏览任务在宿主有独立进度和交付检查，减少人工搬运与去重。[Q01](#research-q01) [Q03](#research-q03)

兼容性判断保留事实与未知。任务交付验证与会话归属是独立的可检查边界。

<a id="detail-section-5"></a>

### 1.4 主要限制

载体支持需逐项确认。观看可能显示敏感画面，持久日志与完成后的真实交付文件应分别核对。[Q02](#research-q02) [Q03](#research-q03)

<a id="detail-section-6"></a>

### 1.5 使用建议

先用不登录的公开任务验收引用归属和退出，再决定是否引入其他浏览载体。出现会话关联错误就恢复手工引用。[Q04](#research-q04)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

核对固定包挂载、引用归属、观看与任务脚本接线，未执行真实宿主和浏览器。

- 已检查：作者 README、包清单、源码路径 package.json、cordis.patch.yml、src/browser-reference/delivery.ts、src/browser-electron/preview-route.ts、src/browser-electron/entry.ts、src/host/credential-vault.ts、src/browser-electron/credential-vault-route.ts、src/compat/decision-compiler.ts、scripts/electron-package-bootstrap.mjs、dsh-host-patch/spec-load.mjs、src/tool-browser/tools-tasks.ts、src/tool-browser/code-tool.ts、CHANGELOG.md 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定版本抽读主要引用、观看、运行时与任务路径，未做真实浏览器验证。
- 下一步：对两个隔离会话看链接归属、任务文件和终态，关闭后观察移除效果。

**分析版本**

- **仓库**：[wqty123/dsh-browser](https://github.com/wqty123/dsh-browser)
- **版本号**：1.2.2（[固定提交 4399a6d](https://github.com/wqty123/dsh-browser/tree/4399a6df2396657d1e68154d9291efd81411f64b)）
- **版本日期**：2026-12-08（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

并列展示会话归属、载体和任务产物状态，可能减少误引用和错窗口接手。[Q04](#research-q04)

对两个隔离会话看链接归属、任务文件和终态，关闭后观察移除效果。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .mjs | source | 68 | 9198 | 7886 | 1024 | — |
| .md | source | 39 | 5996 | — | — | 109561 |
| .js | source | 1 | 1397 | 991 | 378 | — |
| .cjs | source | 3 | 375 | 327 | 35 | — |
| .ts | test | 36 | 5569 | 4906 | 342 | — |
| .ts | source | 298 | 65749 | 50519 | 12119 | — |
| .tsx | test | 9 | 2342 | 2183 | 53 | — |
| .tsx | source | 11 | 1846 | 1599 | 148 | — |
| .mjs | test | 318 | 51787 | 45450 | 4249 | — |
| .mjs | example | 15 | 1565 | 1376 | 133 | — |
| .md | example | 3 | 43 | — | — | 391 |
| .cjs | example | 5 | 533 | 524 | 10 | — |
| .ts | example | 3 | 121 | 116 | 1 | — |
| .js | example | 1 | 121 | 116 | 0 | — |
| .tsx | example | 1 | 26 | 25 | 1 | — |
| .cjs | test | 1 | 41 | 39 | 2 | — |
| .mts | source | 1 | 20 | 19 | 0 | — |

</details>

**活跃度**

[![Issue 未关闭 4](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=4&color=737b86&logo=github)](https://github.com/wqty123/dsh-browser/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 43](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=43&color=737b86&logo=github)](https://github.com/wqty123/dsh-browser/issues?q=is%3Aissue+created%3A2026-11-11T01%3A54%3A28.794Z..2026-12-11T01%3A54%3A28.794Z) [![近30天关闭 43](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=43&color=737b86&logo=github)](https://github.com/wqty123/dsh-browser/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-11T01%3A54%3A28.794Z..2026-12-11T01%3A54%3A28.794Z)



统计日期：2026-12-11。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：用户能否在 DSH 中把公开网页资料转为绑定会话的证据，按载体能力处理后台任务和人工接手，并保留权限边界？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 现在怎样把页面选区绑定到 DSH 会话并接手？

**研究主题**：场景与需求、功能与机制

#### 完整回答

适合反复在公开资料中保存可追溯选区、需要在模型与人工之间来回接手的 DSH 用户。与浏览器手工复制相比，插件将浏览任务和引用入口挂载到同一会话界面。引用发送队列保存拥有会话，消费同一个交付时对会话归属再核查。用户应区分当前浏览器表面与存放引用的实际会话，另外核对粘贴后的 URL 和保存内容。包的补丁单独挂载客户端与浏览器工具；相容判断按载体已知能力选择，未知态单独保留。载体可解析和引用队列可消费仍不足以证明特定 Host 的 UI 能接手。

#### 证据与依据

**依据 1 · 源码核查**：[package.json:39-49](https://github.com/wqty123/dsh-browser/blob/4399a6df2396657d1e68154d9291efd81411f64b/package.json#L39-L49)

包出口分别提供宿主与客户端。

<details>
<summary>查看原文（11行）</summary>

```text
  "type": "module",
  "packageManager": "pnpm@11.7.0",
  "exports": {
    ".": "./src/index.ts",
    "./browser": "./src/browser/runtime.ts",
    "./browser-electron": "./src/browser-electron/entry.ts",
    "./tool-browser": "./src/tool-browser/index.ts",
    "./startpage": "./src/startpage.ts",
    "./client": "./src/client/index.ts",
    "./cordis.patch.yml": "./cordis.patch.yml",
    "./package.json": "./package.json"
```

</details>

**依据 2 · 源码核查**：[cordis.patch.yml:20-32](https://github.com/wqty123/dsh-browser/blob/4399a6df2396657d1e68154d9291efd81411f64b/cordis.patch.yml#L20-L32)

按功能分发宿主挂载模块。

<details>
<summary>查看原文（13行）</summary>

```text
# 2) 本包的行。
- insert:
    - id: dsh-builtin-browser
      name: dsh-builtin-browser

    - id: browser
      name: dsh-builtin-browser/browser

    - id: browser-electron
      name: dsh-builtin-browser/browser-electron

    - id: tool-browser
      name: dsh-builtin-browser/tool-browser
```

</details>

**依据 3 · 源码核查**：[src/browser-reference/delivery.ts:290-325](https://github.com/wqty123/dsh-browser/blob/4399a6df2396657d1e68154d9291efd81411f64b/src/browser-reference/delivery.ts#L290-L325)

记录与消费引用均绑定所属会话。

<details>
<summary>查看原文（36行）</summary>

```text
      if (disposed) throw new Error('delivery queue is disposed')
      const sessionId = referenceOwnerKey(reference.owner.sessionId ?? '')
      if (sessionId === undefined || sessionId === '') throw new Error('reference has no DSH session owner')
      const intentId = reference.referenceId
      const existing = fold().get(intentId)
      // A removed intent stays removed; the same capture retried later is the
      // same delivery, so neither case creates a second entry (§12.1/§12.3).
      if (existing !== undefined) return existing
      const stamp = now().toISOString()
      const record: DeliveryRecord = {
        intentId,
        sessionId,
        browserSessionId: reference.owner.browserSessionId ?? '',
        referenceId: reference.referenceId,
        state: 'prepared',
        assetKeys: [],
        failures: [...(prepareOptions.failures ?? [])],
        snapshot: reference,
        createdAt: stamp,
        updatedAt: stamp,
        sequence: ++sequence,
      }
      return append(record)
    },
    markDraftApplied(intentId, ack) {
      return transition(intentId, 'draft-applied', ack)
    },
    acknowledge(intentId, ack) {
      return transition(intentId, 'acknowledged', ack, true)
    },
    consume(intentId, sessionId) {
      const current = fold().get(intentId)
      if (current === undefined || referenceOwnerKey(current.sessionId) !== referenceOwnerKey(sessionId)) return undefined
      if (current.state === 'consumed') return current
      return transition(intentId, 'consumed')
    },
```

</details>

**依据 4 · 源码核查**：[src/compat/decision-compiler.ts:71-99](https://github.com/wqty123/dsh-browser/blob/4399a6df2396657d1e68154d9291efd81411f64b/src/compat/decision-compiler.ts#L71-L99)

能力匹配产出明确状态，未知不视为支持。

<details>
<summary>查看原文（29行）</summary>

```text
function decisionForCapabilities(feature: BrowserFeature, inventory: CapabilityInventory, policy: PolicySnapshot): CompatibilityDecision {
  const capabilities = feature.capabilities.filter(capability => !INTRINSIC_CAPABILITIES.has(capability))
  let status: SupportStatus
  let limitations: readonly string[] = []
  let rows: readonly EvidenceRef[] = []
  if (capabilities.length === 0) {
    status = 'available'
    rows = inventory.host.evidence
  } else if (capabilities.length === 1 && capabilities[0] === 'host-patch') {
    status = inventory.host.patch.allowed ? 'available' : 'unavailable'
    limitations = inventory.host.patch.allowed ? [] : ['host-patch-refused']
    rows = inventory.host.evidence
  } else {
    const evaluations = CARRIERS.map(carrier => evaluateCarrier(inventory, carrier, capabilities))
    const best = evaluations.reduce((best, row) => row.rank > best.rank ? row : best, evaluations[0]!)
    status = STATUS_BY_RANK[best.rank] ?? 'unknown'
    limitations = best.limitations
    rows = best.evidence
  }

  let reasonCode = status === 'available' ? 'carrier-capability-available' : status === 'degraded' ? 'carrier-capability-degraded' : status === 'unknown' ? 'carrier-capability-unknown' : 'carrier-capability-unavailable'
  let messageKey = status === 'available' ? 'compat.status.available' : status === 'degraded' ? 'compat.status.degraded' : status === 'unknown' ? 'compat.status.unknown' : 'compat.error.carrierCapability'
  const systemBrowserAction = (): 'choose-chrome' | 'choose-edge' => {
    const chrome = inventory.carriers.chrome.cdp?.status ?? 'unavailable'
    const edge = inventory.carriers.edge.cdp?.status ?? 'unavailable'
    return RANK[edge] > RANK[chrome] ? 'choose-edge' : 'choose-chrome'
  }
  let userAction: string | undefined
  if (status === 'unavailable' || status === 'unknown') userAction = 'report-compatibility'
```

</details>

#### 缺口

- 缺两个真实会话的引用/接手轨迹
  **影响**：不能保证切换载体后仍保留原现场
  **进一步探讨**：选两份公开页面分别捕获，对照所属会话、来源及浏览器归属

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 开启浏览或观看前应核对什么权限？

**研究主题**：缺陷与关键质疑、依赖、兼容与流程

#### 完整回答

可选远程观看与本地浏览各有依赖。Host 需要 Web 服务与配对上下文才能安装画面接口，逐帧处理仍检查同源和观看开关，未开启或没有可观看会话时返回拒绝或空状态。可见性降低不能把画面视同无敏感内容；本轮试用以公开页面为限。凭据路由是独立权限面，源码显示同源、本机和用户界面动作的检查；保管库可根据平台取得 OS 密钥能力，也存在使用所有者专用文件的保护方式，具体强度应看实际诊断。作者说明一般页面脚本默认关闭；该说明不能代替逐载体验证，因此本文的试用不依赖账户、远程观看或脚本。

#### 证据与依据

**依据 1 · 源码核查**：[src/browser-electron/entry.ts:610-640](https://github.com/wqty123/dsh-browser/blob/4399a6df2396657d1e68154d9291efd81411f64b/src/browser-electron/entry.ts#L610-L640)

配对包装、Web 依赖和两种观看路由。

<details>
<summary>查看原文（31行）</summary>

```text
  function installPreviewRoute(ctx: Context, settings: SettingsStore): void {
    const injectPreview = (ctx as unknown as {
      inject?: (deps: readonly string[], callback: (host: WebServerHost) => void) => void
    }).inject
    if (typeof injectPreview !== 'function') return
    try {
      injectPreview(['webServer', 'browser'], (host) => {
        if (process.versions.electron === undefined) {
          host.effect(() => registerWebPanelManualNavigation())
        }
        const browser = (ctx as unknown as { browser?: PreviewBrowser }).browser
        if (browser === undefined) return
        host.effect(() => host.webServer.register({
          kind: 'exact',
          path: PREVIEW_ROUTE,
          auth: 'required',
          handler: paired(ctx, (request, response) => handlePreviewFrame(request, response, settings, browser)),
        }, 'dsh-builtin-browser: live view frame'))
        // The Web sidebar's iframe has no handle into a cross-origin guest, so the guest is served
  // through this prefix instead: same origin, readable, injectable. See guest-route.ts.
  installSurfaceCoordinationRoutes(host, ctx, { settings, adoptedCarrier: () => adoptedCarrier })
  // The guest proxy is registered by the root line (see src/web-guest.ts): on web the Electron line can be disabled.
  // The list the panel needs before it can build a frame URL at all: session ids only.
        host.effect(() => host.webServer.register({
          kind: 'exact',
          path: PREVIEW_SESSIONS_ROUTE,
          auth: 'required',
          handler: paired(ctx, (request, response) => handlePreviewSessions(request, response, settings, browser)),
        }, 'dsh-builtin-browser: live view sessions'))      })
    } catch {
      // No web server on this surface: watching is simply unavailable, and nothing else changes.
```

</details>

**依据 2 · 源码核查**：[src/browser-electron/preview-route.ts:109-144](https://github.com/wqty123/dsh-browser/blob/4399a6df2396657d1e68154d9291efd81411f64b/src/browser-electron/preview-route.ts#L109-L144)

逐帧同源、开关和会话状态判断。

<details>
<summary>查看原文（36行）</summary>

```text
export async function handlePreviewFrame(
  request: IncomingMessage,
  response: ServerResponse,
  settings: PreviewSettings,
  browser: PreviewBrowser,
): Promise<void> {
  if (request.method !== 'GET') {
    replyJson(response, 405, { error: 'method-not-allowed' })
    return
  }
  // The host's own pages only. A live browser frame can contain a CAPTCHA or logged-in content, so
  // the endpoint is not something a cross-origin page may pull even with the switch on.
  if (!sameOrigin(request)) {
    replyJson(response, 403, { error: 'not-same-origin' })
    return
  }
  // The host's consent, checked per request rather than cached: switching sharing off must take
  // effect on the next frame, not on the next restart.
  if (settings.get().remoteView.enabled !== true) {
    replyJson(response, 403, { error: 'remote-view-disabled' })
    return
  }
  const url = new URL(request.url ?? '/', URL_PARSE_BASE)
  const session = url.searchParams.get('session') ?? ''
  if (session === '') {
    replyJson(response, 400, { error: 'session-required' })
    return
  }
  // A session the plugin did not hand out is not a session. This is the only identifier a caller
  // may supply; no carrier handle, view id, port or CDP target is accepted anywhere.
  if (!browser.exists(session)) {
    replyJson(response, 404, { error: 'no-such-session' })
    return
  }
  try {
    const frame = await browser.capturePassive(session)
```

</details>

**依据 3 · 源码核查**：[src/browser-electron/credential-vault-route.ts:73-99](https://github.com/wqty123/dsh-browser/blob/4399a6df2396657d1e68154d9291efd81411f64b/src/browser-electron/credential-vault-route.ts#L73-L99)

凭据请求检查宿主来源与本机。

<details>
<summary>查看原文（27行）</summary>

```text
export async function handleCredentialsRequest(
  request: IncomingMessage,
  response: ServerResponse,
  openVault: () => Promise<CredentialVault> = () => openCredentialVault(),
): Promise<void> {
  const method = request.method ?? 'GET'
  if (!sameOrigin(request, method !== 'GET') || !isDirectLoopback(request)) {
    reply(response, 403, { ok: false, error: 'cross-origin request refused' })
    return
  }
  try {
    const vault = await openVault()
    if (method === 'GET') {
      const url = new URL(request.url ?? '/', URL_PARSE_BASE)
      const origin = url.searchParams.get('origin') ?? undefined
      reply(response, 200, { ok: true, credentials: vault.list(origin), protection: vault.protection() })
      return
    }
    if (method !== 'POST') {
      response.writeHead(405, { allow: 'GET, POST' })
      response.end()
      return
    }

    const body = await readJsonBody<CredentialActionBody>(request, 16 * 1024)
    if (['add', 'update', 'remove'].includes(String(body.action)) && !chromeReferer(request)) {
      reply(response, 403, { ok: false, error: 'credential changes require the browser chrome' })
```

</details>

**依据 4 · 源码核查**：[src/host/credential-vault.ts:484-505](https://github.com/wqty123/dsh-browser/blob/4399a6df2396657d1e68154d9291efd81411f64b/src/host/credential-vault.ts#L484-L505)

保护级别和文件密钥告警。

<details>
<summary>查看原文（22行）</summary>

```text
      'macos-keychain': ['macOS Keychain', 'os-login'],
      'linux-secret-service': ['Linux Secret Service', 'os-login'],
      'electron-safe-storage': ['Electron safeStorage', 'os-login'],
      'file-key': ['Owner-only key file', 'file-only'],
    } as const
    // A vault written by a newer version (or hand-edited) can name a kind this build does not
    // know; rendering diagnostics must not crash on it.
    const [displayName, securityLevel] = (descriptions as Record<string, readonly [string, 'os-user' | 'os-login' | 'file-only']>)[protector.kind]
      ?? ([String(protector.kind), 'file-only'] as const)
    return {
      backend: protector.kind,
      displayName,
      securityLevel,
      available: true,
      migrationRecommended: protector.kind === 'file-key',
      ...(protector.kind === 'file-key' && this.#protectionFallbackReason !== undefined ? { reason: this.#protectionFallbackReason } : {}),
      file: this.#file,
      ...(protector.kind === 'file-key' ? {
        keyFile: this.#keyFile,
        warning: 'Passwords are encrypted, but the master key is an owner-only file rather than an OS keychain item.',
      } : {}),
    }
```

</details>

**依据 5 · 作者声明**：[CHANGELOG.md:13-19](https://github.com/wqty123/dsh-browser/blob/4399a6df2396657d1e68154d9291efd81411f64b/CHANGELOG.md#L13-L19)

作者记录默认权限和任务方面的本版变化。

```text
### Major changes since 1.2.1

- **Security and credential boundaries:** page-script execution is off by default and explicitly opt-in; credential vault writes are serialized across processes; fill validation, origin matching, OS keychain evidence, and local route boundaries were hardened; tool registration refreshes when settings change.
- **Evidence-bearing tools:** compact snapshot diffs, audit receipts, structured scrape validation, network waterfall/timing, download byte/hash evidence, trusted input generations, permission presets, download type policy, keyboard accessibility, and password CSV import are now part of the tool surface.
- **Carrier architecture closeout:** scraping, content projection, forms, input, traversal, credentials, history, document epochs, challenges, and readiness now sit behind fixed page operations / projections / the session journal instead of each carrier owning its own copy of the facts.
- **Real interaction and lifecycle reliability:** ambiguous semantic targets are refused rather than guessed; clicks wait for scrolling to settle; system-browser downloads, current PerimeterX challenge copy, unattended-vs-interactive presentation, and bounded managed-browser teardown were fixed.
- **Background tasks and batching:** the browser task worker supports incremental progress, revision-aware waiting, stop/steer, durable journals, and output evidence. `dsh_browser_code` is browser-owned in both standard and PTC modes; under PTC, host `run_code` is only transport. Cross-navigation scripts now fail with an explicit split-and-resume error.
```

#### 缺口

- 特定宿主的配对通过、关闭回执与实际密钥后端未实测
  **影响**：不能给已登录页面的安全保证
  **进一步探讨**：使用空测试 profile 复核观看开启、关闭和可见上下文，不引入真实凭据

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 后台工作何时才算完成？

**研究主题**：贡献与相对优势、工程质量与复用

#### 完整回答

插件在浏览器工具层把持续任务与交付合起来。任务入口创建编号、属主、工作单元及日志；进度含修订号，等待只在状态未变化时继续。找到任务需要匹配所属 agent，终态记录会检查交付清单，缺目标产物可以把执行成功降为失败。任务日志和部分输出提供排障线索，持久日志与可跨进程恢复执行是不同能力，工作状态和取消控制器在进程内维护。浏览器脚本层也把写入语义限制在任务工作目录，本文只评估包内正常浏览研究的交付机制。没有宿主中断后自动恢复的证据。

#### 证据与依据

**依据 1 · 源码核查**：[src/tool-browser/tools-tasks.ts:108-135](https://github.com/wqty123/dsh-browser/blob/4399a6df2396657d1e68154d9291efd81411f64b/src/tool-browser/tools-tasks.ts#L108-L135)

核对任务所有者与缺失交付的失败路径。

<details>
<summary>查看原文（28行）</summary>

```text
  const find = (id: string, exec: never): WorkerTask => {
    const task = tasks.get(id)
    if (task === undefined || task.owner !== taskKey(exec as { agent?: { id?: string } })) throw new Error(`unknown browser task "${id}"`)
    return task
  }
  const artifactRows = (task: WorkerTask): Array<Record<string, unknown>> => [...task.artifacts.entries()].map(([relativePath, row]) => ({ relativePath, ...row }))
  const missingDeliverables = (task: WorkerTask): string[] => task.deliverables.filter(path => !task.artifacts.has(path))
  const writeDeliverableManifest = async (task: WorkerTask, terminalStatus: string): Promise<void> => {
    if (task.deliverables.length === 0) return
    const missing = missingDeliverables(task)
    const manifest = { taskId: task.id, status: terminalStatus, complete: missing.length === 0, deliverables: [...task.deliverables], artifacts: artifactRows(task), missingDeliverables: missing, journalPath: task.journal.path }
    const path = join(task.journal.directory, 'deliverables-manifest.json')
    await writeFile(path, JSON.stringify(manifest, null, 2))
    task.deliverableManifestPath = path
    journalEvent(task, 'deliverable-manifest', { path, missingDeliverables: missing, complete: missing.length === 0 })
  }
  const finalizeDeliverables = async (task: WorkerTask, outcome: 'completed' | 'failed' | 'stopped'): Promise<'completed' | 'failed' | 'stopped'> => {
    if (task.deliverables.length === 0) return outcome
    try { await writeDeliverableManifest(task, outcome) } catch (error) {
      task.error = `deliverable manifest failed: ${error instanceof Error ? error.message : String(error)}`
      return 'failed'
    }
    const missing = missingDeliverables(task)
    if (outcome === 'completed' && missing.length > 0) {
      task.error = `missing required deliverable(s): ${missing.join(', ')}; partial evidence is in ${task.deliverableManifestPath ?? task.journal.directory}`
      appendOutput(task, `Error: ${task.error}`)
      return 'failed'
    }
```

</details>

**依据 2 · 源码核查**：[src/tool-browser/tools-tasks.ts:186-204](https://github.com/wqty123/dsh-browser/blob/4399a6df2396657d1e68154d9291efd81411f64b/src/tool-browser/tools-tasks.ts#L186-L204)

已终止及 revision 更新退出等待。

<details>
<summary>查看原文（19行）</summary>

```text
        const finalOutput = String(value.output ?? '')
        if (!streamed) appendOutput(task, finalOutput)
        else if (value.ok === false) {
          const errorLine = finalOutput.split('\n').find(line => line.startsWith('Error:'))
          if (errorLine !== undefined && !task.output.endsWith(errorLine)) appendOutput(task, errorLine)
        }
        if (!task.stopped && value.ok === false) task.error = finalOutput.split('\n').find(line => line.startsWith('Error:')) ?? 'worker cell failed'
        finishCell(task, await finalizeDeliverables(task, value.ok === false ? 'failed' : 'completed'))
      } catch (error) {
        task.error = error instanceof Error ? error.message : String(error)
        if (!task.stopped) appendOutput(task, `Error: ${task.error}`)
        finishCell(task, await finalizeDeliverables(task, 'failed'))
      }
    })
  }
  const waitForChange = async (task: WorkerTask, sinceRevision: number, waitMs: number): Promise<void> => {
    if (waitMs <= 0 || task.revision !== sinceRevision || TERMINAL.has(task.status) || task.status === 'question') return
    await new Promise<void>(resolve => {
      let done = false
```

</details>

**依据 3 · 源码核查**：[src/tool-browser/tools-tasks.ts:225-251](https://github.com/wqty123/dsh-browser/blob/4399a6df2396657d1e68154d9291efd81411f64b/src/tool-browser/tools-tasks.ts#L225-L251)

新任务、日志、回执与状态等待。

<details>
<summary>查看原文（27行）</summary>

```text
    async execute(args, exec) {
      const id = `bt${randomUUID().replace(/-/g, '').slice(0, 12)}`
      const owner = String((exec as { agent?: { id?: string } }).agent?.id ?? 'default')
      const journal = await openBrowserTaskJournal(scope.ctx, id, exec)
      const task: WorkerTask = { id, owner, workerKey: `${owner}:worker:${id}`, controller: new AbortController(), status: 'running', output: '', outputChars: 0, outputWasTruncated: false, activity: [], revision: 0, steers: 0, chain: Promise.resolve(), stopped: false, pendingCells: 0, ownerExec: exec as unknown as Record<string, unknown>, waiters: new Set(), journal, deliverables: deliverableList(args.deliverables), artifacts: new Map() }
      tasks.set(id, task); byWorkerKey.set(task.workerKey, task)
      journalEvent(task, 'start', { code: String(args.code ?? ''), timeoutMs: typeof args.timeoutMs === 'number' ? args.timeoutMs : 0 })
      touch(task)
      enqueue(task, String(args.code ?? ''), typeof args.timeoutMs === 'number' ? args.timeoutMs : undefined)
      return { taskId: id, status: 'running', revision: task.revision, journalPath: journal.path, journalDirectory: journal.directory }
    },
  }))
  tools.push(defineTool({
    name: 'dsh_browser_task_status', description: 'Read a background browser task status, revision, streamed output tail, durable journal path, browser-call activity, question and error. Pass waitMs to wait briefly for a new revision instead of blind polling.',
    parameters: {
      taskId: { type: 'string', required: true, description: 'Task id from dsh_browser_task_start.' },
      waitMs: { type: 'number', description: `Optional wait for a status/output/activity change in ms (max ${MAX_STATUS_WAIT_MS}).` },
      sinceRevision: { type: 'number', description: 'Return immediately if the task revision has already advanced beyond this value.' },
    },
    output: { schema: { type: 'object', additionalProperties: true }, render: renderRow as never }, timeoutMs: Math.max(timeoutMs, MAX_STATUS_WAIT_MS + 5_000), isConcurrencySafe: () => true,
    async execute(args, exec) {
      const task = find(String(args.taskId ?? ''), exec as never)
      const waitMs = Math.min(Math.max(Number(args.waitMs ?? 0) || 0, 0), MAX_STATUS_WAIT_MS)
      const since = typeof args.sinceRevision === 'number' ? args.sinceRevision : task.revision
      if (task.revision !== since || TERMINAL.has(task.status) || task.status === 'question') {
        await flushJournal(task)
        return publicRow(task)
```

</details>

**依据 4 · 源码核查**：[src/tool-browser/tools-tasks.ts:285-293](https://github.com/wqty123/dsh-browser/blob/4399a6df2396657d1e68154d9291efd81411f64b/src/tool-browser/tools-tasks.ts#L285-L293)

协同回答和卸载时中止所持有任务。

```text
  }))
  tools.push(defineTool({
    name: 'dsh_browser_task_answer', description: 'Answer a background browser worker question exposed by task_status.',
    parameters: { taskId: { type: 'string', required: true, description: 'Task id.' }, answer: { type: 'string', required: true, description: 'Answer text.' } },
    output: { schema: { type: 'object', additionalProperties: false, properties: { taskId: { type: 'string', required: true }, status: { type: 'string', required: true }, revision: { type: 'number', required: true } } }, render: (_args, value) => [{ type: 'text', text: `answered browser task ${value.taskId}` }] },
    timeoutMs, isConcurrencySafe: () => false,
    async execute(args, exec) { const task = find(String(args.taskId ?? ''), exec as never); if (task.answerQuestion === undefined) throw new Error('browser task is not waiting for an answer'); task.answer = String(args.answer ?? ''); const resolve = task.answerQuestion; task.answerQuestion = undefined; task.question = undefined; journalEvent(task, 'answer', { answerChars: task.answer.length }); touch(task); setStatus(task, 'running'); resolve(task.answer); return { taskId: task.id, status: 'running', revision: task.revision } },
  }))
  scope.ctx.effect(() => () => { for (const task of tasks.values()) { task.stopped = true; task.controller.abort(new Error('browser plugin disposed')); touch(task) } })
```

**依据 5 · 源码核查**：[src/tool-browser/code-tool.ts:69-105](https://github.com/wqty123/dsh-browser/blob/4399a6df2396657d1e68154d9291efd81411f64b/src/tool-browser/code-tool.ts#L69-L105)

产物写入受到工作目录约束。

<details>
<summary>查看原文（37行）</summary>

```text
async function writeArtifact(toolArgs: Record<string, unknown>, exec: ToolRunContext, signal: AbortSignal): Promise<{ path: string; relativePath: string; bytes: number; sha256: string; appended: boolean }> {
  const pathText = typeof toolArgs.path === 'string' ? toolArgs.path.trim() : ''
  if (pathText === '') throw new Error('write_artifact(path, contents) requires a non-empty relative path')
  if (isAbsolute(pathText) || normalize(pathText) === '..' || normalize(pathText).startsWith(`..${sep}`) || pathText.includes('\0')) {
    throw new Error(`write_artifact: path must stay inside the task workspace, got ${JSON.stringify(pathText)}`)
  }
  const text = artifactText(toolArgs.contents)
  if (text.length > MAX_ARTIFACT_CHARS) throw new Error(`write_artifact: content is over the ${MAX_ARTIFACT_CHARS}-character limit; write a smaller summary or split it into bounded parts`)
  const agent = (exec as { agent?: { ctx?: { get?(key: string): unknown }; session?: { header?: { cwd?: string } } } }).agent
  const directory = agent?.ctx?.get?.('workingDirectory') as { ensure(agent: unknown, signal?: AbortSignal): Promise<string> } | undefined
  const workspace = directory && agent ? await directory.ensure(agent, signal) : agent?.session?.header?.cwd ?? process.cwd()
  if (!isAbsolute(workspace)) throw new Error('write_artifact: the task workspace must be absolute')
  const workspaceReal = await realpath(workspace)
  const relativePath = normalize(pathText)
  const target = join(workspaceReal, relativePath)
  if (target !== workspaceReal && !target.startsWith(workspaceReal + sep)) throw new Error('write_artifact: path must stay inside the task workspace')
  // Resolve the deepest existing ancestor before creating anything: mkdir is itself a write,
  // so a symlinked missing segment must not let directories materialize outside the workspace.
  let ancestor = dirname(target)
  for (;;) {
    try { await lstat(ancestor); break } catch {
      const up = dirname(ancestor)
      if (up === ancestor) throw new Error('write_artifact: path escapes the task workspace through a link')
      ancestor = up
    }
  }
  const ancestorReal = await realpath(ancestor)
  if (ancestorReal !== workspaceReal && !ancestorReal.startsWith(workspaceReal + sep)) throw new Error('write_artifact: path escapes the task workspace through a link')
  await mkdir(dirname(target), { recursive: true })
  const parentReal = await realpath(dirname(target))
  if (parentReal !== workspaceReal && !parentReal.startsWith(workspaceReal + sep)) throw new Error('write_artifact: path escapes the task workspace through a link')
  const targetStat = await lstat(target).catch(() => undefined)
  if (targetStat !== undefined) {
    let targetReal = ''
    try { targetReal = await realpath(target) } catch { targetReal = '' }
    if (targetReal === '' || (targetReal !== workspaceReal && !targetReal.startsWith(workspaceReal + sep))) throw new Error('write_artifact: target escapes the task workspace through a link')
  }
```

</details>

#### 缺口

- 缺宿主断开后的继续运行轨迹
  **影响**：不能将日志持久化视为任务持久执行
  **进一步探讨**：在公开页面小任务于正常结束和主动停止后检查终态、文件及日志对应关系

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 怎样以较低代价试用并退出？

**研究主题**：效果与总成本、采用判断、新假设与验证

#### 完整回答

先选已有 DSH 兼容宿主与公开页面，手工浏览作为对照，核对引用消费和本机接手。需要独立 Electron 时，首次接入涉及工具和依赖下载；供应脚本优先查 npm，之后可用随 DSH 带的 pnpm 或系统 pnpm。包装依赖闭包可检查，旧版本损坏的宿主规格会被容错跳过；有跳过记录时仍需查实际载体可用性。持续使用时建议保留无账户测试状态，失败可回独立浏览器手工保存引用，避免跨浏览器迁移产生混杂。可比较在接手和证据保存时并列显示真实载体、批次状态和会话所有者，能否减少误读或让退出更快；如果用户用现有查看方式能同样准确验证，则额外展示没有增益。

#### 证据与依据

**依据 1 · 源码核查**：[scripts/electron-package-bootstrap.mjs:62-72](https://github.com/wqty123/dsh-browser/blob/4399a6df2396657d1e68154d9291efd81411f64b/scripts/electron-package-bootstrap.mjs#L62-L72)

包装依赖管理器优先级。

<details>
<summary>查看原文（11行）</summary>

```text
 * historically verified path; bundled pnpm is the important fallback because it is part of the DSH
 * runtime whose absence of npm caused the original failure.
 */
export function resolvePackageManager(env = process.env, execPath = process.execPath, platform = process.platform) {
  const npm = platform === 'win32' ? 'npm.cmd' : 'npm'
  if (commandExists(npm, env, platform)) return { label: 'npm', command: npm, args: [], shell: platform === 'win32' }
  const bundled = bundledPnpmScript(env, execPath)
  if (bundled !== undefined) return { label: 'DSH bundled pnpm', command: execPath, args: [bundled], shell: false, pnpm: true }
  const pnpm = platform === 'win32' ? 'pnpm.cmd' : 'pnpm'
  if (commandExists(pnpm, env, platform)) return { label: 'pnpm', command: pnpm, args: [], shell: platform === 'win32', pnpm: true }
  return undefined
```

</details>

**依据 2 · 源码核查**：[scripts/electron-package-bootstrap.mjs:133-150](https://github.com/wqty123/dsh-browser/blob/4399a6df2396657d1e68154d9291efd81411f64b/scripts/electron-package-bootstrap.mjs#L133-L150)

依赖闭包判断。

<details>
<summary>查看原文（18行）</summary>

```text
export function dependencyClosureComplete(packageDir, runtimeDir, seen = new Set()) {
  let key = packageDir
  try { key = realpathSync(packageDir) } catch {}
  if (seen.has(key)) return true
  const nextSeen = new Set(seen)
  nextSeen.add(key)
  let dependencies
  try {
    dependencies = JSON.parse(readFileSync(join(packageDir, 'package.json'), 'utf8')).dependencies
  } catch {
    return false
  }
  if (dependencies === undefined) return true
  if (typeof dependencies !== 'object' || dependencies === null || Array.isArray(dependencies)) return false
  for (const name of Object.keys(dependencies)) {
    const directory = dependencyDirectory(name, packageDir, runtimeDir)
    if (directory === undefined || !dependencyClosureComplete(directory, runtimeDir, nextSeen)) return false
  }
```

</details>

**依据 3 · 源码核查**：[dsh-host-patch/spec-load.mjs:20-43](https://github.com/wqty123/dsh-browser/blob/4399a6df2396657d1e68154d9291efd81411f64b/dsh-host-patch/spec-load.mjs#L20-L43)

不可读修订作为可见缺口，和所有载体不可用分开。

<details>
<summary>查看原文（24行）</summary>

```text
export function readSpec(url, options = {}) {
  try {
    const bytes = fs.readFileSync(url)
    if (bytes.length === 0) return undefined
    const text = options.gzip === true ? gunzipSync(bytes).toString('utf8') : bytes.toString('utf8')
    const parsed = JSON.parse(text)
    return options.extra === undefined ? parsed : Object.assign(parsed, options.extra)
  } catch { return undefined }
}

/**
 * Read a list of specs, dropping the ones that could not be read.
 * @param urls - files to read, in order.
 * @param options - shared options for {@link readSpec}.
 * @returns the readable specs, in the order given.
 */
export function readSpecs(urls, options = {}) {
  const specs = []
  for (const url of urls) {
    const spec = readSpec(url, options)
    if (spec !== undefined) specs.push(spec)
  }
  return specs
}
```

</details>

**依据 4 · 源码核查**：[src/compat/decision-compiler.ts:71-99](https://github.com/wqty123/dsh-browser/blob/4399a6df2396657d1e68154d9291efd81411f64b/src/compat/decision-compiler.ts#L71-L99)

载体判断来源和未知条件。

<details>
<summary>查看原文（29行）</summary>

```text
function decisionForCapabilities(feature: BrowserFeature, inventory: CapabilityInventory, policy: PolicySnapshot): CompatibilityDecision {
  const capabilities = feature.capabilities.filter(capability => !INTRINSIC_CAPABILITIES.has(capability))
  let status: SupportStatus
  let limitations: readonly string[] = []
  let rows: readonly EvidenceRef[] = []
  if (capabilities.length === 0) {
    status = 'available'
    rows = inventory.host.evidence
  } else if (capabilities.length === 1 && capabilities[0] === 'host-patch') {
    status = inventory.host.patch.allowed ? 'available' : 'unavailable'
    limitations = inventory.host.patch.allowed ? [] : ['host-patch-refused']
    rows = inventory.host.evidence
  } else {
    const evaluations = CARRIERS.map(carrier => evaluateCarrier(inventory, carrier, capabilities))
    const best = evaluations.reduce((best, row) => row.rank > best.rank ? row : best, evaluations[0]!)
    status = STATUS_BY_RANK[best.rank] ?? 'unknown'
    limitations = best.limitations
    rows = best.evidence
  }

  let reasonCode = status === 'available' ? 'carrier-capability-available' : status === 'degraded' ? 'carrier-capability-degraded' : status === 'unknown' ? 'carrier-capability-unknown' : 'carrier-capability-unavailable'
  let messageKey = status === 'available' ? 'compat.status.available' : status === 'degraded' ? 'compat.status.degraded' : status === 'unknown' ? 'compat.status.unknown' : 'compat.error.carrierCapability'
  const systemBrowserAction = (): 'choose-chrome' | 'choose-edge' => {
    const chrome = inventory.carriers.chrome.cdp?.status ?? 'unavailable'
    const edge = inventory.carriers.edge.cdp?.status ?? 'unavailable'
    return RANK[edge] > RANK[chrome] ? 'choose-edge' : 'choose-chrome'
  }
  let userAction: string | undefined
  if (status === 'unavailable' || status === 'unknown') userAction = 'report-compatibility'
```

</details>

#### 缺口

- 实际安装耗时和资源占用未测，长期生命周期问题不能据静态改动解决
  **影响**：无法比较总体采用成本
  **进一步探讨**：针对一个宿主版本，核对任务结束和插件禁用后浏览状态、引用可回查及实例退出

[返回分类](../../views/categories/RESEARCH-KNOWLEDGE.md) · [返回首页](../../../README.md)
