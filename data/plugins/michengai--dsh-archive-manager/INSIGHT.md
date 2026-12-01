# DSH Archive Manager

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

源码版本：[66fdb7a](https://github.com/MichengAI/dsh-archive-manager/tree/66fdb7ac586a86f8a7f3f0223e8d206376068af5)

<!-- BEGIN META -->
[![GitHub ★ 411](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=411&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/MichengAI/dsh-archive-manager) [![npm 30d 120,031](https://img.shields.io/static/v1?label=npm+30d&message=120%2C031&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@michengai/dsh-archive-manager) [![最新发布 2026-11-29](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-29&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@michengai/dsh-archive-manager)
<!-- END META -->

> **功能**：为 DSH 提供会话归档、恢复、收藏、迁移、永久删除和日志诊断。

> **亮点**：[Q01](#research-q01) 把官方缓存重建和读回汇报放在同一管理入口，[Q02](#research-q02) 增加空闲保留会话的可恢复移动路径。

> **主要限制**：[Q01](#research-q01) 的缓存超时可能还有迟到写入，[Q03](#research-q03) 的跨工件补偿也可能失败。危险操作前等待实际状态可查。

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
  - [Q01 · 冷会话标题或列表投影错误时，如何确认修复成功？](#detail-section-11)
  - [Q02 · 新版移动空闲保留会话怎样取得操作窗口，哪些会话应退出流程？](#detail-section-12)
  - [Q03 · 工件移动、缓存刷新和永久删除中，什么证据应保留？](#detail-section-13)
  - [Q04 · 怎样选择低风险试用，并验证是否值得增加持久操作回执？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：会话原始转录仍在、但列表冷缓存显示旧标题或缺失时，管理者需要修复并知道结果是否已落盘。

原生工作区依然承载投影。仅刷新页面可重新拉取现有结果，管理器另外提供逐项重建、读回和工作区会话操作。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 冷缓存诊断 | 找回可读会话的列表信息 | 官方读回匹配后才确认 |
| 会话迁移 | 移动空闲可恢复会话 | 宿主需要提供释放和重新解析能力 |
| 归档及删除 | 整理会话集合 | 先保留原转录并核对实际目标 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| 兼容 DSH 和官方缓存 | 重建必需 | 复用会话投影 | 不能确认重建 |
| 宿主持久化与 agent 控制 | 移动必需 | 安全定位或重开会话 | 停止移动 |
| 恢复副本 | 试用前必需 | 核对原数据和异常退出 | 保留原记录 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 准备 | 管理者复制无敏感数据的测试会话 | 能恢复原转录 |
| 确认 | 重建并核对官方缓存 | 内容匹配 |
| 退出 | 有未知状态先停手并回读 | 保留恢复依据 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次 | 备份和宿主磁盘 | 建立可恢复样本 | 耗时未测 |
| 持续 | 缓存与工作区读写 | 检查会话和目标 | 净节时未知 |
| 恢复 | 副本空间及重试 | 排查缓存和补偿 | 迟到状态未验证 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 修复冷缓存 | 重建后逐项确认 | 真实完成率 |
| 迁移空闲会话 | 释放和恢复路径 | 中断后恢复比例 |
| 清理 | 保留失败线索 | 跨宿主行为 |

> **思考**：[Q01](#research-q01) 的缓存超时可能还有迟到写入，[Q03](#research-q03) 的跨工件补偿也可能失败。危险操作前等待实际状态可查。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01) 把官方缓存重建和读回汇报放在同一管理入口，[Q02](#research-q02) 增加空闲保留会话的可恢复移动路径。

对官方缓存、物理工件和工作区关联分别核对。多层操作增加了诊断抓手，也要求保留每层状态。

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q01](#research-q01) 的缓存超时可能还有迟到写入，[Q03](#research-q03) 的跨工件补偿也可能失败。危险操作前等待实际状态可查。

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q04](#research-q04) 先单独试冷缓存重建，并有原始副本。超时先回读，不扩大到迁移和删除。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

已核查源码的宿主挂载、冷缓存、会话移动与补偿。尚无真实宿主、兼容版本及中断恢复证据。

- 已检查：作者 README、包清单、源码路径 cordis.patch.yml、src/cache-rebuild.ts、src/client.ts、src/index.ts、src/session-lifecycle.ts、src/session-move.ts、src/workspace.ts 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：抽读宿主挂载、冷缓存和会话生命周期，未审全部 UI、远程部署或宿主内部实现。
- 下一步：以后使用无敏感会话副本验证缓存延迟、迁移失败及恢复。未运行插件。

**分析版本**

- **仓库**：[MichengAI/dsh-archive-manager](https://github.com/MichengAI/dsh-archive-manager)
- **版本号**：1.5.1（[固定提交 66fdb7a](https://github.com/MichengAI/dsh-archive-manager/tree/66fdb7ac586a86f8a7f3f0223e8d206376068af5)）
- **版本日期**：2026-11-29（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q04](#research-q04) 提出持久化回执和官方读回证据一起保留，使断连后少做重复修复，尚待验证。

以后使用无敏感会话副本验证缓存延迟、迁移失败及恢复。未运行插件。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 11 | 3200 | — | — | 45231 |
| .js | source | 19 | 3513 | 3437 | 94 | — |
| .mjs | source | 8 | 618 | 548 | 28 | — |
| .ts | source | 28 | 11164 | 10146 | 626 | — |
| .mjs | test | 44 | 11878 | 10574 | 409 | — |
| .mjs | example | 4 | 627 | 589 | 23 | — |
| .ts | test | 1 | 30 | 19 | 9 | — |

</details>

**活跃度**

[![Issue 未关闭 1](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=1&color=737b86&logo=github)](https://github.com/MichengAI/dsh-archive-manager/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 22](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=22&color=737b86&logo=github)](https://github.com/MichengAI/dsh-archive-manager/issues?q=is%3Aissue+created%3A2026-11-01T04%3A48%3A20.777Z..2026-12-01T04%3A48%3A20.777Z) [![近30天关闭 22](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=22&color=737b86&logo=github)](https://github.com/MichengAI/dsh-archive-manager/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-01T04%3A48%3A20.777Z..2026-12-01T04%3A48%3A20.777Z)



统计日期：2026-12-01。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：判断 DSH 管理者怎样确认冷会话缓存修复，何时可移动空闲会话，以及哪些失败需要从备份恢复。

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 冷会话标题或列表投影错误时，如何确认修复成功？

**研究主题**：场景与需求、功能与机制、贡献与相对优势、依赖、兼容与流程

#### 完整回答

适合能访问宿主会话和备份、希望修复仍存在的历史条目的管理者。Cordis 补丁保留官方工作区，再挂载管理器；宿主先登记设置路由再安装业务服务。缓存重建按候选项处理，跳过物理或状态不合条件的条目，使用宿主 coldSnapshot 安排写入，再轮询 cachedSnapshot 对比内容。匹配才确认，超时表示等待期间未读到对应结果，可能还有迟到写入。与只刷新页面或重启进程相比，增量是利用现有日志重放官方投影并给出逐项结果，不把修列表当恢复原始记录。

#### 证据与依据

**依据 1 · 源码核查**：[cordis.patch.yml:12-16](https://github.com/MichengAI/dsh-archive-manager/blob/66fdb7ac586a86f8a7f3f0223e8d206376068af5/cordis.patch.yml#L12-L16)

保留官方工作区并插入管理器。

```text
- id: ui-workspace
  disabled: false
- insert:
    - id: ui-workspace-archive-manager
      name: '@michengai/dsh-archive-manager'
```

**依据 2 · 源码核查**：[src/index.ts:253-274](https://github.com/MichengAI/dsh-archive-manager/blob/66fdb7ac586a86f8a7f3f0223e8d206376068af5/src/index.ts#L253-L274)

宿主安装、失败处置和释放。

<details>
<summary>查看原文（22行）</summary>

```text
async function apply(ctx: Context, _config?: PluginConfig) {
	let disposeSettingsRoutes = () => {};

	try {
		disposeSettingsRoutes = registerSettingsRoutes(ctx as HostContext);
	} catch (error) {
		ctx.logger?.warn?.(`archive-manager: settings routes skipped: ${String(error)}`);
	}

	let disposeHost: () => void | Promise<void>;
	try {
		disposeHost = await installHost(ctx);
	} catch (error) {
		disposeSettingsRoutes();
		throw error;
	}
	return async () => {
		try {
			disposeSettingsRoutes();
		} finally {
			await disposeHost();
		}
```

</details>

**依据 3 · 源码核查**：[src/workspace.ts:816-862](https://github.com/MichengAI/dsh-archive-manager/blob/66fdb7ac586a86f8a7f3f0223e8d206376068af5/src/workspace.ts#L816-L862)

候选、跳过与重建回读。

<details>
<summary>查看原文（47行）</summary>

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
			});
		}
```

</details>

**依据 4 · 源码核查**：[src/cache-rebuild.ts:14-26](https://github.com/MichengAI/dsh-archive-manager/blob/66fdb7ac586a86f8a7f3f0223e8d206376068af5/src/cache-rebuild.ts#L14-L26)

官方快照写入与匹配须分开。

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

- 未在宿主核对延迟、断连后和晚到写入。
  **影响**：每项结果只能说明当前等待是否已确认。
  **进一步探讨**：用隔离冷会话记录重建前后投影和原始日志摘要。

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 新版移动空闲保留会话怎样取得操作窗口，哪些会话应退出流程？

**研究主题**：功能与机制、缺陷与关键质疑、工程质量与复用

#### 完整回答

被生命周期控制跟踪的空闲会话，可在宿主提供重新解析 agent 的前提下临时释放，再执行工作区移动；缺少该能力会进入旧操作检查。运行、忙碌、子 Agent 或 side 来源会被拒绝。移动中设置会话标记，释放原句柄后执行存储操作，finally 中再按原会话 ID 解析。客户端也将 subagent 和 side 判为辅助范围。这里重建的是会话对应的宿主 agent，是否恢复工作目录和可交互状态取决于宿主接口和失败分支，不应强移仍运行会话。

#### 证据与依据

**依据 1 · 源码核查**：[src/session-lifecycle.ts:170-212](https://github.com/MichengAI/dsh-archive-manager/blob/66fdb7ac586a86f8a7f3f0223e8d206376068af5/src/session-lifecycle.ts#L170-L212)

只有具备恢复能力才进入释放路径；过滤运行和辅助来源。

<details>
<summary>查看原文（43行）</summary>

```text
export async function withReleasedSession<T>(
	ctx: SessionMoveContext,
	sessionId: string,
	operation: () => Promise<T>,
	options?: { targetPath?: string }
): Promise<T> {
	const owned = lifecycleFor(ctx as { agents?: unknown; get?(name: string): unknown }, sessionId);
	if (!owned) {
		return operation();
	}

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

```

</details>

**依据 2 · 源码核查**：[src/session-lifecycle.ts:213-240](https://github.com/MichengAI/dsh-archive-manager/blob/66fdb7ac586a86f8a7f3f0223e8d206376068af5/src/session-lifecycle.ts#L213-L240)

移动窗口标记、释放、操作和 finally 重新解析。

<details>
<summary>查看原文（28行）</summary>

```text
	runtime.moving.add(sessionId);
	let failure: unknown = undefined;
	let result: T;

	try {
		await handle.dispose();
		result = await operation();
	} catch (error) {
		failure = error;
		throw error;
	} finally {
		runtime.handles.delete(sessionId);
		try {
			if (typeof controller?.resolveAgent === "function") {
				const restored = (await migrationContext.run(runtime, () =>
					controller.resolveAgent!(sessionId)
				)) as { agent?: AgentLike; error?: unknown } | undefined;

				if (restored?.error) {
					throw restored.error;
				}

				// 双保险：新 Agent 恢复后立即解除 moving 标记（物理排他期已过），即使后续 set 异常也能确保状态干净
				runtime.moving.delete(sessionId);

				if (!failure && options?.targetPath && restored?.agent) {
					const workingDirectory =
						ctx.workingDirectory ??
```

</details>

**依据 3 · 源码核查**：[src/client.ts:1718-1724](https://github.com/MichengAI/dsh-archive-manager/blob/66fdb7ac586a86f8a7f3f0223e8d206376068af5/src/client.ts#L1718-L1724)

客户端的辅助会话过滤。

```text
		}
		/** 判断会话来源是否属于侧栏与归档整理均应隐藏的附属会话（子代理或旁路会话）。 */
		function isHiddenSessionOrigin(origin: string | undefined): boolean {
			return origin === "subagent" || origin === "side";
		}
		/**
		 * 判断会话是否属于当前工作区主任务侧栏的候选。
```

#### 缺口

- 未实测真实宿主保留句柄、重开和在途操作。
  **影响**：迁移判据需包含之后能重新观察原会话。
  **进一步探讨**：用可丢弃会话分别验证空闲、运行、side 和宿主缺少接口的行为。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 工件移动、缓存刷新和永久删除中，什么证据应保留？

**研究主题**：功能与机制、缺陷与关键质疑、工程质量与复用、效果与总成本

#### 完整回答

物理移动先用宿主定位源目标，拒绝已发现的同名冲突，读取和改写目标头，并在移动前再检查会话释放状态。源目录改名到备份后，暂存并替换目标文件，读回非空再更新映射。异常时尝试先恢复物理工件，再恢复映射、来源关联，来源恢复有错误时不会主动撤掉新目标关联，并可抛聚合错误。这是补偿流程，校验和最后清理不能证明任意崩溃后都有自动恢复。永久删除则先处理缓存、后代及物理工件，成功后再移除归档记账和索引。缓存回读超时后应先确认有无迟到写入，保持原工件和失败线索。

#### 证据与依据

**依据 1 · 源码核查**：[src/session-move.ts:349-391](https://github.com/MichengAI/dsh-archive-manager/blob/66fdb7ac586a86f8a7f3f0223e8d206376068af5/src/session-move.ts#L349-L391)

宿主定位、目标冲突、备份和改写预检。

<details>
<summary>查看原文（43行）</summary>

```text
			if (!persistence || typeof persistence.locate !== "function") {
				throw new Error("当前持久化后端不支持物理定位，无法跨工作区移动会话。");
			}

	const sourceLoc = persistence.locate({ id: cleanSessionId, cwd: header.cwd });
	const targetLoc = persistence.locate({ id: cleanSessionId, cwd: targetPath });
	if (!sourceLoc || !targetLoc || !sourceLoc.path || !targetLoc.path) {
		throw new Error("持久化后端无法定位会话工件路径。");
	}
	const sourceLogPath = sourceLoc.path;
	const targetLogPath = targetLoc.path;
	const sourceSessionDir = dirname(sourceLogPath);
	const targetSessionDir = dirname(targetLogPath);

	// 检查目标位置是否已存在同名冲突工件
	let targetOccupied = false;
	try {
		await stat(targetLogPath);
		targetOccupied = true;
	} catch {}
	if (targetOccupied) {
		throw new Error(`目标工作区已存在同名会话工件，拒绝覆盖: ${targetLogPath}`);
	}

	const persistenceRoot = persistence.root ?? persistence.config?.root;
	const backupRoot = persistenceRoot
		? join(dirname(resolve(persistenceRoot)), "dsham-move-backup")
		: join(dirname(sourceSessionDir), ".dsham-move-backup");
	await mkdir(backupRoot, { recursive: true });
	const safeSessionName = encodeURIComponent(cleanSessionId).replace(/%/g, "~");
	const backupDir = join(backupRoot, `${safeSessionName}-${process.pid}-${Date.now()}`);

	const isZstd = sourceLogPath.endsWith(".zstd");
	const sourceBytes = await readFile(sourceLogPath);
	const newBytes = rewriteSessionArtifactCwd(sourceBytes, targetPath, isZstd);

	// 验证改写后的新数据第一行是否正确
	if (isZstd) {
		const f0 = zlib.zstdDecompressSync(newBytes);
		const f0Obj = JSON.parse(f0.toString("utf8").split("\n")[0]);
		if (f0Obj.id !== cleanSessionId || f0Obj.cwd !== targetPath) {
			throw new Error("迁移前校验失败：数据改写验证未通过。");
		}
```

</details>

**依据 2 · 源码核查**：[src/session-move.ts:394-428](https://github.com/MichengAI/dsh-archive-manager/blob/66fdb7ac586a86f8a7f3f0223e8d206376068af5/src/session-move.ts#L394-L428)

重新检查释放后实施移动和非空读回。

<details>
<summary>查看原文（35行）</summary>

```text
	// 预检有异步读盘，期间会话可能已被重新打开。
	requireReleasedSession();

	// 事务执行：移开源目录到备份区 -> 写入目标 -> 校验 -> 切换记账
	const targetHadSession = rawWorkspaceSessionIds(targetWorkspace).includes(cleanSessionId);
	const previousPath = registry.sessionPaths?.get(cleanSessionId);
	const previousInvalidPath = getInvalidSessionState(registry.invalidSessionPaths, cleanSessionId);
	const wasMissing = registry.missingSessionPaths?.has(cleanSessionId) ?? false;
	const attemptedSources: WorkspaceEntityLike[] = [];
	let targetAttached = false;
	let stageFile: string | null = null;
	let sourceDirMoved = false;

	try {
		// a. 移开源目录
		await rename(sourceSessionDir, backupDir);
		sourceDirMoved = true;

		// b. 创建目标目录并原子落盘
		await mkdir(targetSessionDir, { recursive: true });
		stageFile = join(targetSessionDir, `.stage-${process.pid}-${Date.now()}`);
		await writeFile(stageFile, newBytes);
		await rename(stageFile, targetLogPath);
		stageFile = null;

		// c. 读回校验
		const readbackBytes = await readFile(targetLogPath);
		if (readbackBytes.length === 0) throw new Error("目标写入工件为空");

		// d. 内存映射与会话状态预热更新（必须在 attachSession 之前完成，供宿主 readSessionHeader 校验新 cwd）
		const targetHeader = { ...header, cwd: targetPath };
		registry.sessionPaths?.set(cleanSessionId, targetPath);
		registry.headers?.set(cleanSessionId, targetHeader);
		registry.invalidSessionPaths?.delete(cleanSessionId);

```

</details>

**依据 3 · 源码核查**：[src/session-move.ts:467-520](https://github.com/MichengAI/dsh-archive-manager/blob/66fdb7ac586a86f8a7f3f0223e8d206376068af5/src/session-move.ts#L467-L520)

补偿顺序、聚合错误和收尾。

<details>
<summary>查看原文（54行）</summary>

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
	}

	// 成功后清理备份目录
	await rm(backupDir, { recursive: true, force: true }).catch(() => {});
```

</details>

**依据 4 · 源码核查**：[src/workspace.ts:1005-1025](https://github.com/MichengAI/dsh-archive-manager/blob/66fdb7ac586a86f8a7f3f0223e8d206376068af5/src/workspace.ts#L1005-L1025)

物理工件完成后才清除归档记账。

<details>
<summary>查看原文（21行）</summary>

```text
		const projCache = this.ctx.get("sessionProjectionCache");
		if (projCache !== void 0) await projCache.requireTable().delete(sessionId);
		await this.deleteDescendants(sessionId, descendantHeaders);
		await this.cleanSpill(sessionId);
		await this.removeTranscriptDirectory(sessionId);
		// 只有物理工件删除成功后才能提交记账清理；否则批量目标会因归档标记
		// 或工作区记账提前消失而无法重试。
		const state = this.requireState();
		if (state.archivedSessionIds.includes(sessionId)) {
			await this.setState({
				...state,
				archivedSessionIds: state.archivedSessionIds.filter(
					(id) => id !== sessionId,
				),
			});
		}
		await this.removeFromWorkspaceAccounts(sessionId);
		// 物理删除已成功：此时再清父类索引。后续记账失败时保留索引，便于重试。
		this.forgetIndexedSession(sessionId);
		this.publishDeletedSession(sessionId);
		return { deleted: true };
```

</details>

**依据 5 · 源码核查**：[src/cache-rebuild.ts:9-26](https://github.com/MichengAI/dsh-archive-manager/blob/66fdb7ac586a86f8a7f3f0223e8d206376068af5/src/cache-rebuild.ts#L9-L26)

超时的含义及重试前确认。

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

- 没有权在实际用户转录上进行写入和删除验证。
  **影响**：不能宣称写入原子跨多工件或任何失败都可回滚。
  **进一步探讨**：在隔离副本模拟写目标失败，持久比较两侧目录与关联。

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 怎样选择低风险试用，并验证是否值得增加持久操作回执？

**研究主题**：采用判断、新假设与验证、效果与总成本

#### 完整回答

优先在可恢复副本修一个仍有日志但列表标题错误的合成冷会话，确认官方回读和原内容。移动另做测试，要求源、目标和恢复后的会话标识一致。与原生刷新流程比较恢复正确性、人工核对时间和读写量，保留旧数据；出现未知提交状态就暂停操作。可验证假设是为重建结果和迁移结果保留与官方落盘绑定的回执，让断连后的操作者识别已经完成、未确认和补偿失败。若回执可能与实际目录或缓存内容长期矛盾，应先保留回读办法。

#### 证据与依据

**依据 1 · 源码核查**：[src/cache-rebuild.ts:14-26](https://github.com/MichengAI/dsh-archive-manager/blob/66fdb7ac586a86f8a7f3f0223e8d206376068af5/src/cache-rebuild.ts#L14-L26)

为确认回执提供官方读回的判据。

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

**依据 2 · 源码核查**：[src/session-move.ts:467-514](https://github.com/MichengAI/dsh-archive-manager/blob/66fdb7ac586a86f8a7f3f0223e8d206376068af5/src/session-move.ts#L467-L514)

补偿失败有独立状态线索。

<details>
<summary>查看原文（48行）</summary>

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
```

</details>

#### 缺口

- 未测完成率、恢复耗时和真实盘量。
  **影响**：试用要限定为有可独立还原的样本。
  **进一步探讨**：记录现有按钮与回执设计的重复操作率及人工总耗时。

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)
