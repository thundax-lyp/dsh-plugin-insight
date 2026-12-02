# DSH 文件挂载与去重

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

源码版本：[41ff3c8](https://github.com/acefun29/dsh-file-mount/tree/41ff3c8a98bc02fddb17b2703094d6158d882fd9)

<!-- BEGIN META -->
[![GitHub ★ 26](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=26&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/acefun29/dsh-file-mount)
<!-- END META -->

> **功能**：插件记录已读范围，变更时重映射会话上下文。

> **亮点**：插件记录已读范围，变更时重映射会话上下文。 [Q01](#research-q01)

> **主要限制**：目标宿主和会话压缩未运行。[Q02](#research-q02)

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
  - [Q01 · 重复读文件时变化如何进入会话？](#detail-section-11)
  - [Q02 · 介入工具结果与网页显示分别是什么？](#detail-section-12)
  - [Q03 · 如何证伪漏掉修改？](#detail-section-13)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：反复在 DSH 会话读同一组源码的维护者

逐次取原 read 内容并人工辨别重复。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 增量文件挂载 | 尝试复用会话文件上下文 | 不兼容格式透传 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| 支持的宿主工具与 Web | 必需 | 接入能力 | 回原入口 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 对照 | 重复阅读并修改一行 | 核实际结果 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 试用 | 宿主已有资源 | 配置、运行和复核 | 未实测 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 用途 | 源码有对应链路 | 实际收益未测 |

> **思考**：目标宿主和会话压缩未运行。[Q02](#research-q02)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：插件记录已读范围，变更时重映射会话上下文。 [Q01](#research-q01)

首次登记、有效区段去重、范围重映射与保守透传各有固定分支。

<a id="detail-section-5"></a>

### 1.4 主要限制

目标宿主和会话压缩未运行。[Q02](#research-q02)

<a id="detail-section-6"></a>

### 1.5 使用建议

若看到过时文本或行号错位，就撤挂载并重读原文件。 [Q03](#research-q03)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定源码核查。宿主与用户收益未执行。

- 已检查：作者 README、包清单、源码路径 package.json、src/index.ts、src/diff.ts、src/client/index.ts 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定根组件及对应 DSH 入口。
- 下一步：在临时会话同文件读两次，移动或改写一行后再读。记录保留区段、行号、实际新内容与总 token。撤试用应回原 read，再核一次完整内容。

**分析版本**

- **仓库**：[acefun29/dsh-file-mount](https://github.com/acefun29/dsh-file-mount)
- **版本号**：0.9.0（[固定提交 41ff3c8](https://github.com/acefun29/dsh-file-mount/tree/41ff3c8a98bc02fddb17b2703094d6158d882fd9)）
- **版本日期**：2026-10-22（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

比未改、已改和重启后三组条件。[Q03](#research-q03)

在临时会话同文件读两次，移动或改写一行后再读。记录保留区段、行号、实际新内容与总 token。撤试用应回原 read，再核一次完整内容。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 3 | 402 | — | — | 7109 |
| .mjs | source | 2 | 377 | 296 | 47 | — |
| .ts | source | 18 | 3231 | 2240 | 800 | — |
| .tsx | source | 1 | 332 | 283 | 33 | — |
| .ts | test | 19 | 3793 | 3183 | 221 | — |
| .tsx | test | 1 | 248 | 218 | 22 | — |

</details>

**活跃度**

[![近30天新建 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=0&color=737b86&logo=github)](https://github.com/acefun29/dsh-file-mount/issues?q=is%3Aissue+created%3A2026-11-02T03%3A14%3A18.784Z..2026-12-02T03%3A14%3A18.784Z) [![近30天关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/acefun29/dsh-file-mount/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-02T03%3A14%3A18.784Z..2026-12-02T03%3A14%3A18.784Z)

暂未获取：Issue 未关闭。

统计日期：2026-12-02。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：核对DSH 文件挂载与去重的固定入口、可验证工作流及采用成本。

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 重复读文件时变化如何进入会话？

**研究主题**：场景与需求、贡献与相对优势、功能与机制

#### 完整回答

文件版本与已有挂载不符时，插件按行指纹重新映射已有区段。适合频繁读同一组文件的会话，实际 token 节省需要按工作负载实测。

#### 证据与依据

**依据 1 · 源码核查**：[src/index.ts:568-586](https://github.com/acefun29/dsh-file-mount/blob/41ff3c8a98bc02fddb17b2703094d6158d882fd9/src/index.ts#L568-L586)

版本变化进入重映射。

<details>
<summary>查看原文（19行）</summary>

```text
    if (existing.hash !== entry.hash) {
      this.clearValveCount(agent.id, absPath)
      const previous = lookup.previous
      // The cache's previous content is a usable diff base only when it is
      // exactly what the ledger last mounted.
      const baseMatches = previous !== undefined && previous.hash === existing.hash
      let baseMounted: LedgerSegment[] = []
      let stats: { added: number; removed: number; unchanged: number } | undefined
      // The line-draft diff additionally needs fingerprints on BOTH sides
      // (capped files keep none: their lineCount is 0) and the fresh read's
      // line count agreeing with the draft.
      if (baseMatches && previous.lineHashes.length > 0 && entry.lineHashes.length > 0
        && entry.lineCount === value.totalLines) {
        const oldToNew = diffLines(previous.lineHashes, entry.lineHashes)
        const remapped = remapSegments(existing.segments, oldToNew)
        if (remapped.length > 0) {
          baseMounted = remapped
          stats = diffStats(oldToNew, entry.lineCount)
        }
```

</details>

**依据 2 · 源码核查**：[src/diff.ts:125-143](https://github.com/acefun29/dsh-file-mount/blob/41ff3c8a98bc02fddb17b2703094d6158d882fd9/src/diff.ts#L125-L143)

按新旧行映射。

<details>
<summary>查看原文（19行）</summary>

```text
 * Remap mounted segments (old coordinates) through a diff into new coordinates.
 * Surviving lines keep their ranges (contiguous survivors stay contiguous);
 * changed or deleted lines drop out. Adjacent surviving runs merge and carry
 * their freshness metadata through (earliest born, max expired) and a
 * line-count-proportional token estimate.
 */
export function remapSegments(segments: readonly LedgerSegment[], oldToNew: readonly (number | undefined)[]): LedgerSegment[] {
  const out: LedgerSegment[] = []
  for (const seg of segments) {
    let i = seg.start
    while (i <= seg.end) {
      const mapped = oldToNew[i - 1]
      if (mapped === undefined) {
        i++
        continue
      }
      let end = mapped
      let j = i + 1
      while (j <= seg.end && oldToNew[j - 1] === end + 1) {
```

</details>

#### 缺口

- 节省 token 未测
  **影响**：追加标记也占上下文
  **进一步探讨**：同文件重复读和小改动分别量化

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 介入工具结果与网页显示分别是什么？

**研究主题**：功能与机制、依赖、兼容与流程、工程质量与复用、缺陷与关键质疑

#### 完整回答

首次支持的 read 保留完整原生工具结果，同时以短标记登记读取窗口。文件版本相同且有效区段覆盖整个窗口时，达到最小节省门槛后把工具正文替换成已挂载标记；小窗口直接透传，连续抑制达到阈值也会复读原文。部分重叠时只发送缺失区段，保留其原行坐标，收益估算需扣笔记、区段标题和过期重读。版本改变时只有原草稿与账本匹配才保留能映射的旧范围，缺有效依据回到整窗口。工具结果形状未知时回原生。Web 视图只是可视化账本，不能替代看实际模型上下文。

#### 证据与依据

**依据 1 · 源码核查**：[src/index.ts:1005-1018](https://github.com/acefun29/dsh-file-mount/blob/41ff3c8a98bc02fddb17b2703094d6158d882fd9/src/index.ts#L1005-L1018)

工具格式不识别的透传。

<details>
<summary>查看原文（14行）</summary>

```text
    this.compatWarned.set(agent.id, true)
    // The session-format version is read live: it stays diagnostic even when
    // the build's tested DSH baseline is outdated.
    const format = agent.session.header.version
    return {
      ...downstream,
      additionalContexts: [
        ...downstream.additionalContexts ?? [],
        createUserMessage({
          content: [{ type: 'text', text: `[file-mount] the ${tool} result shape is not recognized (DSH ${DSH_COMPAT_VERSION}, session format v${format}) — this plugin is passing ${tool} results through untouched. Update dsh-file-mount for this DSH version.` }],
          source: { kind: FILE_MOUNT_SOURCE_KIND, form: 'notice', summary: `file-mount: ${tool} shape not recognized (DSH ${DSH_COMPAT_VERSION}) — passing through` },
        }),
      ],
    }
```

</details>

**依据 2 · 源码核查**：[src/index.ts:289-298](https://github.com/acefun29/dsh-file-mount/blob/41ff3c8a98bc02fddb17b2703094d6158d882fd9/src/index.ts#L289-L298)

工具执行后入口。

<details>
<summary>查看原文（10行）</summary>

```text
    ctx.on('tools/post-execute', async (exec, result, next): Promise<PostToolDecision> => {
      const downstream = await next()
      if (!this.enabled || downstream.kind !== 'accept') return downstream
      if (exec.agent === undefined || result.isError) return downstream
      if (exec.name === 'read') return this.onReadResult(exec.agent, result, downstream)
      if (exec.name === 'write') return this.onWriteResult(exec.agent, result, downstream)
      if (exec.name === 'edit') return this.onEditResult(exec.agent, result.value, downstream)
      return downstream
    })
  }
```

</details>

**依据 3 · 源码核查**：[src/client/index.ts:35-45](https://github.com/acefun29/dsh-file-mount/blob/41ff3c8a98bc02fddb17b2703094d6158d882fd9/src/client/index.ts#L35-L45)

浏览器会话视图。

<details>
<summary>查看原文（11行）</summary>

```text
export function apply(ctx: Context): void {
  ctx.effect(() => ctx.locale.register(NS, { zh, en }), 'file-mount-ui: dictionaries')
  // Registration-time text (the tab label) reads through the bound
  // translate as a thunk, so it follows the active locale.
  const t = ctx.locale.bind(NS)
  ctx.slots.inject('conversation.view', () => ctx.slots.register({
    name: 'conversation.view',
    id: VIEW_ID,
    order: 20,
    locale: NS,
    label: () => t('view.fileMount'),
```

</details>

**依据 4 · 源码核查**：[src/index.ts:546-561](https://github.com/acefun29/dsh-file-mount/blob/41ff3c8a98bc02fddb17b2703094d6158d882fd9/src/index.ts#L546-L561)

首次读保留原生工具回复，只添加登记上下文。

<details>
<summary>查看原文（16行）</summary>

```text
    // New file: the read result IS the anchor; a head-only state message
    // carries the ledger to UI folds and resume replay.
    if (existing === undefined) {
      this.clearValveCount(agent.id, absPath)
      const head = markerHead(shown, entry.hash, [want])
      const pending = this.takePending(agent.id, absPath)
      const spentTokens = estimateTokens(head) + pending.spent
      const fresh = this.stampBornNew(agent.id, want, lines, windowStart)
      this.mount(store, agent.id, absPath, entry.hash, value.totalLines, fresh, pending.saved, spentTokens)
      return this.acceptWith(
        downstream,
        [this.contextMessage(
          head,
          this.mountSource(store, absPath, entry.hash, value.totalLines, [want], 'new', pending.saved, spentTokens),
        )],
      )
```

</details>

**依据 5 · 源码核查**：[src/index.ts:633-659](https://github.com/acefun29/dsh-file-mount/blob/41ff3c8a98bc02fddb17b2703094d6158d882fd9/src/index.ts#L633-L659)

有效范围和节省下限决定能否抑制结果。

<details>
<summary>查看原文（27行）</summary>

```text
    // Unchanged file: dedup (full coverage) or increment (missing ranges only).
    // Freshness (attention-decay plan): lazily drop expired segments BEFORE any
    // dedup decision — expired content stops deduping (the next read re-sends
    // it) and its count moves into the per-file history, which the re-mount
    // inherits. No timers: this check only runs on reads.
    let history = existing.expiredHistory
    let mounted = existing.segments
    if (this.freshnessEnabled) {
      const pruned = pruneExpired(mounted, this.contextL.get(agent.id), this.freshnessThreshold, {
        safeRatio: this.safeRatio,
        pinAfter: this.pinAfter,
        contextWindow: this.windowW(agent),
        ...this.safeTokens !== undefined ? { safeTokens: this.safeTokens } : {},
        ...this.resendBudget !== undefined ? { resendBudget: this.resendBudget } : {},
      })
      mounted = pruned.active
      history = [...history, ...pruned.history]
    }
    const missing = subtract(mounted, want)
    if (missing.length === 0) {
      // Full coverage: tiny windows pass through without counting as an
      // intercept, so they cannot trip the safety valve early.
      const savedTokens = estimateRangeTokens(lines, windowStart, [want])
      if (savedTokens < this.minSavedTokens) return downstream

      // Safety valve: the Nth consecutive real intercept (valveReads) passes
      // the native read through and refreshes in-window segments.
```

</details>

**依据 6 · 源码核查**：[src/index.ts:727-752](https://github.com/acefun29/dsh-file-mount/blob/41ff3c8a98bc02fddb17b2703094d6158d882fd9/src/index.ts#L727-L752)

完全覆盖时标记替代正文，首次及随后采用不同记账。

<details>
<summary>查看原文（26行）</summary>

```text
        const noteText = `${markerHead(shown, entry.hash, mounted)} - already mounted, saved ≈ ${savedTokens} tokens`
        const marker = renderDedupMarker(shown, entry.hash, mounted)
        // Both context additions are plugin overhead: the ledger note AND
        // the dedup marker replacing the tool result.
        const spentTokens = estimateTokens(noteText) + estimateTokens(marker)
        store.replaceSegments(absPath, mounted, history, savedTokens, spentTokens)
        const source = this.mountSource(store, absPath, entry.hash, value.totalLines, [], 'dedup', savedTokens, spentTokens)
        return this.acceptWith(
          downstream,
          [this.contextMessage(noteText, source)],
          [textBlock(marker)],
        )
      }
      // Repeated dedup: quiet. Persist pruned state and park the accounting
      // (saved window AND the marker's own cost) — it rides the next real
      // message for this file, so the host ledger and the browser fold keep
      // sharing one carrier (see takePending).
      const silentMarker = renderDedupMarker(shown, entry.hash, mounted)
      store.replaceSegments(absPath, mounted, history, 0, 0)
      const prior = this.pendingDedup.get(agent.id)!.get(absPath)!
      prior.saved += savedTokens
      prior.spent += estimateTokens(silentMarker)
      return this.acceptWith(
        downstream,
        [],
        [textBlock(silentMarker)],
```

</details>

**依据 7 · 源码核查**：[src/index.ts:755-787](https://github.com/acefun29/dsh-file-mount/blob/41ff3c8a98bc02fddb17b2703094d6158d882fd9/src/index.ts#L755-L787)

部分覆盖只补缺失区段，纳入原偏移及提示开销。

<details>
<summary>查看原文（33行）</summary>

```text
    this.clearValveCount(agent.id, absPath)
    const covered = subtract(missing, want)
    const added = missing.map((s) => formatRange(s.start, s.end)).join(', ')
    const note = `[file-mount: ${shown}] +${added} - ${missing.length === 1 ? 'range' : 'ranges'} added to context`
    const noteTokens = estimateTokens(note)
    const coveredSaved = estimateRangeTokens(lines, windowStart, covered)
    const pendingPeek = this.pendingDedup.get(agent.id)?.get(absPath)?.saved ?? 0
    // A window that is entirely new (expiry re-send, pure tail) must still
    // land in the ledger. The floor only refuses overlap-saves that do not
    // pay for the note.
    if (this.minSavedTokens > 0 && covered.length > 0 && coveredSaved + pendingPeek - noteTokens < this.minSavedTokens) return downstream
    const pending = this.takePending(agent.id, absPath)
    const savedTokens = coveredSaved + pending.saved
    const block = renderMountBlock({
      path: shown,
      hash: entry.hash,
      mounted: normalize([...mounted, ...missing]),
      windowStart,
      lines,
      missing,
    })
    const blockHead = markerHead(shown, entry.hash, normalize([...mounted, ...missing]))
    const fresh = this.stampBornRanges(agent.id, blockHead, missing, lines, windowStart)
    const inherited = inheritHistory(fresh, history)
    // Plugin overhead in this decision: the ledger note, the block head and
    // per-range headers inside the tool result, plus the body lines that are
    // expiry RE-SENDS (ranges whose expired-history entries were consumed by
    // the re-mount — the model was already sent that content once). Body
    // lines mounting genuinely new ranges are not overhead.
    const consumed = history.filter((item) => !inherited.history.includes(item))
    const reSentTokens = estimateRangeTokens(lines, windowStart, intersect(missing, consumed))
    const headerTokens = missing.reduce((n, r) => n + estimateTokens(`--- ${formatRange(r.start, r.end)} ---`), 0)
    const spentTokens = noteTokens + estimateTokens(blockHead) + headerTokens + reSentTokens + pending.spent
```

</details>

#### 缺口

- 目标宿主和会话压缩未运行
  **影响**：模型所见可能与账本分叉
  **进一步探讨**：对照工具回执和新模型输入

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 如何证伪漏掉修改？

**研究主题**：效果与总成本、采用判断、新假设与验证

#### 完整回答

在临时会话同文件读两次，移动或改写一行后再读。记录保留区段、行号、实际新内容与总 token。撤试用应回原 read，再核一次完整内容。

#### 证据与依据

**依据 1 · 源码核查**：[src/diff.ts:125-143](https://github.com/acefun29/dsh-file-mount/blob/41ff3c8a98bc02fddb17b2703094d6158d882fd9/src/diff.ts#L125-L143)

由映射核预期范围。

<details>
<summary>查看原文（19行）</summary>

```text
 * Remap mounted segments (old coordinates) through a diff into new coordinates.
 * Surviving lines keep their ranges (contiguous survivors stay contiguous);
 * changed or deleted lines drop out. Adjacent surviving runs merge and carry
 * their freshness metadata through (earliest born, max expired) and a
 * line-count-proportional token estimate.
 */
export function remapSegments(segments: readonly LedgerSegment[], oldToNew: readonly (number | undefined)[]): LedgerSegment[] {
  const out: LedgerSegment[] = []
  for (const seg of segments) {
    let i = seg.start
    while (i <= seg.end) {
      const mapped = oldToNew[i - 1]
      if (mapped === undefined) {
        i++
        continue
      }
      let end = mapped
      let j = i + 1
      while (j <= seg.end && oldToNew[j - 1] === end + 1) {
```

</details>

**依据 2 · 源码核查**：[src/index.ts:1281-1288](https://github.com/acefun29/dsh-file-mount/blob/41ff3c8a98bc02fddb17b2703094d6158d882fd9/src/index.ts#L1281-L1288)

独立服务生命周期。

```text
 * Register the file-mount service (the interception listener lives on the
 * service fiber so its lifecycle rides the plugin's disposal).
 * @param ctx - host context.
 * @param config - plugin config after Loader validation.
 */
export function apply(ctx: Context, config: Config = {}): void {
  ctx.plugin(FileMountService, config)
}
```

#### 缺口

- 长文件和重启的开销未测
  **影响**：压缩后重读可能重新消耗资源
  **进一步探讨**：比未改、已改和重启后三组条件

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)
