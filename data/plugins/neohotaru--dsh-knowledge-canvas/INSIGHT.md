# Knowledge Canvas

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

源码版本：[b14f1ea](https://github.com/NeoHotaru/dsh-knowledge-canvas/tree/b14f1ea26af5a4edfc5fa1e414f48ba7e320a425)

<!-- BEGIN META -->
[![GitHub ★ 22](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=22&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/NeoHotaru/dsh-knowledge-canvas) [![npm 30d 1,631](https://img.shields.io/static/v1?label=npm+30d&message=1%2C631&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-knowledge-canvas) [![最新发布 2026-11-02](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-02&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-knowledge-canvas)
<!-- END META -->

> **功能**：DSH 侧栏编辑知识树，Host 注册工作区提示、操作时附加说明的 hook 和模型工具。

> **亮点**：维护者在合成工程中标记两个写明何时适用的节点。[Q01](#research-q01)

> **主要限制**：工具后的附加段由插件生成，虽然使用 user 角色，但来源为知识树，不能用于认定授权。节点审核标记另有写入及清除路径。[Q02](#research-q02)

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
  - [Q01 · 树结构和工具触发给此前查文档增加什么？](#detail-section-11)
  - [Q02 · 工具后追加的说明来自谁，人工审核如何落盘？](#detail-section-12)
  - [Q03 · 什么时候值得把普通工程笔记组织为这棵树？](#detail-section-13)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：有重复运维动作的同一项目维护人员，需要在改文件前后对照已写的决策和记录。

用版本内 README 或工程规则，维护者人工指出需要查哪一条。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 界面 | 维护知识树 | 工作区与兼容侧栏 |
| 事件监听 | 相关步骤附加说明 | 需开启并有匹配规则 |
| 模型工具 | 阅读与写知识 | 保留人工审核 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失时 |
| --- | --- | --- | --- |
| 目标版本 DSH 与插件入口 | 是 | DSH 侧栏编辑知识树，Host 注册工作区提示、操作时附加说明的 hook 和模型工具。 | 用原路径 |
| 隔离测试资料 | 验证需要 | 约束观察与变更范围 | 保持观察结论为待证 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 确定基准 | 用版本内 README 或工程规则，维护者人工指出需要查哪一条。 | 确认原状态 |
| 检查代表路径 | 重复维护同一工程的人可用两个合成规则检查提示。 | 真实注册早期协议和晚期提纲。 |
| 对照和恢复 | 用同一合成仓库对照工作区开关前后的相关与不相关调用。 | 无法保证取代版本化工程规则。 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次 | 合成知识树和隔离工作区 | 准备对照规则 | 时间未知 |
| 持续 | 编写触发器与审阅 | 核对命中与遗漏 | 维护时间未知 |
| 恢复 | 版本内规则 | 停用并人工定位 | 恢复耗时未测 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 现有能力 | 维护者在合成工程中标记两个写明何时适用的节点。 | 无法保证取代版本化工程规则。 |
| 假设目标 | 未验证假设：明确适用条件能减少反复指路时间。 | 尚无复用增益、编辑量和恢复耗时实测。 |

> **思考**：工具后的附加段由插件生成，虽然使用 user 角色，但来源为知识树，不能用于认定授权。节点审核标记另有写入及清除路径。[Q02](#research-q02)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：维护者在合成工程中标记两个写明何时适用的节点。[Q01](#research-q01)

面板可显式清除审核标记并保存知识文件。工具后补充和信任独立，消息来源仍需查证。[Q02](#research-q02)

<a id="detail-section-5"></a>

### 1.4 主要限制

工具后的附加段由插件生成，虽然使用 user 角色，但来源为知识树，不能用于认定授权。节点审核标记另有写入及清除路径。[Q02](#research-q02)

<a id="detail-section-6"></a>

### 1.5 使用建议

先以合成工作区对照插件来源、未审核标记及清除后的持久文件。始终由实际用户决定是否执行操作，不能把附加说明视为授权。发现来源或标记不明时回项目现有规则。[Q02](#research-q02) [Q03](#research-q03)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

已确认固定源码中的接线、处理条件和范围，实际运行及采用效果未验证。

- 已检查：作者 README、包清单、源码路径 cordis.patch.yml、index.js、client.js、lib/tools.js、lib/store.js、lib/routes.js、lib/outline.js、README.zh.md 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定源码，未运行 DSH、回写笔记或向模型提供真实项目。
- 下一步：用同一合成仓库对照工作区开关前后的相关与不相关调用。

**分析版本**

- **仓库**：[NeoHotaru/dsh-knowledge-canvas](https://github.com/NeoHotaru/dsh-knowledge-canvas)
- **版本号**：0.4.6（[固定提交 b14f1ea](https://github.com/NeoHotaru/dsh-knowledge-canvas/tree/b14f1ea26af5a4edfc5fa1e414f48ba7e320a425)）
- **版本日期**：2026-11-06（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

未验证假设：明确适用条件能减少反复指路时间。[Q03](#research-q03)

用同一合成仓库对照工作区开关前后的相关与不相关调用。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 19 | 1745 | — | — | 30417 |
| .mjs | source | 25 | 5005 | 3898 | 757 | — |
| .js | source | 16 | 12254 | 8776 | 2900 | — |

</details>

**活跃度**

[![Issue 未关闭 1](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=1&color=737b86&logo=github)](https://github.com/NeoHotaru/dsh-knowledge-canvas/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=0&color=737b86&logo=github)](https://github.com/NeoHotaru/dsh-knowledge-canvas/issues?q=is%3Aissue+created%3A2026-11-07T06%3A43%3A32.995Z..2026-12-07T06%3A43%3A32.995Z) [![近30天关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/NeoHotaru/dsh-knowledge-canvas/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-07T06%3A43%3A32.995Z..2026-12-07T06%3A43%3A32.995Z)



统计日期：2026-12-07。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：同一工作区的工程规则能否在相关工具动作时被找回并保留人工审核信号？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 树结构和工具触发给此前查文档增加什么？

**研究主题**：场景与需求、功能与机制、贡献与相对优势

#### 完整回答

维护者在合成工程中标记两个写明何时适用的节点。Host 在系统上下文供工作区提纲，并在具体工具完成时尝试附加匹配说明，失败保留原工具结果。验收是目标操作附着正确的规则，无关操作不附着，节点原文和待审标志仍可核。

#### 证据与依据

**依据 1 · 源码核查**：[cordis.patch.yml:1-3](https://github.com/NeoHotaru/dsh-knowledge-canvas/blob/b14f1ea26af5a4edfc5fa1e414f48ba7e320a425/cordis.patch.yml#L1-L3)

挂载知识画布。

```text
- insert:
    - id: dsh-knowledge-tree
      name: dsh-knowledge-canvas
```

**依据 2 · 源码核查**：[index.js:124-150](https://github.com/NeoHotaru/dsh-knowledge-canvas/blob/b14f1ea26af5a4edfc5fa1e414f48ba7e320a425/index.js#L124-L150)

实际模型工具注册。

<details>
<summary>查看原文（27行）</summary>

```text
    log('FAIL: ctx.tools.register is not available — the tools service is not mounted')
  } else {
    let registered = 0
    for (const tool of TOOLS) {
      try {
        ctx.tools.register({
          name: tool.name,
          description: tool.description,
          parameters: tool.parameters,
          // Shape copied from dsh-read-animation, whose registration is known to be accepted:
          // an output schema plus a render that returns content blocks.
          // Image-capable tools declare both schema and renderer; other tools keep answering in text.
          output: tool.output || {
            schema: { type: 'string' },
            render: (_args, value) => [{ type: 'text', text: String(value) }],
          },
          // These mutate files, so two of them must not run at once.
          isConcurrencySafe: () => false,
          execute: (args, exec) => tool.execute(args, exec),
        })
        registered += 1
        log(`registered ${tool.name}`)
      } catch (error) {
        log(`FAIL registering ${tool.name}: ${describeError(error)}`)
      }
    }
    log(`tools done: ${registered}/${TOOLS.length}`)
```

</details>

**依据 3 · 源码核查**：[index.js:274-285](https://github.com/NeoHotaru/dsh-knowledge-canvas/blob/b14f1ea26af5a4edfc5fa1e414f48ba7e320a425/index.js#L274-L285)

面板保存路由。

<details>
<summary>查看原文（12行）</summary>

```text
  if (!ctx.webServer || typeof ctx.webServer.register !== 'function') {
    log('FAIL: ctx.webServer.register is not available — the panel would have no way to save')
  } else {
    try {
      ctx.effect(() => ctx.webServer.register({
        kind: 'prefix',
        path: PREFIX,
        handler: createHandler(ctx),
      }), 'knowledge-tree: panel write routes')
      log(`registered the panel write route at ${PREFIX}`)
    } catch (error) {
      log(`FAIL registering the panel write route: ${describeError(error)}`)
```

</details>

**依据 4 · 源码核查**：[client.js:6617-6636](https://github.com/NeoHotaru/dsh-knowledge-canvas/blob/b14f1ea26af5a4edfc5fa1e414f48ba7e320a425/client.js#L6617-L6636)

原生侧栏、浮层及设置入口。

<details>
<summary>查看原文（20行）</summary>

```text
        CTX = ctx;
        ctx.effect(() => ctx.sidebarRightTabs.register(definition()),
          'knowledge-tree: tab type');
        ctx.effect(() => ctx.slots.inject('sidebar.right.pane.tab', () => ctx.slots.register({
          name: 'sidebar.right.pane.tab',
          key: PACKAGE_ID,
        }, GuardedBody)), 'knowledge-tree: tab body');
        // The app's Settings page, so a workspace can be configured without opening one of its sessions.
        ctx.effect(() => ctx.slots.inject('settings.section', () => ctx.slots.register({
          name: 'settings.section',
          id: PACKAGE_ID,
          order: 60,
          label: () => '知识库',
          inject: () => ({}),
        }, KnowledgeSettings)), 'knowledge-tree: settings section');
        ctx.effect(() => ctx.slots.inject('sidebar.right.pane.tab.title', () => ctx.slots.register({
          name: 'sidebar.right.pane.tab.title',
          key: PACKAGE_ID,
        }, ChipTitle)), 'knowledge-tree: chip title');
      },
```

</details>

**依据 5 · 源码核查**：[index.js:191-219](https://github.com/NeoHotaru/dsh-knowledge-canvas/blob/b14f1ea26af5a4edfc5fa1e414f48ba7e320a425/index.js#L191-L219)

匹配、可关闭和错误退路。

<details>
<summary>查看原文（29行）</summary>

```text
    ctx.on('tools/post-execute', async (exec, result, next) => {
      // Let the rest of the chain run first: the note belongs after whatever the tool itself reported.
      const downstream = typeof next === 'function' ? await next() : result
      try {
        const hit = ruleFor(describeArgs([exec]))
        if (!hit) return downstream
        // The switch for comparing two runs that differ in exactly one thing. Checked per call, so dropping
        // the sentinel file changes the next call rather than the next boot.
        if (notesDisabled(workspaceOf(hit.path))) {
          log('inject: suppressed by the sentinel for ' + hit.path)
          return downstream
        }
        const note = noteForRule(hit)
        if (!note) return downstream
        const message = {
          id: 'kb-note-' + Date.now().toString(36) + '-' + Math.random().toString(36).slice(2, 8),
          role: 'user',
          content: [{ type: 'text', text: note }],
          source: { kind: 'dsh-knowledge-tree' },
        }
        log('inject: attached ' + hit.rule.nodes.join('+') + ' to ' + exec.name + ' of ' + hit.path)
        return {
          ...downstream,
          additionalContexts: [message, ...(downstream && downstream.additionalContexts) || []],
        }
      } catch (error) {
        // A failure here must never break the tool call it was decorating.
        log('inject: could not attach the note: ' + describeError(error))
        return downstream
```

</details>

**依据 6 · 源码核查**：[index.js:403-422](https://github.com/NeoHotaru/dsh-knowledge-canvas/blob/b14f1ea26af5a4edfc5fa1e414f48ba7e320a425/index.js#L403-L422)

真实注册早期协议和晚期提纲。

<details>
<summary>查看原文（20行）</summary>

```text
    ctx.effect(() => ctx.systemPrompt.context({
      name: 'knowledge-tree.protocol',
      // Early: before first-party guidance, because this is an instruction rather than reference.
      order: 200,
      text: ({ agent }) => (outlineFor(agent?.session?.header?.cwd, sessionIdOf(agent)) ? PROTOCOL : ''),
    }), 'knowledge-tree: the protocol')

    ctx.effect(() => ctx.systemPrompt.context({
      name: 'knowledge-tree',
      // Late: reference material rather than an instruction, so it sits after first-party
      // guidance. External contributions may use any finite order.
      order: 9000,
      // A provider rather than a fixed string, so the outline is read at each assembly. It is
      // synchronous, which is why lib/outline.js caches instead of reading files here.
      text: ({ agent }) => {
        const cwd = agent?.session?.header?.cwd
        return outlineFor(cwd, sessionIdOf(agent))
      },
    }), 'knowledge-tree: runtime context')
    log('registered the knowledge-tree context')
```

</details>

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 工具后追加的说明来自谁，人工审核如何落盘？

**研究主题**：依赖、兼容与流程、工程质量与复用、缺陷与关键质疑

#### 完整回答

工具完成后的知识说明由插件生成。Host 构造 role: user 的消息但另有 dsh-knowledge-tree 来源；这段文字属于不可信参考，只有真实用户操作才可以成为授权依据。注入失败或被禁用时保留原工具结果。审核标记有直接实现：模型写入路径经工具更新节点后保存知识库，变更记录由 store 设置。面板 changes 的用户编辑和仅标记已审两条分支传入 reviewed: true，store 删除 change，面板批处理调用 saveBase 落盘并使缓存失效。全文和简图提纲会呈现未审核标记；即使标记已审，原知识节点仍需作为参考核对。

#### 证据与依据

**依据 1 · 源码核查**：[index.js:191-219](https://github.com/NeoHotaru/dsh-knowledge-canvas/blob/b14f1ea26af5a4edfc5fa1e414f48ba7e320a425/index.js#L191-L219)

明确区分合成 user-role、插件来源与原结果返回。

<details>
<summary>查看原文（29行）</summary>

```text
    ctx.on('tools/post-execute', async (exec, result, next) => {
      // Let the rest of the chain run first: the note belongs after whatever the tool itself reported.
      const downstream = typeof next === 'function' ? await next() : result
      try {
        const hit = ruleFor(describeArgs([exec]))
        if (!hit) return downstream
        // The switch for comparing two runs that differ in exactly one thing. Checked per call, so dropping
        // the sentinel file changes the next call rather than the next boot.
        if (notesDisabled(workspaceOf(hit.path))) {
          log('inject: suppressed by the sentinel for ' + hit.path)
          return downstream
        }
        const note = noteForRule(hit)
        if (!note) return downstream
        const message = {
          id: 'kb-note-' + Date.now().toString(36) + '-' + Math.random().toString(36).slice(2, 8),
          role: 'user',
          content: [{ type: 'text', text: note }],
          source: { kind: 'dsh-knowledge-tree' },
        }
        log('inject: attached ' + hit.rule.nodes.join('+') + ' to ' + exec.name + ' of ' + hit.path)
        return {
          ...downstream,
          additionalContexts: [message, ...(downstream && downstream.additionalContexts) || []],
        }
      } catch (error) {
        // A failure here must never break the tool call it was decorating.
        log('inject: could not attach the note: ' + describeError(error))
        return downstream
```

</details>

**依据 2 · 源码核查**：[lib/tools.js:366-376](https://github.com/NeoHotaru/dsh-knowledge-canvas/blob/b14f1ea26af5a4edfc5fa1e414f48ba7e320a425/lib/tools.js#L366-L376)

模型写入路由保存实际节点。

<details>
<summary>查看原文（11行）</summary>

```text
    const result = upsertNode(base, {
      node: typeof args?.node === 'string' && args.node.trim() ? args.node.trim() : undefined,
      title: args?.title,
      body,
      parent,
      // Which session this is. The same lookup the outline cache uses, and the only handle that stays the
      // same across turns of one conversation.
      by: sessionIdOf(exec),
    })
    await saveBase(path, base)
    invalidate(cwd)
```

</details>

**依据 3 · 源码核查**：[lib/store.js:215-227](https://github.com/NeoHotaru/dsh-knowledge-canvas/blob/b14f1ea26af5a4edfc5fa1e414f48ba7e320a425/lib/store.js#L215-L227)

节点首次写入时记录 added。

<details>
<summary>查看原文（13行）</summary>

```text
    }
    const created = {
      id: nextNodeId(base),
      parent: parent || null,
      title: title.trim(),
      body: typeof body === 'string' ? body : '',
      change: 'added',
      at: stamp(),
      history: [{ at: stamp(), ...(typeof by === 'string' && by.length > 0 ? { by } : {}) }],
      ...(typeof by === 'string' && by.length > 0 ? { by } : {}),
    }
    base.nodes.push(created)
    return { node: created, created: true }
```

</details>

**依据 4 · 源码核查**：[lib/store.js:274-281](https://github.com/NeoHotaru/dsh-knowledge-canvas/blob/b14f1ea26af5a4edfc5fa1e414f48ba7e320a425/lib/store.js#L274-L281)

审核清除持久对象的 change。

```text
  // Three states, because two conflated writing with reviewing: a string means a model wrote it, null means
  // the user did (the panel says so explicitly), and undefined means this write is not about authorship at
  // all — a review must not erase the name of whoever wrote the text being reviewed.
  if (typeof by === 'string' && by.length > 0) existing.by = by
  else if (by === null) delete existing.by
  if (reviewed === true) delete existing.change
  else existing.change = 'modified'
  return { node: existing, created: false }
```

**依据 5 · 源码核查**：[lib/routes.js:373-395](https://github.com/NeoHotaru/dsh-knowledge-canvas/blob/b14f1ea26af5a4edfc5fa1e414f48ba7e320a425/lib/routes.js#L373-L395)

用户编辑和单独批准按同一 reviewed 标志。

<details>
<summary>查看原文（23行）</summary>

```text
    if (!edit || typeof edit !== 'object') continue
    const node = String(edit.node ?? '').trim()
    if (!node) throw new Error('every edit needs a node id')
    if (typeof edit.title !== 'string' && typeof edit.body !== 'string') continue
    upsertNode(base, {
      node,
      title: typeof edit.title === 'string' ? edit.title : undefined,
      body: typeof edit.body === 'string' ? edit.body : undefined,
      reviewed: true,
      // The panel is the user, and an explicit null clears whatever a model had put here. Omitting it would
      // leave the previous session's name on a node the user has just rewritten.
      by: null,
    })
    result.edited.push(node)
  }

  // Accepting a change without changing it. Without this the only way to clear a marker would
  // be to make a pointless edit, which trains the user to touch text just to nod at it.
  for (const raw of Array.isArray(review) ? review : []) {
    const node = String(raw ?? '').trim()
    if (!node) continue
    upsertNode(base, { node, reviewed: true })
    result.reviewed.push(node)
```

</details>

**依据 6 · 源码核查**：[lib/routes.js:425-432](https://github.com/NeoHotaru/dsh-knowledge-canvas/blob/b14f1ea26af5a4edfc5fa1e414f48ba7e320a425/lib/routes.js#L425-L432)

有审核变更时落盘与缓存失效。

```text
  }

  if (result.edited.length || result.reviewed.length
    || result.linksAdded.length || result.linksRemoved.length) {
    await saveBase(path, base)
    invalidate(cwd)
  }
  return result
```

**依据 7 · 源码核查**：[lib/outline.js:183-195](https://github.com/NeoHotaru/dsh-knowledge-canvas/blob/b14f1ea26af5a4edfc5fa1e414f48ba7e320a425/lib/outline.js#L183-L195)

全文提纲写出未审核标记。

<details>
<summary>查看原文（13行）</summary>

```text
  const walk = (parent, depth) => {
    for (const node of children.get(parent) || []) {
      if (node.change === 'removed') continue
      const when = ageOf(node.at)
      // The review marker goes in, because full injection is the mode where it matters most: the bodies are
      // all present, so the only thing the reader still cannot see is which of them the user has not looked
      // at yet. Without it the richer mode answers a strictly smaller set of questions than the index does —
      // a test session found exactly that, and it is not a trade anyone chose.
      const mark = node.change && CHANGE_LABEL[node.change] ? '  [' + CHANGE_LABEL[node.change] + ']' : ''
      out.push('  '.repeat(depth) + '## ' + node.title + '  (' + node.id + ')' + mark
        + (when ? '  (' + when + ')' : ''))
      if (node.body && node.body.trim()) out.push(node.body.trim())
      out.push('')
```

</details>

**依据 8 · 源码核查**：[lib/outline.js:236-245](https://github.com/NeoHotaru/dsh-knowledge-canvas/blob/b14f1ea26af5a4edfc5fa1e414f48ba7e320a425/lib/outline.js#L236-L245)

简要提纲保留标记。

<details>
<summary>查看原文（10行）</summary>

```text
 * One node as a single line: id, title, review mark, and the trigger when it has one.
 *
 * Shared with `describeNode` in the store. The two used to build this line independently, which is the shape
 * of mistake `o31` is about: two renderings of the same thing, each free to forget a field. The core lives
 * here; the outline adds the timestamp and the missing-trigger mark on top, visibly, at its own call site.
 */
export function briefOf(node) {
  const flag = node.change ? `  [${CHANGE_LABEL[node.change] || node.change}]` : ''
  const gist = gistOf(node.body)
  return `${node.id}  ${node.title}${flag}${gist ? ' — ' + gist : ''}`
```

</details>

#### 缺口

- 真实 Host 如何呈现合成来源、模型是否误读以及重启后标记恢复均未执行。
  **影响**：不能因消息 role 或标记已审推断现场身份、命令许可或数据效果。
  **进一步探讨**：只在隔离样本检查来源与未审核状态：用中性文本比对用户消息和插件补充，再测试标记清除后原文、会话和落盘一致。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 什么时候值得把普通工程笔记组织为这棵树？

**研究主题**：效果与总成本、新假设与验证、采用判断

#### 完整回答

未验证假设：明确适用条件能减少反复指路时间。首次整理合成规则和工作区；持续写触发器、审模型改动和清理冲突；失败换回版本内规范人工定位。对比时间、无关注入和漏查，均未测量。

#### 证据与依据

**依据 1 · 作者声明**：[README.zh.md:38-62](https://github.com/NeoHotaru/dsh-knowledge-canvas/blob/b14f1ea26af5a4edfc5fa1e414f48ba7e320a425/README.zh.md#L38-L62)

作者描述作者维护和观察。

<details>
<summary>查看原文（25行）</summary>

````text
### 一、触发器行，而不是向量索引

每个节点正文的**最后一行**写它什么时候适用：

```
什么时候该想起它：<这个节点适用的情形>
```

按需模式下，系统提示携带标题、层级和触发器等索引信息，正文由模型调用工具读取；全文模式则会注入正文。触发器的作用是：

- **没有嵌入、没有向量库、没有相似度阈值。** 检索是模型在判断，而它判断的依据是一句人写的话
- **一个节点能不能被找到，取决于写它的人有没有说清"什么时候"。** 这就是全部的赌注：知识库难的不是存，是**被查阅**；而被查阅是写法的性质
- **没写的节点会被标出来。** 索引里显示 `（无触发器）`，而写工具在你写下的那一刻就告诉你 —— 因为一个全是找不到的节点的库，看起来和一个健康的库一模一样

### 二、索引是一棵树，不是一堆片段

父子关系本身是信息 ——"这条属于那个主题"。索引按层级展开，所以模型读到的是一套结构，而不是一把碎片。一个全是平级的库也是好库；而一个什么都不挂在任何东西下面的库，通常是失误。

### 三、审核标记在每一种模式下都保留

模型做的每处改动带 `[新增]` / `[修改]` / `[已废弃]`，直到你审过。**全文注入时也保留** —— 而那正是最容易丢的地方，也确实丢过：一个测试会话发现它分不出哪些段落还没被审。

### 四、它会告诉你到底有没有用

`report-kb-use.mjs` 读插件的 `activity.log`，回答：这个会话里读了几次、写了几次、以及第一次写入之前有没有读过。上面"问题"里那个数字就是这么来的 —— 也是这个插件不声称任何它没量过的东西的原因。
````

</details>

**依据 2 · 源码核查**：[index.js:191-219](https://github.com/NeoHotaru/dsh-knowledge-canvas/blob/b14f1ea26af5a4edfc5fa1e414f48ba7e320a425/index.js#L191-L219)

可验证开关。

<details>
<summary>查看原文（29行）</summary>

```text
    ctx.on('tools/post-execute', async (exec, result, next) => {
      // Let the rest of the chain run first: the note belongs after whatever the tool itself reported.
      const downstream = typeof next === 'function' ? await next() : result
      try {
        const hit = ruleFor(describeArgs([exec]))
        if (!hit) return downstream
        // The switch for comparing two runs that differ in exactly one thing. Checked per call, so dropping
        // the sentinel file changes the next call rather than the next boot.
        if (notesDisabled(workspaceOf(hit.path))) {
          log('inject: suppressed by the sentinel for ' + hit.path)
          return downstream
        }
        const note = noteForRule(hit)
        if (!note) return downstream
        const message = {
          id: 'kb-note-' + Date.now().toString(36) + '-' + Math.random().toString(36).slice(2, 8),
          role: 'user',
          content: [{ type: 'text', text: note }],
          source: { kind: 'dsh-knowledge-tree' },
        }
        log('inject: attached ' + hit.rule.nodes.join('+') + ' to ' + exec.name + ' of ' + hit.path)
        return {
          ...downstream,
          additionalContexts: [message, ...(downstream && downstream.additionalContexts) || []],
        }
      } catch (error) {
        // A failure here must never break the tool call it was decorating.
        log('inject: could not attach the note: ' + describeError(error))
        return downstream
```

</details>

#### 缺口

- 尚无复用增益、编辑量和恢复耗时实测。
  **影响**：无法保证取代版本化工程规则。
  **进一步探讨**：用同一合成仓库对照工作区开关前后的相关与不相关调用。

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)
