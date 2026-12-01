# DSH Wallpaper Engine

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)

源码版本：[0f39440](https://github.com/elysia395/dsh-wallpaper-engine/tree/0f3944032c9ef38875a5abd7818b6a7bca5e03bd)

<!-- BEGIN META -->
[![GitHub ★ 8,474](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=8%2C474&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/elysia395/dsh-wallpaper-engine) [![npm 30d 117,980](https://img.shields.io/static/v1?label=npm+30d&message=117%2C980&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-plugin-wallpaper-engine) [![最新发布 2026-11-19](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-19&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-plugin-wallpaper-engine)
<!-- END META -->

> **功能**：在 DeepSeek Harness Web 对话后方显示本地场景、网页、视频或图片壁纸，并提供透明度、模糊、字体和玻璃样式设置。

> **亮点**：[Q01](#research-q01) 复用图片、视频和场景，通过统一选择和降级保留不同格式的用途。[Q02](#research-q02) 配合客户端挂载路径归一化尝试覆盖反代访问。[Q03](#research-q03) 在首帧、绘制频率与玻璃设置上为用户提供独立控制。

> **主要限制**：[Q03](#research-q03) 节流只降低部分绘制，不提供首帧前和输入延迟的保证。[Q02](#research-q02) 远端代理和 Web 素材隔离仍依赖部署和来源。[Q04](#research-q04) 删除上传库内容会实际写盘，退出前要区分素材和可回滚设置。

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
  - [Q01 · 有可信图片、视频或本地场景的 DSH 用户，如何把素材复用为可读的对话背景？](#detail-section-11)
  - [Q02 · 反向代理和远端客户端怎样访问 Web 壁纸，内容边界变化了吗？](#detail-section-12)
  - [Q03 · 暂停、软渲染、玻璃调节和性能面板能保护到哪一步？](#detail-section-13)
  - [Q04 · 初次试用、库归属和退出如何控制恢复负担？](#detail-section-14)
  - [Q05 · 能否按输入延迟而不是单独的帧率决定何时降低壁纸开销？](#detail-section-15)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：想在日常 DSH Web 对话中使用可信壁纸素材，并保留文本可读性和退出原主题的用户。

普通主题或静态图使用更少的浏览器资源，也没有实时渲染的选择和降级。多素材、独立播放和样式设置是这套插件的增量。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 壁纸分流与降级 | 用相同选择器显示多种素材 | 只核查代表链路，真实素材可能失败 |
| 渲染暂停及画面控制 | 逐步调整开销与可读性 | 软渲染限频不约束解码 |
| 性能诊断 | 区分界面、壁纸与宿主信号 | 宿主 CPU 不覆盖浏览器与 GPU |
| 删除自有上传工程 | 清理插件库存 | 只允许实际上传根内符合条件的目录，操作会改盘 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| DSH Web、清单声明 Node 22.12 以上、DSH 0.2 范围 | 必需 | 挂载宿主路由与客户端 | 该配置无法使用 |
| 插件子包从 profile 可解析 | 必需 | 连接设置、库存及玻璃子包 | 启动检查可报错 |
| 图片、视频或可信场景素材 | 必需 | 展示壁纸 | 切换其他素材或恢复主题 |
| WebGL 或合理的软件渲染能力 | 实时渲染按需 | 运行场景渲染链 | 可能退回视频、静帧或暂停 |
| 转发插件路由与载荷的反代 | 远端配置按需 | 让远端页面获取媒体 | 挂载不合条件时可能加载失败 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 准备 | 用户在临时 profile 核对版本、子包与素材归属 | 缺依赖时保留原主题 |
| 加载 | 开启启动暂停后选择可信小素材 | 首帧或明确回退，与输入响应同时核对 |
| 调整 | 在固定任务中只调一项画质、帧率或玻璃 | 若可读性变差则回滚调整 |
| 退出 | 恢复主题、停用并重载 | 核对界面、库存和缓存；删除前独立备份 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次 | 素材许可、存储和浏览器开销未测 | 核对宿主与 profile，选择已有素材 | 子包解析是必要条件 |
| 持续 | 解码、渲染、缓存和采样，量级未知 | 对照显示和输入响应 | 软渲染限频仅约束绘制 |
| 失败恢复 | 备份与缓存资源开销未知 | 恢复主题，检查来源和重载清理 | 删除不是切换设置，可用素材备份另行恢复 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 媒体显示 | 按素材分类与逐层回退 | 实际兼容库及首帧通过率 |
| 远端资源路径 | 有统一 URL 及远端 loopback 处理 | 各反代层、媒体子资源和外部来源质量 |
| 降级与可读性 | 首帧后的软渲染保护、绘制节流和玻璃控制 | 对输入延迟、浏览器负载和可读性的改善量 |

> **思考**：[Q03](#research-q03) 节流只降低部分绘制，不提供首帧前和输入延迟的保证。[Q02](#research-q02) 远端代理和 Web 素材隔离仍依赖部署和来源。[Q04](#research-q04) 删除上传库内容会实际写盘，退出前要区分素材和可回滚设置。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01) 复用图片、视频和场景，通过统一选择和降级保留不同格式的用途。[Q02](#research-q02) 配合客户端挂载路径归一化尝试覆盖反代访问。[Q03](#research-q03) 在首帧、绘制频率与玻璃设置上为用户提供独立控制。

客户端通过统一 URL 拼接将部署差异集中到一处。子包解析同时从仓库与 profile 核对，客户端通过 fiber 清理状态。慢路径的退出和全包卸载需要实际宿主确认。

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q03](#research-q03) 节流只降低部分绘制，不提供首帧前和输入延迟的保证。[Q02](#research-q02) 远端代理和 Web 素材隔离仍依赖部署和来源。[Q04](#research-q04) 删除上传库内容会实际写盘，退出前要区分素材和可回滚设置。

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q04](#research-q04) 先在临时配置下试已有可信短素材。[Q03](#research-q03) 用同一段输入与滚动检查阅读和响应，出现卡顿或退回时停用。只在能确认代理路径和素材网络行为的环境尝试 Web。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

源码支持按类型选择、代理 URL 分流、独立视频绘制限频、宿主和界面采样及上传目录删除边界。达成相同交互水平的成本和假设均待验证。

- 已检查：作者 README、包清单、源码路径 README.md、scripts/build-client.mjs、docs/CHANGELOG.md、cordis.patch.yml、lib/index.js、packages/media-bridge/lib/index.js、src/media-prep/prepare.js、lib/wallpaper-scan.js、src/client/plugin-apply.js、src/wallpaper/app-mount.js、src/core/api-client.js、src/live-layer.js、lib/webwallgl/renderer.js、src/live-layer/watch.js、src/client/media-frame.js、packages/glass/src/glass-layer.js、src/extensions/ext-perf.js、lib/perf-metrics.js、package.json、lib/inventory.js、packages/media-bridge/lib/routes/upload.js 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定提交的源码核查，覆盖有采用影响的媒体准备、URL 变换、绘制、玻璃、性能与用户数据。库探测和工具下载等周边能力未作全面审计。
- 下一步：使用临时配置，在站点根与反代访问同一可信素材，并记录首帧、输入延迟、软渲染降级和停用清理结果。

**分析版本**

- **仓库**：[elysia395/dsh-wallpaper-engine](https://github.com/elysia395/dsh-wallpaper-engine)
- **版本号**：1.4.3（[固定提交 0f39440](https://github.com/elysia395/dsh-wallpaper-engine/tree/0f3944032c9ef38875a5abd7818b6a7bca5e03bd)）
- **版本日期**：2026-12-01（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q05](#research-q05) 可联合输入延迟、界面刷新和壁纸帧输出决定是否降低画质。若同素材的降级不能稳定改善交互，保留手动暂停。

使用临时配置，在站点根与反代访问同一可信素材，并记录首帧、输入延迟、软渲染降级和停用清理结果。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 77 | 19808 | — | — | 556461 |
| .cjs | source | 3 | 449 | 396 | 34 | — |
| .mjs | source | 12 | 3281 | 1838 | 1319 | — |
| .js | source | 245 | 73181 | 45945 | 25974 | — |
| .mjs | test | 184 | 92570 | 67534 | 21922 | — |

</details>

**活跃度**

[![Issue 未关闭 12](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=12&color=737b86&logo=github)](https://github.com/elysia395/dsh-wallpaper-engine/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 60](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=60&color=737b86&logo=github)](https://github.com/elysia395/dsh-wallpaper-engine/issues?q=is%3Aissue+created%3A2026-11-01T04%3A48%3A20.777Z..2026-12-01T04%3A48%3A20.777Z)

暂未获取：近30天关闭。

统计日期：2026-12-01。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：判断在 DSH Web 保持对话可读性和交互时，如何复用可信素材，当前分层渲染、代理兼容和可逆性支持到哪一步。

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 有可信图片、视频或本地场景的 DSH 用户，如何把素材复用为可读的对话背景？

**研究主题**：场景与需求、功能与机制、贡献与相对优势

#### 完整回答

经常打开 DSH Web 且已有可信素材的人，可以在宿主内切换素材和播放状态。根包由 Cordis 插入，声明 Web server，向媒体子包提供访问宿主会话的依赖。子包注册库存接口，宿主也可将实际存在的 WallpaperMachine 库并入扫描根；客户端仅在发现该库且页面可见等条件满足时尝试轮询。浏览器从库存选择素材并按类型准备；图片有载入失败分支，视频直接提交，场景先尝试实时渲染，再试内嵌视频或静帧。支持列表并非显示保证，场景失败仍可能跳过。相比用主题静态图，把多个格式纳入统一选择、轮换和降级有明确增量，但静态图对单背景用户步骤更少。合格结果是指定素材能够显示或按预期降级，对话可读且能恢复原主题。

#### 证据与依据

**依据 1 · 源码核查**：[cordis.patch.yml:21-39](https://github.com/elysia395/dsh-wallpaper-engine/blob/0f3944032c9ef38875a5abd7818b6a7bca5e03bd/cordis.patch.yml#L21-L39)

追加实际主包及组件行。

<details>
<summary>查看原文（19行）</summary>

```text
- insert:
    # Host half: discovers the local Wallpaper Engine install (Steam app 431960),
    # enumerates Scene/Video/Web wallpapers from the Workshop + default projects
    # (Application wallpapers are listed but never rendered),
    # and serves their media + a JSON inventory over same-origin HTTP routes
    # the browser half fetches directly (GET /wallpaper-engine/inventory, /media,
    # /preview, …; docs/ROUTE-INDEX.md is the authoritative table — it is generated
    # and machine-checked, so the route count is deliberately not repeated here).
    - id: wallpaper-engine
      name: 'dsh-plugin-wallpaper-engine'
    # Second row: the `about-notice` component's host half (C8′, P2-1). The host
    # loads it as its own plugin — its entry re-enters this bundle's
    # `applyComponent` — so disabling just this row removes the About tab's
    # /star-count + /about-qr routes and leaves the other 40 untouched.
    # P-F (2026-10-16): this component moved out to `packages/about-notice/`, so the
    # row `name` is now the real package name (resolved through <profile>/node_modules,
    # same as the fx / parallax / fonts rows below). The `id` is frozen.
    - id: wallpaper-engine-about-notice
      name: 'dsh-plugin-wallpaper-engine-about-notice'
```

</details>

**依据 2 · 源码核查**：[lib/index.js:181-206](https://github.com/elysia395/dsh-wallpaper-engine/blob/0f3944032c9ef38875a5abd7818b6a7bca5e03bd/lib/index.js#L181-L206)

宿主注册依赖与跨包提供端接线。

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

**依据 3 · 源码核查**：[packages/media-bridge/lib/index.js:166-180](https://github.com/elysia395/dsh-wallpaper-engine/blob/0f3944032c9ef38875a5abd7818b6a7bca5e03bd/packages/media-bridge/lib/index.js#L166-L180)

媒体子包实际注册场景库存。

<details>
<summary>查看原文（15行）</summary>

```text
    // `disposers` **只用本组件会话的**（S7.1 行级开关：组件被关时只回滚它自己登记的这 21 条，
    // 不碰主包其它族）；`http` 面按需显式带上（S5b 同款，`verify-json-response` 来路 c）。
    // ⚠️ 这里**不能**再显式覆盖 `serveFile` / `mediaMap` / `tokenFor`：它们来自 `...keys` 的
    // `apply:` 面（=主包本次 apply 会话的同一份实例，R1 token 域单主权）；覆盖成本组件会话
    // 那份会让 token 查不到（组件会话自建第二张 mediaMap）。

    // 1. 壁纸清单 JSON（`/inventory`）→ 本包 `lib/routes/inventory.js`。
    registerInventoryRoutes(webServer, {
      ...keys, disposers,
    });

    // 1b. 图片 / 幻灯片壁纸的图集清单（`/slides/<token>`）→ 本包 `./routes/slides.js`。
    //     `listImages` 走键表 `kernel:listImages`（内核扫描族），`mediaMap` / `tokenFor`
    //     仍是 `...keys` 的 `apply:` 面（与 `/media` 同一张 token 表）。
    registerSlidesRoutes(webServer, {
```

</details>

**依据 4 · 源码核查**：[src/media-prep/prepare.js:59-90](https://github.com/elysia395/dsh-wallpaper-engine/blob/0f3944032c9ef38875a5abd7818b6a7bca5e03bd/src/media-prep/prepare.js#L59-L90)

图片与视频的准备路径不同，场景有明确优先级。

<details>
<summary>查看原文（32行）</summary>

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
  }
  if (w.type === "scene") {
    // 优先级不变量（与 buildMedia 一致）：live > sceneVideo > 静态帧。
    // live 探测失败回退 sceneVideo（host 对每个 scene 都 mint
    // sceneVideo URL，是否有内嵌视频只有请求后才知道），404/解码失败再降
    // 出图来源；那一帧拿不到 → preview → onFail 跳过。
```

</details>

**依据 5 · 源码核查**：[src/media-prep/prepare.js:99-118](https://github.com/elysia395/dsh-wallpaper-engine/blob/0f3944032c9ef38875a5abd7818b6a7bca5e03bd/src/media-prep/prepare.js#L99-L118)

场景实时、内嵌视频及静态的降级顺序。

<details>
<summary>查看原文（20行）</summary>

```text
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

**依据 6 · 源码核查**：[lib/wallpaper-scan.js:237-264](https://github.com/elysia395/dsh-wallpaper-engine/blob/0f3944032c9ef38875a5abd7818b6a7bca5e03bd/lib/wallpaper-scan.js#L237-L264)

只将实际存在的附加库并入扫描根。

<details>
<summary>查看原文（28行）</summary>

```text
  async function wallpaperMachineRootsP() {
    const out = [];
    for (const root of wallpaperMachineLibraryRootsP()) {
      if (await pathExistsP(root)) out.push(root);
    }
    return out;
  }

  /**
   * 清扫的**根目录**：`enumerateWallpapersAsync` 与扫描签名必须用**同一套推导** ——
   * 签名少算一个根，那一根里新增的壁纸就会永远不进库（签名一直"没变"）。
   */
  async function scanRootsP(installDir, libraryDirs) {
    const roots = [];
    if (installDir) {
      for (const sub of ['defaultprojects', 'myprojects']) {
        const p = join(installDir, 'projects', sub);
        if (await pathExistsP(p)) roots.push(p);
      }
    }
    for (const lib of libraryDirs) {
      const ws = join(lib, 'steamapps', 'workshop', 'content', WE_APPID);
      if (await pathExistsP(ws)) roots.push(ws);
    }
    // WallpaperMachine（macOS）：其 Library 目录与 Steam 工作坊 content 根同构，每个子目录
    // 都是 `<id>/project.json` + 媒体。作为额外扫描根接入 —— 签名（scanSignatureP）与枚举
    // （enumerateWallpapersAsync）都经 scanRootsP 推导，所以自动涵盖它，无需改调用方。
    for (const wm of await wallpaperMachineRootsP()) roots.push(wm);
```

</details>

**依据 7 · 源码核查**：[src/client/plugin-apply.js:191-208](https://github.com/elysia395/dsh-wallpaper-engine/blob/0f3944032c9ef38875a5abd7818b6a7bca5e03bd/src/client/plugin-apply.js#L191-L208)

客户端按库存标志和可见状态进行静默轮询。

<details>
<summary>查看原文（18行）</summary>

```text
      let invWatch = 0, invPollFails = 0, invPollSkip = 0;
      if (typeof setInterval === "function") {
        invWatch = setInterval(() => {
          if (disposed) return;
          if (typeof document !== "undefined" && document.visibilityState === "hidden") return;
          if (!selection.inventory.wallpaperMachineRoots) return;
          if (selection.rotationTimer) return;   // 过场准备中：下一拍再说
          if (invPollSkip > 0) { invPollSkip -= 1; return; }
          loadInventory({ silent: true }).then(() => {
            // loadInventory 自己吞异常 ⇒ 失败只能从库存的 error 字段读。
            if (selection.inventory && selection.inventory.error) {
              invPollFails += 1;
              if (invPollFails >= 3) { invPollFails = 0; invPollSkip = 6; }   // 连败 3 次 ⇒ 退避约 3 分钟
            } else {
              invPollFails = 0;
            }
          });
        }, INVENTORY_POLL_MS);
```

</details>

#### 缺口

- 没有同条件的素材格式覆盖实测。
  **影响**：无法预测用户特定场景是否能实时显示。
  **进一步探讨**：分别用可信图、短视频和一个可降级场景，记录可见首帧和失败结果。

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 反向代理和远端客户端怎样访问 Web 壁纸，内容边界变化了吗？

**研究主题**：功能与机制、依赖、兼容与流程、缺陷与关键质疑

#### 完整回答

挂载前缀从显式覆盖、资源地址再到 baseURI 逐级取得，按页面缓存。API URL 统一补前缀，已匹配前缀和已有协议的地址保持原状。远端 HTTP 页面收到宿主 loopback 媒体地址时，Web 渲染链拆成路径并经插件 API 地址重写，使浏览器可尝试向当前代理请求；本机页面或非 loopback 绝对 URL 继续保持原样。这改善了访问拓扑，依赖代理实际透传插件路由和素材载荷。Web 渲染请求仍明确要求严格沙箱，源码的接线意图是让脚本在隔离上下文运行。备用内置页也显式使用仅允许脚本的 iframe。脚本仍会执行，因此采用时仍须核对素材及外部请求，单凭 URL 重写不能推断可信或所有代理都可用。

#### 证据与依据

**依据 1 · 源码核查**：[src/wallpaper/app-mount.js:124-150](https://github.com/elysia395/dsh-wallpaper-engine/blob/0f3944032c9ef38875a5abd7818b6a7bca5e03bd/src/wallpaper/app-mount.js#L124-L150)

覆盖、资源、baseURI 顺序，前缀按页面缓存。

<details>
<summary>查看原文（27行）</summary>

```text
function weAppMount(env) {
  const e = env || {};
  const forced = weMountOverride(e.search);
  if (forced !== null) return forced;
  const fromResources = weMountFromResources(e.resources);
  if (fromResources !== null) return fromResources;
  return weMountFromBaseURI(e.baseURI, e.origin);
}

/** 读环境（唯一读 DOM 的地方），结果缓存一次。 */
function weAppBase() {
  if (WE_APP_MOUNT_CACHE.value === null) {
    let resources = [];
    try {
      if (typeof performance !== "undefined" && typeof performance.getEntriesByType === "function") {
        resources = performance.getEntriesByType("resource") || [];
      }
    } catch { resources = []; }
    let baseURI = "";
    let origin = "";
    let search = "";
    try { if (typeof document !== "undefined" && document.baseURI) baseURI = document.baseURI; } catch { baseURI = ""; }
    try { if (typeof location !== "undefined" && location.origin) origin = location.origin; } catch { origin = ""; }
    try { if (typeof location !== "undefined" && location.search) search = location.search; } catch { search = ""; }
    WE_APP_MOUNT_CACHE.value = weAppMount({ resources, baseURI, origin, search });
  }
  return WE_APP_MOUNT_CACHE.value;
```

</details>

**依据 2 · 源码核查**：[src/core/api-client.js:59-75](https://github.com/elysia395/dsh-wallpaper-engine/blob/0f3944032c9ef38875a5abd7818b6a7bca5e03bd/src/core/api-client.js#L59-L75)

绝对 URL 保持，已有挂载前缀不重复拼接。

<details>
<summary>查看原文（17行）</summary>

```text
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

**依据 3 · 源码核查**：[src/live-layer.js:160-189](https://github.com/elysia395/dsh-wallpaper-engine/blob/0f3944032c9ef38875a5abd7818b6a7bca5e03bd/src/live-layer.js#L160-L189)

只有远端 HTTP 页面和 loopback 入口同时满足才转换。

<details>
<summary>查看原文（30行）</summary>

```text
function remoteLoopbackPath(url) {
  if (!originIsRemoteHttp(typeof location !== "undefined" ? location.origin : "")) return "";
  try {
    const u = new URL(String(url || ""));
    if (u.protocol !== "http:" && u.protocol !== "https:") return "";
    const h = u.hostname;
    const isLoopback = h === "127.0.0.1" || h === "localhost" || h === "::1"
      || h === "[::1]" || h === "0.0.0.0";
    if (!isLoopback) return "";
    return u.pathname + u.search + u.hash;
  } catch { return ""; }
}

/**
 * web 壁纸的 live 入口地址。
 *
 * 宿主给的 `webLiveSrc` 是**宿主媒体源**（独立 loopback 端口）的绝对 URL：本机客户端
 * 取得到，远程客户端上它指向客户端自己 ⇒ `ERR_CONNECTION_REFUSED`，症状是「先闪出作者
 * 预览图、随后整块黑」。远程页面于是改成**相对路径 + 挂载前缀**：由浏览器按当前（代理）
 * origin 解析，经代理回主端口 —— 主端口的 `/scene-files` 路由同样服务严格沙箱 iframe
 *（实测 200）。沙箱一格没动：仍是 `allow-scripts`，不透明源没有放宽。
 */
function webLiveSrcFor(webEntry) {
  const entry = String(webEntry || "");
  if (!entry) return "";
  const remoteRel = remoteLoopbackPath(entry);
  if (remoteRel) return apiUrl(remoteRel);
  if (/^https?:\/\//i.test(webEntry)) return entry;   // 本机 / 非 loopback 的绝对 URL：原样
  return apiUrl(entry);                              // 旧 host 的回退形态（BASE 下的相对路径）
}
```

</details>

**依据 4 · 源码核查**：[src/live-layer.js:218-227](https://github.com/elysia395/dsh-wallpaper-engine/blob/0f3944032c9ef38875a5abd7818b6a7bca5e03bd/src/live-layer.js#L218-L227)

向 Web 渲染页明确传 strict 沙箱要求。

<details>
<summary>查看原文（10行）</summary>

```text
  const mediaBase = isWeb
    ? (typeof location !== "undefined" && location.origin ? location.origin : "") + SCENE_FILES_PATH
    : resolveSceneMediaBase();
  // 渲染页 iframe 的 URL 同样要带挂载前缀：它也是站点根下的插件路由。
  return apiUrl("/wallpaper-engine/scene-live/index.html?type=" + (isWeb ? "web" : "scene")
    // 网页壁纸必须严格沙箱：第三方 workshop HTML 不得继承 DSH 的 origin
    //（否则可冒用宿主身份调宿主 API / 读宿主存储）——只给 allow-scripts，
    // 控制经渲染页的 postMessage 通道下发，shim 由宿主注入 HTML 响应。
    + (isWeb ? "&webSandbox=strict" : "")
    + "&fit=" + fit + "&sceneFps=" + fps + "&muted=" + muted
```

</details>

**依据 5 · 源码核查**：[lib/webwallgl/renderer.js:142-162](https://github.com/elysia395/dsh-wallpaper-engine/blob/0f3944032c9ef38875a5abd7818b6a7bca5e03bd/lib/webwallgl/renderer.js#L142-L162)

渲染装配退回内置页时，备用 iframe 显式允许脚本。

<details>
<summary>查看原文（21行）</summary>

```text
function showFallback() {
  if (fallbackFrame) return;
  loadSettled = false;
  disarmLoadWatchdog(); // 已经放弃这次装配：看门狗不必再喊一次
  try {
    inst.release();
  } catch {
    /* 已释放 */
  }
  const f = document.createElement("iframe");
  f.className = "we-fallback";
  f.setAttribute("sandbox", "allow-scripts");
  f.src = new URL("./default-wallpaper/index.html", import.meta.url).href;
  fallbackFrame = f;
  const generation = loadGeneration;
  f.addEventListener("load", () => {
    if (generation === loadGeneration && fallbackFrame === f && current.type === "scene") {
      window.frameElement?.classList.add("we-live-fallback-ready");
    }
  }, { once: true });
  host.appendChild(f);
```

</details>

#### 缺口

- 缺少网关多层、媒体子资源和沙箱网络边界的宿主矩阵。
  **影响**：真实代理失败仍可能影响渲染。
  **进一步探讨**：比较站点根和最小反代下同一可信素材的请求归属及渲染结果。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 暂停、软渲染、玻璃调节和性能面板能保护到哪一步？

**研究主题**：工程质量与复用、缺陷与关键质疑、贡献与相对优势

#### 完整回答

启动暂停在播放前重置用户意图和视频瞬态，保持已保存设置，适合先观察输入响应。实时渲染的软渲染保护以首帧到达后探测为门槛，首帧前仍存在工作。新版视频 canvas 路径另外限制软渲染绘制频率，硬件路径使用原上限；视频仍在解码，因此只见绘制节流，不能据此宣称全部开销降低。玻璃子包可单独调镜面高光和表格可读性，能减小视觉干扰，却不能弥补所有文本对比度组合。性能面板分别采集界面节奏、壁纸帧和宿主 CPU，能帮助定位哪类信号变化；Node 宿主 CPU 不等同浏览器进程和 GPU 的负载。

#### 证据与依据

**依据 1 · 源码核查**：[src/client/plugin-apply.js:534-547](https://github.com/elysia395/dsh-wallpaper-engine/blob/0f3944032c9ef38875a5abd7818b6a7bca5e03bd/src/client/plugin-apply.js#L534-L547)

启动暂停只改瞬态状态，恢复仍按设置、字体、库存顺序。

<details>
<summary>查看原文（14行）</summary>

```text
  // 两个瞬态都置位：`playing` 是用户意图（面板按钮/出图闸门读它），`videoPlaying` 是元素
  // 真实态，启动时元素尚未挂载 ⇒ 不置位的话视频卡会在首帧前谎报「播放中」。
  // 只改瞬态、不落盘；手动点「播放」后本次会话照常播放。
  function applyStartPaused() {
    if (selection.startPaused === true && selection.playing) {
      setTransient("playing", false);
      setTransient("videoPlaying", false);
    }
  }

  // Settings first (host file, port-independent), then the ACTIVE FONTSET (its values live in
  // fontsets/<id>.json — a different store on the same host), then inventory — so the
  // selection restore inside loadInventory()'s revalidateSelection() sees the persisted id
  // and can resolve its media URL, and the first paint already has the user's fonts.
```

</details>

**依据 2 · 源码核查**：[src/live-layer/watch.js:257-277](https://github.com/elysia395/dsh-wallpaper-engine/blob/0f3944032c9ef38875a5abd7818b6a7bca5e03bd/src/live-layer/watch.js#L257-L277)

软渲染判定路径等待首帧。

<details>
<summary>查看原文（21行）</summary>

```text
    liveGuardTick(frame);
    const isWeb = selection.type === "web";
    const wstate = isWeb ? liveStateOf(frame) : null;
    const alive = liveHeartbeatAlive(frame, stats, wstate, isWeb);
    // 软渲染兜底：首帧出来后探测一次 GPU 后端。软渲染（SwiftShader /
    // llvmpipe / 无 WebGL）撑不起实时 WebGL，继续跑会把整页拖死；这时 pause()
    // 渲染页、留住最后一帧当静态画面。用户关掉「软件渲染时暂停」即恢复旧行为。
    if (watch.firstFrame && !watch.softRender && liveSoftRenderProbeNow()
      && selection.sceneSoftRenderPause !== false) {
      watch.softRender = true;
      watch.stall = 0;
      liveLog("soft-render-pause", "wid=" + watch.wid + " 检测到软件渲染（"
        + (liveSoftRenderName || weT("无 WebGL")) + "）→ 暂停实时渲染，保留最后一帧", "warn");
      try { const wp = frame.contentWindow && frame.contentWindow.__wp; if (wp) wp.pause(); } catch { /* ignore */ }
    }
    // 兜底暂停期间：无帧是预期行为，不计 stall / 不判失联（与暂停期同一条纪律）。
    if (watch.softRender && liveSoftRenderPauseOn()) { watch.stall = 0; watch.resumed = false; return; }
    // 渲染页明确记录了 iframe 加载错误 → 立即降级，不必等 15 秒超时。
    if (isWeb && wstate && wstate.iframeLoaded === false && wstate.webError) {
      liveFail("load");
      return;
```

</details>

**依据 3 · 源码核查**：[src/client/media-frame.js:31-51](https://github.com/elysia395/dsh-wallpaper-engine/blob/0f3944032c9ef38875a5abd7818b6a7bca5e03bd/src/client/media-frame.js#L31-L51)

独立声明软渲染绘制上限 15。

<details>
<summary>查看原文（21行）</summary>

```text
// 为什么在这里：30fps 上限治的是「canvas 路径本身贵」；软件渲染
// （SwiftShader / llvmpipe / Microsoft Basic Render…）下这笔回读 + 上传没有 GPU
// 帮忙，2K60 源即使 30fps 也仍然吃满 CPU，所以再压到 15fps。
//
// 判定**复用** `src/live-layer/probe.js` 的 `liveSoftRenderProbeNow()`，不新写探测：
//   · build-client.mjs 的 INLINE_MODULES 里 probe.js 先于本文件内联，函数声明同作用域可见；
//   · 手动逃生舱沿用同一个 URL 开关（`?we-softrender=0`）。
//
// 只压绘制频率，**不暂停原生 `<video>`**：原生腿没有这笔回读开销，去暂停它
// 等于给正常路径加复杂度（维护者确认的范围）。
const SOFT_RENDER_DRAW_FPS = 15;
/** 软渲染档的最小间隔：与 30fps 档同样的 0.5ms 浮点容差。 */
const SOFT_RENDER_MIN_INTERVAL_MS = 1000 / SOFT_RENDER_DRAW_FPS - 0.5;

/** 软渲染时是否把绘制压到 SOFT_RENDER_DRAW_FPS。取不到判定 ⇒ 视为硬件（不改变既有行为）。 */
function isSoftRenderThrottled() {
  try {
    return typeof liveSoftRenderProbeNow === "function" && liveSoftRenderProbeNow() === true;
  } catch {
    return false;
  }
```

</details>

**依据 4 · 源码核查**：[src/client/media-frame.js:120-140](https://github.com/elysia395/dsh-wallpaper-engine/blob/0f3944032c9ef38875a5abd7818b6a7bca5e03bd/src/client/media-frame.js#L120-L140)

仅约束 canvas 绘制，视频帧回调独立。

<details>
<summary>查看原文（21行）</summary>

```text
function weDrawTick() {
  const ctx = weDrawCtx;
  if (!ctx || !ctx.canvas.isConnected) return;
  const now = performance.now();
  // 首绘直接画；之后只画「距上一笔够一帧」的那些，其余帧只重挂回调。
  // 节流只决定「这一帧画不画」，rVFC / rAF 的重挂节奏不变（视频照常解码）。
  // #411：软渲染再降一档（15fps）；硬件路径仍是 30fps 上限。
  const softRender = isSoftRenderThrottled();
  if (softRender) noteSoftRenderThrottle();
  const minInterval = softRender ? SOFT_RENDER_MIN_INTERVAL_MS : WE_DRAW_MIN_INTERVAL_MS;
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

**依据 5 · 源码核查**：[packages/glass/src/glass-layer.js:214-224](https://github.com/elysia395/dsh-wallpaper-engine/blob/0f3944032c9ef38875a5abd7818b6a7bca5e03bd/packages/glass/src/glass-layer.js#L214-L224)

镜面高光设为独立取值。

<details>
<summary>查看原文（11行）</summary>

```text
  s.setProperty("--we-glass-fidelity", String(glassFidelity));
  // - 镜面高光强度（0–100，默认 100 = 现状）：只缩放釉光的两组变量 ——
  //   主块三档（--we-panel-sheen-*）与侧栏派生那一路（--we-sidebar-sheen）。
  //   100 ⇒ 1 = 与接线前逐值相同；0 = 两组归零，只留底与霜。
  const sheenNum = Number(selection.glassSheenStrength);
  const sheenScale = Number.isFinite(sheenNum) ? Math.min(1, Math.max(0, sheenNum / 100)) : 1;
  s.setProperty("--we-sheen-scale", String(sheenScale));
  // 宿主 Modal 遮罩浓度：0–100 ⇒ 0–1；CSS 侧按主题把 --dsw-alias-bg-mask-1
  // 的 alpha 乘上它（100 = 宿主原值浅 0.24 / 深 0.50，0 = 完全不遮）。
  const maskNum = Number(selection.settingsMaskStrength);
  const maskStrength = Number.isFinite(maskNum) ? Math.min(1, Math.max(0, maskNum / 100)) : 1;
```

</details>

**依据 6 · 源码核查**：[packages/glass/src/glass-layer.js:255-264](https://github.com/elysia395/dsh-wallpaper-engine/blob/0f3944032c9ef38875a5abd7818b6a7bca5e03bd/packages/glass/src/glass-layer.js#L255-L264)

表格可读性属性有单独门控。

<details>
<summary>查看原文（10行）</summary>

```text
  // 令牌退回宿主原生值，画布与输入框不碰。
  if (selection.thinkingNative && !skinYield) document.body.setAttribute("data-we-thinking-native", "on");
  else document.body.removeAttribute("data-we-thinking-native");
  const thinkingGlass = selection.thinkingGlass && !selection.thinkingNative && !skinYield;
  if (thinkingGlass) document.body.setAttribute("data-we-thinking-glass", "on");
  else document.body.removeAttribute("data-we-thinking-glass");
  if (thinkingGlass && selection.tableReadability !== false) document.body.setAttribute("data-we-table-readability", "on");
  else document.body.removeAttribute("data-we-table-readability");
  // 标题栏容器锚点：顶栏玻璃那一族 CSS 只认 [data-we-titlebar-anchor]，不再写死宿主
  // 构建哈希 —— 探针判据与理由见本文件 findTitlebarFrame 的注释。关掉标题栏玻璃 / 皮肤让路
```

</details>

**依据 7 · 源码核查**：[src/extensions/ext-perf.js:136-184](https://github.com/elysia395/dsh-wallpaper-engine/blob/0f3944032c9ef38875a5abd7818b6a7bca5e03bd/src/extensions/ext-perf.js#L136-L184)

CPU 拉取、界面和壁纸信号分别采集。

<details>
<summary>查看原文（49行）</summary>

```text
function perfFetchCpu() {
  if (perfCpuBusy) return;
  perfCpuBusy = true;
  apiJson("/diag-log?perf=perf-monitor")
    .then((res) => {
      const p = res && res.data && res.data.perf;
      const next = p ? Number(p.cpu) : NaN;
      if (Number.isFinite(next) && next >= 0) {
        perfCpu = next;
        // CPU 是整进程读数，与哪张壁纸无关：样本在就顺手刷新，不必等到下一拍。
        if (perfSampleLatest) perfPublish({ ...perfSampleLatest, cpu: perfCpu });
      }
    })
    .catch(() => { /* 下一拍再试 */ })
    .then(() => { perfCpuBusy = false; });
}

/** 一秒一拍：通道样本 + 界面帧率 + CPU。 */
function perfSampleTick() {
  if (!perfTimer) return;
  const kind = perfKindOf(perfSel);
  let wallFps = 0;
  let note;
  if (kind === "live") {
    const r = perfLiveSample(liveFrameEl());
    wallFps = r.fps;
    note = r.note;
  } else if (kind === "video") {
    const v = perfVideoEl();
    const now = perfNow();
    if (!v) note = weT("等待视频");
    else if (v.paused || v.ended) {
      // 暂停时把基线也清掉：恢复播放的第一拍要重新起算，不能把暂停时长算进帧率。
      note = weT("已暂停");
      perfVideoElRef = null;
      perfVideoAt = 0;
    } else {
      const frames = perfVideoFrames(v);
      if (v !== perfVideoElRef || !perfVideoAt) {
        perfVideoElRef = v;
        perfVideoFramesVal = frames;
        perfVideoAt = now;
        note = weT("等待视频");
      } else {
        const dt = (now - perfVideoAt) / 1000;
        const df = frames - perfVideoFramesVal;
        perfVideoElRef = v;
        perfVideoFramesVal = frames;
        perfVideoAt = now;
```

</details>

**依据 8 · 源码核查**：[lib/perf-metrics.js:23-39](https://github.com/elysia395/dsh-wallpaper-engine/blob/0f3944032c9ef38875a5abd7818b6a7bca5e03bd/lib/perf-metrics.js#L23-L39)

Node CPU 使用与墙钟增量用于宿主读数。

<details>
<summary>查看原文（17行）</summary>

```text
let lastCpuAt = 0;

/**
 * 快照本进程 CPU 占用（%，单核 100% 满）。
 * 用 `process.cpuUsage()` 的**增量**除以墙钟增量 —— 累计值本身没有意义。
 * @returns {{cpu:number}}
 */
export function snapshot() {
  const now = Date.now();
  const usage = cpuUsage();
  if (!lastCpu || !lastCpuAt) {
    lastCpu = usage;
    lastCpuAt = now;
    return { cpu: 0 };
  }
  const delta = (usage.user - lastCpu.user) + (usage.system - lastCpu.system);
  const elapsed = now - lastCpuAt;
```

</details>

#### 缺口

- 未测首帧前的最差卡顿、浏览器 CPU、GPU 与输入延迟。
  **影响**：只能就源码确认有控制点，无法保证素材长期可用。
  **进一步探讨**：用同一段对话输入和滚动，配合浏览器性能轨迹测首帧前后。

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 初次试用、库归属和退出如何控制恢复负担？

**研究主题**：效果与总成本、采用判断、依赖、兼容与流程

#### 完整回答

先用临时 DSH Web profile，核对声明的 DSH 和 Node 范围、宿主 Web 接口，以及真正在当前 profile 中解析到的子包。主包同时核对子包的本地与 profile 解析，失败会显露在加载而非靠前端猜缺了什么。先启用暂停试可信图片或短视频，而后比较实时素材的对话响应。新版上传目录可执行实际删除，服务端要求是上传根直接子项目、目录有效且非软链并含项目文件；删除失败会返回状态，不应视为清理完成。拥有标记由库存的插件存储形态产生，与共享 Steam 库区分，不能据此把任意用户数据当可弃。每次删除前仍考虑备份。退出时恢复主题或停用并重载，检查客户端定时器和层是否清理、缓存和素材是否仍在。磁盘、CPU、素材许可及排障时间都未实测。

#### 证据与依据

**依据 1 · 源码核查**：[package.json:2-10](https://github.com/elysia395/dsh-wallpaper-engine/blob/0f3944032c9ef38875a5abd7818b6a7bca5e03bd/package.json#L2-L10)

声明 Node 和 DSH 范围。

```text
  "name": "dsh-plugin-wallpaper-engine",
  "version": "1.4.3",
  "description": "Wallpaper Engine backgrounds for the DSH web GUI: render your local Wallpaper Engine wallpapers behind the chat — Scene and Web in real time through the bundled WebWallGL engine, Video played directly — with iOS-style liquid glass, adjustable blur/scrim/border/opacity, custom typography and caret, and a liquid-glass makeover of the whole settings window. Prerequisite: DeepSeek Harness 0.2 kernel (including 0.2.0-rc.1/rc.2) and Node.js >=22.12.0. No version restriction on dsh-better-sidebar.",
  "type": "module",
  "engines": {
    "node": ">=22.12.0",
    "dsh": "^0.2.0-rc.1"
  },
  "main": "lib/index.js",
```

**依据 2 · 源码核查**：[lib/index.js:208-226](https://github.com/elysia395/dsh-wallpaper-engine/blob/0f3944032c9ef38875a5abd7818b6a7bca5e03bd/lib/index.js#L208-L226)

仓库解析与宿主 profile 解析都检查。

<details>
<summary>查看原文（19行）</summary>

```text
  // 0b. 子包启动自检（P-A 的子包装载序）──────────────────────────────────────────
  // 为什么要有这一段：宿主对**行级**失败是静默的（§4.1 I5 —— Loader 只把那一行记成
  // failed，主包照常起来），而"子包行解析不到"的后果恰好是浏览器半边**静默消失**：
  // 用户的界面少一块，终端里却没有指向原因的报错。所以这里按 patch 里**净新增的子包行**
  // 自己 resolve 一遍，解析不到就抛（大声失败），错误消息带包名与行 id。
  // **两条腿缺一不可**（真机事故：三条组件行 `failed to import`，主包却报通过）：
  //   ① 仓库腿 —— 解析根 = 本仓 `node_modules`（开发期 `file:` 自链、发布期主包自己的依赖树），
  //      发现的是"patch 行与主包 manifest 脱节"；
  //   ② 宿主腿 —— 解析根 = **每个会装载本主包的 profile** 的 `cordis.yml` 旁（§8.1 spike：
  //      本版 `boot()` 只传 4 实参 ⇒ `bareModuleBaseUrl` 恒 undefined ⇒ 宿主恒按裸包名从
  //      profile 根解析行名），发现的是①结构性看不见的"仓库里在、profile 侧缺链接"。
  // 判据：test/verify-subpackage-boot.mjs（硬档；它同时钉住"静默实现必须判红"与两条腿的顺序）。
  const rootManifest = JSON.parse(readFileSync(new URL('../package.json', import.meta.url), 'utf8'));
  const subpackageRowList = subpackageRows(
    readFileSync(new URL('../cordis.patch.yml', import.meta.url), 'utf8'), rootManifest.name);
  assertSubpackagesResolvable(subpackageRowList, (name) => {
    try { return createRequire(import.meta.url).resolve(name); } catch { return null; }
  });
  assertSubpackagesResolvableInHost(subpackageRowList, { mainName: rootManifest.name });
```

</details>

**依据 3 · 源码核查**：[lib/inventory.js:364-375](https://github.com/elysia395/dsh-wallpaper-engine/blob/0f3944032c9ef38875a5abd7818b6a7bca5e03bd/lib/inventory.js#L364-L375)

上传库存条目显式带来源所有标记。

<details>
<summary>查看原文（12行）</summary>

```text
      ]);
      const hasFrame = sceneMtime !== null;
      const webMediaBase = w.type === 'web' && hasMedia ? await mediaOriginApi.mediaOriginBase() : '';
      return {
        id: w.id,
        // 「自己的」= 存储位置目录里的条目（单文件 up-* 与工坊下载 / 手工拷入的 WE 工程
        // up-dir-*）。它是客户端删除入口的唯一判据：WE 库里的壁纸没有这个字段，
        // 删除时只能提示「请到 Wallpaper Engine 删除」—— 插件对 WE 目录只读。
        own: true,
        // Project directories carry their own project.json title/rating;
        // single-file uploads use uploads/.meta.json (written by the upload route).
        title: isDirProject ? (w.title || w.id) : (me.title || w.id),
```

</details>

**依据 4 · 源码核查**：[packages/media-bridge/lib/routes/upload.js:259-295](https://github.com/elysia395/dsh-wallpaper-engine/blob/0f3944032c9ef38875a5abd7818b6a7bca5e03bd/packages/media-bridge/lib/routes/upload.js#L259-L295)

检查目录归属、类型及项目文件，删除失败报告错误。

<details>
<summary>查看原文（37行）</summary>

```text
        let id = null;
        try { id = JSON.parse(body || '{}').id; } catch { /* ignore */ }
        // ── 目录形态（工坊下载 / 手工拷入的 WE 工程）：真删 ──────────────────────
        // 只接受 `up-dir-<单段目录名>`，且目录必须同时满足：uploads 的直接子项、非符号链接、
        // 含 project.json。三条与 enumerateUploadsP 的登记条件同源 —— 能被列出来的才允许被删。
        // WE 库的条目根本不走这条分支（客户端按 own 分流；这里再兜一层 id 形态）。
        const dirMatch = typeof id === 'string' ? /^up-dir-([^\\/]+)$/.exec(id) : null;
        if (dirMatch) {
          const name = dirMatch[1];
          const root = normalize(ensureUploadDir());
          const target = normalize(join(root, name));
          const rel = relative(root, target);
          const directChild = Boolean(rel) && !rel.startsWith('..') && !isAbsolute(rel)
            && rel.indexOf('/') < 0 && rel.indexOf('\\') < 0;
          let st = null;
          try { st = lstatSync(target); } catch { /* 不存在 = 下面统一 400 */ }
          if (name === '.' || name === '..' || !directChild
            || !st || !st.isDirectory() || st.isSymbolicLink()
            || !existsSync(join(target, 'project.json'))) {
            res.statusCode = 400;
            res.setHeader('Content-Type', 'application/json; charset=utf-8');
            res.end(JSON.stringify({ error: 'invalid upload id' }));
            return;
          }
          let removedDir = false;
          try { rmSync(target, { recursive: true, force: true }); removedDir = true; } catch { /* 占用等：下面如实回 500 */ }
          // 删失败（Windows 上正被转码 / 预览句柄占用是最现实的形态）不许回 200：客户端会把
          // 200 当成功、重拉库存后条目还在，用户看到的是「点了没反应」。
          if (!removedDir) {
            res.statusCode = 500;
            res.setHeader('Content-Type', 'application/json; charset=utf-8');
            res.end(JSON.stringify({ error: '目录被占用或权限不足，稍后重试' }));
            return;
          }
          await removeUploadMeta(id);
          res.setHeader('Content-Type', 'application/json; charset=utf-8');
          res.end(JSON.stringify({ removed: true }));
```

</details>

**依据 5 · 源码核查**：[src/client/plugin-apply.js:252-277](https://github.com/elysia395/dsh-wallpaper-engine/blob/0f3944032c9ef38875a5abd7818b6a7bca5e03bd/src/client/plugin-apply.js#L252-L277)

退出回调处置计时器等客户端状态。

<details>
<summary>查看原文（26行）</summary>

```text
      for (const [, hooks] of weLayerHooks()) {
        try { hooks.sync(); } catch { /* 单层对时失败不许带崩挂载 */ }
      }
      return () => {
        disposed = true;
        petLink.dispose();
        unsub();
        unsubEffects();
        weSetLayerAttacher(null);
        weSetRegistryListener(null);
        for (const [, unsubLayer] of layerUnsubs) unsubLayer();
        layerUnsubs.clear();
        if (ocWatch) { try { clearInterval(ocWatch); } catch { /* ignore */ } ocWatch = 0; }
        if (urlWatch) { try { clearInterval(urlWatch); } catch { /* ignore */ } urlWatch = 0; }
        if (invWatch) { try { clearInterval(invWatch); } catch { /* ignore */ } invWatch = 0; }
        if (typeof window !== "undefined" && typeof window.removeEventListener === "function") {
          for (const t of ocListeners) window.removeEventListener(t, onOcclusionChange);
          if (pageShowBound) window.removeEventListener("pageshow", onBackVisible);
          window.removeEventListener("error", onClientError);
          window.removeEventListener("unhandledrejection", onClientError);
          if (pageHideBound) window.removeEventListener("pagehide", onPageHideFlush);
          if (fontPageHideBound) window.removeEventListener("pagehide", onPageHideFlushFontSet);
        }
        if (backVisBound && typeof document !== "undefined" && typeof document.removeEventListener === "function") {
          document.removeEventListener("visibilitychange", onBackVisible);
        }
```

</details>

#### 缺口

- 没有新的真实 profile 安装、启停和备份恢复验证。
  **影响**：无法保证特定机器的退出用时及残留。
  **进一步探讨**：在临时 profile 只用可丢弃素材，核对调用结束和重载后的界面，再检查库存记录。

<a id="research-q05"></a>

<a id="detail-section-15"></a>

### Q05 · 能否按输入延迟而不是单独的帧率决定何时降低壁纸开销？

**研究主题**：新假设与验证、工程质量与复用

#### 完整回答

已有界面和壁纸双读数、运行时探测及帧节流，因而可以提出待验证设计：先用同场聊天输入和滚动的延迟判定交互是否受影响，再决定是否降画质或暂停实时背景；观察宿主、浏览器和渲染指标来排除只是把壁纸画慢的误判。用同一素材分别测试静态、普通实时和低频绘制，每种以首帧、输入到可见更新和滚动稳定性为验收条件。若仅壁纸帧变化而交互时间无改善，或多种素材结果不稳定，就不能据此自动切换，保留手动选择。

#### 证据与依据

**依据 1 · 源码核查**：[src/extensions/ext-perf.js:154-186](https://github.com/elysia395/dsh-wallpaper-engine/blob/0f3944032c9ef38875a5abd7818b6a7bca5e03bd/src/extensions/ext-perf.js#L154-L186)

界面和壁纸统计分开，可作比较基线。

<details>
<summary>查看原文（33行）</summary>

```text
function perfSampleTick() {
  if (!perfTimer) return;
  const kind = perfKindOf(perfSel);
  let wallFps = 0;
  let note;
  if (kind === "live") {
    const r = perfLiveSample(liveFrameEl());
    wallFps = r.fps;
    note = r.note;
  } else if (kind === "video") {
    const v = perfVideoEl();
    const now = perfNow();
    if (!v) note = weT("等待视频");
    else if (v.paused || v.ended) {
      // 暂停时把基线也清掉：恢复播放的第一拍要重新起算，不能把暂停时长算进帧率。
      note = weT("已暂停");
      perfVideoElRef = null;
      perfVideoAt = 0;
    } else {
      const frames = perfVideoFrames(v);
      if (v !== perfVideoElRef || !perfVideoAt) {
        perfVideoElRef = v;
        perfVideoFramesVal = frames;
        perfVideoAt = now;
        note = weT("等待视频");
      } else {
        const dt = (now - perfVideoAt) / 1000;
        const df = frames - perfVideoFramesVal;
        perfVideoElRef = v;
        perfVideoFramesVal = frames;
        perfVideoAt = now;
        if (dt > 0 && df >= 0) wallFps = Math.round(df / dt);
        note = weT("视频");
```

</details>

**依据 2 · 源码核查**：[src/extensions/ext-perf.js:219-247](https://github.com/elysia395/dsh-wallpaper-engine/blob/0f3944032c9ef38875a5abd7818b6a7bca5e03bd/src/extensions/ext-perf.js#L219-L247)

多个订阅共享采样并可解除。

<details>
<summary>查看原文（29行）</summary>

```text
function perfSubscribe(selLike, push) {
  perfSampleSubs.add(push);
  perfSel = selLike;
  const key = perfSampleKey(selLike);
  if (key !== perfKey) {
    perfKey = key;
    perfVideoElRef = null;
    perfVideoAt = 0;
    perfVideoFramesVal = 0;
    perfPublish(null);
  }
  if (!perfTimer) {
    perfUiFrames = 0;
    perfUiFps = 0;
    perfUiFrom = perfNow();
    perfTimer = setInterval(perfSampleTick, PERF_SAMPLE_MS);
    if (typeof requestAnimationFrame === "function") perfRaf = requestAnimationFrame(perfUiTick);
    perfSampleTick();
  } else {
    push(perfSampleLatest);
  }
  return function unsubscribe() {
    perfSampleSubs.delete(push);
    if (perfSampleSubs.size === 0) perfStop();
  };
}

/**
 * 岛与浮窗共用的读数 hook。开关关着时也**无条件**调用它（hooks 规则），
```

</details>

**依据 3 · 源码核查**：[src/client/media-frame.js:120-139](https://github.com/elysia395/dsh-wallpaper-engine/blob/0f3944032c9ef38875a5abd7818b6a7bca5e03bd/src/client/media-frame.js#L120-L139)

实际绘制频率与视频回调分离，构成负对照。

<details>
<summary>查看原文（20行）</summary>

```text
function weDrawTick() {
  const ctx = weDrawCtx;
  if (!ctx || !ctx.canvas.isConnected) return;
  const now = performance.now();
  // 首绘直接画；之后只画「距上一笔够一帧」的那些，其余帧只重挂回调。
  // 节流只决定「这一帧画不画」，rVFC / rAF 的重挂节奏不变（视频照常解码）。
  // #411：软渲染再降一档（15fps）；硬件路径仍是 30fps 上限。
  const softRender = isSoftRenderThrottled();
  if (softRender) noteSoftRenderThrottle();
  const minInterval = softRender ? SOFT_RENDER_MIN_INTERVAL_MS : WE_DRAW_MIN_INTERVAL_MS;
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
```

</details>

#### 缺口

- 输入延迟阈值和自动策略尚无证据。
  **影响**：收益与可能误降级均未知。
  **进一步探讨**：记录固定操作脚本的内外信号，用同一素材重复对照。

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)
