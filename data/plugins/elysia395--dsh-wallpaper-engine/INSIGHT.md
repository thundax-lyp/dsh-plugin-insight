# DSH Wallpaper Engine

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)

源码版本：[a1752b9](https://github.com/elysia395/dsh-wallpaper-engine/tree/a1752b98aa0754092bcc3fa915e449d63288d448)

<!-- BEGIN META -->
[![GitHub ★ 10,402](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=10%2C402&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/elysia395/dsh-wallpaper-engine) [![npm 30d 121,398](https://img.shields.io/static/v1?label=npm+30d&message=121%2C398&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-plugin-wallpaper-engine) [![最新发布 2026-12-13](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-13&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-plugin-wallpaper-engine)
<!-- END META -->

> **功能**：将本地 Wallpaper Engine 素材作为 DSH 网页的聊天背景，管理播放与显示效果。

> **亮点**：用户可保留动态画面而不启用指针转发和系统音频反应，给只看背景的人留下较少互动的选项。[Q02](#research-q02)

> **主要限制**：降帧发生在停顿之后，软件渲染暂停也需首帧。上传删除还可能改变磁盘和索引。[Q02](#research-q02) [Q03](#research-q03)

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
  - [Q01 · 已有本地壁纸的人如何在 DSH 恢复背景？](#detail-section-11)
  - [Q02 · 背景模式关闭哪些互动，什么时候还会卡顿？](#detail-section-12)
  - [Q03 · 撤下背景、隔离网页和删除上传文件有什么差别？](#detail-section-13)
  - [Q04 · 以输入延迟决定是否继续动态播放值得尝试吗？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：已有可信本地素材的人可复用背景，同时检查对话文字可读性。[Q01](#research-q01)

固定静图免去实时绘制和媒体后端。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 库存恢复 | 复用背景 | 需媒体桥和可用文件 |
| 播放控制 | 启停互动与暂停 | 模式依赖固定源码 |
| 素材管理 | 管理上传副本 | 删除影响磁盘 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| 网页服务和媒体桥 | 必需 | 提供设置及文件 | 库存可能为空 |
| 完整客户端构建 | 必需 | 启动页面 | 无法恢复选择 |
| 可用图形后端 | 实时场景需要 | 动态绘制 | 可能暂停 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 准备 | 用户备份设置与素材副本 | 静态图可读 |
| 比较 | 用户启用背景模式并连续输入 | 记录延迟与辨认错误 |
| 退出 | 用户停用插件 | 保留文件并恢复主题 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次 | 素材存储和下载量未知 | 核对路径及制品 | 需可信来源 |
| 持续 | 图形负载与电耗未测 | 调节对比度和互动 | 设备差异未知 |
| 恢复 | 副本空间未知 | 恢复设置与媒体关联 | 删除可能部分失败 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 展示 | 可恢复选择 | 实际可读性 |
| 负载 | 按模式限制指针和音频 | 首屏延迟 |

> **思考**：降帧发生在停顿之后，软件渲染暂停也需首帧。上传删除还可能改变磁盘和索引。[Q02](#research-q02) [Q03](#research-q03)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：用户可保留动态画面而不启用指针转发和系统音频反应，给只看背景的人留下较少互动的选项。[Q02](#research-q02)

将指针和音频按同一模式分别控制，移植需同时验证浏览器事件与媒体后端。[Q02](#research-q02)

<a id="detail-section-5"></a>

### 1.4 主要限制

降帧发生在停顿之后，软件渲染暂停也需首帧。上传删除还可能改变磁盘和索引。[Q02](#research-q02) [Q03](#research-q03)

<a id="detail-section-6"></a>

### 1.5 使用建议

仅观察。先用静态副本，再对照背景模式。阅读或输入受影响就关停并恢复原主题，保留素材库。[Q03](#research-q03) [Q04](#research-q04)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定源码覆盖加载、互动、场景保护和上传删除。未运行插件或测量性能。 以键入延迟触发静态回退可能比只看帧率更合适，若误切频繁则放弃。[Q04](#research-q04)

- 已检查：作者 README、包清单、源码路径 package.json、cordis.patch.yml、lib/index.js、packages/media-bridge/lib/index.js、scripts/build-client.mjs、src/client/plugin-apply.js、docs/CHANGELOG.md、lib/settings-schema.js、src/live-layer/pointer.js、packages/media-bridge/lib/routes/now-playing.js、src/live-layer/watch.js、src/media-prep.js、src/client/media-frame.js、src/wallpaper/app-mount.js、packages/media-bridge/lib/routes/upload.js 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定源码覆盖加载、互动、场景保护和上传删除。未运行插件或测量性能。
- 下一步：同设备对照键入和恢复结果。

**分析版本**

- **仓库**：[elysia395/dsh-wallpaper-engine](https://github.com/elysia395/dsh-wallpaper-engine)
- **版本号**：1.5.4（[固定提交 a1752b9](https://github.com/elysia395/dsh-wallpaper-engine/tree/a1752b98aa0754092bcc3fa915e449d63288d448)）
- **版本日期**：2026-12-21（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

以键入延迟触发静态回退可能比只看帧率更合适，若误切频繁则放弃。[Q04](#research-q04)

同设备对照键入和恢复结果。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 66 | 13830 | — | — | 448344 |
| .cjs | source | 3 | 504 | 440 | 40 | — |
| .mjs | source | 13 | 3646 | 2065 | 1441 | — |
| .js | source | 275 | 108298 | 77012 | 29555 | — |
| .mjs | test | 202 | 107250 | 80097 | 23489 | — |

</details>

**活跃度**

[![Issue 未关闭 12](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=12&color=737b86&logo=github)](https://github.com/elysia395/dsh-wallpaper-engine/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 77](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=77&color=737b86&logo=github)](https://github.com/elysia395/dsh-wallpaper-engine/issues?q=is%3Aissue+created%3A2026-11-22T03%3A19%3A54.695Z..2026-12-22T03%3A19%3A54.695Z) [![近30天关闭 88](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=88&color=737b86&logo=github)](https://github.com/elysia395/dsh-wallpaper-engine/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-22T03%3A19%3A54.695Z..2026-12-22T03%3A19%3A54.695Z)



统计日期：2026-12-22。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：对话背景如何兼顾可读性和输入响应？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 已有本地壁纸的人如何在 DSH 恢复背景？

**研究主题**：场景与需求、功能与机制、贡献与相对优势

#### 完整回答

用户希望重开对话仍能看到选定素材，而且输入区文字可读。根补丁分别装配主模块和媒体桥，主模块依赖网页服务并管理设置，子包注册库存与媒体路由。构建脚本将启动逻辑内联到客户端，网页端先读持久设置、应用启动暂停并加载字体，再等首屏后读取库存。相较固定一张静图，能恢复动态选择并安排加载次序，但若中途出现未预料异常，捕获错误也不等于库存已经恢复。

#### 证据与依据

**依据 1 · 源码核查**：[package.json:2-10](https://github.com/elysia395/dsh-wallpaper-engine/blob/a1752b98aa0754092bcc3fa915e449d63288d448/package.json#L2-L10)

作者描述与主入口

```text
  "name": "dsh-plugin-wallpaper-engine",
  "version": "1.5.4",
  "description": "Wallpaper Engine backgrounds for the DSH web GUI: render your local Wallpaper Engine wallpapers behind the chat — Scene and Web in real time through the bundled WebWallGL engine, Video played directly — with iOS-style liquid glass, adjustable blur/scrim/border/opacity, custom typography and caret, and a liquid-glass makeover of the whole settings window. Prerequisite: DeepSeek Harness 0.1.0-rc.2+ / 0.2 / 0.3 kernel (the whole 0.1 line from 0.1.0-rc.2, including 0.2.0-rc.1+ and 0.3.0-rc.1+) and Node.js >=22.12.0. No version restriction on dsh-better-sidebar.",
  "type": "module",
  "engines": {
    "node": ">=22.12.0",
    "dsh": "^0.1.0-rc.2 || ^0.2.0-rc.1 || ^0.3.0-rc.1"
  },
  "main": "lib/index.js",
```

**依据 2 · 源码核查**：[cordis.patch.yml:28-31](https://github.com/elysia395/dsh-wallpaper-engine/blob/a1752b98aa0754092bcc3fa915e449d63288d448/cordis.patch.yml#L28-L31)

主包挂载

```text
    # and machine-checked, so the route count is deliberately not repeated here).
    - id: wallpaper-engine
      name: 'dsh-plugin-wallpaper-engine'
    # Second row: the `about-notice` component's host half (C8′, P2-1). The host
```

**依据 3 · 源码核查**：[cordis.patch.yml:58-61](https://github.com/elysia395/dsh-wallpaper-engine/blob/a1752b98aa0754092bcc3fa915e449d63288d448/cordis.patch.yml#L58-L61)

组合媒体桥

```text
    # same as the fx / parallax / fonts rows below). The `id` is frozen.
    - id: wallpaper-engine-media-bridge
      name: 'dsh-plugin-wallpaper-engine-media-bridge'
      # webServer is a hard dependency (`inject = ['webServer']` in lib/index.js):
```

**依据 4 · 源码核查**：[lib/index.js:186-199](https://github.com/elysia395/dsh-wallpaper-engine/blob/a1752b98aa0754092bcc3fa915e449d63288d448/lib/index.js#L186-L199)

网页服务要求

<details>
<summary>查看原文（14行）</summary>

```text
export const inject = ['webServer'];

export function apply(ctx) {
  // 注册面容错（只吞本插件命名空间内的"重复路由" = 旧安装残留；其余错误照抛）。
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
```

</details>

**依据 5 · 源码核查**：[lib/index.js:379-386](https://github.com/elysia395/dsh-wallpaper-engine/blob/a1752b98aa0754092bcc3fa915e449d63288d448/lib/index.js#L379-L386)

设置路由

```text
  registerSettingsRoutes(webServer, {
    disposers, base: BASE, ctx, mediaOriginApi,
    readSettings, isBetterSidebarLoaded, sanitizeSettings, withLegacyFontValues, mergeSettings,
    armBodyIdleTimeout, lingerClose,
  });

  // 7b. 「缓存位置」（高级页签）→ lib/routes/cache-dir.js。一条 POST；当前值随 /inventory
  //     的 `cacheDir` 下发。⚠️ `cacheBaseDir` 传的是**访问器**不是值：它就是"每次现读
```

**依据 6 · 源码核查**：[packages/media-bridge/lib/index.js:173-195](https://github.com/elysia395/dsh-wallpaper-engine/blob/a1752b98aa0754092bcc3fa915e449d63288d448/packages/media-bridge/lib/index.js#L173-L195)

库存与媒体读取

<details>
<summary>查看原文（23行）</summary>

```text
    registerInventoryRoutes(webServer, {
      ...keys, disposers,
    });

    // 1b. 图片 / 幻灯片壁纸的图集清单（`/slides/<token>`）→ 本包 `./routes/slides.js`。
    //     `listImages` 走键表 `kernel:listImages`（内核扫描族），`mediaMap` / `tokenFor`
    //     仍是 `...keys` 的 `apply:` 面（与 `/media` 同一张 token 表）。
    registerSlidesRoutes(webServer, {
      ...keys, disposers, http: keys.http,
    });

    // 2/3a. 派生媒体族（源元信息 / 抽帧转码 + 进度 / 视频缩略图）→ 本包 `./routes/media-derived.js`。
    registerMediaDerivedRoutes(webServer, {
      ...keys, disposers, readConfig,
    });

    // 2/3. 媒体 + 预览原始字节（`/media`、`/preview`）→ 本包 `./routes/media-bytes.js`。
    registerMediaBytesRoutes(webServer, {
      ...keys, disposers,
    });

    // 3c-3b/3c-5. 场景帧服务族（实时抓帧缓存 / 自定义画面）→ 本包 `./routes/scene-frame.js`。
    registerSceneFrameRoutes(webServer, {
```

</details>

**依据 7 · 源码核查**：[scripts/build-client.mjs:738-741](https://github.com/elysia395/dsh-wallpaper-engine/blob/a1752b98aa0754092bcc3fa915e449d63288d448/scripts/build-client.mjs#L738-L741)

内联启动模块

```text
  {
    file: 'src/client/plugin-apply.js',
    why: 'src/client.js 正文的浏览器半边插件入口 apply(ctx)（fiber 生命周期与清理链、启动链、宿主服务接线）—— 构建期内联在正文之前，同处一个扁平作用域（函数声明提升，exports.apply 文本不变）',
    markers: ['function apply(ctx) {', 'prefetchFontSetList();', 'loadPersisted()', 'afterFirstPaint'],
```

**依据 8 · 源码核查**：[scripts/build-client.mjs:884-886](https://github.com/elysia395/dsh-wallpaper-engine/blob/a1752b98aa0754092bcc3fa915e449d63288d448/scripts/build-client.mjs#L884-L886)

输出网页脚本

```text
const OUTPUTS = [
  { kind: 'compiled', label: 'lib/client.js', target: resolve(root, 'lib', 'client.js'), inlined: INLINE_MODULES, text: buildMainBundle() },
  ...loadSubpackageRecipes().map((recipe) => (recipe.prebuilt != null
```

**依据 9 · 源码核查**：[src/client/plugin-apply.js:666-693](https://github.com/elysia395/dsh-wallpaper-engine/blob/a1752b98aa0754092bcc3fa915e449d63288d448/src/client/plugin-apply.js#L666-L693)

暂停、字体和首屏后库存读取

<details>
<summary>查看原文（28行）</summary>

```text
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
  //
  // ⚠️ 终止 `.catch` 是**必须**的：这条链上任何一步 reject，后面的 `loadInventory` 就永不执行 ——
  // 选择器永久停在「扫描 Wallpaper Engine…」，一次性提示也不收敛（用户只能靠刷新或禁用插件自救）。
  // 各步内部已各自消化可预期的失败（宿主不可达 / 存储被拒 / 坏 JSON），这一条兜的是"没预料到的那次抛"。
  // 库存这一腿排在**首帧之后**再跑（`afterFirstPaint` 见上）。大库上它要等一轮全盘
  // 扫描，而首帧之前没有任何界面等它 ⇒ 没必要在宿主启动那几百毫秒里跟它抢 I/O。
  // 与 settings / fontset 分离不影响正确性：链尾的 `revalidateSelection()` 只依赖库存本身。
  loadPersisted()
    .then(applyStartPaused)
    .then(loadFontSet)
    .then(afterFirstPaint)
    .then(() => { prefetchInventoryOnce(); return loadInventory(); })
    .then(loadGlassPresets)
    .catch((err) => {
    // 链断在任何一步都可能留下没被消费的启动预取；它们属于**这一次**启动链，
    // 不能留到用户后来的手动刷新 / 切字体集时冒充新响应（陈旧库存/清单）。
    inventoryBootPrefetch = null;
```

</details>

#### 缺口

- 发布包是否包含完整客户端未核验。
  **影响**：源码可构建关系不保证可安装。
  **进一步探讨**：核查发行文件并在测试配置重开同一壁纸。

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 背景模式关闭哪些互动，什么时候还会卡顿？

**研究主题**：工程质量与复用、缺陷与关键质疑

#### 完整回答

固定源码默认背景模式。指针转发需要交互模式和实际播放，条件不符会卸下监听。媒体桥还要检查音源和环境配置才请求系统音频；曲目信息另有开关，因此关闭音频未必关停整个后端。实时场景在隐藏或停播时仅记录停顿，玻璃效果关闭时也有仅记录路径。触发降帧时已有停顿；软件渲染暂停又以首帧出现为前提。这些机制能减少特定工作，却不保证初次加载和输入延迟。变更记录把播放模式列在未发布部分，不能按包版本推定用户已有。

#### 证据与依据

**依据 1 · 源码核查**：[docs/CHANGELOG.md:17-22](https://github.com/elysia395/dsh-wallpaper-engine/blob/a1752b98aa0754092bcc3fa915e449d63288d448/docs/CHANGELOG.md#L17-L22)

作者标记未发布

```text
### 未发布

#### 性能：新增播放模式，默认背景模式关闭指针注入与系统音频反应（#578，2026-12-19）

- **新设置与默认值**：「画面 → 播放与节能」新增「播放模式」（`playbackMode`，`background` / `interactive` 枚举，默认 `background`，归 `core` 命名空间与播放页签重置）。`background`（推荐）下客户端不挂窗口级鼠标监听、不向渲染页注入 `pushPointer`（视差 / 点击交互 / 跟随光标脚本静默），宿主也不采集系统音频：`/audio-spectrum` 恒 `running: false`、客户端不装音频桥、不启动采集子进程也不申请音频权限；场景 / 网页壁纸包内 BGM 与模拟频谱照常。切到 `interactive` 恢复指针注入与系统音频反应；Now Playing 元数据在背景模式下仍按 1Hz 轮询。
- **热切换与后端**：设置里切换立即生效（客户端装卸监听、重算媒体同步；`onPlaybackMode` 归一化非法值并 `syncLayers`，切回背景模式时等设置落盘后主动通知宿主 `/media-status`，即使暂停 / 隐藏也会停止采集）。宿主路由将播放模式与 `audioSource` / `mediaIntegration` / `DSH_WE_MEDIA_NO_AUDIO=1` 统一收进纯函数 `resolveMediaPolicy`；已有后端由门面 `setAudio` 透传 —— `supervisor.setAudio` 真正重启子进程（`--no-audio` + 不订阅 `spectrum`），`legacy.setAudio` 停 / 启采集进程并作废旧代次，均不影响 Now Playing。
```

**依据 2 · 源码核查**：[lib/settings-schema.js:807-812](https://github.com/elysia395/dsh-wallpaper-engine/blob/a1752b98aa0754092bcc3fa915e449d63288d448/lib/settings-schema.js#L807-L812)

模式默认值

```text
  // /audio-spectrum / 不装 __wp.setAudioBridge，宿主音频采集也不启动；场景内置音频 / 模拟频谱
  // 照常。interactive 恢复旧行为（指针注入 + 系统音频反应）。Now Playing 元数据单独由
  // mediaIntegration 控制，不随它关闭。**不进外观 / 整机预设**（PRESET_EXCLUDED_KEYS）。
  playbackMode: 'background',
  // 实时渲染的**自动画质**（webwallgl 的 autoQuality，默认开 = 与升级前一致）：帧率达不到
  // 上限的 85% 时，引擎会逐级降低后处理（发光 / 音频可视化 / 光晕）与粒子、关 AA 来保帧率。
```

**依据 3 · 源码核查**：[src/live-layer/pointer.js:21-32](https://github.com/elysia395/dsh-wallpaper-engine/blob/a1752b98aa0754092bcc3fa915e449d63288d448/src/live-layer/pointer.js#L21-L32)

播放条件

<details>
<summary>查看原文（12行）</summary>

```text
function livePointerAllowed() {
  if (selection.playbackMode !== "interactive") return false;
  // 暂停 / 隐藏 / 遮挡 / 电池让路时不再挂监听（恢复后下次 syncLayers 会重挂）。
  if (typeof isEffectivelyPlaying === "function" && !isEffectivelyPlaying()) return false;
  return true;
}
function livePointerFlush() {
  livePointerRaf = 0;
  if (!livePointerAllowed()) return;
  const p = livePointerPending;
  const frame = livePointerFrame;
  if (!p || !frame || !frame.isConnected || !selection.sceneLiveActive) return;
```

</details>

**依据 4 · 源码核查**：[src/live-layer/pointer.js:71-77](https://github.com/elysia395/dsh-wallpaper-engine/blob/a1752b98aa0754092bcc3fa915e449d63288d448/src/live-layer/pointer.js#L71-L77)

不满足时解绑

```text
function ensureLivePointer(frame) {
  if (!livePointerAllowed()) {
    detachLivePointerListeners();
    return;
  }
  livePointerFrame = frame;
  if (typeof livePointerUninstall === "function") return;
```

**依据 5 · 源码核查**：[packages/media-bridge/lib/routes/now-playing.js:65-71](https://github.com/elysia395/dsh-wallpaper-engine/blob/a1752b98aa0754092bcc3fa915e449d63288d448/packages/media-bridge/lib/routes/now-playing.js#L65-L71)

音频和曲目分开判断

```text
export function resolveMediaPolicy(settings, env = process.env) {
  const st = settings && typeof settings === 'object' ? settings : {};
  const playbackMode = st.playbackMode === 'interactive' ? 'interactive' : 'background';
  const wantNp = st.mediaIntegration !== false;
  const wantAudio = st.audioSource !== 'off' && playbackMode === 'interactive'
    && env.DSH_WE_MEDIA_NO_AUDIO !== '1';
  return { playbackMode, wantNp, wantAudio };
```

**依据 6 · 源码核查**：[packages/media-bridge/lib/routes/now-playing.js:102-110](https://github.com/elysia395/dsh-wallpaper-engine/blob/a1752b98aa0754092bcc3fa915e449d63288d448/packages/media-bridge/lib/routes/now-playing.js#L102-L110)

后端按策略启动和设置音频

```text
    const { wantNp, wantAudio } = resolveMediaPolicy(st, process.env);
    if (!wantAudio && !wantNp) {
      // 两条都关：不启动；若之前已启动过则停掉采集（元数据轮询无害，保持旧行为）。
      mediaBackend.setAudio(false);
      return;
    }
    mediaBackend.start({ audio: wantAudio });
    // 已启动时（interactive↔background 切换）真正停/启音频采集，而不是只改返回给浏览器的值。
    mediaBackend.setAudio(wantAudio);
```

**依据 7 · 源码核查**：[src/live-layer/watch.js:221-231](https://github.com/elysia395/dsh-wallpaper-engine/blob/a1752b98aa0754092bcc3fa915e449d63288d448/src/live-layer/watch.js#L221-L231)

隐藏状态的处理

<details>
<summary>查看原文（11行）</summary>

```text
function noteLiveStall(ms, frame, meta) {
  if (liveGuardIsDisabled()) return;
  const now = Date.now();
  const hidden = typeof document !== "undefined" && document.hidden === true;
  const playing = isEffectivelyPlaying();
  if (hidden || !playing) {
    // 只留证据：不碰 liveGuardUntil、不下发 fps。节流与玻璃关同规格，但计数分开 ——
    // 两种 record-only 现场是两组独立对照，混用计数会让其中一组被另一组吃掉。
    if (now - liveGuardMutedLoggedAt < LIVE_GUARD_OFF_LOG_MS) { liveGuardMutedSuppressed += 1; return; }
    const mergedMuted = liveGuardMutedSuppressed ? " (+" + liveGuardMutedSuppressed + ")" : "";
    liveGuardMutedLoggedAt = now;
```

</details>

**依据 8 · 源码核查**：[src/live-layer/watch.js:247-259](https://github.com/elysia395/dsh-wallpaper-engine/blob/a1752b98aa0754092bcc3fa915e449d63288d448/src/live-layer/watch.js#L247-L259)

记录或进入降帧

<details>
<summary>查看原文（13行）</summary>

```text
    liveGuardOffSuppressed = 0;
    liveGuardLastStallAt = now;
    reportClientDiag("live-guard", "stall=" + Math.round(ms) + "ms glass=off" + merged + livePerfSuffix() + liveStallMetaSuffix(meta));
    return;
  }
  const step = liveGuardStep(liveGuardUntil, now, true);
  liveGuardUntil = step.until;
  if (step.start) {
    liveGuardLastStallAt = now;
    reportClientDiag("live-guard",
      "stall=" + Math.round(ms) + "ms glass=on → fps=" + liveGuardTargetFps() + " hold=" + (LIVE_GUARD_HOLD_MS / 1000) + "s" + livePerfSuffix() + liveStallMetaSuffix(meta));
  }
  applyLiveGuardFps(frame, step.until, now);
```

</details>

**依据 9 · 源码核查**：[src/live-layer/watch.js:455-465](https://github.com/elysia395/dsh-wallpaper-engine/blob/a1752b98aa0754092bcc3fa915e449d63288d448/src/live-layer/watch.js#L455-L465)

首帧后软件渲染暂停

<details>
<summary>查看原文（11行）</summary>

```text
    // 软渲染兜底：首帧出来后探测一次 GPU 后端。软渲染（SwiftShader /
    // llvmpipe / 无 WebGL）撑不起实时 WebGL，继续跑会把整页拖死；这时 pause()
    // 渲染页、留住最后一帧当静态画面。用户关掉「软件渲染时暂停」即恢复旧行为。
    if (watch.firstFrame && !watch.softRender && liveSoftRenderProbeNow()
      && selection.sceneSoftRenderPause !== false) {
      watch.softRender = true;
      watch.stall = 0;
      liveLog("soft-render-pause", "wid=" + watch.wid + " 检测到软件渲染（"
        + (liveSoftRenderName || weT("无 WebGL")) + "）→ 暂停实时渲染，保留最后一帧", "warn");
      try { const wp = cur.contentWindow && cur.contentWindow.__wp; if (wp) wp.pause(); } catch { /* ignore */ }
    }
```

</details>

#### 缺口

- 没有同机键入和渲染时间分布。
  **影响**：不能推断具体节电或延迟收益。
  **进一步探讨**：固定场景比较两种模式、静态图和关闭壁纸时的输入延迟。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 撤下背景、隔离网页和删除上传文件有什么差别？

**研究主题**：依赖、兼容与流程、效果与总成本

#### 完整回答

网页素材以允许脚本的沙箱框架加载，场景渲染页需要同源控制接口，两条路径不能共用同一隔离结论。远程挂载还需确认应用前缀和媒体路径。卸载时会取消延迟渲染准备，上传库删除则涉及磁盘操作。单文件删除尝试失败后仍继续移除元数据，使用者必须核对返回的移除标志和实际文件。试用应使用可信副本，退回原界面不必清空素材库。

#### 证据与依据

**依据 1 · 源码核查**：[src/media-prep.js:528-538](https://github.com/elysia395/dsh-wallpaper-engine/blob/a1752b98aa0754092bcc3fa915e449d63288d448/src/media-prep.js#L528-L538)

网页素材沙箱

<details>
<summary>查看原文（11行）</summary>

```text
    media = document.createElement("iframe");
    media.src = sel.url;
    media.setAttribute("frameborder", "0");
    media.setAttribute("scrolling", "no");
    // 安全隔离：WE web 壁纸是 workshop 第三方 HTML/JS，而 media 路由与宿主
    // 同源 —— 不 sandbox 的话壁纸脚本可以 DSH 宿主 origin 身份调用宿主全部
    // API。allow-scripts 保留动态壁纸能力，但拿到 opaque origin（无
    // allow-same-origin），无法再冒用宿主身份。
    media.setAttribute("sandbox", "allow-scripts");
    media.className = "we-media we-iframe";
  }
```

</details>

**依据 2 · 源码核查**：[src/client/media-frame.js:275-285](https://github.com/elysia395/dsh-wallpaper-engine/blob/a1752b98aa0754092bcc3fa915e449d63288d448/src/client/media-frame.js#L275-L285)

场景渲染页控制关系

<details>
<summary>查看原文（11行）</summary>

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
```

</details>

**依据 3 · 源码核查**：[src/wallpaper/app-mount.js:100-115](https://github.com/elysia395/dsh-wallpaper-engine/blob/a1752b98aa0754092bcc3fa915e449d63288d448/src/wallpaper/app-mount.js#L100-L115)

挂载前缀调整

<details>
<summary>查看原文（16行）</summary>

```text
 * `?we-app-mount=` 逃生舱（探测出错时唯一的人工干预口子）。
 *
 *   · `?we-app-mount=/app/Harness/dsh` —— 强制这个前缀（探测不到、或层级猜错时手填）；
 *   · `?we-app-mount=0` / `off` / `root` / 空值 —— 强制站点根（探测误判出前缀时关掉）；
 *   · 畸形值（带 scheme、`//host`、反斜杠、空白）—— **忽略**，回退自动探测，绝不把请求
 *     指到另一个源上去。
 *
 * @returns {string|null} null = 没有这个参数（走探测）；`""` = 显式站点根。
 */
function weMountOverride(search) {
  const q = String(search == null ? "" : search);
  if (!q) return null;
  let raw;
  try {
    const params = new URLSearchParams(q.charAt(0) === "?" ? q.slice(1) : q);
    raw = params.get("we-app-mount");
```

</details>

**依据 4 · 源码核查**：[src/client/plugin-apply.js:415-426](https://github.com/elysia395/dsh-wallpaper-engine/blob/a1752b98aa0754092bcc3fa915e449d63288d448/src/client/plugin-apply.js#L415-L426)

卸载取消准备

<details>
<summary>查看原文（12行）</summary>

```text
        cancelLiveFrameBackfill(); // 卸载后不得再发 HEAD/PUT（少这一步就漏一次）
        stopLiveWatch();
        cancelLiveMount("unload"); // 延迟期那个正在预热的渲染页也要终止（否则卸载后仍在后台跑）
        abortTranscodeUpgrade(); // 含 clearUpgradePoll + AbortController.abort（否则卸载后 500ms 轮询永久泄漏）
        cancelPendingPersist(); // 模块级 persistTimer 不属于 fiber：不取消则 200ms 后仍会写一次
        cancelPendingFontSet(); // 字体集那条通道的 timer 同理（各自一个模块级 timer）
        cancelUserPropsCommit(); // 「壁纸属性」拖动期的尾部提交也是模块级 timer（同上）
        // 创意工坊任务轮询与扫码轮询是模块级 interval：卸载/禁用后不主动停就会继续
        // 每 0.7–2s 打一次 `/downloads` 并 emit。强制停（不带 owner）。
        try { onLeaveWorkshopView(); } catch { /* 未内联时也不许带崩拆卸 */ }
        // media-info 探测的 AbortController 也要断开 (token 可能永远不再变化)
        abortMediaInfoProbe();
```

</details>

**依据 5 · 源码核查**：[packages/media-bridge/lib/index.js:219-226](https://github.com/elysia395/dsh-wallpaper-engine/blob/a1752b98aa0754092bcc3fa915e449d63288d448/packages/media-bridge/lib/index.js#L219-L226)

上传路由接线

```text
    // 4/5/6. 上传资产族（导入 / 删除 / 切换上传目录）→ 本包 `./routes/upload.js`。
    registerUploadRoutes(webServer, {
      ...keys, disposers, readConfig, http: keys.http,
    });

    // 6b. 图片 URL 导入 / 刷新（Bing 每日一图内置源）→ 本包 `./routes/url-import.js`。
    //     下载后仍是普通自定义壁纸；只有用户主动添加的源才会联网。
    registerUrlImportRoutes(webServer, {
```

**依据 6 · 源码核查**：[packages/media-bridge/lib/routes/upload.js:393-406](https://github.com/elysia395/dsh-wallpaper-engine/blob/a1752b98aa0754092bcc3fa915e449d63288d448/packages/media-bridge/lib/routes/upload.js#L393-L406)

删除文件和元数据分开处理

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

#### 缺口

- 没有远端代理和磁盘异常测试。
  **影响**：无法保证各部署都能恢复素材关联。
  **进一步探讨**：用独立素材副本核对路径、文件和元数据。

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 以输入延迟决定是否继续动态播放值得尝试吗？

**研究主题**：新假设与验证、采用判断、效果与总成本

#### 完整回答

建议观察。现有停顿处理有状态条件，故可尝试在输入持续变慢时直接切回静态封面。用相同设备、文本和场景比较现有处理、静态背景和自动切换，记录按键到显示的高分位延迟、误切换次数和文字辨认错误。若延迟不降或误切打断编辑，就放弃。只需要底色的人直接用静态主题即可。

#### 证据与依据

**依据 1 · 源码核查**：[src/live-layer/watch.js:252-259](https://github.com/elysia395/dsh-wallpaper-engine/blob/a1752b98aa0754092bcc3fa915e449d63288d448/src/live-layer/watch.js#L252-L259)

现有降帧触发点

```text
  const step = liveGuardStep(liveGuardUntil, now, true);
  liveGuardUntil = step.until;
  if (step.start) {
    liveGuardLastStallAt = now;
    reportClientDiag("live-guard",
      "stall=" + Math.round(ms) + "ms glass=on → fps=" + liveGuardTargetFps() + " hold=" + (LIVE_GUARD_HOLD_MS / 1000) + "s" + livePerfSuffix() + liveStallMetaSuffix(meta));
  }
  applyLiveGuardFps(frame, step.until, now);
```

**依据 2 · 源码核查**：[src/live-layer/watch.js:458-464](https://github.com/elysia395/dsh-wallpaper-engine/blob/a1752b98aa0754092bcc3fa915e449d63288d448/src/live-layer/watch.js#L458-L464)

已有暂停保留画面机制

```text
    if (watch.firstFrame && !watch.softRender && liveSoftRenderProbeNow()
      && selection.sceneSoftRenderPause !== false) {
      watch.softRender = true;
      watch.stall = 0;
      liveLog("soft-render-pause", "wid=" + watch.wid + " 检测到软件渲染（"
        + (liveSoftRenderName || weT("无 WebGL")) + "）→ 暂停实时渲染，保留最后一帧", "warn");
      try { const wp = cur.contentWindow && cur.contentWindow.__wp; if (wp) wp.pause(); } catch { /* ignore */ }
```

#### 缺口

- 没有实际输入测试与用户偏好。
  **影响**：不能将动态效果等同生产效率提高。
  **进一步探讨**：同时记录首屏、持续输入和切页过程。

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)
