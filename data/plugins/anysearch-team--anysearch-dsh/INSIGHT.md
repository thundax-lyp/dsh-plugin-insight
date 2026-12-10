# AnySearch for DSH

[返回分类](../../views/categories/RESEARCH-KNOWLEDGE.md) · [返回首页](../../../README.md)

源码版本：[fc8c3cb](https://github.com/anysearch-team/anysearch-dsh/tree/fc8c3cbabdf352b01b1faedb2d1780f2b479ccf9)

<!-- BEGIN META -->
[![GitHub ★ 717](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=717&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/anysearch-team/anysearch-dsh) [![npm 30d 14,370](https://img.shields.io/static/v1?label=npm+30d&message=14%2C370&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@anysearch/anysearch-dsh) [![最新发布 2026-10-10](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-10-10&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@anysearch/anysearch-dsh)
<!-- END META -->

> **功能**：让 DSH 原生网页搜索和抓取接入 AnySearch，并提供垂直检索及批量请求。

> **亮点**：[Q01](#research-q01) 与 [Q02](#research-q02) 将宿主搜索、结构化查询和批量回执接上同一服务。

> **主要限制**：[Q02](#research-q02) 的设置与实际验证不同，[Q03](#research-q03) 的远端额度和来源无法由界面保证。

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
  - [Q01 · 0.1.9 更新了什么使用入口？](#detail-section-11)
  - [Q02 · 检索与认证设置现在怎样生效？](#detail-section-12)
  - [Q03 · 调用成本与来源边界有何变化？](#detail-section-13)
  - [Q04 · 怎样证实搜索覆盖与新配置体验都有效？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：同时需要多个搜索角度或垂直领域结果的 DSH 使用者。

现有原生 provider 或手工查原文，再逐个组合搜索结果。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

**能力**

#### 可用能力

| 能力 | 用途 | 边界 |
| --- | --- | --- |
| 搜索和抓取 | 接入宿主原生名称 | 来源与质量来自外部 |
| 批量 | 单次工具发起多查询 | 取消不保证部分结果 |

**流程与依赖**

#### 启动与依赖

| 依赖 | 用途 | 缺失时 |
| --- | --- | --- |
| DSH 提供方和工具接口 | 加载原生搜索入口 | 无法完成接线 |
| 外部 AnySearch | 真实查询 | 网络、额度或授权失败 |

#### 启动步骤

| 步骤 | 动作 | 验收 |
| --- | --- | --- |
| 准备 | 选择非敏感查询样本 | 能核查原始来源 |
| 对照 | 单查和批量对比 | 记录有效来源及失败 |
| 退出 | 恢复原 provider | 独立排查不受影响 |

**效果与成本**

#### 成本

| 阶段 | 资源 | 人工与未知 |
| --- | --- | --- |
| 初次 | 服务配置 | 验证凭据和来源 |
| 持续 | 独立请求及模型 | 配额和人工用时未知 |

#### 效果

| 结果 | 证据 | 未知 |
| --- | --- | --- |
| 原生接入 | 注册搜索抓取 | 环境差异 |
| 批量和配置 | 逐项回执与新卡片 | 真实结果和来源可用性 |

> **思考**：[Q02](#research-q02) 的设置与实际验证不同，[Q03](#research-q03) 的远端额度和来源无法由界面保证。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01) 与 [Q02](#research-q02) 将宿主搜索、结构化查询和批量回执接上同一服务。

[Q02](#research-q02) 使用活凭据读取和按引用取消冷却，批量错误逐项返回。

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q02](#research-q02) 的设置与实际验证不同，[Q03](#research-q03) 的远端额度和来源无法由界面保证。

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q04](#research-q04) 保留少量非敏感样本试用，来源和额度独立核验。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

0.1.9 主要调整配置界面，复核既有搜索、凭据与批量链。未执行目标服务或页面。

- 已检查：作者 README、包清单、源码路径 cordis.patch.yml、package.json、src/index.ts、CHANGELOG.md、src/client/index.tsx、src/tools/batch.ts、README.md 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：与最后成功源码 d20ab97727b36b4341977e53d7c9b7d2e93d3d03 对照。未安装、查询外部服务、访问凭据或判断实际额度。
- 下一步：在隔离宿主验证两处设置状态和固定搜索对照。

**分析版本**

- **仓库**：[anysearch-team/anysearch-dsh](https://github.com/anysearch-team/anysearch-dsh)
- **版本号**：0.1.9（[固定提交 fc8c3cb](https://github.com/anysearch-team/anysearch-dsh/tree/fc8c3cbabdf352b01b1faedb2d1780f2b479ccf9)）
- **版本日期**：2026-12-09（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q04](#research-q04) 对照状态分显及来源、失败是否便于人工核查。

在隔离宿主验证两处设置状态和固定搜索对照。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 10 | 2715 | — | — | 29697 |
| .js | source | 13 | 3974 | 3754 | 266 | — |
| .mjs | source | 8 | 880 | 745 | 86 | — |
| .ts | source | 19 | 4069 | 3352 | 419 | — |
| .tsx | source | 7 | 1770 | 1535 | 87 | — |
| .ts | test | 7 | 3690 | 3278 | 138 | — |
| .mjs | test | 1 | 41 | 25 | 9 | — |

</details>

**活跃度**

[![Issue 未关闭 2](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=2&color=737b86&logo=github)](https://github.com/anysearch-team/anysearch-dsh/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 3](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=3&color=737b86&logo=github)](https://github.com/anysearch-team/anysearch-dsh/issues?q=is%3Aissue+created%3A2026-11-10T03%3A23%3A35.372Z..2026-12-10T03%3A23%3A35.372Z) [![近30天关闭 3](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=3&color=737b86&logo=github)](https://github.com/anysearch-team/anysearch-dsh/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-10T03%3A23%3A35.372Z..2026-12-10T03%3A23%3A35.372Z)



统计日期：2026-12-10。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：对照新版配置入口和既有检索行为。

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 0.1.9 更新了什么使用入口？

**研究主题**：场景与需求、贡献与相对优势

#### 完整回答

上次原生搜索与抓取接口接入的结论仍适用，根补丁指定 AnySearch 为搜索和抓取提供方。0.1.9 的重点为 API key 页面与 native-provider 卡的布局、宿主设计 token 和设置入口；账号状态的展示易用性要用实际宿主验证。没有证据证明远端索引和来源覆盖改变。

#### 证据与依据

**依据 1 · 源码核查**：[cordis.patch.yml:1-10](https://github.com/anysearch-team/anysearch-dsh/blob/fc8c3cbabdf352b01b1faedb2d1780f2b479ccf9/cordis.patch.yml#L1-L10)

选择搜索和抓取提供方。

<details>
<summary>查看原文（10行）</summary>

```text
- id: web
  config:
    searchProvider: anysearch
    fetchProvider: anysearch

- insert:
    - id: web-search-anysearch
      name: '@anysearch/anysearch-dsh'
      config:
        apiKeyEnv: ANYSEARCH_API_KEY
```

</details>

**依据 2 · 源码核查**：[src/index.ts:264-275](https://github.com/anysearch-team/anysearch-dsh/blob/fc8c3cbabdf352b01b1faedb2d1780f2b479ccf9/src/index.ts#L264-L275)

实际注册原生提供方和额外工具。

<details>
<summary>查看原文（12行）</summary>

```text
  // Host Remote for the Settings/Plugins UI: read-only status snapshot + explicit
  // user-triggered connectivity/credential verification.
  void new AnySearchStatusService(ctx, client)
  ctx.web.registerSearchProvider(new AnySearchProvider(client))
  ctx.web.registerFetchProvider(new AnySearchFetchProvider(client))
  if (ctx.tools.get('web_fetch') === undefined) {
    registerFallbackFetch(ctx)
  }
  registerCapabilitiesTool(ctx, client)
  const readBudget = (): number => maxRenderedContentCharsOf(config)
  registerBatchSearchTool(ctx, client, readBudget)
  registerAdvancedSearchTool(ctx, client, readBudget)
```

</details>

**依据 3 · 作者声明**：[CHANGELOG.md:3-19](https://github.com/anysearch-team/anysearch-dsh/blob/fc8c3cbabdf352b01b1faedb2d1780f2b479ccf9/CHANGELOG.md#L3-L19)

发布记录的界面分工。

<details>
<summary>查看原文（17行）</summary>

```text
## 0.1.9 — 2026-12-09

### Changed

- Both plugin surfaces now speak the host's card language. The API-key row page
  and the native-provider card share one hairline card
  (`--dsw-alias-border-l2`, `--dsw-radius-lg`, 14px padding, 10px gap) around a
  sunken body (`--dsw-alias-interactive-bg-hover`, `--dsw-radius-md`, 12px
  padding): a 13px/600 title with a 12px/1.5 tertiary hint, the editable field
  inside the card, and Save after it with Clear as a quiet 12px text action.
- The provider card keeps its title row and moves the state into one lead line,
  a native description-list facts grid (max-content label column, baseline
  alignment, 14px column gap) and one note — the same structure the host's
  status cards use.
- Every colour, radius and border is a host token. No hex fallback, and the
  page's class names carry this package's prefix so they cannot claim another
  plugin's namespace.
```

</details>

#### 缺口

- 未运行本机界面
  **影响**：当前宿主渲染和使用体验未知
  **进一步探讨**：对照设置页及提供方卡的状态。

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 检索与认证设置现在怎样生效？

**研究主题**：功能与机制、工程质量与复用

#### 完整回答

宿主按每次操作解析 credential 和 baseURL，相关引用更新通知会令客户端清除认证冷却状态。客户端用宿主管理的 set/unset，连接验证是单独动作，保存成功不能当成远端接受。普通查询仍走原生提供方，旧回执语义仍可追踪，批量通常保留 index、requestId 与成功失败项目，主动取消则抛出，不保证返回部分批结果。

#### 证据与依据

**依据 1 · 源码核查**：[src/index.ts:239-275](https://github.com/anysearch-team/anysearch-dsh/blob/fc8c3cbabdf352b01b1faedb2d1780f2b479ccf9/src/index.ts#L239-L275)

活配置、凭据失效与注册。

<details>
<summary>查看原文（37行）</summary>

```text
export function apply(ctx: Context, config: RunningConfig): void {
  // All three config fields are volatile: read per operation so settings edits
  // apply immediately without restarting the plugin.
  const resolved = resolveConfig(config)
  const client = new AnySearchClient({
    resolveCredential: async () => {
      const reference = credentialReferenceOf(config)
      return { key: (await ctx.credentials.resolve(credentialRef(reference)))?.value, reference }
    },
    resolveBaseURL: () => baseURLOf(config),
    baseURL: resolved.baseURL,
  })
  // Immediate 0-second recovery: when the Host credential provider notifies that
  // the referenced secret changed (via UI Save/Clear, CLI, or file reload), clear
  // any active 401/403 cooldown and advance the credential epoch right away.
  const eventBus = ctx as unknown as {
    on?: (event: string, listener: (ref: string) => void) => () => void
  }
  if (typeof eventBus.on === 'function') {
    eventBus.on('credentials/reference-updated', (ref: string) => {
      if (ref === credentialReferenceOf(config)) {
        client.invalidateCredential()
      }
    })
  }
  // Host Remote for the Settings/Plugins UI: read-only status snapshot + explicit
  // user-triggered connectivity/credential verification.
  void new AnySearchStatusService(ctx, client)
  ctx.web.registerSearchProvider(new AnySearchProvider(client))
  ctx.web.registerFetchProvider(new AnySearchFetchProvider(client))
  if (ctx.tools.get('web_fetch') === undefined) {
    registerFallbackFetch(ctx)
  }
  registerCapabilitiesTool(ctx, client)
  const readBudget = (): number => maxRenderedContentCharsOf(config)
  registerBatchSearchTool(ctx, client, readBudget)
  registerAdvancedSearchTool(ctx, client, readBudget)
```

</details>

**依据 2 · 源码核查**：[src/client/index.tsx:198-229](https://github.com/anysearch-team/anysearch-dsh/blob/fc8c3cbabdf352b01b1faedb2d1780f2b479ccf9/src/client/index.tsx#L198-L229)

宿主写入与界面验证。

<details>
<summary>查看原文（32行）</summary>

```text
  const buildActions = (): ClientActions => ({
    t,
    describe: (ref: string) => readCredential(ctx, ref),
    setKey: async (ref: string, value: string) => {
      unwrap(await credentialsSeam(ctx).set(ref, value), 'credentials.set')
    },
    clearKey: async (ref: string) => {
      unwrap(await credentialsSeam(ctx).unset(ref), 'credentials.unset')
    },
    subscribeCredentialChanges: (listener: (ref: string) => void) => {
      credentialListeners.add(listener)
      return () => {
        credentialListeners.delete(listener)
      }
    },
    subscribeStatusRemote: (listener: () => void) => {
      statusRemoteListeners.add(listener)
      return () => {
        statusRemoteListeners.delete(listener)
      }
    },
    getConfigForms: () => activeConfigForms,
    subscribeConfigForms: (listener: () => void) => {
      configFormsListeners.add(listener)
      return () => {
        configFormsListeners.delete(listener)
      }
    },
    loadStatus,
    verifyConnection,
    isStatusReady: () => (activeStatusRemote ?? resolveStatusRemote(ctx)) !== undefined,
    isVerifyReady: () => typeof (activeStatusRemote ?? resolveStatusRemote(ctx))?.verify === 'function',
```

</details>

**依据 3 · 源码核查**：[src/tools/batch.ts:233-264](https://github.com/anysearch-team/anysearch-dsh/blob/fc8c3cbabdf352b01b1faedb2d1780f2b479ccf9/src/tools/batch.ts#L233-L264)

多请求成功、失败和取消。

<details>
<summary>查看原文（32行）</summary>

```text
export async function executeBatchSearch(
  client: AnySearchClient,
  parsed: AnySearchBatchItem[],
  signal: AbortSignal,
  maxRenderedContentChars: number,
): Promise<AnySearchBatchOutput> {
  const items = await Promise.all(parsed.map(async (item, index): Promise<AnySearchBatchSuccess | AnySearchBatchFailure> => {
    try {
      const response = await client.search(item.request, signal)
      return {
        index,
        query: item.request.query,
        ok: true,
        ...response.requestId === undefined ? {} : { requestId: response.requestId },
        results: canonicalSearchResults(response.results, item.includeContent),
        metadata: response.metadata,
      }
    } catch (error: unknown) {
      if (error instanceof AnySearchClientError && error.kind === 'aborted') throw error
      return batchFailure(index, item.request.query, error)
    }
  }))
  const failed = items.filter(item => !item.ok).length
  return {
    items,
    summary: { total: items.length, succeeded: items.length - failed, failed },
    renderedContentTruncated: parsed.reduce((total, item, index) => {
      const result = items[index]
      if (result === undefined || !result.ok) return total
      return total + renderableContentCharacters(result.results, item.includeContent)
    }, 0) > maxRenderedContentChars,
  }
```

</details>

#### 缺口

- 未验证宿主更新事件和真实连通
  **影响**：热生效及状态一致性依赖宿主
  **进一步探讨**：用虚构引用做写入事件与错误对照。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 调用成本与来源边界有何变化？

**研究主题**：依赖、兼容与流程、缺陷与关键质疑、效果与总成本

#### 完整回答

旧稿匿名额度、远端服务依赖、URL 可追溯性、五项独立请求等边界均需继续核对。新版界面以规范卡片呈现凭据与连接，不能保证其状态代表当前配额。普通结果仍应回原文；无 URL 结构结果须标来源未知。新卡和预算只是呈现及给模型的正文范围，不代表访问费用或结果准确。

#### 证据与依据

**依据 1 · 源码核查**：[README.md:36-58](https://github.com/anysearch-team/anysearch-dsh/blob/fc8c3cbabdf352b01b1faedb2d1780f2b479ccf9/README.md#L36-L58)

远端身份和使用条件。

<details>
<summary>查看原文（23行）</summary>

```text
No API key is required for a quick start. Requests use AnySearch's anonymous quota until you configure one.

## What you get

- Through Harness's built-in `web_search`, AnySearch returns results with titles, snippets, and URLs for easy citation.
- Through Harness's built-in `web_fetch`, AnySearch Extract retrieves and cleans the content of a specific public HTTP(S) URL.
- Discover searchable domains, vertical categories, and supported parameters in real time, then run advanced searches using tags, regions, languages, and structured parameters.
- Run one to five searches concurrently; an individual failure does not affect the other results.
- Advanced search preserves useful structured results without source URLs, while page-backed results can return cleaned content on demand.
- **Settings → AnySearch** manages the key, shows a read-only runtime status snapshot, and reports or switches the native `web_search` / `web_fetch` providers.

## Optional API key

Try it without an API key.

Sign up for an AnySearch account and configure an API key to get 1,000 free search calls per day.

Anonymous access is a trial, not an automatically provisioned account. When its daily quota is exhausted, the plugin returns an actionable error with the sign-up link; register and configure a key to continue.

Sign up or sign in at [anysearch.com](https://anysearch.com), then visit [API Keys](https://www.anysearch.com/console/api-keys) to get one. There are two ways to store it.

**From the GUI (recommended):** open **Settings → AnySearch** (or **Plugins → `@anysearch/anysearch-dsh` → `web-search-anysearch` → Configure**) and paste the key into the API Key field. The page writes the key into DSH's managed credentials document — never into a configuration file — under the reference the row itself names (`apiKeyEnv`, `ANYSEARCH_API_KEY` by default), and it follows that reference if you re-point it. Clearing works from the same page; an environment-provided key is shown as such and must be removed from the environment instead.

```

</details>

**依据 2 · 源码核查**：[src/tools/batch.ts:239-263](https://github.com/anysearch-team/anysearch-dsh/blob/fc8c3cbabdf352b01b1faedb2d1780f2b479ccf9/src/tools/batch.ts#L239-L263)

并行请求和文本渲染预算。

<details>
<summary>查看原文（25行）</summary>

```text
  const items = await Promise.all(parsed.map(async (item, index): Promise<AnySearchBatchSuccess | AnySearchBatchFailure> => {
    try {
      const response = await client.search(item.request, signal)
      return {
        index,
        query: item.request.query,
        ok: true,
        ...response.requestId === undefined ? {} : { requestId: response.requestId },
        results: canonicalSearchResults(response.results, item.includeContent),
        metadata: response.metadata,
      }
    } catch (error: unknown) {
      if (error instanceof AnySearchClientError && error.kind === 'aborted') throw error
      return batchFailure(index, item.request.query, error)
    }
  }))
  const failed = items.filter(item => !item.ok).length
  return {
    items,
    summary: { total: items.length, succeeded: items.length - failed, failed },
    renderedContentTruncated: parsed.reduce((total, item, index) => {
      const result = items[index]
      if (result === undefined || !result.ok) return total
      return total + renderableContentCharacters(result.results, item.includeContent)
    }, 0) > maxRenderedContentChars,
```

</details>

**依据 3 · 源码核查**：[src/index.ts:264-274](https://github.com/anysearch-team/anysearch-dsh/blob/fc8c3cbabdf352b01b1faedb2d1780f2b479ccf9/src/index.ts#L264-L274)

连接诊断和工具各自产生。

<details>
<summary>查看原文（11行）</summary>

```text
  // Host Remote for the Settings/Plugins UI: read-only status snapshot + explicit
  // user-triggered connectivity/credential verification.
  void new AnySearchStatusService(ctx, client)
  ctx.web.registerSearchProvider(new AnySearchProvider(client))
  ctx.web.registerFetchProvider(new AnySearchFetchProvider(client))
  if (ctx.tools.get('web_fetch') === undefined) {
    registerFallbackFetch(ctx)
  }
  registerCapabilitiesTool(ctx, client)
  const readBudget = (): number => maxRenderedContentCharsOf(config)
  registerBatchSearchTool(ctx, client, readBudget)
```

</details>

#### 缺口

- 未查询真实价格和匿名配额
  **影响**：每日总支出与来源质量未证
  **进一步探讨**：用可控非敏感问题核对结果可引用性和请求数。

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 怎样证实搜索覆盖与新配置体验都有效？

**研究主题**：新假设与验证、采用判断

#### 完整回答

维持上次少量查询试用。用户可比较原生 provider 和 AnySearch 的同一问题，记录准确出处、无 URL 项、去重后关键来源和请求个数；再用模拟认证失败检查设置页与原生卡能否区分未设置、保存成功、连接失败。假设是并列来源与失败回执可减少误读；若没有改善，保留原 provider。

#### 证据与依据

**依据 1 · 源码核查**：[src/index.ts:251-268](https://github.com/anysearch-team/anysearch-dsh/blob/fc8c3cbabdf352b01b1faedb2d1780f2b479ccf9/src/index.ts#L251-L268)

凭据更新与验证入口区分。

<details>
<summary>查看原文（18行）</summary>

```text
  // Immediate 0-second recovery: when the Host credential provider notifies that
  // the referenced secret changed (via UI Save/Clear, CLI, or file reload), clear
  // any active 401/403 cooldown and advance the credential epoch right away.
  const eventBus = ctx as unknown as {
    on?: (event: string, listener: (ref: string) => void) => () => void
  }
  if (typeof eventBus.on === 'function') {
    eventBus.on('credentials/reference-updated', (ref: string) => {
      if (ref === credentialReferenceOf(config)) {
        client.invalidateCredential()
      }
    })
  }
  // Host Remote for the Settings/Plugins UI: read-only status snapshot + explicit
  // user-triggered connectivity/credential verification.
  void new AnySearchStatusService(ctx, client)
  ctx.web.registerSearchProvider(new AnySearchProvider(client))
  ctx.web.registerFetchProvider(new AnySearchFetchProvider(client))
```

</details>

**依据 2 · 源码核查**：[src/tools/batch.ts:239-263](https://github.com/anysearch-team/anysearch-dsh/blob/fc8c3cbabdf352b01b1faedb2d1780f2b479ccf9/src/tools/batch.ts#L239-L263)

请求回执结构。

<details>
<summary>查看原文（25行）</summary>

```text
  const items = await Promise.all(parsed.map(async (item, index): Promise<AnySearchBatchSuccess | AnySearchBatchFailure> => {
    try {
      const response = await client.search(item.request, signal)
      return {
        index,
        query: item.request.query,
        ok: true,
        ...response.requestId === undefined ? {} : { requestId: response.requestId },
        results: canonicalSearchResults(response.results, item.includeContent),
        metadata: response.metadata,
      }
    } catch (error: unknown) {
      if (error instanceof AnySearchClientError && error.kind === 'aborted') throw error
      return batchFailure(index, item.request.query, error)
    }
  }))
  const failed = items.filter(item => !item.ok).length
  return {
    items,
    summary: { total: items.length, succeeded: items.length - failed, failed },
    renderedContentTruncated: parsed.reduce((total, item, index) => {
      const result = items[index]
      if (result === undefined || !result.ok) return total
      return total + renderableContentCharacters(result.results, item.includeContent)
    }, 0) > maxRenderedContentChars,
```

</details>

#### 缺口

- 没有真实搜索和可引用性对照
  **影响**：无实测净价值
  **进一步探讨**：用固定查询集进行两组对照。

[返回分类](../../views/categories/RESEARCH-KNOWLEDGE.md) · [返回首页](../../../README.md)
