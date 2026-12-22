# DSH Bots

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)

源码版本：[4347795](https://github.com/kadaliao/dsh-bots/tree/4347795674d70aa0e71d0dee8aaaf31cd535d382)

<!-- BEGIN META -->
[![GitHub ★ 112](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=112&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/kadaliao/dsh-bots) [![npm 30d 11,276](https://img.shields.io/static/v1?label=npm+30d&message=11%2C276&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@kadaliao/dsh-bots) [![最新发布 2026-12-22](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-22&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@kadaliao/dsh-bots)
<!-- END META -->

> **功能**：在 DSH 创建机器人团队，以工单分派任务、传回报告，并管理记忆、定时任务与用量。

> **亮点**：持久任务身份把负责人、排队和回报关联起来，可区分代理空闲与工作结束。[Q01](#research-q01) [Q02](#research-q02)

> **主要限制**：回报可能只被保存而未送达，共享目录和记忆也不适合当作隔离机制。[Q02](#research-q02) [Q03](#research-q03)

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
  - [Q01 · 调度员把任务交出去后，发起人能核对哪些信息？](#detail-section-11)
  - [Q02 · 工单有回报就说明发起人收到了吗？](#detail-section-12)
  - [Q03 · 多个角色的会话是否隔离了资源和记忆？](#detail-section-13)
  - [Q04 · 何时值得把串行任务交给多个机器人？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：需要拆分资料整理任务的人可以按机器人分派并核对回报。[Q01](#research-q01)

手动开会话可控制上下文，但需自行维护任务与结果对应关系。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 工单 | 指定负责人和来源 | 需会话控制器 |
| 回报 | 回传状态和文件 | 迟到可能不通知 |
| 记忆和调度 | 维护团队笔记和定时任务 | 依赖模型与宿主服务 |
| 用量 | 按任务汇总 | 可能有缺项 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| 工具和会话控制器 | 派单必需 | 提交任务 | 无法启动 |
| 模型服务 | 执行需要 | 生成结果和记忆 | 无法产出 |
| 调度服务 | 定时需要 | 建立计划 | 明确拒绝 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 准备 | 用户建立隔离测试角色 | 无外部渠道 |
| 分派 | 调度员交付两份材料 | 核对负责人和编号 |
| 验收 | 用户回查报告与文件 | 收到且内容正确 |
| 退出 | 用户停止未结任务 | 复核计划和共享笔记 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次 | 模型与存储开销待测 | 配置角色与范围 | 共享目录需核对 |
| 持续 | 多会话和记忆调用费用未知 | 验收每份报告 | 用量可能缺失 |
| 恢复 | 重复调用待测 | 核对迟到回报 | 需人工确认 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 派单 | 有工单和独立会话 | 交付准确性 |
| 提醒 | 识别条件性停滞 | 是否有效催回 |

> **思考**：回报可能只被保存而未送达，共享目录和记忆也不适合当作隔离机制。[Q02](#research-q02) [Q03](#research-q03)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：持久任务身份把负责人、排队和回报关联起来，可区分代理空闲与工作结束。[Q01](#research-q01) [Q02](#research-q02)

任务状态独立于代理运行状态，停滞探测依赖后台工作清单，通知仍需单独确认。[Q02](#research-q02)

<a id="detail-section-5"></a>

### 1.4 主要限制

回报可能只被保存而未送达，共享目录和记忆也不适合当作隔离机制。[Q02](#research-q02) [Q03](#research-q03)

<a id="detail-section-6"></a>

### 1.5 使用建议

仅用公开材料和无生产权限的两个测试角色试用。出现报告错位就停止派单，清点未结任务和共享笔记后回单会话。[Q04](#research-q04)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

核查宿主派单、网页入口、任务回报、调度、记忆与用量。未运行插件或连接外部渠道。 增加接收确认或可减少漏交，若重复开销超过收益就放弃。[Q04](#research-q04)

- 已检查：作者 README、包清单、源码路径 package.json、cordis.patch.yml、client.js、index.js、lib/tickets.mjs、lib/watchdog.mjs、lib/usage.mjs 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：核查宿主派单、网页入口、任务回报、调度、记忆与用量。未运行插件或连接外部渠道。
- 下一步：对照任务编号、会话记录、附件和接收确认。

**分析版本**

- **仓库**：[kadaliao/dsh-bots](https://github.com/kadaliao/dsh-bots)
- **版本号**：0.30.0（[固定提交 4347795](https://github.com/kadaliao/dsh-bots/tree/4347795674d70aa0e71d0dee8aaaf31cd535d382)）
- **版本日期**：2026-12-22（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

增加接收确认或可减少漏交，若重复开销超过收益就放弃。[Q04](#research-q04)

对照任务编号、会话记录、附件和接收确认。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 17 | 6547 | — | — | 125407 |
| .js | source | 2 | 24068 | 21398 | 2302 | — |
| .mjs | source | 49 | 19223 | 14712 | 3592 | — |
| .mjs | test | 36 | 25057 | 21889 | 2218 | — |

</details>

**活跃度**

[![Issue 未关闭 2](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=2&color=737b86&logo=github)](https://github.com/kadaliao/dsh-bots/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 21](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=21&color=737b86&logo=github)](https://github.com/kadaliao/dsh-bots/issues?q=is%3Aissue+created%3A2026-11-22T03%3A19%3A54.695Z..2026-12-22T03%3A19%3A54.695Z) [![近30天关闭 19](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=19&color=737b86&logo=github)](https://github.com/kadaliao/dsh-bots/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-22T03%3A19%3A54.695Z..2026-12-22T03%3A19%3A54.695Z)



统计日期：2026-12-22。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：调度机器人如何确认分派、回报与真实完成？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 调度员把任务交出去后，发起人能核对哪些信息？

**研究主题**：场景与需求、功能与机制、贡献与相对优势

#### 完整回答

需要多人分工式整理材料的 DSH 用户，手动做法是开多个会话，复制任务并追索反馈。这里网页挂载团队面板，宿主注册传话工具。符合派单条件时创建工单，记录负责人、发起会话、父任务、附件和项目，再尝试取得并发名额。获得名额后按工单标识查找或创建独立会话，重新核查未结束才发送任务。启动失败会释放名额并记录失败。相较群聊转述，明确的任务身份使用户可区分排队、已启动和已有回报；仍要核对附件内容。

#### 证据与依据

**依据 1 · 源码核查**：[package.json:5-18](https://github.com/kadaliao/dsh-bots/blob/4347795674d70aa0e71d0dee8aaaf31cd535d382/package.json#L5-L18)

角色描述和双端文件

<details>
<summary>查看原文（14行）</summary>

```text
  "description": "Grok-style bots for DeepSeek Harness: create bots with their own avatar, persona, model, skills, scheduled tasks and memory, connected to apps the team adds once; they message each other, a dispatcher bot hands out the work through each team's lead, a board shows every request as a card filed under projects (with their own memory), and a usage view counts tokens by bot, task and day.",
  "exports": {
    ".": "./index.js",
    "./client": "./client.js",
    "./locale/*.json": "./locale/*.json",
    "./icon": "./icon.svg"
  },
  "files": [
    "index.js",
    "client.js",
    "lib/*.mjs",
    "lib/channels/*.mjs",
    "logos/*.png",
    "cordis.patch.yml",
```

</details>

**依据 2 · 源码核查**：[cordis.patch.yml:1-9](https://github.com/kadaliao/dsh-bots/blob/4347795674d70aa0e71d0dee8aaaf31cd535d382/cordis.patch.yml#L1-L9)

插件挂载与目录配置

```text
- insert:
    - id: bots
      name: '@kadaliao/dsh-bots'
      config:
        enabled: true
        # Shared workspace. Defaults to ~/.dsh/bots/workspace.
        workdir: ''
        # Existing folders by bot handle, e.g. { forge: /projects/forge }.
        workdirs: {}
```

**依据 3 · 源码核查**：[client.js:15678-15685](https://github.com/kadaliao/dsh-bots/blob/4347795674d70aa0e71d0dee8aaaf31cd535d382/client.js#L15678-L15685)

侧栏和会话入口

```text
        ctx.slots.inject('tool.call.toolview', () => ctx.slots.register({ name: 'tool.call.toolview', key: 'bot_list', locale: NS }, withT(BotListView)));
        ctx.slots.inject('tool.call.toolview', () => ctx.slots.register({ name: 'tool.call.toolview', key: 'bot_schedule', locale: NS }, withT(ScheduleView)));
        // The panel: an icon in the sidebar's panel row, and the main panel it opens.
        ctx.slots.inject('sidebar.panellist', () => ctx.slots.register({ name: 'sidebar.panellist', id: PANEL_ID, order: 31, label: () => tr('title') }, updates.marks(BotsGlyph)));
        ctx.slots.inject('main', () => ctx.slots.register({ name: 'main', key: PANEL_ID, locale: NS }, updates.opens(withT(BotsPanel))));
        // Which bot a conversation belongs to.
        ctx.slots.inject('conversation.session.header.utilities', () =>
          ctx.slots.register({ name: 'conversation.session.header.utilities', id: 'bots', key: 'bots', order: 40, locale: NS }, withT(SessionBadge)),
```

**依据 4 · 源码核查**：[index.js:6055-6060](https://github.com/kadaliao/dsh-bots/blob/4347795674d70aa0e71d0dee8aaaf31cd535d382/index.js#L6055-L6060)

工具注册与释放

```text
  ctx.effect(() => {
    const disposers = tools.map((t) => ctx.tools.register(t));
    return () => {
      for (const d of disposers) if (typeof d === 'function') d();
    };
  }, 'bots: tools');
```

**依据 5 · 源码核查**：[index.js:5682-5688](https://github.com/kadaliao/dsh-bots/blob/4347795674d70aa0e71d0dee8aaaf31cd535d382/index.js#L5682-L5688)

传话分支创建工单

```text
          const t = await openTicket(sender, named, args.text, sessionId, { title: args.title, thread: chosen, relay, projectId: projectArg?.id ?? '', onCreate, images: ownImages, files: ownFiles });
          if (need) need = needs.get(need.id) ?? need;
          const stage = stageOf(t);
          const who = named.id === sender.id ? 'yourself' : `@${named.handle}`;
          const answer = reportsGoDirect(t)
            ? `${named.id === sender.id ? 'You answer' : `@${named.handle} answers`} the person in ${isPanelThread(t.origin?.threadKey) ? (panelTopicOf(t.origin.threadKey) ? 'the thread' : 'the panel chat') : 'the chat'} it came from, and you get a note; do not wait for it or repeat it — tell the person in one line who is on it and end your turn.`
            : 'Its report will arrive here by itself; never wait or poll for it — go on with other work or end your turn.';
```

**依据 6 · 源码核查**：[index.js:3257-3275](https://github.com/kadaliao/dsh-bots/blob/4347795674d70aa0e71d0dee8aaaf31cd535d382/index.js#L3257-L3275)

派单条件和来源字段

<details>
<summary>查看原文（19行）</summary>

```text
    // Nor does it take tasks from its teammates (0.10.1): their messages go into its conversation (bot_send_message).
    if (isRouter(target)) throw new Error(`@${target.handle} is the dispatcher and takes no tasks; message it without a task, or give the work to the teammate who does it`);
    if (!service(ctx, 'sessionController')) throw new Error('tasks need the Web profile (no session controller here)');
    const parent = ticketOf(senderSessionId);
    const { origin, thread } = originOfTurn(senderSessionId, chosen);
    if (!admitPair(sender.id, target.id)) throw pairRefusal(sender, target);
    const t = tickets.create({
      title,
      text: body,
      botId: target.id,
      requester: { kind: 'session', sessionId: senderSessionId, botId: sender.id, ...(parent ? { ticketId: parent.id } : {}) },
      origin,
      threads: thread ? [thread] : [],
      relay,
      projectId: parent?.projectId || projectId,
      images: refs.map((r) => r.attachmentId),
      files,
    });
    store.log({ from: sender.id, to: target.id, text: body, kind: 'dm', ticket: t.id, ...topicFieldsOf(t), ...imageIdsOf(refs), ...filesOf(files) });
```

</details>

**依据 7 · 源码核查**：[index.js:3073-3081](https://github.com/kadaliao/dsh-bots/blob/4347795674d70aa0e71d0dee8aaaf31cd535d382/index.js#L3073-L3081)

容量决定启动

```text
          const human = waiting.some((m) => m.human);
          if (full && !human) continue;
          if (!slots.acquire(t.id, { human })) {
            if (!human) full = true;
            continue;
          }
          if (t.startedAt) await deliverParked(t);
          else await launch(t);
        }
```

**依据 8 · 源码核查**：[index.js:2926-2949](https://github.com/kadaliao/dsh-bots/blob/4347795674d70aa0e71d0dee8aaaf31cd535d382/index.js#L2926-L2949)

恢复或创建独立会话

<details>
<summary>查看原文（24行）</summary>

```text
  async function ticketAgent(t, info = {}) {
    const controller = service(ctx, 'sessionController');
    if (!controller) throw new Error('tasks need the Web profile (no session controller here)');
    const bot = store.get(t.botId);
    if (!bot) throw new Error('the bot of this task was removed');
    const wanted = t.sessionId ?? sessionIdOf(t.id);
    const archived = service(ctx, 'workspaceRegistry')?.archivedSessionIds ?? [];
    // Also when nothing is stored yet: a crash may have come between making the Session and recording it.
    if (!archived.includes(wanted)) {
      const found = await controller.resolveAgent(wanted).catch((error) => ({ error }));
      if (found && !('error' in found) && found.agent) {
        reconcile(found.agent);
        return found.agent;
      }
    }
    const place = await ticketPlace(t, bot);
    // The Agent's creation already finds the ticket by the `ticket-<id>` name and installs the bot.
    const created = await controller.create({ sessionId: wanted, ...place });
    info.created = true;
    const id = created?.sessionId ?? wanted;
    if (id !== wanted) {
      otherTicketSessions.add(id);
      tickets.patch(t.id, { sessionId: id });
    }
```

</details>

**依据 9 · 源码核查**：[index.js:2985-3006](https://github.com/kadaliao/dsh-bots/blob/4347795674d70aa0e71d0dee8aaaf31cd535d382/index.js#L2985-L3006)

实际发送与失败释放

<details>
<summary>查看原文（22行）</summary>

```text
  async function launch(t) {
    try {
      const agent = await ticketAgent(t);
      const now = tickets.get(t.id);
      if (!now || now.ended || now.startedAt) {
        // Its Session stays known to it, so upkeep archives it with the ticket.
        if (now && !now.startedAt && !now.sessionId) tickets.patch(now.id, { sessionId: agent.session.id });
        if (!now?.startedAt) slots.release(t.id);
        return false;
      }
      const started = tickets.start(t.id, { sessionId: agent.session.id });
      await sendTo(agent, { content: [{ type: 'text', text: assignmentText(started, cardCtx()) }, ...fileBlocks(started.files), ...ticketImageBlocks(started)], source: sourceFrom(started.requester), mode: 'steer', key: `assign:${t.id}` });
      return true;
    } catch (error) {
      const reason = String(error?.message ?? error);
      ctx.logger?.warn?.(`bots: task ${t.id} for ${handleOf(t.botId)} did not start: ${reason}`);
      slots.release(t.id);
      // Stopped while it was starting: it stays as the person left it.
      if (tickets.get(t.id)?.ended) return false;
      const failed = tickets.end(t.id, { by: 'system', outcome: 'failed', error: `did not start: ${reason}` });
      if (failed && !quietFailures.has(t.id)) void notifyRequester(failed, `[Failed] Task ${t.id} (${handleOf(t.botId)}: ${t.title}) could not start: ${reason}`, { key: `failed:${t.id}:${failed.ended.at}` });
      return false;
```

</details>

#### 缺口

- 未在真实宿主核实并发次序。
  **影响**：不能保证所有工单都已开始。
  **进一步探讨**：让两个测试角色分别处理可独立核对的无敏感材料，按编号对照。

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 工单有回报就说明发起人收到了吗？

**研究主题**：工程质量与复用、缺陷与关键质疑

#### 完整回答

工单先保存报告，再判断是否仍需通知。已结束任务的迟到回报，或父任务已经关闭的子任务回报，可能只留下记录。通知发起人需要找到原代理并发送，异常只记录警告并返回失败。状态机另看未答问题、停滞和排队。检查器仅对工作中、代理空闲且无后台工作的任务先询问，继续无回应再标停滞并释放容量，不能判断内容是否合格。对自动化交接，必须分开记录提交报告、对方收到和实际验收。

#### 证据与依据

**依据 1 · 源码核查**：[lib/tickets.mjs:126-138](https://github.com/kadaliao/dsh-bots/blob/4347795674d70aa0e71d0dee8aaaf31cd535d382/lib/tickets.mjs#L126-L138)

工单状态顺序

<details>
<summary>查看原文（13行）</summary>

```text
export function stageOf(ticket, _at) {
  const t = ticket ?? {};
  const open = !t.ended;
  const last = Array.isArray(t.reports) ? t.reports.at(-1) : undefined;
  const unanswered = (r) => Math.max(time(t.lastHumanAt), time(t.lastRequesterAt)) <= time(r.at);
  if (t.ended?.outcome === 'failed' || (open && last?.status === 'blocked' && unanswered(last))) return 'failed';
  if (open && last?.status === 'question' && unanswered(last)) return 'question';
  if (open && t.stalledAt) return 'stalled';
  if (open && (!t.startedAt || parkedOf(t).length > 0)) return 'queued';
  if (open) return 'working';
  if (t.ended.outcome === 'done') return 'done';
  return 'stopped';
}
```

</details>

**依据 2 · 源码核查**：[index.js:3305-3326](https://github.com/kadaliao/dsh-bots/blob/4347795674d70aa0e71d0dee8aaaf31cd535d382/index.js#L3305-L3326)

先存报告再按来源路由

<details>
<summary>查看原文（22行）</summary>

```text
    const next = tickets.addReport(t.id, { status, text: body, files }, { keepOpen: waits });
    const index = next.reports.length - 1;
    const report = next.reports[index];
    let relayed = false;
    // An ended task's late words, or a sub-task's report to a task that has ended since, wake no one:
    // they are kept on the task (its reports) and the panel shows them.
    const parent = next.requester?.ticketId ? tickets.get(next.requester.ticketId) : undefined;
    const unread = !wasOpen ? 'ended' : next.requester?.ticketId && (!parent || parent.ended) ? 'parent' : '';
    // Bots 0.9: the person reads it as it is, where the task came from; whoever asked is told without waking.
    const shown = status !== 'progress' && !unread && reportsGoDirect(next) ? showReport(next, report) : null;
    if (shown) {
      relayed = true;
      if (next.requester?.kind === 'session') {
        await notifyRequester(next, shownNoticeText(next, report, { ...cardCtx(), where: shown.where }), { mode: 'inject', key: `shown:${next.id}:${index}:${report.at}` });
      }
    } else if (status !== 'progress' && !unread) {
      store.log({ from: next.botId, to: next.requester?.botId ?? 'user', text: body, kind: 'dm', ticket: next.id, status, ...topicFieldsOf(next), ...deliveredField(report.files) });
      // A ticket the user asked for has no Session to tell: the panel shows it (attention).
      if (next.requester?.kind === 'session') {
        // The requester's turn takes this ticket's origin Thread as an input when the relay arrives in it
        // (its `user/message`, see RELAY_KINDS below), not here: a turn ending in between would lose it.
        relayed = await notifyRequester(next, reportRelayText(next, report, cardCtx()), { key: `report:${next.id}:${index}:${report.at}` });
```

</details>

**依据 3 · 源码核查**：[index.js:3115-3124](https://github.com/kadaliao/dsh-bots/blob/4347795674d70aa0e71d0dee8aaaf31cd535d382/index.js#L3115-L3124)

原会话缺失或发送失败

<details>
<summary>查看原文（10行）</summary>

```text
  async function notifyRequester(t, text, { key, mode = 'steer' } = {}) {
    try {
      const agent = await requesterAgent(t);
      if (!agent) return false;
      await sendTo(agent, { content: [{ type: 'text', text }], source: { kind: 'agent-message', form: 'relay', ...(t.sessionId ? { senderSessionId: t.sessionId } : {}) }, mode, key });
      return true;
    } catch (error) {
      ctx.logger?.warn?.(`bots: a notice about task ${t.id} did not reach its requester: ${error?.message ?? error}`);
      return false;
    }
```

</details>

**依据 4 · 源码核查**：[lib/watchdog.mjs:150-168](https://github.com/kadaliao/dsh-bots/blob/4347795674d70aa0e71d0dee8aaaf31cd535d382/lib/watchdog.mjs#L150-L168)

询问与停滞判据

<details>
<summary>查看原文（19行）</summary>

```text
export function checkTickets(items, rules = {}, now = Date.now()) {
  const stallMs = Math.max(1, Number(rules.stallMinutes) || STALL_MINUTES) * 60_000;
  const actions = [];
  for (const item of items ?? []) {
    const t = item?.ticket;
    if (!t?.id || item.stage !== 'working' || t.ended || t.archivedAt) continue;
    if (item.agentStatus !== 'idle' || Number(item.backgroundJobs ?? 0) > 0) continue;
    const reportAt = lastReportAt(t);
    const humanAt = latest(t.lastHumanAt, t.lastRequesterAt);
    const nudgedAt = toMs(t.nudgedAt);
    const answered = Number.isFinite(nudgedAt) && (reportAt > nudgedAt || humanAt > nudgedAt);
    if (Number.isFinite(nudgedAt) && !answered) {
      if (now - nudgedAt >= stallMs) actions.push({ kind: 'stall', ticketId: t.id, quietMinutes: Math.floor((now - nudgedAt) / 60_000) });
      continue;
    }
    const last = latest(t.lastEventAt, reportAt, humanAt, t.startedAt, t.createdAt);
    if (Number.isFinite(last) && now - last >= stallMs) actions.push({ kind: 'nudge', ticketId: t.id, quietMinutes: Math.floor((now - last) / 60_000) });
  }
  return actions;
```

</details>

**依据 5 · 源码核查**：[index.js:3489-3507](https://github.com/kadaliao/dsh-bots/blob/4347795674d70aa0e71d0dee8aaaf31cd535d382/index.js#L3489-L3507)

计入子任务和后台工作后执行提醒

<details>
<summary>查看原文（19行）</summary>

```text
      // A sub-task still working (or waiting for a slot) is this ticket's background work too: it waits for its report.
      items.push({ ticket: t, stage, agentStatus: status, backgroundJobs: status === 'idle' ? childrenAtWork(t) + (t.sessionId ? await backgroundOf(t.sessionId) : 0) : 0 });
    }
    for (const action of checkTickets(items, { stallMinutes }, now)) {
      const t = tickets.get(action.ticketId);
      if (!t || t.ended) continue;
      try {
        if (action.kind === 'nudge') {
          tickets.patch(t.id, { nudgedAt: now });
          await toTicket(t, { content: [{ type: 'text', text: nudgeText(t) }], source: sourceFrom(t.requester), key: `nudge:${t.id}:${now}` });
        } else {
          const stalled = tickets.patch(t.id, { stalledAt: now });
          store.log({ from: t.botId, to: t.requester?.botId ?? 'user', text: `Task ${t.id} stalled: no report after a status check.`, kind: 'dm', ticket: t.id, status: 'stalled', ...topicFieldsOf(t) });
          if (slots.release(t.id)) void pump();
          // A ticket the user asked for has no Session to tell: the panel shows it (attention).
          if (stalled.requester?.kind === 'session') await notifyRequester(stalled, stalledNoticeText(stalled, cardCtx()), { key: `stalled:${t.id}:${now}` });
        }
      } catch (error) {
        ctx.logger?.warn?.(`bots: watchdog on task ${t.id}: ${error?.message ?? error}`);
```

</details>

#### 缺口

- 未验证迟到消息、重启或人类已读。
  **影响**：不能把完成状态等同验收。
  **进一步探讨**：模拟先关闭父任务再收到报告，对照面板与发起会话。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 多个角色的会话是否隔离了资源和记忆？

**研究主题**：依赖、兼容与流程、工程质量与复用、效果与总成本

#### 完整回答

独立会话提供组织边界，配置仍可共享工作目录。工具限制依赖宿主范围与保护接口，出现异常会记录警告。应用可按角色挂载 MCP 客户端，配置不足可能跳过。定时任务依赖宿主调度服务，以机器人会话为目标。任务后的反思可另调模型并写入个人和团队记忆。用量账按工单汇总已有调用，缺用量时入口直接返回，无法定价的记录另列。维护者需检查共享内容、定时任务与模型账目，不能以面板合计替代供应商记录。

#### 证据与依据

**依据 1 · 源码核查**：[cordis.patch.yml:6-9](https://github.com/kadaliao/dsh-bots/blob/4347795674d70aa0e71d0dee8aaaf31cd535d382/cordis.patch.yml#L6-L9)

默认共享工作区

```text
        # Shared workspace. Defaults to ~/.dsh/bots/workspace.
        workdir: ''
        # Existing folders by bot handle, e.g. { forge: /projects/forge }.
        workdirs: {}
```

**依据 2 · 源码核查**：[index.js:646-660](https://github.com/kadaliao/dsh-bots/blob/4347795674d70aa0e71d0dee8aaaf31cd535d382/index.js#L646-L660)

应用接线与错误

<details>
<summary>查看原文（15行）</summary>

```text
    const apps = appsOf(bot).filter((a) => !isChannel(a));
    const appNames = [];
    let artifacts = false;
    if (apps.length > 0 && mcpClient && typeof actx.plugin === 'function') {
      for (const app of apps) {
        try {
          const fiber = actx.plugin(mcpClient, mcpConfigOf(app, bot));
          appNames.push(app.serverName);
          if (app.template === 'open-agent-artifacts') artifacts = true;
          disposers.push(() => fiber?.dispose?.());
          Promise.resolve(fiber).catch((error) => ctx.logger?.warn?.(`bots: app ${app.serverName} for @${bot.handle}: ${error?.message ?? error}`));
        } catch (error) {
          // An app missing a required key stays off for this run; the panel says what it needs.
          ctx.logger?.warn?.(`bots: app ${app.serverName} for @${bot.handle}: ${error?.message ?? error}`);
        }
```

</details>

**依据 3 · 源码核查**：[index.js:694-714](https://github.com/kadaliao/dsh-bots/blob/4347795674d70aa0e71d0dee8aaaf31cd535d382/index.js#L694-L714)

作用域和保护依赖

<details>
<summary>查看原文（21行）</summary>

```text
    // A router home is also denied the tools that do the work, except those the user gave back; a team's dispatcher starts no sub-agents.
    const allowed = new Set(bot.tools.routerAllow ?? []);
    const wanted = [...new Set([...bot.tools.deny, ...(router ? ROUTER_DENY.filter((n) => !allowed.has(n)) : []), ...(noSubagents(bot) ? SUBAGENT_TOOLS : [])])];
    if (wanted.length > 0) {
      const tools = service(actx, 'tools');
      try {
        const known = restrictableOf(scopeOf(actx)) ?? new Set(seenDefinitions().map((d) => d.name));
        const deny = wanted.filter((n) => known.has(n) && n !== 'run_code');
        if (deny.length > 0 && tools?.restrict) disposers.push(tools.restrict({ deny }));
      } catch (error) {
        ctx.logger?.warn?.(`bots: tool access for @${bot.handle}: ${error?.message ?? error}`);
      }
    }
    if (router) {
      // Even with `bash` given back, a router may not sleep or wait long: reports arrive by themselves.
      const tools = service(actx, 'tools');
      try {
        if (typeof tools?.guard === 'function') disposers.push(tools.guard((execution) => noWaitReason(execution)));
      } catch (error) {
        ctx.logger?.warn?.(`bots: dispatcher guard for @${bot.handle}: ${error?.message ?? error}`);
      }
```

</details>

**依据 4 · 源码核查**：[index.js:4686-4690](https://github.com/kadaliao/dsh-bots/blob/4347795674d70aa0e71d0dee8aaaf31cd535d382/index.js#L4686-L4690)

调度服务缺失会拒绝

```text
  const schedule = () => {
    const s = service(ctx, 'schedule');
    if (!s) throw new Error('scheduled tasks are unavailable in this Harness');
    return s;
  };
```

**依据 5 · 源码核查**：[index.js:4716-4729](https://github.com/kadaliao/dsh-bots/blob/4347795674d70aa0e71d0dee8aaaf31cd535d382/index.js#L4716-L4729)

绑定机器人会话

<details>
<summary>查看原文（14行）</summary>

```text
  async function scheduleSave(bot, { id, title, prompt, timing }, actor) {
    const t = String(title ?? '').trim().slice(0, 120);
    const p = String(prompt ?? '').trim();
    if (id) {
      const patch = {};
      if (t) patch.title = t;
      if (p) patch.prompt = p;
      if (timing) patch.timing = timing;
      return entryView(checkEntry(await schedule().edit({ id, action: 'update', patch }, actor)));
    }
    if (!t || !p || !timing) throw new Error('a new task needs a title, a prompt and a timing');
    const sessionId = await ensureSession(bot);
    return entryView(await schedule().create({ title: t, prompt: p, timing, target: { kind: 'session', sessionId } }, actor));
  }
```

</details>

**依据 6 · 源码核查**：[index.js:1165-1181](https://github.com/kadaliao/dsh-bots/blob/4347795674d70aa0e71d0dee8aaaf31cd535d382/index.js#L1165-L1181)

反思调用和记忆编辑

<details>
<summary>查看原文（17行）</summary>

```text
    if (sel) {
      try {
        // A task of a project may note what concerns that project (Bots 0.16).
        const ticket = task.ticket ? tickets.get(task.ticket) : undefined;
        const proj = ticket?.projectId ? projects.get(ticket.projectId) : undefined;
        const today = memory.dayOf(Date.now(), tzMinutes());
        const squad = sameSquad() ? { id: task.squad, name: teamNamesNow()[task.squad], notes: memory.notes(squadScope(task.squad)) } : undefined;
        const p = reflectionPrompt({ bot, notes: memory.notes(bot.id), team: memory.notes('team'), squad, transcript, trigger: triggerWords(task), language: userLanguage([transcript]), today, ...(proj ? { project: { key: proj.key, name: proj.name, notes: memory.notes(proj.id) } } : {}) });
        const r = await complete(sel, p.system, p.user, { purpose: 'bots-memory', sessionId: task.s });
        ledger.record(usageRow({ botId: bot.id, sessionId: task.s, taskId: task.id, ticketId: task.ticket, kind: 'memory', provider: sel.provider, model: sel.model, usage: r.usage }));
        const parsed = parseJsonReply(r.text) ?? {};
        summary = String(parsed.summary ?? '').trim();
        if (Array.isArray(parsed.notes) && parsed.notes.length) memory.edit(bot.id, parsed.notes, { source: 'auto' });
        if (Array.isArray(parsed.team) && parsed.team.length) memory.edit('team', parsed.team, { source: 'auto' });
        if (squad && sameSquad() && Array.isArray(parsed.squad) && parsed.squad.length) {
          memory.edit(squadScope(squad.id), parsed.squad, { source: 'auto' });
          staleSquadMemory(squad.id, task.s);
```

</details>

**依据 7 · 源码核查**：[index.js:1052-1057](https://github.com/kadaliao/dsh-bots/blob/4347795674d70aa0e71d0dee8aaaf31cd535d382/index.js#L1052-L1057)

用量缺失处理

```text
  function recordUsage(bot, sessionId, { at, kind, provider, model, usage }) {
    if (!usage) return;
    const task = openTasks.get(sessionId);
    const ticketId = ticketOf(sessionId)?.id;
    ledger.record(usageRow({ at, botId: bot.id, sessionId, taskId: kind === 'chat' || kind === 'compaction' ? task?.id : undefined, ticketId, kind, provider, model, usage }));
    if (kind === 'chat' && !ticketId && !discussions.bySession(sessionId)) topics.noteCall(bot.id, sessionId, promptTokens(usage));
```

**依据 8 · 源码核查**：[lib/usage.mjs:289-305](https://github.com/kadaliao/dsh-bots/blob/4347795674d70aa0e71d0dee8aaaf31cd535d382/lib/usage.mjs#L289-L305)

按工单计算且保留未定价信息

<details>
<summary>查看原文（17行）</summary>

```text
export function ticketUsage(data, ticketId, price) {
  const calls = data.calls.filter((r) => r.tk === ticketId);
  const total = blank();
  const byRun = new Map();
  for (const r of calls) {
    const cost = costOf(price(r.m), r);
    add(total, r, cost);
    if (r.k) add(byRun.get(r.k) ?? byRun.set(r.k, blank()).get(r.k), r, cost);
  }
  const runs = [...data.tasks.filter((t) => t.t === ticketId), ...(data.running ?? []).filter((t) => t.t === ticketId)]
    .sort((a, b) => a.start - b.start)
    .map((t) => {
      const u = byRun.get(t.id) ?? blank();
      return { id: t.id, trigger: t.trigger, title: t.title, start: t.start, end: t.end ?? null, status: t.status ?? (t.end ? 'done' : 'running'), tokens: u.tokens, calls: u.calls, cost: round(u.cost) };
    });
  return { runs, tokens: total.tokens, calls: total.calls, cost: round(total.cost), unpriced: total.unpriced };
}
```

</details>

#### 缺口

- 未验证多角色费用、隐私边界和退出后定时状态。
  **影响**：无法证明团队模式比单会话更省。
  **进一步探讨**：隔离测试目录，关闭外部应用与定时安排，逐项比对模型用量和记忆。

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 何时值得把串行任务交给多个机器人？

**研究主题**：新假设与验证、采用判断、效果与总成本

#### 完整回答

仅建议在无外部发送、没有生产权限的演练环境试用可分解、结果可独立复核的任务。可以给每份报告附原工单、来源材料与接收确认，比较人工转述、当前工单和带确认的工单。以每份被接手者正确复核的结果计算人时、模型用量和漏交率。若回报缺失没有减少、误交增加或重复上下文费用超过节省，就回到单会话。停用前检查未结任务、调度与共享笔记。

#### 证据与依据

**依据 1 · 源码核查**：[index.js:3309-3318](https://github.com/kadaliao/dsh-bots/blob/4347795674d70aa0e71d0dee8aaaf31cd535d382/index.js#L3309-L3318)

已结束时通知路径变化

<details>
<summary>查看原文（10行）</summary>

```text
    // An ended task's late words, or a sub-task's report to a task that has ended since, wake no one:
    // they are kept on the task (its reports) and the panel shows them.
    const parent = next.requester?.ticketId ? tickets.get(next.requester.ticketId) : undefined;
    const unread = !wasOpen ? 'ended' : next.requester?.ticketId && (!parent || parent.ended) ? 'parent' : '';
    // Bots 0.9: the person reads it as it is, where the task came from; whoever asked is told without waking.
    const shown = status !== 'progress' && !unread && reportsGoDirect(next) ? showReport(next, report) : null;
    if (shown) {
      relayed = true;
      if (next.requester?.kind === 'session') {
        await notifyRequester(next, shownNoticeText(next, report, { ...cardCtx(), where: shown.where }), { mode: 'inject', key: `shown:${next.id}:${index}:${report.at}` });
```

</details>

**依据 2 · 源码核查**：[lib/usage.mjs:289-304](https://github.com/kadaliao/dsh-bots/blob/4347795674d70aa0e71d0dee8aaaf31cd535d382/lib/usage.mjs#L289-L304)

可按票据取用量

<details>
<summary>查看原文（16行）</summary>

```text
export function ticketUsage(data, ticketId, price) {
  const calls = data.calls.filter((r) => r.tk === ticketId);
  const total = blank();
  const byRun = new Map();
  for (const r of calls) {
    const cost = costOf(price(r.m), r);
    add(total, r, cost);
    if (r.k) add(byRun.get(r.k) ?? byRun.set(r.k, blank()).get(r.k), r, cost);
  }
  const runs = [...data.tasks.filter((t) => t.t === ticketId), ...(data.running ?? []).filter((t) => t.t === ticketId)]
    .sort((a, b) => a.start - b.start)
    .map((t) => {
      const u = byRun.get(t.id) ?? blank();
      return { id: t.id, trigger: t.trigger, title: t.title, start: t.start, end: t.end ?? null, status: t.status ?? (t.end ? 'done' : 'running'), tokens: u.tokens, calls: u.calls, cost: round(u.cost) };
    });
  return { runs, tokens: total.tokens, calls: total.calls, cost: round(total.cost), unpriced: total.unpriced };
```

</details>

#### 缺口

- 没有真实交接效率数据。
  **影响**：不能承诺节时。
  **进一步探讨**：用同一份公开资料和固定验收清单对照。

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)
