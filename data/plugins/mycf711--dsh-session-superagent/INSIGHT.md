# DSH Session Superagent

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

源码版本：[d7dbc5a](https://github.com/MYCF711/dsh-session-superagent/tree/d7dbc5afe72061d566620b65e591a1fc9675f9fe)

<!-- BEGIN META -->
[![GitHub ★ 58](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=58&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/MYCF711/dsh-session-superagent) [![npm 30d 40,280](https://img.shields.io/static/v1?label=npm+30d&message=40%2C280&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-session-superagent) [![最新发布 2026-12-06](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-06&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-session-superagent)
<!-- END META -->

> **功能**：用仓库事件和 Hub 规则唤醒 DSH 会话，并保留任务、投递与未路由状态。

> **亮点**：[Q01](#research-q01) 和 [Q02](#research-q02) 将已有工作项和会话状态联系起来。

> **主要限制**：[Q02](#research-q02) 与 [Q03](#research-q03) 的投递和业务完成证据须分别取。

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
  - [Q01 · 仓库事件怎样路由到已有会话？](#detail-section-11)
  - [Q02 · 评估与投递确认如何推进持久状态？](#detail-section-12)
  - [Q03 · 独立 worker 和 Outbox 能证明什么？](#detail-section-13)
  - [Q04 · 如何比较对事件的人工筛选与持续监听？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：希望对已有权限的仓库事项做辅助筛选与交接的团队。

人工检查仓库条目并粘贴到负责的会话。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

**能力**

#### 可用能力

| 能力 | 用途 | 边界 |
| --- | --- | --- |
| Hub 路由 | 选择目标 | 可达性另查 |
| 记录 | 归档确认与待处理 | 事件不等实际完成 |

**流程与依赖**

#### 启动与依赖

| 依赖 | 用途 | 缺失时 |
| --- | --- | --- |
| DSH 宿主工具与会话 | 路由和唤醒 | 目标不可达 |
| 有权限的仓库源 | 读取真实事件 | 事件和权限待验 |

#### 启动步骤

| 步骤 | 动作 | 验收 |
| --- | --- | --- |
| 准备 | 固定合成事件与内部会话 | 预期目标可复查 |
| 投递 | 比对忙、跳过和成功 | 只有确认才推进 |
| 退出 | 停止并检查未处置记录 | 可回到手工处理 |

**效果与成本**

#### 成本

| 阶段 | 资源 | 人工与未知 |
| --- | --- | --- |
| 首次 | 独立宿主与测试数据 | 配置和依赖待验证 |
| 持续 | 模型、服务或本地资源 | 人工验收及异常处理未测 |
| 退出 | 保留原始资料和记录 | 回到原流程前核查结果 |

#### 效果

| 结果 | 证据 | 未知 |
| --- | --- | --- |
| Hub 路由 | 选择目标 | 可达性另查 |
| 记录 | 归档确认与待处理 | 事件不等实际完成 |

> **思考**：[Q02](#research-q02) 与 [Q03](#research-q03) 的投递和业务完成证据须分别取。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01) 和 [Q02](#research-q02) 将已有工作项和会话状态联系起来。

[Q02](#research-q02) 以证实的收到推进状态，准入和评估分离。

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q02](#research-q02) 与 [Q03](#research-q03) 的投递和业务完成证据须分别取。

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q04](#research-q04) 先以隔离的小型任务核对行为和退出条件。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

已定位插件、Hub、回执与可选 worker，未运行。

- 已检查：作者 README、包清单、源码路径 cordis.patch.yml、package.json、lib/index.js、lib/rooms/admission-eval.js、lib/rooms/delivery.js、README.md、lib/rooms/executor-host.js、lib/rooms/outbox.js 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：未安装、连接外部、发送消息或运行任何 watcher。
- 下一步：本地合成事件对照手工，独立检查失败状态和退出。

**分析版本**

- **仓库**：[MYCF711/dsh-session-superagent](https://github.com/MYCF711/dsh-session-superagent)
- **版本号**：2.0.119（[固定提交 d7dbc5a](https://github.com/MYCF711/dsh-session-superagent/tree/d7dbc5afe72061d566620b65e591a1fc9675f9fe)）
- **版本日期**：2026-12-09（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q04](#research-q04) 试验回执能否减少重复追查。

本地合成事件对照手工，独立检查失败状态和退出。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 387 | 67558 | — | — | 889224 |
| .mjs | source | 88 | 17365 | 14335 | 2000 | — |
| .js | source | 41 | 26079 | 19598 | 5304 | — |
| .mjs | test | 129 | 44000 | 37259 | 3322 | — |
| .mjs | example | 7 | 1008 | 787 | 167 | — |

</details>

**活跃度**

[![Issue 未关闭 4](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=4&color=737b86&logo=github)](https://github.com/MYCF711/dsh-session-superagent/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 10](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=10&color=737b86&logo=github)](https://github.com/MYCF711/dsh-session-superagent/issues?q=is%3Aissue+created%3A2026-11-10T03%3A23%3A35.372Z..2026-12-10T03%3A23%3A35.372Z) [![近30天关闭 9](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=9&color=737b86&logo=github)](https://github.com/MYCF711/dsh-session-superagent/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-10T03%3A23%3A35.372Z..2026-12-10T03%3A23%3A35.372Z)



统计日期：2026-12-10。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：核查插件与 Hub、准入、投递回执和依赖。

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 仓库事件怎样路由到已有会话？

**研究主题**：场景与需求、功能与机制、贡献与相对优势

#### 完整回答

适合人工审核公开或已授权仓库问题的团队。根补丁挂载插件以及仅在 Web 组合启用的 Hub 预设。Hub 依据规则算目标，再检查可达性，不可达降级留痕。这个机制的增量在仓库信息和现有会话的连接，而非证明问题已修复或外部操作已被批准。验收以会话收到预期样本、不可达事件可以查回为准。

#### 证据与依据

**依据 1 · 源码核查**：[cordis.patch.yml:29-37](https://github.com/MYCF711/dsh-session-superagent/blob/d7dbc5afe72061d566620b65e591a1fc9675f9fe/cordis.patch.yml#L29-L37)

根挂载及 Web 预设。

```text
# no ordering race.
- insert:
    - id: session-superagent
      name: dsh-session-superagent

    - id: preset-hub
      name: '@deepseek-ai/dsh-agent-preset'
      disabled: !!js "!ctx.get('profileContext')?.startedBundles.includes('@deepseek-ai/dsh-web-app')"
      config:
```

**依据 2 · 源码核查**：[lib/index.js:6088-6120](https://github.com/MYCF711/dsh-session-superagent/blob/d7dbc5afe72061d566620b65e591a1fc9675f9fe/lib/index.js#L6088-L6120)

注册规则路由。

<details>
<summary>查看原文（33行）</summary>

```text
  ctx.tools.register(defineTool({
    name: 'hub_route',
    description:
      'Decide which session an incoming event should wake, using the configured routing rules. Returns the matched target and the rule id, or "unrouted" with the candidate list. An unrouted event is recorded in the inbox (visible via hub_inbox and the panel; **not** in watch_status) — except when the reason is `llm` (LLM fallback deliberately does not record) or when the caller passes `record: false`. In those two cases the event is **not** recorded anywhere; the receipt says so explicitly. The inbox holds at most 50 entries — an older entry is evicted when full, and the receipt reports it as `droppedByCap`. This tool does NOT deliver anything — delivery still goes through watch_start / the watch route.',
    parameters: {
      subject: { type: 'string', description: '用来匹配规则的字符串，例如 "repo:owner/name" 或 "channel:github repo:owner/name cause:issue labels:p1,bug"。标签段（labels:）能取到就带上 —— 不带的话按标签匹配的规则永远命不中。' },
      rules: {
        type: 'array',
        items: { type: 'object' },
        description: '有序规则数组，四种：{kind:"explicit",sessionId} / {kind:"pattern",match,sessionId} / {kind:"default",sessionId} / {kind:"llm",candidates}。'
          + '优先级 explicit > pattern > default > llm；前三种首个命中即返回。'
          + 'default 是「人已经挑好的兜底目标」，排在 llm 之前 —— 已指定过的目标不该再让模型去猜。'
          + '**pattern 的 match 必填且不能为空**：漏写会变成空正则（匹配一切）并把所有事件吸过去，现在会显式跳过并在 skipped 里报 missing-match。'
          + '形态不安全（嵌套量词 / 空分支重复）的规则也会被跳过，原因见 skipped。',
      },
      candidates: { type: 'array', items: { type: 'string' }, description: '候选会话 id（宿主里活着的）。未命中时会原样放进收件箱，便于事后判断是不是规则缺了。' },
      record: { type: 'boolean', description: '未命中时是否记进收件箱（默认 true）。设 false 只做判定、不落记录。' },
      format: { type: 'string', description: "'text' (default) or 'json'" },
    },
    async execute(args) {
      // 候选 = 调用方显式给的 ∪ 状态里出现过的（已配置过的会话）。
      // 后者是关键：插件拿不到宿主会话列表，但「配过守的会话」就是使用者已经配置好的目标。
      const explicit = Array.isArray(args && args.candidates) ? args.candidates : []
      const callerAgents = agentsService(ctx)
      const caller = callerAgents && typeof callerAgents.currentInitiator === 'function' ? callerAgents.currentInitiator() : undefined
      const callerId = (caller && caller.id) || ''
      const merged = [...new Set([...explicit, ...knownSessions(callerId)].map((v) => String(v || '').trim()).filter(Boolean))]
      const input = {
        subject: String((args && args.subject) || ''),
        rules: Array.isArray(args && args.rules) ? args.rules : [],
        candidates: merged,
      }
      let decision = resolveTarget(input)
```

</details>

**依据 3 · 源码核查**：[lib/index.js:6121-6138](https://github.com/MYCF711/dsh-session-superagent/blob/d7dbc5afe72061d566620b65e591a1fc9675f9fe/lib/index.js#L6121-L6138)

实际检查目标可达性。

<details>
<summary>查看原文（18行）</summary>

```text
      // 目标可达性校验：以前只按规则算出 targetSessionId 就当作"已路由"，
      // 完全不看那个会话在不在、能不能投递 —— 而 watch_start 会独立拒绝死会话/worker-*/超长 id。
      // 两条判据不一致的后果：事件既不在收件箱、也没有任何 watcher，**凭空消失**，
      // 直接违反工具描述里的 "never silently dropped"（2026-12-02 双盲 A 组 Blocker，Lead 已复现）。
      // 现在：目标不可达 ⇒ 降级成未路由，进收件箱留痕。
      let rejectedTarget = null
      if (decision.targetSessionId) {
        const why = unwakeableTargetReason(ctx, decision.targetSessionId)
        if (why) {
          rejectedTarget = { sessionId: decision.targetSessionId, reason: why }
          // 降级时**必须把原 decision 的其余字段一起带走** —— 双盲核心组 2026-12-04 实测：
          // 只保留 4 个字段会让两件事同时失真：
          //   ① skipped 丢了 → 2.0.73 做的「文本回执显示被跳过的规则」在这条路径上不生效
          //   ② rejectedTarget 没传进 decision → unroutedExplain 走下下策，
          //      回执说「有 2 个候选，但没有任何规则命中」—— 而规则**明明命中了**，
          //      只是目标会话不在了。预设 agent 会照这句错话去「补规则」。
          //   真实环境里「目标会话不存在」比「规则形态不安全」常见得多。
          decision = {
```

</details>

#### 缺口

- 未跑实际事件与会话
  **影响**：不保证所有规则与会话兼容
  **进一步探讨**：用本地合成列表核两条已知候选和一个离线目标。

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 评估与投递确认如何推进持久状态？

**研究主题**：功能与机制、工程质量与复用

#### 完整回答

准入先走 gate，出错记录失败，只有 accept 才进行 assessment；判断模型不是第二授权入口。投递代码要求外部 send 返回 ok，再核有效条目键，未知键和重复键不会推进。失败或忙保留原状态。发送结果没提供 deliveredKeys 会假定全量，这要求调用方定义好回执覆盖。

#### 证据与依据

**依据 1 · 源码核查**：[lib/rooms/admission-eval.js:111-151](https://github.com/MYCF711/dsh-session-superagent/blob/d7dbc5afe72061d566620b65e591a1fc9675f9fe/lib/rooms/admission-eval.js#L111-L151)

准入先于评估。

<details>
<summary>查看原文（41行）</summary>

```text
export async function evaluateAdmission({
  candidate = null,
  gate,
  assessment,
  timeoutMs = DEFAULT_TIMEOUT_MS,
  timers = globalThis,
} = {}) {
  if (typeof gate !== 'function') throw new TypeError('evaluateAdmission requires gate')
  const budget = Number(timeoutMs)
  if (!Number.isFinite(budget) || budget < 0) {
    throw new TypeError('evaluateAdmission timeoutMs must be a non-negative finite number')
  }

  let gateDecision
  try {
    gateDecision = normalizeDecision(await gate(candidate), 'gate')
  } catch (error) {
    const invalid = error && error.name === 'AdmissionResultError'
    return failedResult(
      'gate',
      invalid ? 'gate-invalid' : 'gate-error',
      null,
      null,
      error,
      'GATE_ERROR',
    )
  }

  // 这里同时挡住 reject 与 unknown：assessment 不能成为第二授权入口。
  if (gateDecision.disposition !== 'accept') {
    return completeResult('gate', gateDecision, null)
  }

  if (typeof assessment !== 'function') {
    return failedResult(
      'assessment',
      'assessment-error',
      gateDecision,
      null,
      new TypeError('evaluateAdmission requires assessment after gate accept'),
      'ASSESSMENT_ERROR',
```

</details>

**依据 2 · 源码核查**：[lib/rooms/delivery.js:17-63](https://github.com/MYCF711/dsh-session-superagent/blob/d7dbc5afe72061d566620b65e591a1fc9675f9fe/lib/rooms/delivery.js#L17-L63)

只按确认结果推进已送达状态。

<details>
<summary>查看原文（47行）</summary>

```text
export async function deliverBatch({ state, listed = [], send, at } = {}) {
  const batch = Array.isArray(listed) ? listed.filter(Boolean) : []
  if (batch.length === 0) return { status: 'empty', state, deliveredKeys: [], ignoredKeys: [] }
  if (typeof send !== 'function') throw new TypeError('deliverBatch requires send')

  let receipt
  try { receipt = await send(batch) } catch (error) {
    return { status: 'failed', state, error: errorText(error), deliveredKeys: [], ignoredKeys: [] }
  }
  if (!receipt || receipt.ok !== true) {
    return {
      status: receipt && receipt.busy === true ? 'busy' : 'failed',
      state,
      error: errorText(receipt && receipt.error || 'delivery was not acknowledged'),
      deliveredKeys: [], ignoredKeys: [],
    }
  }

  return commitDeliveryReceipt({ state, listed: batch, receipt, at })
}

export function commitDeliveryReceipt({ state, listed = [], receipt, at } = {}) {
  const batch = Array.isArray(listed) ? listed.filter(Boolean) : []
  const byKey = new Map(batch.map((record) => [String(record.key), record]))
  const requested = receipt.deliveredKeys === undefined
    ? [...byKey.keys()]
    : (Array.isArray(receipt.deliveredKeys) ? receipt.deliveredKeys.map(String) : [])
  const deliveredKeys = []
  const ignoredKeys = []
  const seen = new Set()
  for (const key of requested) {
    if (seen.has(key)) continue
    seen.add(key)
    if (!byKey.has(key)) { ignoredKeys.push(key); continue }
    deliveredKeys.push(key)
  }
  if (deliveredKeys.length === 0) {
    return { status: 'failed', state, error: 'no valid delivered keys in receipt', deliveredKeys, ignoredKeys }
  }

  let next = state
  const atIso = atTime(at)
  for (const key of deliveredKeys) {
    const record = byKey.get(key)
    next = commitDelivered(next, key, record.cursor, { round: next.round + 1, at: atIso })
  }
  return { status: 'delivered', state: next, deliveredKeys, ignoredKeys }
```

</details>

#### 缺口

- 未跑真实队列、重入或宕机
  **影响**：异常重试及重复条目需要单独验证
  **进一步探讨**：用固定回执组合观察 watermark 是否推进。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 独立 worker 和 Outbox 能证明什么？

**研究主题**：依赖、兼容与流程、缺陷与关键质疑

#### 完整回答

默认执行沿用当前会话，显式 worker 需要宿主控制器和工作区登记能力。worker 会话 ID 由 ticket 派生，发送到宿主的 followup、steer 或 inbox 的回执表示交付动作已执行。Outbox 的认领/结算接口属于可追踪队列，不能从存在持久状态推断外部消息恰好一次，也不能从任务完成推断上游改动获批。静态范围只到宿主及隔离交付路径。

#### 证据与依据

**依据 1 · 源码核查**：[README.md:24-43](https://github.com/MYCF711/dsh-session-superagent/blob/d7dbc5afe72061d566620b65e591a1fc9675f9fe/README.md#L24-L43)

作者说明 inline、worker 与 Outbox。

<details>
<summary>查看原文（20行）</summary>

```text
我只做两件事：

- **盯**：轮询仓库的 issue/PR，按规则决定要不要叫醒当前会话；
- **办**：会话空闲时把任务书塞进来，我读仓库的 `AGENTS.md`，修 bug、回评论、开 PR、关单。

默认 `inline`：我不占独立实例，不用 PTC，也不另建 agent 预设，就是你当前会话多出来的一双眼睛和一只手。显式选择 `worker` 时，才会为每个 Ticket 建独立 worker Session 和工作目录；不会因为装了插件就自动多开执行体。

## 能做什么

- **盯 GitHub / Gitee** — 一条会话可以守多个仓库，各自配置间隔、过滤和时段。
- **叫醒会话** — 只在空闲时注入，不污染正在输入的内容。
- **带规则办事** — 唤醒消息带仓库、条目、目标和你配置的过滤条件。
- **收口** — `watch_ack` 打「已处理」标签，同一条不会反复叫醒。
- **隔离干活** — 可选一次性 `git worktree`，改副本、开 PR，不碰主工作区。
- **看得见** — 状态栏卫星环 + 面板：为什么叫醒、为什么没叫醒、上次错误。
- **Ticket 与续聊** — 记录 open/assigned/waiting/ended、执行历史和人类 resume；后续评论回到原 Thread/Ticket。
- **独立 worker（可选）** — `executionMode: "worker"` 每 Ticket 一个持久 worker Session，默认仍是当前会话 inline。
- **可靠 Outbox** — CAS、同 Ticket FIFO、失败退避和崩溃恢复；评论 marker 与 messageId 防重复外发。
- **模块化面板** — Ticket records、当前执行、健康、Outbox、回复草稿；新视图支持 zh/en。
- **中控 Hub 分派** — `hub_route` 决定一条外部事件该交给哪个已配置会话，`hub_inbox` 查看未路由收件箱；没命中任何规则的事件**不会静默丢弃**。
```

</details>

**依据 2 · 源码核查**：[lib/rooms/executor-host.js:20-62](https://github.com/MYCF711/dsh-session-superagent/blob/d7dbc5afe72061d566620b65e591a1fc9675f9fe/lib/rooms/executor-host.js#L20-L62)

worker 解析与交付。

<details>
<summary>查看原文（43行）</summary>

```text
export function createDshExecutor(ctx = {}) {
  function requireHost(name) {
    const service = ctx[name]
    if (!service) throw new TypeError(`DSH host capability missing: ${name}`)
    return service
  }
  async function resolve(sessionId) {
    const controller = requireHost('sessionController')
    if (typeof controller.resolveAgent !== 'function') throw new TypeError('DSH host capability missing: sessionController.resolveAgent')
    return unwrap(await controller.resolveAgent(sessionId), sessionId)
  }
  return Object.freeze({
    async start({ ticket, assignment } = {}) {
      const workdir = String(assignment && assignment.workdir || ticket && ticket.workdir || '')
      if (!isAbsolute(workdir)) throw new TypeError('executor workdir must be absolute')
      const sessionId = workerSessionId(ticket && ticket.id)
      const controller = requireHost('sessionController')
      let result = await controller.resolveAgent(sessionId)
      if (result && result.error && result.error.code === 'session/not-found') {
        const registry = requireHost('workspaceRegistry')
        if (typeof registry.create !== 'function') throw new TypeError('DSH host capability missing: workspaceRegistry.create')
        const workspace = await registry.create(workdir)
        if (typeof controller.create !== 'function') throw new TypeError('DSH host capability missing: sessionController.create')
        await controller.create({ sessionId, workspaceId: workspace.id, agentPreset: 'standard' })
        result = await controller.resolveAgent(sessionId)
      }
      const agent = unwrap(result, sessionId)
      return { ok: true, sessionId: agent.id || sessionId, workdir }
    },
    async prompt({ ticket, prompt, messageId } = {}) {
      const sessionId = workerSessionId(ticket && ticket.id)
      const agent = await resolve(sessionId)
      if (agent.status && agent.status !== 'idle') return { ok: false, busy: true, error: `worker busy: ${agent.status}`, sessionId }
      const message = {
        id: messageId || randomUUID(), role: 'user', source: { kind: 'user' },
        content: [{ type: 'text', text: redact(String(prompt || '')) }],
      }
      if (typeof agent.followup === 'function') { await agent.followup(message); return { ok: true, via: 'followup', sessionId } }
      if (typeof agent.steer === 'function') { await agent.steer(message); return { ok: true, via: 'steer', sessionId } }
      const inbox = agent.inbox || agent.session && agent.session.inbox
      if (inbox && typeof inbox.append === 'function') {
        await inbox.append('next-turn', message)
        return { ok: true, via: 'inbox.append', sessionId }
```

</details>

**依据 3 · 源码核查**：[lib/rooms/outbox.js:203-235](https://github.com/MYCF711/dsh-session-superagent/blob/d7dbc5afe72061d566620b65e591a1fc9675f9fe/lib/rooms/outbox.js#L203-L235)

认领队列项。

<details>
<summary>查看原文（33行）</summary>

```text
export async function claim({ state: input, commit, ticketId, at, leaseMs = 60_000, ownerId } = {}) {
  const state = asState(input)
  if (ticketId !== undefined) requiredText(ticketId, 'ticketId')
  const timestamp = eventAt(at)
  const now = timeValue(timestamp)
  const heads = firstActiveByTicket(state, ticketId)
  const candidate = state.outbox.find((message) => heads.get(message.ticketId) === message
    && (message.status === 'pending' || message.status === 'failed')
    && timeValue(message.nextAt, 'message.nextAt') <= now)
  if (!candidate) {
    const active = [...heads.values()]
    const scheduled = active.filter((message) => message.status === 'pending' || message.status === 'failed')
      .map((message) => timeValue(message.nextAt, 'message.nextAt'))
    return {
      status: active.length ? 'waiting' : 'empty',
      state,
      message: null,
      nextAt: scheduled.length ? new Date(Math.min(...scheduled)).toISOString() : null,
    }
  }
  const lease = Number(leaseMs)
  if (!Number.isFinite(lease) || lease <= 0) throw new TypeError('leaseMs must be a positive finite number')
  const next = replace(state, candidate.id, {
    status: 'sending',
    attempts: candidate.attempts + 1,
    nextAt: timestamp,
    updatedAt: timestamp,
    leaseUntil: new Date(now + lease).toISOString(),
    ownerId: ownerId === undefined ? null : String(ownerId),
  })
  await persist(next, state, commit)
  const message = next.outbox.find((record) => record.id === candidate.id)
  return { status: 'claimed', state: next, message, nextAt: null }
```

</details>

#### 缺口

- 未发送消息或执行外部仓库写入
  **影响**：实际平台权限和恢复仍独立
  **进一步探讨**：在模拟宿主核对只读事件、忙状态和失败隔离。

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 如何比较对事件的人工筛选与持续监听？

**研究主题**：效果与总成本、采用判断、新假设与验证

#### 完整回答

先用合成无敏感事件作源，测规则分类、投递、不可达和停止。与人工轮询对照耗时、已送达误标、重复通知和遗漏，确认无外部写操作。待验证假设是回执同时展示规则、最终是否入箱和水位变化能减少重复追查。若为保留这些优势仍需人工重复核对全部消息，继续手工筛选。

#### 证据与依据

**依据 1 · 源码核查**：[lib/index.js:6120-6138](https://github.com/MYCF711/dsh-session-superagent/blob/d7dbc5afe72061d566620b65e591a1fc9675f9fe/lib/index.js#L6120-L6138)

不可达的回执归因。

<details>
<summary>查看原文（19行）</summary>

```text
      let decision = resolveTarget(input)
      // 目标可达性校验：以前只按规则算出 targetSessionId 就当作"已路由"，
      // 完全不看那个会话在不在、能不能投递 —— 而 watch_start 会独立拒绝死会话/worker-*/超长 id。
      // 两条判据不一致的后果：事件既不在收件箱、也没有任何 watcher，**凭空消失**，
      // 直接违反工具描述里的 "never silently dropped"（2026-12-02 双盲 A 组 Blocker，Lead 已复现）。
      // 现在：目标不可达 ⇒ 降级成未路由，进收件箱留痕。
      let rejectedTarget = null
      if (decision.targetSessionId) {
        const why = unwakeableTargetReason(ctx, decision.targetSessionId)
        if (why) {
          rejectedTarget = { sessionId: decision.targetSessionId, reason: why }
          // 降级时**必须把原 decision 的其余字段一起带走** —— 双盲核心组 2026-12-04 实测：
          // 只保留 4 个字段会让两件事同时失真：
          //   ① skipped 丢了 → 2.0.73 做的「文本回执显示被跳过的规则」在这条路径上不生效
          //   ② rejectedTarget 没传进 decision → unroutedExplain 走下下策，
          //      回执说「有 2 个候选，但没有任何规则命中」—— 而规则**明明命中了**，
          //      只是目标会话不在了。预设 agent 会照这句错话去「补规则」。
          //   真实环境里「目标会话不存在」比「规则形态不安全」常见得多。
          decision = {
```

</details>

**依据 2 · 源码核查**：[lib/rooms/delivery.js:38-63](https://github.com/MYCF711/dsh-session-superagent/blob/d7dbc5afe72061d566620b65e591a1fc9675f9fe/lib/rooms/delivery.js#L38-L63)

水位按条目变更。

<details>
<summary>查看原文（26行）</summary>

```text
export function commitDeliveryReceipt({ state, listed = [], receipt, at } = {}) {
  const batch = Array.isArray(listed) ? listed.filter(Boolean) : []
  const byKey = new Map(batch.map((record) => [String(record.key), record]))
  const requested = receipt.deliveredKeys === undefined
    ? [...byKey.keys()]
    : (Array.isArray(receipt.deliveredKeys) ? receipt.deliveredKeys.map(String) : [])
  const deliveredKeys = []
  const ignoredKeys = []
  const seen = new Set()
  for (const key of requested) {
    if (seen.has(key)) continue
    seen.add(key)
    if (!byKey.has(key)) { ignoredKeys.push(key); continue }
    deliveredKeys.push(key)
  }
  if (deliveredKeys.length === 0) {
    return { status: 'failed', state, error: 'no valid delivered keys in receipt', deliveredKeys, ignoredKeys }
  }

  let next = state
  const atIso = atTime(at)
  for (const key of deliveredKeys) {
    const record = byKey.get(key)
    next = commitDelivered(next, key, record.cursor, { round: next.round + 1, at: atIso })
  }
  return { status: 'delivered', state: next, deliveredKeys, ignoredKeys }
```

</details>

#### 缺口

- 无真实长时间监控
  **影响**：外部平台限额、模型费用和人工节约未测
  **进一步探讨**：用相同合成仓库事件对照。

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)
