# DSH World

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)

源码版本：[2e94755](https://github.com/chenkezhen480/dsh-world/tree/2e9475564ff02897a6fdf7d23d9ee5eaa9b2c2f0)

<!-- BEGIN META -->
[![GitHub ★ 628](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=628&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/chenkezhen480/dsh-world) [![npm 30d 20,030](https://img.shields.io/static/v1?label=npm+30d&message=20%2C030&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-world) [![最新发布 2026-12-04](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-04&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-world)
<!-- END META -->

> **功能**：在 DSH 建立具有跨会话回忆、家会话、定时活动和控制台的角色工作区。

> **亮点**：允许分别调整笔记和近期对话；应用设置、压缩及提醒各有状态。[Q01](#research-q01) [Q02](#research-q02) [Q03](#research-q03)

> **主要限制**：摘要完成、表面替换、提醒交接和用户看到消息分别需要核查，外部模块也有独立权限。[Q02](#research-q02) [Q03](#research-q03) [Q04](#research-q04)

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
  - [Q01 · 新版记忆读入和应用配置变化在哪里？](#detail-section-11)
  - [Q02 · 长会话压缩失败时能否保留原会话？](#detail-section-12)
  - [Q03 · 定时提醒到期、送达与停止怎么分辨？](#detail-section-13)
  - [Q04 · 怎样隔离会话和可选渠道再试用？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：希望角色跨会话保留虚构人物背景并按计划进行提醒的个人使用者。

手写角色设定与事件记录，另开普通计时工具。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 近期记忆 | 帮助跨会话连续 | 受配额与来源约束 |
| 分段压缩 | 应对摘要请求超窗 | 完成后才提交表面变化，失败需查进度 |
| 提醒 | 定时向家会话投递 | 到期、会话事件与显示分别检查 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| DSH 会话与模型 | 主要能力需要 | 画像、原文和摘要 | 保持手工资料 |
| 世界控制台及可用时钟 | 活动需用 | 设置和提醒 | 只验证对话 |
| 外部渠道授权 | 对应模块需用 | 外部消息和设备 | 停用该模块 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 准备 | 用户创建虚构角色与本地记录 | 不用真实联系人 |
| 核查 | 验证召回、摘要和提醒 | 时间、内容和状态均可对照 |
| 退出 | 观察停机与资料 | 仍有疑问回普通笔记 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次 | 测试 profile | 设置人设与权限 | 耗时未测 |
| 持续 | 模型和档案 | 管理误回忆与定时 | 未测总成本 |
| 退出 | 保持独立资料 | 检查停止与存留 | 未验真实恢复 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 近期记忆 | 独立配额和来源 | 准确度及规模 |
| 长会话 | 分段摘要及替换检查 | 实际失败恢复 |
| 活动提醒 | 定时、投递追踪与停机 | 到达率及强制停止 |

> **思考**：摘要完成、表面替换、提醒交接和用户看到消息分别需要核查，外部模块也有独立权限。[Q02](#research-q02) [Q03](#research-q03) [Q04](#research-q04)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：允许分别调整笔记和近期对话；应用设置、压缩及提醒各有状态。[Q01](#research-q01) [Q02](#research-q02) [Q03](#research-q03)

保存设置不触发同一条压缩路径。压缩、提醒、对外模块各有自己的完成条件。[Q01](#research-q01) [Q02](#research-q02) [Q03](#research-q03)

<a id="detail-section-5"></a>

### 1.4 主要限制

摘要完成、表面替换、提醒交接和用户看到消息分别需要核查，外部模块也有独立权限。[Q02](#research-q02) [Q03](#research-q03) [Q04](#research-q04)

<a id="detail-section-6"></a>

### 1.5 使用建议

先用隔离的本地角色验证保留事实和关闭提醒，之后再判断外部接入。[Q04](#research-q04)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

对照 0.8.7 与 0.8.8 固定源，运行时和渠道效果未知。

- 已检查：作者 README、包清单、源码路径 src/worldSwitch.ts、src/runtime.ts、src/console/homeApply.ts、src/compaction.ts、src/compactionRegion.ts、src/life/alarm.ts、src/life/runtime.ts、src/index.ts 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定根插件的近期记忆、分段压缩、投递与外部启停代表路径；未跑宿主、微信或 QQ，未展开全部可选能力。
- 下一步：用模拟的角色对话、长会话及本地提醒核对资料与停止，再比较普通笔记。

**分析版本**

- **仓库**：[chenkezhen480/dsh-world](https://github.com/chenkezhen480/dsh-world)
- **版本号**：0.8.8（[固定提交 2e94755](https://github.com/chenkezhen480/dsh-world/tree/2e9475564ff02897a6fdf7d23d9ee5eaa9b2c2f0)）
- **版本日期**：2026-12-04（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

分开报告近期原文和活动进度，可能降低隔离角色的回查与故障定位时间。[Q04](#research-q04)

用模拟的角色对话、长会话及本地提醒核对资料与停止，再比较普通笔记。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 21 | 3138 | — | — | 107777 |
| .js | source | 17 | 6536 | 5534 | 767 | — |
| .md | test | 178 | 13145 | — | — | 366984 |
| .mjs | test | 21 | 1162 | 1085 | 24 | — |
| .js | test | 8 | 1489 | 1366 | 119 | — |
| .mjs | source | 10 | 948 | 897 | 28 | — |
| .ts | source | 123 | 18394 | 15437 | 2191 | — |
| .cjs | source | 2 | 143 | 118 | 14 | — |
| .ts | test | 98 | 19622 | 18268 | 495 | — |
| .mjs | example | 3 | 12 | 9 | 3 | — |
| .md | example | 1 | 105 | — | — | 989 |

</details>

**活跃度**

[![Issue 未关闭 5](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=5&color=737b86&logo=github)](https://github.com/chenkezhen480/dsh-world/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 43](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=43&color=737b86&logo=github)](https://github.com/chenkezhen480/dsh-world/issues?q=is%3Aissue+created%3A2026-11-10T03%3A23%3A35.372Z..2026-12-10T03%3A23%3A35.372Z) [![近30天关闭 65](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=65&color=737b86&logo=github)](https://github.com/chenkezhen480/dsh-world/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-10T03%3A23%3A35.372Z..2026-12-10T03%3A23%3A35.372Z)



统计日期：2026-12-10。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：核查近期记忆、压缩、提醒与可选接入边界。

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 新版记忆读入和应用配置变化在哪里？

**研究主题**：场景与需求、功能与机制、贡献与相对优势

#### 完整回答

希望在多次 DSH 会话保持同一角色背景的用户，可配置笔记和近期对话的独立份额，缺省各 50；若原先只存旧总数，读取仍沿用该设置。组装并行读取目录、近期对话和笔记，剔除当前会话已见消息后带所属 world 注入。普通应用设置等待家会话空闲，只刷新下一轮上下文；调用压缩是另一条路径。与手写角色卡相比，减少多次重贴，但运行时仍受模型上下文容量约束。

#### 证据与依据

**依据 1 · 源码核查**：[src/worldSwitch.ts:9-15](https://github.com/chenkezhen480/dsh-world/blob/2e9475564ff02897a6fdf7d23d9ee5eaa9b2c2f0/src/worldSwitch.ts#L9-L15)

新安装的默认份额。

```text
interface WorldSettings { running: boolean; started?: true; resumeAt?: number; dailyBudget?: number; memoryTurns?: number; memoryBlock?: MemoryBlockLimits; coldHours?: number; selfMaxChars?: number; turnPrompt?: string; archiveScope?: MemoryArchiveScope; workspacePermission?: string; wechatContext?: number; wechatBufferSeconds?: number; wechatPartner?: string; wechatEnabled?: boolean; cottageEnabled?: boolean; qqEnabled?: boolean; computerEnabled?: boolean; desktopEnabled?: boolean; compactAfterReview?: boolean; compactionSwapped?: boolean; consoleSwitchesOnly?: boolean; reviewTime?: string; wakeTime?: string; inboxIgnore?: string[] }
/** Places in the memory block when nothing else is set. */
export const DEFAULT_MEMORY_BLOCK = Object.freeze({ notes: 50, turns: 50 });
export const DEFAULT_MEMORY_TURNS = DEFAULT_MEMORY_BLOCK.notes + DEFAULT_MEMORY_BLOCK.turns;
/** Hours a session stays silent before its next turn re-reads her memory block and prompt (#36); see `runtime.ts`. */
export const DEFAULT_COLD_HOURS = 24, MAX_COLD_HOURS = 720;
/** WeChat group messages read before a mention, and seconds a private image waits for its companions. */
```

**依据 2 · 源码核查**：[src/worldSwitch.ts:125-134](https://github.com/chenkezhen480/dsh-world/blob/2e9475564ff02897a6fdf7d23d9ee5eaa9b2c2f0/src/worldSwitch.ts#L125-L134)

读取旧总数或新独立值。

<details>
<summary>查看原文（10行）</summary>

```text
    memoryTurns,
    setMemoryTurns(turns: number | undefined): void {
      const { memoryTurns: _old, memoryBlock: _limits, ...rest } = settings;
      save(turns === undefined ? rest : { ...rest, memoryTurns: turns });
    },
    memoryBlock: () => settings.memoryBlock ?? settings.memoryTurns ?? DEFAULT_MEMORY_BLOCK,
    setMemoryBlock(limits: MemoryBlockLimits | undefined): void {
      const { memoryBlock: _old, memoryTurns: _total, ...rest } = settings;
      save(limits === undefined ? rest : { ...rest, memoryBlock: { notes: limits.notes, turns: limits.turns } });
    },
```

</details>

**依据 3 · 源码核查**：[src/runtime.ts:407-421](https://github.com/chenkezhen480/dsh-world/blob/2e9475564ff02897a6fdf7d23d9ee5eaa9b2c2f0/src/runtime.ts#L407-L421)

近期材料及 world 来源。

<details>
<summary>查看原文（15行）</summary>

```text
  /** The recall a session starts with: her wiki's catalog first (a map, looked over first), then her notes, then the recent chat. */
  async function freshBlock(session: Session, state: MemoryState): Promise<UserMessage | undefined> {
    // The reads are independent, and the first step waits for all of them.
    const setting = memoryBlock();
    const [allTurns, catalog, notes] = await Promise.all([history.loadRecentTurns(blockTurnLimit(setting), archivedByScope), wikiCatalog(), noteLines()]);
    const shares = blockShares(setting, notes.length);
    const shown = shares.notes ? notes.slice(-shares.notes) : [], turns = allTurns.slice(0, shares.turns);
    const present = new Set(session.deriveMessages().map(message => message.id));
    const rendered = renderHistory(excludePresentMessages(turns, present), config.timeZone, names(), { homeOnly: config.archiveScope === 'home', partnerAccounts: world?.partnerAccounts?.(), lookBack: Boolean(service) });
    const body = [catalog, shown.length && world?.notes ? notesSection(shown, world.notes.file) : undefined, rendered].filter(Boolean).join('\n\n');
    const text = body && inGroup(session) ? `${body}\n\n${GROUP_PRIVACY}` : body;
    // A session entering this workspace can still carry an inherited recall from another world.
    retireMemory(session, state, included(session));
    return text ? createUserMessage({ content: [{ type: 'text', text }], source: { kind: memorySource, form: 'recall', worldId: config.worldId, scope: blockScope } }) : undefined;
  }
```

</details>

**依据 4 · 源码核查**：[src/console/homeApply.ts:67-91](https://github.com/chenkezhen480/dsh-world/blob/2e9475564ff02897a6fdf7d23d9ee5eaa9b2c2f0/src/console/homeApply.ts#L67-L91)

等待空闲并在应用与压缩间分流。

<details>
<summary>查看原文（25行）</summary>

```text
      await abortable(agent.whenIdle(), signal);
      check();
      let entered = false;
      function maintain<T>(task: (agentSignal: AbortSignal) => Promise<T>): Promise<T> {
        try {
          return agent.runMaintenance(async agentSignal => {
            entered = true;
            check();
            agentSignal.throwIfAborted();
            return task(agentSignal);
          });
        } catch (error) {
          throw new ManualCompactionError('busy', '家会话正在执行其他任务', { cause: error });
        }
      }
      try {
        if (!engine) {
          await maintain(async () => deps.refresh(agent.session));
          update({ action, status: 'done', sessionId: agent.id, message: '已应用保存的设置，下轮生效。' });
          return;
        }
        const result = await engine.compactNow({ session: agent.session, options: agent.options,
          runMaintenance: task => maintain(async agentSignal => {
            update({ action, status: 'compacting', sessionId: agent.id });
            const dispose = deps.ctx.on('llm/stream', async function* (request, next) {
```

</details>

#### 缺口

- 未测升级数据、模型容量及记忆正确性。
  **影响**：多读取可能增加调用或输入超窗。
  **进一步探讨**：用虚构事实对照设置更新前后和原话。

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 长会话压缩失败时能否保留原会话？

**研究主题**：功能与机制、工程质量与复用、缺陷与关键质疑

#### 完整回答

工具无关压缩先正常尝试摘要，仅在明确超窗且未取消时分段，依时间顺序合并；分段也可继续拆，超过摘要请求上限或返回无效结果则失败。生成摘要与替换表面分开，写入前需检查选中表面仍稳定，写入后会追加摘要与覆盖范围的检查点。摘要阶段失败不能推出会话已被替换，但源码既有路径也检查失败前可能出现的持久进展，因此不承诺任意写入故障全部原子回滚。

#### 证据与依据

**依据 1 · 源码核查**：[src/compaction.ts:382-405](https://github.com/chenkezhen480/dsh-world/blob/2e9475564ff02897a6fdf7d23d9ee5eaa9b2c2f0/src/compaction.ts#L382-L405)

上限、模型结果检查和超窗异常入口。

<details>
<summary>查看原文（24行）</summary>

```text
    const summaryMessage = (text: string) => createUserMessage({ source: { kind: 'dsh-world-summary-input' }, content: [{ type: 'text', text }] });
    const requestSummary = async (span: Message[], stage?: SummaryStage): Promise<SummaryText> => {
      signal?.throwIfAborted();
      if (++requests > MAX_SUMMARY_REQUESTS) throw new Error('dsh-world: compaction exceeded its summary request limit');
      const instruction = stage === 'merge' ? `${summaryInstruction}\n按时间顺序合并较早和较晚两段摘要。` : summaryInstruction;
      appendPluginRecord(session, 'plugin:dsh-world/compaction-request', { policyVersion: 2, provider, model, maxTokens, instruction, timeContext,
        replayedMessageIds: stage === 'merge' ? [] : span.map(message => message.id), ...(stage === undefined ? {} : { stage }) });
      await this.ctx.sessions.flush(session);
      const request = [
        ...(system ? [system] : []),
        ...(stage === 'fragment' && span[0]?.role === 'assistant' ? [summaryMessage('以下是要整理的一段较早对话。')] : []),
        ...span, summaryMessage(`${instruction}\n\n${timeContext}`),
      ];
      const assembler = new BlockAssembler();
      for await (const chunk of this.ctx.llm.stream({ provider, model, maxTokens, messages: request, ...(header?.tools === undefined ? {} : { tools: [...header.tools] }), toolHistory: session.toolHistory(), sessionId: session.id, purpose: 'compaction', ...(signal === undefined ? {} : { signal }) })) assembler.push(chunk);
      signal?.throwIfAborted();
      usage = combineUsage(usage, assembler.usage);
      const finish = assembler.finish;
      if (finish.kind === 'error' || finish.kind === 'aborted') throw llmError(finish.failure);
      if (finish.kind !== 'stop') throw new Error(`dsh-world: compaction summary truncated or invalid (${finish.kind})`);
      const rawOutput: ContentBlock[] = assembler.blocks();
      const text = rawOutput.flatMap(block => block.type === 'text' ? [block.text.trim()] : []).join(' ').replace(/\s*\r?\n\s*/g, ' ').trim().replace(leadEcho, '').trim();
      if (!text) throw new Error('dsh-world: summarizer returned no paragraph');
      return { text, rawOutput };
```

</details>

**依据 2 · 源码核查**：[src/compaction.ts:407-431](https://github.com/chenkezhen480/dsh-world/blob/2e9475564ff02897a6fdf7d23d9ee5eaa9b2c2f0/src/compaction.ts#L407-L431)

摘要分段合并和最终输出。

<details>
<summary>查看原文（25行）</summary>

```text
    const combine = async ([older, newer]: SummarySplit): Promise<SummaryText> => {
      const left = await summarizeFragment(older);
      const right = await summarizeFragment(newer);
      return requestSummary([summaryMessage(`较早的摘要：${left.text}\n\n较晚的摘要：${right.text}`)], 'merge');
    };
    async function summarizeFragment(span: Message[]): Promise<SummaryText> {
      try { return await requestSummary(span, 'fragment'); }
      catch (error) {
        if (signal?.aborted || !exceedsContextWindow(error)) throw error;
        const parts = splitSummaryMessages(span, estimate);
        if (!parts) throw error;
        return combine(parts);
      }
    }
    let result: SummaryText;
    try { result = await requestSummary(replayed); }
    catch (error) {
      if (signal?.aborted || !exceedsContextWindow(error)) throw error;
      const visible = replayed.filter(message => (message.role === 'user' || message.role === 'assistant') && !injectedSources.has(message.source.kind) && !isTimeContextSource(message.source));
      const parts = splitSummaryMessages(visible, estimate);
      if (!parts) throw error;
      result = await combine(parts);
    }
    const tools = toolsUsed(messages);
    return { summary: [{ type: 'text', text: tools ? `${result.text}\n\n${tools}` : result.text }], rawOutput: result.rawOutput, provider, model, maxTokens, ...(usage ? { usage } : {}) };
```

</details>

**依据 3 · 源码核查**：[src/compactionRegion.ts:138-153](https://github.com/chenkezhen480/dsh-world/blob/2e9475564ff02897a6fdf7d23d9ee5eaa9b2c2f0/src/compactionRegion.ts#L138-L153)

表面变化检查与替换事件。

<details>
<summary>查看原文（16行）</summary>

```text
function assertSelectedSpanStable(deps: RegionDependencies, session: Session, prepared: Prepared): void {
  let current: Selection;
  try { current = validateSurfaceRegion(session, prepared.start, prepared.end); } catch (error) { throw new SurfaceChangedError('compaction: the selected span is no longer a valid replacement target', { cause: error }); }
  if (!isDeepStrictEqual([...current.shadowedSeqs], [...prepared.shadowedSeqs])) throw new SurfaceChangedError('compaction: the selected span changed during summarization');
  if (!isDeepStrictEqual(deps.meter.measure(session).nodes.slice(current.startIdx, current.endIdx + 1), prepared.selectedNodes)) throw new SurfaceChangedError('compaction: the selected span was rewritten during summarization');
}

function commitBody(session: Session, startSeq: SessionSeq, lifecycle: { compactionId: CompactionId; sourceCommandId?: CommandId }, summarized: Summarized): Omit<CompactionResult, 'endSeq'> {
  const { start, end, shadowedSeqs, shadowedTokenCount, summary, rawOutput, provider, model, maxTokens, usage, checkpointMessage } = summarized;
  const { compactionId, sourceCommandId } = lifecycle;
  const command = sourceCommandId === undefined ? {} : { sourceCommandId };
  const summaryEvent = session.append('compaction/summary', {
    compactionId, ...command, summary, rawOutput, shadowedRange: { start, end }, shadowedSeqs: [...shadowedSeqs], shadowedTokenCount, provider, model, maxTokens, ...(usage === undefined ? {} : { usage }),
  });
  session.append('user/message', checkpointMessage, { surfaceOp: { op: 'replace', startSeq: start, endSeq: end }, sourceEventSeqs: [startSeq, summaryEvent.seq, ...shadowedSeqs] });
  return { compactionId, ...command, startSeq, summarySeq: summaryEvent.seq, summary, shadowedRange: { start, end }, shadowedSeqs: [...shadowedSeqs], shadowedTokenCount };
```

</details>

**依据 4 · 源码核查**：[src/compaction.ts:263-282](https://github.com/chenkezhen480/dsh-world/blob/2e9475564ff02897a6fdf7d23d9ee5eaa9b2c2f0/src/compaction.ts#L263-L282)

异常后独立检查替换进度。

<details>
<summary>查看原文（20行）</summary>

```text
      if (failure.code !== CONTEXT_WINDOW_EXCEEDED_CODE || signal.aborted) return next();
      this.overflowAgents.set(agent.session, agent);
      const target = routedTarget(agent.session);
      if (!target) return next();
      const retries = this.overflowRetries.get(agent) ?? 0;
      if (retries >= this.policyFor(target).maxOverflowRetries) return next();
      const generation = agent.session.surface.replaceGeneration;
      let result: CompactionResult | null;
      try { result = await this.compactIfNeeded(agent, 'context-overflow', signal); } catch (error) {
        const message = error instanceof Error ? error.message : String(error);
        if (!signal.aborted && agent.session.surface.replaceGeneration > generation) {
          ctx.logger.warn(`context-overflow compaction failed after durable surface progress: ${message}; retrying from the replacement surface`);
          this.overflowRetries.set(agent, retries + 1);
          return { kind: 'retry' };
        }
        ctx.logger.warn(`context-overflow compaction failed: ${message}; ${signal.aborted ? 'cancellation prevents retry' : 'preserving the original request error'}`);
        return next();
      }
      if (signal.aborted || agent.session.surface.replaceGeneration <= generation) return next();
      if (result) log(result, 'context overflow recovery');
```

</details>

#### 缺口

- 未运行长会话、取消和持久写失败。
  **影响**：回退边界与实际数据存储有关。
  **进一步探讨**：用长合成会话在隔离 profile 检查摘要及替换范围。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 定时提醒到期、送达与停止怎么分辨？

**研究主题**：工程质量与复用、缺陷与关键质疑、依赖、兼容与流程

#### 完整回答

绝对时间需带时区，相对时间至少一分钟；普通相对提醒满 20 分钟且未识别为明确计时时才可能浮动。到期先找到家会话，确认世界及闹钟身份未换才清掉待定闹钟并标记投递，失败时根据仍有效的闹钟保存并安排重试。看见对应 user/message 才确认进入会话，用户看到最终结果还需另验。停止生活线会停止桥、QQ、桌面和小屋，并等待微信关闭及部分维护取消。

#### 证据与依据

**依据 1 · 源码核查**：[src/life/alarm.ts:18-39](https://github.com/chenkezhen480/dsh-world/blob/2e9475564ff02897a6fdf7d23d9ee5eaa9b2c2f0/src/life/alarm.ts#L18-L39)

明确与普通相对提醒的时间规则。

<details>
<summary>查看原文（22行）</summary>

```text
  const draw = Math.random() * 2;
  return draw < 1 ? -(0.08 + draw * 0.07) : 0.08 + (draw - 1) * 0.07;
}
export function resolveAlarmTime(input: { at?: string; after_minutes?: number }, now: Date, timeZone = 'UTC', { note = '', jitter = randomJitter }: { note?: string; jitter?: () => number } = {}): Date {
  if ((input.at === undefined) === (input.after_minutes === undefined)) throw new Error('请只给 at 或 after_minutes 其中一个');
  let target: Date;
  if (input.at !== undefined) {
    if (!/^\d{4}-\d{2}-\d{2}T\d{2}:\d{2}(?::\d{2}(?:\.\d+)?)?(?:Z|[+-]\d{2}:\d{2})$/.test(input.at)) throw new Error(`at 需要 ISO 8601 格式并带时区，例如 ${exampleTime(timeZone)}`);
    target = new Date(input.at);
  } else {
    const minutes = input.after_minutes!;
    if (!Number.isFinite(minutes) || minutes <= 0) throw new Error('after_minutes 必须是正数');
    target = new Date(now.getTime() + minutes * 60_000);
  }
  if (!Number.isFinite(target.getTime())) throw new Error(`无法识别的时间：${input.at ?? input.after_minutes}`);
  if (target.getTime() - now.getTime() < MIN_ALARM_MS) throw new Error('闹钟至少要定在 1 分钟之后');
  if (input.after_minutes !== undefined && input.after_minutes >= 20 && ![clockInNote, durationInNote, timeSensitive, cookingCheck].some(pattern => pattern.test(note))) {
    const adjusted = new Date(target.getTime() + Math.round(input.after_minutes * MIN_ALARM_MS * jitter()));
    if (Number.isFinite(adjusted.getTime())) return adjusted;
  }
  return target;
}
```

</details>

**依据 2 · 源码核查**：[src/life/runtime.ts:349-378](https://github.com/chenkezhen480/dsh-world/blob/2e9475564ff02897a6fdf7d23d9ee5eaa9b2c2f0/src/life/runtime.ts#L349-L378)

到期交接、原身份复核和重试。

<details>
<summary>查看原文（30行）</summary>

```text
  async function send(alarm: Alarm): Promise<void> {
    try {
      // Resolve (or rebuild) the home first: a rebuilt home must still see this alarm as pending.
      const agent = await home.open();
      if (stopped) return;
      if (state.alarm !== alarm) { timer.arm(); return; }
      // Gathered before the alarm leaves the store, so a stop or a new alarm meanwhile keeps this one pending.
      const { alarmContext } = deps;
      const since = lastAlarmAt && Date.parse(lastAlarmAt) < Date.parse(alarm.setAt) ? lastAlarmAt : alarm.setAt;
      const context = await optionalFacts(alarmContext && (() => alarmContext(clock(), agent, since)), 'alarm-facts', '闹钟附加的信息');
      if (stopped) return;
      if (state.alarm !== alarm || agent.id !== state.homeSessionId) { timer.arm(); return; }
      // Cleared before steering, so a turn that ends quickly already sees "no alarm" and gets the fallback.
      delete state.alarm;
      const now = clock();
      const text = wakeText(alarm, now, timeZone, wake(), alarmMessages(), templateValues());
      const facts = typeof context === 'string' ? context : context?.text;
      const quiet = alarm.source === 'plan' && typeof context === 'object' && context.quiet;
      const message = lifeMessage(facts ? `${text}\n\n${facts}` : text, { alarmWake: true, ...(quiet ? { quietWake: true } : {}) });
      expect(agent, message, '闹钟', alarm.at, alarm.source, { alarm }, now, typeof context === 'object' ? context.silentCheck : undefined);
      await sendWake(agent, message, typeof context === 'object' ? context.commit : undefined);
    } catch (error) {
      ctx.logger.error(error);
      if (stopped) return;
      settle();
      if (state.alarm && state.alarm !== alarm) { record(() => store.write(state)); faults.set('delivery', `闹钟送达失败：${errorText(error)}`); timer.arm(); return; }
      state.alarm = alarm;
      record(() => store.write(state));
      faults.set('delivery', `闹钟送达失败，${timer.failed()} 分钟后重试：${errorText(error)}`);
      return;
```

</details>

**依据 3 · 源码核查**：[src/life/runtime.ts:565-580](https://github.com/chenkezhen480/dsh-world/blob/2e9475564ff02897a6fdf7d23d9ee5eaa9b2c2f0/src/life/runtime.ts#L565-L580)

已进入会话与未开始的状态分流。

<details>
<summary>查看原文（16行）</summary>

```text
        turnEvent(event);
        if (event.type === 'assistant/message' && event.data.usage) spent(event.data.usage, event.data.message.source.model, event.data.message.content.flatMap(block => block.type === 'tool-call' ? [block.name] : []));
        if (event.type === 'user/message' && event.data.source.kind === 'user') alarmTurn.partnerSpoke();
        // Before the fallback below, so a word whose turn never ran goes back first.
        const pending = state.delivering;
        if (pending?.sessionId === session.id) {
          if (event.type === 'user/message' && event.data.id === pending.messageId) {
            if ('alarm' in pending.job) alarmTurn.rang();
            if (pending.source === 'review') reviewCheckSession = session.id;
            confirmed();
          }
          else if (event.type === 'turn/end') {
            const agent = ctx.agents.get(session.id);
            if (!agent || !queued(agent, pending.messageId)) neverRan(`那一轮没开始就结束了（${event.data.reason.kind}）`);
          }
        }
```

</details>

**依据 4 · 源码核查**：[src/index.ts:533-552](https://github.com/chenkezhen480/dsh-world/blob/2e9475564ff02897a6fdf7d23d9ee5eaa9b2c2f0/src/index.ts#L533-L552)

按配置启动和停止可选运行域。

<details>
<summary>查看原文（20行）</summary>

```text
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

#### 缺口

- 未测实际交接、过期和跨会话并发。
  **影响**：计划发生和用户可见可能有差距。
  **进一步探讨**：用无副作用提醒对照预定、投递、会话进入和停止。

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 怎样隔离会话和可选渠道再试用？

**研究主题**：采用判断、效果与总成本、新假设与验证

#### 完整回答

个人角色维护者宜用独立 profile 与虚构原话，先验证保存或调整独立份额，再测试一个本地提醒和应用设置后保留旧会话。与人物笔记和普通计时器比对找回原话、有效提醒和干预时间。外部 QQ、微信、桌面与桥等另有授权和运行状态，本试验关闭。若召回不准确、提醒重复或不能确认停止，继续用手写笔记和普通计时器。

#### 证据与依据

**依据 1 · 源码核查**：[src/index.ts:533-552](https://github.com/chenkezhen480/dsh-world/blob/2e9475564ff02897a6fdf7d23d9ee5eaa9b2c2f0/src/index.ts#L533-L552)

外部模块启停边界。

<details>
<summary>查看原文（20行）</summary>

```text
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

**依据 2 · 源码核查**：[src/runtime.ts:407-421](https://github.com/chenkezhen480/dsh-world/blob/2e9475564ff02897a6fdf7d23d9ee5eaa9b2c2f0/src/runtime.ts#L407-L421)

可对照载入的原话和来源。

<details>
<summary>查看原文（15行）</summary>

```text
  /** The recall a session starts with: her wiki's catalog first (a map, looked over first), then her notes, then the recent chat. */
  async function freshBlock(session: Session, state: MemoryState): Promise<UserMessage | undefined> {
    // The reads are independent, and the first step waits for all of them.
    const setting = memoryBlock();
    const [allTurns, catalog, notes] = await Promise.all([history.loadRecentTurns(blockTurnLimit(setting), archivedByScope), wikiCatalog(), noteLines()]);
    const shares = blockShares(setting, notes.length);
    const shown = shares.notes ? notes.slice(-shares.notes) : [], turns = allTurns.slice(0, shares.turns);
    const present = new Set(session.deriveMessages().map(message => message.id));
    const rendered = renderHistory(excludePresentMessages(turns, present), config.timeZone, names(), { homeOnly: config.archiveScope === 'home', partnerAccounts: world?.partnerAccounts?.(), lookBack: Boolean(service) });
    const body = [catalog, shown.length && world?.notes ? notesSection(shown, world.notes.file) : undefined, rendered].filter(Boolean).join('\n\n');
    const text = body && inGroup(session) ? `${body}\n\n${GROUP_PRIVACY}` : body;
    // A session entering this workspace can still carry an inherited recall from another world.
    retireMemory(session, state, included(session));
    return text ? createUserMessage({ content: [{ type: 'text', text }], source: { kind: memorySource, form: 'recall', worldId: config.worldId, scope: blockScope } }) : undefined;
  }
```

</details>

**依据 3 · 源码核查**：[src/console/homeApply.ts:114-129](https://github.com/chenkezhen480/dsh-world/blob/2e9475564ff02897a6fdf7d23d9ee5eaa9b2c2f0/src/console/homeApply.ts#L114-L129)

面板动作可等待或取消。

<details>
<summary>查看原文（16行）</summary>

```text
  return {
    snapshot: () => state,
    /** Failures, including a missing engine, arrive later as the `failed` state. */
    request(action: HomeAction): string | undefined {
      if (pending) return state.action === action ? undefined : '家会话已有操作在排队或执行，请稍候';
      controller = new AbortController();
      const { signal } = controller;
      update({ action, status: 'waiting' });
      const description = action === 'apply' ? '应用设置' : '压缩家会话';
      pending = run(action, controller).catch(error => {
        const cancelled = signal.reason === stopped;
        update({ ...state, action, status: cancelled ? 'cancelled' : 'failed', message: cancelled ? `已取消${description}。` : `${description}失败：${failureText(signal.aborted ? signal.reason : error)}` });
      }).finally(() => { controller = undefined; pending = undefined; });
      return undefined;
    },
    async cancel(): Promise<void> { controller?.abort(stopped); await pending; },
```

</details>

#### 缺口

- 没有真实渠道、宿主及费效验证。
  **影响**：当前只支持静态判断。
  **进一步探讨**：以单条虚构事实和无副作用提醒做原生对照。

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)
