# Xiaomi MiMo TTS for DSH

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)

源码版本：[8767c45](https://github.com/ppy-web/dsh-plugin-xiaomi-mimo-tts/tree/8767c4589e3b282478b41ced0e21c2ea6009cb68)

<!-- BEGIN META -->
[![GitHub ★ 75](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=75&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/ppy-web/dsh-plugin-xiaomi-mimo-tts) [![npm 30d 16,429](https://img.shields.io/static/v1?label=npm+30d&message=16%2C429&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-xiaomi-tts) [![最新发布 2026-11-28](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-28&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-xiaomi-tts)
<!-- END META -->

> **功能**：从 DSH 回复启动朗读和字幕，支持独立的语音引擎、历史及开放管理。

> **亮点**：[Q01](#research-q01) 原回复旁操作与跟随字幕，减少抄录。

> **主要限制**：[Q04](#research-q04) 链接、正文和调用费用分别如何控制？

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
  - [Q01 · 回复朗读和新增字幕如何影响文字交付？](#detail-section-11)
  - [Q02 · 停止、请求取消和历史分别如何判定？](#detail-section-12)
  - [Q03 · 外部引擎如何接管与释放？](#detail-section-13)
  - [Q04 · 普通合成、开放管理和下载分别有什么防护边界？](#detail-section-14)
  - [Q05 · 单次朗读何时值得采用？](#detail-section-15)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：[Q01](#research-q01) 边做事边听当前会话的长回复。

复制回复给已有系统语音工具。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 回复朗读 | 听已有回复 | 核对引擎与范围 |
| 音频管理 | 控制导出与下载 | 不同入口的访问条件不同 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| DSH Web 及受支持 Node | 是 | 装配回复界面及路由 | 继续用原工具 |
| 可用语音引擎 | 是 | 实际朗读 | 查看原文 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 对照 | 用公开长回复试朗读和字幕 | 核对关键信息 |
| 退出 | 停止并核对历史与下载 | 回原文 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 试用 | 语音服务和本地缓存 | 听读、核对和退出 | 实际费用未验 |
| 维护 | 引擎与宿主版本 | 更新后检查 | 长期兼容未知 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 可及性 | 回复旁动作和字幕 | 任务效率 |
| 控制 | 断开取消与产物期限 | 远端取消保证 |

> **思考**：[Q04](#research-q04) 链接、正文和调用费用分别如何控制？

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01) 原回复旁操作与跟随字幕，减少抄录。

文本处理、合成取消、历史及开放边界各自复核。

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q04](#research-q04) 链接、正文和调用费用分别如何控制？

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q05](#research-q05) 用公开内容验证单次朗读。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定源码支持，朗读准确度和退出未验。

- 已检查：作者 README、包清单、源码路径 cordis.patch.yml、package.json、src/client/history/audio-history.ts、src/client/index.tsx、src/client/playback/read-aloud-playback.ts、src/host/audio-downloads.ts、src/host/external-providers.ts、src/host/open-api-routes.ts、src/host/synthesis-routes.ts、src/host/speech-service.ts、src/host/breeze.ts 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定根包，普通授权朗读与配置。
- 下一步：只读源码。

**分析版本**

- **仓库**：[ppy-web/dsh-plugin-xiaomi-mimo-tts](https://github.com/ppy-web/dsh-plugin-xiaomi-mimo-tts)
- **版本号**：5.8.0-alpha.1（[固定提交 8767c45](https://github.com/ppy-web/dsh-plugin-xiaomi-mimo-tts/tree/8767c4589e3b282478b41ced0e21c2ea6009cb68)）
- **版本日期**：2026-12-02（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q05](#research-q05) 同一会话的朗读和字幕可能减少来回对照。

只读源码。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 16 | 1589 | — | — | 47404 |
| .cjs | source | 1 | 42 | 39 | 0 | — |
| .ts | source | 236 | 30390 | 27533 | 835 | — |
| .tsx | source | 92 | 15235 | 14233 | 125 | — |
| .js | source | 1 | 2 | 1 | 1 | — |
| .mjs | test | 107 | 21546 | 20114 | 210 | — |
| .ts | example | 1 | 46 | 27 | 8 | — |
| .md | example | 3 | 335 | — | — | 2497 |
| .mjs | source | 8 | 476 | 433 | 13 | — |

</details>

**活跃度**

[![Issue 未关闭 2](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=2&color=737b86&logo=github)](https://github.com/ppy-web/dsh-plugin-xiaomi-mimo-tts/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 3](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=3&color=737b86&logo=github)](https://github.com/ppy-web/dsh-plugin-xiaomi-mimo-tts/issues?q=is%3Aissue+created%3A2026-11-02T03%3A14%3A18.784Z..2026-12-02T03%3A14%3A18.784Z) [![近30天关闭 1](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=1&color=737b86&logo=github)](https://github.com/ppy-web/dsh-plugin-xiaomi-mimo-tts/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-02T03%3A14%3A18.784Z..2026-12-02T03%3A14%3A18.784Z)



统计日期：2026-12-02。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：对照正式 a45b46f5304b29e7db350ad6f119e87bf734017a Q01–Q05 与固定 8767c4589e3b282478b41ced0e21c2ea6009cb68，按回复、播放、外部引擎、网络边界、采用复核。

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 回复朗读和新增字幕如何影响文字交付？

**研究主题**：场景与需求、贡献与相对优势、功能与机制

#### 完整回答

宿主在回复动作位提供朗读并给输入区挂字幕，原回复仍可核对。朗读有范围选择及精简模块延迟载入，文本经本地范围处理后交选定引擎。浏览器语音依赖运行环境；本地优先模式也能在需要时回退合成服务，若有隐私要求应核对实际配置和数据去向。

#### 证据与依据

**依据 1 · 源码核查**：[src/client/index.tsx:301-316](https://github.com/ppy-web/dsh-plugin-xiaomi-mimo-tts/blob/8767c4589e3b282478b41ced0e21c2ea6009cb68/src/client/index.tsx#L301-L316)

注册字幕与回复朗读槽位

<details>
<summary>查看原文（16行）</summary>

```text
  registerSlotContribution(ctx, 'conversation.input.dock', () => ctx.slots.register({
    name: 'conversation.input.dock',
    id: 'xiaomi-mimo-tts-reading-captions',
    order: 997,
    locale: NS,
    inject: (_sessionId: string) => ({ captions, playback, settings: scope, t }),
  }, ReadingCaptionBar))

  registerSlotContribution(ctx, 'conversation.chat.assistant-actions', () => ctx.slots.register({
    name: 'conversation.chat.assistant-actions',
    id: 'xiaomi-mimo-tts',
    order: 20,
    locale: NS,
    inject: (_sessionId: string) => ({ playback, live, local, settings: scope, t, audioFocus, automaticAudioFocus, automaticReading }),
  }, ReadAloudAction))

```

</details>

**依据 2 · 源码核查**：[src/client/playback/read-aloud-playback.ts:36-78](https://github.com/ppy-web/dsh-plugin-xiaomi-mimo-tts/blob/8767c4589e3b282478b41ced0e21c2ea6009cb68/src/client/playback/read-aloud-playback.ts#L36-L78)

本地和请求合成选择、文本准备与兜底

<details>
<summary>查看原文（43行）</summary>

```text
function startCompletedReply(request: ReadAloudRequest, automatic: boolean, scopedText: string): boolean {
  const { sessionId, messageId, settings, apiKeySupported, playback, live, local } = request
  if (settings.readScope === 'concise' && scopedText === '') {
    if (!automatic) void playback.toggle(sessionId, messageId, '', false)
    return false
  }
  live.configure(settings)
  playback.configure(settings)
  const localText = fallbackText(scopedText, settings)
  const localFallback = settings.localSpeechMode === 'auto' ? () => local.playCompleted(sessionId, messageId, localText) : undefined
  const playRemote = (): void => {
    local.cancelSession(sessionId)
    if (!engineSupportsRealtime(settings)) {
      live.cancelSession(sessionId)
      if (externalEngine() || splitTtsSegments(scopedText).length > 1) void playback.segmented(sessionId, messageId, scopedText, automatic, localFallback)
      else void playback.toggle(sessionId, messageId, scopedText, automatic, localFallback, 'mp3')
    } else {
      playback.cancelPlayback(sessionId)
      live.playCompleted(sessionId, messageId, scopedText, () => {
        if (localFallback !== undefined) localFallback()
        else void playback.toggle(sessionId, messageId, scopedText, automatic, undefined, 'mp3')
      })
    }
  }
  if (settings.localSpeechMode === 'local-first' || (settings.localSpeechMode === 'auto' && apiKeySupported === false)) {
    live.cancelSession(sessionId)
    playback.cancelPlayback(sessionId)
    local.playCompleted(sessionId, messageId, localText, settings.localSpeechMode === 'local-first' ? playRemote : undefined)
  } else playRemote()
  return true
}

function withScopedText<T>(request: ReadAloudRequest, automatic: boolean, run: (scopedText: string) => T): T | undefined {
  const { sessionId, text, settings, playback, canStart } = request
  const isCurrent = playback.beginReplyPreparation(sessionId)
  const start = (module: ReturnType<typeof getLoadedConciseText>): T | undefined => {
    if (!isCurrent() || canStart?.() === false) return
    return run(module ? module.prepareConciseTtsText(text) : nonConciseReadAloudText(text, settings, automatic))
  }
  if (settings.readScope !== 'concise') return start(null)
  const loaded = getLoadedConciseText()
  if (loaded !== null) return start(loaded)
  void loadConciseText().then(start)
```

</details>

**依据 3 · 源码核查**：[cordis.patch.yml:3-25](https://github.com/ppy-web/dsh-plugin-xiaomi-mimo-tts/blob/8767c4589e3b282478b41ced0e21c2ea6009cb68/cordis.patch.yml#L3-L25)

安装主插件，自动播放默认关

<details>
<summary>查看原文（23行）</summary>

```text
- insert:
    - id: xiaomi-mimo-tts
      name: 'dsh-xiaomi-tts'
      config:
        enabled: true
        apiKey: ''
        baseURL: 'https://api.xiaomimimo.com/v1'
        model: 'mimo-v2.5-tts'
        voice: '冰糖'
        voiceDesignPrompt: '青年女性，声线清亮、亲切自然，吐字清楚，语速适中，情绪温柔克制。'
        voiceDesignCustomPrompt: '青年女性，声线清亮、亲切自然，吐字清楚，语速适中，情绪温柔克制。'
        presetStylePrompt: '使用清晰、自然、准确的声音朗读，语速适中，停顿自然，语气平和克制，避免夸张表达。'
        format: 'pcm'
        autoPlay: false
        soundEnabled: false
        taskSounds: false
        clickSounds: false
        instruction: '请忠实朗读原文，根据文本语气自然表达，不添加或改写内容。'
        maxTextLength: 12000
        requestTimeoutMs: 120000
        maxMp3AudioBytes: 33554432
        maxWavAudioBytes: 134217728
        maxPausedPcmBytes: 33554432
```

</details>

#### 缺口

- 无设备试听和真实出站证据
  **影响**：不能保证全文时效或系统引擎离线
  **进一步探讨**：用公开回复核对原文与字幕、文字作用域和配置

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 停止、请求取消和历史分别如何判定？

**研究主题**：功能与机制、工程质量与复用、缺陷与关键质疑

#### 完整回答

宿主对请求断开和绑定引擎变化设置取消，已交上游文本或已计费用须按提供商政策另核。浏览器录音存储独立，IndexedDB 留存依数量和大小修剪，停播不表明历史被清掉。Host 合成服务的 PCM 分支仍按字节和时长设上限，跨块保留不足 16 位样本的尾字节，空流或最终只余一字节时拒绝。外部引擎每块必须是 Uint8Array，并拒绝在首个可判读数据块识别到的 RIFF/WAVE；这不是对任意跨块容器头的完整检测。HTTP 外部流经此服务，Breeze 等上游的块适配则会对尾字节补零。因此旧约束保留在 Host/外部流分支，不宜推广到所有内置适配。若实际任务要求样本准确或原样封装，需拿已知音源和目标适配器做对照。

#### 证据与依据

**依据 1 · 源码核查**：[src/host/synthesis-routes.ts:28-61](https://github.com/ppy-web/dsh-plugin-xiaomi-mimo-tts/blob/8767c4589e3b282478b41ced0e21c2ea6009cb68/src/host/synthesis-routes.ts#L28-L61)

普通请求验证、断开和引擎变更取消

<details>
<summary>查看原文（34行）</summary>

```text
export function registerSynthesisRoutes(ctx: Context, current: () => ResolvedTtsSettings, runtime: SynthesisRuntime = {}): void {
  const connection = runtime.connectDoubao ? { connect: runtime.connectDoubao } : {}
  for (const stream of [false, true]) ctx.effect(() => {
    const controllers = new Set<AbortController>()
    const remove = ctx.webServer.register({
      kind: 'exact', path: stream ? TTS_STREAM_ROUTE : TTS_ROUTE,
      async handler(req, res) {
        if (req.method !== 'POST') { res.setHeader('allow', 'POST'); json(res, 405, { error: 'method-not-allowed' }); return }
        if (!sameOriginRequest(req, true)) { json(res, 403, { error: 'cross-origin-denied' }); return }
        if (!isJsonContentType(req)) { json(res, 415, { error: 'unsupported-media-type' }); return }
        let settings = resolveTtsSettings(current())
        let effectiveProvider: SpeechProviderId = settings.provider
        const controller = new AbortController()
        controllers.add(controller)
        let timeout: ReturnType<typeof setTimeout> | undefined
        let disconnected = false
        let offEngine = () => {}
        const abort = () => { disconnected = true; controller.abort() }
        req.once('aborted', abort)
        res.once('close', abort)
        try {
          let body: SynthesizeBody
          try { body = await readJsonBody(req) as SynthesizeBody } catch (error) {
            throw new TtsProviderError(error instanceof Error && error.message === 'request-body-too-large' ? 'request-body-too-large' : 'invalid-json', 'Invalid synthesis request.', error instanceof Error && error.message === 'request-body-too-large' ? 413 : 400)
          }
          if (!body || typeof body !== 'object' || Array.isArray(body)) throw new TtsProviderError('invalid-request', undefined, 400)
          const service = (typeof ctx.get === 'function' ? ctx.get('speechSynthesis') : undefined) as SpeechSynthesisService | undefined
          const request = { ...body, signal: controller.signal } as SpeechRequest
          const selected = service?.resolveProvider(request)
          effectiveProvider = selected ?? TTS_PROVIDERS.find(provider => provider === body.provider) ?? settings.provider
          if (service && (body.provider === undefined || body.engineRevision !== undefined)) offEngine = service.subscribeEngine(() => controller.abort(new TtsProviderError('speech-engine-changed', undefined, 409)))
          if (service && !stream) {
            if (body.format !== undefined && body.format !== 'mp3' && body.format !== 'wav') throw new TtsProviderError('invalid-audio-format', 'Select MP3 or WAV.', 400)
            const audio = await service.synthesize(request)
```

</details>

**依据 2 · 源码核查**：[src/client/history/audio-history.ts:164-192](https://github.com/ppy-web/dsh-plugin-xiaomi-mimo-tts/blob/8767c4589e3b282478b41ced0e21c2ea6009cb68/src/client/history/audio-history.ts#L164-L192)

浏览器 IndexedDB 历史及留存边界

<details>
<summary>查看原文（29行）</summary>

```text
export function retainAudioHistory(entries: readonly AudioHistoryEntry[]): AudioHistoryEntry[] {
  let bytes = 0
  const retained: AudioHistoryEntry[] = []
  for (const entry of [...entries].sort((a, b) => b.createdAt - a.createdAt)) {
    if (entry.blob.size === 0 || entry.blob.size > AUDIO_HISTORY_MAX_BYTES) continue
    if (retained.length >= AUDIO_HISTORY_MAX_ENTRIES || bytes + entry.blob.size > AUDIO_HISTORY_MAX_BYTES) break
    bytes += entry.blob.size
    retained.push(entry)
  }
  return retained
}

class IndexedDbAudioHistoryStorage implements AudioHistoryStorage {
  private database: IDBDatabase | null = null
  private ids = new Set<string>()

  async load(): Promise<AudioHistoryEntry[]> {
    this.database ??= await new Promise<IDBDatabase>((resolve, reject) => {
      let blocked = false
      const request = indexedDB.open('dsh-xiaomi-tts-audio-history', 1)
      request.onupgradeneeded = () => { request.result.createObjectStore('audio', { keyPath: 'id' }) }
      request.onsuccess = () => {
        if (blocked) { request.result.close(); return }
        const database = request.result
        database.onversionchange = () => {
          database.close()
          if (this.database === database) this.database = null
        }
        resolve(database)
```

</details>

**依据 3 · 源码核查**：[src/client/playback/read-aloud-playback.ts:36-78](https://github.com/ppy-web/dsh-plugin-xiaomi-mimo-tts/blob/8767c4589e3b282478b41ced0e21c2ea6009cb68/src/client/playback/read-aloud-playback.ts#L36-L78)

本地和请求合成选择、文本准备与兜底

<details>
<summary>查看原文（43行）</summary>

```text
function startCompletedReply(request: ReadAloudRequest, automatic: boolean, scopedText: string): boolean {
  const { sessionId, messageId, settings, apiKeySupported, playback, live, local } = request
  if (settings.readScope === 'concise' && scopedText === '') {
    if (!automatic) void playback.toggle(sessionId, messageId, '', false)
    return false
  }
  live.configure(settings)
  playback.configure(settings)
  const localText = fallbackText(scopedText, settings)
  const localFallback = settings.localSpeechMode === 'auto' ? () => local.playCompleted(sessionId, messageId, localText) : undefined
  const playRemote = (): void => {
    local.cancelSession(sessionId)
    if (!engineSupportsRealtime(settings)) {
      live.cancelSession(sessionId)
      if (externalEngine() || splitTtsSegments(scopedText).length > 1) void playback.segmented(sessionId, messageId, scopedText, automatic, localFallback)
      else void playback.toggle(sessionId, messageId, scopedText, automatic, localFallback, 'mp3')
    } else {
      playback.cancelPlayback(sessionId)
      live.playCompleted(sessionId, messageId, scopedText, () => {
        if (localFallback !== undefined) localFallback()
        else void playback.toggle(sessionId, messageId, scopedText, automatic, undefined, 'mp3')
      })
    }
  }
  if (settings.localSpeechMode === 'local-first' || (settings.localSpeechMode === 'auto' && apiKeySupported === false)) {
    live.cancelSession(sessionId)
    playback.cancelPlayback(sessionId)
    local.playCompleted(sessionId, messageId, localText, settings.localSpeechMode === 'local-first' ? playRemote : undefined)
  } else playRemote()
  return true
}

function withScopedText<T>(request: ReadAloudRequest, automatic: boolean, run: (scopedText: string) => T): T | undefined {
  const { sessionId, text, settings, playback, canStart } = request
  const isCurrent = playback.beginReplyPreparation(sessionId)
  const start = (module: ReturnType<typeof getLoadedConciseText>): T | undefined => {
    if (!isCurrent() || canStart?.() === false) return
    return run(module ? module.prepareConciseTtsText(text) : nonConciseReadAloudText(text, settings, automatic))
  }
  if (settings.readScope !== 'concise') return start(null)
  const loaded = getLoadedConciseText()
  if (loaded !== null) return start(loaded)
  void loadConciseText().then(start)
```

</details>

**依据 4 · 源码核查**：[src/host/speech-service.ts:119-157](https://github.com/ppy-web/dsh-plugin-xiaomi-mimo-tts/blob/8767c4589e3b282478b41ced0e21c2ea6009cb68/src/host/speech-service.ts#L119-L157)

Host 及外部 PCM 类型、大小、对齐和格式拒绝

<details>
<summary>查看原文（39行）</summary>

```text
      try {
        signal.throwIfAborted()
        const prepared = prepareSpeechRequest(this.current(), { ...request, provider: selected })
        await streamSynthesis(prepared.settings, prepared.text, signal, async chunk => {
          size += chunk.length
          if (size > this.current().maxWavAudioBytes) throw new TtsProviderError('audio-too-large')
          if (request.maxDurationMs && size / 48 > request.maxDurationMs) throw new TtsProviderError('speech-too-long')
          const bytes = Buffer.concat([carry, chunk]), end = bytes.length - bytes.length % 2
          carry = bytes.subarray(end)
          if (end) await abortable(Promise.resolve(consume(bytes.subarray(0, end))), signal)
        }, this.runtime)
        if (!size || carry.length) throw new TtsProviderError('invalid-audio-format')
        signal.throwIfAborted()
      } finally { clearTimeout(timer); controller.abort(); this.controllers.delete(controller); this.defaultJobs.delete(controller) }
      return
    }
    return this.track(this.external.run(request, this.current(), async (provider, text, signal, state) => {
      if (!provider.streamPcm) throw new TtsProviderError('streaming-model-unsupported', undefined, 409)
      if (!state.streaming) throw new TtsProviderError('streaming-model-unsupported', undefined, 409)
      if (state.models?.find(model => model.id === (request.model ?? state.selection?.model))?.streaming === false) throw new TtsProviderError('streaming-model-unsupported', undefined, 409)
      const iterator = provider.streamPcm({ text, signal, ...externalRequestOptions(request, state) })[Symbol.asyncIterator]()
      let carry = Buffer.alloc(0)
      let size = 0
      try {
        while (true) {
          const chunk = await abortable(iterator.next(), signal)
          if (chunk.done) break
          if (!(chunk.value instanceof Uint8Array)) throw new TtsProviderError('invalid-audio-format')
          const bytes = Buffer.concat([carry, chunk.value])
          if (!size && bytes.length >= 12 && bytes.toString('ascii', 0, 4) === 'RIFF' && bytes.toString('ascii', 8, 12) === 'WAVE') throw new TtsProviderError('invalid-audio-format')
          size += chunk.value.byteLength
          if (request.maxDurationMs && size / 48 > request.maxDurationMs) throw new TtsProviderError('speech-too-long')
          if (size > this.current().maxWavAudioBytes) throw new TtsProviderError('audio-too-large', undefined, 413)
          const aligned = bytes.length - bytes.length % 2
          carry = bytes.subarray(aligned)
          if (aligned) await abortable(Promise.resolve(consume(bytes.subarray(0, aligned))), signal)
        }
        if (!size || carry.length) throw new TtsProviderError('invalid-audio-format')
      } finally { void iterator.return?.().catch(() => {}) }
```

</details>

**依据 5 · 源码核查**：[src/host/breeze.ts:78-96](https://github.com/ppy-web/dsh-plugin-xiaomi-mimo-tts/blob/8767c4589e3b282478b41ced0e21c2ea6009cb68/src/host/breeze.ts#L78-L96)

HTTP 块转换可以将末尾字节补零

<details>
<summary>查看原文（19行）</summary>

```text
export async function* evenPcmChunks(body: ReadableStream<Uint8Array>): AsyncGenerator<Buffer> {
  const reader = body.getReader()
  let pending: Buffer | null = null
  try {
    while (true) {
      const { done, value } = await reader.read()
      if (done) break
      if (value === undefined || value.byteLength === 0) continue
      let chunk: Buffer = pending === null ? Buffer.from(value) : Buffer.concat([pending, Buffer.from(value)])
      pending = null
      if (chunk.length % 2 === 1) {
        pending = Buffer.from(chunk.subarray(chunk.length - 1))
        chunk = chunk.subarray(0, chunk.length - 1)
      }
      if (chunk.length > 0) yield chunk
    }
    if (pending !== null) yield Buffer.from([pending[0]!, 0])
  } finally {
    reader.releaseLock()
```

</details>

**依据 6 · 源码核查**：[src/host/synthesis-routes.ts:66-77](https://github.com/ppy-web/dsh-plugin-xiaomi-mimo-tts/blob/8767c4589e3b282478b41ced0e21c2ea6009cb68/src/host/synthesis-routes.ts#L66-L77)

外部 HTTP 合成流交宿主 PCM 校验

<details>
<summary>查看原文（12行）</summary>

```text
          if (service && selected?.startsWith('external:')) {
            await service.streamPcm(request, bytes => {
              if (res.destroyed) throw new TtsProviderError('tts-canceled', undefined, 499)
              if (res.writableLength + bytes.byteLength * 2 > settings.maxPausedPcmBytes) throw new TtsProviderError('stream-buffer-limit')
              if (!res.headersSent) {
                res.setHeader('content-type', 'text/event-stream; charset=utf-8')
                res.setHeader('cache-control', 'no-store'); res.setHeader('x-accel-buffering', 'no')
              }
              res.write(`data: ${JSON.stringify({ choices: [{ delta: { audio: { data: Buffer.from(bytes).toString('base64') } } }] })}\n\n`)
            })
            res.end('data: [DONE]\n\n')
            return
```

</details>

#### 缺口

- 无实际停止、计费与清除确认
  **影响**：不可推断外部撤回及本地删除
  **进一步探讨**：用公开样本分别验证取消和存储

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 外部引擎如何接管与释放？

**研究主题**：依赖、兼容与流程、工程质量与复用、缺陷与关键质疑

#### 完整回答

Host 的外部引擎安装仅允许一个，新提供方要有适配器与就绪状态。占有期间订阅状态，解除时清理并发布变化；与具体引擎修订绑定的请求可被取消。提供商如何处理内容、取消和本地模型依赖均要按各适配器另查。

#### 证据与依据

**依据 1 · 源码核查**：[src/host/external-providers.ts:109-133](https://github.com/ppy-web/dsh-plugin-xiaomi-mimo-tts/blob/8767c4589e3b282478b41ced0e21c2ea6009cb68/src/host/external-providers.ts#L109-L133)

外部引擎独占与解除

<details>
<summary>查看原文（25行）</summary>

```text
  register(provider: ExternalSpeechProvider): () => void {
    if (this.disposed) throw new TtsProviderError('speech-service-disposed', undefined, 503)
    if (this.active) throw new TtsProviderError('external-provider-conflict', undefined, 409)
    if (!provider || provider.apiVersion !== 1 || !/^external:[a-z0-9][a-z0-9._-]{0,119}$/u.test(provider.id)
      || typeof provider.subscribe !== 'function' || typeof provider.synthesize !== 'function'
      || (provider.streamPcm !== undefined && typeof provider.streamPcm !== 'function')) throw new TtsProviderError('external-provider-invalid', undefined, 400)
    let state: ExternalSpeechProviderSnapshot
    try { state = snapshot(provider) } catch { throw new TtsProviderError('external-provider-invalid', undefined, 400) }
    const entry = { provider, state, off: () => {} }
    // Reserve ownership before subscribing, so reentrant registration cannot overwrite it.
    this.active = entry
    try {
      entry.off = provider.subscribe(() => {
        if (this.active !== entry || this.disposed) return
        try { entry.state = snapshot(provider) } catch { entry.state = { ...entry.state, ready: false, unavailableReason: 'external-provider-invalid' } }
        if (this.enabled) this.changed()
      })
      if (typeof entry.off !== 'function') throw new TtsProviderError('external-provider-invalid', undefined, 400)
    } catch (error) { this.active = undefined; throw externalError(error) }
    if (this.enabled) this.changed()
    return () => {
      if (this.active !== entry) return
      this.active = undefined
      try { entry.off() } finally { if (this.enabled) this.changed() }
    }
```

</details>

**依据 2 · 源码核查**：[src/host/synthesis-routes.ts:28-61](https://github.com/ppy-web/dsh-plugin-xiaomi-mimo-tts/blob/8767c4589e3b282478b41ced0e21c2ea6009cb68/src/host/synthesis-routes.ts#L28-L61)

普通请求验证、断开和引擎变更取消

<details>
<summary>查看原文（34行）</summary>

```text
export function registerSynthesisRoutes(ctx: Context, current: () => ResolvedTtsSettings, runtime: SynthesisRuntime = {}): void {
  const connection = runtime.connectDoubao ? { connect: runtime.connectDoubao } : {}
  for (const stream of [false, true]) ctx.effect(() => {
    const controllers = new Set<AbortController>()
    const remove = ctx.webServer.register({
      kind: 'exact', path: stream ? TTS_STREAM_ROUTE : TTS_ROUTE,
      async handler(req, res) {
        if (req.method !== 'POST') { res.setHeader('allow', 'POST'); json(res, 405, { error: 'method-not-allowed' }); return }
        if (!sameOriginRequest(req, true)) { json(res, 403, { error: 'cross-origin-denied' }); return }
        if (!isJsonContentType(req)) { json(res, 415, { error: 'unsupported-media-type' }); return }
        let settings = resolveTtsSettings(current())
        let effectiveProvider: SpeechProviderId = settings.provider
        const controller = new AbortController()
        controllers.add(controller)
        let timeout: ReturnType<typeof setTimeout> | undefined
        let disconnected = false
        let offEngine = () => {}
        const abort = () => { disconnected = true; controller.abort() }
        req.once('aborted', abort)
        res.once('close', abort)
        try {
          let body: SynthesizeBody
          try { body = await readJsonBody(req) as SynthesizeBody } catch (error) {
            throw new TtsProviderError(error instanceof Error && error.message === 'request-body-too-large' ? 'request-body-too-large' : 'invalid-json', 'Invalid synthesis request.', error instanceof Error && error.message === 'request-body-too-large' ? 413 : 400)
          }
          if (!body || typeof body !== 'object' || Array.isArray(body)) throw new TtsProviderError('invalid-request', undefined, 400)
          const service = (typeof ctx.get === 'function' ? ctx.get('speechSynthesis') : undefined) as SpeechSynthesisService | undefined
          const request = { ...body, signal: controller.signal } as SpeechRequest
          const selected = service?.resolveProvider(request)
          effectiveProvider = selected ?? TTS_PROVIDERS.find(provider => provider === body.provider) ?? settings.provider
          if (service && (body.provider === undefined || body.engineRevision !== undefined)) offEngine = service.subscribeEngine(() => controller.abort(new TtsProviderError('speech-engine-changed', undefined, 409)))
          if (service && !stream) {
            if (body.format !== undefined && body.format !== 'mp3' && body.format !== 'wav') throw new TtsProviderError('invalid-audio-format', 'Select MP3 or WAV.', 400)
            const audio = await service.synthesize(request)
```

</details>

**依据 3 · 源码核查**：[package.json:190-193](https://github.com/ppy-web/dsh-plugin-xiaomi-mimo-tts/blob/8767c4589e3b282478b41ced0e21c2ea6009cb68/package.json#L190-L193)

Node 和 DSH 支持范围

```text
  "engines": {
    "node": ">=24.9.0",
    "dsh": ">=0.2.3-alpha.3 <0.3.0-0"
  },
```

#### 缺口

- 未验具体适配器与模型
  **影响**：不能外推取消或存储契约
  **进一步探讨**：单独比较无外部提供者、就绪和退出

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 普通合成、开放管理和下载分别有什么防护边界？

**研究主题**：缺陷与关键质疑、依赖、兼容与流程、功能与机制

#### 完整回答

普通合成要求同源、方法和 JSON，Host 的访问限制仍要按部署核对。开放管理及新版 Studio 要求独立 token 并拒跨站。下载路由显式允许宿主匿名访问，只交付已在服务登记且未过期的产物；能访问 Host 且持有下载链接的人可获取该产物。清理及容量约束不撤回已下载内容。

#### 证据与依据

**依据 1 · 源码核查**：[src/host/synthesis-routes.ts:28-61](https://github.com/ppy-web/dsh-plugin-xiaomi-mimo-tts/blob/8767c4589e3b282478b41ced0e21c2ea6009cb68/src/host/synthesis-routes.ts#L28-L61)

普通请求验证、断开和引擎变更取消

<details>
<summary>查看原文（34行）</summary>

```text
export function registerSynthesisRoutes(ctx: Context, current: () => ResolvedTtsSettings, runtime: SynthesisRuntime = {}): void {
  const connection = runtime.connectDoubao ? { connect: runtime.connectDoubao } : {}
  for (const stream of [false, true]) ctx.effect(() => {
    const controllers = new Set<AbortController>()
    const remove = ctx.webServer.register({
      kind: 'exact', path: stream ? TTS_STREAM_ROUTE : TTS_ROUTE,
      async handler(req, res) {
        if (req.method !== 'POST') { res.setHeader('allow', 'POST'); json(res, 405, { error: 'method-not-allowed' }); return }
        if (!sameOriginRequest(req, true)) { json(res, 403, { error: 'cross-origin-denied' }); return }
        if (!isJsonContentType(req)) { json(res, 415, { error: 'unsupported-media-type' }); return }
        let settings = resolveTtsSettings(current())
        let effectiveProvider: SpeechProviderId = settings.provider
        const controller = new AbortController()
        controllers.add(controller)
        let timeout: ReturnType<typeof setTimeout> | undefined
        let disconnected = false
        let offEngine = () => {}
        const abort = () => { disconnected = true; controller.abort() }
        req.once('aborted', abort)
        res.once('close', abort)
        try {
          let body: SynthesizeBody
          try { body = await readJsonBody(req) as SynthesizeBody } catch (error) {
            throw new TtsProviderError(error instanceof Error && error.message === 'request-body-too-large' ? 'request-body-too-large' : 'invalid-json', 'Invalid synthesis request.', error instanceof Error && error.message === 'request-body-too-large' ? 413 : 400)
          }
          if (!body || typeof body !== 'object' || Array.isArray(body)) throw new TtsProviderError('invalid-request', undefined, 400)
          const service = (typeof ctx.get === 'function' ? ctx.get('speechSynthesis') : undefined) as SpeechSynthesisService | undefined
          const request = { ...body, signal: controller.signal } as SpeechRequest
          const selected = service?.resolveProvider(request)
          effectiveProvider = selected ?? TTS_PROVIDERS.find(provider => provider === body.provider) ?? settings.provider
          if (service && (body.provider === undefined || body.engineRevision !== undefined)) offEngine = service.subscribeEngine(() => controller.abort(new TtsProviderError('speech-engine-changed', undefined, 409)))
          if (service && !stream) {
            if (body.format !== undefined && body.format !== 'mp3' && body.format !== 'wav') throw new TtsProviderError('invalid-audio-format', 'Select MP3 or WAV.', 400)
            const audio = await service.synthesize(request)
```

</details>

**依据 2 · 源码核查**：[src/host/open-api-routes.ts:14-38](https://github.com/ppy-web/dsh-plugin-xiaomi-mimo-tts/blob/8767c4589e3b282478b41ced0e21c2ea6009cb68/src/host/open-api-routes.ts#L14-L38)

开放管理单独 token 及跨站防护

<details>
<summary>查看原文（25行）</summary>

```text
/** All management calls require a separate Host token; browser calls also stay same-origin. */
function authorize(req: IncomingMessage, res: ServerResponse, token: string): boolean {
  const origin = req.headers.origin
  const fetchSite = req.headers['sec-fetch-site']
  let sameOrigin = false
  if (origin !== undefined) {
    try {
      const parsed = new URL(origin)
      sameOrigin = ['http:', 'https:'].includes(parsed.protocol) && parsed.host === req.headers.host
    } catch { /* reject malformed origins */ }
    if (!sameOrigin) { json(res, 403, { error: 'cross-origin-denied' }); return false }
  }
  if (fetchSite === 'cross-site' || fetchSite === 'same-site') {
    json(res, 403, { error: 'cross-origin-denied' })
    return false
  }
  const supplied = req.headers.authorization?.match(/^Bearer (.+)$/iu)?.[1] ?? ''
  const expected = Buffer.from(token.trim())
  const actual = Buffer.from(supplied)
  if (expected.length === 0) { json(res, 503, { error: 'open-api-disabled' }); return false }
  if (actual.length === expected.length && timingSafeEqual(actual, expected)) return true
  res.setHeader('www-authenticate', 'Bearer')
  json(res, 401, { error: 'open-api-unauthorized' })
  return false
}
```

</details>

**依据 3 · 源码核查**：[src/host/open-api-routes.ts:172-195](https://github.com/ppy-web/dsh-plugin-xiaomi-mimo-tts/blob/8767c4589e3b282478b41ced0e21c2ea6009cb68/src/host/open-api-routes.ts#L172-L195)

下载在宿主显式匿名，凭已发布标识访问

<details>
<summary>查看原文（24行）</summary>

```text
  ctx.effect(() => ctx.webServer.register({
    kind: 'prefix', path: TTS_DOWNLOAD_ROUTE, auth: 'anonymous',
    async handler(req, res) {
      if (!method(req, res, ['GET', 'HEAD'])) return
      const pathname = new URL(req.url ?? '/', 'http://localhost').pathname
      const prefix = `${TTS_DOWNLOAD_ROUTE}/`
      const prefixIndex = pathname.lastIndexOf(prefix)
      const audioId = prefixIndex === -1 ? '' : pathname.slice(prefixIndex + prefix.length)
      if (!/^[a-f0-9]{64}$/u.test(audioId)) { json(res, 404, { error: 'audio-not-found' }); return }
      try {
        const artifact = await downloads.get(audioId)
        if (!artifact) { json(res, 404, { error: 'audio-not-found' }); return }
        const file = await open(artifact.path, 'r')
        try {
          const info = await file.stat()
          res.setHeader('content-type', artifact.contentType)
          res.setHeader('content-length', info.size)
          res.setHeader('content-disposition', `attachment; filename="speech-${audioId}.${artifact.format}"`)
          res.setHeader('cache-control', 'no-store')
          res.setHeader('referrer-policy', 'no-referrer')
          res.setHeader('x-content-type-options', 'nosniff')
          if (req.method === 'HEAD') res.end()
          else await pipeline(file.createReadStream({ autoClose: false }), res)
        } finally { await file.close() }
```

</details>

**依据 4 · 源码核查**：[src/host/audio-downloads.ts:15-41](https://github.com/ppy-web/dsh-plugin-xiaomi-mimo-tts/blob/8767c4589e3b282478b41ced0e21c2ea6009cb68/src/host/audio-downloads.ts#L15-L41)

下载数量、期限及不直接映射路径

<details>
<summary>查看原文（27行）</summary>

```text
  async publish(artifact: SpeechArtifact): Promise<SpeechDownload> {
    try {
      if (!this.closed && this.entries.size >= MAX_DOWNLOAD_ENTRIES) await this.sweep()
      if (this.closed) throw new TtsProviderError('speech-service-disposed', 'Speech service stopped.', 503)
      if (this.entries.size >= MAX_DOWNLOAD_ENTRIES) {
        throw new TtsProviderError('speech-download-limit', 'Too many active speech downloads.', 503)
      }
    } catch (error) {
      await artifact.remove()
      throw error
    }
    const audioId = randomBytes(32).toString('hex')
    const expiresAt = this.now() + SPEECH_FILE_TTL_MS
    this.entries.set(audioId, { artifact, expiresAt })
    return {
      audioId, url: `audio/${audioId}`, expiresAt: new Date(expiresAt).toISOString(),
      size: artifact.size, format: artifact.format, contentType: artifact.contentType,
      ...(artifact.durationMs === undefined ? {} : { durationMs: artifact.durationMs }),
    }
  }

  async get(audioId: string): Promise<SpeechArtifact | undefined> {
    const entry = this.entries.get(audioId)
    if (!entry) return
    if (entry.expiresAt > this.now()) return entry.artifact
    this.entries.delete(audioId)
    await entry.artifact.remove()
```

</details>

**依据 5 · 源码核查**：[src/host/open-api-routes.ts:205-219](https://github.com/ppy-web/dsh-plugin-xiaomi-mimo-tts/blob/8767c4589e3b282478b41ced0e21c2ea6009cb68/src/host/open-api-routes.ts#L205-L219)

新增开放 Studio 走同一守卫

<details>
<summary>查看原文（15行）</summary>

```text
  ctx.effect(() => ctx.webServer.register({
    kind: 'exact',
    path: TTS_OPEN_STUDIO_ROUTE,
    auth: 'anonymous',
    async handler(req, res) {
      if (!method(req, res, ['GET', 'POST']) || !authorize(req, res, currentToken())) return
      const studio = (typeof ctx.get === 'function' ? ctx.get('speechStudio') : undefined) as SpeechStudioService | undefined
      if (!studio) { json(res, 503, { error: 'studio-unavailable' }); return }
      try {
        if (req.method === 'GET') {
          const params = new URL(req.url ?? '/', 'http://localhost').searchParams
          const requestId = params.get('requestId')
          if (requestId !== null) {
            if (params.has('taskId')) throw new TtsProviderError('invalid-request', undefined, 400)
            json(res, 200, { request: await studio.getDirectorRequest(requestId) })
```

</details>

#### 缺口

- 未验网络可达及下载生命周期
  **影响**：既有内容扩散与服务治理须独立确认
  **进一步探讨**：只用公开样本检查有效期、退出和分享预期

<a id="research-q05"></a>

<a id="detail-section-15"></a>

### Q05 · 单次朗读何时值得采用？

**研究主题**：场景与需求、效果与总成本、采用判断、新假设与验证

#### 完整回答

边处理任务边听长回复的人可先在独立配置用公开内容做单次朗读，保持自动、外部引擎和开放管理关闭。相较复制到浏览器语音工具，宿主保留原回复位置并显示字幕。若限定词遗漏、停止不及时、上游边界不清或历史下载残留，回原文或原系统语音。

#### 证据与依据

**依据 1 · 源码核查**：[src/client/index.tsx:301-316](https://github.com/ppy-web/dsh-plugin-xiaomi-mimo-tts/blob/8767c4589e3b282478b41ced0e21c2ea6009cb68/src/client/index.tsx#L301-L316)

注册字幕与回复朗读槽位

<details>
<summary>查看原文（16行）</summary>

```text
  registerSlotContribution(ctx, 'conversation.input.dock', () => ctx.slots.register({
    name: 'conversation.input.dock',
    id: 'xiaomi-mimo-tts-reading-captions',
    order: 997,
    locale: NS,
    inject: (_sessionId: string) => ({ captions, playback, settings: scope, t }),
  }, ReadingCaptionBar))

  registerSlotContribution(ctx, 'conversation.chat.assistant-actions', () => ctx.slots.register({
    name: 'conversation.chat.assistant-actions',
    id: 'xiaomi-mimo-tts',
    order: 20,
    locale: NS,
    inject: (_sessionId: string) => ({ playback, live, local, settings: scope, t, audioFocus, automaticAudioFocus, automaticReading }),
  }, ReadAloudAction))

```

</details>

**依据 2 · 源码核查**：[cordis.patch.yml:3-25](https://github.com/ppy-web/dsh-plugin-xiaomi-mimo-tts/blob/8767c4589e3b282478b41ced0e21c2ea6009cb68/cordis.patch.yml#L3-L25)

安装主插件，自动播放默认关

<details>
<summary>查看原文（23行）</summary>

```text
- insert:
    - id: xiaomi-mimo-tts
      name: 'dsh-xiaomi-tts'
      config:
        enabled: true
        apiKey: ''
        baseURL: 'https://api.xiaomimimo.com/v1'
        model: 'mimo-v2.5-tts'
        voice: '冰糖'
        voiceDesignPrompt: '青年女性，声线清亮、亲切自然，吐字清楚，语速适中，情绪温柔克制。'
        voiceDesignCustomPrompt: '青年女性，声线清亮、亲切自然，吐字清楚，语速适中，情绪温柔克制。'
        presetStylePrompt: '使用清晰、自然、准确的声音朗读，语速适中，停顿自然，语气平和克制，避免夸张表达。'
        format: 'pcm'
        autoPlay: false
        soundEnabled: false
        taskSounds: false
        clickSounds: false
        instruction: '请忠实朗读原文，根据文本语气自然表达，不添加或改写内容。'
        maxTextLength: 12000
        requestTimeoutMs: 120000
        maxMp3AudioBytes: 33554432
        maxWavAudioBytes: 134217728
        maxPausedPcmBytes: 33554432
```

</details>

**依据 3 · 源码核查**：[src/client/history/audio-history.ts:164-192](https://github.com/ppy-web/dsh-plugin-xiaomi-mimo-tts/blob/8767c4589e3b282478b41ced0e21c2ea6009cb68/src/client/history/audio-history.ts#L164-L192)

浏览器 IndexedDB 历史及留存边界

<details>
<summary>查看原文（29行）</summary>

```text
export function retainAudioHistory(entries: readonly AudioHistoryEntry[]): AudioHistoryEntry[] {
  let bytes = 0
  const retained: AudioHistoryEntry[] = []
  for (const entry of [...entries].sort((a, b) => b.createdAt - a.createdAt)) {
    if (entry.blob.size === 0 || entry.blob.size > AUDIO_HISTORY_MAX_BYTES) continue
    if (retained.length >= AUDIO_HISTORY_MAX_ENTRIES || bytes + entry.blob.size > AUDIO_HISTORY_MAX_BYTES) break
    bytes += entry.blob.size
    retained.push(entry)
  }
  return retained
}

class IndexedDbAudioHistoryStorage implements AudioHistoryStorage {
  private database: IDBDatabase | null = null
  private ids = new Set<string>()

  async load(): Promise<AudioHistoryEntry[]> {
    this.database ??= await new Promise<IDBDatabase>((resolve, reject) => {
      let blocked = false
      const request = indexedDB.open('dsh-xiaomi-tts-audio-history', 1)
      request.onupgradeneeded = () => { request.result.createObjectStore('audio', { keyPath: 'id' }) }
      request.onsuccess = () => {
        if (blocked) { request.result.close(); return }
        const database = request.result
        database.onversionchange = () => {
          database.close()
          if (this.database === database) this.database = null
        }
        resolve(database)
```

</details>

**依据 4 · 源码核查**：[src/host/open-api-routes.ts:172-195](https://github.com/ppy-web/dsh-plugin-xiaomi-mimo-tts/blob/8767c4589e3b282478b41ced0e21c2ea6009cb68/src/host/open-api-routes.ts#L172-L195)

下载在宿主显式匿名，凭已发布标识访问

<details>
<summary>查看原文（24行）</summary>

```text
  ctx.effect(() => ctx.webServer.register({
    kind: 'prefix', path: TTS_DOWNLOAD_ROUTE, auth: 'anonymous',
    async handler(req, res) {
      if (!method(req, res, ['GET', 'HEAD'])) return
      const pathname = new URL(req.url ?? '/', 'http://localhost').pathname
      const prefix = `${TTS_DOWNLOAD_ROUTE}/`
      const prefixIndex = pathname.lastIndexOf(prefix)
      const audioId = prefixIndex === -1 ? '' : pathname.slice(prefixIndex + prefix.length)
      if (!/^[a-f0-9]{64}$/u.test(audioId)) { json(res, 404, { error: 'audio-not-found' }); return }
      try {
        const artifact = await downloads.get(audioId)
        if (!artifact) { json(res, 404, { error: 'audio-not-found' }); return }
        const file = await open(artifact.path, 'r')
        try {
          const info = await file.stat()
          res.setHeader('content-type', artifact.contentType)
          res.setHeader('content-length', info.size)
          res.setHeader('content-disposition', `attachment; filename="speech-${audioId}.${artifact.format}"`)
          res.setHeader('cache-control', 'no-store')
          res.setHeader('referrer-policy', 'no-referrer')
          res.setHeader('x-content-type-options', 'nosniff')
          if (req.method === 'HEAD') res.end()
          else await pipeline(file.createReadStream({ autoClose: false }), res)
        } finally { await file.close() }
```

</details>

#### 缺口

- 无完成率或费用数据
  **影响**：综合收益无法量化
  **进一步探讨**：记录点击到听见、遗漏、终止和清除时间

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)
