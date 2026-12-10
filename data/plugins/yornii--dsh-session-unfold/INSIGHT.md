# Session Unfold

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)

源码版本：[66a36a5](https://github.com/Yornii/dsh-session-unfold/tree/66a36a51a4a7b498e737a6437a153513e4d9d3b0)

<!-- BEGIN META -->
[![GitHub ★ 71](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=71&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/Yornii/dsh-session-unfold) [![npm 30d 1,012](https://img.shields.io/static/v1?label=npm+30d&message=1%2C012&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@yornni/dsh-session-unfold) [![最新发布 2026-11-27](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-27&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@yornni/dsh-session-unfold)
<!-- END META -->

> **功能**：为 DeepSeek Harness Web 添加全屏会话卡片大屏，可浏览近期消息并就地回复、处理提问和审批。

> **亮点**：[Q01](#research-q01) 将近期消息与状态聚合在多会话界面。[Q02](#research-q02) 复用会话交互和共享草稿，让用户在相应卡片处理有限的写操作。

> **主要限制**：[Q01](#research-q01) 状态标签源于运行或未读标志。[Q02](#research-q02) 并发编辑、附件预览和计划审阅仍有限制。[Q03](#research-q03) 依赖的永久删除是独立命令且可部分成功。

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
  - [Q01 · 并行盯多条 DSH 会话时，任务大屏给出什么信号？](#detail-section-11)
  - [Q02 · 在卡片上直接回答、批准或上传时，哪些数据和宿主共享？](#detail-section-12)
  - [Q03 · 永久删除和余额读取分别依赖谁，发生部分失败时会怎样？](#detail-section-13)
  - [Q04 · 何时值得试用，怎样识别任务大屏比逐个点开更省事？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：同时运行多条 DSH 会话的个人或开发者，需要识别暂停等待回应的会话并处理具体动作。

用 DSH 原侧栏逐项打开会话，直接在输入框处理提问、审批、附图与回复。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 会话平铺 | 查阅多个任务的消息与状态 | Web 槽位，初次 12 张卡片 |
| 处理交互 | 就地回复、答问和审批 | 依赖实际可写会话和宿主交互 |
| 批量永久删除 | 逐条调用外部删除命令 | 需要独立组件，可能部分成功 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| 兼容 DSH Web 和客户端槽位 | 是 | 加载入口、覆盖层和会话服务 | 使用原侧栏 |
| 会话作用域的输入和附件服务 | 对应写操作需要 | 上传、共享草稿和排队发送 | 改在原会话检查 |
| 删除命令及账户接口 | 否 | 永久删除及余额 | 显示失败或隐藏余额 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 打开 | 用户从侧栏进入大屏 | 对照一条运行和一条待答会话 |
| 处理 | 核对目标卡片后回答或带附件提交 | 检查结果和共享草稿 |
| 退出 | 关闭大屏，回原会话排查 | 永久删除单独授权和验证 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次 | 浏览器插件和界面资源 | 核对 profile 与只读状态 | 安装时间未知 |
| 持续 | 会话订阅与可选余额查询；写操作沿宿主计费 | 检查最近消息和待答 | 真实延迟与费用未测 |
| 恢复 | 可能重传文件 | 关闭覆盖层，核对原草稿 | 外部永久删除须另验收 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 聚合巡检 | 多会话显示最近消息和运行提示 | 首个正确干预时间 |
| 就地处理 | 原宿主接口承接提问、审批和回复 | 并发草稿和真实交互体验 |
| 批量命令 | 二次确认、逐项调用及部分失败反馈 | 外部删除的连带动作 |

> **思考**：[Q01](#research-q01) 状态标签源于运行或未读标志。[Q02](#research-q02) 并发编辑、附件预览和计划审阅仍有限制。[Q03](#research-q03) 依赖的永久删除是独立命令且可部分成功。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01) 将近期消息与状态聚合在多会话界面。[Q02](#research-q02) 复用会话交互和共享草稿，让用户在相应卡片处理有限的写操作。

[Q02](#research-q02) 事件留存、卡片请求和草稿清理都在客户端调用宿主。[Q03](#research-q03) 删除串行逐条交给独立命令，现有能力不构成跨会话原子操作。

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q01](#research-q01) 状态标签源于运行或未读标志。[Q02](#research-q02) 并发编辑、附件预览和计划审阅仍有限制。[Q03](#research-q03) 依赖的永久删除是独立命令且可部分成功。

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q04](#research-q04) 从只读巡检开始，再试一个合成会话的提问和一个虚构附件；状态和归属不清时回原会话。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

已追到固定 Web 注册、会话交互以及可选命令。未在真实宿主验证草稿、流式状态、删除或效率。

- 已检查：作者 README、包清单、源码路径 package.json、cordis.patch.yml、index.js、client.js、README.md、tools/render-test.mjs 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：覆盖根包及 DSH Web 客户端，检查离线测试源码。未安装插件、启动宿主或检查独立删除插件的固定版本。
- 下一步：[Q04](#research-q04) 固定同一宿主和任务，核对阅读、发现干预、提交和资源释放，同时比较误判和用时。

**分析版本**

- **仓库**：[Yornii/dsh-session-unfold](https://github.com/Yornii/dsh-session-unfold)
- **版本号**：0.14.1（[固定提交 66a36a5](https://github.com/Yornii/dsh-session-unfold/tree/66a36a51a4a7b498e737a6437a153513e4d9d3b0)）
- **版本日期**：2026-11-27（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q04](#research-q04) 对照原侧栏和大屏巡检一组有参考答案的会话，检验少切换能否带来更快处理且维持准确率。

[Q04](#research-q04) 固定同一宿主和任务，核对阅读、发现干预、提交和资源释放，同时比较误判和用时。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .js | source | 2 | 2772 | 2544 | 115 | — |
| .md | source | 2 | 189 | — | — | 2689 |
| .mjs | source | 1 | 401 | 347 | 34 | — |

</details>

**活跃度**

[![Issue 未关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/Yornii/dsh-session-unfold/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=0&color=737b86&logo=github)](https://github.com/Yornii/dsh-session-unfold/issues?q=is%3Aissue+created%3A2026-11-10T01%3A53%3A02.131Z..2026-12-10T01%3A53%3A02.131Z) [![近30天关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/Yornii/dsh-session-unfold/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-10T01%3A53%3A02.131Z..2026-12-10T01%3A53%3A02.131Z)



统计日期：2026-12-10。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：并行使用多条 DSH 会话的操作员能否在任务大屏就地发现和处理需要干预的会话？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 并行盯多条 DSH 会话时，任务大屏给出什么信号？

**研究主题**：场景与需求、功能与机制、贡献与相对优势

#### 完整回答

同时在同一个 DSH Web profile 中开几条任务的开发者，可以从侧栏打开全屏覆盖层，在卡片上读近期用户消息和助手回复、看到运行与审批提示，再进入确实需要深读的原会话。原有侧栏按标题、工作区与活动状态定位后逐个打开正文。可接受的交付是找出正确的会话并处理它需要的动作，卡片里的状态名本身不足以证明任务完成。

Cordis 挂载的是有空 Host 的 Web 插件，真正能力来自立即加载的客户端。它同时向 sidebar.footer.action 和 shell.overlay 插槽注册，把打开入口与覆盖层接在原布局上。已渲染卡片用 retain 取得宿主会话的事件窗口并订阅快照。目录优先宿主排序，候补读取已存在的目录索引，归档会话不显示，子会话默认隐藏。卡片的进行中来自 running，已完成来自尚未读的完成状态，其余进待确定。一个已读且成功的任务因此仍可能落入待确定；排序与搜索是聚合导航，没有给每个任务定义持久的项目状态。初始只显示一批 12 张，更多按扩展按钮分页。

#### 证据与依据

**依据 1 · 源码核查**：[package.json:25-39](https://github.com/Yornii/dsh-session-unfold/blob/66a36a51a4a7b498e737a6437a153513e4d9d3b0/package.json#L25-L39)

宿主版本声明及根包导出。

<details>
<summary>查看原文（15行）</summary>

```text
  "engines": {
    "dsh": ">=0.2.2-0 <0.3.0-0"
  },
  "exports": {
    ".": "./index.js",
    "./client": "./client.js",
    "./locale/*.json": "./locale/*.json",
    "./icon": "./icon.svg"
  },
  "files": [
    "index.js",
    "client.js",
    "cordis.patch.yml",
    "locale/*.json",
    "icon.svg"
```

</details>

**依据 2 · 源码核查**：[package.json:44-57](https://github.com/Yornii/dsh-session-unfold/blob/66a36a51a4a7b498e737a6437a153513e4d9d3b0/package.json#L44-L57)

立即加载的 Web 注入。

<details>
<summary>查看原文（14行）</summary>

```text
  "dsh": {
    "bundle": { "patch": "./cordis.patch.yml" },
    "client": {
      "platform": "web",
      "immediately": true,
      "inject": [
        "@deepseek-ai/dsh-client-locale",
        "@deepseek-ai/dsh-client-ui-slots",
        "@deepseek-ai/dsh-client-ui-workspace",
        "@deepseek-ai/dsh-client-ui-conversation",
        "@deepseek-ai/dsh-api-session-controller",
        "@deepseek-ai/dsh-api-remotes"
      ]
    }
```

</details>

**依据 3 · 源码核查**：[cordis.patch.yml:1-5](https://github.com/Yornii/dsh-session-unfold/blob/66a36a51a4a7b498e737a6437a153513e4d9d3b0/cordis.patch.yml#L1-L5)

固定挂载。

```text
# Session unfold bundle: the Host half is an empty shell; the Client module
# renders the sidebar launcher and the full-screen board of resizable cards.
- insert:
    - id: session-unfold
      name: '@yornni/dsh-session-unfold'
```

**依据 4 · 源码核查**：[index.js:1-2](https://github.com/Yornii/dsh-session-unfold/blob/66a36a51a4a7b498e737a6437a153513e4d9d3b0/index.js#L1-L2)

Host 模块为空。

```text
/** Host half of the task board bundle; the Client module owns every rendering. */
export function apply() {}
```

**依据 5 · 源码核查**：[client.js:2751-2766](https://github.com/Yornii/dsh-session-unfold/blob/66a36a51a4a7b498e737a6437a153513e4d9d3b0/client.js#L2751-L2766)

侧栏入口和覆盖层注册。

<details>
<summary>查看原文（16行）</summary>

```text
        ctx.effect(() => ctx.slots.inject('sidebar.footer.action', () => ctx.slots.register({
          name: 'sidebar.footer.action',
          id: 'task-board',
          order: 6,
          label: () => ctx.locale.bind(NS)('open'),
          locale: NS,
          inject: business,
        }, Launcher)), 'task-board.launcher')

        ctx.effect(() => ctx.slots.inject('shell.overlay', () => ctx.slots.register({
          name: 'shell.overlay',
          id: 'task-board',
          order: 6,
          locale: NS,
          inject: business,
        }, Board)), 'task-board.overlay')
```

</details>

**依据 6 · 源码核查**：[client.js:841-873](https://github.com/Yornii/dsh-session-unfold/blob/66a36a51a4a7b498e737a6437a153513e4d9d3b0/client.js#L841-L873)

实际 retain、事件窗口订阅与释放。

<details>
<summary>查看原文（33行）</summary>

```text
        }
      }, [])

      React.useEffect(() => {
        let reference
        try {
          reference = sessions.retain(sessionId, { source: 'taskBoard' })
        } catch (_error) {
          setState({ failed: true })
          return undefined
        }
        referenceRef.current = reference
        const source = reference.binding.eventSource
        const read = () => {
          try {
            const snapshot = source.getSnapshot()
            const summary = summarize(snapshot.entries)
            setState({
              ...summary,
              hasMore: snapshot.hasMore === true,
              change: snapshot.change === undefined ? 'replace' : snapshot.change.kind,
            })
          } catch (_error) {
            setState({ failed: true })
          }
        }
        read()
        const dispose = source.subscribe(read)
        return () => {
          referenceRef.current = null
          dispose()
          try { reference.release() } catch (_error) { /* already disposed */ }
        }
```

</details>

**依据 7 · 源码核查**：[client.js:1689-1724](https://github.com/Yornii/dsh-session-unfold/blob/66a36a51a4a7b498e737a6437a153513e4d9d3b0/client.js#L1689-L1724)

过滤和显示状态派生。

<details>
<summary>查看原文（36行）</summary>

```text
      const rows = React.useMemo(() => {
        const list = []
        const seen = new Set()
        const add = (summary) => {
          if (summary === undefined || seen.has(summary.id)) return
          if (archived.has(summary.id)) return
          if (summary.origin === 'subagent' && !showSubagents) return
          seen.add(summary.id)
          list.push(summary)
        }
        for (const id of ids) add(byId[id])
        // A just-created blank Session may land in `byId` before the ordered
        // catalog row reaches `ids`; its card must still appear immediately.
        for (const id of createdSessionIds) add(byId[id])
        if (showSubagents) {
          for (const summary of Object.values(byId)) {
            if (summary.origin === 'subagent') add(summary)
          }
        }
        if (list.length === 0) {
          for (const summary of Object.values(byId)) {
            if (summary.origin !== 'subagent') add(summary)
          }
        }
        return list
      }, [ids, byId, archived, createdSessionIds, showSubagents])

      // Status is read-only and comes from live Session state: running work is
      // "doing", a finished but unread non-main turn is "done", everything else
      // waits for the user.
      const statusOf = React.useCallback((summary) => {
        const live = sessionStatuses.get(summary.id)
        if (summary.running === true || live?.running === true) return 'doing'
        if (live?.completionUnread === true) return 'done'
        return 'todo'
      }, [sessionStatuses])
```

</details>

**依据 8 · 源码核查**：[client.js:20-27](https://github.com/Yornii/dsh-session-unfold/blob/66a36a51a4a7b498e737a6437a153513e4d9d3b0/client.js#L20-L27)

初始页大小。

```text

    const NS = 'task-board'
    // Client identity sent with account Remote calls; keep in step with package.json.
    const CLIENT_VERSION = '0.14.0'
    const INITIAL_VISIBLE = 12
    const SNAP_DISTANCE = 8
    const DEFAULT_CARD = { w: 380, h: 250 }
    const MIN_CARD = { w: 260, h: 180 }
```

**依据 9 · 源码核查**：[client.js:2199-2210](https://github.com/Yornii/dsh-session-unfold/blob/66a36a51a4a7b498e737a6437a153513e4d9d3b0/client.js#L2199-L2210)

在板内扩展显示数量。

<details>
<summary>查看原文（12行）</summary>

```text
              onResetSize: resetCardSize,
            })),
          visible.length > limit
            ? h('div', { className: 'dshtb-moreRow' },
              h('button', {
                type: 'button',
                className: 'dshtb-more',
                onClick: () => setShown(limit + INITIAL_VISIBLE),
              }, t('more', { n: visible.length - limit })))
            : null),
          renderDeleteDialog()))

```

</details>

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 在卡片上直接回答、批准或上传时，哪些数据和宿主共享？

**研究主题**：功能与机制、工程质量与复用、缺陷与关键质疑

#### 完整回答

卡片里的待答提问通过宿主 pending.answer 提交，审批也通过原交互的 answer。权限仍由实际宿主和对应的会话决定。子会话卡片按来源标成只读，所见不代表可从父任务行使写入动作。普通回复复用目标会话的草稿和输入服务。拖入文件后立即注册草稿附件并开始上传，发送动作要等所有附件都有可用回执，然后以目标会话的 queue 模式提交。没有成功时会回填文本，提交成功后尝试移除这次共享的附件并释放草稿资源。

费用以宿主的上传和模型请求计算，拉入草稿的网络动作已经可能发生，尚未发送模型消息。卡片不展示完整附件预览和引用编辑，可回原会话检查内容。固定代码读取文件就绪、提交、清理的分支有明确顺序；在卡片和原会话同时编辑同一草稿时，失败回填能否覆盖更新文本需要真实时序验证。README 给出的拖放捕获和待答支持列表属于作者说明，计划审阅仍是去原会话的场景。

#### 证据与依据

**依据 1 · 源码核查**：[client.js:249-286](https://github.com/Yornii/dsh-session-unfold/blob/66a36a51a4a7b498e737a6437a153513e4d9d3b0/client.js#L249-L286)

草稿注册、向目标输入服务发布及失败释放。

<details>
<summary>查看原文（38行）</summary>

```text
    function attachFilesToSession(sessions, sessionId, list, shell) {
      const files = filesFromList(list)
      if (files.length === 0) return { ok: false, reason: 'empty' }
      let scope
      let conversation
      try {
        scope = sessions.scope(sessionId)
        conversation = scope === undefined ? undefined : scope.get('conversation')
      } catch (_error) {
        conversation = undefined
      }
      if (conversation === undefined || conversation === null || typeof conversation.createDrafts !== 'function') {
        return { ok: false, reason: 'unavailable' }
      }
      let drafts
      try {
        drafts = conversation.createDrafts(sessionId, files, true)
      } catch (error) {
        return { ok: false, reason: 'failed', message: error instanceof Error ? error.message : String(error) }
      }
      let target = shell
      if (target === undefined || target === null) {
        try { target = conversation.input.for(scope) } catch (_error) { target = undefined }
      }
      if (target === undefined || target === null || target.actions === undefined
        || typeof target.actions.addAttachments !== 'function') {
        try { conversation.releaseDraftAttachments(drafts) } catch (_error) { /* best effort */ }
        return { ok: false, reason: 'unavailable' }
      }
      let accepted = false
      try { accepted = target.actions.addAttachments(drafts.map(draft => draft.id)) } catch (_error) { accepted = false }
      if (accepted !== true) {
        try { conversation.releaseDraftAttachments(drafts) } catch (_error) { /* best effort */ }
        return { ok: false, reason: 'blocked' }
      }
      return { ok: true, conversation, drafts }
    }

```

</details>

**依据 2 · 源码核查**：[client.js:671-691](https://github.com/Yornii/dsh-session-unfold/blob/66a36a51a4a7b498e737a6437a153513e4d9d3b0/client.js#L671-L691)

调用原提问交互并处理忙状态。

<details>
<summary>查看原文（21行）</summary>

```text
        setError('')
      }

      const submit = async (skipAll) => {
        if (busy) return
        const answers = buildQuestionAnswers(questions, selected, custom, skipAll)
        if (answers === null) {
          setError(t('questionAnswerAll'))
          return
        }
        setBusy(true)
        setError('')
        try {
          await pending.answer({ answers })
          // A continued question keeps its RPC card published until the panel is
          // dismissed; the composer does the same after an accepted late answer.
          if (typeof pending.snapshot === 'function' && pending.snapshot().channel === 'rpc'
            && typeof pending.dismiss === 'function') {
            try { void pending.dismiss().catch(() => {}) } catch (_error) { /* the card is already gone */ }
          }
        } catch (cause) {
```

</details>

**依据 3 · 源码核查**：[client.js:918-925](https://github.com/Yornii/dsh-session-unfold/blob/66a36a51a4a7b498e737a6437a153513e4d9d3b0/client.js#L918-L925)

识别子会话只读。

```text
      React.useEffect(() => {
        resizeTextarea()
      }, [draft, dims.w])

      const readOnly = summary.origin === 'subagent'

      const showUploadNotice = (kind, text, ttl) => {
        setUploadNotice({ kind, text })
```

**依据 4 · 源码核查**：[client.js:1009-1054](https://github.com/Yornii/dsh-session-unfold/blob/66a36a51a4a7b498e737a6437a153513e4d9d3b0/client.js#L1009-L1054)

回执、排队提交、回填与附件释放。

<details>
<summary>查看原文（46行）</summary>

```text
        let conversation
        try {
          const scope = sessions.scope(sessionId)
          conversation = scope === undefined ? undefined : scope.get('conversation')
        } catch (_error) {
          conversation = undefined
        }
        const uploads = conversation !== undefined && conversation !== null && conversation.fileUploads !== undefined
          ? conversation.fileUploads.getSnapshot() || {}
          : {}
        const content = []
        for (const id of attachmentIds) {
          const upload = uploads[id]
          if (upload === undefined || upload.status !== 'ready' || typeof upload.receiptId !== 'string') {
            showUploadNotice('info', t('attachmentsUploading'), 4000)
            return
          }
          content.push({ type: 'file', receiptId: upload.receiptId })
        }
        if (text !== '') content.push({ type: 'text', text })
        const sentIds = attachmentIds
        updateDraft('')
        setSending(true)
        try {
          const result = await reference.binding.session.prompt(content, 'queue')
          if (result === undefined || !result.ok) {
            updateDraft(text)
            return
          }
          const shell = inputShellRef.current
          if (shell !== null && sentIds.length > 0) {
            for (const id of sentIds) {
              try {
                if (shell.actions.removeAttachment(id) && conversation !== undefined && conversation !== null) {
                  conversation.releaseDraftAttachment(id)
                }
              } catch (_error) {
                /* The draft already dropped the attachment. */
              }
            }
          }
        } catch (_error) {
          updateDraft(text)
        } finally {
          setSending(false)
        }
```

</details>

**依据 5 · 源码核查**：[client.js:1073-1090](https://github.com/Yornii/dsh-session-unfold/blob/66a36a51a4a7b498e737a6437a153513e4d9d3b0/client.js#L1073-L1090)

审批交互守卫和提交。

<details>
<summary>查看原文（18行）</summary>

```text
        : ''

      const answerApproval = async (outcome) => {
        if (approval === null || approval === undefined || approvalBusy || approval.answerable === false) return
        setApprovalBusy(true)
        setApprovalError(false)
        try {
          await approval.answer(outcome)
        } catch (_error) {
          setApprovalError(true)
        } finally {
          setApprovalBusy(false)
        }
      }

      const startTitleEdit = () => {
        skipTitleBlurRef.current = false
        setTitleDraft(displayTitle)
```

</details>

**依据 6 · 作者声明**：[README.md:64-72](https://github.com/Yornii/dsh-session-unfold/blob/66a36a51a4a7b498e737a6437a153513e4d9d3b0/README.md#L64-L72)

作者对共享草稿、拖拽和宿主接口的说明。

```text

- 纯客户端插件，逻辑全在 `client.js`；注册 `sidebar.footer.action` 与 `shell.overlay` 两个槽位，不覆盖任何已有 UI。
- 卡片通过 `ctx.sessions.retain(sessionId)` 读取事件窗口并订阅变化；助手回复走内置安全 Markdown 子集，其他工具调用不显示。
- `ask_user_question` 的问题在 `tool/call`、回答在同 `callId` 的 `tool/result`，折叠成「助手问题气泡 + 用户回答气泡」；待答时用 `useSessionStatus` 的 pending interaction 渲染选项面板，提交走 `pending.answer({ answers })`，与输入框里的提问卡共用同一条 waterfall/Remote 通道。
- 拖到卡片的文件通过 `scope.get('conversation').createDrafts(sessionId, files, true)` 注册为该会话的草稿附件并自动开始上传，再由输入框 shell 的 `addAttachments` 发布；卡片内回车发送时把就绪上传的 `receiptId` 以 `{ type: 'file', receiptId }` 一并投递，成功后清理草稿附件。
- 大屏通过 `createPortal` 挂到 `document.body` 并置于宿主拖拽蒙版（body portal，`z-index:1000`）之上；同时文件拖拽事件在大屏内停止冒泡、在大屏外的文档捕获阶段被拦截，宿主会话的全屏蒙版不会出现也不会残留到会话界面。落在卡片外的文件由大屏吞掉，不会误投给背后的会话输入框。
- 新建窗口走 `ctx.sessions.create`，置顶走 `uiWorkspace.pinSession`，审批走 `approval.answer`，回复走 `binding.session.prompt(..., 'queue')`，改名走 `binding.session.rename`。
- 顶栏余额来自可选的 `remote.account` 注入：`getBalance({ version, locale, timezoneOffsetSeconds })`，打开大屏时读取并每分钟刷新；未登录、无权限或失败时直接隐藏，金额按 `¥`/`$` 两位小数显示（不足一分显示 `<¥0.01`）。
- 子会话取 `origin === 'subagent'` 且只读；状态与审批读 `useSessionStatus`；样式全部使用宿主主题变量。
```

**依据 7 · 作者声明**：[README.md:83-91](https://github.com/Yornii/dsh-session-unfold/blob/66a36a51a4a7b498e737a6437a153513e4d9d3b0/README.md#L83-L91)

作者记录引用、预览和未支持的交互。

```text
## ⚠️ 已知限制

- 状态与窗口尺寸只存在本机浏览器，换机器不同步。
- 实时刷新、跳转导航与尺寸持久化依赖真实页面，离线测试覆盖不到。
- 永久删除依赖 `dsh-session-delete`，删除后不能从「已归档」恢复。
- 草稿同步只同步文本，引用 chip / 附件预览从卡片改写会退化为纯文本。
- 拖拽上传的附件与真实输入框共用同一份草稿附件；卡片只显示附件数量，预览和移除在会话输入框里完成。
- 审批与提问都能在卡片内处理；计划审阅（`plan-review`）等其它 pending interaction 仍需进入会话。
- timed 提问的迟到回答、被分页切开的问题与回答不显示；大屏初始 12 个窗口，其余靠「再看 N 个」翻页。
```

#### 缺口

- 未在真实宿主并发编辑同一草稿、拖入附件或答复审批。
  **影响**：不能保证宿主时序变化时的草稿一致性和附件准确归属。
  **进一步探讨**：使用两个不同工作区的空会话和合成文件，核查共享草稿、失败回填及发送后状态。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 永久删除和余额读取分别依赖谁，发生部分失败时会怎样？

**研究主题**：依赖、兼容与流程、工程质量与复用、缺陷与关键质疑

#### 完整回答

删除是可选能力。两步确认之后前端逐个调用单独插件 dsh-session-delete 的全局命令，以宿主 Remote 命令结果逐项统计。成功项目已经提交给外部删除路径，后续失败不会撤回成功项。失败的会话保持选中供用户确认和重试。实际中止后台活动、存档可否恢复和记录最终删除由被调用方处理；研究固定为本根包，未检查那个插件的固定源码或执行结果。未装命令时仍有可能从界面进入流程，调用错误或空结果被显示为失败。关闭面板和清理视图无需用此入口。

余额使用宿主可选账户接口，打开时读取并每分钟刷新，关闭后停止计时。未授权、接口缺失、异常和未就绪状态都以空状态隐藏金额。读余额与主要会话面板是独立路径，无法用隐藏金额推断余额为零。

#### 证据与依据

**依据 1 · 源码核查**：[client.js:1825-1865](https://github.com/Yornii/dsh-session-unfold/blob/66a36a51a4a7b498e737a6437a153513e4d9d3b0/client.js#L1825-L1865)

逐项调用、失败选择保留及确认。

<details>
<summary>查看原文（41行）</summary>

```text
      const performDelete = async () => {
        if (deleteRequest === null || deletingRef.current) return
        const request = deleteRequest
        deletingRef.current = true
        setDeleting(true)
        const deleted = []
        const failed = []
        try {
          // The session-delete plugin's global command is the single permanent
          // deletion path. Running it per Session also stops live work first.
          for (const sessionId of request.ids) {
            try {
              await props.deleteSession(sessionId)
              deleted.push(sessionId)
            } catch (_error) {
              failed.push(sessionId)
            }
          }
          if (failed.length === 0) {
            setSelected(new Set())
            setSelecting(false)
            setNotice(t('deletedWindows', { n: deleted.length }))
          } else {
            setSelected(new Set(failed))
            setNotice(t('deleteFailed', { n: failed.length }))
          }
          setDeleteRequest(null)
        } finally {
          deletingRef.current = false
          setDeleting(false)
        }
      }

      const confirmDelete = () => {
        if (deleteRequest === null) return
        if (deleteRequest.step === 1) {
          setDeleteRequest({ ...deleteRequest, step: 2 })
          return
        }
        void performDelete()
      }
```

</details>

**依据 2 · 源码核查**：[client.js:1938-1954](https://github.com/Yornii/dsh-session-unfold/blob/66a36a51a4a7b498e737a6437a153513e4d9d3b0/client.js#L1938-L1954)

界面区分两次确认。

<details>
<summary>查看原文（17行）</summary>

```text
          'aria-label': t('deleteWindows'),
        },
        h('div', { className: 'dshtb-modalTitle' },
          firstStep
            ? t('deleteWindowsTitle', { n: deleteRequest.ids.length })
            : t('deleteSessionsTitle', { n: deleteRequest.ids.length })),
        h('div', { className: 'dshtb-modalBody' },
          firstStep
            ? [
              h('p', { key: 'desc', className: 'dshtb-modalText' }, t('deleteWindowsDesc', { n: deleteRequest.ids.length })),
              h('p', { key: 'warn', className: 'dshtb-modalWarning' }, t('deleteSessionsWarning')),
            ]
            : [
              h('p', { key: 'desc', className: 'dshtb-modalText' }, t('deleteSessionsDesc', { n: deleteRequest.ids.length })),
              h('p', { key: 'warn', className: 'dshtb-modalWarning' }, t('deleteSessionsWarning')),
            ]),
        h('div', { className: 'dshtb-modalActions' },
```

</details>

**依据 3 · 源码核查**：[client.js:2712-2743](https://github.com/Yornii/dsh-session-unfold/blob/66a36a51a4a7b498e737a6437a153513e4d9d3b0/client.js#L2712-L2743)

实际删除命令和账户 Remote 的降级。

<details>
<summary>查看原文（32行）</summary>

```text
          deleteSession: async (sessionId) => {
            const result = await ctx.remote.commands.execute(
              sessionId,
              `/delete-session ${sessionId}`,
              [],
            )
            if (!result.ok) throw new Error(`${result.error.code}: ${result.error.message}`)
            const outcome = result.value?.result
            if (outcome === undefined) throw new Error('delete-session returned no result')
            if (outcome.kind === 'error') throw new Error(outcome.text)
          },
          readBalance: async () => {
            try {
              const account = accountRemote !== undefined && accountRemote !== null
                ? accountRemote
                : (ctx.remote === undefined || ctx.remote === null ? undefined : ctx.remote.account)
              if (account === undefined || account === null || typeof account.getBalance !== 'function') return null
              const result = await account.getBalance({
                version: CLIENT_VERSION,
                locale: ctx.locale.getSnapshot().active,
                timezoneOffsetSeconds: -new Date().getTimezoneOffset() * 60,
              })
              if (result === undefined || result === null || result.ok !== true) return null
              const value = result.value
              if (value === null || value === undefined || value.status !== 'ready') return null
              return {
                wallets: Array.isArray(value.value) ? value.value : [],
                bonusWallets: Array.isArray(value.bonusWallets) ? value.bonusWallets : [],
              }
            } catch (_error) {
              return null
            }
```

</details>

**依据 4 · 源码核查**：[client.js:1563-1584](https://github.com/Yornii/dsh-session-unfold/blob/66a36a51a4a7b498e737a6437a153513e4d9d3b0/client.js#L1563-L1584)

余额作用域随面板打开变化。

<details>
<summary>查看原文（22行）</summary>

```text
      // Refresh the account balance when the board opens and once a minute while
      // it stays open; a missing or unauthorized account Remote just hides it.
      React.useEffect(() => {
        if (!open) {
          setBalance(null)
          return undefined
        }
        let live = true
        const read = async () => {
          const reader = balanceReaderRef.current
          if (typeof reader !== 'function') return
          let next = null
          try { next = await reader() } catch (_error) { next = null }
          if (live) setBalance(next)
        }
        void read()
        const timer = window.setInterval(() => { void read() }, 60e3)
        return () => {
          live = false
          window.clearInterval(timer)
        }
      }, [open])
```

</details>

**依据 5 · 作者声明**：[README.md:51-61](https://github.com/Yornii/dsh-session-unfold/blob/66a36a51a4a7b498e737a6437a153513e4d9d3b0/README.md#L51-L61)

作者提供独立删除依赖和安装方式。

<details>
<summary>查看原文（11行）</summary>

````text
## 📦 安装

```sh
dsh plugin --profile web add @yornni/dsh-session-unfold
```

未发布 npm 时改用 `dsh plugin --profile web add github:yornii/dsh-session-unfold`；也可以克隆仓库，在插件管理器里安装含 `package.json` 的目录。安装后刷新页面，左下角出现「任务大屏」；卸载即移除本插件，不改动 DSH 的任何原有文件。永久删除还需要启用提供 `delete-session` 命令的 `dsh-session-delete` 插件。

## ⚙️ 配置

无需配置。卡片尺寸存在浏览器 localStorage 的 `dsh.task-board.card-size.v1`；状态只读派生：运行中为「进行中」，非主视图会话刚结束且完成提醒未读为「已完成」，其余为「待确定」。
````

</details>

#### 缺口

- 外部删除命令的版本和清理契约未在本轮核验。
  **影响**：只能确认本插件发起请求和展示部分失败的逻辑。
  **进一步探讨**：完全独立的测试 profile 才适合用合成会话验收，先确认外部命令的实现和恢复边界。

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 何时值得试用，怎样识别任务大屏比逐个点开更省事？

**研究主题**：效果与总成本、采用判断、新假设与验证

#### 完整回答

适合在同一 DSH Web profile 下常有三到六条并行会话、常需处理澄清或批准的用户。可以先只使用阅读和导航，核对正在运行、未读结束和待答各一条；再用非敏感会话练习一条回复。写操作仍调用宿主，必要时关闭覆盖层回侧栏。首次需核对 DSH 0.2.2 至 0.3 之前的接口范围，网页覆盖和槽位的实际兼容性仍要确认。尺寸存浏览器，换设备不能保证布局一致。页面打开后会多出事件窗口订阅及可选余额调用，实际浏览器开销和网络数量未测；模型成本跟随提交内容。

假设是聚合能减少逐条切换，并降低遗漏等待人工回答的次数。用相同任务场景交替走原侧栏和大屏，先记录需要人工动作的参考清单，比较发现时间、点击及误操作率。条件可用时增加 12 张以上卡片检查分页、延迟与信息漏报。如果只是更快发现近期活跃会话，却把已读完成误判为待办，或待答需要反复回原输入框，就回原侧栏。随仓离线测试覆盖消息折叠和文件筛选等局部逻辑，不能判断真实浏览器和用户效率。

#### 证据与依据

**依据 1 · 源码核查**：[package.json:25-42](https://github.com/Yornii/dsh-session-unfold/blob/66a36a51a4a7b498e737a6437a153513e4d9d3b0/package.json#L25-L42)

声明兼容范围与随仓检查。

<details>
<summary>查看原文（18行）</summary>

```text
  "engines": {
    "dsh": ">=0.2.2-0 <0.3.0-0"
  },
  "exports": {
    ".": "./index.js",
    "./client": "./client.js",
    "./locale/*.json": "./locale/*.json",
    "./icon": "./icon.svg"
  },
  "files": [
    "index.js",
    "client.js",
    "cordis.patch.yml",
    "locale/*.json",
    "icon.svg"
  ],
  "scripts": {
    "check": "node --check client.js && node tools/render-test.mjs"
```

</details>

**依据 2 · 源码核查**：[client.js:45-64](https://github.com/Yornii/dsh-session-unfold/blob/66a36a51a4a7b498e737a6437a153513e4d9d3b0/client.js#L45-L64)

浏览器本地读取和保存。

<details>
<summary>查看原文（20行）</summary>

```text
        () => false,
      )
    }

    // ── persisted card size ──
    function readStorage(key, fallback) {
      try {
        const raw = window.localStorage.getItem(key)
        if (raw === null) return fallback
        const parsed = JSON.parse(raw)
        return parsed ?? fallback
      } catch (_error) {
        return fallback
      }
    }
    function writeStorage(key, value) {
      try { window.localStorage.setItem(key, JSON.stringify(value)) } catch (_error) { /* private mode */ }
    }

    function clampSize(value, min, max) {
```

</details>

**依据 3 · 源码核查**：[client.js:841-873](https://github.com/Yornii/dsh-session-unfold/blob/66a36a51a4a7b498e737a6437a153513e4d9d3b0/client.js#L841-L873)

卡片可见时的订阅工作。

<details>
<summary>查看原文（33行）</summary>

```text
        }
      }, [])

      React.useEffect(() => {
        let reference
        try {
          reference = sessions.retain(sessionId, { source: 'taskBoard' })
        } catch (_error) {
          setState({ failed: true })
          return undefined
        }
        referenceRef.current = reference
        const source = reference.binding.eventSource
        const read = () => {
          try {
            const snapshot = source.getSnapshot()
            const summary = summarize(snapshot.entries)
            setState({
              ...summary,
              hasMore: snapshot.hasMore === true,
              change: snapshot.change === undefined ? 'replace' : snapshot.change.kind,
            })
          } catch (_error) {
            setState({ failed: true })
          }
        }
        read()
        const dispose = source.subscribe(read)
        return () => {
          referenceRef.current = null
          dispose()
          try { reference.release() } catch (_error) { /* already disposed */ }
        }
```

</details>

**依据 4 · 源码核查**：[client.js:1716-1724](https://github.com/Yornii/dsh-session-unfold/blob/66a36a51a4a7b498e737a6437a153513e4d9d3b0/client.js#L1716-L1724)

影响分类准确率的状态定义。

```text
      // Status is read-only and comes from live Session state: running work is
      // "doing", a finished but unread non-main turn is "done", everything else
      // waits for the user.
      const statusOf = React.useCallback((summary) => {
        const live = sessionStatuses.get(summary.id)
        if (summary.running === true || live?.running === true) return 'doing'
        if (live?.completionUnread === true) return 'done'
        return 'todo'
      }, [sessionStatuses])
```

**依据 5 · 源码核查**：[tools/render-test.mjs:244-256](https://github.com/Yornii/dsh-session-unfold/blob/66a36a51a4a7b498e737a6437a153513e4d9d3b0/tools/render-test.mjs#L244-L256)

固定样例测试消息折叠和状态。

<details>
<summary>查看原文（13行）</summary>

```text
// timeline is asserted against the module's own folding seam instead.
const { summarize, answerText, MarkdownText, filesFromList, attachFilesToSession, buildQuestionAnswers, formatMoney, formatBalanceSummary } = value.__test
const folded = summarize(windows.get('c'))
const questionItem = folded.items.find(item => item.clarify === true && item.kind === 'assistant')
const answerItem = folded.items.find(item => item.clarify === true && item.kind === 'user')
const questionHtml = questionItem === undefined
  ? ''
  : renderToStaticMarkup(React.createElement(MarkdownText, { text: questionItem.text }))
const answer = answerItem === undefined ? '' : answerText(answerItem, t)
const pendingFolded = summarize(windows.get('a'))

// ---- dropped files become the target Session's draft attachments ----
const attachCalls = []
```

</details>

**依据 6 · 源码核查**：[tools/render-test.mjs:266-285](https://github.com/Yornii/dsh-session-unfold/blob/66a36a51a4a7b498e737a6437a153513e4d9d3b0/tools/render-test.mjs#L266-L285)

固定样例文件拖放附加检查。

<details>
<summary>查看原文（20行）</summary>

```text
  { name: 'notes.md', size: 12 },
  { name: 'shot.png', size: 34 },
], undefined)
const attachJunk = filesFromList([null, { name: 'missing-size' }, { name: 'ok.txt', size: 1 }])
const attachBlocked = attachFilesToSession(
  { scope: () => ({ get: () => ({ ...fakeConversation, input: { for: () => ({ actions: { addAttachments: () => false } }) } }) }) },
  'a',
  [{ name: 'x.txt', size: 1 }],
  undefined,
)
const attachFailed = attachFilesToSession(
  { scope: () => ({ get: () => ({ createDrafts: () => { throw new Error('nope') } }) }) },
  'a',
  [{ name: 'x.txt', size: 1 }],
  undefined,
)
const attachUnavailable = attachFilesToSession({ scope: () => ({ get: () => undefined }) }, 'a', [{ name: 'x.txt', size: 1 }], undefined)
console.log('ATTACH_OK:', JSON.stringify(attachOk.ok), attachCalls.join(','), 'RELEASED:', releasedDrafts.join(','))

// ---- pending ask_user_question answers ----
```

</details>

**依据 7 · 作者声明**：[README.md:83-91](https://github.com/Yornii/dsh-session-unfold/blob/66a36a51a4a7b498e737a6437a153513e4d9d3b0/README.md#L83-L91)

作者列出离线覆盖边界。

```text
## ⚠️ 已知限制

- 状态与窗口尺寸只存在本机浏览器，换机器不同步。
- 实时刷新、跳转导航与尺寸持久化依赖真实页面，离线测试覆盖不到。
- 永久删除依赖 `dsh-session-delete`，删除后不能从「已归档」恢复。
- 草稿同步只同步文本，引用 chip / 附件预览从卡片改写会退化为纯文本。
- 拖拽上传的附件与真实输入框共用同一份草稿附件；卡片只显示附件数量，预览和移除在会话输入框里完成。
- 审批与提问都能在卡片内处理；计划审阅（`plan-review`）等其它 pending interaction 仍需进入会话。
- timed 提问的迟到回答、被分页切开的问题与回答不显示；大屏初始 12 个窗口，其余靠「再看 N 个」翻页。
```

#### 缺口

- 尚无实际宿主运行成本、多任务用时或误操作记录。
  **影响**：采用判断仅限可逆的界面试用，无法承诺规模或效率改善。
  **进一步探讨**：在目标宿主做有标准答案的并行会话巡检，比较原侧栏与覆盖层。

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)
