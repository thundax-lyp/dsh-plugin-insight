# DSH OneBot QQ

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)

源码版本：[a6ab55b](https://github.com/mario841859784/dsh-onebot/tree/a6ab55b1102ecd633240e857b28426e21d34069c)

<!-- BEGIN META -->
[![GitHub ★ 24](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=24&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/mario841859784/dsh-onebot) [![npm 30d 58,483](https://img.shields.io/static/v1?label=npm+30d&message=58%2C483&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-onebot-qq) [![最新发布 2026-11-28](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-28&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-onebot-qq)
<!-- END META -->

> **功能**：把获准的 QQ 私聊或群聊连接到 DSH 会话，并把回复发回对应频道。

> **亮点**：减少手工搬运，同一 QQ 对话可有连续模型回合及返回路径，见 [Q01](#research-q01)。

> **主要限制**：默认群聊策略、媒体网络和中间消息范围需拿实际 profile 核对。停用与撤回历史消息须分别处理，见 [Q02](#research-q02)、[Q03](#research-q03)。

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
  - [Q01 · 什么 QQ 任务适合观察消息桥？](#detail-section-11)
  - [Q02 · 默认防护怎样区分管理员、成员和群？](#detail-section-12)
  - [Q03 · 外发和断线可能留下什么？](#detail-section-13)
  - [Q04 · 怎样评估一次往返与退出？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：已运营 QQ 测试账号的管理员，在私聊核对一条无敏任务的转入、回复和断线恢复。

人员在 DSH 与 QQ 之间手工传达经过审批的回复。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 | 
 | --- | --- | --- | 
 | 会话 | 连接 QQ 与 DSH | 入站角色和配置 | 
 | 发送 | 模型回复外发 | 私聊或群场景分别验证 | 
 | 退出 | 停止桥接和传输 | 历史消息独立管理 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 | 
 | --- | --- | --- | --- | 
 | 兼容 DSH、OneBot 协议端与专用测试账号 | 基础 | 建传输与 DSH 回合 | 无法真实收发 | 
 | 独立工作区及明确授权名单 | 试用 | 限制资料和对话 | 连接不得进入真实工作群 | 
 | 媒体和历史配置 | 按需 | 控制出入数据或记录 | 需独立核验 | 

#### 启动步骤

 | 步骤 | 执行者与动作 | 成功判据或失败处理 | 
 | --- | --- | --- | 
 | 准备 | 由管理员核对隔离账户及私聊 | 群聊和记录范围明确 | 
 | 收发 | 用无敏内容完成一次往返 | 一条接收、一条已批准回复 | 
 | 停止 | 停止连接并核对双方历史 | 确认无继续投递 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 | 
 | --- | --- | --- | --- | 
 | 首次 | OneBot、DSH 与专用账号 | 对齐配置及权限 | 平台兼容未知 | 
 | 持续 | 模型请求、传输和本地状态 | 审核外发、异常及日志 | 用量未知 | 
 | 退出 | 可改回人工 | 核查队列和历史 | 发到 QQ 后的留存不随连接撤销 | 

#### 效果

 | 效果项 | 当前证据支持 | 尚不能确定 | 
 | --- | --- | --- | 
 | 私聊闭环 | 入站筛选、宿主会话与回传 | 真实账号结果 | 
 | 群聊 | 有单独群级筛选和成员权限 | 细权限范围 | 
 | 恢复 | 重连重发、过期丢弃 | 是否重复和实际延迟 |

> **思考**：默认群聊策略、媒体网络和中间消息范围需拿实际 profile 核对。停用与撤回历史消息须分别处理，见 [Q02](#research-q02)、[Q03](#research-q03)。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：减少手工搬运，同一 QQ 对话可有连续模型回合及返回路径，见 [Q01](#research-q01)。

按入站策略、会话角色与外发回执分别处理，便于定位错误权限或队列。

<a id="detail-section-5"></a>

### 1.4 主要限制

默认群聊策略、媒体网络和中间消息范围需拿实际 profile 核对。停用与撤回历史消息须分别处理，见 [Q02](#research-q02)、[Q03](#research-q03)。

<a id="detail-section-6"></a>

### 1.5 使用建议

先观察独立测试私聊如何收发。[Q04](#research-q04) 未确认权限及退出前继续人工。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

已核查固定挂载、入站、会话工具、外发重试、默认值与停止。未接通任何账号或外部服务。

- 已检查：作者 README、包清单、源码路径 cordis.patch.yml、package.json、src/bridge.ts、src/chat.ts、src/connection.ts、src/inbound.ts、src/index.ts、src/interim.ts、src/outbound.ts 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：源码检查固定插件，限受控私聊、策略、媒体边界与停止。
- 下一步：获授权的隔离个人会话核对一次收发、不允许行为及关闭。

**分析版本**

- **仓库**：[mario841859784/dsh-onebot](https://github.com/mario841859784/dsh-onebot)
- **版本号**：0.11.2（[固定提交 a6ab55b](https://github.com/mario841859784/dsh-onebot/tree/a6ab55b1102ecd633240e857b28426e21d34069c)）
- **版本日期**：2026-11-28（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

对照人工私聊转发的正确性，并逐项核对不同权限和断线的时间、回执及重复，见 [Q04](#research-q04)。

获授权的隔离个人会话核对一次收发、不允许行为及关闭。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 21 | 4576 | — | — | 130651 |
| .js | source | 45 | 18306 | 13646 | 4746 | — |
| .mjs | source | 3 | 828 | 674 | 124 | — |
| .ts | source | 45 | 20838 | 14127 | 5760 | — |
| .ts | test | 66 | 23753 | 19934 | 2522 | — |
| .mjs | test | 1 | 83 | 72 | 5 | — |
| .md | test | 1 | 143 | — | — | 3145 |

</details>

**活跃度**

Issue 活跃度数据暂未获取（查询日期：2026-12-02），可前往 [GitHub Issues](https://github.com/mario841859784/dsh-onebot/issues) 查看。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：内部维护者能否用受控 QQ 私聊检查 DSH 消息闭环，同时证明来源、外发和退出？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 什么 QQ 任务适合观察消息桥？

**研究主题**：场景与需求、贡献与相对优势

#### 完整回答

明确授权的个人测试账号可尝试把一条无敏 DSH 状态通知走到指定私聊。入站先去重、排除自发及未授权消息，随后较宽或较窄的会话规则分别作用。被激活的 QQ 代理作用域另有频道提示和工具，比人工转述更有连续上下文。同一账号和真实许可仍需核对。

#### 证据与依据

**依据 1 · 源码核查**：[cordis.patch.yml:27-32](https://github.com/mario841859784/dsh-onebot/blob/a6ab55b1102ecd633240e857b28426e21d34069c/cordis.patch.yml#L27-L32)

主入口及设置桥。

```text
- insert:
  - id: dsh-onebot
    name: 'dsh-onebot-qq'
    # config: { mode: reverse, host: 127.0.0.1, port: 8643, ... }
  - id: onebot-settings-remote
    name: 'dsh-onebot-qq/settings-remote'
```

**依据 2 · 源码核查**：[src/inbound.ts:316-337](https://github.com/mario841859784/dsh-onebot/blob/a6ab55b1102ecd633240e857b28426e21d34069c/src/inbound.ts#L316-L337)

入站去重和权限过滤。

<details>
<summary>查看原文（22行）</summary>

```text
  async processInbound(inbound: NormalizedInbound): Promise<void> {
    if (this.duplicated(inbound)) return
    const { kind, userId, groupId, chatId } = inbound
    if (this.ctx.config.ignoreSelf && this.ctx.selfId() !== '' && userId === this.ctx.selfId()) {
      // pipeline-hooks.md #5: this drop used to be fully silent.
      this.ctx.log('debug', '机器人自己的消息已忽略: ' + chatId)
      currentTrace()?.emit('self', { ok: false, reason: TRACE_REASONS.inboundSelf })
      return
    }
    const policy = this.ctx.policy
    if (kind === 'private') {
      if (!dmAllowed(userId, policy)) {
        this.ctx.log('debug', 'ignoring DM from non-allowed user ' + userId)
        currentTrace()?.emit('whitelist', { ok: false, reason: TRACE_REASONS.inboundDmBlocked })
        return
      }
    } else {
      if (!groupAllowed(groupId, policy)) {
        this.ctx.log('debug', 'ignoring group message from non-allowed group ' + groupId)
        currentTrace()?.emit('whitelist', { ok: false, reason: TRACE_REASONS.inboundGroupBlocked })
        return
      }
```

</details>

**依据 3 · 源码核查**：[src/bridge.ts:1779-1800](https://github.com/mario841859784/dsh-onebot/blob/a6ab55b1102ecd633240e857b28426e21d34069c/src/bridge.ts#L1779-L1800)

频道专属提示和工具注册。

<details>
<summary>查看原文（22行）</summary>

```text
  private installChannelScope(agentCtx: Context, chatId: ChatId): void {
    // T4 (PR port 提示词文件/记忆文件)：按 chat 类型组装附加设定（dm/group
    // 提示词文件）与记忆文本（只喂私聊），注入平台提示词段。
    const { extra, memoryText } = this.prompts.build(chatId, this.deps.config)
    agentCtx.systemPrompt.section({
      name: 'channel:dsh-onebot',
      order: 90,
      text: buildPlatformPrompt(
        this.deps.config.restrictedMemberPrefix,
        extra,
        memoryText,
        // 权限分档 A2 (#59): 成员档位工具权限档决定「·成员」段文案。
        this.deps.config.permissions?.memberTools ?? 'none',
        this.deps.config.promptStyle ?? 'tag',
      ),
    })
    registerTools(agentCtx, this, this.deps.connection, {
      maxImageBytes: this.deps.config.maxImageBytes,
      maxVoiceBytes: this.deps.config.maxVoiceBytes,
      maxFileBytes: this.deps.config.maxFileBytes,
      promptStyle: this.deps.config.promptStyle ?? 'tag',
    }, (level, message) => this.deps.log(level, message))
```

</details>

#### 缺口

- 真实账号和传输未运行
  **影响**：无法证明兼容或成功送达
  **进一步探讨**：获批准账号做无敏测试

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 默认防护怎样区分管理员、成员和群？

**研究主题**：功能与机制、工程质量与复用、缺陷与关键质疑

#### 完整回答

私聊默认策略名称为 open，实现仍只接管理员或明确全开；群默认策略 open 则在群级条件允许全部群，触发条件另判断。QQ 会话的执行档位取决于当前轮角色与 memberTools，默认非管理档为 none，不能据此推断宿主其它工具完全关闭。默认媒体下载允许私有网络地址以兼容本机协议端，入站本地引用另有根目录配置。各层保护必须按实际 profile 验收。

#### 证据与依据

**依据 1 · 源码核查**：[src/index.ts:399-412](https://github.com/mario841859784/dsh-onebot/blob/a6ab55b1102ecd633240e857b28426e21d34069c/src/index.ts#L399-L412)

入站默认值。

<details>
<summary>查看原文（14行）</summary>

```text
  dmPolicy: z.union([z.const('open'), z.const('allowlist'), z.const('disabled')]).default('open')
    .description('私聊策略：open=仅管理员；allowlist=仅 allowFrom；disabled=拒绝所有私聊'),
  groupPolicy: z.union([z.const('open'), z.const('allowlist'), z.const('disabled')]).default('open')
    .description('群聊策略：open=所有群；allowlist=仅 groupAllowFrom；disabled=拒绝所有群'),
  allowFrom: z.array(z.string()).default([])
    .description('dmPolicy=allowlist 时允许私聊的 QQ 号'),
  groupAllowFrom: z.array(z.string()).default([])
    .description('groupPolicy=allowlist 时允许的群号'),
  adminUsers: z.array(z.string()).default([])
    .description('管理员 QQ 号（也可用环境变量 ONEBOT_ALLOWED_USERS 逗号分隔指定）'),
  allowAllUsers: z.boolean().default(false)
    .description('放行所有用户（仅开发用；也可用 ONEBOT_ALLOW_ALL_USERS=true）'),
  ignoreSelf: z.boolean().default(true)
    .description('忽略机器人自己发出的消息（防自循环）'),
```

</details>

**依据 2 · 源码核查**：[src/chat.ts:96-112](https://github.com/mario841859784/dsh-onebot/blob/a6ab55b1102ecd633240e857b28426e21d34069c/src/chat.ts#L96-L112)

两种策略实际分支。

<details>
<summary>查看原文（17行）</summary>

```text
export function dmAllowed(userId: string, policy: AccessPolicyConfig): boolean {
  if (policy.dmPolicy === 'disabled') return false
  if (policy.dmPolicy === 'allowlist') return policy.allowFrom.includes(userId)
  return policy.allowAllUsers || policy.adminUsers.includes(userId)
}

/**
 * Whether a group-chat message is allowed by group policy.
 * @param groupId - group QQ number.
 * @param policy - resolved policy.
 * @returns allowed or not.
 */
export function groupAllowed(groupId: string, policy: AccessPolicyConfig): boolean {
  if (policy.groupPolicy === 'disabled') return false
  if (policy.groupPolicy === 'allowlist') return policy.groupAllowFrom.includes(groupId)
  return true
}
```

</details>

**依据 3 · 源码核查**：[src/bridge.ts:667-687](https://github.com/mario841859784/dsh-onebot/blob/a6ab55b1102ecd633240e857b28426e21d34069c/src/bridge.ts#L667-L687)

回合角色与工具档位。

<details>
<summary>查看原文（21行）</summary>

```text
  canEditFiles(sessionId: string): boolean {
    const chatId = this.bySession.get(sessionId)
    if (chatId === undefined) return true
    return this.chats.get(chatId)?.activeTurnRole === 'admin'
  }

  /**
   * 权限分档 A2（工具硬防线）：one tool-call's permission tier. Reuses the
   * M1-A2 turn-level role (frozen at turn/start, fail-closed member); a caller
   * with no QQ session mapping (Web/other channels) is outside the tier
   * semantics and gets 'all' (A1 scoping); admin turns always get 'all'.
   * Member turns get the configured permissions.memberTools tier, absent
   * config fails closed to 'none' (members blocked).
   */
  memberToolTier(sessionId: string | undefined): 'none' | 'send' | 'all' {
    const configured = this.deps.config.permissions?.memberTools ?? 'none'
    if (configured === 'all') return 'all'
    const chatId = sessionId !== undefined ? this.bySession.get(sessionId) : undefined
    if (sessionId === undefined || chatId === undefined) return 'all'
    return this.chats.get(chatId)?.activeTurnRole === 'admin' ? 'all' : configured
  }
```

</details>

**依据 4 · 源码核查**：[src/index.ts:523-528](https://github.com/mario841859784/dsh-onebot/blob/a6ab55b1102ecd633240e857b28426e21d34069c/src/index.ts#L523-L528)

媒体防御与默认策略。

```text
  allowPrivateHosts: z.boolean().default(true)
    .description('下载 SSRF 防护逃生门：true（默认）=允许解析到私网/环回/链路本地地址的下载目标（NapCat 文件服务器或反代部署在本机/内网的场景）；false=拒绝私网/环回/链路本地目标（协议仅 http/https、重定向逐跳复检仍生效）'),
  fileRefRoots: z.array(z.string()).default([])
    .description('允许复制的 file:// 源根目录列表；空数组（默认）拒绝所有入站 file:// ref；路径按 realpath 校验，必须在这些根目录内'),
  allowCidrs: z.array(z.string()).default([])
    .description('可选 CIDR 白名单（IPv4/IPv6，如 100.64.0.0/10、fd7a:115c:a1e0::/48）：只放行这些私网段，其他私网/环回仍拒绝；空数组保持原行为'),
```

#### 缺口

- 真实部署协议身份与工作区权限未知
  **影响**：当前仅观察
  **进一步探讨**：核对所有配置所允许的角色与数据

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 外发和断线可能留下什么？

**研究主题**：缺陷与关键质疑、依赖、兼容与流程

#### 完整回答

中间消息默认开启，撤回开关在 schema 默认关闭，不能把说明中可能自动撤回当成实际保护。断线时保留部分最终回复，重连按队列发送，超时条目丢弃。日志或录制是独立状态。消息一旦外发仍需按 QQ 端机制管理，不能以停插件或失败回执推断从未发出。

#### 证据与依据

**依据 1 · 源码核查**：[src/index.ts:415-419](https://github.com/mario841859784/dsh-onebot/blob/a6ab55b1102ecd633240e857b28426e21d34069c/src/index.ts#L415-L419)

中间消息和撤回默认值。

```text
  interimMessages: z.boolean().default(true)
    .description('是否把模型每步（含工具调用之间的中间回复）的文本立即发出；false 则只发最终回复。true 时：中间消息实时可见、每条在 interimRecallMs 后自动单独撤回、回合结束先发一张整轮 t2i 小结卡再发最终回复'),
  interimRecallMs: z.number().default(90_000)
    .description('中间消息各自发送完成后多久自动单独撤回（毫秒；QQ 撤回时限约 2 分钟，建议 ≤110000）'),
  interimRecall: z.boolean().default(false)
```

**依据 2 · 源码核查**：[src/interim.ts:353-373](https://github.com/mario841859784/dsh-onebot/blob/a6ab55b1102ecd633240e857b28426e21d34069c/src/interim.ts#L353-L373)

中间消息定时撤回依实际开关。

<details>
<summary>查看原文（21行）</summary>

```text
   * auto-recall timers (skipped when the interimRecall degrade switch is
   * false): the messages are on screen. */
  private completeInterim(chatId: ChatId, chat: InterimChat, entry: { id: string; text: string; sentAt: number }, ids: string[]): void {
    const sentAt = Date.now()
    const index = chat.loopBuffer.indexOf(entry)
    if (index >= 0) {
      chat.loopBuffer.splice(index, 1, ...ids.map((id, i) => ({ id, text: i === 0 ? entry.text : '', sentAt })))
    }
    const delay = this.ctx.config.interimRecallMs ?? 90_000
    if (this.ctx.config.interimRecall ?? true) {
      for (const id of ids) {
        const timer = setTimeout(() => this.revokeInterim(chatId, chat, id), delay)
        chat.recallTimers.set(id, timer)
      }
    }
  }

  /** Send failure: drop the placeholder so the cycle never summarizes or
   * recalls a message that never reached QQ (the pre-rewrite code simply
   * never pushed an entry on failure). */
  private dropInterim(chat: InterimChat, entry: { id: string; text: string; sentAt: number }): void {
```

</details>

**依据 3 · 源码核查**：[src/outbound.ts:712-737](https://github.com/mario841859784/dsh-onebot/blob/a6ab55b1102ecd633240e857b28426e21d34069c/src/outbound.ts#L712-L737)

断线队列过期和重新提交。

<details>
<summary>查看原文（26行）</summary>

```text
  /** Resend parked final replies oldest-first after a reconnect (M1-B6).
   * Per-chat send chains keep the order; a send that hits a fresh
   * disconnection re-queues itself via the queuable gate. Expired entries
   * (TTL) are dropped. Never runs while stopping. Wired from the bridge's
   * onStatus(true) handler (bridge.start). */
  drainPendingSends(): void {
    if (this.ctx.isStopping()) return
    const now = this.now()
    const batch: Array<{ chatId: ChatId; text: string }> = []
    for (const [chatId, queue] of this.pendingSends) {
      this.pendingSends.delete(chatId)
      for (const item of queue) {
        if (now - item.sentAt < PENDING_SEND_TTL_MS) {
          batch.push({ chatId, text: item.text })
        } else {
          // pipeline-hooks.md #25: the TTL drop used to be silent.
          this.ctx.log('debug', '排队回复超过 5 分钟未送达，已丢弃: ' + chatId)
          this.ctx.trace?.(chatId, { stage: 'queue', ok: false, reason: TRACE_REASONS.queueTtlExpired })
        }
      }
    }
    for (const { chatId, text } of batch) {
      void this.sendToChat(chatId, text, { queuable: true }).catch((error: unknown) => {
        this.ctx.log('warn', 'queued resend failed: ' + describeError(error))
        this.ctx.trace?.(chatId, { stage: 'queue', ok: false, reason: '排队回复补发失败: ' + describeError(error) })
      })
```

</details>

**依据 4 · 源码核查**：[src/index.ts:664-674](https://github.com/mario841859784/dsh-onebot/blob/a6ab55b1102ecd633240e857b28426e21d34069c/src/index.ts#L664-L674)

追踪和记录条件。

<details>
<summary>查看原文（11行）</summary>

```text
  // W1: the trace sink exists only when explicitly enabled — default off
  // means no sink, no traceIds, no jsonl, zero behavior difference.
  const traceSink = config.traceEnabled
    ? new TraceSink({ dir: mediaDir, level: config.traceLevel, log: (level, message) => log(level, message) })
    : undefined
  // W1/T5: the inbound recorder exists only when recordInbound is on (pure
  // bypass: its own writer, failures only warn); the inject channel only
  // when injectEnabled is on (DEBUG-ONLY) — both absent by default.
  const recorder = config.recordInbound
    ? new InboundRecorder({ dir: mediaDir, redact: config.inboxRedact, log: (level, message) => log(level, message) })
    : undefined
```

</details>

#### 缺口

- 消息保留及重发语义未经运行
  **影响**：有可能重复或留下外部副本
  **进一步探讨**：用授权的合成消息核对最终数量

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 怎样评估一次往返与退出？

**研究主题**：效果与总成本、采用判断、新假设与验证

#### 完整回答

准备独立账号和工作区，限制会话授权范围及外发，只用一条合成文字。跟人工转发比延迟、审核时间和是否重复，测试停止后无新回复。挂载会顺序启动桥和传输，失败或卸载时会执行各自停止；本地历史、已发消息和连接端状态要分别核对。缺实际权限或停用信息时保持人工。

#### 证据与依据

**依据 1 · 源码核查**：[package.json:51-59](https://github.com/mario841859784/dsh-onebot/blob/a6ab55b1102ecd633240e857b28426e21d34069c/package.json#L51-L59)

Node 与 DSH bundle。

```text
    "node": ">=22"
  },
  "dsh": {
    "bundle": {
      "patch": "./cordis.patch.yml"
    },
    "client": {
      "platform": "web"
    }
```

**依据 2 · 源码核查**：[src/index.ts:880-900](https://github.com/mario841859784/dsh-onebot/blob/a6ab55b1102ecd633240e857b28426e21d34069c/src/index.ts#L880-L900)

启动及清理。

<details>
<summary>查看原文（21行）</summary>

```text
    try {
      await bridge.start()
      await connection.start()
      await injectChannel?.start()
    } catch (error) {
      // #37: an async-effect rejection is swallowed by cordis (task?.catch —
      // no log, fiber stays active). Surface the failure and unwind the
      // already-started chain (same order as the disposer) before rethrowing.
      log('error', 'dsh-onebot 启动失败: ' + describeError(error))
      await injectChannel?.stop()
      await bridge.stop()
      await connection.stop()
      throw error
    }
    console.log('[dsh-onebot] mounted' + mountDetails)
    // QQ 平台说明与 qq_* 工具现按会话 agent 注入（见 ChatBridge.installChannelScope）
    return async () => {
      await injectChannel?.stop()
      await bridge.stop()
      await connection.stop()
    }
```

</details>

**依据 3 · 源码核查**：[src/connection.ts:231-254](https://github.com/mario841859784/dsh-onebot/blob/a6ab55b1102ecd633240e857b28426e21d34069c/src/connection.ts#L231-L254)

停止重连与恢复计时器。

<details>
<summary>查看原文（24行）</summary>

```text
  /** Stop the transport: close sockets, cancel reconnects, fail pending calls. */
  async stop(): Promise<void> {
    this.stopping = true
    // Cancel a pending reconnect dial: a stale timer firing into the next
    // start() would open a second (ghost) connection.
    if (this.reconnectTimer !== undefined) {
      clearTimeout(this.reconnectTimer)
      this.reconnectTimer = undefined
    }
    this.reconnectPromise = undefined
    // W2-①: cancel a pending EADDRINUSE bind retry (stop() is the only exit
    // of that loop, so it must be able to kill it).
    if (this.reverseRetryTimer !== undefined) {
      clearTimeout(this.reverseRetryTimer)
      this.reverseRetryTimer = undefined
    }
    this.reverseRetryAttempts = 0
    // W2-④: cancel a pending self-heal dial the same way.
    if (this.selfHealTimer !== undefined) {
      clearTimeout(this.selfHealTimer)
      this.selfHealTimer = undefined
    }
    this.selfHealing = false
    this.selfHealTimes = []
```

</details>

#### 缺口

- 未测实际重连、清退与服务费用
  **影响**：只观察
  **进一步探讨**：核对允许、拒绝和退出三类记录

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)
