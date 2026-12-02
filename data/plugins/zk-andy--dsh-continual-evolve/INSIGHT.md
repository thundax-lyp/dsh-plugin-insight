# DSH Continual Evolve

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)

源码版本：[2de6128](https://github.com/ZK-Andy/dsh-continual-evolve/tree/2de6128c2624bda7095621bc14f428177859742e)

<!-- BEGIN META -->
[![GitHub ★ 23](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=23&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/ZK-Andy/dsh-continual-evolve) [![npm 30d 4,524](https://img.shields.io/static/v1?label=npm+30d&message=4%2C524&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-continual-evolve) [![最新发布 2026-11-03](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-03&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-continual-evolve)
<!-- END META -->

> **功能**：将可受审查的会话记忆、模型提案与本地数据库接入 DSH。

> **亮点**：[Q01](#research-q01) 保留可查写入记录及会话注入。

> **主要限制**：[Q02](#research-q02) 模型可见内容和持久数据如何退出？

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
  - [Q01 · 什么记忆管理工作进入 DSH？](#detail-section-11)
  - [Q02 · 写入、模型调用和库失败分别有什么边界？](#detail-section-12)
  - [Q03 · 如何小范围验证并退出？](#detail-section-13)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：[Q01](#research-q01) 跨会话找回已核项目事实。

手工文件和提示补充。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 事件监听 | 会话记忆入口 | 真实存储和模型数据治理 |
| 后台 | 提案和数据库账本 | 真实存储和模型数据治理 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| DSH 宿主及 SQLite | 是 | 数据库和会话接入 | 回原流程 |
| 已审核模型与数据 | 提案需要 | 确认出站与保留 | 不启用提案 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 观察 | 只用明确可公开的小型项目记录对照 | 与旧路径结果一致 |
| 退出 | 记录相同任务的证据可回查与退出 | 原流程可继续 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 试用 | 本地存储和额外模型调用 | 环境核对和对照 | 实际投入未测 |
| 退出 | 数据库、日志及会话内容 | 恢复及核对 | 实际耗时未测 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 实际增量 | 保留可查写入记录及会话注入。 | 任务收益及频率 |
| 退出 | 源码路径可查 | 实测恢复成本 |

> **思考**：[Q02](#research-q02) 模型可见内容和持久数据如何退出？

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01) 保留可查写入记录及会话注入。

会话挂载、模型提案和事务账本分别实现。

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q02](#research-q02) 模型可见内容和持久数据如何退出？

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q03](#research-q03) 记录相同任务的证据可回查与退出

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定源码核查，真实宿主及用户任务未验。

- 已检查：作者 README、包清单、源码路径 cordis.patch.yml、package.json、src/index.ts、src/services/extraction-propose.ts、src/services/memory-apply.ts 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定根插件的正常授权使用。
- 下一步：仅固定源码静读。

**分析版本**

- **仓库**：[ZK-Andy/dsh-continual-evolve](https://github.com/ZK-Andy/dsh-continual-evolve)
- **版本号**：0.19.4（[固定提交 2de6128](https://github.com/ZK-Andy/dsh-continual-evolve/tree/2de6128c2624bda7095621bc14f428177859742e)）
- **版本日期**：2026-11-03（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q03](#research-q03) 跨会话回查可减少重复输入。

仅固定源码静读。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 234 | 12579 | — | — | 263216 |
| .js | source | 1 | 1946 | 1667 | 220 | — |
| .ts | source | 108 | 20984 | 14758 | 5096 | — |
| .ts | test | 78 | 14830 | 12928 | 530 | — |
| .md | example | 19 | 136 | — | — | 547 |
| .ts | example | 23 | 117 | 83 | 21 | — |
| .js | example | 3 | 4 | 3 | 1 | — |

</details>

**活跃度**

[![Issue 未关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/ZK-Andy/dsh-continual-evolve/issues?q=is%3Aissue+is%3Aopen)

暂未获取：近30天新建、近30天关闭。

统计日期：2026-12-02。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：初次研究固定 2de6128c2624bda7095621bc14f428177859742e，核对任务增量、采用边界和回退。

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 什么记忆管理工作进入 DSH？

**研究主题**：场景与需求、贡献与相对优势、功能与机制

#### 完整回答

宿主打开中心记忆库后装配工具等入口，并在会话提示区接入数据库读取。若提案抽取按配置和宿主依赖装配，可在模型调用后落入受控写路径。相较手工笔记，它能跨会话保留和检索选择的项目记录。

#### 证据与依据

**依据 1 · 源码核查**：[package.json:37-48](https://github.com/ZK-Andy/dsh-continual-evolve/blob/2de6128c2624bda7095621bc14f428177859742e/package.json#L37-L48)

根 bundle 和 Web 客户端

<details>
<summary>查看原文（12行）</summary>

```text
  "dsh": {
    "bundle": {
      "patch": "./cordis.patch.yml"
    },
    "client": {
      "inject": [
        "@deepseek-ai/dsh-client-locale",
        "@deepseek-ai/dsh-client-ui-settings",
        "@deepseek-ai/dsh-client-ui-theme"
      ],
      "platform": "web"
    }
```

</details>

**依据 2 · 源码核查**：[cordis.patch.yml:7-9](https://github.com/ZK-Andy/dsh-continual-evolve/blob/2de6128c2624bda7095621bc14f428177859742e/cordis.patch.yml#L7-L9)

挂载根记忆插件

```text
- insert:
    - id: continual-evolve
      name: 'dsh-continual-evolve'
```

**依据 3 · 源码核查**：[src/index.ts:234-265](https://github.com/ZK-Andy/dsh-continual-evolve/blob/2de6128c2624bda7095621bc14f428177859742e/src/index.ts#L234-L265)

实际打开库并装配提案与审查

<details>
<summary>查看原文（32行）</summary>

```text
export function apply(host: HostContext, config: EvolveConfig): void {
	if (config.memoryIndex?.enabled === false) {
		return;
	}
	const state: StoreState = { store: undefined, toolsAvailable: false };
	// One log face for the whole plugin, writing to the store once it is open.
	// Created before the store exists: the early mounts and the failure path
	// below call it, and lines written before readiness are dropped.
	const log = createPluginLog(() => state.store);
	void openMemoryStore().then(
		(store) => {
			state.store = store;
			// Retention has no scheduler: the day-throttled check rides mount and
			// every log write, so the ledgers stay bounded in a long-lived process.
			try {
				pruneIfDue(store);
			} catch (error) {
				log.warn("prune-failed", `ledger retention skipped: ${error instanceof Error ? error.message : String(error)}`);
			}
			mountToolsWhenAvailable(host, store, state, log);
			mountCreatorSkillsWhenAvailable(host, log);
			mountExtractionWhenAvailable(host, store, config.memoryIndex?.extraction !== false, log);
			// One live reader built by the root, shared by the loop and the card:
			// volatile config is unpacked here, never in the mounts.
			const readReviewSettings = readReviewSettingsOf(config);
			mountReviewWhenAvailable(host, store, { enabled: readReviewSettings().enabled, read: readReviewSettings }, log);
			mountSettingsPresentation(host, log);
			if (config.memoryCard?.enabled !== false) {
				mountCardWhenAvailable(host, store, readReviewSettings, log);
			}
			log.info("section-registered", "continual-evolve memory section registered (central SQLite store, sole-writer gates)");
			// Which build this process holds versus what is on disk: the one line
```

</details>

**依据 4 · 源码核查**：[src/index.ts:288-308](https://github.com/ZK-Andy/dsh-continual-evolve/blob/2de6128c2624bda7095621bc14f428177859742e/src/index.ts#L288-L308)

会话事件与提示区挂载

<details>
<summary>查看原文（21行）</summary>

```text
	// Post-compact re-injection: the same `session/event` + `compaction/start`
	// the extraction scheduler drains on (no new host capability assumed). A
	// host without session events keeps the previous freeze behavior.
	const events = host as HostContext & Partial<{ on: (event: string, handler: (...args: never[]) => void) => unknown }>;
	if (typeof events.on === "function") {
		try {
			events.on("session/event", (session: unknown, event: unknown) => {
				const id = (session as { id?: unknown } | undefined)?.id;
				const type = (event as { type?: unknown } | undefined)?.type;
				if (type === "compaction/start" && typeof id === "string" && id.length > 0) {
					frozen.invalidate(id);
				}
			});
		} catch {
			// A host that refuses the subscription keeps frozen sections;
			// nothing to report through a store that may not be open yet.
		}
	}
	host.systemPrompt.section({
		name: MEMORY_SECTION_NAME,
		order: config.memoryIndex?.order ?? DEFAULT_MEMORY_SECTION_ORDER,
```

</details>

**依据 5 · 源码核查**：[src/services/extraction-propose.ts:49-72](https://github.com/ZK-Andy/dsh-continual-evolve/blob/2de6128c2624bda7095621bc14f428177859742e/src/services/extraction-propose.ts#L49-L72)

提案流程发起模型调用

<details>
<summary>查看原文（24行）</summary>

```text
	return {
		name: "extraction-propose",
		async handle(item: ExtractionItem): Promise<ChainOutcome> {
			const prompt = buildExtractionPrompt(item);
			const started = Date.now();
			const answer = await runProposalCall(item, prompt, started);
			if (answer === undefined) {
				return "handled";
			}
			return settleProposalAnswer(item, answer, prompt, started);
		},
	};
}

/** Run the one expensive call; an llm failure is ledgered here and reads as handled. */
async function runProposalCall(
	item: ExtractionItem,
	prompt: string,
	started: number,
): Promise<SubagentAnswer<ParsedAnswer> | undefined> {
	const { store } = item.deps;
	try {
		const answer = await item.loader.run(extractionMain, prompt);
		// The full call carries the proposal payload: a cut stream is a failure.
```

</details>

#### 缺口

- 未运行真实宿主
  **影响**：注入大小与查全率 unknown
  **进一步探讨**：只用明确可公开的小型项目记录对照

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 写入、模型调用和库失败分别有什么边界？

**研究主题**：工程质量与复用、依赖、兼容与流程、缺陷与关键质疑

#### 完整回答

提案由额外模型调用生成，随后经数据库批次校验。成功提交正文及账本，失败不应保留半批，但运行效果仍须验证。存储不可用时 Host 本身继续，记忆库不就绪，早期失败信息可能有限。是否接受模型输入、留存和退出数据需单独治理。

#### 证据与依据

**依据 1 · 源码核查**：[src/index.ts:234-265](https://github.com/ZK-Andy/dsh-continual-evolve/blob/2de6128c2624bda7095621bc14f428177859742e/src/index.ts#L234-L265)

实际打开库并装配提案与审查

<details>
<summary>查看原文（32行）</summary>

```text
export function apply(host: HostContext, config: EvolveConfig): void {
	if (config.memoryIndex?.enabled === false) {
		return;
	}
	const state: StoreState = { store: undefined, toolsAvailable: false };
	// One log face for the whole plugin, writing to the store once it is open.
	// Created before the store exists: the early mounts and the failure path
	// below call it, and lines written before readiness are dropped.
	const log = createPluginLog(() => state.store);
	void openMemoryStore().then(
		(store) => {
			state.store = store;
			// Retention has no scheduler: the day-throttled check rides mount and
			// every log write, so the ledgers stay bounded in a long-lived process.
			try {
				pruneIfDue(store);
			} catch (error) {
				log.warn("prune-failed", `ledger retention skipped: ${error instanceof Error ? error.message : String(error)}`);
			}
			mountToolsWhenAvailable(host, store, state, log);
			mountCreatorSkillsWhenAvailable(host, log);
			mountExtractionWhenAvailable(host, store, config.memoryIndex?.extraction !== false, log);
			// One live reader built by the root, shared by the loop and the card:
			// volatile config is unpacked here, never in the mounts.
			const readReviewSettings = readReviewSettingsOf(config);
			mountReviewWhenAvailable(host, store, { enabled: readReviewSettings().enabled, read: readReviewSettings }, log);
			mountSettingsPresentation(host, log);
			if (config.memoryCard?.enabled !== false) {
				mountCardWhenAvailable(host, store, readReviewSettings, log);
			}
			log.info("section-registered", "continual-evolve memory section registered (central SQLite store, sole-writer gates)");
			// Which build this process holds versus what is on disk: the one line
```

</details>

**依据 2 · 源码核查**：[src/services/extraction-propose.ts:49-72](https://github.com/ZK-Andy/dsh-continual-evolve/blob/2de6128c2624bda7095621bc14f428177859742e/src/services/extraction-propose.ts#L49-L72)

提案流程发起模型调用

<details>
<summary>查看原文（24行）</summary>

```text
	return {
		name: "extraction-propose",
		async handle(item: ExtractionItem): Promise<ChainOutcome> {
			const prompt = buildExtractionPrompt(item);
			const started = Date.now();
			const answer = await runProposalCall(item, prompt, started);
			if (answer === undefined) {
				return "handled";
			}
			return settleProposalAnswer(item, answer, prompt, started);
		},
	};
}

/** Run the one expensive call; an llm failure is ledgered here and reads as handled. */
async function runProposalCall(
	item: ExtractionItem,
	prompt: string,
	started: number,
): Promise<SubagentAnswer<ParsedAnswer> | undefined> {
	const { store } = item.deps;
	try {
		const answer = await item.loader.run(extractionMain, prompt);
		// The full call carries the proposal payload: a cut stream is a failure.
```

</details>

**依据 3 · 源码核查**：[src/services/memory-apply.ts:96-130](https://github.com/ZK-Andy/dsh-continual-evolve/blob/2de6128c2624bda7095621bc14f428177859742e/src/services/memory-apply.ts#L96-L130)

验证与应用在事务内，成功与账本共同提交

<details>
<summary>查看原文（35行）</summary>

```text
	db.database.exec("BEGIN");
	for (const proposal of proposals) {
		const outcome = applyOne(db, ctx, proposal, files);
		outcomes.push(outcome);
		if (!outcome.ok) {
			break;
		}
	}
	const applied = outcomes.every((outcome) => outcome.ok);
	const status = applied ? "applied" : "rejected";
	const ledger: LedgerEntry = {
		runId,
		sessionId: ctx.sessionId,
		workspaceId: ctx.workspaceId,
		trigger: ctx.trigger,
		decision: ctx.decision,
		status,
		durationMs: Date.now() - started,
		model: ctx.model,
		usage: ctx.usage,
		cheapUsage: ctx.cheapUsage,
		cheapError: ctx.cheapError,
		classifyUsage: ctx.classifyUsage,
		classifyError: ctx.classifyError,
		promptJson: ctx.promptJson !== undefined && shouldStorePromptJson(runId, status) ? ctx.promptJson : undefined,
		droppedWarnings: ctx.droppedWarnings,
		files: applied ? files : [],
	};
	if (!applied) {
		ledger.decision = `${ctx.decision ?? ""} first failure: ${outcomes.find((o) => !o.ok)?.reason ?? ""}`.trim();
	}
	if (applied) {
		// Body and audit row commit together: a ledger write that fails rolls the
		// body back instead of leaving an edit with no trace (2026-10-16).
		commitWithLedger(db.database, () => writeMemoryLedger(db.ledger, ledger));
```

</details>

**依据 4 · 源码核查**：[src/index.ts:270-275](https://github.com/ZK-Andy/dsh-continual-evolve/blob/2de6128c2624bda7095621bc14f428177859742e/src/index.ts#L270-L275)

库失败降级

```text
		(_error: unknown) => {
			// node:sqlite missing (old runtime) or the database unusable: degrade
			// to a no-op plugin, never take the host down. Nothing is logged: the
			// store is this plugin's only log home, and it is the thing that just
			// failed — the host's logger has no sink to fall back on.
		},
```

#### 缺口

- 无实际并发、模型出站及事务故障验收
  **影响**：不能推出真实追回或隔离
  **进一步探讨**：对照受控错误和数据治理策略

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 如何小范围验证并退出？

**研究主题**：效果与总成本、采用判断、新假设与验证

#### 完整回答

需要长期复用项目事实的人可在隔离配置观察公开样本。相较手工笔记，插件执行受校验提案和会话注入。出现过期事实被写入、持久权限不清或退出后仍注入时停用，并回到原文和手工记录。

#### 证据与依据

**依据 1 · 源码核查**：[src/index.ts:234-265](https://github.com/ZK-Andy/dsh-continual-evolve/blob/2de6128c2624bda7095621bc14f428177859742e/src/index.ts#L234-L265)

实际打开库并装配提案与审查

<details>
<summary>查看原文（32行）</summary>

```text
export function apply(host: HostContext, config: EvolveConfig): void {
	if (config.memoryIndex?.enabled === false) {
		return;
	}
	const state: StoreState = { store: undefined, toolsAvailable: false };
	// One log face for the whole plugin, writing to the store once it is open.
	// Created before the store exists: the early mounts and the failure path
	// below call it, and lines written before readiness are dropped.
	const log = createPluginLog(() => state.store);
	void openMemoryStore().then(
		(store) => {
			state.store = store;
			// Retention has no scheduler: the day-throttled check rides mount and
			// every log write, so the ledgers stay bounded in a long-lived process.
			try {
				pruneIfDue(store);
			} catch (error) {
				log.warn("prune-failed", `ledger retention skipped: ${error instanceof Error ? error.message : String(error)}`);
			}
			mountToolsWhenAvailable(host, store, state, log);
			mountCreatorSkillsWhenAvailable(host, log);
			mountExtractionWhenAvailable(host, store, config.memoryIndex?.extraction !== false, log);
			// One live reader built by the root, shared by the loop and the card:
			// volatile config is unpacked here, never in the mounts.
			const readReviewSettings = readReviewSettingsOf(config);
			mountReviewWhenAvailable(host, store, { enabled: readReviewSettings().enabled, read: readReviewSettings }, log);
			mountSettingsPresentation(host, log);
			if (config.memoryCard?.enabled !== false) {
				mountCardWhenAvailable(host, store, readReviewSettings, log);
			}
			log.info("section-registered", "continual-evolve memory section registered (central SQLite store, sole-writer gates)");
			// Which build this process holds versus what is on disk: the one line
```

</details>

**依据 2 · 源码核查**：[src/index.ts:288-308](https://github.com/ZK-Andy/dsh-continual-evolve/blob/2de6128c2624bda7095621bc14f428177859742e/src/index.ts#L288-L308)

会话事件与提示区挂载

<details>
<summary>查看原文（21行）</summary>

```text
	// Post-compact re-injection: the same `session/event` + `compaction/start`
	// the extraction scheduler drains on (no new host capability assumed). A
	// host without session events keeps the previous freeze behavior.
	const events = host as HostContext & Partial<{ on: (event: string, handler: (...args: never[]) => void) => unknown }>;
	if (typeof events.on === "function") {
		try {
			events.on("session/event", (session: unknown, event: unknown) => {
				const id = (session as { id?: unknown } | undefined)?.id;
				const type = (event as { type?: unknown } | undefined)?.type;
				if (type === "compaction/start" && typeof id === "string" && id.length > 0) {
					frozen.invalidate(id);
				}
			});
		} catch {
			// A host that refuses the subscription keeps frozen sections;
			// nothing to report through a store that may not be open yet.
		}
	}
	host.systemPrompt.section({
		name: MEMORY_SECTION_NAME,
		order: config.memoryIndex?.order ?? DEFAULT_MEMORY_SECTION_ORDER,
```

</details>

**依据 3 · 源码核查**：[src/services/extraction-propose.ts:49-72](https://github.com/ZK-Andy/dsh-continual-evolve/blob/2de6128c2624bda7095621bc14f428177859742e/src/services/extraction-propose.ts#L49-L72)

提案流程发起模型调用

<details>
<summary>查看原文（24行）</summary>

```text
	return {
		name: "extraction-propose",
		async handle(item: ExtractionItem): Promise<ChainOutcome> {
			const prompt = buildExtractionPrompt(item);
			const started = Date.now();
			const answer = await runProposalCall(item, prompt, started);
			if (answer === undefined) {
				return "handled";
			}
			return settleProposalAnswer(item, answer, prompt, started);
		},
	};
}

/** Run the one expensive call; an llm failure is ledgered here and reads as handled. */
async function runProposalCall(
	item: ExtractionItem,
	prompt: string,
	started: number,
): Promise<SubagentAnswer<ParsedAnswer> | undefined> {
	const { store } = item.deps;
	try {
		const answer = await item.loader.run(extractionMain, prompt);
		// The full call carries the proposal payload: a cut stream is a failure.
```

</details>

**依据 4 · 源码核查**：[src/services/memory-apply.ts:96-130](https://github.com/ZK-Andy/dsh-continual-evolve/blob/2de6128c2624bda7095621bc14f428177859742e/src/services/memory-apply.ts#L96-L130)

验证与应用在事务内，成功与账本共同提交

<details>
<summary>查看原文（35行）</summary>

```text
	db.database.exec("BEGIN");
	for (const proposal of proposals) {
		const outcome = applyOne(db, ctx, proposal, files);
		outcomes.push(outcome);
		if (!outcome.ok) {
			break;
		}
	}
	const applied = outcomes.every((outcome) => outcome.ok);
	const status = applied ? "applied" : "rejected";
	const ledger: LedgerEntry = {
		runId,
		sessionId: ctx.sessionId,
		workspaceId: ctx.workspaceId,
		trigger: ctx.trigger,
		decision: ctx.decision,
		status,
		durationMs: Date.now() - started,
		model: ctx.model,
		usage: ctx.usage,
		cheapUsage: ctx.cheapUsage,
		cheapError: ctx.cheapError,
		classifyUsage: ctx.classifyUsage,
		classifyError: ctx.classifyError,
		promptJson: ctx.promptJson !== undefined && shouldStorePromptJson(runId, status) ? ctx.promptJson : undefined,
		droppedWarnings: ctx.droppedWarnings,
		files: applied ? files : [],
	};
	if (!applied) {
		ledger.decision = `${ctx.decision ?? ""} first failure: ${outcomes.find((o) => !o.ok)?.reason ?? ""}`.trim();
	}
	if (applied) {
		// Body and audit row commit together: a ledger write that fails rolls the
		// body back instead of leaving an edit with no trace (2026-10-16).
		commitWithLedger(db.database, () => writeMemoryLedger(db.ledger, ledger));
```

</details>

#### 缺口

- 无召回提升、费用和长期维护数据
  **影响**：长期采用需对照
  **进一步探讨**：记录相同任务的证据可回查与退出

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)
