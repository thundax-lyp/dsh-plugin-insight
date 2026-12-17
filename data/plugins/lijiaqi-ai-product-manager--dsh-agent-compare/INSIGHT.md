# DSH Agent Compare

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

源码版本：[30ef340](https://github.com/lijiaqi-AI-Product-Manager/dsh-agent-compare/tree/30ef340bf09f06aa16b68e8dfb463c203f8c652a)

<!-- BEGIN META -->
[![GitHub ★ 585](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=585&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/lijiaqi-AI-Product-Manager/dsh-agent-compare) [![npm 30d 515,525](https://img.shields.io/static/v1?label=npm+30d&message=515%2C525&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-agent-compare) [![最新发布 2026-12-15](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-15&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-agent-compare)
<!-- END META -->

> **功能**：对同一任务生成多份候选，支持盲选、揭晓及文件交接。

> **亮点**：把共用验收与分阶段揭晓结合，允许先评价产物再看实现。[Q01](#research-q01)

> **主要限制**：大补丁可能被截断，撤销也会保留后续编辑冲突。[Q02](#research-q02)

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
  - [Q01 · 盲选时哪些证据可见？](#detail-section-11)
  - [Q02 · 为何选中后还要核对文件？](#detail-section-12)
  - [Q03 · 怎样评价盲选的价值？](#detail-section-13)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：开发者希望先看结果再审查不同实现。[Q01](#research-q01)

手工分开生成时要自行保持验收条件一致。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 盲选 | 先看产物 | 揭晓后审补丁 |
| 采用 | 交接文件 | 后续编辑需处理 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| 兼容宿主 | 必需 | 启动 | 不能比较 |
| Git 仓库 | 代码模式必需 | 快照 | 无法核对基线 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 准备 | 记录原始文件 | 核对脏状态 |
| 比较 | 先选后读差异 | 检查截断 |
| 退出 | 复核恢复路径 | 手工处理冲突 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次使用 | 副本磁盘 | 定验收条件 | 规模未知 |
| 持续使用 | 多次推理 | 审查 | 随候选数变化 |
| 失败恢复 | 快照资源 | 解决冲突 | 耗时未知 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 可比性 | 共用条件 | 选择质量 |
| 恢复 | 路径回查 | 外部影响 |

> **思考**：大补丁可能被截断，撤销也会保留后续编辑冲突。[Q02](#research-q02)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：把共用验收与分阶段揭晓结合，允许先评价产物再看实现。[Q01](#research-q01)

撤销会再次核对恢复结果。

<a id="detail-section-5"></a>

### 1.4 主要限制

大补丁可能被截断，撤销也会保留后续编辑冲突。[Q02](#research-q02)

<a id="detail-section-6"></a>

### 1.5 使用建议

先比较两版并核对完整改动。[Q03](#research-q03)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

源码支持上述流程，实际效果和投入尚待验证。

- 已检查：作者 README、包清单、源码路径 src/core/orchestrator.ts、src/core/run-view.ts、src/host/index.ts、package.json、src/core/adopt.ts 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：仅对当前版本作静态分析。
- 下一步：同模型同任务对照初选与最终验收。

**分析版本**

- **仓库**：[lijiaqi-AI-Product-Manager/dsh-agent-compare](https://github.com/lijiaqi-AI-Product-Manager/dsh-agent-compare)
- **版本号**：4.0.0（[固定提交 30ef340](https://github.com/lijiaqi-AI-Product-Manager/dsh-agent-compare/tree/30ef340bf09f06aa16b68e8dfb463c203f8c652a)）
- **版本日期**：2026-12-17（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

盲选后再核对同一份验收单，或可减少误选。[Q03](#research-q03)

同模型同任务对照初选与最终验收。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 37 | 6277 | — | — | 105832 |
| .tsx | example | 2 | 29 | 27 | 0 | — |
| .ts | example | 2 | 24 | 22 | 0 | — |
| .js | source | 51 | 10015 | 9968 | 63 | — |
| .cjs | source | 4 | 690 | 687 | 2 | — |
| .mjs | source | 25 | 4563 | 4274 | 176 | — |
| .tsx | source | 13 | 3313 | 2974 | 258 | — |
| .ts | source | 68 | 12774 | 10726 | 1401 | — |
| .cts | source | 3 | 544 | 487 | 37 | — |
| .ts | test | 68 | 8674 | 7989 | 205 | — |
| .mjs | test | 3 | 193 | 185 | 8 | — |

</details>

**活跃度**

Issue 活跃度数据暂未获取（查询日期：2026-12-17），可前往 [GitHub Issues](https://github.com/lijiaqi-AI-Product-Manager/dsh-agent-compare/issues) 查看。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：盲选候选后如何决定是否覆盖文件？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 盲选时哪些证据可见？

**研究主题**：场景与需求、依赖、兼容与流程、功能与机制、贡献与相对优势

#### 完整回答

开发者比较同一改动的多个候选时，宿主从仓库快照构建共用验收条件并写入任务。盲选视图遮盖策略、用量和文件变更等线索，补丁接口也会等到揭晓才提供内容。这样可以先评价结果再读实现，仍需兼容宿主、可用模型和仓库。

#### 证据与依据

**依据 1 · 源码核查**：[src/core/orchestrator.ts:252-257](https://github.com/lijiaqi-AI-Product-Manager/dsh-agent-compare/blob/30ef340bf09f06aa16b68e8dfb463c203f8c652a/src/core/orchestrator.ts#L252-L257)

快照和验收。

```text
    const tree = await snapshotTree(root, scratch, ALWAYS_EXCLUDED)
    const dirty = head === undefined ? true : tree !== (await treeOf(root, head))
    const acceptance = await buildAcceptance(root, tree, info, input.checks, input.windowsProcessCompat ?? 'auto', projectPath)
    const snapshotCommit = await commitTree(root, tree, [head], `agent-compare baseline ${runId}`)

    // A blind comparison must not let the settings' order reveal who is who.
```

**依据 2 · 源码核查**：[src/core/orchestrator.ts:275-276](https://github.com/lijiaqi-AI-Product-Manager/dsh-agent-compare/blob/30ef340bf09f06aa16b68e8dfb463c203f8c652a/src/core/orchestrator.ts#L275-L276)

记录基线。

```text
      baseline: { repoRoot: root, headCommit: head, snapshotCommit, snapshotTree: tree, dirty, ...(projectPath ? { projectPath } : {}) },
      acceptance,
```

**依据 3 · 源码核查**：[src/core/run-view.ts:208-210](https://github.com/lijiaqi-AI-Product-Manager/dsh-agent-compare/blob/30ef340bf09f06aa16b68e8dfb463c203f8c652a/src/core/run-view.ts#L208-L210)

策略遮盖。

```text
      const c = revealed ? candidate : { ...candidate, ...blindEvidence(candidate) }
      const shownText = (text: string): string => revealed ? text : maskStyle(text, candidate.strategy)
      return {
```

**依据 4 · 源码核查**：[src/core/run-view.ts:235-240](https://github.com/lijiaqi-AI-Product-Manager/dsh-agent-compare/blob/30ef340bf09f06aa16b68e8dfb463c203f8c652a/src/core/run-view.ts#L235-L240)

按揭晓状态展示。

```text
      ...(!revealed || c.patchStats === undefined ? {} : { patchStats: c.patchStats }),
      ...(!revealed || c.touchedFiles === undefined ? {} : { touchedFiles: c.touchedFiles }),
      ...(c.error === undefined ? {} : { error: c.error }),
      ...(c.verdict === undefined ? {} : { verdict: c.verdict }),
      ...(!revealed || c.usage === undefined ? {} : { usage: c.usage }),
      ...(revealed ? { strategy: c.strategy, route: c.route, ...(c.actualRoute ? { actualRoute: c.actualRoute } : {}), ...(c.summary === undefined ? {} : { summary: c.summary }) } : {}),
```

**依据 5 · 源码核查**：[src/host/index.ts:970-975](https://github.com/lijiaqi-AI-Product-Manager/dsh-agent-compare/blob/30ef340bf09f06aa16b68e8dfb463c203f8c652a/src/host/index.ts#L970-L975)

补丁读取条件。

```text
      const c = r?.candidates.find((x) => x.label === label(b.label))
      if (r === undefined || c?.patchFile === undefined) throw new HttpError(404, 'no patch')
      // An open comparison shows every change from the start; a blind one after the pick.
      if (!identitiesShown(r)) throw new HttpError(403, '选择之后才能查看改动')
      const text = await readFile(c.patchFile, 'utf8')
      return { sha256: c.patchSha256, truncated: text.length > 400_000, text: text.slice(0, 400_000) }
```

**依据 6 · 源码核查**：[package.json:53-55](https://github.com/lijiaqi-AI-Product-Manager/dsh-agent-compare/blob/30ef340bf09f06aa16b68e8dfb463c203f8c652a/package.json#L53-L55)

宿主范围。

```text
    "node": "^22.22.2 || ^24.15.0 || >=26.0.0",
    "dsh": ">=0.2.1-rc.3 <0.3.0-0 || =0.3.0-rc.1 || =0.3.0-rc.2"
  },
```

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 为何选中后还要核对文件？

**研究主题**：缺陷与关键质疑、工程质量与复用

#### 完整回答

揭晓后接口只返回前四十万字符，大改动要检查截断标志。文件采用有单独的采用前快照。按树撤销时限于记录的路径，仍为候选内容的文件可以还原，用户已改成第三种内容则列为冲突。另存分支可能包含原先未提交的工作，也要先查差异。

#### 证据与依据

**依据 1 · 源码核查**：[src/host/index.ts:970-975](https://github.com/lijiaqi-AI-Product-Manager/dsh-agent-compare/blob/30ef340bf09f06aa16b68e8dfb463c203f8c652a/src/host/index.ts#L970-L975)

长度上限。

```text
      const c = r?.candidates.find((x) => x.label === label(b.label))
      if (r === undefined || c?.patchFile === undefined) throw new HttpError(404, 'no patch')
      // An open comparison shows every change from the start; a blind one after the pick.
      if (!identitiesShown(r)) throw new HttpError(403, '选择之后才能查看改动')
      const text = await readFile(c.patchFile, 'utf8')
      return { sha256: c.patchSha256, truncated: text.length > 400_000, text: text.slice(0, 400_000) }
```

**依据 2 · 源码核查**：[src/core/adopt.ts:71-77](https://github.com/lijiaqi-AI-Product-Manager/dsh-agent-compare/blob/30ef340bf09f06aa16b68e8dfb463c203f8c652a/src/core/adopt.ts#L71-L77)

恢复点。

```text
  return { ok: true, targetChanged: target.tree !== input.baseline.snapshotTree, target, expectedTree }
}

/** Pin the checkout's current files as a commit, the restore point for every later undo. */
export async function pinPreAdopt(repo: string, target: TargetState): Promise<string> {
  return commitTree(repo, target.tree, [target.head], 'agent-compare: pre-adopt snapshot')
}
```

**依据 3 · 源码核查**：[src/core/adopt.ts:159-181](https://github.com/lijiaqi-AI-Product-Manager/dsh-agent-compare/blob/30ef340bf09f06aa16b68e8dfb463c203f8c652a/src/core/adopt.ts#L159-L181)

按路径判断并回查。

<details>
<summary>查看原文（23行）</summary>

```text
  if (input.transfer) {
    if (input.touched.length === 0) return { restored: [], conflicts: [] }
    try { return await restoreFileTransfer(repo, input.transfer) } catch { return { restored: [], conflicts: [...input.touched] } }
  }
  const target = await targetState(repo, scratchDir, input.touched)
  const now = target.tree
  const candidateTree = await treeOf(repo, input.candidateCommit)
  const preTree = await treeOf(repo, input.preAdoptCommit)
  const notCandidate = new Set(await changedPaths(repo, candidateTree, now, input.touched))
  const notPre = new Set(await changedPaths(repo, preTree, now, input.touched))
  const conflicts = input.touched.filter((p) => notCandidate.has(p) && notPre.has(p))
  const restore = input.touched.filter((p) => notPre.has(p) && !notCandidate.has(p))
  const operations: NameStatus[] = []
  for (const file of restore) operations.push({ path: file, status: await gitTry(repo, ['cat-file', '-e', `${preTree}:${file}`]) === undefined ? 'D' : 'M' })
  try {
    await writeCandidate(repo, input.preAdoptCommit, operations, { expected: target, scratchDir, ...(input.legacyRestore ? { transfer: input.legacyRestore } : {}), ...(input.beforeWrite ? { beforeWrite: input.beforeWrite } : {}) })
  } catch (error) {
    const changed = error instanceof CandidateWriteError ? error.changedLocations ?? [] : []
    return { restored: [], conflicts: [...new Set([...conflicts, ...restore, ...changed])] }
  }
  const after = await snapshotTree(repo, scratchDir, ALWAYS_EXCLUDED)
  const stillWrong = await changedPaths(repo, preTree, after, restore)
  return { restored: restore.filter((p) => !stillWrong.includes(p)), conflicts: [...conflicts, ...stillWrong] }
```

</details>

**依据 4 · 源码核查**：[src/core/adopt.ts:185-198](https://github.com/lijiaqi-AI-Product-Manager/dsh-agent-compare/blob/30ef340bf09f06aa16b68e8dfb463c203f8c652a/src/core/adopt.ts#L185-L198)

基线未提交内容。

<details>
<summary>查看原文（14行）</summary>

```text
 * Create a branch holding the candidate on top of the baseline HEAD without
 * switching the checkout. When the baseline was dirty, the user's uncommitted
 * changes are part of that commit, and the message says so.
 */
export async function adoptAsBranch(input: AdoptInput & { readonly branch: string; readonly note?: string }): Promise<{ branch: string; commit: string }> {
  const repo = input.baseline.repoRoot
  await git(repo, ['check-ref-format', '--branch', input.branch])
  if (await gitTry(repo, ['rev-parse', '--verify', '--quiet', `refs/heads/${input.branch}`])) {
    throw new AdoptError('exists', `分支 ${input.branch} 已存在`)
  }
  const tree = await treeOf(repo, input.candidateCommit)
  const dirty = input.baseline.dirty ? '\n\nIncludes the uncommitted changes that were present when the comparison started.' : ''
  const commit = await commitTree(repo, tree, [input.baseline.headCommit], `agent-compare: candidate${input.note ? ` (${input.note})` : ''}${dirty}`)
  await git(repo, ['branch', input.branch, commit])
```

</details>

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 怎样评价盲选的价值？

**研究主题**：采用判断、效果与总成本、新假设与验证

#### 完整回答

建议在独立样例仓库用同模型生成两份候选。分别做公开比较与盲选，揭晓后检查完整差异和统一验收，再决定是否采用。统计初选未通过验收的比例和每次合格交付的模型消耗、磁盘与审阅时间。若误选未减少而成本增加，就保留单方案流程，冲突文件手工核对。

#### 证据与依据

**依据 1 · 源码核查**：[src/core/orchestrator.ts:252-257](https://github.com/lijiaqi-AI-Product-Manager/dsh-agent-compare/blob/30ef340bf09f06aa16b68e8dfb463c203f8c652a/src/core/orchestrator.ts#L252-L257)

共同条件。

```text
    const tree = await snapshotTree(root, scratch, ALWAYS_EXCLUDED)
    const dirty = head === undefined ? true : tree !== (await treeOf(root, head))
    const acceptance = await buildAcceptance(root, tree, info, input.checks, input.windowsProcessCompat ?? 'auto', projectPath)
    const snapshotCommit = await commitTree(root, tree, [head], `agent-compare baseline ${runId}`)

    // A blind comparison must not let the settings' order reveal who is who.
```

**依据 2 · 源码核查**：[src/core/run-view.ts:235-240](https://github.com/lijiaqi-AI-Product-Manager/dsh-agent-compare/blob/30ef340bf09f06aa16b68e8dfb463c203f8c652a/src/core/run-view.ts#L235-L240)

揭晓用量。

```text
      ...(!revealed || c.patchStats === undefined ? {} : { patchStats: c.patchStats }),
      ...(!revealed || c.touchedFiles === undefined ? {} : { touchedFiles: c.touchedFiles }),
      ...(c.error === undefined ? {} : { error: c.error }),
      ...(c.verdict === undefined ? {} : { verdict: c.verdict }),
      ...(!revealed || c.usage === undefined ? {} : { usage: c.usage }),
      ...(revealed ? { strategy: c.strategy, route: c.route, ...(c.actualRoute ? { actualRoute: c.actualRoute } : {}), ...(c.summary === undefined ? {} : { summary: c.summary }) } : {}),
```

**依据 3 · 源码核查**：[src/core/adopt.ts:168-181](https://github.com/lijiaqi-AI-Product-Manager/dsh-agent-compare/blob/30ef340bf09f06aa16b68e8dfb463c203f8c652a/src/core/adopt.ts#L168-L181)

冲突处理。

<details>
<summary>查看原文（14行）</summary>

```text
  const notPre = new Set(await changedPaths(repo, preTree, now, input.touched))
  const conflicts = input.touched.filter((p) => notCandidate.has(p) && notPre.has(p))
  const restore = input.touched.filter((p) => notPre.has(p) && !notCandidate.has(p))
  const operations: NameStatus[] = []
  for (const file of restore) operations.push({ path: file, status: await gitTry(repo, ['cat-file', '-e', `${preTree}:${file}`]) === undefined ? 'D' : 'M' })
  try {
    await writeCandidate(repo, input.preAdoptCommit, operations, { expected: target, scratchDir, ...(input.legacyRestore ? { transfer: input.legacyRestore } : {}), ...(input.beforeWrite ? { beforeWrite: input.beforeWrite } : {}) })
  } catch (error) {
    const changed = error instanceof CandidateWriteError ? error.changedLocations ?? [] : []
    return { restored: [], conflicts: [...new Set([...conflicts, ...restore, ...changed])] }
  }
  const after = await snapshotTree(repo, scratchDir, ALWAYS_EXCLUDED)
  const stillWrong = await changedPaths(repo, preTree, after, restore)
  return { restored: restore.filter((p) => !stillWrong.includes(p)), conflicts: [...conflicts, ...stillWrong] }
```

</details>

#### 缺口

- 未做同任务对照。
  **影响**：不能确认是否降低误选。
  **进一步探讨**：同模型同任务对照初选与最终验收。

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)
