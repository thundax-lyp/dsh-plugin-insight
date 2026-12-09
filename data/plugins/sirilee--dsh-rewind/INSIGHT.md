# dsh-rewind

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

源码版本：[dcb67f3](https://github.com/SiriLee/dsh-rewind/tree/dcb67f36ace3e780908f99ab13937c0342568640)

<!-- BEGIN META -->
[![GitHub ★ 327](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=327&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/SiriLee/dsh-rewind) [![npm 30d 68,912](https://img.shields.io/static/v1?label=npm+30d&message=68%2C912&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-rewind-plugin) [![最新发布 2026-12-01](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-01&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-rewind-plugin)
<!-- END META -->

> **功能**：在当前 DSH 会话中预览并回退到指定消息，可恢复受跟踪的本地工作区文件。

> **亮点**：[Q01](#research-q01) 将原会话的持久消息身份直接连到预览，保留已有的头序号校验和对话投影。[Q03](#research-q03) 官方用户动作槽允许同栏扩展共同出现，第三方仍可使用独立入口和同一预览提交链。

> **主要限制**：[Q02](#research-q02) 同窗回退不等于所有文件恢复，组合模式先更新对话，可留下文件部分失败；相同长度和旧修改时间会让检查器略过差异。[Q01](#research-q01) 草稿回填还依赖当前主视图与宿主服务。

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
  - [Q01 · 新版按消息 ID 如何定位同窗回退？](#detail-section-11)
  - [Q02 · 哪些文件真正进检查点并可恢复？](#detail-section-12)
  - [Q03 · 消息槽、第三方入口和弹层在宿主里如何共存？](#detail-section-13)
  - [Q04 · 检查点生命周期的运维成本在哪里？](#detail-section-14)
  - [Q05 · 何时值得试用，怎样避免误续写？](#detail-section-15)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：反复调整实现需求的 DSH Web 开发者希望从已经发送的真实用户消息原处重试，同时能区分草稿、对话与工作区变化。

原办法是复制旧要求另开会话，并按 Git 或备份恢复文件。旧版已经有头序号校验、组合任务和可释放按钮接管，本版增加消息 ID、官方动作槽、远端排除及新的弹层和移动焦点边界。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 消息定位和预览 | 从原会话选择回退范围 | 真实用户消息、有效头序号及当前投影 |
| 同窗对话回退 | 撤回目标及其后续投影供重试 | 会话需可停止，日志仍保留 |
| 文件还原 | 逐项恢复跟踪过的本机文件 | 不覆盖远端和全部外部写入，查看每项结果 |
| 草稿回填 | 恢复图片及空草稿文本 | 当前目标视图与宿主能力，非空草稿不覆写 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| 声明范围内的 DSH Web 与客户端槽 | 必需 | 显示入口和绑定会话 | 回退入口不出现或不能工作 |
| 宿主 connection、会话和工具服务 | 按能力需要 | 预览、提交及监听工具 | 相关请求不可用 |
| 本地工作目录与已记录检查点 | 文件模式需要 | 定位和恢复部分本机文件 | 对话可单独操作，文件可能跳过 |
| 独立 Git 检查点 | 文件模式试用条件 | 核对超出插件范围的改动 | 保持纯对话试用 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 选取 | 用户在可丢弃会话选择真实用户消息并预览 | 显示准确的目标与回退范围 |
| 确认 | 先做纯对话回退，检查原会话、文本和附件 | 草稿错位、请求超时或头冲突时先检查实际会话 |
| 扩大 | 在独立 Git 副本测试文件模式并核对四类结果 | 文件内容与预期一致才继续 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次 | 可丢弃环境和备份占用磁盘 | 对照宿主版本和入口 | 宿主兼容及安装耗时未测 |
| 持续 | 受跟踪文件副本和恢复 IO | 维护独立版本基线并检查清理 | 长会话存储、并发和延迟未知 |
| 恢复 | 保留独立快照或 Git 检查点 | 分别核对当前对话、草稿和文件 | 未测失败分布或恢复时间 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 同窗重试 | 消息身份和头序号绑定、追加投影标记 | 忙回合、移动端和真实宿主运行表现 |
| 草稿接续 | 当前会话、附件和空文本分支 | 宿主异常或切换中是否回填 |
| 文件恢复 | 本地部分工具和逐文件报告 | 对所有非跟踪副作用的完整回滚 |

> **思考**：[Q02](#research-q02) 同窗回退不等于所有文件恢复，组合模式先更新对话，可留下文件部分失败；相同长度和旧修改时间会让检查器略过差异。[Q01](#research-q01) 草稿回填还依赖当前主视图与宿主服务。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01) 将原会话的持久消息身份直接连到预览，保留已有的头序号校验和对话投影。[Q03](#research-q03) 官方用户动作槽允许同栏扩展共同出现，第三方仍可使用独立入口和同一预览提交链。

持久消息改挂官方动作槽，服务器继续接受序号调用，并按消息 ID 定位投影边界。按钮接管权限可释放，预览和提交共用引擎。文件单独替换与逐项回执保留局部处理能力，未形成覆盖草稿、会话和工作区的整组事务。

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q02](#research-q02) 同窗回退不等于所有文件恢复，组合模式先更新对话，可留下文件部分失败；相同长度和旧修改时间会让检查器略过差异。[Q01](#research-q01) 草稿回填还依赖当前主视图与宿主服务。

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q05](#research-q05) 在可丢弃的 DSH Web 垂直任务先做纯对话回退并核对正确会话的草稿，需要文件模式时单独建立 Git 检查点。只要出现无法复核的回退结果，就先核原会话与工作区再决定下一步。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

已核查固定源码、能力接线和关键失败边界，未运行宿主或受支持的本地与远端工具组合。

- 已检查：作者 README、包清单、源码路径 package.json、README.md、README.zh.md、CHANGELOG.md、cordis.patch.yml、scripts/build.mjs、src/index.ts、src/rewind.ts、src/engine.ts、src/client/rewind-flow.ts、src/client/index.ts、src/snapshot.ts、src/client/action.tsx、src/client/button-face.ts、src/client/popover.ts、src/snapshot-cleanup.ts 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定版本与旧正式报告、旧内嵌源文件。重点核对目标合同、远端排除、回填、动作槽及清理。
- 下一步：仅固定源码，无实机安装、真实宿主、工具运行或移动设备验证。实际 npm 发布与本提交对应关系未核验。

**分析版本**

- **仓库**：[SiriLee/dsh-rewind](https://github.com/SiriLee/dsh-rewind)
- **版本号**：0.27.0-alpha.1（[固定提交 dcb67f3](https://github.com/SiriLee/dsh-rewind/tree/dcb67f36ace3e780908f99ab13937c0342568640)）
- **版本日期**：2026-12-08（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q05](#research-q05) 把对话投影、文字草稿、图片草稿和工作区逐项展示成独立结果，或可减少部分成功时的误续写。应通过包含忙状态、头改变、缺检查点和非空草稿的对照检验。

仅固定源码，无实机安装、真实宿主、工具运行或移动设备验证。实际 npm 发布与本提交对应关系未核验。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 28 | 3981 | — | — | 43799 |
| .mjs | source | 7 | 967 | 677 | 216 | — |
| .tsx | source | 5 | 965 | 611 | 274 | — |
| .ts | source | 30 | 7109 | 4903 | 1694 | — |
| .ts | test | 42 | 8730 | 6951 | 992 | — |

</details>

**活跃度**

[![Issue 未关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/SiriLee/dsh-rewind/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 19](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=19&color=737b86&logo=github)](https://github.com/SiriLee/dsh-rewind/issues?q=is%3Aissue+created%3A2026-11-09T02%3A26%3A15.955Z..2026-12-09T02%3A26%3A15.955Z) [![近30天关闭 19](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=19&color=737b86&logo=github)](https://github.com/SiriLee/dsh-rewind/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-09T02%3A26%3A15.955Z..2026-12-09T02%3A26%3A15.955Z)



统计日期：2026-12-09。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：用户在同窗重试一次改动时，如何独立确认预期的对话、草稿和本地文件分别恢复？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 新版按消息 ID 如何定位同窗回退？

**研究主题**：场景与需求、功能与机制、贡献与相对优势

#### 完整回答

同一 DSH 会话里改写已经发送的需求，用户可从持久消息动作直接打开预览。相较复制文本另开会话，新入口以原会话和稳定消息 ID 开启同一个引擎面板。宿主在目标会话日志内把 ID 换成序号，仍接收旧式纯序号。需要选的是真实用户来源并仍处在会话投影中的消息，内部上下文或已被压缩遮蔽的消息会被拒绝。

确认传入预览返回的会话头序号。宿主按会话互斥提交并比对当前头，冲突不启动取消。需要更改对话且会话还在运行时先请求停止、等空闲，然后重读日志，把停机时追加的结果也纳入重算范围。文件专用模式在仍忙时拒绝，不应终止该轮。对话变动使用追加一个标记事件替换目标及后续可见投影，原始日志未随对话删除。预览先读取日志、等待文件预览后再取当前头序号，代码未证明两者始终来自同一时刻，活跃回合应重新确认实际撤出的范围。

提交成功后，客户端仅在原会话仍是主视图时回写。图片先尝试加入草稿，非空文字不会被覆盖，但图片可能仍加入现有草稿。文本优先使用宿主草稿服务，桌面可归还焦点，手机通过该服务时不主动聚焦。宿主服务异常后的 DOM 回退仍会聚焦内容编辑区，需单测移动端例外。

#### 证据与依据

**依据 1 · 源码核查**：[src/index.ts:388-414](https://github.com/SiriLee/dsh-rewind/blob/dcb67f36ace3e780908f99ab13937c0342568640/src/index.ts#L388-L414)

二选一解析消息 ID 或现有序号，目标限定在选定会话。

<details>
<summary>查看原文（27行）</summary>

```text
  const targetSeqOf = async (payload: Record<string, unknown>, session: Session): Promise<number | Response> => {
    const seq = payload['seq']
    const messageId = payload['messageId']
    if (seq !== undefined) {
      if (messageId !== undefined) return contractFailure('bad-request', 'give seq or messageId, not both')
      if (typeof seq !== 'number' || !Number.isSafeInteger(seq)) {
        return contractFailure('bad-request', 'seq must be an integer')
      }
      return seq
    }
    if (typeof messageId !== 'string' || messageId.length === 0) {
      return contractFailure('bad-request', 'either seq or messageId is required')
    }
    const resolved = seqOfUserMessage(await session.readEvents(), messageId)
    return resolved === undefined
      ? contractFailure('target-missing', `no user message with id ${messageId}`)
      : resolved
  }

  const preview: RewindFetchHandler = async (request) => {
    const parsed = await readContractPayload(request)
    if (!parsed.ok) return parsed.response
    const agent = agentOf(parsed.payload)
    if (agent instanceof Response) return agent
    const seq = await targetSeqOf(parsed.payload, agent.session)
    if (seq instanceof Response) return seq
    const result = await deps.engine.preview({ session: agent.session, seq })
```

</details>

**依据 2 · 源码核查**：[src/rewind.ts:161-187](https://github.com/SiriLee/dsh-rewind/blob/dcb67f36ace3e780908f99ab13937c0342568640/src/rewind.ts#L161-L187)

人类来源、仍可见目标及包括目标的撤回范围。

<details>
<summary>查看原文（27行）</summary>

```text
  // Only a HUMAN user message is a valid rewind boundary: injected
  // context / compaction checkpoints arrive as `user/message` with a
  // non-`'user'` source and must not be rewindable.
  if (!isHumanUserMessageEvent(targetEvent)) {
    throw new RewindError(
      'not-a-user-message',
      `session event at seq ${targetSeq} is not a human user message (${targetEvent.type})`,
    )
  }

  const targetIndex = surface.indexOf(targetSeq)
  if (targetIndex === -1) {
    throw new RewindError(
      'not-on-surface',
      `user message at seq ${targetSeq} is no longer in the model context (shadowed by compaction)`,
    )
  }
  // Rewinding to a message WITHDRAWS it and everything after it (time-travel
  // semantics: the conversation returns to before that message; its content
  // is offered back in the composer for re-sending). The replacement range
  // therefore ALWAYS includes the target.
  const shadowedSeqs = surface.slice(targetIndex)
  return {
    targetSeq,
    targetIndex,
    shadowedSeqs,
    surfaceStart: shadowedSeqs[0]!,
```

</details>

**依据 3 · 源码核查**：[src/engine.ts:287-304](https://github.com/SiriLee/dsh-rewind/blob/dcb67f36ace3e780908f99ab13937c0342568640/src/engine.ts#L287-L304)

预览采用日志并等待文件预览，最后读取头序号。

<details>
<summary>查看原文（18行）</summary>

```text
   * Describe what a commit would do. Read-only and repeatable: it never appends,
   * restores, cancels or mutates checkpoint state.
   */
  async preview(input: {
    readonly session: Session
    readonly seq: number
  }): Promise<EngineResult<PreviewValue>> {
    try {
      const events = await readLog(input.session)
      const plan = planOf(events, input.session, input.seq)
      const files = await this.previewFiles(input.session, targetMessageIdOf(events, plan.targetSeq))
      return {
        ok: true,
        value: {
          headSeq: input.session.seq - 1,
          withdraw: withdrawOf(events, plan.targetSeq),
          files,
        },
```

</details>

**依据 4 · 源码核查**：[src/engine.ts:330-385](https://github.com/SiriLee/dsh-rewind/blob/dcb67f36ace3e780908f99ab13937c0342568640/src/engine.ts#L330-L385)

会话互斥、比对头、模式分流、停止后追加替换事件。

<details>
<summary>查看原文（56行）</summary>

```text
      // Resolve the target event before reserving the session; surface eligibility
      // is checked after the head so a replayed conversation commit reports the
      // stale binding (I2) rather than a generic missing target.
      await this.targetEventOf(session, input.seq)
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
          const events = await readLog(session)
          const plan = planOf(events, session, input.seq)
          if (agent.status !== 'idle') {
            throw new EngineFailureError('turn-running', 'the turn is still running')
          }
          return {
            ok: true,
            value: { files: await this.commitFiles(session, targetMessageIdOf(events, plan.targetSeq)) },
          }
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
        const events = await readLog(session)
        const plan = planOf(events, session, input.seq)
        const messageId = targetMessageIdOf(events, plan.targetSeq)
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
          ...(mode === 'conversation' ? {} : { files: await this.commitFiles(session, messageId) }),
        }
        return { ok: true, value }
```

</details>

**依据 5 · 源码核查**：[src/client/rewind-flow.ts:151-197](https://github.com/SiriLee/dsh-rewind/blob/dcb67f36ace3e780908f99ab13937c0342568640/src/client/rewind-flow.ts#L151-L197)

获取预览和头序号，提交后只尝试向原主视图附图和写空草稿。

<details>
<summary>查看原文（47行）</summary>

```text
  const preview = await previewOverApi(session.sessionId, target)
  if (preview === null) {
    rewindLog.warn('refill', `preview request timed out for ${target}; no rewind`)
    showHint(session.sessionId, textOfFailure('internal'))
    return
  }
  if (preview.kind === 'error') {
    rewindLog.warn('refill', `preview rejected ${target}: ${preview.code}`, preview.message)
    showHint(session.sessionId, textOfFailure(preview.code))
    return
  }
  const withdraw = preview.value.withdraw
  const result = await commitOverApi(session.sessionId, target, preview.value.headSeq, mode)
  if (result === null) {
    rewindLog.warn('refill', `commit request timed out for ${target}`)
    showHint(session.sessionId, textOfFailure('internal'))
    return
  }
  if (result.kind === 'error') {
    rewindLog.warn('refill', `commit rejected ${target}: ${result.code}`, result.message)
    showHint(session.sessionId, textOfFailure(result.code))
    return
  }
  if (result.value.files?.applied === false) {
    rewindLog.warn('refill', `file effect unavailable for ${target}: ${result.value.files.reason}`)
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
      rewindLog.warn('refill', `image restore for ${target} threw`, error)
    }
  }
  if (withdraw.text === '') return
  // Empty-composer guard (Claude Code parity): never clobber a draft the user
  // is already editing.
  if (composerText(session.sessionId).trim() !== '') return
  try {
    setComposerText(session.sessionId, withdraw.text)
```

</details>

**依据 6 · 源码核查**：[src/client/index.ts:236-253](https://github.com/SiriLee/dsh-rewind/blob/dcb67f36ace3e780908f99ab13937c0342568640/src/client/index.ts#L236-L253)

移动端宿主草稿外观不主动聚焦。

<details>
<summary>查看原文（18行）</summary>

```text
    /** Phones and tablets require an explicit tap for text input. */
    const mobile = isMobileDevice()

    /**
     * The session's composer facade (draft write + focus), resolved lazily
     * through `ctx.get`; `scope` is reached via `sessions.scope`. Never throws.
     */
    const composerFacade = (sessionId: string): { setDraft(text: string): void; focus(): void } | undefined => {
      const conversation = (ctx as { get(name: string): unknown }).get('conversation') as { input?: SessionInputResolverLike } | undefined
      const input = conversation?.input
      const scope = (ctx.sessions as { scope?: (id: SessionId) => unknown }).scope?.(sessionId as SessionId)
      if (input === undefined || scope === undefined) return undefined
      return {
        setDraft: (draft: string) => { input.for(scope).setDraft(draft) },
        focus: () => {
          // Mobile: let the user's tap focus and reveal the composer.
          if (!mobile) input.for(scope).focus()
        },
```

</details>

**依据 7 · 源码核查**：[src/client/rewind-flow.ts:59-68](https://github.com/SiriLee/dsh-rewind/blob/dcb67f36ace3e780908f99ab13937c0342568640/src/client/rewind-flow.ts#L59-L68)

DOM 回退仍主动聚焦。

<details>
<summary>查看原文（10行）</summary>

```text
function fillComposerEditable(text: string, sessionId: string): boolean {
  const editable = composerSurface(sessionId)
  if (editable === null) return false
  editable.focus()
  const selection = document.getSelection()
  if (selection !== null) {
    const range = document.createRange()
    range.selectNodeContents(editable)
    selection.removeAllRanges()
    selection.addRange(range)
```

</details>

**依据 8 · 源码核查**：[src/client/rewind-flow.ts:105-120](https://github.com/SiriLee/dsh-rewind/blob/dcb67f36ace3e780908f99ab13937c0342568640/src/client/rewind-flow.ts#L105-L120)

草稿服务不具备或抛错时回退 DOM。

<details>
<summary>查看原文（16行）</summary>

```text
export function writeComposer(text: string, facade: ComposerDraftWriter | undefined, sessionId: string): boolean {
  if (facade !== undefined) {
    try {
      facade.setDraft(text)
      try {
        // The confirm popover held the keyboard; give it back, caret included.
        facade.focus?.()
      } catch {
        // Focus is presentation; the restored draft is what matters.
      }
      return true
    } catch {
      // Fall through to the DOM channel (the facade must never kill the refill).
    }
  }
  return fillComposer(text, sessionId)
```

</details>

#### 缺口

- 未在活跃回合的预览和提交间切换会话、变更消息或触发移动端回退
  **影响**：无法确认实际撤出范围、草稿目标及手机键盘表现
  **进一步探讨**：用两个空会话和延迟工具回调，对照预览、提交后投影、文本／图片草稿并分别测试两条回填路径

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 哪些文件真正进检查点并可恢复？

**研究主题**：功能与机制、缺陷与关键质疑、工程质量与复用、依赖、兼容与流程

#### 完整回答

新版的文件首触发采集只对支持的本地 write、edit 和 apply_patch，并且必须有主会话与可解析的本地文件目标。绑定远端环境、子 Agent 或没有本机路径的后端会跳过，因此修复目标是不要把远端同名文件当本地文件。终端或外部程序修改无此首触发挂载；已进入跟踪的文件后续仍可能在消息边界观察到变化，不能据此保证所有终端副作用都有版本。配置关闭、候选过旧、文件超过上限或采集失败都会带来覆盖缺口。

实际执行时按文件重新生成计划并检查父目录身份和目标类型。文件应被删除时单独删除，恢复则先复制到临时文件再替换，各文件的错误可分别报告。组合模式先改变对话投影，后恢复文件。顶层成功或 applied 只说明有该效果的结果，恢复、删除、跳过和失败清单必须分别审阅。预览和执行共用文件规划的大小与修改时间捷径。若当前文件与副本同长度但内容不同且当前修改时间早于备份，规划直接略过且不加入跳过清单；用户通过外部版本工具得到的结果才能补这类盲点。文件安全检查和独立 per-file 替换不能承诺整组变更原子。

#### 证据与依据

**依据 1 · 源码核查**：[src/index.ts:115-125](https://github.com/SiriLee/dsh-rewind/blob/dcb67f36ace3e780908f99ab13937c0342568640/src/index.ts#L115-L125)

跟踪工具范围。

<details>
<summary>查看原文（11行）</summary>

```text
function isFileCheckpointingEnabled(config: Config | undefined): boolean {
  return config?.fileCheckpointingEnabled?.get() !== false
}

/**
 * Tool names whose mutations the checkpoint tracker follows. `apply_patch`
 * carries its paths inside the patch text, not in `file_path`.
 * `str_replace_editor` is not tracked: it is an optional package, not a
 * default tool.
 */
const TRACKED_TOOLS = new Set(['write', 'edit', 'apply_patch'])
```

</details>

**依据 2 · 源码核查**：[src/index.ts:193-226](https://github.com/SiriLee/dsh-rewind/blob/dcb67f36ace3e780908f99ab13937c0342568640/src/index.ts#L193-L226)

本地路径解析，按远端环境、子 Agent 和工具类型过滤。

<details>
<summary>查看原文（34行）</summary>

```text
async function captureFirstTouch(
  ctx: Context,
  fs: FileSystem,
  workingDirectory: WorkingDirectoryService,
  store: SnapshotStore,
  exec: ToolExecution,
): Promise<void> {
  if (!TRACKED_TOOLS.has(exec.name)) return
  const agent = exec.agent
  if (agent === undefined) return
  if (isSubagentSession(agent.session)) return
  // A remote-environment call edits that machine's files; a local checkpoint would capture the wrong file.
  if (exec.environment !== undefined) return
  const paths = mutationPathsOf(exec)
  if (paths.length === 0) return
  const cwd = await workingDirectory.ensure(agent, exec.signal)
  await ensureStoreSession(store, agent.session, message => ctx.logger.warn(message))
  for (const path of paths) {
    let target: Awaited<ReturnType<FileSystem['resolve']>>
    try {
      target = await fs.resolve(path, { cwd, signal: exec.signal })
    } catch (error) {
      // A genuine resolution failure silently loses this path's checkpoint; a
      // cancelled run is expected and stays silent.
      if (!isFsAbort(error)) {
        ctx.logger.warn(`[dsh-rewind] first-touch resolve failed for ${path}: ${error instanceof Error ? error.message : String(error)}`)
      }
      continue
    }
    // A non-local backend has no host path a node:fs restore could safely touch.
    if (fs.processPathFromHostPath(target.displayPath) === undefined) continue
    const { warnings } = await store.captureFirstTouch(agent.session.id, target.displayPath)
    for (const warning of warnings) ctx.logger.warn(`[dsh-rewind] ${warning}`)
  }
```

</details>

**依据 3 · 源码核查**：[src/snapshot.ts:348-384](https://github.com/SiriLee/dsh-rewind/blob/dcb67f36ace3e780908f99ab13937c0342568640/src/snapshot.ts#L348-L384)

逐文件恢复，单独保存失败和跳过。

<details>
<summary>查看原文（37行）</summary>

```text
  async restoreAfter(sessionId: string, messageId: string): Promise<RestoreOutcome> {
    return await this.withLock(sessionId, async (state) => {
      this.assertUsable(state)
      const plan = await this.planLocked(state, messageId)
      const restored: string[] = []
      const deleted: string[] = []
      const skipped: SkippedPath[] = [...plan.skipped]
      const failed: { path: string; message: string }[] = [...plan.failed]
      if (plan.noCheckpoint) {
        return { restored, deleted, skipped, failed, noCheckpoint: true }
      }
      for (const action of plan.actions) {
        if (!(await parentStillMatches(action.path, action.parent))) {
          skipped.push({ path: action.path, reason: 'parent' })
          continue
        }
        if (await isUnsafeTarget(action.path)) {
          skipped.push({ path: action.path, reason: 'unsafe' })
          continue
        }
        if (action.action === 'delete') {
          try {
            await unlink(action.path)
            deleted.push(action.path)
          } catch (error) {
            if (!isEnoent(error)) failed.push({ path: action.path, message: messageOf(error) })
          }
          continue
        }
        try {
          await this.applyRestore(action)
          restored.push(action.path)
        } catch (error) {
          failed.push({ path: action.path, message: messageOf(error) })
        }
      }
      return { restored, deleted, skipped, failed, noCheckpoint: false }
```

</details>

**依据 4 · 源码核查**：[src/snapshot.ts:628-649](https://github.com/SiriLee/dsh-rewind/blob/dcb67f36ace3e780908f99ab13937c0342568640/src/snapshot.ts#L628-L649)

过大文件显示跳过；同大小且旧时间戳提前略过。

<details>
<summary>查看原文（22行）</summary>

```text
      }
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
```

</details>

**依据 5 · 源码核查**：[src/snapshot.ts:670-694](https://github.com/SiriLee/dsh-rewind/blob/dcb67f36ace3e780908f99ab13937c0342568640/src/snapshot.ts#L670-L694)

单文件以临时副本及改名恢复。

<details>
<summary>查看原文（25行）</summary>

```text
  private async applyRestore(action: Extract<PlannedAction, { action: 'restore' }>): Promise<void> {
    await mkdir(dirname(action.path), { recursive: true })
    const temp = `${action.path}.rewind-tmp`
    try {
      // The target directory is workspace-writable; never follow a symlink an
      // attacker planted at the temp name. EXCL refuses an existing entry.
      await rm(temp, { force: true }).catch(() => undefined)
      await copyFile(action.source, temp, constants.COPYFILE_EXCL)
      const copied = await stat(temp)
      if (copied.size !== action.size) throw new Error(`version ${basename(action.source)} changed size during restore`)
      await this.hooks.beforeRestoreRename?.()
      try {
        await rename(temp, action.path)
      } catch (error) {
        // A read-only target can block replacement on some filesystems. The
        // content is already complete in the temp file; widening the target
        // for the rename never exposes a half-written file.
        const current = await stat(action.path).catch(() => undefined)
        if (current === undefined || (current.mode & 0o200) !== 0) throw error
        await chmod(action.path, current.mode | 0o200).catch(() => undefined)
        await rename(temp, action.path)
      }
      if (action.mode !== undefined) await chmod(action.path, action.mode).catch(() => undefined)
    } finally {
      await rm(temp, { force: true }).catch(() => undefined)
```

</details>

**依据 6 · 源码核查**：[src/engine.ts:369-385](https://github.com/SiriLee/dsh-rewind/blob/dcb67f36ace3e780908f99ab13937c0342568640/src/engine.ts#L369-L385)

组合模式先追加对话投影替换再恢复文件。

<details>
<summary>查看原文（17行）</summary>

```text
        const events = await readLog(session)
        const plan = planOf(events, session, input.seq)
        const messageId = targetMessageIdOf(events, plan.targetSeq)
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
          ...(mode === 'conversation' ? {} : { files: await this.commitFiles(session, messageId) }),
        }
        return { ok: true, value }
```

</details>

**依据 7 · 源码核查**：[src/engine.ts:425-445](https://github.com/SiriLee/dsh-rewind/blob/dcb67f36ace3e780908f99ab13937c0342568640/src/engine.ts#L425-L445)

缺检查点与不支持的存储格式归入不可用，正常回执仍可含失败。

<details>
<summary>查看原文（21行）</summary>

```text
  private async commitFiles(session: Session, messageId: string | undefined): Promise<FilesCommit> {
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

#### 缺口

- 没有在真实工具和远端环境对照本地与远端的实际工作树
  **影响**：不能保证跟踪范围内无遗漏，也不能证明前置排除覆盖所有远端形式
  **进一步探讨**：在一次性 Git 工作区对照本地支持工具、终端、副本和远端环境，核对逐文件内容与报告

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 消息槽、第三方入口和弹层在宿主里如何共存？

**研究主题**：依赖、兼容与流程、工程质量与复用、贡献与相对优势

#### 完整回答

本版持久用户消息动作登记到 DSH 官方槽，通过消息 ID 找到文本块并在弹层先展示；持久消息入口不用旧的行接管方式。未读 steering 仍走头部桥接，其他 steering 仍走消息行层。这使持久消息动作可以与其他插件的同槽动作一起组合，但不能把持久消息入口的兼容性外推到旧宿主。包清单要求 DSH 0.2.3-alpha.4 以上并小于 0.3.0 预发行边界，版本声明本身只约束装载。

第三方独立调用按钮服务的 open 可只加一个触发器，也可先取得按钮权限，隐藏自带动作并关掉已有弹层；释放权限恢复自带动作。已有全接管、本机自有模式、另一按钮占用或卸载后都不应再次获授。预览、提交和回填仍由同一个面板链处理。弹层从实际触发器和内容尺寸选首次上／下方，触发器滚动、视口缩放或内容尺寸变化时重定位，移除触发器时关闭。横向有夹限，但竖向所选侧后续不翻转，所以放大内容、滚动触发器或窗口过小仍应实际验证是否全部可见，不能直接接受永不裁切的发布表述。

#### 证据与依据

**依据 1 · 源码核查**：[package.json:24-38](https://github.com/SiriLee/dsh-rewind/blob/dcb67f36ace3e780908f99ab13937c0342568640/package.json#L24-L38)

当前宿主区间和 Web 入口。

<details>
<summary>查看原文（15行）</summary>

```text
  "engines": {
    "dsh": ">=0.2.3-alpha.4 <0.3.0-0"
  },
  "type": "module",
  "main": "lib/index.js",
  "types": "lib/types/index.d.ts",
  "exports": {
    ".": {
      "types": "./lib/types/index.d.ts",
      "default": "./lib/index.js"
    },
    "./client": {
      "types": "./lib/types/client/index.d.ts",
      "default": "./lib/client.js"
    },
```

</details>

**依据 2 · 源码核查**：[src/client/index.ts:573-609](https://github.com/SiriLee/dsh-rewind/blob/dcb67f36ace3e780908f99ab13937c0342568640/src/client/index.ts#L573-L609)

保留既有消息行和 pending 路径；持久消息官方槽独立注册。

<details>
<summary>查看原文（37行）</summary>

```text
    try {
      yield installRowAction({
        slots: ctx.slots as unknown as SlotLedger,
        render: rewindActionRenderer(
          t,
          canRewindIn,
          (row, anchor) => { openRewindFor(row.sessionId, row.seq, anchor, row.text) },
          takeover,
        ),
      })
    } catch (error) {
      rewindLog.error('action', 'rewind action mount failed', error)
    }

    // The official user-row action seat: registered by id, so a duplicate
    // bundle replaces its own entry instead of adding a second button.
    try {
      yield slots.inject(USER_ACTIONS_SLOT, () => slots.register(
        { name: USER_ACTIONS_SLOT, id: 'dsh-rewind' },
        rewindSlotEntry(
          t,
          canRewindIn,
          (target, anchor, text) => { openRewindFor(target.sessionId, target.messageId, anchor, text) },
          takeover,
        ),
      ))
    } catch (error) {
      rewindLog.error('action', 'rewind action slot registration failed', error)
    }

    // ---- pending (unclaimed) steering retract ----
    // A zero-UI session-scoped anchor; the layer works only while the inbox
    // holds steering rows.
    try {
      yield slots.inject(HEADER_ACTIONS_SLOT, () => slots.register(
        { name: HEADER_ACTIONS_SLOT, id: 'dsh-rewind-pending', order: 1000 },
        createPendingBridge({ sessionOf, setComposerText, restoreImages, t, subscribeLocale, takeover }),
```

</details>

**依据 3 · 源码核查**：[src/client/action.tsx:127-157](https://github.com/SiriLee/dsh-rewind/blob/dcb67f36ace3e780908f99ab13937c0342568640/src/client/action.tsx#L127-L157)

选择对应 ID 的文本块并给新的弹层入口。

<details>
<summary>查看原文（31行）</summary>

```text
/** Join the node's text blocks, matching the host's withdrawal text. */
function textOf(nodes: { values(): readonly ChatNodeText[] }, messageId: string): string {
  for (const node of nodes.values()) {
    if (node.kind !== 'user' || node.data.messageId !== messageId) continue
    return (node.data.content ?? [])
      .map(block => block.type === 'text' ? block.text ?? '' : '')
      .join('')
  }
  return ''
}

/** The official `conversation.chat.user-actions` entry (durable message id). */
export function rewindSlotEntry(
  t: Translate,
  eligible: (sessionId: string) => boolean,
  open: (target: UserActionTarget, anchor: HTMLElement, text: string) => void,
  takeover: TakeoverStore,
): (props: UserActionSlotProps) => ReactNode {
  return function UserActionEntry(props: UserActionSlotProps): ReactNode {
    // The slot carries identity only; the chat store is the client-side text
    // source, so the target line does not wait for the preview transport.
    const nodes = props.useChat(snapshot => snapshot.nodes)
    return gatedEntry(
      t,
      eligible,
      (target: UserActionTarget, anchor) => open(
        { sessionId: target.sessionId, messageId: target.messageId },
        anchor,
        textOf(nodes, target.messageId),
      ),
      takeover,
```

</details>

**依据 4 · 源码核查**：[src/client/button-face.ts:96-138](https://github.com/SiriLee/dsh-rewind/blob/dcb67f36ace3e780908f99ab13937c0342568640/src/client/button-face.ts#L96-L138)

第三方按钮接管、拒绝原因、释放及独立 open。

<details>
<summary>查看原文（43行）</summary>

```text
export function createButtonFace(options: ButtonFaceOptions): ButtonFace {
  let taken = false
  let disposed = false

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
    },
    available(sessionId: string): boolean {
      return !disposed && options.available(sessionId)
    },
```

</details>

**依据 5 · 源码核查**：[src/client/popover.ts:278-305](https://github.com/SiriLee/dsh-rewind/blob/dcb67f36ace3e780908f99ab13937c0342568640/src/client/popover.ts#L278-L305)

竖向择侧一次、横向夹限和触发器脱离处理。

<details>
<summary>查看原文（28行）</summary>

```text
  const preferBelow = placement === 'below'
  /** The side picked on open; scrolling must not flip the panel across the trigger. */
  let side: 'above' | 'below' | null = null

  /** Place the panel on the chosen side, keeping its horizontal edge in the window. */
  const position = (): void => {
    if (!root.isConnected) return
    if (!anchor.isConnected) {
      if (popoverEl === root) closePopover()
      return
    }
    const trigger = anchor.getBoundingClientRect()
    const height = root.offsetHeight
    const width = root.offsetWidth
    if (side === null) {
      const fitsBelow = trigger.bottom + gap + height <= window.innerHeight
      const fitsAbove = trigger.top - gap - height >= 0
      side = preferBelow
        ? (fitsBelow || !fitsAbove ? 'below' : 'above')
        : (fitsAbove || !fitsBelow ? 'above' : 'below')
    }
    const top = side === 'below' ? trigger.bottom + gap : trigger.top - gap - height
    const maxLeft = Math.max(margin, window.innerWidth - margin - width)
    root.style.top = `${Math.round(top)}px`
    root.style.left = `${Math.round(Math.min(Math.max(trigger.left, margin), maxLeft))}px`
  }

  let frame = 0
```

</details>

**依据 6 · 源码核查**：[src/client/popover.ts:338-352](https://github.com/SiriLee/dsh-rewind/blob/dcb67f36ace3e780908f99ab13937c0342568640/src/client/popover.ts#L338-L352)

追踪滚动、缩放、尺寸更新并卸载。

<details>
<summary>查看原文（15行）</summary>

```text
  document.body.append(root)
  position()
  const observer = typeof ResizeObserver === 'undefined' ? null : new ResizeObserver(() => { schedule() })
  observer?.observe(root)
  window.addEventListener('scroll', onScroll, true)
  window.addEventListener('resize', schedule)

  const dispose = (): void => {
    clearTimeout(deferred)
    document.removeEventListener('pointerdown', onPointerDown)
    document.removeEventListener('keydown', onKeyDown, true)
    window.removeEventListener('scroll', onScroll, true)
    window.removeEventListener('resize', schedule)
    observer?.disconnect()
    if (frame !== 0) cancelAnimationFrame(frame)
```

</details>

#### 缺口

- 没有在 Firefox、小尺寸屏幕和共存动作下观察实物弹层
  **影响**：无法证明更换槽、移动焦点和尺寸变化覆盖所有兼容条件
  **进一步探讨**：对受支持版本实测普通消息、steering、本机按钮和第三方接管四种路径

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 检查点生命周期的运维成本在哪里？

**研究主题**：效果与总成本、依赖、兼容与流程、工程质量与复用

#### 完整回答

接受真实用户的步骤前创建消息检查点；不开启文件记录时取消上一活动引用，防止重新启用后把当前变化错误记到过去。新建失败不消耗用户输入，旧版或损坏存储无法恢复时对话仍可独立处理。每会话默认保留最近 100 个检查点，单文件默认大小上限 8 MiB。限制旧历史覆盖和单文件成本，不能保证磁盘总成本小，多会话与许多小文件仍可能累积。

自动清扫默认关闭。开启后在符合条件的用户步骤中触发，配置无效时跳过，根据最后活动日期删除超过保留期的会话目录，并排除当次明确传入的活动会话。清扫并未从实测证明保护所有并行活跃会话；可保留独立 Git 或备份，先核对快照数量和空间，不把自动清理当恢复点。成本包括存储读写、检查点失效后重新恢复和核对逐项进度。与旧源码比，这部分保留行为基本沿用，不能从本版界面改进推断录制成本下降。

#### 证据与依据

**依据 1 · 源码核查**：[src/index.ts:691-705](https://github.com/SiriLee/dsh-rewind/blob/dcb67f36ace3e780908f99ab13937c0342568640/src/index.ts#L691-L705)

新会话加载并处理不可用文件记录的旁路。

<details>
<summary>查看原文（15行）</summary>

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
      const { warnings } = await store.loadSession(await storeSessionOf(session), { force: true })
      for (const warning of warnings) ctx.logger.warn(`[dsh-rewind] ${warning}`)
    } catch (error) {
      ctx.logger.warn(`[dsh-rewind] checkpoint store load failed for ${session.id}: ${error instanceof Error ? error.message : String(error)}`)
    }
```

</details>

**依据 2 · 源码核查**：[src/index.ts:708-746](https://github.com/SiriLee/dsh-rewind/blob/dcb67f36ace3e780908f99ab13937c0342568640/src/index.ts#L708-L746)

真实用户步骤、文件记录开关及失败后放弃活动引用。

<details>
<summary>查看原文（39行）</summary>

```text
  // Pre-step is the message boundary: after `next()` so a rejected step or a
  // later listener's rewrite is honored, before `step()` appends the user
  // messages and before any model/tool work. `prepend` makes this the
  // outermost listener, so the decision is final. The boundary only needs the
  // store, so it is registered globally: a missing or remounted fs service
  // cannot silently stop checkpoint creation.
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
```

</details>

**依据 3 · 源码核查**：[src/snapshot.ts:70-79](https://github.com/SiriLee/dsh-rewind/blob/dcb67f36ace3e780908f99ab13937c0342568640/src/snapshot.ts#L70-L79)

文件大小与会话保留上限。

<details>
<summary>查看原文（10行）</summary>

```text
/**
 * A regular file larger than this is NOT versioned. The cap keeps one oversized
 * file from dominating the store: an over-cap state produces no new version, and
 * a restore skips it while it stays over the cap. Exposed as the `maxFileBytes`
 * config field (`0` disables it).
 */
export const DEFAULT_MAX_FILE_BYTES = 8 * 1024 * 1024

/** Newest checkpoints kept per session (also the rewind candidate window). */
export const RETAINED_CHECKPOINTS = 100
```

</details>

**依据 4 · 源码核查**：[src/snapshot-cleanup.ts:24-33](https://github.com/SiriLee/dsh-rewind/blob/dcb67f36ace3e780908f99ab13937c0342568640/src/snapshot-cleanup.ts#L24-L33)

默认清理关闭，默认候选闲置阈值。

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

**依据 5 · 源码核查**：[src/snapshot-cleanup.ts:84-94](https://github.com/SiriLee/dsh-rewind/blob/dcb67f36ace3e780908f99ab13937c0342568640/src/snapshot-cleanup.ts#L84-L94)

配置有效、开启且仍活跃才调用清理。

<details>
<summary>查看原文（11行）</summary>

```text
  try {
    const loaded = await deps.readConfig()
    if (!loaded.ok) {
      deps.log(`[dsh-rewind] snapshot cleanup config invalid; auto-cleanup skipped: ${loaded.error}`)
      return
    }
    if (!loaded.config.enabled) return
    if (isAborted(deps.signal)) return
    await deps.pruner.pruneStale({ keepActiveId: sessionId, maxAgeDays: loaded.config.maxAgeDays })
  } catch (error) {
    deps.log(`[dsh-rewind] snapshot auto-cleanup failed: ${error instanceof Error ? error.message : String(error)}`)
```

</details>

**依据 6 · 源码核查**：[src/snapshot.ts:422-443](https://github.com/SiriLee/dsh-rewind/blob/dcb67f36ace3e780908f99ab13937c0342568640/src/snapshot.ts#L422-L443)

只从清理传参识别需排除的当前会话目录；过期目录按日期处理。

<details>
<summary>查看原文（22行）</summary>

```text
    for (const name of names) {
      const full = join(this.root, name)
      const st = await lstat(full).catch(() => undefined)
      if (st === undefined || !st.isDirectory()) continue
      scanned++
      if (keepActiveId !== undefined && safeSessionId(keepActiveId) === name) {
        skippedActive++
        remainingBytes += (await dirSizeAndLastActive(full)).size
        continue
      }
      const { size, lastActiveMs } = await dirSizeAndLastActive(full)
      if (lastActiveMs < cutoffMs) {
        deleted++
        freedBytes += size
        if (!dryRun) await rm(full, { recursive: true, force: true })
      } else {
        kept++
        remainingBytes += size
      }
    }
    if (!dryRun) await this.forgetMissingSessions()
    return report()
```

</details>

#### 缺口

- 未测真实磁盘增长、宿主多会话中的清理竞争和大历史等待
  **影响**：难以给出保存周期与文件规模的实际开销
  **进一步探讨**：在一次性实例记录检查点数量、空间和同时打开多个会话时的干跑差异

<a id="research-q05"></a>

<a id="detail-section-15"></a>

### Q05 · 何时值得试用，怎样避免误续写？

**研究主题**：新假设与验证、采用判断、效果与总成本

#### 完整回答

适用任务是在固定 DSH Web 内重新发出已知用户消息、观察随后输出，先选择可丢弃会话与纯对话模式。检查撤回的消息和后续可见内容、正确会话的草稿以及变更前后的日志；非空文字草稿会保留，不能把未回填当作宿主撤回失败。出现头冲突、提交超时、错误会话、已压缩目标或不可核对的恢复结果时，先看原会话和文件实际状态再决定，不直接重试。需要文件模式时只用一次性 Git 工作区和独立检查点，按恢复、删除、跳过、失败四类清单并对照内容和状态，再继续下一条消息。

一个可验证的设计是假定把投影、文字、图片与各文件状态独立展示，能减少误把部分成功当成全部完成。可用两组包含过期头、忙状态、非空草稿和缺检查点的合成任务，对比目前依赖面板和日志的路径与显式效果清单，观察后续发送前识别失败的比例及人工检查步骤。若独立回执没有降低误续写，或没有降低文件核对负担，则不支持新增交互。

#### 证据与依据

**依据 1 · 源码核查**：[src/client/rewind-flow.ts:151-199](https://github.com/SiriLee/dsh-rewind/blob/dcb67f36ace3e780908f99ab13937c0342568640/src/client/rewind-flow.ts#L151-L199)

预览、拒绝、成功后的回填与非空草稿分支。

<details>
<summary>查看原文（49行）</summary>

```text
  const preview = await previewOverApi(session.sessionId, target)
  if (preview === null) {
    rewindLog.warn('refill', `preview request timed out for ${target}; no rewind`)
    showHint(session.sessionId, textOfFailure('internal'))
    return
  }
  if (preview.kind === 'error') {
    rewindLog.warn('refill', `preview rejected ${target}: ${preview.code}`, preview.message)
    showHint(session.sessionId, textOfFailure(preview.code))
    return
  }
  const withdraw = preview.value.withdraw
  const result = await commitOverApi(session.sessionId, target, preview.value.headSeq, mode)
  if (result === null) {
    rewindLog.warn('refill', `commit request timed out for ${target}`)
    showHint(session.sessionId, textOfFailure('internal'))
    return
  }
  if (result.kind === 'error') {
    rewindLog.warn('refill', `commit rejected ${target}: ${result.code}`, result.message)
    showHint(session.sessionId, textOfFailure(result.code))
    return
  }
  if (result.value.files?.applied === false) {
    rewindLog.warn('refill', `file effect unavailable for ${target}: ${result.value.files.reason}`)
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
      rewindLog.warn('refill', `image restore for ${target} threw`, error)
    }
  }
  if (withdraw.text === '') return
  // Empty-composer guard (Claude Code parity): never clobber a draft the user
  // is already editing.
  if (composerText(session.sessionId).trim() !== '') return
  try {
    setComposerText(session.sessionId, withdraw.text)
  } catch (error) {
    rewindLog.warn('refill', `composer refill ${target} threw`, error)
```

</details>

**依据 2 · 源码核查**：[src/index.ts:431-464](https://github.com/SiriLee/dsh-rewind/blob/dcb67f36ace3e780908f99ab13937c0342568640/src/index.ts#L431-L464)

提交分别返回会话与文件效果及明细。

<details>
<summary>查看原文（34行）</summary>

```text
    if (!parsed.ok) return parsed.response
    const agent = agentOf(parsed.payload)
    if (agent instanceof Response) return agent
    const seq = await targetSeqOf(parsed.payload, agent.session)
    if (seq instanceof Response) return seq
    const headSeq = parsed.payload['headSeq']
    const mode = parsed.payload['mode']
    if (typeof headSeq !== 'number' || !Number.isSafeInteger(headSeq)) {
      return contractFailure('bad-request', 'headSeq must be an integer')
    }
    if (mode !== 'conversation' && mode !== 'files' && mode !== 'both') {
      return contractFailure('bad-request', 'mode must be conversation, files or both')
    }
    const result = await deps.engine.commit({ agent, seq, headSeq, mode })
    if (!result.ok) {
      if (result.code === 'internal') deps.logError(`[dsh-rewind] commit failed: ${result.message}`)
      return contractFailure(result.code, result.message)
    }
    await deps.syncFiles(agent, result.value.files)
    const value: Record<string, unknown> = {}
    if (result.value.conversation !== undefined) value['conversation'] = result.value.conversation
    const files = result.value.files
    if (files !== undefined) {
      value['files'] = files.applied
        ? {
          applied: true,
          restored: files.restored,
          deleted: files.deleted,
          skipped: files.skipped,
          failed: files.failed,
        }
        : { applied: false, reason: files.reason }
    }
    return contractSuccess(value)
```

</details>

**依据 3 · 源码核查**：[src/engine.ts:330-365](https://github.com/SiriLee/dsh-rewind/blob/dcb67f36ace3e780908f99ab13937c0342568640/src/engine.ts#L330-L365)

头改变、同时提交和忙状态会导致不同拒绝。

<details>
<summary>查看原文（36行）</summary>

```text
      // Resolve the target event before reserving the session; surface eligibility
      // is checked after the head so a replayed conversation commit reports the
      // stale binding (I2) rather than a generic missing target.
      await this.targetEventOf(session, input.seq)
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
          const events = await readLog(session)
          const plan = planOf(events, session, input.seq)
          if (agent.status !== 'idle') {
            throw new EngineFailureError('turn-running', 'the turn is still running')
          }
          return {
            ok: true,
            value: { files: await this.commitFiles(session, targetMessageIdOf(events, plan.targetSeq)) },
          }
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
```

</details>

**依据 4 · 源码核查**：[src/snapshot.ts:628-645](https://github.com/SiriLee/dsh-rewind/blob/dcb67f36ace3e780908f99ab13937c0342568640/src/snapshot.ts#L628-L645)

用户不能只根据空恢复清单确认文件内容不变。

<details>
<summary>查看原文（18行）</summary>

```text
      }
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
```

</details>

#### 缺口

- 未做同任务真实宿主体验，也没有观察用户在部分成功场景中如何继续操作
  **影响**：不能量化节省时间或确认新增设计价值
  **进一步探讨**：用合成工作区记录正确目标、内容一致及识别部分成功的操作数量

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)
