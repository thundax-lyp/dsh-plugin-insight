# dshline

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

源码版本：[4bf8a20](https://github.com/riesbri/dshline/tree/4bf8a200718ee43b1f186dabe292c6fe9452b6c6/packages/dshline)

<!-- BEGIN META -->
[![GitHub ★ 27](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=27&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/riesbri/dshline) [![npm 30d 1,971](https://img.shields.io/static/v1?label=npm+30d&message=1%2C971&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@dshline/dshline) [![最新发布 2026-10-14](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-10-14&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@dshline/dshline)
<!-- END META -->

> **功能**：为 DeepSeek Harness 提供交互终端、会话选择及恢复入口。

> **亮点**：[Q01](#research-q01) 启动行发布终端启动参数，运行器注入 Host 会话和终端槽并驱动附件。 相对独立终端中的原生 DSH 命令或浏览器会话列表。，可以在宿主任务中集中完成入口选择和结果复核。

> **主要限制**：[Q02](#research-q02) 未覆盖宿主关闭后的实际退出状态和异常恢复。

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
  - [Q01 · 如何确认包既是真实宿主组件，又有独立 CLI 外壳？](#detail-section-11)
  - [Q02 · 管道、初始化错误和取消恢复会怎样处理？](#detail-section-12)
  - [Q03 · 依赖和使用成本怎样核对？](#detail-section-13)
  - [Q04 · 什么小任务可以证伪终端会话入口的价值？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：键盘工作流用户从一个终端窗口查找并继续现有 DSH 会话。

独立终端中的原生 DSH 命令或浏览器会话列表。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| dshline 入口 | 键盘工作流用户从一个终端窗口查找并继续现有 DSH 会话。 | 只用已获授权的可丢弃会话，对照工作目录和会话 ID；无终端或恢复归属不明时改用现有 DSH 入口。 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| 固定宿主与对应入口服务 | 是 | 挂载和验证本次操作 | 接线降级或者无法打开，先回原生入口 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 1 | 用户准备隔离样本并核对固定入口 | 能回查宿主、目标和原始材料 |
| 2 | 对照原生路径 | 出现错归属立即停止并保留原件 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次 | 未测 | 检查宿主与隔离配置 | 发布产物和环境须另验 |
| 持续 | 未测 | 回查会话、目标或结果 | 缺真实任务记录 |
| 失败恢复 | 未测 | 退回原路径并核对状态 | 退出成本未量化 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 同会话操作 | 启动行发布终端启动参数，运行器注入 Host 会话和终端槽并驱动附件。 | 是否减少真实人工耗时 |

> **思考**：[Q02](#research-q02) 未覆盖宿主关闭后的实际退出状态和异常恢复。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01) 启动行发布终端启动参数，运行器注入 Host 会话和终端槽并驱动附件。 相对独立终端中的原生 DSH 命令或浏览器会话列表。，可以在宿主任务中集中完成入口选择和结果复核。

[Q02](#research-q02) 动作开始时检查标准输入和输出都为终端，否则退出，不发布启动状态；帮助等不进入该动作。运行器在会话挂接前执行初始化检查，阻断时不附加 Agent。没有选择项时退出循环，源码不把取消恢复解释为创建新会话。仍须独立检查真正的宿主退出和日志状态。

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q02](#research-q02) 未覆盖宿主关闭后的实际退出状态和异常恢复。

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q04](#research-q04) 只用已获授权的可丢弃会话，对照工作目录和会话 ID；无终端或恢复归属不明时改用现有 DSH 入口。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

已核查固定版本的入口和状态。运行结果、适用性及业务收益未验证。

- 已检查：作者 README、包清单、源码路径 packages/dshline/cordis.patch.yml、packages/dshline/src/index.ts、packages/dshline/src/startup.ts 及固定范围 inventory；组件：packages/dshline。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定提交 4bf8a200718ee43b1f186dabe292c6fe9452b6c6 的公开源码和作者材料。
- 下一步：未运行目标插件、宿主或外部服务。没有同模型、同终端版本对照。

**分析版本**

- **仓库**：[riesbri/dshline](https://github.com/riesbri/dshline)
- **版本号**：0.26.1（[固定提交 4bf8a20](https://github.com/riesbri/dshline/tree/4bf8a200718ee43b1f186dabe292c6fe9452b6c6)）
- **版本日期**：2026-11-20（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q04](#research-q04) 准备两条已知会话及不同目录，从浏览器和 dshline 分别恢复一条并取消另一条，比较命中 ID、实际目录、人工步骤和退出状态。假设将恢复意图、目标 cwd 和取消结果并列能减少误开。若仍打开错误会话或恢复费用超过原路径，就保留原有浏览器或 CLI。

未运行目标插件、宿主或外部服务。没有同模型、同终端版本对照。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .mjs | source | 1 | 1215 | 552 | 612 | — |
| .md | source | 2 | 2149 | — | — | 25616 |
| .ts | source | 152 | 54124 | 27057 | 24665 | — |
| .ts | test | 208 | 85199 | 64618 | 14220 | — |

</details>

**活跃度**

[![Issue 未关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/riesbri/dshline/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=0&color=737b86&logo=github)](https://github.com/riesbri/dshline/issues?q=is%3Aissue+created%3A2026-11-01T06%3A13%3A18.235Z..2026-12-01T06%3A13%3A18.235Z) [![近30天关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/riesbri/dshline/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-01T06%3A13%3A18.235Z..2026-12-01T06%3A13%3A18.235Z)



统计日期：2026-12-01。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：判断键盘工作流用户从一个终端窗口查找并继续现有 DSH 会话时，固定版本是否提供可核查的入口、结果和退出。

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 如何确认包既是真实宿主组件，又有独立 CLI 外壳？

**研究主题**：场景与需求、功能与机制、贡献与相对优势

#### 完整回答

固定补丁按顺序插入启动行和终端运行器，启动组件把 cwd、恢复意图和首个任务发布给运行器，运行器注册终端槽并启动界面。增量是宿主会话上的键盘交互面。CLI 提供入口，但是否真正得到会话、模型路由和终端状态取决于 Host 实际装配。

#### 证据与依据

**依据 1 · 源码核查**：[packages/dshline/cordis.patch.yml:1-11](https://github.com/riesbri/dshline/blob/4bf8a200718ee43b1f186dabe292c6fe9452b6c6/packages/dshline/cordis.patch.yml#L1-L11)

启动和运行器分别实际装载。

<details>
<summary>查看原文（11行）</summary>

```text
# The layer a profile listing this bundle applies over dsh-base.
#
# Two rows, in dependency order: the startup row parses this bundle's flags and
# publishes `tuiStartup` — only on an interactive launch, so a piped run leaves
# the runner unmounted — and the runner row owns the terminal.
- insert:
    - id: dshline-startup
      name: '@dshline/dshline/startup'

    - id: dshline
      name: '@dshline/dshline'
```

</details>

**依据 2 · 源码核查**：[packages/dshline/src/index.ts:175-203](https://github.com/riesbri/dshline/blob/4bf8a200718ee43b1f186dabe292c6fe9452b6c6/packages/dshline/src/index.ts#L175-L203)

运行器挂终端槽，失败请求非零退出。

<details>
<summary>查看原文（29行）</summary>

```text
export function apply(ctx: Context, config?: Config): void {
  // Parsed once, at mount: a malformed price must be reported as a missing price
  // rather than re-examined on every frame the status line draws.
  const pricing = pricingFrom(config?.pricing)
  const peakHours = parsePeakWindows(config?.peakHoursUtc)
  // Registered on the plugin context, so the namespace lives as long as this
  // row does. Harness owns the layering and the validation from here.
  // The row is addressed by id, so the settings service reaches these three
  // keys on its own; this is the base layer it layers a stored value over. The
  // references are read through `.get()` on every access rather than captured
  // once, which is what makes a stored `/theme` change the live value instead of
  // only the next launch's.
  const settings = installDshlineSettings(ctx, {
    theme: config?.theme,
    busyEnter: config?.busyEnter,
    attentionBell: config?.attentionBell,
  })
  ctx.plugin(TuiSlots)
  ctx.inject(['tuiSlots'], hostCtx => {
    // A rejected boot must be reported and exit non-zero. Discarding it would
    // leave the process alive holding a terminal it never painted, which is the
    // same silent-idle failure the non-TTY guard exists to prevent.
    run(hostCtx, pricing, peakHours, settings).catch((error: unknown) => {
      const message = error instanceof Error ? error.message : String(error)
      // Carriage return included: raw mode may already be on, where a bare
      // newline leaves the next line indented to the cursor column.
      process.stderr.write(`dshline: ${escapeControls(message)}\r\n`)
      hostCtx.get('appExit')?.(1)
    })
```

</details>

#### 缺口

- 未安装发布包，不确认实际版本解析。
  **影响**：采用范围须保留该验证缺口。
  **进一步探讨**：在专用 profile 核对挂载行与带标记的既有会话。

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 管道、初始化错误和取消恢复会怎样处理？

**研究主题**：功能与机制、缺陷与关键质疑、工程质量与复用

#### 完整回答

动作开始时检查标准输入和输出都为终端，否则退出，不发布启动状态；帮助等不进入该动作。运行器在会话挂接前执行初始化检查，阻断时不附加 Agent。没有选择项时退出循环，源码不把取消恢复解释为创建新会话。仍须独立检查真正的宿主退出和日志状态。

#### 证据与依据

**依据 1 · 源码核查**：[packages/dshline/src/startup.ts:62-89](https://github.com/riesbri/dshline/blob/4bf8a200718ee43b1f186dabe292c6fe9452b6c6/packages/dshline/src/startup.ts#L62-L89)

终端门槛与参数发布。

<details>
<summary>查看原文（28行）</summary>

```text
export function apply(ctx: Context): void {
  const exit = ctx.get('appExit')
  if (exit === undefined) {
    throw new Error('dshline: the launcher must provide ctx.appExit before the tree mounts')
  }
  const program = new Command()
    .name('dsh --profile dshline')
    .description('An interactive terminal session for DeepSeek Harness.')
    .option('-C, --cwd <path>', 'workspace root for the session', process.cwd())
    .option('-r, --resume [session]', 'reopen a past session, or pick one when given no id')
    .argument('[task...]', 'a first task to submit on open')
    .action((task: string[], options: { cwd: string; resume?: string | true }) => {
      // The terminal check belongs in the action, not before parsing: `--help`
      // and `--version` must answer from a pipe or a script, and commander runs
      // no action for either. Rejecting before publishing is also what
      // `parseCmdline` requires of an action.
      if (!isInteractive({ input: process.stdin, output: process.stdout })) {
        process.stderr.write('dshline: needs a terminal on stdin and stdout; for a piped or scripted run use --profile headless\n')
        exit(1)
        return
      }
      ctx.plugin(TuiStartup, {
        cwd: options.cwd,
        task: task.length > 0 ? task.join(' ') : undefined,
        resume: options.resume,
      })
    })
  parseCmdline(ctx, program)
```

</details>

**依据 2 · 源码核查**：[packages/dshline/src/index.ts:230-247](https://github.com/riesbri/dshline/blob/4bf8a200718ee43b1f186dabe292c6fe9452b6c6/packages/dshline/src/index.ts#L230-L247)

初始化阻断先于会话挂载。

<details>
<summary>查看原文（18行）</summary>

```text
): Promise<void> {
  const w = await createWindow(ctx, { pricing, peakHours, version: VERSION, settings })
  // Before the first target, and before any session exists: a window whose
  // Harness registers no provider route cannot send a turn, so the useful
  // thing to open is the flow that fixes that rather than a composer that
  // will fail on submission. It returns immediately when a route is
  // registered, which is every ordinary launch.
  //
  // A confirmed Harness generation mismatch stops the launch here. The window
  // is open and the report is in scrollback, but `runSetup` has refused to
  // continue, so no Agent is attached and none of the generation-specific
  // calls in `attachment.ts` is ever reached. `ctrl-d` remains the way out.
  if (await offerSetup(w) === 'blocked') return
  await runWindowSessions(w)
}

/**
 * Drive session choices in an established window without turning cancellation into creation.
```

</details>

**依据 3 · 源码核查**：[packages/dshline/src/index.ts:275-283](https://github.com/riesbri/dshline/blob/4bf8a200718ee43b1f186dabe292c6fe9452b6c6/packages/dshline/src/index.ts#L275-L283)

未选会话退出，不自动新建。

```text
      },
      ask: () => chooseTarget(w),
    }, target)
    if (outcome === undefined) break
    target = await attachSession(w, outcome)
  }
  // No attachment exists here. Cancellation answers only the resume request,
  // never the different question of whether to create a new Session.
  w.requestExit()
```

#### 缺口

- 未覆盖宿主关闭后的实际退出状态和异常恢复。
  **影响**：采用范围须保留该验证缺口。
  **进一步探讨**：在可弃配置比较正常、取消和无终端的退出记录。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 依赖和使用成本怎样核对？

**研究主题**：依赖、兼容与流程、效果与总成本、缺陷与关键质疑

#### 完整回答

固定 package 要求 Node 24.9.0 以上；运行器依赖启动参数、Agents、用户问题、命令、模型和工具服务。缺实际 provider 时初始化有专门处理。首次需固定 profile、模型授权和真实终端；持续需核对 cwd、会话和宿主升级；没有工时、金额或回退耗时对照。

#### 证据与依据

**依据 1 · 源码核查**：[packages/dshline/src/index.ts:59-70](https://github.com/riesbri/dshline/blob/4bf8a200718ee43b1f186dabe292c6fe9452b6c6/packages/dshline/src/index.ts#L59-L70)

固定运行器依赖声明。

<details>
<summary>查看原文（12行）</summary>

```text

/**
 * The runner needs the invocation, the agent registry, the interaction seams,
 * and the model registry. `tuiStartup` is published only on an interactive
 * launch, so a piped run leaves this row unmounted.
 */
export const inject = ['tuiStartup', 'agents', 'userQuestions', 'commands', 'llm', 'tools']

/** Experimental pre-1.0 slot vocabulary; no stable dshline plugin SDK exists yet. */
export type { TuiOverlay, TuiSlotName, TuiSlotView } from './slots.ts'
/** Experimental pre-1.0 live-region registry; see {@link TuiOverlay}. */
export { TuiSlots } from './slots.ts'
```

</details>

**依据 2 · 源码核查**：[packages/dshline/src/index.ts:230-247](https://github.com/riesbri/dshline/blob/4bf8a200718ee43b1f186dabe292c6fe9452b6c6/packages/dshline/src/index.ts#L230-L247)

先处理模型路由和 Host 代际。

<details>
<summary>查看原文（18行）</summary>

```text
): Promise<void> {
  const w = await createWindow(ctx, { pricing, peakHours, version: VERSION, settings })
  // Before the first target, and before any session exists: a window whose
  // Harness registers no provider route cannot send a turn, so the useful
  // thing to open is the flow that fixes that rather than a composer that
  // will fail on submission. It returns immediately when a route is
  // registered, which is every ordinary launch.
  //
  // A confirmed Harness generation mismatch stops the launch here. The window
  // is open and the report is in scrollback, but `runSetup` has refused to
  // continue, so no Agent is attached and none of the generation-specific
  // calls in `attachment.ts` is ever reached. `ctrl-d` remains the way out.
  if (await offerSetup(w) === 'blocked') return
  await runWindowSessions(w)
}

/**
 * Drive session choices in an established window without turning cancellation into creation.
```

</details>

#### 缺口

- 真实模型授权、终端平台和资源消耗未知。
  **影响**：采用范围须保留该验证缺口。
  **进一步探讨**：只在独立终端及公开样本核对实际 provider，保留可回到的原会话。

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 什么小任务可以证伪终端会话入口的价值？

**研究主题**：新假设与验证、采用判断、效果与总成本

#### 完整回答

准备两条已知会话及不同目录，从浏览器和 dshline 分别恢复一条并取消另一条，比较命中 ID、实际目录、人工步骤和退出状态。假设将恢复意图、目标 cwd 和取消结果并列能减少误开。若仍打开错误会话或恢复费用超过原路径，就保留原有浏览器或 CLI。

#### 证据与依据

**依据 1 · 源码核查**：[packages/dshline/src/startup.ts:67-89](https://github.com/riesbri/dshline/blob/4bf8a200718ee43b1f186dabe292c6fe9452b6c6/packages/dshline/src/startup.ts#L67-L89)

目录、恢复对象与首个任务均可区分。

<details>
<summary>查看原文（23行）</summary>

```text
  const program = new Command()
    .name('dsh --profile dshline')
    .description('An interactive terminal session for DeepSeek Harness.')
    .option('-C, --cwd <path>', 'workspace root for the session', process.cwd())
    .option('-r, --resume [session]', 'reopen a past session, or pick one when given no id')
    .argument('[task...]', 'a first task to submit on open')
    .action((task: string[], options: { cwd: string; resume?: string | true }) => {
      // The terminal check belongs in the action, not before parsing: `--help`
      // and `--version` must answer from a pipe or a script, and commander runs
      // no action for either. Rejecting before publishing is also what
      // `parseCmdline` requires of an action.
      if (!isInteractive({ input: process.stdin, output: process.stdout })) {
        process.stderr.write('dshline: needs a terminal on stdin and stdout; for a piped or scripted run use --profile headless\n')
        exit(1)
        return
      }
      ctx.plugin(TuiStartup, {
        cwd: options.cwd,
        task: task.length > 0 ? task.join(' ') : undefined,
        resume: options.resume,
      })
    })
  parseCmdline(ctx, program)
```

</details>

**依据 2 · 源码核查**：[packages/dshline/src/index.ts:275-283](https://github.com/riesbri/dshline/blob/4bf8a200718ee43b1f186dabe292c6fe9452b6c6/packages/dshline/src/index.ts#L275-L283)

取消不转为新建。

```text
      },
      ask: () => chooseTarget(w),
    }, target)
    if (outcome === undefined) break
    target = await attachSession(w, outcome)
  }
  // No attachment exists here. Cancellation answers only the resume request,
  // never the different question of whether to create a new Session.
  w.requestExit()
```

#### 缺口

- 没有同模型、同终端版本对照。
  **影响**：采用范围须保留该验证缺口。
  **进一步探讨**：对照正确恢复、取消和模型缺失三个样本。

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)
