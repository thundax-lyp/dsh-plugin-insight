# DSH 语音 AI 女友插件

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)

源码版本：[e0af648](https://github.com/beiyege-01/dsh-voice-ai-girlfriend/tree/e0af648479901fa26e80ec35737a3d611db26886/dsh-plugin)

<!-- BEGIN META -->
[![GitHub ★ 1,169](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=1%2C169&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/beiyege-01/dsh-voice-ai-girlfriend)
<!-- END META -->

> **功能**：为 DSH 网页提供语音输入、回复朗读、陪伴动画窗和 QQ 对话接入。

> **亮点**：把分句输入和逐句播报连回同一会话，并区分排队和打断模式，减少手动切换。[Q02](#research-q02)

> **主要限制**：识别后直接发送，异常也未必保留原句；播报任务排队不能证明声音已送达。[Q01](#research-q01) [Q02](#research-q02)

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
  - [Q01 · 免打字对话是怎样送进当前会话的？](#detail-section-11)
  - [Q02 · 打断播报和改变正在进行的对话有什么差别？](#detail-section-12)
  - [Q03 · 服务中断后是否可以靠重连恢复原句？](#detail-section-13)
  - [Q04 · 送出前显示转写和目标会话有帮助吗？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：希望连续口述的用户可在网页会话中尝试语音接续。[Q01](#research-q01)

手工键入易于校对，单独听写需要自行粘贴。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 口述 | 转写后送入会话 | 需麦克风和识别服务 |
| 播报 | 逐句合成 | 依赖合成桥 |
| 陪伴窗与 QQ | 展示与跨渠道接续 | 需单独配置 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| 浏览器与会话服务 | 必需 | 接收输入 | 缺绑定拒绝 |
| 语音桥 | 语音需要 | 识别和合成 | 失败需查历史 |
| QQ 服务 | 可选 | 消息接入 | 无法跨渠道 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 确认 | 用户选测试会话和可信桥 | 关闭无关渠道 |
| 口述 | 用户核对短句与回放 | 对齐每句 |
| 退出 | 用户停止监听并关桥 | 改为键入 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次 | 模型和设备占用未知 | 配置权限服务 | 需匹配网页接口 |
| 持续 | 模型用量未知 | 核对转写 | 口音影响未测 |
| 失败 | 重试费用未知 | 查历史再补发 | 漏句需手动确认 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 输入 | 自动送入会话 | 转写准确率 |
| 回复 | 分句排队 | 实际播报完整性 |

> **思考**：识别后直接发送，异常也未必保留原句；播报任务排队不能证明声音已送达。[Q01](#research-q01) [Q02](#research-q02)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：把分句输入和逐句播报连回同一会话，并区分排队和打断模式，减少手动切换。[Q02](#research-q02)

按节点和句序调度可避免反复朗读，同步确认仍需额外播放回执。[Q02](#research-q02)

<a id="detail-section-5"></a>

### 1.4 主要限制

识别后直接发送，异常也未必保留原句；播报任务排队不能证明声音已送达。[Q01](#research-q01) [Q02](#research-q02)

<a id="detail-section-6"></a>

### 1.5 使用建议

建议观察。先关闭 QQ，用无敏感短句测试两种模式；发生错发就停止监听、检查会话并恢复键入。[Q04](#research-q04)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

核查固定网页子包、语音请求与消息接线，未运行桥或验证外部服务。 送出前核对文字和目标会话可能减少错发，若无改善则放弃。[Q04](#research-q04)

- 已检查：作者 README、包清单、源码路径 dsh-plugin/package.json、dsh-plugin/cordis.patch.yml、dsh-plugin/build.mjs、dsh-plugin/src/index.ts、dsh-plugin/src/client/index.ts、dsh-plugin/src/client/MicButton.tsx、dsh-plugin/src/client/voice/reply-listener.tsx、dsh-plugin/src/client/voice/qq-bridge.tsx、dsh-plugin/src/client/bridge.ts、dsh-plugin/README.md 及固定范围 inventory；组件：dsh-plugin。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：核查固定网页子包、语音请求与消息接线，未运行桥或验证外部服务。
- 下一步：对照会话历史、合成输出和重连前后的顺序。

**分析版本**

- **仓库**：[beiyege-01/dsh-voice-ai-girlfriend](https://github.com/beiyege-01/dsh-voice-ai-girlfriend)
- **版本号**：0.4.0（[固定提交 e0af648](https://github.com/beiyege-01/dsh-voice-ai-girlfriend/tree/e0af648479901fa26e80ec35737a3d611db26886)）
- **版本日期**：2026-11-02（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

送出前核对文字和目标会话可能减少错发，若无改善则放弃。[Q04](#research-q04)

对照会话历史、合成输出和重连前后的顺序。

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

[![Issue 未关闭 4](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=4&color=737b86&logo=github)](https://github.com/beiyege-01/dsh-voice-ai-girlfriend/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=0&color=737b86&logo=github)](https://github.com/beiyege-01/dsh-voice-ai-girlfriend/issues?q=is%3Aissue+created%3A2026-11-22T03%3A19%3A54.695Z..2026-12-22T03%3A19%3A54.695Z) [![近30天关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/beiyege-01/dsh-voice-ai-girlfriend/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-22T03%3A19%3A54.695Z..2026-12-22T03%3A19%3A54.695Z)



统计日期：2026-12-22。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：语音插件能否把口述准确交到目标会话并播报回复？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 免打字对话是怎样送进当前会话的？

**研究主题**：场景与需求、功能与机制

#### 完整回答

需要连续口述短句的用户，通常要把语音转写结果贴回输入框。这个子包的宿主入口为空，实际工作在浏览器。构建产物注册输入区控件，麦克风分句后排队，逐段交给外部桥识别，非空结果直接调用当前会话的 prompt。没有会话范围或绑定时抛错，控件记录错误后继续处理。合格结果应是目标会话仅出现一次预期文字，恢复监听不证明已发送。

#### 证据与依据

**依据 1 · 源码核查**：[dsh-plugin/package.json:9-25](https://github.com/beiyege-01/dsh-voice-ai-girlfriend/blob/e0af648479901fa26e80ec35737a3d611db26886/dsh-plugin/package.json#L9-L25)

双端入口与依赖

<details>
<summary>查看原文（17行）</summary>

```text
  "main": "lib/index.js",
  "exports": {
    ".": "./lib/index.js",
    "./client": "./lib/client.js",
    "./cordis.patch.yml": "./cordis.patch.yml",
    "./package.json": "./package.json"
  },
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
```

</details>

**依据 2 · 源码核查**：[dsh-plugin/cordis.patch.yml:1-4](https://github.com/beiyege-01/dsh-voice-ai-girlfriend/blob/e0af648479901fa26e80ec35737a3d611db26886/dsh-plugin/cordis.patch.yml#L1-L4)

挂载子包

```text
# voice-ai-girlfriend bundle: browser voice UI (mic + TTS + companion + QQ bridge).
- insert:
    - id: voice-ai-girlfriend
      name: '@beiyege-01/dsh-voice-ai-girlfriend'
```

**依据 3 · 源码核查**：[dsh-plugin/build.mjs:79-90](https://github.com/beiyege-01/dsh-voice-ai-girlfriend/blob/e0af648479901fa26e80ec35737a3d611db26886/dsh-plugin/build.mjs#L79-L90)

双端构建

<details>
<summary>查看原文（12行）</summary>

```text
  entryPoints: ['src/index.ts'],
  outfile: 'lib/index.js',
  bundle: false,
  format: 'esm',
  platform: 'node',
  logLevel: 'info',
})

await build({
  entryPoints: ['src/client/index.ts'],
  outfile: 'lib/client.js',
  bundle: true,
```

</details>

**依据 4 · 源码核查**：[dsh-plugin/src/index.ts:4-10](https://github.com/beiyege-01/dsh-voice-ai-girlfriend/blob/e0af648479901fa26e80ec35737a3d611db26886/dsh-plugin/src/index.ts#L4-L10)

空宿主入口

```text
 * Deliberately empty: everything lives in the browser half (packages/client
 * convention) — mic capture, bridge calls, conversation injection, and the
 * companion window are all web-only concerns.
 */

/** Host plugin body — nothing to mount on the node side. */
export function apply(): void {}
```

**依据 5 · 源码核查**：[dsh-plugin/src/client/index.ts:122-143](https://github.com/beiyege-01/dsh-voice-ai-girlfriend/blob/e0af648479901fa26e80ec35737a3d611db26886/dsh-plugin/src/client/index.ts#L122-L143)

网页输入组件

<details>
<summary>查看原文（22行）</summary>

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

  // DeepSeek balance chip lives in the bottom status dock (next to the
  // turns/steps/tool-time stats line): shows ¥/USD on load; click to refresh.
  // Zero polling — the bridge caches the upstream answer 10 minutes.
  ctx.slots.inject('conversation.composer.dock', () => ctx.slots.register(
    {
      name: 'conversation.composer.dock',
      id: 'voice-balance-badge',
      order: 1,
      locale: NS,
      inject: injectFace,
    },
```

</details>

**依据 6 · 源码核查**：[dsh-plugin/src/client/MicButton.tsx:124-138](https://github.com/beiyege-01/dsh-voice-ai-girlfriend/blob/e0af648479901fa26e80ec35737a3d611db26886/dsh-plugin/src/client/MicButton.tsx#L124-L138)

话段入队

<details>
<summary>查看原文（15行）</summary>

```text
      onSpeechInterrupt: () => {
        // The user started talking over the reply: stop it and swallow the
        // rest; the recorder (now accumulating) turns their speech into the
        // next utterance automatically.
        interruptReply()
      },
      onSpeakingChange: (speaking) => {
        setVoiceActive(speaking)
      },
      onUtterance: (pcm) => {
        // Continuous listening: queue the utterance and drain serially.
        queueRef.current.push(pcm)
        void drain()
      },
    })
```

</details>

**依据 7 · 源码核查**：[dsh-plugin/src/client/MicButton.tsx:73-91](https://github.com/beiyege-01/dsh-voice-ai-girlfriend/blob/e0af648479901fa26e80ec35737a3d611db26886/dsh-plugin/src/client/MicButton.tsx#L73-L91)

串行转写和发送

<details>
<summary>查看原文（19行）</summary>

```text
    drainRunningRef.current = true
    try {
      while (queueRef.current.length > 0) {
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
```

</details>

**依据 8 · 源码核查**：[dsh-plugin/src/client/index.ts:66-89](https://github.com/beiyege-01/dsh-voice-ai-girlfriend/blob/e0af648479901fa26e80ec35737a3d611db26886/dsh-plugin/src/client/index.ts#L66-L89)

会话绑定及失败处理

<details>
<summary>查看原文（24行）</summary>

```text
  const injectFace = (sessionId: SessionId | undefined): VoiceInjected => ({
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

#### 缺口

- 未测识别率或会话切换。
  **影响**：无法保证口述准确。
  **进一步探讨**：用两条模拟会话逐句对照转写和历史。

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 打断播报和改变正在进行的对话有什么差别？

**研究主题**：贡献与相对优势、缺陷与关键质疑

#### 完整回答

麦克风检测新发言可停止朗读，发送时则另看当前轮是否运行和本地打断设置，运行中默认用 steer，关闭后走 queue。回复监听按助手节点和句序提取新增句子，结束才补尾句，再合成并交给播放器。这比手工复制、逐句朗读多了自动接续，但记录已调度句数早于实际播音，不能据此证明每句都已听到。QQ 消息也会通过同一发送函数进入会话，开启额外渠道时需单独确认会话归属。

#### 证据与依据

**依据 1 · 源码核查**：[dsh-plugin/src/client/MicButton.tsx:118-129](https://github.com/beiyege-01/dsh-voice-ai-girlfriend/blob/e0af648479901fa26e80ec35737a3d611db26886/dsh-plugin/src/client/MicButton.tsx#L118-L129)

新发言触发打断

<details>
<summary>查看原文（12行）</summary>

```text
      // Barge-in: bridge silero VAD (real human voice only). RMS values are
      // the fallback used when the bridge lacks the /api/vad endpoint.
      vad: new VadStream(),
      interruptThreshold: 0.06,
      interruptHoldMs: 250,
      interruptConfirmMs: 180,
      onSpeechInterrupt: () => {
        // The user started talking over the reply: stop it and swallow the
        // rest; the recorder (now accumulating) turns their speech into the
        // next utterance automatically.
        interruptReply()
      },
```

</details>

**依据 2 · 源码核查**：[dsh-plugin/src/client/index.ts:78-96](https://github.com/beiyege-01/dsh-voice-ai-girlfriend/blob/e0af648479901fa26e80ec35737a3d611db26886/dsh-plugin/src/client/index.ts#L78-L96)

提示模式和合成取消

<details>
<summary>查看原文（19行）</summary>

```text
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
    },
    speaker,
    companion,
    abortTts: () => {
      activeTtsController?.abort()
      activeTtsController = null
    },
```

</details>

**依据 3 · 源码核查**：[dsh-plugin/src/client/index.ts:147-182](https://github.com/beiyege-01/dsh-voice-ai-girlfriend/blob/e0af648479901fa26e80ec35737a3d611db26886/dsh-plugin/src/client/index.ts#L147-L182)

回复监听、陪伴窗与 QQ 挂件

<details>
<summary>查看原文（36行）</summary>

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

  // Full-height companion animation window (idle bg-images / speaking task-videos).
  ctx.slots.inject('conversation.input.left', () => ctx.slots.register(
    {
      name: 'conversation.input.left',
      id: 'voice-companion',
      order: 95,
      locale: NS,
      inject: injectFace,
    },
    CompanionWindow,
  ))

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

**依据 4 · 源码核查**：[dsh-plugin/src/client/voice/reply-listener.tsx:303-322](https://github.com/beiyege-01/dsh-voice-ai-girlfriend/blob/e0af648479901fa26e80ec35737a3d611db26886/dsh-plugin/src/client/voice/reply-listener.tsx#L303-L322)

跳过旧节点并按句排队

<details>
<summary>查看原文（20行）</summary>

```text
    for (const node of chatNodes(chat)) {
      if (node.kind !== 'assistant-step') continue
      if (node.anchorSeq <= skipUntilRef.current) continue
      if (node.anchorSeq === skipAnchorRef.current) continue
      const data = assistantData(node)
      if (data === undefined || data.status === 'interrupted') continue
      const { sentences, partial } = splitSentences(cleanReplyText(nodeText(data), 100000))
      const speakable = data.status === 'settled' && partial !== null
        ? [...sentences, partial]
        : sentences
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
```

</details>

**依据 5 · 源码核查**：[dsh-plugin/src/client/voice/reply-listener.tsx:326-341](https://github.com/beiyege-01/dsh-voice-ai-girlfriend/blob/e0af648479901fa26e80ec35737a3d611db26886/dsh-plugin/src/client/voice/reply-listener.tsx#L326-L341)

合成和播放

<details>
<summary>查看原文（16行）</summary>

```text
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
```

</details>

**依据 6 · 源码核查**：[dsh-plugin/src/client/voice/qq-bridge.tsx:70-80](https://github.com/beiyege-01/dsh-voice-ai-girlfriend/blob/e0af648479901fa26e80ec35737a3d611db26886/dsh-plugin/src/client/voice/qq-bridge.tsx#L70-L80)

QQ 入站调用发送函数

<details>
<summary>查看原文（11行）</summary>

```text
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
```

</details>

**依据 7 · 源码核查**：[dsh-plugin/src/client/voice/qq-bridge.tsx:132-138](https://github.com/beiyege-01/dsh-voice-ai-girlfriend/blob/e0af648479901fa26e80ec35737a3d611db26886/dsh-plugin/src/client/voice/qq-bridge.tsx#L132-L138)

出站依赖连接

```text
    const open = ws !== null && ws.readyState === WebSocket.OPEN
    const sendQq = (pick: TurnPick): void => {
      if (pick.anchor <= lastReplyAnchorRef.current) return
      lastReplyAnchorRef.current = pick.anchor
      if (open) ws.send(JSON.stringify({ type: 'reply', text: pick.text }))
    }
    for (const [ua, { first, last }] of perUserTurn) {
```

#### 缺口

- 未核实中断和重连时语音顺序。
  **影响**：可能漏听或改变当前任务。
  **进一步探讨**：对照打断与排队模式，核对文本及实际播音顺序。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 服务中断后是否可以靠重连恢复原句？

**研究主题**：工程质量与复用、依赖、兼容与流程、效果与总成本

#### 完整回答

语音桥默认位于浏览器所在机器的本地端口，可被浏览器存储值覆盖。识别传音频，合成传文本，非成功响应都会抛错。识别队列先取走当前段再请求，异常路径只见记录日志，没有自动放回原句。QQ 的断线重连仅重新建立连接。用户需要维护识别、合成和可选消息服务，并在重说之前检查已有历史，防止重复。

#### 证据与依据

**依据 1 · 源码核查**：[dsh-plugin/src/client/bridge.ts:7-16](https://github.com/beiyege-01/dsh-voice-ai-girlfriend/blob/e0af648479901fa26e80ec35737a3d611db26886/dsh-plugin/src/client/bridge.ts#L7-L16)

地址来源

<details>
<summary>查看原文（10行）</summary>

```text
const DEFAULT_BRIDGE = 'http://127.0.0.1:8765'

/** Resolve the bridge base URL (localStorage override wins). */
export function bridgeBase(): string {
  try {
    return localStorage.getItem('s2s.voice.bridge')?.trim() || DEFAULT_BRIDGE
  } catch {
    return DEFAULT_BRIDGE
  }
}
```

</details>

**依据 2 · 源码核查**：[dsh-plugin/src/client/bridge.ts:33-47](https://github.com/beiyege-01/dsh-voice-ai-girlfriend/blob/e0af648479901fa26e80ec35737a3d611db26886/dsh-plugin/src/client/bridge.ts#L33-L47)

音频请求和失败

<details>
<summary>查看原文（15行）</summary>

```text
/** Speech to text: raw 16 kHz mono PCM16 -> { text, language }. */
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

**依据 3 · 源码核查**：[dsh-plugin/src/client/bridge.ts:50-64](https://github.com/beiyege-01/dsh-voice-ai-girlfriend/blob/e0af648479901fa26e80ec35737a3d611db26886/dsh-plugin/src/client/bridge.ts#L50-L64)

文本合成接口

<details>
<summary>查看原文（15行）</summary>

```text
/** Text to speech: { text } -> 16 kHz mono PCM16 WAV bytes. */
export async function tts(text: string, signal?: AbortSignal): Promise<ArrayBuffer> {
  const init: RequestInit = {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify({ text }),
  }
  if (signal !== undefined) init.signal = signal
  const resp = await fetch(`${bridgeBase()}/api/tts`, init)
  if (!resp.ok) {
    const body = await resp.text().catch(() => '')
    throw new Error(`voice bridge /api/tts failed: ${resp.status} ${body}`.trim())
  }
  return resp.arrayBuffer()
}
```

</details>

**依据 4 · 源码核查**：[dsh-plugin/src/client/MicButton.tsx:75-87](https://github.com/beiyege-01/dsh-voice-ai-girlfriend/blob/e0af648479901fa26e80ec35737a3d611db26886/dsh-plugin/src/client/MicButton.tsx#L75-L87)

取出后异常处理

<details>
<summary>查看原文（13行）</summary>

```text
      while (queueRef.current.length > 0) {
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
```

</details>

**依据 5 · 源码核查**：[dsh-plugin/src/client/voice/qq-bridge.tsx:84-92](https://github.com/beiyege-01/dsh-voice-ai-girlfriend/blob/e0af648479901fa26e80ec35737a3d611db26886/dsh-plugin/src/client/voice/qq-bridge.tsx#L84-L92)

重连与卸载

```text
      ws.onclose = () => {
        if (wsRef.current === ws) wsRef.current = null
        if (!closed) setTimeout(connect, 3000)
      }
    }
    connect()
    return () => {
      closed = true
      if (ws !== null) { try { ws.close() } catch { /* already closed */ } }
```

**依据 6 · 源码核查**：[dsh-plugin/README.md:13-13](https://github.com/beiyege-01/dsh-voice-ai-girlfriend/blob/e0af648479901fa26e80ec35737a3d611db26886/dsh-plugin/README.md#L13-L13)

作者列出配套服务

```text
> ⚠️ **本插件是完整方案的一部分**：语音识别/合成依赖配套的 **voice bridge**（Python 服务，FunASR + OmniVoice TTS（WSL2 + FlashInfer）），QQ 对话依赖 **NapCatQQ**。请配合完整仓库使用：**[beiyege-01/dsh-voice-ai-girlfriend](https://github.com/beiyege-01/dsh-voice-ai-girlfriend)**（含桥接代码、模型准备、一键启动脚本、安装文档）。
```

#### 缺口

- 模型资源、服务费用和数据保留策略未核验。
  **影响**：不能认定整个链路只在本机处理。
  **进一步探讨**：先核对实际桥地址、日志保留与设备负载，再使用模拟语句。

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 送出前显示转写和目标会话有帮助吗？

**研究主题**：新假设与验证、采用判断、效果与总成本

#### 完整回答

建议观察。直接发送能省去粘贴，也省掉了人工纠错机会。可将转写和目标会话先显示给用户确认，与直接送出、手动输入对照，记录每条正确送达消息的耗时、错发数和打断次数。若确认没有减少误发，或加上纠错后比键入更慢，就放弃。涉及敏感内容或真实操作时优先键入。

#### 证据与依据

**依据 1 · 源码核查**：[dsh-plugin/src/client/MicButton.tsx:79-85](https://github.com/beiyege-01/dsh-voice-ai-girlfriend/blob/e0af648479901fa26e80ec35737a3d611db26886/dsh-plugin/src/client/MicButton.tsx#L79-L85)

非空即提交

```text
        try {
          const { text } = await stt(pcm)
          if (text !== undefined && text.trim() !== '') {
            await sendText(text.trim())
          }
        } catch (err) {
          console.error('[ui-voice] stt/send failed:', err)
```

**依据 2 · 源码核查**：[dsh-plugin/src/client/index.ts:85-89](https://github.com/beiyege-01/dsh-voice-ai-girlfriend/blob/e0af648479901fa26e80ec35737a3d611db26886/dsh-plugin/src/client/index.ts#L85-L89)

提交失败回报

```text
      const mode = running && interrupt ? 'steer' : 'queue'
      const result = await session.prompt([{ type: 'text', text }], mode)
      if (!result.ok) {
        throw new Error(`[ui-voice] prompt failed: ${result.error.code}: ${result.error.message}`)
      }
```

#### 缺口

- 缺少连续口述使用样本。
  **影响**：便利性尚待验证。
  **进一步探讨**：先对照无敏感内容的短句和专有名词。

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)
