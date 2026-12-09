# DSH Codex 订阅适配器

[返回分类](../../views/categories/INFRASTRUCTURE.md) · [返回首页](../../../README.md)

源码版本：[e3ff96c](https://github.com/WSL043/dsh-codex-subscription/tree/e3ff96c82f251fce80ae241a05d43bd42b3e1ef0)

<!-- BEGIN META -->
[![GitHub ★ 582](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=582&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/WSL043/dsh-codex-subscription) [![npm 30d 44,730](https://img.shields.io/static/v1?label=npm+30d&message=44%2C730&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-codex-subscription) [![最新发布 2026-12-05](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-05&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-codex-subscription)
<!-- END META -->

> **功能**：将现有 ChatGPT/Codex 订阅接入 DSH 模型路由，集成配额管理、网页读取和可选移动接手。

> **亮点**：[Q01](#research-q01) 在 DSH 宿主内维护订阅模型目录、路由与服务边界。

> **主要限制**：[Q02](#research-q02) 账户变更、配额错误和网页路由恢复涉及外部服务，当前记录不足以确认连续性。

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
  - [Q01 · 在 DSH 内调用订阅模型有哪些具体宿主步骤？](#detail-section-11)
  - [Q02 · 网页读取与配额恢复的配置怎样影响宿主？](#detail-section-12)
  - [Q03 · 配额操作和移动功能的人工授权边界在哪里？](#detail-section-13)
  - [Q04 · 应该怎样验证单一界面对开发者的价值？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：已拥有符合使用条件的订阅者在 DSH 想从同一会话调用模型，并核对模型、配额与会话边界。

在原生 Codex 和 DSH 之间切换，分别查看配额及过往会话。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

**能力**

- **Host 路由**：模型提供方和宿主账号管理
- **界面**：订阅设置、配额与可选移动接手
- **事件监听**：请求恢复、会话变化与关闭清理
- **模型工具**：经宿主支持的订阅工具

**流程与依赖**

DSH 的凭据、模型和 Web 服务，加上外部提供方可用性。移动会话需要单独启用并核对权限。

在隔离 DSH 使用自有账户验证模型与配额，观察错误回执，确认登入登出，然后单独判断是否需要移动接手。

**效果与成本**

既有订阅仍有费率和配额约束。插件需要宿主版本维护、失败排查和新增接线核对。未测具体耗时。

在同一宿主读取目录和配额，避免部分界面切换。真实稳定性、费用变化和迁移开销仍未知。

> **思考**：[Q02](#research-q02) 账户变更、配额错误和网页路由恢复涉及外部服务，当前记录不足以确认连续性。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01) 在 DSH 宿主内维护订阅模型目录、路由与服务边界。

模型目录启动和卸载、Web 配置串行、账户恢复取消及配额确认分支在当前源码可核查。

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q02](#research-q02) 账户变更、配额错误和网页路由恢复涉及外部服务，当前记录不足以确认连续性。

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q04](#research-q04) 安静环境从模型路由与配额显示观察，逐项核对自己账户和当前宿主。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定版本源码更新研究，未验证真实账户、当前发行或远程连接结果。

- 已检查：作者 README、包清单、源码路径 package.json、src/index.js、src/credential-store.js、src/plugin-web-wiring.js、src/plugin-failover-wiring.js、src/reset-credits.js 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定更新研究，覆盖主要订阅路由和权限关联，重点核对账户、网页接线与可选远程会话的变动。
- 下一步：核对两次固定提交、当前源码与最后正式档案。未运行插件、模型调用、凭据活动、配额消费或远程接手。

**分析版本**

- **仓库**：[WSL043/dsh-codex-subscription](https://github.com/WSL043/dsh-codex-subscription)
- **版本号**：3.3.0-beta.0（[固定提交 e3ff96c](https://github.com/WSL043/dsh-codex-subscription/tree/e3ff96c82f251fce80ae241a05d43bd42b3e1ef0)）
- **版本日期**：2026-12-07（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q04](#research-q04) 保留单一界面的订阅查看可能减少人工判断次数，需在授权账户对照错误确认、取消和费用。

核对两次固定提交、当前源码与最后正式档案。未运行插件、模型调用、凭据活动、配额消费或远程接手。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .mjs | source | 36 | 3788 | 3405 | 156 | — |
| .cjs | source | 1 | 65 | 63 | 2 | — |
| .md | source | 65 | 7170 | — | — | 115203 |
| .js | source | 215 | 87067 | 82385 | 5112 | — |
| .jsx | source | 51 | 7165 | 6855 | 119 | — |
| .mjs | test | 204 | 33970 | 31334 | 680 | — |
| .jsx | test | 2 | 267 | 261 | 2 | — |
| .md | example | 1 | 12 | — | — | 106 |
| .mjs | example | 1 | 96 | 88 | 3 | — |
| .cjs | test | 1 | 92 | 90 | 4 | — |
| .md | test | 1 | 22 | — | — | 313 |

</details>

**活跃度**

[![Issue 未关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/WSL043/dsh-codex-subscription/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 36](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=36&color=737b86&logo=github)](https://github.com/WSL043/dsh-codex-subscription/issues?q=is%3Aissue+created%3A2026-11-09T02%3A26%3A15.955Z..2026-12-09T02%3A26%3A15.955Z) [![近30天关闭 36](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=36&color=737b86&logo=github)](https://github.com/WSL043/dsh-codex-subscription/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-09T02%3A26%3A15.955Z..2026-12-09T02%3A26%3A15.955Z)



统计日期：2026-12-09。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：核对当前模型适配器、账户与配额状态、网页读取和可选远程接手的宿主边界。

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 在 DSH 内调用订阅模型有哪些具体宿主步骤？

**研究主题**：场景与需求、功能与机制、贡献与相对优势

#### 完整回答

宿主在凭据服务中管理登录信息。模型适配器在作用域内组装模型目录、重试和推理配置，再追加到 DSH 提供方列表。目录异步刷新，插件撤下时取消刷新并清理适配器。与分别打开官方客户端和 DSH 相比，同一界面增加模型选择和宿主生命周期接线。能访问哪些模型仍依提供方账户与客户端匹配。

#### 证据与依据

**依据 1 · 源码核查**：[src/index.js:531-545](https://github.com/WSL043/dsh-codex-subscription/blob/e3ff96c82f251fce80ae241a05d43bd42b3e1ef0/src/index.js#L531-L545)

模型目录、刷新与卸载

<details>
<summary>查看原文（15行）</summary>

```text
  ctx.effect(() => {
    const lifetime = new AbortController()
    const defaults = withDefaultReasoningEffort(ultra.wrapAdapter(observeAdapter(reasoning.wrapAdapter(compaction.wrapAdapter(provider.wrapRetryAdapter(adapter))), provider)), {
      preference: () => settings.get()[DEFAULT_REASONING_EFFORT_FIELD],
      modelDefault: id => modelCatalog.metadata(id)?.defaultReasoningEffort,
    })
    const readyAdapter = withModelCatalogReady(hiddenDirectory.wrap(defaults), modelCatalog, { signal: lifetime.signal })
    const disposeAdapter = ctx.llm.registerAdapter([PROVIDER], readyAdapter)
    // Defer credential work until the synchronous apply() has installed resolveAuth.
    void Promise.resolve().then(() => modelCatalog.refresh({ signal: lifetime.signal }))
      .catch(error => { if (!lifetime.signal.aborted) ctx.logger?.debug?.('could not refresh Codex model catalog (%s)', error?.code ?? error?.name ?? 'unknown error') })
    return () => {
      lifetime.abort()
      disposeAdapter?.()
      modelCatalog.clear()
```

</details>

**依据 2 · 源码核查**：[src/credential-store.js:40-57](https://github.com/WSL043/dsh-codex-subscription/blob/e3ff96c82f251fce80ae241a05d43bd42b3e1ef0/src/credential-store.js#L40-L57)

使用宿主凭据服务

<details>
<summary>查看原文（18行）</summary>

```text
export class DshOAuthCredentialStore {
  #chains = new Map()

  constructor(credentials, ref, legacyRefs = [], options = {}) {
    if (credentials === undefined || credentials === null) {
      throw new Error('Codex OAuth requires the DSH credentials service')
    }
    const expirySkewMs = options.expirySkewMs ?? 0
    if (!Number.isFinite(expirySkewMs) || expirySkewMs < 0) {
      throw new Error('Codex OAuth expiry skew must be a non-negative finite number')
    }
    this.credentials = credentials
    this.ref = ref
    this.legacyRefs = Object.freeze([...legacyRefs])
    this.expirySkewMs = expirySkewMs
    this.vault = options.vault
  }

```

</details>

#### 缺口

- 真实订阅模型与宿主组合未跑
  **影响**：目录中可见的模型可能存在环境差异
  **进一步探讨**：在授权测试账户核对目录、一次正常请求和退出销毁

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 网页读取与配额恢复的配置怎样影响宿主？

**研究主题**：缺陷与关键质疑、工程质量与复用、依赖、兼容与流程

#### 完整回答

Web 接线为插件读取设置、选择可用提供方，然后对该模型决定能否走订阅网页读取。配置同步以队列串行化，关闭后拦截新增读取。账户相关错误恢复通过宿主请求事件接入，取消信号贯穿卸载过程，再等待活跃恢复收尾。关于真实提供方的错误恢复与多会话相互影响，仍需用受控环境验证。

#### 证据与依据

**依据 1 · 源码核查**：[src/plugin-web-wiring.js:90-109](https://github.com/WSL043/dsh-codex-subscription/blob/e3ff96c82f251fce80ae241a05d43bd42b3e1ef0/src/plugin-web-wiring.js#L90-L109)

作用域、设定与凭据接口

<details>
<summary>查看原文（20行）</summary>

```text
  const searchProvider = createSearchProviderSwitcher(ctx.loader)
  const webSettings = createWebProviderSettings(ctx, settings)
  const nativeWebSettings = () => webSettings?.managed() === true

  let fetchRouted = false
  let fetchActive = true
  ctx.effect(() => () => { fetchActive = false }, 'codex-subscription: fetch lifetime')

  const fetchAllowed = llmProvider => fetchActive
    && (nativeWebSettings() || fetchRouted)
    && (settings.get().otherModels !== 'off' || (llmProvider ?? currentAgent()?.session.requestContext?.()?.provider) === providerId)

  const codexFetch = createCodexFetchProvider({
    allowed: fetchAllowed,
    getAuth: resolveAuth,
    readCredential: options => store.read(providerId, options),
    resolveModel: resolveWebModel,
    resolveSessionId: () => currentAgent()?.session.id,
    fetch: (input, init) => network.fetch('search', input, init),
  })
```

</details>

**依据 2 · 源码核查**：[src/plugin-web-wiring.js:124-150](https://github.com/WSL043/dsh-codex-subscription/blob/e3ff96c82f251fce80ae241a05d43bd42b3e1ef0/src/plugin-web-wiring.js#L124-L150)

配置队列及有条件的路由

<details>
<summary>查看原文（27行）</summary>

```text
  let syncQueue = Promise.resolve()
  const serializeSync = operation => {
    const result = syncQueue.then(operation, operation)
    syncQueue = result.catch(() => {})
    return result
  }
  const syncWebSettings = () => serializeSync(async () => {
    if (!fetchActive) return
    if (webSettings) {
      if (nativeWebSettings()) await webSettings.remember()
      else await webSettings.migrate()
      if (fetchActive && nativeWebSettings()) await fetchOrderSettings.initialize()
      return
    }
    await fetchOrderSettings.initialize()
  })

  const chainFetch = createFetchChainProvider({
    order: () => fetchOrderSettings.order(),
    resolveProvider: id => id === CODEX_FETCH_PROVIDER_ID ? codexFetch : realFetchProviders?.get(id),
    allowed: () => fetchActive && (nativeWebSettings() || fetchRouted),
    authorize: (id, llmProvider) => {
      if (id === CODEX_FETCH_PROVIDER_ID && !fetchAllowed(llmProvider)) {
        throw new WebError('Codex webpage reading is disabled for this model', 'WEB_PROVIDER_UNAVAILABLE')
      }
    },
    report: record => diagnosticLog.info('fetch', 'webpage reading order', JSON.stringify(record)),
```

</details>

**依据 3 · 源码核查**：[src/plugin-failover-wiring.js:28-55](https://github.com/WSL043/dsh-codex-subscription/blob/e3ff96c82f251fce80ae241a05d43bd42b3e1ef0/src/plugin-failover-wiring.js#L28-L55)

请求错误、取消和收尾

<details>
<summary>查看原文（28行）</summary>

```text
  const quotaRetryLifetime = new AbortController()
  const activeQuotaRetries = new Set()
  const quotaRetryHandler = createCodexQuotaRetryHandler({
    usageReader,
    enabled: () => normalizeAutoQuotaRetry(settings.get()[AUTO_QUOTA_RETRY_FIELD]),
    modelsReady: catalogModelsReady(modelCatalog),
  })
  const disposeQuotaRetry = ctx.on('agent/request-error', (payload, next) => {
    if (quotaRetryLifetime.signal.aborted) return Promise.resolve(undefined)
    const signal = payload.signal === undefined
      ? quotaRetryLifetime.signal
      : AbortSignal.any([payload.signal, quotaRetryLifetime.signal])
    const operation = quotaRetryHandler({ ...payload, signal }, next)
    const tracked = operation.finally(() => activeQuotaRetries.delete(tracked))
    activeQuotaRetries.add(tracked)
    return tracked
  }, true)
  ctx.effect(() => async () => {
    disposeQuotaRetry()
    quotaRetryLifetime.abort(new Error('codex-subscription quota retry disposed'))
    await Promise.allSettled([...activeQuotaRetries])
  }, 'codex-subscription: abort and drain quota recovery')
  ctx.effect(() => settings.watch((value, previous) => {
    if (normalizeAutoQuotaRetry(value[AUTO_QUOTA_RETRY_FIELD])
      !== normalizeAutoQuotaRetry(previous?.[AUTO_QUOTA_RETRY_FIELD])) {
      quotaRetryHandler.notifyConfigurationChanged()
    }
  }), 'codex-subscription: update quota recovery preference')
```

</details>

#### 缺口

- 跨模型配置及请求同时变化时的真实表现
  **影响**：可能出现旧路由或恢复时序差异
  **进一步探讨**：以合成配置切换和模拟错误检查停止、恢复和回退

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 配额操作和移动功能的人工授权边界在哪里？

**研究主题**：工程质量与复用、依赖、兼容与流程、效果与总成本

#### 完整回答

配额重置的短期挑战由宿主持有，确认前要求显式承认消费可能。并发调用有状态拦截，账户发生变化会拒绝。不确定结果会在挑战有效期内回到可检查状态。移动接线与独立设置关联，会订阅会话事件以及宿主的许可和问题事件，并在停用时关停会话接线。费用、批准覆盖及访问记录取决于外部服务与宿主配置。

#### 证据与依据

**依据 1 · 源码核查**：[src/reset-credits.js:240-259](https://github.com/WSL043/dsh-codex-subscription/blob/e3ff96c82f251fce80ae241a05d43bd42b3e1ef0/src/reset-credits.js#L240-L259)

确认顺序、账户变更与并发状态

<details>
<summary>查看原文（20行）</summary>

```text
    async consume({ challengeId, acknowledged, signal } = {}) {
      const challenge = typeof challengeId === 'string' ? challenges.get(challengeId) : undefined
      if (challenge === undefined) throw new Error('This quota reset confirmation is no longer valid')
      if (challenge.state === 'pending') throw new Error('This quota reset is already in progress')
      if (now() < challenge.readyAt) throw new Error('Wait before confirming this quota reset')
      if (now() > challenge.expiresAt) {
        challenges.delete(challengeId)
        throw new Error('This quota reset confirmation is no longer valid')
      }
      if (acknowledged !== true) throw new Error('You must acknowledge that this may consume one quota reset')

      // Set the gate synchronously before the first await so rapid clicks and
      // concurrent RPC calls can never create more than one provider POST.
      challenge.state = 'pending'
      let retryable = challenge.uncertain === true
      try {
        const { access, accountId } = await resolveCredentials(signal)
        if (accountId !== challenge.accountId) {
          retryable = false
          throw new Error('The signed-in ChatGPT account changed')
```

</details>

**依据 2 · 源码核查**：[src/reset-credits.js:280-311](https://github.com/WSL043/dsh-codex-subscription/blob/e3ff96c82f251fce80ae241a05d43bd42b3e1ef0/src/reset-credits.js#L280-L311)

外部结果不确定时的收尾

<details>
<summary>查看原文（32行）</summary>

```text
        } catch {
          retryable = true
          throw new Error(UNCERTAIN_RESET_RESULT)
        }
        if (!response.ok) {
          if (response.status >= 500) {
            retryable = true
            throw new Error(UNCERTAIN_RESET_RESULT)
          }
          if (response.status !== 401 && response.status !== 403) retryable = false
          throw new Error(await authFailureMessage(response) ?? `ChatGPT quota reset request failed (HTTP ${response.status})`)
        }
        let raw
        try { raw = await response.json() } catch {
          retryable = true
          throw new Error(UNCERTAIN_RESET_RESULT)
        }
        let result
        try { result = parseConsumeResult(raw) } catch {
          retryable = true
          throw new Error(UNCERTAIN_RESET_RESULT)
        }
        retryable = false
        usageReader.clear()
        return result
      } finally {
        if (retryable && now() <= challenge.expiresAt) {
          challenge.state = 'prepared'
          challenge.uncertain = true
        }
        else challenges.delete(challengeId)
      }
```

</details>

**依据 3 · 源码核查**：[src/index.js:604-635](https://github.com/WSL043/dsh-codex-subscription/blob/e3ff96c82f251fce80ae241a05d43bd42b3e1ef0/src/index.js#L604-L635)

移动接线和开关作用域

<details>
<summary>查看原文（32行）</summary>

```text
  const remoteControl = createRemoteControl({
    credentials: signal => readSubscriptionCredentials(resolveAuth, options => store.read(PROVIDER, { ...options, signal }), signal),
    WebSocket,
    fetch: (input, init) => network.fetch('remote', input, init),
    stateFile: dshHomePath('state', 'codex-subscription', 'remote-control.json'),
    debugFile: dshHomePath('state', 'codex-subscription', 'remote-debug.jsonl'),
    hostName: `DSH (${hostname()})`,
    userAgent: USER_AGENT,
    // Only for acceptance runs against a local stand-in relay; anything but chatgpt.com or a loopback address is refused.
    base: process.env.DSH_CODEX_REMOTE_BASE || undefined,
    methods: remoteBridge.methods,
    onActive: (_client, notify) => remoteBridge.adopt(notify),
    onClose: (_client, notify) => remoteBridge.forget(notify),
    onStop: remoteBridge.clearUploads,
  })
  ctx.on('agent/assistant-stream', ({ agent, frame }) => { try { remoteBridge.onStream(agent?.session, frame) } catch { /* the phone view must never disturb the session */ } })
  ctx.on('session/event', (session, event) => { try { remoteBridge.onSessionEvent(session, event) } catch { /* the phone view must never disturb the session */ } })
  // Prepended: the DSH window answers these too and would otherwise claim them before the phone sees them.
  ctx.on('approval/request', (request, next) => { try { return remoteBridge.onApproval(request, next) } catch { return next() } }, true)
  ctx.on('user-questions/request', (request, next) => { try { return remoteBridge.onQuestion(request, next) } catch { return next() } }, true)
  ctx.effect(() => {
    let wanted = false
    const follow = value => {
      const next = value.remoteControl === 'on'
      if (next === wanted) return
      wanted = next
      void (next ? remoteControl.enable() : remoteControl.disable()).catch(error => ctx.logger?.debug?.('Remote Control: %s', error?.code ?? error?.message))
    }
    follow(settings.get())
    const unwatch = settings.watch(follow)
    return () => { unwatch(); void remoteControl.disable().catch(() => {}) }
  }, 'codex-subscription: Remote Control host')
```

</details>

#### 缺口

- 所支持宿主和账号的实际授权轨迹、额度与移动回执
  **影响**：无法外推成本或审批一致性
  **进一步探讨**：用隔离账号和合成记录验证身份变化、取消和移动停用

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 应该怎样验证单一界面对开发者的价值？

**研究主题**：新假设与验证、采用判断、效果与总成本

#### 完整回答

先保持移动接手关闭，对比一次同样的模型查询、目录刷新和配额提示，再注入模拟错误观察退出与重新绑定。分别记录操作次数、模型有效请求和外部账单。在基本路由有稳定结果后，另启隔离会话验证移动接手与本地批准如何达成一致。

#### 证据与依据

**依据 1 · 源码核查**：[src/index.js:537-545](https://github.com/WSL043/dsh-codex-subscription/blob/e3ff96c82f251fce80ae241a05d43bd42b3e1ef0/src/index.js#L537-L545)

目录生命周期的观测点

```text
    const readyAdapter = withModelCatalogReady(hiddenDirectory.wrap(defaults), modelCatalog, { signal: lifetime.signal })
    const disposeAdapter = ctx.llm.registerAdapter([PROVIDER], readyAdapter)
    // Defer credential work until the synchronous apply() has installed resolveAuth.
    void Promise.resolve().then(() => modelCatalog.refresh({ signal: lifetime.signal }))
      .catch(error => { if (!lifetime.signal.aborted) ctx.logger?.debug?.('could not refresh Codex model catalog (%s)', error?.code ?? error?.name ?? 'unknown error') })
    return () => {
      lifetime.abort()
      disposeAdapter?.()
      modelCatalog.clear()
```

**依据 2 · 源码核查**：[src/plugin-failover-wiring.js:35-54](https://github.com/WSL043/dsh-codex-subscription/blob/e3ff96c82f251fce80ae241a05d43bd42b3e1ef0/src/plugin-failover-wiring.js#L35-L54)

故障恢复与退出的观测点

<details>
<summary>查看原文（20行）</summary>

```text
  const disposeQuotaRetry = ctx.on('agent/request-error', (payload, next) => {
    if (quotaRetryLifetime.signal.aborted) return Promise.resolve(undefined)
    const signal = payload.signal === undefined
      ? quotaRetryLifetime.signal
      : AbortSignal.any([payload.signal, quotaRetryLifetime.signal])
    const operation = quotaRetryHandler({ ...payload, signal }, next)
    const tracked = operation.finally(() => activeQuotaRetries.delete(tracked))
    activeQuotaRetries.add(tracked)
    return tracked
  }, true)
  ctx.effect(() => async () => {
    disposeQuotaRetry()
    quotaRetryLifetime.abort(new Error('codex-subscription quota retry disposed'))
    await Promise.allSettled([...activeQuotaRetries])
  }, 'codex-subscription: abort and drain quota recovery')
  ctx.effect(() => settings.watch((value, previous) => {
    if (normalizeAutoQuotaRetry(value[AUTO_QUOTA_RETRY_FIELD])
      !== normalizeAutoQuotaRetry(previous?.[AUTO_QUOTA_RETRY_FIELD])) {
      quotaRetryHandler.notifyConfigurationChanged()
    }
```

</details>

**依据 3 · 源码核查**：[src/index.js:619-635](https://github.com/WSL043/dsh-codex-subscription/blob/e3ff96c82f251fce80ae241a05d43bd42b3e1ef0/src/index.js#L619-L635)

移动开关及会话事件的观测点

<details>
<summary>查看原文（17行）</summary>

```text
  ctx.on('agent/assistant-stream', ({ agent, frame }) => { try { remoteBridge.onStream(agent?.session, frame) } catch { /* the phone view must never disturb the session */ } })
  ctx.on('session/event', (session, event) => { try { remoteBridge.onSessionEvent(session, event) } catch { /* the phone view must never disturb the session */ } })
  // Prepended: the DSH window answers these too and would otherwise claim them before the phone sees them.
  ctx.on('approval/request', (request, next) => { try { return remoteBridge.onApproval(request, next) } catch { return next() } }, true)
  ctx.on('user-questions/request', (request, next) => { try { return remoteBridge.onQuestion(request, next) } catch { return next() } }, true)
  ctx.effect(() => {
    let wanted = false
    const follow = value => {
      const next = value.remoteControl === 'on'
      if (next === wanted) return
      wanted = next
      void (next ? remoteControl.enable() : remoteControl.disable()).catch(error => ctx.logger?.debug?.('Remote Control: %s', error?.code ?? error?.message))
    }
    follow(settings.get())
    const unwatch = settings.watch(follow)
    return () => { unwatch(); void remoteControl.disable().catch(() => {}) }
  }, 'codex-subscription: Remote Control host')
```

</details>

#### 缺口

- 没有同任务使用数据
  **影响**：不能下结论说消除了界面切换摩擦或改善稳定性
  **进一步探讨**：同时核对两套界面的实际结果、账单和退出

[返回分类](../../views/categories/INFRASTRUCTURE.md) · [返回首页](../../../README.md)
