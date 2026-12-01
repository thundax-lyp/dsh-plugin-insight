# dsh-defend

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

源码版本：[ec549b4](https://github.com/PerryLink/dsh-defend/tree/ec549b432d8cc3ca6aa27ed193eb33f969f6b723)

<!-- BEGIN META -->
[![GitHub ★ 31](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=31&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/PerryLink/dsh-defend) [![npm 30d 4,658](https://img.shields.io/static/v1?label=npm+30d&message=4%2C658&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-defend) [![最新发布 2026-11-24](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-24&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-defend)
<!-- END META -->

> **功能**：为 DSH 消息、工具参数和工具结果提供检测、审批或拦截，并记录可用的审计事件。

> **亮点**：[Q01](#research-q01) [Q02](#research-q02) 把内容检测、宿主 pause/拒绝和诊断组合到三个处理点。

> **主要限制**：[Q02](#research-q02) 工具后决策不能逆转执行，[Q03](#research-q03) 的审计也可能降级。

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
  - [Q01 · 已运行 DSH 的管理者何时会需要一层显式门禁？](#detail-section-11)
  - [Q02 · 工具前后与模型步骤前的拦截效果有什么区别？](#detail-section-12)
  - [Q03 · 如何确认审计记录有落点，不影响旧会话恢复？](#detail-section-13)
  - [Q04 · 怎样在无害任务中确定是否继续使用？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：DSH 管理者需要在自动化任务中理解某内容是否经过策略以及操作是否实际发生。

以宿主本有工具权限、人工审批和日志为参照，插件补充内容出现时的分阶段决策。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 阶段防护 | 在模型或工具处理点干预 | 要核实际发生的外部作用 |
| 诊断记录 | 回查审批及拦截时间 | 取决于宿主兼容及配置 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| DSH 宿主钩子 | 必需 | 接入处理判断 | 只走原宿主流程 |
| 审批服务 | 交互判断必需 | 接收审核结果 | 需检查实际策略 |
| 兼容会话事件支持 | 会话审计所需 | 写入可读诊断 | 审计降级 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 准备 | 管理员使用隔离 profile | 选择不执行真实变更的任务 |
| 核查 | 比对决策、执行与日志 | 三个落点可重复复核 |
| 退出 | 管理员发现记录不符而停用 | 继续现有权限与审批 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次 | 环境资源未知 | 核对版本和角色 | 未实际装载 |
| 持续 | 扫描和记录开销未知 | 核查异常审批 | 误报和正常耗时未知 |
| 恢复 | 重放资源未知 | 对照宿主日志 | 可能降级 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 分阶段干预 | 具体宿主钩子 | 真实检测覆盖 |
| 审计 | 兼容门禁及诊断 | 存在性与完整性 |
| 操作回执 | 前后有不同动作 | 实际误判率 |

> **思考**：[Q02](#research-q02) 工具后决策不能逆转执行，[Q03](#research-q03) 的审计也可能降级。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01) [Q02](#research-q02) 把内容检测、宿主 pause/拒绝和诊断组合到三个处理点。

工具和模型阶段返回各自的宿主决策。对宿主审计能力按运行状态判定，便于隔离故障。

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q02](#research-q02) 工具后决策不能逆转执行，[Q03](#research-q03) 的审计也可能降级。

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q04](#research-q04) 先观察无害任务，复核实际执行和审批；有不一致回宿主权限与原审批。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

核对了固定源码的动作和审计分支，未验证实际防护覆盖、误报、兼容性与效率。

- 已检查：作者 README、包清单、源码路径 cordis.patch.yml、package.json、src/index.ts 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定根、宿主挂载和防御时序抽读。未研究攻击素材或执行测试载荷。
- 下一步：仅规划无害且可逆的宿主行为核对，未运行。

**分析版本**

- **仓库**：[PerryLink/dsh-defend](https://github.com/PerryLink/dsh-defend)
- **版本号**：0.3.31（[固定提交 ec549b4](https://github.com/PerryLink/dsh-defend/tree/ec549b432d8cc3ca6aa27ed193eb33f969f6b723)）
- **版本日期**：2026-11-24（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q04](#research-q04) 提议明确展示当前处理阶段与已执行状态，并验证能否减少误判。

仅规划无害且可逆的宿主行为核对，未运行。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 14 | 2545 | — | — | 26191 |
| .mjs | source | 9 | 669 | 466 | 124 | — |
| .ts | source | 12 | 2077 | 1352 | 603 | — |
| .ts | test | 10 | 1480 | 1103 | 219 | — |

</details>

**活跃度**

Issue 活跃度数据暂未获取（查询日期：2026-12-01），可前往 [GitHub Issues](https://github.com/PerryLink/dsh-defend/issues) 查看。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：判断 DSH 管理者能否用防护门禁观察并限制模型和工具处理，并清楚区分审计和运行事实。

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 已运行 DSH 的管理者何时会需要一层显式门禁？

**研究主题**：场景与需求、功能与机制、贡献与相对优势、依赖、兼容与流程

#### 完整回答

运行自动工具的团队可能希望用户输入、工具参数和读取结果在继续处理前能被明确判断。包根声明宿主入口，Cordis 补丁插入插件。插件总开关控制是否登记监听，正常放行继续调用宿主后续处理，拦截则返回宿主决策。相对只回看会话，它在选定处理时点上提供即时干预，但宿主版本、审批和工具权限仍需独立匹配。合格结果是记录可复核的决策和实际发生的操作。

#### 证据与依据

**依据 1 · 源码核查**：[package.json:16-23](https://github.com/PerryLink/dsh-defend/blob/ec549b432d8cc3ca6aa27ed193eb33f969f6b723/package.json#L16-L23)

宿主入口。

```text
  "main": "./lib/index.js",
  "types": "./lib/types/index.d.ts",
  "exports": {
    ".": {
      "types": "./lib/types/index.d.ts",
      "default": "./lib/index.js"
    },
    "./package.json": "./package.json"
```

**依据 2 · 源码核查**：[cordis.patch.yml:3-8](https://github.com/PerryLink/dsh-defend/blob/ec549b432d8cc3ca6aa27ed193eb33f969f6b723/cordis.patch.yml#L3-L8)

插件可启停的挂载。

```text
- insert:
    - id: dsh-defend
      name: dsh-defend
      config:
        # 整体开关;false 时不注册任何监听。
        enabled: true
```

**依据 3 · 源码核查**：[src/index.ts:595-611](https://github.com/PerryLink/dsh-defend/blob/ec549b432d8cc3ca6aa27ed193eb33f969f6b723/src/index.ts#L595-L611)

工具前置决定与继续处理。

<details>
<summary>查看原文（17行）</summary>

```text
export function apply(ctx: Context, config: Config): void {
  const enabled = config.enabled ?? true
  if (!enabled) return
  const action = config.action ?? 'deny'
  const toolNames = new Set(config.toolNames ?? [...DEFAULT_TOOL_NAMES])
  const logger = ctx.logger(name)

  // Consumer: the guard consumes the tools/agent waterfalls (pre/post-execute, pre-step) and the optional approval service to render its deny/ask decisions.
  // 放行路径永远透传(绝不占据决策槽);拦截路径不调用 next(),瀑布止于本门禁。
  ctx.on('tools/pre-execute', (exec: ToolExecution, next: () => Promise<PreToolDecision>): Promise<PreToolDecision> => {
    if (!toolNames.has(exec.name)) return next()
    const command = commandOf(exec.arguments)
    if (command === undefined) return next()
    const workspace = workspaceOf(exec)
    const verdict = reviewDestructiveDelete(command, workspace === undefined ? {} : { workspace })
    if (verdict === undefined) return next()
    logger.warn(`blocked destructive delete on tool ${JSON.stringify(exec.name)}: ${verdict.reason}`)
```

</details>

#### 缺口

- 未实测宿主安装及实际审批。
  **影响**：连线代码支持机制，不能由此宣称每种操作都受保护。
  **进一步探讨**：在隔离 profile 使用不会执行真实变更的测试任务观察门禁状态。

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 工具前后与模型步骤前的拦截效果有什么区别？

**研究主题**：功能与机制、缺陷与关键质疑、工程质量与复用

#### 完整回答

工具前置拒绝发生于执行前，审批通过才继续。工具结果钩子已经拿到执行结果；拒绝会返回说明到后续模型处理，不能撤销工具已经产生的外部作用。模型步骤前的否决则阻断这一轮输入进入模型。各钩子以扫描器有可处理内容及对应规则命中为前提，也受配置动作和宿主运行上下文影响。该层的检测结果应与文件、执行及网络权限一起核查，不能仅凭没有告警推断行为安全。

#### 证据与依据

**依据 1 · 源码核查**：[src/index.ts:660-681](https://github.com/PerryLink/dsh-defend/blob/ec549b432d8cc3ca6aa27ed193eb33f969f6b723/src/index.ts#L660-L681)

工具前限制及审批返回。

<details>
<summary>查看原文（22行）</summary>

```text
    // 1. 工具参数(进入执行体的模型生成参数)——deny/ask 走 pre-execute 决策。
    ctx.on('tools/pre-execute', (exec: ToolExecution, next: () => Promise<PreToolDecision>): Promise<PreToolDecision> => {
      const text = argumentsText(exec.arguments)
      if (text === undefined) return next()
      const report = scanner.scan(text, { maxChars: maxScanChars, normalize: normalizeUnicode, minSecretEntropy })
      if (report.matches.length === 0) return next()
      const session = exec.agent?.session as Session | undefined
      const family = topFamily(report)
      const chosen = actionOf(report, family)
      if (chosen === 'allow') return next()
      const top = report.matches[0]
      if (top === undefined) return next()
      const reason = `dsh-defend: ${family} 命中(规则 ${top.ruleId} 于工具参数);扫描 ${report.scannedLength} 字符`
      if (chosen === 'block') {
        record(session, detectionEvent('tool-arguments', report, top, family, 'block'))
        logger.warn(`blocked ${family} on tool ${JSON.stringify(exec.name)} (${top.ruleId})`)
        return Promise.resolve({ kind: 'deny', reason })
      }
      return ask(exec.agent, exec.name, reason, exec.signal).then((approved) => {
        record(session, detectionEvent('tool-arguments', report, top, family, 'ask', approved))
        return approved ? next() : { kind: 'deny', reason }
      })
```

</details>

**依据 2 · 源码核查**：[src/index.ts:684-705](https://github.com/PerryLink/dsh-defend/blob/ec549b432d8cc3ca6aa27ed193eb33f969f6b723/src/index.ts#L684-L705)

工具后提供反馈的时序。

<details>
<summary>查看原文（22行）</summary>

```text
    // 2. 工具结果——block 决策把纠正性反馈还给模型;其余透传。
    ctx.on('tools/post-execute', (exec: ToolExecution, result: Readonly<ToolExecutionResult>, next: () => Promise<PostToolDecision>): Promise<PostToolDecision> => {
      const text = resultText(result)
      if (text === undefined) return next()
      const report = scanner.scan(text, { maxChars: maxScanChars, normalize: normalizeUnicode, minSecretEntropy })
      if (report.matches.length === 0) return next()
      const session = exec.agent?.session as Session | undefined
      const family = topFamily(report)
      const chosen = actionOf(report, family)
      if (chosen === 'allow') return next()
      const top = report.matches[0]
      if (top === undefined) return next()
      const reason = `dsh-defend: 工具 ${exec.name} 的结果包含 ${family} 匹配(规则 ${top.ruleId})`
      if (chosen === 'block') {
        record(session, detectionEvent('tool-result', report, top, family, 'block'))
        logger.warn(`blocked ${family} in result of tool ${JSON.stringify(exec.name)} (${top.ruleId})`)
        return Promise.resolve({ kind: 'block', feedback: [{ type: 'text', text: reason }] })
      }
      return ask(exec.agent, exec.name, reason, exec.signal).then((approved) => {
        record(session, detectionEvent('tool-result', report, top, family, 'ask', approved))
        return approved ? next() : { kind: 'block', feedback: [{ type: 'text', text: `${reason} — 审批未通过` }] }
      })
```

</details>

**依据 3 · 源码核查**：[src/index.ts:708-729](https://github.com/PerryLink/dsh-defend/blob/ec549b432d8cc3ca6aa27ed193eb33f969f6b723/src/index.ts#L708-L729)

模型步骤前的允许与拒绝。

<details>
<summary>查看原文（22行）</summary>

```text
    // 3. 进入模型的消息(agent/pre-step)——block 时 reject 本步。
    ctx.on('agent/pre-step', (payload: { agent: unknown; messages: UserMessage[]; turn: number; step: number; signal: AbortSignal }, next: () => Promise<PreStepDecision>): Promise<PreStepDecision> => {
      const text = messagesText(payload.messages)
      if (text === undefined) return next()
      const report = scanner.scan(text, { maxChars: maxScanChars, normalize: normalizeUnicode, minSecretEntropy })
      if (report.matches.length === 0) return next()
      const session = (payload.agent as { session?: unknown }).session as Session | undefined
      const family = topFamily(report)
      const chosen = actionOf(report, family)
      if (chosen === 'allow') return next()
      const top = report.matches[0]
      if (top === undefined) return next()
      if (chosen === 'block') {
        record(session, detectionEvent('message', report, top, family, 'block'))
        logger.warn(`blocked ${family} in pre-step messages (${top.ruleId})`)
        return Promise.resolve({ kind: 'reject' })
      }
      const reason = `dsh-defend: 消息内容包含 ${family} 匹配(规则 ${top.ruleId})`
      return ask(payload.agent, 'agent-message', reason, payload.signal).then((approved) => {
        record(session, detectionEvent('message', report, top, family, 'ask', approved))
        return approved ? next() : { kind: 'reject' }
      })
```

</details>

#### 缺口

- 没有真实宿主行为与规则覆盖对照。
  **影响**：不能宣称全面覆盖或执行已回滚。
  **进一步探讨**：用无害工具和确定的否决条件记录模型、工具和日志三类状态。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 如何确认审计记录有落点，不影响旧会话恢复？

**研究主题**：依赖、兼容与流程、缺陷与关键质疑、工程质量与复用、效果与总成本

#### 完整回答

审计代码按宿主能力决定是否向会话追加事件，并在不满足兼容条件时降级。命中、允许、拒绝、审批与写入审计的落点需要分开看。另有配置控制工具或命令注册，宿主服务缺失时可能没有对应查看入口。安装时需核对宿主和批准角色，持续工作需抽查误拦及审计覆盖；故障时用宿主原始记录确认，不能把安全通知当完整事实。

#### 证据与依据

**依据 1 · 源码核查**：[src/index.ts:467-500](https://github.com/PerryLink/dsh-defend/blob/ec549b432d8cc3ca6aa27ed193eb33f969f6b723/src/index.ts#L467-L500)

按宿主能力决定是否追加及检查回执。

<details>
<summary>查看原文（34行）</summary>

```text
    private readonly logger: { warn: (message: string) => unknown },
    private readonly allowUnmarked: boolean,
    private readonly sessionVersion: () => string | null = peerVersion,
  ) {}

  /** 追加一条检测审计事件(带 ignorable 标记纪律);宿主能力未知/未标记时先判后写,fail closed。 */
  append(session: Session, event: DetectionEvent): void {
    if (this.support === 'unsupported') return
    if (this.support === 'unknown' && !this.allowUnmarked) {
      const version = this.sessionVersion()
      if (version === null || isUnmarkedHostVersion(version)) {
        // 先判后写:未知/未标记宿主不落盘(0.1.2-alpha.1 起写盘即会话拒读)。
        this.support = 'unsupported'
        this.warnUnmarked()
        return
      }
    }
    try {
      const result = (session.append as unknown as AuditAppend)(DETECTION_EVENT, event, { ignorable: true })
      this.probe(result)
    } catch {
      // 审计补充失败不改写拦截结果(与门禁一致的约定)。
    }
  }

  /** 首次追加后探测返回 envelope 是否带上 ignorable 标记(宿主能力兜底检测)。 */
  probe(result: unknown): void {
    if (this.support === 'unknown' && !this.allowUnmarked) {
      if (isMarkedAuditEvent(result)) {
        this.support = 'supported'
      } else {
        this.support = 'unsupported'
        this.warnUnmarked()
      }
```

</details>

**依据 2 · 源码核查**：[src/index.ts:625-641](https://github.com/PerryLink/dsh-defend/blob/ec549b432d8cc3ca6aa27ed193eb33f969f6b723/src/index.ts#L625-L641)

配置和审计入口。

<details>
<summary>查看原文（17行）</summary>

```text
    const audit = new DetectionAuditSink(ctx.logger, detection.allowUnmarkedAudit ?? false)

    const actionOf = (report: ScanReport, family: Family): 'allow' | 'ask' | 'block' => {
      const configured = family === 'injection' ? (detection.injectionAction ?? 'ask')
        : family === 'jailbreak' ? (detection.jailbreakAction ?? 'ask')
          : (detection.secretAction ?? 'ask')
      const critical = report.matches.some(match =>
        match.family === family && match.severity === 'critical' && (detection.secretBlockCritical ?? true))
      return critical ? 'block' : configured
    }

    const record = (session: Session | undefined, event: DetectionEvent): void => {
      records.push(event)
      if (records.length > maxReportEntries) records.shift()
      if (!(detection.audit ?? true)) return
      if (session === undefined) return
      audit.append(session, event)
```

</details>

**依据 3 · 源码核查**：[src/index.ts:732-739](https://github.com/PerryLink/dsh-defend/blob/ec549b432d8cc3ca6aa27ed193eb33f969f6b723/src/index.ts#L732-L739)

查看工具依赖服务。

```text
    // 4. defend_report 工具与 /defend 命令(服务缺席时优雅降级,不阻断门禁)。
    const tools = ctx.get('tools') as import('@deepseek-ai/dsh-tools').ToolRuntime | undefined
    // Service Provider: registers the defend_report tool and the /defend command through the optional tools/commands registries (each wrapped in a ctx.effect disposer).
    if ((config.registerTool ?? true) && tools !== undefined) {
      const tool = defineTool({
        name: 'defend_report',
        description: 'Report dsh-defend detection statistics: total scans/hits/blocks and the most recent matches per family (in-memory ring buffer, never contains secret text).',
        parameters: {},
```

#### 缺口

- 未实测宿主兼容范围和审计可恢复性。
  **影响**：管理者不可依赖单一审计入口。
  **进一步探讨**：在隔离宿主比较正常与降级状态，核对重开会话时记录可读。

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 怎样在无害任务中确定是否继续使用？

**研究主题**：采用判断、新假设与验证、效果与总成本

#### 完整回答

先离线观察一个无害、可逆的 DSH 工作流，用它比较开关前后的暂停次数、人工等待和最终任务结果。仅在诊断说明、是否实际执行和宿主权限能对应时再讨论试用。资源来自扫描、审批等待及诊断，尚无独立耗时结果。可验证假设是同时显示“本阶段可阻断什么、之前是否已执行、落在哪个审计入口”，能让审核者减少误认工具后拦截已经撤销执行的情况。若在相同安全测试任务中误认率和复核时间未下降，沿用独立审批与权限流程。

#### 证据与依据

**依据 1 · 源码核查**：[src/index.ts:660-705](https://github.com/PerryLink/dsh-defend/blob/ec549b432d8cc3ca6aa27ed193eb33f969f6b723/src/index.ts#L660-L705)

前后处理对比可用于无害测试。

<details>
<summary>查看原文（46行）</summary>

```text
    // 1. 工具参数(进入执行体的模型生成参数)——deny/ask 走 pre-execute 决策。
    ctx.on('tools/pre-execute', (exec: ToolExecution, next: () => Promise<PreToolDecision>): Promise<PreToolDecision> => {
      const text = argumentsText(exec.arguments)
      if (text === undefined) return next()
      const report = scanner.scan(text, { maxChars: maxScanChars, normalize: normalizeUnicode, minSecretEntropy })
      if (report.matches.length === 0) return next()
      const session = exec.agent?.session as Session | undefined
      const family = topFamily(report)
      const chosen = actionOf(report, family)
      if (chosen === 'allow') return next()
      const top = report.matches[0]
      if (top === undefined) return next()
      const reason = `dsh-defend: ${family} 命中(规则 ${top.ruleId} 于工具参数);扫描 ${report.scannedLength} 字符`
      if (chosen === 'block') {
        record(session, detectionEvent('tool-arguments', report, top, family, 'block'))
        logger.warn(`blocked ${family} on tool ${JSON.stringify(exec.name)} (${top.ruleId})`)
        return Promise.resolve({ kind: 'deny', reason })
      }
      return ask(exec.agent, exec.name, reason, exec.signal).then((approved) => {
        record(session, detectionEvent('tool-arguments', report, top, family, 'ask', approved))
        return approved ? next() : { kind: 'deny', reason }
      })
    })

    // 2. 工具结果——block 决策把纠正性反馈还给模型;其余透传。
    ctx.on('tools/post-execute', (exec: ToolExecution, result: Readonly<ToolExecutionResult>, next: () => Promise<PostToolDecision>): Promise<PostToolDecision> => {
      const text = resultText(result)
      if (text === undefined) return next()
      const report = scanner.scan(text, { maxChars: maxScanChars, normalize: normalizeUnicode, minSecretEntropy })
      if (report.matches.length === 0) return next()
      const session = exec.agent?.session as Session | undefined
      const family = topFamily(report)
      const chosen = actionOf(report, family)
      if (chosen === 'allow') return next()
      const top = report.matches[0]
      if (top === undefined) return next()
      const reason = `dsh-defend: 工具 ${exec.name} 的结果包含 ${family} 匹配(规则 ${top.ruleId})`
      if (chosen === 'block') {
        record(session, detectionEvent('tool-result', report, top, family, 'block'))
        logger.warn(`blocked ${family} in result of tool ${JSON.stringify(exec.name)} (${top.ruleId})`)
        return Promise.resolve({ kind: 'block', feedback: [{ type: 'text', text: reason }] })
      }
      return ask(exec.agent, exec.name, reason, exec.signal).then((approved) => {
        record(session, detectionEvent('tool-result', report, top, family, 'ask', approved))
        return approved ? next() : { kind: 'block', feedback: [{ type: 'text', text: `${reason} — 审批未通过` }] }
      })
```

</details>

**依据 2 · 源码核查**：[src/index.ts:467-500](https://github.com/PerryLink/dsh-defend/blob/ec549b432d8cc3ca6aa27ed193eb33f969f6b723/src/index.ts#L467-L500)

单独核对审计写入。

<details>
<summary>查看原文（34行）</summary>

```text
    private readonly logger: { warn: (message: string) => unknown },
    private readonly allowUnmarked: boolean,
    private readonly sessionVersion: () => string | null = peerVersion,
  ) {}

  /** 追加一条检测审计事件(带 ignorable 标记纪律);宿主能力未知/未标记时先判后写,fail closed。 */
  append(session: Session, event: DetectionEvent): void {
    if (this.support === 'unsupported') return
    if (this.support === 'unknown' && !this.allowUnmarked) {
      const version = this.sessionVersion()
      if (version === null || isUnmarkedHostVersion(version)) {
        // 先判后写:未知/未标记宿主不落盘(0.1.2-alpha.1 起写盘即会话拒读)。
        this.support = 'unsupported'
        this.warnUnmarked()
        return
      }
    }
    try {
      const result = (session.append as unknown as AuditAppend)(DETECTION_EVENT, event, { ignorable: true })
      this.probe(result)
    } catch {
      // 审计补充失败不改写拦截结果(与门禁一致的约定)。
    }
  }

  /** 首次追加后探测返回 envelope 是否带上 ignorable 标记(宿主能力兜底检测)。 */
  probe(result: unknown): void {
    if (this.support === 'unknown' && !this.allowUnmarked) {
      if (isMarkedAuditEvent(result)) {
        this.support = 'supported'
      } else {
        this.support = 'unsupported'
        this.warnUnmarked()
      }
```

</details>

#### 缺口

- 无同条件实际防护、审批负担或误报实测。
  **影响**：只能观察防护机制并对照运行环境。
  **进一步探讨**：对固定无害任务记录审核正确性、延迟和最终可见状态。

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)
