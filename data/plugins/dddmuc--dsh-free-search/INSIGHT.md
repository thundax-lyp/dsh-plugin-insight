# DSH Free Search

[返回分类](../../views/categories/RESEARCH-KNOWLEDGE.md) · [返回首页](../../../README.md)

源码版本：[1a49fec](https://github.com/DDDMUC/dsh-free-search/tree/1a49fec5a51ef5b516d85417d0187e72e1965c00)

<!-- BEGIN META -->
[![GitHub ★ 2,170](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=2%2C170&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/DDDMUC/dsh-free-search) [![npm 30d 172,540](https://img.shields.io/static/v1?label=npm+30d&message=172%2C540&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-free-search) [![最新发布 2026-12-14](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-14&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-free-search)
<!-- END META -->

> **功能**：在 DSH 内按来源检索网页，控制失败回退并汇总多源结果。

> **亮点**：空结果和其他失败分别判断，便于控制换源范围。[Q01](#research-q01)

> **主要限制**：部分结果可能漏掉慢来源，同一论文的版本仍需单独确认。[Q02](#research-q02)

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
  - [Q01 · 哪些失败会触发换源？](#detail-section-11)
  - [Q02 · 按时返回能确认版次吗？](#detail-section-12)
  - [Q03 · 如何评估多源成本？](#detail-section-13)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：用多个来源查找同一论文的研究人员。[Q01](#research-q01)

逐站检索需要自己重试并合并。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 查询 | 按类别换源 | 需要选中提供方 |
| 多源 | 汇总候选 | 可能不齐 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| 网页接口 | 必需 | 提供检索 | 无法注册 |
| 外部来源 | 必需 | 返回候选 | 可能为空 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 设置 | 用户限定来源 | 确认选中 |
| 查证 | 打开论文 | 核对版本 |
| 退出 | 恢复单源 | 另查账单 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次使用 | 网络资源 | 选择来源 | 计价随服务 |
| 持续使用 | 请求费用 | 核对版次 | 按来源变化 |
| 失败恢复 | 可能重复计费 | 对账 | 费用未知 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 换源 | 可限制 | 覆盖率 |
| 限时 | 保留候选 | 实际账单 |

> **思考**：部分结果可能漏掉慢来源，同一论文的版本仍需单独确认。[Q02](#research-q02)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：空结果和其他失败分别判断，便于控制换源范围。[Q01](#research-q01)

限时结果与引擎状态分开记录。

<a id="detail-section-5"></a>

### 1.4 主要限制

部分结果可能漏掉慢来源，同一论文的版本仍需单独确认。[Q02](#research-q02)

<a id="detail-section-6"></a>

### 1.5 使用建议

只用公开编号试查。[Q03](#research-q03)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

源码支持上述流程，实际效果和投入尚待验证。

- 已检查：作者 README、包清单、源码路径 cordis.patch.yml、lib/index.js、lib/domain_engines.js 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：仅对当前版本作静态分析。
- 下一步：按正确确认版本的论文统计总费用。

**分析版本**

- **仓库**：[DDDMUC/dsh-free-search](https://github.com/DDDMUC/dsh-free-search)
- **版本号**：1.3.3（[固定提交 1a49fec](https://github.com/DDDMUC/dsh-free-search/tree/1a49fec5a51ef5b516d85417d0187e72e1965c00)）
- **版本日期**：2026-12-17（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

将等待超时与结算并列或可减少费用误判。[Q03](#research-q03)

按正确确认版本的论文统计总费用。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .js | source | 101 | 33746 | 28083 | 4409 | — |
| .md | source | 37 | 2630 | — | — | 35988 |
| .mjs | source | 176 | 24990 | 20793 | 2694 | — |

</details>

**活跃度**

[![Issue 未关闭 5](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=5&color=737b86&logo=github)](https://github.com/DDDMUC/dsh-free-search/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 56](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=56&color=737b86&logo=github)](https://github.com/DDDMUC/dsh-free-search/issues?q=is%3Aissue+created%3A2026-11-17T12%3A21%3A53.800Z..2026-12-17T12%3A21%3A53.800Z) [![近30天关闭 59](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=59&color=737b86&logo=github)](https://github.com/DDDMUC/dsh-free-search/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-17T12%3A21%3A53.800Z..2026-12-17T12%3A21%3A53.800Z)



统计日期：2026-12-17。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：多源查证论文时怎样识别部分结果？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 哪些失败会触发换源？

**研究主题**：场景与需求、功能与机制、贡献与相对优势、依赖、兼容与流程

#### 完整回答

研究者在会话里查论文时，需宿主提供网页接口并选择相应提供方。插件分别注册检索和抓取，补丁自身只插入插件配置。按序查找时遇到空结果也要看是否允许对无效响应换源，其他错误按类别判断，不在范围内会停止。因此可控制一次查询会继续发到哪些来源，仍要确认实际引擎列表。

#### 证据与依据

**依据 1 · 源码核查**：[cordis.patch.yml:28-33](https://github.com/DDDMUC/dsh-free-search/blob/1a49fec5a51ef5b516d85417d0187e72e1965c00/cordis.patch.yml#L28-L33)

插入行。

```text
- insert:
    - id: web-search-free
      name: dsh-free-search
      config:
        disabledEngines: []
        bingMarket: zh-CN
```

**依据 2 · 源码核查**：[lib/index.js:3551-3551](https://github.com/DDDMUC/dsh-free-search/blob/1a49fec5a51ef5b516d85417d0187e72e1965c00/lib/index.js#L3551-L3551)

检索注册。

```text
  registerOnce(() => ctx.web.registerSearchProvider(provider), provider, "search provider");
```

**依据 3 · 源码核查**：[lib/index.js:3595-3595](https://github.com/DDDMUC/dsh-free-search/blob/1a49fec5a51ef5b516d85417d0187e72e1965c00/lib/index.js#L3595-L3595)

抓取注册。

```text
  registerOnce(() => ctx.web.registerFetchProvider(fetchProvider), fetchProvider, "fetch provider");
```

**依据 4 · 源码核查**：[lib/index.js:3251-3256](https://github.com/DDDMUC/dsh-free-search/blob/1a49fec5a51ef5b516d85417d0187e72e1965c00/lib/index.js#L3251-L3256)

空结果。

```text
          if (engine === preferred) { preferredFailure = "returned 0 results"; preferredFailureClass = "invalid-response"; }
          if (!fallbackOnSet.has("invalid-response")) {
            blockedFailure = { engine, failure: { class: "invalid-response", message: "returned 0 results" } };
            logger.warn('free-search: ' + engine + ' returned 0 results and "invalid-response" is not in fallbackOn, stopping');
            break;
          }
```

**依据 5 · 源码核查**：[lib/index.js:3286-3298](https://github.com/DDDMUC/dsh-free-search/blob/1a49fec5a51ef5b516d85417d0187e72e1965c00/lib/index.js#L3286-L3298)

停止条件。

<details>
<summary>查看原文（13行）</summary>

```text
          if (!fallbackOnSet.has(failure.class)) {
            blockedFailure = { engine, failure: { ...failure, message } };
            logger.warn('free-search: engine "' + engine + '" failed [' + failure.class + '] (' + message + ') and "' + failure.class + '" is not in fallbackOn, stopping');
            break;
          }
          logger.warn(`free-search: engine "${engine}" failed [${failure.class}] (${message}), trying next engine`);
        }
      }
      if (blockedFailure) {
        throw new Error(
          'search stopped after "' + blockedFailure.engine + '" failed: ' + blockedFailure.failure.message +
            ' — the failure class "' + blockedFailure.failure.class + '" is not enabled in fallbackOn, so no other engine was tried'
        );
```

</details>

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 按时返回能确认版次吗？

**研究主题**：缺陷与关键质疑、工程质量与复用

#### 完整回答

多源路径单独记录每个引擎的结果，到达共同截止时间时给未完成者标超时，已有结果仍可用。竞速结束只代表应用停止等待，无法据此判定供应商是否继续处理。论文比对还会移除 arXiv 版本后缀，命中同一作品仍要到原文核实引用版次。

#### 证据与依据

**依据 1 · 源码核查**：[lib/index.js:4017-4044](https://github.com/DDDMUC/dsh-free-search/blob/1a49fec5a51ef5b516d85417d0187e72e1965c00/lib/index.js#L4017-L4044)

逐源记录与竞速。

<details>
<summary>查看原文（28行）</summary>

```text
    // 到点时**已返回的引擎照常入账**（部分结果优先），未返回的记为 timeout。
    const multiDeadlineAt = Date.now() + SEARCH_BUDGET_MS;
    const outcomes = [];
    // #144：面板要看到每个引擎的起止，否则 multi 那条记录只剩「引擎 暂无」。
    const runEngine = async (engine) => {
      attemptedEngines.push(engine);
      const act = activityCurrentRun();
      if (act) activityEngineStart(act, engine);
      try {
        const res = await runEngineTest(engine, q, timeRange, limit);
        outcomes.push({ engine, res });
        if (act) {
          if (res?.ok === false) activityEngineEnd(act, engine, { error: res.error, accessMode: accessModeOf(res) });
          else activityEngineEnd(act, engine, { count: res?.sources?.length ?? 0, accessMode: accessModeOf(res) });
        }
      } catch (error) {
        outcomes.push({ engine, res: { ok: false, error: error instanceof Error ? error.message : String(error) } });
        if (act) activityEngineEnd(act, engine, { error });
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

**依据 2 · 源码核查**：[lib/domain_engines.js:312-324](https://github.com/DDDMUC/dsh-free-search/blob/1a49fec5a51ef5b516d85417d0187e72e1965c00/lib/domain_engines.js#L312-L324)

剥离版本再核对。

<details>
<summary>查看原文（13行）</summary>

```text
      if (opens !== closes) {
        throw new Error("arXiv returned an unbalanced Atom feed");
      }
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
```

</details>

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 如何评估多源成本？

**研究主题**：采用判断、效果与总成本、新假设与验证

#### 完整回答

先限定来源，用一组公开且有多个版本的论文做单源对照。记录完整编号、超时来源和最终账单，按确认版次的篇数摊算请求及复核成本。若分列超时与账单可减少误以为未收费的判断，再保留此表；额外查询未改善版次核对就恢复单源。

#### 证据与依据

**依据 1 · 源码核查**：[cordis.patch.yml:7-8](https://github.com/DDDMUC/dsh-free-search/blob/1a49fec5a51ef5b516d85417d0187e72e1965c00/cordis.patch.yml#L7-L8)

部分引擎有单次成本。

```text
#   provider: auto        # 留空 = 自动（中国出口用 bing，其它用 parallel）；engine id: ddg / bing / baidu / kimi / aliyun / doubao / openai / gemini / claude / auto / multi / ...
#   (openai/gemini/claude are model-based and bill per search; they run only when selected explicitly)
```

**依据 2 · 源码核查**：[lib/index.js:4037-4044](https://github.com/DDDMUC/dsh-free-search/blob/1a49fec5a51ef5b516d85417d0187e72e1965c00/lib/index.js#L4037-L4044)

超时标志。

```text
    await Promise.race([
      Promise.all(selectedEngines.map(runEngine)),
      new Promise((resolve) => setTimeout(resolve, Math.max(0, multiDeadlineAt - Date.now()))),
    ]);
    const settledEngines = new Set(outcomes.map((o) => o.engine));
    for (const engine of selectedEngines) {
      if (!settledEngines.has(engine)) failedEngines.push(`${engine} [timeout] (search budget exceeded)`);
    }
```

#### 缺口

- 没有供应商账单。
  **影响**：无法估算实际单篇价格。
  **进一步探讨**：按正确确认版本的论文统计总费用。

[返回分类](../../views/categories/RESEARCH-KNOWLEDGE.md) · [返回首页](../../../README.md)
