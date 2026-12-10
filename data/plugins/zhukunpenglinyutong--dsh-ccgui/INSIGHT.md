# DSH CCGUI

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

源码版本：[2307b86](https://github.com/zhukunpenglinyutong/dsh-ccgui/tree/2307b86ccaeceb9a79bc1007ec6f836fc00e4ea6)

<!-- BEGIN META -->
[![GitHub ★ 62](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=62&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/zhukunpenglinyutong/dsh-ccgui) [![npm 30d 2,739](https://img.shields.io/static/v1?label=npm+30d&message=2%2C739&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-ccgui) [![最新发布 2026-11-12](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-12&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-ccgui)
<!-- END META -->

> **功能**：在 DeepSeek Harness 会话中接入使用 ACP 的 Agent CLI，展示其工具调用、审批请求和工作区改动。

> **亮点**：[Q01](#research-q01) 将外部进程注册为宿主模型路线，沿用 DSH 会话与界面。[Q02](#research-q02) 会话 ID、复接和状态镜像增加了边界明确的续接行为。

> **主要限制**：[Q02](#research-q02) 转录、外部上下文和停止各有状态，[Q03](#research-q03) 宿主审批只能回应 CLI 提交的请求。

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
  - [Q01 · 已有一套 CLI 的开发者能从 DSH 复用哪些东西？](#detail-section-11)
  - [Q02 · 旧聊天仍显示时，实际 CLI 上下文和停止状态如何判断？](#detail-section-12)
  - [Q03 · 审批卡、沙箱和自动审查覆盖到哪里？](#detail-section-13)
  - [Q04 · 何时值得采用，如何检验统一界面节省交付时间？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：已有 ACP CLI 账号的开发者，从 DSH 管理一个可验证的改动和其工作区差异。

直接在现有 CLI 和 Git 工具中完成操作，按原生状态验收变更、授权和完成。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| ACP 路由 | 调用已配置 CLI | 真实账号与进程 |
| 续接 | 保留外部会话 | 失败时可能新建 |
| 审批镜像 | 宿主处理实际 ACP 请求 | 其他操作由 CLI 权限决定 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| 兼容 DSH、Node 和 ACP CLI | 是 | 加载与运行所选代理 | 沿用终端 |
| 已授权账号和模型 | 实际请求需要 | 处理工作区任务 | 启动或调用失败 |
| 非 CLI 审查提供方 | 可选 | 处理自动审查 | 不自动代选 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 准备 | 安装对应环境，确认 CLI 模式 | 会话指向正确目录 |
| 提交 | 做一个小改动并读工具事件 | 核对文件差异和验证 |
| 退出 | 关闭会话并核对进程 | 如不明确，回原终端 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次 | 可能下载适配器 | 登录和版本选择 | 实际冷启动未测 |
| 持续 | 模型和可选审查费用 | 核对权限和工作区 | 真实账单未知 |
| 恢复 | 重发与重验可能计费 | 查转录、文件与后台 | 进程退出不是工作区回滚 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 同一界面 | 显示会话及工具镜像 | 复核时间 |
| 复接 | 按能力接回或新建 | 各 CLI 成功率 |
| 审批 | 处理 CLI 实际问询 | 其他操作的真实隔离 |

> **思考**：[Q02](#research-q02) 转录、外部上下文和停止各有状态，[Q03](#research-q03) 宿主审批只能回应 CLI 提交的请求。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01) 将外部进程注册为宿主模型路线，沿用 DSH 会话与界面。[Q02](#research-q02) 会话 ID、复接和状态镜像增加了边界明确的续接行为。

[Q02](#research-q02) 会话恢复按能力协商。[Q03](#research-q03) 宿主提供审批，外部 CLI 仍决定何时询问。

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q02](#research-q02) 转录、外部上下文和停止各有状态，[Q03](#research-q03) 宿主审批只能回应 CLI 提交的请求。

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q04](#research-q04) 先观察单代理对照，在退出后核对工作目录和进程。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定源码支持宿主注册、ACP 会话及审批。未运行固定版和真实 CLI，停止、权限与费用仍待确认。

- 已检查：作者 README、包清单、源码路径 package.json、cordis.patch.yml、scripts/build-client.mjs、src/index.ts、src/client/index.tsx、src/session/connect.ts、src/cli-session.ts、src/session/turn-queue.ts、src/session-registry.ts、README.md、src/stdio-transport.ts、src/session/approval-policy.ts、src/git/git-routes.ts、tests/plugin-review-route.test.ts 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：覆盖根插件的 Host、客户端、ACP 启动、恢复、权限和代表性 Git 操作。未运行目标代码或接真实账号。
- 下一步：[Q04](#research-q04) 同任务核对时间、差异、进程和外部会话。

**分析版本**

- **仓库**：[zhukunpenglinyutong/dsh-ccgui](https://github.com/zhukunpenglinyutong/dsh-ccgui)
- **版本号**：1.0.6（[固定提交 2307b86](https://github.com/zhukunpenglinyutong/dsh-ccgui/tree/2307b86ccaeceb9a79bc1007ec6f836fc00e4ea6)）
- **版本日期**：2026-11-12（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q04](#research-q04) 同一个 CLI 用不同界面做相同任务，检验共享界面能否省复核时间且保持相同的权限和结束状态。

[Q04](#research-q04) 同任务核对时间、差异、进程和外部会话。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .cjs | source | 1 | 51 | 45 | 6 | — |
| .md | source | 9 | 783 | — | — | 14582 |
| .mjs | source | 9 | 1336 | 1116 | 123 | — |
| .js | source | 1 | 117 | 73 | 40 | — |
| .ts | source | 85 | 11383 | 7588 | 2847 | — |
| .tsx | source | 35 | 5687 | 4686 | 632 | — |
| .ts | test | 71 | 12023 | 10394 | 357 | — |
| .tsx | test | 21 | 3789 | 3308 | 111 | — |
| .ts | example | 7 | 791 | 643 | 68 | — |
| .mjs | example | 1 | 285 | 258 | 16 | — |
| .tsx | example | 1 | 210 | 178 | 10 | — |

</details>

**活跃度**

[![Issue 未关闭 6](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=6&color=737b86&logo=github)](https://github.com/zhukunpenglinyutong/dsh-ccgui/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 5](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=5&color=737b86&logo=github)](https://github.com/zhukunpenglinyutong/dsh-ccgui/issues?q=is%3Aissue+created%3A2026-11-10T03%3A23%3A35.372Z..2026-12-10T03%3A23%3A35.372Z) [![近30天关闭 1](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=1&color=737b86&logo=github)](https://github.com/zhukunpenglinyutong/dsh-ccgui/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-10T03%3A23%3A35.372Z..2026-12-10T03%3A23%3A35.372Z)



统计日期：2026-12-10。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：开发者把已有 ACP CLI 接进 DSH 做代码交付，能复用哪些会话和界面，又要保留哪些外部权限和恢复判断？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 已有一套 CLI 的开发者能从 DSH 复用哪些东西？

**研究主题**：场景与需求、功能与机制、贡献与相对优势

#### 完整回答

有 CLI 账号和项目设置的开发者可以从 DSH 选 ACP CLI，提交可复核改动，再看工具事件、文件差异和实际发出的审批。终端流程需要在 CLI、Git 和会话间切换，但仍提供 CLI 原生特性。合格交付应核对实际目录差异、验证和 CLI 回应。

Cordis 根包加载内置的 ACP 代理。Host 按 provider 注册模型适配器，只有该代理路由被选时才暴露用于镜像 CLI 事件的工具。Web 注册输入区、模型与模式以及变更视图等入口。Host 在会话目录用子进程的标准输入输出走 ACP。账号、循环、执行与权限继续由实际 CLI 管理。插件将已有代理接入宿主会话，并管理其进程和协议；更换界面不改变现有模型提供商的账单。

#### 证据与依据

**依据 1 · 源码核查**：[package.json:16-34](https://github.com/zhukunpenglinyutong/dsh-ccgui/blob/2307b86ccaeceb9a79bc1007ec6f836fc00e4ea6/package.json#L16-L34)

Host 和客户端出口。

<details>
<summary>查看原文（19行）</summary>

```text
  "main": "lib/index.js",
  "types": "lib/index.d.ts",
  "exports": {
    ".": {
      "types": "./lib/index.d.ts",
      "default": "./lib/index.js"
    },
    "./client": {
      "default": "./lib/client.js"
    },
    "./package.json": "./package.json"
  },
  "files": [
    "lib",
    "cordis.patch.yml",
    "assets/logo.png",
    "LICENSE",
    "THIRD_PARTY_NOTICES.md"
  ],
```

</details>

**依据 2 · 源码核查**：[cordis.patch.yml:4-36](https://github.com/zhukunpenglinyutong/dsh-ccgui/blob/2307b86ccaeceb9a79bc1007ec6f836fc00e4ea6/cordis.patch.yml#L4-L36)

实际挂载及配置。

<details>
<summary>查看原文（33行）</summary>

```text
- insert:
    - id: ccgui
      name: dsh-ccgui
      config:
        agents:
          - id: claude
            name: Claude Code
            command: npx
            args: [-y, '@agentclientprotocol/claude-agent-acp@0.101.0']
          - id: kimi
            name: Kimi CLI
            command: npx
            args: [-y, '@moonshot-ai/kimi-code@2.5.2', acp]
          - id: codex
            name: Codex CLI
            command: npx
            args: [-y, '@agentclientprotocol/codex-acp@2.5.0']
          - id: pi
            name: PI CLI
            command: npx
            args: [-y, 'pi-acp@0.0.34']
          - id: omp
            name: OMP CLI
            command: omp
            args: [acp]
          - id: opencode
            name: OpenCode
            command: opencode
            args: [acp]
          - id: codebuddy
            name: CodeBuddy CLI
            command: codebuddy
            args: [--acp]
```

</details>

**依据 3 · 源码核查**：[scripts/build-client.mjs:6-15](https://github.com/zhukunpenglinyutong/dsh-ccgui/blob/2307b86ccaeceb9a79bc1007ec6f836fc00e4ea6/scripts/build-client.mjs#L6-L15)

Web 构建映射。

<details>
<summary>查看原文（10行）</summary>

```text
const { version } = JSON.parse(await readFile(new URL('../package.json', import.meta.url), 'utf8'))

await build({
  entryPoints: ['src/client/index.tsx'],
  outfile: 'lib/client.js',
  bundle: true,
  format: 'cjs',
  platform: 'browser',
  target: 'es2022',
  jsx: 'automatic',
```

</details>

**依据 4 · 源码核查**：[src/index.ts:246-267](https://github.com/zhukunpenglinyutong/dsh-ccgui/blob/2307b86ccaeceb9a79bc1007ec6f836fc00e4ea6/src/index.ts#L246-L267)

模型路由和工具镜像。

<details>
<summary>查看原文（22行）</summary>

```text
  private registerRoutes(): void {
    const { ctx, registry, catalog } = this
    if (registry.providers.length > 0) {
      ctx.llm.registerAdapter(
        [...registry.providers],
        new CliBridgeAdapter({
          labelFor: (provider) => registry.labelFor(provider),
          resolveSession: (provider, sessionId) => registry.resolveSession(provider, sessionId),
          ptcWrapFor: (provider, sessionId) => registry.ptcWrapFor(provider, sessionId),
          currentTurnMessageIds: (sessionId) => registry.currentTurnMessageIds(sessionId),
          modelsFor: (provider) => catalog.listModels(provider),
          modelName: (provider, model) => catalog.modelName(provider, model),
          reasoningFor: (provider, model) => catalog.reasoning(provider, model),
          auxiliaryStream: (options) => this.auxiliaryStream(options),
        }),
      )
    }
    // Admitted only for steps a CLI runs, so no other model ever sees this tool, and a
    // CLI works from any mode without its calls needing a preset of their own.
    ctx.tools.register(createCliTool({ waitForTool: (exec) => registry.waitForTool(exec) }), {
      when: ({ modelSelection }) => registry.isCliRoute(modelSelection.provider),
    })
```

</details>

**依据 5 · 源码核查**：[src/index.ts:359-377](https://github.com/zhukunpenglinyutong/dsh-ccgui/blob/2307b86ccaeceb9a79bc1007ec6f836fc00e4ea6/src/index.ts#L359-L377)

按会话目录创建 ACP 传输。

<details>
<summary>查看原文（19行）</summary>

```text
  private openTransport(agent: CliAgentConfig, cwd: string, handlers: TransportHandlers): AcpTransport {
    const fromCache = startFromNpxCache(
      { argv: [agent.command, ...agent.args], env: this.loginPath.apply(agent.env) },
      {
        npxCache: npxCacheDir(process.env, homedir(), process.platform),
        path: process.env.PATH,
      },
    )
    const { argv, env } = startOnWindows(fromCache, process.platform, process.env)
    return openStdioTransport(
      {
        argv,
        cwd,
        env,
        graceMs: this.config.disposeGraceMs,
        eofGraceMs: this.config.disposeEofGraceMs,
        spawn: (spec) => this.ctx.subprocess.spawn(spec),
      },
      handlers,
```

</details>

**依据 6 · 源码核查**：[src/client/index.tsx:403-412](https://github.com/zhukunpenglinyutong/dsh-ccgui/blob/2307b86ccaeceb9a79bc1007ec6f836fc00e4ea6/src/client/index.tsx#L403-L412)

Web 会话控件注册。

<details>
<summary>查看原文（10行）</summary>

```text
export function apply(ctx: ClientContext): void {
  ctx.effect(installStyles, 'ccgui: styles')
  const cliPrefs = createCliPrefs(BROWSER_STORAGE)
  registerComposerSlots(ctx, cliPrefs)
  registerModeSeat(ctx)
  registerSessionMarks(ctx)
  const settings = createFeatureSettings(BROWSER_STORAGE)
  registerSettingsPage(ctx, settings, cliPrefs)
  registerSwitchableFeatures(ctx, settings)
  registerAddToChat(ctx)
```

</details>

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 旧聊天仍显示时，实际 CLI 上下文和停止状态如何判断？

**研究主题**：功能与机制、工程质量与复用、缺陷与关键质疑

#### 完整回答

CLI 初始化返回能力后，已保存外部会话 ID 优先按声明用 resume；没有 resume 时可按支持情况用 load，其历史更新无需再次显示。所选恢复失败或没有恢复能力时新建，并给出新外部上下文提示。DSH 转录继续显示，外部上下文可能已换。启动也有上限，适配器下载或登录等待可能触发。

后续轮次排队。取消先做协议请求，超期转超时处理，关闭会话另走进程释放。作者观察到部分 CLI 结束回合后，已经启动的后台命令还在运行；因此再次提交应先核对工作目录和进程。初始化会按 CLI 可用能力记录图片支持，具体图库交付需按目标版本核查。

#### 证据与依据

**依据 1 · 源码核查**：[src/session/connect.ts:42-82](https://github.com/zhukunpenglinyutong/dsh-ccgui/blob/2307b86ccaeceb9a79bc1007ec6f836fc00e4ea6/src/session/connect.ts#L42-L82)

连接、恢复、失败降级与图片能力。

<details>
<summary>查看原文（41行）</summary>

```text
export async function openSession(request: OpenSessionRequest): Promise<OpenedSession> {
  const { openTransport, handlers, cwd, nativeSessionId, model, onTransport } = request
  const transport = openTransport(handlers)
  onTransport(transport)
  const { agentCapabilities } = await transport.initialize()
  const acceptsImages = agentCapabilities?.promptCapabilities?.image === true
  if (nativeSessionId === undefined) {
    const { sessionId, configOptions } = await transport.newSession(cwd)
    model.adopt(configOptions, true)
    return { acpSessionId: sessionId, reattachFailed: false, acceptsImages }
  }
  const attached = await reattach(request, transport, nativeSessionId, {
    resume: agentCapabilities?.sessionCapabilities?.resume != null,
    load: agentCapabilities?.loadSession === true,
  })
  return { ...attached, acceptsImages }
}

async function reattach(
  { cwd, model, onError }: OpenSessionRequest,
  transport: AcpTransport,
  sessionId: string,
  can: { readonly resume: boolean; readonly load: boolean },
): Promise<Attached> {
  try {
    if (can.resume) {
      model.adopt(await transport.resumeSession(sessionId, cwd), false)
      return { acpSessionId: sessionId, reattachFailed: false }
    }
    if (can.load) {
      // session/load replays the conversation as updates. No turn is active yet,
      // so the update handler drops them; the harness already has that history.
      model.adopt(await transport.loadSession(sessionId, cwd), false)
      return { acpSessionId: sessionId, reattachFailed: false }
    }
  } catch (error: unknown) {
    onError?.(error)
  }
  const { sessionId: fresh, configOptions } = await transport.newSession(cwd)
  model.adopt(configOptions, true)
  return { acpSessionId: fresh, reattachFailed: true }
```

</details>

**依据 2 · 源码核查**：[src/cli-session.ts:271-282](https://github.com/zhukunpenglinyutong/dsh-ccgui/blob/2307b86ccaeceb9a79bc1007ec6f836fc00e4ea6/src/cli-session.ts#L271-L282)

新上下文的状态提醒。

<details>
<summary>查看原文（12行）</summary>

```text
    }
    // Told only now because a failed switch ends the harness turn, which clears the queue,
    // and the user still needs to hear this when they send again.
    if (this.owesFreshNotice) {
      this.owesFreshNotice = false
      this.pushFreshSessionNotice()
    }
    this.turns.enqueue({ ids: input.ids, blocks })
  }

  private async promptBlocks(input: UserInput, signal: AbortSignal | undefined): Promise<AcpContentBlock[]> {
    const resolution = { acceptsImages: this.acceptsImages, readImage: this.options.readImage }
```

</details>

**依据 3 · 源码核查**：[src/session/connect.ts:91-103](https://github.com/zhukunpenglinyutong/dsh-ccgui/blob/2307b86ccaeceb9a79bc1007ec6f836fc00e4ea6/src/session/connect.ts#L91-L103)

启动等待期限。

<details>
<summary>查看原文（13行）</summary>

```text
export async function withinStartTimeout(work: () => Promise<void>, timeoutMs: number): Promise<void> {
  const { promise: timedOut, reject } = Promise.withResolvers<never>()
  const seconds = Math.ceil(timeoutMs / MS_PER_SECOND)
  const timer = setTimeout(() => {
    reject(new Error(`等了 ${seconds} 秒没有响应`))
  }, timeoutMs)
  timer.unref()
  try {
    await Promise.race([work(), timedOut])
  } finally {
    clearTimeout(timer)
  }
}
```

</details>

**依据 4 · 源码核查**：[src/session/turn-queue.ts:97-127](https://github.com/zhukunpenglinyutong/dsh-ccgui/blob/2307b86ccaeceb9a79bc1007ec6f836fc00e4ea6/src/session/turn-queue.ts#L97-L127)

取消和继续队列。

<details>
<summary>查看原文（31行）</summary>

```text
  /**
   * Ask the CLI to stop the turn in flight.
   * @param sendCancel - sends `session/cancel` to the CLI.
   */
  beginCancel(sendCancel: () => void): void {
    this.stopping = true
    sendCancel()
    // A CLI that ignores session/cancel would block every later prompt and may keep
    // changing files, so it is stopped outright once the grace period ends.
    this.cancelTimer = setTimeout(() => {
      this.hooks.onCancelTimeout()
    }, this.hooks.cancelGraceMs)
    this.cancelTimer.unref()
  }

  end(event: TurnEnd): void {
    if (!this.running) return
    this.running = false
    clearTimeout(this.cancelTimer)
    const wasCancelling = this.stopping
    this.stopping = false
    this.lifetime.abort()
    this.hooks.onEnd(event, wasCancelling)
    this.ended.resolve()
    this.pump()
  }

  /** Send the next queued prompt if no turn is running and the session can take one. */
  pump(): void {
    if (this.running) return
    const target = this.hooks.target()
```

</details>

**依据 5 · 源码核查**：[src/session-registry.ts:320-333](https://github.com/zhukunpenglinyutong/dsh-ccgui/blob/2307b86ccaeceb9a79bc1007ec6f836fc00e4ea6/src/session-registry.ts#L320-L333)

关闭进程及等待退出。

<details>
<summary>查看原文（14行）</summary>

```text
  /** Stop the process only; the harness session and its open turn carry on. */
  private stopSession(sessionId: string, reason?: string): void {
    const live = this.sessions.get(sessionId)
    if (live === undefined) return
    this.sessions = without(this.sessions, sessionId)
    const stoppedSelf = live.session.dispose(false, reason).catch((error: unknown) => {
      this.deps.warn(`ccgui: failed to stop ${live.provider}: ${String(error)}`)
    })
    // Chained so that quick replacements still wait for the oldest process, not
    // only the latest one, which may never have started.
    const stopped = Promise.all([this.stopping.get(sessionId), stoppedSelf]).then(() => {
      if (this.stopping.get(sessionId) === stopped) this.stopping = without(this.stopping, sessionId)
    })
    this.stopping = new Map([...this.stopping, [sessionId, stopped]])
```

</details>

**依据 6 · 作者声明**：[README.md:174-184](https://github.com/zhukunpenglinyutong/dsh-ccgui/blob/2307b86ccaeceb9a79bc1007ec6f836fc00e4ea6/README.md#L174-L184)

作者报告不同 CLI 停止结果。

<details>
<summary>查看原文（11行）</summary>

```text
| CLI | 写文件和执行命令 | 按停止 |
| --- | --- | --- |
| Claude Code | auto 模式不询问；手动模式走 DSH 审批卡片 | 命令结束；**放到后台的命令继续跑** |
| Kimi CLI | 尚未验证 | 尚未验证 |
| Codex CLI | 不询问，直接执行 | 回合结束；**已启动的命令继续跑** |
| PI CLI | 不询问，直接执行 | 命令结束 |
| OMP CLI | 不询问，直接执行 | 回合结束 |
| OpenCode | 按它的权限配置询问，走 DSH 审批卡片 | 命令结束 |
| CodeBuddy CLI | 尚未验证 | 尚未验证 |

继续跑的后台命令在会话关闭时才结束。表中是默认配置下在一台机器上的实测结果，配置和版本不同结果也可能不同。
```

</details>

#### 缺口

- 未在固定版运行真实 CLI 恢复和停止。
  **影响**：同时显示旧聊天与新外部上下文时可能误判任务。
  **进一步探讨**：在隔离目录对照外部会话确认、文件变化与关闭后进程。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 审批卡、沙箱和自动审查覆盖到哪里？

**研究主题**：依赖、兼容与流程、工程质量与复用、缺陷与关键质疑

#### 完整回答

桥通过 ACP 初始化明确不提供文件和终端能力给代理，CLI 自己执行并决定何时询问。宿主审批只接已经存在的请求，再将决定映射成该次 CLI 选项。宿主处于 never 时，会话临时切成 ask 并在并发请求完成后尝试恢复。CLI 模式与宿主访问设置分别作用。提前执行后才上报的动作无法由审查拒绝撤回。

可选自动审查转给用户指定的非 CLI provider，移动原始审查请求，包括上下文，未配置则失败；不沿用 CLI 推理档位。PTC 受 run_code 包装与宿主超时限制。Git 面板是独立功能，HTTP 先问宿主连接的可信判定再分发 Git 操作。它与外部 CLI 的执行权限是两个路径。

#### 证据与依据

**依据 1 · 源码核查**：[src/stdio-transport.ts:259-274](https://github.com/zhukunpenglinyutong/dsh-ccgui/blob/2307b86ccaeceb9a79bc1007ec6f836fc00e4ea6/src/stdio-transport.ts#L259-L274)

外部 CLI 不采用宿主文件和终端能力。

<details>
<summary>查看原文（16行）</summary>

```text
  return {
    // No client capabilities are advertised: the CLI keeps using its own file
    // system and terminal, and the harness only observes what it reports.
    initialize: () =>
      untilClosed(
        agent.request(methods.agent.initialize, {
          protocolVersion: PROTOCOL_VERSION,
          clientCapabilities: {},
        }),
      ),
    ...sessionOperations(agent, untilClosed, turnStderr(child)),
    dispose: (force = false) => {
      if (force) child.terminate()
      return (disposal ??= stopChild(child, spec.eofGraceMs))
    },
  }
```

</details>

**依据 2 · 源码核查**：[src/index.ts:345-356](https://github.com/zhukunpenglinyutong/dsh-ccgui/blob/2307b86ccaeceb9a79bc1007ec6f836fc00e4ea6/src/index.ts#L345-L356)

已有审批请求接入宿主。

<details>
<summary>查看原文（12行）</summary>

```text
  private ask(agent: Agent, { reason, callId }: PermissionAsk, signal: AbortSignal): Promise<ApprovalOutcome> {
    const approval = this.ctx.get('approval')
    if (approval === undefined) return Promise.resolve('unavailable')
    return this.askPolicy.asking(approval, agent, () =>
      approval.request({
        agent,
        toolName: CLI_TOOL_NAME,
        reason,
        signal,
        ...(callId === undefined ? {} : { callId: callId as ToolRunContext['callId'] }),
      }),
    )
```

</details>

**依据 3 · 源码核查**：[src/session/approval-policy.ts:41-75](https://github.com/zhukunpenglinyutong/dsh-ccgui/blob/2307b86ccaeceb9a79bc1007ec6f836fc00e4ea6/src/session/approval-policy.ts#L41-L75)

临时询问、并发与恢复。

<details>
<summary>查看原文（35行）</summary>

```text
  async asking<T>(approval: PolicyHolder, agent: Agent, ask: () => Promise<T>): Promise<T> {
    const { session } = agent
    if (!this.lift(approval, session)) return ask()
    try {
      return await ask()
    } finally {
      this.release(approval, session)
    }
  }

  /** @returns whether this question runs under a lift that must be released. */
  private lift(approval: PolicyHolder, session: Session): boolean {
    const held = this.open.get(session)
    if (held === undefined) {
      if (approval.overrideOf?.(session) !== 'never') return false
      setApprovalPolicy(session, 'ask')
    }
    this.open = new Map([...this.open, [session, (held ?? 0) + 1]])
    return true
  }

  private release(approval: PolicyHolder, session: Session): void {
    const left = (this.open.get(session) ?? 1) - 1
    this.open =
      left > 0 ? new Map([...this.open, [session, left]]) : new Map([...this.open].filter(([key]) => key !== session))
    // Only this lift is undone. A stance set to "never" meanwhile already holds; an "ask"
    // set meanwhile cannot be told apart from the lift, and is undone with it.
    if (left > 0 || approval.overrideOf?.(session) !== 'ask') return
    try {
      setApprovalPolicy(session, 'never')
    } catch (error: unknown) {
      // The answer is already decided; a stance that cannot be written back must not undo it.
      this.warn(
        `ccgui: could not restore the never-ask stance: ${error instanceof Error ? error.message : String(error)}`,
      )
```

</details>

**依据 4 · 源码核查**：[src/index.ts:280-305](https://github.com/zhukunpenglinyutong/dsh-ccgui/blob/2307b86ccaeceb9a79bc1007ec6f836fc00e4ea6/src/index.ts#L280-L305)

指定非 CLI 审查服务与请求处理。

<details>
<summary>查看原文（26行）</summary>

```text
  /**
   * The reviewer's route, only ever the one the user configured. The review carries the
   * conversation, so picking a provider on the user's behalf would send their code, and the
   * bill, somewhere they never chose. A CLI route would hand the review back to this adapter.
   */
  private async reviewRoute(): Promise<ReviewRoute> {
    const { reviewProvider, reviewModel } = this.config
    if (reviewProvider === '') throw new LlmError(REVIEW_ROUTE_UNSET, 'UNSUPPORTED_OPTION')
    if (isCliRoute(reviewProvider)) throw new LlmError(REVIEW_ROUTE_IS_CLI, 'UNSUPPORTED_OPTION')
    const model = reviewModel === '' ? await this.firstModel(reviewProvider) : reviewModel
    if (model === undefined) throw new LlmError(REVIEW_MODEL_MISSING, 'UNSUPPORTED_OPTION')
    return { provider: reviewProvider, model }
  }

  /**
   * Reviewer calls arrive stamped with the main agent's CLI route. Re-route them
   * to a stateless provider, keeping the frozen request intact, so the review
   * policy and history never become a `session/prompt` in the user's CLI turn. The
   * reasoning level stays behind: it was chosen for the CLI's model, and the harness
   * refuses a level the reviewer's model does not offer.
   */
  private async *auxiliaryStream(options: GenerateOptions): AsyncGenerator<StreamChunk> {
    const route = await this.reviewRoute()
    const { reasoningEffort: _cliEffort, ...request } = options
    yield* this.ctx.llm.stream({ ...request, provider: route.provider, model: route.model })
  }
```

</details>

**依据 5 · 源码核查**：[src/git/git-routes.ts:63-91](https://github.com/zhukunpenglinyutong/dsh-ccgui/blob/2307b86ccaeceb9a79bc1007ec6f836fc00e4ea6/src/git/git-routes.ts#L63-L91)

Git 面板独立连接校验。

<details>
<summary>查看原文（29行）</summary>

```text
export function gitHandler(
  spawn: Spawn,
  connection: GitConnection,
  warn: (message: string) => void,
): (req: IncomingMessage, res: ServerResponse) => Promise<void> {
  return async (req, res) => {
    const rejection = connection.requestRejection(req)
    if (rejection !== undefined) {
      sendJson(res, rejection, { success: false, error: '未授权' })
      return
    }
    if (req.method !== 'POST') {
      sendJson(res, 405, { success: false, error: '只支持 POST' }, { allow: 'POST' })
      return
    }
    const name = (req.url ?? '').split('?')[0]?.split('/').pop() ?? ''
    const operation = operationOf(name)
    if (operation === undefined) {
      sendJson(res, 404, { success: false, error: '接口不存在' })
      return
    }
    try {
      const data = await runOperation(spawn, operation, asBody(await readJson(req)))
      sendJson(res, 200, { success: true, data })
    } catch (error: unknown) {
      const status = error instanceof BodyTooLarge ? 413 : error instanceof SyntaxError ? 400 : statusFor(error)
      if (status === 500) warn(`ccgui: git ${operation} failed: ${messageOf(error)}`)
      sendJson(res, status, { success: false, error: status === 500 ? 'Git 操作失败，请查看日志' : messageOf(error) })
    }
```

</details>

**依据 6 · 作者声明**：[README.md:78-86](https://github.com/zhukunpenglinyutong/dsh-ccgui/blob/2307b86ccaeceb9a79bc1007ec6f836fc00e4ea6/README.md#L78-L86)

作者说明 PTC 与代理模式。

```text
<details>
<summary>细节</summary>

- 没安装的 CLI 也会列出来，发消息时提示无法启动。
- 选中 CLI 后插件才启动它询问模型，刚选中时菜单里只有它的名字，通常 1 秒左右换成真实列表；`npx` 启动的 CLI 第一次还要等下载。
- 费用和账号都走 CLI 自己的配置。比如 Codex 配了中转服务时，菜单里的模型不一定都能用，错误会原样显示。
- 标准模式和 PTC 模式都能用。PTC 模式只接受 `run_code`，所以 CLI 的每次工具调用会包成一个 `run_code` 程序，工具卡片显示为 `run_code`，不是终端或 diff 卡片。单次工具调用（包括等你审批的时间）受 PTC 运行时的超时上限约束，超时会取消 CLI 这一轮，跑很久的构建或测试建议切回标准模式。PTC 运行时不是 TypeScript 函数体格式时无法包装，会提示切回标准模式。
- 模型名保持 CLI 给的原样，右侧小字显示 CLI 报告的简短描述，比如 CodeBuddy 的消耗倍率（如 `x0.29 credits`），所以免费档和付费档、以及其它模型的倍率都能在菜单里看到；同名的模型也靠它区分。只有带数字、不超过 20 个字符、不像句子的描述才会显示，宣传语一类的长句不上屏；同名模型的描述不显示时，名字后面会补上 id。会话里显示的当前模型名不带倍率。
- CLI 名字右边是「CLI 模式」按钮，列的是该 CLI 通过 ACP 自己报告的模式（例如 accept edits、plan），id 和名字原样使用，与 DSH 的访问模式（`/permission`）无关。进程在运行时选中当场生效；进程还没起来时先记下，随下一条消息一起发出，按钮上会写「下一条消息发送时生效」。CLI 不接受这个模式时，消息照常发出，回复开头会说明没切成、这条消息按哪个模式运行，这次选择随即作废，不会在之后的消息里重试。还没开始的会话显示的是 CLI 新启动时的默认模式，不受其它会话里切换的影响。CLI 一个模式都没报告时按钮不出现，输入框里照常显示 DSH 的访问模式。
```

**依据 7 · 作者声明**：[README.md:229-242](https://github.com/zhukunpenglinyutong/dsh-ccgui/blob/2307b86ccaeceb9a79bc1007ec6f836fc00e4ea6/README.md#L229-L242)

作者说明权限和自动审查边界。

<details>
<summary>查看原文（14行）</summary>

```text
- 不支持 `/compact`、fork、回滚和运行中插话；运行中发的消息会排队到这一轮结束。
- CLI 会话按 **CLI 自己的原生模式**运行，DSH 的权限预设（`/permission`）只用于 DSH 自己的模型路由，两套互不转换。插件按 CLI 维度读取并缓存它通过 ACP `category: "mode"` 报告的模式集合，option id 与名字原样保留；CLI 何时发权限请求由它自己的模式决定，插件只把请求转发给 DSH 审批卡片，不代为放行。README 开头「审批与停止」表里的 auto / 手动模式就是各 CLI 自己的模式，配置和版本不同结果也可能不同。这份集合就是输入框左侧 CLI 名字右边的「CLI 模式」按钮：选项按 CLI 报来的名字列出，选中即把该 id 原样发给 CLI，会话里的 CLI 进程已在运行时马上生效，进程还没起来时则跟着下一条消息一起发出（按钮上有标注）；CLI 一个模式都没报告时这个按钮不出现，DSH 的访问模式控件照常显示；报告了模式时访问模式控件让位给它，仍可用 `/permission` 切换。CLI 问不问由它自己的模式决定，访问模式只影响问了之后由谁来答（见[审批与停止](#审批与停止)）。
- 「EXP 自动审查」的 reviewer 请求会转给一个非 CLI 的 stateless 模型路由，不会进入 CLI 会话历史。这个路由必须在插件配置里用 `reviewProvider`（必填，不能是 CLI）和 `reviewModel`（可选，不填就用该提供方的第一个模型）指定；插件不会替你挑选，因为审查请求带着对话内容，自动挑选会把代码和费用交给你没选过的提供方。没配置时这个预设会提示去配置或改用其它预设。CLI 模型的推理等级不会带过去，审查模型按它自己的默认等级运行。这是请求路由的技术兼容，不代表 CLI 会话改用 DSH 权限预设。
- 只转发文本和你自己写的消息、定时任务；图片和 DSH 写给自己模型的提醒不会发给 CLI。
- CLI 会话不显示 tok/s、token 用量和缓存命中：ACP 每轮只给一个累计用量，换算不成 DSH 按单次请求统计的口径，显示出来会是错的。上下文用量也不准，CLI 自己管理上下文；窗口按 1000M 申报，是为了让 DSH 的压缩永远不启动。
- DSH 侧的上下文压缩对 CLI 会话不生效，包括 billion-context 这类插件的自动压缩、压缩提醒和 compress / search_context 等工具。CLI 每轮只收到新发的消息，对话历史存在 CLI 自己那边，DSH 压缩的是一份 CLI 不读的副本，压了也不会让 CLI 发给模型的上下文变小。上下文由 CLI 自己压缩（比如 Claude Code 的自动压缩）。如果想让 CLI 的模型请求经过某个代理，可以在 agent 配置的 `env` 里设置 CLI 认的地址变量，比如 Claude Code 的 `ANTHROPIC_BASE_URL`。
- 每个打开的会话占一个 CLI 进程，会话关闭或 DSH 退出时才结束。

<details>
<summary>更多限制</summary>

- `/model` 命令仍会列出所有提供方，包括 CLI。不要用它在同一会话里在 DeepSeek 和 CLI 之间切换：切到 CLI 时它没有之前的上下文，切出时压缩摘要可能失败。同一 CLI 内换模型没问题。
- 摘要、压缩等带 `purpose` 的辅助模型请求仍被拒绝（自动审查除外），不会被当成用户新输入转发给 CLI：否则会话历史会被当成指令，开启一个真的会执行操作的回合。
- 自动审查看到的是 CLI 通过 `cli_tool` 镜像上报的调用信息。reviewer 拒绝时，还会拒绝该调用悬着的 ACP 权限请求；若 CLI 是先执行再上报，拒绝无法撤销已经发生的改动。
```

</details>

#### 缺口

- 没有固定版的 CLI 权限实测和审查数据流。
  **影响**：宿主无法证明每次文件写入前都有审批。
  **进一步探讨**：先核对一个 CLI 的模式、真实申请与允许目的地。

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 何时值得采用，如何检验统一界面节省交付时间？

**研究主题**：效果与总成本、采用判断、新假设与验证

#### 完整回答

已有 CLI 登录并反复看差异的人优先考虑。Node 22 与 DSH 0.2.2-rc.1 至 0.3.0 之前为清单声明，固定补丁中既有 npx 下载也有 PATH 中现成命令。README 命令仍固定 1.0.2，当前源码为 1.0.6，文档首次启动约 100 秒属于作者个例。每轮模型费用由 CLI 的账号和模型配置控制；启用自动审查还可能使用额外服务。

先观察单一 CLI 在合成仓库做可逆任务。固定模型、代理权限、初始文件和验收标准，原终端与 DSH 各做相同任务。记录找到正确文件差异的时间、实际修改、测试结果、重开后回忆，以及停止后的子进程和文件。若界面切换少了但交付核对并未变快，或者权限、终止或上下文不可控，就关闭会话退回原终端。此次未运行对应包或假代理。

#### 证据与依据

**依据 1 · 源码核查**：[package.json:1-4](https://github.com/zhukunpenglinyutong/dsh-ccgui/blob/2307b86ccaeceb9a79bc1007ec6f836fc00e4ea6/package.json#L1-L4)

固定版本与用途。

```text
{
  "name": "dsh-ccgui",
  "version": "1.0.6",
  "description": "在 DeepSeek Harness 里直接使用 Claude Code、Kimi、Codex、PI、OMP 等 Agent CLI",
```

**依据 2 · 源码核查**：[package.json:63-86](https://github.com/zhukunpenglinyutong/dsh-ccgui/blob/2307b86ccaeceb9a79bc1007ec6f836fc00e4ea6/package.json#L63-L86)

兼容声明。

<details>
<summary>查看原文（24行）</summary>

```text
  "engines": {
    "node": ">=22",
    "dsh": ">=0.2.2-rc.1 <0.3.0"
  },
  "dsh": {
    "bundle": {
      "patch": "./cordis.patch.yml"
    },
    "client": {
      "platform": "web",
      "inject": [
        "@deepseek-ai/dsh-api-terminal-controller",
        "@deepseek-ai/dsh-client-ui-context-menu",
        "@deepseek-ai/dsh-client-ui-conversation",
        "@deepseek-ai/dsh-client-ui-layout",
        "@deepseek-ai/dsh-client-ui-model-selection",
        "@deepseek-ai/dsh-client-ui-session",
        "@deepseek-ai/dsh-client-ui-sidebar",
        "@deepseek-ai/dsh-client-ui-sidebar-right",
        "@deepseek-ai/dsh-client-ui-workspace"
      ]
    }
  },
  "dependencies": {
```

</details>

**依据 3 · 源码核查**：[cordis.patch.yml:9-36](https://github.com/zhukunpenglinyutong/dsh-ccgui/blob/2307b86ccaeceb9a79bc1007ec6f836fc00e4ea6/cordis.patch.yml#L9-L36)

默认启动两类依赖。

<details>
<summary>查看原文（28行）</summary>

```text
          - id: claude
            name: Claude Code
            command: npx
            args: [-y, '@agentclientprotocol/claude-agent-acp@0.101.0']
          - id: kimi
            name: Kimi CLI
            command: npx
            args: [-y, '@moonshot-ai/kimi-code@2.5.2', acp]
          - id: codex
            name: Codex CLI
            command: npx
            args: [-y, '@agentclientprotocol/codex-acp@2.5.0']
          - id: pi
            name: PI CLI
            command: npx
            args: [-y, 'pi-acp@0.0.34']
          - id: omp
            name: OMP CLI
            command: omp
            args: [acp]
          - id: opencode
            name: OpenCode
            command: opencode
            args: [acp]
          - id: codebuddy
            name: CodeBuddy CLI
            command: codebuddy
            args: [--acp]
```

</details>

**依据 4 · 作者声明**：[README.md:36-56](https://github.com/zhukunpenglinyutong/dsh-ccgui/blob/2307b86ccaeceb9a79bc1007ec6f836fc00e4ea6/README.md#L36-L56)

作者安装例子属旧版本。

<details>
<summary>查看原文（21行）</summary>

````text
1. 点 DSH 左侧栏的「插件」，再点右上角「添加插件」，输入 `dsh-ccgui`，点「安装」。
2. 提示“请重启 DSH 加载它”时，Cmd+Q 完全退出再打开，不要点“立即启用”，否则新旧代码混在一个进程里会启动失败。
3. 新建会话，点输入框 `+` 右边的 CLI 按钮选一个 CLI。

<details>
<summary>用命令行安装</summary>

```sh
# DSH 桌面版：先 Cmd+Q 完全退出，再用应用内置的 dsh 安装
"/Applications/DeepSeek Harness.app/Contents/Resources/runtime/cli/bin/dsh" plugin --profile desktop add dsh-ccgui@1.0.2

# DSH 命令行版（dsh web）
dsh plugin --profile web add dsh-ccgui@1.0.2
```

卸载把 `add ...` 换成 `remove dsh-ccgui`。

</details>

> [!TIP]
> 从源码安装时先 `pnpm install && pnpm run build`，再在「添加插件」里填仓库的本地路径（命令行则把 `dsh-ccgui@1.0.2` 换成仓库路径）；pnpm 的 peerDependencies 警告可以忽略。
````

</details>

**依据 5 · 作者声明**：[README.md:243-250](https://github.com/zhukunpenglinyutong/dsh-ccgui/blob/2307b86ccaeceb9a79bc1007ec6f836fc00e4ea6/README.md#L243-L250)

作者冷启动与退出边界。

```text
- 每次启动 DSH 后第一次用到某个 CLI，会短暂启动它询问模型。临时会话放在 DSH 主目录的 `ccgui/model-probe`；能删的会删掉，OMP 只支持关闭，每次会留下约 4KB 记录。
- CLI 启动的时间上限是 `startTimeoutMs`，默认 120 秒。Claude Code 的适配器连同依赖约 400MB，实测第一次启动约 100 秒，网速慢时要先调大。
- CodeBuddy CLI 要先登录或配好 API Key，否则提示 `Authentication required`。
- Kimi CLI 通过 `npx` 拉取 `@moonshot-ai/kimi-code`，需要 Node.js 22.19 或更高版本；要先在终端运行 `npx @moonshot-ai/kimi-code@2.5.2`（或已安装的 `kimi`），在里面用 `/login` 登录。
- “默认”后面的模型名按用户级配置询问得到，项目配置（比如 `opencode.json`）指定了别的模型时名字可能对不上，但实际仍按 CLI 的设置走。
- Codex 按停止后已启动的命令留在后台，DSH 退出时才清理，ACP 没有提供停止它们的办法。Claude Code 会把预计超过 10 分钟的命令放到后台，同样如此；它也拒绝单独的 `sleep`。
- 失败那一轮的消息不会自动补发（见[工作原理](#工作原理)），需要重新发送。
- CLI 的错误原文会显示并进入会话日志，可能带路径等信息。
```

**依据 6 · 源码核查**：[tests/plugin-review-route.test.ts:38-83](https://github.com/zhukunpenglinyutong/dsh-ccgui/blob/2307b86ccaeceb9a79bc1007ec6f836fc00e4ea6/tests/plugin-review-route.test.ts#L38-L83)

随仓代码验证明确的审查路由。

<details>
<summary>查看原文（46行）</summary>

```text
  it('forwards the reviewer to the configured route with its request intact', async () => {
    const h = harness()
    h.review.providers = ['cli-fake', 'deepseek']
    await start(h, { reviewProvider: 'deepseek', reviewModel: 'deepseek-chat' })
    const options = request({
      purpose: 'auto-review',
      system: 'REVIEW_POLICY',
      temperature: 0,
      messages: [user('m1', 'history')],
    })
    await expect(collect(onlyAdapter(h).stream(options))).resolves.toEqual([REVIEW_FINISH])
    expect(h.review.requests).toHaveLength(1)
    expect(h.review.requests[0]).toMatchObject({
      provider: 'deepseek',
      model: 'deepseek-chat',
      system: 'REVIEW_POLICY',
      temperature: 0,
      purpose: 'auto-review',
    })
    expect(h.subprocess.spawned).toEqual([])
  })

  // The review carries the conversation. Sending it to whichever provider happens to be
  // listed first would hand the user's code to a vendor, and a bill, they never chose.
  it('picks no reviewer on its own, even when another provider is there', async () => {
    const h = harness()
    h.review.providers = ['cli-fake', 'deepseek']
    h.review.models = { deepseek: ['deepseek-chat'] }
    await start(h)
    await expect(collect(onlyAdapter(h).stream(request({ purpose: 'auto-review' })))).rejects.toMatchObject({
      code: 'UNSUPPORTED_OPTION',
      message: /reviewProvider/,
    })
    expect(h.review.requests).toEqual([])
    expect(h.subprocess.spawned).toEqual([])
  })

  it("uses the configured provider's first model when no model is set", async () => {
    const h = harness()
    h.review.models = { deepseek: ['deepseek-chat', 'deepseek-reasoner'] }
    await start(h, { reviewProvider: 'deepseek' })
    await collect(onlyAdapter(h).stream(request({ purpose: 'auto-review' })))
    expect(h.review.requests[0]).toMatchObject({ provider: 'deepseek', model: 'deepseek-chat' })
  })

  // A CLI route would hand the review straight back to this adapter, which would hand it
```

</details>

#### 缺口

- 未有固定版本同任务的实际耗时、账单和恢复。
  **影响**：可以观察，无法确认持续价值。
  **进一步探讨**：用一个配置明确的 CLI 对照不同界面，核查任务和进程。

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)
