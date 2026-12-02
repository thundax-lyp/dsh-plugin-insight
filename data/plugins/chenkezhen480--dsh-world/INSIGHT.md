# DSH World

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)

源码版本：[8b5d85b](https://github.com/chenkezhen480/dsh-world/tree/8b5d85bd12681c0b7a27543c0cd9c3143c3c486c)

<!-- BEGIN META -->
[![GitHub ★ 538](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=538&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/chenkezhen480/dsh-world) [![npm 30d 17,897](https://img.shields.io/static/v1?label=npm+30d&message=17%2C897&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-world) [![最新发布 2026-12-01](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-01&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-world)
<!-- END META -->

> **功能**：为 DSH 陪伴角色提供跨会话记忆、人物设定、定时活动和世界管理面板。

> **亮点**：将有原话出处的记忆与角色的定时工作组织为同一宿主工作区，保留两个可分别核对的过程。[Q01](#research-q01) [Q02](#research-q02)

> **主要限制**：闹钟到期、宿主接收和处理完成是不同状态。工作区归档、外部接入和停用边界仍须独立检查。[Q02](#research-q02) [Q03](#research-q03)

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
  - [Q01 · 跨会话继续陪伴对话时，角色如何看到资料并查原话？](#detail-section-11)
  - [Q02 · 闹钟到期是否意味着活动已经完成，遇到会话变化怎么处理？](#detail-section-12)
  - [Q03 · 宿主缺少桌面或网络服务时，控制台和可选活动如何停止？](#detail-section-13)
  - [Q04 · 最小试用如何比较近期记忆和定时活动的价值？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：希望让隔离测试角色跨多次 DSH 会话保留设定和事件的使用者。

手写人物和事件记录，在本机单独设置提醒。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 会话记忆 | 按世界保存和读取信息 | 须核归档和会话作用域 |
| 原文查找 | 读取较早的记录与笔记 | 查无结果需考虑搜索边界 |
| 本地定时活动 | 安排时间并向 home 送提示 | 到期和实际处理分别核对 |
| 管理面板 | 查看故障和停止世界 | 不表示数据自动删除 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| DSH Agent、会话存储和 LLM | 必需 | 读写角色上下文 | 不能构成完整角色工作区 |
| 桌面宿主服务与可控时钟 | 控制台和生活线所需 | 安装设置及安排活动 | 仅检查基础记忆 |
| 独立授权 | 外部模块必需 | 连接外部服务或设备 | 关闭接入 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 准备 | 用户建立隔离世界和虚构材料 | 确定只用测试会话 |
| 观察 | 对照一次归档与闹钟 | 读取真实记录和活动状态 |
| 停止 | 用户在控制台关停并核对 | 活动不再继续，保留待查记录 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次 | 测试宿主和存储 | 设定角色与关闭外部模块 | 用时未测 |
| 持续 | 归档、模型与通知资源 | 核对上下文和计划 | 实际费用未测 |
| 失败恢复 | 保留人工记录 | 查故障、停止和归档范围 | 需要独立验证 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 跨会话线索 | 按条件加载归档和笔记 | 长期记忆是否准确 |
| 本地提醒 | 可追到发送与处理间界限 | 可靠性和退出完成时间 |

> **思考**：闹钟到期、宿主接收和处理完成是不同状态。工作区归档、外部接入和停用边界仍须独立检查。[Q02](#research-q02) [Q03](#research-q03)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：将有原话出处的记忆与角色的定时工作组织为同一宿主工作区，保留两个可分别核对的过程。[Q01](#research-q01) [Q02](#research-q02)

记忆线和生活线分别实例化与停止；有替换闹钟、重试和挂载状态分支。源码不会指明实际可靠性。

<a id="detail-section-5"></a>

### 1.4 主要限制

闹钟到期、宿主接收和处理完成是不同状态。工作区归档、外部接入和停用边界仍须独立检查。[Q02](#research-q02) [Q03](#research-q03)

<a id="detail-section-6"></a>

### 1.5 使用建议

只在临时 profile 放虚构材料，关闭外部接入，看能否找回原话并正常停止本地提醒。效果或边界不符时用普通笔记和计时器。[Q04](#research-q04)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

核查宿主挂载、归档输入、闹钟状态、控制台与停机路径，实效和外部接入未验证。

- 已检查：作者 README、包清单、源码路径 README.md、package.json、cordis.patch.yml、client/index.js、src/index.ts、src/runtime.ts、src/memoryTools.ts、src/life/runtime.ts 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：仅查固定 Host 与 Web 接线、模型上下文和定时过程。外部软件与设备运行均未执行。
- 下一步：用模拟时钟和隔离会话比较两类归档、到期、失败及停用结果。

**分析版本**

- **仓库**：[chenkezhen480/dsh-world](https://github.com/chenkezhen480/dsh-world)
- **版本号**：0.8.7（[固定提交 8b5d85b](https://github.com/chenkezhen480/dsh-world/tree/8b5d85bd12681c0b7a27543c0cd9c3143c3c486c)）
- **版本日期**：2026-12-01（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

将活动计划、接收、进入步骤和用户看见分成可检查的时间，比较故障排查会不会缩短。[Q04](#research-q04)

用模拟时钟和隔离会话比较两类归档、到期、失败及停用结果。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 21 | 3100 | — | — | 107137 |
| .js | source | 17 | 6253 | 5278 | 741 | — |
| .md | test | 178 | 13145 | — | — | 366984 |
| .mjs | test | 21 | 1162 | 1085 | 24 | — |
| .js | test | 8 | 1413 | 1292 | 119 | — |
| .mjs | source | 10 | 948 | 897 | 28 | — |
| .ts | source | 125 | 17575 | 14527 | 2305 | — |
| .cjs | source | 2 | 143 | 118 | 14 | — |
| .ts | test | 100 | 18103 | 16796 | 500 | — |
| .mjs | example | 3 | 12 | 9 | 3 | — |
| .md | example | 1 | 105 | — | — | 989 |

</details>

**活跃度**

[![Issue 未关闭 4](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=4&color=737b86&logo=github)](https://github.com/chenkezhen480/dsh-world/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 40](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=40&color=737b86&logo=github)](https://github.com/chenkezhen480/dsh-world/issues?q=is%3Aissue+created%3A2026-11-02T02%3A09%3A25.610Z..2026-12-02T02%3A09%3A25.610Z) [![近30天关闭 51](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=51&color=737b86&logo=github)](https://github.com/chenkezhen480/dsh-world/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-02T02%3A09%3A25.610Z..2026-12-02T02%3A09%3A25.610Z)



统计日期：2026-12-02。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：DSH 角色的跨会话记忆和定时活动各自从哪里取得状态，怎样在隔离环境核对和停止？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 跨会话继续陪伴对话时，角色如何看到资料并查原话？

**研究主题**：场景与需求、功能与机制、贡献与相对优势

#### 完整回答

想让测试角色在连续窗口记得同一件事的用户，原本可留人物设定和人工摘录。插件在普通会话事件中调度归档，压缩完成或长期无请求的会话设置重载提示。重新构造上下文时并行读取归档、目录及笔记，按预算保留一部分，去掉当前会话已见消息并收起旧 recall；结果按来源和 world 标记。这使不同会话可重复使用近期材料，不要求用户到处复制。较久内容可用按字面查询再读取固定引用；查无结果只说明规则未命中。群聊提示为模型阅读约束之一，真实访问范围仍取决于宿主会话与配置。

#### 证据与依据

**依据 1 · 源码核查**：[src/index.ts:233-243](https://github.com/chenkezhen480/dsh-world/blob/8b5d85bd12681c0b7a27543c0cd9c3143c3c486c/src/index.ts#L233-L243)

组装世界记忆、归档和关闭。

<details>
<summary>查看原文（11行）</summary>

```text
  async function startMemory(skipPausedHistory = false): Promise<void> {
    if (memory || disposed) return;
    try {
      const prompt = { file: worldPromptFile, persona: personaFile, conversationsDir: join(worldDir, 'conversations'), names: names(), memoryTools: true, wikiDir, noteFile, ...(config.life ? { life: options } : {}) };
      memory = createWorldRuntime(ctx, { ...memoryConfig, selfFile }, store, { prompt, promptAssemblies: worlds.promptAssemblies, names, isHome: id => isHome(id), archiveSession, inWorkspace, memory: memoryService, notes, elsewhere, partnerAccounts, turnPrompt: power.turnPrompt }, power.memoryTurns, power.coldHours);
      await memory.start({ fresh: skipPausedHistory, resumeAt: power.resumeAt() }); faults.clear('memory');
    } catch (error) { memory = undefined; faults.set('memory', `记忆线没能启动：${errorText(error)}`); ctx.logger.error(error); }
  }
  async function stopMemory(): Promise<void> {
    const running = memory; memory = undefined;
    await running?.stop();
```

</details>

**依据 2 · 源码核查**：[src/runtime.ts:394-406](https://github.com/chenkezhen480/dsh-world/blob/8b5d85bd12681c0b7a27543c0cd9c3143c3c486c/src/runtime.ts#L394-L406)

近期数据组成及重复、群聊边界。

<details>
<summary>查看原文（13行）</summary>

```text
  async function freshBlock(session: Session, state: MemoryState): Promise<UserMessage | undefined> {
    // The reads are independent, and the first step waits for all of them.
    const places = memoryTurns();
    const [allTurns, catalog, notes] = await Promise.all([history.loadRecentTurns(places, archivedByScope), wikiCatalog(), noteLines()]);
    const shares = blockShares(places, notes.length);
    const shown = shares.notes ? notes.slice(-shares.notes) : [], turns = allTurns.slice(0, shares.turns);
    const present = new Set(session.deriveMessages().map(message => message.id));
    const rendered = renderHistory(excludePresentMessages(turns, present), config.timeZone, names(), { homeOnly: config.archiveScope === 'home', partnerAccounts: world?.partnerAccounts?.(), lookBack: Boolean(service) });
    const body = [catalog, shown.length && world?.notes ? notesSection(shown, world.notes.file) : undefined, rendered].filter(Boolean).join('\n\n');
    const text = body && inGroup(session) ? `${body}\n\n${GROUP_PRIVACY}` : body;
    // A session entering this workspace can still carry an inherited recall from another world.
    retireMemory(session, state, included(session));
    return text ? createUserMessage({ content: [{ type: 'text', text }], source: { kind: memorySource, form: 'recall', worldId: config.worldId, scope: blockScope } }) : undefined;
```

</details>

**依据 3 · 源码核查**：[src/runtime.ts:456-479](https://github.com/chenkezhen480/dsh-world/blob/8b5d85bd12681c0b7a27543c0cd9c3143c3c486c/src/runtime.ts#L456-L479)

归档时序及压缩重载。

<details>
<summary>查看原文（24行）</summary>

```text
      disposers.push(ctx.on('session/event', (session, event) => {
        if (event.type === 'agent-preset/selected') {
          const agent = ctx.agents.get(session.id);
          if (agent) { prompts?.add(agent); syncTools(agent); }
        }
        const state = memory.get(session);
        const compacted = event.type === 'compaction/end' && event.data.error === undefined;
        if (state && event.type === 'user/message' && event.data.id === state.pendingId) { state.reload = false; state.pendingId = undefined; }
        if (state && compacted) { state.reload = true; state.lastTimeAt = undefined; world?.elsewhere?.retell(session); }
        // The host assembles the system prompt after turn/start, so a cold session's first request already has both.
        const cold = !!state && event.type === 'turn/start' && state.lastRequestAt !== undefined && now() - state.lastRequestAt >= coldHours() * 60 * 60_000;
        if (cold) { state.reload = true; state.cold = true; }
        if (compacted || cold) prompts?.refresh(session);
        if (!isOrdinarySession(session.header)) return;
        archive.observe(session.id, event);
        if (event.type === 'assistant/message' || event.type === 'turn/end' || event.type === 'turn/start' || event.type === 'compaction/end' || (event.type === 'user/message' && event.data.source.kind === 'user')) void archive.schedule(session.id).catch(() => {});
      }));
      // The host fails the whole session creation when a creation listener rejects, leaving an empty session behind on
      // every retry (#27); attach never rejects, and its archive failures stay in the health list.
      disposers.push(ctx.on('agent/created', ({ agent }) => {
        prompts?.add(agent); syncTools(agent);
        void attach(agent);
        return undefined;
      }));
```

</details>

**依据 4 · 源码核查**：[src/memoryTools.ts:68-90](https://github.com/chenkezhen480/dsh-world/blob/8b5d85bd12681c0b7a27543c0cd9c3143c3c486c/src/memoryTools.ts#L68-L90)

运行边界复验和字面搜索工具。

<details>
<summary>查看原文（23行）</summary>

```text
export function memoryTools(service: MemoryService, inside: () => boolean, session: MemoryToolSession = {}): ToolDefinition[] {
  const inGroup = () => session.inGroup?.() ?? false;
  const checked = async <T>(work: () => Promise<T>): Promise<T> => {
    if (!inside()) throw new OutsideWorldError();
    const result = await work();
    if (!inside()) throw new OutsideWorldError();
    return result;
  };
  return [
    defineTool({
      name: 'memory_find',
      description: `什么时候查：对方提到一个人、一样东西或一件以前的事，眼前又没有它的细节，就先查再接话；要说「没有」「从没」「第一次」「不认识」之前，也先查一次，查不到再这么说。在我自己的长期记忆里按线索查找：原始聊天（conversation）、日记（diary）${service.wiki.dir ? '和认识（wiki）' : ''}；这一轮里说的话就在眼前，不在结果里。文件只看${service.wiki.dir ? '日记和认识这两个文件夹' : '日记文件夹'}里的，不进子文件夹；房间里别的文件不在这里，用 grep 照字面找，写完就找得到，不用另建索引。${service.wiki.dir ? '认识是我对人和事现在的理解；要看整页和它连着哪些页，用 wiki_open 写页名（结果里的 related 就是这些关系）。' : ''}query 照字面找，区分大小写。几个词用空格隔开（最多 5 个）：同一处都有的排前面（日记、认识按小节，聊天按一句），只中了一部分的排后面，并用 missing 标出没中的词。没有 query 就按时间或来源翻页。kinds 限定种类；from / to 是带时区的 ISO 时间，左闭右开（日期请换成当天零点，如 2026-10-30T00:00:00+08:00）；聊天的 time 是发言时间。文件的 timeBasis 标出是日记文件名里的日期还是最后改动的时间。sourceId 限定来源；turnId 取同一轮的全部发言。limit 默认和最多都是 ${TOOL_FIND_LIMIT} 条；remaining 是这次查找还没返回的条数，有 nextCursor 就用 cursor 翻下一页。cursorExpired 说明资料变了、要重新查。返回里若带 coverage，说明有来源没能读到。聊天的 text 是原话，有 nextOffset 就把 ref 和这个字数偏移交给 memory_read 续读。日记、认识返回文件路径 path，按词查找时返回 matches（命中小节里的原文和从 1 开始的行号）。沿 path 用 grep 看附近，或用 memory_read 按 ref 分段读原文。不带 query 时只列出文件。`,
      parameters: {
        query: { type: 'string' }, kinds: { type: 'array', items: { type: 'string' } }, from: { type: 'string' }, to: { type: 'string' }, sourceId: { type: 'string' }, turnId: { type: 'string' },
        linkedTo: { type: 'string' }, order: { type: 'string' }, limit: { type: 'integer' }, cursor: { type: 'string' },
      },
      output,
      execute: async input => {
        const { sourceId, query, cursor, order } = input as Record<string, unknown>;
        const found = compactFind(await checked(() => service.findText(input as Record<string, unknown>, session.turnId?.())), query, inGroup());
        if (typeof sourceId === 'string' && sourceId.startsWith('chat:') && !query && !cursor && findOrder(order) === 'newest') session.looked?.(sourceId);
        return JSON.stringify(found);
      },
```

</details>

#### 缺口

- 群聊及不同工作区的真实数据隔离未验证
  **影响**：不能将案卷存在当作归属无误
  **进一步探讨**：隔离工作区内用虚构人名和消息，比较能否查到同世界而非其他测试世界。

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 闹钟到期是否意味着活动已经完成，遇到会话变化怎么处理？

**研究主题**：功能与机制、工程质量与复用、缺陷与关键质疑

#### 完整回答

生活线从宿主取得 home 会话。定时触发后先确保停机标志、待办身份和当前会话仍一致，再准备并发送一条角色消息。先清除当前闹钟让随后结束的轮次能继续安排，发送异常时如未停用，记录故障及重试；被新闹钟替代则保留新状态。steer 返回只证明接收动作，代码把 home 真正开始处理的步骤作为确认。通知、模型回复及用户看见提醒是不同阶段，因此不能把定时器触发或首条发出时间当交付。

#### 证据与依据

**依据 1 · 源码核查**：[src/life/runtime.ts:333-363](https://github.com/chenkezhen480/dsh-world/blob/8b5d85bd12681c0b7a27543c0cd9c3143c3c486c/src/life/runtime.ts#L333-L363)

目标重验、故障保留和送达确认边界。

<details>
<summary>查看原文（31行）</summary>

```text
  async function send(alarm: Alarm): Promise<void> {
    try {
      // Resolve (or rebuild) the home first: a rebuilt home must still see this alarm as pending.
      const agent = await home.open();
      if (stopped) return;
      if (state.alarm !== alarm) { timer.arm(); return; }
      // Gathered before the alarm leaves the store, so a stop or a new alarm meanwhile keeps this one pending.
      const context = await alarmFacts();
      if (stopped) return;
      if (state.alarm !== alarm || agent.id !== state.homeSessionId) { timer.arm(); return; }
      // Cleared before steering, so a turn that ends quickly already sees "no alarm" and gets the fallback.
      delete state.alarm;
      const now = clock();
      const text = wakeText(alarm, now, timeZone, wake(), alarmMessages(), { ...templateValues(), did: alarm.source === 'fallback' ? '' : didSince(alarm, now) });
      const message = lifeMessage(context ? `${text}\n\n${context}` : text);
      expect(agent, message, '闹钟', alarm.at, alarm.source, { alarm }, now);
      await say(agent, message);
    } catch (error) {
      ctx.logger.error(error);
      if (stopped) return;
      settle();
      if (state.alarm && state.alarm !== alarm) { record(() => store.write(state)); faults.set('delivery', `闹钟送达失败：${errorText(error)}`); timer.arm(); return; }
      state.alarm = alarm;
      record(() => store.write(state));
      faults.set('delivery', `闹钟送达失败，${timer.failed()} 分钟后重试：${errorText(error)}`);
      return;
    }
    if (stopped) return;
    // Steered and durable; it counts as delivered once her home starts a step with it (see `confirmed`).
    faults.clear('home');
    timer.arm();
```

</details>

**依据 2 · 源码核查**：[src/index.ts:472-499](https://github.com/chenkezhen480/dsh-world/blob/8b5d85bd12681c0b7a27543c0cd9c3143c3c486c/src/index.ts#L472-L499)

生活运行时装配和启动故障。

<details>
<summary>查看原文（28行）</summary>

```text
    async function startLife(resumed: boolean): Promise<void> {
      if (!lifeStore || life) return;
      let current: LifeRuntime | undefined;
      const failed = async (error: unknown) => {
        if (disposed || hostAbort.signal.aborted || life !== current) return;
        faults.set('life', `生活线没能启动：${errorText(error)}`); lifeCtx.logger.error(error);
        await stopLife();
      };
      try {
        await lifeStop;
        if (disposed || hostAbort.signal.aborted) return;
        const outlets = config.outlets.map(outlet => createOutlet(outlet, () => host.origin()));
        const notifier: Notifier = { ...(config.toast && toastSupported() ? { toast: windowsToast(config.toastAppId || undefined) } : {}), outlets };
        const runtime = createLifeRuntime({ ctx: lifeCtx, config: { ...config, companionName: names().companion }, options, store: lifeStore, host, notifier, dailyBudget: power.dailyBudget, inWorkspace, photos, alarmContext: now => alarmContext(now), reviewContext: () => memoryService.wiki.gaps(),
          reviewHasConversations: memoryService.hasConversations,
          homeTools: { tools: agent => [...computer?.tools(agent) ?? [], ...cottage?.tools() ?? []], revision: () => `${computer?.revision() ?? 'off'}|${cottage ? 'cottage' : 'off'}` }, afterReview: () => { if (power.compactAfterReview()) homeApply.request(); }, partnerSpoke: () => computer?.partnerSpoke() });
        life = current = runtime; isHome = runtime.isHome;
        if (config.bridge) { bridge = createBridge({ ctx: lifeCtx, prefix, home: () => runtime.home(), inWorld: inWorldSession, outlets, origin: () => host.origin(), file: join(worldDir, 'bridge.json'), name: names().companion }); bridge.start(); }
        if (config.wechat && power.wechatEnabled()) await startWechat(runtime);
        if (config.qqNative?.enabled && power.qqEnabled()) await startQqNative(runtime);
        if (disposed || hostAbort.signal.aborted) return;
        startComputer();
        await startCottage();
        faults.clear('life');
        const started = runtime.start({ resumed });
        if (resumed) await started;
        else void started.catch(error => changeWorld(() => failed(error))).finally(sources.invalidate).catch(error => lifeCtx.logger.error(error));
      } catch (error) { await failed(error); }
```

</details>

#### 缺口

- 主机停机、切换会话及取消的竞态未实测
  **影响**：暂停后是否仍有未确认活动需要逐层核对
  **进一步探讨**：使用可控时钟和模拟 home，对照正常、断开及暂停后的记录。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 宿主缺少桌面或网络服务时，控制台和可选活动如何停止？

**研究主题**：依赖、兼容与流程、缺陷与关键质疑、工程质量与复用

#### 完整回答

根入口需要 agents、sessions、sessionPersistence、llm；桌面管理和生活线另依赖会话控制、权限预设和 Web。生活线在可用时按设置加载连接、浏览器或房间等模块。启动某模块失败记录故障，不能把设置开关当作当前运行；控制台的模块视图分别展示可用性、启用和运行。世界停机串行执行，停止生活组件、相关接入和记忆，保留本地资料以便维护。发布说明陈述了桌面和聊天功能，本轮查到装载和停机边界，尚未确认真实平台操作及跨设备权限。

#### 证据与依据

**依据 1 · 源码核查**：[src/index.ts:60-75](https://github.com/chenkezhen480/dsh-world/blob/8b5d85bd12681c0b7a27543c0cd9c3143c3c486c/src/index.ts#L60-L75)

基础宿主服务与生活默认值。

<details>
<summary>查看原文（16行）</summary>

```text
export { createWorldRuntime } from './runtime.ts';
export type { WorldConfig, ConversationRecord, ConversationTurn, ArchiveCursor } from './types.ts';
export const name = 'dsh-world';
export const inject = ['agents', 'sessions', 'sessionPersistence', 'llm'];
/** What `apply` receives: the schema below fills these defaults. */
export type Config = WorldConfig & Required<Pick<WorldConfig, 'life' | 'replaceCompaction' | 'fallbackWakeTime' | 'outlets' | 'bridge' | 'toast' | 'allowedHosts'>>;
// The installed default uses the standard preset, a world named default and the system time zone.
// The life line is on by default and needs the desktop host's services.
const systemTimeZone = Intl.DateTimeFormat().resolvedOptions().timeZone || 'UTC';
export const Config = z.object({
  worldId: z.string().default('default'), agentPreset: z.string().default('standard'), timeZone: z.string().default(systemTimeZone),
  companionName: z.string(), partnerName: z.string(),
  archiveScope: z.union([z.const('home').description('仅家会话'), z.const('workspace').description('家所在工作区'), z.transform(z.const('world').hidden(), () => 'workspace' as const).hidden()]).default('workspace').description('记忆归档范围，修改后重启生效'),
  // Only a profile-level stock row can be switched automatically. Session presets own their compaction.
  replaceCompaction: z.boolean().default(true),
  life: z.boolean().default(true), diaryDir: z.string(), fallbackWakeTime: z.string().pattern(CLOCK_TIME).default('09:00'),
```

</details>

**依据 2 · 源码核查**：[src/index.ts:265-274](https://github.com/chenkezhen480/dsh-world/blob/8b5d85bd12681c0b7a27543c0cd9c3143c3c486c/src/index.ts#L265-L274)

可选桌面宿主挂载。

<details>
<summary>查看原文（10行）</summary>

```text
  ctx.inject(['workspaceRegistry'], injected => {
    void changeWorld(async () => { if (!disposed) await memory?.retryCatchUp(); }).catch(error => injected.logger.error(error));
  });

  // The console and the life line need the desktop host.
  ctx.inject(['sessionController', 'permissionPresets', 'webServer'], lifeCtx => {
    const webServer = (lifeCtx as unknown as { webServer: WebServer }).webServer;
    const host = hostLife(lifeCtx);
    const configEditor = lifeCtx.get('configEditor') as ConfigEditor | undefined;
    const profileDir = () => (lifeCtx.get('profileContext') as { dir?: string } | undefined)?.dir;
```

</details>

**依据 3 · 源码核查**：[src/index.ts:480-509](https://github.com/chenkezhen480/dsh-world/blob/8b5d85bd12681c0b7a27543c0cd9c3143c3c486c/src/index.ts#L480-L509)

可选模块启动及关闭。

<details>
<summary>查看原文（30行）</summary>

```text
      try {
        await lifeStop;
        if (disposed || hostAbort.signal.aborted) return;
        const outlets = config.outlets.map(outlet => createOutlet(outlet, () => host.origin()));
        const notifier: Notifier = { ...(config.toast && toastSupported() ? { toast: windowsToast(config.toastAppId || undefined) } : {}), outlets };
        const runtime = createLifeRuntime({ ctx: lifeCtx, config: { ...config, companionName: names().companion }, options, store: lifeStore, host, notifier, dailyBudget: power.dailyBudget, inWorkspace, photos, alarmContext: now => alarmContext(now), reviewContext: () => memoryService.wiki.gaps(),
          reviewHasConversations: memoryService.hasConversations,
          homeTools: { tools: agent => [...computer?.tools(agent) ?? [], ...cottage?.tools() ?? []], revision: () => `${computer?.revision() ?? 'off'}|${cottage ? 'cottage' : 'off'}` }, afterReview: () => { if (power.compactAfterReview()) homeApply.request(); }, partnerSpoke: () => computer?.partnerSpoke() });
        life = current = runtime; isHome = runtime.isHome;
        if (config.bridge) { bridge = createBridge({ ctx: lifeCtx, prefix, home: () => runtime.home(), inWorld: inWorldSession, outlets, origin: () => host.origin(), file: join(worldDir, 'bridge.json'), name: names().companion }); bridge.start(); }
        if (config.wechat && power.wechatEnabled()) await startWechat(runtime);
        if (config.qqNative?.enabled && power.qqEnabled()) await startQqNative(runtime);
        if (disposed || hostAbort.signal.aborted) return;
        startComputer();
        await startCottage();
        faults.clear('life');
        const started = runtime.start({ resumed });
        if (resumed) await started;
        else void started.catch(error => changeWorld(() => failed(error))).finally(sources.invalidate).catch(error => lifeCtx.logger.error(error));
      } catch (error) { await failed(error); }
    }
    function stopLife(): Promise<void> {
      isHome = id => id === storedHome();
      bridge?.stop(); life?.stop();
      const closingWechat = stopWechat();
      stopQqNative();
      stopComputer();
      stopCottage();
      bridge = undefined; life = undefined;
      return lifeStop = Promise.all([lifeStop, closingWechat, homeApply.cancel(), promptMerge.cancel()]).then(() => {});
```

</details>

**依据 4 · 源码核查**：[src/index.ts:525-536](https://github.com/chenkezhen480/dsh-world/blob/8b5d85bd12681c0b7a27543c0cd9c3143c3c486c/src/index.ts#L525-L536)

模块状态和串行启动、停止。

<details>
<summary>查看原文（12行）</summary>

```text
      modules: () => ({ ...computerRows(moduleLimits()), wechat: { available: config.wechat, enabled: power.wechatEnabled(), running: wechat !== undefined }, qq: { available: Boolean(config.qqNative?.enabled), enabled: power.qqEnabled(), running: qqNative !== undefined }, cottage: { available: room().current, enabled: power.cottageEnabled(), running: cottage !== undefined }, foreground: { available: computer?.desktopOn() === true, enabled: computer?.foregroundOn() === true, running: computer?.foregroundOn() === true } }), room: () => ({ ...room(), ...(cottage ? { life: cottage.view() } : {}) }), computer: () => computer?.status(), faults: () => [...faults.list(), ...(adapter?.status().error ? [`微信适配器：${adapter.status().error}`] : []), ...wechatFailure(), ...(memory?.faults() ?? []), ...(bridge?.faults() ?? []), ...memoryHealth()] });
    const actions: ConsoleActions = {
      start: () => changeWorld(async () => {
        if (disposed || power.running()) return;
        const mode = power.start(() => store.lastSequence() > 0 || store.sourcePage('', 1).length > 0);
        try { await startMemory(mode === 'resume'); await startLife(true); } finally { sources.invalidate(); }
      }),
      stop: () => changeWorld(async () => {
        if (disposed || !power.running()) return;
        power.stop();
        try { await stopLife(); }
        finally { await stopMemory().finally(() => sources.invalidate()); }
```

</details>

#### 缺口

- 外部权限、在途任务和断网行为未用目标设备验证
  **影响**：不可据配置证明执行可控
  **进一步探讨**：初试仅核隔离宿主，不接外部账户和桌面能力。

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 最小试用如何比较近期记忆和定时活动的价值？

**研究主题**：效果与总成本、新假设与验证、采用判断

#### 完整回答

先在本机隔离 profile 用虚构角色，关闭外部接入，准备一条有原件可追的近期事实和一个无副作用提醒。对照手写人物记录和单独计时工具，观察跨会话核对原话、触发后对应消息及彻底停止所需时间。首次有宿主设置和权限复核，长期有存储、模型工作、维护删除和回溯。可试把计划发生、宿主接收、步骤开始、用户可见四个时间列在控制台，让使用者区分卡点。若错回忆、提示重复或模型调用无法控制，继续用手写角色资料和普通计时工具。

#### 证据与依据

**依据 1 · 源码核查**：[src/runtime.ts:394-406](https://github.com/chenkezhen480/dsh-world/blob/8b5d85bd12681c0b7a27543c0cd9c3143c3c486c/src/runtime.ts#L394-L406)

原文与当前上下文组成。

<details>
<summary>查看原文（13行）</summary>

```text
  async function freshBlock(session: Session, state: MemoryState): Promise<UserMessage | undefined> {
    // The reads are independent, and the first step waits for all of them.
    const places = memoryTurns();
    const [allTurns, catalog, notes] = await Promise.all([history.loadRecentTurns(places, archivedByScope), wikiCatalog(), noteLines()]);
    const shares = blockShares(places, notes.length);
    const shown = shares.notes ? notes.slice(-shares.notes) : [], turns = allTurns.slice(0, shares.turns);
    const present = new Set(session.deriveMessages().map(message => message.id));
    const rendered = renderHistory(excludePresentMessages(turns, present), config.timeZone, names(), { homeOnly: config.archiveScope === 'home', partnerAccounts: world?.partnerAccounts?.(), lookBack: Boolean(service) });
    const body = [catalog, shown.length && world?.notes ? notesSection(shown, world.notes.file) : undefined, rendered].filter(Boolean).join('\n\n');
    const text = body && inGroup(session) ? `${body}\n\n${GROUP_PRIVACY}` : body;
    // A session entering this workspace can still carry an inherited recall from another world.
    retireMemory(session, state, included(session));
    return text ? createUserMessage({ content: [{ type: 'text', text }], source: { kind: memorySource, form: 'recall', worldId: config.worldId, scope: blockScope } }) : undefined;
```

</details>

**依据 2 · 源码核查**：[src/life/runtime.ts:343-363](https://github.com/chenkezhen480/dsh-world/blob/8b5d85bd12681c0b7a27543c0cd9c3143c3c486c/src/life/runtime.ts#L343-L363)

触发、发送和确认有不同时间。

<details>
<summary>查看原文（21行）</summary>

```text
      // Cleared before steering, so a turn that ends quickly already sees "no alarm" and gets the fallback.
      delete state.alarm;
      const now = clock();
      const text = wakeText(alarm, now, timeZone, wake(), alarmMessages(), { ...templateValues(), did: alarm.source === 'fallback' ? '' : didSince(alarm, now) });
      const message = lifeMessage(context ? `${text}\n\n${context}` : text);
      expect(agent, message, '闹钟', alarm.at, alarm.source, { alarm }, now);
      await say(agent, message);
    } catch (error) {
      ctx.logger.error(error);
      if (stopped) return;
      settle();
      if (state.alarm && state.alarm !== alarm) { record(() => store.write(state)); faults.set('delivery', `闹钟送达失败：${errorText(error)}`); timer.arm(); return; }
      state.alarm = alarm;
      record(() => store.write(state));
      faults.set('delivery', `闹钟送达失败，${timer.failed()} 分钟后重试：${errorText(error)}`);
      return;
    }
    if (stopped) return;
    // Steered and durable; it counts as delivered once her home starts a step with it (see `confirmed`).
    faults.clear('home');
    timer.arm();
```

</details>

**依据 3 · 源码核查**：[src/index.ts:525-536](https://github.com/chenkezhen480/dsh-world/blob/8b5d85bd12681c0b7a27543c0cd9c3143c3c486c/src/index.ts#L525-L536)

观察控制台与停止条件。

<details>
<summary>查看原文（12行）</summary>

```text
      modules: () => ({ ...computerRows(moduleLimits()), wechat: { available: config.wechat, enabled: power.wechatEnabled(), running: wechat !== undefined }, qq: { available: Boolean(config.qqNative?.enabled), enabled: power.qqEnabled(), running: qqNative !== undefined }, cottage: { available: room().current, enabled: power.cottageEnabled(), running: cottage !== undefined }, foreground: { available: computer?.desktopOn() === true, enabled: computer?.foregroundOn() === true, running: computer?.foregroundOn() === true } }), room: () => ({ ...room(), ...(cottage ? { life: cottage.view() } : {}) }), computer: () => computer?.status(), faults: () => [...faults.list(), ...(adapter?.status().error ? [`微信适配器：${adapter.status().error}`] : []), ...wechatFailure(), ...(memory?.faults() ?? []), ...(bridge?.faults() ?? []), ...memoryHealth()] });
    const actions: ConsoleActions = {
      start: () => changeWorld(async () => {
        if (disposed || power.running()) return;
        const mode = power.start(() => store.lastSequence() > 0 || store.sourcePage('', 1).length > 0);
        try { await startMemory(mode === 'resume'); await startLife(true); } finally { sources.invalidate(); }
      }),
      stop: () => changeWorld(async () => {
        if (disposed || !power.running()) return;
        power.stop();
        try { await stopLife(); }
        finally { await stopMemory().finally(() => sources.invalidate()); }
```

</details>

#### 缺口

- 未测模型耗费、用户接受度和故障恢复开销
  **影响**：采用仍限于受控观察
  **进一步探讨**：连续多个模拟会话比较查证时间与重复提示。

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)
