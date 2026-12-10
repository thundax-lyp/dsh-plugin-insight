# LoopX for DSH

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

源码版本：[0168320](https://github.com/loopx-project/loopx/tree/01683204885f59846a8fda4cbafee165fa8a88c6/packages/dsh-loopx-plugin)

<!-- BEGIN META -->
[![GitHub ★ 6,830](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=6%2C830&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/loopx-project/loopx) [![npm 30d 1,222](https://img.shields.io/static/v1?label=npm+30d&message=1%2C222&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-loopx-plugin) [![最新发布 2026-11-25](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-25&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-loopx-plugin)
<!-- END META -->

> **功能**：为 DeepSeek Harness 安装 LoopX Skill，在当前会话续办经 LoopX 许可的任务，并显示 GoalBar 与工作区面板。

> **亮点**：[Q01](#research-q01) 经同一轮身份的授权和任务送回当前会话，用 pre-step 再次验证竞争消息。[Q02](#research-q02) 已完成却欠选择的原轮进入有界恢复，目标启停动作带状态指纹。

> **主要限制**：[Q02](#research-q02) 暂停是下一次续轮的调度决定，可能保留已认领或获准的本轮。若回执未知，操作者必须独立回读 Goal、DSH 会话事件和任务产出。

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
  - [Q01 · 已经维护 LoopX 目标的开发者怎样在同一 DSH 会话连续推进任务，谁有权决定下一轮？](#detail-section-11)
  - [Q02 · 旧轮完成却欠选择、点击 Pause 或 CLI 回执丢失时，哪些状态可确认？](#detail-section-12)
  - [Q03 · 默认安装、可选 Todo 上下文替换和可选 SDK 模块分别有哪些权限与失败边界？](#detail-section-13)
  - [Q04 · 首次安装、持续执行和恢复分别由谁负责，什么人可以承担一次可控试用？](#detail-section-14)
  - [Q05 · 怎样验证把恢复和暂停状态拆开显示能否避免用户误判当轮已经停止？](#detail-section-15)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：使用 LoopX 管理分轮工作，已将 Goal 与 DSH Agent 正确绑定的开发者，可在同一个会话推进下一待办，读回实际工作结果后再处理新轮。

已有维护者可在 LoopX 中读取绑定与下一项工作，然后手动把任务交给 DSH。需求低频或者目标要求逐次确认时，这条原流程摩擦更低。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| Skill 引导 | 准备或修复当前宿主工作流 | CLI 与 Host 兼容且 bootstrap 成功 |
| 同会话续轮 | 获准后推下一待办回当前会话 | 存在真实 Skill 证据、准确绑定和额度 |
| GoalBar 启停 | 控制 Goal 后续准入 | 读取并核对状态指纹与绑定，暂停未撤销当前轮 |
| 工作区侧栏 | 展示正在运行的 LoopX 控制台 | 固定本机地址，需宿主槽和预先启动的服务 |
| 可选上下文和 SDK 模块 | 调整上下文或核对真实调用身份 | 需单独启用与验证，不作为默认能力 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| Node 24.21.0 起与兼容 DSH | 是 | 加载宿主和 Web 客户端 | 需判断当前 Host 的连接接口与槽 |
| LoopX CLI 2.4.0 起 | 是 | 校验绑定与额度，读原轮回执 | 显式不合格时失败，其他场景按条件托管准备 |
| Python 3.11+、pip 和网络 | 按需 | 准备独立托管 CLI | 已有兼容 CLI 可复用，网络与工具缺失需查 bootstrap |
| 本机 LoopX dashboard 和 DSH 导航槽 | 仅侧栏工作区面板 | 展示独立 LoopX UI | 面板提示探测失败，GoalBar 另判 |
| 外部 SDK 运行时与显式 Loader | 仅额外 SDK 接口 | 只读上下文或受管理的连接 | 默认插件不启动这些工具 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 准备 | 维护者核对固定插件、CLI 与测试 profile | bootstrap 状态明确，LoopX Skill 实际可见 |
| 推进 | 使用者在有唯一绑定的 DSH 会话调用 LoopX Skill | 读取原会话、额度和工作结果；原轮欠选择等待恢复 |
| 退出 | 使用者停止继续排队并核对当前 DSH 轮 | 记录 Goal、预约与任务实际结果，必要时人工继续 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次 | 安装资源及潜在网络，费用未知 | 核版本、Skill、测试目标和绑定 | 固定 DSH 实际部署时间未知 |
| 持续 | CLI 进程、模型上下文与调用 | 复核每轮产出和权限 | 未做时耗或模型支出对照 |
| 失败恢复 | 新增回读和重新接管的时间与资源 | 核 Goal、会话、原轮选项和产出 | 未知回执可能需要先查真实结果 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 原会话续办 | Driver 绑定校验、配额许可与原轮身份 | 实际续办成功率与耗时 |
| 原轮待恢复 | 固定 回执条件触发待人工关注 | 同版本真实恢复用例结果 |
| 上下文替换 | 默认关闭的折叠实现有摘要和估算检查 | 模型缓存、关键约束保持与真实成本 |

> **思考**：[Q02](#research-q02) 暂停是下一次续轮的调度决定，可能保留已认领或获准的本轮。若回执未知，操作者必须独立回读 Goal、DSH 会话事件和任务产出。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01) 经同一轮身份的授权和任务送回当前会话，用 pre-step 再次验证竞争消息。[Q02](#research-q02) 已完成却欠选择的原轮进入有界恢复，目标启停动作带状态指纹。

[Q02](#research-q02) 将目标动作的 Core 指纹与 DSH 会话身份检查结合，并对未知写结果禁止自动重放。[Q03](#research-q03) 可选折叠固定预读期间的锚点，检测干扰后保留原上下文。

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q02](#research-q02) 暂停是下一次续轮的调度决定，可能保留已认领或获准的本轮。若回执未知，操作者必须独立回读 Goal、DSH 会话事件和任务产出。

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q04](#research-q04) 先用关闭额外模块的独立 profile 试一个无外部副作用的任务。若原轮回执不完整、绑定不一致或暂停后仍有执行，就保留现场、核对已有产出，再决定人工继续。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定源码支持准入、回读、同会话恢复和可选实验边界。本轮未验证实际宿主与对照工作结果，界面分离方案属于未验证设计。

- 已检查：作者 README、包清单、源码路径 packages/dsh-loopx-plugin/cordis.patch.yml、packages/dsh-loopx-plugin/src/index.ts、packages/dsh-loopx-plugin/src/driver.ts、packages/dsh-loopx-plugin/src/goalbar/service.ts、packages/dsh-loopx-plugin/src/todo-unit-fold.ts、packages/dsh-loopx-plugin/src/todo-unit-fold-coordinator.ts、packages/dsh-loopx-plugin/src/native-operation-context.ts、packages/dsh-loopx-plugin/src/native-operation.ts、packages/dsh-loopx-plugin/package.json、packages/dsh-loopx-plugin/src/cli.ts、packages/dsh-loopx-plugin/src/init-command.ts、packages/dsh-loopx-plugin/README.md、packages/dsh-loopx-plugin/src/client/index.tsx、packages/dsh-loopx-plugin/src/client/dashboard.tsx 及固定范围 inventory；组件：packages/dsh-loopx-plugin。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：覆盖独立 DSH 子包及其关键宿主接口调用。旧版本对照来自正式快照嵌入源码。未全审 LoopX Core，也没有运行发行包或真实 DSH/SDK。
- 下一步：[Q05](#research-q05) 用可回滚任务在独立 profile 对照无需恢复、原轮待恢复、暂停仍有认领和回执未知四类状态。实际会话日志与工作产出分别留证。

**分析版本**

- **仓库**：[loopx-project/loopx](https://github.com/loopx-project/loopx)
- **版本号**：0.1.1-beta.8（[固定提交 0168320](https://github.com/loopx-project/loopx/tree/01683204885f59846a8fda4cbafee165fa8a88c6)）
- **版本日期**：2026-12-10（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q05](#research-q05) 分开显示 Goal 已停止接纳、当前原生轮已认领和原轮待恢复，可能降低操作者误把暂停当即时终止的比例。

[Q05](#research-q05) 用可回滚任务在独立 profile 对照无需恢复、原轮待恢复、暂停仍有认领和回执未知四类状态。实际会话日志与工作产出分别留证。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .ts | source | 25 | 11121 | 10061 | 393 | — |
| .md | source | 2 | 957 | — | — | 7800 |
| .mjs | source | 13 | 3277 | 3046 | 107 | — |
| .tsx | source | 3 | 389 | 328 | 34 | — |
| .ts | test | 15 | 12202 | 11302 | 114 | — |
| .tsx | test | 2 | 1267 | 1165 | 9 | — |

</details>

**活跃度**

Issue 活跃度数据暂未获取（查询日期：2026-12-10），可前往 [GitHub Issues](https://github.com/loopx-project/loopx/issues) 查看。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：已有 LoopX 目标的开发者如何在同一 DSH 会话里推进下一项可检任务，遇到未结算、暂停和可选上下文改写时如何判断状态？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 已经维护 LoopX 目标的开发者怎样在同一 DSH 会话连续推进任务，谁有权决定下一轮？

**研究主题**：场景与需求、功能与机制、贡献与相对优势

#### 完整回答

目标用户已经有 LoopX Goal、当前 DSH 会话和需要逐轮确认的待办。人工办法是查看绑定、确定是否可运行，再把下一任务交回会话。插件让真实技能调用、绑定校验与任务路由处于一条链上，GoalBar 则展示目标与会话的关联。合格结果需要核对所用目标、实际运行的轮与可见产出，自动排队的成功不能代替任务验收。对每次都要人亲自选择的一次性任务，原有手动方法仍简单。

固定补丁分别挂载包根、初始化行、Driver 和 observer。包根注册 GoalBar 的 DSH 共享 API，无第二个 Driver。Driver 只在本会话收到宿主原生 LoopX Skill 调用证据后才有资格，工具调用还要等匹配的成功结果，源码同时识别 0.2.2 工具消息与较旧的用户角色结果，而普通文本并不激活。评估时向 LoopX 读唯一绑定、额度许可和带同一轮 ID 的 heartbeat，再交给同一 Agent。额度可能提供原始结果或已固定的分页捕获；分页读取走独立重试，失败不会被当作许可。执行前后都要核对预约和权威状态，竞争输入使插件撤回自己的消息；新版本在下游已经许可人类输入时保留该人类步骤。Goal、Todo 和配额仍由 LoopX 决策。

#### 证据与依据

**依据 1 · 源码核查**：[packages/dsh-loopx-plugin/cordis.patch.yml:1-16](https://github.com/loopx-project/loopx/blob/01683204885f59846a8fda4cbafee165fa8a88c6/packages/dsh-loopx-plugin/cordis.patch.yml#L1-L16)

宿主、初始化、Driver 和 observer 分行。

<details>
<summary>查看原文（16行）</summary>

```text
# LoopX owns Goal, Todo, quota, and thread-binding authority.
- insert:
    # The package-root Host row is also the discovery anchor for dsh.client.
    - id: loopx-goalbar
      name: dsh-loopx-plugin

    - id: loopx-init-command
      name: dsh-loopx-plugin/init-command

    - id: loopx-driver
      name: dsh-loopx-plugin/driver

    # Loaded as its own default-off Cordis row. It has no Driver or Agent
    # injection and registers only session publication hooks when fully pinned.
    - id: loopx-shadow-observer
      name: dsh-loopx-plugin/observer
```

</details>

**依据 2 · 源码核查**：[packages/dsh-loopx-plugin/src/index.ts:10-27](https://github.com/loopx-project/loopx/blob/01683204885f59846a8fda4cbafee165fa8a88c6/packages/dsh-loopx-plugin/src/index.ts#L10-L27)

包根只挂一个 GoalBar 服务。

<details>
<summary>查看原文（18行）</summary>

```text
export const name = 'dsh-loopx-plugin'
export const inject = ['agents', 'connection', 'loopxBootstrap']

/** Package-root Host plugin: one GoalBar service, never a second Driver. */
export function apply(ctx: Context): void {
  ctx.effect(() => {
    const service = createGoalBarService({
      getAgent: sessionId => ctx.agents.get(sessionId as Agent['id']),
      coordinator: goalBarCoordinator,
      resolveCommand: signal => resolvePluginLoopXCommand({ signal }),
      warn: message => { ctx.logger.warn(message) },
    })
    const disposeRpc = registerGoalBarConnectionTransport(ctx.connection, service)
    return async () => {
      await service.dispose()
      await disposeRpc()
    }
  }, 'dsh-loopx GoalBar Host service')
```

</details>

**依据 3 · 源码核查**：[packages/dsh-loopx-plugin/src/driver.ts:381-416](https://github.com/loopx-project/loopx/blob/01683204885f59846a8fda4cbafee165fa8a88c6/packages/dsh-loopx-plugin/src/driver.ts#L381-L416)

按 DSH typed skill 事件识别激活。

<details>
<summary>查看原文（36行）</summary>

```text
function exactUserActivation(event: SessionEvent): boolean {
  if (event.type !== 'user/message') return false
  const data = record(event.data)
  const source = record(data?.source)
  return source?.kind === 'skill-invocation'
    && source.name === 'loopx'
    && source.form === 'instructions'
}

function exactModelActivationCall(event: SessionEvent): string | undefined {
  if (event.type !== 'tool/call') return undefined
  const data = record(event.data)
  const callId = eventCallId(data?.callId)
  if (callId === undefined || data?.name !== 'skill'
    || typeof data.arguments !== 'string') return undefined
  let parsed: unknown
  try {
    parsed = JSON.parse(data.arguments)
  } catch {
    return undefined
  }
  return record(parsed)?.name === 'loopx' ? callId : undefined
}

function foldActivationEvent(
  projection: ActivationProjection,
  event: SessionEvent,
): void {
  if (projection.activated) return
  if (exactUserActivation(event)) {
    projection.activated = true
    projection.pendingModelCalls.clear()
    return
  }
  if (event.type === 'tool/call') {
    const data = record(event.data)
```

</details>

**依据 4 · 源码核查**：[packages/dsh-loopx-plugin/src/driver.ts:425-452](https://github.com/loopx-project/loopx/blob/01683204885f59846a8fda4cbafee165fa8a88c6/packages/dsh-loopx-plugin/src/driver.ts#L425-L452)

按相同调用 ID 识别旧式及 0.2.2 的成功工具回应。

<details>
<summary>查看原文（28行）</summary>

```text
  if (event.type !== 'tool/result') return
  const data = record(event.data)
  const message = record(data?.message)
  const source = record(message?.source)
  const callId = eventCallId(source?.callId)
  if (callId === undefined) return
  const matched = projection.pendingModelCalls.delete(callId)
  const content = message?.content
  const block = Array.isArray(content) && content.length === 1
    ? record(content[0])
    : undefined
  // DSH 0.2.2 records a tool result as a tool-role message whose call id and
  // error flag sit on the message; older hosts used a user-role message
  // carrying one tool-result block. Accept both.
  const legacyResult = message?.role === 'user'
    && block?.type === 'tool-result'
    && block.toolCallId === callId
    && (block.isError === undefined || block.isError === false)
  const toolRoleResult = message?.role === 'tool'
    && message.toolCallId === callId
    && (message.isError === undefined || message.isError === false)
  const successful = source?.kind === 'tool'
    && (legacyResult || toolRoleResult)
    && data?.error === undefined
  if (matched && successful) {
    projection.activated = true
    projection.pendingModelCalls.clear()
  }
```

</details>

**依据 5 · 源码核查**：[packages/dsh-loopx-plugin/src/driver.ts:1543-1560](https://github.com/loopx-project/loopx/blob/01683204885f59846a8fda4cbafee165fa8a88c6/packages/dsh-loopx-plugin/src/driver.ts#L1543-L1560)

先核对指向当前 Agent 的唯一绑定。

<details>
<summary>查看原文（18行）</summary>

```text
    setStage('resolve-command')
    const command = await this.loopXCommand(signal)
    this.ensureReady(state, signal, session)
    setStage('resolve-binding')
    const bindingPayload = await this.resolveBinding(command, state.agent, signal)
    this.ensureReady(state, signal, session)
    if (bindingPayload.ok !== true) {
      throw new LoopXCliError(
        'typed_failure',
        'LoopX binding authority rejected automatic continuation',
        false,
      )
    }
    const binding = exactBinding(bindingPayload, String(state.agent.id))
    if (binding === undefined) {
      state.recoveryAttention = undefined
      return { kind: 'wait', schedulerToken: '', unchangedPolls: 0 }
    }
```

</details>

**依据 6 · 源码核查**：[packages/dsh-loopx-plugin/src/driver.ts:1580-1605](https://github.com/loopx-project/loopx/blob/01683204885f59846a8fda4cbafee165fa8a88c6/packages/dsh-loopx-plugin/src/driver.ts#L1580-L1605)

额度与绑定、原轮身份匹配。

<details>
<summary>查看原文（26行）</summary>

```text
    }
    state.retrySelection = false
    turnInstanceId ??= this.makeTurnInstanceId()
    const quota = await this.readQuota(
      command,
      state.agent,
      binding,
      turnInstanceId,
      { signal, includeSelectedTodo: this.tracksSettledTodoUnits },
    )
    this.ensureReady(state, signal, session)
    if (quota.ok !== true) {
      throw new LoopXCliError(
        'typed_failure',
        'LoopX quota authority rejected automatic continuation',
        receiptWriteFailed(quota, turnInstanceId),
      )
    }
    if (typeof quota.should_run !== 'boolean' || !exactQuotaContext(quota, binding)
      || (quota.should_run === true && !exactQuotaReceipt(quota, turnInstanceId))) {
      throw new LoopXCliError(
        'invalid_schema',
        'LoopX quota response did not match the bound Goal and Agent',
        false,
      )
    }
```

</details>

**依据 7 · 源码核查**：[packages/dsh-loopx-plugin/src/driver.ts:1623-1648](https://github.com/loopx-project/loopx/blob/01683204885f59846a8fda4cbafee165fa8a88c6/packages/dsh-loopx-plugin/src/driver.ts#L1623-L1648)

等待条件及读取 heartbeat。

<details>
<summary>查看原文（26行）</summary>

```text
    if (quota.should_run !== true) {
      const wait = schedulerWait(quota, state.schedulerToken, state.unchangedPolls)
      const recovery = record(quota.unsettled_host_turn_recovery)
      const attention = quota.should_run === false
        && recovery?.schema_version === 'unsettled_host_turn_recovery_v0'
        && recovery.state === 'attention_required'
      state.recoveryAttention = attention ? binding : undefined
      return attention ? { ...wait, recoveryAttention: binding } : wait
    }
    // A verified new Core decision clears the old hold even if reading its
    // task body later fails. A body transport error cannot revive a prior wait.
    state.recoveryAttention = undefined
    setStage('heartbeat')
    const heartbeat = await this.readHeartbeat(
      command,
      state.agent,
      binding,
      turnInstanceId,
      signal,
    )
    this.ensureReady(state, signal, session)
    if (heartbeat.ok !== true) {
      throw new LoopXCliError(
        'typed_failure',
        'LoopX heartbeat authority rejected automatic continuation',
        false,
```

</details>

**依据 8 · 源码核查**：[packages/dsh-loopx-plugin/src/driver.ts:1808-1836](https://github.com/loopx-project/loopx/blob/01683204885f59846a8fda4cbafee165fa8a88c6/packages/dsh-loopx-plugin/src/driver.ts#L1808-L1836)

固定额度捕获读取与再次校验。

<details>
<summary>查看原文（29行）</summary>

```text
    const quota = await runJsonCommand(
      command,
      [
        '--registry', '.loopx/registry.json',
        '--format', 'json',
        ...coreRouteArgs(command),
        'quota', 'should-run',
        '--goal-id', binding.goalId,
        '--agent-id', binding.agentId,
        '--runtime-profile', 'generic_cli',
        ...(progressive && revalidateOnly ? [] : ['--include-detail', 'scheduler']),
        '--turn-instance-id', turnInstanceId,
      ],
      {
        ...options,
        ...(progressive ? {} : { env: { ...process.env, LOOPX_CONTEXT_DELIVERY: 'off' } }),
        validate: payload => rawAdmission(payload) || (progressive && quotaNavigationReference(payload) !== undefined),
      },
    )
    const reference = progressive ? quotaNavigationReference(quota) : undefined
    if (reference === undefined) return quota
    // Retry the exact saved page on transport loss, outside the guard retry.
    const decision = await readQuotaCapture(
      command, reference, options, revalidateOnly, includeSelectedTodo,
    )
    if (!rawAdmission(decision)) {
      throw new LoopXCliError('invalid_schema', 'LoopX quota capture did not match the bound Goal', false)
    }
    return decision
```

</details>

**依据 9 · 源码核查**：[packages/dsh-loopx-plugin/src/driver.ts:1207-1235](https://github.com/loopx-project/loopx/blob/01683204885f59846a8fda4cbafee165fa8a88c6/packages/dsh-loopx-plugin/src/driver.ts#L1207-L1235)

实际 pre-step 预约与竞争检查。

<details>
<summary>查看原文（29行）</summary>

```text
    const state = this.stateFor(agent)
    const reservation = state.reservation
    const submitted = reservation === undefined
      ? messages.find(message => isDriverMessage(message))
      : messages.find(message => message.id === reservation.messageId)
        ?? messages.find(message => isDriverMessage(message))
    if (submitted === undefined) return next()
    const startedAt = performance.now()
    if (reservation === undefined || !sameReservation(submitted, reservation)
      || reservation.phase !== 'claimed') {
      this.warn(`dsh-loopx-driver: ${preStepRejection(reservation === undefined ? 'missing-reservation' : !sameReservation(submitted, reservation) ? 'reservation-mismatch' : 'reservation-not-claimed', messages, submitted, startedAt)}`)
      if (reservation !== undefined && submitted.id === reservation.messageId) {
        this.retireReservation(state)
      }
      this.restoreCompetingMessages(agent, otherStepInputs(messages, submitted))
      return { kind: 'reject' }
    }
    if (messages.some(message => message.id !== submitted.id && !isHostContextMessage(message))) {
      this.warn(`dsh-loopx-driver: ${preStepRejection('competing-messages', messages, submitted, startedAt)}`)
      this.retireReservation(state)
      this.restoreCompetingMessages(agent, otherStepInputs(messages, submitted))
      return { kind: 'reject' }
    }

    if (!(await this.authorityStillAllows(state, reservation, signal))) {
      this.warn(`dsh-loopx-driver: ${preStepRejection('authority-before-next', messages, submitted, startedAt)}`)
      this.retireReservation(state)
      this.restoreCompetingMessages(agent, otherStepInputs(messages, submitted))
      this.requestEvaluation(state)
```

</details>

**依据 10 · 源码核查**：[packages/dsh-loopx-plugin/src/driver.ts:1258-1278](https://github.com/loopx-project/loopx/blob/01683204885f59846a8fda4cbafee165fa8a88c6/packages/dsh-loopx-plugin/src/driver.ts#L1258-L1278)

保留下游批准的人类输入，并再次核权。

<details>
<summary>查看原文（21行）</summary>

```text
    const admitted = decision.messages.find(message => message.id === reservation.messageId)
    if (decision.messages.filter(message => !isHostContextMessage(message)).length !== 1
      || admitted === undefined
      || !sameReservation(admitted, reservation)) {
      this.warn(`dsh-loopx-driver: ${preStepRejection('downstream-batch', decision.messages, submitted, startedAt)}`)
      this.retireReservation(state)
      const remaining = otherStepInputs(decision.messages, submitted)
      const acceptedInputs = remaining.filter(message => !inboxContains(agent.inbox, message.id))
      if (acceptedInputs.some(message => message.source.kind === 'user')) {
        // Keep the downstream-approved human step. Putting the messages back
        // after a rejection would leave them parked until another Host wake.
        return { ...decision, messages: acceptedInputs }
      }
      const restoredWork = this.restoreCompetingMessages(agent, remaining)
      if (!restoredWork && !inboxHasIndependentInput(agent.inbox)) {
        this.setErrorPause(state, true)
      }
      return { kind: 'reject' }
    }
    if (!(await this.authorityStillAllows(state, reservation, signal))) {
      this.warn(`dsh-loopx-driver: ${preStepRejection('authority-after-next', decision.messages, submitted, startedAt)}`)
```

</details>

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 旧轮完成却欠选择、点击 Pause 或 CLI 回执丢失时，哪些状态可确认？

**研究主题**：功能与机制、缺陷与关键质疑、工程质量与复用

#### 完整回答

本版在正常排下一轮之前读原始选择回执。若原 Turn 仍有选择和归属义务，复用原 turnInstanceId；累计完成两次仍未解决且没有显式重试请求时转为待人工恢复。Core 若报告未结算轮须关注也可进入该状态。看到 DSH 一轮完成不会直接获得新的 LoopX 工作机会；看到恢复状态也不说明旧轮副作用可以撤回。

GoalBar 的动作在 Host 侧重新查当前会话、绑定和目标可操作状态。真正执行时还带上刚读取的 Core 状态指纹，请求无结果则报告 operation_result_unknown，客户端不能凭此重复写。动作有已应用和回读/Driver 同步失败的不同结果；浏览器断线不会在已发起后取消宿主回读。暂停完成后 Driver 取消待评估、保留已认领或获准的当前轮，pre-step 仍核原绑定，保留预约可绕过已停止目标的重新额度判断。操作前应分别检查 Goal 停止接纳、预约、当前原生轮和实际材料状态。

#### 证据与依据

**依据 1 · 源码核查**：[packages/dsh-loopx-plugin/src/driver.ts:100-108](https://github.com/loopx-project/loopx/blob/01683204885f59846a8fda4cbafee165fa8a88c6/packages/dsh-loopx-plugin/src/driver.ts#L100-L108)

原始选择恢复的完成次数上限。

```text

const HOST_SURFACE = 'deepseek-harness-native'
const RESOLUTION_SCHEMA = 'loopx_thread_agent_binding_resolution_v0'
const HEARTBEAT_SCHEMA = 'heartbeat_agent_input_v1'
const CONTINUATION_SCHEMA = 'loopx_dsh_continuation_v0'
const RECEIPT_READBACK_SCHEMA = 'quota_receipt_readback_v0'
const DEFAULT_WAIT_MS = 5 * 60_000
const MAX_WAIT_MS = 24 * 60 * 60_000
const SELECTION_RECOVERY_COMPLETION_LIMIT = 2
```

**依据 2 · 源码核查**：[packages/dsh-loopx-plugin/src/driver.ts:1562-1584](https://github.com/loopx-project/loopx/blob/01683204885f59846a8fda4cbafee165fa8a88c6/packages/dsh-loopx-plugin/src/driver.ts#L1562-L1584)

读取原 Turn 回执，重用轮 ID 或等待关注。

<details>
<summary>查看原文（23行）</summary>

```text
    setStage('quota')
    const selection = state.activation.pendingSelection
    let turnInstanceId: string | undefined
    if (selection !== undefined
      && selection.goalId === binding.goalId && selection.agentId === binding.agentId) {
      const receipt = await this.readSelectionReceipt(command, state.agent, selection, signal)
      this.ensureReady(state, signal, session)
      if (receipt.selection_required === true && receipt.settlement_binding_owed === true) {
        if (!state.retrySelection && selection.completedAttempts >= SELECTION_RECOVERY_COMPLETION_LIMIT) {
          return { kind: 'wait', recoveryAttention: binding }
        }
        turnInstanceId = selection.turnInstanceId
      } else {
        state.activation.pendingSelection = undefined
        state.recoveryAttention = undefined
      }
    } else {
      state.activation.pendingSelection = undefined
    }
    state.retrySelection = false
    turnInstanceId ??= this.makeTurnInstanceId()
    const quota = await this.readQuota(
      command,
```

</details>

**依据 3 · 源码核查**：[packages/dsh-loopx-plugin/src/driver.ts:1623-1634](https://github.com/loopx-project/loopx/blob/01683204885f59846a8fda4cbafee165fa8a88c6/packages/dsh-loopx-plugin/src/driver.ts#L1623-L1634)

接收 Core 对未结算轮的待关注状态。

<details>
<summary>查看原文（12行）</summary>

```text
    if (quota.should_run !== true) {
      const wait = schedulerWait(quota, state.schedulerToken, state.unchangedPolls)
      const recovery = record(quota.unsettled_host_turn_recovery)
      const attention = quota.should_run === false
        && recovery?.schema_version === 'unsettled_host_turn_recovery_v0'
        && recovery.state === 'attention_required'
      state.recoveryAttention = attention ? binding : undefined
      return attention ? { ...wait, recoveryAttention: binding } : wait
    }
    // A verified new Core decision clears the old hold even if reading its
    // task body later fails. A body transport error cannot revive a prior wait.
    state.recoveryAttention = undefined
```

</details>

**依据 4 · 源码核查**：[packages/dsh-loopx-plugin/src/goalbar/service.ts:700-731](https://github.com/loopx-project/loopx/blob/01683204885f59846a8fda4cbafee165fa8a88c6/packages/dsh-loopx-plugin/src/goalbar/service.ts#L700-L731)

由宿主核对绑定、状态指纹和 Agent 存活。

<details>
<summary>查看原文（32行）</summary>

```text
    )
    if (binding.kind === 'ambiguous') {
      this.logAmbiguity(request.sessionId, binding.uniquePairCount)
    }
    if (validationSignal.aborted || !this.captureIsCurrent(capture)) {
      return { kind: 'rejected', code: 'binding_validation_failed' }
    }
    if (binding.kind !== 'bound') {
      return { kind: 'rejected', code: 'binding_validation_failed' }
    }
    if (binding.goalId !== request.expected.goalId
      || binding.loopxAgentId !== request.expected.loopxAgentId) {
      return { kind: 'rejected', code: 'binding_mismatch' }
    }

    const activation = await readGoalBarActivation(cliOptions, binding.goalId)
    if (validationSignal.aborted || !this.captureIsCurrent(capture)) {
      return { kind: 'rejected', code: 'binding_validation_failed' }
    }
    if (activation.kind !== 'value' || activation.stateFingerprint === undefined) {
      return { kind: 'rejected', code: 'binding_validation_failed' }
    }
    const actionable = request.op === 'start'
        ? activation.goalActivation === 'stopped' && capture.agent.status === 'idle'
        : activation.goalActivation === 'active'
    if (!actionable) return { kind: 'rejected', code: 'not_actionable' }

    // Last identity/status fence before the child is synchronously launched.
    if (validationSignal.aborted
      || !this.captureIsCurrent(capture)
      || (request.op === 'start' && capture.agent.status !== 'idle')) {
      return { kind: 'rejected', code: 'binding_validation_failed' }
```

</details>

**依据 5 · 源码核查**：[packages/dsh-loopx-plugin/src/goalbar/service.ts:733-765](https://github.com/loopx-project/loopx/blob/01683204885f59846a8fda4cbafee165fa8a88c6/packages/dsh-loopx-plugin/src/goalbar/service.ts#L733-L765)

提交带指纹的固定变更，未知时不重放。

<details>
<summary>查看原文（33行）</summary>

```text
    const targetState = request.op === 'start' ? 'active' : 'stopped'
    const operation = request.op === 'start' ? 'resume' : 'stop'
    let verified = false
    try {
      await runJsonMutationCommand(command, [
        '--registry', GOALBAR_PROJECT_REGISTRY,
        '--format', 'json',
        'goal-lifecycle',
        '--goal-id', binding.goalId,
        '--operation', operation,
        '--actor-kind', 'owner',
        '--expected-state-fingerprint', activation.stateFingerprint,
        '--execute',
      ], {
        runner: this.runner,
        cwd: capture.cwd,
        env: this.env,
        timeoutMs: this.actionTimeoutMs,
        maxOutputBytes: this.actionMaxOutputBytes,
        validate: payload => decodeGoalBarLifecycleExecutionV1(
          payload,
          binding.goalId,
          targetState,
        ),
      })
      verified = true
    } catch {
      return { kind: 'unknown', code: 'operation_result_unknown' }
    } finally {
      // Release the local operation after the runner has verified the result
      // or reported it unknown. Never replay a lifecycle mutation here.
      admission.resolveMutation()
    }
```

</details>

**依据 6 · 源码核查**：[packages/dsh-loopx-plugin/src/goalbar/service.ts:768-792](https://github.com/loopx-project/loopx/blob/01683204885f59846a8fda4cbafee165fa8a88c6/packages/dsh-loopx-plugin/src/goalbar/service.ts#L768-L792)

拆分已应用、Driver 同步与回读结果。

<details>
<summary>查看原文（25行）</summary>

```text
    let driverReceipt: GoalBarDriverActionReceipt
    try {
      driverReceipt = request.op === 'start'
        ? await this.coordinator.evaluateActivatedSession(capture)
        : await this.coordinator.cancelQueued(capture)
    } catch {
      driverReceipt = { kind: 'unavailable', reason: 'driver_unavailable' }
    }

    // Browser disconnect after launch does not cancel authoritative readback.
    const postRead = await this.readResult(
      request.sessionId,
      this.disposal.signal,
    )
    if (postRead.kind !== 'present'
      || postRead.snapshot.goalId !== request.expected.goalId
      || postRead.snapshot.loopxAgentId !== request.expected.loopxAgentId) {
      return { kind: 'applied_with_warning', code: 'post_read_failed' }
    }
    if (driverReceipt.kind !== 'applied') {
      return {
        kind: 'applied_with_warning',
        code: 'driver_sync_failed',
        snapshot: postRead.snapshot,
        baseSessionEventSeq: postRead.baseSessionEventSeq,
```

</details>

**依据 7 · 源码核查**：[packages/dsh-loopx-plugin/src/driver.ts:1110-1128](https://github.com/loopx-project/loopx/blob/01683204885f59846a8fda4cbafee165fa8a88c6/packages/dsh-loopx-plugin/src/driver.ts#L1110-L1128)

保留已认领及已准入预约，停止后续评估。

<details>
<summary>查看原文（19行）</summary>

```text
  async cancelQueued(
    capture: GoalBarSessionCapture,
  ): Promise<GoalBarDriverActionReceipt> {
    if (!this.captureIsLive(capture)) {
      return { kind: 'unavailable', reason: 'session_unavailable' }
    }
    const state = this.stateFor(capture.agent)
    if (state.stopping || state.activation.session !== capture.session) {
      return { kind: 'unavailable', reason: 'session_unavailable' }
    }

    const retained = retainedState(capture.agent, capture.session)
    retained.goalBarPaused = true
    const reservation = state.reservation
    if (reservation?.phase === 'claimed' || reservation?.phase === 'admitted') {
      reservation.preserveAcrossPause = true
    }
    state.retrySelection = false
    this.cancelPending(state)
```

</details>

**依据 8 · 源码核查**：[packages/dsh-loopx-plugin/src/driver.ts:1685-1708](https://github.com/loopx-project/loopx/blob/01683204885f59846a8fda4cbafee165fa8a88c6/packages/dsh-loopx-plugin/src/driver.ts#L1685-L1708)

停后保留预约须匹配原 Goal/Agent 条件。

<details>
<summary>查看原文（24行）</summary>

```text
      if (bindingPayload.ok !== true) {
        throw new LoopXCliError('typed_failure', 'LoopX binding authority rejected automatic continuation', false)
      }
      const binding = exactBinding(bindingPayload, String(state.agent.id))
      if (binding?.goalId !== reservation.goalId || binding.agentId !== reservation.agentId) {
        return false
      }
      if (reservation.preserveAcrossPause) {
        return this.reservationIsCurrent(state, reservation, signal)
      }
      const quota = await this.readQuota(
        command,
        state.agent,
        reservation,
        reservation.turnInstanceId,
        { signal, revalidateOnly: true },
      )
      if (!this.reservationIsCurrent(state, reservation, signal)) return false
      if (reservation.preserveAcrossPause) return true
      if (quota.ok !== true) {
        throw new LoopXCliError('typed_failure', 'LoopX quota authority rejected automatic continuation',
          receiptWriteFailed(quota, reservation.turnInstanceId))
      }
      return exactQuota(quota, reservation, reservation.turnInstanceId)
```

</details>

#### 缺口

- 未运行本版本的真实 DSH 会话竞争和 Core 状态并发。
  **影响**：不能声明所有竞态已阻断或 Pause 已停止当前轮。
  **进一步探讨**：在无副作用任务上分别在 queued、claimed、admitted 阶段暂停，并独立核对 Goal 和 DSH 事件。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 默认安装、可选 Todo 上下文替换和可选 SDK 模块分别有哪些权限与失败边界？

**研究主题**：功能与机制、工程质量与复用、缺陷与关键质疑

#### 完整回答

Todo Fold 和更进一步的单元决策只在 Driver 显式提供配置时注入，默认 patch 没有这些开关。Fold 在可核实的已结算单元上先做宿主支持、安静边界和位置锚点检查。异步预读记录 Session、位置、事件与待办，预读中如果用户输入、尾部或单元状态变化，保留原始上下文。通过预算和载荷检查后，写入一条带来源指针的回执消息并用 Surface replace 替换所涉尾段；源码回报前缀摘要是否保持，不能换算为模型服务实际缓存或节费。另有配置才会进入反事实分支，不能把可选逻辑算成默认自我优化。

另两个 SDK 子路径需由拥有宿主主动挂载。只读工具从真实执行对象、Host 当前 Agent 与 open Turn 投影取身份，输出有限模型选项，执行许可及线端证明恒为 false。操作传输则需要宿主提供绝对本地连接路径，用本轮调用身份封装请求；连接返回体或超时结果不能据此证明审批已消费或业务动作成功，代码没有自动重试。对照同版本 package 声明与默认补丁，不能将这些子路径误列为开箱模型工具，也不能从包内传输推断另一边的授权、实际用途或外部执行。

#### 证据与依据

**依据 1 · 源码核查**：[packages/dsh-loopx-plugin/src/driver.ts:2088-2104](https://github.com/loopx-project/loopx/blob/01683204885f59846a8fda4cbafee165fa8a88c6/packages/dsh-loopx-plugin/src/driver.ts#L2088-L2104)

额外 Todo 策略由显式配置派生。

<details>
<summary>查看原文（17行）</summary>

```text
export function apply(
  ctx: Context,
  config?: {
    readonly todoUnitFold?: TodoUnitFoldPolicy | undefined
    readonly todoUnitMetaDecision?: TodoUnitMetaDecisionPolicy | undefined
  },
): void {
  const forkedHandles = new Map<SessionId, AgentHandle>()
  const resolvedMetaDecision: TodoUnitMetaDecisionPolicy | undefined =
    config?.todoUnitMetaDecision !== undefined
      ? {
          ...config.todoUnitMetaDecision,
          forkCleanSession: config.todoUnitMetaDecision.forkCleanSession ?? (async req => {
            if (req.signal.aborted) {
              throw new LoopXCliError('aborted', 'counterfactual fork cancelled', false)
            }
            await runJsonMutationCommand(
```

</details>

**依据 2 · 源码核查**：[packages/dsh-loopx-plugin/src/driver.ts:2143-2150](https://github.com/loopx-project/loopx/blob/01683204885f59846a8fda4cbafee165fa8a88c6/packages/dsh-loopx-plugin/src/driver.ts#L2143-L2150)

只给显式配置注入相应 Driver 策略。

```text
    isLiveAgent: agent => ctx.agents.get(agent.id) === agent,
    resolveCommand: signal => resolvePluginLoopXCommand({ signal }),
    runDetached: operation => ctx.agents.withoutInitiator(operation),
    warn: message => { ctx.logger.warn(message) },
    onAdmissionChange: session => { goalBarCoordinator.publishAdmissionChange(session) },
    ...(config?.todoUnitFold !== undefined ? { todoUnitFold: config.todoUnitFold } : {}),
    ...(resolvedMetaDecision !== undefined ? { todoUnitMetaDecision: resolvedMetaDecision } : {}),
  })
```

**依据 3 · 源码核查**：[packages/dsh-loopx-plugin/src/todo-unit-fold.ts:442-463](https://github.com/loopx-project/loopx/blob/01683204885f59846a8fda4cbafee165fa8a88c6/packages/dsh-loopx-plugin/src/todo-unit-fold.ts#L442-L463)

默认禁用，先核历史替换能力、安静边界和锚点。

<details>
<summary>查看原文（22行）</summary>

```text
  if (policy?.enabled !== true) {
    return failPreflight('disabled', 'disabled')
  }
  const effectiveHostId = request.hostId ?? 'dsh'
  const effectiveSurfaceOp = request.surfaceOp ?? (effectiveHostId === 'dsh' ? 'replace' : undefined)
  const erasureSafety = evaluateHostHistoryErasureSafety({
    hostId: effectiveHostId,
    supportedCapabilities: request.supportedCapabilities ?? DEFAULT_CAPABILITIES_BY_HOST[effectiveHostId] ?? [],
    surfaceOp: effectiveSurfaceOp,
    iterationContext: request.iterationContext,
    sessionAction: request.sessionAction,
    forcedSessionMode: request.forcedSessionMode,
  })
  if (!erasureSafety.erasesNativeHistory) {
    return failPreflight('fallback_keep_raw', erasureSafety.fallbackReason ?? 'native_resume_retains_history')
  }
  if (request.quiescentBoundary === false) {
    return failPreflight('fallback_keep_raw', request.nonQuiescentReason ?? 'non_quiescent_boundary')
  }

  const anchor = request.anchor ?? storedAnchor
  if (!anchor) return failPreflight('fallback_keep_raw', 'missing_anchor')
```

</details>

**依据 4 · 源码核查**：[packages/dsh-loopx-plugin/src/todo-unit-fold-coordinator.ts:132-169](https://github.com/loopx-project/loopx/blob/01683204885f59846a8fda4cbafee165fa8a88c6/packages/dsh-loopx-plugin/src/todo-unit-fold-coordinator.ts#L132-L169)

预读后核 Session、锚点、用户消息、尾段和状态。

<details>
<summary>查看原文（38行）</summary>

```text
): string | null {
  if (
    driverDisposed || state.stopping || agent.session !== pin.session
    || state.activation.session !== pin.activationSession
    || agent.id !== agent.session.id || agent.id !== agent.session.header.id
  ) {
    return 'session_changed_during_prefetch'
  }
  if (retained.activeTodoUnit !== pin.activeUnit) {
    return 'active_unit_changed_during_prefetch'
  }
  const currentStoredAnchor = todoId ? retained.todoUnitAnchors?.get(todoId) : undefined
  const currentAnchor = anchorOverride ?? currentStoredAnchor
  if (
    currentAnchor !== pin.anchor
    || currentStoredAnchor !== pin.storedAnchor
    || (retained.todoUnitStepCount ?? 0) !== pin.stepCount
  ) {
    return 'segment_advanced_during_prefetch'
  }
  const events = pin.session.snapshotEvents()
  const newEvents = events.filter((ev, idx) => idx >= pin.eventCount || Number(ev.seq) > pin.lastEventSeq)
  if (newEvents.some(ev => ev.type === 'user/message')) {
    return 'user_message_during_prefetch'
  }
  if (newEvents.some(ev => (
    ev.type === 'step/start' || ev.type === 'turn/start'
    || ev.type === 'assistant/message' || ev.type === 'tool/call' || ev.type === 'tool/result'
  ))) {
    return 'segment_advanced_during_prefetch'
  }
  const liveNodes = pin.session.surface.nodes
  if (liveNodes.length !== pin.nodes.length || liveNodes.some((seq, idx) => seq !== pin.nodes[idx])) {
    return 'tail_changed_during_prefetch'
  }
  if (!isTodoUnitDriverQuiescent(agent, state)) {
    return 'non_quiescent_boundary'
  }
```

</details>

**依据 5 · 源码核查**：[packages/dsh-loopx-plugin/src/todo-unit-fold.ts:663-700](https://github.com/loopx-project/loopx/blob/01683204885f59846a8fda4cbafee165fa8a88c6/packages/dsh-loopx-plugin/src/todo-unit-fold.ts#L663-L700)

预算门后才提交带引用的显示替换。

<details>
<summary>查看原文（38行）</summary>

```text
    baselineTokens,
    replacementTokens,
    minNetSavingsTokens: activePolicy.minNetSavingsTokens ?? DEFAULT_TODO_FOLD_MIN_NET_SAVINGS_TOKENS,
    coldPrefillAmortizationTokens: activePolicy.coldPrefillAmortizationTokens,
  })
  if (!tokenGate.passed) {
    return keepRaw(
      tokenGate.fallback_reason ?? 'negative_net_savings',
      baselineTokens,
      replacementTokens,
      obsMeta,
    )
  }

  const foldMessage: UserMessage = {
    id: randomUUID() as UserMessage['id'],
    role: 'user',
    content: [{ type: 'text', text: replacementText }],
    source: {
      kind: 'loopx-todo-fold',
      schemaVersion: TODO_UNIT_FOLD_SCHEMA_VERSION,
      form: 'recall',
      todoId: receiptMu.todoId,
      turnInstanceId: receiptMu.turnInstanceId,
      completionReceiptId: receiptMu.completionReceiptId,
      completionSha256: receiptMu.sha256,
      contextEpoch: receiptMu.contextEpoch,
      prefixDigest: livePrefixDigest,
      reclaimedSeqRange: reclaimSeqRange,
    },
  }

  let committedEvent: SessionEvent<'user/message'>
  try {
    committedEvent = session.append('user/message', foldMessage, {
      surfaceOp: { op: 'replace', startSeq, endSeq },
      sourceEventSeqs: [...shadowedSeqs],
    })
```

</details>

**依据 6 · 源码核查**：[packages/dsh-loopx-plugin/src/todo-unit-fold.ts:701-730](https://github.com/loopx-project/loopx/blob/01683204885f59846a8fda4cbafee165fa8a88c6/packages/dsh-loopx-plugin/src/todo-unit-fold.ts#L701-L730)

拒绝替换时保留原状态，成功报告前缀摘要和估算量。

<details>
<summary>查看原文（30行）</summary>

```text
  } catch {
    return keepRaw('surface_replace_rejected', baselineTokens, replacementTokens, obsMeta)
  }

  const postPrefixDigest = deriveMessagesPrefixDigest(session, anchor.prefixNodeCount)
  const prefixPreserved = postPrefixDigest === anchor.prefixDigest
  return {
    schemaVersion: TODO_UNIT_FOLD_SCHEMA_VERSION,
    operator: 'FoldToReceipt',
    status: 'committed',
    fallbackReason: null,
    preservesRawState: false,
    preservesPrefixKv: prefixPreserved,
    todoId: request.todoId,
    turnInstanceId: request.turnInstanceId,
    contextEpoch: request.contextEpoch,
    prefixDigest: postPrefixDigest,
    reclaimRange,
    reclaimSeqRange,
    foldedEventSeq: committedEvent.seq,
    receiptMu,
    obsNextCmd: obsMeta,
    replacementText,
    preservedFailureFacts,
    preservedOpenObligations,
    baselineTokens,
    replacementTokens,
    netSavingsTokens: tokenGate.net_savings_tokens,
    amortizedNetSavingsTokens: tokenGate.amortized_net_savings_tokens,
    errorObservation: null,
```

</details>

**依据 7 · 源码核查**：[packages/dsh-loopx-plugin/src/native-operation-context.ts:60-85](https://github.com/loopx-project/loopx/blob/01683204885f59846a8fda4cbafee165fa8a88c6/packages/dsh-loopx-plugin/src/native-operation-context.ts#L60-L85)

只使用当前 Host 身份和有限字段，许可明确为 false。

<details>
<summary>查看原文（26行）</summary>

```text
/** Reads DSH-owned services, never caller-supplied identity. Used by both the
 * read-only observation tool and the explicit managed-operation transport. */
export function readNativeContext(host: NativeContextHost, tool: { name: string }, exec: Execution): NativeContext {
  if (exec.signal.aborted) throw new Error('native context call aborted')
  const agent = exec.agent
  if (!agent || typeof agent.id !== 'string' || !agent.id
    || agent.session?.id !== agent.id || agent.status !== 'running'
    || host.agents.get(agent.id) !== agent
    || host.tools.get(tool.name, agent) !== tool) {
    throw new Error('native context requires the current live calling agent and tool')
  }
  const boundary = host.sessionProjections.stateOf(agent.session, 'turnBoundary')
  if (!boundary || !Number.isSafeInteger(boundary.lastTurn) || boundary.lastTurn < 1
    || !Number.isSafeInteger(boundary.openTurnStartSeq) || (boundary.openTurnStartSeq ?? -1) < 0) {
    throw new Error('native context requires an open native Turn')
  }
  return {
    schema_version: 'loopx_dsh_native_context_v0', session_id: agent.id,
    native_turn_number: boundary.lastTurn, turn_start_seq: boundary.openTurnStartSeq as number,
    profile_source: 'agent_options',
    profile: {
      provider: observedString(agent.options?.provider), model: observedString(agent.options?.model),
      reasoning_effort: observedString(agent.options?.reasoningEffort),
    },
    wire_profile_verified: false, execution_allowed: false,
  }
```

</details>

**依据 8 · 源码核查**：[packages/dsh-loopx-plugin/src/native-operation.ts:52-80](https://github.com/loopx-project/loopx/blob/01683204885f59846a8fda4cbafee165fa8a88c6/packages/dsh-loopx-plugin/src/native-operation.ts#L52-L80)

显式 socket、当前工具调用标识与无重试传输。

<details>
<summary>查看原文（29行）</summary>

```text
export function createNativeOperationTool(host: NativeContextHost, config: OperationConnectionConfig) {
  if (typeof config.socketPath !== 'string' || !isAbsolute(config.socketPath)) {
    throw new Error('an explicit parent-owned absolute operation socket is required')
  }
  const tool = {
    name: OPERATION_TOOL,
    description: 'Read context/pending, prepare an exact proposal, inspect, consume human approval once, or report original evidence. Identity comes from the owned native connection. A repeated consume never grants execution. Do not retry unknown effects.',
    parameters: {
      type: 'object', additionalProperties: false, required: ['action'],
      properties: {
        action: { type: 'string', enum: ['context', 'pending', 'prepare', 'inspect', 'consume', 'report'] },
        proposal_id: { type: 'string' }, consumption_id: { type: 'string' }, cursor: { type: 'string' },
        request: { type: 'object' }, outcome: { type: 'object' },
      },
    },
    output: {
      schema: { type: 'object' },
      render: (_args: unknown, value: unknown) => [{ type: 'text' as const, text: JSON.stringify(value) }],
    },
    async execute(args: unknown, exec: Execution) {
      const native = readNativeContext(host, tool, exec)
      if (!args || typeof args !== 'object' || Array.isArray(args)
        || typeof exec.callId !== 'string' || !exec.callId || exec.callId.length > 256) {
        throw new Error('operation requires native call identity and object arguments')
      }
      // No retries: a lost reply may follow a committed canonical consumption.
      return exchange(config.socketPath, {
        schema_version: 'loopx_dsh_operation_call_v0', native, call_id: exec.callId, arguments: args,
      }, exec.signal)
```

</details>

**依据 9 · 源码核查**：[packages/dsh-loopx-plugin/cordis.patch.yml:1-16](https://github.com/loopx-project/loopx/blob/01683204885f59846a8fda4cbafee165fa8a88c6/packages/dsh-loopx-plugin/cordis.patch.yml#L1-L16)

默认 profile 未加载这两种 SDK 工具。

<details>
<summary>查看原文（16行）</summary>

```text
# LoopX owns Goal, Todo, quota, and thread-binding authority.
- insert:
    # The package-root Host row is also the discovery anchor for dsh.client.
    - id: loopx-goalbar
      name: dsh-loopx-plugin

    - id: loopx-init-command
      name: dsh-loopx-plugin/init-command

    - id: loopx-driver
      name: dsh-loopx-plugin/driver

    # Loaded as its own default-off Cordis row. It has no Driver or Agent
    # injection and registers only session publication hooks when fully pinned.
    - id: loopx-shadow-observer
      name: dsh-loopx-plugin/observer
```

</details>

#### 缺口

- 没有本轮关于 Fold 模型结果、实际计费与 SDK 外部应用的执行证据。
  **影响**：不能将上下文替换等同于吞吐提升，或把 SDK 模块当成已验收业务链。
  **进一步探讨**：以预先定义的可检 Todo 跑有无 Fold 对照，单独复核实际调用和关键约束是否保持。

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 首次安装、持续执行和恢复分别由谁负责，什么人可以承担一次可控试用？

**研究主题**：依赖、兼容与流程、效果与总成本、采用判断

#### 完整回答

适合已经有可回滚 LoopX 流程的开发者，在独立 profile 只开启默认同会话续轮与 GoalBar。当前清单要求 Node 24.21.0 起，LoopX CLI 2.4.0 起。初始化行尝试复用兼容 CLI；显式 LOOPX_BIN 无法解析或过旧时入口拒绝错误覆盖。若需安装，作者文档与实现给出 Python、pip 和隔离目录条件，网络及实际发行物仍需现场核对。兼容 peer 只是声明。初始化失败后 Host 还能启动，GoalBar、Skill 及 Driver 是否可用要读 bootstrap 位与服务状态，不能从 DSH 打开即推断。

新增侧栏只是嵌入已有 LoopX dashboard，使用固定本机地址；加载探测不检查具体业务内容，对端口不同或宿主不声明导航槽的环境不能保证可用。首次共同成本是 CLI/Skill、Goal 与 Agent 绑定验证。持续成本是模型 Token、额度回读和人工复核，未现场测量。若绑定含糊、目标指令回执未知、原轮待结算或用户要求抢占，先暂停自动续轮，检查实际宿主轮和会话产出后回人工。试用时应先关可选组件，拿一个无外部副作用的工作项验证一轮回读；卸载可见 UI 不会撤销已经提交的修改。

#### 证据与依据

**依据 1 · 源码核查**：[packages/dsh-loopx-plugin/package.json:48-65](https://github.com/loopx-project/loopx/blob/01683204885f59846a8fda4cbafee165fa8a88c6/packages/dsh-loopx-plugin/package.json#L48-L65)

固定候选要求与若干测试入口。

<details>
<summary>查看原文（18行）</summary>

```text
  "engines": {
    "node": ">=24.21.0"
  },
  "scripts": {
    "build": "node scripts/build.mjs",
    "bench:observer": "node --experimental-strip-types bench/observer-overhead.ts",
    "typecheck": "tsc -p tsconfig.host.json --noEmit && tsc -p tsconfig.client.json --noEmit && tsc -p tsconfig.tests.json",
    "test": "vitest run",
    "prepack": "node scripts/build.mjs",
    "smoke:artifact": "node smoke/dsh-client-artifact-smoke.mjs",
    "smoke:peer-range": "node smoke/dsh-peer-range-smoke.mjs",
    "smoke:mcp-transport": "node smoke/dsh-mcp-transport-smoke.mjs",
    "smoke:install": "node smoke/dsh-installer-smoke.mjs",
    "smoke:registry": "node smoke/dsh-registry-smoke.mjs",
    "verify:distribution": "node scripts/verify-distribution.mjs",
    "smoke:profile": "node smoke/dsh-profile-smoke.mjs",
    "smoke:runtime": "node smoke/dsh-goalbar-runtime-smoke.mjs",
    "smoke:docker": "bash smoke/dsh-clean-docker-smoke.sh"
```

</details>

**依据 2 · 源码核查**：[packages/dsh-loopx-plugin/src/cli.ts:7-9](https://github.com/loopx-project/loopx/blob/01683204885f59846a8fda4cbafee165fa8a88c6/packages/dsh-loopx-plugin/src/cli.ts#L7-L9)

已实现的 LoopX CLI 最低版本。

```text
// Bootstrap and every runtime consumer share this floor, including global CLIs.
export const MINIMUM_LOOPX_VERSION = '2.4.0'

```

**依据 3 · 源码核查**：[packages/dsh-loopx-plugin/src/init-command.ts:318-342](https://github.com/loopx-project/loopx/blob/01683204885f59846a8fda4cbafee165fa8a88c6/packages/dsh-loopx-plugin/src/init-command.ts#L318-L342)

探测兼容命令，显式无效 CLI 与托管安装分流。

<details>
<summary>查看原文（25行）</summary>

```text
  const skillsDir = resolve(options.skillsDir ?? join(resolvedAgentsHome, 'skills'))
  const runtimeDir = pluginRuntimeDir(options)
  const initialPython = configuredPython(options)
  let effectiveOptions = initialPython === undefined
    ? options
    : withPython(options, initialPython)
  let command: LoopXCommand | undefined
  try {
    command = await resolvePluginLoopXCommand(effectiveOptions)
  } catch (error: unknown) {
    if (isUnsafeToContinue(error)) throw error
  }

  const configuredCli = effectiveOptions.env?.LOOPX_BIN ?? process.env.LOOPX_BIN
  if (command === undefined && configuredCli) {
    throw new LoopXInitError('probe',
      `LOOPX_BIN must resolve LoopX ${MINIMUM_LOOPX_VERSION} or newer; upgrade it or remove the explicit override`,
      'incompatible')
  }

  let cliInstalled = false
  if (command === undefined || !(await compatible(command, skillsDir, effectiveOptions))) {
    const managedRuntime = await installCli(effectiveOptions, runtimeDir)
    effectiveOptions = withPython(options, managedRuntime.pythonBin)
    cliInstalled = true
```

</details>

**依据 4 · 源码核查**：[packages/dsh-loopx-plugin/src/init-command.ts:628-649](https://github.com/loopx-project/loopx/blob/01683204885f59846a8fda4cbafee165fa8a88c6/packages/dsh-loopx-plugin/src/init-command.ts#L628-L649)

启动失败隔离与 bootstrap 状态。

<details>
<summary>查看原文（22行）</summary>

```text
 * Make the installed plugin ready before DSH finishes loading this row.
 *
 * Startup failures are isolated to LoopX: DSH still boots and the registered
 * command remains as an explicit retry surface. The awaited happy path keeps a
 * freshly installed profile from racing its first `skill.list` readback.
 */
export async function apply(ctx: Context, options: LoopXInitOptions = {}): Promise<void> {
  registerLoopXInitCommand(ctx, options)
  let status: LoopXBootstrapStatus
  try {
    await initializeLoopX(options)
    status = Object.freeze({ state: 'ready' })
  } catch (error: unknown) {
    status = bootstrapFailureStatus(error)
    try {
      ctx.logger.warn(automaticFailure(error))
    } catch {
      // Diagnostics must never turn an isolated LoopX bootstrap failure into a DSH startup failure.
    }
  }
  ctx.reflect.provide('loopxBootstrap', status)
}
```

</details>

**依据 5 · 作者声明**：[packages/dsh-loopx-plugin/README.md:44-70](https://github.com/loopx-project/loopx/blob/01683204885f59846a8fda4cbafee165fa8a88c6/packages/dsh-loopx-plugin/README.md#L44-L70)

作者的 Python/pip、托管目录与版本要求。

<details>
<summary>查看原文（27行）</summary>

```text
Requirements are stable Node.js 24.21.0+ (excluding prereleases), `pnpm`,
Python 3.11+ with `pip`, and network access for the first DSH start when no
compatible LoopX CLI is already installed. LoopX itself is deliberately not a
prerequisite. The initializer
honors an explicit `PYTHON_BIN`; otherwise it tries `python3`, then discovers
`python3.<minor>` executables on the supplied `PATH` in descending numeric
order, then tries the bare name `python`. The last name is what a python.org
Windows install registers, so it keeps that host reachable when `python3` is
absent or is the `WindowsApps` App Execution Alias that never starts Python.
Unlike the versioned names it is not a `PATH` scan result; it is resolved when
the candidate runs. Installation still checks the Python version and pip;
reopening the managed runtime uses the same discovery and validates the LoopX
CLI. No hard-coded minor-version list is maintained. When selecting Python for
installation, an invalid explicit interpreter fails instead of falling back.
Managed-runtime readback keeps the existing CLI fallback behavior. If the
plugin must install or upgrade LoopX, it writes an isolated
copy under `$DSH_AGENTS_HOME/runtime/dsh-loopx-plugin` (default
`~/.agents/runtime/dsh-loopx-plugin`) and never mutates the system Python
environment. This works with externally managed Python distributions that
enforce PEP 668; the plugin does not use `--break-system-packages`.
The `0.1.1-beta.8` package retains the Core floor of LoopX 2.4.0
(`loopx>=2.4.0`) for the original-Turn `quota receipt` reader. LoopX 2.3.0
does not provide that command.
Bootstrap, Driver and GoalBar use the same
version floor; an older global or managed CLI is upgraded or rejected before
business commands run. An explicit outdated `LOOPX_BIN` must be upgraded by its
owner. Older plugin releases retain their original CLI requirements.
```

</details>

**依据 6 · 源码核查**：[packages/dsh-loopx-plugin/src/client/index.tsx:62-94](https://github.com/loopx-project/loopx/blob/01683204885f59846a8fda4cbafee165fa8a88c6/packages/dsh-loopx-plugin/src/client/index.tsx#L62-L94)

新增的面板接线独立于会话 GoalBar。

<details>
<summary>查看原文（33行）</summary>

```text
  // Present the already-running LoopX personal workspace as one sidebar panel.
  // Registration only navigates: it never starts, owns or duplicates the
  // dashboard service, which remains `loopx dashboard` on loopback.
  ctx.slots.inject('sidebar.panellist', () => ctx.slots.register({
    name: 'sidebar.panellist',
    id: LOOPX_DASHBOARD_PANEL_ID,
    order: 7,
    label: () => LOOPX_DASHBOARD_LABEL,
  }, LoopXDashboardIcon))

  ctx.slots.inject('main', () => ctx.slots.register({
    name: 'main',
    key: LOOPX_DASHBOARD_PANEL_ID,
    locale: DASHBOARD_LOCALE_NAMESPACE,
  }, LoopXDashboardPanel))

  const rpc = createGoalBarRpc(
    ctx.connection.rpc,
    Reflect.has(ctx.connection, 'generation'),
  )
  ctx.slots.inject('conversation.input.dock', () => ctx.slots.register({
    name: 'conversation.input.dock',
    id: 'loopx-goal',
    order: 15,
    locale: GOALBAR_LOCALE_NAMESPACE,
    inject: sessionId => ({
      rpcSessionId: String(sessionId),
      rpc,
      subscribeConnectionReset: (listener: () => void) => (
        ctx.on('connection/reset', listener)
      ),
    }),
  }, LoopXGoalBar))
```

</details>

**依据 7 · 源码核查**：[packages/dsh-loopx-plugin/src/client/dashboard.tsx:66-85](https://github.com/loopx-project/loopx/blob/01683204885f59846a8fda4cbafee165fa8a88c6/packages/dsh-loopx-plugin/src/client/dashboard.tsx#L66-L85)

探测仅确认 fetch 是否完成，不能验证页面业务结果。

<details>
<summary>查看原文（20行）</summary>

```text
  useEffect(() => {
    const controller = new AbortController()
    const timer = setTimeout(() => {
      setAvailability('unavailable')
      controller.abort()
    }, UNAVAILABLE_PROBE_MS)
    setAvailability('probing')
    fetch(LOOPX_DASHBOARD_URL, {
      mode: 'no-cors',
      cache: 'no-store',
      signal: controller.signal,
    }).then(
      () => {
        clearTimeout(timer)
        setAvailability('ready')
      },
      () => {
        clearTimeout(timer)
        setAvailability('unavailable')
      },
```

</details>

**依据 8 · 作者声明**：[packages/dsh-loopx-plugin/README.md:466-493](https://github.com/loopx-project/loopx/blob/01683204885f59846a8fda4cbafee165fa8a88c6/packages/dsh-loopx-plugin/README.md#L466-L493)

固定地址、手动启动、可重试和 Host 槽边界。

<details>
<summary>查看原文（28行）</summary>

````text
## Personal workspace panel

The web Client registers one global sidebar entry, **LoopX**, and the matching
central panel. The panel embeds the personal workspace served by
`loopx dashboard` at its default loopback address
(`http://127.0.0.1:8767/chat/`) in an iframe. Start the workspace first:

```bash
loopx dashboard          # default loopback address; opens the browser unless --no-open
```

The panel then shows the same workspace in DSH. It is navigation, not a second
control plane: the iframe loads LoopX's own UI and LoopX remains the authority
for Goals, Todos, quotas, and bindings. The iframe shares no state with the DSH
Session, and the plugin adds no LoopX model tool, credential, or registry read
for it.

When the loopback service is absent, the panel keeps the frame mounted, states
the recovery command, and offers **Retry**; starting `loopx dashboard` and
retrying recovers without reloading DSH. Removing or disabling the plugin
removes the sidebar entry and panel without changing LoopX state.

Current limitation: the address is the dashboard's default loopback address.
A workspace started with an explicit other `--port` is not discovered by the
panel; keep the default port, or open that URL in DSH's own browser panel.
Hosts that do not declare the global sidebar or keyed main slots (DSH releases
before the 0.2.1 line) keep the GoalBar and skills but show no panel: the
injection simply waits for a host that declares those slots.
````

</details>

#### 缺口

- 本次没有运行刚发布包的 Host 兼容、安装或实际会话。
  **影响**：可说明源码入口与试用条件，无法确认具体客户环境。
  **进一步探讨**：在隔离本地目标记录当前 DSH 与 LoopX 版本，逐项观察启动、一次续轮、暂停与退出。

<a id="research-q05"></a>

<a id="detail-section-15"></a>

### Q05 · 怎样验证把恢复和暂停状态拆开显示能否避免用户误判当轮已经停止？

**研究主题**：新假设与验证、采用判断

#### 完整回答

设一个只在可回滚任务上的交互假设。把 Core 已停止接纳后续轮、当前预约已认领、原轮待补选择以及变更回执未知分开显示，使操作者先确认原生会话再决定是否继续。已有状态指纹、待恢复判定与 Driver 暂停预约，仍需具体核对哪些能可靠读出；界面上出现暂停标签本身无法形成对正在执行动作的保证。

对比现有界面和分开显示的变体，预先注入等待选择、暂停后认领、操作回读失效与普通空闲四种状态。用实际会话事件和任务产出作为答案，测是否及时停止继续排队、是否误以为当轮停止，以及核查是否变慢。若即便显示分开仍有大量误判，或者状态读回不一致制造新的错误，应避免将推测送入界面。该方向没有在本次执行。

#### 证据与依据

**依据 1 · 源码核查**：[packages/dsh-loopx-plugin/src/goalbar/service.ts:758-792](https://github.com/loopx-project/loopx/blob/01683204885f59846a8fda4cbafee165fa8a88c6/packages/dsh-loopx-plugin/src/goalbar/service.ts#L758-L792)

未知回执与已应用但未回读/同步分别表示。

<details>
<summary>查看原文（35行）</summary>

```text
      verified = true
    } catch {
      return { kind: 'unknown', code: 'operation_result_unknown' }
    } finally {
      // Release the local operation after the runner has verified the result
      // or reported it unknown. Never replay a lifecycle mutation here.
      admission.resolveMutation()
    }
    if (!verified) return { kind: 'unknown', code: 'operation_result_unknown' }

    let driverReceipt: GoalBarDriverActionReceipt
    try {
      driverReceipt = request.op === 'start'
        ? await this.coordinator.evaluateActivatedSession(capture)
        : await this.coordinator.cancelQueued(capture)
    } catch {
      driverReceipt = { kind: 'unavailable', reason: 'driver_unavailable' }
    }

    // Browser disconnect after launch does not cancel authoritative readback.
    const postRead = await this.readResult(
      request.sessionId,
      this.disposal.signal,
    )
    if (postRead.kind !== 'present'
      || postRead.snapshot.goalId !== request.expected.goalId
      || postRead.snapshot.loopxAgentId !== request.expected.loopxAgentId) {
      return { kind: 'applied_with_warning', code: 'post_read_failed' }
    }
    if (driverReceipt.kind !== 'applied') {
      return {
        kind: 'applied_with_warning',
        code: 'driver_sync_failed',
        snapshot: postRead.snapshot,
        baseSessionEventSeq: postRead.baseSessionEventSeq,
```

</details>

**依据 2 · 源码核查**：[packages/dsh-loopx-plugin/src/driver.ts:1121-1128](https://github.com/loopx-project/loopx/blob/01683204885f59846a8fda4cbafee165fa8a88c6/packages/dsh-loopx-plugin/src/driver.ts#L1121-L1128)

暂停时仍可能存在当前认领与准入预约。

```text
    const retained = retainedState(capture.agent, capture.session)
    retained.goalBarPaused = true
    const reservation = state.reservation
    if (reservation?.phase === 'claimed' || reservation?.phase === 'admitted') {
      reservation.preserveAcrossPause = true
    }
    state.retrySelection = false
    this.cancelPending(state)
```

**依据 3 · 源码核查**：[packages/dsh-loopx-plugin/src/driver.ts:1563-1576](https://github.com/loopx-project/loopx/blob/01683204885f59846a8fda4cbafee165fa8a88c6/packages/dsh-loopx-plugin/src/driver.ts#L1563-L1576)

原轮是否欠选择由固定宿主回执判定。

<details>
<summary>查看原文（14行）</summary>

```text
    const selection = state.activation.pendingSelection
    let turnInstanceId: string | undefined
    if (selection !== undefined
      && selection.goalId === binding.goalId && selection.agentId === binding.agentId) {
      const receipt = await this.readSelectionReceipt(command, state.agent, selection, signal)
      this.ensureReady(state, signal, session)
      if (receipt.selection_required === true && receipt.settlement_binding_owed === true) {
        if (!state.retrySelection && selection.completedAttempts >= SELECTION_RECOVERY_COMPLETION_LIMIT) {
          return { kind: 'wait', recoveryAttention: binding }
        }
        turnInstanceId = selection.turnInstanceId
      } else {
        state.activation.pendingSelection = undefined
        state.recoveryAttention = undefined
```

</details>

#### 缺口

- 没有上述界面变体与操作者对照。
  **影响**：实际辨识度及额外工作量均未知。
  **进一步探讨**：用无外部动作的会话记录盲判每个状态的后续正确处理。

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)
