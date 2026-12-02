# dsh-auto-memory

[返回分类](../../views/categories/RESEARCH-KNOWLEDGE.md) · [返回首页](../../../README.md)

源码版本：[aa2d813](https://github.com/AskTheWay/dsh-auto-memory/tree/aa2d8135eeeac39c32131b946c30f5299336cb4e)

<!-- BEGIN META -->
[![GitHub ★ 141](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=141&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/AskTheWay/dsh-auto-memory) [![npm 30d 18,859](https://img.shields.io/static/v1?label=npm+30d&message=18%2C859&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-auto-memory) [![最新发布 2026-11-20](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-20&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-auto-memory)
<!-- END META -->

> **功能**：用工作区或用户范围的本地 Markdown 给新编码会话提供可追溯的历史提示。

> **亮点**：把索引、主动读取和审计拼成可回查工作流，范围可在第一轮前确定；源码可追到具体提示文本何时定格，见 [Q01](#research-q01)。

> **主要限制**：会话快照可能继续使用曾读取的内容，索引变更不保证当前会话立即更新。关闭固化与关闭记忆是不同动作，见 [Q01](#research-q01)、[Q03](#research-q03)。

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
  - [Q01 · 同一项目跨编码会话怎样复用已经核查的约定？](#detail-section-11)
  - [Q02 · 写盘、会话模式和面板分别保护哪些信息？](#detail-section-12)
  - [Q03 · 什么时候自动固化会调用模型？](#detail-section-13)
  - [Q04 · 怎样判断减少重复输入的收益超过错误记忆？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：维护一个反复处理发布或调试的项目，在新会话中找回先前已经核实的操作步骤。

在项目内维护团队说明，并在新会话手动贴入一条相关约定及其证据。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 | 
 | --- | --- | --- | 
 | 索引与查找 | 新会话定位项目事实 | 快照定格后新写入不更新该段 | 
 | 范围 | 工作区、默认范围或关闭 | 第一轮之前选择 | 
 | 可选固化 | 提取会话中的候选 | 须独立授权模型处理 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 | 
 | --- | --- | --- | --- | 
 | 匹配 DSH tools、systemPrompt 和 Node | 启动 | 挂载工具与注入 | 功能加载失败 | 
 | 本地记忆目录 | 持久化 | 存项目或用户条目 | 写入和读取失效 | 
 | 宿主 connection | Web 面板 | 注册设置和记忆路由 | 仍可有宿主工具，面板不存在 | 
 | 可用 LLM 路由 | 仅自动固化 | 处理会话片段 | 生成不能完成 | 

#### 启动步骤

 | 步骤 | 执行者与动作 | 成功判据或失败处理 | 
 | --- | --- | --- | 
 | 准备 | 用独立测试记忆目录和一条无敏感项目约定 | 第一轮前选工作区模式 | 
 | 读取 | 新会话要求核对记录中的一个事实 | 看到预期来源并核对正文 | 
 | 停用 | 另起关闭记忆的会话并检查工具及提示 | 旧记录在磁盘上的保留另外判断 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 | 
 | --- | --- | --- | --- | 
 | 首次 | 独立可写目录和匹配宿主 | 核清范围、模式及是否开固化 | 版本或认证待检查 | 
 | 持续 | Markdown、审计和模型上下文 | 复核候选与旧记录 | 模型和维护成本未量化 | 
 | 退出 | 独立项目说明保留 | 新会话确认关闭并按需要管理本地文件 | 不会撤销模型已收内容 | 

#### 效果

 | 效果项 | 当前证据支持 | 尚不能确定 | 
 | --- | --- | --- | 
 | 工作区约定 | 宿主提示快照与主动读 | 是否提升后续会话正确率 | 
 | 会话范围 | 关闭与工作区限制 | 真实部署的路由授权 | 
 | 固化 | 可选宿主模型生成 | 外发保留与质量 |

> **思考**：会话快照可能继续使用曾读取的内容，索引变更不保证当前会话立即更新。关闭固化与关闭记忆是不同动作，见 [Q01](#research-q01)、[Q03](#research-q03)。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：把索引、主动读取和审计拼成可回查工作流，范围可在第一轮前确定；源码可追到具体提示文本何时定格，见 [Q01](#research-q01)。

明确记录与上下文快照的边界。索引预览、正文命中和固化属于不同运行链。

<a id="detail-section-5"></a>

### 1.4 主要限制

会话快照可能继续使用曾读取的内容，索引变更不保证当前会话立即更新。关闭固化与关闭记忆是不同动作，见 [Q01](#research-q01)、[Q03](#research-q03)。

<a id="detail-section-6"></a>

### 1.5 使用建议

有重复工作区任务的维护者先在独立目录、关自动固化，用工作区模式测试一条可核对约定。新会话核对是否正确召回与读到所需正文。若拉入其他项目内容、需立即撤回旧提示或不清楚宿主权限，则切回人工项目说明，见 [Q04](#research-q04)。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

已核查宿主注入、写入、权限依赖与固化分界。实际宿主权限和召回收益待验证。

- 已检查：作者 README、包清单、源码路径 cordis.patch.yml、package.json、src/audit.ts、src/consolidate.ts、src/index.ts、src/memory-api.ts、src/session-memory.ts、src/store.ts、src/tools.ts 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：读旧正式稿、固定仓库两版差异、根挂载、索引快照、会话模式、写入、Web 设置、可选固化。
- 下一步：在真实授权宿主核对模式、模型请求、面板权限和回退。

**分析版本**

- **仓库**：[AskTheWay/dsh-auto-memory](https://github.com/AskTheWay/dsh-auto-memory)
- **版本号**：1.12.0（[固定提交 aa2d813](https://github.com/AskTheWay/dsh-auto-memory/tree/aa2d8135eeeac39c32131b946c30f5299336cb4e)）
- **版本日期**：2026-11-30（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

用事先标注的两条项目约定和一条反例，比较手工提示与自动索引在召回、误用和提示体积上的差异，见 [Q04](#research-q04)。

在真实授权宿主核对模式、模型请求、面板权限和回退。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 14 | 2130 | — | — | 26098 |
| .ts | source | 31 | 8131 | 6477 | 1301 | — |
| .mjs | source | 8 | 1086 | 980 | 40 | — |
| .ts | test | 28 | 4363 | 3811 | 333 | — |
| .tsx | source | 12 | 1938 | 1785 | 10 | — |

</details>

**活跃度**

[![Issue 未关闭 8](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=8&color=737b86&logo=github)](https://github.com/AskTheWay/dsh-auto-memory/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 3](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=3&color=737b86&logo=github)](https://github.com/AskTheWay/dsh-auto-memory/issues?q=is%3Aissue+created%3A2026-11-02T03%3A14%3A18.784Z..2026-12-02T03%3A14%3A18.784Z) [![近30天关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/AskTheWay/dsh-auto-memory/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-02T03%3A14%3A18.784Z..2026-12-02T03%3A14%3A18.784Z)



统计日期：2026-12-02。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：项目维护者能否在下次会话复用可核查的操作约定，并控制什么时候带入其他记忆？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 同一项目跨编码会话怎样复用已经核查的约定？

**研究主题**：场景与需求、贡献与相对优势、功能与机制

#### 完整回答

在项目根为一条经核实的约定建立测试记录，新工作区会话先得到索引再请求相关正文。宿主在系统提示文本回调按当前会话 ID、cwd 及模式调用审计注入。新版会以首条用户文本关联查询，得到非空注入后把结果定格，同模式后续回调直接读取缓存。增加、删除、跨天和索引重建都不会自动刷新已经定格的段；下一轮新会话可观察修改。旧报告的逐步动态注入因此需缩窄。

#### 证据与依据

**依据 1 · 源码核查**：[src/index.ts:138-155](https://github.com/AskTheWay/dsh-auto-memory/blob/aa2d8135eeeac39c32131b946c30f5299336cb4e/src/index.ts#L138-L155)

运行时系统提示接线。

<details>
<summary>查看原文（18行）</summary>

```text
  // 0.9.0:注入经 registerInjectionAudit 包装——注入集合(按会话)变化时追加
  // audit.jsonl(注入审计 #11);返回值即注入文本,审计纯副作用绝不影响注入。
  // 1.3.0(#18):固化 handle 的 getQueryText 传入——注入侧冻结会话词集,
  // 超预算时按相关性截断(词集由 audit 层冻结,KV-safe)
  // 1.4.0 修复(审查 major):传 live 而非冻结 config——设置中心改 maxBytes
  // 后注入预算立即生效(此前传 config 导致设置永不作用于注入路径,重启也不恢复)
  const audit = registerInjectionAudit(store, live, rootDir, consolidation.getQueryText)
  ctx.effect(function* () {
    yield async () => { await audit.flush() }
  }, 'dsh-auto-memory audit drain')
  ctx.systemPrompt.section({
    name: MEMORY_SECTION,
    order: 4000,
    text: context => {
      const session = context.agent?.session
      return audit.text(session?.header.cwd, session?.id, sessionMode(session))
    },
  })
```

</details>

**依据 2 · 源码核查**：[src/audit.ts:407-439](https://github.com/AskTheWay/dsh-auto-memory/blob/aa2d8135eeeac39c32131b946c30f5299336cb4e/src/audit.ts#L407-L439)

定格判据及返回已有快照。

<details>
<summary>查看原文（33行）</summary>

```text
): { text: (cwd: string | undefined, sessionId: string | undefined, mode?: SessionMemoryMode) => string; cleanup: (sessionId: string) => void; flush: () => Promise<void> } {
  /** sessionId → 最近注入集合签名(含截断名单与 cwd——换工作区重算)。 */
  const lastSignature = new Map<string, string>()
  /** sessionId → 定格的会话注入快照文本(1.9.0;定格后直返,不再求值)。 */
  const sessionSnapshot = new Map<string, { mode: SessionMemoryMode; text: string }>()
  return {
    text: (cwd, sessionId, mode = 'default') => {
    if (mode === 'off') return ''
    // 快照已定格:会话内绝对稳定——写入/跨天/索引重建都不改本会话注入
    // (审计签名天然恒定,不再追加;0.2.x 下零追加 system message)
    const snap = sessionId !== undefined ? sessionSnapshot.get(sessionId) : undefined
    if (snap?.mode === mode) return snap.text
    // 首条 USER 可得(词集源):一次性选择 + 定格快照
    let query = sessionId !== undefined && getQueryText !== undefined ? getQueryText(sessionId) : undefined
    if (query !== undefined && query.trim().length === 0) query = undefined
    const detail = renderMemoryIndexDetail(store, mode === 'workspace' ? { ...config, enableUserScope: false } : config, cwd, query)
    if (detail.text.length === 0 || sessionId === undefined || cwd === undefined) {
      // 注入转空(会话中途 delete_all/删光):不记空事件,但必须复位该会话
      // 签名——否则空档后同名集合回归会被残留签名吞掉,真实再注入漏记(审查实测)。
      if (sessionId !== undefined && detail.text.length === 0) lastSignature.delete(sessionId)
      return detail.text
    }
    if (query !== undefined) {
      // 快照定格纪律(1.9.0):只要首 USER 已知就定格——预算内全量也定格
      // (字节与动态求值相同,但把「会话内不变」从输出稳定升级为显式快照,
      // 后续写入/跨天不再进入本会话注入)。空文本不定格(空库首写入场景
      // 留给下一次组装)。
      sessionSnapshot.set(sessionId, { mode, text: detail.text })
    }
    const frozen = query !== undefined
    const signature = JSON.stringify([cwd, config.maxBytes, frozen, detail.items])
    if (lastSignature.get(sessionId) === signature) return detail.text
    lastSignature.set(sessionId, signature)
```

</details>

**依据 3 · 源码核查**：[src/tools.ts:249-265](https://github.com/AskTheWay/dsh-auto-memory/blob/aa2d8135eeeac39c32131b946c30f5299336cb4e/src/tools.ts#L249-L265)

独立正文读取入口。

<details>
<summary>查看原文（17行）</summary>

```text
    name: 'memory_read',
    description: 'Read one persistent memory by name (full body, with one level of [[name]] cross-links resolved). '
      + 'Includes saved source evidence when available. Search the injected memory index for the name first.',
    parameters: {
      name: { type: 'string', required: true, description: 'Memory name from the index (kebab-case)' },
      scope: { type: 'string', enum: ['project', 'user', 'cross_project', 'worktree'], description: 'Default searches user then project. Use cross_project together with project to read an example from another workspace, or worktree for the linked worktree.' },
      project: { type: 'string', description: 'With scope cross_project, specify the result’s source project ID, or an exact workspace path or unique project name.' },
      includeSourceContext: { type: 'boolean', description: 'Look up a brief window around the saved quote in its source session within the current workspace' },
      includeHistory: { type: 'boolean', description: 'Show saved versions in the same scope and any broken or conflicting version links. Use this to compare versions or find what replaced a historical record.' },
      at: { type: 'string', description: 'Read the version effective at this past timestamp, such as 2026-11-23T14:30:00+08:00. Requires effective times confirmed in the Memory Library.' },
    },
    output: {
      schema: {
        type: 'object',
        additionalProperties: false,
        properties: {
          name: { type: 'string', required: true },
```

</details>

#### 缺口

- 首条意图偏离后续任务时的召回效果未知
  **影响**：容易沿用过时的约定
  **进一步探讨**：分别在旧会话与新会话读回一次

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 写盘、会话模式和面板分别保护哪些信息？

**研究主题**：缺陷与关键质疑、工程质量与复用

#### 完整回答

模型工具会检查 off 和工作区范围；工作区限制用户层，默认模式还取决于 enableUserScope。会话模式在第一轮之后锁定，子会话可继承，异常继承路径保守退回 off。写入工具检查范围后直接持久化，函数内未见逐条用户确认；磁盘采用锁、受限权限与原子写，但启发式敏感内容处理和指令识别不能保证数据安全。Web 服务由宿主 connection 提供才注册。固定 memory-api.ts 两版都含一个 NUL，本轮只核对该文件的可读设置路段；字段白名单不是宿主身份及账户授权的证明。

#### 证据与依据

**依据 1 · 源码核查**：[src/session-memory.ts:27-59](https://github.com/AskTheWay/dsh-auto-memory/blob/aa2d8135eeeac39c32131b946c30f5299336cb4e/src/session-memory.ts#L27-L59)

模式锁定及继承。

<details>
<summary>查看原文（33行）</summary>

```text
  mode(session?: Session): SessionMemoryMode {
    if (session === undefined) return 'default'
    const own = this.load(session)
    return own ?? (isChild(session) ? this.resolve(session, new Set()) : 'default')
  }

  editable(session: Session, running = false): boolean {
    return !running && !isChild(session) && !session.header.isSeeded && !this.started.has(session)
      && session.requestHeader?.() === undefined && (session.surface?.nodes.length ?? session.seq) === 0
  }

  markStarted(session: Session): void {
    this.started.add(session)
  }

  set(session: Session, mode: SessionMemoryMode, running = false): void {
    if (!this.editable(session, running)) throw new Error('Session memory mode is locked after the first turn.')
    this.save(session, mode)
  }

  bindChild(session: Session): void {
    if (isChild(session) && this.load(session) === null) this.save(session, this.mode(session))
  }

  private resolve(session: Session, seen: Set<SessionId>): SessionMemoryMode {
    const own = this.load(session)
    if (own !== null) return own
    if (!isChild(session)) return 'default'
    const parentId = session.header.parentSession
    seen.add(session.id)
    if (parentId === undefined || seen.has(parentId)) return 'off'
    const parent = this.findSession(parentId)
    return parent === undefined ? this.read(parentId) ?? 'off' : this.resolve(parent, seen)
```

</details>

**依据 2 · 源码核查**：[src/tools.ts:91-107](https://github.com/AskTheWay/dsh-auto-memory/blob/aa2d8135eeeac39c32131b946c30f5299336cb4e/src/tools.ts#L91-L107)

模型工具范围与注册可用性。

<details>
<summary>查看原文（17行）</summary>

```text
  const access = (session: Session | undefined) => {
    const mode = options.sessionMode?.(session) ?? 'default'
    if (mode === 'off') throw new Error('Persistent memory is disabled for this session.')
    const user = mode === 'default' && config.enableUserScope
    const scopes = (scope?: MemoryScope): readonly MemoryScope[] => {
      if (scope === undefined) return user ? ['user', 'project'] : ['project']
      if (scope === 'user' && !user) throw new Error(mode === 'workspace'
        ? 'Only this workspace’s memory is available in this session.'
        : "user scope is disabled by configuration (enableUserScope: false); use 'project'")
      return [scope]
    }
    return { user, scopes }
  }
  const register = (definition: Parameters<typeof ctx.tools.register>[0]): void => {
    ctx.tools.register(definition, options.sessionMode === undefined ? undefined : {
      when: ({ agent }) => options.sessionMode?.(agent.session) !== 'off',
    })
```

</details>

**依据 3 · 源码核查**：[src/tools.ts:189-226](https://github.com/AskTheWay/dsh-auto-memory/blob/aa2d8135eeeac39c32131b946c30f5299336cb4e/src/tools.ts#L189-L226)

范围后直接调用 store.write。

<details>
<summary>查看原文（38行）</summary>

```text
      if (explicit !== undefined) policy.scopes(explicit)
      const existing = await store.findIn(name, policy.scopes(), cwd)
      const scope = explicit ?? existing?.scope ?? 'project'
      if (args.body.length > 2000 && (args.procedure === true || (existing?.scope === scope && existing.procedure === true))) {
        throw new Error('A procedure must fit in 2,000 characters, including its source and verification sections.')
      }
      // 密钥透明告警(1.6.0):脱敏一直在 store 单点发生(静默),这里给写入方
      // 一句明确回执——模型知道自己刚试图存密钥,下次学会不存。
      // title 也过 store 脱敏但不在 body/description 主战场——一并计数防漏报(审查修复)
      const secretHits = detectSecrets(`${args.description}\n${args.body}\n${args.title ?? ''}`)
      // 有效期(1.6.0):天数 → epoch;0 = 清除哨兵;越界(负数/超上限)按未传
      // 处理(继承/永久)——与固化层 sanitize 同口径,防"出生即过期"的不可见记忆(审查修复)
      const days = args.validUntilDays
      const validUntil = days === undefined
        ? undefined
        : days === 0
          ? 0
          : Number.isSafeInteger(days) && days >= 1 && days <= 3650
            ? Date.now() + days * 86_400_000
            : undefined
      const saved = await store.write({
        name,
        title: args.title !== undefined && args.title.trim().length > 0 ? args.title.trim().slice(0, 80) : undefined,
        ...(args.pinned !== undefined ? { pinned: args.pinned } : {}),
        ...(args.disabled !== undefined ? { disabled: args.disabled } : {}),
        ...(validUntil !== undefined ? { validUntil } : {}),
        // keywords(1.7.0):逗号分隔(含顿号) → 清洗;清洗后为空 = 不写键(继承)
        // ——审查 major 修复:空数组是清除哨兵,清洗副作用不得意外触发
        ...(args.keywords !== undefined && args.keywords.trim().length > 0
          ? (() => { const kw = args.keywords.split(/[,，、]/)
            .map(k => k.trim()).filter(k => k.length > 0 && k.length <= 24).slice(0, 5)
            return kw.length > 0 ? { keywords: kw } : {} })()
          : {}),
        description: args.description.trim().slice(0, 160),
        type: args.type,
        body: args.body.slice(0, 2000),
        ...(args.procedure === true ? { procedure: true } : {}),
      }, scope, cwd)
```

</details>

**依据 4 · 源码核查**：[src/store.ts:812-830](https://github.com/AskTheWay/dsh-auto-memory/blob/aa2d8135eeeac39c32131b946c30f5299336cb4e/src/store.ts#L812-L830)

指令启发式与候选降级。

<details>
<summary>查看原文（19行）</summary>

```text
      // "status === 'candidate' 且内容变化"的固化形态。
      if (existing?.status === 'superseded' && record.status === 'candidate' && contentChanged) return
      let status = record.status ?? existing?.status
      if (record.status === undefined && contentChanged) {
        if (existing?.status === 'verified' || existing?.status === 'candidate') status = 'candidate'
      }
      const suspicious = (record.status === undefined || procedure) && (detectDirectivePattern(body) || detectDirectivePattern(description))
      if (suspicious && (!procedure || status !== 'superseded')) status = 'disputed'
      if (procedure) {
        if (record.type !== 'feedback' || ((procedureChanged || record.status === 'verified') && parseProcedure(body) === undefined)) {
          throw new Error('A procedure must be feedback with non-empty Preconditions, Steps, Verification and Source sections.')
        }
        if (record.status === 'verified' && (procedureChanged || suspicious
          || (existing?.status !== 'candidate' && existing?.status !== 'verified'))) {
          throw new Error('The procedure must be reviewed as saved. Reload it before verifying.')
        }
        if (status === undefined || (procedureChanged && status === 'verified')) status = 'candidate'
      }
      // evidence.quote 是自由文本(固化模型提供),与 description/body 同过
```

</details>

**依据 5 · 源码核查**：[src/store.ts:903-909](https://github.com/AskTheWay/dsh-auto-memory/blob/aa2d8135eeeac39c32131b946c30f5299336cb4e/src/store.ts#L903-L909)

实际原子写。

```text
      await writeFileAtomic(file, serializeMemory(next), { mode: 0o600, dirMode: 0o700 })
      await this.rebuildIndex(scope, cwd)
    })
    // onlyIfAbsent 命中(锁内提前 return)时 written 未赋值 → null 表示未写入
    return written ?? null
  }

```

**依据 6 · 源码核查**：[src/index.ts:90-98](https://github.com/AskTheWay/dsh-auto-memory/blob/aa2d8135eeeac39c32131b946c30f5299336cb4e/src/index.ts#L90-L98)

等待宿主 connection 服务。

```text
  const consolidation = registerConsolidation(ctx, store, live, run => appendAudit(rootDir, run), sessionMode)

  // P2-2:Web 面板 API(宿主半路由)。connection 服务由 web-app 组合提供,
  // 加载顺序晚于本插件——用 inject 回调等待服务就绪再注册(非 web 组合永不回调)。
  // 回调使用框架给的 fiber ctx 注册,依赖消失时路由 effect 随作用域自动回收。
  // 1.4.0:传 live 对象——预算/淘汰参数在设置变更后立即反映到面板
  ctx.inject(['connection'], fiberCtx => {
    registerMemoryApi(fiberCtx, store, rootDir, live as unknown as Parameters<typeof registerMemoryApi>[3], profileDefaults as unknown as Record<string, unknown>, modes, worktrees)
  })
```

**依据 7 · 源码核查**：[src/memory-api.ts:350-391](https://github.com/AskTheWay/dsh-auto-memory/blob/aa2d8135eeeac39c32131b946c30f5299336cb4e/src/memory-api.ts#L350-L391)

设置读写和字段限制。

<details>
<summary>查看原文（42行）</summary>

```text
  connection.fetch.register({
    path: `${BASE}/config.get`, methods: ['GET'], requestBody: 'buffered',
    fetch: async () => {
      // 设置中心:当前生效值 + 每字段来源(profile 声明 vs 用户覆盖)。
      // 1.4.0 修复(审查 minor):以磁盘为单一真值源当场重算——启动窗口
      // (index.ts 的异步 loadSettings 未完成)、跨进程写、手改 settings.json
      // 三种分叉下,effective 与 sources 不再各说各话;GET 即收敛点(顺带
      // 同步 live,外部变更也能被拉进来)
      const overrides = await loadSettings(rootDir)
      applyOverridesToLive(overrides)
      const effective: Record<string, number | boolean> = {}
      const sources: Record<string, string> = {}
      for (const field of Object.keys(SETTABLE_FIELDS)) {
        effective[field] = (config as Record<string, unknown>)[field] as number | boolean
        sources[field] = Object.prototype.hasOwnProperty.call(overrides, field) ? 'override' : 'profile'
      }
      return json({ effective, overrides, sources })
    },
  })

  connection.fetch.register({
    path: `${BASE}/config.set`, methods: ['POST'], requestBody: 'buffered',
    fetch: async (request) => {
      try {
        const patch = (await request.json()) as Record<string, unknown>
        if (patch === null || typeof patch !== 'object' || Array.isArray(patch)) {
          return json({ error: 'body must be an object' }, 400)
        }
        // 越权字段(memoryDir / 未知键)直接 400——设置面只管白名单
        const unknown = Object.keys(patch).filter(k => !Object.prototype.hasOwnProperty.call(SETTABLE_FIELDS, k))
        if (unknown.length > 0) return json({ error: `unknown fields: ${unknown.join(', ')}` }, 400)
        // 值为 null = 显式重置该字段(删覆盖,回 profile 默认);其余值
        // 由 applySettings 白名单+范围校验
        const merged = await applySettings(rootDir, patch)
        // 原地应用到 live 配置:注入/固化/工具侧下一个请求即生效;
        // 重置字段 merged 里已无该键 → 回 profile 默认(profileDefaults)
        applyOverridesToLive(merged)
        return json({ ok: true, overrides: merged })
      } catch (error) {
        return json({ error: String(error) }, 400)
      }
    },
```

</details>

#### 缺口

- 真实账户权限与模式跨会话隔离未验证
  **影响**：工具粒度与路由可见性需具体部署确认
  **进一步探讨**：在授权隔离宿主核对 HTTP 权限及模式

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 什么时候自动固化会调用模型？

**研究主题**：依赖、兼容与流程、效果与总成本、缺陷与关键质疑

#### 完整回答

autoSummarize 默认关闭。开启时宿主在 agent 销毁读取捕获，off 不继续，子会话不直接固化。运行请求将已捕获文本和现有记忆名称组成提示，发送给当前 Provider 和模型；宿主的保留政策需独立核对。输出有中止、截断和失败路径，出现这些状态不能当成已固化。工作区模式约束插件能用的记忆库，账户隔离仍取决于实际宿主。该模式也与停用额外模型请求分别控制。仅确认本地记忆文件为 Markdown 时，还需核对会话片段的模型传输。

#### 证据与依据

**依据 1 · 源码核查**：[src/index.ts:52-61](https://github.com/AskTheWay/dsh-auto-memory/blob/aa2d8135eeeac39c32131b946c30f5299336cb4e/src/index.ts#L52-L61)

autoSummarize 默认 false。

<details>
<summary>查看原文（10行）</summary>

```text
export const Config: z<Config> = z.object({
  maxBytes: z.number().default(DEFAULT_MAX_BYTES),
  memoryDir: z.string(),
  enableUserScope: z.boolean().default(true),
  autoSummarize: z.boolean().default(false),
  autoSummarizeMaxMemories: z.number().default(5),
  autoSummarizeMaxTokens: z.number().default(2048),
  minImportance: z.number().default(4),
  staleAfterDays: z.number().default(0),
})
```

</details>

**依据 2 · 源码核查**：[src/consolidate.ts:419-445](https://github.com/AskTheWay/dsh-auto-memory/blob/aa2d8135eeeac39c32131b946c30f5299336cb4e/src/consolidate.ts#L419-L445)

执行门槛、off 和子会话。

<details>
<summary>查看原文（27行）</summary>

```text
  ctx.on('agent/disposed', ({ agent }) => {
    const cap = captures.get(agent.session.id)
    if (cap === undefined) return
    const mode = sessionMode?.(agent.session) ?? 'default'
    if (mode === 'off') { captures.delete(agent.session.id); return }
    // 固化关:autoSummarize 分支整体跳过,但缓冲保留到 session/disposed
    // (#18 词集源生命周期与固化解耦,不能在此取走)
    if (!options.autoSummarize) return
    // 无论是否固化都取走缓冲:subagent 的捕获也会在此清理,否则常驻进程
    // 的 captures Map 随子代理会话无界增长(审查 major 修复)
    captures.delete(agent.session.id)
    // 过滤 subagent:固化只针对根会话(child 的内容会在父会话流中体现)
    const depth = Math.max(agent.session.header.delegationDepth ?? 0, agent.options.subagentDepth ?? 0)
    if (depth > 0) {
      // 污染传播(1.8.0 审查 minor 修复):subagent/agent-team 委派的外部检索
      // 落在子会话(tool/call 事件不镜像父),不传播则父会话固化其转述的
      // 外部结论时无警示无封顶——恰是该特性要抓的核心场景
      if (cap.polluted === true) {
        const parentId = agent.session.header.parentSession
        if (parentId !== undefined && parentId !== agent.session.id) {
          const parent = captures.get(parentId) ?? { cwd: undefined, lines: [] }
          parent.polluted = true
          captures.set(parentId, parent)
        }
      }
      return
    }
```

</details>

**依据 3 · 源码核查**：[src/consolidate.ts:470-498](https://github.com/AskTheWay/dsh-auto-memory/blob/aa2d8135eeeac39c32131b946c30f5299336cb4e/src/consolidate.ts#L470-L498)

模型输入和生成失败分支。

<details>
<summary>查看原文（29行）</summary>

```text
        const pollutionNote = pollutionNoteFor(cap.polluted)
        const prompt = buildConsolidationPrompt(
          existing.map(r => r.name),
          pollutionNote + cap.lines.join('\n\n'),
          options.autoSummarizeMaxMemories,
          digest,
        )
        const assembler = new BlockAssembler()
        const request: GenerateOptions = {
          provider,
          model,
          messages: [createUserMessage({
            content: [{ type: 'text', text: prompt }],
            source: { kind: 'dsh-auto-memory' },
          })],
          maxTokens: options.autoSummarizeMaxTokens,
          sessionId: agent.session.id,
          signal: abort.signal,
        }
        for await (const chunk of llm.stream(request)) assembler.push(chunk)
        // finish 是 getter 属性(非方法);失败/中止以终止分片形式返回,不是异常
        const finish = assembler.finish
        if (finish.kind === 'error') {
          ctx.logger.warn('[dsh-auto-memory] consolidation llm failed')
          return
        }
        if (finish.kind === 'aborted') { outcome = 'aborted'; return }
        if (finish.kind === 'max-tokens') {
          outcome = 'truncated'
```

</details>

#### 缺口

- 实际提供商留存或发出后取消效果未知
  **影响**：不适合用真实机密验证
  **进一步探讨**：关固化后用玩具文本核对模型流量

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 怎样判断减少重复输入的收益超过错误记忆？

**研究主题**：新假设与验证、采用判断

#### 完整回答

先用无敏感项目的独立记忆目录。工作区模式在初轮前选定、保持自动固化关闭。新会话用同一发布任务比较手工贴约定与自动记忆，检查是否会读对应正文、是否引用错误条目、上下文增量和人工修复量。项目已附召回排序、证据和复用脚本，其存在可给实验定位，当前研究未执行，也没有认证宿主版本下的经验数据。若不易确认范围，退出到人工项目说明。

#### 证据与依据

**依据 1 · 源码核查**：[package.json:23-29](https://github.com/AskTheWay/dsh-auto-memory/blob/aa2d8135eeeac39c32131b946c30f5299336cb4e/package.json#L23-L29)

仓库召回与模型评估脚本声明。

```text
  "scripts": {
    "build": "tsdown",
    "test": "vitest run",
    "eval:budget": "vitest run --reporter=dot evals/regression/index-budget.spec.ts evals/regression/injection-snr.spec.ts",
    "eval:recall": "node evals/runners/recall-ranking.mjs && node evals/runners/evidence-recall.mjs && node evals/runners/procedure-reuse.mjs",
    "eval:model": "node evals/runners/model-smoke.mjs",
    "prepare": "tsdown"
```

**依据 2 · 源码核查**：[src/session-memory.ts:27-45](https://github.com/AskTheWay/dsh-auto-memory/blob/aa2d8135eeeac39c32131b946c30f5299336cb4e/src/session-memory.ts#L27-L45)

在第一轮前选择会话模式。

<details>
<summary>查看原文（19行）</summary>

```text
  mode(session?: Session): SessionMemoryMode {
    if (session === undefined) return 'default'
    const own = this.load(session)
    return own ?? (isChild(session) ? this.resolve(session, new Set()) : 'default')
  }

  editable(session: Session, running = false): boolean {
    return !running && !isChild(session) && !session.header.isSeeded && !this.started.has(session)
      && session.requestHeader?.() === undefined && (session.surface?.nodes.length ?? session.seq) === 0
  }

  markStarted(session: Session): void {
    this.started.add(session)
  }

  set(session: Session, mode: SessionMemoryMode, running = false): void {
    if (!this.editable(session, running)) throw new Error('Session memory mode is locked after the first turn.')
    this.save(session, mode)
  }
```

</details>

**依据 3 · 源码核查**：[src/audit.ts:413-434](https://github.com/AskTheWay/dsh-auto-memory/blob/aa2d8135eeeac39c32131b946c30f5299336cb4e/src/audit.ts#L413-L434)

不能在同定格会话直接推断新写入效果。

<details>
<summary>查看原文（22行）</summary>

```text
    text: (cwd, sessionId, mode = 'default') => {
    if (mode === 'off') return ''
    // 快照已定格:会话内绝对稳定——写入/跨天/索引重建都不改本会话注入
    // (审计签名天然恒定,不再追加;0.2.x 下零追加 system message)
    const snap = sessionId !== undefined ? sessionSnapshot.get(sessionId) : undefined
    if (snap?.mode === mode) return snap.text
    // 首条 USER 可得(词集源):一次性选择 + 定格快照
    let query = sessionId !== undefined && getQueryText !== undefined ? getQueryText(sessionId) : undefined
    if (query !== undefined && query.trim().length === 0) query = undefined
    const detail = renderMemoryIndexDetail(store, mode === 'workspace' ? { ...config, enableUserScope: false } : config, cwd, query)
    if (detail.text.length === 0 || sessionId === undefined || cwd === undefined) {
      // 注入转空(会话中途 delete_all/删光):不记空事件,但必须复位该会话
      // 签名——否则空档后同名集合回归会被残留签名吞掉,真实再注入漏记(审查实测)。
      if (sessionId !== undefined && detail.text.length === 0) lastSignature.delete(sessionId)
      return detail.text
    }
    if (query !== undefined) {
      // 快照定格纪律(1.9.0):只要首 USER 已知就定格——预算内全量也定格
      // (字节与动态求值相同,但把「会话内不变」从输出稳定升级为显式快照,
      // 后续写入/跨天不再进入本会话注入)。空文本不定格(空库首写入场景
      // 留给下一次组装)。
      sessionSnapshot.set(sessionId, { mode, text: detail.text })
```

</details>

#### 缺口

- 真实召回与维护成本无同任务对照
  **影响**：仅支持短期有限试用
  **进一步探讨**：记录预期条目、错用、预算与首轮范围

[返回分类](../../views/categories/RESEARCH-KNOWLEDGE.md) · [返回首页](../../../README.md)
