# DSH Auto Continue

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

源码版本：[5244f8f](https://github.com/HsiangNianian/dsh-auto-continue/tree/5244f8f801bda86a8d94aa674e871e0bd312546a)

<!-- BEGIN META -->
[![GitHub ★ 215](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=215&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/HsiangNianian/dsh-auto-continue) [![npm 30d 16,277](https://img.shields.io/static/v1?label=npm+30d&message=16%2C277&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-client-auto-continue) [![最新发布 2026-11-26](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-26&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-client-auto-continue)
<!-- END META -->

> **功能**：在 DSH 会话中对可恢复中断发出受条件限制的继续消息，并提供按会话设定的循环和恢复模式。

> **亮点**：将暂时故障的识别、预算和单独会话状态接入宿主继续路径，并保留对人工暂停的检查。[Q01](#research-q01) [Q02](#research-q02)

> **主要限制**：工具护栏只是继续消息中的核对要求，任务完成标记也只反映模型输出。终态与停用都需回读宿主和实际目标系统。[Q02](#research-q02) [Q03](#research-q03)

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
  - [Q01 · 断线后恢复相对人工发送继续具体改变哪一步？](#detail-section-11)
  - [Q02 · 为何 0.22.0 的完成标记和手工暂停仍须核对？](#detail-section-12)
  - [Q03 · 护栏如何区别既有动作，关闭开关是否回滚在途工作？](#detail-section-13)
  - [Q04 · 怎样观察恢复能否减少返工而不为未知副作用承担风险？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：长时间用 DSH 处理只读工程任务的用户遇到暂时中断时，希望在保留人工停止和业务验收的前提下减少手工续写。[Q01](#research-q01)

人工读取失败原因和目标结果后才决定续写，是未确认外部状态时的直接替代办法。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 故障恢复 | 按状态发送同会话继续 | 受冷却和模式约束 |
| 暂停及完成标记 | 控制后续循环 | 标记不能证明研究或业务结论 |
| 工具状态提示 | 给未知外部结果留出人工确认 | 不是 API 幂等 |
| 网页设置 | 按会话调整模式 | 无法回滚已执行操作 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| DSH agents、会话事件和 Web 服务 | 是 | 订阅状态和续写 | 引擎无法接线 |
| 可读历史 | 仅重启回放 | 重建预算和用户停止状态 | 跳过或降级 |
| 相关模型及网络 | 仅成功执行 | 继续原会话 | 网络检查无法确认供应商 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 配置 | 观察默认故障恢复，保持试验只读 | 明确不启用不需要的循环能力 |
| 核对 | 看事件与外部实际状态 | 继续消息不能充当业务回执 |
| 退出 | 关闭会话续跑，人工查在途回合 | 保留已执行与未知动作的记录 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次 | 依赖和历史读取未量化 | 核对模式与停用方式 | 需匹配宿主 |
| 持续 | 重复模型调用和回放开销未测 | 审阅继续与失败状态 | 目标副作用需另查 |
| 恢复 | 重复任务的损失未知 | 确认在途回合，按外部结果决定 | 开关只控制后续发送 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 故障协调 | 预算、冷却与发送门槛 | 恢复比例 |
| 等待与停止 | 会话暂停、完成标记 | 真实任务完成 |
| 护栏提示 | 区分已知已完成和未知 | 能否减少重复副作用 |

> **思考**：工具护栏只是继续消息中的核对要求，任务完成标记也只反映模型输出。终态与停用都需回读宿主和实际目标系统。[Q02](#research-q02) [Q03](#research-q03)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：将暂时故障的识别、预算和单独会话状态接入宿主继续路径，并保留对人工暂停的检查。[Q01](#research-q01) [Q02](#research-q02)

用户停止的目标状态和消息恢复分别检查，限额和标记也有不同的状态生命周期。实际回退需结合持久记录。[Q02](#research-q02)

<a id="detail-section-5"></a>

### 1.4 主要限制

工具护栏只是继续消息中的核对要求，任务完成标记也只反映模型输出。终态与停用都需回读宿主和实际目标系统。[Q02](#research-q02) [Q03](#research-q03)

<a id="detail-section-6"></a>

### 1.5 使用建议

只观察隔离的只读会话。外部结果不清、出现重复恢复或用户停止后仍有在途工作时，转回人工核对。[Q04](#research-q04)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定源码支持发送门槛、模式和新版停止条件。没有执行真实宿主、外部工具或模型恢复。

- 已检查：作者 README、包清单、源码路径 src/shared/core.ts、src/host/engine.ts、src/host/connectivity.ts、README.zh.md、src/index.ts 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：完成固定版本从 0.17.3 的宿主与配置变化对照，未重现宿主故障、联网执行和带实际副作用的操作。
- 下一步：在获准测试环境用已知任务状态与只读故障样本对比人工恢复，按完成条件验收而非只认插件通知。

**分析版本**

- **仓库**：[HsiangNianian/dsh-auto-continue](https://github.com/HsiangNianian/dsh-auto-continue)
- **版本号**：0.22.0（[固定提交 5244f8f](https://github.com/HsiangNianian/dsh-auto-continue/tree/5244f8f801bda86a8d94aa674e871e0bd312546a)）
- **版本日期**：2026-12-01（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

可将停止原因、已发送状态和外部结果未知分别呈现，验证是否降低用户误认为上一步已完成后再尝试的概率。[Q04](#research-q04)

在获准测试环境用已知任务状态与只读故障样本对比人工恢复，按完成条件验收而非只认插件通知。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .mjs | source | 5 | 533 | 422 | 68 | — |
| .md | source | 22 | 2736 | — | — | 33494 |
| .js | source | 2 | 13156 | 12269 | 976 | — |
| .tsx | source | 6 | 947 | 818 | 75 | — |
| .ts | source | 13 | 6655 | 5329 | 1029 | — |
| .mjs | test | 34 | 9587 | 8504 | 586 | — |

</details>

**活跃度**

[![Issue 未关闭 4](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=4&color=737b86&logo=github)](https://github.com/HsiangNianian/dsh-auto-continue/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 10](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=10&color=737b86&logo=github)](https://github.com/HsiangNianian/dsh-auto-continue/issues?q=is%3Aissue+created%3A2026-11-04T03%3A19%3A25.364Z..2026-12-04T03%3A19%3A25.364Z) [![近30天关闭 6](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=6&color=737b86&logo=github)](https://github.com/HsiangNianian/dsh-auto-continue/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-04T03%3A19%3A25.364Z..2026-12-04T03%3A19%3A25.364Z)



统计日期：2026-12-04。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：失联、截断或自动循环时，插件怎样尊重暂停意图，并在不清楚外部回执时保留核对边界？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 断线后恢复相对人工发送继续具体改变哪一步？

**研究主题**：场景与需求、贡献与相对优势、功能与机制、依赖、兼容与流程

#### 完整回答

目标用户是在 Web 中反复做只读、可复核工作而偶尔遇到网络失败的开发者。默认只恢复故障，不把正常完成的回合变成循环，子代理和 goal 恢复另有开关。实际发送前复核暂停、会话模式和冷却预算。引擎记录本次尝试，再把插件构造的消息经 agent.followup 送给当前会话，随后将它列为等待恢复判断；发出提醒不证明模型或前一个动作有结果。网络类中断的探测检查网络接口、代理或公共名称解析，它给出本机连通线索，不能确认具体模型服务凭证与可用性。相较用户看见报错后自己发送，增量是宿主会话级的恢复调度和可追踪尝试。

#### 证据与依据

**依据 1 · 源码核查**：[src/shared/core.ts:206-242](https://github.com/HsiangNianian/dsh-auto-continue/blob/5244f8f801bda86a8d94aa674e871e0bd312546a/src/shared/core.ts#L206-L242)

默认故障恢复、冷却与次数限制，正常回合循环和子代理默认关闭。

<details>
<summary>查看原文（37行）</summary>

```text
export const DEFAULT_CONFIG: AutoContinueConfig = {
  locale: 'en',
  ...LOCALIZED_TEXT_DEFAULTS.en,
  usePluginSource: false,
  resumeSilentTurns: true,
  resumeSubagentSessions: false,
  resumeCompletedTurns: false,
  continueTextLoop: '',
  guardTools: true,
  graceMs: 3000,
  cooldownMs: 20000,
  maxConsecutive: 3,
  scanOnBoot: true,
  scanLimit: 8,
  freshMs: 15 * 60 * 1000,
  verbose: true,
  classify: true,
  retryableErrorPatterns: '',
  backoffFactor: 2,
  backoffMaxMs: 300000,
  notify: false,
  paused: false,
  sessionModes: {},
  showComposerToggle: true,
  loopGuard: true,
  loopShortChars: 40,
  loopWindowMs: 30000,
  loopShortCount: 12,
  loopRepeatText: 4,
  loopToolRepeat: 5,
  resumeInterruptedChildren: false,
  resumeGoals: false,
  resumePausedGoals: false,
  pauseWhenOffline: true,
  offlineCheckMs: 15000,
  loopMaxIterations: 0,
  loopStopMarker: '',
```

</details>

**依据 2 · 源码核查**：[src/host/engine.ts:2130-2165](https://github.com/HsiangNianian/dsh-auto-continue/blob/5244f8f801bda86a8d94aa674e871e0bd312546a/src/host/engine.ts#L2130-L2165)

发送前重新查模式、暂停和预算。

<details>
<summary>查看原文（36行）</summary>

```text
    const manualResume = force && reason === MANUAL_NOTIFICATION_REASON;
    if (reason.endsWith(':silent') && !config.resumeSilentTurns) return;
    // 宽限期内循环被关闭: 发送前必须重新检查开关, 与 :silent 恢复同样处理。
    // 否则「关掉循环」后仍会多发出一次续跑。
    if (isLoopReason(reason) && !config.resumeCompletedTurns) return;
    // Direct sends (notifications) must respect the setting and the inherited
    // mode even though they bypass the paused flag below.
    if (this.isSubagentSession(sessionId) && !this.subagentRecoveryEnabled(sessionId)) {
      const parent = this.parentOf(sessionId);
      if (parent !== undefined && parent !== '' && this.ctx.agents.get(parent) === undefined) {
        // Lineage is known but the parent is offline: keep the failure so the
        // hand-off can be delivered once the main conversation is live again.
        this.deferHandoff(parent, sessionId, this.handoffText(sessionId, reason));
      }
      return;
    }
    if (config.paused && !manualResume) {
      this.log(`跳过 ${sessionId}(${reason}): 自动继续已暂停`);
      return;
    }
    if (!manualResume && Date.now() < this.effectivePauseUntil(sessionId)) {
      this.log(`跳过 ${sessionId}(${reason}): 会话暂停中`);
      return;
    }
    // 冷却(自适应退避)与连续上限; 通知按钮的强制续跑不受约束
    if (!force && Date.now() - state.lastAttemptAt < this.cooldownFor(state)) {
      this.log(`跳过 ${sessionId}(${reason}): 处于冷却期`);
      return;
    }
    if (!force && state.consecutive >= config.maxConsecutive) {
      this.log(`跳过 ${sessionId}(${reason}): 已连续自动继续 ${state.consecutive} 次, 等待用户介入或成功回合`);
      return;
    }
    // 模板填充: continueText 可含 {code}/{message}/{status}/{tool}/{turn}/{errorCount}/{sessionTitle}/{elapsed} 占位符
    const template = this.templateFor(config, reason);
    const text = this.buildContinueText(config, state, template);
```

</details>

**依据 3 · 源码核查**：[src/host/engine.ts:2184-2217](https://github.com/HsiangNianian/dsh-auto-continue/blob/5244f8f801bda86a8d94aa674e871e0bd312546a/src/host/engine.ts#L2184-L2217)

状态核对、followup 与待确认恢复标记。

<details>
<summary>查看原文（34行）</summary>

```text
    const heldGoal = resumesInterruption ? this.heldGoalPhase(agent, config) : undefined;
    if (heldGoal !== undefined) {
      state.recovering = false;
      this.log(`跳过 ${sessionId}(${reason}): goal 处于 ${heldGoal}, 不替用户续跑`);
      return;
    }
    state.lastAttemptAt = Date.now(); // 先记账: 无论成败, 本次尝试都进入冷却
    try {
      const message = createUserMessage({
        content: [{ type: 'text', text }],
        source: { kind: config.usePluginSource ? AUTO_CONTINUE_SOURCE_KIND : 'user' },
      });
      // `followup` may publish the matching session event synchronously.
      trackPendingEcho(state, message.id);
      if (agent.inbox.nextTurn.length > 0) this.prioritizedFollowups.add(message.id);
      try {
        agent.followup(message);
      } catch (error) {
        forgetPendingEcho(state, message.id);
        throw error;
      } finally {
        this.prioritizedFollowups.delete(message.id);
      }
      const now = Date.now();
      // The continuation is on the wire: the session is recovering itself until a
      // successful turn ends or the user intervenes. Child hand-offs read this.
      state.recovering = true;
      // 续跑已发出: 被重启失活的 goal 需要在这里重新武装, 否则续跑消息会跑但
      // goal 的自动继续轮不会转起来(disarm 是宿主卸载驱动的正常动作)。
      this.rearmGoal(sessionId, config);
      // 自主循环的成功续跑不计入连续上限: 上限只约束失败(网络中断等)。
      if (reason !== LOOP_COMPLETED_REASON) state.consecutive += 1;
      if (isLoopReason(reason)) state.loopIterations += 1;
      state.pendingRecoveryAt = now; // 等待窗口内的下一个回合结束来判定恢复结果
```

</details>

**依据 4 · 源码核查**：[src/host/connectivity.ts:41-54](https://github.com/HsiangNianian/dsh-auto-continue/blob/5244f8f801bda86a8d94aa674e871e0bd312546a/src/host/connectivity.ts#L41-L54)

连通性信号为宿主网络和 DNS。

<details>
<summary>查看原文（14行）</summary>

```text
/** Host-side connectivity check: a non-loopback interface plus one resolvable public name. */
export const probeConnectivity: ConnectivityProbe = async () => {
  if (!hasExternalInterface()) return false;
  if (usesExplicitProxy()) return true;
  return new Promise<boolean>((resolve) => {
    let pending: number = PROBE_HOSTS.length;
    for (const host of PROBE_HOSTS) {
      lookupWithin(host, PROBE_TIMEOUT_MS).then(
        () => resolve(true),
        () => { pending -= 1; if (pending === 0) resolve(false); },
      );
    }
  });
};
```

</details>

#### 缺口

- 未在真实宿主复现服务超时和公共可解析但 provider 仍不可用的情况
  **影响**：不能认为网络探测能替代供应商状态或节省固定时间
  **进一步探讨**：在既有日志和临时只读会话上核对两类故障的恢复判断

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 为何 0.22.0 的完成标记和手工暂停仍须核对？

**研究主题**：工程质量与复用、缺陷与关键质疑

#### 完整回答

自主循环为显式开启的不同流程。新完成标记默认空，只有模型在可见文本中的独立行写入目标且不在代码围栏时，匹配的完成回合才锁存停止。用户介入或重新开启又会把这一会话内的停止和轮数状态重置；这属于进程内状态，标记本身与业务结果无独立核对。用户近次手工停止过 goal 时，发布说明和现有 rearm 分支表明插件会读会话事件以避免代用户重新启用；故障回合续写和目标循环仍是两件事。启动冷读取依赖已保存历史与时间窗，无法读取的历史不会完整恢复。应区分完成标记命中、目前还未发、以及用户任务验收三类状态。

#### 证据与依据

**依据 1 · 源码核查**：[src/host/engine.ts:158-175](https://github.com/HsiangNianian/dsh-auto-continue/blob/5244f8f801bda86a8d94aa674e871e0bd312546a/src/host/engine.ts#L158-L175)

完成标记解析只接收围栏外整行。

<details>
<summary>查看原文（18行）</summary>

````text
 * The completion marker counts only when the model writes it as a line of its
 * own, outside a fenced code block. Content the agent reads could otherwise be
 * echoed back verbatim — a quoted marker in prose or in a fenced snippet must
 * not be able to end the loop before the work is done.
 */
export function stopMarkerReported(text: string, marker: string): boolean {
  const wanted = marker.trim();
  if (wanted === '') return false;
  let fenced = false;
  for (const raw of text.split(/\r?\n/)) {
    const line = raw.trim();
    if (line.startsWith('```') || line.startsWith('~~~')) {
      fenced = !fenced;
      continue;
    }
    if (!fenced && line === wanted) return true;
  }
  return false;
````

</details>

**依据 2 · 源码核查**：[src/host/engine.ts:1494-1519](https://github.com/HsiangNianian/dsh-auto-continue/blob/5244f8f801bda86a8d94aa674e871e0bd312546a/src/host/engine.ts#L1494-L1519)

正常回合循环及标记停止条件。

<details>
<summary>查看原文（26行）</summary>

```text
        if (reasonKind === 'completed') {
          // Only observed visible output proves recovery; no-op and unknown
          // turns must not erase the retry budget or count as successful.
          // 自主循环的例外只在于「是否续跑」, 不在于「是否清零预算」: 循环对每个
          // completed 回合都强制续跑, 但失败预算依旧只在可见输出时清零, 否则
          // 空回合/未观察到的回合会不断抹掉连续计数, 令连续上限永远无法生效。
          if (this.sessionConfig(sessionId).resumeCompletedTurns) {
            if (turnOutput === 'visible') {
              state.consecutive = 0;
              state.recovering = false;
              state.lastFailure = undefined;
              this.noteRecovery(sessionId, 'completed');
            }
            // 模型在可见文本里写了完成标记: 这是唯一的「任务已完成」信号。
            // 停下后本会话不再续跑, 直到用户发消息或重新开启循环。
            if (!state.loopStopped && turnStopMarker !== '' && markerStillApplies && stopMarkerReported(turnVisibleText, turnStopMarker)) {
              state.loopStopped = true;
              this.log(`自主循环: 回合文本命中完成标记, 停止继续 ${sessionId}`);
              const config = this.sessionConfig(sessionId);
              if (config.notify) {
                const copy = NOTICE_COPY[config.locale];
                this.notify(sessionId, copy.loopDoneTitle, copy.loopDoneBody(sessionId), this.notifyOptions(sessionId, config.locale));
              }
            }
            if (state.loopStopped) break;
            this.schedule(sessionId, LOOP_COMPLETED_REASON, true);
```

</details>

**依据 3 · 源码核查**：[src/host/engine.ts:2258-2272](https://github.com/HsiangNianian/dsh-auto-continue/blob/5244f8f801bda86a8d94aa674e871e0bd312546a/src/host/engine.ts#L2258-L2272)

手工介入后的会话内重置和独立循环上限。

<details>
<summary>查看原文（15行）</summary>

```text
  private resetLoopIterations(state: SessionState): void {
    state.loopIterations = 0;
    state.loopCapNotified = false;
    // 用户介入或重新开启循环: 解除完成标记造成的停止, 并让进行中回合的标记失效。
    state.loopStopped = false;
    state.loopEpoch += 1;
  }

  /** 自主循环轮数上限: 触顶后静默停下, 每次触顶只提示一次。 */
  private loopCapReached(sessionId: SessionId, state: SessionState, config: AutoContinueConfig): boolean {
    const cap = config.loopMaxIterations;
    if (cap <= 0 || state.loopIterations < cap) return false;
    if (!state.loopCapNotified) {
      state.loopCapNotified = true;
      this.log(`自主循环已续跑 ${state.loopIterations} 轮, 达到上限 ${cap}, 停止 ${sessionId}; 用户发消息或重新开启循环后重新计数`);
```

</details>

**依据 4 · 源码核查**：[src/host/engine.ts:3029-3059](https://github.com/HsiangNianian/dsh-auto-continue/blob/5244f8f801bda86a8d94aa674e871e0bd312546a/src/host/engine.ts#L3029-L3059)

重新武装 goal 前处理手工停止条件。

<details>
<summary>查看原文（31行）</summary>

```text
  private rearmGoal(sessionId: SessionId, config: AutoContinueConfig): void {
    if (!config.resumeGoals) return;
    const goals = this.goals();
    if (goals === undefined) return;
    const agent = this.ctx.agents.get(sessionId);
    if (agent === undefined) return;
    try {
      const view = goals.get(agent);
      if (view === undefined) return;
      // 宿主的 view() 不带 ref 字段, 而 resume() 用 revision 做 CAS 校验(expectCurrent):
      // 只带 id 必定抛 GOAL_STALE_REVISION 被这里 catch 成一行日志 —— 等于开关失效。
      // 缺 revision 时 fail closed, 不猜。
      const revision = view.revision;
      if (revision === undefined) {
        this.log(`会话 ${sessionId}: goal 视图缺 revision, 跳过重新武装(宿主会拒绝无 revision 的 resume)`);
        return;
      }
      const ref: GoalRefLike = view.ref ?? { id: view.id, revision };
      if (view.phase === 'active' && view.activation === 'disarmed') {
        if (goalStoppedByUser(snapshotSessionEvents(agent.session))) {
          this.log(`会话 ${sessionId}: goal 是用户停下的, 不重新武装(等用户自己恢复)`);
          return;
        }
        goals.resume(agent, ref);
        this.log(`会话 ${sessionId}: goal 被重启失活, 已重新武装`);
        return;
      }
      if (view.phase === 'paused' && config.resumePausedGoals) {
        goals.resume(agent, ref);
        this.log(`会话 ${sessionId}: 已恢复被暂停的 goal`);
      }
```

</details>

**依据 5 · 作者声明**：[README.zh.md:347-349](https://github.com/HsiangNianian/dsh-auto-continue/blob/5244f8f801bda86a8d94aa674e871e0bd312546a/README.zh.md#L347-L349)

说明冷读失败、历史范围和预算。

```text
**无法读取的会话。** 启动扫描时如果某个会话的历史读不出来，会跳过它并记录错误，其他会话照常恢复([#58](https://github.com/HsiangNianian/dsh-auto-continue/issues/58))。修复后在扫描时间窗内重启 DSH 即可重试。

**冷读配额。** 已存储的会话要按整份日志裁决，所以扫描为每个会话解码一次完整历史。为了不让会话很多的环境把宿主堆打满，一个宿主实例最多冷读 32 个会话日志，最近活动过的优先。顺序取自投影检查点缓存(`timeContext.lastMessageTime`，其次 `sessionListMetadata.lastPromptAt`)，没有检查点时按会话创建时间。每个会话只计一次，读取重试不重复扣配额。每次启动的顺序都一样，所以超出配额的会话是被跳过而不是排队等下次：它们是最久没有活动的那些，新鲜窗口(默认 15 分钟)对它们几乎总是早已过去。检查点只会落后于日志、不会超前，因此只用来排序：是否新鲜仍然由日志尾部的事件决定。
```

#### 缺口

- 没有复测新标记与并发用户消息、宿主重启的组合
  **影响**：不能将标记作为持久任务完成或安全自动退出确认
  **进一步探讨**：用人工停止、真实输出及伪完成文字的区分来回读宿主事件

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 护栏如何区别既有动作，关闭开关是否回滚在途工作？

**研究主题**：功能与机制、缺陷与关键质疑、效果与总成本

#### 完整回答

引擎按最近工具状态处理待定或已成功的调用，在跟进消息加上相应的核对提示；未知结果须先读外部状态，已成功提示不要重做，普通失败没有同样附加提示。该逻辑生成的仍然是一条模型可读消息，无法为外部 API 强制幂等，也无法拿到缺失回执。对于等待用户答复的工具走另一模板，让普通“继续”不混充人类答案。切换会话模式通过宿主 settings 写入并通知已运行引擎，对待发消息做取消与发送前再检查。关闭开关不回滚正在运行的回合或已经发生的外部操作，失效判断需由用户按目标系统读回。

#### 证据与依据

**依据 1 · 源码核查**：[src/host/engine.ts:2349-2386](https://github.com/HsiangNianian/dsh-auto-continue/blob/5244f8f801bda86a8d94aa674e871e0bd312546a/src/host/engine.ts#L2349-L2386)

根据最近工具状态拼接文本提示，问答模板另行处理。

<details>
<summary>查看原文（38行）</summary>

```text
  /**
   * 组装本次续跑消息: 模板填充 + 幂等护栏。
   * 护栏依据上一步工具调用的执行状态附加指引, 防止重跑副作用操作:
   * - 结果未确认(可能已部分执行)→ 提示先确认状态、不要重复执行
   * - 已确认成功 → 提示已完成、不要重复执行
   * - 已失败 → 不加护栏(重试工具本来就是目的)
   */
  private buildContinueText(
    config: AutoContinueConfig,
    state: SessionState,
    template: string,
  ): string {
    const guard = this.currentGuard(state);
    // An unanswered question gets its own text, without the guard note: "continue" would answer it.
    const unanswered = (guard.kind === 'pending' || guard.kind === 'failed') && guard.tool === ASK_USER_QUESTION_TOOL;
    let text = fillTemplate(unanswered ? config.continueTextQuestion : template, {
      facts: state.lastFailure,
      tool: state.tools.lastTool(),
      turn: state.lastTurn,
      errorCount: state.consecutive + 1,
      elapsedMs: state.lastFailureAt > 0 ? Date.now() - state.lastFailureAt : undefined,
    });
    if (unanswered || !config.guardTools) return text;
    if (guard.kind === 'pending') {
      text += ` ${fillTemplate(config.guardPendingText, { tool: guard.tool, result: guard.result })}`;
    } else if (guard.kind === 'done') {
      text += ` ${fillTemplate(config.guardDoneText, { tool: guard.tool, result: guard.result })}`;
    }
    return text;
  }

  /** 上一步工具调用的护栏状态(实时路径, 由 mux 帧维护)。 */
  private currentGuard(state: SessionState): {
    kind: 'none' | 'pending' | 'done' | 'failed';
    tool?: string;
    result?: string;
  } {
    return state.tools.guard();
```

</details>

**依据 2 · 源码核查**：[src/index.ts:293-303](https://github.com/HsiangNianian/dsh-auto-continue/blob/5244f8f801bda86a8d94aa674e871e0bd312546a/src/index.ts#L293-L303)

会话模式修改持久化后通知引擎。

<details>
<summary>查看原文（11行）</summary>

```text
              const settings = writableSettings();
              if (settings === undefined) {
                res.writeHead(503, { 'content-type': 'application/json' });
                res.end(JSON.stringify({ ok: false }));
                return;
              }
              // Path mutations preserve choices written concurrently by other tabs.
              await settings.mutate(AUTO_CONTINUE_NS, [{ op: 'set', path: ['sessionModes', sessionId], value: mode }]);
              runner.configurationChanged();
              res.writeHead(200, { 'content-type': 'application/json' });
              res.end(JSON.stringify({ ok: true, sessionId, mode }));
```

</details>

**依据 3 · 源码核查**：[src/host/engine.ts:841-853](https://github.com/HsiangNianian/dsh-auto-continue/blob/5244f8f801bda86a8d94aa674e871e0bd312546a/src/host/engine.ts#L841-L853)

配置变化取消未发送恢复。

<details>
<summary>查看原文（13行）</summary>

```text
  configurationChanged(): void {
    if (this.disposed) return;
    for (const [sessionId, state] of this.states) {
      const config = this.sessionConfig(sessionId);
      // 循环由关到开视为一次新的授权: 轮数上限重新计数。
      if (config.resumeCompletedTurns && state.loopEnabled === false) this.resetLoopIterations(state);
      state.loopEnabled = config.resumeCompletedTurns;
      if (config.paused || (isLoopReason(state.pendingReason ?? '') && !config.resumeCompletedTurns)) {
        this.cancelPending(sessionId, '会话模式或全局设置已更改');
      }
    }
    this.emitState();
  }
```

</details>

**依据 4 · 作者声明**：[README.zh.md:156-170](https://github.com/HsiangNianian/dsh-auto-continue/blob/5244f8f801bda86a8d94aa674e871e0bd312546a/README.zh.md#L156-L170)

作者说明关闭待发动作与在途回合的界限。

<details>
<summary>查看原文（15行）</summary>

```text
故障恢复默认开启，不需要额外设置。

### 会话模式

输入框旁的 **自动继续** 开关只作用于当前会话，旁边的菜单用来选择模式：

| 模式 | 行为 |
| --- | --- |
| 跟随默认 | 使用设置里的 **默认会话模式**(未修改时为仅故障恢复) |
| 关闭 | 这个会话不自动发消息，循环守卫也不打断 |
| 仅故障恢复 | 恢复错误、输出超限、无输出回合和重启中断；正常完成的回合不动 |
| 自主循环 | 每次正常完成后也继续，使用自主循环的继续文本 |

关掉开关即选择“关闭”，再打开即回到“跟随默认”。选择会立即保存在宿主上(`sessionModes`)，在标签页之间同步，重启后依然有效。把会话切到“关闭”会取消所有待发送的继续消息，但不会中断正在运行的回合。

```

</details>

#### 缺口

- 未独立核对不同宿主的操作回执和改配置时序
  **影响**：不能许诺停止后无副作用或避免重复
  **进一步探讨**：同一只读任务比较取消前后的会话日志与外部目标，无真实写操作

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 怎样观察恢复能否减少返工而不为未知副作用承担风险？

**研究主题**：新假设与验证、采用判断

#### 完整回答

保留原生手工恢复作为基线，先选择隔离的只读测试会话，不开启自主循环、子代理或 goal 自动重启。将一轮已知临时失败和一个真实已完整返回的回合做对照，通过日志核对是否只添加符合条件的续写。研究假设是把用户停止后仍需确认的动作与工具返回分开列出，可能减少人把“已继续”误当作“已经完成”的次数。若重复消息、模型仍尝试不明确的外部操作或关闭后仍出现待发送行为，应退出并转人工。收益测量同时记录可恢复任务比例、人工核对时间和额外模型用量。

#### 证据与依据

**依据 1 · 源码核查**：[src/shared/core.ts:206-242](https://github.com/HsiangNianian/dsh-auto-continue/blob/5244f8f801bda86a8d94aa674e871e0bd312546a/src/shared/core.ts#L206-L242)

源码默认足以定义不增加循环权限的观察边界。

<details>
<summary>查看原文（37行）</summary>

```text
export const DEFAULT_CONFIG: AutoContinueConfig = {
  locale: 'en',
  ...LOCALIZED_TEXT_DEFAULTS.en,
  usePluginSource: false,
  resumeSilentTurns: true,
  resumeSubagentSessions: false,
  resumeCompletedTurns: false,
  continueTextLoop: '',
  guardTools: true,
  graceMs: 3000,
  cooldownMs: 20000,
  maxConsecutive: 3,
  scanOnBoot: true,
  scanLimit: 8,
  freshMs: 15 * 60 * 1000,
  verbose: true,
  classify: true,
  retryableErrorPatterns: '',
  backoffFactor: 2,
  backoffMaxMs: 300000,
  notify: false,
  paused: false,
  sessionModes: {},
  showComposerToggle: true,
  loopGuard: true,
  loopShortChars: 40,
  loopWindowMs: 30000,
  loopShortCount: 12,
  loopRepeatText: 4,
  loopToolRepeat: 5,
  resumeInterruptedChildren: false,
  resumeGoals: false,
  resumePausedGoals: false,
  pauseWhenOffline: true,
  offlineCheckMs: 15000,
  loopMaxIterations: 0,
  loopStopMarker: '',
```

</details>

**依据 2 · 源码核查**：[src/host/engine.ts:2184-2217](https://github.com/HsiangNianian/dsh-auto-continue/blob/5244f8f801bda86a8d94aa674e871e0bd312546a/src/host/engine.ts#L2184-L2217)

恢复发出和实际结果分别记录。

<details>
<summary>查看原文（34行）</summary>

```text
    const heldGoal = resumesInterruption ? this.heldGoalPhase(agent, config) : undefined;
    if (heldGoal !== undefined) {
      state.recovering = false;
      this.log(`跳过 ${sessionId}(${reason}): goal 处于 ${heldGoal}, 不替用户续跑`);
      return;
    }
    state.lastAttemptAt = Date.now(); // 先记账: 无论成败, 本次尝试都进入冷却
    try {
      const message = createUserMessage({
        content: [{ type: 'text', text }],
        source: { kind: config.usePluginSource ? AUTO_CONTINUE_SOURCE_KIND : 'user' },
      });
      // `followup` may publish the matching session event synchronously.
      trackPendingEcho(state, message.id);
      if (agent.inbox.nextTurn.length > 0) this.prioritizedFollowups.add(message.id);
      try {
        agent.followup(message);
      } catch (error) {
        forgetPendingEcho(state, message.id);
        throw error;
      } finally {
        this.prioritizedFollowups.delete(message.id);
      }
      const now = Date.now();
      // The continuation is on the wire: the session is recovering itself until a
      // successful turn ends or the user intervenes. Child hand-offs read this.
      state.recovering = true;
      // 续跑已发出: 被重启失活的 goal 需要在这里重新武装, 否则续跑消息会跑但
      // goal 的自动继续轮不会转起来(disarm 是宿主卸载驱动的正常动作)。
      this.rearmGoal(sessionId, config);
      // 自主循环的成功续跑不计入连续上限: 上限只约束失败(网络中断等)。
      if (reason !== LOOP_COMPLETED_REASON) state.consecutive += 1;
      if (isLoopReason(reason)) state.loopIterations += 1;
      state.pendingRecoveryAt = now; // 等待窗口内的下一个回合结束来判定恢复结果
```

</details>

**依据 3 · 源码核查**：[src/host/engine.ts:2349-2377](https://github.com/HsiangNianian/dsh-auto-continue/blob/5244f8f801bda86a8d94aa674e871e0bd312546a/src/host/engine.ts#L2349-L2377)

护栏为待核对提示，提出对照方案的依据。

<details>
<summary>查看原文（29行）</summary>

```text
  /**
   * 组装本次续跑消息: 模板填充 + 幂等护栏。
   * 护栏依据上一步工具调用的执行状态附加指引, 防止重跑副作用操作:
   * - 结果未确认(可能已部分执行)→ 提示先确认状态、不要重复执行
   * - 已确认成功 → 提示已完成、不要重复执行
   * - 已失败 → 不加护栏(重试工具本来就是目的)
   */
  private buildContinueText(
    config: AutoContinueConfig,
    state: SessionState,
    template: string,
  ): string {
    const guard = this.currentGuard(state);
    // An unanswered question gets its own text, without the guard note: "continue" would answer it.
    const unanswered = (guard.kind === 'pending' || guard.kind === 'failed') && guard.tool === ASK_USER_QUESTION_TOOL;
    let text = fillTemplate(unanswered ? config.continueTextQuestion : template, {
      facts: state.lastFailure,
      tool: state.tools.lastTool(),
      turn: state.lastTurn,
      errorCount: state.consecutive + 1,
      elapsedMs: state.lastFailureAt > 0 ? Date.now() - state.lastFailureAt : undefined,
    });
    if (unanswered || !config.guardTools) return text;
    if (guard.kind === 'pending') {
      text += ` ${fillTemplate(config.guardPendingText, { tool: guard.tool, result: guard.result })}`;
    } else if (guard.kind === 'done') {
      text += ` ${fillTemplate(config.guardDoneText, { tool: guard.tool, result: guard.result })}`;
    }
    return text;
```

</details>

#### 缺口

- 没有独立完成只读实验与正式用户成本数据
  **影响**：采用仅支持观察和定向验证
  **进一步探讨**：记录一组同条件会话在人工与引擎两种流程中的状态变化及用户核对动作

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)
