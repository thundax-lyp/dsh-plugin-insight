# dsh-free-search

[返回分类](../../views/categories/RESEARCH-KNOWLEDGE.md) · [返回首页](../../../README.md)

源码版本：[bf71ed4](https://github.com/DDDMUC/dsh-free-search/tree/bf71ed4b862de2bf374e0a32a51c3390abb092e4)

<!-- BEGIN META -->
[![GitHub ★ 1,946](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=1%2C946&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/DDDMUC/dsh-free-search) [![npm 30d 169,379](https://img.shields.io/static/v1?label=npm+30d&message=169%2C379&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-free-search) [![最新发布 2026-12-06](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-06&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-free-search)
<!-- END META -->

> **功能**：为 DSH 提供多来源搜索和公开网页提取，支持选择引擎、失败降级与按领域查找。

> **亮点**：[Q01](#research-q01) 的多来源接线和 [Q03](#research-q03) 的精确作品入口让会话内查证更便利。

> **主要限制**：[Q02](#research-q02) 的应用端超时不能证明供应商停止计费。[Q03](#research-q03) 的 arXiv 主 ID 也不能证明修订一致。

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
  - [Q01 · 哪些查询真正走到插件，新增引擎和工具目录分别意味着什么？](#detail-section-11)
  - [Q02 · 并发多源和抓取分别应怎样理解时间与安全范围？](#detail-section-12)
  - [Q03 · 扩展卸载与论文精确命中的承诺分别如何核查？](#detail-section-13)
  - [Q04 · 如何比较单源与多源的可归因收益？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：适合在 DSH 会话中重复核对公开技术资料和论文出处的用户。

手工到原站或使用单一正式搜索服务，可以更直接地确认原文与计费来源。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
|---|---|---|
| 公共搜索 | 获取并归并多个来源 | 核对来源、有效凭据及额度 |
| 领域查询 | 定位已知学术标识 | 修订身份需回源 |
| 扩展退出 | 移除已登记扩展 | 成功后回读实际状态 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
|---|---|---|---|
| DSH Web provider 接口 | 必需 | 注册搜索与提取 | 回到宿主现有来源 |
| 已批准来源及凭据 | 按引擎 | 获取公开结果 | 保持单来源或原站 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
|---|---|---|
| 选择 | 确认实际 provider | 设置及工作区一致 |
| 校对 | 核查出处、耗时与结算 | 对不齐时回原站 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
|---|---|---|---|
| 首次 | 宿主与批准凭据 | 核实来源配置 | 实际耗时未知 |
| 持续与恢复 | 上游调用与配额 | 查原文和结算 | 多源费用未知 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
|---|---|---|
| 来源聚合 | 返回独立来源与失败信息 | 质量与单位成本 |
| 领域定位 | 作品直接查询 | 上游内容及修订一致性 |

> **思考**：[Q02](#research-q02) 的应用端超时不能证明供应商停止计费。[Q03](#research-q03) 的 arXiv 主 ID 也不能证明修订一致。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01) 的多来源接线和 [Q03](#research-q03) 的精确作品入口让会话内查证更便利。

[Q03](#research-q03) 扩展移除后重扫并回收运行缓存；[Q02](#research-q02) 区分空来源与未返回。

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q02](#research-q02) 的应用端超时不能证明供应商停止计费。[Q03](#research-q03) 的 arXiv 主 ID 也不能证明修订一致。

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q04](#research-q04) 在独立 profile 用批准的公开单源和一个源站标识开始，无法归因时退出。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

源码支持引擎与扩展路径。实际可用性、质量、费用和客户端运行均未验证。

- 已检查：作者 README、包清单、源码路径 README.md、cordis.patch.yml、lib/domain_engines.js、lib/engines/tapline.js、lib/fetch_provider.js、lib/index.js、package.json 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定根包搜索、扩展生命周期、领域查询及抓取范围。未运行真实供应商或扩展。
- 下一步：用已批准的公开任务比较单源和多源、来源及正式配额。

**分析版本**

- **仓库**：[DDDMUC/dsh-free-search](https://github.com/DDDMUC/dsh-free-search)
- **版本号**：0.9.88（[固定提交 bf71ed4](https://github.com/DDDMUC/dsh-free-search/tree/bf71ed4b862de2bf374e0a32a51c3390abb092e4)）
- **版本日期**：2026-12-02（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q04](#research-q04) 提出分开呈现应用超时和正式供应商结算，以对照任务验证误判。

用已批准的公开任务比较单源和多源、来源及正式配额。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .js | source | 82 | 25003 | 20959 | 3159 | — |
| .md | source | 6 | 2215 | — | — | 43037 |
| .mjs | source | 137 | 16346 | 13584 | 1692 | — |

</details>

**活跃度**

[![Issue 未关闭 7](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=7&color=737b86&logo=github)](https://github.com/DDDMUC/dsh-free-search/issues?q=is%3Aissue+is%3Aopen)

暂未获取：近30天新建、近30天关闭。

统计日期：2026-12-07。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：DSH 用户如何选已批准的信息来源，分辨多源响应、抓取边界与扩展卸载的真实状态？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 哪些查询真正走到插件，新增引擎和工具目录分别意味着什么？

**研究主题**：场景与需求、功能与机制、贡献与相对优势、依赖、兼容与流程

#### 完整回答

跨语言查公开软件文档和论文出处的 DSH 用户可以从会话调用已批准来源。挂载注册搜索与抓取两个不同 provider，应分别确认实际生效名称。宿主未显式指定非默认 provider 时才由运行时接管对应配置。Tapline 要求凭据，构造搜索输入和时段后发查询，清理来源标题与描述并去重限量。其响应是检索候选而非出处可靠性保证。动态工具目录只列当前启用项，以减少每次模型看到的说明长度；这个目录是可发现性安排，不能当作独立管理员访问控制。

#### 证据与依据

**依据 1 · 源码核查**：[lib/index.js:255-270](https://github.com/DDDMUC/dsh-free-search/blob/bf71ed4b862de2bf374e0a32a51c3390abb092e4/lib/index.js#L255-L270)

模型看到的引擎清单受设置约束，而不是授权边界。

<details>
<summary>查看原文（16行）</summary>

```text
//
// Only the ENABLED engines are listed. The schema is what the model reads, and a
// 44-id list costs tokens on every request whether or not the user enabled them.
// Note this is a discoverability choice, not an access rule: an unchecked engine
// still runs when named explicitly (web_search engine=…, free_search_test
// engines=[…]), so the list must be rebuilt whenever the allowlist changes -
// hence getKey() on the two tools below.
const engineIdsPrompt = (cfg) =>
  enabledEngines(
    cfg.disabledEngines ?? [],
    cfg.fallbackOrder ?? [],
    cfg.allowedEngines ?? [],
  ).join(", ");

// ---- Failure-aware fallback (issue #36) ----
// Not every failure means the same thing. quota/auth are terminal for the process (the
```

</details>

**依据 2 · 源码核查**：[lib/index.js:3045-3074](https://github.com/DDDMUC/dsh-free-search/blob/bf71ed4b862de2bf374e0a32a51c3390abb092e4/lib/index.js#L3045-L3074)

搜索与抓取拥有单独的注册及配置。

<details>
<summary>查看原文（30行）</summary>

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
```

</details>

**依据 3 · 源码核查**：[lib/engines/tapline.js:45-72](https://github.com/DDDMUC/dsh-free-search/blob/bf71ed4b862de2bf374e0a32a51c3390abb092e4/lib/engines/tapline.js#L45-L72)

按凭据、时间与结果范围发送，错误和取消分别处理。

<details>
<summary>查看原文（28行）</summary>

```text
export async function searchTapline(query, maxResults, apiKey, timeRange, signal) {
  if (!apiKey) throw new Error("Tapline search requires TAPLINE_API_KEY");
  const limit = Math.min(Math.max(Number(maxResults) || 10, 1), MAX_RESULTS);
  const params = new URLSearchParams({ query: String(query).slice(0, 400), ...buildTaplineTimeParams(timeRange) });

  let response;
  try {
    response = await proxyFetch(`${TAPLINE_URL}?${params}`, {
      method: "GET",
      redirect: "error",
      headers: {
        "x-api-key": apiKey,
        accept: "application/json",
        "user-agent": TAPLINE_USER_AGENT,
      },
      signal: AbortSignal.any([...(signal !== undefined ? [signal] : []), AbortSignal.timeout(30000)]),
    });
  } catch (error) {
    if (signal?.aborted) throw error;
    if (error?.name === "TimeoutError") throw new Error("Tapline request timed out");
    throw new Error(`Tapline request failed: ${error?.message ?? String(error)}`);
  }

  if (!response.ok) {
    const detail = await response.text().catch(() => "");
    throw new Error(taplineErrorMessage(response.status, detail));
  }

```

</details>

**依据 4 · 源码核查**：[lib/engines/tapline.js:73-97](https://github.com/DDDMUC/dsh-free-search/blob/bf71ed4b862de2bf374e0a32a51c3390abb092e4/lib/engines/tapline.js#L73-L97)

结构化响应转成去重来源。

<details>
<summary>查看原文（25行）</summary>

```text
  let data;
  try {
    data = await response.json();
  } catch {
    throw new Error("Tapline returned an invalid JSON response");
  }

  const items = Array.isArray(data?.results) ? data.results : [];
  const sources = items
    .map((item) => {
      const link = String(item?.url ?? "").trim();
      if (!link) return null;
      const snippet = stripTags(String(item?.description ?? "")).trim();
      const date = publishedDate(item?.published_at);
      return {
        url: link,
        ...(item?.title ? { title: stripTags(String(item.title)) } : {}),
        ...(snippet ? { snippet } : {}),
        ...(date ? { publishedAt: date } : {}),
      };
    })
    .filter(Boolean);

  return { sources: uniqueSources(sources, limit), truncated: false };
}
```

</details>

#### 缺口

- 未实际核对供应商配额、授权、价格和结果质量。
  **影响**：固定代码只支持接线和状态推断。
  **进一步探讨**：用公开样例和正式许可核对实际 provider 与出处。

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 并发多源和抓取分别应怎样理解时间与安全范围？

**研究主题**：功能与机制、缺陷与关键质疑、效果与总成本

#### 完整回答

顺序策略在候选间处理空结果与错误；并发策略在完成集合和本轮截止之间取结果，未合入条目记超时，完成但没有来源的引擎与成功来源区分。截止时间仅限制本轮可见结果，不能证明下游调用同时终止或不计量。抓取预先检查目标地址，但后续可能由不同的传输或服务完成，不能把该预查当成各主机、代理与外部服务拥有同样的边界。对公开网页之外的内容应使用该部署允许的官方读取方式。

#### 证据与依据

**依据 1 · 源码核查**：[lib/index.js:3517-3545](https://github.com/DDDMUC/dsh-free-search/blob/bf71ed4b862de2bf374e0a32a51c3390abb092e4/lib/index.js#L3517-L3545)

区分超时、成功和空来源；并发截止无统一撤销。

<details>
<summary>查看原文（29行）</summary>

```text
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

**依据 2 · 源码核查**：[lib/fetch_provider.js:417-442](https://github.com/DDDMUC/dsh-free-search/blob/bf71ed4b862de2bf374e0a32a51c3390abb092e4/lib/fetch_provider.js#L417-L442)

主抓取逻辑在选择能力前共用目标预查。

<details>
<summary>查看原文（26行）</summary>

```text
  validateUrl = assertPublicUrl,
  deepseekFetch = () => ({ baseUrl: "", apiKey: "" }),
}) {
  // 每个 provider 实例按 proxy URL 复用同一条隧道 agent。
  const proxyAgents = new Map();
  return {
    id: "fs-quality-fetch",
    /** 廉价本地可用性检查（seam 契约要求，禁止网络调用）。 */
    available() { return true; },
    async fetch(request, signal) {
      const url = String(request?.url || "");
      // 协议校验交给下面的 SSRF guard（只放行 http/https）。早期版本在这里直接
      // 拒绝非 https 目标，等于把 T1 直连的限制提升成了 provider 级断言，连带把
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
```

</details>

#### 缺口

- 供应商响应迟延后是否已计入额度，以及各传输边界未实测。
  **影响**：无法保证超时或拒绝都无外部开销。
  **进一步探讨**：使用已批准的公共 URL 和模拟供应商对照本轮输出与结算。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 扩展卸载与论文精确命中的承诺分别如何核查？

**研究主题**：工程质量与复用、缺陷与关键质疑

#### 完整回答

设置桥先检查真实已安装扩展名，再定位 profile 交给包管理器移除。返回成功前重扫目录，撤回已消失引擎的运行入口和独占的凭据映射，仍被其他引擎使用的映射保留。确认卸载应回读 profile、可见列表和后续正常行为，不把界面成功扩展为删除所有配置或回收上游密钥。领域搜索保留直接处理完整 DOI 与 arXiv ID 的入口。DOI 对照作品标识，arXiv 主 ID 可用于定位，但指定修订仍需以作者站点版本证据核查。

#### 证据与依据

**依据 1 · 源码核查**：[lib/index.js:407-425](https://github.com/DDDMUC/dsh-free-search/blob/bf71ed4b862de2bf374e0a32a51c3390abb092e4/lib/index.js#L407-L425)

按删除的扩展 ID 回收映射，保留仍被其他引擎使用的凭据引用。

<details>
<summary>查看原文（19行）</summary>

```text
  // 包被移除后不能留下残留：id 集合清了，但 REQUIRED_CREDENTIALS /
  // KEY_REF_MAP / engineRunners 都是按 id 追加的，必须一起撤销。
  const removed = previousIds.filter((id) => !externalEngineIds.has(id));
  for (const id of removed) {
    const names = Array.isArray(REQUIRED_CREDENTIALS[id]) ? REQUIRED_CREDENTIALS[id] : [];
    delete REQUIRED_CREDENTIALS[id];
    for (const entry of names) {
      const name = typeof entry === "string" ? entry : entry?.env;
      // 只删「没有别的引擎还在用」的名字：内置引擎可能声明了同一个环境变量。
      if (typeof name === "string" && KEY_REF_MAP[name] === name) {
        const stillUsed = Object.values(REQUIRED_CREDENTIALS).some((list) =>
          (Array.isArray(list) ? list : []).some((item) => (typeof item === "string" ? item : item?.env) === name)
        );
        if (!stillUsed) delete KEY_REF_MAP[name];
      }
    }
  }
  if (removed.length > 0 && typeof pruneExternalRunners === "function") pruneExternalRunners(removed);
}
```

</details>

**依据 2 · 源码核查**：[lib/index.js:1290-1309](https://github.com/DDDMUC/dsh-free-search/blob/bf71ed4b862de2bf374e0a32a51c3390abb092e4/lib/index.js#L1290-L1309)

已安装包匹配后移除并重扫。

<details>
<summary>查看原文（20行）</summary>

```text
    async extensionsRemove(request) {
      const packageName = typeof request?.packageName === "string" ? request.packageName.trim() : "";
      const installed = extensions.installed ? extensions.installed() : [];
      const known = installed.some((engine) => engine.packageName === packageName);
      if (!known) {
        return {
          ok: false,
          code: "not-installed",
          message: `"${packageName}" is not an installed engine package`,
        };
      }
      const profileDir = extensions.profileDir ? extensions.profileDir() : null;
      if (profileDir === null) {
        return { ok: false, code: "install-not-found", message: "could not locate a dsh profile to remove from" };
      }
      const result = await startRemove({ profileDir, packageName, dshHome: dshHomeDir() });
      if (!result.ok) return result;
      // 卸完立刻重扫：runner、凭据槽位、describe 清单都要跟着消失。
      if (extensions.rescan) await extensions.rescan();
      return { ok: true, value: { packageName, ...result, engines: extensions.installed ? extensions.installed() : [] } };
```

</details>

**依据 3 · 源码核查**：[lib/domain_engines.js:120-146](https://github.com/DDDMUC/dsh-free-search/blob/bf71ed4b862de2bf374e0a32a51c3390abb092e4/lib/domain_engines.js#L120-L146)

DOI 精确查询与关键词路径分开。

<details>
<summary>查看原文（27行）</summary>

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
```

</details>

**依据 4 · 源码核查**：[lib/domain_engines.js:167-190](https://github.com/DDDMUC/dsh-free-search/blob/bf71ed4b862de2bf374e0a32a51c3390abb092e4/lib/domain_engines.js#L167-L190)

arXiv 按 ID 查询及身份过滤，修订需回源。

<details>
<summary>查看原文（24行）</summary>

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
```

</details>

#### 缺口

- 没有实际扩展移除、重启、多修订论文的同版本回读。
  **影响**：不能承诺停用后的全部状态或确定论文修订。
  **进一步探讨**：可在空 profile 使用已批准样例验证，始终另核对官方 DOI 和版本。

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 如何比较单源与多源的可归因收益？

**研究主题**：采用判断、新假设与验证、效果与总成本

#### 完整回答

在个人测试 profile 用一条公开技术主题和一个已知学术标识进行对照。真实合格结果须能回到原文；比较单源与批准多源的来源覆盖、人工核对时长和实际供应商消耗。首先用最小来源集合，避免在同轮引入未经审查的扩展。可验证的假设是将应用端可见超时与供应商结算分别放在一次查询回执里，减少把超时误认作免费。若不能减少归因错误或使验证更慢，就使用单源与原站交叉查验。

#### 证据与依据

**依据 1 · 源码核查**：[lib/index.js:3517-3545](https://github.com/DDDMUC/dsh-free-search/blob/bf71ed4b862de2bf374e0a32a51c3390abb092e4/lib/index.js#L3517-L3545)

程序能区分本轮可见结果范围。

<details>
<summary>查看原文（29行）</summary>

```text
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

**依据 2 · 源码核查**：[lib/index.js:1290-1309](https://github.com/DDDMUC/dsh-free-search/blob/bf71ed4b862de2bf374e0a32a51c3390abb092e4/lib/index.js#L1290-L1309)

扩展拥有在本轮外移除并回读的退出路径。

<details>
<summary>查看原文（20行）</summary>

```text
    async extensionsRemove(request) {
      const packageName = typeof request?.packageName === "string" ? request.packageName.trim() : "";
      const installed = extensions.installed ? extensions.installed() : [];
      const known = installed.some((engine) => engine.packageName === packageName);
      if (!known) {
        return {
          ok: false,
          code: "not-installed",
          message: `"${packageName}" is not an installed engine package`,
        };
      }
      const profileDir = extensions.profileDir ? extensions.profileDir() : null;
      if (profileDir === null) {
        return { ok: false, code: "install-not-found", message: "could not locate a dsh profile to remove from" };
      }
      const result = await startRemove({ profileDir, packageName, dshHome: dshHomeDir() });
      if (!result.ok) return result;
      // 卸完立刻重扫：runner、凭据槽位、describe 清单都要跟着消失。
      if (extensions.rescan) await extensions.rescan();
      return { ok: true, value: { packageName, ...result, engines: extensions.installed ? extensions.installed() : [] } };
```

</details>

#### 缺口

- 缺可复核的同任务供应商费用与来源结果。
  **影响**：可采用价值仅支持有条件地小范围验证。
  **进一步探讨**：记录某次查询所有参与来源、输出和正式配额。

[返回分类](../../views/categories/RESEARCH-KNOWLEDGE.md) · [返回首页](../../../README.md)
