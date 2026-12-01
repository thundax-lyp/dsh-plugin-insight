# dsh-antigravity-auth

[返回分类](../../views/categories/RESEARCH-KNOWLEDGE.md) · [返回首页](../../../README.md)

源码版本：[2732944](https://github.com/suntianc/dsh-antigravity-auth/tree/273294413d571196e186264629ee0a54b067fb9c)

<!-- BEGIN META -->
[![GitHub ★ 33](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=33&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/suntianc/dsh-antigravity-auth) [![npm 30d 4,713](https://img.shields.io/static/v1?label=npm+30d&message=4%2C713&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-antigravity-auth) [![最新发布 2026-11-20](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-20&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-antigravity-auth)
<!-- END META -->

> **功能**：在 DeepSeek Harness 本地管理 Antigravity OAuth 账号，并接入模型、搜索、图片与实验性视频能力。

> **亮点**：[Q01](#research-q01) 把模型和搜索接到现有宿主选择逻辑。[Q02](#research-q02) 通过账号与项目状态控制能力开放，保留宿主原配置。

> **主要限制**：[Q03](#research-q03) 本地凭据保护无法证明服务渠道被接受，也无法说明转发数据、限额和实际可用性。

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
  - [Q01 · DSH 如何在不替换原有 provider 的情况下接入模型与搜索？](#detail-section-11)
  - [Q02 · 为什么本地登录、账号可用和工具可见是三个状态？](#detail-section-12)
  - [Q03 · 本地存储和退出如何限制错误处理范围？](#detail-section-13)
  - [Q04 · 怎样判断是否有理由从独立客户端换到这套组合？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：想在本地 DSH 试验多个能力的人希望继续使用原模型和搜索入口。合格结果是授权范围明确、provider 实际接入并能撤销。

使用官方受支持的独立客户端并手工携带结果，或保留当前 DSH 已支持的 provider。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
|---|---|---|
| 本地设置 | 检查授权状态 | 需要本地连接和 Host 判断 |
| 模型适配 | 纳入原生选择 | 不能覆盖已有同名 provider |
| 搜索 | 接入宿主搜索 | 宿主须实际选中该 provider |
| 撤销 | 终止绑定授权 | 需要确认并核对结果 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
|---|---|---|---|
| 相符的 DSH 和 Node.js | 必需 | 挂载根服务 | 不能确认运行 |
| 本地 Host 和授权账号 | 账号操作需要 | 控制授权 | 保留既有 provider |
| 项目与可用能力 | 调用所需 | 注册和选择服务 | 能力不出现或不可用 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
|---|---|---|
| 准备 | 确认宿主及允许的服务路径 | 未确认时先观察 |
| 核对 | 检查状态和实际选中项 | 项目和 provider 对应 |
| 退出 | 取消或撤销，再核对状态 | 不明确时使用原渠道 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
|---|---|---|---|
| 首次使用 | 宿主和授权账户 | 核查来源与条款 | 工时未知 |
| 持续使用 | 模型和媒体请求 | 看额度并复核路由 | 真实费用未知 |
| 恢复 | 可能需回受支持渠道 | 核对撤销和数据 | 恢复时间未知 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
|---|---|---|
| 同宿主配置 | 正常模型与搜索接线 | 真实账户效果 |
| 状态控制 | 若能力不可用按条件释放 | 外部服务接受范围 |
| 退出 | 本地确认和绑定 | 实际端到端撤销 |

> **思考**：[Q03](#research-q03) 本地凭据保护无法证明服务渠道被接受，也无法说明转发数据、限额和实际可用性。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01) 把模型和搜索接到现有宿主选择逻辑。[Q02](#research-q02) 通过账号与项目状态控制能力开放，保留宿主原配置。

宿主和能力生命周期分开。按代际处理状态可避免旧任务覆盖新状态，撤销动作另有账号绑定。

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q03](#research-q03) 本地凭据保护无法证明服务渠道被接受，也无法说明转发数据、限额和实际可用性。

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q04](#research-q04) 当前先观察接线与本地设置。供应方授权范围和退出步骤确认之前，保留已有支持的 provider。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

本地入口、能力挂载、凭据存储和撤销门槛由源码确认。服务规则、可用性、成本与用户效益未知。

- 已检查：作者 README、包清单、源码路径 package.json、cordis.patch.yml、src/index.ts、src/search.ts、src/client/index.ts、src/account-routes.ts、src/auth-service.ts、src/capability-lifecycle.ts、src/auth-store.ts、src/credential-coordinator.ts、README.md 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定根包及挂载的搜索能力，核查正常授权、记录、撤销及状态，不复现服务协议或执行目标代码。
- 下一步：只核固定源码和作者声明，未登录、安装或发送外部请求。

**分析版本**

- **仓库**：[suntianc/dsh-antigravity-auth](https://github.com/suntianc/dsh-antigravity-auth)
- **版本号**：0.1.13（[固定提交 2732944](https://github.com/suntianc/dsh-antigravity-auth/tree/273294413d571196e186264629ee0a54b067fb9c)）
- **版本日期**：2026-11-20（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q04](#research-q04) 先用模拟账号状态检验统一入口是否改善切换与故障定位，再按合规渠道做同任务对照。

只核固定源码和作者声明，未登录、安装或发送外部请求。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 23 | 3486 | — | — | 56087 |
| .mjs | source | 5 | 319 | 302 | 7 | — |
| .ts | source | 51 | 11845 | 10486 | 437 | — |
| .tsx | source | 1 | 557 | 517 | 6 | — |
| .ts | test | 41 | 7789 | 6917 | 182 | — |
| .tsx | test | 2 | 570 | 512 | 9 | — |

</details>

**活跃度**

Issue 活跃度数据暂未获取（查询日期：2026-12-01），可前往 [GitHub Issues](https://github.com/suntianc/dsh-antigravity-auth/issues) 查看。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：判断正常授权的本地 DSH Host 如何接入 Antigravity 能力，查证能力启用门槛、账号状态及使用边界。

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · DSH 如何在不替换原有 provider 的情况下接入模型与搜索？

**研究主题**：场景与需求、功能与机制、贡献与相对优势、依赖、兼容与流程

#### 完整回答

试验者可能想在 DSH 的原生模型选择和搜索入口中使用自己获准的 Antigravity 能力。根 bundle 挂载认证模块及三个能力子入口，Host 只在未被已有对应 provider 占用时注册。搜索向宿主 Web 服务注册 provider，由宿主决定选哪个；卡片开关本身不会接管搜索。成功应以账号确有权限、宿主能列出并调用正确 provider、可回到原有 provider 为准。相比在独立客户端查完再搬回 DSH，集成减少界面切换的潜力，实际可用性依服务策略。

#### 证据与依据

**依据 1 · 源码核查**：[package.json:21-42](https://github.com/suntianc/dsh-antigravity-auth/blob/273294413d571196e186264629ee0a54b067fb9c/package.json#L21-L42)

根、客户端与能力构建出口。

<details>
<summary>查看原文（22行）</summary>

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
      "default": "./lib/client.cjs"
    },
    "./search": {
      "types": "./lib/types/search.d.ts",
      "default": "./lib/search.js"
    },
    "./image": {
      "types": "./lib/types/image.d.ts",
      "default": "./lib/image.js"
    },
    "./video": {
      "types": "./lib/types/video.d.ts",
      "default": "./lib/video.js"
```

</details>

**依据 2 · 源码核查**：[cordis.patch.yml:4-12](https://github.com/suntianc/dsh-antigravity-auth/blob/273294413d571196e186264629ee0a54b067fb9c/cordis.patch.yml#L4-L12)

根账号能力与三个独立子入口。

```text
- insert:
    - id: antigravity-auth
      name: 'dsh-antigravity-auth'
    - id: antigravity-search
      name: 'dsh-antigravity-auth/search'
    - id: antigravity-image
      name: 'dsh-antigravity-auth/image'
    - id: antigravity-video
      name: 'dsh-antigravity-auth/video'
```

**依据 3 · 源码核查**：[src/index.ts:70-90](https://github.com/suntianc/dsh-antigravity-auth/blob/273294413d571196e186264629ee0a54b067fb9c/src/index.ts#L70-L90)

适配器注册、命名冲突和清理。

<details>
<summary>查看原文（21行）</summary>

```text
  mountCapabilityLifecycle({
    ctx,
    auth: service,
    id: 'auth-llm',
    enabled: () => runtime.llm?.registerAdapter !== undefined,
    register: () => {
      if (runtime.llm?.registerAdapter === undefined) return undefined
      if (runtime.llm.listProviders?.().some(provider => provider.id === ANTIGRAVITY_PROVIDER)) return undefined
      const routes: string[] = [ANTIGRAVITY_PROVIDER]
      if (!runtime.llm.listProviders?.().some(provider => provider.id === 'google')) {
        routes.push('google')
      }
      const dispose = runtime.llm.registerAdapter(routes, adapter)
      for (const route of routes) ownedRoutes.add(route)
      return () => {
        try { dispose() } finally { ownedRoutes.clear(); adapter.invalidateModelCatalog() }
      }
    },
    ownsAuth: true,
    cleanup: unprovide,
    label: 'antigravity-auth: OAuth and LLM operations',
```

</details>

**依据 4 · 源码核查**：[src/search.ts:141-165](https://github.com/suntianc/dsh-antigravity-auth/blob/273294413d571196e186264629ee0a54b067fb9c/src/search.ts#L141-L165)

只登记搜索 provider，宿主保留选择权。

<details>
<summary>查看原文（25行）</summary>

```text
export function apply(ctx?: Context, config: Config = { enabled: true, model: ANTIGRAVITY_SEARCH_MODEL, maxResults: 10 }): void {
  if (ctx === undefined) return
  const candidate = ctx as unknown as { web?: { registerSearchProvider: (value: WebSearchProvider) => () => void }; get?: (name: string) => unknown }
  if (candidate.web === undefined) return
  const current = (): AntigravitySearchSettings => ({
    enabled: liveValue(config.enabled), model: liveValue(config.model), maxResults: liveValue(config.maxResults),
  })
  let lifecycle: CapabilityLifecycle | undefined
  ctx.inject(['settings'], (settingsCtx) => {
    settingsCtx.effect(() => settingsCtx.settings.configure({ auto: false }, ctx.fiber))
  })
  ctx.on('loader/volatile-update', () => { lifecycle?.sync() })
  const provided = candidate.get?.('antigravityAuth')
  const auth = isAuthService(provided) ? provided : createAntigravityAuthService()
  lifecycle = mountCapabilityLifecycle({
    ctx,
    auth,
    id: 'search',
    enabled: () => current().enabled,
    // WebRuntime owns provider selection, including explicit configuration and
    // ambiguity handling. Register only through its public provider seam.
    register: () => candidate.web!.registerSearchProvider(new AntigravitySearchProvider({ auth, settings: () => current() })),
    ownsAuth: auth !== provided,
    label: 'antigravity-search: provider lifecycle',
  })
```

</details>

#### 缺口

- 该账号在私有服务上的模型可用性未测
  **影响**：不能据选择器确认当前账户能力
  **进一步探讨**：先确认供应方允许的接入方式，再在经批准账号检查宿主显示和实际回执

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 为什么本地登录、账号可用和工具可见是三个状态？

**研究主题**：功能与机制、工程质量与复用、缺陷与关键质疑

#### 完整回答

Web 设置只在本地连接时挂载，Host 对账号 RPC 另设本地绑定门槛，路由将当前请求交给连接服务检查。登录调用本身要求风险确认。能力生命周期在启用条件、项目可用和对应能力状态同时满足后才注册；刷新失败按未就绪处理，旧异步结果不会覆盖新状态。退出或失去门槛会释放注册。源码说明正常授权的接线，不能凭一次账号授权推断所有子能力真实可用。

#### 证据与依据

**依据 1 · 源码核查**：[src/client/index.ts:35-61](https://github.com/suntianc/dsh-antigravity-auth/blob/273294413d571196e186264629ee0a54b067fb9c/src/client/index.ts#L35-L61)

本地连接时装载设置，并在重置时通知。

<details>
<summary>查看原文（27行）</summary>

```text
export function apply(ctx: ClientContext): void {
  ctx.effect(() => ctx.locale.register(NS, { zh, en }), 'antigravity-auth: copy dictionaries')

  const connection = ctx.get('connection') as unknown as ConnectionHandle
  if (!connection.isLoopback) return
  const rpc = createAntigravityAuthRpcClient(connection.rpc)
  const t = ctx.locale.bind(NS) as AntigravityAuthSettingsProps['t']
  const searchScope = ctx.configForms.get<AntigravitySearchSettings>('antigravity-search')
  const imageScope = ctx.configForms.get<AntigravityImageSettings>('antigravity-image')
  const videoScope = ctx.configForms.get<AntigravityVideoSettings>('antigravity-video')
  const listeners = new Set<() => void>()
  const subscribe = (listener: () => void): (() => void) => {
    listeners.add(listener)
    return () => { listeners.delete(listener) }
  }
  const reset = (): void => {
    for (const listener of listeners) listener()
  }
  ctx.effect(() => ctx.on('connection/reset', reset), 'antigravity-auth: connection invalidation')

  ctx.slots.inject('settings.section', () => ctx.slots.register({
    name: 'settings.section',
    id: 'antigravity-auth',
    order: 20,
    label: () => t('nav'),
    inject: (): AntigravityAuthSettingsProps => ({ rpc, t, subscribe, searchScope, imageScope, videoScope }),
  }, AntigravityAuthSettings))
```

</details>

**依据 2 · 源码核查**：[src/index.ts:58-69](https://github.com/suntianc/dsh-antigravity-auth/blob/273294413d571196e186264629ee0a54b067fb9c/src/index.ts#L58-L69)

Host 注册有绑定门槛的账号路由。

<details>
<summary>查看原文（12行）</summary>

```text
  ctx.inject(['connection'], (connectionCtx) => {
    const webServer = connectionCtx.get('webServer')
    accountMode = commandAccountMode(webServer)
    const guard = createLoopbackRpcGuard(
      webServer?.host,
      (endpoint, payload, signal) => handleAntigravityAuthRpc(service, endpoint, payload, signal, adapter),
    )
    if (guard.mode === 'blocked') {
      connectionCtx.logger.warn('antigravity-auth: account RPC is disabled because the WebServer is not loopback-bound')
    }
    return registerAccountRoutes(connectionCtx.connection, ANTIGRAVITY_AUTH_RPC_NAMESPACE, ['status', 'models', 'usage', 'acknowledge-risk', 'login', 'cancel', 'cancel-login', 'logout', 'revoke'], guard.handler)
  })
```

</details>

**依据 3 · 源码核查**：[src/account-routes.ts:14-40](https://github.com/suntianc/dsh-antigravity-auth/blob/273294413d571196e186264629ee0a54b067fb9c/src/account-routes.ts#L14-L40)

按当前请求验证会话和有效消息。

<details>
<summary>查看原文（27行）</summary>

```text
    methods: ['POST'],
    requestBody: 'buffered',
    fetch: async request => {
      // Exact Fetch routes do not receive the carrier's peer. Resolve it from
      // the same request instead of using a shared or removed operator.
      const admission = connection.admit(request)
      if ('rejection' in admission) {
        return new Response(admission.rejection === 401 ? 'unauthorized' : 'forbidden', { status: admission.rejection })
      }
      if (request.headers.get('content-type')?.split(';', 1)[0]?.trim().toLowerCase() !== 'application/json') {
        return new Response('content type must be application/json', { status: 415 })
      }
      let body: unknown
      try { body = await request.json() } catch { return new Response('invalid JSON', { status: 400 }) }
      const envelope = clientRequestSchema.safeParse(body)
      if (!envelope.success) return new Response('invalid account request', { status: 400 })
      const { rpcId, method, payload } = envelope.data
      const failure = (code: string, message: string) => ({ ok: false as const, error: { code, message, details: {} } })
      let result
      try {
        result = method === `${namespace}/${endpoint}`
          ? await handler(endpoint, payload, request.signal, admission.peer)
          : failure('bad-request', 'Account request method does not match its endpoint')
      } catch {
        result = failure('internal', 'Account request failed')
      }
      return Response.json({ type: 'server-response', rpcId, result })
```

</details>

**依据 4 · 源码核查**：[src/auth-service.ts:343-351](https://github.com/suntianc/dsh-antigravity-auth/blob/273294413d571196e186264629ee0a54b067fb9c/src/auth-service.ts#L343-L351)

风险确认先于登录。

```text
  async startLogin(): Promise<LoginStartResult> {
    if (this.disposed) throw new OAuthFlowError('internal', 'The Antigravity login is unavailable')
    if (!this.riskAcknowledged) {
      throw new OAuthFlowError('risk-acknowledgement-required', 'Risk acknowledgement is required before login')
    }
    const started = await this.flow.start()
    this.activeFlowGeneration = this.flow.generation()
    this.notifyStatus()
    return started
```

**依据 5 · 源码核查**：[src/capability-lifecycle.ts:48-95](https://github.com/suntianc/dsh-antigravity-auth/blob/273294413d571196e186264629ee0a54b067fb9c/src/capability-lifecycle.ts#L48-L95)

能力条件、代际校验和释放生命周期。

<details>
<summary>查看原文（48行）</summary>

```text
export function mountCapabilityLifecycle(options: CapabilityLifecycleOptions): CapabilityLifecycle {
  let gateReady = false
  let registration: (() => void) | undefined
  let generation = 0
  let disposed = false
  const sync = (): void => {
    if (disposed) return
    const shouldRegister = options.enabled() && gateReady
    if (shouldRegister && registration === undefined) {
      try { registration = options.register() } catch { gateReady = false }
    } else if (!shouldRegister && registration !== undefined) {
      const dispose = registration
      registration = undefined
      try { dispose() } catch { /* a broken public disposer cannot retain plugin ownership */ }
    }
  }
  const refresh = async (): Promise<void> => {
    const currentGeneration = ++generation
    let ready = false
    try {
      const status = await options.auth.status()
      ready = status.login.projectAvailable
        && status.capabilities.some(capability => capability.id === options.id && capability.state === 'available')
    } catch {
      ready = false
    }
    if (disposed || currentGeneration !== generation) return
    gateReady = ready
    sync()
  }
  const unwatch = options.auth.watchStatus?.(() => { void refresh() }) ?? (() => {})
  const lifecycle = options.ctx as unknown as { effect?: (setup: () => () => Promise<void>, label?: string) => unknown }
  lifecycle.effect?.(() => async () => {
    if (disposed) return
    disposed = true
    generation += 1
    try { unwatch() } finally {
      const dispose = registration
      registration = undefined
      try { dispose?.() } finally {
        try { await options.cleanup?.() } finally {
          if (options.ownsAuth) await options.auth.dispose?.()
        }
      }
    }
  }, options.label)
  sync()
  void refresh()
```

</details>

#### 缺口

- 未验证官方策略变化和真实能力状态同步
  **影响**：功能可因后端变化不可用
  **进一步探讨**：在服务策略明确后，用仅经批准的账号核对状态对应的回执

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 本地存储和退出如何限制错误处理范围？

**研究主题**：缺陷与关键质疑、工程质量与复用、效果与总成本

#### 完整回答

Host 的账号记录经验证后以独占临时文件写入，再同步并重命名；在适用系统上使用仅属主权限。撤销请求有确认门槛、活跃代际及起始账号记录比较，过期操作不应提交到已切换的账号。账号授权管理和外部请求仍有不同风险：文件的权限控制不替代系统访问管理，而模型与媒体调用的账户计费、内容保留及账号限制没有从本地接线得到保证。读者应只使用自己有权授权的账户和资料。

#### 证据与依据

**依据 1 · 源码核查**：[src/auth-store.ts:269-290](https://github.com/suntianc/dsh-antigravity-auth/blob/273294413d571196e186264629ee0a54b067fb9c/src/auth-store.ts#L269-L290)

仅属主写入与同步后切换。

<details>
<summary>查看原文（22行）</summary>

```text
export async function writeAuthRecord(path: string, record: AntigravityAuthRecord): Promise<void> {
  const validated = parseRecord(record)
  const parent = dirname(path)
  try {
    await prepareParent(parent)
    const temporary = join(parent, `.${randomUUID()}.tmp`)
    try {
      const handle = await open(temporary, 'wx', 0o600)
      try {
        await handle.writeFile(`${JSON.stringify(validated)}\n`, 'utf8')
        await handle.sync()
      } finally {
        await handle.close().catch(() => {})
      }
      await chmod(temporary, 0o600)
      await rename(temporary, path)
      await chmod(path, 0o600)
      await syncDirectory(parent)
    } catch {
      await unlink(temporary).catch(() => {})
      throw storeIoError()
    }
```

</details>

**依据 2 · 源码核查**：[src/credential-coordinator.ts:276-304](https://github.com/suntianc/dsh-antigravity-auth/blob/273294413d571196e186264629ee0a54b067fb9c/src/credential-coordinator.ts#L276-L304)

撤销确认、绑定和并发去重。

<details>
<summary>查看原文（29行）</summary>

```text
    revoke: async (confirmed, signal, binding) => {
      ensureNotDisposed()
      if (!confirmed) {
        revokeStatus = { state: 'confirmation-required' }
        return { state: 'confirmation-required' }
      }
      if (signal?.aborted === true) throw new CredentialOperationError('cancelled')
      if (revokeFlight !== undefined) return await waitForCaller(revokeFlight, signal)

      generation += 1
      abortOperations()
      refreshFlight = undefined
      const revokeGeneration = generation
      const record = await options.store.read()
      if (!isActive(revokeGeneration)) return { state: 'superseded' }
      if (binding !== undefined && !matchesBinding(record, binding.record)) return { state: 'superseded' }
      if (record === undefined) {
        clearObservedCredential()
        revokeStatus = { state: 'logged-out' }
        return { state: 'logged-out' }
      }
      revokeStatus = { state: 'pending' }
      const flight = revokeCredential(record, revokeGeneration, binding)
      revokeFlight = flight
      void flight.then(
        () => clearRevokeFlight(flight),
        () => clearRevokeFlight(flight),
      )
      return await waitForCaller(flight, signal)
```

</details>

**依据 3 · 作者声明**：[README.md:160-166](https://github.com/suntianc/dsh-antigravity-auth/blob/273294413d571196e186264629ee0a54b067fb9c/README.md#L160-L166)

作者声明的本地数据与非官方边界。

```text
## Security and scope

- OAuth uses PKCE S256 and a temporary loopback-only callback. Tokens stay on the Host and are not exposed to the browser, settings, logs, or tool metadata.
- Local account files contain refresh tokens. Protect them: POSIX storage uses owner-only permissions; Windows uses user-data ACLs. Do not share `auth.json`, `accounts.json`, authorization/callback URLs, or raw media payloads in bug reports.
- Refresh, switch, logout, and revoke operations remain bound to the account that started them, so delayed work cannot overwrite a different active account.
- Private requests use fixed approved endpoints and retain truthful DSH attribution through `X-DeepSeek-Harness-Attribution`. This is transport compatibility, not protection from account restrictions.
- The plugin uses public DSH extension interfaces. It does not replace DSH core, offer automatic account rotation, or provide production support.
```

#### 缺口

- 供应方接受范围、费率和数据保留未独立核实
  **影响**：限制对真实资料和长期账号的采用
  **进一步探讨**：待服务所有者确认合规渠道与撤销规则后再决定

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 怎样判断是否有理由从独立客户端换到这套组合？

**研究主题**：新假设与验证、采用判断、效果与总成本

#### 完整回答

目前适合观察安装契约和账号边界，先确认供应方允许该集成和数据处理目标。待验证假设是宿主内统一选择能力和显示不可用原因可以降低手工切换与排障时间。可先用模拟授权状态、合成任务对照宿主原有 provider，观察开关关闭、账号切换和取消后的逻辑与界面成本。真实服务对照需要明确批准；只要有未授权资料、授权范围不清或撤销记录对不上，就回到官方受支持渠道。

#### 证据与依据

**依据 1 · 源码核查**：[src/capability-lifecycle.ts:53-76](https://github.com/suntianc/dsh-antigravity-auth/blob/273294413d571196e186264629ee0a54b067fb9c/src/capability-lifecycle.ts#L53-L76)

状态变化控制注册和移除。

<details>
<summary>查看原文（24行）</summary>

```text
  const sync = (): void => {
    if (disposed) return
    const shouldRegister = options.enabled() && gateReady
    if (shouldRegister && registration === undefined) {
      try { registration = options.register() } catch { gateReady = false }
    } else if (!shouldRegister && registration !== undefined) {
      const dispose = registration
      registration = undefined
      try { dispose() } catch { /* a broken public disposer cannot retain plugin ownership */ }
    }
  }
  const refresh = async (): Promise<void> => {
    const currentGeneration = ++generation
    let ready = false
    try {
      const status = await options.auth.status()
      ready = status.login.projectAvailable
        && status.capabilities.some(capability => capability.id === options.id && capability.state === 'available')
    } catch {
      ready = false
    }
    if (disposed || currentGeneration !== generation) return
    gateReady = ready
    sync()
```

</details>

**依据 2 · 源码核查**：[src/client/index.ts:38-61](https://github.com/suntianc/dsh-antigravity-auth/blob/273294413d571196e186264629ee0a54b067fb9c/src/client/index.ts#L38-L61)

用户可观察的本地设置范围。

<details>
<summary>查看原文（24行）</summary>

```text
  const connection = ctx.get('connection') as unknown as ConnectionHandle
  if (!connection.isLoopback) return
  const rpc = createAntigravityAuthRpcClient(connection.rpc)
  const t = ctx.locale.bind(NS) as AntigravityAuthSettingsProps['t']
  const searchScope = ctx.configForms.get<AntigravitySearchSettings>('antigravity-search')
  const imageScope = ctx.configForms.get<AntigravityImageSettings>('antigravity-image')
  const videoScope = ctx.configForms.get<AntigravityVideoSettings>('antigravity-video')
  const listeners = new Set<() => void>()
  const subscribe = (listener: () => void): (() => void) => {
    listeners.add(listener)
    return () => { listeners.delete(listener) }
  }
  const reset = (): void => {
    for (const listener of listeners) listener()
  }
  ctx.effect(() => ctx.on('connection/reset', reset), 'antigravity-auth: connection invalidation')

  ctx.slots.inject('settings.section', () => ctx.slots.register({
    name: 'settings.section',
    id: 'antigravity-auth',
    order: 20,
    label: () => t('nav'),
    inject: (): AntigravityAuthSettingsProps => ({ rpc, t, subscribe, searchScope, imageScope, videoScope }),
  }, AntigravityAuthSettings))
```

</details>

**依据 3 · 源码核查**：[package.json:6-9](https://github.com/suntianc/dsh-antigravity-auth/blob/273294413d571196e186264629ee0a54b067fb9c/package.json#L6-L9)

可见运行条件。

```text
  "packageManager": "pnpm@11.7.0",
  "engines": {
    "node": "^22.19.0 || >=24.0.0"
  },
```

#### 缺口

- 无同条件效益与实际退出案例
  **影响**：不能量化节省或给出生产可用结论
  **进一步探讨**：先用模拟状态测主要分支，记录需要人工核对的次数

[返回分类](../../views/categories/RESEARCH-KNOWLEDGE.md) · [返回首页](../../../README.md)
