# DSH 明日方舟主题

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)

源码版本：[608f9f6](https://github.com/Theflowyears/dsh-arknights-theme/tree/608f9f60c9b534468ea755a1b23214f02e58b633)

<!-- BEGIN META -->
[![GitHub ★ 48](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=48&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/Theflowyears/dsh-arknights-theme) [![npm 30d 3,127](https://img.shields.io/static/v1?label=npm+30d&message=3%2C127&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-arknights-theme) [![最新发布 2026-12-07](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-07&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-arknights-theme)
<!-- END META -->

> **功能**：为 DSH 网页端更换壁纸和品牌外观，导入自选图片时按画面颜色调整遮罩。

> **亮点**：从图像颜色估算遮罩强度，减少逐图手调透明度的工作。[Q02](#research-q02)

> **主要限制**：导入会把原图交给宿主，移出清单不能证明文件清理成功。[Q03](#research-q03)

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
  - [Q01 · 切换 DSH 背景时，主题改变了哪些界面？](#detail-section-11)
  - [Q02 · 导入明暗反差很大的照片，文字一定清楚吗？](#detail-section-12)
  - [Q03 · 本地选图后原件去了哪里，移除时如何验收？](#detail-section-13)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：喜欢个性化工作界面的用户，希望更换背景后仍能看清消息和审批选项。

普通纯色主题无需处理图片存储，也无需逐图检查局部反差。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 界面 | 皮肤及图标 | 依赖网页客户端 |
| Host 路由 | 壁纸存取 | 图片会到宿主 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| 网页宿主与插槽 | 必需 | 挂载界面 | 无法完整展示 |
| 宿主资源服务 | 必需 | 提供图片 | 壁纸可能不可见 |
| 可写用户目录 | 持久导入需要 | 保留图片 | 需核查重载结果 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 加载 | 选择皮肤 | 确认文字可读 |
| 导入 | 选择允许上传的图 | 确认目标宿主 |
| 移除 | 查清单与文件 | 分别核实 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 安装 | 素材空间未知 | 查看使用条件 | 耗时未知 |
| 使用 | 图像解码和磁盘开销未知 | 检查对比度 | 取决于图像 |
| 恢复 | 存储清理成本未知 | 复查留存 | 耗时未测 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 自适应 | 按画面计算遮罩 | 局部对比度 |
| 清理 | 可移除清单项 | 文件是否删除 |

> **思考**：导入会把原图交给宿主，移出清单不能证明文件清理成功。[Q03](#research-q03)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：从图像颜色估算遮罩强度，减少逐图手调透明度的工作。[Q02](#research-q02)

绘制有销毁回调，导入数据另走宿主清单，退出皮肤和删除数据要分开验收。[Q01](#research-q01) [Q03](#research-q03)

<a id="detail-section-5"></a>

### 1.4 主要限制

导入会把原图交给宿主，移出清单不能证明文件清理成功。[Q03](#research-q03)

<a id="detail-section-6"></a>

### 1.5 使用建议

个人受控环境可试用自有图片。若文字不清或无法确认存储位置，恢复默认主题并核查留存文件。[Q03](#research-q03)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

已核查双端逻辑，未验证视觉效果或实际清理。

- 已检查：作者 README、包清单、源码路径 lib/index.js、lib/client.js、README.md 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：检查发布的双端 JavaScript，素材仅记录作者说明。
- 下一步：逐区域检查明暗对比，刷新后比对清单与文件。

**分析版本**

- **仓库**：[Theflowyears/dsh-arknights-theme](https://github.com/Theflowyears/dsh-arknights-theme)
- **版本号**：2.0.4（[固定提交 608f9f6](https://github.com/Theflowyears/dsh-arknights-theme/tree/608f9f60c9b534468ea755a1b23214f02e58b633)）
- **版本日期**：2026-12-17（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

在导入和删除时分别显示目标宿主与文件清理结果，测试存储误判是否下降。[Q03](#research-q03)

逐区域检查明暗对比，刷新后比对清单与文件。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 3 | 466 | — | — | 7630 |
| .js | source | 2 | 8212 | 7300 | 750 | — |
| .mjs | source | 1 | 463 | 382 | 67 | — |

</details>

**活跃度**

[![Issue 未关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/Theflowyears/dsh-arknights-theme/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=0&color=737b86&logo=github)](https://github.com/Theflowyears/dsh-arknights-theme/issues?q=is%3Aissue+created%3A2026-11-17T12%3A21%3A53.800Z..2026-12-17T12%3A21%3A53.800Z) [![近30天关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/Theflowyears/dsh-arknights-theme/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-17T12%3A21%3A53.800Z..2026-12-17T12%3A21%3A53.800Z)



统计日期：2026-12-17。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：个人用户导入壁纸后，能否保持界面可读并管理原图？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 切换 DSH 背景时，主题改变了哪些界面？

**研究主题**：场景与需求、功能与机制、依赖、兼容与流程

#### 完整回答

个人用户可在网页端切换壁纸和品牌图标。宿主用前缀路由服务资源，客户端给页面根节点加皮肤属性、绘制样式并挂载品牌插槽。卸载效果包含还原原先的属性和撤去壁纸。作者还展示了审批条的签名样式，实际授权应按按钮文字与操作内容判断，装饰不提供权限保障。

#### 证据与依据

**依据 1 · 源码核查**：[lib/index.js:208-216](https://github.com/Theflowyears/dsh-arknights-theme/blob/608f9f60c9b534468ea755a1b23214f02e58b633/lib/index.js#L208-L216)

注册和释放路由

```text
      const dispose = ctx.webServer.register({
        kind: 'prefix',
        path: ROUTE,
        handler: (req, res) => {
          void respond(req, res)
        },
      })
      registered = true
      return dispose
```

**依据 2 · 源码核查**：[lib/client.js:7103-7125](https://github.com/Theflowyears/dsh-arknights-theme/blob/608f9f60c9b534468ea755a1b23214f02e58b633/lib/client.js#L7103-L7125)

绘制及还原

<details>
<summary>查看原文（23行）</summary>

```text
  ctx.effect(function () {
    if (typeof document === "undefined") return function () {};
    var root = document.documentElement;
    var had = root.getAttribute("data-amiya-skin");
    root.setAttribute("data-amiya-skin", "1");
    return function () {
      if (had === null) root.removeAttribute("data-amiya-skin");
      else root.setAttribute("data-amiya-skin", had);
    };
  }, "amiya-wallpaper: skin attribute");
  ctx.effect(function () {
    return unpaintWallpaper;
  }, "amiya-wallpaper: unpaint");

  /* No registered theme and no theme-service call: the stylesheet declares the
     interface's surface tokens itself, in terms of the custom properties painted
     below. A skin that also wrote durable theme state was doing more than it
     needed to — and depending on a service whose absence hid the wallpaper. */

  paint();
  /* The embedded stylesheet is applied; this upgrades it to the live file from
     the host route when that route answers, so a CSS fix needs only a reload. */
  refreshStylesFromRoute();
```

</details>

**依据 3 · 源码核查**：[lib/client.js:7154-7164](https://github.com/Theflowyears/dsh-arknights-theme/blob/608f9f60c9b534468ea755a1b23214f02e58b633/lib/client.js#L7154-L7164)

品牌插槽

<details>
<summary>查看原文（11行）</summary>

```text
    return slots.register({ name: "sidebar.brand.mark", priority: BRAND_PRIORITY }, BrandMark);
  });
  slots.inject("sidebar.brand.name", function () {
    return slots.register({ name: "sidebar.brand.name", priority: BRAND_PRIORITY }, BrandName);
  });
  /* One occupant, not two: the picker and the step render as a single joined
     control so the sidebar foot stays legible next to the other plugins' actions. */
  slots.inject("sidebar.footer.action", function () {
    return slots.register(
      { name: "sidebar.footer.action", id: "amiya-wallpaper", order: 5, label: "壁纸" },
      WallpaperFooter,
```

</details>

**依据 4 · 作者声明**：[README.md:145-146](https://github.com/Theflowyears/dsh-arknights-theme/blob/608f9f60c9b534468ea755a1b23214f02e58b633/README.md#L145-L146)

作者描述审批外观

```text
| 随机切换 / Shuffle | 在选择器点「随机切换」即可从内置和导入壁纸中换一张，跳过当前图 / Switch to another built-in or imported wallpaper from the picker |
| 权限批准条 / Approval panel | 工具请求授权时，**允许**带阿米娅签名、**拒绝**带凯尔希签名 / When a tool needs approval, 允许 carries Amiya's signature and 拒绝 carries Kal'tsit's |
```

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 导入明暗反差很大的照片，文字一定清楚吗？

**研究主题**：工程质量与复用、功能与机制、缺陷与关键质疑

#### 完整回答

浏览器解码原图并分析像素，读取失败时终止。玻璃效果的计算用平均颜色、明暗模式和对比目标确定遮罩强度，并限制上下界。比固定透明度更能适应换图，但全图平均值不能保证某个按钮背后的局部反差。可用亮暗区域对调的两张自有图片测试消息正文、审批条和侧栏。

#### 证据与依据

**依据 1 · 源码核查**：[lib/client.js:5798-5817](https://github.com/Theflowyears/dsh-arknights-theme/blob/608f9f60c9b534468ea755a1b23214f02e58b633/lib/client.js#L5798-L5817)

读取图像并取样

<details>
<summary>查看原文（20行）</summary>

```text
async function solveImportedImage(file) {
  var buffer = await file.arrayBuffer();
  var id = "user-" + hashArrayBuffer(buffer);
  var image = await decodeImageFile(file);
  var analysis = analyseCanvas(image);
  if (analysis === null) throw new Error("无法读取这张图片的像素");
  var mean = analysis.mean;
  var record = {
    id: id,
    /* The caption the reader typed, or empty. Never derived from `file.name` — see importWallpaper. */
    title: "",
    ordinal: 0,
    source: file.type || "image",
    label: describeClient(analysis, analysis.aspect),
    accent: accentForClient(analysis),
    wide: "",
    narrow: "",
    lqip: "",
    preview: "",
    saturation: analysis.saturation,
```

</details>

**依据 2 · 源码核查**：[lib/client.js:5381-5415](https://github.com/Theflowyears/dsh-arknights-theme/blob/608f9f60c9b534468ea755a1b23214f02e58b633/lib/client.js#L5381-L5415)

颜色和遮罩计算

<details>
<summary>查看原文（35行）</summary>

```text
function solveVeilClient(meanRgb, veilRgb, labelRgb, target, ceiling) {
  if (contrastRatio(compositeVeil(meanRgb, veilRgb, ceiling), labelRgb) < target) return ceiling;
  var low = 0;
  var high = ceiling;
  for (var i = 0; i < 26; i += 1) {
    var mid = (low + high) / 2;
    if (contrastRatio(compositeVeil(meanRgb, veilRgb, mid), labelRgb) >= target) high = mid;
    else low = mid;
  }
  return high;
}

/** One veil's alpha range for a picture: thin immersive end, thick readable end. */
function veilRangeClient(meanRgb, mode, plan) {
  var readableTarget = plan[0];
  var immersiveTarget = plan[1];
  var immersiveFloor = plan[2];
  var readableFloor = plan[3];
  var ceiling = plan[4];
  var scrimGain = plan[5];
  var clampAlpha = function (value, floor) {
    return Math.min(ceiling, Math.max(floor, value));
  };
  var gain = scrimGain === undefined ? 0 : typeof scrimGain === "object" ? scrimGain[mode] || 0 : scrimGain;
  var veilRgb = SOLVER.VEIL[mode];
  var labelRgb = SOLVER.LABEL[mode];
  var atImmersive =
    gain > 0
      ? immersiveFloor +
        (clampAlpha(solveVeilClient(meanRgb, veilRgb, labelRgb, immersiveTarget, ceiling), immersiveFloor) -
          immersiveFloor) *
          gain
      : Math.min(ceiling, immersiveFloor);
  var atReadable = clampAlpha(solveVeilClient(meanRgb, veilRgb, labelRgb, readableTarget, ceiling), readableFloor);
  return { rgb: veilRgb, min: Math.min(atImmersive, atReadable), max: Math.max(atImmersive, atReadable) };
```

</details>

**依据 3 · 源码核查**：[lib/client.js:5448-5455](https://github.com/Theflowyears/dsh-arknights-theme/blob/608f9f60c9b534468ea755a1b23214f02e58b633/lib/client.js#L5448-L5455)

强度限制

```text
    var solvedImmersive = solveVeilClient(meanRgb, SOLVER.VEIL[mode], SOLVER.LABEL[mode], g.immersiveTarget, g.ceiling);
    var solvedReadable = solveVeilClient(meanRgb, SOLVER.VEIL[mode], SOLVER.LABEL[mode], g.readableTarget, g.ceiling);
    var min = Math.min(g.ceiling, Math.max(atImmersive, solvedImmersive));
    out[mode] = {
      rgb: SOLVER.VEIL[mode],
      min: min,
      max: Math.min(g.ceiling, Math.max(atReadable, solvedReadable, min)),
    };
```

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 本地选图后原件去了哪里，移除时如何验收？

**研究主题**：效果与总成本、采用判断、贡献与相对优势、新假设与验证、缺陷与关键质疑

#### 完整回答

前端把图片字节和主动填写的名称提交给宿主。服务按内容摘要生成文件名，写入用户目录并更新清单。移除时先改清单，再尝试删文件，文件删除错误会被忽略。因此远端宿主需先确认存储归属，不能凭列表消失推断文件已删除。相比普通主题，多了存储、清理和素材使用条件。可在导入前展示目标宿主，删除后区分移出清单和文件清理结果，比较用户误判次数。

#### 证据与依据

**依据 1 · 源码核查**：[lib/client.js:6012-6023](https://github.com/Theflowyears/dsh-arknights-theme/blob/608f9f60c9b534468ea755a1b23214f02e58b633/lib/client.js#L6012-L6023)

导入和名称来源

<details>
<summary>查看原文（12行）</summary>

```text
async function importWallpaper(file, label) {
  if (userLoadPromise !== null) await userLoadPromise;
  var solved = await solveImportedImage(file);
  var record = solved.record;
  /* Only a name the reader typed travels to the server. A file's own name is theirs — it can carry a
     real name, a camera roll number, or anything else — and storing it in a temp directory that other
     plugins' routes could read would be a quiet leak for the sake of a caption. */
  var suppliedLabel = typeof label === "string" ? label.trim().slice(0, 48) : "";
  if (suppliedLabel.length > 0) record.title = suppliedLabel;
  var stored = await uploadImported(record, solved.buffer, suppliedLabel);
  var localId = record.id;
  var persisted = attachStoredUrls(record, stored);
```

</details>

**依据 2 · 源码核查**：[lib/client.js:5851-5862](https://github.com/Theflowyears/dsh-arknights-theme/blob/608f9f60c9b534468ea755a1b23214f02e58b633/lib/client.js#L5851-L5862)

图片请求正文

<details>
<summary>查看原文（12行）</summary>

```text
  if (typeof fetch !== "function") return null;
  var query =
    "?type=" + encodeURIComponent(record.type || "image/png") +
    "&name=" + encodeURIComponent(label || "");
  try {
    var response = await fetch(ROUTE + "/upload" + query, {
      method: "POST",
      headers: { "content-type": record.type || "application/octet-stream" },
      body: new Blob([buffer], { type: record.type || "application/octet-stream" }),
    });
    if (!response.ok) {
      console.warn("amiya-wallpaper: import storage refused (" + response.status + ")");
```

</details>

**依据 3 · 源码核查**：[lib/index.js:343-357](https://github.com/Theflowyears/dsh-arknights-theme/blob/608f9f60c9b534468ea755a1b23214f02e58b633/lib/index.js#L343-L357)

宿主写文件

<details>
<summary>查看原文（15行）</summary>

```text
async function storeUserWallpaper(bytes, extension, label, res) {
  const id = hashBytes(bytes).slice(0, 32)
  const fileName = 'user-' + id + extension
  await mkdir(USER_DIR, { recursive: true })

  const manifest = await readUserManifest()
  const already = manifest.wallpapers.some((entry) => entry.file === fileName)
  if (!already) {
    await writeFile(path.join(USER_DIR, fileName), bytes)
    /* A label is stored only when the caller supplies one. Otherwise the row stays nameless and the
       browser half numbers it ("导入 01"), because a file name taken off someone's disk —
       `IMG_2047.jpg`, or worse — is not something to print in their interface forever. */
    const supplied = sanitizeLabel(label ?? '')
    manifest.wallpapers.push({
      id,
```

</details>

**依据 4 · 源码核查**：[lib/index.js:289-305](https://github.com/Theflowyears/dsh-arknights-theme/blob/608f9f60c9b534468ea755a1b23214f02e58b633/lib/index.js#L289-L305)

删除顺序

<details>
<summary>查看原文（17行）</summary>

```text
    const manifest = await readUserManifest()
    const kept = []
    const removed = []
    for (const entry of manifest.wallpapers) {
      if (entry.id === wanted && USER_FILE_PATTERN.test(String(entry.file))) removed.push(entry.file)
      else kept.push(entry)
    }
    if (removed.length === 0) {
      send(res, 404, 'text/plain; charset=utf-8', 'no such import')
      return
    }
    manifest.wallpapers = kept
    await writeUserManifest(manifest)
    for (const file of removed) {
      await rm(path.join(USER_DIR, file), { force: true }).catch(() => {})
    }
    send(res, 200, 'application/json; charset=utf-8', JSON.stringify({ ok: true, removed: removed.length }))
```

</details>

**依据 5 · 作者声明**：[README.md:86-86](https://github.com/Theflowyears/dsh-arknights-theme/blob/608f9f60c9b534468ea755a1b23214f02e58b633/README.md#L86-L86)

作者限定素材使用范围

```text
**每张插画仍归绘制它的画师本人所有**；图标与签名同理。素材随包分发，**仅供个人在本地为自己的界面
```

#### 缺口

- 未实测磁盘和误判率
  **影响**：清理结果须另查
  **进一步探讨**：用无敏感样图比对清单和实际文件

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)
