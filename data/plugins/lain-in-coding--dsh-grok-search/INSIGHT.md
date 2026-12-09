# DSH Grok Search

[返回分类](../../views/categories/RESEARCH-KNOWLEDGE.md) · [返回首页](../../../README.md)

源码版本：[039a1c0](https://github.com/Lain-in-coding/dsh-grok-search/tree/039a1c048cb74e62ed8bce25710771395750f8c6)

<!-- BEGIN META -->
[![GitHub ★ 143](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=143&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/Lain-in-coding/dsh-grok-search) [![npm 30d 3,629](https://img.shields.io/static/v1?label=npm+30d&message=3%2C629&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-grok-search) [![最新发布 2026-11-27](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-27&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-grok-search)
<!-- END META -->

> **功能**：在 DSH 的网页搜索入口组合主搜索与补充来源，记录实际结果来源及回退。

> **亮点**：同一 DSH 搜索入口可按配置降级并反馈来源。[Q01](#research-q01) [Q02](#research-q02)

> **主要限制**：外部查询传输、实时费用和宿主兼容仍需单独核对。[Q02](#research-q02) [Q03](#research-q03)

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
  - [Q01 · 插件以什么身份接管搜索？](#detail-section-11)
  - [Q02 · 主搜索失败后怎样处理？](#detail-section-12)
  - [Q03 · 配置、日志和账户依赖在哪里？](#detail-section-13)
  - [Q04 · 什么时候值得试用？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：需要在 DSH 中连续做公开资料检索，且外部搜索供应方偶尔无结果或超时。

使用 DSH 官方搜索，失败时人工改用另一供应方。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 搜索接管 | 同一工具入口 | 兼容宿主 |
| 回退 | 主源失败尝试下一来源 | 受配置和预算限制 |
| 记录 | 区分结果来源和状态 | 供应方费用须核对 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| 兼容 DSH 与 Node | 必需 | 注册搜索供应方 | 回到宿主搜索 |
| 至少一个可用供应方 | 实际查询 | 连接搜索服务 | 无法获取结果 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 验证 | 配置隔离账号 | 可查公开查询 |
| 核对 | 故障时核验备用出处 | 记录用量与实际提供方 |
| 退出 | 停用插件 | 宿主搜索恢复 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次 | 测试账户 | 验证注册和配置 | 版本未实测 |
| 持续 | 各 API 实际费用 | 检查来源 | 报价和消耗未知 |
| 退出 | 依赖原有宿主 | 关闭插件 | 待核对恢复 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 搜索连续性 | 预算内回退 | 可用性提升幅度 |
| 过程追溯 | 有界记录与分类 | 实际账单一致性 |

> **思考**：外部查询传输、实时费用和宿主兼容仍需单独核对。[Q02](#research-q02) [Q03](#research-q03)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：同一 DSH 搜索入口可按配置降级并反馈来源。[Q01](#research-q01) [Q02](#research-q02)

全链路时间预算、复制记录与外部结果来源提供验证切面。

<a id="detail-section-5"></a>

### 1.4 主要限制

外部查询传输、实时费用和宿主兼容仍需单独核对。[Q02](#research-q02) [Q03](#research-q03)

<a id="detail-section-6"></a>

### 1.5 使用建议

先使用隔离账户和公开查询验证再决定是否作为常用入口。[Q04](#research-q04)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

已固定入口、路由、预算和日志源码。未执行目标、宿主或外部查询。

- 已检查：作者 README、包清单、源码路径 README.md、cordis.patch.yml、package.json、src/core/routed-search.mjs、src/core/search-log.mjs、src/index.mjs 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：源码的提供器、路由、日志及接入边界。
- 下一步：在独立 profile 对照成功、超时、取消和不可用。

**分析版本**

- **仓库**：[Lain-in-coding/dsh-grok-search](https://github.com/Lain-in-coding/dsh-grok-search)
- **版本号**：0.4.5（[固定提交 039a1c0](https://github.com/Lain-in-coding/dsh-grok-search/tree/039a1c048cb74e62ed8bce25710771395750f8c6)）
- **版本日期**：2026-11-27（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

可信备用源可能减少失败重试；按相同搜索题比较可核验来源与实际开支。[Q04](#research-q04)

在独立 profile 对照成功、超时、取消和不可用。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 4 | 902 | — | — | 22274 |
| .mjs | example | 9 | 1907 | 1837 | 65 | — |
| .mjs | source | 124 | 43736 | 41647 | 1362 | — |
| .js | source | 3 | 9296 | 9149 | 157 | — |
| .mjs | test | 62 | 38609 | 36615 | 501 | — |
| .js | test | 9 | 3015 | 2952 | 67 | — |

</details>

**活跃度**

[![Issue 未关闭 3](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=3&color=737b86&logo=github)](https://github.com/Lain-in-coding/dsh-grok-search/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 3](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=3&color=737b86&logo=github)](https://github.com/Lain-in-coding/dsh-grok-search/issues?q=is%3Aissue+created%3A2026-11-09T02%3A26%3A15.955Z..2026-12-09T02%3A26%3A15.955Z) [![近30天关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/Lain-in-coding/dsh-grok-search/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-09T02%3A26%3A15.955Z..2026-12-09T02%3A26%3A15.955Z)



统计日期：2026-12-09。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：普通 DSH 网页搜索何时换路，来源、消耗和配置如何核验？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 插件以什么身份接管搜索？

**研究主题**：场景与需求、功能与机制、贡献与相对优势

#### 完整回答

插件由 Cordis 补丁加载，并用 Web 服务的注册接口提供统一搜索。正常调用捕获当前工具路由，在插件 fiber 内管理清理，取消与普通提供方错误分别处理。同一个工具入口因配置可发往 Grok 或受支持的补充来源，减少手工切换搜索界面。

#### 证据与依据

**依据 1 · 源码核查**：[cordis.patch.yml:1-3](https://github.com/Lain-in-coding/dsh-grok-search/blob/039a1c048cb74e62ed8bce25710771395750f8c6/cordis.patch.yml#L1-L3)

实际挂载本包。

```text
- insert:
    - id: grok-search
      name: dsh-grok-search
```

**依据 2 · 源码核查**：[src/index.mjs:62-96](https://github.com/Lain-in-coding/dsh-grok-search/blob/039a1c048cb74e62ed8bce25710771395750f8c6/src/index.mjs#L62-L96)

搜索提供器、作用域和错误转换。

<details>
<summary>查看原文（35行）</summary>

```text
    ...core.provider,
    available: routed.available,
    // The host passes only (request, signal); the origin is fixed here.
    search: (request, signal) => routed.search(request, signal, 'search', callRoutes?.capture() ?? null),
  };
  // 注册和回收均属于当前插件 fiber，没有借根上下文遗留效果。
  ctx.effect(() => dispose);
  ctx.provide('grokSearchCore', {
    snapshot: () => ({ ...core.snapshot(), routeExecutor: routed.snapshot() }),
    programSnapshot: () => program?.snapshot() ?? null,
    testSearch: (request, signal) => routed.search(request, signal, 'test'),
    testGrok: routed.testGrok,
    scheduleDiagnosis: routed.scheduleDiagnosis,
    routeSnapshot: routed.routeSnapshot,
    searchLog: routed.searchLog,
    budgetMs: config.budgetMs ?? 120_000,
    dispose,
    registerDiagnosticCancellation(cancel) {
      if (typeof cancel !== 'function') throw new TypeError('A diagnosis cancellation callback is required.');
      diagnosticCancellers.add(cancel);
      return () => diagnosticCancellers.delete(cancel);
    },
    releaseBarrier,
  });
  ctx.web.registerSearchProvider({
    ...provider,
    async search(request, signal) {
      try { return await provider.search(request, signal); }
      catch (error) {
        if (signal?.aborted && error === signal.reason) throw error;
        if (error instanceof GrokSearchError) throw new WebError(error.message, error.code);
        throw new WebError('Grok 查询失败，请检查程序和配置。', 'GROK_SEARCH_FAILED');
      }
    },
  });
```

</details>

#### 缺口

- 未检查实际宿主搜索注册优先级
  **影响**：可能受其他同类插件影响
  **进一步探讨**：在干净 profile 核对可用搜索方

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 主搜索失败后怎样处理？

**研究主题**：功能与机制、缺陷与关键质疑、工程质量与复用

#### 完整回答

主后端和补充搜索共用请求预算与队列，预留备用阶段时间；取消后的请求不继续向备用源发送。没有允许的回退路径或可用预算时返回错误。返回结果的供应方字段用于区分实际来源，备用上游调用及对应费用仍受外部服务行为影响。

#### 证据与依据

**依据 1 · 源码核查**：[src/core/routed-search.mjs:67-76](https://github.com/Lain-in-coding/dsh-grok-search/blob/039a1c048cb74e62ed8bce25710771395750f8c6/src/core/routed-search.mjs#L67-L76)

使用保留结果来源构造路由。

<details>
<summary>查看原文（10行）</summary>

```text
    const fallback = provenance.fallbackProviders;
    // The top-level "source_fallback" is not a supplier. The exact per-source
    // *_fallback labels identify suppliers of retained results, not attempts.
    const served = fallback.length === 1 ? fallback[0] : provenance.resultProviders.length === 1
      && provenance.resultProviders[0] === 'grok' && provenance.resultProvidersComplete ? 'grok' : 'grok-sources';
    const primary = nativeFallbackFailure(diagnostic);
    return primary
      ? { outcome: 'ok', served, fallbackUsed: true, failures: [], ...details,
        grokCode: primary.code, ...(primary.details ? { primaryFailure: primary.details } : {}) }
      : { outcome: 'ok', served: 'grok', grokCode: null, fallbackUsed: false, failures: [], ...details };
```

</details>

**依据 2 · 源码核查**：[src/core/routed-search.mjs:124-146](https://github.com/Lain-in-coding/dsh-grok-search/blob/039a1c048cb74e62ed8bce25710771395750f8c6/src/core/routed-search.mjs#L124-L146)

补充来源和主搜索时段预算。

<details>
<summary>查看原文（23行）</summary>

```text
      const sourceState = fallbackState(config);
      const available = sourceState?.available === true;
      token.trace?.planned?.([...(grokEnabled ? ['grok'] : []), ...(available && Array.isArray(sourceState.enabled) ? sourceState.enabled : [])]);
      if (!grokEnabled) {
        try {
          const result = await sourceRouter.search({ ...sourceInput, reason: 'grok-disabled' });
          signal?.throwIfAborted();
          const output = bounded(result, maxChars, request.maxResults);
          record(origin, fromSources(result, 'DISABLED'));
          return output;
        } catch (error) {
          if (!signal?.aborted) record(origin, { outcome: 'failed', served: null, grokCode: 'DISABLED',
            fallbackUsed: false, failures: failureRows(error?.details?.failures), code: codeOf(error) });
          throw error;
        }
      }
      let primary, primaryDetails;
      const stage = new AbortController();
      const workMs = Math.max(0, remainingMs());
      const reserve = available ? Math.min(30_000, workMs / 4) : 0;
      const stageTimer = reserve > 0 ? setTimeout(() => stage.abort(new GrokSearchError(
        'GROK_STAGE_TIMEOUT', '主搜索未在当前阶段返回，已转交备用来源。')), Math.max(1, workMs - reserve)) : null;
      const primarySignal = reserve > 0 ? AbortSignal.any([signal, stage.signal]) : signal;
```

</details>

**依据 3 · 源码核查**：[src/core/routed-search.mjs:167-223](https://github.com/Lain-in-coding/dsh-grok-search/blob/039a1c048cb74e62ed8bce25710771395750f8c6/src/core/routed-search.mjs#L167-L223)

取消、降级和整个链路的队列时间。

<details>
<summary>查看原文（57行）</summary>

```text
        onCall({ provider: 'grok', result: signal?.aborted && isCancellation(signal.reason, true)
          && error?.code !== 'GROK_PROCESS_REAP_FAILED' ? 'cancelled' : 'failed', code: codeOf(error) });
        // An uncertain owned-process exit is not an upstream failure. Keep the
        // error (and whenExited proof) intact so the outer executor holds its
        // faulted slot instead of hiding it behind an otherwise valid source.
        if (error?.code === 'GROK_PROCESS_REAP_FAILED') {
          record(origin, { outcome: 'failed', served: null, grokCode: error.code,
            fallbackUsed: false, failures: [], code: error.code });
          throw error;
        }
        if (signal?.aborted) throw signal.reason;
        primary = error;
        primaryDetails = primaryDiagnosticFailure(error?.details)?.details;
      } finally { clearTimeout(stageTimer); }
      if (!available) {
        record(origin, { outcome: 'failed', served: null, grokCode: codeOf(primary), fallbackUsed: false,
          failures: [], code: codeOf(primary), ...(primaryDetails ? { primaryFailure: primaryDetails } : {}) });
        throw primary instanceof GrokSearchError ? primary
          : new GrokSearchError('GROK_SEARCH_FAILED', 'Grok 查询失败，请检查程序和配置。');
      }
      try {
        checkExecution(request);
        const result = await sourceRouter.search({ ...sourceInput, reason: 'grok-unavailable' });
        signal?.throwIfAborted();
        const output = bounded(result, maxChars, request.maxResults);
        record(origin, { ...fromSources(result, codeOf(primary)), ...(primaryDetails ? { primaryFailure: primaryDetails } : {}) });
        return output;
      } catch (fallbackError) {
        // A zero fallback budget is not a source failure: nothing was sent, so
        // the Grok failure itself remains the outcome, as with no source at all.
        if (fallbackError?.code === 'FALLBACK_SOURCES_ZERO' && !signal?.aborted) {
          record(origin, { outcome: 'failed', served: null, grokCode: codeOf(primary), fallbackUsed: false,
            failures: [], code: codeOf(primary), ...(primaryDetails ? { primaryFailure: primaryDetails } : {}) });
          throw primary instanceof GrokSearchError ? primary
            : new GrokSearchError('GROK_SEARCH_FAILED', 'Grok 查询失败，请检查程序和配置。');
        }
        // Keep the primary failure next to the per-source codes; both are
        // fixed, secret-free messages produced by this plugin.
        if (fallbackError?.code === 'SOURCE_ALL_FAILED' && Array.isArray(fallbackError.details?.failures)) {
          fallbackError.details.failures.unshift({ provider: 'grok',
            code: typeof primary?.code === 'string' ? primary.code : 'GROK_SEARCH_FAILED',
            message: primary instanceof GrokSearchError ? primary.message : 'Grok 查询失败。',
            ...(primaryDetails ? { primaryFailure: primaryDetails } : {}) });
        }
        if (!signal?.aborted) record(origin, { outcome: 'failed', served: null, grokCode: codeOf(primary),
          fallbackUsed: false, code: codeOf(fallbackError),
          ...(primaryDetails ? { primaryFailure: primaryDetails } : {}),
          failures: failureRows(fallbackError?.details?.failures).filter(item => item.provider !== 'grok') });
        throw fallbackError;
      }
  }
  // One queue/time budget covers Grok and every fallback attempt, including
  // sources-only requests. The nested Grok executor retains process ownership.
  const executor = createSearchExecutor({
    // A host batch may contain ten queries. Leave bounded room for a batch
    // alongside existing work without increasing upstream concurrency.
    budgetMs, cleanupMs, maxRunning: 1, maxQueued: 16,
```

</details>

#### 缺口

- 实际服务拒绝、延迟和来源覆盖未测
  **影响**：未知可用性与重试消耗
  **进一步探讨**：用同一查询诱发成功、取消、超时和无可用源

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 配置、日志和账户依赖在哪里？

**研究主题**：依赖、兼容与流程、工程质量与复用、缺陷与关键质疑

#### 完整回答

包声明最低 Node 22 与 DSH 0.2.1-rc.2。用户可配 Grok，也可单独使用补充来源；各选项由所配服务提供实际联网搜索。插件在本地组织最近记录，并区分正常、补充来源、回退及被取消；用这些状态能核对路线，实际账单仍由账户供应方确定。

#### 证据与依据

**依据 1 · 源码核查**：[package.json:1-10](https://github.com/Lain-in-coding/dsh-grok-search/blob/039a1c048cb74e62ed8bce25710771395750f8c6/package.json#L1-L10)

包版本和宿主声明。

<details>
<summary>查看原文（10行）</summary>

```text
{
  "name": "dsh-grok-search",
  "version": "0.4.5",
  "icon": "icon.png",
  "type": "module",
  "description": "填写任一可用搜索来源的 API Key，开启插件即可接管网页搜索；支持共享配置、补充来源静默回退和即时恢复官方搜索。",
  "engines": {
    "node": ">=22.0.0",
    "dsh": ">=0.2.1-rc.2"
  },
```

</details>

**依据 2 · 作者声明**：[README.md:194-198](https://github.com/Lain-in-coding/dsh-grok-search/blob/039a1c048cb74e62ed8bce25710771395750f8c6/README.md#L194-L198)

作者列出的服务入口和权限边界。

```text
| Grok | 使用 xAI Grok 模型的主搜索服务 | 接口协议、Base URL、API Key、模型、网页/X 搜索 |
| Tavily | 补充搜索 | Base URL、多个 API Key |
| Exa、Firecrawl | 补充搜索 | Base URL、API Key |
| TinyFish | 补充搜索 | 搜索与抓取 Base URL、API Key |
| GitHub | 官方 API 读取指定 Issue、PR、Release | 默认关闭；公开链接可匿名读取，私有链接需要有权限的 Token；不参与搜索排序 |
```

**依据 3 · 源码核查**：[src/core/search-log.mjs:9-23](https://github.com/Lain-in-coding/dsh-grok-search/blob/039a1c048cb74e62ed8bce25710771395750f8c6/src/core/search-log.mjs#L9-L23)

有界日志和分类。

<details>
<summary>查看原文（15行）</summary>

```text
export function createSearchLog({ now = Date.now, capacity = 20, viewCapacity = 256, viewTtlMs = 10 * 60_000 } = {}) {
  if (!Number.isSafeInteger(capacity) || capacity < 1 || capacity > 20) throw new TypeError('Invalid search history capacity.');
  if (!Number.isSafeInteger(viewCapacity) || viewCapacity < 1 || viewCapacity > 4096) throw new TypeError('Invalid search history view capacity.');
  if (!Number.isSafeInteger(viewTtlMs) || viewTtlMs < 1) throw new TypeError('Invalid search history view lifetime.');
  let rows = [], generation = 0;
  const views = new Map();
  // Old clients mint UUIDs themselves. Keep a bounded, non-evicting table for
  // them: forgetting a revocation would make an old UUID appear new again.
  const legacyViews = new Map();
  const truncatedCalls = new WeakSet();
  const scopes = new WeakMap();
  const omittedCounts = new WeakMap(), settledOmitted = new WeakSet();
  const routeKind = route => route.cancelled ? 'cancelled' : route.outcome !== 'ok' ? 'failed'
    : route.grokCode === 'DISABLED' && !route.failures?.length ? 'sources' : route.fallbackUsed ? 'fallback' : 'ok';
  const routeReason = route => safeCode(route.code || (route.grokCode === 'DISABLED' ? '' : route.grokCode));
```

</details>

**依据 4 · 作者声明**：[README.md:305-318](https://github.com/Lain-in-coding/dsh-grok-search/blob/039a1c048cb74e62ed8bce25710771395750f8c6/README.md#L305-L318)

作者关于额度和本次用量的区别。

<details>
<summary>查看原文（14行）</summary>

```text
### 账户额度：打开弹窗自动查询

打开已配置的供应商弹窗即自动查询，30 秒内重开复用同一账户缓存，过期后自动刷新；也可以手动刷新。

| 来源 | 可查看内容 |
| --- | --- |
| Tavily | 套餐已用／剩余；当前 Key 限制更低时，在总额度旁提示 |
| Firecrawl | 团队余额 |
| TinyFish | 钱包余额 |
| Exa | 尚未接入普通 Key 余额接口，可从标题旁「服务控制台」查看 |

自定义 Base URL 同样尝试查询；失败时显示原因和已获得的 HTTP 状态，可点击重试，刷新失败时保留并标明上次结果。当前表单的 Base URL 和 Key 无需先保存即可查询，查询不写配置，取消不会保存草稿。「服务控制台」始终打开对应供应商的官方控制台，自定义服务的余额以该服务提供方为准。

**账户额度可能含其他应用的调用，不等于本次搜索消耗。** 日志只展示接口实际报告的消耗，缺失显示「未报告」，说明收在旁边的圆形提示图标中，不按余额差值推算。
```

</details>

#### 缺口

- 未用真实密钥验证日志、账单与配置同步
  **影响**：无法确认隐藏字段和收费差异
  **进一步探讨**：用隔离测试账户检查日志和供应方报告

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 什么时候值得试用？

**研究主题**：效果与总成本、采用判断、新假设与验证

#### 完整回答

备用搜索和结果来源信息可能减少主源中断后的手动换工具，耗时和查到可靠出处的比例仍需对照官方搜索。先仅开启有测试账户的来源，使用公开查询，记录路由、实际出处、总耗时和明确报告的用量。回退引入质量或费用明显恶化时停用该插件。

#### 证据与依据

**依据 1 · 作者声明**：[README.md:253-262](https://github.com/Lain-in-coding/dsh-grok-search/blob/039a1c048cb74e62ed8bce25710771395750f8c6/README.md#L253-L262)

日常搜索和诊断可能消耗额度。

<details>
<summary>查看原文（10行）</summary>

```text
只有真实搜索发生回退时，才显示「已静默回退」。

测试时显示已完成项、当前来源和等待秒数，可随时点击「停止测试」。每个独立请求遵守共享超时配置和插件预算，整轮逐项测试可能超过两分钟；空结果会明确标注，不当作 Key 失效。

真实搜索共用一次总预算（默认 120 秒，含排队与回收）。有可用备用来源时会预留回退时间，慢来源不会独占插件直接管理的回退窗口；全部未返回可用结果时明确结束，不无限重试，也不自动切到官方付费搜索。上游内部预取仍由 grok-search-rs 管理。

图标点亮表示已配置并开启，Key 可用性以测试结果为准。右上角图标与小圆点显示最近一次测试；出错来源短暂红边、轻颤，并显示简短原因，如 `403 · 访问被拒绝`。

**日常搜索拿到有效结果就停止；测试搜索会逐项检查。** 两者都可能消耗供应商额度，见[隐私与费用](#隐私与费用)。

```

</details>

**依据 2 · 作者声明**：[README.md:289-298](https://github.com/Lain-in-coding/dsh-grok-search/blob/039a1c048cb74e62ed8bce25710771395750f8c6/README.md#L289-L298)

作者说明仅重放已有记录。

<details>
<summary>查看原文（10行）</summary>

```text
<p align="center">
  <a href="https://raw.githubusercontent.com/Lain-in-coding/dsh-grok-search/main/docs/images/readme-040-log-detail.png"><img src="https://raw.githubusercontent.com/Lain-in-coding/dsh-grok-search/main/docs/images/readme-040-log-detail.png" alt="0.4.0 最近搜索演示：每个查询独立展示，展开一条回退记录可查看 Grok 失败、Tavily 成功及接口报告的消耗" width="960"></a>
  <br><sub>来源、结果与消耗放在同一条记录中；示例数据不代表真实账户或测试结论。点击查看高清原图。</sub>
</p>

### 链路回放：重新看一遍搜索路径

点击已完成记录的 **「回放」**，上方路由图会重现结果链路。回放只播放动画，**不重新搜索、不消耗额度、不修改配置或 Key 状态**。

内部回退依据 `grok-search-rs` 返回的标签展示实际供应商和官方图标；多来源结果分别展示，缺少标签时显示「来源未报告」。动画表达已知的结果路径，不还原原始网络时序，也不据此推算调用次数、使用的 Key 或费用。
```

</details>

**依据 3 · 源码核查**：[src/core/routed-search.mjs:218-224](https://github.com/Lain-in-coding/dsh-grok-search/blob/039a1c048cb74e62ed8bce25710771395750f8c6/src/core/routed-search.mjs#L218-L224)

共享预算及并发限制。

```text
  // One queue/time budget covers Grok and every fallback attempt, including
  // sources-only requests. The nested Grok executor retains process ownership.
  const executor = createSearchExecutor({
    // A host batch may contain ten queries. Leave bounded room for a batch
    // alongside existing work without increasing upstream concurrency.
    budgetMs, cleanupMs, maxRunning: 1, maxQueued: 16,
    snapshot: request => { checkExecution(request); return request?.[SEARCH_DIAGNOSTIC] ? {} : configuration(request); },
```

#### 缺口

- 没有固定任务同条件对照
  **影响**：无法确认减少失败是否抵消费用
  **进一步探讨**：比较原生搜索和单源、备用源的合格答案与实际用量

[返回分类](../../views/categories/RESEARCH-KNOWLEDGE.md) · [返回首页](../../../README.md)
