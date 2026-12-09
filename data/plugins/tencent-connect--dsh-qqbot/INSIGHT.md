# dsh-qqbot

[返回分类](../../views/categories/OFFICE-OPERATIONS.md) · [返回首页](../../../README.md)

源码版本：[2ff091c](https://github.com/tencent-connect/dsh-qqbot/tree/2ff091ccda0fef6467b184ccc0998768d461182b)

<!-- BEGIN META -->
[![GitHub ★ 653](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=653&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/tencent-connect/dsh-qqbot) [![npm 30d 32,986](https://img.shields.io/static/v1?label=npm+30d&message=32%2C986&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@tencent-connect/dsh-qqbot) [![最新发布 2026-12-07](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-07&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@tencent-connect/dsh-qqbot)
<!-- END META -->

> **功能**：在 QQ 私聊和群聊中使用 DeepSeek Harness，支持会话续聊、轮次处理、问题交互及机器人绑定设置。

> **亮点**：[Q01](#research-q01) QQ 回复与宿主工作流连到同一会话和明确的来源目标。[Q03](#research-q03) 人机提问可在 Web 或 QQ 完成，连接状态连接 SDK 和统一设置席位。

> **主要限制**：[Q02](#research-q02) 私聊、群聊和命令的默认开放需要在实际 profile 核对。[Q01](#research-q01) 主动消息许可、发送目标和缓冲归属不同于连接状态，不能以在线判断实际回复。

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
  - [Q01 · QQ 入站、桌面续聊和回复分别归哪个回合？](#detail-section-11)
  - [Q02 · 哪些人能接入、下命令或改变设置？](#detail-section-12)
  - [Q03 · 两面提问、图片、文件和连接状态如何处理？](#detail-section-13)
  - [Q04 · 怎样判断值得试用，遇到什么情况退出？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：已有 DSH 的维护者希望在实际 QQ 私聊续问本机会话，保留回复对象和工作范围，能够从宿主发现连接或授权问题。

原生 DSH 界面可直接操作 Agent，转到 QQ 需手工转发。前版固定源码已含会话桥接和独立访问模式，本版核对连接状态、视觉、发送目录、配置修订冲突和实际投递边界。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| QQ 会话桥 | 接收私聊或群聊并按回合发送回复 | 访问、平台权限与宿主状态分别约束 |
| 提问与审批 | 从已绑定会话与用户交互 | 双端提问竞答，审批独立校验 |
| 机器人管理 | 设置凭据、名单、工作区及观察连接状态 | 宿主 Connection 提供认证边界 |
| 受控媒体 | 可选视觉与发送文件 | 需模型或允许目录，内容应经用户授权 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| QQ Bot 账号、授权及平台连接 | 必需 | 接入和回复消息 | 机器人不能工作 |
| 受支持的 DSH 宿主 | 必需 | 运行会话和绑定配置 | 原生 DSH 或经验证组合 |
| 独立 profile 和足够窄的会话名单 | 试用必需 | 限制来往数据范围 | 暂缓绑定 |
| 主动消息权限 | 桌面续聊转 QQ 时需要 | 推送外部回合 | 不应期待收到推送 |
| 视觉模型 | 可选 | 处理图像 | 保留纯文本试用 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 核接入 | 在独立 profile 绑定测试机器人，核对名单和宿主身份 | 授权范围内单一私聊可用 |
| 对照 | 只发两条受控纯文本提示，检查顺序、回合和回复 | 错归属、未授权回送时停止 |
| 退出 | 有问题时解绑定并确认环境凭据和生效配置 | 恢复原生 DSH |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次 | QQ 应用与宿主资源 | 核对账号、平台权限和名单 | 开通费用及耗时未知 |
| 持续 | DSH 模型、网络与可选媒体资源 | 处理转发、回复归属和连接异常 | 费用、等待、上下文大小未测 |
| 失败恢复与退出 | 会话或凭据记录可能保留 | 解绑并核对热更新和环境凭据 | 真实删除或保留边界待试验 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| QQ 续问 | 受控会话接入和回合投递 | 真实收件和延迟 |
| 跨端提问 | 两端竞争及取消待答 | 宿主和 QQ 真正同步收束 |
| 运行视图 | SDK 状态和共享轮询 | 实际断线诊断准确性 |

> **思考**：[Q02](#research-q02) 私聊、群聊和命令的默认开放需要在实际 profile 核对。[Q01](#research-q01) 主动消息许可、发送目标和缓冲归属不同于连接状态，不能以在线判断实际回复。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01) QQ 回复与宿主工作流连到同一会话和明确的来源目标。[Q03](#research-q03) 人机提问可在 Web 或 QQ 完成，连接状态连接 SDK 和统一设置席位。

状态直接读取 SDK，浏览器席位共享轮询与快照。普通配置与凭据 API 责任分开，名单修订冲突显式返回；运行时消息来源不能由面板在线状态替代。

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q02](#research-q02) 私聊、群聊和命令的默认开放需要在实际 profile 核对。[Q01](#research-q01) 主动消息许可、发送目标和缓冲归属不同于连接状态，不能以在线判断实际回复。

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q04](#research-q04) 先在单一私聊对照两条无敏感内容，不开启工具、附件或新的发送范围。确定身份、回复和账户解绑，异常时回原生 DSH。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

已核固定源码、宿主路由、权限和失败边界。实际桌面或 QQ 部署未测试。

- 已检查：作者 README、包清单、源码路径 package.json、README.md、CHANGELOG.md、cordis.patch.yml、src/index.ts、src/client/index.ts、src/transport/inbound.ts、src/gateway/middleware-setup.ts、src/session/session-manager.ts、src/transport/turn-origin.ts、src/transport/turn-tracker.ts、src/config.ts、src/runtime/account-service.ts、src/rpc-carrier.ts、src/runtime/config-routes.ts、src/features/question-channel.ts、src/features/approval-channel.ts、src/media/send-media.ts、src/gateway/connection-status.ts、src/client/store.ts 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：0.5.6 固定宿主、权限、配对、媒体、双端提问和连接链。以正式旧版 bf36bf96202eea7825784b5757de7328f3a81f47 报告与内嵌源码对照。
- 下一步：仅源码检查，没有安装、绑定或发送实际消息。发包、配置保存、平台和真实宿主兼容待验证。

**分析版本**

- **仓库**：[tencent-connect/dsh-qqbot](https://github.com/tencent-connect/dsh-qqbot)
- **版本号**：0.5.6（[固定提交 2ff091c](https://github.com/tencent-connect/dsh-qqbot/tree/2ff091ccda0fef6467b184ccc0998768d461182b)）
- **版本日期**：2026-12-07（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q04](#research-q04) 有承接关系的两条授权输入若在处理中插入，可能缩短等待但增加归属歧义。用排队和插话的同条件对照测回复绑定、漏答和等待。

仅源码检查，没有安装、绑定或发送实际消息。发包、配置保存、平台和真实宿主兼容待验证。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 4 | 920 | — | — | 12222 |
| .js | source | 95 | 11580 | 9561 | 2052 | — |
| .ts | test | 60 | 9801 | 8206 | 404 | — |
| .ts | source | 115 | 14234 | 10230 | 2756 | — |

</details>

**活跃度**

[![Issue 未关闭 20](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=20&color=737b86&logo=github)](https://github.com/tencent-connect/dsh-qqbot/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 12](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=12&color=737b86&logo=github)](https://github.com/tencent-connect/dsh-qqbot/issues?q=is%3Aissue+created%3A2026-11-09T02%3A26%3A15.955Z..2026-12-09T02%3A26%3A15.955Z) [![近30天关闭 19](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=19&color=737b86&logo=github)](https://github.com/tencent-connect/dsh-qqbot/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-09T02%3A26%3A15.955Z..2026-12-09T02%3A26%3A15.955Z)



统计日期：2026-12-09。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：从 QQ 发起并通过同一 DSH 会话继续工作时，哪些来源、权限和运行条件决定能正确交付给目标？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · QQ 入站、桌面续聊和回复分别归哪个回合？

**研究主题**：场景与需求、功能与机制、贡献与相对优势

#### 完整回答

已有 DSH 自用机器人的维护者想在 QQ 内继续试问，不必回到桌面复制原上下文。插件以私聊发送人或群标识建立会话地址，保留当次 QQ 消息 ID，并解析同一个 DSH Agent。已归档会话先返回提示，释放旧写句柄的窗口内等待或有限重试，仍被占用时回复稍后再试。消息失败通知去重，QQ 用户没有看到第二次提示不意味着恢复。

普通输入默认为按同一来源串行排队。在插话模式且 agent 正运行时用 steer 交给宿主下一步边界，其他情况经 followup 新开任务；插话送到宿主也不能当作模型已经采用。插件把由 QQ 进入的稳定消息 ID 单独登记，输出追踪读取会话和回合事件。QQ 回合沿用被动回复目标，桌面输入按外部回合规则主动推送，默认外部仅允许私聊。宿主自己发起的服务回合作为另一来源，可能主动推送；平台是否允许另由 QQ 决定。一次回合中混入 QQ 入站可改变当前判定，已有输出缓冲仍可能沿用创建时目标。不能从插件状态在线推断客户端实际收到或回复归属完全正确。

#### 证据与依据

**依据 1 · 源码核查**：[src/transport/inbound.ts:120-154](https://github.com/tencent-connect/dsh-qqbot/blob/2ff091ccda0fef6467b184ccc0998768d461182b/src/transport/inbound.ts#L120-L154)

按私聊或群及原消息绑定回复地址和会话；失败反馈受去重。

<details>
<summary>查看原文（35行）</summary>

```text
  const scope: ChatScope = msg.kind === 'group' ? 'group' : 'c2c';
  const peerId = scope === 'group' ? (msg.groupOpenid ?? msg.senderId) : msg.senderId;

  const replyTarget: ReplyTarget = {
    scope,
    targetId: peerId,
    msgId: msg.messageId,
  };

  // ── 组装 agentBody（下载结果经 mwState.downloadedFiles 提供） ──
  const agentBody = assembleAgentBody(msg, mwState, scope, logger);

  if (!agentBody) return;

  logger.info(`Processing: scope=${scope} peerId=${peerId} body="${agentBody.slice(0, 200)}"`);

  // ── 获取或创建会话 ──
  let record;
  try {
    record = await manager.getOrCreate(scope, peerId, msg.senderId, replyTarget);
  } catch (err) {
    logger.error(`ERROR creating session: ${err instanceof Error ? err.message : String(err)}`);
    // 同一会话同一种原因连续失败时只提示一次：用户刚收到过同样的说明，
    // 再刷几条只会淹没有效信息（日志仍然逐条记录）。
    const kind = classifySessionError(err);
    if (!manager.shouldNotifyFailure(scope, peerId, kind)) {
      logger.info(`failure notice suppressed (repeated ${kind}): key=${scope}:${peerId}`);
      return;
    }
    // 兜底回复：会话创建失败时告知用户，避免静默无响应
    try {
      await bot.sendMarkdown(replyTarget, sessionFailureReply(err));
    } catch (sendErr) {
      logger.error(`fallback reply failed: ${sendErr instanceof Error ? sendErr.message : String(sendErr)}`);
    }
```

</details>

**依据 2 · 源码核查**：[src/transport/inbound.ts:158-185](https://github.com/tencent-connect/dsh-qqbot/blob/2ff091ccda0fef6467b184ccc0998768d461182b/src/transport/inbound.ts#L158-L185)

登记消息 ID，运行中可转为 steer，其他由 followup 接收。

<details>
<summary>查看原文（28行）</summary>

```text
  // ── 构建 UserMessage → followup / steer ──
  const content: ContentBlock[] = [{ type: 'text' as const, text: agentBody }];

  const message = createUserMessage({
    content,
    source: { kind: 'user' as const },
  });

  // 按宿主保证跨边界不变的 Message.id 登记 QQ 入站，出站据此认领回合归属
  //（不在 source 上写非契约字段，也不在 SessionRecord 上抢标记）。
  inputs.register(String(message.id));

  // 插话模式且任务运行中 → steer 补充到当前任务；否则 followup 开新任务
  const interject = config.messageHandlingMode === 'interrupt' && record.agent.status === 'running';

  // 群消息计入上下文后清空历史缓存（避免下次 @ 时重复组包）
  if (scope === 'group') {
    clearGroupHistory(config.appId, msg.groupOpenid ?? msg.senderId);
  }

  if (interject) {
    record.agent.steer(message);
    logger.info(`→ steer sent: key=${scope}:${peerId}`);
    return; // fire-and-forget：宿主在下一步边界消费
  }

  record.agent.followup(message);
  logger.info(`→ followup sent: key=${scope}:${peerId}`);
```

</details>

**依据 3 · 源码核查**：[src/gateway/middleware-setup.ts:122-129](https://github.com/tencent-connect/dsh-qqbot/blob/2ff091ccda0fef6467b184ccc0998768d461182b/src/gateway/middleware-setup.ts#L122-L129)

待答问题先处理；排队和插话走不同中间件。

```text
  // 8.5. 待答问题截获（在 concurrencyGuard 之前，答案消息不排队直接作答）
  bot.use(questionAnswer(manager));

  // 9. 消息处理方式：排队（同 peer 串行 + 忙时缓冲合并）／插话（不串行直通）
  //    斜杠命令与待答问题在上方，不受影响。插话模式不挂守卫，消息直接抵达
  //    handleInbound 后由 agent.steer() 补充到当前任务。
  const handling = createMessageHandlingMiddleware(config);
  if (handling) bot.use(handling);
```

**依据 4 · 源码核查**：[src/session/session-manager.ts:549-569](https://github.com/tencent-connect/dsh-qqbot/blob/2ff091ccda0fef6467b184ccc0998768d461182b/src/session/session-manager.ts#L549-L569)

旧句柄释放、归档检查及已有会话目标更新。

<details>
<summary>查看原文（21行）</summary>

```text
    const key = this.sessionKey(scope, peerId);

    // 上一代会话还在释放写句柄时先等它结束：`dispose()` 先注销 agent、后释放
    // 句柄，这中间的窗口里 resume 会撞 "already owned by an active write handle"。
    const disposing = this.disposing.get(key);
    if (disposing !== undefined) {
      await this.waitAtMost(disposing, DISPOSAL_WAIT_MAX_MS, `session release (key=${key})`);
    }

    const existing = this.sessions.get(key);

    // 归档会话不会跑任何 model step：宿主的 archived-session-gate 在
    // `agent/pre-step` 直接拒绝，turn 以 `blocked` 收场，且本轮消息被丢弃。
    // 结果就是用户侧"发了没回应"（本轮没有 assistant/message，也没有 user/message
    // 可归属）。投递前先判一次，让入站层能给出可操作提示。
    this.assertSessionNotArchived(existing?.sessionId ?? this.currentSessionId(key));

    if (existing) {
      existing.replyTarget = replyTarget;
      existing.lastActivity = Date.now();
      return existing;
```

</details>

**依据 5 · 源码核查**：[src/session/session-manager.ts:688-705](https://github.com/tencent-connect/dsh-qqbot/blob/2ff091ccda0fef6467b184ccc0998768d461182b/src/session/session-manager.ts#L688-L705)

活跃写句柄导致有限重试和忙错误。

<details>
<summary>查看原文（18行）</summary>

```text
  private async resumeWithOwnershipRetry(
    options: Parameters<DshAgentRegistry['resume']>[0],
  ): Promise<DshAgentHandle> {
    for (let attempt = 0; ; attempt += 1) {
      try {
        return await this.agents.resume(options);
      } catch (err) {
        if (!isSessionOwnedError(err)) throw err;
        const delay = RESUME_OWNERSHIP_RETRY_DELAYS_MS[attempt];
        if (delay === undefined) {
          this.logger.warn(`resume still blocked by an active write handle after retries: sessionId=${String(options.resumeSessionId)}`);
          throw new SessionBusyError(String(options.resumeSessionId), { cause: err });
        }
        this.logger.warn(
          `resume blocked by an active write handle, retrying in ${delay}ms `
          + `(attempt ${attempt + 1}/${RESUME_OWNERSHIP_RETRY_DELAYS_MS.length}): ${errorText(err)}`,
        );
        await new Promise((resolve) => setTimeout(resolve, delay));
```

</details>

**依据 6 · 源码核查**：[src/transport/turn-origin.ts:35-67](https://github.com/tencent-connect/dsh-qqbot/blob/2ff091ccda0fef6467b184ccc0998768d461182b/src/transport/turn-origin.ts#L35-L67)

按稳定消息和来源区分 QQ、桌面和宿主回合。

<details>
<summary>查看原文（33行）</summary>

```text
/**
 * 按这一条消息自己的 source 归类。
 * `qqOwned` 只在这条消息的 id 是本插件入站登记过的时候为真。
 */
export function classifyTurnInput(source: TurnInputSource | undefined, qqOwned: boolean): MessageOrigin {
  if (source?.form === 'notice') return 'internal';
  if (source?.kind !== undefined && INTERNAL_KINDS.has(source.kind)) return 'internal';
  if (source?.kind !== 'user') return 'internal';
  return qqOwned ? 'qq' : 'external';
}

/** 把一条消息记进当前回合。internal 不抢归属；qq 可以改判已经记成 external 的回合。 */
export function noteTurnInput(state: TurnDeliveryState, origin: MessageOrigin): void {
  if (origin === 'qq') {
    state.origin = 'qq';
    return;
  }
  if (origin === 'external') {
    if (state.origin !== 'qq') state.origin = 'external';
    return;
  }
  state.sawInternal = true;
}

/**
 * 本回合怎么发到 QQ。
 * 尚无任何输入时保持被动：这是 QQ 入站回合在第一条 user/message 之前的既有路径。
 */
export function deliveryMode(state: TurnDeliveryState): DeliveryMode {
  if (state.origin === 'qq') return 'passive';
  if (state.origin === 'external') return 'proactive';
  if (state.sawInternal) return 'proactive';
  return 'passive';
```

</details>

**依据 7 · 源码核查**：[src/transport/turn-tracker.ts:137-148](https://github.com/tencent-connect/dsh-qqbot/blob/2ff091ccda0fef6467b184ccc0998768d461182b/src/transport/turn-tracker.ts#L137-L148)

决定主动与被动发送，并按配置拒绝部分外部输入。

<details>
<summary>查看原文（12行）</summary>

```text
  public planFor(sessionId: string): DeliveryPlan | undefined {
    const base = this.addressOf(sessionId);
    if (base === undefined) return undefined;
    const tracked = this.turns.get(sessionId);
    if (tracked === undefined || deliveryMode(tracked.state) === 'passive') {
      return { target: base, proactive: false };
    }
    if (tracked.state.origin === 'external' && !this.allowsExternal(base)) return undefined;
    return {
      target: { scope: base.scope, targetId: base.targetId, forceProactive: true },
      proactive: true,
    };
```

</details>

**依据 8 · 源码核查**：[src/config.ts:199-204](https://github.com/tencent-connect/dsh-qqbot/blob/2ff091ccda0fef6467b184ccc0998768d461182b/src/config.ts#L199-L204)

默认外部私聊主动推送及服务回合范围说明。

```text
  proactiveDelivery: Schema.object({
    externalTurns: Schema.union(['off', 'c2c', 'all']).default('c2c')
      .description('非 QQ 输入（如桌面续聊）的回合是否推送到 QQ：off=不推送，c2c=仅私聊，all=私聊和群聊'),
  }).default({
    externalTurns: 'c2c',
  }).description('主动推送策略（定时任务等服务回合始终推送）'),
```

**依据 9 · 源码核查**：[src/transport/turn-origin.ts:1-11](https://github.com/tencent-connect/dsh-qqbot/blob/2ff091ccda0fef6467b184ccc0998768d461182b/src/transport/turn-origin.ts#L1-L11)

代码文档明确已创建缓冲仍可能保留原目标。

<details>
<summary>查看原文（11行）</summary>

```text
/**
 * 回合来源。对齐 dsh-im 的 turn 归属：一条 user/message 只说明它自己。
 *
 * - qq：本插件入站的 user 消息。回复沿用被动窗口。
 * - external：读者在别的界面输入。kind 仍是 user，但消息 id 不是本插件登记的。
 * - internal：宿主自己发起的一条消息，例如 schedule、已回答的提问、notice，
 *   或每轮注入的上下文。它不锁定回合。整轮都没有读者输入时，才按服务回合主动推到 QQ。
 *
 * 已知边界：一个 external 回合中途插入 QQ 入站时会改判为被动，但本回合已创建的
 * 出站缓冲仍按创建时的主动目标发送（目标在缓冲创建时拍下，回合内不改）。
 */
```

</details>

#### 缺口

- 未在真实 QQ 测过排队、插话及桌面切换时的回合收件
  **影响**：无法确认提示、缓冲目标链与服务主动权限真实匹配
  **进一步探讨**：用自有测试机器人与无敏感内容，记录两个私聊回合的来源、等待、回复绑定及收到结果

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 哪些人能接入、下命令或改变设置？

**研究主题**：缺陷与关键质疑、工程质量与复用、依赖、兼容与流程

#### 完整回答

当前 schema 的私聊、群和斜杠命令各自默认开放；群还受要求提及的配置及中间件限流。绑定完成后的真实配置可能不同，因此应检查生效值。普通消息先查会话接入名单，命令按发送人看独立的命令模式和名单。群历史缓冲在提及门控之前，获准群里的非提及消息也可能进入待用背景。配对邀请走专门入会流程，有对话用途和有效性约束，接入明确关闭时不允许认领。移除成员会先持久化撤销约束，避免用旧邀请重新加入。接入授权、命令权限与浏览器登录授权是三个边界。

已绑定界面经宿主 Connection 共享通道写配置，插件收窄来报请求的字段、结构和版本。常规配置接口拒绝凭据字段；帐号改变时拒绝旧页面提交，接入名单更新要求基准修订匹配，冲突提示重新读取。视觉及文件发送对象按允许的子集校验并与当前生效值合并，保留面板之外的配置。插件不独立实现用户认证与来源防护，实际隔离以宿主为准。加载旧配置、启动、绑定或热更新通路都需分别实际核对，不能只以保存成功作为认证及生效证明。

#### 证据与依据

**依据 1 · 源码核查**：[src/config.ts:126-133](https://github.com/tencent-connect/dsh-qqbot/blob/2ff091ccda0fef6467b184ccc0998768d461182b/src/config.ts#L126-L133)

三个独立的接入及命令开关默认开放。

```text
/** 访问控制子 Schema（独立导出：config 路由的服务端校验复用） */
export const AccessControlSchema: Schema<AccessControlConfig> = Schema.object({
  c2cMode: Schema.union(['open', 'allowlist', 'disabled']).default('open').description('C2C访问模式（默认开放）'),
  commandMode: Schema.union(['open', 'allowlist', 'disabled']).default('open').description('斜杠命令模式（所有人／白名单／关闭）'),
  c2cAllow: Schema.array(Schema.string()).default([]).description('C2C白名单（QQ OpenID）'),
  groupMode: Schema.union(['open', 'allowlist', 'disabled']).default('open').description('群聊访问模式（默认开放：群自带进群门槛 + @bot 触发）'),
  groupAllow: Schema.array(Schema.string()).default([]).description('群聊白名单（群 OpenID）'),
});
```

**依据 2 · 源码核查**：[src/gateway/middleware-setup.ts:70-95](https://github.com/tencent-connect/dsh-qqbot/blob/2ff091ccda0fef6467b184ccc0998768d461182b/src/gateway/middleware-setup.ts#L70-L95)

来源控制、群历史缓冲与提及门控顺序。

<details>
<summary>查看原文（26行）</summary>

```text
  // 3. 访问控制（空名单 = 拒绝所有人，fail-closed）
  bot.use((ctx, next) => {
    const access = manager.accountAccess?.currentAccess() ?? config.access;
    return accessPolicy({
      c2c: { mode: access.c2cMode, allow: access.c2cAllow },
      group: { mode: access.groupMode, allow: access.groupAllow },
      onBlock: (_ctx, reason) => { if (config.debug) logger.debug('Access blocked: ' + reason); },
    })(ctx, next);
  });

  // 4. 群历史缓冲 — 放在门控之前，确保所有消息（含未 @bot）都计入上下文
  //    store 走共享单例（getHistoryStore），groupKey 带 appId 前缀，供回复后清空
  bot.use(historyBuffer({
    limit: config.historyLimit,
    store: getHistoryStore(),
    recordOnSkip: true,
    groupKey: (ctx) => {
      const gid = ctx.message.groupOpenid;
      if (ctx.message.kind !== 'group' || !gid) return undefined;
      return historyGroupKey(config.appId, gid);
    },
  }));

  // 5. 群聊 @bot 门控
  bot.use(mention);

```

</details>

**依据 3 · 源码核查**：[src/runtime/account-service.ts:97-103](https://github.com/tencent-connect/dsh-qqbot/blob/2ff091ccda0fef6467b184ccc0998768d461182b/src/runtime/account-service.ts#L97-L103)

认领按场景且不会穿透明确关闭的接入。

```text
      return { ok: false, message: purpose === 'allow-group'
        ? '请在目标群聊中 @机器人发送此配对码；配对码仍然有效。'
        : '请在私聊中发送此配对码；配对码仍然有效。' };
    }
    const access = this.currentAccess();
    if ((scope === 'group' ? access.groupMode : access.c2cMode) === 'disabled') {
      return { ok: false, message: '此类 QQ 对话的接入已关闭，无法认领配对码。' };
```

**依据 4 · 源码核查**：[src/runtime/account-service.ts:119-131](https://github.com/tencent-connect/dsh-qqbot/blob/2ff091ccda0fef6467b184ccc0998768d461182b/src/runtime/account-service.ts#L119-L131)

核对撤销状态、既有成员与持久化结果。

<details>
<summary>查看原文（13行）</summary>

```text
  private claimMember(code: string, purpose: PairPurpose, actor: Omit<ClaimedMember, 'claimedAt'>): { ok: boolean; message: string } {
    if (this.pairing.isRevoked(code, actor.openid)) return { ok: false, message: '该身份已被移出白名单，请使用新的配对码。' };
    const status = this.pairStatus();
    const members = purpose === 'owner' ? status.owners : purpose === 'allow-group' ? status.allowGroup : status.allowC2c;
    const existing = members.find(member => member.openid === actor.openid);
    if (this.pairing.claimResult(code, actor.openid) && !existing) return { ok: false, message: '该身份已被移出白名单，请使用新的配对码。' };
    if (existing) {
      this.pairing.recordResult(code, { ...existing, state: 'existing' });
      return { ok: true, message: `✅ ${existing.nickname || '该身份'}已在白名单中，无需重复添加。` };
    }
    const applied = this.applyMember(purpose, actor.openid, actor.nickname, actor.scene, actor.sceneName);
    if (applied.ok) this.pairing.recordResult(code, { ...applied.member, state: 'added' });
    return { ok: applied.ok, message: applied.message };
```

</details>

**依据 5 · 源码核查**：[src/runtime/account-service.ts:176-182](https://github.com/tencent-connect/dsh-qqbot/blob/2ff091ccda0fef6467b184ccc0998768d461182b/src/runtime/account-service.ts#L176-L182)

先持久记录撤销边界再删名单。

```text
  /** Web：撤销一个已认领身份（超管 / 白名单）。 */
  revokePair(openid: string, purpose: PairPurpose): { ok: boolean; message: string } {
    // Persist the fence first: a failed fence must not report a successful removal.
    this.pairing.revokeIdentity(purpose, openid);
    if (purpose === 'owner') { this.store.revokeOwner(openid); return { ok: true, message: '已从命令白名单移除' }; }
    const persisted = this.updateMembership(purpose, list => list.filter(id => id !== openid));
    return { ok: persisted, message: persisted ? '已从白名单移除' : '写入失败，请手动移除' };
```

**依据 6 · 源码核查**：[src/runtime/account-service.ts:205-212](https://github.com/tencent-connect/dsh-qqbot/blob/2ff091ccda0fef6467b184ccc0998768d461182b/src/runtime/account-service.ts#L205-L212)

命令基于独立模式与发送者属主状态。

```text
  currentAccess() {
    return readProfileAccess(this.config.access, getProfileDir() ?? undefined, this.config.appId);
  }
  commandAccessError(actor?: string): string | undefined {
    const mode = this.currentAccess().commandMode;
    return commandAccessError(mode, actor, mode === 'allowlist' && this.isOwner(actor));
  }
  isOwner(actor?: string): boolean { return !!actor && this.store.ownerIds().includes(actor); }
```

**依据 7 · 源码核查**：[src/rpc-carrier.ts:70-92](https://github.com/tencent-connect/dsh-qqbot/blob/2ff091ccda0fef6467b184ccc0998768d461182b/src/rpc-carrier.ts#L70-L92)

接入宿主管理路由并检查请求结构。

<details>
<summary>查看原文（23行）</summary>

```text
export function registerPluginRpc(ctx: Context, endpoint: string, handler: RpcMethodHandler): { dispose(): Promise<void> } {
  return ctx.inject(['connection'], (scoped: Context) => {
    const registry = (scoped as unknown as { connection?: { fetch?: { register?: unknown } } }).connection?.fetch;
    if (typeof registry?.register !== 'function') return;
    const connection = registry as ConnectionFetchLike['fetch'];
    let disposed = false;
    const stop = connection.register({
      path: `/api/${endpoint}`,
      methods: ['POST'],
      requestBody: 'buffered',
      fetch: async (request: Request): Promise<Response> => {
        if (request.method !== 'POST') return new Response('method not allowed', { status: 405 });
        const contentType = request.headers.get('content-type')?.split(';', 1)[0]?.trim().toLowerCase();
        if (contentType !== 'application/json') {
          return new Response('content type must be application/json', { status: 415 });
        }
        let message: unknown;
        try {
          message = await request.json();
        } catch {
          return new Response('body is not JSON', { status: 400 });
        }
        const call = parseEnvelope(message, endpoint);
```

</details>

**依据 8 · 源码核查**：[src/runtime/config-routes.ts:236-275](https://github.com/tencent-connect/dsh-qqbot/blob/2ff091ccda0fef6467b184ccc0998768d461182b/src/runtime/config-routes.ts#L236-L275)

拒绝域外字段及凭据并检查帐号变化或版本冲突。

<details>
<summary>查看原文（40行）</summary>

```text
  // 白名单与凭据字段拦截
  for (const key of Object.keys(payload)) {
    if (key !== 'accessRevision' && key !== 'expectedAppId' && !EDITABLE_CONFIG_KEYS.has(key)) {
      const reason = key === 'appId' || key === 'appSecret' ? '凭据请使用绑定/更换/解绑功能' : '不支持的字段';
      return rpcFailure('config/invalid', `${reason}: ${key}`);
    }
  }

  // 逐键 Schema 校验（非法值拒绝，返回首个错误）
  let validated: Record<string, unknown>;
  try {
    validated = Object.fromEntries(Object.entries(payload).filter(([key]) => key !== 'accessRevision' && key !== 'expectedAppId').map(([key, value]) => {
      const check = EDITABLE_CONFIG_SCHEMAS[key];
      if (check === undefined) throw new TypeError(`不支持的字段: ${key}`);
      return [key, check(value)];
    }));
  } catch (err) {
    return rpcFailure('config/invalid', err instanceof TypeError ? err.message : String(err));
  }

  // 嵌套对象：子集键覆盖到当前生效对象上，未在设置页暴露的手写项原样保留
  const current = options.currentConfig?.() ?? {};
  for (const key of NESTED_MERGE_KEYS) {
    if (validated[key] !== undefined) validated[key] = { ...(isRecord(current[key]) ? current[key] : {}), ...validated[key] };
  }

  let persisted: boolean;
  try {
    const profileDir = getProfileDir() ?? undefined;
    const expectedAppId = options.boundAppId?.() ?? (typeof current.appId === 'string' ? current.appId : undefined);
    const { revision, appId } = readProfileAccessSnapshot(current.access, profileDir, expectedAppId);
    if (payload.expectedAppId !== (appId.length === 0 ? null : appId)) {
      return rpcFailure(RPC_ERROR_CODES.accountChanged, 'QQ 账号已变化，请刷新配置后重试。');
    }
    if (validated.access !== undefined && payload.accessRevision !== revision) {
      return rpcFailure(RPC_ERROR_CODES.configConflict, new AccessConfigConflict().message);
    }
    persisted = options.onUpdateConfig === undefined
      ? updateProfileConfig(validated, profileDir, undefined,
        validated.access === undefined ? undefined : { revision, fallback: current.access, appId: expectedAppId })
```

</details>

#### 缺口

- 缺少真实宿主账号、来源边界和旧会话热更新的验收结果
  **影响**：不能断言外部用户、旧前端和重复配置都被正确拒绝
  **进一步探讨**：在独立本机 profile 以合成账号矩阵核对访问和再次加载后的配置

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 两面提问、图片、文件和连接状态如何处理？

**研究主题**：功能与机制、缺陷与关键质疑、工程质量与复用

#### 完整回答

绑定了 QQ 且回合允许投递时，问答钩子同时启动 QQ 和宿主原答复器。首先完成的结果用于继续回合，收尾丢弃 QQ 的待答；QQ 先答时借共享取消信号结束宿主端等待。若一端普通错误，按代码可等待另一端；某些声明为超时或取消的错误可直接结束。没有 QQ 目标时只走宿主。审批是单次规则，有待决卡片绑定和名单条件，不能用问题已经回答来推断审批已通过；群与私聊的按钮身份范围需用对应生产政策验证。

视觉理解是可选的模型调用，启用时配置需有效提供者及模型。附件文件发送默认允许媒体目录、工作区和显式追加根目录，路径检查用于防越界，却不替代为具体收件人核对数据内容。图像、工作区与额外根应保持窄权限。浏览器显示的连接状态直接取自 SDK，插件仅补原因与最近有效心跳延迟；各席位共享当前页面的轮询，隐藏时暂停，对短暂路由消失保留最近快照。状态只是连接观察，上传、主动回复、双端问题收束仍需单项核对。

#### 证据与依据

**依据 1 · 源码核查**：[src/features/question-channel.ts:328-356](https://github.com/tencent-connect/dsh-qqbot/blob/2ff091ccda0fef6467b184ccc0998768d461182b/src/features/question-channel.ts#L328-L356)

带目标才轮询两端；QQ 普通错误允许宿主继续。

<details>
<summary>查看原文（29行）</summary>

```text
    const sessionId = request?.agent?.id;
    const record = sessionId ? this.manager.findBySessionId(sessionId) : undefined;
    // 本回合按策略不投递到 QQ（如桌面发起的群会话回合）→ 委托宿主 answerer
    const target = record && sessionId ? this.resolveTarget(sessionId, record) : undefined;
    if (!record || !target) return next();

    const turnSignal = request.signal;
    if (turnSignal?.aborted) {
      throw new QuestionChannelError('ask_user_question was aborted before delivery', ASK_ABORTED);
    }

    const question = new AbortController();
    const forwardAbort = (): void => { question.abort(turnSignal?.reason); };
    turnSignal?.addEventListener('abort', forwardAbort, { once: true });
    request.signal = question.signal;

    const key = record.sessionKey;
    let imAvailable = true;
    let nativeError: unknown;
    const errorText = (err: unknown): string => (err instanceof Error ? err.message : String(err));
    const imPromise = this.askViaQQ(record, target, request).then(
      (value) => value,
      (err: unknown) => {
        if (err instanceof QuestionChannelError) throw err;
        imAvailable = false;
        if (nativeError !== undefined) throw nativeError;
        return new Promise<UserQuestionResult>(() => {});
      },
    );
```

</details>

**依据 2 · 源码核查**：[src/features/question-channel.ts:357-379](https://github.com/tencent-connect/dsh-qqbot/blob/2ff091ccda0fef6467b184ccc0998768d461182b/src/features/question-channel.ts#L357-L379)

两端竞争返回，并在结束时撤销旧待答。

<details>
<summary>查看原文（23行）</summary>

```text
    const native = Promise.resolve().then(() => next()).catch((err: unknown) => {
      nativeError = err;
      if (!imAvailable) throw err;
      const code = (err as { code?: string }).code;
      if (code !== 'NO_PROVIDER' && code !== 'ASK_ABORTED') {
        this.logger.warn(`im-qqbot: host question answerer failed, waiting for QQ answer: ${errorText(err)}`);
      }
      return new Promise<UserQuestionResult>(() => {});
    });

    let answeredByIm = false;
    try {
      return await Promise.race([
        native,
        imPromise.then((value) => { answeredByIm = true; return value; }),
      ]);
    } finally {
      this.dismissPending(key, 'another client answered this question');
      turnSignal?.removeEventListener('abort', forwardAbort);
      if (answeredByIm) {
        question.abort(new QuestionChannelError('the question was answered on QQ', ASK_ABORTED));
      }
    }
```

</details>

**依据 3 · 源码核查**：[src/features/approval-channel.ts:197-214](https://github.com/tencent-connect/dsh-qqbot/blob/2ff091ccda0fef6467b184ccc0998768d461182b/src/features/approval-channel.ts#L197-L214)

单次审批卡绑定并在白名单模式校验点击人。

<details>
<summary>查看原文（18行）</summary>

```text
    // nonce 必须匹配 pending：旧卡片/其它会话的卡片点击不 settle（#94-3）
    if (button.n !== entry.nonce) {
      this.logger.warn(`im-qqbot: approval button nonce mismatch: key=${record.sessionKey}`);
      return false;
    }

    // 白名单模式下审批只认名单内用户；点击者身份缺失同样拒绝（fail-closed，#94-3）
    const clicker = event.group_member_openid ?? event.user_openid;
    if (this.config.access.c2cMode === 'allowlist'
      && (!clicker || !this.config.access.c2cAllow.includes(clicker))) {
      this.logger.warn(`im-qqbot: approval button rejected (clicker not allowlisted): user=${clicker ?? '(missing)'} key=${record.sessionKey}`);
      return false;
    }

    this.pending.delete(record.sessionKey);
    this.removeAbort(entry);
    entry.resolve(button.d === 'allow' ? 'allowed-once' : 'rejected');
    return true;
```

</details>

**依据 4 · 源码核查**：[src/runtime/config-routes.ts:123-150](https://github.com/tencent-connect/dsh-qqbot/blob/2ff091ccda0fef6467b184ccc0998768d461182b/src/runtime/config-routes.ts#L123-L150)

启用视觉需要有效字段，文件根校验并限制配置。

<details>
<summary>查看原文（28行）</summary>

```text
 * vision 子集：enabled / provider / model。
 * 启用时必须同时给出 provider 与 model —— 否则 qqbot_describe_image 工具不会注册，
 * 用户却以为已经开启。
 */
function visionSchema(value: unknown): Record<string, unknown> {
  const vision = subsetSchema(value, 'vision', VISION_WIRE_KEYS);
  if (vision.enabled !== undefined) vision.enabled = booleanSchema(vision.enabled, 'vision.enabled');
  for (const key of ['provider', 'model'] as const) {
    if (vision[key] === undefined) continue;
    const text = stringSchema(`vision.${key}`)(vision[key]);
    vision[key] = (text as string).trim();
  }
  if (vision.enabled === true && ((vision.provider as string | undefined ?? '') === '' || (vision.model as string | undefined ?? '') === '')) {
    throw new TypeError('启用视觉理解需要先选择视觉模型（提供方/模型）');
  }
  return vision;
}

/** sendFile 子集：extraRoots。逐条按目录路径校验，去首尾空白、丢弃空行、去重 */
function sendFileSchema(value: unknown): Record<string, unknown> {
  const sendFile = subsetSchema(value, 'sendFile', SENDFILE_WIRE_KEYS);
  const roots = sendFile.extraRoots;
  if (roots === undefined) return sendFile;
  if (!Array.isArray(roots)) throw new TypeError('sendFile.extraRoots 必须是字符串数组');
  if (roots.length > MAX_EXTRA_ROOTS) throw new TypeError(`sendFile.extraRoots 最多 ${MAX_EXTRA_ROOTS} 条`);
  const extraRoots = [...new Set(roots.map((root) => pathSchema(root, 'sendFile.extraRoots')).filter((root) => root !== ''))];
  return { extraRoots };
}
```

</details>

**依据 5 · 源码核查**：[src/config.ts:175-198](https://github.com/tencent-connect/dsh-qqbot/blob/2ff091ccda0fef6467b184ccc0998768d461182b/src/config.ts#L175-L198)

视觉及发送目录的默认边界。

<details>
<summary>查看原文（24行）</summary>

```text
    defaultPrompt: Schema.string().default('Describe this image in detail.').description('默认描述 prompt'),
    maxBytes: Schema.number().default(10 * 1024 * 1024).description('图片字节上限'),
    maxTokens: Schema.number().default(1024).description('输出 token 上限'),
    timeoutMs: Schema.number().default(120000).description('视觉调用超时(ms)'),
  }).default({
    enabled: false,
    provider: '',
    model: '',
    defaultPrompt: 'Describe this image in detail.',
    maxBytes: 10 * 1024 * 1024,
    maxTokens: 1024,
    timeoutMs: 120000,
  }).description('视觉理解配置'),
  sendFile: Schema.object({
    restrictPaths: Schema.boolean().default(true).description('是否启用路径白名单（默认 true，仅允许 media + cwd + extraRoots）'),
    extraRoots: Schema.array(Schema.string()).default([]).description('额外允许访问的根目录'),
    sendPresentedFiles: Schema.boolean().default(true).description('是否将 present 声明的交付文件发送到当前会话'),
    maxFiles: Schema.number().default(4).description('单轮最多投递的交付文件数'),
  }).default({
    restrictPaths: true,
    extraRoots: [],
    sendPresentedFiles: true,
    maxFiles: 4,
  }).description('附件发送配置'),
```

</details>

**依据 6 · 源码核查**：[src/media/send-media.ts:59-80](https://github.com/tencent-connect/dsh-qqbot/blob/2ff091ccda0fef6467b184ccc0998768d461182b/src/media/send-media.ts#L59-L80)

按解析后的真实路径核对允许根。

<details>
<summary>查看原文（22行）</summary>

```text
 *
 * root 侧 realpath 解析符号链接；file 不存在时按最近存在祖先解析
 * （存在性由调用方 existsSync/stat 兜底，不应把「文件不存在」误报成
 * 「路径不允许」）；root 不存在则该 root 无效。
 */
export function isWithinRoot(filePath: string, root: string): boolean {
  let realRoot: string;
  try {
    realRoot = realpathSync(root);
  } catch {
    return false; // root 不可解析（不存在/坏链接）→ 该 root 无效
  }
  const rel = relative(realRoot, realishPath(filePath));
  return rel === '' || (!rel.startsWith('..') && !isAbsolute(rel));
}

/** 路径白名单校验：restrictPaths 关闭时放行任意路径，否则限定 media + cwd + extraRoots */
export function isPathAllowed(filePath: string, config: SendFileConfig, cwd: string): boolean {
  if (!config.restrictPaths) return true;
  const roots = [MEDIA_ROOT, cwd, ...config.extraRoots.map(resolveAllowedRoot)];
  return roots.some((root) => isWithinRoot(filePath, root));
}
```

</details>

**依据 7 · 源码核查**：[src/gateway/connection-status.ts:109-145](https://github.com/tencent-connect/dsh-qqbot/blob/2ff091ccda0fef6467b184ccc0998768d461182b/src/gateway/connection-status.ts#L109-L145)

读取 SDK 状态，剔除旧 ping 并附异常类别。

<details>
<summary>查看原文（37行）</summary>

```text
  return {
    get() {
      if (bot !== undefined) {
        // 直读兜底：订阅之前的迁移、或事件尚未送达时，以 SDK 现值为准
        enter(toWireState(bot.connectionState));
      }
      const ping = bot?.ping;
      const heartbeatAt = bot?.lastHeartbeatAt;
      // 只在本次连接收到过 ACK 时展示延迟（SDK 用 -1 表示没有，重连后还会沿用旧值）
      const pingIsFresh = heartbeatAt !== undefined && heartbeatAt !== staleHeartbeatAt && ping !== undefined && ping >= 0;
      return view.state === 'connected' && pingIsFresh ? { ...view, ping } : { ...view };
    },

    attach(instance) {
      bot = instance;
      instance.on('connection', (state) => { enter(toWireState(state)); });
      instance.on('error', (error: unknown) => {
        // 在线时的 error 是掉线前奏，由随后的 disconnected 计数；终态后不再重连，也不计
        if (view.state === 'connected' || view.state === 'disconnected') return;
        attempts += 1;
        failedAttemptAt = Date.now();
        // 运行中凭据失效（如 AppSecret 被重置）只有 error、没有 disconnected
        const message = error instanceof Error ? error.message : String(error);
        if (isInvalidCredentials(message)) credentialsRejected = true;
        view = {
          ...view,
          attempts,
          ...(credentialsRejected ? { reason: INVALID_CREDENTIALS_REASON, action: 'rebind' as const } : {}),
        };
      });
      instance.on('disconnected', (event) => {
        if (view.state === 'connected') return;
        if (!event.willReconnect) terminalReported = true;
        const followsError = failedAttemptAt !== 0 && Date.now() - failedAttemptAt < ERROR_CLOSE_WINDOW_MS;
        failedAttemptAt = 0;
        if (!followsError) attempts += 1;
        view = { ...view, attempts, reason: credentialsRejected ? view.reason : describeDisconnect(event.code, event.reason) };
```

</details>

**依据 8 · 源码核查**：[src/client/store.ts:93-120](https://github.com/tencent-connect/dsh-qqbot/blob/2ff091ccda0fef6467b184ccc0998768d461182b/src/client/store.ts#L93-L120)

状态分频、隐藏页面暂停及再次可见时刷新。

<details>
<summary>查看原文（28行）</summary>

```text
function intervalFor(state: BindStateWire | null | undefined): number {
  // 旧服务端不带 connection：按在线处理
  const connection = state?.phase === 'bound' ? state.connection?.state : undefined;
  const base = state?.phase === 'saving' ? SAVING_POLL_MS
    : state?.phase === 'bound'
      // 在线时降频；连接中/重连中/离线时快轮询，让状态点及时跟上
      ? (connection === undefined || connection === 'connected' ? BOUND_POLL_MS : CONNECTION_POLL_MS)
      : ACTIVE_POLL_MS;
  return Date.now() < urgentUntil ? Math.min(base, ACTIVE_POLL_MS) : base;
}

function schedule(ms: number): void {
  if (timer !== undefined) clearTimeout(timer);
  timer = setTimeout(() => { void tick(); }, ms);
}

function pageVisible(): boolean {
  return typeof document === 'undefined' || !document.hidden;
}

/** 页面重新可见时立即拉一次：隐藏期间不请求，快照可能已落后一个节拍 */
function onVisibilityChange(): void {
  if (!pageVisible() || listeners.size === 0 || running) return;
  if (timer !== undefined) {
    clearTimeout(timer);
    timer = undefined;
  }
  void tick();
```

</details>

**依据 9 · 源码核查**：[src/client/store.ts:172-220](https://github.com/tencent-connect/dsh-qqbot/blob/2ff091ccda0fef6467b184ccc0998768d461182b/src/client/store.ts#L172-L220)

共享在途状态、重载与退订取消。

<details>
<summary>查看原文（49行）</summary>

```text
    const request = new AbortController();
    controller = request;
    const body = await rpcCall<BindStateWire>(BIND_RPC_ENDPOINT, BIND_METHODS.state, {}, 10_000, request.signal);
    if (!alive()) return;
    sawRoute = true;
    publish(body, false, null);
    schedule(intervalFor(body));
    return;
  } catch (cause) {
    if (alive()) {
      const message = cause instanceof Error ? cause.message : '无法获取绑定状态';
      // gone 双语义：从未拿到过端点 = 插件未启用（终态）；
      // 曾经拿到过 = HMR 重载窗口期，保留最后快照等待恢复
      const routeMissing = cause instanceof RpcError && cause.gone;
      publish(snapshot.state, snapshot.gone || (!sawRoute && routeMissing), message);
    }
  } finally {
    controller = undefined;
    running = false;
    // 在飞期间被 recheck/start 取代：接力启动新轮询链（否则链会断）
    if (restartAfterFlight && listeners.size > 0) {
      restartAfterFlight = false;
      void tick();
      return;
    }
  }
  if (alive()) schedule(RETRY_POLL_MS);
}

function startPoller(): void {
  sawRoute = false;
  urgentUntil = 0;
  restartAfterFlight = false;
  // 上一轮请求仍在飞：等它落地后由 finally 接力，避免双计时器
  if (running) {
    restartAfterFlight = true;
    return;
  }
  void tick();
}

function stopPoller(): void {
  generation += 1;
  if (timer !== undefined) {
    clearTimeout(timer);
    timer = undefined;
  }
  // 取消在途请求：否则下一次挂载的首读要等它落地（挂起时最长 10s）
  controller?.abort();
```

</details>

#### 缺口

- 无同版本双端同时点击、视觉发送、文件回复和短断线回归
  **影响**：无法确认实际插件生命周期中的消息收敛或远端数据覆盖
  **进一步探讨**：用合成问题、空白图像和无敏感文件独立验证每个入口，记录两端最终卡片及平台返回

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 怎样判断值得试用，遇到什么情况退出？

**研究主题**：效果与总成本、新假设与验证、采用判断

#### 完整回答

已有自有机器人、独立 DSH 配置和明确允许人员的维护者可以先用私聊文本试用。确认私聊和命令名单、群策略、平台状态和数据范围，在发送内容不含工具、附件或需宿主权限的动作时，记录 QQ 用户可确定的回合和回复。保持工作目录隔离，先不启用视觉和额外目录。若使用桌面文本续聊，必须另核 QQ 主动消息权限和是否希望转发，默认外部策略不能代替业务授权。遇到未授权会话进入、错会话回复、重载失去配置或无法确认浏览器权限时撤销机器人绑定并回到原生 DSH，同时检查是否另有环境凭据以及持久会话记录。

可检验假设是排队与插话在需求前后相互依赖时产生不同收益：排队保留清楚的轮次，插话可能让同一任务在下一步之前吸收补充。可以用两条无敏感、彼此有承接关系的授权输入，在同版本、同模型与同工作区对照，记录明确归属、漏答与用户等待。若插话下可见等待并未缩短或第二条内容更难追踪，保留排队。实际连接费、模型费用、耗时和采用规模均未实测。

#### 证据与依据

**依据 1 · 源码核查**：[package.json:54-65](https://github.com/tencent-connect/dsh-qqbot/blob/2ff091ccda0fef6467b184ccc0998768d461182b/package.json#L54-L65)

包声明浏览器平台与可用宿主版本。

<details>
<summary>查看原文（12行）</summary>

```text
  "dsh": {
    "bundle": {
      "patch": "./cordis.patch.yml"
    },
    "client": {
      "platform": "web"
    },
    "compatibility": {
      "dshReleases": {
        "0.2.0-rc.2": "compatible",
        "0.2.2-rc.1": "compatible"
      },
```

</details>

**依据 2 · 源码核查**：[src/index.ts:29-55](https://github.com/tencent-connect/dsh-qqbot/blob/2ff091ccda0fef6467b184ccc0998768d461182b/src/index.ts#L29-L55)

凭据解析、绑定异步和热加载预期，不能以解除单一界面判断旧凭据都消失。

<details>
<summary>查看原文（27行）</summary>

```text
  let appId = resolveEnv(config.appId, 'QQBOT_APPID');
  let appSecret = resolveEnv(config.appSecret, 'QQBOT_SECRET');

  // ── 凭据缺失时唤起扫码绑定 ──
  if (!appId || !appSecret) {
    logger.info('凭据未配置，启动扫码绑定...');

    // 关键：不 await 扫码结果。boot 会等 Loader 树稳定（loader.await()），
    // 无限期等待用户扫码会阻塞 Host ready——Desktop 界面无法进入、
    // Web 的 URL 延迟输出。绑定编排（路由/呈现/生命周期）在
    // ensureCredentials 的同步阶段即完成，凭据就绪后由异步链接管。
    void ensureCredentials(ctx, { logger, config: { ...config } })
      .then((credentials): void => {
        if (!credentials) {
          // null 包括：扫码取消、手动提交（已另行持久化）、流程失败
          logger.info('扫码绑定流程结束（未获取凭据或已手动配置）');
          return;
        }

        // 持久化到 profile：成功则等待热更新重载，失败则用凭据直接启动。
        // 注意：不写入 process.env——resolveEnv 的 env 回退属于用户显式
        // export 的配置语义，运行时写入会与解绑清理不对齐（解绑后 HMR
        // 重载的新 fiber 仍从 env 读到旧凭据，状态停留 bound）
        const persisted = persistCredentialsToProfile(credentials, getProfileDir() ?? undefined, logger);
        if (persisted) {
          // 写入 cordis.patch.yml 会触发 dsh 热更新，自动重新加载本插件。
          logger.info('配置已保存，等待热更新重新加载...');
```

</details>

**依据 3 · 源码核查**：[src/transport/inbound.ts:158-185](https://github.com/tencent-connect/dsh-qqbot/blob/2ff091ccda0fef6467b184ccc0998768d461182b/src/transport/inbound.ts#L158-L185)

排队和插话落到可比较的不同宿主入口。

<details>
<summary>查看原文（28行）</summary>

```text
  // ── 构建 UserMessage → followup / steer ──
  const content: ContentBlock[] = [{ type: 'text' as const, text: agentBody }];

  const message = createUserMessage({
    content,
    source: { kind: 'user' as const },
  });

  // 按宿主保证跨边界不变的 Message.id 登记 QQ 入站，出站据此认领回合归属
  //（不在 source 上写非契约字段，也不在 SessionRecord 上抢标记）。
  inputs.register(String(message.id));

  // 插话模式且任务运行中 → steer 补充到当前任务；否则 followup 开新任务
  const interject = config.messageHandlingMode === 'interrupt' && record.agent.status === 'running';

  // 群消息计入上下文后清空历史缓存（避免下次 @ 时重复组包）
  if (scope === 'group') {
    clearGroupHistory(config.appId, msg.groupOpenid ?? msg.senderId);
  }

  if (interject) {
    record.agent.steer(message);
    logger.info(`→ steer sent: key=${scope}:${peerId}`);
    return; // fire-and-forget：宿主在下一步边界消费
  }

  record.agent.followup(message);
  logger.info(`→ followup sent: key=${scope}:${peerId}`);
```

</details>

**依据 4 · 源码核查**：[src/transport/turn-tracker.ts:134-148](https://github.com/tencent-connect/dsh-qqbot/blob/2ff091ccda0fef6467b184ccc0998768d461182b/src/transport/turn-tracker.ts#L134-L148)

外部回合可能向 QQ 主动推送。

<details>
<summary>查看原文（15行）</summary>

```text
   * - 无回合状态或被动回合 → 沿用会话的 replyTarget（含 msgId）；
   * - 主动回合 → 只保留地址并打 forceProactive；external 回合按策略可能不投递。
   */
  public planFor(sessionId: string): DeliveryPlan | undefined {
    const base = this.addressOf(sessionId);
    if (base === undefined) return undefined;
    const tracked = this.turns.get(sessionId);
    if (tracked === undefined || deliveryMode(tracked.state) === 'passive') {
      return { target: base, proactive: false };
    }
    if (tracked.state.origin === 'external' && !this.allowsExternal(base)) return undefined;
    return {
      target: { scope: base.scope, targetId: base.targetId, forceProactive: true },
      proactive: true,
    };
```

</details>

**依据 5 · 源码核查**：[src/config.ts:126-133](https://github.com/tencent-connect/dsh-qqbot/blob/2ff091ccda0fef6467b184ccc0998768d461182b/src/config.ts#L126-L133)

启动前需核对各访问类别。

```text
/** 访问控制子 Schema（独立导出：config 路由的服务端校验复用） */
export const AccessControlSchema: Schema<AccessControlConfig> = Schema.object({
  c2cMode: Schema.union(['open', 'allowlist', 'disabled']).default('open').description('C2C访问模式（默认开放）'),
  commandMode: Schema.union(['open', 'allowlist', 'disabled']).default('open').description('斜杠命令模式（所有人／白名单／关闭）'),
  c2cAllow: Schema.array(Schema.string()).default([]).description('C2C白名单（QQ OpenID）'),
  groupMode: Schema.union(['open', 'allowlist', 'disabled']).default('open').description('群聊访问模式（默认开放：群自带进群门槛 + @bot 触发）'),
  groupAllow: Schema.array(Schema.string()).default([]).description('群聊白名单（群 OpenID）'),
});
```

#### 缺口

- 没有独立试用中的正确回复比例、热更新收敛耗时和运维数据
  **影响**：不能量化节省界面切换或推定生产稳定性
  **进一步探讨**：在自有机器人测试并对照原生 DSH，独立核对回复归属和权限

[返回分类](../../views/categories/OFFICE-OPERATIONS.md) · [返回首页](../../../README.md)
