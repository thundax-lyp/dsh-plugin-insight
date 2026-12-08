# DSH Video Storyboard

[返回分类](../../views/categories/CONTENT-CREATION.md) · [返回首页](../../../README.md)

源码版本：[aaa5aa7](https://github.com/SAOS-3624/dsh-video-storyboard/tree/aaa5aa7c5ee607591fdddf787e66bb2edd1db94e)

<!-- BEGIN META -->
[![GitHub ★ 631](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=631&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/SAOS-3624/dsh-video-storyboard) [![npm 30d 34,649](https://img.shields.io/static/v1?label=npm+30d&message=34%2C649&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-video-storyboard) [![最新发布 2026-12-03](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-03&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-video-storyboard)
<!-- END META -->

> **功能**：将视频按镜头排成分镜图和时间索引，并支持局部放大、字幕与片段定位。

> **亮点**：[Q01](#research-q01) 把切点、画面和时间窗关联并输出照片与索引，[Q02](#research-q02) 提供按局部窗口补证。

> **主要限制**：[Q02](#research-q02) 降级后的图像与转写仍可能产生结果，不能把可引用格式等同原片、字幕和细节正确。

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
  - [Q01 · 视频如何变成可引用的分镜图和时间索引？](#detail-section-11)
  - [Q02 · 画面、字幕和识别降级对时间证据有什么影响？](#detail-section-12)
  - [Q03 · 在什么输入上比固定间隔截图值得尝试？](#detail-section-13)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：剪辑者、讲解作者或复核者希望定位原片时间而少反复拖动进度条。

按固定间隔手工截图并回到播放器核时间，字幕另行匹配。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 分镜 | 从选定窗口输出图格与时点 | FFmpeg 与附件所需 |
| 放大 | 补查局部窗口 | 清晰度取决于输入来源 |
| 字幕与索引 | 辅助找台词和镜头 | 保持原字幕与转写降级的区别 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| DSH Host 及附件服务 | 实际出图必需 | 注册并交付分镜 | 可只查看计划或回播放器 |
| 可读的授权源视频、ffmpeg | 视频处理必需 | 解码和取帧 | 停止使用分镜 |
| 现成字幕或经授权的 ASR | 听写场景可选 | 提供文本索引 | 只研画面并注明缺字幕 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 准备 | 用本地自制短视频及已知时间点 | 先记录原片关键镜头 |
| 查看 | 请求分镜并局部放大不确定位置 | 明示哪个片段缺帧或文本 |
| 验收 | 回原播放器验证引用 | 不一致手工记录时间 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次 | ffmpeg 与宿主环境 | 准备样本和权限 | 初始化耗时未知 |
| 持续 | 视频解码、存储、模态附件与可选识别 | 确认镜头和时间 | 单位合格引用成本未知 |
| 失败 | 重新解码和暂存输出 | 回原视频找点 | 重跑费用未知 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 镜头引用 | 图格及时间清单 | 合格定位精度 |
| 局部核查 | 独立窗口重用管线 | 低清和短动作能否识别 |

> **思考**：[Q02](#research-q02) 降级后的图像与转写仍可能产生结果，不能把可引用格式等同原片、字幕和细节正确。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01) 把切点、画面和时间窗关联并输出照片与索引，[Q02](#research-q02) 提供按局部窗口补证。

预演与交付采用独立返回，扫描缓存用窗口与阈值绑定。结果保留降级及字幕来源，有利回查而非保证正确。

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q02](#research-q02) 降级后的图像与转写仍可能产生结果，不能把可引用格式等同原片、字幕和细节正确。

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q03](#research-q03) 只用无敏短合成片段，分镜或放大选择关闭转写或提供合成字幕文件，并记录结果来源。该选项不能替代对宿主与图像附件的隔离验证。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

已核实现路径与最小验证设计。未执行目标插件、下载或访问第三方模型。

- 已检查：作者 README、包清单、源码路径 src/storyboard/register.js、src/storyboard/pipeline.js、src/tools/shared.js、src/tools/zoom.js、src/storyboard/transcript-pass.js、src/storyboard/host-asr.js、src/storyboard/asr.js 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定 Host、工具、扫描与输出、局部放大及转写编排，未核所有算法细节与网上视频来源。
- 下一步：未执行插件。对同样合成输入测时点及字幕，保留人工查看当作结果基线。

**分析版本**

- **仓库**：[SAOS-3624/dsh-video-storyboard](https://github.com/SAOS-3624/dsh-video-storyboard)
- **版本号**：0.8.5（[固定提交 aaa5aa7](https://github.com/SAOS-3624/dsh-video-storyboard/tree/aaa5aa7c5ee607591fdddf787e66bb2edd1db94e)）
- **版本日期**：2026-12-07（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q03](#research-q03) 在时间索引提示镜头内快速变化的引用置信度，待用已知动作和相同图像预算检验。

未执行插件。对同样合成输入测时点及字幕，保留人工查看当作结果基线。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .mjs | source | 16 | 1847 | 1412 | 286 | — |
| .md | source | 22 | 7511 | — | — | 90558 |
| .js | source | 73 | 20006 | 12919 | 6119 | — |
| .mjs | test | 55 | 10762 | 8416 | 1327 | — |

</details>

**活跃度**

[![Issue 未关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/SAOS-3624/dsh-video-storyboard/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 14](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=14&color=737b86&logo=github)](https://github.com/SAOS-3624/dsh-video-storyboard/issues?q=is%3Aissue+created%3A2026-11-08T02%3A40%3A01.776Z..2026-12-08T02%3A40%3A01.776Z) [![近30天关闭 15](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=15&color=737b86&logo=github)](https://github.com/SAOS-3624/dsh-video-storyboard/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-08T02%3A40%3A01.776Z..2026-12-08T02%3A40%3A01.776Z)



统计日期：2026-12-08。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：编辑者能否从一段授权视频得到可回到原时间点的证据，再用局部放大补足总体分镜的损失？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 视频如何变成可引用的分镜图和时间索引？

**研究主题**：场景与需求、功能与机制、贡献与相对优势、工程质量与复用

#### 完整回答

需要为视频内容标注镜头与时间的剪辑者或作者，原先可按秒截图并手工回到播放器。这里模型工具把参数变成窗口和视觉分析选项，管线按窗口扫描切点，把取来的帧排入不同大小的格子，裁去画布空白后附时间范围。最终在图像附件之外返回文字索引，预演则只回计划而不申请附件。工具工厂还实际接入局部放大、探测、定位、字幕、视频索引、弹幕和帮助。与固定间隔取帧比较，镜头边界、时间和图像能共同定位证据；快速切换、单镜头内的小变化和真实可读性仍需要回原片。

#### 证据与依据

**依据 1 · 源码核查**：[src/storyboard/register.js:36-49](https://github.com/SAOS-3624/dsh-video-storyboard/blob/aaa5aa7c5ee607591fdddf787e66bb2edd1db94e/src/storyboard/register.js#L36-L49)

实际注册八个基础入口而非仅用文档计数。

<details>
<summary>查看原文（14行）</summary>

```text
export function storyboardTools(defineTool, ctx) {
  return [
    defineTool({ ...storyboardToolSpec(), execute: (args) => storyboard.execute(ctx, args) }),
    defineTool({ ...zoomToolSpec(), execute: (args) => zoom.execute(ctx, args) }),
    defineTool({ ...probeToolSpec(), execute: (args) => probe.execute(ctx, args) }),
    defineTool({ ...locateToolSpec(), execute: (args) => locate.execute(ctx, args) }),
    defineTool({ ...subtitlesToolSpec(), execute: (args) => subtitles.execute(ctx, args) }),
    // 索引排在取图工具之后：它是"先看一眼全片有什么"的便宜入口，但主力仍是 storyboard/zoom
    defineTool({ ...indexToolSpec(), execute: (args) => videoIndex.execute(ctx, args) }),
    // 弹幕是纯文本旁路数据，和索引同一条路（pagelist → 公开接口），也不解码
    defineTool({ ...danmakuToolSpec(), execute: (args) => danmaku.execute(ctx, args) }),
    // 手册放在最后：它不该排在四个能干活的工具前面抢注意力。
    defineTool({ ...helpToolSpec(), execute: (args) => help.execute(ctx, args) }),
  ];
```

</details>

**依据 2 · 源码核查**：[src/storyboard/pipeline.js:461-486](https://github.com/SAOS-3624/dsh-video-storyboard/blob/aaa5aa7c5ee607591fdddf787e66bb2edd1db94e/src/storyboard/pipeline.js#L461-L486)

缓存未命中时扫切点与帧摘要。

<details>
<summary>查看原文（26行）</summary>

```text
    : await withCache(key, async () => {
      // 硬件解码只服务"整片顺序解码"这一件事（见 hwaccel.js）。放在缓存回调里：
      // 命中缓存时一行解码都不做，探测本身就是白花的 300ms。
      const hwaccel = await resolveHwaccel({ ffmpegPath, input });
      hwaccelUsed = hwaccel;
      const s = await scanShots({
        input, fps: info.fps, threshold, start: winStart, end: winStart + winDur,
        minGap: capGap, ffmpegPath, hwaccel, onProgress,
        // 只在真的开了模型时才挂帧出口；`hsv` 模式下它是 null，扫描里连一次判断都不多做
        ...(frameTap?.onFrame ? { onFrame: frameTap.onFrame } : {}),
        // 运动补偿口径（见 scan.js 头注释与 docs/REFERENCES.md）：
        // 短视频 69.8→74.4、纪录片 86.1→89.4；代价是每帧打分 0.04→0.155 ms（整段扫描 +5%）。
        // 想回到旧口径：runStoryboard({ scanMode: 'abs' })。
        scoreMode: scanMode,
        ...(Number.isFinite(Number(cutFloor)) && Number(cutFloor) > 0
          ? { minCutScore: Number(cutFloor) }
          : {}),
      });
      scanMeans = s.means;
      scanPrints = s.prints;
      return {
        cuts: s.cuts, stats: s.stats, frames: s.frames,
        threshold: s.threshold, degraded: s.degraded, summary: s.summary,
        printPack: s.prints?.length ? packPrints(s.prints, info.fps) : null,
      };
    }, { enabled: cache });
```

</details>

**依据 3 · 源码核查**：[src/storyboard/pipeline.js:1465-1488](https://github.com/SAOS-3624/dsh-video-storyboard/blob/aaa5aa7c5ee607591fdddf787e66bb2edd1db94e/src/storyboard/pipeline.js#L1465-L1488)

真实拼图、裁画布与时间标题。

<details>
<summary>查看原文（24行）</summary>

```text
    // **把画布裁到内容的外接矩形**：底部/右侧的灰条不是"没内容"，是"这张图就排到这"。
    // 裁掉之后每张图的高宽比由它自己的行数决定（800×450 / 800×300 / 800×380…），
    // 内容一点不少、token 还更省，而且**抓帧尺寸完全不变**（rect 是按原画布算的）。
    const contentW = Math.max(...rects.map((r) => r.px + r.pw));
    const contentH = Math.max(...rects.map((r) => r.py + r.ph));
    const sheetW = Math.max(64, Math.min(canvas.width, contentW));
    const sheetH = Math.max(36, Math.min(canvas.height, contentH));

    let sheet = composePacked({
      frames, rects, width: sheetW, height: sheetH, burn,
    });
    const sheetFrom = cellFrames[rects[0].seq].from;
    const last = cellFrames[rects[rects.length - 1].seq];
    sheet = addSheetHeader(sheet, {
      text: `${clock(sheetFrom)}-${clock(last.to)} ${si + 1}/${sheetRects.length}`,
    });
    const stripHasSignal = hasAudibleSamples(stripAudio);
    if (stripHasSignal) {
      // 条带高度不能超过最小格高的一半：1/8 档的格子只有 56px 高，条带再高就喧宾夺主
      const stripH = Math.max(20, Math.min(Math.round(sheetW * 0.05), Math.round(minCellH * 0.5)));
      sheet = addAudioStrip(sheet, {
        loudness: stripAudio, silences: stripAudio.silences, cuts: absCuts,
        window: { from: winStart, to: winStart + winDur }, stripH,
      });
```

</details>

**依据 4 · 源码核查**：[src/storyboard/pipeline.js:1490-1504](https://github.com/SAOS-3624/dsh-video-storyboard/blob/aaa5aa7c5ee607591fdddf787e66bb2edd1db94e/src/storyboard/pipeline.js#L1490-L1504)

清单记录长宽、各格及音频条。

<details>
<summary>查看原文（15行）</summary>

```text
    out.push({
      sheet: si + 1,
      cols: 0,
      rows: 0,
      cellW: minCellW,
      cellH: minCellH,
      width: sheet.width,
      // 裁切前的理想画布：清单里能看出"这张图裁掉了多少空白"
      ...(sheetW !== canvas.width || sheetH !== canvas.height
        ? { croppedFrom: `${canvas.width}x${canvas.height}` } : {}),
      height: sheet.height,
      buffer: sheet.buffer,
      cells: cellMeta,
      ...(sheet.headerH ? { headerH: sheet.headerH } : {}),
      ...(sheet.stripH ? { stripH: sheet.stripH } : {}),
```

</details>

**依据 5 · 源码核查**：[src/tools/shared.js:110-121](https://github.com/SAOS-3624/dsh-video-storyboard/blob/aaa5aa7c5ee607591fdddf787e66bb2edd1db94e/src/tools/shared.js#L110-L121)

预演与成品附件、文字实际分流。

<details>
<summary>查看原文（12行）</summary>

```text
export async function runAndAttach(ctx, options, problems, cellRange) {
  if (problems.length > 0) throw new Error(`invalid arguments: ${problems.join('; ')}`);
  // 宿主有本地 speechToText 时优先用它；没有则 options 原样不变，继续走 asr.json/HTTP。
  const result = await runWithHost(ctx, options);
  // 预演：没有图可提交，也**不去碰 attachments 服务**（干跑不该要求宿主有出图能力）
  if (result.planOnly) {
    return { images: [], text: formatPlanPreview(result) };
  }
  return {
    images: await attachSheetImages(ctx, result),
    text: formatForDetail(result, { detail: options.detail, cellRange }),
  };
```

</details>

#### 缺口

- 同一剪辑样本的短镜头覆盖率未测。
  **影响**：不能把分镜当成完整视频。
  **进一步探讨**：与固定间隔抽帧对照并回到原时点复核。

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 画面、字幕和识别降级对时间证据有什么影响？

**研究主题**：功能与机制、缺陷与关键质疑、依赖、兼容与流程

#### 完整回答

扫描缓存绑定文件、窗口和阈值，辅助重用同一分析，不能保证放大得到更清楚的源帧。远端重新取帧失效，局部放大可能以已有的较低清画面继续；本次不进行远端下载。该两入口的字幕选择先看显式本地字幕文件，即使读取失败也记录 file-failed，仍不回退 ASR。没有该文件且转写未关闭、有音轨时，先取符合条件的站点字幕，拒绝错误轨后尝试内嵌字幕。没有字幕且同后端覆盖缓存不足，优先把抽取音频交给 DSH 的 speechToText 适配器，由宿主选定提供方。没有宿主服务时才按插件 ASR 配置判定，本机回环服务可无密钥，远端地址需有效密钥。插件 HTTP 路径向配置地址发送 WAV，远端上会传出音频。宿主适配器同样收到音频，但现有证据无法确认其提供方是否外送；回环也无法证明服务不会二次转发。选中宿主转写失败在同一 catch 记录 asr-failed，没有自动再选 HTTP 后端。未配置、关闭、无音轨、空结果和失败有不同来源标记。未提供字幕文件时的 transcript=off 跳过字幕和转写选择，独立工具及宿主附件的整体出网需另核。试用仅限无敏合成视频和合成字幕。

#### 证据与依据

**依据 1 · 源码核查**：[src/storyboard/pipeline.js:401-418](https://github.com/SAOS-3624/dsh-video-storyboard/blob/aaa5aa7c5ee607591fdddf787e66bb2edd1db94e/src/storyboard/pipeline.js#L401-L418)

预演关闭转写，并为切点缓存绑定窗口和阈值。

<details>
<summary>查看原文（18行）</summary>

```text
  // planOnly 是"先告诉我多少刀"的预演：它连台词都不需要，转写直接关掉（否则要等一整轮 ASR）。
  const transcriptP = resolveTranscript({
    input, info, sourceInfo, fetchOptions, transcript: planOnly ? 'off' : transcript, transcriptFile,
    winStart, winDur, silences, ffmpegPath, hotwords, asrKey, asrMaxChunk, cache, hostAsr,
  }).then((r) => {
    asrLife = r.asrLife;
    asrSeconds = r.asrSeconds;
    asrCached = r.asrCached;
    return { transcriptInfo: r.transcriptInfo, textInSilence: r.textInSilence };
  });

  // 扫描结果按 (文件, 窗口, 阈值策略) 缓存：storyboard 之后的 zoom 能直接复用
  const key = cache ? await cacheKey({
    input, start: winStart, end: winStart + winDur, threshold, minGap: capGap,
    // **门槛必须进键**：它直接决定 cuts。漏了就会出现"改了参数却拿到上一次结果的缓存" ——
    // minGap 踩过一模一样的坑（见 cacheKey 的注释）。
    cutFloor,
  }) : null;
```

</details>

**依据 2 · 源码核查**：[src/tools/zoom.js:39-58](https://github.com/SAOS-3624/dsh-video-storyboard/blob/aaa5aa7c5ee607591fdddf787e66bb2edd1db94e/src/tools/zoom.js#L39-L58)

远端源可选，失效继续，放大复用宿主转写路径。

<details>
<summary>查看原文（20行）</summary>

```text
  let frameSource = null;
  if (isHttpUrl(args.input)) {
    try {
      const resolved = await resolveInput(args.input, fetchOptions);
      // 两条来源字段名不同（fetch.js 给 uri，resolveDirectUrl 给 url），管线只认 uri。
      // 统一归一一次；否则"重新解析成功"的直链会被静默丢掉，高清 zoom 退回低清。
      frameSource = frameSourceFromDirect(
        resolved.frameSource
        ?? await resolveDirectUrl(args.input, { ...fetchOptions, height: fetchOptions.zoomHeight }),
      );
    } catch {
      /* 直链拿不到就退回本地低清：糊一点，但整次调用不该失败 */
    }
  }
  // 必须走 shared.js 的 runWithHost()：自己直调 runStoryboard() 就漏掉宿主 speechToText，
  // 同一个文件会「分镜能转写、放大变 no-key」（2026-11-02 实测）。
  const result = await runWithHost(ctx, { ...opts, frameSource });
  return {
    images: await attachSheetImages(ctx, result),
    text: formatForDetail(result, { detail: args.detail ?? 'med' }),
```

</details>

**依据 3 · 源码核查**：[src/tools/shared.js:99-102](https://github.com/SAOS-3624/dsh-video-storyboard/blob/aaa5aa7c5ee607591fdddf787e66bb2edd1db94e/src/tools/shared.js#L99-L102)

读取宿主能力后交给同一管线。

```text
export async function runWithHost(ctx, options) {
  const hostAsr = hostSpeechToText(ctx);
  return runStoryboard(hostAsr ? { ...options, hostAsr } : options);
}
```

**依据 4 · 源码核查**：[src/storyboard/transcript-pass.js:189-211](https://github.com/SAOS-3624/dsh-video-storyboard/blob/aaa5aa7c5ee607591fdddf787e66bb2edd1db94e/src/storyboard/transcript-pass.js#L189-L211)

明确字幕优先，失败记状态、不回退。

<details>
<summary>查看原文（23行）</summary>

```text
  if (transcriptFile) {
    // 显式给了转写就只用它：不查字幕轨、不跑 ASR。
    // 接 B 站时这一步最省 —— 字幕本来就有，没必要再识别一遍（10 分钟口播省 60–120 秒）。
    // 也**不跑幻觉过滤**：那是给 ASR 兜底的，用户递进来的文件按可信处理。
    try {
      const loaded = await loadTranscriptFile(transcriptFile);
      const { segments: fixed, replaced } = applyTermMap(loaded.segments, resolveAsrConfig().terms);
      transcriptInfo = {
        ...(replaced > 0 ? { termsFixed: replaced } : {}),
        source: fixed.length > 0 ? 'file' : 'file-empty',
        model: `file:${loaded.format}`,
        segments: fixed,
        suspect: 0,
        suspectDetail: [],
      };
    } catch (error) {
      transcriptInfo = {
        segments: [],
        source: 'file-failed',
        error: String(error?.message ?? error).slice(0, 300),
      };
    }
  } else if (transcript !== 'off' && info.hasAudio) {
```

</details>

**依据 5 · 源码核查**：[src/storyboard/transcript-pass.js:247-251](https://github.com/SAOS-3624/dsh-video-storyboard/blob/aaa5aa7c5ee607591fdddf787e66bb2edd1db94e/src/storyboard/transcript-pass.js#L247-L251)

站点与内嵌字幕次序。

```text
    const siteRejected = siteVerdict && siteVerdict.wrong ? siteVerdict : null;
    const siteSuspect = siteVerdict && !siteVerdict.wrong && siteVerdict.suspect ? siteVerdict : null;
    const subtitle = (remote?.ok && !siteRejected)
      ? remote.segments
      : (info.hasSubtitle ? await extractSubtitleTrack({ input, ffmpegPath }) : null);
```

**依据 6 · 源码核查**：[src/storyboard/transcript-pass.js:278-297](https://github.com/SAOS-3624/dsh-video-storyboard/blob/aaa5aa7c5ee607591fdddf787e66bb2edd1db94e/src/storyboard/transcript-pass.js#L278-L297)

选择已获字幕或显式记录不可转写。

<details>
<summary>查看原文（20行）</summary>

```text
    if (subtitle) {
      transcriptInfo = {
        segments: subtitle,
        source: 'subtitle',
        // 站点那份被判为别人的时，这里只剩内嵌轨 —— **不能写成 site-cc**
        // （否则清单说"这份是站点 AI 字幕"，而它其实是内嵌轨，又是一次静默说谎）
        model: (remote?.ok && !siteRejected) ? `site-cc${remote.lang ? `:${remote.lang}` : ''}` : 'embedded',
      };
    } else if (!willTranscribe()) {
      // 压根不会转写（云端没配 key）—— 跟"跑了但没听懂"是两码事。
      // 旧代码走的是 withCache → null 空壳 → asr.empty → 'asr-empty'，清单于是写
      // "ASR ran and found no speech here"，一个字都没听过却说"这片子没人说话"。
      /**
       * 站点字幕被判为"不是这条片子的"、又没有内嵌轨 —— **这一档必须自己说话**（issue #99）。
       * 写 `no-key` 会把人引去配 ASR，而配了也解决不了"站点给了别人字幕"这件事。
       */
      transcriptInfo = siteRejected
        ? { segments: [], source: 'subtitle-mismatch', reason: 'site-subtitles-wrong-video' }
        : { segments: [], ...subtitleMissSource({ remote, willTranscribe: false }) };
    } else {
```

</details>

**依据 7 · 源码核查**：[src/storyboard/transcript-pass.js:318-350](https://github.com/SAOS-3624/dsh-video-storyboard/blob/aaa5aa7c5ee607591fdddf787e66bb2edd1db94e/src/storyboard/transcript-pass.js#L318-L350)

匹配缓存后才从 Host 与 HTTP 二选一。

<details>
<summary>查看原文（33行）</summary>

```text
        // **先看按片缓存**：只要已有一段完整覆盖这个窗口，就直接切出来用。
        // 这一层和上面的 cacheKey 不重复：那个键含窗口，zoom 到已转写段里的 20 秒会 miss；
        // 这里存的是绝对时间，覆盖住就给，不再把同一段语音转第二遍。
        const covered = cache
          ? await cachedTranscript(input, { from: winStart, to: winStart + winDur, backend: asrBackend })
            .catch(() => null)
          : null;
        // 本地 ASR 可能要临时拉起（用完就停）—— 只在 asr.json 配了 manage.start 时才托管。
        // 命中按片缓存时**不拉起**：省一次模型加载，也不会白占几 GB。
        if (!covered && !hostAsr) {
          // `spawnImpl` 不要在这里传：这个文件从来没导入过 spawn，
          // 传 `spawnImpl: spawn` 等于每跑一次就 ReferenceError 一次，被下面的 catch 吞成
          // "asr-failed · spawn is not defined" —— 转写于是永远是空的。默认值在 asr-lifecycle 里。
          asrLife = await ensureAsr({ baseUrl: asrCfg.baseUrl, config: asrCfg })
            .catch((e) => { if (process.env.DSH_ASR_DEBUG) console.error('[asr-lifecycle]', e.message); return null; });
        }
        // 记下 ASR 花了几秒：清单要报"这次转写花了 3 分 12 秒 / 命中缓存 0 秒"。
        // 只报 CPU 秒数没有意义（用户原话：成本该报成"图数×token + ASR 秒数"）。
        const asrStart = Date.now();
        const asr = covered
          ? { segments: covered.segments, empty: covered.segments.length === 0, cached: true }
          : await withCache(asrCacheKey, () => (hostAsr
            ? hostAsr({
              input, ffmpegPath, start: winStart, end: winStart + winDur,
              silences, maxChunk: asrMaxChunk, language: asrCfg.language,
            })
            : transcribeLong({
              input, ffmpegPath, start: winStart, end: winStart + winDur,
              // apiKey 必须传：否则关掉 ASR 只能靠"没 key"，而本机服务不需要 key
              silences, maxChunk: asrMaxChunk, apiKey: asrKey,
              // 显式传解析后的值：不传的话 transcribe 会再解析一次，键和实参可能不是同一份
              hotwords: asrHotwords, language: asrCfg.language,
            })), { enabled: cache });
```

</details>

**依据 8 · 源码核查**：[src/storyboard/transcript-pass.js:364-392](https://github.com/SAOS-3624/dsh-video-storyboard/blob/aaa5aa7c5ee607591fdddf787e66bb2edd1db94e/src/storyboard/transcript-pass.js#L364-L392)

空结果、失败、无音轨和关闭均留出状态。

<details>
<summary>查看原文（29行）</summary>

```text
          transcriptInfo = {
            ...(replaced > 0 ? { termsFixed: replaced } : {}),
            ...asr,
            // 空结果（整片纯音乐 / 服务在跑但没听到话）不该自称 asr —— 见 PR #3。
            // "没配 key 所以没跑" 已经在上面被 willTranscribe() 分流成 no-key，走不到这里。
            source: asr.empty || fixed.length === 0 ? 'asr-empty' : 'asr',
            segments: fixed,
            suspect: dropped.length,
            suspectDetail: dropped.slice(0, 3).map((d) => ({
              from: +d.from.toFixed(2), to: +d.to.toFixed(2),
              charsPerSec: d.charsPerSec, reason: d.reason,
            })),
          };
        }
      } catch (error) {
        transcriptInfo = {
          segments: [],
          source: 'asr-failed',
          // 把真实原因带出来 —— 只写 "ASR call failed" 会让每次故障都得重新猜
          error: `${explainFetchError(error).slice(0, 300)}  [${hostAsr ? 'host speechToText' : describeAsrTarget()}]`,
        };
      }
    }
  } else if (transcript !== 'off' && !info.hasAudio) {
    transcriptInfo = { segments: [], source: 'no-audio' };
  } else if (transcript === 'off') {
    // **主动关掉**也要有自己的标签。旧版这里什么都不留，清单于是和"没字幕轨、ASR 没跑成"
    // 长得一模一样，模型只能猜"这片子是不是没人说话"。
    transcriptInfo = { segments: [], source: 'off' };
```

</details>

**依据 9 · 源码核查**：[src/storyboard/host-asr.js:125-142](https://github.com/SAOS-3624/dsh-video-storyboard/blob/aaa5aa7c5ee607591fdddf787e66bb2edd1db94e/src/storyboard/host-asr.js#L125-L142)

宿主能力探测及实际提供方选择与准备。

<details>
<summary>查看原文（18行）</summary>

```text
  let service = null;
  try {
    service = ctx?.get?.('speechToText') ?? null;
  } catch {
    service = null;
  }
  if (!service || typeof service.resolve !== 'function' || typeof service.transcribe !== 'function') {
    return null;
  }

  return async function transcribeViaHost({
    input, ffmpegPath = DEFAULT_FFMPEG, start = 0, end,
    silences = [], maxChunk = MAX_HOST_CHUNK, language = 'zh', timeoutMs = 180_000,
  } = {}) {
    if (!(end > start)) throw new RangeError('end must be greater than start');
    const providerId = await ensureHostReady(service, timeoutMs);
    const windows = chunkWindows({
      start, end, silences, maxChunk: Math.min(Number(maxChunk) || MAX_HOST_CHUNK, MAX_HOST_CHUNK),
```

</details>

**依据 10 · 源码核查**：[src/storyboard/host-asr.js:154-159](https://github.com/SAOS-3624/dsh-video-storyboard/blob/aaa5aa7c5ee607591fdddf787e66bb2edd1db94e/src/storyboard/host-asr.js#L154-L159)

把实际抽取的音频交给宿主提供方。

```text
      // 管道 WAV 的两个头字段回填不了 → 在这里补齐，否则宿主直接拒收（见 canonicalizeWav）
      const audio = canonicalizeWav(stdout);
      if (audio.length < 1024) continue;
      const spec = service.resolve({ audio: new Uint8Array(audio), language, ...(providerId ? { providerId } : {}) });
      // 宿主 provider 的 transcribe 需要显式 signal；单次超时由这里的 timeout 管。
      const result = await service.transcribe(spec, AbortSignal.timeout(timeoutMs));
```

**依据 11 · 源码核查**：[src/storyboard/asr.js:85-106](https://github.com/SAOS-3624/dsh-video-storyboard/blob/aaa5aa7c5ee607591fdddf787e66bb2edd1db94e/src/storyboard/asr.js#L85-L106)

HTTP ASR 受本地或远端地址、启用与密钥控制。

<details>
<summary>查看原文（22行）</summary>

```text
/** 云端（非本机）且没给 key —— 这一种情况才必然跳过。`transcribe()` 的门就是这一句。 */
export function needsCloudKey(baseUrl, key) {
  return !key && !isLoopback(baseUrl);
}

/** 这次调用实际会用的 key：undefined = 走 env / asr.json；显式值（含 null / ''）= 调用方说了算。 */
export function effectiveAsrKey(cfg = ASR_DEFAULTS, apiKey) {
  return apiKey === undefined
    ? cleanEnvValue(process.env[cfg.keyEnv]) || cfg.fileKey
    : apiKey;
}

/**
 * 这次调用会不会真的转写。
 *
 * 判据不能只看"有没有 key"：0.4.1 起本机服务（127.0.0.1 / localhost / [::1] / 0.0.0.0）按设计
 * **不需要 key**，只看 key 就会把"本机 ASR 正在跑"误判成"没配 → 不会转写"。所以必须和
 * `transcribe()` 的门用同一句话，否则清单与实际行为会朝反方向偏差。
 */
export function canTranscribe(cfg = ASR_DEFAULTS, apiKey) {
  if (cfg.enabled === false) return false;
  return !needsCloudKey(cfg.baseUrl, effectiveAsrKey(cfg, apiKey));
```

</details>

**依据 12 · 源码核查**：[src/storyboard/asr.js:267-283](https://github.com/SAOS-3624/dsh-video-storyboard/blob/aaa5aa7c5ee607591fdddf787e66bb2edd1db94e/src/storyboard/asr.js#L267-L283)

音频封装发送到配置的 HTTP 地址。

<details>
<summary>查看原文（17行）</summary>

```text
  const form = new FormData();
  form.append('file', new Blob([stdout], { type: 'audio/wav' }), 'audio.wav');
  form.append('model', model);
  form.append('response_format', 'verbose_json');
  // 热词：专治同音字（实测"像差"会被识别成"相差"）。服务端不认识这个字段时会忽略，不会报错。
  if (hotwords) form.append('hotword', hotwords);
  if (language) form.append('language', language);

  const res = await fetch(`${baseUrl.replace(/\/$/, '')}/audio/transcriptions`, {
    method: 'POST',
    headers: key ? { Authorization: `Bearer ${key}` } : {},
    body: form,
    signal: AbortSignal.timeout(timeoutMs),
  });
  if (!res.ok) {
    const body = await res.text().catch(() => '');
    throw new Error(`ASR ${res.status}: ${body.slice(0, 200)}`);
```

</details>

**依据 13 · 源码核查**：[src/storyboard/pipeline.js:1553-1579](https://github.com/SAOS-3624/dsh-video-storyboard/blob/aaa5aa7c5ee607591fdddf787e66bb2edd1db94e/src/storyboard/pipeline.js#L1553-L1579)

结果带窗口、扫描降级及字幕来源和错误范围。

<details>
<summary>查看原文（27行）</summary>

```text
    window: { from: winStart, to: winStart + winDur, duration: winDur },
    cuts,
    summary: scan.summary,
    threshold: scan.threshold,
    ...(scan.degraded ? { degraded: scan.degraded } : {}),
    cached: Boolean(scan.cached),
    ...(sourceInfo ? { source: sourceInfo } : {}),
    ...(refinedBursts.length ? { refinedBursts } : {}),
    ...(fallbacks > 0 ? { frameFallbacks: fallbacks } : {}),
    audio: stripAudio
      ? { ...stripAudio, summary: describeAudio(stripAudio, winDur) }
      : null,
    transcript: transcriptInfo
      ? { source: transcriptInfo.source, model: transcriptInfo.model ?? null,
        segments: relSegments.length,
        chars: transcriptChars,
        charsPerSec: +(transcriptChars / Math.max(1, winDur)).toFixed(2),
        ...(suspectInjection.length ? { suspectInjection } : {}),
        ...(transcriptInfo.chunks ? { chunks: transcriptInfo.chunks } : {}),
        ...(transcriptInfo.suspect ? {
          suspect: transcriptInfo.suspect, suspectDetail: transcriptInfo.suspectDetail,
        } : {}),
        ...(transcriptInfo.termsFixed ? { termsFixed: transcriptInfo.termsFixed } : {}),
        ...(textInSilence ? { textInSilence } : {}),
        ...(asrSeconds !== null ? { asrSeconds, asrCached: asrCached === true } : {}),
        ...(transcriptInfo.error ? { error: transcriptInfo.error } : {}) }
      : null,
```

</details>

#### 缺口

- 没有验证实际模型附件处理、授权源下载、ASR 后端或时间对齐误差。
  **影响**：不能用于隐私材料或逐字字幕承诺。
  **进一步探讨**：使用本地合成片段和已有字幕检查相同窗口的引用精度。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 在什么输入上比固定间隔截图值得尝试？

**研究主题**：效果与总成本、采用判断、新假设与验证

#### 完整回答

仅用无敏信息的合成短片，安排五个已知切点、一个持续镜头内的小动作和可对齐文本。选择关闭转写（不给字幕文件）或提供合成字幕文件两个可区分的场景。这里只确认分镜和放大的字幕处理开关，未实测宿主、图像附件或独立工具的联网行为。人工基线按固定间隔取帧；插件先给总体分镜，再对可疑窗口放大。成功要求每个引用可返回原片、目标动作能被发现、字幕来源清楚。分别记宿主与 ffmpeg 的准备时间、CPU、图像发送量、模型或识别花费及复查错引。可测在时间索引加入对单镜头内变化的置信提示，对比现有降级和局部放大；若误引不减或仅靠更多截图弥补，假设推翻。

#### 证据与依据

**依据 1 · 源码核查**：[src/storyboard/pipeline.js:1553-1582](https://github.com/SAOS-3624/dsh-video-storyboard/blob/aaa5aa7c5ee607591fdddf787e66bb2edd1db94e/src/storyboard/pipeline.js#L1553-L1582)

清单已有时间窗、降级、字幕值和图像，形成对照基线。

<details>
<summary>查看原文（30行）</summary>

```text
    window: { from: winStart, to: winStart + winDur, duration: winDur },
    cuts,
    summary: scan.summary,
    threshold: scan.threshold,
    ...(scan.degraded ? { degraded: scan.degraded } : {}),
    cached: Boolean(scan.cached),
    ...(sourceInfo ? { source: sourceInfo } : {}),
    ...(refinedBursts.length ? { refinedBursts } : {}),
    ...(fallbacks > 0 ? { frameFallbacks: fallbacks } : {}),
    audio: stripAudio
      ? { ...stripAudio, summary: describeAudio(stripAudio, winDur) }
      : null,
    transcript: transcriptInfo
      ? { source: transcriptInfo.source, model: transcriptInfo.model ?? null,
        segments: relSegments.length,
        chars: transcriptChars,
        charsPerSec: +(transcriptChars / Math.max(1, winDur)).toFixed(2),
        ...(suspectInjection.length ? { suspectInjection } : {}),
        ...(transcriptInfo.chunks ? { chunks: transcriptInfo.chunks } : {}),
        ...(transcriptInfo.suspect ? {
          suspect: transcriptInfo.suspect, suspectDetail: transcriptInfo.suspectDetail,
        } : {}),
        ...(transcriptInfo.termsFixed ? { termsFixed: transcriptInfo.termsFixed } : {}),
        ...(textInSilence ? { textInSilence } : {}),
        ...(asrSeconds !== null ? { asrSeconds, asrCached: asrCached === true } : {}),
        ...(transcriptInfo.error ? { error: transcriptInfo.error } : {}) }
      : null,
    plan: planInfo,
    sheets: out,
    totalDuration,
```

</details>

**依据 2 · 源码核查**：[src/tools/zoom.js:55-59](https://github.com/SAOS-3624/dsh-video-storyboard/blob/aaa5aa7c5ee607591fdddf787e66bb2edd1db94e/src/tools/zoom.js#L55-L59)

局部放大单独返回图片及索引。

```text
  const result = await runWithHost(ctx, { ...opts, frameSource });
  return {
    images: await attachSheetImages(ctx, result),
    text: formatForDetail(result, { detail: args.detail ?? 'med' }),
  };
```

#### 缺口

- 未得到量化的引用质量、CPU 耗用和模型单次成本。
  **影响**：不能宣称比固定抽帧更省。
  **进一步探讨**：固定一批源片、抽样规则和模型后记录每个合格引用的端到端成本。

[返回分类](../../views/categories/CONTENT-CREATION.md) · [返回首页](../../../README.md)
