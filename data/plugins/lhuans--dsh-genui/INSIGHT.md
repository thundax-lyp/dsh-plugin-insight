# dsh-genui

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

源码版本：[a4a5809](https://github.com/lhuans/dsh-genui/tree/a4a58097058c1edf00e5c39b7ff8dfbd804c1db1)

<!-- BEGIN META -->
[![GitHub ★ 74](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=74&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/lhuans/dsh-genui) [![npm 30d 107,810](https://img.shields.io/static/v1?label=npm+30d&message=107%2C810&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-genui) [![最新发布 2026-11-20](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-20&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-genui)
<!-- END META -->

> **功能**：在 DeepSeek Harness 助手回复内呈现交互图表、表单和小组件，支持通过动作继续会话。

> **亮点**：[Q01](#research-q01) 在原助手界面内渲染模型生成的卡片，[Q02](#research-q02) 区分初次加载和重载后资源恢复。

> **主要限制**：[Q03](#research-q03) 续聊把完整 state 与提示写入输入，[Q04](#research-q04) HTTP 成功也可能只更新内存。需要验证实际消息和重启状态。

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
  - [Q01 · 在 DSH 会话中，怎样从模型的文本得到真正的卡片？](#detail-section-11)
  - [Q02 · 浏览器热重载后怎么找回样式，何时恢复补丁不能工作？](#detail-section-12)
  - [Q03 · 点击 continueChat 的状态实际去了哪里？](#detail-section-13)
  - [Q04 · 新增设置卡显示的档位状态，何时可能没有持久保存？](#detail-section-14)
  - [Q05 · 怎样比较卡片与文字对照，哪些问题值得下一步验证？](#detail-section-15)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：需要在 DSH 回答中核对小图表或收集少量参数的用户，可以让模型输出界面 schema。

Markdown 与外部图表已经能复核数据。GenUI 增加同一会话里的渲染和返回表单参数路径。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 内嵌卡片 | 展示图表和交互界面 | 模型输出 schema，需回核数据 |
| 续聊动作 | 把表单参数送回会话 | 依赖宿主输入动作，回执需核对 |
| 档位与样式控制 | 设置提示并在重载修复 CSS | 持久保存和视觉级联需实测 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| DSH 槽位、systemPrompt、Web | 必需 | 挂载提示和辅助视图 | 回原助手界面 |
| 随包 Runtime/浏览器 | 渲染必需 | 加载 Vue 卡片 | 查看文字及异常状态 |
| settings 与 inputActions | 对应功能必需 | 持久和续聊 | 按当前状态核对，未确认时停用 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 准备 | 用户提供固定、脱敏样例 | 预知原数据和目标会话 |
| 复核 | 用户查看图并对照原结果 | 验证数值和少量标签 |
| 退出 | 误传或结果不同则回文字 | 同时确认宿主实际设置 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次 | Runtime 和模型加载未知 | 检查版本及样例 | 未实测 |
| 持续 | 提示和 schema 生成用量未知 | 核对数据及发送字段 | 节时未知 |
| 失败 | 加载和重试可能增加资源 | 回原文、排查样式及状态 | 回执未实测 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 可视化 | schema 进入实际 renderer | 数值和可访问性 |
| 热重载 | 缺失 CSS 补回 | 真实层叠与所有主题 |
| 续聊 | 调用宿主 setDraft/submit | 正确会话和仅提交一次 |

> **思考**：[Q03](#research-q03) 续聊把完整 state 与提示写入输入，[Q04](#research-q04) HTTP 成功也可能只更新内存。需要验证实际消息和重启状态。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01) 在原助手界面内渲染模型生成的卡片，[Q02](#research-q02) 区分初次加载和重载后资源恢复。

自定义元素注册和插件 CSS 生命周期分开处理，配置也分内存显示与异步持久；这两处需要各自验收。

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q03](#research-q03) 续聊把完整 state 与提示写入输入，[Q04](#research-q04) HTTP 成功也可能只更新内存。需要验证实际消息和重启状态。

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q05](#research-q05) 先在独立会话试脱敏静态图，对照原数据。字段发送、回执或持久状态未知时退回文字。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定源码核查了渲染、样式恢复、续聊动作及控制路由。未实测宿主加载、任务准确性、隐私或保存时序。

- 已检查：作者 README、包清单、源码路径 src/client/GenuiAssistantNodeView.tsx、src/client/GenuiTextBody.tsx、src/client/GenuiVueCard.tsx、src/client/genui-bundle-config.tsx、src/client/genui-card-element.ts、src/client/genui-runtime-styles.ts、src/client/index.ts、src/client/load-genui-runtime.ts、src/index.ts、src/prompt-control.ts 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定根包，核查宿主、客户端卡片和设置、样式恢复、续聊。未审 OpenTiny 计算和表达式、宿主授权或所有主题。
- 下一步：在已知数据和固定模型下对照卡片与 Markdown，另记录热重载和消息提交。未运行目标。

**分析版本**

- **仓库**：[lhuans/dsh-genui](https://github.com/lhuans/dsh-genui)
- **版本号**：0.3.1（[固定提交 a4a5809](https://github.com/lhuans/dsh-genui/tree/a4a58097058c1edf00e5c39b7ff8dfbd804c1db1)）
- **版本日期**：2026-11-19（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q05](#research-q05) 提出在动作送出前展示将提交的字段及目标会话，检验是否减少误传。尚无对照结果。

在已知数据和固定模型下对照卡片与 Markdown，另记录热重载和消息提交。未运行目标。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 2 | 485 | — | — | 4031 |
| .ts | source | 27 | 2103 | 1534 | 410 | — |
| .tsx | source | 8 | 1252 | 1134 | 53 | — |
| .ts | test | 14 | 1205 | 1054 | 29 | — |

</details>

**活跃度**

[![Issue 未关闭 4](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=4&color=737b86&logo=github)](https://github.com/lhuans/dsh-genui/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 7](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=7&color=737b86&logo=github)](https://github.com/lhuans/dsh-genui/issues?q=is%3Aissue+created%3A2026-11-01T04%3A48%3A20.777Z..2026-12-01T04%3A48%3A20.777Z) [![近30天关闭 10](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=10&color=737b86&logo=github)](https://github.com/lhuans/dsh-genui/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-01T04%3A48%3A20.777Z..2026-12-01T04%3A48%3A20.777Z)



统计日期：2026-12-01。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：核查 DSH 内嵌图表和表单的生成、运行时样式和续聊边界，确定可核对的最小采用路径。

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 在 DSH 会话中，怎样从模型的文本得到真正的卡片？

**研究主题**：场景与需求、功能与机制、贡献与相对优势、依赖、兼容与流程

#### 完整回答

用户想在同一会话看小图表、比较选项或收集脱敏参数。Host 根据档位安装引导模型输出 schemaJson 的提示段，客户端注册较高优先级的助手视图并显式借用已有推理渲染；卸载先解除借用再释放槽位。消息文本分段后，Markdown 走原生样式的路径，schema 交给 Vue 自定义元素。该元素把内容、完成状态和动作交给 OpenTiny renderer，主题随宿主变化。与直接写 Markdown 或复制到外部图表工具相比，增量是会话内可互动的渲染；提示词约束不保证 schema、计算结果或可访问性。

#### 证据与依据

**依据 1 · 源码核查**：[src/index.ts:137-172](https://github.com/lhuans/dsh-genui/blob/a4a58097058c1edf00e5c39b7ff8dfbd804c1db1/src/index.ts#L137-L172)

在 Host 设定档位及提示段生命周期。

<details>
<summary>查看原文（36行）</summary>

```text
    systemPrompt: { section: (section: { name: string; order: number; text: string }) => () => void }
  }).systemPrompt
  const promptControl = createGenuiPromptControl({
    name: config.sectionName,
    order: config.sectionOrder,
    texts: {
      mini: genuiPromptText(miniMaterialsMeta),
      standard: genuiPromptText(materialsMeta),
      plus: genuiPromptText(plusMaterialsMeta),
    },
  }, systemPrompt)

  // The endpoint must read through this indirection because settings attach
  // asynchronously after the web route has already been registered.
  let currentControl: Pick<GenuiPromptControl, 'mode' | 'set'> = promptControl
  let showPromptToggle = config.showPromptToggle !== false
  let persistUi: ((state: { mode: GenuiPromptMode; showPromptToggle: boolean }) => void) | undefined
  let persistedAttached = false
  const endpointControl: GenuiPromptUiControl = {
    mode: () => currentControl.mode(),
    set: mode => currentControl.set(mode),
    showPromptToggle: () => showPromptToggle,
    setShowPromptToggle(show) {
      if (show === showPromptToggle) return showPromptToggle
      showPromptToggle = show
      persistUi?.({ mode: currentControl.mode(), showPromptToggle })
      return showPromptToggle
    },
    persisted: () => persistedAttached,
  }

  // Authoring starts at standard; disposal keeps a reloaded plugin from leaking the section.
  ctx.effect(() => {
    promptControl.set(DEFAULT_PROMPT_MODE)
    return () => promptControl.set('off')
  }, 'dsh-genui: prompt mode state')
```

</details>

**依据 2 · 源码核查**：[src/client/index.ts:135-163](https://github.com/lhuans/dsh-genui/blob/a4a58097058c1edf00e5c39b7ff8dfbd804c1db1/src/client/index.ts#L135-L163)

覆盖助手节点并登记借用/释放。

<details>
<summary>查看原文（29行）</summary>

```text
function registerAssistantStep(ctx: Context & { slots: AssistantSlotLedger }): () => void {
  const slots = ctx.slots
  const disposeEntry = slots.register({
    name: 'conversation.chat.node',
    key: 'assistant-step',
    priority: ASSISTANT_STEP_PRIORITY,
    locale: 'chat',
  }, GenuiAssistantNodeView)
  const entry = slots.entries?.('conversation.chat.node')?.find((item) =>
    item.component === GenuiAssistantNodeView && item.options.key === 'assistant-step')
  const syncBuiltin = (): void => {
    const entries = slots.entries?.('conversation.chat.node')
    if (entries !== undefined) captureBuiltinAssistant(entries, GenuiAssistantNodeView)
  }
  const disposeWatch = ctx.effect(() => {
    syncBuiltin()
    return slots.subscribe?.('conversation.chat.node', syncBuiltin) ?? (() => {})
  }, 'dsh-genui: built-in assistant view')
  const disposeBorrow = ctx.effect(() => {
    if (entry !== undefined) borrowReasoningBody(entry)
    return () => {
      if (entry !== undefined) releaseBorrowedReasoningBody(entry)
    }
  }, 'dsh-genui: borrow reasoning body slot')
  return () => {
    disposeBorrow()
    disposeWatch()
    disposeEntry()
  }
```

</details>

**依据 3 · 源码核查**：[src/client/GenuiTextBody.tsx:33-62](https://github.com/lhuans/dsh-genui/blob/a4a58097058c1edf00e5c39b7ff8dfbd804c1db1/src/client/GenuiTextBody.tsx#L33-L62)

分别提交文本及 schema。

<details>
<summary>查看原文（30行）</summary>

```text
  const nodes: ReactNode[] = []
  for (let i = 0; i < segments.length; i++) {
    const segment = segments[i]
    if (segment === undefined) continue
    if (segment.kind === 'markdown') {
      if (segment.text.trim().length === 0) continue
      nodes.push(
        <MarkdownText
          key={`md-${i}`}
          text={segment.text}
          streaming={streaming}
          labels={labels}
          fileMentions={mentions}
          textInteractionSource={textInteractionSource}
        />,
      )
      continue
    }
    nodes.push(
      <GenuiVueCard
        key={`schema-${i}`}
        className={css.card}
        content={segment.text}
        generating={streaming && !segment.complete}
        isJsonComplete={segment.complete}
        customActions={customActions}
      />,
    )
  }
  return <>{nodes}</>
```

</details>

**依据 4 · 源码核查**：[src/client/genui-card-element.ts:59-75](https://github.com/lhuans/dsh-genui/blob/a4a58097058c1edf00e5c39b7ff8dfbd804c1db1/src/client/genui-card-element.ts#L59-L75)

真实 renderer 及非 Shadow DOM。

<details>
<summary>查看原文（17行）</summary>

```text
    return () => h(GenuiConfigProvider, {
      materials: plusMaterials,
      id,
      theme: themeMode.value,
    }, {
      default: () => h(GenuiRenderer, {
        content: themedContent.value.content,
        generating: props.generating,
        isJsonComplete: themedContent.value.isJsonComplete,
        customActions: props.customActions,
      }),
    })
  },
})

/** Vue 3.5: light DOM so TinyVue popovers/teleports and theme CSS work. */
export const DshGenuiCardElement = defineCustomElement(DshGenuiCard, { shadowRoot: false })
```

</details>

#### 缺口

- 未实际验证可访问性、数据计算和所有 DSH 版本。
  **影响**：适合评估会话展示机制，不能保证成品正确。
  **进一步探讨**：在独立会话用已知数值和预期标签对照图表。

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 浏览器热重载后怎么找回样式，何时恢复补丁不能工作？

**研究主题**：功能与机制、缺陷与关键质疑、工程质量与复用

#### 完整回答

DSH 插件重载可清除带插件归属的 style 标签，而 Web 自定义元素仍保持登记。新版加载器遇到已登记时补回全局 CSS 表中缺失的标签，不重新载入模块；插件 apply 会同步调用恢复，卡片挂接时也可再做。恢复用 data-plugin-css 看是否已存在，有标签就跳过，找不到数据表时直接无动作。CSS 补在 head 尾部，保留表中的相对次序但未必保留和其他宿主样式的相对优先级。初次加载时并发共享 Promise，资源或注册失败可由后续尝试重新初始化；已经进入 error 的当前 React 卡片不会原地无限重试。

#### 证据与依据

**依据 1 · 源码核查**：[src/client/genui-runtime-styles.ts:17-47](https://github.com/lhuans/dsh-genui/blob/a4a58097058c1edf00e5c39b7ff8dfbd804c1db1/src/client/genui-runtime-styles.ts#L17-L47)

表、存在性判断和插入顺序。

<details>
<summary>查看原文（31行）</summary>

```text
/** Global `Map<string, string>` of `data-plugin-css` id to stylesheet text. */
export const GENUI_CSS_REGISTRY_KEY = '__dshGenuiCss'

/** `data-plugin` owner stamped on runtime-injected style tags. */
export const GENUI_CSS_OWNER = 'dsh-genui'

/**
 * Re-append every registered runtime stylesheet that is no longer in the
 * document. Safe to call at any time: unknown registry or present tags no-op.
 * Restored tags land at the end of <head> rather than their original position;
 * runtime tags keep their relative order (Map insertion order), and TinyVue
 * class names barely intersect the host's, so cascade shifts are accepted.
 * @returns whether at least one style tag was restored.
 */
export function ensureGenuiRuntimeStyles(): boolean {
  if (typeof document === 'undefined') return false
  const registry = (globalThis as unknown as Record<string, unknown>)[GENUI_CSS_REGISTRY_KEY]
  if (!(registry instanceof Map)) return false

  let restored = false
  for (const [tagId, css] of registry as Map<string, string>) {
    const selector = `style[data-plugin-css=${JSON.stringify(tagId)}]`
    if (document.querySelector(selector) !== null) continue
    const tag = document.createElement('style')
    tag.dataset.plugin = GENUI_CSS_OWNER
    tag.dataset.pluginCss = tagId
    tag.textContent = css
    document.head.appendChild(tag)
    restored = true
  }
  return restored
```

</details>

**依据 2 · 源码核查**：[src/client/load-genui-runtime.ts:15-47](https://github.com/lhuans/dsh-genui/blob/a4a58097058c1edf00e5c39b7ff8dfbd804c1db1/src/client/load-genui-runtime.ts#L15-L47)

已定义短路与初次加载失败退路。

<details>
<summary>查看原文（33行）</summary>

```text
export function loadGenuiRuntime(): Promise<void> {
  if (alreadyDefined()) {
    // A live plugin reload deletes the runtime's stylesheets (the loader owns
    // `style[data-plugin="dsh-genui"]`) while the custom element stays
    // registered. Restore them from the runtime's registry instead of
    // re-evaluating the bundle — an ESM script runs once per document.
    ensureGenuiRuntimeStyles()
    return Promise.resolve()
  }
  if (loading !== undefined) return loading
  if (typeof document === 'undefined') {
    return Promise.reject(new Error('dsh-genui: Vue runtime requires a document'))
  }
  loading = new Promise<void>((resolve, reject) => {
    const script = document.createElement('script')
    script.type = 'module'
    script.src = GENUI_RUNTIME_URL
    script.addEventListener('load', () => resolve(), { once: true })
    script.addEventListener('error', () => {
      loading = undefined
      script.remove()
      reject(new Error(`dsh-genui: failed to load ${GENUI_RUNTIME_URL}`))
    }, { once: true })
    document.head.appendChild(script)
  }).then(() => {
    // Styles are injected by the runtime during evaluation; restore only happens
    // on the alreadyDefined() short-circuit above (and from apply / CE mount).
    if (!alreadyDefined()) {
      loading = undefined
      throw new Error('dsh-genui: Vue runtime loaded but <dsh-genui-card> was not defined')
    }
  })
  return loading
```

</details>

**依据 3 · 源码核查**：[src/client/index.ts:34-39](https://github.com/lhuans/dsh-genui/blob/a4a58097058c1edf00e5c39b7ff8dfbd804c1db1/src/client/index.ts#L34-L39)

重载后同步恢复。

```text
export function apply(ctx: Context): void {
  // A live plugin reload deletes this plugin's style tags before re-running
  // apply(). Heal synchronously: the idle prefetch below can be starved in a
  // busy tab, leaving cards that survived the reload unstyled until then.
  ensureGenuiRuntimeStyles()
  prefetchGenuiRuntime()
```

**依据 4 · 源码核查**：[src/client/GenuiVueCard.tsx:39-76](https://github.com/lhuans/dsh-genui/blob/a4a58097058c1edf00e5c39b7ff8dfbd804c1db1/src/client/GenuiVueCard.tsx#L39-L76)

卡片挂载调用及错误可见状态。

<details>
<summary>查看原文（38行）</summary>

```text
  useEffect(() => {
    // Always call loadGenuiRuntime: when the CE is already defined (status
    // starts as ready), this only restores styles wiped by a live plugin
    // reload; when still loading, it fetches the runtime first.
    if (status === 'error') return
    let cancelled = false
    const wasLoading = status === 'loading'
    void loadGenuiRuntime().then(
      () => { if (!cancelled && wasLoading) setStatus('ready') },
      (err: unknown) => {
        console.error(err)
        if (!cancelled && wasLoading) setStatus('error')
      },
    )
    return () => { cancelled = true }
  }, [status])

  useLayoutEffect(() => {
    if (status !== 'ready') return
    const el = ref.current
    if (el === null) return
    el.content = content
    el.generating = generating
    el.isJsonComplete = isJsonComplete
    el.customActions = customActions
  }, [status, content, generating, isJsonComplete, customActions])

  if (status === 'error') {
    return createElement('div', {
      className,
      'data-dsh-genui-card-error': '',
    })
  }
  if (status !== 'ready') {
    return createElement('div', {
      className,
      'data-dsh-genui-card-pending': '',
      'aria-busy': true,
```

</details>

#### 缺口

- 未在真实宿主验证热重载、深浅主题与多卡片层叠结果。
  **影响**：已知样式恢复意图，不宜据此承诺视觉一致。
  **进一步探讨**：同一会话调整主题、重载并对比相同卡片组件状态。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 点击 continueChat 的状态实际去了哪里？

**研究主题**：功能与机制、缺陷与关键质疑、依赖、兼容与流程

#### 完整回答

动作需要非空 message 及宿主 inputActions。它拼接消息与 context.state 的 JSON，无法序列化时回退空对象，然后连续 setDraft 和 submit。由此推断卡片是会话输入的一种形式，代码未在此安排独立业务批准，也未返回逐个字段是否写入、是否被宿主再次提交或提交是否完成。表单只输入脱敏且预期可回到模型的数据，首次仅触发一次，并打开会话正文核对实际送出的字段与目标；若未确认，则从文本方式继续。

#### 证据与依据

**依据 1 · 源码核查**：[src/client/GenuiAssistantNodeView.tsx:82-103](https://github.com/lhuans/dsh-genui/blob/a4a58097058c1edf00e5c39b7ff8dfbd804c1db1/src/client/GenuiAssistantNodeView.tsx#L82-L103)

消息约束、整段 state 序列化以及提交。

<details>
<summary>查看原文（22行）</summary>

```text
  const customActions = useMemo<Record<string, ICustomAction>>(() => ({
    continueChat: {
      name: 'continueChat',
      description: 'Continue the chat with a follow-up user message.',
      // Match GenUI Chat: short button label + card state (formData, …) for the model.
      execute: (params, context) => {
        const message = typeof params === 'object' && params !== null && 'message' in params
          ? String((params as { message: unknown }).message)
          : ''
        if (message.trim().length === 0 || inputActions === undefined) return
        let stateJson = '{}'
        try {
          stateJson = JSON.stringify(context?.state ?? {})
        } catch {
          stateJson = '{}'
        }
        const draft = `${message},相关参数为：${stateJson}`
        inputActions.setDraft(draft)
        inputActions.submit()
      },
    },
  }), [inputActions])
```

</details>

**依据 2 · 源码核查**：[src/client/GenuiTextBody.tsx:51-59](https://github.com/lhuans/dsh-genui/blob/a4a58097058c1edf00e5c39b7ff8dfbd804c1db1/src/client/GenuiTextBody.tsx#L51-L59)

自定义动作跟随 schema 卡片。

```text
    nodes.push(
      <GenuiVueCard
        key={`schema-${i}`}
        className={css.card}
        content={segment.text}
        generating={streaming && !segment.complete}
        isJsonComplete={segment.complete}
        customActions={customActions}
      />,
```

#### 缺口

- 未测正在输入、并行会话及重复点击时宿主的输入队列。
  **影响**：不能把动作等同于外部审批、去重或成功。
  **进一步探讨**：用固定脱敏对象单次触发并核对会话最终用户消息。

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 新增设置卡显示的档位状态，何时可能没有持久保存？

**研究主题**：功能与机制、缺陷与关键质疑、工程质量与复用、效果与总成本

#### 完整回答

Web 新增插件配置槽位，设置卡提交前乐观显示，HTTP 返回错误则回滚局部状态。宿主 endpoint 依赖 settings 后续接入，接入前仍可改变内存控制。档位变化立即替换提示段，保存函数以异步方式调用 settings.update；HTTP POST 回当前运行时状态，持久化异常另外从日志回调上报。GET 的 persisted 字段反映设置关联是否已装配，并非逐次保存回执。卸载在 effect 中关闭当前提示段但避免保存卸载状态。若重启后档位不同，应核对插件配置及日志，而不能仅信当前卡片。

#### 证据与依据

**依据 1 · 源码核查**：[src/client/index.ts:34-54](https://github.com/lhuans/dsh-genui/blob/a4a58097058c1edf00e5c39b7ff8dfbd804c1db1/src/client/index.ts#L34-L54)

新增插件详情配置槽。

<details>
<summary>查看原文（21行）</summary>

```text
export function apply(ctx: Context): void {
  // A live plugin reload deletes this plugin's style tags before re-running
  // apply(). Heal synchronously: the idle prefetch below can be starved in a
  // busy tab, leaving cards that survived the reload unstyled until then.
  ensureGenuiRuntimeStyles()
  prefetchGenuiRuntime()
  const locale = (ctx as Context & { locale: LocaleHost }).locale
  const host = ctx as Context & { slots: AssistantSlotLedger & {
    inject(name: string, register: () => () => void): () => void
  } }
  ctx.effect(() => locale.register('dsh-genui', { zh, en }), 'dsh-genui: prompt mode copy')
  host.slots.inject('plugins.bundle.config', () => host.slots.register({
    name: 'plugins.bundle.config',
    key: BUNDLE_CONFIG_KEY,
    locale: 'dsh-genui',
  }, GenuiBundleConfig))
  // ui-chat owns assistant-step renderers and uses the `chat` locale namespace.
  // Omitting `locale` leaves `t` undefined and the view crashes; the slot then
  // abdicates to the built-in assistant-step (schemaJson shows as a Markdown
  // code fence — the failure mode users hit).
  host.slots.inject('conversation.chat.node', () => registerAssistantStep(host))
```

</details>

**依据 2 · 源码核查**：[src/client/genui-bundle-config.tsx:95-111](https://github.com/lhuans/dsh-genui/blob/a4a58097058c1edf00e5c39b7ff8dfbd804c1db1/src/client/genui-bundle-config.tsx#L95-L111)

乐观写及失败回滚。

<details>
<summary>查看原文（17行）</summary>

```text
  const write = useCallback(async (patch: Partial<GenuiPromptClientState>) => {
    if (busy || !available) return
    const previous = state
    const optimistic: GenuiPromptClientState = {
      mode: patch.mode ?? state.mode,
      showPromptToggle: patch.showPromptToggle ?? state.showPromptToggle,
    }
    setBusy(true)
    setState(optimistic)
    try {
      applyState(await postPromptUiState(patch))
    } catch {
      setState(previous)
      setAvailable(false)
    } finally {
      setBusy(false)
    }
```

</details>

**依据 3 · 源码核查**：[src/index.ts:149-210](https://github.com/lhuans/dsh-genui/blob/a4a58097058c1edf00e5c39b7ff8dfbd804c1db1/src/index.ts#L149-L210)

settings 接入、运行时状态和卸载。

<details>
<summary>查看原文（62行）</summary>

```text
  // The endpoint must read through this indirection because settings attach
  // asynchronously after the web route has already been registered.
  let currentControl: Pick<GenuiPromptControl, 'mode' | 'set'> = promptControl
  let showPromptToggle = config.showPromptToggle !== false
  let persistUi: ((state: { mode: GenuiPromptMode; showPromptToggle: boolean }) => void) | undefined
  let persistedAttached = false
  const endpointControl: GenuiPromptUiControl = {
    mode: () => currentControl.mode(),
    set: mode => currentControl.set(mode),
    showPromptToggle: () => showPromptToggle,
    setShowPromptToggle(show) {
      if (show === showPromptToggle) return showPromptToggle
      showPromptToggle = show
      persistUi?.({ mode: currentControl.mode(), showPromptToggle })
      return showPromptToggle
    },
    persisted: () => persistedAttached,
  }

  // Authoring starts at standard; disposal keeps a reloaded plugin from leaking the section.
  ctx.effect(() => {
    promptControl.set(DEFAULT_PROMPT_MODE)
    return () => promptControl.set('off')
  }, 'dsh-genui: prompt mode state')

  ctx.inject(['settings'], (settingsCtx) => {
    const settings = (settingsCtx as Context & { settings: PromptSettingsHost }).settings
    const scope = openPromptSettings(settings, {
      configMode: config.promptMode,
      configEnabled: config.promptEnabled !== false,
      configShowPromptToggle: config.showPromptToggle,
      schema: PromptSettings,
    })
    if (scope === undefined) {
      ctx.logger.warn('dsh-genui: prompt mode will not persist')
      return
    }
    ctx.logger.debug('dsh-genui: settings service attached')
    settingsCtx.effect(() => {
      showPromptToggle = scope.get().showPromptToggle !== false
      // Persist explicit choices, but never write the unload-time cleanup state.
      const persistedControl = createPersistedPromptControl(promptControl, scope, DEFAULT_PROMPT_MODE, {
        getShowPromptToggle: () => showPromptToggle,
        onError: error => {
          ctx.logger.warn('dsh-genui: failed to persist prompt state', error)
        },
        onPersist: mode => {
          ctx.logger.debug('dsh-genui: persisting prompt state mode=%s', mode)
        },
      })
      currentControl = persistedControl
      persistUi = state => {
        persistPromptUiState(scope, state, error => {
          ctx.logger.warn('dsh-genui: failed to persist prompt UI state', error)
        })
      }
      persistedAttached = true
      return () => {
        currentControl = promptControl
        persistUi = undefined
        persistedAttached = false
      }
```

</details>

**依据 4 · 源码核查**：[src/prompt-control.ts:152-174](https://github.com/lhuans/dsh-genui/blob/a4a58097058c1edf00e5c39b7ff8dfbd804c1db1/src/prompt-control.ts#L152-L174)

异步保存错误与即时 mode 返回。

<details>
<summary>查看原文（23行）</summary>

```text
export function createPersistedPromptControl(
  control: GenuiPromptControl,
  settings: GenuiPromptSettingsScope,
  initialMode: GenuiPromptMode,
  options: {
    getShowPromptToggle: () => boolean
    onError?: (error: unknown) => void
    onPersist?: (mode: GenuiPromptMode) => void
  },
): GenuiPromptControl {
  control.set(resolvePromptMode(settings.get(), initialMode))
  return {
    mode: control.mode,
    isEnabled: control.isEnabled,
    set(mode) {
      const next = control.set(mode)
      options.onPersist?.(next)
      void settings.update({
        mode: next,
        enabled: next !== 'off',
        showPromptToggle: options.getShowPromptToggle(),
      }).catch(error => options.onError?.(error))
      return next
```

</details>

**依据 5 · 源码核查**：[src/prompt-control.ts:245-278](https://github.com/lhuans/dsh-genui/blob/a4a58097058c1edf00e5c39b7ff8dfbd804c1db1/src/prompt-control.ts#L245-L278)

HTTP 读写字段、校验及返回。

<details>
<summary>查看原文（34行）</summary>

```text
export function createGenuiPromptControlHandler(
  control: GenuiPromptUiControl,
): (req: IncomingMessage, res: ServerResponse) => Promise<void> {
  return async (req, res) => {
    if (req.method === 'GET') {
      respond(res, 200, {
        mode: control.mode(),
        showPromptToggle: control.showPromptToggle(),
        ...(control.persisted === undefined ? {} : { persisted: control.persisted() }),
      })
      return
    }
    if (req.method !== 'POST') {
      respond(res, 405, { error: 'method-not-allowed' })
      return
    }
    try {
      const payload = await readJsonObject(req)
      const mode = isGenuiPromptMode(payload.mode) ? payload.mode : undefined
      const showPromptToggle = typeof payload.showPromptToggle === 'boolean'
        ? payload.showPromptToggle
        : undefined
      if (mode === undefined && showPromptToggle === undefined) {
        respond(res, 400, { error: 'mode-or-show-required' })
        return
      }
      if (mode !== undefined) control.set(mode)
      if (showPromptToggle !== undefined) control.setShowPromptToggle(showPromptToggle)
      respond(res, 200, {
        mode: control.mode(),
        showPromptToggle: control.showPromptToggle(),
      })
    } catch {
      respond(res, 400, { error: 'invalid-json' })
```

</details>

#### 缺口

- 没有执行重启或多客户端并发切换。
  **影响**：可读当前状态，不能把 HTTP 成功当作长期配置。
  **进一步探讨**：比较写入响应、宿主配置、重启后的数值及按钮显示。

<a id="research-q05"></a>

<a id="detail-section-15"></a>

### Q05 · 怎样比较卡片与文字对照，哪些问题值得下一步验证？

**研究主题**：采用判断、新假设与验证、效果与总成本

#### 完整回答

先用一张已知期望的脱敏图表与标准文本作对照，核对数值、标签和主题。只有需要传参数时才试一次续聊。初始耗费包含兼容检查、runtime 资源和生成输入；持续需核准数据和表单参数，错误则用原文与原数据回读，实际单位任务成本未知。可验证假设是按钮先显示将送出的字段与目标会话，用户确认后再向宿主提交，可能减少误传和重复消息。对同一合成表单记录正确字段、误传率和人工时间；若确认视图仍接受错误字段或增加时间而没有明显减少误发，先保持文字路径。

#### 证据与依据

**依据 1 · 源码核查**：[src/client/GenuiAssistantNodeView.tsx:87-101](https://github.com/lhuans/dsh-genui/blob/a4a58097058c1edf00e5c39b7ff8dfbd804c1db1/src/client/GenuiAssistantNodeView.tsx#L87-L101)

当前行为直接把整段 state 送入输入动作。

<details>
<summary>查看原文（15行）</summary>

```text
      execute: (params, context) => {
        const message = typeof params === 'object' && params !== null && 'message' in params
          ? String((params as { message: unknown }).message)
          : ''
        if (message.trim().length === 0 || inputActions === undefined) return
        let stateJson = '{}'
        try {
          stateJson = JSON.stringify(context?.state ?? {})
        } catch {
          stateJson = '{}'
        }
        const draft = `${message},相关参数为：${stateJson}`
        inputActions.setDraft(draft)
        inputActions.submit()
      },
```

</details>

**依据 2 · 源码核查**：[src/client/genui-runtime-styles.ts:23-45](https://github.com/lhuans/dsh-genui/blob/a4a58097058c1edf00e5c39b7ff8dfbd804c1db1/src/client/genui-runtime-styles.ts#L23-L45)

样式恢复可作为同卡片视觉对照的变量。

<details>
<summary>查看原文（23行）</summary>

```text
/**
 * Re-append every registered runtime stylesheet that is no longer in the
 * document. Safe to call at any time: unknown registry or present tags no-op.
 * Restored tags land at the end of <head> rather than their original position;
 * runtime tags keep their relative order (Map insertion order), and TinyVue
 * class names barely intersect the host's, so cascade shifts are accepted.
 * @returns whether at least one style tag was restored.
 */
export function ensureGenuiRuntimeStyles(): boolean {
  if (typeof document === 'undefined') return false
  const registry = (globalThis as unknown as Record<string, unknown>)[GENUI_CSS_REGISTRY_KEY]
  if (!(registry instanceof Map)) return false

  let restored = false
  for (const [tagId, css] of registry as Map<string, string>) {
    const selector = `style[data-plugin-css=${JSON.stringify(tagId)}]`
    if (document.querySelector(selector) !== null) continue
    const tag = document.createElement('style')
    tag.dataset.plugin = GENUI_CSS_OWNER
    tag.dataset.pluginCss = tagId
    tag.textContent = css
    document.head.appendChild(tag)
    restored = true
```

</details>

**依据 3 · 源码核查**：[src/prompt-control.ts:166-174](https://github.com/lhuans/dsh-genui/blob/a4a58097058c1edf00e5c39b7ff8dfbd804c1db1/src/prompt-control.ts#L166-L174)

设置持久化有独立成本及确认条件。

```text
    set(mode) {
      const next = control.set(mode)
      options.onPersist?.(next)
      void settings.update({
        mode: next,
        enabled: next !== 'off',
        showPromptToggle: options.getShowPromptToggle(),
      }).catch(error => options.onError?.(error))
      return next
```

#### 缺口

- 未有同题图表/文字、真实网页或不同模型的对照。
  **影响**：受限建议仅限隔离的公开数据。
  **进一步探讨**：在同模型、同输入和相同合格判据下记录正确性和总耗时。

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)
