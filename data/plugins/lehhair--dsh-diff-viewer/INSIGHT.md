# DSH 差异查看器

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

源码版本：[c46f11b](https://github.com/lehhair/dsh-diff-viewer/tree/c46f11b144fff7f1191d22c391f455b3f8f650c9)

<!-- BEGIN META -->
[![GitHub ★ 24](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=24&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/lehhair/dsh-diff-viewer)
<!-- END META -->

> **功能**：插件在原工具卡片添加布局切换、上下文折叠和滚动窗口。

> **亮点**：插件在原工具卡片添加布局切换、上下文折叠和滚动窗口。 [Q01](#research-q01)

> **主要限制**：多插件优先级未实测。[Q02](#research-q02)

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
  - [Q01 · 扩展差异视图改变什么？](#detail-section-11)
  - [Q02 · 覆盖范围和宿主依赖是什么？](#detail-section-12)
  - [Q03 · 怎样检验复核质量和退出？](#detail-section-13)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：经常从 DSH Web 审阅文件修改的维护者

使用原生修改卡片或 Git diff。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 差异查看 | 布局、折叠和滚动 | 仅消费原工具结果 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| DSH Web 工具槽 | 必需 | 挂载扩展 | 回原卡片 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 对照 | 用已知普通文件变化对照 | 核对之前和之后的实际结果 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 试用 | 现有宿主资源 | 装配、复核与退出 | 未实测 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 效果 | 固定接线可核 | 独立成效未测 |

> **思考**：多插件优先级未实测。[Q02](#research-q02)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：插件在原工具卡片添加布局切换、上下文折叠和滚动窗口。 [Q01](#research-q01)

仅覆盖 write/edit 的键控工具展示位。扩展消费宿主既有差异卡，文件写入由原工具负责。窗口只挂载视区附近的行，长差异的解析与布局总开销仍需测。

<a id="detail-section-5"></a>

### 1.4 主要限制

多插件优先级未实测。[Q02](#research-q02)

<a id="detail-section-6"></a>

### 1.5 使用建议

如行号、滚动或状态与原始差异不符，就撤试用挂载并回原卡。 [Q03](#research-q03)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定源码核查。宿主与用户收益未执行。

- 已检查：作者 README、包清单、源码路径 package.json、src/client/DiffViewer.tsx、src/client/index.tsx、src/client/mutation-row.tsx 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定根组件及对应 DSH 入口。
- 下一步：对照原生卡和扩展卡，覆盖纯增、纯删和大差异，检查定位、折叠前后复制和键盘滚动。若不一致或撤回后原卡片不可见，就停止试用并用 Git 查原始差异。

**分析版本**

- **仓库**：[lehhair/dsh-diff-viewer](https://github.com/lehhair/dsh-diff-viewer)
- **版本号**：0.5.1（[固定提交 c46f11b](https://github.com/lehhair/dsh-diff-viewer/tree/c46f11b144fff7f1191d22c391f455b3f8f650c9)）
- **版本日期**：2026-10-19（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

用两种窗口宽度比对键盘和原始文件。[Q03](#research-q03)

对照原生卡和扩展卡，覆盖纯增、纯删和大差异，检查定位、折叠前后复制和键盘滚动。若不一致或撤回后原卡片不可见，就停止试用并用 Git 查原始差异。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .js | source | 2 | 13218 | 11022 | 2393 | — |
| .md | source | 1 | 111 | — | — | 2230 |
| .ts | source | 6 | 798 | 452 | 302 | — |
| .tsx | source | 3 | 1908 | 1274 | 490 | — |
| .tsx | test | 1 | 1150 | 883 | 152 | — |

</details>

**活跃度**

Issue 活跃度数据暂未获取（查询日期：2026-12-02），可前往 [GitHub Issues](https://github.com/lehhair/dsh-diff-viewer/issues) 查看。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：核对DSH 差异查看器的固定入口、可验证工作流及采用成本。

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 扩展差异视图改变什么？

**研究主题**：场景与需求、贡献与相对优势、功能与机制

#### 完整回答

纯增或纯删用统一版式，双侧内容走可选布局，长差异上下文可折叠。把修改复核保留在原会话，正确率和节时须用同一补丁比较。

#### 证据与依据

**依据 1 · 源码核查**：[src/client/DiffViewer.tsx:897-926](https://github.com/lehhair/dsh-diff-viewer/blob/c46f11b144fff7f1191d22c391f455b3f8f650c9/src/client/DiffViewer.tsx#L897-L926)

单侧和双侧布局。

<details>
<summary>查看原文（30行）</summary>

```text
function DiffBody({ before, after, offsets, wholeFile, lang, viewMode, maxLines, labels, className }: DiffBodyProps) {
  // Re-render when a lazy grammar finishes loading, so a diff that showed
  // plain text while its language's grammar imported picks up highlighting.
  const loaded = useSyncExternalStore(subscribeGrammarLoaded, grammarLoadCount, grammarLoadCount)
  const tokens = useMemo(
    () => ({ before: highlightLines(before, lang), after: highlightLines(after, lang) }),
    [before, after, lang, loaded],
  )
  const pairedLines = useMemo(() => computePairedLines(before, after, offsets), [before, after, offsets])
  const unifiedLines = useMemo(() => computeUnifiedLines(before, after, offsets), [before, after, offsets])

  // Pure addition or pure deletion: the split mode's other side is empty
  // noise, so it degrades to unified the way PiUI's DiffViewer does.
  const isAddOnly = before.trim() === ''
  const isDeleteOnly = after.trim() === ''
  const mode = isAddOnly || isDeleteOnly ? 'unified' : viewMode

  // Whether any line-number column is truthful. Anchors (driven by the host
  // half of this plugin) give the hunk's real file positions; a whole-file
  // new side numbers from 1 genuinely. A bare replacement fragment has NO
  // truthful numbering — hiding the columns beats implying file positions a
  // fragment does not carry.
  const anchored = offsets?.oldStart !== undefined || offsets?.newStart !== undefined
  const showLineNos = anchored || wholeFile === true

  if (pairedLines.length === 0) {
    return <div className={css.noChanges}>{labels.noChanges}</div>
  }

  return mode === 'split'
```

</details>

**依据 2 · 源码核查**：[src/client/DiffViewer.tsx:1067-1078](https://github.com/lehhair/dsh-diff-viewer/blob/c46f11b144fff7f1191d22c391f455b3f8f650c9/src/client/DiffViewer.tsx#L1067-L1078)

折叠上下文。

<details>
<summary>查看原文（12行）</summary>

```text
function SplitDiffBody({ pairs, tokens, oldStart, newStart, showLineNos, maxLines, labels, className }: {
  pairs: PairedLine[]
  tokens: TokenPair
  oldStart?: number | undefined
  newStart?: number | undefined
  showLineNos: boolean
  maxLines: number | undefined
  labels: DiffViewerLabels
  className?: string | undefined
}) {
  const [expanded, setExpanded] = useState<Map<number, ExpansionRegion>>(new Map())
  const displayRows = useMemo(() => collapseContextPaired(pairs, expanded), [pairs, expanded])
```

</details>

#### 缺口

- 实际寻找修改的速度未知
  **影响**：原生卡可能已满足需要
  **进一步探讨**：对照找到相同修改所需时间

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 覆盖范围和宿主依赖是什么？

**研究主题**：功能与机制、依赖、兼容与流程、工程质量与复用、缺陷与关键质疑

#### 完整回答

仅覆盖 write/edit 的键控工具展示位。扩展消费宿主既有差异卡，文件写入由原工具负责。窗口只挂载视区附近的行，长差异的解析与布局总开销仍需测。

#### 证据与依据

**依据 1 · 源码核查**：[src/client/index.tsx:46-57](https://github.com/lehhair/dsh-diff-viewer/blob/c46f11b144fff7f1191d22c391f455b3f8f650c9/src/client/index.tsx#L46-L57)

原消费入口和优先级。

<details>
<summary>查看原文（12行）</summary>

```text
export function apply(ctx: ClientContext): void {
  ctx.slots.inject('tool.call.toolview', function* () {
    for (const key of MUTATION_TOOLS) {
      yield ctx.slots.register({
        name: 'tool.call.toolview',
        key,
        locale: NS,
        priority: -1,
      }, MutationRow)
    }
  })
}
```

</details>

**依据 2 · 源码核查**：[src/client/mutation-row.tsx:365-375](https://github.com/lehhair/dsh-diff-viewer/blob/c46f11b144fff7f1191d22c391f455b3f8f650c9/src/client/mutation-row.tsx#L365-L375)

消费原差异内容。

<details>
<summary>查看原文（11行）</summary>

```text
            )}
          </>
        )}
      >
        <div className={rowCss.bodyWrap}>
          {diffBody !== null
            // No height cap: the diff card grows to its full content (the
            // windowed renderer still handles very large diffs efficiently).
            ? <DiffViewer diffs={diffBody.card.diffs} className={rowCss.diffBody} />
            : (
              <>
```

</details>

**依据 3 · 源码核查**：[src/client/DiffViewer.tsx:1034-1045](https://github.com/lehhair/dsh-diff-viewer/blob/c46f11b144fff7f1191d22c391f455b3f8f650c9/src/client/DiffViewer.tsx#L1034-L1045)

窗口渲染。

<details>
<summary>查看原文（12行）</summary>

```text
      // Capped mode: a max-height scroll container. Uncapped (the plugin's
      // takeover rows, the details panel): the content grows to its full
      // height and the viewport never scrolls — no residual sub-pixel
      // overflow scrollbar. The windowed renderer still mounts only the
      // visible rows either way.
      style={maxLines !== undefined
        ? { maxHeight: maxLines * DIFF_LINE_HEIGHT }
        : { overflow: 'visible' }}
    >
      <div className={css.spacer} style={{ height: rows * DIFF_LINE_HEIGHT }}>
        <div className={css.window} style={{ transform: `translateY(${offsetY}px)` }}>
          {children(startIndex, endIndex, registerContent, onContentScroll)}
```

</details>

#### 缺口

- 多插件优先级未实测
  **影响**：可能覆盖其他显示增强
  **进一步探讨**：核 write 和 edit 在成功、失败、撤回时的显示

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 怎样检验复核质量和退出？

**研究主题**：效果与总成本、采用判断、新假设与验证

#### 完整回答

对照原生卡和扩展卡，覆盖纯增、纯删和大差异，检查定位、折叠前后复制和键盘滚动。若不一致或撤回后原卡片不可见，就停止试用并用 Git 查原始差异。

#### 证据与依据

**依据 1 · 源码核查**：[src/client/index.tsx:41-57](https://github.com/lehhair/dsh-diff-viewer/blob/c46f11b144fff7f1191d22c391f455b3f8f650c9/src/client/index.tsx#L41-L57)

独立槽位作用域。

<details>
<summary>查看原文（17行）</summary>

```text
/**
 * Mount the DiffViewer rows into the keyed atomic Tool view slot under the
 * mutation tool keys, shadowing the shipped rows at a lower priority.
 * @param ctx - client root context.
 */
export function apply(ctx: ClientContext): void {
  ctx.slots.inject('tool.call.toolview', function* () {
    for (const key of MUTATION_TOOLS) {
      yield ctx.slots.register({
        name: 'tool.call.toolview',
        key,
        locale: NS,
        priority: -1,
      }, MutationRow)
    }
  })
}
```

</details>

**依据 2 · 源码核查**：[src/client/DiffViewer.tsx:1337-1353](https://github.com/lehhair/dsh-diff-viewer/blob/c46f11b144fff7f1191d22c391f455b3f8f650c9/src/client/DiffViewer.tsx#L1337-L1353)

复制来自差异结构。

<details>
<summary>查看原文（17行）</summary>

```text
export function copyText(diffs: DiffHunk[]): string {
  const parts: string[] = []
  for (const hunk of diffs) {
    parts.push(hunk.path)
    for (const line of contentLines(hunk.oldText ?? '')) parts.push(`- ${line}`)
    for (const line of contentLines(hunk.newText)) parts.push(`+ ${line}`)
  }
  return parts.join('\n')
}

/**
 * Split a side's text into its content lines. Empty text is zero lines (a full
 * deletion's `newText` or a create's absent `oldText` side draws nothing), and
 * a single trailing newline is a line terminator rather than an extra empty
 * line — the same terminator rule the other block primitives apply.
 * @param text - the removed or added side's text.
 * @returns the content lines, without the terminating newline.
```

</details>

#### 缺口

- 卸载与移动版布局未测
  **影响**：可能改变审查可达性
  **进一步探讨**：用两种窗口宽度比对键盘和原始文件

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)
