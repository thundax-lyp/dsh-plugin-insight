# DSH Better Workspace

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)

源码版本：[15dd273](https://github.com/KannaKuron/dsh-better-workspace/tree/15dd2737adedf5179d6a02afe3f0678a3658ec5f)

<!-- BEGIN META -->
[![GitHub ★ 48](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=48&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/KannaKuron/dsh-better-workspace) [![npm 30d 9,689](https://img.shields.io/static/v1?label=npm+30d&message=9%2C689&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-better-workspace) [![最新发布 2026-11-21](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-21&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-better-workspace)
<!-- END META -->

> **功能**：在 DSH Web 中浏览工作区与会话，并保存独立组树及工作区预设。

> **亮点**：通过明确组 ID 和会话关联组织视觉分组，减少以标题替代组关系的混淆，见 [Q01](#research-q01)。

> **主要限制**：组操作提交与目的组的预先创建是不同动作，不能把整段界面交互视为一个事务，见 [Q02](#research-q02)。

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
  - [Q01 · 同名标题的工作区如何更容易区分？](#detail-section-11)
  - [Q02 · 移组的成员范围和写入语义是什么？](#detail-section-12)
  - [Q03 · 宿主与可用性怎么界定？](#detail-section-13)
  - [Q04 · 怎样试用并恢复原操作？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：多个工作区有相似标题，希望按项目组织现有会话。

用原生工作区列表和人工标题整理。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 | 
 | --- | --- | --- | 
 | 分组 | 组织工作区和会话 | 按实际配置核对存储 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 | 
 | --- | --- | --- | --- | 
 | 相容版本 DSH 与 Web 槽 | 启动 | 宿主会话和工作区 | 退回原生 | 
 | 本地存储及宿主连接 | 读写分组 | 持久保存元数据 | 看见平铺或失败 | 

#### 启动步骤

 | 步骤 | 执行者与动作 | 成功判据或失败处理 | 
 | --- | --- | --- | 
 | 准备 | 独立 profile 制造两组同标题假数据 | 已知正确工作区 | 
 | 整理 | 移一条目标再重载 | 保留原始目录和其他容器 | 
 | 退出 | 关闭测试插件 | 回原生浏览 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 | 
 | --- | --- | --- | --- | 
 | 首次 | 测试 profile 和组存储 | 核对旧分组迁移 | 时间未知 | 
 | 持续 | 存储和 Web 复核 | 整理与冲突处理 | 兼容性待测 | 
 | 退出 | 原生工作区和备份 | 处理独立元数据 | 非全局撤销 | 

#### 效果

 | 效果项 | 当前证据支持 | 尚不能确定 | 
 | --- | --- | --- | 
 | 分组 | 独立元数据 | 真实冲突隔离 | 
 | 预设 | 宿主继承接线 | 版本兼容 |

> **思考**：组操作提交与目的组的预先创建是不同动作，不能把整段界面交互视为一个事务，见 [Q02](#research-q02)。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：通过明确组 ID 和会话关联组织视觉分组，减少以标题替代组关系的混淆，见 [Q01](#research-q01)。

分组与目录不是同一状态；写入序列有独立待验边界。

<a id="detail-section-5"></a>

### 1.4 主要限制

组操作提交与目的组的预先创建是不同动作，不能把整段界面交互视为一个事务，见 [Q02](#research-q02)。

<a id="detail-section-6"></a>

### 1.5 使用建议

先浏览已有工作区。[Q04](#research-q04) 仅在可回退的测试档案比较同名组移动和原生操作。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

已核对根加载及宿主组存储，未运行实际 Web。

- 已检查：作者 README、包清单、源码路径 package.json、src/client.js、src/group-api.js、src/group-store.js、src/index.js 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定根 Web、组写入、宿主授权和预设接线。
- 下一步：在隔离 profile 检查查看、持久化和失败状态。

**分析版本**

- **仓库**：[KannaKuron/dsh-better-workspace](https://github.com/KannaKuron/dsh-better-workspace)
- **版本号**：0.47.1（[固定提交 15dd273](https://github.com/KannaKuron/dsh-better-workspace/tree/15dd2737adedf5179d6a02afe3f0678a3658ec5f)）
- **版本日期**：2026-12-01（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

比较两层同名组整理和异常后的核对范围，见 [Q04](#research-q04)。

在隔离 profile 检查查看、持久化和失败状态。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 4 | 2017 | — | — | 82707 |
| .js | source | 9 | 14346 | 11477 | 2602 | — |
| .mjs | test | 4 | 3859 | 2577 | 1145 | — |

</details>

**活跃度**

Issue 活跃度数据暂未获取（查询日期：2026-12-02），可前往 [GitHub Issues](https://github.com/KannaKuron/dsh-better-workspace/issues) 查看。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：维护者能否更稳地整理工作区和会话，同时确认目录与元数据变更范围？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 同名标题的工作区如何更容易区分？

**研究主题**：场景与需求、贡献与相对优势

#### 完整回答

宿主挂载标题来源投影、独立预设和组文档。工作区和会话用显式组关系，浏览侧还借宿主目录选择能力。组元数据并不取代真实工作区目录；先核对当前任务的目录和标题。

#### 证据与依据

**依据 1 · 源码核查**：[src/index.js:65-92](https://github.com/KannaKuron/dsh-better-workspace/blob/15dd2737adedf5179d6a02afe3f0678a3658ec5f/src/index.js#L65-L92)

标题及预设。

<details>
<summary>查看原文（28行）</summary>

```text
  const registered = await registerTitleSource(ctx, log)

  // Workspace preset overrides are runtime state, not configuration: one
  // plugin-owned document under $DSH_HOME/storages/better-workspace/. The
  // browser edits it through authenticated POST routes; the host applies the
  // resulting hierarchy when it creates a session.
  let presetStore = null
  try {
    presetStore = await openPresetStore({ warn })
  } catch (error) {
    warn('[dsh-better-workspace] workspace preset store unavailable: ' + (error && error.message || String(error)))
  }
  // One-shot upgrade path: the old per-workspace default lived only in the
  // resident blank Session. Recover it into explicit overrides BEFORE the
  // first create can read the store; create itself awaits this readiness.
  const legacyReady = presetStore === null
    ? Promise.resolve()
    : importLegacyWorkspacePresets(ctx, presetStore, { warn, log })
  const inheritance = presetStore === null
    ? false
    : installWorkspacePresetInheritance(ctx, {
      warn,
      getOverrides: () => presetStore.map(),
      whenReady: () => legacyReady,
    })
  const presetApi = presetStore === null
    ? false
    : registerWorkspacePresetApi(ctx, presetStore, { warn })
```

</details>

**依据 2 · 源码核查**：[src/index.js:94-111](https://github.com/KannaKuron/dsh-better-workspace/blob/15dd2737adedf5179d6a02afe3f0678a3658ec5f/src/index.js#L94-L111)

实际组存储及路由。

<details>
<summary>查看原文（18行）</summary>

```text
  // Explicit groups are application state too, but unlike presets the host
  // never acts on them: the browser reads and writes the whole tree. One
  // document under $DSH_HOME/storages/better-workspace/groups.json, edited
  // through three authenticated POST routes. An unreadable/unwritable store
  // degrades to "no explicit groups" (titles still render flat), never to a
  // half-applied mutation.
  let groupStore = null
  try {
    groupStore = await openGroupStore({ warn })
  } catch (error) {
    warn('[dsh-better-workspace] group store unavailable: ' + (error && error.message || String(error)))
  }
  const groupApi = groupStore === null ? false : registerGroupApi(ctx, groupStore, { warn })
  log('[dsh-better-workspace] host half loaded; UI runs in the browser (client half)'
    + (registered ? '; session title provenance projection registered' : '; title provenance unavailable')
    + (inheritance ? '; workspace preset inheritance armed' : '; workspace preset inheritance unavailable')
    + (presetApi ? '; preset store API registered' : '; preset store API unavailable')
    + (groupApi ? '; group store API registered' : '; group store API unavailable'))
```

</details>

**依据 3 · 源码核查**：[src/client.js:8123-8151](https://github.com/KannaKuron/dsh-better-workspace/blob/15dd2737adedf5179d6a02afe3f0678a3658ec5f/src/client.js#L8123-L8151)

工作区及目录流程。

<details>
<summary>查看原文（29行）</summary>

```text
        createWorkspace: (input) => workspaces.create(input),
        // Issue #20: a workspace with no standing blank needs the official
        // blank path, which writes workspace membership and reveals the new
        // row. The service lives in this apply() scope, so expose it through
        // the same injection face as the other browser actions.
        openWorkspace: (workspaceId, beforeOpen, options) => uiWorkspace.openWorkspace(workspaceId, beforeOpen, options),
        pickDirectory: () => uiWorkspace.pickDirectory(),
        // Browse-side primitives: the in-app dialog needs them whenever the
        // Host composes the browse backend instead of the OS chooser.
        listDirectory: (path, signal) => uiWorkspace.listDirectory(path, signal),
        createDirectory: (path, name) => uiWorkspace.createDirectory(path, name),
        // v0.28.0: the shipped occupant's ledger entry for the SIDEBAR flow
        // hole (same read as the hero one, v0.22.0). The browse surface
        // registers into both holes, so its in-app dialog renders from the
        // sidebar too; a native entry read this way is renderless and would
        // only re-run the OS chooser the native branch already drives
        // directly, so the browse probe keeps choosing the path.
        sidebarFlowEntry: () => {
          try {
            const list = slots.entries('sidebar.workspaces.directoryFlow')
            const entry = Array.isArray(list) && list.length > 0 ? list[0] : null
            return entry && entry.component ? entry : null
          } catch (error) {
            return null
          }
        },
        hooks: {
          directoryFlow: flowSource(slots, 'sidebar.workspaces.directoryFlow'),
        },
```

</details>

#### 缺口

- 真实同名找回效益未知
  **影响**：仅建议有限看目录
  **进一步探讨**：比较两层样本

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 移组的成员范围和写入语义是什么？

**研究主题**：功能与机制、工程质量与复用、缺陷与关键质疑

#### 完整回答

新版移动对会话、工作区和组区分目标 ID 及作用域，不再用旧稿描述的全 items 标题前缀批量重命名这条分支。分组存储检查目标存在、父不能是后代，并按一次操作列表串行写临时文件后更名。客户端先确保目的路径再提交，前一步建立的新组可独立存在，不能据此推断整个跨请求手势原子。会话分组检验传入工作区 ID 与目的组一致。

#### 证据与依据

**依据 1 · 源码核查**：[src/client.js:5429-5454](https://github.com/KannaKuron/dsh-better-workspace/blob/15dd2737adedf5179d6a02afe3f0678a3658ec5f/src/client.js#L5429-L5454)

移动分支、先建路径再写 ID。

<details>
<summary>查看原文（26行）</summary>

```text
            if (target.kind === 'session') {
              const workspaceId = target.workspaceId
              if (!workspaceId) return
              const groupId = await ensureGroupPath('session', workspaceId, path)
              if (groupId === (target.groupId || null)) return
              await commitGroupOps([{ type: 'assignSession', sessionId: target.id, workspaceId, groupId }])
              return
            }
            if (target.kind === 'workspace') {
              const scope = target.scopeKey === undefined ? '' : target.scopeKey
              const groupId = await ensureGroupPath('workspace', scope, path)
              if (groupId === (target.groupId || null)) return
              await commitGroupOps([{ type: 'assignWorkspace', workspaceId: target.id, groupId }])
              return
            }
            const groupId = target.groupId || target.id
            const rec = groupRecordOf(getGroupState(), groupId)
            if (!rec) return
            const kind = groupKindOf(getGroupState(), groupId)
            const scope = groupScopeOf(getGroupState(), groupId)
            const dest = await ensureGroupPath(kind, scope, path)
            if (dest === groupId) return
            await commitGroupOps([{ type: 'moveGroup', groupId, parentId: dest }])
          })
          .then(() => setDialog(null))
          .catch(fail)
```

</details>

**依据 2 · 源码核查**：[src/group-store.js:302-320](https://github.com/KannaKuron/dsh-better-workspace/blob/15dd2737adedf5179d6a02afe3f0678a3658ec5f/src/group-store.js#L302-L320)

父级保护。

<details>
<summary>查看原文（19行）</summary>

```text
function applyMove(store, op) {
  const groupId = textOf(op.groupId)
  const kind = store.sessionGroups[groupId] !== undefined ? SESSION_GROUP
    : store.workspaceGroups[groupId] !== undefined ? WORKSPACE_GROUP : null
  if (kind === null) throw new GroupStoreError('not-found', 'group does not exist')
  const groups = kind === SESSION_GROUP ? store.sessionGroups : store.workspaceGroups
  const record = groups[groupId]
  const parentId = parentOf(op.parentId)
  if (parentId !== null) {
    const parent = groups[parentId]
    if (parent === undefined) throw new GroupStoreError('bad-request', 'parent group does not exist')
    assertGroupScope(kind, parent, scopeOfRecord(kind, record))
    assertNotDescendant(groups, kind, groupId, parentId)
  }
  const order = typeof op.order === 'number' && Number.isFinite(op.order)
    ? op.order
    : siblingOrder(groups, kind, scopeOfRecord(kind, record), parentId, groupId)
  record.parentId = parentId
  record.order = order
```

</details>

**依据 3 · 源码核查**：[src/group-store.js:350-375](https://github.com/KannaKuron/dsh-better-workspace/blob/15dd2737adedf5179d6a02afe3f0678a3658ec5f/src/group-store.js#L350-L375)

成员范围与关联写入。

<details>
<summary>查看原文（26行）</summary>

```text
function applyAssignSession(store, op) {
  const sessionId = textOf(op.sessionId)
  const workspaceId = textOf(op.workspaceId)
  if (sessionId === '' || workspaceId === '') throw new GroupStoreError('bad-request', 'sessionId and workspaceId are required')
  const groupId = parentOf(op.groupId)
  if (groupId === null) {
    delete store.sessionMembers[sessionId]
    return
  }
  const group = store.sessionGroups[groupId]
  if (group === undefined) throw new GroupStoreError('not-found', 'session group does not exist')
  if (group.workspaceId !== workspaceId) throw new GroupStoreError('bad-request', 'session group belongs to a different workspace')
  store.sessionMembers[sessionId] = { workspaceId, groupId }
}

function applyAssignWorkspace(store, op) {
  const workspaceId = textOf(op.workspaceId)
  if (workspaceId === '') throw new GroupStoreError('bad-request', 'workspaceId is required')
  const groupId = parentOf(op.groupId)
  if (groupId === null) {
    delete store.workspaceMembers[workspaceId]
    return
  }
  const group = store.workspaceGroups[groupId]
  if (group === undefined) throw new GroupStoreError('not-found', 'workspace group does not exist')
  store.workspaceMembers[workspaceId] = { scopeKey: group.scopeKey, groupId }
```

</details>

**依据 4 · 源码核查**：[src/group-store.js:499-524](https://github.com/KannaKuron/dsh-better-workspace/blob/15dd2737adedf5179d6a02afe3f0678a3658ec5f/src/group-store.js#L499-L524)

单文档串行写。

<details>
<summary>查看原文（26行）</summary>

```text
  const write = async (next) => {
    await mkdir(dirname(file), { recursive: true })
    const temporary = `${file}.tmp-${process.pid}-${Date.now()}`
    await writeFile(temporary, JSON.stringify(next, null, 2) + '\n', 'utf8')
    await rename(temporary, file)
    data = next
  }

  const mutate = (build) => {
    const task = chain.then(async () => {
      const next = build(data)
      await write(next)
      return groupSnapshotOf(data)
    })
    chain = task.then(() => undefined, () => undefined)
    return task
  }

  return {
    /** Full document copy for the browser. */
    snapshot() {
      return groupSnapshotOf(data)
    },
    /** Apply an operation list atomically; returns the new snapshot. */
    async mutate(ops) {
      return await mutate((current) => applyGroupOps(current, ops))
```

</details>

#### 缺口

- 跨窗口或进程并发未测试
  **影响**：仍需检查失败残留
  **进一步探讨**：核对两个同名目录和一次晚失败

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 宿主与可用性怎么界定？

**研究主题**：依赖、兼容与流程、效果与总成本

#### 完整回答

需要同版本 Web 槽及工作区服务。组接口优先过宿主 connection 服务，没有服务时可挂 WebServer 回退并有本机请求保护。实际浏览器授权和身份需对照部署；插件另迁移工作区预设，资料应先备份。

#### 证据与依据

**依据 1 · 源码核查**：[package.json:20-35](https://github.com/KannaKuron/dsh-better-workspace/blob/15dd2737adedf5179d6a02afe3f0678a3658ec5f/package.json#L20-L35)

声明兼容与 Web 注入。

<details>
<summary>查看原文（16行）</summary>

```text
  "engines": {
    "node": ">=24.9.0",
    "dsh": ">=0.2.2-rc.1"
  },
  "dsh": {
    "bundle": {
      "patch": "./cordis.patch.yml"
    },
    "client": {
      "inject": [
        "@deepseek-ai/dsh-client-locale",
        "@deepseek-ai/dsh-client-ui-slots",
        "@deepseek-ai/dsh-client-ui-conversation",
        "@deepseek-ai/dsh-client-modules",
        "@deepseek-ai/dsh-api-remotes",
        "@deepseek-ai/dsh-client-ui-context-menu"
```

</details>

**依据 2 · 源码核查**：[src/group-api.js:149-174](https://github.com/KannaKuron/dsh-better-workspace/blob/15dd2737adedf5179d6a02afe3f0678a3658ec5f/src/group-api.js#L149-L174)

宿主 connection 路径。

<details>
<summary>查看原文（26行）</summary>

```text
  try {
    ctx.inject(['webServer'], (child) => {
      try {
        const connection = (() => {
          try { return child.get('connection') } catch { return undefined }
        })()
        if (connection && connection.fetch && typeof connection.fetch.register === 'function') {
          child.effect(() => {
            const disposers = GROUP_METHODS.map((method) => connection.fetch.register({
              path: `${GROUP_API_PREFIX}/${method}`,
              methods: ['POST'],
              requestBody: 'buffered',
              fetch: async (request) => {
                try {
                  return jsonValue(await dispatchGroupApi(store, method, await readWebBody(request)))
                } catch (error) {
                  return jsonError(error)
                }
              },
            }))
            return async () => {
              await Promise.allSettled(disposers.map((dispose) => dispose()))
            }
          }, 'dsh-better-workspace: group API (authenticated)')
          return
        }
```

</details>

**依据 3 · 源码核查**：[src/group-api.js:175-204](https://github.com/KannaKuron/dsh-better-workspace/blob/15dd2737adedf5179d6a02afe3f0678a3658ec5f/src/group-api.js#L175-L204)

独立回退。

<details>
<summary>查看原文（30行）</summary>

```text
        child.effect(() => child.webServer.register({
          kind: 'prefix',
          path: GROUP_API_PREFIX,
          handler: async (request, response) => {
            if (request.method !== 'POST' || !trustedNodeRequest(request)) {
              writeNodeJson(response, request.method !== 'POST' ? 405 : 403, {
                ok: false,
                error: {
                  code: request.method !== 'POST' ? 'method-not-allowed' : 'forbidden',
                  message: request.method !== 'POST' ? 'method not allowed' : 'forbidden',
                },
              })
              return
            }
            const url = new URL(request.url || '/', 'http://dsh.internal')
            const method = url.pathname.startsWith(`${GROUP_API_PREFIX}/`)
              ? url.pathname.slice(GROUP_API_PREFIX.length + 1)
              : undefined
            if (method === undefined || !GROUP_METHODS.includes(method)) {
              writeNodeJson(response, 404, { ok: false, error: { code: 'not-found', message: 'unknown route' } })
              return
            }
            try {
              const payload = await readNodeBody(request)
              writeNodeJson(response, 200, { ok: true, value: await dispatchGroupApi(store, method, payload) })
            } catch (error) {
              writeNodeError(response, error)
            }
          },
        }), 'dsh-better-workspace: group API (loopback fallback)')
```

</details>

**依据 4 · 源码核查**：[src/index.js:77-92](https://github.com/KannaKuron/dsh-better-workspace/blob/15dd2737adedf5179d6a02afe3f0678a3658ec5f/src/index.js#L77-L92)

预设迁移与使用。

<details>
<summary>查看原文（16行）</summary>

```text
  // One-shot upgrade path: the old per-workspace default lived only in the
  // resident blank Session. Recover it into explicit overrides BEFORE the
  // first create can read the store; create itself awaits this readiness.
  const legacyReady = presetStore === null
    ? Promise.resolve()
    : importLegacyWorkspacePresets(ctx, presetStore, { warn, log })
  const inheritance = presetStore === null
    ? false
    : installWorkspacePresetInheritance(ctx, {
      warn,
      getOverrides: () => presetStore.map(),
      whenReady: () => legacyReady,
    })
  const presetApi = presetStore === null
    ? false
    : registerWorkspacePresetApi(ctx, presetStore, { warn })
```

</details>

#### 缺口

- 真实认证及恢复未测试
  **影响**：共享 profile 成本不明
  **进一步探讨**：先试只读浏览

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 怎样试用并恢复原操作？

**研究主题**：采用判断、新假设与验证

#### 完整回答

从独立 profile 的只读浏览开始，然后用两组同名工作区及两会话验证改动仅落预期成员，从原生工作区状态读回。故障可退回原生，并单独检查组文档。需测实际按钮冲突、备份和维护时间。

#### 证据与依据

**依据 1 · 源码核查**：[src/client.js:5429-5454](https://github.com/KannaKuron/dsh-better-workspace/blob/15dd2737adedf5179d6a02afe3f0678a3658ec5f/src/client.js#L5429-L5454)

两类目标分支。

<details>
<summary>查看原文（26行）</summary>

```text
            if (target.kind === 'session') {
              const workspaceId = target.workspaceId
              if (!workspaceId) return
              const groupId = await ensureGroupPath('session', workspaceId, path)
              if (groupId === (target.groupId || null)) return
              await commitGroupOps([{ type: 'assignSession', sessionId: target.id, workspaceId, groupId }])
              return
            }
            if (target.kind === 'workspace') {
              const scope = target.scopeKey === undefined ? '' : target.scopeKey
              const groupId = await ensureGroupPath('workspace', scope, path)
              if (groupId === (target.groupId || null)) return
              await commitGroupOps([{ type: 'assignWorkspace', workspaceId: target.id, groupId }])
              return
            }
            const groupId = target.groupId || target.id
            const rec = groupRecordOf(getGroupState(), groupId)
            if (!rec) return
            const kind = groupKindOf(getGroupState(), groupId)
            const scope = groupScopeOf(getGroupState(), groupId)
            const dest = await ensureGroupPath(kind, scope, path)
            if (dest === groupId) return
            await commitGroupOps([{ type: 'moveGroup', groupId, parentId: dest }])
          })
          .then(() => setDialog(null))
          .catch(fail)
```

</details>

**依据 2 · 源码核查**：[src/client.js:8155-8164](https://github.com/KannaKuron/dsh-better-workspace/blob/15dd2737adedf5179d6a02afe3f0678a3658ec5f/src/client.js#L8155-L8164)

客户端槽异常保护。

<details>
<summary>查看原文（10行）</summary>

```text
      // Registration helper: a thrown register (semantics drift, vanishing
      // hole declaration mid-transition) degrades this one seat, never the
      // plugin fiber — the whole web boot is all-or-nothing.
      const guarded = (slotKey, options, component) => () => {
        try {
          return slots.register(options, (props) => E(QuietBoundary, null, E(component, props)))
        } catch (registerError) {
          console.warn('[dsh-better-workspace] register skipped for ' + slotKey, registerError)
          return undefined
        }
```

</details>

**依据 3 · 源码核查**：[src/group-store.js:499-524](https://github.com/KannaKuron/dsh-better-workspace/blob/15dd2737adedf5179d6a02afe3f0678a3658ec5f/src/group-store.js#L499-L524)

序列和快照。

<details>
<summary>查看原文（26行）</summary>

```text
  const write = async (next) => {
    await mkdir(dirname(file), { recursive: true })
    const temporary = `${file}.tmp-${process.pid}-${Date.now()}`
    await writeFile(temporary, JSON.stringify(next, null, 2) + '\n', 'utf8')
    await rename(temporary, file)
    data = next
  }

  const mutate = (build) => {
    const task = chain.then(async () => {
      const next = build(data)
      await write(next)
      return groupSnapshotOf(data)
    })
    chain = task.then(() => undefined, () => undefined)
    return task
  }

  return {
    /** Full document copy for the browser. */
    snapshot() {
      return groupSnapshotOf(data)
    },
    /** Apply an operation list atomically; returns the new snapshot. */
    async mutate(ops) {
      return await mutate((current) => applyGroupOps(current, ops))
```

</details>

#### 缺口

- 持续使用的时间未测
  **影响**：有限试用
  **进一步探讨**：给正常和异常分别记录结果

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)
