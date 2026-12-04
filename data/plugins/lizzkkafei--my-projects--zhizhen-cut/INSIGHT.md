# Cutline 切线

[返回分类](../../views/categories/CONTENT-CREATION.md) · [返回首页](../../../README.md)

源码版本：[e03447d](https://github.com/lizzkkafei/my-projects/tree/e03447dd93892aefdf31b60f4025525ebeac129c/zhizhen-cut)

<!-- BEGIN META -->
[![GitHub ★ 2](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=2&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/lizzkkafei/my-projects) [![npm 30d 759](https://img.shields.io/static/v1?label=npm+30d&message=759&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/zhizhen-cut) [![最新发布 2026-11-22](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-22&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/zhizhen-cut)
<!-- END META -->

> **功能**：从 DeepSeek Harness 会话打开浏览器视频编辑台，导入素材、剪辑、制作字幕并导出。

> **亮点**：把浏览器导入、时间线和可下载视频接在同一窗口的会话入口 见 [Q01](#research-q01) 与 [Q02](#research-q02)。

> **主要限制**：素材没有持久工程承诺，导出编码视浏览器支持，不保证所有平台输出 MP4 见 [Q02](#research-q02) 与 [Q03](#research-q03)。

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
  - [Q01 · 谁适合从会话进入剪辑？](#detail-section-11)
  - [Q02 · 导入、编辑后怎样得到文件？](#detail-section-12)
  - [Q03 · 在哪些限制下试用和退出？](#detail-section-13)
  - [Q04 · 能否在开剪前减少编码交付返工？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：在 DSH 会话旁要合并、删减或排列几段短素材的内容制作者可先试公开短样 见 [Q01](#research-q01)。

基线是单独的浏览器剪辑器或桌面编辑软件，无须依赖 DSH 会话和宿主槽。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 会话内入口 | 在 DSH 打开工作台并返回 | 依赖宿主客户端服务 |
| 本地媒体工作台 | 浏览器内导入本地素材并使用时间线编辑 | 浏览器能力和具体素材决定输出 |
| 独立导出 | 由浏览器编码能力决定实际容器并下载 | 以最终文件回放作为验收 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| DSH Web 及对应插槽 | 是 | 打开应用覆盖层 | 无法用作宿主内编辑 |
| 浏览器媒体解码、Canvas 和 MediaRecorder | 按任务 | 编辑、解码或导出 | 无法完成时返回外部编辑器 |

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
| 本地编辑 | 浏览器内导入本地素材并使用时间线编辑 | 媒体质量和性能 |
| 独立交付 | 由浏览器编码能力决定实际容器并下载 | 闭环文件在目标播放器的结果 |

> **思考**：素材没有持久工程承诺，导出编码视浏览器支持，不保证所有平台输出 MP4 见 [Q02](#research-q02) 与 [Q03](#research-q03)。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：把浏览器导入、时间线和可下载视频接在同一窗口的会话入口 见 [Q01](#research-q01) 与 [Q02](#research-q02)。

宿主负责入口，具体媒体状态和输出取决于浏览器路径。见 [Q02](#research-q02) 与 [Q03](#research-q03)。

<a id="detail-section-5"></a>

### 1.4 主要限制

素材没有持久工程承诺，导出编码视浏览器支持，不保证所有平台输出 MP4 见 [Q02](#research-q02) 与 [Q03](#research-q03)。

<a id="detail-section-6"></a>

### 1.5 使用建议

仅在隔离 profile 使用可重新取得的公开短样，首次应实际导出后从独立播放器验证。无法正确保存或播放时保留原件并回外部编辑器。见 [Q03](#research-q03)。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

确认实际 DSH 挂载及部分本地编辑和导出工件路径；本轮未在宿主执行媒体操作。

- 已检查：作者 README、包清单、源码路径 zhizhen-cut/package.json、zhizhen-cut/README.md、zhizhen-cut/client.js、zhizhen-cut/src/media.js 及固定范围 inventory；组件：zhizhen-cut。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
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

可以在编辑前展示实际录制能力和目标播放器，验证是否减少交付前的格式返工 见 [Q04](#research-q04)。

用一段公开短样在隔离 DSH 对照独立工具，检查导出是否可听看以及失败退出后是否仍可复现。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .js | source | 10 | 19452 | 16339 | 1832 | — |
| .md | source | 2 | 347 | — | — | 4614 |
| .mjs | source | 4 | 589 | 500 | 39 | — |
| .mjs | test | 1 | 1040 | 857 | 76 | — |

</details>

**活跃度**

[![近30天关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/lizzkkafei/my-projects/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-04T03%3A19%3A25.364Z..2026-12-04T03%3A19%3A25.364Z)

暂未获取：Issue 未关闭、近30天新建。

统计日期：2026-12-04。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：固定剪辑子包能否把一次短视频修改变成可独立播放的工件？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 谁适合从会话进入剪辑？

**研究主题**：场景与需求、贡献与相对优势

#### 完整回答

经常在会话里讨论短素材并需要合成一个容易回读的样件的内容制作者，可以在同一应用切换到工作台。传统独立网页或桌面编辑器也能剪，差异在进入和返回而非更多专业轨道。验收是素材画幅正确、删切位置符合约定、下载文件能被目标播放器打开。自动静音粗剪为作者明确说明的能量规则，不能视为人声分离或大模型字幕。

#### 证据与依据

**依据 1 · 源码核查**：[zhizhen-cut/README.md:13-29](https://github.com/lizzkkafei/my-projects/blob/e03447dd93892aefdf31b60f4025525ebeac129c/zhizhen-cut/README.md#L13-L29)

入口以及导入、画幅和素材内存范围。

<details>
<summary>查看原文（17行）</summary>

```text
- **会话输入框左侧的「剪辑」按钮**（带当前片段数角标）。
- 任意位置按 **⌥C** 打开；打开后 **Esc** 逐层退出（面板 → 工作台）。
- 插件已安装到 `desktop` profile：`zhizhen-cut`。

> 若刚更新过插件代码，请刷新页面（⌘R）以载入最新 client bundle；仍未更新时重启 DSH。

## 已实现的能力

### 导入与媒体

- **自动识别画幅**：首段视频的宽高决定序列格式，竖屏手机会建立 `1080×1920` 竖屏序列，预览、导出、时间线缩略图全部按竖屏画幅显示（不再挤在横屏框里裁切）。
- 素材库底部提供**序列格式**下拉（跟随素材 / 16:9 横屏 / 9:16 竖屏 / 1:1 方形）和**画面适配**切换（适合=完整显示留黑边，填充=铺满裁切）；中途换序列也不会出现画面拉伸。

- 一次选择/拖入多个视频或音频文件（MP4 / MOV / WebM / MP3 / WAV 等），自动生成缩略图与音频峰值。
- 视频导入后自动铺到磁吸时间线，也可从素材卡片拖到任意位置；**音频导入只进入素材库**，不会自动变成时间线片段，方便直接当背景音乐。
- 音频面板支持「导入音乐」和「导入文件夹」，可以一次把整个本地音乐目录批量导入。
- 素材只保存在当前浏览器标签页内存中，不上传网络。
```

</details>

**依据 2 · 源码核查**：[zhizhen-cut/README.md:46-56](https://github.com/lizzkkafei/my-projects/blob/e03447dd93892aefdf31b60f4025525ebeac129c/zhizhen-cut/README.md#L46-L56)

本地能力的实际描述与模型缺失限定。

<details>
<summary>查看原文（11行）</summary>

```text
### AI 工具（本地处理，不上传）

- 三个能力都能在真实带音轨的视频上工作：
  - 若浏览器无法用 `decodeAudioData` 解出音轨（部分 MP4/MOV/AAC），会**自动回退到媒体元素加速播放 + AnalyserNode 提取能量**，再做粗剪；不需要上传服务器。
  - 粗剪会显示删掉的静音秒数，结果可撤销。
  - 9 种调色预设会实际改变预览与导出像素（已用逐像素测试验证）；默认作用于整条时间线，也可切换为仅选中片段。
- **智能粗剪**：分析音频能量，按阈值/最短停顿切掉静音与呼吸空白，磁吸重排；支持从视频音轨提取峰值。
- **脚本字幕**：粘贴解说词，按句子均匀铺到时间线，生成可编辑字幕轨，实时烧录预览。
- **智能调色**：9 种风格 LUT（原片/电影/暖调/冷调/黑白/浓彩/褪色/夜景/复古），默认整条时间线、可切到单个片段；预览与导出使用同一套 canvas filter。
- **角色分轨**：选中片段一键归入对白/音乐/环境声，作为人声分离的等价工作流。
- 说明：人声分离模型与超分辨率/稳定模型未随本版分发，界面中已如实标注；不做假进度或假结果。
```

</details>

**依据 3 · 源码核查**：[zhizhen-cut/client.js:9705-9728](https://github.com/lizzkkafei/my-projects/blob/e03447dd93892aefdf31b60f4025525ebeac129c/zhizhen-cut/client.js#L9705-L9728)

真实会话与覆盖层槽位。

<details>
<summary>查看原文（24行）</summary>

```text
  ctx.effect(installStyles, 'cutline: styles');

  ctx.slots.inject('conversation.input.left', () =>
    ctx.slots.register(
      {
        name: 'conversation.input.left',
        id: 'zhizhen-cut',
        order: 20,
        locale: LOCALE_NS,
      },
      ui.EntryButton,
    ),
  );

  ctx.slots.inject('shell.overlay', () =>
    ctx.slots.register(
      {
        name: 'shell.overlay',
        id: 'zhizhen-cut',
        order: 80,
        locale: LOCALE_NS,
      },
      ui.WorkbenchOverlay,
    ),
```

</details>

#### 缺口

- 未测会话和独立工具切换开销
  **影响**：不能承诺真实效率
  **进一步探讨**：用同一个短公开素材对照两个工作台

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 导入、编辑后怎样得到文件？

**研究主题**：功能与机制、工程质量与复用

#### 完整回答

媒体入口先取本地文件对象 URL 并创建媒体元素；遇到加载失败回收该 URL 并产生明确错误。导出先检查宿主文档、浏览器录制能力与有效时间跨度，再设定尺寸和帧率。实际用 Canvas 捕获媒体流、以浏览器 MediaRecorder 运行，创建失败尝试默认录制选项后仍无结果则报告错误。选择候选编码优先 MP4，但遇浏览器不支持时有 WebM 候选，输出扩展名应以实际编码与媒体检验判断。

#### 证据与依据

**依据 1 · 源码核查**：[zhizhen-cut/src/media.js:1099-1119](https://github.com/lizzkkafei/my-projects/blob/e03447dd93892aefdf31b60f4025525ebeac129c/zhizhen-cut/src/media.js#L1099-L1119)

输入是本地文件对象 URL 和浏览器媒体元素。

<details>
<summary>查看原文（21行）</summary>

```text
  var mime = file.type || mimeFromName(file.name);
  var name = file.name || 'clip';
  var kind = guessKind(mime, name);
  var url = URL.createObjectURL(file);
  var el = null;
  var host = options.host && options.host.appendChild ? options.host : null;

  report(0.01);
  try {
    if (typeof document !== 'undefined') {
      el = document.createElement(kind === 'audio' ? 'audio' : 'video');
      el.preload = 'auto';
      el.muted = true;
      el.setAttribute('playsinline', '');
      el.setAttribute('webkit-playsinline', '');
      el.playsInline = true;
      if (host) {
        el.setAttribute('aria-hidden', 'true');
        el.style.cssText = HIDDEN_MEDIA_CSS;
        try {
          host.appendChild(el);
```

</details>

**依据 2 · 源码核查**：[zhizhen-cut/src/media.js:1174-1183](https://github.com/lizzkkafei/my-projects/blob/e03447dd93892aefdf31b60f4025525ebeac129c/zhizhen-cut/src/media.js#L1174-L1183)

失败撤销 URL 并返回错误。

<details>
<summary>查看原文（10行）</summary>

```text
    report(1);
    return asset;
  } catch (err) {
    try {
      URL.revokeObjectURL(url);
    } catch (revokeErr) {
      /* ignore */
    }
    if (err && err.code) throw err;
    throw makeError('media-load-error', (err && err.message) || 'loadAsset failed');
```

</details>

**依据 3 · 源码核查**：[zhizhen-cut/src/media.js:2099-2110](https://github.com/lizzkkafei/my-projects/blob/e03447dd93892aefdf31b60f4025525ebeac129c/zhizhen-cut/src/media.js#L2099-L2110)

真实导出入口检查时长和支持。

<details>
<summary>查看原文（12行）</summary>

```text
  var support = probeExportSupport();
  if (!support.supported) throw makeError('export-unsupported', 'MediaRecorder or canvas.captureStream is unavailable');
  if (typeof document === 'undefined') throw makeError('export-unsupported', 'document is unavailable');

  var projectDuration = num(engineCall('duration', localDuration, [project]), 0);
  var bounds = exportBounds(project, projectDuration);
  var span = bounds.end - bounds.start;
  if (!(span > 0.02)) throw makeError('export-empty', 'timeline has nothing to export');

  var width = Math.round(clamp(num(opts.width, DEFAULT_EXPORT.width), 64, 4096));
  var height = Math.round(clamp(num(opts.height, DEFAULT_EXPORT.height), 64, 4096));
  var fps = Math.round(clamp(num(opts.fps, DEFAULT_EXPORT.fps), 1, 60));
```

</details>

**依据 4 · 源码核查**：[zhizhen-cut/src/media.js:2555-2589](https://github.com/lizzkkafei/my-projects/blob/e03447dd93892aefdf31b60f4025525ebeac129c/zhizhen-cut/src/media.js#L2555-L2589)

画布流与录制启动，失败有具体分支。

<details>
<summary>查看原文（35行）</summary>

```text
    if (typeof canvas.captureStream !== 'function') throw makeError('export-unsupported', 'canvas.captureStream unavailable');
    try {
      stream = canvas.captureStream(fps);
    } catch (err) {
      throw makeError('export-unsupported', 'canvas.captureStream failed');
    }
    if (audioDest) {
      try {
        audioDest.stream.getAudioTracks().forEach(function (track) {
          stream.addTrack(track);
        });
      } catch (err) {
        /* ignore */
      }
    }

    try {
      recorder = new MediaRecorder(stream, buildRecorderOptions(support.mime, bitrate, opts));
    } catch (err) {
      try {
        recorder = new MediaRecorder(stream);
      } catch (fallbackErr) {
        throw makeError('export-recorder-failed', 'unable to create MediaRecorder');
      }
    }
    recorder.ondataavailable = function (event) {
      if (event && event.data && event.data.size > 0) chunks.push(event.data);
    };
    recorder.onerror = function (event) {
      recorderError = (event && event.error) || makeError('export-recorder-error', 'recording error');
    };
    try {
      recorder.start(400);
    } catch (err) {
      throw makeError('export-recorder-failed', 'unable to start MediaRecorder');
```

</details>

**依据 5 · 源码核查**：[zhizhen-cut/src/media.js:106-117](https://github.com/lizzkkafei/my-projects/blob/e03447dd93892aefdf31b60f4025525ebeac129c/zhizhen-cut/src/media.js#L106-L117)

固定编码序列包含 MP4 及 WebM。

<details>
<summary>查看原文（12行）</summary>

```text
// Prefer MP4/H.264 because it opens in QuickTime, iOS/Android, Windows Media
// Player and every social platform. WebM stays as a fallback for browsers that
// cannot record MP4 (the export dialog tells the user when that happens).
var EXPORT_CANDIDATES = [
  { mime: 'video/mp4;codecs=avc1.42E01E,mp4a.40.2', extension: 'mp4' },
  { mime: 'video/mp4;codecs=avc1.4D401F,mp4a.40.2', extension: 'mp4' },
  { mime: 'video/mp4;codecs=avc1.640028,mp4a.40.2', extension: 'mp4' },
  { mime: 'video/mp4;codecs=avc1', extension: 'mp4' },
  { mime: 'video/mp4', extension: 'mp4' },
  { mime: 'video/webm;codecs=vp9,opus', extension: 'webm' },
  { mime: 'video/webm;codecs=vp8,opus', extension: 'webm' },
  { mime: 'video/webm', extension: 'webm' },
```

</details>

**依据 6 · 源码核查**：[zhizhen-cut/src/media.js:2662-2685](https://github.com/lizzkkafei/my-projects/blob/e03447dd93892aefdf31b60f4025525ebeac129c/zhizhen-cut/src/media.js#L2662-L2685)

真实能力探测。

<details>
<summary>查看原文（24行）</summary>

```text
function probeExportSupport() {
  var unsupported = { mime: '', extension: '', supported: false };
  if (typeof MediaRecorder === 'undefined') return unsupported;
  var canvasCanCapture =
    typeof HTMLCanvasElement !== 'undefined' &&
    HTMLCanvasElement.prototype &&
    typeof HTMLCanvasElement.prototype.captureStream === 'function';
  if (!canvasCanCapture) return unsupported;
  var canCheck = typeof MediaRecorder.isTypeSupported === 'function';
  if (!canCheck) {
    // Very old implementations: assume the default WebM type works.
    return { mime: EXPORT_CANDIDATES[0].mime, extension: EXPORT_CANDIDATES[0].extension, supported: true };
  }
  for (var i = 0; i < EXPORT_CANDIDATES.length; i++) {
    var candidate = EXPORT_CANDIDATES[i];
    try {
      if (MediaRecorder.isTypeSupported(candidate.mime)) {
        return { mime: candidate.mime, extension: candidate.extension, supported: true };
      }
    } catch (err) {
      /* ignore malformed candidate */
    }
  }
  return unsupported;
```

</details>

#### 缺口

- 未实测主流宿主内的编解码覆盖和同步
  **影响**：导出声明不能代替最终文件回放
  **进一步探讨**：用同一素材检查音画、时长、实际容器和播放器兼容

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 在哪些限制下试用和退出？

**研究主题**：缺陷与关键质疑、效果与总成本、依赖、兼容与流程、采用判断

#### 完整回答

选择有可重新取得副本的短素材。作者说明原素材只在当前标签内存，关闭或出错以后应从独立备份重新导入，不把该进程暂存当作长期项目保存。较大的视频会消耗浏览器解码、内存和等候，首次先探一次导出并检查是否有实际音频。需要目标平台必须是 MP4 而浏览器只可 WebM、结果无法播或画幅与预期不同，就停止使用并改外部编辑。

#### 证据与依据

**依据 1 · 源码核查**：[zhizhen-cut/README.md:23-35](https://github.com/lizzkkafei/my-projects/blob/e03447dd93892aefdf31b60f4025525ebeac129c/zhizhen-cut/README.md#L23-L35)

浏览器素材范围及时间线可见行为。

<details>
<summary>查看原文（13行）</summary>

```text
- **自动识别画幅**：首段视频的宽高决定序列格式，竖屏手机会建立 `1080×1920` 竖屏序列，预览、导出、时间线缩略图全部按竖屏画幅显示（不再挤在横屏框里裁切）。
- 素材库底部提供**序列格式**下拉（跟随素材 / 16:9 横屏 / 9:16 竖屏 / 1:1 方形）和**画面适配**切换（适合=完整显示留黑边，填充=铺满裁切）；中途换序列也不会出现画面拉伸。

- 一次选择/拖入多个视频或音频文件（MP4 / MOV / WebM / MP3 / WAV 等），自动生成缩略图与音频峰值。
- 视频导入后自动铺到磁吸时间线，也可从素材卡片拖到任意位置；**音频导入只进入素材库**，不会自动变成时间线片段，方便直接当背景音乐。
- 音频面板支持「导入音乐」和「导入文件夹」，可以一次把整个本地音乐目录批量导入。
- 素材只保存在当前浏览器标签页内存中，不上传网络。

### 磁吸时间线

- 单条主轨、片段首尾相接、无空隙；删除/修剪后自动前移。
- 拖动片段重排（带插入指示线）、拖动左右边缘修剪入出点、双击跳到片段头。
- 播放头剪开（B / ⌘B）、波纹删除（Delete）、撤销/重做（⌘Z / ⇧⌘Z）。
```

</details>

**依据 2 · 源码核查**：[zhizhen-cut/src/media.js:2099-2110](https://github.com/lizzkkafei/my-projects/blob/e03447dd93892aefdf31b60f4025525ebeac129c/zhizhen-cut/src/media.js#L2099-L2110)

浏览器能力和片段过短的拒绝。

<details>
<summary>查看原文（12行）</summary>

```text
  var support = probeExportSupport();
  if (!support.supported) throw makeError('export-unsupported', 'MediaRecorder or canvas.captureStream is unavailable');
  if (typeof document === 'undefined') throw makeError('export-unsupported', 'document is unavailable');

  var projectDuration = num(engineCall('duration', localDuration, [project]), 0);
  var bounds = exportBounds(project, projectDuration);
  var span = bounds.end - bounds.start;
  if (!(span > 0.02)) throw makeError('export-empty', 'timeline has nothing to export');

  var width = Math.round(clamp(num(opts.width, DEFAULT_EXPORT.width), 64, 4096));
  var height = Math.round(clamp(num(opts.height, DEFAULT_EXPORT.height), 64, 4096));
  var fps = Math.round(clamp(num(opts.fps, DEFAULT_EXPORT.fps), 1, 60));
```

</details>

**依据 3 · 源码核查**：[zhizhen-cut/src/media.js:2662-2685](https://github.com/lizzkkafei/my-projects/blob/e03447dd93892aefdf31b60f4025525ebeac129c/zhizhen-cut/src/media.js#L2662-L2685)

浏览器对容器支持不同。

<details>
<summary>查看原文（24行）</summary>

```text
function probeExportSupport() {
  var unsupported = { mime: '', extension: '', supported: false };
  if (typeof MediaRecorder === 'undefined') return unsupported;
  var canvasCanCapture =
    typeof HTMLCanvasElement !== 'undefined' &&
    HTMLCanvasElement.prototype &&
    typeof HTMLCanvasElement.prototype.captureStream === 'function';
  if (!canvasCanCapture) return unsupported;
  var canCheck = typeof MediaRecorder.isTypeSupported === 'function';
  if (!canCheck) {
    // Very old implementations: assume the default WebM type works.
    return { mime: EXPORT_CANDIDATES[0].mime, extension: EXPORT_CANDIDATES[0].extension, supported: true };
  }
  for (var i = 0; i < EXPORT_CANDIDATES.length; i++) {
    var candidate = EXPORT_CANDIDATES[i];
    try {
      if (MediaRecorder.isTypeSupported(candidate.mime)) {
        return { mime: candidate.mime, extension: candidate.extension, supported: true };
      }
    } catch (err) {
      /* ignore malformed candidate */
    }
  }
  return unsupported;
```

</details>

#### 缺口

- 没有真实导出耗时和长项目用量
  **影响**：仅适合小样条件评估
  **进一步探讨**：核对一段素材在浏览器和目标播放器中完整播放

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 能否在开剪前减少编码交付返工？

**研究主题**：新假设与验证

#### 完整回答

现有探测已经可得到第一种浏览器支持的容器。可试在打开项目时独立提示选定目标播放器、实际编码候选与暂存保存边界，再比较到提交时才发现不匹配的次数。若探测结果对真实输出预测不准或提示拖慢大量普通操作，就不保留。

#### 证据与依据

**依据 1 · 源码核查**：[zhizhen-cut/src/media.js:2662-2685](https://github.com/lizzkkafei/my-projects/blob/e03447dd93892aefdf31b60f4025525ebeac129c/zhizhen-cut/src/media.js#L2662-L2685)

录制前能读到 MIME 探测状态。

<details>
<summary>查看原文（24行）</summary>

```text
function probeExportSupport() {
  var unsupported = { mime: '', extension: '', supported: false };
  if (typeof MediaRecorder === 'undefined') return unsupported;
  var canvasCanCapture =
    typeof HTMLCanvasElement !== 'undefined' &&
    HTMLCanvasElement.prototype &&
    typeof HTMLCanvasElement.prototype.captureStream === 'function';
  if (!canvasCanCapture) return unsupported;
  var canCheck = typeof MediaRecorder.isTypeSupported === 'function';
  if (!canCheck) {
    // Very old implementations: assume the default WebM type works.
    return { mime: EXPORT_CANDIDATES[0].mime, extension: EXPORT_CANDIDATES[0].extension, supported: true };
  }
  for (var i = 0; i < EXPORT_CANDIDATES.length; i++) {
    var candidate = EXPORT_CANDIDATES[i];
    try {
      if (MediaRecorder.isTypeSupported(candidate.mime)) {
        return { mime: candidate.mime, extension: candidate.extension, supported: true };
      }
    } catch (err) {
      /* ignore malformed candidate */
    }
  }
  return unsupported;
```

</details>

#### 缺口

- 新交付预检尚未实现
  **影响**：不计入当前功能与得分
  **进一步探讨**：在目标播放器验证探测与实际成品之间差异

[返回分类](../../views/categories/CONTENT-CREATION.md) · [返回首页](../../../README.md)
