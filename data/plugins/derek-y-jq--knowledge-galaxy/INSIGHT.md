# 知识银河

[返回分类](../../views/categories/RESEARCH-KNOWLEDGE.md) · [返回首页](../../../README.md)

源码版本：[1e16863](https://github.com/Derek-Y-JQ/knowledge-galaxy/tree/1e16863b6cc264d75efeb042d00b52bda1dbe7c3)

<!-- BEGIN META -->
[![GitHub ★ 106](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=106&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/Derek-Y-JQ/knowledge-galaxy)
<!-- END META -->

> **功能**：用 DSH 工具和定时任务收录学习、学术和日常卡片，以分类看板、时间轴和联系查阅。

> **亮点**：[Q01](#research-q01) 将收录和分类接入宿主工具，[Q02](#research-q02) 将来源和条目关联分开保存，[Q03](#research-q03) 可调用宿主计划。

> **主要限制**：[Q02](#research-q02) 的标题匹配与会话跳转受实际宿主支持限制，[Q04](#research-q04) 的单文件无自动历史恢复。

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
  - [Q01 · 如何从对话收录到分类条目？](#detail-section-11)
  - [Q02 · 条目关系、看板和星图提供什么？](#detail-section-12)
  - [Q03 · 定时收录由谁执行？](#detail-section-13)
  - [Q04 · 状态持久化和备份有什么边界？](#detail-section-14)
  - [Q05 · 何时值得替代手工整理？](#detail-section-15)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：经常从对话提取论文笔记、技术概念和日常事项，希望后续能按类别回查。

在 Markdown 中手工存档、按目录分类并维护相关条目链接。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 收录 | 提炼会话内容 | 关键词归类需审核 |
| 联系 | 查阅引用与手工关系 | 标题变更需同步 |
| 定时 | 重复收录内容 | 依赖宿主可选服务 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| DSH tools 和 Web Server | 必需 | 收录和 API | 主流程无法接入 |
| 浏览器模块 | 查看需要 | 看板、星图及时间轴 | 仍可通过已注册工具写条目 |
| 宿主 schedule | 可选 | 定时任务 | 保留手工收录 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 收录 | 用户或 Agent 提供正文 | 生成条目 ID 并核对来源 |
| 整理 | 用户确认类目及关系 | 不足则修正分类 |
| 持续 | 用户决定是否开启计划 | 核对宿主任务和新增条目 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 设置 | 既有宿主和少量本机存储 | 分类及备份 | 耗时未知 |
| 运行 | 定时模型任务 | 纠正分类和审核条目 | 额外模型成本未测 |
| 恢复 | 备份空间 | 检查本地与宿主记录 | 恢复耗时未测 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 收录 | 工具与看板走共享服务 | 输出质量 |
| 关联 | 标题引用与手工关系 | 定位能省多久 |
| 持续 | 可调用宿主 schedule | 真实运行的成功率 |

> **思考**：[Q02](#research-q02) 的标题匹配与会话跳转受实际宿主支持限制，[Q04](#research-q04) 的单文件无自动历史恢复。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01) 将收录和分类接入宿主工具，[Q02](#research-q02) 将来源和条目关联分开保存，[Q03](#research-q03) 可调用宿主计划。

本地状态写入串行，归类与界面复用服务，宿主调度和本地索引存在跨边界一致性问题。

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q02](#research-q02) 的标题匹配与会话跳转受实际宿主支持限制，[Q04](#research-q04) 的单文件无自动历史恢复。

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q05](#research-q05) 建议隔离存储内的合成卡片对照，测来源、分类、引用及回查。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定提交的源码和作者说明已核对，尚无本轮真实宿主、模型或定时任务执行证据。

- 已检查：作者 README、包清单、源码路径 README.md、client/src/50-star.js、cordis.patch.yml、lib/index.js、lib/schedule.js、lib/service.js、lib/state.js、lib/tool.js、package.json 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定 1.0.1 根软件包的收录、分类、关系、调度及状态。
- 下一步：建议固定宿主及模型复查卡片保真、计划触发和本地恢复。

**分析版本**

- **仓库**：[Derek-Y-JQ/knowledge-galaxy](https://github.com/Derek-Y-JQ/knowledge-galaxy)
- **版本号**：1.0.1（[固定提交 1e16863](https://github.com/Derek-Y-JQ/knowledge-galaxy/tree/1e16863b6cc264d75efeb042d00b52bda1dbe7c3)）
- **版本日期**：2026-11-12（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q05](#research-q05) 可能减少反复打开原会话找摘录的时间，仍需比较误归类和补充注记成本。

建议固定宿主及模型复查卡片保真、计划触发和本地恢复。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 2 | 131 | — | — | 2618 |
| .mjs | source | 1 | 26 | 19 | 5 | — |
| .js | source | 22 | 12967 | 11755 | 558 | — |

</details>

**活跃度**

Issue 活跃度数据暂未获取（查询日期：2026-12-09），可前往 [GitHub Issues](https://github.com/Derek-Y-JQ/knowledge-galaxy/issues) 查看。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：对话和定时内容如何沉淀成可回查的知识卡片？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 如何从对话收录到分类条目？

**研究主题**：场景与需求、功能与机制

#### 完整回答

Agent 调用 knowledge_galaxy 的 add，提供标题、摘要、正文等字段。工具尽可能从调用上下文取 sessionId 与任务标题，但来源字段由请求给出，省略时为 scheduled，因此标签本身无法证明任务实际由定时触发。分类服务接受有效类目，工具路径允许旧类目失效时回退到自动分类。未指定模式时检测文本和类别匹配，再在选定模式中按关键词评分。没有匹配就进收件箱，低置信度提醒用户确认。内容是否值得保存仍由编写条目的人或宿主 Agent 判断。

#### 证据与依据

**依据 1 · 源码核查**：[lib/tool.js:117-155](https://github.com/Derek-Y-JQ/knowledge-galaxy/blob/1e16863b6cc264d75efeb042d00b52bda1dbe7c3/lib/tool.js#L117-L155)

工具接收正文、来源和丢失类别时的回退。

<details>
<summary>查看原文（39行）</summary>

```text
export function createKnowledgeGalaxyTool({ store, service }, options = {}) {
  const toolName = options.name ?? 'knowledge_galaxy'

  async function run(args, exec) {
    const input = isPlainObject(args) ? args : {}
    const action = typeof input.action === 'string' ? input.action : ''
    const mode = isMode(input.mode) ? input.mode : undefined

    if (action === 'add') {
      const title = typeof input.title === 'string' ? input.title.trim() : ''
      if (title === '') throw new Error('action=add 需要提供非空的 title')
      const session = exec?.agent?.session
      const sessionId = pickString(session?.id)
      const taskTitle = pickString(session?.taskTitle, session?.scheduleTitle)
      const sourceDetail = { ...(sessionId === undefined ? {} : { sessionId }), ...(taskTitle === undefined ? {} : { taskTitle }) }
      const created = await service.addItem(
        {
          title,
          ...(mode === undefined ? (isMode(options.defaultMode) ? { mode: options.defaultMode } : {}) : { mode }),
          ...(typeof input.kind === 'string' ? { kind: input.kind } : {}),
          ...(typeof input.categoryId === 'string' ? { categoryId: input.categoryId } : {}),
          ...(typeof input.subcategoryId === 'string' ? { subcategoryId: input.subcategoryId } : {}),
          ...(Array.isArray(input.tags) ? { tags: input.tags } : {}),
          ...(typeof input.summary === 'string' ? { summary: input.summary } : {}),
          ...(typeof input.content === 'string' ? { content: input.content } : {}),
          ...(typeof input.status === 'string' ? { status: input.status } : {}),
          ...(isPlainObject(input.paper) ? { paper: input.paper } : {}),
          source: typeof input.source === 'string' ? input.source : 'scheduled',
          sourceDetail,
        },
        { defaultSource: 'scheduled', lenientIds: true },
      )
      const state = await store.read()
      let summary = `已收录到【${location(state.taxonomy, created.item)}】${created.item.title}`
        + `（${KIND_LABELS[created.item.kind] ?? created.item.kind}，来源：${SOURCE_LABELS[created.item.source] ?? created.item.source}）。`
      if (created.suggestion !== undefined && created.suggestion.confidence < 0.35) {
        summary += '（自动归类置信度较低，建议在看板中确认分类）'
      }
      return { ok: true, summary, itemId: created.item.id, items: [toListItem(created.item)], counts: buildCounts(state) }
```

</details>

**依据 2 · 源码核查**：[lib/service.js:248-285](https://github.com/Derek-Y-JQ/knowledge-galaxy/blob/1e16863b6cc264d75efeb042d00b52bda1dbe7c3/lib/service.js#L248-L285)

检测模式并处理显式类别。

<details>
<summary>查看原文（38行）</summary>

```text
function chooseMode(state, text, options = {}) {
  const enabled = enabledModes(state.settings)
  const detected = detectMode(text, { kind: options.kind, enabled, fallback: options.fallback })
  if (detected.reason !== '') return detected
  let best = null
  for (const mode of enabled) {
    const hit = classifyText(visibleCategories(state.taxonomy, state.settings, mode), text)
    if (hit.categoryId !== '' && hit.confidence >= 0.3 && (best === null || hit.confidence > best.confidence)) {
      best = { mode, confidence: hit.confidence }
    }
  }
  if (best !== null) return { mode: best.mode, reason: `内容与「${MODE_LABELS[best.mode]}」模式下的分类关键词最匹配` }
  return detected
}

// ---------------------------------------------------------------- selection

/**
 * Resolve `{ mode, categoryId, subcategoryId, suggestion? }` for a new or moved item.
 * Auto-classification never leaves the target mode's own category tree.
 */
function resolveSelection(draft, input, classifySource, options = {}) {
  const taxonomy = draft.taxonomy
  let rawCategoryId = toTrimmed(input.categoryId, 200)
  let rawSubcategoryId = toTrimmed(input.subcategoryId, 200)
  const rawMode = toTrimmed(input.mode, 40)
  if (rawMode !== '' && !isMode(rawMode)) throw new HttpError(400, 'mode 必须是 study/academic/daily', 'invalid-input')

  let explicitCategory = rawCategoryId === '' ? undefined : findCategory(taxonomy, rawCategoryId)
  let explicitSub = rawSubcategoryId === '' ? undefined : findSubcategory(taxonomy, rawSubcategoryId)
  if (options.lenientIds === true) {
    // Scheduled prompts may carry ids of categories deleted since; fall back to auto.
    if (explicitCategory === undefined) rawCategoryId = ''
    if (explicitSub === undefined) rawSubcategoryId = ''
    if (explicitSub !== undefined && explicitCategory !== undefined && explicitSub.category.id !== explicitCategory.id) {
      explicitCategory = explicitSub.category
    }
  }
```

</details>

**依据 3 · 源码核查**：[lib/service.js:289-327](https://github.com/Derek-Y-JQ/knowledge-galaxy/blob/1e16863b6cc264d75efeb042d00b52bda1dbe7c3/lib/service.js#L289-L327)

分类及收件箱。

<details>
<summary>查看原文（39行）</summary>

```text
  if (explicitSub !== undefined) {
    if (explicitCategory !== undefined && explicitCategory.id !== explicitSub.category.id) {
      throw new HttpError(400, '大类与子类不匹配', 'invalid-input')
    }
    return { mode: explicitSub.category.mode, categoryId: explicitSub.category.id, subcategoryId: explicitSub.subcategory.id }
  }

  if (explicitCategory !== undefined) {
    const visibleSubs = explicitCategory.subcategories.filter((subcategory) => subcategory.hidden !== true)
    const suggestion = classifyText([{ ...explicitCategory, subcategories: visibleSubs }], classifySource)
    const subcategoryId = suggestion.subcategoryId !== ''
      ? suggestion.subcategoryId
      : (visibleSubs[0]?.id ?? ensureInboxSubcategory(taxonomy, explicitCategory))
    return { mode: explicitCategory.mode, categoryId: explicitCategory.id, subcategoryId }
  }

  if (options.autoClassify === false) {
    throw new HttpError(400, '缺少类目：请指定 categoryId/subcategoryId 或允许自动归类', 'invalid-input')
  }

  let mode = rawMode
  let modeReason = ''
  if (mode === '') {
    const detected = chooseMode(draft, classifySource, { kind: options.kind, fallback: options.defaultMode })
    mode = detected.mode
    modeReason = detected.reason
  }
  const scope = visibleCategories(taxonomy, draft.settings, mode)
  const suggestion = classifyText(scope, classifySource)
  if (suggestion.categoryId === '') {
    const inbox = ensureInbox(taxonomy, mode)
    return { mode, ...inbox, suggestion: { ...suggestion, ...inbox, mode, modeReason } }
  }
  return {
    mode,
    categoryId: suggestion.categoryId,
    subcategoryId: suggestion.subcategoryId,
    suggestion: { ...suggestion, mode, modeReason },
  }
```

</details>

#### 缺口

- 无真实模型或整理质量样本
  **影响**：无法判断来自会话的摘要质量
  **进一步探讨**：以合成卡片人工对照并统计误分类

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 条目关系、看板和星图提供什么？

**研究主题**：功能与机制、贡献与相对优势、缺陷与关键质疑

#### 完整回答

正文里的双方括号引用通过忽略大小写的标题精确定位，维护来源条目拥有的引用关系；手工联系可显式关联多条现有条目并写标签，支持跨模式。标题变更要同步正文引用。看板与时间视图是条目不同索引；星图将类别显示为行星，条目显示为卫星，数量有限，超出要去面板。图的边依据条目引用或人工选择，不能用于判断两个概念的事实关联。回到原会话时作者说明未验证宿主跳转，复制 ID 是退路。

#### 证据与依据

**依据 1 · 源码核查**：[lib/service.js:345-389](https://github.com/Derek-Y-JQ/knowledge-galaxy/blob/1e16863b6cc264d75efeb042d00b52bda1dbe7c3/lib/service.js#L345-L389)

标题匹配与引用边同步。

<details>
<summary>查看原文（45行）</summary>

```text
export function extractReferences(content) {
  const titles = []
  if (typeof content !== 'string' || content.indexOf('[[') === -1) return titles
  const pattern = /\[\[([^\[\]\n]{1,300})\]\]/g
  let match = pattern.exec(content)
  while (match !== null) {
    const title = match[1].trim()
    if (title !== '' && !titles.includes(title)) titles.push(title)
    match = pattern.exec(content)
  }
  return titles
}

/** Keep the 正文引用 links owned by `item` in sync with the [[…]] references in its body. */
function syncReferenceLinks(draft, item) {
  const byTitle = new Map()
  for (const other of Object.values(draft.items)) {
    if (other.id === item.id || typeof other.title !== 'string') continue
    const key = other.title.trim().toLowerCase()
    const known = byTitle.get(key)
    if (known === undefined || String(other.createdAt ?? '') > String(known.createdAt ?? '')) byTitle.set(key, other)
  }
  const wanted = new Set()
  for (const title of extractReferences(item.content)) {
    const target = byTitle.get(title.toLowerCase())
    if (target !== undefined) wanted.add(target.id)
  }
  for (const [linkId, link] of Object.entries(draft.links)) {
    if (link.kind !== 'ref' || link.refOwner !== item.id) continue
    const targetId = (link.itemIds ?? []).find((id) => id !== item.id)
    if (targetId !== undefined && wanted.has(targetId)) wanted.delete(targetId)
    else delete draft.links[linkId]
  }
  for (const targetId of wanted) {
    const link = {
      id: newId('ml'),
      kind: 'ref',
      refOwner: item.id,
      itemIds: [item.id, targetId],
      label: REF_LINK_LABEL,
      note: '',
      createdAt: nowIso(),
    }
    draft.links[link.id] = link
  }
```

</details>

**依据 2 · 源码核查**：[lib/service.js:642-671](https://github.com/Derek-Y-JQ/knowledge-galaxy/blob/1e16863b6cc264d75efeb042d00b52bda1dbe7c3/lib/service.js#L642-L671)

连接现有条目。

<details>
<summary>查看原文（30行）</summary>

```text
  /** Create one link between >= 2 existing items (any modes). */
  async addLink(rawInput) {
    const { value, revision } = await this.store.mutate((draft) => {
      const input = requireObject(rawInput)
      const itemIds = []
      const seen = new Set()
      for (const raw of Array.isArray(input.itemIds) ? input.itemIds : []) {
        const id = toTrimmed(raw, 200)
        if (id === '' || seen.has(id)) continue
        seen.add(id)
        itemIds.push(id)
      }
      if (itemIds.length < 2) throw new HttpError(400, '建立联系至少需要 2 张卡片', 'invalid-input')
      for (const id of itemIds) {
        if (draft.items[id] === undefined) throw new HttpError(400, `联系引用的卡片不存在：${id}`, 'invalid-input')
      }
      const label = toTrimmed(input.label, LIMITS.linkLabel)
      if (label === '') throw new HttpError(400, '联系名称不能为空', 'invalid-input')
      const link = {
        id: newId('ml'),
        kind: 'manual',
        itemIds,
        label,
        note: toText(input.note, LIMITS.linkNote),
        createdAt: nowIso(),
      }
      draft.links[link.id] = link
      return structuredClone(link)
    })
    return { link: value, revision }
```

</details>

**依据 3 · 源码核查**：[client/src/50-star.js:804-847](https://github.com/Derek-Y-JQ/knowledge-galaxy/blob/1e16863b6cc264d75efeb042d00b52bda1dbe7c3/client/src/50-star.js#L804-L847)

构建节点和限定卫星。

<details>
<summary>查看原文（44行）</summary>

```text
    function buildGalaxyScene(model, category, highlight) {
      const itemsBySub = Object.create(null)
      model.items.forEach((item) => {
        if (item.categoryId === category.id) (itemsBySub[item.subcategoryId] = itemsBySub[item.subcategoryId] || []).push(item)
      })
      const links = []
      const planets = displaySubs(model, category).map((subcategory) => {
        const items = itemsBySub[subcategory.id] || []
        const beacons = []
        items.forEach((item) => {
          ;(model.linksByItem[item.id] || []).forEach((link) => {
            link.itemIds.forEach((otherId) => {
              const other = model.itemsById[otherId]
              if (!other || other.categoryId === category.id) return
              let beacon = beacons.find((entry) => entry.categoryId === other.categoryId)
              if (!beacon) {
                const target = model.catById[other.categoryId]
                beacon = { categoryId: other.categoryId, subcategoryId: other.subcategoryId, mode: other.mode, name: target ? target.name : '', color: target ? target.color : UNKNOWN_COLOR, count: 0, fromPlanet: subcategory.id }
                beacons.push(beacon)
              }
              beacon.count += 1
            })
          })
        })
        return {
          id: subcategory.id,
          name: subcategory.name,
          count: items.length,
          style: planetStyleOf(subcategory, items.length),
          seed: hashString(subcategory.id),
          items: items.map((item) => item.id),
          moons: items.slice(0, MAX_MOONS).map((item) => ({ id: item.id, paper: item.kind === 'paper', status: item.status || 'todo' })),
          hiddenMoons: Math.max(0, items.length - MAX_MOONS),
          beacons,
        }
      })
      const seen = Object.create(null)
      model.links.forEach((link) => {
        const inside = link.itemIds.filter((id) => model.itemsById[id].categoryId === category.id)
        for (let i = 1; i < inside.length; i += 1) {
          const key = inside[i - 1] + '>' + inside[i]
          if (!seen[key]) {
            seen[key] = true
            links.push({ a: inside[i - 1], b: inside[i], label: link.label })
```

</details>

**依据 4 · 作者声明**：[README.md:95-102](https://github.com/Derek-Y-JQ/knowledge-galaxy/blob/1e16863b6cc264d75efeb042d00b52bda1dbe7c3/README.md#L95-L102)

跳转和视图限制由作者说明。

```text
## 已知限制

- **回到原对话**：DSH 没有向插件公开的会话跳转接口，按钮会依次尝试几个可能的方法名；都不存在时改为复制会话 ID 并提示。这一项未能在真实 DSH 中验证。
- 自动归类与模式预判是关键词启发式，置信度低时请在详情页确认分类。
- `[[卡片标题]]` 按标题精确匹配（忽略大小写）；目标卡片改名后需要同步修改引用。
- 定时收录依赖 DSH 的 `schedule` 服务；删除分类不会改写已创建任务的提示词，届时工具会回退到模式内自动归类。
- 星图是 Canvas 2D 实时渲染，每颗行星最多画 10 颗卫星，其余以「+N 颗卫星」提示，点击行星可在面板中看到全部卡片。
- 单机单文件存储，无多端同步；删除不可恢复；API 无鉴权，不要暴露到公网。
```

#### 缺口

- 大数据量与标题重名行为未经使用验证
  **影响**：不能预估星图能否加快定位
  **进一步探讨**：用同名、改名及跨模式卡片比对三种视图

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 定时收录由谁执行？

**研究主题**：功能与机制、工程质量与复用、依赖、兼容与流程

#### 完整回答

插件有则注入宿主 schedule；日或周计划、时区和目标会话传给其 remoteCreate，目标可为现有会话或新建一次。生成提示请宿主 Agent 使用 add，根据模式及数量写入条目。调度服务缺失不妨碍手工看板和工具注册，但不能创建或运行计划。创建先在宿主发生、再写本地索引，删除也是先远端再本地，异常时两个状态可能不一致，应查宿主任务和最终卡片，单看配置成功不足以确定收录完成。

#### 证据与依据

**依据 1 · 源码核查**：[lib/index.js:66-94](https://github.com/Derek-Y-JQ/knowledge-galaxy/blob/1e16863b6cc264d75efeb042d00b52bda1dbe7c3/lib/index.js#L66-L94)

工具独立注册与可选调度。

<details>
<summary>查看原文（29行）</summary>

```text
    // 2) Agent tool. toolRegistered feeds GET /health.
    try {
      const tool = createKnowledgeGalaxyTool({ store, service })
      registerEffect(ctx, () => ctx.tools.register(tool), 'knowledge-galaxy: tool')
      health.toolRegistered = true
    } catch (error) {
      health.toolRegistered = false
      warn(`注册 knowledge_galaxy 工具失败：${String(error)}`)
    }

    // 3) Optional schedule integration; the rest of the plugin keeps working without it.
    try {
      if (typeof ctx.inject === 'function') {
        ctx.inject(['schedule'], (scope) => {
          try {
            const value = scope?.schedule ?? (typeof scope?.get === 'function' ? scope.get('schedule') : undefined)
            scheduleService = value ?? null
          } catch (error) {
            scheduleService = null
            warn(`获取 schedule 服务失败：${String(error)}`)
          }
          return () => {
            scheduleService = null
          }
        })
      }
    } catch (error) {
      warn(`注入 schedule 服务失败：${String(error)}`)
    }
```

</details>

**依据 2 · 源码核查**：[lib/schedule.js:147-173](https://github.com/Derek-Y-JQ/knowledge-galaxy/blob/1e16863b6cc264d75efeb042d00b52bda1dbe7c3/lib/schedule.js#L147-L173)

提示和目标。

<details>
<summary>查看原文（27行）</summary>

```text
export function buildSchedulePrompt(task) {
  const targetClause = task.target === 'session' ? '请回顾当前会话中与用户讨论过的内容，' : ''
  const topicClause = task.topic !== '' ? `主题范围：${task.topic}。` : ''
  const kindClause = task.kindHint === 'paper'
    ? '优先收录研究论文。'
    : task.kindHint === 'both' ? '可收录知识要点或研究论文。' : ''
  let categoryClause = 'categoryId / subcategoryId 留空，由插件在该模式的分类树内自动归类。'
  if (task.subcategoryId !== '') {
    categoryClause = `归入「${task.categoryName} / ${task.subcategoryName}」：传 subcategoryId="${task.subcategoryId}"。`
  } else if (task.categoryId !== '') {
    categoryClause = `归入大类「${task.categoryName}」：传 categoryId="${task.categoryId}"，subcategoryId 留空由插件在该大类内自动匹配。`
  }
  return `「知识银河」定时收录任务「${task.title}」。${targetClause}${topicClause}投递到${MODE_BRIEF[task.mode]}${kindClause}`
    + `请调用 knowledge_galaxy 工具，以 action="add"、mode="${task.mode}" 收录 ${task.count} 条最有价值的内容；`
    + `source 使用 "scheduled"，tags 中包含「${task.title}」。${categoryClause}${task.extra}`
    + '完成后用一两句话汇报收录结果即可，不要展开讲解。'
}

function buildTiming(task) {
  if (task.cadence === 'weekly') {
    return { kind: 'weekly', weekly: { time: task.time, time_zone: task.timeZone, weekdays: task.weekdays } }
  }
  return { kind: 'daily', daily: { time: task.time, time_zone: task.timeZone } }
}

function buildTarget(task) {
  return task.target === 'session' ? { kind: 'session', sessionId: task.sessionId } : { kind: 'new_once' }
```

</details>

**依据 3 · 源码核查**：[lib/schedule.js:356-418](https://github.com/Derek-Y-JQ/knowledge-galaxy/blob/1e16863b6cc264d75efeb042d00b52bda1dbe7c3/lib/schedule.js#L356-L418)

远端调用先于本地更新。

<details>
<summary>查看原文（63行）</summary>

```text
    async createTask(input) {
      const current = service()
      if (current === null || typeof current.remoteCreate !== 'function') throw scheduleUnavailable()
      const state = await store.read()
      const task = normalizeScheduleInput(input, state.taxonomy)
      const prompt = buildSchedulePrompt(task)
      let entry
      try {
        entry = await current.remoteCreate({
          title: task.title,
          prompt,
          timing: buildTiming(task),
          target: buildTarget(task),
        })
      } catch (error) {
        const message = error instanceof Error ? error.message : String(error)
        throw new HttpError(400, `创建定时任务失败：${message}`, 'schedule-create-failed')
      }
      const id = entryId(entry)
      if (id === '') throw new HttpError(500, '定时任务服务未返回任务 id', 'schedule-create-failed')

      const stored = {
        id,
        title: task.title,
        mode: task.mode,
        categoryId: task.categoryId,
        subcategoryId: task.subcategoryId,
        topic: task.topic,
        kindHint: task.kindHint,
        cadence: task.cadence,
        time: task.time,
        weekdays: task.weekdays,
        target: task.target,
        createdAt: typeof entry?.createdAt === 'string' ? entry.createdAt : new Date().toISOString(),
      }
      const { revision } = await store.mutate((draft) => {
        draft.scheduleTasks[id] = stored
      })
      return { task: publicTask(stored, entry), revision }
    },

    /** DELETE /schedule/tasks/:id — deletes remotely, then drops our row. */
    async deleteTask(id) {
      const current = service()
      if (current === null || typeof current.remoteEdit !== 'function') throw scheduleUnavailable()
      try {
        await current.remoteEdit({ id, action: 'delete' })
      } catch (error) {
        const message = error instanceof Error ? error.message : String(error)
        throw new HttpError(400, `删除定时任务失败：${message}`, 'schedule-delete-failed')
      }
      const { revision } = await store.mutate((draft) => {
        delete draft.scheduleTasks[id]
      })
      return { revision }
    },

    /** POST /schedule/tasks/:id/run. */
    async runTask(id) {
      const current = service()
      if (current === null || typeof current.run !== 'function') {
        throw new HttpError(503, '定时任务服务不可用（run 不可用）', 'schedule-unavailable')
      }
```

</details>

#### 缺口

- 未执行任何宿主计划
  **影响**：触发、工具权限和模型实际执行都不确定
  **进一步探讨**：验证固定宿主的一次合成计划及禁用后状态

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 状态持久化和备份有什么边界？

**研究主题**：工程质量与复用、缺陷与关键质疑

#### 完整回答

单个 DSH_HOME 根下的 JSON 保存分类、条目、关系、计划索引等。进程内 mutation 用队列串行执行，先克隆并增加 revision，再写独立临时文件和改名发布，完成后才更新内存。读取或解析异常尽力复制损坏状态并回到默认值，失败备份不会阻止回退，不能把备份视为保证。没有多端同步或删除恢复。API 依赖本地可信环境，作者指出没有内置鉴权；对宿主已有的访问控制，本轮不作验证。

#### 证据与依据

**依据 1 · 源码核查**：[lib/state.js:15-24](https://github.com/Derek-Y-JQ/knowledge-galaxy/blob/1e16863b6cc264d75efeb042d00b52bda1dbe7c3/lib/state.js#L15-L24)

确定存储根。

<details>
<summary>查看原文（10行）</summary>

```text

function dshHome() {
  const home = typeof process.env.DSH_HOME === 'string' ? process.env.DSH_HOME.trim() : ''
  return home !== '' ? home : join(homedir(), '.dsh')
}

/** `${DSH_HOME || ~/.dsh}/storages/knowledge-galaxy`. */
export function storageDir() {
  return join(dshHome(), 'storages', 'knowledge-galaxy')
}
```

</details>

**依据 2 · 源码核查**：[lib/state.js:153-220](https://github.com/Derek-Y-JQ/knowledge-galaxy/blob/1e16863b6cc264d75efeb042d00b52bda1dbe7c3/lib/state.js#L153-L220)

异常备份、串行链、写入。

<details>
<summary>查看原文（68行）</summary>

```text
  async #loadFromDisk() {
    let raw
    try {
      raw = await readFile(this.file, 'utf8')
    } catch (error) {
      if (error && error.code === 'ENOENT') return defaultState()
      this.warn(`读取状态文件失败，使用默认状态：${String(error)}`)
      await this.#backupCorrupt()
      return defaultState()
    }
    try {
      return normalizeState(JSON.parse(raw))
    } catch (error) {
      this.warn(`状态文件损坏，已备份并重置：${String(error)}`)
      await this.#backupCorrupt()
      return defaultState()
    }
  }

  async #backupCorrupt() {
    try {
      await mkdir(dirname(this.file), { recursive: true })
      await copyFile(this.file, `${this.file}.bak-${timestampSuffix()}`)
    } catch {
      // backup is best effort
    }
  }

  /** Wait for pending writes, then return the current state reference. */
  async read() {
    await this.load()
    await this.chain
    return this.state
  }

  /**
   * Apply one serialized mutation.
   * @param {(draft: object) => any} mutator - mutates the draft and returns a value.
   * @returns {Promise<{ value: any, revision: number }>}
   */
  async mutate(mutator) {
    const run = async () => {
      const current = await this.load()
      const draft = structuredClone(current)
      const value = await mutator(draft)
      draft.revision = (Number.isSafeInteger(current.revision) ? current.revision : 0) + 1
      await this.#persist(draft)
      this.state = draft
      return { value, revision: draft.revision }
    }
    const previous = this.chain
    const task = previous.then(run, run)
    this.chain = task.then(() => undefined, () => undefined)
    return task
  }

  async #persist(draft) {
    await mkdir(dirname(this.file), { recursive: true })
    const temp = `${this.file}.tmp-${process.pid}-${randomBytes(4).toString('hex')}`
    try {
      await writeFile(temp, `${JSON.stringify(draft, null, 2)}\n`, 'utf8')
      await rename(temp, this.file)
    } finally {
      try {
        await unlink(temp)
      } catch {
        // temp file already renamed or never created
      }
```

</details>

**依据 3 · 作者声明**：[README.md:87-102](https://github.com/Derek-Y-JQ/knowledge-galaxy/blob/1e16863b6cc264d75efeb042d00b52bda1dbe7c3/README.md#L87-L102)

作者数据和部署边界。

<details>
<summary>查看原文（16行）</summary>

```text
成功返回 `{ ok: true, ... }`，失败返回 `{ ok: false, error, code? }`。写操作需 `content-type: application/json`，body 上限 1 MB，带 `Origin` 时必须同源。

## 数据

- `$DSH_HOME/storages/knowledge-galaxy/state.json`（`$DSH_HOME` 缺省 `~/.dsh`），单文件 JSON：`version` `revision` `settings` `taxonomy` `items` `links` `scheduleTasks`。
- 每次写操作 `revision + 1`，采用临时文件 + rename 原子写入；文件损坏时备份为 `state.json.bak-<时间戳>` 后回退到默认状态。
- 看板视图、时间粒度、上次停留的模式等界面偏好保存在浏览器 localStorage。

## 已知限制

- **回到原对话**：DSH 没有向插件公开的会话跳转接口，按钮会依次尝试几个可能的方法名；都不存在时改为复制会话 ID 并提示。这一项未能在真实 DSH 中验证。
- 自动归类与模式预判是关键词启发式，置信度低时请在详情页确认分类。
- `[[卡片标题]]` 按标题精确匹配（忽略大小写）；目标卡片改名后需要同步修改引用。
- 定时收录依赖 DSH 的 `schedule` 服务；删除分类不会改写已创建任务的提示词，届时工具会回退到模式内自动归类。
- 星图是 Canvas 2D 实时渲染，每颗行星最多画 10 颗卫星，其余以「+N 颗卫星」提示，点击行星可在面板中看到全部卡片。
- 单机单文件存储，无多端同步；删除不可恢复；API 无鉴权，不要暴露到公网。
```

</details>

#### 缺口

- 未做真实恢复或多进程验收
  **影响**：文件能否挽回及冲突代价未知
  **进一步探讨**：以独立存储副本核对重启、恢复、隔离

<a id="research-q05"></a>

<a id="detail-section-15"></a>

### Q05 · 何时值得替代手工整理？

**研究主题**：采用判断、效果与总成本、新假设与验证

#### 完整回答

对想反复复用学习或论文笔记的人，先用相同的十张合成卡片，对照手写 Markdown 索引与 DSH 条目。记录保存、重新找到原信息、发现跨模式引用的人工时间，同时记录错误分类、错误链接、会话来路和定时误收录。假设统一入口减少人工摘录，代价可能是看板维护、额外宿主模型任务和备份。出现不明来源、损坏或跨用户不当可见就停用，从备份恢复原整理流程。

#### 证据与依据

**依据 1 · 源码核查**：[lib/tool.js:125-155](https://github.com/Derek-Y-JQ/knowledge-galaxy/blob/1e16863b6cc264d75efeb042d00b52bda1dbe7c3/lib/tool.js#L125-L155)

收录和低置信度提醒。

<details>
<summary>查看原文（31行）</summary>

```text
    if (action === 'add') {
      const title = typeof input.title === 'string' ? input.title.trim() : ''
      if (title === '') throw new Error('action=add 需要提供非空的 title')
      const session = exec?.agent?.session
      const sessionId = pickString(session?.id)
      const taskTitle = pickString(session?.taskTitle, session?.scheduleTitle)
      const sourceDetail = { ...(sessionId === undefined ? {} : { sessionId }), ...(taskTitle === undefined ? {} : { taskTitle }) }
      const created = await service.addItem(
        {
          title,
          ...(mode === undefined ? (isMode(options.defaultMode) ? { mode: options.defaultMode } : {}) : { mode }),
          ...(typeof input.kind === 'string' ? { kind: input.kind } : {}),
          ...(typeof input.categoryId === 'string' ? { categoryId: input.categoryId } : {}),
          ...(typeof input.subcategoryId === 'string' ? { subcategoryId: input.subcategoryId } : {}),
          ...(Array.isArray(input.tags) ? { tags: input.tags } : {}),
          ...(typeof input.summary === 'string' ? { summary: input.summary } : {}),
          ...(typeof input.content === 'string' ? { content: input.content } : {}),
          ...(typeof input.status === 'string' ? { status: input.status } : {}),
          ...(isPlainObject(input.paper) ? { paper: input.paper } : {}),
          source: typeof input.source === 'string' ? input.source : 'scheduled',
          sourceDetail,
        },
        { defaultSource: 'scheduled', lenientIds: true },
      )
      const state = await store.read()
      let summary = `已收录到【${location(state.taxonomy, created.item)}】${created.item.title}`
        + `（${KIND_LABELS[created.item.kind] ?? created.item.kind}，来源：${SOURCE_LABELS[created.item.source] ?? created.item.source}）。`
      if (created.suggestion !== undefined && created.suggestion.confidence < 0.35) {
        summary += '（自动归类置信度较低，建议在看板中确认分类）'
      }
      return { ok: true, summary, itemId: created.item.id, items: [toListItem(created.item)], counts: buildCounts(state) }
```

</details>

**依据 2 · 源码核查**：[lib/service.js:359-389](https://github.com/Derek-Y-JQ/knowledge-galaxy/blob/1e16863b6cc264d75efeb042d00b52bda1dbe7c3/lib/service.js#L359-L389)

可对照引用关系。

<details>
<summary>查看原文（31行）</summary>

```text
function syncReferenceLinks(draft, item) {
  const byTitle = new Map()
  for (const other of Object.values(draft.items)) {
    if (other.id === item.id || typeof other.title !== 'string') continue
    const key = other.title.trim().toLowerCase()
    const known = byTitle.get(key)
    if (known === undefined || String(other.createdAt ?? '') > String(known.createdAt ?? '')) byTitle.set(key, other)
  }
  const wanted = new Set()
  for (const title of extractReferences(item.content)) {
    const target = byTitle.get(title.toLowerCase())
    if (target !== undefined) wanted.add(target.id)
  }
  for (const [linkId, link] of Object.entries(draft.links)) {
    if (link.kind !== 'ref' || link.refOwner !== item.id) continue
    const targetId = (link.itemIds ?? []).find((id) => id !== item.id)
    if (targetId !== undefined && wanted.has(targetId)) wanted.delete(targetId)
    else delete draft.links[linkId]
  }
  for (const targetId of wanted) {
    const link = {
      id: newId('ml'),
      kind: 'ref',
      refOwner: item.id,
      itemIds: [item.id, targetId],
      label: REF_LINK_LABEL,
      note: '',
      createdAt: nowIso(),
    }
    draft.links[link.id] = link
  }
```

</details>

**依据 3 · 作者声明**：[README.md:89-102](https://github.com/Derek-Y-JQ/knowledge-galaxy/blob/1e16863b6cc264d75efeb042d00b52bda1dbe7c3/README.md#L89-L102)

边界和试用成本。

<details>
<summary>查看原文（14行）</summary>

```text
## 数据

- `$DSH_HOME/storages/knowledge-galaxy/state.json`（`$DSH_HOME` 缺省 `~/.dsh`），单文件 JSON：`version` `revision` `settings` `taxonomy` `items` `links` `scheduleTasks`。
- 每次写操作 `revision + 1`，采用临时文件 + rename 原子写入；文件损坏时备份为 `state.json.bak-<时间戳>` 后回退到默认状态。
- 看板视图、时间粒度、上次停留的模式等界面偏好保存在浏览器 localStorage。

## 已知限制

- **回到原对话**：DSH 没有向插件公开的会话跳转接口，按钮会依次尝试几个可能的方法名；都不存在时改为复制会话 ID 并提示。这一项未能在真实 DSH 中验证。
- 自动归类与模式预判是关键词启发式，置信度低时请在详情页确认分类。
- `[[卡片标题]]` 按标题精确匹配（忽略大小写）；目标卡片改名后需要同步修改引用。
- 定时收录依赖 DSH 的 `schedule` 服务；删除分类不会改写已创建任务的提示词，届时工具会回退到模式内自动归类。
- 星图是 Canvas 2D 实时渲染，每颗行星最多画 10 颗卫星，其余以「+N 颗卫星」提示，点击行星可在面板中看到全部卡片。
- 单机单文件存储，无多端同步；删除不可恢复；API 无鉴权，不要暴露到公网。
```

</details>

#### 缺口

- 本轮没有任务计时或账单
  **影响**：实际采用价值未证实
  **进一步探讨**：固定卡片、模型与同一评价步骤对照

[返回分类](../../views/categories/RESEARCH-KNOWLEDGE.md) · [返回首页](../../../README.md)
