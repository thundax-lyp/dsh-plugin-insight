# DSH DingTalk

[返回分类](../../views/categories/OFFICE-OPERATIONS.md) · [返回首页](../../../README.md)

源码版本：[137ea79](https://github.com/DingTalk-Real-AI/dsh-dingtalk/tree/137ea79505e6317d98c1db643f0fbae138e016c8)

<!-- BEGIN META -->
[![GitHub ★ 32](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=32&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/DingTalk-Real-AI/dsh-dingtalk) [![npm 30d 2,535](https://img.shields.io/static/v1?label=npm+30d&message=2%2C535&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@dingtalk-real-ai/dsh-dingtalk) [![最新发布 2026-10-14](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-10-14&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@dingtalk-real-ai/dsh-dingtalk)
<!-- END META -->

> **功能**：把钉钉消息连接到 DeepSeek Harness，可用聊天机器人接收任务并返回模型答复。

> **亮点**：[Q01](#research-q01) 把钉钉输入映射到既有 DSH 工作区和会话，[Q02](#research-q02) 对数字员工的已接受事件做串联审计和重复识别。

> **主要限制**：[Q02](#research-q02) 的事件登记早于实际回调，不能作为最终交付。[Q03](#research-q03) 的恢复也可能改到新会话。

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
  - [Q01 · 从钉钉测试聊天怎样走到 DSH 工作区和会话？](#detail-section-11)
  - [Q02 · 数字员工收下消息和真正交付如何区别，哪些检查在二者之间？](#detail-section-12)
  - [Q03 · 第一次配置和失败后重开要核对哪些依赖与成本？](#detail-section-13)
  - [Q04 · 怎样比较该桥与原 DSH Web，什么样的结果会改变采用判断？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：已经有 DSH 工作区和获准钉钉账号的用户希望从聊天交付一个非敏感任务。

直接通过 DSH Web 已能提交任务，插件延伸移动聊天入口，权限和交付需在两侧分别核对。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 机器人消息桥 | 从钉钉提交 DSH 任务 | 需授权账户及宿主服务 |
| 会话绑定 | 访问某工作区或继续 DSH 会话 | 恢复失败有新建路径 |
| 数字员工事件处理 | 核对访问和重复事件 | 入账不代表回复交付 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| DSH agents、模型和可用 Node | 必需 | 开启宿主会话 | 不进入任务 |
| 获准账户和网络 | 必需 | 收发钉钉消息 | 跳过或报告失败 |
| 媒体组件 | 附件可选 | 转换内容 | 给出无法读取的文本提示 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 准备 | 管理者确认测试机器人、工作区与用户 | 准备无敏感材料 |
| 对照 | 用户发送一次公开任务 | 复核实际会话、结果和目标 |
| 退出 | 用户在状态未知时回 Web | 查服务回执，不盲目重发 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次 | 宿主及连接成本未测 | 配置权限 | 依赖版本和账户 |
| 持续 | 模型、连接和附件资源未知 | 核对实际会话 | 净节时未知 |
| 失败 | 恢复及重发费用未知 | 查重复和平台结果 | 已登记不保证完成 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| IM 任务 | 输入进入宿主会话 | 真实交付准确率 |
| 门禁 | 条件授权及去重 | 平台策略及恢复覆盖 |
| 会话续接 | 续用和新建退路 | 多设备一致性 |

> **思考**：[Q02](#research-q02) 的事件登记早于实际回调，不能作为最终交付。[Q03](#research-q03) 的恢复也可能改到新会话。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01) 把钉钉输入映射到既有 DSH 工作区和会话，[Q02](#research-q02) 对数字员工的已接受事件做串联审计和重复识别。

会话绑定与事件入账有各自的恢复语义；运维时将接收、回调和实际回复分别核对。

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q02](#research-q02) 的事件登记早于实际回调，不能作为最终交付。[Q03](#research-q03) 的恢复也可能改到新会话。

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q04](#research-q04) 当前观察一个个人测试聊天，权限、工作区和回复均能对照才考虑继续。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

源码支持宿主挂载、消息桥、事件门禁和去重。渠道实际回执、费用和跨部署访问边界未知。

- 已检查：作者 README、包清单、源码路径 cordis.patch.yml、package.json、src/bridge.ts、src/digital-employee-runtime.ts、src/index.ts 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：抽读根包、传统机器人代表链及数字员工事件入口。未全面核对批准卡片、外部 CLI 或平台服务。
- 下一步：以后在授权样本中核对聊天目标、会话和回复。未运行或发送。

**分析版本**

- **仓库**：[DingTalk-Real-AI/dsh-dingtalk](https://github.com/DingTalk-Real-AI/dsh-dingtalk)
- **版本号**：0.0.0-development（[固定提交 137ea79](https://github.com/DingTalk-Real-AI/dsh-dingtalk/tree/137ea79505e6317d98c1db643f0fbae138e016c8)）
- **版本日期**：2026-10-14（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q04](#research-q04) 提议补充从已接受事件到实际模型结果和平台回执的状态，以检验不明交付时是否能少重试。

以后在授权样本中核对聊天目标、会话和回复。未运行或发送。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 29 | 3471 | — | — | 34492 |
| .mjs | source | 10 | 778 | 729 | 12 | — |
| .ts | source | 57 | 13054 | 11664 | 519 | — |
| .mjs | test | 60 | 13885 | 13031 | 125 | — |
| .cjs | example | 2 | 123 | 120 | 3 | — |
| .ts | example | 1 | 22 | 19 | 1 | — |
| .mjs | example | 1 | 244 | 237 | 3 | — |

</details>

**活跃度**

Issue 活跃度数据暂未获取（查询日期：2026-12-01），可前往 [GitHub Issues](https://github.com/DingTalk-Real-AI/dsh-dingtalk/issues) 查看。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：判断已经获准的钉钉操作者能否从测试聊天进入 DSH 工作区，并核查授权、会话和回复的边界。

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 从钉钉测试聊天怎样走到 DSH 工作区和会话？

**研究主题**：场景与需求、功能与机制、贡献与相对优势、依赖、兼容与流程

#### 完整回答

已经在 DSH 有工作区、但从钉钉操作更方便的用户，可以向获准机器人提交一个非敏感任务。根包由 Cordis 补丁挂载，宿主注入 agents、模型、credentials 和 llm，账户解析会跳过缺配置和重复项。桥先从当前 scope 的覆盖或默认值选工作目录，按 scope 查已有绑定，再把标准化输入交给宿主 followup。已运行的 agent 可以复用；无运行实例时尝试 resume；失败时新建，重设绑定。相对在 Web 手动输入，新增的是 IM 入口和继续一条上下文的机会；看到输出还应确认是预期会话及工作区，尤其是有恢复失败记录时。

#### 证据与依据

**依据 1 · 源码核查**：[cordis.patch.yml:1-3](https://github.com/DingTalk-Real-AI/dsh-dingtalk/blob/137ea79505e6317d98c1db643f0fbae138e016c8/cordis.patch.yml#L1-L3)

实际宿主挂载项。

```text
- insert:
    - id: dingtalk-channel
      name: '@dingtalk-real-ai/dsh-dingtalk'
```

**依据 2 · 源码核查**：[src/index.ts:64-90](https://github.com/DingTalk-Real-AI/dsh-dingtalk/blob/137ea79505e6317d98c1db643f0fbae138e016c8/src/index.ts#L64-L90)

宿主服务注入及账户加载。

<details>
<summary>查看原文（27行）</summary>

```text
export const name = 'dingtalk-channel'
export const inject = ['agents', 'agentDefaultModel', 'credentials', 'llm']
export { Config }

export async function apply(ctx: Context, config: Config): Promise<void> {
  const log = (line: string) => console.log(`[dsh-dingtalk ${new Date().toTimeString().slice(0, 8)}] ${line}`)

  const credentialProvider = (ctx as any).credentials as
    | {
        resolve(ref: string): Promise<{ value: string } | undefined>
      }
    | undefined
  const resolveCredential = async (ref: string): Promise<string> => {
    try {
      return (await credentialProvider?.resolve(ref))?.value ?? ''
    } catch (error) {
      log(`credential ${ref} unavailable (${error instanceof Error ? error.message : error})`)
      return ''
    }
  }
  const resolution = await resolveRuntimeAccounts(configuredAccountSpecs(config), resolveCredential, process.env)
  for (const id of resolution.missingCredentialAccountIds) log(`robot ${id}: missing credentials — skipped`)
  for (const id of resolution.duplicateAccountIds)
    log(`robot ${id}: clientId already used by an earlier robot — skipped`)
  const digitalEmployees = validateDigitalEmployeeConfigs(config.digitalEmployees ?? []).filter(
    (employee) => employee.enabled,
  )
```

</details>

**依据 3 · 源码核查**：[src/bridge.ts:68-105](https://github.com/DingTalk-Real-AI/dsh-dingtalk/blob/137ea79505e6317d98c1db643f0fbae138e016c8/src/bridge.ts#L68-L105)

工作区、输入准备与 followup。

<details>
<summary>查看原文（38行）</summary>

```text
  async process(msg: InboundMessage, scopeKey: string): Promise<string> {
    if (this.closed) throw new Error('employee_stopping')
    const cwd = this.opts.workspaceOverrides.get(scopeKey) ?? this.opts.cwd
    const agent = await this.agentFor(scopeKey, cwd)
    await this.opts.onAgentMessage(agent, msg, cwd)
    if (this.closed) throw new Error('employee_stopping')
    const settled = this.renderer.onInbound(agent.id, msg)
    const content: Array<TextBlock | ImageBlock> = []
    const parts = msg.contentParts?.length
      ? msg.contentParts
      : [
          ...(msg.imageDownloadCodes ?? []).map((downloadCode) => ({ type: 'image' as const, downloadCode })),
          ...(msg.text ? [{ type: 'text' as const, text: msg.text }] : []),
        ]
    for (const part of parts) {
      if (part.type === 'text') {
        content.push({ type: 'text', text: part.text })
      } else if (part.type === 'file') {
        content.push(
          this.opts.resolveFile
            ? await this.opts.resolveFile(part, scopeKey, cwd)
            : { type: 'text', text: '（文件接收不可用，文件尚未保存）' },
        )
      } else if (this.opts.resolveImage) {
        const image = await this.opts.resolveImage(part.downloadCode, scopeKey)
        if (image) content.push(image)
        else content.push({ type: 'text', text: '（用户发来一张图片，但图片接收失败）' })
      }
    }
    if (content.length === 0) content.push({ type: 'text', text: '（用户发来一张图片）' })
    agent.followup({
      id: randomUUID(),
      role: 'user',
      content,
      source: { kind: 'user' },
    })
    await settled
    return agent.id
```

</details>

**依据 4 · 源码核查**：[src/bridge.ts:108-148](https://github.com/DingTalk-Real-AI/dsh-dingtalk/blob/137ea79505e6317d98c1db643f0fbae138e016c8/src/bridge.ts#L108-L148)

resume、退路和新绑定。

<details>
<summary>查看原文（41行）</summary>

```text
  private async agentFor(conversationId: string, cwd: string): Promise<HostAgent> {
    // Entry-point-created agents carry no session-local model selection, so the
    // route must be supplied here or prompt assembly fails ({{model}} unset).
    // Likewise the preset must be composed via setup, or the agent has no tools.
    const agentOptions = this.opts.modelOverrides.get(conversationId) ?? this.opts.modelSelection()
    const composition = await this.opts.compose()
    const bound = this.bindings.get(conversationId)
    if (bound) {
      const running = this.agents.get(sessionId(bound))
      if (running) {
        if (this.opts.exclusiveOwnership && this.owned.get(running.id)?.agent !== running)
          throw new Error('session_owned_by_another_runtime')
        return running
      }
      try {
        const handle = await this.agents.resume({
          resumeSessionId: sessionId(bound),
          agentOptions,
          setup: composition.setup,
        })
        this.opts.log(`resumed session ${bound} for conversation ${conversationId}`)
        return this.own(handle)
      } catch (err) {
        this.opts.log(`resume ${bound} failed (${err instanceof Error ? err.message : err}); creating fresh`)
      }
    }
    const id = sessionId(randomUUID())
    const handle = await this.agents.create({
      sessionId: id,
      meta: {
        cwd,
        ...(composition.agentPreset === undefined ? {} : { agentPreset: composition.agentPreset }),
      },
      agentOptions,
      setup: composition.setup,
    })
    this.bindings.set(conversationId, id)
    this.opts.log(
      `created session ${id} for conversation ${conversationId} (preset=${composition.agentPreset ?? 'none'})`,
    )
    return this.own(handle)
```

</details>

#### 缺口

- 没有登录及真实任务回执。
  **影响**：不能将静态接线当作实际连续性。
  **进一步探讨**：使用独立账号发送已知文本，比较钉钉目标、DSH 工作区和会话。

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 数字员工收下消息和真正交付如何区别，哪些检查在二者之间？

**研究主题**：功能与机制、缺陷与关键质疑、工程质量与复用

#### 完整回答

传统机器人在处理入口有 owner 访问决策，数字员工使用自己的事件规则。事件入口先略过自身消息和需要但缺少提及的群事件，再查事件及回传消息账本；受管绑定由平台策略承担，其余使用本地明示授权。拒绝会审计并标记；接受要成功写入审计，再等待会话的在途回复，复查账本与运行状态。之后先标记 eventId、再异步派发给任务回调。进程中断或回调失败时，已登记事件不代表模型已完成或已回复。该设计倾向避免重复入口，不能仅凭去重计数承诺端到端只交付一次。

#### 证据与依据

**依据 1 · 源码核查**：[src/index.ts:731-751](https://github.com/DingTalk-Real-AI/dsh-dingtalk/blob/137ea79505e6317d98c1db643f0fbae138e016c8/src/index.ts#L731-L751)

传统机器人的访问判断。

<details>
<summary>查看原文（21行）</summary>

```text
    onMessage: async (msg) => {
      const access = owner.authorize(msg)
      if (access.kind === 'bound') {
        log('owner binding completed from direct message')
        await queueAccessReply(msg.conversationId, () =>
          outbound.sendMarkdown(
            msg.sessionWebhook,
            config.markdownTitle,
            '✅ 刚才发送的绑定指令已成功，无需重复发送。消息访问范围按 setup 配置生效；敏感操作审批仍只接受管理员。',
          ),
        )
        return
      }
      if (access.kind === 'denied') {
        log(`inbound access denied (${access.reason})`)
        const notice =
          access.reason === 'binding-command-malformed'
            ? '绑定指令格式不正确。请私聊发送 setup 显示的完整 `/bind <口令>`，并确保命令与口令之间只有普通空格。'
            : access.reason === 'owner-not-bound' || access.reason.startsWith('binding-')
              ? '这条消息未处理：Connector 尚未完成管理员绑定。请私聊发送当前 setup 已显示的一次性绑定指令；若已经发送，请等待成功回执，无需重新运行 setup。'
              : '当前用户或群聊未获授权。'
```

</details>

**依据 2 · 源码核查**：[src/digital-employee-runtime.ts:366-394](https://github.com/DingTalk-Real-AI/dsh-dingtalk/blob/137ea79505e6317d98c1db643f0fbae138e016c8/src/digital-employee-runtime.ts#L366-L394)

数字员工过滤、策略选择、先审计后登记及异步派发。

<details>
<summary>查看原文（29行）</summary>

```text
  private async handleEvent(event: DigitalEmployeeEvent): Promise<void> {
    if (this.stopped) return
    if (this.replySink.isSelfMessage(event)) return
    if (event.conversationType === 'group' && this.replySink.requiresGroupMention() && !event.isMention) return
    if (this.ledger.hasEvent(event.eventId) || this.ledger.hasSentMessage(event.messageId)) return
    // 只有启动时验证的受管绑定信任平台投递；其他场景继续使用本地白名单。
    const allowed =
      this.replySink.bindingAccessPolicy() === 'platform' || authorizeDigitalEmployeeEvent(this.options.employee, event)
    if (!allowed) {
      await this.replySink.audit({ eventId: event.eventId, operationType: 'access_check', status: 'denied' })
      this.ledger.markEvent(event.eventId)
      return
    }
    // 本地审计不可写时不开始新任务。成功后才占用 eventId，允许上游重放暂时失败的事件。
    await this.replySink.audit({ eventId: event.eventId, operationType: 'access_check', status: 'accepted' })
    await this.replySink.waitForPendingReplies(event.conversationId)
    if (this.ledger.hasEvent(event.eventId) || this.ledger.hasSentMessage(event.messageId)) return
    if (this.stopped) return
    if (this.status.state === 'failed') throw new Error('digital_employee_fail_closed')
    this.ledger.markEvent(event.eventId)
    // 旧入站可能等到重连期间才完成；只有新订阅的 ready 行能恢复连接状态。
    this.updateStatus({ lastEventAt: Date.now() })
    void Promise.resolve(
      this.options.onMessage({
        event,
        message: normalizeInbound(event),
        scopeKey: scopeKey(this.options.employee, event),
      }),
    ).catch((error) => this.options.log(`task callback failed (${error instanceof Error ? error.message : 'unknown'})`))
```

</details>

#### 缺口

- 未实测受管授权、账本崩溃窗口和真实回执。
  **影响**：不能据此开放团队消息流。
  **进一步探讨**：用独立群和私聊验证拒绝、同事件重放和任务失败后的可见状态。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 第一次配置和失败后重开要核对哪些依赖与成本？

**研究主题**：依赖、兼容与流程、缺陷与关键质疑、效果与总成本、工程质量与复用

#### 完整回答

根包声明 Node 22.19 版本线或 24 及以上，分发包含 lib 和 Cordis 补丁。实际需要 DSH 会话能力、可解析的授权账户和到平台的连接；有文件或图像时还要可用的媒体解析。桥遇文件不支持或图像失败时以说明文本进入模型，用户需核对模型实际看到了什么，而不是按界面附件图标判断。资源涉及 IM 连接、模型请求和附件处理，固定版本没有这些阶段的逐次成本。在 resume 失败时，新会话可以继续接收文本，但当前会话完整历史是否仍被使用需另查。恢复时用原 DSH Web 对照，并确认是否已产生额外回复或调用。

#### 证据与依据

**依据 1 · 源码核查**：[package.json:31-43](https://github.com/DingTalk-Real-AI/dsh-dingtalk/blob/137ea79505e6317d98c1db643f0fbae138e016c8/package.json#L31-L43)

运行时版本与分发。

<details>
<summary>查看原文（13行）</summary>

```text
  "engines": {
    "node": "^22.19.0 || >=24.0.0"
  },
  "packageManager": "pnpm@11.7.0",
  "files": [
    "lib",
    "assets",
    "cordis.patch.yml",
    "LICENSE",
    "THIRD_PARTY_NOTICES.md",
    "CHANGELOG.md",
    "README.md",
    "README.zh-CN.md"
```

</details>

**依据 2 · 源码核查**：[src/bridge.ts:75-105](https://github.com/DingTalk-Real-AI/dsh-dingtalk/blob/137ea79505e6317d98c1db643f0fbae138e016c8/src/bridge.ts#L75-L105)

媒体失败转说明，并交给宿主。

<details>
<summary>查看原文（31行）</summary>

```text
    const content: Array<TextBlock | ImageBlock> = []
    const parts = msg.contentParts?.length
      ? msg.contentParts
      : [
          ...(msg.imageDownloadCodes ?? []).map((downloadCode) => ({ type: 'image' as const, downloadCode })),
          ...(msg.text ? [{ type: 'text' as const, text: msg.text }] : []),
        ]
    for (const part of parts) {
      if (part.type === 'text') {
        content.push({ type: 'text', text: part.text })
      } else if (part.type === 'file') {
        content.push(
          this.opts.resolveFile
            ? await this.opts.resolveFile(part, scopeKey, cwd)
            : { type: 'text', text: '（文件接收不可用，文件尚未保存）' },
        )
      } else if (this.opts.resolveImage) {
        const image = await this.opts.resolveImage(part.downloadCode, scopeKey)
        if (image) content.push(image)
        else content.push({ type: 'text', text: '（用户发来一张图片，但图片接收失败）' })
      }
    }
    if (content.length === 0) content.push({ type: 'text', text: '（用户发来一张图片）' })
    agent.followup({
      id: randomUUID(),
      role: 'user',
      content,
      source: { kind: 'user' },
    })
    await settled
    return agent.id
```

</details>

**依据 3 · 源码核查**：[src/bridge.ts:115-148](https://github.com/DingTalk-Real-AI/dsh-dingtalk/blob/137ea79505e6317d98c1db643f0fbae138e016c8/src/bridge.ts#L115-L148)

恢复失败后的新会话。

<details>
<summary>查看原文（34行）</summary>

```text
    if (bound) {
      const running = this.agents.get(sessionId(bound))
      if (running) {
        if (this.opts.exclusiveOwnership && this.owned.get(running.id)?.agent !== running)
          throw new Error('session_owned_by_another_runtime')
        return running
      }
      try {
        const handle = await this.agents.resume({
          resumeSessionId: sessionId(bound),
          agentOptions,
          setup: composition.setup,
        })
        this.opts.log(`resumed session ${bound} for conversation ${conversationId}`)
        return this.own(handle)
      } catch (err) {
        this.opts.log(`resume ${bound} failed (${err instanceof Error ? err.message : err}); creating fresh`)
      }
    }
    const id = sessionId(randomUUID())
    const handle = await this.agents.create({
      sessionId: id,
      meta: {
        cwd,
        ...(composition.agentPreset === undefined ? {} : { agentPreset: composition.agentPreset }),
      },
      agentOptions,
      setup: composition.setup,
    })
    this.bindings.set(conversationId, id)
    this.opts.log(
      `created session ${id} for conversation ${conversationId} (preset=${composition.agentPreset ?? 'none'})`,
    )
    return this.own(handle)
```

</details>

#### 缺口

- 没有受控消息、文件或断连恢复的实际资源记录。
  **影响**：不能宣称不同媒体和权限组合都可用。
  **进一步探讨**：从单账户文本任务开始，之后依次核对附件、恢复及各阶段耗时。

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 怎样比较该桥与原 DSH Web，什么样的结果会改变采用判断？

**研究主题**：采用判断、新假设与验证、效果与总成本

#### 完整回答

先观察已授权个人测试聊天，不把接收到消息当完成。与 Web 做同一件小任务，记录目标 scope、实际工作区、是否恢复原会话、是否收到正确答复和人工核对时间。假设是为每条已接受事件增加独立可回查的模型结算及平台回复状态，可以让操作者识别“已登记但未交付”，从而减少不明情况下重复尝试。用公开样本人为制造一次回调中断，比较原日志和有终态记录时能否分辨。如果仍不能回查真实回复、发送目标或费用，继续沿用 Web。

#### 证据与依据

**依据 1 · 源码核查**：[src/digital-employee-runtime.ts:379-394](https://github.com/DingTalk-Real-AI/dsh-dingtalk/blob/137ea79505e6317d98c1db643f0fbae138e016c8/src/digital-employee-runtime.ts#L379-L394)

登记和回调分别执行，提供对照窗口。

<details>
<summary>查看原文（16行）</summary>

```text
    // 本地审计不可写时不开始新任务。成功后才占用 eventId，允许上游重放暂时失败的事件。
    await this.replySink.audit({ eventId: event.eventId, operationType: 'access_check', status: 'accepted' })
    await this.replySink.waitForPendingReplies(event.conversationId)
    if (this.ledger.hasEvent(event.eventId) || this.ledger.hasSentMessage(event.messageId)) return
    if (this.stopped) return
    if (this.status.state === 'failed') throw new Error('digital_employee_fail_closed')
    this.ledger.markEvent(event.eventId)
    // 旧入站可能等到重连期间才完成；只有新订阅的 ready 行能恢复连接状态。
    this.updateStatus({ lastEventAt: Date.now() })
    void Promise.resolve(
      this.options.onMessage({
        event,
        message: normalizeInbound(event),
        scopeKey: scopeKey(this.options.employee, event),
      }),
    ).catch((error) => this.options.log(`task callback failed (${error instanceof Error ? error.message : 'unknown'})`))
```

</details>

**依据 2 · 源码核查**：[src/bridge.ts:98-105](https://github.com/DingTalk-Real-AI/dsh-dingtalk/blob/137ea79505e6317d98c1db643f0fbae138e016c8/src/bridge.ts#L98-L105)

宿主答复结算发生在输入调用后。

```text
    agent.followup({
      id: randomUUID(),
      role: 'user',
      content,
      source: { kind: 'user' },
    })
    await settled
    return agent.id
```

#### 缺口

- 尚无对照任务的交付准确率和支出依据。
  **影响**：支持观察和隔离验证，无法给生产接入建议。
  **进一步探讨**：核对同任务的钉钉回执、宿主轨迹和总人工时间。

[返回分类](../../views/categories/OFFICE-OPERATIONS.md) · [返回首页](../../../README.md)
