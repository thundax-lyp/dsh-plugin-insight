# LazyMind Workflow

[返回分类](../../views/categories/OFFICE-OPERATIONS.md) · [返回首页](../../../README.md)

源码版本：[ea9b67a](https://github.com/LazyAGI/LazyMind/tree/ea9b67ab745c61b4f341f136d0e2ab937e13dca7/integrations/dsh-workflow)

<!-- BEGIN META -->
[![GitHub ★ 1,054](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=1%2C054&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/LazyAGI/LazyMind)
<!-- END META -->

> **功能**：连接 LazyMind 工作流，在 DSH 会话中呈现运行卡片和面板。

> **亮点**：启动请求可绑定驱动会话，历史记录按运行和事件区分，便于对照同一流程的多次结果。[Q01](#research-q01)

> **主要限制**：历史卡片与对话结束都不能证明远端任务已完成，更不能代替审批确认。[Q02](#research-q02)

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
  - [Q01 · 谁绑定了启动请求？](#detail-section-11)
  - [Q02 · 历史卡片等于当前运行吗？](#detail-section-12)
  - [Q03 · 接入和恢复成本怎样？](#detail-section-13)
  - [Q04 · 如何验证重复启动风险？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：在聊天中多次接续流程时，需要认出正在处理的运行。[Q01](#research-q01)

手贴面板链接简单，但需另行对照运行。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 会话关联 | 标记启动来源 | 依赖配对 |
| 卡片 | 回看历史 | 不证明实时状态 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| Node ^22.19.0 或 ≥24 和 DSH | 必需 | 加载 | 归属接口可能不匹配 |
| LazyMind 和配对服务 | 必需 | 工作流控制 | 面板可能缺失 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 连接 | 管理员核对配置 | 确认对应服务 |
| 试用 | 发起测试运行 | 对照驱动身份 |
| 接续 | 打开历史卡片 | 以实时面板为准 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次使用 | 连接器资源 | 配对 | 时间未知 |
| 持续使用 | 轮询与模型调用 | 复查任务 | 费率未知 |
| 失败恢复 | 重新连接 | 检查重复任务 | 耗时未知 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 启动 | 关联会话身份 | 服务去重 |
| 历史 | 逐事件显示 | 当前审批状态 |

> **思考**：历史卡片与对话结束都不能证明远端任务已完成，更不能代替审批确认。[Q02](#research-q02)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：启动请求可绑定驱动会话，历史记录按运行和事件区分，便于对照同一流程的多次结果。[Q01](#research-q01)

按作用域包装原始工具，调用编号变化可能改变默认去重键。

<a id="detail-section-5"></a>

### 1.4 主要限制

历史卡片与对话结束都不能证明远端任务已完成，更不能代替审批确认。[Q02](#research-q02)

<a id="detail-section-6"></a>

### 1.5 使用建议

仅试无外发流程，状态不符即回 LazyMind 核对，不重复启动。[Q03](#research-q03)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

已核对预编译入口，未测实际接续。

- 已检查：作者 README、包清单、源码路径 integrations/dsh-workflow/README.md、integrations/dsh-workflow/package.json、integrations/dsh-workflow/cordis.patch.yml、integrations/dsh-workflow/lib/index.js、integrations/dsh-workflow/lib/client.js 及固定范围 inventory；组件：integrations/dsh-workflow。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：未配对真实服务，未执行审批。
- 下一步：比较旧卡片与实时面板的错选和重试次数。

**分析版本**

- **仓库**：[LazyAGI/LazyMind](https://github.com/LazyAGI/LazyMind)
- **版本号**：0.1.6（[固定提交 ea9b67a](https://github.com/LazyAGI/LazyMind/tree/ea9b67ab745c61b4f341f136d0e2ab937e13dca7)）
- **版本日期**：2026-12-17（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

可在历史记录旁标明最近核对时间，试验是否减少误选旧运行。[Q04](#research-q04)

比较旧卡片与实时面板的错选和重试次数。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .js | source | 2 | 2873 | 2758 | 116 | — |
| .md | source | 1 | 72 | — | — | 1139 |
| .mjs | source | 1 | 20 | 17 | 0 | — |
| .ts | source | 17 | 1376 | 1247 | 64 | — |
| .tsx | source | 1 | 202 | 184 | 11 | — |
| .ts | test | 12 | 1319 | 1242 | 51 | — |

</details>

**活跃度**

[![Issue 未关闭 9](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=9&color=737b86&logo=github)](https://github.com/LazyAGI/LazyMind/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 1](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=1&color=737b86&logo=github)](https://github.com/LazyAGI/LazyMind/issues?q=is%3Aissue+created%3A2026-11-17T10%3A54%3A07.468Z..2026-12-17T10%3A54%3A07.468Z) [![近30天关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/LazyAGI/LazyMind/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-17T10%3A54%3A07.468Z..2026-12-17T10%3A54%3A07.468Z)



统计日期：2026-12-17。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：判断在 DSH 里接续 LazyMind 运行时能否区分历史和当前控制。

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 谁绑定了启动请求？

**研究主题**：场景与需求、贡献与相对优势、功能与机制

#### 完整回答

多次返回同一审批流程的操作者容易在聊天与外部面板间混淆运行。相对手贴链接，连接器配对后安装宿主包装层，按服务名选取工具并保留原始执行器。启动时有可解析参数和驱动会话才写入会话身份，优先沿用调用方给出的非空幂等键，否则从会话和调用编号派生。只有控制结果显示已绑定且驱动一致才走确认分支。这样能核对某次启动与会话的关系，换调用编号重发并不保证仍命中原键，去重还需上游履约。

#### 证据与依据

**依据 1 · 作者声明**：[integrations/dsh-workflow/README.md:3-5](https://github.com/LazyAGI/LazyMind/blob/ea9b67ab745c61b4f341f136d0e2ab937e13dca7/integrations/dsh-workflow/README.md#L3-L5)

作者说明连接和分发。

```text
LazyMind distributes this precompiled bundle with its connector. Connect DeepSeek Harness from LazyMind to install the selected release, configure MCP and create a private pairing file. A fresh installation with no selected or retained release selects the bundled release on first connection. LazyMind Desktop connects the Desktop and Web profiles through DSH's installer.

The supported SDK baseline is DSH 0.1.6-alpha.1. The Node Host adapter uses public scoped tools, lifecycle gates and SessionController; the browser adapter opens the default panel for the current chat’s Core binding and projects standard tool events into historical cards. It never appends a custom `lazymind-workflow/open` event and never reads DSH's signing credentials.
```

**依据 2 · 源码核查**：[integrations/dsh-workflow/package.json:11-20](https://github.com/LazyAGI/LazyMind/blob/ea9b67ab745c61b4f341f136d0e2ab937e13dca7/integrations/dsh-workflow/package.json#L11-L20)

补丁与客户端。

<details>
<summary>查看原文（10行）</summary>

```text
  "dsh": {
    "bundle": {
      "patch": "./cordis.patch.yml"
    },
    "client": {
      "platform": "web",
      "inject": [
        "@deepseek-ai/dsh-client-ui-chat",
        "@deepseek-ai/dsh-client-ui-conversation",
        "@deepseek-ai/dsh-client-ui-layout",
```

</details>

**依据 3 · 源码核查**：[integrations/dsh-workflow/cordis.patch.yml:2-3](https://github.com/LazyAGI/LazyMind/blob/ea9b67ab745c61b4f341f136d0e2ab937e13dca7/integrations/dsh-workflow/cordis.patch.yml#L2-L3)

挂载。

```text
    - id: lazymind-workflow-panel
      name: '@lazymind/dsh-workflow'
```

**依据 4 · 源码核查**：[integrations/dsh-workflow/lib/index.js:2032-2037](https://github.com/LazyAGI/LazyMind/blob/ea9b67ab745c61b4f341f136d0e2ab937e13dca7/integrations/dsh-workflow/lib/index.js#L2032-L2037)

配对和调度锁。

```text
	const stop = watchConnection((signal) => resolveConnection(config, signal), async (current) => {
		const pairing = await loadPairing(current.pairingFile);
		const instance = randomUUID();
		const release = await dispatcherLock(current.pairingFile, instance, processInstance);
		try {
			let mcpReady = readiness.get(current.serverName);
```

**依据 5 · 源码核查**：[integrations/dsh-workflow/lib/index.js:2057-2059](https://github.com/LazyAGI/LazyMind/blob/ea9b67ab745c61b4f341f136d0e2ab937e13dca7/integrations/dsh-workflow/lib/index.js#L2057-L2059)

安装宿主。

```text
			const host = new DshBridge(current.bridgeUrl, pairing, async () => identity);
			const dispose = installHost(ctx, host, current, instance, pairing);
			const stopReviewObserver = observeChatReviews(ctx, pairing, current.serverName);
```

**依据 6 · 源码核查**：[integrations/dsh-workflow/lib/index.js:1394-1411](https://github.com/LazyAGI/LazyMind/blob/ea9b67ab745c61b4f341f136d0e2ab937e13dca7/integrations/dsh-workflow/lib/index.js#L1394-L1411)

包装并注册。

<details>
<summary>查看原文（18行）</summary>

```text
		for (const schema of ctx.tools.schemas()) {
			const operation = workflowOperation(schema.name, config.serverName);
			if (operation === null && (!pairing || !schema.name.startsWith(`mcp__${config.serverName}__`))) continue;
			live.add(schema.name);
			const original = ctx.tools.get(schema.name);
			const previous = registration.wrappers.get(schema.name);
			if (!original || previous?.original === original) continue;
			previous?.dispose();
			const definition = operation === null ? original : workflowTool(original, {
				hostSessionId: runtime.id(coordinator.driver(agent)),
				operation,
				afterResult: (value, exec) => own(coordinator.afterResult(value, call(exec))),
				shouldConclude: (control) => coordinator.shouldConclude(agent, control)
			});
			registration.wrappers.set(schema.name, {
				original,
				dispose: context.tools.register(pairing ? nativeConversationTool(definition, pairing) : definition)
			});
```

</details>

**依据 7 · 源码核查**：[integrations/dsh-workflow/lib/index.js:1166-1189](https://github.com/LazyAGI/LazyMind/blob/ea9b67ab745c61b4f341f136d0e2ab937e13dca7/integrations/dsh-workflow/lib/index.js#L1166-L1189)

启动参数与确认。

<details>
<summary>查看原文（24行）</summary>

```text
		async execute(args, exec) {
			const start = hooks.operation === "start";
			const startArgs = start ? object(args) : void 0;
			if (startArgs && hooks.hostSessionId) {
				const key = typeof startArgs.idempotency_key === "string" && startArgs.idempotency_key ? startArgs.idempotency_key : "dsh-" + createHash("sha256").update(hooks.hostSessionId + "\0" + exec.callId).digest("hex");
				args = {
					...startArgs,
					driver_session_id: hooks.hostSessionId,
					idempotency_key: key
				};
			}
			const value = await original.execute(args, exec);
			const control = hooks.afterResult ? await hooks.afterResult(value, exec) : readControl(value);
			if (hooks.shouldConclude ? hooks.shouldConclude(control, exec) : control?.continuation === "awaiting_user") exec.concludeTurn();
			const record = object(value);
			const fields = object(record?.structuredContent);
			const earlier = readControl(value);
			const confirmed = start && control?.binding?.bound === true && control.binding.driver_session_id === hooks.hostSessionId;
			if (control && fields && record && (confirmed || earlier?.state_version !== control.state_version || earlier?.continuation !== control.continuation)) {
				const update = {
					control,
					...confirmed ? {
						binding_status: "confirmed",
						agent_instruction: ""
```

</details>

#### 缺口

- 上游对重试的去重范围未知。
  **影响**：不宜自行重发有副作用的任务。
  **进一步探讨**：在测试流程核对同一编号和新编号返回的运行记录。

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 历史卡片等于当前运行吗？

**研究主题**：工程质量与复用、缺陷与关键质疑

#### 完整回答

卡片保留历史，不代表当前拥有控制权。浏览器用运行编号加事件序号建立记录，缺配置或无有效结果时不匹配。宿主结果处理会跳过失效代理，读取无关运行时直接返回已有控制状态。是否结束当前轮还取决于作用域持有、无待处理模型任务等条件，等待用户或执行器也可结束对话轮。因此需在原面板复查运行、待办和审批状态，不能从历史卡片或对话停止推断审批完成。

#### 证据与依据

**依据 1 · 源码核查**：[integrations/dsh-workflow/lib/client.js:460-479](https://github.com/LazyAGI/LazyMind/blob/ea9b67ab745c61b4f341f136d0e2ab937e13dca7/integrations/dsh-workflow/lib/client.js#L460-L479)

匹配、标识与保留。

<details>
<summary>查看原文（20行）</summary>

```text
		kind: "lazymind-workflow",
		target: "chat",
		match(event) {
			const run = config ? eventRun(event, config.serverName, config.webUrl) : null;
			return run ? {
				id: `${run.runId}:${event.seq}`,
				role: "start"
			} : null;
		},
		start(_context, match) {
			const run = config ? eventRun(match.event, config.serverName, config.webUrl) : null;
			if (!run) throw new Error("Workflow presentation requires a valid standard tool result");
			return run;
		},
		update(context) {
			return context.state;
		},
		buildViewNode(context) {
			if (!context.start || !context.state) return null;
			return {
```

</details>

**依据 2 · 源码核查**：[integrations/dsh-workflow/lib/client.js:749-753](https://github.com/LazyAGI/LazyMind/blob/ea9b67ab745c61b4f341f136d0e2ab937e13dca7/integrations/dsh-workflow/lib/client.js#L749-L753)

聊天插槽。

```text
	ctx.slots.inject("conversation.chat.node", () => ctx.slots.register({
		name: "conversation.chat.node",
		key: "lazymind-workflow"
	}, Entry));
	ctx.slots.inject("conversation.input.dock", () => ctx.slots.register({
```

**依据 3 · 源码核查**：[integrations/dsh-workflow/lib/index.js:472-490](https://github.com/LazyAGI/LazyMind/blob/ea9b67ab745c61b4f341f136d0e2ab937e13dca7/integrations/dsh-workflow/lib/index.js#L472-L490)

活跃性与非绑定读取。

<details>
<summary>查看原文（19行）</summary>

```text
	async function afterResult(value, exec) {
		if (!exec.agent || runtime.isLive?.(exec.agent) === false || lifetime.aborted) return null;
		const scope = ensure(exec.agent);
		const root = driver(exec.agent);
		const rootScope = ensure(root);
		const operation = exec.operation;
		const returned = readControl(value);
		const fields = object(object(value)?.structuredContent);
		const run = interaction(value, webUrl) ?? (returned ? {
			runId: returned.session_id,
			url: new URL(`/workflow-runs/${encodeURIComponent(returned.session_id)}`, webUrl).href
		} : null);
		const modelOperation = operation === "generation_claim" || operation === "generation_respond";
		const runId = returned?.session_id ?? run?.runId ?? (modelOperation && typeof fields?.session_id === "string" ? fields.session_id : void 0);
		if (!runId) return null;
		if (operation === "generation_respond" && fields?.accepted === true && typeof fields.job_id === "string") {
			for (const linked of scopes.values()) if (linked.runId === runId) linked.modelJobs.delete(fields.job_id);
		}
		if (operation && READS.has(operation) && runId !== scope.runId && runId !== rootScope.runId) return returned;
```

</details>

**依据 4 · 源码核查**：[integrations/dsh-workflow/lib/index.js:657-660](https://github.com/LazyAGI/LazyMind/blob/ea9b67ab745c61b4f341f136d0e2ab937e13dca7/integrations/dsh-workflow/lib/index.js#L657-L660)

结束判断。

```text
		shouldConclude(agent, control) {
			const scope = ensure(agent);
			return scope.activeOwned && !completion(scope) && !hasModelWork(scope) && (scope.unknown || !!scope.runId && ["awaiting_user", "awaiting_executor"].includes(control?.continuation ?? ""));
		},
```

#### 缺口

- 断线后历史和实时面板是否一致未测。
  **影响**：不能仅据卡片继续审批。
  **进一步探讨**：在测试端改变等待状态再重开历史记录对照。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 接入和恢复成本怎样？

**研究主题**：依赖、兼容与流程、效果与总成本、采用判断

#### 完整回答

仅适合已有 LazyMind 的团队在无外发的测试流程对照运行身份。由维护者核对 Node、宿主和连接器，按作者路径完成配对。新旧宿主对代理归属的接口不同，无法确定子代理归属时可能抛错。退出会等待心跳、轮询、历史和宿主清理，再释放锁，不能视作取消远端工作。按每次准确接续记录后台连接资源、模型账单和人工复核时间，单次查看直接用原面板更省配置。

#### 证据与依据

**依据 1 · 源码核查**：[integrations/dsh-workflow/package.json:25-27](https://github.com/LazyAGI/LazyMind/blob/ea9b67ab745c61b4f341f136d0e2ab937e13dca7/integrations/dsh-workflow/package.json#L25-L27)

Node 要求。

```text
  "engines": {
    "node": "^22.19.0 || >=24.0.0"
  },
```

**依据 2 · 作者声明**：[integrations/dsh-workflow/README.md:7-10](https://github.com/LazyAGI/LazyMind/blob/ea9b67ab745c61b4f341f136d0e2ab937e13dca7/integrations/dsh-workflow/README.md#L7-L10)

宿主接口变化。

```text
DSH 0.2.2-rc.2 removed `agents.isOwnedBy`. The adapter uses
`subagents.rootOf` on that host and retains the registry ownership API for older
hosts. Ordinary Session forks remain independent; delegated sessions without a
live runtime owner cannot acquire an independent Workflow binding. The plugin
```

**依据 3 · 源码核查**：[integrations/dsh-workflow/lib/index.js:1043-1051](https://github.com/LazyAGI/LazyMind/blob/ea9b67ab745c61b4f341f136d0e2ab937e13dca7/integrations/dsh-workflow/lib/index.js#L1043-L1051)

归属接口。

```text
	}
	function parent(agent) {
		const agents = ctx.agents;
		if (typeof agents.isOwnedBy === "function") return agents.list().find((candidate) => candidate !== agent && agents.isOwnedBy(agent.session.id, candidate));
		const subagents = ctx.get("subagents");
		if (typeof subagents?.rootOf !== "function" && agent.session.header.origin === "subagent") throw new Error("DSH subagent runtime ownership is unavailable");
		const root = subagents?.rootOf?.(agent);
		return root === agent ? void 0 : root;
	}
```

**依据 4 · 源码核查**：[integrations/dsh-workflow/lib/index.js:2080-2089](https://github.com/LazyAGI/LazyMind/blob/ea9b67ab745c61b4f341f136d0e2ab937e13dca7/integrations/dsh-workflow/lib/index.js#L2080-L2089)

清理和释放。

<details>
<summary>查看原文（10行）</summary>

```text
					const failure = (await Promise.allSettled([
						heartbeat,
						polling,
						history,
						dispose()
					])).find((result) => result.status === "rejected");
					if (failure) throw failure.reason;
				} finally {
					await release();
				}
```

</details>

#### 缺口

- 真实配对恢复及资源消耗缺少数据。
  **影响**：不宜交给生产审批。
  **进一步探讨**：断开测试连接并核对远端任务与本地后台状态。

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 如何验证重复启动风险？

**研究主题**：新假设与验证

#### 完整回答

可在历史卡片旁单独列出最近核实的运行身份与时间，未刷新时提醒先回面板。相比只给链接，有望减少将旧结果当成当前任务的错误，但多次刷新也可能增加服务负担。

#### 证据与依据

**依据 1 · 源码核查**：[integrations/dsh-workflow/lib/client.js:462-475](https://github.com/LazyAGI/LazyMind/blob/ea9b67ab745c61b4f341f136d0e2ab937e13dca7/integrations/dsh-workflow/lib/client.js#L462-L475)

历史按事件分开。

<details>
<summary>查看原文（14行）</summary>

```text
		match(event) {
			const run = config ? eventRun(event, config.serverName, config.webUrl) : null;
			return run ? {
				id: `${run.runId}:${event.seq}`,
				role: "start"
			} : null;
		},
		start(_context, match) {
			const run = config ? eventRun(match.event, config.serverName, config.webUrl) : null;
			if (!run) throw new Error("Workflow presentation requires a valid standard tool result");
			return run;
		},
		update(context) {
			return context.state;
```

</details>

**依据 2 · 源码核查**：[integrations/dsh-workflow/lib/index.js:485-490](https://github.com/LazyAGI/LazyMind/blob/ea9b67ab745c61b4f341f136d0e2ab937e13dca7/integrations/dsh-workflow/lib/index.js#L485-L490)

读取不必转移绑定。

```text
		const runId = returned?.session_id ?? run?.runId ?? (modelOperation && typeof fields?.session_id === "string" ? fields.session_id : void 0);
		if (!runId) return null;
		if (operation === "generation_respond" && fields?.accepted === true && typeof fields.job_id === "string") {
			for (const linked of scopes.values()) if (linked.runId === runId) linked.modelJobs.delete(fields.job_id);
		}
		if (operation && READS.has(operation) && runId !== scope.runId && runId !== rootScope.runId) return returned;
```

#### 缺口

- 提示的实际价值未知。
  **影响**：不计入现有贡献。
  **进一步探讨**：混排重复事件与已结束流程，比较错选率和查询量，错选不降则放弃。

[返回分类](../../views/categories/OFFICE-OPERATIONS.md) · [返回首页](../../../README.md)
