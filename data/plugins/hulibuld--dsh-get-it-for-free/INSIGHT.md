# dsh-get-it-for-free

[返回分类](../../views/categories/INFRASTRUCTURE.md) · [返回首页](../../../README.md)

源码版本：[ee30b18](https://github.com/hulibuld/dsh-get-it-for-free/tree/ee30b185252f7f4d9f7037bd3f2ddc1464ac973d)

<!-- BEGIN META -->
[![GitHub ★ 38](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=38&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/hulibuld/dsh-get-it-for-free) [![npm 30d 5,879](https://img.shields.io/static/v1?label=npm+30d&message=5%2C879&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-get-it-for-free) [![最新发布 2026-12-16](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-16&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-get-it-for-free)
<!-- END META -->

> **功能**：将账号渠道接入模型选择器并提供模型池同步。

> **亮点**：把多轮清单整理成增删变更记录，减少人工对表。[Q02](#research-q02)

> **主要限制**：没有变化也可能是没拿到新列表，旧记录的时间不能独立证明可用性。[Q02](#research-q02)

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
  - [Q01 · 宿主如何发现模型？](#detail-section-11)
  - [Q02 · 同步失败会改变列表吗？](#detail-section-12)
  - [Q03 · 何时值得交给它管理？](#detail-section-13)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：渠道维护者要知道哪些模型刚加入、退出或改变。

逐个打开渠道页面手工比对。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力|主要用途|使用条件与边界 |
| ---|---|--- |
| 目录发现|过滤模型|仅候选 |
| 变化记录|核对增删|失败可能保旧 |

#### 启动与依赖

| 依赖或条件|是否必需|用途|缺失或不满足时 |
| ---|---|---|--- |
| 模型服务|必需|注册适配器|无法提供路由 |
| 授权渠道|核验必需|取得清单|无法确认可用性 |

#### 启动步骤

| 步骤|执行者与动作|成功判据或失败处理 |
| ---|---|--- |
| 准备|维护者核实渠道权限|保留原清单 |
| 加载|检查网页设置页|查看宿主是否支持发现 |
| 同步|查看变化与错误|异常不认定下架 |
| 验收|对照渠道原始列表|不符回退 |

#### 成本

| 阶段|现金与资源成本|人工与时间投入|已知条件与未知项 |
| ---|---|---|--- |
| 首次使用|账户费用未知|核对权限|耗时未知 |
| 持续使用|周期探测资源|复核差异|额度未知 |
| 失败恢复|重查开销未知|回原渠道确认|频次未测 |

#### 效果

| 效果项|当前证据支持|尚不能确定 |
| ---|---|--- |
| 模型变更|可保留旧记录并计算差异|实际可调用性未知 |

> **思考**：没有变化也可能是没拿到新列表，旧记录的时间不能独立证明可用性。[Q02](#research-q02)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：把多轮清单整理成增删变更记录，减少人工对表。[Q02](#research-q02)

失败保旧避免误删，但要结合本轮报告解释。

<a id="detail-section-5"></a>

### 1.4 主要限制

没有变化也可能是没拿到新列表，旧记录的时间不能独立证明可用性。[Q02](#research-q02)

<a id="detail-section-6"></a>

### 1.5 使用建议

暂保留渠道原始清单，看到陈旧或错误标记便停止据此选型。[Q03](#research-q03)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

差异分支可查，实际可用性和提示收益未知。

- 已检查：作者 README、包清单、源码路径 README.md、package.json、cordis.patch.yml、client.js、index.js、src/app/model-refresh.js、src/model-sync.js 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：核对模型发现与同步，不验证登录、签到或渠道条款。
- 下一步：对照异常和正常变更时的误判率。

**分析版本**

- **仓库**：[hulibuld/dsh-get-it-for-free](https://github.com/hulibuld/dsh-get-it-for-free)
- **版本号**：3.8.3（[固定提交 ee30b18](https://github.com/hulibuld/dsh-get-it-for-free/tree/ee30b185252f7f4d9f7037bd3f2ddc1464ac973d)）
- **版本日期**：2026-12-20（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

分列成功读取和最近尝试时间，或能减少误读。[Q03](#research-q03)

对照异常和正常变更时的误判率。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .js | source | 145 | 34953 | 32473 | 1088 | — |
| .md | source | 5 | 593 | — | — | 19216 |
| .mjs | source | 6 | 1568 | 1303 | 197 | — |
| .mjs | test | 14 | 2182 | 1817 | 219 | — |

</details>

**活跃度**

[![Issue 未关闭 12](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=12&color=737b86&logo=github)](https://github.com/hulibuld/dsh-get-it-for-free/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 10](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=10&color=737b86&logo=github)](https://github.com/hulibuld/dsh-get-it-for-free/issues?q=is%3Aissue+created%3A2026-11-23T02%3A56%3A04.089Z..2026-12-23T02%3A56%3A04.089Z) [![近30天关闭 1](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=1&color=737b86&logo=github)](https://github.com/hulibuld/dsh-get-it-for-free/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-23T02%3A56%3A04.089Z..2026-12-23T02%3A56%3A04.089Z)



统计日期：2026-12-23。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：同步模型池后能否把列表当作当前可用性依据？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 宿主如何发现模型？

**研究主题**：功能与机制、场景与需求、依赖、兼容与流程

#### 完整回答

维护多个已授权渠道的用户可以在宿主查找候选模型。网页注册设置页，宿主注册适配器，若支持发现接口，调用时强制刷新并将目录按渠道声明的模型标识过滤，返回窗口和输入类型。后台另有定期刷新，失败仅记录警告。可见条目表示当前筛选结果，未验证实际生成和额度。

#### 证据与依据

**依据 1 · 作者声明**：[README.md:1-3](https://github.com/hulibuld/dsh-get-it-for-free/blob/ee30b185252f7f4d9f7037bd3f2ddc1464ac973d/README.md#L1-L3)

作者定位。

```text
# dsh-get-it-for-free

把免费、签到型的大模型账号渠道接进 DeepSeek。设置里登录账号、每日签到、同步可用模型池，模型以普通 provider 出现在模型选择器里。
```

**依据 2 · 源码核查**：[package.json:15-19](https://github.com/hulibuld/dsh-get-it-for-free/blob/ee30b185252f7f4d9f7037bd3f2ddc1464ac973d/package.json#L15-L19)

入口。

```text
  "exports": {
    ".": "./index.js",
    "./client": "./client.js",
    "./package.json": "./package.json",
    "./locale/*.json": "./locale/*.json"
```

**依据 3 · 源码核查**：[package.json:54-62](https://github.com/hulibuld/dsh-get-it-for-free/blob/ee30b185252f7f4d9f7037bd3f2ddc1464ac973d/package.json#L54-L62)

网页与补丁。

```text
  "dsh": {
    "bundle": {
      "patch": "./cordis.patch.yml"
    },
    "client": {
      "platform": "web",
      "immediately": true,
      "inject": []
    }
```

**依据 4 · 源码核查**：[cordis.patch.yml:5-8](https://github.com/hulibuld/dsh-get-it-for-free/blob/ee30b185252f7f4d9f7037bd3f2ddc1464ac973d/cordis.patch.yml#L5-L8)

加载。

```text
- insert:
    - id: get-it-for-free
      name: 'dsh-get-it-for-free'
      config: {}
```

**依据 5 · 源码核查**：[client.js:3966-3972](https://github.com/hulibuld/dsh-get-it-for-free/blob/ee30b185252f7f4d9f7037bd3f2ddc1464ac973d/client.js#L3966-L3972)

设置页。

```text
  ctx.slots.inject("settings.section", () => ctx.slots.register({
    name: "settings.section",
    id: "get-it-for-free",
    order: 35,
    label: /* @__PURE__ */ __name(() => "Get It For Free", "label"),
    locale: NS
  }, (props) => h(SettingsPage, { ...props, locale: localeTag(ctx), ctx })));
```

**依据 6 · 源码核查**：[index.js:96-112](https://github.com/hulibuld/dsh-get-it-for-free/blob/ee30b185252f7f4d9f7037bd3f2ddc1464ac973d/index.js#L96-L112)

发现过滤。

<details>
<summary>查看原文（17行）</summary>

```text
  const registration = ctx.llm.registerAdapter([ROUTE_MAIN, ROUTE_REGION], adapter)
  ctx.llm.registerConfigurableProviders?.([
    { provider: ROUTE_MAIN, displayName: ROUTE_LABELS[ROUTE_MAIN], settingsNs: ctx.fiber?.entry?.options?.id ?? name, settingsPath: [] },
  ])
  ctx.llm.registerModelDiscovery?.(ctx.fiber?.entry?.options?.id ?? name, async () => {
    await refreshCatalog({ probe: true, force: true })
    const advertised = new Set(Object.values(state().membership).flat())
    return modelRuntime.catalog
      .filter(entry => advertised.has(entry.id))
      .map(entry => ({
        id: entry.id,
        name: entry.name,
        contextWindow: entry.contextWindow,
        maxTokens: entry.maxOutput,
        inputModalities: entry.vision ? ['text', 'image'] : ['text'],
      }))
  })
```

</details>

**依据 7 · 源码核查**：[index.js:411-417](https://github.com/hulibuld/dsh-get-it-for-free/blob/ee30b185252f7f4d9f7037bd3f2ddc1464ac973d/index.js#L411-L417)

后台刷新。

```text
  every(() => {
    void (async () => { await watchEgress(); await refreshCatalog({ probe: true }) })()
      .catch(error => logger.warn?.(`get-it-for-free: periodic refresh failed (${error?.message ?? error})`))
  }, () => positiveOr(settings.get().probeIntervalMinutes, 15, 1) * 60_000)

  modelRefresh.arm()
  ctx.effect(() => () => modelRefresh.dispose(), 'get-it-for-free: model refresh')
```

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 同步失败会改变列表吗？

**研究主题**：缺陷与关键质疑、工程质量与复用、贡献与相对优势

#### 完整回答

同步历史与模型选择器需要分开看。刷新控制器调用宿主列模型接口，成功会比较新增、删除和变更，省去手抄两轮清单。新结果为空且旧清单非空时标记陈旧并沿用旧值，异常也可能保留旧条目，只在本轮报告记录错误。总变化为零可能是未取得新证据。不能据此推断选择器直接读取这份快照。

#### 证据与依据

**依据 1 · 源码核查**：[index.js:232-243](https://github.com/hulibuld/dsh-get-it-for-free/blob/ee30b185252f7f4d9f7037bd3f2ddc1464ac973d/index.js#L232-L243)

创建刷新控制器。

<details>
<summary>查看原文（12行）</summary>

```text
  const modelRefresh = createModelRefreshController({
    ctx,
    logger,
    settings,
    routes,
    getChannelPackModule: () => channelPackModule,
    getDeveco: channels.getDeveco,
    connectionRpcCall,
    emitTopology: () => emitTopology(),
    isDisposed: () => disposed,
  })
  const { modelSync } = modelRefresh
```

</details>

**依据 2 · 源码核查**：[src/app/model-refresh.js:17-19](https://github.com/hulibuld/dsh-get-it-for-free/blob/ee30b185252f7f4d9f7037bd3f2ddc1464ac973d/src/app/model-refresh.js#L17-L19)

同步器。

```text
  const modelSync = createModelSync({
    listProviders: async scope => {
      const pack = getChannelPackModule()
```

**依据 3 · 源码核查**：[src/app/model-refresh.js:38-39](https://github.com/hulibuld/dsh-get-it-for-free/blob/ee30b185252f7f4d9f7037bd3f2ddc1464ac973d/src/app/model-refresh.js#L38-L39)

读取宿主列表。

```text
    listModels: async provider => {
      const listed = await ctx.llm?.listModels?.(provider)
```

**依据 4 · 源码核查**：[src/app/model-refresh.js:101-101](https://github.com/hulibuld/dsh-get-it-for-free/blob/ee30b185252f7f4d9f7037bd3f2ddc1464ac973d/src/app/model-refresh.js#L101-L101)

执行同步。

```text
      const entry = await modelSync.run({ reason, scope })
```

**依据 5 · 源码核查**：[src/model-sync.js:143-159](https://github.com/hulibuld/dsh-get-it-for-free/blob/ee30b185252f7f4d9f7037bd3f2ddc1464ac973d/src/model-sync.js#L143-L159)

空集和异常分支。

<details>
<summary>查看原文（17行）</summary>

```text
        try {
          const reply = await withTimeout(callAsPromise(() => listModels(provider)), PROVIDER_TIMEOUT_MS, provider)
          const models = modelsOf(reply).map(normalizeModel).filter(model => model !== null)
          if (models.length === 0 && Array.isArray(previous[provider]?.models) && previous[provider].models.length > 0) {
            providers[provider] = { ...previous[provider], at: startedAt, stale: true }
            report[provider] = { count: previous[provider].models.length, stale: true, added: [], removed: [], changed: [] }
            continue
          }
          const diff = diffModels(previous[provider]?.models, models)
          providers[provider] = { at: startedAt, models, lastDiff: { at: startedAt, ...diff } }
          report[provider] = { count: models.length, ...diff }
        } catch (error) {
          const message = String(error?.message ?? error).slice(0, 200)
          report[provider] = { count: previous[provider]?.models?.length ?? 0, error: message, added: [], removed: [], changed: [] }
          if (previous[provider] !== undefined) providers[provider] = previous[provider]
          logger?.warn?.(`get-it-for-free: 模型同步跳过 ${provider}（${message}）`)
        }
```

</details>

**依据 6 · 源码核查**：[src/model-sync.js:161-171](https://github.com/hulibuld/dsh-get-it-for-free/blob/ee30b185252f7f4d9f7037bd3f2ddc1464ac973d/src/model-sync.js#L161-L171)

汇总写入。

<details>
<summary>查看原文（11行）</summary>

```text
      const totals = Object.values(report).reduce((sum, row) => ({
        added: sum.added + row.added.length,
        removed: sum.removed + row.removed.length,
        changed: sum.changed + row.changed.length,
      }), { added: 0, removed: 0, changed: 0 })
      const entry = { at: startedAt, reason, providers: report, totals, durationMs: Date.now() - startedAt }
      store.providers = providers
      store.lastRunAt = startedAt
      store.lastRunReason = reason
      store.history = [...store.history, entry].slice(-HISTORY_LIMIT)
      writeStore(store)
```

</details>

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 何时值得交给它管理？

**研究主题**：效果与总成本、采用判断、新假设与验证

#### 完整回答

先观察，尤其不要仅凭免费渠道的描述迁移生产任务。账户维护、周期探测和真实请求的费用需要分别核实。建议把最后一次成功读取时间与尝试时间同时展示，用空集、超时和真实移除三种样例比较用户误判次数；若没有减少，仍以渠道原始清单和授权内的验证结果为准。

#### 证据与依据

**依据 1 · 源码核查**：[src/model-sync.js:146-148](https://github.com/hulibuld/dsh-get-it-for-free/blob/ee30b185252f7f4d9f7037bd3f2ddc1464ac973d/src/model-sync.js#L146-L148)

保旧时仍更新时间。

```text
          if (models.length === 0 && Array.isArray(previous[provider]?.models) && previous[provider].models.length > 0) {
            providers[provider] = { ...previous[provider], at: startedAt, stale: true }
            report[provider] = { count: previous[provider].models.length, stale: true, added: [], removed: [], changed: [] }
```

**依据 2 · 源码核查**：[index.js:411-414](https://github.com/hulibuld/dsh-get-it-for-free/blob/ee30b185252f7f4d9f7037bd3f2ddc1464ac973d/index.js#L411-L414)

周期调用。

```text
  every(() => {
    void (async () => { await watchEgress(); await refreshCatalog({ probe: true }) })()
      .catch(error => logger.warn?.(`get-it-for-free: periodic refresh failed (${error?.message ?? error})`))
  }, () => positiveOr(settings.get().probeIntervalMinutes, 15, 1) * 60_000)
```

#### 缺口

- 没有实际额度、费用与请求结果
  **影响**：不能判断每个可用模型的核验代价
  **进一步探讨**：经授权对照渠道账单、模型清单和同时间的调用结果。

[返回分类](../../views/categories/INFRASTRUCTURE.md) · [返回首页](../../../README.md)
