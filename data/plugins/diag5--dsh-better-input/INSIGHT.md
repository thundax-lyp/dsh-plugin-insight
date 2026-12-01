# dsh-better-input

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)

源码版本：[c816734](https://github.com/DIAG5/dsh-better-input/tree/c81673478bf488bbffcc61339adfa1b23a6a499f)

<!-- BEGIN META -->
[![GitHub ★ 27](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=27&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/DIAG5/dsh-better-input) [![npm 30d 2,268](https://img.shields.io/static/v1?label=npm+30d&message=2%2C268&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-better-input) [![最新发布 2026-10-09](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-10-09&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-better-input)
<!-- END META -->

> **功能**：为 DSH Web 输入框提供语音、草稿优化、模板及文档转换入口。

> **亮点**：[Q01](#research-q01) Host 提供模型处理服务，客户端挂接输入槽与远端契约。 相对原生输入框手工编辑和独立转写。，可以在宿主任务中集中完成入口选择和结果复核。

> **主要限制**：[Q02](#research-q02) 供应商数据保留与具体输出质量未证实。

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
  - [Q01 · 插件如何把准备功能接到原生输入？](#detail-section-11)
  - [Q02 · 点击优化是否会把未发送草稿和历史交给模型？](#detail-section-12)
  - [Q03 · 转写或优化失败时哪些数据状态要独立核对？](#detail-section-13)
  - [Q04 · 如何判断输入增强是否胜过原生手改？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：在提交 DSH 请求前准备一条可核查、可撤回的非敏感草稿。

原生输入框手工编辑和独立转写。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| dsh-better-input 入口 | 在提交 DSH 请求前准备一条可核查、可撤回的非敏感草稿。 | 先关闭历史上下文，在隔离会话用公开草稿核对输出、取消与成本；用户应确认提供者，遇到目标草稿不明就回原生编辑。 |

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
| 同会话操作 | Host 提供模型处理服务，客户端挂接输入槽与远端契约。 | 是否减少真实人工耗时 |

> **思考**：[Q02](#research-q02) 供应商数据保留与具体输出质量未证实。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01) Host 提供模型处理服务，客户端挂接输入槽与远端契约。 相对原生输入框手工编辑和独立转写。，可以在宿主任务中集中完成入口选择和结果复核。

[Q02](#research-q02) 客户端从当前草稿和配置获取可选聊天上下文并调用 optimize，缺路由、空结果或取消都有处理。Host 将草稿放进用户消息，用配置上下文构成系统提示并请求选定模型。结果进入原文对比窗口，只有采用才调用 setDraft；这并不撤销先前已发给模型的材料。

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q02](#research-q02) 供应商数据保留与具体输出质量未证实。

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q04](#research-q04) 先关闭历史上下文，在隔离会话用公开草稿核对输出、取消与成本；用户应确认提供者，遇到目标草稿不明就回原生编辑。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

已核查固定版本的入口和状态。运行结果、适用性及业务收益未验证。

- 已检查：作者 README、包清单、源码路径 cordis.patch.yml、src/index.ts、src/client/index.ts、src/client/OptimizeButton.tsx、src/polish/service.ts、src/client/MicrophoneButton.tsx 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定提交 c81673478bf488bbffcc61339adfa1b23a6a499f 的公开源码和作者材料。
- 下一步：未运行目标插件、宿主或外部服务。没有同样本质量、费用或留存结果。

**分析版本**

- **仓库**：[DIAG5/dsh-better-input](https://github.com/DIAG5/dsh-better-input)
- **版本号**：0.2.6（[固定提交 c816734](https://github.com/DIAG5/dsh-better-input/tree/c81673478bf488bbffcc61339adfa1b23a6a499f)）
- **版本日期**：2026-10-09（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q04](#research-q04) 用同一公开意图比较原生手改和显式优化，核约束、目标会话、人工时间和额外模型费用。假设将将要提交的草稿与历史范围预先展示，可以减少误附上下文。若改写遗漏任务约束、较手工更耗时或不能核准权限，就保留原始草稿并用原生编辑。

未运行目标插件、宿主或外部服务。没有同样本质量、费用或留存结果。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 4 | 956 | — | — | 15088 |
| .js | source | 5 | 12251 | 11439 | 1267 | — |
| .ts | source | 39 | 5149 | 4046 | 673 | — |
| .tsx | source | 7 | 2350 | 1980 | 179 | — |

</details>

**活跃度**

[![Issue 未关闭 1](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=1&color=737b86&logo=github)](https://github.com/DIAG5/dsh-better-input/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 1](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=1&color=737b86&logo=github)](https://github.com/DIAG5/dsh-better-input/issues?q=is%3Aissue+created%3A2026-11-01T06%3A13%3A18.235Z..2026-12-01T06%3A13%3A18.235Z) [![近30天关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/DIAG5/dsh-better-input/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-01T06%3A13%3A18.235Z..2026-12-01T06%3A13%3A18.235Z)



统计日期：2026-12-01。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：判断在提交 DSH 请求前准备一条可核查、可撤回的非敏感草稿时，固定版本是否提供可核查的入口、结果和退出。

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 插件如何把准备功能接到原生输入？

**研究主题**：场景与需求、功能与机制、贡献与相对优势

#### 完整回答

Cordis 行加载 Host 模块，Host 挂润色服务，浏览器挂 Typert 契约后登记转换与模板数据源并挂输入 dock。这让草稿准备可在当前会话完成，但前提是宿主提供依赖的远端与输入槽服务。看见按钮不能证明模型路由、转换和正常退出都可用。

#### 证据与依据

**依据 1 · 源码核查**：[cordis.patch.yml:1-5](https://github.com/DIAG5/dsh-better-input/blob/c81673478bf488bbffcc61339adfa1b23a6a499f/cordis.patch.yml#L1-L5)

根包明确挂载。

```text
# The dsh-better-input bundle patch. The package entry is intentionally small;
# browser behavior is discovered through the package's dsh.client manifest.
- insert:
    - id: dsh-better-input
      name: dsh-better-input
```

**依据 2 · 源码核查**：[src/index.ts:19-35](https://github.com/DIAG5/dsh-better-input/blob/c81673478bf488bbffcc61339adfa1b23a6a499f/src/index.ts#L19-L35)

Host 挂润色服务和设置。

<details>
<summary>查看原文（17行）</summary>

```text
 * contributes the transcript polishing service (reusing dsh's own LLM routes
 * and credentials) and the plugin settings namespace. Future versions plug
 * PDF conversion and image input in here.
 */
export async function apply(ctx: Context): Promise<void> {
  ctx.inject(['settings'], (settingsCtx) => {
    // BetterInput ships its own settings.section UI, so suppress the native
    // auto-generated page. The owner must be THIS plugin's fiber — the default
    // owner is the settings service's own fiber, which maps to no entry.
    settingsCtx.effect(
      () => settingsCtx.settings.configure({ auto: false }, ctx.fiber),
      'dsh-better-input settings presentation'
    )
  })

  await ctx.plugin(BetterInputPolishService)

```

</details>

**依据 3 · 源码核查**：[src/client/index.ts:52-83](https://github.com/DIAG5/dsh-better-input/blob/c81673478bf488bbffcc61339adfa1b23a6a499f/src/client/index.ts#L52-L83)

挂远端契约、转换及模板来源。

<details>
<summary>查看原文（32行）</summary>

```text
export const inject = ['slots', 'remote', 'locale', 'inputTriggers', 'conversation']

export async function apply(ctx: ClientContext): Promise<() => Promise<void>> {
  const disposeRemote = await ctx.remote.$mount(TYPERT_REMOTE)
  // Register our bilingual dictionary with the DSH locale runtime BEFORE any
  // slot renders, so the injected `t` seat never hits a missing namespace.
  const disposeLocaleDicts = ctx.locale.register(BETTER_INPUT_NS, { zh, en })
  await ctx.inject(['slots', 'remote', 'remote.betterInput', 'inputTriggers', 'conversation'], async (remoteCtx) => {
    const remote = remoteCtx.remote.betterInput as BetterInputRemote
    const controller = new SettingsController(remote)
    const templatesController = new TemplatesController(remote)

    const voiceSessions = new Map<string, VoiceInputSession>()
    const voiceSessionFor = (sessionId: string): VoiceInputSession => {
      let session = voiceSessions.get(sessionId)
      if (session === undefined) {
        session = new VoiceInputSession()
        voiceSessions.set(sessionId, session)
      }
      return session
    }

    // File-conversion chip pipeline: one shared result store; the input-trigger
    // source exposes converted documents as inline `@<label>` chips.
    const conversionStore = new ConversionStore()
    const disposeConversionSource = remoteCtx.inputTriggers.registerSource(createConversionSource(conversionStore))

    // Prompt template library: the `/` trigger source and the settings section
    // share one controller so both see the same optimistic updates.
    const disposeTemplatesSource = remoteCtx.inputTriggers.registerSource(createTemplatesSource(templatesController))

    remoteCtx.effect(() => () => {
```

</details>

#### 缺口

- 未核已发布工件与宿主版本。
  **影响**：采用范围须保留该验证缺口。
  **进一步探讨**：在空白 profile 回查入口、设置和退出后恢复。

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 点击优化是否会把未发送草稿和历史交给模型？

**研究主题**：功能与机制、缺陷与关键质疑、工程质量与复用

#### 完整回答

客户端从当前草稿和配置获取可选聊天上下文并调用 optimize，缺路由、空结果或取消都有处理。Host 将草稿放进用户消息，用配置上下文构成系统提示并请求选定模型。结果进入原文对比窗口，只有采用才调用 setDraft；这并不撤销先前已发给模型的材料。

#### 证据与依据

**依据 1 · 源码核查**：[src/client/OptimizeButton.tsx:84-124](https://github.com/DIAG5/dsh-better-input/blob/c81673478bf488bbffcc61339adfa1b23a6a499f/src/client/OptimizeButton.tsx#L84-L124)

确认模型、选取历史、请求及采用写回。

<details>
<summary>查看原文（41行）</summary>

```text
    if (!modelConfigured) {
      setState({ kind: 'error', message: t('optimizeNotConfigured') })
      return
    }

    abortRef.current?.abort()
    const controller = new AbortController()
    abortRef.current = controller
    setState({ kind: 'optimizing' })

    try {
      // Extract conversation context based on user settings
      const contextTurns = settings?.contextTurns ?? 3
      const context = contextTurns > 0 ? extractConversationContext(chat.legacy.nodes, contextTurns) : ''
      const result = await remote.optimize(draft, provider, model, context, controller.signal)
      if (controller.signal.aborted) return
      if (!result.ok) {
        setState({ kind: 'error', message: result.error.message })
        return
      }
      const optimized = result.value.trim()
      if (optimized === '') {
        setState({ kind: 'error', message: t('optimizeFailed') })
        return
      }
      // Always show the comparison panel, even when the model returned the
      // text unchanged — silently closing after a visible loading state
      // reads as "the button did nothing".
      setState({ kind: 'result', original: draft, optimized })
    } catch (error) {
      if (controller.signal.aborted) return
      setState({ kind: 'error', message: error instanceof Error ? error.message : t('optimizeFailed') })
    } finally {
      if (abortRef.current === controller) abortRef.current = null
    }
  }

  const handleAdopt = () => {
    if (state.kind !== 'result') return
    inputActions.setDraft(state.optimized)
    setState({ kind: 'idle' })
```

</details>

**依据 2 · 源码核查**：[src/polish/service.ts:244-258](https://github.com/DIAG5/dsh-better-input/blob/c81673478bf488bbffcc61339adfa1b23a6a499f/src/polish/service.ts#L244-L258)

宿主构造真实模型流。

<details>
<summary>查看原文（15行）</summary>

```text
  private async completeOptimize(provider: string, model: string, raw: string, context: string, storedPrompt: string, effort: string, signal: AbortSignal): Promise<string> {
    const config = await this.resolveEffortConfig(provider, model, effort, signal)
    const prepared = await this.ctx.llm.prepareCall(config, signal)
    const message = createUserMessage({
      content: [{ type: 'text', text: optimizeUserText(raw) }],
      source: { kind: 'user' }
    })
    const output = await collectText(prepared.stream({
      ...prepared.config,
      messages: [message],
      system: resolveOptimizeSystemPrompt(storedPrompt, context),
      signal
    }), MAX_OPTIMIZED_CHARACTERS, 'optimization')
    if (output === '') throw new Error('The dsh LLM route returned no optimized text')
    return output
```

</details>

#### 缺口

- 供应商数据保留与具体输出质量未证实。
  **影响**：采用范围须保留该验证缺口。
  **进一步探讨**：用公开草稿并将历史设置为零，核对实际模型与输出，不接触真实秘密。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 转写或优化失败时哪些数据状态要独立核对？

**研究主题**：依赖、兼容与流程、效果与总成本、缺陷与关键质疑

#### 完整回答

语音界面按自身过程更新或恢复草稿，优化则只有选择采用才写回。两种功能共享输入框但各有状态，退出或切会话时不应凭视觉状态判断哪一份文本最终保留。宿主润色会调用模型，浏览器语音路径、网络和设备许可应独立确认。首次需确认服务和输入权限，日常复核文义与数据边界，成本均未测。

#### 证据与依据

**依据 1 · 源码核查**：[src/client/MicrophoneButton.tsx:101-133](https://github.com/DIAG5/dsh-better-input/blob/c81673478bf488bbffcc61339adfa1b23a6a499f/src/client/MicrophoneButton.tsx#L101-L133)

语音结束时对草稿写回有不同分支。

<details>
<summary>查看原文（33行）</summary>

```text
    setState('starting')

    let session: WebSpeechSession
    try {
      session = new WebSpeechSession({
        language: effectiveRecognitionLanguage(settingsRef.current?.language ?? ''),
        onInterim: (text) => {
          sessionDraft = updateDraft(baseDraft, text)
          inputActions.setDraft(sessionDraft)
        },
        onFinal: (text) => {
          sessionDraft = updateDraft(baseDraft, text)
          inputActions.setDraft(sessionDraft)
        },
        onError: (error) => {
          failed = true
          setState('error', error.message)
        },
        onEnd: (text) => {
          speechRef.current = null
          clearRecordingTimer(recordingTimerRef)
          if (!mountedRef.current) return
          const transcript = text.trim()
          if (failed) return
          if (transcript === '') {
            setState('idle')
            return
          }
          const draftAtStop = updateDraft(baseDraft, transcript)
          inputActions.setDraft(draftAtStop)
          latestDraftRef.current = draftAtStop
          const settings = settingsRef.current
          if (settings !== null && settings.polishingEnabled && settings.polishProvider.trim() !== '' && settings.polishModel.trim() !== '') {
```

</details>

**依据 2 · 源码核查**：[src/polish/service.ts:227-241](https://github.com/DIAG5/dsh-better-input/blob/c81673478bf488bbffcc61339adfa1b23a6a499f/src/polish/service.ts#L227-L241)

润色通过 Host LLM 流另行处理。

<details>
<summary>查看原文（15行）</summary>

```text
  private async completePolish(provider: string, model: string, raw: string, storedPrompt: string, effort: string, signal: AbortSignal): Promise<string> {
    const config = await this.resolveEffortConfig(provider, model, effort, signal)
    const prepared = await this.ctx.llm.prepareCall(config, signal)
    const message = createUserMessage({
      content: [{ type: 'text', text: polishUserText(raw) }],
      source: { kind: 'user' }
    })
    const output = await collectText(prepared.stream({
      ...prepared.config,
      messages: [message],
      system: resolvePolishSystemPrompt(storedPrompt),
      signal
    }), MAX_POLISHED_CHARACTERS, 'polishing')
    if (output === '') throw new Error('The dsh LLM route returned no polished text')
    return output
```

</details>

#### 缺口

- 实际麦克风网络路径和切换后的草稿未运行。
  **影响**：采用范围须保留该验证缺口。
  **进一步探讨**：用模拟短句，分别检查开启、取消及切会话。

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 如何判断输入增强是否胜过原生手改？

**研究主题**：新假设与验证、采用判断、效果与总成本

#### 完整回答

用同一公开意图比较原生手改和显式优化，核约束、目标会话、人工时间和额外模型费用。假设将将要提交的草稿与历史范围预先展示，可以减少误附上下文。若改写遗漏任务约束、较手工更耗时或不能核准权限，就保留原始草稿并用原生编辑。

#### 证据与依据

**依据 1 · 源码核查**：[src/client/OptimizeButton.tsx:94-128](https://github.com/DIAG5/dsh-better-input/blob/c81673478bf488bbffcc61339adfa1b23a6a499f/src/client/OptimizeButton.tsx#L94-L128)

当前先请求再比较，采用只改变草稿。

<details>
<summary>查看原文（35行）</summary>

```text
    try {
      // Extract conversation context based on user settings
      const contextTurns = settings?.contextTurns ?? 3
      const context = contextTurns > 0 ? extractConversationContext(chat.legacy.nodes, contextTurns) : ''
      const result = await remote.optimize(draft, provider, model, context, controller.signal)
      if (controller.signal.aborted) return
      if (!result.ok) {
        setState({ kind: 'error', message: result.error.message })
        return
      }
      const optimized = result.value.trim()
      if (optimized === '') {
        setState({ kind: 'error', message: t('optimizeFailed') })
        return
      }
      // Always show the comparison panel, even when the model returned the
      // text unchanged — silently closing after a visible loading state
      // reads as "the button did nothing".
      setState({ kind: 'result', original: draft, optimized })
    } catch (error) {
      if (controller.signal.aborted) return
      setState({ kind: 'error', message: error instanceof Error ? error.message : t('optimizeFailed') })
    } finally {
      if (abortRef.current === controller) abortRef.current = null
    }
  }

  const handleAdopt = () => {
    if (state.kind !== 'result') return
    inputActions.setDraft(state.optimized)
    setState({ kind: 'idle' })
  }

  const handleCancel = () => {
    setState({ kind: 'idle' })
```

</details>

#### 缺口

- 没有同样本质量、费用或留存结果。
  **影响**：采用范围须保留该验证缺口。
  **进一步探讨**：在批准的独立环境检查请求范围和最终可见草稿。

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)
