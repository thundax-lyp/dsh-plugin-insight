# Blue 终端组合

[返回分类](../../views/categories/INFRASTRUCTURE.md) · [返回首页](../../../README.md)

源码版本：[a052561](https://github.com/dsh-blue/blue/tree/a05256118b4e5a9898972e0b8eed52b12508ea68/packages/bundle/blue)

<!-- BEGIN META -->
[![GitHub ★ 20](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=20&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/dsh-blue/blue) [![npm 30d 965](https://img.shields.io/static/v1?label=npm+30d&message=965&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@dsh-blue/blue) [![最新发布 2026-08-31](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-08-31&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@dsh-blue/blue)
<!-- END META -->

> **功能**：在 DSH 上提供可交互的终端会话、状态面板、覆盖层和插件扩展接口。

> **亮点**：将终端显示与会话控制组合在普通 Cordis 服务图上，第三方可以复用与正式终端组件相同的面板接口。[Q01](#research-q01) [Q02](#research-q02)

> **主要限制**：终端请求依赖固定宿主和启动器，普通 Cordis 扩展并未增加独立的安全隔离。归档版本的发布和兼容也需重新审查。[Q02](#research-q02) [Q03](#research-q03)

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
  - [Q01 · 终端会话怎样从 Blue bundle 进入原生 DSH Agent？](#detail-section-11)
  - [Q02 · 插件如何注册面板，以及持久会话和界面扩展的生命周期怎样分隔？](#detail-section-12)
  - [Q03 · 归档版本仍值得研究什么，如何判断能否采用？](#detail-section-13)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：适合研究可扩展 DSH 终端或复盘如何接回同一原生会话的开发者。

使用现有 DSH Web 界面，或手工编排终端与宿主会话状态。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 终端驾驶 | 在命令行创建或恢复 DSH 会话 | 需要匹配宿主与启动器 |
| 终端扩展 | 插件提供面板或状态项 | 共用 Cordis 服务与生命周期 |
| 预设装配 | 配置会话工具和特定运行流程 | 不作为安全隔离 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| 匹配版本的 dsh-base 和 Cordis | 核心 | 服务图与插件 | 核足真实版本再考虑运行 |
| 启动器和终端能力 | 核心 | 退出、输入和显示 | 缺 appExit 启动失败 |
| Blue API 服务 | 扩展按需 | 注册终端贡献 | 保持标准宿主操作 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 准备 | 用户核 Git 版本和包环境 | 归档材料可用于只读研究 |
| 对照 | 若获授权，在隔离端观测会话 | 核退出、会话 ID 和状态 |
| 退出 | 恢复原有客户端 | 未确认保持离线 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次 | 固定运行环境 | 复核 alpha 匹配 | 耗时未知 |
| 持续 | 宿主和模型资源 | 兼容性维护与审阅 | 历史版本无维护 |
| 恢复 | 可能重建隔离环境 | 定位注入状态及会话 | 真实退出未核 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 终端续接 | 真实创建、恢复、分叉 | 主流终端效果 |
| 第三方扩展 | 和正式功能共享 Cordis 服务 | 后继项目与 Web 兼容 |

> **思考**：终端请求依赖固定宿主和启动器，普通 Cordis 扩展并未增加独立的安全隔离。归档版本的发布和兼容也需重新审查。[Q02](#research-q02) [Q03](#research-q03)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：将终端显示与会话控制组合在普通 Cordis 服务图上，第三方可以复用与正式终端组件相同的面板接口。[Q01](#research-q01) [Q02](#research-q02)

统一选择队列减少过时会话操作，面板注册绑定 Fiber 清理，终端 app 不自行实现会话存储。[Q01](#research-q01) [Q02](#research-q02)

<a id="detail-section-5"></a>

### 1.4 主要限制

终端请求依赖固定宿主和启动器，普通 Cordis 扩展并未增加独立的安全隔离。归档版本的发布和兼容也需重新审查。[Q02](#research-q02) [Q03](#research-q03)

<a id="detail-section-6"></a>

### 1.5 使用建议

把归档固定提交用作 Cordis 组合和会话控制接线参照，实际宿主与程序包需另行验收。[Q03](#research-q03)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定代码确认 Cordis 组合及会话和 UI 接线。该仓库已归档，未执行目标宿主或公开版本。

- 已检查：作者 README、包清单、源码路径 README.md、packages/bundle/blue/package.json、packages/bundle/blue/src/index.ts、packages/bundle/blue/cordis.patch.yml、packages/app/src/index.ts、packages/api/src/index.ts、packages/api/src/services.ts、examples/bottom-log/src/index.ts、packages/bundle/blue/tests/e2e-boot.ts 及固定范围 inventory；组件：packages/bundle/blue。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：只核归档仓库中的实际 bundle 子包及相关本地工作区依赖；未研究后继仓库，也未验证发布 alpha 标签。
- 下一步：独立确认实际 package tag、启动器和异常退出，再对照真实终端加载及会话复用。[Q03](#research-q03)

**分析版本**

- **仓库**：[dsh-blue/blue](https://github.com/dsh-blue/blue)
- **版本号**：0.2.0-alpha.1（[固定提交 a052561](https://github.com/dsh-blue/blue/tree/a05256118b4e5a9898972e0b8eed52b12508ea68)）
- **版本日期**：2026-09-29（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

为可见构建、注入、会话选择和退出分别出具可运行的兼容结果，可能帮助维护者缩小升级失败范围。[Q03](#research-q03)

独立确认实际 package tag、启动器和异常退出，再对照真实终端加载及会话复用。[Q03](#research-q03)

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 6 | 578 | — | — | 4453 |
| .ts | source | 2 | 51 | 11 | 32 | — |
| .ts | test | 7 | 1199 | 989 | 113 | — |

</details>

**活跃度**

Issue 活跃度数据暂未获取（查询日期：2026-12-03），可前往 [GitHub Issues](https://github.com/dsh-blue/blue/issues) 查看。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：在归档的 Blue 终端组合中，实际会话由哪层启动，第三方 Cordis 插件如何进入界面，为什么它适合作为实现参照？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 终端会话怎样从 Blue bundle 进入原生 DSH Agent？

**研究主题**：场景与需求、贡献与相对优势、功能与机制

#### 完整回答

对希望在键盘和终端里续接已有 DSH 任务的用户，Blue 提供的是安装到 profile 的终端组合：包根 apply 不注册任何行为，入口声明的补丁在 dsh-base 上关闭部分进程范围工具，再装 Agent presets 与终端功能。应用驱动取宿主 SessionController 和启动器提供的 appExit。加载器准备后按配置创建或按 ID 解析 Agent；启动 task 被当作用户消息交给 Agent，模型循环仍由 DSH 接管。结束事件按当前会话变成完成、中断或失败。切换与分叉经同一队列，处理 rewind 时校对当前会话再调用 fork，旧请求被拒绝。相比单独在普通终端与浏览器切换，它改变会话的呈现和续接入口，不另实现模型调用。

#### 证据与依据

**依据 1 · 源码核查**：[packages/bundle/blue/src/index.ts:13-21](https://github.com/dsh-blue/blue/blob/a05256118b4e5a9898972e0b8eed52b12508ea68/packages/bundle/blue/src/index.ts#L13-L21)

Bundle 入口和补丁分工。

```text
/** Stable Cordis plugin name. */
export const name = 'blue-bundle'

/**
 * Mount the Blue bundle's own plugins. Every Blue row is inserted by
 * `cordis.patch.yml`, so the bundle module registers nothing.
 * @param _ctx - plugin context.
 */
export function apply(_ctx: Context): void {}
```

**依据 2 · 源码核查**：[packages/bundle/blue/cordis.patch.yml:13-31](https://github.com/dsh-blue/blue/blob/a05256118b4e5a9898972e0b8eed52b12508ea68/packages/bundle/blue/cordis.patch.yml#L13-L31)

移出进程范围部分工具。

<details>
<summary>查看原文（19行）</summary>

```text
# Move the model-facing agent plane behind dsh agent presets, matching the
# upstream Web composition. Host registries and controllers remain ordinary
# root services shared by Blue and external Cordis plugins.
- id: tool-bash
  disabled: true
- id: tool-pwsh
  disabled: true
- id: tool-jobs
  disabled: true
- id: tool-fs
  disabled: true
- id: tool-fs-search
  disabled: true
- id: tool-str-replace-editor
  disabled: true
- id: skill-filesystem
  disabled: true
- id: tool-skill
  disabled: true
```

</details>

**依据 3 · 源码核查**：[packages/bundle/blue/cordis.patch.yml:72-91](https://github.com/dsh-blue/blue/blob/a05256118b4e5a9898972e0b8eed52b12508ea68/packages/bundle/blue/cordis.patch.yml#L72-L91)

Preset 和宿主控制服务成为独立行。

<details>
<summary>查看原文（20行）</summary>

```text
    - id: agent-presets
      name: '@deepseek-ai/dsh-agent-presets'
      config:
        default: standard
        roots:
          - path: !!js "process.getBuiltinModule('node:path').join(process.getBuiltinModule('node:path').dirname(process.getBuiltinModule('node:module').createRequire(baseUrl).resolve('@dsh-blue/blue/package.json')), 'presets')"
            trust: system
        includeShippedRoot: true
        includeUserRoot: true

    # Dynamic Cordis plugins enter the same service graph as official Blue
    # code. There is no private realm, service deny-list, or Blue host facade.
    - id: cordis-host-runner
      name: '@deepseek-ai/dsh-cordis-host-runner'

    - id: workspace
      name: '@deepseek-ai/dsh-workspace'

    - id: session-controller
      name: '@deepseek-ai/dsh-api-session-controller'
```

</details>

**依据 4 · 源码核查**：[packages/app/src/index.ts:74-105](https://github.com/dsh-blue/blue/blob/a05256118b4e5a9898972e0b8eed52b12508ea68/packages/app/src/index.ts#L74-L105)

应用所需服务与真实请求结束状态。

<details>
<summary>查看原文（32行）</summary>

```text
export function apply(ctx: Context, config: Config): void {
  const exit = ctx.get('appExit')
  if (exit === undefined) throw new Error('blue-app: the launcher must provide ctx.appExit before the tree mounts')
  const io: BlueIo = { stderr: internals.stderr, exit }
  const current = new BlueCurrentAgentService(ctx)
  const requests = createBlueRequestController(ctx)
  const controller = ctx.sessionController

  const offTitleCadence = installSessionTitleCadence(ctx, () => current.current()?.session)
  ctx.effect(() => offTitleCadence)
  installRetractionService(
    ctx,
    () => current.current(),
    requests,
    message => { io.stderr.write(`dsh: ${message}\n`) },
  )

  ctx.on('session/event', (session, event) => {
    if (session !== current.current()?.session || event.type !== 'turn/end') return
    const ref = requests.active()
    if (ref === undefined) return
    const reason = event.data.reason.kind
    requests.transition(
      ref,
      reason === 'aborted' || reason === 'interrupted'
        ? 'interrupted'
        : reason === 'error'
          ? 'failed'
          : 'completed',
      reason,
    )
  })
```

</details>

**依据 5 · 源码核查**：[packages/app/src/index.ts:126-151](https://github.com/dsh-blue/blue/blob/a05256118b4e5a9898972e0b8eed52b12508ea68/packages/app/src/index.ts#L126-L151)

加载完成后创建、恢复和提交启动任务。

<details>
<summary>查看原文（26行）</summary>

```text
  const resolve = async (sessionId: string): Promise<Agent> => {
    return resolvedAgent(await controller.resolveAgent(SessionId(sessionId)))
  }

  const create = async (): Promise<Agent> => {
    const created = await controller.create({ cwd: process.cwd() })
    return resolve(String(created.sessionId))
  }

  enqueue(async () => {
    await ctx.get('loader')?.await()
    try {
      const agent = config.resume === undefined ? await create() : await resolve(config.resume)
      select(agent)
      /* v8 ignore else -- the no-task startup path is covered explicitly; V8 retains a synthetic empty else arm. */
      if (config.task !== undefined) {
        requests.begin('main')
        agent.followup(createUserMessage({
          content: [{ type: 'text', text: config.task }],
          source: { kind: 'user' },
        }))
      }
    } catch (error) {
      io.stderr.write(`dsh: ${describe(error)}\n`)
      io.exit(1)
    }
```

</details>

**依据 6 · 源码核查**：[packages/app/src/index.ts:168-197](https://github.com/dsh-blue/blue/blob/a05256118b4e5a9898972e0b8eed52b12508ea68/packages/app/src/index.ts#L168-L197)

分叉及过时回退请求的拒绝。

<details>
<summary>查看原文（30行）</summary>

```text
  ctx.on('blue/request-fork', () => {
    enqueue(async () => {
      const agent = current.current()
      if (agent === null) {
        io.stderr.write('dsh: no live session to fork\n')
        return
      }
      try {
        const forked = await controller.fork({ sessionId: agent.id })
        select(await resolve(String(forked.sessionId)))
      } catch (error) {
        io.stderr.write(`dsh: could not fork session ${String(agent.id)}: ${describe(error)}\n`)
      }
    })
  })

  ctx.on('blue/request-rewind', (sessionId, atSeq) => {
    enqueue(async () => {
      const agent = current.current()
      if (agent === null || String(agent.id) !== sessionId) {
        io.stderr.write(`dsh: rewind request is stale for session ${sessionId}\n`)
        return
      }
      try {
        const forked = await controller.fork({ sessionId: agent.id, atSeq })
        select(await resolve(String(forked.sessionId)))
      } catch (error) {
        io.stderr.write(`dsh: could not rewind session ${sessionId}: ${describe(error)}\n`)
      }
    })
```

</details>

#### 缺口

- 无真实终端加载、恢复与中断结果
  **影响**：不能推断用户会话可无损跨端接续
  **进一步探讨**：用单次任务和旧会话的隔离 runtime 比对会话 ID、终态和退出

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 插件如何注册面板，以及持久会话和界面扩展的生命周期怎样分隔？

**研究主题**：功能与机制、依赖、兼容与流程、工程质量与复用、缺陷与关键质疑

#### 完整回答

终端组件是与原生 DSH 服务同图的 Cordis 组合，补丁没有创建专用的插件隔离运行时。Blue API 实际注册 pane、overlay、status、editor 扩展服务，示例插件只声明 bluePanes 即可贡献终端底栏，使用结构化渲染节点，无需找浏览器 DOM。面板服务在注册时用 effect 绑定解绑，重复 ID 被拒绝，观察者可随生命周期清理；会话持久化仍在 DSH 的服务内。因这些第三方普通 Cordis 插件可依赖共享服务，面板定义接口只是扩展能力，不能赋予外来代码额外安全隔离。依赖固定于作者测试的 DSH alpha 栈，兼容声明或共同服务不能证明现有 Web 插件不改界面就能加载。

#### 证据与依据

**依据 1 · 源码核查**：[packages/bundle/blue/cordis.patch.yml:82-107](https://github.com/dsh-blue/blue/blob/a05256118b4e5a9898972e0b8eed52b12508ea68/packages/bundle/blue/cordis.patch.yml#L82-L107)

扩展和产品共用 Cordis 服务图。

<details>
<summary>查看原文（26行）</summary>

```text
    # Dynamic Cordis plugins enter the same service graph as official Blue
    # code. There is no private realm, service deny-list, or Blue host facade.
    - id: cordis-host-runner
      name: '@deepseek-ai/dsh-cordis-host-runner'

    - id: workspace
      name: '@deepseek-ai/dsh-workspace'

    - id: session-controller
      name: '@deepseek-ai/dsh-api-session-controller'

    - id: session-title-all-prompts-llm
      name: '@deepseek-ai/dsh-session-title-all-prompts-llm'
      config:
        targetWords: 5
        targetCjkCharacters: 10
        maxInputBytes: 4096
        maxOutputTokens: 64
        timeoutMs: 60000

    # Direct Blue UI services. Plugin lifetime is ordinary Cordis Fiber lifetime.
    - id: blue-api
      name: '@dsh-blue/blue-api'

    - id: blue-frontend
      name: '@dsh-blue/blue-frontend'
```

</details>

**依据 2 · 源码核查**：[packages/api/src/index.ts:14-18](https://github.com/dsh-blue/blue/blob/a05256118b4e5a9898972e0b8eed52b12508ea68/packages/api/src/index.ts#L14-L18)

实际注册四类服务。

```text
export function apply(ctx: Context): void {
  ctx.plugin(BluePaneService)
  ctx.plugin(BlueOverlayService)
  ctx.plugin(BlueStatusService)
  ctx.plugin(BlueEditorExtensionService)
```

**依据 3 · 源码核查**：[packages/api/src/services.ts:61-86](https://github.com/dsh-blue/blue/blob/a05256118b4e5a9898972e0b8eed52b12508ea68/packages/api/src/services.ts#L61-L86)

面板登记与 effect 清理。

<details>
<summary>查看原文（26行）</summary>

```text
  constructor(ctx: Context) { super(ctx, 'bluePanes') }
  register(contribution: BluePaneContribution): BluePaneRegistration {
    assertId(contribution.id, 'pane')
    if (typeof contribution.render !== 'function') throw new TypeError(`pane "${contribution.id}" needs a render function`)
    if (this.entries.has(contribution.id)) throw new Error(`pane "${contribution.id}" is already registered`)
    let revision = 0
    let hidden = false
    const frozen = Object.freeze({ ...contribution })
    const publish = (): void => {
      this.entries.set(contribution.id, Object.freeze({ id: contribution.id, contribution: frozen, hidden, revision }))
      this.emit()
    }
    publish()
    const cleanup = this.ctx.effect(() => () => {
      /* v8 ignore else -- Cordis runs and unregisters each effect disposer once. */
      if (this.entries.delete(contribution.id)) this.emit()
    })
    const base = new RefreshHandle(cleanup, () => { revision += 1; publish() })
    return Object.assign(base, {
      setHidden: (value: boolean): void => {
        if (base.disposed || hidden === value) return
        hidden = value
        revision += 1
        publish()
      },
    })
```

</details>

**依据 4 · 源码核查**：[examples/bottom-log/src/index.ts:10-28](https://github.com/dsh-blue/blue/blob/a05256118b4e5a9898972e0b8eed52b12508ea68/examples/bottom-log/src/index.ts#L10-L28)

固定仓库示例使用真实扩展接口。

<details>
<summary>查看原文（19行）</summary>

```text
export const name = '@dsh-blue-example/bottom-log'
export const inject = ['bluePanes']

/** Register a bounded passive log in the bottom surface lane. */
export function apply(ctx: Context): void {
  ctx.bluePanes.register({
    id: 'example.log.recent',
    title: 'Recent activity',
    placement: 'bottom',
    size: { min: 2, preferred: 4, max: 6 },
    narrow: 'bottom',
    render: () => ui.surface({
      chrome: 'lane',
      child: ui.sections([
        { body: ui.text('Plugin loaded', { tone: 'success' }) },
        { body: ui.text('Waiting for the next host event', { tone: 'muted' }) },
      ]),
    }),
  })
```

</details>

**依据 5 · 源码核查**：[packages/bundle/blue/package.json:54-74](https://github.com/dsh-blue/blue/blob/a05256118b4e5a9898972e0b8eed52b12508ea68/packages/bundle/blue/package.json#L54-L74)

固定宿主支持包和 workspace 依赖。

<details>
<summary>查看原文（21行）</summary>

```text
  "dependencies": {
    "@dsh-blue/blue-api": "workspace:*",
    "@dsh-blue/blue-ui": "workspace:*",
    "@deepseek-ai/dsh-agent-presets": "0.1.2-alpha.3",
    "@deepseek-ai/dsh-api-session-controller": "0.1.2-alpha.3",
    "@deepseek-ai/dsh-cordis-host-runner": "0.1.2-alpha.3",
    "@deepseek-ai/dsh-mcp-client": "0.1.2-alpha.3",
    "@deepseek-ai/dsh-session-title-all-prompts-llm": "0.1.2-alpha.3",
    "@deepseek-ai/dsh-tool-subagent": "0.1.2-alpha.3",
    "@deepseek-ai/dsh-workspace": "0.1.2-alpha.3",
    "@dsh-blue/blue-app": "workspace:*",
    "@dsh-blue/blue-conversation": "workspace:*",
    "@dsh-blue/blue-core": "workspace:*",
    "@dsh-blue/blue-frontend": "workspace:*",
    "@dsh-blue/blue-interaction": "workspace:*",
    "@dsh-blue/blue-transcript": "workspace:*"
  },
  "peerDependencies": {
    "@deepseek-ai/dsh-invariants": "^0.1.2-alpha.3",
    "@deepseek-ai/cordis": "^4.0.2"
  },
```

</details>

#### 缺口

- 缺独立外部插件、不同终端尺寸和安装层级的验收
  **影响**：无法确认动态卸载、并发面板布局或 Web 插件兼容
  **进一步探讨**：用只输出静态文本的合成面板验证加载、宽窄显示与卸载

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 归档版本仍值得研究什么，如何判断能否采用？

**研究主题**：采用判断、效果与总成本、新假设与验证

#### 完整回答

仓库固定说明在标题直接标记归档并声明后继项目，当前这份源码不应承担生产维护。项目声明的固定源码版本 0.2.0-alpha.1；本轮采集的 npm latest 为 0.1.1-rc.2，因此安装 latest 不能直接复现本轮 Git 树。不能确认 alpha 标签的实包或后继项目与此组件兼容。优先把固定代码用于理解 dsh-base、会话控制与终端 UI 服务如何组合，若要试也限一次性无敏感配置，核实际启动器是否提供退出能力、终端输入和会话完整性；安装过程或宿主契约无法固定便退回已验证的宿主界面。

设计假设是用可跑的兼容矩阵把构建、实际注入和退出都显示为独立检查，从而让扩展作者在依赖漂移后区分包能找到和终端应用可运行。现有端到端测试夹具含 FakeTerminal 与 fakeAgent，适合隔离验证组合假设，但不能代替真实终端和宿主。若固定接口矩阵不能帮助定位错误层级，独立核程序日志即可。

#### 证据与依据

**依据 1 · 作者声明**：[README.md:1-19](https://github.com/dsh-blue/blue/blob/a05256118b4e5a9898972e0b8eed52b12508ea68/README.md#L1-L19)

作者公告归档、迁移与固定兼容背景。

<details>
<summary>查看原文（19行）</summary>

```text
# Blue

> **Blue has become [Mayfly](https://github.com/Ephemeral-AI-Lab/mayfly)** — a dsh-based multi-agent terminal. This repository is archived and no longer maintained; the project now lives at **[may-fly.dev](https://may-fly.dev/)**.

[![CI](https://github.com/Ephemeral-AI-Lab/mayfly/actions/workflows/ci.yml/badge.svg)](https://github.com/Ephemeral-AI-Lab/mayfly/actions/workflows/ci.yml)
[![Node](https://img.shields.io/badge/node-%5E22.19%20%7C%7C%20%3E%3D24-339933)](#usage)
[![pnpm](https://img.shields.io/badge/pnpm-11-F69220)](#usage)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue)](LICENSE)
[![Docs](https://img.shields.io/badge/docs-may--fly.dev-8B5CF6)](https://may-fly.dev/en/)
[![Chat](https://img.shields.io/badge/chat-Feishu%20group-3370FF)](https://github.com/Ephemeral-AI-Lab/mayfly/issues)

English | [中文](README.zh.md)

Blue is an interactive terminal UI for
[DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness) (`dsh`).
It is an out-of-tree Cordis bundle over `dsh-base`, built against Harness
`0.1.2-alpha.3`. Blue `0.2.0-alpha.1` deliberately uses the same plugin
model as dsh Web: plugins are ordinary Cordis siblings and consume native dsh
services directly.
```

</details>

**依据 2 · 源码核查**：[packages/bundle/blue/package.json:18-34](https://github.com/dsh-blue/blue/blob/a05256118b4e5a9898972e0b8eed52b12508ea68/packages/bundle/blue/package.json#L18-L34)

源码版本及实际出包导出。

<details>
<summary>查看原文（17行）</summary>

```text
  "version": "0.2.0-alpha.1",
  "publishConfig": {
    "access": "public"
  },
  "type": "module",
  "main": "lib/index.js",
  "types": "lib/types/index.d.ts",
  "exports": {
    ".": {
      "types": "./lib/types/index.d.ts",
      "default": "./lib/index.js"
    },
    "./invariant": {
      "types": "./lib/types/invariant.d.ts",
      "default": "./lib/invariant.js"
    },
    "./cordis.patch.yml": "./cordis.patch.yml",
```

</details>

**依据 3 · 源码核查**：[packages/app/src/index.ts:74-80](https://github.com/dsh-blue/blue/blob/a05256118b4e5a9898972e0b8eed52b12508ea68/packages/app/src/index.ts#L74-L80)

应用缺启动器 appExit 立即失败。

```text
export function apply(ctx: Context, config: Config): void {
  const exit = ctx.get('appExit')
  if (exit === undefined) throw new Error('blue-app: the launcher must provide ctx.appExit before the tree mounts')
  const io: BlueIo = { stderr: internals.stderr, exit }
  const current = new BlueCurrentAgentService(ctx)
  const requests = createBlueRequestController(ctx)
  const controller = ctx.sessionController
```

**依据 4 · 作者声明**：[packages/bundle/blue/tests/e2e-boot.ts:24-33](https://github.com/dsh-blue/blue/blob/a05256118b4e5a9898972e0b8eed52b12508ea68/packages/bundle/blue/tests/e2e-boot.ts#L24-L33)

夹具使用 FakeTerminal，未运行。

<details>
<summary>查看原文（10行）</summary>

```text
  BlueScreenService,
  BlueTerminalInfoService,
} from '../../../core/src/index.ts'
import { mountBlueSurfaceRenderer } from '../../../core/src/surface-renderer.ts'
import { startBlueTerminal } from '../../../core/src/terminal.ts'
import type { BlueTerminalRuntime } from '../../../core/src/terminal.ts'
import * as themeDarkPlugin from '../../../core/src/theme-dark.ts'
import { FakeTerminal } from '../../../core/tests/fake-terminal.ts'
import { mkdtempTracked, registerTempDirCleanup } from '../../../core/tests/temp-dir.ts'

```

</details>

**依据 5 · 作者声明**：[packages/bundle/blue/tests/e2e-boot.ts:280-306](https://github.com/dsh-blue/blue/blob/a05256118b4e5a9898972e0b8eed52b12508ea68/packages/bundle/blue/tests/e2e-boot.ts#L280-L306)

构建 fake agent 与启动器退出注入。

<details>
<summary>查看原文（27行）</summary>

```text
  const forks: Array<{ sessionId: unknown, atSeq?: number }> = []
  const createAgent = (prefix: string): FakeAgent => {
    const agent = fakeAgent(`${prefix}-${String(++sequence)}`)
    agents.set(String(agent.id), agent)
    return agent
  }
  const controller = {
    created,
    forks,
    async create() {
      const agent = createAgent('session')
      created.push(String(agent.id))
      return { sessionId: agent.id }
    },
    async resolveAgent(id: unknown) {
      const agent = agents.get(String(id))
      return agent === undefined ? { error: new Error(`unknown session ${String(id)}`) } : { agent }
    },
    async fork(input: { sessionId: unknown, atSeq?: number }) {
      forks.push(input)
      const agent = createAgent('fork')
      return { sessionId: agent.id }
    },
  }
  ctx.provide('appExit', (code: number) => { exits.push(code) })
  ctx.provide('blueStartup', { task: undefined, resume: undefined } as never)
  ctx.provide('agents', { get: (id: unknown) => agents.get(String(id)), list: () => [...agents.values()] } as never)
```

</details>

#### 缺口

- 没有同版本最新发行、后继项目及真实宿主证据
  **影响**：不能用归档包的源码结论外推新项目
  **进一步探讨**：隔离固定版本核心后对照实际包标签、终端与会话契约

[返回分类](../../views/categories/INFRASTRUCTURE.md) · [返回首页](../../../README.md)
