# DSH GenUI

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)

源码版本：[dbc4d87](https://github.com/omdsh-dev/dsh-genui/tree/dbc4d872d5f886efedfd62bc4b8e53443145abd6)

<!-- BEGIN META -->
[![GitHub ★ 1,117](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=1%2C117&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/omdsh-dev/dsh-genui) [![npm 30d 50,926](https://img.shields.io/static/v1?label=npm+30d&message=50%2C926&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@changfenhuang/dsh-genui) [![最新发布 2026-11-22](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-22&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@changfenhuang/dsh-genui)
<!-- END META -->

> **功能**：在 DeepSeek Harness 会话中渲染结构化图表、交互控件和自定义视觉片段，并提供独立 HTML 导出。

> **亮点**：把结构呈现、选择聚合和任务反馈接进一个会话。新 visual 提供局部版式和行为自由度，条件与结构型控件不同。[Q01](#research-q01) [Q03](#research-q03)

> **主要限制**：看见本地反馈、发出动作和业务完成不能等同。聚合过滤不覆盖独立输入动作，导出可能携带通过会话读取的图像字节和代码。[Q02](#research-q02) [Q04](#research-q04)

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
  - [Q01 · 结构化片段怎样从模型到达界面？](#detail-section-11)
  - [Q02 · 聚合、单输入动作与回复如何分别确认？](#detail-section-12)
  - [Q03 · 新 visual 节点和结构化控件有什么不同？](#detail-section-13)
  - [Q04 · HTML 导出会把什么移出原会话？](#detail-section-14)
  - [Q05 · 什么任务值得试，如何验证回执与分享？](#detail-section-15)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：经常在 DSH Web 对话中比较选项、收集非敏选择或预览内容的人，可以在同一会话内检查结果和反馈。

查看纯文本或 Markdown，再人工回填选择；需要版式时另建网页或导出经过审查的静态文件。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 有限选项 | 收集非敏响应 | 要确认实际回执 |
| 独立视觉节点 | 预览小型视觉稿 | 隔离帧的操作与宿主动作分开 |
| HTML 导出 | 打包可移植组件和媒体 | 须审查实际代码与素材授权 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| 适配的 DSH Web | 主要交互必需 | 加载浏览器渲染器 | 围栏可能只显示文本 |
| 工具与会话服务 | 特定动作需要 | 检查及回传选择 | 控件可见不能证明动作可用 |
| 导出运行时与已授权资源 | 独立分享时需要 | 生成可用文件 | 可能保留外链或报告不可导出 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 预览 | 在目标会话生成合成对照 | 方案及字段可核对 |
| 反馈 | 提交一次非敏选择 | 回查目标会话结果 |
| 分享 | 确认素材和代码范围后导出 | 先断网回读，素材不明时退回文字 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次 | 客户端与模型调用 | 挑选和验证结构 | 实际用时与金额未知 |
| 持续 | 按需装载媒体或引擎 | 审阅动作和导出 | 体积待测 |
| 失败 | 可能再次调用模型 | 回读记录和切换文字 | 频次未知 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 结构比较 | 宿主入口与聚合动作 | 实际用时变化 |
| 视觉预览 | 受限帧和尺寸、错误提示 | 实际浏览器覆盖 |
| 导出 | 内嵌规格与部分媒体 | 离线成功率 |

> **思考**：看见本地反馈、发出动作和业务完成不能等同。聚合过滤不覆盖独立输入动作，导出可能携带通过会话读取的图像字节和代码。[Q02](#research-q02) [Q04](#research-q04)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：把结构呈现、选择聚合和任务反馈接进一个会话。新 visual 提供局部版式和行为自由度，条件与结构型控件不同。[Q01](#research-q01) [Q03](#research-q03)

宿主、客户端和导出分别运行。核验结构不能代替会话收件，导出的媒体授权需要独立检查。

<a id="detail-section-5"></a>

### 1.4 主要限制

看见本地反馈、发出动作和业务完成不能等同。聚合过滤不覆盖独立输入动作，导出可能携带通过会话读取的图像字节和代码。[Q02](#research-q02) [Q04](#research-q04)

<a id="detail-section-6"></a>

### 1.5 使用建议

先检查同一会话的非敏回传，未见回执先停止。导出只使用已批准的素材和实际代码内容。[Q05](#research-q05)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定 Git 版本确认挂载、表单动作、新 visual 和导出数据路径。实际适配与回执改进未运行验证。

- 已检查：作者 README、包清单、源码路径 src/client/artifact/html.ts、src/client/artifact/media.ts、src/client/blocks/forms.tsx、src/client/blocks/render-node.tsx、src/client/blocks/visual-document.ts、src/client/blocks/visual.tsx、src/client/guard.ts、src/client/index.tsx、src/plugin/index.ts、tsdown.config.ts 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定 Git 核查宿主与浏览器入口、聚合动作、新 visual 和独立导出。未执行浏览器、插件或测试。
- 下一步：用非敏选择核对实际会话回执；用合成视觉片段和授权图片断网检查导出，确认内容与预期一致。

**分析版本**

- **仓库**：[omdsh-dev/dsh-genui](https://github.com/omdsh-dev/dsh-genui)
- **版本号**：0.17.0（[固定提交 dbc4d87](https://github.com/omdsh-dev/dsh-genui/tree/dbc4d872d5f886efedfd62bc4b8e53443145abd6)）
- **版本日期**：2026-12-03（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

在动作后显示目标会话的确认，在导出前显示实际复制范围，可能减少重复操作和分享误判。[Q05](#research-q05)

用非敏选择核对实际会话回执；用合成视觉片段和授权图片断网检查导出，确认内容与预期一致。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 27 | 6345 | — | — | 105951 |
| .mts | source | 2 | 707 | 543 | 136 | — |
| .mjs | source | 45 | 7540 | 6691 | 633 | — |
| .mjs | example | 6 | 583 | 519 | 49 | — |
| .mjs | test | 14 | 1337 | 1301 | 27 | — |
| .js | source | 4 | 2649 | 2224 | 139 | — |
| .cjs | source | 2 | 411 | 304 | 86 | — |
| .ts | source | 105 | 24953 | 20412 | 3460 | — |
| .tsx | source | 44 | 12187 | 9744 | 1920 | — |
| .ts | example | 1 | 127 | 126 | 3 | — |
| .ts | test | 66 | 10635 | 9141 | 624 | — |
| .md | test | 3 | 112 | — | — | 985 |
| .tsx | test | 110 | 20319 | 17684 | 1061 | — |

</details>

**活跃度**

Issue 活跃度数据暂未获取（查询日期：2026-12-08），可前往 [GitHub Issues](https://github.com/omdsh-dev/dsh-genui/issues) 查看。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：GenUI 能否让结构化答案或新视觉稿在对话中可复核地交付？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 结构化片段怎样从模型到达界面？

**研究主题**：场景与需求、功能与机制、贡献与相对优势、依赖、兼容与流程

#### 完整回答

反复向 DSH 提交有限选项、做比较或审阅一页视觉稿的用户，可以在现有对话完成布置和回收，省去复制到另一页面的步骤。宿主按配置注入围栏指引，工具服务存在时注册渲染与校验入口。浏览器装入会话围栏渲染和动作处理，必要时还可用工具结果槽。缺少其中一个服务时，不保证提示、页面表现和回传全部就绪。新版构建显式外置 react-dom，避免插件自行引入另一份 React DOM；具体宿主版本和浏览器适配仍需实测。

#### 证据与依据

**依据 1 · 源码核查**：[src/plugin/index.ts:310-328](https://github.com/omdsh-dev/dsh-genui/blob/dbc4d872d5f886efedfd62bc4b8e53443145abd6/src/plugin/index.ts#L310-L328)

宿主真实挂载围栏指引。

<details>
<summary>查看原文（19行）</summary>

```text
/** 注册 GenUI 围栏提示词、工具及可选宿主能力。 */
export function apply(ctx: Context, config?: GenuiPluginConfig): void {
  installDshGoNative(ctx, config?.fenceSection !== false)
  const renderUiToolEnabled = config?.renderUiTool !== false
  const fenceText = config?.fenceSection === 'minimal' ? GENUI_MINIMAL_SECTION_TEXT : GENUI_SECTION_TEXT
  const ownFenceText = renderUiToolEnabled ? fenceText : fenceText.replace(`${RENDER_UI_TOOL_GUIDANCE}\n`, '')
  let bundledRaw: string | undefined
  ctx.systemPrompt.section({
    name: 'genui:reference',
    order: ctx.systemPrompt.getSectionOrder('STRUCTURED_OUTPUT'),
    interpolate: false,
    text: () => COMPONENT_REFERENCE_PLACEHOLDER,
  })
  if (config?.fenceSection !== false) {
    ctx.systemPrompt.section({
      name: 'genui:fence',
      order: ctx.systemPrompt.getSectionOrder('STRUCTURED_OUTPUT'),
      text: () => ownFenceText,
    })
```

</details>

**依据 2 · 源码核查**：[src/plugin/index.ts:377-388](https://github.com/omdsh-dev/dsh-genui/blob/dbc4d872d5f886efedfd62bc4b8e53443145abd6/src/plugin/index.ts#L377-L388)

可用时注册实际渲染和校验工具。

<details>
<summary>查看原文（12行）</summary>

```text
  installFenceFeedback(ctx, config?.fenceFeedback !== false, renderUiToolEnabled)
  // Hosts without tool access keep the fence channel. The dependency fiber
  // starts whenever tools becomes available and unloads its registrations
  // before either the service or this plugin is replaced.
  ctx.inject(['tools'], (toolsCtx) => {
    toolsCtx.effect(function* () {
      if (renderUiToolEnabled) {
        yield toolsCtx.tools.register(createRenderUiTool())
      }
      yield toolsCtx.tools.register(createValidateDshUiTool(config?.fenceSection !== false))
    }, 'dsh-genui: model tools')
  })
```

</details>

**依据 3 · 源码核查**：[src/client/index.tsx:153-180](https://github.com/omdsh-dev/dsh-genui/blob/dbc4d872d5f886efedfd62bc4b8e53443145abd6/src/client/index.tsx#L153-L180)

浏览器装入 DOM 和动作回调。

<details>
<summary>查看原文（28行）</summary>

```text
/** Cordis client entry: install the fence renderer on boot, the keyed
 * toolview for the render_ui tool, and the session panel dock; returning the
 * disposers lets cordis tear all registrations down on plugin unload. */
export function apply(ctx: Context): () => void {
  // Provider 提交所属线程身份和专属操作路由；DOM renderer 继续忽略这些 surface。
  ctx.inject(['genuiSidechat'], scope => {
    scope.effect(() => installSidechatAdapter(scope.get('genuiSidechat') as Partial<SidechatSurfaceService> | undefined), 'genui: host sidechat surface')
  })
  // BetterSidebar 保留现有 service，并沿用通用 sidechat surface contract。
  ctx.inject(['betterSidebar'], scope => {
    scope.effect(() => installSidechatAdapter(scope.get('betterSidebar') as Partial<SidechatSurfaceService> | undefined), 'genui: sidechat surface')
  })
  // Language: follow the host's DSH language preference when the deployment
  // ships the locale service, otherwise fall back to browser detection. Read
  // OPTIONALLY (never declared in `inject`) so a host without the
  // service still renders — a declared-but-absent service would park the
  // fiber forever and kill all GenUI rendering.
  const localeDispose = bridgeHostLocale(ctx)
  const fileLinkAvailability = createFileLinkAvailability(ctx as unknown as FileLinkCordisContext)
  console.info('[genui] client active; fence-channel=dom')
  // Armed before the renderer so a fence mounted during install is not missed.
  const disposers: Array<() => void> = [
    localeDispose,
    prefetchOnFirstFence(),
    installDomFenceRenderer(ctx, (sessionId, action, payload) => sendInlineGenuiAction(ctx, sessionId, action, payload), fileLinkAvailability),
  ]
  // Achievement toasts (0.9.5): a body-level stack independent of the panel.
  disposers.push(mountAchievementToasts())
```

</details>

**依据 4 · 源码核查**：[tsdown.config.ts:24-33](https://github.com/omdsh-dev/dsh-genui/blob/dbc4d872d5f886efedfd62bc4b8e53443145abd6/tsdown.config.ts#L24-L33)

React 和 React DOM 依赖共同外置。

<details>
<summary>查看原文（10行）</summary>

```text
/** Module-table entries this bundle may leave external: platform seed rows
 * (react family, cordis, ui-primitives) answered by the loader's require.
 * `react-dom` and `react-dom/client` join the list for the DOM render channel
 * (pure-plugin fence rendering mounts its own React roots): a bundled
 * react-dom would pair with the host's external React and crash on
 * `ReactCurrentBatchConfig` whenever their majors differ. */
const EXTERNALS = [
  'react', 'react/jsx-runtime', 'react-dom', 'react-dom/client', '@deepseek-ai/cordis', '@deepseek-ai/dsh-client-ui-primitives',
]

```

</details>

#### 缺口

- 未执行实际宿主围栏渲染
  **影响**：不能证明目标客户端导入或反馈完整
  **进一步探讨**：用合成结果核对指定 DSH 与 React 版本的客户端状态

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 聚合、单输入动作与回复如何分别确认？

**研究主题**：功能与机制、缺陷与关键质疑、工程质量与复用

#### 完整回答

聚合表单过滤隐藏值、无效数字和密码字段。某些动作可以只做本地判卷并立刻反馈，无需调用模型。另一方面单项输入事件会将当前值交给相应动作。密码不被持久聚合这条保障不能用于推断独立动作也可以输入敏感值。回传按动作所属会话寻找 conversation，不存在时直接返回；失败可能只记录日志或无提示，控件仍可点。应检查目标会话确实收到动作并生成可验收结果，再决定是否重试。

#### 证据与依据

**依据 1 · 源码核查**：[src/client/blocks/forms.tsx:90-111](https://github.com/omdsh-dev/dsh-genui/blob/dbc4d872d5f886efedfd62bc4b8e53443145abd6/src/client/blocks/forms.tsx#L90-L111)

聚合过滤隐藏及敏感字段。

<details>
<summary>查看原文（22行）</summary>

```text
  const t = useT()
  // Values under a false `when` condition are invisible to the reader, so they
  // are invisible to the submit too: excluded from the payload and from the
  // required set (a hidden field must not look unanswered).
  const hidden = answers?.hidden ?? EMPTY_KEYS
  const visible = <T,>(record: Readonly<Record<string, T>>): Record<string, T> =>
    Object.fromEntries(Object.entries(record).filter(([key]) => !hidden.has(key)))
  const recorded = visible(answers?.answers ?? {})
  const multiRecorded = visible(answers?.multiAnswers ?? {})
  const fields = visible(answers?.fields ?? {})
  const validFields = Object.fromEntries(Object.entries(fields).filter(([id]) => !answers?.invalidNumericFields.has(id)))
  const expected = node.groups?.filter(group => !hidden.has(group))
  // One shared notion of "filled fields" for answered/ready/payload: non-blank
  // values only, secrets (password inputs) never collected into submit.
  const filledFields = Object.fromEntries(
    Object.entries(validFields).filter(([id, v]) => {
      if (v.trim() === '' || answers?.secretFields.has(id)) return false
      const member = answers?.registry.members.get(id)
      return member?.kind !== 'field' || member.fieldType !== 'date-picker'
        || isDatePickerValueValid(v, member.datePicker?.mode ?? 'single', member.datePicker?.min, member.datePicker?.max)
    }),
  )
```

</details>

**依据 2 · 源码核查**：[src/client/blocks/forms.tsx:194-213](https://github.com/omdsh-dev/dsh-genui/blob/dbc4d872d5f886efedfd62bc4b8e53443145abd6/src/client/blocks/forms.tsx#L194-L213)

区分判卷与发送给动作 provider。

<details>
<summary>查看原文（20行）</summary>

```text
    <div className={css.submitRow}>
      <button
        type="button"
        className={`${css.button} ${css.primary} ${css.submit}`}
        disabled={!ready}
        onClick={ready ? () => {
          if (shouldGradeLocally) {
            // Local grading: immediate in-place result, no model round trip.
            answers?.setLocked(true)
          } else if (node.action !== undefined && onAction !== undefined) {
            // `ready` already guarantees this branch, but the narrow keeps
            // the optional-action type honest.
            onAction(node.action, {
              type: 'submit',
              answers: collectedAnswers,
              ...(Object.keys(filledFields).length > 0 ? { fields: filledFields } : {}),
              total,
              answered,
            })
          }
```

</details>

**依据 3 · 源码核查**：[src/client/blocks/forms.tsx:434-445](https://github.com/omdsh-dev/dsh-genui/blob/dbc4d872d5f886efedfd62bc4b8e53443145abd6/src/client/blocks/forms.tsx#L434-L445)

独立动作发值，另外的持久路径检查 secret。

<details>
<summary>查看原文（12行）</summary>

```text
  const send = (submit: boolean): void => {
    if (numeric && value.trim() !== '' && parseDecimalNumber(value) === undefined) return
    if (action !== undefined && onAction !== undefined) {
      lastSent.current = value
      onAction(action, { type: 'input', value, ...(id !== undefined ? { id } : {}), ...(submit ? { submit: true } : {}) })
    }
  }
  const ime = useImeComposing()
  // renderNode 按字段标识和类型设置输入项身份，流式更新或切换标签页后不会串到其他字段。
  useEffect(() => {
    if (!secret && id !== undefined && value.trim() !== '') setField?.(id, value)
  }, [id, value, secret, setField])
```

</details>

**依据 4 · 源码核查**：[src/client/index.tsx:140-150](https://github.com/omdsh-dev/dsh-genui/blob/dbc4d872d5f886efedfd62bc4b8e53443145abd6/src/client/index.tsx#L140-L150)

按会话发送并可能静默丢弃失败。

<details>
<summary>查看原文（11行）</summary>

```text
function sendInlineGenuiAction(ctx: Context, sessionId: SessionId, action: string, payload: Record<string, unknown>): void {
  const scoped = ctx.sessions.scope(sessionId)
  const conversation = scoped?.get('conversation') as IConversation | undefined
  if (conversation === undefined) return
  const payloadText = Object.keys(payload).length === 0
    ? ''
    : t('action.payload', { json: JSON.stringify(payload) })
  void conversation.send(t('action.inline', { action, payload: payloadText })).catch(() => {
    // A failed prompt (session gone, agent busy) drops the action;
    // the UI stays interactive — the component is not disabled.
  })
```

</details>

#### 缺口

- 没有繁忙或断开的运行会话下的失败回执
  **影响**：不知实际界面与消息状态是否一致
  **进一步探讨**：发送一个合成选择，观察回执和重复操作后的记录

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 新 visual 节点和结构化控件有什么不同？

**研究主题**：功能与机制、贡献与相对优势、缺陷与关键质疑、工程质量与复用

#### 完整回答

新的 visual 可用原样、非空且长度受限的 HTML 片段绘制票面或局部交互。守卫收窄类型后，渲染分发把它送进独立 sandbox iframe。源码允许局部脚本，施加默认内容策略，父侧只接对应帧的就绪、尺寸和错误并提供主题。这个数据桥不等于结构化表单的会话动作。自定义版式与局部行为提供新表达范围，适合小范围视觉稿；不宜把未复核的模型视觉内容当可信订单、审批表或数据运算结果。

#### 证据与依据

**依据 1 · 源码核查**：[src/client/guard.ts:930-934](https://github.com/omdsh-dev/dsh-genui/blob/dbc4d872d5f886efedfd62bc4b8e53443145abd6/src/client/guard.ts#L930-L934)

守卫保留符合长度约束的 HTML 字符串。

```text
    case 'visual': {
      const html = v.html
      if (typeof html !== 'string' || html.length > GENUI_LIMITS.maxCode || !html.trim()) return null
      return { type: 'visual', html, ...opt('title', str(v.title, GENUI_LIMITS.maxString)) }
    }
```

**依据 2 · 源码核查**：[src/client/blocks/render-node.tsx:645-647](https://github.com/omdsh-dev/dsh-genui/blob/dbc4d872d5f886efedfd62bc4b8e53443145abd6/src/client/blocks/render-node.tsx#L645-L647)

实际 visual 渲染分发。

```text
    case 'mermaid': return <MermaidNode key={key} node={node} />
    case 'svg': return <SvgNode key={key} node={node} />
    case 'visual': return <VisualNode key={key} node={node} />
```

**依据 3 · 源码核查**：[src/client/blocks/visual.tsx:35-55](https://github.com/omdsh-dev/dsh-genui/blob/dbc4d872d5f886efedfd62bc4b8e53443145abd6/src/client/blocks/visual.tsx#L35-L55)

隔离帧及父侧消息类型边界。

<details>
<summary>查看原文（21行）</summary>

```text
    function receive(event: MessageEvent) {
      const data = event.data
      if (event.source !== frame.contentWindow || event.origin !== 'null' || data?.bridge !== VISUAL_BRIDGE) return
      if (data.type === 'ready') sendTheme()
      if (data.type === 'height' && typeof data.value === 'number' && Number.isFinite(data.value) && data.value >= 0) {
        // Use the live HTML bridge's scrollable frame ceiling for oversized content.
        setHeight(Math.min(4096, Math.ceil(data.value)))
      }
      if (data.type === 'error' && typeof data.value === 'string') setError(data.value.slice(0, 800))
    }
    view.addEventListener('message', receive)
    const changes = new view.MutationObserver(sendTheme)
    const themeAttributes = { attributes: true, attributeFilter: ['class', 'style', 'data-ds-dark-theme'] }
    changes.observe(owner.body, themeAttributes)
    changes.observe(owner.documentElement, themeAttributes)
    return () => { changes.disconnect(); view.removeEventListener('message', receive) }
  }, [])
  return <>
    <iframe ref={frameRef} title={title} className={css.frame} sandbox="allow-scripts"
      referrerPolicy="no-referrer" srcDoc={doc} style={{ height }} />
    {error && <div role="alert">{t('block.visualError', { message: error })}</div>}
```

</details>

**依据 4 · 源码核查**：[src/client/blocks/visual-document.ts:65-73](https://github.com/omdsh-dev/dsh-genui/blob/dbc4d872d5f886efedfd62bc4b8e53443145abd6/src/client/blocks/visual-document.ts#L65-L73)

构造带内容策略的嵌套帧。

```text
export function buildVisualDocument(html: string, label: string, locale: LocaleId): string {
  const lang = locale === 'zh' ? 'zh-CN' : 'en'
  const head = (frames: string) => `<!doctype html><html lang="${lang}"><head><meta charset="utf-8">
<meta http-equiv="Content-Security-Policy" content="${LOCAL_POLICY}; frame-src ${frames}">
<meta name="referrer" content="no-referrer"><meta name="viewport" content="width=device-width,initial-scale=1">`
  const content = `${head("'none'")}<style>${contentStyle}</style><script>${contentBridge}</script></head><body>${html}</body></html>`
  return `${head('about:')}<style>html,body,iframe{margin:0;width:100%;height:100%;border:0;display:block}html{color-scheme:light dark}</style></head>
<body><iframe sandbox="allow-scripts" referrerpolicy="no-referrer" title="${escapeAttribute(label)}" srcdoc="${escapeAttribute(content)}"></iframe><script>${relay}</script></body></html>`
}
```

#### 缺口

- 无实际多浏览器运行与资源限制证据
  **影响**：不能据此宣称隔离机制已广泛验证
  **进一步探讨**：只用受控合成素材回读预览、错误提示与断网行为

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · HTML 导出会把什么移出原会话？

**研究主题**：依赖、兼容与流程、缺陷与关键质疑、工程质量与复用、效果与总成本

#### 完整回答

导出把规格、运行时和需要的引擎装进 HTML。编辑者可随会话身份读取文件的同源图片并内嵌字节，副本接收者不必通过原会话授权就能在文件中看到这些像素。所以分享前要独立确认素材授权。跨域或读取失败会保留原引用，不保证离线可见。新版带 visual 的产物允许本地帧重建且可携带片段代码，应按可执行文件内容审阅，不能仅把它当截图。不可移植类型和必要运行资产获取失败时导出明确报错。

#### 证据与依据

**依据 1 · 源码核查**：[src/client/artifact/media.ts:56-75](https://github.com/omdsh-dev/dsh-genui/blob/dbc4d872d5f886efedfd62bc4b8e53443145abd6/src/client/artifact/media.ts#L56-L75)

同源带会话凭据请求图片并嵌入字节。

<details>
<summary>查看原文（20行）</summary>

```text
/** Read same-origin images with the active host session. The HTML stores each source once. */
export async function inlineStandaloneMedia(spec: GenuiSpec, baseURI: string, fetchImpl = fetch): Promise<Map<string, string>> {
  const base = new URL(baseURI)
  const sources = new Set(collectGenuiMediaRefs(spec).filter(ref => ref.image).map(ref => ref.src))
  const media = new Map<string, string>()
  for (const src of sources) {
    if (src === '') continue
    try {
      const url = new URL(src, base)
      if (url.protocol !== base.protocol || url.host !== base.host) continue
      const response = await fetchImpl(url.href, { credentials: 'same-origin' })
      const mime = response.headers.get('content-type')?.split(';', 1)[0]?.trim().toLowerCase()
      if (response.ok && mime?.startsWith('image/')) {
        media.set(src, bytesToDataUrl(new Uint8Array(await response.arrayBuffer()), mime))
      }
    } catch {
      // The original reference remains available in the exported spec.
    }
  }
  return media
```

</details>

**依据 2 · 源码核查**：[src/client/artifact/html.ts:106-132](https://github.com/omdsh-dev/dsh-genui/blob/dbc4d872d5f886efedfd62bc4b8e53443145abd6/src/client/artifact/html.ts#L106-L132)

媒体、规格及运行时打包，新 visual 开启本地帧。

<details>
<summary>查看原文（27行）</summary>

```text
  const htmlArtifact = { ...artifact, spec: resolveMediaUrls(artifact.spec, baseURI) }
  const encodedArtifact = bytesToBase64(new TextEncoder().encode(JSON.stringify(htmlArtifact)))
  const portability = analyzeGenuiPortability(artifact.spec)
  const engines = portability.requiredAssets.map(name => {
    const bytes = bundles.get(`${name}.js`)
    if (bytes === undefined) throw new GenuiExportError('asset-fetch-failed', `${name}.js: bundle unavailable`)
    return bundleElement(name, bytes)
  }).join('\n')
  const runtime = bundles.get('standalone-runtime.js')
  if (runtime === undefined) throw new GenuiExportError('runtime-fetch-failed', 'standalone-runtime.js: bundle unavailable')
  const csp = "default-src 'none'; script-src 'unsafe-inline' blob:; style-src 'unsafe-inline'; font-src data:; img-src 'self' data: blob: https: http:; media-src 'self' data: blob: https: http:; connect-src 'none'; object-src 'none'; base-uri 'none'; form-action 'none'"
    + (portability.hasVisual ? '; frame-src about:' : '')
  return `<!doctype html>
<html lang="${artifact.presentation.locale === 'zh' ? 'zh-CN' : 'en'}">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width,initial-scale=1">
  <title>${escapeHtml(artifact.spec.title ?? 'GenUI')}</title>
  <meta http-equiv="Content-Security-Policy" content="${csp}">
  <style>${STANDALONE_THEME_CSS}</style>
</head>
<body${artifact.presentation.theme === 'dark' ? ' data-ds-dark-theme' : ''}>
  <main id="genui-root"></main>
  <script type="application/octet-stream" id="genui-artifact">${encodedArtifact}</script>
  ${mediaPayload(media)}
  ${engines}
  ${bundleElement('runtime', runtime)}
```

</details>

**依据 3 · 源码核查**：[src/client/artifact/html.ts:145-157](https://github.com/omdsh-dev/dsh-genui/blob/dbc4d872d5f886efedfd62bc4b8e53443145abd6/src/client/artifact/html.ts#L145-L157)

生成前校验 artifact 并拒绝不可移植类型。

<details>
<summary>查看原文（13行）</summary>

```text
export async function buildStandaloneHtml(rawArtifact: GenuiArtifactV1): Promise<string> {
  const artifact = parseGenuiArtifact(rawArtifact)
  if (artifact === null) throw new GenuiExportError('artifact-invalid', 'invalid GenUI artifact')
  const report = analyzeGenuiPortability(artifact.spec)
  if (report.customTypes.length > 0) {
    throw new GenuiExportError('unsupported-custom-component', `custom components: ${report.customTypes.join(', ')}`)
  }
  const baseURI = typeof document === 'undefined' ? 'about:blank' : document.baseURI
  const spec = baseURI === 'about:blank' ? artifact.spec : resolveMediaUrls(artifact.spec, baseURI)
  const media = baseURI === 'about:blank' ? undefined : await inlineStandaloneMedia(spec, baseURI)
  const names = [...report.requiredAssets.map(name => `${name}.js`), 'standalone-runtime.js']
  const results = await Promise.all(names.map(async name => [name, await cachedBundle(name, name === 'standalone-runtime.js' ? 'runtime' : name.slice(0, -3) as GenuiStandaloneAsset)] as const))
  return createStandaloneHtmlDocument({ ...artifact, spec }, new Map(results), baseURI, media)
```

</details>

#### 缺口

- 没有带 visual 和图片的实际导出回读
  **影响**：无法保证不同浏览器的文件表现与体积
  **进一步探讨**：用已授权合成图像断网检查包含的内容

<a id="research-q05"></a>

<a id="detail-section-15"></a>

### Q05 · 什么任务值得试，如何验证回执与分享？

**研究主题**：效果与总成本、采用判断、新假设与验证

#### 完整回答

可从一次非敏选择对照表试用：在同一会话核对渲染内容，做一次选择，并确认选项值回到正确消息或后续处理。只做视觉稿时用合成素材，不把其本地点击当业务提交。普通文本仍能完成任务，使用插件增加版式复核、客户端兼容检查及分享前素材审查。没有明确回执、导出异常或出现未获许可资源时停止试用，回退文字和已批准的附件。

可尝试增加到达哪一会话的动作确认，以及导出将嵌入的内容提示。相同非敏对照任务分别使用纯文本、现有控件和带回执的控件，比较重复操作、错误投递与实际审核时间。若没有改进，保留纯文本流程即可。

#### 证据与依据

**依据 1 · 源码核查**：[src/client/index.tsx:140-150](https://github.com/omdsh-dev/dsh-genui/blob/dbc4d872d5f886efedfd62bc4b8e53443145abd6/src/client/index.tsx#L140-L150)

明确失败路径及会话边界。

<details>
<summary>查看原文（11行）</summary>

```text
function sendInlineGenuiAction(ctx: Context, sessionId: SessionId, action: string, payload: Record<string, unknown>): void {
  const scoped = ctx.sessions.scope(sessionId)
  const conversation = scoped?.get('conversation') as IConversation | undefined
  if (conversation === undefined) return
  const payloadText = Object.keys(payload).length === 0
    ? ''
    : t('action.payload', { json: JSON.stringify(payload) })
  void conversation.send(t('action.inline', { action, payload: payloadText })).catch(() => {
    // A failed prompt (session gone, agent busy) drops the action;
    // the UI stays interactive — the component is not disabled.
  })
```

</details>

**依据 2 · 源码核查**：[src/client/blocks/forms.tsx:194-213](https://github.com/omdsh-dev/dsh-genui/blob/dbc4d872d5f886efedfd62bc4b8e53443145abd6/src/client/blocks/forms.tsx#L194-L213)

可单独核对本地反馈及后端回传。

<details>
<summary>查看原文（20行）</summary>

```text
    <div className={css.submitRow}>
      <button
        type="button"
        className={`${css.button} ${css.primary} ${css.submit}`}
        disabled={!ready}
        onClick={ready ? () => {
          if (shouldGradeLocally) {
            // Local grading: immediate in-place result, no model round trip.
            answers?.setLocked(true)
          } else if (node.action !== undefined && onAction !== undefined) {
            // `ready` already guarantees this branch, but the narrow keeps
            // the optional-action type honest.
            onAction(node.action, {
              type: 'submit',
              answers: collectedAnswers,
              ...(Object.keys(filledFields).length > 0 ? { fields: filledFields } : {}),
              total,
              answered,
            })
          }
```

</details>

**依据 3 · 源码核查**：[src/client/artifact/media.ts:56-75](https://github.com/omdsh-dev/dsh-genui/blob/dbc4d872d5f886efedfd62bc4b8e53443145abd6/src/client/artifact/media.ts#L56-L75)

分享的数据边界需独立验收。

<details>
<summary>查看原文（20行）</summary>

```text
/** Read same-origin images with the active host session. The HTML stores each source once. */
export async function inlineStandaloneMedia(spec: GenuiSpec, baseURI: string, fetchImpl = fetch): Promise<Map<string, string>> {
  const base = new URL(baseURI)
  const sources = new Set(collectGenuiMediaRefs(spec).filter(ref => ref.image).map(ref => ref.src))
  const media = new Map<string, string>()
  for (const src of sources) {
    if (src === '') continue
    try {
      const url = new URL(src, base)
      if (url.protocol !== base.protocol || url.host !== base.host) continue
      const response = await fetchImpl(url.href, { credentials: 'same-origin' })
      const mime = response.headers.get('content-type')?.split(';', 1)[0]?.trim().toLowerCase()
      if (response.ok && mime?.startsWith('image/')) {
        media.set(src, bytesToDataUrl(new Uint8Array(await response.arrayBuffer()), mime))
      }
    } catch {
      // The original reference remains available in the exported spec.
    }
  }
  return media
```

</details>

#### 缺口

- 无回执与实际任务收益比较
  **影响**：不能认定交互节时或更可靠
  **进一步探讨**：按相同合格结果记录回传、重复操作和审阅耗时

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)
