# Fairy Ⅲ Web 主题

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)

源码版本：[71a3008](https://github.com/AssassinVIX/fairy-zzz-plugin/tree/71a3008f1645fd0117b115988a6bda87eaf813b9)

<!-- BEGIN META -->
[![GitHub ★ 46](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=46&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/AssassinVIX/fairy-zzz-plugin) [![npm 30d 3,087](https://img.shields.io/static/v1?label=npm+30d&message=3%2C087&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-fairy-zzz) [![最新发布 2026-10-29](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-10-29&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-fairy-zzz)
<!-- END META -->

> **功能**：为 DSH Web 提供开机动画、状态眼徽、用量提示及可选的本机语音合成。

> **亮点**：主题把活动动效、用量估算和可选语音组合在同一 Web 界面。[Q01](#research-q01) [Q02](#research-q02)

> **主要限制**：费用取固定价格规则与本机事件，当前轮提示可能读取另一条日志。语音会把合成文件留在本地缓存。[Q02](#research-q02)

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
  - [Q01 · 主题和眼徽如何进入当前界面？](#detail-section-11)
  - [Q02 · 用量估算和本机语音的代价是什么？](#detail-section-12)
  - [Q03 · 适用人群和可量化改进是什么？](#detail-section-13)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：希望定制 DSH Web 状态显示的本地用户，可先使用主题与状态眼徽。

使用默认主题、宿主运行状态和服务方账单。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 状态主题 | 改变 Web 外观与动效 | 依赖 Web 槽位 |
| 估算气泡 | 显示日志推导的费用 | 以服务方账单为准 |
| 本地语音 | 将文字转为音频 | 依赖独立服务，会生成缓存 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| DSH Web 与 webServer | 必需 | 界面槽位和状态路由 | 加载或数据不全 |
| 本机 GPT-SoVITS | 语音必需 | 将文本合成音频 | 保留静默模式 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 外观 | 用户刷新 Web 并查看样式 | 界面与会话仍可访问 |
| 数据 | 用户比对状态与账单 | 无依据的估算不用于记账 |
| 退出 | 用户禁用主题与语音 | 确认多余缓存与本地服务状态 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次使用 | 未知 | 测试浏览器加载与自动播放 | 实际时间未知 |
| 持续使用 | 语音 CPU 与缓存容量未知 | 核对估算并管理服务 | 缺账单对照 |
| 失败恢复 | 未知 | 回到原主题并整理缓存 | 按实际环境处理 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 状态提示 | 按宿主事件切换 | 多会话可靠性 |
| 语音 | 本机服务与缓存 | 音质和延迟 |

> **思考**：费用取固定价格规则与本机事件，当前轮提示可能读取另一条日志。语音会把合成文件留在本地缓存。[Q02](#research-q02)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：主题把活动动效、用量估算和可选语音组合在同一 Web 界面。[Q01](#research-q01) [Q02](#research-q02)

UI 槽位集中挂载皮肤，日志估算和语音留存由宿主管理，两个数据面具有独立故障。

<a id="detail-section-5"></a>

### 1.4 主要限制

费用取固定价格规则与本机事件，当前轮提示可能读取另一条日志。语音会把合成文件留在本地缓存。[Q02](#research-q02)

<a id="detail-section-6"></a>

### 1.5 使用建议

先用纯主题观察状态，不把气泡用于报销或计费。语音试用以前检查本机服务及音频留存。[Q03](#research-q03)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

确认宿主与 Web 客户端接线、用量估算及本机语音请求。未验证实际效果。

- 已检查：作者 README、包清单、源码路径 package.json、index.js、client.js、cordis.patch.yml 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定 Web 和 Host 入口、估算与本地语音路径，未启动目标代码。
- 下一步：对同一合成任务比对默认主题、气泡和服务账单。

**分析版本**

- **仓库**：[AssassinVIX/fairy-zzz-plugin](https://github.com/AssassinVIX/fairy-zzz-plugin)
- **版本号**：1.0.3（[固定提交 71a3008](https://github.com/AssassinVIX/fairy-zzz-plugin/tree/71a3008f1645fd0117b115988a6bda87eaf813b9)）
- **版本日期**：2026-11-10（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

将气泡绑定明确会话，并展示估算覆盖时间和所用价表，可验证多会话错误归因是否减少。[Q03](#research-q03)

对同一合成任务比对默认主题、气泡和服务账单。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .js | source | 2 | 3358 | 2999 | 199 | — |
| .md | source | 2 | 420 | — | — | 5172 |

</details>

**活跃度**

[![近30天关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/AssassinVIX/fairy-zzz-plugin/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-11T01%3A54%3A28.794Z..2026-12-11T01%3A54%3A28.794Z)

暂未获取：Issue 未关闭、近30天新建。

统计日期：2026-12-11。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：喜欢自定义 DSH Web 外观的用户能否启用状态眼徽而保留对语音数据和费用提示的判断？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 主题和眼徽如何进入当前界面？

**研究主题**：场景与需求、功能与机制、贡献与相对优势

#### 完整回答

适合已有 DSH Web 的用户了解可选主题的行为。固定 bundle 安装一条皮肤组件和一个单独的人物预设；Web manifest 立即加载客户端。客户端注册品牌位、主界面标记和 overlay；主机事件更新活动标记，状态路由按持续时间给出思考、工作或完成样式。启动视频播放失败时客户端重试静音，能否有声仍受浏览器策略影响。相较静态主题，这个插件将界面状态变化与视听反馈联动；它没有自行改变模型运行状态。

#### 证据与依据

**依据 1 · 源码核查**：[package.json:48-56](https://github.com/AssassinVIX/fairy-zzz-plugin/blob/71a3008f1645fd0117b115988a6bda87eaf813b9/package.json#L48-L56)

立即加载 Web 客户端。

```text
  "dsh": {
    "bundle": {
      "patch": "./cordis.patch.yml"
    },
    "client": {
      "platform": "web",
      "immediately": true,
      "inject": []
    }
```

**依据 2 · 源码核查**：[cordis.patch.yml:5-14](https://github.com/AssassinVIX/fairy-zzz-plugin/blob/71a3008f1645fd0117b115988a6bda87eaf813b9/cordis.patch.yml#L5-L14)

皮肤和人物预设分别挂载。

<details>
<summary>查看原文（10行）</summary>

```text
- insert:
    - id: fairy-zzz-skin
      name: 'dsh-fairy-zzz'

# 「Fairy 模式」agent 预设：只保留 persona，不写任何工具/上下文插件，
# 换 DSH 版本也不会因为缺件而整组加载失败。
# 本段与 presets/fairy-mode.patch.yml 内容一致（那份是给不想装皮肤的人单独用的）。
- insert:
    - id: preset-fairy
      name: '@deepseek-ai/dsh-agent-preset'
```

</details>

**依据 3 · 源码核查**：[client.js:1641-1660](https://github.com/AssassinVIX/fairy-zzz-plugin/blob/71a3008f1645fd0117b115988a6bda87eaf813b9/client.js#L1641-L1660)

视频和自动播放失败时静音重试。

<details>
<summary>查看原文（20行）</summary>

```text
          const p = video.play()
          if (p && p.catch) p.catch(() => { video.muted = true })
        }
        video.muted = false
        /* 只从头放一次：已经播过或已结束就不再碰 play() */
        if (!video.ended && video.currentTime < 0.05) {
          /* 一开始就占位：中途被卸载重挂也不会再来一遍 */
          bootPlayed = true
          const playing = video.play()
          if (playing && playing.catch) {
            playing.catch(() => {
              if (disposed) return
              video.muted = true
              const retry = video.play()
              if (retry && retry.catch) retry.catch(() => {})
            })
          }
        }
        window.addEventListener('pointerdown', unlock)
        window.addEventListener('keydown', unlock)
```

</details>

**依据 4 · 源码核查**：[client.js:2518-2531](https://github.com/AssassinVIX/fairy-zzz-plugin/blob/71a3008f1645fd0117b115988a6bda87eaf813b9/client.js#L2518-L2531)

实际 UI 槽位注册。

<details>
<summary>查看原文（14行）</summary>

```text
        const mount = (key, spec, component) => {
          guard('inject:' + key, () => {
            ctx.slots.inject(key, () => {
              guard('register:' + key, () => {
                ctx.slots.register({ name: key, ...spec }, component)
              })
            })
          })
        }

        mount('sidebar.brand.mark', { id: 'fairy-zzz-brandmark', priority: 100 }, BrandMark)
        mount('conversation.hero.brand.mark', { id: 'fairy-zzz-hero-mark', priority: 100 }, HeroMark)
        mount('sidebar.brand.name', { id: 'fairy-zzz-brandname', priority: 100 }, BrandName)
        mount('shell.overlay', { id: 'fairy-zzz-skin', order: 24 }, FairySkin)
```

</details>

**依据 5 · 源码核查**：[index.js:599-613](https://github.com/AssassinVIX/fairy-zzz-plugin/blob/71a3008f1645fd0117b115988a6bda87eaf813b9/index.js#L599-L613)

宿主多种事件驱动状态。

<details>
<summary>查看原文（15行）</summary>

```text
    if (typeof ctx.on === 'function') {
      ctx.on('api-session/status', (_sessionId, running) => { moodSeen.api++; markRunning(Boolean(running)) })
      ctx.on('agent/status', (payload) => { moodSeen.agent++; markRunning(payload?.status === 'running') })
      // 插件中途重载时会错过 running=true 的边沿事件，用流式帧把状态补回来
      ctx.on('agent/assistant-stream', () => { moodSeen.stream++; markRunning(true) })
      ctx.on('session/event', (first, second) => {
        moodSeen.session++
        /* 只有真正开始跑步骤的事件才算「在思考」。新建会话会落 agent-preset/selected
           之类的记账事件，以前这里一律 markRunning(true)，于是新建对话时眼睛会一直停在
           思考动画上。宿主不同版本可能按 (session, event) 或 { session, event } 派发，
           两种形状都取。 */
        const payload = second && typeof second === 'object'
          ? second
          : (first && typeof first === 'object' && first.event ? first.event : first)
        if (payload && payload.type === 'step/start') markRunning(true)
```

</details>

**依据 6 · 源码核查**：[index.js:618-635](https://github.com/AssassinVIX/fairy-zzz-plugin/blob/71a3008f1645fd0117b115988a6bda87eaf813b9/index.js#L618-L635)

状态路由把事件映射到动效阶段。

<details>
<summary>查看原文（18行）</summary>

```text
  ctx.effect(() =>
    webServer.register({
      kind: 'exact',
      path: '/fairy-zzz/mood',
      handler: (req, res) => {
        const now = Date.now()
        let state = 'idle'
        if (mood.running) {
          state = now - mood.since > 2500 ? 'working' : 'thinking'
        } else if (mood.doneAt && now - mood.doneAt < 2400) {
          state = 'done'
        }
        sendJson(res, 200, {
          mood: state,
          running: mood.running,
          elapsed: mood.running ? now - mood.since : 0,
          doneAt: mood.doneAt,
        })
```

</details>

#### 缺口

- 固定 Host 中多个会话同时运行时的动效未实测
  **影响**：状态徽章无法当作某一会话的可靠完成回执
  **进一步探讨**：同时运行两个合成会话并比对宿主状态和徽章转换

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 用量估算和本机语音的代价是什么？

**研究主题**：缺陷与关键质疑、依赖、兼容与流程、工程质量与复用、效果与总成本

#### 完整回答

用量提示读取本机日志，按固定价格表、事件时间计算成本，未知模型回退默认价格；本轮估算取最近修改的日志文件中的末轮，可与当前界面任务不同。固定价格和时间规则可能落后于服务方，账单仍需从服务侧核对。语音客户端提交文本到宿主，宿主清理文本并按文本哈希缓存音频文件，随后调用回环 GPT-SoVITS；引擎未就绪、超时或合成失败会表现为请求失败。缓存按文本键命中，同文本换了声音环境时不能以同一缓存证明重新合成。用户需承担服务启动、CPU 和文件留存管理；请求超时不能当作正常响应耗时。

#### 证据与依据

**依据 1 · 源码核查**：[index.js:532-575](https://github.com/AssassinVIX/fairy-zzz-plugin/blob/71a3008f1645fd0117b115988a6bda87eaf813b9/index.js#L532-L575)

计价、默认回退、最近日志与轮次归属。

<details>
<summary>查看原文（44行）</summary>

```text
/* 每一笔都按它自己发生的那一刻计价：白天跑的算高峰价，夜里补跑的算空闲价 */
function addToBucket(bucket, ev) {
  const price = PRICES[ev.model] || DEFAULT_PRICE
  const priceIndex = isPeakAt(ev.time) ? 1 : 0
  const miss = ev.input + ev.write
  bucket.hit += ev.hit
  bucket.miss += miss
  bucket.out += ev.output
  bucket.calls += 1
  bucket.cost += (ev.hit * price.hit[priceIndex] + miss * price.miss[priceIndex] + ev.output * price.out[priceIndex]) / 1e6
}

function collectUsage() {
  const now = new Date()
  const stamp = beijingStamp(now.getTime())
  const todayStart = Date.parse(stamp.date + 'T00:00:00+08:00')
  const peak = peakState(now)

  const today = emptyBucket()
  let latest = null
  for (const file of sessionFiles()) {
    let st
    try {
      st = statSync(file)
    } catch {
      continue
    }
    if (st.mtimeMs < todayStart - 2 * 86400000) continue
    const events = readUsageEvents(file)
    if (latest === null || st.mtimeMs > latest.mtimeMs) latest = { file, mtimeMs: st.mtimeMs, events }
    for (const ev of events) {
      if (ev.time < todayStart) continue
      addToBucket(today, ev)
    }
  }

  let turn = null
  if (latest && latest.events.length > 0) {
    const last = latest.events[latest.events.length - 1]
    if (typeof last.turn === 'number') {
      turn = emptyBucket({ turn: last.turn })
      for (const ev of latest.events) {
        if (ev.turn === last.turn) addToBucket(turn, ev)
      }
```

</details>

**依据 2 · 源码核查**：[client.js:189-203](https://github.com/AssassinVIX/fairy-zzz-plugin/blob/71a3008f1645fd0117b115988a6bda87eaf813b9/client.js#L189-L203)

客户端语音请求与失败。

<details>
<summary>查看原文（15行）</summary>

```text
    async function fetchVoice(text) {
      const controller = new AbortController()
      const timer = setTimeout(() => controller.abort(), 240_000)
      try {
        const res = await fetch('/fairy-zzz/tts', {
          method: 'POST',
          headers: { 'content-type': 'application/json' },
          body: JSON.stringify({ text }),
          signal: controller.signal,
        })
        const data = await res.json().catch(() => ({}))
        if (!res.ok || !data.url) throw new Error(data.error || 'tts failed')
        return data.url
      } finally {
        clearTimeout(timer)
```

</details>

**依据 3 · 源码核查**：[index.js:320-346](https://github.com/AssassinVIX/fairy-zzz-plugin/blob/71a3008f1645fd0117b115988a6bda87eaf813b9/index.js#L320-L346)

回环合成与文本裁剪。

<details>
<summary>查看原文（27行）</summary>

````text
function synthesize(text, file) {
  return enqueue(async () => {
    await ensureEngine()
    const res = await fetch(`http://127.0.0.1:${TTS_PORT}/tts`, {
      method: 'POST',
      headers: { 'content-type': 'application/json' },
      body: JSON.stringify({ text, out: file, speed: TTS_SPEED }),
      signal: AbortSignal.timeout(240_000),
    })
    const data = await res.json().catch(() => ({}))
    if (!res.ok) throw new Error(`tts ${res.status}: ${data.error ?? 'unknown'}`)
    return data
  })
}

function cleanText(raw) {
  return String(raw ?? '')
    .replace(/```[\s\S]*?```/g, '。')
    .replace(/`[^`]*`/g, '')
    .replace(/!\[[^\]]*\]\([^)]*\)/g, '')
    .replace(/\[([^\]]+)\]\([^)]*\)/g, '$1')
    .replace(/https?:\/\/\S+/g, '')
    .replace(/<[^>]+>/g, '')
    .replace(/[*_~#>|]+/g, ' ')
    .replace(/\s+/g, ' ')
    .trim()
    .slice(0, MAX_CHARS)
````

</details>

**依据 4 · 源码核查**：[index.js:785-815](https://github.com/AssassinVIX/fairy-zzz-plugin/blob/71a3008f1645fd0117b115988a6bda87eaf813b9/index.js#L785-L815)

内容哈希缓存和失败响应。

<details>
<summary>查看原文（31行）</summary>

```text
        let text = ''
        try {
          const body = JSON.parse(await readBody(req))
          text = cleanText(body?.text)
        } catch {
          sendJson(res, 400, { error: 'bad request' })
          return
        }
        if (!text) {
          sendJson(res, 400, { error: 'empty text' })
          return
        }
        const hash = createHash('sha1').update(text).digest('hex')
        const file = join(CACHE, `${hash}.wav`)
        const url = `/fairy-zzz/audio/${hash}.wav`
        try {
          if ((await sizeOf(file)) > 0) {
            sendJson(res, 200, { ok: true, url, cached: true })
            return
          }
          let job = pending.get(hash)
          if (!job) {
            await mkdir(CACHE, { recursive: true })
            job = synthesize(text, file).finally(() => pending.delete(hash))
            pending.set(hash, job)
          }
          const data = await job
          sendJson(res, 200, { ok: true, url, cached: false, seconds: data?.seconds ?? 0 })
        } catch (cause) {
          sendJson(res, 502, { error: String(cause?.message ?? cause) })
        }
```

</details>

#### 缺口

- 估算误差、CPU 和音频缓存容量未测
  **影响**：无法依据 UI 数字自动做费用决策或估算语音长期资源
  **进一步探讨**：固定本机测试 profile，对照已知任务用量和账单，再记录合成等待与缓存增长

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 适用人群和可量化改进是什么？

**研究主题**：采用判断、新假设与验证

#### 完整回答

喜欢主题的本地用户可先只观察外观，在没有任务性要求时判断动效是否妨碍阅读。只有能管理本地语音服务和缓存文件时再用合成，使用无敏感文字核对输出。需要精准成本或听觉有可达性需求的人应保留宿主原界面或账单途径。可试验在费用气泡绑定当前会话和显示估算时间，同时显式标记所用价表版本；如果多人在多会话对比中没有减少把另一轮账项当成本轮的错误，这个改动没有价值依据。

#### 证据与依据

**依据 1 · 源码核查**：[index.js:544-575](https://github.com/AssassinVIX/fairy-zzz-plugin/blob/71a3008f1645fd0117b115988a6bda87eaf813b9/index.js#L544-L575)

估算取全体日志及最近文件。

<details>
<summary>查看原文（32行）</summary>

```text
function collectUsage() {
  const now = new Date()
  const stamp = beijingStamp(now.getTime())
  const todayStart = Date.parse(stamp.date + 'T00:00:00+08:00')
  const peak = peakState(now)

  const today = emptyBucket()
  let latest = null
  for (const file of sessionFiles()) {
    let st
    try {
      st = statSync(file)
    } catch {
      continue
    }
    if (st.mtimeMs < todayStart - 2 * 86400000) continue
    const events = readUsageEvents(file)
    if (latest === null || st.mtimeMs > latest.mtimeMs) latest = { file, mtimeMs: st.mtimeMs, events }
    for (const ev of events) {
      if (ev.time < todayStart) continue
      addToBucket(today, ev)
    }
  }

  let turn = null
  if (latest && latest.events.length > 0) {
    const last = latest.events[latest.events.length - 1]
    if (typeof last.turn === 'number') {
      turn = emptyBucket({ turn: last.turn })
      for (const ev of latest.events) {
        if (ev.turn === last.turn) addToBucket(turn, ev)
      }
```

</details>

**依据 2 · 源码核查**：[index.js:797-815](https://github.com/AssassinVIX/fairy-zzz-plugin/blob/71a3008f1645fd0117b115988a6bda87eaf813b9/index.js#L797-L815)

语音结果写缓存且可重复读取。

<details>
<summary>查看原文（19行）</summary>

```text
        const hash = createHash('sha1').update(text).digest('hex')
        const file = join(CACHE, `${hash}.wav`)
        const url = `/fairy-zzz/audio/${hash}.wav`
        try {
          if ((await sizeOf(file)) > 0) {
            sendJson(res, 200, { ok: true, url, cached: true })
            return
          }
          let job = pending.get(hash)
          if (!job) {
            await mkdir(CACHE, { recursive: true })
            job = synthesize(text, file).finally(() => pending.delete(hash))
            pending.set(hash, job)
          }
          const data = await job
          sendJson(res, 200, { ok: true, url, cached: false, seconds: data?.seconds ?? 0 })
        } catch (cause) {
          sendJson(res, 502, { error: String(cause?.message ?? cause) })
        }
```

</details>

**依据 3 · 源码核查**：[client.js:2518-2531](https://github.com/AssassinVIX/fairy-zzz-plugin/blob/71a3008f1645fd0117b115988a6bda87eaf813b9/client.js#L2518-L2531)

主题显示能力有独立槽位。

<details>
<summary>查看原文（14行）</summary>

```text
        const mount = (key, spec, component) => {
          guard('inject:' + key, () => {
            ctx.slots.inject(key, () => {
              guard('register:' + key, () => {
                ctx.slots.register({ name: key, ...spec }, component)
              })
            })
          })
        }

        mount('sidebar.brand.mark', { id: 'fairy-zzz-brandmark', priority: 100 }, BrandMark)
        mount('conversation.hero.brand.mark', { id: 'fairy-zzz-hero-mark', priority: 100 }, HeroMark)
        mount('sidebar.brand.name', { id: 'fairy-zzz-brandname', priority: 100 }, BrandName)
        mount('shell.overlay', { id: 'fairy-zzz-skin', order: 24 }, FairySkin)
```

</details>

#### 缺口

- 未执行外观兼容和账户对照
  **影响**：只能建议局部观察和隔离试用
  **进一步探讨**：比较固定版本默认主题及插件的可读性、账单误认率和退出步骤

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)
