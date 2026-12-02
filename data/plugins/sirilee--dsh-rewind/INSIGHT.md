# DSH Rewind

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

源码版本：[adb4309](https://github.com/SiriLee/dsh-rewind/tree/adb430901c805d2e2bd47cac2ead598728ec593b)

<!-- BEGIN META -->
[![GitHub ★ 317](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=317&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/SiriLee/dsh-rewind) [![npm 30d 64,040](https://img.shields.io/static/v1?label=npm+30d&message=64%2C040&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-rewind-plugin) [![最新发布 2026-11-30](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-30&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-rewind-plugin)
<!-- END META -->

> **功能**：在同一个 DSH 会话撤回到指定用户消息之前，回填提示，并按需恢复被跟踪的工作区文件。

> **亮点**：同一套绑定会话目标的预览、提交与回填可从自带命令、消息行和第三方按钮触发。[Q01](#research-q01) [Q03](#research-q03)

> **主要限制**：会话可先回退，文件和草稿可能只有部分成功。文件同大小且时间戳早于备份时，预览与实恢复可共同漏掉差异，须独立核对。[Q02](#research-q02) [Q05](#research-q05)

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
  - [Q01 · 改写已发指令时，同窗回退如何绑定目标并回收草稿？](#detail-section-11)
  - [Q02 · 文件恢复涵盖哪些实际写入，回执怎样界定已恢复范围？](#detail-section-12)
  - [Q03 · 第三方接管消息行按钮会接管哪些行为，原生入口如何恢复？](#detail-section-13)
  - [Q04 · 持续保存和失效清理带来哪些可识别的运维负担？](#detail-section-14)
  - [Q05 · 哪种试用可以核对会话、文件和草稿分别生效，何时退出？](#detail-section-15)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：在同一个 DSH 会话反复修改实现要求的开发者，可从已发消息重新进入这一轮试错。

直接替代是另开会话复制提示、使用 Git 停靠点并手动核对改动。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 同会话回退 | 撤回所选及后续模型可见内容 | 会话头变化需重新预览，旧事件日志仍可保留 |
| 文件恢复 | 恢复检查点覆盖的文件 | 以逐项结果与实盘核对为准 |
| 草稿回填 | 重新编辑所选用户提示 | 主视图须对应目标会话，非空草稿保留 |
| 第三方按钮 | 复用回退面板 | 需要可用会话与连接锚点，接管权可释放 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| DSH Web profile 和插件包声明范围 | 必需 | 加载宿主和界面双入口 | 版本范围外未核实 |
| 宿主 connection 与会话服务 | 回退必需 | 提供预览与提交 | 路由缺失时操作失败 |
| 宿主 fs 和工作目录 | 跟踪文件必需 | 定位并读取工具改动前状态 | 工作区覆盖不足 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 选择 | 用户选择会话消息与模式 | 预览能解析真实用户消息 |
| 确认 | 客户端携带本次会话头请求提交 | 会话变化时重新预览 |
| 复核 | 用户检查草稿和工作区差异 | 部分成功时暂停续写并使用独立基线 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次 | 临时会话和备份需磁盘 | 核对版本和挂载 | 占用未测 |
| 持续 | 被跟踪文件版本持续占用空间 | 检查回执、维护独立基线 | 规模和延迟未测 |
| 失败恢复 | 保留工作区快照与 Git | 分别对照草稿、会话、文件 | 无法从成功回执确认全部结果 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 重新试错 | 会话投影可绑定所选用户消息 | 真实宿主停止和切回时的行为 |
| 工作区复原 | 追踪范围内可逐文件恢复或报告失败 | 外部写入和存储失败时的覆盖率 |

> **思考**：会话可先回退，文件和草稿可能只有部分成功。文件同大小且时间戳早于备份时，预览与实恢复可共同漏掉差异，须独立核对。[Q02](#research-q02) [Q05](#research-q05)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：同一套绑定会话目标的预览、提交与回填可从自带命令、消息行和第三方按钮触发。[Q01](#research-q01) [Q03](#research-q03)

对话与文件模式共用头序号校验。客户端服务把按钮所有权与打开展示面板分开，还依赖宿主会话与 DOM 生命周期。Firefox 回退定位只覆盖该插件面板。

<a id="detail-section-5"></a>

### 1.4 主要限制

会话可先回退，文件和草稿可能只有部分成功。文件同大小且时间戳早于备份时，预览与实恢复可共同漏掉差异，须独立核对。[Q02](#research-q02) [Q05](#research-q05)

<a id="detail-section-6"></a>

### 1.5 使用建议

先选择可丢弃的会话测试纯对话模式。确认原提示回到正确的草稿后，再给一次性目录设置独立 Git 检查点，用文件模式查看恢复和跳过项目。保留非空草稿时手工取回所需文字。[Q05](#research-q05)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定源码可核查会话和文件模式、第三方按钮接管、草稿定位及跟踪范围。真实 DSH 宿主、Firefox 交互及外部写入恢复仍待验证。

- 已检查：作者 README、包清单、源码路径 README.md、package.json、scripts/build.mjs、src/engine.ts、src/client/rewind-flow.ts、src/index.ts、src/client/index.ts、src/client/button-face.ts、src/client/popover.ts、src/client/placement-guard.ts、src/snapshot-cleanup.ts、CHANGELOG.md、src/snapshot.ts 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：仅检查选定提交和关键源码调用链；效果、包注册版本和真实宿主兼容不据源码扩大。
- 下一步：在临时 Web profile 分别使用忙会话、缺文件版本、两个可切换的会话与保留旧时间戳的同尺寸不同内容文件，检查会话投影、实盘字节、回执和草稿结果。

**分析版本**

- **仓库**：[SiriLee/dsh-rewind](https://github.com/SiriLee/dsh-rewind)
- **版本号**：0.26.0（[固定提交 adb4309](https://github.com/SiriLee/dsh-rewind/tree/adb430901c805d2e2bd47cac2ead598728ec593b)）
- **版本日期**：2026-12-01（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

可试验让回执并列显示对话、文件及草稿各自的可检查结果，并衡量能否降低误续写。[Q05](#research-q05)

在临时 Web profile 分别使用忙会话、缺文件版本、两个可切换的会话与保留旧时间戳的同尺寸不同内容文件，检查会话投影、实盘字节、回执和草稿结果。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 28 | 3921 | — | — | 42751 |
| .mjs | source | 7 | 955 | 667 | 215 | — |
| .tsx | source | 5 | 903 | 560 | 269 | — |
| .ts | source | 31 | 7161 | 4954 | 1693 | — |
| .ts | test | 42 | 8604 | 6842 | 986 | — |

</details>

**活跃度**

[![Issue 未关闭 1](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=1&color=737b86&logo=github)](https://github.com/SiriLee/dsh-rewind/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 25](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=25&color=737b86&logo=github)](https://github.com/SiriLee/dsh-rewind/issues?q=is%3Aissue+created%3A2026-11-02T02%3A09%3A25.610Z..2026-12-02T02%3A09%3A25.610Z) [![近30天关闭 24](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=24&color=737b86&logo=github)](https://github.com/SiriLee/dsh-rewind/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-02T02%3A09%3A25.610Z..2026-12-02T02%3A09%3A25.610Z)



统计日期：2026-12-02。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：DSH 用户修改已发指令或恢复受跟踪文件时，回退引擎、客户端与第三方入口分别保证什么，如何识别只完成一部分的回退？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 改写已发指令时，同窗回退如何绑定目标并回收草稿？

**研究主题**：场景与需求、功能与机制、贡献与相对优势

#### 完整回答

以新建会话再复制旧指令为基线，同窗试错能省去重新定位会话和搬运文字。引擎预览根据真实用户消息生成撤回内容和 headSeq，提交先校验目标、等待资格和检查头序号。文件模式忙时直接拒绝。会话模式可取消正在执行的轮次，等待空闲后再计划要替换的投影范围，因而可以把停止过程中追加的可见事件纳入范围。它追加替换标记，旧事件并未从原始记录消失。客户端复用预览的头序号提交。用户切换会话时放弃本次回填；仍在目标会话时先尝试补图片，再仅在同会话草稿为空时恢复文本。布局改变导致输入定位失败，或用户已有草稿，都需要手工处理。

#### 证据与依据

**依据 1 · 源码核查**：[src/engine.ts:245-260](https://github.com/SiriLee/dsh-rewind/blob/adb430901c805d2e2bd47cac2ead598728ec593b/src/engine.ts#L245-L260)

预览返回头序号、撤回消息与文件影响。

<details>
<summary>查看原文（16行）</summary>

```text
  async preview(input: {
    readonly session: Session
    readonly seq: number
  }): Promise<EngineResult<PreviewValue>> {
    try {
      const plan = this.planOf(input.session, input.seq)
      const files = await this.previewFiles(input.session, plan.targetSeq)
      return {
        ok: true,
        value: {
          headSeq: input.session.seq - 1,
          withdraw: withdrawOf(input.session, plan.targetSeq),
          files,
        },
      }
    } catch (error) {
```

</details>

**依据 2 · 源码核查**：[src/engine.ts:283-335](https://github.com/SiriLee/dsh-rewind/blob/adb430901c805d2e2bd47cac2ead598728ec593b/src/engine.ts#L283-L335)

会话内互斥、头部核验、停止、替换投影以及分模式执行的顺序。

<details>
<summary>查看原文（53行）</summary>

```text
    try {
      // Resolve the target event before reserving the session; surface eligibility
      // is checked after the head so a replayed conversation commit reports the
      // stale binding (I2) rather than a generic missing target.
      this.targetEventOf(session, input.seq)
      if (this.inflight.has(sessionId)) {
        throw new EngineFailureError('commit-in-flight', `a rewind is already running for session ${sessionId}`)
      }
      this.inflight.add(sessionId)
      try {
        const head = session.seq - 1
        if (head !== input.headSeq) {
          throw new EngineFailureError('head-changed', `session head is ${head}, expected ${input.headSeq}`)
        }
        if (mode === 'files') {
          // A file-only restore must not kill the turn holding the workspace;
          // surface eligibility is checked before the running-turn refusal, as
          // before.
          const plan = this.planOf(session, input.seq)
          if (agent.status !== 'idle') {
            throw new EngineFailureError('turn-running', 'the turn is still running')
          }
          return { ok: true, value: { files: await this.commitFiles(session, plan.targetSeq) } }
        }
        if (agent.status !== 'idle') {
          agent.cancel({ kind: 'user' }, { keepInbox: true })
          const stopped = await waitForAgentIdle(agent, input.signal)
          if (!stopped) {
            throw new EngineFailureError('turn-running', 'the running turn did not stop in time')
          }
        }
        if (input.signal?.aborted === true) {
          throw new EngineFailureError('turn-running', 'the commit was cancelled')
        }
        // Plan after quiescence: a tool result appended while the turn stopped
        // belongs to the withdrawn surface and must be inside the marker range.
        const plan = this.planOf(session, input.seq)
        dropPendingSteering(agent)
        session.append('user/message', buildMarker(), {
          surfaceOp: {
            op: 'replace',
            startSeq: plan.surfaceStart as SessionSeq,
            endSeq: plan.surfaceEnd as SessionSeq,
          },
          sourceEventSeqs: [...plan.shadowedSeqs] as SessionSeq[],
        })
        const value: CommitValue = {
          conversation: { rewound: true as const },
          ...(mode === 'conversation' ? {} : { files: await this.commitFiles(session, plan.targetSeq) }),
        }
        return { ok: true, value }
      } finally {
        this.inflight.delete(sessionId)
```

</details>

**依据 3 · 源码核查**：[src/client/rewind-flow.ts:162-198](https://github.com/SiriLee/dsh-rewind/blob/adb430901c805d2e2bd47cac2ead598728ec593b/src/client/rewind-flow.ts#L162-L198)

根据回执与目标视图管理图片及文字回填。

<details>
<summary>查看原文（37行）</summary>

```text
  const withdraw = preview.value.withdraw
  const result = await commitOverApi(session.sessionId, seq, preview.value.headSeq, mode)
  if (result === null) {
    rewindLog.warn('refill', `commit request timed out for @${seq}`)
    showHint(session.sessionId, textOfFailure('internal'))
    return
  }
  if (result.kind === 'error') {
    rewindLog.warn('refill', `commit rejected @${seq}: ${result.code}`, result.message)
    showHint(session.sessionId, textOfFailure(result.code))
    return
  }
  if (result.value.files?.applied === false) {
    rewindLog.warn('refill', `file effect unavailable for @${seq}: ${result.value.files.reason}`)
  }
  // The user may have switched sessions while the commit ran — fill only the
  // composer of the session the rewind actually happened in.
  if (!isMainViewSession(session.sessionId)) return
  // Restore the withdrawn message's images FIRST: adding draft attachments
  // never clobbers an in-progress draft, so this is NOT gated by the
  // empty-composer guard below. Best-effort — a restore failure leaves the text
  // refill intact.
  const images = imageRefsOfWithdraw(withdraw.attachments)
  if (restoreImages !== undefined && images.length > 0) {
    try {
      await restoreImages(session.sessionId, images)
    } catch (error) {
      rewindLog.warn('refill', `image restore for @${seq} threw`, error)
    }
  }
  if (withdraw.text === '') return
  // Empty-composer guard (Claude Code parity): never clobber a draft the user
  // is already editing.
  if (composerText(session.sessionId).trim() !== '') return
  try {
    setComposerText(session.sessionId, withdraw.text)
  } catch (error) {
```

</details>

**依据 4 · 源码核查**：[src/client/rewind-flow.ts:203-216](https://github.com/SiriLee/dsh-rewind/blob/adb430901c805d2e2bd47cac2ead598728ec593b/src/client/rewind-flow.ts#L203-L216)

DOM 兜底按会话标记限定范围。

<details>
<summary>查看原文（14行）</summary>

```text
/**
 * The composer's text-holding element: the Lexical `contenteditable`
 * div `[data-composer-input]` (the facade `setDraft` is preferred in
 * `writeComposer`; this DOM path is the fallback). Scoped to the conversation
 * root DSH marks with `data-conversation-session`, so another mounted view's
 * composer can never be read or written.
 * @param sessionId - the session whose composer to find.
 */
export function composerSurface(sessionId: string): HTMLElement | null {
  for (const surface of document.querySelectorAll<HTMLElement>(COMPOSER_EDITABLE_SELECTOR)) {
    const owner = surface.closest<HTMLElement>(CONVERSATION_SESSION_SELECTOR)
    if (owner?.dataset.conversationSession === sessionId) return surface
  }
  return null
```

</details>

#### 缺口

- 多视图、切换会话与实际宿主停机耗时没有同版结果
  **影响**：文本及图片能否回到预期草稿需单独检查
  **进一步探讨**：在两个临时会话中分别保留非空草稿，交替测试撤回和切换。

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 文件恢复涵盖哪些实际写入，回执怎样界定已恢复范围？

**研究主题**：功能与机制、缺陷与关键质疑、依赖、兼容与流程

#### 完整回答

在宿主准入本轮用户指令后建立检查点。工具执行中在实际动作之前尝试首次读取，范围是具备宿主文件映射的 write、edit 和 apply_patch；后者解析新增、更新、删除和移动目标并去重。未经过这些路径的外部改动、记录暂停或子 Agent 工作没有完整覆盖。保存失败分支会告警并让工具继续，用户不能凭工具成功推断检查点已经建立。双作用模式先追加会话标记，再恢复文件。API 返回 restored、deleted、skipped 与 failed，applied 表示进入并得到逐项恢复结果，亦可能含失败；找不到检查点或存储格式过新时文件作用可单独缺失。Git 和独立备份仍承担完整工作区对照和手工找回。 对于时间戳被保留的外部替换，判断还有一个固定源码限制。保存检查点时，当前文件与已有备份字节数相同且宿主修改时间早于备份时直接沿用旧版本，未作流式字节比较；若快照要捕获的是一份不同内容，可能继续指向旧备份。恢复计划对同大小、较早时间戳的现存常规文件直接继续循环，这一分支不加入动作、跳过或失败清单；预览和实恢复都调用同一计划，因而都可能沉默地漏掉这类差异。外部同步、复制或还原工具可能保留旧时间戳，先用信任范围明确的 Git 差异或字节摘要比对判断是否有实际差异；有差异时转用独立备份，不以空预览作为可恢复证明。

#### 证据与依据

**依据 1 · 源码核查**：[src/index.ts:142-176](https://github.com/SiriLee/dsh-rewind/blob/adb430901c805d2e2bd47cac2ead598728ec593b/src/index.ts#L142-L176)

补丁和单文件工具的路径集合来自实际参数。

<details>
<summary>查看原文（35行）</summary>

```text
/**
 * Paths a patch mutates, from its `*** Add/Update/Delete File:` headers and an
 * update's optional `*** Move to:` line. Malformed input yields none; the tool
 * reports the syntax. Exported for tests.
 */
export function applyPatchPaths(input: string): readonly string[] {
  const paths: string[] = []
  for (const line of input.split('\n')) {
    const text = line.trimEnd()
    const header = /^\*\*\* (?:Add|Update|Delete) File: (.+)$/.exec(text)
    if (header !== null) {
      const path = header[1]!.trim()
      if (path.length > 0) paths.push(path)
      continue
    }
    const move = /^\*\*\* Move to: (.+)$/.exec(text)
    if (move !== null) {
      const path = move[1]!.trim()
      if (path.length > 0) paths.push(path)
    }
  }
  return [...new Set(paths)]
}

/** Paths a tracked tool call mutates, in call order. */
function mutationPathsOf(exec: ToolExecution): readonly string[] {
  if (exec.name === 'write' || exec.name === 'edit') {
    const path = (exec.arguments as { file_path?: unknown }).file_path
    return typeof path === 'string' ? [path] : []
  }
  if (exec.name === 'apply_patch') {
    const input = (exec.arguments as { input?: unknown }).input
    return typeof input === 'string' ? applyPatchPaths(input) : []
  }
  return []
```

</details>

**依据 2 · 源码核查**：[src/index.ts:691-725](https://github.com/SiriLee/dsh-rewind/blob/adb430901c805d2e2bd47cac2ead598728ec593b/src/index.ts#L691-L725)

预步创建及失败后放弃当前清单。

<details>
<summary>查看原文（35行）</summary>

```text
  ctx.on('agent/pre-step', async ({ agent }, next) => {
    const decision = await next()
    if (decision.kind !== 'enter' || lifecycle.signal.aborted) return decision
    const session = agent.session
    if (isSubagentSession(session)) return decision
    // Subagents returned above; only a real session may claim the sweep's
    // active-session exemption.
    void maybeRunAutoCleanup(ctx, store, session.id, config, lifecycle.signal, cleanupGate)
    try {
      if (!isFileCheckpointingEnabled(config)) {
        // The off period is a coverage gap: the previous message's manifest
        // must not receive first-touch rows after the switch flips back on.
        await store.abandonCurrent(session.id).catch(() => undefined)
        return decision
      }
      if (engine.isCommitting(session.id)) return decision
      await ensureStoreSession(store, session, message => ctx.logger.warn(message))
      const batch: string[] = []
      const seen = new Set<string>()
      for (const message of decision.messages) {
        if (message.source.kind !== 'user' || seen.has(message.id)) continue
        seen.add(message.id)
        batch.push(message.id)
      }
      if (batch.length === 0) return decision
      const { warnings } = await store.createCheckpoints(session.id, session.header.version, batch)
      for (const warning of warnings) ctx.logger.warn(`[dsh-rewind] ${warning}`)
    } catch (error) {
      // A checkpoint failure must not consume the user's message. Drop the
      // current reference so this turn's later first touches are skipped, and
      // let the next admitted step retry from the same tracked set.
      await store.abandonCurrent(agent.session.id).catch(() => undefined)
      ctx.logger.warn(`[dsh-rewind] checkpoint creation failed: ${error instanceof Error ? error.message : String(error)}`)
    }
    return decision
```

</details>

**依据 3 · 源码核查**：[src/index.ts:771-789](https://github.com/SiriLee/dsh-rewind/blob/adb430901c805d2e2bd47cac2ead598728ec593b/src/index.ts#L771-L789)

文件捕获在 next 前，异常日志后仍运行原工具。

<details>
<summary>查看原文（19行）</summary>

```text
    scope.on('tools/execute', async (exec: ToolExecution, next): Promise<ToolExecutionResult> => {
      if (lifecycle.signal.aborted) return next()
      const session = exec.agent?.session
      if (session !== undefined && !isSubagentSession(session)) {
        void maybeRunAutoCleanup(ctx, store, session.id, config, lifecycle.signal, cleanupGate)
      }
      try {
        if (!isFileCheckpointingEnabled(config)) {
          if (session !== undefined && !isSubagentSession(session)) {
            await store.abandonCurrent(session.id).catch(() => undefined)
          }
        } else {
          await captureFirstTouch(ctx, fs, workingDirectory, store, exec)
        }
      } catch (error) {
        ctx.logger.warn(`[dsh-rewind] first-touch capture failed for ${exec.name}: ${error instanceof Error ? error.message : String(error)}`)
      }
      return next()
    })
```

</details>

**依据 4 · 源码核查**：[src/engine.ts:317-332](https://github.com/SiriLee/dsh-rewind/blob/adb430901c805d2e2bd47cac2ead598728ec593b/src/engine.ts#L317-L332)

会话投影标记先于文件恢复。

<details>
<summary>查看原文（16行）</summary>

```text
        // Plan after quiescence: a tool result appended while the turn stopped
        // belongs to the withdrawn surface and must be inside the marker range.
        const plan = this.planOf(session, input.seq)
        dropPendingSteering(agent)
        session.append('user/message', buildMarker(), {
          surfaceOp: {
            op: 'replace',
            startSeq: plan.surfaceStart as SessionSeq,
            endSeq: plan.surfaceEnd as SessionSeq,
          },
          sourceEventSeqs: [...plan.shadowedSeqs] as SessionSeq[],
        })
        const value: CommitValue = {
          conversation: { rewound: true as const },
          ...(mode === 'conversation' ? {} : { files: await this.commitFiles(session, plan.targetSeq) }),
        }
```

</details>

**依据 5 · 源码核查**：[src/engine.ts:384-406](https://github.com/SiriLee/dsh-rewind/blob/adb430901c805d2e2bd47cac2ead598728ec593b/src/engine.ts#L384-L406)

不存在检查点及逐文件结果独立表达。

<details>
<summary>查看原文（23行）</summary>

```text
  /** Apply the file effect for one target, or report why it did not run. */
  private async commitFiles(session: Session, targetSeq: number): Promise<FilesCommit> {
    const messageId = targetMessageIdOf(session, targetSeq)
    if (messageId === undefined) return { applied: false, reason: 'no-checkpoint' }
    await ensureStoreSession(this.deps.store, session, this.log)
    let outcome: RestoreOutcome
    try {
      outcome = await this.deps.store.restoreAfter(session.id, messageId)
    } catch (error) {
      if (error instanceof UnknownStoreVersionError) {
        this.log(`[dsh-rewind] checkpoint store v${error.version} is newer than this plugin understands; file restore skipped`)
        return { applied: false, reason: 'store-unsupported' }
      }
      throw error
    }
    if (outcome.noCheckpoint) return { applied: false, reason: this.noCheckpointReason() }
    return {
      applied: true,
      restored: outcome.restored,
      deleted: outcome.deleted,
      skipped: outcome.skipped.map(contractSkip),
      failed: outcome.failed,
    }
```

</details>

**依据 6 · 源码核查**：[src/snapshot.ts:327-351](https://github.com/SiriLee/dsh-rewind/blob/adb430901c805d2e2bd47cac2ead598728ec593b/src/snapshot.ts#L327-L351)

预览和实恢复均生成 planLocked，前者只返回动作与可见跳过。

<details>
<summary>查看原文（25行）</summary>

```text
  async preview(sessionId: string, messageId: string): Promise<{
    readonly files: readonly FileImpact[]
    /** Paths the restore would leave alone, sorted by path. */
    readonly skipped: readonly SkippedPath[]
    /** The target has no recorded checkpoint. */
    readonly noCheckpoint: boolean
  }> {
    return await this.withLock(sessionId, async (state) => {
      this.assertUsable(state)
      const plan = await this.planLocked(state, messageId)
      return {
        files: plan.actions
          .map(action => ({ path: action.path, action: action.action }))
          .sort((a, b) => a.path.localeCompare(b.path)),
        skipped: [...plan.skipped].sort((a, b) => a.path.localeCompare(b.path)),
        noCheckpoint: plan.noCheckpoint,
      }
    })
  }

  /** Restore the workspace to one message's checkpoint. */
  async restoreAfter(sessionId: string, messageId: string): Promise<RestoreOutcome> {
    return await this.withLock(sessionId, async (state) => {
      this.assertUsable(state)
      const plan = await this.planLocked(state, messageId)
```

</details>

**依据 7 · 源码核查**：[src/snapshot.ts:516-533](https://github.com/SiriLee/dsh-rewind/blob/adb430901c805d2e2bd47cac2ead598728ec593b/src/snapshot.ts#L516-L533)

认为内容未变时沿用旧版本，而非写入新备份。

<details>
<summary>查看原文（18行）</summary>

```text
    const same = await this.contentUnchanged(sessionId, path, previous, live)
    if (same) {
      return { ...previous, mode: live.mode & 0o7777, parent }
    }
    let written: { name: string; size: number }
    try {
      written = await this.writeVersion(sessionId, path, previous.v + 1)
    } catch (error) {
      warnings.push(`checkpoint copy failed for ${path}: ${messageOf(error)}`)
      return previous
    }
    return {
      v: previous.v + 1,
      blob: written.name,
      size: written.size,
      mode: live.mode & 0o7777,
      parent,
    }
```

</details>

**依据 8 · 源码核查**：[src/snapshot.ts:536-552](https://github.com/SiriLee/dsh-rewind/blob/adb430901c805d2e2bd47cac2ead598728ec593b/src/snapshot.ts#L536-L552)

已有版本有效且同大小、较旧时间戳时，在字节比较前返回。

<details>
<summary>查看原文（17行）</summary>

```text
  /** `(size, mtime)` fast path, then a streaming byte compare. */
  private async contentUnchanged(
    sessionId: string,
    path: string,
    previous: FileState,
    live: Stats,
  ): Promise<boolean> {
    if (previous.blob === null || previous.size === undefined) return false
    const versionPath = join(this.versionsDir(sessionId), previous.blob)
    const version = await lstat(versionPath).catch(() => undefined)
    if (version === undefined || !version.isFile() || version.size !== previous.size) return false
    if (live.size === previous.size && live.mtimeMs < version.mtimeMs) return true
    try {
      return await sameFileBytes(versionPath, path)
    } catch {
      return false
    }
```

</details>

**依据 9 · 源码核查**：[src/snapshot.ts:629-652](https://github.com/SiriLee/dsh-rewind/blob/adb430901c805d2e2bd47cac2ead598728ec593b/src/snapshot.ts#L629-L652)

恢复计划在前置校验通过后对同大小、较旧时间戳的文件静默跳过；其余同类文件走字节核查。

<details>
<summary>查看原文（24行）</summary>

```text
      const live = await lstat(path).catch(() => undefined)
      if (live !== undefined && live.isFile() && this.isOverFileCap(live.size)) {
        skipped.push({ path, reason: 'oversized' })
        continue
      }
      if (live !== undefined && live.isFile() && live.size === row.size && live.mtimeMs < version.mtimeMs) {
        continue
      }
      if (live !== undefined && live.isFile()) {
        let same: boolean
        try {
          same = await sameFileBytes(source, path)
        } catch (error) {
          failed.push({ path, message: messageOf(error) })
          continue
        }
        if (same) continue
      }
      actions.push({
        path,
        action: 'restore',
        source,
        size: row.size!,
        ...(row.mode !== undefined ? { mode: row.mode } : {}),
```

</details>

#### 缺口

- 外部修改与中断场景下的完整恢复率未知
  **影响**：据当前材料只能在有独立基线时试用文件模式
  **进一步探讨**：在可丢弃目录设置缺失快照、补丁移动和外部改写，逐项对照 Git 差异与回执。
- 未在真实文件系统重现保留旧时间戳的同大小外部替换
  **影响**：源码已显示可能不进入变更清单，涉及哪些同步工具和文件系统仍未知
  **进一步探讨**：在可丢弃目录准备不同字节但相同长度的文件，分别用较早和当前时间戳作对照，记录预览、回执、实盘差异与下一检查点恢复内容。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 第三方接管消息行按钮会接管哪些行为，原生入口如何恢复？

**研究主题**：贡献与相对优势、工程质量与复用、依赖、兼容与流程

#### 完整回答

Web 服务把命令服务和 buttons 合为 dshRewind。第三方可只增加一个自有触发器，open 会先查会话可用性和锚点连接，然后把已有面板交给引擎。可选 takeover 只改变原生按钮渲染并关掉现有面板，对引擎提交的所有权不作转移。自用 UI 配置、完整界面已接管、当前已有按钮接管或组件卸载均会拒绝申请；有效许可释放时恢复原生渲染。这样替代按钮可以继承预览、确认与草稿逻辑，相比自行解释会话及恢复文件，减少重复实现。对应成本是第三方插件需要把会话、消息序号和锚点生命周期接对，实际轮换和共享服务名冲突仍需真实宿主检查。旧报告的 Firefox 限位仍在。代码仅在 Firefox 且测得越界时改用固定位置，固定后跟随滚动和缩放的能力受限。

#### 证据与依据

**依据 1 · 源码核查**：[src/client/index.ts:532-557](https://github.com/SiriLee/dsh-rewind/blob/adb430901c805d2e2bd47cac2ead598728ec593b/src/client/index.ts#L532-L557)

服务暴露和锚点可用性门槛。

<details>
<summary>查看原文（26行）</summary>

```text
    // ---- button-face takeover (hide the trigger, lend the panel) ----
    const buttons = createButtonFace({
      open: input => {
        if (!canRewindIn(input.sessionId)) return false
        if (!(input.anchor instanceof HTMLElement) || !input.anchor.isConnected) return false
        return openRewindFor(
          { sessionId: input.sessionId, seq: input.seq, text: input.text ?? '' },
          input.anchor,
          input.placement,
        )
      },
      available: canRewindIn,
      readOwner,
      isFullClaimed: () => takeover.getSnapshot().claimed,
      setButtonTaken: taken => { takeover.setButtonTaken(taken) },
      closePopover,
    })
    ctx.effect(() => () => buttons.dispose(), 'dsh-rewind button face')
    try {
      const face: RewindFace = { ...commandFace.service, buttons: buttons.service }
      ctx.provide('dshRewind', face)
    } catch (error) {
      // Another copy of this bundle already owns the page-level services. The
      // commands and the row action still work; the takeover channels are not
      // this copy's to lend.
      rewindLog.error('command', 'page-level service registration failed', error)
```

</details>

**依据 2 · 源码核查**：[src/client/button-face.ts:100-134](https://github.com/SiriLee/dsh-rewind/blob/adb430901c805d2e2bd47cac2ead598728ec593b/src/client/button-face.ts#L100-L134)

接管条件、可释放许可及开放面板的独立性。

<details>
<summary>查看原文（35行）</summary>

```text
  const service: RewindButtons = {
    takeover(): ButtonTakeoverPermission | null {
      if (disposed) {
        logRefusal('unloaded')
        return null
      }
      if (options.readOwner() === 'self') {
        logRefusal('native-owner')
        return null
      }
      if (options.isFullClaimed()) {
        logRefusal('full-claim')
        return null
      }
      if (taken) {
        logRefusal('already-taken')
        return null
      }
      taken = true
      options.setButtonTaken(true)
      options.closePopover()
      let released = false
      return {
        dispose: () => {
          if (released) return
          released = true
          if (disposed || !taken) return
          taken = false
          options.setButtonTaken(false)
        },
      }
    },
    open(input: RewindOpenInput): boolean {
      if (disposed) return false
      return options.open(input)
```

</details>

**依据 3 · 源码核查**：[src/client/popover.ts:283-301](https://github.com/SiriLee/dsh-rewind/blob/adb430901c805d2e2bd47cac2ead598728ec593b/src/client/popover.ts#L283-L301)

面板挂载和位置检查注册。

<details>
<summary>查看原文（19行）</summary>

```text
function mountShell(root: HTMLElement, anchor: HTMLElement, onKeyDown: (event: KeyboardEvent) => void, placement: 'above' | 'below' = 'above'): PopoverShell {
  if (placement === 'below') root.classList.add(CLASS.popoverBelow)
  const anchorName = `--dsh-rewind-popover-${++anchorSequence}`
  const previousAnchorName = anchor.style.getPropertyValue('anchor-name')
  const previousPriority = anchor.style.getPropertyPriority('anchor-name')
  const previousList = previousAnchorName.trim()
  const ownAnchorName = previousList === '' || previousList === 'none'
    ? anchorName
    : `${previousList} ${anchorName}`
  anchor.style.setProperty('anchor-name', ownAnchorName)
  root.style.setProperty('position-anchor', anchorName)
  const recheckPlacement = guardPlacement(root, anchor, placement)

  /** Re-check the anchor after a content render; CSS owns placement. */
  const recheck = (): void => {
    if (!root.isConnected) return
    if (!anchor.isConnected && popoverEl === root) closePopover()
    recheckPlacement()
  }
```

</details>

**依据 4 · 源码核查**：[src/client/placement-guard.ts:80-117](https://github.com/SiriLee/dsh-rewind/blob/adb430901c805d2e2bd47cac2ead598728ec593b/src/client/placement-guard.ts#L80-L117)

仅针对 Firefox，越界后切换到绝对计算的固定位置。

<details>
<summary>查看原文（38行）</summary>

```text
/** One guard per mounted popover: inert until the panel leaves the viewport. */
export function guardPlacement(
  panel: HTMLElement,
  anchor: HTMLElement,
  placement: 'above' | 'below',
): () => void {
  if (!IS_GECKO) return () => {}

  let pinned = false
  let topInset = SIDE_INSET
  let insetResolved = false

  return (): void => {
    if (!panel.isConnected || !anchor.isConnected) return
    const rect = panel.getBoundingClientRect()
    if (rect.width === 0 || rect.height === 0) return
    const viewport = {
      width: document.documentElement.clientWidth,
      height: document.documentElement.clientHeight,
    }
    const inside = rect.left >= -EPSILON
      && rect.top >= -EPSILON
      && rect.right <= viewport.width + EPSILON
      && rect.bottom <= viewport.height + EPSILON
    if (!pinned && inside) return

    if (!insetResolved) {
      insetResolved = true
      topInset = readTopInset(panel)
    }
    const position = pinnedPosition(anchor.getBoundingClientRect(), rect, viewport, placement, topInset)
    pinned = true
    panel.style.setProperty('position-anchor', 'none')
    panel.style.setProperty('position-try-fallbacks', 'none')
    panel.style.setProperty('right', 'auto')
    panel.style.setProperty('bottom', 'auto')
    panel.style.setProperty('left', `${Math.round(position.left)}px`)
    panel.style.setProperty('top', `${Math.round(position.top)}px`)
```

</details>

#### 缺口

- 第三方实现和 Firefox 不同版本均未进行宿主试验
  **影响**：只能确认接入面存在，不能判断在目标环境的必要性
  **进一步探讨**：比较自带按钮、附加按钮和接管后释放，并在滚动缩放后查可操作性。

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 持续保存和失效清理带来哪些可识别的运维负担？

**研究主题**：效果与总成本、工程质量与复用、缺陷与关键质疑

#### 完整回答

资源取决于工作区中被工具跟踪的文件以及版本留存；首次试用和使用中仍要为快照及独立基线留磁盘。宿主加载时协调存储并报告告警，遇新版本格式时文件部分可能被拒绝。自动清理默认关闭，当前实现使用本次挂载的内存检查标记，在首次普通会话活动触发后即消耗，挂载重启后可再次检查；旧的手动清理命令与时钟节流不是当前的使用入口。启用前要确定截止期是否与恢复要求匹配，卸载以后离线保存或处置快照也要由使用方决定。当前没有可靠时间、写放大或磁盘金额测量。

#### 证据与依据

**依据 1 · 源码核查**：[src/index.ts:668-685](https://github.com/SiriLee/dsh-rewind/blob/adb430901c805d2e2bd47cac2ead598728ec593b/src/index.ts#L668-L685)

加载检查点和新格式的降级说明。

<details>
<summary>查看原文（18行）</summary>

```text
  // Load the session's checkpoint store before queued work runs. This is where
  // the store reconciles meta, drops orphans/corrupt manifests, retains the
  // newest window and GCs; a store from a newer build is marked unavailable
  // (conversation rewind still works). Subagent sessions are skipped: their
  // edits are not tracked and a rewind cannot execute there.
  ctx.on('agent/created', async ({ agent }: { agent: Agent }) => {
    const session = agent.session
    if (isSubagentSession(session)) return
    try {
      if (lifecycle.signal.aborted) return
      const { warnings } = await store.loadSession(storeSessionOf(session), { force: true })
      for (const warning of warnings) ctx.logger.warn(`[dsh-rewind] ${warning}`)
    } catch (error) {
      ctx.logger.warn(`[dsh-rewind] checkpoint store load failed for ${session.id}: ${error instanceof Error ? error.message : String(error)}`)
    }
  }, { global: true })

  // Pre-step is the message boundary: after `next()` so a rejected step or a
```

</details>

**依据 2 · 源码核查**：[src/index.ts:564-590](https://github.com/SiriLee/dsh-rewind/blob/adb430901c805d2e2bd47cac2ead598728ec593b/src/index.ts#L564-L590)

挂载内只做一次的检查分支。

<details>
<summary>查看原文（27行）</summary>

```text
async function maybeRunAutoCleanup(
  ctx: Context,
  store: SnapshotStore,
  sessionId: string | undefined,
  config: Config | undefined,
  signal: AbortSignal | undefined,
  gate: CleanupGate,
): Promise<void> {
  if (gate.checked || signal?.aborted === true) return
  gate.checked = true
  try {
    await runAutoCleanupCheck({
      pruner: store,
      readConfig: () => readCleanupPolicy(config),
      log: msg => ctx.logger.warn(msg),
      ...(signal === undefined ? {} : { signal }),
    }, sessionId)
  } catch (error) {
    // The helper is contracted never to reject; this covers the one remaining
    // path — a logger on an already-disposed context — so an unload can never
    // surface as an unhandled rejection.
    try {
      ctx.logger.warn(`[dsh-rewind] snapshot auto-cleanup failed: ${error instanceof Error ? error.message : String(error)}`)
    } catch {
      // The context is disposed and its logger is gone: nothing left to report.
    }
  }
```

</details>

**依据 3 · 源码核查**：[src/snapshot-cleanup.ts:24-33](https://github.com/SiriLee/dsh-rewind/blob/adb430901c805d2e2bd47cac2ead598728ec593b/src/snapshot-cleanup.ts#L24-L33)

清理默认关闭，默认天数为 30。

<details>
<summary>查看原文（10行）</summary>

```text
export interface CleanupConfig {
  readonly enabled: boolean
  readonly maxAgeDays: number
}

/** The default keep threshold: finished sessions idle > 30 days are pruned. */
export const DEFAULT_MAX_AGE_DAYS = 30

/** The safe default policy (off) — a missing/corrupt value behaves like this. */
export const DEFAULT_CLEANUP_CONFIG: CleanupConfig = { enabled: false, maxAgeDays: DEFAULT_MAX_AGE_DAYS }
```

</details>

**依据 4 · 作者声明**：[CHANGELOG.md:59-65](https://github.com/SiriLee/dsh-rewind/blob/adb430901c805d2e2bd47cac2ead598728ec593b/CHANGELOG.md#L59-L65)

作者记录手动入口及跨重启节流退役。

```text
- **文件检查点现在也记录 `apply_patch` 的改动。** 之前只记录 Write / Edit 的单个文件路径，用 `apply_patch` 新建、修改、移动或删除的文件不在记录里，回退时无法还原；现在按补丁头解析每个受影响的路径（包括尚不存在的目标），回退能还原更新并删除新建的文件。 @SiriLee

### 其他变更

- **兼容性目标对齐 DSH `0.2.3-alpha.3`。** 审计目标与 `@deepseek-ai/*` 开发依赖升到 0.2.3-alpha.3，客户端工具链随之改用 React 19；`engines.dsh` 范围保持 `>=0.2.2-rc.1 <0.3.0-0` 不变。 @SiriLee
- **移除 `/snapshot-auto-cleanup` 命令及其手动清理入口。** 这是一条低频的手动触发渠道，却需要宿主侧的命令注册、参数解析、宿主文案和配置写入；移除后清理只保留自动路径，缩小宿主侧侵入面、减少维护面。需要调整清理行为时，直接在插件设置卡片或配置文件中修改开关与过期天数；要清理某个会话的快照，停止宿主后删除默认位于 `<dsh home>/rewind-snapshots/` 下的对应会话目录即可。（#104）@SiriLee
- **移除自动清理的 24 小时节流配置与 `snapshot-cleanup-last-sweep.json` 状态文件。** 自动清理改为每次插件挂载后的第一次会话活动检查一次，并直接按失活天数清理，跨重启不再依赖磁盘计时；`autoSweepIntervalMs` 字段被移除（旧配置中的该字段会被忽略），旧的 `<dsh home>/snapshot-cleanup-last-sweep.json` 不再写入，可手动删除。（#104）@SiriLee
```

#### 缺口

- 磁盘占用和延迟未量化
  **影响**：无法判断大工作区的常态负担
  **进一步探讨**：在代表性仓库以无插件、只对话与开启文件检查点三种条件比较增长及等待。

<a id="research-q05"></a>

<a id="detail-section-15"></a>

### Q05 · 哪种试用可以核对会话、文件和草稿分别生效，何时退出？

**研究主题**：新假设与验证、采用判断

#### 完整回答

经常在同一会话用不同指令试探实现的开发者可以先用可丢弃的会话试只撤回对话。先确认替换后的模型可见范围和原提示是否正确回填，再在有 Git 基线的一次性目录中加文件动作，对照改动清单、缺失文件与实盘差异。暂时把内置状态与工作区独立验证结合，避免把任一成功灯解释成全部恢复。未来可以做一个并列的三状态回执面，把 API 的会话和文件结果与客户端实际草稿写入状态分别呈现。这个设计尚未得到验证，可将当前界面和三状态草案分别用于缺快照、已有草稿及提交超时三类任务，比较误续写与复核时间；若正确识别没有提升或时间高于手工复核，放弃额外展示。 把同字节数但时间戳较旧的外部替换作为第四类对照，查看空预览时增加独立差异核对能否降低误续写。

#### 证据与依据

**依据 1 · 源码核查**：[src/engine.ts:317-335](https://github.com/SiriLee/dsh-rewind/blob/adb430901c805d2e2bd47cac2ead598728ec593b/src/engine.ts#L317-L335)

会话提交边界和文件效果可以分别理解。

<details>
<summary>查看原文（19行）</summary>

```text
        // Plan after quiescence: a tool result appended while the turn stopped
        // belongs to the withdrawn surface and must be inside the marker range.
        const plan = this.planOf(session, input.seq)
        dropPendingSteering(agent)
        session.append('user/message', buildMarker(), {
          surfaceOp: {
            op: 'replace',
            startSeq: plan.surfaceStart as SessionSeq,
            endSeq: plan.surfaceEnd as SessionSeq,
          },
          sourceEventSeqs: [...plan.shadowedSeqs] as SessionSeq[],
        })
        const value: CommitValue = {
          conversation: { rewound: true as const },
          ...(mode === 'conversation' ? {} : { files: await this.commitFiles(session, plan.targetSeq) }),
        }
        return { ok: true, value }
      } finally {
        this.inflight.delete(sessionId)
```

</details>

**依据 2 · 源码核查**：[src/engine.ts:399-406](https://github.com/SiriLee/dsh-rewind/blob/adb430901c805d2e2bd47cac2ead598728ec593b/src/engine.ts#L399-L406)

回执逐文件结果支持故障分项提示。

```text
    if (outcome.noCheckpoint) return { applied: false, reason: this.noCheckpointReason() }
    return {
      applied: true,
      restored: outcome.restored,
      deleted: outcome.deleted,
      skipped: outcome.skipped.map(contractSkip),
      failed: outcome.failed,
    }
```

**依据 3 · 源码核查**：[src/client/rewind-flow.ts:162-198](https://github.com/SiriLee/dsh-rewind/blob/adb430901c805d2e2bd47cac2ead598728ec593b/src/client/rewind-flow.ts#L162-L198)

传输失败或留有草稿时，客户端回填不是宿主提交的等价物。

<details>
<summary>查看原文（37行）</summary>

```text
  const withdraw = preview.value.withdraw
  const result = await commitOverApi(session.sessionId, seq, preview.value.headSeq, mode)
  if (result === null) {
    rewindLog.warn('refill', `commit request timed out for @${seq}`)
    showHint(session.sessionId, textOfFailure('internal'))
    return
  }
  if (result.kind === 'error') {
    rewindLog.warn('refill', `commit rejected @${seq}: ${result.code}`, result.message)
    showHint(session.sessionId, textOfFailure(result.code))
    return
  }
  if (result.value.files?.applied === false) {
    rewindLog.warn('refill', `file effect unavailable for @${seq}: ${result.value.files.reason}`)
  }
  // The user may have switched sessions while the commit ran — fill only the
  // composer of the session the rewind actually happened in.
  if (!isMainViewSession(session.sessionId)) return
  // Restore the withdrawn message's images FIRST: adding draft attachments
  // never clobbers an in-progress draft, so this is NOT gated by the
  // empty-composer guard below. Best-effort — a restore failure leaves the text
  // refill intact.
  const images = imageRefsOfWithdraw(withdraw.attachments)
  if (restoreImages !== undefined && images.length > 0) {
    try {
      await restoreImages(session.sessionId, images)
    } catch (error) {
      rewindLog.warn('refill', `image restore for @${seq} threw`, error)
    }
  }
  if (withdraw.text === '') return
  // Empty-composer guard (Claude Code parity): never clobber a draft the user
  // is already editing.
  if (composerText(session.sessionId).trim() !== '') return
  try {
    setComposerText(session.sessionId, withdraw.text)
  } catch (error) {
```

</details>

**依据 4 · 源码核查**：[src/snapshot.ts:629-652](https://github.com/SiriLee/dsh-rewind/blob/adb430901c805d2e2bd47cac2ead598728ec593b/src/snapshot.ts#L629-L652)

静默略过的文件差异需借助回执之外的独立核对。

<details>
<summary>查看原文（24行）</summary>

```text
      const live = await lstat(path).catch(() => undefined)
      if (live !== undefined && live.isFile() && this.isOverFileCap(live.size)) {
        skipped.push({ path, reason: 'oversized' })
        continue
      }
      if (live !== undefined && live.isFile() && live.size === row.size && live.mtimeMs < version.mtimeMs) {
        continue
      }
      if (live !== undefined && live.isFile()) {
        let same: boolean
        try {
          same = await sameFileBytes(source, path)
        } catch (error) {
          failed.push({ path, message: messageOf(error) })
          continue
        }
        if (same) continue
      }
      actions.push({
        path,
        action: 'restore',
        source,
        size: row.size!,
        ...(row.mode !== undefined ? { mode: row.mode } : {}),
```

</details>

#### 缺口

- 开发者误续写发生率及可接受核对时间未知
  **影响**：新增提示是否值得引入无法评价
  **进一步探讨**：录制盲测任务并分别检查实际会话、文件差异和输入草稿。

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)
