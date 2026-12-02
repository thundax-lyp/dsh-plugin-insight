# DSH IM Connect

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)

源码版本：[68bc742](https://github.com/MichengAI/dsh-im-connect/tree/68bc7421ee987a10c0fbf61841a7548acf520dae)

<!-- BEGIN META -->
[![GitHub ★ 151](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=151&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/MichengAI/dsh-im-connect) [![npm 30d 48,678](https://img.shields.io/static/v1?label=npm+30d&message=48%2C678&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@michengai/dsh-im-connect) [![最新发布 2026-11-29](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-29&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@michengai/dsh-im-connect)
<!-- END META -->

> **功能**：将即时通讯渠道接到 DeepSeek Harness 会话，在聊天中发起和续办任务，并从网页查看对应工作区。

> **亮点**：将聊天续办和宿主会话关联，并保存部分正文用于断线续发，见 [Q01](#research-q01)、[Q05](#research-q05)。

> **主要限制**：话题隔离不代表回包始终留在话题，文本待决和普通入站存在不同授权条件，见 [Q02](#research-q02)、[Q03](#research-q03)。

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
  - [Q01 · 手机上的指令怎样续接已有的 DSH 会话？](#detail-section-11)
  - [Q02 · 飞书普通群、话题键及回包可见范围怎样关联？](#detail-section-12)
  - [Q03 · 聊天选择和文本审批的授权边界一致吗？](#detail-section-13)
  - [Q04 · 飞书过程显示和正文有怎样不同的生命周期？](#detail-section-14)
  - [Q05 · 断线补送何时复用文本，何时需要人工查任务？](#detail-section-15)
  - [Q06 · 如何在可控宿主试用，并衡量接入负担？](#detail-section-16)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：经常离开网页的 DSH 用户可以从手机发送只读指令，再回到原会话验证结果。

直接打开宿主移动页面可以保持同一上下文，也可用独立机器人但要另外搬运任务历史。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 | 
 | --- | --- | --- | 
 | 渠道接入 | 用聊天控制宿主任务 | 依赖账号权限与宿主兼容 | 
 | 会话恢复 | 回到已绑定的工作区 | 未知状态保留原绑定 | 
 | 状态与补发 | 核对文本送达和待决结果 | 送达不明须谨慎处理 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 | 
 | --- | --- | --- | --- | 
 | DSH 会话、工作区和权限能力 | 是 | 恢复宿主会话并运行 | 切换或恢复不可用 | 
 | 渠道账户、平台网络 | 是 | 收发 | 未登录或网络异常无法投递 | 
 | Web 管理服务 | 可选管理入口 | 账号和设置 | 无法通过 Web 配置 | 

#### 启动步骤

 | 步骤 | 执行者与动作 | 成功判据或失败处理 | 
 | --- | --- | --- | 
 | 配好账号 | 用户检查权限及隔离会话 | 高影响能力关闭 | 
 | 续办 | 在单用户私聊提交只读题 | 宿主中见同一会话 | 
 | 查结果 | 核对任务终态、发送及现场内容 | 不明时停止自动补送 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 | 
 | --- | --- | --- | --- | 
 | 首次 | 可用宿主与测试渠道 | 配置账号和工作区 | 金额和时间未知 | 
 | 持续 | 模型与消息传输 | 复核权限和投递 | 需要实际测量 | 
 | 恢复 | 日志、历史和待发记录 | 区分任务和送达并查残留 | 跨平台保留期限未实测 | 

#### 效果

 | 效果项 | 当前证据支持 | 尚不能确定 | 
 | --- | --- | --- | 
 | 手机续办 | 存在持久会话路由 | 实际节时 | 
 | 投递恢复 | 有保存与差异化重试状态 | 跨网络恢复率 |

> **思考**：话题隔离不代表回包始终留在话题，文本待决和普通入站存在不同授权条件，见 [Q02](#research-q02)、[Q03](#research-q03)。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：将聊天续办和宿主会话关联，并保存部分正文用于断线续发，见 [Q01](#research-q01)、[Q05](#research-q05)。

把绑定、进度展示和出站状态分别维护，使失败可诊断。适配器兼容边界仍需以目标渠道实际结果验收。

<a id="detail-section-5"></a>

### 1.4 主要限制

话题隔离不代表回包始终留在话题，文本待决和普通入站存在不同授权条件，见 [Q02](#research-q02)、[Q03](#research-q03)。

<a id="detail-section-6"></a>

### 1.5 使用建议

仅在测试私聊办一条只读文字任务，关闭过程展示。错绑、出现意外审批或目的地不符时停收，在网页核实，见 [Q06](#research-q06)。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定源码支持渠道挂载、会话恢复和分层送达。真实平台、目标宿主、安全和成本结果未验证。

- 已检查：作者 README、包清单、源码路径 cordis.patch.yml、package.json、src/channels/feishu.ts、src/channels/telegram.ts、src/engine/choices.ts、src/engine/deferred-delivery.ts、src/engine/file-input.ts、src/engine/gateway.ts、src/engine/router.ts、src/index.ts、src/manager.ts 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定源码以 Feishu 话题和过程、Telegram 游标、待发队列及宿主认证为主要样本。附件仅核查源码分流，不纳入纯文本的试用闭环，未进行全渠道运行。
- 下一步：固定测试账号运行文字续办、可控中断及账号策略切换，对照会话归属和投递。

**分析版本**

- **仓库**：[MichengAI/dsh-im-connect](https://github.com/MichengAI/dsh-im-connect)
- **版本号**：1.0.58（[固定提交 68bc742](https://github.com/MichengAI/dsh-im-connect/tree/68bc7421ee987a10c0fbf61841a7548acf520dae)）
- **版本日期**：2026-11-29（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

用同一份当前身份和会话版本复核审批及补送，并以模拟渠道比较错误率与退回 Web 的次数，见 [Q06](#research-q06)。

固定测试账号运行文字续办、可控中断及账号策略切换，对照会话归属和投递。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 38 | 6626 | — | — | 128577 |
| .js | source | 81 | 34238 | 32401 | 1560 | — |
| .mjs | source | 4 | 238 | 214 | 3 | — |
| .ts | source | 79 | 19047 | 16615 | 1350 | — |
| .mjs | test | 146 | 29713 | 26776 | 895 | — |

</details>

**活跃度**

[![Issue 未关闭 3](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=3&color=737b86&logo=github)](https://github.com/MichengAI/dsh-im-connect/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 36](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=36&color=737b86&logo=github)](https://github.com/MichengAI/dsh-im-connect/issues?q=is%3Aissue+created%3A2026-11-02T02%3A09%3A25.610Z..2026-12-02T02%3A09%3A25.610Z) [![近30天关闭 35](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=35&color=737b86&logo=github)](https://github.com/MichengAI/dsh-im-connect/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-02T02%3A09%3A25.610Z..2026-12-02T02%3A09%3A25.610Z)



统计日期：2026-12-02。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：怎样让手机上的只读任务续接同一宿主会话，并核对话题、审批及送达边界？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 手机上的指令怎样续接已有的 DSH 会话？

**研究主题**：场景与需求、功能与机制、贡献与相对优势

#### 完整回答

机器人账号实例、聊天种类和聊天目标共同组成绑定键。路由先在本进程用活跃句柄，再取持久记录重连；确认已归档会轮换。恢复失败后，若成功取得的宿主会话名单明确不含该 ID 也轮换；宿主仍知或名单未知时保留原映射并报暂不可恢复。附图或文件走宿主 sessionController.prompt，文件先以目标会话调用 fileUploads 取得回执，文本则用 followup。首轮试用仅限纯文本，不把附件准入、持久化与恢复一并视为通过。新版启动时先恢复已启用渠道映射，再等待 sessionController 与 workspaceRegistry 补齐工作区归属，迟到服务不会强断原绑定。相对手机重开网页或新机器人会话，更适合用文字续接同一上下文并回网页核对完成；若原会话已归档则不承诺原地续接。

#### 证据与依据

**依据 1 · 源码核查**：[src/engine/router.ts:194-226](https://github.com/MichengAI/dsh-im-connect/blob/68bc7421ee987a10c0fbf61841a7548acf520dae/src/engine/router.ts#L194-L226)

按实例、种类和目标恢复或轮换。

<details>
<summary>查看原文（33行）</summary>

```text
  async getOrCreate(channelId: ChannelInstanceId, kind: ChatKind, chatId: string, title: string): Promise<ChatBinding> {
    return this.channelOperations.run(channelId, () => this.getOrCreateNow(channelId, kind, chatId, title))
  }

  private async getOrCreateNow(channelId: ChannelInstanceId, kind: ChatKind, chatId: string, title: string): Promise<ChatBinding> {
    const key = sessionKeyOf(channelId, kind, chatId)
    const live = this.live.get(key)
    if (live?.handle) {
      if (this.isArchived(live.sessionId)) {
        this.log(`[router] 当前会话已归档，轮换 ${live.sessionId}`)
        return this.rotateNow(channelId, kind, chatId, title)
      }
      return live
    }
    const saved = this.store.get(key)
    if (saved) {
      if (this.isArchived(saved.sessionId)) {
        this.log(`[router] 映射会话已归档，轮换 ${saved.sessionId}`)
        return this.rotateNow(channelId, kind, chatId, title)
      }
      const resumed = await this.resume(saved)
      if (resumed) {
        this.live.set(key, resumed)
        return resumed
      }
      const known = await this.knownSessionIds()
      if (known === undefined || known.has(saved.sessionId)) {
        throw new Error(replyText('当前会话暂时无法恢复，已保留原绑定，请稍后重试。'))
      }
      this.log(`[router] 无法恢复会话，轮换 ${saved.sessionId}`)
      return this.rotateNow(channelId, kind, chatId, title)
    }
    return this.create(channelId, kind, chatId, title)
```

</details>

**依据 2 · 源码核查**：[src/index.ts:150-166](https://github.com/MichengAI/dsh-im-connect/blob/68bc7421ee987a10c0fbf61841a7548acf520dae/src/index.ts#L150-L166)

宿主迟到服务同步工作区并保留启动结果。

<details>
<summary>查看原文（17行）</summary>

```text
  ctx.effect(() => {
    manager.registerApi(ctx)
    const reportStartupError = (error: unknown) => {
      fileLog.append(`${new Date().toISOString()} [boot] 初始化失败: ${error instanceof Error ? error.message : String(error)}\n`)
    }
    const recovered = manager.initEnabled().then(() => manager.recoverMappedSessions())
    void recovered.catch(reportStartupError)
    // 工作区服务可能晚于 IM 启动，且无 Web 的宿主仍须恢复频道映射。
    // sessionController 与 workspaceRegistry 是对齐工作区所必需的核心宿主服务；
    // sessionQuery 用于深度穿透未带投影的冷会话，作为可选渐进增强在 router 内按需动态获取，避免非检索环境阻塞对齐。
    ctx.inject(['sessionController', 'workspaceRegistry'], scope => {
      scope.effect(() => {
        let active = true
        void recovered.then(() => manager.attachMappedSessions(() => active), () => {}).catch(reportStartupError)
        return () => { active = false }
      }, 'im-connect.reconcile-workspaces')
    })
```

</details>

**依据 3 · 源码核查**：[src/engine/file-input.ts:9-15](https://github.com/MichengAI/dsh-im-connect/blob/68bc7421ee987a10c0fbf61841a7548acf520dae/src/engine/file-input.ts#L9-L15)

附件上传依赖宿主文件服务并约束数量。

```text
export async function filePromptParts(host: { get(name: string): unknown }, sessionId: string, media: ImMedia[], parent: AbortSignal): Promise<Array<{ type: 'file'; receiptId: string }>> {
  const signal = timeoutSignal(120_000, parent)
  signal.throwIfAborted()
  const upload = host.get('fileUploads') as { uploadStream?: (request: { sessionId: string; data: AsyncIterable<Uint8Array>; name?: string; signal: AbortSignal }) => Promise<{ receiptId: string }> } | undefined
  if (!upload?.uploadStream) throw new FileInputError(replyText('当前 DSH 不支持 Chat 文件输入，请升级到 0.2.2-rc.1 或更新的兼容版本后重新发送。'))
  if (media.length > 4) throw new FileInputError(replyText('一次最多发送 4 个文件，累计不超过 20 MiB。'))
  let total = 0
```

**依据 4 · 源码核查**：[src/engine/file-input.ts:30-37](https://github.com/MichengAI/dsh-im-connect/blob/68bc7421ee987a10c0fbf61841a7548acf520dae/src/engine/file-input.ts#L30-L37)

文件进入绑定 session 并要求上传回执。

```text
      if (!data || !data.length || (total += data.length) > MAX_INPUT_FILE_BYTES) throw new Error('file-size')
      const value = await fileOperation(upload.uploadStream({ sessionId, name: file.name,
        data: (async function* () { signal.throwIfAborted(); yield data! })(), signal }), signal)
      signal.throwIfAborted()
      if (typeof value.receiptId !== 'string' || !value.receiptId) throw new Error('missing-receipt')
      parts.push({ type: 'file', receiptId: value.receiptId })
    }
    return parts
```

**依据 5 · 源码核查**：[src/engine/gateway.ts:812-840](https://github.com/MichengAI/dsh-im-connect/blob/68bc7421ee987a10c0fbf61841a7548acf520dae/src/engine/gateway.ts#L812-L840)

有图像和文件时使用宿主 prompt，文本走 followup。

<details>
<summary>查看原文（29行）</summary>

```text
      const files = msg.media?.filter(media => media.kind === 'file') ?? []
      if (files.length) content.push(...await withReplyLocale(this.ctx, () => filePromptParts(this.ctx, binding.sessionId, files, signal)))
      if (signal.aborted || content.length === 0) return
      if (msg.userId) this.sessionActors.set(binding.sessionId, msg.userId)
      this.interactionMessageIds.set(binding.sessionId, msg.messageId)
      this.streams.reset(`${channel.id}:${msg.chatId}`)
      if (signal.aborted) return
      requestId = crypto.randomUUID()
      this.deferred.begin(requestId, binding.sessionId, channel.id, { ...msg, userId: msg.userId ?? sources[0]?.userId })
      reject = this.progress.begin(binding.sessionId, requestId, items)
      if (content.some(part => part.type === 'image' || part.type === 'file')) {
        // Use Chat's public admission entry: session-local model selection, shared
        // model-switch serialization, and durable attachment validation/storage.
        // Optional lookup preserves text-only operation on older Hosts. Keep
        // strict lookup so a pending or unloading provider is never invoked.
        const controller = (this.ctx as unknown as { get(name: string): unknown }).get('sessionController') as {
          prompt(request: { requestId: string; sessionId: string; mode: SendMode; content: Array<Record<string, unknown>> }, signal: AbortSignal): Promise<unknown>
        } | undefined
        if (!controller?.prompt) throw new ImageInputError('当前 Host 不支持 Chat 图片输入，请升级 DeepSeek Harness。')
        submitted = true
        await controller.prompt({ requestId, sessionId: binding.sessionId, mode: sendMode, content }, signal)
      } else {
        submitted = true
        this.router.followup(binding, {
        id: requestId,
        role: 'user',
        content,
        source: { kind: 'user', rpcId: requestId },
        }, sendMode)
```

</details>

#### 缺口

- 真实手机、工作区和 Host 的组合未知
  **影响**：不能确认映射总能恢复
  **进一步探讨**：比较首次绑定、重启和确认归档后的实际会话 ID

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 飞书普通群、话题键及回包可见范围怎样关联？

**研究主题**：功能与机制、缺陷与关键质疑

#### 完整回答

群入站需明确提到机器人。真实话题优先用根消息 ID。普通群可用 threadSessions 或新的 mentionTopicReply 将根消息组成复合键，开启后者还能把大厅的提及消息本身当根。发送优先在话题串里回复，平台非限流拒绝、不能回复或不是可回复的根标识时仍可降级群大厅。限流或网络异常不会走同样的回大厅分支。会话隔离和可见范围因此是两项检验，对含私密内容只让测试私聊承载。

#### 证据与依据

**依据 1 · 源码核查**：[src/channels/feishu.ts:886-906](https://github.com/MichengAI/dsh-im-connect/blob/68bc7421ee987a10c0fbf61841a7548acf520dae/src/channels/feishu.ts#L886-L906)

群提及和根选择，包含新版自动话题选项。

<details>
<summary>查看原文（21行）</summary>

```text
          if (!message) return
          const group = message.chat_type === 'group'
          const addressed = !group || isFeishuBotMentioned(message.mentions, botOpenId)
          if (!addressed || !message.chat_id || !current()) return
          const rawChatId = message.chat_id
          // 原生话题群/话题串认真实根消息 ID（跟帖取 root_id，首贴取自身 message_id）；
          // 普通群开启 threadSessions 或 mentionTopicReply 时隔离回复串（root_id）；
          // 开启 mentionTopicReply 时，普通群大厅被 @ 消息自动以该消息自身 message_id 为话题根开话题；私聊绝不隔离话题
          const threadId = group
            ? (typeof message.thread_id === 'string' && message.thread_id.trim()
                ? (typeof message.root_id === 'string' && message.root_id.trim()
                    ? message.root_id.trim()
                    : (typeof message.message_id === 'string' && message.message_id.trim() ? message.message_id.trim() : undefined))
                : (typeof message.root_id === 'string' && message.root_id.trim()
                    ? (config.threadSessions || config.mentionTopicReply ? message.root_id.trim() : undefined)
                    : (config.mentionTopicReply && typeof message.message_id === 'string' && message.message_id.trim()
                        ? message.message_id.trim()
                        : undefined)))
            : undefined
          const chatId = feishuChatId(rawChatId, threadId)
          return incoming.run(chatId, async () => {
```

</details>

**依据 2 · 源码核查**：[src/channels/feishu.ts:523-549](https://github.com/MichengAI/dsh-im-connect/blob/68bc7421ee987a10c0fbf61841a7548acf520dae/src/channels/feishu.ts#L523-L549)

回包位置与回大厅边界。

<details>
<summary>查看原文（27行）</summary>

```text
  content: string,
  log?: (line: string) => void,
): Promise<{ code?: number | string; data?: { message_id?: string } } | undefined> {
  const { chatId: targetChatId, threadId } = parseFeishuChatId(chatId)
  if (threadId && typeof sender.im.message.reply === 'function') {
    if (!threadId.startsWith('omt_')) {
      try {
        const replyResult = await sender.im.message.reply({
          path: { message_id: threadId },
          data: { msg_type: msgType, content, reply_in_thread: true },
        }) as { code?: number | string; data?: { message_id?: string } } | undefined
        if (!isRejectedCode(replyResult?.code)) return replyResult
        if (isThrottleCode(replyResult?.code)) return replyResult
        log?.(`话题回复被拒 (code=${replyResult?.code})，安全回退群消息`)
      } catch (error) {
        if (throttledResponse(error)) throw error
        log?.(`话题回复网络或调用异常: ${error instanceof Error ? error.message : String(error)}`)
        throw error
      }
    } else {
      log?.(`收到非消息 ID 话题标识 (${threadId})，安全回退群消息`)
    }
  }
  return sender.im.message.create({
    params: { receive_id_type: 'chat_id' },
    data: { receive_id: targetChatId, msg_type: msgType, content },
  }) as Promise<{ code?: number | string; data?: { message_id?: string } } | undefined>
```

</details>

#### 缺口

- 租户如何处理业务拒绝与落位未验证
  **影响**：不可把 threadId 当作内容隔离证明
  **进一步探讨**：无敏感文本测试合法话题及失败回包位置

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 聊天选择和文本审批的授权边界一致吗？

**研究主题**：缺陷与关键质疑、工程质量与复用、依赖、兼容与流程

#### 完整回答

飞书卡片把令牌和群标识连同可用的线程键传回；选择管理使用频道、聊天类型、聊天键和用户 scope，检查有效期和当前性。文本审批是单独的待决代理。已配置的普通消息准入分支对拒绝返回，而文本待决定在拒绝分支内仍可能被解释为审批回答；需要绑定和就绪，群聊则在两方身份都有时拒绝不同发起人。源码不能代替目标租户审批结果。采用时避免让 IM 处理高影响审批，回 Web 审核未预期提示。

#### 证据与依据

**依据 1 · 源码核查**：[src/channels/feishu.ts:1038-1042](https://github.com/MichengAI/dsh-im-connect/blob/68bc7421ee987a10c0fbf61841a7548acf520dae/src/channels/feishu.ts#L1038-L1042)

卡片动作携带线程目标。

```text
      const result = await postFeishuMessage(client, message.chatId, 'interactive', JSON.stringify({ config: { wide_screen_mode: true }, elements: [
        { tag: 'markdown', content: text },
        ...buttons.map(button => ({ tag: 'action', actions: [{ tag: 'button', text: { tag: 'plain_text', content: button.label.slice(0, 60) },
        type: 'default', value: { token: button.token, group: message.kind === 'group', ...(parseFeishuChatId(message.chatId).threadId ? { chatId: message.chatId } : {}) } }] })),
      ] }), line => log(`[${id}] ${line}`)).catch(error => { throw choiceSendError(error) }) as { code?: number; data?: { message_id?: string } } | undefined
```

**依据 2 · 源码核查**：[src/engine/choices.ts:84-100](https://github.com/MichengAI/dsh-im-connect/blob/68bc7421ee987a10c0fbf61841a7548acf520dae/src/engine/choices.ts#L84-L100)

选择解析、当前性或有效期。

<details>
<summary>查看原文（17行）</summary>

```text
    const key = this.key(channel, msg)
    const explicit = msg.actionToken
    const token = explicit?.split(':')[0] ?? this.scopes.get(key) ?? this.scopes.get(this.key(channel, { ...msg, userId: undefined }))
    if (!token) return explicit ? '' : undefined
    const entry = this.entries.get(token)
    const text = msg.text?.trim() ?? ''
    const numeric = allowNumber && entry?.allowNumber && /^\d+$/.test(text)
    if (!explicit && !numeric) {
      if (!msg.text?.startsWith('/')) this.retire(token)
      return undefined
    }
    if (!entry || !this.matchesKey(entry.key, key) || entry.session !== session) return ''
    if (entry.expires <= Date.now() || !entry.valid()) { this.retire(token); return '' }
    const index = explicit ? Number(explicit.split(':')[1]) : Number(text) - 1
    if (!Number.isSafeInteger(index) || index < 0 || !entry.choices[index]) return ''
    this.retire(token, entry.selectedTexts[index])
    return entry.choices[index]!.value
```

</details>

**依据 3 · 源码核查**：[src/engine/gateway.ts:490-502](https://github.com/MichengAI/dsh-im-connect/blob/68bc7421ee987a10c0fbf61841a7548acf520dae/src/engine/gateway.ts#L490-L502)

普通准入拒绝路径仍有单独文本处理。

<details>
<summary>查看原文（13行）</summary>

```text
  private async handleInbound(channelId: string, msg: ImMessage): Promise<void> {
    const channel = this.channels.get(channelId)
    if (!channel) return
    try {
      if (msg.messageId && this.seen.has(`${channelId}:${msg.messageId}`)) return
      if (msg.messageId) this.seen.add(`${channelId}:${msg.messageId}`)
      const decision = this.accessDecision(channelId, channel, msg)
      if (decision === 'ignore') return
      if (decision === 'deny') {
        if (!msg.media?.length && await this.answerApproval(channelId, msg, this.approvalVerdict(msg.text))) return
        await this.rejectUnauthorized(channelId, channel, msg)
        return
      }
```

</details>

**依据 4 · 源码核查**：[src/engine/gateway.ts:885-910](https://github.com/MichengAI/dsh-im-connect/blob/68bc7421ee987a10c0fbf61841a7548acf520dae/src/engine/gateway.ts#L885-L910)

文本待决会话、已知群发起人与 ready 判定。

<details>
<summary>查看原文（26行）</summary>

```text
  private async answerApproval(channelId: string, msg: ImMessage, allow: boolean | undefined): Promise<boolean> {
    if (allow === undefined || msg.media?.length) return false
    const binding = this.router.lookup(channelId, msg.kind === 'group' ? 'group' : 'dm', msg.chatId)
    if (!binding) return false
    if (!this.broker.has(binding.sessionId)) return false
    // 群聊里只让发起当前任务的人批准，其他成员即使能发言也不能替其决定。
    if (msg.kind === 'group') {
      const actor = this.sessionActors.get(binding.sessionId)
      if (actor && msg.userId && msg.userId !== actor) {
        await this.channels.get(channelId)?.send(msg.chatId, notice(this.ctx, '只有发起当前任务的用户可以批准或拒绝。')).catch(() => undefined)
        return true
      }
    }
    if (!this.broker.isReady(binding.sessionId)) {
      await this.channels.get(channelId)?.send(msg.chatId, notice(this.ctx, '审批详情仍在发送，请稍后再回复。')).catch(() => undefined)
      return true
    }
    this.interactionMessageIds.set(binding.sessionId, msg.messageId)
    const ok = this.broker.answer(binding.sessionId, allow)
    if (ok) {
      if (msg.userId && !this.sessionActors.has(binding.sessionId)) {
        this.sessionActors.set(binding.sessionId, msg.userId)
      }
      await this.channels.get(channelId)?.send(msg.chatId, withReplyLocale(this.ctx, () => allow ? replyText('已批准。') : replyText('已拒绝。')))
    }
    return ok
```

</details>

#### 缺口

- 真实用户身份策略、撤销事件及票据传输未运行
  **影响**：不能承诺配置白名单与待决审批的一致性
  **进一步探讨**：在无副作用模拟环境检查同发起人、撤销权限及不同身份状态，并核对 Web 结果

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 飞书过程显示和正文有怎样不同的生命周期？

**研究主题**：功能与机制、工程质量与复用、缺陷与关键质疑

#### 完整回答

飞书在话题串直接选择折叠卡，大厅和私聊优先试原生过程消息。按聊天键和流 ID 管理状态，生命周期关闭清除本地 pending；原生路径保存两个远端 ID，累积文本只追加新片段并输出起止事件，创建或写入拒绝可降级为折叠卡。状态转移不能用于声称已经撤回之前发布的消息；话题发送还受 Q02 的同一目的地边界。正文交付单独观察，建议试用关过程展示。

#### 证据与依据

**依据 1 · 源码核查**：[src/channels/feishu.ts:580-609](https://github.com/MichengAI/dsh-im-connect/blob/68bc7421ee987a10c0fbf61841a7548acf520dae/src/channels/feishu.ts#L580-L609)

按聊天和流区分状态并按话题选卡片。

<details>
<summary>查看原文（30行）</summary>

```text
    const key = JSON.stringify([chatId, options?.streamId ?? 'legacy'])
    let state = openThinking.get(key)
    if (!state) {
      if (!text.trim()) return
      const scope = new AbortController()
      const signal = options?.signal ? AbortSignal.any([scope.signal, options.signal, lifecycle.signal]) : AbortSignal.any([scope.signal, lifecycle.signal])
      const { threadId } = parseFeishuChatId(chatId)
      // 话题回复串（thread）内直接走折叠卡片，避免污染群大厅；大厅与私聊优先尝试原生 CoT
      const initialMode: 'cot' | 'card' = threadId ? 'card' : 'cot'
      state = {
        key,
        chatId,
        mode: initialMode,
        sentChars: 0,
        sealed: false,
        scope,
        guard: { signal, isCurrent: options?.isCurrent },
        detach: () => {},
      }
      const current = state
      const cancel = () => {
        current.pending = undefined
        if (openThinking.get(key) === current) openThinking.delete(key)
        activeThinking.delete(current)
        current.detach()
      }
      current.detach = () => signal.removeEventListener('abort', cancel)
      signal.addEventListener('abort', cancel, { once: true })
      openThinking.set(key, current)
      activeThinking.add(current)
```

</details>

**依据 2 · 源码核查**：[src/channels/feishu.ts:692-738](https://github.com/MichengAI/dsh-im-connect/blob/68bc7421ee987a10c0fbf61841a7548acf520dae/src/channels/feishu.ts#L692-L738)

过程缓存、增量事件和拒绝降级。

<details>
<summary>查看原文（47行）</summary>

```text
                if (!res || isRejectedCode(res.code) || !res.data?.cot_id || !res.data?.message_id) {
                  log(`[${id}] 原生 message_cot 创建失败 (code=${res?.code})，降级为卡片折叠显示`)
                  current.mode = 'card'
                } else {
                  current.cotId = res.data.cot_id
                  current.cotMessageId = res.data.message_id
                }
              }

              if (current.mode === 'cot' && current.cotId && current.cotMessageId) {
                const delta = processedText.slice(current.sentChars)
                const events: CotEvent[] = []
                const reasoningMessageId = `reasoning-${runId}`

                if (!current.reasoningStarted) {
                  events.push(cotEvent('RUN_STARTED', { threadId: targetChatId, runId }, current))
                  events.push(cotEvent('REASONING_MESSAGE_START', { messageId: reasoningMessageId, role: 'reasoning' }, current))
                  current.reasoningStarted = true
                }

                if (delta.length > 0) {
                  const chunks = chunkByGraphemes(delta, FEISHU_COT_CHUNK_SIZE)
                  for (const chunk of chunks) {
                    events.push(cotEvent('REASONING_MESSAGE_CONTENT', { messageId: reasoningMessageId, delta: chunk }, current))
                  }
                  current.sentChars = processedText.length
                }

                if (next.options?.final) {
                  events.push(cotEvent('REASONING_MESSAGE_END', { messageId: reasoningMessageId }, current))
                  events.push(cotEvent('RUN_FINISHED', { threadId: targetChatId, runId, status: 'done' }, current))
                }

                if (events.length > 0) {
                  const putRes = await client.request({
                    method: 'PUT',
                    url: FEISHU_COT_API,
                    data: {
                      cot_id: current.cotId,
                      message_id: current.cotMessageId,
                      events,
                    },
                  }) as { code?: number | string; msg?: string } | undefined

                  if (!putRes || isRejectedCode(putRes.code)) {
                    log(`[${id}] 原生 CoT 事件写入被拒 (code=${putRes?.code}, msg=${putRes?.msg})，降级为卡片折叠`)
                    current.mode = 'card'
```

</details>

**依据 3 · 源码核查**：[src/channels/feishu.ts:523-549](https://github.com/MichengAI/dsh-im-connect/blob/68bc7421ee987a10c0fbf61841a7548acf520dae/src/channels/feishu.ts#L523-L549)

卡片复用同一话题发送时可能扩大可见范围。

<details>
<summary>查看原文（27行）</summary>

```text
  content: string,
  log?: (line: string) => void,
): Promise<{ code?: number | string; data?: { message_id?: string } } | undefined> {
  const { chatId: targetChatId, threadId } = parseFeishuChatId(chatId)
  if (threadId && typeof sender.im.message.reply === 'function') {
    if (!threadId.startsWith('omt_')) {
      try {
        const replyResult = await sender.im.message.reply({
          path: { message_id: threadId },
          data: { msg_type: msgType, content, reply_in_thread: true },
        }) as { code?: number | string; data?: { message_id?: string } } | undefined
        if (!isRejectedCode(replyResult?.code)) return replyResult
        if (isThrottleCode(replyResult?.code)) return replyResult
        log?.(`话题回复被拒 (code=${replyResult?.code})，安全回退群消息`)
      } catch (error) {
        if (throttledResponse(error)) throw error
        log?.(`话题回复网络或调用异常: ${error instanceof Error ? error.message : String(error)}`)
        throw error
      }
    } else {
      log?.(`收到非消息 ID 话题标识 (${threadId})，安全回退群消息`)
    }
  }
  return sender.im.message.create({
    params: { receive_id_type: 'chat_id' },
    data: { receive_id: targetChatId, msg_type: msgType, content },
  }) as Promise<{ code?: number | string; data?: { message_id?: string } } | undefined>
```

</details>

#### 缺口

- 原生和折叠卡的实际平台可见性未实测
  **影响**：关闭过程展示较易控制调试范围
  **进一步探讨**：用测试租户验证由开始到关闭、拒绝降级和实际可见位置

<a id="research-q05"></a>

<a id="detail-section-15"></a>

### Q05 · 断线补送何时复用文本，何时需要人工查任务？

**研究主题**：功能与机制、工程质量与复用、效果与总成本、缺陷与关键质疑

#### 完整回答

Telegram 轮询在进入处理前前移并可持久保存游标，重启可能跳过未交主机的输入。对已进入主机且活跃的回合，新版在发往平台前持久保存最终正文的片段，恢复优先读已存正文、缺失再查会话历史。在途送达结果不明时标 unknown 并需显式处理，明确未送达的故障保留 ready 自动机会。重试重发原文本而不重跑任务，但用户二次操作或平台未知送达仍可能重复看到消息。对任务完成和文本到达应分别核对。

#### 证据与依据

**依据 1 · 源码核查**：[src/engine/deferred-delivery.ts:130-147](https://github.com/MichengAI/dsh-im-connect/blob/68bc7421ee987a10c0fbf61841a7548acf520dae/src/engine/deferred-delivery.ts#L130-L147)

同一回合的最终正文保存至待发记录。

<details>
<summary>查看原文（18行）</summary>

```text
  /** Save authoritative reply text before platform I/O, independent of later history availability. */
  preserveText(sessionId: string, turn: number | undefined, text: string): void {
    if (!Number.isSafeInteger(turn) || !text) return
    if (text.length > 1_000_000) return
    for (const entry of this.entries) {
      if (entry.sessionId !== sessionId || entry.turn !== turn || !this.active.has(entry.id)
        || ['blocked', 'expired', 'rejected', 'sent'].includes(entry.status)) continue
      const current = entry.text ? entry.text.split('\n\n') : []
      if (!current.includes(text)) current.push(text)
      const accumulated = current.join('\n\n')
      if (accumulated.length > 1_000_000) continue
      this.patch(entry.id, { text: accumulated, parts: undefined })
    }
  }
  liveStart(sessionId: string, turn: number): string[] {
    const ids = this.entries.filter(e => e.sessionId === sessionId && e.turn === turn && this.active.has(e.id) && !['blocked', 'expired'].includes(e.status)).map(e => e.id)
    for (const id of ids) this.patch(id, { status: 'unknown' })
    return ids
```

</details>

**依据 2 · 源码核查**：[src/engine/deferred-delivery.ts:180-218](https://github.com/MichengAI/dsh-im-connect/blob/68bc7421ee987a10c0fbf61841a7548acf520dae/src/engine/deferred-delivery.ts#L180-L218)

明确送达策略、历史回读及进度。

<details>
<summary>查看原文（39行）</summary>

```text
      const originalStatus = entry.status
      const pausedRetry = explicit && ['unknown', 'blocked'].includes(originalStatus)
      if (!pausedRetry && !['waiting', 'ready'].includes(entry.status)) return
      if (Date.now() - entry.createdAt > 7 * 86400_000) { this.patch(id, { status: 'expired' }); return }
      if (!valid(entry)) { this.patch(id, { status: 'blocked' }); return }
      if (!entry.text) {
        let result: { text: string; turn?: number } | undefined
        try { result = await read({ ...entry }) }
        catch (error) { if (explicit) return 'unavailable'; throw error }
        if (!result) return explicit ? 'missing' : undefined
        if (entry.status !== originalStatus) return
        this.patch(id, { text: result.text, turn: result.turn ?? entry.turn, status: 'ready' })
      }
      if (!valid(entry)) { this.patch(id, { status: 'blocked' }); return }
      const duplicate = this.entries.find(e => e.id !== id && e.sessionId === entry.sessionId && e.turn !== undefined && e.turn === entry.turn && ['sent', 'unknown', 'sending'].includes(e.status))
      if (duplicate && !explicit) {
        this.patch(id, {
          status: duplicate.status === 'sent' ? 'sent' : 'unknown',
          ...(duplicate.status === 'sent' ? { text: undefined, parts: undefined } : {}),
        })
        return
      }
      if (!entry.parts) this.patch(id, { parts: chunks(entry.text!) })
      const parts = entry.parts!
      if (!parts.length) { this.patch(id, { status: 'sent', text: undefined, parts: undefined }); return }
      for (let index = entry.offset; index < parts.length; index++) {
        if (!valid(entry)) { this.patch(id, { status: 'blocked' }); return }
        this.patch(id, { status: 'sending' })
        try { await send(entry, parts[index]!) }
        catch (error) {
          // 只有适配器明确确认请求未提交时才保留自动恢复资格。
          this.patch(id, { status: error instanceof DeliveryUnavailable || error instanceof DeliveryRejected ? 'ready' : 'unknown' })
          return
        }
        const blocked = (entry.status as string) === 'blocked'
        this.patch(id, {
          offset: index + 1,
          status: blocked ? 'blocked' : index + 1 === parts.length ? 'sent' : 'ready',
          ...(index + 1 === parts.length ? { text: undefined, parts: undefined } : {}),
```

</details>

**依据 3 · 源码核查**：[src/channels/telegram.ts:618-628](https://github.com/MichengAI/dsh-im-connect/blob/68bc7421ee987a10c0fbf61841a7548acf520dae/src/channels/telegram.ts#L618-L628)

输入游标先于脚本处理。

<details>
<summary>查看原文（11行）</summary>

```text
        for (const update of updates) {
          if (stopped) break
          // Telegram offset 是 at-most-once 取舍：先确认游标可避免崩溃重启后重复驱动 agent，代价是极端情况下丢一条未完成消息。
          offset = update.update_id + 1
          if (persist) cursorFile.write({ offset })
          if (update.callback_query) {
            const callback = update.callback_query
            await api('answerCallbackQuery', { callback_query_id: callback.id }).catch(() => log('[telegram] 按钮回执失败'))
            if (callback.data && callback.message) await handler?.({
              chatId: telegramChatId(callback.message.chat.id, callback.message.message_thread_id),
              userId: String(callback.from.id),
```

</details>

**依据 4 · 源码核查**：[src/engine/gateway.ts:1272-1280](https://github.com/MichengAI/dsh-im-connect/blob/68bc7421ee987a10c0fbf61841a7548acf520dae/src/engine/gateway.ts#L1272-L1280)

实际发文链写下正文供恢复。

```text
        && binding && channel && !this.router.isMuted(id)) {
        const content = event.data?.message?.content
        // Tool-call narration is not an authoritative final body to replay after a crash.
        const text = Array.isArray(content) && content.some(part => part?.type === 'tool-call')
          ? undefined : assistantText(content, channel.skipInterimText)
        if (text) this.deferred.preserveText(id, turn, text)
      }
      if (!skip) await this.processSessionEvent(session, event, outcome, trackedEnd)
    }
```

#### 缺口

- 平台断线行为、旧文件回收和非文本交付未测
  **影响**：没有真实端到端一次传输保证
  **进一步探讨**：在隔离渠道核对拒绝、未知回包和恢复后原会话内容

<a id="research-q06"></a>

<a id="detail-section-16"></a>

### Q06 · 如何在可控宿主试用，并衡量接入负担？

**研究主题**：依赖、兼容与流程、效果与总成本、采用判断、新假设与验证

#### 完整回答

当前包声明 Node ^22.19 或至少 24，DSH 低门槛已经是 0.2.2-rc.1，排除 0.3 预发布边界。设置 API required 路由优先依赖宿主已准入 peer；无 peer 时用旧接口或 connection.admit，认证服务无则 503，而 admit 抛错被代码吞掉，随后仍继续写请求校验。作者注释把该行为建立在外层 WebServer 已保护的前提上，本轮没有验证宿主是否实际提供此保护。账号代理、话题策略等变化可以重启运行中的连接，反复调整有停收和维护成本。先在测试账号执行一个纯文本只读任务，关闭群处理和过程展示，回 Web 对照原会话。可假设并验证把统一的会话绑定、身份和权限版本推送给交互审批与送达记录后，能降低错配但不会显著增加回退 Web 次数。退出清理账号和检查本地投递记录，时间与金额无测量。

#### 证据与依据

**依据 1 · 源码核查**：[package.json:68-77](https://github.com/MichengAI/dsh-im-connect/blob/68bc7421ee987a10c0fbf61841a7548acf520dae/package.json#L68-L77)

当前宿主和 Node 声明。

<details>
<summary>查看原文（10行）</summary>

```text
    "test": "npm run build && node --test tests/*.test.mjs",
    "prepublishOnly": "npm test"
  },
  "license": "Apache-2.0",
  "engines": {
    "node": "^22.19.0 || >=24.0.0",
    "dsh": ">=0.2.2-rc.1 <0.3.0-0"
  },
  "dependencies": {
    "@larksuiteoapi/node-sdk": "^1.36.0",
```

</details>

**依据 2 · 源码核查**：[src/manager.ts:998-1034](https://github.com/MichengAI/dsh-im-connect/blob/68bc7421ee987a10c0fbf61841a7548acf520dae/src/manager.ts#L998-L1034)

挂载认证、缺服务失败、admit 异常和写请求验证。

<details>
<summary>查看原文（37行）</summary>

```text
    const basePath = '/api/michengai/dsh-im-connect'
    const dispose = webServer.register({
      kind: 'prefix',
      path: basePath,
      auth: 'required',
      handler: async (req, res, peer?: any) => {
        try {
          // 动态读取活动服务，并保留 requestRejection 的 this 绑定；兼容 0.2.3+ 的 connection.admit 模式。
          let rejection: 401 | 403 | undefined
          if (!peer) {
            const connection = (typeof ctx.get === 'function' ? ctx.get('connection') : undefined) as {
              requestRejection?: (request: { headers: typeof req.headers }) => 401 | 403 | undefined
              admit?: (request: { headers: typeof req.headers }) => { rejection?: 401 | 403; peer?: any } | undefined
            } | undefined
            if (!connection || (typeof connection.requestRejection !== 'function' && typeof connection.admit !== 'function')) {
              send(res, 503, { ok: false, error: '宿主认证服务尚未就绪或版本不支持；请稍后重试或升级宿主。 / Retry or upgrade DSH to enable authenticated management.' })
              return
            }
            if (typeof connection.requestRejection === 'function') {
              rejection = connection.requestRejection(req)
            } else if (typeof connection.admit === 'function') {
              try {
                const admission = connection.admit(req)
                if (admission && typeof admission === 'object' && 'rejection' in admission) {
                  rejection = admission.rejection as 401 | 403
                }
              } catch {
                // 如果 connection.admit 抛出内部子服务注入异常，在有 WebServer 保护下不阻断
              }
            }
          }
          if (rejection !== undefined) {
            send(res, rejection, { ok: false, error: rejection === 401 ? '请先登录 DSH / Sign in to DSH first' : '宿主拒绝此 Host 或跨站请求 / Host or cross-site request forbidden' })
            return
          }
          const requestError = validateApiMutation(req)
          if (requestError) { send(res, requestError.status, { ok: false, error: requestError.error }); return }
```

</details>

**依据 3 · 源码核查**：[src/manager.ts:1220-1228](https://github.com/MichengAI/dsh-im-connect/blob/68bc7421ee987a10c0fbf61841a7548acf520dae/src/manager.ts#L1220-L1228)

新的话题配置仅适用于指定渠道。

```text
      const hasMentionTopicReplySetting = (platform === 'feishu' || platform === 'lark') && Object.hasOwn(input, 'mentionTopicReply')
      let mentionTopicReplyChanged = false
      if (hasMentionTopicReplySetting) {
        const previous = state.config?.mentionTopicReply === 'true'
        const requested = input.mentionTopicReply === true || input.mentionTopicReply === 'true'
        mentionTopicReplyChanged = requested !== previous
        const config = { ...(state.config ?? {}) }
        if (requested) config.mentionTopicReply = 'true'
        else delete config.mentionTopicReply
```

**依据 4 · 源码核查**：[src/manager.ts:1256-1264](https://github.com/MichengAI/dsh-im-connect/blob/68bc7421ee987a10c0fbf61841a7548acf520dae/src/manager.ts#L1256-L1264)

特定渠道设置变化可能重启。

```text
        if (nextWsUrl) config.wsUrl = nextWsUrl
        else delete config.wsUrl
        state.config = config
      }
      this.flush()
      if (reloadSessions) await this.engine.reloadChannel(accountId, { resetSessions })
      if ((proxyChanged || mentionPolicyChanged || threadSessionsChanged || mentionTopicReplyChanged || skipInterimTextChanged || wecomWsUrlChanged) && this.running.has(accountId)) await this.startOne(accountId)
      return { ok: true, account: this.accountView(accountId, state) }
    })
```

#### 缺口

- 真实账号频率、兼容性及停收时间未知
  **影响**：不能确认生产部署收益
  **进一步探讨**：测试账号单用户、只读、无群，再核对会话、晚服务和退出残留

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)
