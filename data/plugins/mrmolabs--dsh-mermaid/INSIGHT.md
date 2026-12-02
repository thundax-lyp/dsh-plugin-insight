# DSH Mermaid 图表

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

源码版本：[c49dbf1](https://github.com/MrmoLabs/dsh-mermaid/tree/c49dbf132ecb1de85b21ccad81ae2025b478787a)

<!-- BEGIN META -->
[![GitHub ★ 23](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=23&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/MrmoLabs/dsh-mermaid) [![npm 30d 10,240](https://img.shields.io/static/v1?label=npm+30d&message=10%2C240&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-mermaid) [![最新发布 2026-11-21](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-21&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-mermaid)
<!-- END META -->

> **功能**：在 DSH Web 加载 Mermaid 运行时和预览资源。

> **亮点**：在 DSH Web 加载 Mermaid 运行时和预览资源。 [Q01](#research-q01)

> **主要限制**：重复挂载可影响可见图表。[Q02](#research-q02)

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
  - [Q01 · 给图表阅读提供哪些接线？](#detail-section-11)
  - [Q02 · 配置路由和重复挂载如何失败？](#detail-section-12)
  - [Q03 · 怎样观察图表实用性并退出？](#detail-section-13)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：在 DSH 审阅结构图或流程图的维护者

复制 Mermaid 到外部预览器。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| Mermaid | 在 Web 展示图 | 需要对应宿主 Web |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| 支持的 DSH Web | 必需 | 加载固定接线 | 回原工作流 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 准备 | 隔离输入与宿主配置 | 对照目标与结果 |
| 退出 | 撤试用配置 | 核回原流程 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 试用 | 支持的 DSH Web | 宿主、操作及恢复复核 | 未实测 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 增量 | 在 DSH Web 加载 Mermaid 运行时和预览资源。 | 实际收益未测 |

> **思考**：重复挂载可影响可见图表。[Q02](#research-q02)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：在 DSH Web 加载 Mermaid 运行时和预览资源。 [Q01](#research-q01)

配置会从固定值或当前设置读取。同一 server 已有插件时抛重复实例错误；配置读只接收 GET/HEAD，序列化失败返回 500。效果清理会撤销路由并释放已登记标记。

<a id="detail-section-5"></a>

### 1.4 主要限制

重复挂载可影响可见图表。[Q02](#research-q02)

<a id="detail-section-6"></a>

### 1.5 使用建议

在 DSH 查看 Mermaid 的维护者可用一张流程图观察。相比复制到独立查看器，运行时与样式一起在当前 Web 加载。若图表有错或撤回后影响原内容，就回外部预览。 [Q03](#research-q03)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定版本源码核查。现场运行、耗时、服务和成本未验证。

- 已检查：作者 README、包清单、源码路径 package.json、cordis.patch.yml、src/index.js、src/fence-registration.js、src/client.js 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：仅研究固定组件与已引证的直接依赖。
- 下一步：先用普通流程图核渲染、美观和键盘可达。撤下临时 Profile 的挂载，确认源码 Markdown 仍可查，并回原外部预览。比同一长图的人时和内存。

**分析版本**

- **仓库**：[MrmoLabs/dsh-mermaid](https://github.com/MrmoLabs/dsh-mermaid)
- **版本号**：0.5.2（[固定提交 c49dbf1](https://github.com/MrmoLabs/dsh-mermaid/tree/c49dbf132ecb1de85b21ccad81ae2025b478787a)）
- **版本日期**：2026-11-21（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

观察启停前后同一组图与渲染耗时。[Q03](#research-q03)

先用普通流程图核渲染、美观和键盘可达。撤下临时 Profile 的挂载，确认源码 Markdown 仍可查，并回原外部预览。比同一长图的人时和内存。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .mjs | source | 10 | 2979 | 2824 | 47 | — |
| .md | source | 5 | 851 | — | — | 12061 |
| .js | source | 27 | 4289 | 3935 | 93 | — |
| .js | test | 22 | 2609 | 2433 | 12 | — |

</details>

**活跃度**

Issue 活跃度数据暂未获取（查询日期：2026-12-02），可前往 [GitHub Issues](https://github.com/MrmoLabs/dsh-mermaid/issues) 查看。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：在 DSH Web 加载 Mermaid 运行时和预览资源。

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 给图表阅读提供哪些接线？

**研究主题**：场景与需求、贡献与相对优势、功能与机制

#### 完整回答

Web 客户端向宿主 Markdown 代码围栏注册 Mermaid 卡片，显式 Mermaid 标签命中对应组件，无标签时只在识别为 Mermaid 文本才挂卡片。组件把原 code 与 streaming 状态交给卡片更新，浏览器随后调用 Mermaid 渲染并检查 SVG。同步卡片错误显示重试，同时保留代码子视图；异步运行时或超时有独立错误状态。源码确认接线，具体浏览器效果仍待验证。

#### 证据与依据

**依据 1 · 源码核查**：[src/index.js:92-98](https://github.com/MrmoLabs/dsh-mermaid/blob/c49dbf132ecb1de85b21ccad81ae2025b478787a/src/index.js#L92-L98)

注册图表资源

```text
  ctx.effect(() => ctx.webServer.register({ kind: 'prefix', path: RUNTIME_PREFIX, handler: serveRuntime }), 'dsh-mermaid: runtime assets route');
  ctx.effect(() => ctx.webServer.register({
    kind: 'exact', path: RUNTIME_PATH,
    handler: (req, res) => serveAsset(req, res, () => `export * from '${runtimeUrl()}';export {default} from '${runtimeUrl()}';`, 'text/javascript', 'no-cache'),
  }), 'dsh-mermaid: runtime entry route');
  ctx.effect(() => registerAsset(ctx.webServer, SETTINGS_PATH, settingsFile), 'dsh-mermaid: settings runtime route');
  ctx.effect(() => registerAsset(ctx.webServer, STYLE_PATH, styleFile, 'text/css'), 'dsh-mermaid: card styles route');
```

**依据 2 · 源码核查**：[src/fence-registration.js:16-46](https://github.com/MrmoLabs/dsh-mermaid/blob/c49dbf132ecb1de85b21ccad81ae2025b478787a/src/fence-registration.js#L16-L46)

宿主代码输入、原代码子视图与同步失败重试。

<details>
<summary>查看原文（31行）</summary>

```text
    function MermaidFence({ code, streaming, children }) {
      const seat = React.useRef(null);
      const retryButton = React.useRef(null);
      const failedAttempt = React.useRef(null);
      const [failed, setFailed] = React.useState(false);
      const [attempt, setAttempt] = React.useState(0);
      React.useLayoutEffect(() => {
        const element = seat.current;
        return () => updateCard(element, null);
      }, []);
      React.useLayoutEffect(() => {
        if (failedAttempt.current === attempt) return;
        try {
          updateCard(seat.current, code, streaming);
          setFailed(false);
          if (attempt && document.activeElement === retryButton.current) {
            seat.current.querySelector('.dsh-mmd-view-control')?.focus({ preventScroll: true });
          }
        } catch {
          updateCard(seat.current, null);
          failedAttempt.current = attempt;
          setFailed(true);
        }
      }, [code, streaming, attempt]);
      return React.createElement('div', { className: 'dsh-mmd-native-fence' },
        React.createElement('div', { className: 'dsh-mmd-native-seat', ref: seat }),
        React.createElement('div', { className: 'dsh-mmd-native-source' }, children),
        failed && React.createElement('button', {
          type: 'button', className: 'dsh-mmd-btn dsh-mmd-retry', ref: retryButton,
          onClick: () => setAttempt((value) => value + 1),
        }, translate('retryRender')));
```

</details>

**依据 3 · 源码核查**：[src/fence-registration.js:49-59](https://github.com/MrmoLabs/dsh-mermaid/blob/c49dbf132ecb1de85b21ccad81ae2025b478787a/src/fence-registration.js#L49-L59)

Markdown 围栏注册及无标签判断。

<details>
<summary>查看原文（11行）</summary>

```text
    child.effect(() => child.slots.inject(FENCE_SLOT, () => {
      const disposers = [];
      try {
        // The host also dispatches unlabelled fences through the same outlet.
        // The specific layers below replace this wildcard for explicit Mermaid.
        disposers.push(child.slots.register({ name: FENCE_SLOT, id: 'dsh-mermaid/fence' },
          (props) => !props.lang && isMermaidSource(props.code)
            ? React.createElement(MermaidFence, props) : props.children));
        for (const key of FENCE_LANGUAGES) {
          disposers.push(child.slots.register({ name: FENCE_SLOT, key, id: 'dsh-mermaid/fence' }, MermaidFence));
        }
```

</details>

**依据 4 · 源码核查**：[src/client.js:986-1005](https://github.com/MrmoLabs/dsh-mermaid/blob/c49dbf132ecb1de85b21ccad81ae2025b478787a/src/client.js#L986-L1005)

实际运行时渲染和 SVG 校验。

<details>
<summary>查看原文（20行）</summary>

```text
    const style = effectiveStyle(snapshot.style, isDark());
    capturedKey = styleKey(style);
    entry.targetStyleKey = capturedKey;
    entry.failureStage = 'initialize';
    initializeMermaid(runtime, style);
    entry.failureStage = 'render';
    const id = `dsh-mmd-${++uid}`;
    controller = entry.renderController = new AbortController();
    const { svg, bindFunctions, diagramType: renderedType, background } = await withDeadline(
      runtime.render(id, source, controller.signal, streaming), RUNTIME_RENDER_TIMEOUT_MS, renderTimeout, controller.signal,
    );
    if (!canDisplay()) return;
    entry.failureStage = 'svg';
    const markup = document.createElement('template');
    markup.innerHTML = svg;
    const svgElement = markup.content.querySelector('svg');
    if (!svgElement) {
      setEntryError(entry, 'missingSvg', {});
      return;
    }
```

</details>

**依据 5 · 源码核查**：[src/client.js:1062-1083](https://github.com/MrmoLabs/dsh-mermaid/blob/c49dbf132ecb1de85b21ccad81ae2025b478787a/src/client.js#L1062-L1083)

渲染超时和运行时载入失败处理。

<details>
<summary>查看原文（22行）</summary>

```text
    setEntryRendered(entry);
    if (fullscreenViewer?.isOpenFor(entry)) fullscreenViewer.update(entry, false);
  } catch (error) {
    if (controller?.signal.aborted || error === renderTimeout) {
      // A cancelled render can leave Mermaid's internal queue occupied.
      // Use an independent module graph for the next card.
      controller.abort(error);
      if (runtime === mermaidRuntime) retireRuntime();
      if (error === renderTimeout && isCurrent()) {
        entry.failureStage = 'render-timeout';
        setEntryError(entry, 'runtimeRenderTimeout', {});
      }
      return;
    }
    if (!isCurrent()) return;
    const sourceError = runtime?.isSourceError?.(error);
    if (!sourceError && entry.failureStage === 'render' && isModuleLoadError(error) && runtime === mermaidRuntime) {
      // A failed chunk import is cached by URL. Retry from a fresh module graph.
      entry.failedRuntime = runtime;
      entry.failureStage = 'load-fetch';
      setEntryError(entry, 'runtimeFetchFailed', {});
      return;
```

</details>

#### 缺口

- 浏览器实际渲染未测
  **影响**：外部预览仍可能必要
  **进一步探讨**：比较有效图、错误图和长图

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 配置路由和重复挂载如何失败？

**研究主题**：功能与机制、工程质量与复用、依赖、兼容与流程、缺陷与关键质疑

#### 完整回答

配置会从固定值或当前设置读取。同一 server 已有插件时抛重复实例错误；配置读只接收 GET/HEAD，序列化失败返回 500。效果清理会撤销路由并释放已登记标记。

#### 证据与依据

**依据 1 · 源码核查**：[src/index.js:54-90](https://github.com/MrmoLabs/dsh-mermaid/blob/c49dbf132ecb1de85b21ccad81ae2025b478787a/src/index.js#L54-L90)

配置、重复挂载和清理

<details>
<summary>查看原文（37行）</summary>

```text
function apply(ctx, config) {
  const initial = isVolatile(config) ? null : normalizeRenderConfig(config);
  const readProtocol = initial ? () => initial : () => normalizeRenderConfig(config.get());
  if (typeof ctx.inject === 'function') {
    ctx.inject(['settings'], (child) => {
      if (typeof child.settings.configure === 'function') {
        child.effect(() => child.settings.configure({ auto: false }, ctx.fiber), 'dsh-mermaid: settings presentation');
      }
    });
  }
  ctx.effect(() => {
    const server = ctx.webServer;
    if (activeServers.has(server)) throw new Error('dsh-mermaid: duplicate instance');
    activeServers.add(server);
    let unregister;
    try {
      unregister = server.register({
        kind: 'exact', path: CONFIG_PATH,
        handler(req, res) {
          const headers = { 'content-type': 'application/json; charset=utf-8', 'cache-control': 'no-store' };
          if (req.method !== 'GET' && req.method !== 'HEAD') {
            res.writeHead(405, { ...headers, allow: 'GET, HEAD' });
            res.end();
            return;
          }
          try {
            const body = JSON.stringify(readProtocol());
            res.writeHead(200, headers);
            res.end(req.method === 'HEAD' ? undefined : body);
          } catch {
            res.writeHead(500, headers);
            res.end();
          }
        },
      });
    } catch (error) { activeServers.delete(server); throw error; }
    return () => { try { unregister?.(); } finally { activeServers.delete(server); } };
```

</details>

#### 缺口

- 插件共存和热重载未运行
  **影响**：重复挂载可影响可见图表
  **进一步探讨**：对照一次装入、撤回和两次装入失败

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 怎样观察图表实用性并退出？

**研究主题**：采用判断、效果与总成本、新假设与验证

#### 完整回答

先用普通流程图核渲染、美观和键盘可达。撤下临时 Profile 的挂载，确认源码 Markdown 仍可查，并回原外部预览。比同一长图的人时和内存。

#### 证据与依据

**依据 1 · 源码核查**：[src/index.js:89-98](https://github.com/MrmoLabs/dsh-mermaid/blob/c49dbf132ecb1de85b21ccad81ae2025b478787a/src/index.js#L89-L98)

卸载与资源路由

<details>
<summary>查看原文（10行）</summary>

```text
    } catch (error) { activeServers.delete(server); throw error; }
    return () => { try { unregister?.(); } finally { activeServers.delete(server); } };
  }, 'dsh-mermaid: config route');
  ctx.effect(() => ctx.webServer.register({ kind: 'prefix', path: RUNTIME_PREFIX, handler: serveRuntime }), 'dsh-mermaid: runtime assets route');
  ctx.effect(() => ctx.webServer.register({
    kind: 'exact', path: RUNTIME_PATH,
    handler: (req, res) => serveAsset(req, res, () => `export * from '${runtimeUrl()}';export {default} from '${runtimeUrl()}';`, 'text/javascript', 'no-cache'),
  }), 'dsh-mermaid: runtime entry route');
  ctx.effect(() => registerAsset(ctx.webServer, SETTINGS_PATH, settingsFile), 'dsh-mermaid: settings runtime route');
  ctx.effect(() => registerAsset(ctx.webServer, STYLE_PATH, styleFile, 'text/css'), 'dsh-mermaid: card styles route');
```

</details>

#### 缺口

- 浏览器性能和回退未测
  **影响**：图较大时渲染可能盖过便利
  **进一步探讨**：观察启停前后同一组图与渲染耗时

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)
