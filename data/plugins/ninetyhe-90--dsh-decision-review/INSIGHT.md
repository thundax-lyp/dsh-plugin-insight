# DSH Decision Review

[返回分类](../../views/categories/RESEARCH-KNOWLEDGE.md) · [返回首页](../../../README.md)

源码版本：[811a7b5](https://github.com/ninetyhe-90/dsh-decision-review/tree/811a7b5f717a8aae443159ead4641f598b6825e1)

<!-- BEGIN META -->
[![GitHub ★ 34](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=34&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/ninetyhe-90/dsh-decision-review)
<!-- END META -->

> **功能**：为 DSH 的低风险有限候选选择增加第二模型复核，可在影子模式观察或提供有阈值的建议。

> **亮点**：[Q01](#research-q01) 用结构化复核协议限制候选，并区分影子记录、弃权与建议。

> **主要限制**：[Q02](#research-q02) 复核收到主模型的初选及同一批证据，需实测锚定和净纠错。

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
  - [Q01 · 第二个模型接到的是什么？](#detail-section-11)
  - [Q02 · 影子和建议如何影响最终决定？](#detail-section-12)
  - [Q03 · 如何看到失败阶段并控制额外开销？](#detail-section-13)
  - [Q04 · 怎样对照独立复核的价值？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：有清楚真值的公开资料分类和非关键候选选择。

主模型自行决定，或人工重审候选与证据。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
|---|---|---|
| 影子运行 | 观测建议而非影响选择 | 须确认日志范围 |
| 建议输出 | 让主模型自行决定 | 原有审批保持有效 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
|---|---|---|---|
| 已批准复核服务 | 启用必要 | 处理有限事实 | 保持关闭 |
| 公开或合成样本 | 试验必要 | 人工裁定真值 | 先准备样本 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
|---|---|---|
| 采集 | 主模型先做、影子记录 | 不回传建议给主流程 |
| 验收 | 人工对照复核意见 | 只在净纠错足够时考虑建议 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
|---|---|---|---|
| 初次 | 两路模型及隔离配置 | 准备基准题 | 实际价格未知 |
| 持续 | 额外模型用量和延迟 | 校准、复核错误和保留数据 | 未测 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
|---|---|---|
| 候选建议 | 弃权及置信投影 | 真正纠错率 |

> **思考**：[Q02](#research-q02) 复核收到主模型的初选及同一批证据，需实测锚定和净纠错。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01) 用结构化复核协议限制候选，并区分影子记录、弃权与建议。

[Q02](#research-q02) 从回执区分宿主前置拒绝、执行和结果校验。

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q02](#research-q02) 复核收到主模型的初选及同一批证据，需实测锚定和净纠错。

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q04](#research-q04) 先用影子采样，比较正确改错、错误改对、弃权和耗时。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定源码支持工具和投影。外发输入、置信校准和质量收益均未实测。

- 已检查：作者 README、包清单、源码路径 README.md、cordis.patch.yml、package.json、src/decision-core.mjs、src/decision-model.mjs 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定根包 v0.2.0 的工具触发、复核请求、建议投影和诊断。用合成文本分类作示例，未调用远端。
- 下一步：批准过的数据范围、确定真值、归档建议和最终选择。

**分析版本**

- **仓库**：[ninetyhe-90/dsh-decision-review](https://github.com/ninetyhe-90/dsh-decision-review)
- **版本号**：0.2.0（[固定提交 811a7b5](https://github.com/ninetyhe-90/dsh-decision-review/tree/811a7b5f717a8aae443159ead4641f598b6825e1)）
- **版本日期**：2026-10-31（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q04](#research-q04) 验证隐去主模型初选是否减少跟随错误，并比较弃权和延迟。

批准过的数据范围、确定真值、归档建议和最终选择。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 2 | 392 | — | — | 3181 |
| .mjs | source | 2 | 1062 | 939 | 53 | — |
| .mjs | test | 2 | 1162 | 1069 | 20 | — |

</details>

**活跃度**

[![Issue 未关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/ninetyhe-90/dsh-decision-review/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=0&color=737b86&logo=github)](https://github.com/ninetyhe-90/dsh-decision-review/issues?q=is%3Aissue+created%3A2026-11-07T02%3A09%3A08.030Z..2026-12-07T02%3A09%3A08.030Z) [![近30天关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/ninetyhe-90/dsh-decision-review/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-07T02%3A09%3A08.030Z..2026-12-07T02%3A09%3A08.030Z)



统计日期：2026-12-07。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：低风险候选选择交给第二模型复核时，如何检验建议是否改善最终决定，以及额外数据与成本？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 第二个模型接到的是什么？

**研究主题**：场景与需求、功能与机制、贡献与相对优势

#### 完整回答

对于公开资料分类等低风险问题，主模型先整理少量候选和事实，再主动调用复核工具。请求发送主模型的初选、问题、证据、约束及各候选描述。复核调用虽由另一模型完成，但输入明确包含初选，可能出现锚定。与重开独立会话相比能统一候选，代价是两方依赖同一批证据。

#### 证据与依据

**依据 1 · 源码核查**：[src/decision-model.mjs:415-425](https://github.com/ninetyhe-90/dsh-decision-review/blob/811a7b5f717a8aae443159ead4641f598b6825e1/src/decision-model.mjs#L415-L425)

工具限制范围与输入。

<details>
<summary>查看原文（11行）</summary>

```text
  if (ctx.tools === undefined) throw new Error(`${name} requires the dsh tools service`)

  ctx.tools.register({
    name: toolName,
    description: [
      '在允许的低风险决策点，对主模型已经形成的有限候选和预选结论进行独立复核。',
      `入参上限：question 不超过 ${decisionLimits.question} 字符；options 提供 2 到 ${decisionLimits.options} 个候选，每个 description 不超过 ${decisionLimits.optionDescription} 字符；evidence 不超过 ${decisionLimits.evidenceItems} 条、每条 fact 不超过 ${decisionLimits.evidenceFact} 字符；constraints 不超过 ${decisionLimits.constraints} 条、每条不超过 ${decisionLimits.constraint} 字符；id 类字段不超过 ${decisionLimits.optionId} 字符。`,
      '超过上限会返回 status rejected 与结构化 reasonCode，收窄输入后重试。',
    ].join('\n'),
    // DSH 工具注册不支持 maxLength、maxItems、minimum、maximum 等 JSON Schema 关键字，
    // 故 parameters 内不得出现这些关键字；长度与数量上限统一由 decision-core 的 LIMITS 在 execute 内强制，调整上限只改那里。
```

</details>

**依据 2 · 源码核查**：[src/decision-core.mjs:322-342](https://github.com/ninetyhe-90/dsh-decision-review/blob/811a7b5f717a8aae443159ead4641f598b6825e1/src/decision-core.mjs#L322-L342)

请求具有初选、事实、约束与候选 ID。

<details>
<summary>查看原文（21行）</summary>

```text
export function buildDecisionRequest(input, config) {
  const instructions = config.systemExtra === ''
    ? BASE_INSTRUCTIONS
    : `${BASE_INSTRUCTIONS} 领域约束：${config.systemExtra}`
  return {
    state: {
      point: input.point,
      question: input.question,
      primaryChoice: input.primaryChoice,
      evidence: input.evidence.map((item) => item.fact),
      constraints: input.constraints,
    },
    model: config.model,
    questions: {
      recommendation: {
        type: 'choice',
        instructions,
        criteria: Object.fromEntries(input.options.map((option) => [option.id, option.description])),
      },
    },
  }
```

</details>

#### 缺口

- 未测试是否提高正确率。
  **影响**：无法保证第二模型会独立纠错。
  **进一步探讨**：选公开真值案例比较主模型单独和加入复核。

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 影子和建议如何影响最终决定？

**研究主题**：工程质量与复用、缺陷与关键质疑

#### 完整回答

影子模式不向主模型提供可采用建议。建议模式根据置信区间返回弃权、低置信不可采用或建议，插件不把建议信号直接写入原任务。模型自报分数和阈值得用有真值数据校准。即便建议可采用，主模型仍需结合原证据，宿主确认由原流程处理。

#### 证据与依据

**依据 1 · 源码核查**：[src/decision-core.mjs:382-423](https://github.com/ninetyhe-90/dsh-decision-review/blob/811a7b5f717a8aae443159ead4641f598b6825e1/src/decision-core.mjs#L382-L423)

投影实际模式、信心阈值和可采用状态。

<details>
<summary>查看原文（42行）</summary>

```text
export function projectDecisionResult(decision, input, rawConfig) {
  const config = validatePluginConfig(rawConfig)
  if (config.mode === 'shadow') {
    return {
      status: 'shadow',
      mode: 'shadow',
      point: input.point,
      primaryChoice: input.primaryChoice,
      adoptable: false,
    }
  }

  if (decision.confidence < config.abstainBelow) {
    return {
      status: 'abstained',
      mode: 'advisory',
      point: input.point,
      primaryChoice: input.primaryChoice,
      confidence: decision.confidence,
      risks: decision.risks,
      missingEvidence: decision.missingEvidence,
      abstain: true,
      reasonCode: 'insufficient_evidence',
      adoptable: false,
    }
  }

  const adoptable = decision.confidence >= config.minConfidence
  return {
    status: adoptable ? 'ok' : 'not_adoptable',
    mode: 'advisory',
    point: input.point,
    primaryChoice: input.primaryChoice,
    recommendation: decision.recommendation,
    confidence: decision.confidence,
    ...(decision.probabilities === undefined ? {} : { probabilities: decision.probabilities }),
    risks: decision.risks,
    missingEvidence: decision.missingEvidence,
    abstain: false,
    ...(adoptable ? {} : { reasonCode: 'low_confidence' }),
    adoptable,
  }
```

</details>

**依据 2 · 作者声明**：[README.md:144-149](https://github.com/ninetyhe-90/dsh-decision-review/blob/811a7b5f717a8aae443159ead4641f598b6825e1/README.md#L144-L149)

作者说明建议及宿主审批边界。

```text
## 安全边界

- 复核方不获得任何工具、文件、网络或审批权限。
- 权限提升、用户确认、写操作、网络目标与工具白名单不进入复核范围。
- 复核结果只是建议，不能绕过主模型的判断与宿主的确认流程。
- 日志不记录请求正文与原始错误，只记录结构化元数据。
```

#### 缺口

- 没有校准样本。
  **影响**：分值无法当作真实正确率。
  **进一步探讨**：统计弃权、改判和经人工审核的净纠错。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 如何看到失败阶段并控制额外开销？

**研究主题**：依赖、兼容与流程、效果与总成本

#### 完整回答

开启后需要复核服务和宿主工具，每次调用有独立处理耗时。工具结果监听区分执行前拒绝、执行中错误和执行后渲染/校验问题。远端会收问题与事实，故只适用允许传输的数据；日志须和实际外发分开核对。故障返回不应使用户把原任务误认为完善复核，继续以原证据处理。

#### 证据与依据

**依据 1 · 源码核查**：[src/decision-model.mjs:362-381](https://github.com/ninetyhe-90/dsh-decision-review/blob/811a7b5f717a8aae443159ead4641f598b6825e1/src/decision-model.mjs#L362-L381)

默认关闭分支和可选提示。

<details>
<summary>查看原文（20行）</summary>

```text
export function apply(ctx, rawConfig) {
  const config = validatePluginConfig(rawConfig)
  if (config.mode === 'off') return

  const logger = ctx.logger(name)
  // write / readTurnId 只供测试注入（函数无法经 YAML 配置传入），生产走 stderr 与 requestIdFile。
  const requestIdFile = typeof rawConfig?.requestIdFile === 'string' ? rawConfig.requestIdFile : ''
  const readTurnId = typeof rawConfig?.readTurnId === 'function'
    ? rawConfig.readTurnId
    : requestIdFile === '' ? () => undefined : readTurnIdFile(requestIdFile)
  if (typeof ctx.logger.exporter === 'function') {
    ctx.logger.exporter(createStderrExporter(typeof rawConfig?.write === 'function' ? rawConfig.write : writeStderr))
  }

  if (config.promptSection && ctx.systemPrompt !== undefined) {
    ctx.systemPrompt.section({
      name: 'decision:decision-review',
      order: config.promptSectionOrder,
      text: buildSectionText(config),
    })
```

</details>

**依据 2 · 源码核查**：[src/decision-model.mjs:384-411](https://github.com/ninetyhe-90/dsh-decision-review/blob/811a7b5f717a8aae443159ead4641f598b6825e1/src/decision-model.mjs#L384-L411)

对失败阶段和回执做补记。

<details>
<summary>查看原文（28行）</summary>

```text
  // callId -> 'executing'（进了 execute 但还没写复核日志）/ 'logged'（已写复核日志）。
  // DSH 不按 parameters 校验入参，但宿主的 PreToolUse 钩子、审批、guard 会在 execute 之前拒绝调用，
  // execute 抛出的非入参异常和 output 校验失败也都不经过上面的复核日志；这些失败只在 tools/result
  // 回执里可见，只靠复核日志会得到"工具失败但一行日志都没有"的空白。
  const trackedCalls = new Map()
  const trackCall = (callId, phase) => {
    if (typeof callId !== 'string') return
    trackedCalls.delete(callId)
    trackedCalls.set(callId, phase)
    if (trackedCalls.size > MAX_TRACKED_CALLS) trackedCalls.delete(trackedCalls.keys().next().value)
  }
  if (typeof ctx.on === 'function') {
    ctx.on('tools/result', (exec, result) => {
      if (exec?.name !== toolName) return
      const phase = trackedCalls.get(exec.callId)
      trackedCalls.delete(exec.callId)
      if (result?.isError !== true) return
      const errorCode = result?.error?.info?.code
      const summary = failureSummary(result)
      logger.warn('decision review tool failed %o', {
        status: 'failed',
        // before_execute：宿主在调用插件前拒绝（钩子 / 审批 / guard / 取消）；
        // execute：插件内抛出非入参异常；after_execute：复核已完成，返回值校验或渲染失败。
        stage: phase === undefined ? 'before_execute' : phase === 'executing' ? 'execute' : 'after_execute',
        ...(typeof errorCode === 'string' && ERROR_IDENT_PATTERN.test(errorCode) ? { errorCode } : {}),
        ...(summary === undefined ? {} : { summary }),
        ...callIds(exec, readTurnId),
      })
```

</details>

**依据 3 · 作者声明**：[README.md:128-141](https://github.com/ninetyhe-90/dsh-decision-review/blob/811a7b5f717a8aae443159ead4641f598b6825e1/README.md#L128-L141)

作者说明阶段日志和时间字段。

<details>
<summary>查看原文（14行）</summary>

````text
## 日志与诊断

复核事件经宿主 logger（名称 `decision-review`）输出，同时由插件注册的 exporter 逐行写到 stderr：

```text
DECISION_REVIEW {"level":"info","msg":"decision review","status":"unavailable","reasonCode":"timeout","requestId":"64d1c9b1-...","toolCallId":"call_...","latencyMs":10012,...}
```

- exporter 的 `levels` 显式声明为 `{ 'decision-review': 2, default: -1 }`：不声明时 cordis 按 INFO 阈值过滤，warn 会被丢弃；`default: -1` 保证其他插件的日志不会经这里输出。宿主未提供 `ctx.logger.exporter` 时自动跳过，其它功能不受影响。
- 成功、失败、入参被拒各写一行；字段与 logger 事件相同，不含请求内容、候选描述或凭据。
- 每次复核生成一个 W3C `traceparent` 随请求发出，日志记 `traceId`。超时时上游没有返回响应，没有 HTTP 状态可查，`traceId` 是到网关侧对账的唯一凭据。网关若回传 `x-platform-trace-id` / `x-trace-context-status`，分别记为 `platformTraceId` / `traceContextStatus`：与 `traceId` 一致且状态不为 `generated`，说明网关采纳了该 trace。
- 失败行带 `stage`：`request` 表示还没拿到响应头（连接、排队、模型推理都在这一段），`response_body` 表示已拿到响应头、正在读响应体；拿到响应头时另记 `headersMs`，超时另记 `timeoutMs`，网络层失败另记错误类名 `errorName` 与错误码 `errorCode`（如 `ECONNRESET`），不记 message。
- 入参被拒（`rejected`）带 `field`（如 `options[1].description`）与 `actualType`（如 `undefined` / `object`），只是固定字段路径与类型名；返回给主模型的文本也附上字段路径，便于修正后重试。
- DSH 不按 `parameters` 校验入参，但宿主钩子、审批、guard 会在 `execute` 之前拒绝调用，`execute` 抛出的非入参异常与返回值校验失败也不经过复核日志。插件订阅 `tools/result`，对本工具每个 `isError` 回执补写一行 warn `decision review tool failed`：`stage` 为 `before_execute` / `execute` / `after_execute`，`errorCode` 取自错误信息的 code，`summary` 是错误文本首行（去掉 `Error: ` 前缀，最多 200 字符，疑似凭据整行替换为 `[redacted]`）。
````

</details>

#### 缺口

- 未运行超时和断网。
  **影响**：无真实费用与响应时间。
  **进一步探讨**：在隔离配置核对错误分段与原流程完成状态。

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 怎样对照独立复核的价值？

**研究主题**：采用判断、新假设与验证

#### 完整回答

先对合成分类题做主模型单跑和影子复核，记录模型意见和人工真值。比较错误改对、正确改错、弃权比例、延迟和输入成本，再决定是否进入建议模式。只对经批准的低风险问题试用。若增益不足或证据包含不允许外发的内容，停用复核。可进一步验证隐去初选，是否减少跟随既有答案。

#### 证据与依据

**依据 1 · 源码核查**：[src/decision-core.mjs:328-341](https://github.com/ninetyhe-90/dsh-decision-review/blob/811a7b5f717a8aae443159ead4641f598b6825e1/src/decision-core.mjs#L328-L341)

初选已发送，因此能构造锚定对照。

<details>
<summary>查看原文（14行）</summary>

```text
      point: input.point,
      question: input.question,
      primaryChoice: input.primaryChoice,
      evidence: input.evidence.map((item) => item.fact),
      constraints: input.constraints,
    },
    model: config.model,
    questions: {
      recommendation: {
        type: 'choice',
        instructions,
        criteria: Object.fromEntries(input.options.map((option) => [option.id, option.description])),
      },
    },
```

</details>

**依据 2 · 源码核查**：[src/decision-core.mjs:382-405](https://github.com/ninetyhe-90/dsh-decision-review/blob/811a7b5f717a8aae443159ead4641f598b6825e1/src/decision-core.mjs#L382-L405)

影子与弃权边界。

<details>
<summary>查看原文（24行）</summary>

```text
export function projectDecisionResult(decision, input, rawConfig) {
  const config = validatePluginConfig(rawConfig)
  if (config.mode === 'shadow') {
    return {
      status: 'shadow',
      mode: 'shadow',
      point: input.point,
      primaryChoice: input.primaryChoice,
      adoptable: false,
    }
  }

  if (decision.confidence < config.abstainBelow) {
    return {
      status: 'abstained',
      mode: 'advisory',
      point: input.point,
      primaryChoice: input.primaryChoice,
      confidence: decision.confidence,
      risks: decision.risks,
      missingEvidence: decision.missingEvidence,
      abstain: true,
      reasonCode: 'insufficient_evidence',
      adoptable: false,
```

</details>

#### 缺口

- 没有两个模型的实测及校准曲线。
  **影响**：影响质量及测量成本不确定。
  **进一步探讨**：盲审真值并分别计正确改错、错误改对和弃权。

[返回分类](../../views/categories/RESEARCH-KNOWLEDGE.md) · [返回首页](../../../README.md)
