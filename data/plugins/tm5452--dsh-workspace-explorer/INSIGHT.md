# DSH 工作区资源管理器

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)

源码版本：[832fe41](https://github.com/tm5452/dsh-workspace-explorer/tree/832fe41d5b74eddea8fe8f20108c41b3eedbeee4)

<!-- BEGIN META -->
[![GitHub ★ 55](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=55&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/tm5452/dsh-workspace-explorer) [![npm 30d 6,997](https://img.shields.io/static/v1?label=npm+30d&message=6%2C997&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-workspace-explorer) [![最新发布 2026-12-02](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-02&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-workspace-explorer)
<!-- END META -->

> **功能**：在 DSH 桌面侧栏浏览工作区和本机磁盘，预览常见文档与媒体。

> **亮点**：[Q01](#research-q01) 与 [Q02](#research-q02) 能在会话旁读取文件并保留预览身份。

> **主要限制**：[Q03](#research-q03) 的本地权限和主动引用需分开，[Q02](#research-q02) 不能用队列代替事务。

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
  - [Q01 · 怎样从会话侧栏浏览和预览本机文件？](#detail-section-11)
  - [Q02 · 大文件预览和变更如何反馈？](#detail-section-12)
  - [Q03 · 本地预览、磁盘访问和发送到会话有何边界？](#detail-section-13)
  - [Q04 · 怎样证明比外部文件管理更省力？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：在 DSH 对话期间需查文档或本地媒体。

系统文件管理和独立阅读器，返回 DSH 时手工定位原文。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

**能力**

#### 可用能力

| 能力 | 用途 | 边界 |
| --- | --- | --- |
| 文件浏览 | 桌面侧栏查看本机文件 | 取决于实际权限 |
| 本地预览 | 读取并按类型呈现 | 发送后取决于会话设置 |

**流程与依赖**

#### 启动与依赖

| 依赖 | 用途 | 缺失时 |
| --- | --- | --- |
| DSH 桌面宿主 | 文件能力与 Web 客户端 | 磁盘路由不加载 |
| 文件读取权限 | 预览本地内容 | 不能查看对应路径 |

#### 启动步骤

| 步骤 | 动作 | 验收 |
| --- | --- | --- |
| 装配 | 打开隔离工作区 | 侧栏与磁盘模式可区分 |
| 预览 | 比对三类样本 | 正确位置和内容 |
| 退出 | 关闭侧栏并核文件 | 恢复系统阅读路径 |

**效果与成本**

#### 成本

| 阶段 | 资源 | 人工与未知 |
| --- | --- | --- |
| 首次 | 独立宿主与测试数据 | 配置和依赖待验证 |
| 持续 | 模型、服务或本地资源 | 人工验收及异常处理未测 |
| 退出 | 保留原始资料和记录 | 回到原流程前核查结果 |

#### 效果

| 结果 | 证据 | 未知 |
| --- | --- | --- |
| 文件浏览 | 桌面侧栏查看本机文件 | 取决于实际权限 |
| 本地预览 | 读取并按类型呈现 | 发送后取决于会话设置 |

> **思考**：[Q03](#research-q03) 的本地权限和主动引用需分开，[Q02](#research-q02) 不能用队列代替事务。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01) 与 [Q02](#research-q02) 能在会话旁读取文件并保留预览身份。

[Q02](#research-q02) 以票据、文件版本与范围流控制预览。

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q03](#research-q03) 的本地权限和主动引用需分开，[Q02](#research-q02) 不能用队列代替事务。

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q04](#research-q04) 先以隔离的小型任务核对行为和退出条件。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

已核查根装配、范围流和本地预览入口，未运行。

- 已检查：作者 README、包清单、源码路径 cordis.patch.yml、package.json、lib/index.js、src/client/main.js、README.md、src/host/files.js 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：未安装、运行桌面、打开、发送或修改真实文件。
- 下一步：在各目标系统用非敏感样本复核支持格式、取消、变化及用户主动发送。

**分析版本**

- **仓库**：[tm5452/dsh-workspace-explorer](https://github.com/tm5452/dsh-workspace-explorer)
- **版本号**：1.3.5（[固定提交 832fe41](https://github.com/tm5452/dsh-workspace-explorer/tree/832fe41d5b74eddea8fe8f20108c41b3eedbeee4)）
- **版本日期**：2026-12-09（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q04](#research-q04) 用路径、工作区、版本和引用范围提示测试误选。

在各目标系统用非敏感样本复核支持格式、取消、变化及用户主动发送。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .js | source | 83 | 41720 | 38346 | 999 | — |
| .md | source | 4 | 722 | — | — | 18076 |
| .mjs | source | 3 | 373 | 282 | 53 | — |
| .mjs | test | 15 | 1447 | 1352 | 8 | — |

</details>

**活跃度**

[![Issue 未关闭 8](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=8&color=737b86&logo=github)](https://github.com/tm5452/dsh-workspace-explorer/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 8](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=8&color=737b86&logo=github)](https://github.com/tm5452/dsh-workspace-explorer/issues?q=is%3Aissue+created%3A2026-11-10T03%3A23%3A35.372Z..2026-12-10T03%3A23%3A35.372Z) [![近30天关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/tm5452/dsh-workspace-explorer/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-10T03%3A23%3A35.372Z..2026-12-10T03%3A23%3A35.372Z)



统计日期：2026-12-10。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：核查桌面根装配、范围、文件预览及采用。

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 怎样从会话侧栏浏览和预览本机文件？

**研究主题**：场景与需求、功能与机制、贡献与相对优势

#### 完整回答

适合在 DSH 对话旁反复查原资料的人。根包挂载后，只有桌面宿主的真实入口才注册磁盘路由和向前端宣布桌面能力，客户端另外挂设置和侧栏。相对离开对话切换系统文件管理器，能在同一宿主预览、切换侧栏或独立窗口并准备引用。所见文件仍取决于工作区或本机磁盘模式。

#### 证据与依据

**依据 1 · 源码核查**：[lib/index.js:4-15](https://github.com/tm5452/dsh-workspace-explorer/blob/832fe41d5b74eddea8fe8f20108c41b3eedbeee4/lib/index.js#L4-L15)

桌面宿主校验及能力公告。

<details>
<summary>查看原文（12行）</summary>

```text
export function apply(ctx) {
  if (!isDesktopHost()) {
    ctx.logger?.debug?.('workspace-explorer: not a desktop host, local disk routes are not registered');
    return;
  }
  ctx.inject(['connection'], (scope) => {
    registerDesktopFiles(scope);
    scope.effect(() => scope.on('webserver/index-inject', (table) => {
      table.push({ kind: 'global', name: desktopFilesCapability, value: true });
    }));
  });
}
```

</details>

**依据 2 · 源码核查**：[src/client/main.js:2154-2170](https://github.com/tm5452/dsh-workspace-explorer/blob/832fe41d5b74eddea8fe8f20108c41b3eedbeee4/src/client/main.js#L2154-L2170)

真正注册侧栏。

<details>
<summary>查看原文（17行）</summary>

```text
    // installFileOpener(), which patches the host's openResource whatever kind is in front.
    scope.effect(() => scope.sidebarRightTabs.register({
      id: PREVIEW_KIND, kind: PREVIEW_KIND, priority: 'extension', multiple: true, title: () => '文件预览',
    }));
    scope.effect(() => scope.sidebarRightTabs.register({
      id: PREVIEW_WINDOW_KIND, kind: PREVIEW_WINDOW_KIND, priority: 'extension', title: () => '文件预览',
    }));
    scope.effect(() => {
      // The tab strip and the guide row both read 电脑文件资源管理器.
      const label = () => '电脑文件资源管理器';
      const dispose = scope.sidebarRightTabs.register({
        id, kind: OWN_KIND, priority: 'extension', multiple: true, title: label,
        guide: [{
          // Guide entries sort by this number alone (registry `guide()` sorts `left.order - right.order`),
          // so a large negative value puts ours first whether or not a sibling sidebar plugin
          // contributes cards of its own.
          id: 'workspace', commandId: 'workspace.files', order: -1000000,
```

</details>

**依据 3 · 源码核查**：[README.md:19-45](https://github.com/tm5452/dsh-workspace-explorer/blob/832fe41d5b74eddea8fe8f20108c41b3eedbeee4/README.md#L19-L45)

作者的工作区入口和预览使用。

<details>
<summary>查看原文（27行）</summary>

```text
### 侧栏入口

从右侧栏的「+」打开「电脑文件资源管理器」。点卡片主体进入当前会话的工作区，点右侧电脑图标浏览本机磁盘或宗卷。

<img src="docs/screenshots/1.3.0-sidebar-entry.png" alt="DeepSeek Harness 右侧栏中的电脑文件资源管理器入口" width="370">

### 资源浏览

在文件浏览页用多标签、路径栏、收藏夹和搜索找文件，支持列表与大图标视图。单击图片即可在下方预览，文件列表仍可继续操作。

![文件浏览页的图片缩略图和下方预览窗格](docs/screenshots/1.3.0-file-browser.png)

### 侧列快捷键

将要反复查看的文件加入侧列，点图标即可恢复预览。图中的 Word 文档在右侧栏打开，其他文件仍可通过侧列快捷键访问。

![右侧栏的 Word 预览和侧列文件快捷键](docs/screenshots/1.3.0-preview-shortcuts.png)

### 分屏操作

把文件列表和独立预览放到相邻窗格。在一栏找资料、切换目录，另一栏继续阅读。

![分屏并排显示文件列表和 Word 文档预览](docs/screenshots/1.3.0-split-view.png)

### 独立窗口

在 DSH 浮窗中预览视频、图片或文档，右侧栏保留资源浏览。小窗可移动、最小化、最大化，也可以重新停靠。
```

</details>

#### 缺口

- 未运行桌面窗口
  **影响**：预览和文件切换未实证
  **进一步探讨**：以空文档、图片和一个工作区对照。

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 大文件预览和变更如何反馈？

**研究主题**：功能与机制、工程质量与复用

#### 完整回答

宿主为不同预览准备短期票据，以 GET/HEAD 接收后检查时效、范围以及文件版本。读取使用可取消的范围流，无效范围返回失败，打开后的文件版本不匹配会要求重预览。Office 渲染所需入口和引擎由本机注册。写操作经 Promise 链排队，该序列不能证明多文件事务或机器崩溃后的恢复。

#### 证据与依据

**依据 1 · 源码核查**：[src/host/files.js:680-707](https://github.com/tm5452/dsh-workspace-explorer/blob/832fe41d5b74eddea8fe8f20108c41b3eedbeee4/src/host/files.js#L680-L707)

版本和范围流处理。

<details>
<summary>查看原文（28行）</summary>

```text
    if (!info.isFile()) throw new BrowseError('只能读取普通文件');
    const file = await open(target, 'r');
    let streaming = false;
    try {
      const opened = await file.stat();
      const { size } = opened;
      if (version && fileVersion(opened) !== version) throw new BrowseError('文件已改变，请重新预览', 409);
      if (!preview && type.startsWith('image/') && size > 64 * 1024 * 1024) {
        throw new BrowseError('图片超过缩略图读取上限', 413);
      }
      const headers = {
        'accept-ranges': 'bytes', 'cache-control': 'no-store', 'content-type': type,
        'x-content-type-options': 'nosniff', 'cross-origin-resource-policy': 'same-origin',
      };
      const range = request.headers.get('range');
      const span = range === null ? { start: 0, end: size - 1 } : byteRange(range, size);
      if (!span) {
        return new Response(null, { status: 416, headers: { ...headers, 'content-range': 'bytes */' + size } });
      }
      const { start, end } = span;
      headers['content-length'] = String(end - start + 1);
      if (range !== null) headers['content-range'] = 'bytes ' + start + '-' + end + '/' + size;
      const status = range === null ? 200 : 206;
      if (size === 0 || request.method === 'HEAD') return new Response(null, { status, headers });
      request.signal.throwIfAborted();
      const stream = file.createReadStream({ start, end, signal: request.signal });
      const response = new Response(Readable.toWeb(stream), { status, headers });
      streaming = true;
```

</details>

**依据 2 · 源码核查**：[src/host/files.js:771-795](https://github.com/tm5452/dsh-workspace-explorer/blob/832fe41d5b74eddea8fe8f20108c41b3eedbeee4/src/host/files.js#L771-L795)

本机 Office 渲染资源。

<details>
<summary>查看原文（25行）</summary>

```text
  ['viewer', ['viewer.html', 'text/html; charset=utf-8']],
  ['client', ['viewer.js', 'text/javascript; charset=utf-8']],
  ['engine', ['office-engine.embed.js', 'text/javascript; charset=utf-8']],
]);

function registerOfficeAssets(ctx) {
  ctx.connection.fetch.register({
    path: officeAssetsPath,
    methods: ['GET'],
    requestBody: 'buffered',
    async fetch(request) {
      if (crossSiteRequest(request)) return new Response(null, { status: 403 });
      const asset = officeAssets.get(new URL(request.url).searchParams.get('file'));
      if (!asset) return new Response(null, { status: 404 });
      const [file, type] = asset;
      const headers = {
        'content-type': type,
        'cache-control': file === 'office-engine.embed.js' ? 'private, max-age=3600' : 'no-store',
        'x-content-type-options': 'nosniff',
        'referrer-policy': 'no-referrer',
        'cross-origin-resource-policy': 'same-origin',
      };
      if (file === 'viewer.html') {
        headers['content-security-policy'] = "default-src 'none'; script-src 'self'; worker-src blob:; " +
          "connect-src 'self'; style-src 'unsafe-inline'; img-src data: blob:; media-src blob:; font-src data: blob:; " +
```

</details>

**依据 3 · 源码核查**：[src/host/files.js:808-857](https://github.com/tm5452/dsh-workspace-explorer/blob/832fe41d5b74eddea8fe8f20108c41b3eedbeee4/src/host/files.js#L808-L857)

票据与写操作序列。

<details>
<summary>查看原文（50行）</summary>

```text
export function registerDesktopFiles(ctx) {
  const disks = createDiskAccess();
  registerPdfAssets(ctx);
  registerOfficeAssets(ctx);
  let writes = Promise.resolve();
  if (disks.clearStaged && typeof ctx.effect === 'function') {
    ctx.effect(() => () => { void writes.then(disks.clearStaged); });
  }
  function write(action) {
    const result = writes.then(action);
    writes = result.catch(() => {});
    return result;
  }
  const tickets = new Map();
  const playbackTickets = new Map();
  const previewTickets = new Map();
  const playbackLifetime = previewTicketLifetime;

  function registerPreview(ticket) {
    const now = Date.now();
    for (const [key, value] of previewTickets) if (value.expires <= now) previewTickets.delete(key);
    if (previewTickets.size >= 64) previewTickets.delete(previewTickets.keys().next().value);
    const key = randomUUID();
    previewTickets.set(key, { ...ticket, expires: now + playbackLifetime });
    return { ticket: key, url: thumbnailEndpoint + '?ticket=' + key, size: ticket.size };
  }

  ctx.connection.fetch.register({
    path: thumbnailEndpoint,
    methods: ['GET', 'HEAD'],
    requestBody: 'buffered',
    async fetch(request) {
      // Owner admission and Desktop's origin normalization still apply. Media
      // elements use a short-lived ticket because they cannot set our POST header.
      const token = new URL(request.url).searchParams.get('ticket');
      const playback = playbackTickets.get(token);
      const preview = previewTickets.get(token);
      const ticket = preview ?? playback ?? tickets.get(token);
      const now = Date.now();
      if (crossSiteRequest(request) || !ticket || ticket.expires <= now) {
        return json({ error: '缩略图链接已失效' }, 403);
      }
      try {
        const workspace = ticket.workspace && await disks.scope(ticket.workspace, request.signal);
        const response = await disks.thumbnail(ticket.path, ticket.type, request, workspace, {
          version: ticket.version, preview: Boolean(preview),
        });
        if (preview && response.ok) preview.expires = Date.now() + playbackLifetime;
        if (playback && response.ok && playbackTickets.get(token) === ticket) {
          ticket.expires = Date.now() + playbackLifetime;
```

</details>

#### 缺口

- 未涉及大 PDF 与版本更换
  **影响**：流资源表现和显示正确性未知
  **进一步探讨**：用一次预览变更及取消对照实际结果。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 本地预览、磁盘访问和发送到会话有何边界？

**研究主题**：依赖、兼容与流程、缺陷与关键质疑

#### 完整回答

支持范围取决于桌面宿主和系统文件权限。工作区分支解析实际路径后要求范围仍成立，机器磁盘入口有更大的本机访问意图，不能按工作区模式推断整个插件是工作区隔离。Office 与 PDF 本地读取由作者声明和本机入口支持；用户主动附加文件或引用时由会话处理，保密与预览应分别验收。Linux 部分宗卷的回收行为还依赖系统。

#### 证据与依据

**依据 1 · 源码核查**：[src/host/files.js:247-261](https://github.com/tm5452/dsh-workspace-explorer/blob/832fe41d5b74eddea8fe8f20108c41b3eedbeee4/src/host/files.js#L247-L261)

工作区实际路径复核。

<details>
<summary>查看原文（15行）</summary>

```text
      }
      return current;
    }
    const target = await walk(absolute);
    if (!workspace) return target;
    const native = normalizeLocalPath(await realpath(target));
    requireNativeWithin(native, workspace.nativeRoot);
    return native;
  }

  async function scope(input, signal) {
    const root = normalizeLocalPath(input);
    const nativeRoot = normalizeLocalPath(await realpath(await resolve(root, signal)));
    return { root: windows && root.length > 3 ? root.replace(/\\+$/, '') : root, nativeRoot };
  }
```

</details>

**依据 2 · 源码核查**：[src/host/files.js:867-894](https://github.com/tm5452/dsh-workspace-explorer/blob/832fe41d5b74eddea8fe8f20108c41b3eedbeee4/src/host/files.js#L867-L894)

宿主来源条件和工作区可选。

<details>
<summary>查看原文（28行）</summary>

```text
  ctx.connection.fetch.register({
    path: endpoint,
    methods: ['POST'],
    requestBody: 'buffered',
    async fetch(request) {
      // Connection admission has already verified the credential and its owner principal.
      // What remains is telling a same-local-origin caller from a foreign page.
      if (crossSiteRequest(request) || request.headers.get('x-dsh-workspace-explorer') !== '1') {
        return json({ error: '本机磁盘接口仅供 Harness 桌面端使用' }, 403);
      }
      if (!request.headers.get('content-type')?.startsWith('application/json')) {
        return json({ error: '无效的请求类型' }, 415);
      }
      try {
        const body = await request.text();
        if (body.length > 65536) throw new BrowseError('路径过长', 413);
        const { operation, path: input, name, query, workspace: root, cursor, line } = JSON.parse(body) ?? {};
        const signal = request.signal;
        if (operation === 'release-preview') {
          previewTickets.delete(input);
          return json({ ok: true });
        }
        if (operation === 'search') return json(await disks.search(await disks.scope(input, signal), query, signal));
        // Thumbnail tickets recheck the workspace when the file is streamed.
        const usesTicket = operation === 'thumbnail' || operation === 'playback';
        const workspace = root === undefined || usesTicket ? undefined : await disks.scope(root, signal);
        if (operation === 'list') return json(await disks.list(input, signal, workspace));
        if (operation === 'locate') return json(await disks.locate(input, signal, workspace));
```

</details>

**依据 3 · 源码核查**：[README.md:49-63](https://github.com/tm5452/dsh-workspace-explorer/blob/832fe41d5b74eddea8fe8f20108c41b3eedbeee4/README.md#L49-L63)

文件范围、引用和平台条件。

<details>
<summary>查看原文（15行）</summary>

```text
## 本地预览与依赖

**PDF 和 Office 预览在本机读取、解析和渲染。** 安装包内含 PDF.js、Office 预览引擎及其运行资源。打开文件时，DSH 的本机服务按需读取文件，桌面端在本机渲染。预览无需联网、CDN 或云端文档转换，无需另装 PDF 阅读器、Microsoft Office、LibreOffice 或 npm 依赖。

| 类型 | 支持范围 |
| --- | --- |
| 文档 | PDF、DOC / DOCX、XLS / XLSX、PPT / PPTX。PDF 按需读取并绘制可见页，Office 在后台 Worker 中解析文件，支持文档缩放和工作表切换。 |
| 图像和媒体 | 常见图片、音频和视频。图片支持缩放与平移，视频适配预览区域，音频可缩为音乐胶囊。 |
| 文本和其他格式 | 文本、代码，Markdown（可渲染预览并切回源码），以及部分压缩包、3D 模型等扩展格式。 |

预览本身只在本地处理。你主动把文件作为附件发送，或把选中的原文发送给会话时，内容由 DSH 按会话设置处理。文本、Markdown、Word、PowerPoint 和 Excel 支持在预览中选取内容并引用到会话。

## 安装与平台

需要能加载本插件的 **DeepSeek Harness 桌面宿主**。Windows、macOS 和兼容的 Linux 桌面宿主使用同一份安装包。磁盘和目录访问遵循运行 DSH 的账户权限。原生文件操作使用各系统的文件服务，Linux 上部分宗卷的回收站操作需要系统提供 `gio`。
```

</details>

#### 缺口

- 未验证远端宿主或各平台文件权限
  **影响**：不能推断全平台一致或附件从未传出
  **进一步探讨**：选择自有非敏感样本分别核预览、引用和退出。

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 怎样证明比外部文件管理更省力？

**研究主题**：采用判断、效果与总成本、新假设与验证

#### 完整回答

用几种小型非敏感文件对照在系统里查阅与插件预览，记录从列表到正确页、切换呈现位置、重新预览及关闭的耗时。假设是并列展示当前文件路径、工作区、预览版本和引用范围能减少误选。若预览与原文不一致、保存位置混淆或人工耗时未降，回到系统浏览器和明确附件路径。

#### 证据与依据

**依据 1 · 源码核查**：[README.md:7-15](https://github.com/tm5452/dsh-workspace-explorer/blob/832fe41d5b74eddea8fe8f20108c41b3eedbeee4/README.md#L7-L15)

预览偏好和状态。

```text
欢迎在「设置 → 电脑文件资源管理器 → 文件打开预设」选择自己习惯的浏览方式：浏览后细看、会话旁阅读、窗口阅读或全屏阅读。「浏览后细看」支持单击列表文件快速预览、双击交给本机默认程序；选好预设后也可以单独调整。

## 文件预览方式

- **单击快速预览。** 文件浏览页下方可以随时开关预览窗格。双击使用你在「设置 → 电脑文件资源管理器」中选定的打开方式。
- **Markdown 直接排版阅读。** Markdown 文件默认渲染标题、列表、任务清单、引文、表格、代码块和本地图片，预览底部可在「预览」和「源码」之间切换。原始 HTML 按文本显示，远程图片不会联网加载。
- **按需切换预览位置。** 同一个文件可在下方预览窗、右侧栏、小窗和最大化预览之间切换。右侧栏和小窗使用一致的窗口控件，也支持返回文件浏览页的预览窗。
- **把常看的文件留在侧列。** 侧列快捷键能重新打开预览，悬停可查看文件名和所在窗口状态。收起预览后，右侧栏回到原来的浏览或工具界面。
- **阅读和播放接着进行。** PDF 在切换显示位置后保留阅读位置。音视频共用同一个播放器，移出下方预览窗时保留播放进度和暂停状态，音频胶囊可继续播放。
```

**依据 2 · 源码核查**：[src/host/files.js:826-857](https://github.com/tm5452/dsh-workspace-explorer/blob/832fe41d5b74eddea8fe8f20108c41b3eedbeee4/src/host/files.js#L826-L857)

预览票据可过期并刷新。

<details>
<summary>查看原文（32行）</summary>

```text
  function registerPreview(ticket) {
    const now = Date.now();
    for (const [key, value] of previewTickets) if (value.expires <= now) previewTickets.delete(key);
    if (previewTickets.size >= 64) previewTickets.delete(previewTickets.keys().next().value);
    const key = randomUUID();
    previewTickets.set(key, { ...ticket, expires: now + playbackLifetime });
    return { ticket: key, url: thumbnailEndpoint + '?ticket=' + key, size: ticket.size };
  }

  ctx.connection.fetch.register({
    path: thumbnailEndpoint,
    methods: ['GET', 'HEAD'],
    requestBody: 'buffered',
    async fetch(request) {
      // Owner admission and Desktop's origin normalization still apply. Media
      // elements use a short-lived ticket because they cannot set our POST header.
      const token = new URL(request.url).searchParams.get('ticket');
      const playback = playbackTickets.get(token);
      const preview = previewTickets.get(token);
      const ticket = preview ?? playback ?? tickets.get(token);
      const now = Date.now();
      if (crossSiteRequest(request) || !ticket || ticket.expires <= now) {
        return json({ error: '缩略图链接已失效' }, 403);
      }
      try {
        const workspace = ticket.workspace && await disks.scope(ticket.workspace, request.signal);
        const response = await disks.thumbnail(ticket.path, ticket.type, request, workspace, {
          version: ticket.version, preview: Boolean(preview),
        });
        if (preview && response.ok) preview.expires = Date.now() + playbackLifetime;
        if (playback && response.ok && playbackTickets.get(token) === ticket) {
          ticket.expires = Date.now() + playbackLifetime;
```

</details>

#### 缺口

- 无真实多平台或大文件数据
  **影响**：收益和解析忠实度未知
  **进一步探讨**：用同样文档和步骤对照。

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)
