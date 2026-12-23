# 边做边压 Live Compact

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

源码版本：[fe2bd66](https://github.com/Tranquillitatis-Lab/dsh-live-compact/tree/fe2bd6676b541db822afed442366a5a32c9e7d0f)

<!-- BEGIN META -->
[![GitHub ★ 492](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=492&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/Tranquillitatis-Lab/dsh-live-compact) [![npm 30d 11,045](https://img.shields.io/static/v1?label=npm+30d&message=11%2C045&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-live-compact) [![最新发布 2026-12-22](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-22&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-live-compact)
<!-- END META -->

> **功能**：为 DSH 长会话提供本地上下文提取、原文备份和模型摘要。

> **亮点**：[Q02](#research-q02) 本地提取在替换上下文前复查备份和会话状态，减少用过期卡片覆盖新进展的风险。

> **主要限制**：[Q02](#research-q02) 原摘要分支在附加备份失败后仍可继续返回结果。关键日志还能从哪里找回？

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
  - [Q01 · 启用后哪些会话由新引擎处理？](#detail-section-11)
  - [Q02 · 备份或摘要失败时会直接替换原文吗？](#detail-section-12)
  - [Q03 · 本地提取是否一定更省？](#detail-section-13)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：排查长日志时，开发者想缩短旧输出，又能回查最初的报错。

保留原压缩引擎，另存完整日志供人工检索。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

|能力|主要用途|使用条件与边界|
|---|---|---|
|压缩引擎|缩短旧上下文|受接管状态限制|
|设置页|配置压缩|不能证明会话已生效|

#### 启动与依赖

|依赖或条件|是否必需|用途|缺失或不满足时|
|---|---|---|---|
|兼容的 DSH 压缩接口|是|接管预设|无法启用或退回原引擎|
|可写备份目录|需保留原文时|保存回查材料|部分路径拒绝替换|
|模型服务|原摘要需要|生成摘要|无可用结果时失败|

#### 启动步骤

|步骤|执行者与动作|成功判据或失败处理|
|---|---|---|
|准备|用户保留独立日志|确认可检索|
|加载|核对测试会话引擎|冲突则停|
|执行|观察长日志压缩|检查备份|
|验收|定位原始报错|失败则恢复原配置|

#### 成本

|阶段|现金与资源成本|人工与时间投入|已知条件与未知项|
|---|---|---|---|
|首次使用|测试副本空间未知|核实接管|耗时未测|
|持续使用|磁盘与模型支出未知|抽查保真度|依日志而异|
|失败恢复|重读用量未知|从独立档案查证|恢复时长未知|

#### 效果

|效果项|当前证据支持|尚不能确定|
|---|---|---|
|本地提取|卡片替换|整体用量变化|
|备份|按路径检查|全部历史可恢复性|

> **思考**：[Q02](#research-q02) 原摘要分支在附加备份失败后仍可继续返回结果。关键日志还能从哪里找回？

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q02](#research-q02) 本地提取在替换上下文前复查备份和会话状态，减少用过期卡片覆盖新进展的风险。

异步保存后再次检查版本，降低并发冲突；不同摘要分支的失败语义仍需分别记录。

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q02](#research-q02) 原摘要分支在附加备份失败后仍可继续返回结果。关键日志还能从哪里找回？

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q02](#research-q02) 仅在保有独立原文的测试会话中检查两类失败，不把压缩副本当唯一档案。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

已核查本地替换与摘要分支，实际恢复和节约未验证。

- 已检查：作者 README、包清单、源码路径 package.json、cordis.patch.yml、client.js、shell.js、gate.js、README.md、plan.js、index.js 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：静态检查预设、备份和摘要，未验证宿主现有会话接管与长期轮转。
- 下一步：分别模拟写入失败和空摘要，对照错误行找回率及耗时。

**分析版本**

- **仓库**：[Tranquillitatis-Lab/dsh-live-compact](https://github.com/Tranquillitatis-Lab/dsh-live-compact)
- **版本号**：1.2.1（[固定提交 fe2bd66](https://github.com/Tranquillitatis-Lab/dsh-live-compact/tree/fe2bd6676b541db822afed442366a5a32c9e7d0f)）
- **版本日期**：2026-12-22（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q03](#research-q03) 可用已知错误行检验回查成功率，把找回时间纳入压缩收益。

分别模拟写入失败和空摘要，对照错误行找回率及耗时。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .js | source | 22 | 17942 | 16287 | 892 | — |
| .md | source | 19 | 2662 | — | — | 65266 |
| .mjs | source | 1 | 72 | 59 | 8 | — |
| .mjs | test | 83 | 27862 | 25732 | 742 | — |
| .md | test | 4 | 793 | — | — | 7632 |
| .js | test | 12 | 7309 | 6424 | 482 | — |
| .mjs | example | 3 | 199 | 184 | 6 | — |

</details>

**活跃度**

[![Issue 未关闭 35](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=35&color=737b86&logo=github)](https://github.com/Tranquillitatis-Lab/dsh-live-compact/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 23](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=23&color=737b86&logo=github)](https://github.com/Tranquillitatis-Lab/dsh-live-compact/issues?q=is%3Aissue+created%3A2026-11-23T02%3A56%3A04.089Z..2026-12-23T02%3A56%3A04.089Z) [![近30天关闭 24](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=24&color=737b86&logo=github)](https://github.com/Tranquillitatis-Lab/dsh-live-compact/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-23T02%3A56%3A04.089Z..2026-12-23T02%3A56%3A04.089Z)



统计日期：2026-12-23。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：日志很长的会话能否在保留可查原文的前提下压缩上下文？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 启用后哪些会话由新引擎处理？

**研究主题**：场景与需求、依赖、兼容与流程、功能与机制

#### 完整回答

长时间查看日志的开发者要先确认实际压缩引擎。补丁开启预设接管，模块等待原压缩服务就绪，再尝试构造新引擎，预设检查还会跳过冲突或禁用项。异步初始化失败会回滚并抛错，只有部分加载失败允许退回原引擎。因此配置面板出现只能证明有设置入口，不能据此说每个既有会话都已切换。

#### 证据与依据

**依据 1 · 源码核查**：[package.json:12-15](https://github.com/Tranquillitatis-Lab/dsh-live-compact/blob/fe2bd6676b541db822afed442366a5a32c9e7d0f/package.json#L12-L15)

导出加载器。

```text
  "exports": {
    ".": "./shell.js",
    "./client": "./client.js",
    "./engine": "./index.js",
```

**依据 2 · 源码核查**：[package.json:76-87](https://github.com/Tranquillitatis-Lab/dsh-live-compact/blob/fe2bd6676b541db822afed442366a5a32c9e7d0f/package.json#L76-L87)

双端配置。

<details>
<summary>查看原文（12行）</summary>

```text
  "dsh": {
    "bundle": {
      "patch": "./cordis.patch.yml"
    },
    "client": {
      "inject": [
        "@deepseek-ai/dsh-client-ui-renderer",
        "@deepseek-ai/dsh-client-locale",
        "@deepseek-ai/dsh-client-ui-plugin-manager",
        "@deepseek-ai/dsh-client-ui-settings"
      ],
      "platform": "web"
```

</details>

**依据 3 · 源码核查**：[cordis.patch.yml:1-7](https://github.com/Tranquillitatis-Lab/dsh-live-compact/blob/fe2bd6676b541db822afed442366a5a32c9e7d0f/cordis.patch.yml#L1-L7)

预设范围。

```text
# Keep the host stock entry available until Live Compact has activated.
# takeoverPresets controls future preset loads, not existing session engines.
- insert:
    - id: compaction-spine
      name: dsh-live-compact
      config:
        takeoverPresets: true
```

**依据 4 · 源码核查**：[client.js:196-208](https://github.com/Tranquillitatis-Lab/dsh-live-compact/blob/fe2bd6676b541db822afed442366a5a32c9e7d0f/client.js#L196-L208)

配置入口。

<details>
<summary>查看原文（13行）</summary>

```text
      apply(ctx) {
        const t = ctx.locale.bind("liveCompact");
        ctx.effect(() => ctx.locale.register("liveCompact", { zh, en }), "live-compact: settings dictionary");
        const model = new SettingsFormModel(ctx.configForms.get(NS), [PRESET_FIELD, FORCE_FIELD, ...KEYS.map(name => hybridFields[name] ?? settingsNumberField(name))]);
        const store = model.bind(() => ({
          ...model.shell(),
          forceCurrentModel: model.field("forceCurrentModel"),
          takeoverPresets: model.field("takeoverPresets"),
          ...Object.fromEntries(KEYS.map((name) => [name, model.field(name)])),
        }));
        ctx.effect(() => () => model.dispose(), "live-compact: form subscription");
        ctx.effect(() => ctx.configForms.whileServed([NS], () => ctx.slots.inject("plugins.row.config", () => ctx.slots.register(
          {
```

</details>

**依据 5 · 源码核查**：[shell.js:25-29](https://github.com/Tranquillitatis-Lab/dsh-live-compact/blob/fe2bd6676b541db822afed442366a5a32c9e7d0f/shell.js#L25-L29)

动态加载引擎。

```text
  try {
    const engine = await import("./index.js");
    Engine = engine.default;
  } catch (error) {
    loadError = error instanceof Error ? error : new Error(String(error));
```

**依据 6 · 源码核查**：[shell.js:227-249](https://github.com/Tranquillitatis-Lab/dsh-live-compact/blob/fe2bd6676b541db822afed442366a5a32c9e7d0f/shell.js#L227-L249)

等待现有实例。

<details>
<summary>查看原文（23行）</summary>

```text
export default class LiveCompactEntry {
  static [ENGINE_GENERATION_KEY] = ENGINE_GENERATION;
  static inject = Stock?.inject ?? ["llm", "tokenMeter", "sessions"];
  static Config = Schema || Stock?.Config || Engine?.Config;

  constructor(ctx, config) {
    const isCurrent = activationCheck(ctx);
    const stock = configuredRootStock(ctx);
    if (stock && (stock._initTask || (stock.fiber?.state === 1 && sameCompactionRealm(ctx, stock)))) {
      // Loader mounts siblings in parallel. Wait for the configured stock
      // entry to finish publishing before choosing the owner to replace.
      return { [CORDIS_INIT]: async () => {
        try { await stock._initTask; } catch {} // The loader reports import failures.
        if (!isCurrent() || configuredRootStock(ctx) !== stock) return;
        if (sameCompactionRealm(ctx, stock)) {
          try { await stock.fiber?.await?.(); } catch {} // The loader reports activation failures.
        }
        if (!isCurrent() || configuredRootStock(ctx) !== stock) return;
        const engine = this.activate(ctx, config, isCurrent);
        return engine[CORDIS_INIT]?.();
      } };
    }
    return this.activate(ctx, config, isCurrent);
```

</details>

**依据 7 · 源码核查**：[shell.js:277-278](https://github.com/Tranquillitatis-Lab/dsh-live-compact/blob/fe2bd6676b541db822afed442366a5a32c9e7d0f/shell.js#L277-L278)

安装预设检查。

```text
        const commitGate = installPresetGate(ctx, config, { deferCommit: true });
        if (!rootStockReplacement) { commitGate?.(); return; }
```

**依据 8 · 源码核查**：[gate.js:351-358](https://github.com/Tranquillitatis-Lab/dsh-live-compact/blob/fe2bd6676b541db822afed442366a5a32c9e7d0f/gate.js#L351-L358)

冲突时退让。

```text
  const permitted = () => {
    if (!current()) return false;
    if (compactionStandDown(ctx)) {
      warnCompactionStandDown(ctx);
      return false;
    }
    const selector = enabled();
    return Array.isArray(selector) && !selector.length ? false : selector;
```

**依据 9 · 源码核查**：[shell.js:324-355](https://github.com/Tranquillitatis-Lab/dsh-live-compact/blob/fe2bd6676b541db822afed442366a5a32c9e7d0f/shell.js#L324-L355)

初始化及回退条件。

<details>
<summary>查看原文（32行）</summary>

```text
        const deferActivation = Boolean(rootStockReplacement && typeof Engine.prototype[CORDIS_INIT] === "function");
        const engine = new Engine(ctx, config, resolvedConfig, { strictActivation: true, deferActivation });
        const initialize = engine[CORDIS_INIT];
        if (typeof initialize === "function" || rootStockReplacement) {
          engine[CORDIS_INIT] = async () => {
            try {
              const dispose = typeof initialize === "function" ? await initialize.call(engine) : undefined;
              await commit(engine, deferActivation);
              return dispose;
            } catch (error) {
              rollback();
              visibleTakeover(ctx, reasonText(error));
              throw error;
            }
          };
        } else commit(engine, deferActivation);
        return engine;
      } catch (error) {
        cause = error instanceof Error ? error : new Error(String(error));
        rollback();
        skipStock = true;
      }
    }
    cause ??= new Error("spine: engine missing");
    if (previousCompaction || (constructed && ctx.fiber?.runtime)) {
      visibleTakeover(ctx, reasonText(cause));
      throw cause;
    }
    if (!skipStock && process.env.SPINE_STOCK_FAIL !== "1" && Stock) {
      try {
        visibleTakeover(ctx, `这一轮用原版压缩。${reasonText(cause)}`);
        return new Stock(ctx, engineConfig(config));
```

</details>

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 备份或摘要失败时会直接替换原文吗？

**研究主题**：贡献与相对优势、工程质量与复用、缺陷与关键质疑

#### 完整回答

必须区分两条路径。局部提取要求有效卡片，要求备份的卡片缺文件会抛错；异步保存后还检查会话序号和目录，之后才追加替换事件。相比直接截断，保留了回查线索。但无卡片请求走原摘要分支，额外备份异常被捕获后仍可请求模型，并且返回摘要不以备份成功为条件。空摘要会被拒绝。因此不能将作者关于备份失败保留原文的描述推广到所有摘要调用，也不能由此推断原始事件已删除。

#### 证据与依据

**依据 1 · 作者声明**：[README.md:3-3](https://github.com/Tranquillitatis-Lab/dsh-live-compact/blob/fe2bd6676b541db822afed442366a5a32c9e7d0f/README.md#L3-L3)

作者对备份的描述。

```text
Live Compact 是 DSH 的上下文压缩插件。它先备份原文，再在本地归档过长的工具结果、缩短旧输出，保留切点之前的缓存前缀。备份失败时保留原文。只有在阶段折叠更划算或上下文窗口紧张时，插件才提示模型整理摘要。
```

**依据 2 · 源码核查**：[plan.js:52-58](https://github.com/Tranquillitatis-Lab/dsh-live-compact/blob/fe2bd6676b541db822afed442366a5a32c9e7d0f/plan.js#L52-L58)

分支依据。

```text
export function takeLocalCut(ticket) {
  if (!ticket) return { kind: "official" };
  if (ticket.card?.ok !== true || typeof ticket.card.text !== "string" || ticket.card.text.length === 0) {
    return { kind: "refuse", reason: "spine: approved card missing; leaving the span" };
  }
  return { kind: "local", text: ticket.card.text };
}
```

**依据 3 · 源码核查**：[index.js:6005-6013](https://github.com/Tranquillitatis-Lab/dsh-live-compact/blob/fe2bd6676b541db822afed442366a5a32c9e7d0f/index.js#L6005-L6013)

拒绝无路径。

```text
  async summarize(input, agent, signal) {
    const decision = takeLocalCut(input?.liveCompact);
    const state = this.stateFor(agent);
    state.approvedCard = null;
    if (decision.kind === "refuse") throw new Error(decision.reason);
    if (decision.kind === "local") {
      const card = input?.liveCompact?.card;
      if (card?.needsBackup && !card.shadowFile) throw new Error("spine: omit refused; backup path missing");
      const protection = this.shadowProtection(state, agent.session, card?.rawPaths);
```

**依据 4 · 源码核查**：[index.js:6024-6031](https://github.com/Tranquillitatis-Lab/dsh-live-compact/blob/fe2bd6676b541db822afed442366a5a32c9e7d0f/index.js#L6024-L6031)

保存和检查。

```text
      } else {
        claimOk = await this.saveFusedRestoreAsync(input.messages, state.key, true, card?.shadowFile, protectRawPaths, undefined, rotationIO);
        if (input?.liveCompact) input.liveCompact.backupWritten = true;
      }
      if (card?.needsBackup && !existsSync(card.shadowFile)) throw new Error("spine: shadow backup was not written");
      const text = claimOk ? decision.text : withoutFullBackupClaim(decision.text, card?.shadowFile);
      const block = { type: "text", text };
      return { summary: [block], provider: "local", model: "spine-extract", rawOutput: [block] };
```

**依据 5 · 源码核查**：[index.js:3900-3917](https://github.com/Tranquillitatis-Lab/dsh-live-compact/blob/fe2bd6676b541db822afed442366a5a32c9e7d0f/index.js#L3900-L3917)

再次确认会话状态。

<details>
<summary>查看原文（18行）</summary>

```text
      const summarized = await this.summarize({
        messages,
        liveCompact,
      }, agent, signal);
      backupOwnedByCommit = liveCompact.backupWritten === true || (!destExistedBefore && Boolean(summarized));
      signal?.throwIfAborted();
      if (!hybridSettings(this.liveConfig).localCut || this.standDown?.() || (revision !== undefined && session.seq !== revision) ||
          (options.stepEndSeq !== undefined && (agent.status !== "running" ||
            agent.inbox?.nextStep?.length || agent.inbox?.nextTurn?.length))) return false;
      assertCurrentSpan(shadowedSeqs);
      if (card?.needsBackup && writtenShadowFile && !existsSync(writtenShadowFile)) return false;
      // Re-check every selected toolCallId AFTER await this.summarize() against
      // the CURRENT configured shadow root so a root switch, conflicting event,
      // or missing-file refusal during the save cancels BOTH ordinary and
      // historical cuts before appending a checkpoint.
      const configuredDirPost = sessionDir(shadowDirectory(), session.id || DEFAULT_KEY);
      if (writtenShadowFile && dirname(writtenShadowFile) !== configuredDirPost) return false;
      if ((card?.rawPaths || []).some((rawPath) => rawPath && dirname(rawPath) !== configuredDirPost)) return false;
```

</details>

**依据 6 · 源码核查**：[index.js:4084-4098](https://github.com/Tranquillitatis-Lab/dsh-live-compact/blob/fe2bd6676b541db822afed442366a5a32c9e7d0f/index.js#L4084-L4098)

追加表面替换事件。

<details>
<summary>查看原文（15行）</summary>

```text
        const startEvent = localPrune ? null : session.append("compaction/start", lifecycle);
        started = !localPrune;
        const priceEvent = localPrune ? session.append("compaction/prune", price) : session.append("compaction/summary", {
          compactionId,
          summary,
          ...rawOutput === undefined ? {} : { rawOutput },
          ...price,
          provider: summarized.provider,
          model: summarized.model,
        });
        session.append("user/message", checkpointMessage, {
          surfaceOp: { op: "replace", startSeq: chunk.start, endSeq: chunk.end },
          sourceEventSeqs: localPrune ? [priceEvent.seq, ...shadowedSeqs] : [startEvent.seq, priceEvent.seq, ...shadowedSeqs],
        });
        replaced = true;
```

</details>

**依据 7 · 源码核查**：[index.js:6069-6082](https://github.com/Tranquillitatis-Lab/dsh-live-compact/blob/fe2bd6676b541db822afed442366a5a32c9e7d0f/index.js#L6069-L6082)

备份异常后继续摘要。

<details>
<summary>查看原文（14行）</summary>

```text
      officialSaved = existsSync(officialShadowFile);
    } catch (error) {
      if (
        error?.code === "ESHADOWACCESS" ||
        error?.code === "ESHADOWCLEANUP"
      ) {
        noteShadowWarning(this.ctx?.logger, error);
      }
    }
    try {
      let officialResult;
      if (process.env.SPINE_THUNDER !== "1") {
        officialResult = await this.summarizeOfficial(input, agent, signal);
      } else {
```

</details>

**依据 8 · 源码核查**：[index.js:6108-6112](https://github.com/Tranquillitatis-Lab/dsh-live-compact/blob/fe2bd6676b541db822afed442366a5a32c9e7d0f/index.js#L6108-L6112)

记录备份与返回结果分开。

```text
      if (officialSaved && existsSync(officialShadowFile)) {
        state.lastCardPath = officialShadowFile;
        officialCompleted = true;
      }
      return officialResult;
```

**依据 9 · 源码核查**：[index.js:6163-6169](https://github.com/Tranquillitatis-Lab/dsh-live-compact/blob/fe2bd6676b541db822afed442366a5a32c9e7d0f/index.js#L6163-L6169)

空摘要拒绝。

```text
    if (!usable) {
      this.recordDecision(this.stateFor(agent), { phase: "official-summary", result: "empty" });
      this.ctx.logger?.warn?.("spine: official summarizer returned no usable summary; leaving the span untouched");
      const error = new Error("spine: official summarizer returned no usable summary");
      if (route) this.officialSummaryFailures.set(error, route);
      throw error;
    }
```

#### 缺口

- 外层宿主如何提交无备份的原摘要结果未验证。
  **影响**：无法承诺每次都能恢复原文。
  **进一步探讨**：在隔离副本分别模拟两条路径写入失败，再检查历史和当前可见上下文。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 本地提取是否一定更省？

**研究主题**：效果与总成本、新假设与验证、采用判断

#### 完整回答

本地提取直接返回卡片文本，少一次该分支的模型摘要，但备份占磁盘，遗漏信息会增加回查和重新提问。可以按回查成功率决定是否保留更多原文，用同一批含已知错误行的长日志，对照原压缩引擎与局部提取的总模型用量、备份空间和正确定位耗时。若上下文变短但漏掉关键行或总耗时上升，应保留原引擎和独立日志。

#### 证据与依据

**依据 1 · 源码核查**：[index.js:6025-6031](https://github.com/Tranquillitatis-Lab/dsh-live-compact/blob/fe2bd6676b541db822afed442366a5a32c9e7d0f/index.js#L6025-L6031)

本地返回提取结果。

```text
        claimOk = await this.saveFusedRestoreAsync(input.messages, state.key, true, card?.shadowFile, protectRawPaths, undefined, rotationIO);
        if (input?.liveCompact) input.liveCompact.backupWritten = true;
      }
      if (card?.needsBackup && !existsSync(card.shadowFile)) throw new Error("spine: shadow backup was not written");
      const text = claimOk ? decision.text : withoutFullBackupClaim(decision.text, card?.shadowFile);
      const block = { type: "text", text };
      return { summary: [block], provider: "local", model: "spine-extract", rawOutput: [block] };
```

**依据 2 · 源码核查**：[index.js:4099-4111](https://github.com/Tranquillitatis-Lab/dsh-live-compact/blob/fe2bd6676b541db822afed442366a5a32c9e7d0f/index.js#L4099-L4111)

记录上下文测量，测量本身可能失败。

<details>
<summary>查看原文（13行）</summary>

```text
        try {
          if (deterministic) {
            state?.penro?.onLocalPrune?.({
              beforeTokens: beforeSurfaceTokens, afterTokens: this.ctx.tokenMeter.measure(session).totalTokens,
              chunkStart: chunk.start, chunkEnd: chunk.end, removedTokens: chunk.tokens, summaryTokens: framedTokens,
            }, session);
          } else {
            state?.penro?.onNativeCompacted?.(session);
          }
        } catch {
          // Estimator feedback must never prevent a committed replacement from flushing.
          state?.penro?.onSurfaceChanged?.();
          this.ctx.logger?.warn?.("Live Compact could not measure the replacement");
```

</details>

#### 缺口

- 缺少同任务成本和找回率对照。
  **影响**：不能证明净节约。
  **进一步探讨**：把恢复原文的时间计入一次正确诊断。

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)
