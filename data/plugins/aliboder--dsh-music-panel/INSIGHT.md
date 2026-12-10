# DSH Music Panel

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)

源码版本：[d731f25](https://github.com/Aliboder/dsh-music-panel/tree/d731f25e4a4d6091b8e7820b0c7cefbbe75afbed)

<!-- BEGIN META -->
[![GitHub ★ 51](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=51&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/Aliboder/dsh-music-panel) [![npm 30d 35,450](https://img.shields.io/static/v1?label=npm+30d&message=35%2C450&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-music-panel) [![最新发布 2026-12-05](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-05&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-music-panel)
<!-- END META -->

> **功能**：在 DeepSeek Harness 中播放本地、在线与自建曲库，提供统一队列、歌词、音效和模型控制。

> **亮点**：[Q01](#research-q01) 把多个来源与同一队列、Web 面板和实际控制组合。

> **主要限制**：[Q02](#research-q02) 控制已收到、已取得流和设备出声各有独立条件。[Q03](#research-q03) 登录与本机资料管理仍需核查。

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
  - [Q01 · DSH 用户想在工作时连续听本地和在线曲目，面板增加什么？](#detail-section-11)
  - [Q02 · 曲目被匹配后，哪些情况仍可能听不到？](#detail-section-12)
  - [Q03 · 账号、mpv 与数据清理分别需要什么条件？](#detail-section-13)
  - [Q04 · 怎样验证比已有播放器少操作，并避免耗时转到排错？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：工作期间播放本地和自建曲库，同时在 DSH 控制播放。

使用现有本地播放器和在线服务，离开 DSH 手工切换。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 播放 | 多来源使用同界面 | 媒体与输出可用 |
| 模型操作 | 控制队列 | 受宿主与 Web 消费支持 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| DSH Web 和可读取曲库 | 是 | 本地试听 | 用原播放器 |
| 在线服务或自建端 | 按来源 | 访问外部曲目 | 退回本地 |
| mpv 和设备 | 原生 HiFi 可选 | 独占输出 | 使用 Web Audio |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 准备 | 加入几条本地音频 | 核对实际目录 |
| 播放 | 切歌、暂停和恢复 | 确认真实声音 |
| 退出 | 关闭并检查状态 | 回原播放器 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次 | 本机曲库与可选设备 | 扫描和输出设置 | 用时未测 |
| 持续 | 缓存、带宽和可选模型 | 核对来源 | 订阅成本不同 |
| 恢复 | 可能需重建缓存 | 排查设备和播放器 | 完整卸载未测 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 少切应用 | 面板与模型入口 | 操作时间 |
| 混合曲目 | 本地、取流和缓存 | 实际来源可用性 |

> **思考**：[Q02](#research-q02) 控制已收到、已取得流和设备出声各有独立条件。[Q03](#research-q03) 登录与本机资料管理仍需核查。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01) 把多个来源与同一队列、Web 面板和实际控制组合。

[Q02](#research-q02) 命令消费与解码输出是两个阶段。[Q03](#research-q03) 在线和原生输出分别依赖服务。

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q02](#research-q02) 控制已收到、已取得流和设备出声各有独立条件。[Q03](#research-q03) 登录与本机资料管理仍需核查。

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q04](#research-q04) 从本地音频开始，核对挂起和停止，再决定是否加入其他来源。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

源码支持根插件播放、控制和代表性取流路径，设备效果未测。

- 已检查：作者 README、包清单、源码路径 package.json、index.js、src/client/app/plugin.js、src/host/services/media/library.js、README.md、src/host/http/routes/online/streaming.js、src/host/http/routes/online/stream.js 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定根插件、代表性播放、Host 音源及生命周期。未执行。
- 下一步：[Q04](#research-q04) 比较同曲库的首响、切换和停止结果。

**分析版本**

- **仓库**：[Aliboder/dsh-music-panel](https://github.com/Aliboder/dsh-music-panel)
- **版本号**：0.50.9（[固定提交 d731f25](https://github.com/Aliboder/dsh-music-panel/tree/d731f25e4a4d6091b8e7820b0c7cefbbe75afbed)）
- **版本日期**：2026-12-09（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q04](#research-q04) 在同一列表测切换和出声，检验界面收益是否抵消排错。

[Q04](#research-q04) 比较同曲库的首响、切换和停止结果。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 858 | 183379 | — | — | 1402919 |
| .mjs | source | 35 | 4236 | 3278 | 684 | — |
| .js | source | 449 | 320254 | 290474 | 22081 | — |
| .mjs | test | 188 | 20456 | 16579 | 1948 | — |
| .ts | source | 953 | 162201 | 122225 | 26819 | — |
| .cjs | source | 22 | 3352 | 2534 | 537 | — |
| .tsx | source | 159 | 29845 | 24888 | 3016 | — |

</details>

**活跃度**

[![Issue 未关闭 3](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=3&color=737b86&logo=github)](https://github.com/Aliboder/dsh-music-panel/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 35](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=35&color=737b86&logo=github)](https://github.com/Aliboder/dsh-music-panel/issues?q=is%3Aissue+created%3A2026-11-10T03%3A23%3A35.372Z..2026-12-10T03%3A23%3A35.372Z) [![近30天关闭 33](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=33&color=737b86&logo=github)](https://github.com/Aliboder/dsh-music-panel/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-10T03%3A23%3A35.372Z..2026-12-10T03%3A23%3A35.372Z)



统计日期：2026-12-10。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：已有本地曲库或自建服务器的 DSH 用户能否在一个播放器中稳定控制和交替播放？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · DSH 用户想在工作时连续听本地和在线曲目，面板增加什么？

**研究主题**：场景与需求、功能与机制、贡献与相对优势

#### 完整回答

适合已有本地曲库或自建服务器、工作时不想不断切换应用的用户。原有播放器能播本地文件，Web 平台各有来源和队列；同一曲目还要切回应用调整。固定根包挂入宿主路由和 Web，初始化曲库、歌词、状态、收藏及音源，按选择的配置目录扫描。客户端使用独立于面板打开状态的控制队列和播放器。可选模型工具提交播放、暂停和换曲等操作。效果应以用户听到指定版本、队列保持以及能暂停为准。源码和作者说明显示本地、若干在线站点及自建源共用界面，音乐内容仍由用户文件及源提供。

#### 证据与依据

**依据 1 · 源码核查**：[package.json:48-84](https://github.com/Aliboder/dsh-music-panel/blob/d731f25e4a4d6091b8e7820b0c7cefbbe75afbed/package.json#L48-L84)

根包入口和 DSH 声明。

<details>
<summary>查看原文（37行）</summary>

```text
  "exports": {
    ".": "./index.js",
    "./client": "./client.js",
    "./cordis.patch.yml": "./cordis.patch.yml",
    "./locale/*.json": "./locale/*.json",
    "./icon": "./icon.svg",
    "./package.json": "./package.json"
  },
  "files": [
    "index.js",
    "client.js",
    "client.visual.js",
    "src/host/**/*.js",
    "src/host/**/*.json",
    "src/host/**/*.mjs",
    "src/host/assets/**",
    "src/host/vendor/**",
    "cordis.patch.yml",
    "locale/*.json",
    "icon.svg",
    "README.md",
    "docs/使用详情-英文.md",
    "docs/使用详情.md",
    "docs/preview.svg",
    "LICENSE",
    "THIRD_PARTY_NOTICES.md",
    "CHANGELOG.md"
  ],
  "dsh": {
    "bundle": {
      "patch": "./cordis.patch.yml"
    },
    "client": {
      "platform": "web",
      "inject": [
        "@deepseek-ai/dsh-client-ui-conversation",
        "@deepseek-ai/dsh-client-ui-settings"
```

</details>

**依据 2 · 源码核查**：[index.js:53-100](https://github.com/Aliboder/dsh-music-panel/blob/d731f25e4a4d6091b8e7820b0c7cefbbe75afbed/index.js#L53-L100)

初始化播放器、曲库、缓存和监视。

<details>
<summary>查看原文（48行）</summary>

```text
  const settings = createSettings({ dshHome: config.dshHome, seed: config })
  // 诊断日志：`<数据目录>/logs/music/<日期>.jsonl`，7 天自动清。先按「开」建起来，
  // 读到设置里的开关再决定要不要接着写——启动期那几行往往就是问题本身。
  const diag = createDiagnosticsLog({ dir: settings.dir })
  const diagnostics = createDiagnosticsReader({ root: settings.dir })
  // 交出去过的歌的侧车（QQ 的 songmid 等）：取流时按 id 找回，重启后仍在。
  initSongRegistry(settings.dir)
  // 所有音源调用都经由 omni.dispatch：埋点放那儿，一个方法都不用单独补日志。
  setOmniDiagnostics(diag.child('Music:Source'))
  // 歌词匹配是「为什么没歌词」的唯一结论点，成败各记一行。
  setLyricsDiagnostics(diag.child('Music:Lyrics'))
  const stats = createStats({ dir: settings.dir })
  const lyricState = createLyricState({ dir: settings.dir })
  const playback = createPlayback({ dir: settings.dir })
  const favorites = createFavorites({ dir: settings.dir })
  const library = createLibrary({ getSettings: settings.read, stats })
  const playlists = createPlaylists({ dir: settings.dir })
  const providerStore = createProviderStore({ dir: settings.dir })
  const accountStore = createAccountStore({ dir: settings.dir })
  const accountReads = createAccountReads({
    accountStore,
    providerStore,
    omni,
    // 登录过期（账号离开）这一层的结论也进诊断日志：用户报「账号明明还在」时能查到。
    log: diag.child('Music:Account'),
  })
  // Folia's media cache: written after a full play, with its own layout and one-time migration.
  const mediaCache = createMediaCache({ dir: join(settings.dir, 'cache') })
  void mediaCache.ensure()
  /** '' in settings means the plugin's own data directory. */
  function cacheDirFor(config) {
    return config !== null && typeof config === 'object' && typeof config.cacheDir === 'string' && config.cacheDir !== ''
      ? config.cacheDir
      : join(settings.dir, 'cache')
  }
  let libraryRevision = 0
  const watcher = createLibraryWatcher({
    getConfig: settings.read,
    async onChange() {
      await library.scan({ refresh: true })
      libraryRevision += 1
    },
  })
  // The cache directory lives in settings.json; read it once at startup, then switch.
  void settings.read().then((config) => {
    mediaCache.setDir(cacheDirFor(config))
    diag.setEnabled(config.diagnostics !== false)
    return watcher.sync()
```

</details>

**依据 3 · 源码核查**：[index.js:204-243](https://github.com/Aliboder/dsh-music-panel/blob/d731f25e4a4d6091b8e7820b0c7cefbbe75afbed/index.js#L204-L243)

实际路由和可选模型工具。

<details>
<summary>查看原文（40行）</summary>

```text
  ctx.effect(() => {
    const dispose = ctx.webServer.register({
      kind: 'prefix',
      path: '/music',
      handler: handle,
    })
    return () => {
      if (typeof dispose === 'function') dispose()
    }
  })

  // Model-facing control: queue an action the open player panel applies.
  // Tools / systemPrompt are optional services: read them defensively so the
  // plugin still loads where they are unavailable.
  const tools = typeof ctx.get === 'function' ? ctx.get('tools') : undefined
  if (tools !== undefined && tools !== null && typeof tools.register === 'function') {
    ctx.effect(() => {
      const dispose = tools.register(
        {
          name: 'music_control',
          description:
            'Control the music player: play a song by title/artist (local library or an online provider), pause, next, previous. Actions are queued and applied by the player within about two seconds; the music panel does not need to be open.',
          parameters: {
            type: 'object',
            properties: {
              action: {
                type: 'string',
                enum: ['play', 'pause', 'next', 'previous'],
                description: 'play starts a song, pause stops playback, next/previous switch tracks.',
              },
              query: {
                type: 'string',
                description: 'Song title or artist to look for when action is "play".',
              },
              source: {
                type: 'string',
                enum: ['local', 'netease', 'qq', 'kugouLite', 'bodian', 'qishui', 'navidrome'],
                description:
                  'Where to play from: local library (default), the online providers NetEase / QQ Music / KuGou / Bodian / Qishui (free tracks work without signing in), or navidrome for a self-hosted Navidrome/Subsonic library (configure it in Settings → Online first).',
              },
```

</details>

**依据 4 · 源码核查**：[src/client/app/plugin.js:147-166](https://github.com/Aliboder/dsh-music-panel/blob/d731f25e4a4d6091b8e7820b0c7cefbbe75afbed/src/client/app/plugin.js#L147-L166)

折叠面板不停止控制消费。

<details>
<summary>查看原文（20行）</summary>

```text
  // Folia keeps its sleep timer at the app root; so does the plugin. Folding the panel
  // must not stop a countdown that was already armed.
  ctx.effect(function () {
    return startSleepTimer()
  })

  ctx.effect(function () {
    return function () {
      player.suspend()
    }
  })
  // `music_control` is drained here, not by the panel: folding the panel (or never opening it)
  // must not stop the model from controlling playback.
  ctx.effect(function () {
    return startControlDrainer()
  })

  // 探索页的最近播放/再听一次：跟着插件生命周期记录，和面板是否打开无关。
  ctx.effect(function () {
    return startRecentPlaysRecorder()
```

</details>

**依据 5 · 源码核查**：[src/host/services/media/library.js:212-246](https://github.com/Aliboder/dsh-music-panel/blob/d731f25e4a4d6091b8e7820b0c7cefbbe75afbed/src/host/services/media/library.js#L212-L246)

按用户配置扫描和使用缓存。

<details>
<summary>查看原文（35行）</summary>

```text
   * Scan every configured root. `refresh` bypasses the directory cache.
   *
   * @param {{ refresh?: boolean }} [options]
   */
  async function scan(options = {}) {
    const settings = await getSettings()
    const refresh = options.refresh === true
    const startedAt = Date.now()
    const hidden = new Set(settings.hiddenRoots || [])
    const activeRoots = settings.roots.filter((root) => !hidden.has(root))

    if (!refresh) {
      // Reuse the whole answer when every root cache is still warm.
      const warm = activeRoots.map((root) => {
        const hit = dirCache.get(cacheKey(resolve(root), settings.depth, settings.extensions))
        return hit !== undefined && Date.now() - hit.at < CACHE_TTL_MS ? hit : undefined
      })
      if (activeRoots.length > 0 && warm.every((entry) => entry !== undefined)) {
        const tracks = await withStats(uniqueTracks(warm.flatMap((entry) => entry.tracks)))
        const warnings = warm.flatMap((entry) => entry.warnings)
        return {
          tracks,
          roots: settings.roots.map((root) => resolve(root)),
          warnings,
          truncated: warm.some((entry) => entry.truncated),
          empty: settings.roots.length === 0,
          cached: true,
          scannedAt: startedAt,
        }
      }
    }

    const perRoot = []
    const warnings = []
    for (const root of activeRoots) {
```

</details>

**依据 6 · 作者声明**：[README.md:30-40](https://github.com/Aliboder/dsh-music-panel/blob/d731f25e4a4d6091b8e7820b0c7cefbbe75afbed/README.md#L30-L40)

作者的混合队列和 Folia 归属说明。

<details>
<summary>查看原文（11行）</summary>

```text

大多数音乐插件只做到“能播”。dsh-music-panel 想做的是一台**真正属于 DSH 的播放器**：本地曲库、在线平台、歌词舞台、缓存和播放统计共享同一套界面与队列，不用在应用之间来回切换。

- **一个队列，所有来源**：硬盘、网易云、QQ、酷狗、波点、汽水、Navidrome 的歌可以排在一起，切来源不会清空正在播放的队列。
- **像播放器，不像文件列表**：专辑网格、可拖拽队列、断点续播、播放统计、深浅色宿主主题、键盘快捷键。
- **歌词不只是滚动**：16 种可选的 Folia 歌词舞台，逐字时间线、翻译 / 罗马音、封面取色主题和动态背景；默认「流光」。
- **在线歌单像本地一样顺**：扫码登录后浏览云端歌单、喜欢、最近播放、推荐和云盘；歌单缓存、预取、后台刷新都在。
- **曲库能自己维护**：在线匹配标签和封面、校准歌词、检测重复、删除进回收站，不需要打开第三方工具。
- **数据留在本机**：Cookie、缓存和播放记录由 Host 保存在本地，浏览器端不直连外部域名。

> 歌词舞台、背景、歌词解析与部分在线架构大量参考并移植自 **[Folia](https://github.com/chthollyphile/folia-major)**。完整归属见 [Credits](#credits)。
```

</details>

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 曲目被匹配后，哪些情况仍可能听不到？

**研究主题**：功能与机制、工程质量与复用、缺陷与关键质疑

#### 完整回答

模型工具结果对应命令进入控制队列，仍需要实际客户端和可选的浏览器播放领导者取出。网页后台、浏览器自动播放和音频设备各会影响响声。在线订阅响应可能有质量、回源或格式问题；Host 取流先检查缓存，部分失败回退已有缓存。取流辅助会从容器字节判断音频格式，避免直接信任不准确的响应标签，但浏览器和音效器组合是否能正确解码或切换码率还待验收。用户应核对当前曲目来源、可见转盘或时钟与听感。播放端暂停或卸载与缓存留存也是不同结果。

#### 证据与依据

**依据 1 · 源码核查**：[src/client/app/plugin.js:153-199](https://github.com/Aliboder/dsh-music-panel/blob/d731f25e4a4d6091b8e7820b0c7cefbbe75afbed/src/client/app/plugin.js#L153-L199)

生命周期、控制和浏览器锁前提。

<details>
<summary>查看原文（47行）</summary>

```text
  ctx.effect(function () {
    return function () {
      player.suspend()
    }
  })
  // `music_control` is drained here, not by the panel: folding the panel (or never opening it)
  // must not stop the model from controlling playback.
  ctx.effect(function () {
    return startControlDrainer()
  })

  // 探索页的最近播放/再听一次：跟着插件生命周期记录，和面板是否打开无关。
  ctx.effect(function () {
    return startRecentPlaysRecorder()
  })

  ctx.effect(function () {
    function onVisibility() {
      if (document.visibilityState === 'hidden') player.flushOnHide()
    }
    function onUnload() {
      player.flushOnHide()
    }
    document.addEventListener('visibilitychange', onVisibility)
    window.addEventListener('beforeunload', onUnload)
    return function () {
      document.removeEventListener('visibilitychange', onVisibility)
      window.removeEventListener('beforeunload', onUnload)
    }
  })

  ctx.effect(function () {
    try {
      if (
        typeof navigator === 'undefined' ||
        navigator.locks === undefined ||
        typeof navigator.locks.request !== 'function'
      ) {
        return
      }
      if (window.__dshMusicLeaderBound === true) return
      window.__dshMusicLeaderBound = true
      var LOCK = 'dsh-music-panel.player'
      function hold() {
        return new Promise(function () {})
      }
      function becomeLeader() {
```

</details>

**依据 2 · 源码核查**：[src/host/http/routes/online/streaming.js:35-111](https://github.com/Aliboder/dsh-music-panel/blob/d731f25e4a4d6091b8e7820b0c7cefbbe75afbed/src/host/http/routes/online/streaming.js#L35-L111)

在线取流及初段缓存分支。

<details>
<summary>查看原文（77行）</summary>

```text

export async function handleStreamingRoutes(ctx, req, res, route) {
  const { getHandle, REQUIRED_DEPS, lyricRecords, mediaCache, cacheWriter, streamCache, onlineFailureOf, resolveStreamInfo, serveCachedAudio, isOnlineSource, supportsQrLogin, localServiceStatus, restartLocalService, recentReports, allowPlaybackReport, loginStore, login, lyricMatchIo, ioOverride, fetchLyricSource, payloadHasWords, findMatchedLyric, settings, providerStore, accountStore, accountReads, kugouSessions, profileState, vipInfoState, vipState, invalidateProviderCaches } = ctx
  const { url, pathname, method, params } = route
    if (pathname === '/online/stream' && (method === 'GET' || method === 'HEAD')) {
      const provider = (params.get('provider') || '').trim()
      const id = (params.get('id') || '').trim()
      if (!isOnlineSource(provider) || id === '') {
        return err(res, 400, 'BAD_REQUEST', '缺少 provider / id')
      }
      // The platform decides whether this account gets a full stream, a preview
      // clip, or no stream. A VIP label on the row is metadata, not a gate: a
      // non-VIP account may still play the track or receive a free preview.
      // The client sends the default quality it shows in the panel; older URLs
      // without the parameter keep using the host's saved value.
      const config = await settings.read()
      const requestedQuality = (params.get('quality') || '').trim()
      const quality = ['standard', 'high', 'lossless', 'hires'].includes(requestedQuality)
        ? requestedQuality
        : config.onlineQuality || 'standard'
      const legacyStreamRequest = params.get('legacy') === '1'
      try {
        // 1) A copy written after a full play (Folia's rule) plays before the platform is
        // asked, as long as it was fetched at the quality the option now asks for.
        // 命中缓存就已经答过这个请求：必须回 true（回 undefined 等于「没处理」，
        // 上层会继续匹配到 404 兜底，再写一次响应）。
        if (await serveCachedAudio(req, res, provider, id, { quality })) return true

        // 2) Miss: resolve the CDN URL and stream it through. Nothing is written here: a
        // song is cached only after /online/played says it was heard to its end.

        let cookie = providerStore === undefined ? '' : await providerStore.cookie(provider)
        let session = providerStore === undefined ? {} : await providerStore.session(provider)
        // 酷狗的设备身份归移植源的桥（dfid/mid 都在它的会话里），这里不再补 session。
        // Provider lookups occasionally fail on a transient network hiccup:
        // retry once before surfacing the error.
        let stream = null
        // CDN 地址缓存：过期与空地址的判断都在 streamCache 里。
        if (!legacyStreamRequest) stream = streamCache.get(provider, id, quality)
        if (stream === null) {
          if (legacyStreamRequest) {
            stream = await resolveLegacyStream(provider, id)
          } else {
            for (let attempt = 0; attempt < 2; attempt += 1) {
              try {
                stream = await omni.stream(provider, id, { cookie, session }, quality)
                break
              } catch (error) {
                if (attempt === 1) throw error
                await new Promise((resolveDelay) => setTimeout(resolveDelay, 400))
              }
            }
          }
          if (stream !== null && stream.url !== '') {
            streamCache.remember(provider, id, quality, stream)
          }
        }
        if (stream === null) stream = { url: '' }
        if (stream.url === '') {
          // No address: a copy of another quality is better than no song (Folia's
          // `playCopyOfAnyLevel`). Only then is the failure reported.
          // 命中缓存就已经答过这个请求：必须回 true，回 undefined 等于「没处理」。
          if (await serveCachedAudio(req, res, provider, id, { anyQuality: true })) return true
          // NetEase answers 404 for region-locked / delisted tracks. Keep the
          // real reason visible instead of blaming the user's login state.
          const message =
            provider === 'netease' && Number(stream.code) === 404
              ? '网易云版权限制：该曲目在当前地区暂不可播放'
              : '该曲目暂不可播（可能需要登录或 VIP）'
          return ok(res, 404, {
            ok: false,
            error: {
              code: 'NO_STREAM',
              message,
              case: (Number(stream.code) === 404 ? 'region-restricted' : 'no-audio'),
            },
          })
```

</details>

**依据 3 · 源码核查**：[src/host/http/routes/online/stream.js:17-47](https://github.com/Aliboder/dsh-music-panel/blob/d731f25e4a4d6091b8e7820b0c7cefbbe75afbed/src/host/http/routes/online/stream.js#L17-L47)

响应类型与音频嗅探。

<details>
<summary>查看原文（31行）</summary>

```text
/** A CDN often answers octet-stream; MSE and <audio> both need a real audio type. */
export function onlineAudioMime(upstreamType, streamUrl, quality) {
  const type = String(upstreamType || '').split(';')[0].trim().toLowerCase()
  if (type.startsWith('audio/')) return type
  let path = ''
  try { path = new URL(streamUrl).pathname.toLowerCase() } catch (error) {}
  if (path.endsWith('.flac')) return 'audio/flac'
  if (path.endsWith('.m4a') || path.endsWith('.mp4')) return 'audio/mp4'
  if (path.endsWith('.ogg') || path.endsWith('.opus')) return 'audio/ogg'
  if (path.endsWith('.wav')) return 'audio/wav'
  if (path.endsWith('.mp3')) return 'audio/mpeg'
  if (quality === 'lossless' || quality === 'hires') return 'audio/flac'
  return 'audio/mpeg'
}

/**
 * Issue #28: NetEase's CDN labels a real FLAC file as `audio/mpeg`. The browser trusts the
 * label, tries to demux MP3, and reports a decode failure. Sniff the container from the first
 * bytes instead of believing the header; return null when the bytes say nothing.
 */
export function sniffAudioMime(chunk) {
  if (chunk === null || chunk === undefined || chunk.length < 4) return null
  const tag = chunk.subarray(0, 4).toString('latin1')
  if (tag === 'fLaC') return 'audio/flac'
  if (tag === 'OggS') return 'audio/ogg'
  if (tag === 'RIFF') return 'audio/wav'
  if (tag === 'ID3') return 'audio/mpeg'
  if (chunk.length >= 8 && chunk.subarray(4, 8).toString('latin1') === 'ftyp') return 'audio/mp4'
  // MPEG audio frame sync: 11 set bits at the start of an MP3 frame.
  if (chunk[0] === 0xff && (chunk[1] & 0xe0) === 0xe0) return 'audio/mpeg'
  return null
```

</details>

**依据 4 · 作者声明**：[README.md:99-104](https://github.com/Aliboder/dsh-music-panel/blob/d731f25e4a4d6091b8e7820b0c7cefbbe75afbed/README.md#L99-L104)

作者说明在线失效以及 HiFi 边界。

```text
## 隐私与边界

- Cookie、token、缓存和播放记录保存在 ~/.dsh/music/；在线请求由 Host 代理。
- 原生 HiFi 的 mpv 运行时下载到 ~/.dsh/music/hifi-runtime/，播放时由 Host 启动独立的 mpv 进程；在线音频仍由 Host / Web Audio 处理。
- Navidrome 默认只保存盐化 token；勾选「保存密码，启用完整曲库」会把密码额外写入本机，请只在可信设备上使用。
- 在线平台使用非官方接口，可能失效、限流或改版；失败会在界面提示，不影响本地播放。
```

#### 缺口

- 未运行浏览器解码、远程源或在音频设备上试听。
  **影响**：不能将路由、曲目或命令成功当出声成功。
  **进一步探讨**：只用已有文件，验证选曲、暂停、后台及实际声音。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 账号、mpv 与数据清理分别需要什么条件？

**研究主题**：依赖、兼容与流程、工程质量与复用、缺陷与关键质疑

#### 完整回答

基础本地库需要 DSH Host、浏览器和明确的扫描目录；工具或 systemPrompt 服务不存在时，作者选用可选服务访问，至少不要求模型控制路径。在线源按不同服务取得凭据，Host 有登录与账户状态及缓存；自建源另外配置服务器。作者说明原生 HiFi 需可用 mpv 和对应平台设备，本地源及 Navidrome 可用，其他在线音频继续走 Web Audio。标准播放器和独占设备在停止时应分别验收。

存储在本机不排除在线请求或可选账号流量。曲库、诊断、缓存和账号文件是不同资料，重置运行状态和卸载也不等于清除全部缓存目录。附带日志最好在可见部署范围内验证。代码生命周期负责释放 Host 适配器，Web 释放播放器与监听，但没有运行证据证明每个进程及时退出。

#### 证据与依据

**依据 1 · 源码核查**：[index.js:54-101](https://github.com/Aliboder/dsh-music-panel/blob/d731f25e4a4d6091b8e7820b0c7cefbbe75afbed/index.js#L54-L101)

诊断、账号、缓存、用户目录。

<details>
<summary>查看原文（48行）</summary>

```text
  // 诊断日志：`<数据目录>/logs/music/<日期>.jsonl`，7 天自动清。先按「开」建起来，
  // 读到设置里的开关再决定要不要接着写——启动期那几行往往就是问题本身。
  const diag = createDiagnosticsLog({ dir: settings.dir })
  const diagnostics = createDiagnosticsReader({ root: settings.dir })
  // 交出去过的歌的侧车（QQ 的 songmid 等）：取流时按 id 找回，重启后仍在。
  initSongRegistry(settings.dir)
  // 所有音源调用都经由 omni.dispatch：埋点放那儿，一个方法都不用单独补日志。
  setOmniDiagnostics(diag.child('Music:Source'))
  // 歌词匹配是「为什么没歌词」的唯一结论点，成败各记一行。
  setLyricsDiagnostics(diag.child('Music:Lyrics'))
  const stats = createStats({ dir: settings.dir })
  const lyricState = createLyricState({ dir: settings.dir })
  const playback = createPlayback({ dir: settings.dir })
  const favorites = createFavorites({ dir: settings.dir })
  const library = createLibrary({ getSettings: settings.read, stats })
  const playlists = createPlaylists({ dir: settings.dir })
  const providerStore = createProviderStore({ dir: settings.dir })
  const accountStore = createAccountStore({ dir: settings.dir })
  const accountReads = createAccountReads({
    accountStore,
    providerStore,
    omni,
    // 登录过期（账号离开）这一层的结论也进诊断日志：用户报「账号明明还在」时能查到。
    log: diag.child('Music:Account'),
  })
  // Folia's media cache: written after a full play, with its own layout and one-time migration.
  const mediaCache = createMediaCache({ dir: join(settings.dir, 'cache') })
  void mediaCache.ensure()
  /** '' in settings means the plugin's own data directory. */
  function cacheDirFor(config) {
    return config !== null && typeof config === 'object' && typeof config.cacheDir === 'string' && config.cacheDir !== ''
      ? config.cacheDir
      : join(settings.dir, 'cache')
  }
  let libraryRevision = 0
  const watcher = createLibraryWatcher({
    getConfig: settings.read,
    async onChange() {
      await library.scan({ refresh: true })
      libraryRevision += 1
    },
  })
  // The cache directory lives in settings.json; read it once at startup, then switch.
  void settings.read().then((config) => {
    mediaCache.setDir(cacheDirFor(config))
    diag.setEnabled(config.diagnostics !== false)
    return watcher.sync()
  }).catch(() => {})
```

</details>

**依据 2 · 源码核查**：[index.js:196-218](https://github.com/Aliboder/dsh-music-panel/blob/d731f25e4a4d6091b8e7820b0c7cefbbe75afbed/index.js#L196-L218)

Host 清理、路由及可选工具服务。

<details>
<summary>查看原文（23行）</summary>

```text
  // Sources stay registered for the plugin lifetime; only the cleanup is deferred.
  ctx.effect(() => () => {
    // 移植源的后端（网易云工作线程、QQ 内嵌服务）不能活过插件。
    void disposeNeteaseFolia().catch(() => {})
    void disposeQqFolia().catch(() => {})
    resetSources()
  }, 'music: sources')

  ctx.effect(() => {
    const dispose = ctx.webServer.register({
      kind: 'prefix',
      path: '/music',
      handler: handle,
    })
    return () => {
      if (typeof dispose === 'function') dispose()
    }
  })

  // Model-facing control: queue an action the open player panel applies.
  // Tools / systemPrompt are optional services: read them defensively so the
  // plugin still loads where they are unavailable.
  const tools = typeof ctx.get === 'function' ? ctx.get('tools') : undefined
```

</details>

**依据 3 · 源码核查**：[src/client/app/plugin.js:169-181](https://github.com/Aliboder/dsh-music-panel/blob/d731f25e4a4d6091b8e7820b0c7cefbbe75afbed/src/client/app/plugin.js#L169-L181)

网页监听卸载。

<details>
<summary>查看原文（13行）</summary>

```text
  ctx.effect(function () {
    function onVisibility() {
      if (document.visibilityState === 'hidden') player.flushOnHide()
    }
    function onUnload() {
      player.flushOnHide()
    }
    document.addEventListener('visibilitychange', onVisibility)
    window.addEventListener('beforeunload', onUnload)
    return function () {
      document.removeEventListener('visibilitychange', onVisibility)
      window.removeEventListener('beforeunload', onUnload)
    }
```

</details>

**依据 4 · 作者声明**：[README.md:80-86](https://github.com/Aliboder/dsh-music-panel/blob/d731f25e4a4d6091b8e7820b0c7cefbbe75afbed/README.md#L80-L86)

作者给出来源与设备前提。

```text
**本地音乐**：左侧栏打开音乐 → 设置 → 音乐库 → 添加文件夹 → 扫描 → 双击播放。

**在线音乐**：顶栏切到网易云 / QQ / 酷狗 / 波点 / 汽水 → 设置 → 在线 → 扫码登录。未登录也可以播放平台免费曲目。

**Navidrome**：设置 → 在线 → Navidrome → 填写服务器地址与账号 → 连接。

**原生 HiFi（可选）**：设置 → 播放控制 → 原生 HiFi（mpv）→ 启用并确认 mpv 运行时可用；选择真实声卡 / USB DAC 后播放本地或 Navidrome 歌曲。独占模式会绕过系统混音器，期间其他程序可能没有声音；DSD 保持「DSD 转 PCM」最稳，DAC 支持时再试 DoP。  
```

**依据 5 · 作者声明**：[README.md:99-104](https://github.com/Aliboder/dsh-music-panel/blob/d731f25e4a4d6091b8e7820b0c7cefbbe75afbed/README.md#L99-L104)

作者描述本机存储、上游和 HiFi。

```text
## 隐私与边界

- Cookie、token、缓存和播放记录保存在 ~/.dsh/music/；在线请求由 Host 代理。
- 原生 HiFi 的 mpv 运行时下载到 ~/.dsh/music/hifi-runtime/，播放时由 Host 启动独立的 mpv 进程；在线音频仍由 Host / Web Audio 处理。
- Navidrome 默认只保存盐化 token；勾选「保存密码，启用完整曲库」会把密码额外写入本机，请只在可信设备上使用。
- 在线平台使用非官方接口，可能失效、限流或改版；失败会在界面提示，不影响本地播放。
```

#### 缺口

- 没有在实际客户端验证设备释放和数据清除。
  **影响**：不能把本机存储说明当所有数据不出设备。
  **进一步探讨**：从本地曲库且不登录开始，比较状态、磁盘及退出。

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 怎样验证比已有播放器少操作，并避免耗时转到排错？

**研究主题**：效果与总成本、采用判断、新假设与验证

#### 完整回答

可先试很小的本地曲库。首次配置扫描范围和输出，在线源可能另有订阅、登录与带宽费用，多个缓存与播放统计增加磁盘和人工复核。普通本地播放不需要模型；用模型控制另计模型请求。异常时先恢复普通本地输出，必要时退出插件继续用已有播放器。

同一可分发的本地播放列表分别用原播放器和 DSH，记录从工作中切换曲目所需动作、首次发声、切歌和停止；第二阶段才加入一个合法自建源。若多源引入出声失败或切歌耗时，或没有减少实际操作，退回原播放器。随包回归文件体现可测试的队列和取流分支，实际运行未做。

#### 证据与依据

**依据 1 · 作者声明**：[README.md:30-53](https://github.com/Aliboder/dsh-music-panel/blob/d731f25e4a4d6091b8e7820b0c7cefbbe75afbed/README.md#L30-L53)

作者列功能与来源。

<details>
<summary>查看原文（24行）</summary>

```text

大多数音乐插件只做到“能播”。dsh-music-panel 想做的是一台**真正属于 DSH 的播放器**：本地曲库、在线平台、歌词舞台、缓存和播放统计共享同一套界面与队列，不用在应用之间来回切换。

- **一个队列，所有来源**：硬盘、网易云、QQ、酷狗、波点、汽水、Navidrome 的歌可以排在一起，切来源不会清空正在播放的队列。
- **像播放器，不像文件列表**：专辑网格、可拖拽队列、断点续播、播放统计、深浅色宿主主题、键盘快捷键。
- **歌词不只是滚动**：16 种可选的 Folia 歌词舞台，逐字时间线、翻译 / 罗马音、封面取色主题和动态背景；默认「流光」。
- **在线歌单像本地一样顺**：扫码登录后浏览云端歌单、喜欢、最近播放、推荐和云盘；歌单缓存、预取、后台刷新都在。
- **曲库能自己维护**：在线匹配标签和封面、校准歌词、检测重复、删除进回收站，不需要打开第三方工具。
- **数据留在本机**：Cookie、缓存和播放记录由 Host 保存在本地，浏览器端不直连外部域名。

> 歌词舞台、背景、歌词解析与部分在线架构大量参考并移植自 **[Folia](https://github.com/chthollyphile/folia-major)**。完整归属见 [Credits](#credits)。

## 功能

| 模块 | 你能做什么 |
| :--- | :--- |
| **本地音乐** | 多目录扫描、歌曲 / 专辑 / 歌手 / 文件夹 / 喜欢 / 统计、续播、回收站、右键查看详细信息。 |
| **在线音乐** | 网易云、QQ、酷狗、波点、汽水；扫码登录、云端歌单、推荐页（电台卡片）与探索页（平台推荐流）、云盘、VIP 识别。 |
| **Navidrome** | 连接自建 Navidrome / Subsonic，搜索、播放、歌词、封面、收藏与歌单。 |
| **原生 HiFi** | Windows / macOS 可选 mpv 输出：本地曲库与 Navidrome 支持 WASAPI / Core Audio 独占、设备选择、DSD 转 PCM / DoP 与软件音量；在线仍走 Web Audio。 |
| **歌词** | LRC / KRC / QRC / YRC / TTML / VTT、逐字高亮、翻译、罗马音、偏移与字号。 |
| **Folia 舞台** | 17 种歌词样式、封面取色、动态背景、逐字时钟，支持随机轮换。 |
| **播放体验** | 10 段均衡器、AutoEQ、EBU R128 音量均衡、智能过渡、音频焦点避让；侧栏、队列与播放页均可调音量，音量条支持滚轮 5% 微调。 |
| **整理** | 在线补全标签、替换封面、匹配歌词、重复检测、批量收藏 / 歌单。 |
```

</details>

**依据 2 · 作者声明**：[README.md:80-86](https://github.com/Aliboder/dsh-music-panel/blob/d731f25e4a4d6091b8e7820b0c7cefbbe75afbed/README.md#L80-L86)

实际配置前提的作者描述。

```text
**本地音乐**：左侧栏打开音乐 → 设置 → 音乐库 → 添加文件夹 → 扫描 → 双击播放。

**在线音乐**：顶栏切到网易云 / QQ / 酷狗 / 波点 / 汽水 → 设置 → 在线 → 扫码登录。未登录也可以播放平台免费曲目。

**Navidrome**：设置 → 在线 → Navidrome → 填写服务器地址与账号 → 连接。

**原生 HiFi（可选）**：设置 → 播放控制 → 原生 HiFi（mpv）→ 启用并确认 mpv 运行时可用；选择真实声卡 / USB DAC 后播放本地或 Navidrome 歌曲。独占模式会绕过系统混音器，期间其他程序可能没有声音；DSD 保持「DSD 转 PCM」最稳，DAC 支持时再试 DoP。  
```

**依据 3 · 源码核查**：[index.js:215-243](https://github.com/Aliboder/dsh-music-panel/blob/d731f25e4a4d6091b8e7820b0c7cefbbe75afbed/index.js#L215-L243)

模型工具的操作范围。

<details>
<summary>查看原文（29行）</summary>

```text
  // Model-facing control: queue an action the open player panel applies.
  // Tools / systemPrompt are optional services: read them defensively so the
  // plugin still loads where they are unavailable.
  const tools = typeof ctx.get === 'function' ? ctx.get('tools') : undefined
  if (tools !== undefined && tools !== null && typeof tools.register === 'function') {
    ctx.effect(() => {
      const dispose = tools.register(
        {
          name: 'music_control',
          description:
            'Control the music player: play a song by title/artist (local library or an online provider), pause, next, previous. Actions are queued and applied by the player within about two seconds; the music panel does not need to be open.',
          parameters: {
            type: 'object',
            properties: {
              action: {
                type: 'string',
                enum: ['play', 'pause', 'next', 'previous'],
                description: 'play starts a song, pause stops playback, next/previous switch tracks.',
              },
              query: {
                type: 'string',
                description: 'Song title or artist to look for when action is "play".',
              },
              source: {
                type: 'string',
                enum: ['local', 'netease', 'qq', 'kugouLite', 'bodian', 'qishui', 'navidrome'],
                description:
                  'Where to play from: local library (default), the online providers NetEase / QQ Music / KuGou / Bodian / Qishui (free tracks work without signing in), or navidrome for a self-hosted Navidrome/Subsonic library (configure it in Settings → Online first).',
              },
```

</details>

**依据 4 · 源码核查**：[src/client/app/plugin.js:147-166](https://github.com/Aliboder/dsh-music-panel/blob/d731f25e4a4d6091b8e7820b0c7cefbbe75afbed/src/client/app/plugin.js#L147-L166)

客户端生命周期持久消费。

<details>
<summary>查看原文（20行）</summary>

```text
  // Folia keeps its sleep timer at the app root; so does the plugin. Folding the panel
  // must not stop a countdown that was already armed.
  ctx.effect(function () {
    return startSleepTimer()
  })

  ctx.effect(function () {
    return function () {
      player.suspend()
    }
  })
  // `music_control` is drained here, not by the panel: folding the panel (or never opening it)
  // must not stop the model from controlling playback.
  ctx.effect(function () {
    return startControlDrainer()
  })

  // 探索页的最近播放/再听一次：跟着插件生命周期记录，和面板是否打开无关。
  ctx.effect(function () {
    return startRecentPlaysRecorder()
```

</details>

#### 缺口

- 没有同曲目耗时、资源和音响结果。
  **影响**：没有量化真实省时或音质。
  **进一步探讨**：用本地合成音频对照两种流程。

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)
