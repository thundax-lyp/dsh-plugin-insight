# DSH VSCode Mode

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

源码版本：[c453e66](https://github.com/Lenonss/DSH_VsCodeMode/tree/c453e66b9c348124bc1fa3bbf203539c750fc38e)

<!-- BEGIN META -->
[![GitHub ★ 37](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=37&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/Lenonss/DSH_VsCodeMode) [![npm 30d 12,817](https://img.shields.io/static/v1?label=npm+30d&message=12%2C817&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-vscode-mode) [![最新发布 2026-11-27](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-27&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-vscode-mode)
<!-- END META -->

> **功能**：在 DSH Web 对话旁提供 Monaco 编辑器、变更审查、SVN 侧栏和 HTML 计划及材料采集。

> **亮点**：在官方侧栏接管文件后，把匹配的会话变更证据纳入同屏审查。官方 Undo 再检查活动会话、字节证据、工作区后端版本与读回结果；这些限制用于支持有条件的撤回。[Q01](#research-q01) [Q02](#research-q02)

> **主要限制**：审查记录存在时，历史原件或活动 provider 版本仍可能缺失。Keep 可只改审查库，跨端 Undo、材料投递和计划批准后的退出各有额外状态，界面一处已更新只能作为该阶段凭证。[Q02](#research-q02) [Q03](#research-q03)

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
  - [Q01 · 同屏操作比切到独立编辑器具体省掉哪一次交接？](#detail-section-11)
  - [Q02 · 官方审查和兼容待审如何取得证据，Keep 和 Undo 分别改动什么？](#detail-section-12)
  - [Q03 · HTML 计划批准和材料表单保存是否已经完成交接？](#detail-section-13)
  - [Q04 · 哪些功能依赖新版宿主、外部命令或操作者继续确认？](#detail-section-14)
  - [Q05 · 如何只试一个编辑审查任务并保留轻量退出？](#detail-section-15)
  - [Q06 · 统一展示阶段证据能否减少把部分成功当成已结案？](#detail-section-16)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：频繁用 DSH Web 改动已有项目文本的开发者，可以在对话旁打开文件并核对本轮差异。典型任务是保留一处修改、撤回另一处并核实磁盘状态。[Q01](#research-q01)

原生文件预览用于查看内容，独立编辑器配合 Git 或 SVN 可审查磁盘。插件增量在于将相应轮次和审查决定放入会话，但仍需以真实工作树检查结果。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 侧栏文件编辑 | 在对话旁查看和编辑文件 | 官方侧栏需相应宿主服务 |
| 会话差异审查 | 确认本轮修改、保留或受控撤回 | Undo 依赖活动会话、证据和 provider 版本 |
| HTML 计划 | 显示计划并完成审批与退出 | 用户要求修改时继续规划 |
| 材料采集 | 保存附件与表单并投递会话 | 保存和确认投递需分开核对 |
| SVN 工具 | 查询、提交或更新工作副本 | 依赖外部 svn、工作副本和权限 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| DSH ≥0.2.3-alpha.3 且 <0.3.0，Node ^22.19.0 或 ≥24 | 是 | 包声明的宿主版本与构建环境 | 无当前版本兼容依据 |
| 官方侧栏 tab、slots、工作区文件服务 | 对同屏入口和审查必需 | 文件打开与 diff 接线 | 界面回退或能力缺失 |
| 活动会话、原件及版本守卫 | 对官方 Undo 必需 | 限定写回范围 | 保留展示或 Keep 并退出撤回 |
| svn CLI 与合规工作副本 | 仅 SVN 能力 | 承接版本控制操作 | 依赖失败需外部核查 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 准备 | 开发者固定版本，在临时工作区开启 DSH Web | 宿主载入且工作区身份一致 |
| 审查 | 发起两处文本改动并定位候选差异 | 当前轮次来源与外部 diff 对得上 |
| 核对 | 保留一块、按条件撤回另一块 | 独立确认磁盘与最终审查决定，不一致即停止 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次使用 | 编辑器前端与归档占用未知 | 核对版本、工作区与授权 | 未量化安装时间 |
| 持续使用 | DSH home SQLite 增量未知 | 追踪更新、核对真实文件与会话 | 功能依赖宿主服务 |
| 失败恢复 | 外部编辑器和版本工具照常使用 | 保留现场、分辨冲突与部分成功 | 无恢复时间对照 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 文件与对话同屏 | 侧栏注册、打开失败回退 | 同任务是否更快 |
| 受控撤回 | 版本条件写、写后哈希和操作日志 | 跨后端竞争与恢复表现 |
| 材料交接 | 授权、落盘与投递分别处理 | 中断和重连后实际可达性 |

> **思考**：审查记录存在时，历史原件或活动 provider 版本仍可能缺失。Keep 可只改审查库，跨端 Undo、材料投递和计划批准后的退出各有额外状态，界面一处已更新只能作为该阶段凭证。[Q02](#research-q02) [Q03](#research-q03)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：在官方侧栏接管文件后，把匹配的会话变更证据纳入同屏审查。官方 Undo 再检查活动会话、字节证据、工作区后端版本与读回结果；这些限制用于支持有条件的撤回。[Q01](#research-q01) [Q02](#research-q02)

官方审查为缺失原始字节的历史材料保留展示与保留操作，文件修改则要求当前证据。写前日志把后端文件写入与审查行提交间的部分失败转成一次有界核对。[Q02](#research-q02)

<a id="detail-section-5"></a>

### 1.4 主要限制

审查记录存在时，历史原件或活动 provider 版本仍可能缺失。Keep 可只改审查库，跨端 Undo、材料投递和计划批准后的退出各有额外状态，界面一处已更新只能作为该阶段凭证。[Q02](#research-q02) [Q03](#research-q03)

<a id="detail-section-6"></a>

### 1.5 使用建议

可在一份临时受版本管理文本上，先对照外部 diff 再分别处理两个差异块。工作区不一致、缺证据、写后核对不符时停用撤回并保留现场，回外部工具处理。[Q05](#research-q05)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定源码支持侧栏、审查、计划与材料的接线判断。未执行目标代码，宿主加载、跨状态恢复和用户收益待测。

- 已检查：作者 README、包清单、源码路径 src/client/officialSidebar.ts、src/client/refCopy.ts、src/client/refIntake.ts、src/officialCapture.ts、src/reviewRpc.ts、src/reviewUndo.ts、src/index.ts、src/htmlPlanMode.ts、src/client/uiIntakeBridge.ts、package.json、src/officialMcp.ts、src/svnTools.ts、src/testCheckMode.ts、src/paths.ts 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：关注同屏编辑、会话审查及影响采用的计划、材料和连接器变化。LSP、调试、Unity 以及其他适配没有作端到端验证。
- 下一步：在相同文件和会话布局对照现有流程与阶段证据提示，测外部写入冲突、回执丢失时的误判和人工核对时间。[Q06](#research-q06)

**分析版本**

- **仓库**：[Lenonss/DSH_VsCodeMode](https://github.com/Lenonss/DSH_VsCodeMode)
- **版本号**：0.52.1（[固定提交 c453e66](https://github.com/Lenonss/DSH_VsCodeMode/tree/c453e66b9c348124bc1fa3bbf203539c750fc38e)）
- **版本日期**：2026-12-02（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

待验证的设计是给写回和投递界面暴露可核对的阶段凭证，检验能否减少将中间状态误认成结案所导致的重复操作。[Q06](#research-q06)

在相同文件和会话布局对照现有流程与阶段证据提示，测外部写入冲突、回执丢失时的误判和人工核对时间。[Q06](#research-q06)

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 116 | 10856 | — | — | 211876 |
| .mjs | source | 17 | 4079 | 3417 | 456 | — |
| .js | source | 9 | 2724 | 2379 | 227 | — |
| .mjs | test | 7 | 642 | 596 | 48 | — |
| .ts | source | 464 | 106105 | 68505 | 30876 | — |
| .tsx | source | 7 | 2465 | 1797 | 539 | — |
| .ts | test | 371 | 54607 | 46253 | 3752 | — |
| .mts | test | 1 | 167 | 144 | 8 | — |
| .ts | example | 1 | 31 | 14 | 15 | — |

</details>

**活跃度**

Issue 活跃度数据暂未获取（查询日期：2026-12-04），可前往 [GitHub Issues](https://github.com/Lenonss/DSH_VsCodeMode/issues) 查看。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：在 DSH 对话旁回看并有条件撤回编辑时，VSCode Mode 的文件、审查、计划与材料接线能帮助完成什么，在哪些宿主与状态条件下应回到原有工具？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 同屏操作比切到独立编辑器具体省掉哪一次交接？

**研究主题**：场景与需求、贡献与相对优势

#### 完整回答

适合已在 DSH Web 让 Agent 修改受版本控制文本的开发者。外部编辑器能核对真实工作树，已有 DSH 文件预览能打开单个资源。同屏方案尝试把文件和本轮对话放进同一侧栏，并可请求定位到文件或差异区。官方侧栏存在可用 seat 和标签服务时优先注册扩展标签，注册或打开失败时旧打开方式仍有机会接管，卸载解除注册。新版整行复制写入选区文本，同时把路径和范围短期留在本客户端，匹配文本的粘贴流才可能转成引用。因条件是时窗与文本相等，引用出现时仍应核对路径；普通文本内容没有被引用文本替换。合格结果是找到当前轮次的一处变更且核实真实文件，不以编辑器已打开作为变更来源证明。

#### 证据与依据

**依据 1 · 源码核查**：[src/client/officialSidebar.ts:310-342](https://github.com/Lenonss/DSH_VsCodeMode/blob/c453e66b9c348124bc1fa3bbf203539c750fc38e/src/client/officialSidebar.ts#L310-L342)

官方标签按扩展优先级注册，失败返回并释放标签。

<details>
<summary>查看原文（33行）</summary>

```text
}): (() => void) | null {
  const { tabs, service, slots, renderTab, guide } = options
  const titleOf = typeof options.title === 'function' ? options.title : () => OFFICIAL_TAB_TITLE
  const open = (path: string | null, focusDiff: boolean): boolean => {
    try {
      // 官方语义：打开即展开侧栏；seat 未挂载（无会话画面）时抛错，降级其他打开器
      service.openTab(OFFICIAL_TAB_KIND, { params: { openPath: path || undefined, focusDiff } })
    } catch (error) {
      log.warn('官方侧边栏打开失败（' + String(error) + '）')
      return false
    }
    return true
  }
  let typeDisposer: (() => void) | null = null
  try {
    // extension 档（默认且最高）：与官方内置类型同 kind 时接管，卸载后官方恢复
    typeDisposer = tabs.register({
      id: OFFICIAL_TAB_ID,
      kind: OFFICIAL_TAB_KIND,
      priority: 'extension',
      title: () => titleOf(),
      guide: [{ order: 20, title: guide.title, description: guide.description }],
    })
  } catch (error) {
    log.warn('官方侧边栏 Tab 类型注册失败（' + String(error) + '），回退旧形态')
    return null
  }
  setEnsureSideEditor(open)
  const bodyDisposer = registerBodySlot(slots, OFFICIAL_TAB_ID, renderTab)
  return () => {
    if (typeof typeDisposer === 'function') typeDisposer()
    if (typeof bodyDisposer === 'function') bodyDisposer()
    setEnsureSideEditor(null)
```

</details>

**依据 2 · 源码核查**：[src/client/refCopy.ts:104-138](https://github.com/Lenonss/DSH_VsCodeMode/blob/c453e66b9c348124bc1fa3bbf203539c750fc38e/src/client/refCopy.ts#L104-L138)

同文本和超时检查控制引用匹配，剪贴板 text/plain 写原选区。

<details>
<summary>查看原文（35行）</summary>

```text
export function matchCopiedRef(text, now = Date.now()) {
  if (!copiedRef || !text) return null
  if (Number(now) - copiedRef.at > COPIED_REF_TTL_MS) {
    copiedRef = null
    return null
  }
  if (flattenEol(text) !== copiedRef.text) return null

  return { path: copiedRef.path, range: copiedRef.range }
}

/**
 * 拦截 copy 事件：把选区原文写进剪贴板，并记下这次复制的引用。
 * @author ddj 2026年11月15号
 * @param event 剪贴板事件
 * @param editor Monaco 编辑器实例
 * @param path 当前文件工作区相对路径
 * @returns 是否已接管（false = 交给原生复制）
 * @sideEffects 写系统剪贴板、覆盖模块内的复制记录
 */
export function handleCopyAsRef(event, editor, path) {
  if (!event?.clipboardData) return false
  const copied = copiedRefOf(editor, path)
  if (!copied) return false

  try {
    event.clipboardData.setData('text/plain', copied.text)
  } catch (error) {
    return false
  }
  rememberCopiedRef(copied)

  event.preventDefault()
  event.stopPropagation()
  return true
```

</details>

**依据 3 · 源码核查**：[src/client/refIntake.ts:201-215](https://github.com/Lenonss/DSH_VsCodeMode/blob/c453e66b9c348124bc1fa3bbf203539c750fc38e/src/client/refIntake.ts#L201-L215)

仅在输入框粘贴处理点尝试用匹配记录构建引用。

<details>
<summary>查看原文（15行）</summary>

```text
    if (!featurePrefs().refIntake) return
    if (!insideComposer(event.target)) return

    const text = String(event.clipboardData?.getData?.('text/plain') ?? '')
    // 编辑器里刚复制的选区：剪贴板存的是原文，引用只记在内存里（refCopy），这里兑现成 chip
    const copied = matchCopiedRef(text)
    const intent = copied ? 'ref' : pasteIntent(event.clipboardData)
    if (intent === null) return

    const parsed = copied ?? (intent === 'ref' ? parseRef(text) : null)
    const files = event.clipboardData?.files
    const items = parsed
      ? [{ path: parsed.path, range: parsed.range }]
      : Array.from(files ?? []).map((file) => ({ path: String(file?.name ?? ''), range: undefined })).filter((item) => item.path)
    if (!items.length) return
```

</details>

#### 缺口

- 不同宿主 UI 上的实际接管、退出和复制行为未重放
  **影响**：不能断言日常上下文切换或误引用降低
  **进一步探讨**：在同一临时文件重复执行输入框及编辑器粘贴，检查实际文本和引用路径

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 官方审查和兼容待审如何取得证据，Keep 和 Undo 分别改动什么？

**研究主题**：功能与机制、工程质量与复用、缺陷与关键质疑

#### 完整回答

采集先订阅 session 事件、创建与 flush，再枚举既有会话补读；正式内容来自 workspaceChanges 服务，路径经 fs 解为后端目标，快照写入工作区归档。RPC 分流兼容待审、官方拒绝和官方 Keep。兼容条目要求活跃会话并走累计基线；官方 Keep 走审查库决定而无文件写回，冷端可在合法作用域处理。官方 Undo 要本端活跃会话，操作标识不得换请求，审查项必须仍 pending 且修订匹配。磁盘版本守卫、可信字节、当前哈希、会话策略和写后哈希都参加判断；缺原件、新建删除无法受控或后来编辑保持拒绝。成功写出但结案丢失时，相同操作可用 before/after 哈希区分是否已有写入，若落在二者之外则停住，不能把这一路径扩展到任意历史回滚。

#### 证据与依据

**依据 1 · 源码核查**：[src/officialCapture.ts:200-226](https://github.com/Lenonss/DSH_VsCodeMode/blob/c453e66b9c348124bc1fa3bbf203539c750fc38e/src/officialCapture.ts#L200-L226)

宿主 workspaceChanges、会话订阅、快照入库和 fs 后端解析的连续接线。

<details>
<summary>查看原文（27行）</summary>

```text
): () => Promise<void> {
  const collector = createCollector({
    source: () => ctx.get('workspaceChanges'),
    prepare: async (cwd) => { await loadBucket(ctx, cwd); await repairPaths(cwd, resolvePath) },
    identity: resolvePath,
    persist: (cwd, snapshot) => {
      const saved = saveSnapshot(cwd, snapshot)
      onSnapshot?.(cwd, snapshot)
      return saved
    }, state: captureState, tracked, report: (message) => log.warn(message),
  })
  // Subscribe first: seed reads must not create a live-event race window.
  ctx.on('session/event', collector.enqueue)
  ctx.on('session/created', backfill)
  ctx.on('session/flush', collector.flush)
  for (const session of ctx.get('sessions').list()) void backfill(session)
  return collector.dispose

  /** @private @author ddj 2026年10月27号 @param cwd Source workspace. @param path Official relative path. @returns Backend-owned process path; never stringify opaque targets. @throws Invalid backend path. */
  async function resolvePath(cwd: string, path: string): Promise<string> {
    const fs = ctx.get('fs')
    const target = await fs.resolve(path, { cwd })
    const processPath = fs.processPath(target)
    if (typeof processPath !== 'string' || !processPath || processPath === '[object Object]') {
      throw new Error('官方文件路径解析失败')
    }
    return processPath
```

</details>

**依据 2 · 源码核查**：[src/reviewRpc.ts:308-336](https://github.com/Lenonss/DSH_VsCodeMode/blob/c453e66b9c348124bc1fa3bbf203539c750fc38e/src/reviewRpc.ts#L308-L336)

RPC 依据来源和决定选择累计待审、活跃 Undo 或只改库。

<details>
<summary>查看原文（29行）</summary>

```text
    'edrv.review.decide': async (args) => {
      // Keep 只写共享审查库（CAS + operationId 幂等 + WAL），冷端也放行；
      // Undo 与待审判定依赖本端会话内容或本地待审库，冷端返回可读原因而不是 500。
      try {
        const scope = await scopeOf(args.sessionId)
        if (args.id.startsWith(PENDING_PREFIX)) {
          if (!scope.live) return { ok: false, error: PENDING_NEEDS_LIVE }
          // 待审条目走累计基线：Keep 零写盘，Revert 写回并读回校验
          const result = await applyDecide(ctx.get('fs'), scope.cwd, {
            sessionId: args.sessionId,
            id: args.id.slice(PENDING_PREFIX.length),
            revision: args.revision,
            operationId: args.operationId,
            decision: args.decision,
            scope: args.scope === 'hunk' ? 'block' : 'file',
            ...(args.blockId === undefined ? {} : { blockId: args.blockId }),
          }, undefined, policyOf(ctx, sessionOf(ctx, args.sessionId)))
          if (!result.ok) return { ok: false, error: result.reason }
          return { ok: true, revision: result.flags.revision }
        }

        if (args.decision === 'rejected') {
          if (!scope.live) return { ok: false, error: UNDO_NEEDS_LIVE }
          const result = await undoReview(ctx, sessionOf(ctx, args.sessionId), scope.cwd, args)
          return { ok: true, ...result }
        }

        const result = decideReview(scope.cwd, args)
        if (!scope.live) log.info(`[review] 冷端 Keep 官方记录 ${args.id}`)
```

</details>

**依据 3 · 源码核查**：[src/reviewUndo.ts:25-54](https://github.com/Lenonss/DSH_VsCodeMode/blob/c453e66b9c348124bc1fa3bbf203539c750fc38e/src/reviewUndo.ts#L25-L54)

现有操作结果、版本与两态哈希控制恢复。

<details>
<summary>查看原文（30行）</summary>

```text
async function runUndo(ctx: Ctx, session: Session, cwd: string, request: DecideReview): Promise<{ revision: number }> {
  const db = reviewDb(cwd)
  const encoded = JSON.stringify(request)
  if (!request.operationId || request.operationId.length > 128) throw new Error('operationId 无效')
  const prior = db.prepare('SELECT * FROM review_ops WHERE operation_id=?').get(request.operationId) as OperationRow | undefined
  if (prior && prior.request !== encoded) throw new Error('operationId 已用于其他请求')
  if (prior?.state === 'committed') return JSON.parse(prior.result!)
  const detail = reviewDetail(cwd, request.id)
  if (!detail || !detail.item.current || detail.item.seq !== request.seq || detail.item.revision !== request.revision
    || detail.item.decision !== 'pending') throw new Error('审查版本冲突，请刷新后重试')
  const fs = ctx.get('fs')
  if (!fs?.readBytes || !fs?.writeText || !fs?.stat) throw new Error('后端缺少受控回滚能力')
  const target = await resolveTarget(ctx, session, detail.item.currentPath)
  const info = await fs.stat(target)
  if (!info || info.type !== 'file' || !info.version) throw new Error('文件不存在或缺少版本守卫，不能安全 Undo')
  const bytes = await fs.readBytes(target, undefined, 8 * 1024 * 1024)
  const current = rawReviewFile(bytes)
  const observed = await fs.stat(target)
  if (observed?.version !== info.version) throw new Error('文件在回滚读取期间变化，未修改文件')
  if (prior) {
    const journal = JSON.parse(prior.evidence) as UndoJournal
    if (current.hash === journal.after) return finishUndo(cwd, request)
    if (current.hash !== journal.before) throw new Error('上次 Undo 状态不确定：磁盘既非写前也非写后，禁止重复执行')
  }
  const unresolved = db.prepare("SELECT operation_id FROM review_ops WHERE state='prepared' AND json_extract(request,'$.id')=? AND operation_id<>?")
    .get(request.id, request.operationId)
  if (unresolved) throw new Error('存在未核对的 Undo，请使用原操作重试，不能创建另一项写入')
  const row = db.prepare('SELECT payload FROM review_evidence WHERE file_id=?').get(request.id) as { payload: string } | undefined
  if (!row) throw new Error('该历史记录缺少可信原始字节证据，不能 Undo；差异仍可展示和 Keep')
  const evidence = JSON.parse(row.payload) as ReviewEvidence
```

</details>

**依据 4 · 源码核查**：[src/reviewUndo.ts:55-77](https://github.com/Lenonss/DSH_VsCodeMode/blob/c453e66b9c348124bc1fa3bbf203539c750fc38e/src/reviewUndo.ts#L55-L77)

受控写前判断、prepared 日志、版本条件写和读回。

<details>
<summary>查看原文（23行）</summary>

```text
  const segments = evidenceBlocks(detail.diff, evidence)
  const texts = evidenceText(evidence)
  if (!evidence.before.present || !evidence.after.present) throw new Error('当前后端未提供受控原子删除/重建能力')
  const selected = detail.blocks.filter((block) => block.decision === 'pending' && (request.scope !== 'hunk' || block.id === request.blockId))
  if (!selected.length) throw new Error('差异块不存在或已处理')
  // Build the expected disk version by removing only previously rejected blocks.
  const rejected = new Set(detail.blocks.filter((block) => block.decision === 'rejected').map((block) => block.id))
  const expected = reverseBlocks(texts.after, segments, rejected)
  if (rawReviewFile(Buffer.from(expected)).hash !== current.hash) throw new Error('当前文件已被后续编辑，版本与回滚证据冲突，未修改文件')
  const undo = new Set([...rejected, ...selected.map((block) => block.id)])
  const next = reverseBlocks(texts.after, segments, undo)
  const journal = { before: current.hash, after: rawReviewFile(Buffer.from(next)).hash }
  const latest = reviewDetail(cwd, request.id)
  if (!latest?.item.current || latest.item.revision !== request.revision || latest.item.decision !== 'pending') {
    throw new Error('审查版本在回滚校验期间变化，未修改文件')
  }
  db.prepare("INSERT INTO review_ops VALUES(?,?,'prepared',NULL,?) ON CONFLICT(operation_id) DO NOTHING")
    .run(request.operationId, encoded, JSON.stringify(journal))
  // Provider checks the exact observation inside its atomic mutation critical section.
  await fs.writeText(target, next, { kind: 'replaceIfVersion', version: info.version }, undefined, policyOf(ctx, session))
  const written = rawReviewFile(await fs.readBytes(target, undefined, 8 * 1024 * 1024))
  if (written.hash !== journal.after) throw new Error('Undo 写后内容不确定，请保留原操作重试核对')
  return finishUndo(cwd, request)
```

</details>

#### 缺口

- 尚未以真实远端 provider 重放竞争写和断线恢复
  **影响**：原子版本条件的实际语义随宿主后端而定
  **进一步探讨**：注入已写未确认和外部版本变化，独立对照磁盘与审查记录

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · HTML 计划批准和材料表单保存是否已经完成交接？

**研究主题**：功能与机制、依赖、兼容与流程、缺陷与关键质疑

#### 完整回答

计划退出工具将审批交给宿主，用户关掉审批自行发言时保留模式，拒绝或要求修改会回到调整；批准后还需要退出动作成功才能返回 approved 与 exited。材料入口属于另一条路。客户端先校验页面授权与提交编号，按页面令牌和编号处理进行中或已接受请求，按配置校验附件，然后上传、保存并投递给当前会话。本机服务已写的材料可以只继续投递，代码另有 sentAt 与 sentConfirmed 判定。批准、文件保存与确认投递是三个不同结果；应核对模式状态、清单文件和对话返回，不能以单条进度进展替代。

#### 证据与依据

**依据 1 · 源码核查**：[src/index.ts:211-225](https://github.com/Lenonss/DSH_VsCodeMode/blob/c453e66b9c348124bc1fa3bbf203539c750fc38e/src/index.ts#L211-L225)

主入口挂载计划、材料工具和配套功能。

<details>
<summary>查看原文（15行）</summary>

```text
  registerRoutes(ctx, config, dispatch, noteWarning)
  // MCP 一律由官方 mcpManager 管理（engines.dsh >= 0.2.3-alpha.3）：插件不再装配自己的 MCP
  // 运行时、隔离层与发现工具，项目级 .mcp.json 也不再读取。
  log.info('MCP 由官方连接器管理：插件不装配 MCP 运行时与隔离层')
  /** @author ddj 2026年09月28号 @param args Session-bound plan. @returns Validated inbox result. */
  function submitPlan(args: RpcRequestMap['svn.aiPlanSubmit']) { return dispatch('svn.aiPlanSubmit', args) }
  await installPlanTool(ctx, submitPlan)
  await installSvnTools(ctx, runtime.svnRpc.api)
  // 只读编辑说明：模型可以给文件留一句「为什么改」，只展示、不参与差异判定
  await installNoteTool(ctx, (session) => cwdOfSession(ctx, session as never))
  // UI 材料页：`/ui-builder 创建ui` 的默认入口，生成页面后由客户端在官方 HTML 预览布打开
  await installUiIntakeTool(ctx, (session) => cwdOfSession(ctx, session as never))
  // HTML 计划页骨架：模型只填 <main>，外壳由插件统一套用
  await installPlanPageTool(ctx, (session) => cwdOfSession(ctx, session as never))
  ctx.effect(mountInbox, 'vscode-mode:open-inbox')
```

</details>

**依据 2 · 源码核查**：[src/htmlPlanMode.ts:325-367](https://github.com/Lenonss/DSH_VsCodeMode/blob/c453e66b9c348124bc1fa3bbf203539c750fc38e/src/htmlPlanMode.ts#L325-L367)

用户意见、关闭、批准和退出失败的分支各自明确。

<details>
<summary>查看原文（43行）</summary>

```text
        signal: exec.signal,
      })
    } catch (cause) {
      // 用户关掉审批改成自己发言（官方卡片的「要求修改」也在这里）：结束本轮，模式保持开启。
      if ((cause as { code?: unknown } | null)?.code === 'ASK_CANCELLED') return onReviewDismissed(exec)
      throw cause
    }

    const item = reviewItemOf(answer)
    if (!isApproved(item)) {
      const feedback = item?.custom ?? ''
      throw new Error(feedback
        ? '用户选择继续规划；反馈：' + feedback
        : '用户选择继续规划；请修订计划后重新提交')
    }

    const exited = await deps.exitMode(agent, exec.signal)
    if (!exited.ok) throw new Error('批准后无法退出 HTML 计划模式：' + String(exited.error ?? '未知原因') + '；请手动执行 /html-plan off')
    return { approved: true, exited: true }
  }

  return {
    name: HTML_PLAN_EXIT_TOOL,
    description: 'Use only in HTML plan mode. Present the complete plan for the user\'s review and leave the mode on approval.',
    parameters: {
      plan: { type: 'string', required: true, description: 'The complete plan, as markdown, starting with a # heading that names it.' },
    },
    output: {
      schema: {
        type: 'object',
        additionalProperties: false,
        properties: {
          approved: { type: 'boolean', required: true },
          exited: { type: 'boolean' },
        },
      },
      /** @author ddj 2026年11月25号 @author ddj 2026年11月27号（接管发言也说明模式状态） @param _args 参数 @param result 执行结果 @returns 模型可见文本 */
      render: (_args: unknown, result: { approved?: boolean; exited?: boolean }) => [{
        type: 'text',
        text: result?.approved === true
          ? 'Plan approved — HTML plan mode exited; carry out the plan starting with your next step.'
          : 'The user closed the plan review to reply in their own words; HTML plan mode remains active. '
            + 'Treat that message as feedback on the plan, revise it, and submit it again with exit_html_plan_mode.',
```

</details>

**依据 3 · 源码核查**：[src/client/uiIntakeBridge.ts:514-551](https://github.com/Lenonss/DSH_VsCodeMode/blob/c453e66b9c348124bc1fa3bbf203539c750fc38e/src/client/uiIntakeBridge.ts#L514-L551)

会话授权、编号、并发、附件检查与保存阶段分开。

<details>
<summary>查看原文（38行）</summary>

```text
  async function submit(message: IntakePageMessage, frame: HTMLIFrameElement): Promise<void> {
    const granted = await grantOf(ctx, grants, message, frame, true)
    if (!granted.ok) {
      postError(frame, 'save', granted.message)
      return
    }
    const grant = granted.grant
    const submissionId = typeof message.submissionId === 'string' ? message.submissionId : ''
    if (!/^[A-Za-z0-9][A-Za-z0-9_-]{7,63}$/u.test(submissionId)) {
      postError(frame, 'save', '提交编号无效，请刷新页面后重试')
      return
    }
    const key = grant.token + '|' + submissionId
    const previous = states.get(key)
    if (previous?.accepted) {
      postTo(frame, { type: 'result', ok: true, stage: 'accepted', submissionId, ...(previous.manifestPath ? { manifestPath: previous.manifestPath } : {}) })
      return
    }
    if (inflight.has(key)) {
      postError(frame, 'save', '这次提交正在处理中，请稍候')
      return
    }
    const checked = filesOf(message, grant.config.limits)
    if (!checked.ok) {
      postError(frame, 'save', checked.message)
      return
    }
    const run = (async () => {
      const receipts = checked.files.length
        ? await uploadFiles(ctx, grant.sessionId, checked.files, controller.signal, (done, total, loaded, size) => {
          postTo(frame, { type: 'progress', stage: 'upload', done, total, ...(loaded === undefined ? {} : { loaded, size }) })
        })
        : []
      if (controller.signal.aborted) return
      postTo(frame, { type: 'progress', stage: 'save' })
      const saved = await saveWithFallback(grant, submissionId, message.form, checked.files, receipts)
      if (!saved.ok) {
        postError(frame, 'save', saved.message)
```

</details>

**依据 4 · 源码核查**：[src/client/uiIntakeBridge.ts:570-609](https://github.com/Lenonss/DSH_VsCodeMode/blob/c453e66b9c348124bc1fa3bbf203539c750fc38e/src/client/uiIntakeBridge.ts#L570-L609)

投递与已保存提交的续送读取分开确认。

<details>
<summary>查看原文（40行）</summary>

```text
      const messageText = String(result.message ?? buildIntakeMessage({
        pagesDir: grant.pagesDir,
        slug: grant.config.slug,
        manifestPath,
        title: String(result.title ?? ''),
        screen: result.screen ?? grant.config.screen,
        assets: [],
        hasMockPath: false,
      }))
      await deliver(grant, frame, submissionId, messageText, receipts)
    })().catch((error: unknown) => {
      postError(frame, 'save', '材料处理失败：' + messageOf(error))
    }).finally(() => {
      inflight.delete(key)
    })
    inflight.set(key, run)
    await run
  }

  /** saved：本机材料服务已落盘，只负责把清单发给当前会话（不重复保存）。 */
  async function saved(message: IntakePageMessage, frame: HTMLIFrameElement): Promise<void> {
    const granted = await grantOf(ctx, grants, message, frame, true)
    if (!granted.ok) {
      postError(frame, 'send', granted.message, { saved: true })
      return
    }
    const grant = granted.grant
    const submissionId = typeof message.submissionId === 'string' ? message.submissionId : ''
    if (!/^[A-Za-z0-9][A-Za-z0-9_-]{7,63}$/u.test(submissionId)) {
      postError(frame, 'send', '提交编号无效，请刷新页面后重试', { saved: true })
      return
    }
    const last = await latestOf(grant)
    if (!last || last.submissionId !== submissionId) {
      postError(frame, 'send', '没有找到这次材料提交，请重新提交', { saved: true })
      return
    }
    if (last.sentAt && last.sentConfirmed) {
      rememberAccepted(grant.token, submissionId)
      postTo(frame, { type: 'result', ok: true, stage: 'accepted', submissionId, ...(last.manifestPath ? { manifestPath: last.manifestPath } : {}) })
```

</details>

#### 缺口

- 未跑宿主审批、附件暂存与断线投递组合
  **影响**：不能把客户端进行中记录当作任意重启后的全局恰好一次保证
  **进一步探讨**：在临时会话对比保存后断线、会话换页和续送，核对实际对话内容

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 哪些功能依赖新版宿主、外部命令或操作者继续确认？

**研究主题**：依赖、兼容与流程、缺陷与关键质疑、工程质量与复用

#### 完整回答

清单要求 Node 22.19 系列或 24 以上，并声明 DSH 从 0.2.3-alpha.3 到 0.3.0 之前；不能以前期版本的加载经验替代。MCP 归官方连接器，本入口明确移除自管运行时与项目 .mcp.json 读取；界面出现接管标记不是连接成功。SVN 工具依赖宿主工具注册与会话作用域，再通过外部 svn 调用处理工作副本，错误沿退出码归类；即使工作区可访问也应按 SVN 原有流程核对脏状态。测试验收模式另外需要投影、系统提示、工具和命令服务；投影注册失败关闭功能，模式和测试上报不是独立测试运行证据。

#### 证据与依据

**依据 1 · 源码核查**：[package.json:30-36](https://github.com/Lenonss/DSH_VsCodeMode/blob/c453e66b9c348124bc1fa3bbf203539c750fc38e/package.json#L30-L36)

固定最低 Node／DSH 版本以清单为准。

```text
  "type": "module",
  "engines": {
    "node": "^22.19.0 || >=24.0.0",
    "dsh": ">=0.2.3-alpha.3 <0.3.0-0"
  },
  "packageManager": "pnpm@11.3.0",
  "main": "./lib/index.js",
```

**依据 2 · 源码核查**：[src/index.ts:211-218](https://github.com/Lenonss/DSH_VsCodeMode/blob/c453e66b9c348124bc1fa3bbf203539c750fc38e/src/index.ts#L211-L218)

实际主入口不再装配自管 MCP，仍挂接 SVN 工具。

```text
  registerRoutes(ctx, config, dispatch, noteWarning)
  // MCP 一律由官方 mcpManager 管理（engines.dsh >= 0.2.3-alpha.3）：插件不再装配自己的 MCP
  // 运行时、隔离层与发现工具，项目级 .mcp.json 也不再读取。
  log.info('MCP 由官方连接器管理：插件不装配 MCP 运行时与隔离层')
  /** @author ddj 2026年09月28号 @param args Session-bound plan. @returns Validated inbox result. */
  function submitPlan(args: RpcRequestMap['svn.aiPlanSubmit']) { return dispatch('svn.aiPlanSubmit', args) }
  await installPlanTool(ctx, submitPlan)
  await installSvnTools(ctx, runtime.svnRpc.api)
```

**依据 3 · 源码核查**：[src/officialMcp.ts:18-25](https://github.com/Lenonss/DSH_VsCodeMode/blob/c453e66b9c348124bc1fa3bbf203539c750fc38e/src/officialMcp.ts#L18-L25)

信息端点报官方接管及实际探测版本。

```text
/**
 * 读接管信息。
 * @public @author ddj 2026年11月30号
 * @returns 运行中版本与恒真的接管标记
 */
export async function officialMcpInfo(): Promise<OfficialMcpInfo> {
  return { version: await detectVersionLive(), official: true }
}
```

**依据 4 · 源码核查**：[src/svnTools.ts:146-172](https://github.com/Lenonss/DSH_VsCodeMode/blob/c453e66b9c348124bc1fa3bbf203539c750fc38e/src/svnTools.ts#L146-L172)

外部工具运行、退出码和作用域错误处理。

<details>
<summary>查看原文（27行）</summary>

```text
async function runWrite(api: SvnToolApi, scope: SvnToolScope, argv: string[]): Promise<{ code: number | null; text: string }> {
  const outcome = await api.run(scope.root, argv, MUTATE_GRACE_MS)
  const text = [outcome.stdout, outcome.stderr].filter(Boolean).join('\n').trim()
  if (outcome.code !== 0) {
    const info = classifySvnError(text)
    throw new Error(info.message)
  }
  return { code: outcome.code, text }
}

/**
 * 包一层统一错误处理：只读拒绝带 code，其余透传可读文案。
 * @author ddj 2026年11月15号
 * @param exec 执行上下文 @param api 工具 API @param body 实现
 * @returns 归一化结果
 */
async function guarded(exec: ToolExec, api: SvnToolApi, body: (scope: SvnToolScope, sessionId: string) => Promise<unknown>): Promise<unknown> {
  try {
    if (exec.signal?.aborted) return { ok: false, error: '调用已取消' }
    const sessionId = sessionIdOf(exec)
    const scope = await api.scopeOf(sessionId)
    if ('err' in scope) return { ok: false, error: scope.err }
    return toLosslessJson(await body(scope, sessionId))
  } catch (error) {
    const info = svnErrorOf(error)
    return toLosslessJson({ ok: false, ...(info.code ? { code: info.code } : {}), error: info.error })
  }
```

</details>

**依据 5 · 源码核查**：[src/testCheckMode.ts:438-479](https://github.com/Lenonss/DSH_VsCodeMode/blob/c453e66b9c348124bc1fa3bbf203539c750fc38e/src/testCheckMode.ts#L438-L479)

测试验收在宿主服务注入和投影注册后才可用。

<details>
<summary>查看原文（42行）</summary>

```text
export function installCheckMode(ctx: Ctx, options: CheckModeOptions = {}): boolean {
  if (typeof ctx?.inject !== 'function') {
    log.warn('/test-check 未装配：DSH 未提供 ctx.inject')
    return false
  }
  try {
    ctx.inject(
      ['sessionProjections', 'systemPrompt', 'tools', 'commands'],
      (sctx: unknown) => {
        void setupCheckMode(sctx, { ...options, hostCtx: sctx }).catch((error: unknown) => {
          log.warn('/test-check 装配失败：' + (error instanceof Error ? error.message : String(error)))
        })
      },
    )
    return true
  } catch (error) {
    log.warn('/test-check 装配调度失败：' + (error instanceof Error ? error.message : String(error)))
    return false
  }
}

/**
 * 真正把投影、两条 section、两个工具与命令挂到宿主上。
 * @author ddj 2026年11月25号
 * @param ctx 已注入服务的宿主上下文
 * @param options 安装选项
 * @returns 是否装配成功
 */
export async function setupCheckMode(ctx: unknown, options: CheckModeOptions = {}): Promise<boolean> {
  const loadModule = typeof options.loadModule === 'function' ? options.loadModule : loadHostModule
  const projections = serviceOf(ctx, 'sessionProjections') as ProjectionsLike | undefined
  if (!projections || typeof projections.register !== 'function') {
    log.warn('/test-check 未装配：宿主没有 sessionProjections 服务（测试验收模式不可用）')
    return false
  }

  let handle: ProjectionHandleLike
  try {
    handle = await projections.register(checkProjectionDefinition as unknown)
  } catch (error) {
    log.warn('/test-check 未装配：会话投影注册失败：' + (error instanceof Error ? error.message : String(error)))
    return false
```

</details>

#### 缺口

- 不同宿主中的连接器迁移、实际 SVN 版本和投影资源可用性未知
  **影响**：不能把声明范围或工具入口写成覆盖全环境
  **进一步探讨**：在采用配置记录宿主、Node、svn 实际版本及连接和失败诊断

<a id="research-q05"></a>

<a id="detail-section-15"></a>

### Q05 · 如何只试一个编辑审查任务并保留轻量退出？

**研究主题**：效果与总成本、采用判断

#### 完整回答

首次只给隔离的 Git 工作目录和普通文本，确认浏览器页面与会话资源确实指向同一目录。让一次会话形成两块已知变化，Keep 一块并用独立 diff 核对未动磁盘，再尝试只撤另一块；试用只在文件仍匹配该次证据和后端能力时继续。持续采用会多出归档 SQLite、宿主升级、页面状态和外部版本工具核对，人工耗时、磁盘量与现金均未量化。出现无法定位来源、活动会话不可用或读回不一致时停止该次 Undo，保留工作树与审查记录并回独立编辑器/版本控制。客户端注销解除侧栏注册，用户归档 DB 在 DSH home 另存，不以界面退出推断已删除。

#### 证据与依据

**依据 1 · 源码核查**：[src/client/officialSidebar.ts:323-342](https://github.com/Lenonss/DSH_VsCodeMode/blob/c453e66b9c348124bc1fa3bbf203539c750fc38e/src/client/officialSidebar.ts#L323-L342)

扩展标签有独立注销回退路径。

<details>
<summary>查看原文（20行）</summary>

```text
  let typeDisposer: (() => void) | null = null
  try {
    // extension 档（默认且最高）：与官方内置类型同 kind 时接管，卸载后官方恢复
    typeDisposer = tabs.register({
      id: OFFICIAL_TAB_ID,
      kind: OFFICIAL_TAB_KIND,
      priority: 'extension',
      title: () => titleOf(),
      guide: [{ order: 20, title: guide.title, description: guide.description }],
    })
  } catch (error) {
    log.warn('官方侧边栏 Tab 类型注册失败（' + String(error) + '），回退旧形态')
    return null
  }
  setEnsureSideEditor(open)
  const bodyDisposer = registerBodySlot(slots, OFFICIAL_TAB_ID, renderTab)
  return () => {
    if (typeof typeDisposer === 'function') typeDisposer()
    if (typeof bodyDisposer === 'function') bodyDisposer()
    setEnsureSideEditor(null)
```

</details>

**依据 2 · 源码核查**：[src/paths.ts:217-226](https://github.com/Lenonss/DSH_VsCodeMode/blob/c453e66b9c348124bc1fa3bbf203539c750fc38e/src/paths.ts#L217-L226)

工作区归档按路径哈希保存于 DSH home。

<details>
<summary>查看原文（10行）</summary>

```text
/**
 * 每工作区归档数据库（用户数据，不受缓存清理预算约束）。
 * @author ddj 2026年09月30号
 * @param cwd 工作区绝对路径
 * @param home DSH home
 * @returns 归档数据库绝对路径
 */
export function archiveDbFile(cwd: string, home = dshHome()): string {
  return join(home, PLUGIN_ID, 'data', 'archive', hashOf(cwd) + '.sqlite')
}
```

</details>

**依据 3 · 源码核查**：[src/reviewUndo.ts:60-77](https://github.com/Lenonss/DSH_VsCodeMode/blob/c453e66b9c348124bc1fa3bbf203539c750fc38e/src/reviewUndo.ts#L60-L77)

写后核对与退出条件可绑定实际文件。

<details>
<summary>查看原文（18行）</summary>

```text
  // Build the expected disk version by removing only previously rejected blocks.
  const rejected = new Set(detail.blocks.filter((block) => block.decision === 'rejected').map((block) => block.id))
  const expected = reverseBlocks(texts.after, segments, rejected)
  if (rawReviewFile(Buffer.from(expected)).hash !== current.hash) throw new Error('当前文件已被后续编辑，版本与回滚证据冲突，未修改文件')
  const undo = new Set([...rejected, ...selected.map((block) => block.id)])
  const next = reverseBlocks(texts.after, segments, undo)
  const journal = { before: current.hash, after: rawReviewFile(Buffer.from(next)).hash }
  const latest = reviewDetail(cwd, request.id)
  if (!latest?.item.current || latest.item.revision !== request.revision || latest.item.decision !== 'pending') {
    throw new Error('审查版本在回滚校验期间变化，未修改文件')
  }
  db.prepare("INSERT INTO review_ops VALUES(?,?,'prepared',NULL,?) ON CONFLICT(operation_id) DO NOTHING")
    .run(request.operationId, encoded, JSON.stringify(journal))
  // Provider checks the exact observation inside its atomic mutation critical section.
  await fs.writeText(target, next, { kind: 'replaceIfVersion', version: info.version }, undefined, policyOf(ctx, session))
  const written = rawReviewFile(await fs.readBytes(target, undefined, 8 * 1024 * 1024))
  if (written.hash !== journal.after) throw new Error('Undo 写后内容不确定，请保留原操作重试核对')
  return finishUndo(cwd, request)
```

</details>

#### 缺口

- 安装用时、资源占用与清理范围未测
  **影响**：无法判断高频使用的净成本
  **进一步探讨**：测同工作区对照任务时间和 DSH home 增量，退出后核对数据留存

<a id="research-q06"></a>

<a id="detail-section-16"></a>

### Q06 · 统一展示阶段证据能否减少把部分成功当成已结案？

**研究主题**：新假设与验证

#### 完整回答

由 Undo 可出现 prepared 与已写未确认、材料流程已落盘仍需投递，提出一个待验证界面：在只读详情统一展示阶段、当前凭证以及需用户核对的下一步。现有日志和客户端结果可作基线，新增部分是将写入结果与可读回的独立确认在同一位置说明。可用少量无敏感文本和虚拟附件对照两种界面，通过外部文件哈希和对话记录判断使用者是否正确停止或续送。若误写次数、重复投递或恢复时间没有下降，或误把本地保存包装成端到端确认，即推翻方案。

#### 证据与依据

**依据 1 · 源码核查**：[src/reviewUndo.ts:40-51](https://github.com/Lenonss/DSH_VsCodeMode/blob/c453e66b9c348124bc1fa3bbf203539c750fc38e/src/reviewUndo.ts#L40-L51)

已准备操作存在写前、写后与不确定第三态。

<details>
<summary>查看原文（12行）</summary>

```text
  const bytes = await fs.readBytes(target, undefined, 8 * 1024 * 1024)
  const current = rawReviewFile(bytes)
  const observed = await fs.stat(target)
  if (observed?.version !== info.version) throw new Error('文件在回滚读取期间变化，未修改文件')
  if (prior) {
    const journal = JSON.parse(prior.evidence) as UndoJournal
    if (current.hash === journal.after) return finishUndo(cwd, request)
    if (current.hash !== journal.before) throw new Error('上次 Undo 状态不确定：磁盘既非写前也非写后，禁止重复执行')
  }
  const unresolved = db.prepare("SELECT operation_id FROM review_ops WHERE state='prepared' AND json_extract(request,'$.id')=? AND operation_id<>?")
    .get(request.id, request.operationId)
  if (unresolved) throw new Error('存在未核对的 Undo，请使用原操作重试，不能创建另一项写入')
```

</details>

**依据 2 · 源码核查**：[src/client/uiIntakeBridge.ts:589-609](https://github.com/Lenonss/DSH_VsCodeMode/blob/c453e66b9c348124bc1fa3bbf203539c750fc38e/src/client/uiIntakeBridge.ts#L589-L609)

材料记录存在已写但仍待会话投递的中间阶段。

<details>
<summary>查看原文（21行）</summary>

```text
  /** saved：本机材料服务已落盘，只负责把清单发给当前会话（不重复保存）。 */
  async function saved(message: IntakePageMessage, frame: HTMLIFrameElement): Promise<void> {
    const granted = await grantOf(ctx, grants, message, frame, true)
    if (!granted.ok) {
      postError(frame, 'send', granted.message, { saved: true })
      return
    }
    const grant = granted.grant
    const submissionId = typeof message.submissionId === 'string' ? message.submissionId : ''
    if (!/^[A-Za-z0-9][A-Za-z0-9_-]{7,63}$/u.test(submissionId)) {
      postError(frame, 'send', '提交编号无效，请刷新页面后重试', { saved: true })
      return
    }
    const last = await latestOf(grant)
    if (!last || last.submissionId !== submissionId) {
      postError(frame, 'send', '没有找到这次材料提交，请重新提交', { saved: true })
      return
    }
    if (last.sentAt && last.sentConfirmed) {
      rememberAccepted(grant.token, submissionId)
      postTo(frame, { type: 'result', ok: true, stage: 'accepted', submissionId, ...(last.manifestPath ? { manifestPath: last.manifestPath } : {}) })
```

</details>

#### 缺口

- 没有原型和同任务对照
  **影响**：创新推演只保留待验证机制
  **进一步探讨**：用文件嫁接冲突和模拟断线收集是否正确停止及时间数据

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)
