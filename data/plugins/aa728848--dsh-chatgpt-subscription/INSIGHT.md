# DSH ChatGPT Subscription

[返回分类](../../views/categories/INFRASTRUCTURE.md) · [返回首页](../../../README.md)

源码版本：[ffc4c42](https://github.com/Aa728848/dsh-chatgpt-subscription/tree/ffc4c42c888a7d4b03ea9493f168a3973153ec23)

<!-- BEGIN META -->
[![GitHub ★ 114](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=114&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/Aa728848/dsh-chatgpt-subscription) [![npm 30d 31,777](https://img.shields.io/static/v1?label=npm+30d&message=31%2C777&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@eddyskywalker/dsh-chatgpt-subscription) [![最新发布 2026-12-09](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-09&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@eddyskywalker/dsh-chatgpt-subscription)
<!-- END META -->

> **功能**：在 DSH 中统一管理多种模型订阅和 API 线路，并提供账号池、进展更新、上下文管理和会话预设。

> **亮点**：两种 ChatGPT 线路各自维护账号、模型目录与失败处理，可以由同一界面切换。Codex 按已知套餐、未知用量和已有余额分层选路；API 线路在已产生流输出时停止自动换 Key。[Q01](#research-q01) [Q02](#research-q02)

> **主要限制**：界面上的启用、认证成功或剩余额度快照都不足以确认实际用量。已有余额可能用于后续请求，尤其需核对费用和上游服务的授权；账号退出仅处理对应本地对象。[Q02](#research-q02) [Q03](#research-q03) [Q04](#research-q04)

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
  - [Q01 · 同一设置页里的 Codex 订阅和 ChatGPT API 是否仍为不同的调用路径？](#detail-section-11)
  - [Q02 · Codex 在套餐耗尽、401 或 429 时如何选账号，是否可能使用付费余额？](#detail-section-12)
  - [Q03 · 凭据保存在哪里，退出单账号后还需要查什么？](#detail-section-13)
  - [Q04 · 新增和变更的第三方线路如何影响采用边界？](#detail-section-14)
  - [Q05 · 双水位与缓存感知机制如何改变压缩触发？](#detail-section-15)
  - [Q06 · 预设与进度增强何时加载，和常规供应商配置有什么区别？](#detail-section-16)
  - [Q07 · 怎样以一条线路测试采用价值和退路？](#detail-section-17)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：已有受支持服务账号的 DSH 用户可在一个设置页登记线路，在模型选择器切换模型，并检查账号和连接状态。

原提供商客户端管理各自的登录和使用记录，维护多条独立 DSH 适配器也可以分别保留设置。这里的增量是让单一设置入口管理代表性路径，同时将线路认证与请求逻辑保留在各实现中。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 独立订阅与 API 线路 | 在 DSH 内选择不同身份和模型 | 需相应授权与宿主适配器，各自计费 |
| Codex 账号分层 | 在合适候选间按套餐和已有余额选择 | 用量快照有时效，余额可能产生费用 |
| 统一订阅设置 | 管理各线路设置并刷新模型选择 | 依赖 Web 端插槽与宿主路由 |
| 状态与回合增强 | 记录进度并按缓存和窗口决定压缩时点 | 依赖选用的宿主事件和可用计量 |
| 会话预设同步 | 按任务复杂度启用相应协作流程 | 依赖宿主注册及所需运行服务 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| 匹配的 Node 和 DSH | 宿主必需 | 加载 Cordis 宿主及浏览器入口 | 核对清单和同版本发布件 |
| 适用的供应商授权与账户 | 对应线路必需 | 提供用户、模型和费用身份 | 选择器和连通不保证服务资格 |
| 系统密钥环或 DSH 凭据服务 | 保存账号必需 | 按显式选项保存凭据 | 后端不可时会报告错误 |
| 回合事件、预设与会话投影 | 对应增强使用 | 处理压缩、进展和监督流程 | 旧宿主按能力降级，具体路径应单独验证 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 准备 | 部署者核对发行版本、宿主与存储 | 兼容范围明确且存储可读写 |
| 加载 | 操作者进入订阅设置并选择一个已获授权的线路 | 对应身份出现，选择器能识别指定模型 |
| 使用 | 操作者在隔离会话运行非敏感对照任务 | 输出合格、身份与请求费用可核对 |
| 退出 | 操作者关闭试用线路、清理本地试用账号并核对上游授权 | 回到原线路后任务仍可完成 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次 | 已有订阅或 API 配额、宿主资源 | 核对版本、权限、存储与模型 | 无同条件配置时长 |
| 持续 | 用量按实际线路计费，已有余额可被用来继续 | 查看额度状态和失败原因 | 节省和总用量未知 |
| 失败恢复 | 重试、压缩或回原客户端都可能另耗用量 | 清理对应身份、复验版本与授权 | 无同条件的恢复耗时 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 统一线路管理 | 设置插槽与各模型适配器实际接线 | 重复任务节时多久 |
| Codex 容错 | 套餐与余额优先级及身份、冷却不同处理 | 真实计费和完成率 |
| 回合增强 | 双水位与缓存时点进入触发条件 | 压缩对任务质量和下游成本的影响 |

> **思考**：界面上的启用、认证成功或剩余额度快照都不足以确认实际用量。已有余额可能用于后续请求，尤其需核对费用和上游服务的授权；账号退出仅处理对应本地对象。[Q02](#research-q02) [Q03](#research-q03) [Q04](#research-q04)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：两种 ChatGPT 线路各自维护账号、模型目录与失败处理，可以由同一界面切换。Codex 按已知套餐、未知用量和已有余额分层选路；API 线路在已产生流输出时停止自动换 Key。[Q01](#research-q01) [Q02](#research-q02)

账号优先级只读内存额度快照，保持供应商侧用量获取与候选选择分离。模型列表和选路各有状态边界；API 流开始后停止跨账户换路，避免将半段输出拼到另一个服务端上下文。凭据后端失败时拒绝静默迁移，部署人员仍需验证适用宿主。[Q02](#research-q02) [Q03](#research-q03)

<a id="detail-section-5"></a>

### 1.4 主要限制

界面上的启用、认证成功或剩余额度快照都不足以确认实际用量。已有余额可能用于后续请求，尤其需核对费用和上游服务的授权；账号退出仅处理对应本地对象。[Q02](#research-q02) [Q03](#research-q03) [Q04](#research-q04)

<a id="detail-section-6"></a>

### 1.5 使用建议

建议已有授权的用户从隔离会话核查单线路和单账户，先验证身份、模型和失败反馈。身份、费用或退出任一项无法确认时，恢复原模型线路。[Q07](#research-q07)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定源码支持统一入口和代表性线路的选路机制。账单影响、跨宿主适配与工作流收益仍待验证，费用提示是后续设计假设。

- 已检查：作者 README、包清单、源码路径 README.md、cordis.patch.yml、src/client/index.tsx、src/index.ts、src/host/providers/chatgpt-api/adapter.ts、src/host/providers/codex-chatgpt/usage-service.ts、src/host/providers/codex-chatgpt/codex-account-pool.ts、src/host/providers/codex-chatgpt/responses-client.ts、package.json、src/host/common/pool-storage.ts、src/host/providers/codex-chatgpt/oauth-service.ts、src/host/providers/codearts/login.ts、src/host/providers/codearts/adapter.ts、docs/CHANGELOG.md、src/host/providers/workbuddy/adapter.ts、src/host/runtime/compaction-gate.ts、presets/direct/agent.cordis.yml、presets/dispatch/agent.cordis.yml、presets/explore/agent.cordis.yml、src/entries/supervisor.ts、presets/reverse/agent.cordis.yml、src/entries/progress-updates.ts、docs/supervisor-preset.md 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定提交下复核根包、代表性线路和选定的运行时路径。源码未验证全部服务协议、发布件与构建产物一致性、供应商授权或真实运行效果。
- 下一步：在受支持宿主上用已获授权的测试账户对照同一任务，记录模型身份、实际账单、错误与退出；再以单独长会话比较增强开启前后的用量和产物质量。

**分析版本**

- **仓库**：[Aa728848/dsh-chatgpt-subscription](https://github.com/Aa728848/dsh-chatgpt-subscription)
- **版本号**：1.27.1（[固定提交 ffc4c42](https://github.com/Aa728848/dsh-chatgpt-subscription/tree/ffc4c42c888a7d4b03ea9493f168a3973153ec23)）
- **版本日期**：2026-12-10（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

把实际线路、账户费用分层及读数时效一起展示，可能降低订阅与 API 的误选。用同一低额度任务比较选错率和实际账单，若仍误选或显示与账单长期不一致，则不能用这种提示推断费用风险降低。[Q07](#research-q07)

在受支持宿主上用已获授权的测试账户对照同一任务，记录模型身份、实际账单、错误与退出；再以单独长会话比较增强开启前后的用量和产物质量。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 107 | 20372 | — | — | 480152 |
| .mjs | source | 2 | 342 | 299 | 6 | — |
| .ts | source | 931 | 232016 | 188332 | 27109 | — |
| .tsx | source | 107 | 23726 | 21100 | 1219 | — |
| .tsx | test | 75 | 18240 | 15547 | 1042 | — |
| .ts | test | 549 | 168771 | 145453 | 9308 | — |
| .mjs | example | 1 | 112 | 101 | 0 | — |
| .js | source | 1 | 1006 | 857 | 40 | — |

</details>

**活跃度**

[![Issue 未关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/Aa728848/dsh-chatgpt-subscription/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 62](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=62&color=737b86&logo=github)](https://github.com/Aa728848/dsh-chatgpt-subscription/issues?q=is%3Aissue+created%3A2026-11-10T01%3A53%3A02.131Z..2026-12-10T01%3A53%3A02.131Z) [![近30天关闭 62](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=62&color=737b86&logo=github)](https://github.com/Aa728848/dsh-chatgpt-subscription/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-10T01%3A53%3A02.131Z..2026-12-10T01%3A53%3A02.131Z)



统计日期：2026-12-10。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：一个已有合规授权的 DSH 操作者，在固定源码上能怎样选择线路、判断额度与故障、隔离运行时增强并验证退路？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 同一设置页里的 Codex 订阅和 ChatGPT API 是否仍为不同的调用路径？

**研究主题**：场景与需求、功能与机制、贡献与相对优势

#### 完整回答

两条线路共享 DSH 的设置与模型选择交互，认证和请求边界各自独立。已有可用订阅或 API 权限的人可以为同类对话保存不同线路的配置，再在模型选择器切换。作者把 Codex 登录方式和 API Key 两行列开。补丁安装根包与进度扩展，Web 客户端挂入同一个设置区，模型配置更改后由回调触发目录刷新。宿主侧的 Codex adapter 注册到 LLM 服务，而 API 线路的账号池、模型目录、路由注册以及端点配置是专用对象。API 模型列表还依赖线路启用、有稳定账号以及当前目录选择，成功打开设置页只说明页面入口存在。
    
原办法是分别使用提供商客户端或在 DSH 找独立适配器。这个包将受支持的线路在一个页面管理，保留各自账号池与模型选择，具体省掉多处设置跳转和手工核对入口。API 适配器还区分流是否已经产生内容，遇到认证失败或暂时故障只在合适条件下换到备用 Key，普通请求参数错误直接报错。订阅权益由服务端决定，统一设置页无法证明 API 请求可计入订阅套餐。

#### 证据与依据

**依据 1 · 作者声明**：[README.md:17-23](https://github.com/Aa728848/dsh-chatgpt-subscription/blob/ffc4c42c888a7d4b03ea9493f168a3973153ec23/README.md#L17-L23)

作者列出 Codex 授权和 ChatGPT API Key 入口，支持比较两条线路的任务与用户前提。

```text
| 线路 | Provider ID | 登录方式 |
| --- | --- | --- |
| ChatGPT / Codex | `codex-chatgpt` | 浏览器登录 / 设备码 / 导入 Codex CLI、CPA / sub2api 文件 |
| Claude 订阅 | `claude-subscription` | 浏览器授权 / 导入 Claude Code |
| Claude API | `claude-api` | API Key |
| ChatGPT API | `chatgpt-api` | API Key（可自定义 Base URL；原生 Responses、服务端压缩、推理强度/摘要与输出详略） |
| Kimi Code | `kimi-code` | 设备码授权 / API Key |
```

**依据 2 · 源码核查**：[cordis.patch.yml:1-7](https://github.com/Aa728848/dsh-chatgpt-subscription/blob/ffc4c42c888a7d4b03ea9493f168a3973153ec23/cordis.patch.yml#L1-L7)

根包与进度条目分成两条宿主加载行。

```text
# Two loader rows in one package; dsh.client loads one browser bundle that probes
# each row's routes before registering its UI.
- insert:
    - id: dsh-chatgpt-subscription
      name: '@eddyskywalker/dsh-chatgpt-subscription'
    - id: dsh-chatgpt-subscription-progress-updates
      name: '@eddyskywalker/dsh-chatgpt-subscription/progress-updates'
```

**依据 3 · 源码核查**：[src/client/index.tsx:348-360](https://github.com/Aa728848/dsh-chatgpt-subscription/blob/ffc4c42c888a7d4b03ea9493f168a3973153ec23/src/client/index.tsx#L348-L360)

设置插槽挂入供应商总览，并接通模型目录刷新。

<details>
<summary>查看原文（13行）</summary>

```text
  // One sidebar entry hosts every provider behind tabs instead of a separate settings page per line.
  const ProviderHubSectionWrapper: React.FC<React.ComponentProps<typeof ProviderHubSection>> = (props) => {
    // The hub reuses the refresh callback contract so a model toggle repaints the conversation picker.
    return <ProviderHubSection {...props} onModelChange={handleModelDirectoryReload} />
  }

  ctx.slots.inject('settings.section', () => ctx.slots.register({
    name: 'settings.section',
    id: 'subscription-hub',
    order: 45,
    label: () => t('hubTitle'),
    locale: NS,
  }, ProviderHubSectionWrapper))
```

</details>

**依据 4 · 源码核查**：[src/index.ts:2466-2489](https://github.com/Aa728848/dsh-chatgpt-subscription/blob/ffc4c42c888a7d4b03ea9493f168a3973153ec23/src/index.ts#L2466-L2489)

API 线路组装独立设置、账号池、模型目录与注册对象。

<details>
<summary>查看原文（24行）</summary>

```text
    // ChatGPT API: pooled OpenAI keys with independent endpoints and native Responses.
    const chatgptApiSettings = new ChatGptApiSettingsStore()
    const chatgptApiPool = new ChatGptApiAccountPool()
    const chatgptApiCacheStats = new ChatGptApiCacheStats()
    const chatgptApiCatalog = new ChatGptApiCatalogManager(chatgptApiPool, chatgptApiSettings, {
      fetchFn: proxyFetchFor(CHATGPT_API_PROVIDER_ID),
      onChanged: () => ctx.emit?.('llm/adapters-updated'),
    })
    const chatgptApiAdapter = new ChatGptApiAdapter(chatgptApiPool, chatgptApiSettings, chatgptApiCatalog, {
      fetchFn: modelFetch[CHATGPT_API_PROVIDER_ID],
      attachments: ctx.attachments,
      cacheStats: chatgptApiCacheStats,
      cacheAffinity: () => resolveCacheAffinityEnabled(pluginConfig, process.env),
      promptCache: promptCacheOverrides[CHATGPT_API_PROVIDER_ID],
    })
    const chatgptApiClaim = claimProviderRoute(ctx, {
      providerId: CHATGPT_API_PROVIDER_ID, label: CHATGPT_API_PROVIDER_NAME, adapter: chatgptApiAdapter,
    })
    const disposeChatGptApiRoutes = registerChatGptApiRoutes(ctx, chatgptApiPool, chatgptApiSettings, chatgptApiCatalog, {
      serving: () => chatgptApiClaim.serving(),
      conflict: () => chatgptApiClaim.conflict(),
      fetchFn: proxyFetchFor(CHATGPT_API_PROVIDER_ID),
      cacheStats: chatgptApiCacheStats,
    })
```

</details>

**依据 5 · 源码核查**：[src/index.ts:3232-3236](https://github.com/Aa728848/dsh-chatgpt-subscription/blob/ffc4c42c888a7d4b03ea9493f168a3973153ec23/src/index.ts#L3232-L3236)

根入口向宿主注册 Codex 模型适配器。

```text
    const disposeHubOverview = registerHubOverviewRoutes(ctx, hubSources)
    // Update check/apply belongs to the page, not a line. Host proxy fetch is required
    // here; one-tap install uses pluginManager and degrades to command-only when absent.
    const disposeUpdateRoutes = registerUpdateRoutes(ctx, { fetchFn: proxyFetch })
    const disposeAdapter = ctx.llm.registerAdapter([PROVIDER_ID], adapter)
```

**依据 6 · 源码核查**：[src/host/providers/chatgpt-api/adapter.ts:136-143](https://github.com/Aa728848/dsh-chatgpt-subscription/blob/ffc4c42c888a7d4b03ea9493f168a3973153ec23/src/host/providers/chatgpt-api/adapter.ts#L136-L143)

线路启用、稳定账号和目录过滤都能影响模型是否出现在目录。

```text
  async listModels(provider?: string): Promise<readonly LlmResolvedModelInfo[]> {
    const [settings, account] = await Promise.all([this.settingsStore.read(), this.pool.stableAccount()])
    await this.catalog.warm()
    if (!settings.enabled || account === null) return []
    const snapshot = this.catalog.snapshot()
    const allowed = convergeChatGptApiSelection(snapshot.entries, settings, snapshot.live)
    return snapshot.entries.filter(entry => allowed.has(entry.id))
      .map(entry => this.modelInfo(provider || PROVIDER_ID, entry, settings))
```

**依据 7 · 源码核查**：[src/host/providers/chatgpt-api/adapter.ts:208-241](https://github.com/Aa728848/dsh-chatgpt-subscription/blob/ffc4c42c888a7d4b03ea9493f168a3973153ec23/src/host/providers/chatgpt-api/adapter.ts#L208-L241)

API 流已输出内容或请求错误不适用自动换 Key。

<details>
<summary>查看原文（34行）</summary>

```text
    for (let attempt = 0; attempt < MAX_FAILOVER_ATTEMPTS; attempt += 1) {
      const { account, credentials } = await this.pool.getEffectiveAccount(
        tried, this.fetchFn, false, undefined,
        preferred === undefined ? undefined : { preferAccountIds: [preferred] },
      )
      tried.add(account.id)
      let emitted = false
      try {
        const response = await this.openWithCompactionFallback(commonOptions, images, entry, settings, credentials, cacheKey, signal, account)
        if (useAffinity && sessionId !== undefined) this.affinity.set(sessionId, account.id)
        for await (const chunk of parseResponsesStream(response, signal, new Set(), activity)) {
          if (chunk.type === 'usage') this.cacheStats.record(chunk.usage)
          if (chunk.type !== 'usage') emitted = true
          yield finishWithProvider(chunk, options.model)
        }
        return
      } catch (error) {
        lastError = error
        if (signal.aborted || emitted) throw error
        const status = this.statusOf(error)
        const isAuth = status === 401 || status === 403
        const isTransientHttp = status === 429 || status === 408 || (status !== undefined && status >= 500)
        // Request-shape / client errors (e.g. 400 context overflow, 404, 422) never fail over across keys.
        const isTransport = status === undefined && error instanceof LlmError
          && (error.code === 'TRANSPORT' || error.code === 'NETWORK' || error.code === 'TIMEOUT')
        if (!isAuth && !isTransientHttp && !isTransport) throw error
        const hasAlternative = await this.pool.hasAnotherAvailableAccount(tried)
        if (isAuth) {
          await this.pool.markAuthFailed(account.id, 'OpenAI rejected the API key.', 'invalid').catch(() => undefined)
        } else if (isTransientHttp && hasAlternative) {
          const cooldown = status === 429 ? Math.min(this.retryAfterOf(error) ?? 60_000, MAX_COOLDOWN_MS) : 30_000
          await this.pool.markCooldown(account.id, cooldown, 'ChatGPT API requested a temporary cooldown.').catch(() => undefined)
        }
        if (!hasAlternative) throw error
```

</details>

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · Codex 在套餐耗尽、401 或 429 时如何选账号，是否可能使用付费余额？

**研究主题**：功能与机制、缺陷与关键质疑、工程质量与复用

#### 完整回答

Codex 按账户用量快照给候选分层，已知仍有套餐用量优先，接着尝试用量未知的候选，最后才把可消费的已有 credits 放进候选集。用量记录过期、缺失或刚复位不代表确认还有套餐。已知套餐用完时若服务快照表明余额可用且未碰到消费护栏，账户可进入余额层。读取分层依据是内存查找，因此选路不会为了这一判断逐账户实时查询账单；用户不宜把显示的分层当作即时成本上限。路径支持余额继续消费，独立重置券不属于此判断。

开始请求前按账户占用并发槽，并发槽跟随流结束而释放。HTTP 401 在同账户做一次强制刷新，刷新过程失败会标记认证故障，再按可用候选决定是否换账户。HTTP 429 取消未接收的响应体，为账户设置冷却，再检查备选账号；普通 429 不足以推导恒定并发限制。这个层次没有把流已产生的半段无条件接到另一个账户，且重复返回的非成功响应仍走错误处理。和手工切换相比，它能减少由账户状态引发的人工换路，但用户仍须监控可能产生的计费和账户状态。

#### 证据与依据

**依据 1 · 源码核查**：[src/index.ts:2688-2693](https://github.com/Aa728848/dsh-chatgpt-subscription/blob/ffc4c42c888a7d4b03ea9493f168a3973153ec23/src/index.ts#L2688-L2693)

根入口把 Codex 用量查询接入账号池。

```text
    const codexAccountPool = new CodexAccountPool({ store })
    const oauth = new OAuthService(store, { fetchFn: proxyFetch, logger: ctx.logger, pool: codexAccountPool })
    const usage = new UsageService(oauth, { fetchFn: proxyFetch })
    codexAccountPool.setModelQuota((account, now) => usage.modelQuotaFor(account.id, account.credentials, now))
    // Per-account snapshots let each card row draw its own window. The row id keys them, so
    // a token refresh cannot strand meters on the old credential.
```

**依据 2 · 源码核查**：[src/host/providers/codex-chatgpt/usage-service.ts:174-184](https://github.com/Aa728848/dsh-chatgpt-subscription/blob/ffc4c42c888a7d4b03ea9493f168a3973153ec23/src/host/providers/codex-chatgpt/usage-service.ts#L174-L184)

确认本地快照如何判作套餐、余额、阻断或未知。

<details>
<summary>查看原文（11行）</summary>

```text
  /** A spent window can still serve via credits, but only after ordinary accounts. */
  modelQuotaFor(accountId: string | undefined, credentials: StoredOAuthCredentials, now: number): CodexModelQuota {
    const snapshot = this.snapshotFor(accountId, credentials)
    if (!snapshot) return undefined
    const reopen = includedWindowReopensAt(snapshot.usage, now)
    if (reopen !== undefined) return hasSpendableCredits(snapshot.usage) ? 'credits' : reopen
    // A missing, old or just-reset window is not evidence that this account still has included usage.
    const windows = snapshot.usage.buckets.find(bucket => bucket.id === 'codex')?.windows
    return now - snapshot.fetchedAt < QUOTA_CACHE_MS && windows?.length && windows.every(w => w.usedPercent < 100)
      ? 'included' : undefined
  }
```

</details>

**依据 3 · 源码核查**：[src/host/providers/codex-chatgpt/usage-service.ts:477-482](https://github.com/Aa728848/dsh-chatgpt-subscription/blob/ffc4c42c888a7d4b03ea9493f168a3973153ec23/src/host/providers/codex-chatgpt/usage-service.ts#L477-L482)

已有余额和消费约束共同决定能否进入付费分层，重置券另计。

```text
/** A spend cap wins over the wallet. Reset credits are a separate, manual operation. */
function hasSpendableCredits({ credits, spendControlReached, individualLimit }: QuotaUsageDto): boolean {
  if (!credits?.hasCredits || spendControlReached === true || individualLimit?.remainingPercent === 0) return false
  if (credits.unlimited || credits.balance === null) return true
  // Numeric balances can stringify in exponential notation; reject hex and non-finite values.
  return /^\d+(?:\.\d+)?(?:e[+-]?\d+)?$/iu.test(credits.balance) && (numeric(credits.balance) ?? 0) > 0
```

**依据 4 · 源码核查**：[src/host/providers/codex-chatgpt/codex-account-pool.ts:377-404](https://github.com/Aa728848/dsh-chatgpt-subscription/blob/ffc4c42c888a7d4b03ea9493f168a3973153ec23/src/host/providers/codex-chatgpt/codex-account-pool.ts#L377-L404)

候选优先级和无网络查询接口限制可直接见到。

<details>
<summary>查看原文（28行）</summary>

```text
  /** Synchronous cache read; selecting a route must not poll the billing service. */
  setModelQuota(lookup: (account: CodexPoolAccount, now: number) => CodexModelQuota): void {
    this.modelQuota = lookup
  }

  /** Wire in the account's own newest quota snapshot, for display only. The same map that already
   * spares an exhausted account a wasted request also answers "what did this account's window
   * look like last time we read it". The lookup must be a memory read: it runs while the
   * settings card builds its account list, and that page must never fan out an upstream request
   * per pooled account. */
  setQuotaSnapshot(lookup: (account: CodexPoolAccount) => PoolAccountQuotaDto | undefined): void {
    this.quotaSnapshotRef.current = lookup
  }

  protected override modelCandidates(
    accounts: CodexPoolAccount[], now: number, triedAccountIds?: ReadonlySet<string>,
  ): CodexPoolAccount[] {
    const included: CodexPoolAccount[] = [], unknown: CodexPoolAccount[] = [], prepaid: CodexPoolAccount[] = []
    for (const account of super.modelCandidates(accounts, now, triedAccountIds)) {
      const quota = this.modelQuota?.(account, now)
      if (quota === 'included') included.push(account)
      else if (quota === 'credits') prepaid.push(account)
      else if (quota === undefined || quota <= now) unknown.push(account)
    }
    // Unknowns may still have included usage; do not let them displace a known plan or force a wallet charge.
    if (included.length > 0) return included
    return unknown.length > 0 ? unknown : prepaid
  }
```

</details>

**依据 5 · 源码核查**：[src/host/providers/codex-chatgpt/responses-client.ts:405-435](https://github.com/Aa728848/dsh-chatgpt-subscription/blob/ffc4c42c888a7d4b03ea9493f168a3973153ec23/src/host/providers/codex-chatgpt/responses-client.ts#L405-L435)

请求在单账号并发槽内发起；401 时限于一次强制刷新。

<details>
<summary>查看原文（31行）</summary>

```text
    while (true) {
      const selected = await pool.getEffectiveAccount(tried, this.fetchFn)
      const account = selected.account
      let credentials = selected.credentials
      tried.add(account.id)
      // One slot per in-flight request on this account. A subagent fan-out is what
      // reaches a plan's concurrency bound, so the cap is held here, before the
      // request goes out, and released when the turn ends rather than when the
      // headers arrive: a stream still running is still work the account is doing.
      const release = await chatGPTConcurrency().acquire(account.id, signal)
      let held = true
      const free = (): void => {
        if (!held) return
        held = false
        release()
      }
      try {
        let response = await this.request(payload, credentials, sessionId, turnKey, signal, useResponsesLite)
        if (response.status === 401) {
          await response.body?.cancel().catch(() => undefined)
          try {
            credentials = await pool.refreshAccountNow(account.id)
            response = await this.request(payload, credentials, sessionId, turnKey, signal, useResponsesLite)
          } catch (error) {
            await pool.markAuthFailed(
              account.id,
              error instanceof Error ? error.message : 'ChatGPT sign-in expired.',
            ).catch(() => undefined)
            free()
            if (await pool.hasAnotherAvailableAccount(tried)) continue
            throw new LlmError('ChatGPT sign-in has expired. Sign in again.', 'AUTH', { status: 401, cause: error })
```

</details>

**依据 6 · 源码核查**：[src/host/providers/codex-chatgpt/responses-client.ts:438-463](https://github.com/Aa728848/dsh-chatgpt-subscription/blob/ffc4c42c888a7d4b03ea9493f168a3973153ec23/src/host/providers/codex-chatgpt/responses-client.ts#L438-L463)

429 的冷却与备用条件、成功流持有并发槽，以及错误释放。

<details>
<summary>查看原文（26行）</summary>

```text
        if (response.status === 429) {
          const after = retryAfterMs(response.headers)
          await response.body?.cancel().catch(() => undefined)
          // Generic 429 cannot distinguish concurrency from RPM/TPM/quota.
          // Honour cooldown without inventing a persistent concurrency limit.
          await pool.markCooldown(account.id, after ?? DEFAULT_POOL_COOLDOWN_MS, 'Codex 429').catch(() => undefined)
          free()
          if (await pool.hasAnotherAvailableAccount(tried)) continue
          throw new LlmError('Codex rate limit reached.', 'RATE_LIMIT', {
            status: 429,
            ...(after === undefined ? {} : { providerRetryAfterMs: after }),
          })
        }
        if (!response.ok) {
          const error = await responseError(response)
          free()
          throw error
        }
        this.rememberTurnState(response, turnKey, credentials)
        // The body is still streaming, so the slot stays held; the turn releases
        // it once this stream ends.
        return { response, release: free }
      } catch (error) {
        free()
        throw error
      }
```

</details>

#### 缺口

- 服务端用量更新频率、真实扣费及套餐回退结果未核实
  **影响**：无法承诺费用或多账户服务质量
  **进一步探讨**：在授权额度内对照单、双账户的服务账单和错误反馈

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 凭据保存在哪里，退出单账号后还需要查什么？

**研究主题**：依赖、兼容与流程、效果与总成本、缺陷与关键质疑

#### 完整回答

这个包声明 Node.js ≥22.19.0 与有界的 DSH 版本范围，宿主加载还依赖 webServer、llm、attachments、tools、settings、loader 服务。凭据后端选项默认值为系统密钥环。显式选择 DSH 凭据库后，只有相应服务存在时才能读取或写入；宿主入口每次经 getter 取可选服务。Linux 无桌面密钥环或服务不可用时，存储代码回报不可用，避免因为读不到而静默换到另一处。对部署者而言，选择正确后端和运行用户是接入成本；需检查是否在相同宿主用户及后端下重启可读。

Codex 的退出流程先取消待完成认证，再按显式 ID、活动账户、主账户的顺序确定一个池内账户删除。单存储模式调用清理接口，失败会抛出存储错误。这条本地路径对其他池成员和上游授权没有相同的影响。退出试用应检查其他账户仍否存在、清理试用的对应条目、按供应商原有途径撤销相应授权，并将会话重新指向原路线；导入或重启后还可以重新检查身份和本地数据留存。

#### 证据与依据

**依据 1 · 源码核查**：[package.json:27-33](https://github.com/Aa728848/dsh-chatgpt-subscription/blob/ffc4c42c888a7d4b03ea9493f168a3973153ec23/package.json#L27-L33)

固定清单声明 Node 与 DSH 的引擎门槛。

```text
  "type": "module",
  "engines": {
    "node": ">=22.19.0",
    "dsh": ">=0.2.1-alpha.5 <0.2.4-0"
  },
  "publishConfig": {
    "access": "public"
```

**依据 2 · 源码核查**：[src/index.ts:846-852](https://github.com/Aa728848/dsh-chatgpt-subscription/blob/ffc4c42c888a7d4b03ea9493f168a3973153ec23/src/index.ts#L846-L852)

默认后端与必需宿主服务分别声明。

```text
  poolStorage: z.union([z.const('keyring'), z.const('credentials')]).default('keyring')
    .description('多账号池与单 Key 线路的凭据后端：keyring 使用系统密钥环，credentials 使用 DSH 凭据库（无桌面服务器推荐）。'),
})

export const inject = ['webServer', 'llm', 'attachments', 'tools', 'settings', 'loader']

export function apply(ctx: Context, pluginConfig: Config = {}): void {
```

**依据 3 · 源码核查**：[src/index.ts:865-877](https://github.com/Aa728848/dsh-chatgpt-subscription/blob/ffc4c42c888a7d4b03ea9493f168a3973153ec23/src/index.ts#L865-L877)

凭据库通过可选 getter 接入，旧宿主缺失凭据服务依然有明确路径。

<details>
<summary>查看原文（13行）</summary>

```text
  const fetchConfiguration = resolveFetchConfiguration(pluginConfig)
  // 号池存储位置：设置卡文档优先，其次 profile poolStorage；getter 让运行中的设置变更生效。
  // 凭据存储可选并通过 get 读取：旧 host 没有该服务，inject 会导致插件无法挂载。
  const poolStorageSettings = new PoolStorageSettings()
  void poolStorageSettings.hydrate().catch(() => undefined)
  configurePoolStorage({
    mode: () => poolStorageSettings.effective(pluginConfig.poolStorage),
    ready: () => poolStorageSettings.hydrate().catch(() => undefined),
    // Getter, not captured: credentials is absent from inject, and a late-mounted
    // service captured here would report no-credentials-service forever.
    credentials: () => asCredentialsSeam(ctx.get('credentials')),
    logger: ctx.logger,
  })
```

</details>

**依据 4 · 源码核查**：[src/host/common/pool-storage.ts:225-247](https://github.com/Aa728848/dsh-chatgpt-subscription/blob/ffc4c42c888a7d4b03ea9493f168a3973153ec23/src/host/common/pool-storage.ts#L225-L247)

选择 DSH 后端时要有读写服务，缺失返回不可用。

<details>
<summary>查看原文（23行）</summary>

```text
/** Async because credentials availability is runtime state and the choice may still be loading. */
export async function resolvePoolStorage<T>(request: PoolStorageRequest<T>): Promise<PoolStorageResolution<T>> {
  const platform = request.platform ?? process.platform
  const logger = request.logger ?? defaults.logger ?? console
  await defaults.ready?.()
  const mode = request.mode ?? defaults.mode?.() ?? DEFAULT_POOL_STORAGE_MODE
  const seam = request.credentials ?? defaults.credentials?.()

  if (mode === 'credentials') {
    if (seam === undefined) {
      const reason = t('pool.credentialsUnavailable')
      logger.warn(`[dsh-chatgpt-subscription] ${reason}`)
      return unusable<T>(mode, 'credentials', 'no-credentials-service', reason)
    }
    const store = new CredentialsRecordStore(
      seam,
      poolRecordKey(request.account),
      request.parsePoolData,
    )
    logger.info(`[dsh-chatgpt-subscription] account pool stored in ${BACKEND_LABELS.credentials}`)
    return resolved(store, mode, 'credentials')
  }

```

</details>

**依据 5 · 源码核查**：[src/host/common/pool-storage.ts:261-273](https://github.com/Aa728848/dsh-chatgpt-subscription/blob/ffc4c42c888a7d4b03ea9493f168a3973153ec23/src/host/common/pool-storage.ts#L261-L273)

检查 Linux 密钥环可用性并阻止静默切换。

<details>
<summary>查看原文（13行）</summary>

```text
  const keyring = request.keyring
    ?? new SecretServiceCredentialStore(request.keychainService, request.account, request.parsePoolData)
  const availability = await probeKeyring(keyring)
  if (!availability.available) {
    // No silent fallback: a save must fail with the sentence naming the fix, not
    // succeed invisibly in a store the user did not choose.
    const message = t('pool.keyringUnavailable')
    const reason = availability.reason === undefined ? message : `${message} (${availability.reason})`
    logger.warn(`[dsh-chatgpt-subscription] ${reason}`)
    return unusable<T>(mode, 'keyring', 'keyring-unreachable', reason)
  }
  logger.info(`[dsh-chatgpt-subscription] account pool stored in ${BACKEND_LABELS.keyring}`)
  return resolved(keyring, mode, 'keyring')
```

</details>

**依据 6 · 源码核查**：[src/host/providers/codex-chatgpt/oauth-service.ts:331-350](https://github.com/Aa728848/dsh-chatgpt-subscription/blob/ffc4c42c888a7d4b03ea9493f168a3973153ec23/src/host/providers/codex-chatgpt/oauth-service.ts#L331-L350)

退出取消本地登录尝试，并区分池内单项删除与单存储清理。

<details>
<summary>查看原文（20行）</summary>

```text
  async logout(accountId?: string): Promise<void> {
    if (this.activeLogin !== null) {
      this.cancelActive(new OAuthServiceError('login-cancelled', 'ChatGPT sign-in was cancelled.'), 'cancelled')
    }
    if (this.pool !== null) {
      const data = await this.pool.read().catch(() => null)
      const target = accountId
        ?? data?.activeAccountId
        ?? data?.accounts.find((account) => account.isPrimary)?.id
      if (target !== undefined) await this.pool.deleteAccount(target)
      this.lastLoginError = undefined
      this.logger.info('[dsh-chatgpt-subscription] OAuth credentials cleared')
      return
    }
    await this.store.clear().catch(() => {
      throw new OAuthServiceError('storage-failed', 'Secure credentials could not be deleted.')
    })
    this.credentialRevision += 1
    this.lastLoginError = undefined
    this.logger.info('[dsh-chatgpt-subscription] OAuth credentials cleared')
```

</details>

#### 缺口

- 实际目标宿主的密钥环、凭据库生命周期和发行包加载未验收
  **影响**：部署人员需要在自己的环境确认升级和退出路径
  **进一步探讨**：用测试身份分别验证保存、重启读取、清理与上游撤权

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 新增和变更的第三方线路如何影响采用边界？

**研究主题**：缺陷与关键质疑、依赖、兼容与流程、工程质量与复用

#### 完整回答

CodeArts 支持的关键机制在于将浏览器认证、临时凭据、模型目录和签名请求挂入 DSH。根入口把代理配置、账户池、模型适配器和目录通知分开注入；登录回调优先把新账户写入池，附带刷新目录和读取积分，后两者失败不推翻池写入结果。聊天适配器对认证类报错和暂时故障分别标记账户或设冷却，只有仍有候选时才按相应分支继续选择，最后从成功响应读取流。由此，界面上认证完成与已验证聊天、额度数值新鲜是三件事。作者也明确其上游不是稳定的公开 API 契约，所以依赖大于公开 Key 线路。

WorkBuddy 的固定更新日志列出积分护栏、自动领用、按地区选号及模型回放等变化。源码在设收集模型时确实使用账户地区筛选，但日志把部分可选工具和活动功能标明缺乏真实账号验证。本文采用判断仅覆盖受支持且本人已获授权的单线路评估，未将 CodeArts 或 WorkBuddy 的供应商政策、登录可用性或服务端费用纳入已证实效果，尤其不把账号级面板或通用错误处理折算为其他线路的稳定性。

#### 证据与依据

**依据 1 · 作者声明**：[README.md:48-54](https://github.com/Aa728848/dsh-chatgpt-subscription/blob/ffc4c42c888a7d4b03ea9493f168a3973153ec23/README.md#L48-L54)

作者说明 CodeArts 的用户入口、凭据方式和上游协议边界。

```text
| 华为云 CodeArts（码道） | `codearts` | 浏览器 OAuth（PKCE + DPoP）/ 多账号池；自动续期、积分模型目录与额度 |

### 华为云 CodeArts（码道）

在设置页用华为云账号登录后即可使用 CodeArts 的积分模型。线路使用 OAuth2（PKCE + DPoP）换取临时 STS 凭据，聊天请求在宿主内完成华为云签名；支持多账号轮转、自动续期、实时模型目录、模型勾选、上下文窗口覆盖与按账号的积分额度；该线路默认对 DeepSeek V4.1 Flash 开启「精简思考示范」，其他 CodeArts 模型也可在设置中选中并回放自身历史思考。CodeArts 的 OAuth 与模型网关来自客户端协议，非公开 API 契约，上游变更时可能需要重新登录或等待线路适配。

> 部分订阅线路与非公开接口（如 `claude-subscription`、`aws-quick`、`workbuddy-subscription`、`qoder`）可能涉及第三方服务条款限制或上游协议变更；`antigravity-acp` 走 Google 官方 ACP，更新后的条款明确允许在受支持接口内调用未经修改的官方 harness，但仍须遵守其边界，详见[供应线路指南](docs/providers.md)。
```

**依据 2 · 源码核查**：[src/index.ts:2377-2404](https://github.com/Aa728848/dsh-chatgpt-subscription/blob/ffc4c42c888a7d4b03ea9493f168a3973153ec23/src/index.ts#L2377-L2404)

读到 CodeArts 的池、代理、目录、登录和适配器注册。

<details>
<summary>查看原文（28行）</summary>

```text
    // CodeArts: OAuth2 (PKCE + DPoP) to temporary STS keys, then signed Chat
    // Completions. Pool owns rotation; catalog is discovered and snapshotted.
    const codeartsStore = new CodeartsCredentialStore()
    const codeartsSettings = new CodeartsSettingsStore()
    const codeartsPool = new CodeartsAccountPool({ store: codeartsStore })
    const codeartsCatalog = new CodeartsCatalogManager(proxyFetchFor(CODEARTS_PROVIDER_ID))
    const codeartsLogin = new CodeartsLoginManager(codeartsPool, codeartsCatalog, codeartsStore, {
      fetchFn: proxyFetchFor(CODEARTS_PROVIDER_ID),
      onCatalogChanged: () => ctx.emit?.('llm/adapters-updated'),
    })
    const codeartsAdapter = new CodeartsAdapter(codeartsPool, codeartsSettings, codeartsCatalog, {
      fetchFn: modelFetch[CODEARTS_PROVIDER_ID],
      attachments: ctx.attachments,
      promptCache: promptCacheOverrides[CODEARTS_PROVIDER_ID],
      cacheAffinity: () => resolveCacheAffinityEnabled(pluginConfig, process.env),
    })
    const codeartsClaim = claimProviderRoute(ctx, {
      providerId: CODEARTS_PROVIDER_ID, label: CODEARTS_PROVIDER_NAME, adapter: codeartsAdapter,
    })
    const disposeCodeartsRoutes = registerCodeartsRoutes(ctx, {
      pool: codeartsPool, settings: codeartsSettings, catalog: codeartsCatalog, login: codeartsLogin,
      options: {
        fetchFn: proxyFetchFor(CODEARTS_PROVIDER_ID),
        serving: () => codeartsClaim.serving(),
        conflict: () => codeartsClaim.conflict(),
      },
    })
    void codeartsCatalog.warm().catch(() => undefined)
```

</details>

**依据 3 · 源码核查**：[src/host/providers/codearts/login.ts:28-49](https://github.com/Aa728848/dsh-chatgpt-subscription/blob/ffc4c42c888a7d4b03ea9493f168a3973153ec23/src/host/providers/codearts/login.ts#L28-L49)

写入账户池与刷新模型目录和积分读数是不同步骤。

<details>
<summary>查看原文（22行）</summary>

```text
  async start(): Promise<CodeartsLoginFlowStatus> {
    this.cancel()
    const flowId = randomBytes(8).toString('hex')
    const controller = new AbortController()
    this.controller = controller
    const pending = await startCodeartsLogin({
      ...(this.options.fetchFn === undefined ? {} : { fetchFn: this.options.fetchFn }),
      signal: controller.signal,
    })
    this.session = pending
    this.current = {
      status: 'pending', flowId, authorizeUrl: pending.url, startedAt: Date.now(), expiresAt: pending.expiresAt,
    }
    void pending.promise.then(async token => {
      if (this.session !== pending) return
      try {
        const credentials = credentialsFromOAuth(token)
        const account = await this.pool.addAccount(credentials)
        try { await this.store.write(credentials) } catch { /* the pool is the authority */ }
        await this.catalog.refresh(credentials, { force: true }).catch(() => undefined)
        await readCodeartsCredits(account.id, credentials, { fetchFn: this.options.fetchFn, force: true }).catch(() => undefined)
        this.current = {
```

</details>

**依据 4 · 源码核查**：[src/host/providers/codearts/adapter.ts:176-202](https://github.com/Aa728848/dsh-chatgpt-subscription/blob/ffc4c42c888a7d4b03ea9493f168a3973153ec23/src/host/providers/codearts/adapter.ts#L176-L202)

确认 HTTP 认证、限流与暂时错误在成功流之前的不同返回分支。

<details>
<summary>查看原文（27行）</summary>

```text
      const detail = (await response.text().catch(() => '')).slice(0, 600)
      const hasAlt = await this.pool.hasAnotherAvailableAccount(tried).catch(() => false)
      if (response.status === 401 || response.status === 403) {
        await this.pool.markAuthFailed(accountId, 'CodeArts rejected the stored credential').catch(() => undefined)
        if (hasAlt) continue
      } else if (response.status === 429 || response.status === 408 || response.status >= 500) {
        const waitMs = response.status === 429 ? (retryAfterMs(response.headers) ?? 60_000) : 30_000
        if (hasAlt) {
          await this.pool.markCooldown(accountId, waitMs, 'CodeArts temporary limit').catch(() => undefined)
          continue
        }
        const err = classifyCodeartsFailure(response.status, detail)
        const retryHeader = response.status === 429 ? retryAfterMs(response.headers) : undefined
        if (retryHeader !== undefined) {
          (err as { providerRetryAfterMs?: number }).providerRetryAfterMs = retryHeader
        }
        throw err
      }
      throw classifyCodeartsFailure(response.status, detail)
    }
    if (response === null || !response.ok) throw new LlmError(PROVIDER_NAME + ': no usable account', 'RATE_LIMIT')
    if (response.body === null) throw new LlmError(t('sc.emptyBody', { provider: PROVIDER_NAME }), 'PROVIDER_ERROR')
    const state: CodeartsStreamState = createCodeartsStreamState(options.model)
    for await (const line of readStreamLines(response.body, { activity, cancelOnEarlyReturn: true })) {
      for (const chunk of processCodeartsStreamLine(line, state)) yield chunk
      if (state.finished) return
    }
```

</details>

**依据 5 · 作者声明**：[docs/CHANGELOG.md:5-12](https://github.com/Aa728848/dsh-chatgpt-subscription/blob/ffc4c42c888a7d4b03ea9493f168a3973153ec23/docs/CHANGELOG.md#L5-L12)

作者记录 WorkBuddy 功能变化及部分能力未实测的范围。

```text
## Unreleased

- **[WorkBuddy] 更稳的错误处理和缓存标识**：排队时原地等待不再误伤账号；积分用完的账号停到次日早上 4 点；只对个别账号开放的模型会自动换号，并在重启后记住；账号被风控时不再把同一请求转给其他账号。对话会带上按账号区分的缓存标识，实际命中与收益待实测。
- **[WorkBuddy] 新增积分护栏和可选功能**：可以按每日积分或限免额度用量自动切换账号；新增默认关闭的自动领取奖励（新手礼包、连续登录、补签卡补漏签、成长任务、猫猫旅行）和订阅自带工具（联网搜索、网页读取、生图、生成视频）。这些功能还没有用真实账号验证过。
- **[WorkBuddy] 客户端版本号更新**：对外展示的桌面端和命令行版本号更新到当前版本，国区和国际区分别使用各自版本。
- **[WorkBuddy] 国区、国际区混合号池不再把模型发给不支持的区域**：只在一个区域提供的模型（例如 MiniMax-M4 只在国区）会优先交给该区域的账号，不再因为轮到另一个区域的账号而报「当前账号类型不支持此模型」。
- **[WorkBuddy] 新增每日活跃开关**：可在设置页分别开启对话活跃上报和国际区网页活跃；对话活跃上报使用参考客户端的合成事件、不含真实对话内容，网页活跃会真实跑完一轮网页会话并自动收尾，默认关闭。
- **[WorkBuddy] 修复网关对齐后的边界问题**：缓存标识只在拒绝它的后端停用，不再一次影响所有账号；订阅工具失败后会像聊天一样跳过不可用账号；Claude 模型的用量也会被读取并计入护栏。
```

**依据 6 · 源码核查**：[src/host/providers/workbuddy/adapter.ts:335-350](https://github.com/Aa728848/dsh-chatgpt-subscription/blob/ffc4c42c888a7d4b03ea9493f168a3973153ec23/src/host/providers/workbuddy/adapter.ts#L335-L350)

可见模型按当前线路账号地区筛选。

<details>
<summary>查看原文（16行）</summary>

```text
   * The catalog is filtered by the account's own region: asking a region for a
   * model it does not serve answers 400 `code 11102`, so offering one would
   * hand the user a model that cannot work.
   */
  async listModels(provider?: string): Promise<readonly LlmModelInfo[]> {
    const prov = provider || PROVIDER_ID
    const settings = await this.settings()
    if (settings.enabled === false) return []
    const credentials = await this.credentials(settings)
    if (credentials === null) return []

    const catalog = await this.catalog(credentials)
    const available = modelsForRegion(credentials.region, catalog)
    const enabled = new Set(resolveEnabledModelIds(
      settings.enabledModelIds,
      available.map((model) => model.id),
```

</details>

#### 缺口

- 未全面验证多供应商线路行为或鉴权协议后续稳定性
  **影响**：无法把任一线路的试用判断泛化到其他线路
  **进一步探讨**：针对实际要用的线路核对供应商支持方式并做小额度任务对照

<a id="research-q05"></a>

<a id="detail-section-15"></a>

### Q05 · 双水位与缓存感知机制如何改变压缩触发？

**研究主题**：功能与机制、效果与总成本、工程质量与复用

#### 完整回答

实现将上下文窗口、输出预留和宿主压缩条件组成有效上限，分出软、硬两档。关键输入缺失或无效时不触发这套判断。超过硬水位时返回立即压缩信号；越过软水位时允许在任务节点处理，缓存接近到期时才追加临期信号。宿主侧从会话计量器或模型元数据获取窗口与输出预留，并把是否仍有后台工作、缓存剩余时间和有效计算条件交给回合后控制器。旧宿主缺事件能力会跳过挂载并记录提示，源码中计算出压缩信号也不能单独证明某次任务实际发生压缩。

基线是让原有压缩按临界值处理，或由人读上下文计数、决定时点。该组合的实质变化是把仍可利用的缓存、等待期和窗口预留带进时点判断，给出标记及退回通路。未获取的缓存活动和模型参数会降低触发可预测性；即使触发，压缩产生额外请求或需要人工重新补回事实。更新日志中提及缓存续热和模型能力分层，只作为待验证的部署维度，不据此声称延迟或账单获得改善。

#### 证据与依据

**依据 1 · 源码核查**：[src/host/runtime/compaction-gate.ts:269-290](https://github.com/Aa728848/dsh-chatgpt-subscription/blob/ffc4c42c888a7d4b03ea9493f168a3973153ec23/src/host/runtime/compaction-gate.ts#L269-L290)

窗口、token 与预留共同进入上限，未知输入保守处理。

<details>
<summary>查看原文（22行）</summary>

```text

  const tokens = input.contextTokens
  const window = input.contextWindow
  const effectiveCeilingTokens = resolveDshCompactionCeiling({
    contextWindow: window,
    reservedOutputTokens: input.reservedOutputTokens,
    headroomTokens: input.headroomTokens,
    thresholdRatio: input.dshThresholdRatio,
  })
  if (
    typeof tokens !== 'number' || !Number.isFinite(tokens) || tokens < 0
    || typeof window !== 'number' || !Number.isFinite(window) || window <= 0
    || effectiveCeilingTokens === undefined
  ) {
    return {
      status: 'normal',
      effectiveSoftRatio,
      effectiveHardRatio,
      shouldCompactAtMilestone: false,
      shouldCompactBeforeExpiry: false,
      shouldCompactImmediately: false,
    }
```

</details>

**依据 2 · 源码核查**：[src/host/runtime/compaction-gate.ts:293-336](https://github.com/Aa728848/dsh-chatgpt-subscription/blob/ffc4c42c888a7d4b03ea9493f168a3973153ec23/src/host/runtime/compaction-gate.ts#L293-L336)

硬阈值和软阈值的决策以及临期缓存条件各自独立。

<details>
<summary>查看原文（44行）</summary>

```text
  const ratio = tokens / effectiveCeilingTokens
  const windowRatio = tokens / window
  const softThresholdTokens = effectiveSoftRatio > 0
    ? Math.floor(effectiveCeilingTokens * effectiveSoftRatio)
    : undefined
  const hardThresholdTokens = Math.floor(effectiveCeilingTokens * effectiveHardRatio)
  const ceilingFields = {
    ratio,
    windowRatio,
    effectiveCeilingTokens,
    ...(softThresholdTokens === undefined ? {} : { softThresholdTokens }),
    hardThresholdTokens,
  }

  if (ratio >= effectiveHardRatio) {
    return {
      status: 'hard-limit',
      ...ceilingFields,
      effectiveSoftRatio,
      effectiveHardRatio,
      shouldCompactAtMilestone: true,
      shouldCompactBeforeExpiry: false,
      shouldCompactImmediately: true,
    }
  }

  if (effectiveSoftRatio > 0 && ratio >= effectiveSoftRatio) {
    const expiryEnabled = input.compactBeforeCacheExpiry !== false
    const leadMs = typeof input.cacheTtlMs === 'number' ? cacheExpiryLeadWindowMs(input.cacheTtlMs) : 0
    const expiringSoon = expiryEnabled
      && leadMs > 0
      && typeof input.cacheRemainingMs === 'number'
      && Number.isFinite(input.cacheRemainingMs)
      && input.cacheRemainingMs > 0
      && input.cacheRemainingMs <= leadMs
    return {
      status: expiringSoon ? 'soft-cache-expiring' : 'soft-milestone',
      ...ceilingFields,
      effectiveSoftRatio,
      effectiveHardRatio,
      shouldCompactAtMilestone: true,
      shouldCompactBeforeExpiry: expiringSoon,
      shouldCompactImmediately: false,
    }
```

</details>

**依据 3 · 源码核查**：[src/index.ts:1673-1689](https://github.com/Aa728848/dsh-chatgpt-subscription/blob/ffc4c42c888a7d4b03ea9493f168a3973153ec23/src/index.ts#L1673-L1689)

闲置临期计划实际读取库存任务状态、模型能力和会话活动。

<details>
<summary>查看原文（17行）</summary>

```text
        const model = meterSnap?.model ?? rawAgentModel
        const modelLimits = readCachedModelLimits(provider, model)
        const liveness = sessionLiveness(sessionId, provider, model)
        const contextTokens = activity.totalTokens ?? meterSnap?.contextTokens
        return planIdleExpiryCompaction({
          enabled: resolveCompactBeforeCacheExpiry(pluginConfig),
          pendingWork: cacheWaitPendingWork?.(sessionId) ?? false,
          contextTokens,
          contextWindow: meterSnap?.contextWindow ?? defaultResolveContextWindow(agent) ?? modelLimits?.contextWindow,
          reservedOutputTokens: meterSnap?.reservedOutputTokens ?? defaultResolveReservedOutputTokens(agent) ?? modelLimits?.reservedOutputTokens,
          capabilityTier: resolveModelCapabilityTier(model, provider),
          softRatio: resolveCompactSoftRatio(pluginConfig),
          fixedThreshold: resolveCompactThreshold(pluginConfig),
          cacheTtlMs: liveness.effectiveTtlMs,
          cacheRemainingMs: liveness.remainingMs,
          cacheAlive: liveness.state === 'warm' || liveness.state === 'expiring',
        })
```

</details>

**依据 4 · 源码核查**：[src/index.ts:1712-1742](https://github.com/Aa728848/dsh-chatgpt-subscription/blob/ffc4c42c888a7d4b03ea9493f168a3973153ec23/src/index.ts#L1712-L1742)

任务完成采用水位门槛，宿主无事件总线则不装这条回合增强。

<details>
<summary>查看原文（31行）</summary>

```text
        const meterSnap = typeof sessionId === 'string' ? runtimeMeterCollector?.latestSnapshot(sessionId) : undefined
        const modelLimits = readCachedModelLimits(provider, meterSnap?.model)
        const softRatio = resolveCompactSoftRatio(pluginConfig)
        const effectiveWindow = meterSnap?.contextWindow ?? modelLimits?.contextWindow
        let eligible = !belowThreshold(threshold, contextTokens)
        if (eligible && threshold === 0 && softRatio > 0 && effectiveWindow !== undefined && contextTokens !== undefined) {
          const watermark = evaluateCompactionWatermarks({
            contextTokens,
            contextWindow: effectiveWindow,
            reservedOutputTokens: meterSnap?.reservedOutputTokens ?? modelLimits?.reservedOutputTokens,
            capabilityTier: resolveModelCapabilityTier(meterSnap?.model, provider),
            softRatio,
            compactBeforeCacheExpiry: resolveCompactBeforeCacheExpiry(pluginConfig),
          })
          eligible = watermark.shouldCompactAtMilestone
        }
        return {
          enabled: true,
          pendingWork: typeof sessionId === 'string' && (cacheWaitPendingWork?.(sessionId) ?? false),
          eligible,
        }
      },
      onController: (controller) => {
        compactAfterTurnController = controller
        requestTaskComplete = (sessionId) => controller.requestTaskComplete(sessionId)
      },
    })
    if (dispose === undefined) {
      ctx.logger.warn('[dsh-chatgpt-subscription] compact-after-turn skipped: this harness exposes no event bus')
      return () => undefined
    }
```

</details>

**依据 5 · 作者声明**：[docs/CHANGELOG.md:19-25](https://github.com/Aa728848/dsh-chatgpt-subscription/blob/ffc4c42c888a7d4b03ea9493f168a3973153ec23/docs/CHANGELOG.md#L19-L25)

作者把缓存、模型分层和运行增强列为新行为，源码本次重点核对压缩判断。

```text
## 1.27.0 - 2026-12-09

- **[运行时护栏与模型分级] 新增双层护栏与三档模型能力分层**：防死循环、思考坍塌、参数失控与上下文溢出等底层硬护栏默认常开，提示词类认知引导则按模型综合能力精准分为前沿旗舰、均衡主力与轻量三档，自动为旗舰减负并保留中小模型所需护栏。
- **[缓存与压缩] 新增对齐真实上限的双水位压缩、多源缓存自感知与闲置临期看门狗**：双水位计算扣除最大输出预留并结合官方有效期与真实命中率识别冷热状态，全线路入库前大结果预览投影默认开启；热缓存期间跳过异构压缩改派并保护历史免于中途裁剪，全部长缓存线路等待子任务时自动续热，彻底闲置后则在缓存到期前静默趁热压缩一次，不打断连续追问。
- **[运行态反馈与直通模式] 新增尾部客观状态行、防空轮询提醒、协同检查点与极简直通预设**：保持顶部系统提示与工具列表稳定，仅在必要时于末尾反馈客观状态或提醒空轮询，支持在已有工具内记录交接笔记并预约回合后压缩，并新增无额外流程束缚的极简直通预设。
- **[内置预设瘦身与按需指南] 精简调度、探索与逆向三套预设并强化工具纠偏提示**：将三套预设的常驻顶部提示词大幅压减约六成，把低频治理、角色协议与图词表细则下沉为已有协调工具的按需指南，中低复杂度任务默认直接执行减少仪式感，并在工具拒绝时附带明确的下一步纠偏建议。
- **[运行增强] 设置页更名为「运行增强」并升级为统一一级加二级分组与上下文透视**：所有运行时增强、缓存与压缩开关及顾问总开关均已按组收纳至「运行增强」二级子页且即时生效，同时新增上下文结构透视视图，直观查看占用构成、能力档位与压缩水位。
```

#### 缺口

- 相同任务下的缓存命中、总用量、重算与压缩后信息保留未测
  **影响**：无法给出节省或稳定收益
  **进一步探讨**：关闭及开启该增强分别做同账户、同模型与同上下文的长任务对照

<a id="research-q06"></a>

<a id="detail-section-16"></a>

### Q06 · 预设与进度增强何时加载，和常规供应商配置有什么区别？

**研究主题**：场景与需求、依赖、兼容与流程、采用判断

#### 完整回答

根插件默认同步四套预设，源码尝试逐一用宿主注册接口安装，并按结果选择直接注册或旧宿主的同步路径。用户选择新会话的预设才决定会话的工具组合：direct 提供紧凑的工作区工具与宿主压缩；dispatch 管理带依赖的委派；explore 将 Supervisor 作为独立模块挂入，工具接线需要宿主的 tools 与 sessionProjections，方案寻路与验收依靠固定步骤以及可核查产物；reverse 的配置单独挂载 reverse-board，围绕工作项的领取、产物证据和验收管理。个别预设注册失败可能记录错误，选择器可见和已创建会话可用仍需分开核对。

进度是补丁中的独立宿主入口，启动先等待核心插件提供的设置读取器，再注册进度扩展；没有核心设置时保持闲置，卸载会撤销等待和扩展。使用第一条线路无需为了切换模型同时采用协作预设。单操作员、简单任务用直接对话更便于隔离故障；多步骤交接才有理由拿工作清单与 explore 的行动和验收流程比较。重新加载插件或关闭某项增强不代表已有会话已更换预设版本。

#### 证据与依据

**依据 1 · 源码核查**：[src/index.ts:878-896](https://github.com/Aa728848/dsh-chatgpt-subscription/blob/ffc4c42c888a7d4b03ea9493f168a3973153ec23/src/index.ts#L878-L896)

同步四个预设的开关、逐项注册和旧宿主回落位于实际入口。

<details>
<summary>查看原文（19行）</summary>

```text
  // Newer harnesses register presets from the plugin row; older ones read the
  // harness-home copy, which remains the fallback.
  if (pluginConfig.syncAgentPresets !== false) {
    ctx.effect(
      () => {
        // A preset-specific registration failure is logged; declaration-capable hosts do
        // not read the copied tree, so the limitation stays visible.
        const installs = [
          installDispatchPreset(ctx),
          installReversePreset(ctx),
          installExplorePreset(ctx),
          installDirectPreset(ctx),
        ]
        const install = installs.every(result => result === 'registered') ? 'registered' : 'legacy'
        return installBundledPresets(ctx, install)
      },
      'dsh-chatgpt-subscription: agent preset sync',
    )
  }
```

</details>

**依据 2 · 源码核查**：[presets/direct/agent.cordis.yml:54-62](https://github.com/Aa728848/dsh-chatgpt-subscription/blob/ffc4c42c888a7d4b03ea9493f168a3973153ec23/presets/direct/agent.cordis.yml#L54-L62)

直通仍明确组装原生压缩栈。

```text
- id: compaction
  name: cordis:group
  group: true
  isolate:
    compaction: true
    toolResultPruner: true
  config:
    - id: compaction-basic
      name: '@deepseek-ai/dsh-compaction-basic'
```

**依据 3 · 源码核查**：[presets/dispatch/agent.cordis.yml:53-58](https://github.com/Aa728848/dsh-chatgpt-subscription/blob/ffc4c42c888a7d4b03ea9493f168a3973153ec23/presets/dispatch/agent.cordis.yml#L53-L58)

调度预设将工作项放行绑定到依赖验收。

```text
      Children plan, execute, and verify inside Boundary using DSH's default subagent role; do not edit their files. Model routing belongs solely to Lead.

      ## R5 · Dispatch Discipline
      - [Compact Delta Brief] State Goal, file/line Source Pointers, Boundary, Constraints, Acceptance Criteria, Required Evidence, and only overridden explicit-cap Limits (never ranges; never ask children to restate rules). Dispatch independent tasks concurrently via Promise.all.
      - [Dependency Graph] Optional Blocked by: <brief ids>. Dispatch only when blockers are R6-accepted and required R-G/R9 approvals are done; child ready/report or board status never releases a node. Recompute frontier after each acceptance; each newly ready node keeps its own R2/R5/R6.
      - [Context Lifecycle] Reuse a child via send_message only for the same brief's retries, defects, or hand_back; use a fresh subagent for an unrelated ticket and subagent_fork only when inherited context is necessary. Return implementation/debugging defects to the assigned child in Fan-out.
```

**依据 4 · 源码核查**：[presets/explore/agent.cordis.yml:161-166](https://github.com/Aa728848/dsh-chatgpt-subscription/blob/ffc4c42c888a7d4b03ea9493f168a3973153ec23/presets/explore/agent.cordis.yml#L161-L166)

探索预设显式挂载 Supervisor 子入口。

```text
- id: supervisor
  name: '@eddyskywalker/dsh-chatgpt-subscription/supervisor'

- id: tool-ask-user
  name: '@deepseek-ai/dsh-tool-ask-user'

```

**依据 5 · 源码核查**：[src/entries/supervisor.ts:1-9](https://github.com/Aa728848/dsh-chatgpt-subscription/blob/ffc4c42c888a7d4b03ea9493f168a3973153ec23/src/entries/supervisor.ts#L1-L9)

Supervisor 模块将宿主服务注入到实际安装函数。

```text
import type { Context } from '@deepseek-ai/cordis'
import { installSupervisor } from '../host/runtime/supervisor/index.ts'

export const name = 'dsh-chatgpt-subscription-supervisor'
export const inject = ['tools', 'sessionProjections']

export function apply(ctx: Context): void {
  ctx.effect(() => installSupervisor(ctx), 'dsh-chatgpt-subscription: supervisor')
}
```

**依据 6 · 源码核查**：[presets/reverse/agent.cordis.yml:160-165](https://github.com/Aa728848/dsh-chatgpt-subscription/blob/ffc4c42c888a7d4b03ea9493f168a3973153ec23/presets/reverse/agent.cordis.yml#L160-L165)

逆向预设独立组装会话看板模块。

```text
  disabled: !!js "!ctx.get('profileContext')"

- id: reverse-board
  name: '@eddyskywalker/dsh-chatgpt-subscription/reverse-board'
  config:
    stewardWakeSeconds: 60
```

**依据 7 · 源码核查**：[src/entries/progress-updates.ts:51-75](https://github.com/Aa728848/dsh-chatgpt-subscription/blob/ffc4c42c888a7d4b03ea9493f168a3973153ec23/src/entries/progress-updates.ts#L51-L75)

核心设置未就绪时闲置，挂载和清理由可撤销 effect 管理。

<details>
<summary>查看原文（25行）</summary>

```text
export function apply(ctx: Context): void {
  // No settings yet: stay idle without blocking loader.await() when the core row is disabled.
  // Pass the reader, not a snapshot: settings saves and core remounts take effect immediately.
  const bridge = progressSettingsBridge()
  ctx.effect(() => {
    let disposed = false
    let mounted = false
    let uninstall: (() => void) | undefined
    const mount = (read: () => ProgressUpdatesSettings): void => {
      if (disposed || mounted) return
      mounted = true
      uninstall = installProgressUpdates(ctx as unknown as ProgressUpdatesContext, {
        settings: () => (bridge.read ?? read)(),
      })
    }
    if (bridge.read !== undefined) {
      mount(bridge.read)
    } else {
      bridge.waiters.add(mount)
    }
    return () => {
      disposed = true
      bridge.waiters.delete(mount)
      uninstall?.()
    }
```

</details>

**依据 8 · 作者声明**：[docs/supervisor-preset.md:34-40](https://github.com/Aa728848/dsh-chatgpt-subscription/blob/ffc4c42c888a7d4b03ea9493f168a3973153ec23/docs/supervisor-preset.md#L34-L40)

作者明确说明历史会话保留预设修订及兼容边界。

```text
## 兼容与限制

- 支持子预设挂载的宿主会让 `subagent` 固定使用 `explore`，并隐藏 `agent_preset` 参数；不支持时子代理直接继承父会话的 `explore`。两种情况都由任务书角色行选择叶子行为。
- 子代理执行层复用三级子代理身份判定（兼容 `origin`、`subagents.rootOf` 与 `agents.roots`），拒绝 Supervisor、所有再次派发工具、用户提问、`present`、插件管理及代理列表/等待/中断工具；`send_message` 仍可用于向父代理回报。`tool-ralph` 默认禁用，避免绕过 `supervisor` 状态机自主循环。
- 旧的 `worker`、`verifier` 预设已移除；引用这两个 ID 的历史子会话不再恢复。
- 第一版不挂载逆向模式的图、Cell、claim/lease 或 Finding 验收；需要这些流程时继续使用 `reverse`。
- 首条消息即使是长任务书，也不会把根会话变成 Worker；任务书只定义工作，根或子代理身份由宿主会话来源决定。更新提示词后请新建会话验证，旧会话保留创建时的预设修订。
```

#### 缺口

- 当前正式宿主的多预设切换、控制台验收与恢复未运行
  **影响**：复杂编排用户不宜直接迁移进行中的会话
  **进一步探讨**：在符合版本的隔离宿主中新建会话逐个验证所需预设

<a id="research-q07"></a>

<a id="detail-section-17"></a>

### Q07 · 怎样以一条线路测试采用价值和退路？

**研究主题**：采用判断、效果与总成本、新假设与验证

#### 完整回答

先选择本人已获授权、端点与计费规则清晰的一条线路，固定最低权限的试用账户与同一模型。以一个有明确产出的简单任务作原客户端基线，例如对一份非敏感样例给出结构化摘要，再在测试会话使用插件重复。合格结果包括生成完整摘要、选中的线路与账户可辨识、失败反馈能解释，以及停用后原客户端仍可完成任务。可记录成功任务的请求次数、人工切换次数、等待时间和实际账单；遇到余额异常、身份不清或流中断，把该样本计入失败，再恢复原线路。凭据和费用由试用账户的实际持有人核查。

可检验的假设是把线路、所用账户分层和预估费用边界在发起前集中显示，并在选择变化时留下可核对的脱敏记录，减少把 API 计费和订阅权益混淆。现有目录与账号池分别掌握模型和账户信息，费用仍随上游实际变化。可以在原有状态和有醒目标识的界面上重复相同换路任务，检查选错比例与实际账单是否更一致。如果显示不新鲜或用户仍误判、同样任务没有减少误选，即使增加提示也没有成立的采用收益。

#### 证据与依据

**依据 1 · 作者声明**：[README.md:82-87](https://github.com/Aa728848/dsh-chatgpt-subscription/blob/ffc4c42c888a7d4b03ea9493f168a3973153ec23/README.md#L82-L87)

作者说明从配置线路到测试连接及会话选择的完整路径。

```text
## 快速开始

1. 启动或重启 `dsh web`，进入 **设置 → 订阅服务**。
2. 选择需要使用的线路，完成登录、导入本机登录或粘贴 API Key（无桌面 Linux 服务器请先将账号存储位置切换为 **DSH 凭据库**）。
3. 勾选可用模型并点击 **测试连接**。
4. 返回对话页，在模型选择器中切换使用。
```

**依据 2 · 源码核查**：[src/host/providers/codex-chatgpt/codex-account-pool.ts:391-404](https://github.com/Aa728848/dsh-chatgpt-subscription/blob/ffc4c42c888a7d4b03ea9493f168a3973153ec23/src/host/providers/codex-chatgpt/codex-account-pool.ts#L391-L404)

实际配额分层可能在预付余额和未知用量间改变选路。

<details>
<summary>查看原文（14行）</summary>

```text
  protected override modelCandidates(
    accounts: CodexPoolAccount[], now: number, triedAccountIds?: ReadonlySet<string>,
  ): CodexPoolAccount[] {
    const included: CodexPoolAccount[] = [], unknown: CodexPoolAccount[] = [], prepaid: CodexPoolAccount[] = []
    for (const account of super.modelCandidates(accounts, now, triedAccountIds)) {
      const quota = this.modelQuota?.(account, now)
      if (quota === 'included') included.push(account)
      else if (quota === 'credits') prepaid.push(account)
      else if (quota === undefined || quota <= now) unknown.push(account)
    }
    // Unknowns may still have included usage; do not let them displace a known plan or force a wallet charge.
    if (included.length > 0) return included
    return unknown.length > 0 ? unknown : prepaid
  }
```

</details>

**依据 3 · 源码核查**：[src/host/providers/codex-chatgpt/oauth-service.ts:331-350](https://github.com/Aa728848/dsh-chatgpt-subscription/blob/ffc4c42c888a7d4b03ea9493f168a3973153ec23/src/host/providers/codex-chatgpt/oauth-service.ts#L331-L350)

试用回退按身份清理及验证本地退出的依据。

<details>
<summary>查看原文（20行）</summary>

```text
  async logout(accountId?: string): Promise<void> {
    if (this.activeLogin !== null) {
      this.cancelActive(new OAuthServiceError('login-cancelled', 'ChatGPT sign-in was cancelled.'), 'cancelled')
    }
    if (this.pool !== null) {
      const data = await this.pool.read().catch(() => null)
      const target = accountId
        ?? data?.activeAccountId
        ?? data?.accounts.find((account) => account.isPrimary)?.id
      if (target !== undefined) await this.pool.deleteAccount(target)
      this.lastLoginError = undefined
      this.logger.info('[dsh-chatgpt-subscription] OAuth credentials cleared')
      return
    }
    await this.store.clear().catch(() => {
      throw new OAuthServiceError('storage-failed', 'Secure credentials could not be deleted.')
    })
    this.credentialRevision += 1
    this.lastLoginError = undefined
    this.logger.info('[dsh-chatgpt-subscription] OAuth credentials cleared')
```

</details>

#### 缺口

- 相对于原客户端的误选率、恢复时间和任务账单未知
  **影响**：假设不支持宣称可节省开支或形成长期采用
  **进一步探讨**：统一任务、模型、账户与费用阈值后测真实结果

[返回分类](../../views/categories/INFRASTRUCTURE.md) · [返回首页](../../../README.md)
