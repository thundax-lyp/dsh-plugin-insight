# dsh-free-search

[返回分类](../../views/categories/RESEARCH-KNOWLEDGE.md) · [返回首页](../../../README.md)

源码版本：[a798c4b](https://github.com/DDDMUC/dsh-free-search/tree/a798c4b9af251da6cce2ec8182838334619f97e7)

<!-- BEGIN META -->
[![GitHub ★ 1,832](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=1%2C832&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/DDDMUC/dsh-free-search) [![npm 30d 175,750](https://img.shields.io/static/v1?label=npm+30d&message=175%2C750&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-free-search) [![最新发布 2026-11-28](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-28&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-free-search)
<!-- END META -->

> **功能**：为 DeepSeek Harness 提供可配置的多引擎网页搜索、领域查询和内容提取，并附 Web 设置界面。

> **亮点**：[Q01](#research-q01) [Q04](#research-q04) 在同一宿主工具中连接实际引擎与来源，领域查询遇完整 DOI/arXiv ID 时采取精确调用，并校验响应标识。

> **主要限制**：[Q02](#research-q02) 应用层超时不能代表引擎停止计量。[Q03](#research-q03) 的抓取初验不覆盖浏览器和外部服务的后续执行，[Q04](#research-q04) 的 arXiv 校验也需回源核对具体修订。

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
  - [Q01 · DSH 用户查公开资料时，什么时候真正走到这个插件及其领域工具？](#detail-section-11)
  - [Q02 · 顺序和多源搜索分别怎样处理失败，响应预算有无代表供应商请求结束？](#detail-section-12)
  - [Q03 · 抓取链的统一地址检查与各传输阶段怎样区分？](#detail-section-13)
  - [Q04 · 完整 DOI 与 arXiv ID 为什么应走精确查询，代码是否保证同一修订？](#detail-section-14)
  - [Q05 · 已有活动面板后怎样衡量可归因收益，什么情况应退出多源？](#detail-section-15)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：在 DSH 内需要核对公开文档、学术标识和来源的开发者，可按任务选择普通来源或领域精确查询。

以宿主当前单一搜索 provider 和手动查 Crossref/arXiv 原件为参照。插件把多路检索和结果归属留在会话内；原站仍是引用核对基准。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 搜索 provider | 复用 DSH 搜索并按引擎策略返回来源 | 显式其他 provider 可继续生效 |
| 多源与活动 | 对照来源和观察部分失败 | 截止不代表供应商任务已停 |
| 领域标识查询 | 查 DOI 与 arXiv 主标识 | 核对实际修订及原文 |
| 分层提取 | 读取公开页面内容 | 层间传输与授权不同 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| 兼容 DSH、Node 和 settings | 加载与配置必需 | 注册并按默认条件接管 | 检查实际 provider |
| 文献来源网络 | 精确查询必需 | 按 DOI 或 arXiv ID 取回源 | 无命中或错误时回原站 |
| 系统浏览器或第三方授权 | 特定提取层可选 | 补足直连不可解析内容 | 禁用或未配置的层不采用 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 配置 | 用户在独立 profile 核实两种 provider 与可用引擎 | 确认实际来源和权限 |
| 查询 | 用户用已知 DOI 做领域查询 | 同一标识或清楚报告无匹配 |
| 回源 | 用户打开原件查版本和引用 | 不一致时换原站或单源 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次 | 可选供应商授权与资源未知 | 配置允许引擎 | 实际工时未测 |
| 持续 | 并发和提取可触发多个请求 | 核对链接、版本和实际来源 | 结算不由应用 timeout 决定 |
| 失败恢复 | 额外请求费用未知 | 回来源或重做单引擎 | 区分空、失败和超时 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 文献定位 | DOI 与主 arXiv ID 校验 | 指定 arXiv 修订与外部结果完整性 |
| 多源探索 | 并发保留到期前结果 | 覆盖提升和实际请求量 |
| 活动归因 | 引擎活动和部分终态显示 | 结算归因与共享环境边界 |

> **思考**：[Q02](#research-q02) 应用层超时不能代表引擎停止计量。[Q03](#research-q03) 的抓取初验不覆盖浏览器和外部服务的后续执行，[Q04](#research-q04) 的 arXiv 校验也需回源核对具体修订。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01) [Q04](#research-q04) 在同一宿主工具中连接实际引擎与来源，领域查询遇完整 DOI/arXiv ID 时采取精确调用，并校验响应标识。

Crossref 区分合法未找到与结构异常，arXiv 用主标识核对来限制搜索偏差。并发截止和采集事件各有清晰职责，但同一业务结果需要合并查看。

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q02](#research-q02) 应用层超时不能代表引擎停止计量。[Q03](#research-q03) 的抓取初验不覆盖浏览器和外部服务的后续执行，[Q04](#research-q04) 的 arXiv 校验也需回源核对具体修订。

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q05](#research-q05) 先在个人 profile 用公开 DOI 试单一批准来源，对照原站后再试多源。若结算、版本或外部请求去向难以核对，切回原站和单引擎。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

已确认固定版本的接管选择、取数阶段、并发终态与精确标识查询。来源质量、计量、版本覆盖及团队部署均未验证。

- 已检查：作者 README、包清单、源码路径 cordis.patch.yml、lib/activity.js、lib/domain_engines.js、lib/fetch_provider.js、lib/index.js、lib/scholar_identifiers.js、lib/vertical.js、package.json 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定根包，抽读挂载、provider、精确领域查询、活动与分层提取。未逐个核查外部引擎、安装入口、代理和 MCP 环境。
- 下一步：对同一组来源查询记录标识、版本、请求调用、材料归属与费用结算。当前未运行目标代码、宿主或外部查询。

**分析版本**

- **仓库**：[DDDMUC/dsh-free-search](https://github.com/DDDMUC/dsh-free-search)
- **版本号**：0.9.88（[固定提交 a798c4b](https://github.com/DDDMUC/dsh-free-search/tree/a798c4b9af251da6cce2ec8182838334619f97e7)）
- **版本日期**：2026-12-01（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q05](#research-q05) 提出把应用终态与供应商配额结算并列，验证能否减少把超时理解为免计费的错误。该整合与效果尚未验证。

对同一组来源查询记录标识、版本、请求调用、材料归属与费用结算。当前未运行目标代码、宿主或外部查询。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .js | source | 81 | 24454 | 20585 | 3005 | — |
| .md | source | 6 | 2206 | — | — | 42764 |
| .mjs | source | 136 | 15881 | 13216 | 1624 | — |

</details>

**活跃度**

[![Issue 未关闭 7](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=7&color=737b86&logo=github)](https://github.com/DDDMUC/dsh-free-search/issues?q=is%3Aissue+is%3Aopen)

暂未获取：近30天新建、近30天关闭。

统计日期：2026-12-01。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：判断用 DSH 查公开文献时，何时直接按标识符查找，何时使用多源，并能辨别请求实际来源和预算边界。

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · DSH 用户查公开资料时，什么时候真正走到这个插件及其领域工具？

**研究主题**：场景与需求、依赖、兼容与流程、功能与机制

#### 完整回答

经常核对跨语言技术文档或论文来源的 DSH 使用者，可在原会话搜索链上切换公开来源，也可选用领域工具。固定包分别导出宿主和 Web 设置入口，补丁只插插件项。宿主分别注册 search 与 fetch provider，再等 settings 就绪以一组变更处理默认选择。搜索只在未指定或判为工厂默认时接管，显式其他 provider 以日志提示并保留。抓取还有单独的 force 选项，试用时要核对两个实际生效的 provider，避免把结果归因给未接管的一方。领域工具另从宿主工具入口登记，仍受启用判定。单目的查已知学术标识符时，领域路径的合格结果是返回同一作品或清楚报告没有匹配，比手动打开解析站多了会话内输出与后续引用，可靠性仍要回源。

#### 证据与依据

**依据 1 · 源码核查**：[package.json:5-15](https://github.com/DDDMUC/dsh-free-search/blob/a798c4b9af251da6cce2ec8182838334619f97e7/package.json#L5-L15)

分发声明 host 和客户端导出。

<details>
<summary>查看原文（11行）</summary>

```text
  "type": "module",
  "main": "lib/index.js",
  "exports": {
    ".": "./lib/index.js",
    "./client": "./lib/client.js",
    "./package.json": "./package.json"
  },
  "files": [
    "lib/",
    "cordis.patch.yml",
    "bin/"
```

</details>

**依据 2 · 源码核查**：[cordis.patch.yml:28-33](https://github.com/DDDMUC/dsh-free-search/blob/a798c4b9af251da6cce2ec8182838334619f97e7/cordis.patch.yml#L28-L33)

补丁只插入插件。

```text
- insert:
    - id: web-search-free
      name: dsh-free-search
      config:
        disabledEngines: []
        bingMarket: zh-CN
```

**依据 3 · 源码核查**：[lib/index.js:2960-3006](https://github.com/DDDMUC/dsh-free-search/blob/a798c4b9af251da6cce2ec8182838334619f97e7/lib/index.js#L2960-L3006)

两 provider 注册、settings 挂载与抓取强制开关。

<details>
<summary>查看原文（47行）</summary>

```text
  registerOnce(() => ctx.web.registerSearchProvider(provider), provider, "search provider");

  // web_fetch 质量链接管：注册 fs-quality-fetch（直连 → exa contents → firecrawl → crawl4ai），
  // 未设置 fetchProviderId、或仍是出厂默认 http 时接管；已被显式指向其他 provider 时不抢占。
  // 与 web_search 的接管规则同构：运行时兜底，不依赖 bundle patch 是否落地。
  const fetchProvider = createFetchProvider({
    resolveApiKey,
    onKeyFailure: ({ env, key, error }) => {
      if (!isKeyRotationCandidate(error)) return false;
      const failure = classifyFailure(error);
      return coolKeyForEnv(env, key, failure.class, failure.message, failure.rateLimited);
    },
    logger,
    // #92：web_fetch 栈与 searchOnce 分开结算，这里按当前请求结算，而不是复用上一次请求留下的值。
    acceptLanguage: () => acceptLanguageFor(current()),
    browserEnabled: () => current().browserFetch !== false,
    // #160：自定义浏览器路径（空 = 自动探测候选表）。
    browserPath: () => current().browserPath ?? "",
    prefer: () => (current().fetchPrefer === "firecrawl" ? "firecrawl" : "exa"),
    allowedCidrs: () => current().allowFakeIpCidrs ?? [],
    // #124：自定义 DeepSeek 兼容抓取端点；key 留空时依次复用工具 key、搜索 key。
    deepseekFetch: async () => ({
      baseUrl: current().deepseekFetchBaseUrl ?? "",
      apiKey:
        (await resolveApiKey("DEEPSEEK_FETCH_API_KEY", "deepseekFetchApiKey")) ||
        (await resolveApiKey("DEEPSEEK_TOOLS_API_KEY", "deepseekToolsApiKey")) ||
        (await resolveApiKey("DEEPSEEK_API_KEY", "deepseekApiKey")),
    }),
  });
  registerOnce(() => ctx.web.registerFetchProvider(fetchProvider), fetchProvider, "fetch provider");

  // 接管必须先等 settings 服务就绪：rc.2 起 provider 选择是 config 的 volatile ref,
  // 只能通过 settings.mutate 写；apply 期间 settings 尚未挂载，直接取会永远拿不到。
  // 两处接管合并成一次 mutate —— 同一 tick 里连发两次，第二次会被设置文档的版本号顶掉。
  ctx.inject(["settings"], (sctx) => {
    const ops = [];

    const fetchSelection = providerSelection(ctx.web, "fetchProvider");
    const forceFetch = current().fetchProviderForce === true;
    if (
      fetchSelection.current !== fetchProvider.id &&
      (forceFetch ||
        !fetchSelection.current ||
        ((fetchSelection.current === "http" || isFactoryFetchDefault(providerSelection(ctx.web, "searchProvider").current, fetchSelection.current)) &&
          current().fetchProviderTakeover !== false))
    ) {
      takeOverOps(ctx.web, "fetchProvider", fetchProvider.id, ops);
```

</details>

**依据 4 · 源码核查**：[lib/index.js:3026-3047](https://github.com/DDDMUC/dsh-free-search/blob/a798c4b9af251da6cce2ec8182838334619f97e7/lib/index.js#L3026-L3047)

实际执行按工厂默认条件接管搜索。

<details>
<summary>查看原文（22行）</summary>

```text
    // 接管规则（运行时兜底，不依赖 bundle patch 是否落地）：
    //  - 未设置 searchProvider：接管；
    //  - 未设置 searchProvider、或仍是出厂默认（官方搜索 + 默认 fetch）：接管；
    //  - 打开 DSH 的 DeepSeek 搜索开关（fetch 变成 deepseek-fetch-api）：显式选择，让路；
    //  - 已被显式指向其他 provider：不抢占，只警告并给出切换用的 YAML。
    // 这样即使用户把插件当普通依赖手工安装（bundle patch 未生效）、或 profile patch
    // 整体覆盖 config 抹掉了 searchProvider，搜索也不会静默退回官方导致"余额不足"。
    const searchSelection = providerSelection(ctx.web, "searchProvider");
    if (!searchSelection.current || isFactorySearchDefault(searchSelection.current, fetchSelection.current)) {
      takeOverOps(ctx.web, "searchProvider", provider.id, ops);
      logOnce(
        logger,
        "info",
        searchSelection.current === undefined || searchSelection.current === null
          ? `free-search: web.searchProvider was unset, taking over as "${provider.id}"`
          : `free-search: taking over from the default provider "${searchSelection.current}" as "${provider.id}"`
      );
    } else if (searchSelection.current !== provider.id) {
      logOnce(
        logger,
        "warn",
        `free-search: search is served by provider "${searchSelection.current}", not "${provider.id}" — web_search will NOT use this plugin. ` +
```

</details>

**依据 5 · 源码核查**：[lib/index.js:4273-4277](https://github.com/DDDMUC/dsh-free-search/blob/a798c4b9af251da6cce2ec8182838334619f97e7/lib/index.js#L4273-L4277)

领域工具单独登记。

```text
  // escalationEngines：质量升级池配置 getter（volatile 配置运行期可变，逐次解析）。
  registerResearchTool(ctx, { provider, resolveApiKey, wrapUntrustedBlock, escalationEngines: () => current().escalationEngines, getConfig: current, ns: FREE_SEARCH_NS, isToolDisabled: (id) => !toolEnabled(id) });

  // 垂直领域源直查：domain_search 工具 + 免 key 领域引擎注册表。
  registerDomainSearchTool(ctx, { wrapUntrustedBlock, getConfig: current, ns: FREE_SEARCH_NS, isToolDisabled: (id) => !toolEnabled(id) });
```

#### 缺口

- 未核对 npm 实包和支持范围内各宿主设置分支。
  **影响**：包声明和代码足以确认路径，实际是否接管依赖部署。
  **进一步探讨**：在独立 profile 先分别核对默认和显式 provider，再读实际回传来源。

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 顺序和多源搜索分别怎样处理失败，响应预算有无代表供应商请求结束？

**研究主题**：功能与机制、缺陷与关键质疑、效果与总成本、工程质量与复用

#### 完整回答

顺序路径在总预算内尝试候选，对失败类别和跳过情况更新活动状态，有结果才按成功处理。并发多源路径先按是否显式点名区分配额：自动池过滤凭据并取配置上限，显式名单直接使用。多源用 Promise.race 比较结果和总预算，已返回结果可进入后续合并，未返回引擎标 timeout。该并发点调用没有传入用于总预算撤销的 abort signal，应用层超时只说明此轮结果没纳入，不能证明上游立刻结束或不计量。活动模块记录引擎开始、完成或跳过并分类，空响应在多源汇总与实际失败区分，但活动 engineEnd 对零结果记为 failed，读两种输出时应对照语义。对合同或成本敏感的查询，优先选单引擎公开样本核查行为。

#### 证据与依据

**依据 1 · 源码核查**：[lib/index.js:2617-2674](https://github.com/DDDMUC/dsh-free-search/blob/a798c4b9af251da6cce2ec8182838334619f97e7/lib/index.js#L2617-L2674)

顺序路由总预算、尝试开始结束与成功条件。

<details>
<summary>查看原文（58行）</summary>

```text
      const deadline = Date.now() + BUDGET_MS;
      // 可变队列：transient 失败时把同一引擎插回一次再前进（#36）
      const retriedEngines = new Set();
      for (let qi = 0; qi < chain.length; qi++) {
        const engine = chain[qi];
        const remaining = deadline - Date.now();
        if (remaining <= 0) {
          throw new Error(`search timed out after ${BUDGET_MS / 1000}s`);
        }
        // 组合外部取消 signal + 剩余预算超时：官方 web_search 取消、引擎超时、总预算都能触发
        const effSignal = AbortSignal.any([...(signal !== undefined ? [signal] : []), AbortSignal.timeout(remaining)]);
        const act = activityCurrentRun();
        if (act) activityEngineStart(act, engine);
        try {
          let result;
          const runner = engineRunners[engine];
          if (runner === undefined) continue;
          const startedAt = Date.now();
          try {
            result = await engineRuntime.run(
              engine,
              engineConcurrency(engine),
              () => runner({
                query: request.query,
                maxResults: request.maxResults,
                cfg,
                timeRange,
                rawTimeRange: request.timeRange,
                signal: effSignal,
              }),
              { signal: effSignal }
            );
            engineRuntime.record(engine, { ms: Date.now() - startedAt, sources: result.sources?.length ?? 0 });
          } catch (error) {
            if (error instanceof EngineSkip) {
              lastError = error;
              if (engine === preferred) preferredFailure = error.preferredMessage;
              if (act) activityEngineEnd(act, engine, { skipped: true, error });
              logger.warn(`free-search: engine "${engine}" skipped (${error.message}), trying next engine`);
              continue;
            }
            engineRuntime.record(engine, { ms: Date.now() - startedAt, error: classifyFailure(error) });
            if (act) activityEngineEnd(act, engine, { error });
            throw error;
          }

          if (result.sources.length > 0) {
            // #72 结果级收口：无论走哪个引擎（其中 11 个不经过 uniqueSources），
            // 在写缓存与返回之前统一按黑名单过滤；全被屏蔽时视为该引擎 0 结果，继续下一个引擎。
            result = applyBlockedFilterToResult(result);
          }

          if (result.sources.length > 0) {
            usedEngine = engine;
            clearCooldown(engine);
            if (act) activityEngineEnd(act, engine, { count: result.sources.length });
            // 统一清洗 snippet：去登录/付费墙/订阅噪音，折叠空白（有值的才处理，保持 lossless JSON）
            result.sources = result.sources.map((s) =>
```

</details>

**依据 2 · 源码核查**：[lib/index.js:3404-3441](https://github.com/DDDMUC/dsh-free-search/blob/a798c4b9af251da6cce2ec8182838334619f97e7/lib/index.js#L3404-L3441)

并发选择、总预算与未完成的标记。

<details>
<summary>查看原文（38行）</summary>

```text
    const { eligible, missing: missingKeys } = explicitEngines
      ? { eligible: targetEngines, missing: [] }
      : partitionByCredentials(targetEngines, (engine) => availability.get(engine) !== false);

    // #69 §1：并发上限（天花板，不是配额）。仅在未显式指定 engines 时对语言池生效——
    // 调用方点名要哪几个引擎时尊重原意，不再用配置上限二次裁剪。
    const cfgMulti = current();
    const selectedEngines = explicitEngines
      ? targetEngines
      : selectEngines(eligible, cfgMulti.multiMaxEngines);
    const minSources = explicitEngines ? 1 : resolveMinSources(cfgMulti.multiMinSources, selectedEngines.length);

    const enginesUsed = [];
    const enginesEmpty = []; // 没报错但一条结果都没返回（与 failed 区分：它是"成功地什么都没给"）
    const failedEngines = [];
    // 缺凭据的引擎不再占用一次请求，但仍要出现在备注里，让用户看得见它为什么没跑
    const skipped = missingKeys.slice();
    const attemptedEngines = [];
    // #69 §3：整次 multi 也有总预算——并发扇出与后面的串行补跑都不允许无限拖长。
    // 到点时**已返回的引擎照常入账**（部分结果优先），未返回的记为 timeout。
    const multiDeadlineAt = Date.now() + SEARCH_BUDGET_MS;
    const outcomes = [];
    const runEngine = async (engine) => {
      attemptedEngines.push(engine);
      try {
        outcomes.push({ engine, res: await runEngineTest(engine, q, timeRange, limit) });
      } catch (error) {
        outcomes.push({ engine, res: { ok: false, error: error instanceof Error ? error.message : String(error) } });
      }
    };
    await Promise.race([
      Promise.all(selectedEngines.map(runEngine)),
      new Promise((resolve) => setTimeout(resolve, Math.max(0, multiDeadlineAt - Date.now()))),
    ]);
    const settledEngines = new Set(outcomes.map((o) => o.engine));
    for (const engine of selectedEngines) {
      if (!settledEngines.has(engine)) failedEngines.push(`${engine} [timeout] (search budget exceeded)`);
    }
```

</details>

**依据 3 · 源码核查**：[lib/index.js:3442-3455](https://github.com/DDDMUC/dsh-free-search/blob/a798c4b9af251da6cce2ec8182838334619f97e7/lib/index.js#L3442-L3455)

合并统计区分有结果和空结果。

<details>
<summary>查看原文（14行）</summary>

```text
    const rawResults = [];

      for (const { engine, res } of outcomes) {
          if (res.ok) {
            // #69 §3：目标成功源数统计的是「真返回了结果的引擎」。原状只要 res.ok 就记进
            // enginesUsed，于是空手而归的引擎也被算作已用——备注会写成 enginesUsed: [a, b]
            // 而实际只有 a 有结果；更糟的是当所有引擎都返回空时 enginesUsed 仍非空，
            // 于是既不抛错也不提示，搜索"成功"地返回零结果。
            if ((res.sources ?? []).length > 0) {
              enginesUsed.push(engine);
              rawResults.push({ engine, sources: res.sources });
            } else {
              enginesEmpty.push(engine);
            }
```

</details>

**依据 4 · 源码核查**：[lib/activity.js:164-195](https://github.com/DDDMUC/dsh-free-search/blob/a798c4b9af251da6cce2ec8182838334619f97e7/lib/activity.js#L164-L195)

活动层零结果和异常的状态定义。

<details>
<summary>查看原文（32行）</summary>

```text
export function engineStart(run, engine) {
  engineCalls += 1;
  const target = run ?? activeRun;
  if (!target || !engine) { engineDropped += 1; return; }
  target.currentEngine = engine;
  if (target.engines.length >= ENGINES_MAX) return;
  target.engines.push({ id: String(engine), status: "running", count: 0, startedAt: now() });
}

/** 结束某个引擎的尝试：count>0 为成功，error 表示失败，skipped 表示跳过。 */
export function engineEnd(run, engine, { count = 0, error, skipped } = {}) {
  const target = run ?? activeRun;
  if (!target || !engine) { engineDropped += 1; return; }
  const entry = findEngine(target, engine);
  if (!entry) return;
  entry.count = Number(count) || 0;
  entry.ms = Math.max(0, now() - (entry.startedAt ?? now()));
  entry.status = skipped ? "skipped" : entry.count > 0 ? "ok" : "failed";
  if (entry.status === "failed") entry.failureClass = failureClassOf(error);
  if (entry.status === "skipped") entry.skipReason = skipReasonOf(error);
  target.currentEngine = "";
}

function failureClassOf(error) {
  const message = String(error?.message ?? error ?? "").toLowerCase();
  if (error?.class) return String(error.class);
  if (/\b429\b|rate limit|too many requests/.test(message)) return "quota";
  if (/\b40[13]\b|unauthorized|invalid api key/.test(message)) return "auth";
  if (/403|captcha|bot|blocked/.test(message)) return "bot-wall";
  if (/timeout|econnreset|enotfound|network|fetch failed/.test(message)) return "transient";
  if (/0 results|parse|invalid/.test(message)) return "invalid-response";
  return "unknown";
```

</details>

#### 缺口

- 上游是否继续工作与各端点是否计费未测。
  **影响**：无法从客户端超时推导每次合格答案的费用。
  **进一步探讨**：在允许的公开样本和供应商计量中对照请求数、响应结束与配额。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 抓取链的统一地址检查与各传输阶段怎样区分？

**研究主题**：缺陷与关键质疑、依赖、兼容与流程、工程质量与复用

#### 完整回答

新版在启动任何抓取阶段前先执行 validateUrl，并取显式许可的地址范围，因此旧判断中的“初始地址检查只保护直连”已需要细化。直连还把安全 DNS lookup 交给跟随重定向的请求函数，和初始检查各自承担不同职责。浏览器、兼容抓取端点和外部提取服务接到的是已初验的输入，但浏览器自己的导航、代理和外部服务解析并不共享这次 Node lookup 的运行语义。兼容网关需有 Base URL 才进入，系统浏览器可关闭，第三方层有自己的成功条件和凭据处理。只做公开文本检索时，应先选需要的层，并核对哪些端点实际会收到 URL。

#### 证据与依据

**依据 1 · 源码核查**：[lib/fetch_provider.js:430-456](https://github.com/DDDMUC/dsh-free-search/blob/a798c4b9af251da6cce2ec8182838334619f97e7/lib/fetch_provider.js#L430-L456)

初始校验在可选兼容抓取前，先校验再进入多个传输层。

<details>
<summary>查看原文（27行）</summary>

```text
      // T1.5 浏览器和 T2/T3 第三方 tier 一起封杀（#143）。
      // SSRF guard: never fetch loopback / private / metadata addresses, and use a
      // lookup that re-checks every redirect hop. Explicitly allowed CIDRs cover
      // transparent-proxy fake-ip ranges (Clash/mihomo 198.18.0.0/15).
      const allowed = allowedCidrs();
      await validateUrl(url, { allowedCidrs: allowed });
      const errors = [];

      // T0：#124 自定义 DeepSeek 兼容抓取端点（自建网关的干净正文）。
      // 只在用户显式配置 base 时出现；失败会记进 errors 并继续原有链。
      let customFetch = {};
      try {
        customFetch = (await deepseekFetch()) ?? {};
      } catch (e) {
        errors.push(`deepseek fetch: ${e?.message ?? String(e)}`);
      }
      const customBase = String(customFetch.baseUrl ?? "").trim();
      if (customBase) {
        try {
          const text = await callDeepSeekFetch(url, String(customFetch.apiKey ?? "").trim(), signal, customBase);
          if (text.trim().length >= T1_MIN_CHARS) {
            return { url, statusCode: 200, body: { kind: "text", content: stripLoneSurrogates(text) }, truncated: false };
          }
          errors.push(`deepseek fetch: short content`);
        } catch (e) {
          errors.push(`deepseek fetch: ${e.message}`);
        }
```

</details>

**依据 2 · 源码核查**：[lib/fetch_provider.js:459-479](https://github.com/DDDMUC/dsh-free-search/blob/a798c4b9af251da6cce2ec8182838334619f97e7/lib/fetch_provider.js#L459-L479)

直连使用安全 lookup 及代理适配。

<details>
<summary>查看原文（21行）</summary>

```text
      // T1：直连（文本类内容；二进制交给后层——exa 取正文，PDF 等仍由 firecrawl 处理）
      try {
        // 沿用宿主/环境里的代理配置：T1 用 node:http(s)，看不到 undici 的全局 dispatcher。
        // 每一跳按目标协议选 agent（http 走明文 CONNECT 隧道），重定向跨协议也成立。
        const r = await httpsGetFollow(url, {
          headers: browserishHeaders(acceptLanguage()),
          signal,
          lookup: makeSafeLookup(allowed),
          agent: (target) => agentForUrl(target, { settings: readProxyEnv(), cache: proxyAgents }),
        });
        // #161：宿主的截断发生在 HTML→Markdown 之前，先把必然被丢弃的
        // style/script 等剥掉，正文才留得下来。
        //
        // 门槛仍按原始长度判断：这是"这一层有没有拿到页面"的判据，与正文是否被
        // 截断是两件事。瘦身只影响交给宿主的内容，不改变层的走留。
        if (r.status < 400 && TEXTUAL.test(r.contentType) && r.text.length >= T1_MIN_CHARS) {
          return { url: r.url, statusCode: r.status, body: { kind: "html", content: stripLoneSurrogates(slimHtml(r.text)) }, truncated: false };
        }
        if (r.status >= 400) errors.push(`direct HTTP ${r.status}`);
        else errors.push(`direct: ${r.contentType || "unknown type"} ${r.text.length}B`);
      } catch (e) { errors.push(`direct: ${e.message}`); }
```

</details>

**依据 3 · 源码核查**：[lib/fetch_provider.js:481-499](https://github.com/DDDMUC/dsh-free-search/blob/a798c4b9af251da6cce2ec8182838334619f97e7/lib/fetch_provider.js#L481-L499)

浏览器单独执行，其代理与可用性由设置决定。

<details>
<summary>查看原文（19行）</summary>

```text
      // T1.5：系统浏览器无头渲染（执行 JS 过挑战，抓直连拿不到的页面；无浏览器或设置里关掉时跳过）
      const browserPath = findSystemBrowser(browserPathSetting());
      // #162：跳过也要留下原因，否则 errors 里只有 direct 的失败，用户以为这层不存在。
      if (!browserEnabled()) errors.push("browser: disabled in settings");
      else if (!browserPath) errors.push(browserPathSetting().trim() ? "browser: configured path not found" : "browser: no system browser found");
      if (browserEnabled() && browserPath) {
        try {
          const html = await browserDumpDom(browserPath, url, {
            signal,
            proxy: proxyForTarget(url, readProxyEnv()).replace(/\/$/, ""),
          });
          if (html && html.length >= T1_MIN_CHARS && !/403 Forbidden|\bcaptcha\b/i.test(html.slice(0, 3000))) {
            // #161：浏览器 dump 出来的 DOM 同样是 HTML，一样要瘦身再交给宿主。
            return { url, statusCode: 200, body: { kind: "html", content: stripLoneSurrogates(slimHtml(html)) }, truncated: false };
          }
          errors.push(html ? `browser: short or challenge page (${html.length}B)` : "browser: no output (timeout or launch failure)");
        } catch (e) {
          errors.push(`browser: ${e.message}`);
        }
```

</details>

**依据 4 · 源码核查**：[lib/fetch_provider.js:502-535](https://github.com/DDDMUC/dsh-free-search/blob/a798c4b9af251da6cce2ec8182838334619f97e7/lib/fetch_provider.js#L502-L535)

外部提取阶段将 URL 送给各自服务。

<details>
<summary>查看原文（34行）</summary>

```text
      // T2/T3：exa 与 firecrawl 的先后顺序可在设置页切换；crawl4ai 固定最后。
      const exaTier = () =>
        withKeyRotation({
          engine: "exa",
          env: "EXA_API_KEY",
          label: "exa",
          resolveKey: () => resolveApiKey("EXA_API_KEY", "exaApiKey").catch(() => undefined),
          call: async (exaKey) => {
            const text = await callExa(url, exaKey, signal);
            if (text.trim().length >= T1_MIN_CHARS) {
              return { url, statusCode: 200, body: { kind: "text", content: stripLoneSurrogates(text) }, truncated: false };
            }
            errors.push("exa: short content");
            return null;
          },
          onKeyFailure,
          errors,
        });
      const firecrawlTier = () =>
        withKeyRotation({
          engine: "firecrawl",
          env: "FIRECRAWL_API_KEY",
          label: "firecrawl",
          resolveKey: () => resolveApiKey("FIRECRAWL_API_KEY", "firecrawlApiKey").catch(() => undefined),
          call: async (firecrawlKey) => {
            const md = await callFirecrawl(url, firecrawlKey, signal);
            if (md.trim().length >= T1_MIN_CHARS) {
              return { url, statusCode: 200, body: { kind: "text", content: stripLoneSurrogates(md) }, truncated: false };
            }
            errors.push("firecrawl: short content");
            return null;
          },
          onKeyFailure,
          errors,
```

</details>

#### 缺口

- 第三方执行范围、跳转及代理配置的实际处理未检查。
  **影响**：不宜据本机前置检查推断所有供应商的网络或数据处理边界。
  **进一步探讨**：用无敏感内容的受控公开链接核对各抓取层日志、批准的端点及规则。

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 完整 DOI 与 arXiv ID 为什么应走精确查询，代码是否保证同一修订？

**研究主题**：功能与机制、贡献与相对优势、缺陷与关键质疑

#### 完整回答

在领域工具选中 Crossref 或 arXiv 时，完整 DOI 和 arXiv ID 可分别被归一化并触发精确路径。Crossref 调单作品端点，未找到返回空，其他异常暴露；即使有结构化正文，也要响应 DOI 与输入相同才返回。arXiv 用 id_list，检查 feed 外层和 entry 计数，抽出响应标识符，用去掉 vN 的形式比较，空标识返回空。因此可核查的是论文主标识符，指定版本的同一性没有在校验里保证。在多个条目的异常 feed 中代码只要求至少一个摘要 ID 对应，再统一解析 entries，不能据此宣称逐条都核过。关键词仍走普通查询。若任务要求按修订引证，应打开源站原记录核对版本；只有 DOI 或 ID 的线索不宜交回普通搜索把近似排序项当命中。

#### 证据与依据

**依据 1 · 源码核查**：[lib/vertical.js:14-57](https://github.com/DDDMUC/dsh-free-search/blob/a798c4b9af251da6cce2ec8182838334619f97e7/lib/vertical.js#L14-L57)

领域工具选中对应引擎并调用其 run 方法。

<details>
<summary>查看原文（44行）</summary>

```text
export function registerDomainSearchTool(ctx, { wrapUntrustedBlock, getConfig = () => ({}), ns, isToolDisabled = () => false } = {}) {
  ctx.inject(["tools"], (sctx) => {
    localizedEffect(sctx, {
      label: "free-search: domain search tool",
      ns,
      getLang: () => promptLanguageOf(getConfig()),
      getEnabled: () => !isToolDisabled("domain_search"),
      register: (lang) => {
      const dispose = sctx.tools.register(
        defineTool({
          name: "domain_search",
          description: toolDescription(lang, "domain_search"),
          parameters: {
            engine: { type: "string", description: toolParam(lang, "domain_search", "engine", { ids: Object.keys(ENGINES).join(", ") }) },
            query: { type: "string", description: toolParam(lang, "domain_search", "query") },
          },
          output: {
            schema: {
              type: "object",
              additionalProperties: false,
              properties: {
                engine: { type: "string" },
                query: { type: "string" },
                sources: { type: "array", items: { type: "object", additionalProperties: false, properties: { url: { type: "string" }, title: { type: "string" }, snippet: { type: "string" }, publishedAt: { type: "string" } } } },
                error: { type: "string" },
              },
            },
            render(_args, value) {
              if (value.error) {
                const message = stripLoneSurrogates(String(value.error));
                return [{ type: "text", text: `domain_search (${value.engine}) failed: ${message}` }];
              }
              const lines = value.sources.map((s, i) => `- [${i + 1}] ${s.title} — ${s.url}${s.publishedAt ? ` _(${s.publishedAt})_` : ""}${s.snippet ? `\n      ${s.snippet}` : ""}`);
              return [{ type: "text", text: wrapUntrustedBlock(`domain_search ${value.engine} — ${value.query}:\n${lines.join("\n") || "No results."}`) }];
            },
          },
          async execute(args) {
            const engine = ENGINES[args.engine];
            if (!engine) return { engine: args.engine, query: args.query, sources: [], error: `unknown engine; valid: ${Object.keys(ENGINES).join(", ")}` };
            try {
              const sources = await engine.run(args.query);
              return { engine: args.engine, query: args.query, sources };
            } catch (e) {
              return { engine: args.engine, query: args.query, sources: [], error: e.message };
```

</details>

**依据 2 · 源码核查**：[lib/scholar_identifiers.js:47-80](https://github.com/DDDMUC/dsh-free-search/blob/a798c4b9af251da6cce2ec8182838334619f97e7/lib/scholar_identifiers.js#L47-L80)

输入归一化与剥离 arXiv 版本。

<details>
<summary>查看原文（34行）</summary>

```text
export function doiIdentifier(input) {
  if (typeof input !== "string") return null;
  const text = input.trim();
  if (text === "") return null;

  const path = resolverPath(text, DOI_HOSTS);
  const value = path === null ? text.replace(/^doi:\s*/i, "") : path;
  return DOI.test(value) ? value.toLowerCase() : null;
}

/** Is this string an arXiv id, possibly written as an arxiv.org URL or an arXiv DOI? */
export function arxivIdentifier(input) {
  if (typeof input !== "string") return null;
  const text = input.trim();
  if (text === "") return null;

  const path = resolverPath(text, ARXIV_HOSTS);
  let value = path === null
    ? text.replace(/^arxiv:\s*/i, "")
    : path.replace(/^(?:abs|pdf|html|format)\//i, "").replace(/\.pdf$/i, "");

  // arXiv registers DOIs as 10.48550/arXiv.<id>; accept that spelling too.
  if (path === null) {
    const doi = doiIdentifier(text);
    if (doi !== null && doi.startsWith("10.48550/arxiv.")) value = doi.slice("10.48550/arxiv.".length);
  }

  return ARXIV_ID.test(value) ? value.toLowerCase() : null;
}

/** Strip a version suffix so `2401.12345v3` and `2401.12345` compare equal. */
export function withoutArxivVersion(id) {
  return String(id ?? "").replace(/v[0-9]+$/i, "");
}
```

</details>

**依据 3 · 源码核查**：[lib/domain_engines.js:120-147](https://github.com/DDDMUC/dsh-free-search/blob/a798c4b9af251da6cce2ec8182838334619f97e7/lib/domain_engines.js#L120-L147)

Crossref 的精确路由、404、ID 验证与关键词分支。

<details>
<summary>查看原文（28行）</summary>

```text
const crossref = {
  desc: "Crossref: scholarly works by keyword or exact DOI",
  async run(q) {
    // A complete DOI is a different request than a keyword: resolve it directly
    // so the answer is that work, not whatever ranks highest for the string.
    const doi = doiIdentifier(q);
    if (doi !== null) {
      const r = await httpsJson("GET", `https://api.crossref.org/works/${encodeURIComponent(doi)}`, { headers: UA, timeoutMs: 20000 });
      // 404 for a well-formed but unregistered DOI is "no such work", not a failure.
      if (r.status === 404) return [];
      if (r.status !== 200) throw new Error(`HTTP ${r.status} from api.crossref.org`);
      let body;
      try {
        body = JSON.parse(r.text);
      } catch {
        throw new Error("malformed JSON from api.crossref.org");
      }
      const work = body?.message;
      // Trust the response only if it is the work we asked for: a proxy or an
      // errorpage that decodes to a different DOI must not be reported as an
      // answer to this query.
      if (typeof work?.DOI !== "string" || work.DOI.toLowerCase() !== doi) {
        throw new Error("Crossref returned a different work than requested");
      }
      return [src(`https://doi.org/${work.DOI}`, work.title?.[0] || work.DOI, `DOI ${work.DOI}`, day(work.issued?.["date-parts"]?.[0]?.[0]))];
    }
    const d = await getJson(`https://api.crossref.org/works?query=${encodeURIComponent(q)}&rows=3&select=DOI,title,issued`);
    return (d.message?.items || []).map((it) => src(`https://doi.org/${it.DOI}`, it.title?.[0] || it.DOI, `DOI ${it.DOI}`, day(it.issued?.["date-parts"]?.[0]?.[0])));
```

</details>

**依据 4 · 源码核查**：[lib/domain_engines.js:167-200](https://github.com/DDDMUC/dsh-free-search/blob/a798c4b9af251da6cce2ec8182838334619f97e7/lib/domain_engines.js#L167-L200)

arXiv 的 id_list、feed 检查、主 ID 判定和统一提取。

<details>
<summary>查看原文（34行）</summary>

```text
const arxiv = {
  desc: "arXiv preprints by keyword or exact identifier",
  async run(q) {
    // ponytail: Atom XML 用正则切（结构规整）；要更稳再上解析器
    const id = arxivIdentifier(q);
    const query = id === null
      ? `search_query=all:${encodeURIComponent(q)}`
      : `id_list=${encodeURIComponent(id)}`;
    const r = await httpsJson("GET", `https://export.arxiv.org/api/query?${query}&max_results=3`, { headers: UA, timeoutMs: 25000 });
    if (id !== null && r.status === 404) return [];
    if (r.status !== 200) throw new Error(`arXiv HTTP ${r.status}`);
    // An exact lookup must not answer with someone else's paper. arXiv returns a
    // feed even for an id it does not know, so the response has to be checked
    // against the id that was asked for - the shape alone proves nothing.
    if (id !== null) {
      if (!/<feed\b[^>]*>/.test(r.text) || !/<\/feed>\s*$/.test(r.text)) {
        throw new Error("arXiv returned a malformed Atom feed");
      }
      const opens = (r.text.match(/<entry\b/g) || []).length;
      const closes = (r.text.match(/<\/entry>/g) || []).length;
      if (opens !== closes) throw new Error("arXiv returned an unbalanced Atom feed");
      const returned = [...r.text.matchAll(/<id>([\s\S]*?)<\/id>/g)]
        .map((m) => m[1].trim())
        .filter((value) => /\/abs\//.test(value))
        .map((value) => value.slice(value.indexOf("/abs/") + 5).toLowerCase());
      if (returned.length > 0 && !returned.some((value) => withoutArxivVersion(value) === withoutArxivVersion(id))) {
        throw new Error(`arXiv returned ${returned[0]} instead of ${id}`);
      }
      // An unknown id yields a feed with no entries at all.
      if (returned.length === 0) return [];
    }
    const entries = [...r.text.matchAll(/<entry\b[^>]*>([\s\S]*?)<\/entry>/g)].map(([e]) => {
      const pick = (t) => { const m = e.match(new RegExp(`<${t}[^>]*>([\\s\\S]*?)</${t}>`)); return m ? m[1].replace(/\s+/g, " ").trim() : ""; };
      return src(pick("id"), pick("title"), pick("summary").slice(0, 260), day(pick("published")));
```

</details>

#### 缺口

- 未请求真实服务，也未测指定无效修订和多条 payload 的真实出现频率。
  **影响**：可解释按主 ID 校验的机制，无法承诺真实 API 在每种版本输入上稳定。
  **进一步探讨**：用同一公开作品的不同公开修订核对返回主 ID、版本和源站摘要。

<a id="research-q05"></a>

<a id="detail-section-15"></a>

### Q05 · 已有活动面板后怎样衡量可归因收益，什么情况应退出多源？

**研究主题**：采用判断、新假设与验证、效果与总成本、工程质量与复用

#### 完整回答

在个人 profile 对已知论文 DOI 和一次跨语言查文档分别试验。已知标识用领域引擎并核对原站，跨语言任务对照单源与多源，只接受出处支持答案且来源可说明的结果。宿主活动接口请求经过 guard 后按传入的会话 ID 读快照，快照在历史全无归属时有回退，所以面板是排障线索，未归属条目不能用于判断跨会话身份或费用归属。已有面板改变了旧版“缺少尝试轨迹”的前提。仍可验证更窄的假设：同时显示应用观察到的终态与从批准供应商取得的实际配额结算，能减少用户把 timeout 当免计费的误判。若对照任务的正确归因率没提高或核对时间高于手查，则退出。先使用内置批准来源，外部包或 stdio MCP 用途与本轮相互独立。

#### 证据与依据

**依据 1 · 源码核查**：[lib/index.js:1381-1399](https://github.com/DDDMUC/dsh-free-search/blob/a798c4b9af251da6cce2ec8182838334619f97e7/lib/index.js#L1381-L1399)

活动接口经 guard 并按请求会话筛选。

<details>
<summary>查看原文（19行）</summary>

```text
    // #144：右侧栏「搜索动态」面板的数据面。
    {
      kind: "exact",
      path: `${BRIDGE_PREFIX}/activity`,
      handler: async (req, res) => {
        if (!guard(req, res)) return;
        const body = await readJsonBody(req);
        writeJson(res, 200, { ok: true, value: { ...activitySnapshot(body?.sessionId ?? ""), stats: activityStats(body?.sessionId ?? "") } });
      },
    },
    {
      kind: "exact",
      path: `${BRIDGE_PREFIX}/activity-clear`,
      handler: async (req, res) => {
        if (!guard(req, res)) return;
        const body = await readJsonBody(req);
        activityClear(body?.sessionId ?? "");
        writeJson(res, 200, { ok: true, value: { cleared: true } });
      },
```

</details>

**依据 2 · 源码核查**：[lib/activity.js:275-313](https://github.com/DDDMUC/dsh-free-search/blob/a798c4b9af251da6cce2ec8182838334619f97e7/lib/activity.js#L275-L313)

无归属历史的快照回退及输出字段。

<details>
<summary>查看原文（39行）</summary>

```text
/** 某个会话的快照：进行中的条目 + 最近一次完成 + 历史。 */
export function snapshot(sessionId = "") {
  const key = String(sessionId ?? "");
  const owns = (entry) => key === "" || entry.sessionId === key;
  const current = inflight.filter(owns).map((run) => ({
    id: run.id,
    query: run.query,
    turn: run.turn ?? 0,
    currentEngine: run.currentEngine,
    enginesDone: run.engines.filter((entry) => entry.status !== "running").length,
    enginesTotal: Math.max(run.engines.length, run.enginesDone),
    engines: run.engines.map(({ id, status, count }) => ({ id, status, count })),
    startedAt: run.startedAt,
    ms: now() - run.startedAt,
  }));
  const forSession = history.filter(owns);
  // 归因兜底：如果这条会话名下一条都没有，而全库记录也全都没带会话 id
  // （宿主没给 agent 身份的情形），就让面板显示这些记录，否则面板永远是空的。
  // 只要有任何记录带了别的会话 id，就不越权显示。
  const unattributed = history.every((entry) => entry.sessionId === "");
  const visible = forSession.length > 0 || key === "" || !unattributed ? forSession : history;
  // 同一份兜底也要用在 in-flight 上，否则「进行中」那一块永远是空的。
  const currentVisible = !unattributed || key === "" || current.length > 0
    ? current
    : inflight.map((run) => ({
        id: run.id,
        query: run.query,
        currentEngine: run.currentEngine,
        enginesDone: run.engines.filter((entry) => entry.status !== "running").length,
        enginesTotal: Math.max(run.engines.length, run.enginesDone),
        engines: run.engines.map(({ id, status, count }) => ({ id, status, count })),
        startedAt: run.startedAt,
        ms: now() - run.startedAt,
      }));
  return {
    current: currentVisible,
    latest: visible[0] ?? null,
    history: visible.slice(0, HISTORY_MAX),
  };
```

</details>

**依据 3 · 源码核查**：[lib/index.js:3422-3441](https://github.com/DDDMUC/dsh-free-search/blob/a798c4b9af251da6cce2ec8182838334619f97e7/lib/index.js#L3422-L3441)

应用预算对未返回记录标为 timeout。

<details>
<summary>查看原文（20行）</summary>

```text
    // #69 §3：整次 multi 也有总预算——并发扇出与后面的串行补跑都不允许无限拖长。
    // 到点时**已返回的引擎照常入账**（部分结果优先），未返回的记为 timeout。
    const multiDeadlineAt = Date.now() + SEARCH_BUDGET_MS;
    const outcomes = [];
    const runEngine = async (engine) => {
      attemptedEngines.push(engine);
      try {
        outcomes.push({ engine, res: await runEngineTest(engine, q, timeRange, limit) });
      } catch (error) {
        outcomes.push({ engine, res: { ok: false, error: error instanceof Error ? error.message : String(error) } });
      }
    };
    await Promise.race([
      Promise.all(selectedEngines.map(runEngine)),
      new Promise((resolve) => setTimeout(resolve, Math.max(0, multiDeadlineAt - Date.now()))),
    ]);
    const settledEngines = new Set(outcomes.map((o) => o.engine));
    for (const engine of selectedEngines) {
      if (!settledEngines.has(engine)) failedEngines.push(`${engine} [timeout] (search budget exceeded)`);
    }
```

</details>

**依据 4 · 源码核查**：[lib/domain_engines.js:125-145](https://github.com/DDDMUC/dsh-free-search/blob/a798c4b9af251da6cce2ec8182838334619f97e7/lib/domain_engines.js#L125-L145)

公开文献可用稳定 DOI 预置真值。

<details>
<summary>查看原文（21行）</summary>

```text
    const doi = doiIdentifier(q);
    if (doi !== null) {
      const r = await httpsJson("GET", `https://api.crossref.org/works/${encodeURIComponent(doi)}`, { headers: UA, timeoutMs: 20000 });
      // 404 for a well-formed but unregistered DOI is "no such work", not a failure.
      if (r.status === 404) return [];
      if (r.status !== 200) throw new Error(`HTTP ${r.status} from api.crossref.org`);
      let body;
      try {
        body = JSON.parse(r.text);
      } catch {
        throw new Error("malformed JSON from api.crossref.org");
      }
      const work = body?.message;
      // Trust the response only if it is the work we asked for: a proxy or an
      // errorpage that decodes to a different DOI must not be reported as an
      // answer to this query.
      if (typeof work?.DOI !== "string" || work.DOI.toLowerCase() !== doi) {
        throw new Error("Crossref returned a different work than requested");
      }
      return [src(`https://doi.org/${work.DOI}`, work.title?.[0] || work.DOI, `DOI ${work.DOI}`, day(work.issued?.["date-parts"]?.[0]?.[0]))];
    }
```

</details>

#### 缺口

- 没有同条件的人工作业对照，也未独立核外置引擎和 MCP 部署。
  **影响**：仅支持固定公开任务的探索性试用，不支持敏感查询或共享部署结论。
  **进一步探讨**：比较同组任务的正确引用、请求数、人工总耗时与结算，检查失败后能退出。

[返回分类](../../views/categories/RESEARCH-KNOWLEDGE.md) · [返回首页](../../../README.md)
