# OpenCode Go DSH 模型接入

[返回分类](../../views/categories/INFRASTRUCTURE.md) · [返回首页](../../../README.md)

源码版本：[9c241db](https://github.com/Duskriver/dsh-opencode-go/tree/9c241db57b8ef2d55bfd7506ee5e3fdee7f1f798)

<!-- BEGIN META -->
[![GitHub ★ 389](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=389&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/Duskriver/dsh-opencode-go) [![npm 30d 15,569](https://img.shields.io/static/v1?label=npm+30d&message=15%2C569&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-opencode-go) [![最新发布 2026-11-30](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-30&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-opencode-go)
<!-- END META -->

> **功能**：将 Go 和明确启用的 Free 模型注册给 DSH，并显示可取得的控制台历史。

> **亮点**：把模型选择和历史查询接到同一宿主。新版把历史核算来源换成控制台导出。[Q01](#research-q01) [Q03](#research-q03)

> **主要限制**：提供方授权、输出状态和历史费用分别需要核实。[Q02](#research-q02)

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
  - [Q01 · 双模型目录给已授权用户改变什么？](#detail-section-11)
  - [Q02 · 重试与原有授权边界怎样影响验收？](#detail-section-12)
  - [Q03 · 新版费用看板从哪里取数，能证明什么？](#detail-section-13)
  - [Q04 · 怎样低成本核对模型接入及退出？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：有合法访问权限并要从同一宿主选择模型及核对账务的团队。

在原应用调用模型，单独查控制台费用。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 适配器 | 从宿主选择已允许模型 | 受提供方配置约束 |
| 账务历史 | 读取支持网关历史 | 费用以实际账单为准 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| DSH 与 Node | 必需 | 安装模型适配器 | 回原提供方 |
| 授权账号 | 相应通路必需 | 使用模型和历史 | 无权限停止 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 选择 | 审核一个授权通路 | 模型显示且可调用 |
| 核对 | 查输出和历史用量 | 能辨识账务覆盖 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次 | 实际模型调用 | 设置与复核 | 依赖许可和版本 |
| 持续 | 以提供方账单为准 | 处理缺价和延迟 | 未实测 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 模型选择 | 两路线接宿主 | 现场覆盖未知 |
| 账务 | 准确整数历史 | 延迟和完整性未知 |

> **思考**：提供方授权、输出状态和历史费用分别需要核实。[Q02](#research-q02)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：把模型选择和历史查询接到同一宿主。新版把历史核算来源换成控制台导出。[Q01](#research-q01) [Q03](#research-q03)

两路注册生命周期和远程历史的输入验证分开。

<a id="detail-section-5"></a>

### 1.4 主要限制

提供方授权、输出状态和历史费用分别需要核实。[Q02](#research-q02)

<a id="detail-section-6"></a>

### 1.5 使用建议

已有授权时用普通会话验证单一路径，异常先回原上游入口。[Q04](#research-q04)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

只检查固定源码，未连接上游或读取任何账号材料。

- 已检查：作者 README、包清单、源码路径 src/index.ts、src/catalog.ts、src/adapter.ts、src/analytics.ts、package.json 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：接入与可观测边界。
- 下一步：比对一次普通授权请求和提供方账务。

**分析版本**

- **仓库**：[Duskriver/dsh-opencode-go](https://github.com/Duskriver/dsh-opencode-go)
- **版本号**：0.5.3（[固定提交 9c241db](https://github.com/Duskriver/dsh-opencode-go/tree/9c241db57b8ef2d55bfd7506ee5e3fdee7f1f798)）
- **版本日期**：2026-11-30（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

核对单一合法配置下的输出、取消和费用，可验证是否节省排障时间。[Q04](#research-q04)

比对一次普通授权请求和提供方账务。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 13 | 1792 | — | — | 35931 |
| .js | source | 10 | 57290 | 52419 | 4904 | — |
| .mjs | source | 8 | 781 | 603 | 142 | — |
| .ts | source | 32 | 11118 | 9041 | 1392 | — |
| .tsx | source | 14 | 5329 | 4647 | 550 | — |
| .tsx | test | 11 | 7772 | 6787 | 425 | — |
| .ts | test | 25 | 9253 | 8363 | 401 | — |
| .mjs | test | 1 | 11 | 10 | 1 | — |

</details>

**活跃度**

[![Issue 未关闭 4](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=4&color=737b86&logo=github)](https://github.com/Duskriver/dsh-opencode-go/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 38](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=38&color=737b86&logo=github)](https://github.com/Duskriver/dsh-opencode-go/issues?q=is%3Aissue+created%3A2026-11-02T03%3A14%3A18.784Z..2026-12-02T03%3A14%3A18.784Z) [![近30天关闭 41](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=41&color=737b86&logo=github)](https://github.com/Duskriver/dsh-opencode-go/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-02T03%3A14%3A18.784Z..2026-12-02T03%3A14%3A18.784Z)



统计日期：2026-12-02。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：复核 OpenCode Go 固定接入的两路模型、拒绝状态与历史账务迁移。

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 双模型目录给已授权用户改变什么？

**研究主题**：场景与需求、贡献与相对优势、功能与机制

#### 完整回答

使用现有授权的团队可从 DSH 模型选择器使用 Go，另有明确启用的 Free 入口。宿主针对两个选择项分别注册和撤销。固定目录会筛聊天模型、判断免费标志、纳入版本与模态，缺价明确标记，工具和请求使用统一归一后的能力。比改通用 URL 和手查目录方便，但价格、服务覆盖和权限须按服务实际规则核。

#### 证据与依据

**依据 1 · 源码核查**：[src/index.ts:253-274](https://github.com/Duskriver/dsh-opencode-go/blob/9c241db57b8ef2d55bfd7506ee5e3fdee7f1f798/src/index.ts#L253-L274)

两路挂载与撤销。

<details>
<summary>查看原文（22行）</summary>

```text
   * Serve the Go route only when a usable key exists; serve Free only when the
   * user opted in with {@link OpencodeGoConfig.freeEnabled}. `enabled` remains
   * the master switch for both.
   */
  const applyRoute = (configured: boolean): void => {
    for (const source of ['go', 'free'] as const) {
      const id = source === 'go' ? PROVIDER_ID : FREE_PROVIDER_ID
      const handle = source === 'go' ? registration : freeRegistration
      const active = current().enabled && (source === 'free' ? current().freeEnabled : configured)
      if (active && !handle) {
        try {
          const next = ctx.llm.registerAdapter([id], source === 'go' ? adapter : freeAdapter)
          if (source === 'go') registration = next
          else freeRegistration = next
          ctx.logger.info(`llm-opencode-go: route "${id}" registered as ${source === 'go' ? DISPLAY_NAME : FREE_DISPLAY_NAME}`)
        } catch (error) { ctx.logger.error(`llm-opencode-go: not registering the "${id}" route (${String(error)})`) }
      } else if (!active && handle) {
        handle()
        if (source === 'go') registration = undefined
        else freeRegistration = undefined
      }
    }
```

</details>

**依据 2 · 源码核查**：[src/catalog.ts:367-389](https://github.com/Duskriver/dsh-opencode-go/blob/9c241db57b8ef2d55bfd7506ee5e3fdee7f1f798/src/catalog.ts#L367-L389)

目录条件和缺价标记。

<details>
<summary>查看原文（23行）</summary>

```text
export function readModelDirectory(body: unknown, baseURL: string, source: ModelSource = 'go'): ModelDirectory {
  const models = new Map<string, Model<Api>>(), details = new Map<string, ModelDetails>(), errors = new Map<string, string>()
  let warning: string | undefined
  for (const data of listingRows(body, value => { warning = value })) {
    if (data.type !== 'chat') continue
    const id = data.id as string, pricing = readModelCost(data.cost)
    if (source === 'free' && !pricing?.free) continue
    if (details.has(id)) continue
    const input = normalizeInputModalities(record(data.modalities).input)
    const goMonthlyUsage = source === 'go' ? parseGoMonthlyUsage(record(data.go).monthly_usage) : undefined
    details.set(id, { deprecated: data.status === 'deprecated' || data.deprecated === true,
      ...validReleaseDate(data.release_date) ? { releaseDate: data.release_date } : {},
      ...input === undefined ? {} : { inputModalities: input },
      ...pricing === undefined ? { costKnown: false } : {},
      ...goMonthlyUsage === undefined ? {} : { goMonthlyUsage },
      ...pricing?.multipliers?.length ? { pricingMultipliers: pricing.multipliers } : {},
    })
    try {
      const declaration = record(data.api)
      const selected = Object.keys(declaration).find(key => Object.hasOwn(PROTOCOLS, key) && object(declaration[key])) as keyof typeof PROTOCOLS | undefined
      if (!selected) throw new Error('missing or unsupported model protocol')
      const api = PROTOCOLS[selected], endpoint = record(declaration[selected])
      const modelCapabilities = record(data.capabilities), endpointCapabilities = record(endpoint.capabilities)
```

</details>

#### 缺口

- 现场模型目录和访问资格未验证
  **影响**：目录可见仍可能没有模型使用资格
  **进一步探讨**：使用授权账号核对宿主模型标签、提供方目录和成功请求

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 重试与原有授权边界怎样影响验收？

**研究主题**：功能与机制、缺陷与关键质疑、依赖、兼容与流程

#### 完整回答

调用须先校验设置并解析宿主授权。适配器会考虑是否已经输出、是否已有用量和请求是否取消，再判断故障可否恢复。新版增加拒绝状态记忆，宿主会话移除时清理会话关联。配额和鉴权由上游决定，应按权利范围使用。测试应观察本来不该重放的已有输出是否保持单一响应，并让取消优先。

#### 证据与依据

**依据 1 · 源码核查**：[src/index.ts:109-116](https://github.com/Duskriver/dsh-opencode-go/blob/9c241db57b8ef2d55bfd7506ee5e3fdee7f1f798/src/index.ts#L109-L116)

安装及写入验证。

```text
export function apply(ctx: Context, raw?: OpencodeGoConfig | LiveConfig): void {
  const config = raw && typeof raw.enabled === 'object' ? raw as LiveConfig : Config(raw)
  const entry = readConfig(config)
  // Self-contained misconfiguration fails at load; a bad stored value instead
  // refuses the write through the section's validate hook.
  validateGoConfig(entry)
  const current = (): OpencodeGoConfig => readConfig(config)

```

**依据 2 · 源码核查**：[src/index.ts:136-138](https://github.com/Duskriver/dsh-opencode-go/blob/9c241db57b8ef2d55bfd7506ee5e3fdee7f1f798/src/index.ts#L136-L138)

宿主 remote 与会话清理。

```text
  registerGoRemotes(ctx)
  const accountManager = new GoAccountManager(current, ctx.logger)
  ctx.on('api-session/removed', sessionId => accountManager.removeSession(String(sessionId)))
```

**依据 3 · 源码核查**：[src/adapter.ts:869-873](https://github.com/Duskriver/dsh-opencode-go/blob/9c241db57b8ef2d55bfd7506ee5e3fdee7f1f798/src/adapter.ts#L869-L873)

恢复判定显式接收输出、用量与取消字段。

```text
      let usage: Extract<StreamChunk, { type: 'usage' }> | undefined
      let retry = false
      const retryFailure = async (failure: { code: string; providerRetryAfterMs?: number } | undefined): Promise<boolean> => {
        const reason = accountFallback({ failure, emitted, totalTokens: usage?.usage.totalTokens ?? 0,
          aborted: options.signal?.aborted === true, hasNext: snapshot.config.autoSwitch === true || this.source === 'free' })
```

**依据 4 · 源码核查**：[src/adapter.ts:874-878](https://github.com/Duskriver/dsh-opencode-go/blob/9c241db57b8ef2d55bfd7506ee5e3fdee7f1f798/src/adapter.ts#L874-L878)

收到提供方拒绝且尚无输出或用量时记录拒绝状态，已取消或授权已变化时不记当前状态。

```text
        const rejectionTtlMs = failure ? gatewayKeyRejectionTtlMs(failure) : undefined
        if (!emitted && !options.signal?.aborted && !usage?.usage.totalTokens && rejectionTtlMs !== undefined
          && credentialVersion === (this.credentialVersions.get(ref) ?? 0)) {
          const rejectionReason = failure?.code === 'RATE_LIMIT' ? 'rate-limit' : failure?.code === 'QUOTA' ? 'quota' : 'credential'
          this.rememberRejectedKey(ref, gateway, rejectionTtlMs, rejectionReason)
```

#### 缺口

- 取消和上游拒绝后的行为未实测
  **影响**：已有输出若被重放可能出现重复；取消也可能等待网络收尾
  **进一步探讨**：用普通请求的受控失败响应观察取消桶、请求次数和是否再产生输出

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 新版费用看板从哪里取数，能证明什么？

**研究主题**：工程质量与复用、效果与总成本、缺陷与关键质疑

#### 完整回答

上次报告的依据是扫描本地会话并按目录价格估算。这次固定接线改为官方控制台历史出口，非支持网关拒绝此查询，网络或账号更换可取消对应数据。CSV 汇总以准确整数账务字段为基准，展示的小数文本不参与计算。应解释数据日期、覆盖账号、提供方和渠道，不能从历史金额推算任意请求立即入账或其他网关的费用。

#### 证据与依据

**依据 1 · 源码核查**：[src/analytics.ts:111-137](https://github.com/Duskriver/dsh-opencode-go/blob/9c241db57b8ef2d55bfd7506ee5e3fdee7f1f798/src/analytics.ts#L111-L137)

读固定列、拒绝缺必需列、按整数金额汇总。

<details>
<summary>查看原文（27行）</summary>

```text
function parseCsv(csv: string): ParsedCsv {
  const [header, ...records] = csvRecords(csv)
  if (!header || header.length !== CSV_COLUMNS.length || new Set(header).size !== header.length
    || CSV_COLUMNS.some(column => !header.includes(column))) return invalidCsv()
  const columns = Object.fromEntries(header.map((column, index) => [column, index]))
  const rows = records.map(fields => {
    // Trailing gateway-only columns cannot be addressed by the official header;
    // align the row to the header instead of failing the export. A row shorter
    // than the header is still fatal: its required totals would silently shrink.
    const aligned = fields.length > header.length ? fields.slice(0, header.length) : fields
    if (aligned.length !== header.length) return invalidCsv()
    const get = (column: typeof CSV_COLUMNS[number]): string => aligned[columns[column]]
    const day = get('day'), provider = get('provider'), model = get('model')
    if (!validReleaseDate(day) || !provider.trim() || !model.trim() || provider.length > 1024 || model.length > 1024
      || /[\u0000-\u001f\u007f]/.test(provider + model)) return invalidCsv()
    const totals: BigTotals = {
      requests: exactInteger(get('requests')), inputTokens: exactInteger(get('input_tokens')),
      outputTokens: exactInteger(get('output_tokens')), cacheReadTokens: exactInteger(get('cache_read_tokens')),
      cacheWrite5mTokens: exactInteger(get('cache_write_5m_tokens')), cacheWrite1hTokens: exactInteger(get('cache_write_1h_tokens')),
      cacheWriteTokens: 0n, tokens: 0n, costMicroCents: exactInteger(get('cost_micro_cents')),
    }
    totals.cacheWriteTokens = totals.cacheWrite5mTokens + totals.cacheWrite1hTokens
    totals.tokens = totals.inputTokens + totals.outputTokens + totals.cacheReadTokens + totals.cacheWriteTokens
    // cost_usd is display-only precision: the billed amount is the exact
    // cost_micro_cents integer above. Its formatting varies by export, so never
    // reject an otherwise usable history over it.
    return { fields: aligned, day, provider, model, totals }
```

</details>

**依据 2 · 源码核查**：[src/analytics.ts:247-262](https://github.com/Duskriver/dsh-opencode-go/blob/9c241db57b8ef2d55bfd7506ee5e3fdee7f1f798/src/analytics.ts#L247-L262)

历史查询限定支持网关，网络改变时重试。

<details>
<summary>查看原文（16行）</summary>

```text
      if (url.origin !== CONSOLE_ORIGIN || url.username || url.password || url.search || url.hash) throw new Error()
      baseURL = url.href
    } catch {
      throw this.failure('unsupported-gateway', 'Official usage history is only available with the official OpenCode gateway', false)
    }
    let proxyURL: string
    try { proxyURL = assertProxyURL(this.options.proxyURL?.()) }
    catch { throw this.failure('invalid-proxy', 'The OpenCode proxy address is invalid', false) }
    return { baseURL, proxyURL }
  }

  private assertCurrentNetwork(identity: Pick<Identity, 'baseURL' | 'proxyURL' | 'source'>): void {
    const current = this.network()
    if (current.baseURL !== identity.baseURL || current.proxyURL !== identity.proxyURL) {
      throw this.failure('network', 'The OpenCode connection changed; retry the usage history request', true, identity.source, false)
    }
```

</details>

**依据 3 · 源码核查**：[src/analytics.ts:366-370](https://github.com/Duskriver/dsh-opencode-go/blob/9c241db57b8ef2d55bfd7506ee5e3fdee7f1f798/src/analytics.ts#L366-L370)

读取外部历史出口。

```text
  private async fetchDataset(identity: Identity, period: Exclude<AnalyticsRange, 'today'>, now: number, caller: AbortSignal): Promise<Dataset> {
    const signal = AbortSignal.any([caller, AbortSignal.timeout(REQUEST_TIMEOUT_MS)])
    const url = CONSOLE_ORIGIN + '/console/api/v2/usage/export?range=' + period
    const fetcher = this.options.fetch ?? this.transport.forProxy(identity.proxyURL) ?? globalThis.fetch
    let response: Response | undefined
```

#### 缺口

- 账务口径、到账延迟与现场网络未验证
  **影响**：历史出口可能省略渠道、账号或刚发生的费用
  **进一步探讨**：用单一授权账号按 UTC 日期及相同渠道核对控制台 CSV 与实际费用记录

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 怎样低成本核对模型接入及退出？

**研究主题**：采用判断、效果与总成本、新假设与验证

#### 完整回答

用已有授权的单一配置发送普通请求，记录选中的模型路径、回复是否完整和控制台能否找到同日期的使用。比较原生入口和现在 DSH 的成功率与回执耗时，停止测试时撤回试用适配器登记并核原有供应商仍可用。若额度或账务语义不符，暂停自动选择，交回提供方确认。

#### 证据与依据

**依据 1 · 源码核查**：[package.json:16-20](https://github.com/Duskriver/dsh-opencode-go/blob/9c241db57b8ef2d55bfd7506ee5e3fdee7f1f798/package.json#L16-L20)

声明 Node 与宿主前提。

```text
  "engines": {
    "node": "^22.19.0 || >=24.0.0",
    "dsh": ">=0.2.1-rc.5"
  },
  "main": "./lib/index.js",
```

**依据 2 · 源码核查**：[src/index.ts:398-408](https://github.com/Duskriver/dsh-opencode-go/blob/9c241db57b8ef2d55bfd7506ee5e3fdee7f1f798/src/index.ts#L398-L408)

卸载撤销路由并释放各自资源。

<details>
<summary>查看原文（11行）</summary>

```text
  ctx.effect(() => () => {
    registration?.()
    registration = undefined
    freeRegistration?.()
    freeRegistration = undefined
    undiscover()
    // Adapters own their per-route Free transports (Bun workers and SOCKS
    // tunnels); each dispose releases those. The shared ProxyTransport belongs
    // to the Host effect registered above, and the adapters know not to
    // dispose an injected transport.
    return Promise.all([adapter.dispose(), freeAdapter.dispose()]).then(() => {})
```

</details>

**依据 3 · 源码核查**：[src/analytics.ts:258-262](https://github.com/Duskriver/dsh-opencode-go/blob/9c241db57b8ef2d55bfd7506ee5e3fdee7f1f798/src/analytics.ts#L258-L262)

网络切换会标记旧历史请求不可继续。

```text
  private assertCurrentNetwork(identity: Pick<Identity, 'baseURL' | 'proxyURL' | 'source'>): void {
    const current = this.network()
    if (current.baseURL !== identity.baseURL || current.proxyURL !== identity.proxyURL) {
      throw this.failure('network', 'The OpenCode connection changed; retry the usage history request', true, identity.source, false)
    }
```

#### 缺口

- 真实宿主资源释放和账务对照未测
  **影响**：停止插件后可能仍有进行中的流或残留资源
  **进一步探讨**：记录卸载前后两类注册、会话完成状态与宿主可见资源，再验证原提供方可用

[返回分类](../../views/categories/INFRASTRUCTURE.md) · [返回首页](../../../README.md)
