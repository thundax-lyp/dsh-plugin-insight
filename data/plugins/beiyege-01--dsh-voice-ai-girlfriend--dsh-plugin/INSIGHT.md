# DSH Voice AI Girlfriend

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)

源码版本：[e0af648](https://github.com/beiyege-01/dsh-voice-ai-girlfriend/tree/e0af648479901fa26e80ec35737a3d611db26886/dsh-plugin)

<!-- BEGIN META -->
[![GitHub ★ 1,160](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=1%2C160&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/beiyege-01/dsh-voice-ai-girlfriend)
<!-- END META -->

> **功能**：在 DSH 对话区接入语音识别、回复朗读、伴随窗口和 QQ 消息桥。

> **亮点**：新回复按句交给播放队列，插话可以打断当前合成，减少来回切换朗读软件。[Q02](#research-q02)

> **主要限制**：停止会清空等待队列，已经交给识别服务的最后一段仍可能送进会话。[Q01](#research-q01)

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
  - [Q01 · 录音停止后还有消息可能送出吗？](#detail-section-11)
  - [Q02 · 回复怎样从文本进入播放，打断意味着什么？](#detail-section-12)
  - [Q03 · 除了麦克风还有什么输入，如何控制试用范围？](#detail-section-13)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：希望减少键盘操作的用户可以了解会话内连续听写和朗读的衔接。[Q01](#research-q01)

系统听写后手动发送多一步确认，也更容易在提交前纠错。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 语音输入 | 自动转入会话 | 依赖独立桥 |
| 回复朗读 | 顺序播放 | 不能保证每句成功 |
| 外部消息 | 桥接会话文本 | 转发范围需核实 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| 浏览器麦克风与音频处理 | 听写必需 | 采集语音 | 启动可能失败 |
| 独立语音桥 | 语音必需 | 识别与合成 | 缺失时输入输出受阻 |
| 外部消息服务 | QQ 功能需要 | 消息转发 | 真实范围需单独确认 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 准备 | 确认独立环境和消息范围 | 不接真实联系人 |
| 加载 | 核对会话与麦克风状态 | 失败退回文字 |
| 观察 | 使用无敏感测试句 | 比对识别和会话文本 |
| 退出 | 停止录音并核查待处理消息 | 出现迟到提交则停用 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次使用 | 本地音频与桥服务 | 核对权限和通道 | 部署工时未知 |
| 持续使用 | 识别、合成与模型资源 | 修正识别错误 | 单句费用未知 |
| 失败恢复 | 重复请求 | 检查已发送文本 | 外部消息能否撤回未知 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 听写 | 识别后自动提交 | 误发率 |
| 朗读 | 按句请求播放 | 实际听完率 |

> **思考**：停止会清空等待队列，已经交给识别服务的最后一段仍可能送进会话。[Q01](#research-q01)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：新回复按句交给播放队列，插话可以打断当前合成，减少来回切换朗读软件。[Q02](#research-q02)

合成有中止信号和返回检查，识别队列则要另行处理已发出的请求。

<a id="detail-section-5"></a>

### 1.4 主要限制

停止会清空等待队列，已经交给识别服务的最后一段仍可能送进会话。[Q01](#research-q01)

<a id="detail-section-6"></a>

### 1.5 使用建议

暂用系统听写。先在隔离会话验证停止后的末句和外部连接，再判断能否接受自动提交。[Q03](#research-q03)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

已核查前端语音和消息接线。真实识别表现、桥端行为和确认设计未测。

- 已检查：作者 README、包清单、源码路径 dsh-plugin/package.json、dsh-plugin/cordis.patch.yml、dsh-plugin/src/client/index.ts、dsh-plugin/src/client/VoiceToolbar.tsx、dsh-plugin/src/client/voice/recorder.ts、dsh-plugin/src/client/MicButton.tsx、dsh-plugin/src/client/bridge.ts、dsh-plugin/src/client/voice/reply-listener.tsx、dsh-plugin/src/client/voice/speaker.ts、dsh-plugin/src/client/voice/qq-bridge.tsx 及固定范围 inventory；组件：dsh-plugin。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：只核查 DSH 子包，未运行语音服务、外部聊天或伴随窗口。
- 下一步：用延迟识别样例比较停止时刻与实际提交时刻。

**分析版本**

- **仓库**：[beiyege-01/dsh-voice-ai-girlfriend](https://github.com/beiyege-01/dsh-voice-ai-girlfriend)
- **版本号**：0.4.0（[固定提交 e0af648](https://github.com/beiyege-01/dsh-voice-ai-girlfriend/tree/e0af648479901fa26e80ec35737a3d611db26886)）
- **版本日期**：2026-11-02（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

可对延迟返回的识别结果增加发送确认，检验误发减少量能否抵消等待。[Q03](#research-q03)

用延迟识别样例比较停止时刻与实际提交时刻。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .mjs | source | 1 | 107 | 83 | 18 | — |
| .md | source | 1 | 80 | — | — | 1278 |
| .tsx | source | 13 | 2433 | 1854 | 425 | — |
| .ts | source | 13 | 1306 | 906 | 309 | — |

</details>

**活跃度**

[![Issue 未关闭 4](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=4&color=737b86&logo=github)](https://github.com/beiyege-01/dsh-voice-ai-girlfriend/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=0&color=737b86&logo=github)](https://github.com/beiyege-01/dsh-voice-ai-girlfriend/issues?q=is%3Aissue+created%3A2026-11-17T10%3A54%3A07.468Z..2026-12-17T10%3A54%3A07.468Z) [![近30天关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/beiyege-01/dsh-voice-ai-girlfriend/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-17T10%3A54%3A07.468Z..2026-12-17T10%3A54%3A07.468Z)



统计日期：2026-12-17。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：免键盘对话能否明确区分录音停止、消息发送和回复播放？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 录音停止后还有消息可能送出吗？

**研究主题**：功能与机制、缺陷与关键质疑、工程质量与复用

#### 完整回答

主要逻辑在网页端。工具栏通过插槽获得会话发送函数，录音依赖浏览器麦克风和音频处理模块。每段音频按顺序送到语音桥，识别得到非空文本后直接调用会话提示。会话正在运行且开关允许时使用引导模式，否则排队。会话不可用、桥接错误或提示失败都会打断这一段。

停止按钮会结束录音并清空队列，但正在等待识别的片段已经取出。识别请求没有带取消信号，等待结束到发送之间也没有再次检查录音状态。因此点击停止后仍有最后一段被提交的可能。需要逐字确认的内容应使用文字输入，不能把停止录音当作撤回。

#### 证据与依据

**依据 1 · 源码核查**：[dsh-plugin/package.json:16-26](https://github.com/beiyege-01/dsh-voice-ai-girlfriend/blob/e0af648479901fa26e80ec35737a3d611db26886/dsh-plugin/package.json#L16-L26)

声明网页依赖。

<details>
<summary>查看原文（11行）</summary>

```text
  "dsh": {
    "bundle": {
      "patch": "./cordis.patch.yml"
    },
    "client": {
      "platform": "web",
      "inject": [
        "@deepseek-ai/dsh-client-locale",
        "@deepseek-ai/dsh-client-runtime",
        "@deepseek-ai/dsh-client-ui-conversation"
      ]
```

</details>

**依据 2 · 源码核查**：[dsh-plugin/cordis.patch.yml:2-4](https://github.com/beiyege-01/dsh-voice-ai-girlfriend/blob/e0af648479901fa26e80ec35737a3d611db26886/dsh-plugin/cordis.patch.yml#L2-L4)

加载组件。

```text
- insert:
    - id: voice-ai-girlfriend
      name: '@beiyege-01/dsh-voice-ai-girlfriend'
```

**依据 3 · 源码核查**：[dsh-plugin/src/client/index.ts:122-131](https://github.com/beiyege-01/dsh-voice-ai-girlfriend/blob/e0af648479901fa26e80ec35737a3d611db26886/dsh-plugin/src/client/index.ts#L122-L131)

插槽传入会话能力。

<details>
<summary>查看原文（10行）</summary>

```text
  ctx.slots.inject('conversation.input.dock', () => ctx.slots.register(
    {
      name: 'conversation.input.dock',
      id: 'voice-toolbar',
      order: 0,
      locale: NS,
      inject: injectFace,
    },
    VoiceToolbar,
  ))
```

</details>

**依据 4 · 源码核查**：[dsh-plugin/src/client/VoiceToolbar.tsx:58-60](https://github.com/beiyege-01/dsh-voice-ai-girlfriend/blob/e0af648479901fa26e80ec35737a3d611db26886/dsh-plugin/src/client/VoiceToolbar.tsx#L58-L60)

麦克风按钮。

```text
      <PersonaToggle {...personaProps} />
      <MicButton {...micProps} />
      <VoiceToggle {...voiceProps} />
```

**依据 5 · 源码核查**：[dsh-plugin/src/client/voice/recorder.ts:148-160](https://github.com/beiyege-01/dsh-voice-ai-girlfriend/blob/e0af648479901fa26e80ec35737a3d611db26886/dsh-plugin/src/client/voice/recorder.ts#L148-L160)

浏览器采集与音频模块。

<details>
<summary>查看原文（13行）</summary>

```text
    const stream = await navigator.mediaDevices.getUserMedia({
      audio: {
        echoCancellation: true,
        noiseSuppression: true,
        autoGainControl: true,
      },
    })
    this.stream = stream
    const workletUrl = URL.createObjectURL(
      new Blob([MIC_CAPTURE_WORKLET_SOURCE], { type: 'text/javascript' }),
    )
    try {
      await ctx.audioWorklet.addModule(workletUrl)
```

</details>

**依据 6 · 源码核查**：[dsh-plugin/src/client/MicButton.tsx:76-101](https://github.com/beiyege-01/dsh-voice-ai-girlfriend/blob/e0af648479901fa26e80ec35737a3d611db26886/dsh-plugin/src/client/MicButton.tsx#L76-L101)

先取出片段再等待，停止时清队列。

<details>
<summary>查看原文（26行）</summary>

```text
        if (recorderRef.current === null) break // user stopped listening
        const pcm = queueRef.current.shift()!
        setPhase('transcribing')
        try {
          const { text } = await stt(pcm)
          if (text !== undefined && text.trim() !== '') {
            await sendText(text.trim())
          }
        } catch (err) {
          console.error('[ui-voice] stt/send failed:', err)
        }
      }
    } finally {
      drainRunningRef.current = false
      setPhase(recorderRef.current !== null ? 'listening' : 'idle')
    }
  }, [sendText])

  const toggle = useCallback(async () => {
    if (recorderRef.current !== null) {
      // Stop: end continuous listening, drop any queued utterances.
      recorderRef.current.stop()
      recorderRef.current = null
      queueRef.current = []
      setPhase('idle')
      return
```

</details>

**依据 7 · 源码核查**：[dsh-plugin/src/client/bridge.ts:34-47](https://github.com/beiyege-01/dsh-voice-ai-girlfriend/blob/e0af648479901fa26e80ec35737a3d611db26886/dsh-plugin/src/client/bridge.ts#L34-L47)

音频请求与错误。

<details>
<summary>查看原文（14行）</summary>

```text
export async function stt(pcm16: ArrayBuffer): Promise<{ text: string; language?: string }> {
  const resp = await fetch(`${bridgeBase()}/api/stt`, {
    method: 'POST',
    headers: {
      'Content-Type': 'application/octet-stream',
      'X-Max-Audio-Sec': '30',
    },
    body: pcm16,
  })
  if (!resp.ok) {
    const body = await resp.text().catch(() => '')
    throw new Error(`voice bridge /api/stt failed: ${resp.status} ${body}`.trim())
  }
  return resp.json() as Promise<{ text: string; language?: string }>
```

</details>

**依据 8 · 源码核查**：[dsh-plugin/src/client/index.ts:67-89](https://github.com/beiyege-01/dsh-voice-ai-girlfriend/blob/e0af648479901fa26e80ec35737a3d611db26886/dsh-plugin/src/client/index.ts#L67-L89)

会话判断、模式和发送。

<details>
<summary>查看原文（23行）</summary>

```text
    sendText: async (text: string) => {
      if (sessionId === undefined) throw new Error('[ui-voice] no session scope for sendText')
      const binding = ctx.sessions.binding(sessionId)
      const session = binding?.session
      if (session === undefined) throw new Error('[ui-voice] session unavailable for sendText')
      // Voice input must send IMMEDIATELY: when the agent's turn is still
      // running (my reply streaming), a plain queue would sit as a pending
      // item in the input dock, needing a manual send — the "second sentence
      // stuck" bug. Default: steer, which interrupts the running turn.
      // The BusyToggle flips this to pure queue for continuous conversation
      // (let the current turn finish, then the sentence auto-sends).
      const running = session.getSnapshot()?.running === true
      let interrupt = true
      try {
        interrupt = localStorage.getItem('s2s.voice.interrupt') !== '0'
      } catch {
        // persistence unavailable — fall back to the interrupt default
      }
      const mode = running && interrupt ? 'steer' : 'queue'
      const result = await session.prompt([{ type: 'text', text }], mode)
      if (!result.ok) {
        throw new Error(`[ui-voice] prompt failed: ${result.error.code}: ${result.error.message}`)
      }
```

</details>

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 回复怎样从文本进入播放，打断意味着什么？

**研究主题**：功能与机制、贡献与相对优势、缺陷与关键质疑

#### 完整回答

相比用系统听写输入再逐段复制到朗读软件，插件在会话内追踪回复节点，按位置排列新句子，依次向桥请求语音。请求前和返回时都检查开关与打断标志，音频交给播放队列。插话时会停止播放并中止当前合成请求，同时通知伴随窗口。

监听器在取音频前已更新句子计数，失败分支只记录异常。这个计数适合减少重复请求，却不能证明听到了整段，也不保证失败句自动补读。插话对播放的处理与会话是否排队是两个决定，无法依靠静音判断模型是否停止。应以对话文本为准。

#### 证据与依据

**依据 1 · 源码核查**：[dsh-plugin/src/client/index.ts:147-157](https://github.com/beiyege-01/dsh-voice-ai-girlfriend/blob/e0af648479901fa26e80ec35737a3d611db26886/dsh-plugin/src/client/index.ts#L147-L157)

注册回复监听。

<details>
<summary>查看原文（11行）</summary>

```text
  // Hidden per-session reply listener: speaks finalized assistant text.
  ctx.slots.inject('conversation.input.left', () => ctx.slots.register(
    {
      name: 'conversation.input.left',
      id: 'voice-reply',
      order: 90,
      locale: NS,
      inject: injectFace,
    },
    ReplySpeakerMount,
  ))
```

</details>

**依据 2 · 源码核查**：[dsh-plugin/src/client/voice/reply-listener.tsx:313-342](https://github.com/beiyege-01/dsh-voice-ai-girlfriend/blob/e0af648479901fa26e80ec35737a3d611db26886/dsh-plugin/src/client/voice/reply-listener.tsx#L313-L342)

句子计数、排序、请求与失败。

<details>
<summary>查看原文（30行）</summary>

```text
      const spoken = spokenRef.current.get(node.key) ?? 0
      if (speakable.length > spoken) {
        for (let i = spoken; i < speakable.length; i++) {
          jobs.push({ anchor: node.anchorSeq, key: node.key, index: i, sentence: speakable[i]! })
        }
        spokenRef.current.set(node.key, speakable.length)
      }
    }
    if (jobs.length === 0) return
    jobs.sort((a, b) => (a.anchor - b.anchor) || (a.index - b.index))

    // Chain the fetches serially (order preserved; playback pipelines via the
    // speaker queue). Each step re-checks voice/interrupt so an abort stops
    // the rest of the chain.
    chainRef.current = jobs.reduce(
      (chain, job) => chain.then(() => {
        if (interruptRef.current || !voiceEnabled()) return
        const controller = new AbortController()
        _registerTtsAbort(controller)
        return tts(job.sentence, controller.signal)
          .then((wav) => {
            if (interruptRef.current || !voiceEnabled()) return
            speaker.speak(wav)
          })
          .catch((err) => {
            if ((err as Error | undefined)?.name !== 'AbortError') {
              console.error('[ui-voice] reply TTS failed:', err)
            }
          })
          .finally(() => _registerTtsAbort(null))
```

</details>

**依据 3 · 源码核查**：[dsh-plugin/src/client/bridge.ts:55-63](https://github.com/beiyege-01/dsh-voice-ai-girlfriend/blob/e0af648479901fa26e80ec35737a3d611db26886/dsh-plugin/src/client/bridge.ts#L55-L63)

语音请求可传中止信号。

```text
    body: JSON.stringify({ text }),
  }
  if (signal !== undefined) init.signal = signal
  const resp = await fetch(`${bridgeBase()}/api/tts`, init)
  if (!resp.ok) {
    const body = await resp.text().catch(() => '')
    throw new Error(`voice bridge /api/tts failed: ${resp.status} ${body}`.trim())
  }
  return resp.arrayBuffer()
```

**依据 4 · 源码核查**：[dsh-plugin/src/client/voice/speaker.ts:49-61](https://github.com/beiyege-01/dsh-voice-ai-girlfriend/blob/e0af648479901fa26e80ec35737a3d611db26886/dsh-plugin/src/client/voice/speaker.ts#L49-L61)

按队列尝试播放。

<details>
<summary>查看原文（13行）</summary>

```text
    try {
      const ctx = this.ctx ?? (this.ctx = new AudioContext())
      if (ctx.state === 'suspended') {
        try {
          await ctx.resume()
        } catch {
          // best-effort
        }
      }
      while (this.queue.length > 0 && !this.disposed) {
        const wav = this.queue.shift()!
        await this.playOne(ctx, wav)
      }
```

</details>

**依据 5 · 源码核查**：[dsh-plugin/src/client/index.ts:104-112](https://github.com/beiyege-01/dsh-voice-ai-girlfriend/blob/e0af648479901fa26e80ec35737a3d611db26886/dsh-plugin/src/client/index.ts#L104-L112)

中止合成并停止播放。

```text
      // Mic barge-in: stop playback, abort the in-flight TTS request, and ask
      // the reply listener to swallow the rest of the current reply.
      speaker.stop()
      activeTtsController?.abort()
      activeTtsController = null
      // 用户占用麦克风/说话：同时停止数字人视频播放（只停播放，不涉及
      // 桥接的生成任务与磁盘文件）。
      companion.notifyMicInterrupt()
      interruptHandler?.()
```

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 除了麦克风还有什么输入，如何控制试用范围？

**研究主题**：场景与需求、依赖、兼容与流程、采用判断、效果与总成本、新假设与验证

#### 完整回答

希望减少键盘输入的人还需检查外部消息范围。网页另注册 QQ 桥，收到匹配的非空文本也会调用同一会话发送函数。连接断开可重试，回复路径可将文本交给连接。关闭麦克风不能证明这些通道都已停用。独立桥如何处理、保留音频和转发文本不在子包证据内。

建议先观察，在单独测试会话和无真实外部联系人的环境确认输入去向、模型调用数与退出行为。可试验为未完成识别加一层发送前确认，与当前流程及系统听写比较。使用延迟回执，记录停止后意外提交次数、每句纠正时间和额外调用费。若确认增加等待却未减少误发，优先使用系统听写后手动发送。

#### 证据与依据

**依据 1 · 源码核查**：[dsh-plugin/src/client/index.ts:171-182](https://github.com/beiyege-01/dsh-voice-ai-girlfriend/blob/e0af648479901fa26e80ec35737a3d611db26886/dsh-plugin/src/client/index.ts#L171-L182)

另有消息桥挂载。

<details>
<summary>查看原文（12行）</summary>

```text
  // Hidden QQ bridge: private-message inbound -> sendText; settled replies ->
  // bridge -> TTS voice -> QQ. Renders null; no-op when qq disabled.
  ctx.slots.inject('conversation.input.left', () => ctx.slots.register(
    {
      name: 'conversation.input.left',
      id: 'voice-qq-bridge',
      order: 96,
      locale: NS,
      inject: injectFace,
    },
    QQBridge,
  ))
```

</details>

**依据 2 · 源码核查**：[dsh-plugin/src/client/voice/qq-bridge.tsx:65-86](https://github.com/beiyege-01/dsh-voice-ai-girlfriend/blob/e0af648479901fa26e80ec35737a3d611db26886/dsh-plugin/src/client/voice/qq-bridge.tsx#L65-L86)

连接、入站文本与重连。

<details>
<summary>查看原文（22行）</summary>

```text
  useEffect(() => {
    let closed = false
    let ws: WebSocket | null = null
    const connect = () => {
      if (closed) return
      ws = new WebSocket(qqWsUrl())
      ws.onopen = () => { wsRef.current = ws }
      ws.onmessage = (event) => {
        try {
          const msg = JSON.parse(String(event.data)) as { type?: string; text?: string }
          if (msg.type === 'qq_message' && typeof msg.text === 'string' && msg.text.trim() !== '') {
            void sendText(msg.text.trim()).catch((err) => {
              console.error('[ui-voice] qq inject failed:', err)
            })
          }
        } catch {
          // malformed frame — ignore
        }
      }
      ws.onclose = () => {
        if (wsRef.current === ws) wsRef.current = null
        if (!closed) setTimeout(connect, 3000)
```

</details>

**依据 3 · 源码核查**：[dsh-plugin/src/client/voice/qq-bridge.tsx:132-138](https://github.com/beiyege-01/dsh-voice-ai-girlfriend/blob/e0af648479901fa26e80ec35737a3d611db26886/dsh-plugin/src/client/voice/qq-bridge.tsx#L132-L138)

回复文本发往连接。

```text
    const open = ws !== null && ws.readyState === WebSocket.OPEN
    const sendQq = (pick: TurnPick): void => {
      if (pick.anchor <= lastReplyAnchorRef.current) return
      lastReplyAnchorRef.current = pick.anchor
      if (open) ws.send(JSON.stringify({ type: 'reply', text: pick.text }))
    }
    for (const [ua, { first, last }] of perUserTurn) {
```

**依据 4 · 源码核查**：[dsh-plugin/src/client/MicButton.tsx:79-85](https://github.com/beiyege-01/dsh-voice-ai-girlfriend/blob/e0af648479901fa26e80ec35737a3d611db26886/dsh-plugin/src/client/MicButton.tsx#L79-L85)

识别结果直接发送。

```text
        try {
          const { text } = await stt(pcm)
          if (text !== undefined && text.trim() !== '') {
            await sendText(text.trim())
          }
        } catch (err) {
          console.error('[ui-voice] stt/send failed:', err)
```

#### 缺口

- 语音桥与外部消息配置下的真实范围和延迟未核实。
  **影响**：无法确认停听后没有额外请求或转发。
  **进一步探讨**：在隔离环境对照录音、会话和外部桥的时间记录。

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)
