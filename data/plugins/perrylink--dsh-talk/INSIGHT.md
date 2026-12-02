# DSH Talk

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)

源码版本：[a98cd32](https://github.com/PerryLink/dsh-talk/tree/a98cd32a3ca8ca653b6024235843d4d3c3b4b6b6)

<!-- BEGIN META -->
[![GitHub ★ 22](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=22&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/PerryLink/dsh-talk) [![npm 30d 4,643](https://img.shields.io/static/v1?label=npm+30d&message=4%2C643&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-talk) [![最新发布 2026-11-23](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-23&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-talk)
<!-- END META -->

> **功能**：为 DSH 会话加入麦克风转写和语音提示。

> **亮点**：转写非空时默认分支可写入草稿，只有设置处于自动提交才调用发送。宿主注册播报工具，补充语音输出入口。 见 [Q01](#research-q01)。

> **主要限制**：只有宿主解析为 web 时选择浏览器 Web Speech；MediaRecorder 则结束采集后把音频送宿主转写。宿主和浏览器的底层数据去向仍须随实际引擎核对。 见 [Q02](#research-q02)。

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
  - [Q01 · 口述结果会自动发送吗？](#detail-section-11)
  - [Q02 · 哪些引擎会采集和发送音频？](#detail-section-12)
  - [Q03 · 播报能否代替审批？](#detail-section-13)
  - [Q04 · 如何比较语音和键盘？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：希望用语音补充键盘的人发起和回看日常对话

键盘输入、手工查看宿主状态

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 | 
 | --- | --- | --- | 
 | 界面 | 麦克风和设置。 | 实际通知时序和系统权限未知 | 
 | 模型工具 | 会话内语音工具。 | 实际通知时序和系统权限未知 | 
 | 事件监听 | 生成和审批状态提示。 | 实际通知时序和系统权限未知 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 | 
 | --- | --- | --- | --- | 
 | 宿主与相关资源 | 必需 | 浏览器媒体权限、兼容的 DSH 和配置的识别及播报能力 | 回键盘输入、手工查看宿主状态 | 

#### 启动步骤

 | 步骤 | 执行者与动作 | 成功判据或失败处理 | 
 | --- | --- | --- | 
 | 选择任务 | 希望用语音补充键盘的人发起和回看日常对话 | 固定插件载入 | 
 | 对照 | 记录不自动提交时的修正及结束结果 | 保留人工路径 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 | 
 | --- | --- | --- | --- | 
 | 首次 | 浏览器媒体权限、兼容的 DSH 和配置的识别及播报能力 | 验收入口 | 实际时间未知 | 
 | 持续 | 只有宿主解析为 web 时选择浏览器 Web Speech；MediaRecorder 则结束采集后把音频送宿主转写。宿主和浏览器的底层数据去向仍须随实际引擎核对。 | 观察实际收益 | 耗时待测 | 
 | 退出 | 键盘输入、手工查看宿主状态 | 核对现场状态 | 可独立走人工 | 

#### 效果

 | 效果项 | 当前证据支持 | 尚不能确定 | 
 | --- | --- | --- | 
 | 主要任务 | 选择浏览器或宿主转写，写草稿或按设置提交，并广播局部语音事件 | 持续识别耗时和第三方成本未知 |

> **思考**：只有宿主解析为 web 时选择浏览器 Web Speech；MediaRecorder 则结束采集后把音频送宿主转写。宿主和浏览器的底层数据去向仍须随实际引擎核对。 见 [Q02](#research-q02)。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：转写非空时默认分支可写入草稿，只有设置处于自动提交才调用发送。宿主注册播报工具，补充语音输出入口。 见 [Q01](#research-q01)。

宿主在可选结束、错误和审批事件发出语音通知。审批监听先把判断交给原宿主流程，播报并行执行且语音错误被处理，不给语音判断审批的职责。 见 [Q03](#research-q03)。

<a id="detail-section-5"></a>

### 1.4 主要限制

只有宿主解析为 web 时选择浏览器 Web Speech；MediaRecorder 则结束采集后把音频送宿主转写。宿主和浏览器的底层数据去向仍须随实际引擎核对。 见 [Q02](#research-q02)。

<a id="detail-section-6"></a>

### 1.5 使用建议

希望用语音输入短句的 DSH 用户可观察转写草稿。比键盘多由获准麦克风形成可编辑草稿和单独的语音提示。引擎去向、识别或采集结束不可确认时使用键盘。 见 [Q04](#research-q04)。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

已核对固定源码中的入口、行为与限制，实际运行待验证。

- 已检查：作者 README、包清单、源码路径 src/client/TalkMicButton.tsx、src/index.ts 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定选中根包；限报告列出的能力。
- 下一步：记录不自动提交时的修正及结束结果

**分析版本**

- **仓库**：[PerryLink/dsh-talk](https://github.com/PerryLink/dsh-talk)
- **版本号**：0.3.32（[固定提交 a98cd32](https://github.com/PerryLink/dsh-talk/tree/a98cd32a3ca8ca653b6024235843d4d3c3b4b6b6)）
- **版本日期**：2026-12-01（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

记录不自动提交时的修正及结束结果 见 [Q04](#research-q04)。

记录不自动提交时的修正及结束结果

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 14 | 3020 | — | — | 37144 |
| .mjs | source | 7 | 447 | 331 | 80 | — |
| .ts | source | 23 | 3564 | 2232 | 1098 | — |
| .tsx | source | 2 | 608 | 496 | 84 | — |
| .ts | test | 18 | 1785 | 1336 | 261 | — |

</details>

**活跃度**

[![Issue 未关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/PerryLink/dsh-talk/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=0&color=737b86&logo=github)](https://github.com/PerryLink/dsh-talk/issues?q=is%3Aissue+created%3A2026-11-02T06%3A20%3A43.774Z..2026-12-02T06%3A20%3A43.774Z) [![近30天关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/PerryLink/dsh-talk/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-02T06%3A20%3A43.774Z..2026-12-02T06%3A20%3A43.774Z)



统计日期：2026-12-02。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：希望用语音补充键盘的人发起和回看日常对话能否通过固定入口完成该任务？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 口述结果会自动发送吗？

**研究主题**：场景与需求、贡献与相对优势

#### 完整回答

转写非空时默认分支可写入草稿，只有设置处于自动提交才调用发送。宿主注册播报工具，补充语音输出入口。

#### 证据与依据

**依据 1 · 源码核查**：[src/client/TalkMicButton.tsx:152-171](https://github.com/PerryLink/dsh-talk/blob/a98cd32a3ca8ca653b6024235843d4d3c3b4b6b6/src/client/TalkMicButton.tsx#L152-L171)

读取设置和草稿分支。

<details>
<summary>查看原文（20行）</summary>

```text
  // One-shot settings snapshot (cap, engines, auto-submit, hotkey).
  useEffect(() => {
    let cancelled = false
    void status().then(snapshot => {
      if (!cancelled) setSettings(snapshot)
    }).catch(() => {})
    return () => {
      cancelled = true
    }
  }, [status])

  const finishWithText = (text: string): void => {
    const trimmed = text.trim()
    setMic(foldMic(micRef.current, trimmed === '' ? { kind: 'failed', message: 'empty transcription' } : { kind: 'transcribed', text: trimmed }))
    if (trimmed === '') return
    if (settingsRef.current?.record.autoSubmit === true) {
      void submitText(trimmed)
    } else {
      writeDraft(trimmed)
    }
```

</details>

**依据 2 · 源码核查**：[src/index.ts:79-101](https://github.com/PerryLink/dsh-talk/blob/a98cd32a3ca8ca653b6024235843d4d3c3b4b6b6/src/index.ts#L79-L101)

宿主语音工具。

<details>
<summary>查看原文（23行）</summary>

```text
export async function apply(ctx: Context, config: Config): Promise<void> {
  const resolved = resolveConfig(config)

  // Service Provider — registration: mount the talk service and register the speak tool.
  // Mount the talk service: the Service constructor self-registers; the
  // function plugin body must return nothing (a non-disposer return would
  // be rejected as an invalid effect).
  await ctx.plugin(function mountTalkService(ctx: Context): void {
    new TalkService(ctx, config, resolved, 5)
  })
  // A02: mounting the service crosses an await. If the fiber was disposed while
  // it resolved, every registration below would throw INACTIVE_EFFECT and leave
  // a half-mounted plugin behind; bail out instead (a reload runs the whole
  // path again). Scope-borrow check (card step 6, verified in source): the
  // service reads the loader's `baseUrl` at CALL time from the child context
  // `ctx.plugin` created (src/service.ts:450-459) — a plain inherited property,
  // never an effect — and `applySettings` is only reachable through the service
  // this same fiber owns, so the borrowed scope cannot dangle after
  // unload/reload.
  if (ctx.fiber.uid === null) return
  const service = ctx.get('talk') as TalkService

  ctx.effect(() => ctx.tools.register(speakTool(service, resolved.maxSpeakChars)), 'dsh-talk: speak tool')
```

</details>

#### 缺口

- 实际识别准确率未知
  **影响**：用键盘核对后手工提交
  **进一步探讨**：先关掉自动提交核对草稿

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 哪些引擎会采集和发送音频？

**研究主题**：功能与机制、缺陷与关键质疑

#### 完整回答

只有宿主解析为 web 时选择浏览器 Web Speech；MediaRecorder 则结束采集后把音频送宿主转写。宿主和浏览器的底层数据去向仍须随实际引擎核对。

#### 证据与依据

**依据 1 · 源码核查**：[src/client/TalkMicButton.tsx:238-252](https://github.com/PerryLink/dsh-talk/blob/a98cd32a3ca8ca653b6024235843d4d3c3b4b6b6/src/client/TalkMicButton.tsx#L238-L252)

引擎分支。

<details>
<summary>查看原文（15行）</summary>

```text
  const start = async (): Promise<void> => {
    const snapshot = settingsRef.current
    if (snapshot === undefined || snapshot.record.enabled !== true) return
    // Speak-to-interrupt: starting to talk stops host playback.
    if (snapshot.interrupt) void interrupt()
    // The host resolves `auto` to the configured engine. Only the `web`
    // resolution may use Web Speech; funasr/whisper must go through
    // MediaRecorder -> talk/transcribe, otherwise the local-engine promise is
    // unreachable (issue #25).
    const recognition = snapshot.stt.resolved === 'web' ? webRecognition() : undefined
    if (recognition !== undefined) {
      // An 'auto' language must not assign the empty string: Chrome handles
      // '' badly on some setups (observed as a silent immediate no-speech).
      // Fall back to the browser locale instead.
      const lang = snapshot.stt.language === 'auto'
```

</details>

**依据 2 · 源码核查**：[src/client/TalkMicButton.tsx:346-369](https://github.com/PerryLink/dsh-talk/blob/a98cd32a3ca8ca653b6024235843d4d3c3b4b6b6/src/client/TalkMicButton.tsx#L346-L369)

保留音频并交宿主转写。

<details>
<summary>查看原文（24行）</summary>

```text
      stream.getTracks().forEach(track => track.stop())
      setMic(foldMic(micRef.current, { kind: 'failed', message: 'microphone capture failed' }))
      return
    }
    chunksRef.current = []
    recorder.ondataavailable = (event) => {
      if (event.data.size > 0) chunksRef.current.push(event.data)
    }
    recorder.onstop = () => {
      stream.getTracks().forEach(track => track.stop())
      const blob = new Blob(chunksRef.current, { type: mime })
      chunksRef.current = []
      void blob.arrayBuffer().then(buffer => {
        let binary = ''
        const bytes = new Uint8Array(buffer)
        for (let index = 0; index < bytes.length; index += 0x8000) {
          binary += String.fromCharCode(...bytes.subarray(index, index + 0x8000))
        }
        return btoa(binary)
      }).then(base64 => transcribe(base64))
        .then(transcript => finishWithText(transcript.text))
        .catch(() => {
          setMic(foldMic(micRef.current, { kind: 'failed', message: 'transcription failed' }))
        })
```

</details>

#### 缺口

- 浏览器服务和主机留存未知
  **影响**：保持文字输入
  **进一步探讨**：只用有权使用的无敏声音核对

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 播报能否代替审批？

**研究主题**：依赖、兼容与流程、工程质量与复用

#### 完整回答

宿主在可选结束、错误和审批事件发出语音通知。审批监听先把判断交给原宿主流程，播报并行执行且语音错误被处理，不给语音判断审批的职责。

#### 证据与依据

**依据 1 · 源码核查**：[src/index.ts:125-155](https://github.com/PerryLink/dsh-talk/blob/a98cd32a3ca8ca653b6024235843d4d3c3b4b6b6/src/index.ts#L125-L155)

播报依赖和审批委托。

<details>
<summary>查看原文（31行）</summary>

```text
  // Consumer — the announcement listeners drive the talk service from host events.
  // Turn-completion announcement: idle after an observed running transition.
  const runningAgents = new Set<Agent>()
  ctx.on('agent/status', ({ agent, status }) => {
    if (status === 'running') {
      runningAgents.add(agent)
      return
    }
    if (!runningAgents.delete(agent)) return
    if (!resolved.announceEnabled || !resolved.announceOnTurnEnd) return
    void service.speak(resolved.messageTurnEnd, { reason: 'turn-end', session: agent.session })
  })

  // Error announcement: emit-mode notification, fire-and-forget speech.
  ctx.on('agent/error', ({ agent }) => {
    if (!resolved.announceEnabled || !resolved.announceOnError) return
    void service.speak(resolved.messageError, { reason: 'error', session: agent.session })
  })

  // Approval announcement: waterfall listener — always delegates with next()
  // and never blocks the gate on speech. The 0.1.2-alpha.3 waterfall carries
  // the ApprovalRequestEvent payload; the listener types it by inference.
  ctx.on('approval/request', (request, next) => {
    const outcome = next()
    if (resolved.announceEnabled && resolved.announceOnApproval) {
      const session = (request.agent as { session?: unknown }).session
      if (session !== undefined) {
        void service.speak(resolved.messageApproval, { reason: 'approval', session: session as never }).catch(() => {})
      }
    }
    return outcome
```

</details>

#### 缺口

- 实际通知时序和系统权限未知
  **影响**：仍看原审批
  **进一步探讨**：用该宿主的安全测试回显与切断音频

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 如何比较语音和键盘？

**研究主题**：效果与总成本、采用判断、新假设与验证

#### 完整回答

在非敏感环境比较同一短句的草稿、手工纠正、麦克风关闭及语音提示；记录引擎、权限和误提交。不能确认引擎、采集结束及草稿审核则回键盘。

#### 证据与依据

**依据 1 · 源码核查**：[src/client/TalkMicButton.tsx:163-171](https://github.com/PerryLink/dsh-talk/blob/a98cd32a3ca8ca653b6024235843d4d3c3b4b6b6/src/client/TalkMicButton.tsx#L163-L171)

可见文本和提交判据。

```text
  const finishWithText = (text: string): void => {
    const trimmed = text.trim()
    setMic(foldMic(micRef.current, trimmed === '' ? { kind: 'failed', message: 'empty transcription' } : { kind: 'transcribed', text: trimmed }))
    if (trimmed === '') return
    if (settingsRef.current?.record.autoSubmit === true) {
      void submitText(trimmed)
    } else {
      writeDraft(trimmed)
    }
```

**依据 2 · 源码核查**：[src/client/TalkMicButton.tsx:354-369](https://github.com/PerryLink/dsh-talk/blob/a98cd32a3ca8ca653b6024235843d4d3c3b4b6b6/src/client/TalkMicButton.tsx#L354-L369)

结束媒体流和转写路径。

<details>
<summary>查看原文（16行）</summary>

```text
    recorder.onstop = () => {
      stream.getTracks().forEach(track => track.stop())
      const blob = new Blob(chunksRef.current, { type: mime })
      chunksRef.current = []
      void blob.arrayBuffer().then(buffer => {
        let binary = ''
        const bytes = new Uint8Array(buffer)
        for (let index = 0; index < bytes.length; index += 0x8000) {
          binary += String.fromCharCode(...bytes.subarray(index, index + 0x8000))
        }
        return btoa(binary)
      }).then(base64 => transcribe(base64))
        .then(transcript => finishWithText(transcript.text))
        .catch(() => {
          setMic(foldMic(micRef.current, { kind: 'failed', message: 'transcription failed' }))
        })
```

</details>

#### 缺口

- 持续识别耗时和第三方成本未知
  **影响**：用键盘和原生审批
  **进一步探讨**：记录不自动提交时的修正及结束结果

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)
