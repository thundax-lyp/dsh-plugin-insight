# 可塑记忆

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)

源码版本：[a4d0330](https://github.com/KKL08/dsh-plastic-memory/tree/a4d0330af04fdeabff30277666b59d7e8fe18956)

<!-- BEGIN META -->
[![GitHub ★ 34](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=34&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/KKL08/dsh-plastic-memory) [![npm 30d 2,596](https://img.shields.io/static/v1?label=npm+30d&message=2%2C596&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-plastic-memory) [![最新发布 2026-11-21](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-21&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-plastic-memory)
<!-- END META -->

> **功能**：为 DeepSeek Harness 记录、检索与整理跨会话记忆，按工作区带入上下文，并提供查看和恢复机制。

> **亮点**：[Q01](#research-q01) 定位到宿主工具。 [Q02](#research-q02) 核实会话注入与选择边界，[Q03](#research-q03) 展示可查的写入和遗忘状态。

> **主要限制**：[Q02](#research-q02) 的遮盖只处理可识别内容；实际模型出站、工作区隔离和 [Q03](#research-q03) 的其它副本留存须独立核对。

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
  - [Q01 · 与手写项目说明相比，长期记忆轮转覆盖哪些工作？](#detail-section-11)
  - [Q02 · 会话什么时候收到记忆，泄露与陈旧内容怎样处理？](#detail-section-12)
  - [Q03 · 存储、并发、遗忘和维护成本怎样管理？](#detail-section-13)
  - [Q04 · 什么样的接受条件值得低风险试用？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：反复开启新会话维护同一工作区的人，可以低风险样例比较插件记忆与原本手写的项目说明。

项目说明或人工复制规则足以支持小量稳定事实。插件增加受约束的写入、检索和治理，但需要人工解释范围和来源。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

**能力**

| 能力 | 用途 | 条件与边界 |
|---|---|---|
| 记忆读写 | 保存项目事实、检索相关内容 | 作用域及规则可见，敏感资料不宜试用 |
| 会话快照 | 带入已许可有效事实 | 受实际宿主与模型发送条件约束 |
| 删除与恢复 | 管理陈旧或需删除记忆 | 普通与硬删分支不同，副本须另核 |

**流程与依赖**

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失时 |
|---|---|---|---|
| DSH 工具与会话能力 | 核心功能 | 记忆读写与快照 | 对应步骤不能生效 |
| 可用本地记忆根 | 存储必需 | 记忆、侧表和快照 | 无法持久保存 |
| 定时和治理配置 | 后台治理时 | 体检和回查 | 保留手工处理 |

#### 启动步骤

| 步骤 | 动作 | 验收 |
|---|---|---|
| 建样 | 新建虚构事实及独立项目 | 写入范围明确 |
| 对照 | 跨会话并切换项目核对 | 只带入许可事实 |
| 退出 | 验证普通删除和恢复 | 出现越界即停用试验 |

#### 成本

| 阶段 | 现金与资源 | 人工和时间 | 未知项 |
|---|---|---|---
| 首次 | 本地存储与宿主 | 核对目录、权限、作用域 | 配置时长未知 |
| 持续 | 按实际模型、上下文和磁盘计 | 复核陈旧与冲突记录 | 实际成本未知 |
| 恢复 | 快照和本地配置 | 核对删改、备份及其它副本 | 误恢复与资源开销未测 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
|---|---|---|
| 长期记忆带入 | 会话快照筛选、掩盖与补发 | 真实应用正确率和出站边界 |
| 遗忘与追查 | 软删可恢复和部分硬删 | 全部副本与治理收益 |

> **思考**：[Q02](#research-q02) 的遮盖只处理可识别内容；实际模型出站、工作区隔离和 [Q03](#research-q03) 的其它副本留存须独立核对。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01) 定位到宿主工具。 [Q02](#research-q02) 核实会话注入与选择边界，[Q03](#research-q03) 展示可查的写入和遗忘状态。

[Q02](#research-q02) 以会话可见快照决定补发，[Q03](#research-q03) 以已核对状态和作用域控制部分删除。

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q02](#research-q02) 的遮盖只处理可识别内容；实际模型出站、工作区隔离和 [Q03](#research-q03) 的其它副本留存须独立核对。

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q04](#research-q04) 先用虚构项目检查实际写入、会话可见范围和恢复。来源、权限或出站不清时回原项目说明。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

源码确认工具接线、记忆快照和不同删除分支。真实宿主行为、记忆质量与假设效果仍待查。

- 已检查：作者 README、包清单、源码路径 cordis.patch.yml、package.json、src/index.ts、src/snapshot.ts、src/pipeline.ts、src/tools/forget.ts 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：仅核固定源码及清单，未运行插件、宿主、模型和程序测试；不构成隐私或删除完整性审计。
- 下一步：用隔离会话对照筛选、变更、注入和无关项目隔离，随后核对普通恢复和敏感保留边界。

**分析版本**

- **仓库**：[KKL08/dsh-plastic-memory](https://github.com/KKL08/dsh-plastic-memory)
- **版本号**：0.2.0（[固定提交 a4d0330](https://github.com/KKL08/dsh-plastic-memory/tree/a4d0330af04fdeabff30277666b59d7e8fe18956)）
- **版本日期**：2026-11-29（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q04](#research-q04) 的未验证设想是让注入项附来源与过期点，用同任务检查能否减少记忆误用。

用隔离会话对照筛选、变更、注入和无关项目隔离，随后核对普通恢复和敏感保留边界。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 12 | 1942 | — | — | 26794 |
| .tsx | test | 33 | 15726 | 14093 | 230 | — |
| .ts | source | 222 | 53788 | 39624 | 10538 | — |
| .tsx | source | 71 | 18772 | 15901 | 1853 | — |
| .ts | test | 365 | 101815 | 89281 | 4173 | — |
| .cjs | source | 2 | 36 | 26 | 10 | — |
| .md | example | 11 | 201 | — | — | 548 |
| .ts | example | 3 | 1448 | 1339 | 78 | — |

</details>

**活跃度**

[![Issue 未关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/KKL08/dsh-plastic-memory/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=0&color=737b86&logo=github)](https://github.com/KKL08/dsh-plastic-memory/issues?q=is%3Aissue+created%3A2026-10-31T07%3A40%3A10.738Z..2026-11-30T07%3A40%3A10.738Z) [![近30天关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/KKL08/dsh-plastic-memory/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-10-31T07%3A40%3A10.738Z..2026-11-30T07%3A40%3A10.738Z)



统计日期：2026-11-30。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：长期使用 DSH 的维护者能否减少反复介绍项目规则，同时知道何时写入、何时注入模型及如何恢复？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 与手写项目说明相比，长期记忆轮转覆盖哪些工作？

**研究主题**：场景与需求、依赖、兼容与流程、功能与机制

#### 完整回答

频繁跨会话继续同一项目的人可尝试把少量经许可的项目事实归入可查存储，减少重复交代。组合补丁挂载根包并设置主动写入与自定义模板，宿主依赖 tools，实际注册保存、搜索和遗忘。源码有浏览器发布入口，但宿主工具和工作区投影分别装配。与已有的项目说明文件相比，插件增加按工具接收、按来源检索和人工治理的路径，稳定且无需更改的少量说明仍适合手写。验收任务是新会话准确复述已许可项目规则，同时其他项目看不到该条。

#### 证据与依据

**依据 1 · 源码核查**：[cordis.patch.yml:6-11](https://github.com/KKL08/dsh-plastic-memory/blob/a4d0330af04fdeabff30277666b59d7e8fe18956/cordis.patch.yml#L6-L11)

固定根补丁及主动写入配置

```text
- insert:
    - id: plastic-memory
      name: dsh-plastic-memory
      config:
        writeMode: proactive
        template: custom
```

**依据 2 · 源码核查**：[package.json:33-46](https://github.com/KKL08/dsh-plastic-memory/blob/a4d0330af04fdeabff30277666b59d7e8fe18956/package.json#L33-L46)

源码与发布导出

<details>
<summary>查看原文（14行）</summary>

```text
  "main": "src/index.ts",
  "exports": {
    ".": "./src/index.ts",
    "./client": "./lib/client.js",
    "./package.json": "./package.json",
    "./locale/*.json": "./locale/*.json"
  },
  "publishConfig": {
    "main": "lib/index.js",
    "exports": {
      ".": "./lib/index.js",
      "./client": "./lib/client.js",
      "./package.json": "./package.json",
      "./locale/*.json": "./locale/*.json"
```

</details>

**依据 3 · 源码核查**：[src/index.ts:240-246](https://github.com/KKL08/dsh-plastic-memory/blob/a4d0330af04fdeabff30277666b59d7e8fe18956/src/index.ts#L240-L246)

工具服务注入

```text
export const name = 'dsh-plastic-memory'
export const inject = ['tools']

/** session/created 回调里用得到的最小 session 结构（真实类型是 dsh-session 的 Session）。 */
type SessionLike = object & { header?: { id?: string; cwd?: string; delegationDepth?: number; parentSession?: string } }

export async function apply(ctx: Context, config: Config) {
```

**依据 4 · 源码核查**：[src/index.ts:467-495](https://github.com/KKL08/dsh-plastic-memory/blob/a4d0330af04fdeabff30277666b59d7e8fe18956/src/index.ts#L467-L495)

保存、查询与删除的实际注册

<details>
<summary>查看原文（29行）</summary>

```text
  const registerSave = () => registerWrite(
    createSaveTool({
    maxTopics: () => config.index.maxTopics.get(),
      store, registry, host, snapshots, decisions, relatedRecheck, onSaved, memoryRoot, homeDir: homedir(),
      maxSubagentSaves: () => config.subagent.maxSavesPerSession.get(),
      saveHintsIn, tokenizer: { userDictionaryPath: () => config.search.userDictionaryPath.get(), log: ctx.logger },
      guidedIn, mergeWindowMinutes: () => config.history.mergeWindowMinutes.get(),
    }, { allowSubagent: allowSubagentSave() }),
    allowSubagentSave,
  )
  let disposeSave = registerSave()
  const callCap = new DialogueCallCap()
  // memory_search 的 types 说明同样从类型表生成，类型配置热更新时随 memory_save 一起重注册；执行时仍经转发对象现读类型表
  const registerSearch = () => ctx.tools.register(createSearchTool({
    store, registry, host, sessionRecall: snapshotCache, callCap,
    expansion: { isEnabled: () => config.search.queryExpansion.get(), host, selections },
    searchSource: () => config.search.source.get(),
    memoryQuotes: () => config.search.memoryQuotes.get(),
    dialogue: {
      store: dialogueCatchup.readStore, catchup: dialogueCatchup, host, noReview,
      workspaceOf: cwd => resolveWorkspacePath(ctx, cwd),
      tokenizer: () => dialogueTokenizer({ userDictionaryPath: () => config.search.userDictionaryPath.get(), log: ctx.logger }),
      hasBackgroundTimer: () => scheduler !== undefined,
      budget: () => config.search.dialogueTokenBudget.get(), includeTools: () => config.search.dialogueToolResults.get(),
    },
    tokenizer: { userDictionaryPath: () => config.search.userDictionaryPath.get(), log: ctx.logger },
  }))
  let disposeSearch = registerSearch()
  registerWrite(createForgetTool({ store, snapshots, decisions, log: ctx.logger, host }))
```

</details>

#### 缺口

- 真实宿主与构建制品未验收
  **影响**：不能从工具定义推断实际介入效果
  **进一步探讨**：在获准的隔离配置比较手写项目说明和插件工具回执

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 会话什么时候收到记忆，泄露与陈旧内容怎样处理？

**研究主题**：贡献与相对优势、功能与机制、缺陷与关键质疑

#### 完整回答

插件为本次会话剔除其他子会话待确认条目、排除未生效和过期记录，并对命中疑似凭据的表面遮盖。模型在将要进入步骤时才收到组织过的快照，上一份仍可见且文字相同不会补发；压缩后需要时可补发。初始没有其它消息的第一步不会仅为快照人工触发模型调用。可见快照会进入会话消息，仍受本机宿主、会话可见性与模型发送策略约束。它比把全部说明粘贴进每轮对话更便于限定上下文，但遮盖靠识别规则，不能证明真实敏感数据从未离开本机。

#### 证据与依据

**依据 1 · 源码核查**：[src/snapshot.ts:155-190](https://github.com/KKL08/dsh-plastic-memory/blob/a4d0330af04fdeabff30277666b59d7e8fe18956/src/snapshot.ts#L155-L190)

待确认与过期过滤、匹配敏感表面遮盖和工作区索引

<details>
<summary>查看原文（36行）</summary>

```text
  /** 超出上限时：relax（缺省）必读全文需要多少带多少，strict 按优先级装入、超出的截掉。索引区两种模式都有绝对上限。 */
  overflow?: OverflowMode
  /** 持久型子会话自己的会话 id：它创建的待确认记录照常注入。缺省（主会话、一次性子会话）一条待确认记录都不带。 */
  ownSessionId?: string
  /** 本次可见目录中有目录读取失败。 */
  unreadable?: boolean
}): { text: string; coreIds: string[]; indexArea: { tokens: number; limit: number } } & SnapshotUsage {
  const { registry, now } = deps
  // 待确认记录（子 agent 写入、还没升档）不归这次注入：在这里滤掉，不进预算、不进省略数，冷启动也按滤后的判
  const visible = deps.records.filter(r => !isPendingDelegated(r) || r.delegation!.sessionId === deps.ownSessionId)
  if (visible.length === 0) {
    const broken = deps.quarantinedCount ?? 0
    const text = deps.unreadable ? UNREADABLE_MEMORY_TEXT : broken > 0 ? coldStartUnparseableText(broken) : COLD_START_TEXT
    const fixed = estimateTokens(text) + estimateTokens(SNAPSHOT_MESSAGE_PREFIX)
    return { text, coreIds: [], indexArea: { tokens: 0, limit: 0 }, tokens: { workspace: 0, global: 0, fixed }, usedTokens: 0, injectedIds: [], titleOnlyIds: [], omittedCount: 0 }
  }
  // 注入档位：单条设过、认得的优先，否则跟类型。必读全文、不列入、只列名称都按它判
  const tierOf = (r: MemoryRecord): RecallTier => effectiveRecall(r, type => registry.get(type).recall)
  // 这次注入可用的成员：已生效且没过期。条数、成员行、久未确认的计数都只看它们
  const usable = visible.filter(r => withinValidity(r, now))
  // 疑似密钥不跳过、不加提示：四个面只把命中片段遮成占位，整条照常注入（id 不动，coreIds 与文件路径照常对应）
  const masked = new Map(usable.map(r => [r.id, maskSecretSurface(r)]))
  const shown = (r: MemoryRecord) => masked.get(r.id) ?? r
  const typeOf = new Map(usable.map(r => [r.id, r.type]))
  // 路径口径见 exposedPath：name 被遮的不给路径（看全文走 memory_search），其余遮一遍
  const files = new Map<string, string>()
  for (const r of usable) {
    const file = deps.files?.get(r.id)
    const path = file === undefined ? undefined : exposedPath(r, file)
    if (path !== undefined) files.set(r.id, path)
  }
  // 完整索引入口：只透 global + 当前项目两处（跨项目隔离，见下方磁盘路径尾注）
  const indexPaths = deps.memoryRoot === undefined ? [] : [
    `${deps.memoryRoot}/${GLOBAL_DIR}/${INDEX_FILE}`,
    ...(deps.workspacePath === undefined ? [] : [`${deps.memoryRoot}/${workspaceDirName(deps.workspacePath)}/${INDEX_FILE}`]),
  ]
```

</details>

**依据 2 · 源码核查**：[src/index.ts:802-822](https://github.com/KKL08/dsh-plastic-memory/blob/a4d0330af04fdeabff30277666b59d7e8fe18956/src/index.ts#L802-L822)

比较可见快照、追加会话消息

<details>
<summary>查看原文（21行）</summary>

```text
  // 快照走本插件自己的 user 消息（source 为 plastic-memory 的 snapshot 形态），不经宿主的运行时上下文：
  // 那里各插件的段落拼成一条消息，任何一段变了就整条再发一次，本插件没变的快照也跟着多一份；极简模式还会把它整段压掉。
  // 发送点只有下面两处，组装（冻结、计召回、会话视图）也只在这里发生，所以冻结即模型可见。
  // 发不发看会话里模型最后能看到的那份快照：组装出的文本与它逐字相同就不发，前缀不动；
  // 压缩遮蔽了旧快照、记忆改过、配置热更新后，文本不同才补发一份，取代句告诉模型以最新这份为准。
  const snapshotMessages = async (session: Session): Promise<UserMessage[]> => {
    const text = await snapshotCache.assemble(session)
    const messages = shouldSendSnapshot(text, lastVisibleSnapshot(session.deriveMessages())) ? [createUserMessage(snapshotMessageBody(text))] : []
    try {
      const notice = await snapshotCache.changeNotice(session, session.header.id)
      if (notice !== undefined) messages.push(createUserMessage(changeNoticeMessageBody(notice)))
    } catch (err) {
      ctx.logger.error('[plastic-memory] 变化通知组装失败:', err)
    }
    return messages
  }
  const appendSnapshot = (session: Session, message: UserMessage) => {
    try {
      session.append('user/message', message, { surfaceOp: 'append' })
    } catch (err) {
      ctx.logger.error('[plastic-memory] 快照消息写入会话失败:', err)
```

</details>

**依据 3 · 源码核查**：[src/index.ts:832-847](https://github.com/KKL08/dsh-plastic-memory/blob/a4d0330af04fdeabff30277666b59d7e8fe18956/src/index.ts#L832-L847)

输入前及异常压缩重试的实际注入

<details>
<summary>查看原文（16行）</summary>

```text
  ctx.on('agent/pre-step', async ({ agent, step, signal }, next) => {
    const decision = await next()
    if (decision.kind !== 'enter' || signal.aborted) return decision
    if (decision.messages.length === 0 && step === 1) return decision
    const messages = await snapshotMessages(agent.session)
    if (messages.length === 0) return decision
    if (decision.messages.length > 0) return { ...decision, messages: [...messages, ...decision.messages] }
    for (const message of messages) appendSnapshot(agent.session, message)
    return decision
  }, { prepend: true })
  // 溢出恢复：compaction-basic 压缩后返回 retry，同一步重试前不再经过 pre-step；只在重试时补发。
  // 也要 prepend：compaction-basic 恢复时直接返回 retry、不调 next()，排在它里层就看不到这次重试。
  ctx.on('agent/request-error', async ({ agent, signal }, next) => {
    const action = await next()
    if (action?.kind === 'retry' && !signal.aborted) {
      for (const message of await snapshotMessages(agent.session)) appendSnapshot(agent.session, message)
```

</details>

#### 缺口

- 同词不同项目、不同压缩器与实际模型出站行为未知
  **影响**：不宜将规则外的秘密写入可记忆内容
  **进一步探讨**：使用模拟数据验证其他项目不可见、同一快照去重和不同压缩后的上下文

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 存储、并发、遗忘和维护成本怎样管理？

**研究主题**：工程质量与复用、效果与总成本、缺陷与关键质疑

#### 完整回答

宿主用记忆根写锁协调本地文件与侧表，侧表保存快照、待决账本与缓存，兼容迁移按需寻找旧 storageDomain。写入在注册处套子会话门，保存例外随治理开关，进入写入前对已识别的高风险数据拒绝，对疑似项可要求确认。遗忘先快照并处理历史，对内容已变有跳过分支，识别出的敏感记录可能硬删除且相关历史需脱敏。14 天恢复只适用于仍有快照的普通删除。无定时服务时相关后台体检不上线，已启用维护还要考虑调用费用、审核负担与恢复。需要独立核查是否存在同步副本或其它宿主持留。

#### 证据与依据

**依据 1 · 源码核查**：[src/index.ts:267-286](https://github.com/KKL08/dsh-plastic-memory/blob/a4d0330af04fdeabff30277666b59d7e8fe18956/src/index.ts#L267-L286)

本地根锁、侧表与旧宿主服务探测

<details>
<summary>查看原文（20行）</summary>

```text
  const memoryRoot = resolveMemoryRoot(config.memoryRoot)
  // 记忆根写锁（写入段）：一个插件实例一把，注入文件表、侧表、待决账本、视图写入器、指令文件写入器（进程内也互斥，段内再进不等待）。
  // 懒打开，没有关闭步骤，卸载不用处理它：卸载后迟到的写入照样拿锁，和热重载后的新实例互斥
  const rootLock = createRootLock({ root: memoryRoot, log: ctx.logger })
  // 侧表（快照、待决账本、扫描缓存、召回统计）住 <memoryRoot>/.state/，构造不做 I/O。
  // storageDomain 不再是必需注入：只为首次侧表访问时导入旧 KV 的快照与待决账本（0.3.0 移除）。
  // 按 llm / sessionQuery 同款惯例经 ctx.get 探测，且推迟到导入真正发生时——apply 期间宿主的
  // storageDomain 未必已挂上。探测落空返回 undefined：不写标记，本进程不再探，下次启动重探。
  const sidecar = new SidecarStore({
    root: memoryRoot,
    lock: rootLock,
    schemas: { snapshots: memorySnapshotSchema, pending: pendingDecisionSchema, scanCache: scanCacheSchema, adviceIgnores: adviceIgnoreSchema },
    openLegacyKv: async (): Promise<LegacyKvTables | undefined> => {
      let facility: DomainFacility | undefined
      try {
        facility = ctx.get('storageDomain') as DomainFacility | undefined
      } catch {
        return undefined // ctx.get 按 cordis 现契约不抛；防御宿主行为变化，按服务缺席处理
      }
      if (facility === undefined) return undefined
```

</details>

**依据 2 · 源码核查**：[src/index.ts:451-475](https://github.com/KKL08/dsh-plastic-memory/blob/a4d0330af04fdeabff30277666b59d7e8fe18956/src/index.ts#L451-L475)

治理开关与子会话门

<details>
<summary>查看原文（25行）</summary>

```text
  // 子 agent 只读门：写入与治理工具在注册处统一套门，子 agent 会话（delegationDepth ≥ 1）调用即拒；allowSubagent 给出放行条件的才放行。
  // 门内的执行结束后（成功、失败都算，失败前可能已写了一部分）请求重写全局视图：模型改了记忆或账本，记忆页跟着变
  const registerWrite = (tool: ToolDefinition, allowSubagent?: () => boolean) => ctx.tools.register(gateSubagentWrites({
    ...tool,
    execute: async (args, exec) => {
      try {
        return await withWriteSession(exec.agent?.session.header.id, () => tool.execute(args, exec))
      } finally {
        void views?.request()
      }
    },
  }, host, allowSubagent))
  // memory_save 的类型枚举与说明在注册时从类型表生成：模板或自定义类型热更新后注销重注册。
  // 子 agent 写入随治理开关：待确认记录的接受入口 memory_confirm 随开关注册，关着时子 agent 照旧只读（每次调用现读）；
  // 说明里的子 agent 段按注册时的开关写，开关热更新时也重注册
  const allowSubagentSave = () => config.governance.enabled.get()
  const registerSave = () => registerWrite(
    createSaveTool({
    maxTopics: () => config.index.maxTopics.get(),
      store, registry, host, snapshots, decisions, relatedRecheck, onSaved, memoryRoot, homeDir: homedir(),
      maxSubagentSaves: () => config.subagent.maxSavesPerSession.get(),
      saveHintsIn, tokenizer: { userDictionaryPath: () => config.search.userDictionaryPath.get(), log: ctx.logger },
      guidedIn, mergeWindowMinutes: () => config.history.mergeWindowMinutes.get(),
    }, { allowSubagent: allowSubagentSave() }),
    allowSubagentSave,
```

</details>

**依据 3 · 源码核查**：[src/pipeline.ts:925-954](https://github.com/KKL08/dsh-plastic-memory/blob/a4d0330af04fdeabff30277666b59d7e8fe18956/src/pipeline.ts#L925-L954)

保存前高危及疑似敏感内容判断

<details>
<summary>查看原文（30行）</summary>

```text
  // 5. 写盘前 secret 检查：高危（明确厂商特征）直接拦截、不落盘；疑似拦下待确认，allowSecret 放行并保留警告。
  // summary 进注入索引、name 进文件名、tags 进索引行——密钥藏在哪个字段都会外泄，四个面一起查；
  // supersedes 落进文件、体检的孤儿说明会把它引出来，变化原因随历史版本落盘，一并查。补证不写内容，不查。
  type SecretFaces = Pick<MemoryRecord, 'content' | 'name' | 'summary' | 'tags' | 'supersedes'>
  const secretGate = (faces: SecretFaces): { rejected: PipelineResult } | { suspected: ReturnType<typeof detectSecrets> } => {
    const secretHits = isCorroboration ? [] : detectSecrets(
      `${faces.content}\n${faces.name}\n${faces.summary}\n${faces.tags.join(' ')}\n${(faces.supersedes ?? []).join(' ')}\n${candidate.changeReason ?? ''}`)
    const critical = secretHits.filter(h => h.severity === 'critical')
    if (critical.length > 0) {
      return { rejected: {
        kind: 'rejected',
        code: 'secret-critical',
        reason: `检测到高危密钥（${critical.map(h => h.name).join('、')}），未保存。密钥不该进记忆（将来可能随同步离开本机）——如需记录，请改写成不含密钥的指针（如「AWS 凭证在 1Password 的 X 条目」）再存。`,
      } }
    }
    const found = secretHits.filter(h => h.severity === 'suspected')
    if (found.length > 0 && !candidate.allowSecret) {
      return { rejected: {
        kind: 'rejected',
        code: 'secret-suspected',
        reason: deps.delegation
          ? `检测到疑似密钥（${found.map(h => h.name).join('、')}），未保存。疑似密钥一律不存：改写成不含密钥的指针再存，不是密钥的带回主会话。`
          : `检测到疑似密钥（${found.map(h => h.name).join('、')}），未保存。是密钥就改写成不含密钥的指针再存；向用户确认不是密钥后，带 allowSecret: true 重发。`,
      } }
    }
    return { suspected: found }
  }
  const gate = secretGate(candidate)
  if ('rejected' in gate) return gate.rejected
  let suspected = gate.suspected
```

</details>

**依据 4 · 源码核查**：[src/tools/forget.ts:118-138](https://github.com/KKL08/dsh-plastic-memory/blob/a4d0330af04fdeabff30277666b59d7e8fe18956/src/tools/forget.ts#L118-L138)

删除前快照和先脱敏

<details>
<summary>查看原文（21行）</summary>

```text
  // 快照先行：删除前把受影响记录的完整状态存进 snapshots 表
  const secretIds = new Set(found.filter(isSecret).map(r => r.id))
  const snapshot = await deps.snapshots.capture({
    operation: options.operation ?? 'pre-forget',
    description: `遗忘 ${found.length} 条记忆前（原因：${reason}）`,
    records: found.map(r => (secretIds.has(r.id) ? redactRecord(r) : r)),
  }, now)
  // 指明了副本：快照里只脱敏它的历史（含搬层之前的），别层还在的同 id 副本的历史不动
  const target = options.target
  const historyOf = async (ids: ReadonlySet<string>) => (target === undefined
    ? () => true
    : await copyHistory(deps.store, (await deps.snapshots.list()).flatMap(s => s.data), ids, target))
  if (secretIds.size > 0) await deps.snapshots.redact(secretIds, await historyOf(secretIds))

  const forgotten: string[] = []
  const hardDeleted: string[] = []
  // 指明了副本：删的时候也只认那个作用域，与定位同口径
  const deleteOpts = { at: options.target }
  const skipped: string[] = []
  const purge = async (record: MemoryRecord) => {
    if (await deps.store.hardDelete(record, deleteOpts, options.isChanged)) {
```

</details>

**依据 5 · 源码核查**：[src/tools/forget.ts:150-182](https://github.com/KKL08/dsh-plastic-memory/blob/a4d0330af04fdeabff30277666b59d7e8fe18956/src/tools/forget.ts#L150-L182)

变更跳过、后续脱敏、硬删与软删恢复分别处理

<details>
<summary>查看原文（33行）</summary>

```text
    // 预读之后被别处改过或搬走的不删：快照里是预读那份，删掉新版本再按快照撤销就丢了那次改动。
    // 改得含了密钥的照旧交给下面的密钥判断（改走硬删、所有快照脱敏，用不着撤销）
    const isChanged = (cur: MemoryRecord) => options.isChanged?.(cur) === true || (!isSecret(cur) && isChangedSinceRead(cur, record))
    const outcome = await deps.store.softDeleteUnlessSecret(record, { ...deleteOpts, isChanged, isSecret })
    if (outcome === 'deleted') forgotten.push(record.id)
    else if (outcome === 'has-secret') {
      if (options.isSoftOnly === true) skippedSecrets.push(record.id)   // 只软删：照样交回调用方
      else lateSecrets.push(record)
    } else skipped.push(record.id)
  }
  if (lateSecrets.length > 0) {
    // 改走硬删，同样先脱敏所有快照（含本次这份）再物理删除
    const lateIds = new Set(lateSecrets.map(r => r.id))
    await deps.snapshots.redact(lateIds, await historyOf(lateIds))
    for (const record of lateSecrets) await purge(record)
  }
  // 删完再扫一遍：别的会话读完记录、在上面脱敏之后才落盘的快照，它落盘后复核时文件还在，两边都没脱敏到（见 SnapshotStore.capture）
  if (hardDeleted.length > 0) {
    const purged = new Set(hardDeleted)
    await deps.snapshots.redact(purged, await historyOf(purged))
  }
  // 账本按 id 记：指明了副本时，别层还有这个 id 就是它的条目，留着（同最近删除里的彻底删除）
  const cleared = target === undefined ? forgotten : await withoutOtherCopies(deps.store, forgotten, target)
  const clearedDecisions = await deps.decisions.removeByMemoryIds(cleared, options.keepDecisionId)

  ;(deps.log ?? console).info(`[plastic-memory] 遗忘 ${forgotten.length} 条记忆（${forgotten.join('、')}），其中硬删 ${hardDeleted.length} 条，原因：${reason}`)
  const missingNote = missing.length > 0 ? `；未找到：${missing.join('、')}` : ''
  const skippedNote = skipped.length > 0 ? `${skipped.length} 条读到之后被别处改过、搬走或删掉（${skipped.join('、')}），未删除，重新读取后再决定。` : ''
  const hardNote = hardDeleted.length > 0
    ? `其中 ${hardDeleted.length} 条含密钥（${hardDeleted.join('、')}），已物理删除，不进 14 天回收、不可恢复，快照里的副本已脱敏；请轮换泄漏的凭证。`
    : ''
  const restoreNote = hardDeleted.length < forgotten.length ? `已自动快照（${snapshot.id}），14 天内可用 memory_snapshot 恢复。` : ''
  return {
```

</details>

**依据 6 · 源码核查**：[src/index.ts:628-643](https://github.com/KKL08/dsh-plastic-memory/blob/a4d0330af04fdeabff30277666b59d7e8fe18956/src/index.ts#L628-L643)

后台体检的服务可用及开关条件

<details>
<summary>查看原文（16行）</summary>

```text
  ctx.inject(['timer'], child => {
    const timer = child as unknown as AutoCheckupTimer
    const created = new AutoCheckupScheduler({
      scan: { store, registry, decisions, cache: scanCache, ignores, instructions, ...incremental },
      checkups,
      // 体检前只收集；体检后立刻重写全部视图（没有视图写入器时一次体检改为现收一份）
      views: { collectViews, rewriteAll: async () => views?.rewriteAll() },
      status: () => collectCheckupView(checkupSource),
      resolveLlm: () => resolveBackgroundLlm('checkup'),
      isGovernanceEnabled: () => config.governance.enabled.get(),
      timer: { timeout: (callback, delayMs) => timer.timeout(callback, delayMs), interval: (callback, delayMs) => timer.interval(callback, delayMs) },
      onChecked: async () => { await views?.requestCheckups() },
      onClaimChanged: async () => { await views?.requestCheckups() },
      suggestions: checkupSuggestions,
      onRoundDone: () => void dreamsScheduler?.recheck(),
      now: () => Date.now(),
```

</details>

#### 缺口

- 实际持久化冲突、维护时间与不同删除副本覆盖未验证
  **影响**：恢复或硬删后是否有宿主外副本仍未知
  **进一步探讨**：用临时根和虚构记录检查断点、恢复路径和宿主外留存范围

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 什么样的接受条件值得低风险试用？

**研究主题**：采用判断、新假设与验证

#### 完整回答

在非关键项目使用可替换的明确事实，核对写入完成、另一会话实际读取、无关工作区无同条记录和普通删除后可恢复。关闭或停止介入后再用原项目说明继续工作。若错误事实自动覆盖、边界不清或随模型出站无法核实，暂停引入真实项目。待验证的改进是为注入快照附来源与过期时点，在模型和用户都能看到的地方提示“为什么被带入”。用同任务切换项目与修改原始说明，比较陈旧召回、误用、人工纠正和额外上下文量。如果标记未减少误用或代价超过人工说明，就撤回。

#### 证据与依据

**依据 1 · 源码核查**：[src/snapshot.ts:155-190](https://github.com/KKL08/dsh-plastic-memory/blob/a4d0330af04fdeabff30277666b59d7e8fe18956/src/snapshot.ts#L155-L190)

范围、有效期和遮盖为受控测试基线

<details>
<summary>查看原文（36行）</summary>

```text
  /** 超出上限时：relax（缺省）必读全文需要多少带多少，strict 按优先级装入、超出的截掉。索引区两种模式都有绝对上限。 */
  overflow?: OverflowMode
  /** 持久型子会话自己的会话 id：它创建的待确认记录照常注入。缺省（主会话、一次性子会话）一条待确认记录都不带。 */
  ownSessionId?: string
  /** 本次可见目录中有目录读取失败。 */
  unreadable?: boolean
}): { text: string; coreIds: string[]; indexArea: { tokens: number; limit: number } } & SnapshotUsage {
  const { registry, now } = deps
  // 待确认记录（子 agent 写入、还没升档）不归这次注入：在这里滤掉，不进预算、不进省略数，冷启动也按滤后的判
  const visible = deps.records.filter(r => !isPendingDelegated(r) || r.delegation!.sessionId === deps.ownSessionId)
  if (visible.length === 0) {
    const broken = deps.quarantinedCount ?? 0
    const text = deps.unreadable ? UNREADABLE_MEMORY_TEXT : broken > 0 ? coldStartUnparseableText(broken) : COLD_START_TEXT
    const fixed = estimateTokens(text) + estimateTokens(SNAPSHOT_MESSAGE_PREFIX)
    return { text, coreIds: [], indexArea: { tokens: 0, limit: 0 }, tokens: { workspace: 0, global: 0, fixed }, usedTokens: 0, injectedIds: [], titleOnlyIds: [], omittedCount: 0 }
  }
  // 注入档位：单条设过、认得的优先，否则跟类型。必读全文、不列入、只列名称都按它判
  const tierOf = (r: MemoryRecord): RecallTier => effectiveRecall(r, type => registry.get(type).recall)
  // 这次注入可用的成员：已生效且没过期。条数、成员行、久未确认的计数都只看它们
  const usable = visible.filter(r => withinValidity(r, now))
  // 疑似密钥不跳过、不加提示：四个面只把命中片段遮成占位，整条照常注入（id 不动，coreIds 与文件路径照常对应）
  const masked = new Map(usable.map(r => [r.id, maskSecretSurface(r)]))
  const shown = (r: MemoryRecord) => masked.get(r.id) ?? r
  const typeOf = new Map(usable.map(r => [r.id, r.type]))
  // 路径口径见 exposedPath：name 被遮的不给路径（看全文走 memory_search），其余遮一遍
  const files = new Map<string, string>()
  for (const r of usable) {
    const file = deps.files?.get(r.id)
    const path = file === undefined ? undefined : exposedPath(r, file)
    if (path !== undefined) files.set(r.id, path)
  }
  // 完整索引入口：只透 global + 当前项目两处（跨项目隔离，见下方磁盘路径尾注）
  const indexPaths = deps.memoryRoot === undefined ? [] : [
    `${deps.memoryRoot}/${GLOBAL_DIR}/${INDEX_FILE}`,
    ...(deps.workspacePath === undefined ? [] : [`${deps.memoryRoot}/${workspaceDirName(deps.workspacePath)}/${INDEX_FILE}`]),
  ]
```

</details>

**依据 2 · 源码核查**：[src/tools/forget.ts:173-182](https://github.com/KKL08/dsh-plastic-memory/blob/a4d0330af04fdeabff30277666b59d7e8fe18956/src/tools/forget.ts#L173-L182)

返回删除范围和恢复条件

<details>
<summary>查看原文（10行）</summary>

```text
  const clearedDecisions = await deps.decisions.removeByMemoryIds(cleared, options.keepDecisionId)

  ;(deps.log ?? console).info(`[plastic-memory] 遗忘 ${forgotten.length} 条记忆（${forgotten.join('、')}），其中硬删 ${hardDeleted.length} 条，原因：${reason}`)
  const missingNote = missing.length > 0 ? `；未找到：${missing.join('、')}` : ''
  const skippedNote = skipped.length > 0 ? `${skipped.length} 条读到之后被别处改过、搬走或删掉（${skipped.join('、')}），未删除，重新读取后再决定。` : ''
  const hardNote = hardDeleted.length > 0
    ? `其中 ${hardDeleted.length} 条含密钥（${hardDeleted.join('、')}），已物理删除，不进 14 天回收、不可恢复，快照里的副本已脱敏；请轮换泄漏的凭证。`
    : ''
  const restoreNote = hardDeleted.length < forgotten.length ? `已自动快照（${snapshot.id}），14 天内可用 memory_snapshot 恢复。` : ''
  return {
```

</details>

#### 缺口

- 没有真实跨会话误用率和成本对照
  **影响**：只支持低风险隔离试用
  **进一步探讨**：以虚构项目和有版本变化的事实对照手写说明

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)
