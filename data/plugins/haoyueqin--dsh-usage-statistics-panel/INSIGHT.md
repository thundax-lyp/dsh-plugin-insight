# DSH Usage Statistics

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

源码版本：[932935d](https://github.com/HaoyueQin/dsh-usage-statistics-panel/tree/932935dd75c513860a94599fd2409e66a5d93e8e)

<!-- BEGIN META -->
[![GitHub ★ 28](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=28&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/HaoyueQin/dsh-usage-statistics-panel) [![npm 30d 2,116](https://img.shields.io/static/v1?label=npm+30d&message=2%2C116&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-usage-statistics-panel) [![最新发布 2026-10-20](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-10-20&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-usage-statistics-panel)
<!-- END META -->

> **功能**：在 DSH Web 显示按日或小时的 token、缓存命中率与模型使用分布。

> **亮点**：[Q01](#research-q01) [Q02](#research-q02) 统一实时、回放和面板的维度。

> **主要限制**：[Q03](#research-q03) 计量口径与云账单、日志缺失相互独立。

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
  - [Q01 · 需要定位用量集中时段和模型的 DSH 管理者怎样使用？](#detail-section-11)
  - [Q02 · 历史扫描和实时累加怎样相互避免重复？](#detail-section-12)
  - [Q03 · 总 token、缓存比和请求数为什么不能互相换算？](#detail-section-13)
  - [Q04 · 如何验证面板是否比日志省时且不会误读空白？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：管理员需要查哪段时间和模型消耗较多。

手查会话日志可更直接，插件另提供维度、图和扫描状态。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 用量图 | 定位时间和模型 | 需核完整度 |
| 重扫 | 重建历史 | 旧日志需可读 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| 兼容宿主和会话日志 | 必需 | 采集样本 | 覆盖不足 |
| 存储域 | 必需 | 持久化 | 回原日志 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 准备 | 用户保留已知事件来源 | 预知用量 |
| 核对 | 比较模型、时段和实际日志 | 样本一致 |
| 退出 | 覆盖不明回源 | 不从图推断费用 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次 | 扫描和盘量未知 | 确认版本 | 未执行 |
| 持续 | 存储未测 | 查图和回读 | 节时未知 |
| 恢复 | 重建资源未知 | 核对日志边界 | 覆盖未知 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 聚合 | 具体口径 | 真实账单 |
| 回放 | 避免重复设计 | 运行效果 |

> **思考**：[Q03](#research-q03) 计量口径与云账单、日志缺失相互独立。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01) [Q02](#research-q02) 统一实时、回放和面板的维度。

按实时边界和继承范围过滤回放，缺失处仍需显示解释。

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q03](#research-q03) 计量口径与云账单、日志缺失相互独立。

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q04](#research-q04) 用隔离日志验证已知值，费用回供应商。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

已核查宿主、扫描和查询，未运行或对厂商账。

- 已检查：作者 README、包清单、源码路径 cordis.patch.yml、src/collector.ts、src/index.ts、src/query.ts 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定宿主、历史扫和查询，未审各图细节及共享部署。
- 下一步：未来用已知请求校验 token、分组和统计覆盖。未执行。

**分析版本**

- **仓库**：[HaoyueQin/dsh-usage-statistics-panel](https://github.com/HaoyueQin/dsh-usage-statistics-panel)
- **版本号**：0.3.4（[固定提交 932935d](https://github.com/HaoyueQin/dsh-usage-statistics-panel/tree/932935dd75c513860a94599fd2409e66a5d93e8e)）
- **版本日期**：2026-10-20（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q04](#research-q04) 将背填覆盖和聚合窗口与图形并列，检验能否减少零值误读。

未来用已知请求校验 token、分组和统计覆盖。未执行。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 3 | 358 | — | — | 10295 |
| .mjs | source | 1 | 287 | 230 | 41 | — |
| .ts | source | 18 | 4430 | 2640 | 1554 | — |
| .tsx | source | 6 | 2509 | 1740 | 658 | — |
| .ts | test | 21 | 4288 | 3338 | 616 | — |
| .tsx | test | 10 | 2181 | 1588 | 386 | — |

</details>

**活跃度**

[![Issue 未关闭 4](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=4&color=737b86&logo=github)](https://github.com/HaoyueQin/dsh-usage-statistics-panel/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 4](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=4&color=737b86&logo=github)](https://github.com/HaoyueQin/dsh-usage-statistics-panel/issues?q=is%3Aissue+created%3A2026-11-01T06%3A13%3A18.235Z..2026-12-01T06%3A13%3A18.235Z) [![近30天关闭 1](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=1&color=737b86&logo=github)](https://github.com/HaoyueQin/dsh-usage-statistics-panel/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-01T06%3A13%3A18.235Z..2026-12-01T06%3A13%3A18.235Z)



统计日期：2026-12-01。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：以固定日志证明 DSH 用量面板的聚合口径与覆盖范围。

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 需要定位用量集中时段和模型的 DSH 管理者怎样使用？

**研究主题**：场景与需求、功能与机制、贡献与相对优势、依赖、兼容与流程

#### 完整回答

想核对开发任务在哪里消耗较多的管理者，可比较按小时、按日和按模型的会话用量。宿主补丁插入插件，通过会话与存储域读取历史和实时事件，单个持久 store 跨插件重载共享，采集器和受限路由按作用域装载。相对主动翻每条日志，增量是聚合与样本维度，不是云端计费替代。

#### 证据与依据

**依据 1 · 源码核查**：[cordis.patch.yml:24-27](https://github.com/HaoyueQin/dsh-usage-statistics-panel/blob/932935dd75c513860a94599fd2409e66a5d93e8e/cordis.patch.yml#L24-L27)

真实插件挂载。

```text
- insert:
    - id: usage-stats
      name: 'dsh-usage-statistics-panel'
      disabled: !!js "[...ctx.loader.entries()].some((e) => e.options.name === 'dsh-usage-statistics-panel' && e.options.id !== 'usage-stats' && !e.disabled)"
```

**依据 2 · 源码核查**：[src/index.ts:21-26](https://github.com/HaoyueQin/dsh-usage-statistics-panel/blob/932935dd75c513860a94599fd2409e66a5d93e8e/src/index.ts#L21-L26)

宿主依赖。

```text
export const name = 'dsh-usage-statistics-panel'

/** Services required before mounting: the webserver routes, the session
 *  persistence + live store (backfill + live events), and the storage domain
 *  hub (durable rows). */
export const inject = ['webServer', 'sessionPersistence', 'sessions', 'storageDomain']
```

**依据 3 · 源码核查**：[src/index.ts:57-73](https://github.com/HaoyueQin/dsh-usage-statistics-panel/blob/932935dd75c513860a94599fd2409e66a5d93e8e/src/index.ts#L57-L73)

持久 store 与实例 collector。

<details>
<summary>查看原文（17行）</summary>

```text
function sharedStore(storageDomain: Context['storageDomain']): UsageStore {
  const g = globalThis as unknown as { [STORE_KEY]?: UsageStore }
  const existing = g[STORE_KEY]
  if (existing) return existing
  // The constructor never throws on an unavailable domain — it degrades
  // internally (see UsageStore.initialize) — so caching it here is safe.
  const created = new UsageStore(storageDomain)
  g[STORE_KEY] = created
  return created
}

export function apply(ctx: Context, config: UsageStatsConfig = {}): void {
  const store = sharedStore(ctx.storageDomain)
  const collector = new UsageCollector(ctx, store, {
    source: config.source,
    backfillConcurrency: config.backfillConcurrency,
  })
```

</details>

**依据 4 · 源码核查**：[src/index.ts:155-160](https://github.com/HaoyueQin/dsh-usage-statistics-panel/blob/932935dd75c513860a94599fd2409e66a5d93e8e/src/index.ts#L155-L160)

挂载浏览器数据面。

```text
  // Mount the fenced route. The disposer runs on fiber teardown (HMR-safe).
  ctx.effect(() => {
    const route = buildUsageRoute(ctx, { store, collector, trust, isRebuilding, resetAndRescan })
    const dispose = ctx.webServer.register(route as never)
    return dispose
  }, 'dsh-usage-statistics-panel: routes')
```

#### 缺口

- 未运行兼容的宿主或面板。
  **影响**：不能保证安装、刷新或所有维度已覆盖。
  **进一步探讨**：在隔离路径使用已知会话检查模型与时间分组。

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 历史扫描和实时累加怎样相互避免重复？

**研究主题**：功能与机制、缺陷与关键质疑、工程质量与复用

#### 完整回答

Host 准备重新扫描时按活会话当前序号固定边界，把先前记录的范围交给历史回放，后续让实时路径处理；序号不可读时沿用旧边界或不扫描，避免重复但可能缺数。并发重扫复用同一动作。采集器跳过实时负责和继承前缀，在完整读完会话后写入完成记录，单条异常保留错误而非让整轮结束。总量应结合扫描是否实际覆盖解读。

#### 证据与依据

**依据 1 · 源码核查**：[src/index.ts:114-152](https://github.com/HaoyueQin/dsh-usage-statistics-panel/blob/932935dd75c513860a94599fd2409e66a5d93e8e/src/index.ts#L114-L152)

扫描合并、边界和不确定行为。

<details>
<summary>查看原文（39行）</summary>

```text
  // The /reset rebuild pipeline. Concurrent callers COALESCE into one
  // in-flight run instead of racing it: two overlapping rebuilds would wipe
  // each other's partial results and could answer ok with a half-scanned
  // store (the second run's backfill call would hit the collector's
  // running guard and no-op). Coalescing keeps exactly one wipe+rebuild in
  // flight; everyone who asked gets its outcome.
  let resetInFlight: Promise<void> | null = null
  const isRebuilding = (): boolean => resetInFlight !== null
  const resetAndRescan = (): Promise<void> => {
    if (resetInFlight) return resetInFlight
    resetInFlight = (async () => {
      // Watermark every LIVE session at wipe time. The wipe destroys the
      // live path's already-recorded samples too, so each open session must
      // be re-bounded at its CURRENT log length — not at its old attach
      // boundary — or the follow-up backfill would rebuild only the
      // pre-attach prefix and strand everything the live pass recorded
      // since. [0, watermark) is then rebuilt from the log exactly once;
      // events from the watermark on stay exclusive to the running live
      // path. A session whose seq cannot be read keeps its previous cursor
      // boundary, or the -1 sentinel when none exists (replay nothing —
      // never risk a duplicate). Dead sessions get no entry: nothing
      // live-owned is outstanding for them, so a full replay is exact.
      const previous = await store.liveSequences()
      const boundaries = new Map<string, number>()
      for (const handle of ctx.sessions.list()) {
        const seq = handle.seq
        if (typeof seq === 'number' && Number.isFinite(seq) && seq >= 0) {
          boundaries.set(handle.id, seq)
          continue
        }
        const old = previous.get(handle.id)
        boundaries.set(handle.id, typeof old === 'number' ? old : -1)
      }
      await store.reset(boundaries)
      await rescan()
    })().finally(() => {
      resetInFlight = null
    })
    return resetInFlight
```

</details>

**依据 2 · 源码核查**：[src/collector.ts:734-769](https://github.com/HaoyueQin/dsh-usage-statistics-panel/blob/932935dd75c513860a94599fd2409e66a5d93e8e/src/collector.ts#L734-L769)

回放范围、模型归属与完成标记。

<details>
<summary>查看原文（36行）</summary>

```text
            for (const ev of sessionEvents) {
              if (signal?.aborted) return
              if (skipLiveOwned(ev)) continue
              if (inheritedCut > 0 && typeof ev.seq === 'number' && ev.seq < inheritedCut) continue
              if (ev.type === 'request/context') {
                const data = ev.data as RequestContextData
                if (data.provider && data.model) route = `${data.provider}/${data.model}`
                else if (data.model) route = data.model
              } else if (ev.type === 'assistant/message') {
                // The message's own source names the model that served that
                // call — authoritative even when request/context is missing
                // from old logs. It also refreshes last-known route for any
                // following chunk-borne samples.
                const ref = UsageCollector.refOf((ev.data as AssistantMessageData).message?.source)
                if (ref !== undefined) route = ref
              }
              const sample = fold.fold(ev)
              if (sample) {
                // Same rule as the live path: a sample that named its own
                // route (compaction/summary) is not re-attributed to the
                // session's agent-loop route.
                if (!sample.turn && sample.model === undefined) sample.model = route || undefined
                await writeSample(sample)
              }
            }
            // Mark only after a clean replay, so a failed session retries on
            // the next boot instead of being silently skipped forever.
            completed.push(header.id)
            if (completed.length >= MARK_BATCH) await flushCompleted()
            this.status.scannedSessions++
          } catch (err) {
            // A single unreadable session must not abort the whole backfill.
            this.status.error = `session ${header.id}: ${err instanceof Error ? err.message : String(err)}`
          } finally {
            this.status.done++
          }
```

</details>

#### 缺口

- 无真实重载、日志缺失和源顺序测试。
  **影响**：不能将读数当完整账户总量。
  **进一步探讨**：与固定事件日志比对一条有继承前缀且仍活跃的会话。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 总 token、缓存比和请求数为什么不能互相换算？

**研究主题**：功能与机制、缺陷与关键质疑、工程质量与复用、效果与总成本

#### 完整回答

聚合包含未缓存输入、输出、读缓存和写缓存。缓存的命中及未命中以输入侧为分母；失败或零 token 调用的请求标记也可计数，但不会制造模型用量。因此图形不是开票金额，平均费用要考虑模型价格、计量范围和数据缺失。安装和持续需要背填、存储与人工对账；故障要核日志和重建，均未量化。

#### 证据与依据

**依据 1 · 源码核查**：[src/query.ts:127-159](https://github.com/HaoyueQin/dsh-usage-statistics-panel/blob/932935dd75c513860a94599fd2409e66a5d93e8e/src/query.ts#L127-L159)

分开 token、请求及缓存。

<details>
<summary>查看原文（33行）</summary>

```text
    const bucket = bucketOf(sample, from, to, granularity)
    if (bucket === null) continue
    if (sample.turn) {
      out.turns++
      bucketTurns.set(bucket, (bucketTurns.get(bucket) ?? 0) + 1)
      continue
    }
    // Provider-inclusive headline (dashboard parity): every bucket the
    // provider billed for this call — uncached input, output, cache reads
    // and writes. The hit/miss rate denominators below stay input-side only.
    const total = sample.inputTokens + sample.outputTokens + sample.cacheReadTokens + sample.cacheWriteTokens
    if (sample.request) {
      // One provider call, whether or not it produced tokens — reasonix counts
      // failed calls too. A marker with no buckets is a request and nothing
      // else: it must not create a model row, mark its day active, or open an
      // empty daily bucket. A marker that DOES carry buckets
      // (`compaction/summary` states the call and its usage in one sample) is
      // counted here and again through the token accounting below — the two
      // count different things, so neither doubles the other.
      out.requests++
      bucketRequests.set(bucket, (bucketRequests.get(bucket) ?? 0) + 1)
      if (total <= 0) continue
    }
    out.tokens += total
    out.cacheHit += sample.cacheReadTokens
    // The miss side is everything prompt-side that was NOT a cache read:
    // uncached input plus cache writes. (This matches the official stats
    // line's billedInputTokens split — cacheHit/(cacheHit+cacheMiss) is the
    // same ratio on both surfaces; for DeepSeek cacheWrite is always 0.) */
    out.cacheMiss += sample.inputTokens + sample.cacheWriteTokens
    const model = sample.model && sample.model !== '' ? sample.model : '(unknown)'
    modelTotals.set(model, (modelTotals.get(model) ?? 0) + total)
    providerTotals.set(providerOf(model), (providerTotals.get(providerOf(model)) ?? 0) + total)
```

</details>

**依据 2 · 源码核查**：[src/index.ts:168-183](https://github.com/HaoyueQin/dsh-usage-statistics-panel/blob/932935dd75c513860a94599fd2409e66a5d93e8e/src/index.ts#L168-L183)

小时历史可晚于按日状态出现。

<details>
<summary>查看原文（16行）</summary>

```text
  // The hour table arrived after the day cursors were populated, so an
  // existing install has day rows but no hour history. Once the day
  // backfill settles, replay the logs into the hour table ONCE — only when
  // the day pass was clean (an errored pass retries next boot instead of
  // letting the hour pass claim sessions the day pass may still rewrite) and
  // only for an existing store (a fresh install's `all` pass already
  // double-wrote and marked the hour history complete).
  const ensureHourHistory = async (): Promise<void> => {
    await store.readyPromise()
    if (await store.hoursReady()) return
    if (!(await store.hasAnyDayRows())) return
    if (collector.status.error !== undefined) return
    // The upgrade boundary: a session still open right now must replay its
    // pre-upgrade prefix from the log, and the live path owns everything from
    // this seq on. Same sampling rule as resetAndRescan.
    const previous = await store.hoursLiveSequences()
```

</details>

#### 缺口

- 未对账供应商或有多种兼容日志的生产环境。
  **影响**：不应从图直接推算真实结算。
  **进一步探讨**：用已知样本核输入、输出和请求各字段。

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 如何验证面板是否比日志省时且不会误读空白？

**研究主题**：采用判断、新假设与验证、效果与总成本

#### 完整回答

用两次已知模型、时间和使用量的测试会话，与人工日志合计对照。若背填未完成或用量与来源不一致，继续用原始日志与账单。假设是让每个图的时间窗口、背填进度和未知范围并列，可减少误把缺数当零；同样本对照该提示有无差异，误读未减少则保留人工路径。

#### 证据与依据

**依据 1 · 源码核查**：[src/index.ts:155-179](https://github.com/HaoyueQin/dsh-usage-statistics-panel/blob/932935dd75c513860a94599fd2409e66a5d93e8e/src/index.ts#L155-L179)

聚合路由与小时背填状态。

<details>
<summary>查看原文（25行）</summary>

```text
  // Mount the fenced route. The disposer runs on fiber teardown (HMR-safe).
  ctx.effect(() => {
    const route = buildUsageRoute(ctx, { store, collector, trust, isRebuilding, resetAndRescan })
    const dispose = ctx.webServer.register(route as never)
    return dispose
  }, 'dsh-usage-statistics-panel: routes')

  // Start the live event listener and kick off the one-time backfill. The
  // backfill runs after the routes mount so the UI can poll status. The
  // disposer aborts an in-flight scan: without it, a fiber teardown (plugin
  // reload) would leave the scan running fire-and-forget behind the closed
  // domain.
  //
  // The hour table arrived after the day cursors were populated, so an
  // existing install has day rows but no hour history. Once the day
  // backfill settles, replay the logs into the hour table ONCE — only when
  // the day pass was clean (an errored pass retries next boot instead of
  // letting the hour pass claim sessions the day pass may still rewrite) and
  // only for an existing store (a fresh install's `all` pass already
  // double-wrote and marked the hour history complete).
  const ensureHourHistory = async (): Promise<void> => {
    await store.readyPromise()
    if (await store.hoursReady()) return
    if (!(await store.hasAnyDayRows())) return
    if (collector.status.error !== undefined) return
```

</details>

**依据 2 · 源码核查**：[src/query.ts:137-159](https://github.com/HaoyueQin/dsh-usage-statistics-panel/blob/932935dd75c513860a94599fd2409e66a5d93e8e/src/query.ts#L137-L159)

可对照数据口径。

<details>
<summary>查看原文（23行）</summary>

```text
    const total = sample.inputTokens + sample.outputTokens + sample.cacheReadTokens + sample.cacheWriteTokens
    if (sample.request) {
      // One provider call, whether or not it produced tokens — reasonix counts
      // failed calls too. A marker with no buckets is a request and nothing
      // else: it must not create a model row, mark its day active, or open an
      // empty daily bucket. A marker that DOES carry buckets
      // (`compaction/summary` states the call and its usage in one sample) is
      // counted here and again through the token accounting below — the two
      // count different things, so neither doubles the other.
      out.requests++
      bucketRequests.set(bucket, (bucketRequests.get(bucket) ?? 0) + 1)
      if (total <= 0) continue
    }
    out.tokens += total
    out.cacheHit += sample.cacheReadTokens
    // The miss side is everything prompt-side that was NOT a cache read:
    // uncached input plus cache writes. (This matches the official stats
    // line's billedInputTokens split — cacheHit/(cacheHit+cacheMiss) is the
    // same ratio on both surfaces; for DeepSeek cacheWrite is always 0.) */
    out.cacheMiss += sample.inputTokens + sample.cacheWriteTokens
    const model = sample.model && sample.model !== '' ? sample.model : '(unknown)'
    modelTotals.set(model, (modelTotals.get(model) ?? 0) + total)
    providerTotals.set(providerOf(model), (providerTotals.get(providerOf(model)) ?? 0) + total)
```

</details>

#### 缺口

- 无对照工时、实际启动或权限检查。
  **影响**：仅建议本地隔离浏览。
  **进一步探讨**：记录有真实零值和缺记录两个样本的核对准确率。

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)
