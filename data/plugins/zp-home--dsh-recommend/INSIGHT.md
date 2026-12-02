# DSH 插件推荐和管理

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

源码版本：[eaf4445](https://github.com/zp-home/dsh-recommend/tree/eaf44450dfd9228672140a6c05c3c287cb00e1c1)

<!-- BEGIN META -->
[![GitHub ★ 24](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=24&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/zp-home/dsh-recommend) [![npm 30d 1,247](https://img.shields.io/static/v1?label=npm+30d&message=1%2C247&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-recommend) [![最新发布 2026-08-14](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-08-14&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-recommend)
<!-- END META -->

> **功能**：在宿主搜索本地生态快照，Web 同时提供管理入口。

> **亮点**：在宿主搜索本地生态快照，Web 同时提供管理入口。 [Q01](#research-q01)

> **主要限制**：现网鉴权及更新落地未知。[Q02](#research-q02)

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
  - [Q01 · 检索能为选型提供什么？](#detail-section-11)
  - [Q02 · 同步和更新在宿主的作用域是什么？](#detail-section-12)
  - [Q03 · 怎样对照发现收益与退出？](#detail-section-13)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：需要反复查询和管理 DSH 组件的维护者

人工核插件仓库、目录和安装说明。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 生态快照 | 快速查看候选 | 先独立核对来源 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| DSH 工具与正确 Profile | 必需 | 接入能力 | 回原入口 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 对照 | 查两项已知候选并撤试用 | 核实际结果 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 试用 | 宿主已有资源 | 配置、运行和复核 | 未实测 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 用途 | 源码有对应链路 | 实际收益未测 |

> **思考**：现网鉴权及更新落地未知。[Q02](#research-q02)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：在宿主搜索本地生态快照，Web 同时提供管理入口。 [Q01](#research-q01)

同步按缓存路径共享进程请求，用本地文件更新时间判定陈旧。Web 管理还会发起安装和更新，单包更新限制当前 Profile 直接依赖，背景更新受独立策略。应先核部署对读操作与管理操作的授权边界。

<a id="detail-section-5"></a>

### 1.4 主要限制

现网鉴权及更新落地未知。[Q02](#research-q02)

<a id="detail-section-6"></a>

### 1.5 使用建议

若快照、组件来源或更新状态不可信，就停用管理并回原仓库和人工安装。 [Q03](#research-q03)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定源码核查。宿主与用户收益未执行。

- 已检查：作者 README、包清单、源码路径 package.json、src/host/index.ts、src/host/sync.ts、src/host/web.ts 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定根组件及对应 DSH 入口。
- 下一步：先只验证读取和单次同步，检查已知候选、来源与更新时间。管理功能限可撤的临时 Profile。遇到过期候选或意外改动先关闭更新策略、撤挂载再核项目依赖。

**分析版本**

- **仓库**：[zp-home/dsh-recommend](https://github.com/zp-home/dsh-recommend)
- **版本号**：0.3.0（[固定提交 eaf4445](https://github.com/zp-home/dsh-recommend/tree/eaf44450dfd9228672140a6c05c3c287cb00e1c1)）
- **版本日期**：2026-11-25（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

比较人工选型、装配、撤回总耗时。[Q03](#research-q03)

先只验证读取和单次同步，检查已知候选、来源与更新时间。管理功能限可撤的临时 Profile。遇到过期候选或意外改动先关闭更新策略、撤挂载再核项目依赖。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 25 | 4041 | — | — | 44595 |
| .js | source | 3 | 2252 | 2139 | 222 | — |
| .mjs | source | 20 | 6551 | 5697 | 590 | — |
| .ts | source | 6 | 1698 | 1505 | 104 | — |
| .tsx | source | 1 | 1113 | 1019 | 48 | — |

</details>

**活跃度**

[![Issue 未关闭 5](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=5&color=737b86&logo=github)](https://github.com/zp-home/dsh-recommend/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 1](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=1&color=737b86&logo=github)](https://github.com/zp-home/dsh-recommend/issues?q=is%3Aissue+created%3A2026-11-02T03%3A14%3A18.784Z..2026-12-02T03%3A14%3A18.784Z) [![近30天关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/zp-home/dsh-recommend/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-02T03%3A14%3A18.784Z..2026-12-02T03%3A14%3A18.784Z)



统计日期：2026-12-02。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：核对DSH 插件推荐和管理的固定入口、可验证工作流及采用成本。

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 检索能为选型提供什么？

**研究主题**：场景与需求、贡献与相对优势、功能与机制

#### 完整回答

模型工具从本地 registry 和配套趋势数据查询候选。缓存缺失或损坏会使结果不可用。排名可缩小审查范围，实际可用性仍要看独立组件源码和宿主版本。

#### 证据与依据

**依据 1 · 源码核查**：[src/host/index.ts:35-57](https://github.com/zp-home/dsh-recommend/blob/eaf44450dfd9228672140a6c05c3c287cb00e1c1/src/host/index.ts#L35-L57)

主数据和趋势缓存。

<details>
<summary>查看原文（23行）</summary>

```text
export function apply(ctx: Context, config: Config) {
  const cachePath = config.cachePath
  const trendsPath = config.trendsPath ?? config.cachePath.replace(/registry\.json$/, 'trends.json')

  /** 读缓存；缺失/损坏时返回 null（工具层提示先 sync）。 */
  async function loadRegistry(): Promise<RegistryDoc | null> {
    try {
      const raw = await readFile(cachePath, 'utf8')
      const doc: RegistryDoc = JSON.parse(raw)
      if (!Array.isArray(doc.plugins)) throw new Error('registry 结构异常')
      return doc
    } catch {
      return null
    }
  }

  /** 读趋势缓存；缺失/损坏时返回 null（trend_plugins 提示先 sync）。 */
  async function loadTrends(): Promise<TrendsDoc | null> {
    try {
      const raw = await readFile(trendsPath, 'utf8')
      const doc: TrendsDoc = JSON.parse(raw)
      if (!Array.isArray(doc.trends) || typeof doc.rankings !== 'object') throw new Error('trends 结构异常')
      return doc
```

</details>

**依据 2 · 源码核查**：[src/host/index.ts:388-397](https://github.com/zp-home/dsh-recommend/blob/eaf44450dfd9228672140a6c05c3c287cb00e1c1/src/host/index.ts#L388-L397)

缺趋势时说明。

<details>
<summary>查看原文（10行）</summary>

```text
    async execute(args) {
      const doc = await loadTrends()
      if (!doc) throw new Error('趋势数据缺失，请先调用 sync_registry（若仍失败，说明数据仓库还未积累历史快照）')
      const list = doc.rankings?.[args.board] ?? []
      const limit = Math.min(args.limit ?? 10, 50)
      const items = list.slice(0, limit).map((t) => describeTrend(t, args.board))
      return { board: args.board, historyDays: doc.meta?.historyDays ?? 0, items }
    },
  }))
}
```

</details>

#### 缺口

- 快照覆盖范围未知
  **影响**：新插件与长尾可能未记录
  **进一步探讨**：对照已知本地组件和快照日期

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 同步和更新在宿主的作用域是什么？

**研究主题**：功能与机制、依赖、兼容与流程、工程质量与复用、缺陷与关键质疑

#### 完整回答

同步按缓存路径共享进程请求，用本地文件更新时间判定陈旧。Web 管理还会发起安装和更新，单包更新限制当前 Profile 直接依赖，背景更新受独立策略。应先核部署对读操作与管理操作的授权边界。

#### 证据与依据

**依据 1 · 源码核查**：[src/host/sync.ts:55-85](https://github.com/zp-home/dsh-recommend/blob/eaf44450dfd9228672140a6c05c3c287cb00e1c1/src/host/sync.ts#L55-L85)

缓存 TTL 和进程内同步。

<details>
<summary>查看原文（31行）</summary>

```text
/** Returns true when the cache is absent or older than the configured refresh interval. */
export async function isRegistryStale(config: RegistrySyncConfig, now = Date.now()): Promise<boolean> {
  try {
    const info = await stat(config.cachePath)
    return now - info.mtimeMs >= refreshInterval(config)
  } catch {
    return true
  }
}

/**
 * Fetches and validates the shared snapshot once, then updates every available local data file.
 * Concurrent callers sharing a cache path await the same request.
 */
export function syncRegistry(config: RegistrySyncConfig): Promise<RegistrySyncResult> {
  const existing = activeSyncs.get(config.cachePath)
  if (existing) return existing

  const work = downloadRegistry(config)
  activeSyncs.set(config.cachePath, work)
  void work.then(
    () => { if (activeSyncs.get(config.cachePath) === work) activeSyncs.delete(config.cachePath) },
    () => { if (activeSyncs.get(config.cachePath) === work) activeSyncs.delete(config.cachePath) },
  )
  return work
}

/** Refreshes only when no usable cache exists or the local snapshot has reached its TTL. */
export async function syncRegistryIfStale(config: RegistrySyncConfig): Promise<RegistrySyncResult | { updated: false }> {
  if (!(await isRegistryStale(config))) return { updated: false }
  return syncRegistry(config)
```

</details>

**依据 2 · 源码核查**：[src/host/web.ts:415-423](https://github.com/zp-home/dsh-recommend/blob/eaf44450dfd9228672140a6c05c3c287cb00e1c1/src/host/web.ts#L415-L423)

更新作用于直接依赖。

```text
        const manifest = await readProfileManifest(profileDir)
        if (!Object.prototype.hasOwnProperty.call(manifest.dependencies ?? {}, packageName)) {
          return json(403, { ok: false, error: 'only direct profile dependencies can be updated' })
        }
        if (updateBusy) return json(409, { ok: false, error: 'another plugin operation is running' })
        updateBusy = true
        try {
          const result = await runDsh(profile, ['update', packageName])
          return json(200, { ok: result.exitCode === 0, packageName, profile, restartRequired: result.exitCode === 0, ...result })
```

**依据 3 · 源码核查**：[src/host/web.ts:465-470](https://github.com/zp-home/dsh-recommend/blob/eaf44450dfd9228672140a6c05c3c287cb00e1c1/src/host/web.ts#L465-L470)

背景更新生命周期。

```text
  const autoTimer = setInterval(() => {
    void runAutoUpdate(config.cachePath, profileDir, profile, () => updateBusy, (value) => { updateBusy = value })
  }, UPDATE_TIMER_MS)
  ctx.effect(() => () => clearInterval(autoTimer), 'dsh-recommend: update timer')
  // 重启后若已开启 auto，不必额外等待一个 15 分钟轮询周期。
  void runAutoUpdate(config.cachePath, profileDir, profile, () => updateBusy, (value) => { updateBusy = value })
```

#### 缺口

- 现网鉴权及更新落地未知
  **影响**：只读选型也可能误进入管理路径
  **进一步探讨**：在独立 Profile 分别验证只读请求和允许的更新

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 怎样对照发现收益与退出？

**研究主题**：效果与总成本、采用判断、新假设与验证

#### 完整回答

先只验证读取和单次同步，检查已知候选、来源与更新时间。管理功能限可撤的临时 Profile。遇到过期候选或意外改动先关闭更新策略、撤挂载再核项目依赖。

#### 证据与依据

**依据 1 · 源码核查**：[src/host/sync.ts:88-111](https://github.com/zp-home/dsh-recommend/blob/eaf44450dfd9228672140a6c05c3c287cb00e1c1/src/host/sync.ts#L88-L111)

外部同步和主缓存写入。

<details>
<summary>查看原文（24行）</summary>

```text
async function downloadRegistry(config: RegistrySyncConfig): Promise<RegistrySyncResult> {
  const historyPath = config.historyPath ?? companionPath(config.cachePath, 'history.json')
  const trendsPath = config.trendsPath ?? companionPath(config.cachePath, 'trends.json')
  const verificationPath = config.verificationPath ?? companionPath(config.cachePath, 'verification.json')
  const historyUrl = config.historyUrl ?? companionUrl(config.dataUrl, 'history.json')
  const trendsUrl = config.trendsUrl ?? companionUrl(config.dataUrl, 'trends.json')
  const verificationUrl = config.verificationUrl ?? companionUrl(config.dataUrl, 'verification.json')
  const [registryResult, historyResult, trendsResult, verificationResult] = await Promise.allSettled([
    fetch(config.dataUrl),
    fetch(historyUrl),
    fetch(trendsUrl),
    fetch(verificationUrl),
  ])

  if (registryResult.status === 'rejected') throw registryResult.reason
  const registryResponse = registryResult.value
  if (!registryResponse.ok) throw new Error(`下载 registry 失败: ${registryResponse.status}`)

  const registryText = await registryResponse.text()
  const registry = JSON.parse(registryText) as RegistryDoc
  if (!Array.isArray(registry.plugins)) throw new Error('下载的 registry 结构异常')

  await mkdir(dirname(config.cachePath), { recursive: true })
  await writeFile(config.cachePath, registryText, 'utf8')
```

</details>

**依据 2 · 源码核查**：[src/host/web.ts:444-456](https://github.com/zp-home/dsh-recommend/blob/eaf44450dfd9228672140a6c05c3c287cb00e1c1/src/host/web.ts#L444-L456)

策略读取和写入。

<details>
<summary>查看原文（13行）</summary>

```text
        if (req.method === 'GET') return json(200, { ok: true, policy: await loadUpdatePolicy(config.cachePath) })
        if (!sameOrigin(req)) return json(403, { ok: false, error: 'cross-origin policy change rejected' })
        const body = await readBodyJson(req)
        const mode: UpdateMode = body.mode === 'auto' ? 'auto' : 'notify'
        const intervalHours = Math.min(168, Math.max(1, Number(body.intervalHours) || 24))
        const allowlist = Array.isArray(body.allowlist)
          ? body.allowlist.filter((p): p is string => typeof p === 'string' && PACKAGE_NAME_PATTERN.test(p))
          : []
        const manifest = await readProfileManifest(profileDir)
        const direct = new Set(Object.keys(manifest.dependencies ?? {}))
        const safeAllowlist = allowlist.filter((p) => direct.has(p))
        const policy: UpdatePolicy = { mode, intervalHours, allowlist: safeAllowlist, lastAutoRunAt: null }
        await saveUpdatePolicy(config.cachePath, policy)
```

</details>

#### 缺口

- 维护与回退人时未知
  **影响**：推荐收益可能被误选和排障抵消
  **进一步探讨**：比较人工选型、装配、撤回总耗时

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)
