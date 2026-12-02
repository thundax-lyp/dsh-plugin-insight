# DSH Engram

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

源码版本：[a0f8f2d](https://github.com/kenz1117/dsh-engram/tree/a0f8f2d95b7a5443c9067ecb5a7720ab728e2090)

<!-- BEGIN META -->
[![GitHub ★ 82](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=82&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/kenz1117/dsh-engram) [![npm 30d 14,532](https://img.shields.io/static/v1?label=npm+30d&message=14%2C532&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@kenz1117/dsh-engram) [![最新发布 2026-11-24](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-24&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@kenz1117/dsh-engram)
<!-- END META -->

> **功能**：为 DSH 提供项目和用户记忆、可选后台摄取以及分会话的检索证据核对。

> **亮点**：将可持久项目记忆与可检查的检索引用放在 DSH 工作流内，见 [Q01](#research-q01)、[Q03](#research-q03)。

> **主要限制**：证据校验主要检查引用归属及状态；固定补丁显式开启 light 摄取，同时存在模型处理和项目／用户落库选择，见 [Q02](#research-q02)、[Q03](#research-q03)。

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
  - [Q01 · 项目连续任务为何使用记忆？](#detail-section-11)
  - [Q02 · 项目库与后台摄取怎么区分？](#detail-section-12)
  - [Q03 · 检索证据能证明什么？](#detail-section-13)
  - [Q04 · 本地嵌入依赖何时发生？](#detail-section-14)
  - [Q05 · 如何判断值得接入？](#detail-section-15)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：开发者在多个工作区间反复切换，想找项目过去的测试约定和例外。

手工维护项目说明，并在每次新会话粘贴相关规则与原始依据。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 | 
 | --- | --- | --- | 
 | 检索 | 读项目约定 | 核对项目及证据 | 
 | 摄取 | 后台形成候选 | 按部署开关调模型 | 
 | 核对 | 拒绝无效引用 | 不能验证事实真实性 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 | 
 | --- | --- | --- | --- | 
 | 匹配 DSH 和 Node | 必要 | 宿主工具及事件 | 工具不可用 | 
 | 本地项目/用户库 | 持久化 | 保存并查询记忆 | 需回项目原稿 | 
 | LLM 和可选嵌入引擎 | 按配置 | 采集、向量检索 | 检索路径可能降级 | 

#### 启动步骤

 | 步骤 | 执行者与动作 | 成功判据或失败处理 | 
 | --- | --- | --- | 
 | 准备 | 留项目原稿和隔离 profile | 核对摄取和向量策略 | 
 | 查询 | 检查来源与证据引用 | 同一工作区、来源有效 | 
 | 退出 | 恢复原说明并确认配置 | 历史库与模型留存另核 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 | 
 | --- | --- | --- | --- | 
 | 首次 | 本地文件、模型和宿主 | 确认启动与挂载 | 未量化 | 
 | 持续 | 数据库、WASM／远程依赖 | 人工审核与评估 | 请求数和资源待测 | 
 | 恢复 | 独立项目原稿 | 复核索引和历史状态 | 停用不自动撤回已发内容 | 

#### 效果

 | 效果项 | 当前证据支持 | 尚不能确定 | 
 | --- | --- | --- | 
 | 跨会话项目规则 | 注册搜索与证据校验 | 实际事实正确率 | 
 | 后台摄取 | 按配置处理结束事件 | 真实传输与成本 | 
 | 向量 | 本地加载有宽限 | 启用状态与实际结果 |

> **思考**：证据校验主要检查引用归属及状态；固定补丁显式开启 light 摄取，同时存在模型处理和项目／用户落库选择，见 [Q02](#research-q02)、[Q03](#research-q03)。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：将可持久项目记忆与可检查的检索引用放在 DSH 工作流内，见 [Q01](#research-q01)、[Q03](#research-q03)。

区分存储、摄取、证据批次与嵌入器，不以其中一个作为真实性的保证。

<a id="detail-section-5"></a>

### 1.4 主要限制

证据校验主要检查引用归属及状态；固定补丁显式开启 light 摄取，同时存在模型处理和项目／用户落库选择，见 [Q02](#research-q02)、[Q03](#research-q03)。

<a id="detail-section-6"></a>

### 1.5 使用建议

先明确关闭后台摄取，隔离无敏资料并核对实际路由。[Q05](#research-q05) 若存在跨库误召、引用无法核查或范围不确定，则回项目说明。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定源码已核对宿主、摄取、证据和本地嵌入路径。没有真实宿主、模型或任务测试。

- 已检查：作者 README、包清单、源码路径 cordis.patch.yml、package.json、src/embedder/engine.ts、src/index.ts、src/ingest/hook.ts、src/retrieve/evidence.ts、src/tools/create.ts 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定根包与旧稿，核对项目路由、证据、自动模型和本地引擎。
- 下一步：用获授权隔离项目对比人工约定、错误引用和退路。

**分析版本**

- **仓库**：[kenz1117/dsh-engram](https://github.com/kenz1117/dsh-engram)
- **版本号**：0.13.17（[固定提交 a0f8f2d](https://github.com/kenz1117/dsh-engram/tree/a0f8f2d95b7a5443c9067ecb5a7720ab728e2090)）
- **版本日期**：2026-11-24（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

用矛盾与过时的非敏条目对比人工说明和插件引用的正确性，见 [Q05](#research-q05)。

用获授权隔离项目对比人工约定、错误引用和退路。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 28 | 6049 | — | — | 106539 |
| .js | source | 3 | 1054 | 937 | 45 | — |
| .mjs | source | 11 | 1789 | 1251 | 400 | — |
| .ts | source | 102 | 29621 | 21060 | 7118 | — |
| .tsx | source | 21 | 8349 | 6648 | 1358 | — |
| .ts | test | 71 | 15897 | 13233 | 1289 | — |

</details>

**活跃度**

[![Issue 未关闭 2](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=2&color=737b86&logo=github)](https://github.com/kenz1117/dsh-engram/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 14](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=14&color=737b86&logo=github)](https://github.com/kenz1117/dsh-engram/issues?q=is%3Aissue+created%3A2026-11-02T04%3A21%3A16.756Z..2026-12-02T04%3A21%3A16.756Z)

暂未获取：近30天关闭。

统计日期：2026-12-02。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：项目维护者能否在新会话找回已标注的决策，同时避免错误库、未核对的证据与隐式模型处理？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 项目连续任务为何使用记忆？

**研究主题**：场景与需求、贡献与相对优势

#### 完整回答

可以在新会话按项目寻找既有测试约定，仓库原始说明仍作为证据。宿主按工作目录选项目数据库，工具由可用名单决定是否真正注册。多个工作区复用时需确认实际数据库与来源。

#### 证据与依据

**依据 1 · 源码核查**：[src/index.ts:1173-1180](https://github.com/kenz1117/dsh-engram/blob/a0f8f2d95b7a5443c9067ecb5a7720ab728e2090/src/index.ts#L1173-L1180)

项目工作目录和库选择。

```text
  const openStoreForProjectCwd = (cwd: string): Promise<EngramStore> => openDb(dbNameForCwd(cwd))

  /**
   * 工具调用期的项目分库解析：按会话 cwd 归属（缺省回退插件进程目录）。
   * 面板「项目」scope、工具读写与自动摄取的 project 落点因此同一口径。
   */
  const resolveProjectStore = (cwd: string | undefined): Promise<EngramStore> =>
    cwd === undefined ? openStore('project') : openStoreForProjectCwd(cwd)
```

**依据 2 · 源码核查**：[src/index.ts:1851-1866](https://github.com/kenz1117/dsh-engram/blob/a0f8f2d95b7a5443c9067ecb5a7720ab728e2090/src/index.ts#L1851-L1866)

真实注册及管理面板依赖。

<details>
<summary>查看原文（16行）</summary>

```text
  let registeredTools = 0
  for (const tool of toolDefinitions) {
    if (!availability.has(tool.name)) continue
    ctx.tools.register(tool)
    registeredTools += 1
  }
  if (registeredTools !== toolDefinitions.length) {
    console.log(message('core.logToolsFiltered', {
      enabled: registeredTools,
      total: toolDefinitions.length,
    }))
  }

  // 管理面板（可选）：webServer 就绪后注册管理页与 /api/engram/* 接口。
  // 注入子 fiber 在无 webServer 的组合（headless）下保持等待，不阻塞主装载，
  // 工具/画像注入/摄取/衰减等其余能力不受影响。
```

</details>

#### 缺口

- 真实召回收益未知
  **影响**：有误需找回项目原稿
  **进一步探讨**：选择带编号的合成测试约定比较

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 项目库与后台摄取怎么区分？

**研究主题**：功能与机制、缺陷与关键质疑

#### 完整回答

固定补丁的真实 YAML 行写入 ingest light，不能以相邻关于发布版默认 off 的注释判断本次部署，也不推定 registry 产物。light 只纳入用户项、候选较少，和关闭外发是不同状态。末轮事件进入可选调模型并按工作目录选写入范围；与逐条手工持久化不同，开启时需独立核对有效配置和模型。

#### 证据与依据

**依据 1 · 源码核查**：[cordis.patch.yml:3-8](https://github.com/kenz1117/dsh-engram/blob/a0f8f2d95b7a5443c9067ecb5a7720ab728e2090/cordis.patch.yml#L3-L8)

注释与实际配置分开。

```text
# 本地实测配置：开启 light 档自动摄取（发布版不带此 config，默认 off）。
- insert:
    - id: dsh-engram
      name: '@kenz1117/dsh-engram'
      config:
        ingest: 'light'
```

**依据 2 · 源码核查**：[src/ingest/hook.ts:25-31](https://github.com/kenz1117/dsh-engram/blob/a0f8f2d95b7a5443c9067ecb5a7720ab728e2090/src/ingest/hook.ts#L25-L31)

两级实际摄取限制。

```text
/** 摄取档位：off 关闭；light 只读用户消息、每轮上限 2 条；eager 用户+助手消息、上限 5 条。 */
export type IngestMode = 'off' | 'light' | 'eager'

/** 档位参数（协议内常量，非部署 tunables）。 */
const MODE_LIMITS: Readonly<Record<Exclude<IngestMode, 'off'>, { maxCandidates: number; confidence: number; includeAssistant: boolean }>> = {
  light: { maxCandidates: 2, confidence: 0.3, includeAssistant: false },
  eager: { maxCandidates: 5, confidence: 0.4, includeAssistant: true },
```

**依据 3 · 源码核查**：[src/index.ts:1946-1974](https://github.com/kenz1117/dsh-engram/blob/a0f8f2d95b7a5443c9067ecb5a7720ab728e2090/src/index.ts#L1946-L1974)

结束事件、项目选择和模型调用回调。

<details>
<summary>查看原文（29行）</summary>

```text
  if (resolved.ingest !== 'off') {
    // 末轮摄取闭环：disposed 是 fire-and-forget 观察器（宿主不等待），5 秒超时；
    // 失败/超时由 ingestFinalTurn 落 pending 键，下次会话首次 pre-step 重放补做。
    // 必须挂 .catch：宿主把未处理的 rejection 当致命错误（installFailLoud → process.exit），
    // 而 dispose 时会话事件源可能已 detach——任何逃逸异常都会变成整个 DSH 进程退出。
    ctx.on('session/disposed', (session) => {
      const mode = resolved.ingest
      if (mode === 'off') return
      // dispose 后事件源可能 detach：事件快照与 cwd 在同步段取一次，摄取与摘要共用。
      const events = session.snapshotEvents() as unknown as readonly SessionEventLike[]
      const sessionId = String(session.id)
      const cwd = sessionCwd(session)
      void ingestFinalTurn({
        events,
        sessionId,
        turn: 0,
        slice: 'last',
        openStore: () => openStore('user'),
        openAuditStore: () => openStore('user'),
        // 末轮补做同样按该会话的 cwd 落项目宫殿并逐条判 scope。
        ...ingestWriteRouting(cwd, openStoreForProjectCwd, openStore),
        embedder,
        mode,
        routeOverride: resolved.routeOverride,
        ...resolveJevField(ctx, resolved.jev, resolved.dbDir, () => (resolved.routeOverride ?? routeFromEvents(events))?.provider),
        call: params => streamText(ctx, { ...params, sessionId: session.id }),
        logRequest: logIngestRequest,
        signal: AbortSignal.timeout(FINAL_INGEST_TIMEOUT_MS),
      })
```

</details>

#### 缺口

- 真实部署路由未知
  **影响**：会话信息可被模型处理
  **进一步探讨**：用无敏材料验证 off 和 profile 设置

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 检索证据能证明什么？

**研究主题**：工程质量与复用、缺陷与关键质疑

#### 完整回答

评估工具在当前会话按批次取集合，裁掉不在集合、重复、空和超限引用；自称可以回答须有至少一个有效引用且选择 answer，否则回到搜索。对批次真实归属有明确检查，但不判验引用是否支撑自然语言主张。退出会话后生命周期清理批次。

#### 证据与依据

**依据 1 · 源码核查**：[src/tools/create.ts:1017-1026](https://github.com/kenz1117/dsh-engram/blob/a0f8f2d95b7a5443c9067ecb5a7720ab728e2090/src/tools/create.ts#L1017-L1026)

按当前会话取批次与调用。

<details>
<summary>查看原文（10行）</summary>

```text
      const batch = sessionId === undefined ? undefined : evidenceBatches.get(sessionId, input.batchId.trim())
      if (batch === undefined) {
        throw new Error(message('tool.assessBatchNotFound', { batchId: input.batchId, max: MAX_BATCHES_PER_SESSION }))
      }
      const verdict = assessEvidence(batch, {
        sufficient: input.sufficient === true,
        evidenceRefs: Array.isArray(input.evidenceRefs) ? input.evidenceRefs.filter((ref): ref is string => typeof ref === 'string') : [],
        missing: typeof input.missing === 'string' ? input.missing : '',
        nextStrategy: typeof input.nextStrategy === 'string' ? input.nextStrategy : '',
      })
```

</details>

**依据 2 · 源码核查**：[src/retrieve/evidence.ts:229-263](https://github.com/kenz1117/dsh-engram/blob/a0f8f2d95b7a5443c9067ecb5a7720ab728e2090/src/retrieve/evidence.ts#L229-L263)

引用及回退规则。

<details>
<summary>查看原文（35行）</summary>

```text
export function assessEvidence(batch: EvidenceBatch, request: AssessRequest): AssessVerdict {
  const submitted = request.evidenceRefs
    .filter((ref): ref is string => typeof ref === 'string')
    .map(ref => ref.trim())
    .filter(ref => ref !== '')
  const unique = [...new Set(submitted)]
  const limited = unique.slice(0, MAX_EVIDENCE_REFS)
  const droppedRefs = unique.slice(MAX_EVIDENCE_REFS)
  const accepted: string[] = []
  const rejectedRefs: string[] = []
  for (const ref of limited) {
    if (batch.refs.has(ref)) accepted.push(ref)
    else rejectedRefs.push(ref)
  }

  const rawMissing = typeof request.missing === 'string' ? request.missing.trim() : ''
  const missingTruncated = rawMissing.length > MAX_MISSING_CHARS
  const missing = missingTruncated ? `${rawMissing.slice(0, MAX_MISSING_CHARS)}…` : rawMissing

  const requestedStrategy = typeof request.nextStrategy === 'string' ? request.nextStrategy.trim() : ''
  const strategy: NextStrategy = isNextStrategy(requestedStrategy) ? requestedStrategy : 'search_keyword'
  const claimed = request.sufficient === true
  const sufficient = claimed && accepted.length > 0 && strategy === 'answer'
  // 模型声称不充足却给出 answer，或声称充足却拿不出有效证据：改回继续检索。
  const nextStrategy: NextStrategy = sufficient || strategy !== 'answer' ? strategy : 'search_keyword'
  return {
    sufficient,
    evidenceRefs: accepted,
    rejectedRefs,
    droppedRefs,
    missing,
    missingTruncated,
    nextStrategy,
    requestedStrategy,
    forced: claimed !== sufficient || strategy !== requestedStrategy || nextStrategy !== strategy,
```

</details>

**依据 3 · 源码核查**：[src/index.ts:1939-1944](https://github.com/kenz1117/dsh-engram/blob/a0f8f2d95b7a5443c9067ecb5a7720ab728e2090/src/index.ts#L1939-L1944)

释放会话批次。

```text
  // 会话结束即释放该会话的证据批次（进程内注册表，避免长驻进程累积）。
  ctx.on('session/disposed', (session) => {
    const sessionId = String(session.id)
    evidenceBatches.clear(sessionId)
    preStepState.sessions.delete(sessionId)
  })
```

#### 缺口

- 输出的事实解释无法由集合检查证明
  **影响**：模型仍可能误用证据
  **进一步探讨**：对照正例反例并检查上下文

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 本地嵌入依赖何时发生？

**研究主题**：依赖、兼容与流程、效果与总成本

#### 完整回答

当前新增实际本地引擎加载路径，查打包或显式目录，缺工件会拒绝装载。宿主把预热推迟，消费者仍可立即触发并按宽限返回无嵌入；超时没有证明后台已停止。实际模型与磁盘、CPU、资源清退仍需核对，先确保不误把无向量结果当成已完成语义检索。

#### 证据与依据

**依据 1 · 源码核查**：[package.json:55-59](https://github.com/kenz1117/dsh-engram/blob/a0f8f2d95b7a5443c9067ecb5a7720ab728e2090/package.json#L55-L59)

引擎工件随构建。

```text
  "scripts": {
    "prepare": "node scripts/link-peers.mjs && node scripts/ensure-build.mjs",
    "bundle": "node scripts/copy-engine.mjs && tsdown",
    "copy-engine": "node scripts/copy-engine.mjs",
    "prepack": "node scripts/copy-engine.mjs",
```

**依据 2 · 源码核查**：[src/embedder/engine.ts:86-99](https://github.com/kenz1117/dsh-engram/blob/a0f8f2d95b7a5443c9067ecb5a7720ab728e2090/src/embedder/engine.ts#L86-L99)

加载路径存在性。

<details>
<summary>查看原文（14行）</summary>

```text
export function resolveEngine(explicitDir: string | undefined, moduleUrl: string): EnginePaths {
  const candidates: string[] = []
  const trimmed = explicitDir?.trim()
  if (trimmed !== undefined && trimmed !== '') {
    // 显式指定不参与回退：目录不对就明说。
    if (!isCompleteEngineDir(trimmed)) throw missingEngineError(trimmed)
    return engineAt(trimmed)
  }
  candidates.push(dirOf(new URL('./engine/', moduleUrl)), dirOf(new URL('../../lib/engine/', moduleUrl)))
  for (const dir of candidates) {
    if (isCompleteEngineDir(dir)) return engineAt(dir)
  }
  throw missingEngineError(candidates.at(-1))
}
```

</details>

**依据 3 · 源码核查**：[src/embedder/engine.ts:140-145](https://github.com/kenz1117/dsh-engram/blob/a0f8f2d95b7a5443c9067ecb5a7720ab728e2090/src/embedder/engine.ts#L140-L145)

实际引擎导入。

```text
export async function loadEngineModule(paths: EnginePaths): Promise<EngineModule> {
  if (!injected) {
    await injectOnnxRuntime(paths)
    injected = true
  }
  return await import(paths.entryUrl) as EngineModule
```

**依据 4 · 源码核查**：[src/index.ts:1192-1226](https://github.com/kenz1117/dsh-engram/blob/a0f8f2d95b7a5443c9067ecb5a7720ab728e2090/src/index.ts#L1192-L1226)

预热及宽限。

<details>
<summary>查看原文（35行）</summary>

```text
  const EMBEDDER_AWAIT_GRACE_MS = 15_000
  // 预热延后（#64）：模型加载与热身推理是同步的 WASM 工作，开机窗口里不该有它。
  const EMBEDDER_PREHEAT_DELAY_MS = 10_000
  let embedderPending: Promise<EngramEmbedder | undefined> | undefined
  const embedderAttempt = (): Promise<EngramEmbedder | undefined> => {
    if (embedderPending === undefined) {
      embedderPending = createEmbedder(resolved, registry, mountLanguage).catch((error: unknown) => {
        console.warn(message('core.warnEmbedderUnavailable'), error)
        embedderPending = undefined
        return undefined
      })
    }
    return embedderPending
  }
  const embedder: EmbedderHandle = {
    then(onfulfilled, onrejected) {
      const attempt = embedderAttempt()
      return Promise.race([
        attempt,
        new Promise<undefined>(resolve => {
          const timer = setTimeout(() => { resolve(undefined) }, EMBEDDER_AWAIT_GRACE_MS)
          void attempt.then(() => { clearTimeout(timer) })
        }),
      ]).then(onfulfilled, onrejected)
    },
  }
  // 预热：挂载后延后开始加载（旧实现 createEmbedder() 立即执行；句柄化后若无人 await，
  // 首次语义操作才付模型加载延迟——冷启动时首回合候选会拿不到向量且无补救重嵌）。
  // 延后 10s（#64）：本地模型加载 + 热身推理是同步的 WASM 工作（~1s 主线程占用 +
  // 数百 MB RSS），摆在开机窗口里会拖住会话列表与首个对话。延后后它落在宿主就绪之后；
  // 语义不变——任何消费者 await 嵌入器句柄仍会立刻触发加载（15s 宽限）。
  ctx.effect(() => {
    const timer = setTimeout(() => { void embedderAttempt() }, EMBEDDER_PREHEAT_DELAY_MS)
    return () => { clearTimeout(timer) }
  }, 'dsh-engram: embedder preheat')
```

</details>

#### 缺口

- 安装时间与本地模型资源未知
  **影响**：未证实低开销
  **进一步探讨**：把有向量和降级分开记录

<a id="research-q05"></a>

<a id="detail-section-15"></a>

### Q05 · 如何判断值得接入？

**研究主题**：采用判断、新假设与验证

#### 完整回答

保留原稿，用一条正确约定、一条过时约定和一条来自其他项目的反例对照。评估是否引用了正确来源、能否识别无足够证据和回原说明。保持后台摄取关闭并核对其它模型配置，不能证明隔离时转人工。

#### 证据与依据

**依据 1 · 源码核查**：[src/retrieve/evidence.ts:229-263](https://github.com/kenz1117/dsh-engram/blob/a0f8f2d95b7a5443c9067ecb5a7720ab728e2090/src/retrieve/evidence.ts#L229-L263)

可直接复核的引用边界。

<details>
<summary>查看原文（35行）</summary>

```text
export function assessEvidence(batch: EvidenceBatch, request: AssessRequest): AssessVerdict {
  const submitted = request.evidenceRefs
    .filter((ref): ref is string => typeof ref === 'string')
    .map(ref => ref.trim())
    .filter(ref => ref !== '')
  const unique = [...new Set(submitted)]
  const limited = unique.slice(0, MAX_EVIDENCE_REFS)
  const droppedRefs = unique.slice(MAX_EVIDENCE_REFS)
  const accepted: string[] = []
  const rejectedRefs: string[] = []
  for (const ref of limited) {
    if (batch.refs.has(ref)) accepted.push(ref)
    else rejectedRefs.push(ref)
  }

  const rawMissing = typeof request.missing === 'string' ? request.missing.trim() : ''
  const missingTruncated = rawMissing.length > MAX_MISSING_CHARS
  const missing = missingTruncated ? `${rawMissing.slice(0, MAX_MISSING_CHARS)}…` : rawMissing

  const requestedStrategy = typeof request.nextStrategy === 'string' ? request.nextStrategy.trim() : ''
  const strategy: NextStrategy = isNextStrategy(requestedStrategy) ? requestedStrategy : 'search_keyword'
  const claimed = request.sufficient === true
  const sufficient = claimed && accepted.length > 0 && strategy === 'answer'
  // 模型声称不充足却给出 answer，或声称充足却拿不出有效证据：改回继续检索。
  const nextStrategy: NextStrategy = sufficient || strategy !== 'answer' ? strategy : 'search_keyword'
  return {
    sufficient,
    evidenceRefs: accepted,
    rejectedRefs,
    droppedRefs,
    missing,
    missingTruncated,
    nextStrategy,
    requestedStrategy,
    forced: claimed !== sufficient || strategy !== requestedStrategy || nextStrategy !== strategy,
```

</details>

**依据 2 · 源码核查**：[src/index.ts:1935-1944](https://github.com/kenz1117/dsh-engram/blob/a0f8f2d95b7a5443c9067ecb5a7720ab728e2090/src/index.ts#L1935-L1944)

宿主挂载和会话销毁。

<details>
<summary>查看原文（10行）</summary>

```text
  if (resolved.injectProfile || resolved.ingest !== 'off' || resolved.assessReminder) {
    ctx.on('agent/pre-step', (payload, next) => preStep(ctx, openStore, openStoreForProjectCwd, resolved, availability, embedder, preStepState, logIngestRequest, observeDialogueLanguage, payload, next), { prepend: true })
  }

  // 会话结束即释放该会话的证据批次（进程内注册表，避免长驻进程累积）。
  ctx.on('session/disposed', (session) => {
    const sessionId = String(session.id)
    evidenceBatches.clear(sessionId)
    preStepState.sessions.delete(sessionId)
  })
```

</details>

**依据 3 · 源码核查**：[src/index.ts:1946-1974](https://github.com/kenz1117/dsh-engram/blob/a0f8f2d95b7a5443c9067ecb5a7720ab728e2090/src/index.ts#L1946-L1974)

后台开关及实际处理。

<details>
<summary>查看原文（29行）</summary>

```text
  if (resolved.ingest !== 'off') {
    // 末轮摄取闭环：disposed 是 fire-and-forget 观察器（宿主不等待），5 秒超时；
    // 失败/超时由 ingestFinalTurn 落 pending 键，下次会话首次 pre-step 重放补做。
    // 必须挂 .catch：宿主把未处理的 rejection 当致命错误（installFailLoud → process.exit），
    // 而 dispose 时会话事件源可能已 detach——任何逃逸异常都会变成整个 DSH 进程退出。
    ctx.on('session/disposed', (session) => {
      const mode = resolved.ingest
      if (mode === 'off') return
      // dispose 后事件源可能 detach：事件快照与 cwd 在同步段取一次，摄取与摘要共用。
      const events = session.snapshotEvents() as unknown as readonly SessionEventLike[]
      const sessionId = String(session.id)
      const cwd = sessionCwd(session)
      void ingestFinalTurn({
        events,
        sessionId,
        turn: 0,
        slice: 'last',
        openStore: () => openStore('user'),
        openAuditStore: () => openStore('user'),
        // 末轮补做同样按该会话的 cwd 落项目宫殿并逐条判 scope。
        ...ingestWriteRouting(cwd, openStoreForProjectCwd, openStore),
        embedder,
        mode,
        routeOverride: resolved.routeOverride,
        ...resolveJevField(ctx, resolved.jev, resolved.dbDir, () => (resolved.routeOverride ?? routeFromEvents(events))?.provider),
        call: params => streamText(ctx, { ...params, sessionId: session.id }),
        logRequest: logIngestRequest,
        signal: AbortSignal.timeout(FINAL_INGEST_TIMEOUT_MS),
      })
```

</details>

#### 缺口

- 真实净收益与退出未经验证
  **影响**：有限试用
  **进一步探讨**：记录正确率、误召和复核时长

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)
