# Memory Bond

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)

源码版本：[fd7dc15](https://github.com/PersistentJZH/dsh-memory-bond/tree/fd7dc152efaa69a7913e8a8264432b73d0bed0f5)

<!-- BEGIN META -->
[![GitHub ★ 45](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=45&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/PersistentJZH/dsh-memory-bond) [![npm 30d 2,388](https://img.shields.io/static/v1?label=npm+30d&message=2%2C388&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-memory-bond) [![最新发布 2026-12-13](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-13&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-memory-bond)
<!-- END META -->

> **功能**：将项目记忆索引送入新会话，按模式管理读写。

> **亮点**：在提示组装时自动送达项目索引。[Q01](#research-q01)

> **主要限制**：存储异常后用户能否识别记忆缺失？[Q02](#research-q02)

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
  - [Q01 · 偏好如何送达？](#detail-section-11)
  - [Q02 · 模式切换和存储异常怎样降级？](#detail-section-12)
  - [Q03 · 是否值得开启？](#detail-section-13)
  - [Q04 · 正确率优势能否扩展到偏好变化？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：同项目用户跨会话沿用明确偏好。[Q01](#research-q01)

新会话手动粘贴偏好摘要。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 项目索引 | 新会话复用 | 依赖有效域 |
| 模式守卫 | 约束读写 | 在途结果待核 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| Node ≥22.18 | 是 | 运行 | 版本不满足 |
| 宿主提示接口 | 是 | 上下文 | 停用 |
| 评审 SDK | 回顾需要 | 整合 | 无自动回顾 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 准备 | 用户选择测试项目和全量模式 | 仅录合成偏好 |
| 验证 | 开新会话问同一主题 | 核对答案和索引 |
| 撤回 | 更改偏好再问 | 仍引用旧值则停用 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次使用 | 兼容宿主 | 整理样题 | 接口需确认 |
| 持续使用 | 模型与缓存 | 复查偏好 | 请求增加，费用未知 |
| 失败恢复 | 摘要副本 | 核对残留记录 | 回滚未知 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 显式偏好 | 作者报告473对274题 | 撤销效果 |
| 会话连续性 | 索引故障返回空 | 用户感知 |

> **思考**：存储异常后用户能否识别记忆缺失？[Q02](#research-q02)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：在提示组装时自动送达项目索引。[Q01](#research-q01)

前后校验代次，读索引异常可降级。

<a id="detail-section-5"></a>

### 1.4 主要限制

存储异常后用户能否识别记忆缺失？[Q02](#research-q02)

<a id="detail-section-6"></a>

### 1.5 使用建议

按同一批题核对账单后再扩大范围。[Q03](#research-q03)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

作者报告固定题收益，未独立复现。

- 已检查：作者 README、包清单、源码路径 src/index.ts、package.json、docs/benchmarks/prefeval-explicit/report-500.zh-CN.md 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：项目偏好送达与权限
- 下一步：未运行评测

**分析版本**

- **仓库**：[PersistentJZH/dsh-memory-bond](https://github.com/PersistentJZH/dsh-memory-bond)
- **版本号**：1.5.2（[固定提交 fd7dc15](https://github.com/PersistentJZH/dsh-memory-bond/tree/fd7dc152efaa69a7913e8a8264432b73d0bed0f5)）
- **版本日期**：2026-12-13（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

偏好反转题可以检验过期记忆是否抵消收益。[Q04](#research-q04)

未运行评测

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 17 | 1207 | — | — | 21837 |
| .js | source | 4 | 4618 | 4499 | 106 | — |
| .mjs | source | 24 | 6245 | 5973 | 139 | — |
| .cjs | source | 3 | 971 | 950 | 11 | — |
| .ts | source | 56 | 16672 | 15378 | 838 | — |
| .mjs | test | 5 | 291 | 275 | 5 | — |
| .ts | test | 27 | 14209 | 13457 | 173 | — |
| .cjs | test | 2 | 308 | 289 | 15 | — |

</details>

**活跃度**

[![Issue 未关闭 2](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=2&color=737b86&logo=github)](https://github.com/PersistentJZH/dsh-memory-bond/issues?q=is%3Aissue+is%3Aopen)

暂未获取：近30天新建、近30天关闭。

统计日期：2026-12-17。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：判断显式偏好跨会话复用是否值得额外请求。

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 偏好如何送达？

**研究主题**：场景与需求、贡献与相对优势、功能与机制

#### 完整回答

同项目新会话组装提示时，按代理取得域并加入记忆索引，同时注册审计和知识能力。相比每次粘贴偏好，索引随上下文送达，但用户仍须判断旧记录是否失效。

#### 证据与依据

**依据 1 · 源码核查**：[src/index.ts:168-184](https://github.com/PersistentJZH/dsh-memory-bond/blob/fd7dc152efaa69a7913e8a8264432b73d0bed0f5/src/index.ts#L168-L184)

按模式选取提示

<details>
<summary>查看原文（17行）</summary>

```text
  ctx.systemPrompt.section({
    name: 'project-memory:instructions',
    order: 20,
    interpolate: false,
    text: ({ agent }: { agent?: Agent } = {}) => {
      const copy = prompts[memory.promptLanguage(agent)]
      if (memory.assistantGeneration() === undefined) return copy.disabled
      if (!agent) return copy.system
      try {
        const domain = memory.domain(agent)
        const mode = domain && memory.projectMemoryMode(agent, domain)
        if (mode === 'readonly') return copy.readOnly
        return mode === 'all' ? copy.system : copy.temporary
      } catch { return copy.temporary }
    },
  })
  ctx.systemPrompt.context({
```

</details>

**依据 2 · 源码核查**：[src/index.ts:184-202](https://github.com/PersistentJZH/dsh-memory-bond/blob/fd7dc152efaa69a7913e8a8264432b73d0bed0f5/src/index.ts#L184-L202)

按域取索引并挂审计

<details>
<summary>查看原文（19行）</summary>

```text
  ctx.systemPrompt.context({
    name: indexName,
    order: 20,
    interpolate: false,
    text: ({ agent }: { agent?: Agent }) => {
      // The host does not wrap a context provider's text() in a try/catch (assemble() calls it
      // directly), so a store failure here must degrade to an empty contribution, not fail the
      // whole prompt assembly for every provider in this step.
      try {
        const d = memory.domain(agent)
        return d && agent ? memory.index(agent, d, true).text : ''
      } catch (error) {
        ctx.logger.warn('项目记忆索引暂不可用：' + (error instanceof Error ? error.message : String(error)))
        return ''
      }
    },
  })
  const { expanded, requestedSource, shownSearchRows, executed, blocked, wrote } = registerAudit(memory, isAgentLoopRequest)
  registerKnowledge(ctx, memory, expanded, { executed, blocked })
```

</details>

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 模式切换和存储异常怎样降级？

**研究主题**：工程质量与复用、缺陷与关键质疑

#### 完整回答

临时模式限制读取，全量模式才准写。执行后还核对代次和模式，不能据此推断在途写入可回滚。索引异常只警告并返回空串，会话继续时可能没有记忆。

#### 证据与依据

**依据 1 · 源码核查**：[src/index.ts:190-198](https://github.com/PersistentJZH/dsh-memory-bond/blob/fd7dc152efaa69a7913e8a8264432b73d0bed0f5/src/index.ts#L190-L198)

异常返回空文本

```text
      // directly), so a store failure here must degrade to an empty contribution, not fail the
      // whole prompt assembly for every provider in this step.
      try {
        const d = memory.domain(agent)
        return d && agent ? memory.index(agent, d, true).text : ''
      } catch (error) {
        ctx.logger.warn('项目记忆索引暂不可用：' + (error instanceof Error ? error.message : String(error)))
        return ''
      }
```

**依据 2 · 源码核查**：[src/index.ts:228-252](https://github.com/PersistentJZH/dsh-memory-bond/blob/fd7dc152efaa69a7913e8a8264432b73d0bed0f5/src/index.ts#L228-L252)

工具前后检查访问状态

<details>
<summary>查看原文（25行）</summary>

```text
    const allowed = (mode: ProjectMemoryMode) => access === 'write' ? mode === 'all' : mode !== 'temporary'
    registerConditionalTool(ctx, {
      name,
      ...contract,
      output,
      async execute(args: Input, exec: Execution) {
        const reply = (value: unknown) => JSON.stringify(name === 'project_memory_propose' && value && typeof value === 'object'
          ? proposalReply(value, memory.promptLanguage(exec.agent)) : value)
        const agent = exec.agent
        if (!agent) return reply({ status: 'unavailable' })
        try {
          const generation = memory.assistantGeneration()
          if (generation === undefined) return reply({ status: 'memory_disabled' })
          const domain = memory.domain(agent)
          if (!domain) return reply({ status: 'unavailable' })
          const state = memory.projectMemoryState(agent, domain)
          if (!allowed(state.mode)) return reply({ status: 'memory_disabled' })
          const result = await run(args, agent, exec.callId, generation, domain, exec.signal)
          const current = memory.domain(agent)
          if (!current || current.id !== domain.id || current.root !== domain.root || current.cwd !== domain.cwd)
            return reply({ status: 'unavailable' })
          const live = memory.projectMemoryState(agent, current)
          if (memory.assistantGeneration() !== generation || live.generation < 0) return reply({ status: 'memory_disabled' })
          if (live.mode !== state.mode || live.generation !== state.generation)
            return reply(onModeChange?.(result) ?? { status: 'memory_disabled' })
```

</details>

#### 缺口

- 切换时已开始的写入结果未知
  **影响**：可能留下非预期记录
  **进一步探讨**：用合成偏好切换模式再核对存储

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 是否值得开启？

**研究主题**：依赖、兼容与流程、效果与总成本、采用判断

#### 完整回答

Node 至少 22.18，宿主缺提示接口会停用，缺评审 SDK 时不挂回顾和整合。作者同题报告开启时请求从 1000 增至 2070，缓存结构不同，不能直接换算费用。

#### 证据与依据

**依据 1 · 源码核查**：[package.json:48-53](https://github.com/PersistentJZH/dsh-memory-bond/blob/fd7dc152efaa69a7913e8a8264432b73d0bed0f5/package.json#L48-L53)

运行版本

```text
    "dsh": "^0.2.2-rc.3 || ^0.3.0-alpha.1",
    "node": ">=22.18"
  },
  "dsh": {
    "bundle": {
      "patch": "./cordis.patch.yml"
```

**依据 2 · 源码核查**：[src/index.ts:86-99](https://github.com/PersistentJZH/dsh-memory-bond/blob/fd7dc152efaa69a7913e8a8264432b73d0bed0f5/src/index.ts#L86-L99)

检查接口

<details>
<summary>查看原文（14行）</summary>

```text
  if (typeof ctx.tools.register !== 'function' || typeof ctx.tools.guard !== 'function')
    return unavailable('tools.register and tools.guard')
  if (typeof ctx.systemPrompt.section !== 'function' || typeof ctx.systemPrompt.context !== 'function')
    return unavailable('systemPrompt.section and systemPrompt.context')
  let hostRequire: NodeJS.Require
  try {
    hostRequire = createRequire(profileContext.installAnchor)
    const llm = hostRequire('@deepseek-ai/dsh-llm')
    if (typeof llm?.isAgentLoopRequest !== 'function') return unavailable('@deepseek-ai/dsh-llm.isAgentLoopRequest')
    isAgentLoopRequest = llm.isAgentLoopRequest
    if (typeof llm.createUserMessage === 'function' && typeof llm.BlockAssembler === 'function' &&
      typeof llm.BlockAssembler.prototype?.push === 'function' && typeof llm.BlockAssembler.prototype?.blocks === 'function')
      reviewSdk = llm
  } catch {
```

</details>

**依据 3 · 源码核查**：[src/index.ts:114-122](https://github.com/PersistentJZH/dsh-memory-bond/blob/fd7dc152efaa69a7913e8a8264432b73d0bed0f5/src/index.ts#L114-L122)

有条件注册复盘

```text
  const hostIssues = reviewSdk ? [] : ['model_review_sdk_unavailable']
  if (hostIssues.length) ctx.logger.warn('Memory Bond automatic writes and background review need the host model SDK. See /project-memory status.')
  const memory = new ProjectMemory(ctx, profile, { ...config, ...indexLimits(config) }, appendPluginRecord, reviewSdk)
  ctx.on('agent/inbox/claimed', ({ agent, message, turn }) => {
    try { memory.captureTask(agent, message, turn) } catch { /* A failed scope read leaves the ordinary search hint available. */ }
  })
  memory.retrieval.vectors.start()
  const stopReview = reviewSdk && registerTurnReview(memory, reviewSdk)
  const stopConsolidation = reviewSdk && registerConsolidation(memory, reviewSdk)
```

**依据 4 · 作者声明**：[docs/benchmarks/prefeval-explicit/report-500.zh-CN.md:70-73](https://github.com/PersistentJZH/dsh-memory-bond/blob/fd7dc152efaa69a7913e8a8264432b73d0bed0f5/docs/benchmarks/prefeval-explicit/report-500.zh-CN.md#L70-L73)

两组用量

```text
| 组别 | 请求数 | 带用量记录 | 缓存命中输入 tokens | 缓存未命中输入 tokens | 输出 tokens |
| --- | ---: | ---: | ---: | ---: | ---: |
| Bond 开启 | 2,070 | 2,070 | 3,595,392 | 795,976 | 115,422 |
| Bond 关闭 | 1,000 | 1,000 | 0 | 139,919 | 85,688 |
```

#### 缺口

- 个人项目实际费用未知
  **影响**：高频对话预算可能超出
  **进一步探讨**：记录两组同任务净费用

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 正确率优势能否扩展到偏好变化？

**研究主题**：新假设与验证

#### 完整回答

作者报告显式题多答对199题，也有8题仅关闭组正确。加入撤回或反转偏好的后续会话，对照手工摘要组，若旧偏好误用率更高则不宜自动延续。

#### 证据与依据

**依据 1 · 作者声明**：[docs/benchmarks/prefeval-explicit/report-500.zh-CN.md:1-14](https://github.com/PersistentJZH/dsh-memory-bond/blob/fd7dc152efaa69a7913e8a8264432b73d0bed0f5/docs/benchmarks/prefeval-explicit/report-500.zh-CN.md#L1-L14)

作者配对结果

<details>
<summary>查看原文（14行）</summary>

```text
# PrefEval 显式偏好跨会话评测

同一批 500 道题，DeepSeek Flash 在 Bond 开启时答对 **473/500（94.6%）**，关闭时答对 **274/500（54.8%）**，开启组高出 **39.8 个百分点**。

![同一批 500 道题，开启组正确率 94.6%，关闭组正确率 54.8%](results-500.png)

[逐题答案、送达与用量](results-500.json) · [固定题单与选项排列](sample-500.json) · [English](report-500.md)

| 同一道题的配对结果 | 题数 |
| --- | ---: |
| 两组都答对 | 266 |
| 仅开启组答对 | 207 |
| 仅关闭组答对 | 8 |
| 两组都答错 | 19 |
```

</details>

**依据 2 · 作者声明**：[docs/benchmarks/prefeval-explicit/report-500.zh-CN.md:62-64](https://github.com/PersistentJZH/dsh-memory-bond/blob/fd7dc152efaa69a7913e8a8264432b73d0bed0f5/docs/benchmarks/prefeval-explicit/report-500.zh-CN.md#L62-L64)

评测环境

```text
- 两组均在桌面 DeepSeek Harness `0.2.2-rc.5` 上通过 `deepseek-account` 调用 `deepseek-flash`，关闭思考，每次前台请求最多输出 1,536 tokens。开启组加载默认配置的 Memory Bond。每道题交替先跑开启组或关闭组。[插件构建 v1.2.0](https://github.com/PersistentJZH/dsh-memory-bond/commit/c29a6e592a8f3c040c0b8a683ffab3545bde9600)
- 每道题的每个组都有独立的 profile 和临时仓库。第一会话接收用户偏好原文，写入阶段结束后，第二个新会话只接收题干、打乱的选项和答题格式。关闭组也在第一会话接收相同偏好。两会话之间无填充轮次，因此结果对应单条显式偏好的跨会话使用。
- 标准答案仅供离线评分。评分程序读取第一个有效的选项标签并与题库答案比对，未给出有效标签则记错。开启组有 500/500 个回答恰好给出一个有效标签，关闭组为 499/500。唯一未带标签的回答出现在 `education_learning_styles-010`，关闭组只答了 B，标准答案为 C。接受该字母作为答案也不影响总分。[上游标准答案规则](https://github.com/amazon-science/PrefEval/blob/50795054b5ff5f418d2b768a331d71e480f93331/utils/utils_mcq.py#L94-L106)
```

#### 缺口

- 未独立复现且撤销题效果未知
  **影响**：无法外推长期使用
  **进一步探讨**：对最新偏好匿名评分并核对送达记录

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)
