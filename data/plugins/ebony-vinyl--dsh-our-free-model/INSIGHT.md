# Our Free Model

[返回分类](../../views/categories/INFRASTRUCTURE.md) · [返回首页](../../../README.md)

源码版本：[fb4fd6a](https://github.com/Ebony-Vinyl/dsh-our-free-model/tree/fb4fd6af7e77a99cf4d61654b1e863e4bc346ae0)

<!-- BEGIN META -->
[![GitHub ★ 95,649](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=95%2C649&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/Ebony-Vinyl/dsh-our-free-model)
<!-- END META -->

> **功能**：为 DeepSeek Harness 接入模型与账号渠道，提供目录、候选组合、设置及本机转发。

> **亮点**：把已批准的候选配置与有条件的请求推进带进同一会话，并汇合原生账号、目录发现和限定转发的入口。[Q01](#research-q01) [Q02](#research-q02)

> **主要限制**：模型目录只说明可被列出，外发内容与运营方责任须按通道核实。热重载失败可能留下新落盘版本和旧运行，仍需重启和确认。[Q03](#research-q03) [Q04](#research-q04)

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
  - [Q01 · 模型怎样挂载与更新目录，原生扩展的范围有什么变化？](#detail-section-11)
  - [Q02 · 候选推进与协议转发什么时候仍保持同一次回答？](#detail-section-12)
  - [Q03 · 模型请求经过哪些明确的信任边界？](#detail-section-13)
  - [Q04 · 版更与退出的信任和故障恢复是什么？](#detail-section-14)
  - [Q05 · 谁可以验证非敏模型对照，什么情况及时退出？](#detail-section-15)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：使用 DSH 的维护者想对同一份公开输入比较若干已批准模型，按实际路由、正文与工具回执评估。

在宿主直接配置一个已批准的模型 provider，逐项人工切换目标、检查失败、回读版本。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 模型选择 | 在 Profile 查找当下登记的模型 | 目录不等于能调用 |
| 候选链 | 在特定未提交失败时推进 | 已提交结果不切换 |
| 原生扩展安装 | 按目标包摘要进入安装计划 | 需可信市场、可用运行时与明确授权 |
| 升级 | 核验后更换固定文件 | 需重启或检查实际恢复 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| 适配的 DSH Profile | 宿主内运行需 | 注册模型与发现入口 | 只能回退原有 provider |
| 获批准制品、服务和账号 | 实际推理需 | 连接特定模型输出 | 停止外发与试用 |
| 备份与可重启宿主 | 版更需 | 恢复安装与验证运行 | 保持已验证路径 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 核实 | 操作员对照版本、渠道和网络许可 | 确认实际使用的 Provider 范围 |
| 公开样例 | 比较正文、工具帧和停止原因 | 结果可回查，失败不盲目重发 |
| 退出 | 断开试用并检查实际状态 | 回到已验证宿主配置 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次 | 制品、测试和服务资源 | 审核来源、账号和路径 | 实际费用和工时未知 |
| 持续 | 模型与转发开销 | 复核出口、工具端点与版本 | 不能由免费标签外推 |
| 失败 | 可能重启、待恢复、继续推理 | 读回终态及已装运行版本 | 不同宿主恢复表现未测 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 模型对照 | 目录链接实际适配 | 目录实时可用率 |
| 减少重试 | 有条件的提交前候选推进 | 实际收益及结果一致性 |
| 安全退出 | 备份及重启分支 | 实际故障后恢复时长 |

> **思考**：模型目录只说明可被列出，外发内容与运营方责任须按通道核实。热重载失败可能留下新落盘版本和旧运行，仍需重启和确认。[Q03](#research-q03) [Q04](#research-q04)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：把已批准的候选配置与有条件的请求推进带进同一会话，并汇合原生账号、目录发现和限定转发的入口。[Q01](#research-q01) [Q02](#research-q02)

路由、候选提交与独立更新状态为不同故障提供观察入口；必须分别通过实际出口、任务结果和宿主进程回读验收。

<a id="detail-section-5"></a>

### 1.4 主要限制

模型目录只说明可被列出，外发内容与运营方责任须按通道核实。热重载失败可能留下新落盘版本和旧运行，仍需重启和确认。[Q03](#research-q03) [Q04](#research-q04)

<a id="detail-section-6"></a>

### 1.5 使用建议

在独立 Profile 用公开输入试一个已批准模型。无法解释接收端、工具回执或实际版本时退出。[Q05](#research-q05)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

源码确认真实模型接线、候选提交边界、部分信任边界和升级恢复。已批准通道实际表现、运营方政策及范围化采用结果未验证。

- 已检查：作者 README、包清单、源码路径 README.md、docs/privacy-and-network.md、index.js、src/adapter.js、src/core/stats.js、src/eac-login.js、src/eac.js、src/forward.js、src/native-market.js、src/updater.js 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定源码读取宿主注册、原生市场、提交边界、转发与登录、应用升级。未安装制品或运行模型及目标代码。
- 下一步：以公开输入测获准渠道的回执，并在隔离宿主验证断开、保留备份、必要重启和实际版本。

**分析版本**

- **仓库**：[Ebony-Vinyl/dsh-our-free-model](https://github.com/Ebony-Vinyl/dsh-our-free-model)
- **版本号**：3.0.1（[固定提交 fb4fd6a](https://github.com/Ebony-Vinyl/dsh-our-free-model/tree/fb4fd6af7e77a99cf4d61654b1e863e4bc346ae0)）
- **版本日期**：2026-12-08（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

将目录选中、实际路由、提交边界及工具与应用版本做成一份可回读的验收记载，可能减少盲重试。仅为待验证设计。[Q05](#research-q05)

以公开输入测获准渠道的回执，并在隔离宿主验证断开、保留备份、必要重启和实际版本。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .js | source | 171 | 75271 | 55161 | 17540 | — |
| .md | source | 159 | 13711 | — | — | 262196 |
| .mjs | source | 461 | 168213 | 147767 | 16748 | — |
| .mjs | test | 54 | 11809 | 10955 | 310 | — |
| .tsx | source | 24 | 4622 | 4259 | 183 | — |
| .ts | source | 7 | 853 | 707 | 108 | — |
| .md | example | 2 | 12 | — | — | 210 |
| .mjs | example | 11 | 1840 | 1405 | 364 | — |

</details>

**活跃度**

[![Issue 未关闭 100](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=100&color=737b86&logo=github)](https://github.com/Ebony-Vinyl/dsh-our-free-model/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 156](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=156&color=737b86&logo=github)](https://github.com/Ebony-Vinyl/dsh-our-free-model/issues?q=is%3Aissue+created%3A2026-11-08T02%3A40%3A01.776Z..2026-12-08T02%3A40%3A01.776Z) [![近30天关闭 171](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=171&color=737b86&logo=github)](https://github.com/Ebony-Vinyl/dsh-our-free-model/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-08T02%3A40%3A01.776Z..2026-12-08T02%3A40%3A01.776Z)



统计日期：2026-12-08。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：Our Free Model 能否让同一宿主验证固定模型路径、回执并安全退出？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 模型怎样挂载与更新目录，原生扩展的范围有什么变化？

**研究主题**：场景与需求、功能与机制、贡献与相对优势

#### 完整回答

在已有 DSH 环境比较几条经过批准的模型路径时，维护者希望用可识别的模型标签运行相同公开样例，并检查正文、工具回执及停止原因。源码实际注册两条适配路由和发现入口，发现刷新只刷新目录并据当前归属筛选，不会主动逐项探测可用性。原生候选初始化后以实时 scope 连接账号或提供商能力，变更时回同步综合目录；初始化失败会记录告警，旧模型入口可以与该结果分开讨论。

新版区分原生制品与旧式扩展的安装。市场请求找到原生条目时交给对应安装存储，计划和应用使用目标版及摘要，返回该存储报告的启用状态。它连接了目录、分发与动态目录更新，不能据此保证任一外部现代包实际可取得或请求可用。直接采用宿主配置单个 provider 的管理员不需要承受市场与后台初始化负担。

#### 证据与依据

**依据 1 · 源码核查**：[index.js:579-609](https://github.com/Ebony-Vinyl/dsh-our-free-model/blob/fb4fd6af7e77a99cf4d61654b1e863e4bc346ae0/index.js#L579-L609)

实际原生候选初始化并把 live scope 连接到模型目录。

<details>
<summary>查看原文（31行）</summary>

```text
  const nativeCandidateReady = candidateOptions === undefined ? undefined : candidateOptions.then(options => {
    candidatePurpose = options.purpose
    // Bound before the store opens: its provider surfaces read usage through
    // this port from their first request.
    options.bindUsageReadModel?.(createUsageReadModel({ stats: stores.stats, catalog: () => modelRuntime.catalog }))
    return openCandidateHost({ directory: options.dataDir, options, extensions, ready: extensionsReady, hostVersion: packageVersion })
  })
  nativeCandidateReady?.then(async candidate => {
    if (candidatePurpose !== 'product' || disposed) return
    // Scopes come from the live runtime, not a boot-time snapshot: installing or
    // disabling a package through the store changes the provider set while the
    // process is up, and the catalog has to follow.
    nativeModels = createNativeProductModels({ candidate, scopesOf: () => candidate.providerScopes(), stats: stores.stats, logger, onChanged: () => { if (!disposed) modelRuntime.syncAggregateCatalog() } })
    await nativeModels.refresh()
  }).catch(error => logger.warn?.(`our-free-model: isolated native candidate unavailable (${error.code ?? 'CANDIDATE_FAILED'})`))
  extensionHookRuntime = extensions
  const accountChannelRuntime = createAccountChannelBridge(ctx.llm, () => {
    if (!disposed) modelRuntime.syncAggregateCatalog()
  }, () => ctx.accountPool?.listAllAccounts?.() ?? [])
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
```

</details>

**依据 2 · 源码核查**：[index.js:617-634](https://github.com/Ebony-Vinyl/dsh-our-free-model/blob/fb4fd6af7e77a99cf4d61654b1e863e4bc346ae0/index.js#L617-L634)

注册适配与发现，刷新不做能力探测。

<details>
<summary>查看原文（18行）</summary>

```text
  // ── registration ────────────────────────────────────────────────────────────
  const routes = () => Object.keys(state().membership)
  const registration = ctx.llm.registerAdapter([ROUTE_MAIN, ROUTE_REGION], adapter)
  ctx.llm.registerConfigurableProviders?.([
    { provider: ROUTE_MAIN, displayName: ROUTE_LABELS[ROUTE_MAIN], settingsNs: ctx.fiber?.entry?.options?.id ?? name, settingsPath: [] },
  ])

  // Advertise a probe endpoint for the in-app "detect models" button. It offers
  // what the picker itself advertises — a model the gateway refuses to route at
  // all must not be addable to a profile just because it still appears in the
  // upstream listing. Automatic availability probing is disabled by owner
  // policy, so discovery refreshes the listing only.
  ctx.llm.registerModelDiscovery?.(ctx.fiber?.entry?.options?.id ?? name, async () => {
    await refreshCatalog({ probe: false, force: true })
    const advertised = new Set(Object.values(state().membership).flat())
    return modelRuntime.catalog
      .filter(entry => advertised.has(entry.id))
      .map(entry => ({
```

</details>

**依据 3 · 源码核查**：[index.js:2586-2607](https://github.com/Ebony-Vinyl/dsh-our-free-model/blob/fb4fd6af7e77a99cf4d61654b1e863e4bc346ae0/index.js#L2586-L2607)

实际原生与旧式安装分流。

<details>
<summary>查看原文（22行）</summary>

```text
        if (method === 'POST' && routePath === '/extensions/install') {
          const body = await readJson(req)
          try {
            const id = String(body?.id ?? '')
            // A native row cannot go through `extensions.install`: that path is
            // the legacy VM installer, whose static scan admits only `ofm:sdk`
            // imports and rejects a native package's relative ones. Route it to
            // the installation store instead, which plans against the digest the
            // signed index published and verifies the bytes before mounting.
            const nativeRow = nativeMarketRow(extensions, id)
            if (nativeRow !== undefined) {
              const record = await installNativeMarketRow(deps.nativeCandidate, nativeRow, { version: typeof body?.version === 'string' ? body.version : undefined })
              // The marker is `nativeInstall`, not `native`: the page spreads
              // this response over its state, and `native` is the store roster
              // block — reusing that key would replace the roster with `true`.
              return send(200, { ok: true, record, nativeInstall: true, installed: extensions.listInstalled().filter(record => record.builtin !== true) })
            }
            const record = await extensions.install(id, { version: typeof body?.version === 'string' ? body.version : undefined })
            return send(200, { ok: true, record, nativeInstall: false, installed: extensions.listInstalled().filter(record => record.builtin !== true) })
          } catch (error) {
            return send(400, { error: String(error?.message ?? error) })
          }
```

</details>

**依据 4 · 源码核查**：[src/native-market.js:88-108](https://github.com/Ebony-Vinyl/dsh-our-free-model/blob/fb4fd6af7e77a99cf4d61654b1e863e4bc346ae0/src/native-market.js#L88-L108)

分发计划以版本和摘要交给安装存储，并记录结果。

<details>
<summary>查看原文（21行）</summary>

```text
export async function installNativeMarketRow(candidatePromise, row, { version, timeoutMs = 120_000 } = {}) {
  if (!candidatePromise) throw Object.assign(new Error('NATIVE_CANDIDATE_NOT_ENABLED'), { code: 'NATIVE_CANDIDATE_NOT_ENABLED' })
  const candidate = await candidatePromise
  const wanted = typeof version === 'string' && version !== '' ? version : row.version
  // A historical version's digest lives on `versions[]`; the row's own digest
  // describes only its newest release.
  const chosen = (row.versions ?? []).find(item => item.version === wanted)
  const artifactDigest = chosen?.sha256 ?? row.artifactDigest
  if (typeof artifactDigest !== 'string' || !/^[0-9a-f]{64}$/.test(artifactDigest)) {
    throw Object.assign(new Error('INSTALL_NATIVE_ARTIFACT_REQUIRED'), { code: 'INSTALL_NATIVE_ARTIFACT_REQUIRED' })
  }
  const request = { id: row.id, version: wanted, artifactDigest }
  const plan = await candidate.dispatch({ method: 'packages.plan', params: { requests: [request] } }, { signal: AbortSignal.timeout(timeoutMs) })
  const status = await candidate.dispatch({ method: 'packages.apply', params: { planId: plan.id } }, { signal: AbortSignal.timeout(timeoutMs) })
  const installed = (status?.packages ?? []).find(item => item.id === row.id)
  return {
    id: row.id,
    version: installed?.version ?? wanted,
    enabled: installed?.enabled === true,
    artifactDigest: installed?.artifactDigest ?? artifactDigest,
    state: installed?.enabled === true ? 'running' : 'stopped',
```

</details>

#### 缺口

- 缺少同版实际制品获取和目录后续请求
  **影响**：目录与市场不能证明已具备用量和执行能力
  **进一步探讨**：先选已核实的制品和渠道，用公开输入回读实际模型与终态

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 候选推进与协议转发什么时候仍保持同一次回答？

**研究主题**：功能与机制、缺陷与关键质疑、工程质量与复用

#### 完整回答

模型组合对候选流先暂存输出，满足提交条件才发送累计片段；输出已经提交后从当前流继续读，结束时不改换其他模型生成下半截。未提交时仍只有明确允许推进的结果才切到下一项，取消和耗尽单模型恢复预算等情况保留原结束原因。这样可减少一类完全失败前的人工重发，不会让所有异常自动恢复。

转发又有协议层分帧，框架在文本和工具片段转译时可能在收尾补全一个已知调用；客户端既要看到完整参数也要核对停止原因。转发进程返回成功不等于工具已被执行，更不等于上游模型实际省去费用。当前固定版的失败统计把物理请求数和逻辑轮次分开，不能直接拿某一个失败总量表示用户任务未完成次数。

#### 证据与依据

**依据 1 · 源码核查**：[src/adapter.js:426-468](https://github.com/Ebony-Vinyl/dsh-our-free-model/blob/fb4fd6af7e77a99cf4d61654b1e863e4bc346ae0/src/adapter.js#L426-L468)

输出提交、取消、推进与保留失败的真实逻辑。

<details>
<summary>查看原文（43行）</summary>

```text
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
      }
      const reason = result.verdict === null || result.verdict === undefined ? 'failed' : describeVerdict(result.verdict)
      tried.push(`${candidate.id} (${reason})`)
      this.deps.warn?.(`our-free-model: chain "${entry.name}" advanced past ${candidate.id} — ${reason}`)
```

</details>

**依据 2 · 源码核查**：[src/forward.js:1023-1052](https://github.com/Ebony-Vinyl/dsh-our-free-model/blob/fb4fd6af7e77a99cf4d61654b1e863e4bc346ae0/src/forward.js#L1023-L1052)

流式转发的文本、工具帧及用量片段处理。

<details>
<summary>查看原文（30行）</summary>

```text
        sendSse(res, { id, object: 'chat.completion.chunk', created, model, choices: [{ index: 0, delta: { content: chunk.text }, finish_reason: null }] })
        return
      }
      if (chunk.type === 'reasoning-delta') {
        sendSse(res, { id, object: 'chat.completion.chunk', created, model, choices: [{ index: 0, delta: { reasoning: chunk.text }, finish_reason: null }] })
        return
      }
      if (chunk.type === 'tool-call-delta') {
        emitAction(tools.admit(chunk))
        return
      }
      // Some adapters close a tool block without ever streaming a delta for it
      // (issue #829). `foldForwardOutcome` has always read these blocks, so the
      // non-streaming path and `finish_reason` both knew about the call while
      // the stream carried no frame for it — the client saw `tool_calls` with
      // nothing to run. Emit the block through the same gate as a delta.
      if (chunk.type === 'block-end' && chunk.block?.type === 'tool-call') {
        const action = tools.admitBlockEnd(chunk.block, chunk.index)
        if (action.truncated === true) {
          toolArgsTruncated = true
          return
        }
        // `admitBlockEnd` suppresses arguments already forwarded, while still
        // allowing a block-end to supply arguments after a name-only delta.
        emitAction(action)
        return
      }
      if (chunk.type === 'usage') {
        sendSse(res, { id, object: 'chat.completion.chunk', created, model, choices: [], usage: toOpenAiUsage(chunk.usage) })
      }
```

</details>

**依据 3 · 源码核查**：[src/core/stats.js:58-78](https://github.com/Ebony-Vinyl/dsh-our-free-model/blob/fb4fd6af7e77a99cf4d61654b1e863e4bc346ae0/src/core/stats.js#L58-L78)

物理请求和逻辑轮次统计使用不同字段。

<details>
<summary>查看原文（21行）</summary>

```text
      failedTurns: logicalModels[model]?.failed ?? (logicalReady ? 0 : row.failed),
      recoveredTurns: logicalModels[model]?.recovered ?? 0,
      name: catalog.find(entry => entry.id === model)?.name ?? model,
      // A rate over too few measurable calls is a rounding error with a unit on it.
      tps: row.decodeMs >= MIN_DECODE_MS ? Math.round(row.decodeTokens / (row.decodeMs / 1000)) : null,
      avgTtftMs: row.ttftSamples > 0 ? Math.round(row.ttftMs / row.ttftSamples) : null,
    }
  })
  const physicalFailed = named.reduce((sum, row) => sum + row.failed, 0)
  const turns = logicalReady ? logical.turns : named.reduce((sum, row) => sum + row.turns, 0)
  const failedTurns = Number.isSafeInteger(logical.failed) ? logical.failed : named.reduce((sum, row) => sum + row.failedTurns, 0)
  const recoveredTurns = Number.isSafeInteger(logical.recovered) ? logical.recovered : named.reduce((sum, row) => sum + row.recoveredTurns, 0)
  const hasLifetimeFailures = Number.isSafeInteger(stats.failedRequests)
  const savings = { ...emptySavings(), ...(stats.savings ?? {}) }
  return {
    requests: stats.requests ?? 0,
    requestFailures: hasLifetimeFailures ? stats.failedRequests : physicalFailed,
    requestFailuresEstimated: stats.failedRequestsEstimated === true || !hasLifetimeFailures,
    logicalEstimated: logical.estimated === true,
    turns,
    failedTurns,
```

</details>

#### 缺口

- 未测同一请求的供应商短流、拒绝和已提交流中断
  **影响**：不知道何种比例能省去重试或出现协议不兼容
  **进一步探讨**：用合成请求与受控模型后端分别验证各终态及工具参数

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 模型请求经过哪些明确的信任边界？

**研究主题**：依赖、兼容与流程、缺陷与关键质疑

#### 完整回答

本机转发监听有环回约束，启用局域网转接则持有单独许可状态。该访问边界只覆盖进程接入，并不等于模型推理离线。使用需要外部账号或服务时，实际通道向相应服务发送完成请求所需材料。例如 EAC 流会把已成形的本次请求体序列化并发送给网关。授权面展示数据范围，运营方能收到完整当前轮内容；源码没有确定运营者日志、留存、训练或删除周期。

EAC 当前登录为每次绑定保留本地 verifier 并使用确认环节。它针对的是令牌交付链，不能改变模型请求正文外发。采用上应在试用前确认具体出口及运营方，只提交已允许发送的公开样例，禁止把 LLM 看似在本机挂载理解为数据留本机。

#### 证据与依据

**依据 1 · 源码核查**：[src/forward.js:175-200](https://github.com/Ebony-Vinyl/dsh-our-free-model/blob/fb4fd6af7e77a99cf4d61654b1e863e4bc346ae0/src/forward.js#L175-L200)

限制本机转发绑定地址。

<details>
<summary>查看原文（26行）</summary>

```text
 * or enterprise DNS that points it at a routable interface would hand the
 *免密 lane's quota to the whole subnet while the check kept passing (issue #19).
 * The listener binds a resolved IP, never the original spelling.
 *
 * @returns {Promise<string>} the address to pass to `server.listen`
 */
export async function resolveLoopbackBind(host, { lookup = dns.promises.lookup } = {}) {
  const value = String(host ?? '').trim() || '127.0.0.1'
  const literal = value.replace(/^\[|\]$/g, '')
  if (net.isIP(literal)) {
    if (!isLoopbackIp(literal)) throw new Error(`the forward listener binds a loopback address only (got ${value})`)
    return literal
  }
  let addresses
  try {
    addresses = await lookup(literal, { all: true, verbatim: true })
  } catch (error) {
    throw new Error(`could not resolve the forward bind host "${value}" (${error?.message ?? error})`)
  }
  if (!Array.isArray(addresses) || addresses.length === 0) {
    throw new Error(`the forward bind host "${value}" resolved to no address`)
  }
  const routable = addresses.find(address => !isLoopbackIp(address.address))
  if (routable !== undefined) {
    throw new Error(`the forward listener binds a loopback address only — "${value}" resolves to ${routable.address}`)
  }
```

</details>

**依据 2 · 源码核查**：[src/forward.js:547-560](https://github.com/Ebony-Vinyl/dsh-our-free-model/blob/fb4fd6af7e77a99cf4d61654b1e863e4bc346ae0/src/forward.js#L547-L560)

可选局域网转接检查独立许可。

<details>
<summary>查看原文（14行）</summary>

```text
      res.end()
      return
    }
    const settings = config()
    if (!settings.enabled) {
      openAiError(res, 503, 'service_unavailable', 'the LAN relay is switched off in Our Free Model settings')
      return
    }
    if (!authorized(req, settings.lanKey)) {
      openAiError(res, 401, 'invalid_request_error', 'missing or invalid LAN key')
      return
    }
    // The one way this can happen is a relay port equal to the local forward
    // port: the relay would then be dialing itself. Refuse the second pass
```

</details>

**依据 3 · 源码核查**：[src/eac.js:397-408](https://github.com/Ebony-Vinyl/dsh-our-free-model/blob/fb4fd6af7e77a99cf4d61654b1e863e4bc346ae0/src/eac.js#L397-L408)

模型通道实际提交已序列化的请求体。

<details>
<summary>查看原文（12行）</summary>

```text
export async function postSealedStreamed({ credential, body, signal, onData, timeoutMs = TURN_TIMEOUT_MS }) {
  const bodyText = JSON.stringify(body)
  const turnUrl = `${credential.base}/chat/completions`
  let response
  try {
    response = await laneFetch(turnUrl, {
      method: 'POST',
      headers: headersFor(credential, 'POST', turnUrl, bodyText),
      body: bodyText,
      redirect: 'error',
      signal,
    })
```

</details>

**依据 4 · 源码核查**：[src/eac-login.js:115-124](https://github.com/Ebony-Vinyl/dsh-our-free-model/blob/fb4fd6af7e77a99cf4d61654b1e863e4bc346ae0/src/eac-login.js#L115-L124)

当前登录确认环节与绑定记录收尾。

<details>
<summary>查看原文（10行）</summary>

```text
    const result = { status: 'ok', login: saved.login }
    receipts.set(link, { hash: digest(saved.token), result, exp: now() + RECEIPT_TTL })
    // The local save is the commit point. Exhausting ACK retries leaves the
    // gateway's delivery available only until its original expiry.
    if (data.ackRequired === true) {
      await acknowledge(root, query, saved.token, proof, controller.signal)
    }
    // Redeemed: the receipt answers any retry from here, so the secret goes.
    verifiers.delete(link)
    return startedGeneration === generation ? result : { error: 'cancelled' }
```

</details>

**依据 5 · 作者声明**：[docs/privacy-and-network.md:59-63](https://github.com/Ebony-Vinyl/dsh-our-free-model/blob/fb4fd6af7e77a99cf4d61654b1e863e4bc346ae0/docs/privacy-and-network.md#L59-L63)

作者列明运营方政策及发布签名仍需外部证据。

```text
## What remains unverified

Client source does not establish an operator's access logs, body logs, retention period, training use, subprocessors, jurisdiction or deletion procedure. Those EAC/operator policies still need a statement from the responsible operator; no retention, no-training or deletion promise can be inferred from the client. Formal artifact signing remains unclosed: this change does not verify an installed Windows executable's Authenticode signature or independently reproduce the Magpie binary. The engine's pinned source, local patch, build recipe and hashes are documented in [`vendor/magpie/engine.json`](../vendor/magpie/engine.json), [`vendor/magpie/NOTICE.md`](../vendor/magpie/NOTICE.md) and [`scripts/build-magpie-engine.mjs`](../scripts/build-magpie-engine.mjs); hashes identify bytes, while the project's signing key remains the update trust anchor.

Issue #947 contains claims about a particular older install. The current source establishes the dispatch and discovery boundaries above; it does not prove or disprove every observation on that machine. **#947 needs operator input before closure**: an explicit EAC retention/training/deletion policy, artifact-specific formal signature/build evidence, and any additional runtime evidence remain outstanding. The local notice acknowledgement does not close those gaps.
```

#### 缺口

- 无运营方独立的数据留存或训练与删除凭证
  **影响**：无法确定能否承载含业务原件任务
  **进一步探讨**：拨清渠道负责方及获得适用政策，使用公开测试任务确认实际网络出口

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 版更与退出的信任和故障恢复是什么？

**研究主题**：工程质量与复用、效果与总成本、缺陷与关键质疑

#### 完整回答

应用内版更要求清单通过固定公钥签名检查，再下载暂存、验证字节、备份已装包、要求引擎释放被占用的文件。写入前记录意图，安装和激活分别处理。若可用热重载，仍须回读新运行实体；若旧运行接线恢复而新文件落盘完整，要求重启后才能加载新版本。落盘恢复失败或运行恢复不明确会报告需要恢复，不应继续叠加升级。宿主管理的副本会被拒绝此路径，按其管理器处理。

这个信任根可确认清单发布方，却不能反推 Windows 可执行签名均已独立核实，也无法保证收到的第三方裸名 npm 正是本仓库的包。更新路径需要预留备份、停机与恢复时间。

#### 证据与依据

**依据 1 · 源码核查**：[src/updater.js:1231-1256](https://github.com/Ebony-Vinyl/dsh-our-free-model/blob/fb4fd6af7e77a99cf4d61654b1e863e4bc346ae0/src/updater.js#L1231-L1256)

签名、暂存验证和写入之前的备份及进程释放。

<details>
<summary>查看原文（26行）</summary>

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
      // Let the host release files this release drops (a running engine image,
      // a locked cache) while the verified backup already exists. A throw here
      // leaves the installed package byte-for-byte untouched.
      if (typeof beforeInstall === 'function') await beforeInstall()
      state = { from: previous, to: manifest.version, at: Date.now(), phase: 'installing' }
      // Persist the intent before the first installed byte changes.
      this.saveUpgradeState(state)
      const result = { version: manifest.version, previous, files: manifest.files.length, bytes: staged.bytes }
      try {
        installed = true
        const swap = await installStaged(this.stageDir, this.deps.pkgDir, manifest.files.map(file => file.path))
```

</details>

**依据 2 · 源码核查**：[index.js:1152-1172](https://github.com/Ebony-Vinyl/dsh-our-free-model/blob/fb4fd6af7e77a99cf4d61654b1e863e4bc346ae0/index.js#L1152-L1172)

管理副本、宿主能力和重载分支。

<details>
<summary>查看原文（21行）</summary>

```text
  async function applyUpgrade(version) {
    if (managed) throw httpError(409, MANAGED_MESSAGE)
    if (isReloading()) throw new Error('a reload is already in progress')
    if (updater.status().restartRequired) throw new Error('the installed version is ready; restart the host before applying another update')
    const pendingKey = Symbol.for('our-free-model.pending-upgrade')
    let pending
    let resumeEngine
    try {
      const result = await updater.apply({
        version,
        // The optional workbench has its own data-directory executable and can
        // keep using the proxy while the owned legacy process releases its image.
        beforeInstall: async () => { resumeEngine = await magpieEngine.pauseForUpgrade() },
        activate: async installed => {
          if (!canSafelyHotReload(ctx.loader, PKG_URL.href)) {
            return { ok: false, error: 'safe hot reload is unavailable in this host; restart the host to load installed files', restored: true, restartRequired: true }
          }
          pending = { version: installed.version }
          globalThis[pendingKey] = pending
          return selfReload(ctx, { logger, packageUrl: PKG_URL.href, entryUrl: ENTRY_URL, expectedVersion: installed.version })
        },
```

</details>

**依据 3 · 源码核查**：[src/updater.js:1288-1310](https://github.com/Ebony-Vinyl/dsh-our-free-model/blob/fb4fd6af7e77a99cf4d61654b1e863e4bc346ae0/src/updater.js#L1288-L1310)

分开新文件、旧运行与实际备份恢复。

<details>
<summary>查看原文（23行）</summary>

```text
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
```

</details>

**依据 4 · 作者声明**：[README.md:138-144](https://github.com/Ebony-Vinyl/dsh-our-free-model/blob/fb4fd6af7e77a99cf4d61654b1e863e4bc346ae0/README.md#L138-L144)

作者披露不同分发来源和签名边界。

```text
不写版本号就装 npm 上的最新版。

npm 上那个裸名的 `dsh-our-free-model` 由第三方打包，与本仓库不一致：`index.js` 与 `client.js` 被改动，还多出本仓库从未有过的 `src/channel-visibility.js`。装它拿不到签名清单校验与应用内升级。

### 桌面安装包

Windows 版随 Release 发布。macOS 版是社区构建，未做 Apple 签名与公证，首次启动会被 Gatekeeper 拦下。放行方法见[安装说明](docs/install.md#桌面安装包macos社区构建)。
```

#### 缺口

- 无实际安装路径与操作系统制品签名验证
  **影响**：不能确认具体发布副本、升级耗时和成功恢复
  **进一步探讨**：独立核对批准制品来源，在测试 Profile 保存旧版并验证重启和必要退出

<a id="research-q05"></a>

<a id="detail-section-15"></a>

### Q05 · 谁可以验证非敏模型对照，什么情况及时退出？

**研究主题**：效果与总成本、采用判断、新假设与验证

#### 完整回答

已经有获准模型账号和独立 Profile 的维护者，可以在核实分发和实际出网后，使用同一份公开文本、有限可核验工具及明确终态做一次样例。先记录目录中的模型、实际路由、正文及工具返回。若通道外发不在授权范围、工具帧与终态矛盾、或安装与重启状态说不清，停止并使用宿主直配的已批准 provider。首次维护范围包括安装验证、账号、出口和模型挑选，后续还需检查恢复及输出协议，无法由名称推出全部模型的价费、额度或效率。

可把模型选定、真实通道、提交状态、应用重启和工具事务拆成一份可见回执。在一个人为可核查的公开小任务组里，对比手工直配与组合路由，记录故障分类正确性、重复发送及合格结果成本。即使少几次手工重发，若出口确认或失败修复时间增加，仍须重新评估价值。

#### 证据与依据

**依据 1 · 源码核查**：[index.js:629-634](https://github.com/Ebony-Vinyl/dsh-our-free-model/blob/fb4fd6af7e77a99cf4d61654b1e863e4bc346ae0/index.js#L629-L634)

发现目录与实际推理分开。

```text
  ctx.llm.registerModelDiscovery?.(ctx.fiber?.entry?.options?.id ?? name, async () => {
    await refreshCatalog({ probe: false, force: true })
    const advertised = new Set(Object.values(state().membership).flat())
    return modelRuntime.catalog
      .filter(entry => advertised.has(entry.id))
      .map(entry => ({
```

**依据 2 · 源码核查**：[src/adapter.js:454-468](https://github.com/Ebony-Vinyl/dsh-our-free-model/blob/fb4fd6af7e77a99cf4d61654b1e863e4bc346ae0/src/adapter.js#L454-L468)

链路提交后保留真实终态。

<details>
<summary>查看原文（15行）</summary>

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
```

</details>

**依据 3 · 源码核查**：[src/updater.js:1292-1308](https://github.com/Ebony-Vinyl/dsh-our-free-model/blob/fb4fd6af7e77a99cf4d61654b1e863e4bc346ae0/src/updater.js#L1292-L1308)

升级后实际运行与落盘可能不同。

<details>
<summary>查看原文（17行）</summary>

```text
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
```

</details>

#### 缺口

- 没有批准通道的同一任务成本与效果对照
  **影响**：不宜以目录规模推出质量或经济增益
  **进一步探讨**：使用已批准公开样本，记录实际终态和每份合格结果成本

[返回分类](../../views/categories/INFRASTRUCTURE.md) · [返回首页](../../../README.md)
