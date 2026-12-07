# DSH Wallpaper Engine

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)

源码版本：[29e169b](https://github.com/elysia395/dsh-wallpaper-engine/tree/29e169be29f48234d72f85e7b0202698b1566477)

<!-- BEGIN META -->
[![GitHub ★ 9,003](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=9%2C003&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/elysia395/dsh-wallpaper-engine) [![npm 30d 101,182](https://img.shields.io/static/v1?label=npm+30d&message=101%2C182&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-plugin-wallpaper-engine) [![最新发布 2026-12-04](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-04&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-plugin-wallpaper-engine)
<!-- END META -->

> **功能**：把 Wallpaper Engine 场景、网页、视频和本地图片作为 DSH Web 背景，并提供玻璃主题、字体和播放控制。

> **亮点**：在同一选择器按格式展示已有壁纸，并以实时场景、视频和静帧的回退保留可用表面；玻璃开关可分层调整背景与设置可读性。[Q01](#research-q01) [Q03](#research-q03)

> **主要限制**：透明设置窗仍可能影响文字对比度和叠层遮罩，实时素材涉及渲染与来源边界；停用外观和删除上传文件应分别处理。[Q02](#research-q02) [Q03](#research-q03) [Q04](#research-q04)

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
  - [Q01 · 在 DSH Web 交付壁纸比静态背景多了什么？](#detail-section-11)
  - [Q02 · 宿主路径和素材来源分别有哪些边界？](#detail-section-12)
  - [Q03 · 透明设置窗会改哪些层，需要为易读性付出什么？](#detail-section-13)
  - [Q04 · 怎样从低成本试用退出而不改素材库存？](#detail-section-14)
  - [Q05 · 如何验证透明窗和播放让路是否值得继续用？](#detail-section-15)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：已有可信本地壁纸的用户，可以在 DSH Web 保留对话操作并选取壁纸与合适的文本背景。[Q01](#research-q01)

普通浅深主题、独立系统壁纸和静态 CSS 背景都能改变外观；插件把已有场景、素材选择和对话文字的承载面集中到客户端。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 图像与视频壁纸 | 使用可信素材作对话背景 | 依赖媒体兼容与目标显示 |
| 场景实时与回退 | 以可用内容代替实时失败 | 静帧不证明实时场景成功 |
| 玻璃设置窗 | 调整设置页的背景和遮罩 | 依赖玻璃表面策略，亮背景可能影响可读性 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| DSH Web 和匹配 Node | 是 | 加载宿主和客户端 | 恢复原生主题 |
| 已获准本地媒体 | 展示必需 | 提供图片、视频及场景 | 改用静图 |
| 可用玻璃子包 | 玻璃样式必需 | 处理设置窗和表面令牌 | 回到宿主主题 |
| 可用反代理与运行时 | 远端场景才需 | 访问媒体并渲染 | 从本地可信静图开始核查 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 准备 | 用户在临时配置选可信本地图 | 浏览和设置文字清楚 |
| 核对 | 用户看当前类型和有无回退 | 静帧与实时效果分别判断 |
| 退出 | 用户暂停并恢复原生主题 | 底色和交互恢复，保留素材库存 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次 | 宿主及素材空间未知 | 确认版本和素材格式 | 真实安装时长未知 |
| 持续 | 解码、合成及缓存未知 | 确认可读性和响应 | 透明开关不提供性能承诺 |
| 失败恢复 | 卸载和缓存占用未知 | 停用并复核原生外观 | 不因停止显示删除文件 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 展示 | 多媒体分流与场景回退 | 实际素材首帧和兼容性 |
| 设置窗 | 透明底色和遮罩条件化 | 文字对比和额外对话框表现 |
| 暂停 | 设置窗进入遮挡处理 | 用户交互及资源收益 |

> **思考**：透明设置窗仍可能影响文字对比度和叠层遮罩，实时素材涉及渲染与来源边界；停用外观和删除上传文件应分别处理。[Q02](#research-q02) [Q03](#research-q03) [Q04](#research-q04)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：在同一选择器按格式展示已有壁纸，并以实时场景、视频和静帧的回退保留可用表面；玻璃开关可分层调整背景与设置可读性。[Q01](#research-q01) [Q03](#research-q03)

URL 拼接集中处理挂载，设置样式按窗作用域命中，监听通过 client fiber 清理。body 遮罩令牌仍可能影响同屏叠层。[Q02](#research-q02) [Q03](#research-q03)

<a id="detail-section-5"></a>

### 1.4 主要限制

透明设置窗仍可能影响文字对比度和叠层遮罩，实时素材涉及渲染与来源边界；停用外观和删除上传文件应分别处理。[Q02](#research-q02) [Q03](#research-q03) [Q04](#research-q04)

<a id="detail-section-6"></a>

### 1.5 使用建议

先用一张可信本地静图核对文字和设置窗。看到字迹不清、输入迟滞或覆盖无法切回时停用动态背景，避免把素材删除当成停止播放。[Q04](#research-q04)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定源码支持格式分流、设置写入、玻璃主题和播放让路。真实兼容、视觉效果和成本未实测。

- 已检查：作者 README、包清单、源码路径 README.md、src/media-prep/prepare.js、lib/wallpaper-scan.js、lib/index.js、src/core/api-client.js、packages/media-bridge/lib/routes/upload.js、docs/CHANGELOG.md、src/client/media-frame.js、src/panel-tabs/appearance.js、src/client/picker-component.js、packages/glass/src/glass-css.js、src/ui/glass-theme.js、src/wallpaper/settings-yield.js、src/client.js、package.json、src/client/plugin-apply.js 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：覆盖固定根组件、媒体回退、安全入口、透明设置窗及清理路径。未执行宿主、渲染、工坊下载或上传删除，也未核查所有可选子包。
- 下一步：在固定分辨率下对照同一静图、短视频与设置窗配置，分别记录文字可读性、键入响应及停用结果。[Q04](#research-q04) [Q05](#research-q05)

**分析版本**

- **仓库**：[elysia395/dsh-wallpaper-engine](https://github.com/elysia395/dsh-wallpaper-engine)
- **版本号**：1.5.2（[固定提交 29e169b](https://github.com/elysia395/dsh-wallpaper-engine/tree/29e169be29f48234d72f85e7b0202698b1566477)）
- **版本日期**：2026-12-06（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

可将文字辨认与输入响应作为透明程度和播放让路的共同验收，判断能否同时改善外观与日常使用。该方案未验证。[Q05](#research-q05)

在固定分辨率下对照同一静图、短视频与设置窗配置，分别记录文字可读性、键入响应及停用结果。[Q04](#research-q04) [Q05](#research-q05)

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 68 | 14892 | — | — | 462001 |
| .cjs | source | 3 | 504 | 440 | 40 | — |
| .mjs | source | 13 | 3573 | 2003 | 1429 | — |
| .js | source | 261 | 87592 | 57889 | 28239 | — |
| .mjs | test | 201 | 99306 | 72912 | 22957 | — |

</details>

**活跃度**

[![Issue 未关闭 10](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=10&color=737b86&logo=github)](https://github.com/elysia395/dsh-wallpaper-engine/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 69](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=69&color=737b86&logo=github)](https://github.com/elysia395/dsh-wallpaper-engine/issues?q=is%3Aissue+created%3A2026-11-07T02%3A09%3A08.030Z..2026-12-07T02%3A09%3A08.030Z) [![近30天关闭 86](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=86&color=737b86&logo=github)](https://github.com/elysia395/dsh-wallpaper-engine/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-07T02%3A09%3A08.030Z..2026-12-07T02%3A09%3A08.030Z)



统计日期：2026-12-07。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：使用可信本地壁纸时，怎样确认 DSH Web 最终展示、文字可读和退出原主题？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 在 DSH Web 交付壁纸比静态背景多了什么？

**研究主题**：场景与需求、贡献与相对优势、功能与机制

#### 完整回答

已有可信 Wallpaper Engine 素材的 DSH Web 用户，可以把原本系统层的主题内容放到聊天舞台，同时分别调整壁纸显示和文本承载面。合格结果是确定所选素材确实出现、文本仍可读、可以暂停或回到原主题。原生浅深主题更易维护，简单的静态图更轻便；增量是同一选择器按已有媒体分流。图片先尝试就绪并允许慢图继续加载，视频直接交给播放层避免另起预热解码，场景实时探测失败则按已有内嵌视频和静态帧回退。已展示的静帧可能只是回退，不能据它判断实时效果已可用。应用型壁纸不在支持白名单内。

#### 证据与依据

**依据 1 · 作者声明**：[README.md:66-84](https://github.com/elysia395/dsh-wallpaper-engine/blob/29e169be29f48234d72f85e7b0202698b1566477/README.md#L66-L84)

作者区分格式与可以带进对话的效果。

<details>
<summary>查看原文（19行）</summary>

```text
<h2 id="主要能力"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/readme/section-features-dark.png"><img src="assets/readme/section-features-light.png" alt="能做什么" width="1440"></picture></h2>

- **壁纸**：Scene / Web 实时渲染，Video 直接播放；支持自定义图片 / 视频上传与 WE 项目目录。
- **外观**：设置窗、对话区与侧栏液态玻璃；配色、透明度、模糊、边框与字体可调。
- **玻璃子包**：液态玻璃是独立子包行 `wallpaper-engine-glass`，可在插件管理器单独停用；停用后，除内容区壁纸外界面回到宿中原生外观，壁纸、字体与吉祥物等功能不受影响。
- **扩展**：吉祥物、会话头像、点击 / 拖尾特效、3D 视差；可选桌宠联动 [dsh-pet-dshwe](https://github.com/Fish-under-sea/dsh-pet-dshwe)（dsh-pet 全量 fork），设置页卡片可一键安装，未装 / 关闭 / 版本过旧时回落原生吉祥物。
- **壁纸库**：浏览并下载 Steam 创意工坊壁纸（首次扫码登录，之后免密）、筛选、隐藏 / 恢复、删除自己下载的壁纸、自动轮播；外观预设整套导入导出。

<h2 id="支持哪些壁纸"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/readme/section-formats-dark.png"><img src="assets/readme/section-formats-light.png" alt="支持哪些壁纸类型" width="1440"></picture></h2>

| 类型 | 在 DSH 中的路径 | 支持情况 |
|---|---|---|
| **Scene（场景）** | 内置 WebWallGL 实时渲染，失败时按降级链回退 | 支持，不需要 WE 在后台运行 |
| **Web（网页）** | 网页挂载、WE API 注入与沙箱隔离 | 支持；效果取决于网页与浏览器能力 |
| **Video（视频）** | 浏览器播放，配合转码、帧率上限与暂停控制 | 支持 |
| **Picture（图片 / 幻灯片项目）** | 读取 WE `preset` 项目的图片目录，按 WE 里设的周期在本机交叉淡化轮播 | 支持；图片不上传、留在本机 |
| **自定义图片 / 视频** | 上传本地 JPG / PNG / MP4 | 支持，文件保存在本机 |

Application（应用）类壁纸需要启动第三方程序，**不支持**，也不会进入壁纸库或轮播候选。
```

</details>

**依据 2 · 源码核查**：[src/media-prep/prepare.js:59-84](https://github.com/elysia395/dsh-wallpaper-engine/blob/29e169be29f48234d72f85e7b0202698b1566477/src/media-prep/prepare.js#L59-L84)

图片和视频的不同提交时点。

<details>
<summary>查看原文（26行）</summary>

```text
function prepareWallpaper(w, prep, onReady, onFail) {
  if (!w) { onFail(); return; }
  if (w.type === "image") {
    prep.kind = "image";
    // headless 验证环境无 Image → 同步直通（验收脚本同步断言切换结果）。
    if (typeof Image !== "function") { onReady(); return; }
    const img = new Image();
    prep.probeMedia = img;
    img.onload = () => { adoptProbe(prep, { ready: true }); onReady(); };
    img.onerror = () => { releaseProbeMedia(prep); onFail(); };
    prepTimeout(prep, () => { adoptProbe(prep); onReady(); }); // 慢图兜底提交（元素在新层继续加载）
    img.alt = "";
    img.draggable = false;
    img.className = "we-media we-media--fit";
    img.src = w.media;
    return;
  }
  if (w.type === "video") {
    prep.kind = "video";
    // 视频类壁纸不跑「就绪后切换」的准备链：选中即播。
    // 准备链会另起一个 video 元素在后台 load() + play() 做预热领养 —— 对视频
    // 壁纸这意味着双解码（4K 下可见画面卡顿），而且预热元素带着 poster 进层，
    // 观感就是「GIF→静态图→正片」的整套加载流程。轮换到视频时直接提交，加载
    // 窗口由交叉渐变盖住。
    onReady();
    return;
```

</details>

**依据 3 · 源码核查**：[src/media-prep/prepare.js:86-118](https://github.com/elysia395/dsh-wallpaper-engine/blob/29e169be29f48234d72f85e7b0202698b1566477/src/media-prep/prepare.js#L86-L118)

场景回退与布置条件。

<details>
<summary>查看原文（33行）</summary>

```text
  if (w.type === "scene") {
    // 优先级不变量（与 buildMedia 一致）：live > sceneVideo > 静态帧。
    // live 探测失败回退 sceneVideo（host 对每个 scene 都 mint
    // sceneVideo URL，是否有内嵌视频只有请求后才知道），404/解码失败再降
    // 出图来源；那一帧拿不到 → preview → onFail 跳过。
    const liveSel = {
      type: "scene", id: w.id,
      sceneLiveSrc: w.sceneLiveSrc || null,
      objectFit: selection.objectFit,
      sceneLiveFps: selection.sceneLiveFps,
      sceneLive: selection.sceneLive,
      sceneLiveFailures: selection.sceneLiveFailures, sceneAutoQuality: selection.sceneAutoQuality,
    };
    if (liveRenderEnabled(liveSel) && !prepareLiveExhausted(w.id)) {
      prepareSceneLiveStage(w, prep, onReady, () => {
        if (w.sceneVideo) {
          prep.kind = "sceneVideo";
          prepareVideoProbe(w.sceneVideo, w.frameUrl || w.preview, prep, onReady,
            () => prepareSceneStaticStage(w, prep, onReady, onFail));
          return;
        }
        prepareSceneStaticStage(w, prep, onReady, onFail);
      });
      return;
    }
    if (w.sceneVideo) {
      prep.kind = "sceneVideo";
      prepareVideoProbe(w.sceneVideo, w.frameUrl || w.preview, prep, onReady,
        () => prepareSceneStaticStage(w, prep, onReady, onFail));
      return;
    }
    prepareSceneStaticStage(w, prep, onReady, onFail);
    return;
```

</details>

**依据 4 · 源码核查**：[lib/wallpaper-scan.js:70-94](https://github.com/elysia395/dsh-wallpaper-engine/blob/29e169be29f48234d72f85e7b0202698b1566477/lib/wallpaper-scan.js#L70-L94)

扫描支持种类及入口白名单。

<details>
<summary>查看原文（25行）</summary>

```text
  const realContained = containedReal || isContainedRealSync;
  // WE 图片扩展名：`image` 类型（单图 / 幻灯片项目）的判定真源。
  const IMAGE_EXT_RE = /\.(jpe?g|png|webp|gif|bmp|avif)$/i;

  function inferType(file) {
    if (/\.(mp4|webm|mkv|avi|mov)$/i.test(file)) return 'video';
    if (/\.(html?|js)$/i.test(file)) return 'web';
    if (IMAGE_EXT_RE.test(file)) return 'image';
    return 'scene';
  }

  // `application` 已从白名单移除（对齐 WE 2.8.49：应用壁纸会拉起本地程序，官方整类下架）。
  const KINDS = ['scene', 'video', 'web', 'image'];
  // 入口文件扩展名必须与声明类型一致：`"type": "web"` 却指向 `.exe`、或 `"type": "scene"`
  // 却指向 `.ps1` 的包一律不登记（伪装 Scene 壁纸事件的同款形态）。
  const ENTRY_EXT_BY_KIND = {
    scene: new Set(['pkg', 'json']),
    web: new Set(['html', 'htm', 'js']),
    video: new Set(['mp4', 'webm', 'mkv', 'mov', 'avi', 'm4v']),
    image: new Set(['jpg', 'jpeg', 'png', 'webp', 'gif', 'bmp', 'avif']),
  };
  function entryExtAllowed(kind, fileRel) {
    const allow = ENTRY_EXT_BY_KIND[kind];
    if (!allow || typeof fileRel !== 'string' || !fileRel) return false;
    return allow.has(extOf(fileRel));
```

</details>

#### 缺口

- 实际素材库的首帧、各种场景的动态成功率未知。
  **影响**：首批试用适合确定格式的可信本地素材，不能把目录收录视作完全兼容。
  **进一步探讨**：分别记录同一目标宿主的静图、短视频和自有场景是否为实时或回退。

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 宿主路径和素材来源分别有哪些边界？

**研究主题**：依赖、兼容与流程、缺陷与关键质疑

#### 完整回答

Cordis 根服务依赖 Web 服务并为关联子包提供共享宿主对象，客户端由 profile 载入。API 拼接将反向代理挂载路径集中处理，已带此前缀和完整 URL 不重复拼接，但不能证明任何代理都会转发库存和媒体请求。媒体扫描拒绝明确的 application 并把已知声明类型和入口扩展关联；上传额外检查文件头后才继续接受，不因格式检查就证明内容可信。作者说明新增路径及工坊包入库防护。Web 与 Scene 的实时路径仍需要独立核查来源及渲染隔离，尤其运行同一宿主会话的内容。无需为可控的首次试用引入第三方 Web 素材。

#### 证据与依据

**依据 1 · 源码核查**：[lib/index.js:183-208](https://github.com/elysia395/dsh-wallpaper-engine/blob/29e169be29f48234d72f85e7b0202698b1566477/lib/index.js#L183-L208)

宿主服务与子包注入边界。

<details>
<summary>查看原文（26行）</summary>

```text
export const inject = ['webServer'];

export function apply(ctx) {
  // 注册面容错（只吞本插件命名空间内的"重复路由" = 1.3.3 残留；其余错误照抛）。
  // JSDoc 与边界见 lib/host-boot.js 的 tolerantWebServer。告警用惰性闭包：log 在本次 apply
  // 稍后由 createHostSession 产出，而回调只在注册期（log 已就绪）才可能被调用。
  const webServer = tolerantWebServer(ctx.webServer, (route, err) => {
    try {
      log('skip stale route ' + String(route && route.path) + ': ' + String((err && err.message) || err), 'warn');
    } catch { /* ignore */ }
  });
  if (!webServer || typeof webServer.register !== 'function') {
    return () => {}; // defensive: never expected in practice
  }

  // 0a. 跨包服务面（ADR-0014 S5.1 / S5.4，P-A 的 B 方案）─────────────────────────
  // 子包宿主半边 `export const inject = ['wallpaperEngineHost']`，靠这一个服务拿到
  // 冻结键集 / 拆卸交接 / 纯符号面；`provide` 由 cordis 记在**主包自己的 fiber** 上，
  // 主包一卸服务即撤销 ⇒ 子包 fiber 随之 park（D-13 B「关主包 = 关整族」的物理基础）。
  // 判据：test/verify-subpackage-purity.mjs（子包半边零主包说明符 + inject 名逐字对账）。
  // S5c 刀2（R-1）：服务值现在带第七键 `apply`（9 族路由的 per-apply 实例/引用面）。它必须是
  // **惰性**访问器 —— 本行在 `createHostSession()` 之前执行，`applyView` 此刻还不存在；读取发生
  // 在子包 apply / 组件行装载时（都晚于本函数返回）。判据 test/verify-token-domain.mjs（token
  // 铸造点与消费点必须同一份 `mediaMap`/`serveFile`）。
  let applyView = null;
  provideSubpackageHost(ctx, { applyView: () => applyView });
```

</details>

**依据 2 · 源码核查**：[src/core/api-client.js:51-75](https://github.com/elysia395/dsh-wallpaper-engine/blob/29e169be29f48234d72f85e7b0202698b1566477/src/core/api-client.js#L51-L75)

代理前缀归一化与完整地址的行为。

<details>
<summary>查看原文（25行）</summary>

```text
function apiMountPrefix() {
  return typeof weAppBase === 'function' ? weAppBase() : '';
}

/**
 * 纯拼接核：挂载前缀作为**入参**（前缀来源不参与拼接，于是可以在 Node 里逐条测）。
 * `mount` 预期已由 app-mount 归一化（空串 = 站点根）；这里只做一次防御性去尾斜杠。
 */
function apiUrlWithMount(path, mount) {
  const p = String(path == null ? '' : path);
  // 绝对 URL = 带 scheme 的任何地址（含 dsh-app:// 等自定义协议）——只认 http(s) 的话，
  // 会把这类地址在自定义协议 origin 下重新拼接成畸形路径（实测症状：
  // 应用侧封面恒 404，而同路径 curl 200）。
  if (/^[a-z][a-z0-9+.-]*:/i.test(p) || p.startsWith('data:') || p.startsWith('blob:')) return p;
  const m = String(mount == null ? '' : mount).replace(/\/+$/, '');
  // 已经带挂载前缀的路径必须认得出来（apiUrl 会作用在宿主给的 URL 与二次处理的常量上，
  // 不认就变成 /app/Harness/dsh/app/Harness/dsh/wallpaper-engine/...）。
  if (m && p.startsWith(m + BASE)) return p;
  if (p.startsWith(BASE)) return m + p;
  return m + BASE + (p.startsWith('/') ? p : '/' + p);
}

/** 拼出带前缀的 URL（挂载前缀来自 app-mount；根路径部署下为空串 ⇒ 与改动前逐字节相同）。 */
function apiUrl(path) {
  return apiUrlWithMount(path, apiMountPrefix());
```

</details>

**依据 3 · 源码核查**：[lib/wallpaper-scan.js:175-205](https://github.com/elysia395/dsh-wallpaper-engine/blob/29e169be29f48234d72f85e7b0202698b1566477/lib/wallpaper-scan.js#L175-L205)

拒绝应用型与已声明类型入口验证。

<details>
<summary>查看原文（31行）</summary>

```text
  async function readProjectP(dir) {
    const pj = join(dir, 'project.json');
    // 「没有 project.json」是常态（目录里可能是别的东西）⇒ 不算 I/O 失败，不通知严格钩子。
    if (!(await pathExistsP(pj))) return null;
    try {
      const o = JSON.parse(await readFile(pj, 'utf8'));
      if (!o || typeof o !== 'object') return null;
      const declared = typeof o.type === 'string' ? o.type.toLowerCase() : '';
      // `file` 可以是媒体文件，也可以是 preset 类型的图片路径；空串等同"没有 file"。
      let file = typeof o.file === 'string' && o.file !== '' ? o.file : null;
      let type;
      let slides = [];
      let slideIntervalMs = null;
      if (file) {
        // Application 类型整类拒绝（不是"降级成 scene"：降级会让它继续留在库里）。
        if (declared === 'application') return null;
        type = declared ? (KINDS.includes(declared) ? declared : 'scene') : inferType(file);
        // 只对**显式声明且声明合法**的类型做强绑定：未知类型仍按历史语义落 `scene`
        //（C5 契约），此时扩展名本来就不参与判定，强绑定会把合法的老包判死。
        const declaredKnown = declared !== '' && KINDS.includes(declared);
        if (declaredKnown && !entryExtAllowed(type, file)) return null;
        if (type === 'image') slides = [file];
      } else {
        // 单图 / 幻灯片项目：真身在 preset 里（`file` 常缺省）⇒ 看 preset；
        // 没有 preset 的老项目仍按"缺主文件"丢弃。
        const picture = await readPictureProjectP(dir, o);
        if (!picture) return null;
        if (!entryExtAllowed('image', picture.file)) return null;
        file = picture.file;
        slides = picture.slides;
        slideIntervalMs = picture.slideIntervalMs;
```

</details>

**依据 4 · 源码核查**：[packages/media-bridge/lib/routes/upload.js:170-191](https://github.com/elysia395/dsh-wallpaper-engine/blob/29e169be29f48234d72f85e7b0202698b1566477/packages/media-bridge/lib/routes/upload.js#L170-L191)

上传按文件头拒绝不符。

<details>
<summary>查看原文（22行）</summary>

```text
          return;
        }
        if (!magicChecked) {
          headBuf = headBuf.length ? Buffer.concat([headBuf, c]) : c;
          if (headBuf.length >= 12) {
            magicChecked = true;
            if (!matchesUploadMagic(headBuf, ext)) {
              fail(415, { error: '文件内容与声明格式不符（声明 ' + ext + '）' });
              return;
            }
          }
        }
        hash.update(c);
        // 背压：写流缓冲满时暂停读取，drain 后恢复。
        if (!ws.write(c)) req.pause();
      });
      ws.on('drain', () => { if (!failed) req.resume(); });
      req.on('end', () => {
        if (failed) return;
        // 不足 12 字节 ⇒ 不可能是合法媒体文件（连魔数都凑不齐）。
        if (!magicChecked) {
          fail(415, { error: '文件内容过短，不是有效媒体文件' });
```

</details>

**依据 5 · 作者声明**：[docs/CHANGELOG.md:76-84](https://github.com/elysia395/dsh-wallpaper-engine/blob/29e169be29f48234d72f85e7b0202698b1566477/docs/CHANGELOG.md#L76-L84)

作者描述当前防护范围，本轮使用代表性路径核对。

```text
#### 安全加固（#457）

- **加固：不可信壁纸包不再能读宿主文件、夹带可执行文件或调用宿主接口（#457）**。
  - `project.json` 的 `file` / `preview` / `slides` / `preset.customdirectory` 全部走路径围栏：词法包含判定 + `lstat` / `realpath` 失败即拒绝；越界 `file` 整条丢弃，越界 `preview` 只丢预览，`slides` 逐条过滤，越界声明不再拿去探存在性。
  - 工坊包落盘**前**安检：可执行 / 系统脚本扩展名、非 `web` 包的 `.js`、`MZ` + `PE` 伪装、符号链接、`application` 类型一律拒绝；先安检后删旧目录，失败保留上一份完好副本。
  - `/upload` 校验首块 12–16 字节魔数（PNG / JPEG / WebP / GIF / MP4），伪装扩展名回 415 并清 `.tmp`。
  - 壁纸入口 HTML 的**顶层导航**下发 `Content-Security-Policy: sandbox allow-scripts; frame-ancestors 'none'`；iframe 装载路径不加（保持已验证的渲染链）。
  - 注入标记从固定字面量改成每进程随机；渲染页 `src` / `mediaBase` 只放行同源或本机回环；occlusion 桥补 `origin` 校验；macOS Keychain 改 `security -i` + stdin；Linux MPRIS / Spotify 封面走安全抓取器；缓存 ffmpeg 解析后按摘要复核；Windows junction 判定修正。
  - **行为变更**：`application` 类型壁纸不再被登记（对齐 WE 2.8.49 的下架策略）；本地残留会从清单里消失。
```

**依据 6 · 源码核查**：[src/client/media-frame.js:270-283](https://github.com/elysia395/dsh-wallpaper-engine/blob/29e169be29f48234d72f85e7b0202698b1566477/src/client/media-frame.js#L270-L283)

代码注释明确同源实时框架的依赖与隔离范围。

<details>
<summary>查看原文（14行）</summary>

```text
// scene.pkg 壁纸的实时播放形态：同源 iframe 加载 WebWallGL 渲染页
//（/scene-live：lib/webwallgl/ 的适配页 + npm 依赖 webwallgl 的引擎），由它 fetch
// /scene-files/<token>/scene.pkg 自行解析渲染（LZ4/TEX/DXT 解码、HLSL→GLSL、
// 粒子/脚本/音频全在渲染页内）。父页面经 contentWindow 直接调用渲染页的
// window.__wp 控制面（pause/resume/setVolume/setFit/pushPointer），并轮询
// __wpStats.frame() 作心跳：首帧超时 / 运行期失联 → 按壁纸记失败并降级回
// sceneVideo → 静态帧链（buildMedia 优先级自动重排）。
// 同源且不加 sandbox：sandbox 会产生 opaque origin，contentWindow.__wp 将
// 无法访问；场景作者脚本隔离在渲染页自己的 SceneScript 沙箱内，与 DSH 宿主
// API 无缘，安全边界只由同源 + 渲染页自有沙箱提供。同源还保住了父页面
// backdrop-filter（液态玻璃）对 iframe 合成结果的采样。
// 实时渲染形态的适用判定：场景（scene.pkg 走 WebWallGL 场景管线）与
// 网页（入口 HTML 走 WebWallGL 的 web 挂载 + 注入 WE shim）共用同一开关
// （sceneLive，默认开）、同一失败记忆与同一套心跳看护。
```

</details>

#### 缺口

- 没有各部署的反代、媒体来源实际网络行为与 Web 运行隔离结果。
  **影响**：无法确认未知第三方网页素材适合和常用 DSH profile 一起使用。
  **进一步探讨**：从本地可信图片开始，单独检查反代挂载前缀和受控媒体请求。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 透明设置窗会改哪些层，需要为易读性付出什么？

**研究主题**：工程质量与复用、缺陷与关键质疑

#### 完整回答

透明设置窗开关只在非侧栏的玻璃设置且对应表面未保留原生时显示。选择状态为真时，选择器渲染带相应属性的根节点；玻璃 CSS 要求对话框被运行层标记为设置窗且内含壁纸选择器，才清背景层和渐变，不关闭各自的雾化与折射状态。返回通用设置后选择器不再匹配，但遮罩变量位于 body，设置页打开期间叠出的其他对话框也可能继承透明遮罩。界面明示亮壁纸可能降低对比度。主题重申等待宿主配置合并且要求玻璃子包可用。设置窗口让路则由另一个标记进入遮挡判断，让播放端暂停；降低某类绘制帧数、减少合成开销和输入延迟是不同指标，带动态纹理时不能从透明与静止样式本身推断性能。

#### 证据与依据

**依据 1 · 源码核查**：[src/panel-tabs/appearance.js:25-43](https://github.com/elysia395/dsh-wallpaper-engine/blob/29e169be29f48234d72f85e7b0202698b1566477/src/panel-tabs/appearance.js#L25-L43)

开关显示条件及文本可读性提示。

<details>
<summary>查看原文（19行）</summary>

```text
    const glassUnavailable = typeof glassComponentAvailable === "function" && !glassComponentAvailable();
    // #508：设置窗口逐面策略为「保留原生」时，新开关的两条 CSS 规则都不会匹配
    //（对话框没有 data-we-surface-runtime）⇒ 不画这一行，避免留下点了没反应的死开关。
    const settingsWindowNative = ((sel.glassSurfacePolicy || {})["settings-window"] || "auto") === "native";
    const canClearCards = typeof onGlassSettingsCardsClear === "function";
    const canClearWindow = typeof onGlassSettingsWindowClear === "function" && !settingsWindowNative;
    const chatVeilLocked = themeMode === "glass";
    const showMode = !ctx.themePart || ctx.themePart === "mode";
    const showThinking = !ctx.themePart || ctx.themePart === "thinking";
    return React.createElement(React.Fragment, null,
    showMode && !isSidebar && !glassUnavailable && themeMode === "glass"
      && (canClearCards || canClearWindow)
      && React.createElement("div", { className: "we-picker__section", key: "clear-settings-cards" },
        canClearCards && switchRow(weT("透明设置卡片"), sel.glassSettingsCardsClear === true, onGlassSettingsCardsClear, {
          hint: weT("去掉设置分组卡片的底色，透出设置窗口的玻璃。"),
        }),
        canClearWindow && switchRow(weT("透明设置窗底色"), sel.glassSettingsWindowClear === true, onGlassSettingsWindowClear, {
          hint: weT("仅在壁纸引擎设置页去掉设置窗的底色与遮罩；雾化、折射与卡片底色仍按各自设置生效。壁纸较亮时文字对比度可能下降。"),
        }),
```

</details>

**依据 2 · 源码核查**：[src/client/picker-component.js:711-719](https://github.com/elysia395/dsh-wallpaper-engine/blob/29e169be29f48234d72f85e7b0202698b1566477/src/client/picker-component.js#L711-L719)

选择状态转为精确 DOM 属性。

```text

  return React.createElement("div", {
    className: "we-picker",
    "data-we-cards": sel.pickerLayout,
    "data-we-settings-cards-clear": sel.glassSettingsCardsClear === true ? "" : undefined,
    "data-we-settings-window-clear": sel.glassSettingsWindowClear === true ? "" : undefined,
    ref: pickerRootRef,
  },
    // ── Card header (mirrors the skin-center's pluginCard header): plugin
```

**依据 3 · 源码核查**：[packages/glass/src/glass-css.js:1768-1789](https://github.com/elysia395/dsh-wallpaper-engine/blob/29e169be29f48234d72f85e7b0202698b1566477/packages/glass/src/glass-css.js#L1768-L1789)

CSS 作用域及 body 遮罩边界。

<details>
<summary>查看原文（22行）</summary>

```text
  /* #508：仅在液态玻璃接管壁纸引擎设置页且开启「透明设置窗底色」时，去掉设置窗玻璃底色、
     渐变薄纱与宿主 Modal 遮罩；玻璃雾化、折射（glassOptics）与卡片底色仍按各自设置生效，
     切到 DSH 通用设置时 .we-picker 卸载，:has() 立即停止匹配并恢复原玻璃。
     ⚠️ 遮罩令牌只能挂 body：宿主 Modal 遮罩节点没有稳定类名，也不是对话框的后代，挂不到
     单个节点上。代价是开关期间从设置页再弹出的其它 role="dialog" 也会继承透明遮罩 —— 已知
     边界；宿主若提供遮罩锚点，应收窄到那个节点。
     ⚠️ 性能：两条 body 级 :has() 会进入样式失效传播；匹配只在设置页挂载/卸载、开关翻转与
     壁纸引擎分区切换时变化（设置窗打开期间内容基本静态）。后续若样式重算回归，优先复测这里。 */
  body[data-we-glass-page][data-we-glass-window]:not([data-we-glass-fallback]):has([role="dialog"][data-we-surface-runtime="settings-window"] [data-slot="settings.section"] .we-picker[data-we-settings-window-clear]) {
    --dsw-alias-bg-mask-1: transparent;
  }
  body[data-we-glass-page][data-we-glass-window]:not([data-we-glass-fallback]) [role="dialog"]:has([data-slot="settings.section"] .we-picker[data-we-settings-window-clear]):where([data-we-surface-runtime="settings-window"]) {
    --dsw-alias-bg-layer-1: transparent;
    --dsw-alias-bg-layer-2: transparent;
    --dsw-alias-bg-layer-3: transparent;
    /* optics 会用 !important 重绘 ::before 的 background-image，并把本变量排在最后一段；
       不置 none 的话，采样到的白色渐变会被重新画回来。折射走 --we-optics-native，不受影响。 */
    --we-optics-bg: none;
  }
  body[data-we-glass-page][data-we-glass-window]:not([data-we-glass-fallback]) [role="dialog"]:has([data-slot="settings.section"] .we-picker[data-we-settings-window-clear]):where([data-we-surface-runtime="settings-window"])::before {
    background-color: transparent;
    background-image: none;
```

</details>

**依据 4 · 源码核查**：[src/ui/glass-theme.js:229-241](https://github.com/elysia395/dsh-wallpaper-engine/blob/29e169be29f48234d72f85e7b0202698b1566477/src/ui/glass-theme.js#L229-L241)

宿主设置合并与玻璃子包门槛。

<details>
<summary>查看原文（13行）</summary>

```text
function glassThemeReassert() {
  try {
    // 启动竞态：宿主设置还没合并时 selection 是本地缓存/默认值（默认 glass），
    // 这时抢回玻璃会在浅/深模式用户那里闪一下玻璃再恢复。必须等 hostLoaded。
    if (typeof selection === "undefined" || !selection || selection.hostLoaded !== true) return false;
    // 玻璃子包未跑：玻璃主题不可用，别抢回一个没有配方的主题。
    if (typeof glassComponentAvailable === "function" && !glassComponentAvailable()) return false;
    if (selection.themeMode !== "glass") return false;
    if (!glassThemeService) return false;
    if (glassThemeModeOf(glassThemeSnapshot()) === "glass") return false;
    glassThemeLastApplied = "";
    return glassThemeApply("glass", { explicit: true });
  } catch { return false; }
```

</details>

**依据 5 · 源码核查**：[src/wallpaper/settings-yield.js:61-77](https://github.com/elysia395/dsh-wallpaper-engine/blob/29e169be29f48234d72f85e7b0202698b1566477/src/wallpaper/settings-yield.js#L61-L77)

对话框与玻璃标记共同决定设置窗让路。

<details>
<summary>查看原文（17行）</summary>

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
  return true;
```

</details>

**依据 6 · 源码核查**：[src/client.js:1221-1232](https://github.com/elysia395/dsh-wallpaper-engine/blob/29e169be29f48234d72f85e7b0202698b1566477/src/client.js#L1221-L1232)

播放遮挡读取让路标记。

<details>
<summary>查看原文（12行）</summary>

```text
function occlusionReason() {
  if (selection.pauseOnHidden && hiddenHoldActive) return weT("标签页隐藏(pauseOnHidden)");
  if (adapterCaps().blurPause && selection.pauseOnBlur && typeof document !== "undefined"
    && typeof document.hasFocus === "function" && !document.hasFocus()) return weT("窗口失焦(pauseOnBlur)");
  if (selection.pauseOnBattery && weBattery && !weBattery.charging) return weT("电池供电(pauseOnBattery)");
  // #476：设置窗打开时壁纸让路（见 src/wallpaper/settings-yield.js）。
  if (settingsYieldActive()) return weT("设置窗口打开(壁纸让路)");
  return "";
}
function occlusionActive() {
  return occlusionReason() !== "";
}
```

</details>

#### 缺口

- 没有目标主机上清透明前后对比度、合成负载、键入延迟和嵌套对话框测试。
  **影响**：不能将更透明误作更轻或更可读。
  **进一步探讨**：同一素材、同一显示器下分开试玻璃关闭、默认玻璃和透明窗，观察输入与嵌套对话框。

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 怎样从低成本试用退出而不改素材库存？

**研究主题**：效果与总成本、采用判断

#### 完整回答

适合已经使用匹配 DSH Web 的用户先用一张可信本地静图。核对普通设置和对话的文字是否清晰，再考虑短视频；素材加载失败、出现输入回显迟滞、背景使文字难辨或玻璃无法撤回时，恢复原生主题并停用动态壁纸。初始化需要确认 Node、宿主版本和子包，持续成本有解码、合成、缓存以及视觉检查，恢复要区分关闭展示、卸载组件与主动删除。真实删除的处理会解析自定义上传 ID、尝试删除文件，并另行更新元数据；无需为了试用结束触发真实删除。是否完全撤出设置和资源要按目标宿主生命周期复核。

#### 证据与依据

**依据 1 · 源码核查**：[package.json:3-11](https://github.com/elysia395/dsh-wallpaper-engine/blob/29e169be29f48234d72f85e7b0202698b1566477/package.json#L3-L11)

宿主与 Node 版本要求。

```text
  "version": "1.5.2",
  "description": "Wallpaper Engine backgrounds for the DSH web GUI: render your local Wallpaper Engine wallpapers behind the chat — Scene and Web in real time through the bundled WebWallGL engine, Video played directly — with iOS-style liquid glass, adjustable blur/scrim/border/opacity, custom typography and caret, and a liquid-glass makeover of the whole settings window. Prerequisite: DeepSeek Harness 0.2 kernel (including 0.2.0-rc.1/rc.2) and Node.js >=22.12.0. No version restriction on dsh-better-sidebar.",
  "type": "module",
  "engines": {
    "node": ">=22.12.0",
    "dsh": "^0.2.0-rc.1"
  },
  "main": "lib/index.js",
  "types": "lib/types/index.d.ts",
```

**依据 2 · 作者声明**：[README.md:107-113](https://github.com/elysia395/dsh-wallpaper-engine/blob/29e169be29f48234d72f85e7b0202698b1566477/README.md#L107-L113)

作者区分停止播放、清除当前壁纸和原文件。

```text

<h2 id="使用"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/readme/section-usage-dark.png"><img src="assets/readme/section-usage-light.png" alt="使用" width="1440"></picture></h2>

1. 打开 **设置 → Wallpaper Engine → 壁纸库**，或在聊天顶部从吉祥物拉绳进入壁纸仓库。
2. 在页内壁纸库选择缩略图，按需调整播放与外观；修改即时生效并保存到宿主端。
3. 暂停 / 播放只控制当前播放；清除当前壁纸不会删除原文件。

```

**依据 3 · 源码核查**：[packages/media-bridge/lib/routes/upload.js:341-354](https://github.com/elysia395/dsh-wallpaper-engine/blob/29e169be29f48234d72f85e7b0202698b1566477/packages/media-bridge/lib/routes/upload.js#L341-L354)

已确认删除请求可能触发文件和元数据写入。

<details>
<summary>查看原文（14行）</summary>

```text
        const dir = ensureUploadDir();
        const abs = resolveUploadFile(dir, id);
        if (!abs) {
          res.statusCode = 400;
          res.setHeader('Content-Type', 'application/json; charset=utf-8');
          res.end(JSON.stringify({ error: 'invalid upload id' }));
          return;
        }
        let removed = false;
        try { unlinkSync(abs); removed = true; } catch { /* ignore */ }
        // meta 写已串行化（enqueueConfigWrite）⇒ 等它落盘再应答（"响应即已持久化"）。
        await removeUploadMeta(id);
        res.setHeader('Content-Type', 'application/json; charset=utf-8');
        res.end(JSON.stringify({ removed }));
```

</details>

**依据 4 · 源码核查**：[src/client/plugin-apply.js:518-533](https://github.com/elysia395/dsh-wallpaper-engine/blob/29e169be29f48234d72f85e7b0202698b1566477/src/client/plugin-apply.js#L518-L533)

监听器按 fiber 生命周期清理。

<details>
<summary>查看原文（16行）</summary>

```text
  if (ctx.effect && typeof document !== "undefined") {
    ctx.effect(() => installLiveDiagnostics() || undefined);
    ctx.effect(() => installLiveBootRestore() || undefined);
    ctx.effect(() => installRotationResumeListeners() || undefined);
    ctx.effect(() => installFocusHandback() || undefined);
    // 指针注入的 window capture 监听按需装在 ensureLivePointer() 里（第一条 live 帧出现时）。
    // 注册点不在这里，但**收尾必须挂 fiber**：否则每次模块重载都多 4 条监听，旧闭包还钉着
    // 已摘除的渲染页 iframe（见 src/live-layer/pointer.js ensureLivePointer 的注释）。
    ctx.effect(() => () => { try { disposeLivePointer(); } catch { /* ignore */ } });
  }

  // 3b. 皮肤中心互操作（皮肤在台上 ⇒ 我方整族退场）：只读对方两条公开信号，
  //     见文件顶部互操作块。随 fiber 注销（卸载即摘下观察器与轮询）。
  if (ctx.effect && typeof document !== "undefined") {
    ctx.effect(() => installSkinInterop() || undefined);
  }
```

</details>

#### 缺口

- 没有本次同版本安装、显存/内存统计及实际退出结果。
  **影响**：长期开启的维护、GPU 或电池成本没有量化。
  **进一步探讨**：用一张静图记录首次显示与停用时间，再以同一分辨率的短视频对照。

<a id="research-q05"></a>

<a id="detail-section-15"></a>

### Q05 · 如何验证透明窗和播放让路是否值得继续用？

**研究主题**：新假设与验证

#### 完整回答

可试验用可读性和键入响应共同约束外观档位。相对仅看壁纸帧率，增加用户在设置窗及对话中辨认同一段文字的准确率，以及同样键入与滚动的响应。控制相同主机、素材、分辨率，对照默认玻璃、透明窗和设置时暂停，记录视觉和资源成本。若透明窗改善观感但可读性显著下降，或暂停没有带来可复现的交互改善，保留默认皮肤和显式暂停。该联合判据未实现或验证。

#### 证据与依据

**依据 1 · 源码核查**：[src/panel-tabs/appearance.js:35-43](https://github.com/elysia395/dsh-wallpaper-engine/blob/29e169be29f48234d72f85e7b0202698b1566477/src/panel-tabs/appearance.js#L35-L43)

颜色可读性权衡有明确开关。

```text
    showMode && !isSidebar && !glassUnavailable && themeMode === "glass"
      && (canClearCards || canClearWindow)
      && React.createElement("div", { className: "we-picker__section", key: "clear-settings-cards" },
        canClearCards && switchRow(weT("透明设置卡片"), sel.glassSettingsCardsClear === true, onGlassSettingsCardsClear, {
          hint: weT("去掉设置分组卡片的底色，透出设置窗口的玻璃。"),
        }),
        canClearWindow && switchRow(weT("透明设置窗底色"), sel.glassSettingsWindowClear === true, onGlassSettingsWindowClear, {
          hint: weT("仅在壁纸引擎设置页去掉设置窗的底色与遮罩；雾化、折射与卡片底色仍按各自设置生效。壁纸较亮时文字对比度可能下降。"),
        }),
```

**依据 2 · 源码核查**：[src/wallpaper/settings-yield.js:61-77](https://github.com/elysia395/dsh-wallpaper-engine/blob/29e169be29f48234d72f85e7b0202698b1566477/src/wallpaper/settings-yield.js#L61-L77)

现有实现按设置窗状态应用让路，不按交互实测调整。

<details>
<summary>查看原文（17行）</summary>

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
  return true;
```

</details>

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)
