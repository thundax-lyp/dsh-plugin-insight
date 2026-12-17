# DSH TUI

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

源码版本：[6c1aaa8](https://github.com/ccch1mneyyy/dsh-TUI/tree/6c1aaa8a280df5fa3b11d00245ea40f2767076a5)

<!-- BEGIN META -->
[![GitHub ★ 9,140](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=9%2C140&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/ccch1mneyyy/dsh-TUI) [![npm 30d 67,220](https://img.shields.io/static/v1?label=npm+30d&message=67%2C220&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@deepseek-harness-tui/dsh-tui) [![最新发布 2026-12-15](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-15&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@deepseek-harness-tui/dsh-tui)
<!-- END META -->

> **功能**：在终端接入 DSH 会话，支持预设选择、消息展示和进程重启。

> **亮点**：恢复时先读会话选择，再按实际名单解析旧名，保留仍然可用的原名。[Q02](#research-q02)

> **主要限制**：已有轮次时保存的新默认值只影响今后选择，当前工具仍要另查。[Q02](#research-q02)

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

> **思考**：已有轮次时保存的新默认值只影响今后选择，当前工具仍要另查。[Q02](#research-q02)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：恢复时先读会话选择，再按实际名单解析旧名，保留仍然可用的原名。[Q02](#research-q02)

重组后写偏好失败仍会告警。

<a id="detail-section-5"></a>

### 1.4 主要限制

已有轮次时保存的新默认值只影响今后选择，当前工具仍要另查。[Q02](#research-q02)

<a id="detail-section-6"></a>

### 1.5 使用建议

旧会话和新会话各核对一次。[Q03](#research-q03)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

分支可读，实际恢复未测。

- 已检查：作者 README、包清单、源码路径 cordis.patch.yml、src/dsh-adapter/index.ts、src/dsh-adapter/backend/translate.ts、src/dsh-adapter/preset-resolution.ts、src/dsh-adapter/presets.ts、src/dsh-adapter/channel/model-actions.ts、src/update.ts 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：只看客户端静态实现。
- 下一步：按是否开始轮次分组。

**分析版本**

- **仓库**：[ccch1mneyyy/dsh-TUI](https://github.com/ccch1mneyyy/dsh-TUI)
- **版本号**：0.21.3（[固定提交 6c1aaa8](https://github.com/ccch1mneyyy/dsh-TUI/tree/6c1aaa8a280df5fa3b11d00245ea40f2767076a5)）
- **版本日期**：2026-12-15（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

并列显示运行预设和未来默认或可降低重启误判。[Q03](#research-q03)

按是否开始轮次分组。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 140 | 32692 | — | — | 498337 |
| .mjs | source | 242 | 61067 | 48160 | 9961 | — |
| .js | source | 5 | 2628 | 1987 | 545 | — |
| .mjs | test | 6 | 1333 | 1217 | 28 | — |
| .mjs | example | 3 | 252 | 194 | 46 | — |
| .cjs | source | 5 | 486 | 329 | 135 | — |
| .ts | source | 1911 | 268684 | 187021 | 66786 | — |
| .tsx | source | 485 | 185535 | 145842 | 32502 | — |
| .ts | example | 4 | 753 | 558 | 143 | — |
| .js | example | 1 | 66 | 21 | 40 | — |
| .md | example | 1 | 39 | — | — | 383 |
| .mts | source | 2 | 168 | 120 | 39 | — |
| .ts | test | 5 | 291 | 172 | 102 | — |
| .js | test | 5 | 676 | 577 | 63 | — |

</details>

**活跃度**

[![Issue 未关闭 73](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=73&color=737b86&logo=github)](https://github.com/ccch1mneyyy/dsh-TUI/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 50](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=50&color=737b86&logo=github)](https://github.com/ccch1mneyyy/dsh-TUI/issues?q=is%3Aissue+created%3A2026-11-17T12%3A21%3A53.800Z..2026-12-17T12%3A21%3A53.800Z) [![近30天关闭 83](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=83&color=737b86&logo=github)](https://github.com/ccch1mneyyy/dsh-TUI/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-17T12%3A21%3A53.800Z..2026-12-17T12%3A21%3A53.800Z)



统计日期：2026-12-17。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：重开终端后怎样判断预设迁移成功？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 如何接回现有终端？

**研究主题**：场景与需求、功能与机制、依赖、兼容与流程、贡献与相对优势

#### 完整回答

终端用户重开长会话时，需要知道当前屏幕接到了哪次工作。补丁要求工作区及多项终端服务。若启动入口已有屏幕，宿主行登记并接入该入口，否则加载独立实现并跟踪注销。消息转换还会借助附件服务还原图片。复用屏幕可免去另起界面，但接入动作本身不保证附件可读。

#### 证据与依据

**依据 1 · 源码核查**：[cordis.patch.yml:456-460](https://github.com/ccch1mneyyy/dsh-TUI/blob/6c1aaa8a280df5fa3b11d00245ea40f2767076a5/cordis.patch.yml#L456-L460)

终端注入项。

```text
    - id: dsh-tui
      name: '@deepseek-harness-tui/dsh-tui'
      # The entry-level dependency augments the plugin's `agents` inject and
      # prevents startup Session creation from racing WorkspaceRegistry init.
      inject: [workspaceRegistry, agents, tuiWorkspaces, tuiScenes, tuiPanels, tuiDialogs, tuiStatus, tuiShortcuts, tuiRenderers, tuiThemes]
```

**依据 2 · 源码核查**：[src/dsh-adapter/index.ts:502-523](https://github.com/ccch1mneyyy/dsh-TUI/blob/6c1aaa8a280df5fa3b11d00245ea40f2767076a5/src/dsh-adapter/index.ts#L502-L523)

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

**依据 3 · 源码核查**：[src/dsh-adapter/backend/translate.ts:394-399](https://github.com/ccch1mneyyy/dsh-TUI/blob/6c1aaa8a280df5fa3b11d00245ea40f2767076a5/src/dsh-adapter/backend/translate.ts#L394-L399)

消息图片来源。

```text
      ...base,
      blocks: content,
      source: 'user',
      text: firstTextOf(content),
      images: transcriptImagesOf(content, deps.attachments),
    }]
```

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 选择旧预设时提示证明什么？

**研究主题**：功能与机制、工程质量与复用、缺陷与关键质疑

#### 完整回答

恢复优先读最近选择事件，再看会话头。兼容名先查真实名单，同名可用时保留，缺失才尝试对应名称。自动挂载成功才排入迁移通知。手动切换另有两个结果。已有轮次开始记录时只保存将来的默认值；未开始时可重组、追加事件并更新界面，即使随后偏好写入失败，当前预设也可能已改变。应分别确认两个值。

#### 证据与依据

**依据 1 · 源码核查**：[src/dsh-adapter/preset-resolution.ts:42-54](https://github.com/ccch1mneyyy/dsh-TUI/blob/6c1aaa8a280df5fa3b11d00245ea40f2767076a5/src/dsh-adapter/preset-resolution.ts#L42-L54)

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

**依据 2 · 源码核查**：[src/dsh-adapter/preset-resolution.ts:64-83](https://github.com/ccch1mneyyy/dsh-TUI/blob/6c1aaa8a280df5fa3b11d00245ea40f2767076a5/src/dsh-adapter/preset-resolution.ts#L64-L83)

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

**依据 3 · 源码核查**：[src/dsh-adapter/presets.ts:106-122](https://github.com/ccch1mneyyy/dsh-TUI/blob/6c1aaa8a280df5fa3b11d00245ea40f2767076a5/src/dsh-adapter/presets.ts#L106-L122)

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

**依据 4 · 源码核查**：[src/dsh-adapter/channel/model-actions.ts:400-411](https://github.com/ccch1mneyyy/dsh-TUI/blob/6c1aaa8a280df5fa3b11d00245ea40f2767076a5/src/dsh-adapter/channel/model-actions.ts#L400-L411)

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

**依据 5 · 源码核查**：[src/dsh-adapter/channel/model-actions.ts:420-435](https://github.com/ccch1mneyyy/dsh-TUI/blob/6c1aaa8a280df5fa3b11d00245ea40f2767076a5/src/dsh-adapter/channel/model-actions.ts#L420-L435)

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

**依据 1 · 源码核查**：[src/update.ts:4836-4859](https://github.com/ccch1mneyyy/dsh-TUI/blob/6c1aaa8a280df5fa3b11d00245ea40f2767076a5/src/update.ts#L4836-L4859)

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

**依据 2 · 源码核查**：[src/dsh-adapter/channel/model-actions.ts:420-435](https://github.com/ccch1mneyyy/dsh-TUI/blob/6c1aaa8a280df5fa3b11d00245ea40f2767076a5/src/dsh-adapter/channel/model-actions.ts#L420-L435)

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

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)
