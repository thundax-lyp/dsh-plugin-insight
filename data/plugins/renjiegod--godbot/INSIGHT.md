# dsh-godbot

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

源码版本：[9024216](https://github.com/renjiegod/godbot/tree/902421670e24ab15aaf27fd77625e3d786b998f3)

<!-- BEGIN META -->
[![GitHub ★ 174](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=174&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/renjiegod/godbot)
<!-- END META -->

> **功能**：在 DSH 工作台管理本机的 Agent 团队、任务板与交接回执。

> **亮点**：[Q01](#research-q01) 将 DSH 宿主的工作板、回执和人工接手指引带入同一个本机工作区。

> **主要限制**：[Q02](#research-q02) 写入主控切换和失败恢复须实测。权限预设的应用范围还受宿主及活跃会话影响。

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
  - [Q01 · 团队工作区怎样接入 DSH 会话？](#detail-section-11)
  - [Q02 · 写入和长结果怎样处理重启？](#detail-section-12)
  - [Q03 · 团队和单会话的权限怎样衔接？](#detail-section-13)
  - [Q04 · 采用者怎样衡量交接和恢复价值？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：同一个开发者用多个本机 Agent 处理文档、代码核对或测试，对分派和交接结果做人工复核。

手工打开多个 Agent 会话，用笔记或任务板复制任务、结论与接手记录。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

**能力**

- **用户命令**：工作台入口
- **Host 路由**：工作板及运行状态
- **界面**：宿主工作台和人工接手入口
- **后台**：团队状态和交接结果

**流程与依赖**

DSH 的 profile、会话控制、模型、工具和权限预设。写操作和调度依赖团队状态可写，路径需要部署方保护。

先由人工分配两项无副作用任务，查看工作板趋势，再主动接手一项，关闭重开工作区并复核回执。

**效果与成本**

同机代理及其模型可能产生独立成本。工作区会保存交接内容，部署者需配置权限、维护与清理。

源码支持工作区写入协调及持久化交接，仍需测试遗漏、重复和接手时延。

> **思考**：[Q02](#research-q02) 写入主控切换和失败恢复须实测。权限预设的应用范围还受宿主及活跃会话影响。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01) 将 DSH 宿主的工作板、回执和人工接手指引带入同一个本机工作区。

准备过程中合并同一初始化任务，清理等待中准备，交接文件与状态记录排序写入。

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q02](#research-q02) 写入主控切换和失败恢复须实测。权限预设的应用范围还受宿主及活跃会话影响。

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q04](#research-q04) 优先在隔离本机用普通合成任务观察工作区恢复与人工接手。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

首次固定源码静态核查，真实兼容、团队协作效果待验证。

- 已检查：作者 README、包清单、源码路径 package.json、src/host/plugin.js、src/host/team-runtime/core/handoffs.js、src/host/team-runtime/core/permissions.js 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：首次独立研究，限定为正常软件协作、状态恢复、人工接手和宿主权限，不做目标运行。
- 下一步：核对固定 Git 工作树与引用，未运行目标插件或宿主。

**分析版本**

- **仓库**：[renjiegod/godbot](https://github.com/renjiegod/godbot)
- **版本号**：0.2.71（[固定提交 9024216](https://github.com/renjiegod/godbot/tree/902421670e24ab15aaf27fd77625e3d786b998f3)）
- **版本日期**：2026-12-05（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q04](#research-q04) 在相同多会话交付中，持久化交接可能降低漏交与重复转述，需对照重启和并发状态。

核对固定 Git 工作树与引用，未运行目标插件或宿主。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 26 | 3985 | — | — | 90165 |
| .mjs | source | 21 | 3347 | 2965 | 243 | — |
| .js | source | 490 | 225024 | 206695 | 13188 | — |
| .mjs | test | 116 | 16174 | 15091 | 556 | — |
| .ts | source | 11 | 2179 | 1854 | 115 | — |
| .js | test | 140 | 19983 | 18528 | 463 | — |
| .mjs | example | 26 | 4925 | 4455 | 281 | — |
| .js | example | 13 | 3187 | 3021 | 61 | — |
| .md | example | 17 | 76 | — | — | 724 |

</details>

**活跃度**

[![Issue 未关闭 1](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=1&color=737b86&logo=github)](https://github.com/renjiegod/godbot/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 1](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=1&color=737b86&logo=github)](https://github.com/renjiegod/godbot/issues?q=is%3Aissue+created%3A2026-11-09T02%3A26%3A15.955Z..2026-12-09T02%3A26%3A15.955Z) [![近30天关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/renjiegod/godbot/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-09T02%3A26%3A15.955Z..2026-12-09T02%3A26%3A15.955Z)



统计日期：2026-12-09。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：核对正常软件协作中的持久任务、人工接手、写入协调和宿主权限分工。

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 团队工作区怎样接入 DSH 会话？

**研究主题**：场景与需求、功能与机制、贡献与相对优势、依赖、兼容与流程

#### 完整回答

组件按宿主 profile 分开状态目录，初始化前检查未完成的恢复日志。团队工作板支持读取和调度操作，可在服务未就绪走只读视图。宿主命令引导开发者从工作台查看分派并人工接手原生 Agent。插件可把已有的多个协作对象放到同一视图，仍需要人工确认工作质量。

#### 证据与依据

**依据 1 · 源码核查**：[src/host/plugin.js:79-94](https://github.com/renjiegod/godbot/blob/902421670e24ab15aaf27fd77625e3d786b998f3/src/host/plugin.js#L79-L94)

按 profile 装配和检查恢复日志

<details>
<summary>查看原文（16行）</summary>

```text
export async function apply(ctx, config = {}) {
  const profile = ctx.profileContext
  const stateDir = resolve(config.stateDir || join(profile.home, 'godbot', profile.name))
  const restoreJournal = join(stateDir, '.godbot-restore.json')
  if (existsSync(restoreJournal) && JSON.parse(readFileSync(restoreJournal, 'utf8')).status !== 'complete')
    throw new Error('Godbot workspace restoration was interrupted. Stop this Host and run godbot workspace recover for the same home and profile.')
  const models = dshModelCatalog(ctx.sessionController)
  let current
  const workspace = () => {
    if (!current) throw new Error('Bot 团队工作区尚未就绪。')
    return current
  }
  mountTeamRuntime(ctx, stateDir, config.teamWorkspace ?? config.dsBot, async (runtime, child) => {
    const scope = workspaceOperations(runtime, () => {
      const subprocess = ctx.get('subprocess')
      const service = new GodbotService({ stateDir, config, subprocess, runtime })
```

</details>

**依据 2 · 源码核查**：[src/host/plugin.js:124-145](https://github.com/renjiegod/godbot/blob/902421670e24ab15aaf27fd77625e3d786b998f3/src/host/plugin.js#L124-L145)

工作板与只读视图

<details>
<summary>查看原文（22行）</summary>

```text
    runtime.workBoard = async (endpoint, body) => {
      const ops = await scope.ready()
      if (!ops) return readBoardOnly(stateDir, runtime, endpoint, body)
      if (endpoint === 'board-view') return ops.service.board.view(body)
      if (endpoint === 'board-runs') return ops.service.board.runs.query(body)
      if (endpoint === 'board-item') return ops.service.board.item(body)
      if (['board-discussion', 'board-comment-file', 'board-artifacts'].includes(endpoint))
        return ops.service.board.discussion.read(endpoint, body)
      if (endpoint === 'board-comment') return ops.service.board.discussion.action(body)
      return ops.service.board.action(body)
    }
    runtime.workBoardProgress = withService((service, request) => service.botTasks.progress(request))
    child.effect(() => () => {
      if (current === scope) current = undefined
      return scope.close()
    }, 'Godbot workspace operations')
    await scope.ready()
  })
  async function snapshot(scope) {
    if (!scope) return {}
    const operations = await scope.ready()
    return operations?.service.botTasks.snapshot() ?? readOnlyWorkspaceSnapshot(stateDir, scope.runtime)
```

</details>

**依据 3 · 源码核查**：[src/host/plugin.js:199-205](https://github.com/renjiegod/godbot/blob/902421670e24ab15aaf27fd77625e3d786b998f3/src/host/plugin.js#L199-L205)

原生工作台入口

```text
  ctx.inject(['commands'], commandCtx => commandCtx.commands.register({
    name: 'godbot', definitionId: 'dsh-godbot', description: '打开 Bot 团队工作台',
    handler: () => ({ kind: 'success', text: '在左侧栏打开 Godbot。点击 Bot 私聊右上角的终端图标（原生 Agent）接手会话，在「设置 → 任务板」中给 Bot 分配任务。' }),
  }))
  ctx.inject(['webServer'], (webCtx) => {
    webCtx.effect(() => webCtx.webServer.tapIndex(prepareWorkspaceIndex), 'Godbot workspace document')
  })
```

#### 缺口

- 接手前后是否看到一致会话视图
  **影响**：影响中断时人工干预
  **进一步探讨**：在隔离的单用户工作区用两条普通任务检查交接

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 写入和长结果怎样处理重启？

**研究主题**：缺陷与关键质疑、工程质量与复用、依赖、兼容与流程

#### 完整回答

工作区准备先刷新宿主状态，只读时延迟重试。首次启动被合并为同一个初始化操作，并在失败时清理。长交接结果先单独落盘后供团队状态引用，保存文件名经过处理，恢复时若文件丢失或长度不符返回截断状态。释放旧结果前会检查持久状态的引用。写锁争用、进程中断的准确恢复及长结果是否重复仍需实际验收。

#### 证据与依据

**依据 1 · 源码核查**：[src/host/plugin.js:19-74](https://github.com/renjiegod/godbot/blob/902421670e24ab15aaf27fd77625e3d786b998f3/src/host/plugin.js#L19-L74)

工作区只读、初始化和关闭

<details>
<summary>查看原文（56行）</summary>

```text
// A reading DSH host may later acquire the Bot team's write lock. Only a
// writable runtime may open/migrate the task store or start its timers.
export function workspaceOperations(rt, create, onError = () => {}) {
  let active = true, operations, opening, retry
  const stopped = () => new Error('Bot 团队工作区已关闭。')
  function checkLater() {
    if (!active || retry) return
    retry = setTimeout(() => {
      retry = undefined
      void scope.ready().catch(error => { if (active) onError(error) })
    }, 5000)
    retry.unref()
  }
  async function initialize() {
    const next = create()
    try {
      await next.start()
      if (!active) throw stopped()
      operations = next
      return next
    } catch (error) {
      await next.close()
      throw error
    }
  }
  const scope = {
    runtime: rt,
    async ready() {
      if (!active) throw stopped()
      await rt.refresh()
      if (!active) throw stopped()
      if (rt.readOnly()) { checkLater(); return operations }
      if (operations) {
        operations.service.botTasks.resume()
        operations.service.board.discussion.schedule()
        return operations
      }
      opening ??= initialize().catch(error => {
        if (error.code === 'GODBOT_STATE_IN_USE') checkLater()
        throw error
      }).finally(() => { opening = undefined })
      return opening
    },
    existing({ write = false } = {}) {
      if (!active || !operations) throw new Error(rt.readOnly() || 'Bot 团队工作区尚未就绪。')
      if (write && rt.readOnly()) throw new Error(rt.readOnly())
      return operations
    },
    async close() {
      active = false
      clearTimeout(retry)
      await opening?.catch(() => {})
      const previous = operations
      operations = undefined
      await previous?.close()
    },
```

</details>

**依据 2 · 源码核查**：[src/host/team-runtime/core/handoffs.js:37-83](https://github.com/renjiegod/godbot/blob/902421670e24ab15aaf27fd77625e3d786b998f3/src/host/team-runtime/core/handoffs.js#L37-L83)

单独落盘和引用保护

<details>
<summary>查看原文（47行）</summary>

```text
  // The whole result of a work, in a file of its own: state.json is written whole on
  // every save, so it keeps only the start of a long result, and a restart would cut
  // that result short before it reached the Bot that asked for it.
  const resultsDir = join(rt.home, 'handoff-results')
  const resultPath = name => join(resultsDir, name)
  // A work id is a UUID, but a saved team could carry any name: it stays inside the
  // folder, and one that is not plain falls back to a hash of the id.
  const resultName = id => {
    const text = String(id)
    return `${/^[A-Za-z0-9_-]{1,80}$/.test(text) ? text : createHash('sha256').update(text).digest('hex')}.txt`
  }
  const keptName = file => (typeof file === 'string' && /^[A-Za-z0-9_-]+\.txt$/.test(file) ? file : undefined)
  const writes = () => rt.readOnly?.() === undefined

  // The result of a work, whole, in a file of its own. The file is written before the
  // team file names it, so a result that is claimed to exist is there.
  function keepResult(id, text) {
    if (text.length <= TEXT_KEPT || !writes()) return undefined
    const name = resultName(id)
    const path = resultPath(name)
    const temp = `${path}.${process.pid}.tmp`
    try {
      mkdirSync(resultsDir, { recursive: true })
      writeFileSync(temp, text, 'utf8')
      renameSync(temp, path)
      return name
    } catch (error) {
      rt.warn('godbot: result of work %s not kept whole: %s', id, error)
      try {
        rmSync(temp, { force: true })
      } catch {}
      return undefined
    }
  }

  // The copy of a result that is not needed any more: the answer it went into has it.
  const dropResult = file => {
    const name = keptName(file)
    if (name === undefined || !writes()) return
    try {
      // save() can resolve without writing during shutdown. Check the durable
      // references too, so an old state can still recover its result after restart.
      const saved = JSON.parse(readFileSync(join(rt.home, 'state.json'), 'utf8'))
      if (Object.values(saved.works ?? {}).some(work => (work.results ?? []).some(result => result.file === name))) return
      rmSync(resultPath(name), { force: true })
    } catch {}
  }
```

</details>

**依据 3 · 源码核查**：[src/host/team-runtime/core/handoffs.js:85-101](https://github.com/renjiegod/godbot/blob/902421670e24ab15aaf27fd77625e3d786b998f3/src/host/team-runtime/core/handoffs.js#L85-L101)

结果完整与回退

<details>
<summary>查看原文（17行）</summary>

```text
  // What came back for a work: the whole result if it is still to be found, else the
  // start of it. A result that a restart cut, or whose file is gone, is reported as
  // such and not passed on as if it were whole.
  function resultText(result) {
    if (whole.has(result.id)) return { text: whole.get(result.id), whole: true }
    if (result.length === undefined) return { text: result.text ?? '', whole: true }
    const name = keptName(result.file)
    if (name !== undefined) {
      try {
        const text = readFileSync(resultPath(name), 'utf8')
        if (text.length === result.length) return { text, whole: true }
      } catch {
        // The file is gone or unreadable: the start of the result is all there is.
      }
    }
    return { text: result.text ?? '', whole: false }
  }
```

</details>

#### 缺口

- 跨进程同目录切换和写锁争用未跑
  **影响**：不能断言每种中断情况下回执一致
  **进一步探讨**：用两个隔离宿主对照写入方退出前后状态

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 团队和单会话的权限怎样衔接？

**研究主题**：工程质量与复用、依赖、兼容与流程、效果与总成本

#### 完整回答

插件读取宿主权限预设，会话若有小组设置则优先，否则用 Bot 设置或宿主默认。会话专用模式不会保存到团队层。改预设的并发请求按新请求顺序协调，失败路径尝试回滚受影响会话，个别分支记录告警。真实限制仍取决于宿主及代理，团队界面配置需要核查每个活跃会话是否实际获得。

#### 证据与依据

**依据 1 · 源码核查**：[src/host/team-runtime/core/permissions.js:12-49](https://github.com/renjiegod/godbot/blob/902421670e24ab15aaf27fd77625e3d786b998f3/src/host/team-runtime/core/permissions.js#L12-L49)

宿主权限目录与适用范围

<details>
<summary>查看原文（38行）</summary>

```text
  const presets = () => ctx.get?.('permissionPresets')

  // The presets DSH offers, or undefined when the profile has none.
  function permissionCatalog() {
    const service = presets()
    if (service === undefined) return undefined
    const { options, defaultPreset } = service.catalog()
    return { options: options.filter(option => option.value !== SESSION_ONLY), defaultPreset }
  }

  const roomOfSession = sessionId => rt.roomOf(rt.groupOwners.get(sessionId)?.roomId)

  // `name` may be a function: it is read once the agent resolves, so a change asked
  // for while the resolve ran wins over the one still being applied.
  async function setPreset(sessionId, name) {
    const agent = await rt.resolveAgent(sessionId)
    const wanted = typeof name === 'function' ? name() : name
    if (wanted) presets().set(agent.session, wanted)
    return wanted
  }

  // Sets the preset on one of the Bot's Sessions: its group's there, else its own; a Bot
  // without one keeps DSH's default. `room` is for a group Session not indexed yet.
  // Returns the preset it set, or undefined when it set none.
  async function applyPermission(bot, sessionId, room = roomOfSession(sessionId)) {
    const name = () => room?.permission ?? bot.permission
    if (presets() === undefined || !name()) return
    return setPreset(sessionId, name)
  }

  function checkPreset(name, whose) {
    const service = presets()
    if (service === undefined) throw new Error('Permissions are not available in this DeepSeek Harness')
    const wanted = String(name ?? '').trim()
    if (wanted === SESSION_ONLY) throw new Error(`Auto review applies to one Session only and cannot be ${whose} permission`)
    service.resolve(wanted)
    return wanted
  }
```

</details>

**依据 2 · 源码核查**：[src/host/team-runtime/core/permissions.js:51-112](https://github.com/renjiegod/godbot/blob/902421670e24ab15aaf27fd77625e3d786b998f3/src/host/team-runtime/core/permissions.js#L51-L112)

活跃会话更新、排序和回滚

<details>
<summary>查看原文（62行）</summary>

```text
  // Per Bot, requests are numbered and the last preset an apply actually set is
  // tracked: only the newest request may roll the field back, and then to that
  // applied value, never to a value a request had only asked for.
  const requests = new Map()

  async function setPermission(bot, name) {
    const wanted = checkPreset(name, 'a Bot\'s')
    const request = requests.get(bot.id) ?? { seq: 0, applied: bot.permission }
    const mine = ++request.seq
    requests.set(bot.id, request)
    // The preset is written before its first await: a request still being applied
    // then reads the one asked for last.
    bot.permission = wanted
    // The preset for one Session is read once its agent resolves: undefined once a
    // newer request exists, so a superseded request writes no more Sessions — every
    // Session the Bot has ends at the value the newest request actually applied.
    const applyTo = (sessionId, room = roomOfSession(sessionId)) =>
      setPreset(sessionId, () => (request.seq === mine ? room?.permission ?? bot.permission : undefined))
    // The Bot's own chat may have background parts opened while it was busy: a stricter
    // preset must reach those live Sessions too, or the user would think it applied.
    const own = () => [rt.chatOf(bot.id), ...(bot.openParts ?? []).map(part => part.sessionId)]
      .filter((sessionId, index, list) => sessionId !== undefined && list.indexOf(sessionId) === index)
    const groups = async (warnFail) => {
      for (const sessionId of rt.groupSessionsOf(bot.id)) {
        if (request.seq !== mine) break
        if (roomOfSession(sessionId)?.permission) continue
        await applyTo(sessionId).catch(warnFail)
      }
    }
    try {
      let applied
      for (const sessionId of own()) {
        if (request.seq !== mine) break
        applied = await applyTo(sessionId)
      }
      if (applied !== undefined) request.applied = applied
    } catch (error) {
      if (request.seq === mine) {
        // A change that fails halfway leaves Sessions on the preset it asked for: the
        // preset goes back on every one of them, including when the Bot had none before,
        // where it is the default that Bot ran on. Rolling only the field back would tell
        // the user the Bot is strict again while a part still runs wider.
        if (request.applied === undefined) delete bot.permission
        else bot.permission = request.applied
        const fallback = request.applied ?? presets().catalog().defaultPreset
        const warnFail = error => rt.warn('godbot: permission for %s not restored: %s', bot.name, error)
        // Read through the staleness check, like applyTo: a newer request that applies to
        // a Session while this rollback waits on it must not be written over afterwards.
        const restoreTo = (sessionId) => setPreset(sessionId, () => (request.seq === mine ? roomOfSession(sessionId)?.permission ?? fallback : undefined))
        for (const sessionId of own()) {
          if (request.seq !== mine) break
          await restoreTo(sessionId).catch(warnFail)
        }
        for (const sessionId of rt.groupSessionsOf(bot.id)) {
          if (request.seq !== mine) break
          if (roomOfSession(sessionId)?.permission) continue
          await restoreTo(sessionId).catch(warnFail)
        }
      }
      throw error
    }
    await groups(error => rt.warn('godbot: permission for %s in a group not applied: %s', bot.name, error))
```

</details>

#### 缺口

- 活跃会话实际权限与外部代理覆盖
  **影响**：界面显示可能与失败会话状态存在差异
  **进一步探讨**：只用无副作用工具验证新建、后台和组内会话的允许与拒绝

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 采用者怎样衡量交接和恢复价值？

**研究主题**：新假设与验证、采用判断、效果与总成本

#### 完整回答

以人工复制同一批普通任务为对照，记录原工作量、交接遗漏、人类接手和重启后的结果完整性。先确认一个工作区只读状态与一个可写状态，再检查丢失的长结果能否明确显示。人工确认和模型成本一同记录。

#### 证据与依据

**依据 1 · 源码核查**：[src/host/plugin.js:44-65](https://github.com/renjiegod/godbot/blob/902421670e24ab15aaf27fd77625e3d786b998f3/src/host/plugin.js#L44-L65)

工作区准备与写入设限

<details>
<summary>查看原文（22行）</summary>

```text
  const scope = {
    runtime: rt,
    async ready() {
      if (!active) throw stopped()
      await rt.refresh()
      if (!active) throw stopped()
      if (rt.readOnly()) { checkLater(); return operations }
      if (operations) {
        operations.service.botTasks.resume()
        operations.service.board.discussion.schedule()
        return operations
      }
      opening ??= initialize().catch(error => {
        if (error.code === 'GODBOT_STATE_IN_USE') checkLater()
        throw error
      }).finally(() => { opening = undefined })
      return opening
    },
    existing({ write = false } = {}) {
      if (!active || !operations) throw new Error(rt.readOnly() || 'Bot 团队工作区尚未就绪。')
      if (write && rt.readOnly()) throw new Error(rt.readOnly())
      return operations
```

</details>

**依据 2 · 源码核查**：[src/host/team-runtime/core/handoffs.js:85-101](https://github.com/renjiegod/godbot/blob/902421670e24ab15aaf27fd77625e3d786b998f3/src/host/team-runtime/core/handoffs.js#L85-L101)

恢复时将不完整结果标注出来

<details>
<summary>查看原文（17行）</summary>

```text
  // What came back for a work: the whole result if it is still to be found, else the
  // start of it. A result that a restart cut, or whose file is gone, is reported as
  // such and not passed on as if it were whole.
  function resultText(result) {
    if (whole.has(result.id)) return { text: whole.get(result.id), whole: true }
    if (result.length === undefined) return { text: result.text ?? '', whole: true }
    const name = keptName(result.file)
    if (name !== undefined) {
      try {
        const text = readFileSync(resultPath(name), 'utf8')
        if (text.length === result.length) return { text, whole: true }
      } catch {
        // The file is gone or unreadable: the start of the result is all there is.
      }
    }
    return { text: result.text ?? '', whole: false }
  }
```

</details>

#### 缺口

- 没有同任务样本或运行开销
  **影响**：无法证明提高协作吞吐和降低故障率
  **进一步探讨**：跑同任务交接、重启恢复、权限对照后比较

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)
