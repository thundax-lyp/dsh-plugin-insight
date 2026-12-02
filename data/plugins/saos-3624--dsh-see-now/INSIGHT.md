# See Now

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)

源码版本：[488e701](https://github.com/SAOS-3624/dsh-see-now/tree/488e701e12a440a607873d55e2ab796617f8f6ac)

<!-- BEGIN META -->
[![GitHub ★ 813](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=813&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/SAOS-3624/dsh-see-now) [![npm 30d 40,140](https://img.shields.io/static/v1?label=npm+30d&message=40%2C140&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-see-now) [![最新发布 2026-11-25](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-25&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-see-now)
<!-- END META -->

> **功能**：为 DeepSeek Harness 从屏幕、摄像头或本地视频选择变化画面，合成带时间范围的图像附件。

> **亮点**：把变化选帧、时间区间和宿主附件组织成同一流程。新版增加攒批等待上限与无应答节奏约束，见 [Q01](#research-q01)。

> **主要限制**：总开关与关窗或普通 stop 的权限边界不同，历史附件和实际认证仍需独立核对，见 [Q03](#research-q03)、[Q04](#research-q04)。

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
  - [Q01 · 什么任务能从选帧和攒批中获益？](#detail-section-11)
  - [Q02 · Linux RGB 行对齐修复是否仍在实际采集链？](#detail-section-12)
  - [Q03 · 总开关、关窗与 stop 的效果一样吗？](#detail-section-13)
  - [Q04 · 新增设置与麦克风路径带来哪些依赖？](#detail-section-14)
  - [Q05 · 怎样试用而且可及时退出？](#detail-section-15)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：向 DSH 解释一段操作顺序、希望减少逐张取图的开发者。

已知时点可用原尺寸截图，多时点也可均匀采样，二者不依赖按画面变化的启发式。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 | 
 | --- | --- | --- | 
 | 选帧拼图 | 观察一段动作 | 未保证所有时点 | 
 | 录屏回放 | 用已知文件限定输入 | 结束后隐式路径不重播 | 
 | 实时采集与停止 | 管理持续输入 | 必须验证实际权限与留存 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 | 
 | --- | --- | --- | --- | 
 | DSH tools/attachments | 是 | 注册采集与保存图像 | 无法给模型附件 | 
 | 视频或系统采集源 | 按模式 | 取得实际帧 | 确认源失败或权限拒绝 | 
 | Web 设置或用户命令 | 开关需要 | 管理持久总开关 | 需按宿主核对 | 

#### 启动步骤

 | 步骤 | 执行者与动作 | 成功判据或失败处理 | 
 | --- | --- | --- | 
 | 准备 | 隔离会话和非敏感录屏 | 知道应识别的时点 | 
 | 查看 | 生成拼图并核对附件 | 能读关键状态顺序 | 
 | 停止 | 关闭屏幕读取并查状态 | 无后续采集，历史附件另核 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 | 
 | --- | --- | --- | --- | 
 | 首次 | 录屏工具与视觉模型 | 选源、剪裁及确认目标 | 未知时间和金额 | 
 | 持续 | 帧处理、附件与模型 | 核对事件和权限 | 未知单位成本 | 
 | 恢复 | 可能保留会话图像 | 确认停止及退出 | 不自动清除历史 | 

#### 效果

 | 效果项 | 当前证据支持 | 尚不能确定 | 
 | --- | --- | --- | 
 | 变化片段 | 时间区间与附件可核对 | 事件识别率 | 
 | 总开关 | 固定代码阻止新读取 | 重启和实际权限 | 
 | Linux 行对齐 | 明确 strip padding | 桌面覆盖 |

> **思考**：总开关与关窗或普通 stop 的权限边界不同，历史附件和实际认证仍需独立核对，见 [Q03](#research-q03)、[Q04](#research-q04)。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：把变化选帧、时间区间和宿主附件组织成同一流程。新版增加攒批等待上限与无应答节奏约束，见 [Q01](#research-q01)。

将采集状态、帧转码、批次回执与用户控制分离，便于明确验证。真实权限依赖具体宿主。

<a id="detail-section-5"></a>

### 1.4 主要限制

总开关与关窗或普通 stop 的权限边界不同，历史附件和实际认证仍需独立核对，见 [Q03](#research-q03)、[Q04](#research-q04)。

<a id="detail-section-6"></a>

### 1.5 使用建议

先用一段非敏感本地录屏，逐项核对关键文字和操作顺序。状态、会话或清退不明就停止并改用手工截图，见 [Q05](#research-q05)。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

源码支持宿主采集与附件、Linux 字节布局和总开关。真实桌面、模型收益与账户权限未执行。

- 已检查：作者 README、包清单、源码路径 cordis.patch.yml、examples/floating-chat/mic.py、package.json、src/index.js、src/loop.js、src/pipeline.js、src/portal-capture.js、src/portal_stream.py、src/runner.js、src/settings-trust.js 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：复核固定入口、已保存研究四项、RGB 路径、屏幕开关、设置认证与声音示例，未启动任何采集。
- 下一步：用非敏感录屏比较两个选帧基线并在真实宿主对照重开、关停和附件留存。

**分析版本**

- **仓库**：[SAOS-3624/dsh-see-now](https://github.com/SAOS-3624/dsh-see-now)
- **版本号**：0.2.9（[固定提交 488e701](https://github.com/SAOS-3624/dsh-see-now/tree/488e701e12a440a607873d55e2ab796617f8f6ac)）
- **版本日期**：2026-11-29（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

以同帧量均匀采样和变化选帧对照关键时点漏诊率，再检查上下文和人工开销，见 [Q05](#research-q05)。

用非敏感录屏比较两个选帧基线并在真实宿主对照重开、关停和附件留存。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 11 | 3123 | — | — | 44506 |
| .mjs | source | 16 | 2069 | 1457 | 425 | — |
| .js | source | 34 | 14766 | 8510 | 5601 | — |
| .mjs | example | 1 | 110 | 61 | 43 | — |
| .mjs | test | 70 | 9678 | 7361 | 1249 | — |

</details>

**活跃度**

[![Issue 未关闭 2](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=2&color=737b86&logo=github)](https://github.com/SAOS-3624/dsh-see-now/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 45](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=45&color=737b86&logo=github)](https://github.com/SAOS-3624/dsh-see-now/issues?q=is%3Aissue+created%3A2026-11-02T03%3A14%3A18.784Z..2026-12-02T03%3A14%3A18.784Z) [![近30天关闭 43](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=43&color=737b86&logo=github)](https://github.com/SAOS-3624/dsh-see-now/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-02T03%3A14%3A18.784Z..2026-12-02T03%3A14%3A18.784Z)



统计日期：2026-12-02。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：如何从非敏感录屏取得按时序可复核的图像，同时确认采集何时真正停止？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 什么任务能从选帧和攒批中获益？

**研究主题**：场景与需求、贡献与相对优势、功能与机制

#### 完整回答

面向要向视觉模型解释一段无敏感录屏的开发者。例如测试配置开关何时改变状态。相比逐张截图，插件基于变化做筛选并输出带时间范围的拼图；静止后的短暂变化仍可能被抑制，单个精确时点应对照原尺寸截图。新版将排队张数与最老等待时间都纳入是否可叫醒的判据，并用节奏和待响应标志拒绝重复唤醒。实际交付走宿主 attachments 服务，逐图保存并返回时间、帧数和字节等元数据。攒批的效果是把唤醒和单图数量分开，不能从拼图区间推断覆盖所有帧，也没有实测 token 节约。

#### 证据与依据

**依据 1 · 源码核查**：[src/index.js:454-492](https://github.com/SAOS-3624/dsh-see-now/blob/488e701e12a440a607873d55e2ab796617f8f6ac/src/index.js#L454-L492)

实际附件存储、缺依赖与批次元数据。

<details>
<summary>查看原文（39行）</summary>

```text
async function attachAndReturn(ctx, sheets, extra = {}, { sessionId = null } = {}) {
  const svc = serviceOf(ctx, 'attachments');
  const list = (Array.isArray(sheets) ? sheets : [sheets]).filter(Boolean);
  if (!list.length) {
    return { text: '没有可交付的画面。', meta: { ok: false, ...extra, batch: 0 } };
  }
  if (!svc?.saveImage) {
    return { text: '拿到图了，但宿主没有 attachments 服务，交不上去。', meta: { ok: false, ...extra } };
  }
  const refs = [];
  for (const s of list) {
    refs.push(await svc.saveImage.call(svc, {
      data: s.png,
      mediaType: 'image/png',
      name: `see-now-${Date.now()}${list.length > 1 ? `-${refs.length + 1}` : ''}.png`,
    }));
  }
  // `say` 是给清单用的，不进 meta —— 那是整段话，塞进 meta 只会让返回值翻倍
  const { say: said, ...meta } = extra;
  // 图已经交给宿主了，顺手看要不要省略老的（异步、不阻塞、失败只记日志）
  try { afterDelivery?.(sessionId); } catch { /* 省略绝不能影响这一张图的交付 */ }
  const first = list[0];
  const last = list[list.length - 1];
  return {
    images: refs,
    text: list
      .map((s, i) => sheetText(s, { ...extra, order: list.length > 1 ? { i: i + 1, n: list.length } : null }))
      .join('\n\n'),
    meta: {
      ...meta,
      said: said ? String(said).slice(0, 200) : null,
      batch: list.length,
      sheets: list.map((s) => ({
        from: +s.from.toFixed(2), to: +s.to.toFixed(2), frames: s.frames.length, bytes: s.png.length,
      })),
      frames: list.reduce((n, s) => n + s.frames.length, 0),
      from: +first.from.toFixed(2),
      to: +last.to.toFixed(2),
      fill: +first.fill.toFixed(3),
```

</details>

**依据 2 · 源码核查**：[src/loop.js:523-551](https://github.com/SAOS-3624/dsh-see-now/blob/488e701e12a440a607873d55e2ab796617f8f6ac/src/loop.js#L523-L551)

批次、等待和唤醒节奏。

<details>
<summary>查看原文（29行）</summary>

```text
      const batch = Math.max(1, Math.trunc(tuning?.wakeBatch) || 1);
      const gate = batchReady({
        pending,
        batch,
        maxWaitMs: Math.max(0, Math.trunc(tuning?.batchMaxWaitMs) || 0),
        queuedMs: Math.max(0, Number(st.oldestQueuedMs) || 0),
        sheets: sheetSeq,
      });
      const key = gate.ready ? (sheetSeq > 0 ? `#${sheetSeq}` : `p${pendingPulse}`) : null;
      if (!key || key === lastKey) return;
      // ⑤.1 节奏：既不能比 wakeMinGapSec 更密，也不能在上一句还没说完时插嘴。
      //      "上一句说多久，就等多久"——上一句 6 秒，下一次最早在说完之后（+气口），
      //      而不是从"叫醒那一刻"起算的固定 8 秒。
      const nextAt = nextProactiveAt({
        lastWakeAt,
        minGapMs: Math.max(0, wakeMinGapSec) * 1000,
        speechAt: followSpeech ? lastSpeechAt : 0,
        speechMs: followSpeech ? lastSpeechMs : 0,
        mode: pacingMode,
      });
      if (Date.now() < nextAt) return;   // 下一拍再来
      // ⑤.1.6 上一条叫醒还没被接住就不要再叫 —— 宿主会把这些叫醒排队，
      //        模型没来得及回应时，用户屏幕上会积一串「有新画面了」。
      if (lastWakeOk && lastWakeAt > lastAckAt) {
        // 只拦**成功**的那一条：叫醒失败还要按原来的重试/连续失败逻辑走。
        // 超过 unackedStopMs 还没接住 → 模型那一轮压根没用这个工具（只回了文本），
        // 再叫只会继续刷屏。整个收工。
        if (Date.now() - lastWakeAt > unackedStopMs) { stop('wake-unacked'); return; }
        return;
```

</details>

**依据 3 · 源码核查**：[src/pipeline.js:1236-1248](https://github.com/SAOS-3624/dsh-see-now/blob/488e701e12a440a607873d55e2ab796617f8f6ac/src/pipeline.js#L1236-L1248)

提供最旧图等待时间。

<details>
<summary>查看原文（13行）</summary>

```text
    get pending() { return sheets.length; },
    /**
     * 队列里**最老那张**排了多久（毫秒）。`0` = 队列空。
     *
     * 攒批的第二个出口：静止画面几十秒才出得够 `wakeBatch` 张，只按张数判会
     * "等到用户已经不想看了才叫"（issue #77 第 4 条）。循环拿它和 `batchMaxWaitMs` 比。
     */
    get oldestQueuedMs() {
      const first = sheets[0];
      if (!first) return 0;
      const at = Number(first.queuedAt);
      return at > 0 ? Math.max(0, Date.now() - at) : 0;
    },
```

</details>

**依据 4 · 作者声明**：[package.json:2-4](https://github.com/SAOS-3624/dsh-see-now/blob/488e701e12a440a607873d55e2ab796617f8f6ac/package.json#L2-L4)

作者声明按变化选帧。

```text
  "name": "dsh-see-now",
  "version": "0.2.9",
  "description": "Let DSH watch a live screen or camera feed: score every frame by how much the picture changed, keep only the ones that matter, and pack them into one image. · 让 AI 实时看见你的屏幕，只传「画面变了」的那几帧。",
```

#### 缺口

- 关键短动作在不同分辨率下的识别率未知
  **影响**：不能代替逐时点人工检查
  **进一步探讨**：用非敏感测试录屏给定三个判定时点，比对拼图和人工截图

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · Linux RGB 行对齐修复是否仍在实际采集链？

**研究主题**：功能与机制、工程质量与复用、依赖、兼容与流程

#### 完整回答

Linux 实时 Portal 路径依赖系统 ScreenCast、PipeWire 和本机 GStreamer。当前保留每行 width×3 的紧凑长度和向四字节对齐的读取 stride，798 宽时分别 2394 和 2396；循环先按带填充整帧读，再剥除各行填充交宿主。这个修复改变字节边界，不证明实际 GNOME/KDE Portal 权限成功、可选二进制存在或恢复正常。文件录屏回放还能隔开桌面授权依赖作有限验证。

#### 证据与依据

**依据 1 · 源码核查**：[src/portal_stream.py:194-214](https://github.com/SAOS-3624/dsh-see-now/blob/488e701e12a440a607873d55e2ab796617f8f6ac/src/portal_stream.py#L194-L214)

固定的行长和填充剥离。

<details>
<summary>查看原文（21行）</summary>

```text

def frame_layout(width: int, height: int):
    """gst RGB 帧的**行布局**：(紧凑行字节, 对齐后步长, 紧凑整帧, gst 实际整帧)。

    GStreamer 的 RGB 行按 4 字节对齐（`gst_video_info_align` 对 RGB 的默认对齐）：
    `width*3` 不是 4 的倍数时，每行尾部多出 1~3 字节 padding。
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

**依据 2 · 源码核查**：[src/portal_stream.py:450-459](https://github.com/SAOS-3624/dsh-see-now/blob/488e701e12a440a607873d55e2ab796617f8f6ac/src/portal_stream.py#L450-L459)

采集实际按布局计算整帧。

<details>
<summary>查看原文（10行）</summary>

```text
            CTRL["restart"] = False
        width, height = int(p_now["width"]), int(p_now["height"])
        # gst 的 RGB 行按 4 字节对齐：width*3 不是 4 的倍数时，每行尾部会多出
        # padding（实测 798→每行多 2 字节，整帧 1078200 而不是 1077300）。
        # 按紧凑大小切帧会让每一行错位累积 —— 画面是**斜切**的，不是旋转。
        # 所以：从 gst 按 stride 读，**剥掉 padding** 再按紧凑大小写给宿主。
        row_bytes, stride, frame_bytes, frame_raw = frame_layout(width, height)
        pipeline = build_pipeline(p_now)
        log(f"[gst] {pipeline}")
        gst = subprocess.Popen(
```

</details>

**依据 3 · 源码核查**：[src/portal_stream.py:492-507](https://github.com/SAOS-3624/dsh-see-now/blob/488e701e12a440a607873d55e2ab796617f8f6ac/src/portal_stream.py#L492-L507)

输入按整帧读取后去填充。

<details>
<summary>查看原文（16行）</summary>

```text
                continue
            chunk = os.read(gst.stdout.fileno(), 1 << 16)
            if not chunk:
                break
            pending += chunk
            # **整帧写出**，并且每帧带 4 字节长度头。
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
```

</details>

**依据 4 · 源码核查**：[src/portal-capture.js:2-10](https://github.com/SAOS-3624/dsh-see-now/blob/488e701e12a440a607873d55e2ab796617f8f6ac/src/portal-capture.js#L2-L10)

Portal 与 PipeWire 的采集入口说明。

```text
 * portal-capture.js — Linux 的屏幕帧源：xdg-desktop-portal ScreenCast + PipeWire。
 *
 * 为什么不走 ffmpeg：Linux 上 ffmpeg 只有 x11grab（XWayland 的根窗口里没有原生
 * Wayland 窗口，抓到的是空的）和 kmsgrab（要 DRM master / root）。Wayland 下正确
 * 的路子是 portal 的 ScreenCast：一次授权 → 拿到 PipeWire 节点 → 连续收流。
 *
 * 和 `spawnFrames()`（ffmpeg）的**契约完全一致**：
 *   - 出参都是 `{ done, stop }`
 *   - `done` resolve `{ frames, ms, code, ended? }`，reject 的 error 带 `errorInfo`
```

#### 缺口

- 不同 compositor、权限和尺寸组合未运行
  **影响**：无法宣称 Linux 已完全兼容
  **进一步探讨**：在获授权宿主核对非四字节整除宽度的色条图

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 总开关、关窗与 stop 的效果一样吗？

**研究主题**：缺陷与关键质疑、依赖、兼容与流程、工程质量与复用

#### 完整回答

总开关优先于 watch 的来源参数，关闭时同步停止采集、循环与窗口，peek/start 也明确拒绝，runner 对显式来源同样返回禁用。设置写盘失败只保留当前进程效果，重启要复核。单独关窗存挂断状态，普通 watch 不唤醒，但显式来源在总开关开启时仍可清除挂断及文件结束状态；工具的显示窗口路径也可能解除挂断，不能把模型传参视为用户再次确认。普通 stop 执行停止，与持久总开关含义不同。已交给宿主的图像或触发的模型调用需要单独管理，无源代码证据能保证关停后它们被删除。

#### 证据与依据

**依据 1 · 源码核查**：[src/index.js:985-1004](https://github.com/SAOS-3624/dsh-see-now/blob/488e701e12a440a607873d55e2ab796617f8f6ac/src/index.js#L985-L1004)

总开关关闭三个运行部分，持久化分开。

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

**依据 2 · 源码核查**：[src/runner.js:1109-1130](https://github.com/SAOS-3624/dsh-see-now/blob/488e701e12a440a607873d55e2ab796617f8f6ac/src/runner.js#L1109-L1130)

禁用、挂断和显式来源的优先关系。

<details>
<summary>查看原文（22行）</summary>

```text
       *
       * 为什么：文件还在播（`running` 为真）时，`watch` 走的是"接着等下一张"，
       * 根本不是重播；这时候拦下来就是"看个视频，第二次 `watch` 就说文件放完了"。
       * 真正的重播是"采集停了 + 不带 path 再 watch"—— 那一下才会 spawn 一根新管道、
       * 从第 0 秒重来（社区实报的 24 秒解 1955 帧）。
       */
      const blocked = guardReason({
        hungUp,
        fileEnded: Boolean(endedSource) && !running,
        explicitSrc,
        // 总开关关掉时**连 explicitSrc 也不放行**：它表达的是"我不许你看屏幕"，
        // 不是"这一轮不想看"。模型换个说法带上 src 就能绕过去的闸不算闸。
        disabled: !screenEnabled,
      });
      if (blocked === 'disabled-by-user') return { ok: false, reason: 'disabled-by-user', waited: 0 };
      if (blocked === 'hung-up') return { ok: false, reason: 'hung-up', waited: 0 };
      if (blocked === 'file-ended') {
        return { ok: false, reason: 'file-ended', waited: 0, path: endedSource?.path };
      }
      if (explicitSrc) { hungUp = false; endedSource = null; }

      if (busy) return { ok: false, reason: 'busy', waited: 0 };
```

</details>

**依据 3 · 源码核查**：[src/index.js:1439-1490](https://github.com/SAOS-3624/dsh-see-now/blob/488e701e12a440a607873d55e2ab796617f8f6ac/src/index.js#L1439-L1490)

peek 与 start 被禁用边界拦下。

<details>
<summary>查看原文（52行）</summary>

```text
      if (action === 'peek') {
        /**
         * 总开关关掉时**不能落到下面那句"手上还没有画面"**：
         * 那句话会把责任推给"还没攒到"，模型于是继续等、继续 peek（issue #77）。
         * 和 `watch` 的分支共用同一套说法，免得同一个状态两处口径不一致。
         */
        if (!runner.enabled()) {
          return {
            text: '用户关掉了「屏幕读取」总开关，现在没有画面可给。\n'
              + '**别重试** —— 只有用户自己能打开（设置页的开关 / `/seenow on`）。',
            meta: { ok: false, reason: 'disabled-by-user', enabled: false },
          };
        }
        const s = runner.peek();
        const st = runner.status();
        // 走 peek 路线的会话也要有循环：不然模型摘完这一张就结束，没人再叫它。
        // **但采集都停了就别起** —— 起一个下一拍就自杀的钟只是噪音。
        // 注意 `s` 现在是**数组**：空数组是 truthy，不能直接 `!s`
        const lp = (s?.length || st.running || st.pending) ? ensureLoop(lastCallerSessionId) : null;
        if (!s?.length) {
          return {
            text: '手上还没有画面（刚开或刚发完，下一张还在攒）。\n'
              + `循环${!lp || lp.stopped() ? '没在跑' : '在跑'} —— 攒够我会叫你；要看此刻可以调 \`see_now({action:"watch"})\`。`,
            meta: { ok: false, reason: 'no-sheet', loop: lp?.state() ?? null },
          };
        }
        return await attachAndReturn(ctx, s, { looping: Boolean(lp) && !lp.stopped() }, { sessionId: callerSessionOf(run) });
      }

      if (action === 'pause' || action === 'resume' || action === 'seek' || action === 'configure') {
        // 本地视频回放控制。屏幕和摄像头源会被明确拒绝（不假装成功）。
        const r = action === 'seek' ? await runner.seek(args.position)
          : action === 'configure' ? await runner.configure({ quality: args.quality })
            : await runner[action]();
        return {
          text: r.ok ? (r.text ?? `文件操作完成：${action}`) : (r.text ?? `文件操作未完成：${r.reason}`),
          meta: { ok: r.ok !== false, reason: r.reason ?? null, playback: r.playback ?? null },
        };
      }

      if (action === 'start') {
        // 总开关优先于一切参数：关掉了就不解析 src、不碰采集（issue #77）
        if (!runner.enabled()) {
          return {
            text: '用户关掉了「屏幕读取」总开关，起不了采集。\n'
              + '**别重试** —— 只有用户自己能打开（设置页的开关 / `/seenow on`）。',
            meta: { ok: false, reason: 'disabled-by-user', enabled: false },
          };
        }
        const built = srcOf(args);
        if (built.error) return { text: built.error, meta: { ok: false, reason: built.reason ?? 'bad-region' } };
        const r = await runner.start({ src: built.src ?? { kind: 'screen' } });
```

</details>

**依据 4 · 源码核查**：[src/runner.js:993-1025](https://github.com/SAOS-3624/dsh-see-now/blob/488e701e12a440a607873d55e2ab796617f8f6ac/src/runner.js#L993-L1025)

关窗与重新显示后内存状态。

<details>
<summary>查看原文（33行）</summary>

```text
    hangUp() {
      hungUp = true;
      // 记下挂断那一刻的 pid 文件时间：之后只有它变了才说明窗被**重开过**
      // （见 start() 里的解除逻辑）。
      hungUpStamp = pidStamp();
      teardown('用户关窗');
      return { hungUp: true };
    },
    /** 挂断状态（测试和状态页用） */
    isHungUp() { return hungUp; },
    /**
     * **用户（经由助手）明确"把窗开回来"** —— 解除挂断。
     *
     * 挂断是"用户关掉了窗 = 这一轮不看了"的单向门，唯一的历史出口是"窗被重新打开过"
     * （`resumeFromReopen` 看 pid 文件有没有被重写）。但那条路要求用户自己去点托盘，
     * 社区实报是：随手关一下窗之后，助手在本轮里就**再也没有第二次机会**了 ——
     * 用户试了 watch / peek / region:"off" / `window show:true` 全都不管用（issue #59）。
     *
     * 所以多开一扇门：`window` + `show:true` 是"我要看见它"的显式动作（模型只会在
     * 用户明确说要看时调），把它当成"用户又想看了"，把门开开。
     * **`watch` 本身不自动解除**：这条门必须由一次显式动作打开，否则就是
     * "关掉又弹出来"那个老毛病。
     *
     * @returns {{wasHungUp:boolean}} 之前是不是挂断状态（给文案用）
     */
    resumeByUser() {
      const was = hungUp;
      if (hungUp) {
        hungUp = false;
        hungUpStamp = 0;
        log('用户要求重新显示窗口 —— 解除挂断。');
      }
      return { wasHungUp: was };
```

</details>

**依据 5 · 源码核查**：[src/index.js:463-474](https://github.com/SAOS-3624/dsh-see-now/blob/488e701e12a440a607873d55e2ab796617f8f6ac/src/index.js#L463-L474)

附件已另存宿主。

<details>
<summary>查看原文（12行）</summary>

```text
  const refs = [];
  for (const s of list) {
    refs.push(await svc.saveImage.call(svc, {
      data: s.png,
      mediaType: 'image/png',
      name: `see-now-${Date.now()}${list.length > 1 ? `-${refs.length + 1}` : ''}.png`,
    }));
  }
  // `say` 是给清单用的，不进 meta —— 那是整段话，塞进 meta 只会让返回值翻倍
  const { say: said, ...meta } = extra;
  // 图已经交给宿主了，顺手看要不要省略老的（异步、不阻塞、失败只记日志）
  try { afterDelivery?.(sessionId); } catch { /* 省略绝不能影响这一张图的交付 */ }
```

</details>

#### 缺口

- 当前进程关停与跨重启生效均未运行
  **影响**：无法保证全路径的隐私和删除
  **进一步探讨**：只用隔离会话检查总开关持久态、截图服务与最后已挂附件

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 新增设置与麦克风路径带来哪些依赖？

**研究主题**：依赖、兼容与流程、缺陷与关键质疑、效果与总成本

#### 完整回答

页面设置路由显式请宿主按 required 鉴权；有 peer 采用宿主返回结果，老宿主无 peer 时退到请求结构检查，无法由该路径证明用户身份。语音示例不再只用开发机固定模型目录，依次考虑显式选项、环境与本地目录，显式目录报缺文件就停止。这里核查的是麦克风脚本的本地模型启动条件，无证据表示所有声音处理、宿主存储或模型任务一律本地。使用者需分开核对屏幕和音频授权、目标会话、模型、日志与操作成本。

#### 证据与依据

**依据 1 · 源码核查**：[src/index.js:550-583](https://github.com/SAOS-3624/dsh-see-now/blob/488e701e12a440a607873d55e2ab796617f8f6ac/src/index.js#L550-L583)

设置 API 绑定宿主 auth 与 peer。

<details>
<summary>查看原文（34行）</summary>

```text
function installSettings(ctx, log, gate = {}) {
  try {
    if (typeof ctx?.inject !== 'function') {
      log('宿主没有 ctx.inject，跳过设置页接口');
      return;
    }
    const handle = createSettingsApi({ logger: ctx?.logger, ...gate });
    ctx.inject(['webServer'], (scoped) => {
      /*
       * 认证交给内核，我们只接结果。
       *
       * `webServer` 的 `authPolicy()` 是 `auth ?? "required"`：路由不声明 `auth` 就等于
       * 要认证。`authorize()` 在调用 handler **之前**跑完准入，拒绝时直接回 401 / 403 /
       * 503，handler 根本不会进来；成功时把 `peer` 作为第三个参数交过来。
       *
       * 曾经这里自己 inject `connection` 再调 `admit()`。`admit()` 内部要读
       * `this.authentication.authenticate`，而那个 authentication 同样是代理 —— 它按
       * **求值时的 fiber** 校验注入，所以我们这边怎么 inject 都拿不到。异常冒出后被
       * catch，退到来源栅栏**并放行**，等于把内核刚做完的身份认证扔掉，换成一个只能
       * 证明「请求来自本机」的判据。
       *
       * 显式写 `auth: 'required'` 而不是靠默认值：默认值是宿主的实现细节，上游改一行
       * 就能变；写出来才是我们的意图。旧宿主（webServer 只认 kind/path/handler）会忽略
       * 这个未知字段，那种情况下 `peer` 是 undefined，`settings-trust.js` 退回来源栅栏。
       */
      scoped.effect(
        () =>
          scoped.webServer.register({
            kind: 'prefix',
            path: ROUTE_PREFIX,
            auth: 'required',
            handler: (req, res, peer) => handle(req, res, peer),
          }),
        'dsh-see-now: settings routes',
```

</details>

**依据 2 · 源码核查**：[src/settings-trust.js:123-131](https://github.com/SAOS-3624/dsh-see-now/blob/488e701e12a440a607873d55e2ab796617f8f6ac/src/settings-trust.js#L123-L131)

无 peer 时的兼容边界。

```text
export function assessRequest(req, peer) {
  // 内核认证的产物。`admission.peer` 是在 handler 之前由 `authorize()` 填的，
  // 有它就等于「这一位是谁」已经被回答过了。
  if (peer !== undefined && peer !== null) return { ok: true, path: 'peer' };

  // 宿主没有认证机制。此时「谁」无从谈起，只能退到「从哪儿来」。
  const verdict = structuralVerdict(req);
  if (verdict !== undefined) return { ok: false, status: 403, code: verdict.code };
  return { ok: true, path: 'legacy' };
```

**依据 3 · 源码核查**：[examples/floating-chat/mic.py:237-278](https://github.com/SAOS-3624/dsh-see-now/blob/488e701e12a440a607873d55e2ab796617f8f6ac/examples/floating-chat/mic.py#L237-L278)

本地音频模型路径选择及显式失败。

<details>
<summary>查看原文（42行）</summary>

```text
def _models_candidates(args):
    """候选目录 (路径, 来源)。顺序 = 用户的意图强度：显式 > 环境变量 > 默认 > 旧默认。"""
    if args.models_dir:
        yield args.models_dir, "--models-dir"
    env = os.environ.get("DSH_ASR_MODELS")
    if env:
        yield env, "DSH_ASR_MODELS"
    home = os.environ.get("DSH_HOME") or os.path.join(
        os.environ.get("USERPROFILE") or os.path.expanduser("~"), ".dsh")
    yield os.path.join(home, "asr-models", "sherpa"), "默认"
    # 旧开发机路径：**只在 Windows 上加**。别的平台上 "D:/asr-local" 会被当成相对路径，
    # 在 mac/Linux 上就是个毫无意义的目录名。
    if os.name == "nt":
        yield "D:/asr-local/models-sherpa", "旧默认"


def resolve_models_dir(args):
    """找到一个"文件齐"的模型目录，返回 (绝对路径, 来源)。

    两条规矩：

    1. **显式配置（`--models-dir` / `DSH_ASR_MODELS`）缺文件 → 直接退出 2**，不许
       静默回退到别的目录。否则用户改错路径，表现是"改了没生效"，比报错难查十倍。
    2. `--engine http` 只校验 `silero_vad.onnx`：那个引擎不加载识别模型（共用 8000
       服务），但分句还要 VAD。以前不分引擎一律查三个文件，会误伤 http 用户。
    """
    need = MODEL_FILES if args.engine == "local" else ("silero_vad.onnx",)
    tried = []
    for raw, source in _models_candidates(args):
        path = os.path.abspath(os.path.expanduser(str(raw)))
        miss = [f for f in need if not os.path.isfile(os.path.join(path, f))]
        if not miss:
            return path, source
        tried.append((path, miss, source))
        if source in ("--models-dir", "DSH_ASR_MODELS"):
            raise SystemExit(_die(
                f"模型不完整：{path} 缺 {', '.join(miss)}（来自 {source}，不会自动换别的目录）"))
    detail = "；".join(f"{p} 缺 {', '.join(m)}" for p, m, _ in tried)
    raise SystemExit(_die(
        f"找不到 ASR 模型：需要 {', '.join(need)}。试过：{detail or '（没有候选目录）'}\n"
        f"  把 sherpa-onnx-paraformer-zh-small 解开放到 <DSH_HOME>/asr-models/sherpa/，"
        f"或用 --models-dir / DSH_ASR_MODELS 指定"))
```

</details>

**依据 4 · 源码核查**：[examples/floating-chat/mic.py:304-309](https://github.com/SAOS-3624/dsh-see-now/blob/488e701e12a440a607873d55e2ab796617f8f6ac/examples/floating-chat/mic.py#L304-L309)

启动时实际使用模型目录。

```text
    models_dir, models_src = resolve_models_dir(args)
    log(f"模型目录：{models_dir}（{models_src}）")
    engine = LocalEngine(models_dir, punct=not args.no_punct) if args.engine == "local" \
        else HttpEngine(args.url)
    vad = make_vad(models_dir)

```

#### 缺口

- 目标宿主可用的认证能力及录音模型延迟未实测
  **影响**：不宜在生产会话默认打开屏幕或音频
  **进一步探讨**：分别核对禁用状态、宿主设置访问与权限范围

<a id="research-q05"></a>

<a id="detail-section-15"></a>

### Q05 · 怎样试用而且可及时退出？

**研究主题**：采用判断、效果与总成本、新假设与验证

#### 完整回答

先在独立会话给视觉模型一段已授权的本地录屏，记录预期关键时点、截图可读文字、实际附件和退出后是否继续叫醒。准备成本包括选模型、必要本机工具及裁掉敏感区域，持续有画面处理、附件及模型上下文，恢复需确认采集进程、窗口、循环和历史附件，实际用量未知。可对照变化触发与同帧数均匀采样，比较同一短动作漏诊和定位成本。若文字失真、事件漏掉或仍在采集，关总开关并回退人工截图。

#### 证据与依据

**依据 1 · 源码核查**：[src/loop.js:523-551](https://github.com/SAOS-3624/dsh-see-now/blob/488e701e12a440a607873d55e2ab796617f8f6ac/src/loop.js#L523-L551)

观察和叫醒不是每一帧同频。

<details>
<summary>查看原文（29行）</summary>

```text
      const batch = Math.max(1, Math.trunc(tuning?.wakeBatch) || 1);
      const gate = batchReady({
        pending,
        batch,
        maxWaitMs: Math.max(0, Math.trunc(tuning?.batchMaxWaitMs) || 0),
        queuedMs: Math.max(0, Number(st.oldestQueuedMs) || 0),
        sheets: sheetSeq,
      });
      const key = gate.ready ? (sheetSeq > 0 ? `#${sheetSeq}` : `p${pendingPulse}`) : null;
      if (!key || key === lastKey) return;
      // ⑤.1 节奏：既不能比 wakeMinGapSec 更密，也不能在上一句还没说完时插嘴。
      //      "上一句说多久，就等多久"——上一句 6 秒，下一次最早在说完之后（+气口），
      //      而不是从"叫醒那一刻"起算的固定 8 秒。
      const nextAt = nextProactiveAt({
        lastWakeAt,
        minGapMs: Math.max(0, wakeMinGapSec) * 1000,
        speechAt: followSpeech ? lastSpeechAt : 0,
        speechMs: followSpeech ? lastSpeechMs : 0,
        mode: pacingMode,
      });
      if (Date.now() < nextAt) return;   // 下一拍再来
      // ⑤.1.6 上一条叫醒还没被接住就不要再叫 —— 宿主会把这些叫醒排队，
      //        模型没来得及回应时，用户屏幕上会积一串「有新画面了」。
      if (lastWakeOk && lastWakeAt > lastAckAt) {
        // 只拦**成功**的那一条：叫醒失败还要按原来的重试/连续失败逻辑走。
        // 超过 unackedStopMs 还没接住 → 模型那一轮压根没用这个工具（只回了文本），
        // 再叫只会继续刷屏。整个收工。
        if (Date.now() - lastWakeAt > unackedStopMs) { stop('wake-unacked'); return; }
        return;
```

</details>

**依据 2 · 源码核查**：[src/index.js:1363-1369](https://github.com/SAOS-3624/dsh-see-now/blob/488e701e12a440a607873d55e2ab796617f8f6ac/src/index.js#L1363-L1369)

文件回放结束明确拒绝隐式重启。

```text
          // 文件回放放完了：不能自动从头重播，必须显式再传一次来源。
          if (r.reason === 'file-ended') {
            return {
              text: `这个文件已经放完了（${r.path ?? ''}）。\n`
                + '**不会自动重播**。要再看一遍就显式传 `source:"file"` + `path`，'
                + '要接着看屏幕就传 `source:"screen"`。',
              meta: { ok: false, reason: 'file-ended', path: r.path ?? null },
```

**依据 3 · 源码核查**：[src/index.js:985-1004](https://github.com/SAOS-3624/dsh-see-now/blob/488e701e12a440a607873d55e2ab796617f8f6ac/src/index.js#L985-L1004)

出错退出可以停各运行部分。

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

- 真实视觉模型成本、质量和语音性能无记录
  **影响**：只支持无敏感文件试用
  **进一步探讨**：比较等成本的人工截图和选帧拼图

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)
