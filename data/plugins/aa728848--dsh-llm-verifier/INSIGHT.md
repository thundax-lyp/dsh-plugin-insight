# dsh-llm-verifier

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

源码版本：[8d027f3](https://github.com/Aa728848/dsh-llm-verifier/tree/8d027f346a4141f167dd5ef78a51bcbf09bdaa95)

<!-- BEGIN META -->
[![GitHub ★ 21](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=21&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/Aa728848/dsh-llm-verifier) [![npm 30d 6,304](https://img.shields.io/static/v1?label=npm+30d&message=6%2C304&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-llm-verifier) [![最新发布 2026-11-28](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-28&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-llm-verifier)
<!-- END META -->

> **功能**：在 DeepSeek Harness 中用独立模型比较候选、追踪进度和复核会话交付。

> **亮点**：明确不同任务阶段的判据并记录各判官评分及实际调用通道，自动门槛可把补查提示交回 Agent。[Q01](#research-q01) [Q02](#research-q02)

> **主要限制**：自动配置声明与 README 初始说明有差异，且评审材料包括会话与附件，判断依旧受证据窗和模型限制。[Q01](#research-q01) [Q03](#research-q03)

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
  - [Q01 · 什么时候使用独立评分，什么样的记录会进入评审？](#detail-section-11)
  - [Q02 · 评分为什么需要重复和通道记录？](#detail-section-12)
  - [Q03 · 何时自动停止检查会跳过、继续或要求人工？](#detail-section-13)
  - [Q04 · 辅助思考会不会和评分门槛一起启用？](#detail-section-14)
  - [Q05 · 用户如何小范围使用且复核额外调用边界？](#detail-section-15)
  - [Q06 · 把明确测试回执设为硬门槛是否能减少过早停止？](#detail-section-16)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：存在多个方案或交付证据有限的 DSH 工程任务，可以先用模型评审提供诊断线索。[Q01](#research-q01)

实际运行测试、检查差异，或让原模型自查。独立模型提供另一条意见，不能得到与实测同等级的结论。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
|---|---|---|
| 候选评审 | 比较和排序 | 判据和模型结果需复查 |
| 会话验收复核 | 截取当前证据判断交付 | 会话状态、预算和评审策略决定行为 |
| 辅助流处理 | 对满足配置的片段尝试压缩 | 独立选项，失败留原段 |

#### 启动与依赖

| 条件 | 是否必需 | 用途 | 缺失时 |
| --- | --- | --- | --- |
| DSH tools、agents、attachments、llm、connection | 必需 | 挂载入口和读证据 | 启动或能力不齐 |
| 配置的判官路线 | 评审必需 | 返回可读评分 | 评审失败或 跳过 |
| 宿主持久化 | 会话能力需要 | 读证据窗口 | 无法完整复核当前交付 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 1 | 隔离环境核对 manual 及辅助关闭 | 确认任务不会自动额外评审 |
| 2 | 用可公开材料比较有已知真值的候选 | 每项判据能对应到证据 |
| 3 | 回到测试及原件判断 | 模型失准标明失败及调用开销 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次 | 取决于判官价格 | 设置判据和材料边界 | 未核验实际市场费率 |
| 持续 | 评审、重复、辅助可增加调用 | 审读分数并定期与测试对照 | 预算无法保证有效性 |
| 失败恢复 | 已经提交请求可能收费 | 换人工或固定测试，审计结果 | 费用并未独立核对 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 可追溯模型复核 | 记录模型、通道及判据 | 评审准确率 |
| 带条件的反馈 | 跳过部分工作状态并核对序列 | 误触发及重试负担 |
| 独立辅助处理 | 按路线影响候选流段 | 真实端点兼容与成本 |

> **思考**：自动配置声明与 README 初始说明有差异，且评审材料包括会话与附件，判断依旧受证据窗和模型限制。[Q01](#research-q01) [Q03](#research-q03)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：明确不同任务阶段的判据并记录各判官评分及实际调用通道，自动门槛可把补查提示交回 Agent。[Q01](#research-q01) [Q02](#research-q02)

固定序列与同版本检查避免旧判决在已变更会话应用。评分缓存区分实际通道与真实调用，异常能保留已知账单用量。辅助流程有单独开启和恢复。

<a id="detail-section-5"></a>

### 1.4 主要限制

自动配置声明与 README 初始说明有差异，且评审材料包括会话与附件，判断依旧受证据窗和模型限制。[Q01](#research-q01) [Q03](#research-q03)

<a id="detail-section-6"></a>

### 1.5 使用建议

先手工开启单个评审模型，用公开材料核对少量同版本候选。仍以真实测试和人工判断收尾，遇到材料或费用不清暂停自动化。[Q05](#research-q05)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

源码确认宿主工具及自动流程。没有评审准确率、出境合规和实际费用的验证。

- 已检查：作者 README、包清单、源码路径 README.md、package.json、cordis.patch.yml、tsdown.config.ts、src/plugin/index.ts、src/engine/engine.ts、src/transcript/session.ts、src/config/config.ts、src/iot/controller.ts 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定源码，未跑模型、实际宿主或费用试验。没有证据表明所有流、附件或外部依赖均覆盖。
- 下一步：用已知通过与失败的候选和宿主序列变更做对照，分别检查最终门槛、数据内容与账单。

**分析版本**

- **仓库**：[Aa728848/dsh-llm-verifier](https://github.com/Aa728848/dsh-llm-verifier)
- **版本号**：0.21.1（[固定提交 8d027f3](https://github.com/Aa728848/dsh-llm-verifier/tree/8d027f346a4141f167dd5ef78a51bcbf09bdaa95)）
- **版本日期**：2026-11-28（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

把固定版本的真实测试回执和模型诊断联接可尝试减少误过，需要对照并记录新增成本。[Q06](#research-q06)

用已知通过与失败的候选和宿主序列变更做对照，分别检查最终门槛、数据内容与账单。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 103 | 5656 | — | — | 144988 |
| .mjs | source | 5 | 806 | 583 | 168 | — |
| .ts | source | 41 | 15745 | 11353 | 3431 | — |
| .tsx | source | 4 | 2745 | 2187 | 460 | — |
| .ts | test | 35 | 15047 | 12323 | 1476 | — |

</details>

**活跃度**

[![Issue 未关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/Aa728848/dsh-llm-verifier/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=0&color=737b86&logo=github)](https://github.com/Aa728848/dsh-llm-verifier/issues?q=is%3Aissue+created%3A2026-11-03T03%3A14%3A37.728Z..2026-12-03T03%3A14%3A37.728Z) [![近30天关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/Aa728848/dsh-llm-verifier/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-03T03%3A14%3A37.728Z..2026-12-03T03%3A14%3A37.728Z)



统计日期：2026-12-03。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：自动或主动模型复核能给 DSH 交付提供哪些实际证据，何时会把模型判断误当成测试验收？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 什么时候使用独立评分，什么样的记录会进入评审？

**研究主题**：场景与需求、贡献与相对优势、功能与机制

#### 完整回答

适合工程 Agent 有多个候选方案或完成状态存疑、用户希望再次检查的场景。显式 compare 将调用者给的候选及任务送去评审，可选 proposal 阶段提供方案约束、可行性和验证设计；提案胜出与实现验证不同。会话抽取以当前序列边界为窗口，包含用户、助手文本（若开启）、工具出入参和部分 dispatch，不能假定只发送独立 stdout 或真实文件 diff。相对在原模型内自问，设置允许独立评审路由和显式判据，但其结果仍由模型解释，无法替代执行或人工核验。

#### 证据与依据

**依据 1 · 作者声明**：[README.md:14-29](https://github.com/Aa728848/dsh-llm-verifier/blob/8d027f346a4141f167dd5ef78a51bcbf09bdaa95/README.md#L14-L29)

作者概述判官、证据与默认口径。

<details>
<summary>查看原文（16行）</summary>

````text
## 它做什么

- **裁判不是主模型**。判官在设置里任选 Provider 与模型，只看观测到的 stdout/stderr 与真实文件 diff，不看 Agent 的自我陈述。
- **四档能力**：两个候选做比较、多个候选择优、长任务看进度、整个会话判交付。
- **自动门控**。`smart` / `strict` 策略在 Agent 准备停止时自行判断该复核什么，不通过就 steering 让 Agent 修复，而不是指望模型主动想起工具。
- **判决可解释**。每次调用都有逐判据分数、实际走的评分通道、token 与费用，看板能回答“这次为什么没通过”。
- **数据不出你选定的判官边界**。证据先脱敏限长，只发给你选定的判官。

## 安装

```bash
dsh plugin --profile web add dsh-llm-verifier
dsh web
```

打开 **设置 → LLM Verifier**，选判官模型即可。默认只启用显式工具；需要自动门控时把调用策略切到 `smart`。
````

</details>

**依据 2 · 源码核查**：[src/plugin/index.ts:1456-1456](https://github.com/Aa728848/dsh-llm-verifier/blob/8d027f346a4141f167dd5ef78a51bcbf09bdaa95/src/plugin/index.ts#L1456-L1456)

显式工具的 proposal、评分与预算。

```text
  ctx.tools.register(defineTool({ name: 'verifier_compare', description: 'Use autonomously when exactly two substantive answers, patches, plans, or execution trajectories need an independent evidence-based comparison and the choice is consequential or uncertain. Do not use for trivial deterministic questions or when there is only one candidate. Uses the verifier model selected in DSH Settings (or the configured judge ensemble) with top-logprob A–T expectations when supported and explicit-tag fallback otherwise. Pass review_stage="proposal" when neither side has been executed yet: the default rubric then becomes goal/constraints, feasibility and verification design, and the verdict reports reviewStage and criteriaSource. A proposal win is never evidence that the task was completed.', parameters: { problem: { type: 'string', required: true }, candidate_a: { type: 'string', required: true }, candidate_b: { type: 'string', required: true }, review_stage: reviewStageParam, ...commonParams }, output: { schema: { type: 'object', additionalProperties: false, properties: { scoreA: { type: 'number', required: true }, scoreB: { type: 'number', required: true }, winner: { type: 'string', enum: ['A', 'B', 'tie'], required: true }, criteria: { type: 'array', items: criterionResultSchema, required: true }, identical: { type: 'boolean' }, reviewStage: reviewStageField, criteriaSource: criteriaSourceField, diagnostics: diagnosticsSchema, agreement: { type: 'number', required: true }, calls: { type: 'integer', required: true }, stats: { ...statsSchema, required: true }, provider: { type: 'string', required: true }, model: { type: 'string', required: true }, judges: judgesSchema } }, render: (_args, value) => renderJson(value) }, timeoutMs: entry.timeoutMs * 20, async execute(args, exec) { requireEnabled(); const agent = requireAgent(exec.agent); return record('verifier_compare', agent, async (trace) => { const { verifier, selected } = await engine(agent); const [problem, candidateA, candidateB] = explicitEvidence([args.problem, args.candidate_a, args.candidate_b], explicitItemChars(selected), explicitBudget(selected), 'compare input'); const stage = parseReviewStage(args.review_stage); const rubric = await stageRubric(stage, args.criteria); const repeats = capped(args.repeats, 2, MAX_EXPLICIT_REPEATS, 'repeats'); const planned = rubric.criteria.length * repeats * selected.judges.length; if (planned > MAX_EXPLICIT_PLANNED_CALLS) throw new Error('llm-verifier: this comparison would issue about ' + planned + ' judge calls; reduce repeats, criteria or judges'); const result = await verifier.compare({ problem, candidateA, candidateB, criteria: rubric.criteria, ...(rubric.groundTruthNote ? { groundTruthNote: rubric.groundTruthNote } : {}), repeats, reviewStage: stage, domain: rubricDomain(rubric), images: await images(args.images, exec.signal), ...(trace ? { trace } : {}) }, exec.signal); return { result: { ...result, reviewStage: stage, criteriaSource: rubric.source }, selected } }) } }))
```

**依据 3 · 源码核查**：[src/transcript/session.ts:131-159](https://github.com/Aa728848/dsh-llm-verifier/blob/8d027f346a4141f167dd5ef78a51bcbf09bdaa95/src/transcript/session.ts#L131-L159)

从序列窗提取文本、图像引用和调用现场。

<details>
<summary>查看原文（29行）</summary>

```text
export async function extractSession(agent: Agent, loadImage: (ref: Extract<ContentBlock, { type: 'image' }>['attachment']) => Promise<VerifierImage>, options: SessionExtractOptions = {}): Promise<SessionExtraction> {
  const all = sessionEvents(agent.session)
  const from = options.fromSeq ?? 0
  const to = options.toSeq ?? Number.MAX_SAFE_INTEGER
  const events = all.filter(event => event.seq >= from && event.seq <= to)
  const patterns = [...DEFAULT_REDACT_PATTERNS, ...(options.redactPatterns ?? [])]
  let problem = ''
  const trace: string[] = []
  const images: VerifierImage[] = []
  for (const rawEvent of events) {
    const event = rawEvent as unknown as { type: string; seq: number; data: any }
    if (event.type === 'user/message') {
      const sourceKind = event.data?.source?.kind as string
      if (sourceKind !== 'user' && sourceKind !== 'team-message') continue
      const text = textOf(event.data.content)
      // The window's FIRST user or team message is the task statement. `latestDirectUserSeq`
      // already treats a team-message as the task boundary, so extracting the problem only
      // from `user` left a teammate-only window with an empty problem and verifySession
      // rejected it as "no direct user task found" instead of verifying the assignment.
      if (!problem && (sourceKind === 'user' || sourceKind === 'team-message') && text.trim()) problem = text.trim()
      for (const block of event.data.content) if (block.type === 'image') images.push(await loadImage(block.attachment))
      const tag = sourceKind === 'team-message' ? 'Team Message' : 'User'
      trace.push('--- ' + tag + ' seq ' + event.seq + ' ---\n' + text)
    } else if (event.type === 'assistant/message' && options.includeAssistantText !== false) {
      trace.push('--- Assistant turn ' + event.data.turn + ' step ' + event.data.step + ' ---\n' + textOf(event.data.message.content))
    } else if (event.type === 'tool/call') {
      trace.push('--- Tool Call turn ' + event.data.turn + ' step ' + event.data.step + ' ---\n[Command] ' + event.data.name + ' ' + event.data.arguments)
    } else if (event.type === 'tool/result') {
      trace.push('--- Tool Result turn ' + event.data.turn + ' step ' + event.data.step + ' ---\n[Output] ' + textOf(event.data.message.content))
```

</details>

**依据 4 · 源码核查**：[src/transcript/session.ts:160-190](https://github.com/Aa728848/dsh-llm-verifier/blob/8d027f346a4141f167dd5ef78a51bcbf09bdaa95/src/transcript/session.ts#L160-L190)

部分派发被提取，文本脱敏和截断。

<details>
<summary>查看原文（31行）</summary>

```text
    } else if (event.type === 'tool/ptc-dispatch' || event.type === 'tool/code-dispatch') {
      const data = event.data as { name: string; arguments?: unknown; isError?: boolean; content?: readonly ContentBlock[] }
      const status = data.isError ? ' [Error]' : ''
      const args = data.arguments !== undefined ? ' ' + (typeof data.arguments === 'string' ? data.arguments : JSON.stringify(data.arguments)) : ''
      const content = Array.isArray(data.content) ? textOf(data.content) : ''
      if (Array.isArray(data.content)) {
        for (const block of data.content) {
          if (block.type === 'image') images.push(await loadImage(block.attachment))
        }
      }
      const label = event.type === 'tool/ptc-dispatch' ? 'PTC Dispatch ' : 'Code Dispatch '
      trace.push('--- ' + label + data.name + status + ' seq ' + event.seq + ' ---\n[Command] ' + data.name + args + '\n[Output] ' + content)
    } else if (event.type === 'team/message/queued') {
      const data = event.data as { message?: { senderName?: string; targetId?: string; content?: readonly ContentBlock[] } }
      const sender = data?.message?.senderName ?? 'Teammate'
      const content = Array.isArray(data?.message?.content) ? textOf(data.message!.content) : ''
      trace.push('--- Team Message Queued from ' + sender + ' seq ' + event.seq + ' ---\n' + content)
    }
  }
  const raw = redactText(trace.join('\n\n'), patterns)
  const maxChars = options.maxChars ?? 200000
  if (!Number.isSafeInteger(maxChars) || maxChars < 1) throw new Error('llm-verifier: extractSession maxChars must be a positive integer')
  const omittedCharacters = Math.max(0, raw.length - maxChars)
  // The truncation notice is part of the returned value, so it has to fit inside the
  // same budget: callers treat maxChars as a hard cap (see sanitizeVerifierText). The
  // newest trace text is what the judge needs, so the head is what gets dropped.
  const notice = '[Earlier trace truncated: ' + omittedCharacters + ' characters omitted]\n'
  const bounded = omittedCharacters === 0
    ? raw
    : notice.length >= maxChars ? raw.slice(-maxChars) : notice + raw.slice(-(maxChars - notice.length))
  return { problem: redactText(problem, patterns), trace: bounded, images, sessionId: String(agent.id), fromSeq: events[0]?.seq ?? from, toSeq: events.at(-1)?.seq ?? from, omittedCharacters }
```

</details>

#### 缺口

- 未用同任务检查模型判决正确率
  **影响**：无法判断较自评是否更准
  **进一步探讨**：建立已知通过、未完成和证据不足样例做盲评。

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 评分为什么需要重复和通道记录？

**研究主题**：功能与机制、工程质量与复用、缺陷与关键质疑

#### 完整回答

判断按判据、重复次数、判官清单形成评审请求。奇数轮交换候选左右并映射回答及定位回原索引，减弱顺序偏差但不衡量模型偏见。单次请求得到可用分数后缓存键按实际通道记录，调用若退到显式标签不会错记成 top-logprobs。缓存命中不生成新调用痕迹；返回已计费但无法解析分数时会保留用量。多个判官使用相同材料做判断，结果一致并不能构成真实性证明。限制更大判据数与重复数可降低潜在调用成本，真实费率须从当前模型核对。

#### 证据与依据

**依据 1 · 源码核查**：[src/engine/engine.ts:353-384](https://github.com/Aa728848/dsh-llm-verifier/blob/8d027f346a4141f167dd5ef78a51bcbf09bdaa95/src/engine/engine.ts#L353-L384)

实际通道绑定、调用/解析和失败用量。

<details>
<summary>查看原文（32行）</summary>

```text
  private async scoreOne(client: VerifierClientConfig, options: CompareOptions, candidateA: string, candidateB: string, criterion: Criterion, repeat: number, signal?: AbortSignal): Promise<{ scores: readonly [number, number]; usage: UsageStats; scoringMode: 'top-logprobs' | 'explicit-tag'; hit: boolean; channelFallback: boolean; diagnostics: Diagnostic[] }> {
    const ground = options.groundTruthNote ?? DEFAULT_GROUND_TRUTH_NOTE
    const prompt = buildPairwisePrompt(options.problem, candidateA, candidateB, criterion, ground, this.framing(options))
    const imageKey = options.images?.map(image => stableHash([image.mediaType, Buffer.from(image.data).toString('base64')]))
    // Cache identity pins the scoring channel, but the channel is only predictable
    // before the call when the capability cache already knows the answer. Lookups use
    // the predicted channel while entries are always stored under the ACTUAL
    // completion mode, so a first-call downgrade lands under explicit-tag keys and is
    // found by later explicit-tag calls instead of being misread as a top-logprobs
    // expectation. The channel stays OUT of the in-flight dedup key below.
    const identity = { version: 7, provider: client.provider, model: client.model, effort: client.reasoningEffort, maxTokens: client.maxTokens, temperature: client.temperature, repeat, promptHash: stableHash(prompt), imageKey }
    const keyForMode = (scoringMode: ScoringMode) => stableHash({ ...identity, scoringMode })
    // Captured out of band: a fallback describes the REQUEST, not the score, so it must not
    // enter the cached value (a cache hit later must not claim a downgrade that never happened).
    let fellBack = false
    const create = async () => {
      const completion = await callVerifier(client, prompt, signal, options.images)
      try {
        const scoreA = extractScore(completion, '<score_A>')
        const scoreB = extractScore(completion, '<score_B>')
        fellBack = completion.channelFallback === true
        // Traced here, not in scoreOne(): a cache hit or a merged in-flight call makes no
        // model call, and a snapshot that showed one anyway would be a fabrication.
        options.trace?.({ label: (options.traceLabelPrefix ?? '') + criterion.name + ' repeat ' + (repeat + 1), channel: completion.scoringMode, prompt, output: completion.text, score: scoreA })
        // Parsed against exactly what this prompt offered; anything unverifiable is dropped.
        const diagnostics = parseDiagnostics(completion.text, { criteria: [criterion.name, criterion.id], evidence: PAIRWISE_EVIDENCE })
        return { scoreA, scoreB, usage: completion.usage, scoringMode: completion.scoringMode, diagnostics, createdAt: Date.now() }
      } catch (error) {
        // The response came back and was billed, but carried no usable score. Keep its usage
        // on the error so the failed row reports known requests and tokens, not zero.
        attachBilled(error, completion.usage)
        throw error
```

</details>

**依据 2 · 源码核查**：[src/engine/engine.ts:458-478](https://github.com/Aa728848/dsh-llm-verifier/blob/8d027f346a4141f167dd5ef78a51bcbf09bdaa95/src/engine/engine.ts#L458-L478)

重复次数与调换顺序准备。

<details>
<summary>查看原文（21行）</summary>

```text
    // rubric; an explicit `criteria` always wins and is used verbatim.
    const criteria = options.criteria?.length ? options.criteria : options.reviewStage === 'proposal' ? PROPOSAL_CRITERIA : DEFAULT_CRITERIA
    if (options.candidateA === options.candidateB) return this.informationalTie(criteria)
    const repeats = options.repeats ?? 2
    const jobs = criteria.flatMap(criterion => Array.from({ length: repeats }, (_, repeat) => ({ criterion, repeat })))
    // Prefix warm-up: one job per DISTINCT prompt prefix runs first, then the rest fan out.
    // Only the A/B slot order changes the prompt prefix (the criterion sits at the tail, see
    // core.buildPairwisePrompt) and odd repeats swap the slots, so each orientation needs its own
    // warm call: warming a single job left every swapped-slot call cold, which is where half the
    // input tokens of a session acceptance went. The warm jobs are calls that had to happen anyway.
    const warm: typeof jobs = []; const rest: typeof jobs = []
    const warmedOrientations = new Set<number>()
    for (const job of jobs) {
      const orientation = job.repeat % 2
      if (warmedOrientations.has(orientation)) rest.push(job)
      else { warmedOrientations.add(orientation); warm.push(job) }
    }
    // Shared with the workers so a job that fails still reports what the earlier jobs spent:
    // aggregating only after every job resolved discarded all of it when one threw. A run with
    // two successful judge calls and one failure used to persist one attempt and zero tokens.
    const stats = blankStats()
```

</details>

**依据 3 · 源码核查**：[src/engine/engine.ts:490-522](https://github.com/Aa728848/dsh-llm-verifier/blob/8d027f346a4141f167dd5ef78a51bcbf09bdaa95/src/engine/engine.ts#L490-L522)

按模型并行并归回索引。

<details>
<summary>查看原文（33行）</summary>

```text
      const candB = swapped ? options.candidateA : options.candidateB
      const judgeResults = await Promise.all(
        this.clients.map(async (client, k) => {
          try {
            const res = await this.scoreOne(client, options, candA, candB, criterion, repeat, signal)
            return {
              k,
              ok: true as const,
              scoreA: swapped ? res.scores[1] : res.scores[0],
              scoreB: swapped ? res.scores[0] : res.scores[1],
              usage: res.usage,
              scoringMode: res.scoringMode,
              hit: res.hit,
              channelFallback: res.channelFallback,
              // This round rendered the swapped slots; the scores are mapped back above, so the
              // findings must be too, or a defect in the caller's A is reported against B.
              diagnostics: swapped ? res.diagnostics.map(swapDiagnosticEvidence) : res.diagnostics,
            }
          } catch (error) {
            return {
              k,
              ok: false as const,
              error,
            }
          }
        })
      )
      for (const r of judgeResults) {
        if (r.ok) {
          judgeCalls[r.k] += r.usage.calls
          judgeJobScores[r.k]!.push({ criterionId: criterion.id, scoreA: r.scoreA, scoreB: r.scoreB })
          addUsage(stats, r.usage)
          if (r.usage.usageIncomplete) stats.usageIncomplete = true
```

</details>

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 何时自动停止检查会跳过、继续或要求人工？

**研究主题**：缺陷与关键质疑、依赖、兼容与流程

#### 完整回答

turn-stopping 时跳过关闭、manual、被取消和默认不验子会话的情况，再冻结最后事件序列与预算。计划模式、已验收的有效人工调用、仍在运行的子代理和等待用户交互均可跳过。接收判决时若事件版本改变，丢弃旧结果。未通过则 steer 写入修订反馈，strict 的预算耗尽或另一检查占用可请求人工；同条件后续只发告警并返回，不是外部订单或 CI 的不可绕过发布门槛。作者 README 称初始为显式工具，当前 Schema 默认 smart，因此实际是否会自动触发须核对生效配置。

#### 证据与依据

**依据 1 · 源码核查**：[src/plugin/index.ts:1047-1062](https://github.com/Aa728848/dsh-llm-verifier/blob/8d027f346a4141f167dd5ef78a51bcbf09bdaa95/src/plugin/index.ts#L1047-L1062)

宿主停止事件检查当前配置和冻结版本。

<details>
<summary>查看原文（16行）</summary>

```text
  ctx.on('agent/turn-stopping', async ({ agent, turn, signal }: { agent: Agent; turn?: number; signal: AbortSignal }) => {
    const selected = current()
    if (!selected.enabled || selected.autoVerifyMode === 'manual' || signal.aborted) return
    // Delegated child sessions are seeded with a real user message, so they would
    // otherwise be gated (and steered) as if they were the operator's own task.
    if (!selected.autoVerifySubagents && isSubagentSession(agent)) return
    // Reserve the floor for one final acceptance before any route is admitted, so an
    // expensive route cannot arm the mandatory gate and then leave it unaffordable.
    const policy = routePolicy(selected, (await configuredCriteria()).criteria.length * selected.autoVerifyFinalRepeats * selected.judges.length)
    const evidence = analyzeAutoTask(sessionEvents(agent.session), { mode: selected.autoVerifyMode, minToolCalls: selected.autoVerifyMinToolCalls, maxPerTask: selected.autoVerifyMaxPerTask, maxPerSession: selected.autoVerifyMaxPerSession, threshold: selected.autoVerifyThreshold }, String(agent.id))
    const admittedLastSeq = sessionEvents(agent.session).at(-1)?.seq ?? -1
    const snapshot = sessionEvents(agent.session).filter(event => event.seq <= admittedLastSeq)
    const stillCurrent = () => !signal.aborted && (sessionEvents(agent.session).at(-1)?.seq ?? -1) === admittedLastSeq
    const subagentsPending = evidence.pendingSubagents || await hasLiveActiveSubagents(ctx, agent, signal)
    const userPause = inspectUserInteractionPause(snapshot, evidence.taskStartSeq, turn)
    const userInteractionPending = evidence.pendingUserInteraction || userPause !== undefined
```

</details>

**依据 2 · 源码核查**：[src/plugin/index.ts:1064-1092](https://github.com/Aa728848/dsh-llm-verifier/blob/8d027f346a4141f167dd5ef78a51bcbf09bdaa95/src/plugin/index.ts#L1064-L1092)

计划、已有验收、未完成子任务与等待输入出口。

<details>
<summary>查看原文（29行）</summary>

```text
    // Plan mode is the operator's review boundary: the agent is supposed to research and
    // PROPOSE, so no automatic route, team gate or final acceptance may run here — a verdict
    // could only fail against the missing implementation and steer "actually implement it",
    // commanding execution the human has not approved yet. Nothing runs while planning, so this
    // boundary resumes once the mode is exited (plan/mode active → inactive) and real work exists.
    if (evidence.planMode) {
      ctx.logger.info?.('llm-verifier automatic session verification skipped: plan mode is active')
      return
    }

    // A manual `verifier_current_session` that covered the whole task and passed is the
    // strongest acceptance signal available; it discharges the mandatory final gate
    // BEFORE another routed decision is purchased. `analyzeAutoTask` already refused any
    // verdict that is stale, partial, malformed or from another session, so reaching here
    // means the review really does cover the current state.
    if (evidence.manualVerificationAccepted) {
      autoRouter.acceptManual(agent)
      return
    }

    if (subagentsPending) {
      ctx.logger.info?.('llm-verifier automatic session acceptance skipped: subagent work remains in flight')
      return
    }

    if (userInteractionPending) {
      ctx.logger.info?.('llm-verifier automatic session verification skipped: agent paused for user interaction (' + (userPause?.reason ?? 'user-interaction-paused') + ')')
      return
    }
```

</details>

**依据 3 · 源码核查**：[src/plugin/index.ts:1424-1453](https://github.com/Aa728848/dsh-llm-verifier/blob/8d027f346a4141f167dd5ef78a51bcbf09bdaa95/src/plugin/index.ts#L1424-L1453)

严格预算例外、快照偏移与反馈。

<details>
<summary>查看原文（30行）</summary>

```text
      if (selected.autoVerifyMode === 'strict' && (forcedFromSeq !== undefined || autoRouter.strictBlocked(agent))) {
        if (autoRouter.claimExhaustedNotice(agent)) agent.steer(createUserMessage({ content: [{ type: 'text', text: '[Automatic verifier gate]\nStrict final verification is required but its safety budget is exhausted or another verifier is active. Do not conclude; request operator review.' }], source: { kind: 'llm-verifier' } }))
        else ctx.logger.warn('llm-verifier strict final verification remains unavailable (budget exhausted or another verifier active); closing the turn')
      }
      return
    }
    const finalObservation: RouteObservation = { cycleId: finalReservation.id, trigger: 'turn-stopping', stage: 'final', destination: 'final', attempt: finalReservation.attempt, reservedCalls: finalReservation.expectedCalls }
    try {
      const result = await verifySession(agent, { fromSeq: finalFromSeq, toSeq: admittedLastSeq, includeAssistantText: true, maxChars: selected.autoVerifyMaxChars, repeats: selected.autoVerifyFinalRepeats }, signal, 'final', finalRubric, finalObservation)
      if (!stillCurrent()) {
        await recordSkippedRoute(agent, 'final', 'final', 'canceled', { ...finalObservation, stage: 'skipped', canceled: true })
        autoRouter.fail(agent, finalReservation, false)
        return
      }
      const failed = failedAcceptanceCriteria(result.criteria, selected.autoVerifyThreshold)
      const passed = sessionAccepted({ score: result.score, winner: result.winner, criteria: result.criteria }, selected.autoVerifyThreshold)
      if (passed) autoRouter.commit(agent, finalReservation)
      else {
        autoRouter.fail(agent, finalReservation, selected.autoVerifyMode === 'strict')
        agent.steer(createUserMessage({ content: [{ type: 'text', text: sanitizeVerifierText(automaticFeedback(result.score, result.baselineScore, result.winner, selected.autoVerifyThreshold, failed, { sessionId: result.sessionId, fromSeq: result.fromSeq, toSeq: result.toSeq, omittedCharacters: result.omittedCharacters }, result.criteria.length, result.diagnostics), MAX_ROUTE_FEEDBACK_CHARS) }], source: { kind: 'llm-verifier' } }))
      }
    } catch (error) {
      autoRouter.fail(agent, finalReservation, selected.autoVerifyMode === 'strict')
      const finalMessage = error instanceof Error ? error.message : String(error)
      ctx.logger.warn('llm-verifier automatic final verification failed: ' + finalMessage)
      // A failed gate must leave a row: zero statistics reads as "nothing was ever attempted"
      // and hides a broken evidence read behind a silent turn close.
      await recordSkippedRoute(agent, 'final', 'final', 'failed', { cycleId: finalReservation.id, trigger: 'turn-stopping', stage: 'skipped', destination: 'final', attempt: finalReservation.attempt, reservedCalls: finalReservation.expectedCalls, skipReason: 'failed', canceled: false })
      if (selected.autoVerifyMode === 'strict' && !signal.aborted) agent.steer(createUserMessage({ content: [{ type: 'text', text: '[Automatic verifier gate]\nStrict final verification failed: ' + finalMessage + '\nDo not conclude until verification succeeds.' }], source: { kind: 'llm-verifier' } }))
    }
```

</details>

**依据 4 · 源码核查**：[src/config/config.ts:460-467](https://github.com/Aa728848/dsh-llm-verifier/blob/8d027f346a4141f167dd5ef78a51bcbf09bdaa95/src/config/config.ts#L460-L467)

架构默认值明示已开与 smart。

```text
export const Config = markVolatile(z.object({
  enabled: z.boolean().default(true),
  autoVerifyMode: z.union(['manual', 'smart', 'strict']).default('smart'),
  autoVerifyThreshold: z.number().min(0).max(1).default(0.65),
  autoVerifyRepeats: z.number().step(1).min(1).default(1),
  autoTrackRepeats: z.number().step(1).min(1).default(3),
  autoVerifyFinalRepeats: z.number().step(1).min(1).default(2),
  autoVerifyMinToolCalls: z.number().step(1).min(1).default(3),
```

#### 缺口

- 没有宿主真实触发和审批对照
  **影响**：默认路由与重试状态需要现场核实
  **进一步探讨**：以显式 manual 验证安静，再隔离测试 smart 与预算中尽事件。

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 辅助思考会不会和评分门槛一起启用？

**研究主题**：工程质量与复用、依赖、兼容与流程、缺陷与关键质疑

#### 完整回答

这是单独的流处理步骤。宿主先让辅助模块处理流，再将同一个迭代流给已存在的过程选择。匹配辅助配置要求 agent-loop 请求、有效会话、开启策略、在目标模型映射里命中。候选工作按同会话限制进行，只有替换结果有效时才替换该段，失败或拒绝保持原段，后续缓冲按原次序发出。它不直接提供评审证据，且额外模型路径处理内容前应核对接收者。没有运行提供方端点，不能用作者声明保证所有运行兼容。

#### 证据与依据

**依据 1 · 源码核查**：[src/plugin/index.ts:1012-1019](https://github.com/Aa728848/dsh-llm-verifier/blob/8d027f346a4141f167dd5ef78a51bcbf09bdaa95/src/plugin/index.ts#L1012-L1019)

同一 stream 先辅助后过程选择。

```text
  // Single `llm/stream` interception point: auxiliary thinking rewrites reasoning blocks first,
  // then process selection may buffer and replace the resulting stream (D9, D15).
  ctx.on('llm/stream', (options, next) => {
    const intent = processSelector.take(options)
    // Pass `stream` as a thunk so process selection consumes the already-wrapped stream without re-invoking `next()`.
    const stream = iot.stream(options, next)
    if (intent === undefined) return stream
    return processSelector.handle(options, () => stream, intent)
```

**依据 2 · 源码核查**：[src/iot/controller.ts:82-121](https://github.com/Aa728848/dsh-llm-verifier/blob/8d027f346a4141f167dd5ef78a51bcbf09bdaa95/src/iot/controller.ts#L82-L121)

会话清理、辅助资格与默认旁路。

<details>
<summary>查看原文（40行）</summary>

```text
/** The controller the host wires onto llm/stream and session disposal. */
export class IoTController {
  private readonly sessions = new IoTSessions()
  private readonly flights = new IoTFlights()
  /** At most one auxiliary call per session, including concurrent requests and interleaved blocks. */
  private readonly auxiliarySessions = new Map<string, AbortController>()

  constructor(private readonly deps: IoTDeps) {}

  stream(options: GenerateOptions, next: () => AsyncIterable<StreamChunk>): AsyncIterable<StreamChunk> {
    const eligible = this.eligible(options)
    if (eligible === undefined) return next()
    return this.compacting(options, eligible, next)
  }

  clear(sessionId: string): void {
    this.sessions.clear(sessionId)
    this.flights.clear(sessionId)
    this.auxiliarySessions.get(sessionId)?.abort(new Error('llm-iot: session cleared'))
    this.auxiliarySessions.delete(sessionId)
  }

  thinking(sessionId: string): number | undefined { return this.flights.held(sessionId, Date.now()) }

  mode(_sessionId: string | undefined): IoTMode { return this.deps.settings().iotThinking }

  metrics(sessionId: string): SessionIoTMetrics | undefined { return this.sessions.metrics(sessionId) }

  /** Eligibility never rewrites the main request or its reasoning effort. */
  private eligible(options: GenerateOptions): EligibleRequest | undefined {
    if (typeof options !== 'object' || options === null) return undefined
    const settings = this.deps.settings()
    if (!isAgentLoopRequest(options)) return undefined
    if (options.sessionId === undefined) return undefined
    const sessionId = String(options.sessionId)
    if (sessionId === '') return undefined
    const strategy = strategyFor(settings.iotThinking)
    if (strategy === undefined) return undefined
    const target = findIoTTarget(settings.iotThinkingTargets ?? [], options.provider, options.model)
    return target === undefined ? undefined : { sessionId, strategy, target }
```

</details>

**依据 3 · 源码核查**：[src/iot/controller.ts:162-211](https://github.com/Aa728848/dsh-llm-verifier/blob/8d027f346a4141f167dd5ef78a51bcbf09bdaa95/src/iot/controller.ts#L162-L211)

候选生命周期及提交或恢复原段。

<details>
<summary>查看原文（50行）</summary>

```text
    const start = (index: number, buffer: ReasoningBuffer, segment: IoTSegment): void => {
      const cancel = new AbortController()
      buffer.candidateUsed = true
      buffer.hadAux = true
      metrics.streaming.candidates += 1
      if (!buffer.ended) metrics.streaming.earlyCalls += 1
      hold(index)
      this.auxiliarySessions.set(eligible.sessionId, cancel)
      const pending: PendingCompaction = {
        start: segment.start,
        original: segment.text,
        cancel,
        settled: false,
        promise: this.compact(options, eligible.strategy, segment.text, options.signal, metrics, eligible.target, cancel),
      }
      buffer.candidate = pending
      void pending.promise.then(outcome => {
        pending.outcome = outcome
        pending.settled = true
      })
      void pending.promise.finally(() => {
        if (this.auxiliarySessions.get(eligible.sessionId) === cancel) this.auxiliarySessions.delete(eligible.sessionId)
      })
    }

    /** Commit a ready candidate, or await it at a block/barrier boundary. */
    const settle = async function* (index: number, allowReplacement: boolean): AsyncGenerator<StreamChunk> {
      const buffer = buffers.get(index)
      const pending = buffer?.candidate
      if (buffer === undefined || pending === undefined) return
      const outcome = pending.settled ? pending.outcome! : await pending.promise
      buffer.candidate = undefined
      release(index)
      try {
        if (allowReplacement && outcome.text !== undefined) {
          buffer.replaced = true
          metrics.streaming.preservedPrefixChars += pending.start
          logger?.info?.('llm-iot: replaced a reasoning segment at ' + pending.start + ' (' + pending.original.length + ' -> ' + outcome.text.length + ' chars)')
          yield* emit(buffer, index, outcome.text)
        } else {
          metrics.failures += 1
          logger?.warn('llm-iot: kept the original reasoning segment (' + (outcome.reason ?? 'refused') + ')')
          yield* emit(buffer, index, pending.original)
        }
        const after = buffer.after.splice(0)
        buffer.afterChars = 0
        for (const text of after) yield* emit(buffer, index, text)
      } finally {
        release(index)
      }
```

</details>

#### 缺口

- 未验证线上端点和缓冲等待影响
  **影响**：不能具体判断时延、缓存或模型接受状态
  **进一步探讨**：以本地受控流测试输出顺序、超时和恢复，另记录提供方兼容事实。

<a id="research-q05"></a>

<a id="detail-section-15"></a>

### Q05 · 用户如何小范围使用且复核额外调用边界？

**研究主题**：效果与总成本、采用判断

#### 完整回答

初次应在隔离 profile 指定一个判官，明确 manual 并关闭辅助线路，只用不含敏感数据的已完成候选。把模型评分当筛查，仅运行测试或检查原件能关闭关键缺口。成本与判据、重复、判官和自动路线有关，故观察调用数、实际价格和失败计量。文本有正则脱敏与最大字符范围，图像是另读的内容，不能假定文字处理会清洁图像。不能确认外发材料、停条件或费用时暂停自动路由，继续用原生人工/确定性验收。

#### 证据与依据

**依据 1 · 源码核查**：[src/plugin/index.ts:1047-1056](https://github.com/Aa728848/dsh-llm-verifier/blob/8d027f346a4141f167dd5ef78a51bcbf09bdaa95/src/plugin/index.ts#L1047-L1056)

人工配置关闭自动，预算按判据、重复和判官估算。

<details>
<summary>查看原文（10行）</summary>

```text
  ctx.on('agent/turn-stopping', async ({ agent, turn, signal }: { agent: Agent; turn?: number; signal: AbortSignal }) => {
    const selected = current()
    if (!selected.enabled || selected.autoVerifyMode === 'manual' || signal.aborted) return
    // Delegated child sessions are seeded with a real user message, so they would
    // otherwise be gated (and steered) as if they were the operator's own task.
    if (!selected.autoVerifySubagents && isSubagentSession(agent)) return
    // Reserve the floor for one final acceptance before any route is admitted, so an
    // expensive route cannot arm the mandatory gate and then leave it unaffordable.
    const policy = routePolicy(selected, (await configuredCriteria()).criteria.length * selected.autoVerifyFinalRepeats * selected.judges.length)
    const evidence = analyzeAutoTask(sessionEvents(agent.session), { mode: selected.autoVerifyMode, minToolCalls: selected.autoVerifyMinToolCalls, maxPerTask: selected.autoVerifyMaxPerTask, maxPerSession: selected.autoVerifyMaxPerSession, threshold: selected.autoVerifyThreshold }, String(agent.id))
```

</details>

**依据 2 · 源码核查**：[src/transcript/session.ts:145-167](https://github.com/Aa728848/dsh-llm-verifier/blob/8d027f346a4141f167dd5ef78a51bcbf09bdaa95/src/transcript/session.ts#L145-L167)

有实际附件读取路径。

<details>
<summary>查看原文（23行）</summary>

```text
      const text = textOf(event.data.content)
      // The window's FIRST user or team message is the task statement. `latestDirectUserSeq`
      // already treats a team-message as the task boundary, so extracting the problem only
      // from `user` left a teammate-only window with an empty problem and verifySession
      // rejected it as "no direct user task found" instead of verifying the assignment.
      if (!problem && (sourceKind === 'user' || sourceKind === 'team-message') && text.trim()) problem = text.trim()
      for (const block of event.data.content) if (block.type === 'image') images.push(await loadImage(block.attachment))
      const tag = sourceKind === 'team-message' ? 'Team Message' : 'User'
      trace.push('--- ' + tag + ' seq ' + event.seq + ' ---\n' + text)
    } else if (event.type === 'assistant/message' && options.includeAssistantText !== false) {
      trace.push('--- Assistant turn ' + event.data.turn + ' step ' + event.data.step + ' ---\n' + textOf(event.data.message.content))
    } else if (event.type === 'tool/call') {
      trace.push('--- Tool Call turn ' + event.data.turn + ' step ' + event.data.step + ' ---\n[Command] ' + event.data.name + ' ' + event.data.arguments)
    } else if (event.type === 'tool/result') {
      trace.push('--- Tool Result turn ' + event.data.turn + ' step ' + event.data.step + ' ---\n[Output] ' + textOf(event.data.message.content))
    } else if (event.type === 'tool/ptc-dispatch' || event.type === 'tool/code-dispatch') {
      const data = event.data as { name: string; arguments?: unknown; isError?: boolean; content?: readonly ContentBlock[] }
      const status = data.isError ? ' [Error]' : ''
      const args = data.arguments !== undefined ? ' ' + (typeof data.arguments === 'string' ? data.arguments : JSON.stringify(data.arguments)) : ''
      const content = Array.isArray(data.content) ? textOf(data.content) : ''
      if (Array.isArray(data.content)) {
        for (const block of data.content) {
          if (block.type === 'image') images.push(await loadImage(block.attachment))
```

</details>

**依据 3 · 源码核查**：[src/transcript/session.ts:179-190](https://github.com/Aa728848/dsh-llm-verifier/blob/8d027f346a4141f167dd5ef78a51bcbf09bdaa95/src/transcript/session.ts#L179-L190)

文本脱敏和截断独立于图像数组。

<details>
<summary>查看原文（12行）</summary>

```text
  const raw = redactText(trace.join('\n\n'), patterns)
  const maxChars = options.maxChars ?? 200000
  if (!Number.isSafeInteger(maxChars) || maxChars < 1) throw new Error('llm-verifier: extractSession maxChars must be a positive integer')
  const omittedCharacters = Math.max(0, raw.length - maxChars)
  // The truncation notice is part of the returned value, so it has to fit inside the
  // same budget: callers treat maxChars as a hard cap (see sanitizeVerifierText). The
  // newest trace text is what the judge needs, so the head is what gets dropped.
  const notice = '[Earlier trace truncated: ' + omittedCharacters + ' characters omitted]\n'
  const bounded = omittedCharacters === 0
    ? raw
    : notice.length >= maxChars ? raw.slice(-maxChars) : notice + raw.slice(-(maxChars - notice.length))
  return { problem: redactText(problem, patterns), trace: bounded, images, sessionId: String(agent.id), fromSeq: events[0]?.seq ?? from, toSeq: events.at(-1)?.seq ?? from, omittedCharacters }
```

</details>

**依据 4 · 源码核查**：[src/engine/engine.ts:368-384](https://github.com/Aa728848/dsh-llm-verifier/blob/8d027f346a4141f167dd5ef78a51bcbf09bdaa95/src/engine/engine.ts#L368-L384)

实际调用及有成本的失败。

<details>
<summary>查看原文（17行）</summary>

```text
    const create = async () => {
      const completion = await callVerifier(client, prompt, signal, options.images)
      try {
        const scoreA = extractScore(completion, '<score_A>')
        const scoreB = extractScore(completion, '<score_B>')
        fellBack = completion.channelFallback === true
        // Traced here, not in scoreOne(): a cache hit or a merged in-flight call makes no
        // model call, and a snapshot that showed one anyway would be a fabrication.
        options.trace?.({ label: (options.traceLabelPrefix ?? '') + criterion.name + ' repeat ' + (repeat + 1), channel: completion.scoringMode, prompt, output: completion.text, score: scoreA })
        // Parsed against exactly what this prompt offered; anything unverifiable is dropped.
        const diagnostics = parseDiagnostics(completion.text, { criteria: [criterion.name, criterion.id], evidence: PAIRWISE_EVIDENCE })
        return { scoreA, scoreB, usage: completion.usage, scoringMode: completion.scoringMode, diagnostics, createdAt: Date.now() }
      } catch (error) {
        // The response came back and was billed, but carried no usable score. Keep its usage
        // on the error so the failed row reports known requests and tokens, not zero.
        attachBilled(error, completion.usage)
        throw error
```

</details>

#### 缺口

- 没有真实费用及脱敏效果验证
  **影响**：可能低估敏感数据或收费风险
  **进一步探讨**：合成文本及图像检查数据出境范围，核对实际账单与本地统计。

<a id="research-q06"></a>

<a id="detail-section-16"></a>

### Q06 · 把明确测试回执设为硬门槛是否能减少过早停止？

**研究主题**：新假设与验证

#### 完整回答

可在某些工程任务上先执行可重复的验收任务，确认同一版本真实通过，再用模型诊断解释材料和剩余缺口。此插件当前有按序列核对和评分门槛，未从一条模型评分推导真实全量测试。用已通过、关键测试失败、缺测试与证据过期四组样例比较现有评审和加入硬门槛，测误过、漏过、额外调用与等待。若测试不能代表任务或硬门槛导致大量误拒，则保持手工并收窄适用范围。

#### 证据与依据

**依据 1 · 源码核查**：[src/plugin/index.ts:1432-1443](https://github.com/Aa728848/dsh-llm-verifier/blob/8d027f346a4141f167dd5ef78a51bcbf09bdaa95/src/plugin/index.ts#L1432-L1443)

最终分数与文案 steer，而非真实验收测试。

<details>
<summary>查看原文（12行）</summary>

```text
      const result = await verifySession(agent, { fromSeq: finalFromSeq, toSeq: admittedLastSeq, includeAssistantText: true, maxChars: selected.autoVerifyMaxChars, repeats: selected.autoVerifyFinalRepeats }, signal, 'final', finalRubric, finalObservation)
      if (!stillCurrent()) {
        await recordSkippedRoute(agent, 'final', 'final', 'canceled', { ...finalObservation, stage: 'skipped', canceled: true })
        autoRouter.fail(agent, finalReservation, false)
        return
      }
      const failed = failedAcceptanceCriteria(result.criteria, selected.autoVerifyThreshold)
      const passed = sessionAccepted({ score: result.score, winner: result.winner, criteria: result.criteria }, selected.autoVerifyThreshold)
      if (passed) autoRouter.commit(agent, finalReservation)
      else {
        autoRouter.fail(agent, finalReservation, selected.autoVerifyMode === 'strict')
        agent.steer(createUserMessage({ content: [{ type: 'text', text: sanitizeVerifierText(automaticFeedback(result.score, result.baselineScore, result.winner, selected.autoVerifyThreshold, failed, { sessionId: result.sessionId, fromSeq: result.fromSeq, toSeq: result.toSeq, omittedCharacters: result.omittedCharacters }, result.criteria.length, result.diagnostics), MAX_ROUTE_FEEDBACK_CHARS) }], source: { kind: 'llm-verifier' } }))
```

</details>

**依据 2 · 源码核查**：[src/transcript/session.ts:131-159](https://github.com/Aa728848/dsh-llm-verifier/blob/8d027f346a4141f167dd5ef78a51bcbf09bdaa95/src/transcript/session.ts#L131-L159)

证据来自局部事件窗口。

<details>
<summary>查看原文（29行）</summary>

```text
export async function extractSession(agent: Agent, loadImage: (ref: Extract<ContentBlock, { type: 'image' }>['attachment']) => Promise<VerifierImage>, options: SessionExtractOptions = {}): Promise<SessionExtraction> {
  const all = sessionEvents(agent.session)
  const from = options.fromSeq ?? 0
  const to = options.toSeq ?? Number.MAX_SAFE_INTEGER
  const events = all.filter(event => event.seq >= from && event.seq <= to)
  const patterns = [...DEFAULT_REDACT_PATTERNS, ...(options.redactPatterns ?? [])]
  let problem = ''
  const trace: string[] = []
  const images: VerifierImage[] = []
  for (const rawEvent of events) {
    const event = rawEvent as unknown as { type: string; seq: number; data: any }
    if (event.type === 'user/message') {
      const sourceKind = event.data?.source?.kind as string
      if (sourceKind !== 'user' && sourceKind !== 'team-message') continue
      const text = textOf(event.data.content)
      // The window's FIRST user or team message is the task statement. `latestDirectUserSeq`
      // already treats a team-message as the task boundary, so extracting the problem only
      // from `user` left a teammate-only window with an empty problem and verifySession
      // rejected it as "no direct user task found" instead of verifying the assignment.
      if (!problem && (sourceKind === 'user' || sourceKind === 'team-message') && text.trim()) problem = text.trim()
      for (const block of event.data.content) if (block.type === 'image') images.push(await loadImage(block.attachment))
      const tag = sourceKind === 'team-message' ? 'Team Message' : 'User'
      trace.push('--- ' + tag + ' seq ' + event.seq + ' ---\n' + text)
    } else if (event.type === 'assistant/message' && options.includeAssistantText !== false) {
      trace.push('--- Assistant turn ' + event.data.turn + ' step ' + event.data.step + ' ---\n' + textOf(event.data.message.content))
    } else if (event.type === 'tool/call') {
      trace.push('--- Tool Call turn ' + event.data.turn + ' step ' + event.data.step + ' ---\n[Command] ' + event.data.name + ' ' + event.data.arguments)
    } else if (event.type === 'tool/result') {
      trace.push('--- Tool Result turn ' + event.data.turn + ' step ' + event.data.step + ' ---\n[Output] ' + textOf(event.data.message.content))
```

</details>

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)
