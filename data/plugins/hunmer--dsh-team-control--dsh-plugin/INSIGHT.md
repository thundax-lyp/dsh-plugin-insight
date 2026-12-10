# DSH Team Control

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

源码版本：[1cdd1c5](https://github.com/hunmer/dsh-team-control/tree/1cdd1c5e764ff035ac9ae4c304b141879b53ab02/dsh-plugin)

<!-- BEGIN META -->
[![GitHub ★ 58](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=58&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/hunmer/dsh-team-control) [![npm 30d 5,364](https://img.shields.io/static/v1?label=npm+30d&message=5%2C364&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-team-control) [![最新发布 2026-11-26](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-26&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-team-control)
<!-- END META -->

> **功能**：把 DSH 子会话和本地 sidecar 的任务、状态与成员工具接起来。

> **亮点**：[Q01](#research-q01) 与 [Q02](#research-q02) 把队员身份与任务节点接入工具。

> **主要限制**：[Q02](#research-q02) 和 [Q03](#research-q03) 的派发失败与权限下发不能由表面的状态替代验收。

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
  - [Q01 · Host 插件如何把任务交给 DSH 子会话？](#detail-section-11)
  - [Q02 · 依赖就绪、投递失败与回执如何区分？](#detail-section-12)
  - [Q03 · 自动拉起与成员权限有没有可独立验收的限制？](#detail-section-13)
  - [Q04 · 何时值得替代父会话手工派发？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：需要多子会话交付的 DSH 使用者。

父会话手工各自派发和收集。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

**能力**

#### 可用能力

| 能力 | 用途 | 边界 |
| --- | --- | --- |
| 团队派发 | 把任务交给宿主成员 | 需独立验证会话 |
| 权限回执 | 显示预设应用结果 | 未应用时仍可能继续 |

**流程与依赖**

#### 启动与依赖

| 依赖 | 用途 | 缺失时 |
| --- | --- | --- |
| DSH tools、subagents | 启动成员与收发 | 不能派发 |
| 本地 sidecar | 任务记录与调度 | 明确失败或尝试启动 |

#### 启动步骤

| 步骤 | 动作 | 验收 |
| --- | --- | --- |
| 定义 | 准备两项只读工作 | 任务与成员 ID 追溯 |
| 派发 | 验证实际子会话响应 | 结果独立可审 |
| 退出 | 停止作业并核对状态 | 没有未知残余任务 |

**效果与成本**

#### 成本

| 阶段 | 资源 | 人工与未知 |
| --- | --- | --- |
| 首次 | 独立宿主与测试数据 | 配置和依赖待验证 |
| 持续 | 模型、服务或本地资源 | 人工验收及异常处理未测 |
| 退出 | 保留原始资料和记录 | 回到原流程前核查结果 |

#### 效果

| 结果 | 证据 | 未知 |
| --- | --- | --- |
| 团队派发 | 把任务交给宿主成员 | 需独立验证会话 |
| 权限回执 | 显示预设应用结果 | 未应用时仍可能继续 |

> **思考**：[Q02](#research-q02) 和 [Q03](#research-q03) 的派发失败与权限下发不能由表面的状态替代验收。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01) 与 [Q02](#research-q02) 把队员身份与任务节点接入工具。

[Q02](#research-q02) 有任务状态与投递分界，[Q03](#research-q03) 应核对权限生效。

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q02](#research-q02) 和 [Q03](#research-q03) 的派发失败与权限下发不能由表面的状态替代验收。

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q04](#research-q04) 先以隔离的小型任务核对行为和退出条件。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

仅核查固定子包与运行依赖边界，无实际宿主验证。

- 已检查：作者 README、包清单、源码路径 dsh-plugin/cordis.patch.yml、dsh-plugin/package.json、dsh-plugin/index.js、dsh-plugin/README.md 及固定范围 inventory；组件：dsh-plugin。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：未运行、安装或停止任何宿主和进程。
- 下一步：隔离小样核查真实回执、权限和 sidecar 重启。

**分析版本**

- **仓库**：[hunmer/dsh-team-control](https://github.com/hunmer/dsh-team-control)
- **版本号**：0.3.3（[固定提交 1cdd1c5](https://github.com/hunmer/dsh-team-control/tree/1cdd1c5e764ff035ac9ae4c304b141879b53ab02)）
- **版本日期**：2026-12-07（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q04](#research-q04) 测试联合回执能否减少查证。

隔离小样核查真实回执、权限和 sidecar 重启。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .js | source | 3 | 5101 | 4280 | 652 | — |
| .md | source | 5 | 361 | — | — | 5980 |

</details>

**活跃度**

[![Issue 未关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/hunmer/dsh-team-control/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 3](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=3&color=737b86&logo=github)](https://github.com/hunmer/dsh-team-control/issues?q=is%3Aissue+created%3A2026-11-10T03%3A23%3A35.372Z..2026-12-10T03%3A23%3A35.372Z) [![近30天关闭 3](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=3&color=737b86&logo=github)](https://github.com/hunmer/dsh-team-control/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-10T03%3A23%3A35.372Z..2026-12-10T03%3A23%3A35.372Z)



统计日期：2026-12-10。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：核查 Host 子包实际装配、任务派发及中断边界。

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · Host 插件如何把任务交给 DSH 子会话？

**研究主题**：场景与需求、功能与机制、贡献与相对优势

#### 完整回答

适合多个成员要处理有依赖任务且需要集中追查时使用。与父会话手工派发相比，根组件是可加载的 Host 子包，真正执行在 DSH 子代理，sidecar 持有任务与团队记录。启动成员时传入父会话、工作区、模型和预设并生成新会话 ID，随后向 sidecar 添加身份。部署结果要能将任务和实际成员会话对上。

#### 证据与依据

**依据 1 · 源码核查**：[dsh-plugin/index.js:2842-2869](https://github.com/hunmer/dsh-team-control/blob/1cdd1c5e764ff035ac9ae4c304b141879b53ab02/dsh-plugin/index.js#L2842-L2869)

宿主子代理启动。

<details>
<summary>查看原文（28行）</summary>

```text
      // 继承 Lead 的 route 也要过启用闸门：停用项不该被成员继续使用；effort 同理。
      await assertRouteEnabled(s, ctx, route.provider, route.model, route.reasoningEffort);
      const agentOptions = {};
      if (args.agentProvider || args.model || pickedByBoard) {
        if (route.provider) agentOptions.provider = String(route.provider);
        if (route.model) agentOptions.model = String(route.model);
        if (route.reasoningEffort && (args.reasoningEffort || pickedByBoard)) agentOptions.reasoningEffort = String(route.reasoningEffort);
      }
      const memberName = String(args.name).trim();
      const description = String(args.description || args.role || memberName).slice(0, 200);
      const sessionId = randomUUID();
      const started = await subs.startActivation(activationSpec({
        prompt: [{ type: 'text', text: String(args.prompt) }],
        parent: caller,
        ...(team && team.workspace ? { cwd: team.workspace } : {}),
        ...(Object.keys(agentOptions).length ? { agentOptions } : {}),
        ...(agentPreset ? { agentPreset } : {}),
      }, {
        delivery: 'parent',
        childId: sessionId,
        provider,
        label: memberLabel(memberName, description),
        signal: exec.signal || AbortSignal.timeout(s.requestTimeoutMs),
      }));
      // 成员跑的是一整轮 agent loop，结果由 dsh_team_report_task 汇报；这里只防止未处理的 rejection。
      if (started && started.result && typeof started.result.catch === 'function') started.result.catch(() => {});
      // 子会话发布后立刻把 preset 落到会话（会覆盖 subagent 继承来的 approval=never）。
      const presetResult = applyPermissionPreset(ctx, sessionId, permissionPreset);
```

</details>

**依据 2 · 源码核查**：[dsh-plugin/index.js:2871-2886](https://github.com/hunmer/dsh-team-control/blob/1cdd1c5e764ff035ac9ae4c304b141879b53ab02/dsh-plugin/index.js#L2871-L2886)

sidecar 注册成员。

<details>
<summary>查看原文（16行）</summary>

```text
      const registered = await request(s, '/api/agents/register', {
        method: 'POST',
        body: {
          // 用解析后的 team.id，而不是原始 args.teamId：teamId 可省略并回退到会话绑定的团队，
          // 原始值此时是 undefined，直接透传会让 sidecar 报 `teamId required`。
          teamId: team.id,
          name: memberName,
          sessionId,
          parentSessionId: caller.id != null ? String(caller.id) : null,
          role: args.role || 'teammate',
          model: args.model || route.model || null,
          contextMode: context,
          agentProvider: route.provider || null,
          permissionPreset,
          ...(agentPreset ? { agentPreset } : {}),
          // 实际生效的思考强度（含从 Lead 继承的值）：面板成员卡片据此展示，之后不可变
```

</details>

**依据 3 · 源码核查**：[dsh-plugin/index.js:4361-4371](https://github.com/hunmer/dsh-team-control/blob/1cdd1c5e764ff035ac9ae4c304b141879b53ab02/dsh-plugin/index.js#L4361-L4371)

真正注册工具及 dispose。

<details>
<summary>查看原文（11行）</summary>

```text
/** Cordis apply：注册全局工具，接管自动拉起的 sidecar，并把 agent 生命周期桥接到 sidecar。 */
export function apply(ctx, config) {
  const s = resolveConfig(config);
  ctx.effect(() => {
    const disposers = buildTools(s, ctx).map((tool) => ctx.tools.register(tool));
    return () => {
      for (const dispose of disposers.reverse()) { try { dispose(); } catch { /* ignore */ } }
      leadByTeam.clear(); teamCache.clear(); sessionMember.clear(); dispatching.clear(); teamBySession.clear(); contextReportAt.clear(); prewalkArmed.clear();
      for (const timer of idleTimers.values()) clearTimeout(timer);
      for (const timer of startTimers.values()) clearTimeout(timer);
      idleTimers.clear(); startTimers.clear(); agentStatusBySession.clear(); lastReplyBySession.clear();
```

</details>

#### 缺口

- 未对照真实成员
  **影响**：启动与登记失败的盘面需要验证
  **进一步探讨**：用两个只读成员检查会话和团队记录。

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 依赖就绪、投递失败与回执如何区分？

**研究主题**：功能与机制、工程质量与复用

#### 完整回答

插件维护单团队进程内派发防重，向 sidecar 请求下一项可派发任务，先记录成员绑定和运行状态再投递。投递失败尝试向 sidecar 回报 failed，回报失败被吞，因此不能保证所有失败都归档。投递成功才启观察器来检查是否真的开始处理；作者说明后续还有成员回报或状态兜底。

#### 证据与依据

**依据 1 · 源码核查**：[dsh-plugin/index.js:1278-1319](https://github.com/hunmer/dsh-team-control/blob/1cdd1c5e764ff035ac9ae4c304b141879b53ab02/dsh-plugin/index.js#L1278-L1319)

sidecar 请求、投递和失败处理。

<details>
<summary>查看原文（42行）</summary>

```text
  if (dispatching.has(teamId)) return { dispatched: [], reason: 'busy' };
  dispatching.add(teamId);
  const dispatched = [];
  try {
    for (let i = 0; i < s.agentDispatchMax; i++) {
      let r;
      try {
        r = await request(s, '/api/agents/dispatch', { method: 'POST', body: { teamId } });
      } catch (err) {
        return { dispatched, error: String(err?.message || err) };
      }
      if (!r || !r.dispatched) {
        return {
          dispatched,
          ...(r && r.reason ? { reason: r.reason } : {}),
          // sidecar 的附加诊断（建图窗口等）原样透传，别让 Lead 看到「no_ready_task」就以为依赖写错了
          ...(r && r.settled ? { settled: r.settled } : {}),
          ...(r && r.hint ? { hint: r.hint } : {}),
        };
      }
      const { task, member } = r;
      // 先记绑定再投递：成员第一轮 LLM 调用可能在 sendMessage 返回后就已开始
      if (member.agentSessionId) rememberMember(member.agentSessionId, teamId, member.id, null, member.permissionPreset, member.name);
      // 任务已投递：先按「在跑」记账，agent/status 的 running 事件可能因为状态未变化而不发
      if (member.agentSessionId) agentStatusBySession.set(String(member.agentSessionId), 'running');
      try {
        await deliverTask(s, ctx, lead, teamId, task, member);
      } catch (err) {
        // 投递失败：把任务交回 sidecar（走失败重试），不要把任务挂死在 running
        await request(s, '/api/agents/report', {
          method: 'POST',
          body: { sessionId: member.agentSessionId, status: 'failed', summary: `派发失败：${String(err?.message || err)}` },
        }).catch(() => { /* ignore */ });
        return { dispatched, error: `sendMessage failed: ${String(err?.message || err)}` };
      }
      dispatched.push({ taskId: task.id, task: task.subject, member: member.name });
      // 投递成功 ≠ 真的跑起来：开一个「有没有活动」的监视，模型路由挂了也能把任务交回去
      if (member.agentSessionId) armStartWatchdog(s, String(member.agentSessionId), teamId, task.id);
    }
    return { dispatched, reason: 'max_rounds' };
  } finally {
    dispatching.delete(teamId);
```

</details>

**依据 2 · 源码核查**：[dsh-plugin/README.md:17-27](https://github.com/hunmer/dsh-team-control/blob/1cdd1c5e764ff035ac9ae4c304b141879b53ab02/dsh-plugin/README.md#L17-L27)

作者描述任务图、状态与控制。

<details>
<summary>查看原文（11行）</summary>

```text
## 成员 = 真 DSH sub-agent

`dsh_team_spawn` 用 `subagents.startActivation` 拉起一个子会话，成员用自己的模型与工具干活；sidecar 只做任务/DAG/审批/看板：

1. `dsh_team_spawn` → 解析并下发权限预设、解析 `agentPreset` → `subagents.startActivation({delivery:'parent', childId, provider, label, request:{prompt, parent, cwd: team.workspace, agentOptions?, agentPreset?}})` → 把子会话 id 作为 `sessionId` `POST /api/agents/register`，成员出现在看板上。
2. 建任务/依赖满足 → 插件调度器（`agentDispatchMs`，默认 1.5s 一跳）调 `POST /api/agents/dispatch` **原子认领**一条 ready 任务 → `subagents.sendMessage(lead, sessionId, [{type:'text', text: 任务简报}])` 把任务发进该成员的信箱。
3. 成员干完 → 自己调 `dsh_team_report_task`（精确摘要/成败，`/api/agents/report`），或由 `agent/status` 事件在回合结束时兜底收尾（`/api/agents/status`）。
4. 成员报 `blocked` 时任务退回 `blocked`（**不消耗重试**），阻塞原因进 `blockers` 与 `/api/blockers`。
5. 成员的 session 工具调用由 `tools/execute` 上报为 span；sidecar 用 `member.agent_session_id` 把这些 span 挂到成员节点下。

`dsh_team_control`：`interrupt` 先落库 `interrupted` 并把在途任务转 `paused`（不计 attempts、不自动重派），然后 `subagents.interrupt` 中止成员当前回合；`resume` 重新武装；`assign` 把 `paused`/ready 任务交给 idle 成员；`abort` 把任务永久置为 `aborted` 终态（不重试）。面板的团队/看板停止另有 `forceStopPump`：轮询到成员刚变为 `interrupted` 后，用持久化的 `parentSessionId` 以 `{kind:'user'}` 授权真正中断其会话，并冻结到 resume。
```

</details>

#### 缺口

- 未见真实异常回报
  **影响**：重试、任务状态和并发可能需恢复
  **进一步探讨**：用模拟 sidecar 故障对照任务和子会话。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 自动拉起与成员权限有没有可独立验收的限制？

**研究主题**：依赖、兼容与流程、缺陷与关键质疑

#### 完整回答

Host 缺 sidecar 时按 autoStart 分支；检测到存活的 sidecar 尚无响应会等待而不是重起。成员权限预设在 startActivation 之后下发，是否成功从 permissionPresetApplied 和警告取；代码继续向 sidecar 登记成员，不能将预设值当安全隔离或假定在子会话首次执行前已经生效。

#### 证据与依据

**依据 1 · 源码核查**：[dsh-plugin/index.js:153-172](https://github.com/hunmer/dsh-team-control/blob/1cdd1c5e764ff035ac9ae4c304b141879b53ab02/dsh-plugin/index.js#L153-L172)

启动健康和重复进程保护。

<details>
<summary>查看原文（20行）</summary>

```text
async function ensureSidecar(s) {
  if (!s.token) s.token = tryReadToken(s.home);
  if (await isUp(s.baseUrl)) return s;
  if (!s.autoStart) {
    throw new Error(`dsh-team sidecar 不可达：${s.baseUrl}。请先运行：node "${s.entry}" up --port ${s.port} --data "${s.home}"，或在插件 config 里设 autoStart: true。`);
  }
  // sidecar 忙时 /api/health 可能 >1.5s 无响应（同步写大 DB / 广播事件），不能据此判定它已死。
  // 已有 sidecar 进程存活时先等它恢复，绝不再 spawn 第二个实例：重复实例会在 listen 阶段
  // EADDRINUSE 退出，但若先构造 core 就会执行 recoverAll 把在途成员标成 interrupted，
  // 表现为「自动调度被 sidecar 重启拦住」。修复后的 sidecar 也保证占端口成功后才 recover。
  if (!s.starting && sidecarPidAlive(s)) {
    s.starting = (async () => {
      const deadline = Date.now() + Math.min(s.startTimeoutMs, 10000);
      while (Date.now() < deadline) {
        if (await isUp(s.baseUrl)) return;
        await sleep(150);
      }
      throw new Error(`dsh-team sidecar 进程存活但 ${s.baseUrl} 无响应（可能在处理长任务）；为避免重复实例污染 team.db 未重新拉起，请稍后重试或手动 down/up。`);
    })().finally(() => { s.starting = null; });
  } else if (!s.starting) {
```

</details>

**依据 2 · 源码核查**：[dsh-plugin/index.js:2852-2874](https://github.com/hunmer/dsh-team-control/blob/1cdd1c5e764ff035ac9ae4c304b141879b53ab02/dsh-plugin/index.js#L2852-L2874)

先启动再应用权限。

<details>
<summary>查看原文（23行）</summary>

```text
      const sessionId = randomUUID();
      const started = await subs.startActivation(activationSpec({
        prompt: [{ type: 'text', text: String(args.prompt) }],
        parent: caller,
        ...(team && team.workspace ? { cwd: team.workspace } : {}),
        ...(Object.keys(agentOptions).length ? { agentOptions } : {}),
        ...(agentPreset ? { agentPreset } : {}),
      }, {
        delivery: 'parent',
        childId: sessionId,
        provider,
        label: memberLabel(memberName, description),
        signal: exec.signal || AbortSignal.timeout(s.requestTimeoutMs),
      }));
      // 成员跑的是一整轮 agent loop，结果由 dsh_team_report_task 汇报；这里只防止未处理的 rejection。
      if (started && started.result && typeof started.result.catch === 'function') started.result.catch(() => {});
      // 子会话发布后立刻把 preset 落到会话（会覆盖 subagent 继承来的 approval=never）。
      const presetResult = applyPermissionPreset(ctx, sessionId, permissionPreset);

      const registered = await request(s, '/api/agents/register', {
        method: 'POST',
        body: {
          // 用解析后的 team.id，而不是原始 args.teamId：teamId 可省略并回退到会话绑定的团队，
```

</details>

**依据 3 · 源码核查**：[dsh-plugin/index.js:2904-2909](https://github.com/hunmer/dsh-team-control/blob/1cdd1c5e764ff035ac9ae4c304b141879b53ab02/dsh-plugin/index.js#L2904-L2909)

回执显示预设状态。

```text
        permissionPreset: registered.member?.permissionPreset || permissionPreset,
        agentPreset: registered.member?.agentPreset || agentPreset || null,
        ...(agentPresetWarning ? { agentPresetWarning } : {}),
        permissionPresetApplied: presetResult.applied,
        ...(presetResult.reason ? { permissionPresetWarning: presetResult.reason } : {}),
        ...(presetResult.error ? { permissionPresetWarning: presetResult.error } : {}),
```

#### 缺口

- 未验证当前 DSH 权限及启动时序
  **影响**：不代表严格的执行范围
  **进一步探讨**：先以只读任务核真实宿主权限。

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 何时值得替代父会话手工派发？

**研究主题**：采用判断、效果与总成本、新假设与验证

#### 完整回答

用两个只读、交付不重叠的任务量测从接受、成员实际启动到有回执的总时间。对照手工父会话流程，记录失败重试、人工合并和退出。假设是如果让派发确认、真正开始和完成的回执同时携带成员会话与任务 ID，可降低异常查证时间。若 sidecar 或权限不可确认，继续原生子会话。

#### 证据与依据

**依据 1 · 源码核查**：[dsh-plugin/index.js:1298-1315](https://github.com/hunmer/dsh-team-control/blob/1cdd1c5e764ff035ac9ae4c304b141879b53ab02/dsh-plugin/index.js#L1298-L1315)

记录任务、投递与开始的不同阶段。

<details>
<summary>查看原文（18行）</summary>

```text
      const { task, member } = r;
      // 先记绑定再投递：成员第一轮 LLM 调用可能在 sendMessage 返回后就已开始
      if (member.agentSessionId) rememberMember(member.agentSessionId, teamId, member.id, null, member.permissionPreset, member.name);
      // 任务已投递：先按「在跑」记账，agent/status 的 running 事件可能因为状态未变化而不发
      if (member.agentSessionId) agentStatusBySession.set(String(member.agentSessionId), 'running');
      try {
        await deliverTask(s, ctx, lead, teamId, task, member);
      } catch (err) {
        // 投递失败：把任务交回 sidecar（走失败重试），不要把任务挂死在 running
        await request(s, '/api/agents/report', {
          method: 'POST',
          body: { sessionId: member.agentSessionId, status: 'failed', summary: `派发失败：${String(err?.message || err)}` },
        }).catch(() => { /* ignore */ });
        return { dispatched, error: `sendMessage failed: ${String(err?.message || err)}` };
      }
      dispatched.push({ taskId: task.id, task: task.subject, member: member.name });
      // 投递成功 ≠ 真的跑起来：开一个「有没有活动」的监视，模型路由挂了也能把任务交回去
      if (member.agentSessionId) armStartWatchdog(s, String(member.agentSessionId), teamId, task.id);
```

</details>

**依据 2 · 源码核查**：[dsh-plugin/README.md:24-36](https://github.com/hunmer/dsh-team-control/blob/1cdd1c5e764ff035ac9ae4c304b141879b53ab02/dsh-plugin/README.md#L24-L36)

阻塞和权限使用说明。

<details>
<summary>查看原文（13行）</summary>

```text
4. 成员报 `blocked` 时任务退回 `blocked`（**不消耗重试**），阻塞原因进 `blockers` 与 `/api/blockers`。
5. 成员的 session 工具调用由 `tools/execute` 上报为 span；sidecar 用 `member.agent_session_id` 把这些 span 挂到成员节点下。

`dsh_team_control`：`interrupt` 先落库 `interrupted` 并把在途任务转 `paused`（不计 attempts、不自动重派），然后 `subagents.interrupt` 中止成员当前回合；`resume` 重新武装；`assign` 把 `paused`/ready 任务交给 idle 成员；`abort` 把任务永久置为 `aborted` 终态（不重试）。面板的团队/看板停止另有 `forceStopPump`：轮询到成员刚变为 `interrupted` 后，用持久化的 `parentSessionId` 以 `{kind:'user'}` 授权真正中断其会话，并冻结到 resume。

## 权限：Leader 按成员分配 DSH 权限预设

插件**不做权限判定**，也不碰文件/进程/网络。每个成员启动时用宿主的 `permissionPresets.set(session, name)` 下发预设：

- `dsh_team_create.permissionPreset`：团队默认值（默认 `workspace-write`）。
- `dsh_team_spawn.permissionPreset`：成员覆盖；不传则继承团队。
- 返回值里的 `permissionPresetApplied` 表示是否真的写进子会话；宿主没有这个服务或预设名未知时给 `permissionPresetWarning`，不阻断派发。
- `dsh_team_member({action:"update", permissionPreset})` 可对 **运行中** 的成员热改权限（直接 `permissionPresets.set`，无需 interrupt）；换模型/上下文/组合仍要求先 `interrupt`。
```

</details>

#### 缺口

- 没有真实延迟或收费
  **影响**：价值待受控核查
  **进一步探讨**：记录固定样本两组完成时间及状态误判。

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)
