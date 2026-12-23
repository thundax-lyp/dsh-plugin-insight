# DSH Chrome Use

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

源码版本：[ac948a7](https://github.com/tao1020/dsh-chrome-use/tree/ac948a7c2128540909698695ebac557cce02559c)

<!-- BEGIN META -->
[![GitHub ★ 36](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=36&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/tao1020/dsh-chrome-use) [![npm 30d 9,808](https://img.shields.io/static/v1?label=npm+30d&message=9%2C808&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-chrome-use) [![最新发布 2026-12-21](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-21&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-chrome-use)
<!-- END META -->

> **功能**：在 DSH 中操作 Chrome 标签页，支持页面截图和本地保存。

> **亮点**：在会话内请求浏览器截图，按需将本地文件交给附件服务。 [Q01](#research-q01) [Q02](#research-q02)

> **主要限制**：模型拿不到图片时磁盘可能已有副本，取消后也要等标签清理。 [Q02](#research-q02) [Q03](#research-q03)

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
  - [Q01 · 页面截图经过哪些环节？](#detail-section-11)
  - [Q02 · 模型没有图片意味着没有文件吗？](#detail-section-12)
  - [Q03 · 取消是否立即释放页面？](#detail-section-13)
  - [Q04 · 何时值得替代手工截图？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：网页回归人员需要从特定标签取得可核查的截图。

手工截图再上传可直接挑选画面，但需反复切换窗口。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 模型工具 | 请求网页截图及查看连接状态 | 需要扩展连接方可捕获 |
| 界面 | 提供设置及标签来源 | 取决于客户端服务 |
| Skill | 提供使用说明 | 需要技能服务 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| 相容 DSH、Node 及工具服务 | 必需 | 启动桥并登记工具 | 检查宿主版本 |
| Chrome 与配套扩展 | 截图必需 | 取得图像 | 未连接时停止 |
| 附件服务和读图路由 | 内联需要 | 交付图像 | 改查本地副本 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 选择 | 开发者核对测试标签 | 确认无敏感内容 |
| 捕获 | 检查本地图像及路径 | 内联失败先查磁盘 |
| 收尾 | 核对标签状态并清理副本 | 取消时等待清理结果 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次 | 浏览器与扩展资源 | 建立连接 | 部署耗时未测 |
| 持续 | 图像存储和读图费用未知 | 核实画面 | 按合格截图记录 |
| 异常 | 重复捕获占盘 | 等待解锁并清理 | 人工耗时未测 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 截图 | 能请求并校验格式 | 页面是否拍对 |
| 内联 | 可将图像交附件服务 | 模型是否正确识别 |

> **思考**：模型拿不到图片时磁盘可能已有副本，取消后也要等标签清理。 [Q02](#research-q02) [Q03](#research-q03)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：在会话内请求浏览器截图，按需将本地文件交给附件服务。 [Q01](#research-q01) [Q02](#research-q02)

中断后保留标签锁可防止请求相撞，依赖扩展端完成清理。

<a id="detail-section-5"></a>

### 1.4 主要限制

模型拿不到图片时磁盘可能已有副本，取消后也要等标签清理。 [Q02](#research-q02) [Q03](#research-q03)

<a id="detail-section-6"></a>

### 1.5 使用建议

仅用公开测试页先验证本地截图，再核对内联结果，最后清理测试副本。 [Q04](#research-q04)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

源码区分浏览器捕获、文件保存与内联交付。分栏提示的收益未知。

- 已检查：作者 README、包清单、源码路径 package.json、cordis.patch.yml、src/client.js、src/index.js、src/tool-catalog.js、src/bridge.js、extension/controller.js 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：只检查标签控制中的截图路径，未联调 Chrome、附件服务或其他页面写操作。
- 下一步：比较附件失败时的重拍次数、核对时间和遗留文件数。

**分析版本**

- **仓库**：[tao1020/dsh-chrome-use](https://github.com/tao1020/dsh-chrome-use)
- **版本号**：0.30.1（[固定提交 ac948a7](https://github.com/tao1020/dsh-chrome-use/tree/ac948a7c2128540909698695ebac557cce02559c)）
- **版本日期**：2026-12-21（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

将保存结果与内联结果分栏，可能减少重复截图。 [Q04](#research-q04)

比较附件失败时的重拍次数、核对时间和遗留文件数。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 13 | 1969 | — | — | 43110 |
| .js | source | 53 | 11285 | 9827 | 942 | — |
| .mjs | source | 19 | 2508 | 2192 | 242 | — |
| .js | test | 37 | 9562 | 8830 | 310 | — |

</details>

**活跃度**

[![Issue 未关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/tao1020/dsh-chrome-use/issues?q=is%3Aissue+is%3Aopen)

暂未获取：近30天新建、近30天关闭。

统计日期：2026-12-23。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：从 DSH 取 Chrome 截图，怎样区分网页捕获、本地文件和模型可见？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 页面截图经过哪些环节？

**研究主题**：场景与需求、功能与机制、依赖、兼容与流程

#### 完整回答

复查网页布局的开发者可从 DSH 发起截图。入口启动本机桥，安装设置，并把截图列为分层模式的核心工具。技能服务是可选项。实际执行先校验动作，再由桥检查连接与标签占用，发送命令。扩展调用 Chrome 的截图接口，整页截图先读取布局。宽超过 8000 或高超过 20000 时会报错，这一步在宽度缩放之前，调小输出宽度无法绕开整页尺寸限制。

#### 证据与依据

**依据 1 · 源码核查**：[package.json:23-32](https://github.com/tao1020/dsh-chrome-use/blob/ac948a7c2128540909698695ebac557cce02559c/package.json#L23-L32)

版本与补丁

<details>
<summary>查看原文（10行）</summary>

```text
  "engines": {
    "node": ">=22"
  },
  "dsh": {
    "engines": {
      "dsh": ">=0.2.1-rc.2"
    },
    "bundle": {
      "patch": "./cordis.patch.yml"
    },
```

</details>

**依据 2 · 源码核查**：[cordis.patch.yml:1-3](https://github.com/tao1020/dsh-chrome-use/blob/ac948a7c2128540909698695ebac557cce02559c/cordis.patch.yml#L1-L3)

挂载插件

```text
- insert:
    - id: dsh-chrome-use
      name: dsh-chrome-use
```

**依据 3 · 源码核查**：[src/client.js:1166-1189](https://github.com/tao1020/dsh-chrome-use/blob/ac948a7c2128540909698695ebac557cce02559c/src/client.js#L1166-L1189)

设置与标签来源

<details>
<summary>查看原文（24行）</summary>

```text
module.exports.apply = function(ctx) {
  ctx.effect(() => ctx.locale.register(SETTINGS_LOCALE_NS, { zh: TEXTS_ZH, en: TEXTS_EN }), 'dsh-chrome-use: dictionaries');
  const t = ctx.locale.bind(SETTINGS_LOCALE_NS);
  ctx.effect(async () => await ctx.remote.$mount(remote));
  ctx.inject(['remote.chromeUseStatus'], (scope) => {
    const read = () => scope.remote.chromeUseStatus.read();
    const pair = () => scope.remote.chromeUseStatus.pair();
    scope.slots.inject('settings.section', () => scope.slots.register({ name: 'settings.section', id: 'dsh-chrome-use', order: 30, locale: SETTINGS_LOCALE_NS, label: () => 'dsh-chrome-use', inject: () => ({ read, pair }) }, StatusPage));
  });
  // The @ source is optional on purpose: a Harness without the input-trigger
  // service must still get the settings page, so this is a dynamic inject
  // rather than a module-level dependency.
  ctx.inject(['remote.chromeUseStatus', 'inputTriggers'], (scope) => {
    // Cordis exposes services as properties, and some client builds only answer
    // through ctx.get(); accept either so the menu is not silently empty.
    const triggers = scope.inputTriggers ?? (typeof scope.get === 'function' ? scope.get('inputTriggers') : undefined);
    if (!triggers || typeof triggers.registerSource !== 'function') return;
    ctx.effect(() => {
      try {
        return triggers.registerSource(createMentionSource(scope, t));
      } catch (error) {
        // A duplicate group name (another plugin already claims it) must not
        // take the settings page down with it.
        console.warn('dsh-chrome-use: @ tab source was not registered', error);
```

</details>

**依据 4 · 源码核查**：[src/index.js:165-190](https://github.com/tao1020/dsh-chrome-use/blob/ac948a7c2128540909698695ebac557cce02559c/src/index.js#L165-L190)

启动和动作校验

<details>
<summary>查看原文（26行）</summary>

```text
export async function apply(ctx) {
  const stateDir = join(homedir(), '.dsh', 'dsh-chrome-use');
  // An explicit port is strict. Without one, the bridge remembers the last
  // successful auto port and falls back through loopback candidates.
  const bridge = new Bridge(bridgeOptions(process.env, stateDir));
  const keepAwake = createKeepAwake();
  const allowed = parseAllowedActions(process.env.DSH_CHROME_USE_ALLOWED_ACTIONS);
  // Register startup itself with Cordis so shutdown also waits for a pending start.
  await ctx.effect(async () => {
    await bridge.start();
    return () => { keepAwake.stop(); bridge.stop(); };
  }, 'dsh-chrome-use');
  registerSettings(ctx, bridge);
  // Register the bundled usage guide as a runtime skill. Compositions without
  // the skill service still get the tools, so this stays optional.
  ctx.inject(['skills'], (scope) => registerChromeUseSkill(scope));
  const definitions = TOOLS.map(definition => ({
      ...definition,
      parameters: harnessParameters(definition.parameters),
      output: {
        schema: { type: 'object', additionalProperties: true },
        render: (_args, value) => renderOutput(definition.name, value),
      },
      execute: wrapExecute(async (raw, exec) => {
        const args = validateArgs(definition.name, raw, allowed);
        exec.signal.throwIfAborted();
```

</details>

**依据 5 · 源码核查**：[src/index.js:222-224](https://github.com/tao1020/dsh-chrome-use/blob/ac948a7c2128540909698695ebac557cce02559c/src/index.js#L222-L224)

转发调用

```text
        const result = await bridge.call(definition.name.slice(7), args, exec.agent?.id, exec.signal);
        if (definition.name === 'chrome_doctor') {
          return { ...result, host: hostDoctor({ stateDir, pluginVersion, status: bridge.status(), allowed }) };
```

**依据 6 · 源码核查**：[src/index.js:271-272](https://github.com/tao1020/dsh-chrome-use/blob/ac948a7c2128540909698695ebac557cce02559c/src/index.js#L271-L272)

登记工具

```text
  registerCatalog(ctx.tools, definitions, process.env.DSH_CHROME_USE_TOOL_MODE,
    action => !allowed || ALWAYS_ALLOWED.has(action) || allowed.has(action));
```

**依据 7 · 源码核查**：[src/tool-catalog.js:3-16](https://github.com/tao1020/dsh-chrome-use/blob/ac948a7c2128540909698695ebac557cce02559c/src/tool-catalog.js#L3-L16)

核心列表

<details>
<summary>查看原文（14行）</summary>

```text
const CORE = new Set(['tabs', 'claim', 'release', 'open', 'close', 'navigate', 'snapshot', 'find', 'content',
  'click', 'fill', 'key', 'wait', 'assert', 'screenshot', 'handoff', 'status', 'doctor']);

export function registerCatalog(tools, definitions, mode, permitted) {
  if (mode !== 'tiered' || typeof tools.include !== 'function') {
    for (const definition of definitions) tools.register(definition);
    return;
  }
  const loaded = new WeakMap();
  const deferred = new Map();
  for (const definition of definitions) {
    const action = definition.name.slice(7);
    if (!permitted(action)) continue;
    if (CORE.has(action)) tools.register(definition);
```

</details>

**依据 8 · 源码核查**：[src/bridge.js:502-509](https://github.com/tao1020/dsh-chrome-use/blob/ac948a7c2128540909698695ebac557cce02559c/src/bridge.js#L502-L509)

连接与忙碌判断

```text
      signal.throwIfAborted();
      if (tabId !== undefined && this.busyTabs.has(tabId)) throw new Error('TAB_BUSY: another command is already running on this tab; wait for it or use another tab');
      if (this.closed) throw new Error('BRIDGE_STOPPED');
      if (this.peer !== peer || !peer.authenticated || peer.readyState !== WebSocket.OPEN) throw new Error('BROWSER_NOT_CONNECTED: the extension disconnected; nothing was changed');
      // A queued claim may resume after another legacy command started.
      if (!parallel && this.pending.size) throw new Error('BROWSER_BUSY: another command is running; wait for its result');
      if (this.pending.size >= MAX_PENDING) throw new Error('BROWSER_BUSY: connection command limit reached; nothing was sent');
      if (!peer.features?.includes(VERIFIED_FILL) && (action === 'fill' || action === 'fill_many' ||
```

**依据 9 · 源码核查**：[src/bridge.js:573-581](https://github.com/tao1020/dsh-chrome-use/blob/ac948a7c2128540909698695ebac557cce02559c/src/bridge.js#L573-L581)

发送命令

```text
        timer = setTimeout(() => uncertain('BROWSER_TIMEOUT'), deadlineMs);
        abort = () => uncertain('CANCELED');
        signal.addEventListener('abort', abort, { once: true });
        if (action === 'snapshot' && args.baselineId !== undefined && !peer.features?.includes(AX_DELTA)) {
          args = { ...args };
          delete args.baselineId;
        }
        peer.send(JSON.stringify({ type: 'command', id, action, args, deadline: Date.now() + deadlineMs }));
      });
```

**依据 10 · 源码核查**：[extension/controller.js:2775-2797](https://github.com/tao1020/dsh-chrome-use/blob/ac948a7c2128540909698695ebac557cce02559c/extension/controller.js#L2775-L2797)

整页尺寸和截图

<details>
<summary>查看原文（23行）</summary>

```text
    if (action === 'screenshot') {
      if (args.fullPage && (args.ref || args.selector)) throw new Error('SCREENSHOT_TARGET: fullPage cannot be combined with ref or selector');
      if (args.ref && args.selector) throw new Error('SCREENSHOT_TARGET: give only one of ref or selector');
      if (args.preview) return capturePreview(this, args, signal);
      const format = args.format ?? 'png';
      const shot = { format, ...(format === 'jpeg' ? { quality: Math.round(args.quality ?? 75) } : {}) };
      // Downscaling keeps inline screenshots small: clip.scale is the only knob
      // that resizes without a second decode, and it preserves the aspect ratio.
      const scaleFor = width => args.maxWidth && width > args.maxWidth ? args.maxWidth / width : 1;
      const capture = async (clip, beyondViewport) => {
        const image = await cdp('Page.captureScreenshot', { ...shot, captureBeyondViewport: beyondViewport, ...(clip ? { clip } : {}) });
        const scale = clip ? clip.scale : 1;
        return { tabId, ...image, format, ...(scale < 1 ? { scale } : {}) };
      };
      if (args.fullPage) {
        const metrics = await cdp('Page.getLayoutMetrics');
        const size = metrics.cssContentSize ?? metrics.contentSize;
        const width = Math.ceil(size?.width ?? 0), height = Math.ceil(size?.height ?? 0);
        if (!width || !height) throw new Error('SCREENSHOT_EMPTY: the page has no layout size');
        if (width > 8000 || height > 20000) throw new Error(`SCREENSHOT_TOO_LARGE: ${width}x${height}`);
        return capture({ x: 0, y: 0, width, height, scale: scaleFor(width) }, true);
      }
      if (args.ref || args.selector) {
```

</details>

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 模型没有图片意味着没有文件吗？

**研究主题**：功能与机制、工程质量与复用、缺陷与关键质疑

#### 完整回答

模型看不到截图时，本地仍可能留下文件。宿主检查编码长度、可逆解码和图像签名，再写入用户目录下的 screenshots 子目录。非内联请求只返回本地保存信息。内联时在落盘之后再查附件服务并检查图像路由，两者缺失或报错时都可能已有截图。即使返回附件也要核对是否截中正确页面，不能只凭文件头判断内容。

#### 证据与依据

**依据 1 · 源码核查**：[src/index.js:165-169](https://github.com/tao1020/dsh-chrome-use/blob/ac948a7c2128540909698695ebac557cce02559c/src/index.js#L165-L169)

状态目录

```text
export async function apply(ctx) {
  const stateDir = join(homedir(), '.dsh', 'dsh-chrome-use');
  // An explicit port is strict. Without one, the bridge remembers the last
  // successful auto port and falls back through loopback candidates.
  const bridge = new Bridge(bridgeOptions(process.env, stateDir));
```

**依据 2 · 源码核查**：[src/index.js:244-268](https://github.com/tao1020/dsh-chrome-use/blob/ac948a7c2128540909698695ebac557cce02559c/src/index.js#L244-L268)

先落盘再请求附件

<details>
<summary>查看原文（25行）</summary>

```text
        const data = result.data;
        const format = result.format === 'jpeg' ? 'jpeg' : 'png';
        if (typeof data !== 'string' || !/^[A-Za-z0-9+/]*={0,2}$/.test(data)) throw new Error('INVALID_SCREENSHOT');
        if (data.length > 7 * 1024 * 1024) throw new Error('SCREENSHOT_TOO_LARGE: the encoded image exceeds the bridge limit; capture a smaller element or viewport');
        const bytes = Buffer.from(data, 'base64');
        const signature = format === 'jpeg' ? [0xff, 0xd8, 0xff] : [137,80,78,71,13,10,26,10];
        if (bytes.toString('base64') !== data || !bytes.subarray(0, signature.length).equals(Buffer.from(signature))) throw new Error('INVALID_SCREENSHOT');
        const preview = args.preview ? previewInfo(bytes, result, args.maxWidth) : {};
        exec.signal.throwIfAborted();
        const directory = join(stateDir, 'screenshots');
        await mkdir(directory, { recursive: true, mode: 0o700 });
        const extension = format === 'jpeg' ? 'jpg' : 'png';
        const mimeType = `image/${format}`;
        const path = join(directory, `${randomUUID()}.${extension}`);
        await writeFile(path, bytes, { mode: 0o600, flag: 'wx' });
        const kind = args.fullPage ? 'full page' : args.ref || args.selector ? 'element' : 'viewport';
        const saved = { path, mimeType, bytes: bytes.length, kind, ...preview, note: `${kind} screenshot saved locally. Files remain until you remove them.` };
        if (!args.inline) return saved;
        let attachments;
        try { attachments = ctx.get?.('attachments'); } catch { attachments = undefined; }
        if (typeof attachments?.saveImages !== 'function') throw new Error(`SCREENSHOT_INLINE_UNAVAILABLE: this Harness exposes no attachment service; the screenshot is at ${path}. Call again without inline=true to get the path.`);
        try { await assertImageRoute(ctx, exec); }
        catch (error) { throw new Error(`${error.message}; the screenshot is at ${path}`); }
        const [image] = await attachments.saveImages([{ data: bytes, mediaType: mimeType, name: `screenshot.${extension}` }]);
        return { ...saved, width: image.width, height: image.height, image, note: `${kind} screenshot returned to the model and saved locally. Files remain until you remove them.` };
```

</details>

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 取消是否立即释放页面？

**研究主题**：功能与机制、缺陷与关键质疑、依赖、兼容与流程

#### 完整回答

发送前发现标签忙碌会拒绝。发送后取消则不同，扩展支持并行处理时，桥请求取消并等待清理，仍锁定标签。八秒内清理未结束会终止连接。旧扩展无法逐项停止时直接关闭连接。若结果先到，则可能保留成功状态。重试前应重新检查标签和已有文件，尤其不能把取消回执视为页面未变化。

#### 证据与依据

**依据 1 · 源码核查**：[src/bridge.js:490-509](https://github.com/tao1020/dsh-chrome-use/blob/ac948a7c2128540909698695ebac557cce02559c/src/bridge.js#L490-L509)

预占和检查

<details>
<summary>查看原文（20行）</summary>

```text
    let abort;
    try {
      if (action === 'claim' && tabId !== undefined && this.claims.get(tabId) !== owner) {
        if (!this.claims.has(tabId) && !this.busyTabs.has(tabId)) {
          // Reserve before sending so a second chat queues instead of racing the extension.
          this.claims.set(tabId, owner);
          reserved = true;
        } else {
          await this.waitForClaim(tabId, owner, signal);
          reserved = true;
        }
      }
      signal.throwIfAborted();
      if (tabId !== undefined && this.busyTabs.has(tabId)) throw new Error('TAB_BUSY: another command is already running on this tab; wait for it or use another tab');
      if (this.closed) throw new Error('BRIDGE_STOPPED');
      if (this.peer !== peer || !peer.authenticated || peer.readyState !== WebSocket.OPEN) throw new Error('BROWSER_NOT_CONNECTED: the extension disconnected; nothing was changed');
      // A queued claim may resume after another legacy command started.
      if (!parallel && this.pending.size) throw new Error('BROWSER_BUSY: another command is running; wait for its result');
      if (this.pending.size >= MAX_PENDING) throw new Error('BROWSER_BUSY: connection command limit reached; nothing was sent');
      if (!peer.features?.includes(VERIFIED_FILL) && (action === 'fill' || action === 'fill_many' ||
```

</details>

**依据 2 · 源码核查**：[src/bridge.js:546-585](https://github.com/tao1020/dsh-chrome-use/blob/ac948a7c2128540909698695ebac557cce02559c/src/bridge.js#L546-L585)

任务中断与结果竞态

<details>
<summary>查看原文（40行）</summary>

```text
      const result = await new Promise((resolve, reject) => {
        const task = { resolve, reject, tabId, action, observeMetrics, interrupted: false, cleanupTimer: undefined };
        this.pending.set(id, task);
        if (tabId !== undefined) this.busyTabs.set(tabId, id);
        const uncertain = (code) => {
          if (!this.pending.has(id) || task.interrupted) return; // The result won the race; keep it.
          task.interrupted = true;
          if (!parallel) {
            // An older extension cannot stop one command; disconnecting is the only safe option.
            this.claims.clear();
            this.rejectAllWaiters(new Error('BROWSER_DISCONNECTED: the connection was closed; nothing was changed'));
            if (peer.readyState === WebSocket.OPEN) peer.close(1011, 'Command interrupted');
            reject(new Error(`${code}: the connection was closed; inspect the page before retrying.`));
            return;
          }
          // Keep the tab locked until the final result acknowledges extension cleanup.
          // If cleanup never finishes, fail closed instead of handing out an unsafe tab.
          task.cleanupTimer = setTimeout(() => {
            this.lastError = 'BROWSER_CLEANUP_TIMEOUT: closing connection because canceled work did not settle';
            peer.terminate();
          }, 8000);
          if (peer.readyState === WebSocket.OPEN) {
            try { peer.send(JSON.stringify({ type: 'cancel', id })); }
            catch { peer.terminate(); }
          }
          reject(new Error(`${code}: cancellation requested for this command; its tab stays locked until cleanup finishes. The operation may already have happened; inspect before retrying.`));
        };
        timer = setTimeout(() => uncertain('BROWSER_TIMEOUT'), deadlineMs);
        abort = () => uncertain('CANCELED');
        signal.addEventListener('abort', abort, { once: true });
        if (action === 'snapshot' && args.baselineId !== undefined && !peer.features?.includes(AX_DELTA)) {
          args = { ...args };
          delete args.baselineId;
        }
        peer.send(JSON.stringify({ type: 'command', id, action, args, deadline: Date.now() + deadlineMs }));
      });
      // A received result wins a simultaneous cancellation; preserve ownership
      // of successful opens instead of losing their newly attached tab.
      if (action === 'claim' || action === 'open') {
        const tab = action === 'open' ? result.tabId : args.tabId;
```

</details>

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 何时值得替代手工截图？

**研究主题**：贡献与相对优势、效果与总成本、采用判断、新假设与验证

#### 完整回答

常做页面回归的团队可在无敏感内容的独立页面比较手工截图上传与工具截图。用指定页面、指定区域、可读且已确认留存位置的一张图作单位，记录扩展准备、模型读图费用、人工复核与删除时间。偶尔只取一张图时手工方式更简单。试将本地路径和附件状态分列，对照仅见失败的界面，若重复截图次数不降或清理时间增加，保留人工查看目录的流程。

#### 证据与依据

**依据 1 · 源码核查**：[src/index.js:253-268](https://github.com/tao1020/dsh-chrome-use/blob/ac948a7c2128540909698695ebac557cce02559c/src/index.js#L253-L268)

文件路径与附件结果

<details>
<summary>查看原文（16行）</summary>

```text
        const directory = join(stateDir, 'screenshots');
        await mkdir(directory, { recursive: true, mode: 0o700 });
        const extension = format === 'jpeg' ? 'jpg' : 'png';
        const mimeType = `image/${format}`;
        const path = join(directory, `${randomUUID()}.${extension}`);
        await writeFile(path, bytes, { mode: 0o600, flag: 'wx' });
        const kind = args.fullPage ? 'full page' : args.ref || args.selector ? 'element' : 'viewport';
        const saved = { path, mimeType, bytes: bytes.length, kind, ...preview, note: `${kind} screenshot saved locally. Files remain until you remove them.` };
        if (!args.inline) return saved;
        let attachments;
        try { attachments = ctx.get?.('attachments'); } catch { attachments = undefined; }
        if (typeof attachments?.saveImages !== 'function') throw new Error(`SCREENSHOT_INLINE_UNAVAILABLE: this Harness exposes no attachment service; the screenshot is at ${path}. Call again without inline=true to get the path.`);
        try { await assertImageRoute(ctx, exec); }
        catch (error) { throw new Error(`${error.message}; the screenshot is at ${path}`); }
        const [image] = await attachments.saveImages([{ data: bytes, mediaType: mimeType, name: `screenshot.${extension}` }]);
        return { ...saved, width: image.width, height: image.height, image, note: `${kind} screenshot returned to the model and saved locally. Files remain until you remove them.` };
```

</details>

**依据 2 · 源码核查**：[src/bridge.js:564-575](https://github.com/tao1020/dsh-chrome-use/blob/ac948a7c2128540909698695ebac557cce02559c/src/bridge.js#L564-L575)

中断仍需核对

<details>
<summary>查看原文（12行）</summary>

```text
            this.lastError = 'BROWSER_CLEANUP_TIMEOUT: closing connection because canceled work did not settle';
            peer.terminate();
          }, 8000);
          if (peer.readyState === WebSocket.OPEN) {
            try { peer.send(JSON.stringify({ type: 'cancel', id })); }
            catch { peer.terminate(); }
          }
          reject(new Error(`${code}: cancellation requested for this command; its tab stays locked until cleanup finishes. The operation may already have happened; inspect before retrying.`));
        };
        timer = setTimeout(() => uncertain('BROWSER_TIMEOUT'), deadlineMs);
        abort = () => uncertain('CANCELED');
        signal.addEventListener('abort', abort, { once: true });
```

</details>

#### 缺口

- 没有浏览器与模型联调记录。
  **影响**：无法确认读图成功率和重复截图开销。
  **进一步探讨**：用公开短页对照已启用和缺少附件服务两种配置。

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)
