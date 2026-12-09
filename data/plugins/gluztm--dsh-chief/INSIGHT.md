# dsh-chief

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

源码版本：[859a0b2](https://github.com/gluztm/dsh-chief/tree/859a0b2f6465ee4eb76106aa9aa89d5100b65c28)

<!-- BEGIN META -->
[![GitHub ★ 149](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=149&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/gluztm/dsh-chief) [![npm 30d 5,171](https://img.shields.io/static/v1?label=npm+30d&message=5%2C171&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-chief) [![最新发布 2026-12-04](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-04&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-chief)
<!-- END META -->

> **功能**：以根会话为单位为 DSH 长任务提供工作看板、前置保护、顾问与档案。

> **亮点**：[Q01](#research-q01) 将任务看板状态接入会话步进，[Q02](#research-q02) 在同一根会话协调人工裁决与续跑调度。

> **主要限制**：[Q02](#research-q02) 宿主保护、外部进程边界和在途操作仍须分别验证。[Q03](#research-q03) 顾问送模与档案可见范围受配置及宿主影响。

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
  - [Q01 · 普通会话、工作看板与上下文如何接线？](#detail-section-11)
  - [Q02 · 前置保护、宿主权限与停止功能是什么关系？](#detail-section-12)
  - [Q03 · 顾问和档案何时看见哪些内容？](#detail-section-13)
  - [Q04 · 开发者何时值得先观察？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：开发者在 DSH 界面持续推进有明确验收目标的长任务，需要让助手同步任务状态，并在高影响动作前保留人工确认。

人工重复说明计划，在宿主权限对话框确认，手工记录进度和决定。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

**能力**

- **Host 路由**：会话保护和管理接口
- **界面**：会话督导与设置
- **事件监听**：会话步进、提示、动作与停止
- **后台**：续跑、顾问和档案

**流程与依赖**

DSH 宿主会话事件和权限裁决服务用于督导和确认。顾问依赖配置的模型，档案依赖宿主持久化环境，缺失时需要按功能分别判断降级。

在隔离会话配置任务和看板，检查摘要与人工裁决，再观察停止状态和顾问调用量。发生误阻止或跨会话泄露就停用并保存宿主记录。

**效果与成本**

启用和核对需要人工配置。稳定提示和动态摘要可能增加模型上下文，顾问额外调用和持久化占用待测。

已有根会话状态更新、人工确认与受限自动续跑的代码。用户节省工时、错误下降和费用尚无对照。

> **思考**：[Q02](#research-q02) 宿主保护、外部进程边界和在途操作仍须分别验证。[Q03](#research-q03) 顾问送模与档案可见范围受配置及宿主影响。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01) 将任务看板状态接入会话步进，[Q02](#research-q02) 在同一根会话协调人工裁决与续跑调度。

根会话级状态、提示发送前复核和异步顾问限流可从静态实现追踪。宿主入口与执行隔离需要独立验收。

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q02](#research-q02) 宿主保护、外部进程边界和在途操作仍须分别验证。[Q03](#research-q03) 顾问送模与档案可见范围受配置及宿主影响。

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q04](#research-q04) 在隔离宿主先观察合成任务与无副作用工具，保留宿主权限和停止记录。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

首次研究，固定源码静态核查，宿主运行与采用效果待验证。

- 已检查：作者 README、包清单、源码路径 package.json、src/server/core/state-schema.js、src/server/core/runtime-hooks.js、src/server/core/api-routes.js、src/server/board/auto-continue.js、src/server/core/advisor-consult.js、src/server/memory/archive-cabinets.js、src/server/memory/archive-precipitated.js 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：首次固定版本研究，聚焦正常软件交付的督导接线、人工保护、数据和模型边界。
- 下一步：校验固定 Git 工作树与实现引用，未运行插件、模型、服务或宿主。

**分析版本**

- **仓库**：[gluztm/dsh-chief](https://github.com/gluztm/dsh-chief)
- **版本号**：2.4.0（[固定提交 859a0b2](https://github.com/gluztm/dsh-chief/tree/859a0b2f6465ee4eb76106aa9aa89d5100b65c28)）
- **版本日期**：2026-12-07（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q04](#research-q04) 对有清晰验收条件的长任务，提醒和前置确认可能降低漏确认与重复转述，须用同任务对照验证。

校验固定 Git 工作树与实现引用，未运行插件、模型、服务或宿主。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 6 | 1648 | — | — | 44090 |
| .js | source | 148 | 186168 | 173702 | 5387 | — |
| .mjs | source | 3 | 1631 | 1455 | 68 | — |
| .mjs | test | 20 | 17631 | 15656 | 799 | — |

</details>

**活跃度**

[![Issue 未关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/gluztm/dsh-chief/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 8](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=8&color=737b86&logo=github)](https://github.com/gluztm/dsh-chief/issues?q=is%3Aissue+created%3A2026-11-09T02%3A26%3A15.955Z..2026-12-09T02%3A26%3A15.955Z) [![近30天关闭 8](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=8&color=737b86&logo=github)](https://github.com/gluztm/dsh-chief/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-09T02%3A26%3A15.955Z..2026-12-09T02%3A26%3A15.955Z)



统计日期：2026-12-09。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：核查人工督导、改动前保护和会话数据边界能否服务正常软件交付。

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 普通会话、工作看板与上下文如何接线？

**研究主题**：场景与需求、功能与机制、贡献与相对优势

#### 完整回答

采用者是在 DSH 里执行长任务的开发者。启用以根会话为单位，显式设置优先，已保存的旧会话状态可以参与启用判断，其余按全局配置。每步监听等待宿主结果，只在启用根会话读取摘要、构造动态差分并复核发送前状态。稳定前缀和动态差分分别进入上下文。与人工反复转述计划相比，插件将工作状态关联到会话并按事件提供上下文。源代码无法给出实际误同步、节省令牌或跨宿主的缓存表现。

#### 证据与依据

**依据 1 · 源码核查**：[src/server/core/state-schema.js:1084-1107](https://github.com/gluztm/dsh-chief/blob/859a0b2f6465ee4eb76106aa9aa89d5100b65c28/src/server/core/state-schema.js#L1084-L1107)

显式开关与兼容状态

<details>
<summary>查看原文（24行）</summary>

```text
export function isChiefSessionEnabled(state, sessionId = '') {
  const safeState = state && typeof state === 'object' ? state : {}
  const base = safeState.config && typeof safeState.config === 'object' ? safeState.config : {}
  const sid = String(sessionId || '').trim()
  if (!sid || sid === 'global') return Boolean(base.defaultAutoEnableSessions === true)
  const ws = safeState.workspaces && safeState.workspaces[sid] ? safeState.workspaces[sid] : null
  const wsCfg = ws && ws.config && typeof ws.config === 'object' ? ws.config : null
  if (wsCfg && typeof wsCfg.sessionEnabled === 'boolean') {
    return wsCfg.sessionEnabled
  }
  if (wsCfg) return true
  if (
    ws
    && (
      (Array.isArray(ws.chat) && ws.chat.length > 0)
      || (Array.isArray(ws.facts) && ws.facts.length > 0)
      || (Array.isArray(ws.mailbox) && ws.mailbox.length > 0)
      || (Array.isArray(ws.bubbleHarnesses) && ws.bubbleHarnesses.length > 0)
    )
  ) {
    return true
  }
  if (safeState.links && typeof safeState.links === 'object') {
    if (Array.isArray(safeState.links[sid]) && safeState.links[sid].length > 0) return true
```

</details>

**依据 2 · 源码核查**：[src/server/core/runtime-hooks.js:661-695](https://github.com/gluztm/dsh-chief/blob/859a0b2f6465ee4eb76106aa9aa89d5100b65c28/src/server/core/runtime-hooks.js#L661-L695)

宿主决策、摘要与异步状态校验

<details>
<summary>查看原文（35行）</summary>

```text
    ctx.effect(() => ctx.on('agent/pre-step', async ({ agent, signal }, next) => {
      const decision = await next()
      try {
        if (!decision || decision.kind === 'reject' || signal?.aborted || !Array.isArray(decision.messages)) {
          return decision
        }
        const curId = String(agent && agent.id ? agent.id : '').trim()
        if (!curId) return decision
        const rootId = resolveRootSessionId(curId, agent) || curId
        if (!isSessionActive(rootId, agent)) return decision
        const now = Date.now()
        const digest = await buildDigestMessage(agent, curId, now)
        const deltaMsg = await consumePreStepDelta(makeChiefDeps(runtime), agent)
        const digestSeen = getDigestSeenMap()
        const commitNow = Date.now()
        // Recheck after the awaits in case another pre-step already appended this digest.
        const appendDigest = Boolean(
          digest && !isDigestFresh(digestSeen.get(curId), digest.sessionId, digest.hash, digest.hasContent, commitNow),
        )
        const injected = [appendDigest && digest.message, deltaMsg].filter(Boolean)
        if (!injected.length) return decision
        const updatedDecision = { ...decision, messages: [...decision.messages, ...injected] }
        if (appendDigest) {
          touchDigestSeen(digestSeen, curId, {
            sessionId: digest.sessionId,
            hash: digest.hash,
            at: commitNow,
            stepsSince: 0,
          })
        }
        return updatedDecision
      } catch {
        return decision
      }
    }), 'dsh-chief: chief pre-step digest + delta')
```

</details>

**依据 3 · 源码核查**：[src/server/core/runtime-hooks.js:714-727](https://github.com/gluztm/dsh-chief/blob/859a0b2f6465ee4eb76106aa9aa89d5100b65c28/src/server/core/runtime-hooks.js#L714-L727)

开启时固定提示前缀

<details>
<summary>查看原文（14行）</summary>

```text
      spCtx.effect(() => systemPrompt.section({
        name: 'dsh-chief',
        order: -10000,
        interpolate: false,
        text: (promptCtx) => {
          const liveAgent = (promptCtx && promptCtx.agent) || readScopedAgent(spCtx) || null
          const promptSessionId = promptCtx && promptCtx.session && promptCtx.session.id
            ? String(promptCtx.session.id)
            : ''
          const curId = (liveAgent && liveAgent.id ? String(liveAgent.id) : '') || promptSessionId || fallbackAgentId
          const rootId = resolveRootSessionId(curId, liveAgent) || curId
          if (!isSessionActive(rootId, liveAgent)) return ''
          return STABLE_CHIEF_PROMPT_ANCHOR
        },
```

</details>

#### 缺口

- 摘要同步和对话影响
  **影响**：会话控制和提示可用性尚待宿主确认
  **进一步探讨**：用两个合成会话核对启停与重复步骤的状态差分

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 前置保护、宿主权限与停止功能是什么关系？

**研究主题**：缺陷与关键质疑、工程质量与复用、依赖、兼容与流程

#### 完整回答

启用的根会话进入工具前检查，通过宿主连接发起权限裁决，用户决定按检查结果处理。权限失败在检查分支表现为拒绝。停止状态和连续次数上限作用于自动续跑调度，阻塞或取消状态还有各自的退出路径。它适合在正常软件交付中用于人工确认，外部进程隔离和宿主身份管理仍需要执行环境负责。现有静态材料也无法确认所有工具入口和已发起操作的停止范围。

#### 证据与依据

**依据 1 · 源码核查**：[src/server/core/runtime-hooks.js:1287-1295](https://github.com/gluztm/dsh-chief/blob/859a0b2f6465ee4eb76106aa9aa89d5100b65c28/src/server/core/runtime-hooks.js#L1287-L1295)

根会话和保护配置

```text
            const sid = caller && caller.id ? String(caller.id) : ''
            const rootId = resolveRootSessionId(sid, caller) || sid || 'global'
            if (!isSessionActive(rootId, caller)) return next()
            const preState = loadChiefState()
            const preEffCfg = resolveWorkspaceConfig(preState, rootId)
            const safetyGuardEnabled = !(preEffCfg && preEffCfg.tacticalModes && preEffCfg.tacticalModes.safetyGuardEnabled === false)
            const cwd = (sid && getSessionCwd(runtime, sid)) || (rootId !== 'global' && getSessionCwd(runtime, rootId)) || process.cwd()
            const board = rootId && rootId !== 'global' ? boardForSession(boardFileFor(rootId)) : loadBoard(boardFile())
            let verdict = null
```

**依据 2 · 源码核查**：[src/server/core/runtime-hooks.js:1384-1400](https://github.com/gluztm/dsh-chief/blob/859a0b2f6465ee4eb76106aa9aa89d5100b65c28/src/server/core/runtime-hooks.js#L1384-L1400)

工具拦截和人工裁决

<details>
<summary>查看原文（17行）</summary>

```text
              return {
                kind: 'deny',
                reason: `[DSH ${sourceLabel}已拦截] ${verdict.reason}${escalationCue}`,
                info: { stage: verdict.stage, rule: verdict.rule, wallId: verdict.wallId || '' },
              }
            } else if (verdict && verdict.decision === 'ask') {
              const st = loadChiefState()
              const effCfg = resolveWorkspaceConfig(st, rootId)
              const ident = resolveAgentIdentity(runtime, sid, caller)
              const actorName = (ident && ident.self) || 'lead'
              const targetPreview = String(
                (exec.arguments && (exec.arguments.path || exec.arguments.file_path || exec.arguments.command || exec.arguments.cmd))
                || exec.name,
              ).slice(0, 120)
              appendChiefAuditLog(rootId, {
                mode: effCfg.permissionMode || 'advisor',
                stage: verdict.stage || 'guard_wall',
```

</details>

**依据 3 · 源码核查**：[src/server/core/api-routes.js:164-184](https://github.com/gluztm/dsh-chief/blob/859a0b2f6465ee4eb76106aa9aa89d5100b65c28/src/server/core/api-routes.js#L164-L184)

宿主权限裁决失败处理

<details>
<summary>查看原文（21行）</summary>

```text
  function routeTable(runtime) {
    const guard = (req, res) => {
      const connection = runtime.get('connection')
      if (!connection || typeof connection.requestRejection !== 'function') {
        console.warn('[dsh-chief] request guard unavailable; failing closed')
        sendJson(res, 403, { ok: false, error: 'forbidden (guard unavailable)' })
        return false
      }
      try {
        const rejection = connection.requestRejection({ headers: req.headers })
        if (rejection) {
          sendJson(res, rejection, { ok: false, error: rejection === 401 ? 'unauthorized' : 'forbidden' })
          return false
        }
      } catch (err) {
        console.warn('[dsh-chief] request guard check failed; failing closed:', err && err.message ? err.message : err)
        sendJson(res, 403, { ok: false, error: 'forbidden (guard check failed)' })
        return false
      }
      return true
    }
```

</details>

**依据 4 · 源码核查**：[src/server/board/auto-continue.js:596-616](https://github.com/gluztm/dsh-chief/blob/859a0b2f6465ee4eb76106aa9aa89d5100b65c28/src/server/board/auto-continue.js#L596-L616)

续跑停止状态及次数上限

<details>
<summary>查看原文（21行）</summary>

```text
  function schedule(sessionId, trigger, opts = {}) {
    const st = getSessionState(sessionId)
    if (!st) return { scheduled: false, reason: 'invalid-session' }
    const rootId = resolveRootSessionId(sessionId) || sessionId
    if (isChiefStopped(rootId, sessionId)) {
      st.stats.skippedStopped += 1
      cancelPending(sessionId, '助手处于停止状态')
      return { scheduled: false, reason: 'chief-stopped' }
    }
    if (st.consecutive >= maxConsecutive) {
      return { scheduled: false, reason: 'max-consecutive' }
    }

    cancelPending(sessionId)
    const delay = typeof opts.delayMs === 'number' ? Math.max(0, opts.delayMs) : computeDelayMs(st)
    st.stats.scheduled += 1
    st.timer = setTimeout(() => {
      void fire(sessionId, trigger, { detail: opts.detail || '' })
    }, delay)
    if (st.timer && typeof st.timer.unref === 'function') st.timer.unref()
    return { scheduled: true, delayMs: delay, trigger }
```

</details>

**依据 5 · 源码核查**：[src/server/board/auto-continue.js:762-774](https://github.com/gluztm/dsh-chief/blob/859a0b2f6465ee4eb76106aa9aa89d5100b65c28/src/server/board/auto-continue.js#L762-L774)

调度中止处理

<details>
<summary>查看原文（13行）</summary>

```text
        if (parsed.kind === 'aborted' || parsed.nestedKind === 'aborted') {
          st.stats.skippedAborted += 1
          st.consecutive = 0
          st.lastFailure = null
          cancelPending(sessionId, '人工停止回合')
          notifyBlocked(sessionId, rootId, 'turn/end:aborted', 'aborted', '对端回合被中止')
          return { action: 'aborted', scheduled: false }
        }

        if (parsed.kind === 'blocked' || parsed.nestedKind === 'blocked') {
          cancelPending(sessionId, '策略拦截')
          return { action: 'blocked', scheduled: false }
        }
```

</details>

#### 缺口

- 宿主权限覆盖范围
  **影响**：存在入口差异和在途操作影响
  **进一步探讨**：只用无副作用模拟工具检查批准、拒绝、异常与停止

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 顾问和档案何时看见哪些内容？

**研究主题**：功能与机制、工程质量与复用、依赖、兼容与流程、效果与总成本

#### 完整回答

顾问依赖根会话启用、选择和限流。进入执行时由任务目标、相关历史和计划等构造送模信息，可携带图片，并有裁剪、超时和取消逻辑。顾问不可用后主线程可继续工作，宿主权限裁决独立处理。档案路径按根会话查找和筛选，冷数据读取有额外权限判断。模型服务、日志和持久化运维边界取决于部署，源码仅支持具体分支的约束。

#### 证据与依据

**依据 1 · 源码核查**：[src/server/core/advisor-consult.js:50-70](https://github.com/gluztm/dsh-chief/blob/859a0b2f6465ee4eb76106aa9aa89d5100b65c28/src/server/core/advisor-consult.js#L50-L70)

冷却与频次上限

<details>
<summary>查看原文（21行）</summary>

```text
const CONSULT_SAME_STAGE_COOLDOWN_MS = 25_000
const CONSULT_WINDOW_MS = 300_000
const CONSULT_WINDOW_MAX = 4
const CONSULT_TRACKER_CAP = 128
const consultRateTracker = new Map()
const activeConsults = new Map()

function checkConsultThrottle(rootId, stage, now = Date.now()) {
  const entry = consultRateTracker.get(rootId)
  if (!entry) return { throttled: false }
  const cutoff = now - CONSULT_WINDOW_MS
  entry.timestamps = entry.timestamps.filter(ts => ts > cutoff)
  const lastStageAt = Number(entry.lastByStage && entry.lastByStage[stage]) || 0
  if (lastStageAt > 0 && now - lastStageAt < CONSULT_SAME_STAGE_COOLDOWN_MS) {
    const remainSec = Math.max(1, Math.ceil((CONSULT_SAME_STAGE_COOLDOWN_MS - (now - lastStageAt)) / 1000))
    return { throttled: true, reason: `same_stage_cooldown_${remainSec}s` }
  }
  if (entry.timestamps.length >= CONSULT_WINDOW_MAX) {
    return { throttled: true, reason: `window_limit_${entry.timestamps.length}/${CONSULT_WINDOW_MAX}` }
  }
  return { throttled: false }
```

</details>

**依据 2 · 源码核查**：[src/server/core/advisor-consult.js:212-258](https://github.com/gluztm/dsh-chief/blob/859a0b2f6465ee4eb76106aa9aa89d5100b65c28/src/server/core/advisor-consult.js#L212-L258)

会话前提与终止开关

<details>
<summary>查看原文（47行）</summary>

```text
  const rawSid = String(sessionId || (callerAgent && callerAgent.id) || '').trim()
  const rootId = (deps && typeof deps.resolveRootSessionId === 'function' ? deps.resolveRootSessionId(rawSid, callerAgent) : '') || rawSid
  if (!rootId || rootId === 'global') {
    return stripUndefinedDeep({ ok: false, error: '当前会话尚未绑定具体工作区，无法发起顾问会诊。' })
  }
  const state = loadChiefState()
  if (!isChiefSessionEnabled(state, rootId)) {
    return stripUndefinedDeep({ ok: false, error: '当前会话尚未启用助手，已保持 0 字节隔离，无法发起顾问会诊。' })
  }

  const rawStage = String(stage || '').trim()
  const cleanStage = Object.prototype.hasOwnProperty.call(ADVISOR_CONSULT_STAGES, rawStage) ? rawStage : 'general'
  const stageLabel = ADVISOR_CONSULT_STAGES[cleanStage]

  const ws = (state.workspaces && state.workspaces[rootId]) || null
  const effCfg = resolveWorkspaceConfig(state, rootId)
  const explicitRef = String(effCfg.modelRef || '').trim()
  const hasExplicitAdvisor = Boolean(explicitRef)
  const leadModelRef = sessionModelRef(deps, rawSid || rootId) || String((ws && ws.config && ws.config.followModelRef) || '').trim()
  const sameAsLeadModel = !hasExplicitAdvisor || Boolean(leadModelRef && leadModelRef === explicitRef)
  const uiLang = effCfg.uiLang === 'en' ? 'en' : 'zh'
  const permMode = normalizePermissionMode(effCfg.permissionMode, {
    requireAck: true,
    hasChiefRiskAck: hasValidChiefRiskAck(ws),
  })

  if (effCfg.advisorEnabled === false) {
    return stripUndefinedDeep({
      ok: true,
      available: false,
      disabledBy: 'global',
      stage: cleanStage,
      stageLabel,
      sameAsLeadModel,
      advice: '全局顾问总开关当前已关闭（各对话原本选好的顾问模型均已保留，重新开启即可恢复），请主模型按当前实证自行判断继续。',
    })
  }
  if (effCfg.advisorDisabled === true) {
    return stripUndefinedDeep({
      ok: true,
      available: false,
      disabledBy: 'session',
      stage: cleanStage,
      stageLabel,
      sameAsLeadModel,
      advice: '当前对话已单独选为「无（停用顾问）」，不影响其它对话。请主模型按当前实证自行判断继续。',
    })
```

</details>

**依据 3 · 源码核查**：[src/server/core/advisor-consult.js:339-361](https://github.com/gluztm/dsh-chief/blob/859a0b2f6465ee4eb76106aa9aa89d5100b65c28/src/server/core/advisor-consult.js#L339-L361)

送模信息的构造范围

<details>
<summary>查看原文（23行）</summary>

```text
  const bounds = (board && board.bounds) || { allowed: [], forbidden: [], notes: [] }
  const planSteps = Array.isArray(board && board.plan) ? board.plan : []
  const safeQuestion = clamp(scrubExternalMemoryText(String(question || '').trim()), 600)
  const safeObjective = board && board.objective ? clamp(scrubExternalMemoryText(board.objective), 320) : ''
  const safeInitial = digest && digest.initialUserPrompt ? scrubExternalMemoryText(digest.initialUserPrompt) : ''
  const safeLatest = digest && digest.latestUserPrompt ? scrubExternalMemoryText(digest.latestUserPrompt) : ''
  const safeDigestText = digest && digest.text ? clamp(scrubExternalMemoryText(digest.text), tierSpec.maxChars) : ''
  const sendImages = (allowVision && digest && Array.isArray(digest.imageBlocks)) ? digest.imageBlocks : []

  const consultPrompt = [
    `会诊阶段：${stageLabel} (${cleanStage}) · 上下文窗口：${tierSpec.labelZh} (${tierSpec.id}) · 期望输出语言：${uiLang === 'en' ? 'English' : '简体中文'}`,
    `工作区核心目标：${safeObjective || '（未锁定目标，请对照下方原始诉求核验）'}`,
    ...(safeInitial && safeInitial !== safeLatest
      ? [`会话首条原始任务（初心基线）：${safeInitial}${digest && digest.omittedMsgCount > 0 ? `（中间已省略约 ${digest.omittedMsgCount} 条较早消息）` : ''}`]
      : []),
    ...(safeLatest ? [`最新用户原始诉求：${safeLatest}`] : []),
    `主代理本次具体咨询关注点：${safeQuestion || '请按当前所处阶段帮忙核对需求遗漏、潜在风险及立即可执行的验证方法。'}`,
    `当前计划进度：${planSteps.length ? planSteps.slice(0, 12).map((s, i) => `${i + 1}.${s.done ? '[✓]' : '[ ]'} ${clamp(scrubExternalMemoryText(s.text), 60)}`).join('；') : '（空）'}`,
    `当前边界约定：禁止[${(bounds.forbidden || []).map(x => scrubExternalMemoryText(x)).join('；') || '无'}] | 必做[${(bounds.allowed || []).map(x => scrubExternalMemoryText(x)).join('；') || '无'}] | 注意[${(bounds.notes || []).map(x => scrubExternalMemoryText(x)).join('；') || '无'}]`,
    ...(sendImages.length > 0 ? [`附带对话截图：已透传最近 ${sendImages.length} 张对话图片/报错截图供视觉核验。`] : []),
    ...(prevConsultText ? [`上一次顾问会诊结论（请追踪主代理采纳或偏差情况）：\n${prevConsultText}`] : []),
    ...(safeDigestText ? [`最近对话与工具结果摘要：\n${safeDigestText}`] : ['最近对话摘要：（调用方未附带会话历史，请重点结合问题与目标给建议）']),
  ].join('\n\n')
```

</details>

**依据 4 · 源码核查**：[src/server/core/advisor-consult.js:398-425](https://github.com/gluztm/dsh-chief/blob/859a0b2f6465ee4eb76106aa9aa89d5100b65c28/src/server/core/advisor-consult.js#L398-L425)

模型调用、输出上限与取消

<details>
<summary>查看原文（28行）</summary>

```text
  let llmErr = ''
  try {
    llmRes = await callChiefLlm(deps, {
      sessionId: rootId,
      reasonKind: 'advisor_consult',
      system: ADVISOR_CONSULT_SYSTEM,
      prompt: consultPrompt,
      userText: safeQuestion || safeLatest || safeObjective || stageLabel,
      maxTokens: 900,
      imageBlocks: sendImages,
      allowTextFallbackOnVisionMiss: true,
      allowFollowFallback: !hasExplicitAdvisor,
      timeoutMs: effectiveTimeoutMs,
      signal: controller.signal,
    })
    if (!llmRes || !llmRes.ok) {
      llmErr = (llmRes && llmRes.error) || 'advisor_unavailable'
    }
  } catch (err) {
    llmErr = String((err && err.message) || err || 'advisor_unavailable')
  } finally {
    if (signal && typeof signal.removeEventListener === 'function') {
      signal.removeEventListener('abort', onExternalAbort)
    }
    const curActive = activeConsults.get(rootId)
    if (curActive && curActive.id === consultId) {
      activeConsults.delete(rootId)
    }
```

</details>

**依据 5 · 源码核查**：[src/server/core/advisor-consult.js:482-505](https://github.com/gluztm/dsh-chief/blob/859a0b2f6465ee4eb76106aa9aa89d5100b65c28/src/server/core/advisor-consult.js#L482-L505)

不可用时的回执

<details>
<summary>查看原文（24行）</summary>

```text
  const rawReply = llmRes && llmRes.ok ? String(llmRes.text || '').trim() : ''
  if (!rawReply) {
    const safeReason = clamp(scrubExternalMemoryText(llmErr || 'advisor_unavailable'), 140)
    const isTimeout = elapsedMs >= effectiveTimeoutMs - 500 || /timeout|timed\s*out/i.test(safeReason)
    const failAdvice = isTimeout
      ? '顾问已达单次 5 分钟等待上限并自动结束，请主模型按当前实证继续工作，切勿阻塞等待。'
      : '顾问暂不可用（模型未响应或触发预算熔断），请主模型按当前实证自行判断并继续工作，切勿阻塞等待。'
    appendConsultRecordToWorkspace(rootId, {
      id: consultId,
      turn: turnNum,
      stage: cleanStage,
      stageLabel,
      modelRef: displayRef,
      modelLabel,
      status: 'unavailable',
      question: safeQuestion,
      advice: failAdvice,
      imageCount: sendImages.length,
      contextTier: tierSpec.id,
      startedAt,
      finishedAt,
      elapsedMs,
      reason: safeReason,
    })
```

</details>

**依据 6 · 源码核查**：[src/server/memory/archive-cabinets.js:238-267](https://github.com/gluztm/dsh-chief/blob/859a0b2f6465ee4eb76106aa9aa89d5100b65c28/src/server/memory/archive-cabinets.js#L238-L267)

根会话档案查找

<details>
<summary>查看原文（30行）</summary>

```text
    // 3B. STRICT SESSION-ISOLATED WORKING CABINET (`sess:<rootSessionId>`):
    // Working cabinets are strictly 1-to-1 with ONE root conversation (never shared across sessions!).
    if (sessKey) {
      if (!reg.sessions[sessKey]) {
        const now = Date.now()
        const defaultCabId = sessionCabinetId(opts.rootSessionId)
        const cabFile = cabinetFilePath(defaultCabId, opts.customSharedBoardFile)
        if (!fs.existsSync(cabFile)) {
          const ownItems = claimSessionOwnLegacyItems(reg, projectKey, opts.rootSessionId, opts)
          atomicWriteJson(cabFile, normalizeArchiveStore({
            cabinetId: defaultCabId,
            cabinetName: '本对话工作档案柜',
            projectKey,
            items: ownItems,
          }))
        }
        reg.sessions[sessKey] = {
          sessionKey: sessKey,
          rootSessionId: opts.rootSessionId,
          projectKey,
          cwd: opts.cwd,
          activeCabinetId: defaultCabId,
          cabinets: [
            {
              id: defaultCabId,
              name: '本对话工作档案柜',
              projectKey,
              rootSessionId: opts.rootSessionId,
              cwd: opts.cwd,
              createdAt: now,
```

</details>

**依据 7 · 源码核查**：[src/server/memory/archive-precipitated.js:198-205](https://github.com/gluztm/dsh-chief/blob/859a0b2f6465ee4eb76106aa9aa89d5100b65c28/src/server/memory/archive-precipitated.js#L198-L205)

冷档案权限与会话约束

```text
export function getFlippedOutPrecipitatedForSession(projectKey = 'proj-default', rootSessionId = '', hasExplicitFlipOutFlag = false, targetOpt) {
  if (!hasExplicitFlipOutFlag || !str(rootSessionId, '').trim()) {
    return []
  }
  const sid = str(rootSessionId, '').trim()
  const store = loadPrecipitatedStoreRaw(projectKey, targetOpt)
  return store.items.filter(it => Array.isArray(it.flippedOutSessions) && it.flippedOutSessions.includes(sid))
}
```

#### 缺口

- 不同配置的送模、日志和存储状态
  **影响**：数据责任与额外开支无法量化
  **进一步探讨**：在隔离环境使用合成信息核对送模字段、跨会话可见和清理

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 开发者何时值得先观察？

**研究主题**：新假设与验证、采用判断、效果与总成本

#### 完整回答

有明确交付目标的长任务适合比较人工复述计划与启用督导后的结果。先在隔离宿主使用两个合成会话和无副作用工具，比较看板状态、错误拒绝、停止时已排队动作以及顾问调用量。只有在同一任务对照中减少重复解释且保留人工确认时，才有依据扩大采用。出现误拦截、任务状态泄漏或未达预期的续跑时应停止观察并检查宿主和会话设置。

#### 证据与依据

**依据 1 · 源码核查**：[src/server/core/runtime-hooks.js:1014-1044](https://github.com/gluztm/dsh-chief/blob/859a0b2f6465ee4eb76106aa9aa89d5100b65c28/src/server/core/runtime-hooks.js#L1014-L1044)

活动状态和看板心跳

<details>
<summary>查看原文（31行）</summary>

```text
    ctx.effect(() => ctx.on('agent/turn-stopping', payload => {
      let id = ''
      try {
        const agent = payload && payload.agent
        id = agent && agent.id ? String(agent.id) : ''
        if (!id) return
        const turnRootId = resolveRootSessionId(id, agent) || id
        if (!isSessionActive(turnRootId, agent)) return

        const turn = Number(payload && payload.turn)
        const file = boardFileFor(id)

        // One critical section: heartbeat, memory line and the guard verdict all
        // read and rewrite the same board, so a route landing mid-way must not be
        // able to overwrite any of them.
        withBoardLock(file, () => {
          const board = loadBoard(file)

          // Heartbeat, inlined so the three edits share one load and one save.
          try {
            const entry = board.sessions[id] || { lastSeen: 0, cwd: '', turns: 0 }
            entry.lastSeen = nowMs()
            entry.turns = (entry.turns || 0) + 1
            const resolvedCwd = getSessionCwd(runtime, id)
            if (resolvedCwd) entry.cwd = resolvedCwd
            board.sessions[id] = entry
            const ids = Object.keys(board.sessions)
            if (ids.length > 40) {
              ids.sort((a, b) => (board.sessions[a].lastSeen || 0) - (board.sessions[b].lastSeen || 0))
              for (const stale of ids.slice(0, ids.length - 40)) delete board.sessions[stale]
            }
```

</details>

**依据 2 · 源码核查**：[src/server/board/auto-continue.js:596-616](https://github.com/gluztm/dsh-chief/blob/859a0b2f6465ee4eb76106aa9aa89d5100b65c28/src/server/board/auto-continue.js#L596-L616)

停止续跑与上限

<details>
<summary>查看原文（21行）</summary>

```text
  function schedule(sessionId, trigger, opts = {}) {
    const st = getSessionState(sessionId)
    if (!st) return { scheduled: false, reason: 'invalid-session' }
    const rootId = resolveRootSessionId(sessionId) || sessionId
    if (isChiefStopped(rootId, sessionId)) {
      st.stats.skippedStopped += 1
      cancelPending(sessionId, '助手处于停止状态')
      return { scheduled: false, reason: 'chief-stopped' }
    }
    if (st.consecutive >= maxConsecutive) {
      return { scheduled: false, reason: 'max-consecutive' }
    }

    cancelPending(sessionId)
    const delay = typeof opts.delayMs === 'number' ? Math.max(0, opts.delayMs) : computeDelayMs(st)
    st.stats.scheduled += 1
    st.timer = setTimeout(() => {
      void fire(sessionId, trigger, { detail: opts.detail || '' })
    }, delay)
    if (st.timer && typeof st.timer.unref === 'function') st.timer.unref()
    return { scheduled: true, delayMs: delay, trigger }
```

</details>

**依据 3 · 源码核查**：[src/server/core/advisor-consult.js:50-70](https://github.com/gluztm/dsh-chief/blob/859a0b2f6465ee4eb76106aa9aa89d5100b65c28/src/server/core/advisor-consult.js#L50-L70)

顾问频率约束

<details>
<summary>查看原文（21行）</summary>

```text
const CONSULT_SAME_STAGE_COOLDOWN_MS = 25_000
const CONSULT_WINDOW_MS = 300_000
const CONSULT_WINDOW_MAX = 4
const CONSULT_TRACKER_CAP = 128
const consultRateTracker = new Map()
const activeConsults = new Map()

function checkConsultThrottle(rootId, stage, now = Date.now()) {
  const entry = consultRateTracker.get(rootId)
  if (!entry) return { throttled: false }
  const cutoff = now - CONSULT_WINDOW_MS
  entry.timestamps = entry.timestamps.filter(ts => ts > cutoff)
  const lastStageAt = Number(entry.lastByStage && entry.lastByStage[stage]) || 0
  if (lastStageAt > 0 && now - lastStageAt < CONSULT_SAME_STAGE_COOLDOWN_MS) {
    const remainSec = Math.max(1, Math.ceil((CONSULT_SAME_STAGE_COOLDOWN_MS - (now - lastStageAt)) / 1000))
    return { throttled: true, reason: `same_stage_cooldown_${remainSec}s` }
  }
  if (entry.timestamps.length >= CONSULT_WINDOW_MAX) {
    return { throttled: true, reason: `window_limit_${entry.timestamps.length}/${CONSULT_WINDOW_MAX}` }
  }
  return { throttled: false }
```

</details>

#### 缺口

- 同条件的用户结果
  **影响**：收益、模型额外成本和停止响应都缺实测
  **进一步探讨**：运行两个合成会话进行同任务对照并保留宿主记录

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)
