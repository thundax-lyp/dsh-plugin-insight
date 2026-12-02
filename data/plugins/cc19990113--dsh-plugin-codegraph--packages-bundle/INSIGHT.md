# DSH Codegraph Bundle

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

源码版本：[ef52614](https://github.com/CC19990113/dsh-plugin-codegraph/tree/ef5261497ba056efe379e3a3375c620d56c83fca/packages/bundle)

<!-- BEGIN META -->
[![GitHub ★ 22](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=22&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/CC19990113/dsh-plugin-codegraph) [![npm 30d 5,180](https://img.shields.io/static/v1?label=npm+30d&message=5%2C180&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-plugin-codegraph) [![最新发布 2026-11-09](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-09&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-plugin-codegraph)
<!-- END META -->

> **功能**：装配代码图索引、查询及 DSH 工具，用于定位声明、调用与影响范围。

> **亮点**：[Q01](#research-q01) 在支持语言的已索引快照中查结构边

> **主要限制**：[Q02](#research-q02) 索引新鲜度和语言覆盖决定答案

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
  - [Q01 · 改代码前如何查关联，跟全文搜索有何差异？](#detail-section-11)
  - [Q02 · 索引更新和停止各受哪些边界影响？](#detail-section-12)
  - [Q03 · 怎样衡量能否替代部分手工定位？](#detail-section-13)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：[Q01](#research-q01) 修改前定位跨文件符号和关联

全文搜索并逐文件阅读

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 模型工具 | 图谱查询和建图 | Bundle 是装配层；其他路径只用于核依赖能力 |
| 后台 | 支持时托管索引作业 | Bundle 是装配层；其他路径只用于核依赖能力 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| DSH Host 与分拆的图组件 | 是 | 组合存储、索引和查询 | 保持全文查找 |
| 有索引支持的项目语言 | 是 | 产生关系快照 | 以源码手工查证 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 观察 | 用小型公开工程比对图与手工调用链 | 与旧路径结果一致 |
| 退出 | 比对同一公开项目的一组定位任务 | 原流程可继续 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 试用 | 一份公开小型项目和索引工时 | 环境核对和对照 | 实际投入未测 |
| 退出 | 停用 Bundle 并检查所生成索引 | 恢复及核对 | 实际耗时未测 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 实际增量 | 在支持语言的已索引快照中查结构边 | 任务收益及频率 |
| 退出 | 源码路径可查 | 实测恢复成本 |

> **思考**：[Q02](#research-q02) 索引新鲜度和语言覆盖决定答案

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01) 在支持语言的已索引快照中查结构边

服务装配独立图存储、索引器和模型查询

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q02](#research-q02) 索引新鲜度和语言覆盖决定答案

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q03](#research-q03) 比对同一公开项目的一组定位任务

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定源码核查，真实宿主及用户任务未验。

- 已检查：作者 README、包清单、源码路径 packages/bundle/cordis.patch.yml、packages/bundle/package.json、packages/service/src/index.ts、packages/tool/src/index.ts 及固定范围 inventory；组件：packages/bundle。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定根插件的正常授权使用。
- 下一步：仅固定源码静读。

**分析版本**

- **仓库**：[CC19990113/dsh-plugin-codegraph](https://github.com/CC19990113/dsh-plugin-codegraph)
- **版本号**：0.6.5（[固定提交 ef52614](https://github.com/CC19990113/dsh-plugin-codegraph/tree/ef5261497ba056efe379e3a3375c620d56c83fca)）
- **版本日期**：2026-11-09（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q03](#research-q03) 大型项目的多次关系查询可以减少人工查找

仅固定源码静读。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|

</details>

**活跃度**

[![Issue 未关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/CC19990113/dsh-plugin-codegraph/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 1](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=1&color=737b86&logo=github)](https://github.com/CC19990113/dsh-plugin-codegraph/issues?q=is%3Aissue+created%3A2026-11-02T06%3A20%3A43.774Z..2026-12-02T06%3A20%3A43.774Z) [![近30天关闭 2](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=2&color=737b86&logo=github)](https://github.com/CC19990113/dsh-plugin-codegraph/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-02T06%3A20%3A43.774Z..2026-12-02T06%3A20%3A43.774Z)



统计日期：2026-12-02。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：初次研究固定 ef5261497ba056efe379e3a3375c620d56c83fca，核对任务增量、采用边界和回退。

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 改代码前如何查关联，跟全文搜索有何差异？

**研究主题**：场景与需求、贡献与相对优势、功能与机制

#### 完整回答

Bundle 组合服务、图查询、索引及工具包。索引建成后，Agent 在当前或明确指定的项目中用符号、调用、影响关系定位代码。相对文字查找，可识别已索引声明；结果受支持语言与快照新鲜度约束。

#### 证据与依据

**依据 1 · 源码核查**：[packages/bundle/cordis.patch.yml:10-31](https://github.com/CC19990113/dsh-plugin-codegraph/blob/ef5261497ba056efe379e3a3375c620d56c83fca/packages/bundle/cordis.patch.yml#L10-L31)

Bundle 只组合服务、读写提供者和工具

<details>
<summary>查看原文（22行）</summary>

```text
- insert:
    # Service Definition: publishes ctx.codegraph, the store/indexer registries,
    # and the eight normalized graph queries. Carries no store of its own.
    - id: codegraph
      name: 'dsh-plugin-codegraph-service'

    # Service Provider (read): serves queries from .codegraph/codegraph.db.
    # Claims a project root only when that file already exists.
    - id: codegraph-sqlite
      name: 'dsh-plugin-codegraph-sqlite'

    # Service Provider (write): builds that same schema-v4 file with
    # web-tree-sitter. Registers ONLY an indexer, never a store, so the seam's
    # one-claimant-per-root rule stays intact.
    - id: codegraph-tree-sitter
      name: 'dsh-plugin-codegraph-tree-sitter'

    # Consumer: the model-facing `codegraph` and `codegraph_index` tools plus
    # their system-prompt section, the `/codegraph` command, and the small HTTP
    # surface the settings panel reads.
    - id: codegraph-tool
      name: 'dsh-plugin-codegraph-tool'
```

</details>

**依据 2 · 源码核查**：[packages/tool/src/index.ts:300-342](https://github.com/CC19990113/dsh-plugin-codegraph/blob/ef5261497ba056efe379e3a3375c620d56c83fca/packages/tool/src/index.ts#L300-L342)

挂载查图与索引工具

<details>
<summary>查看原文（43行）</summary>

```text
  ctx.tools.register(defineTool({
    name: 'codegraph',
    description:
      'Query a pre-built index of the workspace\'s declarations and their relationships. Find where a symbol is declared, what calls it, what it calls, what a change to it can affect, and how one symbol reaches another. More precise than text search: it matches declarations, not occurrences in comments or strings. Answers reflect the last time the workspace was indexed.',
    parameters: CODEGRAPH_PARAMETERS,
    output: {
      schema: CODEGRAPH_OUTPUT_SCHEMA,
      render: (_args, value) => [{ type: 'text', text: renderCodegraph(value) }],
    },
    timeoutMs: resolved.timeoutMs,
    async execute(args, exec) {
      updateChecker?.noteToolUse(agentIdOf(exec))
      noteStructureToolUse(structureHintState, exec)
      return run(ctx, resolved, args, exec)
    },
    presentCall: args => ({
      card: 'generic' as const,
      title: callTitle(args),
      kind: 'search' as const,
      rawInput: args,
    }),
  }))

  ctx.tools.register(defineTool({
    name: 'codegraph_index',
    description:
      'Build or refresh the codegraph index for a workspace, so the codegraph tool can answer. Indexing a large workspace can take minutes, so this runs on its own timeout budget, separate from codegraph\'s query operations. A large run may be handed to a background job and answer immediately with that job\'s id; read its report with job_output.',
    parameters: CODEGRAPH_INDEX_PARAMETERS,
    output: {
      schema: CODEGRAPH_OUTPUT_SCHEMA,
      render: (_args, value) => [{ type: 'text', text: renderCodegraph(value) }],
    },
    timeoutMs: resolved.indexTimeoutMs,
    async execute(args, exec) {
      updateChecker?.noteToolUse(agentIdOf(exec))
      noteStructureToolUse(structureHintState, exec)
      return runIndex(ctx, resolved, args, exec)
    },
    presentCall: args => ({
      card: 'generic' as const,
      title: args.project_path === undefined ? 'codegraph_index' : `codegraph_index ${args.project_path}`,
      kind: 'search' as const,
      rawInput: args,
```

</details>

**依据 3 · 源码核查**：[packages/tool/src/index.ts:211-229](https://github.com/CC19990113/dsh-plugin-codegraph/blob/ef5261497ba056efe379e3a3375c620d56c83fca/packages/tool/src/index.ts#L211-L229)

从当前工作区或明确项目选索引

<details>
<summary>查看原文（19行）</summary>

```text
export function projectRoot(args: CodegraphToolArgs, exec: ToolExecution): string {
  return resolvedProjectRoot(args.project_path, exec)
}

/**
 * Shared root-resolution logic behind {@link projectRoot} and the index tool's own argument shape.
 * @param explicit - the model's `project_path`, if given.
 * @param exec - the tool-execution context; only its optional `agent` is read.
 * @returns the absolute project root.
 */
function resolvedProjectRoot(explicit: string | undefined, exec: ToolExecution): string {
  if (explicit !== undefined && explicit.trim() !== '') return explicit
  const sessionCwd = exec.agent?.session.header.cwd
  if (sessionCwd === undefined) {
    throw new CodegraphError(
      'the codegraph tool requires a session workspace or an explicit project_path',
      'CODEGRAPH_WORKSPACE_REQUIRED',
    )
  }
```

</details>

#### 缺口

- 真实项目语言覆盖与边关系准确率
  **影响**：决定能否据此评估改动
  **进一步探讨**：用小型公开工程比对图与手工调用链

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 索引更新和停止各受哪些边界影响？

**研究主题**：工程质量与复用、依赖、兼容与流程、缺陷与关键质疑

#### 完整回答

发布子包负责装配。具体读和写来自注册的分立提供者；图查询依赖工作区已有索引。对较大的索引任务，宿主有作业接口时可托管后台，返回作业仍要等结束和核最后报告。取消或停用后单独核索引数据。

#### 证据与依据

**依据 1 · 源码核查**：[packages/bundle/cordis.patch.yml:10-31](https://github.com/CC19990113/dsh-plugin-codegraph/blob/ef5261497ba056efe379e3a3375c620d56c83fca/packages/bundle/cordis.patch.yml#L10-L31)

Bundle 只组合服务、读写提供者和工具

<details>
<summary>查看原文（22行）</summary>

```text
- insert:
    # Service Definition: publishes ctx.codegraph, the store/indexer registries,
    # and the eight normalized graph queries. Carries no store of its own.
    - id: codegraph
      name: 'dsh-plugin-codegraph-service'

    # Service Provider (read): serves queries from .codegraph/codegraph.db.
    # Claims a project root only when that file already exists.
    - id: codegraph-sqlite
      name: 'dsh-plugin-codegraph-sqlite'

    # Service Provider (write): builds that same schema-v4 file with
    # web-tree-sitter. Registers ONLY an indexer, never a store, so the seam's
    # one-claimant-per-root rule stays intact.
    - id: codegraph-tree-sitter
      name: 'dsh-plugin-codegraph-tree-sitter'

    # Consumer: the model-facing `codegraph` and `codegraph_index` tools plus
    # their system-prompt section, the `/codegraph` command, and the small HTTP
    # surface the settings panel reads.
    - id: codegraph-tool
      name: 'dsh-plugin-codegraph-tool'
```

</details>

**依据 2 · 源码核查**：[packages/service/src/index.ts:182-217](https://github.com/CC19990113/dsh-plugin-codegraph/blob/ef5261497ba056efe379e3a3375c620d56c83fca/packages/service/src/index.ts#L182-L217)

读写提供者分别登记和撤销

<details>
<summary>查看原文（36行）</summary>

```text
  registerStore(provider: CodegraphStoreProvider): () => void {
    const id = provider.id
    if (id.trim() === '') {
      throw new CodegraphError('a code-graph store id must be a non-empty string', 'CODEGRAPH_INVALID_PROVIDER')
    }
    if (this.stores.has(id)) {
      throw new CodegraphError(`a code-graph store with id "${id}" is already registered`, 'CODEGRAPH_CONFLICT')
    }

    const dispose = this.ctx.effect(function* (this: Codegraph) {
      this.stores.set(id, provider)
      yield () => {
        this.stores.delete(id)
      }
    }.bind(this), 'codegraph.registerStore()')
    // ctx.effect's disposer returns Promise<void>; our disposer API is synchronous
    // fire-and-forget — discard the (always-resolved) promise.
    return () => void dispose()
  }

  registerIndexer(provider: CodegraphIndexer): () => void {
    const id = provider.id
    if (id.trim() === '') {
      throw new CodegraphError('a code-graph indexer id must be a non-empty string', 'CODEGRAPH_INVALID_PROVIDER')
    }
    if (this.indexers.has(id)) {
      throw new CodegraphError(`a code-graph indexer with id "${id}" is already registered`, 'CODEGRAPH_CONFLICT')
    }

    const dispose = this.ctx.effect(function* (this: Codegraph) {
      this.indexers.set(id, provider)
      yield () => {
        this.indexers.delete(id)
      }
    }.bind(this), 'codegraph.registerIndexer()')
    return () => void dispose()
```

</details>

**依据 3 · 源码核查**：[packages/tool/src/index.ts:459-477](https://github.com/CC19990113/dsh-plugin-codegraph/blob/ef5261497ba056efe379e3a3375c620d56c83fca/packages/tool/src/index.ts#L459-L477)

后台可用时拆为索引作业

<details>
<summary>查看原文（19行）</summary>

```text
 * cannot start a job — no registry in the composition, no owning agent, a workspace still small, a
 * refusal from the registry — falls through to the synchronous run, so the tool's answer never depends
 * on a host feature being present.
 * @param ctx - the plugin context.
 * @param config - the resolved plugin configuration.
 * @param args - the index tool's validated arguments.
 * @param exec - the tool-execution context.
 * @returns the index operation's canonical value: a started job, or the finished run's report.
 */
async function runIndex(
  ctx: Context,
  config: ResolvedConfig,
  args: CodegraphIndexToolArgs,
  exec: ToolExecution,
): Promise<CodegraphToolValue> {
  const root = resolvedProjectRoot(args.project_path, exec)
  const jobId = startBackgroundIndex(ctx, config, root, exec)
  if (jobId !== undefined) {
    return { operation: 'index', project_path: root, status: 'started', job_id: jobId }
```

</details>

#### 缺口

- 索引作业资源、更新和停止后残留
  **影响**：影响大型工程的日常采用
  **进一步探讨**：在公开样例工程查看建图后结果与清理成本

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 怎样衡量能否替代部分手工定位？

**研究主题**：效果与总成本、采用判断、新假设与验证

#### 完整回答

建议频繁追查跨文件符号的开发者先观察。相较全文查找，索引提供声明和调用关系，可先用它缩小阅读范围。若关系不完整、索引过时或更新成本超过手工查找，停用整套装配、按工作区检查索引并回到现有工具。

#### 证据与依据

**依据 1 · 源码核查**：[packages/bundle/cordis.patch.yml:10-31](https://github.com/CC19990113/dsh-plugin-codegraph/blob/ef5261497ba056efe379e3a3375c620d56c83fca/packages/bundle/cordis.patch.yml#L10-L31)

Bundle 只组合服务、读写提供者和工具

<details>
<summary>查看原文（22行）</summary>

```text
- insert:
    # Service Definition: publishes ctx.codegraph, the store/indexer registries,
    # and the eight normalized graph queries. Carries no store of its own.
    - id: codegraph
      name: 'dsh-plugin-codegraph-service'

    # Service Provider (read): serves queries from .codegraph/codegraph.db.
    # Claims a project root only when that file already exists.
    - id: codegraph-sqlite
      name: 'dsh-plugin-codegraph-sqlite'

    # Service Provider (write): builds that same schema-v4 file with
    # web-tree-sitter. Registers ONLY an indexer, never a store, so the seam's
    # one-claimant-per-root rule stays intact.
    - id: codegraph-tree-sitter
      name: 'dsh-plugin-codegraph-tree-sitter'

    # Consumer: the model-facing `codegraph` and `codegraph_index` tools plus
    # their system-prompt section, the `/codegraph` command, and the small HTTP
    # surface the settings panel reads.
    - id: codegraph-tool
      name: 'dsh-plugin-codegraph-tool'
```

</details>

**依据 2 · 源码核查**：[packages/tool/src/index.ts:300-342](https://github.com/CC19990113/dsh-plugin-codegraph/blob/ef5261497ba056efe379e3a3375c620d56c83fca/packages/tool/src/index.ts#L300-L342)

挂载查图与索引工具

<details>
<summary>查看原文（43行）</summary>

```text
  ctx.tools.register(defineTool({
    name: 'codegraph',
    description:
      'Query a pre-built index of the workspace\'s declarations and their relationships. Find where a symbol is declared, what calls it, what it calls, what a change to it can affect, and how one symbol reaches another. More precise than text search: it matches declarations, not occurrences in comments or strings. Answers reflect the last time the workspace was indexed.',
    parameters: CODEGRAPH_PARAMETERS,
    output: {
      schema: CODEGRAPH_OUTPUT_SCHEMA,
      render: (_args, value) => [{ type: 'text', text: renderCodegraph(value) }],
    },
    timeoutMs: resolved.timeoutMs,
    async execute(args, exec) {
      updateChecker?.noteToolUse(agentIdOf(exec))
      noteStructureToolUse(structureHintState, exec)
      return run(ctx, resolved, args, exec)
    },
    presentCall: args => ({
      card: 'generic' as const,
      title: callTitle(args),
      kind: 'search' as const,
      rawInput: args,
    }),
  }))

  ctx.tools.register(defineTool({
    name: 'codegraph_index',
    description:
      'Build or refresh the codegraph index for a workspace, so the codegraph tool can answer. Indexing a large workspace can take minutes, so this runs on its own timeout budget, separate from codegraph\'s query operations. A large run may be handed to a background job and answer immediately with that job\'s id; read its report with job_output.',
    parameters: CODEGRAPH_INDEX_PARAMETERS,
    output: {
      schema: CODEGRAPH_OUTPUT_SCHEMA,
      render: (_args, value) => [{ type: 'text', text: renderCodegraph(value) }],
    },
    timeoutMs: resolved.indexTimeoutMs,
    async execute(args, exec) {
      updateChecker?.noteToolUse(agentIdOf(exec))
      noteStructureToolUse(structureHintState, exec)
      return runIndex(ctx, resolved, args, exec)
    },
    presentCall: args => ({
      card: 'generic' as const,
      title: args.project_path === undefined ? 'codegraph_index' : `codegraph_index ${args.project_path}`,
      kind: 'search' as const,
      rawInput: args,
```

</details>

**依据 3 · 源码核查**：[packages/tool/src/index.ts:459-477](https://github.com/CC19990113/dsh-plugin-codegraph/blob/ef5261497ba056efe379e3a3375c620d56c83fca/packages/tool/src/index.ts#L459-L477)

后台可用时拆为索引作业

<details>
<summary>查看原文（19行）</summary>

```text
 * cannot start a job — no registry in the composition, no owning agent, a workspace still small, a
 * refusal from the registry — falls through to the synchronous run, so the tool's answer never depends
 * on a host feature being present.
 * @param ctx - the plugin context.
 * @param config - the resolved plugin configuration.
 * @param args - the index tool's validated arguments.
 * @param exec - the tool-execution context.
 * @returns the index operation's canonical value: a started job, or the finished run's report.
 */
async function runIndex(
  ctx: Context,
  config: ResolvedConfig,
  args: CodegraphIndexToolArgs,
  exec: ToolExecution,
): Promise<CodegraphToolValue> {
  const root = resolvedProjectRoot(args.project_path, exec)
  const jobId = startBackgroundIndex(ctx, config, root, exec)
  if (jobId !== undefined) {
    return { operation: 'index', project_path: root, status: 'started', job_id: jobId }
```

</details>

#### 缺口

- 真实代码导航节省与退出后的工作区文件
  **影响**：影响是否值得重复索引
  **进一步探讨**：比对同一公开项目的一组定位任务

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)
