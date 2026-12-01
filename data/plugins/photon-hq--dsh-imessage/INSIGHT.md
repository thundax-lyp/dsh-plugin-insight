# DSH iMessage

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)

源码版本：[545e9da](https://github.com/photon-hq/dsh-imessage/tree/545e9da28785cb32cbe883d98a6a46fd700992e4)

<!-- BEGIN META -->
[![GitHub ★ 27](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=27&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/photon-hq/dsh-imessage) [![npm 30d 1,204](https://img.shields.io/static/v1?label=npm+30d&message=1%2C204&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-imessage) [![最新发布 2026-08-19](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-08-19&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-imessage)
<!-- END META -->

> **功能**：通过 Photon 在获授权的 iMessage 私聊收发 DSH 会话消息。

> **亮点**：[Q01](#research-q01) 对暂时离开工作站而想继续现有非敏感会话的使用者，入口从存储域加载活动会话标识，路由器再区分等待中的裸回答、明确命令和普通提示。 可能少开一次原生宿主，但额外接入条件与消息回执复核成本未知；同任务应以正确归属和确认回复作为合格结果。

> **主要限制**：[Q02](#research-q02) 去重标识写入以后路由异常时的投递结局未实测。 [Q03](#research-q03) 当状态不明时，原入口及实际事件需独立回查。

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
  - [Q01 · 外部渠道如何落入宿主会话？](#detail-section-11)
  - [Q02 · 接收前有哪些过滤和重放限制？](#detail-section-12)
  - [Q03 · 回复如何归到本次转入的会话？](#detail-section-13)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：离开电脑后需要从已配置手机继续 DSH 中的低风险任务。

在 DSH Web 或终端切换和继续会话。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 私聊接入 | 从手机继续任务 | Photon 项目及发信号码 |
| 会话切换 | 选工作区根会话 | 需核对活动会话 |
| 回信 | 传本次会话结果 | 上下文必须正确关联 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| DSH | 必要 | 会话和设置 | 主能力不可用 |
| Photon/Spectrum | 必要 | 消息出入站 | 无法远程使用 |
| 允许的 iMessage 私聊 | 必要 | 授权投递 | 其余消息被过滤 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 关联 | 用户授权并选择非敏感会话 | 连接状态可读 |
| 发送 | 发送普通测试文本 | 只在所选会话出现 |
| 回查 | 核对回应来源 | 误差时停止通道并保留桌面操作 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次 | Photon 服务和 DSH 模型 | 授权、关联和测试 | 实际费用未核 |
| 持续 | 传输与推理 | 维护凭据及会话选择 | 未测 |
| 恢复 | 原生会话继续 | 确认失败消息是否执行 | 延迟未测 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 移动续接 | 宿主状态和路由已实现 | 实际覆盖待实测 |
| 回合对应 | 有事件关联逻辑 | 并发时是否准确待测 |

> **思考**：[Q02](#research-q02) 去重标识写入以后路由异常时的投递结局未实测。 [Q03](#research-q03) 当状态不明时，原入口及实际事件需独立回查。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01) 对暂时离开工作站而想继续现有非敏感会话的使用者，入口从存储域加载活动会话标识，路由器再区分等待中的裸回答、明确命令和普通提示。 可能少开一次原生宿主，但额外接入条件与消息回执复核成本未知；同任务应以正确归属和确认回复作为合格结果。

[Q02](#research-q02) [Q03](#research-q03) 实际工程边界在源码定义的状态、权限和收尾分支；不能依据进入分支推断最终交付。并发、已取消回合与外部回复的时序和状态无实证。

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q02](#research-q02) 去重标识写入以后路由异常时的投递结局未实测。 [Q03](#research-q03) 当状态不明时，原入口及实际事件需独立回查。

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q03](#research-q03) 只考虑已明确授权的独立项目和空白会话，先做无副作用文字测试。连线、记录或回复状态有歧义时暂停远程提交，通过宿主查看实际结果。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

[Q01](#research-q01) 手机消息接现有会话和交互状态，[Q03](#research-q03) 回复按会话回合关联。 未登录、连接、发送消息或运行目标。

- 已检查：作者 README、包清单、源码路径 src/index.ts、src/session-router.ts、src/spectrum-runtime.ts 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：根 Host 及 Spectrum 代码，仅正常授权和隐私边界。
- 下一步：未运行目标代码、真实宿主或外部服务。比较两个合成会话的入站标识、宿主回合及外部回复，查切换与取消结果。

**分析版本**

- **仓库**：[photon-hq/dsh-imessage](https://github.com/photon-hq/dsh-imessage)
- **版本号**：0.2.0（[固定提交 545e9da](https://github.com/photon-hq/dsh-imessage/tree/545e9da28785cb32cbe883d98a6a46fd700992e4)）
- **版本日期**：2026-11-13（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q03](#research-q03) 同时保留入站标识、宿主会话回合及外部回复回执能够减少待确认时的重复操作。用同一公开文本对照 DSH Web 和授权私聊，并测试先记标识后路由失败、两个会话并存和已处理回执丢失。如果这些状态仍与实际会话对不上，就只用原生宿主，不通过通道重复提交。

未运行目标代码、真实宿主或外部服务。比较两个合成会话的入站标识、宿主回合及外部回复，查切换与取消结果。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 2 | 205 | — | — | 2195 |
| .mjs | source | 5 | 223 | 202 | 11 | — |
| .ts | source | 26 | 3850 | 3218 | 339 | — |
| .tsx | source | 2 | 544 | 501 | 8 | — |
| .ts | test | 14 | 1477 | 1358 | 30 | — |
| .tsx | test | 1 | 207 | 190 | 4 | — |

</details>

**活跃度**

[![Issue 未关闭 1](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=1&color=737b86&logo=github)](https://github.com/photon-hq/dsh-imessage/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 1](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=1&color=737b86&logo=github)](https://github.com/photon-hq/dsh-imessage/issues?q=is%3Aissue+created%3A2026-11-01T06%3A13%3A18.235Z..2026-12-01T06%3A13%3A18.235Z) [![近30天关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/photon-hq/dsh-imessage/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-01T06%3A13%3A18.235Z..2026-12-01T06%3A13%3A18.235Z)



统计日期：2026-12-01。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：追查授权私聊进入 DSH 会话与结果关联路径，区分过滤、去重和持久交付。

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 外部渠道如何落入宿主会话？

**研究主题**：场景与需求、功能与机制、依赖、兼容与流程、工程质量与复用

#### 完整回答

对暂时离开工作站而想继续现有非敏感会话的使用者，入口从存储域加载活动会话标识，路由器再区分等待中的裸回答、明确命令和普通提示。普通提示排入顺序尾链，命令或已有交互有自身分支；收到相同文本也不等同于同一操作。相较重新打开原生 DSH Web 手工定位会话，增量在授权私聊可以沿已选择会话继续，而非独立执行环境。若连接显示健康但活动会话已经切换，仍需要从宿主回读交互、命令或用户消息实际落在哪个会话。

#### 证据与依据

**依据 1 · 源码核查**：[src/index.ts:132-152](https://github.com/photon-hq/dsh-imessage/blob/545e9da28785cb32cbe883d98a6a46fd700992e4/src/index.ts#L132-L152)

持久设置和会话路由。

<details>
<summary>查看原文（21行）</summary>

```text
  /** Register settings, open durable state, and resume local routing. */
  protected async [Service.init](): Promise<void> {
    this.settingsScope = this.ctx.settings.register(SETTINGS_NAMESPACE, PluginSettingsSchema, {
      applies: 'live',
      validate: validateSettings,
    })
    const domain = await this.ctx.storageDomain.open(pluginDomainSpec)
    this.domain = domain
    this.inbound = domain.table('inbound')

    const router = new SessionRouter(this.ctx, {
      get: () => domain.global.get().activeSessionId,
      set: async activeSessionId => {
        await domain.global.set(activeSessionId === undefined ? {} : { activeSessionId })
      },
    }, {
      cwd: process.cwd(),
      sessionsPerPage: this.config.sessionsPerPage,
      maxOutboundChars: this.config.maxOutboundChars,
      interactionTimeoutMs: this.config.interactionTimeoutMs,
    })
```

</details>

**依据 2 · 源码核查**：[src/session-router.ts:92-119](https://github.com/photon-hq/dsh-imessage/blob/545e9da28785cb32cbe883d98a6a46fd700992e4/src/session-router.ts#L92-L119)

交互、命令和提示分支。

<details>
<summary>查看原文（28行）</summary>

```text
  /** Accept one filtered, deduplicated text message without blocking later commands. */
  async receive(message: SpectrumInboundMessage): Promise<void> {
    if (this.closed) return
    const text = message.text.trim()
    if (text.length === 0) return

    if (!text.startsWith('/')) {
      const answered = this.interactions.answerBare(text)
      if (answered !== undefined) {
        await this.send(message, answered)
        return
      }
    }

    const escapedPrompt = text.startsWith('//') ? text.slice(1) : undefined
    const command = escapedPrompt === undefined ? parseCommand(text) : undefined
    if (command !== undefined) {
      await this.runCommand(message, command)
      return
    }

    const prompt = escapedPrompt ?? text
    const generation = this.promptGeneration
    this.pendingPromptCount += 1
    const run = this.promptTail
      .then(() => generation === this.promptGeneration ? this.processPrompt(message, prompt) : undefined)
      .finally(() => { this.pendingPromptCount -= 1 })
    this.promptTail = run.catch(() => {})
```

</details>

#### 缺口

- 未连接真实宿主或外部服务，无法确定恢复后会话路由是否保持。
  **影响**：实际采用只能限定到有原生退路、可独立核对的授权环境。
  **进一步探讨**：在空白会话中先核对活动会话 ID，再用授权私聊发送唯一的公开标记文本。

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 接收前有哪些过滤和重放限制？

**研究主题**：缺陷与关键质疑、贡献与相对优势

#### 完整回答

接收正常路径筛选入站 iMessage、文本、配置允许的发送者及私聊，然后按消息标识作有界去重。在入站尾链中先记标识，再交给路由器，避免常见的重复投递重复入队。反例是记录后宿主投递失败：去重可以出现记录但看不到对应会话结果，后续相同标识也可能被略过。此处的接收、路由、宿主发送及消息投递需要各自证据，不能按手机看到一条消息就推断一次完整任务。范围只包括已经明确授权的独立私聊与无副作用的合成文本。

#### 证据与依据

**依据 1 · 源码核查**：[src/spectrum-runtime.ts:296-308](https://github.com/photon-hq/dsh-imessage/blob/545e9da28785cb32cbe883d98a6a46fd700992e4/src/spectrum-runtime.ts#L296-L308)

正常入站匹配。

<details>
<summary>查看原文（13行）</summary>

```text
  if (!raw.content || typeof raw.content !== 'object') return false
  const content = raw.content as Record<string, unknown>
  if (content['type'] !== 'text' || typeof content['text'] !== 'string') return false
  if (!raw.sender || typeof raw.sender !== 'object') return false
  const sender = raw.sender as Record<string, unknown>
  const address = typeof sender['address'] === 'string'
    ? sender['address']
    : typeof sender['id'] === 'string' ? sender['id'] : undefined
  if (address !== config.senderPhoneNumber) return false
  if (sender['service'] !== undefined && sender['service'] !== 'iMessage') return false
  if (!raw.space || typeof raw.space !== 'object') return false
  const space = raw.space as Record<string, unknown>
  if (space['type'] !== 'dm') return false
```

</details>

**依据 2 · 源码核查**：[src/index.ts:458-466](https://github.com/photon-hq/dsh-imessage/blob/545e9da28785cb32cbe883d98a6a46fd700992e4/src/index.ts#L458-L466)

去重和路由先后。

```text
  private async receiveSpectrumMessage(message: SpectrumInboundMessage): Promise<void> {
    const result = this.inboundTail.then(async () => {
      const table = this.requireInboundTable()
      if (!await rememberInbound(table, message.id, this.config.dedupeEntries)) return
      await this.requireRouter().receive(message)
    })
    this.inboundTail = result.catch(() => {})
    return result
  }
```

#### 缺口

- 去重标识写入以后路由异常时的投递结局未实测。
  **影响**：实际采用只能限定到有原生退路、可独立核对的授权环境。
  **进一步探讨**：用无副作用合成事件验证过滤、重复 ID 和失败后宿主日志，分开记录接收和交付。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 回复如何归到本次转入的会话？

**研究主题**：效果与总成本、新假设与验证、采用判断

#### 完整回答

宿主 claim、discard、assistant/message 和 turn/end 等事件被分别交给关联器，assistant 文本用会话 ID 及回合标识定位，销毁会话则解除绑定并释放未完关联。该机制提供核对依据，却不能保证外部送达、并发切换中的及时性或未知提交后的安全重试。首次需完成 Photon 项目和私聊授权、关联会话，持续成本包括传输、宿主模型、切换及人工核对，异常时先确认原会话和对应外部回复再继续，现金、耗时和达成率均未测。待验证假设是同时保留入站标识、宿主会话回合及外部回复回执能够减少待确认时的重复操作。用同一公开文本对照 DSH Web 和授权私聊，并测试先记标识后路由失败、两个会话并存和已处理回执丢失。如果这些状态仍与实际会话对不上，就只用原生宿主，不通过通道重复提交。

#### 证据与依据

**依据 1 · 源码核查**：[src/session-router.ts:213-231](https://github.com/photon-hq/dsh-imessage/blob/545e9da28785cb32cbe883d98a6a46fd700992e4/src/session-router.ts#L213-L231)

结果关联及释放。

<details>
<summary>查看原文（19行）</summary>

```text
  private onSessionEvent(sessionId: string, event: SessionEvent): void {
    if (event.type === 'assistant/message') {
      const text = assistantText(event.data.message.content)
      this.turns.assistant(sessionId, event.data.turn, text)
      return
    }
    if (event.type !== 'turn/end') return
    this.turns.end(sessionId, event.data.turn)
  }

  private onAgentDisposed(agent: Agent): void {
    const binding = this.bindings.get(agent)
    if (binding !== undefined) {
      binding.dispose()
      this.bindings.delete(agent)
    }
    if (this.ownedHandle?.agent === agent) this.ownedHandle = undefined
    this.interactions.cancelAgent(agent)
    this.turns.disposeAgent(agent)
```

</details>

#### 缺口

- 并发、已取消回合与外部回复的时序和状态无实证。
  **影响**：实际采用只能限定到有原生退路、可独立核对的授权环境。
  **进一步探讨**：比较两个合成会话的入站标识、宿主回合及外部回复，查切换与取消结果。

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)
