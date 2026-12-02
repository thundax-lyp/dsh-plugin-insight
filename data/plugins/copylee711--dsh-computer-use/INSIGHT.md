# DSH Computer Use

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

源码版本：[f6d1357](https://github.com/copylee711/dsh-computer-use/tree/f6d135732a1da258d912ab49681632c1a7a2e16d)

<!-- BEGIN META -->
[![GitHub ★ 52](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=52&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/copylee711/dsh-computer-use) [![npm 30d 11,040](https://img.shields.io/static/v1?label=npm+30d&message=11%2C040&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@copylee/dsh-computer-use) [![最新发布 2026-11-21](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-21&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@copylee/dsh-computer-use)
<!-- END META -->

> **功能**：在 Windows 的独立测试桌面提供授权的界面观察、控制及人工接管。

> **亮点**：[Q01](#research-q01) 截图和具名控件进入同一会话，租约协调控制。

> **主要限制**：[Q02](#research-q02) 已执行动作、取消、应用许可与画面状态有何差别？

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
  - [Q01 · 对独立 Windows 测试桌面，新增机制改变了什么？](#detail-section-11)
  - [Q02 · 授权、接管和失败后的界面状态怎样判？](#detail-section-12)
  - [Q03 · 怎样观察，什么条件下立即恢复人工？](#detail-section-13)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：[Q01](#research-q01) 自有 Windows 桌面需重复核对可见界面。

人工操作并回报界面结果。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 界面核对 | 截图和命名控件 | 需要独立测试桌面 |
| 接管 | 停止和复核 | 已执行状态须人工确认 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| 独立 Windows 测试环境 | 是 | 原生工具运行 | 人工测试 |
| 宿主和应用授权 | 是 | 控制可审计 | 停止输入 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 比较 | 自有只读 GUI 结果 | 人工可确认 |
| 退出 | 停止后检查状态 | 人工接管 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 试用 | Windows 测试资源 | 验证权限和界面 | 未量化 |
| 退出 | 原生助手及会话 | 检查当前状态 | 未验 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 操作 | 有位置与元素回执 | 真实命中率 |
| 释放 | 租约结束 | 实际人工接管 |

> **思考**：[Q02](#research-q02) 已执行动作、取消、应用许可与画面状态有何差别？

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01) 截图和具名控件进入同一会话，租约协调控制。

区分桌面租约、访问检查和外部状态。

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q02](#research-q02) 已执行动作、取消、应用许可与画面状态有何差别？

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q03](#research-q03) 独立可逆 GUI 测试先观察。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定源码核查，Windows 实际运行与退出未验。

- 已检查：作者 README、包清单、源码路径 package.json、src/access.ts、src/index.ts、src/lease.ts、src/tools.ts 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定插件，仅正常授权、可逆本机 UI 工作。
- 下一步：仅固定源码静读。

**分析版本**

- **仓库**：[copylee711/dsh-computer-use](https://github.com/copylee711/dsh-computer-use)
- **版本号**：0.13.0（[固定提交 f6d1357](https://github.com/copylee711/dsh-computer-use/tree/f6d135732a1da258d912ab49681632c1a7a2e16d)）
- **版本日期**：2026-12-02（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q03](#research-q03) 输入前确认目标并序列化能降低测试误操作。

仅固定源码静读。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 19 | 656 | — | — | 15301 |
| .mjs | source | 5 | 604 | 543 | 42 | — |
| .ts | source | 36 | 8469 | 7119 | 781 | — |
| .ts | test | 17 | 2695 | 2381 | 72 | — |

</details>

**活跃度**

[![Issue 未关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/copylee711/dsh-computer-use/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 11](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=11&color=737b86&logo=github)](https://github.com/copylee711/dsh-computer-use/issues?q=is%3Aissue+created%3A2026-11-02T04%3A21%3A16.756Z..2026-12-02T04%3A21%3A16.756Z) [![近30天关闭 11](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=11&color=737b86&logo=github)](https://github.com/copylee711/dsh-computer-use/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-02T04%3A21%3A16.756Z..2026-12-02T04%3A21%3A16.756Z)



统计日期：2026-12-02。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：以旧 3760a60159de5a79d514329d5e676635b6e38348 Q01–Q05 对照固定 f6d135732a1da258d912ab49681632c1a7a2e16d，核对窗口观察、输入约束、并发与人工接管。

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 对独立 Windows 测试桌面，新增机制改变了什么？

**研究主题**：场景与需求、贡献与相对优势、功能与机制

#### 完整回答

DSH 可在授权测试桌面获取截图和命名控件，记录低影响操作。新版以机器桌面租约把部分重叠调用串行化，减少不同会话抢占窗口，宿主空闲或销毁释放。真正完成仍以观察实际测试桌面为准。

#### 证据与依据

**依据 1 · 源码核查**：[src/index.ts:261-280](https://github.com/copylee711/dsh-computer-use/blob/f6d135732a1da258d912ab49681632c1a7a2e16d/src/index.ts#L261-L280)

Windows 宿主及原生控制

<details>
<summary>查看原文（20行）</summary>

```text
export function apply(ctx: Context, config: Config = {}): void {
  if (process.platform !== 'win32') {
    ctx.logger.warn('dsh-computer-use only supports Windows; no tools registered.')
    return
  }
  const settings = (): Settings => {
    const resolved = resolveConfig(config)
    const port = ctx.get('webServer')?.port
    if (!resolved.harnessUrl && port) resolved.harnessUrl = `http://127.0.0.1:${port}`
    return resolved
  }
  const log = (message: string): void => ctx.logger.info(message)
  // Commands that koffi can take run in-process (no exe for Smart App Control to refuse); the rest go to the C# helper.
  const helper = new NativeHelper(new HelperClient(message => ctx.logger.warn(message)), message => ctx.logger.warn(message), () => settings().nativeHelper)
  const access = new AccessControl()
  const iconPath = helperAssetPath('deepseek-white.png')
  const overlay = new OverlayController(helper, settings, log, iconPath)
  const computer = new Computer(helper, access, overlay, settings)
  overlay.onRelease = () => computer.releaseHeld()
  ctx.effect(() => () => {
```

</details>

**依据 2 · 源码核查**：[src/index.ts:337-344](https://github.com/copylee711/dsh-computer-use/blob/f6d135732a1da258d912ab49681632c1a7a2e16d/src/index.ts#L337-L344)

宿主登记模型工具

```text
        signal: exec.signal,
        vision: await supportsVision(exec.agent, exec.signal),
        autoApprove: exec.agent !== undefined && approvalPolicy(exec.agent) === 'never',
      }
    },
  })
  for (const tool of tools) ctx.effect(() => ctx.tools.register(tool), `computer-use: tool ${tool.name}`)
  const OWN_TOOLS = new Set(tools.map(tool => tool.name))
```

**依据 3 · 源码核查**：[src/lease.ts:110-134](https://github.com/copylee711/dsh-computer-use/blob/f6d135732a1da258d912ab49681632c1a7a2e16d/src/lease.ts#L110-L134)

新租约内串行及基础取消

<details>
<summary>查看原文（25行）</summary>

```text
  /** Run `fn` exclusively under `session`'s desktop lease, serializing overlapping calls. */
  async withLease<T>(session: string, signal: AbortSignal | undefined, fn: () => Promise<T>): Promise<T> {
    await this.acquire(session, signal)
    const run = async (): Promise<T> => {
      try {
        if (signal?.aborted) throw new Error('Cancelled.')
        return await fn()
      } finally {
        if (this.holder && this.holder.session === session) {
          this.holder.activeCalls = Math.max(0, this.holder.activeCalls - 1)
          this.holder.lastActiveAt = Date.now()
          if (this.holder.activeCalls === 0) this.expireIfIdle()
        }
      }
    }
    const prev = this.tail
    let releaseTail!: () => void
    this.tail = new Promise<void>(r => { releaseTail = r })
    await prev
    try {
      return await run()
    } finally {
      releaseTail()
    }
  }
```

</details>

**依据 4 · 源码核查**：[src/index.ts:512-537](https://github.com/copylee711/dsh-computer-use/blob/f6d135732a1da258d912ab49681632c1a7a2e16d/src/index.ts#L512-L537)

空闲及销毁时释放租约和会话许可

<details>
<summary>查看原文（26行）</summary>

```text
  // Hide the overlay when the controlling agent stops running.
  ctx.on('agent/status', ({ agent, status }) => {
    const target = agent as unknown as AgentLike
    if (status === 'running') computer.resetLook()
    if (status === 'idle') {
      overlay.forgetResume(agent)
      computer.lease.release(target.session.id)
    }
    if (status === 'idle' && computer.clipboardAgent === (agent as unknown)) {
      computer.clipboardAgent = undefined
      void helper.call('clipboard_restore').catch(() => {})
    }
    if (status === 'idle' && overlay.controller === (agent as unknown)) void overlay.end(agent as unknown as CancellableAgent)
  })
  ctx.on('agent/disposed', ({ agent }) => {
    const target = agent as unknown as AgentLike
    const dispose = restricted.get(target)
    if (dispose) {
      restricted.delete(target)
      try { dispose() } catch { /* already disposed */ }
    }
    overlay.forgetResume(agent)
    computer.lease.release(target.session.id)
    access.forget(target.session.id)
    if (overlay.controller === (agent as unknown)) void overlay.end()
  })
```

</details>

**依据 5 · 源码核查**：[src/tools.ts:489-517](https://github.com/copylee711/dsh-computer-use/blob/f6d135732a1da258d912ab49681632c1a7a2e16d/src/tools.ts#L489-L517)

界面观测带应用读取判断

<details>
<summary>查看原文（29行）</summary>

```text
      const call = await host.context(exec)
      const { hwnd, diff, marks, include_text: includeText, max, text, ocr, cdp, tail } = args as { hwnd?: number; diff?: boolean; marks?: boolean; include_text?: boolean; max?: number; text?: boolean; ocr?: boolean; cdp?: boolean; tail?: number }
      return computer.lease.withLease(call.session, call.signal, async () => {
        const targetWin = hwnd === undefined
          ? await computer.foreground().catch(() => undefined)
          : (await computer.windows().catch(() => [])).find(w => w.hwnd === hwnd)
        if (targetWin) computer.assertReadable(call, targetWin, 'read UI elements of')

        if (marks === true) {
          const { window: win, elements, shot } = await computer.marks(hwnd, max ?? 120)
          if (win.exe) computer.assertReadable(call, win as WindowInfo, 'read UI elements of')
          const lines: string[] = []
          for (const [index, el] of elements.entries()) {
            const num = el.mark ?? index + 1
            const center = await computer.toModel({ x: el.x + el.width / 2, y: el.y + el.height / 2 })
            const flags = [el.password ? 'password' : '', el.value !== undefined ? `value="${el.value}"` : '', el.checked !== undefined ? (el.checked ? 'checked' : 'unchecked') : '', el.disabled ? 'disabled' : '', el.editable ? 'editable' : ''].filter(Boolean).join(' ')
            lines.push(`[#${num}] ${el.role} "${el.name}" @ (${center.x}, ${center.y})${flags ? ` ${flags}` : ''}`)
          }
          const head = `${win.exe ?? 'window'} — "${String(win.title ?? '').slice(0, 80)}": ${elements.length} Set-of-Marks elements (use target "#<number>" to click or type; marks expire after the next action or window change).`
          return withShot(host, lines.length ? `${head}\n${lines.join('\n')}` : head, shot, call)
        }
        if (cdp === true) {
          const s = computer.settings()
          if (!s.cdpEnabled && s.cdpPort <= 0) {
            return { text: 'Chromium CDP fast-lane is disabled in settings (cdpEnabled: false). Enable it in plugin settings or use ui_elements without cdp / ui_elements({ marks: true }).' }
          }
          const fg = targetWin ?? await computer.foreground().catch(() => undefined)
          if (fg) computer.assertReadable(call, fg, 'read browser DOM of', true)
          const snap = await readCdpElements({
```

</details>

#### 缺口

- 未运行 Windows 或 helper
  **影响**：并发和显示质量未知
  **进一步探讨**：在独立测试机比较人工任务及控制释放

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 授权、接管和失败后的界面状态怎样判？

**研究主题**：工程质量与复用、依赖、兼容与流程、缺陷与关键质疑

#### 完整回答

批次是连续动作，取消时可释放残余控制但已经执行的动作没有统一回滚。界面读、操作和宿主敏感应用限制按访问层判定，租约调度桌面控制，不能将租约或会话许可当 OS 资源隔离。仍应检查目标窗口身份及实际界面，无法确认时切回人工作业。

#### 证据与依据

**依据 1 · 源码核查**：[src/lease.ts:110-134](https://github.com/copylee711/dsh-computer-use/blob/f6d135732a1da258d912ab49681632c1a7a2e16d/src/lease.ts#L110-L134)

新租约内串行及基础取消

<details>
<summary>查看原文（25行）</summary>

```text
  /** Run `fn` exclusively under `session`'s desktop lease, serializing overlapping calls. */
  async withLease<T>(session: string, signal: AbortSignal | undefined, fn: () => Promise<T>): Promise<T> {
    await this.acquire(session, signal)
    const run = async (): Promise<T> => {
      try {
        if (signal?.aborted) throw new Error('Cancelled.')
        return await fn()
      } finally {
        if (this.holder && this.holder.session === session) {
          this.holder.activeCalls = Math.max(0, this.holder.activeCalls - 1)
          this.holder.lastActiveAt = Date.now()
          if (this.holder.activeCalls === 0) this.expireIfIdle()
        }
      }
    }
    const prev = this.tail
    let releaseTail!: () => void
    this.tail = new Promise<void>(r => { releaseTail = r })
    await prev
    try {
      return await run()
    } finally {
      releaseTail()
    }
  }
```

</details>

**依据 2 · 源码核查**：[src/index.ts:512-537](https://github.com/copylee711/dsh-computer-use/blob/f6d135732a1da258d912ab49681632c1a7a2e16d/src/index.ts#L512-L537)

空闲及销毁时释放租约和会话许可

<details>
<summary>查看原文（26行）</summary>

```text
  // Hide the overlay when the controlling agent stops running.
  ctx.on('agent/status', ({ agent, status }) => {
    const target = agent as unknown as AgentLike
    if (status === 'running') computer.resetLook()
    if (status === 'idle') {
      overlay.forgetResume(agent)
      computer.lease.release(target.session.id)
    }
    if (status === 'idle' && computer.clipboardAgent === (agent as unknown)) {
      computer.clipboardAgent = undefined
      void helper.call('clipboard_restore').catch(() => {})
    }
    if (status === 'idle' && overlay.controller === (agent as unknown)) void overlay.end(agent as unknown as CancellableAgent)
  })
  ctx.on('agent/disposed', ({ agent }) => {
    const target = agent as unknown as AgentLike
    const dispose = restricted.get(target)
    if (dispose) {
      restricted.delete(target)
      try { dispose() } catch { /* already disposed */ }
    }
    overlay.forgetResume(agent)
    computer.lease.release(target.session.id)
    access.forget(target.session.id)
    if (overlay.controller === (agent as unknown)) void overlay.end()
  })
```

</details>

**依据 3 · 源码核查**：[src/access.ts:182-215](https://github.com/copylee711/dsh-computer-use/blob/f6d135732a1da258d912ab49681632c1a7a2e16d/src/access.ts#L182-L215)

读取、宿主自保护与应用访问

<details>
<summary>查看原文（34行）</summary>

```text
   * Always blocks DeepSeek Harness and blocked apps (password managers, user-blocked apps).
   * When `requireGrant` is true (e.g. CDP DOM inspection or clipboard read), also enforces
   * per-app session grants.
   */
  readDenial(session: string, win: WindowLike | undefined, mode: AccessMode, blocked: readonly string[], action: string, requireGrant = false): string | undefined {
    if (!win || win.exe === '') return undefined
    const label = `${win.exe}${win.title ? ` ("${win.title.slice(0, 60)}")` : ''}`
    if (isHostWindow(win)) {
      return `Refused to ${action} ${label}: that is the DeepSeek Harness window itself.`
    }
    if ([...DEFAULT_BLOCKED, ...blocked].some(name => appMatches(name, win))) {
      return `Refused to ${action} ${label}: this app is blocked for computer use in the plugin settings.`
    }
    if (!requireGrant || mode === 'allow-all' || this.isGranted(session, win)) return undefined
    return `Refused to ${action} ${label}: the app is not granted for this session. Call request_access with this app's name first (granted so far: ${this.granted(session).join(', ') || 'none'}).`
  }

  /**
   * Why input may not go to `win`, or undefined when it may. `action` is a
   * short verb for the message ("click", "type into").
   */
  denial(session: string, win: WindowLike | undefined, mode: AccessMode, blocked: readonly string[], action: string): string | undefined {
    if (!win || win.exe === '') return undefined // desktop background, secure desktop or an elevated window we cannot inspect
    const label = `${win.exe}${win.title ? ` ("${win.title.slice(0, 60)}")` : ''}`
    if (isHostWindow(win)) {
      return `Refused to ${action} ${label}: that is the DeepSeek Harness window you are chatting through. Bring the target app to the front first (open_application or windows focus), or minimize DeepSeek Harness.`
    }
    if ([...DEFAULT_BLOCKED, ...blocked].some(name => appMatches(name, win))) {
      return `Refused to ${action} ${label}: this app is blocked for computer use in the plugin settings. Ask the user to do this step themselves.`
    }
    if (mode === 'allow-all' || this.isGranted(session, win)) return undefined
    return `Refused to ${action} ${label}: the app is not granted for this session. Call request_access with this app's name first (granted so far: ${this.granted(session).join(', ') || 'none'}).`
  }
}
```

</details>

**依据 4 · 源码核查**：[src/tools.ts:489-517](https://github.com/copylee711/dsh-computer-use/blob/f6d135732a1da258d912ab49681632c1a7a2e16d/src/tools.ts#L489-L517)

界面观测带应用读取判断

<details>
<summary>查看原文（29行）</summary>

```text
      const call = await host.context(exec)
      const { hwnd, diff, marks, include_text: includeText, max, text, ocr, cdp, tail } = args as { hwnd?: number; diff?: boolean; marks?: boolean; include_text?: boolean; max?: number; text?: boolean; ocr?: boolean; cdp?: boolean; tail?: number }
      return computer.lease.withLease(call.session, call.signal, async () => {
        const targetWin = hwnd === undefined
          ? await computer.foreground().catch(() => undefined)
          : (await computer.windows().catch(() => [])).find(w => w.hwnd === hwnd)
        if (targetWin) computer.assertReadable(call, targetWin, 'read UI elements of')

        if (marks === true) {
          const { window: win, elements, shot } = await computer.marks(hwnd, max ?? 120)
          if (win.exe) computer.assertReadable(call, win as WindowInfo, 'read UI elements of')
          const lines: string[] = []
          for (const [index, el] of elements.entries()) {
            const num = el.mark ?? index + 1
            const center = await computer.toModel({ x: el.x + el.width / 2, y: el.y + el.height / 2 })
            const flags = [el.password ? 'password' : '', el.value !== undefined ? `value="${el.value}"` : '', el.checked !== undefined ? (el.checked ? 'checked' : 'unchecked') : '', el.disabled ? 'disabled' : '', el.editable ? 'editable' : ''].filter(Boolean).join(' ')
            lines.push(`[#${num}] ${el.role} "${el.name}" @ (${center.x}, ${center.y})${flags ? ` ${flags}` : ''}`)
          }
          const head = `${win.exe ?? 'window'} — "${String(win.title ?? '').slice(0, 80)}": ${elements.length} Set-of-Marks elements (use target "#<number>" to click or type; marks expire after the next action or window change).`
          return withShot(host, lines.length ? `${head}\n${lines.join('\n')}` : head, shot, call)
        }
        if (cdp === true) {
          const s = computer.settings()
          if (!s.cdpEnabled && s.cdpPort <= 0) {
            return { text: 'Chromium CDP fast-lane is disabled in settings (cdpEnabled: false). Enable it in plugin settings or use ui_elements without cdp / ui_elements({ marks: true }).' }
          }
          const fg = targetWin ?? await computer.foreground().catch(() => undefined)
          if (fg) computer.assertReadable(call, fg, 'read browser DOM of', true)
          const snap = await readCdpElements({
```

</details>

**依据 5 · 源码核查**：[src/tools.ts:208-237](https://github.com/copylee711/dsh-computer-use/blob/f6d135732a1da258d912ab49681632c1a7a2e16d/src/tools.ts#L208-L237)

批次回执与中断处理

<details>
<summary>查看原文（30行）</summary>

```text
      return computer.lease.withLease(call.session, call.signal, async () => {
      let zoomed: Shot | 'unchanged' | undefined
      let endedWithZoom = false
      const lines: string[] = []
      let failure: string | undefined
      for (const [index, input] of actions.entries()) {
        if (input.action === 'screenshot' || (input.action === 'zoom' && index !== actions.length - 1)) {
          failure = `#${index + 1} ${input.action}: ${input.action === 'zoom' ? 'only allowed as the last action of a batch' : 'not allowed in a batch'}.`
          break
        }
        try {
          const stepStart = Date.now()
          // The zoom is of what the earlier actions left on screen, once it has settled.
          if (input.action === 'zoom' && index > 0) await computer.settle(call.signal)
          const outcome = await computer.run(input, call)
          if (input.action === 'zoom') { endedWithZoom = true; zoomed = outcome.image }
          if (outcome.skipped) { failure = `#${index + 1} ${input.action} skipped: ${outcome.text}`; break }
          lines.push(`#${index + 1} ${outcome.text}`)
          await sleep(60, undefined, { signal: call.signal })
          if (computer.settings().pauseOnUserInput && (computer.overlay.userTypedSince(stepStart - 1) || computer.overlay.hasUserActions?.())) {
            const notes = await computer.drainUserActionNotes()
            const kind = notes ? 'intervened with mouse/keyboard' : 'typed on the keyboard'
            failure = `#${index + 1} done, but the user ${kind} meanwhile; remaining actions stopped.${notes} Re-check the screen before continuing.`
            break
          }
        } catch (error) {
          if (call.signal.aborted) { await computer.releaseHeld(); throw error }
          failure = `#${index + 1} ${input.action} failed: ${error instanceof Error ? error.message : String(error)}`
          break
        }
```

</details>

#### 缺口

- 未验多会话、窗口判定和取消
  **影响**：不能迁入真实业务桌面
  **进一步探讨**：低影响自有样本验证控制和停止后的界面

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 怎样观察，什么条件下立即恢复人工？

**研究主题**：效果与总成本、采用判断、新假设与验证

#### 完整回答

需要重复检查自有 Windows 测试桌面的开发者可先观察可逆、无账号内容的任务。相比人工操作，工具把具名控件与截图反馈送回会话，并串行桌面控制。若身份不清、焦点变化后未停或执行结果不能确认，立即停止并由人检查实际屏幕和恢复。

#### 证据与依据

**依据 1 · 源码核查**：[src/lease.ts:110-134](https://github.com/copylee711/dsh-computer-use/blob/f6d135732a1da258d912ab49681632c1a7a2e16d/src/lease.ts#L110-L134)

新租约内串行及基础取消

<details>
<summary>查看原文（25行）</summary>

```text
  /** Run `fn` exclusively under `session`'s desktop lease, serializing overlapping calls. */
  async withLease<T>(session: string, signal: AbortSignal | undefined, fn: () => Promise<T>): Promise<T> {
    await this.acquire(session, signal)
    const run = async (): Promise<T> => {
      try {
        if (signal?.aborted) throw new Error('Cancelled.')
        return await fn()
      } finally {
        if (this.holder && this.holder.session === session) {
          this.holder.activeCalls = Math.max(0, this.holder.activeCalls - 1)
          this.holder.lastActiveAt = Date.now()
          if (this.holder.activeCalls === 0) this.expireIfIdle()
        }
      }
    }
    const prev = this.tail
    let releaseTail!: () => void
    this.tail = new Promise<void>(r => { releaseTail = r })
    await prev
    try {
      return await run()
    } finally {
      releaseTail()
    }
  }
```

</details>

**依据 2 · 源码核查**：[src/index.ts:512-537](https://github.com/copylee711/dsh-computer-use/blob/f6d135732a1da258d912ab49681632c1a7a2e16d/src/index.ts#L512-L537)

空闲及销毁时释放租约和会话许可

<details>
<summary>查看原文（26行）</summary>

```text
  // Hide the overlay when the controlling agent stops running.
  ctx.on('agent/status', ({ agent, status }) => {
    const target = agent as unknown as AgentLike
    if (status === 'running') computer.resetLook()
    if (status === 'idle') {
      overlay.forgetResume(agent)
      computer.lease.release(target.session.id)
    }
    if (status === 'idle' && computer.clipboardAgent === (agent as unknown)) {
      computer.clipboardAgent = undefined
      void helper.call('clipboard_restore').catch(() => {})
    }
    if (status === 'idle' && overlay.controller === (agent as unknown)) void overlay.end(agent as unknown as CancellableAgent)
  })
  ctx.on('agent/disposed', ({ agent }) => {
    const target = agent as unknown as AgentLike
    const dispose = restricted.get(target)
    if (dispose) {
      restricted.delete(target)
      try { dispose() } catch { /* already disposed */ }
    }
    overlay.forgetResume(agent)
    computer.lease.release(target.session.id)
    access.forget(target.session.id)
    if (overlay.controller === (agent as unknown)) void overlay.end()
  })
```

</details>

**依据 3 · 源码核查**：[src/tools.ts:489-517](https://github.com/copylee711/dsh-computer-use/blob/f6d135732a1da258d912ab49681632c1a7a2e16d/src/tools.ts#L489-L517)

界面观测带应用读取判断

<details>
<summary>查看原文（29行）</summary>

```text
      const call = await host.context(exec)
      const { hwnd, diff, marks, include_text: includeText, max, text, ocr, cdp, tail } = args as { hwnd?: number; diff?: boolean; marks?: boolean; include_text?: boolean; max?: number; text?: boolean; ocr?: boolean; cdp?: boolean; tail?: number }
      return computer.lease.withLease(call.session, call.signal, async () => {
        const targetWin = hwnd === undefined
          ? await computer.foreground().catch(() => undefined)
          : (await computer.windows().catch(() => [])).find(w => w.hwnd === hwnd)
        if (targetWin) computer.assertReadable(call, targetWin, 'read UI elements of')

        if (marks === true) {
          const { window: win, elements, shot } = await computer.marks(hwnd, max ?? 120)
          if (win.exe) computer.assertReadable(call, win as WindowInfo, 'read UI elements of')
          const lines: string[] = []
          for (const [index, el] of elements.entries()) {
            const num = el.mark ?? index + 1
            const center = await computer.toModel({ x: el.x + el.width / 2, y: el.y + el.height / 2 })
            const flags = [el.password ? 'password' : '', el.value !== undefined ? `value="${el.value}"` : '', el.checked !== undefined ? (el.checked ? 'checked' : 'unchecked') : '', el.disabled ? 'disabled' : '', el.editable ? 'editable' : ''].filter(Boolean).join(' ')
            lines.push(`[#${num}] ${el.role} "${el.name}" @ (${center.x}, ${center.y})${flags ? ` ${flags}` : ''}`)
          }
          const head = `${win.exe ?? 'window'} — "${String(win.title ?? '').slice(0, 80)}": ${elements.length} Set-of-Marks elements (use target "#<number>" to click or type; marks expire after the next action or window change).`
          return withShot(host, lines.length ? `${head}\n${lines.join('\n')}` : head, shot, call)
        }
        if (cdp === true) {
          const s = computer.settings()
          if (!s.cdpEnabled && s.cdpPort <= 0) {
            return { text: 'Chromium CDP fast-lane is disabled in settings (cdpEnabled: false). Enable it in plugin settings or use ui_elements without cdp / ui_elements({ marks: true }).' }
          }
          const fg = targetWin ?? await computer.foreground().catch(() => undefined)
          if (fg) computer.assertReadable(call, fg, 'read browser DOM of', true)
          const snap = await readCdpElements({
```

</details>

**依据 4 · 源码核查**：[src/tools.ts:208-237](https://github.com/copylee711/dsh-computer-use/blob/f6d135732a1da258d912ab49681632c1a7a2e16d/src/tools.ts#L208-L237)

批次回执与中断处理

<details>
<summary>查看原文（30行）</summary>

```text
      return computer.lease.withLease(call.session, call.signal, async () => {
      let zoomed: Shot | 'unchanged' | undefined
      let endedWithZoom = false
      const lines: string[] = []
      let failure: string | undefined
      for (const [index, input] of actions.entries()) {
        if (input.action === 'screenshot' || (input.action === 'zoom' && index !== actions.length - 1)) {
          failure = `#${index + 1} ${input.action}: ${input.action === 'zoom' ? 'only allowed as the last action of a batch' : 'not allowed in a batch'}.`
          break
        }
        try {
          const stepStart = Date.now()
          // The zoom is of what the earlier actions left on screen, once it has settled.
          if (input.action === 'zoom' && index > 0) await computer.settle(call.signal)
          const outcome = await computer.run(input, call)
          if (input.action === 'zoom') { endedWithZoom = true; zoomed = outcome.image }
          if (outcome.skipped) { failure = `#${index + 1} ${input.action} skipped: ${outcome.text}`; break }
          lines.push(`#${index + 1} ${outcome.text}`)
          await sleep(60, undefined, { signal: call.signal })
          if (computer.settings().pauseOnUserInput && (computer.overlay.userTypedSince(stepStart - 1) || computer.overlay.hasUserActions?.())) {
            const notes = await computer.drainUserActionNotes()
            const kind = notes ? 'intervened with mouse/keyboard' : 'typed on the keyboard'
            failure = `#${index + 1} done, but the user ${kind} meanwhile; remaining actions stopped.${notes} Re-check the screen before continuing.`
            break
          }
        } catch (error) {
          if (call.signal.aborted) { await computer.releaseHeld(); throw error }
          failure = `#${index + 1} ${input.action} failed: ${error instanceof Error ? error.message : String(error)}`
          break
        }
```

</details>

#### 缺口

- 实际时间、权限和进程释放未验
  **影响**：无法估量业务采用成本
  **进一步探讨**：一次一项检查并记录是否完全可人工恢复

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)
