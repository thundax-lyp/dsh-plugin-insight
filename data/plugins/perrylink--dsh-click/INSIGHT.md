# dsh-click

[返回分类](../../views/categories/OFFICE-OPERATIONS.md) · [返回首页](../../../README.md)

源码版本：[2d36434](https://github.com/PerryLink/dsh-click/tree/2d36434c4f42ea1bd565ff5aa7966e721663db39)

<!-- BEGIN META -->
[![GitHub ★ 28](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=28&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/PerryLink/dsh-click) [![npm 30d 7,005](https://img.shields.io/static/v1?label=npm+30d&message=7%2C005&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-click) [![最新发布 2026-11-23](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-23&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-click)
<!-- END META -->

> **功能**：将 Windows 原生桌面窗口观察和用户批准的输入暴露给 DSH 工具，保留过程结果。

> **亮点**：[Q01](#research-q01) 将一次输入与具体观察、审批结果和操作回执串在一起，支持追踪落点。

> **主要限制**：[Q02](#research-q02) 实际后端仅 Windows。读取和截图同样接触窗口数据，测试应限定可弃桌面、单应用，保留默认写入审批。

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
  - [Q01 · 一次写入如何绑定用户看到的 Windows 窗口？](#detail-section-11)
  - [Q02 · 宿主或平台不符合条件时会怎样？](#detail-section-12)
  - [Q03 · 试用准备与退出花费什么？](#detail-section-13)
  - [Q04 · 有审批的桌面输入值得替代手工吗？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：维护者需要自动操作一个自己控制的 Windows 文本窗口，并要核查输入是否准确落到目标。

应用本身有稳定 API 或快捷键时更容易确认结果；对只有桌面界面的环节，可试观察与手工确认。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

**能力**

| 能力 | 作用 |
| --- | --- |
| 观察 | 由工具观察目标窗口。 |
| 交互 | 获审批后执行窗口范围的输入并记录结果。 |

**流程与依赖**

| 依赖 | 用途 | 失败时 |
| --- | --- | --- |
| Windows 图形桌面与宿主 subprocess | 启动原生 helper | 改回手工 |
| 宿主审批及测试窗口 | 确认具体输入 | 停止写入试用 |

| 步骤 | 动作 | 验收 |
| --- | --- | --- |
| 观察 | 选一个可弃窗口 | 记录目标文本和窗口 |
| 批准 | 单次输入并查看回执 | 只更改预定内容 |
| 退出 | 停用插件 | 手工查看结果 |

**效果与成本**

| 阶段 | 资源和人工 | 未知 |
| --- | --- | --- |
| 初用 | 宿主、原生 helper 和测试图形桌面 | 安装时间 |
| 运行 | 窗口观察、逐次审批与审计 | 错误与人时 |
| 退出 | 回收测试窗口 | 记录保留情况 |

| 效果 | 机制 | 未知 |
| --- | --- | --- |
| 窗口内操作 | 真实工具和 native helper | 目标应用覆盖 |
| 可复核落点 | 观察、审批和回执 | 运行准确率 |

> **思考**：[Q02](#research-q02) 实际后端仅 Windows。读取和截图同样接触窗口数据，测试应限定可弃桌面、单应用，保留默认写入审批。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01) 将一次输入与具体观察、审批结果和操作回执串在一起，支持追踪落点。

工具引用目标窗口观察，复检时效及状态，向宿主请求审批，调用 Windows helper 并记录进程和结果。

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q02](#research-q02) 实际后端仅 Windows。读取和截图同样接触窗口数据，测试应限定可弃桌面、单应用，保留默认写入审批。

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q03](#research-q03) 只在受控 Windows profile 的测试文本窗口试用，核截图数据范围并保留每次写入审批。若落点或重新观察不符合预期，停用并改回手工。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定源码与研究边界已核对。实际宿主运行、收益和目标环境兼容性待验证。

- 已检查：作者 README、包清单、源码路径 cordis.patch.yml、src/index.ts、src/actions.ts、src/platform/selection.ts 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：静态源码。未验证真实 Windows 桌面隔离与图像数据范围。
- 下一步：同一测试文本记录最终值和两组耗时。

**分析版本**

- **仓库**：[PerryLink/dsh-click](https://github.com/PerryLink/dsh-click)
- **版本号**：0.3.34（[固定提交 2d36434](https://github.com/PerryLink/dsh-click/tree/2d36434c4f42ea1bd565ff5aa7966e721663db39)）
- **版本日期**：2026-11-23（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q04](#research-q04) 对同一可弃文本窗口比较手工和经审批的自动输入，记录确认次数、实际值及失误。

同一测试文本记录最终值和两组耗时。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 14 | 2853 | — | — | 32508 |
| .mjs | source | 10 | 625 | 415 | 158 | — |
| .ts | source | 17 | 3314 | 2320 | 770 | — |
| .ts | test | 15 | 2109 | 1664 | 216 | — |

</details>

**活跃度**

[![Issue 未关闭 1](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=1&color=737b86&logo=github)](https://github.com/PerryLink/dsh-click/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 2](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=2&color=737b86&logo=github)](https://github.com/PerryLink/dsh-click/issues?q=is%3Aissue+created%3A2026-11-01T06%3A13%3A18.235Z..2026-12-01T06%3A13%3A18.235Z) [![近30天关闭 1](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=1&color=737b86&logo=github)](https://github.com/PerryLink/dsh-click/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-01T06%3A13%3A18.235Z..2026-12-01T06%3A13%3A18.235Z)



统计日期：2026-12-01。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：核查 Windows 中获许可的桌面应用能否由观察、人工确认、输入和审计形成可复核闭环。

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 一次写入如何绑定用户看到的 Windows 窗口？

**研究主题**：场景与需求、功能与机制、贡献与相对优势

#### 完整回答

维护者可用可弃 Windows 桌面上的单个测试窗口核对一次获批输入。执行链根据调用引用的观察重新核窗口身份，再请求审批，随后操作并核进程状态，产生独立回执。相比截图后只按预设位置执行，这支持把用户确认和观察联系起来，但窗口或内容仍可能变化，成功回执不能代替读取最终文本。有原生 API 或简单快捷键时应保留直接方式作为基线。

#### 证据与依据

**依据 1 · 源码核查**：[src/actions.ts:198-230](https://github.com/PerryLink/dsh-click/blob/2d36434c4f42ea1bd565ff5aa7966e721663db39/src/actions.ts#L198-L230)

实际窗口输入链。

<details>
<summary>查看原文（33行）</summary>

```text
  async perform(
    toolName: string,
    exec: ToolRunContext,
    observationId: string,
    windowId: number,
    run: (focusFallback: boolean) => Promise<ActionOutcome>,
    targetRef?: string,
  ): Promise<ActionOutcome> {
    let approved: ApprovalKind = 'none'
    let observationIdAudited: string | undefined
    let windowIdAudited: number | undefined
    try {
      const { record } = await this.requireFreshWindow(observationId, windowId, exec.signal, targetRef)
      observationIdAudited = observationId
      windowIdAudited = windowId
      approved = await this.gate(exec, toolName, {
        title: record.title,
        executablePath: record.executablePath,
      }, exec.signal)
      const outcome = await run(this.config.focusFallback === 'allow')
      this.assertProcessUnchanged(outcome.processBefore, outcome.processAfter)
      this.audit(exec, {
        tool: toolName,
        approved,
        outcome: 'ok',
        observationId: observationIdAudited,
        windowId: windowIdAudited,
        processBefore: outcome.processBefore,
        processAfter: outcome.processAfter,
        ...outcome.restored !== undefined ? { restored: outcome.restored } : {},
        ...outcome.detail !== undefined ? { detail: outcome.detail } : {},
      })
      return outcome
```

</details>

**依据 2 · 源码核查**：[cordis.patch.yml:5-19](https://github.com/PerryLink/dsh-click/blob/2d36434c4f42ea1bd565ff5aa7966e721663db39/cordis.patch.yml#L5-L19)

根包的默认操作边界。

<details>
<summary>查看原文（15行）</summary>

```text
- insert:
    - id: dsh-click
      name: dsh-click
      config:
        # Gate every mutating action (click/type/scroll/key/app_launch) behind
        # approval. Observers (screen_shot/screen_read/app_list) never ask.
        requireApproval: true
        # Window title or executable-path regexes that skip the approval ask.
        # The action still runs through the freshness and process-identity
        # checks and is audit-logged. Empty = ask for every action.
        autoApproveWindows: []
        # Whether a mutating action may bring the target window to the
        # foreground as a fallback when posted input is unavailable.
        # 'never' (default) never steals focus; 'allow' permits the fallback.
        focusFallback: never
```

</details>

#### 缺口

- 未运行 Windows 或操作应用。
  **影响**：输入落点和拒绝分支需实测。
  **进一步探讨**：在无敏感内容窗口做一笔受控输入。

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 宿主或平台不符合条件时会怎样？

**研究主题**：工程质量与复用、缺陷与关键质疑

#### 完整回答

固定代码按平台选择后端，实际原生后端为 Windows，缺 subprocess 有明确不可用状态。开启审批时，缺宿主审批服务或调用 Agent 会拒绝写操作。截图和读取则是独立的数据接触面，不能因为写工具有默认审批就视为任何窗口可读取。试用须确认仅测试窗口可被观察，并分别查否决、后端不可用和成功三种结果，不在生产桌面执行。

#### 证据与依据

**依据 1 · 源码核查**：[src/platform/selection.ts:59-82](https://github.com/PerryLink/dsh-click/blob/2d36434c4f42ea1bd565ff5aa7966e721663db39/src/platform/selection.ts#L59-L82)

选择平台并核宿主依赖。

<details>
<summary>查看原文（24行）</summary>

```text
/** The reserved-but-unimplemented backends, by platform. */
const RESERVED_BACKENDS: Readonly<Record<string, string>> = {
  darwin: 'macOS backend is reserved but not implemented yet (Windows-first); only Windows can act today',
  linux: 'Linux backend is reserved but not implemented yet (Windows-first); only Windows can act today',
}

/**
 * Select the backend for this deployment. Windows needs `ctx.subprocess` to
 * run the native helper; every other platform is reserved and fails closed.
 *
 * @param ctx - the mounting context.
 * @param config - resolved plugin config (helper limits).
 * @returns the active backend (possibly unavailable).
 */
export function createBackend(ctx: Context, config: ResolvedConfig): DesktopBackend {
  if (process.platform === 'win32') {
    const subprocess = ctx.get('subprocess') as SubprocessRuntime | undefined
    if (subprocess === undefined) {
      return new UnavailableBackend('win32', 'ctx.subprocess is not mounted — required to run the native Windows helper')
    }
    return new HelperBackend(config, subprocess)
  }
  return new UnavailableBackend(process.platform, RESERVED_BACKENDS[process.platform] ?? 'unsupported platform')
}
```

</details>

**依据 2 · 源码核查**：[src/actions.ts:145-169](https://github.com/PerryLink/dsh-click/blob/2d36434c4f42ea1bd565ff5aa7966e721663db39/src/actions.ts#L145-L169)

对正常的确认请求和失败闭合。

<details>
<summary>查看原文（25行）</summary>

```text
    const approval = this.ctx.get('approval') as ApprovalService | undefined
    if (approval === undefined) {
      throw new DshClickError(
        'approval is required but the approval service is not mounted — mount @deepseek-ai/dsh-user-approval or allowlist this window',
        'APPROVAL_UNAVAILABLE',
      )
    }
    if (exec.agent === undefined) {
      throw new DshClickError('approval is required but no agent owns this call — refusing (fail closed)', 'APPROVAL_UNAVAILABLE')
    }
    const target = subject.title ?? subject.executablePath ?? 'unknown target'
    const outcome = await approval.request({
      agent: exec.agent,
      toolName,
      callId: exec.callId,
      reason: `${toolName} on ${sanitizeVisible(target, this.config.maxTextLength)}`,
      signal,
    })
    if (outcome !== 'allowed-once') {
      throw new DshClickError(
        `action denied by approval: ${APPROVAL_DETAIL[outcome] ?? outcome}`,
        'APPROVAL_DENIED',
      )
    }
    return 'approval'
```

</details>

**依据 3 · 源码核查**：[cordis.patch.yml:8-19](https://github.com/PerryLink/dsh-click/blob/2d36434c4f42ea1bd565ff5aa7966e721663db39/cordis.patch.yml#L8-L19)

区分观察和写入审批。

<details>
<summary>查看原文（12行）</summary>

```text
      config:
        # Gate every mutating action (click/type/scroll/key/app_launch) behind
        # approval. Observers (screen_shot/screen_read/app_list) never ask.
        requireApproval: true
        # Window title or executable-path regexes that skip the approval ask.
        # The action still runs through the freshness and process-identity
        # checks and is audit-logged. Empty = ask for every action.
        autoApproveWindows: []
        # Whether a mutating action may bring the target window to the
        # foreground as a fallback when posted input is unavailable.
        # 'never' (default) never steals focus; 'allow' permits the fallback.
        focusFallback: never
```

</details>

#### 缺口

- 未验证真实 Windows 桌面隔离与图像数据范围。
  **影响**：不可按跨平台宣传投入使用。
  **进一步探讨**：先核后端能力和窗口观察范围。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 试用准备与退出花费什么？

**研究主题**：依赖、兼容与流程、效果与总成本、采用判断

#### 完整回答

首次成本在独占测试窗口、Windows 环境与宿主审批准备，持续需承担观察、核对授权和执行后的人工回读。失败后要再确认当前窗口与文本，若出现变动应回手工或应用原生接口。具体延迟与人力投入均无实测。使用时避免账户或真实资料，将读取权限和写入批准分开检查；如果连可见数据范围都无法解释，应不启用工具。

#### 证据与依据

**依据 1 · 源码核查**：[src/index.ts:72-102](https://github.com/PerryLink/dsh-click/blob/2d36434c4f42ea1bd565ff5aa7966e721663db39/src/index.ts#L72-L102)

宿主激活、后端选择与注册。

<details>
<summary>查看原文（31行）</summary>

```text
export async function apply(ctx: Context, config: Config): Promise<void> {
  const resolved = resolveConfig(config)
  // Optional test seam: an embedding context may pre-select the backend under
  // 'dsh-click/backend'; real deployments fall through to platform selection.
  const backend = (ctx.get('dsh-click/backend') as DesktopBackend | undefined) ?? createBackend(ctx, resolved)
  const observations = new ObservationStore(resolved)
  const actions = new ActionExecutor({ ctx, config: resolved, backend, observations })

  // OCR is optional and probed at mount: tesseract only when enabled and the
  // subprocess service is present; otherwise it fails closed per call.
  const subprocess = ctx.get('subprocess') as SubprocessRuntime | undefined
  const ocr: OcrProvider = resolved.ocr.enabled && subprocess !== undefined
    ? await probeTesseract(subprocess, resolved.ocr.command, resolved.ocr.language)
    : new UnavailableOcrProvider(
        'ocr-disabled',
        resolved.ocr.enabled ? 'the subprocess service is not mounted' : 'OCR is disabled by config',
      )

  // Visual grounding is an independent provider seam; real deployments may
  // pre-select one under 'dsh-click/grounding', defaulting to unavailable.
  const grounding: VisualGroundingProvider = (ctx.get('dsh-click/grounding') as VisualGroundingProvider | undefined)
    ?? new UnavailableGroundingProvider()

  // Consumer: every tool's execute handler consumes this ToolServices bundle (ctx, config, backend, observations, actions, ocr, grounding).
  const services: ToolServices = { ctx, config: resolved, backend, observations, actions, ocr, grounding }

  // Service Provider: each tool is registered through ctx.tools.register inside a ctx.effect, so stop/HMR removes exactly the registered tools.
  for (const tool of allTools(services)) {
    ctx.effect(() => ctx.tools.register(tool), `dsh-click: ${tool.name} tool`)
  }
}
```

</details>

**依据 2 · 源码核查**：[cordis.patch.yml:24-44](https://github.com/PerryLink/dsh-click/blob/2d36434c4f42ea1bd565ff5aa7966e721663db39/cordis.patch.yml#L24-L44)

定义 helper 和观察约束。

<details>
<summary>查看原文（21行）</summary>

```text
        # Per-helper-call timeout in milliseconds (1..300000).
        helperTimeoutMs: 30000
        # Cap on one helper response in bytes (1024..67108864); PNG
        # screenshots are base64-heavy.
        maxHelperOutputBytes: 25165824
        # Longest side of a captured screenshot in pixels (320..7680); larger
        # captures are downscaled.
        maxScreenshotSide: 2560
        # Compare a fresh pixel hash of the target window before every action
        # and refuse when it differs from the cited observation (the
        # stale-state boundary). Disable only for tooling that mutates the
        # screen faster than the check can run.
        staleCheckPixels: true
        # 'strict' refuses any changed tree node; 'off' skips the whole-tree
        # hash for windows with a ticking clock/cursor (identity/age/pixel
        # checks still apply).
        staleCheckTree: target
        # Maximum age in ms of an observation that an action may still base
        # on (1000..600000). Older observations are refused and must be
        # re-observed.
        maxObservationAgeMs: 30000
```

</details>

#### 缺口

- 包分发、应用兼容和人时未测。
  **影响**：先保留手工流程。
  **进一步探讨**：在测试环境查关闭后工具是否移除。

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 有审批的桌面输入值得替代手工吗？

**研究主题**：新假设与验证

#### 完整回答

假设清晰的观察绑定和操作后核对能够减少错落点，且成本不超过人工。用两个内容已知且可弃的文本窗口，比较手工与一笔明确批准的输入，记录窗口标识、最终文本、批准、复核和总时间。除正常样本，再加入一次观察后窗口发生变化的反例。若仍错落点、回执无法核验或总工时更高，就停止自动操作。源码研究未执行该对照。

#### 证据与依据

**依据 1 · 源码核查**：[src/actions.ts:209-229](https://github.com/PerryLink/dsh-click/blob/2d36434c4f42ea1bd565ff5aa7966e721663db39/src/actions.ts#L209-L229)

回执与过程可作对照。

<details>
<summary>查看原文（21行）</summary>

```text
    try {
      const { record } = await this.requireFreshWindow(observationId, windowId, exec.signal, targetRef)
      observationIdAudited = observationId
      windowIdAudited = windowId
      approved = await this.gate(exec, toolName, {
        title: record.title,
        executablePath: record.executablePath,
      }, exec.signal)
      const outcome = await run(this.config.focusFallback === 'allow')
      this.assertProcessUnchanged(outcome.processBefore, outcome.processAfter)
      this.audit(exec, {
        tool: toolName,
        approved,
        outcome: 'ok',
        observationId: observationIdAudited,
        windowId: windowIdAudited,
        processBefore: outcome.processBefore,
        processAfter: outcome.processAfter,
        ...outcome.restored !== undefined ? { restored: outcome.restored } : {},
        ...outcome.detail !== undefined ? { detail: outcome.detail } : {},
      })
```

</details>

#### 缺口

- 无任务对照。
  **影响**：暂不能推断节时。
  **进一步探讨**：同一测试文本记录最终值和两组耗时。

[返回分类](../../views/categories/OFFICE-OPERATIONS.md) · [返回首页](../../../README.md)
