# dsh-artifact

[返回分类](../../views/categories/RESEARCH-KNOWLEDGE.md) · [返回首页](../../../README.md)

源码版本：[3faae24](https://github.com/sumarilkkxx/dsh-artifact/tree/3faae245d4d938702209f21a5db4682a50547a66)

<!-- BEGIN META -->
[![GitHub ★ 21](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=21&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/sumarilkkxx/dsh-artifact) [![npm 30d 579](https://img.shields.io/static/v1?label=npm+30d&message=579&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-artifact) [![最新发布 2026-10-09](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-10-09&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-artifact)
<!-- END META -->

> **功能**：在 DSH 对话中渲染交互式 ECharts 图表、Mermaid 图和自定义 HTML 卡片，并可下载部分画布。

> **亮点**：[Q01](#research-q01) 和 [Q02](#research-q02) 显示，宿主保留图形数据供同一会话的浏览器卡片重建，把交互画布与可选图像导出放到讨论位置。

> **主要限制**：[Q03](#research-q03) 显示，宿主通过参数检查就能回报已画图，真正决定能否看到画布的是浏览器加载与解析。对关键任务要查看实际画布和导出文件。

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
  - [Q01 · 哪一步能避免手动搬运图形配置？](#detail-section-11)
  - [Q02 · 从参数到图表和下载，每一步何时实际发生？](#detail-section-12)
  - [Q03 · 工具回报和安全声明分别证明什么？](#detail-section-13)
  - [Q04 · 启用和维护会增加哪些实际负担，如何恢复？](#detail-section-14)
  - [Q05 · 如何最小试用与改善渲染结果回执？](#detail-section-15)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：经常在 DSH Web 内讨论公开数据或流程的用户，可在消息旁查看交互图并核对后导出。[Q01](#research-q01)

可由模型输出表格和图源，再用外部编辑器渲染；小数据表中直接复核原值更简单。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| ECharts 画布 | 查看结构化图表及地图 | 原生 JSON 配置，3D 路径按需加载且只提供 PNG |
| Mermaid 画布 | 查看文本定义的流程图、时序图等 | 浏览器需成功解析语法，支持 PNG 与 SVG |
| 自定义 HTML 卡片 | 显示自包含交互组件 | 独立 iframe 边界，未做跨设备运行验收 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| DSH Web profile 与 Node.js | 是 | 挂载工具、拼装结果与客户端槽位 | 检查组合和固定包声明 |
| 本地引擎资源路由 | 声明式图表必需 | 供应浏览器绘图库 | 检查资产；恢复后重载页面 |
| 浏览器图形能力 | 绘制与导出时 | 实际绘制、WebGL 或生成文件 | 退回数据表与已核对图源 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 加载 | 操作者在测试 Web profile 启用组合包 | 会话具备图表工具和对应客户端 |
| 出图 | 请求使用公开样例并保留原始数据 | 检查客户端实际画布，对照轴、数值和标签 |
| 成品 | 导出成品并独立打开 | 图例、数据和任务要求匹配；否则保留图源 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次 | 浏览器引擎资产和主机资源 | 配置 Profile 与检查资产 | 未测首次加载或费用 |
| 持续 | 模型推理与浏览器绘图资源 | 提醒模型保留数据并核图 | 图规模与设备会影响投入 |
| 失败恢复 | 页面重载需要重新获取资源或渲染 | 查出图故障、降级到外部工具 | 未测恢复工作量 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 在讨论位置看图 | 持久元数据挂入对应浏览器视图 | 复核时间实际减少多少 |
| 可带走图形文件 | 画布就绪后提供针对引擎的导出 | 导出设备上标签和视图一致性 |
| 自定义交互 | 单独 HTML 卡片带独立帧配置 | 不同 WebView 的实际边界和性能 |

> **思考**：[Q03](#research-q03) 显示，宿主通过参数检查就能回报已画图，真正决定能否看到画布的是浏览器加载与解析。对关键任务要查看实际画布和导出文件。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01) 和 [Q02](#research-q02) 显示，宿主保留图形数据供同一会话的浏览器卡片重建，把交互画布与可选图像导出放到讨论位置。

将重载、引擎实例和观察器生命周期放在卡片端；同页串行 Mermaid 初始化，避免全局主题被另一卡覆盖。

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q03](#research-q03) 显示，宿主通过参数检查就能回报已画图，真正决定能否看到画布的是浏览器加载与解析。对关键任务要查看实际画布和导出文件。

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q05](#research-q05) 先用独立 Web profile 和公开表格试做纯声明式图，核对真实画布与输出文件；发现出图错误时回退数据表或图源。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定源码支持工具结果与浏览器画布的两段接线；浏览器效果、导出一致性和隔离边界没有运行验收。

- 已检查：作者 README、包清单、源码路径 README.md、README.zh-CN.md、package.json、cordis.patch.yml、index.js、client.js 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：仅检查固定源码与本地依赖资产接线。实际模型服务和浏览器执行均未进行。
- 下一步：同一数据源分开检查正确图、错误语法、缺失资源、重开历史和下载文件，分别记录宿主回报及客户端结果。

**分析版本**

- **仓库**：[sumarilkkxx/dsh-artifact](https://github.com/sumarilkkxx/dsh-artifact)
- **版本号**：0.2.0（[固定提交 3faae24](https://github.com/sumarilkkxx/dsh-artifact/tree/3faae245d4d938702209f21a5db4682a50547a66)）
- **版本日期**：2026-08-26（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q05](#research-q05) 提出以工具结果 ID 绑定浏览器实际绘制状态，分开呈现参数接收、图形可见和导出就绪。该改进尚待受控对照。

同一数据源分开检查正确图、错误语法、缺失资源、重开历史和下载文件，分别记录宿主回报及客户端结果。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 3 | 376 | — | — | 3093 |
| .js | source | 2 | 1492 | 1254 | 158 | — |
| .mjs | source | 1 | 24 | 17 | 4 | — |

</details>

**活跃度**

[![Issue 未关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/sumarilkkxx/dsh-artifact/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=0&color=737b86&logo=github)](https://github.com/sumarilkkxx/dsh-artifact/issues?q=is%3Aissue+created%3A2026-11-04T02%3A02%3A20.740Z..2026-12-04T02%3A02%3A20.740Z)

暂未获取：近30天关闭。

统计日期：2026-12-04。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：当 DSH 用户在同一对话里核对示例数据和结构图时，什么机制让模型输出成为可检查的画布，何时成功消息或页面显示仍不足以验收？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 哪一步能避免手动搬运图形配置？

**研究主题**：场景与需求、贡献与相对优势

#### 完整回答

面向已在 DSH Web 会话中反复讨论数据或流程的分析人员，以及随后要核对图表的人。一个代表任务是给定公开数据表，用图查看变化和异常，确认图形数值、图例和单位与原表一致，再导出图形供下一环节。原本可以让模型返回可复制的 ECharts 配置或 Mermaid 源码，自己在外部工具粘贴、渲染和修改。固定补丁将插件加载到 DSH 组合，宿主生成可保存在工具结果上的图形元数据，客户端根据工具名将元数据放进相应的会话卡片，所以操作者能在同一历史位置看到图和相关讨论。
 
ECharts 和 Mermaid 已有自身图形能力；插件的增量是会话接线、加载与显示、外观和导出，而不是提供新图形语法。只需复核几行准确值时，文本表更适合作为直接核对材料；模型出图也不会自行保证单位及原始数据一致。这解释为何采用价值限于确有多轮视觉复核、且愿意同时保留原表的会话。

#### 证据与依据

**依据 1 · 源码核查**：[cordis.patch.yml:1-9](https://github.com/sumarilkkxx/dsh-artifact/blob/3faae245d4d938702209f21a5db4682a50547a66/cordis.patch.yml#L1-L9)

固定加载声明把宿主与 Web 客户端挂到相同包名。

```text
# dsh-artifact bundle for DeepSeek Harness (dsh).
# Inserted into a profile's composition when this bundle is installed
# (`dsh plugin --profile <name> add dsh-artifact`). The row resolves the
# package by name through the profile's node_modules; the node half registers
# the render_artifact tool + system-prompt guidance + the ECharts asset route,
# and the `./client` half registers the browser toolview renderer.
- insert:
    - id: dsh-artifact
      name: 'dsh-artifact'
```

**依据 2 · 源码核查**：[index.js:372-380](https://github.com/sumarilkkxx/dsh-artifact/blob/3faae245d4d938702209f21a5db4682a50547a66/index.js#L372-L380)

工具显示元数据和结果摘要分别存在。

```text
    output: {
      schema: { type: 'string', description: 'One-line human-readable render summary.' },
      render: (_args, value) => [{ type: 'text', text: String(value) }],
      presentationMeta: (args) => resolveMeta(args),
    },
    isConcurrencySafe: () => true,
    presentCall: (args) => ({ card: 'generic', title: cardTitle(args?.title) }),
    presentResult: (args) => ({ card: 'generic', title: cardTitle(args?.title) }),
    async execute(args) {
```

**依据 3 · 源码核查**：[client.js:981-992](https://github.com/sumarilkkxx/dsh-artifact/blob/3faae245d4d938702209f21a5db4682a50547a66/client.js#L981-L992)

客户端按工具名挂两个会话渲染槽。

<details>
<summary>查看原文（12行）</summary>

```text
    function apply(ctx) {
      prefetchAssets()
      ctx.slots.inject('tool.call.toolview', function () {
        return ctx.slots.register({ name: 'tool.call.toolview', key: TOOL_NAME }, ArtifactToolView)
      })
      ctx.slots.inject('tool.call.toolview', function () {
        return ctx.slots.register({ name: 'tool.call.toolview', key: HTML_TOOL_NAME }, HtmlToolView)
      })
    }

    exports.apply = apply
    exports.inject = ['slots']
```

</details>

**依据 4 · 作者声明**：[README.zh-CN.md:24-31](https://github.com/sumarilkkxx/dsh-artifact/blob/3faae245d4d938702209f21a5db4682a50547a66/README.zh-CN.md#L24-L31)

作者描述从自然语言到会话内图的目标流程。

````text
## 项目定位

`dsh-artifact` 是 DeepSeek Harness 的可视化渲染器。用户只需用自然语言描述想要的图表或图，模型理解意图、选择合适的原生引擎并生成声明式 payload，结果会直接以交互式画布出现在对话中。

它提供的是接近原生 ECharts 与 Mermaid 的绘图体验，而不是一组手绘、能力有限的图表模板。浏览器接收真实的 ECharts option 或 Mermaid 源码，并交给真实引擎渲染。

```text
用户指令  →  模型理解意图  →  ECharts option / Mermaid 源码  →  对话内交互画布
````

#### 缺口

- 缺少重复工作的独立使用与同任务数据
  **影响**：无法证明这一步减少的人工时间足以抵消配置和检查
  **进一步探讨**：按同一数据源和图型分别记录外部渲染与会话渲染的合格率、编辑、导出及核对次数

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 从参数到图表和下载，每一步何时实际发生？

**研究主题**：功能与机制、工程质量与复用

#### 完整回答

宿主输入允许传原对象或从包装中恢复 JSON。ECharts 配置与地图名单独验证可序列化、对象形态及大小；成功时把可序列化选项和引擎提示交给持久化元数据。客户端挂载后按工具元数据加载本地脚本。普通 ECharts 注册地图、创建实例并调用 setOption；使用选定的 3D 特征时再加载 ECharts-GL。Mermaid 在同页中串行执行初始化、解析和实际绘制，防止全局主题在两卡并发时串用，并用 Strict 模式对待图源。画布状态变化可重新渲染，销毁前撤销 DOM 观察器和图形实例。
 
导出在渲染就绪后才注册。普通 ECharts 用存在的实例取 PNG，SVG 则另建隐藏实例；GL 图只报 PNG。Mermaid 序列化已经画出的 SVG，导出 PNG 时转入 Canvas，某些外来标签转换为 SVG 文本。这意味着导出与视图可以有排版差异，使用者需要检查文件本身。脚本和 Canvas 报错有单独失败分支；同一混合设备上的显示与导出效果未测试。

#### 证据与依据

**依据 1 · 源码核查**：[index.js:233-268](https://github.com/sumarilkkxx/dsh-artifact/blob/3faae245d4d938702209f21a5db4682a50547a66/index.js#L233-L268)

宿主携带图形元数据并验证 ECharts 对象。

<details>
<summary>查看原文（36行）</summary>

```text
/** Resolve the render_artifact meta persisted onto the tool result (pure). */
function resolveMeta(args) {
  const a = unwrapArgs(args)
  const engine = a.engine === 'mermaid' ? 'mermaid' : 'echarts'
  let payload
  if (engine === 'mermaid') payload = typeof a.code === 'string' ? a.code : undefined
  else payload = normalizeObjectPayload(a.option)
  // Defensive: never let non-JSON values (e.g. BigInt) into the persisted meta.
  if (payload !== undefined && !isJsonSafe(payload, 0)) payload = undefined
  // Omit undefined fields: presentationMeta must be lossless JSON, and the
  // harness's lossless-JSON check rejects `undefined` values outright.
  const meta = { engine, height: typeof a.height === 'number' ? a.height : 360 }
  if (payload !== undefined) meta.payload = payload
  const maps = normalizeObjectPayload(a.maps)
  if (maps !== undefined && isJsonSafe(maps, 0)) meta.maps = maps
  if (typeof a.title === 'string') meta.title = a.title
  if (typeof a.theme === 'string') meta.theme = a.theme
  if (a.mode === 'light' || a.mode === 'dark' || a.mode === 'auto') meta.mode = a.mode
  return meta
}

/** Validate an ECharts option; returns a message on failure, else null. */
function checkEcharts(option) {
  if (option === undefined || option === null || typeof option !== 'object' || Array.isArray(option)) {
    return `${TOOL_NAME}: "option" must be a JSON object (not a string/array).`
  }
  if (!isJsonSafe(option, 0)) {
    return `${TOOL_NAME}: "option" contains non-JSON values (functions, BigInt, NaN/Infinity, or non-plain objects). Use ECharts string templates for formatters instead of functions.`
  }
  const bytes = jsonBytes(option)
  if (bytes < 0) {
    return `${TOOL_NAME}: "option" is not JSON-serializable (contains values JSON cannot carry, e.g. BigInt).`
  }
  if (bytes > OPTION_MAX_BYTES) {
    return `${TOOL_NAME}: "option" is too large (${bytes} bytes over the ${OPTION_MAX_BYTES}-byte cap).`
  }
```

</details>

**依据 2 · 源码核查**：[client.js:43-69](https://github.com/sumarilkkxx/dsh-artifact/blob/3faae245d4d938702209f21a5db4682a50547a66/client.js#L43-L69)

Mermaid 队列与前端资产加载。

<details>
<summary>查看原文（27行）</summary>

```text
    // serialized while ECharts cards remain fully concurrent.
    var mermaidRenderTail = Promise.resolve()
    function enqueueMermaidRender(task) {
      var run = mermaidRenderTail.then(task, task)
      mermaidRenderTail = run.catch(function () {})
      return run
    }
    function loadAsset(file, globalName) {
      var existing = window.__ArtifactAssets__ && window.__ArtifactAssets__[globalName]
      if (existing) return Promise.resolve(existing)
      if (pending[file]) return pending[file]
      pending[file] = new Promise(function (resolve, reject) {
        var script = document.createElement('script')
        script.src = assetUrl(file)
        script.async = true
        script.onload = function () {
          var api = window[globalName] || (window.__ArtifactAssets__ && window.__ArtifactAssets__[globalName])
          if (!api) { reject(new Error('[dsh-artifact] ' + file + ' loaded but registered no global ' + globalName)); return }
          window.__ArtifactAssets__ = window.__ArtifactAssets__ || {}
          window.__ArtifactAssets__[globalName] = api
          resolve(api)
        }
        script.onerror = function () { reject(new Error('[dsh-artifact] ' + file + ' failed to load (host asset route missing?)')) }
        document.head.appendChild(script)
      })
      return pending[file]
    }
```

</details>

**依据 3 · 源码核查**：[client.js:585-620](https://github.com/sumarilkkxx/dsh-artifact/blob/3faae245d4d938702209f21a5db4682a50547a66/client.js#L585-L620)

ECharts 实际渲染、格式限制和销毁动作。

<details>
<summary>查看原文（36行）</summary>

```text
    function exportEchartsSvg(echarts, option, theme, mode, maps, width, height, title) {
      var holder = document.createElement('div')
      holder.style.cssText = 'position:fixed;left:-10000px;top:-10000px;width:' + width + 'px;height:' + height + 'px;visibility:hidden;pointer-events:none;'
      document.body.appendChild(holder)
      var svgChart = null
      try {
        registerMaps(echarts, maps)
        svgChart = echarts.init(holder, registerEchartsTheme(echarts, theme, mode), { renderer: 'svg', width: width, height: height })
        svgChart.setOption(option)
        if (typeof svgChart.renderToSVGString !== 'function') throw new Error('SVG export is unavailable for this chart')
        return new Blob([svgChart.renderToSVGString()], { type: 'image/svg+xml;charset=utf-8' })
      } finally {
        if (svgChart) svgChart.dispose()
        document.body.removeChild(holder)
      }
    }
    function renderEcharts(el, echarts, option, theme, mode, maps, onExport) {
      if (!option || typeof option !== 'object') { el.innerHTML = errHtml('invalid echarts option'); return noop }
      var chart = null
      try {
        registerMaps(echarts, maps)
        chart = echarts.init(el, registerEchartsTheme(echarts, theme, mode))
        chart.setOption(compileGlOption(option, theme, mode))
        if (onExport) onExport(function (format) {
          var title = option.title && !Array.isArray(option.title) ? option.title.text : undefined
          if (format === 'svg') return exportEchartsSvg(echarts, option, theme, mode, maps, Math.max(1, el.clientWidth), Math.max(1, el.clientHeight), title)
          return dataUrlToBlob(chart.getDataURL({ type: 'png', pixelRatio: 2, backgroundColor: surfaceFor(mode).background }))
        }, usesEchartsGl(option) ? ['png'] : ['png', 'svg'])
      } catch (e) {
        if (chart) chart.dispose()
        el.innerHTML = errHtml('ECharts render failed: ' + (e && e.message ? e.message : e) + '. Check the ECharts option, required coordinate system/component, and map registration.')
        return noop
      }
      var ro = new ResizeObserver(function () { chart.resize() })
      ro.observe(el)
      return function () { if (onExport) onExport(null); ro.disconnect(); chart.dispose() }
```

</details>

**依据 4 · 源码核查**：[client.js:651-690](https://github.com/sumarilkkxx/dsh-artifact/blob/3faae245d4d938702209f21a5db4682a50547a66/client.js#L651-L690)

Mermaid 解析绘制、出错和导出就绪。

<details>
<summary>查看原文（40行）</summary>

```text
    function renderMermaid(el, mermaid, code, theme, mode, onExport) {
      if (typeof code !== 'string' || code.trim() === '') { el.innerHTML = errHtml('empty mermaid code'); return noop }
      var surface = surfaceFor(mode)
      var themeVariables = mermaidThemeVariables(mode)
      var normalized = normalizeMermaidSource(code)
      var repaired = repairMermaidReservedClassName(normalized)
      var id = 'dsh-mm-' + Math.random().toString(36).slice(2, 10)
      var cancelled = false
      enqueueMermaidRender(function () {
        if (cancelled) return null
        mermaid.initialize({
          startOnLoad: false, securityLevel: 'strict', theme: 'base',
          themeVariables: themeVariables,
          flowchart: { htmlLabels: false },
        })
        return Promise.resolve(mermaid.parse(repaired.code)).then(function () {
          return mermaid.render(id, repaired.code)
        })
      }).then(function (r) {
        if (cancelled) return
        if (!r) return
        el.innerHTML = r.svg
        el.style.overflow = 'auto'
        el.style.display = 'flex'
        el.style.justifyContent = 'center'
        var renderedSvg = el.querySelector('svg')
        if (renderedSvg) {
          renderedSvg.style.backgroundColor = surface.background
          renderedSvg.style.color = surface.text
        }
        if (onExport) onExport(function (format) {
          var svg = el.querySelector('svg')
          if (!svg) throw new Error('diagram is not ready')
          if (format === 'svg') return exportMermaidSvg(svg)
          return exportMermaidPng(svg, surface)
        }, ['png', 'svg'])
      }).catch(function (e) {
        if (!cancelled) el.innerHTML = errHtml(mermaidErrorMessage(e, repaired.code))
      })
      return function () { cancelled = true; if (onExport) onExport(null); el.innerHTML = '' }
```

</details>

**依据 5 · 源码核查**：[client.js:508-536](https://github.com/sumarilkkxx/dsh-artifact/blob/3faae245d4d938702209f21a5db4682a50547a66/client.js#L508-L536)

Mermaid 导出克隆将部分标签转成文本。

<details>
<summary>查看原文（29行）</summary>

```text
      // Mermaid 11 still uses foreignObject for a number of labels even with
      // htmlLabels disabled. Browsers treat such SVGs as unsafe canvas input
      // in some embedded WebViews, making toBlob fail. Convert only the export
      // clone to native SVG text so the interactive on-screen diagram remains
      // untouched while its PNG counterpart is safe to encode.
      Array.prototype.slice.call(svg.querySelectorAll('foreignObject')).forEach(function (sourceObject) {
        var index = sourceNodes.indexOf(sourceObject)
        var targetObject = cloneNodes[index]
        if (!targetObject || !targetObject.parentNode) return
        var label = sourceObject.textContent ? sourceObject.textContent.trim().replace(/\s+/g, ' ') : ''
        if (!label) { targetObject.parentNode.removeChild(targetObject); return }
        var x = parseFloat(sourceObject.getAttribute('x') || '0')
        var y = parseFloat(sourceObject.getAttribute('y') || '0')
        var objectWidth = parseFloat(sourceObject.getAttribute('width') || '0')
        var objectHeight = parseFloat(sourceObject.getAttribute('height') || '0')
        var style = window.getComputedStyle ? window.getComputedStyle(sourceObject) : null
        var labelNode = document.createElementNS('http://www.w3.org/2000/svg', 'text')
        labelNode.textContent = label
        labelNode.setAttribute('x', String(x + objectWidth / 2))
        labelNode.setAttribute('y', String(y + objectHeight / 2))
        labelNode.setAttribute('text-anchor', 'middle')
        labelNode.setAttribute('dominant-baseline', 'middle')
        if (sourceObject.getAttribute('transform')) labelNode.setAttribute('transform', sourceObject.getAttribute('transform'))
        if (style) {
          labelNode.setAttribute('fill', style.color || '#172033')
          labelNode.setAttribute('font-family', style.fontFamily || 'sans-serif')
          labelNode.setAttribute('font-size', style.fontSize || '14px')
          labelNode.setAttribute('font-weight', style.fontWeight || '400')
        }
```

</details>

**依据 6 · 源码核查**：[client.js:907-941](https://github.com/sumarilkkxx/dsh-artifact/blob/3faae245d4d938702209f21a5db4682a50547a66/client.js#L907-L941)

视图按元数据选引擎、控制按需资源和取消。

<details>
<summary>查看原文（35行）</summary>

```text
      React.useEffect(function () {
        var el = containerRef.current
        if (!el || !meta) return undefined
        var engine = meta.engine === 'mermaid' ? 'mermaid' : 'echarts'
        var cancelled = false
        var dispose = noop
        function setExporter(exporter, formats) {
          exportRef.current = exporter
          setExportReady(typeof exporter === 'function')
          setExportFormats(typeof exporter === 'function' && Array.isArray(formats) && formats.length ? formats : ['png'])
        }
        setExporter(null)
        var promise
        if (engine === 'mermaid') promise = loadAsset('mermaid.min.js', 'mermaid')
        else promise = loadAsset('echarts.min.js', 'echarts')

        promise.then(function (api) {
          if (cancelled || !el) return
          if (engine === 'mermaid') dispose = renderMermaid(el, api, meta.payload, theme, mode, setExporter)
          else if (usesEchartsGl(meta.payload)) {
            loadEchartsGl().then(function () {
              if (!cancelled) dispose = renderEcharts(el, api, meta.payload, theme, mode, meta.maps, setExporter)
            }).catch(function (err) {
              if (!cancelled) el.innerHTML = errHtml('ECharts-GL load failed: ' + (err && err.message ? err.message : err))
            })
          } else dispose = renderEcharts(el, api, meta.payload, theme, mode, meta.maps, setExporter)
        }).catch(function (err) {
          if (!cancelled) el.innerHTML = errHtml('engine load failed: ' + (err && err.message ? err.message : err))
        })

        return function () {
          cancelled = true
          dispose()
          setExporter(null)
        }
```

</details>

#### 缺口

- 未观察画布与导出的一致性
  **影响**：无法确认标签字体、图例和坐标准确保留
  **进一步探讨**：对照同一份已知数据和复杂标签，打开 PNG/SVG 分别核对布局和数值

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 工具回报和安全声明分别证明什么？

**研究主题**：缺陷与关键质疑、依赖、兼容与流程

#### 完整回答

宿主成功字符串在图表对象通过序列化或 Mermaid 非空和大小限制后返回，此处没有调用浏览器引擎。实际解析、资产加载、画图和导出在 Web 端才发生，此时还可以显示错误。模型看到的“用户已看到卡片”因此只表示工具收到了可交付给客户端的参数，不能作为图表完成回执。纯 JSON 校验限制了函数和非普通对象，它不校验引擎所需的坐标系、字段意义或真实数值。
 
自定义 HTML 是另一类工具。它将用户或模型生成的内容放在单独 iframe 模式，配置允许帧内脚本，限制同源继承和顶层能力，并在生成文档中设置内容安全策略。该证据能说明设计将自定义脚本与会话页面隔开，不足以证实所有浏览器/WebView、任意数据和资源条件下的隔离与性能。纯声明式 Mermaid 也在自身引擎内以 strict 配置渲染，属于另一套边界。试用公开数据时应把 HTML 组件需求与经验证的图表需求分开讨论。

#### 证据与依据

**依据 1 · 源码核查**：[index.js:372-401](https://github.com/sumarilkkxx/dsh-artifact/blob/3faae245d4d938702209f21a5db4682a50547a66/index.js#L372-L401)

工具文本成功发生在宿主参数检查，未调用浏览器绘图。

<details>
<summary>查看原文（30行）</summary>

```text
    output: {
      schema: { type: 'string', description: 'One-line human-readable render summary.' },
      render: (_args, value) => [{ type: 'text', text: String(value) }],
      presentationMeta: (args) => resolveMeta(args),
    },
    isConcurrencySafe: () => true,
    presentCall: (args) => ({ card: 'generic', title: cardTitle(args?.title) }),
    presentResult: (args) => ({ card: 'generic', title: cardTitle(args?.title) }),
    async execute(args) {
      const a = unwrapArgs(args)
      const engine = a.engine === 'mermaid' ? 'mermaid' : 'echarts'
      const title = typeof a.title === 'string' && a.title.trim() !== '' ? `「${a.title}」` : ''
      if (engine === 'mermaid') {
        const code = a.code
        const err = checkMermaid(code)
        if (err) return err
        return `Rendered Mermaid diagram${title}. The user now sees the interactive diagram card.`
      }
      const option = normalizeObjectPayload(a.option)
      const err = checkEcharts(option)
      if (err) return err
      const maps = normalizeObjectPayload(a.maps)
      if (a.maps !== undefined && maps === undefined) {
        return `${TOOL_NAME}: "maps" must be a JSON object keyed by map name.`
      }
      const mapErr = checkMaps(maps)
      if (mapErr) return mapErr
      const series = Array.isArray(option.series) ? option.series.length : 0
      const mapCount = maps ? Object.keys(maps).length : 0
      return `Rendered ECharts chart${title}${series > 0 ? ` (${series} series)` : ''}${mapCount ? ` with ${mapCount} registered map${mapCount === 1 ? '' : 's'}` : ''}. The user now sees the interactive chart card.`
```

</details>

**依据 2 · 源码核查**：[client.js:919-935](https://github.com/sumarilkkxx/dsh-artifact/blob/3faae245d4d938702209f21a5db4682a50547a66/client.js#L919-L935)

前端独立承担资产及引擎错误。

<details>
<summary>查看原文（17行）</summary>

```text
        var promise
        if (engine === 'mermaid') promise = loadAsset('mermaid.min.js', 'mermaid')
        else promise = loadAsset('echarts.min.js', 'echarts')

        promise.then(function (api) {
          if (cancelled || !el) return
          if (engine === 'mermaid') dispose = renderMermaid(el, api, meta.payload, theme, mode, setExporter)
          else if (usesEchartsGl(meta.payload)) {
            loadEchartsGl().then(function () {
              if (!cancelled) dispose = renderEcharts(el, api, meta.payload, theme, mode, meta.maps, setExporter)
            }).catch(function (err) {
              if (!cancelled) el.innerHTML = errHtml('ECharts-GL load failed: ' + (err && err.message ? err.message : err))
            })
          } else dispose = renderEcharts(el, api, meta.payload, theme, mode, meta.maps, setExporter)
        }).catch(function (err) {
          if (!cancelled) el.innerHTML = errHtml('engine load failed: ' + (err && err.message ? err.message : err))
        })
```

</details>

**依据 3 · 源码核查**：[client.js:693-708](https://github.com/sumarilkkxx/dsh-artifact/blob/3faae245d4d938702209f21a5db4682a50547a66/client.js#L693-L708)

HTML 视图构造的是带内容策略的独立文档。

<details>
<summary>查看原文（16行）</summary>

```text
    // ---------- render_html sandbox ----------

    // Opaque-origin iframe + CSP: no network, no navigation, no forms; inline
    // scripts/styles are allowed so model-written widgets stay interactive.
    var HTML_CSP = "default-src 'none'; script-src 'unsafe-inline' 'unsafe-eval'; style-src 'unsafe-inline'; img-src data: blob:; font-src data:; connect-src 'none'; frame-src 'none'; object-src 'none'; form-action 'none'; base-uri 'none'"

    function wrapHtml(html) {
      var meta = '<meta http-equiv="Content-Security-Policy" content="' + HTML_CSP + '">'
      if (/<head[^>]*>/i.test(html)) {
        return html.replace(/<head([^>]*)>/i, '<head$1>' + meta)
      }
      if (/<html[^>]*>/i.test(html)) {
        return html.replace(/<html([^>]*)>/i, '<html$1><head><meta charset="utf-8">' + meta + '</head>')
      }
      return '<!DOCTYPE html><html><head><meta charset="utf-8">' + meta + '</head><body>' + html + '</body></html>'
    }
```

</details>

**依据 4 · 源码核查**：[client.js:962-979](https://github.com/sumarilkkxx/dsh-artifact/blob/3faae245d4d938702209f21a5db4682a50547a66/client.js#L962-L979)

HTML toolview 把文档交给受限 iframe 并保留脚本交互。

<details>
<summary>查看原文（18行）</summary>

```text
    function HtmlToolView(props) {
      var block = props.block
      var meta = block && 'meta' in block ? block.meta : undefined
      var html = meta && typeof meta.html === 'string' ? meta.html : undefined
      if (!html || html.trim() === '') return toolFallback(HTML_TOOL_NAME)
      var height = typeof meta.height === 'number' && meta.height >= 120 ? meta.height : 400
      return React.createElement(
        'div',
        { 'data-artifact-tool': true },
        meta.title ? React.createElement('div', { style: { fontWeight: 600, marginBottom: 8, fontSize: 14 } }, meta.title) : null,
        React.createElement('iframe', {
          sandbox: 'allow-scripts',
          srcDoc: wrapHtml(html),
          title: meta.title || 'render_html',
          style: { width: '100%', height: height + 'px', minHeight: '200px', border: '1px solid var(--dsh-border, rgba(0,0,0,0.12))', borderRadius: 8, background: '#fff' },
        }),
      )
    }
```

</details>

**依据 5 · 源码核查**：[client.js:659-667](https://github.com/sumarilkkxx/dsh-artifact/blob/3faae245d4d938702209f21a5db4682a50547a66/client.js#L659-L667)

Mermaid 声明式通道另由 strict 引擎处理。

```text
      enqueueMermaidRender(function () {
        if (cancelled) return null
        mermaid.initialize({
          startOnLoad: false, securityLevel: 'strict', theme: 'base',
          themeVariables: themeVariables,
          flowchart: { htmlLabels: false },
        })
        return Promise.resolve(mermaid.parse(repaired.code)).then(function () {
          return mermaid.render(id, repaired.code)
```

#### 缺口

- 没有浏览器隔离、资源使用和宿主兼容的同版本实测
  **影响**：不支持完整安全或不受资源影响的结论
  **进一步探讨**：对独立 Web Profile 进行防御性配置和资源隔离验收，试用限定纯声明式公开样例

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 启用和维护会增加哪些实际负担，如何恢复？

**研究主题**：依赖、兼容与流程、效果与总成本、工程质量与复用

#### 完整回答

首先需要能加载 Cordis 组合的 DSH Web profile，宿主的 systemPrompt、tools、skills 与客户端 slots 都需对接。本地引擎文件随包提供，由 Web 服务出现时额外注册的资源路由公开允许清单，缺失文件和未知请求会失败；它的目标是在该路径提供固定资源，不需要用户另行配置渲染 CDN。ECharts-GL 还取决于前端能够建立对应绘图环境。
 
资产加载用当前页面内的 promise 复用已在加载的同名文件，从而避免每张卡片重复请求，但是失败分支也把同一个已拒绝任务留在页面缓存中，固定路径中未见在错误时清除它。修好 Web 路由后，已有页面重试同名引擎仍可能继续失败，重新加载页面才有机会重新取资源。导出和图形验收还要操作者比对原数据，与侧栏本地显示是两次确认。一次性配置需要 Profile 和重启，持续需要修正模型生成的图形语法或数据；没有独立硬件、人工成本和 API 数据，未给出数值。退出时可让模型输出图源或数据表并回到原来的查看流程。

#### 证据与依据

**依据 1 · 源码核查**：[package.json:13-39](https://github.com/sumarilkkxx/dsh-artifact/blob/3faae245d4d938702209f21a5db4682a50547a66/package.json#L13-L39)

固定包发布资产范围、Web 入口和 Node.js 声明。

<details>
<summary>查看原文（27行）</summary>

```text
  "files": [
    "index.js",
    "client.js",
    "assets",
    "cordis.patch.yml",
    "README.md",
    "README.zh-CN.md"
  ],
  "dsh": {
    "bundle": {
      "patch": "./cordis.patch.yml"
    },
    "client": {
      "inject": [],
      "platform": "web"
    }
  },
  "scripts": {
    "build": "node scripts/build.mjs"
  },
  "devDependencies": {
    "echarts": "^6.1.0",
    "echarts-gl": "^2.1.0",
    "mermaid": "^11.16.1"
  },
  "engines": {
    "node": ">=22.19"
```

</details>

**依据 2 · 源码核查**：[index.js:116-147](https://github.com/sumarilkkxx/dsh-artifact/blob/3faae245d4d938702209f21a5db4682a50547a66/index.js#L116-L147)

资源端点方法、白名单及无法读取时的响应。

<details>
<summary>查看原文（32行）</summary>

```text
async function serveAsset(req, res) {
  if (req.method !== 'GET' && req.method !== 'HEAD') {
    res.writeHead(405)
    res.end()
    return
  }
  let pathname
  try {
    pathname = decodeURIComponent(new URL(req.url ?? '/', 'http://x').pathname)
  } catch {
    res.writeHead(400)
    res.end()
    return
  }
  const rel = pathname.startsWith(`${ASSET_ROUTE_PATH}/`) ? pathname.slice(ASSET_ROUTE_PATH.length + 1) : null
  const contentType = rel === null ? undefined : ASSET_CONTENT_TYPES.get(rel)
  if (!contentType) {
    res.writeHead(404)
    res.end()
    return
  }
  try {
    const body = await readFile(fileURLToPath(new URL(`./assets/${rel}`, import.meta.url)))
    res.writeHead(200, {
      'content-type': contentType,
      'cache-control': 'public, max-age=31536000, immutable',
    })
    res.end(body)
  } catch {
    res.writeHead(404)
    res.end()
  }
```

</details>

**依据 3 · 源码核查**：[index.js:460-492](https://github.com/sumarilkkxx/dsh-artifact/blob/3faae245d4d938702209f21a5db4682a50547a66/index.js#L460-L492)

宿主应用与 Web 服务有条件挂载。

<details>
<summary>查看原文（33行）</summary>

```text
export function apply(ctx, config = {}) {
  ctx.systemPrompt.section({
    name: 'artifact:render',
    order: 106,
    text: SYSTEM_PROMPT_TEXT,
  })
  try {
    ctx.skills.register({
      name: SKILL_NAME,
      description: SKILL_DESCRIPTION,
      whenToUse: SKILL_WHEN_TO_USE,
      source: 'bundled',
      content: SKILL_CONTENT,
    })
  } catch (error) {
    console.error(`[${PKG}] skill registration failed:`, error?.message ?? error)
  }
  try {
    ctx.tools.register(createRenderArtifactTool())
    ctx.tools.register(createRenderHtmlTool())
    console.log(`[${PKG}] registered ${TOOL_NAME} + ${HTML_TOOL_NAME} tools + skill + system-prompt section`)
  } catch (error) {
    console.error(`[${PKG}] tool registration failed:`, error?.message ?? error)
  }
  // The webServer service only exists under the web profile; this cordis line
  // has no optional-inject form, so the asset route rides a scoped ctx.inject.
  if (typeof ctx.inject === 'function') {
    ctx.inject(['webServer'], (scope) => {
      try {
        scope.webServer.register({ kind: 'prefix', path: ASSET_ROUTE_PATH, handler: serveAsset })
        console.log(`[${PKG}] asset route ready at ${ASSET_ROUTE_PATH}`)
      } catch (error) {
        console.error(`[${PKG}] asset route skipped:`, error?.message ?? error)
```

</details>

**依据 4 · 源码核查**：[client.js:50-84](https://github.com/sumarilkkxx/dsh-artifact/blob/3faae245d4d938702209f21a5db4682a50547a66/client.js#L50-L84)

引擎脚本 promise 缓存命中与失败分支均可追。

<details>
<summary>查看原文（35行）</summary>

```text
    function loadAsset(file, globalName) {
      var existing = window.__ArtifactAssets__ && window.__ArtifactAssets__[globalName]
      if (existing) return Promise.resolve(existing)
      if (pending[file]) return pending[file]
      pending[file] = new Promise(function (resolve, reject) {
        var script = document.createElement('script')
        script.src = assetUrl(file)
        script.async = true
        script.onload = function () {
          var api = window[globalName] || (window.__ArtifactAssets__ && window.__ArtifactAssets__[globalName])
          if (!api) { reject(new Error('[dsh-artifact] ' + file + ' loaded but registered no global ' + globalName)); return }
          window.__ArtifactAssets__ = window.__ArtifactAssets__ || {}
          window.__ArtifactAssets__[globalName] = api
          resolve(api)
        }
        script.onerror = function () { reject(new Error('[dsh-artifact] ' + file + ' failed to load (host asset route missing?)')) }
        document.head.appendChild(script)
      })
      return pending[file]
    }

    // echarts-gl is a side-effect UMD extension: it augments the already-loaded
    // `echarts` global and deliberately exports no API that the tool needs.
    // It therefore cannot use loadAsset's global-name cache shortcut.
    function loadEchartsGl() {
      if (echartsGlPending) return echartsGlPending
      echartsGlPending = new Promise(function (resolve, reject) {
        var script = document.createElement('script')
        script.src = assetUrl('echarts-gl.min.js')
        script.async = true
        script.onload = function () { resolve() }
        script.onerror = function () { reject(new Error('[dsh-artifact] echarts-gl.min.js failed to load')) }
        document.head.appendChild(script)
      })
      return echartsGlPending
```

</details>

#### 缺口

- 缺少冷启动、首次出图与恢复耗时
  **影响**：用户规模增大后的浏览器资源负担未知
  **进一步探讨**：固定一版 Profile 比较冷加载、重复打开、页面重载和导出耗时，同时观察手工干预次数

<a id="research-q05"></a>

<a id="detail-section-15"></a>

### Q05 · 如何最小试用与改善渲染结果回执？

**研究主题**：新假设与验证、采用判断、效果与总成本

#### 完整回答

先在隔离的 Web profile 用已知公开数据做一个二维图，再用已知步骤画一个 Mermaid 流程图。每个任务对照一份原数据，要求轴、图例、数值与源材料一致，重开会话按原元数据恢复，并下载后打开一个成品。记录工具回报、画布出现和下载成品三个时间点；若回复声称完成但卡片错误，或导出与读者看到的标签不一致，回退到说明加原始图源。当前设计最适合作现有对话的补充，复杂合规交付仍需要文件验收和复核人。
 
一个可证伪改进是让 Web toolview 返回以工具结果标识绑定的分阶段状态，把宿主已收参数与浏览器完成绘制区分开，失败可附有限状态和引擎名。它可减少用户要再次解释“有成功文字但看不到图”的排查环节。若在好参数、坏语法、缺资产和重开会话对照中未能降低误报或造成更多等待，这个状态回执不值得加进默认对话。

#### 证据与依据

**依据 1 · 源码核查**：[index.js:372-401](https://github.com/sumarilkkxx/dsh-artifact/blob/3faae245d4d938702209f21a5db4682a50547a66/index.js#L372-L401)

当前工具确认早于渲染执行，可作为最小错误对照的基线。

<details>
<summary>查看原文（30行）</summary>

```text
    output: {
      schema: { type: 'string', description: 'One-line human-readable render summary.' },
      render: (_args, value) => [{ type: 'text', text: String(value) }],
      presentationMeta: (args) => resolveMeta(args),
    },
    isConcurrencySafe: () => true,
    presentCall: (args) => ({ card: 'generic', title: cardTitle(args?.title) }),
    presentResult: (args) => ({ card: 'generic', title: cardTitle(args?.title) }),
    async execute(args) {
      const a = unwrapArgs(args)
      const engine = a.engine === 'mermaid' ? 'mermaid' : 'echarts'
      const title = typeof a.title === 'string' && a.title.trim() !== '' ? `「${a.title}」` : ''
      if (engine === 'mermaid') {
        const code = a.code
        const err = checkMermaid(code)
        if (err) return err
        return `Rendered Mermaid diagram${title}. The user now sees the interactive diagram card.`
      }
      const option = normalizeObjectPayload(a.option)
      const err = checkEcharts(option)
      if (err) return err
      const maps = normalizeObjectPayload(a.maps)
      if (a.maps !== undefined && maps === undefined) {
        return `${TOOL_NAME}: "maps" must be a JSON object keyed by map name.`
      }
      const mapErr = checkMaps(maps)
      if (mapErr) return mapErr
      const series = Array.isArray(option.series) ? option.series.length : 0
      const mapCount = maps ? Object.keys(maps).length : 0
      return `Rendered ECharts chart${title}${series > 0 ? ` (${series} series)` : ''}${mapCount ? ` with ${mapCount} registered map${mapCount === 1 ? '' : 's'}` : ''}. The user now sees the interactive chart card.`
```

</details>

**依据 2 · 源码核查**：[client.js:907-941](https://github.com/sumarilkkxx/dsh-artifact/blob/3faae245d4d938702209f21a5db4682a50547a66/client.js#L907-L941)

客户端已有引擎选择、完成后导出注册和失败分支，是可观察状态的实现参考。

<details>
<summary>查看原文（35行）</summary>

```text
      React.useEffect(function () {
        var el = containerRef.current
        if (!el || !meta) return undefined
        var engine = meta.engine === 'mermaid' ? 'mermaid' : 'echarts'
        var cancelled = false
        var dispose = noop
        function setExporter(exporter, formats) {
          exportRef.current = exporter
          setExportReady(typeof exporter === 'function')
          setExportFormats(typeof exporter === 'function' && Array.isArray(formats) && formats.length ? formats : ['png'])
        }
        setExporter(null)
        var promise
        if (engine === 'mermaid') promise = loadAsset('mermaid.min.js', 'mermaid')
        else promise = loadAsset('echarts.min.js', 'echarts')

        promise.then(function (api) {
          if (cancelled || !el) return
          if (engine === 'mermaid') dispose = renderMermaid(el, api, meta.payload, theme, mode, setExporter)
          else if (usesEchartsGl(meta.payload)) {
            loadEchartsGl().then(function () {
              if (!cancelled) dispose = renderEcharts(el, api, meta.payload, theme, mode, meta.maps, setExporter)
            }).catch(function (err) {
              if (!cancelled) el.innerHTML = errHtml('ECharts-GL load failed: ' + (err && err.message ? err.message : err))
            })
          } else dispose = renderEcharts(el, api, meta.payload, theme, mode, meta.maps, setExporter)
        }).catch(function (err) {
          if (!cancelled) el.innerHTML = errHtml('engine load failed: ' + (err && err.message ? err.message : err))
        })

        return function () {
          cancelled = true
          dispose()
          setExporter(null)
        }
```

</details>

**依据 3 · 源码核查**：[client.js:608-616](https://github.com/sumarilkkxx/dsh-artifact/blob/3faae245d4d938702209f21a5db4682a50547a66/client.js#L608-L616)

ECharts 的选择输出格式和错误提示是试用观测点。

```text
        if (onExport) onExport(function (format) {
          var title = option.title && !Array.isArray(option.title) ? option.title.text : undefined
          if (format === 'svg') return exportEchartsSvg(echarts, option, theme, mode, maps, Math.max(1, el.clientWidth), Math.max(1, el.clientHeight), title)
          return dataUrlToBlob(chart.getDataURL({ type: 'png', pixelRatio: 2, backgroundColor: surfaceFor(mode).background }))
        }, usesEchartsGl(option) ? ['png'] : ['png', 'svg'])
      } catch (e) {
        if (chart) chart.dispose()
        el.innerHTML = errHtml('ECharts render failed: ' + (e && e.message ? e.message : e) + '. Check the ECharts option, required coordinate system/component, and map registration.')
        return noop
```

#### 缺口

- 渲染回执改进未实施或测量
  **影响**：无法判定告警能否改善真完成率和用户体验
  **进一步探讨**：在同一公开样例的四种状态下比较完成误报、故障定位时间、工具状态复杂度

[返回分类](../../views/categories/RESEARCH-KNOWLEDGE.md) · [返回首页](../../../README.md)
