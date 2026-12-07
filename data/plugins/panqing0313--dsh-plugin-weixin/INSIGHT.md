# DSH 微信桥

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

源码版本：[8d2135a](https://github.com/panqing0313/dsh-plugin-weixin/tree/8d2135af28726e9af0b9934c25ecac58c10cc8b0)

<!-- BEGIN META -->
[![GitHub ★ 25](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=25&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/panqing0313/dsh-plugin-weixin) [![npm 30d 9,314](https://img.shields.io/static/v1?label=npm+30d&message=9%2C314&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-plugin-weixin) [![最新发布 2026-11-29](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-29&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-plugin-weixin)
<!-- END META -->

> **功能**：Cordis Host 将消息入口、权限、会话和分段投递接起来，Web 配置管理账号状态。

> **亮点**：用户原先从手机跳到 Web 对话。[Q01](#research-q01)

> **主要限制**：普通 gate 在发信名单为空时拒绝，另有受限初始化阶段需要显式确认；不能用默认值推断未完成身份绑定也安全。[Q02](#research-q02)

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
  - [Q01 · 一个允许的文本与一次重复投递在 DSH 有什么不同？](#detail-section-11)
  - [Q02 · 默认拒绝、账号初始化和回复失败需要分别核对什么？](#detail-section-12)
  - [Q03 · 哪些条件下可以试验这条消息桥？](#detail-section-13)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：需要重复从获准自有移动会话读取临时任务回复的用户，应确保陌生消息不触发代理。

用已有 DSH Web 会话处理请求，由本人查看结果，必要时人工搬运已获准文本。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 界面 | 账号和启用管理 | 兼容 DSH Web |
| 渠道适配 | 文本桥接 | 独立平台授权及明确名单 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失时 |
| --- | --- | --- | --- |
| 目标版本 DSH 与插件入口 | 是 | Cordis Host 将消息入口、权限、会话和分段投递接起来，Web 配置管理账号状态。 | 用原路径 |
| 隔离测试资料 | 验证需要 | 约束观察与变更范围 | 保持观察结论为待证 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 确定基准 | 用已有 DSH Web 会话处理请求，由本人查看结果，必要时人工搬运已获准文本。 | 确认原状态 |
| 检查代表路径 | 需在移动端反复查看 DSH 临时结果的用户可先核对离线消息。 | 出站保留发送阶段。 |
| 对照和恢复 | 用预定无私密内容的离线回执核对预期会话。 | 尚不能作为唯一传输渠道。 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次 | 隔离 Host 与替身 | 设置已批准身份假数据 | 耗时未知 |
| 持续 | 日志和授权维护 | 检查重投与状态 | 延迟未知 |
| 恢复 | 原生 Web 回话 | 停用临时接收 | 恢复未测 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 现有能力 | 用户原先从手机跳到 Web 对话。 | 尚不能作为唯一传输渠道。 |
| 假设目标 | 未验证假设：既有 DSH 对话和移动回复的清晰对应可减少切换时间。 | 缺真实延迟、维护时间和回执一致性。 |

> **思考**：普通 gate 在发信名单为空时拒绝，另有受限初始化阶段需要显式确认；不能用默认值推断未完成身份绑定也安全。[Q02](#research-q02)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：用户原先从手机跳到 Web 对话。[Q01](#research-q01)

发信人与可选会话范围。 普通 gate 在发信名单为空时拒绝，另有受限初始化阶段需要显式确认；不能用默认值推断未完成身份绑定也安全。

<a id="detail-section-5"></a>

### 1.4 主要限制

普通 gate 在发信名单为空时拒绝，另有受限初始化阶段需要显式确认；不能用默认值推断未完成身份绑定也安全。[Q02](#research-q02)

<a id="detail-section-6"></a>

### 1.5 使用建议

需在移动端反复查看 DSH 临时结果的用户可先核对离线消息。相比手工搬运，桥接会给出对应会话及失败状态。权限不明或投递不确定时回 DSH Web。[Q03](#research-q03)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

已确认固定源码中的接线、处理条件和范围，实际运行及采用效果未验证。

- 已检查：作者 README、包清单、源码路径 cordis.patch.yml、src/index.js、src/client.js、src/outbound.js、src/security/allowlist.js、README.md 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定源码，仅模拟策略与消息回执；未登录、扫码、获取凭据、发送消息或访问服务。
- 下一步：用预定无私密内容的离线回执核对预期会话。

**分析版本**

- **仓库**：[panqing0313/dsh-plugin-weixin](https://github.com/panqing0313/dsh-plugin-weixin)
- **版本号**：1.5.15（[固定提交 8d2135a](https://github.com/panqing0313/dsh-plugin-weixin/tree/8d2135af28726e9af0b9934c25ecac58c10cc8b0)）
- **版本日期**：2026-11-29（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

未验证假设：既有 DSH 对话和移动回复的清晰对应可减少切换时间。[Q03](#research-q03)

用预定无私密内容的离线回执核对预期会话。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .mjs | source | 15 | 3476 | 2489 | 721 | — |
| .js | source | 118 | 37821 | 24782 | 11161 | — |
| .md | source | 14 | 10746 | — | — | 206642 |
| .js | test | 148 | 30205 | 23586 | 4044 | — |
| .mjs | test | 2 | 98 | 36 | 54 | — |

</details>

**活跃度**

Issue 活跃度数据暂未获取（查询日期：2026-12-07），可前往 [GitHub Issues](https://github.com/panqing0313/dsh-plugin-weixin/issues) 查看。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：如何确认合成文本只送到预期 DSH 会话，并在回复失败时识别具体状态？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 一个允许的文本与一次重复投递在 DSH 有什么不同？

**研究主题**：场景与需求、功能与机制、贡献与相对优势

#### 完整回答

用户原先从手机跳到 Web 对话。桥接在身份检查后才处理去重，拒绝时不走代理路径；已接受的合成事件可让 DSH 处理并经移动端回复。验收用两条获准假消息和一次重投，核对只处理一次及原会话，未送达状态必须可辨。

#### 证据与依据

**依据 1 · 源码核查**：[cordis.patch.yml:15-17](https://github.com/panqing0313/dsh-plugin-weixin/blob/8d2135af28726e9af0b9934c25ecac58c10cc8b0/cordis.patch.yml#L15-L17)

挂载 DSH 微信桥。

```text
- insert:
    - id: dsh-weixin
      name: 'dsh-plugin-weixin'
```

**依据 2 · 源码核查**：[src/index.js:535-548](https://github.com/panqing0313/dsh-plugin-weixin/blob/8d2135af28726e9af0b9934c25ecac58c10cc8b0/src/index.js#L535-L548)

Host 设置恒挂，运行环由开关控制。

<details>
<summary>查看原文（14行）</summary>

```text
  const disabled = config.enabled === false
  if (disabled) {
    // Deliberately NOT an early return. The settings card is the only way to
    // turn the plugin back on, and it reads its own options from the
    // ConfigController registered below -- so returning here would leave a
    // disabled plugin with a card that cannot reach the very switch that
    // re-enables it. The controllers register first; only the long-poll loop is
    // skipped.
    log('disabled by configuration; registering the settings services and starting no loop')
  }

  // Settings-page services: QR login orchestration, ASR model management, and
  // the options form. Registered regardless of enabled so a disabled plugin can
  // still be configured and logged in from the UI before being turned on.
```

</details>

**依据 3 · 源码核查**：[src/client.js:1374-1397](https://github.com/panqing0313/dsh-plugin-weixin/blob/8d2135af28726e9af0b9934c25ecac58c10cc8b0/src/client.js#L1374-L1397)

Web 客户端实际设置槽。

<details>
<summary>查看原文（24行）</summary>

```text
			// the root-scoped `main` keyed slot by the same id, so the two
			// registrations are one feature and must stay in step. Order 20 sits
			// after the shell's Plugins (0) and dsh-schedule's task manager (10):
			// all three are workspace-level pages rather than conversations, and
			// a WeChat account is not more routine than either of them.
			ctx.slots.inject("main", () =>
				ctx.slots.register(
					{
						name: "main",
						key: PANEL_ID,
						locale: NS,
						inject: () => actions,
					},
					WeixinPanelPage));

			ctx.slots.inject("sidebar.panellist", () =>
				ctx.slots.register(
					{
						name: "sidebar.panellist",
						id: PANEL_ID,
						order: 20,
						label: () => t("WeChat BOT", "微信BOT"),
						locale: NS,
					},
```

</details>

**依据 4 · 源码核查**：[src/index.js:2821-2851](https://github.com/panqing0313/dsh-plugin-weixin/blob/8d2135af28726e9af0b9934c25ecac58c10cc8b0/src/index.js#L2821-L2851)

拒绝先返回，再看重复 ID。

<details>
<summary>查看原文（31行）</summary>

```text
      if (!enrolled) {
        // Log the refusal to the file logger too, with the full allowlist: the
        // rebind flow generates a fresh sender id per bot, so the most common
        // refusal is a stale allowedSenders entry, and this line is both the
        // diagnosis and the exact value the operator needs to paste into config.
        // Read through `effectiveConfig`, not the raw config: the line must
        // report the list the decision was actually made against.
        fileLog.info(
          `refused message from ${message.senderId} (conversation ${message.conversationId}): ` +
            `${denialReason(effectiveConfig.current, message.senderId, message.conversationId)}; ` +
            `allowedSenders=${JSON.stringify(effectiveConfig.current.allowedSenders ?? [])}`,
        )
        warn(`refused message from ${message.senderId}: ${denialReason(effectiveConfig.current, message.senderId, message.conversationId)}`)
        // Stranger audit trail: the card reads this list and offers a one-click
        // allow. Silent refusals were indistinguishable from silence itself.
        recordStranger(stateRoot, accountId, {
          senderId: message.senderId,
          conversationId: message.conversationId,
          text: message.text,
          warn,
        })
        return
      }
    }

    // 3. Dedupe: iLink can redeliver a message after a reconnect.
    if (!seen.accept(message.id)) {
      log(`skipping duplicate message ${message.id}`)
      fileLog.info(`skipping duplicate message ${message.id} from ${message.senderId}`)
      return
    }
```

</details>

**依据 5 · 源码核查**：[src/outbound.js:114-128](https://github.com/panqing0313/dsh-plugin-weixin/blob/8d2135af28726e9af0b9934c25ecac58c10cc8b0/src/outbound.js#L114-L128)

出站保留发送阶段。

<details>
<summary>查看原文（15行）</summary>

```text
  // The out line is written before the send (the text exists by then, and a
  // crash mid-send must not lose it), and the outcome is folded back into the
  // same line afterwards. That is the difference the operator needs: `out` in
  // the journal means "the agent wrote this", `delivery` says whether Weixin
  // ever took it, and whether it took it *with* a receipt.
  runtime.journal?.({
    accountId: transport.accountId,
    conversationId: message.conversationId,
    text,
    delivery: 'sending',
    phase: 'sending',
  })
  // `bubbles` is the human-pacing split (already plain text, one entry per
  // bubble). Without it this is the plain length-based chunking every other
  // send has always used. A bubble that is still over the length cap is cut
```

</details>

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 默认拒绝、账号初始化和回复失败需要分别核对什么？

**研究主题**：缺陷与关键质疑、依赖、兼容与流程、工程质量与复用

#### 完整回答

普通 gate 在发信名单为空时拒绝，另有受限初始化阶段需要显式确认；不能用默认值推断未完成身份绑定也安全。停用长轮询时仍可配置卡片。出站分段在部分发送失败时记录剩余部分和队列，发送凭据和外部平台可见性由获准运行环境决定。只能对合成消息和明确白名单作静态研究。

#### 证据与依据

**依据 1 · 源码核查**：[src/security/allowlist.js:21-28](https://github.com/panqing0313/dsh-plugin-weixin/blob/8d2135af28726e9af0b9934c25ecac58c10cc8b0/src/security/allowlist.js#L21-L28)

发信人与可选会话范围。

```text
export function isAllowedSender(config, senderId, conversationId) {
  const senders = config.allowedSenders ?? []
  if (senders.length === 0) return false
  if (!senders.includes(senderId)) return false
  const chats = config.allowedChats ?? []
  if (chats.length === 0) return true
  return conversationId !== undefined && chats.includes(conversationId)
}
```

**依据 2 · 作者声明**：[README.md:112-116](https://github.com/panqing0313/dsh-plugin-weixin/blob/8d2135af28726e9af0b9934c25ecac58c10cc8b0/README.md#L112-L116)

作者限制初始化自动登记和普通拒绝。

```text
## 安全与隐私

- **默认拒绝所有人。** `allowedSenders` / `allowedChats` 默认空；不在名单里的发信人只写一条 warn，不建会话、不回消息。每个账号可以覆盖全局名单，规则是「账号优先，留空回退全局」。
- **首联系人只登记一次。** 自动登记只在账号白名单为空且从未登记过时发生；之后任何陌生人都照旧被拒（被拒的记录留在设置卡的「陌生人」里，可一键加白）。
- **凭证只在本机。** 写入 `~/.dsh/weixin/openclaw-weixin/accounts/<id>.json`，权限 `0600`；登录过程不接收密码，vendor 自带 redact，token 不会进日志。退出登录只删本机凭证（微信侧仍需在手机上解绑，原因见[退出登录与重新绑定](#退出登录与重新绑定)）。
```

**依据 3 · 源码核查**：[src/outbound.js:137-169](https://github.com/panqing0313/dsh-plugin-weixin/blob/8d2135af28726e9af0b9934c25ecac58c10cc8b0/src/outbound.js#L137-L169)

失败与部分发送回执。

<details>
<summary>查看原文（33行）</summary>

```text
    // shape of a text send lives in one place (src/channel.js) instead of being
    // re-derived by every caller.
    const channel = channelFor(transport)
    const chunk = { conversationId: message.conversationId, text: chunks[index], contextToken: message.contextToken }
    runtime.hooks?.emit(HOOK_POINTS.outboundReady, { accountId: transport.accountId, conversationId: message.conversationId, text: chunk.text })
    let outcome
    try {
      outcome = await channel.sendText(chunk)
    } catch (error) {
      // A send that fails here used to lose the text forever: the model had
      // already written it and nothing held a copy. Queue it instead — the
      // outbox retries with backoff and survives a restart. Only the first
      // failing chunk is queued together with the rest, so a reply does not
      // arrive half-delivered out of order later on.
      const pending = chunks.slice(index).join('')
      if (runtime.outbox !== undefined) {
        runtime.outbox.enqueue({ accountId: transport.accountId, conversationId: message.conversationId, text: pending, contextToken: message.contextToken })
        recordDelivery(runtime, transport, message.conversationId, { delivery: 'queued' })
        runtime.hooks?.emit(HOOK_POINTS.outboundSettled, { accountId: transport.accountId, conversationId: message.conversationId, sent: false, delivery: 'queued', queued: pending.length })
        runtime.warn(`send failed (${String(error?.message ?? error)}); queued ${pending.length} chars for retry`)
        return
      }
      recordDelivery(runtime, transport, message.conversationId, { delivery: 'failed' })
      runtime.hooks?.emit(HOOK_POINTS.outboundSettled, { accountId: transport.accountId, conversationId: message.conversationId, sent: false, delivery: 'failed' })
      throw error
    }
    // A transport that answers with nothing (a channel double, an older
    // transport) is still a send the caller watched succeed; only an explicit
    // "accepted but no receipt" downgrades the line.
    const step = outcome?.direction === 'unconfirmed' ? 'unconfirmed' : 'accepted'
    recordDelivery(runtime, transport, message.conversationId, {
      delivery: step,
      ...(outcome?.clientId === undefined ? {} : { clientId: outcome.clientId }),
```

</details>

#### 缺口

- 真实新账号绑定安全、回复到达及重试重复未实测。
  **影响**：不能把固定规则认作外部平台的授权保证。
  **进一步探讨**：离线生成已接受、非授权和重投状态，复核不触发和不重发。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 哪些条件下可以试验这条消息桥？

**研究主题**：效果与总成本、新假设与验证、采用判断

#### 完整回答

未验证假设：既有 DSH 对话和移动回复的清晰对应可减少切换时间。首次需独立获准账号或替身和白名单；持续要审日志、账号授权、重复或排队；失败回 DSH Web 对话。比较初装、每条会话往返、停止后的恢复与错误投递，真实成本与平台授权未测。

#### 证据与依据

**依据 1 · 源码核查**：[src/index.js:535-548](https://github.com/panqing0313/dsh-plugin-weixin/blob/8d2135af28726e9af0b9934c25ecac58c10cc8b0/src/index.js#L535-L548)

配置与启用分开。

<details>
<summary>查看原文（14行）</summary>

```text
  const disabled = config.enabled === false
  if (disabled) {
    // Deliberately NOT an early return. The settings card is the only way to
    // turn the plugin back on, and it reads its own options from the
    // ConfigController registered below -- so returning here would leave a
    // disabled plugin with a card that cannot reach the very switch that
    // re-enables it. The controllers register first; only the long-poll loop is
    // skipped.
    log('disabled by configuration; registering the settings services and starting no loop')
  }

  // Settings-page services: QR login orchestration, ASR model management, and
  // the options form. Registered regardless of enabled so a disabled plugin can
  // still be configured and logged in from the UI before being turned on.
```

</details>

**依据 2 · 源码核查**：[src/outbound.js:137-169](https://github.com/panqing0313/dsh-plugin-weixin/blob/8d2135af28726e9af0b9934c25ecac58c10cc8b0/src/outbound.js#L137-L169)

可观察投递尝试与失败。

<details>
<summary>查看原文（33行）</summary>

```text
    // shape of a text send lives in one place (src/channel.js) instead of being
    // re-derived by every caller.
    const channel = channelFor(transport)
    const chunk = { conversationId: message.conversationId, text: chunks[index], contextToken: message.contextToken }
    runtime.hooks?.emit(HOOK_POINTS.outboundReady, { accountId: transport.accountId, conversationId: message.conversationId, text: chunk.text })
    let outcome
    try {
      outcome = await channel.sendText(chunk)
    } catch (error) {
      // A send that fails here used to lose the text forever: the model had
      // already written it and nothing held a copy. Queue it instead — the
      // outbox retries with backoff and survives a restart. Only the first
      // failing chunk is queued together with the rest, so a reply does not
      // arrive half-delivered out of order later on.
      const pending = chunks.slice(index).join('')
      if (runtime.outbox !== undefined) {
        runtime.outbox.enqueue({ accountId: transport.accountId, conversationId: message.conversationId, text: pending, contextToken: message.contextToken })
        recordDelivery(runtime, transport, message.conversationId, { delivery: 'queued' })
        runtime.hooks?.emit(HOOK_POINTS.outboundSettled, { accountId: transport.accountId, conversationId: message.conversationId, sent: false, delivery: 'queued', queued: pending.length })
        runtime.warn(`send failed (${String(error?.message ?? error)}); queued ${pending.length} chars for retry`)
        return
      }
      recordDelivery(runtime, transport, message.conversationId, { delivery: 'failed' })
      runtime.hooks?.emit(HOOK_POINTS.outboundSettled, { accountId: transport.accountId, conversationId: message.conversationId, sent: false, delivery: 'failed' })
      throw error
    }
    // A transport that answers with nothing (a channel double, an older
    // transport) is still a send the caller watched succeed; only an explicit
    // "accepted but no receipt" downgrades the line.
    const step = outcome?.direction === 'unconfirmed' ? 'unconfirmed' : 'accepted'
    recordDelivery(runtime, transport, message.conversationId, {
      delivery: step,
      ...(outcome?.clientId === undefined ? {} : { clientId: outcome.clientId }),
```

</details>

#### 缺口

- 缺真实延迟、维护时间和回执一致性。
  **影响**：尚不能作为唯一传输渠道。
  **进一步探讨**：用预定无私密内容的离线回执核对预期会话。

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)
