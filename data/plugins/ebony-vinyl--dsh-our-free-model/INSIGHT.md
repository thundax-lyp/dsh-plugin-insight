# Our Free Model

[返回分类](../../views/categories/INFRASTRUCTURE.md) · [返回首页](../../../README.md)

源码版本：[bab84cb](https://github.com/Ebony-Vinyl/dsh-our-free-model/tree/bab84cb5db4aa8801fd6f31126f547bc177f5272)

<!-- BEGIN META -->
[![GitHub ★ 99,221](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=99%2C221&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/Ebony-Vinyl/dsh-our-free-model)
<!-- END META -->

> **功能**：在 DSH 中通过本地网关选择免费模型、账号渠道或自带 API Key 的模型。

> **亮点**：候选迟迟没有新片段时可尝试下一项。文本或工具调用已经开始后，就由原模型继续，避免把两个来源的回答直接接起来。[Q02](#research-q02)

> **主要限制**：能列出的模型未必能回答，暂停成员和混合视觉能力也可能让整组不可用。即便没有看到输出，先前请求仍可能已发出。[Q01](#research-q01) [Q02](#research-q02) [Q03](#research-q03)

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
  - [Q01 · 模型出现在列表中，就能接管对话吗？](#detail-section-11)
  - [Q02 · 哪些情况下能自动换模型，为什么回答到一半就停了？](#detail-section-12)
  - [Q03 · 能用同一个组合处理文本和图片吗？](#detail-section-13)
  - [Q04 · 本地网关的使用成本和退出责任由谁承担？](#detail-section-14)
  - [Q05 · 展示提交边界能减少盲目重发吗？](#detail-section-15)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：需要在多个获准模型间切换的用户，可把候选组合放进 DSH 模型选择流程。

固定单一模型最容易控制目的地。手工换模型可逐次确认内容去向，但遇到沉默时必须自己判断重试时机。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 目录发现 | 列出可选模型 | 不主动探测可用性 |
| 候选接替 | 处理部分无输出失败 | 提交后停止推进 |
| 本地转发 | 供外部客户端调用 | 需单独启用并核对渠道 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| DSH llm 服务 | 必需 | 注册适配器 | 无法接管模型请求 |
| 可用渠道及其授权 | 按候选需要 | 执行推理 | 可能拒绝或限流 |
| 转发监听 | 外部客户端需要 | 接收兼容请求 | 可仅在宿主内使用 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 准备 | 用户核对候选的数据去向 | 删除不明渠道 |
| 加载 | 宿主应用补丁并注册模型 | 检查选择器 |
| 试用 | 用户发送非敏感文本 | 区分目录结果与实际答复 |
| 验收 | 维护者核对请求与费用 | 超出预期退回单模型 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次使用 | 存储与渠道开通费用未知 | 确认授权和配置 | 准备时间未知 |
| 持续使用 | 多次请求消耗额度 | 核对账单与路由 | 上游价格可变 |
| 失败恢复 | 重试可能增加用量 | 重启复验或恢复原模型 | 排障时长未知 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 组合切换 | 提交前可换候选 | 合格回答比例 |
| 图片路由 | 有条件拒绝混合链 | 实际图片理解能力 |

> **思考**：能列出的模型未必能回答，暂停成员和混合视觉能力也可能让整组不可用。即便没有看到输出，先前请求仍可能已发出。[Q01](#research-q01) [Q02](#research-q02) [Q03](#research-q03)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：候选迟迟没有新片段时可尝试下一项。文本或工具调用已经开始后，就由原模型继续，避免把两个来源的回答直接接起来。[Q02](#research-q02)

把片段判定与候选循环分开，便于核对模型切换发生在哪一步。移植到其他协议时须重新映射工具片段和结束事件。[Q02](#research-q02)

<a id="detail-section-5"></a>

### 1.4 主要限制

能列出的模型未必能回答，暂停成员和混合视觉能力也可能让整组不可用。即便没有看到输出，先前请求仍可能已发出。[Q01](#research-q01) [Q02](#research-q02) [Q03](#research-q03)

<a id="detail-section-6"></a>

### 1.5 使用建议

在单独配置中只启用两个允许接收同类数据的候选，先用无敏感信息的纯文本比较手工切换。无法追溯请求或费用时，停用组合并回到原模型。[Q04](#research-q04)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

源码可确认切换条件和视觉限制，恢复效果及提示收益未测。

- 已检查：作者 README、包清单、源码路径 README.md、package.json、cordis.patch.yml、index.js、src/core.js、src/adapter.js、src/combos.js 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：核查 DSH 根组件的模型发现、组合、转发及升级接线，不推及独立应用的运行结果。
- 下一步：比较单模型与组合在相同中断下的合格答复、等待时间和实际请求数。

**分析版本**

- **仓库**：[Ebony-Vinyl/dsh-our-free-model](https://github.com/Ebony-Vinyl/dsh-our-free-model)
- **版本号**：3.1.2（[固定提交 bab84cb](https://github.com/Ebony-Vinyl/dsh-our-free-model/tree/bab84cb5db4aa8801fd6f31126f547bc177f5272)）
- **版本日期**：2026-12-17（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

在失败提示中标明哪些内容已经交付，比较工具调用中断后用户是否更少重复发起任务。[Q05](#research-q05)

比较单模型与组合在相同中断下的合格答复、等待时间和实际请求数。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .js | source | 237 | 82955 | 61793 | 18297 | — |
| .md | source | 201 | 17223 | — | — | 309581 |
| .mjs | source | 671 | 206711 | 183915 | 18128 | — |
| .mjs | test | 141 | 22498 | 21099 | 558 | — |
| .tsx | source | 63 | 9302 | 8850 | 165 | — |
| .ts | source | 32 | 3167 | 2936 | 90 | — |
| .md | example | 3 | 15 | — | — | 313 |
| .mjs | example | 12 | 1852 | 1416 | 364 | — |
| .cjs | example | 1 | 41 | 36 | 5 | — |

</details>

**活跃度**

[![Issue 未关闭 86](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=86&color=737b86&logo=github)](https://github.com/Ebony-Vinyl/dsh-our-free-model/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 159](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=159&color=737b86&logo=github)](https://github.com/Ebony-Vinyl/dsh-our-free-model/issues?q=is%3Aissue+created%3A2026-11-17T10%3A54%3A07.468Z..2026-12-17T10%3A54%3A07.468Z) [![近30天关闭 233](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=233&color=737b86&logo=github)](https://github.com/Ebony-Vinyl/dsh-our-free-model/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-17T10%3A54%3A07.468Z..2026-12-17T10%3A54%3A07.468Z)



统计日期：2026-12-17。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：组合模型能否替代手工切换？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 模型出现在列表中，就能接管对话吗？

**研究主题**：场景与需求、依赖、兼容与流程、功能与机制

#### 完整回答

轮换多个获准渠道的 DSH 用户，遇到首个模型迟迟不答时，通常要重新选择模型并判断是否重发请求。对这些人，合格结果是同一任务获得可用答复，且内容只流向准许的渠道。若已有稳定单模型，新增网关会引入额外配置。根补丁装载插件后，它依赖 llm 服务，把运行时创建的 FreeModelAdapter 注册到两条路由。账号目录会响应适配器变更刷新，刷新仍可能出错。宿主支持模型发现时，这一路强制刷新目录但关闭探测，仅返回在成员集合的条目。可见性不足以证明额度、服务或模型质量。

#### 证据与依据

**依据 1 · 作者声明**：[README.md:89-89](https://github.com/Ebony-Vinyl/dsh-our-free-model/blob/bab84cb5db4aa8801fd6f31126f547bc177f5272/README.md#L89-L89)

作者描述在 DSH 内选模型

```text
| 已在使用 DSH | [安装插件](#装进-dsh)，直接在 DSH 的模型选择器里切换模型 |
```

**依据 2 · 源码核查**：[package.json:161-168](https://github.com/Ebony-Vinyl/dsh-our-free-model/blob/bab84cb5db4aa8801fd6f31126f547bc177f5272/package.json#L161-L168)

声明插件补丁

```text
  "dsh": {
    "bundle": {
      "patch": "./cordis.patch.yml"
    },
    "client": {
      "platform": "web",
      "immediately": true,
      "inject": []
```

**依据 3 · 源码核查**：[cordis.patch.yml:5-8](https://github.com/Ebony-Vinyl/dsh-our-free-model/blob/bab84cb5db4aa8801fd6f31126f547bc177f5272/cordis.patch.yml#L5-L8)

插入服务

```text
- insert:
    - id: our-free-model
      name: 'dsh-our-free-model'
      config:
```

**依据 4 · 源码核查**：[index.js:155-155](https://github.com/Ebony-Vinyl/dsh-our-free-model/blob/bab84cb5db4aa8801fd6f31126f547bc177f5272/index.js#L155-L155)

宿主推理依赖

```text
export const inject = ['llm']
```

**依据 5 · 源码核查**：[index.js:634-636](https://github.com/Ebony-Vinyl/dsh-our-free-model/blob/bab84cb5db4aa8801fd6f31126f547bc177f5272/index.js#L634-L636)

创建模型运行时

```text
  const modelRuntime = createModelRuntime({
    ...stores,
    logger,
```

**依据 6 · 源码核查**：[src/core.js:459-465](https://github.com/Ebony-Vinyl/dsh-our-free-model/blob/bab84cb5db4aa8801fd6f31126f547bc177f5272/src/core.js#L459-L465)

构造适配器

```text
  const adapter = new FreeModelAdapter({
    sessionForConversation: sessionFor,
    state,
    resolveImage,
    subscriptionRuntime,
    accountChannelRuntime,
    sealedCredential,
```

**依据 7 · 源码核查**：[src/core.js:761-763](https://github.com/Ebony-Vinyl/dsh-our-free-model/blob/bab84cb5db4aa8801fd6f31126f547bc177f5272/src/core.js#L761-L763)

返回实例

```text
    state,
    adapter,
    refreshCatalog,
```

**依据 8 · 源码核查**：[index.js:653-653](https://github.com/Ebony-Vinyl/dsh-our-free-model/blob/bab84cb5db4aa8801fd6f31126f547bc177f5272/index.js#L653-L653)

提取 adapter

```text
  const { state, adapter, refreshCatalog, refreshAvailability, watchEgress, fetchListing, publicModelRows, syncAggregateCatalog, clearLaneBreaker, laneGate } = modelRuntime
```

**依据 9 · 源码核查**：[index.js:1720-1724](https://github.com/Ebony-Vinyl/dsh-our-free-model/blob/bab84cb5db4aa8801fd6f31126f547bc177f5272/index.js#L1720-L1724)

管理与事件入口

```text
    scoped.effect(() => server.register({ kind: 'prefix', path: '/api/our-free-model', auth: 'required', handler: api }), 'our-free-model: api routes')
    // The events stream is an exact route: exact dispatch outranks the prefix, so
    // the hub's handler owns the socket while every other path still lands on the
    // JSON API.
    scoped.effect(() => server.register({ kind: 'exact', path: '/api/our-free-model/events', auth: 'required', handler: eventsRoute }), 'our-free-model: events stream')
```

**依据 10 · 源码核查**：[index.js:669-675](https://github.com/Ebony-Vinyl/dsh-our-free-model/blob/bab84cb5db4aa8801fd6f31126f547bc177f5272/index.js#L669-L675)

刷新账号目录与注册

```text
  ctx.on?.('llm/adapters-updated', () => {
    void accountChannelRuntime.refresh().catch(error => logger.warn?.(`our-free-model: account catalog unavailable (${error?.message ?? error})`))
  })

  // ── registration ────────────────────────────────────────────────────────────
  const routes = () => Object.keys(state().membership)
  const registration = ctx.llm.registerAdapter([ROUTE_MAIN, ROUTE_REGION], adapter)
```

**依据 11 · 源码核查**：[index.js:685-690](https://github.com/Ebony-Vinyl/dsh-our-free-model/blob/bab84cb5db4aa8801fd6f31126f547bc177f5272/index.js#L685-L690)

发现关闭主动探测

```text
  ctx.llm.registerModelDiscovery?.(ctx.fiber?.entry?.options?.id ?? name, async () => {
    await refreshCatalog({ probe: false, force: true })
    const advertised = new Set(Object.values(state().membership).flat())
    return modelRuntime.catalog
      .filter(entry => advertised.has(entry.id))
      .map(entry => ({
```

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 哪些情况下能自动换模型，为什么回答到一半就停了？

**研究主题**：功能与机制、贡献与相对优势、缺陷与关键质疑、工程质量与复用

#### 完整回答

组合入口会先解析候选链。暂停的成员可能令整条链为空，并不能保证跳过坏项继续。尝试期间，未提交的片段先被暂存，等待下一块的计时与流读取竞争。若迟迟没有新块，适配器允许前进，尝试结束迭代器，但未完成的读取不保证立即停止。持续传来推理片段时，每次等待都重新开始，因此这也不限制整轮总耗时。

首个非空文本或工具调用增量会触发提交，单独的推理块结束不会。提交后释放缓存并继续同一来源，随后即使失败也不自动拼入下一个模型的答案。提交前也要结果明确允许推进，否则回传原结尾。与手工重选相比，可减少部分无输出等待后的干预；与无条件重试相比，保留同一答案的来源一致性。工具增量出现不代表工具已执行，不能据此判断副作用或承诺只计费一次。

#### 证据与依据

**依据 1 · 源码核查**：[src/adapter.js:513-519](https://github.com/Ebony-Vinyl/dsh-our-free-model/blob/bab84cb5db4aa8801fd6f31126f547bc177f5272/src/adapter.js#L513-L519)

分派组合与单模型

```text
    const entry = pinned ?? snapshot.catalog.find(candidate => candidate.id === modelId) ?? null
    if (entry !== null && isComboEntry(entry)) {
      yield * this.runCombo(options, entry, snapshot)
      return
    }
    yield * this.runSingle(options, entry, snapshot, {})
  }
```

**依据 2 · 源码核查**：[src/combos.js:275-283](https://github.com/Ebony-Vinyl/dsh-our-free-model/blob/bab84cb5db4aa8801fd6f31126f547bc177f5272/src/combos.js#L275-L283)

暂停成员影响整链

```text
  if (!ids.length) return []
  const paused = options.paused ?? pausedRouteIds([{ id: entry.id, models: ids }], catalog)
  if (paused.has(entry.id) || ids.some(id => paused.has(id))) {
    if (options.peek !== true) {
      smartStarts.delete(entry.id)
      rotation.delete(entry.id)
    }
    return []
  }
```

**依据 3 · 源码核查**：[src/adapter.js:80-90](https://github.com/Ebony-Vinyl/dsh-our-free-model/blob/bab84cb5db4aa8801fd6f31126f547bc177f5272/src/adapter.js#L80-L90)

无新片段时允许推进

<details>
<summary>查看原文（11行）</summary>

```text
async function nextOrSilence(iterator, ms) {
  let timer
  try {
    const silence = new Promise(resolve => { timer = setTimeout(() => resolve(SILENT_CANDIDATE), ms) })
    const row = await Promise.race([iterator.next(), silence])
    if (row !== SILENT_CANDIDATE) return row
    // Best effort: a pending next() cannot be interrupted, but the generator's
    // own finally blocks abort its transport once it settles.
    try { iterator.return?.(undefined) } catch {}
    return { done: true, value: { advance: true, verdict: null } }
  } finally {
```

</details>

**依据 4 · 源码核查**：[src/adapter.js:583-592](https://github.com/Ebony-Vinyl/dsh-our-free-model/blob/bab84cb5db4aa8801fd6f31126f547bc177f5272/src/adapter.js#L583-L592)

提交前暂存

<details>
<summary>查看原文（10行）</summary>

```text
          const row = committed ? await iterator.next() : await nextOrSilence(iterator, CHAIN_SILENCE_MS)
          if (row.done === true) { completed = true; result = row.value; break }
          if (row.value?.type === 'finish') ending = row.value
          if (committed) { yield row.value; continue }
          held.push(row.value)
          if (commitsAnswer(row.value)) {
            committed = true
            for (const chunk of held) yield chunk
            held.length = 0
          }
```

</details>

**依据 5 · 源码核查**：[src/adapter.js:1442-1449](https://github.com/Ebony-Vinyl/dsh-our-free-model/blob/bab84cb5db4aa8801fd6f31126f547bc177f5272/src/adapter.js#L1442-L1449)

文本、推理与工具的不同判据

```text
function commitsAnswer(chunk) {
  if (chunk === null || typeof chunk !== 'object') return false
  if (chunk.type === 'text-delta') return typeof chunk.text === 'string' && chunk.text.trim() !== ''
  if (chunk.type === 'tool-call-delta') return true
  if (chunk.type !== 'block-end') return false
  if (chunk.block?.type === 'reasoning') return false
  if (chunk.block?.type === 'text') return typeof chunk.block.text === 'string' && chunk.block.text.trim() !== ''
  return true
```

**依据 6 · 源码核查**：[src/adapter.js:604-624](https://github.com/Ebony-Vinyl/dsh-our-free-model/blob/bab84cb5db4aa8801fd6f31126f547bc177f5272/src/adapter.js#L604-L624)

提交或不允许推进时结束，耗尽则报错

<details>
<summary>查看原文（21行）</summary>

```text
      if (committed) {
        this.deps.recordTurn?.({ at: started, model: entry.id, ok: result?.ok === true, recovered: result?.recovered === true, attempts: index + 1, origin: 'harness' })
        return
      }
      if (result?.advance !== true) {
        // Not a candidate fault — an abort, or a failure that arrived after the
        // single-model recovery budget was spent. Hand the caller the real
        // ending instead of pretending another model could have saved it.
        rejectedTurn(index + 1)
        for (const chunk of held) yield chunk
        return
      }
      const reason = result.verdict === null || result.verdict === undefined ? 'failed' : describeVerdict(result.verdict)
      tried.push(`${candidate.id} (${reason})`)
      this.deps.warn?.(`our-free-model: chain "${entry.name}" advanced past ${candidate.id} — ${reason}`)
    }
    rejectedTurn(candidates.length)
    yield { type: 'finish', reason: { kind: 'error', failure: {
      message: `the chain "${entry.name}" exhausted every candidate: ${tried.join('; ')}`,
      code: CODE.server,
    } } }
```

</details>

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 能用同一个组合处理文本和图片吗？

**研究主题**：缺陷与关键质疑、工程质量与复用、依赖、兼容与流程

#### 完整回答

不能从文本成功推断图像可用。请求带图时，代码先判断组合是否包含受 C10 规则约束的成员。若有，展开的所有叶子都必须标为本地并具备相应视觉能力；混入不满足条件的候选会要求重新选择，而非简单跳过。通过该检查仍只接收单张图片，并检查消息角色与细节参数。普通组合走不同路径，会滤掉明确不支持图像的成员。缺失能力标记也可能通过普通筛选，最终支持情况需看实际响应。

将组合预览与真正选路分开，允许先检查整组约束，再对运行时链复核。可移植之处是把跨候选约束放在发送之前，移植时仍要建立各自的模型能力映射。

#### 证据与依据

**依据 1 · 源码核查**：[src/adapter.js:113-123](https://github.com/Ebony-Vinyl/dsh-our-free-model/blob/bab84cb5db4aa8801fd6f31126f547bc177f5272/src/adapter.js#L113-L123)

区分 C10 与普通组合

<details>
<summary>查看原文（11行）</summary>

```text
function isC10LocalVision(entry, aggregate) {
  return entry.c10Local === true && c10VisionFor(entry, aggregate) === true
}

// null keeps the legacy capability rules for groups outside C10.
export function c10ComboVisionFor(entry, snapshot) {
  if (!isComboEntry(entry)) return null
  const leaves = comboChain(entry, snapshot.catalog, { peek: true })
  if (!leaves.some(c10Target)) return null
  return leaves.every(row => isC10LocalVision(row, snapshot.settings?.aggregate))
}
```

</details>

**依据 2 · 源码核查**：[src/adapter.js:148-166](https://github.com/Ebony-Vinyl/dsh-our-free-model/blob/bab84cb5db4aa8801fd6f31126f547bc177f5272/src/adapter.js#L148-L166)

目标选择、图片张数及角色检查

<details>
<summary>查看原文（19行）</summary>

```text
export function assertC10Vision(entry, snapshot, messages, { resolveHostImages = false } = {}) {
  const images = (Array.isArray(messages) ? messages : []).flatMap(message =>
    Array.from(requestImages(message), part => ({ role: message.role, part })))
  if (images.length === 0) return false
  const combo = isComboEntry(entry)
  if (combo) {
    const vision = c10ComboVisionFor(entry, snapshot)
    if (vision === null) return false
    if (!vision) throw c10Fault('cloud_vision_selection_required', 'model')
  } else {
    if (!c10Target(entry)) return false
    if (c10VisionFor(entry, snapshot.settings?.aggregate) !== true) throw c10Fault('unsupported_vision', 'model')
  }
  if (images.length !== 1) throw c10Fault('unsupported_vision', 'messages')
  const { role, part } = images[0]
  // Native tool-result images are projected into a follow-up user message for Chat.
  if (role !== 'user' && (role !== 'tool' || part.type !== 'image')) throw c10Fault('unsupported_vision', 'messages')
  const detail = part.type === 'image' ? part.detail : part.image_url?.detail
  if (detail !== undefined && !['auto', 'low', 'high'].includes(detail)) throw c10Fault('invalid_request', 'detail')
```

</details>

**依据 3 · 源码核查**：[src/adapter.js:546-562](https://github.com/Ebony-Vinyl/dsh-our-free-model/blob/bab84cb5db4aa8801fd6f31126f547bc177f5272/src/adapter.js#L546-L562)

执行链再次检查并处理空候选

<details>
<summary>查看原文（17行）</summary>

```text
    const needsVision = hasRequestImage(options.messages)
    const guardedVision = needsVision && assertC10Vision(entry, snapshot, options.messages, {
      resolveHostImages: typeof this.deps.resolveImage === 'function',
    })
    const chain = comboChain(entry, snapshot.catalog, snapshot.routing ?? {})
    if (guardedVision && chain.some(candidate => !isC10LocalVision(candidate, settings.aggregate))) {
      throw c10Fault('cloud_vision_selection_required', 'model')
    }
    const candidates = chain.filter(candidate => !needsVision || candidate.vision !== false)
    if (candidates.length === 0) {
      rejectedTurn(0)
      yield { type: 'finish', reason: { kind: 'error', failure: {
        message: needsVision ? `the chain "${entry.name}" has no image-capable candidate available on this egress`
          : `the chain "${entry.name}" has no model available on this egress`,
        code: needsVision ? CODE.client : CODE.server,
      } } }
      return
```

</details>

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 本地网关的使用成本和退出责任由谁承担？

**研究主题**：效果与总成本、采用判断、依赖、兼容与流程、缺陷与关键质疑

#### 完整回答

只有能确认每个候选的数据接收方与额度规则时才值得用非敏感文本试用。作者说明启用通道会发送请求参数和认证信息，免费额度会变化。组合尝试次数可能多于用户提交次数。首次要核对账号、配置和存储位置，持续要看各渠道账单和错误记录。转发监听由设置控制，不需要外部客户端时保持关闭；启用后默认回环地址只描述本地入口，不限定推理去向。

升级时若宿主不能安全热加载，代码记录已安装版本并通知需要重启，仍要由维护者确认运行中的实际版本。退出时先恢复原提供方并关闭转发，再依宿主流程卸载，单独处理保留设置，不能假定插件释放适配器时删除本地数据。

#### 证据与依据

**依据 1 · 作者声明**：[README.md:189-189](https://github.com/Ebony-Vinyl/dsh-our-free-model/blob/bab84cb5db4aa8801fd6f31126f547bc177f5272/README.md#L189-L189)

作者声明上游限制

```text
免费额度由上游单方面提供，可能限流、收费或下线。Kilo 免费池在其模型卡中声明 prompt 可能被上游记录并用于改进服务，请勿发送敏感内容。完整目的地清单、触发条件与本机凭据发现路径见[网络与隐私边界](docs/privacy-and-network.md)。
```

**依据 2 · 作者声明**：[README.md:248-248](https://github.com/Ebony-Vinyl/dsh-our-free-model/blob/bab84cb5db4aa8801fd6f31126f547bc177f5272/README.md#L248-L248)

本地存储和发送范围

```text
桌面版和独立服务默认使用 `~/.our-free-model`，DSH 插件的用量、设置与转发密钥保存在 `DSH_HOME/our-free-model/`。启用功能所需的请求参数与认证信息会发送至对应服务。
```

**依据 3 · 源码核查**：[index.js:749-752](https://github.com/Ebony-Vinyl/dsh-our-free-model/blob/bab84cb5db4aa8801fd6f31126f547bc177f5272/index.js#L749-L752)

转发开关

```text
  async function syncForwardOnce() {
    const desired = settings.get().forward ?? {}
    const wanted = desired.enabled === true
    // A listener already bound where the settings want it is left alone. Two
```

**依据 4 · 源码核查**：[index.js:779-785](https://github.com/Ebony-Vinyl/dsh-our-free-model/blob/bab84cb5db4aa8801fd6f31126f547bc177f5272/index.js#L779-L785)

配置监听及转发处理

```text
      forward = await startForwardServer({
        config: () => {
          const current = settings.get().forward ?? {}
          return { host: current.host || '127.0.0.1', port: current.port ?? 0, enabled: current.enabled === true, key: forwardKey() }
        },
        complete: (request, onChunk) => runForwarded(request, onChunk),
        modelRows: publicModelRows, media,
```

**依据 5 · 源码核查**：[index.js:1221-1228](https://github.com/Ebony-Vinyl/dsh-our-free-model/blob/bab84cb5db4aa8801fd6f31126f547bc177f5272/index.js#L1221-L1228)

无法热加载的分支

```text
        activate: async (installed, candidateUrl) => {
          if (!canSafelyHotReload(ctx.loader, PKG_URL.href)) {
            return { ok: false, error: 'safe hot reload is unavailable in this host; restart the host to load installed files', restored: true, restartRequired: true }
          }
          pending = { version: installed.version }
          globalThis[pendingKey] = pending
          return selfReload(ctx, { logger, packageUrl: PKG_URL.href, entryUrl: candidateUrl, expectedVersion: installed.version })
        },
```

**依据 6 · 源码核查**：[index.js:1233-1237](https://github.com/Ebony-Vinyl/dsh-our-free-model/blob/bab84cb5db4aa8801fd6f31126f547bc177f5272/index.js#L1233-L1237)

落盘版本与重启通知

```text
      if (result.restartRequired === true) {
        settings.update({ installedVersion: result.version })
        settings.flush()
        push.emit('upgraded', { version: result.version, restartRequired: true })
      }
```

**依据 7 · 源码核查**：[index.js:1806-1806](https://github.com/Ebony-Vinyl/dsh-our-free-model/blob/bab84cb5db4aa8801fd6f31126f547bc177f5272/index.js#L1806-L1806)

释放注册

```text
  ctx.effect(() => () => { registration() }, 'our-free-model: adapter routes')
```

#### 缺口

- 每个合格答复的总费用及人工投入未知
  **影响**：不能按免费标签判断净收益
  **进一步探讨**：固定同类请求，分渠道核对尝试次数、账单、等待和人工切换时间

<a id="research-q05"></a>

<a id="detail-section-15"></a>

### Q05 · 展示提交边界能减少盲目重发吗？

**研究主题**：新假设与验证、采用判断

#### 完整回答

组合会记录尝试次数和恢复情况，但次数本身不能说明是否已经向用户交付工具调用片段。可以试验在失败提示中区分未输出、已有文本和已开始工具调用，并标示实际候选。让用户在工具状态不明时先核对执行记录。若现有提示已经足够，这些信息可能只增加阅读时间。

使用不产生副作用的模拟任务，固定首候选沉默、推理后退出及工具增量后中断三组，对比现有提示和新提示下的错误重发率、正确恢复耗时。若错误不降或恢复明显变慢，不支持加提示。

#### 证据与依据

**依据 1 · 源码核查**：[src/adapter.js:599-606](https://github.com/Ebony-Vinyl/dsh-our-free-model/blob/bab84cb5db4aa8801fd6f31126f547bc177f5272/src/adapter.js#L599-L606)

记录尝试与提交后退出

```text
            this.deps.recordTurn?.({ at: started, model: entry.id, ok: ending?.reason?.kind === 'stop',
              recovered: false, attempts: index + 1, origin: 'harness' })
          }
        }
      }
      if (committed) {
        this.deps.recordTurn?.({ at: started, model: entry.id, ok: result?.ok === true, recovered: result?.recovered === true, attempts: index + 1, origin: 'harness' })
        return
```

**依据 2 · 源码核查**：[src/adapter.js:1444-1448](https://github.com/Ebony-Vinyl/dsh-our-free-model/blob/bab84cb5db4aa8801fd6f31126f547bc177f5272/src/adapter.js#L1444-L1448)

不同片段触发提交的规则

```text
  if (chunk.type === 'text-delta') return typeof chunk.text === 'string' && chunk.text.trim() !== ''
  if (chunk.type === 'tool-call-delta') return true
  if (chunk.type !== 'block-end') return false
  if (chunk.block?.type === 'reasoning') return false
  if (chunk.block?.type === 'text') return typeof chunk.block.text === 'string' && chunk.block.text.trim() !== ''
```

#### 缺口

- 提示对用户操作的影响尚未测量
  **影响**：无法当作现有收益
  **进一步探讨**：按中断发生阶段分组对照并排除历史任务熟悉度影响

[返回分类](../../views/categories/INFRASTRUCTURE.md) · [返回首页](../../../README.md)
