# DSH TUI

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

源码版本：[62060fb](https://github.com/ccch1mneyyy/dsh-TUI/tree/62060fb69fcc5195521cff413c572978799cf42b)

<!-- BEGIN META -->
[![GitHub ★ 9,314](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=9%2C314&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/ccch1mneyyy/dsh-TUI) [![npm 30d 68,343](https://img.shields.io/static/v1?label=npm+30d&message=68%2C343&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@deepseek-harness-tui/dsh-tui) [![最新发布 2026-12-15](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-15&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@deepseek-harness-tui/dsh-tui)
<!-- END META -->

> **功能**：在终端接入 DSH 会话，支持预设选择、消息展示和进程重启。

> **亮点**：恢复时先读会话选择，再按实际名单解析旧名，保留仍然可用的原名。[Q02](#research-q02)

> **主要限制**：已有轮次时保存的新默认值只影响今后选择，当前工具仍要另查。[Q02](#research-q02) ACP 仅支持续接时，历史可能不完整。[Q04](#research-q04)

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
  - [Q01 · 如何接回现有终端？](#detail-section-11)
  - [Q02 · 选择旧预设时提示证明什么？](#detail-section-12)
  - [Q03 · 如何验收更新后的工作会话？](#detail-section-13)
  - [Q04 · ACP 续接能否保证历史完整和切换成功？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：需在升级后恢复旧工作区并更换预设的终端用户。[Q01](#research-q01)

手动重开后逐项重配，容易漏看会话已有的选择。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 预设 | 切换工具组合 | 已开始的会话受限 |
| 消息 | 显示图片 | 依赖附件服务 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| 终端宿主 | 必需 | 接入会话 | 屏幕无法交接 |
| 预设服务 | 切换需要 | 重组工具 | 需保留当前配置 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 备份 | 用户记录旧会话 | 保存配置 |
| 切换 | 查看提示 | 区分默认与当前 |
| 恢复 | 重开检查工具 | 失败回退版本 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次使用 | 本机安装 | 核实服务 | 工时未知 |
| 持续使用 | 更新流量 | 核对预设 | 频率未知 |
| 失败恢复 | 版本存储 | 恢复配置 | 时间未知 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 兼容 | 名单解析 | 实际工具 |
| 更新 | 追踪早退 | 恢复率 |

> **思考**：已有轮次时保存的新默认值只影响今后选择，当前工具仍要另查。[Q02](#research-q02) ACP 仅支持续接时，历史可能不完整。[Q04](#research-q04)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：恢复时先读会话选择，再按实际名单解析旧名，保留仍然可用的原名。[Q02](#research-q02)

重组后写偏好失败仍会告警。 切换先读候选历史，原会话开始工作时放弃切换。恢复输入模式异常可能静默发生。[Q01](#research-q01) [Q04](#research-q04)

<a id="detail-section-5"></a>

### 1.4 主要限制

已有轮次时保存的新默认值只影响今后选择，当前工具仍要另查。[Q02](#research-q02) ACP 仅支持续接时，历史可能不完整。[Q04](#research-q04)

<a id="detail-section-6"></a>

### 1.5 使用建议

先比对只读会话的目录、末条消息及输入回显，再分别核对旧会话和新会话预设。缺失时回原后端查证。[Q03](#research-q03) [Q04](#research-q04)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

分支可读，实际恢复未测。

- 已检查：作者 README、包清单、源码路径 cordis.patch.yml、src/dsh-adapter/index.ts、src/dsh-adapter/backend/translate.ts、src/dsh-adapter/backends.ts、src/utils/terminalHandoff.ts、src/dsh-adapter/preset-resolution.ts、src/dsh-adapter/presets.ts、src/dsh-adapter/channel/model-actions.ts、src/update.ts、src/agent/session.ts、src/backends/acp/backend.ts、src/backends/acp/session.ts、src/dsh-adapter/channel/core/session-switch.ts 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：核查 DSH 预设和终端交接、ACP 历史加载与同后端切换。未实测具体后端。
- 下一步：按是否开始轮次、后端是否支持历史加载分组，记录漏项和核对时间。

**分析版本**

- **仓库**：[ccch1mneyyy/dsh-TUI](https://github.com/ccch1mneyyy/dsh-TUI)
- **版本号**：0.21.3（[固定提交 62060fb](https://github.com/ccch1mneyyy/dsh-TUI/tree/62060fb69fcc5195521cff413c572978799cf42b)）
- **版本日期**：2026-12-18（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

并列显示运行预设和未来默认或可降低重启误判。[Q03](#research-q03)

按是否开始轮次、后端是否支持历史加载分组，记录漏项和核对时间。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 141 | 33526 | — | — | 511718 |
| .mjs | source | 243 | 61127 | 48214 | 9963 | — |
| .js | source | 5 | 2632 | 1991 | 545 | — |
| .mjs | test | 6 | 1333 | 1217 | 28 | — |
| .mjs | example | 3 | 252 | 194 | 46 | — |
| .cjs | source | 5 | 486 | 329 | 135 | — |
| .ts | source | 2096 | 288279 | 203164 | 69076 | — |
| .tsx | source | 487 | 186821 | 146988 | 32579 | — |
| .ts | example | 4 | 753 | 558 | 143 | — |
| .js | example | 1 | 66 | 21 | 40 | — |
| .md | example | 1 | 39 | — | — | 383 |
| .mts | source | 2 | 168 | 120 | 39 | — |
| .ts | test | 5 | 292 | 173 | 102 | — |
| .js | test | 5 | 676 | 577 | 63 | — |

</details>

**活跃度**

[![Issue 未关闭 89](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=89&color=737b86&logo=github)](https://github.com/ccch1mneyyy/dsh-TUI/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 63](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=63&color=737b86&logo=github)](https://github.com/ccch1mneyyy/dsh-TUI/issues?q=is%3Aissue+created%3A2026-11-23T02%3A56%3A04.089Z..2026-12-23T02%3A56%3A04.089Z) [![近30天关闭 76](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=76&color=737b86&logo=github)](https://github.com/ccch1mneyyy/dsh-TUI/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-23T02%3A56%3A04.089Z..2026-12-23T02%3A56%3A04.089Z)



统计日期：2026-12-23。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：重开终端后怎样分别核实预设、历史与当前会话？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 如何接回现有终端？

**研究主题**：场景与需求、功能与机制、依赖、兼容与流程、贡献与相对优势

#### 完整回答

终端用户重开长会话时，需要知道当前屏幕接到了哪次工作。补丁要求工作区及多项终端服务。若启动入口已有屏幕，宿主行登记并接入该入口，否则加载独立实现并跟踪注销。消息转换还会借助附件服务还原图片。复用屏幕可免去另起界面，但接入动作本身不保证附件可读。后端借用终端时用锁串行处理，结束后尝试恢复显示或输入模式。Ink 退出备用屏幕若抛错会写调试日志，另一分支调用 setRawMode(true) 恢复原始输入模式若抛错则静默忽略。因此即使没有日志，子命令退出后还要核实终端能否继续输入。

#### 证据与依据

**依据 1 · 源码核查**：[cordis.patch.yml:456-460](https://github.com/ccch1mneyyy/dsh-TUI/blob/62060fb69fcc5195521cff413c572978799cf42b/cordis.patch.yml#L456-L460)

终端注入项。

```text
    - id: dsh-tui
      name: '@deepseek-harness-tui/dsh-tui'
      # The entry-level dependency augments the plugin's `agents` inject and
      # prevents startup Session creation from racing WorkspaceRegistry init.
      inject: [workspaceRegistry, agents, tuiWorkspaces, tuiScenes, tuiPanels, tuiDialogs, tuiStatus, tuiShortcuts, tuiRenderers, tuiThemes]
```

**依据 2 · 源码核查**：[src/dsh-adapter/index.ts:502-523](https://github.com/ccch1mneyyy/dsh-TUI/blob/62060fb69fcc5195521cff413c572978799cf42b/src/dsh-adapter/index.ts#L502-L523)

已有入口分支。

<details>
<summary>查看原文（22行）</summary>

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
```

</details>

**依据 3 · 源码核查**：[src/dsh-adapter/backend/translate.ts:394-399](https://github.com/ccch1mneyyy/dsh-TUI/blob/62060fb69fcc5195521cff413c572978799cf42b/src/dsh-adapter/backend/translate.ts#L394-L399)

消息图片来源。

```text
      ...base,
      blocks: content,
      source: 'user',
      text: firstTextOf(content),
      images: transcriptImagesOf(content, deps.attachments),
    }]
```

**依据 4 · 源码核查**：[src/dsh-adapter/backends.ts:79-86](https://github.com/ccch1mneyyy/dsh-TUI/blob/62060fb69fcc5195521cff413c572978799cf42b/src/dsh-adapter/backends.ts#L79-L86)

后端调用终端交接

```text
      return source
    },
    runTerminalCommand: async request => {
      const release = suppressEntrySignal('SIGINT')
      try {
        return await runTerminalHandoff(request.cwd === undefined ? { ...request, cwd } : request)
      } finally {
        release()
```

**依据 5 · 源码核查**：[src/utils/terminalHandoff.ts:173-230](https://github.com/ccch1mneyyy/dsh-TUI/blob/62060fb69fcc5195521cff413c572978799cf42b/src/utils/terminalHandoff.ts#L173-L230)

串行调用与清理分支

<details>
<summary>查看原文（58行）</summary>

```text
export function runTerminalHandoff(request: TerminalCommandRequest): Promise<TerminalCommandResult> {
  return withHandoffLock(async (): Promise<TerminalCommandResult> => {
    const ink =
      instances.get(process.stdout) ??
      (instances.size === 1 ? [...instances.values()][0] : undefined)

    let handedToInk = false
    let rawModeSuspended = false
    // Ctrl+C during an interactive terminal handoff reaches the whole console
    // process group while raw mode is suspended; absorb SIGINT in the parent
    // TUI until the child finishes so only the child handles the interrupt.
    const ignoreInterrupt = (): void => {}
    process.on('SIGINT', ignoreInterrupt)
    try {
      if (ink !== undefined) {
        // Mark before calling enter so a partial failure still gets an exit pass.
        handedToInk = true
        ink.enterAlternateScreen()
      } else if (
        process.stdin.isTTY === true
        && process.stdin.isRaw === true
        && typeof process.stdin.setRawMode === 'function'
      ) {
        try {
          process.stdin.setRawMode(false)
          rawModeSuspended = true
        } catch {
          // Best effort: non-interactive or revoked TTY still runs safely.
        }
      }

      const childEnv = buildTerminalHandoffEnv(request.env)
      return await spawnInherited(request, childEnv)
    } catch (error) {
      const detail = error instanceof Error ? error.message : String(error)
      logForDebugging(`dsh-tui: terminal handoff failed (${detail})`)
      return { code: null, signal: null }
    } finally {
      process.off('SIGINT', ignoreInterrupt)
      if (handedToInk) {
        try {
          ink?.exitAlternateScreen()
        } catch (error) {
          const detail = error instanceof Error ? error.message : String(error)
          logForDebugging(`dsh-tui: terminal handoff restore failed (${detail})`)
        }
      } else if (
        rawModeSuspended
        && process.stdin.isTTY === true
        && typeof process.stdin.setRawMode === 'function'
      ) {
        try {
          process.stdin.setRawMode(true)
        } catch {
          // Best effort restore.
        }
      }
    }
```

</details>

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 选择旧预设时提示证明什么？

**研究主题**：功能与机制、工程质量与复用、缺陷与关键质疑

#### 完整回答

恢复优先读最近选择事件，再看会话头。兼容名先查真实名单，同名可用时保留，缺失才尝试对应名称。自动挂载成功才排入迁移通知。手动切换另有两个结果。已有轮次开始记录时只保存将来的默认值；未开始时可重组、追加事件并更新界面，即使随后偏好写入失败，当前预设也可能已改变。应分别确认两个值。

#### 证据与依据

**依据 1 · 源码核查**：[src/dsh-adapter/preset-resolution.ts:42-54](https://github.com/ccch1mneyyy/dsh-TUI/blob/62060fb69fcc5195521cff413c572978799cf42b/src/dsh-adapter/preset-resolution.ts#L42-L54)

恢复顺序。

<details>
<summary>查看原文（13行）</summary>

```text
export function resolveRecordedPreset(session: {
  header: { agentPreset?: string }
  events: readonly { type: string; data: unknown }[]
}): string | undefined {
  for (let index = session.events.length - 1; index >= 0; index -= 1) {
    const event = session.events[index]
    if (event?.type !== 'agent-preset/selected') continue
    if (event.data === null || typeof event.data !== 'object') continue
    const selected = (event.data as { agentPreset?: unknown }).agentPreset
    if (typeof selected === 'string') return selected
  }
  return session.header.agentPreset
}
```

</details>

**依据 2 · 源码核查**：[src/dsh-adapter/preset-resolution.ts:64-83](https://github.com/ccch1mneyyy/dsh-TUI/blob/62060fb69fcc5195521cff413c572978799cf42b/src/dsh-adapter/preset-resolution.ts#L64-L83)

兼容名称和可用列表。

<details>
<summary>查看原文（20行）</summary>

```text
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

**依据 3 · 源码核查**：[src/dsh-adapter/presets.ts:106-122](https://github.com/ccch1mneyyy/dsh-TUI/blob/62060fb69fcc5195521cff413c572978799cf42b/src/dsh-adapter/presets.ts#L106-L122)

成功后登记提醒。

<details>
<summary>查看原文（17行）</summary>

```text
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
```

</details>

**依据 4 · 源码核查**：[src/dsh-adapter/channel/model-actions.ts:400-411](https://github.com/ccch1mneyyy/dsh-TUI/blob/62060fb69fcc5195521cff413c572978799cf42b/src/dsh-adapter/channel/model-actions.ts#L400-L411)

通知区分应用范围。

<details>
<summary>查看原文（12行）</summary>

```text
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
```

</details>

**依据 5 · 源码核查**：[src/dsh-adapter/channel/model-actions.ts:420-435](https://github.com/ccch1mneyyy/dsh-TUI/blob/62060fb69fcc5195521cff413c572978799cf42b/src/dsh-adapter/channel/model-actions.ts#L420-L435)

锁定与偏好失败。

<details>
<summary>查看原文（16行）</summary>

```text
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

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 如何验收更新后的工作会话？

**研究主题**：采用判断、效果与总成本、新假设与验证、缺陷与关键质疑

#### 完整回答

升级前留存配置、旧版本和会话编号。更新逻辑跟踪替代进程启动失败与早退。即使进程存活，仍需重开一条有历史的测试会话，对照预设事件、工具和图片，并新建空会话检查默认值。失败时保留日志，恢复版本和配置后再核对。可对照单条通知和并列显示两种预设的方案，比较误判次数与每次正确恢复耗时，若额外核对拖慢恢复则不采用。

#### 证据与依据

**依据 1 · 源码核查**：[src/update.ts:4836-4859](https://github.com/ccch1mneyyy/dsh-TUI/blob/62060fb69fcc5195521cff413c572978799cf42b/src/update.ts#L4836-L4859)

替代进程与异常。

<details>
<summary>查看原文（24行）</summary>

```text
      logRestartEvent(`${tag}: survival window passed, following the replacement until it exits`)
    }, 4000)
    timer.unref()
    child.once('error', error => {
      clearTimeout(timer)
      process.removeListener('SIGINT', ignoreInterrupt)
      logRestartEvent(`${tag}: spawn error`, { message: error.message })
      if (options.backend !== undefined) {
        // Nothing took the screen over: restore it before the notice.
        if (handoff) restoreHandoffScreen()
        // A spawn failure is a failed switch (yellow, with the safe-mode hint),
        // not a crash.
        logRestartEvent(handoffEventTag('failed'), { reason: 'spawn-error', message: error.message })
        writeHandoffNotice(
          formatHandoffNotice('failed', {
            name: options.backendName ?? options.backend,
            reason: 'spawn-error',
            safeHint: true,
            color: process.stderr.isTTY === true,
          }) + `\n${error.message}\n`,
        )
      } else {
        writeHandoffNotice(`dsh-tui: failed to spawn the restart: ${error.message}\n`)
      }
```

</details>

**依据 2 · 源码核查**：[src/dsh-adapter/channel/model-actions.ts:420-435](https://github.com/ccch1mneyyy/dsh-TUI/blob/62060fb69fcc5195521cff413c572978799cf42b/src/dsh-adapter/channel/model-actions.ts#L420-L435)

两种状态可能分离。

<details>
<summary>查看原文（16行）</summary>

```text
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

- 缺少终端重启样本。
  **影响**：无法承诺恢复比例。
  **进一步探讨**：分别记录老会话和新建会话的工具集合。

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · ACP 续接能否保证历史完整和切换成功？

**研究主题**：功能与机制、工程质量与复用、缺陷与关键质疑、依赖、兼容与流程

#### 完整回答

会话接口区分历史快照与实时订阅。ACP 同时支持加载和续接时，先用短连接加载历史，关闭后再用主连接续接。只支持续接时会跳过独立加载，因此恢复会话号也不能保证看见旧消息。只支持加载时由主连接加载，两项均不支持则报错。打开阶段加载失败会关闭主连接并传播错误。启动层针对不支持的 ACP 参数有备用参数重试，无法弥补后端缺少历史能力。

同一进程按当前后端和目标会话号预约位置，不能跨后端互换同名历史。目标被占用时直接返回，读取历史失败时尝试释放候选会话。若等待期间原会话开始工作，则放弃候选。采用时先绑定已读事件再释放原会话。应核对工作目录、历史末条消息及附件，缺失时回原后端核查，避免重复发送可能已执行的请求。

#### 证据与依据

**依据 1 · 源码核查**：[src/agent/session.ts:64-77](https://github.com/ccch1mneyyy/dsh-TUI/blob/62060fb69fcc5195521cff413c572978799cf42b/src/agent/session.ts#L64-L77)

历史快照与实时订阅

<details>
<summary>查看原文（14行）</summary>

```text
/** One live backend session. */
export interface AgentSession {
  readonly ref: AgentSessionRef
  readonly cwd: string
  readonly status: AgentSessionStatus
  readonly capabilities: SessionCapabilities
  /** Whether the backend accepts prompts while a turn is already running.
   *  Absent equals `'concurrent'`; `'serial'` marks sessions (such as ACP)
   *  that handle one prompt at a time so the channel queues follow-ups. */
  readonly inputConcurrency?: 'concurrent' | 'serial'
  /** The durable replay seed, in the same vocabulary as live events. */
  history(): Promise<readonly AgentEvent[]>
  /** Follow live events; returns the unsubscriber. */
  subscribe(listener: (batch: readonly AgentEvent[], meta: AgentEventMeta) => void): () => void
```

</details>

**依据 2 · 源码核查**：[src/backends/acp/backend.ts:292-315](https://github.com/ccch1mneyyy/dsh-TUI/blob/62060fb69fcc5195521cff413c572978799cf42b/src/backends/acp/backend.ts#L292-L315)

打开和参数回退

<details>
<summary>查看原文（24行）</summary>

```text
      const shared = discovery(command, version)
      const resolveLaunch = () => buildLaunch(command, cwd, shared, host)
      const firstLaunch = resolveLaunch()
      const startupStderr: string[] = []
      let session: AgentSession
      try {
        session = await openAcpSession(id, firstLaunch, target, host, spec.key, shared, {
          resolveLaunch,
          onStartupStderr: line => { startupStderr.push(line) },
        })
        if (hasAcpFlagFallback && shared.acpFlag === undefined) {
          const used = findAcpFlag(firstLaunch.args)
          if (used !== undefined) shared.acpFlag = used
        }
      } catch (error) {
        const attemptedFlag = hasAcpFlagFallback ? findAcpFlag(firstLaunch.args) : undefined
        if (attemptedFlag === undefined || !isUnsupportedAcpFlagError(error, startupStderr)) throw error
        const fallbackFlag: AcpCliFlag = attemptedFlag === '--acp' ? '--experimental-acp' : '--acp'
        const retryLaunch = buildLaunch(command, cwd, shared, host, fallbackFlag)
        session = await openAcpSession(id, retryLaunch, target, host, spec.key, shared, {
          resolveLaunch: () => buildLaunch(command, cwd, shared, host, fallbackFlag),
        })
        shared.acpFlag = fallbackFlag
      }
```

</details>

**依据 3 · 源码核查**：[src/backends/acp/session.ts:97-106](https://github.com/ccch1mneyyy/dsh-TUI/blob/62060fb69fcc5195521cff413c572978799cf42b/src/backends/acp/session.ts#L97-L106)

初始事件缓冲

<details>
<summary>查看原文（10行）</summary>

```text
  const publish = createAcpEventEmitter(listeners)
  const emit = (events: readonly AgentEvent[], wake: AgentEventMeta['wake'] = 'sync'): void => {
    if (events.length === 0) return
    for (const event of events) if (event.type === 'commands.changed') commands = event.commands
    if (!seeded) {
      history.push(...events)
      return
    }
    publish(events, { replay: false, wake })
  }
```

</details>

**依据 4 · 源码核查**：[src/backends/acp/session.ts:268-295](https://github.com/ccch1mneyyy/dsh-TUI/blob/62060fb69fcc5195521cff413c572978799cf42b/src/backends/acp/session.ts#L268-L295)

加载、续接与失败清理

<details>
<summary>查看原文（28行）</summary>

```text
    } else {
      const params = { sessionId: target.sessionId, cwd: target.cwd ?? host.cwd, mcpServers }
      // Replay ends, and the setup state applies, where the response arrives:
      // after the replayed updates and before any later notification.
      const loaded = (state: AcpSessionState): void => emit([...translator.replayEnd(), ...config.seed(state)])
      if (supportsAcpResume(init)) {
        if (init.agentCapabilities?.loadSession === true) {
          const replay = new AcpConnection(initialLaunch, { notification, request, stderr: line => handleStderr(initialLaunch, line), exit() {} })
          try {
            await initialize(replay)
            if (agy && savedMethod === 'gemini-api-key') await withTimeout(replay.request('authenticate', { methodId: savedMethod }), SETUP_TIMEOUT_MS, 'authenticate')
            await withTimeout(replay.request('session/load', params, loaded), SETUP_TIMEOUT_MS, 'session/load')
          } finally {
            await replay.close()
          }
        }
        // Fields the resume answer omits keep what the load (and later updates) set.
        await withTimeout(connection.request<AcpSessionState>('session/resume', params, state => emit(config.seed(state))), SETUP_TIMEOUT_MS, 'session/resume')
      } else {
        if (init.agentCapabilities?.loadSession !== true) throw new Error(`${backendId} cannot resume a saved session`)
        await withTimeout(connection.request('session/load', params, loaded), SETUP_TIMEOUT_MS, 'session/load')
      }
    }
  } catch (error) {
    await connection.close()
    if (isAcpAuthRequired(error)) throw new Error(acpText(host.locale(), agy ? 'agy-open-required' : 'auth-open-required'))
    if (agy && error instanceof Error) throw new Error(agyAuthStderr(initialLaunch, error.message))
    throw error
```

</details>

**依据 5 · 源码核查**：[src/backends/acp/session.ts:545-559](https://github.com/ccch1mneyyy/dsh-TUI/blob/62060fb69fcc5195521cff413c572978799cf42b/src/backends/acp/session.ts#L545-L559)

快照及订阅

<details>
<summary>查看原文（15行）</summary>

```text
  return {
    get ref() { return { backendId, sessionId } },
    cwd,
    get status() { return status },
    inputConcurrency: 'serial' as const,
    capabilities,
    history() {
      seeded = true
      return Promise.resolve([...history])
    },
    subscribe(listener) {
      listeners.add(listener)
      seeded = true
      return () => { listeners.delete(listener) }
    },
```

</details>

**依据 6 · 源码核查**：[src/dsh-adapter/channel/core/session-switch.ts:481-503](https://github.com/ccch1mneyyy/dsh-TUI/blob/62060fb69fcc5195521cff413c572978799cf42b/src/dsh-adapter/channel/core/session-switch.ts#L481-L503)

按当前后端预约

<details>
<summary>查看原文（23行）</summary>

```text
    resume: {
      plan(target) {
        let history: readonly AgentEvent[] = []
        let reservation: MountReservation | undefined
        const previousKey = boundKey()
        // Within one backend per process: the target is of the bound backend.
        const key = formatSessionRef({ backendId: deps.bound().ref.backendId, sessionId: target.sessionId })
        return {
          async reserve() {
            const reserved = await deps.mounts.reserve(key)
            if (reserved.ok) { reservation = reserved.reservation; return undefined }
            const text = mountFailureText(reserved)
            deps.notify(text, { color: 'error', timeoutMs: 8000 })
            return reserved.reason === 'occupied'
              ? { ok: false, reason: 'occupied', pid: reserved.holders[0] ?? 0 }
              : { ok: false, reason: 'failed', error: text }
          },
          async open() {
            const opened = await openWithHistory(() => deps.open({ kind: 'resume', sessionId: target.sessionId }))
            history = opened.history
            return opened.session
          },
          adopt: candidate => adoptWith(candidate, history),
```

</details>

**依据 7 · 源码核查**：[src/dsh-adapter/channel/core/session-switch.ts:434-456](https://github.com/ccch1mneyyy/dsh-TUI/blob/62060fb69fcc5195521cff413c572978799cf42b/src/dsh-adapter/channel/core/session-switch.ts#L434-L456)

预读失败与绑定

<details>
<summary>查看原文（23行）</summary>

```text
  const openWithHistory = async (open: () => Promise<AgentSession>): Promise<{ session: AgentSession; history: readonly AgentEvent[] }> => {
    const session = await open()
    try {
      return { session, history: await session.history() }
    } catch (error) {
      await session.dispose().catch(() => undefined)
      throw error
    }
  }
  const adoptWith = (candidate: AgentSession, history: readonly AgentEvent[]): string => {
    resetSessionProjection(state, deps.rowIds, deps.resetProjection, () => { deps.resetActivity?.(candidate) }, () => undefined)
    state.agentId = candidate.ref.sessionId
    state.sessionId = candidate.ref.sessionId
    state.backendCapabilities = deps.snapshotOf(candidate)
    // A placeholder whose startup open failed is retried by `/new`.
    state.ready = true
    state.startupFailure = undefined
    deps.resetControls()
    deps.attach?.(candidate)
    deps.bind(history)
    deps.touch?.(candidate.ref.sessionId)
    state.emit()
    return candidate.ref.sessionId
```

</details>

**依据 8 · 源码核查**：[src/dsh-adapter/channel/core/session-switch.ts:339-368](https://github.com/ccch1mneyyy/dsh-TUI/blob/62060fb69fcc5195521cff413c572978799cf42b/src/dsh-adapter/channel/core/session-switch.ts#L339-L368)

竞态与释放

<details>
<summary>查看原文（30行）</summary>

```text
      const refused = await plan.reserve?.()
      if (refused !== undefined) return refused
      if (!current()) return { ok: false, reason: 'cancelled' }
      let candidate: AgentSession
      try {
        candidate = await binding.prepare(adoption, () => plan.open())
      } catch (error) {
        return resumeFailed(current, error)
      }
      if (!current()) { await binding.abandon(candidate); return { ok: false, reason: 'cancelled' } }
      // The /new race rule: work that started on the bound session while
      // the other one was opening keeps its session.
      if (raced()) {
        await binding.abandon(candidate)
        if (current()) notify(t('resume-raced'), { color: 'warning', timeoutMs: 8000 })
        return { ok: false, reason: 'cancelled' }
      }
      const result = binding.adopt<ResumeResult>(candidate, adoption, (previous, disposePrevious) => {
        const previousSessionId = previous.session.ref.sessionId
        const tail = deps.state()
        tail.cwd = candidate.cwd
        tail.displayCwd = deps.describeWorkspace(candidate.cwd).description ?? candidate.cwd
        deps.resetIdeSelection()
        deps.clearStagedImages()
        const adopted = plan.adopt(candidate)
        disposePrevious('dispose')
        notifySessionSwitched(kind, adopted, previousSessionId)
        return { ok: true }
      })
      committed = true
```

</details>

#### 缺口

- 未实测 ACP 后端能力组合。
  **影响**：不能保证界面历史与原会话一致。
  **进一步探讨**：分别用仅加载、仅续接和两者都有的后端对照两轮只读会话，检查末条消息和切换时原会话的活动。

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)
