# Our Free Model

[返回分类](../../views/categories/INFRASTRUCTURE.md) · [返回首页](../../../README.md)

源码版本：[285e9f5](https://github.com/Ebony-Vinyl/dsh-our-free-model/tree/285e9f512c7a88e90758b5647528deac25f45641)

<!-- BEGIN META -->
[![GitHub ★ 90,737](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=90%2C737&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/Ebony-Vinyl/dsh-our-free-model)
<!-- END META -->

> **功能**：为 DeepSeek Harness 提供免费及已配置的模型渠道、候选模型组合和本地转发，并在设置页查看状态与用量。

> **亮点**：[Q01](#research-q01) 说明目录、账号渠道与转发如何共享模型运行时。[Q02](#research-q02) 进一步确认组合的提交边界和转发的工具帧补全。它把有条件的候选推进留在当前会话，避免由调用端重新组织整个请求。

> **主要限制**：[Q02](#research-q02) 的推进只发生在允许推进且尚未提交的失败中。[Q03](#research-q03) 显示回环和局域网密钥控制本地入口，运营方的接收政策和各账号的实际出网仍需单独核实。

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
  - [Q01 · 宿主怎么挂载模型，目录何时能提示可用性？](#detail-section-11)
  - [Q02 · 多模型组合及协议适配何时能减少手工重发？](#detail-section-12)
  - [Q03 · 本机与局域网转发、账号通道各有什么独立信任边界？](#detail-section-13)
  - [Q04 · 何种分发和升级路径允许可控退出？](#detail-section-14)
  - [Q05 · 公开样例的接入何时值得，何时停止？](#detail-section-15)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：反复对照公开模型样例的 DSH 开发者，可以用同一套提示和有限工具集合检查正文、工具参数及停止原因。

已经接好一个模型端点的工作区通常保留端点并按需手工重发。统一选择与组合减少在宿主间切换的步骤，但在接收方须严格固定时，原端点仍提供更清晰的控制。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
|---|---|---|
| 模型目录与路由 | 在 DSH 中选择候选模型 | 需要 llm 服务，列出不证明生成可用 |
| 模型组合 | 在提交前切换合格后备模型 | 提交后保持同一候选，限制见 Q02 |
| 回环与可选局域网转发 | 连接本机或受控网络客户端 | 两种监听分别鉴权，外部接收方另查 |
| Web 设置与事件 | 查看和管理渠道状态 | 需要 Web 服务，账号功能另有注入依赖 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
|---|---|---|---|
| DSH 与 llm 注入 | 宿主入口必需 | 注册模型适配器 | 无法挂载模型能力 |
| Web 服务 | 设置页所需 | API 与事件通知 | 路由等待，模型适配器独立加载 |
| 凭据、命令服务与 llm | 对应账号渠道所需 | 加载渠道包 | 对应渠道作用域等待 |
| 已授权端点、供应商凭据或本机转发密钥 | 按操作而定 | 生成和访问转发入口 | 可能拒绝生成或返回鉴权错误 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
|---|---|---|
| 核对版本 | 操作者核对固定安装包及安装归属 | 来源与组件版本可追溯，保留原端点 |
| 加载 | DSH 载入组合插入的根包 | 选择器出现模型，列表出现只证明发现 |
| 验收 | 操作者使用获准的单通道与公开样例 | 正文、工具参数与停止状态一致，否则切回原端点 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
|---|---|---|---|
| 首次使用 | 宿主与网络资源 | 核验制品、入口、接收方 | 接入时长未知 |
| 持续使用 | 依所用端点、账号及上游条款 | 检查模型状态、额度和结果 | 合格任务单价未知 |
| 失败恢复 | 已发请求仍按端点规则处理 | 检查流结束、更新恢复及重启 | 频率与恢复时间未知 |
| 退出 | 原端点仍按原额度运行 | 停用插件和监听，切回原端点 | 本地配置和上游留存需分别处理 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
|---|---|---|
| 统一模型入口 | 固定宿主适配器及共享目录 | 在线模型可用率 |
| 提交前切换 | 满足失败判据时推进候选 | 同类真实任务办结率与额外调用 |
| 转发工具帧 | 关闭工具块可补上完整参数或尾段 | 不同客户端与上游的端到端兼容性 |

> **思考**：[Q02](#research-q02) 的推进只发生在允许推进且尚未提交的失败中。[Q03](#research-q03) 显示回环和局域网密钥控制本地入口，运营方的接收政策和各账号的实际出网仍需单独核实。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01) 说明目录、账号渠道与转发如何共享模型运行时。[Q02](#research-q02) 进一步确认组合的提交边界和转发的工具帧补全。它把有条件的候选推进留在当前会话，避免由调用端重新组织整个请求。

[Q02](#research-q02) 的缓冲区把候选提交与失败推进分开。转发器只补充已发参数之后的后缀，遇到不兼容前缀时按截断处理，避免客户端执行被拼坏的调用。[Q04](#research-q04) 的签名与暂存检查放在替换前，恢复结果另有显式状态。

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q02](#research-q02) 的推进只发生在允许推进且尚未提交的失败中。[Q03](#research-q03) 显示回环和局域网密钥控制本地入口，运营方的接收政策和各账号的实际出网仍需单独核实。

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q05](#research-q05) 建议保留原端点，待制品和实际接收方都能核实后，用一个已获准的通道比较公开样例。输出、费用或接收方超出预期就停用新增入口。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

源码确认宿主挂载、模型目录和有条件的候选推进。转发工具帧的补全是协议层机制。接收方授权约束为未验证设计，真实任务成功率、成本和运营方政策仍未知。

- 已检查：作者 README、包清单、源码路径 cordis.patch.yml、index.js、src/core.js、src/adapter.js、src/forward.js、docs/verification/2026-11-18-independent-core.md、docs/privacy-and-network.md、package.json、README.md、src/updater.js、client.js 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：只研究根 DSH 插件的固定源码。独立端、发布包、账号包内部端点、上游条款和实际模型执行依据各题保留范围。
- 下一步：保存独立单端点与组合的公开对照样例，检查真实接收方、正文和工具参数，并在隔离工作区验收退出。授权策略假设应先用模拟端点验证。

**分析版本**

- **仓库**：[Ebony-Vinyl/dsh-our-free-model](https://github.com/Ebony-Vinyl/dsh-our-free-model)
- **版本号**：2.9.2（[固定提交 285e9f5](https://github.com/Ebony-Vinyl/dsh-our-free-model/tree/285e9f512c7a88e90758b5647528deac25f45641)）
- **版本日期**：2026-11-29（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q05](#research-q05) 提出一种未验证的设计。组合预先列出候选接收方，每次换候选前重新查任务授权，并把被拦的原因交给操作者。

保存独立单端点与组合的公开对照样例，检查真实接收方、正文和工具参数，并在隔离工作区验收退出。授权策略假设应先用模拟端点验证。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .js | source | 129 | 56281 | 39616 | 14454 | — |
| .md | source | 129 | 10474 | — | — | 212822 |
| .mjs | source | 283 | 136857 | 118594 | 15433 | — |
| .tsx | source | 23 | 3811 | 3482 | 169 | — |
| .ts | source | 5 | 726 | 594 | 96 | — |
| .md | example | 1 | 8 | — | — | 159 |
| .mjs | example | 2 | 1551 | 1126 | 358 | — |

</details>

**活跃度**

[![Issue 未关闭 97](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=97&color=737b86&logo=github)](https://github.com/Ebony-Vinyl/dsh-our-free-model/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 169](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=169&color=737b86&logo=github)](https://github.com/Ebony-Vinyl/dsh-our-free-model/issues?q=is%3Aissue+created%3A2026-10-31T07%3A40%3A10.738Z..2026-11-30T07%3A40%3A10.738Z) [![近30天关闭 144](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=144&color=737b86&logo=github)](https://github.com/Ebony-Vinyl/dsh-our-free-model/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-10-31T07%3A40%3A10.738Z..2026-11-30T07%3A40%3A10.738Z)



统计日期：2026-11-30。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：在具备任务数据授权的 DSH 工作区里，模型目录、择路及转发分别能解决哪一段重复工作，出现哪些异常时应切回原端点？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 宿主怎么挂载模型，目录何时能提示可用性？

**研究主题**：场景与需求、功能与机制、依赖、兼容与流程

#### 完整回答

已有 DSH 工作区的开发者在对照公开提示或工具样例时，可以从一个模型选择器读取原本分散的可用条目。根包补丁插入宿主实例，宿主用 llm 注册两条路由，将共享模型运行时的适配器接入宿主，并把该运行时的 complete 交给转发层。Web 服务在独立作用域注册设置路由，账号渠道另等凭据、命令及 llm。作者给独立端也描述了共用核心的兼容边界，独立端包的启动结论不外推到 DSH。日常目录刷新合并账号目录并通知拓扑变化。只有带探测参数的刷新才进入可用性核查，真实请求失败本身也不触发额外后台探测。模型显示、人工探测、可复现的任务完成是三种不同结果。

#### 证据与依据

**依据 1 · 源码核查**：[cordis.patch.yml:5-8](https://github.com/Ebony-Vinyl/dsh-our-free-model/blob/285e9f512c7a88e90758b5647528deac25f45641/cordis.patch.yml#L5-L8)

组合插入实际宿主包

```text
- insert:
    - id: our-free-model
      name: 'dsh-our-free-model'
      config: {}
```

**依据 2 · 源码核查**：[index.js:513-537](https://github.com/Ebony-Vinyl/dsh-our-free-model/blob/285e9f512c7a88e90758b5647528deac25f45641/index.js#L513-L537)

一个运行时分别接模型适配器和转发完成入口

<details>
<summary>查看原文（25行）</summary>

```text
  const modelRuntime = createModelRuntime({
    ...stores,
    logger,
    subscriptionRuntime,
    accountChannelRuntime,
    extensionRuntime: extensions,
    attributionUserAgent: 'deepseek-harness',
    resolveImage: imageResolver(ctx, logger),
    sealedCredential: sealedCredentialOf,
    onSealedUnavailable: () => logger.warn?.('our-free-model: the sealed lane is not available in this composition (no recognized host profile); its models stay hidden'),
    onTopology: () => emitTopology(),
  })
  const { state, adapter, refreshCatalog, refreshAvailability, watchEgress, fetchListing, publicModelRows, syncAggregateCatalog, clearLaneBreaker, laneGate } = modelRuntime
  const runForwarded = modelRuntime.complete
  ctx.effect(() => () => accountChannelRuntime.dispose(), 'our-free-model: account channel bridge')
  ctx.on?.('llm/adapters-updated', () => {
    void accountChannelRuntime.refresh().catch(error => logger.warn?.(`our-free-model: account catalog unavailable (${error?.message ?? error})`))
  })

  // ── registration ────────────────────────────────────────────────────────────
  const routes = () => Object.keys(state().membership)
  const registration = ctx.llm.registerAdapter([ROUTE_MAIN, ROUTE_REGION], adapter)
  ctx.llm.registerConfigurableProviders?.([
    { provider: ROUTE_MAIN, displayName: ROUTE_LABELS[ROUTE_MAIN], settingsNs: ctx.fiber?.entry?.options?.id ?? name, settingsPath: [] },
  ])
```

</details>

**依据 3 · 源码核查**：[index.js:1176-1189](https://github.com/Ebony-Vinyl/dsh-our-free-model/blob/285e9f512c7a88e90758b5647528deac25f45641/index.js#L1176-L1189)

账号包在额外注入作用域加载

<details>
<summary>查看原文（14行）</summary>

```text
  let channelPack = { state: 'pending', error: '' }
  ctx.inject(['credentials', 'commands', 'llm'], scoped => {
    let stopped = false
    scoped.effect(() => () => { stopped = true }, 'our-free-model: channel pack')
    // Dynamic import: the pack's own imports (the kernel's llm and credential
    // modules) are host-provided, and a composition that lacks them must still
    // load this plugin's free lane. `pack.js` is the bundled form of the
    // vendored tree (see scripts/build-channel-pack.mjs) — one file, so the
    // release manifest stays inside its file cap.
    void import('./vendor/channel-pack/pack.js').then(pack => {
      if (stopped) return
      pack.apply(scoped, {
        disableOpencode: true,
        outlet: { active: egressActive, fetch: egressFetch },
```

</details>

**依据 4 · 源码核查**：[index.js:1538-1544](https://github.com/Ebony-Vinyl/dsh-our-free-model/blob/285e9f512c7a88e90758b5647528deac25f45641/index.js#L1538-L1544)

Web 设置与事件路由单独注册

```text
  ctx.inject(['webServer'], scoped => {
    const server = scoped.webServer
    scoped.effect(() => server.register({ kind: 'prefix', path: '/api/our-free-model', auth: 'required', handler: api }), 'our-free-model: api routes')
    // The events stream is an exact route: exact dispatch outranks the prefix, so
    // the hub's handler owns the socket while every other path still lands on the
    // JSON API.
    scoped.effect(() => server.register({ kind: 'exact', path: '/api/our-free-model/events', auth: 'required', handler: eventsRoute }), 'our-free-model: events stream')
```

**依据 5 · 源码核查**：[src/core.js:481-493](https://github.com/Ebony-Vinyl/dsh-our-free-model/blob/285e9f512c7a88e90758b5647528deac25f45641/src/core.js#L481-L493)

刷新合并清单后按显式标志决定是否探测

<details>
<summary>查看原文（13行）</summary>

```text
    if (disposed) return { catalog, sources };
    if (typeof accountChannelRuntime?.refresh === "function") {
      try {
        await accountChannelRuntime.refresh();
      } catch (error) {
        logger.warn?.(`our-free-model: account catalog refresh failed (${error?.message ?? error})`);
      }
    }
    if (disposed) return { catalog, sources };
    mergeCatalogs();
    if (probe) await refreshAvailability(force);
    emitTopology();
    return { catalog, sources };
```

</details>

**依据 6 · 源码核查**：[src/core.js:418-423](https://github.com/Ebony-Vinyl/dsh-our-free-model/blob/285e9f512c7a88e90758b5647528deac25f45641/src/core.js#L418-L423)

真实出口拒绝记录观察状态，自动补探测已停用

```text
    onRegionBlocked: (modelId) => {
      if (!disposed) recordPassiveResult(modelId, STATE.regionBlocked);
    }
    // Automatic probing is disabled by owner policy: a region refusal from a
    // real turn stays a turn failure and never fires a background probe.
  });
```

#### 缺口

- 目标宿主和许可出口上实际模型、工具可用率未知
  **影响**：列表可见可能与可交付结果脱节
  **进一步探讨**：使用已授权端点对一组公开固定样例检查正文、合法工具参数和停止原因

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 多模型组合及协议适配何时能减少手工重发？

**研究主题**：贡献与相对优势、缺陷与关键质疑

#### 完整回答

组合可以把同一个任务的候选推进留在既有会话。候选先缓存事件，出现可提交正文或工具块后释放缓冲，此后保留同一候选，避免拼成跨模型答案。支持推进的提交前失败才交给下一候选，取消与不可推进的失败返回原结束结果。早期研究记录的匿名断路器阻断现已收窄，固定版返回 allowAdvance 条件，只有组合可推进且任务未取消时才给后续候选机会。网关的另一个实际增量是流式工具块结束时可发完整调用或剩余参数，已经发出的参数与最终值不相容时标记截断。这个变化改善协议交接，不能保证模型给出正确调用。对于原先记录的匿名工具历史清理，作者 11 月的独立核心记录声明重写历史引用及请求整形后保持接口，也记录真实工具请求被额度拒绝。本轮不由历史线上结果推断当前实际请求成功。

#### 证据与依据

**依据 1 · 源码核查**：[src/adapter.js:398-442](https://github.com/Ebony-Vinyl/dsh-our-free-model/blob/285e9f512c7a88e90758b5647528deac25f45641/src/adapter.js#L398-L442)

缓冲、提交、取消和结束分支

<details>
<summary>查看原文（45行）</summary>

```text
      const iterator = this.runSingle(candidateOptions, candidate, snapshot, {
        wire: wireOf(candidate),
        turnModel: entry.id,
        recordTurn: false,
        allowAdvance: true,
      })
      let committed = false
      let completed = false
      let ending
      let result
      const held = []
      try {
        while (true) {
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
        }
      } finally {
        candidateController.abort()
        if (!completed) {
          try { await iterator.return?.() }
          finally {
            this.deps.recordTurn?.({ at: started, model: entry.id, ok: ending?.reason?.kind === 'stop',
              recovered: false, attempts: index + 1, origin: 'harness' })
          }
        }
      }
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
```

</details>

**依据 2 · 源码核查**：[src/adapter.js:543-553](https://github.com/Ebony-Vinyl/dsh-our-free-model/blob/285e9f512c7a88e90758b5647528deac25f45641/src/adapter.js#L543-L553)

匿名断路器拒绝返回条件推进标记

<details>
<summary>查看原文（11行）</summary>

```text
            },
          },
        }
        // A combo may still have a candidate this gate does not cover (a Kilo or
        // EAC row carries its own lane), so the refusal stays advanceable. For a
        // single model `allowAdvance` is absent and nothing moves.
        return {
          ok: false,
          advance: plan.allowAdvance === true && options.signal?.aborted !== true,
          verdict: null,
        }
```

</details>

**依据 3 · 源码核查**：[src/forward.js:879-905](https://github.com/Ebony-Vinyl/dsh-our-free-model/blob/285e9f512c7a88e90758b5647528deac25f45641/src/forward.js#L879-L905)

工具块终止回调发后缀、拒绝不一致前缀

<details>
<summary>查看原文（27行）</summary>

```text
    admitBlockEnd(block, blockIndex) {
      if (classified.get(blockIndex) === false) return { kind: 'drop' }
      const name = typeof block?.name === 'string' ? block.name : ''
      if (name === '') return { kind: 'drop' }
      if (!this.executable(name)) { classified.set(blockIndex, false); return { kind: 'drop' } }
      const namedEarlier = classified.get(blockIndex) === true
      classified.set(blockIndex, true)
      const parked = held.get(blockIndex)
      held.delete(blockIndex)
      // The block owns the complete call. Held fragments were never forwarded,
      // and bytes already sent are only usable when they are a prefix of that
      // complete value. A mismatch cannot be repaired after the fact, so report
      // it as truncation rather than announcing a corrupt call as executable.
      const finalArgs = typeof block.arguments === 'string'
        ? block.arguments
        : parked?.args.join('') ?? ''
      const forwarded = forwardedArgs.get(blockIndex)
      if (forwarded !== undefined && !finalArgs.startsWith(forwarded)) {
        return { kind: 'drop', truncated: true }
      }
      const args = forwarded === undefined ? finalArgs : finalArgs.slice(forwarded.length)
      recordForwardedArgs(blockIndex, args)
      return {
        kind: 'forward', openAiIndex: this.indexOf(blockIndex), first: !namedEarlier,
        id: typeof block.id === 'string' && block.id !== '' ? block.id : parked?.id,
        name, args,
      }
```

</details>

**依据 4 · 源码核查**：[src/forward.js:1097-1113](https://github.com/Ebony-Vinyl/dsh-our-free-model/blob/285e9f512c7a88e90758b5647528deac25f45641/src/forward.js#L1097-L1113)

结束标记与可执行帧的一致性兜底

<details>
<summary>查看原文（17行）</summary>

```text
  // Last-resort consistency: `finish_reason` is derived from the outcome, so a
  // turn that reports `tool_calls` must carry the frames for them. If every
  // delta was dropped as a decoy but the outcome still holds runnable calls,
  // synthesize one frame each rather than announcing a call the client cannot
  // see. This is the guard #829 asked for; the block-end branch above is the
  // normal path.
  if (calls.length > 0 && opened.size === 0) {
    for (const [i, call] of calls.entries()) {
      opened.add(i)
      emitToolFrame({ kind: 'forward', openAiIndex: i, first: true, id: call.id, name: call.name, args: call.arguments })
    }
  }
  sendSse(res, {
    id, object: 'chat.completion.chunk', created, model,
    choices: [{ index: 0, delta: {}, finish_reason: calls.length ? 'tool_calls' : wireOutcome.truncated ? 'length' : 'stop' }],
  })
  res.write('data: [DONE]\n\n')
```

</details>

**依据 5 · 作者声明**：[docs/verification/2026-11-18-independent-core.md:7-14](https://github.com/Ebony-Vinyl/dsh-our-free-model/blob/285e9f512c7a88e90758b5647528deac25f45641/docs/verification/2026-11-18-independent-core.md#L7-L14)

作者记录协议重写与接口保留

```text
| 历史实现或资产 | 当前处理 | 验证边界 |
| --- | --- | --- |
| FCC 本地应答与失败分类 | 重写请求识别、命令解析、错误规则及分类入口，保留公开接口与优先级 | 既有本地应答和路由行为套件；真实供应商错误仍随服务变化 |
| FCC 供应商目录 | 从官方资料、明确许可的模型目录重建；十项不确定记录按用户确认保留为手工维护的兼容记录 | 保留历史 ID 不证明旧模型当前在线；详见兼容说明 |
| opencode2api 请求整形 | 重写会话、工具名、历史引用及请求体处理；保持 wire 导出 | 三协议及真实适配器流式工具名恢复检查；线上工具调用尚受配额限制 |
| 两个逐字复制的请求资产 | 从当前源码树删除，改用 OFM 编写的上下文和工具描述 | 构建内联新资产；Git 历史保留，未进行历史重写 |
| RTK 工具输出压缩与提示处理 | 重写过滤器、调度、协议遍历与提示注入/撤销，保留阈值、统计和协议形状 | 十二类固定大输入输出对照；CLI 展开提示有明确纠正 |
| 扩展侧 RTK 引擎 | 单独在 ofm-extensions PR #5 交付替换与安装迁移 | 本主仓库提交不自动升级用户社区桥 |
```

**依据 6 · 作者声明**：[docs/verification/2026-11-18-independent-core.md:44-48](https://github.com/Ebony-Vinyl/dsh-our-free-model/blob/285e9f512c7a88e90758b5647528deac25f45641/docs/verification/2026-11-18-independent-core.md#L44-L48)

作者说明真实工具任务仍受上游额度限制

```text
## 运行与来源限制

真实普通 Chat 已有单次 HTTP 200/PONG 记录。真实工具调用请求到达上游后返回 429/FreeUsageLimitError，须等额度窗口恢复后再验收；没有通过换身份、换出口或更换模型重试。

2026-11-18 用户选择保留旧 ID 并标注限制，不自动迁移模型或协议。十项手工维护记录保留旧配置预算和请求字段，重新编写说明并明确当前限制；它们不是已获官方确认的实时模型清单。历史来源与逐项核对见 `docs/provider-compatibility.md`、`docs/plans/provider-compatibility.json` 和 `docs/plans/provider-evidence.md`。
```

#### 缺口

- 改写后的样例在当前上游是否保持同一正确工具语义未知
  **影响**：协议层状态修正不足以证明业务端工具达到可执行验收
  **进一步探讨**：在授权环境比较相同工具集合的已提交和未提交断流样例

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 本机与局域网转发、账号通道各有什么独立信任边界？

**研究主题**：依赖、兼容与流程、缺陷与关键质疑、效果与总成本

#### 完整回答

本机转发有独立的回环绑定约束，对推理与目录等业务接口校验本机密钥。另启的局域网中继有自己的启用开关和密钥，关停或密钥失败会独立返回错误。账号通道凭据仍属于各自外部提供商，宿主把出口作为可用能力传入渠道包，但这不能证明每个登录或余额子调用实际走同一出口。已有 Gemini 额度查询记录只能当待确认项，本轮核到的是包的出口接线。即使客户端调用地址是 localhost，转发的提示、上下文及已有工具结果仍可能到选中的外部提供商。作者网络说明也将运营方留存、训练用途与删除期限列为待确认。选用个人账号或 API Key 仍需核对授权、服务条款和实际用量。

#### 证据与依据

**依据 1 · 源码核查**：[src/forward.js:179-199](https://github.com/Ebony-Vinyl/dsh-our-free-model/blob/285e9f512c7a88e90758b5647528deac25f45641/src/forward.js#L179-L199)

回环解析限制

<details>
<summary>查看原文（21行）</summary>

```text
 * @returns {Promise<string>} the address to pass to `server.listen`
 */
export async function resolveLoopbackBind(host) {
  const value = String(host ?? '').trim() || '127.0.0.1'
  const literal = value.replace(/^\[|\]$/g, '')
  if (net.isIP(literal)) {
    if (!isLoopbackIp(literal)) throw new Error(`the forward listener binds a loopback address only (got ${value})`)
    return literal
  }
  let addresses
  try {
    addresses = await dns.promises.lookup(literal, { all: true, verbatim: true })
  } catch (error) {
    throw new Error(`could not resolve the forward bind host "${value}" (${error?.message ?? error})`)
  }
  if (!Array.isArray(addresses) || addresses.length === 0) {
    throw new Error(`the forward bind host "${value}" resolved to no address`)
  }
  const routable = addresses.find(address => !isLoopbackIp(address.address))
  if (routable !== undefined) {
    throw new Error(`the forward listener binds a loopback address only — "${value}" resolves to ${routable.address}`)
```

</details>

**依据 2 · 源码核查**：[src/forward.js:367-379](https://github.com/Ebony-Vinyl/dsh-our-free-model/blob/285e9f512c7a88e90758b5647528deac25f45641/src/forward.js#L367-L379)

健康探针与受密钥控制的业务路由分开

<details>
<summary>查看原文（13行）</summary>

```text
    // count of nothing — the model roster is what the authenticated routes serve.
    if (path === '/' || path === '/health') {
      json(res, 200, health())
      return
    }
    const googleKey = req.headers['x-goog-api-key'] ?? url.searchParams.get('key')
    const googleAuthorized = gemini && typeof settings.key === 'string' && settings.key !== ''
      && keyMatches(googleKey, settings.key)
    if (!authorized(req, settings.key) && !googleAuthorized) {
      if (gemini) { geminiError(res, 401, 'missing or invalid API key'); return }
      openAiError(res, 401, 'invalid_request_error', 'missing or invalid API key')
      return
    }
```

</details>

**依据 3 · 源码核查**：[src/forward.js:550-558](https://github.com/Ebony-Vinyl/dsh-our-free-model/blob/285e9f512c7a88e90758b5647528deac25f45641/src/forward.js#L550-L558)

局域网中继开关和独立密钥

```text
    const settings = config()
    if (!settings.enabled) {
      openAiError(res, 503, 'service_unavailable', 'the LAN relay is switched off in Our Free Model settings')
      return
    }
    if (!authorized(req, settings.lanKey)) {
      openAiError(res, 401, 'invalid_request_error', 'missing or invalid LAN key')
      return
    }
```

**依据 4 · 源码核查**：[index.js:1176-1189](https://github.com/Ebony-Vinyl/dsh-our-free-model/blob/285e9f512c7a88e90758b5647528deac25f45641/index.js#L1176-L1189)

渠道包具备宿主传入的出口能力

<details>
<summary>查看原文（14行）</summary>

```text
  let channelPack = { state: 'pending', error: '' }
  ctx.inject(['credentials', 'commands', 'llm'], scoped => {
    let stopped = false
    scoped.effect(() => () => { stopped = true }, 'our-free-model: channel pack')
    // Dynamic import: the pack's own imports (the kernel's llm and credential
    // modules) are host-provided, and a composition that lacks them must still
    // load this plugin's free lane. `pack.js` is the bundled form of the
    // vendored tree (see scripts/build-channel-pack.mjs) — one file, so the
    // release manifest stays inside its file cap.
    void import('./vendor/channel-pack/pack.js').then(pack => {
      if (stopped) return
      pack.apply(scoped, {
        disableOpencode: true,
        outlet: { active: egressActive, fetch: egressFetch },
```

</details>

**依据 5 · 作者声明**：[docs/privacy-and-network.md:48-48](https://github.com/Ebony-Vinyl/dsh-our-free-model/blob/285e9f512c7a88e90758b5647528deac25f45641/docs/privacy-and-network.md#L48-L48)

作者明确列出运营方政策和安装制品边界

```text
Client source does not establish an operator's access logs, body logs, retention period, training use, subprocessors, jurisdiction or deletion procedure. Those EAC/operator policies still need a statement from the responsible operator. This change does not verify an installed Windows executable's Authenticode signature or independently reproduce the Magpie binary. The engine's pinned source, local patch, build recipe and hashes are documented in [`vendor/magpie/engine.json`](../vendor/magpie/engine.json), [`vendor/magpie/NOTICE.md`](../vendor/magpie/NOTICE.md) and [`scripts/build-magpie-engine.mjs`](../scripts/build-magpie-engine.mjs); hashes identify bytes, while the project's signing key remains the update trust anchor.
```

#### 缺口

- Gemini 余额调用、第三方包内每个端点的实际出口及接收方未核定
  **影响**：账号用户无法仅由宿主接线确认凭据及余额数据路径
  **进一步探讨**：针对已授权单一账户核对目标域、出口日志和官方接收政策

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 何种分发和升级路径允许可控退出？

**研究主题**：工程质量与复用、效果与总成本

#### 完整回答

根包声明 private，导出 index.js 和 client.js，并将组合补丁列入包文件。作者把 scoped npm、Release tarball 与桌面制品列为不同入口，并提示裸名发布物由第三方打包。用户应保留原有安装归属。宿主判定为外部包管理时退出自写入模式，更新器识别硬链接与包管理标记。自更新路径才消费签名清单，清单校验与暂存核对在备份和换入前完成；异常时有回滚不完整状态，若只是新一代进程激活失败而旧运行时代码恢复，签名新文件可留盘等待重启。源码能解释这类分支，实际硬链接、升级用时、热重载提示在多个浏览器页之间是否重复仍未知。把老端点和配置拷贝留到验证通过，退出时用原包管理器停用组件并确认回环与局域网监听已关闭。

#### 证据与依据

**依据 1 · 源码核查**：[package.json:1-20](https://github.com/Ebony-Vinyl/dsh-our-free-model/blob/285e9f512c7a88e90758b5647528deac25f45641/package.json#L1-L20)

固定源码为 2.9.2 私有根包，声明两个入口

<details>
<summary>查看原文（20行）</summary>

```text
{
  "name": "dsh-our-free-model",
  "version": "2.9.2",
  "private": true,
  "type": "module",
  "description": "Our Free Model — 在 dsh 里装上这个插件即可，无需登录、注册或填 API Key，就能使用包括 DeepSeek V4.1 Flash、Kimi K3 在内的前沿模型，桌面端另有 EAC 协付渠道；2.0 起接入 LobsterAI、Qoder、TRAE、Cline、Loomy、Raccoon、MiniMax、ZCode、Gemini 十个账号渠道（原有匿名免费通道保留）（登录、账号池、积分领取、本地 OpenAI 网关与局域网转发、数据看板与运行日志），六页毛玻璃界面统一呈现。",
  "repository": {
    "type": "git",
    "url": "git+https://github.com/Ebony-Vinyl/dsh-our-free-model.git"
  },
  "homepage": "https://github.com/Ebony-Vinyl/dsh-our-free-model",
  "bugs": {
    "url": "https://github.com/Ebony-Vinyl/dsh-our-free-model/issues"
  },
  "main": "./index.js",
  "exports": {
    ".": "./index.js",
    "./client": "./client.js",
    "./package.json": "./package.json",
    "./locale/*.json": "./locale/*.json"
```

</details>

**依据 2 · 作者声明**：[README.md:98-108](https://github.com/Ebony-Vinyl/dsh-our-free-model/blob/285e9f512c7a88e90758b5647528deac25f45641/README.md#L98-L108)

作者给出 scoped 发布名，提示第三方裸名差异

<details>
<summary>查看原文（11行）</summary>

````text
### 从 npm 装

本仓库发布的是带 scope 的 `@ebony-vinyl/dsh-our-free-model`：

```
dsh plugin --profile web add @ebony-vinyl/dsh-our-free-model
```

不写版本号就装 npm 上的最新版。

npm 上那个裸名的 `dsh-our-free-model` 由第三方打包，与本仓库不一致：`index.js` 与 `client.js` 被改动，还多出本仓库从未有过的 `src/channel-visibility.js`。装它拿不到签名清单校验与应用内升级。
````

</details>

**依据 3 · 源码核查**：[index.js:202-205](https://github.com/Ebony-Vinyl/dsh-our-free-model/blob/285e9f512c7a88e90758b5647528deac25f45641/index.js#L202-L205)

宿主读取分发归属

```text
  /** `managed` stands down everything that would rewrite the installed bytes. */
  const distribution = distributionOf(config, settings)
  const managed = distribution === 'managed'
    || installationIsManaged(PKG_DIR)
```

**依据 4 · 源码核查**：[src/updater.js:173-180](https://github.com/Ebony-Vinyl/dsh-our-free-model/blob/285e9f512c7a88e90758b5647528deac25f45641/src/updater.js#L173-L180)

归属信号为硬链接或包管理标记

```text
    try { if (fs.statSync(path.join(pkgDir, rel)).nlink > 1) return true } catch { /* incomplete package: normal startup diagnostics handle it */ }
  }
  return false
}

/** Detect either store-linked bytes or a package-manager-owned installed copy. */
export function installationIsManaged(pkgDir) {
  return packageUsesHardLinks(pkgDir) || isPackageManagerOwned(pkgDir)
```

**依据 5 · 源码核查**：[src/updater.js:1219-1236](https://github.com/Ebony-Vinyl/dsh-our-free-model/blob/285e9f512c7a88e90758b5647528deac25f45641/src/updater.js#L1219-L1236)

先校验签名和暂存，再备份并记写入意图

<details>
<summary>查看原文（18行）</summary>

```text
      onProgress({ phase: 'download' })
      // `check` above only accepts signed manifests, but this guard is cheap and
      // keeps `apply` honest on its own: a manifest that cannot be attributed to
      // the release key must not reach the file swap, whatever path delivered it.
      if (manifest.signature === undefined || !verifyManifestSignature(manifest, this.deps.manifestPublicKey)) {
        throw new Error('the manifest is not signed with the pinned release key')
      }
      const staged = await stageRelease({
        manifest, manifestUrl: this.manifestUrl ?? this.sources()[0], stageDir: this.stageDir,
        fetchImpl: this.deps.fetchImpl, onProgress,
      })
      verifyStaged(this.stageDir, manifest)

      onProgress({ phase: 'install' })
      const backedUp = await backupPackage(this.deps.pkgDir, this.backupDir)
      state = { from: previous, to: manifest.version, at: Date.now(), phase: 'installing' }
      // Persist the intent before the first installed byte changes.
      this.saveUpgradeState(state)
```

</details>

**依据 6 · 源码核查**：[src/updater.js:1267-1292](https://github.com/Ebony-Vinyl/dsh-our-free-model/blob/285e9f512c7a88e90758b5647528deac25f45641/src/updater.js#L1267-L1292)

恢复失败如实报告，存在必须重启的分支

<details>
<summary>查看原文（26行）</summary>

```text
      } catch (error) {
        // The installed copy is now in an unknown state: put the old one back
        // before surfacing the failure, so the next boot still works. A failed
        // restore must not mask the install failure that caused it, and the
        // "previous version restored" claim is only true when it succeeded.
        const safeToKeepInstalled = state.phase === 'activating' && error.runtimeRestored === true
        let restoreError = null
        if (!safeToKeepInstalled) {
          try { restoreBackup(this.backupDir, this.deps.pkgDir) } catch (rollbackError) { restoreError = rollbackError }
        } else {
          restartRequired = true
        }
        state = {
          ...state,
          phase: safeToKeepInstalled ? 'complete' : restoreError !== null || (state.phase === 'activating' && error.runtimeRestored !== true) ? 'recovery-required' : 'rolled-back',
          diskRestored: safeToKeepInstalled || restoreError === null,
          runtimeRestored: state.phase !== 'activating' || error.runtimeRestored === true,
        }
        if (safeToKeepInstalled) {
          // Activation failed, but selfReload restored the old in-memory
          // generation. The new signed files are verified on disk; require a
          // process restart rather than rolling them back invisibly.
        } else if (restoreError !== null) {
          throw new Error(`upgrade failed (${error?.message ?? error}); rollback also failed (${restoreError?.message ?? restoreError})`)
        }
        if (!safeToKeepInstalled) throw new Error(`upgrade failed, previous files restored (${error?.message ?? error})`)
```

</details>

#### 缺口

- 发布制品字节、旧记录的多页重载确认竞争和真实升级回滚都未验证
  **影响**：无法把源码签名路径当成当前环境可恢复证明
  **进一步探讨**：先做离线包与来源核对，在可丢弃工作区测试一次升级及退出

<a id="research-q05"></a>

<a id="detail-section-15"></a>

### Q05 · 公开样例的接入何时值得，何时停止？

**研究主题**：采用判断、场景与需求、新假设与验证

#### 完整回答

已有单一托管端点、需要反复对照模型或多工具客户端的团队可以先观察，不应把本轮目录作为默认运维替代。对照办法是保留已授权单端点、必要时明确重发。等固定安装制品与数据接收方均核实后，只用不含敏感信息的公开样例，从一个已授权通道核对普通正文、工具参数和结束状态；存在重复对照需求时再比较已知接收方的组合。出现目录可见却持续失败、费用无法解释、工具参数不一致或接收方未知就切回原端点。未验证假设是让组合运行前产生可审计的候选接收方计划，并在每次推进前重查租户授权。候选顺序固定、模型集合相同，向模拟上游注入限额和断流，比较现有组合与受策略约束的组合在未授权发送、错误拒绝、已验收任务与额外请求上的差异。策略在未减少未授权发送或过多拒绝正常任务时应撤回。

#### 证据与依据

**依据 1 · 源码核查**：[src/adapter.js:398-442](https://github.com/Ebony-Vinyl/dsh-our-free-model/blob/285e9f512c7a88e90758b5647528deac25f45641/src/adapter.js#L398-L442)

候选推进和提交前窗口构成实验边界

<details>
<summary>查看原文（45行）</summary>

```text
      const iterator = this.runSingle(candidateOptions, candidate, snapshot, {
        wire: wireOf(candidate),
        turnModel: entry.id,
        recordTurn: false,
        allowAdvance: true,
      })
      let committed = false
      let completed = false
      let ending
      let result
      const held = []
      try {
        while (true) {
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
        }
      } finally {
        candidateController.abort()
        if (!completed) {
          try { await iterator.return?.() }
          finally {
            this.deps.recordTurn?.({ at: started, model: entry.id, ok: ending?.reason?.kind === 'stop',
              recovered: false, attempts: index + 1, origin: 'harness' })
          }
        }
      }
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
```

</details>

**依据 2 · 源码核查**：[src/core.js:481-493](https://github.com/Ebony-Vinyl/dsh-our-free-model/blob/285e9f512c7a88e90758b5647528deac25f45641/src/core.js#L481-L493)

目录刷新可与实际任务结果分开计数

<details>
<summary>查看原文（13行）</summary>

```text
    if (disposed) return { catalog, sources };
    if (typeof accountChannelRuntime?.refresh === "function") {
      try {
        await accountChannelRuntime.refresh();
      } catch (error) {
        logger.warn?.(`our-free-model: account catalog refresh failed (${error?.message ?? error})`);
      }
    }
    if (disposed) return { catalog, sources };
    mergeCatalogs();
    if (probe) await refreshAvailability(force);
    emitTopology();
    return { catalog, sources };
```

</details>

**依据 3 · 作者声明**：[docs/privacy-and-network.md:48-48](https://github.com/Ebony-Vinyl/dsh-our-free-model/blob/285e9f512c7a88e90758b5647528deac25f45641/docs/privacy-and-network.md#L48-L48)

固定版本作者说明保留运营方政策缺口

```text
Client source does not establish an operator's access logs, body logs, retention period, training use, subprocessors, jurisdiction or deletion procedure. Those EAC/operator policies still need a statement from the responsible operator. This change does not verify an installed Windows executable's Authenticode signature or independently reproduce the Magpie binary. The engine's pinned source, local patch, build recipe and hashes are documented in [`vendor/magpie/engine.json`](../vendor/magpie/engine.json), [`vendor/magpie/NOTICE.md`](../vendor/magpie/NOTICE.md) and [`scripts/build-magpie-engine.mjs`](../scripts/build-magpie-engine.mjs); hashes identify bytes, while the project's signing key remains the update trust anchor.
```

#### 缺口

- 缺少同样任务和接收方约束下的对照结果
  **影响**：目前只能形成可测假设和观察条件
  **进一步探讨**：先在模拟端点查未授权发送与误拦，再决定是否对授权上游做小范围任务比较

[返回分类](../../views/categories/INFRASTRUCTURE.md) · [返回首页](../../../README.md)
