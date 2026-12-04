# @240xu/dsh-websearch

[返回分类](../../views/categories/RESEARCH-KNOWLEDGE.md) · [返回首页](../../../README.md)

源码版本：[e12459b](https://github.com/240xu/dsh-websearch/tree/e12459be8519abb5ba60dcc75f2dab5ecbab33b2)

<!-- BEGIN META -->
[![GitHub ★ 10](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=10&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/240xu/dsh-websearch) [![npm 30d 14,308](https://img.shields.io/static/v1?label=npm+30d&message=14%2C308&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@240xu/dsh-websearch) [![最新发布 2026-12-03](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-03&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@240xu/dsh-websearch)
<!-- END META -->

> **功能**：为 DeepSeek Harness 提供多后端聚合搜索和独立网页抓取，支持自定义 MCP 搜索及文档抽取来源。

> **亮点**：聚合提供者把多后端返回、部分失败与去重整理接到原生搜索，独立抓取可在不能读取的公开文档上按声明调用外部抽取。见 [Q02](#research-q02) 和 [Q04](#research-q04)。

> **主要限制**：后端选择同时决定数据接收方，历史独立留存查询，外部提取也要先确认授权。缓存命中与提取文本均不能代替核对当前原文。见 [Q03](#research-q03) 和 [Q04](#research-q04)。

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
  - [Q01 · 何时需要聚合搜索与独立抓取？](#detail-section-11)
  - [Q02 · 搜索如何受预算限制并区分空结果、部分成功与全失败？](#detail-section-12)
  - [Q03 · 新版本如何处理旧缓存、原始查询和备用实例？](#detail-section-13)
  - [Q04 · 自定义 MCP 何时参与搜索和文档抽取？](#detail-section-14)
  - [Q05 · 首次、持续和退出负担在哪里？](#detail-section-15)
  - [Q06 · 是否应为一次资料任务保存来源回执？](#detail-section-16)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：使用 DSH 收集公开资料且需要核对原文时，可在一条会话中衔接候选搜索与网页阅读。见 [Q01](#research-q01)。

单个宿主提供者加浏览器可覆盖低频查找，持续遇到搜不到或文档不能直读时才值得增加后端和抽取配置。搜索命中需要单独回到真实原文。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 聚合搜索 | 搜公开候选，合并部分成功结果 | 受后端、预算和查询接收范围约束 |
| 网页抓取 | 获取地址正文并针对难读公开文档选择回退 | 外部抽取需许可，原件仍要复核 |
| 查询历史和健康信息 | 追查查询及分辨后端失败 | 历史独立控制并含查询文本 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| DSH Web 服务及对应提供者接缝 | 是 | 搜索与抓取组装 | 抓取接缝缺时注册跳过，需核实宿主表现 |
| 已许可的搜索后端与可达网络 | 是 | 返回候选 | 无可用后端时无法搜索 |
| 可解析凭据 | 按后端 | 授权请求 | 缺失会跳过或报配置状态 |
| 兼容远程 MCP 或 reader | 可选 | 补充公开文档抽取 | 继续原 HTML 结果或明确不支持类型 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 隔离配置 | 用户保留原提供者，选择已许可后端 | 两类接缝都能单独检查 |
| 查找 | 用户输入公开样例并读候选 | 区分后端失败和正常空结果 |
| 回读 | 用户检查网页、PDF 与原文 | 外部提取仍核原件，来源不符时回退 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次使用 | 兼容的宿主与按后端可能的账号 | 核实许可与两条接缝 | 配置耗时待测 |
| 持续使用 | 请求由后端、变体、回退共同决定 | 核对原文和失败遥测 | 账单与节省待测 |
| 失败恢复 | 可能重复请求 | 恢复原接缝、清理本地历史并复核原文 | 外部保留与恢复工时未知 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 部分失败下搜索 | 候选仍可返回并保留诊断 | 实际时延与查全 |
| 补读公开文档 | 对不支持内容或脚本壳选择回退 | 原文完整性与外部抽取准确度 |
| 减少重复搜索 | 有缓存读取与失效机制 | 实际命中和成本节约 |

> **思考**：后端选择同时决定数据接收方，历史独立留存查询，外部提取也要先确认授权。缓存命中与提取文本均不能代替核对当前原文。见 [Q03](#research-q03) 和 [Q04](#research-q04)。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：聚合提供者把多后端返回、部分失败与去重整理接到原生搜索，独立抓取可在不能读取的公开文档上按声明调用外部抽取。见 [Q02](#research-q02) 和 [Q04](#research-q04)。

[Q02](#research-q02) 将预算裁剪与失败归因分开，[Q03](#research-q03) 通过集中字段维护缓存失效，并采用同进程串行写历史。选择性部分成功需要结合缓存和时间边界来读，不能用遥测的概要替代逐来源验证。

<a id="detail-section-5"></a>

### 1.4 主要限制

后端选择同时决定数据接收方，历史独立留存查询，外部提取也要先确认授权。缓存命中与提取文本均不能代替核对当前原文。见 [Q03](#research-q03) 和 [Q04](#research-q04)。

<a id="detail-section-6"></a>

### 1.5 使用建议

在隔离配置里用公开小样先验证两类提供者，仅开启允许的接收方。原文不一致时回到浏览器，留存条件不成立时恢复原状态。见 [Q05](#research-q05)。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定源码支持双提供者接线、搜索预算与部分文档外部抽取。宿主兼容、实际费用和对照收益待核对。

- 已检查：作者 README、包清单、源码路径 package.json、cordis.patch.yml、lib/index.js、lib/provider.js、lib/util/rank.js、lib/history.js、lib/backends/searxng.js、CHANGELOG.md、lib/custom/fetch.js、lib/web-fetch.js 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：源码核查聚合搜索、主要状态和抓取分支；未复验所有适配器网络、宿主行为和真实任务效果。
- 下一步：固定公开文档集比较宿主单后端、聚合和手工读原文，计量正确引用、接收方、调用数、等待和退出成本。

**分析版本**

- **仓库**：[240xu/dsh-websearch](https://github.com/240xu/dsh-websearch)
- **版本号**：2.44.0（[固定提交 e12459b](https://github.com/240xu/dsh-websearch/tree/e12459be8519abb5ba60dcc75f2dab5ecbab33b2)）
- **版本日期**：2026-12-04（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

比较有无最小来源回执时的接收方识别、引用匹配和核对耗时，判断能否改善交接。该设计尚未验证，见 [Q06](#research-q06)。

固定公开文档集比较宿主单后端、聚合和手工读原文，计量正确引用、接收方、调用数、等待和退出成本。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 265 | 42461 | — | — | 802081 |
| .js | source | 52 | 23831 | 19969 | 3330 | — |
| .mjs | source | 3 | 776 | 637 | 145 | — |
| .js | test | 55 | 11371 | 9534 | 1532 | — |
| .mjs | test | 1 | 97 | 84 | 7 | — |

</details>

**活跃度**

[![Issue 未关闭 1](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=1&color=737b86&logo=github)](https://github.com/240xu/dsh-websearch/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 1](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=1&color=737b86&logo=github)](https://github.com/240xu/dsh-websearch/issues?q=is%3Aissue+created%3A2026-11-04T02%3A02%3A20.740Z..2026-12-04T02%3A02%3A20.740Z) [![近30天关闭 3](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=3&color=737b86&logo=github)](https://github.com/240xu/dsh-websearch/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-04T02%3A02%3A20.740Z..2026-12-04T02%3A02%3A20.740Z)



统计日期：2026-12-04。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：在公开资料任务中，聚合搜索与独立抓取如何取得可追溯候选和正文，哪些限制会改变采用？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 何时需要聚合搜索与独立抓取？

**研究主题**：场景与需求、贡献与相对优势

#### 完整回答

常在 DSH 搜集公开候选并核对少量原文的研究者，需要在一次任务里区分服务失败、真正无匹配以及获取原文失败。常见原办法是宿主单后端，失败后手动切换，并用浏览器回读 PDF 或动态页面。此版 bundle 同时绑定聚合搜索 unified 与独立抓取 unified-fetch。搜索注册表列 15 个适配器，默认四个。抓取另通过宿主 API 注册，旧宿主缺少接缝时会跳过抓取注册，补丁却仍指定这个提供者，兼容结果要实际检查。这套机制把跨后端查询和部分条件抽取放进同一个宿主流程。只有一个稳定后端且很少查原文的用户，通常没有足够理由承担额外配置。返回多个候选也得由读者核实文献和事实。

#### 证据与依据

**依据 1 · 源码核查**：[cordis.patch.yml:7-22](https://github.com/240xu/dsh-websearch/blob/e12459be8519abb5ba60dcc75f2dab5ecbab33b2/cordis.patch.yml#L7-L22)

包行挂载后显式选定两类提供者。

<details>
<summary>查看原文（16行）</summary>

```text
- insert:
    - id: dsh-websearch
      name: '@240xu/dsh-websearch'
# Loader patches replace a row's `config` object wholesale (cordis-plugin-include
# applyPatches: last writer wins per top-level key), so this row must restate
# every config key the base bundle set. Both values take over the official
# `ctx.web` seams through the Host's own provider selection API: web_search
# runs through this plugin's aggregated provider, web_fetch through its
# egress-transport provider. Leaving one unset would leave several usable
# providers registered and the capability would fail with
# WEB_PROVIDER_AMBIGUOUS (audit 24-p0-landing-correction).
- id: web
  name: '@deepseek-ai/dsh-web'
  config:
    searchProvider: unified
    fetchProvider: unified-fetch
```

</details>

**依据 2 · 源码核查**：[lib/index.js:69-96](https://github.com/240xu/dsh-websearch/blob/e12459be8519abb5ba60dcc75f2dab5ecbab33b2/lib/index.js#L69-L96)

登记实际后端与默认四个。

<details>
<summary>查看原文（28行）</summary>

```text
export const BACKENDS = {
  exa: exaBackend,
  parallel: parallelBackend,
  ddg: ddgBackend,
  searxng: searxngBackend,
  brave: braveBackend,
  tavily: tavilyBackend,
  serper: serperBackend,
  mojeek: mojeekBackend,
  deepseek: deepseekBackend,
  anthropic: anthropicBackend,
  openai: openaiBackend,
  ark: arkBackend,
  // Appended last so default fan-out order is unchanged.
  // Both are opt-in (not in DEFAULT_ENABLED): their keyless tiers are metered
  // and Firecrawl's exact daily ceiling is not published by the vendor.
  firecrawl: firecrawlBackend,
  tinyfish: tinyfishBackend,
  perplexity: perplexityBackend,
};

/** All backend ids in registry order. */
const ALL_BACKENDS = Object.keys(BACKENDS);

/** Backends enabled by default (keyless only). */
// Firecrawl/TinyFish are intentionally absent here — enable them
// explicitly via the Settings toggles once their keyless quotas are reviewed.
const DEFAULT_ENABLED = ["exa", "parallel", "ddg", "searxng"];
```

</details>

**依据 3 · 源码核查**：[lib/index.js:831-847](https://github.com/240xu/dsh-websearch/blob/e12459be8519abb5ba60dcc75f2dab5ecbab33b2/lib/index.js#L831-L847)

宿主存在抓取 API 时才挂载。

<details>
<summary>查看原文（17行）</summary>

```text
  // The same plugin also registers a fetch provider through the official
  // `ctx.web.registerFetchProvider` seam. Installing the bundle pins
  // `fetchProvider: unified-fetch` (cordis.patch.yml), so the entry is not
  // just listed: web_fetch runs through this plugin's egress transport.
  // Hosts older than the fetch seam simply skip the registration.
  if (typeof ctx.web.registerFetchProvider === "function") {
    // Reader settings are read per request so a settings change applies without
    // a restart; the provider itself is stateless.
    ctx.web.registerFetchProvider(createEgressFetchProvider({
      resolveReader: () => {
        const live = resolveOptions(ctx, current());
        return { enabled: live.readerFallback === true, baseURL: live.readerBaseURL };
      },
      // Extraction sources for documents the raw fetch cannot read: PDFs, and
      // pages that only exist after JavaScript runs. Only servers whose
      // declaration names a fetchTool are consulted, so a search-only server
      // keeps working without ever being asked to fetch.
```

</details>

#### 缺口

- 没有同任务的宿主对照
  **影响**：不能推出节省切换时间或查准率提升
  **进一步探讨**：用同一组公开资料任务对照宿主单后端加浏览器

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 搜索如何受预算限制并区分空结果、部分成功与全失败？

**研究主题**：功能与机制、工程质量与复用

#### 完整回答

搜索合并过滤规则，以宿主上限和用户上限中较小的有效值限制候选。加宽与多查询各有闸门。变体内限并发并结算失败，变体间依序推进，剩余预算不足则不启动后续变体。Parallel 可由首个变体承载派生计划，只有前次计划失败后才重新按变体尝试。配置缺凭据与共享预算裁剪有各自遥测逻辑，不直接等同远端事故。有候选可以在部分失败时返回，至少一项成功但为空也保持正常空结果。多变体的倒数排名融合给原查询较高权重，排序并不核验事实。旧稿提醒整条 URL 小写误并。现版对正常 URL 保留路径大小写，只调整主机名并剔除部分跟踪信息。异常 URL 备用键仍小写。标题近似合并保留其中一个结果，别处报道的独立来源仍有被折叠的可能。

#### 证据与依据

**依据 1 · 源码核查**：[lib/provider.js:343-359](https://github.com/240xu/dsh-websearch/blob/e12459be8519abb5ba60dcc75f2dab5ecbab33b2/lib/provider.js#L343-L359)

有效结果数取更紧上限。

<details>
<summary>查看原文（17行）</summary>

```text
      const filters = normalizeFilters({
      ...(opts.filters ?? {}),
      ...(request?.filters ?? {}),
      });
        // The host sends its deployment cap as request.maxResults; the card's
        // numResults is the user's requested count. Neither alone is right:
        // cap wins when smaller (never exceed the deployment limit), the user
        // value wins when smaller (settings must actually take effect).
        const hostCap = Number(request?.maxResults);
        const userMax = opts.numResults === undefined || opts.numResults === null
          ? Number.POSITIVE_INFINITY
          : Number(opts.numResults);
        // `official` leaves the count to the consumer (the tool always sends
        // maxResults); every other tier keeps the user's explicit count as an
        // upper bound, but never exceeds the host cap.
        const finiteCaps = [hostCap, userMax].filter((n) => Number.isFinite(n) && n > 0);
        const boundedMax = finiteCaps.length > 0 ? Math.max(1, Math.min(...finiteCaps)) : 10;
```

</details>

**依据 2 · 源码核查**：[lib/provider.js:388-399](https://github.com/240xu/dsh-websearch/blob/e12459be8519abb5ba60dcc75f2dab5ecbab33b2/lib/provider.js#L388-L399)

加宽和多查询分开控制。

<details>
<summary>查看原文（12行）</summary>

```text
      // v2.8.0 coverage / multiQuery gates (both default OFF; ARAGOG (arXiv:2404.01037)
      // warns blind multi-query degrades, so the gate is deliberately strict).
      const coverage = opts.deepCoverage === true;
      // Per-backend widening: fetch more per backend, dedupe down afterwards.
      const backendMaxResults = coverage ? Math.ceil(maxResults * 1.5) : maxResults;
      const multiGate = opts.multiQueryEnabled === true && isComplexQuery(effReq.query);
      const derived = multiGate ? deriveSubQueries(effReq.query) : [effReq.query];
      // A gate-true query can still derive zero useful variants ("C vs Rust"
      // drops the one-character "C"). Treat that as single-query instead of
      // flipping cacheMode and paying for a duplicate cache entry.
      const useMulti = derived.length > 1;
      const variants = useMulti ? derived : [effReq.query];
```

</details>

**依据 3 · 源码核查**：[lib/provider.js:667-696](https://github.com/240xu/dsh-websearch/blob/e12459be8519abb5ba60dcc75f2dab5ecbab33b2/lib/provider.js#L667-L696)

分辨真实超时、预算裁剪和凭据配置。

<details>
<summary>查看原文（30行）</summary>

```text
                const timedOut = controller.signal.aborted && !(signal && signal.aborted);
                // Only a timeout caused by the shared/variant budget is
                // exempt from the breaker; a 429/500 on a clipped attempt is
                // still a real backend failure.
                // Only a material reduction from the configured timeout is
                // budget clipping. Using `remainingNow < configured - 10`
                // classified every backend that started a few milliseconds
                // late (e.g. with concurrency 1) as clipped, so a hung backend
                // never reached the breaker and each search paid the full
                // timeout again. Keep the existing "slow peer consumed most of
                // the shared budget" case clipped, but not ordinary scheduling
                // drift.
                const budgetClipped = timedOut
                  && (variantBudgetMs < configuredTimeoutMs - 1000
                    || remainingNow < configuredTimeoutMs * 0.75);
                const reason = timedOut
                  ? budgetClipped
                    ? `backend "${id}" search budget exhausted after ${effectiveTimeoutMs}ms`
                    : `backend "${id}" timed out after ${effectiveTimeoutMs}ms`
                  : String(err instanceof Error ? err.message : err);
                const msg = sanitizeError(reason, 80);
                telemetry.push({ id, ok: false, ms: Date.now() - startedAtMs, error: msg });
                // A missing API key is a configuration state, not an outage:
                // publish it for /health but keep it out of the breaker.
                if (!budgetClipped) {
                  const credentialMissing = err instanceof WebError && err.code === "WEB_PROVIDER_CREDENTIAL_MISSING";
                  health.push({
                    id, ok: false, at: Date.now(), ms: Date.now() - startedAtMs, error: msg,
                    ...(credentialMissing ? { credentialMissing: true } : {}),
                    rateLimited: rateLimited(err), keylessRejected: keylessRejected(err), retryAfterMs: retryAfterMsFrom(err),
```

</details>

**依据 4 · 源码核查**：[lib/provider.js:710-725](https://github.com/240xu/dsh-websearch/blob/e12459be8519abb5ba60dcc75f2dab5ecbab33b2/lib/provider.js#L710-L725)

变体内限并发且可汇总各自失败。

<details>
<summary>查看原文（16行）</summary>

```text
        const results = await Promise.allSettled(
          eligibleList.map(({ id, backend, beOpts }) => {
            const hooks = {
              recordRequest: (req) => recordBackendRequest(ctx, id, req),
              recordOutcome: (out) => recordBackendOutcome(ctx, id, out),
            };
            return limit(() => runBackend({ id, backend, beOpts, hooks }));
          }),
        );
        throwIfSearchAborted(signal);
        const fold = collectFanoutResults(results, eligibleList, signal);
        return { ...fold, telemetry, health };
      };

      // Fan out per variant (sequential — the limiter already parallelizes
      // backends within a variant), dedupe/rank each list, then fuse.
```

</details>

**依据 5 · 源码核查**：[lib/provider.js:744-765](https://github.com/240xu/dsh-websearch/blob/e12459be8519abb5ba60dcc75f2dab5ecbab33b2/lib/provider.js#L744-L765)

晚变体门槛和 Parallel 的单计划路径。

<details>
<summary>查看原文（22行）</summary>

```text
        // Do not start a variant that cannot get a meaningful slice: its
        // "timeout" would be budget exhaustion, not a backend outage, and
        // would contradict a success from the same backend in variant 1.
        // A 2s budget must still run three fast facets because the floor is
        // 1s; variant 1 only needs 50ms so the 1s minimum survives a clock
        // tick, while later variants need the full floor.
        const minVariantBudgetMs = Math.min(Number(opts.backendTimeoutMs) || 24000, 1000);
        if (!shouldStartVariant(variantIndex, remaining, minVariantBudgetMs)) break;
        // Per-backend timeout is a contract, not a per-variant quota: while
        // the deadline allows, a variant gets the configured timeout; later
        // variants get whatever time is left, and the deadline bounds all. Dividing by the variant count made a
        // healthy 1s backend fail at 666ms under three variants.
        const share = Math.max(1, Math.min(remaining, Number(opts.backendTimeoutMs) || 24000));
        // Parallel can merge the derived facets into one request; give it the
        // plan on the primary variant and skip it for later variants. Other
        // backends must not opt into handlesAllVariants (they cannot merge
        // facets without changing semantics).
        const searchPlan = useMulti && variantIndex === 0
          ? { objective: effReq.query, queries: variants.slice(0, 3) }
          : undefined;
        // If the single planned call failed, later variants retry the
        // plan-capable backend per facet instead of silently losing it.
```

</details>

**依据 6 · 源码核查**：[lib/provider.js:881-903](https://github.com/240xu/dsh-websearch/blob/e12459be8519abb5ba60dcc75f2dab5ecbab33b2/lib/provider.js#L881-L903)

多变体加权融合并再次去重。

<details>
<summary>查看原文（23行）</summary>

```text
      // PHASE 4 fuse: multi-query mode fuses the per-variant ranked lists with
      // RRF (k=60); single-query mode keeps the historical behavior (the one
      // list, unchanged ordering).
      // The original query keeps full weight and derived variants contribute
      // at half weight: presence in several narrow variants must not outrank a
      // page that answers the user's actual query (RRF is rank-only, so a
      // homepage repeated across sub-queries otherwise wins).
      const orderedVariants = perVariant.filter((v) => v.ordered.length > 0);
      const fused = useMulti
        ? rrfFuse(orderedVariants.map((v) => v.ordered), {
            weights: orderedVariants.map((v) => (v.query === effReq.query ? 2 : 1)),
          }).fused
        : (orderedVariants[0]?.ordered ?? []);
      // rrfFuse canonicalizes URL keys, but `url+title` mirrors can still
      // enter through different URLs; run the same dedupe policy once after
      // fusion so the result cap is not spent on duplicate stories.
      const ordered = useMulti
        ? dedupeSources(fused, opts.dedupStrategy === "url+title" ? "url+title" : "url")
        : fused;

      // If we got ANY sources, return them even if some backends failed.
      if (ordered.length > 0) {
        const sources = finalizeSources(ordered.slice(0, maxResults));
```

</details>

**依据 7 · 源码核查**：[lib/provider.js:957-967](https://github.com/240xu/dsh-websearch/blob/e12459be8519abb5ba60dcc75f2dab5ecbab33b2/lib/provider.js#L957-L967)

成功但无候选仍正常返回。

<details>
<summary>查看原文（11行）</summary>

```text
      // 2.8.2（P1）：零结果 ≠ 全部失败。所有后端成功但确实 0 条命中（冷僻查询/
      // 过滤后为空）时，原实现无条件落入下面的 throw，模型端拿到
      // `all enabled backends failed (0) - `（detail 空、计数自相矛盾），且丢弃已
      // 拿到的 mergedContent（如 Tavily 直答）。成功即空 → 正常返回空结果。
      // `allFailures.length === 0` is not the only success shape: with three
      // enabled backends, one may fail while two succeed and return zero hits
      // (filtered-out/obscure query). The old guard then threw "all enabled
      // backends failed (1)" although two thirds of the fan-out succeeded.
      // A success is a success even when the merged list is empty.
      if (allFailures.length === 0 || okCount > 0) {
        let emptyContent = perVariant.find((v) => v.mergedContent !== undefined)?.mergedContent;
```

</details>

**依据 8 · 源码核查**：[lib/util/rank.js:73-118](https://github.com/240xu/dsh-websearch/blob/e12459be8519abb5ba60dcc75f2dab5ecbab33b2/lib/util/rank.js#L73-L118)

正常 URL 保留路径大小写，按标题合并时回填缺字段。

<details>
<summary>查看原文（46行）</summary>

```text
/** Canonical dedupe key: ignore fragments and common tracking params. */
export function canonicalUrlKey(raw) {
  try {
    const u = new URL(raw);
    u.hash = "";
    // Hosts are case-insensitive; paths are not (`/A` and `/a` can differ).
    u.hostname = u.hostname.toLowerCase();
    for (const name of [...u.searchParams.keys()]) {
      if (/^utm_/i.test(name) || /^(fbclid|gclid|mc_cid|mc_eid)$/i.test(name)) u.searchParams.delete(name);
    }
    if (u.pathname === "/") u.pathname = "";
    return u.toString();
  } catch {
    // A malformed URL still needs a stable key; only the origin is case-insensitive.
    return raw.replace(/#.*$/, "").toLowerCase();
  }
}

export function dedupeSources(sources, strategy) {
  const out = [];
  const byUrl = new Map(); // urlKey -> kept source
  const keptTitles = [];   // [{ tokens }] only when strategy is url+title

  for (const s of sources ?? []) {
    if (!s || typeof s.url !== "string" || s.url.length === 0) continue;
    const key = canonicalUrlKey(s.url);
    const existing = byUrl.get(key);
    if (existing) {
      if (!existing.title && s.title) existing.title = s.title;
      if (!existing.snippet && s.snippet) existing.snippet = s.snippet;
      if (!existing.publishedAt && s.publishedAt) existing.publishedAt = s.publishedAt;
      continue;
    }

    if (strategy === "url+title" && typeof s.title === "string" && s.title.length > 0) {
      const tokens = tokenize(s.title);
      const dupOf = keptTitles.find((k) => tokenSimilarity(k.tokens, tokens) >= TITLE_DUP_THRESHOLD);
      if (dupOf) {
        // Same story from another outlet: enrich the kept entry with any
        // fields the mirror carries and the original lacks.
        if (!dupOf.source.title && s.title) dupOf.source.title = s.title;
        if (!dupOf.source.snippet && s.snippet) dupOf.source.snippet = s.snippet;
        if (!dupOf.source.publishedAt && s.publishedAt) dupOf.source.publishedAt = s.publishedAt;
        continue;
      }
    }
```

</details>

#### 缺口

- 真实后端响应速度和召回未测
  **影响**：预算机制不能换算任务总耗时或召回改善
  **进一步探讨**：固定检索集比较单后端、默认聚合和显式多查询

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 新版本如何处理旧缓存、原始查询和备用实例？

**研究主题**：缺陷与关键质疑、依赖、兼容与流程、工程质量与复用

#### 完整回答

相较旧稿，当前键纳入去重、重排、并发、超时、后端端点、模型、备用列表与凭据引用等设置，并将语言、宿主上限和时效桶纳入。凭据引用不包括本次解析得到的值，同名引用替换时不能据键推断失效。只要存在候选且没有跳过变体，部分失败的结果也可能写缓存，后端恢复后仍可能读取旧候选。TTL 零跳过缓存读写，历史另有开关。历史保存被截取的原始查询、时间与计数，同一进程串行写文件，并用连接准入保护历史路由。跨进程写入及第三方删除不在该逻辑内。旧稿认为 SearXNG 备用也接收主凭据，但现有实际 keyFor 只把它给显式主实例。与实参冲突的旧注释不能作为当前行为依据。备用仍会收到查询，自定义或其他搜索后端也应由使用者逐项确定是否允许接收。

#### 证据与依据

**依据 1 · 源码核查**：[lib/index.js:639-680](https://github.com/240xu/dsh-websearch/blob/e12459be8519abb5ba60dcc75f2dab5ecbab33b2/lib/index.js#L639-L680)

新键定义覆盖全局策略和逐后端设置。

<details>
<summary>查看原文（42行）</summary>

```text
  // The one list of values that affect cached results. provider.js flattens
  // this object instead of maintaining a second regex/list of field names.
  const cacheKeyFields = {
    intervention,
    queryShaping: !official,
    // official follows the consumer's maxResults bound; the other tiers keep
    // the user's explicit count (and still never exceed the host cap).
    numResults: official ? undefined : (config?.numResults ?? 10),
    // concurrency changes which backends start before the shared deadline,
    // so two concurrency settings can produce different result sets.
    concurrency: config?.concurrency ?? 6,
    backendTimeoutMs: config?.backendTimeoutMs ?? 24000,
    dedupStrategy: config?.dedupStrategy === "url+title" ? "url+title" : "url",
    rerank: thorough || (!official && config?.rerank === true),
    resultHeader: official ? false : config?.resultHeader !== false,
    resultTelemetry: official ? false : config?.resultTelemetry !== false,
    // v2.8.0 coverage / multiQuery. Internal multi-query stays an explicit
    // opt-in in every tier: the official consumer already lets the model send
    // 1-10 queries per call and merges them round-robin, so a "thorough"
    // preset must not multiply calls invisibly.
    multiQueryEnabled: !official && config?.multiQueryEnabled === true,
    deepCoverage: thorough || (!official && config?.deepCoverage === true),
    includeDomains,
    excludeDomains,
  };
  // Per-backend result-affecting values. Keep this beside backends[] so a new
  // backend option is added once, not in provider.js as well.
  const backendCacheKeyFields = {};
  for (const id of ALL_BACKENDS) {
    const be = backends[id];
    backendCacheKeyFields[id] = {
      apiKeyEnv: be.apiKeyEnv,
      baseURL: be.baseURL,
      model: be.model,
      ...(be.baseURLs !== undefined ? { baseURLs: be.baseURLs } : {}),
      ...(be.searchDepth !== undefined ? { searchDepth: be.searchDepth } : {}),
      safeSearch: be.safeSearch,
      includeDomains: be.includeDomains,
      excludeDomains: be.excludeDomains,
    };
  }
  Object.assign(backendCacheKeyFields, customBackendFields);
```

</details>

**依据 2 · 源码核查**：[lib/provider.js:419-449](https://github.com/240xu/dsh-websearch/blob/e12459be8519abb5ba60dcc75f2dab5ecbab33b2/lib/provider.js#L419-L449)

时效窗口或 no-store 在读缓存前处理。

<details>
<summary>查看原文（31行）</summary>

```text
      const freshnessWindowS = Number(opts.timeSensitiveCacheTtlS ?? 300);
      // `cacheTtl: 0` means no-store, so it must skip the cache instead of relying
      // on a zero lifetime: with a zero TTL the entry still got written, and a
      // later settings change would serve it as if it had been cached deliberately.
      const cacheTtlS = Number(opts.cacheTtlS ?? 900);
      const timeSensitive = isTimeSensitiveQuery(effReq.query);
      const cacheEnabled = opts.cacheEnabled === true && cache && cacheTtlS > 0
        && !(timeSensitive && freshnessWindowS === 0);
      let cacheKey = null;
      if (cacheEnabled) {
        // Result-affecting options belong in the key; otherwise a settings
        // change is masked by a hit within the cache TTL. resolveOptions()
        // owns the field list; this layer only flattens it.
        const resultOptions = { ...opts.cacheKeyFields };
        for (const id of opts.enabledBackends ?? []) {
          for (const [k, v] of Object.entries(opts.backendCacheKeyFields?.[id] ?? {})) {
            resultOptions[`${id}.${k}`] = v;
          }
        }
        resultOptions.queryLanguage = queryLanguage;
        // The same min(host,user) can come from different host bounds; the
        // truncated flag is relative to the host bound, so key it too.
        resultOptions.hostMaxResults = Number.isFinite(hostCap) && hostCap > 0 ? hostCap : null;
        // Time bucket for time-sensitive queries only; ordinary keys keep their
        // existing shape, and the clock is read only when it matters.
        if (timeSensitive) {
          const freshness = freshnessBucketFor(effReq.query, Date.now(), freshnessWindowS * 1000);
          if (freshness !== null) resultOptions.freshnessBucket = freshness.bucket;
        }
        cacheKey = cacheKeyFor({ query: effReq.query, filters, maxResults, backends: opts.enabledBackends, mode: cacheMode, resultOptions });
        const hit = cache.get(cacheKey);
```

</details>

**依据 3 · 源码核查**：[lib/provider.js:913-924](https://github.com/240xu/dsh-websearch/blob/e12459be8519abb5ba60dcc75f2dab5ecbab33b2/lib/provider.js#L913-L924)

有候选而无跳过变体时写缓存，记录原查询。

<details>
<summary>查看原文（12行）</summary>

```text
        // Store the pre-telemetry core (sources + headered content) so a cache
        // hit reproduces the exact sources and the model-facing header.
        if (cacheKey && cache && variantsSkipped === 0) {
          cache.set(cacheKey, {
            sources, content: outContent,
            truncated: maxResults === seamBound && ordered.length > maxResults,
            backendsOk: historyOk, backendsTotal: historyTotal,
          });
        }
        recordHistory(history, request?.query, sources.length, historyOk, historyTotal);
        if (opts.resultTelemetry !== false && (allTelemetry.length > 0 || cooled.size > 0)) {
          // Only backends that actually never ran get a cooldown note here.
```

</details>

**依据 4 · 源码核查**：[lib/index.js:787-800](https://github.com/240xu/dsh-websearch/blob/e12459be8519abb5ba60dcc75f2dab5ecbab33b2/lib/index.js#L787-L800)

历史独立判定是否写入。

<details>
<summary>查看原文（14行）</summary>

```text
  const historyStore = createHistoryStore({ dir: storeDir, maxEntries: HISTORY_MAX_ENTRIES });

  const provider = createUnifiedSearchProvider({
    ctx,
    resolveOptions: () => resolveOptions(ctx, current()),
    backends: BACKENDS,
    // The provider only reads and writes through get/set, both of which the
    // store already exposes; wrapping them added nothing but indirection.
    cache: searchCache,
    history: {
      record: (entry) => {
        if (resolveOptions(ctx, current()).historyEnabled !== true) return;
        historyStore.record(entry);
      },
```

</details>

**依据 5 · 源码核查**：[lib/history.js:17-43](https://github.com/240xu/dsh-websearch/blob/e12459be8519abb5ba60dcc75f2dab5ecbab33b2/lib/history.js#L17-L43)

保留原查询片段和计数，进程内串行。

<details>
<summary>查看原文（27行）</summary>

```text
function toPublicEntry(entry) {
  return {
    query: String(entry?.query ?? "").slice(0, 500),
    time: Number.isFinite(entry?.time) ? entry.time : Date.now(),
    resultCount: Math.max(0, Math.floor(Number(entry?.resultCount) || 0)),
    backendsOk: Math.max(0, Math.floor(Number(entry?.backendsOk) || 0)),
    backendsTotal: Math.max(0, Math.floor(Number(entry?.backendsTotal) || 0)),
  };
}

/**
 * Create an append-only history store.
 *
 * @param {object} opts
 * @param {string} opts.dir         directory holding history.json (created lazily)
 * @param {number} [opts.maxEntries] ring cap (default 50)
 * @returns {{ record, list, clear }}
 */
export function createHistoryStore({ dir, maxEntries = HISTORY_MAX_ENTRIES }) {
  const cap = Math.max(1, Math.floor(Number(maxEntries) || HISTORY_MAX_ENTRIES));
  const file = () => path.join(dir, "history.json");
  // Serialize every write through a promise chain: record() is called from
  // concurrent search completions; without the chain, two interleaved
  // read-modify-write cycles lose updates (arch-review P2-2). The body stays
  // synchronous (atomic tmp+rename), so the chain is the only lock needed
  // within this process; cross-process writers are out of scope and each
  // write is still atomic for readers.
```

</details>

**依据 6 · 源码核查**：[lib/history.js:136-172](https://github.com/240xu/dsh-websearch/blob/e12459be8519abb5ba60dcc75f2dab5ecbab33b2/lib/history.js#L136-L172)

通过宿主连接准入处理历史接口。

<details>
<summary>查看原文（37行）</summary>

```text
export function registerHistoryRoutes(ws, { getStore, getBackendHealth, getConnection }) {
  if (!ws || typeof ws.register !== "function") return [];
  const send = (res, code, body) => {
    res.writeHead(code, { "content-type": "application/json" });
    res.end(JSON.stringify(body));
  };
  const guarded = (handler) => (req, res) => {
    const rejection = rejectionFor(req, typeof getConnection === "function" ? getConnection() : undefined);
    if (rejection !== undefined) {
      send(res, rejection, rejectionBody(rejection));
      return;
    }
    handler(req, res);
  };
  const disposers = [];
  try {
    disposers.push(ws.register({
      kind: "exact",
      path: "/api/websearch/history",
      handler: guarded((req, res) => {
        if (req.method !== "GET" && req.method !== "HEAD") {
          send(res, 405, { ok: false, error: "method not allowed (GET only)" });
          return;
        }
        const store = getStore();
        send(res, 200, {
          ok: true,
          entries: store ? store.list() : [],
          backends: toBackendObservability(typeof getBackendHealth === "function" ? getBackendHealth() : getBackendHealth),
        });
      }),
    }));
    disposers.push(ws.register({
      kind: "exact",
      path: "/api/websearch/history/clear",
      handler: guarded((req, res) => {
        if (req.method !== "POST") {
```

</details>

**依据 7 · 源码核查**：[lib/backends/searxng.js:61-74](https://github.com/240xu/dsh-websearch/blob/e12459be8519abb5ba60dcc75f2dab5ecbab33b2/lib/backends/searxng.js#L61-L74)

实际选择器只为显式主实例提供凭据。

<details>
<summary>查看原文（14行）</summary>

```text
    const baseURL = backendOpts.baseURL ?? DEFAULT_SEARXNG_URL;
    const apiKey = await backendOpts.resolveApiKey?.(); // Optional for private instances
    // A key configured for the primary private instance must never travel to
    // a fallback (public instances are the common case) or to the default
    // public instance. Fallback instances are unauthenticated by design; put
    // the key-bearing private instance in baseURL.
    const primary = baseURL.replace(/\/$/, "");
    const keyFor = (candidate) => (candidate.replace(/\/$/, "") === primary
      && primary !== DEFAULT_SEARXNG_URL ? apiKey : undefined);

    const candidates = [];
    for (const candidate of [baseURL, ...(Array.isArray(backendOpts.baseURLs) ? backendOpts.baseURLs : [])]) {
      const trimmed = typeof candidate === "string" ? candidate.trim() : "";
      if (trimmed !== "" && !candidates.includes(trimmed)) candidates.push(trimmed);
```

</details>

**依据 8 · 源码核查**：[lib/backends/searxng.js:107-124](https://github.com/240xu/dsh-websearch/blob/e12459be8519abb5ba60dcc75f2dab5ecbab33b2/lib/backends/searxng.js#L107-L124)

备用分支调用选择器。

<details>
<summary>查看原文（18行）</summary>

```text
    const deadline = Number.isFinite(budgetMs) && budgetMs > 0 ? Date.now() + budgetMs : Infinity;
    for (const [index, candidate] of order.entries()) {
      throwIfSearchAborted(signal);
      const remaining = deadline - Date.now();
      if (remaining <= 0) break;
      const share = remaining / Math.max(1, order.length - index);
      const attemptMs = Math.max(1000, Math.min(INSTANCE_ATTEMPT_TIMEOUT_MS, share));
      const attemptController = new AbortController();
      const attemptSignal = signal ? AbortSignal.any([signal, attemptController.signal]) : attemptController.signal;
      const timer = setTimeout(() => attemptController.abort(), attemptMs);
      try {
        const sources = await queryInstance(candidate, { ...request, pageLimit: 1 }, attemptSignal, backendOpts, keyFor(candidate), hooks);
        instanceCooldowns.delete(candidate);
        return { sources };
      } catch (error) {
        if (signal?.aborted === true) throw searchAborted(signal, error);
        instanceCooldowns.set(candidate, Date.now() + INSTANCE_COOLDOWN_MS);
        if (attemptController.signal.aborted && !(signal && signal.aborted)) {
```

</details>

#### 缺口

- 未实测同名凭据替换与缓存结果
  **影响**：权限严格的部署不宜假定缓存会主动失效
  **进一步探讨**：隔离环境使用公开样件比较同名引用替换前后和清缓存后结果

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 自定义 MCP 何时参与搜索和文档抽取？

**研究主题**：功能与机制、依赖、兼容与流程、贡献与相对优势

#### 完整回答

自定义后端可显式给端点，也可复用宿主连接器页面里可读的配置。仅由组合注册且不能读取端点的连接器、非远程 HTTP 传输、无效端点和缺凭据各有失败或跳过路径。作者给出的端点探测填充待保存字段；运行探测本身需要许可，因为它会请求外部服务。搜索启用与抓取启用各自判断，抓取只考虑显式声明抽取工具且未禁用的配置。对不支持的文档类型先试 MCP，再看可选 reader，仍不合条件则留明确错误。脚本空壳也可尝试抽取，过短或失败保留原页面正文或再由 reader 尝试。普通可读 HTML 继续原通路。抽取交出目标地址且标明工具来源；MCP 路径在提供者和适配器两层检查目标。其他出站方式受各自设置约束。返回较长文字并不证明文档、引文、表格及版本被完整保留。

#### 证据与依据

**依据 1 · 源码核查**：[lib/index.js:456-469](https://github.com/240xu/dsh-websearch/blob/e12459be8519abb5ba60dcc75f2dab5ecbab33b2/lib/index.js#L456-L469)

读取配置失败有独立错误。

<details>
<summary>查看原文（14行）</summary>

```text
export function resolveHostMcpServer(ctx, name) {
  let servers;
  try {
    const manager = typeof ctx?.get === "function" ? ctx.get("mcpManager") : undefined;
    const accessor = manager?.config?.servers;
    servers = typeof accessor?.get === "function" ? accessor.get() : accessor;
  } catch {
    // Service isolation reports "cannot get property … without inject"; that is
    // this plugin's own wiring fault, not the operator's mistake.
    return { ok: false, error: "the host MCP connector list is not readable from this plugin" };
  }
  if (servers === undefined || servers === null || typeof servers !== "object") {
    return { ok: false, error: "this host exposes no MCP connectors" };
  }
```

</details>

**依据 2 · 源码核查**：[lib/index.js:487-508](https://github.com/240xu/dsh-websearch/blob/e12459be8519abb5ba60dcc75f2dab5ecbab33b2/lib/index.js#L487-L508)

组合注册、错误名称、非 HTTP 与无效端点的分支分开。

<details>
<summary>查看原文（22行）</summary>

```text
    if (registered) {
      return {
        ok: false,
        error: `connector "${name}" is registered by a composition row, and its endpoint is not readable through the connector config — add it from the connector page, or declare an endpoint instead`,
      };
    }
    const known = Object.keys(servers);
    return {
      ok: false,
      error: known.length === 0
        ? `no connector named "${name}": no connector has been added from the connector page yet`
        : `no host MCP connector named "${name}" (configured: ${known.slice(0, 8).join(", ")})`,
    };
  }
  if (entry.transport !== "streamable-http") {
    return { ok: false, error: `connector "${name}" is ${String(entry.transport)}, and a stdio server cannot serve a remote search backend` };
  }
  const url = typeof entry.url === "string" ? entry.url.trim() : "";
  if (url === "") return { ok: false, error: `connector "${name}" has no URL` };
  const reason = invalidEndpointReason(url);
  if (reason !== undefined) return { ok: false, error: `connector "${name}": ${reason}` };
  const checked = staticHeaders(entry.headers);
```

</details>

**依据 3 · 源码核查**：[lib/index.js:591-622](https://github.com/240xu/dsh-websearch/blob/e12459be8519abb5ba60dcc75f2dab5ecbab33b2/lib/index.js#L591-L622)

有效声明才加入并按搜索启用配置选择。

<details>
<summary>查看原文（32行）</summary>

```text
  const customSpec = normalizeCustomBackends(config?.customBackends, {
    resolveServer: (name) => resolveHostMcpServer(ctx, name),
  });
  const customEnabled = [];
  const customBackendFields = {};
  for (const def of customSpec.defs) {
    const ref = def.authRef === "" ? undefined : credentialRef(def.authRef);
    const backend = createCustomMcpBackend(def, {
      resolveApiKey: async () => {
        if (ref === undefined) return undefined;
        const credentials = ctx.get("credentials");
        if (credentials !== undefined) return (await credentials.resolve(ref))?.value;
        const ambient = launchEnvironmentOf(ctx).get(ref);
        return ambient !== undefined && ambient.value.length > 0 ? ambient.value : undefined;
      },
    });
    backends[backend.id] = backend;
    customBackendFields[backend.id] = {
      endpoint: def.endpoint, server: def.server, tool: def.tool, authRef: def.authRef,
      headers: def.headers,
      // These change what web_fetch returns, so they must change its cache key
      // as well; leaving them out would serve a stale body after an edit.
      fetchTool: def.fetchTool, fetchUrlArg: def.fetchUrlArg, fetchUrlArray: def.fetchUrlArray,
      fetchTextPath: def.fetchTextPath, fetchArgs: def.fetchArgs, fetchEnabled: def.fetchEnabled,
      queryArg: def.queryArg, limitArg: def.limitArg, resultsPath: def.resultsPath, format: def.format,
      urlField: def.urlField, titleField: def.titleField,
      snippetField: def.snippetField, dateField: def.dateField,
      timeoutMs: def.timeoutMs, stateless: def.stateless,
    };
    if (def.enabled) customEnabled.push(backend.id);
  }
  if (customEnabled.length > 0) enabledBackends = [...new Set([...enabledBackends, ...customEnabled])];
```

</details>

**依据 4 · 作者声明**：[CHANGELOG.md:93-104](https://github.com/240xu/dsh-websearch/blob/e12459be8519abb5ba60dcc75f2dab5ecbab33b2/CHANGELOG.md#L93-L104)

作者描述探测回填，并说明须另行保存。

<details>
<summary>查看原文（12行）</summary>

```text
## 2.43.0 - 2026-12-02

自定义 MCP 后端：从「手写 11 个字段」变成「指向官方连接器 + 一键探测」。

- **[Feature] 复用官方连接器（`server` 模式）**：`customBackends` 的条目可以用 `server: "<name>"` 指向
  「插件 → 连接器」里已经配置的 MCP 服务器，插件从宿主 `mcp-manager` 的 `servers` 读它的 URL 与静态请求头。
  端点、认证、请求头只维护一处，不用在两个地方各填一遍。只接受 `streamable-http` + 公网 HTTPS：
  `stdio` 服务器（本地命令）不能当远程搜索后端；连接器头里用宿主模板（`{{credential:…}}`）时明确报错并提示改用 `authRef`。
  与直写 `endpoint` 互斥，两者都写会报错。
- **[Feature] 探测端点（`POST /api/unified-search/mcp-inspect` + 卡片按钮）**：列工具 → 挑工具 → 跑一次样例 →
  自动推导 `resultsPath`/`urlField`/`titleField`/`snippetField`/`dateField`，并**记下该服务器要哪种握手**
  （无状态单次 vs `initialize` 会话），不用再猜 `stateless`。探测不写配置，只填待保存的草稿。
```

</details>

**依据 5 · 源码核查**：[lib/custom/fetch.js:93-113](https://github.com/240xu/dsh-websearch/blob/e12459be8519abb5ba60dcc75f2dab5ecbab33b2/lib/custom/fetch.js#L93-L113)

抓取工具主动声明、暂停、目标及凭据检查。

<details>
<summary>查看原文（21行）</summary>

```text
export function buildMcpFetchers(defs, deps = {}) {
  const callTool = deps.callTool ?? mcpCall;
  const fetchers = [];
  for (const def of defs ?? []) {
    const tool = typeof def?.fetchTool === "string" ? def.fetchTool : "";
    if (tool === "") continue;
    if (def.fetchEnabled === false) continue;
    fetchers.push({
      id: `custom:${def.id}`,
      label: def.label ?? def.id,
      async fetchText(url, signal) {
        let parsed;
        try {
          parsed = new URL(url);
        } catch {
          return "";
        }
        // A private destination never reaches a third party.
        if (!isPublicFetchTarget(parsed)) return "";
        const apiKey = typeof deps.resolveApiKey === "function" ? await deps.resolveApiKey(def) : undefined;
        if (def.authRef !== "" && (apiKey === undefined || apiKey === "")) return "";
```

</details>

**依据 6 · 源码核查**：[lib/web-fetch.js:312-363](https://github.com/240xu/dsh-websearch/blob/e12459be8519abb5ba60dcc75f2dab5ecbab33b2/lib/web-fetch.js#L312-L363)

外部工具选择与不支持媒体类型的回退和标记。

<details>
<summary>查看原文（52行）</summary>

```text
export async function extractThroughMcp(fetchers, url, signals, policy) {
  if (!Array.isArray(fetchers) || fetchers.length === 0) return undefined;
  // The provider owns this decision, not the fetcher factory: a private
  // destination must stay local no matter where the fetchers came from.
  if (!isPublicFetchTarget(url)) return undefined;
  const rpcSignal = AbortSignal.any([signals.caller, signals.timeout].filter((sig) => sig !== undefined));
  for (const fetcher of fetchers) {
    let text;
    try {
      text = await fetcher.fetchText(url.toString(), rpcSignal);
    } catch {
      // One server failing must not stop the next, and must not fail the fetch.
      continue;
    }
    if (typeof text !== "string" || text.trim().length < policy.minChars) continue;
    return {
      source: String(fetcher.label ?? "an MCP fetch tool"),
      content: `[extracted by MCP tool "${String(fetcher.label ?? "unknown")}"; ${policy.why}]\n${text}`,
    };
  }
  return undefined;
}

/** Read, byte-cap, classify, and decode the response body. */
async function readBody(response, finalUrl, limits, signals) {
  const readerEnabled = signals.reader?.enabled === true;
  const readerBase = signals.reader?.baseURL;
  const kind = classifyContentType(response.headers.get("content-type"));
  if (kind === undefined) {
    const rawType = response.headers.get("content-type");
    const mediaType = String(rawType ?? "unknown").replace(/;.*$/s, "");
    if (readerEnabled === true || (signals.mcp ?? []).length > 0) {
      // Both extraction sources get the URL, not the already-open body; cancel
      // it first so the connection is released before a second request starts.
      await response.body?.cancel?.();
      const viaMcp = await extractThroughMcp(signals.mcp, finalUrl, signals, {
        minChars: 1,
        why: `the response was ${mediaType}, which this fetcher cannot decode; layout, tables and images are omitted`,
      });
      if (viaMcp !== undefined) {
        return {
          url: finalUrl.toString(),
          statusCode: response.status,
          body: { kind: "text", content: viaMcp.content },
          truncated: viaMcp.content.length >= limits.maxBodyChars,
        };
      }
      if (readerEnabled !== true) {
        throw new WebError(
          `unsupported content type "${mediaType}" — ${unsupportedContentHint(rawType)} (no MCP fetch tool returned text either)`,
          "WEB_UNSUPPORTED_CONTENT_TYPE",
        );
```

</details>

**依据 7 · 源码核查**：[lib/web-fetch.js:434-478](https://github.com/240xu/dsh-websearch/blob/e12459be8519abb5ba60dcc75f2dab5ecbab33b2/lib/web-fetch.js#L434-L478)

空壳判断和抽取失败后的返回。

<details>
<summary>查看原文（45行）</summary>

```text
  // A JavaScript-rendered page decodes as HTML but carries no text. With the
  // reader enabled, ask it for the rendered text instead of returning a shell
  // the model cannot use. Only swap when the reader is clearly richer.
  const visible = kind === "html" ? visibleTextLength(text) : 0;
  const looksLikeShell = kind === "html"
    && visible < SHELL_TEXT_THRESHOLD
    && text.length >= visible * SHELL_MARKUP_RATIO;
  if (looksLikeShell) {
    const viaMcp = await extractThroughMcp(signals.mcp, finalUrl, signals, {
      minChars: READER_MIN_CHARS,
      why: `the raw HTML carried ${visible} characters of text because the page renders with JavaScript`,
    });
    if (viaMcp !== undefined) {
      return {
        url: finalUrl.toString(),
        statusCode: response.status,
        body: { kind: "text", content: viaMcp.content },
        truncated: viaMcp.content.length >= limits.maxBodyChars,
      };
    }
  }
  if (readerEnabled && looksLikeShell) {
    const base = String(readerBase ?? "");
    if (invalidBaseURL(base) === undefined) {
      try {
        const readerSignal = AbortSignal.any([signals.caller, signals.timeout].filter((sig) => sig !== undefined));
        const extracted = await readThroughProxy(finalUrl.toString(), base, readerSignal, limits);
        if (extracted.length >= READER_MIN_CHARS) {
          return {
            url: finalUrl.toString(),
            statusCode: response.status,
            body: {
              kind: "text",
              content: `[extracted by reader; the raw HTML carried ${visible} characters of text because the page renders with JavaScript]\n${extracted}`,
            },
            truncated: extracted.length >= limits.maxBodyChars,
          };
        }
      } catch {
        // The shell is still a valid result; a failed fallback must not turn a
        // successful fetch into an error.
      }
    }
  }
  return { url: finalUrl.toString(), statusCode: response.status, body: { kind, content: text }, truncated };
```

</details>

#### 缺口

- 外部提取的内容质量未核实
  **影响**：只能当阅读辅助，不能替代原件核对
  **进一步探讨**：对照公开 PDF、带表格原件和脚本渲染的网页

<a id="research-q05"></a>

<a id="detail-section-15"></a>

### Q05 · 首次、持续和退出负担在哪里？

**研究主题**：效果与总成本、采用判断

#### 完整回答

先用隔离 profile 和小批公开任务，设一个可靠已配置后端作为对照，记录原来的搜索和抓取提供者。安装本包会同时接管二者，必须分别检查搜索候选和原文。免密钥并非有保证的容量，作者一次网络观察出现两个默认后端不可用，也记录了按日配额变化。持续负担来自后端和变体次数、可选外部抽取以及核对去重后的候选。缓存和预算可少做一部分工作，金额和人工节省未知。出现接收方超许可、抓取和浏览器原文不一致、无法落实留存要求时，停止扩范围，恢复原宿主配置并用浏览器复查。恢复配置之外，按需要清除本地历史；已发送到外部的数据受服务方账务和保留规则支配。

#### 证据与依据

**依据 1 · 源码核查**：[cordis.patch.yml:18-22](https://github.com/240xu/dsh-websearch/blob/e12459be8519abb5ba60dcc75f2dab5ecbab33b2/cordis.patch.yml#L18-L22)

两条宿主提供者需分别检查与恢复。

```text
- id: web
  name: '@deepseek-ai/dsh-web'
  config:
    searchProvider: unified
    fetchProvider: unified-fetch
```

**依据 2 · 作者声明**：[CHANGELOG.md:31-46](https://github.com/240xu/dsh-websearch/blob/e12459be8519abb5ba60dcc75f2dab5ecbab33b2/CHANGELOG.md#L31-L46)

作者观察到默认对外端点有不同可用性及配额。

<details>
<summary>查看原文（16行）</summary>

```text
逐个后端的可用性实测，修正一处错误结论。只改文档。

- **[Docs] 重测全部 6 个免 Key 后端**（关闭缓存 + 每次全新查询 + 直接调 `BACKENDS[id].search()`，
  不是聚合遥测的一行）：`exa` / `parallel` / `firecrawl` / `tinyfish` 成功返回 5 条；
  `ddg` / `searxng` 失败。**4 可用 2 不可用**。
- **[Fix] "firecrawl 免 Key 必撞日限额、需要 Key" 是错的**：那是 2026-12-02 当天配额已用尽的观测。
  限额**按日重置**，本轮实测免 Key 返回 5 条结果（2.4 s）。README 改为「按日限额，用完当天才转 needs a key；次日恢复」。
- **[Docs] ddg 的失败原因写得更准**：不只是超时——走 HK 代理会拿到 **HTTP 202 + 反爬挑战页**
  （"Select all squares containing a duck"），所以换代理也绕不过。另记一条实现限制：`ddg` 的 endpoint
  是写死的（`DDG_ENDPOINT`），没有 baseURL 覆盖项。
- **[Docs] 公开 SearXNG 的 JSON API 事实上已不可用**：实测 7 个公开实例，
  `searx.be` / `search.inetol.net` / `baresearch.org` 全部返回反爬拦截页（Anubis / Substation / "not a bot"），
  `searx.tiekoetter.com` / `priv.au` / `paulgo.io` / `search.hbubli.cc` 返回 429，另两个连不上。
  ⇒ `searxngBaseURL` 只有指向**自建实例**才有意义。
- **[Docs] 附「失败是外部原因」的证据**：把真实形状的 payload 直接喂给后端——
  `searxng` 解析出 2 条、`parseDdgHtml` 解析出 2 条（含 `uddg` 解码、title 去标签、snippet 归属）。
```

</details>

**依据 3 · 源码核查**：[lib/provider.js:744-765](https://github.com/240xu/dsh-websearch/blob/e12459be8519abb5ba60dcc75f2dab5ecbab33b2/lib/provider.js#L744-L765)

多变体可能继续调用，并由总预算限制。

<details>
<summary>查看原文（22行）</summary>

```text
        // Do not start a variant that cannot get a meaningful slice: its
        // "timeout" would be budget exhaustion, not a backend outage, and
        // would contradict a success from the same backend in variant 1.
        // A 2s budget must still run three fast facets because the floor is
        // 1s; variant 1 only needs 50ms so the 1s minimum survives a clock
        // tick, while later variants need the full floor.
        const minVariantBudgetMs = Math.min(Number(opts.backendTimeoutMs) || 24000, 1000);
        if (!shouldStartVariant(variantIndex, remaining, minVariantBudgetMs)) break;
        // Per-backend timeout is a contract, not a per-variant quota: while
        // the deadline allows, a variant gets the configured timeout; later
        // variants get whatever time is left, and the deadline bounds all. Dividing by the variant count made a
        // healthy 1s backend fail at 666ms under three variants.
        const share = Math.max(1, Math.min(remaining, Number(opts.backendTimeoutMs) || 24000));
        // Parallel can merge the derived facets into one request; give it the
        // plan on the primary variant and skip it for later variants. Other
        // backends must not opt into handlesAllVariants (they cannot merge
        // facets without changing semantics).
        const searchPlan = useMulti && variantIndex === 0
          ? { objective: effReq.query, queries: variants.slice(0, 3) }
          : undefined;
        // If the single planned call failed, later variants retry the
        // plan-capable backend per facet instead of silently losing it.
```

</details>

**依据 4 · 源码核查**：[lib/history.js:86-97](https://github.com/240xu/dsh-websearch/blob/e12459be8519abb5ba60dcc75f2dab5ecbab33b2/lib/history.js#L86-L97)

历史清理是独立并尽力执行的操作。

<details>
<summary>查看原文（12行）</summary>

```text
    /** Empty the history. Serialised with record() so a pending append cannot
     *  resurrect an entry after the clear. */
    clear() {
      writeChain = writeChain.then(() => {
        try {
          if (existsSync(file())) unlinkSync(file());
        } catch {
          // nothing to do
        }
      });
      return writeChain;
    },
```

</details>

#### 缺口

- 没有这版的实际试用账单或恢复耗时
  **影响**：不能证明默认适合持续启用
  **进一步探讨**：记录隔离 profile 的实际调用量、配置耗时、留存和回退结果

<a id="research-q06"></a>

<a id="detail-section-16"></a>

### Q06 · 是否应为一次资料任务保存来源回执？

**研究主题**：新假设与验证

#### 完整回答

可以设计无查询正文的最小回执，记录收到的候选地址、最终正文来源类别、实际提供者、缓存状态和关键失败。现有搜索折叠遥测、抓取返回外部来源标签，但跨步骤交接仍需人工判断。可用同一套公开文档和预算对比当前输出与附回执输出，加入重复来源、公开 PDF、脚本空壳和正常空结果，计量接收方识别正确率、引用匹配、人工核对耗时与额外维护。若关键状态无法可靠取得，或记录增加麻烦却没有减少误认，应否定。若引入查询正文或凭据记载，也应否定。

#### 证据与依据

**依据 1 · 源码核查**：[lib/provider.js:877-898](https://github.com/240xu/dsh-websearch/blob/e12459be8519abb5ba60dcc75f2dab5ecbab33b2/lib/provider.js#L877-L898)

后端遥测及排序在搜索内部折叠。

<details>
<summary>查看原文（22行）</summary>

```text
      const okCount = foldedTelemetry.filter((t) => t.ok).length;
      const historyOk = new Set(allTelemetry.filter((t) => t.ok).map((t) => t.id)).size;
      const historyTotal = new Set(allTelemetry.map((t) => t.id)).size;

      // PHASE 4 fuse: multi-query mode fuses the per-variant ranked lists with
      // RRF (k=60); single-query mode keeps the historical behavior (the one
      // list, unchanged ordering).
      // The original query keeps full weight and derived variants contribute
      // at half weight: presence in several narrow variants must not outrank a
      // page that answers the user's actual query (RRF is rank-only, so a
      // homepage repeated across sub-queries otherwise wins).
      const orderedVariants = perVariant.filter((v) => v.ordered.length > 0);
      const fused = useMulti
        ? rrfFuse(orderedVariants.map((v) => v.ordered), {
            weights: orderedVariants.map((v) => (v.query === effReq.query ? 2 : 1)),
          }).fused
        : (orderedVariants[0]?.ordered ?? []);
      // rrfFuse canonicalizes URL keys, but `url+title` mirrors can still
      // enter through different URLs; run the same dedupe policy once after
      // fusion so the result cap is not spent on duplicate stories.
      const ordered = useMulti
        ? dedupeSources(fused, opts.dedupStrategy === "url+title" ? "url+title" : "url")
```

</details>

**依据 2 · 源码核查**：[lib/web-fetch.js:317-330](https://github.com/240xu/dsh-websearch/blob/e12459be8519abb5ba60dcc75f2dab5ecbab33b2/lib/web-fetch.js#L317-L330)

外部提取在文本前标记来源。

<details>
<summary>查看原文（14行）</summary>

```text
  const rpcSignal = AbortSignal.any([signals.caller, signals.timeout].filter((sig) => sig !== undefined));
  for (const fetcher of fetchers) {
    let text;
    try {
      text = await fetcher.fetchText(url.toString(), rpcSignal);
    } catch {
      // One server failing must not stop the next, and must not fail the fetch.
      continue;
    }
    if (typeof text !== "string" || text.trim().length < policy.minChars) continue;
    return {
      source: String(fetcher.label ?? "an MCP fetch tool"),
      content: `[extracted by MCP tool "${String(fetcher.label ?? "unknown")}"; ${policy.why}]\n${text}`,
    };
```

</details>

#### 缺口

- 回执尚未实现或验证
  **影响**：不计入当前能力及创新分
  **进一步探讨**：先走上述受控对照再判断该设计是否值得实施

[返回分类](../../views/categories/RESEARCH-KNOWLEDGE.md) · [返回首页](../../../README.md)
