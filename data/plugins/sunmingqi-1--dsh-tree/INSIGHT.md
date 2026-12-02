# DSH Study Tree

[返回分类](../../views/categories/RESEARCH-KNOWLEDGE.md) · [返回首页](../../../README.md)

源码版本：[db8a50f](https://github.com/sunmingqi-1/dsh-tree/tree/db8a50fdbca3bd02c60e3780129f008190b243a7)

<!-- BEGIN META -->
[![GitHub ★ 101](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=101&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/sunmingqi-1/dsh-tree)
<!-- END META -->

> **功能**：将学习对话组织为树，保留分支来源和节点记录。

> **亮点**：客户端创建学习树并挂 overlay、侧栏和会话标题动作，连接恢复和工作区列表变化能触发重读。用户可在对话环境里回到树视图。 见 [Q01](#research-q01)。

> **主要限制**：节点保存串行处理。版本不一致会拒绝，既有未记日志节点也检查原始来源或会话绑定变化。查询合并本地表和会话日志投影，但跳过种子和要求迁移的会话。 见 [Q02](#research-q02)。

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
  - [Q01 · 学习树在哪里进入正常会话？](#detail-section-11)
  - [Q02 · 分支记录遇到并发改名或换来源怎么办？](#detail-section-12)
  - [Q03 · 能否当成只改 UI 的插件？](#detail-section-13)
  - [Q04 · 怎样对照树化整理与人工笔记？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：学习者把长对话中的疑问拆为可回看的分支

在笔记中手工记录每个会话和回答来源

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 | 
 | --- | --- | --- | 
 | 界面 | 学习树面板和会话入口。 | 兼容矩阵和恢复未知 | 
 | Host 路由 | 树节点和资料相关调用。 | 兼容矩阵和恢复未知 | 
 | 事件监听 | 连接恢复及工作区变化驱动刷新。 | 兼容矩阵和恢复未知 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 | 
 | --- | --- | --- | --- | 
 | 宿主与相关资源 | 必需 | 兼容的 DSH 会话与远程绑定版本，独立 profile 和备份 | 回在笔记中手工记录每个会话和回答来源 | 

#### 启动步骤

 | 步骤 | 执行者与动作 | 成功判据或失败处理 | 
 | --- | --- | --- | 
 | 选择任务 | 学习者把长对话中的疑问拆为可回看的分支 | 固定插件载入 | 
 | 对照 | 检查分支回看、重启与退出三个结果 | 保留人工路径 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 | 
 | --- | --- | --- | --- | 
 | 首次 | 兼容的 DSH 会话与远程绑定版本，独立 profile 和备份 | 验收入口 | 实际时间未知 | 
 | 持续 | 节点保存串行处理。版本不一致会拒绝，既有未记日志节点也检查原始来源或会话绑定变化。查询合并本地表和会话日志投影，但跳过种子和要求迁移的会话。 | 观察实际收益 | 耗时待测 | 
 | 退出 | 在笔记中手工记录每个会话和回答来源 | 核对现场状态 | 可独立走人工 | 

#### 效果

 | 效果项 | 当前证据支持 | 尚不能确定 | 
 | --- | --- | --- | 
 | 主要任务 | 客户端学习树与服务器节点、会话提示和持久化对接 | 迁移和恢复成本未知 |

> **思考**：节点保存串行处理。版本不一致会拒绝，既有未记日志节点也检查原始来源或会话绑定变化。查询合并本地表和会话日志投影，但跳过种子和要求迁移的会话。 见 [Q02](#research-q02)。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：客户端创建学习树并挂 overlay、侧栏和会话标题动作，连接恢复和工作区列表变化能触发重读。用户可在对话环境里回到树视图。 见 [Q01](#research-q01)。

根 bundle 停用并替换多个 DSH 会话、计量、代理循环组件，再经 host 调用提供节点与资料方法。既有工作环境必须核对 profile 的宿主版本、原会话与替代层。 见 [Q03](#research-q03)。

<a id="detail-section-5"></a>

### 1.4 主要限制

节点保存串行处理。版本不一致会拒绝，既有未记日志节点也检查原始来源或会话绑定变化。查询合并本地表和会话日志投影，但跳过种子和要求迁移的会话。 见 [Q02](#research-q02)。

<a id="detail-section-6"></a>

### 1.5 使用建议

在 DSH 里经常追问多个知识点的学习者可观察树形分支。比人工笔记多按对话入口保留树节点及来源。若宿主替换、会话持久性或退回原配置未验证，继续用普通会话和笔记。 见 [Q04](#research-q04)。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

已核对固定源码中的入口、行为与限制，实际运行待验证。

- 已检查：作者 README、包清单、源码路径 cordis.patch.yml、src/client/index.tsx、src/host/index.js 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定选中根包；限报告列出的能力。
- 下一步：检查分支回看、重启与退出三个结果

**分析版本**

- **仓库**：[sunmingqi-1/dsh-tree](https://github.com/sunmingqi-1/dsh-tree)
- **版本号**：0.9.0-rc.1（[固定提交 db8a50f](https://github.com/sunmingqi-1/dsh-tree/tree/db8a50fdbca3bd02c60e3780129f008190b243a7)）
- **版本日期**：2026-11-27（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

检查分支回看、重启与退出三个结果 见 [Q04](#research-q04)。

检查分支回看、重启与退出三个结果

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 17 | 1010 | — | — | 32928 |
| .mjs | source | 2 | 97 | 91 | 5 | — |
| .cjs | source | 14 | 2058 | 2019 | 12 | — |
| .ts | source | 16 | 2018 | 1898 | 68 | — |
| .tsx | source | 19 | 3062 | 2972 | 30 | — |
| .js | source | 9 | 944 | 853 | 36 | — |
| .mjs | test | 17 | 1938 | 1820 | 14 | — |

</details>

**活跃度**

[![Issue 未关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/sunmingqi-1/dsh-tree/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=0&color=737b86&logo=github)](https://github.com/sunmingqi-1/dsh-tree/issues?q=is%3Aissue+created%3A2026-11-02T04%3A21%3A16.756Z..2026-12-02T04%3A21%3A16.756Z) [![近30天关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/sunmingqi-1/dsh-tree/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-02T04%3A21%3A16.756Z..2026-12-02T04%3A21%3A16.756Z)



统计日期：2026-12-02。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：学习者把长对话中的疑问拆为可回看的分支能否通过固定入口完成该任务？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 学习树在哪里进入正常会话？

**研究主题**：场景与需求、贡献与相对优势

#### 完整回答

客户端创建学习树并挂 overlay、侧栏和会话标题动作，连接恢复和工作区列表变化能触发重读。用户可在对话环境里回到树视图。

#### 证据与依据

**依据 1 · 源码核查**：[src/client/index.tsx:27-56](https://github.com/sunmingqi-1/dsh-tree/blob/db8a50fdbca3bd02c60e3780129f008190b243a7/src/client/index.tsx#L27-L56)

树状态、连接及侧栏。

<details>
<summary>查看原文（30行）</summary>

```text
export function apply(ctx) {
  const study = new Study(ctx)
  ctx.effect(() => () => study.dispose())
  const refresh = () =>
    void study.refresh().catch((error) => {
      study.error = error.message
      study.emit()
    })
  refresh()
  ctx.on('connection/reset', () => { study.turns.reconnect++; study.turns.emit(); refresh() })
  ctx.effect(() => ctx.workspaces.list.subscribe(() => study.emit()))
  ctx.effect(() => {
    window.addEventListener('focus', refresh)
    return () => window.removeEventListener('focus', refresh)
  })
  ctx.slots.inject('shell.overlay', () =>
    ctx.slots.register({ name: 'shell.overlay', id: 'dsh-study-tree.styles' }, (props) => (
      <>
        <style>{STUDY_CSS}</style>
        <NativeFrame {...props} study={study} />
      </>
    )),
  )
  ctx.slots.inject('sidebar.session.row.trailing', () =>
    ctx.slots.register(
      { name: 'sidebar.session.row.trailing', id: 'dsh-study-tree.directory' },
      (props) => <WorkspaceTree study={study} {...props} />,
    ),
  )
  ctx.effect(() =>
```

</details>

**依据 2 · 源码核查**：[src/client/index.tsx:96-109](https://github.com/sunmingqi-1/dsh-tree/blob/db8a50fdbca3bd02c60e3780129f008190b243a7/src/client/index.tsx#L96-L109)

会话入口。

<details>
<summary>查看原文（14行）</summary>

```text
  ctx.slots.inject('conversation.session.header.actions', () =>
    ctx.slots.register(
      { name: 'conversation.session.header.actions', id: 'dsh-study-tree.new', children: {
        [controlSeat('conversation.composer.bar')]: { kind: 'single', scope: 'session' },
        [turnSeat]: nativeTurnSpec(ctx),
      } },
      (props) => <><NewStudyButton study={study} sessionId={props.sessionId} /><NativeComposerBridge study={study} {...props} /><NativeTurnBridge study={study} {...props} /></>,
    ),
  )
  ctx.effect(() => {
    const stops = [installPathReader(ctx, study), installSharedComposer(ctx, study), installBranchComposer(ctx), installNativeTurns(ctx), installNativeInteractions(ctx, study), installNativeWorkspace(ctx, study)]
    return () => stops.forEach(stop => stop())
  })
  ctx.slots.inject('conversation.hero.options', () =>
```

</details>

#### 缺口

- 真实学习收益未知
  **影响**：人工记下对话引用
  **进一步探讨**：从一条普通问答展开两个分支

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 分支记录遇到并发改名或换来源怎么办？

**研究主题**：功能与机制、缺陷与关键质疑

#### 完整回答

节点保存串行处理。版本不一致会拒绝，既有未记日志节点也检查原始来源或会话绑定变化。查询合并本地表和会话日志投影，但跳过种子和要求迁移的会话。

#### 证据与依据

**依据 1 · 源码核查**：[src/host/index.js:165-190](https://github.com/sunmingqi-1/dsh-tree/blob/db8a50fdbca3bd02c60e3780129f008190b243a7/src/host/index.js#L165-L190)

日志读取和跳过条件。

<details>
<summary>查看原文（26行）</summary>

```text
  const logs = new Map()
  async function updateLogs() {
    const sessions = await ctx.sessionPersistence.list()
    const visible = new Set()
    for (const { header, revision, formatStatus } of sessions) {
      const id = header.id
      if (header.isSeeded || formatStatus === 'migration-required') continue
      visible.add(id)
      const cached = logs.get(id) || { log: new TreeLog(id) }
      if (cached.ordinary || cached.revision === revision) continue
      const handle = await ctx.sessionPersistence.open(id, 'read')
      try {
        for (;;) {
          const { events } = await handle.read(cached.log.nextSeq, 256)
          for (const event of events) {
            cached.log.append(event)
            if (!cached.log.marked && event.type === 'turn/start') {
              cached.ordinary = true
              break
            }
          }
          if (cached.ordinary || events.length < 256) break
        }
        cached.revision = revision
        logs.set(id, cached)
      } finally { await handle.close() }
```

</details>

**依据 2 · 源码核查**：[src/host/index.js:195-239](https://github.com/sunmingqi-1/dsh-tree/blob/db8a50fdbca3bd02c60e3780129f008190b243a7/src/host/index.js#L195-L239)

合并及冲突检查。

<details>
<summary>查看原文（45行）</summary>

```text
  const service = {
    async list() {
      updating ??= updateLogs().finally(() => { updating = undefined })
      await updating
      const result = new Map([...table.entries()].filter(([, row]) => !row.logged))
      for (const { log } of logs.values()) {
        for (const row of log.nodes.values()) {
          const local = table.get(row.id)
          result.set(row.id, row.kind ? row : { ...row, revision: local?.revision ?? 0, title: local?.title, mark: local?.mark })
        }
      }
      return [...result.values()]
    },
    save(request) {
      const work = tail.then(async () => {
        const next = node.parse(request)
        const old = table.get(next.id)
        if (next.logged) {
          const rows = await service.list()
          const durable = rows.find(item => item.logged && item.id === next.id && item.sessionId === next.sessionId)
          if (!durable) throw new Error('未能读取节点的会话日志，请刷新后重试')
          if (durable.revision !== next.revision) throw new Error('节点已更新，请刷新学习树')
          const saved = { ...durable, title: next.title, mark: next.mark === undefined ? durable.mark : next.mark, revision: next.revision + 1 }
          await table.put(saved.id, node.parse(saved))
          return saved
        }
        if (old) {
          if (old.revision !== next.revision) throw new Error('节点已更新，请刷新学习树')
          for (const key of ['treeId', 'parentId', 'question', 'created']) {
            if (next[key] !== old[key]) throw new Error('节点来源发生变化')
          }
          if (JSON.stringify(next.anchor) !== JSON.stringify(old.anchor))
            throw new Error('引用来源发生变化')
          if (old.sessionId && old.sessionId !== next.sessionId) throw new Error('会话已绑定')
        } else {
          if (next.revision !== 0) throw new Error('节点版本无效')
          if (next.parentId) {
            if (table.get(next.parentId)?.treeId !== next.treeId) throw new Error('来源节点不可用')
          } else if (next.id !== next.treeId) throw new Error('根节点无效')
        }
        const saved = { ...next, revision: next.revision + 1 }
        await table.put(saved.id, saved)
        return saved
      })
      tail = work.catch(() => {})
```

</details>

#### 缺口

- 真实日志兼容未知
  **影响**：保留原会话及笔记
  **进一步探讨**：检查新旧两次保存及失效提示

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 能否当成只改 UI 的插件？

**研究主题**：依赖、兼容与流程、工程质量与复用

#### 完整回答

根 bundle 停用并替换多个 DSH 会话、计量、代理循环组件，再经 host 调用提供节点与资料方法。既有工作环境必须核对 profile 的宿主版本、原会话与替代层。

#### 证据与依据

**依据 1 · 源码核查**：[cordis.patch.yml:1-35](https://github.com/sunmingqi-1/dsh-tree/blob/db8a50fdbca3bd02c60e3780129f008190b243a7/cordis.patch.yml#L1-L35)

停用底层服务。

<details>
<summary>查看原文（35行）</summary>

```text
# rc.5 matches by id and name. Disable each original before mounting its provider.
- id: session
  name: '@deepseek-ai/dsh-session'
  disabled: true
- id: session-persistence-jsonl
  name: '@deepseek-ai/dsh-session-persistence-jsonl'
  disabled: true
- id: session-projection
  name: '@deepseek-ai/dsh-session-projection'
  disabled: true
- id: session-query-sqlite
  name: '@deepseek-ai/dsh-session-query-sqlite'
  disabled: true
- id: token-meter
  name: '@deepseek-ai/dsh-token-meter'
  disabled: true
- id: goal-round-driver
  name: '@deepseek-ai/dsh-goal-round-driver'
  disabled: true
- id: jobs
  name: '@deepseek-ai/dsh-jobs-local'
  disabled: true
- id: subagent
  name: '@deepseek-ai/dsh-subagent'
  disabled: true
- id: subagent-fork-in-process
  name: '@deepseek-ai/dsh-subagent-fork-in-process'
  disabled: true
- id: agent-loop
  name: '@deepseek-ai/dsh-agent-loop'
  disabled: true
- id: agent-preset-registry
  inject: [studyTreePresetRouting]
- id: typert-loader
  inject: [studyTreePresetRouting]
```

</details>

**依据 2 · 源码核查**：[cordis.patch.yml:36-69](https://github.com/sunmingqi-1/dsh-tree/blob/db8a50fdbca3bd02c60e3780129f008190b243a7/cordis.patch.yml#L36-L69)

挂替代服务。

<details>
<summary>查看原文（34行）</summary>

```text
- insert:
    - id: study-tree-session-store
      name: dsh-study-tree/session-store
      inject: [studyTreePresetRouting]
    - id: study-tree-persistence-jsonl
      name: dsh-study-tree/persistence-jsonl
      inject: [studyTreePresetRouting]
    - id: study-tree-session-projection
      name: dsh-study-tree/session-projection
      inject: [studyTreePresetRouting]
    - id: study-tree-session-query
      name: dsh-study-tree/session-query
      inject: [studyTreePresetRouting]
    - id: study-tree-token-meter
      name: dsh-study-tree/token-meter
      inject: [studyTreePresetRouting]
    - id: study-tree-goal-round-driver
      name: dsh-study-tree/goal-round-driver
      inject: [studyTreePresetRouting]
    - id: study-tree-jobs-local
      name: dsh-study-tree/jobs-local
      inject: [studyTreePresetRouting]
    - id: study-tree-subagent
      name: dsh-study-tree/subagent
      inject: [studyTreePresetRouting]
    - id: study-tree-subagent-fork-in-process
      name: dsh-study-tree/subagent-fork-in-process
      inject: [studyTreePresetRouting]
    - id: study-tree-agent-loop
      name: dsh-study-tree/agent-loop
      inject: [studyTreePresetRouting]
    - id: study-tree-preset-routing
      name: dsh-study-tree/preset-registry
    - id: dsh-study-tree
```

</details>

**依据 3 · 源码核查**：[src/host/index.js:244-261](https://github.com/sunmingqi-1/dsh-tree/blob/db8a50fdbca3bd02c60e3780129f008190b243a7/src/host/index.js#L244-L261)

实际调用声明。

<details>
<summary>查看原文（18行）</summary>

```text
  ctx.typert.register({
    package: 'dsh-study-tree',
    face: 'host',
    schemas: [],
    model: { services: [], events: [], objects: [] },
    invocations: ['list', 'save', 'preparePrompt', 'saveMaterial', 'readMaterial'].map((method) => ({
      id: 'dsh-study-tree#studyTree/' + method,
      service: serviceKey,
      namespace: serviceKey,
      method,
      invocation: { kind: 'direct' },
      result: json,
      parameters:
        method === 'list'
          ? []
          : [{ name: 'request', wire: 'request', source: 'json', codec: json }],
    })),
  })
```

</details>

#### 缺口

- 兼容矩阵和恢复未知
  **影响**：继续原 profile
  **进一步探讨**：预留独立备份并保留普通 profile

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 怎样对照树化整理与人工笔记？

**研究主题**：效果与总成本、采用判断、新假设与验证

#### 完整回答

在隔离配置中用学习问答验证节点来源、冲突提示、关闭再开后的状态，以及原 profile 不受影响。任何既有会话难以还原就停用测试配置。

#### 证据与依据

**依据 1 · 源码核查**：[src/host/index.js:157-175](https://github.com/sunmingqi-1/dsh-tree/blob/db8a50fdbca3bd02c60e3780129f008190b243a7/src/host/index.js#L157-L175)

新增存储与既有会话读取。

<details>
<summary>查看原文（19行）</summary>

```text
  const domain = await ctx.storageDomain.open({
    name: 'study_tree',
    version: 1,
    tables: { nodes: { valueSchema: node } },
  })
  ctx.effect(() => () => domain.close())
  const table = domain.table('nodes')
  let tail = Promise.resolve()
  const logs = new Map()
  async function updateLogs() {
    const sessions = await ctx.sessionPersistence.list()
    const visible = new Set()
    for (const { header, revision, formatStatus } of sessions) {
      const id = header.id
      if (header.isSeeded || formatStatus === 'migration-required') continue
      visible.add(id)
      const cached = logs.get(id) || { log: new TreeLog(id) }
      if (cached.ordinary || cached.revision === revision) continue
      const handle = await ctx.sessionPersistence.open(id, 'read')
```

</details>

**依据 2 · 源码核查**：[cordis.patch.yml:2-31](https://github.com/sunmingqi-1/dsh-tree/blob/db8a50fdbca3bd02c60e3780129f008190b243a7/cordis.patch.yml#L2-L31)

宿主替换带来的采用代价。

<details>
<summary>查看原文（30行）</summary>

```text
- id: session
  name: '@deepseek-ai/dsh-session'
  disabled: true
- id: session-persistence-jsonl
  name: '@deepseek-ai/dsh-session-persistence-jsonl'
  disabled: true
- id: session-projection
  name: '@deepseek-ai/dsh-session-projection'
  disabled: true
- id: session-query-sqlite
  name: '@deepseek-ai/dsh-session-query-sqlite'
  disabled: true
- id: token-meter
  name: '@deepseek-ai/dsh-token-meter'
  disabled: true
- id: goal-round-driver
  name: '@deepseek-ai/dsh-goal-round-driver'
  disabled: true
- id: jobs
  name: '@deepseek-ai/dsh-jobs-local'
  disabled: true
- id: subagent
  name: '@deepseek-ai/dsh-subagent'
  disabled: true
- id: subagent-fork-in-process
  name: '@deepseek-ai/dsh-subagent-fork-in-process'
  disabled: true
- id: agent-loop
  name: '@deepseek-ai/dsh-agent-loop'
  disabled: true
```

</details>

#### 缺口

- 迁移和恢复成本未知
  **影响**：继续普通会话
  **进一步探讨**：检查分支回看、重启与退出三个结果

[返回分类](../../views/categories/RESEARCH-KNOWLEDGE.md) · [返回首页](../../../README.md)
