# DSH Archive Manager

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)

源码版本：[c19d51d](https://github.com/MichengAI/dsh-archive-manager/tree/c19d51dd420ab7a69b07ad0119cbc731aa6f0614)

<!-- BEGIN META -->
[![GitHub ★ 424](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=424&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/MichengAI/dsh-archive-manager) [![npm 30d 104,025](https://img.shields.io/static/v1?label=npm+30d&message=104%2C025&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@michengai/dsh-archive-manager) [![最新发布 2026-12-04](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-04&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@michengai/dsh-archive-manager)
<!-- END META -->

> **功能**：在 DSH 中管理会话归档、恢复与收藏，查找正文并诊断会话投影和日志。

> **亮点**：[Q01](#research-q01) 以有界字面扫描补足官方结果页，[Q02](#research-q02) 把投影重建和实际读回分开报告。

> **主要限制**：[Q01](#research-q01) 搜索候选及时间受限。未命中不能表明正文不存在。[Q03](#research-q03) 的重建、移动和刷新具有各自终态，遇错先回读。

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
  - [Q01 · 官方侧栏漏搜中文字串时，补查在哪些范围内有效？](#detail-section-11)
  - [Q02 · 冷会话投影何时才可报告重建完成？](#detail-section-12)
  - [Q03 · 移动与批量删除的完成回执怎样处理部分失败？](#detail-section-13)
  - [Q04 · 怎样验证能找回会话并减少重复排障？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：常在 DSH 旧会话中回找正文或修复冷缓存的操作者，需要知道结果范围和实际落盘状态。

依靠官方侧栏和手工打开会话逐条查看，遇投影问题再独立查看存储。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 正文补查 | 查找候选会话原文片段 | 受候选窗口、时间预算及宿主 registry 约束 |
| 缓存诊断和重建 | 处理过期投影并核查保存 | 必须有原始日志和官方 cache |
| 移动与归档管理 | 管理工作区的会话位置及状态 | 移动仅对合格会话，失败需回读真实工件 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| 兼容 DSH 客户端、registry 与持久化组件 | 必需 | 侧栏、日志和归档 | 只用官方入口 |
| 官方投影缓存与真实日志 | 修复所需 | 确认缓存是否写入 | 停止修复并核原件 |
| 会话控制器及可恢复备份 | 移动前需要 | 释放、重开和补偿验证 | 本轮试用只查正文 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 选样 | 使用有已知词的合成会话 | 先记官方侧栏命中 |
| 观察 | 比较补查片段是否对应原文 | 无命中时看范围和是否超时 |
| 回退 | 停用补查并回官方侧栏 | 按会话身份和日志核对 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次 | 本地 Host 与样本存储 | 选样并核对运行版本 | 准备耗时未知 |
| 持续 | 历史读取和投影维护 | 核对命中及结果是否截断 | 响应成本未知 |
| 失败 | 备份空间 | 读原日志与状态、取消重复操作 | 恢复成本未知 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 查找会话 | 官方页不足时对有限候选取字面命中 | 合格召回和延迟 |
| 冷缓存修复 | 投影回读一致才计成功 | 迟到写入及实际失败率 |

> **思考**：[Q01](#research-q01) 搜索候选及时间受限。未命中不能表明正文不存在。[Q03](#research-q03) 的重建、移动和刷新具有各自终态，遇错先回读。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01) 以有界字面扫描补足官方结果页，[Q02](#research-q02) 把投影重建和实际读回分开报告。

正文补查失败时保留官方结果；同一 registry 批次按顺序返回分项失败。移动和投影有独立的补偿及回读语义。[Q01](#research-q01) [Q03](#research-q03)

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q01](#research-q01) 搜索候选及时间受限。未命中不能表明正文不存在。[Q03](#research-q03) 的重建、移动和刷新具有各自终态，遇错先回读。

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q04](#research-q04) 先在近期小样本用无敏感的中文关键词对照原始消息。遇结果缺失先检查候选边界，不扩展到永久删除。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定源码核对正文补查、冷缓存重建与物理移动补偿。未运行官方宿主和任何破坏性操作。

- 已检查：作者 README、包清单、源码路径 src/client.ts、src/workspace.ts、src/cache-rebuild.ts、src/session-lifecycle.ts、src/session-move.ts 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定根的侧栏正文补查、投影重建和保留会话移动，抽读客户端批量刷新。未实测所有 Host 兼容。
- 下一步：未执行目标插件。合成会话中分开记录字面检索、持久化回读和界面状态。

**分析版本**

- **仓库**：[MichengAI/dsh-archive-manager](https://github.com/MichengAI/dsh-archive-manager)
- **版本号**：1.6.0（[固定提交 c19d51d](https://github.com/MichengAI/dsh-archive-manager/tree/c19d51dd420ab7a69b07ad0119cbc731aa6f0614)）
- **版本日期**：2026-12-07（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q04](#research-q04) 给补查提供候选覆盖与退出原因，像缓存读回一样标明确认边界，待核能否减少误当无结果及重复操作。

未执行目标插件。合成会话中分开记录字面检索、持久化回读和界面状态。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 11 | 3263 | — | — | 47578 |
| .js | source | 19 | 3532 | 3455 | 95 | — |
| .mjs | source | 8 | 656 | 584 | 29 | — |
| .ts | source | 28 | 11454 | 10402 | 658 | — |
| .mjs | test | 47 | 13425 | 12012 | 426 | — |
| .mjs | example | 4 | 668 | 630 | 23 | — |
| .ts | test | 1 | 30 | 19 | 9 | — |

</details>

**活跃度**

[![Issue 未关闭 1](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=1&color=737b86&logo=github)](https://github.com/MichengAI/dsh-archive-manager/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 19](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=19&color=737b86&logo=github)](https://github.com/MichengAI/dsh-archive-manager/issues?q=is%3Aissue+created%3A2026-11-08T02%3A40%3A01.776Z..2026-12-08T02%3A40%3A01.776Z) [![近30天关闭 19](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=19&color=737b86&logo=github)](https://github.com/MichengAI/dsh-archive-manager/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-08T02%3A40%3A01.776Z..2026-12-08T02%3A40%3A01.776Z)



统计日期：2026-12-08。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：会话正文找回、投影修复及归档移动能否分别给出足够精确的工作结果？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 官方侧栏漏搜中文字串时，补查在哪些范围内有效？

**研究主题**：场景与需求、功能与机制、贡献与相对优势、依赖、兼容与流程

#### 完整回答

近期修过一个项目但只记得消息中一段中文字时，可以先用官方侧栏；本组件只在结果页未满等条件下补查剩余候选。客户端按活动时间取最多 200 条未归档候选，20 条一批，预算为 1.5 秒。Host 对输入仅作四路并发，读取活动会话事件或已存事件，普通检索在读前读后重查会话是否存在，再给出字面命中、序号及片段。错误、过期查询和缺 registry 的结果退回官方值。增量是填补部分字面检索空位；久远、归档和辅助会话、过载或被更晚查询取代的结果并不在该结论内。归档面板可用自己的检索范围。

#### 证据与依据

**依据 1 · 源码核查**：[src/client.ts:3739-3746](https://github.com/MichengAI/dsh-archive-manager/blob/c19d51dd420ab7a69b07ad0119cbc731aa6f0614/src/client.ts#L3739-L3746)

批量、时间、查询与候选限制。

```text
		/** 每次补充检索携带的会话上限，与 workspaceRegistry.searchSessionContent 的 1~20 约束对齐。 */
		const CONTENT_SEARCH_BATCH = 20;
		/** 单次侧栏搜索用于补充检索的总时长上限，避免拖慢搜索框。 */
		const CONTENT_SEARCH_BUDGET_MS = 1500;
		/** 与 searchInputSchema 对齐的正文检索关键词上限，超长直接跳过避免服务端无意义校验抛错。 */
		const CONTENT_SEARCH_MAX_QUERY_CHARS = 200;
		/** 单次侧栏搜索最多补充扫描的最近活跃会话数，保持大历史下扫描范围可预期且避免过度读取磁盘。 */
		const CONTENT_SEARCH_MAX_CANDIDATES = 200;
```

**依据 2 · 源码核查**：[src/client.ts:3872-3897](https://github.com/MichengAI/dsh-archive-manager/blob/c19d51dd420ab7a69b07ad0119cbc731aa6f0614/src/client.ts#L3872-L3897)

先读取官方页，随后筛选候选。

<details>
<summary>查看原文（26行）</summary>

```text
			const wrapped: typeof original = async (query: string, signal?: AbortSignal) => {
				const isAborted = () => signal?.aborted === true;
				const result = await original.call(sessions, query, signal);
				if (isAborted()) return result;
				if (!result.ok && result.error?.code === "gateway/cancelled") return result;
				const rawLimit = sessions.searchResultLimit;
				const limit = typeof rawLimit === "number" && Number.isFinite(rawLimit) && rawLimit > 0 ? Math.floor(rawLimit) : 0;
				// 宿主未开启官方全文索引（openAt: "never"）时 session/search 会返回 ok: false；
				// 此时仍以空基准页进入正文补充检索，仅在无任何补充命中时保留原失败响应。
				const page = result.ok ? result.value : { items: [], hasMore: false };
				const needle = typeof query === "string" ? query.trim() : "";
				if (limit <= 0 || maxCandidates === 0 || needle === "" || needle.length > CONTENT_SEARCH_MAX_QUERY_CHARS || page.items.length >= limit) return result;
				const registry = ctx.get("remote.workspaceRegistry");
				if (registry === void 0) return result;
				try {
					const snapshot = sessions.list?.getSnapshot?.();
					const ids = snapshot?.ids ?? [];
					const byId = snapshot?.byId ?? {};
					const archived = new Set(ctx.workspaces?.list?.getSnapshot?.()?.archivedSessionIds ?? []);
					const seen = new Set(page.items.map(item => item.sessionId));
					const candidates = ids.filter(id => isEligibleSidebarCandidate(byId[id], id, seen, archived));
					if (candidates.length === 0) return result;
					candidates.sort((a, b) => finiteActivityTime(byId[b]?.updatedAt) - finiteActivityTime(byId[a]?.updatedAt));
					const windowCandidates = candidates.length > maxCandidates ? candidates.slice(0, maxCandidates) : candidates;
					// 官方页已标记 hasMore 时只需补齐到 limit，无需再发额外探测批。
					const targetTotal = page.hasMore ? limit : limit + 1;
```

</details>

**依据 3 · 源码核查**：[src/client.ts:3823-3845](https://github.com/MichengAI/dsh-archive-manager/blob/c19d51dd420ab7a69b07ad0119cbc731aa6f0614/src/client.ts#L3823-L3845)

小于预算时按批次请求，失败保留已读结果。

<details>
<summary>查看原文（23行）</summary>

```text
			const deadline = Date.now() + budgetMs;
			for (let offset = 0; offset < candidates.length; offset += CONTENT_SEARCH_BATCH) {
				if (signal?.aborted === true || existingCount + added.length >= targetTotal) break;
				const remaining = deadline - Date.now();
				if (remaining <= 0) break;
				let outcome: Awaited<ReturnType<typeof awaitSearchBatchWithBudget<Awaited<ReturnType<typeof registry.searchSessionContent>>>>>;
				try {
					outcome = await awaitSearchBatchWithBudget(
						registry.searchSessionContent({ sessionIds: candidates.slice(offset, offset + CONTENT_SEARCH_BATCH), query: needle }),
						remaining,
						signal
					);
				} catch {
					// 补充检索失败绝不能影响官方结果：直接停手。
					break;
				}
				if (outcome.kind !== "ok" || !outcome.value.ok) break;
				const value = outcome.value.value as { items?: { sessionId?: string; snippet?: string }[] } | undefined;
				for (const hit of value?.items ?? []) {
					const id = hit?.sessionId;
					if (typeof id !== "string" || !isEligibleSidebarCandidate(byId[id], id, seen, archived)) continue;
					seen.add(id);
					added.push({ sessionId: id, snippet: typeof hit.snippet === "string" ? hit.snippet : "" });
```

</details>

**依据 4 · 源码核查**：[src/workspace.ts:564-569](https://github.com/MichengAI/dsh-archive-manager/blob/c19d51dd420ab7a69b07ad0119cbc731aa6f0614/src/workspace.ts#L564-L569)

读活动快照或持久化事件。

```text
	async readConversationEvents(sessionId: string) {
        const live = this.ctx.get("sessions")?.get(sessionId);
        if (typeof live?.snapshotEvents === "function") return live.snapshotEvents();
        const persistence = this.ctx.get("sessionPersistence");
        if (!persistence || typeof persistence.open !== "function") throw new Error("当前宿主不支持只读会话，请打开完整会话查看");
        return (await this.readStoredProjectionSource(persistence, sessionId)).events;
```

**依据 5 · 源码核查**：[src/workspace.ts:577-609](https://github.com/MichengAI/dsh-archive-manager/blob/c19d51dd420ab7a69b07ad0119cbc731aa6f0614/src/workspace.ts#L577-L609)

四路并发与按顺序返回结果和失败。

<details>
<summary>查看原文（33行）</summary>

```text
        const { sessionIds, query } = searchInputSchema.parse(input);
        const outcomes: Array<
            | { ok: true; item?: { sessionId: string; seq: number; snippet: string } }
            | { ok: false; failure: { sessionId: string; message: string } }
        > = new Array(sessionIds.length);
        let cursor = 0;
        const workerCount = Math.min(4, sessionIds.length);
        const runWorker = async () => {
            while (cursor < sessionIds.length) {
                const index = cursor++;
                const sessionId = sessionIds[index];
                try {
                    if (verifyKnown && !(await this.sessionKnown(sessionId))) throw new Error("会话不存在，请刷新列表");
                    const messages = await readMessages(sessionId);
                    if (verifyKnown && !(await this.sessionKnown(sessionId))) throw new Error("会话已移除，请刷新列表");
                    const match = findContentMatch(messages, query);
                    outcomes[index] = match ? { ok: true, item: { sessionId, ...match } } : { ok: true };
                } catch (error) {
                    outcomes[index] = { ok: false, failure: { sessionId, message: errorMessage(error).slice(0, 500) } };
                }
            }
        };
        await Promise.all(Array.from({ length: workerCount }, () => runWorker()));
        const items: { sessionId: string; seq: number; snippet: string }[] = [];
        const failures: { sessionId: string; message: string }[] = [];
        for (const outcome of outcomes) {
            if (outcome.ok) {
                if (outcome.item) items.push(outcome.item);
            } else {
                failures.push(outcome.failure);
            }
        }
        return { items, failures };
```

</details>

**依据 6 · 源码核查**：[src/workspace.ts:612-622](https://github.com/MichengAI/dsh-archive-manager/blob/c19d51dd420ab7a69b07ad0119cbc731aa6f0614/src/workspace.ts#L612-L622)

普通与归档适用不同事件读取入口。

<details>
<summary>查看原文（11行）</summary>

```text
    async searchSessionContent(input: unknown) {
        return this.searchContentBatch(
            input,
            async (sessionId) => extractConversation(await this.readConversationEvents(sessionId)),
            true
        );
    }
    /** 输入为限定批次的归档 ID 和关键词，逐条返回命中或失败。 */
    async searchArchivedContent(input: unknown) {
        return this.searchContentBatch(input, (sessionId) => this.readArchivedConversation(sessionId));
    }
```

</details>

#### 缺口

- 未在不同 Host 版本上测补查命中和尾延迟。
  **影响**：缺结果不能解释为正文不存在。
  **进一步探讨**：在合成会话中放入已知词且覆盖近期、越界和归档，分别记召回与响应延迟。

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 冷会话投影何时才可报告重建完成？

**研究主题**：功能与机制、缺陷与关键质疑、工程质量与复用

#### 完整回答

重建是定向修复、并非重新生成转录。按稳定身份和当前日志头部判断冷缓存是否需要处理；日志无法读取、来源不存在、范围失配和已有可用投影均有分支。重建申请与缓存已写入分开：官方 coldSnapshot 请求后轮询 cachedSnapshot，只在回读对象匹配时记完成，超时属于未确认且仍可能稍后完成。用这个方法可见失败发生在查找、读取或保存哪个阶段。若失败先核原始日志及当前投影，避免重复操作或把未确认当作可删除。

#### 证据与依据

**依据 1 · 源码核查**：[src/workspace.ts:841-862](https://github.com/MichengAI/dsh-archive-manager/blob/c19d51dd420ab7a69b07ad0119cbc731aa6f0614/src/workspace.ts#L841-L862)

按身份读持久头部、发现已可用或不合格缓存时跳过。

<details>
<summary>查看原文（22行）</summary>

```text
	async rebuildSessionCaches(input: unknown): Promise<CacheRebuildResult> {
		const { items } = cacheRebuildInput.parse(input);
		const result: CacheRebuildResult = { rebuiltSessionIds: [], skippedSessionIds: [], failures: [] };
		for (const item of [...new Map(items.map(row => [row.sessionId, row])).values()]) {
			await this.enqueueOperation(async () => {
				let stage: "lookup" | "read" | "save" = "lookup";
				try {
					const cache = this.ctx.get("sessionProjectionCache");
					const readHeader = async () => {
						const header = await this.readSessionHeaderDirect(item.sessionId);
						if (header) return header;
						const missing = await this.cacheSourceMissing(item.sessionId, item.identity);
						if (missing === false) throw new Error("The source log exists, but its session header could not be read.");
						if (missing) (result.missingSourceSessionIds ??= []).push(item.sessionId);
						return undefined;
					};
					if (!cache) { stage = "save"; throw new Error("Official session projection cache is unavailable"); }
					// 定向读取持久化头部，不使用工作区可能陈旧的内存索引。
					const header = await readHeader();
					if (!header || cacheIdentity(header) !== item.identity || !(await this.cacheRebuildEligible(header)) || this.usableSessionListCache(header)) {
						result.skippedSessionIds.push(item.sessionId); return;
					}
```

</details>

**依据 2 · 源码核查**：[src/workspace.ts:863-885](https://github.com/MichengAI/dsh-archive-manager/blob/c19d51dd420ab7a69b07ad0119cbc731aa6f0614/src/workspace.ts#L863-L885)

读日志后重新核对生命周期及正式确认时点。

<details>
<summary>查看原文（23行）</summary>

```text
					stage = "read";
					let source;
					try {
						source = await this.readStoredProjectionSource(this.ctx.sessionPersistence, item.sessionId);
					} catch (readError) {
						const confirmed = await this.cacheSourceMissing(item.sessionId, item.identity);
						if (confirmed === true || (confirmed !== false && isSessionNotFoundError(readError, item.sessionId))) {
							this.markMissingCacheSource(item.sessionId, item.identity);
							(result.missingSourceSessionIds ??= []).push(item.sessionId);
							result.skippedSessionIds.push(item.sessionId);
							return;
						}
						throw readError;
					}
					stage = "lookup";
					const current = await readHeader();
					if (!current || cacheIdentity(current) !== item.identity || cacheIdentity(source.meta) !== item.identity || !(await this.cacheRebuildEligible(current))) {
						result.skippedSessionIds.push(item.sessionId); return;
					}
					stage = "save";
					await confirmColdCacheWrite(cache, source);
					result.rebuiltSessionIds.push(item.sessionId);
				} catch (error) { result.failures.push({ sessionId: item.sessionId, stage, message: errorMessage(error).slice(0, 500) }); }
```

</details>

**依据 3 · 源码核查**：[src/cache-rebuild.ts:9-26](https://github.com/MichengAI/dsh-archive-manager/blob/c19d51dd420ab7a69b07ad0119cbc731aa6f0614/src/cache-rebuild.ts#L9-L26)

等待匹配的官方回读，超时不等同取消。

<details>
<summary>查看原文（18行）</summary>

```text
/**
 * coldSnapshot 仅安排容错写入；官方 cachedSnapshot 读取持久化成功后的域状态，
 * 因此只有匹配的回读才能确认保存。超时表示未确认，既不是成功也不是取消。
 * 调用方还须单独串行化生命周期变更，尤其是删除操作。
 */
export async function confirmColdCacheWrite<Meta, Events>(
  cache: ColdCache<Meta, Events>,
  source: { meta: Meta; inheritedEventCount: number; events: Events },
  { attempts = 100, wait = () => new Promise<void>(resolve => setTimeout(resolve, 20)) }: {
    attempts?: number; wait?: () => Promise<void>;
  } = {},
): Promise<CacheSnapshot> {
  const expected = cache.coldSnapshot(source.meta, source.inheritedEventCount, source.events);
  for (let attempt = 0; attempt < attempts; attempt++) {
    if (isDeepStrictEqual(cache.cachedSnapshot(source.meta), expected)) return expected;
    await wait();
  }
  throw new Error("Official cache persistence could not be confirmed; retry is safe only after lifecycle revalidation.");
```

</details>

#### 缺口

- 无真实宿主回读耗时与超时后迟到结果。
  **影响**：无法量化故障时人工恢复成本。
  **进一步探讨**：观察一份离线样本故障时的多次状态回读，不删除原记录。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 移动与批量删除的完成回执怎样处理部分失败？

**研究主题**：功能与机制、工程质量与复用、缺陷与关键质疑

#### 完整回答

移动已保留会话前先拒绝运行、子代理及旁路会话；若没有可重开控制器，内存中的活动归属由底层检查阻止。获准后先释放 handle，再尝试移动。失败按工件、映射和工作区附着逐层补偿，恢复不全以聚合错误明确返回。批量删除另有独立客户端锁和退出流程：Host 响应后立即回传已完成、跳过及失败集合，列表刷新异步，失败项单独保留。用户不能将窗口关闭等同于列表及底层工件全一致。尚未运行跨工作区和永久删除，当前建议验证仅限只读搜索或冷缓存副本。

#### 证据与依据

**依据 1 · 源码核查**：[src/session-lifecycle.ts:181-222](https://github.com/MichengAI/dsh-archive-manager/blob/c19d51dd420ab7a69b07ad0119cbc731aa6f0614/src/session-lifecycle.ts#L181-L222)

需要宿主控制器且排除忙碌和辅助会话后释放。

<details>
<summary>查看原文（42行）</summary>

```text
	const controller =
		ctx.sessionController ??
		(typeof (ctx as unknown as { get?: (k: string) => unknown }).get === "function"
			? ((ctx as unknown as { get: (k: string) => unknown }).get("sessionController") as SessionMoveContext["sessionController"])
			: undefined);

	// 若宿主未提供 sessionController.resolveAgent，则无法在移动后安全重新拉起会话。
	// 为避免会话被 dispose 后变成孤儿，退回普通 operation 分支（由内部检查抛出“会话仍处于打开或运行状态，请先关闭该会话后再移动。”）
	if (typeof controller?.resolveAgent !== "function") {
		return operation();
	}

	const { handle, agent, runtime } = owned;
	const executing =
		agent.busy === true ||
		agent.status === "running" ||
		agent.session?.running === true ||
		agent.session?.status === "running" ||
		agent.session?.status === "ongoing";

	if (executing) {
		throw new Error("该会话正处于执行或运行状态，请等待完成后再移动。");
	}

	const header = agent.session?.header;
	if (header?.origin === "subagent" || (Number(header?.delegationDepth) || 0) > 0) {
		throw new Error("子代理（subagent）会话不支持跨工作区移动。");
	}
	if (header?.origin === "side") {
		throw new Error("旁路（side）会话不支持跨工作区移动。");
	}

	runtime.moving.add(sessionId);
	let failure: unknown = undefined;
	let result: T;

	try {
		await handle.dispose();
		result = await operation();
	} catch (error) {
		failure = error;
		throw error;
```

</details>

**依据 2 · 源码核查**：[src/session-move.ts:467-516](https://github.com/MichengAI/dsh-archive-manager/blob/c19d51dd420ab7a69b07ad0119cbc731aa6f0614/src/session-move.ts#L467-L516)

物理工件、映射与工作区关联逐层补偿，残留上报。

<details>
<summary>查看原文（50行）</summary>

```text
		const rollbackErrors: unknown[] = [];

		// 1. 回滚物理工件（必须优先恢复原工件，因为宿主 attachSession 校验需要读取原工件与真实 header）
		if (stageFile) await rm(stageFile, { force: true }).catch(() => {});
		await rm(targetSessionDir, { recursive: true, force: true }).catch(() => {});
		if (sourceDirMoved) {
			try {
				await mkdir(dirname(sourceSessionDir), { recursive: true });
				await rename(backupDir, sourceSessionDir);
			} catch (restoreErr) {
				rollbackErrors.push(restoreErr);
			}
		}

		// 2. 回滚内存映射与索引状态
		if (header) {
			registry.headers?.set(cleanSessionId, header);
		}
		if (previousPath === undefined) registry.sessionPaths?.delete(cleanSessionId);
		else registry.sessionPaths?.set(cleanSessionId, previousPath);
		restoreInvalidSessionState(registry.invalidSessionPaths, cleanSessionId, previousInvalidPath);
		if (!wasMissing) registry.missingSessionPaths?.delete(cleanSessionId);
		else registry.missingSessionPaths?.add(cleanSessionId);

		// 3. 恢复已解绑的来源工作区关联
		for (const ws of attemptedSources) {
			if (rawWorkspaceSessionIds(ws).includes(cleanSessionId)) continue;
			try {
				await ws.attachSession(cleanSessionId);
				if (!rawWorkspaceSessionIds(ws).includes(cleanSessionId)) {
					throw new Error(`原工作区未恢复会话关联：${ws.id}`);
				}
			} catch (restoreError) {
				rollbackErrors.push(restoreError);
			}
		}

		// 4. 只有来源全部恢复（或未解绑）后，才移除本次新增的目标关联，避免两边都找不到会话
		if (!rollbackErrors.length && targetAttached && !targetHadSession && rawWorkspaceSessionIds(targetWorkspace).includes(cleanSessionId)) {
			try {
				await targetWorkspace.detachSession(cleanSessionId);
			} catch (restoreError) {
				rollbackErrors.push(restoreError);
			}
		}

		if (rollbackErrors.length) {
			throw new AggregateError([error, ...rollbackErrors], `物理移动失败，且未能完整恢复工件或工作区关联：${String(error)}`);
		}
		throw error;
```

</details>

**依据 3 · 源码核查**：[src/client.ts:1395-1434](https://github.com/MichengAI/dsh-archive-manager/blob/c19d51dd420ab7a69b07ad0119cbc731aa6f0614/src/client.ts#L1395-L1434)

批量锁及对完成、跳过、失败和刷新状态分别回填。

<details>
<summary>查看原文（40行）</summary>

```text
				if (batchLock.current || favoriteLock.current || unarchivingSessionIdsRef.current.size > 0) return;
				const { target } = deleteTarget;
				if (target.scope === "sessions" && deriveArchivedBatchIds(workspaceState.archivedSessionIds, workspaceState.items, target, sessions.byId).length === 0) {
					setDeleteTarget(null);
					return;
				}
				batchLock.current = true;
				setBusy(true);
				setError(null);
				setNotice(null);
				setBatchResult(null);
				setBatchProgress(null);
				const runId = ++deleteBatchRun.current;
				let pendingRefreshError: string | null = null;
				try {
					const result = await deleteArchivedSessions(target, {
						onRefreshError: (refreshError) => {
							if (!navigationActive.current || deleteBatchRun.current !== runId || !refreshError) return;
							pendingRefreshError = refreshError;
							setBatchResult((current) => (current && current.kind === "delete" ? { ...current, refreshError } : current));
						},
					});
					if (!navigationActive.current) return;
					const feedback = archivedDeleteFeedback(result, t);
					if (feedback.kind === "error") setError(feedback.message);
					else setNotice(feedback.message);
					const completed = new Set([...result.deletedSessionIds, ...result.skippedSessionIds]);
					setLastArchive((previous) => previous.filter((id) => !completed.has(id)));
					setSelectedSessionIds((current) => current.filter((sessionId) => !completed.has(sessionId)));
					setFavoriteIds((previous) => previous.filter((id) => !completed.has(id)));
					const remaining = result.failures.map((failure) => failure.sessionId);
					retryBatch.current = remaining.length > 0 ? { kind: "delete", ids: remaining, idle: false } : null;
					setBatchResult({
						requested: result.requestedSessionIds,
						succeeded: result.deletedSessionIds,
						skipped: result.skippedSessionIds,
						failures: result.failures,
						remaining,
						refreshError: pendingRefreshError,
						kind: "delete",
```

</details>

**依据 4 · 源码核查**：[src/client.ts:4068-4077](https://github.com/MichengAI/dsh-archive-manager/blob/c19d51dd420ab7a69b07ad0119cbc731aa6f0614/src/client.ts#L4068-L4077)

Host 完成与异步列表刷新存在明确边界。

<details>
<summary>查看原文（10行）</summary>

```text
			const deleteArchivedSessions = async (target: BatchTarget, options?: { onRefreshError?: (refreshError: string | null) => void }) => {
				const registry = ctx.get("remote.workspaceRegistry");
				if (registry === void 0) throw new Error("archive-manager remote service is unavailable");
				const result = await registry.deleteArchivedSessions(target);
				if (!result.ok) throw new Error(result.error.message);
				// 宿主批量删除返回后立即交付结果让弹窗关闭复位，整库刷新后置到后台并通过回调补报刷新错误。
				void refreshSessionList().then((refreshError) => {
					options?.onRefreshError?.(refreshError);
				});
				return result.value;
```

</details>

#### 缺口

- 未验证各宿主版本遇后置刷新异常时的差异或远程备份恢复。
  **影响**：不能扩展到永久删除或批量迁移。
  **进一步探讨**：仅在获授权的隔离备份上核对原始会话、副本与实际列表，结果不明先暂停。

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 怎样验证能找回会话并减少重复排障？

**研究主题**：效果与总成本、采用判断、新假设与验证

#### 完整回答

流转这些状态耗费的主要种类是已有 Host 存储读取、首轮对版本与样本的核对，以及失败后复查日志和列表。先以一组包含中文字串、正文读取故障、冷缓存标题错配的合成会话，比较官方侧栏与补查入口，分别核正确命中、误把未查作无结果以及诊断所耗人工时间。可考虑让补查返回已经读过的候选范围和结束原因，并将其与 cache 回执中的读回边界采用一致提示，避免遇到无结果就重复尝试。如果读者在有无完成范围提示时仍同样重复，或界面理解成本显著增加，假设不成立。

#### 证据与依据

**依据 1 · 源码核查**：[src/client.ts:3823-3845](https://github.com/MichengAI/dsh-archive-manager/blob/c19d51dd420ab7a69b07ad0119cbc731aa6f0614/src/client.ts#L3823-L3845)

临时限时检索退出并不保证候选耗尽。

<details>
<summary>查看原文（23行）</summary>

```text
			const deadline = Date.now() + budgetMs;
			for (let offset = 0; offset < candidates.length; offset += CONTENT_SEARCH_BATCH) {
				if (signal?.aborted === true || existingCount + added.length >= targetTotal) break;
				const remaining = deadline - Date.now();
				if (remaining <= 0) break;
				let outcome: Awaited<ReturnType<typeof awaitSearchBatchWithBudget<Awaited<ReturnType<typeof registry.searchSessionContent>>>>>;
				try {
					outcome = await awaitSearchBatchWithBudget(
						registry.searchSessionContent({ sessionIds: candidates.slice(offset, offset + CONTENT_SEARCH_BATCH), query: needle }),
						remaining,
						signal
					);
				} catch {
					// 补充检索失败绝不能影响官方结果：直接停手。
					break;
				}
				if (outcome.kind !== "ok" || !outcome.value.ok) break;
				const value = outcome.value.value as { items?: { sessionId?: string; snippet?: string }[] } | undefined;
				for (const hit of value?.items ?? []) {
					const id = hit?.sessionId;
					if (typeof id !== "string" || !isEligibleSidebarCandidate(byId[id], id, seen, archived)) continue;
					seen.add(id);
					added.push({ sessionId: id, snippet: typeof hit.snippet === "string" ? hit.snippet : "" });
```

</details>

**依据 2 · 源码核查**：[src/cache-rebuild.ts:14-26](https://github.com/MichengAI/dsh-archive-manager/blob/c19d51dd420ab7a69b07ad0119cbc731aa6f0614/src/cache-rebuild.ts#L14-L26)

回读确认可作为明确的状态对照。

<details>
<summary>查看原文（13行）</summary>

```text
export async function confirmColdCacheWrite<Meta, Events>(
  cache: ColdCache<Meta, Events>,
  source: { meta: Meta; inheritedEventCount: number; events: Events },
  { attempts = 100, wait = () => new Promise<void>(resolve => setTimeout(resolve, 20)) }: {
    attempts?: number; wait?: () => Promise<void>;
  } = {},
): Promise<CacheSnapshot> {
  const expected = cache.coldSnapshot(source.meta, source.inheritedEventCount, source.events);
  for (let attempt = 0; attempt < attempts; attempt++) {
    if (isDeepStrictEqual(cache.cachedSnapshot(source.meta), expected)) return expected;
    await wait();
  }
  throw new Error("Official cache persistence could not be confirmed; retry is safe only after lifecycle revalidation.");
```

</details>

#### 缺口

- 无同任务对照及读取压力实测。
  **影响**：无法判断总负担是否降低。
  **进一步探讨**：固定同一组转录、查询与 Host，分别收集人工用时及命中结果。

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)
