# DSH Claude

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

源码版本：[6f0c15c](https://github.com/Norman-else/dsh-claude/tree/6f0c15ceaf3f5321a634dd1c0804e0ff6284fba0)

<!-- BEGIN META -->
[![GitHub ★ 24](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=24&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/Norman-else/dsh-claude) [![npm 30d 3,116](https://img.shields.io/static/v1?label=npm+30d&message=3%2C116&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@norman-else/dsh-claude) [![最新发布 2026-10-24](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-10-24&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@norman-else/dsh-claude)
<!-- END META -->

> **功能**：将已授权的本地 Claude Code 运行时接入 DSH 会话与反馈界面。

> **亮点**：[Q01](#research-q01) 在 DSH 查看 Claude 实际流程。

> **主要限制**：[Q02](#research-q02) 外部运行时与宿主执行权限是否一致？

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
  - [Q01 · 哪些 Claude Code 行为进入 DSH 会话？](#detail-section-11)
  - [Q02 · 权限与退出的边界是什么？](#detail-section-12)
  - [Q03 · 怎样采用一项普通开发任务？](#detail-section-13)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：[Q01](#research-q01) 保留现有 Claude Code 的同时使用 DSH 会话。

直接使用 Claude Code CLI。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| Agent/Preset | 本地 Claude Code 会话 | 已授权 CLI 和对应宿主 |
| 界面 | 回合与工具反馈 | 已授权 CLI 和对应宿主 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| DSH 与授权 Claude Code CLI | 是 | 会话执行 | 回原 CLI |
| 独立工作区 | 观察需要 | 验证权限与写入 | 不改原项目 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 观察 | 用已有授权执行环境复核一个小项目 | 与旧路径结果一致 |
| 退出 | 固定任务按测试与工作区验收 | 原流程可继续 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 试用 | 本地 CLI 及模型 | 环境核对和对照 | 实际投入未测 |
| 退出 | 进程、会话及工作区 | 恢复及核对 | 实际耗时未测 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 实际增量 | 在 DSH 查看 Claude 实际流程。 | 任务收益及频率 |
| 退出 | 源码路径可查 | 实测恢复成本 |

> **思考**：[Q02](#research-q02) 外部运行时与宿主执行权限是否一致？

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01) 在 DSH 查看 Claude 实际流程。

宿主请求由 preset 路由给本地进程，事件单独呈现。

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q02](#research-q02) 外部运行时与宿主执行权限是否一致？

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q03](#research-q03) 固定任务按测试与工作区验收

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定源码核查，真实宿主及用户任务未验。

- 已检查：作者 README、包清单、源码路径 cordis.patch.yml、package.json、src/client/index.tsx、src/index.ts、src/permission.ts、src/preset-route.ts、src/supervisor.ts 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定根插件的正常授权使用。
- 下一步：仅固定源码静读。

**分析版本**

- **仓库**：[Norman-else/dsh-claude](https://github.com/Norman-else/dsh-claude)
- **版本号**：0.1.67（[固定提交 6f0c15c](https://github.com/Norman-else/dsh-claude/tree/6f0c15ceaf3f5321a634dd1c0804e0ff6284fba0)）
- **版本日期**：2026-10-24（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q03](#research-q03) 集中反馈可减少来回跟踪时间。

仅固定源码静读。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 12 | 1819 | — | — | 19378 |
| .md | test | 1 | 453 | — | — | 6369 |
| .mts | source | 1 | 16 | 11 | 4 | — |
| .mjs | source | 2 | 396 | 276 | 84 | — |
| .ts | source | 107 | 24469 | 19350 | 3454 | — |
| .tsx | source | 25 | 7848 | 6733 | 762 | — |
| .ts | test | 78 | 16849 | 14616 | 917 | — |
| .tsx | test | 25 | 3938 | 3296 | 199 | — |

</details>

**活跃度**

Issue 活跃度数据暂未获取（查询日期：2026-12-02），可前往 [GitHub Issues](https://github.com/Norman-else/dsh-claude/issues) 查看。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：初次研究固定 6f0c15ceaf3f5321a634dd1c0804e0ff6284fba0，核对任务增量、采用边界和回退。

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 哪些 Claude Code 行为进入 DSH 会话？

**研究主题**：场景与需求、贡献与相对优势、功能与机制

#### 完整回答

Claude preset 改宿主请求的 provider，监督器使用本机 Claude Code 进程。DSH 负责会话显示，并为 Claude 工具事件注册呈现定义。相较独立终端，已有 Claude Code 工作流可在 DSH 看反馈，执行能力及账号仍由 Claude 运行时提供。

#### 证据与依据

**依据 1 · 源码核查**：[package.json:54-66](https://github.com/Norman-else/dsh-claude/blob/6f0c15ceaf3f5321a634dd1c0804e0ff6284fba0/package.json#L54-L66)

根 DSH 与客户端接入

<details>
<summary>查看原文（13行）</summary>

```text
  },
  "dsh": {
    "bundle": {
      "patch": "./cordis.patch.yml"
    },
    "client": {
      "inject": [
        "@deepseek-ai/dsh-client-connection",
        "@deepseek-ai/dsh-api-session-controller",
        "@deepseek-ai/dsh-api-workspace-controller",
        "@deepseek-ai/dsh-api-remotes",
        "@deepseek-ai/dsh-client-ui-chat",
        "@deepseek-ai/dsh-client-ui-conversation",
```

</details>

**依据 2 · 源码核查**：[cordis.patch.yml:4-23](https://github.com/Norman-else/dsh-claude/blob/6f0c15ceaf3f5321a634dd1c0804e0ff6284fba0/cordis.patch.yml#L4-L23)

Claude preset 与宿主实际挂载

<details>
<summary>查看原文（20行）</summary>

```text
- insert:
    - id: preset-claude
      name: '@deepseek-ai/dsh-agent-preset'
      config:
        id: claude
        name: Claude
        description: Use the local Claude Code as the complete agent runtime inside DSH.
        order: 10
        plugins:
          # Claude Code owns the inner agent loop and tools; this preset
          # contributes only the request-route override.
          - id: claude-code-route
            name: '@norman-else/dsh-claude/preset-route'
            # Entry-local isolate realm: each Agent's preset mount gets its own
            # claudeCommands service instance, read through the registry's
            # serviceFor(), so sessions never share one catalog.
            isolate:
              claudeCommands: true
    - id: llm-claude
      name: '@norman-else/dsh-claude'
```

</details>

**依据 3 · 源码核查**：[src/preset-route.ts:18-40](https://github.com/Norman-else/dsh-claude/blob/6f0c15ceaf3f5321a634dd1c0804e0ff6284fba0/src/preset-route.ts#L18-L40)

宿主请求重定向及呈现专用工具

<details>
<summary>查看原文（23行）</summary>

```text
export function apply(ctx: Context, config: Config = {}): void {
  ctx.on('agent/request', async (_payload, next) => {
    const upstream = await next()
    // The returned model is what the Host writes into this request's header,
    // and that header is the session's persisted selection from then on: write
    // the selector's own id for it, never a spelling no catalog row carries.
    return {
      ...upstream,
      provider: CLAUDE_CODE_PROVIDER,
      model: canonicalClaudeModelId(config.model ?? upstream.model ?? 'default'),
    }
  })
  // Expose the effective Host command names for collision-safe projection.
  // Claude Skills are not registered as Host commands: the Client slash source
  // submits them as ordinary messages, so no command lifecycle row is created.
  ctx.provide(CLAUDE_COMMANDS_SERVICE, {
    list: agent => ctx.commands.list(agent as never),
  })
  // Presentation-only tool mirrors, scoped to this preset's agents: they let
  // the host compute native render intents for the mirrored Claude tool
  // events. Claude Code owns execution; the stub `execute` never runs.
  for (const definition of claudePresenterDefinitions()) {
    ctx.effect(() => ctx.tools.register(definition), `dsh-claude: ${definition.name} presentation`)
```

</details>

**依据 4 · 源码核查**：[src/supervisor.ts:1280-1298](https://github.com/Norman-else/dsh-claude/blob/6f0c15ceaf3f5321a634dd1c0804e0ff6284fba0/src/supervisor.ts#L1280-L1298)

调用外部 Claude Claude Code 进程及中止控制

<details>
<summary>查看原文（19行）</summary>

```text
      // Subagent prose reaches the sidecar under its parent call, so a teammate
      // tab can draw the conversation, not just the tool cards.
      forwardSubagentText: true,
      // The composer offers the CLI's guess at the next prompt as ghost text.
      promptSuggestions: true,
      permissionMode,
      allowDangerouslySkipPermissions: true,
      canUseTool,
      hooks: createAutoModeEscalation(),
      abortController: lifetime,
      spawnClaudeCodeProcess: createManagedClaudeSpawner(this.#runtime, this.#config.executablePath, process => {
        entry.process = process
      }),
      ...(binding === undefined || startFresh ? {} : {
        resume: binding.claudeSessionId,
        ...(forkAt === undefined ? {} : { resumeSessionAt: forkAt }),
      }),
      // `model` is the selector alias DSH persists; the CLI is given the id
      // that alias currently stands for.
```

</details>

**依据 5 · 源码核查**：[src/client/index.tsx:214-218](https://github.com/Norman-else/dsh-claude/blob/6f0c15ceaf3f5321a634dd1c0804e0ff6284fba0/src/client/index.tsx#L214-L218)

会话事件 UI

```text
  const uiConversation = ctx.get('uiConversation') as UiConversationFace | undefined
  if (uiConversation !== undefined) {
    ctx.effect(() => uiConversation.events.register(claudeTurnDefinition), 'dsh-claude: Claude turn marker')
    ctx.effect(() => uiConversation.events.register(claudeActivityStepDefinition), 'dsh-claude: Claude activity flow node')
  }
```

#### 缺口

- 无真实长会话与模型调用
  **影响**：不能推断所有 CLI 工具能正确呈现
  **进一步探讨**：用已有授权执行环境复核一个小项目

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 权限与退出的边界是什么？

**研究主题**：工程质量与复用、依赖、兼容与流程、缺陷与关键质疑

#### 完整回答

工具实际由独立 Claude Code 进程执行。启动权限由 DSH 会话事件、适用的 Claude 会话选择或配置默认值共同决定，并对模型支持情况作回退。SDK 将需要人工判断的普通调用交给 DSH canUseTool 桥，由宿主审批服务询问；拒绝或异常映射为拒绝，缺活动宿主回合直接拒绝，缺提问通道则取消该提问。Agent 销毁和插件卸载触发进程清理；已写入的文件和会话须单独核对。

#### 证据与依据

**依据 1 · 源码核查**：[src/preset-route.ts:18-40](https://github.com/Norman-else/dsh-claude/blob/6f0c15ceaf3f5321a634dd1c0804e0ff6284fba0/src/preset-route.ts#L18-L40)

宿主请求重定向及呈现专用工具

<details>
<summary>查看原文（23行）</summary>

```text
export function apply(ctx: Context, config: Config = {}): void {
  ctx.on('agent/request', async (_payload, next) => {
    const upstream = await next()
    // The returned model is what the Host writes into this request's header,
    // and that header is the session's persisted selection from then on: write
    // the selector's own id for it, never a spelling no catalog row carries.
    return {
      ...upstream,
      provider: CLAUDE_CODE_PROVIDER,
      model: canonicalClaudeModelId(config.model ?? upstream.model ?? 'default'),
    }
  })
  // Expose the effective Host command names for collision-safe projection.
  // Claude Skills are not registered as Host commands: the Client slash source
  // submits them as ordinary messages, so no command lifecycle row is created.
  ctx.provide(CLAUDE_COMMANDS_SERVICE, {
    list: agent => ctx.commands.list(agent as never),
  })
  // Presentation-only tool mirrors, scoped to this preset's agents: they let
  // the host compute native render intents for the mirrored Claude tool
  // events. Claude Code owns execution; the stub `execute` never runs.
  for (const definition of claudePresenterDefinitions()) {
    ctx.effect(() => ctx.tools.register(definition), `dsh-claude: ${definition.name} presentation`)
```

</details>

**依据 2 · 源码核查**：[src/supervisor.ts:1280-1298](https://github.com/Norman-else/dsh-claude/blob/6f0c15ceaf3f5321a634dd1c0804e0ff6284fba0/src/supervisor.ts#L1280-L1298)

Claude Code SDK 子进程、权限桥和中止控制

<details>
<summary>查看原文（19行）</summary>

```text
      // Subagent prose reaches the sidecar under its parent call, so a teammate
      // tab can draw the conversation, not just the tool cards.
      forwardSubagentText: true,
      // The composer offers the CLI's guess at the next prompt as ghost text.
      promptSuggestions: true,
      permissionMode,
      allowDangerouslySkipPermissions: true,
      canUseTool,
      hooks: createAutoModeEscalation(),
      abortController: lifetime,
      spawnClaudeCodeProcess: createManagedClaudeSpawner(this.#runtime, this.#config.executablePath, process => {
        entry.process = process
      }),
      ...(binding === undefined || startFresh ? {} : {
        resume: binding.claudeSessionId,
        ...(forkAt === undefined ? {} : { resumeSessionAt: forkAt }),
      }),
      // `model` is the selector alias DSH persists; the CLI is given the id
      // that alias currently stands for.
```

</details>

**依据 3 · 源码核查**：[src/index.ts:498-499](https://github.com/Norman-else/dsh-claude/blob/6f0c15ceaf3f5321a634dd1c0804e0ff6284fba0/src/index.ts#L498-L499)

Agent 销毁释放会话

```text
    reviewComments.disposeSession(agent.id as string)
    await supervisor.disposeSession(agent.id as string, 'agent disposed by the Host')
```

**依据 4 · 源码核查**：[src/index.ts:560-565](https://github.com/Norman-else/dsh-claude/blob/6f0c15ceaf3f5321a634dd1c0804e0ff6284fba0/src/index.ts#L560-L565)

Host 清理及诊断注册

```text
  ctx.effect(() => () => reviewComments.dispose(), 'dsh-claude: review comments store')
  ctx.effect(() => () => supervisor.dispose(), 'dsh-claude: process supervisor')
  ctx.effect(() => () => repositoryStatus.dispose(), 'dsh-claude: repository status cache')
  ctx.inject(['webServer'], webCtx => {
    registerClaudeClientDiagnosticsRoute(webCtx)
    registerClaudeDoctorRoutes(webCtx, subprocess, supervisor, supervisorConfig, bootFailure)
```

**依据 5 · 源码核查**：[src/supervisor.ts:1061-1076](https://github.com/Norman-else/dsh-claude/blob/6f0c15ceaf3f5321a634dd1c0804e0ff6284fba0/src/supervisor.ts#L1061-L1076)

权限模式采用宿主会话事件、会话选择或配置默认值

<details>
<summary>查看原文（16行）</summary>

```text
  /** The mode a turn runs under: the session's choice, else the configured
   *  default, folded against the DSH sandbox; and `auto` only on a model the
   *  catalog does not rule out, since the CLI refuses it elsewhere. */
  async #permissionModeFor(
    events: readonly { type: string; data: unknown }[],
    chosen: ClaudePermissionMode | undefined,
    model: string,
  ): Promise<ClaudePermissionMode> {
    const native = (await this.#permissionSelector()) === 'native'
    const mode = claudePermissionMode(events, native ? undefined : chosen ?? await this.#defaultPermissionMode())
    return mode === 'auto' && claudeModelRow(model)?.supportsAutoMode === false ? 'default' : mode
  }

  async #syncPermissionMode(entry: SupervisorEntry): Promise<void> {
    const projection = await this.#sidecar.read(entry.sessionId)
    const mode = await this.#permissionModeFor(entry.ownerAgent.session.snapshotEvents(), projection.permissionMode, entry.model)
```

</details>

**依据 6 · 源码核查**：[src/supervisor.ts:1225-1233](https://github.com/Norman-else/dsh-claude/blob/6f0c15ceaf3f5321a634dd1c0804e0ff6284fba0/src/supervisor.ts#L1225-L1233)

启动实际解析会话权限模式

```text
    // stands down for exactly this spawn and re-binds from system/init.
    const pendingRewind = projection.rewind?.pending
    const forkAt = pendingRewind !== undefined && 'resumeAt' in pendingRewind ? pendingRewind.resumeAt : undefined
    const startFresh = pendingRewind !== undefined && 'fresh' in pendingRewind
    const permissionMode = await this.#permissionModeFor(agent.session.snapshotEvents(), projection.permissionMode, model)
    const entry = {
      sessionId,
      ownerAgent: agent,
      cwd,
```

**依据 7 · 源码核查**：[src/permission.ts:167-192](https://github.com/Norman-else/dsh-claude/blob/6f0c15ceaf3f5321a634dd1c0804e0ff6284fba0/src/permission.ts#L167-L192)

活动回合或提问通道缺失的拒绝

<details>
<summary>查看原文（26行）</summary>

```text
export function createPermissionBridge(
  approval: ApprovalRequester,
  activeContext: ActivePermissionContextProvider,
  userQuestion?: UserQuestionBridge,
  planFeedback?: PlanFeedbackGate,
): CanUseTool {
  return async (toolName, input, options) => {
    if (toolName === 'AskUserQuestion') {
      return userQuestion === undefined
        ? {
            behavior: 'deny',
            message: 'DeepSeek Harness user questions are unavailable; the question was cancelled.',
            toolUseID: options.toolUseID,
            decisionClassification: 'user_reject',
          }
        : userQuestion(input, options)
    }
    const active = activeContext()
    if (active === undefined) {
      return {
        behavior: 'deny',
        message: 'No active DeepSeek Harness turn owns this Claude Code action.',
        toolUseID: options.toolUseID,
        decisionClassification: 'user_reject',
      }
    }
```

</details>

**依据 8 · 源码核查**：[src/permission.ts:243-250](https://github.com/Norman-else/dsh-claude/blob/6f0c15ceaf3f5321a634dd1c0804e0ff6284fba0/src/permission.ts#L243-L250)

实际调用宿主审批服务

```text
      const asked = alreadyFullAccess
        ? Promise.resolve<ApprovalOutcome>('allowed-once')
        : approval.request({
            agent: active.agent,
            toolName,
            reason,
            signal: notes === undefined ? options.signal : AbortSignal.any([options.signal, decided.signal]),
          })
```

**依据 9 · 源码核查**：[src/permission.ts:290-312](https://github.com/Norman-else/dsh-claude/blob/6f0c15ceaf3f5321a634dd1c0804e0ff6284fba0/src/permission.ts#L290-L312)

审批答复映射与活动记录

<details>
<summary>查看原文（23行）</summary>

```text
      const outcome = answer.outcome
      // The access selector can change while the approval UI is open. Re-read
      // its durable state so an explicit Full access choice wins over the stale
      // request being closed as rejected/cancelled by that mode transition.
      // Not for a plan: there the user's answer IS the decision, and a Full
      // access switch mid-read must not overturn a rejection they just made.
      const fullAccess = alreadyFullAccess || (!userDecides && await active.hasFullAccess?.() === true)
      const effectiveOutcome = fullAccess ? 'allowed-once' : outcome
      const result = mapApprovalOutcome(effectiveOutcome, input, options.toolUseID)
      if (result.behavior === 'deny') active.recordDenial?.(options.toolUseID)
      await active.appendActivity({
        kind: 'permission',
        phase: effectiveOutcome === 'allowed-once' ? 'completed' : 'denied',
        toolUseId: options.toolUseID,
        toolName,
        title: options.displayName ?? toolName,
        summary: fullAccess
          ? 'Allowed by Full access in DeepSeek Harness'
          : effectiveOutcome === 'allowed-once'
            ? 'Allowed once in DeepSeek Harness'
            : denialMessage(effectiveOutcome),
      })
      return result
```

</details>

**依据 10 · 源码核查**：[src/permission.ts:324-336](https://github.com/Norman-else/dsh-claude/blob/6f0c15ceaf3f5321a634dd1c0804e0ff6284fba0/src/permission.ts#L324-L336)

审批异常保守拒绝

<details>
<summary>查看原文（13行）</summary>

```text
          summary: message,
          isError: true,
          detail: error,
        })
      } catch {
        // The permission path is already fail-closed; a second audit failure cannot widen it.
      }
      return {
        behavior: 'deny',
        message,
        toolUseID: options.toolUseID,
        decisionClassification: 'user_reject',
      }
```

</details>

#### 缺口

- 未测试宿主退出或文件状态
  **影响**：不能用 UI 事件保证跨进程隔离或撤回
  **进一步探讨**：独立工作区核执行身份、状态和进程释放

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 怎样采用一项普通开发任务？

**研究主题**：效果与总成本、采用判断、新假设与验证

#### 完整回答

已有授权 Claude Code 且希望用宿主界面的开发者可观察独立工作区。相较直接运行 CLI，插件把真实 Claude 回合映到 DSH 会话。若运行身份、审批、工具状态或清理不一致，就回原 CLI 并核当前工作区。

#### 证据与依据

**依据 1 · 源码核查**：[cordis.patch.yml:4-23](https://github.com/Norman-else/dsh-claude/blob/6f0c15ceaf3f5321a634dd1c0804e0ff6284fba0/cordis.patch.yml#L4-L23)

Claude preset 与宿主实际挂载

<details>
<summary>查看原文（20行）</summary>

```text
- insert:
    - id: preset-claude
      name: '@deepseek-ai/dsh-agent-preset'
      config:
        id: claude
        name: Claude
        description: Use the local Claude Code as the complete agent runtime inside DSH.
        order: 10
        plugins:
          # Claude Code owns the inner agent loop and tools; this preset
          # contributes only the request-route override.
          - id: claude-code-route
            name: '@norman-else/dsh-claude/preset-route'
            # Entry-local isolate realm: each Agent's preset mount gets its own
            # claudeCommands service instance, read through the registry's
            # serviceFor(), so sessions never share one catalog.
            isolate:
              claudeCommands: true
    - id: llm-claude
      name: '@norman-else/dsh-claude'
```

</details>

**依据 2 · 源码核查**：[src/preset-route.ts:18-40](https://github.com/Norman-else/dsh-claude/blob/6f0c15ceaf3f5321a634dd1c0804e0ff6284fba0/src/preset-route.ts#L18-L40)

宿主请求重定向及呈现专用工具

<details>
<summary>查看原文（23行）</summary>

```text
export function apply(ctx: Context, config: Config = {}): void {
  ctx.on('agent/request', async (_payload, next) => {
    const upstream = await next()
    // The returned model is what the Host writes into this request's header,
    // and that header is the session's persisted selection from then on: write
    // the selector's own id for it, never a spelling no catalog row carries.
    return {
      ...upstream,
      provider: CLAUDE_CODE_PROVIDER,
      model: canonicalClaudeModelId(config.model ?? upstream.model ?? 'default'),
    }
  })
  // Expose the effective Host command names for collision-safe projection.
  // Claude Skills are not registered as Host commands: the Client slash source
  // submits them as ordinary messages, so no command lifecycle row is created.
  ctx.provide(CLAUDE_COMMANDS_SERVICE, {
    list: agent => ctx.commands.list(agent as never),
  })
  // Presentation-only tool mirrors, scoped to this preset's agents: they let
  // the host compute native render intents for the mirrored Claude tool
  // events. Claude Code owns execution; the stub `execute` never runs.
  for (const definition of claudePresenterDefinitions()) {
    ctx.effect(() => ctx.tools.register(definition), `dsh-claude: ${definition.name} presentation`)
```

</details>

**依据 3 · 源码核查**：[src/client/index.tsx:214-218](https://github.com/Norman-else/dsh-claude/blob/6f0c15ceaf3f5321a634dd1c0804e0ff6284fba0/src/client/index.tsx#L214-L218)

会话事件 UI

```text
  const uiConversation = ctx.get('uiConversation') as UiConversationFace | undefined
  if (uiConversation !== undefined) {
    ctx.effect(() => uiConversation.events.register(claudeTurnDefinition), 'dsh-claude: Claude turn marker')
    ctx.effect(() => uiConversation.events.register(claudeActivityStepDefinition), 'dsh-claude: Claude activity flow node')
  }
```

**依据 4 · 源码核查**：[src/index.ts:560-565](https://github.com/Norman-else/dsh-claude/blob/6f0c15ceaf3f5321a634dd1c0804e0ff6284fba0/src/index.ts#L560-L565)

Host 清理及诊断注册

```text
  ctx.effect(() => () => reviewComments.dispose(), 'dsh-claude: review comments store')
  ctx.effect(() => () => supervisor.dispose(), 'dsh-claude: process supervisor')
  ctx.effect(() => () => repositoryStatus.dispose(), 'dsh-claude: repository status cache')
  ctx.inject(['webServer'], webCtx => {
    registerClaudeClientDiagnosticsRoute(webCtx)
    registerClaudeDoctorRoutes(webCtx, subprocess, supervisor, supervisorConfig, bootFailure)
```

#### 缺口

- 没有任务成功率、成本、维护数据
  **影响**：不能判断长时协作净收益
  **进一步探讨**：固定任务按测试与工作区验收

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)
