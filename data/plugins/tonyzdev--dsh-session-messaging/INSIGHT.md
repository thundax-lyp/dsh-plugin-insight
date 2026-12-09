# DSH Session Messaging

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

源码版本：[69a9730](https://github.com/tonyzdev/dsh-session-messaging/tree/69a97309ab3462249bdd02802d700ed93d08c55f)

<!-- BEGIN META -->
[![GitHub ★ 107](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=107&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/tonyzdev/dsh-session-messaging)
<!-- END META -->

> **功能**：在同一 DSH 实例的顶层会话间按 ID 发现、转发或新开会话，模型与界面可辨认消息来源。

> **亮点**：[Q01](#research-q01) 识别顶层会话并按 ID 定址，[Q02](#research-q02) 在宿主原有轮次中保留代理来源，[Q03](#research-q03) 支持独立起步。

> **主要限制**：[Q02](#research-q02) 回执与持久化或回复之间仍有间隔，[Q04](#research-q04) 的跨工作区配置和显示限制影响实际使用边界。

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
  - [Q01 · 谁能找到哪些会话，怎样定址？](#detail-section-11)
  - [Q02 · 投递怎样成为会话事件？](#detail-section-12)
  - [Q03 · 新会话怎样开工，失败留下什么？](#detail-section-13)
  - [Q04 · 工具权限和界面能提供哪些保障？](#detail-section-14)
  - [Q05 · 怎样验证交接是否有价值？](#detail-section-15)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：软件维护人要把当前变更的具体问题或后续任务交给另一个已有 DSH 会话。

对照人工在侧栏搜索、切换会话并复制一份附来源的正文。已有父子消息通道须先有相应组织关系，作者在 README 中说明。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 发现 | 从返回结果找会话 ID | 支持标题匹配与范围过滤 |
| 投递 | 唤醒或排队 | 回执止于收件 |
| 开新会话 | 独立承接交接 | 依赖已登记工作区和目标审批 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| 兼容 DSH Host | 必需 | 会话控制和模型工具 | 无法投递 |
| 工作区 registry | 创建必需 | 解析已登记工作区 | 不能新开 |
| Web locale 与 chat slot | 界面渲染 | 显示会话来源 | 保留 Host 消息路径 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 定址 | 发送会话按标题和 ID 确认 | 范围和目标一致 |
| 交接 | 用独立正文投递或新建 | 获得收件 ID |
| 验收 | 目标处理并另外发出回复 | 用户核对实际结果 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次 | 既有 DSH 和模型 | 核对 profile 和工作区 | 安装时间未测 |
| 持续 | 目标及回复者模型轮次 | 核对消息与审批 | 令牌及节省时间未测 |
| 异常 | 可能重复启动 | 手工查收与恢复 | 无自动重试 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 定址 | 按会话索引和 ID | 真实搜索顺序 |
| 交接 | 可唤醒接收方 | 付费模型上的净耗时 |
| 协作 | 同一工具回复 | 业务交付闭环 |

> **思考**：[Q02](#research-q02) 回执与持久化或回复之间仍有间隔，[Q04](#research-q04) 的跨工作区配置和显示限制影响实际使用边界。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01) 识别顶层会话并按 ID 定址，[Q02](#research-q02) 在宿主原有轮次中保留代理来源，[Q03](#research-q03) 支持独立起步。

将会话地址、消息归因和返回确认分开；单条消息有限制，缺少可恢复交接协议。

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q02](#research-q02) 回执与持久化或回复之间仍有间隔，[Q04](#research-q04) 的跨工作区配置和显示限制影响实际使用边界。

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q05](#research-q05) 给出同一工作区人工交接对照，分别记录收件、答复和批准等待。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

已检查固定版本源码与作者说明，未运行目标代码、宿主或模型。

- 已检查：作者 README、包清单、源码路径 README.md、cordis.patch.yml、lib/client.js、lib/index.js、package.json 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定 0.3.2 的 DSH 根包、Host 工具、Web 展示及作者限制。
- 下一步：固定宿主和模型，用合成数据验证三种忙闲状态以及范围拒绝、初次失败与独立回执。

**分析版本**

- **仓库**：[tonyzdev/dsh-session-messaging](https://github.com/tonyzdev/dsh-session-messaging)
- **版本号**：0.3.2（[固定提交 69a9730](https://github.com/tonyzdev/dsh-session-messaging/tree/69a97309ab3462249bdd02802d700ed93d08c55f)）
- **版本日期**：2026-11-05（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q05](#research-q05) 同工作区对照中，接收会话可用来源 ID 返回结果，可能减少人工转述和找回来源的时间。

固定宿主和模型，用合成数据验证三种忙闲状态以及范围拒绝、初次失败与独立回执。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .js | source | 2 | 769 | 656 | 64 | — |
| .md | source | 2 | 426 | — | — | 4654 |
| .js | test | 2 | 532 | 480 | 13 | — |

</details>

**活跃度**

[![Issue 未关闭 1](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=1&color=737b86&logo=github)](https://github.com/tonyzdev/dsh-session-messaging/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 1](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=1&color=737b86&logo=github)](https://github.com/tonyzdev/dsh-session-messaging/issues?q=is%3Aissue+created%3A2026-11-09T02%3A26%3A15.955Z..2026-12-09T02%3A26%3A15.955Z) [![近30天关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/tonyzdev/dsh-session-messaging/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-09T02%3A26%3A15.955Z..2026-12-09T02%3A26%3A15.955Z)



统计日期：2026-12-09。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：怎样在独立 DSH 会话之间可靠交接任务？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 谁能找到哪些会话，怎样定址？

**研究主题**：场景与需求、功能与机制

#### 完整回答

调用身份从工具执行上下文的 Agent 取得，子代理会被拒绝。列表继承宿主顺序，声明最近活跃优先，插件本身没有再次排序。默认只看相同 cwd，并滤除自己、空会话、子代理来源及已归档会话。默认跨工作区配置开启，需显式请求 all_workspaces 才扩大列表。搜索匹配 ID 或标题，标题缺失时最多先补查 200 项；默认返回 20、上限 100。直接投递接受精确 ID，使用活动会话头或持久查询再逐项校验，目标不必先出现在列表中。

#### 证据与依据

**依据 1 · 源码核查**：[lib/index.js:28-55](https://github.com/tonyzdev/dsh-session-messaging/blob/69a97309ab3462249bdd02802d700ed93d08c55f/lib/index.js#L28-L55)

工具名称和配置上限。

<details>
<summary>查看原文（28行）</summary>

```text
export const SEND_TOOL = "session_send_message";
export const LIST_TOOL = "session_list";
export const CREATE_TOOL = "session_create";
export const TOOL_NAMES = [SEND_TOOL, LIST_TOOL, CREATE_TOOL];

const DEFAULT_MAX_MESSAGE_BYTES = 65_536;
const DEFAULT_LIST_LIMIT = 20;
const MAX_LIST_LIMIT = 100;
const MAX_TITLE_READS = 200;
const DEFAULT_CREATE_LIMIT = 10;

/** Validate the patch row's config, falling back to defaults field by field. */
export function normalizeConfig(raw) {
	const config = raw ?? {};
	return {
		crossWorkspace: config.crossWorkspace !== false,
		maxMessageBytes:
			Number.isSafeInteger(config.maxMessageBytes) && config.maxMessageBytes > 0
				? config.maxMessageBytes
				: DEFAULT_MAX_MESSAGE_BYTES,
		listLimit:
			Number.isSafeInteger(config.listLimit) && config.listLimit > 0
				? Math.min(config.listLimit, MAX_LIST_LIMIT)
				: DEFAULT_LIST_LIMIT,
		createLimit:
			Number.isSafeInteger(config.createLimit) && config.createLimit > 0
				? config.createLimit
				: DEFAULT_CREATE_LIMIT
```

</details>

**依据 2 · 源码核查**：[lib/index.js:93-108](https://github.com/tonyzdev/dsh-session-messaging/blob/69a97309ab3462249bdd02802d700ed93d08c55f/lib/index.js#L93-L108)

由执行上下文确定调用者并按精确 ID 读头。

<details>
<summary>查看原文（16行）</summary>

```text
function callerOf(exec) {
	const agent = exec?.agent;
	if (agent?.session === undefined) throw new Error("session messaging requires a calling session");
	if (isSubagentHeader(agent.session.header)) {
		throw new Error("session messaging is only available to top-level sessions; a subagent reaches its parent with send_message");
	}
	return agent;
}

/** Header of an attached or stored session, without resuming it. */
async function readHeader(ctx, sessionId, signal) {
	const attached = ctx.sessions.get(sessionId);
	if (attached !== undefined) return attached.header;
	const records = await ctx.sessionQuery.filterSessions([{ kind: "id", values: [sessionId] }], signal);
	return records.find((record) => record.header.id === sessionId)?.header;
}
```

</details>

**依据 3 · 源码核查**：[lib/index.js:338-383](https://github.com/tonyzdev/dsh-session-messaging/blob/69a97309ab3462249bdd02802d700ed93d08c55f/lib/index.js#L338-L383)

工作区、列表过滤、限量和标题查找。

<details>
<summary>查看原文（46行）</summary>

```text
async function listSessions(ctx, config, args, exec) {
	const caller = callerOf(exec);
	const workspace = caller.session.header.cwd;
	const allWorkspaces = args?.all_workspaces === true;
	if (allWorkspaces && !config.crossWorkspace) {
		throw new Error("listing other workspaces is disabled (crossWorkspace: false)");
	}
	if (!allWorkspaces && workspace === undefined) {
		throw new Error("this session has no workspace; set all_workspaces to true");
	}
	const requested = Number.isSafeInteger(args?.limit) && args.limit > 0 ? args.limit : config.listLimit;
	const limit = Math.min(requested, MAX_LIST_LIMIT);
	const query = nonEmpty(args?.query)?.toLowerCase();

	const { items } = await ctx.sessionController.list({}, exec.signal);
	const archived = new Set(archivedSessionIds(ctx));
	const candidates = [];
	for (const item of items) {
		if (item.sessionId === caller.id || item.blank || item.cwd === undefined) continue;
		if (item.origin === "subagent" || archived.has(item.sessionId)) continue;
		if (!allWorkspaces && item.cwd !== workspace) continue;
		candidates.push({
			sessionId: item.sessionId,
			status: item.running ? "running" : "inactive",
			updatedAt: Number.isFinite(item.updatedAt) ? new Date(item.updatedAt).toISOString() : "unknown",
			title: summaryTitle(item),
			workspace: item.cwd
		});
	}
	let matches = candidates;
	if (query !== undefined) {
		// Listing hints usually carry titles; read the rest so a title query does not miss them.
		await fillMissingTitles(ctx, candidates.filter((row) => row.title === undefined).slice(0, MAX_TITLE_READS), exec.signal);
		matches = candidates.filter((row) => row.sessionId.toLowerCase().includes(query) || (row.title ?? "").toLowerCase().includes(query));
	}
	const sessions = matches.slice(0, limit);
	await fillMissingTitles(ctx, sessions, exec.signal);
	return {
		...(allWorkspaces ? {} : { workspace }),
		total: matches.length,
		sessions: sessions.map(({ title, workspace: rowWorkspace, ...row }) => ({
			...row,
			...(title === undefined ? {} : { title }),
			...(allWorkspaces ? { workspace: rowWorkspace } : {})
		}))
	};
```

</details>

**依据 4 · 源码核查**：[lib/index.js:503-518](https://github.com/tonyzdev/dsh-session-messaging/blob/69a97309ab3462249bdd02802d700ed93d08c55f/lib/index.js#L503-L518)

声明活跃顺序和工作区范围。

<details>
<summary>查看原文（16行）</summary>

```text
	ctx.tools.register({
		name: LIST_TOOL,
		description:
			"List top-level sessions you can message with session_send_message, most recently active first, with id, status (running or inactive), and title.",
		parameters: {
			type: "object",
			additionalProperties: false,
			properties: {
				query: {
					type: "string",
					description: "Case-insensitive text to match against session titles and ids."
				},
				all_workspaces: {
					type: "boolean",
					description: "Include sessions from other workspaces; by default only sessions in this session's workspace are listed."
				},
```

</details>

#### 缺口

- 宿主的实际排序和标题索引未验证
  **影响**：列表搜索或排序可能受宿主版本影响
  **进一步探讨**：在合成 profile 中核对已加载、离线和归档结果

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 投递怎样成为会话事件？

**研究主题**：功能与机制、贡献与相对优势、缺陷与关键质疑

#### 完整回答

服务为交接创建带 UUID 的 user 角色消息，来源标记 agent-message/relay 和真实发送会话 ID；模型还能看到发送者说明与回复地址。内容按序列化后 UTF-8 计量，默认 64 KiB。resolveAgent 可装载存储会话，之后核对目标仍然挂载。发送默认 steer，运行中可在下个步骤收到；queue 调 followup，忙时在下一轮开始。投递在 withoutInitiator 内完成，保留对方顶层身份。工具返回消息 ID、会话 ID 和投递方式，刷新失败被忽略；成功含义限于收件，回复需要对方另发消息。来源标注给人和模型辨别来源，单靠提示无法强制阻止来回回复。

#### 证据与依据

**依据 1 · 源码核查**：[lib/index.js:128-151](https://github.com/tonyzdev/dsh-session-messaging/blob/69a97309ab3462249bdd02802d700ed93d08c55f/lib/index.js#L128-L151)

来源、正文和 UUID。

<details>
<summary>查看原文（24行）</summary>

```text
export function relayContent(sender, text) {
	const id = JSON.stringify(sender.id);
	const label = sender.title === undefined ? "" : ` (${JSON.stringify(sender.title)})`;
	const workspace = sender.workspace === undefined ? "" : ` in workspace ${sender.workspace}`;
	return [
		{
			type: "text",
			// Adjacent text blocks reach the model concatenated; the blank line keeps the sender's text apart.
			text:
				`Message from session ${id}${label}${workspace}. It was written by that session's agent, not by your user. ` +
				`To answer, call ${SEND_TOOL} with session_id ${id}; do not reply only to acknowledge it.\n\n`
		},
		{ type: "text", text }
	];
}

/** One identified, frozen user-role message with the shipped relay attribution. */
function relayMessage(senderId, content) {
	return deepFreeze({
		id: randomUUID(),
		role: "user",
		content,
		source: { kind: "agent-message", form: "relay", senderSessionId: senderId }
	});
```

</details>

**依据 2 · 源码核查**：[lib/index.js:154-188](https://github.com/tonyzdev/dsh-session-messaging/blob/69a97309ab3462249bdd02802d700ed93d08c55f/lib/index.js#L154-L188)

输入、目标、工作区和大小校验。

<details>
<summary>查看原文（35行）</summary>

```text
async function sendMessage(ctx, config, args, exec) {
	const sender = callerOf(exec);
	const targetId = nonEmpty(args?.session_id);
	if (targetId === undefined) throw new Error("session_id must name a session; use session_list to find one");
	const text = typeof args?.message === "string" ? args.message : "";
	if (text.trim() === "") throw new Error("message must contain non-whitespace text");
	const delivery = args?.delivery ?? "steer";
	if (delivery !== "steer" && delivery !== "queue") throw new Error('delivery must be "steer" or "queue"');
	if (targetId === sender.id) throw new Error("a session cannot message itself");

	const header = await readHeader(ctx, targetId, exec.signal);
	if (header?.cwd === undefined) throw new Error(`session ${targetId} was not found; use session_list to find a session id`);
	if (isSubagentHeader(header)) {
		throw new Error(`session ${targetId} is a subagent session; only its parent can message it, with send_message`);
	}
	if (archivedSessionIds(ctx).includes(targetId)) {
		throw new Error(`session ${targetId} is archived and cannot receive messages until it is restored`);
	}
	const senderWorkspace = sender.session.header.cwd;
	if (!config.crossWorkspace && header.cwd !== senderWorkspace) {
		throw new Error(`session ${targetId} belongs to workspace ${header.cwd}; messaging other workspaces is disabled (crossWorkspace: false)`);
	}
	const content = relayContent(
		{
			id: sender.id,
			title: liveTitle(ctx, sender.session),
			workspace: senderWorkspace !== undefined && senderWorkspace !== header.cwd ? senderWorkspace : undefined
		},
		text
	);
	const bytes = Buffer.byteLength(JSON.stringify(content), "utf8");
	if (bytes > config.maxMessageBytes) {
		throw new Error(`message not delivered: ${bytes} bytes exceeds the ${config.maxMessageBytes}-byte limit`);
	}
	exec.signal.throwIfAborted();
```

</details>

**依据 3 · 源码核查**：[lib/index.js:190-214](https://github.com/tonyzdev/dsh-session-messaging/blob/69a97309ab3462249bdd02802d700ed93d08c55f/lib/index.js#L190-L214)

状态预读取、分发、尽力刷新及回执。

<details>
<summary>查看原文（25行）</summary>

```text
	const before = ctx.agents.get(targetId);
	const state = before === undefined ? "stored" : before.status === "running" ? "running" : "idle";
	// Resume as an unattributed Host operation, like a Web UI prompt: the target stays a runtime
	// root and is not recorded as work initiated by the sender's turn.
	const resolved = await ctx.agents.withoutInitiator(() => ctx.sessionController.resolveAgent(targetId));
	if ("error" in resolved) throw new Error(`message not delivered: ${resolved.error?.message ?? String(resolved.error)}`);
	const target = resolved.agent;
	exec.signal.throwIfAborted();
	if (ctx.agents.get(target.id) !== target) throw new Error(`message not delivered: session ${targetId} was unloaded during delivery`);

	const message = relayMessage(sender.id, content);
	ctx.agents.withoutInitiator(() => (delivery === "queue" ? target.followup(message) : target.steer(message)));
	// Acceptance is the inbox splice above; the flush only shortens the window before it reaches disk.
	try {
		await ctx.sessions.flush(target.session);
	} catch {}

	const title = liveTitle(ctx, target.session);
	return {
		messageId: message.id,
		sessionId: target.id,
		...(title === undefined ? {} : { title }),
		state,
		delivery
	};
```

</details>

**依据 4 · 源码核查**：[lib/index.js:217-227](https://github.com/tonyzdev/dsh-session-messaging/blob/69a97309ab3462249bdd02802d700ed93d08c55f/lib/index.js#L217-L227)

渲染的时序是以分发前快照为依据。

<details>
<summary>查看原文（11行）</summary>

```text
function renderSend(value) {
	const label = value.title === undefined ? "" : ` (${JSON.stringify(value.title)})`;
	const outcome =
		value.state === "running"
			? value.delivery === "queue"
				? "It is busy; the message starts its next turn after the current one ends."
				: "It is busy and reads the message at its next step."
			: value.state === "idle"
				? "It was idle and is starting a turn with the message."
				: "It was resumed from storage and is starting a turn with the message.";
	return `Message delivered to session ${value.sessionId}${label}. ${outcome}`;
```

</details>

**依据 5 · 作者声明**：[README.md:197-202](https://github.com/tonyzdev/dsh-session-messaging/blob/69a97309ab3462249bdd02802d700ed93d08c55f/README.md#L197-L202)

作者说明收到、处理及额外限制。

```text
- 只在顶层会话之间通信；子 agent 和 Team 成员仍用 DSH 自带的 `send_message`。
- 「送达」只代表对方的收件箱接受了消息，不代表已经处理；没有重试、去重或已读回执。
- 对方正在运行时收到的消息会并入它这一轮，模型能收到，但不会显示成气泡。只有唤醒会话的消息显示为气泡。
- 气泡里不渲染 Markdown，也不折叠很长的消息。
- 发消息没有频率限制，防止来回客套靠的是来源说明里的提示。`createLimit` 存在内存里，插件重新加载或重启后清零，也不限制「A 开 B、B 再开 C」这样的链条。
- `session_create` 设的标题像手动改名一样被固定，DSH 之后不会再自动改标题。
```

#### 缺口

- 运行时忙闲竞态和故障后日志未验证
  **影响**：回执中的状态及存盘不宜作为自动交付判据
  **进一步探讨**：分别观察收件、刷新、重启及独立回复

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 新会话怎样开工，失败留下什么？

**研究主题**：工程质量与复用、依赖、兼容与流程、缺陷与关键质疑

#### 完整回答

新会话须使用已登记工作区，显式传参须绝对路径。默认每发送会话在插件实例生命周期内开十个，创建调用失败退回额度；创建成功而恢复失败会留下新会话并报告 ID，没有回滚，额度已使用。标题更新为尽力操作，失败也可继续起步；首条任务以 followup 投递。宿主 create 仅接收 workspaceId，没有传发起方模型或审批设置。作者报告新会话在其环境里采用默认 ask，审批可能留在目标会话。额度在内存，实例重载会重置，并不管住多个会话相继创建。

#### 证据与依据

**依据 1 · 源码核查**：[lib/index.js:110-119](https://github.com/tonyzdev/dsh-session-messaging/blob/69a97309ab3462249bdd02802d700ed93d08c55f/lib/index.js#L110-L119)

必须有工作区 registry。

<details>
<summary>查看原文（10行）</summary>

```text
/** The registered Workspace that owns an absolute directory path, without creating one. */
async function workspaceAt(ctx, path) {
	const registry = ctx.get("workspaceRegistry");
	if (registry === undefined) throw new Error(`${CREATE_TOOL} requires the workspace registry`);
	try {
		return await registry.resolveByPath(path);
	} catch {
		// A path that does not exist rejects in realpath; it is not a workspace either.
		return undefined;
	}
```

</details>

**依据 2 · 源码核查**：[lib/index.js:230-269](https://github.com/tonyzdev/dsh-session-messaging/blob/69a97309ab3462249bdd02802d700ed93d08c55f/lib/index.js#L230-L269)

工作区和配额校验。

<details>
<summary>查看原文（40行）</summary>

```text
async function createSession(ctx, config, opened, args, exec) {
	const creator = callerOf(exec);
	const title = nonEmpty(args?.title);
	if (title === undefined) throw new Error("title must contain non-whitespace text");
	const text = typeof args?.message === "string" ? args.message : "";
	if (text.trim() === "") throw new Error("message must contain non-whitespace text");

	const creatorCwd = creator.session.header.cwd;
	const home = creatorCwd === undefined ? undefined : await workspaceAt(ctx, creatorCwd);
	const requested = nonEmpty(args?.workspace);
	let workspace = home;
	if (requested !== undefined) {
		if (!isAbsolute(requested)) throw new Error("workspace must be an absolute directory path, as session_list shows it");
		workspace = await workspaceAt(ctx, requested);
		if (workspace === undefined) {
			throw new Error(`${requested} is not a registered workspace; session_list with all_workspaces shows the workspaces in use`);
		}
	} else if (workspace === undefined) {
		throw new Error("this session is not in a registered workspace; pass workspace with a path from session_list");
	}
	if (!config.crossWorkspace && workspace.id !== home?.id) {
		throw new Error(`${workspace.path} is not this session's workspace; opening sessions in other workspaces is disabled (crossWorkspace: false)`);
	}

	const content = relayContent(
		{
			id: creator.id,
			title: liveTitle(ctx, creator.session),
			workspace: workspace.id === home?.id ? undefined : (home?.path ?? creatorCwd)
		},
		text
	);
	const bytes = Buffer.byteLength(JSON.stringify(content), "utf8");
	if (bytes > config.maxMessageBytes) {
		throw new Error(`session not opened: the message is ${bytes} bytes, over the ${config.maxMessageBytes}-byte limit`);
	}
	const count = opened.get(creator.id) ?? 0;
	if (count >= config.createLimit) {
		throw new Error(`session not opened: this session has reached its limit of ${config.createLimit} new sessions per Harness run (createLimit)`);
	}
```

</details>

**依据 3 · 源码核查**：[lib/index.js:272-307](https://github.com/tonyzdev/dsh-session-messaging/blob/69a97309ab3462249bdd02802d700ed93d08c55f/lib/index.js#L272-L307)

创建、失败和首条消息。

<details>
<summary>查看原文（36行）</summary>

```text
	// Count the attempt before awaiting; a failed creation gives the slot back.
	opened.set(creator.id, count + 1);
	let sessionId;
	try {
		// Open as an unattributed Host operation, like the Web UI's new-chat button: the new session
		// is a runtime root, not work initiated by the creator's turn.
		({ sessionId } = await ctx.agents.withoutInitiator(() => ctx.sessionController.create({ workspaceId: workspace.id })));
	} catch (error) {
		opened.set(creator.id, (opened.get(creator.id) ?? 1) - 1);
		throw new Error(`session not opened: ${error?.message ?? String(error)}`);
	}
	const resolved = await ctx.agents.withoutInitiator(() => ctx.sessionController.resolveAgent(sessionId));
	if ("error" in resolved) {
		throw new Error(`session ${sessionId} was opened but did not receive the message: ${resolved.error?.message ?? String(resolved.error)}`);
	}
	const target = resolved.agent;

	// Relayed messages never trigger automatic titling, so name the session before its turn starts.
	let accepted;
	try {
		accepted = nonEmpty(ctx.get("sessionTitle")?.rename(target.session, title)?.title);
	} catch (error) {
		ctx.logger?.warn?.(`session-messaging: could not title session ${sessionId}: ${error?.message ?? error}`);
	}
	const message = relayMessage(creator.id, content);
	ctx.agents.withoutInitiator(() => target.followup(message));
	try {
		await ctx.sessions.flush(target.session);
	} catch {}

	return {
		sessionId,
		...(accepted === undefined ? {} : { title: accepted }),
		workspace: workspace.path,
		messageId: message.id
	};
```

</details>

**依据 4 · 源码核查**：[lib/index.js:539-545](https://github.com/tonyzdev/dsh-session-messaging/blob/69a97309ab3462249bdd02802d700ed93d08c55f/lib/index.js#L539-L545)

实例内存和权责声明。

```text
	const opened = new Map();
	ctx.tools.register({
		name: CREATE_TOOL,
		description:
			"Open a new top-level session (a new conversation in the session sidebar) and start it with a message. " +
			"The new session runs independently with default settings and reports back only if your message asks it to reply with session_send_message. " +
			"Returns the new session id.",
```

**依据 5 · 作者声明**：[README.md:192-202](https://github.com/tonyzdev/dsh-session-messaging/blob/69a97309ab3462249bdd02802d700ed93d08c55f/README.md#L192-L202)

作者体验与配额限制。

<details>
<summary>查看原文（11行）</summary>

```text
## 已知限制

> [!CAUTION]
> **被唤醒或新开的会话按它自己的设置运行。** 新开的会话使用默认模型和默认审批策略（实测为 `ask`），不继承发起会话的设置。它如果需要审批，审批请求会停在那个会话里，可能没人在看。

- 只在顶层会话之间通信；子 agent 和 Team 成员仍用 DSH 自带的 `send_message`。
- 「送达」只代表对方的收件箱接受了消息，不代表已经处理；没有重试、去重或已读回执。
- 对方正在运行时收到的消息会并入它这一轮，模型能收到，但不会显示成气泡。只有唤醒会话的消息显示为气泡。
- 气泡里不渲染 Markdown，也不折叠很长的消息。
- 发消息没有频率限制，防止来回客套靠的是来源说明里的提示。`createLimit` 存在内存里，插件重新加载或重启后清零，也不限制「A 开 B、B 再开 C」这样的链条。
- `session_create` 设的标题像手动改名一样被固定，DSH 之后不会再自动改标题。
```

</details>

#### 缺口

- 本轮未观察宿主审批
  **影响**：目标可能停在需要用户处理的状态
  **进一步探讨**：对两个会话分别检查模型、审批和后续处理

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 工具权限和界面能提供哪些保障？

**研究主题**：功能与机制、工程质量与复用、缺陷与关键质疑

#### 完整回答

对子代理既在注册生命周期隐藏工具，也在执行时按来源或委派深度拒绝。工作区配置是同实例策略，默认允许跨工作区请求，不适合作为多用户授权设计。归档检查从可选 registry 取数据，缺失或异常会视为空。Web 端匹配 turn-trigger、relay 元数据和固定文字格式后显示发送会话，其他同槽事件回落到现有 renderer；运行中收到的内容能进入模型却可能没有新气泡，来自作者说明。当前分发实现可限制字节和每会话创建次数，没有每条发信的速率窗口、重复消息键或回复确认。

#### 证据与依据

**依据 1 · 源码核查**：[lib/index.js:67-99](https://github.com/tonyzdev/dsh-session-messaging/blob/69a97309ab3462249bdd02802d700ed93d08c55f/lib/index.js#L67-L99)

子代理、归档及调用权限。

<details>
<summary>查看原文（33行）</summary>

```text
function isSubagentHeader(header) {
	return header?.origin === "subagent" || (header?.delegationDepth ?? 0) > 0;
}

function nonEmpty(value) {
	return typeof value === "string" && value.trim() !== "" ? value.trim() : undefined;
}

function liveTitle(ctx, session) {
	try {
		return nonEmpty(ctx.get("sessionTitle")?.get(session)?.title);
	} catch {
		return undefined;
	}
}

function archivedSessionIds(ctx) {
	try {
		const ids = ctx.get("workspaceRegistry")?.archivedSessionIds;
		return Array.isArray(ids) ? ids : [];
	} catch {
		return [];
	}
}

/** The exact live calling Agent, which must own a top-level session. */
function callerOf(exec) {
	const agent = exec?.agent;
	if (agent?.session === undefined) throw new Error("session messaging requires a calling session");
	if (isSubagentHeader(agent.session.header)) {
		throw new Error("session messaging is only available to top-level sessions; a subagent reaches its parent with send_message");
	}
	return agent;
```

</details>

**依据 2 · 源码核查**：[lib/index.js:169-175](https://github.com/tonyzdev/dsh-session-messaging/blob/69a97309ab3462249bdd02802d700ed93d08c55f/lib/index.js#L169-L175)

工作区及归档门槛。

```text
	if (archivedSessionIds(ctx).includes(targetId)) {
		throw new Error(`session ${targetId} is archived and cannot receive messages until it is restored`);
	}
	const senderWorkspace = sender.session.header.cwd;
	if (!config.crossWorkspace && header.cwd !== senderWorkspace) {
		throw new Error(`session ${targetId} belongs to workspace ${header.cwd}; messaging other workspaces is disabled (crossWorkspace: false)`);
	}
```

**依据 3 · 源码核查**：[lib/index.js:578-605](https://github.com/tonyzdev/dsh-session-messaging/blob/69a97309ab3462249bdd02802d700ed93d08c55f/lib/index.js#L578-L605)

注册和移除工具限制。

<details>
<summary>查看原文（28行）</summary>

```text
	// A subagent cannot be answered through this channel, so it does not see the tools. The
	// restriction lives on `agent.ctx` and in this plugin's effect, so either teardown lifts it.
	const lifts = new Map();
	const hide = (agent) => {
		if (lifts.has(agent) || !isSubagentHeader(agent?.session?.header)) return;
		try {
			lifts.set(agent, agent.ctx.tools.restrict({ deny: TOOL_NAMES }));
		} catch (error) {
			ctx.logger?.warn?.(`session-messaging: could not hide tools from subagent ${agent.id}: ${error?.message ?? error}`);
		}
	};
	ctx.on("agent/created", ({ agent }) => {
		hide(agent);
	});
	ctx.on("agent/disposed", ({ agent }) => {
		lifts.delete(agent);
	});
	ctx.effect(() => {
		for (const agent of ctx.agents.list()) hide(agent);
		return () => {
			for (const lift of lifts.values()) {
				try {
					lift();
				} catch {}
			}
			lifts.clear();
		};
	}, "session-messaging: subagent tool restrictions");
```

</details>

**依据 4 · 源码核查**：[lib/client.js:31-58](https://github.com/tonyzdev/dsh-session-messaging/blob/69a97309ab3462249bdd02802d700ed93d08c55f/lib/client.js#L31-L58)

来源解析绑定 Host 字符格式。

<details>
<summary>查看原文（28行）</summary>

```text
		const JSON_STRING = '"(?:[^"\\\\]|\\\\.)*"';
		// The attribution `relayContent` in index.js writes; test/client.test.js keeps the two in step.
		const ATTRIBUTION = new RegExp(
			`^Message from session (${JSON_STRING})(?: \\((${JSON_STRING})\\))?(?: in workspace .*?)?\\. ` +
				"It was written by that session's agent, not by your user\\. " +
				"To answer, call session_send_message with session_id " +
				`${JSON_STRING}; do not reply only to acknowledge it\\.\\s*`
		);

		/**
		 * Split a relayed message into its sender and the sender's own content.
		 * @param data - `turn-trigger` node data.
		 * @returns the sender and display content, or undefined for any other trigger.
		 */
		function parseRelay(data) {
			const source = data?.source;
			if (source?.kind !== "agent-message" || source.form !== "relay" || typeof source.senderSessionId !== "string") return undefined;
			const content = Array.isArray(data.content) ? data.content : [];
			const first = content[0];
			if (first?.type !== "text" || typeof first.text !== "string") return undefined;
			const match = ATTRIBUTION.exec(first.text);
			if (match === null) return undefined;
			const remainder = first.text.slice(match[0].length);
			return {
				senderId: source.senderSessionId,
				...(match[2] === undefined ? {} : { title: JSON.parse(match[2]) }),
				content: remainder === "" ? content.slice(1) : [{ ...first, text: remainder }, ...content.slice(1)]
			};
```

</details>

**依据 5 · 源码核查**：[lib/client.js:139-159](https://github.com/tonyzdev/dsh-session-messaging/blob/69a97309ab3462249bdd02802d700ed93d08c55f/lib/client.js#L139-L159)

仅接管能解析的触发节点。

<details>
<summary>查看原文（21行）</summary>

```text
				function SessionMessageTriggerView(props) {
					const { node, renderFactorySlot, loadImage, t } = props;
					const relay = React.useMemo(() => parseRelay(node.data), [node.data]);
					if (relay === undefined) {
						const shipped = shippedRenderer(SessionMessageTriggerView);
						return shipped === undefined ? null : h(shipped.component, props);
					}
					return h(RelayBubble, { relay, time: node.data.time, renderFactorySlot, loadImage, t, label });
				}
				ctx.slots.inject(NODE_SLOT, () =>
					ctx.slots.register(
						{
							name: NODE_SLOT,
							key: TRIGGER_KEY,
							locale: "chat",
							// Lower wins; the shipped renderer uses 0.
							priority: -10
						},
						SessionMessageTriggerView
					)
				);
```

</details>

**依据 6 · 作者声明**：[README.md:197-202](https://github.com/tonyzdev/dsh-session-messaging/blob/69a97309ab3462249bdd02802d700ed93d08c55f/README.md#L197-L202)

作者说明界面覆盖、速率和回执。

```text
- 只在顶层会话之间通信；子 agent 和 Team 成员仍用 DSH 自带的 `send_message`。
- 「送达」只代表对方的收件箱接受了消息，不代表已经处理；没有重试、去重或已读回执。
- 对方正在运行时收到的消息会并入它这一轮，模型能收到，但不会显示成气泡。只有唤醒会话的消息显示为气泡。
- 气泡里不渲染 Markdown，也不折叠很长的消息。
- 发消息没有频率限制，防止来回客套靠的是来源说明里的提示。`createLimit` 存在内存里，插件重新加载或重启后清零，也不限制「A 开 B、B 再开 C」这样的链条。
- `session_create` 设的标题像手动改名一样被固定，DSH 之后不会再自动改标题。
```

#### 缺口

- 没有验证真实宿主的归档投影与 UI 竞争
  **影响**：单看气泡无法判断收件完整性
  **进一步探讨**：将源日志、目标日志与 UI 对照

<a id="research-q05"></a>

<a id="detail-section-15"></a>

### Q05 · 怎样验证交接是否有价值？

**研究主题**：采用判断、效果与总成本、新假设与验证

#### 完整回答

有待验证的假设是保留发送会话 ID 并直接发送，可减少核对交接来源和手工复制的问题。可在独立 profile 和同一登记工作区用合成变更单，先人工复制任务，再让插件按 ID 交接同一任务。按正在运行、空闲、已存储三类记录投递到正式答复用时、错误路由、重发和审批等待。工作区限制不生效、消息方向错、重复动作或回复停在审批就停止并回到人工交接。每次发送最多引起宿主接续，是否省时及新增模型用量待测。

#### 证据与依据

**依据 1 · 源码核查**：[lib/index.js:190-214](https://github.com/tonyzdev/dsh-session-messaging/blob/69a97309ab3462249bdd02802d700ed93d08c55f/lib/index.js#L190-L214)

可分别记录收件和轮次。

<details>
<summary>查看原文（25行）</summary>

```text
	const before = ctx.agents.get(targetId);
	const state = before === undefined ? "stored" : before.status === "running" ? "running" : "idle";
	// Resume as an unattributed Host operation, like a Web UI prompt: the target stays a runtime
	// root and is not recorded as work initiated by the sender's turn.
	const resolved = await ctx.agents.withoutInitiator(() => ctx.sessionController.resolveAgent(targetId));
	if ("error" in resolved) throw new Error(`message not delivered: ${resolved.error?.message ?? String(resolved.error)}`);
	const target = resolved.agent;
	exec.signal.throwIfAborted();
	if (ctx.agents.get(target.id) !== target) throw new Error(`message not delivered: session ${targetId} was unloaded during delivery`);

	const message = relayMessage(sender.id, content);
	ctx.agents.withoutInitiator(() => (delivery === "queue" ? target.followup(message) : target.steer(message)));
	// Acceptance is the inbox splice above; the flush only shortens the window before it reaches disk.
	try {
		await ctx.sessions.flush(target.session);
	} catch {}

	const title = liveTitle(ctx, target.session);
	return {
		messageId: message.id,
		sessionId: target.id,
		...(title === undefined ? {} : { title }),
		state,
		delivery
	};
```

</details>

**依据 2 · 源码核查**：[lib/index.js:283-307](https://github.com/tonyzdev/dsh-session-messaging/blob/69a97309ab3462249bdd02802d700ed93d08c55f/lib/index.js#L283-L307)

打开、起步及消息 ID。

<details>
<summary>查看原文（25行）</summary>

```text
	const resolved = await ctx.agents.withoutInitiator(() => ctx.sessionController.resolveAgent(sessionId));
	if ("error" in resolved) {
		throw new Error(`session ${sessionId} was opened but did not receive the message: ${resolved.error?.message ?? String(resolved.error)}`);
	}
	const target = resolved.agent;

	// Relayed messages never trigger automatic titling, so name the session before its turn starts.
	let accepted;
	try {
		accepted = nonEmpty(ctx.get("sessionTitle")?.rename(target.session, title)?.title);
	} catch (error) {
		ctx.logger?.warn?.(`session-messaging: could not title session ${sessionId}: ${error?.message ?? error}`);
	}
	const message = relayMessage(creator.id, content);
	ctx.agents.withoutInitiator(() => target.followup(message));
	try {
		await ctx.sessions.flush(target.session);
	} catch {}

	return {
		sessionId,
		...(accepted === undefined ? {} : { title: accepted }),
		workspace: workspace.path,
		messageId: message.id
	};
```

</details>

**依据 3 · 作者声明**：[README.md:39-42](https://github.com/tonyzdev/dsh-session-messaging/blob/69a97309ab3462249bdd02802d700ed93d08c55f/README.md#L39-L42)

作者声明已试环境。

```text
## 安装

**需要**：DeepSeek Harness `0.2.0+`（已在 macOS 版 `0.2.1-rc.5` 上实测）。插件本身不调用模型，不需要额外的 API key。

```

**依据 4 · 作者声明**：[README.md:192-202](https://github.com/tonyzdev/dsh-session-messaging/blob/69a97309ab3462249bdd02802d700ed93d08c55f/README.md#L192-L202)

作者限制提供对照失败条件。

<details>
<summary>查看原文（11行）</summary>

```text
## 已知限制

> [!CAUTION]
> **被唤醒或新开的会话按它自己的设置运行。** 新开的会话使用默认模型和默认审批策略（实测为 `ask`），不继承发起会话的设置。它如果需要审批，审批请求会停在那个会话里，可能没人在看。

- 只在顶层会话之间通信；子 agent 和 Team 成员仍用 DSH 自带的 `send_message`。
- 「送达」只代表对方的收件箱接受了消息，不代表已经处理；没有重试、去重或已读回执。
- 对方正在运行时收到的消息会并入它这一轮，模型能收到，但不会显示成气泡。只有唤醒会话的消息显示为气泡。
- 气泡里不渲染 Markdown，也不折叠很长的消息。
- 发消息没有频率限制，防止来回客套靠的是来源说明里的提示。`createLimit` 存在内存里，插件重新加载或重启后清零，也不限制「A 开 B、B 再开 C」这样的链条。
- `session_create` 设的标题像手动改名一样被固定，DSH 之后不会再自动改标题。
```

</details>

#### 缺口

- 未安装、运行或读取实际成本
  **影响**：收益与宿主边界均不能外推
  **进一步探讨**：固定宿主和模型，按合成交接对照统计

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)
