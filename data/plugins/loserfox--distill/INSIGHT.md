# Distill

[返回分类](../../views/categories/RESEARCH-KNOWLEDGE.md) · [返回首页](../../../README.md)

源码版本：[78a508c](https://github.com/LoserFox/distill/tree/78a508c8839a0cd4205c95416905d7d5e2e2775e)

<!-- BEGIN META -->
[![GitHub ★ 27](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=27&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/LoserFox/distill)
<!-- END META -->

> **功能**：依会话事件让评审子代理整理近期用户文字，并把有效提案写成 Skill。

> **亮点**：使后台评审和 Skill 草拟连续完成；人工原流程中的复核点需由使用者补足，见 [Q01](#research-q01)。

> **主要限制**：启用时用户文字可送模型，生成提案可自动写。allowUpdate 当前只改变提示候选，已核查写入函数仍需额外看执行策略，见 [Q02](#research-q02)、[Q03](#research-q03)。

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
  - [Q01 · 团队重复纠正怎样转成一个 Skill？](#detail-section-11)
  - [Q02 · 评审会有哪些内容送到模型？](#detail-section-12)
  - [Q03 · 本地写入需要谁实际确认？](#detail-section-13)
  - [Q04 · 怎样衡量自动整理能否少做人工？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：团队重复纠正同一类代码交付步骤，希望用经核查的项目 Skill 持久共享。

人工看更正记录，经评审后写入项目 Skill。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 | 
 | --- | --- | --- | 
 | 筛选 | 仅取已出现的人类文本 | 按阈值和检查点 | 
 | 草拟写入 | 结构化提案经格式校验写盘 | 非人工批准 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 | 
 | --- | --- | --- | --- | 
 | 匹配 DSH 会话与 subagents | 必需 | 监听回合并启动评审 | 无法派发 | 
 | 模型及可写 Skill 目录 | 必需 | 生成提案及持久化 | 缺路由或写入失败 | 
 | 代码评审与版本控制 | 受控评估 | 人工批准生成文件 | 不得混入团队 Skill | 

#### 启动步骤

 | 步骤 | 执行者与动作 | 成功判据或失败处理 | 
 | --- | --- | --- | 
 | 准备 | 隔离 profile 和测试项目 | 只放无敏感文字 | 
 | 核查 | 对照实际派发事件和源文件 | 知道文字去向和修改范围 | 
 | 恢复 | 关插件并恢复测试文件 | 另核已发送内容与待完成任务 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 | 
 | --- | --- | --- | --- | 
 | 首次 | 独立宿主及模型路由 | 确认权限和目标目录 | 成本未量化 | 
 | 持续 | 额外模型请求 | 审阅每个新提案 | 执行在回合外 | 
 | 退出 | 版本历史或独立副本 | 回查落盘及模型记录 | 禁用仍需检查在途任务 | 

#### 效果

 | 效果项 | 当前证据支持 | 尚不能确定 | 
 | --- | --- | --- | 
 | 形成草稿 | 选择用户文字并自动落盘 | 草稿质量与采纳率 | 
 | 维持已有文件 | 检查已有路径及标记 | 并发和策略阻断 | 
 | 停用 | 关闭挂载和恢复原文件 | 在途动作行为 |

> **思考**：启用时用户文字可送模型，生成提案可自动写。allowUpdate 当前只改变提示候选，已核查写入函数仍需额外看执行策略，见 [Q02](#research-q02)、[Q03](#research-q03)。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：使后台评审和 Skill 草拟连续完成；人工原流程中的复核点需由使用者补足，见 [Q01](#research-q01)。

模型输出结构确认与本地持久化分别发生；提示范围和写入授权须分别检验。

<a id="detail-section-5"></a>

### 1.4 主要限制

启用时用户文字可送模型，生成提案可自动写。allowUpdate 当前只改变提示候选，已核查写入函数仍需额外看执行策略，见 [Q02](#research-q02)、[Q03](#research-q03)。

<a id="detail-section-6"></a>

### 1.5 使用建议

当前先观察。[Q04](#research-q04) 需要受控模型路由、可见的背景请求和人工审查原稿能力，否则继续手工维护 Skill。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

源码确认背景派发与写入分界。未执行宿主，内容质量、安全隔离及真实退出未知。

- 已检查：作者 README、包清单、源码路径 cordis.patch.yml、package.json、src/index.ts 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定宿主事件、实际输入与输出、模型依赖和文件检查。
- 下一步：在明确授权的隔离宿主用合成内容验证时序、文件审核和停用。

**分析版本**

- **仓库**：[LoserFox/distill](https://github.com/LoserFox/distill)
- **版本号**：0.1.0（[固定提交 78a508c](https://github.com/LoserFox/distill/tree/78a508c8839a0cd4205c95416905d7d5e2e2775e)）
- **版本日期**：2026-08-16（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

在同一组通用纠正内容比较自动初稿和人工 Skill，检验维护时长、可复用性与被误收条目，见 [Q04](#research-q04)。

在明确授权的隔离宿主用合成内容验证时序、文件审核和停用。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .js | source | 1 | 564 | 456 | 108 | — |
| .mjs | source | 1 | 103 | 57 | 38 | — |
| .md | source | 1 | 62 | — | — | 1488 |
| .ts | source | 1 | 624 | 457 | 131 | — |
| .ts | test | 1 | 805 | 718 | 11 | — |

</details>

**活跃度**

[![Issue 未关闭 2](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=2&color=737b86&logo=github)](https://github.com/LoserFox/distill/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=0&color=737b86&logo=github)](https://github.com/LoserFox/distill/issues?q=is%3Aissue+created%3A2026-11-02T03%3A14%3A18.784Z..2026-12-02T03%3A14%3A18.784Z) [![近30天关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/LoserFox/distill/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-02T03%3A14%3A18.784Z..2026-12-02T03%3A14%3A18.784Z)



统计日期：2026-12-02。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：团队能否从重复工作约定中形成经人复核的 Skill，同时限制后台模型处理和写盘？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 团队重复纠正怎样转成一个 Skill？

**研究主题**：场景与需求、贡献与相对优势、功能与机制

#### 完整回答

默认开启，回合停止后启动每会话一个等待任务，积累达到最少的人类消息才考虑评审。相对手工编写，它自动把当前窗口交给结构化提案工具，随后写成 Skill。合格条件是项目维护者能在独立文件比对准确性；没有证据显示能判断所有业务约定是否值得持久化。

#### 证据与依据

**依据 1 · 源码核查**：[src/index.ts:78-89](https://github.com/LoserFox/distill/blob/78a508c8839a0cd4205c95416905d7d5e2e2775e/src/index.ts#L78-L89)

默认开关、门槛与目标。

<details>
<summary>查看原文（12行）</summary>

```text
export const Config: z<Config> = z.object({
  enabled: z.boolean().default(true),
  minUserMessages: z.number().step(1).min(1).default(DEFAULT_MIN_USER_MESSAGES),
  provider: z.string(),
  model: z.string(),
  maxTokens: z.number().step(1).min(1).default(DEFAULT_MAX_TOKENS),
  timeoutMs: z.number().step(1).min(1).max(MAX_TIMER_DELAY_MS).default(DEFAULT_TIMEOUT_MS),
  targetRoot: z.union([z.const('project'), z.const('user')]).default('project'),
  agentsHome: z.string(),
  providerName: z.string().default('spawn'),
  allowUpdate: z.boolean().default(true),
})
```

</details>

**依据 2 · 源码核查**：[src/index.ts:171-191](https://github.com/LoserFox/distill/blob/78a508c8839a0cd4205c95416905d7d5e2e2775e/src/index.ts#L171-L191)

后台事件与同会话待处理。

<details>
<summary>查看原文（21行）</summary>

```text
export function apply(ctx: Context, config: Config = {}): void {
  const resolved = validateConfig(config)
  if (!resolved.enabled) return
  assertObjectJsonSchema(REVIEW_SCHEMA)
  const pending = new Map<string, Promise<void>>()

  ctx.on('agent/turn-stopping', ({ agent }: { agent: Agent }) => {
    const session = agent.session
    if (pending.has(session.id)) return
    const job = (async () => {
      try {
        await reviewOnce(ctx, resolved, agent, session)
      } catch (error) {
        ctx.logger.warn(`distill: review failed: ${errorMessage(error)}`)
      } finally {
        pending.delete(session.id)
      }
    })()
    pending.set(session.id, job)
  })

```

</details>

**依据 3 · 源码核查**：[src/index.ts:240-272](https://github.com/LoserFox/distill/blob/78a508c8839a0cd4205c95416905d7d5e2e2775e/src/index.ts#L240-L272)

窗口、派发和本地提案接续。

<details>
<summary>查看原文（33行）</summary>

```text
async function reviewOnce(
  ctx: Context,
  config: ResolvedConfig,
  agent: Agent,
  session: Session,
): Promise<void> {
  const checkpoint = reviewCheckpoints.get(session) ?? session.firstLiveSeq - 1
  const window = collectWindow(session.events, checkpoint)
  if (window.messages.length < config.minUserMessages) return
  const target = resolveTarget(config, agent)
  if (target === undefined) {
    ctx.logger.warn('distill: no provider/model available; set both distill config fields or agent options')
    return
  }
  const updatable = config.allowUpdate
    ? await listOwnedSkillNames(config, session.header.cwd)
    : []
  const prompt = buildReviewPrompt(window.messages, updatable)
  const request: DistillReviewRequestEventData = {
    messageSeqs: window.messages.map(message => message.seq),
    route: target,
    prompt,
    toolFilter: { allow: [SKILL_TOOL] },
    maxTokens: config.maxTokens,
  }
  reviewCheckpoints.set(session, window.throughSeq)
  try {
    ctx.emit('distill/review-request', session, request)
  } catch (error) {
    ctx.logger.warn(`distill: review request observer failed: ${errorMessage(error)}`)
  }
  const structured = await runReview(ctx, config, agent, prompt, target)
  await applyProposal(ctx, config, session, structured)
```

</details>

#### 缺口

- 草稿是否可复用未知
  **影响**：误写需更正
  **进一步探讨**：对比无敏感更正的结果

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 评审会有哪些内容送到模型？

**研究主题**：缺陷与关键质疑、工程质量与复用

#### 完整回答

只采人类 user/message 的非空文本，使用配置的 provider/model，缺省继承本会话可用路由。真实请求向子代理提交由文字和可更新文件名构造的提示，所见工具限定为已有 Skill 查看。语义正确和模型服务留存仍无本地保证。检查点在派发前推进，同会话窗口即使后续失败也可能不再自动重试。

#### 证据与依据

**依据 1 · 源码核查**：[src/index.ts:254-272](https://github.com/LoserFox/distill/blob/78a508c8839a0cd4205c95416905d7d5e2e2775e/src/index.ts#L254-L272)

提示与检查点时序。

<details>
<summary>查看原文（19行）</summary>

```text
  const updatable = config.allowUpdate
    ? await listOwnedSkillNames(config, session.header.cwd)
    : []
  const prompt = buildReviewPrompt(window.messages, updatable)
  const request: DistillReviewRequestEventData = {
    messageSeqs: window.messages.map(message => message.seq),
    route: target,
    prompt,
    toolFilter: { allow: [SKILL_TOOL] },
    maxTokens: config.maxTokens,
  }
  reviewCheckpoints.set(session, window.throughSeq)
  try {
    ctx.emit('distill/review-request', session, request)
  } catch (error) {
    ctx.logger.warn(`distill: review request observer failed: ${errorMessage(error)}`)
  }
  const structured = await runReview(ctx, config, agent, prompt, target)
  await applyProposal(ctx, config, session, structured)
```

</details>

**依据 2 · 源码核查**：[src/index.ts:276-307](https://github.com/LoserFox/distill/blob/78a508c8839a0cd4205c95416905d7d5e2e2775e/src/index.ts#L276-L307)

内容过滤和路由选择。

<details>
<summary>查看原文（32行）</summary>

```text
function collectWindow(events: readonly SessionEvent[], sinceSeq: number): DistillMessageWindow {
  const messages: { seq: number; text: string }[] = []
  let throughSeq = sinceSeq
  for (const event of events) {
    if (event.type !== 'user/message' || event.data.source.kind !== 'user') continue
    if (event.seq <= sinceSeq) continue
    const text = event.data.content
      .filter((block): block is Extract<(typeof event.data.content)[number], { type: 'text' }> => block.type === 'text')
      .map(block => block.text)
      .join('\n')
    if (text.trim().length === 0) continue
    messages.push({ seq: event.seq, text })
    throughSeq = event.seq
  }
  return { messages, throughSeq }
}

/** Resolve the explicit route pair or the agent's own route. */
function resolveTarget(
  config: ResolvedConfig,
  agent: Agent,
): DistillTarget | undefined {
  if (config.provider !== undefined && config.model !== undefined) {
    return { provider: config.provider, model: config.model }
  }
  if (agent.options.provider !== undefined
    && agent.options.provider.length > 0
    && agent.options.model !== undefined
    && agent.options.model.length > 0) {
    return { provider: agent.options.provider, model: agent.options.model }
  }
  return undefined
```

</details>

**依据 3 · 源码核查**：[src/index.ts:327-355](https://github.com/LoserFox/distill/blob/78a508c8839a0cd4205c95416905d7d5e2e2775e/src/index.ts#L327-L355)

后台请求、截止时间及结构化结果。

<details>
<summary>查看原文（29行）</summary>

```text
async function runReview(
  ctx: Context,
  config: ResolvedConfig,
  agent: Agent,
  prompt: string,
  target: DistillTarget,
): Promise<unknown> {
  using callDeadline = deadline(undefined, config.timeoutMs, 'DISTILL_TIMEOUT')
  const content: ContentBlock[] = [{ type: 'text', text: prompt }]
  const run = await ctx.subagents.start(config.providerName, {
    label: 'distill-review',
    prompt: content,
    parent: agent,
    signal: callDeadline.signal,
    agentOptions: { provider: target.provider, model: target.model, maxTokens: config.maxTokens },
    toolFilter: { allow: [SKILL_TOOL] },
    outputSchema: REVIEW_SCHEMA,
  })
  const result: SubagentResult = await run.result
  await run.dispose()
  if (result.stopReason !== 'completed') {
    ctx.logger.warn(`distill: review subagent ended with ${result.stopReason}`)
    return undefined
  }
  if (result.structured === undefined) {
    ctx.logger.warn('distill: review subagent finished without a structured proposal')
    return undefined
  }
  return result.structured
```

</details>

#### 缺口

- 实际模型服务和子代理授权未证
  **影响**：可能暴露用户原文
  **进一步探讨**：在无敏感测试会话核查记录的请求与接受的范围

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 本地写入需要谁实际确认？

**研究主题**：缺陷与关键质疑、依赖、兼容与流程

#### 完整回答

格式有效且非 skip 时，插件选本地文件名并检查存在性，新建遇到已有目标跳过，更新要求原文件有标记，其后直接写文件。该函数内没有人工确认。allowUpdate 在准备提示时决定是否给可更新清单，写函数没有对应配置判断，退出策略要核对实际版本。标记、提示和格式限制不能作为内容已经审阅的证明。

#### 证据与依据

**依据 1 · 源码核查**：[src/index.ts:254-257](https://github.com/LoserFox/distill/blob/78a508c8839a0cd4205c95416905d7d5e2e2775e/src/index.ts#L254-L257)

allowUpdate 控制候选清单。

```text
  const updatable = config.allowUpdate
    ? await listOwnedSkillNames(config, session.header.cwd)
    : []
  const prompt = buildReviewPrompt(window.messages, updatable)
```

**依据 2 · 源码核查**：[src/index.ts:366-397](https://github.com/LoserFox/distill/blob/78a508c8839a0cd4205c95416905d7d5e2e2775e/src/index.ts#L366-L397)

写入检查及实际写盘。

<details>
<summary>查看原文（32行）</summary>

```text
async function applyProposal(
  ctx: Context,
  config: ResolvedConfig,
  session: Session,
  structured: unknown,
): Promise<void> {
  if (structured === undefined) return
  let result: ReflectionResult
  try {
    result = parseReflection(structured)
  } catch (error) {
    ctx.logger.warn(`distill: invalid review proposal: ${errorMessage(error)}`)
    return
  }
  if (result.kind === 'none') return
  const filePath = resolveSkillPath(config, session.header.cwd, result.skill.name)
  const exists = await pathExists(filePath)
  if (result.action === 'create') {
    if (exists) {
      ctx.logger.info(`distill: skill "${result.skill.name}" already exists; skipping`)
      return
    }
  } else if (!exists) {
    ctx.logger.warn(`distill: proposed update for missing skill "${result.skill.name}"; skipping`)
    return
  } else if (!(await isOwnedSkill(filePath))) {
    ctx.logger.warn(`distill: proposed update for non-distill-owned skill "${result.skill.name}"; skipping`)
    return
  }
  await mkdir(dirname(filePath), { recursive: true })
  await writeFile(filePath, renderSkillFile(result.skill), { encoding: 'utf8' })
  ctx.logger.info(`distill: ${result.action === 'create' ? 'created' : 'updated'} skill "${result.skill.name}" at ${filePath}`)
```

</details>

**依据 3 · 源码核查**：[src/index.ts:424-431](https://github.com/LoserFox/distill/blob/78a508c8839a0cd4205c95416905d7d5e2e2775e/src/index.ts#L424-L431)

通过标记判断归属。

```text
async function isOwnedSkill(filePath: string): Promise<boolean> {
  let raw: string
  try {
    raw = await readFile(filePath, 'utf8')
  } catch {
    return false
  }
  return raw.includes(`\n${DISTILL_MARKER}\n`)
```

#### 缺口

- 真实宿主外层审批及多个会话写同一文件未知
  **影响**：可能需要人工恢复
  **进一步探讨**：只用隔离目录，记录生成前后差异

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 怎样衡量自动整理能否少做人工？

**研究主题**：效果与总成本、采用判断、新假设与验证

#### 完整回答

保存有版本历史的独立项目，准备重复的合成纠正，比较人工草拟与生成结果的修订量。另记派发次数、模型成本、应跳过情况及文件已写状态。默认开关生效于挂载，session disposed 路径仅从待处理表删除引用，旧任务的取消或回滚需要单独证明；发生未知落盘先按人工文件流程处理。

#### 证据与依据

**依据 1 · 源码核查**：[package.json:25-34](https://github.com/LoserFox/distill/blob/78a508c8839a0cd4205c95416905d7d5e2e2775e/package.json#L25-L34)

宿主依赖。

<details>
<summary>查看原文（10行）</summary>

```text
  "peerDependencies": {
    "@deepseek-ai/dsh-agent": "^0.1.0-rc.6",
    "@deepseek-ai/dsh-llm": "^0.0.1-rc.1",
    "@deepseek-ai/dsh-session": "^0.0.1-rc.1",
    "@deepseek-ai/dsh-skill": "^0.0.1-rc.1",
    "@deepseek-ai/dsh-subagent": "^0.0.1-rc.1",
    "@deepseek-ai/dsh-timeout": "^0.0.1-rc.1",
    "@deepseek-ai/dsh-tools": "^0.0.1-rc.1",
    "@deepseek-ai/cordis": "^4.0.1",
    "@deepseek-ai/schemastery": "^3.18.1"
```

</details>

**依据 2 · 源码核查**：[src/index.ts:171-194](https://github.com/LoserFox/distill/blob/78a508c8839a0cd4205c95416905d7d5e2e2775e/src/index.ts#L171-L194)

挂载开关和 disposed 路径。

<details>
<summary>查看原文（24行）</summary>

```text
export function apply(ctx: Context, config: Config = {}): void {
  const resolved = validateConfig(config)
  if (!resolved.enabled) return
  assertObjectJsonSchema(REVIEW_SCHEMA)
  const pending = new Map<string, Promise<void>>()

  ctx.on('agent/turn-stopping', ({ agent }: { agent: Agent }) => {
    const session = agent.session
    if (pending.has(session.id)) return
    const job = (async () => {
      try {
        await reviewOnce(ctx, resolved, agent, session)
      } catch (error) {
        ctx.logger.warn(`distill: review failed: ${errorMessage(error)}`)
      } finally {
        pending.delete(session.id)
      }
    })()
    pending.set(session.id, job)
  })

  ctx.on('session/disposed', (session) => {
    pending.delete(session.id)
  })
```

</details>

**依据 3 · 源码核查**：[src/index.ts:334-349](https://github.com/LoserFox/distill/blob/78a508c8839a0cd4205c95416905d7d5e2e2775e/src/index.ts#L334-L349)

截止及终止分支。

<details>
<summary>查看原文（16行）</summary>

```text
  using callDeadline = deadline(undefined, config.timeoutMs, 'DISTILL_TIMEOUT')
  const content: ContentBlock[] = [{ type: 'text', text: prompt }]
  const run = await ctx.subagents.start(config.providerName, {
    label: 'distill-review',
    prompt: content,
    parent: agent,
    signal: callDeadline.signal,
    agentOptions: { provider: target.provider, model: target.model, maxTokens: config.maxTokens },
    toolFilter: { allow: [SKILL_TOOL] },
    outputSchema: REVIEW_SCHEMA,
  })
  const result: SubagentResult = await run.result
  await run.dispose()
  if (result.stopReason !== 'completed') {
    ctx.logger.warn(`distill: review subagent ended with ${result.stopReason}`)
    return undefined
```

</details>

**依据 4 · 源码核查**：[src/index.ts:380-397](https://github.com/LoserFox/distill/blob/78a508c8839a0cd4205c95416905d7d5e2e2775e/src/index.ts#L380-L397)

文件动作依据。

<details>
<summary>查看原文（18行）</summary>

```text
  if (result.kind === 'none') return
  const filePath = resolveSkillPath(config, session.header.cwd, result.skill.name)
  const exists = await pathExists(filePath)
  if (result.action === 'create') {
    if (exists) {
      ctx.logger.info(`distill: skill "${result.skill.name}" already exists; skipping`)
      return
    }
  } else if (!exists) {
    ctx.logger.warn(`distill: proposed update for missing skill "${result.skill.name}"; skipping`)
    return
  } else if (!(await isOwnedSkill(filePath))) {
    ctx.logger.warn(`distill: proposed update for non-distill-owned skill "${result.skill.name}"; skipping`)
    return
  }
  await mkdir(dirname(filePath), { recursive: true })
  await writeFile(filePath, renderSkillFile(result.skill), { encoding: 'utf8' })
  ctx.logger.info(`distill: ${result.action === 'create' ? 'created' : 'updated'} skill "${result.skill.name}" at ${filePath}`)
```

</details>

#### 缺口

- 旧任务停用结果与成本未知
  **影响**：只观察先于广泛安装
  **进一步探讨**：用无敏点评估对照及验证退出

[返回分类](../../views/categories/RESEARCH-KNOWLEDGE.md) · [返回首页](../../../README.md)
