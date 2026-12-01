# DSH GenUI

[返回分类](../../views/categories/OFFICE-OPERATIONS.md) · [返回首页](../../../README.md)

源码版本：[f6b3675](https://github.com/omdsh-dev/dsh-genui/tree/f6b3675985cefd69a91db64de706b4ca4cb06606)

<!-- BEGIN META -->
[![GitHub ★ 1,082](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=1%2C082&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/omdsh-dev/dsh-genui) [![npm 30d 64,724](https://img.shields.io/static/v1?label=npm+30d&message=64%2C724&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@changfenhuang/dsh-genui) [![最新发布 2026-11-22](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-22&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@changfenhuang/dsh-genui)
<!-- END META -->

> **功能**：在 DeepSeek Harness 对话中把模型生成的规格显示为图表、选择表和交互面板，并可导出部分内容。

> **亮点**：[Q01](#research-q01) 让有限规格进入宿主交互和提示。[Q03](#research-q03) 对同源图片的导出能减少离线丢图。

> **主要限制**：[Q02](#research-q02) 聚合过滤和单项回传范围不同。[Q03](#research-q03) 导出内容有自己的流转边界。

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
  - [Q01 · 轻量选择表放进对话时，宿主如何挂载并保持工具可见？](#detail-section-11)
  - [Q02 · 界面提交、单项动作和状态存储分别有什么边界？](#detail-section-12)
  - [Q03 · 独立导出和资源复用会带来什么新条件？](#detail-section-13)
  - [Q04 · 带会话和显示来源的动作回执是否降低误重试？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：希望在 DSH 会话比较公开数据或提交无副作用选项的用户。

常规文本选项和回复足以确认简单任务。复杂视觉和选择可集中显示，但仍需对照动作实际到达。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

**能力**

| 能力 | 用途 | 边界 |
| --- | --- | --- |
| 规格渲染 | 比较公开项目 | 宿主及客户端兼容 |
| 回传 | 提交选项 | 需回读会话 |
| 导出 | 离线检查 | 注意内嵌资料 |

**流程与依赖**

| 条件 | 必要性 | 用途 | 失败时 |
| --- | --- | --- | --- |
| DSH Web 与宿主工具/会话 | 需要 | 安装、渲染和动作 | 回文本 |
| 浏览器与受限规格 | 需要 | 表单呈现 | 查看原文 |
| 同源媒体授权 | 导出按需 | 内嵌图片 | 保留原地址 |

| 步骤 | 动作 | 验收 |
| --- | --- | --- |
| 准备 | 挑公开样本 | 无需敏感字段 |
| 提交 | 查看会话内容 | 值和会话一致 |
| 导出 | 检查离线文件 | 预期数据与引用均可核 |

**效果与成本**

| 阶段 | 资源 | 人工 | 未知 |
| --- | --- | --- | --- |
| 首次 | 渲染和宿主 | 核兼容 | 耗时 |
| 持续 | 回合与资源 | 核选择 | 节时 |
| 恢复 | 输出和备份 | 改回原文本 | 恢复率 |

| 效果 | 证据 | 未知 |
| --- | --- | --- |
| 渲染/交互 | 工具与客户端接线 | 实际成功率 |
| 导出 | 同源内嵌 | 浏览器表现 |

> **思考**：[Q02](#research-q02) 聚合过滤和单项回传范围不同。[Q03](#research-q03) 导出内容有自己的流转边界。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01) 让有限规格进入宿主交互和提示。[Q03](#research-q03) 对同源图片的导出能减少离线丢图。

提示词适配宿主接口，单项和聚合走不同计算，导出另行处理可读媒体。

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q02](#research-q02) 聚合过滤和单项回传范围不同。[Q03](#research-q03) 导出内容有自己的流转边界。

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q02](#research-q02) 仅用无副作用公开内容，并对照会话实际接收；[Q03](#research-q03) 导出前核资料。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定源码支持挂载、按作用域回传与导出。真实宿主、任务和跨客户端未执行。

- 已检查：作者 README、包清单、源码路径 package.json、cordis.patch.yml、src/plugin/index.ts、src/client/submission-registry.ts、src/client/GenuiBlock.tsx、src/client/blocks/forms.tsx、src/client/index.tsx、src/client/artifact/media.ts、src/client/artifact/create.ts、CHANGELOG.md 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：代表源码核查，无浏览器、模型和宿主执行。
- 下一步：同一公开表单比较文本和渲染接收、失败回执及离线文件。

**分析版本**

- **仓库**：[omdsh-dev/dsh-genui](https://github.com/omdsh-dev/dsh-genui)
- **版本号**：0.17.0（[固定提交 f6b3675](https://github.com/omdsh-dev/dsh-genui/tree/f6b3675985cefd69a91db64de706b4ca4cb06606)）
- **版本日期**：2026-11-30（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q04](#research-q04) 带来源和会话的回执可试验是否改善误投。

同一公开表单比较文本和渲染接收、失败回执及离线文件。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 27 | 6292 | — | — | 104949 |
| .mts | source | 2 | 707 | 543 | 136 | — |
| .mjs | source | 45 | 7485 | 6640 | 630 | — |
| .mjs | example | 6 | 583 | 519 | 49 | — |
| .mjs | test | 14 | 1337 | 1301 | 27 | — |
| .js | source | 4 | 2648 | 2223 | 139 | — |
| .cjs | source | 2 | 411 | 304 | 86 | — |
| .ts | source | 104 | 24389 | 19915 | 3422 | — |
| .tsx | source | 43 | 12070 | 9637 | 1917 | — |
| .ts | test | 66 | 10523 | 9035 | 622 | — |
| .md | test | 3 | 112 | — | — | 985 |
| .tsx | test | 109 | 20160 | 17535 | 1058 | — |

</details>

**活跃度**

[![Issue 未关闭 9](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=9&color=737b86&logo=github)](https://github.com/omdsh-dev/dsh-genui/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 25](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=25&color=737b86&logo=github)](https://github.com/omdsh-dev/dsh-genui/issues?q=is%3Aissue+created%3A2026-11-01T06%3A13%3A18.235Z..2026-12-01T06%3A13%3A18.235Z)

暂未获取：近30天关闭。

统计日期：2026-12-01。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：核查受限界面规格能否在 DSH 对话中承载可回看的提交，验证新版宿主兼容、导出和回传边界。

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 轻量选择表放进对话时，宿主如何挂载并保持工具可见？

**研究主题**：场景与需求、功能与机制、贡献与相对优势

#### 完整回答

拿公开选项让用户比较，插件提供基于规格的渲染与校验工具，宿主提示词在可用时嵌入指引。固定树的新兼容分支先查新版获取工具列表接口，再回落旧接口，用实际当前作用域检查能否调用 Skill；不能据此证明所有宿主组合都能返回同样界面。与纯文本选项相比，集中展示能帮助具体选择，合格结果仍是选项完整、用户确认且对应会话收到。

#### 证据与依据

**依据 1 · 源码核查**：[cordis.patch.yml:7-9](https://github.com/omdsh-dev/dsh-genui/blob/f6b3675985cefd69a91db64de706b4ca4cb06606/cordis.patch.yml#L7-L9)

宿主挂真实插件。

```text
- insert:
    - id: genui
      name: '@changfenhuang/dsh-genui'
```

**依据 2 · 源码核查**：[src/plugin/index.ts:328-350](https://github.com/omdsh-dev/dsh-genui/blob/f6b3675985cefd69a91db64de706b4ca4cb06606/src/plugin/index.ts#L328-L350)

新旧工具列表接口和作用域检查。

<details>
<summary>查看原文（23行）</summary>

```text
  ctx.on('system-prompt/assemble', async (_assembly, context, next) => {
    const assembly = await next()
    const skills = ctx.reflect.get('skills') as SkillRegistry | undefined
    const tools = ctx.reflect.get('tools') as (Pick<ToolRuntime, 'get'> & {
      /** Host 0.2.3-alpha.3 replaced `schemas()` with `getAll()`. */
      getAll?: (scope?: typeof context.scope) => readonly ToolDefinition[]
      schemas?: (scope?: typeof context.scope) => readonly ToolDefinition[]
    }) | undefined
    const scopedTool = tools?.get('skill', context.scope)
    const sdkSection = assembly.sections.find(section => section.name === 'tools:sdk')
    const schemas = tools?.getAll?.(context.scope) ?? tools?.schemas?.(context.scope) ?? []
    const skillSchemaVisible = schemas.some(tool => tool.name === 'skill')
    const toolVisible = isSkillLoader(scopedTool) && skillSchemaVisible && (sdkSection === undefined || sdkSection.text.includes('skill'))
    let skillAvailable = false
    let referenceUpdate = ''
    if (skills && toolVisible) {
      const agent = context.scope as Agent | undefined
      const workingDirectory = ctx.reflect.get('workingDirectory') as WorkingDirectoryService | undefined
      const cwd = agent?.session && workingDirectory ? await workingDirectory.ensure(agent, context.signal) : undefined
      const lookup = { scope: context.scope, signal: context.signal, cwd }
      const summary = (await skills.list(lookup)).find(skill => skill.name === 'genui')
      if (summary?.invocation.modelInvocable) {
        const skill = await skills.get('genui', lookup)
```

</details>

**依据 3 · 源码核查**：[src/plugin/index.ts:376-388](https://github.com/omdsh-dev/dsh-genui/blob/f6b3675985cefd69a91db64de706b4ca4cb06606/src/plugin/index.ts#L376-L388)

实际注册渲染与校验。

<details>
<summary>查看原文（13行）</summary>

```text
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

  ctx.inject(['skills'], (skillCtx) => {
```

</details>

#### 缺口

- 未运行真实新版或旧版宿主。
  **影响**：不能声称厂商兼容矩阵已独立证明。
  **进一步探讨**：在一个空测试会话对比两种宿主的同一表单。

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 界面提交、单项动作和状态存储分别有什么边界？

**研究主题**：工程质量与复用、缺陷与关键质疑

#### 完整回答

聚合提交按参与字段和可见性决定计数与范围，秘密字段从持久状态过滤；对单独动作则按实际配置将值排队发送，不能沿用聚合过滤假定所有表单适合输入凭据。面板通过当前会话服务发送，找不到会话不发送，失败只记日志，窗口仍保持可操作。旧研究的核心风险仍在：用户需从会话确认已收到，不能把点亮界面当提交成功。试用禁用敏感字段和有副作用的动作。

#### 证据与依据

**依据 1 · 源码核查**：[src/client/submission-registry.ts:187-209](https://github.com/omdsh-dev/dsh-genui/blob/f6b3675985cefd69a91db64de706b4ca4cb06606/src/client/submission-registry.ts#L187-L209)

聚合范围、秘密值和隐藏字段。

<details>
<summary>查看原文（23行）</summary>

```text
  // A member is identified by its own key (a group, or a field id).
  const isHidden = (member: SubmissionMember): boolean => hidden.has(member.key)
  const hasUnknownMember = groups?.some(key => !registry.members.has(key) && !hidden.has(key)) ?? false
  const scope = groups === undefined
    ? [...registry.members.values()].filter(member => !isHidden(member) && isSubmissionMemberAnswered(member, state))
    : groups.flatMap(key => {
      const member = registry.members.get(key)
      return member === undefined ? [] : [member]
    })
  const answered = scope.filter(member => isSubmissionMemberAnswered(member, state)).length
  const total = groups === undefined ? scope.length : groups.filter(key => !hidden.has(key)).length
  const scopeKeys = new Set(scope.map(member => member.key))
  const hasOutOfScopePayload = Object.keys(state.answers).some(key => !scopeKeys.has(key))
    || Object.keys(state.multiAnswers).some(key => !scopeKeys.has(key))
    || Object.entries(state.fields).some(([key, value]) => {
      if (value.trim() === '' || state.secretFields.has(key) || scopeKeys.has(key)) return false
      const member = registry.members.get(key)
      return member?.kind !== 'field' || member.fieldType !== 'date-picker' || isSubmissionMemberAnswered(member, state)
    })
  const localGradeEligible = !hasUnknownMember && scope.length > 0
    && scope.every(member => member.kind === 'radio')
    && scope.some(member => member.kind === 'radio' && member.answer !== undefined)
  return { scope, answered, total, localGradeEligible, hasOutOfScopePayload }
```

</details>

**依据 2 · 源码核查**：[src/client/GenuiBlock.tsx:257-264](https://github.com/omdsh-dev/dsh-genui/blob/f6b3675985cefd69a91db64de706b4ca4cb06606/src/client/GenuiBlock.tsx#L257-L264)

不保留秘密状态。

```text
    const safeFields = Object.fromEntries(Object.entries(fields).filter(([id]) => !secretFields.has(id)))
    return {
      answers,
      ...(Object.keys(multiAnswers).length > 0 ? { multiAnswers } : {}),
      locked,
      ...(Object.keys(safeFields).length > 0 ? { fields: safeFields } : {}),
    }
  }, [answers, multiAnswers, locked, fields, secretFields])
```

**依据 3 · 源码核查**：[src/client/blocks/forms.tsx:412-440](https://github.com/omdsh-dev/dsh-genui/blob/f6b3675985cefd69a91db64de706b4ca4cb06606/src/client/blocks/forms.tsx#L412-L440)

单项事件有独立值通道。

<details>
<summary>查看原文（29行）</summary>

```text
  const action = node.action
  const id = node.id
  const secret = node.inputType === 'password'
  const numeric = node.inputType === 'number'
  const restored = !secret && id !== undefined && answers?.fields !== undefined && Object.hasOwn(answers.fields, id)
    ? answers.fields[id]
    : undefined
  // Initial value: durable state wins over the spec default. Secrets always
  // restore as blank so a password can never survive a refresh.
  const [value, setValue] = useState<string>(() => {
    const initial = secret ? '' : (restored ?? node.value ?? '')
    // Match the native color input's opaque hex value, including its black default.
    return node.inputType === 'color'
      ? /^#[0-9a-f]{6}$/i.test(initial) ? initial.toLowerCase() : '#000000'
      : initial
  })
  // Last value actually DELIVERED to the model: blur only sends when the
  // value changed since the last delivery (a focus-in/focus-out with no edit
  // used to fire a pointless action round trip). Seeded with the mount value
  // so the very first unedited blur also stays silent.
  const lastSent = useRef<string | null>(value)
  const setField = answers?.setField
  const send = (submit: boolean): void => {
    if (numeric && value.trim() !== '' && parseDecimalNumber(value) === undefined) return
    if (action !== undefined && onAction !== undefined) {
      lastSent.current = value
      onAction(action, { type: 'input', value, ...(id !== undefined ? { id } : {}), ...(submit ? { submit: true } : {}) })
    }
  }
```

</details>

**依据 4 · 源码核查**：[src/client/index.tsx:91-107](https://github.com/omdsh-dev/dsh-genui/blob/f6b3675985cefd69a91db64de706b4ca4cb06606/src/client/index.tsx#L91-L107)

以当前会话发送，失败不阻塞界面。

<details>
<summary>查看原文（17行）</summary>

```text
function panelActionSend(ctx: Context, sessionId: SessionId): GenuiPanelInjected {
  const scoped = ctx.sessions.scope(sessionId)
  const conversation = scoped?.get('conversation') as IConversation | undefined
  return {
    sessionId,
    sendGenuiAction: (action, payload) => {
      if (conversation === undefined) return
      const payloadText = Object.keys(payload).length === 0
        ? ''
        : t('action.payload', { json: JSON.stringify(payload) })
      void conversation.send(t('action.panel', { action, payload: payloadText })).catch((err: unknown) => {
        // A failed prompt (session gone, agent busy) drops the action; the
        // panel stays interactive — the component is not disabled. Log the
        // failure WITHOUT the action payload or any secret values (the
        // message may contain field content).
        console.warn(`[genui] 面板动作 "${action}" 发送失败（session ${sessionId}）：`, err instanceof Error ? err.message : String(err))
      })
```

</details>

#### 缺口

- 未实际检查界面回传和宿主记录。
  **影响**：敏感字段言辞不能当成全体发送的保护。
  **进一步探讨**：只用非敏感可弃字段验证一次成功和一次会话退出后的失败状态。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 独立导出和资源复用会带来什么新条件？

**研究主题**：依赖、兼容与流程、效果与总成本、采用判断

#### 完整回答

导出可用当前浏览器同源会话请求能读的图片，并写入独立 HTML 的内嵌数据。跨域与读取失败保留原引用，不保证离线所有资源可见；有权限显示的图像也可能随文件流转，导出前核对数据归属。首用需兼容 DSH Web 与插槽，持续要备数据、查看渲染和动作回传。相对原生文本和截图，导出提供更完整交互内容，也增加体积、网络和权限复核；时间及资源均未测。选公开数据、先确认留存与退出。

#### 证据与依据

**依据 1 · 源码核查**：[src/client/artifact/media.ts:56-75](https://github.com/omdsh-dev/dsh-genui/blob/f6b3675985cefd69a91db64de706b4ca4cb06606/src/client/artifact/media.ts#L56-L75)

同源图片使用当前会话请求并内嵌。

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

**依据 2 · 源码核查**：[src/client/artifact/create.ts:8-31](https://github.com/omdsh-dev/dsh-genui/blob/f6b3675985cefd69a91db64de706b4ca4cb06606/src/client/artifact/create.ts#L8-L31)

导出状态和规格对秘密字段做清理。

<details>
<summary>查看原文（24行）</summary>

```text
function safeState(state: BlockInteractionState | undefined, secretIds: Set<string>): BlockInteractionState | undefined {
  if (state === undefined) return undefined
  const fields = Object.fromEntries(Object.entries(state.fields ?? {}).filter(([id]) => !secretIds.has(id)))
  return {
    ...(state.answers === undefined ? {} : { answers: { ...state.answers } }),
    ...(state.multiAnswers === undefined ? {} : { multiAnswers: Object.fromEntries(Object.entries(state.multiAnswers).map(([id, values]) => [id, [...values]])) }),
    ...(state.locked === undefined ? {} : { locked: state.locked }),
    ...(Object.keys(fields).length === 0 ? {} : { fields }),
  }
}

/** 复制节点树并递归移除密码默认值。 */
function sanitizeNodes(items: GenuiNode[], secretIds: Set<string>): GenuiNode[] {
  return items.map(item => {
    const node = JSON.parse(JSON.stringify(item)) as GenuiNode & Record<string, unknown>
    if (node.type === 'input' && node.inputType === 'password') {
      if (typeof node.id === 'string') secretIds.add(node.id)
      delete node.value
    }
    if (Array.isArray(node.items)) {
      if (node.type === 'list') {
        node.items = node.items.map(child => {
          if (typeof child === 'object' && child !== null && 'type' in child) {
            return sanitizeNodes([child as GenuiNode], secretIds)[0]!
```

</details>

**依据 3 · 作者声明**：[CHANGELOG.md:15-31](https://github.com/omdsh-dev/dsh-genui/blob/f6b3675985cefd69a91db64de706b4ca4cb06606/CHANGELOG.md#L15-L31)

作者说明 0.17.0 导出及浏览器改动。

<details>
<summary>查看原文（17行）</summary>

```text
## [0.17.0] - 2026-11-22

### 新增

- `image` 支持点击放大：点图片打开原生对话框查看原图，Esc 或关闭按钮退出并把焦点放回图片；图注在查看器内保留，预览框不再只能看缩略尺寸。
- `mermaid` 支持点击放大：渲染完成后点图打开原生对话框，复用同一份已消毒 SVG，滚轮缩放、拖拽平移、工具栏放大/缩小/重置，Esc / 关闭 / 点遮罩返回并把焦点放回图表；打开弹层不重跑 Mermaid、不位图化、不新增 spec 字段。加载态与渲染失败态不出现放大入口，源码变化时弹层不自动重开。

### 修复

- 图解（`diagram`）省略布局类型 `kind` 时，默认按流程图排版（#460、#462）。
- Mermaid 和 SVG 接受字符串 `content` 或 `text` 作为源码字段 `code` 的别名。同时提供时，以 `code` 为准（#466、#468）。
- 围栏 JSON 自动修复字符串内的非法转义，保留 Windows 路径中的字面反斜杠。围栏显示和 `validate_dsh_ui` 使用同一修复逻辑（#467、#468）。
- 修复 iOS Safari / WKWebView 下 `dsh-ui` 表格在 `container-type` 尺寸容器内整块不绘制但保留布局高度的问题：移动端与 iOS 触屏关闭尺寸容器和入场 transform，表格改为宽度自适应换行，不依赖横向滚动层；桌面端保持原有容器查询与表格滚动（#442）。
- 导出独立 HTML 时，把导出时能读到的同源图片（含 `/api/file?path=` 鉴权路由）就地内嵌为 `data:` URL：页面从 `file://` 打开、宿主不在线或请求被 401 拦下时，图片仍能显示，不再只剩「图片无法加载」（#453）。跨域或读取失败的图片保留原地址；`compare` 两个面板和 `entity-card` 头像的地址也一并按同一规则解析（此前未随导出转换）。
- `dsh-ui` 围栏的 JSON 后误接解释文字时，完成态保留全部原文并提示分离围栏与正文，不再只显示 JSON 前缀而隐藏后续内容。发前校验拒绝丢内容的修复结果，同回合纠错要求保留尾部文字；正常闭合围栏和流式渐进显示保持不变（#418，已确认的合成复现，仍待报告者原样本确认）。
- Mermaid 首次测量使用独立的轻量文档，减少长会话中样式表对图形布局的影响（#443、#457）。
- 完成 GenUI 校验后，如果模型只返回空格或换行，交由宿主提醒或重试（#458、#259）。
```

</details>

#### 缺口

- 未实测旧浏览器、附件加载与导出文件实际体积。
  **影响**：不能承诺离线可用或长会话性能。
  **进一步探讨**：在临时样本导出后离线打开，与原文本内容逐项对照。

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 带会话和显示来源的动作回执是否降低误重试？

**研究主题**：新假设与验证

#### 完整回答

待验证对照可给动作回执绑定其会话、围栏或面板来源以及结果。用两轮相同选项、跨会话和故障分别测试，比较是否减少错投与重复点击。需要同时记录用户确认和真正收到的输入。若会话回传仍无法与用户动作一一解释，或者增加步骤反而比文本确认慢，继续只为无副作用展示使用。

#### 证据与依据

**依据 1 · 源码核查**：[src/client/index.tsx:91-107](https://github.com/omdsh-dev/dsh-genui/blob/f6b3675985cefd69a91db64de706b4ca4cb06606/src/client/index.tsx#L91-L107)

当前以会话作用域发送并只记失败。

<details>
<summary>查看原文（17行）</summary>

```text
function panelActionSend(ctx: Context, sessionId: SessionId): GenuiPanelInjected {
  const scoped = ctx.sessions.scope(sessionId)
  const conversation = scoped?.get('conversation') as IConversation | undefined
  return {
    sessionId,
    sendGenuiAction: (action, payload) => {
      if (conversation === undefined) return
      const payloadText = Object.keys(payload).length === 0
        ? ''
        : t('action.payload', { json: JSON.stringify(payload) })
      void conversation.send(t('action.panel', { action, payload: payloadText })).catch((err: unknown) => {
        // A failed prompt (session gone, agent busy) drops the action; the
        // panel stays interactive — the component is not disabled. Log the
        // failure WITHOUT the action payload or any secret values (the
        // message may contain field content).
        console.warn(`[genui] 面板动作 "${action}" 发送失败（session ${sessionId}）：`, err instanceof Error ? err.message : String(err))
      })
```

</details>

**依据 2 · 源码核查**：[src/client/submission-registry.ts:187-209](https://github.com/omdsh-dev/dsh-genui/blob/f6b3675985cefd69a91db64de706b4ca4cb06606/src/client/submission-registry.ts#L187-L209)

当前聚合计算方式可构造基线。

<details>
<summary>查看原文（23行）</summary>

```text
  // A member is identified by its own key (a group, or a field id).
  const isHidden = (member: SubmissionMember): boolean => hidden.has(member.key)
  const hasUnknownMember = groups?.some(key => !registry.members.has(key) && !hidden.has(key)) ?? false
  const scope = groups === undefined
    ? [...registry.members.values()].filter(member => !isHidden(member) && isSubmissionMemberAnswered(member, state))
    : groups.flatMap(key => {
      const member = registry.members.get(key)
      return member === undefined ? [] : [member]
    })
  const answered = scope.filter(member => isSubmissionMemberAnswered(member, state)).length
  const total = groups === undefined ? scope.length : groups.filter(key => !hidden.has(key)).length
  const scopeKeys = new Set(scope.map(member => member.key))
  const hasOutOfScopePayload = Object.keys(state.answers).some(key => !scopeKeys.has(key))
    || Object.keys(state.multiAnswers).some(key => !scopeKeys.has(key))
    || Object.entries(state.fields).some(([key, value]) => {
      if (value.trim() === '' || state.secretFields.has(key) || scopeKeys.has(key)) return false
      const member = registry.members.get(key)
      return member?.kind !== 'field' || member.fieldType !== 'date-picker' || isSubmissionMemberAnswered(member, state)
    })
  const localGradeEligible = !hasUnknownMember && scope.length > 0
    && scope.every(member => member.kind === 'radio')
    && scope.some(member => member.kind === 'radio' && member.answer !== undefined)
  return { scope, answered, total, localGradeEligible, hasOutOfScopePayload }
```

</details>

#### 缺口

- 没有实现和试验反馈。
  **影响**：不外推事务语义。
  **进一步探讨**：使用可弃数据对照原组件、文本与回执样式。

[返回分类](../../views/categories/OFFICE-OPERATIONS.md) · [返回首页](../../../README.md)
