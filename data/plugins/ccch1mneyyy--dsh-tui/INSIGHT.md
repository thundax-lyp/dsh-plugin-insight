# dsh-TUI

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

源码版本：[b4dfb57](https://github.com/ccch1mneyyy/dsh-TUI/tree/b4dfb575f5109eb8238c439ddda44a3c4a25dc92)

<!-- BEGIN META -->
[![GitHub ★ 8,757](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=8%2C757&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/ccch1mneyyy/dsh-TUI) [![npm 30d 76,076](https://img.shields.io/static/v1?label=npm+30d&message=76%2C076&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@deepseek-harness-tui/dsh-tui) [![最新发布 2026-11-19](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-19&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@deepseek-harness-tui/dsh-tui)
<!-- END META -->

> **功能**：DeepSeek Harness 的终端客户端，支持会话、工具活动、交付文件和预设管理。

> **亮点**：终端直接使用工具报告的产物路径，并在已有入口上复用屏幕。[Q01](#research-q01) 新版以真实预设列表判定兼容回退，并将通知延后到成功挂载和可见界面之后。[Q03](#research-q03)

> **主要限制**：重启的首帧不能说明会话和文件已经恢复。已开展工作的会话也可能只更新未来默认，仍须核对实际加载的预设和工具。[Q02](#research-q02) [Q03](#research-q03)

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
  - [Q01 · 同一终端怎样呈现会话和实际产物？](#detail-section-11)
  - [Q02 · 重启是否保留原屏幕与会话？](#detail-section-12)
  - [Q03 · liangshen 弃用后，当前及后续会话怎样解析？](#detail-section-13)
  - [Q04 · 首次启动写入与可退出条件是什么？](#detail-section-14)
  - [Q05 · 是否值得扩大使用，怎样检验恢复与交付？](#detail-section-15)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：经常留在终端的开发者可在同一会话核对产物并尝试恢复被中断的工作。[Q01](#research-q01)

原入口可从终端或 Web 处理同一任务，再手工打开产物。TUI 将终端内的会话和持久结果路径并列，实际用户时间仍需比较。[Q01](#research-q01)

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 终端会话 | 在终端继续 DSH 任务 | 对应正确宿主及工作区 |
| 查看交付文件 | 直接从工具回执找到结果 | 路径需验证可读和内容 |
| 重启交接 | 尝试恢复屏幕和实际会话 | 系统与内核影响进程路径 |
| 预设切换 | 更新会话或未来默认 | 已工作会话可能保持原设定 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| DSH 和 dsh-base 组合 | 宿主模式需要 | 终端事件和服务接线 | 无法启动对应通道 |
| 终端与支持的运行时 | 需要 | 输入、渲染、进程交接 | 走兼容分支或拒绝启动 |
| 预设 roster | 相应任务需要 | 加载工具及配置 | 提示缺失或以空预设降级 |
| 模型凭据和工作区 | 任务需要 | 实际执行与交付 | 验收不能完成 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 准备环境 | 开发者用隔离配置准备宿主和终端 | 回读实际运行版本 |
| 完成任务 | 用户生成并打开一个文件 | 核对路径和内容 |
| 验证恢复 | 用户从同一会话重启 | 确认目录、预设和实际输出 |
| 退出 | 回到原会话入口 | 保留已交付文件及原 profile |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次使用 | 宿主及依赖安装成本未知 | 从隔离 home 启动、确认版本 | 可能写 profile |
| 持续使用 | 模型、终端及存储量未知 | 核实际运行预设 | 尚无任务节省数据 |
| 失败恢复 | 可能重新建 profile | 找原会话与交付路径 | 不同系统有不同进程分支 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 交付路径 | 读取完成结果中的绝对路径 | 内容与访问权限 |
| 进程恢复 | 有原地替换与监督交接分支 | 实际工作会话恢复 |
| 预设迁移 | 精确命中与受控回退 | 旧预设和新的工具组合是否等价 |

> **思考**：重启的首帧不能说明会话和文件已经恢复。已开展工作的会话也可能只更新未来默认，仍须核对实际加载的预设和工具。[Q02](#research-q02) [Q03](#research-q03)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：终端直接使用工具报告的产物路径，并在已有入口上复用屏幕。[Q01](#research-q01) 新版以真实预设列表判定兼容回退，并将通知延后到成功挂载和可见界面之后。[Q03](#research-q03)

当前运行与未来偏好分别更新，避免把已锁会话的提示解释成重新装配。屏幕接管和首帧回执保留独立的重启检查点。[Q02](#research-q02) [Q03](#research-q03)

<a id="detail-section-5"></a>

### 1.4 主要限制

重启的首帧不能说明会话和文件已经恢复。已开展工作的会话也可能只更新未来默认，仍须核对实际加载的预设和工具。[Q02](#research-q02) [Q03](#research-q03)

<a id="detail-section-6"></a>

### 1.5 使用建议

只在隔离配置中选一条真实终端交付任务，记录终端回跳前后实际预设、工作区及文件。若文件打不开或落到不同会话，切回原入口。[Q02](#research-q02) [Q03](#research-q03) [Q05](#research-q05)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

静态证据确认终端、进程交接和预设迁移机制。业务收益和真实平台恢复等待对照。

- 已检查：作者 README、包清单、源码路径 README.md、package.json、cordis.patch.yml、src/dsh-adapter/index.ts、src/dsh-adapter/backend/translate.ts、src/update.ts、src/preset-deprecation.ts、src/dsh-adapter/preset-resolution.ts、src/dsh-adapter/presets.ts、src/screens/Chat.tsx、src/dsh-adapter/channel/model-actions.ts、bin/dsh-tui.js 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定源码检查 DSH 终端接线、结果路径、恢复和预设迁移。未执行真实终端或插件安装。
- 下一步：对照同一会话的目标文件、工作区、实用预设，记录重启和回退的真实结果。

**分析版本**

- **仓库**：[ccch1mneyyy/dsh-TUI](https://github.com/ccch1mneyyy/dsh-TUI)
- **版本号**：0.20.2（[固定提交 b4dfb57](https://github.com/ccch1mneyyy/dsh-TUI/tree/b4dfb575f5109eb8238c439ddda44a3c4a25dc92)）
- **版本日期**：2026-12-06（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

待验证将未来默认和当前运行预设并列能减少重启后的误判。按 [Q05](#research-q05) 对照错归属、时间与合格任务，若无改善则保留原入口。

对照同一会话的目标文件、工作区、实用预设，记录重启和回退的真实结果。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 136 | 32287 | — | — | 481582 |
| .mjs | source | 240 | 59233 | 46654 | 9710 | — |
| .js | source | 5 | 2387 | 1774 | 523 | — |
| .mjs | test | 6 | 1293 | 1183 | 26 | — |
| .mjs | example | 3 | 252 | 194 | 46 | — |
| .cjs | source | 5 | 482 | 329 | 131 | — |
| .ts | source | 1891 | 261583 | 181644 | 65477 | — |
| .tsx | source | 478 | 180877 | 141824 | 32066 | — |
| .ts | example | 4 | 753 | 558 | 143 | — |
| .js | example | 1 | 66 | 21 | 40 | — |
| .md | example | 1 | 39 | — | — | 383 |
| .mts | source | 2 | 168 | 120 | 39 | — |
| .ts | test | 5 | 291 | 172 | 102 | — |
| .js | test | 5 | 676 | 577 | 63 | — |

</details>

**活跃度**

[![Issue 未关闭 71](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=71&color=737b86&logo=github)](https://github.com/ccch1mneyyy/dsh-TUI/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 76](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=76&color=737b86&logo=github)](https://github.com/ccch1mneyyy/dsh-TUI/issues?q=is%3Aissue+created%3A2026-11-07T02%3A09%3A08.030Z..2026-12-07T02%3A09%3A08.030Z) [![近30天关闭 111](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=111&color=737b86&logo=github)](https://github.com/ccch1mneyyy/dsh-TUI/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-07T02%3A09%3A08.030Z..2026-12-07T02%3A09%3A08.030Z)



统计日期：2026-12-07。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：以终端为主的 DSH 用户能否在同一终端检查交付文件，并在重启及预设迁移之后确认会话和实际工具组合？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 同一终端怎样呈现会话和实际产物？

**研究主题**：场景与需求、功能与机制、贡献与相对优势

#### 完整回答

适合从终端持续做代码与文档任务、希望不离开会话即可交接文件的用户。根包的 DSH 补丁把 TUI 作为 dsh-base 的面层。包入口检查本进程是否已有入口创建好的终端屏幕，有则将宿主会话附接而不重复渲染；否则等待 Loader 后开子作用域。结果适配器解析已完成的 present 结果，只有每行符合既有产物格式才提取列表路径，它依赖工具已按当时工作目录解析结果。交付路径和会话在同一屏能减少手工切窗口，但相对直接看终端文本增加了对呈现协议和宿主接线的要求。路径存在、可读及内容符合任务仍需单独验收。

#### 证据与依据

**依据 1 · 源码核查**：[package.json:42-52](https://github.com/ccch1mneyyy/dsh-TUI/blob/b4dfb575f5109eb8238c439ddda44a3c4a25dc92/package.json#L42-L52)

根模块与独立入口

<details>
<summary>查看原文（11行）</summary>

```text
  "bin": {
    "dsh-tui": "./bin/dsh-tui.js",
    "dst": "./bin/dsh-tui.js"
  },
  "main": "lib/types/index.js",
  "types": "lib/types/index.d.ts",
  "exports": {
    ".": {
      "types": "./lib/types/index.d.ts",
      "import": "./lib/types/index.js"
    },
```

</details>

**依据 2 · 源码核查**：[cordis.patch.yml:411-422](https://github.com/ccch1mneyyy/dsh-TUI/blob/b4dfb575f5109eb8238c439ddda44a3c4a25dc92/cordis.patch.yml#L411-L422)

宿主中实际挂载终端入口及服务

<details>
<summary>查看原文（12行）</summary>

```text
    - id: dsh-tui
      name: '@deepseek-harness-tui/dsh-tui'
      # The entry-level dependency augments the plugin's `agents` inject and
      # prevents startup Session creation from racing WorkspaceRegistry init.
      inject: [workspaceRegistry, agents, tuiWorkspaces, tuiScenes, tuiPanels, tuiDialogs, tuiStatus, tuiShortcuts, tuiRenderers, tuiThemes]
      # `tuiWorkspaces`/`tuiScenes` (and the dsh-tui-extensions services,
      # including `tuiThemes`)
      # live in the entry-level inject ONLY as an ordering (and reload-rebind)
      # guarantee alongside their service rows
      # above — they are deliberately absent from the plugin's code-level
      # inject (issue #183): the dsh CLI may read this patch from an older
      # copy of the package than the plugin module it loads, and a hard
```

</details>

**依据 3 · 源码核查**：[src/dsh-adapter/index.ts:497-527](https://github.com/ccch1mneyyy/dsh-TUI/blob/b4dfb575f5109eb8238c439ddda44a3c4a25dc92/src/dsh-adapter/index.ts#L497-L527)

附接现有窗口或等待加载后启动

<details>
<summary>查看原文（31行）</summary>

```text
export async function apply(ctx: Context, config: RuntimeConfig<Config>): Promise<void> {
  // The entry already mounted the screen in this process (./entry-slot.ts):
  // the row only runs the DSH side and hands the session to that screen.
  const entrySlot = peekEntrySlot()
  if (entrySlot !== undefined) {
    entrySlot.rowSeen = true
    attachToEntry(ctx, config)
    return
  }
  // Upstream drift is NO LONGER spammed to stderr here: per-package
  // console.warn lines interleave with the TUI frame redraw and arrive
  // garbled (typewriter animation repaints over them). The merged,
  // natural-language notice now renders in the logo header under the
  // startup tip (LogoV2 ← upstreamDriftSummary); CI keeps the hard gate
  // via scripts/verify-upstream-contract.ts.
  const { apply: tuiApply, handleStartupError } = await import('./plugin.js')
  let disposed = false
  ctx.effect(() => () => { disposed = true })
  // Registry diagnostics can await the whole Loader. Do not make this Host
  // row await the runtime in return. Let Host providers settle before starting
  // a Cordis-owned child; the original row still owns volatile Config.
  const loader = ctx.get('loader') as { await(): Promise<unknown> } | undefined
  void (loader?.await() ?? ctx.fiber.await()).then(() => {
    if (disposed) return
    return ctx.plugin({
      name: 'dsh-tui-runtime',
      apply: (runtimeCtx: Context) => tuiApply(runtimeCtx, config, ctx),
    })
  }).catch(error => {
    if (!disposed) handleStartupError(ctx, error)
  })
```

</details>

**依据 4 · 源码核查**：[src/dsh-adapter/backend/translate.ts:237-254](https://github.com/ccch1mneyyy/dsh-TUI/blob/b4dfb575f5109eb8238c439ddda44a3c4a25dc92/src/dsh-adapter/backend/translate.ts#L237-L254)

从已完成工具结果提取产物路径

<details>
<summary>查看原文（18行）</summary>

```text
/**
 * Absolute paths from a settled `present` result. The tool renders one
 * `Presented <path>` line per declared file (in call order), with the path it
 * resolved against the session working directory. The result content is the
 * durable source; `meta.cwd` is not emitted by the upstream tool.
 */
function presentedPathsOf(message: Parameters<typeof toolResultPayload>[0]): readonly string[] | undefined {
  const lines = toolResultPayload(message).content
    .map(item => item.type === 'text' ? item.text ?? '' : '')
    .join('\n')
    .split('\n')
    .filter(line => line !== '')
  if (lines.length === 0 || !lines.every(line => line.startsWith('Presented '))) return undefined
  return lines.map(line => line.slice('Presented '.length))
}

/** Create one translator; it serves exactly one session's event stream. */
export function createDshTranslator(deps: DshTranslatorDeps) {
```

</details>

#### 缺口

- 未实测多工作区及会话恢复后文件权限和位置。
  **影响**：渲染路径不等于产物可交付。
  **进一步探讨**：同一任务通过原入口与 TUI 打开文件并核对实际内容。

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 重启是否保留原屏幕与会话？

**研究主题**：功能与机制、工程质量与复用、缺陷与关键质疑

#### 完整回答

适合平台和运行时支持时，且本次不是切内核，重启优先在验证目标入口后原地替换同一进程，先刷用量并释放输入。Windows、切内核或前置检查不通过走新的进程和终端监督路径；该路径可以区分接管屏幕和首帧刷出。原地替换可减少旧 Node 进程继续占用终端，但也失去旧父进程继续输出失败状态的机会，目标检查之后仍可能变化。已经挂入 Loader 的终端入口有销毁标识，避免卸载后迟到的任务重新挂屏。成功条件应覆盖原会话和工作目录，不能用相同 PID 或首帧作为业务恢复判据。

#### 证据与依据

**依据 1 · 源码核查**：[src/update.ts:4629-4654](https://github.com/ccch1mneyyy/dsh-TUI/blob/b4dfb575f5109eb8238c439ddda44a3c4a25dc92/src/update.ts#L4629-L4654)

平台、内核和目标检查决定原地替换或回退

<details>
<summary>查看原文（26行）</summary>

```text
  }
  const childEnv = restartChildEnv(process.env, sessionId, kind, options)
  // Keep the same PID/foreground job instead of retaining another full Node
  // runtime on each /restart or /update. Kernel switches still need a parent
  // for their outcome notices and fullscreen ACK pipe. Other runtimes (and
  // Windows) may not expose execve; an unusable target, an unsupported
  // implementation or a validation error keeps the console-safe spawn fallback.
  if (options.backend === undefined && process.platform !== 'win32' && typeof process.execve === 'function') {
    // Node aborts on a native execve failure, so only a preflighted target may
    // be attempted; a path that disappears after the check can still abort.
    if (!restartExecTargetRunnable()) {
      logRestartEvent(`${tag}: execve target unavailable, falling back to spawn`, { path: process.execPath })
    } else {
      const env = Object.fromEntries(Object.entries(childEnv).filter((entry): entry is [string, string] => entry[1] !== undefined))
      detachHandoffStdin()
      // execve skips the JS exit hook; persist the usage tail before replacing.
      flushUsageStats()
      logRestartEvent(`${tag}: replacing current process`, { pid: process.pid })
      try {
        process.execve(process.execPath, [process.execPath, ...argv], env)
      } catch (error) {
        // Only argument validation and implementations that throw reach this
        // catch; the native call aborts in the Node versions we support.
        logRestartEvent(`${tag}: execve threw, falling back to spawn`, { message: error instanceof Error ? error.message : String(error) })
      }
    }
```

</details>

**依据 2 · 源码核查**：[src/update.ts:4690-4709](https://github.com/ccch1mneyyy/dsh-TUI/blob/b4dfb575f5109eb8238c439ddda44a3c4a25dc92/src/update.ts#L4690-L4709)

监督路径的接管和首帧回执

<details>
<summary>查看原文（20行）</summary>

```text
          if (ack === null || ack.attemptId !== attemptId) continue
          if (ack.kind === 'adopted' && ackAdoptedAt === undefined) {
            ackAdoptedAt = Date.now()
            logRestartEvent('handoff/screen-adopted', { attemptId, backend: options.backend })
          }
          if (ack.kind === 'ready' && ackReadyAt === undefined) {
            ackReadyAt = Date.now()
            // ready means the replacement's first frame was flushed, not just
            // that it mounted or is still alive.
            logRestartEvent(handoffEventTag('first-frame'), { attemptId, backend: options.backend, elapsedMs: ackReadyAt - startedAt })
          }
        }
      })
      ackStream.on('error', () => {
        // The supervisor outlives the pipe by contract; a broken pipe here
        // means the replacement never speaks the protocol (e.g. an older
        // build) — the close handler's no-ready branch still restores the
        // screen, so the bracket can never be orphaned.
      })
      const ackWatch = setTimeout(() => {
```

</details>

**依据 3 · 源码核查**：[src/dsh-adapter/index.ts:512-527](https://github.com/ccch1mneyyy/dsh-TUI/blob/b4dfb575f5109eb8238c439ddda44a3c4a25dc92/src/dsh-adapter/index.ts#L512-L527)

卸载后避免迟到挂屏

<details>
<summary>查看原文（16行）</summary>

```text
  const { apply: tuiApply, handleStartupError } = await import('./plugin.js')
  let disposed = false
  ctx.effect(() => () => { disposed = true })
  // Registry diagnostics can await the whole Loader. Do not make this Host
  // row await the runtime in return. Let Host providers settle before starting
  // a Cordis-owned child; the original row still owns volatile Config.
  const loader = ctx.get('loader') as { await(): Promise<unknown> } | undefined
  void (loader?.await() ?? ctx.fiber.await()).then(() => {
    if (disposed) return
    return ctx.plugin({
      name: 'dsh-tui-runtime',
      apply: (runtimeCtx: Context) => tuiApply(runtimeCtx, config, ctx),
    })
  }).catch(error => {
    if (!disposed) handleStartupError(ctx, error)
  })
```

</details>

#### 缺口

- 未复现 Windows 与 POSIX 上的各种原生重启分支。
  **影响**：无法保证实际屏幕和会话总能恢复。
  **进一步探讨**：在隔离会话记录重启前后会话 ID、工作目录、实际终端首帧和文件可读性。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · liangshen 弃用后，当前及后续会话怎样解析？

**研究主题**：功能与机制、工程质量与复用、缺陷与关键质疑

#### 完整回答

源码为后续版本声明 liangshen 的弃用与 standard 回退，但包清单仍为 0.20.2。读预设先列真实 roster，精确命中继续用原样；只有确认不存在且可替换项存在时才改选。已有预设加载失败不被改写成找不到，终端提示在 mount 成功后入进程级队列并去重，直到聊天可见且没有待显示引导再消费。显式切换已开始工作的会话可能只写未来默认，提示不会声称本会话已应用默认回退；生效分支另追加选择事件并可能出现偏好写入失败。实际差异是让已有会话在资源移除后可恢复，且提醒可解释，尚不能因此认定新预设实际提供相同工具与授权行为。

#### 证据与依据

**依据 1 · 源码核查**：[package.json:2-4](https://github.com/ccch1mneyyy/dsh-TUI/blob/b4dfb575f5109eb8238c439ddda44a3c4a25dc92/package.json#L2-L4)

当前检出的包清单版本

```text
  "name": "@deepseek-harness-tui/dsh-tui",
  "version": "0.20.2",
  "description": "Interactive terminal interface for DeepSeek Harness agents, sessions and tools.",
```

**依据 2 · 源码核查**：[src/preset-deprecation.ts:21-38](https://github.com/ccch1mneyyy/dsh-TUI/blob/b4dfb575f5109eb8238c439ddda44a3c4a25dc92/src/preset-deprecation.ts#L21-L38)

回退映射与未来移除目标

<details>
<summary>查看原文（18行）</summary>

```text
/**
 * Read-side fallback for presets that no longer exist. Kept after 0.22: it is
 * the single source of truth for the migration table.
 */
export const PRESET_FALLBACKS: Readonly<Record<string, string>> = {
  liangshen: 'standard',
}

/** One deprecated preset's removal metadata. */
export interface PresetDeprecation {
  readonly removeIn: string
  readonly replacement: string
}

/** 0.21-only deprecation metadata; removed together with the notices in 0.22. */
export const DEPRECATED_PRESETS: Readonly<Record<string, PresetDeprecation>> = {
  liangshen: { removeIn: '0.22.0', replacement: 'standard' },
}
```

</details>

**依据 3 · 源码核查**：[src/dsh-adapter/preset-resolution.ts:56-83](https://github.com/ccch1mneyyy/dsh-TUI/blob/b4dfb575f5109eb8238c439ddda44a3c4a25dc92/src/dsh-adapter/preset-resolution.ts#L56-L83)

有 roster 才决定，精确命中优先

<details>
<summary>查看原文（28行）</summary>

```text
/**
 * Resolve an exact roster id first, then bridge the official rename in either
 * direction and the deprecated-preset migration table. A successful list is
 * required before aliasing so roster I/O or a broken exact preset can never
 * be mistaken for an unknown id. Exact hits always win: 0.21 keeps running
 * `liangshen` while the roster still supplies it, and only a roster without
 * it falls back to `standard` (0.22, or an older/hand-built roster).
 */
export async function resolveCompatiblePreset(
  presets: AgentPresetsLike,
  requested?: string,
): Promise<AgentPresetInfo> {
  const fallback = fallbackPresetId(requested)
  if (fallback === undefined) return presets.resolve(requested)

  const roster = await presets.list()
  if (roster.some(preset => preset.id === requested)) return presets.resolve(requested)
  if (roster.some(preset => preset.id === fallback)) return presets.resolve(fallback)
  return presets.resolve(requested)
}

/** The compatible id to try when `requested` itself is missing from the roster. */
function fallbackPresetId(requested?: string): string | undefined {
  if (requested === undefined) return undefined
  if (requested === 'code') return 'ptc'
  if (requested === 'ptc') return 'code'
  return Object.hasOwn(PRESET_FALLBACKS, requested) ? PRESET_FALLBACKS[requested] : undefined
}
```

</details>

**依据 4 · 源码核查**：[src/dsh-adapter/presets.ts:99-122](https://github.com/ccch1mneyyy/dsh-TUI/blob/b4dfb575f5109eb8238c439ddda44a3c4a25dc92/src/dsh-adapter/presets.ts#L99-L122)

挂载成功后才排弃用提示

<details>
<summary>查看原文（24行）</summary>

```text
export async function composePreset(ctx: Context, requested?: string): Promise<PresetComposition> {
  const presets = rosterOf(ctx)
  if (presets === undefined) return {}
  let resolvedId: string
  try {
    resolvedId = (await resolveCompatiblePreset(presets, requested)).id
  } catch (error) {
    ctx.logger.warn(
      `dsh-tui: agent preset ${requested === undefined ? '(default)' : `"${requested}"`} unavailable ` +
        `(${error instanceof Error ? error.message : String(error)}) — composing the session without a preset`,
    )
    return {}
  }
  const composition: PresetComposition = {
    agentPreset: resolvedId,
    setup: async (agentCtx: Context) => {
      await presets.mount(agentCtx, resolvedId)
      // 0.21 deprecation: record the hit only once mount actually succeeds.
      // Queuing before create/resume/mount would leak a stale notice onto a
      // later unrelated session when a writer lock or broken preset fails.
      queuePresetDeprecationNotice(requested, resolvedId)
    },
  }
  return composition
```

</details>

**依据 5 · 源码核查**：[src/screens/Chat.tsx:1999-2020](https://github.com/ccch1mneyyy/dsh-TUI/blob/b4dfb575f5109eb8238c439ddda44a3c4a25dc92/src/screens/Chat.tsx#L1999-L2020)

等待提示表面可见再消费

<details>
<summary>查看原文（22行）</summary>

```text
  // Deprecated presets announce themselves once per process. `composePreset`
  // records the hit once `presets.mount` succeeds (startup, resume, /new,
  // fork, rewind, /bg and detached background dispatch all funnel through it);
  // draining here keeps the message out of stderr (invisible once the TUI owns
  // the screen) and waits until a surface that renders `channel.notifications`
  // (main chat or Launchpad) is visible, so Onboarding and full-screen views
  // cannot swallow the one-time notice unseen.
  const heldBootScreenPending =
    heldBootScreensRef.current !== undefined
    && (heldBootScreensRef.current.onboarding || heldBootScreensRef.current.home)
  const deprecationToastVisible =
    !onboardingOpen
    && !heldBootScreenPending
    && channel.pluginScene === undefined
    && !(launchpadCoverScreenUp && launchpadGate())
  React.useEffect(() => {
    if (!deprecationToastVisible) return
    for (const hit of takePresetDeprecationNotices()) {
      const message = presetDeprecationMessage(hit.id, hit.resolved)
      if (message !== undefined) channel.notify(message, { color: 'warning', timeoutMs: 10000 })
    }
  }, [channel, channel.agentPreset, channel.sessionId, agentViewRows.length, deprecationToastVisible])
```

</details>

**依据 6 · 源码核查**：[src/dsh-adapter/channel/model-actions.ts:371-409](https://github.com/ccch1mneyyy/dsh-TUI/blob/b4dfb575f5109eb8238c439ddda44a3c4a25dc92/src/dsh-adapter/channel/model-actions.ts#L371-L409)

区分修改当前会话、只存未来默认及写入失败

<details>
<summary>查看原文（39行）</summary>

```text
    const notifyResult = (
      primary: string,
      options: { color?: 'error' | 'warning' | 'success'; timeoutMs?: number },
      appliedToCurrentRun = true,
    ): void => {
      const hit = noticePresetDeprecationNow(presetId, target.id)
      // On the locked branch only the future default was saved: passing
      // `hit.resolved` when the roster fell back to `standard` would claim
      // "this run fell back to standard" while the live session stays locked.
      const deprecation = presetDeprecationMessage(hit?.id, appliedToCurrentRun ? hit?.resolved : undefined)
      if (deprecation === undefined) {
        notify(primary, options)
        return
      }
      notify(`${primary} · ${deprecation}`, {
        color: options.color === 'error' ? 'error' : 'warning',
        timeoutMs: Math.max(options.timeoutMs ?? 4000, 10000),
      })
    }
    if (target.id === state.agentPreset) {
      if (!migratePresetPref(presetId, target.id)) { notifyResult(t('preset-switched-pref-failed', { id: target.id }), { color: 'warning' }); return true }
      notifyResult(t('preset-already-current', { id: target.id }), { color: 'success' }); return true
    }
    if (snapshotLiveSessionEvents(targetSession).some(event => event.type === 'turn/start')) {
      if (!current()) return false
      if (!writePresetPref(target.id)) { notify(t('preset-pref-write-failed'), { color: 'error' }); return false }
      notifyResult(t('preset-locked-saved-default', { current: state.agentPreset ?? 'host', id: target.id }), { color: 'warning', timeoutMs: 8000 }, false); return true
    }
    let preset: AgentPresetInfo
    try { preset = await presets.recompose(targetAgent.ctx, target.id) } catch (error) { if (current()) notify(t('preset-switch-failed', { err: error instanceof Error ? error.message : String(error) }), { color: 'error', timeoutMs: 8000 }); return false }
    if (!current()) return false
    ;(targetSession as unknown as { append(type: string, data: unknown): void }).append('agent-preset/selected', { agentPreset: preset.id })
    if (!current()) return false
    state.agentPreset = preset.id
    state.emit()
    deps.onPresetChanged?.(targetAgent)
    if (!current()) return false
    if (!writePresetPref(target.id)) { notifyResult(t('preset-switched-pref-failed', { id: target.id }), { color: 'warning' }); return true }
    notifyResult(t('preset-switched-saved', { id: target.id }), { color: 'success' }); return true
```

</details>

#### 缺口

- 未测已保存会话在目标发行包和真实不同预设目录下的工具集。
  **影响**：弃用提示成功与目标预设已应用之间存在明确差异。
  **进一步探讨**：分别用含旧预设、缺旧预设和已锁会话验证实际工具列表和用户提示。

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 首次启动写入与可退出条件是什么？

**研究主题**：依赖、兼容与流程、效果与总成本

#### 完整回答

启动器可作为命令直接运行，同时包还必须被目标 DSH 宿主挂载。首次运行先检查 dsh 与 pnpm，再在指定 profile 内准备包，故试用不是一次完整的只读打开。版本不齐可能使补丁与运行态从不同副本进入，某些可选服务采用本地降级，以免宿主等待没有被旧补丁提供的服务。维护者需要保留原配置并记录实际 profile、包及宿主版本。首次还需要依赖和凭据，故障排查回到原入口时需检查会话和本地安装副本，采用成本尚未测。独立后端与默认 DSH 的行为不能从同一包名类推。

#### 证据与依据

**依据 1 · 源码核查**：[bin/dsh-tui.js:1425-1454](https://github.com/ccch1mneyyy/dsh-TUI/blob/b4dfb575f5109eb8238c439ddda44a3c4a25dc92/bin/dsh-tui.js#L1425-L1454)

首次检查 dsh／pnpm 后会写入目标 profile

<details>
<summary>查看原文（30行）</summary>

```text
const bootstrapProfile = () => {
  const probe = spawnSync(...cmd('dsh', ['--version']), { stdio: 'pipe', ...shellOpt })
  if (probe.error || probe.status !== 0) {
    console.error(msg('noDsh'))
    process.exit(1)
  }
  const pnpm = readPnpmStatus()
  if (!pnpm.supported) {
    console.error(`[dsh-tui] ${pnpm.detail}`)
    process.exit(1)
  }
  console.log(msg('bootstrapStart'))
  const runAdd = (extraArgs, capture) => spawnSync(
    ...cmd('dsh', ['plugin', '--profile', PROFILE, 'add', ...extraArgs, `${PACKAGE}@${installVersion}`]),
    { stdio: capture ? ['inherit', 'pipe', 'pipe'] : 'inherit', ...shellOpt },
  )
  let add = runAdd([], true)
  if (add.status !== 0) {
    const captured = `${add.stdout ?? ''}${add.stderr ?? ''}`
    process.stderr.write(captured)
    if (captured.includes('ERR_PNPM_ADDING_TO_ROOT')) {
      console.log(msg('bootstrapRetryW'))
      add = runAdd(['-w'], false)
    }
  } else {
    process.stdout.write(`${add.stdout ?? ''}${add.stderr ?? ''}`)
  }
  if (add.status !== 0) {
    console.error(msg('installFailed'))
    process.exit(add.status ?? 1)
```

</details>

**依据 2 · 源码核查**：[src/dsh-adapter/index.ts:23-33](https://github.com/ccch1mneyyy/dsh-TUI/blob/b4dfb575f5109eb8238c439ddda44a3c4a25dc92/src/dsh-adapter/index.ts#L23-L33)

不同版本副本引起可选服务降级

<details>
<summary>查看原文（11行）</summary>

```text
export const name = 'dsh-tui'
// `tuiWorkspaces` must stay OUT of this code-level inject (issue #183): the
// dsh CLI resolves the bundle's cordis.patch.yml from the FIRST copy of this
// package found from its own install anchor (typically the global launcher),
// while the Loader imports the plugin module from the profile's copy. When
// the two copies skew, the patch may predate the dsh-tui-workspaces row — a
// hard inject here then deadlocks the whole tree at boot ("pending (waiting
// for service: tuiWorkspaces)"). The bundle patch keeps tuiWorkspaces in the
// row-level inject purely as an ordering guarantee when the row exists; when
// it does not, plugin.ts/channel.ts fall back to a local workspace runtime.
export const inject = ['agents']
```

</details>

**依据 3 · 源码核查**：[src/dsh-adapter/index.ts:39-55](https://github.com/ccch1mneyyy/dsh-TUI/blob/b4dfb575f5109eb8238c439ddda44a3c4a25dc92/src/dsh-adapter/index.ts#L39-L55)

会话附件和不同后端的边界

<details>
<summary>查看原文（17行）</summary>

```text
export interface Config {
  /** Existing session to attach; a fresh session is created when absent. */
  sessionId?: string
  /** Agent backend the session runs on: `dsh` (default), the DeepSeek
   *  Harness agent; `claude`, the experimental Claude Agent backend driving
   *  the local Claude CLI through the Claude Agent SDK (optional peer
   *  `@anthropic-ai/claude-agent-sdk`); `codex`, the experimental Codex
   *  backend driving the user's own `codex` CLI over `codex app-server`.
   *  `dsh-tui --backend <id>` sets it through `DSH_TUI_BACKEND`.
   *
   *  A plain `string` on purpose: this is the **input** surface, so an embedder
   *  writing `{ backend: 'codex' }` keeps compiling. The schema normalizes syntax;
   *  the boot checks registry membership after assembling installed bundles.
   *  The `BackendId` brand stays inside the package, where it guards session
   *  refs and `~/.dsh-tui/backends/<id>/` paths. Declaring the
   *  branded `KernelBackendId` here breaks published consumers instead
   *  (PR #1380 review R1). */
```

</details>

#### 缺口

- 本地版本偏差导致的启动和恢复成本未量化。
  **影响**：不能按同一版本号推定所有机器接线一致。
  **进一步探讨**：用隔离 home 启动、运行、卸载，回读实际两个副本及原 profile。

<a id="research-q05"></a>

<a id="detail-section-15"></a>

### Q05 · 是否值得扩大使用，怎样检验恢复与交付？

**研究主题**：采用判断、新假设与验证

#### 完整回答

可试用，限于经常留在终端做交付或多任务恢复的人。对照原入口和 TUI，在相同代码与预设做一次产物交接、一次工作中退出再恢复。比较打开到同一内容、会话和工作目录保持、所需切换及实际时间。待验证假设是将「下一次默认预设」和「当前运行会话已加载预设」在终端中同时展示，在弃用、回退和重启后能减少错误归因。测试可加入已有会话锁定情形；如果用户仍不能区分或试用增加明显人工处理，就以原入口为主，保留已产文件。工具和首帧可见不代替合格结果验收。

#### 证据与依据

**依据 1 · 源码核查**：[src/dsh-adapter/backend/translate.ts:237-250](https://github.com/ccch1mneyyy/dsh-TUI/blob/b4dfb575f5109eb8238c439ddda44a3c4a25dc92/src/dsh-adapter/backend/translate.ts#L237-L250)

产物路径来自已完成工具结果

<details>
<summary>查看原文（14行）</summary>

```text
/**
 * Absolute paths from a settled `present` result. The tool renders one
 * `Presented <path>` line per declared file (in call order), with the path it
 * resolved against the session working directory. The result content is the
 * durable source; `meta.cwd` is not emitted by the upstream tool.
 */
function presentedPathsOf(message: Parameters<typeof toolResultPayload>[0]): readonly string[] | undefined {
  const lines = toolResultPayload(message).content
    .map(item => item.type === 'text' ? item.text ?? '' : '')
    .join('\n')
    .split('\n')
    .filter(line => line !== '')
  if (lines.length === 0 || !lines.every(line => line.startsWith('Presented '))) return undefined
  return lines.map(line => line.slice('Presented '.length))
```

</details>

**依据 2 · 源码核查**：[src/dsh-adapter/channel/model-actions.ts:390-409](https://github.com/ccch1mneyyy/dsh-TUI/blob/b4dfb575f5109eb8238c439ddda44a3c4a25dc92/src/dsh-adapter/channel/model-actions.ts#L390-L409)

当前状态和未来默认分别更新

<details>
<summary>查看原文（20行）</summary>

```text
    if (target.id === state.agentPreset) {
      if (!migratePresetPref(presetId, target.id)) { notifyResult(t('preset-switched-pref-failed', { id: target.id }), { color: 'warning' }); return true }
      notifyResult(t('preset-already-current', { id: target.id }), { color: 'success' }); return true
    }
    if (snapshotLiveSessionEvents(targetSession).some(event => event.type === 'turn/start')) {
      if (!current()) return false
      if (!writePresetPref(target.id)) { notify(t('preset-pref-write-failed'), { color: 'error' }); return false }
      notifyResult(t('preset-locked-saved-default', { current: state.agentPreset ?? 'host', id: target.id }), { color: 'warning', timeoutMs: 8000 }, false); return true
    }
    let preset: AgentPresetInfo
    try { preset = await presets.recompose(targetAgent.ctx, target.id) } catch (error) { if (current()) notify(t('preset-switch-failed', { err: error instanceof Error ? error.message : String(error) }), { color: 'error', timeoutMs: 8000 }); return false }
    if (!current()) return false
    ;(targetSession as unknown as { append(type: string, data: unknown): void }).append('agent-preset/selected', { agentPreset: preset.id })
    if (!current()) return false
    state.agentPreset = preset.id
    state.emit()
    deps.onPresetChanged?.(targetAgent)
    if (!current()) return false
    if (!writePresetPref(target.id)) { notifyResult(t('preset-switched-pref-failed', { id: target.id }), { color: 'warning' }); return true }
    notifyResult(t('preset-switched-saved', { id: target.id }), { color: 'success' }); return true
```

</details>

**依据 3 · 源码核查**：[src/update.ts:4690-4699](https://github.com/ccch1mneyyy/dsh-TUI/blob/b4dfb575f5109eb8238c439ddda44a3c4a25dc92/src/update.ts#L4690-L4699)

首帧回执是可测中间指标

<details>
<summary>查看原文（10行）</summary>

```text
          if (ack === null || ack.attemptId !== attemptId) continue
          if (ack.kind === 'adopted' && ackAdoptedAt === undefined) {
            ackAdoptedAt = Date.now()
            logRestartEvent('handoff/screen-adopted', { attemptId, backend: options.backend })
          }
          if (ack.kind === 'ready' && ackReadyAt === undefined) {
            ackReadyAt = Date.now()
            // ready means the replacement's first frame was flushed, not just
            // that it mounted or is still alive.
            logRestartEvent(handoffEventTag('first-frame'), { attemptId, backend: options.backend, elapsedMs: ackReadyAt - startedAt })
```

</details>

#### 缺口

- 缺少目标与基线流程在同一任务的独立比较。
  **影响**：只能支持带退出条件的低代价试用。
  **进一步探讨**：记录实际任务合格、切换次数、读取路径和失败后恢复时间。

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)
