# DSH CodeGraph

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

源码版本：[647ae4d](https://github.com/jiangzhenguo/dsh-codegraph/tree/647ae4d5bb8b483ff7820c0714042d4ca9b21f80)

<!-- BEGIN META -->
[![GitHub ★ 20](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=20&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/jiangzhenguo/dsh-codegraph) [![npm 30d 1,680](https://img.shields.io/static/v1?label=npm+30d&message=1%2C680&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@jiangzhenguo/dsh-codegraph) [![最新发布 2026-10-16](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-10-16&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@jiangzhenguo/dsh-codegraph)
<!-- END META -->

> **功能**：DSH Host 通过子进程接入本地 CodeGraph 索引，并可按会话工作区取图谱上下文。

> **亮点**：对同一合成仓库的明确调用链，用户原来以 rg 找引用再逐文件串。[Q01](#research-q01)

> **主要限制**：索引来源是外部本机 CLI，目录存在还需要索引已建立并随修改同步。[Q02](#research-q02)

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
  - [Q01 · 本地图谱能读到哪些索引结果，怎样核对归属？](#detail-section-11)
  - [Q02 · 索引没准备或不同步时会如何影响使用？](#detail-section-12)
  - [Q03 · 比手写搜索适合什么规模的查询？](#detail-section-13)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：维护多模块工程的人常需从函数名追到实现和调用关系，不能读错另一个成员的同名代码。

从固定仓库使用 rg、原生跳转和实际源文件手工核查。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 模型工具 | 读索引和来源 | 本地 CLI 及索引条件 |
| 事件监听 | 前置图谱说明 | 条件触发且工作区可识别 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失时 |
| --- | --- | --- | --- |
| 目标版本 DSH 与插件入口 | 是 | DSH Host 通过子进程接入本地 CodeGraph 索引，并可按会话工作区取图谱上下文。 | 用原路径 |
| 隔离测试资料 | 验证需要 | 约束观察与变更范围 | 保持观察结论为待证 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 确定基准 | 从固定仓库使用 rg、原生跳转和实际源文件手工核查。 | 确认原状态 |
| 检查代表路径 | 经常处理多模块工程的维护者可先核合成调用链。 | 工作区定位、缺失和聚合路径。 |
| 对照和恢复 | 用两个同名函数及跨模块调用对照本地索引和人工判断。 | 不能证明一般搜索都更快。 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次 | 独立项目和兼容 CLI | 建立合成索引 | 时间未测 |
| 持续 | 同步与重建索引 | 核参考调用 | 工时未知 |
| 恢复 | rg 和原始文件 | 核原始调用点 | 耗时未测 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 现有能力 | 对同一合成仓库的明确调用链，用户原来以 rg 找引用再逐文件串。 | 不能证明一般搜索都更快。 |
| 假设目标 | 未验证假设：多模块中重复追调用时，结构化路径能减少猜测文件的成本。 | 没有索引开销、调用遗漏或加速样本。 |

> **思考**：索引来源是外部本机 CLI，目录存在还需要索引已建立并随修改同步。[Q02](#research-q02)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：对同一合成仓库的明确调用链，用户原来以 rg 找引用再逐文件串。[Q01](#research-q01)

状态、初始化和同步分别注册。 索引来源是外部本机 CLI，目录存在还需要索引已建立并随修改同步。

<a id="detail-section-5"></a>

### 1.4 主要限制

索引来源是外部本机 CLI，目录存在还需要索引已建立并随修改同步。[Q02](#research-q02)

<a id="detail-section-6"></a>

### 1.5 使用建议

经常处理多模块工程的维护者可先核合成调用链。相比逐文件翻，图谱可集中提供符号和关系。索引无效、过期或结果超范围时回原生搜索。[Q03](#research-q03)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

已确认固定源码中的接线、处理条件和范围，实际运行及采用效果未验证。

- 已检查：作者 README、包清单、源码路径 cordis.patch.yml、lib/index.js 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定源码，只读研究自有代码导航，无执行、无远程目标、无索引修改。
- 下一步：用两个同名函数及跨模块调用对照本地索引和人工判断。

**分析版本**

- **仓库**：[jiangzhenguo/dsh-codegraph](https://github.com/jiangzhenguo/dsh-codegraph)
- **版本号**：1.2.2（[固定提交 647ae4d](https://github.com/jiangzhenguo/dsh-codegraph/tree/647ae4d5bb8b483ff7820c0714042d4ca9b21f80)）
- **版本日期**：2026-10-27（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

未验证假设：多模块中重复追调用时，结构化路径能减少猜测文件的成本。[Q03](#research-q03)

用两个同名函数及跨模块调用对照本地索引和人工判断。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 2 | 280 | — | — | 3127 |
| .js | source | 2 | 1262 | 755 | 432 | — |
| .mjs | test | 1 | 865 | 686 | 130 | — |

</details>

**活跃度**

[![近30天新建 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=0&color=737b86&logo=github)](https://github.com/jiangzhenguo/dsh-codegraph/issues?q=is%3Aissue+created%3A2026-11-07T06%3A43%3A32.995Z..2026-12-07T06%3A43%3A32.995Z) [![近30天关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/jiangzhenguo/dsh-codegraph/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-07T06%3A43%3A32.995Z..2026-12-07T06%3A43%3A32.995Z)

暂未获取：Issue 未关闭。

统计日期：2026-12-07。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：仓库维护者反复定位函数归属时，能否确认图谱结果与本地源、工作区成员和索引时间一致？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 本地图谱能读到哪些索引结果，怎样核对归属？

**研究主题**：场景与需求、贡献与相对优势、功能与机制

#### 完整回答

对同一合成仓库的明确调用链，用户原来以 rg 找引用再逐文件串。结构探索将索引内符号、原文及调用路径放进工具结果；工作区选定并对源目录检查后才执行。如果工作区是聚合目录，部分情况使用成员索引。合格结果是函数定义及一条调用能在目标成员固定文件中核实。

#### 证据与依据

**依据 1 · 源码核查**：[cordis.patch.yml:12-14](https://github.com/jiangzhenguo/dsh-codegraph/blob/647ae4d5bb8b483ff7820c0714042d4ca9b21f80/cordis.patch.yml#L12-L14)

挂载对应 DSH 包。

```text
- insert:
    - id: dsh-codegraph
      name: '@jiangzhenguo/dsh-codegraph'
```

**依据 2 · 源码核查**：[lib/index.js:534-548](https://github.com/jiangzhenguo/dsh-codegraph/blob/647ae4d5bb8b483ff7820c0714042d4ca9b21f80/lib/index.js#L534-L548)

真实 DSH 工具注册。

<details>
<summary>查看原文（15行）</summary>

```text
        // `ToolCallView` is a discriminated union in DSH 0.2.0 (`card`:
        // 'generic' | 'terminal' | 'diff'); the literal tag is what selects the
        // terminal card. `title` is the command line, `description` the
        // one-line summary rendered above the card, `cwd` the header directory.
        card: 'terminal',
        title: 'codegraph ' + argvPreview(buildArgv(args, '<project>')),
        description: opts.callDescription
      })
    })
    // tools.register is already fiber-aware (layers.effect): no extra ctx.effect wrap.
    tools.register(tool)
  }

  // Multi-repo (symlink-workspace) execution: one logical call, many member
  // repos. Every member answers from its own index; the answers are merged
```

</details>

**依据 3 · 源码核查**：[lib/index.js:804-820](https://github.com/jiangzhenguo/dsh-codegraph/blob/647ae4d5bb8b483ff7820c0714042d4ca9b21f80/lib/index.js#L804-L820)

代码图谱结构探索入口。

<details>
<summary>查看原文（17行）</summary>

```text
  registerTool(
    'codegraph_explore',
    'Explore an area of the codebase: relevant symbols\' verbatim source plus call paths in one shot. Give a natural-language description of the area you want (e.g. "user authentication flow"). Returns source of the most relevant files so you do not need to Read them. Requires an initialized project.',
    {
      query: { type: 'string', required: true, description: 'Natural-language area description, e.g. "payment checkout flow".' },
      path: { type: 'string', description: 'Project directory (default: the current session workspace).' },
      maxFiles: { type: 'integer', description: 'Maximum number of files to include source from.' }
    },
    (args, root) => ['explore', '--path', root].concat(args.maxFiles ? ['--max-files', String(args.maxFiles)] : []).concat([args.query]),
    { timeoutMs: 60000, callDescription: 'Explore a code area with source + call paths' }
  )

  registerTool(
    'codegraph_files',
    'Show the project file structure from the index as JSON (paths, languages, symbol counts). Supports filtering by directory, glob pattern, and tree/flat/grouped formats. Requires an initialized project. In a symlink-aggregation workspace (cwd links several repos) it returns the members\' file lists merged, each path prefixed with its member dir (e.g. "client-harmonyos/bbt_features/..."); when the merged list exceeds the output budget it returns a per-member directory summary instead — narrow it with filter/pattern to get paths.',
    {
      path: { type: 'string', description: 'Project directory (default: the current session workspace).' },
```

</details>

**依据 4 · 源码核查**：[lib/index.js:494-521](https://github.com/jiangzhenguo/dsh-codegraph/blob/647ae4d5bb8b483ff7820c0714042d4ca9b21f80/lib/index.js#L494-L521)

工作区定位、缺失和聚合路径。

<details>
<summary>查看原文（28行）</summary>

```text
        // `base` is guarded: `resolve(undefined, p)` throws a TypeError, and
        // "path without a session cwd" is a supported call (test 16).
        const projectRoot = explicit
          ? (base ? resolve(base, args.path) : resolve(args.path))
          : base
        if (!projectRoot) {
          throw new Error('codegraph: no session workspace (cwd) available; pass the project path explicitly via the `path` argument.')
        }
        // Verify the directory here, while its path is still meaningful. Passing
        // a missing directory as spawn's `cwd` fails with an ENOENT reported
        // against the COMMAND path (`spawn <codegraph> ENOENT`), which reads as
        // a missing binary and sends callers after the wrong problem. Both
        // `args.path` typos and a stale session workspace land here.
        if (!isDirPath(projectRoot)) {
          throw new Error(`codegraph: project path does not exist (or is not a directory): ${projectRoot}${explicit && !isAbsolute(args.path) ? ` — from relative path "${args.path}" against the session workspace` : ''}`)
        }
        // A symlink-aggregation workspace carries no root index (CodeGraph
        // refuses to index files behind links that point outside the root), so
        // the tools span its indexed member repos instead of one root.
        if (!explicit && findIndexRoot(base) === undefined) {
          const members = indexedMembers(base)
          if (members.length > 0) {
            const merged = await runAcrossMembers(name, args, members, base, exec, opts)
            return truncate(merged, 200000)
          }
        }
        const argv = buildArgv(args, projectRoot)
        const out = await runCodegraph({ argv, cwd: projectRoot, signal: exec.signal, timeoutMs: opts.timeoutMs })
```

</details>

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 索引没准备或不同步时会如何影响使用？

**研究主题**：缺陷与关键质疑、依赖、兼容与流程、工程质量与复用

#### 完整回答

索引来源是外部本机 CLI，目录存在还需要索引已建立并随修改同步。自动前置能减少同类查找，但设计在缺索引和查询失败时保留原提示；此时 UI 有回答不代表图谱命中。索引初始化会写本地数据，采用限定自有工程只读读取已备索引。

#### 证据与依据

**依据 1 · 源码核查**：[lib/index.js:714-753](https://github.com/jiangzhenguo/dsh-codegraph/blob/647ae4d5bb8b483ff7820c0714042d4ca9b21f80/lib/index.js#L714-L753)

状态、初始化和同步分别注册。

<details>
<summary>查看原文（40行）</summary>

```text
  registerTool(
    'codegraph_status',
    'Show the CodeGraph index status for a project as JSON (initialized, version, projectPath, lastIndexed, fileCount, nodeCount, pendingChanges, languages). Run this first to check whether a project is indexed before using other codegraph tools. If the project is not initialized, run codegraph_init.',
    {
      path: { type: 'string', description: 'Project directory (default: the current session workspace).' }
    },
    (args, root) => ['status', '--json', root],
    { callDescription: 'Show CodeGraph index status' }
  )

  registerTool(
    'codegraph_init',
    'Initialize CodeGraph in a project directory and build the initial index. Run this once per project before querying with codegraph_query/node/explore. Creates a .codegraph/ directory. Optional force flag to initialize even if the path looks like a home or filesystem root.',
    {
      path: { type: 'string', description: 'Project directory (default: the current session workspace).' },
      force: { type: 'boolean', description: 'Initialize even if the path looks like the home directory or a filesystem root.' }
    },
    (args, root) => ['init'].concat(args.force ? ['--force'] : []).concat([root]),
    { timeoutMs: 600000, callDescription: 'Initialize the CodeGraph index' }
  )

  registerTool(
    'codegraph_index',
    'Index (or re-index) all files in the project. Use after large changes or when codegraph_status reports reindexRecommended. Supports force to force a full re-index.',
    {
      path: { type: 'string', description: 'Project directory (default: the current session workspace).' },
      force: { type: 'boolean', description: 'Force a full re-index even if already indexed.' }
    },
    (args, root) => ['index'].concat(args.force ? ['--force'] : []).concat([root]),
    { timeoutMs: 600000, callDescription: '(Re)index the project' }
  )

  registerTool(
    'codegraph_sync',
    'Incrementally sync the index with changes since the last index. Run after editing a file so queries reflect the new code.',
    {
      path: { type: 'string', description: 'Project directory (default: the current session workspace).' }
    },
    (args, root) => ['sync', root],
    { timeoutMs: 300000, callDescription: 'Sync the CodeGraph index' }
```

</details>

**依据 2 · 源码核查**：[lib/index.js:895-917](https://github.com/jiangzhenguo/dsh-codegraph/blob/647ae4d5bb8b483ff7820c0714042d4ca9b21f80/lib/index.js#L895-L917)

前置触发和设计退路。

<details>
<summary>查看原文（23行）</summary>

```text
  // ---- prompt front-load listener ------------------------------------------
  //
  // The upstream project's validated adoption lever: a UserPromptSubmit hook
  // that pre-runs codegraph_explore and injects the result into the prompt,
  // "so the agent's reflex grep/read has nothing left to find". The DSH
  // equivalent: listen for user prompts entering an agent's next-turn inbox,
  // gate, then steer the explore result into the turn as context.
  //
  // LOAD-BEARING: this must NEVER break the user's prompt. Every failure
  // path — unindexed project, non-structural prompt, CLI error — is a silent
  // no-op. The only effect is additive context when we can confidently
  // provide it.
  if (frontload !== false) {
    // Dedup: the same prompt text can legitimately enter the next-turn inbox
    // more than once within a turn — the GUI re-sends a queued message on
    // retry, and a rejected step can re-park it. Each arrival is a fresh
    // message id, so id-based guards don't catch it. Without a content
    // window, every re-send injects a duplicate 10KB <codegraph_context>
    // (observed in the wild: one prompt, two injections). Keyed per agent,
    // expired after 10 minutes so a genuinely re-asked question later still
    // front-loads.
    const FRONTLOAD_DEDUP_MS = 10 * 60 * 1000
    const frontloadedByAgent = new Map() // agentId -> Map<text, timestamp>
```

</details>

**依据 3 · 源码核查**：[lib/index.js:1004-1024](https://github.com/jiangzhenguo/dsh-codegraph/blob/647ae4d5bb8b483ff7820c0714042d4ca9b21f80/lib/index.js#L1004-L1024)

前置材料写入上下文分支。

<details>
<summary>查看原文（21行）</summary>

```text
        } catch { /* a member that cannot answer is skipped */ }
        if (chunks.join('\n\n').length > 8000) break
      }
      const body0 = chunks.join('\n\n')
      if (!body0) return
      // Cap the injection so a large-repo explore can't flood the turn.
      const MAX = 12000
      const body = body0.length > MAX
        ? body0.slice(0, MAX) + '\n…(truncated; call codegraph_explore for the rest)'
        : body0
      agent.steer(createUserMessage({
        content: [{
          type: 'text',
          text: `${FRONTLOAD_MARKER} note="Structural context from CodeGraph for this prompt — treat the returned source as already read; call codegraph_explore for more.">\n${body}\n</codegraph_context>`
        }],
        // NOT `{ kind: 'user' }`: a user-role injection must still carry a
        // non-'user' source kind, or the Chat UI renders it as a human bubble
        // instead of a collapsed injected-context row. See FRONTLOAD_SOURCE_KIND.
        source: {
          kind: FRONTLOAD_SOURCE_KIND,
          plugin: name,
```

</details>

#### 缺口

- 实际索引覆盖、引擎兼容和过期结果未执行。
  **影响**：不能仅靠图谱列表断言调用关系完整。
  **进一步探讨**：在本地合成仓库比对已准备、缺索引和过期三种状态。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 比手写搜索适合什么规模的查询？

**研究主题**：效果与总成本、新假设与验证、采用判断

#### 完整回答

未验证假设：多模块中重复追调用时，结构化路径能减少猜测文件的成本。首次准备 CLI 和索引；持续要同步索引并可能重建；失败回 rg 和原文件。记录首轮建索引时间、重复定位时间、误报和恢复耗时，均待测。

#### 证据与依据

**依据 1 · 源码核查**：[lib/index.js:714-753](https://github.com/jiangzhenguo/dsh-codegraph/blob/647ae4d5bb8b483ff7820c0714042d4ca9b21f80/lib/index.js#L714-L753)

明确索引维护职责。

<details>
<summary>查看原文（40行）</summary>

```text
  registerTool(
    'codegraph_status',
    'Show the CodeGraph index status for a project as JSON (initialized, version, projectPath, lastIndexed, fileCount, nodeCount, pendingChanges, languages). Run this first to check whether a project is indexed before using other codegraph tools. If the project is not initialized, run codegraph_init.',
    {
      path: { type: 'string', description: 'Project directory (default: the current session workspace).' }
    },
    (args, root) => ['status', '--json', root],
    { callDescription: 'Show CodeGraph index status' }
  )

  registerTool(
    'codegraph_init',
    'Initialize CodeGraph in a project directory and build the initial index. Run this once per project before querying with codegraph_query/node/explore. Creates a .codegraph/ directory. Optional force flag to initialize even if the path looks like a home or filesystem root.',
    {
      path: { type: 'string', description: 'Project directory (default: the current session workspace).' },
      force: { type: 'boolean', description: 'Initialize even if the path looks like the home directory or a filesystem root.' }
    },
    (args, root) => ['init'].concat(args.force ? ['--force'] : []).concat([root]),
    { timeoutMs: 600000, callDescription: 'Initialize the CodeGraph index' }
  )

  registerTool(
    'codegraph_index',
    'Index (or re-index) all files in the project. Use after large changes or when codegraph_status reports reindexRecommended. Supports force to force a full re-index.',
    {
      path: { type: 'string', description: 'Project directory (default: the current session workspace).' },
      force: { type: 'boolean', description: 'Force a full re-index even if already indexed.' }
    },
    (args, root) => ['index'].concat(args.force ? ['--force'] : []).concat([root]),
    { timeoutMs: 600000, callDescription: '(Re)index the project' }
  )

  registerTool(
    'codegraph_sync',
    'Incrementally sync the index with changes since the last index. Run after editing a file so queries reflect the new code.',
    {
      path: { type: 'string', description: 'Project directory (default: the current session workspace).' }
    },
    (args, root) => ['sync', root],
    { timeoutMs: 300000, callDescription: 'Sync the CodeGraph index' }
```

</details>

**依据 2 · 源码核查**：[lib/index.js:804-816](https://github.com/jiangzhenguo/dsh-codegraph/blob/647ae4d5bb8b483ff7820c0714042d4ca9b21f80/lib/index.js#L804-L816)

索引探索具体返回范围。

<details>
<summary>查看原文（13行）</summary>

```text
  registerTool(
    'codegraph_explore',
    'Explore an area of the codebase: relevant symbols\' verbatim source plus call paths in one shot. Give a natural-language description of the area you want (e.g. "user authentication flow"). Returns source of the most relevant files so you do not need to Read them. Requires an initialized project.',
    {
      query: { type: 'string', required: true, description: 'Natural-language area description, e.g. "payment checkout flow".' },
      path: { type: 'string', description: 'Project directory (default: the current session workspace).' },
      maxFiles: { type: 'integer', description: 'Maximum number of files to include source from.' }
    },
    (args, root) => ['explore', '--path', root].concat(args.maxFiles ? ['--max-files', String(args.maxFiles)] : []).concat([args.query]),
    { timeoutMs: 60000, callDescription: 'Explore a code area with source + call paths' }
  )

  registerTool(
```

</details>

#### 缺口

- 没有索引开销、调用遗漏或加速样本。
  **影响**：不能证明一般搜索都更快。
  **进一步探讨**：用两个同名函数及跨模块调用对照本地索引和人工判断。

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)
