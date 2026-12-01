# dsh-TUI

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

源码版本：[bf8a23c](https://github.com/ccch1mneyyy/dsh-TUI/tree/bf8a23c717c7b066190ceb39420cb80614fbc184)

<!-- BEGIN META -->
[![GitHub ★ 8,491](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=8%2C491&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/ccch1mneyyy/dsh-TUI) [![npm 30d 76,192](https://img.shields.io/static/v1?label=npm+30d&message=76%2C192&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@deepseek-harness-tui/dsh-tui) [![最新发布 2026-11-19](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-19&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@deepseek-harness-tui/dsh-tui)
<!-- END META -->

> **功能**：DeepSeek Harness 的终端客户端，可在终端运行会话并查看工具活动和交付文件。

> **亮点**：[Q01](#research-q01) 复用一个终端屏幕并保持工具解析的交付路径。[Q02](#research-q02) 为入口交接定义进程分支。

> **主要限制**：[Q02](#research-q02) 原地替换不保留旧监督进程。[Q03](#research-q03) 启动器可能写 profile，应先独立配置。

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
  - [Q01 · 终端用户如何在一个屏幕核对会话活动和产物？](#detail-section-11)
  - [Q02 · 不同系统升级或重启时，原会话和进程关系有什么变化？](#detail-section-12)
  - [Q03 · 首次试用应如何控制环境写入，以及何时退出？](#detail-section-13)
  - [Q04 · 终端内直接查看结果并恢复会话是否值得扩大使用？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：经常从终端运行 DSH，想在同一界面处理结果的用户。

可以用常规终端或 Web 查会话和打开产物，TUI 把交付操作纳入同一屏，仍需核文件。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

**能力**

| 能力 | 用途 | 边界 |
| --- | --- | --- |
| 终端挂载 | 运行 DSH 会话 | 依宿主与终端 |
| 交付路径 | 定位结果 | 需核实文件 |
| 进程交接 | 维持工作会话 | 实际恢复未测 |

**流程与依赖**

| 条件 | 必要性 | 用途 | 失败时 |
| --- | --- | --- | --- |
| 兼容 DSH、Node 与 profile | 需要 | 宿主接线 | 回原入口 |
| 终端及模型账号 | 任务需要 | 真实交互 | 仅源码观察 |

| 步骤 | 动作 | 验收 |
| --- | --- | --- |
| 准备 | 隔离 home 并固定版本 | 可退回 |
| 完成 | 用一项已知文件任务 | 路径与内容吻合 |
| 恢复 | 重启并核会话 | 不一致则还原 |

**效果与成本**

| 阶段 | 资源 | 人工 | 未知 |
| --- | --- | --- | --- |
| 首次 | 安装资源 | 核配置 | 耗时 |
| 持续 | 模型与终端 | 核文件 | 节时 |
| 恢复 | 备份 | 核会话 | 成功率 |

| 效果 | 证据 | 未知 |
| --- | --- | --- |
| 挂屏与交付 | 适配/路径 | 不同终端结果 |
| 重启 | 分支和交接 | 真实状态恢复 |

> **思考**：[Q02](#research-q02) 原地替换不保留旧监督进程。[Q03](#research-q03) 启动器可能写 profile，应先独立配置。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01) 复用一个终端屏幕并保持工具解析的交付路径。[Q02](#research-q02) 为入口交接定义进程分支。

异步等待 loader，并由作用域避免迟到挂载；交接按目标及平台分支。

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q02](#research-q02) 原地替换不保留旧监督进程。[Q03](#research-q03) 启动器可能写 profile，应先独立配置。

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q03](#research-q03) 在隔离 home 试交付和恢复，异常时回原入口。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

源码确认 DSH 接线和候选恢复行为，未执行。

- 已检查：作者 README、包清单、源码路径 package.json、src/index.ts、src/dsh-adapter/index.ts、src/dsh-adapter/backend/translate.ts、src/update.ts、cordis.patch.yml、bin/dsh-tui.js、.github/release-notes/v0.20.2.md 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：核代表宿主、启动与 POSIX 交接，不执行。
- 下一步：以固定可弃资料比较一次交付和恢复。

**分析版本**

- **仓库**：[ccch1mneyyy/dsh-TUI](https://github.com/ccch1mneyyy/dsh-TUI)
- **版本号**：0.20.2（[固定提交 bf8a23c](https://github.com/ccch1mneyyy/dsh-TUI/tree/bf8a23c717c7b066190ceb39420cb80614fbc184)）
- **版本日期**：2026-11-26（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q04](#research-q04) 比较路径与会话恢复正确性和是否节省总时间。

以固定可弃资料比较一次交付和恢复。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 135 | 33101 | — | — | 498379 |
| .mjs | source | 230 | 57033 | 44623 | 9610 | — |
| .js | source | 5 | 2355 | 1749 | 514 | — |
| .mjs | test | 6 | 1293 | 1183 | 26 | — |
| .mjs | example | 3 | 252 | 194 | 46 | — |
| .cjs | source | 5 | 482 | 329 | 131 | — |
| .ts | source | 1880 | 257688 | 178462 | 64904 | — |
| .tsx | source | 471 | 177209 | 138591 | 31639 | — |
| .ts | example | 4 | 753 | 558 | 143 | — |
| .js | example | 1 | 66 | 21 | 40 | — |
| .md | example | 1 | 39 | — | — | 383 |
| .mts | source | 2 | 168 | 120 | 39 | — |
| .ts | test | 5 | 291 | 172 | 102 | — |
| .js | test | 5 | 676 | 577 | 63 | — |

</details>

**活跃度**

[![Issue 未关闭 109](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=109&color=737b86&logo=github)](https://github.com/ccch1mneyyy/dsh-TUI/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 94](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=94&color=737b86&logo=github)](https://github.com/ccch1mneyyy/dsh-TUI/issues?q=is%3Aissue+created%3A2026-11-01T06%3A13%3A18.235Z..2026-12-01T06%3A13%3A18.235Z)

暂未获取：近30天关闭。

统计日期：2026-12-01。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：核查使用终端执行 DSH 工作时，真实宿主挂载、结果呈现、重启恢复与采用条件。

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 终端用户如何在一个屏幕核对会话活动和产物？

**研究主题**：场景与需求、功能与机制、贡献与相对优势

#### 完整回答

已有 TUI 入口屏幕时宿主行只附接宿主一侧；没有入口屏幕时等待 loader，再以子作用域运行屏幕，避免双重渲染。新版呈现工具完成时从已解析输出取交付件路径，减少工作目录变化后重新推导。对比逐条看纯文本和手工打开文件，这里把路径和终端会话结果放在同一任务里。路径文本不证明文件内容或当前权限；合格结果是打开文件与会话所报告的工作区、结果相符。

#### 证据与依据

**依据 1 · 源码核查**：[src/dsh-adapter/index.ts:491-521](https://github.com/ccch1mneyyy/dsh-TUI/blob/bf8a23c717c7b066190ceb39420cb80614fbc184/src/dsh-adapter/index.ts#L491-L521)

入口复用或等待后单开宿主子运行时。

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

**依据 2 · 源码核查**：[src/dsh-adapter/backend/translate.ts:237-250](https://github.com/ccch1mneyyy/dsh-TUI/blob/bf8a23c717c7b066190ceb39420cb80614fbc184/src/dsh-adapter/backend/translate.ts#L237-L250)

从已解析的工具结果提取文件路径。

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

#### 缺口

- 未查终端渲染和真实产物打开。
  **影响**：终端、宿主或路径差异需实测。
  **进一步探讨**：用同一份无敏感内容的文件切换工作区后回读。

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 不同系统升级或重启时，原会话和进程关系有什么变化？

**研究主题**：工程质量与复用、缺陷与关键质疑

#### 完整回答

新版在适用非 Windows 且支持进程替换下先检查目标程序，释放输入交接并刷用量后原地替换。内核切换、其他系统和检查不满足走监督交接路径。即使前置检查完成，启动目标在检查之后仍可能变化，且原地替换不保留旧的父调用者等待打印状态。已附接入口等候 loader 时，卸载标志阻止迟到运行时挂屏。实际恢复需同时验证会话 ID、工作目录、屏幕与退出。

#### 证据与依据

**依据 1 · 源码核查**：[src/update.ts:4626-4658](https://github.com/ccch1mneyyy/dsh-TUI/blob/bf8a23c717c7b066190ceb39420cb80614fbc184/src/update.ts#L4626-L4658)

进程替换、用量刷盘及监督路径。

<details>
<summary>查看原文（33行）</summary>

```text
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
  }
  return new Promise(resolve => {
    if (handoff) {
      // stdio[3] is the ACK pipe; the env tells the replacement its fd and the attempt id.
      childEnv[HANDOFF_SCREEN_ENV] = 'alt'
      childEnv[HANDOFF_ACK_FD_ENV] = '3'
      childEnv[HANDOFF_ATTEMPT_ENV] = attemptId!
      logRestartEvent('handoff: alt-screen bracket held for the replacement', { attemptId })
```

</details>

**依据 2 · 源码核查**：[src/dsh-adapter/index.ts:526-546](https://github.com/ccch1mneyyy/dsh-TUI/blob/bf8a23c717c7b066190ceb39420cb80614fbc184/src/dsh-adapter/index.ts#L526-L546)

等待、再附接和已占显示位判断。

<details>
<summary>查看原文（21行）</summary>

```text
function attachToEntry(ctx: Context, config: RuntimeConfig<Config>): void {
  let disposed = false
  ctx.effect(() => () => { disposed = true })
  const loader = ctx.get('loader') as { await(): Promise<unknown> } | undefined
  void (loader?.await() ?? ctx.fiber.await()).then(() => {
    if (disposed) return
    // Taken only now: a row that unloads before the Loader settled leaves the
    // first attach to the next row. A later row takes over only once the
    // previous one unloaded (#1651).
    const attach = takeEntryAttach() ?? peekEntrySlot()?.reattachDsh?.()
    if (attach === undefined) {
      ctx.logger.warn('dsh-tui: the entry\'s screen already holds a DSH session; this dsh-tui row stays idle')
      return
    }
    return ctx.plugin({
      name: 'dsh-tui-runtime',
      apply: (runtimeCtx: Context) => attach(runtimeCtx, config, ctx),
    })
  }).catch((error: unknown) => {
    ctx.logger.error(`dsh-tui: the DSH side failed to start under the entry's screen: ${error instanceof Error ? error.message : String(error)}`)
  })
```

</details>

#### 缺口

- 未执行重启、内核切换和终端退出。
  **影响**：不保证所有系统会话恢复。
  **进一步探讨**：在隔离环境复现同一会话重启和一次启动异常。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 首次试用应如何控制环境写入，以及何时退出？

**研究主题**：依赖、兼容与流程、效果与总成本、采用判断

#### 完整回答

根包既有宿主 bundle 又有独立启动器。启动器在预设 profile 中解析组件，并对不完整安装设诊断与恢复；它在首次准备及后续更新中可能改变配置和包。采用前应在独立 DSH home 固定版本与终端，并保留原配置。宿主路线的新版范围以包清单和作者发布说明为依据，没有自行跑兼容矩阵。首次需安装和选择凭据，持续需核项目与交付，故障需重新定位原会话。未测时长、模型及磁盘开销。无法回读时返回现有终端或 Web。

#### 证据与依据

**依据 1 · 源码核查**：[cordis.patch.yml:408-412](https://github.com/ccch1mneyyy/dsh-TUI/blob/bf8a23c717c7b066190ceb39420cb80614fbc184/cordis.patch.yml#L408-L412)

根适配器实际放在 profile 中。

```text
    - id: dsh-tui
      name: '@deepseek-harness-tui/dsh-tui'
      # The entry-level dependency augments the plugin's `agents` inject and
      # prevents startup Session creation from racing WorkspaceRegistry init.
      inject: [workspaceRegistry, agents, tuiWorkspaces, tuiScenes, tuiPanels, tuiDialogs, tuiStatus, tuiShortcuts, tuiRenderers, tuiThemes]
```

**依据 2 · 源码核查**：[bin/dsh-tui.js:386-412](https://github.com/ccch1mneyyy/dsh-TUI/blob/bf8a23c717c7b066190ceb39420cb80614fbc184/bin/dsh-tui.js#L386-L412)

检测不完整的配置，并按文件范围决定恢复行为。

<details>
<summary>查看原文（27行）</summary>

```text
      `  dsh 会把该文件组合进 profile（排在 bundle 层之后），而启动器既不解析\n` +
      `  YAML 也拿不到组合结果——「干净」无法证明。请自行清空该文件（或移走）\n` +
      `  后重试。`,
  },
  safeRescueStray: {
    en: (path, stray) =>
      `[dsh-tui] Rescue refused: ${path} holds entries this launcher did not generate\n` +
      `  (${stray}), so removing the half-installed profile would delete your files.\n` +
      `  Move them aside yourself, then retry (or delete the whole directory):\n` +
      `  rm -rf ${path}`,
    zh: (path, stray) =>
      `[dsh-tui] 救援被拒绝：${path} 里有不是本启动器生成的条目（${stray}），\n` +
      `  清理半装状态会连你的文件一起删掉，因此不代劳。请先自行移走，再重试\n` +
      `  （或整个删除该目录）：\n` +
      `  rm -rf ${path}`,
  },
  safeRescueCleanup: {
    en: path =>
      `[dsh-tui] removed the half-installed profile (only dsh/pnpm-generated files were\n` +
      `  present, checked before removing) so the next attempt starts clean:\n  ${path}`,
    zh: path =>
      `[dsh-tui] 已清理半装的 profile（删除前已确认目录里只有 dsh/pnpm 生成的文件），\n` +
      `  下次尝试将从零开始：\n  ${path}`,
  },
  safeRescueRemoveFailed: {
    en: (path, reason) =>
      `[dsh-tui] could not remove the half-installed profile:\n  ${path}\n  ${reason}\n` +
```

</details>

**依据 3 · 作者声明**：[.github/release-notes/v0.20.2.md:6-15](https://github.com/ccch1mneyyy/dsh-TUI/blob/bf8a23c717c7b066190ceb39420cb80614fbc184/.github/release-notes/v0.20.2.md#L6-L15)

作者说明兼容与关键变更。

<details>
<summary>查看原文（10行）</summary>

```text

- **适配 DSH `0.2.2-rc.5`（含 `0.2.2-rc.4`）** — 主验证线从 `0.2.2-rc.3` 推进到 `0.2.2-rc.5`，peer 范围保留 `0.2.2-rc.4`、`0.2.2-rc.3` 及更早验证线，停在 rc.3/rc.4 的用户也能直接装这版，程序内 `/update` 会把 dsh 引擎对齐到 `0.2.2-rc.5`。rc.4 为 DeepSeek `refusal` 停止原因新增的 `CONTENT_REFUSED` 结束码由 TUI 既有 `reason.kind` 分类自然覆盖；rc.5 起 `dsh-base` 不再固定 `web.searchProvider`，`/settings` → 网页搜索的「搜索」未配置时呈现为「自动」（DeepSeek 模型路由用 Messages 搜索，其他路由与对话外搜索用 Search API），并以 `settings.describe()` 的 `base` 层决定是否提供「自动」，同时按凭据引用去重展开 Messages / Search API 密钥控件。宿主复刻指纹与 rc.3 一致，本版新增 `0.2.2-rc.5` 的 patch surface 键。([#2065](https://github.com/ccch1mneyyy/dsh-TUI/pull/2065) by @Lucas2011wastaken)
- **`present` 交付文件卡** — `present` 工具不再渲染成原始参数 JSON 与纯文本 `Presented` 行，而是渲染为专用交付卡：折叠态按行显示四格类型徽章（或通过 `/settings` → 外观 → `nerdFontIcons` 开启 Nerd Font 图标）、文件名、文件大小与修改时间；展开（`Ctrl+O` 或点击卡片）后单独分行展示解析后的完整目标路径与模型描述；点击文件行打开既有文件操作菜单，相对路径优先从结果中的 `Presented <绝对路径>` 行解析（以 `meta.cwd` 兜底），工作目录切换后仍能命中同一文件。([#2047](https://github.com/ccch1mneyyy/dsh-TUI/pull/2047) by @Lucas2011wastaken)

## 需要留意的行为变化

- **网页搜索默认改为「自动」** — 在 DSH `0.2.2-rc.5` 上，`/settings` → 网页搜索中的「搜索」未设置时显示「自动」，选中会清除用户层覆盖并交回按路由选择。若下层组合仍固定 `searchProvider`（旧验证线 `dsh-base` 或部署自带的 base 层补丁），界面不提供「自动」且手输 `automatic` 会被拒绝，与官方 Web 菜单一致；用户 profile 补丁只写用户层，仍可选「自动」清掉覆盖。在「自动」模式下，若 Search API（`searchApiKeyEnv`）与 Messages（`apiKeyEnv` / `DEEPSEEK_API_KEY`）引用不同凭据，会分别显示「Messages API 密钥」与「搜索 API 密钥」；共用同一引用时只显示一个输入框。
- **`present` 交付卡底色与 `nerdFontIcons`** — 除极简界面（`minimalUi`）外，即使 `toolBackground` 设为 `none`，`present` 交付卡也保留自己的底色（无背景时暖橙、`subtle`/`strong` 时深紫罗兰）。`/settings` → 外观新增 `nerdFontIcons`（默认关闭），开启需终端使用 Nerd Font Mono，否则图标会显示为方框。
- **`/restart` 与 `/update` 原地替换进程** — 在支持 `process.execve` 的非 Windows 运行时上，普通 `/restart` 与 `/update` 会原地替换当前进程（保留 PID 与前台作业，不再保留等待中的父进程，也不再由父进程在启动失败时打印 `TUI did not come up / session preserved`）；Windows、不支持 `execve` 的运行时、目标预检未通过与内核切换仍走子进程监督交接。已委托给 `dsh --profile` 的启动链在普通重启时保持该路径，直到下次冷启动或切换内核。
- **全屏跨页选区跟随滚动** — 全屏拖选时按住鼠标配合 `PgUp` / `PgDn` 或滚轮跨页扩展选区，起点随文本移动、另一端留在指针处；松手后两端继续随滚动移动，完全离屏后保留已捕获文本且不再高亮边缘无关字符，滚回后恢复位置与列范围。不支持鼠标拖到视口边缘自动滚动；inline 模式仍用终端原生选区。
```

</details>

#### 缺口

- 首次准备的真实权限、缓存与跨平台耗时未知。
  **影响**：不要直接覆盖正式 profile。
  **进一步探讨**：先用测试 home 比较首启和重启。

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 终端内直接查看结果并恢复会话是否值得扩大使用？

**研究主题**：新假设与验证

#### 完整回答

在两份相同工作区的可弃会话，用终端客户端与原入口完成同一任务，再模拟退出后恢复。以路径、会话身份、产物内容和准备时间为判据，区分展示便利与实际任务更快。若切换后出现错会话，或准备时间持续抵消少切界面的收益，则只把 TUI 用于单工作区和有准备的任务。

#### 证据与依据

**依据 1 · 源码核查**：[src/dsh-adapter/backend/translate.ts:243-250](https://github.com/ccch1mneyyy/dsh-TUI/blob/bf8a23c717c7b066190ceb39420cb80614fbc184/src/dsh-adapter/backend/translate.ts#L243-L250)

已解析文件作为交付对照。

```text
function presentedPathsOf(message: Parameters<typeof toolResultPayload>[0]): readonly string[] | undefined {
  const lines = toolResultPayload(message).content
    .map(item => item.type === 'text' ? item.text ?? '' : '')
    .join('\n')
    .split('\n')
    .filter(line => line !== '')
  if (lines.length === 0 || !lines.every(line => line.startsWith('Presented '))) return undefined
  return lines.map(line => line.slice('Presented '.length))
```

**依据 2 · 源码核查**：[src/update.ts:4626-4658](https://github.com/ccch1mneyyy/dsh-TUI/blob/bf8a23c717c7b066190ceb39420cb80614fbc184/src/update.ts#L4626-L4658)

重启分支是恢复对照。

<details>
<summary>查看原文（33行）</summary>

```text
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
  }
  return new Promise(resolve => {
    if (handoff) {
      // stdio[3] is the ACK pipe; the env tells the replacement its fd and the attempt id.
      childEnv[HANDOFF_SCREEN_ENV] = 'alt'
      childEnv[HANDOFF_ACK_FD_ENV] = '3'
      childEnv[HANDOFF_ATTEMPT_ENV] = attemptId!
      logRestartEvent('handoff: alt-screen bracket held for the replacement', { attemptId })
```

</details>

#### 缺口

- 没有对照数据。
  **影响**：收益与错误率未知。
  **进一步探讨**：固定公开任务比较两条入口路径。

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)
