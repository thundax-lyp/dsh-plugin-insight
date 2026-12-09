# dsh-deep-ptc-mode

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

源码版本：[00ec232](https://github.com/lishize20040802-rgb/dsh-deep-ptc-mode/tree/00ec2324560a5a700a3eb580af74afb1bd3d6e8f)

<!-- BEGIN META -->
[![GitHub ★ 118](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=118&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/lishize20040802-rgb/dsh-deep-ptc-mode) [![npm 30d 23,740](https://img.shields.io/static/v1?label=npm+30d&message=23%2C740&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-deep-ptc-mode) [![最新发布 2026-12-08](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-08&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-deep-ptc-mode)
<!-- END META -->

> **功能**：通过 DSH 预设和会话投影串联任务简报、互动卡片及宿主测试的许可。

> **亮点**：[Q01](#research-q01) 把确认和变更接入任务投影，同一处保留历史回执。

> **主要限制**：[Q02](#research-q02) 客户端确认卡片收到与人类作出决定需要分别验证，测试授权也需要核对宿主边界。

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
  - [Q01 · 任务简报如何把变更和验收留在原会话？](#detail-section-11)
  - [Q02 · 卡片交付、等待和人工决定如何区分？](#detail-section-12)
  - [Q03 · 隔离测试的授权边界在哪里？](#detail-section-13)
  - [Q04 · 用户怎样观察是否值得采用？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：开发者在一次持续的 DSH 开发任务中需要确认需求变化、追查验收和核对测试实例授权。

人工在会话中维护任务清单、逐项问答，并独立配置测试宿主。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

**能力**

- **Agent/Preset**：Deep PTC 会话预设
- **模型工具**：简报与卡片交互
- **用户命令**：会话卡片入口
- **界面**：会话卡片与设置
- **事件监听**：会话状态和工具调用等待

**流程与依赖**

卡片依赖宿主会话事件、投影、工具管线和客户端回执。虚拟测试依赖本地 DSH 与可用授权服务。

先在合成任务创建简报，再确认一项需求、修改一项已确认事项，最后检查卡片失联和恢复。

**效果与成本**

配置兼容宿主、复核会话投影与测试实例边界。模型增量、重试次数和失联恢复成本未测。

源码支持可回放的任务简报和等待卡片机制，是否少遗漏、是否易用和材料成本需要验证。

> **思考**：[Q02](#research-q02) 客户端确认卡片收到与人类作出决定需要分别验证，测试授权也需要核对宿主边界。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01) 把确认和变更接入任务投影，同一处保留历史回执。

版本化简报有旧版本保护，等待有清理和状态分支，测试环境有会话审批。

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q02](#research-q02) 客户端确认卡片收到与人类作出决定需要分别验证，测试授权也需要核对宿主边界。

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q04](#research-q04) 先公开样例隔离观察，失联或授权范围不明时手工确认。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

首次固定源码静态研究，执行兼容及采用未实测。

- 已检查：作者 README、包清单、源码路径 package.json、lib/index.mjs、lib/brief-state.mjs、lib/card-wait.mjs、lib/virtual-approval.mjs 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：首次独立研究，聚焦正常软件交付的简报、卡片、许可及测试生命周期。
- 下一步：核对固定 Git 工作树与引用，未运行目标插件或宿主。

**分析版本**

- **仓库**：[lishize20040802-rgb/dsh-deep-ptc-mode](https://github.com/lishize20040802-rgb/dsh-deep-ptc-mode)
- **版本号**：2.8.1（[固定提交 00ec232](https://github.com/lishize20040802-rgb/dsh-deep-ptc-mode/tree/00ec2324560a5a700a3eb580af74afb1bd3d6e8f)）
- **版本日期**：2026-12-08（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q04](#research-q04) 同一合成开发任务下，事件化简报可能减少改需求时遗漏确认，但新增交互等待也会增加成本。

核对固定 Git 工作树与引用，未运行目标插件或宿主。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 18 | 5787 | — | — | 126342 |
| .mjs | source | 143 | 17570 | 13720 | 2702 | — |
| .js | source | 26 | 12998 | 11587 | 895 | — |
| .cjs | source | 5 | 747 | 684 | 46 | — |
| .mjs | example | 4 | 38 | 31 | 4 | — |
| .mjs | test | 69 | 11838 | 10833 | 212 | — |

</details>

**活跃度**

[![Issue 未关闭 3](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=3&color=737b86&logo=github)](https://github.com/lishize20040802-rgb/dsh-deep-ptc-mode/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 51](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=51&color=737b86&logo=github)](https://github.com/lishize20040802-rgb/dsh-deep-ptc-mode/issues?q=is%3Aissue+created%3A2026-11-09T02%3A26%3A15.955Z..2026-12-09T02%3A26%3A15.955Z) [![近30天关闭 52](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=52&color=737b86&logo=github)](https://github.com/lishize20040802-rgb/dsh-deep-ptc-mode/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-09T02%3A26%3A15.955Z..2026-12-09T02%3A26%3A15.955Z)



统计日期：2026-12-09。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：判断正常交付中的需求确认、卡片交付、任务收尾及隔离测试的可验收边界。

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 任务简报如何把变更和验收留在原会话？

**研究主题**：场景与需求、功能与机制、贡献与相对优势

#### 完整回答

宿主加载会话简报、项目和问答卡片。简报按事件序号去重，筛选可接收记录并以版本推进。旧版本落后时保留当前状态，变更提议和处理结果对同一个历史节点归档，完成时产生回执。开发者能静态追查提议、修改和完成之间的关联。用户的真实验收标准仍要看具体任务。

#### 证据与依据

**依据 1 · 源码核查**：[lib/index.mjs:96-126](https://github.com/lishize20040802-rgb/dsh-deep-ptc-mode/blob/00ec2324560a5a700a3eb580af74afb1bd3d6e8f/lib/index.mjs#L96-L126)

会话侧投影接入与显式等待

<details>
<summary>查看原文（31行）</summary>

```text
  // nothing; a layer whose services fail logs and turns off only its own card.
  // The tool state and its reset command follow the same rule, so the side card works in idle sessions too.
  void applyToolStateRoot(ctx);
  // Conversation cards: a profile-level projection, command and tool, like the skill card, so a
  // card works in any session and survives turns.
  // Settings switches take effect at once: listeners re-check them on every settings change.
  const settingListeners = new Set();
  const watch = listener => { settingListeners.add(listener); return () => settingListeners.delete(listener); };
  ctx.on('loader/volatile-update', () => { for (const listener of settingListeners) listener(); });
  const conversationCards = () => config.conversationCards.get();
  const projectCards = () => config.projectCards.get();
  const mobileCards = () => config.mobileCards?.get() !== false;
  // The web/desktop surfaces below are skipped by the TUI composition (the terminal has its own).
  if (!tuiSurface()) installMobileView(ctx, { enabled: mobileCards });
  // Desktop navigation and card delivery have independent lifetimes.
  const noticeOpener = createNoticeOpener();
  const waits = installCardWait(ctx, watch);
  // Every prompt module of a Deep PTC conversation: changes are appended, compaction rearranges.
  const modules = installContextModules(ctx);
  // The skill card is a profile-level session projection, not an agent-preset row: that keeps it
  // available in existing Deep PTC sessions after an upgrade. It asks which skills stay at compaction.
  void applySkillContext(ctx, { modules, waits, unattended: session => { try { return sleepRuntime.read?.(session)?.phase === 'running'; } catch { return false; } } });
  void applyProject(ctx, { enabled: projectCards, watch, waits });
  void applyCards(ctx, { enabled: conversationCards, reviewEnabled: kind => kind === 'brief' ? config.taskBrief.get() : projectCards(), watch, waits });
  void applyBrief(ctx, { enabled: () => config.taskBrief.get(), watch, waits, modules });
  // The user wrote in the chat instead of answering a card: settle it unanswered, so the old card
  // cannot be answered and the model re-asks from the message (lib/card-unanswered.mjs).
  installCardUnanswered(ctx);
  // A card that waits continues only on the user's answer or message; a wakeup by anything else
  // (a job, a report, a goal round) is held before the model call until the user acts.
  installCardHold(ctx);
```

</details>

**依据 2 · 源码核查**：[lib/brief-state.mjs:136-151](https://github.com/lishize20040802-rgb/dsh-deep-ptc-mode/blob/00ec2324560a5a700a3eb580af74afb1bd3d6e8f/lib/brief-state.mjs#L136-L151)

消息进入投影并按事件序号去重

<details>
<summary>查看原文（16行）</summary>

```text
export function foldBrief(state, event) {
  if (event?.type === 'turn/start') {
    const turn = event.data?.turn;
    return Number.isSafeInteger(turn) && turn > state.turn ? { ...state, turn } : state;
  }
  const revisionNotice = appended(event) && event.data?.source?.kind === REVISION_SOURCE;
  if ((humanMessage(event) || cardAnswer(event) || revisionNotice) && Number.isSafeInteger(event.seq)) {
    const ref = `m${event.seq}`;
    if (state.messages.some(message => message.ref === ref)) return state;
    const card = cardAnswer(event);
    const content = messageContent(event.data);
    const text = revisionNotice ? content.slice(content.indexOf(FEEDBACK_START) + FEEDBACK_START.length) : card ? cardAnswerText(content) : content;
    if (text.trim() === '') return state;
    const kept = text.slice(0, MAX_MESSAGE);
    return { ...state, messages: trimMessages([...state.messages, { ref, seq: event.seq, turn: state.turn, text: kept,
      ...text.length > kept.length ? { fullLength: text.length } : {}, ...card ? { card: true } : {} }], state.items) };
```

</details>

**依据 3 · 源码核查**：[lib/brief-state.mjs:168-205](https://github.com/lishize20040802-rgb/dsh-deep-ptc-mode/blob/00ec2324560a5a700a3eb580af74afb1bd3d6e8f/lib/brief-state.mjs#L168-L205)

版本处理、变更节点与完成回执

<details>
<summary>查看原文（38行）</summary>

```text
  if (record.single) {
    if (record.revising) next.revising = record.revising;
    else delete next.revising;
    if (isRecord(record.proposal)) next.proposal = record.proposal;
    else delete next.proposal;
    if (Number.isSafeInteger(record.since)) next.since = record.since;
    const history = [...(state.versions ?? [])];
    if (record.rev < state.rev) return state;
    if (record.rev === state.rev) return { ...next, versions: history };
    const prior = history.at(-1);
    const round = prior?.round && !prior.settled ? prior : undefined;
    const decided = decisionsOf(state, next, record);
    // One chat node per change: the proposal record opens it, the decision settles it in place. The
    // card keeps its anchor, so the user's answer lands on the card that asked.
    const change = isRecord(record.proposal) ? record.proposal : undefined;
    const settledChange = isRecord(record.changeSettled) ? record.changeSettled : undefined;
    if (change || settledChange) {
      const id = change?.id ?? settledChange.id;
      const at = history.findIndex(row => row.change?.id === id);
      if (at >= 0) {
        if (settledChange) history[at] = { ...history[at], rev: next.rev, settled: true, outcome: settledChange.outcome,
          ...(isRecord(settledChange.applied) ? { applied: settledChange.applied } : {}) };
        else if (change) history[at] = { ...history[at], rev: next.rev, change };
      } else if (change) {
        history.push({ change, anchor: record.anchor ?? next.rev, rev: next.rev, turn: next.updatedTurn, askedSeq: event.seq, settled: false });
      }
    }
    // Completing archives the task: the open round closes and a receipt takes its own node.
    if (isRecord(record.completed)) {
      if (round) {
        const entry = { ...round, rev: next.rev, items: [], queue: [], decided: mergeDecisions(round.decided, decided), settled: true };
        delete entry.waiting;
        history[history.length - 1] = entry;
      }
      history.push({ completed: record.completed, rev: next.rev, ...(record.anchor === undefined ? {} : { anchor: record.anchor }), turn: next.updatedTurn, items: [], messages: [] });
      return { ...next, tasks: [...(state.tasks ?? []), record.completed].slice(-20), versions: history };
    }
    const head = !next.revising && pendingItem(next);
```

</details>

#### 缺口

- 真实用户能否复核复杂变更
  **影响**：可能有重复确认或配置差异
  **进一步探讨**：以两项明确要求构造一次替换和一次收尾

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 卡片交付、等待和人工决定如何区分？

**研究主题**：缺陷与关键质疑、工程质量与复用、依赖、兼容与流程

#### 完整回答

工具等待绑定根调用。根结果及后置路径负责清理，嵌套pending可延续等待。监听器检查取消或用户介入，并通过交付时限报告界面失联。客户端会话界面可报告卡片到达。是否收到、能否回答以及回答是否已提交是不同状态，恢复或并发答复须在各表面验证。

#### 证据与依据

**依据 1 · 源码核查**：[lib/index.mjs:148-158](https://github.com/lishize20040802-rgb/dsh-deep-ptc-mode/blob/00ec2324560a5a700a3eb580af74afb1bd3d6e8f/lib/index.mjs#L148-L158)

会话视图接收和当前简报读取

<details>
<summary>查看原文（11行）</summary>

```text
  // The conversation view reports a drawn card here, and a view whose projection stopped advancing
  // reads the current brief here instead of waiting for a frame that may never come (#69).
  if (!tuiSurface()) ctx.inject(['webServer'], child => child.effect(() => installCardRoutes(child, {
    received: waits.received,
    viewing: waits.viewing,
    viewBrief: sessionId => {
      const session = ctx.get?.('agents')?.get?.(sessionId)?.session;
      const api = briefRuntime.api;
      return session === undefined || api === undefined ? undefined : briefView(api.read(session));
    },
  })));
```

</details>

**依据 2 · 源码核查**：[lib/card-wait.mjs:68-91](https://github.com/lishize20040802-rgb/dsh-deep-ptc-mode/blob/00ec2324560a5a700a3eb580af74afb1bd3d6e8f/lib/card-wait.mjs#L68-L91)

根工具等待维护

<details>
<summary>查看原文（24行）</summary>

```text
  ctx.on('tools/pre-execute', (exec, next) => {
    if (!exec.parent || !CARD_TOOLS.has(exec.name)) return next();
    const pending = roots.get(exec.agent)?.get(exec.rootCallId);
    return pending?.some(row => row.test()) ? { kind: 'deny', reason: PENDING_CARD } : next();
  });

  // Pipeline failures may bypass post-execute. Both paths release the root,
  // never its nested calls. Releasing a wait does not approve or erase a card.
  function take(exec) {
    if (exec.parent) return;
    const calls = roots.get(exec.agent);
    const entry = calls?.get(exec.callId);
    calls?.delete(exec.callId);
    return entry;
  }
  ctx.on('tools/result', exec => { take(exec); });
  ctx.on('tools/post-execute', async (exec, result, next) => {
    const entry = take(exec);
    // run_code reports a nested card tool's pending decision as an error. That sentinel means
    // the card is waiting, not that the root failed; hold the wait instead of releasing it.
    if (!entry || (result.isError && !pendingCardResult(result))) return next();
    const session = exec.agent.session?.id;
    const deadline = deliveryWindow(session, ledger, deadlineMs);
    const steered = steering.next(exec.agent);
```

</details>

**依据 3 · 源码核查**：[lib/card-wait.mjs:94-120](https://github.com/lishize20040802-rgb/dsh-deep-ptc-mode/blob/00ec2324560a5a700a3eb580af74afb1bd3d6e8f/lib/card-wait.mjs#L94-L120)

取消、超时和资源释放

<details>
<summary>查看原文（27行）</summary>

```text
      await new Promise((resolve, reject) => {
        check = () => {
          if (!listeners.has(check)) return;
          clearTimeout(timer);
          try {
            if (disposed || exec.signal?.aborted || steeringPending(exec.agent)) return resolve();
            if (clicks.has(session)) return;
            const pending = entry.filter(row => row.test());
            if (!pending.length) return resolve();
            // Background operations have no chat card and use an explicit null.
            const keys = pending.filter(row => row.key !== null)
              .map(row => typeof row.key === 'function' ? row.key() : row.key);
            const remaining = deadline(keys) - Date.now();
            if (remaining <= 0) return reject(new CardDeliveryError());
            if (Number.isFinite(remaining)) timer = setTimeout(check, remaining);
          } catch (error) { reject(error); }
        };
        listeners.add(check);
        exec.signal?.addEventListener('abort', check, { once: true });
        steered.promise.then(check, check);
        check();
      });
    } finally {
      clearTimeout(timer);
      listeners.delete(check);
      exec.signal?.removeEventListener('abort', check);
      steered.dispose();
```

</details>

#### 缺口

- 跨客户端及断线重连
  **影响**：服务器状态完整仍可能卡住人类交互
  **进一步探讨**：用两个合成客户端核对取消、没收到卡片和重连

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 隔离测试的授权边界在哪里？

**研究主题**：工程质量与复用、依赖、兼容与流程、效果与总成本

#### 完整回答

启动或使用虚拟 DSH 前检查根会话身份、当前实例和额度。可复用既有批准或明确共享状态，卡片可用时取得人工决定，缺少卡片则由宿主许可服务裁决，许可不可用时报错。源码把许可关联到会话，但虚拟环境完整隔离和资源投入需要实际验证。

#### 证据与依据

**依据 1 · 源码核查**：[lib/virtual-approval.mjs:98-116](https://github.com/lishize20040802-rgb/dsh-deep-ptc-mode/blob/00ec2324560a5a700a3eb580af74afb1bd3d6e8f/lib/virtual-approval.mjs#L98-L116)

会话、实例和额度判断

<details>
<summary>查看原文（19行）</summary>

```text
export async function grantFor(runtime, exec, approval, args) {
  const session = exec.agent?.session;
  if (isSubagentSession(session)) throw new Error(REPORT_TO_PARENT);
  if (!session?.id) throw new Error(NO_SESSION);
  const api = runtime.api;
  const action = args.action;
  const running = api.status?.().state === 'running';
  const quota = api.quota?.(session.id);
  if (USES_ONLY.has(action)) {
    if (!running) throw new Error('The virtual DSH is not running. Call virtual_dsh start first; starting asks the user for authorization.');
    if (quota !== undefined || api.sharedWith?.(session.id)) return undefined;
  } else if (action === 'start' && running && args.package === undefined && (quota !== undefined || api.sharedWith?.(session.id))) {
    return undefined;
  } else if (quota !== undefined && (quota.remaining > 0 || running)) return undefined;
  if (cardsRuntime.store !== undefined && cardsRuntime.enabled()) {
    const approved = findApprovedCard(api, cardsRuntime.store, session);
    if (approved !== undefined) { api.setQuota(session.id, approved.total, approved.cardId); api.markCard(session.id, approved.cardId); return undefined; }
    // Posted now, so the card is on screen before the program ends.
    const id = await postApproval(api, session, clampStarts(args.starts));
```

</details>

**依据 2 · 源码核查**：[lib/virtual-approval.mjs:116-129](https://github.com/lishize20040802-rgb/dsh-deep-ptc-mode/blob/00ec2324560a5a700a3eb580af74afb1bd3d6e8f/lib/virtual-approval.mjs#L116-L129)

人工决定及宿主服务拒绝分支

<details>
<summary>查看原文（14行）</summary>

```text
    const id = await postApproval(api, session, clampStarts(args.starts));
    return async op => {
      const total = await decidedOn(session, id, op);
      api.setQuota(session.id, total, id);
      api.markCard(session.id, id);
    };
  }
  const service = approval?.();
  if (typeof service?.request !== 'function') throw new Error('No approval is available here. Ask the user to start the virtual DSH from the side panel (Deep creative mode).');
  return async () => {
    const outcome = await service.request({ agent: exec.agent, toolName: VIRTUAL_TOOL, ...exec.callId ? { callId: exec.callId } : {}, reason: GRANT_REASON });
    if (outcome !== 'allowed-once') throw new Error(NOT_AUTHORIZED);
    api.setQuota(session.id, DEFAULT_STARTS);
  };
```

</details>

#### 缺口

- 测试实例的本机文件与凭据边界
  **影响**：无法推断同机权限或清理效果
  **进一步探讨**：隔离宿主仅用合成数据检查允许、拒绝、配额和清理

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 用户怎样观察是否值得采用？

**研究主题**：新假设与验证、采用判断、效果与总成本

#### 完整回答

在完全相同的合成开发任务中记录人工维护简报与使用插件各需要的确认次数、取消处理、恢复耗时和任务终局。打开卡片、提出需求变更并核对最终验收结果。卡片丢失或上下文恢复错误时回到人工核对。

#### 证据与依据

**依据 1 · 源码核查**：[lib/brief-state.mjs:174-203](https://github.com/lishize20040802-rgb/dsh-deep-ptc-mode/blob/00ec2324560a5a700a3eb580af74afb1bd3d6e8f/lib/brief-state.mjs#L174-L203)

变更历史和完成回执可对照

<details>
<summary>查看原文（30行）</summary>

```text
    const history = [...(state.versions ?? [])];
    if (record.rev < state.rev) return state;
    if (record.rev === state.rev) return { ...next, versions: history };
    const prior = history.at(-1);
    const round = prior?.round && !prior.settled ? prior : undefined;
    const decided = decisionsOf(state, next, record);
    // One chat node per change: the proposal record opens it, the decision settles it in place. The
    // card keeps its anchor, so the user's answer lands on the card that asked.
    const change = isRecord(record.proposal) ? record.proposal : undefined;
    const settledChange = isRecord(record.changeSettled) ? record.changeSettled : undefined;
    if (change || settledChange) {
      const id = change?.id ?? settledChange.id;
      const at = history.findIndex(row => row.change?.id === id);
      if (at >= 0) {
        if (settledChange) history[at] = { ...history[at], rev: next.rev, settled: true, outcome: settledChange.outcome,
          ...(isRecord(settledChange.applied) ? { applied: settledChange.applied } : {}) };
        else if (change) history[at] = { ...history[at], rev: next.rev, change };
      } else if (change) {
        history.push({ change, anchor: record.anchor ?? next.rev, rev: next.rev, turn: next.updatedTurn, askedSeq: event.seq, settled: false });
      }
    }
    // Completing archives the task: the open round closes and a receipt takes its own node.
    if (isRecord(record.completed)) {
      if (round) {
        const entry = { ...round, rev: next.rev, items: [], queue: [], decided: mergeDecisions(round.decided, decided), settled: true };
        delete entry.waiting;
        history[history.length - 1] = entry;
      }
      history.push({ completed: record.completed, rev: next.rev, ...(record.anchor === undefined ? {} : { anchor: record.anchor }), turn: next.updatedTurn, items: [], messages: [] });
      return { ...next, tasks: [...(state.tasks ?? []), record.completed].slice(-20), versions: history };
```

</details>

**依据 2 · 源码核查**：[lib/card-wait.mjs:94-120](https://github.com/lishize20040802-rgb/dsh-deep-ptc-mode/blob/00ec2324560a5a700a3eb580af74afb1bd3d6e8f/lib/card-wait.mjs#L94-L120)

可观察交付时限及取消

<details>
<summary>查看原文（27行）</summary>

```text
      await new Promise((resolve, reject) => {
        check = () => {
          if (!listeners.has(check)) return;
          clearTimeout(timer);
          try {
            if (disposed || exec.signal?.aborted || steeringPending(exec.agent)) return resolve();
            if (clicks.has(session)) return;
            const pending = entry.filter(row => row.test());
            if (!pending.length) return resolve();
            // Background operations have no chat card and use an explicit null.
            const keys = pending.filter(row => row.key !== null)
              .map(row => typeof row.key === 'function' ? row.key() : row.key);
            const remaining = deadline(keys) - Date.now();
            if (remaining <= 0) return reject(new CardDeliveryError());
            if (Number.isFinite(remaining)) timer = setTimeout(check, remaining);
          } catch (error) { reject(error); }
        };
        listeners.add(check);
        exec.signal?.addEventListener('abort', check, { once: true });
        steered.promise.then(check, check);
        check();
      });
    } finally {
      clearTimeout(timer);
      listeners.delete(check);
      exec.signal?.removeEventListener('abort', check);
      steered.dispose();
```

</details>

#### 缺口

- 没有同任务对照
  **影响**：不能判断是否减少返工
  **进一步探讨**：对照至少一次相同变更及一次会话重连

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)
