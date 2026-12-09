# DSH Compaction Weave

[返回分类](../../views/categories/INFRASTRUCTURE.md) · [返回首页](../../../README.md)

源码版本：[f3b5d19](https://github.com/NightFrost42/dsh-compaction-weave/tree/f3b5d199b19a87d605ed4b73af840fa63cf1bb66)

<!-- BEGIN META -->
[![GitHub ★ 115](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=115&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/NightFrost42/dsh-compaction-weave) [![npm 30d 6,154](https://img.shields.io/static/v1?label=npm+30d&message=6%2C154&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-compaction-weave) [![最新发布 2026-12-05](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-05&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-compaction-weave)
<!-- END META -->

> **功能**：为 DeepSeek Harness 长会话提供分层上下文压缩、约束保留、历史回查及失败恢复。

> **亮点**：[Q01](#research-q01) 先折叠可回查的大输出以控制是否调用摘要，[Q02](#research-q02) 的检查点身份和 [Q03](#research-q03) 的持久提交留下可核对的状态。

> **主要限制**：[Q02](#research-q02) 的确定性约束检查不能保证所有细化意图均保留。[Q03](#research-q03) 的宿主事务兼容和失败恢复需验证选用环境。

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
  - [Q01 · 何时替换原生引擎，选择性折叠与完整摘要怎样分流？](#detail-section-11)
  - [Q02 · 检查点和缓存保留如何约束？](#detail-section-12)
  - [Q03 · 归档、持久提交和中断如何恢复？](#detail-section-13)
  - [Q04 · 作者评测能支持什么结论？](#detail-section-14)
  - [Q05 · 何时值得试用，如何验证约束与耗时？](#detail-section-15)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：工具输出和修改记录反复挤占 DSH 上下文的用户需要在接续时能核对原要求和结果。

以同一模型、窗口与任务对照原生 DSH 压缩与人工重新摘录关键限制。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
|---|---|---|
| 分层压缩 | 让长对话保持可接续 | 依赖宿主提供模型、会话和计量 |
| 历史回查 | 找回缩窗后仍需的原始依据 | 依赖归档和历史工具可用 |
| 检查点提交 | 将已验证摘要更新到会话 | 一段可能完成而下一段失败，核对日志 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
|---|---|---|---|
| 兼容宿主及 Node >=24.9 | 装载依赖 | 挂载 gate 和 Session | 退回已有引擎 |
| 模型与输入计量 | 摘要依赖 | 规划和生成检查点 | 不能假定可减少窗口 |
| 本地可写归档及回查服务 | 选择性折叠所需 | 保存输出与来源 | 不能正常沿指针回查 |
| 会话持久化适配 | 完整事务依赖 | 控制提交及恢复 | 严格模式拒绝或按配置走公开路径 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
|---|---|---|
| 准备 | 用户保留原会话副本和模型配置 | 不覆盖真实工作会话 |
| 对照 | 在相同任务验证原生和插件 | 折叠、回查与下一步都可查 |
| 检查 | 对照关键要求和恢复 | 发现不一致即停止 |
| 退出 | 使用保留的会话和原引擎 | 避免跨环境盲目重试 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
|---|---|---|
| 首次使用 | 宿主、模型和副本 | 核对兼容及阈值 | 配置耗时未知 |
| 持续使用 | 摘要请求、归档和备份 | 检查原话、命中及用量 | 当前版本账单未知 |
| 失败恢复 | 存储及重新摘要 | 检查日志并回到原流程 | 实际耗时未知 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
|---|---|---|
| 缩窗 | 先整理大输出，再判断摘要 | 当前模型的总费用与触发率 |
| 保留要求 | 固定来源、结构、校验和拒绝 | 隐含意图及复杂任务效果 |
| 归档恢复 | 先归档并按宿主路径提交 | 全部事故下的恢复能力 |

> **思考**：[Q02](#research-q02) 的确定性约束检查不能保证所有细化意图均保留。[Q03](#research-q03) 的宿主事务兼容和失败恢复需验证选用环境。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01) 先折叠可回查的大输出以控制是否调用摘要，[Q02](#research-q02) 的检查点身份和 [Q03](#research-q03) 的持久提交留下可核对的状态。

把归档、会话提交及续传分开，宿主在支持时通过持有日志锁和持久成功决定减少异常替换。

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q02](#research-q02) 的确定性约束检查不能保证所有细化意图均保留。[Q03](#research-q03) 的宿主事务兼容和失败恢复需验证选用环境。

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q05](#research-q05) 保留会话副本，逐个核对早期要求、回查与恢复状态，失配便回到原生引擎。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定版本源码及作者材料已检查，真实宿主和当前模型的效果未验证。

- 已检查：作者 README、包清单、源码路径 CHANGELOG.md、README.md、cordis.patch.yml、docs/benchmarks/v0.8.1-long-100k/report.md、lib/audit-fallback.js、lib/cache-policy.js、lib/continuation-pending.js、lib/engine-entry.js、lib/engine/fallback-guards.js、lib/engine/span-commit.js、lib/history.js、lib/index.js、lib/transaction.js、package.json、scripts/build-bundles.mjs 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定 0.8.6 的 gate、分层压缩、验证、持久化与回查。作者基准与本轮实际静态核对分开。
- 下一步：以固定宿主和模型比较原生压缩，在失败及用户取消样例检查会话状态。

**分析版本**

- **仓库**：[NightFrost42/dsh-compaction-weave](https://github.com/NightFrost42/dsh-compaction-weave)
- **版本号**：0.8.6（[固定提交 f3b5d19](https://github.com/NightFrost42/dsh-compaction-weave/tree/f3b5d199b19a87d605ed4b73af840fa63cf1bb66)）
- **版本日期**：2026-12-08（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q05](#research-q05) 提出一项待验证假设。先压输出再校验检查点，有机会减少长任务重找要求的时间，代价是归档与额外调试。

以固定宿主和模型比较原生压缩，在失败及用户取消样例检查会话状态。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 27 | 7511 | — | — | 242764 |
| .mjs | source | 37 | 74695 | 71614 | 2876 | — |
| .mjs | test | 166 | 97714 | 87564 | 3863 | — |
| .js | source | 94 | 69268 | 61542 | 4289 | — |
| .md | test | 1 | 21 | — | — | 348 |

</details>

**活跃度**

Issue 活跃度数据暂未获取（查询日期：2026-12-09），可前往 [GitHub Issues](https://github.com/NightFrost42/dsh-compaction-weave/issues) 查看。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：长 DSH 会话压缩时，如何保留要求、可回查历史与可恢复状态？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 何时替换原生引擎，选择性折叠与完整摘要怎样分流？

**研究主题**：场景与需求、功能与机制、贡献与相对优势

#### 完整回答

此插件面向工具日志和历史逐渐挤压 DSH 窗口的长任务。根模块先建立配置 gate，四种预设依赖它就绪后再解析。它通过宿主配置 hook 检查匹配行，无可接管的官方引擎就交还配置，包括自带引擎的第三方预设。成功装入的引擎实际注入模型、计量和会话，工具及附件服务是可选分支。发生上下文压力时，启用归档和回查且配置允许，先尝试只折叠旧输出并重新计量。如果下降到退出水位并低于消息预算，就不再走完整摘要。否则还要生成和校验检查点。与始终生成新摘要相比，先整理大输出能减少重复发送，原内容能否回读取决于归档链。阈值估算不等同于提供方计费。

#### 证据与依据

**依据 1 · 源码核查**：[cordis.patch.yml:1-19](https://github.com/NightFrost42/dsh-compaction-weave/blob/f3b5d199b19a87d605ed4b73af840fa63cf1bb66/cordis.patch.yml#L1-L19)

gate 先于四类 preset。

<details>
<summary>查看原文（19行）</summary>

```text
# Register the configuration gate before loading agent presets.
- insert:
    - id: compaction-weave-gate
      name: dsh-compaction-weave
      config:
        mode: replace
        engine: {}

- id: preset-standard
  inject: [compactionWeaveGate]

- id: preset-ptc
  inject: [compactionWeaveGate]

- id: preset-minimal
  inject: [compactionWeaveGate]

- id: preset-cordis
  inject: [compactionWeaveGate]
```

</details>

**依据 2 · 源码核查**：[lib/index.js:1389-1418](https://github.com/NightFrost42/dsh-compaction-weave/blob/f3b5d199b19a87d605ed4b73af840fa63cf1bb66/lib/index.js#L1389-L1418)

确认存在可接管行并改写。

<details>
<summary>查看原文（30行）</summary>

```text
  ctx.on(
    'internal/config',
    function onInternalConfig(raw, next) {
      const resolved = next();
      const rows = pluginRowsOf(resolved);
      if (rows === null) return resolved;

      const biliCount = findEnabledBiliPluginRows(rows);
      if (biliCount > 0) {
        enabledBiliRows = Math.max(enabledBiliRows, biliCount);
        ctx.logger?.warn?.(
          `[compaction-weave] detected ${biliCount} enabled billion-context plugin row(s) in config; disable/uninstall billion-context and restart DSH to avoid compaction and proxy conflicts`,
        );
      }

      const matched = countEngineRows(rows);
      if (matched === 0) return resolved;

      const entryName = readEntryName(this, raw, resolved);
      const rewritten =
        mode === 'disable-and-inject'
          ? injectBesideOfficial(rows, engineConfig)
          : renameOfficialRows(rows, engineConfig);

      if (rewritten === null) return resolved;
      rememberEngineRows(rewritten.plugins);

      state.rewrites += 1;
      ctx.logger?.info?.(
        `[compaction-weave] engine installed in ${entryName} (mode=${mode}, ${matched} official row(s) rewritten)`,
```

</details>

**依据 3 · 源码核查**：[lib/engine-entry.js:37-64](https://github.com/NightFrost42/dsh-compaction-weave/blob/f3b5d199b19a87d605ed4b73af840fa63cf1bb66/lib/engine-entry.js#L37-L64)

真实引擎装载。

<details>
<summary>查看原文（28行）</summary>

```text
export const inject = ['llm', 'tokenMeter', 'sessions'];

export function apply(ctx, rawConfig = {}) {
  const baseConfig = { ...(rawConfig ?? {}) };
  const settingsPath = defaultSummaryConfigPath();
  const readConfig = () => resolveConfig(mergeSummaryConfig(baseConfig, readSummaryConfig(settingsPath, {strict:true})));
  let initial;
  try { initial = readConfig(); }
  catch (error) {
    // Keep the service mounted so a settings-page repair takes effect without
    // restarting. Every operation still uses the strict reader before work.
    initial = resolveConfig(baseConfig);
    ctx.logger?.warn?.(`[compaction-weave] saved settings need repair: ${error.message}`);
  }
  const { config, unknown, migrations = [] } = initial;
  for (const message of migrations) ctx.logger?.warn?.(`[compaction-weave] config migration: ${message}`);
  if (unknown.length > 0) {
    ctx.logger?.warn?.(`[compaction-weave] ignoring unknown config key(s): ${unknown.join(', ')}`);
  }

  const engine = new WeaveCompactionEngine(ctx, config);
  engine.readLiveConfig = () => readConfig().config;
  engine.readLiveConfigAsync = async () => resolveConfig(mergeSummaryConfig(baseConfig,
    await readSummaryConfigAsync(settingsPath, { strict: true }))).config;
  ctx.inject?.(['compactionWeaveTransactions'], transactionCtx => {
    engine.transactionAdapter = transactionCtx.compactionWeaveTransactions;
    engine.transactionAdapter.register(engine.journal, engine.sessionState, config.failureThreshold, engine.backupStore);
    return () => { engine.transactionAdapter = undefined; };
```

</details>

**依据 4 · 源码核查**：[lib/engine-entry.js:96-113](https://github.com/NightFrost42/dsh-compaction-weave/blob/f3b5d199b19a87d605ed4b73af840fa63cf1bb66/lib/engine-entry.js#L96-L113)

可选工具与附件接线。

<details>
<summary>查看原文（18行）</summary>

```text
  if (typeof ctx.inject === 'function') ctx.inject(['attachments'], (attachmentCtx) => {
    const provider = attachmentCtx.attachments;
    engine.archive.attachments = provider;
    return () => { if (engine.archive.attachments === provider) engine.archive.attachments = undefined; };
  });

  // 回查工具是可选能力：单独开一个带 `tools` 注入的子 fiber。
  // 这样 tools 平面缺席时只是少三个工具，不会把压缩引擎一起带走。
  if (typeof ctx.inject === 'function') {
    try {
      ctx.inject(['tools'], (toolsCtx) => {
        engine.historyToolsAvailable = registerHistoryTools(toolsCtx, config, engine.archive);
        registerCompactionTool(toolsCtx, engine);
        return () => { engine.historyToolsAvailable = false; };
      });
    } catch (error) {
      ctx.logger?.warn?.(
        `[compaction-weave] history tools were not registered: ${error?.message ?? error}`,
```

</details>

**依据 5 · 源码核查**：[lib/engine/fallback-guards.js:1287-1312](https://github.com/NightFrost42/dsh-compaction-weave/blob/f3b5d199b19a87d605ed4b73af840fa63cf1bb66/lib/engine/fallback-guards.js#L1287-L1312)

先检查折叠能力。

<details>
<summary>查看原文（26行）</summary>

```text
  let reductionTarget = initialReductionTarget;
  let skipStage1ForSessionMemory = false;
  const stage1ToggleEnabled =
    spec.policy.observationMaskingEnabled !== false || spec.policy.microcompactEnabled !== false;
  const stage1Capable = Boolean(stage1ToggleEnabled && spec.policy.archiveEnabled && engine.historyToolsAvailable);
  if (trigger === 'pressure' && !pendingContinuation && spec.policy?.sessionMemoryEnabled === true && !effectiveFocus) {
    const preview = stage1Capable
      ? estimateStage1Sweep({
          session,
          measurement,
          retainTokens: spec.retainTokens,
          policy: spec.policy,
          spec,
          mode: 'pressure',
          compactionId: 'preview-mask-check',
          previewOnly: true,
        })
      : null;
    if (preview?.sufficient) {
      traceStagePoint('sessionMemorySkip', {
        reason: 'stage1-sufficient',
        tokens: measurement.totalTokens,
        saved: preview.estimatedTotalSaved,
        target: preview.watermarks.exitCeiling,
      });
      engine.sessionMemory?.cancel?.(session.id);
```

</details>

**依据 6 · 源码核查**：[lib/engine/fallback-guards.js:1381-1420](https://github.com/NightFrost42/dsh-compaction-weave/blob/f3b5d199b19a87d605ed4b73af840fa63cf1bb66/lib/engine/fallback-guards.js#L1381-L1420)

提交折叠后重新计量决定是否退出。

<details>
<summary>查看原文（40行）</summary>

```text
      if (!masked) break;
      engine._invalidateSessionMemory(
        session.id,
        Array.isArray(masked.maskedSeqs) && masked.maskedSeqs.length > 0
          ? { session, affectedSeqs: masked.maskedSeqs, reason: 'stage1-mask' }
          : { force: true, reason: 'stage1-mask' },
      );
      lastMasked = masked;
      maskedIds.push(masked.compactionId);
      totalMaskedCount += activePlan.targets.length;
      totalMaskedSaved += masked.shadowedTokenCount ?? activePlan.totalTokensSaved;
      const prevTokens = measurement.totalTokens;
      const rawAfterMask = await engine._measure(session);
      const afterMask = effectiveView(engine, session, rawAfterMask, agent);
      if (!afterMask) break;
      measurement = afterMask;
      engine._lastTotal.set(session, afterMask.totalTokens);
      reductionTarget = Math.min(
        spec.thresholdTokens - 1,
        Math.floor(measurement.totalTokens * (1 - (spec.policy.minimumReductionRatio ?? 0.2))),
      );
      noteDiagnosticMeasurement(measurement, { thresholdTokens: spec.thresholdTokens, targetTokens: reductionTarget });
      engine._trackUpdate(session, {
        phase: 'masking',
        overallPercent: Math.min(12, 7 + maskPass),
        maskedCount: totalMaskedCount,
        maskedTokensSaved: totalMaskedSaved,
        overallProcessedTokens: totalMaskedSaved,
        currentTokens: afterMask.totalTokens,
        targetTokens: lowWatermark,
      });
      if (afterMask.totalTokens >= prevTokens) break;
      if (measurement.totalTokens <= lowWatermark) break;
    }
    if (
      totalMaskedCount > 0 &&
      lastMasked &&
      measurement.totalTokens <= exitCeiling &&
      measurement.totalTokens < spec.messageBudgetTokens
    ) {
```

</details>

#### 缺口

- 目标宿主及长工具输出未运行
  **影响**：不能确认门槛和回查工具在本机同时成立
  **进一步探讨**：用复制的合成长对话看触发前后、归档指针及保留尾部

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 检查点和缓存保留如何约束？

**研究主题**：功能与机制、工程质量与复用、缺陷与关键质疑

#### 完整回答

缓存策略在允许时从最后一次检查点之后选段，保留先前的原样前缀和近期尾部。没有检查点、已至上限或目标区间不能选时，策略放弃增量路径。因此缓存复用需同时满足内容布局和容量条件，也受提供方实际命中规则限制。摘要候选要求结构及近期用户原话覆盖；复用已校验的检查点需匹配原始文本、当前表面序列、替换代数和来源身份等约束。普通路径还要求摘要减少令牌与原内容体积，并按来源、约束和进度审计。这些检查能拒绝结构丢失、明确硬约束不符或无法降容的候选，但未把所有自然语言判断变成证明。实际长任务应另外对照关键用户指示和下一步，不能因为检查点合格就视为每条隐含意图保留下来。

#### 证据与依据

**依据 1 · 源码核查**：[lib/cache-policy.js:96-132](https://github.com/NightFrost42/dsh-compaction-weave/blob/f3b5d199b19a87d605ed4b73af840fa63cf1bb66/lib/cache-policy.js#L96-L132)

缓存允许条件、检查点上限和候选范围。

<details>
<summary>查看原文（37行）</summary>

```text
export function selectCachePreservingRange(session, measurement, retainTokens, policy, targetTokens, {continuation=false, dynamicEstimate=false, spec=null, protectOpenTurn=true} = {}) {
  if(policy.cachePreservePrefix===false)return null;
  const nodes=session.surface?.nodes??[];
  const traceOutcome = {
    estimateMode: dynamicEstimate === true ? 'dynamic' : 'fixed',
  };
  return traceStageSync(
    'selectCachePreservingRange',
    { surfaceLen: nodes.length, continuation: Boolean(continuation), estimateMode: traceOutcome.estimateMode },
    () => {
      const maxCheckpoints = policy.cacheMaxCheckpoints ?? 4;
      const checkpoints=nodes.map((seq,index)=>({seq,index,event:session.eventAt(seq)})).filter(n=>n.event?.data?.source?.kind==='compact-checkpoint');
      if(!checkpoints.length){
        traceOutcome.reason = 'no-checkpoint';
        traceOutcome.checkpoints = 0;
        return null;
      }
      if(checkpoints.length>=maxCheckpoints){
        traceOutcome.reason = 'checkpoint-cap';
        traceOutcome.checkpoints = checkpoints.length;
        traceOutcome.limit = maxCheckpoints;
        return null;
      }
      const firstIndex=checkpoints.at(-1).index+1;
      const base=selectCompactableRange(session,measurement,retainTokens,{
        protectOpenTurn: protectOpenTurn === true && !continuation,
        minStartIdx: firstIndex,
        currentTotalTokens: measurement?.totalTokens,
        targetTokens,
        minimumReductionRatio: policy?.minimumReductionRatio,
        estimatedCheckpointMargin: estimateOpenTurnCheckpointMargin(policy, spec),
      });
      if(!base){
        traceOutcome.reason = 'no-base-range';
        traceOutcome.checkpoints = checkpoints.length;
        return null;
      }
```

</details>

**依据 2 · 源码核查**：[lib/engine/span-commit.js:1314-1347](https://github.com/NightFrost42/dsh-compaction-weave/blob/f3b5d199b19a87d605ed4b73af840fa63cf1bb66/lib/engine/span-commit.js#L1314-L1347)

复用键、结构、原话和覆盖检查。

<details>
<summary>查看原文（34行）</summary>

```text
  const detectedFmt = detectCheckpointFormat(summarized?.rawText ?? '');
  const spanFormat = detectedFmt === 'v1' ? 'v1' : 'v2';
  const expectedReuseKey = buildValidatedReuseKey({
    rawText: summarized?.rawText ?? '',
    surfaceNodes: surfaceNodesNow,
    replaceGeneration: session.surface?.replaceGeneration ?? 0,
    pinnedRulesBlock: summarized?.pinnedRulesBlock ?? '',
    format: spanFormat,
    sourceIdentityHash,
    localCheckpointBudgetTokens: options?.localCheckpointBudgetTokens,
  });
  const validated = summarized?._validated;
  const validatedReuse = canReuseValidatedCheckpoint(validated, expectedReuseKey);
  if (validatedReuse) {
    if (validated.reinjectInfo) {
      engine._emitReinjectMeasured(session, validated.reinjectInfo);
    }
    return { validatedReuse: true, checkpointBlocks: validated.blocks };
  }

  const checkpointBlocks = buildSpanCheckpoint(summarized.summary, summarized.rawText, summarized?.pinnedRulesBlock ?? '');
  const structure = validateSummaryStructure(summarized.rawText, {
    language: summarized.language ?? (policy.language === 'zh' ? 'zh' : 'en'),
    format: spanFormat,
  });
  if (!structure.ok) throw Object.assign(new Error(structure.message), { code: structure.code });

  const userSection = validateUserMessageSection(structure.userSectionBody, preserved, {
    userSectionNumber: structure.userSectionNumber,
  });
  if (!userSection.ok) throw Object.assign(new Error(userSection.message), { code: userSection.code });

  const coverage = validateCheckpointCoverage(checkpointBlocks, preserved, { expected: preserved });
  if (!coverage.ok) throw Object.assign(new Error(coverage.message), { code: coverage.code });
```

</details>

**依据 3 · 源码核查**：[lib/engine/span-commit.js:1349-1364](https://github.com/NightFrost42/dsh-compaction-weave/blob/f3b5d199b19a87d605ed4b73af840fa63cf1bb66/lib/engine/span-commit.js#L1349-L1364)

在变更表面前核查缩减与审计。

<details>
<summary>查看原文（16行）</summary>

```text
  const sizeVerdict = checkCheckpointSizeReduction({
    blocks: checkpointBlocks,
    rawText: summarized.rawText,
    shadowedTokenCount,
    shadowedCanonicalBytes,
    estimateTokens: (blocks) => engine._estimateCheckpointTokens(blocks),
    localCheckpointBudgetTokens: options?.localCheckpointBudgetTokens,
  });
  if (!sizeVerdict.ok) {
    throw Object.assign(
      new Error(sizeVerdict.message),
      { code: sizeVerdict.code, ...(sizeVerdict.localTargetExceeded ? { localTargetExceeded: true } : {}) },
    );
  }
  await auditUnreusedSpan(engine, { session, shadowedSeqs, policy, compactionId, auditTrigger, options, summarized, checkpointBlocks });
  return { validatedReuse: false, checkpointBlocks };
```

</details>

**依据 4 · 源码核查**：[lib/audit-fallback.js:44-66](https://github.com/NightFrost42/dsh-compaction-weave/blob/f3b5d199b19a87d605ed4b73af840fa63cf1bb66/lib/audit-fallback.js#L44-L66)

按极性与来源约束分配阻断项。

<details>
<summary>查看原文（23行）</summary>

```text
  auditLost,
  { auditBlockOnLoss = true, auditProvenanceBlock = true, softenCoverageForFocus = false } = {},
) {
  const polarity = [];
  const hardProvenance = [];
  const softProvenance = [];
  const coverageOther = [];
  const conflictOther = [];
  const other = [];
  for (const item of Array.isArray(auditLost) ? auditLost : []) {
    if (!item || typeof item !== 'object') continue;
    if (item.reason === 'polarity') polarity.push(item);
    else if (item.reason === 'provenance') {
      (item.untrustedSourceMatch === true || item.revokedMatch === true ? hardProvenance : softProvenance).push(item);
    } else {
      other.push(item);
      (item.reason === 'coverage' ? coverageOther : conflictOther).push(item);
    }
  }
  const blockingOther = auditBlockOnLoss === false || softenCoverageForFocus ? conflictOther : other;
  const blockingLost = [...polarity, ...hardProvenance, ...(auditProvenanceBlock !== false ? softProvenance : []), ...blockingOther];
  return { polarity, hardProvenance, softProvenance, coverageOther, conflictOther, other, blockingLost };
}
```

</details>

**依据 5 · 作者声明**：[CHANGELOG.md:9-12](https://github.com/NightFrost42/dsh-compaction-weave/blob/f3b5d199b19a87d605ed4b73af840fa63cf1bb66/CHANGELOG.md#L9-L12)

作者说明前缀保留现作为热配置及继承。

```text
- **将 `cachePreservePrefix` 接入热配置与设置页并完整保留 `cordis.patch.yml` 继承语义（[#38](https://github.com/NightFrost42/dsh-compaction-weave/issues/38) 方案 C；[settings-schema.js](lib/settings-schema.js)、[index.js](lib/index.js)、[client.js](lib/client.js)）**：
  - 在 [`STANDALONE_BOOLEAN_SPECS`](lib/settings-schema.js) 注册 `cachePreservePrefix`，使 `summary-config.json` 支持运行时热写入与 `{ cachePreservePrefix: null }` 清除覆盖并即刻生效；
  - 在 [`apply`](lib/index.js) 的 RPC 查询与保存/清除响应中透传 `inheritedPolicyConfig.cachePreservePrefix`（反映当前 `cordis.patch.yml` 继承值）；
  - 在客户端设置页 [`POLICY_SELECT_SPECS`](lib/client.js) 增加 `weave-cache-preserve-prefix` 布尔选择器、中英文说明文案与「清除前缀缓存覆盖（恢复继承 `cordis.patch.yml`）」一键重置按钮（`weave-cache-preserve-prefix-clear`），保持 `touched` 提交门控以避免无意覆写 `cordis.patch.yml` 继承值（含 [client-progress.mjs](test/client-progress.mjs) 与 [bili-migration-e2e.mjs](test/bili-migration-e2e.mjs) 热切换 E2E 回归测试）。
```

#### 缺口

- 未用实际提供方观察命中和约束保真
  **影响**：不能从保存前缀推断计费下降或完整语义等价
  **进一步探讨**：固定模型、设置和原请求对照输入、缓存命中及明确限制是否保留

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 归档、持久提交和中断如何恢复？

**研究主题**：功能与机制、工程质量与复用、依赖、兼容与流程、缺陷与关键质疑

#### 完整回答

启用归档时先保存选中历史，超过上限或写入失败会阻止替换。归档写入阶段会清理已知敏感字段，保留查找身份、原文与附件关联，不能承诺清除了所有未经识别的凭据。部分续传进入提交前还回读归档核对事件序。替换前重新检查选区快照和取消信号，发现会话并发变化即拒绝。支持的事务适配器先刷新宿主、持锁核对光标及尾部，保存校验后的备份，并持久追加替换事件和完成决定。严格模式下不支持宿主则停止；允许降级时特定条件仍可走公开会话替换，不应把该路径的恢复保障一概等同于已审查持久化适配器。冷恢复拒绝活跃写者，验证原始文件与日志后才恢复和终结生命周期。分页接续另保存已通过页和策略身份，策略不同会要求重新生成而不是在新策略下继续使用旧页。多阶段失败时需确认已经提交的跨度和待处理跨度，不能仅看一次报错便认为整个历史都未变。

#### 证据与依据

**依据 1 · 源码核查**：[lib/history.js:527-549](https://github.com/NightFrost42/dsh-compaction-weave/blob/f3b5d199b19a87d605ed4b73af840fa63cf1bb66/lib/history.js#L527-L549)

先清理敏感已知字段、上限、附件与头部校验。

<details>
<summary>查看原文（23行）</summary>

```text
  async writeSpan({ sessionId, compactionId, entries, signal, allowForeignFallback = false, files, label }) {
    try {
      signal?.throwIfAborted?.();
      entries = entries.map(entry => sanitizeArchiveEntry(entry));
      const body = entries.map((entry) => JSON.stringify(entry)).join('\n');
      const bodyBytes = Buffer.byteLength(body, 'utf8');
      if (bodyBytes > this.maxDecompressedBytes) return null;
      await mkdir(this.root, { recursive: true, mode: 0o700 });
      const dir = this.dirFor(sessionId);
      await mkdir(dir, { recursive: true, mode: 0o700 });
      const foreignFallback = allowForeignFallback === true;
      const attachments = await preserveAttachments(
        dir,
        entries,
        this.attachments,
        signal,
        foreignFallback ? { allowForeignFallback: true } : undefined,
      );
      signal?.throwIfAborted?.();
      const file = join(dir, `${safeSegment(compactionId)}${SPAN_ZSTD_EXT}`);
      // 第一行是**头部**：写清版本、条数与校验和。没有它，读的时候没法区分
      // "这个段本来就只有 3 条"和"文件被截断了"。校验和覆盖所有条目原文，
      // 用来发现"行数对得上但内容被改过"的情况。
```

</details>

**依据 2 · 源码核查**：[lib/engine/span-commit.js:1420-1457](https://github.com/NightFrost42/dsh-compaction-weave/blob/f3b5d199b19a87d605ed4b73af840fa63cf1bb66/lib/engine/span-commit.js#L1420-L1457)

归档失败拒绝，部分场景逐条回读。

<details>
<summary>查看原文（38行）</summary>

```text
  const foreignFallback = options.allowForeignFallback === true;
  const archiveEntries = policy.archiveEnabled
    ? (precomputed?.archiveEntries ??
        precomputedArchiveEntries ??
        spanEntries(session, shadowedSeqs, foreignFallback ? { allowForeignFallback: true } : undefined))
    : [];
  let archivePath = null;
  if (policy.archiveEnabled) {
    archivePath = await engine.archive.writeSpan({
      sessionId: session.id,
      compactionId,
      entries: archiveEntries,
      signal,
      ...(foreignFallback ? { allowForeignFallback: true } : {}),
    });
    if (!archivePath) {
      const error = new Error(
        'compaction: archiving the shadowed span failed; refusing to replace it on the surface',
      );
      error.code = 'ARCHIVE_FAILED';
      throw error;
    }
    onArchiveWritten?.(archivePath);
  }
  if (
    options.continuation ||
    (policy.archiveEnabled && (memorySelection?.decisions.length || precomputed?.fromSessionMemory === true))
  ) {
    try {
      const verified = await engine.archive.readSpan(session.id, compactionId);
      if (!verified.ok || verified.entries.length !== archiveEntries.length || verified.entries.some((entry, i) => entry.seq !== archiveEntries[i].seq)) {
        throw Object.assign(new Error('Source archive verification failed; original context retained.'), {
          code: 'CONTINUATION_ARCHIVE_INVALID',
        });
      }
    } catch (err) {
      if (archivePath) await cleanupUncommittedArchive(engine, session, compactionId);
      throw err;
```

</details>

**依据 3 · 源码核查**：[lib/engine/span-commit.js:1575-1633](https://github.com/NightFrost42/dsh-compaction-weave/blob/f3b5d199b19a87d605ed4b73af840fa63cf1bb66/lib/engine/span-commit.js#L1575-L1633)

快照、取消、严格模式与公开路径分流。

<details>
<summary>查看原文（59行）</summary>

```text
  await engine._journalRecord(session, compactionId, 'committing', start, end);

  if (options.continuationPending) assertPendingSource(session, options.continuationPending);
  const nodesBeforeCommit = session.surface?.nodes ?? [];
  const sliceBeforeCommit = nodesBeforeCommit.slice(startIdx, endIdx + 1);
  if (
    sliceBeforeCommit.length !== shadowedSpanSnapshot.length ||
    sliceBeforeCommit.some((seq, i) => seq !== shadowedSpanSnapshot[i])
  ) {
    throw Object.assign(new Error('compaction: the selected span changed while the summary was being generated'), {
      code: 'SPAN_CHANGED',
    });
  }

  if (signal?.aborted) {
    const cancelled = new Error('manual compaction was cancelled before the surface was replaced');
    cancelled.code = 'cancelled';
    cancelled.cause = signal.reason;
    throw cancelled;
  }
  signal?.throwIfAborted?.();

  const strictHost = Boolean(options.strictHost ?? (options.policy ?? engine.config)?.strictHostFingerprints) || Boolean(engine.requireTransactionAdapter);
  const useAtomicCommit = options.useAtomicCommit ?? (typeof session.restoreCompactionSurface !== 'function' && Boolean(engine.transactionAdapter));
  const commitProbe = useAtomicCommit && engine.transactionAdapter && typeof session.restoreCompactionSurface !== 'function'
    ? engine.transactionAdapter.probeSupport(session)
    : { ok: false };
  if (!commitProbe.ok && typeof session.restoreCompactionSurface !== 'function') {
    if (strictHost) {
      const fallbackError = new Error('Stock-host transaction adapter is unavailable; compression is refused before changing history.');
      fallbackError.code = 'RECOVERY_REQUIRED';
      throw commitProbe.error ?? fallbackError;
    }
    if (useAtomicCommit) {
      await engine._assertNoUnrecoveredAtomicJournal(session);
      engine._warnHostFallbackOnce(commitProbe.reason ?? 'stock transaction adapter unavailable');
    }
  }
  if (commitProbe.ok) {
    const staged = engine.transactionAdapter.stage(session, (shadow) => {
      const summaryEvent = engine._appendSync(shadow, 'compaction/summary', summaryPayload);
      const replacement = engine._appendSync(shadow, 'user/message', checkpointMessage, {
        surfaceOp: { op: 'replace', startSeq: start, endSeq: end },
        sourceEventSeqs: [startEvent?.seq, summaryEvent?.seq, ...shadowedSeqs].filter((seq) => typeof seq === 'number'),
      });
      const endEvent = engine._appendSync(shadow, 'compaction/end', lifecycle);
      return { summaryEvent, replacement, endEvent };
    });
    const record = (await engine.journal.pending(session.id)).find((r) => r.compactionId === compactionId);
    if (!record || record.corrupt || record.phase !== 'committing') throw new Error('durable preparation journal is missing');
    const { summaryEvent, replacement, endEvent } = await engine.transactionAdapter.commit(engine, session, record, staged, signal);
    tx.stockCommitted = true;
    tx.replaced = true;
    tx.closing = true;
    tx.closed = true;
    tx.committed = { summarized, preserved, archivePath, summaryEvent, replacement, endEvent, checkpointBlocks };
    return;
  }
  commitPublicSurfaceSync(engine, session, {
```

</details>

**依据 4 · 源码核查**：[lib/transaction.js:280-319](https://github.com/NightFrost42/dsh-compaction-weave/blob/f3b5d199b19a87d605ed4b73af840fa63cf1bb66/lib/transaction.js#L280-L319)

受审查提交的持久化顺序。

<details>
<summary>查看原文（40行）</summary>

```text
  async commit(engine, session, record, staged, signal) {
    const h = this.assertSupported(session), journal = engine.journal;
    const encoded = Buffer.from(await this.backend.encodeEventBatch(staged.events));
    await engine._flushSession(session);
    signal?.throwIfAborted();
    return h.run('weave-commit', () => {
      signal?.throwIfAborted(); this.assertSupported(session);
      if (h.state.tornTruncateTo !== undefined || h.state.recoveredTail?.length) {
        throw refuse('session has unrecovered persistence tail; retry after recovery completes');
      }
      if (session.seq !== staged.before || h.state.cursor !== staged.before || h.buffered.length) {
        throw Object.assign(
          new Error('session changed during commit preparation; retry after it is idle'),
          { code: 'SPAN_CHANGED' },
        );
      }
      const location = this.backend.locate(session.header);
      if (location?.kind !== 'jsonl') throw refuse('unsupported persistence location');
      const target = location.path, file = journal.fileFor(session.id, record.compactionId), backup = file+'.rollback', tailFile = file+'.tail';
      fs.mkdirSync(dirname(file), { recursive: true, mode: 0o700 });
      // A transaction id is unique. Existing backup material is never overwritten.
      const statBefore = fs.statSync(target);
      const copied = copySynced(target, backup); writeNew(tailFile, encoded);
      const statAfter = fs.statSync(target), backupStat = fs.statSync(backup);
      const unchanged = statBefore.size === copied.bytes && statAfter.size === copied.bytes && statBefore.mtimeMs === statAfter.mtimeMs && backupStat.size === copied.bytes;
      const before = unchanged ? copied : fileDigest(target);
      if (!unchanged && !SAME(before, fileDigest(backup))) throw refuse('backup differs from the held writer file');
      const atomic = { version: 1, beforeBytes: before.bytes, beforeHash: before.sha256, beforeEvents: staged.before, tailBytes: encoded.length, tailHash: digest(encoded) };
      let current = { ...record, sessionId: session.id, atomic, phase: 'committing' }, decided = false;
      journal.recordSync(current);
      try {
        this.checkpoint?.('before-append', { session, record: current });
        const fd = fs.openSync(target, 'a');
        try { fs.writeFileSync(fd, encoded); fs.fsyncSync(fd); } finally { fs.closeSync(fd); }
        this.checkpoint?.('after-append', { session, record: current });
        signal?.throwIfAborted();
        journal.recordSync({ ...current, phase: 'committed' });
        decided = true;
        this.checkpoint?.('after-decision', { session, record: current });
        engine.sessionState.update(session.id, state => clearBreakerState(state));
```

</details>

**依据 5 · 源码核查**：[lib/transaction.js:414-451](https://github.com/NightFrost42/dsh-compaction-weave/blob/f3b5d199b19a87d605ed4b73af840fa63cf1bb66/lib/transaction.js#L414-L451)

无活跃写者且校验恢复。

<details>
<summary>查看原文（38行）</summary>

```text
    for (const entry of this.roots.values()) for (const record of await entry.journal.pending(id)) {
      if (record.corrupt) throw refuse('corrupt recovery journal');
      if (record.atomic) atomicRecords.push({ ...entry, record: { ...record, sessionId: id } });
      else if (record.phase === 'started') startedRecords.push({ ...entry, record: { ...record, sessionId: id } });
    }
    const backend = this.backend;

    if (atomicRecords.length || startedRecords.length) {
      if (this.sessions.get(id) || backend.tracker.writers.has(id)) throw refuse('refusing disk recovery while a session/writer is live');
      backend.tracker.claimWrite(id);
      let lease;
      try {
        const selected = await backend.findLog(id, signal);
        if (!selected) throw refuse('session log is missing');
        lease = await backend.acquireLease(id, undefined, dirname(selected.currentPath));
        // The lock remains held across every check and replacement. Original open
        // acquires it again afterwards; a racing writer then causes normal refusal.
        for (const {journal, state, failureThreshold, record} of atomicRecords) {
          signal?.throwIfAborted();
          const verified = verifyFiles(selected.currentPath, record, journal);
          if (record.phase === 'committed') { await journal.clear(id, record.compactionId); continue; }
          if (verified.meta.restored !== true) {
            atomicRestore(selected.currentPath, verified.backup);
            if (fileDigest(selected.currentPath).sha256 !== verified.meta.beforeHash) throw refuse('cold recovery verification failed');
            // Persist this before the host can append end-seed/turn closers or
            // newly queued input. A second crash must not rewind those events.
            record.atomic = { ...record.atomic, restored: true };
            journal.recordSync(record);
          }
          backend.coldLogMemo?.delete(id);
          // Close the restored lifecycle BEFORE Session's constructor emits an
          // end-seed marker. Closing it afterwards makes the next disk replay fail.
          const restoredLog = await backend.readStoredLog(selected.currentPath, id, signal);
          const start = restoredLog.events.find(e => e.type === 'compaction/start' && e.data.compactionId === record.compactionId);
          const end = restoredLog.events.find(e => e.type === 'compaction/end' && e.data.compactionId === record.compactionId);
          if (!start) throw refuse('restored log has no matching compaction start');
          if (!end) {
            if (restoredLog.events.some(e => e.type === 'session/end-seed' && e.seq > start.seq)) throw refuse('restored lifecycle crosses an end-seed marker');
```

</details>

**依据 6 · 源码核查**：[lib/continuation-pending.js:45-67](https://github.com/NightFrost42/dsh-compaction-weave/blob/f3b5d199b19a87d605ed4b73af840fa63cf1bb66/lib/continuation-pending.js#L45-L67)

政策身份变化时保留历史计量并拒绝直接沿用。

<details>
<summary>查看原文（23行）</summary>

```text
export function bindContinuationProgress(store,session,id,progressKey,{manualRetry=false,requestId,allowPolicyRestart=false}={}) {
  const updated=store.update(session.id,state=>{
    const pending=state.continuationPending;
    if(pending?.id!==id)throw fail('CONTINUATION_PENDING_CHANGED','Continuation identity changed; no provider request sent.');
    const history=pending.progressHistory??[],restarts=pending.policyRestarts??[];
    if(!Array.isArray(history)||history.some(k=>typeof k!=='string'||!/^[a-f0-9]{64}$/.test(k))||!Array.isArray(restarts)||restarts.some(k=>typeof k!=='string'))throw fail('CONTINUATION_PENDING_INVALID','Invalid retained continuation policy history.');
    if(pending.progressKey&&pending.progressKey!==progressKey){
      const canRestart=allowPolicyRestart
        ? (!requestId||!restarts.includes(requestId))
        : (manualRetry&&Boolean(requestId)&&!restarts.includes(requestId));
      if(!canRestart)throw fail('CONTINUATION_PENDING_POLICY_CHANGED','Memory rules, newer instructions or summary settings changed. Old accepted pages cannot be used under this policy. They and their usage remain saved. Use a new manual /compact to regenerate under the current policy with a bounded budget; this may incur new summary fees.');
      return {...state,continuationPending:{...pending,progressKey,progressHistory:[...new Set([...history,pending.progressKey])],policyRestarts:requestId?[...restarts,requestId]:restarts}};
    }
    return {...state,continuationPending:{...pending,progressKey}};
  });
  return {priorProgressKeys:(updated.continuationPending.progressHistory??[]).filter(key=>key!==progressKey)};
}
// Called only after transaction recovery/commit establishes durable success.
export function settleContinuation(store,session) {
  const pending=readPendingContinuation(store,session);if(!pending)return false;
  const committed=session.surface.nodes.some(seq=>{
    const source=session.deriveEventMessage(session.eventAt(seq))?.source;
    return source?.kind==='compact-checkpoint'&&source.continuation?.pendingId===pending.id&&source.continuation?.pendingSourceSha256===pending.sourceSha256;
```

</details>

#### 缺口

- 没有真实日志中断或、不兼容宿主验收
  **影响**：不能判断全部异常都能无损恢复
  **进一步探讨**：在独立复制会话做取消、写失败和恢复，并核对实际日志与可见表面

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 作者评测能支持什么结论？

**研究主题**：依赖、兼容与流程、缺陷与关键质疑、效果与总成本

#### 完整回答

固定研究对象是 0.8.6。README 的主图和评测报告锚定 0.8.1，覆盖小窗和约 100K 的历史压力工况，作者维护独立评测台并披露正式样本、压力改造和内置题。长窗报告把完成率等按全样本归一，同时对账单差值和延迟只比较双方完成的同 taskId，账单总额另含失败消耗。因而“配对更低费用”只适用于该子样本，不能直接拿主榜推断所有生产任务的单件成本。0.8.6 变更说明另列版本兼容测试与诊断改动，这是作者报告而非本轮执行。当前对两份 bundle 标注的 94 项源码摘要按仓库规定独立只读复算，双方一致，为源码与入口对应提供材料，不等于运行兼容或复现实验。启用摘要可能增加调用，峰谷与总费用要看正常对话、摘要、恢复和人工回查一起的账。

#### 证据与依据

**依据 1 · 作者声明**：[README.md:25-31](https://github.com/NightFrost42/dsh-compaction-weave/blob/f3b5d199b19a87d605ed4b73af840fa63cf1bb66/README.md#L25-L31)

主图与报告标明 0.8.1 和作者评测来源。

```text
<img src="docs/benchmarks/v0.8.1-full-small-window/charts/hero-benchmark-zh.svg" alt="v0.8.1 双工况开放基准总览（极限小窗 full + 100K 大窗 long-100k）" width="920"/>

<p><sub><a href="#测试与验证">查看双工况主榜</a> · <a href="docs/benchmarks/v0.8.1-full-small-window/report.md">极限小窗报告</a> · <a href="docs/benchmarks/v0.8.1-long-100k/report.md">100K 大窗报告</a> · <a href="https://github.com/NightFrost42/agent-compaction-bench">agent-compaction-bench</a></sub></p>

</div>

> **评测库来源与零特调作弊担保（作者担保 · 欢迎来测）**：下文全部基准基于同作者 [`NightFrost42`](https://github.com/NightFrost42) 独立开源维护的 MIT 评测台 [**`https://github.com/NightFrost42/agent-compaction-bench`**](https://github.com/NightFrost42/agent-compaction-bench)（运行时原样拉取 13 项 HuggingFace / GitHub 官方公开数据集 + 2 项内置校准器）。本人以双仓库**全部开源代码与完整 Git 提交历史担保**：插件运行时、提示词、审计规则与检索逻辑中**无任何针对基准集或题目的特调、过拟合旁路或作弊行为**，全程开箱默认配置、同子进程隔离且 `--strict-window` 对齐运行、失败一律按 `0` 分计入。**热烈欢迎代码审计、随机种子盲测（`--sampling random --seed <any>`）与第三方实盘复测**，如有任何质疑或异常请随时提 [Issue](https://github.com/NightFrost42/dsh-compaction-weave/issues/new/choose)。
```

**依据 2 · 作者声明**：[docs/benchmarks/v0.8.1-long-100k/report.md:36-42](https://github.com/NightFrost42/dsh-compaction-weave/blob/f3b5d199b19a87d605ed4b73af840fa63cf1bb66/docs/benchmarks/v0.8.1-long-100k/report.md#L36-L42)

抽样与主指标、配对成本口径。

```text
## 指标口径说明 (Metrics Protocol)

- **Macro 保持率 (`Macro %`) 与统一全样本分母**: 第 3 节总榜的 `Mean Macro %`、`Mean Attempted Retention %`、`Mean Completion %` 与 `池化 Δ pp` 统一基于 `allSamples` 全样本计算（失败计 `0` 分，若基线未全量完成则保持率与 `池化 Δ pp` 对齐至基线已完成任务集），消除局部触发与幸存者偏差倒挂；`N/A (Floor)` 表示题库级裸跑基线为 `0%`；`[Low-Base]` 表示 `0 < pairedBaseAcc < 15%`。
- **双口径压缩率 (`GeoMean R` vs `累计 R`)**: `加权几何 R (×)` 为单步稳态压缩倍率（`wireBeforeInput / wireAfterCompactionInput`），作为帕累托前沿、散点图与雷达图唯一主口径；`累计 R (×)` 为整场峰值相对压缩后上下文的累计比值（配对 `uncompressed.peakWireInputTokens / wireAfterCompactionInput`），仅供跨论文对照参考。
- **总费用 (`Total USD`) 与配对费用变化 (`Cost Δ%`)**: 第 3 节总榜 `Total USD` 汇总全部非 `P0` 尝试任务的真实 API 账单（含失败/超时消耗，不隐藏崩溃账单）；第 1/3/4 节 `Cost Δ%`（与 `E2E Δ%`）严格按双方均 `completed` 的同 `taskId` 配对集合求和对比 `(sum_paired(arm) - sum_paired(base)) / sum_paired(base) × 100`。
- **题库来源与压力改造披露**: `官方原题 (Official)` = 原生公开基准（`B01, B03, B05–B14`）；`官方+压力 (Official+Stress)` = 在官方数据上叠加了长日志填充与 4 条格式约束（`B02`）；`内置合成 (Synthetic)` = 评测台自研基准（`P0` 冒烟、`B04` 多阶段代码审计）。
- **内联代理延迟 (`N/A (inline)`)**: `wireIntercept` / `wireProxy` 臂在本地代理请求路径内即时改写上下文，未单独计时时不以 `0 ms` 计入延迟优势。
```

**依据 3 · 作者声明**：[CHANGELOG.md:3-14](https://github.com/NightFrost42/dsh-compaction-weave/blob/f3b5d199b19a87d605ed4b73af840fa63cf1bb66/CHANGELOG.md#L3-L14)

0.8.6 作者记录的变更及验证。

<details>
<summary>查看原文（12行）</summary>

```text
## [0.8.6] - 2026-12-08

- **修复迁移、断点续传与失败重试路径遗漏诊断文件及补齐脱敏结构化 warn 日志与嵌套取消保护（[#54](https://github.com/NightFrost42/dsh-compaction-weave/issues/54)；[failure-diagnostics.js](lib/failure-diagnostics.js)、[shared.js](lib/engine/shared.js)、[migration.js](lib/engine/migration.js)、[resumable.js](lib/engine/resumable.js)、[parallel-fold.js](lib/engine/parallel-fold.js)、[progress-tracker.js](lib/progress-tracker.js)）**：
  - 将 `migrateBiliSession`、`resumeCompactionFor`（含 `asyncRollingWave: true` 后台波次）与 `retryCompactionFor` 统一接入 `engine.diagnostics.run(...)`，并通过 [`captureFailureDiagnostic`](lib/engine/shared.js) 实现嵌套异常仅落盘一次的去重保护，同时抑制用户取消（`ABORTED` / `cancelled` / `AbortError` / `userCancelled`）及 `busy` / `NOT_BILI_SESSION` 误记诊断；
  - 在 [`handleMigrationFailure`](lib/engine/migration.js) 与 [`handleResumeFailure`](lib/engine/resumable.js) 改为通过 [`shouldLogFailureWarning`](lib/engine/shared.js) 与 [`logStructuredFailureWarn`](lib/engine/shared.js)（底层调用 [`formatFailureWarnLog`](lib/failure-diagnostics.js)）输出含脱敏摘要、`operation`、`phase`、`diagnosticId`、HTTP 状态码与脱敏路由的紧凑结构化 warn 日志，并移除重复或暴露敏感信息的原始报错日志；
  - 加固嵌套取消信号联动：在 [`ProgressTracker`](lib/progress-tracker.js) 记录用户取消标记与回调，避免嵌套 `_runWithCancel` 或部分提交（`partialCommit`）回滚保护下外层控制器未中止或 `userCancelled` 未透传导致误写失败诊断（含 [bili-migration-e2e.mjs](test/bili-migration-e2e.mjs) 与 [w4-resume-concurrency.mjs](test/w4-resume-concurrency.mjs) 新增专项回归测试）。
- **将 `cachePreservePrefix` 接入热配置与设置页并完整保留 `cordis.patch.yml` 继承语义（[#38](https://github.com/NightFrost42/dsh-compaction-weave/issues/38) 方案 C；[settings-schema.js](lib/settings-schema.js)、[index.js](lib/index.js)、[client.js](lib/client.js)）**：
  - 在 [`STANDALONE_BOOLEAN_SPECS`](lib/settings-schema.js) 注册 `cachePreservePrefix`，使 `summary-config.json` 支持运行时热写入与 `{ cachePreservePrefix: null }` 清除覆盖并即刻生效；
  - 在 [`apply`](lib/index.js) 的 RPC 查询与保存/清除响应中透传 `inheritedPolicyConfig.cachePreservePrefix`（反映当前 `cordis.patch.yml` 继承值）；
  - 在客户端设置页 [`POLICY_SELECT_SPECS`](lib/client.js) 增加 `weave-cache-preserve-prefix` 布尔选择器、中英文说明文案与「清除前缀缓存覆盖（恢复继承 `cordis.patch.yml`）」一键重置按钮（`weave-cache-preserve-prefix-clear`），保持 `touched` 提交门控以避免无意覆写 `cordis.patch.yml` 继承值（含 [client-progress.mjs](test/client-progress.mjs) 与 [bili-migration-e2e.mjs](test/bili-migration-e2e.mjs) 热切换 E2E 回归测试）。
- **工程验证与多版本宿主基线（`npm run check` / `npm test` / `npm run test:host`）**：
  - `npm run check`（`405` 源文件 / `93` 非客户端 ESM 模块 `0` 环 DAG / bundle SHA-256 同步）、`npm test`（**`131` 套、`1,799` 项通过，0 失败**）与真实 DSH **`0.2.2-rc.5`、`0.2.3-alpha.4`** 宿主运行时 `npm run test:host`（均达成 **`140` 套、`1,934` 项通过，0 失败**；`0.2.2-rc.1` 亦已在同源码基线 `9f5d7e4` 通过 **`140` 套、`1,934` 项**）全部通过；打包与 npm / GitHub Release 分发由 [release.yml](.github/workflows/release.yml) 在 `v0.8.6` 标签自动执行校验与发布。
```

</details>

**依据 4 · 源码核查**：[scripts/build-bundles.mjs:15-41](https://github.com/NightFrost42/dsh-compaction-weave/blob/f3b5d199b19a87d605ed4b73af840fa63cf1bb66/scripts/build-bundles.mjs#L15-L41)

可独立复算的源码摘要算法。

<details>
<summary>查看原文（27行）</summary>

```text
export function listBundleSourceFiles(root = projectRoot) {
  const files = [];
  function visit(relDir) {
    const absDir = path.join(root, relDir);
    for (const entry of fs.readdirSync(absDir, { withFileTypes: true }).sort((a, b) => a.name.localeCompare(b.name))) {
      const rel = `${relDir}/${entry.name}`;
      if (entry.isDirectory()) {
        visit(rel);
      } else if (entry.isFile() && entry.name.endsWith('.js')) {
        files.push(rel);
      }
    }
  }
  visit('lib');
  return files.sort();
}

export function computeBundleSourceSha256(root = projectRoot) {
  const hash = createHash('sha256');
  for (const rel of listBundleSourceFiles(root)) {
    const normalized = fs.readFileSync(path.join(root, rel), 'utf8').replace(/\r\n/g, '\n');
    hash.update(rel);
    hash.update('\0');
    hash.update(normalized);
    hash.update('\0');
  }
  return hash.digest('hex');
```

</details>

#### 缺口

- 未复跑评测和取得使用者账单
  **影响**：无法给出当前版本普遍效果或成本
  **进一步探讨**：用同模型、窗口及同任务，对照总请求、失败和完成成本，不只比较成功子集

<a id="research-q05"></a>

<a id="detail-section-15"></a>

### Q05 · 何时值得试用，如何验证约束与耗时？

**研究主题**：采用判断、新假设与验证、效果与总成本

#### 完整回答

经常接续长 DSH 会话的人，可从独立复制的合成任务比较原生压缩和本插件。每组放一条仍有效的早期要求、近期修改要求和有定位的长输出，核对压缩后下一步是否符合要求、历史是否可读、归档、提交和恢复标识是否对应。记录同样模型和窗口的令牌、缓存、摘要和重试成本、耗时与人工纠正量。假设是先按需求整理大输出并在必要时形成受控检查点，可减少下一步忽略约束的返工。阈值估算、调用数和特殊宿主条件可能抵消收益，故实际原生方案仍应保留。如果要求反转、原话无法从归档恢复、出现不可恢复的事务或超出费用预算，就停止试用，回到原会话副本及原生引擎。备份空间、归档保护、回顾和出站数据核对也属于总成本。

#### 证据与依据

**依据 1 · 源码核查**：[lib/engine/fallback-guards.js:1392-1420](https://github.com/NightFrost42/dsh-compaction-weave/blob/f3b5d199b19a87d605ed4b73af840fa63cf1bb66/lib/engine/fallback-guards.js#L1392-L1420)

衡量分层折叠是否足够。

<details>
<summary>查看原文（29行）</summary>

```text
      const prevTokens = measurement.totalTokens;
      const rawAfterMask = await engine._measure(session);
      const afterMask = effectiveView(engine, session, rawAfterMask, agent);
      if (!afterMask) break;
      measurement = afterMask;
      engine._lastTotal.set(session, afterMask.totalTokens);
      reductionTarget = Math.min(
        spec.thresholdTokens - 1,
        Math.floor(measurement.totalTokens * (1 - (spec.policy.minimumReductionRatio ?? 0.2))),
      );
      noteDiagnosticMeasurement(measurement, { thresholdTokens: spec.thresholdTokens, targetTokens: reductionTarget });
      engine._trackUpdate(session, {
        phase: 'masking',
        overallPercent: Math.min(12, 7 + maskPass),
        maskedCount: totalMaskedCount,
        maskedTokensSaved: totalMaskedSaved,
        overallProcessedTokens: totalMaskedSaved,
        currentTokens: afterMask.totalTokens,
        targetTokens: lowWatermark,
      });
      if (afterMask.totalTokens >= prevTokens) break;
      if (measurement.totalTokens <= lowWatermark) break;
    }
    if (
      totalMaskedCount > 0 &&
      lastMasked &&
      measurement.totalTokens <= exitCeiling &&
      measurement.totalTokens < spec.messageBudgetTokens
    ) {
```

</details>

**依据 2 · 源码核查**：[lib/engine/span-commit.js:1341-1364](https://github.com/NightFrost42/dsh-compaction-weave/blob/f3b5d199b19a87d605ed4b73af840fa63cf1bb66/lib/engine/span-commit.js#L1341-L1364)

可观察的原话、约束与缩减失败。

<details>
<summary>查看原文（24行）</summary>

```text
  const userSection = validateUserMessageSection(structure.userSectionBody, preserved, {
    userSectionNumber: structure.userSectionNumber,
  });
  if (!userSection.ok) throw Object.assign(new Error(userSection.message), { code: userSection.code });

  const coverage = validateCheckpointCoverage(checkpointBlocks, preserved, { expected: preserved });
  if (!coverage.ok) throw Object.assign(new Error(coverage.message), { code: coverage.code });

  const sizeVerdict = checkCheckpointSizeReduction({
    blocks: checkpointBlocks,
    rawText: summarized.rawText,
    shadowedTokenCount,
    shadowedCanonicalBytes,
    estimateTokens: (blocks) => engine._estimateCheckpointTokens(blocks),
    localCheckpointBudgetTokens: options?.localCheckpointBudgetTokens,
  });
  if (!sizeVerdict.ok) {
    throw Object.assign(
      new Error(sizeVerdict.message),
      { code: sizeVerdict.code, ...(sizeVerdict.localTargetExceeded ? { localTargetExceeded: true } : {}) },
    );
  }
  await auditUnreusedSpan(engine, { session, shadowedSeqs, policy, compactionId, auditTrigger, options, summarized, checkpointBlocks });
  return { validatedReuse: false, checkpointBlocks };
```

</details>

**依据 3 · 源码核查**：[lib/transaction.js:421-441](https://github.com/NightFrost42/dsh-compaction-weave/blob/f3b5d199b19a87d605ed4b73af840fa63cf1bb66/lib/transaction.js#L421-L441)

人工恢复应关注持锁及已恢复日志。

<details>
<summary>查看原文（21行）</summary>

```text
    if (atomicRecords.length || startedRecords.length) {
      if (this.sessions.get(id) || backend.tracker.writers.has(id)) throw refuse('refusing disk recovery while a session/writer is live');
      backend.tracker.claimWrite(id);
      let lease;
      try {
        const selected = await backend.findLog(id, signal);
        if (!selected) throw refuse('session log is missing');
        lease = await backend.acquireLease(id, undefined, dirname(selected.currentPath));
        // The lock remains held across every check and replacement. Original open
        // acquires it again afterwards; a racing writer then causes normal refusal.
        for (const {journal, state, failureThreshold, record} of atomicRecords) {
          signal?.throwIfAborted();
          const verified = verifyFiles(selected.currentPath, record, journal);
          if (record.phase === 'committed') { await journal.clear(id, record.compactionId); continue; }
          if (verified.meta.restored !== true) {
            atomicRestore(selected.currentPath, verified.backup);
            if (fileDigest(selected.currentPath).sha256 !== verified.meta.beforeHash) throw refuse('cold recovery verification failed');
            // Persist this before the host can append end-seed/turn closers or
            // newly queued input. A second crash must not rewind those events.
            record.atomic = { ...record.atomic, restored: true };
            journal.recordSync(record);
```

</details>

#### 缺口

- 未在当前工作环境测试等价任务
  **影响**：只支持可回退的有限试用
  **进一步探讨**：记录相同完成质量、退出及真实消耗差异

[返回分类](../../views/categories/INFRASTRUCTURE.md) · [返回首页](../../../README.md)
