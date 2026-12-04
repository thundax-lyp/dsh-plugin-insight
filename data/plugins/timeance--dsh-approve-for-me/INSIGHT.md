# DSH Approve for Me

[返回分类](../../views/categories/INFRASTRUCTURE.md) · [返回首页](../../../README.md)

源码版本：[1c5f901](https://github.com/timeance/dsh-approve-for-me/tree/1c5f901967df1b43236f54ca0b3e2f00a718adc7)

<!-- BEGIN META -->
[![GitHub ★ 21](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=21&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/timeance/dsh-approve-for-me) [![npm 30d 1,104](https://img.shields.io/static/v1?label=npm+30d&message=1%2C104&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-approve-for-me) [![最新发布 2026-11-06](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-06&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-approve-for-me)
<!-- END META -->

> **功能**：为 DSH 沙箱扩权请求提供规则检查和可选模型复核，无法判断时沿用宿主人工审批。

> **亮点**：将一次权限申请与当前工具执行联系，条件不足时继续走原生审批。设置与复核执行分开管理。[Q02](#research-q02) [Q03](#research-q03)

> **主要限制**：命令匹配和显式许可均不能覆盖未知副作用。运行中设置、复核模型和旧宿主需要实际证据，不能从源码等级升级为安全验收。[Q02](#research-q02) [Q03](#research-q03)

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
  - [Q01 · 相对原生人工审批，安装后的默认变化是什么？](#detail-section-11)
  - [Q02 · 一次许可与当前操作的绑定和回退怎样成立？](#detail-section-12)
  - [Q03 · 模型、配置页和卸载分别改变什么状态？](#detail-section-13)
  - [Q04 · 怎样判断减少审批工作是否值得改变人工边界？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：频繁处理 DSH 沙箱审批的开发者关心重复操作的判断成本，并需要把敏感或外部副作用留给人确认。[Q01](#research-q01)

以宿主原生逐次人工审批为基线，用户在实际请求上下文中核对目标与后果。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 单次请求复核 | 把当前工具扩权交给条件检查 | 只给单次结果，不负责执行结果 |
| 模型复核 | 对已匹配请求增加一层判断 | 需有效 provider，未知或失败回人工 |
| 设置接线 | 维护 profile 的复核配置 | 使用宿主认证连接和配置修订 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| 匹配的 DSH 宿主与活动 profile | 是 | 安装插件与审批监听 | 原生审批或无插件界面 |
| 当前工具请求与有效设置 | 参加判断时需要 | 将本次请求与执行关联 | 继续原生审批 |
| 模型路线与有效配置 | 仅模型复核 | 得到受限复核结果 | 无法判断时回人工 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 观察 | 操作者保留原生模式，核对脱敏历史审批 | 确认重复任务、范围及现有回执 |
| 比较 | 在现有说明中核对固定预设和回落条件 | 遇到未知或外发条件时维持人工 |
| 退出 | 既有安装在目标 profile 恢复原生人工并卸载重启 | 宿主配置和人工审批均可复核 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次 | 配置校验投入未测 | 确认宿主版本和预设 | 默认不启用任何规则 |
| 持续 | 复核模型用量和等待未知 | 维护规则、查看当前请求与 provider | 随版本和上下文变化 |
| 失败恢复 | 重复复核开销未知 | 恢复原生权限并确认列表 | 停用具体 profile |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 回落与控制 | 入口保留人工后续 | 真实宿主提示、配置兼容 |
| 减少点击 | 确定请求可能返回单次许可 | 有效减少量或误放行率 |
| 退出 | 注销及等待活动复核 | 不同版本实机行为 |

> **思考**：命令匹配和显式许可均不能覆盖未知副作用。运行中设置、复核模型和旧宿主需要实际证据，不能从源码等级升级为安全验收。[Q02](#research-q02) [Q03](#research-q03)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：将一次权限申请与当前工具执行联系，条件不足时继续走原生审批。设置与复核执行分开管理。[Q02](#research-q02) [Q03](#research-q03)

事件上下文和活动请求标识用于缩小授权范围，失败直接回审批后续；模型复核生命周期也受取消约束。[Q02](#research-q02) [Q03](#research-q03)

<a id="detail-section-5"></a>

### 1.4 主要限制

命令匹配和显式许可均不能覆盖未知副作用。运行中设置、复核模型和旧宿主需要实际证据，不能从源码等级升级为安全验收。[Q02](#research-q02) [Q03](#research-q03)

<a id="detail-section-6"></a>

### 1.5 使用建议

先保留原生人工方式，只通过既有脱敏记录确认实际需求和责任边界。凭据、权限变化或外部副作用应由人审；旧安装需在对应 profile 恢复原生设置后重启核对。[Q04](#research-q04)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定源码支持默认空规则、请求关联、回退和卸载接线。未执行目标、安装、权限升级或模型调用。

- 已检查：作者 README、包清单、源码路径 cordis.patch.yml、src/core/defaults.ts、src/index.ts、README.md、src/core/reviewer.ts、src/settings-remote-host.ts 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：只做防御性源码研究。没有安装、启动、复现任何规避或执行审批、模型及外部动作。
- 下一步：在操作者有授权的条件下对照既有脱敏审批记录与本轮代码的默认/退出判断，重点观察不确定情况的人工反馈。

**分析版本**

- **仓库**：[timeance/dsh-approve-for-me](https://github.com/timeance/dsh-approve-for-me)
- **版本号**：0.3.3（[固定提交 1c5f901](https://github.com/timeance/dsh-approve-for-me/tree/1c5f901967df1b43236f54ca0b3e2f00a718adc7)）
- **版本日期**：2026-11-25（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

待验证的审阅记录可显示适用范围和回落原因，比较能否减少用户误解审批状态及查证时间。[Q04](#research-q04)

在操作者有授权的条件下对照既有脱敏审批记录与本轮代码的默认/退出判断，重点观察不确定情况的人工反馈。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 4 | 518 | — | — | 4475 |
| .mjs | source | 2 | 155 | 140 | 5 | — |
| .tsx | source | 1 | 438 | 411 | 1 | — |
| .ts | source | 23 | 3752 | 3211 | 234 | — |
| .ts | test | 14 | 2742 | 2510 | 22 | — |

</details>

**活跃度**

[![Issue 未关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/timeance/dsh-approve-for-me/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 1](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=1&color=737b86&logo=github)](https://github.com/timeance/dsh-approve-for-me/issues?q=is%3Aissue+created%3A2026-11-04T02%3A02%3A20.740Z..2026-12-04T02%3A02%3A20.740Z) [![近30天关闭 1](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=1&color=737b86&logo=github)](https://github.com/timeance/dsh-approve-for-me/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-04T02%3A02%3A20.740Z..2026-12-04T02%3A02%3A20.740Z)



统计日期：2026-12-04。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：插件对一次沙箱扩权增加了哪些条件，什么情况应保留人工，如何确认退回原审批模式？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 相对原生人工审批，安装后的默认变化是什么？

**研究主题**：场景与需求、贡献与相对优势、依赖、兼容与流程

#### 完整回答

目标是反复遇到沙箱审批、希望减少低风险任务中停顿的 DSH 操作者。固定补丁组合新的 Access 预设，该预设底层仍是 workspace-write 且 ask；设置文档默认复核模式并不意味着自动放行，命令前缀列表为空，未命中即交给宿主。宿主入口还检查本次请求的活动预设，装上包而继续用原生方式时仍沿原路径。相较所有请求由用户逐一确认，插件增加的条件是过滤确定的当前请求，并在满足全部条件时给出单次许可。长期维持审批责任、可核对现场和使用范围仍需要操作者。

#### 证据与依据

**依据 1 · 源码核查**：[cordis.patch.yml:1-21](https://github.com/timeance/dsh-approve-for-me/blob/1c5f901967df1b43236f54ca0b3e2f00a718adc7/cordis.patch.yml#L1-L21)

预设仍要求宿主审批，另挂起宿主组件。

<details>
<summary>查看原文（21行）</summary>

```text
- id: permission
  config:
    presets:
      read-only:
        sandbox: read-only
        approval: ask
      workspace-write:
        sandbox: workspace-write
        approval: ask
      approve-for-me:
        sandbox: workspace-write
        approval: ask
        name: Approve for me
        description: Review sandbox escalation with deterministic rules and an optional reviewer model.
      danger-full-access:
        sandbox: danger-full-access
        approval: never

- insert:
    - id: approve-for-me
      name: dsh-approve-for-me
```

</details>

**依据 2 · 源码核查**：[src/core/defaults.ts:4-18](https://github.com/timeance/dsh-approve-for-me/blob/1c5f901967df1b43236f54ca0b3e2f00a718adc7/src/core/defaults.ts#L4-L18)

默认前缀规则为空，模式及限额同时声明。

<details>
<summary>查看原文（15行）</summary>

```text
export const APPROVE_FOR_ME_DEFAULTS = {
  version: 1,
  mode: "rules-and-llm",
  rules: {
    commandPrefixes: [],
    reviewerInstructions: "",
  },
  reviewer: {
    timeoutMs: 30_000,
  },
  limits: {
    trustedTranscriptChars: 12_000,
    untrustedToolDataChars: 8_000,
    reviewerOutputChars: 2_000,
  },
```

</details>

**依据 3 · 源码核查**：[src/index.ts:408-436](https://github.com/timeance/dsh-approve-for-me/blob/1c5f901967df1b43236f54ca0b3e2f00a718adc7/src/index.ts#L408-L436)

读取当前会话预设，规则不匹配走宿主后续。

<details>
<summary>查看原文（29行）</summary>

```text
  const disposeApproval = ctx.on('approval/request', async (request, next): Promise<ApprovalOutcome> => {
    if (lifetime.signal.aborted) return next()
    let capturedSettings: ApprovalSettings
    let activePreset: boolean
    try {
      capturedSettings = settingsSource()
      activePreset = currentPermissionPreset(ctx, request.agent.session) === 'approve-for-me'
    } catch {
      return next()
    }
    if (!activePreset) return next()
    if (request.signal?.aborted === true) return next()

    let escalation: AssociatedEscalation | undefined
    let settings: ApprovalSettings | undefined
    try {
      escalation = associateEscalation(ctx, executions.getStore(), request)
      const parsed = parseApprovalSettings(capturedSettings)
      if (parsed.ok) settings = parsed.settings
    } catch {
      return next()
    }
    if (escalation === undefined || settings === undefined) return next()

    const risk = detectFixedHighRisk(escalation.command, escalation.tool)
    if (risk.status !== 'safe') return next()
    const rules = evaluateCommandRules(escalation.command, escalation.tool, settings.rules.commandPrefixes)
    if (rules.status !== 'matched') return next()
    if (settings.mode === 'rules-only') return 'allowed-once'
```

</details>

#### 缺口

- 未运行真实宿主验证默认请求的回落结果
  **影响**：不能仅从配置推断所有版本下的实际提示
  **进一步探讨**：用预先记录的无敏感审批样本与原生观察对照，不放宽权限

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 一次许可与当前操作的绑定和回退怎样成立？

**研究主题**：功能与机制、缺陷与关键质疑、工程质量与复用

#### 完整回答

工具执行事件的局部上下文用于关联随后审批。宿主验证当前 Agent、callId、工具类型和请求理由与当前执行对应，且这是相对会话政策更宽的权限请求。设置或关联不能解析、命令风险不清、规则未匹配时交回后续审批；风险规则只允许进入下一道门，无法证明所有副作用已知。真正返回的是针对一次审批的 allowed-once。它不直接执行命令、也不应被用作该命令无副作用或执行成功的依据。涉及凭据、文件或权限变更、对外发布或来源不确定的操作仍需要操作者检查具体目标和后果。

#### 证据与依据

**依据 1 · 源码核查**：[src/index.ts:172-196](https://github.com/timeance/dsh-approve-for-me/blob/1c5f901967df1b43236f54ca0b3e2f00a718adc7/src/index.ts#L172-L196)

关联当前执行及权限请求的一致性条件。

<details>
<summary>查看原文（25行）</summary>

```text
function associateEscalation(
  ctx: Context,
  execution: ToolDispatchExecution | undefined,
  request: ApprovalRequest,
): AssociatedEscalation | undefined {
  if (execution === undefined || execution.agent === undefined) return undefined
  if (execution.agent !== request.agent) return undefined
  if (request.callId === undefined || execution.callId !== request.callId) return undefined
  if (execution.name !== request.toolName) return undefined

  const tool = shellTool(execution.name)
  if (tool === undefined || !isRecord(execution.arguments)) return undefined
  const requested = escalationTarget(execution.arguments.sandbox_permissions)
  const command = execution.arguments.command
  const justification = execution.arguments.justification
  if (requested === undefined || typeof command !== 'string' || command.trim().length === 0) return undefined
  if (typeof justification !== 'string'
    || justification.trim().length === 0
    || justification.length > MAX_JUSTIFICATION_CHARS) return undefined
  if (request.reason !== `escalate sandbox to ${requested}: ${justification}`) return undefined

  const current = ctx.sandboxPolicy.resolve({ session: request.agent.session }).mode
  if (!(WIDER_MODES[current] ?? []).includes(requested)) return undefined
  return { execution, tool, command, justification, requested }
}
```

</details>

**依据 2 · 源码核查**：[src/index.ts:394-400](https://github.com/timeance/dsh-approve-for-me/blob/1c5f901967df1b43236f54ca0b3e2f00a718adc7/src/index.ts#L394-L400)

工具事件的局部上下文保留当前调用。

```text
  const executions = new AsyncLocalStorage<ToolDispatchExecution>()
  const lifetime = new AbortController()
  const activeReviews = new Set<Promise<unknown>>()

  ctx.on('tools/execute', (execution, next) => (
    executions.run(execution, () => next())
  ), { prepend: true })
```

**依据 3 · 源码核查**：[src/index.ts:418-448](https://github.com/timeance/dsh-approve-for-me/blob/1c5f901967df1b43236f54ca0b3e2f00a718adc7/src/index.ts#L418-L448)

设置、关联、风险、规则及模型层失败都回到审批后续。

<details>
<summary>查看原文（31行）</summary>

```text
    if (!activePreset) return next()
    if (request.signal?.aborted === true) return next()

    let escalation: AssociatedEscalation | undefined
    let settings: ApprovalSettings | undefined
    try {
      escalation = associateEscalation(ctx, executions.getStore(), request)
      const parsed = parseApprovalSettings(capturedSettings)
      if (parsed.ok) settings = parsed.settings
    } catch {
      return next()
    }
    if (escalation === undefined || settings === undefined) return next()

    const risk = detectFixedHighRisk(escalation.command, escalation.tool)
    if (risk.status !== 'safe') return next()
    const rules = evaluateCommandRules(escalation.command, escalation.tool, settings.rules.commandPrefixes)
    if (rules.status !== 'matched') return next()
    if (settings.mode === 'rules-only') return 'allowed-once'

    const review = reviewWithModel(ctx, request, escalation, settings, lifetime.signal)
    activeReviews.add(review)
    let allowed = false
    try {
      allowed = await review
    } catch {
      allowed = false
    } finally {
      activeReviews.delete(review)
    }
    return allowed ? 'allowed-once' : next()
```

</details>

**依据 4 · 作者声明**：[README.md:165-175](https://github.com/timeance/dsh-approve-for-me/blob/1c5f901967df1b43236f54ca0b3e2f00a718adc7/README.md#L165-L175)

作者解释风险类别与人的最终职责。

<details>
<summary>查看原文（11行）</summary>

```text
## 审批与安全边界

插件按以下顺序处理请求：

1. 确认当前 Access preset 为 `approve-for-me`。
2. 将 Shell 或 PowerShell 扩权请求严格关联到当前工具调用。
3. 执行固定高风险检查；风险不明或检查不通过时转人工审批。
4. 检查每个命令分段是否匹配对应工具的前缀规则。
5. 按 `mode` 决定是否调用模型复核；通过时只返回一次 `allowed-once`。

高风险检查覆盖解析失败、文件或权限修改、系统和包管理变更、Git/GitHub 写操作、凭据访问、动态执行和外部写入等常见情况。这些检查不能证明未命中的命令一定安全，也不会直接拒绝高风险命令；最终决定仍交给用户。
```

</details>

#### 缺口

- 未实测真实宿主不同代际下的并发、取消及审批路由
  **影响**：源码门禁不能证明所有请求正确绑定或风险完备
  **进一步探讨**：只读复核保守条件和固定版本的实际宿主日志，不生成规避请求

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 模型、配置页和卸载分别改变什么状态？

**研究主题**：功能与机制、依赖、兼容与流程、缺陷与关键质疑

#### 完整回答

模型复核取显式配置或沿用会话 provider 和模型，输入包含受限会话上下文和结构化工具数据。常见凭据格式会按文本规则遮盖，但不能保证没有个人信息或私有素材。新宿主走无工具的模型流，旧路径启动受限复核代理；只在明确许可且未取消后通过，旧路径还要求代理释放成功。设置页经宿主 Connection 读写设置并传入 expectedRevision，机密字段描述由宿主服务脱敏；配置页不是审批执行层。停用时入口先注销审批处理器，再取消生命周期并等待活动复核 settle。浏览器刷新不能替代宿主重启，也不表示其他 profile 已退出。

#### 证据与依据

**依据 1 · 源码核查**：[src/index.ts:293-325](https://github.com/timeance/dsh-approve-for-me/blob/1c5f901967df1b43236f54ca0b3e2f00a718adc7/src/index.ts#L293-L325)

provider、最小输入构建和复核取消边界。

<details>
<summary>查看原文（33行）</summary>

```text
  request: ApprovalRequest,
  escalation: AssociatedEscalation,
  settings: ApprovalSettings,
  lifetime: AbortSignal,
): Promise<boolean> {
  const reviewer = settings.reviewer
  const requestConfig = request.agent.session.requestHeader()?.config
  const provider = reviewer?.provider ?? requestConfig?.provider
  const model = reviewer?.model ?? requestConfig?.model
  if (provider === undefined || model === undefined) return false
  const reviewerTimeoutMs = reviewer?.timeoutMs
    ?? APPROVE_FOR_ME_DEFAULTS.reviewer.timeoutMs
  const prompt = buildReviewerPrompt({
    reviewerInstructions: settings.rules.reviewerInstructions,
    trustedTranscript: trustedTranscript(request.agent),
    untrustedRequest: {
      toolName: escalation.execution.name,
      command: escalation.command,
      justification: escalation.justification,
      reason: request.reason ?? '',
    },
    limits: settings.limits,
  })
  if (!prompt.ok || prompt.messages.length !== 2) return false
  const persona = prompt.messages[0]
  const userPrompt = prompt.messages[1]
  if (persona?.role !== 'system' || userPrompt?.role !== 'user') return false

  const timeout = new AbortController()
  const timer = setTimeout(() => {
    timeout.abort(new Error('approve-for-me reviewer timed out'))
  }, reviewerTimeoutMs)
  const signal = fusedSignal(escalation.execution, request, lifetime, timeout.signal)
```

</details>

**依据 2 · 源码核查**：[src/index.ts:329-376](https://github.com/timeance/dsh-approve-for-me/blob/1c5f901967df1b43236f54ca0b3e2f00a718adc7/src/index.ts#L329-L376)

新旧两条复核通路，明确许可及生命周期检查。

<details>
<summary>查看原文（48行）</summary>

```text
  try {
    if (signal.aborted) return false
    // New activations inherit tools and context; a direct LLM call does not.
    const legacy = ctx.subagents as unknown as {
      start?: (provider: string, request: unknown) => Promise<SubagentRun>
    }
    if (typeof legacy.start !== 'function') {
      const allowed = await reviewStream(ctx.llm.stream({
        provider, model, system: persona.content,
        messages: [createUserMessage({
          source: { kind: 'user' }, content: [{ type: 'text', text: userPrompt.content }],
        })],
        tools: [], temperature: 0, maxTokens: REVIEWER_MAX_TOKENS, signal,
      }), settings.limits.reviewerOutputChars, signal)
      return allowed && !signal.aborted
    }
    run = await legacy.start('spawn', {
      parent: request.agent,
      label: 'approve-for-me reviewer',
      signal,
      persona: persona.content,
      prompt: [{ type: 'text', text: userPrompt.content }],
      agentOptions: {
        provider,
        model,
        maxTokens: REVIEWER_MAX_TOKENS,
        approveForMeReviewer: true,
      },
      toolFilter: { allow: [] },
      outputSchema: REVIEWER_OUTPUT_SCHEMA,
    })
    const result = await run.result
    if (result.stopReason !== 'completed') return false
    allowCandidate = reviewerOutput(result.structured, settings.limits.reviewerOutputChars)?.decision === 'allow'
  } catch {
    return false
  } finally {
    if (run !== undefined) {
      try {
        await run.dispose()
        disposed = true
      } catch {
        disposed = false
      }
    }
    clearTimeout(timer)
  }
  return allowCandidate && disposed && !signal.aborted
```

</details>

**依据 3 · 源码核查**：[src/core/reviewer.ts:128-142](https://github.com/timeance/dsh-approve-for-me/blob/1c5f901967df1b43236f54ca0b3e2f00a718adc7/src/core/reviewer.ts#L128-L142)

常见凭据处理与截断存在具体实现。

<details>
<summary>查看原文（15行）</summary>

```text
export function sanitizeUntrustedText(value: string, maxChars: number): SanitizedText {
  if (!isValidLimit(maxChars)) {
    return { text: REDACTION, truncated: true, originalLength: value.length };
  }
  const truncated = value.length > maxChars;
  const boundedSource = truncated ? value.slice(0, maxChars + 2_048) : value;
  const redacted = applyRedactions(boundedSource);
  if (redacted.length <= maxChars && !truncated) {
    return { text: redacted, truncated: false, originalLength: value.length };
  }
  return {
    text: `${redacted.slice(0, maxChars - TRUNCATION_MARKER.length)}${TRUNCATION_MARKER}`,
    truncated: true,
    originalLength: value.length,
  };
```

</details>

**依据 4 · 源码核查**：[src/settings-remote-host.ts:114-143](https://github.com/timeance/dsh-approve-for-me/blob/1c5f901967df1b43236f54ca0b3e2f00a718adc7/src/settings-remote-host.ts#L114-L143)

设置 bridge 使用当前 Connection、脱敏描述与修订参数。

<details>
<summary>查看原文（30行）</summary>

```text
/** Settings bridge on the authenticated Connection channel; the approval core remains independent of Web. */
export class ApproveForMeSettingsRemote extends Service {
  static inject = ['settings', 'connection']

  constructor(ctx: Context) {
    super(ctx, 'approveForMeSettings')
    registerConnectionRpc(ctx, RPC_CHANNEL, this.dispatch)
  }

  describe(): ApproveForMeSettingsDescriptor {
    const descriptor = this.ctx.settings.describe({ redactSecrets: true })
      .find(candidate => String(candidate.ns) === APPROVE_FOR_ME_SETTINGS_NAMESPACE)
    return {
      writable: this.ctx.settings.writable,
      ...(descriptor === undefined ? {} : { view: remoteView(descriptor) }),
    }
  }

  async mutate(
    ops: readonly ApproveForMeSettingsPathOp[],
    expectedRevision?: number,
  ): Promise<ApproveForMeSettingsDescriptor> {
    await (this.ctx.settings as unknown as {
      mutate(namespace: string, ops: readonly SettingsPathOp[], expectedRevision?: number): Promise<unknown>
    }).mutate(
      APPROVE_FOR_ME_SETTINGS_NAMESPACE,
      ops as readonly SettingsPathOp[],
      expectedRevision,
    )
    return this.describe()
```

</details>

**依据 5 · 源码核查**：[src/index.ts:451-461](https://github.com/timeance/dsh-approve-for-me/blob/1c5f901967df1b43236f54ca0b3e2f00a718adc7/src/index.ts#L451-L461)

退出先注销，再取消并等待活动复核。

<details>
<summary>查看原文（11行）</summary>

```text
  ctx.effect(() => async () => {
    let disposerError: unknown
    try {
      disposeApproval()
    } catch (error: unknown) {
      disposerError = error
    }
    lifetime.abort(new Error('approve-for-me plugin disposed'))
    await Promise.allSettled([...activeReviews])
    if (disposerError !== undefined) throw disposerError
  }, 'approve-for-me review lifecycle')
```

</details>

#### 缺口

- 模型隐私、取消与旧宿主隔离未实际运行核查
  **影响**：不能把脱敏描述和模型约束当作外部保密保证
  **进一步探讨**：已有授权环境保留人工，查看实际 provider、配置与停用状态的证据

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 怎样判断减少审批工作是否值得改变人工边界？

**研究主题**：效果与总成本、采用判断、新假设与验证

#### 完整回答

现阶段保留原生人工审批。操作者可只用历史脱敏片段和当时人工结论来观察出现频率，以及是否真有重复的低风险类别。初次需核对 profile、兼容和设置，对模型路线还需考虑外发及用量；持续需反复审视规则对当前工作区的含义，失败恢复要确认宿主保留原提示，无法独立核对的权限扩张回人工控制。源码可推导的未验证设计是在审查记录显示选择条件、回落类别与活动配置版本，减少用户不清楚为什么仍需人工或已给出许可的情况。若说明与宿主状态对不上，或用户因摘要误放行，应保留原有流程。

#### 证据与依据

**依据 1 · 作者声明**：[README.md:177-189](https://github.com/timeance/dsh-approve-for-me/blob/1c5f901967df1b43236f54ca0b3e2f00a718adc7/README.md#L177-L189)

原生审批、插件与全权限的作者定位及数据路线。

<details>
<summary>查看原文（13行）</summary>

```text
| Access 方式 | 沙箱扩权行为 |
| --- | --- |
| Harness 原生审批 | 每次扩权都询问用户 |
| `Approve for me` | 执行固定检查和规则，可选调用模型；不确定时询问用户 |
| `Full access` | 关闭沙箱审批边界 |

### 模型、数据与设置权限

- 复核输入包含当前扩权请求、关联工具调用和有长度上限的会话记录。可信说明与不可信工具数据分开处理，并清理常见凭据格式。
- 复核不提供工具。DSH 0.2 使用单次 LLM 调用；提供旧 API 的版本使用新的复核代理，避免继承父代理上下文。
- 模型请求使用 Harness 配置的 provider 路由。配置无效、复核失败、超时或取消时，均转人工审批。
- Web 页面只读写配置，不参与审批。持久化、schema 校验、修订冲突、脱敏和热加载由 Harness Settings service 负责。
- 设置 RPC 通过 Harness 已认证的 Connection 提供，继承其认证与 Host/Origin 防护。插件没有额外的独立 loopback-only 授权边界，也不依赖 `llm-pi-ai`。
```

</details>

**依据 2 · 作者声明**：[README.md:60-89](https://github.com/timeance/dsh-approve-for-me/blob/1c5f901967df1b43236f54ca0b3e2f00a718adc7/README.md#L60-L89)

按 profile 安装/移除，重启宿主才重载。

<details>
<summary>查看原文（30行）</summary>

````text
## 安装、升级与卸载

插件按 Profile 安装。使用 `web`、`headless`、`tui` 或自定义 Profile 时，需要分别安装和配置。

```powershell
# Web 设置页面和 Host 审批核心
dsh plugin --profile web add dsh-approve-for-me@latest

# 仅使用 Host 审批核心
dsh plugin --profile headless add dsh-approve-for-me@latest

# 检查配置是否包含 approve-for-me 预设和插件条目
dsh --profile web --dump-config
dsh --profile headless --dump-config

# 从指定 Profile 卸载
dsh plugin --profile web remove dsh-approve-for-me
```

### 升级正在运行的 Web Profile

先在运行 `dsh web` 的终端按 `Ctrl+C` 停止 Host，再执行：

```powershell
dsh plugin --profile web add dsh-approve-for-me@latest
dsh plugin --profile web list dsh-approve-for-me --depth 0
dsh web --host 127.0.0.1 --port 3080
```

确认实际安装版本后重启 Host，再刷新浏览器。单独刷新浏览器不会重载 Host，也不会更新 Profile lockfile。
````

</details>

**依据 3 · 源码核查**：[src/index.ts:408-448](https://github.com/timeance/dsh-approve-for-me/blob/1c5f901967df1b43236f54ca0b3e2f00a718adc7/src/index.ts#L408-L448)

门禁逐步回落和单次许可，缺少真实运行回执。

<details>
<summary>查看原文（41行）</summary>

```text
  const disposeApproval = ctx.on('approval/request', async (request, next): Promise<ApprovalOutcome> => {
    if (lifetime.signal.aborted) return next()
    let capturedSettings: ApprovalSettings
    let activePreset: boolean
    try {
      capturedSettings = settingsSource()
      activePreset = currentPermissionPreset(ctx, request.agent.session) === 'approve-for-me'
    } catch {
      return next()
    }
    if (!activePreset) return next()
    if (request.signal?.aborted === true) return next()

    let escalation: AssociatedEscalation | undefined
    let settings: ApprovalSettings | undefined
    try {
      escalation = associateEscalation(ctx, executions.getStore(), request)
      const parsed = parseApprovalSettings(capturedSettings)
      if (parsed.ok) settings = parsed.settings
    } catch {
      return next()
    }
    if (escalation === undefined || settings === undefined) return next()

    const risk = detectFixedHighRisk(escalation.command, escalation.tool)
    if (risk.status !== 'safe') return next()
    const rules = evaluateCommandRules(escalation.command, escalation.tool, settings.rules.commandPrefixes)
    if (rules.status !== 'matched') return next()
    if (settings.mode === 'rules-only') return 'allowed-once'

    const review = reviewWithModel(ctx, request, escalation, settings, lifetime.signal)
    activeReviews.add(review)
    let allowed = false
    try {
      allowed = await review
    } catch {
      allowed = false
    } finally {
      activeReviews.delete(review)
    }
    return allowed ? 'allowed-once' : next()
```

</details>

#### 缺口

- 没有独立汇总的操作者审阅负担或同版本真实认证环境结果
  **影响**：目前不支持有控制地启用自动许可来取代人工
  **进一步探讨**：评审已经脱敏的历史决策后，先验证原生权限和正确退出是否可回读

[返回分类](../../views/categories/INFRASTRUCTURE.md) · [返回首页](../../../README.md)
