# DSH Archived Sessions

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)

源码版本：[6b8c6c5](https://github.com/Zephyr-vibe/dsh-archived-sessions/tree/6b8c6c50d76b52acdbd73b51159abd1d01430996)

<!-- BEGIN META -->
[![GitHub ★ 21](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=21&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/Zephyr-vibe/dsh-archived-sessions) [![npm 30d 417](https://img.shields.io/static/v1?label=npm+30d&message=417&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-archived-sessions) [![最新发布 2026-10-13](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-10-13&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-archived-sessions)
<!-- END META -->

> **功能**：在 DSH 网页查看归档会话、恢复列表，并管理会话及产物。

> **亮点**：[Q01](#research-q01) 在会话入口集中处理归档和审阅

> **主要限制**：[Q02](#research-q02) 归档与会话／产物删除是独立状态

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
  - [Q01 · 已经归档的 DSH 会话如何整理与恢复？](#detail-section-11)
  - [Q02 · 归档、会话日志删除和产物删除差别在哪里？](#detail-section-12)
  - [Q03 · 谁值得观察并怎样保留旧会话？](#detail-section-13)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：[Q01](#research-q01) 整理和恢复旧项目会话

使用宿主原会话列表和工作区工具

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 界面 | 集中查看和恢复归档 | 不验证目标运行或任何安全绕过 |
| Host 路由 | 会话及产物治理 | 不验证目标运行或任何安全绕过 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| 兼容 DSH Host 会话服务 | 是 | 归档与复用 | 原宿主界面 |
| 项目数据备份 | 涉及持久删除需要 | 在测试环境复核恢复 | 仅使用可恢复归档 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 观察 | 仅用测试会话核归档后能否重新打开 | 与旧路径结果一致 |
| 退出 | 以临时会话只测试可恢复归档再检查退出 | 原流程可继续 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 试用 | 一个新建可丢弃的测试会话 | 环境核对和对照 | 实际投入未测 |
| 退出 | 核归档列表和备份，不依赖卸载恢复历史 | 恢复及核对 | 实际耗时未测 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 实际增量 | 在会话入口集中处理归档和审阅 | 任务收益及频率 |
| 退出 | 源码路径可查 | 实测恢复成本 |

> **思考**：[Q02](#research-q02) 归档与会话／产物删除是独立状态

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01) 在会话入口集中处理归档和审阅

宿主归档注册表、管理界面及独立删除动作

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q02](#research-q02) 归档与会话／产物删除是独立状态

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q03](#research-q03) 以临时会话只测试可恢复归档再检查退出

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定源码核查，真实宿主及用户任务未验。

- 已检查：作者 README、包清单、源码路径 lib/client.js、lib/index.js、package.json 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定根插件的正常授权使用。
- 下一步：仅固定源码静读。

**分析版本**

- **仓库**：[Zephyr-vibe/dsh-archived-sessions](https://github.com/Zephyr-vibe/dsh-archived-sessions)
- **版本号**：0.1.5（[固定提交 6b8c6c5](https://github.com/Zephyr-vibe/dsh-archived-sessions/tree/6b8c6c50d76b52acdbd73b51159abd1d01430996)）
- **版本日期**：2026-08-21（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q03](#research-q03) 先只采用可恢复归档，可减少找旧会话的往返

仅固定源码静读。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 3 | 569 | — | — | 7485 |
| .js | source | 2 | 2812 | 2468 | 330 | — |

</details>

**活跃度**

[![Issue 未关闭 1](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=1&color=737b86&logo=github)](https://github.com/Zephyr-vibe/dsh-archived-sessions/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=0&color=737b86&logo=github)](https://github.com/Zephyr-vibe/dsh-archived-sessions/issues?q=is%3Aissue+created%3A2026-11-02T06%3A20%3A43.774Z..2026-12-02T06%3A20%3A43.774Z) [![近30天关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/Zephyr-vibe/dsh-archived-sessions/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-02T06%3A20%3A43.774Z..2026-12-02T06%3A20%3A43.774Z)



统计日期：2026-12-02。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：初次研究固定 6b8c6c50d76b52acdbd73b51159abd1d01430996，核对任务增量、采用边界和回退。

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 已经归档的 DSH 会话如何整理与恢复？

**研究主题**：场景与需求、贡献与相对优势、功能与机制

#### 完整回答

插件在宿主设置和会话头部加入口。归档调用宿主工作区注册表；恢复更新同一归档列表。对长期整理多个项目会话的人，可把旧会话检视和恢复集中到界面。会话恢复只处理归档状态。

#### 证据与依据

**依据 1 · 源码核查**：[lib/index.js:881-898](https://github.com/Zephyr-vibe/dsh-archived-sessions/blob/6b8c6c50d76b52acdbd73b51159abd1d01430996/lib/index.js#L881-L898)

归档交给宿主会话服务

<details>
<summary>查看原文（18行）</summary>

```text
async function archiveSession(ctx, sessionId) {
	const registry = ctx.get("workspaceRegistry");
	if (registry === void 0 || typeof registry.archiveSession !== "function") {
		const error = new Error("当前 Harness 版本不支持归档会话（缺少 workspaceRegistry.archiveSession）");
		error.status = 501;
		error.code = "unsupported";
		throw error;
	}
	// 会话不存在时给明确 404（官方 archiveSession 对不存在会话抛无 status 的错误，会落到 500）
	const meta = await findSessionMeta(ctx, sessionId);
	if (meta === void 0) {
		const error = new Error("找不到该会话的记录（会话不存在）");
		error.status = 404;
		error.code = "session-not-found";
		throw error;
	}
	await registry.archiveSession(sessionId);
	return { sessionId, archived: true };
```

</details>

**依据 2 · 源码核查**：[lib/index.js:927-935](https://github.com/Zephyr-vibe/dsh-archived-sessions/blob/6b8c6c50d76b52acdbd73b51159abd1d01430996/lib/index.js#L927-L935)

恢复时更新归档列表

```text
	await enqueueMutation(async () => {
		const state = registry.requireState();
		if (!state.archivedSessionIds.includes(sessionId)) return;
		await registry.setState({
			...state,
			archivedSessionIds: state.archivedSessionIds.filter((id) => id !== sessionId)
		});
	});
	return { sessionId, archived: false };
```

**依据 3 · 源码核查**：[lib/client.js:1760-1788](https://github.com/Zephyr-vibe/dsh-archived-sessions/blob/6b8c6c50d76b52acdbd73b51159abd1d01430996/lib/client.js#L1760-L1788)

实际网页设置与会话操作入口

<details>
<summary>查看原文（29行）</summary>

```text
			ctx.effect(() => ctx.locale.register(NS, { zh, en }), "dsh-archived-sessions: dictionaries");
			const t = ctx.locale.bind(NS);
			ctx.slots.inject("settings.section", () => ctx.slots.register({
				name: "settings.section",
				id: "archived-sessions",
				order: 200,
				label: () => t("nav"),
				locale: NS,
				inject: () => ({
					refresh: async () => {
						await ctx.sessions.refresh();
						await ctx.workspaces.refresh();
					}
				})
			}, ArchivedSessionsSection));
			// 会话头部操作区的删除按钮：官方 rc.8 侧边栏行菜单（⋮）只硬编码
			// 重命名/分叉/归档，没有"删除会话"且不暴露插件注入点；会话头部操作区
			// （conversation.session.header.actions）是官方 slot（scope: session，
			// 组件自动接收 sessionId），本插件在此提供删除入口——发布后任何导入本
			// 插件的部署都能获得删除能力。删除走 /archived/api/delete（与设置面板
			// 同一 API，含 running 409 保护与 0.1.5 的 live 会话清理）。
			ctx.slots.inject("conversation.session.header.actions", () => ctx.slots.register({
				name: "conversation.session.header.actions",
				id: "archived-sessions-delete",
				order: 300,
				locale: NS
			}, (props) => DeleteSessionAction({
				...props,
				onDelete: async (sessionId, options = {}) => {
```

</details>

#### 缺口

- 目标宿主版本的归档列表刷新
  **影响**：决定频繁整理是否可靠
  **进一步探讨**：仅用测试会话核归档后能否重新打开

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 归档、会话日志删除和产物删除差别在哪里？

**研究主题**：工程质量与复用、依赖、兼容与流程、缺陷与关键质疑

#### 完整回答

归档只改列表。插件还具有删除会话日志及工作区产物的能力，固定实现含受信任请求拒绝和会话产物归属检查。删除可能造成持久数据损失，退出插件不会恢复已删内容，宿主差异和并发情况需要独立验证。

#### 证据与依据

**依据 1 · 源码核查**：[lib/index.js:881-898](https://github.com/Zephyr-vibe/dsh-archived-sessions/blob/6b8c6c50d76b52acdbd73b51159abd1d01430996/lib/index.js#L881-L898)

归档交给宿主会话服务

<details>
<summary>查看原文（18行）</summary>

```text
async function archiveSession(ctx, sessionId) {
	const registry = ctx.get("workspaceRegistry");
	if (registry === void 0 || typeof registry.archiveSession !== "function") {
		const error = new Error("当前 Harness 版本不支持归档会话（缺少 workspaceRegistry.archiveSession）");
		error.status = 501;
		error.code = "unsupported";
		throw error;
	}
	// 会话不存在时给明确 404（官方 archiveSession 对不存在会话抛无 status 的错误，会落到 500）
	const meta = await findSessionMeta(ctx, sessionId);
	if (meta === void 0) {
		const error = new Error("找不到该会话的记录（会话不存在）");
		error.status = 404;
		error.code = "session-not-found";
		throw error;
	}
	await registry.archiveSession(sessionId);
	return { sessionId, archived: true };
```

</details>

**依据 2 · 源码核查**：[lib/index.js:943-949](https://github.com/Zephyr-vibe/dsh-archived-sessions/blob/6b8c6c50d76b52acdbd73b51159abd1d01430996/lib/index.js#L943-L949)

路由拒绝不受信任请求

```text
			if (!isTrustedApiRequest(req)) {
				writeJson(res, 403, { ok: false, error: { code: "forbidden", message: "forbidden" } });
				return;
			}
			if (req.method !== "POST") {
				writeJson(res, 405, { ok: false, error: { code: "method-error", message: "method not allowed" } });
				return;
```

**依据 3 · 源码核查**：[lib/index.js:552-565](https://github.com/Zephyr-vibe/dsh-archived-sessions/blob/6b8c6c50d76b52acdbd73b51159abd1d01430996/lib/index.js#L552-L565)

会话日志和所选产物删除均有独立动作

<details>
<summary>查看原文（14行）</summary>

```text
	/** 删记录 log 文件（仅当会话目录可定位；路径异常时退回官方 remove）。 */
	const removeLog = async () => {
		if (sessionDirPath !== void 0 && location !== void 0 && typeof location.path === "string") {
			await rm(location.path, { force: true, maxRetries: 3 });
			return;
		}
		if (persistence !== void 0 && typeof persistence.remove === "function") {
			await persistence.remove(sessionId);
		}
	};
	if (Array.isArray(filePaths) && filePaths.length > 0) {
		// 细粒度文件删除：删勾选的文件/文件夹（产生的目录也删），然后删记录 log。
		// 注意：details.files 是工作区产出文件（write/edit 的 file_path），
		// 不在会话目录里——围栏校验用工作区根（与 deleteFile 一致），而非会话目录。
```

</details>

**依据 4 · 源码核查**：[lib/index.js:807-817](https://github.com/Zephyr-vibe/dsh-archived-sessions/blob/6b8c6c50d76b52acdbd73b51159abd1d01430996/lib/index.js#L807-L817)

按会话核产物归属

<details>
<summary>查看原文（11行）</summary>

```text
	// M6: 归属校验——带 sessionId 时 path 必须是该会话产出文件列表之一
	if (typeof sessionId === "string" && sessionId !== "") {
		const details = await buildDetails(ctx, sessionId);
		const known = new Set();
		for (const file of details?.files ?? []) known.add(file.path);
		if (!known.has(path)) {
			const error = new Error("只能删除该会话产出文件列表中的文件");
			error.status = 403;
			error.code = "not-produced-file";
			throw error;
		}
```

</details>

#### 缺口

- 不同宿主下拒绝、部分删除及并发效果
  **影响**：影响对共享工作区的适用
  **进一步探讨**：优先只验证可恢复的归档，用隔离测试数据核备份恢复

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 谁值得观察并怎样保留旧会话？

**研究主题**：效果与总成本、采用判断、新假设与验证

#### 完整回答

建议常整理 DSH 历史会话的用户先观察。相较离开会话去找归档列表，插件在当前宿主提供集中查看、恢复与查看产物的入口。若列表状态不一致或对删除影响有疑问，只用原宿主归档并保留备份，停用插件后核存量数据。

#### 证据与依据

**依据 1 · 源码核查**：[lib/index.js:881-898](https://github.com/Zephyr-vibe/dsh-archived-sessions/blob/6b8c6c50d76b52acdbd73b51159abd1d01430996/lib/index.js#L881-L898)

归档交给宿主会话服务

<details>
<summary>查看原文（18行）</summary>

```text
async function archiveSession(ctx, sessionId) {
	const registry = ctx.get("workspaceRegistry");
	if (registry === void 0 || typeof registry.archiveSession !== "function") {
		const error = new Error("当前 Harness 版本不支持归档会话（缺少 workspaceRegistry.archiveSession）");
		error.status = 501;
		error.code = "unsupported";
		throw error;
	}
	// 会话不存在时给明确 404（官方 archiveSession 对不存在会话抛无 status 的错误，会落到 500）
	const meta = await findSessionMeta(ctx, sessionId);
	if (meta === void 0) {
		const error = new Error("找不到该会话的记录（会话不存在）");
		error.status = 404;
		error.code = "session-not-found";
		throw error;
	}
	await registry.archiveSession(sessionId);
	return { sessionId, archived: true };
```

</details>

**依据 2 · 源码核查**：[lib/index.js:927-935](https://github.com/Zephyr-vibe/dsh-archived-sessions/blob/6b8c6c50d76b52acdbd73b51159abd1d01430996/lib/index.js#L927-L935)

恢复时更新归档列表

```text
	await enqueueMutation(async () => {
		const state = registry.requireState();
		if (!state.archivedSessionIds.includes(sessionId)) return;
		await registry.setState({
			...state,
			archivedSessionIds: state.archivedSessionIds.filter((id) => id !== sessionId)
		});
	});
	return { sessionId, archived: false };
```

**依据 3 · 源码核查**：[lib/client.js:1760-1788](https://github.com/Zephyr-vibe/dsh-archived-sessions/blob/6b8c6c50d76b52acdbd73b51159abd1d01430996/lib/client.js#L1760-L1788)

实际网页设置与会话操作入口

<details>
<summary>查看原文（29行）</summary>

```text
			ctx.effect(() => ctx.locale.register(NS, { zh, en }), "dsh-archived-sessions: dictionaries");
			const t = ctx.locale.bind(NS);
			ctx.slots.inject("settings.section", () => ctx.slots.register({
				name: "settings.section",
				id: "archived-sessions",
				order: 200,
				label: () => t("nav"),
				locale: NS,
				inject: () => ({
					refresh: async () => {
						await ctx.sessions.refresh();
						await ctx.workspaces.refresh();
					}
				})
			}, ArchivedSessionsSection));
			// 会话头部操作区的删除按钮：官方 rc.8 侧边栏行菜单（⋮）只硬编码
			// 重命名/分叉/归档，没有"删除会话"且不暴露插件注入点；会话头部操作区
			// （conversation.session.header.actions）是官方 slot（scope: session，
			// 组件自动接收 sessionId），本插件在此提供删除入口——发布后任何导入本
			// 插件的部署都能获得删除能力。删除走 /archived/api/delete（与设置面板
			// 同一 API，含 running 409 保护与 0.1.5 的 live 会话清理）。
			ctx.slots.inject("conversation.session.header.actions", () => ctx.slots.register({
				name: "conversation.session.header.actions",
				id: "archived-sessions-delete",
				order: 300,
				locale: NS
			}, (props) => DeleteSessionAction({
				...props,
				onDelete: async (sessionId, options = {}) => {
```

</details>

**依据 4 · 源码核查**：[lib/index.js:552-565](https://github.com/Zephyr-vibe/dsh-archived-sessions/blob/6b8c6c50d76b52acdbd73b51159abd1d01430996/lib/index.js#L552-L565)

会话日志和所选产物删除均有独立动作

<details>
<summary>查看原文（14行）</summary>

```text
	/** 删记录 log 文件（仅当会话目录可定位；路径异常时退回官方 remove）。 */
	const removeLog = async () => {
		if (sessionDirPath !== void 0 && location !== void 0 && typeof location.path === "string") {
			await rm(location.path, { force: true, maxRetries: 3 });
			return;
		}
		if (persistence !== void 0 && typeof persistence.remove === "function") {
			await persistence.remove(sessionId);
		}
	};
	if (Array.isArray(filePaths) && filePaths.length > 0) {
		// 细粒度文件删除：删勾选的文件/文件夹（产生的目录也删），然后删记录 log。
		// 注意：details.files 是工作区产出文件（write/edit 的 file_path），
		// 不在会话目录里——围栏校验用工作区根（与 deleteFile 一致），而非会话目录。
```

</details>

#### 缺口

- 一个真实工作区的恢复成功率与备份成本
  **影响**：影响用户是否应使用删除类能力
  **进一步探讨**：以临时会话只测试可恢复归档再检查退出

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)
