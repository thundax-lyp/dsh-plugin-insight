# Smart PPT Studio

[返回分类](../../views/categories/OFFICE-OPERATIONS.md) · [返回首页](../../../README.md)

源码版本：[ac474fc](https://github.com/hemu996/smart-ppt-designer/tree/ac474fcc629c80426c9cf1acc0ff82a2a5de8c7c/smart-ppt-studio)

<!-- BEGIN META -->
[![GitHub ★ 64](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=64&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/hemu996/smart-ppt-designer)
<!-- END META -->

> **功能**：在 DSH 网页设计台预览演示稿、选择模板并查看排版报告。

> **亮点**：选稿后按路径筛掉其他稿件的报告，换稿时还会放弃旧请求，减少手工配对步骤。[Q02](#research-q02)

> **主要限制**：同路径覆盖稿件后，修改时间还能代表版本吗？保留时间戳会让过期提示漏报。[Q02](#research-q02)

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
  - [Q01 · 打开设计台就能获得新排版报告吗？](#detail-section-11)
  - [Q02 · 切换稿件后，如何防止把旧问题算到新稿上？](#detail-section-12)
  - [Q03 · 值得为反复审稿接入吗，怎样减少错认？](#detail-section-13)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：审稿人在多个演示稿之间切换时，需要确认屏幕上的问题属于手头这份稿件。

手工打开检测文件，核对文件名、生成时间和问题页。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力|主要用途|使用条件与边界 |
| ---|---|--- |
| 排版审查|查看问题等级与计数|依赖已有报告 |
| 过期提醒|提示稿件晚于检测文件|无法识别保留时间戳的修改 |

#### 启动与依赖

| 依赖或条件|是否必需|用途|缺失或不满足时 |
| ---|---|---|--- |
| 网页宿主、槽位与语言服务|必需|显示设计台|面板无法按声明接入 |
| webServer|查报告必需|挂载报告接口|无接口 |
| 工作区检测报告|审稿必需|提供问题和页码|须另行生成 |

#### 启动步骤

| 步骤|执行者与动作|成功判据或失败处理 |
| ---|---|--- |
| 准备|审稿人复制两份稿件及报告|记下各自问题页 |
| 加载|在隔离的网页宿主启用包|确认侧栏出现设计台 |
| 检查|选稿切换并核对排版页|无报告时重做检测 |
| 验收|人工比对原报告与问题页|错配即停用面板 |

#### 成本

| 阶段|现金与资源成本|人工与时间投入|已知条件与未知项 |
| ---|---|---|--- |
| 首次使用|本地副本与宿主，费用未知|配置工作区|准备时间未知 |
| 持续使用|报告生成开销未知|逐稿核页|每份正确配对耗时待测 |
| 失败恢复|重检资源未测|重建报告并人工确认|返工次数未知 |

#### 效果

| 效果项|当前证据支持|尚不能确定 |
| ---|---|--- |
| 选稿审查|按路径匹配并显示过期提示|错配率能否下降 |

> **思考**：同路径覆盖稿件后，修改时间还能代表版本吗？保留时间戳会让过期提示漏报。[Q02](#research-q02)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：选稿后按路径筛掉其他稿件的报告，换稿时还会放弃旧请求，减少手工配对步骤。[Q02](#research-q02)

把异步响应取消和文件匹配分层，其他多文档查看器也可借鉴，前提是有明确的文件标识。

<a id="detail-section-5"></a>

### 1.4 主要限制

同路径覆盖稿件后，修改时间还能代表版本吗？保留时间戳会让过期提示漏报。[Q02](#research-q02)

<a id="detail-section-6"></a>

### 1.5 使用建议

仅在本机可信工作区用两个同名不同目录的样稿试审，若提示和原报告不符就回到原文件逐页核对。[Q03](#research-q03)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

报告筛选可由源码确认，摘要校验是未实现的设想，实际审稿收益尚未测量。

- 已检查：作者 README、包清单、源码路径 smart-ppt-studio/README.md、smart-ppt-studio/package.json、smart-ppt-studio/cordis.patch.yml、smart-ppt-studio/client.js、smart-ppt-studio/index.js、smart-ppt-studio/runtime/report.js 及固定范围 inventory；组件：smart-ppt-studio。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：聚焦排版报告读取，未核实制作技能或模板渲染质量。
- 下一步：保持路径与时间不变替换稿件，比较时间提示与摘要核验的漏报率及每次耗时。

**分析版本**

- **仓库**：[hemu996/smart-ppt-designer](https://github.com/hemu996/smart-ppt-designer)
- **版本号**：1.13.2（[固定提交 ac474fc](https://github.com/hemu996/smart-ppt-designer/tree/ac474fcc629c80426c9cf1acc0ff82a2a5de8c7c)）
- **版本日期**：2026-12-05（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

可试验在检测时绑定稿件内容摘要，补上时间相同但内容已变的判别缺口。[Q03](#research-q03)

保持路径与时间不变替换稿件，比较时间提示与摘要核验的漏报率及每次耗时。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 15 | 1368 | — | — | 18113 |
| .js | source | 4 | 3524 | 3160 | 201 | — |

</details>

**活跃度**

[![Issue 未关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/hemu996/smart-ppt-designer/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=0&color=737b86&logo=github)](https://github.com/hemu996/smart-ppt-designer/issues?q=is%3Aissue+created%3A2026-11-23T02%3A56%3A04.089Z..2026-12-23T02%3A56%3A04.089Z) [![近30天关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/hemu996/smart-ppt-designer/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-23T02%3A56%3A04.089Z..2026-12-23T02%3A56%3A04.089Z)



统计日期：2026-12-23。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：多个演示稿并行修改时，设计台能否帮助审稿人识别当前稿的排版问题？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 打开设计台就能获得新排版报告吗？

**研究主题**：场景与需求、功能与机制、依赖、兼容与流程

#### 完整回答

不能。需要反复检查同一演示稿的审稿人，可以在设计台查看已有排版问题，合格结果要能指向选定稿件及其页面。包通过补丁加载服务端，用 Web 客户端把面板和侧栏接入宿主。没有网页服务时不会注册读取接口。即使面板可见，请求也只是从首个稿件根目录查找 JSON 或 Markdown 报告，解析已有条目。作者把可编辑稿制作交给配套技能，刷新页面不会在这条链路上重新制稿或生成检测结果。

#### 证据与依据

**依据 1 · 作者声明**：[smart-ppt-studio/README.md:1-3](https://github.com/hemu996/smart-ppt-designer/blob/ac474fcc629c80426c9cf1acc0ff82a2a5de8c7c/smart-ppt-studio/README.md#L1-L3)

作者区分查看与制作。

```text
# Smart PPT Studio 1.12.0

DeepSeek Harness 的 PPT 设计台。查看风格和模板、预览稿件、检查排版报告并选择动效。制作可编辑 PPTX 时，在对话中使用配套 smart-ppt-designer 9.0.8 技能。
```

**依据 2 · 源码核查**：[smart-ppt-studio/package.json:6-8](https://github.com/hemu996/smart-ppt-designer/blob/ac474fcc629c80426c9cf1acc0ff82a2a5de8c7c/smart-ppt-studio/package.json#L6-L8)

服务端和客户端导出。

```text
  "exports": {
    ".": "./index.js",
    "./client": "./client.js",
```

**依据 3 · 源码核查**：[smart-ppt-studio/package.json:26-36](https://github.com/hemu996/smart-ppt-designer/blob/ac474fcc629c80426c9cf1acc0ff82a2a5de8c7c/smart-ppt-studio/package.json#L26-L36)

网页侧依赖槽位和语言服务。

<details>
<summary>查看原文（11行）</summary>

```text
  "dsh": {
    "bundle": {
      "patch": "./cordis.patch.yml"
    },
    "client": {
      "platform": "web",
      "immediately": true,
      "inject": [
        "@deepseek-ai/dsh-client-ui-slots",
        "@deepseek-ai/dsh-client-locale"
      ]
```

</details>

**依据 4 · 源码核查**：[smart-ppt-studio/cordis.patch.yml:1-3](https://github.com/hemu996/smart-ppt-designer/blob/ac474fcc629c80426c9cf1acc0ff82a2a5de8c7c/smart-ppt-studio/cordis.patch.yml#L1-L3)

补丁指向本地包。

```text
- insert:
    - id: smart-ppt-studio
      name: '@local/smart-ppt-studio'
```

**依据 5 · 源码核查**：[smart-ppt-studio/client.js:2579-2588](https://github.com/hemu996/smart-ppt-designer/blob/ac474fcc629c80426c9cf1acc0ff82a2a5de8c7c/smart-ppt-studio/client.js#L2579-L2588)

面板和侧栏注册。

<details>
<summary>查看原文（10行）</summary>

```text
      inject: ['slots', 'locale'],
      apply(ctx) {
        const disposers = [];
        const t = makeT(ctx, disposers);
        const offPanel = ctx.slots.inject('main', () => ctx.slots.register({
          name: 'main', key: PANEL_ID, locale: NS, inject: () => ({ t }),
        }, (ownerProps) => h(Panel, { t })));
        const offRow = ctx.slots.inject('sidebar.panellist', () => ctx.slots.register({
          name: 'sidebar.panellist', id: PANEL_ID, order: 6,
          label: () => t('nav'), locale: NS,
```

</details>

**依据 6 · 源码核查**：[smart-ppt-studio/index.js:627-641](https://github.com/hemu996/smart-ppt-designer/blob/ac474fcc629c80426c9cf1acc0ff82a2a5de8c7c/smart-ppt-studio/index.js#L627-L641)

无服务返回，请求筛查还取决于连接服务。

<details>
<summary>查看原文（15行）</summary>

```text
export function apply(ctx) {
  // `webServer` is optional: a headless host has no browser to serve. Access it
  // through reflect.get because a bare property read on an un-injected key
  // throws on the Cordis context proxy rather than returning undefined.
  const webServer = typeof ctx.reflect?.get === 'function' ? ctx.reflect.get('webServer') : ctx.get?.('webServer')
  if (!webServer) return

  // `connection` is optional too. A route registered straight on `webServer` is
  // served before Connection's Host/Origin and browser-auth checks, so borrow
  // them explicitly instead of inheriting the gap. Without the service (a
  // headless or test host) the route keeps its old behaviour.
  const connection = typeof ctx.reflect?.get === 'function' ? ctx.reflect.get('connection') : ctx.get?.('connection')
  const admit = connection && typeof connection.requestRejection === 'function'
    ? (req) => connection.requestRejection({ headers: req.headers })
    : undefined
```

</details>

**依据 7 · 源码核查**：[smart-ppt-studio/index.js:648-648](https://github.com/hemu996/smart-ppt-designer/blob/ac474fcc629c80426c9cf1acc0ff82a2a5de8c7c/smart-ppt-studio/index.js#L648-L648)

读取接口绑定。

```text
  const registerReport = () => webServer.register({ kind: 'prefix', path: '/smart-ppt-studio/check-report', handler: createReadHandler(admit, sendReport) })
```

**依据 8 · 源码核查**：[smart-ppt-studio/index.js:662-667](https://github.com/hemu996/smart-ppt-designer/blob/ac474fcc629c80426c9cf1acc0ff82a2a5de8c7c/smart-ppt-studio/index.js#L662-L667)

生命周期注册报告路由。

```text
  if (typeof ctx.effect === 'function') {
    ctx.effect(register, 'smart-ppt-studio: template thumbnail route')
    ctx.effect(registerProbe, 'smart-ppt-studio: template availability probe')
    ctx.effect(registerPreviewAsset, 'smart-ppt-studio: page preview image route')
    ctx.effect(registerPreview, 'smart-ppt-studio: page preview render route')
    ctx.effect(registerReport, 'smart-ppt-studio: read layout report')
```

**依据 9 · 源码核查**：[smart-ppt-studio/index.js:586-595](https://github.com/hemu996/smart-ppt-designer/blob/ac474fcc629c80426c9cf1acc0ff82a2a5de8c7c/smart-ppt-studio/index.js#L586-L595)

在工作区查询，异常回送读取失败。

<details>
<summary>查看原文（10行）</summary>

```text
async function sendReport(req, res) {
  const headers = { 'Content-Type': 'application/json; charset=utf-8' }
  try {
    const deck = new URL(req.url ?? '/', 'http://localhost').searchParams.get('deck') || undefined
    const workspace = resolve(deckRoots()[0])
    const report = await latestReport(workspace, deck)
    const revisionScript = fileURLToPath(new URL('./runtime/replace_slide.py', import.meta.url))
    return send(res, 200, JSON.stringify({ ok: true, report, workspace, revisionScript }), headers)
  } catch {
    return send(res, 422, JSON.stringify({ ok: false, error: '检测报告无法读取。请重新生成 check_report.json 或 check_report.md。' }), headers)
```

</details>

**依据 10 · 源码核查**：[smart-ppt-studio/runtime/report.js:81-88](https://github.com/hemu996/smart-ppt-designer/blob/ac474fcc629c80426c9cf1acc0ff82a2a5de8c7c/smart-ppt-studio/runtime/report.js#L81-L88)

只解析已有报告。

```text
  const candidates = requested ? ordered.flat().sort(newestFirst) : ordered[0]
  for (const { path, json, mtime } of candidates) {
    try {
      const input = (await readFile(path, 'utf8')).replace(/^\uFEFF/, '')
      const data = json ? JSON.parse(input) : parseMarkdown(input)
      if (typeof data.file !== 'string' || !Array.isArray(data.issues)) continue
      const deckPath = await existingDeck(root, path, data.file)
      if (requested && (!deckPath || relative(requested, deckPath) !== '')) continue
```

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 切换稿件后，如何防止把旧问题算到新稿上？

**研究主题**：贡献与相对优势、缺陷与关键质疑、工程质量与复用

#### 完整回答

选定稿件比手开最近报告多两道校验。浏览器换稿时中止旧请求并拒绝已取消的回写，服务端按修改时间优先解析并跳过解析不到对应路径的报告。未指定稿件时只取最新一组，不能据此认定它属于正在编辑的文件。界面区分请求失败、没有报告和报告无问题，并提示稿件比报告更新。修改时间只能证明先后，复制旧报告后时间更新，或文件内容变了但时间保持，都可能绕开这项提醒。

#### 证据与依据

**依据 1 · 源码核查**：[smart-ppt-studio/client.js:2455-2469](https://github.com/hemu996/smart-ppt-designer/blob/ac474fcc629c80426c9cf1acc0ff82a2a5de8c7c/smart-ppt-studio/client.js#L2455-L2469)

请求与换稿取消，问题按严重度和页码排序。

<details>
<summary>查看原文（15行）</summary>

```text
      React.useEffect(() => {
        const request = new AbortController();
        setResult(null);
        setLimit(80);
        const path = '/smart-ppt-studio/check-report' + (deck ? '?deck=' + encodeURIComponent(deck) : '');
        fetch(path, { signal: request.signal })
          .then(response => response.json())
          .then(data => { if (!request.signal.aborted) setResult(data); })
          .catch(() => { if (!request.signal.aborted) setResult({ ok: false }); });
        return () => request.abort();
      }, [version, deck]);
      const report = result?.report;
      const levels = ['error', 'warning', 'info'];
      const ordered = React.useMemo(() => (report?.issues || []).slice()
        .sort((a, b) => levels.indexOf(a.level) - levels.indexOf(b.level) || a.slide - b.slide), [report]);
```

</details>

**依据 2 · 源码核查**：[smart-ppt-studio/runtime/report.js:77-90](https://github.com/hemu996/smart-ppt-designer/blob/ac474fcc629c80426c9cf1acc0ff82a2a5de8c7c/smart-ppt-studio/runtime/report.js#L77-L90)

候选范围、路径比较和时间条件。

<details>
<summary>查看原文（14行）</summary>

```text
  const newestFirst = (a, b) => b.mtime - a.mtime || Number(b.json) - Number(a.json)
  const ordered = [...groups.values()].map(pair => pair.sort(newestFirst)).sort((a, b) => newestFirst(a[0], b[0]))
  if (!ordered.length) return null
  // A Markdown-only run may leave older JSON. Search other folders only when matching a specific deck.
  const candidates = requested ? ordered.flat().sort(newestFirst) : ordered[0]
  for (const { path, json, mtime } of candidates) {
    try {
      const input = (await readFile(path, 'utf8')).replace(/^\uFEFF/, '')
      const data = json ? JSON.parse(input) : parseMarkdown(input)
      if (typeof data.file !== 'string' || !Array.isArray(data.issues)) continue
      const deckPath = await existingDeck(root, path, data.file)
      if (requested && (!deckPath || relative(requested, deckPath) !== '')) continue
      const deckMeta = deckPath ? await stat(deckPath).catch(() => null) : null
      const stale = Boolean(deckMeta && deckMeta.mtimeMs > mtime)
```

</details>

**依据 3 · 源码核查**：[smart-ppt-studio/client.js:2477-2487](https://github.com/hemu996/smart-ppt-designer/blob/ac474fcc629c80426c9cf1acc0ff82a2a5de8c7c/smart-ppt-studio/client.js#L2477-L2487)

不同空态、提示与计数。

<details>
<summary>查看原文（11行）</summary>

```text
          ? h('p', { role: 'alert', className: 'spps-warn' }, result.error || t('qa.failed'))
          : !report ? h('p', { className: 'spps-empty' }, t(deck ? 'qa.noDeckReport' : 'qa.empty'))
          : h(React.Fragment, null,
              report.stale ? h('p', { className: 'spps-notice' }, t('qa.stale')) : null,
              report.deckPath ? h(ReportContrast, { key: report.deckPath + version, path: report.deckPath, t,
                onPage: page => onPage(report.deckPath, page) }) : null,
              h('div', { className: 'spps-qa-counts' }, levels.map(level =>
                h('div', { key: level, className: 'spps-qa-count', 'data-level': level },
                  h('span', null, t('qa.' + level)), h('strong', null, report.counts[level])))),
              ordered.length === 0 ? h('p', { className: 'spps-empty' }, t('qa.none'))
                : h('ul', { className: 'spps-qa-list' }, ordered.slice(0, limit).map((issue, i) =>
```

</details>

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 值得为反复审稿接入吗，怎样减少错认？

**研究主题**：效果与总成本、新假设与验证、采用判断

#### 完整回答

建议只用已有报告的本地副本试审。比手查报告文件少了逐个确认关联路径的动作，但脚本仍须产出报告，人员仍要核验问题页。无报告时重新检测，不能把空状态算作合格。可在生成时写入稿件内容摘要并在读取时核验，预计能识别保留时间戳的换稿，但多一次文件读取，也要求生产端配合。用路径和时间相同、内容不同的稿件对照现有提醒，若错认没有下降或核验耗时超过人工对照，放弃该改动。

#### 证据与依据

**依据 1 · 源码核查**：[smart-ppt-studio/runtime/report.js:87-90](https://github.com/hemu996/smart-ppt-designer/blob/ac474fcc629c80426c9cf1acc0ff82a2a5de8c7c/smart-ppt-studio/runtime/report.js#L87-L90)

现有时效判断只依赖时间。

```text
      const deckPath = await existingDeck(root, path, data.file)
      if (requested && (!deckPath || relative(requested, deckPath) !== '')) continue
      const deckMeta = deckPath ? await stat(deckPath).catch(() => null) : null
      const stale = Boolean(deckMeta && deckMeta.mtimeMs > mtime)
```

**依据 2 · 源码核查**：[smart-ppt-studio/client.js:2477-2486](https://github.com/hemu996/smart-ppt-designer/blob/ac474fcc629c80426c9cf1acc0ff82a2a5de8c7c/smart-ppt-studio/client.js#L2477-L2486)

未找到报告与没有问题分开显示。

<details>
<summary>查看原文（10行）</summary>

```text
          ? h('p', { role: 'alert', className: 'spps-warn' }, result.error || t('qa.failed'))
          : !report ? h('p', { className: 'spps-empty' }, t(deck ? 'qa.noDeckReport' : 'qa.empty'))
          : h(React.Fragment, null,
              report.stale ? h('p', { className: 'spps-notice' }, t('qa.stale')) : null,
              report.deckPath ? h(ReportContrast, { key: report.deckPath + version, path: report.deckPath, t,
                onPage: page => onPage(report.deckPath, page) }) : null,
              h('div', { className: 'spps-qa-counts' }, levels.map(level =>
                h('div', { key: level, className: 'spps-qa-count', 'data-level': level },
                  h('span', null, t('qa.' + level)), h('strong', null, report.counts[level])))),
              ordered.length === 0 ? h('p', { className: 'spps-empty' }, t('qa.none'))
```

</details>

**依据 3 · 源码核查**：[smart-ppt-studio/index.js:593-595](https://github.com/hemu996/smart-ppt-designer/blob/ac474fcc629c80426c9cf1acc0ff82a2a5de8c7c/smart-ppt-studio/index.js#L593-L595)

读取异常需重新生成。

```text
    return send(res, 200, JSON.stringify({ ok: true, report, workspace, revisionScript }), headers)
  } catch {
    return send(res, 422, JSON.stringify({ ok: false, error: '检测报告无法读取。请重新生成 check_report.json 或 check_report.md。' }), headers)
```

#### 缺口

- 没有多稿审查对照记录
  **影响**：无法确认每份正确匹配报告的节时和费用
  **进一步探讨**：同人交叉试审同批稿，记录错配、返工、读取耗时及检测费用。

[返回分类](../../views/categories/OFFICE-OPERATIONS.md) · [返回首页](../../../README.md)
