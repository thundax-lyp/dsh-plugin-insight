# 理音 Liyin Studio

[返回分类](../../views/categories/CONTENT-CREATION.md) · [返回首页](../../../README.md)

源码版本：[e03447d](https://github.com/lizzkkafei/my-projects/tree/e03447dd93892aefdf31b60f4025525ebeac129c/zhizhen-liyin)

<!-- BEGIN META -->
[![GitHub ★ 2](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=2&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/lizzkkafei/my-projects) [![npm 30d 443](https://img.shields.io/static/v1?label=npm+30d&message=443&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/zhizhen-liyin) [![最新发布 2026-11-21](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-21&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/zhizhen-liyin)
<!-- END META -->

> **功能**：从 DeepSeek Harness 会话打开音乐工作台，编辑音频和 MIDI、混音及导出，并有可选生成服务。

> **亮点**：将会话入口接在浏览器编排、试听和离线渲染上 见 [Q01](#research-q01) 与 [Q02](#research-q02)。

> **主要限制**：本地保存失败能静默，外部生成会发送歌词与提示，必须把本地试用和外部请求分开 见 [Q02](#research-q02) 与 [Q03](#research-q03)。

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
  - [Q01 · 什么音乐任务适合会话进入工作台？](#detail-section-11)
  - [Q02 · 本地项目与离线渲染怎样接力？](#detail-section-12)
  - [Q03 · 外部生成何时进入，怎样退出？](#detail-section-13)
  - [Q04 · 用存储读回证明保存是否减少误判？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：需要从 DSH 侧边快速试写一段公开 MIDI 或混音样件的创作者，可使用此独立工作台 见 [Q01](#research-q01)。

基线是独立 DAW 或独立网页工程，不依赖 DSH。只交流音乐思路也不需要启动工作台。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 会话内入口 | 在 DSH 打开工作台并返回 | 依赖宿主客户端服务 |
| 本地媒体工作台 | 打开多轨工作台并本地编辑音频或 MIDI | 浏览器能力和具体素材决定输出 |
| 独立导出 | 离线渲染并检查实际音频文件 | 以最终文件回放作为验收 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| DSH Web 及对应插槽 | 是 | 打开应用覆盖层 | 无法用作宿主内编辑 |
| 适配 Web Audio 的浏览器、本地存储与足够内存 | 按任务 | 编辑、解码或导出 | 无法完成时返回外部编辑器 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 开样件 | 进入隔离 profile 并准备短公开素材 | 实时检查媒体可读 |
| 编辑与导出 | 手工做一次修改，导出独立文件 | 在外部播放器核对 |
| 退出 | 保留原始素材及导出 | 界面状态和输出文件分开核对 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次使用 | 兼容媒体和浏览器 | 准备短样、核对导出能力 | 配置时间未知 |
| 持续使用 | 浏览器资源与输出存储 | 人工听看、对照改动 | 性能尚未测量 |
| 失败恢复 | 保留副本和已导出文件 | 回外部编辑器核对 | 实际恢复耗时未知 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 会话入口 | 实际客户端挂载 | 宿主兼容 |
| 本地编辑 | 打开多轨工作台并本地编辑音频或 MIDI | 媒体质量和性能 |
| 独立交付 | 离线渲染并检查实际音频文件 | 闭环文件在目标播放器的结果 |

> **思考**：本地保存失败能静默，外部生成会发送歌词与提示，必须把本地试用和外部请求分开 见 [Q02](#research-q02) 与 [Q03](#research-q03)。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：将会话入口接在浏览器编排、试听和离线渲染上 见 [Q01](#research-q01) 与 [Q02](#research-q02)。

宿主负责入口，具体媒体状态和输出取决于浏览器路径。见 [Q02](#research-q02) 与 [Q03](#research-q03)。

<a id="detail-section-5"></a>

### 1.4 主要限制

本地保存失败能静默，外部生成会发送歌词与提示，必须把本地试用和外部请求分开 见 [Q02](#research-q02) 与 [Q03](#research-q03)。

<a id="detail-section-6"></a>

### 1.5 使用建议

仅在隔离 profile 使用可重新取得的公开短样，首次应实际导出后从独立播放器验证。无法正确保存或播放时保留原件并回外部编辑器。见 [Q03](#research-q03)。 不启用 ACE-Step 或其他外部生成服务。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

确认实际 DSH 挂载及部分本地编辑和导出工件路径；本轮未在宿主执行媒体操作。

- 已检查：作者 README、包清单、源码路径 zhizhen-liyin/package.json、zhizhen-liyin/README.md、zhizhen-liyin/client.js、zhizhen-liyin/web/app.js、zhizhen-liyin/web/engine.js、zhizhen-liyin/index.js、zhizhen-liyin/web/ai.js 及固定范围 inventory；组件：zhizhen-liyin。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：仅核对固定子包、代表性素材编辑与导出、各自重要依赖。没有实际运行或覆盖所有高级工具。
- 下一步：用一段公开短样在隔离 DSH 对照独立工具，检查导出是否可听看以及失败退出后是否仍可复现。

**分析版本**

- **仓库**：[lizzkkafei/my-projects](https://github.com/lizzkkafei/my-projects)
- **版本号**：1.0.1（[固定提交 e03447d](https://github.com/lizzkkafei/my-projects/tree/e03447dd93892aefdf31b60f4025525ebeac129c)）
- **版本日期**：2026-11-22（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

可以为保存状态添加真正存储读回与媒体完整性检查，比较丢工程误认 见 [Q04](#research-q04)。

用一段公开短样在隔离 DSH 对照独立工具，检查导出是否可听看以及失败退出后是否仍可复现。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .js | source | 8 | 5903 | 5192 | 383 | — |
| .md | source | 5 | 578 | — | — | 5738 |
| .mjs | source | 5 | 429 | 343 | 54 | — |

</details>

**活跃度**

[![Issue 未关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/lizzkkafei/my-projects/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=0&color=737b86&logo=github)](https://github.com/lizzkkafei/my-projects/issues?q=is%3Aissue+created%3A2026-11-04T03%3A19%3A25.364Z..2026-12-04T03%3A19%3A25.364Z) [![近30天关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/lizzkkafei/my-projects/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-04T03%3A19%3A25.364Z..2026-12-04T03%3A19%3A25.364Z)



统计日期：2026-12-04。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：固定音乐工作台的本地项目、音频导出和外部生成分别由谁负责？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 什么音乐任务适合会话进入工作台？

**研究主题**：场景与需求、贡献与相对优势

#### 完整回答

有较短编排或试听任务的创作者，可把会话中讨论的几个音符编排成短样并返回对话。已有独立 DAW 能做同样事，增加的是快速进入与 Web 音频。合格结果须能听见选择的段落，并将真实文件交给外部播放器检查。示例工程与实录素材边界应分开，单独会话打开不是独立保存说明。

#### 证据与依据

**依据 1 · 源码核查**：[zhizhen-liyin/README.md:3-9](https://github.com/lizzkkafei/my-projects/blob/e03447dd93892aefdf31b60f4025525ebeac129c/zhizhen-liyin/README.md#L3-L9)

作者列入口、示例与音乐任务。

```text
从 DSH 会话进入的 AI 音乐创作工作台。写词、编曲、录音、混音、导出母带，都在同一个窗口里完成。

![工作台](docs/preview.svg)

- **入口**：任意会话输入框左侧的「理音」按钮，或按 **⌥M**（⌥L 亦可）。**Esc** 收起回到对话。
- **风格**：Logic Pro 式深色界面，中文优先。
- **自带示例**：打开即是《镜湖》工程——72 BPM / A 小调 / 68 小节，含歌词、和弦、旋律 MIDI 与 4 条 AI 生成音频，开箱即可试听、编辑、导出。
```

**依据 2 · 源码核查**：[zhizhen-liyin/client.js:157-182](https://github.com/lizzkkafei/my-projects/blob/e03447dd93892aefdf31b60f4025525ebeac129c/zhizhen-liyin/client.js#L157-L182)

真实会话槽及覆盖层。

<details>
<summary>查看原文（26行）</summary>

```text
  }, 'liyin: dictionaries');

  ctx.effect(installStyles, 'liyin: styles');

  ctx.slots.inject('conversation.input.left', () =>
    ctx.slots.register(
      {
        name: 'conversation.input.left',
        id: 'zhizhen-liyin',
        order: 18,
        locale: LOCALE_NS,
      },
      EntryButton,
    ),
  );

  ctx.slots.inject('shell.overlay', () =>
    ctx.slots.register(
      {
        name: 'shell.overlay',
        id: 'zhizhen-liyin',
        order: 78,
        locale: LOCALE_NS,
      },
      Overlay,
    ),
```

</details>

#### 缺口

- 未测用户退出和返回频次
  **影响**：不能证明流程效率
  **进一步探讨**：与独立 DAW 对比单小节的操作和外部回放

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 本地项目与离线渲染怎样接力？

**研究主题**：功能与机制、工程质量与复用

#### 完整回答

浏览器打开后从本地存储读工程，工程不合法则重建默认样例。保存把工程对象序列化，但异常会被吞掉并继续更新时间和已保存提示，因此不能把提示当成确认回读。离线渲染从项目的速度和区间创建 Web Audio 图，按轨的静音、独奏、音量和自动化处理。渲染音频轨若对应解码缓冲不存在会略过，提示有结果仍要人工试听关键轨道。

#### 证据与依据

**依据 1 · 源码核查**：[zhizhen-liyin/web/app.js:116-127](https://github.com/lizzkkafei/my-projects/blob/e03447dd93892aefdf31b60f4025525ebeac129c/zhizhen-liyin/web/app.js#L116-L127)

保存工程与默认工程的分支。

<details>
<summary>查看原文（12行）</summary>

```text
  function loadProject() {
    let saved = null;
    try { saved = JSON.parse(localStorage.getItem(SAVE_KEY) || "null"); } catch (e) { saved = null; }
    if (saved && saved.tracks && saved.meta) {
      if (!saved.media) saved.media = window.LIYIN.media;
      if (!saved.drumPattern) saved.drumPattern = window.LIYIN.drumPattern;
      if (!saved.ai) saved.ai = { style: "folk", prompt: "", fit: 72, creative: 45, density: 40, vocal: "male" };
      if (!saved.chords) saved.chords = window.LIYIN.chords.slice();
      App.project = saved;
    } else {
      App.project = buildDefaultProject();
    }
```

</details>

**依据 2 · 源码核查**：[zhizhen-liyin/web/app.js:163-183](https://github.com/lizzkkafei/my-projects/blob/e03447dd93892aefdf31b60f4025525ebeac129c/zhizhen-liyin/web/app.js#L163-L183)

写本地存储失败不阻断 UI 的保存提示。

<details>
<summary>查看原文（21行）</summary>

```text
  let saveTimer = null;
  function autosave() {
    clearTimeout(saveTimer);
    saveTimer = setTimeout(() => {
      App.project.updatedAt = Date.now();
      try {
        localStorage.setItem(SAVE_KEY, JSON.stringify(App.project));
      } catch (e) {}
      App.lastSave = Date.now();
      updateSaveState(false);
      $("#info-saved").textContent = new Date(App.lastSave).toLocaleTimeString("zh-CN", { hour: "2-digit", minute: "2-digit" });
    }, 500);
  }

  function saveNow() {
    clearTimeout(saveTimer);
    App.project.updatedAt = Date.now();
    try { localStorage.setItem(SAVE_KEY, JSON.stringify(App.project)); } catch (e) {}
    App.lastSave = Date.now();
    updateSaveState(false);
    toast("工程已保存");
```

</details>

**依据 3 · 源码核查**：[zhizhen-liyin/web/engine.js:714-751](https://github.com/lizzkkafei/my-projects/blob/e03447dd93892aefdf31b60f4025525ebeac129c/zhizhen-liyin/web/engine.js#L714-L751)

创建离线上下文和混音图。

<details>
<summary>查看原文（38行）</summary>

```text
  async function renderOffline(project, fromBar, toBar) {
    const sr = state.ctx ? state.ctx.sampleRate : 48000;
    const bpm = project.meta.bpm;
    const spb = 60 / bpm;
    const startBeat = (fromBar - 1) * 4;
    const endBeat = toBar * 4;
    const durSec = (endBeat - startBeat) * spb + 2;
    const OFFL = window.OfflineAudioContext || window.webkitOfflineAudioContext;
    const off = new OFFL(2, Math.ceil(durSec * sr), sr);
    // 重放所用节点
    const master = off.createGain(); master.gain.value = 0.9;
    const comp = off.createDynamicsCompressor();
    comp.threshold.value = -14; comp.knee.value = 12; comp.ratio.value = 3.5;
    comp.attack.value = 0.004; comp.release.value = 0.18;
    master.connect(comp); comp.connect(off.destination);
    const conv = off.createConvolver(); conv.buffer = makeImpulse(2.6, 2.2);
    const rev = off.createGain(); rev.gain.value = 0.55; conv.connect(rev); rev.connect(master);
    const delay = off.createDelay(1.2); delay.delayTime.value = 0.36;
    const fb = off.createGain(); fb.gain.value = 0.32;
    delay.connect(fb); fb.connect(delay);
    const dlyOut = off.createGain(); dlyOut.gain.value = 0.5; delay.connect(dlyOut); dlyOut.connect(master);
    const noise = off.createBuffer(1, sr * 1.2, sr);
    { const dd = noise.getChannelData(0); for (let i = 0; i < dd.length; i++) dd[i] = Math.random() * 2 - 1; }
    const saved = { ctx: state.ctx, noise: state.noise, master: state.master, reverb: state.reverb, delay: state.delay };
    state.ctx = off; state.noise = noise; state.master = master; state.reverb = conv; state.delay = delay;

    const trackGains = {};
    project.tracks.forEach(track => {
      const g = off.createGain();
      const anySolo = project.tracks.some(t => t.solo);
      const muted = track.mute || (anySolo && !track.solo);
      g.gain.value = muted ? 0 : dbToLinear(track.volume);
      const pan = off.createStereoPanner ? off.createStereoPanner() : null;
      const revSend = off.createGain(); revSend.gain.value = (track.rev || 0) * 0.5;
      const dlySend = off.createGain(); dlySend.gain.value = (track.dly || 0) * 0.45;
      if (pan) { pan.pan.value = track.pan || 0; g.connect(pan); pan.connect(master); }
      else g.connect(master);
      g.connect(revSend); revSend.connect(conv);
```

</details>

**依据 4 · 源码核查**：[zhizhen-liyin/web/engine.js:793-815](https://github.com/lizzkkafei/my-projects/blob/e03447dd93892aefdf31b60f4025525ebeac129c/zhizhen-liyin/web/engine.js#L793-L815)

不同轨源进入离线混音，音频无缓冲会跳过。

<details>
<summary>查看原文（23行）</summary>

```text
    project.tracks.forEach(track => {
      (track.regions || []).forEach(region => {
        const baseBeat = (region.startBar - 1) * 4;
        if (track.type === "audio") {
          const buf = state.buffers[region.mediaId];
          if (!buf) return;
          const src = off.createBufferSource();
          src.buffer = buf;
          const when = (baseBeat - startBeat) * spb;
          src.connect(trackGains[track.id].gain);
          src.start(Math.max(0.001, when));
          return;
        }
        if (track.type === "drum") {
          const rows = region.pattern || project.drumPattern[project.meta.drumKit || "studio"];
          for (let b = 0; b < region.lengthBars; b++) {
            for (let r = 0; r < 4; r++) {
              for (let s = 0; s < 16; s++) {
                if (!rows[r][s]) continue;
                const beat = baseBeat + b * 4 + s * 0.25;
                if (beat < startBeat || beat >= endBeat) continue;
                const when = (beat - startBeat) * spb;
                drumHit(off, trackGains[track.id].gain, 36 + r, when, 84);
```

</details>

#### 缺口

- 未验证受限存储和缺轨音频
  **影响**：不足以确认所有工程可重开或母带带齐轨源
  **进一步探讨**：用可重做样件核对本地回读、导出轨信息和播放器结果

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 外部生成何时进入，怎样退出？

**研究主题**：缺陷与关键质疑、依赖、兼容与流程、效果与总成本、采用判断

#### 完整回答

固定宿主路由同时服务本地资源和可选 ACE-Step 代理。主动生成提交了风格提示、歌词、速度和时长，回执任务号后轮询，故本地不联网编辑的采用判断不能覆盖此链路。本轮先不启用外部推理，只用公开样例和本地可重新获取的素材，导出实际音频后另预听；若本地保存与回读不符、缺关键声轨或不能确认数据接收方，停用并回到独立编辑器。大项目运行、外部服务费用及等待时间没有独立测量。

#### 证据与依据

**依据 1 · 源码核查**：[zhizhen-liyin/index.js:144-171](https://github.com/lizzkkafei/my-projects/blob/e03447dd93892aefdf31b60f4025525ebeac129c/zhizhen-liyin/index.js#L144-L171)

宿主加载经连接校验的静态入口和代理分支。

<details>
<summary>查看原文（28行）</summary>

```text
export function apply(ctx) {
  const webServer = ctx.webServer
  if (!webServer || typeof webServer.register !== 'function') {
    ctx.logger?.warn('[zhizhen-liyin] ctx.webServer unavailable; skipping routes')
    return
  }
  webServer.register({
    kind: 'exact',
    path: PREFIX + '/health',
    handler: async (req, res) => {
      if (rejectUntrusted(ctx, req, res)) return
      json(res, 200, { ok: true, plugin: 'zhizhen-liyin', version: '1.0.1', webDir: WEB_DIR, ace: ACE_UPSTREAM })
    },
  })
  webServer.register({
    kind: 'prefix',
    path: PREFIX,
    handler: async (req, res) => {
      try {
        if (rejectUntrusted(ctx, req, res)) return
        const url = new URL(req.url || '/', 'http://dsh.internal')
        if (url.pathname.startsWith(PREFIX + '/ace/')) return await proxyAce(req, res)
        if (url.pathname === PREFIX || url.pathname === PREFIX + '/') {
          // 根路径重定向到 index.html，保证相对资源解析正确
          res.writeHead(302, { location: PREFIX + '/index.html', 'cache-control': 'no-store' })
          return res.end()
        }
        return await serveStatic(req, res)
```

</details>

**依据 2 · 源码核查**：[zhizhen-liyin/web/ai.js:403-447](https://github.com/lizzkkafei/my-projects/blob/e03447dd93892aefdf31b60f4025525ebeac129c/zhizhen-liyin/web/ai.js#L403-L447)

明确生成提交的字段与任务轮询。

<details>
<summary>查看原文（45行）</summary>

```text
  async function generateWithModel() {
    if (AI.busy) return;
    const App = window.App;
    const L = window.LiyinApp;
    AI.busy = true;
    setProgress(3);
    log("提交生成任务：ACE-Step 会先由语言模型生成音频语义码，再扩散成歌。", "");
    setAceState("warn", "生成中");
    const base = apiBase();
    const duration = Math.round(App.project.meta.bars * 4 * 60 / App.project.meta.bpm);
    const payload = {
      prompt: stylePrompt(),
      lyrics: App.project.lyrics,
      vocal_language: "zh",
      bpm: App.project.meta.bpm,
      key_scale: "A minor",
      time_signature: "4",
      audio_duration: duration,
      thinking: true,
      inference_steps: 8,
      batch_size: 1,
      model: "acestep-v15-turbo",
      use_cot_caption: false,
      audio_format: "wav"
    };
    try {
      const submit = await fetchJSON(base + "/release_task", {
        method: "POST",
        headers: { "Content-Type": "application/json" },
        body: JSON.stringify(payload)
      }, 30000);
      const taskId = submit.data && submit.data.task_id;
      if (!taskId) throw new Error("未返回 task_id");
      log("任务已排队：" + taskId.slice(0, 8) + "…（预计 3–5 分钟，期间可继续编辑）", "");
      setProgress(8);
      let done = null, tries = 0;
      while (tries < 240) {
        await new Promise(r => setTimeout(r, 6000));
        tries++;
        setProgress(Math.min(92, 8 + tries * 2.2));
        try {
          const q = await fetchJSON(base + "/query_result", {
            method: "POST", headers: { "Content-Type": "application/json" },
            body: JSON.stringify({ task_id_list: [taskId] })
          }, 20000);
```

</details>

**依据 3 · 源码核查**：[zhizhen-liyin/web/app.js:164-183](https://github.com/lizzkkafei/my-projects/blob/e03447dd93892aefdf31b60f4025525ebeac129c/zhizhen-liyin/web/app.js#L164-L183)

本地保存提示的限制。

<details>
<summary>查看原文（20行）</summary>

```text
  function autosave() {
    clearTimeout(saveTimer);
    saveTimer = setTimeout(() => {
      App.project.updatedAt = Date.now();
      try {
        localStorage.setItem(SAVE_KEY, JSON.stringify(App.project));
      } catch (e) {}
      App.lastSave = Date.now();
      updateSaveState(false);
      $("#info-saved").textContent = new Date(App.lastSave).toLocaleTimeString("zh-CN", { hour: "2-digit", minute: "2-digit" });
    }, 500);
  }

  function saveNow() {
    clearTimeout(saveTimer);
    App.project.updatedAt = Date.now();
    try { localStorage.setItem(SAVE_KEY, JSON.stringify(App.project)); } catch (e) {}
    App.lastSave = Date.now();
    updateSaveState(false);
    toast("工程已保存");
```

</details>

#### 缺口

- 没有网络服务、音色质量或长工程压力数据
  **影响**：不能推广至真实未公布素材或持续制作
  **进一步探讨**：用离线已发布样件试导出，对照独立工具及载入完整性

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 用存储读回证明保存是否减少误判？

**研究主题**：新假设与验证

#### 完整回答

可用工程摘要和当前媒体可用列表再次读回后显示提示；失败时明确要求另存可下载工程与音频。拿同一短音轨分别测试正常写入、无写入配额和一个解码缓冲缺失的样例，比较用户能否在关会话前识别。若读回验证增加很多编辑延迟、仍不能代表媒体完整性，应只保留可靠部分。

#### 证据与依据

**依据 1 · 源码核查**：[zhizhen-liyin/web/app.js:164-183](https://github.com/lizzkkafei/my-projects/blob/e03447dd93892aefdf31b60f4025525ebeac129c/zhizhen-liyin/web/app.js#L164-L183)

现在的保存提示不是读回确认。

<details>
<summary>查看原文（20行）</summary>

```text
  function autosave() {
    clearTimeout(saveTimer);
    saveTimer = setTimeout(() => {
      App.project.updatedAt = Date.now();
      try {
        localStorage.setItem(SAVE_KEY, JSON.stringify(App.project));
      } catch (e) {}
      App.lastSave = Date.now();
      updateSaveState(false);
      $("#info-saved").textContent = new Date(App.lastSave).toLocaleTimeString("zh-CN", { hour: "2-digit", minute: "2-digit" });
    }, 500);
  }

  function saveNow() {
    clearTimeout(saveTimer);
    App.project.updatedAt = Date.now();
    try { localStorage.setItem(SAVE_KEY, JSON.stringify(App.project)); } catch (e) {}
    App.lastSave = Date.now();
    updateSaveState(false);
    toast("工程已保存");
```

</details>

**依据 2 · 源码核查**：[zhizhen-liyin/web/engine.js:793-803](https://github.com/lizzkkafei/my-projects/blob/e03447dd93892aefdf31b60f4025525ebeac129c/zhizhen-liyin/web/engine.js#L793-L803)

实际缺缓冲时有静默跳过分支。

<details>
<summary>查看原文（11行）</summary>

```text
    project.tracks.forEach(track => {
      (track.regions || []).forEach(region => {
        const baseBeat = (region.startBar - 1) * 4;
        if (track.type === "audio") {
          const buf = state.buffers[region.mediaId];
          if (!buf) return;
          const src = off.createBufferSource();
          src.buffer = buf;
          const when = (baseBeat - startBeat) * spb;
          src.connect(trackGains[track.id].gain);
          src.start(Math.max(0.001, when));
```

</details>

#### 缺口

- 确认回执未实现或验证
  **影响**：不能算现有功能或分数
  **进一步探讨**：对照实测保存失败与缺轨通知时间

[返回分类](../../views/categories/CONTENT-CREATION.md) · [返回首页](../../../README.md)
