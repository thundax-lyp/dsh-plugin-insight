# Dania Voice

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)

源码版本：[8b6560d](https://github.com/xcw520/dsh-dania-voice/tree/8b6560d3fa863af259c521c0fe1b704b685c2b26)

<!-- BEGIN META -->
[![GitHub ★ 31](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=31&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/xcw520/dsh-dania-voice) [![npm 30d 2,247](https://img.shields.io/static/v1?label=npm+30d&message=2%2C247&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-dania-voice) [![最新发布 2026-11-28](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-28&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-dania-voice)
<!-- END META -->

> **功能**：监听 DSH 助手回复并由 GPT-SoVITS 合成，浏览器挂件播放语音。

> **亮点**：从宿主回合直接自动排队，针对代码和长文本增加预处理。[Q01](#research-q01) [Q03](#research-q03)

> **主要限制**：语音准确性、实例范围重读和实际数据目的地都有配置或运行条件。[Q02](#research-q02) [Q03](#research-q03)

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
  - [Q01 · 朗读在哪个环节发生？](#detail-section-11)
  - [Q02 · 哪个服务能看到要朗读的文本？](#detail-section-12)
  - [Q03 · 重读和会话切换会取哪个范围？](#detail-section-13)
  - [Q04 · 本地引擎、缓存和失败恢复负担如何？](#detail-section-14)
  - [Q05 · 如何与系统朗读做同题验收？](#detail-section-15)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：需要听 DSH 最后一次回复的人可在浏览器控制自动朗读。[Q01](#research-q01)

使用系统朗读或手工将当前文本送入现有 TTS。[Q05](#research-q05)

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

**能力**

| 能力 | 用途 | 边界 |
| --- | --- | --- |
| 回合朗读 | 听助手回复 | 由会话事件触发 |
| 合成和缓存 | 朗读与重播 | 依赖实际 TTS 地址和本机空间 |
| 界面 | 播放和显式重读 | 浏览器交互及多会话待核 |

| 依赖或条件 | 是否必需 | 用途 | 缺失时 |
| --- | --- | --- | --- |
| DSH Host 与浏览器 | 必需 | 触发与播放 | 不能启用 |
| GPT-SoVITS 与模型 | 必需 | 合成语音 | 合成报错 |
| 合适算力和磁盘 | 日常使用需要 | 下载和缓存 | 初次或持续使用受限 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 试听 | 用户打开短文本回合 | 浏览器得到正确语音 |
| 核对 | 用户关掉再重读 | 范围及停止可解释 |
| 比较 | 用户试听系统朗读 | 对照时间、关键事实与开销 |

**效果与成本**

| 阶段 | 资源 | 人工 | 未知 |
| --- | --- | --- | --- |
| 首次 | 安装模型与磁盘 | 核对 Node、Python、GPU | 下载时长未测 |
| 持续 | 合成与缓存 | 处理短音词和延迟 | CPU 表现未测 |
| 退出 | 禁用浏览器朗读 | 查缓存保留 | 清理后实际体验未知 |

| 效果项 | 当前证据支持 | 尚待确定 |
| --- | --- | --- |
| 自动朗读 | 回合事件接通 | 真实延迟 |
| 重读 | 保存上次文本 | 多会话准确性 |
| 本地默认路径 | 默认 Loopback | 远程部署范围 |

> **思考**：语音准确性、实例范围重读和实际数据目的地都有配置或运行条件。[Q02](#research-q02) [Q03](#research-q03)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：从宿主回合直接自动排队，针对代码和长文本增加预处理。[Q01](#research-q01) [Q03](#research-q03)

检查实际合成端点、会话缓存与首段播放。[Q02](#research-q02) [Q03](#research-q03) [Q04](#research-q04)

<a id="detail-section-5"></a>

### 1.4 主要限制

语音准确性、实例范围重读和实际数据目的地都有配置或运行条件。[Q02](#research-q02) [Q03](#research-q03)

<a id="detail-section-6"></a>

### 1.5 使用建议

有限的单机公开文本试用，需与系统朗读同题比较。[Q05](#research-q05)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

源码支持宿主、合成和 Web 播放链，未安装引擎或评价听感。

- 已检查：作者 README、包清单、源码路径 README.zh.md、client.js、cordis.patch.yml、index.js、package.json 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定根包的 Host 事件、TTS 配置、浏览器播放和缓存。
- 下一步：只核固定源码，未下载模型或执行 TTS。

**分析版本**

- **仓库**：[xcw520/dsh-dania-voice](https://github.com/xcw520/dsh-dania-voice)
- **版本号**：1.2.0（[固定提交 8b6560d](https://github.com/xcw520/dsh-dania-voice/tree/8b6560d3fa863af259c521c0fe1b704b685c2b26)）
- **版本日期**：2026-11-28（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

假设自动回合触发比系统朗读省操作且关键信息准确，遇到错误复读或明显漏报时否决。[Q05](#research-q05)

只核固定源码，未下载模型或执行 TTS。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .js | source | 2 | 2104 | 1648 | 378 | — |
| .md | source | 3 | 388 | — | — | 2906 |
| .mjs | source | 1 | 334 | 257 | 52 | — |
| .mjs | test | 2 | 200 | 167 | 3 | — |

</details>

**活跃度**

[![Issue 未关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/xcw520/dsh-dania-voice/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=0&color=737b86&logo=github)](https://github.com/xcw520/dsh-dania-voice/issues?q=is%3Aissue+created%3A2026-11-07T02%3A09%3A08.030Z..2026-12-07T02%3A09%3A08.030Z) [![近30天关闭 1](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=1&color=737b86&logo=github)](https://github.com/xcw520/dsh-dania-voice/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-07T02%3A09%3A08.030Z..2026-12-07T02%3A09%3A08.030Z)



统计日期：2026-12-07。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：核对使用者能否在 DSH 中听到本轮回复、关闭朗读并理解语音和缓存的传输范围。

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 朗读在哪个环节发生？

**研究主题**：场景与需求、贡献与相对优势

#### 完整回答

希望边做事边听 DSH 回复的人，可在浏览器挂件打开朗读。Host 监听 assistant/message 和 turn/end，按 session 暂存最后一条有文本的助手消息，回合结束再排队。安装包实际注入浏览器脚本，将播放放在用户设备。相较手工复制回复到 TTS，新的步骤是自动绑定回合和使用挂件控制。

#### 证据与依据

**依据 1 · 源码核查**：[package.json:29-36](https://github.com/xcw520/dsh-dania-voice/blob/8b6560d3fa863af259c521c0fe1b704b685c2b26/package.json#L29-L36)

声明 DSH bundle 和版本要求

```text
  "dsh": {
    "bundle": {
      "patch": "./cordis.patch.yml"
    },
    "manifestVersion": 1
  },
  "engines": {
    "dsh": ">=0.1.7-rc.1 <0.3.0-0"
```

**依据 2 · 源码核查**：[index.js:807-839](https://github.com/xcw520/dsh-dania-voice/blob/8b6560d3fa863af259c521c0fe1b704b685c2b26/index.js#L807-L839)

实际取最后文本并在回合结束排队

<details>
<summary>查看原文（33行）</summary>

```text
  // ── 会话事件 ──────────────────────────────────────────────────────────────
  /** 每个会话本轮最后一条带正文的助手消息。 */
  const pending = new Map()
  try {
    ctx.on('session/event', (session, event) => {
      try {
        const type = event?.type
        const data = event?.data
        if (!data || typeof data !== 'object') return
        const sid = session?.id ?? 'default'

        if (type === 'assistant/message') {
          const message = data.message
          if (!message || !Array.isArray(message.content)) return
          const texts = []
          for (const block of message.content) {
            if (block && block.type === 'text' && typeof block.text === 'string' && block.text.trim()) {
              texts.push(block.text)
            }
          }
          if (texts.length > 0) pending.set(sid, { turn: data.turn, text: texts.join('\n') })
          return
        }

        if (type === 'turn/end') {
          const collected = pending.get(sid)
          pending.delete(sid)
          if (!collected) return
          // 记住这一轮的正文，「重读上一段」要用；即使当时关着朗读也记。
          lastTurnText = collected.text
          // 读配置而不是读闭包：设置面板可能在会话进行中把开关关掉。
          if (!effective().enabled) return
          enqueueSpeech(collected.text)
```

</details>

**依据 3 · 源码核查**：[index.js:860-875](https://github.com/xcw520/dsh-dania-voice/blob/8b6560d3fa863af259c521c0fe1b704b685c2b26/index.js#L860-L875)

自动注入浏览器入口

<details>
<summary>查看原文（16行）</summary>

```text
  // ── 注入（必须同步注册） ──────────────────────────────────────────────────
  try {
    ctx.on('webserver/index-inject', (table) => {
      try {
        if (!Array.isArray(table)) return
        for (const row of table) {
          if (row && row.kind === 'script' && typeof row.text === 'string' && row.text.includes(CLIENT_ROUTE)) return
        }
        table.push({
          kind: 'script',
          placement: 'body',
          text:
            '(function(){try{var d=document.body||document.head||document.documentElement;if(!d)return;'
            + 'if(document.querySelector("script[data-dania-voice]"))return;'
            + 'var s=document.createElement("script");s.src="' + CLIENT_ROUTE + '?v=' + Date.now() + '";s.async=true;'
            + 's.setAttribute("data-dania-voice","1");s.onerror=function(){};d.appendChild(s)}catch(e){}})()',
```

</details>

#### 缺口

- 目标宿主回合事件和浏览器自动播放是否兼容。
  **影响**：挂件出现不能证明自动播放。
  **进一步探讨**：固定宿主测试一个正常回合。

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 哪个服务能看到要朗读的文本？

**研究主题**：功能与机制、工程质量与复用、缺陷与关键质疑

#### 完整回答

默认本机地址给 GPT-SoVITS，合成由 DSH Host 发 POST，浏览器只处理队列和音频。配置允许更改 baseUrl，请求跟随当前地址，实际传输边界由部署决定。浏览器取音频出声，Host 若部署在远端，二者不在同一设备；即使 Host 采用默认地址，也只说明 TTS 处于 Host 的 loopback。

#### 证据与依据

**依据 1 · 源码核查**：[index.js:83-92](https://github.com/xcw520/dsh-dania-voice/blob/8b6560d3fa863af259c521c0fe1b704b685c2b26/index.js#L83-L92)

默认服务地址

<details>
<summary>查看原文（10行）</summary>

```text
  /** 主动朗读开关。 */
  enabled: true,
  volume: 1,
  speed: 1,
  /** 是否也朗读用户自己的消息。 */
  speakUser: false,
  baseUrl: 'http://127.0.0.1:9880',
  /**
   * 部署根目录。留空 = `$DSH_HOME/dania-voice`。
   *
```

</details>

**依据 2 · 源码核查**：[index.js:711-745](https://github.com/xcw520/dsh-dania-voice/blob/8b6560d3fa863af259c521c0fe1b704b685c2b26/index.js#L711-L745)

组成含文本的请求并调用有效地址

<details>
<summary>查看原文（35行）</summary>

```text
    // 文件名带上影响音色的参数：改了参数就是另一段音频，重读该重新合成；
    // 参数没变时命中缓存，重读是秒回的（不用再跑一遍 GPU）。
    const fingerprint = `${segment}|${cfg.speed}|${cfg.temperature}|${cfg.topK}|${cfg.topP}|${cfg.fragmentInterval}|${cfg.textSplitMethod}`
    const name = `${createHash('sha1').update(fingerprint).digest('hex').slice(0, 16)}.wav`
    const target = join(audioDir(), name)
    if (existsSync(target)) return name

    const body = {
      text: segment,
      text_lang: cfg.textLang,
      ref_audio_path: cfg.refAudio,
      prompt_text: cfg.promptText,
      prompt_lang: cfg.promptLang,
      text_split_method: cfg.textSplitMethod,
      media_type: 'wav',
      streaming_mode: false,
      speed_factor: cfg.speed,
      batch_size: 1,
      parallel_infer: true,
      repetition_penalty: cfg.repetitionPenalty,
      temperature: cfg.temperature,
      top_k: cfg.topK,
      top_p: cfg.topP,
      fragment_interval: cfg.fragmentInterval,
    }
    const controller = new AbortController()
    const timer = setTimeout(() => controller.abort(), TTS_TIMEOUT_MS)
    let response
    try {
      response = await fetch(`${cfg.baseUrl.replace(/\/$/, '')}/tts`, {
        method: 'POST',
        headers: { 'content-type': 'application/json' },
        body: JSON.stringify(body),
        signal: controller.signal,
      })
```

</details>

**依据 3 · 源码核查**：[client.js:466-475](https://github.com/xcw520/dsh-dania-voice/blob/8b6560d3fa863af259c521c0fe1b704b685c2b26/client.js#L466-L475)

浏览器拉取播放队列

<details>
<summary>查看原文（10行）</summary>

```text
    }
    const since = nextCursor
    const res = await fetch(`${ROUTE}/next?since=${since}`, { cache: 'no-store' })
    const data = await res.json()
    nextCursor = data.cursor ?? since
    const got = data.items ?? []
    for (const item of got) pending.push(item)
    if (got.length > 0) state.lastPlayNote = `收到 ${got.length} 段`
    else state.lastPlayNote = `空 sp=${since} 回=${data.cursor} n=${got.length}`
    if (pending.length > 0) next()
```

</details>

#### 缺口

- 用户的 Host 和浏览器实际是否同机，配置是否指向本地。
  **影响**：对隐私范围的结论依赖部署拓扑。
  **进一步探讨**：用虚构文本核对有效 URL、浏览器来源和音频路径。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 重读和会话切换会取哪个范围？

**研究主题**：缺陷与关键质疑、工程质量与复用

#### 完整回答

等待回合结尾的 Map 通过 session 标识区分。turn/end 后把收集内容写入插件实例级 lastTurnText，面板重复操作可能面对最近的另一会话。文本预处理会把代码块等改写成适合朗读的摘要形式，长内容切段。使用中把语音作为听读辅助，特别是代码、数字和多个活动会话要保留文字核对。

#### 证据与依据

**依据 1 · 源码核查**：[index.js:285-310](https://github.com/xcw520/dsh-dania-voice/blob/8b6560d3fa863af259c521c0fe1b704b685c2b26/index.js#L285-L310)

语音清洗重写正文

<details>
<summary>查看原文（26行）</summary>

````text
export function cleanForSpeech(text) {
  if (typeof text !== 'string') return ''
  return text
    .replace(/```[\s\S]*?```/g, ` ${CODE_BLOCK_TEXT} `)
    .replace(/~~~[\s\S]*?~~~/g, ` ${CODE_BLOCK_TEXT} `)
    // 网址要在处理行内代码之前删：`https://...` 常被包在反引号里，
    // 先走反引号那条就会被当标识符念成一串字母。
    // 结尾不能吃反引号，否则会剩下一只孤零零的 ` 被念出来。
    .replace(/https?:\/\/[^\s`]+/g, ' ')
    .replace(/\bwww\.[^\s`]+/g, ' ')
    .replace(/`([^`\n]+)`/g, (_, code) => ` ${speakableCode(code)} `)
    .replace(/!\[[^\]]*\]\([^)]*\)/g, ' ')
    .replace(/\[([^\]]*)\]\([^)]*\)/g, '$1')
    .replace(/^\s*\|.*\|\s*$/gm, '')
    .replace(/^\s*[-*+]\s+/gm, '')
    .replace(/^\s*\d+[.)]\s+/gm, '')
    .replace(/^\s*#{1,6}\s*/gm, '')
    .replace(/[ \t]+/g, ' ')
    // 表格行删掉后会留下只有空格的空行，先把行尾空格和空行清干净，
    // 否则补句号那一步会对着空行加一批莫名其妙的句号。
    .replace(/[ \t]+\n/g, '\n')
    .replace(/\n[ \t]+/g, '\n')
    .replace(/\n{2,}/g, '\n')
    // markdown 的换行对眼睛是排版，对耳朵是停顿。列表项和标题行末尾没有标点，
    // 直接和下一行拼起来会念成一长串（实测「行内代码转英文代码块给一句交代」
    // 中间一点缝都没有）。这里给没有句末标点的行补一个句号，让它断开。
````

</details>

**依据 2 · 源码核查**：[index.js:345-365](https://github.com/xcw520/dsh-dania-voice/blob/8b6560d3fa863af259c521c0fe1b704b685c2b26/index.js#L345-L365)

长段拆分

<details>
<summary>查看原文（21行）</summary>

```text
export function splitSegments(text, maxLen = SEGMENT_CHARS) {
  const rough = String(text)
    .split(/(?<=[。！？!?；;…\n])/)
    .map((s) => s.trim())
    .filter(Boolean)

  // 先按上限**聚合**，而不是见到句号就切开。
  // 短句独立合成会让每句都重新"起调"，听感上语速忽快忽慢、句尾气音多；
  // 把相邻短句并成一段交给 GPT-SoVITS，它自己按标点断，韵律才连贯。
  const merged = []
  let buffer = ''
  for (const piece of rough) {
    if (buffer !== '' && buffer.length + piece.length > maxLen) {
      merged.push(buffer)
      buffer = ''
    }
    buffer += piece
    if (buffer.length >= maxLen) {
      merged.push(buffer)
      buffer = ''
    }
```

</details>

**依据 3 · 源码核查**：[index.js:807-850](https://github.com/xcw520/dsh-dania-voice/blob/8b6560d3fa863af259c521c0fe1b704b685c2b26/index.js#L807-L850)

会话暂存与实例级上一条文本

<details>
<summary>查看原文（44行）</summary>

```text
  // ── 会话事件 ──────────────────────────────────────────────────────────────
  /** 每个会话本轮最后一条带正文的助手消息。 */
  const pending = new Map()
  try {
    ctx.on('session/event', (session, event) => {
      try {
        const type = event?.type
        const data = event?.data
        if (!data || typeof data !== 'object') return
        const sid = session?.id ?? 'default'

        if (type === 'assistant/message') {
          const message = data.message
          if (!message || !Array.isArray(message.content)) return
          const texts = []
          for (const block of message.content) {
            if (block && block.type === 'text' && typeof block.text === 'string' && block.text.trim()) {
              texts.push(block.text)
            }
          }
          if (texts.length > 0) pending.set(sid, { turn: data.turn, text: texts.join('\n') })
          return
        }

        if (type === 'turn/end') {
          const collected = pending.get(sid)
          pending.delete(sid)
          if (!collected) return
          // 记住这一轮的正文，「重读上一段」要用；即使当时关着朗读也记。
          lastTurnText = collected.text
          // 读配置而不是读闭包：设置面板可能在会话进行中把开关关掉。
          if (!effective().enabled) return
          enqueueSpeech(collected.text)
          return
        }

        if (type === 'user/message' && effective().speakUser) {
          const message = data.message
          const text = typeof message?.content === 'string'
            ? message.content
            : Array.isArray(message?.content)
              ? message.content.filter((b) => b?.type === 'text').map((b) => b.text).join('\n')
              : ''
          if (text) enqueueSpeech(text)
```

</details>

#### 缺口

- 重读在多标签两会话下的实际呈现。
  **影响**：可听到方向出错或遗漏文字。
  **进一步探讨**：独立回合输入两句不同虚构内容，检查重复操作。

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 本地引擎、缓存和失败恢复负担如何？

**研究主题**：效果与总成本、依赖、兼容与流程、工程质量与复用

#### 完整回答

引擎通过独立步骤安装，作者说明需 Python 3.10–3.12、约 5 GB 磁盘，GPU 建议，CPU 另有耗时。宿主发起合成并限制等待，对失败 HTTP 和过短音频报错。清理有 stale 文件筛选，启用状态需按实际配置确认。初次模型下载、合成等待、缓存磁盘、重新部署都要记入方案，README 资源数只有作者估计。

#### 证据与依据

**依据 1 · 作者声明**：[README.zh.md:32-57](https://github.com/xcw520/dsh-dania-voice/blob/8b6560d3fa863af259c521c0fe1b704b685c2b26/README.zh.md#L32-L57)

作者预估系统要求、下载和可续装

<details>
<summary>查看原文（26行）</summary>

````text
## 环境要求

| 项目 | 说明 |
|---|---|
| DSH | `>= 0.1.7-rc.1` |
| Python | **3.10 – 3.12**（安装器只负责找，不负责装） |
| 显卡 | 建议 NVIDIA、8 GB 以上显存；用 CPU 也能跑，但慢好几倍 |
| 磁盘 | 约 5 GB（PyTorch + 底模 + 音色模型） |
| ffmpeg | 多数情况下用不到，装了更保险 |

## 安装

```sh
dsh plugin --profile web add dsh-dania-voice
```

然后打开挂件面板，点 **「一键部署」**。安装器是独立进程，进度会实时显示在同一个面板里：

1. 在安装目录下建 Python 虚拟环境
2. 装 PyTorch（检测到 `nvidia-smi` 就装 CUDA 版）
3. 装推理依赖
4. 下载 GPT-SoVITS 源码（约 50 MB）
5. 下载预训练底模（约 1.6 GB）
6. 下载音色模型与参考音频（约 320 MB）

**可以反复重跑**：中途失败再点一次，已完成的步骤会自动跳过。第 5 步是 1.6 GB 的下载，这个特性很重要。
````

</details>

**依据 2 · 源码核查**：[index.js:203-230](https://github.com/xcw520/dsh-dania-voice/blob/8b6560d3fa863af259c521c0fe1b704b685c2b26/index.js#L203-L230)

缓存筛选与删除错误处理

<details>
<summary>查看原文（28行）</summary>

```text
export function isStaleVoiceFile(name, mtimeMs, now = Date.now()) {
  return /^[a-f0-9]{16}\.wav$/.test(name) && now - mtimeMs > CLEAN_KEEP_MS
}

/**
 * 扫一个目录，把三天前的旧语音删掉。
 *
 * 名字不合规的、读不到的、正在被占用的，都只跳过，不抛错——清理是顺手做的事，
 * 不该因为一个文件删不掉就让整轮朗读失败。
 * @param {string} dir - 缓存目录。
 * @param {number} [now] - 当前时间，默认取现在（测试时传固定值）。
 * @returns {{removed:number, bytes:number}} 删掉的数量与字节数。
 */
export function removeStaleVoices(dir, now = Date.now()) {
  let removed = 0
  let bytes = 0
  let names
  try {
    names = readdirSync(dir)
  } catch {
    return { removed, bytes }
  }
  for (const name of names) {
    if (!/^[a-f0-9]{16}\.wav$/.test(name)) continue
    const file = join(dir, name)
    let stat
    try {
      stat = statSync(file)
```

</details>

**依据 3 · 源码核查**：[index.js:736-756](https://github.com/xcw520/dsh-dania-voice/blob/8b6560d3fa863af259c521c0fe1b704b685c2b26/index.js#L736-L756)

请求超时、响应校验和文件落盘

<details>
<summary>查看原文（21行）</summary>

```text
    const controller = new AbortController()
    const timer = setTimeout(() => controller.abort(), TTS_TIMEOUT_MS)
    let response
    try {
      response = await fetch(`${cfg.baseUrl.replace(/\/$/, '')}/tts`, {
        method: 'POST',
        headers: { 'content-type': 'application/json' },
        body: JSON.stringify(body),
        signal: controller.signal,
      })
    } finally {
      clearTimeout(timer)
    }
    if (!response.ok) {
      const detail = await response.text().catch(() => '')
      throw new Error(`TTS ${response.status}: ${detail.slice(0, 200)}`)
    }
    const buffer = Buffer.from(await response.arrayBuffer())
    if (buffer.length < 1000) throw new Error('TTS 返回的音频为空')
    writeFileSync(target, buffer)
    return name
```

</details>

#### 缺口

- 目标硬件首段延迟和 CPU 情况未测。
  **影响**：无法用文档推断无障碍服务可用性。
  **进一步探讨**：记录首轮下载安装、首字节和后续复读耗时。

<a id="research-q05"></a>

<a id="detail-section-15"></a>

### Q05 · 如何与系统朗读做同题验收？

**研究主题**：采用判断、新假设与验证、效果与总成本

#### 完整回答

在同一设备同一 DSH 会话中用混合中英文、标识符和长亮点的非敏感文本，比较系统朗读与插件在延迟、听懂关键事实和停止上的表现，同时确认高频切换与目标 URL。假设接入能减少手动操作而保持关键信息正确。若过滤改变关键内容、重读跨会话或硬件开销抵消自动化便利，则保留系统朗读。

#### 证据与依据

**依据 1 · 源码核查**：[index.js:285-310](https://github.com/xcw520/dsh-dania-voice/blob/8b6560d3fa863af259c521c0fe1b704b685c2b26/index.js#L285-L310)

预处理的实际变换

<details>
<summary>查看原文（26行）</summary>

````text
export function cleanForSpeech(text) {
  if (typeof text !== 'string') return ''
  return text
    .replace(/```[\s\S]*?```/g, ` ${CODE_BLOCK_TEXT} `)
    .replace(/~~~[\s\S]*?~~~/g, ` ${CODE_BLOCK_TEXT} `)
    // 网址要在处理行内代码之前删：`https://...` 常被包在反引号里，
    // 先走反引号那条就会被当标识符念成一串字母。
    // 结尾不能吃反引号，否则会剩下一只孤零零的 ` 被念出来。
    .replace(/https?:\/\/[^\s`]+/g, ' ')
    .replace(/\bwww\.[^\s`]+/g, ' ')
    .replace(/`([^`\n]+)`/g, (_, code) => ` ${speakableCode(code)} `)
    .replace(/!\[[^\]]*\]\([^)]*\)/g, ' ')
    .replace(/\[([^\]]*)\]\([^)]*\)/g, '$1')
    .replace(/^\s*\|.*\|\s*$/gm, '')
    .replace(/^\s*[-*+]\s+/gm, '')
    .replace(/^\s*\d+[.)]\s+/gm, '')
    .replace(/^\s*#{1,6}\s*/gm, '')
    .replace(/[ \t]+/g, ' ')
    // 表格行删掉后会留下只有空格的空行，先把行尾空格和空行清干净，
    // 否则补句号那一步会对着空行加一批莫名其妙的句号。
    .replace(/[ \t]+\n/g, '\n')
    .replace(/\n[ \t]+/g, '\n')
    .replace(/\n{2,}/g, '\n')
    // markdown 的换行对眼睛是排版，对耳朵是停顿。列表项和标题行末尾没有标点，
    // 直接和下一行拼起来会念成一长串（实测「行内代码转英文代码块给一句交代」
    // 中间一点缝都没有）。这里给没有句末标点的行补一个句号，让它断开。
````

</details>

**依据 2 · 源码核查**：[index.js:831-850](https://github.com/xcw520/dsh-dania-voice/blob/8b6560d3fa863af259c521c0fe1b704b685c2b26/index.js#L831-L850)

回合完成与用户语音配置

<details>
<summary>查看原文（20行）</summary>

```text
        if (type === 'turn/end') {
          const collected = pending.get(sid)
          pending.delete(sid)
          if (!collected) return
          // 记住这一轮的正文，「重读上一段」要用；即使当时关着朗读也记。
          lastTurnText = collected.text
          // 读配置而不是读闭包：设置面板可能在会话进行中把开关关掉。
          if (!effective().enabled) return
          enqueueSpeech(collected.text)
          return
        }

        if (type === 'user/message' && effective().speakUser) {
          const message = data.message
          const text = typeof message?.content === 'string'
            ? message.content
            : Array.isArray(message?.content)
              ? message.content.filter((b) => b?.type === 'text').map((b) => b.text).join('\n')
              : ''
          if (text) enqueueSpeech(text)
```

</details>

**依据 3 · 源码核查**：[client.js:375-389](https://github.com/xcw520/dsh-dania-voice/blob/8b6560d3fa863af259c521c0fe1b704b685c2b26/client.js#L375-L389)

播放需要浏览器交互恢复上下文

<details>
<summary>查看原文（15行）</summary>

```text
  /** 在真实点击里创建/恢复 AudioContext —— 只做一次，之后一直有效。 */
  function unlock() {
    try {
      if (audioCtx === null) {
        const Ctor = window.AudioContext || window.webkitAudioContext
        if (Ctor) audioCtx = new Ctor()
      }
      if (audioCtx && audioCtx.state === 'suspended') audioCtx.resume().catch(() => {})
    } catch (error) {
      state.lastError = `音频上下文创建失败：${error.message}`
    }
  }

  function next() {
    if (playing) return
```

</details>

#### 缺口

- 听写质量和恢复时间未对照。
  **影响**：有试听价值，不能保证准确传达代码或数字。
  **进一步探讨**：用系统朗读和插件对同一短文记录结果。

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)
