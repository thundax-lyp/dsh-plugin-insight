# 嘟嘟（Dudu）

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

源码版本：[baf13f9](https://github.com/weiwenhao/dudu/tree/baf13f97bcc1dded726018e684702df27034bf5f/host/dudu-plugin)

<!-- BEGIN META -->
[![GitHub ★ 192](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=192&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/weiwenhao/dudu) [![npm 30d 1,961](https://img.shields.io/static/v1?label=npm+30d&message=1%2C961&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-dudu) [![最新发布 2026-12-03](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-03&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-dudu)
<!-- END META -->

> **功能**：把议题、DSH 工作区会话和负责人回复关联起来，展示待答与运行进度。

> **亮点**：[Q01](#research-q01) 把议题和真实 DSH 会话做成持久对应，[Q02](#research-q02) 让待答进入负责人的议题反馈路径。

> **主要限制**：[Q01](#research-q01) 的会话启动可能先于绑定，[Q02](#research-q02) 的回复保存、送达、结案和终止各有不同的失败边界。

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
  - [Q01 · 从议题指派到真实工作区会话需要哪些条件，发生冲突时怎么处理？](#detail-section-11)
  - [Q02 · 负责人如何辨认待答、送达和会话结束，议题已结与进程结束如何对应？](#detail-section-12)
  - [Q03 · 是否值得用低风险业务任务对照原工作法？](#detail-section-13)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：开发负责人在看板交接一项工作，并根据会话提问继续决策，最后核对结案。

在团队看板分配议题，手工打开 DSH 会话并贴会话引用和进度。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 议题指派 | 在关联工作区生成会话 | 要求可用宿主与项目目录 |
| 负责人答复 | 记录决策并转给会话 | 界面保存成功与送达分开 |
| 结案收尾 | 会话空闲后尝试归档和释放 | 活跃工作可继续，需核实运行状态 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| DSH Host 和会话服务 | 必需 | 提供工作区、运行会话与状态投影 | 恢复原看板及独立会话 |
| 已验证的代理权限和外联策略 | 由试用环境提供 | 确认隔离条件 | 保持观察 |
| 手机或连接器 | 可选 | 扩展通知及集成 | 试用停用 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 指派 | 合成议题与项目目录关联 | 核对单条会话键 |
| 待答 | 从议题查看并回复 | 核对宿主已收到 |
| 收尾 | 标记议题结案 | 人工确认宿主进程终止 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 启用 | 宿主及隔离工作区 | 核许可证、版本和权限 | 环境投入未测 |
| 持续 | 宿主及模型用量 | 跟进待答和核对回传 | 模型与人工时间未测 |
| 退出 | 归档或终止会话 | 处理持续运行及历史 | 恢复成本未测 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 回溯会话 | 持久议题与宿主会话键 | 定位时间与误配率 |
| 交接 | 会话待答进入议题 | 实际送达时间及失败率 |
| 结案 | 保留活跃状态并调用回收 | 停止一致性 |

> **思考**：[Q01](#research-q01) 的会话启动可能先于绑定，[Q02](#research-q02) 的回复保存、送达、结案和终止各有不同的失败边界。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01) 把议题和真实 DSH 会话做成持久对应，[Q02](#research-q02) 让待答进入负责人的议题反馈路径。

工作区由 DSH 建立，宿主权限由预设服务承接。会话先启动后关联，议题已结与执行结束各自确认。

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q01](#research-q01) 的会话启动可能先于绑定，[Q02](#research-q02) 的回复保存、送达、结案和终止各有不同的失败边界。

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q03](#research-q03) 当前保持观察，试用前必须证实只读与外联隔离。对照人工看板，仅用独立合成仓库，分别检查回复送达和会话实际结束。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

源码确认平台接线、项目目录及权限预设、真实会话和议题之间的数据流。实际运行与隔离仍待验证。

- 已检查：作者 README、包清单、源码路径 scripts/package-desktop.mjs、host/assistant/issues/api.mjs、host/dudu-plugin/index.mjs、host/assistant/home/assign.mjs、host/assistant/home/agent-sessions.mjs、host/assistant/home/dsh-sessions.mjs 及固定范围 inventory；组件：host/dudu-plugin。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定版本的 dsh-dudu Host 与其议题、会话适配源码。手机、自动调度、连接器、外部 harness 的具体隔离实现未核。
- 下一步：未安装或运行插件。核查固定源码的成功及可见失败分支，合成对照未执行。

**分析版本**

- **仓库**：[weiwenhao/dudu](https://github.com/weiwenhao/dudu)
- **版本号**：0.4.0（[固定提交 baf13f9](https://github.com/weiwenhao/dudu/tree/baf13f97bcc1dded726018e684702df27034bf5f)）
- **版本日期**：2026-12-04（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q03](#research-q03) 检验关联会话能否缩短找回与交接时间，并维持送达率和退出的可验证性。

未安装或运行插件。核查固定源码的成功及可见失败分支，合成对照未执行。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .js | source | 95 | 8947 | 7364 | 1367 | — |
| .mjs | source | 14 | 1974 | 1710 | 210 | — |
| .md | source | 4 | 113 | — | — | 1661 |
| .jsx | source | 135 | 13102 | 11653 | 1038 | — |

</details>

**活跃度**

[![Issue 未关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/weiwenhao/dudu/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 2](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=2&color=737b86&logo=github)](https://github.com/weiwenhao/dudu/issues?q=is%3Aissue+created%3A2026-11-08T02%3A40%3A01.776Z..2026-12-08T02%3A40%3A01.776Z) [![近30天关闭 2](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=2&color=737b86&logo=github)](https://github.com/weiwenhao/dudu/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-08T02%3A40%3A01.776Z..2026-12-08T02%3A40%3A01.776Z)



统计日期：2026-12-08。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：已有项目工作区时，议题关联会话能否让负责人少回查一次进度、继续回答并安全收尾？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 从议题指派到真实工作区会话需要哪些条件，发生冲突时怎么处理？

**研究主题**：场景与需求、功能与机制、贡献与相对优势、工程质量与复用

#### 完整回答

开发负责人手工从看板切进终端或聊天容易丢掉议题与会话的对应。此插件的议题动作先写指派，再交给会话启动钩子。启动时检查议题有有效代理、未结案且有目录，按项目目录通过 DSH 的工作区注册和会话控制建会话，应用权限和模型后送第一条消息，最后回填会话键。等待上限限制界面等待，启动仍可继续。启动完成还会复核指派、目录、会话和结案状态，发生变化则尝试停止并收起新会话。第一条消息已经发出，冲突清理无法撤回已经发生的动作，故不能据此承诺原子派发。

#### 证据与依据

**依据 1 · 源码核查**：[scripts/package-desktop.mjs:37-56](https://github.com/weiwenhao/dudu/blob/baf13f97bcc1dded726018e684702df27034bf5f/scripts/package-desktop.mjs#L37-L56)

包内 dist 依赖递归复制自宿主源码。

<details>
<summary>查看原文（20行）</summary>

```text
async function copyRuntime(file) {
  if (copied.has(file)) return;
  copied.add(file);
  if (bundled.has(file)) { await bundleRuntime(file); return; }
  const source = join(root, 'host', file);
  const body = await readFile(source, 'utf8');
  const target = join(runtime, file);
  await mkdir(dirname(target), { recursive: true });
  await copyFile(source, target);
  for (const match of body.matchAll(/(?:from\s*|import\s*(?:\(\s*)?)['"](\.{1,2}\/[^'"]+\.mjs)['"]/g)) {
    const dependency = resolve(dirname(source), match[1]);
    const hostRoot = join(root, 'host') + '/';
    if (!dependency.startsWith(hostRoot)) throw new Error('Plugin runtime import escapes host source.');
    await copyRuntime(dependency.slice(hostRoot.length));
  }
}
const entrypoint = await readFile(join(plugin, 'index.mjs'), 'utf8');
const roots = [...entrypoint.matchAll(/from\s*['"]\.\/dist\/([^'"]+\.mjs)['"]/g)].map((match) => match[1]);
if (!roots.length) throw new Error('The desktop plugin has no runtime entrypoints.');
for (const file of roots) await copyRuntime(file);
```

</details>

**依据 2 · 源码核查**：[host/assistant/issues/api.mjs:54-65](https://github.com/weiwenhao/dudu/blob/baf13f97bcc1dded726018e684702df27034bf5f/host/assistant/issues/api.mjs#L54-L65)

有效指派进入插件钩子。

<details>
<summary>查看原文（12行）</summary>

```text
async function assign(issues, { id, agent, session, project, selection, ...rest }, scope) {
  const { onAssign } = scope;
  if (!validIssueSelection(selection, agent)) return { outcome: 'needs_clarification', code: 'invalid_model' };
  if (agent && session === undefined) {
    const current = issues.get(id, { logLimit: 1 });
    if (current.outcome === 'success' && current.issue.agent === agent && current.issue.session && (!project || project.path === current.issue.project?.path)) {
      return { outcome: 'no_op', message: 'The issue has this agent and its session already.', issue: current.issue };
    }
  }
  const result = issues.assign(id, { agent, session, ...(project === undefined ? {} : { project }), ...meta(rest, scope), ...(selection ? { selection } : {}) });
  if (result.outcome === 'success') await hand(onAssign, result.issue, selection ? { selection } : undefined);
  return result;
```

</details>

**依据 3 · 源码核查**：[host/dudu-plugin/index.mjs:436-454](https://github.com/weiwenhao/dudu/blob/baf13f97bcc1dded726018e684702df27034bf5f/host/dudu-plugin/index.mjs#L436-L454)

宿主把议题钩子绑定到真实会话与附件能力。

<details>
<summary>查看原文（19行）</summary>

```text
  const agentSessions = createAgentSessions({ dsh });
  const hooks = createAssignment({
    issues: assignment.issues,
    attachmentsOf: (issue, entry, sessionId) => assignment.issueAttachments.promptParts(issue, entry, sessionId, ctx.fileUploads),
    repairDefaults: async (issue) => {
      if (issue.agent !== 'claude' || !issue.session?.startsWith('dsh:')) return;
      const options = sessionOptions(assignment.assistant?.memory?.rules?.()?.rules?.['ASSIGN.md'], issue, { home: homedir(), defaultAccess: null });
      if (options.problem) return;
      const initial = assignment.issues.sessionStart(issue.id, issue.session);
      try { await dsh.repairDefaults(issue.session.slice(4), initial, { access: options.access == null, model: !options.model }); }
      catch (error) { console.warn(`[dudu] Legacy Claude defaults could not be restored: ${error.message}`); }
    },
    agentSessions,
    snapshotOf: (key) => assignment.snapshots?.snapshotOf(key),
    release: (key) => assignment.release?.(key.slice('dsh:'.length)), // an issue that is Done or Canceled closes its agent's process with its session
    // What ASSIGN.md allows for this kind of issue; full access when it says nothing (3.3, owner 2026-11-09), and for Claude Code its own default.
    accessOf: (issue) => sessionOptions(assignment.assistant?.memory?.rules?.()?.rules?.['ASSIGN.md'], issue, { home: homedir(), defaultAccess: issue.agent === 'claude' ? null : 'danger-full-access' }),
  });
  Object.assign(assignment, { sessions: agentSessions, sessionState: hooks.sessionState, sessionHandledAt: hooks.sessionHandledAt, sessionTurnActive: hooks.sessionTurnActive, onAssign: hooks.onAssign, onReply: hooks.onReply, forward: hooks.forward, onResume: hooks.onResume, start: hooks.start, setAccess: hooks.setAccess, closeFor: hooks.closeFor, restore: hooks.restore });
```

</details>

**依据 4 · 源码核查**：[host/assistant/home/assign.mjs:124-154](https://github.com/weiwenhao/dudu/blob/baf13f97bcc1dded726018e684702df27034bf5f/host/assistant/home/assign.mjs#L124-L154)

开始前校验及消息送出后的冲突复查。

<details>
<summary>查看原文（31行）</summary>

```text
  async function begin(id, options) {
    const got = issues.get(id, { logLimit: 1 });
    if (got.outcome !== 'success') return got;
    const { issue } = got;
    const agent = issue.agent;
    if (!AGENTS[agent]) return { outcome: 'no_op', message: 'The issue has no agent that works in sessions.', issue };
    if (finished(issue)) return { outcome: 'no_op', message: `A ${issue.status} issue does not start a session.`, issue };
    if (issue.session) {
      await adopt(issue, { reconcile: true });
      return { outcome: 'no_op', message: 'The issue has a session already.', issue: issues.get(id, { logLimit: 1 }).issue ?? issue };
    }

    const said = { ...accessOf(issue), ...options };
    if (said.problem) return refuse(issue, said.problem);
    const access = said.access;
    let cwd;
    try { cwd = issue.project?.path; } catch (error) { return refuse(issue, error.message); }
    if (!cwd) return refuse(issue, '这个 issue 没有项目目录');
    const text = firstMessage({ issue });
    const initial = issues.initialAttachments(id);
    if (initial.outcome !== 'success' || initial.items.length && !attachmentsOf) return refuse(issue, 'Issue attachment is unavailable.');
    const started = await agentSessions.start({ issue, agent, firstMessage: text, cwd, access, model: said.model,
      selection: said.selection ?? issues.initialSelection?.(id),
      ...(initial.items.length ? { attachments: (sessionId) => attachmentsOf(issue, { data: { attachments: initial.items } }, sessionId) } : {}) });
    if (started.outcome !== 'success') return refuse(issue, started.message, started);

    // Another agent, a session of its own or Done may have come while it started: then this one is not wanted.
    const again = issues.get(id, { logLimit: 1 });
    if (again.outcome !== 'success' || again.issue.agent !== agent || again.issue.project?.path !== cwd || again.issue.session || finished(again.issue)) {
      await agentSessions.close(started.key, { stop: true });
      return { outcome: 'no_op', message: 'The issue changed while its session started.', ...(again.issue ? { issue: again.issue } : {}) };
```

</details>

**依据 5 · 源码核查**：[host/assistant/home/assign.mjs:156-162](https://github.com/weiwenhao/dudu/blob/baf13f97bcc1dded726018e684702df27034bf5f/host/assistant/home/assign.mjs#L156-L162)

绑定新会话，接收启动早到事件。

```text
    bySession.set(started.key, id);
    const bound = issues.update(id, { session: started.key, ask: '' }, { actor: 'dudu' });
    note(id, WORDS.started(AGENTS[agent]), { key: started.key, agent, provider: started.provider, model: started.model, access: started.access, cwd });
    closeOthers(id, started.key);
    const heard = early.get(started.key);
    if (heard) { early.delete(started.key); await reflect(id, started.key, heard); }
    return { outcome: 'success', key: started.key, issue: bound.issue ?? again.issue };
```

**依据 6 · 源码核查**：[host/assistant/home/assign.mjs:188-194](https://github.com/weiwenhao/dudu/blob/baf13f97bcc1dded726018e684702df27034bf5f/host/assistant/home/assign.mjs#L188-L194)

有限等待不会取消启动。

```text
  async function onAssign(issue, options) {
    if (!issue) return;
    if (!AGENTS[issue.agent]) { closeOthers(issue.id, null); return; } // the agent was taken away: its session goes with it
    const work = guard('A session could not be started', () => start(issue, options));
    // The page waits for this answer; a DSH that is slow to start a session does not hold it for long, the start goes on.
    await Promise.race([work, sleep(waitMs, undefined, { ref: false })]);
  }
```

**依据 7 · 源码核查**：[host/assistant/home/agent-sessions.mjs:251-275](https://github.com/weiwenhao/dudu/blob/baf13f97bcc1dded726018e684702df27034bf5f/host/assistant/home/agent-sessions.mjs#L251-L275)

建会话、应用设置与送首条消息。

<details>
<summary>查看原文（25行）</summary>

```text
    }
    const label = title || (issue?.ref ? `${issue.ref} ${issue.title ?? ''}` : AGENTS[agent]);
    let sessionId;
    try {
      ({ sessionId } = await dsh.createSession({ cwd, title: label, ...(issue?.project?.name ? { workspaceTitle: issue.project.name } : {}) }));
    } catch (error) { return failure(error, 'Check that the folder exists.'); }

    // Followed from the moment it exists, so that no event of the first turn is missed.
    const entry = newEntry(sessionId, { agent, cwd, touchedAt: now() });
    entries.set(sessionId, entry);
    const seen = entry.seen;
    try {
      await dsh.selectModel(sessionId, chosen);
      await dsh.setAccess(sessionId, access); // before the first message: the harnesses read the mode when a turn starts
      const content = typeof attachments === 'function' ? await attachments(sessionId) : attachments;
      await dsh.prompt(sessionId, firstMessage.trim(), ...(content.length ? [{ attachments: content }] : []));
    } catch (error) {
      entries.delete(sessionId);
      await Promise.resolve(dsh.archive(sessionId, { stop: true })).catch(() => {}); // a session that never took its first message is not left in the sidebar
      return failure(error);
    }
    // The prompt is accepted, so the turn is on its way and DSH announces it within moments; unless it has been heard of already.
    if (entry.seen === seen) { begins(entry); entry.running = true; }
    settle(entry);
    return { outcome: 'success', key: entry.key, sessionId, agent, provider: chosen.provider, model: chosen.model, access, cwd };
```

</details>

**依据 8 · 源码核查**：[host/assistant/home/dsh-sessions.mjs:266-272](https://github.com/weiwenhao/dudu/blob/baf13f97bcc1dded726018e684702df27034bf5f/host/assistant/home/dsh-sessions.mjs#L266-L272)

真正调用 DSH 工作区与会话服务。

```text
    async createSession({ cwd, title, workspaceTitle }) {
      const workspace = await service('workspaceRegistry').create(cwd, workspaceTitle);
      const { sessionId } = await service('sessionController').create({ workspaceId: workspace.id });
      // The first message would name the session after its first words; the issue's id and title are what the owner looks for.
      if (title) await service('sessionController').rename({ sessionId, title }).catch(() => {});
      return { sessionId };
    },
```

#### 缺口

- 未运行并发指派和失败恢复。
  **影响**：界面返回不能作为会话已创建凭据。
  **进一步探讨**：对比议题会话键和宿主事件，确认首次消息与会话唯一性。

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 负责人如何辨认待答、送达和会话结束，议题已结与进程结束如何对应？

**研究主题**：功能与机制、缺陷与关键质疑、依赖、兼容与流程

#### 完整回答

同步时同时保留议题状态和 DSH 会话事实。活动投影跟进会话事件，议题只回填等待负责人的待答信息，普通已答或完成事件不替负责人关闭议题。答复先记成议题决策，若会话正等待则回给会话，否则尝试恢复原会话并提交消息。发送异常会记录待处理；保存成功并不能确认会话收到了消息。Done 和 Canceled 的回收常规路径保留活跃或待答会话，空闲归档成功或已归档才尝试释放进程，失败可能只留下日志。关闭看板或标记状态无法代替核对 DSH 停止及进程。

#### 证据与依据

**依据 1 · 源码核查**：[host/dudu-plugin/index.mjs:543-565](https://github.com/weiwenhao/dudu/blob/baf13f97bcc1dded726018e684702df27034bf5f/host/dudu-plugin/index.mjs#L543-L565)

宿主从投影及全局会话事件更新活动。

<details>
<summary>查看原文（23行）</summary>

```text
  const sessionActivity = createSessionActivity({
    readLog,
    onContent: (details) => boardAnnounce.content(details),
    receipts: readReceipts,
    projected: (id) => { const session = ctx.sessions.get(id); return session ? activityProjection?.stateOf(session) : null; },
    readProjection: async (sessionId, signal) => {
      try { return await ctx.sessionQuery.inspectSession(sessionId, (session) => activityProjection.stateOf(session), signal); }
      catch (error) { if (error.code === 'SESSION_QUERY_SESSION_NOT_FOUND') return null; throw error; }
    },
    listProjections: async (signal) => (await ctx.sessionController.list({}, signal)).items,
    diagnostics: assignment.sessionDiagnostics,
    snapshotOf: hooks.snapshotOf, nativeSnapshotOf: (key) => snapshots.snapshotOf(key), liveOf: (id) => ctx.agents?.get(id),
    // A read or an unread mark that moved something is told to the phones at once (native-board-changes.mjs).
    changed: () => assignment.boardChanged?.(),
  });
  const stopAttention = ctx.on('session/event', (session) => {
    if (!session?.id || !activityProjection) return;
    const attention = activityProjection.stateOf(session);
    sessionActivity.observe(session.id, attention);
    sessionActivity.noteContent(session.id, attention);
    // A turn began or ended, a question or an answer was recorded: the phones read the board again now, not at their next poll.
    assignment.boardSessionChanged?.(session.id, attention);
  }, { global: true });
```

</details>

**依据 2 · 源码核查**：[host/assistant/home/assign.mjs:84-105](https://github.com/weiwenhao/dudu/blob/baf13f97bcc1dded726018e684702df27034bf5f/host/assistant/home/assign.mjs#L84-L105)

待答写回，活跃会话保持。

<details>
<summary>查看原文（22行）</summary>

```text
  // --- observe session facts without moving the owner's workflow --------------------------------------------------------
  async function reflect(id, key, change) {
    if (suspended.has(id)) return;
    const got = issues.get(id, { logLimit: 1 });
    if (got.outcome !== 'success') return;
    const { issue } = got;
    if (issue.session !== key) return; // the issue has another session now
    const { to: state, snapshot } = change;
    const facts = JSON.stringify([key, state, snapshot.pending ?? null, snapshot.error ?? '']);
    if (observed.get(id) === facts) return;
    observed.set(id, facts);
    if (finished(issue)) {
      // Done is the owner's word: a session that still works is not interrupted, and is put away once it has stopped.
      if (state !== 'running' && state !== 'waiting_owner') await closeFor(issue);
      return;
    }
    if (!['running', 'waiting_owner', 'finished', 'idle', 'error', 'stopped'].includes(state)) return;
    const ask = state === 'waiting_owner' ? snapshot.pending?.text ?? '' : '';
    if (issue.ask !== ask) issues.update(id, { ask }, { actor: 'dudu' });
  }

  const unsubscribe = agentSessions.onChange((change) => {
```

</details>

**依据 3 · 源码核查**：[host/assistant/issues/api.mjs:36-50](https://github.com/weiwenhao/dudu/blob/baf13f97bcc1dded726018e684702df27034bf5f/host/assistant/issues/api.mjs#L36-L50)

决策保存与向会话转交独立。

<details>
<summary>查看原文（15行）</summary>

```text
async function hand(hook, ...args) {
  try { return await hook?.(...args); } catch (error) { console.warn(`[dudu] An issue hook failed: ${error.message}`); return undefined; }
}

// The owner's answer to what an agent asked: it goes into the log as a decision and clears the question (the page's Needs you mark
// goes with it). `onReply(issue, text)` is the plugin's hand-over of the answer to the agent's session, when there is one.
async function reply(issues, { id, text, ...rest }, scope) {
  const { onReply } = scope;
  const logged = issues.log(id, { kind: 'decision', text, ...meta(rest, scope) });
  if (logged.outcome !== 'success') return logged;
  const cleared = issues.update(id, { ask: '' }, meta(rest, scope));
  const issue = cleared.issue ?? logged.issue;
  await hand(onReply, issue, text);
  return { outcome: 'success', issue, entry: logged.entry };
}
```

</details>

**依据 4 · 源码核查**：[host/assistant/home/agent-sessions.mjs:304-320](https://github.com/weiwenhao/dudu/blob/baf13f97bcc1dded726018e684702df27034bf5f/host/assistant/home/agent-sessions.mjs#L304-L320)

待答与普通后续消息独立分支。

<details>
<summary>查看原文（17行）</summary>

```text
    if (text.length > TEXT_MAX) return clarify(`text must be at most ${TEXT_MAX} characters.`);
    const entry = entries.get(id) ?? followed(id);
    entry.touchedAt = now();
    // The question the agent waits on is answered with these words; nothing else is sent.
    const waiter = entry.waiters[0];
    if (waiter && !direct && !attachments.length) {
      waiter.resolve(text.trim());
      return { outcome: 'success', kind: 'answer', key };
    }
    // A session folded away takes no turn (DSH refuses it): it is put back first.
    let resumed;
    try { resumed = await reopen(id); } catch (error) { return failure(error); }
    const seen = entry.seen;
    try { await dsh.prompt(id, text.trim(), { steer, ...(attachments.length ? { attachments } : {}) }); } catch (error) { return failure(error); }
    if (entry.seen === seen && !entry.running) { begins(entry); entry.running = true; }
    settle(entry);
    return { outcome: 'success', kind: 'message', key, ...(resumed ? { resumed: true } : {}) };
```

</details>

**依据 5 · 源码核查**：[host/assistant/home/assign.mjs:196-209](https://github.com/weiwenhao/dudu/blob/baf13f97bcc1dded726018e684702df27034bf5f/host/assistant/home/assign.mjs#L196-L209)

转交失败可重新出现待处理。

<details>
<summary>查看原文（14行）</summary>

```text
  async function onReply(issue, text) {
    const key = issue?.session;
    if (!key) return; // nothing to hand it to: it is in the log, which is what the owner asked for
    const sent = await agentSessions.send(key, text);
    if (sent.outcome !== 'success') {
      const current = issues.get(issue.id, { logLimit: 1 }).issue;
      if (current?.session === key && !finished(current)) issues.update(issue.id, {
        ask: WORDS.notDelivered(sent.message),
      }, { actor: 'dudu' });
      return sent;
    }
    const current = issues.get(issue.id, { logLimit: 1 }).issue;
    if (current?.session === key && current.ask === issue.ask && !finished(current)) issues.update(issue.id, { ask: '' }, { actor: 'dudu' });
    if (sent.resumed) note(issue.id, WORDS.resumed, { key }); // it had been folded away in the sidebar
```

</details>

**依据 6 · 源码核查**：[host/assistant/home/assign.mjs:236-246](https://github.com/weiwenhao/dudu/blob/baf13f97bcc1dded726018e684702df27034bf5f/host/assistant/home/assign.mjs#L236-L246)

归档结果决定是否尝试释放。

<details>
<summary>查看原文（11行）</summary>

```text
  async function closeFor(issue) {
    const key = issue?.session;
    if (!key || !agentSessions.has(key)) return { outcome: 'no_op', message: 'The issue has no session to close.' };
    const result = await agentSessions.close(key);
    if (result.outcome === 'success') note(issue.id, WORDS.closed, { key });
    // Its process goes at the same moment, without waiting for deep sleep (owner, 2026-11-23). One still working was not put away, and is not let go of;
    // a next message starts it again and resumes the same conversation.
    if (result.outcome === 'success' || result.outcome === 'no_op') {
      await Promise.resolve().then(() => release(key)).catch((error) => { log.warn?.(`[dudu] The agent of a finished issue could not be let go of: ${error.message}`); });
    }
    return result;
```

</details>

**依据 7 · 源码核查**：[host/assistant/home/agent-sessions.mjs:333-352](https://github.com/weiwenhao/dudu/blob/baf13f97bcc1dded726018e684702df27034bf5f/host/assistant/home/agent-sessions.mjs#L333-L352)

取消运行与归档存在不同检查。

<details>
<summary>查看原文（20行）</summary>

```text
  async function stop(key) {
    const id = idOf(key);
    if (!id) return clarify(`"${key}" is not a DSH session key (dsh:<id>).`);
    const entry = entries.get(id);
    if (entry && !entry.running && !entry.waiters.length) return { outcome: 'no_op', message: 'The session does not run.', key };
    try { await dsh.cancel(id); } catch (error) { return failure(error); }
    return { outcome: 'success', key };
  }

  async function close(key, { stop: interrupt = false } = {}) {
    const id = idOf(key);
    if (!id) return clarify(`"${key}" is not a DSH session key (dsh:<id>).`);
    const entry = entries.get(id) ?? null;
    const busy = clarify('The session is working; closing it now would interrupt it.', 'Wait until it stops, or call again with stop: true.');
    if (entry && (entry.running || entry.waiters.length) && !interrupt) return busy;
    let folded;
    try { folded = await dsh.archive(id, { stop: interrupt }); }
    catch (error) { return error?.code === 'ACTIVE' ? busy : failure(error); }
    if (entry) entry.closed = true;
    return folded === false ? { outcome: 'no_op', message: 'The session is closed already.', key } : { outcome: 'success', key };
```

</details>

#### 缺口

- 未验证宿主异常或重启后进程与提示一致性。
  **影响**：真实业务以 DSH 会话运行状态核对是否停止。
  **进一步探讨**：在隔离环境比较保留活跃及空闲释放两种结果。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 是否值得用低风险业务任务对照原工作法？

**研究主题**：采用判断、效果与总成本、新假设与验证

#### 完整回答

先比较手工看板加固定 DSH 会话与插件联动。用无敏合成仓库给同一负责人一条只读交接任务，让代理返回一项可识别的待答。比较找回会话和下一项动作所需时间、答复实际送达率、重复会话数和关闭后宿主进程状态，再计入建环境、权限审核、模型与恢复成本。项目目录定位与权限预设由不同服务执行，部分未显式指定权限的代理可继承宽权限。只有宿主与所选代理在隔离环境已验证只读、目录边界及外联策略时才执行，保持附件、手机和连接器停用，不使用真实库。无法确认条件时仍用原看板。

#### 证据与依据

**依据 1 · 源码核查**：[host/assistant/home/dsh-sessions.mjs:291-301](https://github.com/weiwenhao/dudu/blob/baf13f97bcc1dded726018e684702df27034bf5f/host/assistant/home/dsh-sessions.mjs#L291-L301)

权限判断最终由宿主的预设服务执行。

<details>
<summary>查看原文（11行）</summary>

```text
    async setAccess(sessionId, mode) {
      let agent = service('agents').get(sessionId);
      if (!agent && service('sessionController').resolveAgent) {
        const found = await service('sessionController').resolveAgent(sessionId);
        if (found?.error) throw found.error;
        agent = found?.agent ?? found;
      }
      if (!agent) throw new Error('The session is not running in this DSH.');
      if (agent.status === 'running') throw new Error('Wait until the current turn stops before changing its access.');
      service('permissionPresets').set(agent.session, mode); // throws for a preset this DSH does not have: the session then does not start
    },
```

</details>

**依据 2 · 源码核查**：[host/assistant/home/assign.mjs:249-263](https://github.com/weiwenhao/dudu/blob/baf13f97bcc1dded726018e684702df27034bf5f/host/assistant/home/assign.mjs#L249-L263)

重启可重新关联有记录的未结议题，不直接重新启动工作。

<details>
<summary>查看原文（15行）</summary>

```text
  // Reconcile open issues with DSH and indexed native session facts without sending work.
  async function restore() {
    let followed = 0;
    for (const tab of ['active', 'backlog']) {
      let cursor;
      do {
        const page = issues.list({ tab, limit: 200, ...(cursor ? { cursor } : {}) });
        if (page.outcome !== 'success') break;
        for (const issue of page.items) {
          if (!AGENTS[issue.agent]) continue;
          // The initial index poll can reveal newer facts after this issue was already adopted.
          if (await adopt(issue, { reconcile: true })) followed++;
        }
        cursor = page.nextCursor;
      } while (cursor);
```

</details>

**依据 3 · 源码核查**：[host/dudu-plugin/index.mjs:680-706](https://github.com/weiwenhao/dudu/blob/baf13f97bcc1dded726018e684702df27034bf5f/host/dudu-plugin/index.mjs#L680-L706)

卸载对订阅、处理器及关联资源分别清理。

<details>
<summary>查看原文（27行）</summary>

```text
    stopAttention();
    stopIssueChanges?.();
    delete assignment.sessionHistoryAppended;
    delete assignment.acknowledgeRead;
    delete assignment.markSessionUnread;
    delete assignment.warmSessionActivity;
    await sessionActivity.close();
    await readLog.flush();
    await folding.close();
    await deepSleep.close();
    for (const stop of questionStops) stop();
    stopSnapshots();
    disposeSnapshots();
    delete assignment.sessionActivity;
    disposeTakeover();
    delete assignment.takeOverSession;
    await takeover.close();
    await startup;
    await titles.close();
    await snapshots.dispose();
    await inbox.close();
    delete assignment.snapshots;
    delete assignment.loadIssueSession;
    for (const hook of ['sessions', 'sessionState', 'sessionHandledAt', 'sessionTurnActive', 'onAssign', 'onReply', 'forward', 'onResume', 'start', 'closeFor', 'restore', 'deleteSessions', 'rebindSession']) delete assignment[hook];
    await hooks.dispose();
    agentSessions.dispose();
    await dsh.close();
```

</details>

#### 缺口

- 未量化节省时间及模型费用，也未证明宿主权限或外联规则在各代理中一致。
  **影响**：只观察，无权限隔离证据时不启动试用。
  **进一步探讨**：先用无敏孤立样本验证，再独立记录人工与模型成本。

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)
