# DSH See Now

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)

源码版本：[bd4e4ab](https://github.com/SAOS-3624/dsh-see-now/tree/bd4e4ab001112f27318b920c5e7e779d99538be9)

<!-- BEGIN META -->
[![GitHub ★ 841](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=841&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/SAOS-3624/dsh-see-now) [![npm 30d 40,140](https://img.shields.io/static/v1?label=npm+30d&message=40%2C140&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-see-now) [![最新发布 2026-11-25](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-25&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-see-now)
<!-- END META -->

> **功能**：将屏幕、窗口或本机 OBS 视频的关键画面作为附件送入 DSH 会话。

> **亮点**：本机 OBS 来源把已选视频输出接入宿主取帧，并保留可见状态。[Q01](#research-q01) [Q02](#research-q02)

> **主要限制**：停止与持久禁用不同，附加在旧会话的图像也需要独立核对。[Q03](#research-q03)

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
  - [Q01 · 本机 OBS 来源给原来的选帧任务增加什么？](#detail-section-11)
  - [Q02 · 等待、断流、显式重开为何必须区分？](#detail-section-12)
  - [Q03 · 关闭与不同来源的音视频边界是什么？](#detail-section-13)
  - [Q04 · 怎样验收节省时间而不增加误采集？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：需要多次观察应用变化的操作者可从已选的本机画面获得会话附件。[Q01](#research-q01)

手工截图并在需要时明确附到 DSH 会话。[Q04](#research-q04)

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

**能力**

| 能力 | 主要用途 | 边界 |
| --- | --- | --- |
| 本机 OBS 视频 | 供取帧 | 实时来源、视频轨、需实际到帧 |
| 整体关闭 | 停止观察 | 核对落盘与旧附件 |
| Linux portal | 接系统画面 | 需要门户权限和工具依赖 |

**流程与依赖**

| 条件 | 是否必需 | 用途 | 缺失时 |
| --- | --- | --- | --- |
| DSH 和附件服务 | 需要 | 工具与图像 | 无法交付帧 |
| OBS 和 FFmpeg | 本机来源需要 | 接到视频轨 | 等待或失败 |

| 阶段 | 操作 | 成功判据 |
| --- | --- | --- |
| 输入 | 只选择有标记的演示场景 | 状态与实际来源一致 |
| 断开 | 停推流或手动停止 | 状态准确且无越界帧 |
| 退出 | 关闭总开关并回到截图 | 重启后仍按预期 |

**效果与成本**

| 阶段 | 现金和资源 | 人工 | 未知 |
| --- | --- | --- | --- |
| 首次 | 本机程序和模型 | 检查配置 | 时延未测 |
| 持续 | 解码与视觉模型 | 观察状态 | 词元未测 |
| 退出 | 保留手工截图 | 核对残留 | 历史范围须读 |

| 效果 | 已有证据 | 待验 |
| --- | --- | --- |
| 来源控制 | 本机来源声明 | 真实输入范围 |
| 断流 | 代码分支 | 实际反应时间 |
| 退出 | 停止与关闭分支 | 持续禁用 |

> **思考**：停止与持久禁用不同，附加在旧会话的图像也需要独立核对。[Q03](#research-q03)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：本机 OBS 来源把已选视频输出接入宿主取帧，并保留可见状态。[Q01](#research-q01) [Q02](#research-q02)

将源头、宿主捕获、模型附件和用户退出分别验收。[Q02](#research-q02) [Q03](#research-q03)

<a id="detail-section-5"></a>

### 1.4 主要限制

停止与持久禁用不同，附加在旧会话的图像也需要独立核对。[Q03](#research-q03)

<a id="detail-section-6"></a>

### 1.5 使用建议

先用标记视频核对来源、实际画面和退出，再决定是否保留自动观察。[Q04](#research-q04)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定源码确认装配与 RTMP 状态，OBS、DSH 和模型均未实际运行。

- 已检查：作者 README、包清单、源码路径 src/capture.js、src/index.js、src/portal_stream.py、src/runner.js 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定 Host、FFmpeg 参数、runner 状态和 Linux portal 的相关调用路径。
- 下一步：仅执行静态读取和 Git 版本比较，未启动采集或模型。

**分析版本**

- **仓库**：[SAOS-3624/dsh-see-now](https://github.com/SAOS-3624/dsh-see-now)
- **版本号**：0.4.1（[固定提交 bd4e4ab](https://github.com/SAOS-3624/dsh-see-now/tree/bd4e4ab001112f27318b920c5e7e779d99538be9)）
- **版本日期**：2026-12-07（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

重复视觉观察可减少人工操作，但越界采集、漏关键帧或成本超出预算会推翻判断。[Q04](#research-q04)

仅执行静态读取和 Git 版本比较，未启动采集或模型。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 13 | 3393 | — | — | 48058 |
| .mjs | source | 16 | 2177 | 1532 | 451 | — |
| .js | source | 34 | 14979 | 8635 | 5685 | — |
| .mjs | example | 1 | 110 | 61 | 43 | — |
| .mjs | test | 72 | 9962 | 7590 | 1278 | — |

</details>

**活跃度**

[![Issue 未关闭 3](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=3&color=737b86&logo=github)](https://github.com/SAOS-3624/dsh-see-now/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 22](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=22&color=737b86&logo=github)](https://github.com/SAOS-3624/dsh-see-now/issues?q=is%3Aissue+created%3A2026-11-07T06%3A43%3A32.995Z..2026-12-07T06%3A43%3A32.995Z) [![近30天关闭 21](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=21&color=737b86&logo=github)](https://github.com/SAOS-3624/dsh-see-now/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-07T06%3A43%3A32.995Z..2026-12-07T06%3A43%3A32.995Z)



统计日期：2026-12-07。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：核对新增的本机视频来源怎样进入 DSH 的取帧链，断流和关停后能否确认实际采集范围。

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 本机 OBS 来源给原来的选帧任务增加什么？

**研究主题**：场景与需求、贡献与相对优势

#### 完整回答

需要跟进演示或应用里多次变化的 DSH 用户，可选 OBS 自行控制的画面后让工具做阶段观察，比人工逐张截图减少重复操作。新增来源允许本机端口作为 Host 入参，交给 FFmpeg 接收视频轨，仍由原有宿主附件链供模型读。只限定输入入口，不能推出任意本机软硬件能稳定推流；用户仍要确认 OBS 提供的是自己选中的画面。

#### 证据与依据

**依据 1 · 源码核查**：[src/index.js:74-89](https://github.com/SAOS-3624/dsh-see-now/blob/bd4e4ab001112f27318b920c5e7e779d99538be9/src/index.js#L74-L89)

来源解析限制 RTMP 为本机监听端口

<details>
<summary>查看原文（16行）</summary>

```text
 */
function srcOf(args) {
  const kind = args.source ? String(args.source).toLowerCase() : null;
  // `source:"portal"` 是 Linux 采集的调试别名（不写进工具说明，省常驻 token）：
  // 语义和 `source:"screen"` 完全一样，只是把引擎钉死在 portal、不再自动探测。
  if (kind === 'portal') return { src: { kind: 'screen', engine: 'portal' } };
  if (kind === 'rtmp') {
    const { port = 19350, url } = args;
    if (!Number.isInteger(port) || port < 1024 || port > 65535
      || url !== undefined || args.region != null) {
      return { src: null, error: 'RTMP 只接受本机监听端口（1024–65535），不接受 URL 或区域。', reason: 'bad-rtmp' };
    }
    return { src: { kind, listen: true, url: `rtmp://127.0.0.1:${port}/live/see-now` } };
  }
  const src = kind ? { kind } : null;
  if (src && kind === 'file') {
```

</details>

**依据 2 · 源码核查**：[src/capture.js:245-260](https://github.com/SAOS-3624/dsh-see-now/blob/bd4e4ab001112f27318b920c5e7e779d99538be9/src/capture.js#L245-L260)

视频轨映射并禁用音频

<details>
<summary>查看原文（16行）</summary>

```text
  // （实测：加上它、配上 -re，4 秒一个字节都不出；去掉立刻 57MB）。
  if (source?.kind !== 'file' && source?.kind !== 'rtmp') args.push('-fflags', 'nobuffer');
  if (source?.kind === 'rtmp') args.push('-analyzeduration', '500000', '-probesize', '32768');
  args.push('-flags', 'low_delay');
  if (source?.kind === 'obs' || source?.kind === 'camera') {
    args.push('-probesize', '32', '-analyzeduration', '0');
  }
  args.push(...sourceArgs(source, {
    engine, fps, platform,
    pixelFormat: source?.pixelFormat !== undefined
      ? source.pixelFormat
      : (platform === 'darwin' && source?.kind === 'screen' ? cachedFormat : null),
  }));
  if (source?.kind === 'rtmp') args.push('-map', '0:v:0');
  args.push('-an', '-sn');

```

</details>

**依据 3 · 源码核查**：[src/index.js:1853-1859](https://github.com/SAOS-3624/dsh-see-now/blob/bd4e4ab001112f27318b920c5e7e779d99538be9/src/index.js#L1853-L1859)

工具实际注册

```text
   * 现在只记一行，让已经注册的那一份继续工作。
   */
  try {
    disposers.push(ctx.tools.register(defineTool(toolObj)));
    // 注册成功要留一行：出问题时"加载失败"（有 plugin-error.log）和"装了两份、被去重"
    // 是两回事，没有这行只能靠猜。
    log(`已注册工具 ${TOOL_NAME}（v${VERSION}）`);
```

#### 缺口

- 具体带宽、端到端延迟和目标模型是否读到预期帧。
  **影响**：不能据源码承诺直播理解。
  **进一步探讨**：用非敏感演示画面和可见时间标记检查首次到帧。

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 等待、断流、显式重开为何必须区分？

**研究主题**：功能与机制、缺陷与关键质疑、工程质量与复用

#### 完整回答

RTMP 运行而未到帧显示 waiting，已到帧为 receiving；进程故障时根据是否收过帧区分 disconnected 与 failed。工具对活跃来源冲突要求先停止；对等待、故障和断流给出不同回执，文案与隐式重启分支共同表明不会自动改抓整屏。这里能证明代码路径上的保护，远端是否真的停了推流需独立确认。

#### 证据与依据

**依据 1 · 源码核查**：[src/runner.js:563-585](https://github.com/SAOS-3624/dsh-see-now/blob/bd4e4ab001112f27318b920c5e7e779d99538be9/src/runner.js#L563-L585)

来源互斥与拆除状态机

<details>
<summary>查看原文（23行）</summary>

```text
  function rtmpSourceConflict(src) {
    return (source?.kind === 'rtmp' || src.kind === 'rtmp')
      && (source?.kind !== src.kind || source?.url !== src.url);
  }

  let rtmpExit = null;
  function rtmpState() {
    if (lastSource?.kind !== 'rtmp') return null;
    return running ? (frames > 0 ? 'receiving' : 'waiting') : (rtmpExit ?? 'stopped');
  }

  function teardown(why) {
    if (source?.kind === 'rtmp') {
      rtmpExit = why === 'ffmpeg-error' || why === 'ffmpeg-exit'
        ? (frames > 0 ? 'disconnected' : 'failed') : 'stopped';
    }
    if (graceTimer) { clearTimeout(graceTimer); graceTimer = null; }
    // 采集停了，屏幕上的"有人在看"也该跟着灭
    stopIndicatorSoon();
    run?.stop();
    run = null;
    running = false;
    source = null;
```

</details>

**依据 2 · 源码核查**：[src/runner.js:1090-1114](https://github.com/SAOS-3624/dsh-see-now/blob/bd4e4ab001112f27318b920c5e7e779d99538be9/src/runner.js#L1090-L1114)

隐式请求维持 RTMP 终止状态

<details>
<summary>查看原文（25行）</summary>

```text
       * 共同原因是 `watch` 在 `stopped` 时会**自动重启采集**，而重启对文件源意味着
       * 从头再放一遍，对关过窗的用户意味着"我刚关掉它又弹出来了"。
       * 所以：只有**显式传了来源**（用户明确说要看什么）才允许清闸重开。
       */
      const explicitSrc = Boolean(reqSrc && reqSrc.kind);
      if (screenEnabled && !explicitSrc && !running && rtmpState()) {
        return { ok: false, reason: `rtmp-${rtmpState()}`, error: lastError, waited: 0 };
      }

      /**
       * region 落到"这次要抓的那个源"上。
       *
       * 不传 `src` 时按上一次的源走；上一次是**文件回放**就不套屏幕区域
       * （region 是 gdigrab 的输入侧参数，对文件没有意义）。
       */
      let src = reqSrc;
      if (region !== undefined) {
        const prevKind = (source ?? lastSource)?.kind ?? 'screen';
        if (src === null && (prevKind === 'file' || prevKind === 'rtmp')) {
          // 放着，让下面按文件继续；region 被忽略，调用方（index.js）会说明
        } else if (src === null || src.kind === 'screen') {
          src = { ...(src ?? { kind: 'screen' }) };
          if (region) {
            src.region = region;
            // ddagrab 没有 -offset_x：带 region 必须走 gdigrab（见 capture.js）。
```

</details>

**依据 3 · 源码核查**：[src/index.js:1434-1447](https://github.com/SAOS-3624/dsh-see-now/blob/bd4e4ab001112f27318b920c5e7e779d99538be9/src/index.js#L1434-L1447)

用户回执拒绝静默切换全屏

<details>
<summary>查看原文（14行）</summary>

```text
            };
          }
          if (r.reason.startsWith('rtmp-')) {
            if (r.reason === 'rtmp-source-active') return {
              text: '已有采集正在运行。请先停止，再显式选择新的来源或 RTMP 端口。',
              meta: { ok: false, reason: r.reason },
            };
            const msg = r.reason === 'rtmp-waiting' ? '正在等待本机 OBS 推流，尚未收到视频帧。'
              : r.reason === 'rtmp-disconnected' ? 'OBS 视频推流已断开。'
                : r.reason === 'rtmp-failed' ? 'RTMP 接收失败，未收到视频帧。' : 'RTMP 接收已停止。';
            return { text: `${msg}${r.reason === 'rtmp-failed' && r.error ? `\n${r.error}` : ''}\n不会自动切换到整屏。`
              + (r.reason === 'rtmp-waiting' ? '' : '要重新监听，请显式选择 `source:"rtmp"`。'),
            meta: { ok: false, reason: r.reason, waited: +r.waited.toFixed(1) } };
          }
```

</details>

#### 缺口

- FFmpeg 错误、无帧和重连的实际时间。
  **影响**：可能等待较久才发现上游失败。
  **进一步探讨**：按首次等待、正常断流、显式重开三个阶段观察状态。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 关闭与不同来源的音视频边界是什么？

**研究主题**：工程质量与复用、依赖、兼容与流程、缺陷与关键质疑

#### 完整回答

总开关把采集标记为禁用并清理循环、采集和窗体，保存失败对重启状态仍有影响。手动 stop 使用相同清理步骤但允许后来再 watch。RTMP 状态把听音标为禁用。Linux portal 仍按行步长剥除 padding，这条分支保护非对齐 RGB 帧，和 RTMP 走 FFmpeg 的路径分开。历史附件的持久性不能由关闭成功推断。

#### 证据与依据

**依据 1 · 源码核查**：[src/index.js:998-1017](https://github.com/SAOS-3624/dsh-see-now/blob/bd4e4ab001112f27318b920c5e7e779d99538be9/src/index.js#L998-L1017)

整体开关及设置落盘失败

<details>
<summary>查看原文（20行）</summary>

```text
  function applyEnabled(next, { persist = true } = {}) {
    const want = next !== false;
    const r = runner.setEnabled(want);
    if (!want) {
      shutDownAll({
        stopLoop: (reason) => stopLoop(reason),
        stopCapture: () => { try { runner.stop(); } catch { /* 没在跑 */ } },
        closeWindow: () => closeWindow(),
      }, '用户关闭屏幕读取');
    }
    let saved = { ok: true, skipped: true };
    if (persist) {
      saved = writeTuning({ enabled: want });
      if (!saved.ok) {
        // 写不进去也要让这一次生效（内存已经改了），但必须说出来 ——
        // 否则用户以为"关掉了"，重启 DSH 又开了。
        log(`总开关写不进 see-now.json：${(saved.rejected ?? []).join('；') || '未知原因'}`);
      }
    }
    return { ...r, saved };
```

</details>

**依据 2 · 源码核查**：[src/index.js:1616-1624](https://github.com/SAOS-3624/dsh-see-now/blob/bd4e4ab001112f27318b920c5e7e779d99538be9/src/index.js#L1616-L1624)

普通 stop 的关闭范围和重启提示

```text
        shutDownAll({
          stopLoop: (reason) => stopLoop(reason),
          stopCapture: () => runner.stop(),
          closeWindow: () => closeWindow(),
        }, '手动 stop');
        return {
          text: '停了。窗口也关了 —— 想再看就说一声，调一次 watch 会重新开窗。',
          meta: { ok: true },
        };
```

**依据 3 · 源码核查**：[src/runner.js:1464-1471](https://github.com/SAOS-3624/dsh-see-now/blob/bd4e4ab001112f27318b920c5e7e779d99538be9/src/runner.js#L1464-L1471)

RTMP 音频禁用的状态

```text
        stream: portalStream,
        // 有没有待领的说明（挂断那条）—— status 里看得见，才不会"明明写了没人读"
        notePending: Boolean(pendingNote),
        // 听声音的状态。"它好像没听见台词"时第一个要看的就是它：
        // enabled=false 的 reason 会直接说是缺服务、缺 Python、还是抓不到回环设备
        listen: source?.kind === 'rtmp'
          ? { ...listener.state(), enabled: false, reason: 'rtmp-video-only' }
          : listener.state(),
```

**依据 4 · 源码核查**：[src/portal_stream.py:200-215](https://github.com/SAOS-3624/dsh-see-now/blob/bd4e4ab001112f27318b920c5e7e779d99538be9/src/portal_stream.py#L200-L215)

Linux 输出紧凑 RGB 的工具

<details>
<summary>查看原文（16行）</summary>

```text
    798 宽 → 每行 2394 紧凑 / 2396 实际（整帧 1077300 vs 1078200），
    1050 → 3150/3152，1066（region 长边）→ 3198/3200；1260 与 1596 本来就是 4 的倍数。

    按紧凑大小切帧 = 每行错位 2 字节、逐行累积 —— 画面是**斜切**的，不是旋转。
    """
    row_bytes = width * 3
    stride = (row_bytes + 3) & ~3
    return row_bytes, stride, row_bytes * height, stride * height


def strip_padding(raw: bytes, row_bytes: int, stride: int, height: int) -> bytes:
    """把 gst 的 padded 整帧剥成紧凑 RGB（`stride == row_bytes` 时原样返回）。"""
    if stride == row_bytes:
        return raw
    return b"".join(raw[y * stride:y * stride + row_bytes] for y in range(height))

```

</details>

**依据 5 · 源码核查**：[src/portal_stream.py:498-508](https://github.com/SAOS-3624/dsh-see-now/blob/bd4e4ab001112f27318b920c5e7e779d99538be9/src/portal_stream.py#L498-L508)

实际读取路径使用剥除 padding

<details>
<summary>查看原文（11行）</summary>

```text
            # 长度头是给"尺寸会变"用的：换清晰度/region 时帧长变了，宿主靠它切帧，
            # 不需要再去追"我上次告诉它多大的"这种状态（异步管道里对齐不可靠）。
            try:
                while len(pending) >= frame_raw:
                    raw = pending[:frame_raw]
                    pending = pending[frame_raw:]
                    frame = strip_padding(raw, row_bytes, stride, height)
                    out.write(struct.pack(">I", frame_bytes))
                    out.write(frame)
                out.flush()
            except BrokenPipeError:
```

</details>

#### 缺口

- 真实进程结束、重启设置和旧附件可见性。
  **影响**：不能单靠 UI 改变判断采集与历史全关。
  **进一步探讨**：检查进程、下一次重启和已生成附件分别表现。

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 怎样验收节省时间而不增加误采集？

**研究主题**：效果与总成本、新假设与验证、采用判断

#### 完整回答

先在专用无敏感数据的 OBS 场景使用视觉标记，对比同一演示的手动截图时间、正确帧比例和断流后的状态。持续成本包含本机解码、附件和模型输入；额外音频需要独立路径。假设自动取帧减少切换且不会扩张观察范围。若出现边界外帧、停止后仍采集或支出不可接受，则回到人工截图。

#### 证据与依据

**依据 1 · 源码核查**：[src/index.js:1434-1447](https://github.com/SAOS-3624/dsh-see-now/blob/bd4e4ab001112f27318b920c5e7e779d99538be9/src/index.js#L1434-L1447)

可按状态区分未到帧和断流

<details>
<summary>查看原文（14行）</summary>

```text
            };
          }
          if (r.reason.startsWith('rtmp-')) {
            if (r.reason === 'rtmp-source-active') return {
              text: '已有采集正在运行。请先停止，再显式选择新的来源或 RTMP 端口。',
              meta: { ok: false, reason: r.reason },
            };
            const msg = r.reason === 'rtmp-waiting' ? '正在等待本机 OBS 推流，尚未收到视频帧。'
              : r.reason === 'rtmp-disconnected' ? 'OBS 视频推流已断开。'
                : r.reason === 'rtmp-failed' ? 'RTMP 接收失败，未收到视频帧。' : 'RTMP 接收已停止。';
            return { text: `${msg}${r.reason === 'rtmp-failed' && r.error ? `\n${r.error}` : ''}\n不会自动切换到整屏。`
              + (r.reason === 'rtmp-waiting' ? '' : '要重新监听，请显式选择 `source:"rtmp"`。'),
            meta: { ok: false, reason: r.reason, waited: +r.waited.toFixed(1) } };
          }
```

</details>

**依据 2 · 源码核查**：[src/capture.js:245-260](https://github.com/SAOS-3624/dsh-see-now/blob/bd4e4ab001112f27318b920c5e7e779d99538be9/src/capture.js#L245-L260)

固定视频依赖及处理范围

<details>
<summary>查看原文（16行）</summary>

```text
  // （实测：加上它、配上 -re，4 秒一个字节都不出；去掉立刻 57MB）。
  if (source?.kind !== 'file' && source?.kind !== 'rtmp') args.push('-fflags', 'nobuffer');
  if (source?.kind === 'rtmp') args.push('-analyzeduration', '500000', '-probesize', '32768');
  args.push('-flags', 'low_delay');
  if (source?.kind === 'obs' || source?.kind === 'camera') {
    args.push('-probesize', '32', '-analyzeduration', '0');
  }
  args.push(...sourceArgs(source, {
    engine, fps, platform,
    pixelFormat: source?.pixelFormat !== undefined
      ? source.pixelFormat
      : (platform === 'darwin' && source?.kind === 'screen' ? cachedFormat : null),
  }));
  if (source?.kind === 'rtmp') args.push('-map', '0:v:0');
  args.push('-an', '-sn');

```

</details>

**依据 3 · 源码核查**：[src/index.js:998-1017](https://github.com/SAOS-3624/dsh-see-now/blob/bd4e4ab001112f27318b920c5e7e779d99538be9/src/index.js#L998-L1017)

可检查退出和下次启动

<details>
<summary>查看原文（20行）</summary>

```text
  function applyEnabled(next, { persist = true } = {}) {
    const want = next !== false;
    const r = runner.setEnabled(want);
    if (!want) {
      shutDownAll({
        stopLoop: (reason) => stopLoop(reason),
        stopCapture: () => { try { runner.stop(); } catch { /* 没在跑 */ } },
        closeWindow: () => closeWindow(),
      }, '用户关闭屏幕读取');
    }
    let saved = { ok: true, skipped: true };
    if (persist) {
      saved = writeTuning({ enabled: want });
      if (!saved.ok) {
        // 写不进去也要让这一次生效（内存已经改了），但必须说出来 ——
        // 否则用户以为"关掉了"，重启 DSH 又开了。
        log(`总开关写不进 see-now.json：${(saved.rejected ?? []).join('；') || '未知原因'}`);
      }
    }
    return { ...r, saved };
```

</details>

#### 缺口

- 合格单任务时间和模型视觉输入成本未实测。
  **影响**：试用不宜当作生产的连续观察。
  **进一步探讨**：记录一段有标记画面、故障及回退过程。

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)
