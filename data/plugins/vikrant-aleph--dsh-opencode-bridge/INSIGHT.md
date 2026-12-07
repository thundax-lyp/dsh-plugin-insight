# OpenCode Bridge

[返回分类](../../views/categories/INFRASTRUCTURE.md) · [返回首页](../../../README.md)

源码版本：[1adc981](https://github.com/Vikrant-Aleph/dsh-opencode-bridge/tree/1adc9819dbc1cd3692eb81502c8fb8eba717381a)

<!-- BEGIN META -->
[![GitHub ★ 37](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=37&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/Vikrant-Aleph/dsh-opencode-bridge) [![npm 30d 6,911](https://img.shields.io/static/v1?label=npm+30d&message=6%2C911&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-opencode-bridge) [![最新发布 2026-12-03](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-03&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-opencode-bridge)
<!-- END META -->

> **功能**：在 DSH 注册模型适配器与动态目录，刷新失败时保留上次的模型列表。

> **亮点**：[Q01](#research-q01) 将模型发现接入 DSH，并在目录刷新失败时保留旧列表。

> **主要限制**：[Q02](#research-q02) 目录存在与实际推理成功分别核对，第三方服务及许可有关键不确定性。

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
  - [Q01 · DSH 里的模型列表如何接入？](#detail-section-11)
  - [Q02 · 目录失败时界面还可能显示什么？](#detail-section-12)
  - [Q03 · 为什么授权及第三方数据范围属于采用前置判断？](#detail-section-13)
  - [Q04 · 什么改进能使目录与实际可用状态更容易核对？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：维护已授权模型的 DSH 提供者配置。

在 DSH 内为已授权的模型服务人工配置模型和能力。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
|---|---|---|
| 目录 | 发现模型和能力字段 | 只提供名称与声明 |
| 失败缓存 | 上游暂不可用保留陈旧目录 | 需显示新鲜度 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
|---|---|---|---|
| 兼容 DSH 的 llm 服务 | 必要 | 注册模型与发现 | 保留现有模型 |
| 已批准第三方关系 | 实际使用必要 | 确认许可与数据处理 | 只做本地模拟验证 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
|---|---|---|
| 看目录 | 维护者核对模型和成功更新时间 | 过期则检视日志 |
| 验证 | 使用获许可的服务核对推理回执 | 失败时保留既有提供者 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
|---|---|---|---|
| 初次 | 隔离的宿主配置 | 核对上游许可 | 当前不可证 |
| 持续 | 第三方请求费用随服务变动 | 复核数据和可用性 | 无实测 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
|---|---|---|
| 模型发现 | 动态目录和失败保留 | 已授权推理稳定性 |

> **思考**：[Q02](#research-q02) 目录存在与实际推理成功分别核对，第三方服务及许可有关键不确定性。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01) 将模型发现接入 DSH，并在目录刷新失败时保留旧列表。

[Q02](#research-q02) 从旧缓存显示无法推断推理成功。

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q02](#research-q02) 目录存在与实际推理成功分别核对，第三方服务及许可有关键不确定性。

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q04](#research-q04) 先在不联网的模拟目录验证新鲜度，再依据已批准提供者进行对照。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定实现支持目录与缓存。真实调用兼容性、授权和费用均未核验。

- 已检查：作者 README、包清单、源码路径 README.md、cordis.patch.yml、package.json、src/catalog.ts、src/index.ts 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定根包 v1.3.1 的宿主注册、目录缓存和公开数据边界。仅作代码阅读，不连接第三方或分析模拟客户端的实现细节。
- 下一步：区分适配器加载、目录新鲜度、推理回执及用户侧恢复。

**分析版本**

- **仓库**：[Vikrant-Aleph/dsh-opencode-bridge](https://github.com/Vikrant-Aleph/dsh-opencode-bridge)
- **版本号**：1.3.1（[固定提交 1adc981](https://github.com/Vikrant-Aleph/dsh-opencode-bridge/tree/1adc9819dbc1cd3692eb81502c8fb8eba717381a)）
- **版本日期**：2026-12-03（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q04](#research-q04) 用独立显示目录新鲜度及推理回执验证能否缩短排障。

区分适配器加载、目录新鲜度、推理回执及用户侧恢复。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 84 | 5451 | — | — | 136029 |
| .mjs | source | 12 | 1071 | 920 | 86 | — |
| .js | source | 1 | 855 | 782 | 45 | — |
| .mjs | example | 1 | 50 | 47 | 2 | — |
| .ts | source | 23 | 5384 | 4168 | 918 | — |
| .mjs | test | 64 | 8363 | 7595 | 459 | — |

</details>

**活跃度**

[![Issue 未关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/Vikrant-Aleph/dsh-opencode-bridge/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 2](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=2&color=737b86&logo=github)](https://github.com/Vikrant-Aleph/dsh-opencode-bridge/issues?q=is%3Aissue+created%3A2026-11-07T02%3A09%3A08.030Z..2026-12-07T02%3A09%3A08.030Z) [![近30天关闭 2](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=2&color=737b86&logo=github)](https://github.com/Vikrant-Aleph/dsh-opencode-bridge/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-07T02%3A09%3A08.030Z..2026-12-07T02%3A09%3A08.030Z)



统计日期：2026-12-07。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：在已授权的模型服务集成中，怎样分开核实 DSH 中可见的模型目录、实际请求可用性和第三方处理范围？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · DSH 里的模型列表如何接入？

**研究主题**：场景与需求、功能与机制、贡献与相对优势

#### 完整回答

插件先注册适配器，再在宿主支持的情况下注册可配置提供者和模型发现。发现回调读取目录，映射模型名、上下文和最大输出标识。对于已经授权的公共样例，可以从界面看到发现结果后单独确认推理是否在预期服务进行。和把模型 ID 手填到 DSH 相比，目录提供名称及声明能力的更新入口。

#### 证据与依据

**依据 1 · 源码核查**：[src/index.ts:332-365](https://github.com/Vikrant-Aleph/dsh-opencode-bridge/blob/1adc9819dbc1cd3692eb81502c8fb8eba717381a/src/index.ts#L332-L365)

区分适配器、宿主配置和模型发现。

<details>
<summary>查看原文（34行）</summary>

```text
  try {
    registration = ctx.llm.registerAdapter(providers, adapter)
    logger.info('plugin', 'LLM adapter registered', { providers: config.providers.join(',') })
  } catch (error) {
    logger.error('plugin', 'failed to register LLM adapter', { error: String(error) })
    return
  }

  if (typeof ctx.llm.registerConfigurableProviders === 'function') {
    try {
      ctx.llm.registerConfigurableProviders(
        (config.providers.length ? config.providers : ['opencode-bridge']).map((provider) => ({
          provider,
          displayName: 'OpenCode Bridge',
          settingsNs: 'opencode-bridge',
          settingsPath: [] as string[],
        })),
      )
    } catch (error) {
      logger.warn('plugin', 'registerConfigurableProviders note', { error: String(error) })
    }
  }

  if (typeof ctx.llm.registerModelDiscovery === 'function') {
    try {
      ctx.llm.registerModelDiscovery('opencode-bridge', async (_request, signal): Promise<readonly LlmDiscoveredModel[]> => {
        const models = await catalog.list(signal)
        return models.map((model) => ({
          id: model.id,
          name: model.name,
          ...(model.contextWindow ? { contextWindow: model.contextWindow } : {}),
          ...(model.maxOutputTokens ? { maxTokens: model.maxOutputTokens } : {}),
        }))
      })
```

</details>

#### 缺口

- 没有验证已授权宿主。
  **影响**：可见模型不代表已发起或完成推理。
  **进一步探讨**：核对宿主注册返回值和独立的服务回执。

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 目录失败时界面还可能显示什么？

**研究主题**：工程质量与复用、缺陷与关键质疑

#### 完整回答

刷新开始前可加载本地目录，共享当前刷新请求，超时用错误路径结束。服务失败时保留上次的模型列表并记录失败，读者单看模型名字无法辨识新鲜度。适配器发现设置和推理状态需分别确认。比较冷启动无缓存和有缓存时，团队应检查失败反馈并保留之前的授权模型。

#### 证据与依据

**依据 1 · 源码核查**：[src/catalog.ts:119-146](https://github.com/Vikrant-Aleph/dsh-opencode-bridge/blob/1adc9819dbc1cd3692eb81502c8fb8eba717381a/src/catalog.ts#L119-L146)

加载目录、共享刷新、保存时间和结果。

<details>
<summary>查看原文（28行）</summary>

```text
  private async update(force: boolean, signal?: AbortSignal): Promise<readonly FreeModel[]> {
    signal?.throwIfAborted()
    if (this.disposed) throw disposedError()
    this.loadLocal()
    if (!this.inFlight) {
      const controller = new AbortController()
      this.requestAbort = controller
      const timeout = setTimeout(() => controller.abort(new DOMException('Model catalog refresh timed out', 'TimeoutError')), this.fetchTimeoutMs)
      timeout.unref?.()
      const task = (async () => {
        try {
          const next = await waitFor(this.fetchModels(controller.signal, force ? undefined : this.etag), controller.signal)
          controller.signal.throwIfAborted()
          if (this.disposed) throw disposedError()
          const changed = next !== undefined && (this.registry === undefined || JSON.stringify(next.models) !== JSON.stringify(this.models))
          if (next) {
            if (changed) this.models = Object.freeze(next.models)
            this.registry = next.registry
            this.etag = next.etag
          }
          this.fetchedAt = Date.now()
          this.retryAt = 0
          // A successful explicit refresh does not revoke the server's wait for automatic requests.
          this.persist()
          this.logger.info('catalog', 'ready', { freeModels: this.models.length, changed, ids: this.models.map(model => model.id).join(',') })
          if (changed) this.notify()
          return this.models
        } catch (error) {
```

</details>

**依据 2 · 源码核查**：[src/catalog.ts:146-168](https://github.com/Vikrant-Aleph/dsh-opencode-bridge/blob/1adc9819dbc1cd3692eb81502c8fb8eba717381a/src/catalog.ts#L146-L168)

失败保持缓存并清理正在刷新的任务。

<details>
<summary>查看原文（23行）</summary>

```text
        } catch (error) {
          if (this.disposed) throw disposedError()
          controller.abort()
          const now = Date.now()
          this.retryAt = now + FAILURE_RETRY_MS
          const wait = (error as CatalogHttpError)?.retryAfter
          if (typeof wait === 'number' && Number.isFinite(wait) && wait > 0) {
            this.serverRetryAt = Math.max(this.serverRetryAt, Math.min(Number.MAX_SAFE_INTEGER, now + wait))
          }
          this.logger.warn('catalog', 'refresh failed; keeping cached models', {
            error: error instanceof Error ? error.message : 'catalog source unavailable', cached: this.models.length,
          })
          return this.models
        } finally {
          clearTimeout(timeout)
          if (this.requestAbort === controller) this.requestAbort = undefined
        }
      })()
      this.inFlight = task
      // Attach both branches immediately; disposal rejection must not become unhandled.
      task.then(() => { if (this.inFlight === task) this.inFlight = undefined }, () => { if (this.inFlight === task) this.inFlight = undefined })
    }
    return waitFor(this.inFlight, signal)
```

</details>

#### 缺口

- 未测目录超时或过期选项对界面的提示。
  **影响**：不能推断用户能及时区分缓存和在线。
  **进一步探讨**：以无网络本地模拟目录验证状态。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 为什么授权及第三方数据范围属于采用前置判断？

**研究主题**：依赖、兼容与流程、效果与总成本

#### 完整回答

作者把项目标为非官方，并说明请求将发送第三方；公开说明中的客户端身份模拟带来授权与可持续性问题。源码有效接入不代表上游允许。应由使用方在采用前确认官方允许的集成与适当的数据范围。费用、可用模型及请求成功率无法凭固定快照测量，测试填充材料只适合已确认的服务条件。

#### 证据与依据

**依据 1 · 作者声明**：[README.md:160-164](https://github.com/Vikrant-Aleph/dsh-opencode-bridge/blob/1adc9819dbc1cd3692eb81502c8fb8eba717381a/README.md#L160-L164)

维护者声明非官方、第三方处理和附件边界。

```text
## 重要说明

- **非官方项目。** 与 OpenCode、DeepSeek 均无隶属关系。上游协议、模型与免费额度都可能变化，不保证持续可用。
- **第三方处理。** 模型请求会发送到 OpenCode 的服务；配置代理后会经过你的代理。请勿发送你不愿交给这些第三方的内容。
- **附件。** 图片输入取决于每个模型声明支持的能力。DSH 负责准备请求版本并执行图片预算与卸载决策；普通文件以文本句柄表示。图片字节与 data URL 不会写入诊断日志。
```

**依据 2 · 源码核查**：[src/catalog.ts:146-158](https://github.com/Vikrant-Aleph/dsh-opencode-bridge/blob/1adc9819dbc1cd3692eb81502c8fb8eba717381a/src/catalog.ts#L146-L158)

具体目录上游失败路径。

<details>
<summary>查看原文（13行）</summary>

```text
        } catch (error) {
          if (this.disposed) throw disposedError()
          controller.abort()
          const now = Date.now()
          this.retryAt = now + FAILURE_RETRY_MS
          const wait = (error as CatalogHttpError)?.retryAfter
          if (typeof wait === 'number' && Number.isFinite(wait) && wait > 0) {
            this.serverRetryAt = Math.max(this.serverRetryAt, Math.min(Number.MAX_SAFE_INTEGER, now + wait))
          }
          this.logger.warn('catalog', 'refresh failed; keeping cached models', {
            error: error instanceof Error ? error.message : 'catalog source unavailable', cached: this.models.length,
          })
          return this.models
```

</details>

#### 缺口

- 没有上游授权或服务质量证据。
  **影响**：不能评级为可用于真实工作负载的固有依赖。
  **进一步探讨**：用提供者批准的集成与合成数据验收必要能力。

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 什么改进能使目录与实际可用状态更容易核对？

**研究主题**：采用判断、新假设与验证

#### 完整回答

可信的目录体验需区分缓存年龄、最近刷新结果和一次经授权请求的回执。先用本地模拟关闭目录后观察会话显示，另用审批过的服务对照。缺明确授权就保留用户现有提供者。关键假设是三种状态显式区分会减少维护者对上游故障的排查时间。

#### 证据与依据

**依据 1 · 源码核查**：[src/catalog.ts:130-158](https://github.com/Vikrant-Aleph/dsh-opencode-bridge/blob/1adc9819dbc1cd3692eb81502c8fb8eba717381a/src/catalog.ts#L130-L158)

已有更新时间与保留缓存的数据基础。

<details>
<summary>查看原文（29行）</summary>

```text
          const next = await waitFor(this.fetchModels(controller.signal, force ? undefined : this.etag), controller.signal)
          controller.signal.throwIfAborted()
          if (this.disposed) throw disposedError()
          const changed = next !== undefined && (this.registry === undefined || JSON.stringify(next.models) !== JSON.stringify(this.models))
          if (next) {
            if (changed) this.models = Object.freeze(next.models)
            this.registry = next.registry
            this.etag = next.etag
          }
          this.fetchedAt = Date.now()
          this.retryAt = 0
          // A successful explicit refresh does not revoke the server's wait for automatic requests.
          this.persist()
          this.logger.info('catalog', 'ready', { freeModels: this.models.length, changed, ids: this.models.map(model => model.id).join(',') })
          if (changed) this.notify()
          return this.models
        } catch (error) {
          if (this.disposed) throw disposedError()
          controller.abort()
          const now = Date.now()
          this.retryAt = now + FAILURE_RETRY_MS
          const wait = (error as CatalogHttpError)?.retryAfter
          if (typeof wait === 'number' && Number.isFinite(wait) && wait > 0) {
            this.serverRetryAt = Math.max(this.serverRetryAt, Math.min(Number.MAX_SAFE_INTEGER, now + wait))
          }
          this.logger.warn('catalog', 'refresh failed; keeping cached models', {
            error: error instanceof Error ? error.message : 'catalog source unavailable', cached: this.models.length,
          })
          return this.models
```

</details>

**依据 2 · 源码核查**：[src/index.ts:355-365](https://github.com/Vikrant-Aleph/dsh-opencode-bridge/blob/1adc9819dbc1cd3692eb81502c8fb8eba717381a/src/index.ts#L355-L365)

模型发现回调只映射目录字段。

<details>
<summary>查看原文（11行）</summary>

```text
  if (typeof ctx.llm.registerModelDiscovery === 'function') {
    try {
      ctx.llm.registerModelDiscovery('opencode-bridge', async (_request, signal): Promise<readonly LlmDiscoveredModel[]> => {
        const models = await catalog.list(signal)
        return models.map((model) => ({
          id: model.id,
          name: model.name,
          ...(model.contextWindow ? { contextWindow: model.contextWindow } : {}),
          ...(model.maxOutputTokens ? { maxTokens: model.maxOutputTokens } : {}),
        }))
      })
```

</details>

#### 缺口

- 没有排查耗时与实际回执。
  **影响**：不根据目录宣称推理稳定。
  **进一步探讨**：比较两种维护方式的诊断时间和错误定位。

[返回分类](../../views/categories/INFRASTRUCTURE.md) · [返回首页](../../../README.md)
