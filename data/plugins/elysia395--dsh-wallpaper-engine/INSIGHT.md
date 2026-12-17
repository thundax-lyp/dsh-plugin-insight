# DSH Wallpaper Engine

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)

源码版本：[50771da](https://github.com/elysia395/dsh-wallpaper-engine/tree/50771da0d98aefe75ab07248d90694e88d1ee043)

<!-- BEGIN META -->
[![GitHub ★ 10,013](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=10%2C013&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/elysia395/dsh-wallpaper-engine) [![npm 30d 99,850](https://img.shields.io/static/v1?label=npm+30d&message=99%2C850&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-plugin-wallpaper-engine) [![最新发布 2026-12-04](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-04&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-plugin-wallpaper-engine)
<!-- END META -->

> **功能**：在 DSH Web 聊天界面展示本地 Wallpaper Engine 壁纸并调整玻璃样式。

> **亮点**：场景加载失败时可退到视频或静态来源，坏项还能跳过重选，减少手动替换的步骤。[Q01](#research-q01)

> **主要限制**：绘制频率降低时，视频解码和玻璃合成可能仍在继续。输入延迟和文字对比度需要单独检查。[Q02](#research-q02)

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
  - [Q01 · 轮换何时退到静图？](#detail-section-11)
  - [Q02 · 新版面板会让哪些绘制降速？](#detail-section-12)
  - [Q03 · 升级与退出要核哪些条件？](#detail-section-13)
  - [Q04 · 怎样验证读写体验？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：已有壁纸库的用户可在聊天页面试用静图和动态背景。[Q01](#research-q01)

静态背景容易保持一致，动态素材需要额外解码。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 背景轮换 | 展示本地素材 | 依赖格式与浏览器 |
| 面板节流 | 调整画布频率 | 不覆盖所有解码 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| Node ≥22.12.0 与 DSH ^0.1.0-rc.2、^0.2.0-rc.1 或 ^0.3.0-rc.1 | 必需 | 加载宿主 | 兼容未证 |
| 本地素材及解码支持 | 展示所需 | 输出画面 | 可能降级 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 准备 | 用户选择隔离 Web 配置 | 默认背景可恢复 |
| 加载 | 先选可信静图 | 对照文字清晰度 |
| 试验 | 再切动态并打开面板 | 卡顿时回退 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次使用 | 素材存储 | 筛选和调色 | 费用未知 |
| 持续使用 | 解码和绘制 | 阅读复核 | 功耗未测 |
| 失败恢复 | 缓存占用 | 恢复主题 | 清理时间未知 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 轮换 | 候选失败后重选 | 首屏空白时长 |
| 节流 | 限制部分绘制 | 输入改善程度 |

> **思考**：绘制频率降低时，视频解码和玻璃合成可能仍在继续。输入延迟和文字对比度需要单独检查。[Q02](#research-q02)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：场景加载失败时可退到视频或静态来源，坏项还能跳过重选，减少手动替换的步骤。[Q01](#research-q01)

取消准备时复核对象身份，有助于避免过期回调提交。

<a id="detail-section-5"></a>

### 1.4 主要限制

绘制频率降低时，视频解码和玻璃合成可能仍在继续。输入延迟和文字对比度需要单独检查。[Q02](#research-q02)

<a id="detail-section-6"></a>

### 1.5 使用建议

先用一张静图核对聊天和设置窗，若对比度不足就恢复默认主题。[Q03](#research-q03)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

已核对降级和节流逻辑，未测真实阅读表现。

- 已检查：作者 README、包清单、源码路径 package.json、cordis.patch.yml、src/client/plugin-apply.js、src/media-prep/prepare.js、src/ui/quick-panel.js、src/client/media-frame.js、src/wallpaper/settings-yield.js、src/client.js、packages/media-bridge/lib/routes/upload.js 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：未运行 Web 客户端或载入第三方素材。
- 下一步：按相同文本比较阅读错误和按键延迟。

**分析版本**

- **仓库**：[elysia395/dsh-wallpaper-engine](https://github.com/elysia395/dsh-wallpaper-engine)
- **版本号**：1.5.4（[固定提交 50771da](https://github.com/elysia395/dsh-wallpaper-engine/tree/50771da0d98aefe75ab07248d90694e88d1ee043)）
- **版本日期**：2026-12-17（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

可把输入期间的静帧与现有节流比较，判断干扰源是运动还是遮罩。[Q04](#research-q04)

按相同文本比较阅读错误和按键延迟。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 66 | 13725 | — | — | 443604 |
| .cjs | source | 3 | 504 | 440 | 40 | — |
| .mjs | source | 13 | 3563 | 2003 | 1419 | — |
| .js | source | 274 | 105046 | 74693 | 28636 | — |
| .mjs | test | 188 | 100681 | 74275 | 22939 | — |

</details>

**活跃度**

[![Issue 未关闭 11](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=11&color=737b86&logo=github)](https://github.com/elysia395/dsh-wallpaper-engine/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 82](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=82&color=737b86&logo=github)](https://github.com/elysia395/dsh-wallpaper-engine/issues?q=is%3Aissue+created%3A2026-11-17T10%3A54%3A07.468Z..2026-12-17T10%3A54%3A07.468Z) [![近30天关闭 89](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=89&color=737b86&logo=github)](https://github.com/elysia395/dsh-wallpaper-engine/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-17T10%3A54%3A07.468Z..2026-12-17T10%3A54%3A07.468Z)



统计日期：2026-12-17。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：判断已有本地壁纸的用户能否兼顾轮换与输入可读性。

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 轮换何时退到静图？

**研究主题**：场景与需求、功能与机制、贡献与相对优势

#### 完整回答

有本地壁纸库的用户可以在 DSH Web 内轮换聊天背景。相比只换一张静图，增量是对场景准备失败逐层处理。实时路径失败后若有场景视频就探测视频，再尝试静态来源。成功回调核对准备对象仍是当前项才提交，失败时释放探测资源并把坏项排除后重选。但慢图超时也可放行，提交并不证明已经出图。验收应检查切换后实际背景、文字辨识和下一个候选能否接续，不把上游素材创作算作插件贡献。

#### 证据与依据

**依据 1 · 源码核查**：[package.json:160-169](https://github.com/elysia395/dsh-wallpaper-engine/blob/50771da0d98aefe75ab07248d90694e88d1ee043/package.json#L160-L169)

Web 客户端挂载。

<details>
<summary>查看原文（10行）</summary>

```text
    "bundle": {
      "patch": "./cordis.patch.yml"
    },
    "client": {
      "inject": [
        "@deepseek-ai/dsh-client-runtime"
      ],
      "platform": "web",
      "immediately": true
    },
```

</details>

**依据 2 · 源码核查**：[cordis.patch.yml:29-30](https://github.com/elysia395/dsh-wallpaper-engine/blob/50771da0d98aefe75ab07248d90694e88d1ee043/cordis.patch.yml#L29-L30)

主模块。

```text
    - id: wallpaper-engine
      name: 'dsh-plugin-wallpaper-engine'
```

**依据 3 · 源码核查**：[cordis.patch.yml:59-60](https://github.com/elysia395/dsh-wallpaper-engine/blob/50771da0d98aefe75ab07248d90694e88d1ee043/cordis.patch.yml#L59-L60)

媒体桥。

```text
    - id: wallpaper-engine-media-bridge
      name: 'dsh-plugin-wallpaper-engine-media-bridge'
```

**依据 4 · 源码核查**：[src/client/plugin-apply.js:41-45](https://github.com/elysia395/dsh-wallpaper-engine/blob/50771da0d98aefe75ab07248d90694e88d1ee043/src/client/plugin-apply.js#L41-L45)

绑定效果刷新。

```text
  //    with the selection store. ctx.effect gives fiber-lifetime cleanup.
  if (ctx.effect) {
    ctx.effect(() => {
      const unsub = subscribe(syncLayers);
      const unsubEffects = subscribe(applyEffects);
```

**依据 5 · 源码核查**：[src/media-prep/prepare.js:28-45](https://github.com/elysia395/dsh-wallpaper-engine/blob/50771da0d98aefe75ab07248d90694e88d1ee043/src/media-prep/prepare.js#L28-L45)

提交与重试。

<details>
<summary>查看原文（18行）</summary>

```text
  const onReady = () => {
    if (prep.cancelled || prep.settled || rotationPrep !== prep) return;
    prep.settled = true;
    commitRotationSwitch(prep);
  };
  const onFail = () => {
    if (prep.cancelled || prep.settled || rotationPrep !== prep) return;
    prep.settled = true;
    // 跳过坏壁纸：清理本次准备（staged 在失败点已自清理）后链式尝试下一个。
    rotationPrep = null;
    prep.cancelled = true;
    for (const t of prep.timers) { try { clearTimeout(t); } catch { /* ignore */ } }
    prep.timers = [];
    releaseProbeMedia(prep);
    excluded.add(next.id);
    beginRotationPrepare(excluded);
  };
  prepareWallpaper(next, prep, onReady, onFail);
```

</details>

**依据 6 · 源码核查**：[src/media-prep/prepare.js:64-69](https://github.com/elysia395/dsh-wallpaper-engine/blob/50771da0d98aefe75ab07248d90694e88d1ee043/src/media-prep/prepare.js#L64-L69)

慢图例外。

```text
    if (typeof Image !== "function") { onReady(); return; }
    const img = new Image();
    prep.probeMedia = img;
    img.onload = () => { adoptProbe(prep, { ready: true }); onReady(); };
    img.onerror = () => { releaseProbeMedia(prep); onFail(); };
    prepTimeout(prep, () => { adoptProbe(prep); onReady(); }); // 慢图兜底提交（元素在新层继续加载）
```

**依据 7 · 源码核查**：[src/media-prep/prepare.js:102-110](https://github.com/elysia395/dsh-wallpaper-engine/blob/50771da0d98aefe75ab07248d90694e88d1ee043/src/media-prep/prepare.js#L102-L110)

实时到视频和静态。

```text
      prepareSceneLiveStage(w, prep, onReady, () => {
        if (w.sceneVideo) {
          prep.kind = "sceneVideo";
          prepareVideoProbe(w.sceneVideo, w.frameUrl || w.preview, prep, onReady,
            () => prepareSceneStaticStage(w, prep, onReady, onFail));
          return;
        }
        prepareSceneStaticStage(w, prep, onReady, onFail);
      });
```

#### 缺口

- 实际素材兼容和慢图空白时长未知。
  **影响**：不能保证无缝轮换。
  **进一步探讨**：在隔离库记录每类素材首个可见画面时间。

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 新版面板会让哪些绘制降速？

**研究主题**：缺陷与关键质疑、工程质量与复用

#### 完整回答

快捷面板同时在屏幕内且处于显示状态时才请求节能绘制。视频镜像路径以 15 帧档的时间间隔筛选绘制，软渲染档优先。视频帧回调仍可能继续，后备动画循环则在暂停后等待播放事件，并复查画布上下文。这个做法可减少重复绘制，不能据此推断原生视频解码也停了。宿主设置窗另按玻璃页面属性和对话框选择器标记让路，选择器异常会放弃判断。即使绘制下降，浅色文字与复杂背景的对比度也不一定改善。

#### 证据与依据

**依据 1 · 源码核查**：[src/ui/quick-panel.js:1255-1259](https://github.com/elysia395/dsh-wallpaper-engine/blob/50771da0d98aefe75ab07248d90694e88d1ee043/src/ui/quick-panel.js#L1255-L1259)

可见性入口。

```text
      const apply = () => {
        const visible = onScreen() && shown();
        weSetEcoDraw(visible);
        qpVisibleRef.current = visible;
        // 收起/打开只翻转这个布尔；同值 setState 由 React 自行跳过。
```

**依据 2 · 源码核查**：[src/client/media-frame.js:38-46](https://github.com/elysia395/dsh-wallpaper-engine/blob/50771da0d98aefe75ab07248d90694e88d1ee043/src/client/media-frame.js#L38-L46)

节能档及状态。

```text
const WE_ECO_DRAW_FPS_CAP = 15;
/** 节能档的最小间隔，与另外两档同形（0.5ms 浮点容差同理，见 WE_DRAW_MIN_INTERVAL_MS）。 */
const WE_ECO_MIN_INTERVAL_MS = 1000 / WE_ECO_DRAW_FPS_CAP - 0.5;
/** 面板可见标志（quick-panel 经 weSetEcoDraw 置位；同一 bundle 的扁平作用域直呼）。 */
let weEcoDraw = false;
function weSetEcoDraw(on) {
  const next = Boolean(on);
  if (weEcoDraw === next) return;
  weEcoDraw = next;
```

**依据 3 · 源码核查**：[src/client/media-frame.js:178-193](https://github.com/elysia395/dsh-wallpaper-engine/blob/50771da0d98aefe75ab07248d90694e88d1ee043/src/client/media-frame.js#L178-L193)

优先级、绘制与恢复。

<details>
<summary>查看原文（16行）</summary>

```text
  const minInterval = softRender
    ? SOFT_RENDER_MIN_INTERVAL_MS
    : weEcoDraw
      ? WE_ECO_MIN_INTERVAL_MS
      : WE_DRAW_MIN_INTERVAL_MS;
  if (weLastDrawAt === 0 || now - weLastDrawAt >= minInterval) {
    weLastDrawAt = now;
    weDrawFrame();
  }
  const v = ctx.video;
  if (v.requestVideoFrameCallback) { weVfHandle = v.requestVideoFrameCallback(weDrawTick); return; }
  // rAF fallback: a PAUSED wallpaper must not redraw the same frame 60–120
  // times per second. Stop the loop while paused; a one-shot play listener
  // resumes it (identity-guarded so a stale listener can't re-arm after stop).
  if (!v.paused && !v.ended) { weRafId = requestAnimationFrame(weDrawTick); return; }
  v.addEventListener("play", () => { if (weDrawCtx === ctx) weDrawTick(); }, { once: true });
```

</details>

**依据 4 · 源码核查**：[src/wallpaper/settings-yield.js:62-77](https://github.com/elysia395/dsh-wallpaper-engine/blob/50771da0d98aefe75ab07248d90694e88d1ee043/src/wallpaper/settings-yield.js#L62-L77)

另一套设置窗判断。

<details>
<summary>查看原文（16行）</summary>

```text
function syncSettingsYield() {
  if (typeof document === "undefined" || !document.body) return false;
  var body = document.body;
  if (typeof body.hasAttribute !== "function" || typeof body.setAttribute !== "function") return false;
  var should;
  try {
    should = body.hasAttribute("data-we-glass-page")
      && document.querySelector(SETTINGS_DIALOG_SELECTOR) !== null;
  } catch (e) {
    // `:has()` 在极老的引擎上不支持 ⇒ 判不出来就不让路（宁可不省电，也不要误暂停）。
    return false;
  }
  var now = body.hasAttribute(SETTINGS_YIELD_ATTR);
  if (should === now) return false;
  if (should) body.setAttribute(SETTINGS_YIELD_ATTR, "1");
  else body.removeAttribute(SETTINGS_YIELD_ATTR);
```

</details>

#### 缺口

- 各浏览器合成与解码占用未知。
  **影响**：不能把档位换算为节电比例。
  **进一步探讨**：分开测原生与画布路径的解码、绘制和输入延迟。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 升级与退出要核哪些条件？

**研究主题**：依赖、兼容与流程、采用判断、效果与总成本

#### 完整回答

先在独立 Web 配置用可信本地静图，不导入陌生网页或批量上传。清单限定 Node 和三个 DSH 版本段，客户端优先加载新版 React DOM 入口，失败再取旧模块。上传分支会按配置和可取得的磁盘余量取小值，不能保证所有素材都能导入。退出时客户端尝试释放预热媒体并撤销主题层，仍要手查样式和缓存。按一次正常阅读和输入的会话计，已有本地文件可免去另选素材的步骤，存储、解码与人工调色仍有代价。文字发虚或输入变慢就退回默认背景。

#### 证据与依据

**依据 1 · 源码核查**：[package.json:6-9](https://github.com/elysia395/dsh-wallpaper-engine/blob/50771da0d98aefe75ab07248d90694e88d1ee043/package.json#L6-L9)

运行版本。

```text
  "engines": {
    "node": ">=22.12.0",
    "dsh": "^0.1.0-rc.2 || ^0.2.0-rc.1 || ^0.3.0-rc.1"
  },
```

**依据 2 · 源码核查**：[src/client.js:29-34](https://github.com/elysia395/dsh-wallpaper-engine/blob/50771da0d98aefe75ab07248d90694e88d1ee043/src/client.js#L29-L34)

兼容入口。

```text
// DSH 0.3 将 createRoot 拆到 react-dom/client；0.2 的共享 react-dom 仍直接暴露它。
// 新入口优先，旧宿主保持回退，避免一次升级把拉绳与悬浮窗整族静默关掉。
const ReactDOMClient = (() => {
  try { return require("react-dom/client"); }
  catch { return ReactDOM; }
})();
```

**依据 3 · 源码核查**：[packages/media-bridge/lib/routes/upload.js:149-160](https://github.com/elysia395/dsh-wallpaper-engine/blob/50771da0d98aefe75ab07248d90694e88d1ee043/packages/media-bridge/lib/routes/upload.js#L149-L160)

空间限制。

<details>
<summary>查看原文（12行）</summary>

```text
      const maxBytes = currentUploadLimitBytes();
      const tooLargeMessage = uploadTooLargeMessage(maxBytes);
      const declared = Number(req.headers['content-length']);
      const hasDeclared = Number.isFinite(declared) && declared > 0;
      // 流式落盘：边收边写 .tmp 文件、边更新 sha256，完成后 rename 发布 —
      // 不把整个文件缓冲在内存里。.tmp 在同目录，rename 为同设备原子操作；失败路径
      //（超限/磁盘不足/超时/写错误）由 ws 'close' 清理临时文件。
      const dir = ensureUploadDir();
      const free = freeDiskBytes(dir);
      const diskLimit = free === null ? maxBytes : Math.max(0, free - UPLOAD_DISK_HEADROOM_BYTES);
      const effectiveLimit = Math.min(maxBytes, diskLimit);
      const rejectEarly = (code, error) => {
```

</details>

**依据 4 · 源码核查**：[src/client/plugin-apply.js:380-385](https://github.com/elysia395/dsh-wallpaper-engine/blob/50771da0d98aefe75ab07248d90694e88d1ee043/src/client/plugin-apply.js#L380-L385)

预热释放。

```text
        // 而且 prep 的兜底定时器之后仍会 commit（往已卸载的插件里建层）。
        cancelRotationPrepare();
        disposePreparedMedia();
        // 预热槽位同一条纪律：留着就是一个没有句柄的解复用器（页面关闭前不会自己走）。
        disposeWarmVideo();
        // 每一层的收尾都归它自己：画布层摘节点 + 解绑监听与 rAF；视差层摘监听、rAF 与 body
```

**依据 5 · 源码核查**：[src/client/plugin-apply.js:529-531](https://github.com/elysia395/dsh-wallpaper-engine/blob/50771da0d98aefe75ab07248d90694e88d1ee043/src/client/plugin-apply.js#L529-L531)

样式层撤销。

```text
        // 交给服务的 disposer 把令牌还原（实测干净）；这里只保证调用一次
        try { if (layer) layer.dispose(); } catch { /* ignore */ }
        try { if (typeLayer) typeLayer.dispose(); } catch { /* ignore */ }
```

#### 缺口

- 缓存回收与素材费用无统一实测。
  **影响**：不建议直接迁移整库。
  **进一步探讨**：比较相同会话使用前后缓存、人工调校时间和资源占用。

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 怎样验证读写体验？

**研究主题**：新假设与验证

#### 完整回答

可在用户输入期间把动态背景暂时换成静帧，同时保留面板降频作为对照。若主要干扰来自动态画面，静帧应降低误读和输入迟滞；若主要来自玻璃遮罩与配色，暂停可能毫无帮助。

#### 证据与依据

**依据 1 · 源码核查**：[src/client/media-frame.js:178-186](https://github.com/elysia395/dsh-wallpaper-engine/blob/50771da0d98aefe75ab07248d90694e88d1ee043/src/client/media-frame.js#L178-L186)

已有绘制节流可作基线。

```text
  const minInterval = softRender
    ? SOFT_RENDER_MIN_INTERVAL_MS
    : weEcoDraw
      ? WE_ECO_MIN_INTERVAL_MS
      : WE_DRAW_MIN_INTERVAL_MS;
  if (weLastDrawAt === 0 || now - weLastDrawAt >= minInterval) {
    weLastDrawAt = now;
    weDrawFrame();
  }
```

**依据 2 · 源码核查**：[src/media-prep/prepare.js:102-110](https://github.com/elysia395/dsh-wallpaper-engine/blob/50771da0d98aefe75ab07248d90694e88d1ee043/src/media-prep/prepare.js#L102-L110)

已有静态降级可借鉴。

```text
      prepareSceneLiveStage(w, prep, onReady, () => {
        if (w.sceneVideo) {
          prep.kind = "sceneVideo";
          prepareVideoProbe(w.sceneVideo, w.frameUrl || w.preview, prep, onReady,
            () => prepareSceneStaticStage(w, prep, onReady, onFail));
          return;
        }
        prepareSceneStaticStage(w, prep, onReady, onFail);
      });
```

#### 缺口

- 静态切换自身可能产生卡顿。
  **影响**：不计作现有改善。
  **进一步探讨**：交叉测试默认背景、面板节流与输入静帧，记录错读、按键延迟和切换停顿，无改善或切换更慢即否决。

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)
