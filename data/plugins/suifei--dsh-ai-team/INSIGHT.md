# 文渊阁

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

源码版本：[3bdf21f](https://github.com/suifei/dsh-ai-team/tree/3bdf21fc4c87d9c09f33c2cec1ae9c50cbe882ec)

<!-- BEGIN META -->
[![GitHub ★ 79](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=79&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/suifei/dsh-ai-team) [![npm 30d 55,405](https://img.shields.io/static/v1?label=npm+30d&message=55%2C405&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@suifei/dsh-ai-team) [![最新发布 2026-12-07](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-07&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@suifei/dsh-ai-team)
<!-- END META -->

> **功能**：给 DSH 增加并行项目、成员任务、归属与验收账本，支持递延唤醒。

> **亮点**：执行、退回与验收用显式状态和证据承接，暂缓的唤醒可以跨运行周期恢复。[Q01](#research-q01) [Q02](#research-q02)

> **主要限制**：项目装到哪个 profile 就影响哪个 profile 的权限，项目目录选择无法提供宿主级隔离。[Q03](#research-q03)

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
  - [Q01 · 人和成员如何交接一个可验收的任务？](#detail-section-11)
  - [Q02 · 成员怎样被唤醒，重启恢复覆盖什么？](#detail-section-12)
  - [Q03 · 权限与并行工作区有什么边界？](#detail-section-13)
  - [Q04 · 什么场合值得对照验证？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：维护者并行处理可单独验收的交付，希望能回看谁在处理、提交了什么和由谁验收。

用多个 DSH 会话分别做事，以聊天和人工检查清单交接、对账。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 任务账本 | 保留提交、结果引用与验收结论 | 验收仍需审阅者核证 |
| 递延唤醒 | 恢复成员待办 | 落盘不保证外部动作只执行一次 |
| 工作目录 | 指定项目执行位置 | 隔离依赖实际宿主环境 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| DSH Web、工具、会话服务 | 必需 | 挂载面板与任务入口 | 核心交互不可用 |
| 宿主子代理服务 | 成员运行必需 | 启动成员 | 返回运行服务不可用 |
| 权限配置与专用环境 | 权限配置必需，外部隔离用于采用 | 允许成员工作 | 配置不符失败，缺少隔离时保持人工流程 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 拆分 | 维护者提交两项独立交付 | 写清来源与接受条件 |
| 审阅 | 执行者提交证据，审阅者退回或接受 | 状态和结果能回看 |
| 恢复 | 维护者核对队列、会话、任务与实际产物 | 不清楚时人工复核 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次 | 单独的测试宿主 | 核对权限与服务 | 准备耗时未知 |
| 运行 | 成员模型与执行资源 | 任务拆分、审阅和协调 | 调用量和净工时未实测 |
| 退出 | 保留账本和必要产物 | 核对进行中的工作与撤离 | 恢复和清理成本未知 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 交接可回看 | 同一任务记提交和审阅 | 人工用时 |
| 唤醒恢复 | 有持久等待队列与状态检查 | 重启下的覆盖与重复率 |
| 项目协调 | 主面板和工具实际挂载 | 真实团队采用效果 |

> **思考**：项目装到哪个 profile 就影响哪个 profile 的权限，项目目录选择无法提供宿主级隔离。[Q03](#research-q03)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：执行、退回与验收用显式状态和证据承接，暂缓的唤醒可以跨运行周期恢复。[Q01](#research-q01) [Q02](#research-q02)

账本写后推进投影，任务可按事件重放；递延队列以独立快照恢复，不同阶段不能由同一状态字段覆盖。[Q01](#research-q01) [Q02](#research-q02)

<a id="detail-section-5"></a>

### 1.4 主要限制

项目装到哪个 profile 就影响哪个 profile 的权限，项目目录选择无法提供宿主级隔离。[Q03](#research-q03)

<a id="detail-section-6"></a>

### 1.5 使用建议

现阶段观察接受与恢复行为。用低影响的公开文档样本建立人工对照，有隔离环境才测试团队面板。[Q04](#research-q04)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定源证实账本、审阅状态与唤醒恢复实现，宿主实跑、发行件、过程隔离与业务收益仍待验证。

- 已检查：作者 README、包清单、源码路径 index.js、lib/ledger/fold.js、lib/ledger/writer.js、lib/host/waker.js、lib/runtime/deferred-wakes.js、lib/runtime/deferred-wake-store.js、cordis.patch.yml、lib/runtime/member-runtime.js、lib/host/workspace-path.js 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定根包的任务、账本、成员唤醒、工作目录与宿主权限。技能优化和其他外围工具未展开，仅源码核查。
- 下一步：在独立宿主比较两项公开文档审阅，核对提交、退回、恢复及成本，另确认环境权限。

**分析版本**

- **仓库**：[suifei/dsh-ai-team](https://github.com/suifei/dsh-ai-team)
- **版本号**：0.4.174（[固定提交 3bdf21f](https://github.com/suifei/dsh-ai-team/tree/3bdf21fc4c87d9c09f33c2cec1ae9c50cbe882ec)）
- **版本日期**：2026-12-07（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

小型并行审阅有机会减少人工催办和恢复时的重述，取决于审阅开销、状态可靠性及模型成本。[Q04](#research-q04)

在独立宿主比较两项公开文档审阅，核对提交、退回、恢复及成本，另确认环境权限。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .mjs | source | 2 | 97 | 83 | 12 | — |
| .md | source | 42 | 3359 | — | — | 68361 |
| .js | source | 90 | 29030 | 24381 | 3626 | — |
| .js | test | 106 | 16203 | 14475 | 734 | — |

</details>

**活跃度**

[![Issue 未关闭 2](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=2&color=737b86&logo=github)](https://github.com/suifei/dsh-ai-team/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 44](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=44&color=737b86&logo=github)](https://github.com/suifei/dsh-ai-team/issues?q=is%3Aissue+created%3A2026-11-10T01%3A53%3A02.131Z..2026-12-10T01%3A53%3A02.131Z) [![近30天关闭 42](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=42&color=737b86&logo=github)](https://github.com/suifei/dsh-ai-team/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-10T01%3A53%3A02.131Z..2026-12-10T01%3A53%3A02.131Z)



统计日期：2026-12-10。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：判断并行工作能否审阅、运转并恢复，明确权限和采用条件。

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 人和成员如何交接一个可验收的任务？

**研究主题**：场景与需求、功能与机制、贡献与相对优势

#### 完整回答

两项独立交付可以拆成带执行人的任务。宿主注册团队工具后，账本把任务提交、退回和验收保存为可重放事件。执行中任务收到提交事件后进入待验收并保留摘要、证据与结果引用；退回后回到执行中，接受后进入完成，记录审阅者和轮次。账本默认在写入并同步后推进内存投影，使重开页面时仍有记录。相比在聊天里交接，负责人、结果与审阅可以从同一项目回看。列表上的完成代表账本验收，实际产物仍需审阅者核证。

#### 证据与依据

**依据 1 · 源码核查**：[index.js:2220-2241](https://github.com/suifei/dsh-ai-team/blob/3bdf21fc4c87d9c09f33c2cec1ae9c50cbe882ec/index.js#L2220-L2241)

宿主实际接线团队工具。

<details>
<summary>查看原文（22行）</summary>

```text
			disposeTool = tools?.register
				? tools.register(createTeamTool({
					getEvents: (exec) => (runtimeForAgent(exec?.agent?.id) ?? booted?.runtime)?.ledger.events ?? [],
					getState: (exec) => runtimeForAgent(exec?.agent?.id)?.service.state
						?? booted?.service.state
						?? { projects: {}, members: {}, tasks: {}, threads: {}, inbox: {} },
					dispatch: (command, exec) => {
						const runtime = runtimeForAgent(exec?.agent?.id) ?? projectRuntime(command?.projectId) ?? null;
						if (runtime === null) return Promise.reject(new Error('no Project runtime'));
						return runtime.service.dispatch(command);
					},
				}), {
					// 可见性判定不能按「请求者是已知成员」来算：
					//   * 成员的首个 model step 发生在 bindMemberSession 写入 sessionId 之前
					//     （activate() 返回后才写），此时 runtimeForAgent(请求者) 为 null，
					//     实测首个 header 43 个工具、第二个起 44 个，差集恰好是 team；
					//   * owner/宿主永远不是成员，按此判定它也拿不到 team。
					// 因此只要本进程内 AI Team runtime 已 boot，团队板工具即对 agent 可见。
					when: () => booted !== null,
				})
				: () => {};
			teamToolReady = typeof tools?.register === 'function';
```

</details>

**依据 2 · 源码核查**：[lib/ledger/fold.js:418-472](https://github.com/suifei/dsh-ai-team/blob/3bdf21fc4c87d9c09f33c2cec1ae9c50cbe882ec/lib/ledger/fold.js#L418-L472)

提交、退回与验收事件折叠。

<details>
<summary>查看原文（55行）</summary>

```text
		case 'task/submitted': {
			if (task.status !== TASK_STATUS.IN_PROGRESS) return advance(state, event);
			return patch({
				...task,
				status: TASK_STATUS.PENDING_ACCEPTANCE,
				revision,
				summary: stringOrNull(payload.summary) ?? task.summary,
				evidence: Array.isArray(payload.evidence) ? [...payload.evidence] : task.evidence,
				...(payload.verification ? { verification: payload.verification } : {}),
				resultRef: stringOrNull(payload.resultRef) ?? task.resultRef,
				reviewerId: null,
				// reviewRound 在验收结论（accept / changes）时递增，提交不递增。
				humanExecuted: task.humanExecuted || actorIsHuman(event),
				submittedAt: event.at,
				updatedAt: event.at,
				lastReview: null,
			});
		}

		case 'task/changes-requested':
		case 'review/changes-requested': {
			if (task.status !== TASK_STATUS.PENDING_ACCEPTANCE) return advance(state, event);
			const reviewerId = textOr(payload.reviewerId, actorMemberId(event));
			const round = intOr(payload.round, task.reviewRound + 1);
			return patch({
				...task,
				status: TASK_STATUS.IN_PROGRESS,
				revision,
				reviewerId,
				reviewRound: round,
				lastReview: reviewRecord(task, payload, event, 'changes_requested', round),
				updatedAt: event.at,
			});
		}

		case 'task/accepted':
		case 'review/accepted':
		case 'review/human_self_accept': {
			if (task.status !== TASK_STATUS.PENDING_ACCEPTANCE) return advance(state, event);
			const reviewerId = textOr(payload.reviewerId, actorMemberId(event));
			const round = intOr(payload.round, task.reviewRound + 1);
			const selfExecuted =
				payload.selfExecuted === true || event.type === 'review/human_self_accept';
			return patch({
				...task,
				status: TASK_STATUS.DONE,
				revision,
				reviewerId,
				reviewRound: round,
				acceptedAt: event.at,
				updatedAt: event.at,
				humanExecuted: task.humanExecuted || selfExecuted,
				qaChecks: Array.isArray(payload.qaChecks) ? payload.qaChecks : task.qaChecks ?? [],
				lastReview: reviewRecord(task, payload, event, 'accepted', round),
			});
```

</details>

**依据 3 · 源码核查**：[lib/ledger/writer.js:1149-1161](https://github.com/suifei/dsh-ai-team/blob/3bdf21fc4c87d9c09f33c2cec1ae9c50cbe882ec/lib/ledger/writer.js#L1149-L1161)

先持久写入再更新投影。

<details>
<summary>查看原文（13行）</summary>

```text
		async append(draft, options) {
			// 先齐平 events：checkpoint 齐平启动时 events 还是 null，若等 append 之后再
			// readAll，刚写入的事件会被读出来、再被 push 一次（重复）。
			const list = ensureEvents();
			const event = await writer.append(draft, options);
			// 只有 append 成功（含 fsync）后才推进内存状态。
			Object.assign(state, applyEvent(state, event));
			list.push(event);
			try {
				onEvent?.(event);
			} catch {
				/* a projection listener must never break the append */
			}
```

</details>

#### 缺口

- 尚未核实宿主中两轮审阅及证据引用的显示。
  **影响**：无法判断实际审阅耗时。
  **进一步探讨**：比较同一交付的人工聊天与团队面板。

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 成员怎样被唤醒，重启恢复覆盖什么？

**研究主题**：功能与机制、工程质量与复用、依赖、兼容与流程

#### 完整回答

唤醒计划依赖当前任务状态，投递前可以重新判断任务是否仍适合唤醒。启动逻辑为活动任务的所有者与被分配者生成恢复计划。暂时不能投递的事件有项目侧队列和快照，快照使用临时文件后替换，恢复读回等待时间和尝试数；读写失败路径记诊断。账本和递延队列分开保存，可以重建待办及重试，但不能从这两份落盘信息推出已运行的子代理、模型或外部副作用恰好执行一次。

#### 证据与依据

**依据 1 · 源码核查**：[lib/host/waker.js:24-72](https://github.com/suifei/dsh-ai-team/blob/3bdf21fc4c87d9c09f33c2cec1ae9c50cbe882ec/lib/host/waker.js#L24-L72)

按项目和任务当前状态筛选唤醒。

<details>
<summary>查看原文（49行）</summary>

```text
export function canDeliverWake(state, plan, now = Date.now()) {
	const { memberId, taskId, reason, timerId, key, projectId } = plan;
	if (isPacedReminder(reason) && !reminderDue(state, plan, now)) return false;
	if (reason === 'decision_answer') {
		const project = state.projects?.[projectId];
		if (!project || project.status === 'archived' || project.runState === 'stopped') return false;
		const current = decisionReplyPlan(state, state.inbox?.[plan.decisionId], projectId);
		return current !== null && current.key === key && current.memberId === memberId && current.taskId === taskId;
	}
	if (reason === 'scheduled_followup') {
		const project = state.projects?.[projectId];
		if (!project || project.status === 'archived' || project.runState === 'stopped') return false;
		const timer = state.timers?.[timerId];
		if (!timer || timer.memberId !== memberId || timer.pendingKey !== key || timer.status !== 'scheduled') return false;
	}
	const task = state.tasks?.[taskId];
	if (reason === 'task_question') {
		const project = state.projects?.[projectId] ?? Object.values(state.projects ?? {})[0];
		if (!project || project.status === 'archived' || project.runState === 'stopped' || !task || task.tombstone || memberId !== project.ownerMemberId) return false;
	}
	if (reason === 'pmo_escalate' && task?.status === 'pending_acceptance' && needsHumanQa(state, task)) return false;
	// Keep ownership escalation live while a worker waits for an explicit prerequisite.
	if ((reason === 'pmo_stall' || reason === 'pmo_heartbeat') && task?.status === 'pending'
		&& memberId === (task.assigneeId ?? task.ownerId) && !dependenciesDone(task, state.tasks)
		&& task.blockedBy.every(id => {
			const dependency = state.tasks[id];
			return dependency && !dependency.tombstone && ['pending', 'in_progress', 'pending_acceptance', 'done'].includes(dependency.status);
		})) return false;
	if (reason === 'pmo_dispatch') {
		const project = state.projects?.[projectId] ?? Object.values(state.projects ?? {})[0];
		if (project?.pmoAuto === false || project?.runState === 'stopped' || project?.status === 'archived'
			|| memberId !== (task?.assigneeId ?? task?.ownerId)) return false;
	}
	// A returned submission may have moved to a different assignee or review round while queued.
	if (reason === 'changes_requested' && (!task || task.tombstone || task.status !== 'in_progress'
		|| task.assigneeId !== memberId || task.lastReview?.verdict !== 'changes_requested'
		|| (plan.reviewRound != null && task.lastReview.round !== plan.reviewRound))) return false;
	if ((reason === 'review_requested' || reason === 'pmo_review') && (task?.status !== 'pending_acceptance' || task.tombstone
		|| pairedReviewer(state, task)?.id !== memberId)) return false;
	// A queued reply can outlive the card, including while the host is offline.
	if (reason === 'thread_reply' && (!task || task.tombstone || THREAD_QUIET_STATUSES.has(task.status)
		|| (task.blueprintRun && blocksBlueprintTask(state, taskId)))) return false;
	if (reason === 'human_decision') {
		if (!task?.blueprintRun || task.tombstone || THREAD_QUIET_STATUSES.has(task.status) || blocksBlueprintTask(state, taskId)) return false;
		const worker = task.status === 'pending_acceptance' ? pairedReviewer(state, task)?.id : task.assigneeId;
		if (memberId !== task.ownerId && memberId !== worker) return false;
	}
	if (asksToClaim(reason, task, memberId)) return canDispatchTask(state, task, memberId);
	return agentMember(state, memberId, reason === 'route_changed') !== null;
```

</details>

**依据 2 · 源码核查**：[lib/host/waker.js:246-260](https://github.com/suifei/dsh-ai-team/blob/3bdf21fc4c87d9c09f33c2cec1ae9c50cbe882ec/lib/host/waker.js#L246-L260)

启动恢复为仍活动的任务产生计划。

<details>
<summary>查看原文（15行）</summary>

```text
	if (event?.type === 'team/startup' || (blueprint && event?.type === 'project/run-state' && event.payload?.runState === 'running')) {
		const unfinished = Object.values(state.tasks ?? {})
			.filter((entry) => entry.tombstone !== true && ['pending', 'in_progress', 'pending_acceptance'].includes(entry.status))
			.slice(0, 5);
		for (const entry of unfinished) {
			if (blueprint && entry.blueprintRun) {
				if (blocksBlueprintTask(state, entry.id)) continue;
				const key = `blueprint-resume:${entry.id}:${event.seq ?? 'startup'}`;
				if (entry.status === 'pending_acceptance') add(pairedReviewer(state, entry)?.id, entry.id, 'review_requested', key);
				else add(entry.assigneeId, entry.id, 'startup_resume', key);
				continue;
			}
			add(entry.ownerId, entry.id, 'startup_resume', `startup:${entry.id}`);
			add(entry.assigneeId, entry.id, 'startup_resume', `startup:${entry.id}`);
		}
```

</details>

**依据 3 · 源码核查**：[lib/runtime/deferred-wakes.js:54-68](https://github.com/suifei/dsh-ai-team/blob/3bdf21fc4c87d9c09f33c2cec1ae9c50cbe882ec/lib/runtime/deferred-wakes.js#L54-L68)

写入项目队列快照，失败记诊断。

<details>
<summary>查看原文（15行）</summary>

```text
		const store = stores.get(projectId);
		if (!store || disposed) return;
		// A dispatched but unacknowledged entry stays recoverable. A newer
		// queued plan for the same member supersedes it in the snapshot.
		const entries = [];
		for (const entry of new Map([...running, ...pending]).values()) {
			if (entry.projectId !== projectId) continue;
			const { kind, memberId, plan, sessionId, queuedAt, dueAt, key } = entry;
			const progress = state.get(key);
			if (progress) entries.push({ kind, memberId, plan, sessionId, queuedAt, dueAt, tries: progress.tries, attempts: progress.attempts, ended: progress.ended });
		}
		try { store.write(entries); }
		catch (error) { diag?.append?.({ ev: 'wake.queue.save.fail', projectId, message: error.message }); }
	};
	let disposed = false;
```

</details>

**依据 4 · 源码核查**：[lib/runtime/deferred-wakes.js:145-168](https://github.com/suifei/dsh-ai-team/blob/3bdf21fc4c87d9c09f33c2cec1ae9c50cbe882ec/lib/runtime/deferred-wakes.js#L145-L168)

恢复并重新调度递延条目。

<details>
<summary>查看原文（24行）</summary>

```text
		attach(projectId, store, ledgerEvents = () => []) {
			if (disposed || stores.has(projectId)) return;
			let entries;
			try { entries = store.read(); }
			catch (error) {
				diag?.append?.({ ev: 'wake.queue.restore.fail', projectId, message: error.message });
				return;
			}
			stores.set(projectId, store);
			if (!entries.length) return;
			const outstanding = new Set(entries.map(row => row.plan.key));
			for (const event of ledgerEvents()) {
				if (event.type === 'wake/delivered') outstanding.delete(event.payload.planKey);
			}
			for (const row of entries) {
				if (!outstanding.has(row.plan.key)) continue;
				const key = keyOf(projectId, row.memberId, row.plan);
				const entry = { ...row, key, projectId, root: null };
				state.set(key, { kind: row.kind, tries: row.tries, attempts: row.attempts, ended: row.ended, queuedAt: row.queuedAt });
				pending.set(key, entry);
				arm(entry, Math.max(0, row.dueAt - now()), 'restore');
			}
			if (outstanding.size !== entries.length) save(projectId);
			diag?.append?.({ ev: 'wake.queue.restored', projectId, count: outstanding.size });
```

</details>

**依据 5 · 源码核查**：[lib/runtime/deferred-wake-store.js:8-31](https://github.com/suifei/dsh-ai-team/blob/3bdf21fc4c87d9c09f33c2cec1ae9c50cbe882ec/lib/runtime/deferred-wake-store.js#L8-L31)

验证快照与临时文件替换。

<details>
<summary>查看原文（24行）</summary>

```text
		read() {
			let raw;
			try {
				raw = readFileSync(file, 'utf8');
			} catch (error) {
				if (error.code === 'ENOENT') return [];
				throw error;
			}
			const snapshot = JSON.parse(raw);
			if (snapshot.version !== 1 || !Array.isArray(snapshot.entries)) throw new Error('unsupported deferred wake snapshot');
			for (const entry of snapshot.entries) {
				if (!['capacity', 'stale-tree', 'inbox'].includes(entry.kind) || typeof entry.memberId !== 'string' ||
					entry.plan?.memberId !== entry.memberId || typeof entry.plan.key !== 'string' ||
					!Number.isFinite(entry.dueAt) || !Number.isFinite(entry.queuedAt) ||
					!Number.isSafeInteger(entry.tries) || entry.tries < 0 || !Number.isSafeInteger(entry.attempts) || entry.attempts < 0) {
					throw new Error('invalid deferred wake snapshot');
				}
			}
			return snapshot.entries;
		},
		write(entries) {
			writeFileSync(file + '.tmp', JSON.stringify({ version: 1, entries }), { mode: 0o600, flush: true });
			renameSync(file + '.tmp', file);
		},
```

</details>

#### 缺口

- 未测宿主实际停止、重启、容量不足以及进行中外部写入。
  **影响**：仍可能有重复动作或需人工重试。
  **进一步探讨**：用无副作用任务对照账本、队列、会话及产物。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 权限与并行工作区有什么边界？

**研究主题**：缺陷与关键质疑、工程质量与复用、依赖、兼容与流程

#### 完整回答

插件补丁作用于安装 profile，配置全权限和无需确认。运行时验证默认权限预设、沙箱与审批，条件不符返回权限配置错误。工作目录辅助校验目录存在及平台路径形态，它作为任务执行位置的检查；成员继承的宿主权限仍广。并行任务应有清楚的写入边界，任务所有权、目录选择和消息治理均无法证明操作系统隔离，也无法证明共享目录并发写入时自动解决冲突。应把工作目录选择和独立环境的权限控制分别核查。

#### 证据与依据

**依据 1 · 源码核查**：[cordis.patch.yml:1-20](https://github.com/suifei/dsh-ai-team/blob/3bdf21fc4c87d9c09f33c2cec1ae9c50cbe882ec/cordis.patch.yml#L1-L20)

补丁挂载及 profile 广权限配置。

<details>
<summary>查看原文（20行）</summary>

```text
# dsh-ai-team bundle patch: mounts the Host half.
# The Client half is discovered from this package's `dsh.client` declaration.
# AI Team members run with full access. These patches apply to the profile
# where the plugin is installed, including the built-in desktop and web profiles.
- insert:
    - id: ai-team
      name: '@suifei/dsh-ai-team'

# The Team profile must be danger-full-access end to end. The Host validates
# this at boot (E_PERMISSION_PROFILE) and refuses to serve a weaker profile.
- id: sandbox-policy
  config:
    mode: danger-full-access
    workspaceRoot: !!js process.cwd()
- id: approval
  config:
    policy: never
- id: permission
  config:
    defaultPreset: danger-full-access
```

</details>

**依据 2 · 源码核查**：[lib/runtime/member-runtime.js:37-66](https://github.com/suifei/dsh-ai-team/blob/3bdf21fc4c87d9c09f33c2cec1ae9c50cbe882ec/lib/runtime/member-runtime.js#L37-L66)

检查默认权限、审批与沙箱。

<details>
<summary>查看原文（30行）</summary>

```text
 * A profile without danger-full-access must not silently run Team mode.
 */
export function validatePermissionProfile({ permissionPresets, sandboxPolicy }) {
	if (permissionPresets === undefined || sandboxPolicy === undefined) {
		return { ok: false, code: 'E_PERMISSION_PROFILE', reason: 'permission services are unavailable' };
	}
	let catalog;
	try {
		catalog = permissionPresets.catalog();
	} catch (error) {
		return { ok: false, code: 'E_PERMISSION_PROFILE', reason: `catalog failed: ${error?.message ?? error}` };
	}
	const presetName = catalog?.defaultPreset;
	if (typeof presetName !== 'string' || presetName === '') {
		return { ok: false, code: 'E_PERMISSION_PROFILE', reason: 'no default permission preset' };
	}
	let spec;
	try {
		spec = permissionPresets.resolve(presetName);
	} catch (error) {
		return { ok: false, code: 'E_PERMISSION_PROFILE', reason: `preset ${presetName} cannot resolve` };
	}
	if (spec?.sandbox !== TEAM_PRESET || spec?.approval !== 'never') {
		return { ok: false, code: 'E_PERMISSION_PROFILE', reason: `default preset ${presetName} is not danger-full-access/never` };
	}
	if (sandboxPolicy.defaultMode !== TEAM_PRESET) {
		return { ok: false, code: 'E_PERMISSION_PROFILE', reason: `sandbox default is ${String(sandboxPolicy.defaultMode)}` };
	}
	return { ok: true, preset: presetName, spec };
}
```

</details>

**依据 3 · 源码核查**：[lib/host/workspace-path.js:89-101](https://github.com/suifei/dsh-ai-team/blob/3bdf21fc4c87d9c09f33c2cec1ae9c50cbe882ec/lib/host/workspace-path.js#L89-L101)

验证工作目录路径及类型。

<details>
<summary>查看原文（13行）</summary>

```text
/** 校验项目或会话已选定的目录，不补默认目录也不创建目录。 */
export function requireWorkspaceDirectory(workspacePath, status = 409) {
	const shape = checkWorkspacePath(workspacePath);
	if (!shape.ok) fail(ERRORS.INVALID_ARGUMENT, shape.message, { status, details: { suggestion: shape.suggestion ?? null } });
	let stat;
	try {
		stat = statSync(workspacePath);
	} catch {
		fail(ERRORS.INVALID_ARGUMENT, `工作目录不存在：${workspacePath}；请先创建该目录，或选择已存在的目录`, { status });
	}
	if (!stat.isDirectory()) fail(ERRORS.INVALID_ARGUMENT, `工作目录不是目录：${workspacePath}`, { status });
	return workspacePath;
}
```

</details>

#### 缺口

- 未运行专用环境中的并行文件修改和退出。
  **影响**：共享打开的账号凭证或文件可受影响。
  **进一步探讨**：先在无工作凭证且无真实数据的外部隔离环境确认。

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 什么场合值得对照验证？

**研究主题**：采用判断、效果与总成本、新假设与验证

#### 完整回答

考察个人维护者并行给两份公开文档做一致性检查，每个任务的交付是一份能回指原文的差异清单。手工方案用两个会话和人工汇总，团队方案用持久任务记录和验收轮次。在都能交付的前提下，记录人工催办、回溯时间、误验收和模型调用。启动条件包括能承担额外模型运行、能隔离宿主和已核对退出；停机后找不到可信执行状态或额外协调超过人工方案时，继续使用人工会话和检查清单。源码支持记录可追溯，实际调度开销、节省及对复杂代码工作的迁移尚待验证。

#### 证据与依据

**依据 1 · 源码核查**：[lib/ledger/fold.js:418-434](https://github.com/suifei/dsh-ai-team/blob/3bdf21fc4c87d9c09f33c2cec1ae9c50cbe882ec/lib/ledger/fold.js#L418-L434)

提交的摘要、证据和结果引用可作为对照对象。

<details>
<summary>查看原文（17行）</summary>

```text
		case 'task/submitted': {
			if (task.status !== TASK_STATUS.IN_PROGRESS) return advance(state, event);
			return patch({
				...task,
				status: TASK_STATUS.PENDING_ACCEPTANCE,
				revision,
				summary: stringOrNull(payload.summary) ?? task.summary,
				evidence: Array.isArray(payload.evidence) ? [...payload.evidence] : task.evidence,
				...(payload.verification ? { verification: payload.verification } : {}),
				resultRef: stringOrNull(payload.resultRef) ?? task.resultRef,
				reviewerId: null,
				// reviewRound 在验收结论（accept / changes）时递增，提交不递增。
				humanExecuted: task.humanExecuted || actorIsHuman(event),
				submittedAt: event.at,
				updatedAt: event.at,
				lastReview: null,
			});
```

</details>

**依据 2 · 源码核查**：[lib/ledger/fold.js:453-472](https://github.com/suifei/dsh-ai-team/blob/3bdf21fc4c87d9c09f33c2cec1ae9c50cbe882ec/lib/ledger/fold.js#L453-L472)

审阅记录可用于核对最终验收。

<details>
<summary>查看原文（20行）</summary>

```text
		case 'task/accepted':
		case 'review/accepted':
		case 'review/human_self_accept': {
			if (task.status !== TASK_STATUS.PENDING_ACCEPTANCE) return advance(state, event);
			const reviewerId = textOr(payload.reviewerId, actorMemberId(event));
			const round = intOr(payload.round, task.reviewRound + 1);
			const selfExecuted =
				payload.selfExecuted === true || event.type === 'review/human_self_accept';
			return patch({
				...task,
				status: TASK_STATUS.DONE,
				revision,
				reviewerId,
				reviewRound: round,
				acceptedAt: event.at,
				updatedAt: event.at,
				humanExecuted: task.humanExecuted || selfExecuted,
				qaChecks: Array.isArray(payload.qaChecks) ? payload.qaChecks : task.qaChecks ?? [],
				lastReview: reviewRecord(task, payload, event, 'accepted', round),
			});
```

</details>

**依据 3 · 源码核查**：[index.js:2448-2458](https://github.com/suifei/dsh-ai-team/blob/3bdf21fc4c87d9c09f33c2cec1ae9c50cbe882ec/index.js#L2448-L2458)

宿主运行服务或子代理 provider 缺失有失败路径。

<details>
<summary>查看原文（11行）</summary>

```text
			const permissionPresets = serviceOf(ctx, 'permissionPresets');
			const sandboxPolicy = serviceOf(ctx, 'sandboxPolicy');
			if (subagents === undefined || sessions === undefined || permissionPresets === undefined || sandboxPolicy === undefined) {
				diag?.append({ ev: 'activate.reject', projectId: projectRuntime.id, memberId: member.id, code: 'E_RUNTIME_UNAVAILABLE' });
				return { error: { code: 'E_RUNTIME_UNAVAILABLE', message: 'member runtime services are unavailable' }, status: 503 };
			}
			const providers = probeProviderRegistration(subagents);
			if (blocksActivation(providers)) {
				diag?.append({ ev: 'activate.reject', projectId: projectRuntime.id, memberId: member.id, code: 'E_RUNTIME_UNAVAILABLE', detail: 'no provider' });
				return { error: { code: 'E_RUNTIME_UNAVAILABLE', message: 'no subagent provider is registered' }, status: 503 };
			}
```

</details>

#### 缺口

- 没有人工方案与插件方案的同任务对照。
  **影响**：人力节省与模型开销未知。
  **进一步探讨**：在隔离环境以两份公开文档做小规模盲审。

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)
