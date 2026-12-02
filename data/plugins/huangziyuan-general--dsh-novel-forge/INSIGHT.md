# DSH Novel Forge

[返回分类](../../views/categories/CONTENT-CREATION.md) · [返回首页](../../../README.md)

源码版本：[d8e75bb](https://github.com/huangziyuan-general/dsh-novel-forge/tree/d8e75bbedd9f64f97dab0c72d43f4b84d75cb4ce)

<!-- BEGIN META -->
[![GitHub ★ 54](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=54&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/huangziyuan-general/dsh-novel-forge) [![npm 30d 12,193](https://img.shields.io/static/v1?label=npm+30d&message=12%2C193&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-novel-forge) [![最新发布 2026-11-27](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-27&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-novel-forge)
<!-- END META -->

> **功能**：给 DSH 连载写作提供章节约束、版本和人工逐段合并。

> **亮点**：[Q01](#research-q01) 可回读的写章约束和逐段冲突比较。

> **主要限制**：[Q02](#research-q02) 正文、索引和持久检查点能否一致恢复？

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
  - [Q01 · 新版给长篇修订者什么分歧处理能力？](#detail-section-11)
  - [Q02 · 写盘、索引与批次检查点是什么关系？](#detail-section-12)
  - [Q03 · 何时观察，若结果未知怎样恢复？](#detail-section-13)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：[Q01](#research-q01) 用多版稿件改写一章并复核一致性。

手工稿件、版本与设定表。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 写章 | 建立章节记录 | 需人工编辑核对 |
| 合并 | 选择分段并确认 | 不同步时回原稿 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| DSH 文件、工具和模型 | 是 | 写章及保存 | 使用人工流程 |
| 独立样稿 | 是 | 隔离对照 | 保持原稿 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 试用 | 人工比一章的三路分歧 | 合并不误改其他稿 |
| 退出 | 检查落盘并恢复已知版本 | 回原设定表 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 试用 | 模型与历史资源 | 复核章节 | 费用未知 |
| 恢复 | 多文件与检查点 | 对照正文及索引 | 无运行数据 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 合并 | 逐段比较和版本约束 | 编辑效率 |
| 恢复 | 落盘点可追 | 故障可靠性 |

> **思考**：[Q02](#research-q02) 正文、索引和持久检查点能否一致恢复？

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01) 可回读的写章约束和逐段冲突比较。

共享提交、面板和批处理分别核查。

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q02](#research-q02) 正文、索引和持久检查点能否一致恢复？

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q03](#research-q03) 观察一章已知冲突样稿。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定源码核查，编辑质量及故障恢复未验。

- 已检查：作者 README、包清单、源码路径 lib/batch-draft.js、lib/chapter-commit.js、lib/index.js、lib/server-routes/proposals.js、package.json、src/client/controllers/proposals.js、src/client/index.js、lib/proposals.js 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定 DSH 根插件。
- 下一步：仅固定源码静读。

**分析版本**

- **仓库**：[huangziyuan-general/dsh-novel-forge](https://github.com/huangziyuan-general/dsh-novel-forge)
- **版本号**：1.11.1（[固定提交 d8e75bb](https://github.com/huangziyuan-general/dsh-novel-forge/tree/d8e75bbedd9f64f97dab0c72d43f4b84d75cb4ce)）
- **版本日期**：2026-11-27（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q03](#research-q03) 三路预览可降低拿错底稿的返工。

仅固定源码静读。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 13 | 3174 | — | — | 79755 |
| .cjs | source | 1 | 112 | 85 | 10 | — |
| .js | source | 155 | 43490 | 32080 | 9698 | — |
| .mjs | source | 12 | 2487 | 1989 | 368 | — |
| .mjs | test | 87 | 26516 | 21354 | 2901 | — |

</details>

**活跃度**

[![Issue 未关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/huangziyuan-general/dsh-novel-forge/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 3](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=3&color=737b86&logo=github)](https://github.com/huangziyuan-general/dsh-novel-forge/issues?q=is%3Aissue+created%3A2026-11-02T04%3A21%3A16.756Z..2026-12-02T04%3A21%3A16.756Z) [![近30天关闭 3](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=3&color=737b86&logo=github)](https://github.com/huangziyuan-general/dsh-novel-forge/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-02T04%3A21%3A16.756Z..2026-12-02T04%3A21%3A16.756Z)



统计日期：2026-12-02。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：正式旧 ba559f358fa452df8ffe57dc8a6d42f3bb2045a1 对照固定 d8e75bbedd9f64f97dab0c72d43f4b84d75cb4ce。映射旧 Q01–Q05 的写章、用户提案、持久及恢复。

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 新版给长篇修订者什么分歧处理能力？

**研究主题**：场景与需求、贡献与相对优势、功能与机制

#### 完整回答

模型写章、账本与面板提案仍分层。新版面板增原稿、提案和当前稿三路逐段比较，操作者可选择再提交；相比手工复制分段，提交带当前版本和哈希，利于检查底稿变化。作者仍要独立判断故事质量，面板 actor 约定不证明宿主用户认证。

#### 证据与依据

**依据 1 · 源码核查**：[lib/index.js:370-384](https://github.com/huangziyuan-general/dsh-novel-forge/blob/d8e75bbedd9f64f97dab0c72d43f4b84d75cb4ce/lib/index.js#L370-L384)

实际注册写章、提案工具

<details>
<summary>查看原文（15行）</summary>

```text
    ctx.tools.register(defineProjectTool(ctx, config, { engine }));
    ctx.tools.register(defineOutlineTool(ctx, config));
    ctx.tools.register(defineCharacterTool(ctx, config));
    ctx.tools.register(defineWorldbookTool(ctx, config));
    ctx.tools.register(defineSceneTool(ctx, config));
    ctx.tools.register(defineBriefingTool(ctx, config));
    ctx.tools.register(defineWriteChapterTool(ctx, config, { engine }));
    ctx.tools.register(defineLedgerTool(ctx, config));
    ctx.tools.register(defineRelationTool(ctx, config));
    ctx.tools.register(defineArcTool(ctx, config));
    ctx.tools.register(defineQualityTool(ctx, config));
    ctx.tools.register(defineNoaiScanTool(ctx, config));
    ctx.tools.register(defineAuditTool(ctx, config));
    ctx.tools.register(defineStyleTool(ctx, config));
    ctx.tools.register(defineProposeTool(ctx, config));
```

</details>

**依据 2 · 源码核查**：[src/client/index.js:59-69](https://github.com/huangziyuan-general/dsh-novel-forge/blob/d8e75bbedd9f64f97dab0c72d43f4b84d75cb4ce/src/client/index.js#L59-L69)

工作台注册

<details>
<summary>查看原文（11行）</summary>

```text
	// ① 类型 + ② 内容 seat（forge-tab.js 的 registerForgeTab）
	// 包装一层：把 sessions 服务的「当前会话」读取器递给面板 —— slot inject 的
	// 会话标识与真 agent 会话 id 被证实可能不同源（0.13.2），面板发请求前以它对齐。
	try {
		registerForgeTab(ctx, (props) => ForgePanel({
			...props,
			resolveSessionId: () => currentSessionId(ctx),
			// 宿主客户端导航面（dsh-client-ui-workspace，宿主 UI 插件同款用法）：
			// 「创建新会话并交接」成功后直接跳进新会话，不落在「选择工作区」空白页。
			// 面不存在（旧宿主/服务未装载）时为 null，面板退化为提示手动打开。
			openSession: (id) => ctx.uiWorkspace?.openSession?.(id),
```

</details>

**依据 3 · 源码核查**：[src/client/controllers/proposals.js:150-181](https://github.com/huangziyuan-general/dsh-novel-forge/blob/d8e75bbedd9f64f97dab0c72d43f4b84d75cb4ce/src/client/controllers/proposals.js#L150-L181)

三路逐段选稿并带版本及哈希

<details>
<summary>查看原文（32行）</summary>

```text
		if (typeof data.baseContent !== 'string' || typeof data.currentContent !== 'string'
			|| !Number.isInteger(data.latestVersion) || typeof data.currentHash !== 'string') {
			state.error = '缺少提案基线或当前正文，无法安全三路合并；旧提案可通读全文后丢弃重提'; notify(); return;
		}
		const merged = buildThreeWayMerge(data.baseContent, data.content, data.currentContent);
		state.proposalMerge = {
			id: proposalId, rows: merged.rows, selections: {}, conflicts: merged.conflicts,
			currentVersion: data.latestVersion, currentHash: data.currentHash,
		};
		notify();
	};

	const chooseMergeParagraph = (proposalId, rowId, choice) => {
		const merge = state.proposalMerge;
		if (!merge || merge.id !== proposalId || !merge.rows.some((row) => row.id === rowId) || !['base', 'proposal', 'current'].includes(choice)) {
			state.error = '逐段选择参数不完整，未修改合并稿'; notify(); return;
		}
		merge.selections = { ...merge.selections, [rowId]: choice }; notify();
	};

	const applyMergedProposal = async (proposalId) => {
		const merge = state.proposalMerge;
		if (!merge || merge.id !== proposalId) { state.error = '合并稿已关闭或属于另一条提案'; notify(); return; }
		if (state.draftModified && state.chapterNo === Number(state.proposalDetail?.data?.chapter)) {
			state.error = '当前章有未保存改动——先保存或丢弃，再应用合并稿'; notify(); return;
		}
		const content = mergedText(merge.rows, merge.selections);
		if (content.trim() === '') { state.error = '合并稿为空，未提交'; notify(); return; }
		await runApply(proposalId, (bookId) => apiFetch(
			`/projects/${encodeURIComponent(bookId)}/proposals/${encodeURIComponent(proposalId)}/merge`,
			{ method: 'POST', body: JSON.stringify({ content, currentVersion: merge.currentVersion, currentHash: merge.currentHash }) },
		), { merged: true });
```

</details>

**依据 4 · 源码核查**：[lib/server-routes/proposals.js:102-119](https://github.com/huangziyuan-general/dsh-novel-forge/blob/d8e75bbedd9f64f97dab0c72d43f4b84d75cb4ce/lib/server-routes/proposals.js#L102-L119)

面板合并与版本输入校验

<details>
<summary>查看原文（18行）</summary>

```text
    // POST /projects/:id/proposals/:pid/merge — 用户在面板逐段选择后应用三路合并稿
    if (req.method === 'POST' && segments[0] === 'projects' && segments[2] === 'proposals' && segments[4] === 'merge' && segments.length === 5) {
        const bookId = safeDecode(segments[1]);
        if (!validBookId(bookId)) { fail(res, 400, 'BAD_BOOK', 'invalid book id'); return true; }
        let body;
        try { body = await readJsonBody(req); } catch (error) { failError(res, error); return true; }
        if (typeof body.content !== 'string' || body.content.trim() === ''
            || !Number.isInteger(body.currentVersion) || typeof body.currentHash !== 'string') {
            fail(res, 400, 'INVALID_FIELD', '合并需要非空 content、整数 currentVersion 与 currentHash'); return true;
        }
        const proposalId = safeDecode(segments[3]);
        try {
            const found = await locateBook(bookId, { session: requestSession(req, body) });
            if (!found) { fail(res, 404, 'NOT_FOUND', '书不存在'); return true; }
            const value = await proposals.applyProposal(found.fsio, bookId, proposalId, api.config, 'user', {
                mergedContent: body.content, expectedVersion: body.currentVersion, expectedHash: body.currentHash,
            });
            writeJson(res, 200, { ok: true, value });
```

</details>

#### 缺口

- 无误合并或编辑节时记录
  **影响**：不能替代人工定稿
  **进一步探讨**：同一冲突段比较手工和面板

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 写盘、索引与批次检查点是什么关系？

**研究主题**：工程质量与复用、依赖、兼容与流程、缺陷与关键质疑

#### 完整回答

新版本先创建正文，再维护连续性等记录；批次另行保存检查点，版本写入有复核。新合并请求传当前版本和哈希约束，仍不能证明正文、账本、索引、检查点成为同一事务。失败时要分别核对落盘事实。 合并服务会重读当前正文。当前版本不等、正文缺失或摘要不等均拒绝写入，路由返回 409 MERGE_CONFLICT，操作者须刷新底稿后重审。普通直接应用对陈旧提案另标 superseded。批量检查点写入则是尽力更新，非版本类写错可直接返回，正文已提交仍可作为成功章继续处理。

#### 证据与依据

**依据 1 · 源码核查**：[src/client/controllers/proposals.js:150-181](https://github.com/huangziyuan-general/dsh-novel-forge/blob/d8e75bbedd9f64f97dab0c72d43f4b84d75cb4ce/src/client/controllers/proposals.js#L150-L181)

三路逐段选稿并带版本及哈希

<details>
<summary>查看原文（32行）</summary>

```text
		if (typeof data.baseContent !== 'string' || typeof data.currentContent !== 'string'
			|| !Number.isInteger(data.latestVersion) || typeof data.currentHash !== 'string') {
			state.error = '缺少提案基线或当前正文，无法安全三路合并；旧提案可通读全文后丢弃重提'; notify(); return;
		}
		const merged = buildThreeWayMerge(data.baseContent, data.content, data.currentContent);
		state.proposalMerge = {
			id: proposalId, rows: merged.rows, selections: {}, conflicts: merged.conflicts,
			currentVersion: data.latestVersion, currentHash: data.currentHash,
		};
		notify();
	};

	const chooseMergeParagraph = (proposalId, rowId, choice) => {
		const merge = state.proposalMerge;
		if (!merge || merge.id !== proposalId || !merge.rows.some((row) => row.id === rowId) || !['base', 'proposal', 'current'].includes(choice)) {
			state.error = '逐段选择参数不完整，未修改合并稿'; notify(); return;
		}
		merge.selections = { ...merge.selections, [rowId]: choice }; notify();
	};

	const applyMergedProposal = async (proposalId) => {
		const merge = state.proposalMerge;
		if (!merge || merge.id !== proposalId) { state.error = '合并稿已关闭或属于另一条提案'; notify(); return; }
		if (state.draftModified && state.chapterNo === Number(state.proposalDetail?.data?.chapter)) {
			state.error = '当前章有未保存改动——先保存或丢弃，再应用合并稿'; notify(); return;
		}
		const content = mergedText(merge.rows, merge.selections);
		if (content.trim() === '') { state.error = '合并稿为空，未提交'; notify(); return; }
		await runApply(proposalId, (bookId) => apiFetch(
			`/projects/${encodeURIComponent(bookId)}/proposals/${encodeURIComponent(proposalId)}/merge`,
			{ method: 'POST', body: JSON.stringify({ content, currentVersion: merge.currentVersion, currentHash: merge.currentHash }) },
		), { merged: true });
```

</details>

**依据 2 · 源码核查**：[lib/server-routes/proposals.js:102-119](https://github.com/huangziyuan-general/dsh-novel-forge/blob/d8e75bbedd9f64f97dab0c72d43f4b84d75cb4ce/lib/server-routes/proposals.js#L102-L119)

面板合并与版本输入校验

<details>
<summary>查看原文（18行）</summary>

```text
    // POST /projects/:id/proposals/:pid/merge — 用户在面板逐段选择后应用三路合并稿
    if (req.method === 'POST' && segments[0] === 'projects' && segments[2] === 'proposals' && segments[4] === 'merge' && segments.length === 5) {
        const bookId = safeDecode(segments[1]);
        if (!validBookId(bookId)) { fail(res, 400, 'BAD_BOOK', 'invalid book id'); return true; }
        let body;
        try { body = await readJsonBody(req); } catch (error) { failError(res, error); return true; }
        if (typeof body.content !== 'string' || body.content.trim() === ''
            || !Number.isInteger(body.currentVersion) || typeof body.currentHash !== 'string') {
            fail(res, 400, 'INVALID_FIELD', '合并需要非空 content、整数 currentVersion 与 currentHash'); return true;
        }
        const proposalId = safeDecode(segments[3]);
        try {
            const found = await locateBook(bookId, { session: requestSession(req, body) });
            if (!found) { fail(res, 404, 'NOT_FOUND', '书不存在'); return true; }
            const value = await proposals.applyProposal(found.fsio, bookId, proposalId, api.config, 'user', {
                mergedContent: body.content, expectedVersion: body.currentVersion, expectedHash: body.currentHash,
            });
            writeJson(res, 200, { ok: true, value });
```

</details>

**依据 3 · 源码核查**：[lib/chapter-commit.js:795-823](https://github.com/huangziyuan-general/dsh-novel-forge/blob/d8e75bbedd9f64f97dab0c72d43f4b84d75cb4ce/lib/chapter-commit.js#L795-L823)

先建正文、后续维护连续性记录

<details>
<summary>查看原文（29行）</summary>

```text
        gate, outline, auditResult, verdict, nextFacts, added, cgate, gmetrics,
        softWarnings, debts, prevRecord, prevCount, facts, foreshadows, cross, pacing, cognitionResult, basis,
    } = await runChapterGates({
        config, io, p, book, novel, n, content, castNames, updates, evidences, cognitions, force, committedBy, basisDigest,
    });
    // 调用方追加的债并入本章债表（debts 在判定段恒为数组）：同章同表、同一次落盘、
    // 同一份 worstLevelOf 回执——不另开第二条写 novel.json 的路径（并发风险面不放大）。
    const allDebts = (Array.isArray(extraDebts) && extraDebts.length > 0)
        ? [...debts, ...extraDebts.filter((d) => d !== null && typeof d === 'object')]
        : debts;

    // ⑥ 版本化落盘（永不覆盖旧版）——版本号统一走 versioning.nextVersion
    const names = (novel.chapters?.[String(n)]?.files ?? []).map((f) => f.file.split('/').pop() ?? '');
    const version = nextVersion(names, n);
    const rel = p.chapterFile(n, title, version);
    await io.writeText(rel, `${normContent.trimEnd()}\n`, 'create');
    await tryReanchorChapterAnnotations(io, p, { chapter: n, version, content: normContent });

    // ⑦ 索引 + 账本持久化 + 审计
    if (nextFacts.length > 0) await io.writeJson(p.facts, nextFacts);
    // 认知账本持久化：与事实账本同一档（有新增才写盘）。到这里所有门禁已过，
    // 落盘不会被驳回分支打断。
    if (cognitionResult !== null && cognitionResult.added.length > 0) {
        await io.writeJson(p.cognition, cognitionResult.rows);
    }
    // 契约指标一并落盘，便于看趋势：第 10 章 coverage 95% → 第 30 章 60%，说明结构松了
    const gateRecord = gmetrics.available === true
        ? {
            at: new Date().toISOString(),
```

</details>

**依据 4 · 源码核查**：[lib/batch-draft.js:431-448](https://github.com/huangziyuan-general/dsh-novel-forge/blob/d8e75bbedd9f64f97dab0c72d43f4b84d75cb4ce/lib/batch-draft.js#L431-L448)

批次检查点版本写入及失败处理

<details>
<summary>查看原文（18行）</summary>

```text
    const CK_RUNNING_WINDOW_MS = 10 * 60_000;
    const saveCk = async () => {
        for (let attempt = 0; attempt < 2; attempt += 1) {
            try {
                const { value: cur, version } = await io.readJsonWithVersion(p.batchCheckpoint);
                if (cur && cur.status === 'running' && cur.startedAt !== checkpoint.startedAt) {
                    const age = Date.now() - Date.parse(cur.startedAt);
                    if (Number.isFinite(age) && age >= -60_000 && age < CK_RUNNING_WINDOW_MS) return;
                }
                await io.writeJsonAtVersion(p.batchCheckpoint, checkpoint, version);
                return;
            } catch (error) {
                if (!isVersionConflict(error)) return; /* 检查点失败不阻断 */
                // 冲突：读后写前被人抢先——重读盘上现况再判一次
            }
        }
    };
    await saveCk();
```

</details>

**依据 5 · 源码核查**：[lib/proposals.js:368-383](https://github.com/huangziyuan-general/dsh-novel-forge/blob/d8e75bbedd9f64f97dab0c72d43f4b84d75cb4ce/lib/proposals.js#L368-L383)

合并重读正文后拒绝不匹配，普通提案标陈旧

<details>
<summary>查看原文（16行）</summary>

```text
        if (merging) {
            const currentRel = chapterRelPath(rec, book);
            const current = currentRel === null ? null : await io.readText(currentRel);
            if (rec.latest !== options.expectedVersion || current === null || sha256(current) !== options.expectedHash) {
                const error = new Error(`当前正文已变化（界面基于 v${options.expectedVersion}）——请重新打开提案并合并，未写入任何版本`);
                error.code = 'MERGE_CONFLICT';
                throw error;
            }
        }
        const stale = merging ? null : stalenessOf(entry, proposal, rec);
        if (stale !== null) {
            entry.status = 'superseded';
            entry.supersededAt = new Date().toISOString();
            novel.updatedAt = entry.supersededAt;
            return { value: novel, result: { superseded: { ...stale, id: entry.id, chapter: n } } };
        }
```

</details>

**依据 6 · 源码核查**：[lib/server-routes/proposals.js:116-124](https://github.com/huangziyuan-general/dsh-novel-forge/blob/d8e75bbedd9f64f97dab0c72d43f4b84d75cb4ce/lib/server-routes/proposals.js#L116-L124)

冲突返回 409

```text
            const value = await proposals.applyProposal(found.fsio, bookId, proposalId, api.config, 'user', {
                mergedContent: body.content, expectedVersion: body.currentVersion, expectedHash: body.currentHash,
            });
            writeJson(res, 200, { ok: true, value });
        } catch (error) {
            if (error?.code === 'MERGE_CONFLICT') fail(res, 409, 'MERGE_CONFLICT', String(error?.message ?? error));
            else fail(res, 400, 'PROPOSAL_REJECTED', String(error?.message ?? error));
        }
        return true;
```

**依据 7 · 源码核查**：[lib/batch-draft.js:690-708](https://github.com/huangziyuan-general/dsh-novel-forge/blob/d8e75bbedd9f64f97dab0c72d43f4b84d75cb4ce/lib/batch-draft.js#L690-L708)

正文成功后检查点和结果仍分开处理

<details>
<summary>查看原文（19行）</summary>

```text
            if (rejectError === null) {
                emit({ type: 'commit-done', chapter: n, version: committed.version });
                checkpoint.completed.push(n);
                await d.recoveryRecorder?.committed(committed);
                upsertChapterRecord(checkpoint, {
                    chapter: n, status: 'completed', stage: 'commit',
                    title, chars: committed.chars, version: committed.version,
                    contentGate: committed.contentGate.ok ? 'pass' : 'forced', noai: committed.noai.score,
                    ...(repairRoundsUsed > 0 ? { repairRounds: repairRoundsUsed } : {}),
                    ...persistedMetrics(d),
                });
                await saveCk();
                results.push({
                    chapter: n, ok: true, committed: true, title, chars: committed.chars,
                    version: committed.version, path: committed.path,
                    contentGate: committed.contentGate.ok ? 'pass' : 'forced',
                    noai: committed.noai.score,
                    warnings: [...(d.briefWarnings ?? []), ...committed.warnings],
                });
```

</details>

#### 缺口

- 无中断恢复以及并发验收
  **影响**：无法断言批量失败能透明续跑
  **进一步探讨**：在隔离样稿核正文、索引及检查点一致性

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 何时观察，若结果未知怎样恢复？

**研究主题**：效果与总成本、采用判断、新假设与验证

#### 完整回答

写多章且面对多个版本分歧的作者可先复制一章公开样稿。相较手工合并，面板提交前可在同一视图比较三路。若错选底稿、应有冲突未提示、或正文和索引不同步，则停用并恢复已知稿件，按原工作流继续。

#### 证据与依据

**依据 1 · 源码核查**：[src/client/controllers/proposals.js:150-181](https://github.com/huangziyuan-general/dsh-novel-forge/blob/d8e75bbedd9f64f97dab0c72d43f4b84d75cb4ce/src/client/controllers/proposals.js#L150-L181)

三路逐段选稿并带版本及哈希

<details>
<summary>查看原文（32行）</summary>

```text
		if (typeof data.baseContent !== 'string' || typeof data.currentContent !== 'string'
			|| !Number.isInteger(data.latestVersion) || typeof data.currentHash !== 'string') {
			state.error = '缺少提案基线或当前正文，无法安全三路合并；旧提案可通读全文后丢弃重提'; notify(); return;
		}
		const merged = buildThreeWayMerge(data.baseContent, data.content, data.currentContent);
		state.proposalMerge = {
			id: proposalId, rows: merged.rows, selections: {}, conflicts: merged.conflicts,
			currentVersion: data.latestVersion, currentHash: data.currentHash,
		};
		notify();
	};

	const chooseMergeParagraph = (proposalId, rowId, choice) => {
		const merge = state.proposalMerge;
		if (!merge || merge.id !== proposalId || !merge.rows.some((row) => row.id === rowId) || !['base', 'proposal', 'current'].includes(choice)) {
			state.error = '逐段选择参数不完整，未修改合并稿'; notify(); return;
		}
		merge.selections = { ...merge.selections, [rowId]: choice }; notify();
	};

	const applyMergedProposal = async (proposalId) => {
		const merge = state.proposalMerge;
		if (!merge || merge.id !== proposalId) { state.error = '合并稿已关闭或属于另一条提案'; notify(); return; }
		if (state.draftModified && state.chapterNo === Number(state.proposalDetail?.data?.chapter)) {
			state.error = '当前章有未保存改动——先保存或丢弃，再应用合并稿'; notify(); return;
		}
		const content = mergedText(merge.rows, merge.selections);
		if (content.trim() === '') { state.error = '合并稿为空，未提交'; notify(); return; }
		await runApply(proposalId, (bookId) => apiFetch(
			`/projects/${encodeURIComponent(bookId)}/proposals/${encodeURIComponent(proposalId)}/merge`,
			{ method: 'POST', body: JSON.stringify({ content, currentVersion: merge.currentVersion, currentHash: merge.currentHash }) },
		), { merged: true });
```

</details>

**依据 2 · 源码核查**：[lib/server-routes/proposals.js:102-119](https://github.com/huangziyuan-general/dsh-novel-forge/blob/d8e75bbedd9f64f97dab0c72d43f4b84d75cb4ce/lib/server-routes/proposals.js#L102-L119)

面板合并与版本输入校验

<details>
<summary>查看原文（18行）</summary>

```text
    // POST /projects/:id/proposals/:pid/merge — 用户在面板逐段选择后应用三路合并稿
    if (req.method === 'POST' && segments[0] === 'projects' && segments[2] === 'proposals' && segments[4] === 'merge' && segments.length === 5) {
        const bookId = safeDecode(segments[1]);
        if (!validBookId(bookId)) { fail(res, 400, 'BAD_BOOK', 'invalid book id'); return true; }
        let body;
        try { body = await readJsonBody(req); } catch (error) { failError(res, error); return true; }
        if (typeof body.content !== 'string' || body.content.trim() === ''
            || !Number.isInteger(body.currentVersion) || typeof body.currentHash !== 'string') {
            fail(res, 400, 'INVALID_FIELD', '合并需要非空 content、整数 currentVersion 与 currentHash'); return true;
        }
        const proposalId = safeDecode(segments[3]);
        try {
            const found = await locateBook(bookId, { session: requestSession(req, body) });
            if (!found) { fail(res, 404, 'NOT_FOUND', '书不存在'); return true; }
            const value = await proposals.applyProposal(found.fsio, bookId, proposalId, api.config, 'user', {
                mergedContent: body.content, expectedVersion: body.currentVersion, expectedHash: body.currentHash,
            });
            writeJson(res, 200, { ok: true, value });
```

</details>

**依据 3 · 源码核查**：[lib/chapter-commit.js:795-823](https://github.com/huangziyuan-general/dsh-novel-forge/blob/d8e75bbedd9f64f97dab0c72d43f4b84d75cb4ce/lib/chapter-commit.js#L795-L823)

先建正文、后续维护连续性记录

<details>
<summary>查看原文（29行）</summary>

```text
        gate, outline, auditResult, verdict, nextFacts, added, cgate, gmetrics,
        softWarnings, debts, prevRecord, prevCount, facts, foreshadows, cross, pacing, cognitionResult, basis,
    } = await runChapterGates({
        config, io, p, book, novel, n, content, castNames, updates, evidences, cognitions, force, committedBy, basisDigest,
    });
    // 调用方追加的债并入本章债表（debts 在判定段恒为数组）：同章同表、同一次落盘、
    // 同一份 worstLevelOf 回执——不另开第二条写 novel.json 的路径（并发风险面不放大）。
    const allDebts = (Array.isArray(extraDebts) && extraDebts.length > 0)
        ? [...debts, ...extraDebts.filter((d) => d !== null && typeof d === 'object')]
        : debts;

    // ⑥ 版本化落盘（永不覆盖旧版）——版本号统一走 versioning.nextVersion
    const names = (novel.chapters?.[String(n)]?.files ?? []).map((f) => f.file.split('/').pop() ?? '');
    const version = nextVersion(names, n);
    const rel = p.chapterFile(n, title, version);
    await io.writeText(rel, `${normContent.trimEnd()}\n`, 'create');
    await tryReanchorChapterAnnotations(io, p, { chapter: n, version, content: normContent });

    // ⑦ 索引 + 账本持久化 + 审计
    if (nextFacts.length > 0) await io.writeJson(p.facts, nextFacts);
    // 认知账本持久化：与事实账本同一档（有新增才写盘）。到这里所有门禁已过，
    // 落盘不会被驳回分支打断。
    if (cognitionResult !== null && cognitionResult.added.length > 0) {
        await io.writeJson(p.cognition, cognitionResult.rows);
    }
    // 契约指标一并落盘，便于看趋势：第 10 章 coverage 95% → 第 30 章 60%，说明结构松了
    const gateRecord = gmetrics.available === true
        ? {
            at: new Date().toISOString(),
```

</details>

**依据 4 · 源码核查**：[lib/batch-draft.js:431-448](https://github.com/huangziyuan-general/dsh-novel-forge/blob/d8e75bbedd9f64f97dab0c72d43f4b84d75cb4ce/lib/batch-draft.js#L431-L448)

批次检查点版本写入及失败处理

<details>
<summary>查看原文（18行）</summary>

```text
    const CK_RUNNING_WINDOW_MS = 10 * 60_000;
    const saveCk = async () => {
        for (let attempt = 0; attempt < 2; attempt += 1) {
            try {
                const { value: cur, version } = await io.readJsonWithVersion(p.batchCheckpoint);
                if (cur && cur.status === 'running' && cur.startedAt !== checkpoint.startedAt) {
                    const age = Date.now() - Date.parse(cur.startedAt);
                    if (Number.isFinite(age) && age >= -60_000 && age < CK_RUNNING_WINDOW_MS) return;
                }
                await io.writeJsonAtVersion(p.batchCheckpoint, checkpoint, version);
                return;
            } catch (error) {
                if (!isVersionConflict(error)) return; /* 检查点失败不阻断 */
                // 冲突：读后写前被人抢先——重读盘上现况再判一次
            }
        }
    };
    await saveCk();
```

</details>

#### 缺口

- 缺真实章级对照与恢复时间
  **影响**：业务价值未知
  **进一步探讨**：记录冲突判断、保存状态和撤回时间

[返回分类](../../views/categories/CONTENT-CREATION.md) · [返回首页](../../../README.md)
