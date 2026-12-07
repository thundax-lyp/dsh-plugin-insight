# Bili Watch

[返回分类](../../views/categories/RESEARCH-KNOWLEDGE.md) · [返回首页](../../../README.md)

源码版本：[2458993](https://github.com/Sacredbluedragon/dsh-bili-watch/tree/2458993729a51d9198d7a7f8ff03ee3eb62867e3)

<!-- BEGIN META -->
[![GitHub ★ 22](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=22&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/Sacredbluedragon/dsh-bili-watch) [![npm 30d 12,897](https://img.shields.io/static/v1?label=npm+30d&message=12%2C897&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-bili-watch) [![最新发布 2026-12-01](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-01&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-bili-watch)
<!-- END META -->

> **功能**：DSH Host 工具衔接视频提取子流程与结构化回执，Web 提供设置。

> **亮点**：工具从同一命令入口调输出流程，字幕优先、缺失可尝试转写与画面识别，保留来源和时间信息。[Q01](#research-q01)

> **主要限制**：回执失败时有明确错误前缀，不把错误说明当视频。[Q02](#research-q02)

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
  - [Q01 · 读到的文字能否判断来自哪一级？](#detail-section-11)
  - [Q02 · 全链失败或超限输出会怎样？](#detail-section-12)
  - [Q03 · 什么时候这套方式能减少重复看全片？](#detail-section-13)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：经常研读获准教程视频的开发者，希望核实内容对应哪一段，并减少无字幕时手工定位时间。

本人观看原视频并查人工或平台字幕，然后把主要片段记录到会话。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 模型工具 | 素材文字与来源 | 已获准材料及环境 |
| 界面 | 配置和诊断 | 兼容宿主 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失时 |
| --- | --- | --- | --- |
| 目标版本 DSH 与插件入口 | 是 | DSH Host 工具衔接视频提取子流程与结构化回执，Web 提供设置。 | 用原路径 |
| 隔离测试资料 | 验证需要 | 约束观察与变更范围 | 保持观察结论为待证 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 确定基准 | 本人观看原视频并查人工或平台字幕，然后把主要片段记录到会话。 | 确认原状态 |
| 检查代表路径 | 有重复视频资料核对任务的开发者可用自制短片测试。 | 转写来源和粗略时间信息。 |
| 对照和恢复 | 用合成片段对照两条解析来源和完整原件。 | 不能靠简短回执认定内容完整。 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次 | 合成片与兼容 DSH | 核提取来源 | 时间未知 |
| 持续 | 本机处理资源和缓存 | 复核精度 | 超限未测 |
| 恢复 | 原视频 | 人工回现有片段 | 时间未知 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 现有能力 | 工具从同一命令入口调输出流程，字幕优先、缺失可尝试转写与画面识别，保留来源和时间信息。 | 不能靠简短回执认定内容完整。 |
| 假设目标 | 未验证假设：有来源和时间标记可减少人工定位。 | 尚无样本准确率、硬件资源和人工复核耗时。 |

> **思考**：回执失败时有明确错误前缀，不把错误说明当视频。[Q02](#research-q02)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：工具从同一命令入口调输出流程，字幕优先、缺失可尝试转写与画面识别，保留来源和时间信息。[Q01](#research-q01)

输出预算与错误回执、取消条件。 回执失败时有明确错误前缀，不把错误说明当视频。

<a id="detail-section-5"></a>

### 1.4 主要限制

回执失败时有明确错误前缀，不把错误说明当视频。[Q02](#research-q02)

<a id="detail-section-6"></a>

### 1.5 使用建议

有重复视频资料核对任务的开发者可用自制短片测试。相比定位整段原片，回执会显示提取来源。来源混淆或失败时回原视频。[Q03](#research-q03)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

已确认固定源码中的接线、处理条件和范围，实际运行及采用效果未验证。

- 已检查：作者 README、包清单、源码路径 cordis.patch.yml、index.js、client.js、README.md、tools/look.mjs 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定源码；未访问平台、账户、网络或运行音视频。
- 下一步：用合成片段对照两条解析来源和完整原件。

**分析版本**

- **仓库**：[Sacredbluedragon/dsh-bili-watch](https://github.com/Sacredbluedragon/dsh-bili-watch)
- **版本号**：0.4.23（[固定提交 2458993](https://github.com/Sacredbluedragon/dsh-bili-watch/tree/2458993729a51d9198d7a7f8ff03ee3eb62867e3)）
- **版本日期**：2026-12-01（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

未验证假设：有来源和时间标记可减少人工定位。[Q03](#research-q03)

用合成片段对照两条解析来源和完整原件。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .js | source | 3 | 5451 | 3828 | 1487 | — |
| .mjs | source | 49 | 34040 | 22549 | 10265 | — |
| .md | source | 2 | 559 | — | — | 9240 |
| .mjs | example | 150 | 18893 | 15271 | 2640 | — |
| .cjs | example | 1 | 22 | 18 | 5 | — |
| .md | example | 1 | 96 | — | — | 3973 |

</details>

**活跃度**

[![Issue 未关闭 2](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=2&color=737b86&logo=github)](https://github.com/Sacredbluedragon/dsh-bili-watch/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 6](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=6&color=737b86&logo=github)](https://github.com/Sacredbluedragon/dsh-bili-watch/issues?q=is%3Aissue+created%3A2026-11-07T06%3A43%3A32.995Z..2026-12-07T06%3A43%3A32.995Z) [![近30天关闭 6](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=6&color=737b86&logo=github)](https://github.com/Sacredbluedragon/dsh-bili-watch/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-07T06%3A43%3A32.995Z..2026-12-07T06%3A43%3A32.995Z)



统计日期：2026-12-07。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：合成视频用于每周资料速读时，能否把口播、画面文字及失败回执各自标明？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 读到的文字能否判断来自哪一级？

**研究主题**：场景与需求、贡献与相对优势、功能与机制

#### 完整回答

工具从同一命令入口调输出流程，字幕优先、缺失可尝试转写与画面识别，保留来源和时间信息。合格的合成样本同时放已知口播与不同的画面文字，要求回执明确区分两个源并可回原片段。

#### 证据与依据

**依据 1 · 源码核查**：[cordis.patch.yml:5-7](https://github.com/Sacredbluedragon/dsh-bili-watch/blob/2458993729a51d9198d7a7f8ff03ee3eb62867e3/cordis.patch.yml#L5-L7)

挂载 DSH Host。

```text
- insert:
    - id: dsh-bili-watch
      name: dsh-bili-watch
```

**依据 2 · 源码核查**：[index.js:2780-2787](https://github.com/Sacredbluedragon/dsh-bili-watch/blob/2458993729a51d9198d7a7f8ff03ee3eb62867e3/index.js#L2780-L2787)

确有模型工具注册。

```text
function registerTool(ctx) {
  // ② 同名工具：模型可调，需要看视频时自己来，不依赖用户敲命令
  //    必须用 defineTool 包一层：ctx.tools.register 收的是编译好的 tool 对象，
  //    直接传 options 会让发往模型的 parameters 变成 null（报 INVALID_REQUEST: schema must be type "object"）。
  const toolsSvc = (() => { try { return ctx.get?.('tools') } catch { return null } })()
  if (defineTool && toolsSvc?.register) {
  toolsSvc.register(defineTool({
    name: 'bili_watch',
```

**依据 3 · 源码核查**：[index.js:3373-3380](https://github.com/Sacredbluedragon/dsh-bili-watch/blob/2458993729a51d9198d7a7f8ff03ee3eb62867e3/index.js#L3373-L3380)

命令、工具和面板路由统一接入。

```text
function apply(ctx) {
  bootCache(ctx)
  registerSlashCommand(ctx)
  registerAutoHint(ctx)
  registerTool(ctx)
  return registerPanelRoute(ctx)
}

```

**依据 4 · 源码核查**：[client.js:1924-1941](https://github.com/Sacredbluedragon/dsh-bili-watch/blob/2458993729a51d9198d7a7f8ff03ee3eb62867e3/client.js#L1924-L1941)

客户端设置和入口。

<details>
<summary>查看原文（18行）</summary>

```text

        // ① 插件详情页配置区（原有）
        slots.inject('plugins.bundle.config', () => slots.register(
          { name: 'plugins.bundle.config', key: PKG },
          Panel,
        ))

        // ② 启用指引（用户从插件列表点「启用」后渲染）
        slots.inject('plugins.bundle.activation', () => slots.register(
          { name: 'plugins.bundle.activation', key: PKG },
          ActivationGuide,
        ))

        // ③ 缺依赖横幅（全页浮层）
        slots.inject('shell.overlay', () => slots.register(
          { name: 'shell.overlay', id: 'bili-watch.overlay' },
          OverlayBanner,
        ))
```

</details>

**依据 5 · 作者声明**：[README.md:21-32](https://github.com/Sacredbluedragon/dsh-bili-watch/blob/2458993729a51d9198d7a7f8ff03ee3eb62867e3/README.md#L21-L32)

作者描述多级降级。

<details>
<summary>查看原文（12行）</summary>

```text
## 一条链接进来之后

![一条链接进来之后](docs/workflow.png)

输入链接后，按成本从低到高依次尝试：官方字幕、本地转写、画面文字识别。官方字幕可直接返回；没有字幕时才进行本地转写；音轨也不可用时才逐帧识别画面文字。哪一级没成都会记在输出的「来源」行，不会把截图的字当成台词。

想改代码、想知道模块怎么分层，见文末[「模块架构」](#模块架构)。

## 特性

- 支持 `b23.tv` 短链、BV 号、av 号及通用 URL（经 yt-dlp）
- 降级链：AI 字幕 → 本地 ASR → 抽帧 OCR → 读图，四级全 miss 时退出码为 1
```

</details>

**依据 6 · 源码核查**：[tools/look.mjs:3330-3342](https://github.com/Sacredbluedragon/dsh-bili-watch/blob/2458993729a51d9198d7a7f8ff03ee3eb62867e3/tools/look.mjs#L3330-L3342)

转写来源和粗略时间信息。

<details>
<summary>查看原文（13行）</summary>

```text
        const asrBait = baitSignals(a.text, v, credibility(v, a.text))
        if (asrBait.suspect) {
          track(`[track] ⚠ 转写可疑：${asrBait.reasons.join('；')}（机器转写本来就可能听错，要看画面加 --verify 再跑一次）`)
        }
        if (emitText(opts, {
          video: videoMeta(bv, v),
          source: 'asr',
          timeline: { exact: false, source: 'asr-estimate', note: '无官方时间戳；按标点与字数估算' },
          text: a.text,
        })) {
          done()
          return
        }
```

</details>

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 全链失败或超限输出会怎样？

**研究主题**：缺陷与关键质疑、依赖、兼容与流程、工程质量与复用

#### 完整回答

回执失败时有明确错误前缀，不把错误说明当视频。作者指出字幕及本机替代路径对权限、媒体或计算有独立要求。四级均无结果时标失败；长回执可能落盘，需要额外核对可读路径。OCR 内容与口播不可互换，分析只用自制媒体，不访问账户或平台。

#### 证据与依据

**依据 1 · 源码核查**：[index.js:2905-2924](https://github.com/Sacredbluedragon/dsh-bili-watch/blob/2458993729a51d9198d7a7f8ff03ee3eb62867e3/index.js#L2905-L2924)

输出预算与错误回执、取消条件。

<details>
<summary>查看原文（20行）</summary>

```text
      render: (args, value) => {
        const s = String(value?.text ?? '')
        // 失败要把 ok 说出来，否则模型会把错误提示当成视频内容（2026-10-26 T31-1）
        const head = value?.ok === false ? '⚠ 本次调用失败（ok=false），下面是错误信息，不是视频内容。' + String.fromCharCode(10) : ''
        // 渲染层只负责「呈现」，不负责「预算」——这是 0.4.20（2026-11-28）最小修复后的分工：
        //   ① 呈现：原样呈现 execute 返回的 text（head + s），单块 type=text，不改一字、不截断、
        //      不补任何句子；传入正文自己写了「已截断…路径」或提到文件路径也照原样给（C539 返修）。
        //   ② 失败前缀：value.ok===false 时加一行 ⚠ 前缀，防止模型把错误提示当成视频内容（T31-1）。
        //   ③ 预算在宿主层 trimForModel：按 toolTextCap/toolHead 夹紧回执字数、超限落盘
        //      <tag>.<ts>.tool.txt，并把「全文已存：<路径>」的续读路径写进 text 本身——所以这里
        //      看到的 text 可能已含路径，照原样呈现即可，绝不自己编路径或截断（旧二次截断已删）。
        return [{ type: 'text', text: head + s }]
      },
    },
    execute: async (args, execCtx) => {
      try {
      // 14-7：模型取消这次工具调用时，把 abort signal 透传到看视频的子进程，1 秒内杀掉
      const signal = execCtx?.signal || null
      const extra = []
      extra.push('--quiet') // B33：工具层所有命令走 clean stdout（look.mjs 侧解析 --quiet）
```

</details>

**依据 2 · 源码核查**：[tools/look.mjs:3488-3506](https://github.com/Sacredbluedragon/dsh-bili-watch/blob/2458993729a51d9198d7a7f8ff03ee3eb62867e3/tools/look.mjs#L3488-L3506)

全缺失时回报明确失败。

<details>
<summary>查看原文（19行）</summary>

```text
  // T37f-D：四级链全 miss 是失败不是「空成功」——ok:false + 退出码 1；保留 ok/reason，note 只讲可执行下一步。
  if (emitText(opts, {
    ok: false,
    video: videoMeta(bv, v),
    source: 'vision',
    timeline: { exact: false, source: 'frames-for-vision' },
    text: null,
    empty: true,
    reason: 'no-subtitle-no-asr-no-ocr',
    note,
    nextStep,
  })) { process.exitCode = 1; return }
  // N05-B3（2026-10-27 改）：全 miss 在 text 模式同样是失败。原来只有 json/md（emitText 命中上面那个 if）
  //   才置退出码，text 模式一路 rc=0，工具层据此判 ok=true，把「没有文本」当成成功返回。
  //   帧目录照样抽出来交给模型读图，但退出码必须说清楚这次没拿到文字。
  process.exitCode = 1
  // 纯文本出口盲区：emitText 对 text/txt/srt 返回 false，note 不进 stdout；这里绕过 say 直写
  //   stderr 固定段（工具层恒带 --quiet，say 在 --quiet 下虽走 stderr，但直写 console.error 不经过
  //   任何静默判断）。指引必须在「转入抽帧」之前打出，避免被后续帧目录输出挤掉。
```

</details>

#### 缺口

- 真实字幕覆盖、错误率与转写资源没有实测。
  **影响**：不应把来源未确定的文字当引文。
  **进一步探讨**：在自有短视频准备可对照文字、混淆来源和全失败样本。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 什么时候这套方式能减少重复看全片？

**研究主题**：效果与总成本、新假设与验证、采用判断

#### 完整回答

未验证假设：有来源和时间标记可减少人工定位。首次准备自制样本和兼容组件；持续复核文字准确、缓存保留和来源错误；失败回原片人工核对。分别测首次准备、每次耗时、恢复和转写资源，均未执行。

#### 证据与依据

**依据 1 · 源码核查**：[index.js:2905-2916](https://github.com/Sacredbluedragon/dsh-bili-watch/blob/2458993729a51d9198d7a7f8ff03ee3eb62867e3/index.js#L2905-L2916)

截断与回执处理。

<details>
<summary>查看原文（12行）</summary>

```text
      render: (args, value) => {
        const s = String(value?.text ?? '')
        // 失败要把 ok 说出来，否则模型会把错误提示当成视频内容（2026-10-26 T31-1）
        const head = value?.ok === false ? '⚠ 本次调用失败（ok=false），下面是错误信息，不是视频内容。' + String.fromCharCode(10) : ''
        // 渲染层只负责「呈现」，不负责「预算」——这是 0.4.20（2026-11-28）最小修复后的分工：
        //   ① 呈现：原样呈现 execute 返回的 text（head + s），单块 type=text，不改一字、不截断、
        //      不补任何句子；传入正文自己写了「已截断…路径」或提到文件路径也照原样给（C539 返修）。
        //   ② 失败前缀：value.ok===false 时加一行 ⚠ 前缀，防止模型把错误提示当成视频内容（T31-1）。
        //   ③ 预算在宿主层 trimForModel：按 toolTextCap/toolHead 夹紧回执字数、超限落盘
        //      <tag>.<ts>.tool.txt，并把「全文已存：<路径>」的续读路径写进 text 本身——所以这里
        //      看到的 text 可能已含路径，照原样呈现即可，绝不自己编路径或截断（旧二次截断已删）。
        return [{ type: 'text', text: head + s }]
```

</details>

**依据 2 · 源码核查**：[tools/look.mjs:3330-3342](https://github.com/Sacredbluedragon/dsh-bili-watch/blob/2458993729a51d9198d7a7f8ff03ee3eb62867e3/tools/look.mjs#L3330-L3342)

粗略时间范围供人工定位。

<details>
<summary>查看原文（13行）</summary>

```text
        const asrBait = baitSignals(a.text, v, credibility(v, a.text))
        if (asrBait.suspect) {
          track(`[track] ⚠ 转写可疑：${asrBait.reasons.join('；')}（机器转写本来就可能听错，要看画面加 --verify 再跑一次）`)
        }
        if (emitText(opts, {
          video: videoMeta(bv, v),
          source: 'asr',
          timeline: { exact: false, source: 'asr-estimate', note: '无官方时间戳；按标点与字数估算' },
          text: a.text,
        })) {
          done()
          return
        }
```

</details>

#### 缺口

- 尚无样本准确率、硬件资源和人工复核耗时。
  **影响**：不能靠简短回执认定内容完整。
  **进一步探讨**：用合成片段对照两条解析来源和完整原件。

[返回分类](../../views/categories/RESEARCH-KNOWLEDGE.md) · [返回首页](../../../README.md)
