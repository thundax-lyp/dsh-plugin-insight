# dsh-ping

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)

源码版本：[dc7f3c6](https://github.com/bekov001/dsh-android/tree/dc7f3c6dc6c1f36bd05298c4689006cd3274b2fd/host/dsh-ping)

<!-- BEGIN META -->
[![GitHub ★ 190](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=190&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/bekov001/dsh-android)
<!-- END META -->

> **功能**：为智能体提供主动提醒工具，通过会话投影将提醒传给 Android 客户端。

> **亮点**：[Q01](#research-q01) 把主动提醒和普通回复分开，手机可以只保留前者和提问，让用户自行选择哪些聊天需要安静。

> **主要限制**：[Q03](#research-q03) 两次变化只收到一次更新时，手机从哪里找回前一条？投影仅提供最后一条，不能据计数推断逐条送达。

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
  - [Q01 · 相比每条回复都通知，谁决定何时提醒？](#detail-section-11)
  - [Q02 · 链接包如何把一次调用变成会话计数？](#detail-section-12)
  - [Q03 · 断线期间两次提醒能否逐条恢复？](#detail-section-13)
  - [Q04 · 是否值得为了轮询任务关闭普通回复提醒？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：轮询任务的用户希望只在条件成立时被叫回手机。

人工定时查看可逐条核对记录，普通回复通知会连未变化的进度也一起送来。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

|能力|主要用途|使用条件与边界|
|---|---|---|
|主动提醒|让智能体标记关键消息|要求所属会话|
|计数投影|供手机识别变化|只保留末条正文|

#### 启动与依赖

|依赖或条件|是否必需|用途|缺失或不满足时|
|---|---|---|---|
|Web 配置与两项注入服务|是|装载链接包|无法完成注册|
|Android 监听和通知权限|手机提醒必需|显示消息|可能只留下会话记录|
|调度工具|定时任务需要|周期检查|需另外发起任务|

#### 启动步骤

|步骤|执行者与动作|成功判据或失败处理|
|---|---|---|
|准备|维护者链接本地包并配置 bundles|安装失败核对路径|
|加载|重启 dsh web|检查工具与投影同时存在|
|执行|用户关注会话并让智能体发送测试消息|离开聊天页面检查通知|
|验收|核对日志与手机正文|漏报则恢复普通提示|

#### 成本

|阶段|现金与资源成本|人工与时间投入|已知条件与未知项|
|---|---|---|---|
|首次使用|安装资源未知|链接配置和授权|耗时未测|
|持续使用|轮询费用和电量未知|复查关键事件|频率随任务变化|
|失败恢复|重连流量未测|翻查会话|恢复时间未知|

#### 效果

|效果项|当前证据支持|尚不能确定|
|---|---|---|
|选择性提醒|过滤普通结束事件|实际干扰次数|
|投递|按权限调用通知接口|用户是否看到|

> **思考**：[Q03](#research-q03) 两次变化只收到一次更新时，手机从哪里找回前一条？投影仅提供最后一条，不能据计数推断逐条送达。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01) 把主动提醒和普通回复分开，手机可以只保留前者和提问，让用户自行选择哪些聊天需要安静。

配对状态和公开视图分离，能隐藏待处理调用；改动结果文案时须同步检查解析逻辑。

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q03](#research-q03) 两次变化只收到一次更新时，手机从哪里找回前一条？投影仅提供最后一条，不能据计数推断逐条送达。

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q04](#research-q04) 先记录测试会话每次提醒的时间与正文，核对断线前后差异。关键告警保留独立渠道。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

已核实工具结果到通知入口的源码逻辑。重连补发是待验证设想。

- 已检查：作者 README、包清单、源码路径 host/dsh-ping/README.md、host/dsh-ping/lib/index.js、app/src/main/java/app/dsh/mobile/WatchService.kt、host/dsh-ping/package.json、host/dsh-ping/cordis.patch.yml、app/src/main/java/app/dsh/mobile/data/HostWatch.kt、app/src/main/java/app/dsh/mobile/Notifier.kt 及固定范围 inventory；组件：host/dsh-ping。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：宿主子包与同提交 Android 监听、通知分支，未测系统后台限制。
- 下一步：连续发出不同正文，分别记录在线、离线和禁用权限时的结果数与实际通知。

**分析版本**

- **仓库**：[bekov001/dsh-android](https://github.com/bekov001/dsh-android)
- **版本号**：0.1.0（[固定提交 dc7f3c6](https://github.com/bekov001/dsh-android/tree/dc7f3c6dc6c1f36bd05298c4689006cd3274b2fd)）
- **版本日期**：2026-12-17（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q03](#research-q03) 可试验为提醒增加短期序号列表和已读位置，检查补发能否减少漏报且不重复打扰。

连续发出不同正文，分别记录在线、离线和禁用权限时的结果数与实际通知。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .js | source | 1 | 120 | 89 | 20 | — |
| .md | source | 1 | 21 | — | — | 280 |
| .mjs | test | 1 | 65 | 58 | 0 | — |

</details>

**活跃度**

[![Issue 未关闭 2](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=2&color=737b86&logo=github)](https://github.com/bekov001/dsh-android/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 4](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=4&color=737b86&logo=github)](https://github.com/bekov001/dsh-android/issues?q=is%3Aissue+created%3A2026-11-23T02%3A56%3A04.089Z..2026-12-23T02%3A56%3A04.089Z) [![近30天关闭 2](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=2&color=737b86&logo=github)](https://github.com/bekov001/dsh-android/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-23T02%3A56%3A04.089Z..2026-12-23T02%3A56%3A04.089Z)



统计日期：2026-12-23。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：等待长任务的人能否只在需要介入时收到一次可核对的提醒？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 相比每条回复都通知，谁决定何时提醒？

**研究主题**：场景与需求、贡献与相对优势

#### 完整回答

由智能体选择是否调用工具，手机另行筛选。轮询结果迟迟不变时，用户可以在已关注会话开启 Agent 模式，压下普通回复，保留主动提醒和提问。工具提示要求只报关键变化，但执行只查会话和内容，重复调用仍可能打扰。正在前台看同一聊天时连主动提醒也会跳过，不能把沉默解释成任务没有变化。

#### 证据与依据

**依据 1 · 作者声明**：[host/dsh-ping/README.md:5-8](https://github.com/bekov001/dsh-android/blob/dc7f3c6dc6c1f36bd05298c4689006cd3274b2fd/host/dsh-ping/README.md#L5-L8)

作者举例定时检查，调度需另配。

```text
- Tool `notify_user({ message })`: the agent calls it when something needs your attention, for example a condition it was polling for came true.
- Session projection `pings` (`{ count, last: { seq, time, message } }`): clients see each ping through snapshots and the `session/control` change feed. A ping is counted from the tool's successful result in the session log, so it survives restarts and replays. The Android app turns a rising `count` into a high-priority notification.

Together with DSH Schedule (`schedule_create` with `every_seconds`, `cron` and others), an agent can check something on a timer, stay quiet while nothing changes, and ping you when it does. Turn on **Agent mode** for that chat in the app so ordinary replies stop notifying you.
```

**依据 2 · 源码核查**：[host/dsh-ping/lib/index.js:20-25](https://github.com/bekov001/dsh-android/blob/dc7f3c6dc6c1f36bd05298c4689006cd3274b2fd/host/dsh-ping/lib/index.js#L20-L25)

紧急性由提示引导。

```text
const DESCRIPTION =
  "Send a push notification to the user's phone. Use it when something needs their attention now: "
  + 'a result they are waiting for is ready, a condition you were watching or polling for happened, '
  + 'or a decision only they can make blocks you. Do not use it for routine progress or for an ordinary '
  + 'reply in a conversation the user is actively having. Write one or two short sentences in the '
  + "user's language that make sense on a lock screen without the chat."
```

**依据 3 · 源码核查**：[host/dsh-ping/lib/index.js:109-113](https://github.com/bekov001/dsh-android/blob/dc7f3c6dc6c1f36bd05298c4689006cd3274b2fd/host/dsh-ping/lib/index.js#L109-L113)

执行未判断业务条件。

```text
  async execute(args, exec) {
    if (!exec.agent) throw new Error('notify_user requires an owning agent session')
    const message = normalizeMessage(args?.message)
    return { sent: true, message }
  },
```

**依据 4 · 源码核查**：[app/src/main/java/app/dsh/mobile/WatchService.kt:46-58](https://github.com/bekov001/dsh-android/blob/dc7f3c6dc6c1f36bd05298c4689006cd3274b2fd/app/src/main/java/app/dsh/mobile/WatchService.kt#L46-L58)

按会话、前台和事件类型过滤。

<details>
<summary>查看原文（13行）</summary>

```text
    private fun deliver(app: DshApp, event: HostEvent) {
        val agent = app.agents.agents.value.firstOrNull { it.sessionId == event.sessionId } ?: return
        if (event is HostEvent.TurnFinished) {
            app.agents.update(agent.sessionId) {
                it.copy(preview = previewOf(event.preview), lastActivity = System.currentTimeMillis())
            }
        }
        // The user is looking at this chat: the reply or question is already on screen.
        if (app.foreground && app.openChat == agent.sessionId) return
        // Agent mode: the chat works on its own and speaks up through pings and questions only.
        if (agent.agentMode && event is HostEvent.TurnFinished) return
        app.agents.update(agent.sessionId) { it.copy(unread = true) }
        Notifier.post(this, agent, event)
```

</details>

#### 缺口

- 模型会不会漏掉需要人决定的事件？
  **影响**：影响用户能否放心停止查看对话。
  **进一步探讨**：以人工标记的轮询记录统计误报和漏报。

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 链接包如何把一次调用变成会话计数？

**研究主题**：功能与机制、依赖、兼容与流程、工程质量与复用

#### 完整回答

链接安装后，补丁按包名装入模块。先等待会话投影注册，再开放工具，前者拒绝会中断后者。工具要求所属智能体，折叠空白、拒绝空串并将长消息截至 300 个 UTF-16 码元以内。投影暂存调用 ID，匹配成功结果首段文本的指定前缀才累加，错误结果也移除待处理 ID，回合结束清空剩余项。旧事件另计。这样普通重复结果无法再次配对，但改变渲染前缀或晚于回合结束到达都会漏计。

#### 证据与依据

**依据 1 · 源码核查**：[host/dsh-ping/package.json:4-15](https://github.com/bekov001/dsh-android/blob/dc7f3c6dc6c1f36bd05298c4689006cd3274b2fd/host/dsh-ping/package.json#L4-L15)

私有包导出与补丁。

<details>
<summary>查看原文（12行）</summary>

```text
  "private": true,
  "description": "notify_user tool: an agent pings the user's phone, and a pings projection carries the ping to clients",
  "type": "module",
  "main": "lib/index.js",
  "exports": {
    ".": "./lib/index.js",
    "./package.json": "./package.json",
    "./cordis.patch.yml": "./cordis.patch.yml"
  },
  "dsh": {
    "bundle": { "patch": "./cordis.patch.yml" }
  },
```

</details>

**依据 2 · 源码核查**：[host/dsh-ping/cordis.patch.yml:2-4](https://github.com/bekov001/dsh-android/blob/dc7f3c6dc6c1f36bd05298c4689006cd3274b2fd/host/dsh-ping/cordis.patch.yml#L2-L4)

按名称插入。

```text
- insert:
    - id: ping
      name: dsh-ping
```

**依据 3 · 源码核查**：[host/dsh-ping/lib/index.js:12-18](https://github.com/bekov001/dsh-android/blob/dc7f3c6dc6c1f36bd05298c4689006cd3274b2fd/host/dsh-ping/lib/index.js#L12-L18)

服务与前缀常量。

```text
export const name = 'dsh-ping'
export const inject = ['tools', 'sessionProjections']

export const TOOL_NAME = 'notify_user'
export const EVENT_TYPE = 'ping/sent'
export const MAX_MESSAGE = 300
const RESULT_PREFIX = 'Phone notification queued: '
```

**依据 4 · 源码核查**：[host/dsh-ping/lib/index.js:78-81](https://github.com/bekov001/dsh-android/blob/dc7f3c6dc6c1f36bd05298c4689006cd3274b2fd/host/dsh-ping/lib/index.js#L78-L81)

清理和截断。

```text
export function normalizeMessage(raw) {
  const message = String(raw ?? '').replace(/\s+/g, ' ').trim()
  if (message.length === 0) throw new Error('notify_user: message must not be empty')
  return message.length > MAX_MESSAGE ? `${message.slice(0, MAX_MESSAGE - 1)}…` : message
```

**依据 5 · 源码核查**：[host/dsh-ping/lib/index.js:107-120](https://github.com/bekov001/dsh-android/blob/dc7f3c6dc6c1f36bd05298c4689006cd3274b2fd/host/dsh-ping/lib/index.js#L107-L120)

工具返回值与注册次序。

<details>
<summary>查看原文（14行）</summary>

```text
    render: (_args, value) => [{ type: 'text', text: RESULT_PREFIX + value.message }],
  },
  async execute(args, exec) {
    if (!exec.agent) throw new Error('notify_user requires an owning agent session')
    const message = normalizeMessage(args?.message)
    return { sent: true, message }
  },
}

export async function apply(ctx) {
  // Registration resolves once the projection is installed; a failure rejects here.
  await ctx.sessionProjections.register(pingsProjection)
  ctx.tools.register(notifyUserTool)
}
```

</details>

**依据 6 · 源码核查**：[host/dsh-ping/lib/index.js:44-63](https://github.com/bekov001/dsh-android/blob/dc7f3c6dc6c1f36bd05298c4689006cd3274b2fd/host/dsh-ping/lib/index.js#L44-L63)

按事件配对消费。

<details>
<summary>查看原文（20行）</summary>

```text
export function applyPing(state, event) {
  if (event.type === EVENT_TYPE && typeof event.data?.message === 'string') {
    return { ...state, count: state.count + 1, last: { seq: event.seq, time: event.time, message: event.data.message } }
  }
  if (event.type === 'tool/call' && event.data?.name === TOOL_NAME) {
    return { ...state, pending: [...state.pending, event.data.callId] }
  }
  if (event.type === 'turn/end') {
    return state.pending.length ? { ...state, pending: [] } : state
  }
  if (event.type !== 'tool/result') return state
  const result = event.data?.message
  if (!state.pending.includes(result?.toolCallId)) return state
  const pending = state.pending.filter((id) => id !== result.toolCallId)
  const text = result.content?.[0]?.text
  // The old renderer used a different prefix and already logged `ping/sent`.
  if (result.isError || typeof text !== 'string' || !text.startsWith(RESULT_PREFIX)) return { ...state, pending }
  const message = text.slice(RESULT_PREFIX.length)
  return { pending, count: state.count + 1, last: { seq: event.seq, time: event.time, message } }
}
```

</details>

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 断线期间两次提醒能否逐条恢复？

**研究主题**：缺陷与关键质疑、新假设与验证

#### 完整回答

只看最新投影无法补齐两条正文。宿主向客户端仅暴露累计数和最后一条，初始化快照会建立计数基线。若后续单次变化从 3 跳到 5，客户端仅生成末条事件；若两帧分别到达则可各生成一次，但同一会话的提醒共用通知位。可以试验按序号保留有限历史并记录客户端已读位置，代价是保存更多可能敏感的内容。若重连后仍漏掉第一条，或重放导致重复打扰，就不能用它替代人工对账。

#### 证据与依据

**依据 1 · 源码核查**：[host/dsh-ping/lib/index.js:65-75](https://github.com/bekov001/dsh-android/blob/dc7f3c6dc6c1f36bd05298c4689006cd3274b2fd/host/dsh-ping/lib/index.js#L65-L75)

公开视图无消息列表。

<details>
<summary>查看原文（11行）</summary>

```text
export const pingsProjection = {
  key: 'pings',
  stateSchema: schema(isState),
  stateVersion: 2,
  init: () => initialState,
  apply: applyPing,
  wire: {
    viewSchema: schema(isView),
    view: ({ count, last }) => ({ count, last }),
  },
}
```

</details>

**依据 2 · 源码核查**：[app/src/main/java/app/dsh/mobile/data/HostWatch.kt:32-43](https://github.com/bekov001/dsh-android/blob/dc7f3c6dc6c1f36bd05298c4689006cd3274b2fd/app/src/main/java/app/dsh/mobile/data/HostWatch.kt#L32-L43)

快照建立基线。

<details>
<summary>查看原文（12行）</summary>

```text
    @Synchronized
    fun baseline(value: JsonObject) {
        outlines.clear()
        known.clear()
        pings.clear()
        val sessions = value["projections"].obj().orEmpty()
        val next = HashMap(state.value)
        for ((sessionId, entry) in sessions) {
            val values = entry.obj()?.get("values").obj() ?: continue
            values["turnOutline"]?.let { outlines[sessionId] = outline(it) }
            values["pings"]?.let { pings[sessionId] = pingsOf(it).count }
            if ("userQuestions" in values) {
```

</details>

**依据 3 · 源码核查**：[app/src/main/java/app/dsh/mobile/data/HostWatch.kt:74-79](https://github.com/bekov001/dsh-android/blob/dc7f3c6dc6c1f36bd05298c4689006cd3274b2fd/app/src/main/java/app/dsh/mobile/data/HostWatch.kt#L74-L79)

增量只生成最后一条。

```text
            "pings" -> {
                val now = pingsOf(value)
                val before = pings.put(sessionId, now.count)
                // A session first seen here pinged just now: its count only rises when a ping is sent.
                if (now.count > (before ?: 0) && now.last != null) listOf(HostEvent.Pinged(sessionId, now.last.message)) else emptyList()
            }
```

**依据 4 · 源码核查**：[app/src/main/java/app/dsh/mobile/Notifier.kt:85-90](https://github.com/bekov001/dsh-android/blob/dc7f3c6dc6c1f36bd05298c4689006cd3274b2fd/app/src/main/java/app/dsh/mobile/Notifier.kt#L85-L90)

同会话复用提醒编号。

```text
        @Suppress("MissingPermission")
        NotificationManagerCompat.from(context).notify(idOf(agent.sessionId, event is HostEvent.Pinged), notification)
    }

    /** One slot per chat for replies and questions, a second for pings. */
    private fun idOf(sessionId: String, ping: Boolean) = sessionId.hashCode() * 2 + if (ping) 1 else 0
```

#### 缺口

- 真实重连会收到快照还是独立变化帧？
  **影响**：不能估算漏报频率。
  **进一步探讨**：断开手机连接后连续触发两次，核对恢复帧与通知记录。

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 是否值得为了轮询任务关闭普通回复提醒？

**研究主题**：效果与总成本、采用判断

#### 完整回答

只适合允许晚看且可从会话补查的任务。维护者要固定链接路径、重启 Web 宿主，自动轮询还要确认调度配置；手机需允许通知并保持监听。工具直接返回成功，权限不足时手机却会跳过展示。按一次被人确认的重要变化计成本，除模型轮询、网络和后台电量外，还要计入漏报后翻查时间。先保持普通通知做对照，证明无遗漏后才考虑静音，失败时恢复普通提醒并定期查日志。

#### 证据与依据

**依据 1 · 作者声明**：[host/dsh-ping/README.md:12-15](https://github.com/bekov001/dsh-android/blob/dc7f3c6dc6c1f36bd05298c4689006cd3274b2fd/host/dsh-ping/README.md#L12-L15)

链接部署和调度条件。

```text
1. Copy this folder somewhere stable, for example `~/.dsh/integrations/dsh-ping`.
2. In `~/.dsh/profiles/web/package.json` add `"dsh-ping": "link:<that folder>"` to `dependencies` and `"dsh-ping"` to `dsh.profile.bundles`, then run `pnpm install` in that profile folder.
3. Timers: on DSH 0.2.2 and later, `dsh web` mounts Schedule itself and the shipped presets carry the `schedule_*` tools, so add nothing (a custom preset needs a `tool-schedule` row, `@deepseek-ai/dsh-tool-schedule`). On 0.2.0, Schedule ships switched off: enable the bundle `@deepseek-ai/dsh-experimental-schedule-bundle`, or insert the `schedule` and `ui-schedule` rows yourself in `cordis.patch.yml` if your profile already has a `time-context` row.
4. Restart `dsh web`.
```

**依据 2 · 源码核查**：[host/dsh-ping/lib/index.js:109-113](https://github.com/bekov001/dsh-android/blob/dc7f3c6dc6c1f36bd05298c4689006cd3274b2fd/host/dsh-ping/lib/index.js#L109-L113)

成功不依赖手机回执。

```text
  async execute(args, exec) {
    if (!exec.agent) throw new Error('notify_user requires an owning agent session')
    const message = normalizeMessage(args?.message)
    return { sent: true, message }
  },
```

**依据 3 · 源码核查**：[app/src/main/java/app/dsh/mobile/WatchService.kt:39-47](https://github.com/bekov001/dsh-android/blob/dc7f3c6dc6c1f36bd05298c4689006cd3274b2fd/app/src/main/java/app/dsh/mobile/WatchService.kt#L39-L47)

服务收集事件并匹配关注的会话。

```text
        if (!started) {
            started = true
            scope.launch { app.api.events.collect { event -> deliver(app, event) } }
        }
        return START_STICKY
    }

    private fun deliver(app: DshApp, event: HostEvent) {
        val agent = app.agents.agents.value.firstOrNull { it.sessionId == event.sessionId } ?: return
```

**依据 4 · 源码核查**：[app/src/main/java/app/dsh/mobile/Notifier.kt:67-73](https://github.com/bekov001/dsh-android/blob/dc7f3c6dc6c1f36bd05298c4689006cd3274b2fd/app/src/main/java/app/dsh/mobile/Notifier.kt#L67-L73)

权限检查可直接返回。

```text
    fun post(context: Context, agent: Agent, event: HostEvent) {
        if (!allowed(context)) return
        val (channel, text) = when (event) {
            is HostEvent.TurnFinished -> REPLIES to plainText(event.preview)
            is HostEvent.QuestionAsked -> QUESTIONS to event.question.ifBlank { "Waiting for your answer" }
            is HostEvent.Pinged -> PINGS to event.message
        }
```

#### 缺口

- 缺少同任务的净干扰时间与资源用量。
  **影响**：无法认定比手查省时。
  **进一步探讨**：对比定时人工查看和主动提醒下的确认时延、误报、耗电与模型账单。

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)
