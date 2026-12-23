# DSH Provider Qoder

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

源码版本：[016e610](https://github.com/mo-n/dsh-provider-qoder/tree/016e610bacd194d516f7fcd98b652a73897598d1)

<!-- BEGIN META -->
[![GitHub ★ 36](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=36&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/mo-n/dsh-provider-qoder) [![npm 30d 4,173](https://img.shields.io/static/v1?label=npm+30d&message=4%2C173&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-provider-qoder) [![最新发布 2026-12-21](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-21&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-provider-qoder)
<!-- END META -->

> **功能**：在 DSH 中接入 Qoder 订阅模型，并按配置路由网页搜索。

> **亮点**：把模型接入和按发起者选择搜索放在同一插件，仍可保留原搜索。 [Q01](#research-q01) [Q02](#research-q02)

> **主要限制**：设置异常不代表停止请求，默认模型还可能参与决定搜索出口。 [Q02](#research-q02) [Q03](#research-q03)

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
  - [Q01 · 能否在原会话环境调用订阅模型？](#detail-section-11)
  - [Q02 · 搜索是否一定随当前模型走？](#detail-section-12)
  - [Q03 · 设置页失效等于模型停止吗？](#detail-section-13)
  - [Q04 · 哪些开销值得单独核对？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：有 Qoder 订阅的开发者希望留在 DSH 内查资料和调用模型。

手动切换客户端能分开管理搜索，但需要搬运上下文。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 界面 | 提供模型设置区 | 依赖客户端插槽 |
| Host 路由 | 提供设置 RPC | 注册失败时单查日志 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| Node ^22.19.0 或 ≥24 与相容 DSH | 必需 | 接入适配器 | 不符时暂停 |
| 授权账户 | 请求需要 | 获取服务结果 | 未获准不发送 |
| 网页服务 | 搜索需要 | 选择搜索提供方 | 缺少接口时无法绑定 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 核对 | 管理员检查账号和模式 | 明确允许的请求去向 |
| 比较 | 使用者核对公开查询的实际来源 | 不符时停止 |
| 退出 | 管理员恢复原模型与搜索 | 复核实际提供方 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次 | 订阅条件未知 | 确认组织授权 | 地区可用性未测 |
| 日常 | 生成与检索费用分记 | 核对来源 | 每个答案费用未知 |
| 异常 | 重复请求成本待核 | 查日志及账单 | 不以缺页判停用 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 调用 | 有流式分派 | 订阅实际响应 |
| 查询 | 按发起者路由 | 多插件组合行为 |

> **思考**：设置异常不代表停止请求，默认模型还可能参与决定搜索出口。 [Q02](#research-q02) [Q03](#research-q03)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：把模型接入和按发起者选择搜索放在同一插件，仍可保留原搜索。 [Q01](#research-q01) [Q02](#research-q02)

清理前检查方法所有权值得借鉴，层叠包装仍需测试。

<a id="detail-section-5"></a>

### 1.4 主要限制

设置异常不代表停止请求，默认模型还可能参与决定搜索出口。 [Q02](#research-q02) [Q03](#research-q03)

<a id="detail-section-6"></a>

### 1.5 使用建议

先只审阅授权及路由配置，查询目的地不明时停用并核对原设置。 [Q04](#research-q04)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

已核实适配和路由分支。账户可用性与展示改进均未验证。

- 已检查：作者 README、包清单、源码路径 package.json、cordis.patch.yml、tsdown.config.mjs、src/index.ts、src/dsh/plugin.ts、src/dsh/adapter.ts、src/qoder/transport/default-transport.ts、src/dsh/settings-contract.ts、src/dsh/config.ts、src/dsh/search-provider.ts、src/client/index.ts 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：限普通生成、搜索和设置接线，未核实套餐、地区服务和媒体能力。
- 下一步：对照多种模型组合，比较错判与核对时间。

**分析版本**

- **仓库**：[mo-n/dsh-provider-qoder](https://github.com/mo-n/dsh-provider-qoder)
- **版本号**：0.7.0（[固定提交 016e610](https://github.com/mo-n/dsh-provider-qoder/tree/016e610bacd194d516f7fcd98b652a73897598d1)）
- **版本日期**：2026-12-21（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

把搜索提供方与模型并列或能减少对查询去向的误判。 [Q04](#research-q04)

对照多种模型组合，比较错判与核对时间。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 21 | 822 | — | — | 7118 |
| .ts | source | 92 | 15593 | 13625 | 925 | — |
| .tsx | source | 9 | 1402 | 1297 | 21 | — |
| .ts | test | 63 | 21533 | 19957 | 491 | — |
| .mjs | source | 1 | 123 | 114 | 2 | — |

</details>

**活跃度**

[![Issue 未关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/mo-n/dsh-provider-qoder/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 4](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=4&color=737b86&logo=github)](https://github.com/mo-n/dsh-provider-qoder/issues?q=is%3Aissue+created%3A2026-11-23T02%3A56%3A04.089Z..2026-12-23T02%3A56%3A04.089Z) [![近30天关闭 4](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=4&color=737b86&logo=github)](https://github.com/mo-n/dsh-provider-qoder/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-23T02%3A56%3A04.089Z..2026-12-23T02%3A56%3A04.089Z)



统计日期：2026-12-23。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：切换到 Qoder 时模型和搜索请求分别去哪里？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 能否在原会话环境调用订阅模型？

**研究主题**：场景与需求、功能与机制、依赖、兼容与流程

#### 完整回答

已有订阅且获准使用的开发者可以保留 DSH 的会话入口，仍需自行选择模型。补丁挂载提供方，构建分别提供宿主与网页入口。宿主需要模型、凭据、连接与附件服务。适配器拒绝不归自己的提供方，合法请求交给传输层。生成前再次解析凭据并检查取消，随后按传输配置选择流式实现。注册完成不保证账户可生成。

#### 证据与依据

**依据 1 · 源码核查**：[package.json:22-25](https://github.com/mo-n/dsh-provider-qoder/blob/016e610bacd194d516f7fcd98b652a73897598d1/package.json#L22-L25)

引擎条件

```text
  "engines": {
    "dsh": ">=0.2.0-rc.2",
    "node": "^22.19.0 || >=24.0.0"
  },
```

**依据 2 · 源码核查**：[cordis.patch.yml:1-5](https://github.com/mo-n/dsh-provider-qoder/blob/016e610bacd194d516f7fcd98b652a73897598d1/cordis.patch.yml#L1-L5)

插入提供方

```text
# Adds only the Qoder provider plugin. Model selection remains user-owned.
# Web provider configuration remains host-owned; Qoder routes eligible searches at runtime.
- insert:
    - id: provider-qoder
      name: 'dsh-provider-qoder'
```

**依据 3 · 源码核查**：[tsdown.config.mjs:79-79](https://github.com/mo-n/dsh-provider-qoder/blob/016e610bacd194d516f7fcd98b652a73897598d1/tsdown.config.mjs#L79-L79)

宿主构建

```text
      index: 'src/index.ts',
```

**依据 4 · 源码核查**：[tsdown.config.mjs:93-93](https://github.com/mo-n/dsh-provider-qoder/blob/016e610bacd194d516f7fcd98b652a73897598d1/tsdown.config.mjs#L93-L93)

客户端构建

```text
    entry: { client: 'src/client/index.ts' },
```

**依据 5 · 源码核查**：[src/index.ts:1-3](https://github.com/mo-n/dsh-provider-qoder/blob/016e610bacd194d516f7fcd98b652a73897598d1/src/index.ts#L1-L3)

转出入口

```text
export { PluginConfig as Config, type QoderModelsByRegion, type QoderWebSearchMode } from './dsh/config.ts'
export { apply, inject, name } from './dsh/plugin.ts'
export { QoderSearchProvider, QODER_SEARCH_PROVIDER_ID } from './dsh/search-provider.ts'
```

**依据 6 · 源码核查**：[src/dsh/plugin.ts:43-52](https://github.com/mo-n/dsh-provider-qoder/blob/016e610bacd194d516f7fcd98b652a73897598d1/src/dsh/plugin.ts#L43-L52)

服务依赖

<details>
<summary>查看原文（10行）</summary>

```text
export const inject = ['llm', 'credentials', 'connection', 'attachments']

const providerQoder = QODER_PROVIDER_ID
const fiberDisposed: FiberState = 4
const fiberUnloading: FiberState = 5

type QoderLogger = NonNullable<QoderTransportOptions['logger']>

export function apply(ctx: Context, input: QoderConfig | LiveConfig = {}): void {
  const leases = new QoderQueueLeases()
```

</details>

**依据 7 · 源码核查**：[src/dsh/plugin.ts:162-178](https://github.com/mo-n/dsh-provider-qoder/blob/016e610bacd194d516f7fcd98b652a73897598d1/src/dsh/plugin.ts#L162-L178)

模型适配器

<details>
<summary>查看原文（17行）</summary>

```text
  const adapter = new QoderAdapter({
    resolveTransport: () => runtime.transport,
    catalog,
    region: () => runtime.config.region,
    providerId: providerQoder,
    providerName: 'Qoder',
    sessions: ctx.get('sessions'),
    agents: ctx.get('agents'),
  })

  ctx.on('session/disposed', session => {
    adapter.forgetSession(session.id)
    modelRefusals.clear(session.id)
  })

  const registration = ctx.llm.registerAdapter([providerQoder], adapter)
  const refreshAuthentication = (reason: 'browser-authorization' | 'managed-pat'): void => {
```

</details>

**依据 8 · 源码核查**：[src/dsh/adapter.ts:244-250](https://github.com/mo-n/dsh-provider-qoder/blob/016e610bacd194d516f7fcd98b652a73897598d1/src/dsh/adapter.ts#L244-L250)

归属检查

```text
  stream(options: GenerateOptions): AsyncIterable<StreamChunk> {
    if (options.provider !== this.providerId) {
      throw new QoderLlmError(`Qoder adapter does not own provider "${options.provider}".`, 'INVALID_PROVIDER')
    }
    const model = this.resolveEffectiveModelForSession(options.model || 'cmodel', options.sessionId)
    return this.resolveTransport().stream(options, model)
  }
```

**依据 9 · 源码核查**：[src/qoder/transport/default-transport.ts:195-197](https://github.com/mo-n/dsh-provider-qoder/blob/016e610bacd194d516f7fcd98b652a73897598d1/src/qoder/transport/default-transport.ts#L195-L197)

进入生成

```text
  stream(options: GenerateOptions, model?: QoderCatalogModel): AsyncIterable<StreamChunk> {
    return this.generate(options, model)
  }
```

**依据 10 · 源码核查**：[src/qoder/transport/default-transport.ts:376-400](https://github.com/mo-n/dsh-provider-qoder/blob/016e610bacd194d516f7fcd98b652a73897598d1/src/qoder/transport/default-transport.ts#L376-L400)

流式分派

<details>
<summary>查看原文（25行）</summary>

```text
    // Image publication may have refreshed a rejected job token.
    const chatCredentials = await lease.resolve(options.signal)
    if (options.signal?.aborted) throw aborted('Request was aborted prior to generation.')
    const sessionId = options.purpose === undefined && options.sessionId !== undefined
      ? String(options.sessionId)
      : undefined
    const consumePostCompact = this.consumePostCompact
    let reselectResolved = false
    let reselectValue: 'post_compact' | undefined
    const reselectModelPool = sessionId !== undefined && consumePostCompact !== undefined
      ? (): 'post_compact' | undefined => {
          if (!reselectResolved) {
            reselectResolved = true
            reselectValue = consumePostCompact(sessionId) ? 'post_compact' : undefined
          }
          return reselectValue
        }
      : undefined
    const inferenceRoute = this.resolveInferenceRoute(queueOwner?.run)
    const stream = this.modelTransport === 'legacy' ? streamQoderChat : streamModelServerChat
    yield* stream(options, model, chatCredentials, messages, {
      fetch: this.fetchImpl,
      logger: this.logger,
      region: this.region,
      inferenceRoute,
```

</details>

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 搜索是否一定随当前模型走？

**研究主题**：功能与机制、工程质量与复用、缺陷与关键质疑

#### 完整回答

默认 auto 优先取发起 Agent 的提供方，缺失时回看默认模型。只有识别为 Qoder 时才路由到订阅服务。always 会让其他模型发起的检索也走这条路径，disabled 则保留原搜索。命中后插件向搜索客户端交付查询，再按 maxResults 截取来源并标注截断。这里依据的是路由条件而非供应商健康状态，已选中的搜索调用出错不会在这一层自动改用原服务。

#### 证据与依据

**依据 1 · 源码核查**：[src/dsh/settings-contract.ts:22-22](https://github.com/mo-n/dsh-provider-qoder/blob/016e610bacd194d516f7fcd98b652a73897598d1/src/dsh/settings-contract.ts#L22-L22)

默认值

```text
  webSearchMode: 'auto',
```

**依据 2 · 源码核查**：[src/dsh/config.ts:71-71](https://github.com/mo-n/dsh-provider-qoder/blob/016e610bacd194d516f7fcd98b652a73897598d1/src/dsh/config.ts#L71-L71)

模式枚举

```text
  webSearchMode: z.union(['auto', 'always', 'disabled'] as const).default(QODER_SETTING_DEFAULTS.webSearchMode),
```

**依据 3 · 源码核查**：[src/dsh/plugin.ts:312-315](https://github.com/mo-n/dsh-provider-qoder/blob/016e610bacd194d516f7fcd98b652a73897598d1/src/dsh/plugin.ts#L312-L315)

绑定搜索

```text
  bindQoderSearch(ctx, {
    resolveTransport: () => runtime.transport,
    getWebSearchMode: () => current().webSearchMode ?? QODER_SETTING_DEFAULTS.webSearchMode,
  })
```

**依据 4 · 源码核查**：[src/dsh/search-provider.ts:26-33](https://github.com/mo-n/dsh-provider-qoder/blob/016e610bacd194d516f7fcd98b652a73897598d1/src/dsh/search-provider.ts#L26-L33)

发起者与选择

```text
export function initiatingModelProvider(ctx: Context): string | undefined {
  const agent = ctx.get('agents')?.currentInitiator()
  return agent?.options.provider ?? ctx.get('agentDefaultModel')?.currentSelection().provider
}

export function shouldUseQoderSearch(mode: QoderWebSearchMode, provider?: string): boolean {
  return mode === 'always' || (mode === 'auto' && provider === QODER_PROVIDER_ID)
}
```

**依据 5 · 源码核查**：[src/dsh/search-provider.ts:54-81](https://github.com/mo-n/dsh-provider-qoder/blob/016e610bacd194d516f7fcd98b652a73897598d1/src/dsh/search-provider.ts#L54-L81)

调用与截断

<details>
<summary>查看原文（28行）</summary>

```text
  available(): boolean {
    return shouldUseQoderSearch(this.getWebSearchMode(), initiatingModelProvider(this.ctx))
  }

  async search(request: WebSearchRequest, signal?: AbortSignal): Promise<WebSearchResult> {
    if (!this.available()) {
      throw new WebError('Qoder web search is unavailable for the current model and search mode.', 'WEB_PROVIDER_UNAVAILABLE')
    }
    const result = await this.resolveTransport().searchWeb(request, signal)
    // The transparent route bypasses WebRuntime's result cap.
    if (request.maxResults === undefined || result.sources.length <= request.maxResults) return result
    return { ...result, sources: result.sources.slice(0, request.maxResults), truncated: true }
  }
}

/** Keep host selection authoritative whenever Qoder is not eligible. */
export function bindQoderSearch(ctx: Context, options: Omit<QoderSearchProviderOptions, 'ctx'>): void {
  ctx.inject(['web'], webCtx => {
    if (typeof webCtx.web.search !== 'function') throw new Error('Qoder web search requires the DSH WebRuntime.search API.')
    const provider = new QoderSearchProvider({ ...options, ctx })
    webCtx.web.registerSearchProvider(provider)
    const originalDescriptor = Object.getOwnPropertyDescriptor(webCtx.web, 'search')
    const originalSearch = webCtx.web.search
    webCtx.effect(() => {
      const routedSearch: typeof originalSearch = (request, signal) => provider.available()
        ? provider.search(request, signal)
        : originalSearch.call(webCtx.web, request, signal)
      webCtx.web.search = routedSearch
```

</details>

**依据 6 · 源码核查**：[src/qoder/transport/default-transport.ts:234-244](https://github.com/mo-n/dsh-provider-qoder/blob/016e610bacd194d516f7fcd98b652a73897598d1/src/qoder/transport/default-transport.ts#L234-L244)

搜索客户端

<details>
<summary>查看原文（11行）</summary>

```text
  async searchWeb(request: WebSearchRequest, signal?: AbortSignal): Promise<WebSearchResult> {
    const lease = await this.lease(signal)
    const client = new QoderSearchClient({ fetch: this.fetchImpl, logger: this.logger, region: this.region,
      resolveCenterRoute: () => this.endpointDiscovery?.resolveRoute('center'),
      resolveCredentials: async nextSignal => {
        return lease.resolve(nextSignal)
      },
      refreshCredentials: (rejected, nextSignal) => lease.resolve(nextSignal, rejected.authToken),
    })
    return client.search(request, signal)
  }
```

</details>

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 设置页失效等于模型停止吗？

**研究主题**：功能与机制、缺陷与关键质疑、依赖、兼容与流程

#### 完整回答

设置 RPC 注册报错时入口记录脱敏日志并继续绑定搜索。网页设置还依赖客户端插槽，不能用页签缺失推断模型服务已停。搜索服务存在却没有 search 方法时注入回调抛错。卸载路由时先核对当前包装函数仍属自己，再恢复原属性，避免覆盖之后的处理器。多插件叠加情况下还需独立检查最终出口。

#### 证据与依据

**依据 1 · 源码核查**：[src/client/index.ts:144-156](https://github.com/mo-n/dsh-provider-qoder/blob/016e610bacd194d516f7fcd98b652a73897598d1/src/client/index.ts#L144-L156)

设置插槽

<details>
<summary>查看原文（13行）</summary>

```text
  ctx.slots.inject('settings.section', () => ctx.slots.register({
    name: 'settings.section',
    id: settingsSectionId,
    order: 15,
    label: () => t('nav'),
    locale: localeNamespace,
    inject: () => ({ operations, t, activeLocale }),
  }, QoderAccountCard))
  ctx.slots.inject('settings.section.icon', () => ctx.slots.register({
    name: 'settings.section.icon',
    id: settingsSectionId,
  }, QoderSettingsNavIcon))
  ctx.slots.inject('settings.models.footer', () => ctx.slots.register({
```

</details>

**依据 2 · 源码核查**：[src/dsh/plugin.ts:302-315](https://github.com/mo-n/dsh-provider-qoder/blob/016e610bacd194d516f7fcd98b652a73897598d1/src/dsh/plugin.ts#L302-L315)

注册错误与后续绑定

<details>
<summary>查看原文（14行）</summary>

```text

  try {
    ctx.effect(() => registerQoderRpc(ctx, handler, listener => adapter.subscribeSessionTiers(listener),
      listener => catalog.subscribe(listener)), 'provider-qoder: settings RPC routes')
  } catch (error) {
    // The settings RPC is an optional surface: a registration failure must not
    // take the model adapter or the web-search router down with it.
    logger?.error?.('[Qoder RPC] Failed to register the settings RPC routes', redactLogValue(error))
  }

  bindQoderSearch(ctx, {
    resolveTransport: () => runtime.transport,
    getWebSearchMode: () => current().webSearchMode ?? QODER_SETTING_DEFAULTS.webSearchMode,
  })
```

</details>

**依据 3 · 源码核查**：[src/dsh/search-provider.ts:70-90](https://github.com/mo-n/dsh-provider-qoder/blob/016e610bacd194d516f7fcd98b652a73897598d1/src/dsh/search-provider.ts#L70-L90)

注入及清理

<details>
<summary>查看原文（21行）</summary>

```text
export function bindQoderSearch(ctx: Context, options: Omit<QoderSearchProviderOptions, 'ctx'>): void {
  ctx.inject(['web'], webCtx => {
    if (typeof webCtx.web.search !== 'function') throw new Error('Qoder web search requires the DSH WebRuntime.search API.')
    const provider = new QoderSearchProvider({ ...options, ctx })
    webCtx.web.registerSearchProvider(provider)
    const originalDescriptor = Object.getOwnPropertyDescriptor(webCtx.web, 'search')
    const originalSearch = webCtx.web.search
    webCtx.effect(() => {
      const routedSearch: typeof originalSearch = (request, signal) => provider.available()
        ? provider.search(request, signal)
        : originalSearch.call(webCtx.web, request, signal)
      webCtx.web.search = routedSearch
      return () => {
        // Cordis returns a fresh traced method on every read. Inspect the public
        // method descriptor to avoid replacing a subsequent owner's wrapper.
        if (Object.getOwnPropertyDescriptor(webCtx.web, 'search')?.value !== routedSearch) return
        if (originalDescriptor) Object.defineProperty(webCtx.web, 'search', originalDescriptor)
        else Reflect.deleteProperty(webCtx.web, 'search')
      }
    }, 'provider-qoder: transparent web search router')
  })
```

</details>

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 哪些开销值得单独核对？

**研究主题**：贡献与相对优势、效果与总成本、采用判断、新假设与验证

#### 完整回答

已有固定搜索提供方的团队可能更希望继续人工选路。订阅接入减少切换界面的机会，却增加模型与搜索走向的核对负担。按一个已核对来源的答案，分别记录生成、搜索次数、实际费用与人工分钟。可比较只显示模型名和同时显示实际搜索提供方两种界面，混合默认模型与发起者不同的样例。若错判不降或核对更慢，保留原生搜索配置。

#### 证据与依据

**依据 1 · 源码核查**：[src/dsh/search-provider.ts:26-33](https://github.com/mo-n/dsh-provider-qoder/blob/016e610bacd194d516f7fcd98b652a73897598d1/src/dsh/search-provider.ts#L26-L33)

默认模型回退

```text
export function initiatingModelProvider(ctx: Context): string | undefined {
  const agent = ctx.get('agents')?.currentInitiator()
  return agent?.options.provider ?? ctx.get('agentDefaultModel')?.currentSelection().provider
}

export function shouldUseQoderSearch(mode: QoderWebSearchMode, provider?: string): boolean {
  return mode === 'always' || (mode === 'auto' && provider === QODER_PROVIDER_ID)
}
```

**依据 2 · 源码核查**：[src/qoder/transport/default-transport.ts:234-244](https://github.com/mo-n/dsh-provider-qoder/blob/016e610bacd194d516f7fcd98b652a73897598d1/src/qoder/transport/default-transport.ts#L234-L244)

独立搜索调用

<details>
<summary>查看原文（11行）</summary>

```text
  async searchWeb(request: WebSearchRequest, signal?: AbortSignal): Promise<WebSearchResult> {
    const lease = await this.lease(signal)
    const client = new QoderSearchClient({ fetch: this.fetchImpl, logger: this.logger, region: this.region,
      resolveCenterRoute: () => this.endpointDiscovery?.resolveRoute('center'),
      resolveCredentials: async nextSignal => {
        return lease.resolve(nextSignal)
      },
      refreshCredentials: (rejected, nextSignal) => lease.resolve(nextSignal, rejected.authToken),
    })
    return client.search(request, signal)
  }
```

</details>

**依据 3 · 源码核查**：[src/qoder/transport/default-transport.ts:394-401](https://github.com/mo-n/dsh-provider-qoder/blob/016e610bacd194d516f7fcd98b652a73897598d1/src/qoder/transport/default-transport.ts#L394-L401)

生成分派

```text
    const inferenceRoute = this.resolveInferenceRoute(queueOwner?.run)
    const stream = this.modelTransport === 'legacy' ? streamQoderChat : streamModelServerChat
    yield* stream(options, model, chatCredentials, messages, {
      fetch: this.fetchImpl,
      logger: this.logger,
      region: this.region,
      inferenceRoute,
      reselectModelPool,
```

#### 缺口

- 无同一账号的调用回执与账单。
  **影响**：无法推算订阅是否覆盖每次检索。
  **进一步探讨**：仅在获准测试环境用公开查询比对服务方记录。

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)
