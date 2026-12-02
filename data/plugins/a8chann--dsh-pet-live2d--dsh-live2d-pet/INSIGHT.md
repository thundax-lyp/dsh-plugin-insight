# DSH Live2D Pet

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)

源码版本：[b313f4a](https://github.com/A8Chann/dsh-pet-live2d/tree/b313f4a200331101df4aaadcd6f14f5e63d693d9/dsh-live2d-pet)

<!-- BEGIN META -->
[![GitHub ★ 83](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=83&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/A8Chann/dsh-pet-live2d) [![npm 30d 11,943](https://img.shields.io/static/v1?label=npm+30d&message=11%2C943&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-pet-live2d) [![最新发布 2026-11-18](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-18&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-pet-live2d)
<!-- END META -->

> **功能**：将 DSH 会话活动映射成 Live2D 角色状态，并支持独立声音管理。

> **亮点**：把工具活动、等待、完成和失败映射给角色，当前另有用户声音库，见 [Q01](#research-q01)、[Q03](#research-q03)。

> **主要限制**：完成声音可以包含 blocked 或未知原因，不能按声判断任务通过，见 [Q02](#research-q02)。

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
  - [Q01 · 什么时候角色提示比一直看面板有用？](#detail-section-11)
  - [Q02 · 哪些完成提示可能误读？](#detail-section-12)
  - [Q03 · 新版声音库和部署引入什么？](#detail-section-13)
  - [Q04 · 怎样试用和退出？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：同时观察多个会话的开发者，用角色辅助听见结束或失败。

继续看 DSH 原生会话与通知。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 | 
 | --- | --- | --- | 
 | 角色状态 | 辅助看会话 | 非验收结果 | 
 | 声音库 | 管理自有提醒声音 | 本机路由需核对 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 | 
 | --- | --- | --- | --- | 
 | 兼容 Web 宿主及角色资源 | 必需 | 呈现角色和事件 | 退回原生 | 
 | 桌面平台子包 | 可选 | 运行页面外角色 | 找不到时仅页面 | 

#### 启动步骤

 | 步骤 | 执行者与动作 | 成功判据或失败处理 | 
 | --- | --- | --- | 
 | 准备 | 仅开启页面角色 | 区分预期提示 | 
 | 核对 | 对照真正成功和取消 | 原状态为准 | 
 | 退出 | 关闭角色／声音 | 复核后台及设置 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 | 
 | --- | --- | --- | --- | 
 | 首次 | 角色资源 | 查兼容 | 时间未知 | 
 | 持续 | 页面和可选桌面进程 | 管理声音 | 性能未知 | 
 | 退出 | 默认宿主通知 | 核对声音保留 | 持久文件独立 | 

#### 效果

 | 效果项 | 当前证据支持 | 尚不能确定 | 
 | --- | --- | --- | 
 | 状态提示 | 按事件折叠 | 真实误判 | 
 | 音频 | 本地库防御与用户持久化 | 部署隔离 |

> **思考**：完成声音可以包含 blocked 或未知原因，不能按声判断任务通过，见 [Q02](#research-q02)。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：把工具活动、等待、完成和失败映射给角色，当前另有用户声音库，见 [Q01](#research-q01)、[Q03](#research-q03)。

事件折叠和用户声音分别管理，需分别验收。

<a id="detail-section-5"></a>

### 1.4 主要限制

完成声音可以包含 blocked 或未知原因，不能按声判断任务通过，见 [Q02](#research-q02)。

<a id="detail-section-6"></a>

### 1.5 使用建议

先用普通页面角色验证一次结果提示。[Q04](#research-q04) 若会话归属或声音可控性不清，回原生通知。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

只读固定组件，未运行宿主、系统声音或桌面进程。

- 已检查：作者 README、包清单、源码路径 dsh-live2d-pet/lib/index.js、dsh-live2d-pet/package.json 及固定范围 inventory；组件：dsh-live2d-pet。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：实际子组件、宿主事件和声音媒体边界。
- 下一步：对照原生和角色提示，检查非完成状态。

**分析版本**

- **仓库**：[A8Chann/dsh-pet-live2d](https://github.com/A8Chann/dsh-pet-live2d)
- **版本号**：3.7.0（[固定提交 b313f4a](https://github.com/A8Chann/dsh-pet-live2d/tree/b313f4a200331101df4aaadcd6f14f5e63d693d9)）
- **版本日期**：2026-11-18（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

比较同批会话的错认、打扰与漏判，见 [Q04](#research-q04)。

对照原生和角色提示，检查非完成状态。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 6 | 1537 | — | — | 24692 |
| .js | source | 7 | 15319 | 10168 | 4566 | — |
| .ts | source | 1 | 32 | 18 | 13 | — |

</details>

**活跃度**

Issue 活跃度数据暂未获取（查询日期：2026-12-02），可前往 [GitHub Issues](https://github.com/A8Chann/dsh-pet-live2d/issues) 查看。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：操作者能否少盯着界面，又知道声音代表哪种会话结果？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 什么时候角色提示比一直看面板有用？

**研究主题**：场景与需求、贡献与相对优势

#### 完整回答

角色监听运行、等待与落盘结束状态，经 Web 呈现。适合作为并行会话的第二提示，原生页面保留任务详细结果，声音不能代替。

#### 证据与依据

**依据 1 · 源码核查**：[dsh-live2d-pet/lib/index.js:1699-1739](https://github.com/A8Chann/dsh-pet-live2d/blob/b313f4a200331101df4aaadcd6f14f5e63d693d9/dsh-live2d-pet/lib/index.js#L1699-L1739)

宿主阶段。

<details>
<summary>查看原文（41行）</summary>

```text
    if (status === 'running') {
      const key = sessionKeyOf(agent)
      ranSessions.add(key)
      erredSessions.delete(key)
      cancelCelebration(key) // 新一轮开始：只取消这个会话的待庆祝
      hub.set('thinking', '')
      hub.notify('thinking', '', key)
      return
    }
    if (status !== 'idle') return
    const key = sessionKeyOf(agent)
    if (!ranSessions.delete(key)) { // 插件加载时就空闲的会话：不庆祝
      if (hub.phase !== 'done') hub.set('idle', '')
      return
    }
    const reason = lastTurnReason(agent)
    const wasError = erredSessions.delete(key)
    if (isAbnormalReason(reason)) {
      if (isUserAbort(reason)) {
        hub.set('idle', '')  // 用户主动中止：安静归位
      } else {
        hub.set('failed', '')                    // 出错 / 中断 / 超长：判失败，不庆祝
        hub.notify('failed', '', key)
      }
      return
    }
    if (reason === undefined && wasError) {         // 旧宿主无 reason，但本轮见过 agent/error
      hub.set('failed', '')
      hub.notify('failed', '', key)
      return
    }
    // completed / blocked / 未知：按完成处理（延迟 + 可取消）
    if (hub.phase !== 'done') hub.set('idle', '')
    scheduleCelebration(agent)
  })
  // 只记错误信号，不立刻切 failed —— 让「被重试挽回」的轮次能安静走到完成，不误报。
  on('agent/error', (payload) => { erredSessions.add(sessionKeyOf(payload?.agent)) })
  // approval/request is a waterfall event: it MUST resume the chain.
  on('approval/request', (_request, next) => {
    hub.set('waiting', '')
    return typeof next === 'function' ? next() : undefined
```

</details>

**依据 2 · 源码核查**：[dsh-live2d-pet/lib/index.js:2181-2186](https://github.com/A8Chann/dsh-pet-live2d/blob/b313f4a200331101df4aaadcd6f14f5e63d693d9/dsh-live2d-pet/lib/index.js#L2181-L2186)

挂载事件。

```text
export function apply(ctx) {
  const hub = new ActivityHub()
  attachActivityEvents(ctx, hub, () => {
    try { return readSettings(dshHome()).overrides?.notify?.scope ?? 'wait' } catch { return 'wait' }
  })
  ctx.effect(() => () => hub.dispose(), 'live2d-pet: activity hub')
```

#### 缺口

- 真实漏提醒未测
  **影响**：只辅助观察
  **进一步探讨**：比较同一任务

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 哪些完成提示可能误读？

**研究主题**：功能与机制、缺陷与关键质疑

#### 完整回答

新一轮开始清对应会话挂起提醒。主动取消安静归位；明确异常会提示失败；没有原因但观察到错误也记失败。最终分支将 completed、blocked、未知送庆祝。非仅主范围时可能等进程内子会话计数，不能保证严格归属于对应主任务。

#### 证据与依据

**依据 1 · 源码核查**：[dsh-live2d-pet/lib/index.js:1585-1594](https://github.com/A8Chann/dsh-pet-live2d/blob/b313f4a200331101df4aaadcd6f14f5e63d693d9/dsh-live2d-pet/lib/index.js#L1585-L1594)

活动集合。

<details>
<summary>查看原文（10行）</summary>

```text
  let activeSubagents = 0       // 正在跑的子代理数（子会话聚合：等它们全完再庆祝）
  const runningSubagents = new Set()
  const pendingCelebrateSessions = new Set() // 主回合已结束、但被子代理挡住的待庆祝（按会话）
  const celebrateTimers = new Map()          // 每个会话独立的完成防抖计时器
  // 这两个状态必须**按会话**记：多会话同时跑时，A 会话的 running 不能代表 B 会话跑过，
  // A 会话的 error 也不能让 B 会话在缺 reason 时被误判失败。
  const ranSessions = new Set()     // 上电后真的跑过一轮的会话（加载即空闲不庆祝）
  const erredSessions = new Set()   // 本轮出现过 agent/error（仅当 turn/end 缺 reason 时兜底判失败）
  /** 会话键：优先 agent id，拿不到时退回 session id（最后才用 'main'）。 */
  const sessionKeyOf = (agent) => agent?.id ?? agent?.session?.id ?? 'main'
```

</details>

**依据 2 · 源码核查**：[dsh-live2d-pet/lib/index.js:1651-1669](https://github.com/A8Chann/dsh-pet-live2d/blob/b313f4a200331101df4aaadcd6f14f5e63d693d9/dsh-live2d-pet/lib/index.js#L1651-L1669)

延迟和子会话聚合。

<details>
<summary>查看原文（19行）</summary>

```text
  const DONE_DEBOUNCE_MS = 450
  // 提醒范围 = 'main' 时不等子会话（主会话一结束就庆祝）；其余范围沿用子会话聚合。
  const scopeIsMainOnly = () => {
    try { return typeof getScope === 'function' && getScope() === 'main' } catch { return false }
  }
  const scheduleCelebration = (agent) => {
    const agentId = sessionKeyOf(agent)
    if (!scopeIsMainOnly() && activeSubagents > 0) { pendingCelebrateSessions.add(agentId); return }
    if (inboxBusy(agent)) return // 还有排队输入：这一轮不是真正的结束
    const previous = celebrateTimers.get(agentId)
    if (previous !== undefined) clearTimeout(previous)
    const timer = setTimeout(() => {
      celebrateTimers.delete(agentId)
      if (!scopeIsMainOnly() && activeSubagents > 0) { pendingCelebrateSessions.add(agentId); return }
      hub.celebrate()
      hub.notify('done', '', agentId)
    }, DONE_DEBOUNCE_MS)
    celebrateTimers.set(agentId, timer)
    timer?.unref?.()
```

</details>

**依据 3 · 源码核查**：[dsh-live2d-pet/lib/index.js:1699-1732](https://github.com/A8Chann/dsh-pet-live2d/blob/b313f4a200331101df4aaadcd6f14f5e63d693d9/dsh-live2d-pet/lib/index.js#L1699-L1732)

结果折叠。

<details>
<summary>查看原文（34行）</summary>

```text
    if (status === 'running') {
      const key = sessionKeyOf(agent)
      ranSessions.add(key)
      erredSessions.delete(key)
      cancelCelebration(key) // 新一轮开始：只取消这个会话的待庆祝
      hub.set('thinking', '')
      hub.notify('thinking', '', key)
      return
    }
    if (status !== 'idle') return
    const key = sessionKeyOf(agent)
    if (!ranSessions.delete(key)) { // 插件加载时就空闲的会话：不庆祝
      if (hub.phase !== 'done') hub.set('idle', '')
      return
    }
    const reason = lastTurnReason(agent)
    const wasError = erredSessions.delete(key)
    if (isAbnormalReason(reason)) {
      if (isUserAbort(reason)) {
        hub.set('idle', '')  // 用户主动中止：安静归位
      } else {
        hub.set('failed', '')                    // 出错 / 中断 / 超长：判失败，不庆祝
        hub.notify('failed', '', key)
      }
      return
    }
    if (reason === undefined && wasError) {         // 旧宿主无 reason，但本轮见过 agent/error
      hub.set('failed', '')
      hub.notify('failed', '', key)
      return
    }
    // completed / blocked / 未知：按完成处理（延迟 + 可取消）
    if (hub.phase !== 'done') hub.set('idle', '')
    scheduleCelebration(agent)
```

</details>

#### 缺口

- 真实多会话和缺事件未验
  **影响**：勿将提示当通过
  **进一步探讨**：比对原生日志

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 新版声音库和部署引入什么？

**研究主题**：工程质量与复用、依赖、兼容与流程、效果与总成本

#### 完整回答

独立声音库读取与更新涉及本地资产。运行有回环、Host、Origin（存在时）与请求类型检查，内置声音不能按用户文件路径删改。实际共享部署的授权仍须确认。Web 功能可在缺平台二进制时独立评估，桌面及音频资源成本未测。

#### 证据与依据

**依据 1 · 源码核查**：[dsh-live2d-pet/lib/index.js:1216-1266](https://github.com/A8Chann/dsh-pet-live2d/blob/b313f4a200331101df4aaadcd6f14f5e63d693d9/dsh-live2d-pet/lib/index.js#L1216-L1266)

实际声音库防御。

<details>
<summary>查看原文（51行）</summary>

```text
function soundsRoute(home) {
  return {
    kind: 'prefix',
    path: API + '/sounds',
    handler: async (request, response) => {
      const fail = (status, error) => sendJson(response, status, { ok: false, error })
      if (!loopbackOnly(request)) return fail(403, 'forbidden')
      let parts
      try {
        parts = segmentsAfter(new URL(request.url ?? '/', 'http://pet.local').pathname, API + '/sounds')?.map(decodeURIComponent)
      } catch {
        return fail(400, 'invalid-path')
      }
      if (parts === undefined || parts.length < 1 || parts.length > 2) return fail(404, 'not-found')
      const [petId, soundId] = parts
      if (!/^[A-Za-z0-9_-]{1,64}$/.test(petId)
        || (soundId !== undefined && !/^[A-Za-z0-9_-]{1,64}$/.test(soundId))) return fail(404, 'not-found')
      const pet = buildCatalog().find((candidate) => candidate.id === petId)
      if (pet === undefined) return fail(404, 'not-found')
      const isBuiltin = (id) => pet.voices.some((voice) => voice.id === id)
      const respondList = () => {
        const next = buildCatalog().find((candidate) => candidate.id === petId) ?? pet
        return sendJson(response, 200, { ok: true, sounds: next.soundLibrary })
      }

      if (request.method === 'GET' || request.method === 'HEAD') {
        if (soundId !== undefined) return fail(405, 'method-not-allowed')
        return sendJson(response, 200, { ok: true, sounds: pet.soundLibrary })
      }

      if (request.method === 'DELETE') {
        if (soundId === undefined) return fail(405, 'method-not-allowed')
        const guard = mutationGuard(request, false)
        if (guard !== undefined) return fail(403, guard)
        if (isBuiltin(soundId)) return fail(403, 'builtin-sound')
        try {
          if (!deleteLibrarySound(home, petId, soundId)) return fail(404, 'not-found')
        } catch {
          return fail(500, 'write-failed')
        }
        return respondList()
      }

      if (request.method !== 'POST') return fail(405, 'method-not-allowed')
      const guard = mutationGuard(request, true)
      if (guard !== undefined) return fail(403, guard)
      if (soundId !== undefined && isBuiltin(soundId)) return fail(403, 'builtin-sound')
      const body = await readJsonBody(request, MAX_SOUND_BODY)
      if (body.error !== undefined) return fail(body.error === 'too-large' ? 413 : 400, body.error)
      const parsed = body.parsed
      if (parsed === null || typeof parsed !== 'object' || Array.isArray(parsed)) return fail(400, 'bad-body')
```

</details>

**依据 2 · 源码核查**：[dsh-live2d-pet/lib/index.js:2089-2098](https://github.com/A8Chann/dsh-pet-live2d/blob/b313f4a200331101df4aaadcd6f14f5e63d693d9/dsh-live2d-pet/lib/index.js#L2089-L2098)

写入保护条件。

<details>
<summary>查看原文（10行）</summary>

```text
/**
 * 会写本地文件的请求必须同时满足：可信 Host、同源（若有 Origin）、声明 JSON。
 * `needJson = false` 给 DELETE 用（它没有请求体）。
 */
function mutationGuard(request, needJson = true) {
  if (!trustedSoundHost(request)) return 'untrusted-host'
  const origin = request.headers.origin
  if (typeof origin === 'string' && origin !== `http://${request.headers.host}` && origin !== `https://${request.headers.host}`) return 'cross-origin'
  if (needJson && !/^application\/json(?:\s*;|$)/i.test(request.headers['content-type'] ?? '')) return 'json-required'
  return undefined
```

</details>

**依据 3 · 源码核查**：[dsh-live2d-pet/package.json:44-59](https://github.com/A8Chann/dsh-pet-live2d/blob/b313f4a200331101df4aaadcd6f14f5e63d693d9/dsh-live2d-pet/package.json#L44-L59)

Web 与独立平台包。

<details>
<summary>查看原文（16行）</summary>

```text
  "dsh": {
    "engines": {
      "dsh": ">=0.1.5-rc.1"
    },
    "bundle": {
      "patch": "./cordis.patch.yml"
    },
    "client": {
      "inject": [],
      "platform": "web"
    }
  },
  "optionalDependencies": {
    "dsh-pet-live2d-desktop-darwin-arm64": "3.7.0",
    "dsh-pet-live2d-desktop-win32-x64": "3.7.0"
  },
```

</details>

#### 缺口

- 真实资产清理和授权未知
  **影响**：免于共享环境写入
  **进一步探讨**：在隔离 profile 观察状态和媒体

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 怎样试用和退出？

**研究主题**：采用判断、新假设与验证

#### 完整回答

只用页面角色和无敏测试任务，比较原通知与角色对成功、取消、阻塞的正确告知，记录发声次数和错判。插件清理定时器及显示层，实际持久设置声音不等同删除。遇到误报或资源超出需求回原生。

#### 证据与依据

**依据 1 · 源码核查**：[dsh-live2d-pet/lib/index.js:2181-2228](https://github.com/A8Chann/dsh-pet-live2d/blob/b313f4a200331101df4aaadcd6f14f5e63d693d9/dsh-live2d-pet/lib/index.js#L2181-L2228)

可选进程及卸载。

<details>
<summary>查看原文（48行）</summary>

```text
export function apply(ctx) {
  const hub = new ActivityHub()
  attachActivityEvents(ctx, hub, () => {
    try { return readSettings(dshHome()).overrides?.notify?.scope ?? 'wait' } catch { return 'wait' }
  })
  ctx.effect(() => () => hub.dispose(), 'live2d-pet: activity hub')

  // 显示层：每秒一次"按偏好把两边摆正"。桌面端的二进制由平台子包带下来
  // （`lib/desktop.js`），没有就只是提示，不影响页面内那只。
  const display = createDisplayLayer({
    home: dshHome(),
    hint: desktopHint({ home: dshHome() }),
    resolveBinary: () => resolveDesktopBinary({ home: dshHome() }),
    log: (message) => console.log('[live2d-pet] ' + message),
  })
  // 宿主侧把它挂出来：设置路由与 `/api/live2d-pet/layer` 共用同一个控制器。
  display.binaryInfo = () => {
    const found = resolveDesktopBinary({ home: dshHome() })
    return {
      found: found !== undefined,
      path: found?.path ?? null,
      source: found?.source ?? null,
      supported: desktopSupported(),
      hint: desktopHint({ home: dshHome() }),
    }
  }
  const tick = setInterval(() => {
    try {
      display.reconcile()
    } catch (error) {
      console.log('[live2d-pet] 显示层 reconcile 失败：' + String(error && error.message))
    }
  }, 1000)
  tick.unref?.()
  ctx.effect(() => () => {
    clearInterval(tick)
    display.dispose()
  }, 'live2d-pet: display layer')

  ctx.inject(['webServer'], (host) => {
    for (const route of buildRoutes(hub, display, dshHome())) {
      try {
        host.effect(() => host.webServer.register(route), 'live2d-pet: route ' + route.path)
      } catch (error) {
        host.logger?.warn('live2d-pet: route ' + route.path + ' failed: ' + String(error))
      }
    }
  })
```

</details>

**依据 2 · 源码核查**：[dsh-live2d-pet/package.json:44-59](https://github.com/A8Chann/dsh-pet-live2d/blob/b313f4a200331101df4aaadcd6f14f5e63d693d9/dsh-live2d-pet/package.json#L44-L59)

宿主匹配与平台。

<details>
<summary>查看原文（16行）</summary>

```text
  "dsh": {
    "engines": {
      "dsh": ">=0.1.5-rc.1"
    },
    "bundle": {
      "patch": "./cordis.patch.yml"
    },
    "client": {
      "inject": [],
      "platform": "web"
    }
  },
  "optionalDependencies": {
    "dsh-pet-live2d-desktop-darwin-arm64": "3.7.0",
    "dsh-pet-live2d-desktop-win32-x64": "3.7.0"
  },
```

</details>

#### 缺口

- 实际退出未经验证
  **影响**：保持初次试用最小
  **进一步探讨**：对照三种任务

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)
