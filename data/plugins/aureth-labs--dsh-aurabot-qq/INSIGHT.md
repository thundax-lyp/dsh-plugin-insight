# Aurabot QQ

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)

源码版本：[18a2f68](https://github.com/aureth-labs/dsh-aurabot-qq/tree/18a2f68f895d1181b11141731941523460db6ef5)

<!-- BEGIN META -->
[![GitHub ★ 823](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=823&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/aureth-labs/dsh-aurabot-qq)
<!-- END META -->

> **功能**：通过 OneBot 把 QQ 私聊或群聊接到 DSH，提供会话、人格和记忆管理面板。

> **亮点**：[Q01](#research-q01) 将消息聚合和会话续接纳入 DSH 回合，可回查文本对应的聊天。

> **主要限制**：[Q02](#research-q02) 允许回复、记录试运行、真实发送与远端状态各有边界，不能用白名单推断所有模块行为。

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
  - [Q01 · 授权私聊消息如何归入 DSH 的同一会话？](#detail-section-11)
  - [Q02 · 为什么试运行、白名单与实际发送需要分别验收？](#detail-section-12)
  - [Q03 · 什么条件下才值得在受控会话观察，而非接管公开群？](#detail-section-13)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：需要在 QQ 与同一 DSH 会话之间接续对话的人，希望了解原聊天和回复处理状态。

手工复制文本和已有上下文，在 DSH 与 QQ 之间往返。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 文本对话桥接 | 把 QQ 文本交给 DSH 回合 | 限已授权账号与会话 |
| 侧栏状态 | 检查回合和发送反馈 | 试运行记录不作已达证据 |
| 读取并管理会话 | 维护会话相关上下文 | 不开放未核准的后台功能 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| 兼容 DSH Host 与 Client | 必需 | 提供上下文和面板 | 原 QQ 处理 |
| 受控 OneBot 接入与账号授权 | 真实通道必需 | 收发消息 | 仅离线观察 |
| 获授权的语料与模型 | 实际生成需要 | 处理对话内容 | 不用真实对话 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 准备 | 维护者用合成消息 | 不接真实账号 |
| 核查 | 对照聊天标识和模拟状态 | 不得混为已发送 |
| 退出 | 确认当地关停并回人工 | 有误路由暂停接入 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次 | Host、通道和模型资源 | 评估相容与账号配置 | 部署耗时未知 |
| 持续 | 生成及日志空间 | 复核对话范围和权限 | 单任务费用未知 |
| 退出 | 备份数据 | 检查待决事件与日志 | 清理工作量未知 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 文字桥接 | 归并到 DSH 会话并记录对应关系 | 真实成功率及到达时间 |
| 可观测 | 区分模拟与网关结果 | 模块副作用是否完全隔离 |

> **思考**：[Q02](#research-q02) 允许回复、记录试运行、真实发送与远端状态各有边界，不能用白名单推断所有模块行为。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01) 将消息聚合和会话续接纳入 DSH 回合，可回查文本对应的聊天。

消息入口、队列、会话及落地回执分层，当前只核通道窄范围。普通私聊和其他功能仍需要独立验收。

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q02](#research-q02) 允许回复、记录试运行、真实发送与远端状态各有边界，不能用白名单推断所有模块行为。

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q03](#research-q03) 先保持观察，只分析模拟文本事件与离线记录。状态不明时继续人工处理。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定源码核对限定文本路径。未验证 QQ、外部模型、第三方模块或实际安全隔离。

- 已检查：作者 README、包清单、源码路径 README.md、src/host.js、src/chat/hub.js、src/core/config.js、src/chat/access.js 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定根 Host/Client、普通文本接线、会话归属和出站状态。未研究后台自动任务或公开群运行。
- 下一步：未执行插件。隔离模拟中看合成输入、回合归属和实际无外部发送。

**分析版本**

- **仓库**：[aureth-labs/dsh-aurabot-qq](https://github.com/aureth-labs/dsh-aurabot-qq)
- **版本号**：1.3.2（[固定提交 18a2f68](https://github.com/aureth-labs/dsh-aurabot-qq/tree/18a2f68f895d1181b11141731941523460db6ef5)）
- **版本日期**：2026-12-06（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q03](#research-q03) 测试用聊天和处理模式绑定可读回执能否减少误判，不扩大实际发送范围。

未执行插件。隔离模拟中看合成输入、回合归属和实际无外部发送。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 32 | 6741 | — | — | 135257 |
| .js | source | 170 | 63970 | 52792 | 9134 | — |
| .mjs | source | 7 | 281 | 183 | 85 | — |
| .js | test | 342 | 52834 | 46676 | 2626 | — |
| .md | example | 1 | 10 | — | — | 444 |
| .mjs | example | 1 | 111 | 91 | 10 | — |
| .mjs | test | 1 | 78 | 68 | 6 | — |

</details>

**活跃度**

[![Issue 未关闭 54](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=54&color=737b86&logo=github)](https://github.com/aureth-labs/dsh-aurabot-qq/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 92](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=92&color=737b86&logo=github)](https://github.com/aureth-labs/dsh-aurabot-qq/issues?q=is%3Aissue+created%3A2026-11-08T02%3A40%3A01.776Z..2026-12-08T02%3A40%3A01.776Z) [![近30天关闭 75](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=75&color=737b86&logo=github)](https://github.com/aureth-labs/dsh-aurabot-qq/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-08T02%3A40%3A01.776Z..2026-12-08T02%3A40%3A01.776Z)



统计日期：2026-12-08。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：限定在私聊文本时，Aurabot 如何把 QQ 的连续消息桥接给 DSH，并让维护者确认内容与接收对象？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 授权私聊消息如何归入 DSH 的同一会话？

**研究主题**：场景与需求、贡献与相对优势、功能与机制、依赖、兼容与流程

#### 完整回答

维护者经常要在 QQ 上接着和同一个 DSH 会话交谈，人工办法是复制上下文到 DSH 再贴回 QQ。这一插件在 Host 把 OneBot 事件交给中枢，按渠道会话解析消息，自己的群消息可做上下文回声，不再次触发回复。符合条件的会话根据聊天标识聚合连续输入，私聊已有回合时可以把新消息接入该回合；等待失败的分支有延期保留。实际进入 DSH 后解析 agent 与 session，并把当前回合关联到原聊天。贡献是减少手工跨应用的接力并留下对应关系，完成情况仍需同时看 DSH 与对端。

#### 证据与依据

**依据 1 · 作者声明**：[README.md:44-49](https://github.com/aureth-labs/dsh-aurabot-qq/blob/18a2f68f895d1181b11141731941523460db6ef5/README.md#L44-L49)

作者描述 QQ 聊天与 DSH 会话。

```text
## 🎭 她能做什么

| | 能力 | 说明 |
|---|---|---|
| 💬 | **私聊 & 群聊** | 每个 QQ 私聊/群对应一个独立的 DSH 会话，能看她想了什么、调了什么工具，也能直接插话 |
| 🎨 | **人格 & 心情** | 人格卡可切换/按节编辑；被夸被凶会推动心情，心情影响语气、表情、语音和回复快慢 |
```

**依据 2 · 源码核查**：[src/host.js:333-337](https://github.com/aureth-labs/dsh-aurabot-qq/blob/18a2f68f895d1181b11141731941523460db6ef5/src/host.js#L333-L337)

入口实际交给 DSH 中枢。

```text
        hub.onMessage(ev).catch((error) => log.error('处理消息出错：', error.message))
      } else if (ev.message_type === 'group') {
        // 网关上报的本号群消息（reportSelfMessage）：交给中枢补进群聊上下文，不触发回复
        hub.onMessage(ev).catch((error) => log.error('处理消息出错：', error.message))
      }
```

**依据 3 · 源码核查**：[src/chat/hub.js:2730-2748](https://github.com/aureth-labs/dsh-aurabot-qq/blob/18a2f68f895d1181b11141731941523460db6ef5/src/chat/hub.js#L2730-L2748)

归一事件、排除自回声二次回复。

<details>
<summary>查看原文（19行）</summary>

```text
  function onMessage(event) {
    return personaScope.run(pnow(), () => onPersonaMessage(event))
  }
  async function onPersonaMessage(event) {
    if (disposed) return
    selfId = String(event.self_id || selfId || getConfig().botQQ)
    const cfg = getConfig()
    const msg = parseMessageEvent(event, selfId, { faceName: faces.nameOf })
    if (msg.userId === selfId) {
      // 网关上报本号自己发的消息（reportSelfMessage）时：只补进群聊上下文，让她知道
      // 主人可能用别的客户端代发过这句话。不触发回复，也不重复记她自己刚发出去的那条。
      const entry = selfEchoEntry(msg, { sentIds })
      if (entry) {
        const buf = groupBuf.get(msg.groupId) || []
        buf.push(entry)
        while (buf.length > 40) buf.shift()
        groupBuf.set(msg.groupId, buf)
      }
      return
```

</details>

**依据 4 · 源码核查**：[src/chat/hub.js:3440-3469](https://github.com/aureth-labs/dsh-aurabot-qq/blob/18a2f68f895d1181b11141731941523460db6ef5/src/chat/hub.js#L3440-L3469)

按聊天维护未处理内容及当前私聊回合。

<details>
<summary>查看原文（30行）</summary>

```text
  async function flush(chatId) {
    if (disposed) return
    const p = pending.get(chatId)
    if (!p) return
    clearTimeout(p.timer)
    if (!groupChatAllowed(chatId)) { pending.delete(chatId); return }
    // 图片相关的描述 / 提示（群聊正文是 groupPrompt 拼的，这些只能在这里补）
    const notes = p.notes && p.notes.length ? '\n\n' + p.notes.join('\n') : ''
    // 「她挑」的提示统一在这里补：私聊、群聊、插话三条路都要带上
    const hint = p.stickerPick ? '\n\n' + stickerHint(p.stickerPick) : ''
    // 私聊：她这一轮还在跑（想 / 调工具），新消息直接 steer 进当前这一轮，像在 DSH 界面里插话一样（#7）
    if (isBusy(chatId) && p.chat.kind === 'private' && running.has(chatId)) {
      pending.delete(chatId)
      if (p.count > 1) log.info(`${chatId}：合并了 ${p.count} 条消息一起插给她`)
      const content = [{ type: 'text', text: p.texts.join('\n') + notes + hint }, ...p.images]
      const query = p.texts.map((t) => t.replace(/^【私聊】[^：]*：/, '')).join('\n')
      const [first, ...rest] = [...p.senders]
      try {
        await pushToSession(p.chat, content, first, { wantVoice: p.wantVoice, extraSenders: rest, queryText: query, steer: true, turnToken: busyTurns.get(chatId) })
      } catch (error) {
        if (isSessionBackoff(error)) { retainSessionMessages(chatId, p, content); return }
        bump('errors')
        log.error(`插话进 DSH 失败（${chatId}）：`, error.message)
      }
      return
    }
    // 她还在回上一段：先攒着，回完了再交（release 会叫 flush）
    if (isBusy(chatId)) {
      p.waiting = true
      return
```

</details>

**依据 5 · 源码核查**：[src/chat/hub.js:3629-3645](https://github.com/aureth-labs/dsh-aurabot-qq/blob/18a2f68f895d1181b11141731941523460db6ef5/src/chat/hub.js#L3629-L3645)

检查回合标识并解析 DSH 会话和对应聊天。

<details>
<summary>查看原文（17行）</summary>

```text
  async function pushToSession(chat, content, senderId, opts = {}) {
    assertActive(); opts.assertAuthorized?.()
    const turnToken = opts.turnToken
    const onTurnEnd = typeof opts.onTurnEnd === 'function' ? opts.onTurnEnd : null
    checkTurn(chat.chatId, turnToken)
    const cutoff = chat.kind === 'private' ? memoryResetAt(chat.userId) : 0
    const assertMemoryCurrent = () => {
      if (chat.kind === 'private' && memoryResetAt(chat.userId) !== cutoff) throw new Error('私聊记忆已清理，取消旧轮次')
    }
    const { agent, sessionId } = await agentFor(chat, turnToken, assertMemoryCurrent)
    checkTurn(chat.chatId, turnToken)
    assertActive(); opts.assertAuthorized?.()
    const key = sessionKey(sessionId)
    const st = turnState.get(key) || { lastTurn: -1, text: '', senders: new Set() }
    // 回合开始时就把这条会话属于哪个聊天记下来（#159）：turn/end 定址不再只靠内存映射，
    // 会话中途被重置、或映射被清掉时，这一轮也不会丢或串到别的聊天。
    st.chatId = chat.chatId
```

</details>

#### 缺口

- 未运行固定 DSH 或 OneBot 对端，消息顺序与迟到事件未验证。
  **影响**：不能假定真实回复稳定到达。
  **进一步探讨**：只在模拟事件中构造两个不同聊天，观察标识和原文是否串用。

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 为什么试运行、白名单与实际发送需要分别验收？

**研究主题**：缺陷与关键质疑、工程质量与复用、功能与机制

#### 完整回答

默认不开启向外回复并留试运行，普通发送在该分支只产生日志；真正提交给 OneBot 后才可能取得消息标识。入站白名单是回复许可的一项检查，群模式、模块、历史收集及宿主工具还有自身条件，不能把白名单概括为无侧效的隔离。卸载路径会停回调、待决确认、中枢和 OneBot，无法由源码回执确认远端在途工作停止。面向真实账号应先验证限定会话和模型数据授权，再考虑任何对端运行；当前范围只观察。

#### 证据与依据

**依据 1 · 源码核查**：[src/core/config.js:20-24](https://github.com/aureth-labs/dsh-aurabot-qq/blob/18a2f68f895d1181b11141731941523460db6ef5/src/core/config.js#L20-L24)

默认关闭及试运行明确。

```text
export const DEFAULTS = {
  enabled: false, // 总开关：关着一句都不发
  dryRun: true, // 试运行：只记日志不真发
  debug: false, // 调试：不真发 + 不写记忆/流水，只在日志里看（和试运行互斥）
  setupDone: false, // 首次使用向导走完了没有
```

**依据 2 · 源码核查**：[src/chat/access.js:11-30](https://github.com/aureth-labs/dsh-aurabot-qq/blob/18a2f68f895d1181b11141731941523460db6ef5/src/chat/access.js#L11-L30)

普通许可区分私聊、群和仅模块。

<details>
<summary>查看原文（20行）</summary>

```text
export function checkAllowed(cfg, msg) {
  const owner = String(cfg.ownerQQ || '')
  if (msg.kind === 'private') {
    if (msg.userId === owner) return { allowed: true, reason: '主人' }
    const list = (cfg.allow?.private || []).map(String)
    return list.includes(msg.userId)
      ? { allowed: true, reason: '私聊白名单' }
      : { allowed: false, reason: '不在私聊白名单' }
  }
  const groups = (cfg.allow?.groups || []).map(String)
  return groups.includes(msg.groupId)
    ? { allowed: true, reason: '群白名单' }
    : { allowed: false, reason: '不在群白名单' }
}

/** 群消息入口：白名单仍控制模块；仅模块名单只关闭群消息触发的 AI 接话。 */
export function groupResponseMode(cfg, groupId) {
  const id = String(groupId)
  if (!(cfg.allow?.groups || []).map(String).includes(id)) return 'off'
  return (cfg.group?.moduleOnlyGroups || []).map(String).includes(id) ? 'modules' : 'chat'
```

</details>

**依据 3 · 源码核查**：[src/chat/hub.js:1454-1457](https://github.com/aureth-labs/dsh-aurabot-qq/blob/18a2f68f895d1181b11141731941523460db6ef5/src/chat/hub.js#L1454-L1457)

普通发送的试运行分支产生本地记录。

```text
    else if (cfg.dryRun) {
      log.info(`试运行（没真发）→ ${chatId}：${note}`)
      return settleOutboundFailed(verdict)
    }
```

**依据 4 · 源码核查**：[src/chat/hub.js:1464-1468](https://github.com/aureth-labs/dsh-aurabot-qq/blob/18a2f68f895d1181b11141731941523460db6ef5/src/chat/hub.js#L1464-L1468)

真正网关返回消息标识后才更新发送记录。

```text
    try {
      const r = await onebot.call(action, params, timeoutMs ? { timeoutMs } : undefined)
      if (r && r.message_id !== undefined) {
        sentIds.add(String(r.message_id))
        if (sentIds.size > 500) sentIds.delete(sentIds.values().next().value)
```

**依据 5 · 源码核查**：[src/host.js:1300-1312](https://github.com/aureth-labs/dsh-aurabot-qq/blob/18a2f68f895d1181b11141731941523460db6ef5/src/host.js#L1300-L1312)

卸载回收本地定时器、会话和对端连接。

<details>
<summary>查看原文（13行）</summary>

```text
  ctx.effect(() => () => {
    unloaded = true
    clearTimeout(firstWatch)
    if (pushTimer) { clearTimeout(pushTimer); pushTimer = null } // 云备份的每日定时也要收尾，别留悬空回调
    dangerGuard?.dispose()
    approvalRelay?.dispose()
    hub.dispose()
    closeUsage()
    bridge.dispose()
    mods.dispose()
    onebot.stop()
    snowluma.dispose()
  }, 'aurabot: 收尾')
```

</details>

#### 缺口

- 未核查第三方模块、记忆和广泛自动操作下的所有侧效。
  **影响**：总开关或白名单不足以支持公开群采用。
  **进一步探讨**：仅在离线模拟普通私聊路径复核收件关联和关闭行为。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 什么条件下才值得在受控会话观察，而非接管公开群？

**研究主题**：效果与总成本、采用判断、新假设与验证

#### 完整回答

可先观察两个隔离合成私聊，重复同一小任务，核对 DSH 会话对应、预览上记录的消息内容和出站状态完全分开。对话内容、模型资源、日志维护与人工复核分别计量；出现误路由、非预期写入或状态歧义时回人工 QQ。待验证的改进是让收件身份及处理模式显式关联到结果回执，断线后明确哪条只是观测、哪条进了模拟回执，防止维护者重复处理。若人工判错率不降低或记录负担过大，不增加该回执。

#### 证据与依据

**依据 1 · 源码核查**：[src/chat/hub.js:3638-3645](https://github.com/aureth-labs/dsh-aurabot-qq/blob/18a2f68f895d1181b11141731941523460db6ef5/src/chat/hub.js#L3638-L3645)

现有聊天与回合关联可用于记录对照。

```text
    const { agent, sessionId } = await agentFor(chat, turnToken, assertMemoryCurrent)
    checkTurn(chat.chatId, turnToken)
    assertActive(); opts.assertAuthorized?.()
    const key = sessionKey(sessionId)
    const st = turnState.get(key) || { lastTurn: -1, text: '', senders: new Set() }
    // 回合开始时就把这条会话属于哪个聊天记下来（#159）：turn/end 定址不再只靠内存映射，
    // 会话中途被重置、或映射被清掉时，这一轮也不会丢或串到别的聊天。
    st.chatId = chat.chatId
```

**依据 2 · 源码核查**：[src/chat/hub.js:1454-1457](https://github.com/aureth-labs/dsh-aurabot-qq/blob/18a2f68f895d1181b11141731941523460db6ef5/src/chat/hub.js#L1454-L1457)

模拟与真实到达必须区分。

```text
    else if (cfg.dryRun) {
      log.info(`试运行（没真发）→ ${chatId}：${note}`)
      return settleOutboundFailed(verdict)
    }
```

**依据 3 · 源码核查**：[src/host.js:1300-1312](https://github.com/aureth-labs/dsh-aurabot-qq/blob/18a2f68f895d1181b11141731941523460db6ef5/src/host.js#L1300-L1312)

卸载侧的本地回收边界。

<details>
<summary>查看原文（13行）</summary>

```text
  ctx.effect(() => () => {
    unloaded = true
    clearTimeout(firstWatch)
    if (pushTimer) { clearTimeout(pushTimer); pushTimer = null } // 云备份的每日定时也要收尾，别留悬空回调
    dangerGuard?.dispose()
    approvalRelay?.dispose()
    hub.dispose()
    closeUsage()
    bridge.dispose()
    mods.dispose()
    onebot.stop()
    snowluma.dispose()
  }, 'aurabot: 收尾')
```

</details>

#### 缺口

- 没有安装成本、授权控制或日常正确率的同条件数据。
  **影响**：不能支持直接启用。
  **进一步探讨**：先观察合成事件，不使用真实群、账号数据或后台动作。

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)
