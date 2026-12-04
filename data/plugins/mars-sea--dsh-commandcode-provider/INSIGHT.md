# dsh-commandcode-provider

[返回分类](../../views/categories/INFRASTRUCTURE.md) · [返回首页](../../../README.md)

源码版本：[81d0fdb](https://github.com/Mars-Sea/dsh-commandcode-provider/tree/81d0fdb2d130a189a1468b44fab62d2f45d64b71)

<!-- BEGIN META -->
[![GitHub ★ 497](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=497&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/Mars-Sea/dsh-commandcode-provider) [![npm 30d 13,863](https://img.shields.io/static/v1?label=npm+30d&message=13%2C863&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@mars-sea/dsh-commandcode-provider) [![最新发布 2026-12-01](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-01&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@mars-sea/dsh-commandcode-provider)
<!-- END META -->

> **功能**：为 DSH 注册 Command Code 模型供应商、流式适配及可选用量界面。

> **亮点**：流末尚未完成时还有终态判定，以避免把上下文或配额拒绝当作正常完成；本轮未将重试或配额展示当成可用性实证。见 [Q02](#research-q02)。

> **主要限制**：不能保证账单或内容保留状态。见 [Q03](#research-q03)。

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
  - [Q01 · 固定版本给已获服务授权的用户改变了什么？](#detail-section-11)
  - [Q02 · 上游失败怎样在宿主可见？](#detail-section-12)
  - [Q03 · 新目录是否降低数据保留与账单风险？](#detail-section-13)
  - [Q04 · 状态分离能否提高故障归因？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：需要在 DSH 使用已获授权模型的操作者可由宿主提供方入口选择。见 [Q01](#research-q01)。

在各自许可范围内，使用已有的官方提供方入口。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 后台 | 注册模型目录与流式适配 | 兼容 DSH 提供方与合法上游服务 |
| 界面 | 展示可选用量与模型范围 | 兼容 DSH 提供方与合法上游服务 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| 兼容 DSH 提供方与合法上游服务 | 是 | 提供固定版本的宿主环境 | 保留原流程 |
| 明确获准的上游环境或虚构数据 | 实验必需 | 核对端到端验收 | 仅查静态证据 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 准备 | 核对宿主和隔离域 | 只用获准公开样例 |
| 核对 | 核对错误语义和流终点 | 在虚构流中对照完成、截断和终态错误 |
| 退出 | 在各自许可范围内，使用已有的官方提供方入口。 | 切回已核准入口并独立核对账单和条款 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次 | 兼容 DSH 提供方与合法上游服务 | 核对模型范围和错误状态 | 工时无测量 |
| 持续 | 明确获准的上游环境或虚构数据 | 无账号账单与合规证明 | 费用和失败率未知 |
| 退出 | 保留原流程 | 切回已核准入口并独立核对账单和条款 | 恢复耗时无测量 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 后台 | 注册模型目录与流式适配 | 无账号账单与合规证明 |
| 界面 | 展示可选用量与模型范围 | 无账号账单与合规证明 |

> **思考**：不能保证账单或内容保留状态。见 [Q03](#research-q03)。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：流末尚未完成时还有终态判定，以避免把上下文或配额拒绝当作正常完成；本轮未将重试或配额展示当成可用性实证。见 [Q02](#research-q02)。

错误分类区分上游显式重试标记、终态与 HTTP 状态。不能保证账单或内容保留状态。见 [Q02](#research-q02) 与 [Q03](#research-q03)。

<a id="detail-section-5"></a>

### 1.4 主要限制

不能保证账单或内容保留状态。见 [Q03](#research-q03)。

<a id="detail-section-6"></a>

### 1.5 使用建议

已获上游模型使用许可、需要在 DSH 内排查模型可选范围和流失败的维护者，可先对照固定目录与虚构响应。相对在原提供方界面和 DSH 日志间来回确认，插件把可选模型和流结束原因带入宿主，但本地可见性和价格元数据无法证明实际授权或扣费。若可用模型、保留条款或实际计费无法核对，就停止接入验证，沿用已经核准的官方提供方入口。 见 [Q03](#research-q03) 与 [Q04](#research-q04)。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定源码支持接线与所列边界。未执行插件、真实宿主、外部账号或设备。

- 已检查：作者 README、包清单、源码路径 package.json、src/index.ts、CHANGELOG.md、src/capabilities.ts、src/provider-errors.ts、src/stream-response.ts、src/usage-wire.ts 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定提交及其组件路径。核对注册、主要调用和退路；发布可用性、实际业务效果未验证。
- 下一步：比较虚构样本中的归因一致率。

**分析版本**

- **仓库**：[Mars-Sea/dsh-commandcode-provider](https://github.com/Mars-Sea/dsh-commandcode-provider)
- **版本号**：0.19.6（[固定提交 81d0fdb](https://github.com/Mars-Sea/dsh-commandcode-provider/tree/81d0fdb2d130a189a1468b44fab62d2f45d64b71)）
- **版本日期**：2026-12-04（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

比较虚构样本中的归因一致率。见 [Q04](#research-q04)。

比较虚构样本中的归因一致率。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 32 | 7691 | — | — | 304889 |
| .mjs | source | 19 | 5169 | 3856 | 1090 | — |
| .mjs | test | 3 | 393 | 305 | 56 | — |
| .js | source | 2 | 26074 | 20998 | 5835 | — |
| .ts | source | 80 | 26203 | 15673 | 9249 | — |
| .tsx | source | 8 | 4167 | 3556 | 446 | — |
| .ts | test | 60 | 27768 | 22386 | 3648 | — |

</details>

**活跃度**

[![Issue 未关闭 7](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=7&color=737b86&logo=github)](https://github.com/Mars-Sea/dsh-commandcode-provider/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 16](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=16&color=737b86&logo=github)](https://github.com/Mars-Sea/dsh-commandcode-provider/issues?q=is%3Aissue+created%3A2026-11-04T03%3A19%3A25.364Z..2026-12-04T03%3A19%3A25.364Z) [![近30天关闭 18](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=18&color=737b86&logo=github)](https://github.com/Mars-Sea/dsh-commandcode-provider/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-04T03%3A19%3A25.364Z..2026-12-04T03%3A19%3A25.364Z)



统计日期：2026-12-04。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：固定版目录与错误状态如何影响既有获准账号的模型选择和故障判断？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 固定版本给已获服务授权的用户改变了什么？

**研究主题**：场景与需求、贡献与相对优势

#### 完整回答

需要在 DSH 使用已获授权模型的操作者可由宿主提供方入口选择。旧轮核对流和配额，本轮 0.19.6 的主要差异是更新目录、价格与上限元数据，本地目录仍不能证明账号实际可用范围。

#### 证据与依据

**依据 1 · 源码核查**：[src/index.ts:681-684](https://github.com/Mars-Sea/dsh-commandcode-provider/blob/81d0fdb2d130a189a1468b44fab62d2f45d64b71/src/index.ts#L681-L684)

注册宿主提供者及模型适配。

```text
  ctx.llm.registerConfigurableProviders([
    { provider: PROVIDER, displayName: 'Command Code', settingsNs: NS, settingsPath: [] },
  ])
  ctx.llm.registerAdapter([PROVIDER], adapter)
```

**依据 2 · 源码核查**：[CHANGELOG.md:7-23](https://github.com/Mars-Sea/dsh-commandcode-provider/blob/81d0fdb2d130a189a1468b44fab62d2f45d64b71/CHANGELOG.md#L7-L23)

说明目录变化和可见性修复。

<details>
<summary>查看原文（17行）</summary>

```text
## [0.19.6] - 2026-12-04

### Added

- Sync the model catalog with Command Code's latest online catalog (CLI stays at `command-code@1.94.0`): add `minimax/minimax-m4` (Go, 1M context, image input, 5 effort levels), `thinkingmachines/inkling-2-small` (Go, 1M context, image input, 4 effort levels), `recursive/flint-v1.1:free` (Go, free, automatic reasoning, no ZDR), `reflection/beam-contributor:free` (Go, free, 5 effort levels, no ZDR), and `subquadratic/subq-savant-1.4` (Go, 4M context, image input, 3 effort levels, no ZDR), and retire `recursive/flint-v1.0:free` from the picker while keeping its ZDR verdict. Regenerate vendored model prices (110 rows) and output token ceilings (95 rows).

## [0.19.5] - 2026-12-03

### Added

- Sync the model catalog with `command-code@1.94.0`: add `amazon/ergo-1.0` (Go, text only), `stepfun/Step-5` and `zai-org/GLM-5.4` (both GOAT with image input), list `stepfun/Step-5` as having no ZDR-capable upstream, and retire the now-hidden `stepfun/Step-5-Preview` from the picker while keeping its ZDR verdict.

### Fixed

- Move the model dropdown's search box into the menu panel (the primitive's own `search` contract) instead of the trigger area: the panel is measured from the anchor, so the input mounted after opening ended up underneath it — typed text never appeared and could not be cleared afterwards. The field now also has a clear button, an empty-state row, and resets itself once a model is picked.
- Make the custom display range's select-all / deselect-all batch actions reach the deselected end: "Deselect all" (and inverting a full selection) used to commit an empty allowlist, which *means* show-all — the checkboxes re-checked on the spot, the card fell back to "show all", and an already narrowed range silently widened to everything. "Nothing visible" is now staged as its own state and saved as an empty allowlist plus `modelVisibility` false for every catalog model, the same shape the terminal page writes.
- Pin `inclusionai/ling-3.1-flash-1019` at 262144 output tokens in `MANUAL_CEILINGS` and fix the generator's manual branch, which wrote `undefined` for a hand-recorded ceiling.
```

</details>

**依据 3 · 源码核查**：[src/capabilities.ts:154-160](https://github.com/Mars-Sea/dsh-commandcode-provider/blob/81d0fdb2d130a189a1468b44fab62d2f45d64b71/src/capabilities.ts#L154-L160)

目录更新记录。

```text
  * `?view=client` rows: +5 picker-facing ids (`minimax/minimax-m4`,
  * `thinkingmachines/inkling-2-small`, `recursive/flint-v1.1:free`,
  * `reflection/beam-contributor:free`, `subquadratic/subq-savant-1.4`, all Go)
  * and one retirement (`recursive/flint-v1.0:free`, flipped `hidden:true` and
  * replaced by v1.1 while keeping its ZDR verdict). The ZDR union goes 21 -> 24
  * (+flint-v1.1:free, +beam-contributor:free, +subq-savant-1.4 from
  * `?view=client`); subscriptions and peak pricing are unchanged.
```

#### 缺口

- 外部可用范围未测
  **影响**：目录中显示不能充当授权或价格证明
  **进一步探讨**：对照服务方许可与固定目录声明

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 上游失败怎样在宿主可见？

**研究主题**：功能与机制、工程质量与复用

#### 完整回答

错误分类区分上游显式重试标记、终态与 HTTP 状态。流末尚未完成时还有终态判定，以避免把上下文或配额拒绝当作正常完成；本轮未将重试或配额展示当成可用性实证。

#### 证据与依据

**依据 1 · 源码核查**：[src/provider-errors.ts:147-159](https://github.com/Mars-Sea/dsh-commandcode-provider/blob/81d0fdb2d130a189a1468b44fab62d2f45d64b71/src/provider-errors.ts#L147-L159)

读取上游错误与重试语义。

<details>
<summary>查看原文（13行）</summary>

```text
 * - Only then does the status/`isRetryable` pair decide.
 */
export function streamErrorToLlmError(value: unknown, fallbackMessage?: string): LlmError {
  const record = isRecord(value) ? value : undefined
  const message = record
    ? (stringValue(record.message) ?? JSON.stringify(record))
    : (stringValue(value) ?? fallbackMessage ?? 'Stream error')
  const statusCode = record === undefined
    ? undefined
    : (numberValue(record.statusCode) ?? numberValue(record.status))
  const isRetryable = record === undefined ? undefined : booleanValue(record.isRetryable)
  // Every available provider code/type/message goes to the classifiers: the
  // wording can live in any of them and both harness helpers document their
```

</details>

**依据 2 · 源码核查**：[src/provider-errors.ts:201-211](https://github.com/Mars-Sea/dsh-commandcode-provider/blob/81d0fdb2d130a189a1468b44fab62d2f45d64b71/src/provider-errors.ts#L201-L211)

判断重试信号优先级。

<details>
<summary>查看原文（11行）</summary>

```text
  // that carries "insufficient credits" (or `isRetryable: false`) cannot be
  // answered with `SERVER` and unnecessarily retried by the route policy.
  // An explicit `isRetryable: true` still wins over everything.
  const retryable = isRetryable === true
    || (isRetryable === false || terminal
      ? false
      : (statusCode !== undefined ? retryableStatus : true))
  if (!retryable) {
    return providerError(
      `Command Code stream error: ${message}`,
      'PROVIDER_STREAM_ERROR',
```

</details>

**依据 3 · 源码核查**：[src/stream-response.ts:744-770](https://github.com/Mars-Sea/dsh-commandcode-provider/blob/81d0fdb2d130a189a1468b44fab62d2f45d64b71/src/stream-response.ts#L744-L770)

清理异常流尾并保留失败状态。

<details>
<summary>查看原文（27行）</summary>

```text
      // terminal marker (quota/plan/credits), or reports a non-retryable HTTP
      // status is a hard failure, and a context-window rejection is the
      // harness's CONTEXT_WINDOW_EXCEEDED (compact and retry). Anything else
      // is a transient mid-stream drop the retry policy should repeat.
      throw streamErrorToLlmError(event.error, stringValue(event.message))
    }
  }
  return chunks
}

/**
 * Handle one OpenAI-transport (`/provider/v1/chat/completions`) SSE event.
 * Same assembler contract as {@link handleCliEvent}; tool-call fragments
 * buffer on the assembler and flush at finish.
 */
function handleOpenAIEvent(asm: BlockAssembler, event: unknown): StreamChunk[] {
  const chunks: StreamChunk[] = []
  if (!isRecord(event)) return chunks
  // The Provider API transport reports a mid-stream failure as an `error` member
  // of an SSE chunk rather than as an event type of its own; ignoring it let
  // the stream end with no finish event, so a context-window or quota rejection
  // surfaced only as a generic EMPTY_RESPONSE (which the retry policy repeats)
  // and the real cause was lost.
  if (event.error !== undefined) throw streamErrorToLlmError(event.error, stringValue(event.message))
  // Usage belongs to the event, independently of its choices or finish reason.
  // The gateway also sends tail usage with an empty delta and a null finish_reason.
  if (isRecord(event.usage)) {
```

</details>

#### 缺口

- 真实上下游错误记录缺失
  **影响**：不能推断重试结果、扣费与失败率
  **进一步探讨**：在虚构流中对照完成、截断和终态错误

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 新目录是否降低数据保留与账单风险？

**研究主题**：缺陷与关键质疑、采用判断、依赖、兼容与流程

#### 完整回答

变更记录标了不同模型的数据保留能力，额度字段无数据时不能画成零。真实用户须另向服务方核对可用条款、数据边界和支出上限，未经授权不接真实账号。

#### 证据与依据

**依据 1 · 源码核查**：[CHANGELOG.md:7-17](https://github.com/Mars-Sea/dsh-commandcode-provider/blob/81d0fdb2d130a189a1468b44fab62d2f45d64b71/CHANGELOG.md#L7-L17)

上游目录列不同保留标记。

<details>
<summary>查看原文（11行）</summary>

```text
## [0.19.6] - 2026-12-04

### Added

- Sync the model catalog with Command Code's latest online catalog (CLI stays at `command-code@1.94.0`): add `minimax/minimax-m4` (Go, 1M context, image input, 5 effort levels), `thinkingmachines/inkling-2-small` (Go, 1M context, image input, 4 effort levels), `recursive/flint-v1.1:free` (Go, free, automatic reasoning, no ZDR), `reflection/beam-contributor:free` (Go, free, 5 effort levels, no ZDR), and `subquadratic/subq-savant-1.4` (Go, 4M context, image input, 3 effort levels, no ZDR), and retire `recursive/flint-v1.0:free` from the picker while keeping its ZDR verdict. Regenerate vendored model prices (110 rows) and output token ceilings (95 rows).

## [0.19.5] - 2026-12-03

### Added

- Sync the model catalog with `command-code@1.94.0`: add `amazon/ergo-1.0` (Go, text only), `stepfun/Step-5` and `zai-org/GLM-5.4` (both GOAT with image input), list `stepfun/Step-5` as having no ZDR-capable upstream, and retire the now-hidden `stepfun/Step-5-Preview` from the picker while keeping its ZDR verdict.
```

</details>

**依据 2 · 源码核查**：[src/usage-wire.ts:64-73](https://github.com/Mars-Sea/dsh-commandcode-provider/blob/81d0fdb2d130a189a1468b44fab62d2f45d64b71/src/usage-wire.ts#L64-L73)

额度窗口缺失保持未知。

<details>
<summary>查看原文（10行）</summary>

```text
 * Parse one quota window, or undefined when the frame carries no such window.
 *
 * The distinction is load-bearing at this boundary: an ABSENT window means the
 * billing endpoint reported none (an unlimited plan), while a present block with
 * `cap: 0` means uncapped spend that was really reported. Collapsing the two
 * would draw a zeroed quota row for an account that has no such limit.
 */
function windowLimit(
  value: unknown,
  field: string,
```

</details>

**依据 3 · 源码核查**：[src/index.ts:330-335](https://github.com/Mars-Sea/dsh-commandcode-provider/blob/81d0fdb2d130a189a1468b44fab62d2f45d64b71/src/index.ts#L330-L335)

用量面板的开关边界。

```text
   * Whether the Web sidebar shows the plans & quota card
   * (`sidebar.footer.action`). Defaults to false, so an unset document mounts
   * no sidebar quota surface and no background usage poll for it; the
   * dashboard cell behind it stays registered. Read by the browser client; the
   * adapter ignores it.
   */
```

#### 缺口

- 无账号账单与合规证明
  **影响**：不能保证账单或内容保留状态
  **进一步探讨**：切回已核准入口并独立核对账单和条款

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 状态分离能否提高故障归因？

**研究主题**：新假设与验证、效果与总成本

#### 完整回答

把本地缺项、上游拒绝和流截断单独显示，用虚构状态样本对照操作员判断，记录误判和排查时间。该实验不调用上游，也不需要共享或迁移任何账号信息。

#### 证据与依据

**依据 1 · 源码核查**：[src/usage-wire.ts:64-73](https://github.com/Mars-Sea/dsh-commandcode-provider/blob/81d0fdb2d130a189a1468b44fab62d2f45d64b71/src/usage-wire.ts#L64-L73)

未上报窗口与已用尽分离。

<details>
<summary>查看原文（10行）</summary>

```text
 * Parse one quota window, or undefined when the frame carries no such window.
 *
 * The distinction is load-bearing at this boundary: an ABSENT window means the
 * billing endpoint reported none (an unlimited plan), while a present block with
 * `cap: 0` means uncapped spend that was really reported. Collapsing the two
 * would draw a zeroed quota row for an account that has no such limit.
 */
function windowLimit(
  value: unknown,
  field: string,
```

</details>

**依据 2 · 源码核查**：[src/stream-response.ts:744-770](https://github.com/Mars-Sea/dsh-commandcode-provider/blob/81d0fdb2d130a189a1468b44fab62d2f45d64b71/src/stream-response.ts#L744-L770)

异常终点可独立观察。

<details>
<summary>查看原文（27行）</summary>

```text
      // terminal marker (quota/plan/credits), or reports a non-retryable HTTP
      // status is a hard failure, and a context-window rejection is the
      // harness's CONTEXT_WINDOW_EXCEEDED (compact and retry). Anything else
      // is a transient mid-stream drop the retry policy should repeat.
      throw streamErrorToLlmError(event.error, stringValue(event.message))
    }
  }
  return chunks
}

/**
 * Handle one OpenAI-transport (`/provider/v1/chat/completions`) SSE event.
 * Same assembler contract as {@link handleCliEvent}; tool-call fragments
 * buffer on the assembler and flush at finish.
 */
function handleOpenAIEvent(asm: BlockAssembler, event: unknown): StreamChunk[] {
  const chunks: StreamChunk[] = []
  if (!isRecord(event)) return chunks
  // The Provider API transport reports a mid-stream failure as an `error` member
  // of an SSE chunk rather than as an event type of its own; ignoring it let
  // the stream end with no finish event, so a context-window or quota rejection
  // surfaced only as a generic EMPTY_RESPONSE (which the retry policy repeats)
  // and the real cause was lost.
  if (event.error !== undefined) throw streamErrorToLlmError(event.error, stringValue(event.message))
  // Usage belongs to the event, independently of its choices or finish reason.
  // The gateway also sends tail usage with an empty delta and a null finish_reason.
  if (isRecord(event.usage)) {
```

</details>

#### 缺口

- 未测操作员故障复盘
  **影响**：不能宣称排查更快
  **进一步探讨**：比较虚构样本中的归因一致率

[返回分类](../../views/categories/INFRASTRUCTURE.md) · [返回首页](../../../README.md)
