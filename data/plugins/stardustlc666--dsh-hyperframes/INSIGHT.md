# dsh-hyperframes

[返回分类](../../views/categories/CONTENT-CREATION.md) · [返回首页](../../../README.md)

源码版本：[17e5512](https://github.com/STARDUSTLC666/dsh-hyperframes/tree/17e55123d92416f7b6a7315135e9966d5cc15ad2)

<!-- BEGIN META -->
[![GitHub ★ 40](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=40&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/STARDUSTLC666/dsh-hyperframes) [![npm 30d 19,451](https://img.shields.io/static/v1?label=npm+30d&message=19%2C451&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-hyperframes) [![最新发布 2026-12-01](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-01&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-hyperframes)
<!-- END META -->

> **功能**：在 DeepSeek Harness 中用 HTML 视频模板编辑和预演工程，整理素材并导出 MP4。

> **亮点**：工作台在本地项目、技能和渲染器之间保存输入修订、预演进度和 MP4 记录，支持对话与界面共同处理短视频。[Q01](#research-q01)

> **主要限制**：出片只检查大小与 MP4 文件头，工程 ZIP 取当前修订，历史成片可能来自别的修订。[Q03](#research-q03)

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
  - [Q01 · 导演台在脚本到短视频的哪个环节形成实际增量？](#detail-section-11)
  - [Q02 · 首次准备、安装与预览就绪分别由哪些信号确认？](#detail-section-12)
  - [Q03 · 拿到渲染完成后，如何判断成片属于需要交付的版本？](#detail-section-13)
  - [Q04 · 归档、系统回收站与常规退出会影响哪些资产？](#detail-section-14)
  - [Q05 · 怎样验证导出前的修订对照与媒体诊断是否值得增加？](#detail-section-15)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：适合经常制作标题卡、图文轮播或产品短片的作者，目标是交付能播放且来源修订清楚的 MP4，并保留可编辑工程。[Q01](#research-q01)

可直接在项目目录维护 HTML／GSAP 并调用 HyperFrames CLI。工作台增加工程、任务和资料管理，将编辑及交付进度带入 DSH。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
|---|---|---|
| 导演台与模板 | 编辑短片、字幕和审稿 | UI 细节依据作者说明 |
| 素材工程 | 保存及备份项目 | 跨平台恢复未验证 |
| Studio 预演 | 检查实际动效 | 环境就绪和浏览器可用 |
| MP4 导出 | 生成带修订记录的成片 | 需核对实际播放 |
| 对话工具 | 让模型建立项目或启动作业 | 渲染环境准备需要显式动作 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| DSH 和 skills／tools | 必需 | 挂载和对话工具 | 不能启用对应能力 |
| connection 服务及客户端槽 | 使用工作台必需 | 路由、编辑与上传 | Web 工作台接口不齐 |
| FFmpeg、FFprobe、Node/npm 和浏览器 | 预演或渲染前需准备 | 本机媒体产物与浏览器渲染 | 任务提示依赖错误，工程保留 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 1 | 创作者打开工作台并保存短片模板与素材 | 有工程编号和修订 |
| 2 | 首次准备渲染器，按需求打开 Studio | 确认进度到预览就绪 |
| 3 | 选定修订导出并播放核对 | 结果对应预期修订，另行备份 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次 | 下载与本机存储需求未知 | 核查浏览器和 PATH | 外部依赖环境随机器变化 |
| 持续 | 本机 CPU、磁盘消耗未测 | 校对字幕、声音与修订 | 成片保留五笔 |
| 失败恢复 | 失败耗用未知 | 根据阶段日志定位并重新渲染 | 保留工程，回收行为依平台 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 可追溯导出 | 渲染登记引用输入修订 | 是否减少错交 |
| 工程复用 | 模板、资产与任务集中在项目 | 对制作耗时的改善 |
| 预演 | 官方预览进程探测 | 实际视觉精度及负载 |

> **思考**：出片只检查大小与 MP4 文件头，工程 ZIP 取当前修订，历史成片可能来自别的修订。[Q03](#research-q03)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：工作台在本地项目、技能和渲染器之间保存输入修订、预演进度和 MP4 记录，支持对话与界面共同处理短视频。[Q01](#research-q01)

任务保留早于异步检查，后端工作台锁防止归档与作业同时移动文件。预演就绪探测比单纯启动进程可靠；成片格式检查有明确边界。模型工具提供项目或渲染两种入口，浏览器上传走独立请求体模式。

<a id="detail-section-5"></a>

### 1.4 主要限制

出片只检查大小与 MP4 文件头，工程 ZIP 取当前修订，历史成片可能来自别的修订。[Q03](#research-q03)

<a id="detail-section-6"></a>

### 1.5 使用建议

先用公开短片建立工程，导出时核对来源修订、画面、声音和字幕。保留项目包与 MP4 再试归档，环境或成片有问题时回到已知可用的编辑工具。[Q03](#research-q03) [Q04](#research-q04)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

源码确认技能、工作台、修订和任务接线。剪辑、渲染与跨平台恢复效果尚待运行材料。

- 已检查：作者 README、包清单、源码路径 README.md、package.json、cordis.patch.yml、src/index.ts、src/media-workbench.ts、templates/client.js、templates/panels/video.js、src/media-store.ts 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定提交的入口、导演台模板与发布产物、预演、渲染和部分工程操作。界面、渲染准确度和跨平台恢复未经运行验证。
- 下一步：选择公开素材固定版本，核对路由、预览就绪、失败日志、成片修订、独立播放以及归档恢复。该流程尚未执行。

**分析版本**

- **仓库**：[STARDUSTLC666/dsh-hyperframes](https://github.com/STARDUSTLC666/dsh-hyperframes)
- **版本号**：0.14.9（[固定提交 17e5512](https://github.com/STARDUSTLC666/dsh-hyperframes/tree/17e55123d92416f7b6a7315135e9966d5cc15ad2)）
- **版本日期**：2026-12-03（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

可在已有过期提醒上对照 ZIP 与成片修订，追加可选媒体诊断，用盲评检验是否减少错交。[Q05](#research-q05)

选择公开素材固定版本，核对路由、预览就绪、失败日志、成片修订、独立播放以及归档恢复。该流程尚未执行。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .mjs | source | 105 | 15133 | 12292 | 1898 | — |
| .mjs | test | 21 | 2813 | 2599 | 60 | — |
| .md | source | 145 | 16219 | — | — | 150357 |
| .js | source | 14 | 15396 | 14480 | 379 | — |
| .md | example | 2 | 124 | — | — | 319 |
| .ts | source | 15 | 1733 | 1602 | 95 | — |
| .tsx | source | 20 | 735 | 578 | 96 | — |
| .tsx | example | 2 | 96 | 74 | 13 | — |

</details>

**活跃度**

Issue 活跃度数据暂未获取（查询日期：2026-12-03），可前往 [GitHub Issues](https://github.com/STARDUSTLC666/dsh-hyperframes/issues) 查看。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：视频作者能否把可编辑短视频工程从 DSH 对话交付为可核对修订的 MP4，新增导演台和归档会带来什么取舍？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 导演台在脚本到短视频的哪个环节形成实际增量？

**研究主题**：场景与需求、贡献与相对优势、功能与机制

#### 完整回答

导演台提供从填写标题、字幕、时长和画幅到就地审稿的捷径。它与表单模式共用未保存 fields，输入会设置 dirty。buildDirectorScenes 仅使用正文、模板和已有图片，轮播按图片数平均分配时长；其他模板是一段，时长非法时监看以 8 秒估算。点击播放推进本地 playhead；拖动依轨道宽度映射秒数，无有效尺寸则直接返回。舞台实际显示当前图、标题、字幕和时间提示。背景音频与视频只在本地节奏轨标识，预览画面本身不重放它们。保存请求以 create 或带 id/revision 的 update 提交，收到新工程后而非输入时清掉 dirty，409 另提示冲突。Studio 用已保存修订走另一条路径，未保存、未就绪或运行中不启用按钮，打开链接还要等后端探测到实际预览响应。监看页上的 MP4 模式读取旧已导出视频并单独提示陈旧。相比直接 CLI，增量是无需先出片即可在 DSH 调整模板内容并复用工程与作业入口；这只是对标题、字幕、图片和时间片的轻量校对，不能判定素材合成细节。

#### 证据与依据

**依据 1 · 作者声明**：[README.md:48-54](https://github.com/STARDUSTLC666/dsh-hyperframes/blob/17e55123d92416f7b6a7315135e9966d5cc15ad2/README.md#L48-L54)

作者区分导演台、Studio 和成片。

```text
## 开始使用

1. **新建或打开工程**：从左侧栏打开 HyperFrames，默认进入 **OP-DSH 实体导演台**（右上角随时切回「表单」视图）。
2. **调参与擦洗分镜**：选择画幅、模板与 3–30s 时长，展开「分镜脚本」逐行编辑字幕；点 `▶ 播放` 或拖动 `画面轨 / 字幕轨 / 节奏轨` 实时预演。
3. **整理素材**：保存工程后在「素材」页上传图片/音频/背景视频并调整轮播顺序，原文件保持不变。
4. **环境与 Studio 预览**：首次在「环境」页一键准备官方渲染器，随后启动官方 Studio 检查实际动效。
5. **导出 MP4 与备份**：核对摘要后渲染高清 MP4，直接在监看屏回放下载，工程库支持检索、排序与归档恢复。
```

**依据 2 · 源码核查**：[src/index.ts:51-64](https://github.com/STARDUSTLC666/dsh-hyperframes/blob/17e55123d92416f7b6a7315135e9966d5cc15ad2/src/index.ts#L51-L64)

技能及工作台共同挂载。

<details>
<summary>查看原文（14行）</summary>

```text
const bundle = createSkillBundle({
  plugin: 'dsh-hyperframes',
  healthTool: 'hyperframes_health',
  names: SKILL_NAMES,
  directory: bundledSkillsDir,
})

/** Re-read and validate disk resources; runtime state is checked by the health tool. */
export function checkBundledSkills() { return bundle.checkFiles() }

/** Register this package's skills and its read-only health tool. */
export function apply(ctx: SkillsPluginContext): void {
  registerUpdates(ctx, { name: "dsh-hyperframes" })
 bundle.apply(ctx); installMediaWorkbench(ctx, 'hyperframes') }
```

</details>

**依据 3 · 源码核查**：[src/media-workbench.ts:543-576](https://github.com/STARDUSTLC666/dsh-hyperframes/blob/17e55123d92416f7b6a7315135e9966d5cc15ad2/src/media-workbench.ts#L543-L576)

浏览器与模型侧进入同一工作台。

<details>
<summary>查看原文（34行）</summary>

```text
export function installMediaWorkbench(ctx: any, engine: MediaEngine): MediaWorkbench {
  const workbench = new MediaWorkbench(engine)
  const disposers: Array<() => void> = [() => workbench.dispose()]
  let cleaned = false
  const cleanup = () => {
    if (cleaned) return
    cleaned = true
    for (const fn of disposers.splice(0).reverse()) { try { fn() } catch {} }
  }
  try {
    ctx.inject?.(['connection'], (host: any) => {
      if (cleaned) return
      const routes: Array<() => void> = []
      let routesCleaned = false
      const cleanupRoutes = () => {
        if (routesCleaned) return
        routesCleaned = true
        for (const fn of routes.splice(0).reverse()) { try { fn() } catch {} }
      }
      disposers.push(cleanupRoutes)
      try {
        // DSH fixes the body mode per path. A streaming GET would construct an invalid Fetch Request.
        for (const [suffix, method, requestBody] of [['', 'GET', 'buffered'], ['/actions', 'POST', 'streaming'], ['/upload', 'POST', 'streaming']] as const) {
          const dispose = host.connection?.fetch?.register({ path: workbench.route + suffix, methods: [method], requestBody, fetch: (request: Request) => workbench.fetch(request) })
          if (typeof dispose === 'function') routes.push(dispose)
        }
        host.effect?.(() => cleanupRoutes)
      } catch (error) { cleanup(); throw error }
    })
    for (const action of ['project', 'render']) {
      const dispose = ctx.tools?.register({
        name: engine + '_' + action,
        description: action === 'project' ? '创建或读取本插件受管理视频工程，列出模板与环境。不会自动安装依赖或渲染。' : '准备官方渲染环境、启动预览/MP4任务、查询进度或取消。工程保存在 DSH 本地数据目录；首次准备环境会下载依赖。',
        parameters: { type: 'object', properties: { action: { type: 'string', enum: action === 'project' ? ['list', 'create', 'get', 'update'] : ['prepare', 'preview', 'render', 'job', 'cancel'] }, id: { type: 'string' }, revision: { type: 'number' }, job: { type: 'string' }, fields: { type: 'object', properties: { template: { type: 'string', enum: ['title', 'product', 'slideshow'] }, title: { type: 'string' }, body: { type: 'string' }, format: { type: 'string', enum: ['landscape', 'portrait', 'square'] }, duration: { type: 'number' } }, required: ['template', 'title', 'body', 'format', 'duration'] } }, required: ['action'] },
```

</details>

**依据 4 · 源码核查**：[src/media-workbench.ts:287-305](https://github.com/STARDUSTLC666/dsh-hyperframes/blob/17e55123d92416f7b6a7315135e9966d5cc15ad2/src/media-workbench.ts#L287-L305)

官方预览启动与探测独立于创作台。

<details>
<summary>查看原文（19行）</summary>

```text
        if (job.view.kind === 'preview') {
          const port = await freePort(), url = `http://127.0.0.1:${port}/`
          this.setStage(job, 'preview-start', '启动官方预览')
          const args = this.engine === 'hyperframes' ? ['preview', '.', '--port', String(port), '--no-open', '--foreground'] : ['studio', 'src/index.jsx', '--port', String(port), '--no-open', '--ipv4', '--disable-ask-ai']
          let exited = false
          const running = this.run(job, process.execPath, ['--require', join(dir, 'loopback.cjs'), this.cli(), ...args], dir).finally(() => { exited = true })
          // Poll the actual server; a chosen port or spawned process is not readiness.
          const poll = async () => {
            const ready = await waitForPreview(url, job.controller.signal, () => exited)
            if (ready) {
              job.view.url = this.engine === 'hyperframes' ? url + '#project/' + job.view.id : url
              this.setStage(job, 'preview-ready', '官方预览已就绪')
            } else if (!exited && !job.controller.signal.aborted) {
              job.abortReason ??= 'startup-timeout'
              job.controller.abort()
            }
          }
          await Promise.all([running, poll()])
        } else {
```

</details>

**依据 5 · 源码核查**：[templates/client.js:497-506](https://github.com/STARDUSTLC666/dsh-hyperframes/blob/17e55123d92416f7b6a7315135e9966d5cc15ad2/templates/client.js#L497-L506)

导演台与表单确实分支，同用 fields 和 dirty。

<details>
<summary>查看原文（10行）</summary>

```text
    h('span',{className:'media-console-chip'},'OP-DSH · '+title.toUpperCase()),
    h('span',null,project?(dirty?t('有未保存修改','Unsaved changes'):t('已保存 · 修订 ','Saved · revision ')+project.revision):t('新建视频工程','New video project'))),
   h('div',{className:'media-mode-switch','data-tour':'media-mode',role:'group','aria-label':t('编辑模式切换','Editor mode switch')},
    h('button',{type:'button',className:'media-mode-btn','data-director-mode':'director','aria-pressed':editorMode==='director',onClick:()=>setEditorMode('director')},t('导演台','Director')),
    h('button',{type:'button',className:'media-mode-btn','data-director-mode':'form','aria-pressed':editorMode==='form',onClick:()=>setEditorMode('form')},t('表单','Form')))),
  editorMode === 'director'
   ? h(MediaDirectorConsole,{engine,title,project,fields,setFields,durationText,setDurationText,setDurationTouched,durationValid,dirty,setDirty,setError,syncFields,fieldsOf,templates,lang,render,stale,job,running,ready:environment.ready,busy,start,perform,setNotice,setEditorTab,setExportReview,slideshowWarning,exportHint,controlId,t})
   : h('div',{className:'media-editor',style:{'--media-fields-width':fieldsSplit.size+'px','--media-inspector-width':inspectorSplit.size+'px'}},h('section',{className:'media-content-fields','data-dsh-card':''},h('h3',{'data-dsh-serif':''},t('模板与内容','Template and content')),h('div',{className:'media-field'},h('label', { htmlFor: controlId+'-template' }, t('模板', 'Template')),h('select', { id: controlId+'-template', disabled: running, value: fields.template, onChange: e => { setFields({ ...fields, template: e.target.value }); setDirty(true); } }, templates.map(row => h('option', { key: row.id, value: row.id }, lang === 'en' ? row.en : row.zh)))),
h('div',{className:'media-field'},h('label', { htmlFor: controlId+'-title' }, t('标题（最多 72 字符）', 'Title (up to 72 characters)')),h(W.Input, { id: controlId+'-title', value: fields.title, disabled: running, maxLength: 72, onChange: e => { setFields({ ...fields, title: e.target.value }); setDirty(true); } })),
h('div',{className:'media-field'},h('label', { htmlFor: controlId+'-body' }, t('正文（轮播时每行对应一页）', 'Body (one line per slideshow page)')),h('textarea', { id: controlId+'-body', value: fields.body, disabled: running, maxLength: 360, rows: 4, onChange: e => { setFields({ ...fields, body: e.target.value }); setDirty(true); } })),slideshowWarning ? h(W.Status,{tone:'warn'},slideshowWarning) : null,dirty?h('p',{className:'w-muted'},t('有未保存修改；切换工程前会提醒。','Unsaved changes. You will be asked before switching projects.')):project?h('p',{className:'w-muted'},t('已保存 · 修订 ','Saved · revision ')+project.revision):null,project && h(W.Button, { icon: 'close', disabled: running || !dirty, onClick: () => { syncFields(fieldsOf(project)); setDirty(false); setError(''); } }, t('取消修改', 'Discard changes'))),
```

</details>

**依据 6 · 源码核查**：[templates/panels/video.js:9-31](https://github.com/STARDUSTLC666/dsh-hyperframes/blob/17e55123d92416f7b6a7315135e9966d5cc15ad2/templates/panels/video.js#L9-L31)

本地拆分轮播，超范围时长回退。

<details>
<summary>查看原文（23行）</summary>

```text
function buildDirectorScenes(fields, project, t) {
  const duration = Number.isInteger(fields.duration) && fields.duration >= 3 && fields.duration <= 30 ? fields.duration : 8;
  const body = String(fields.body || '').trim();
  const rawLines = body.split('\n');
  const imageAssets = (project?.assets || []).filter(asset => asset.kind === 'image');
  const count = fields.template === 'slideshow' ? Math.max(imageAssets.length, 1) : 1;
  const scenes = [];
  const step = duration / count;
  for (let i = 0; i < count; i++) {
    const start = Number((i * step).toFixed(2));
    const end = i === count - 1 ? duration : Number(((i + 1) * step).toFixed(2));
    const text = count > 1 ? (rawLines[i] ?? '') : body;
    scenes.push({
      index: i,
      start,
      end,
      label: text.trim().slice(0, 18) || t('场景 ', 'Scene ') + (i + 1),
      caption: text,
      colorIndex: i % 4,
      imageAsset: imageAssets[i] || null,
    });
  }
  return { duration, rawLines, imageAssets, scenes };
```

</details>

**依据 7 · 源码核查**：[templates/panels/video.js:96-121](https://github.com/STARDUSTLC666/dsh-hyperframes/blob/17e55123d92416f7b6a7315135e9966d5cc15ad2/templates/panels/video.js#L96-L121)

拖动通过本地轨道位置更新 playhead。

<details>
<summary>查看原文（26行）</summary>

```text
  function scrubFromClientX(clientX) {
    const el = trackRef.current;
    if (!el || typeof el.getBoundingClientRect !== 'function') return;
    const rect = el.getBoundingClientRect();
    if (!rect || rect.width <= 0) return;
    const ratio = Math.max(0, Math.min(1, (clientX - rect.left) / rect.width));
    setPlayhead(Number((ratio * duration).toFixed(2)));
  }

  function onTrackPointerDown(event) {
    if (event.button !== undefined && event.button !== 0) return;
    setPlaying(false);
    setScrubbing(true);
    try { event.currentTarget.setPointerCapture?.(event.pointerId); } catch {}
    scrubFromClientX(event.clientX);
  }

  function onTrackPointerMove(event) {
    if (!scrubbing) return;
    scrubFromClientX(event.clientX);
  }

  function onTrackPointerEnd(event) {
    if (!scrubbing) return;
    setScrubbing(false);
    try { event.currentTarget.releasePointerCapture?.(event.pointerId); } catch {}
```

</details>

**依据 8 · 源码核查**：[templates/panels/video.js:158-193](https://github.com/STARDUSTLC666/dsh-hyperframes/blob/17e55123d92416f7b6a7315135e9966d5cc15ad2/templates/panels/video.js#L158-L193)

实时舞台以本地 DOM 拼装；已导出 MP4 是独立播放器。

<details>
<summary>查看原文（36行）</summary>

```text
          render ? h('div', { className: 'media-stage-view-pills' },
            h('button', { type: 'button', className: 'media-mini-pill', 'aria-pressed': stageView === 'monitor', onClick: () => setStageView('monitor') }, t('实时监看', 'Monitor')),
            h('button', { type: 'button', className: 'media-mini-pill', 'aria-pressed': stageView === 'mp4', onClick: () => setStageView('mp4') }, t('成片 MP4', 'MP4'))) : null),
        h('div', { className: 'media-stage-bezel' },
          render && stageView === 'mp4'
            ? h('div', { className: 'media-stage-video-wrap' },
                h('video', { key: render.id, controls: true, preload: 'metadata', width: videoWidth, height: videoHeight, src: urlFor(project, 'mp4', { render: render.id }), 'aria-label': t('已导出视频', 'Exported video') }))
            : h('div', {
                className: 'media-stage-frame',
                'data-format': fields.format,
                'data-template': fields.template,
                style: { aspectRatio: ratioCss },
              },
                activeScene?.imageAsset && project
                  ? h('img', {
                      className: 'media-stage-bg-img',
                      src: urlFor(project, 'asset', { asset: activeScene.imageAsset.id }),
                      alt: activeScene.imageAsset.name,
                    })
                  : null,
                h('div', { className: 'media-stage-grid', 'aria-hidden': 'true' }),
                h('div', { className: 'media-stage-frame-top' },
                  h('span', { className: 'media-stage-scene-tag' }, 'SCENE ' + String((activeScene?.index ?? 0) + 1).padStart(2, '0') + ' / ' + String(scenes.length).padStart(2, '0')),
                  h('span', { className: 'media-stage-engine-tag' }, title.toUpperCase() + (project ? ' · R' + project.revision : ' · DRAFT'))),
                h('div', {
                  className: 'media-stage-frame-body',
                  style: { transform: `translate3d(0, ${((0.5 - sceneProgress) * 4).toFixed(1)}px, 0)` },
                },
                  h('div', { className: 'media-stage-title', 'data-dsh-serif': '' }, fields.title.trim() || t('未命名视频工程', 'Untitled Video Project')),
                  h('p', { className: 'media-stage-caption', 'data-stage-active-line': '' }, activeScene?.caption || '')),
                h('div', { className: 'media-stage-progress-track', 'aria-hidden': 'true' },
                  h('div', { className: 'media-stage-progress-fill', style: { width: (progressRatio * 100).toFixed(2) + '%' } })))),
        h('div', { className: 'media-stage-footer' },
          h('span', { className: 'media-stage-status' },
            ready ? t('渲染引擎就绪', 'Renderer ready') : t('需在「环境」准备渲染器', 'Prepare renderer in Environment'),
            render ? ' · ' + (dirty ? t('成片基于已保存修订', 'MP4 from saved revision') : stale ? t('有新修改待重新导出', 'New edits pending export') : t('最新修订已导出', 'Latest revision exported')) : ''),
```

</details>

**依据 9 · 源码核查**：[templates/panels/video.js:394-399](https://github.com/STARDUSTLC666/dsh-hyperframes/blob/17e55123d92416f7b6a7315135e9966d5cc15ad2/templates/panels/video.js#L394-L399)

背景音频、视频仅作节奏轨标识。

```text
                className: 'media-pace-bar',
                'data-lit': idx <= activeLedIndex ? 'true' : 'false',
                style: { height: (38 + ((idx * 17 + rawLines.length * 11) % 52)) + '%' },
              }))),
            h('span', { className: 'media-pace-tag' },
              audioAsset ? '♪ ' + audioAsset.name : videoAsset ? '▣ ' + videoAsset.name : t('节拍同步 · 120 BPM', 'Sync · 120 BPM'))),
```

**依据 10 · 源码核查**：[templates/client.js:238-249](https://github.com/STARDUSTLC666/dsh-hyperframes/blob/17e55123d92416f7b6a7315135e9966d5cc15ad2/templates/client.js#L238-L249)

保存和其他操作错误报告并识别冲突。

<details>
<summary>查看原文（12行）</summary>

```text
            async function perform(fn) { if (busyRef.current)
                return; busyRef.current = true; setBusy(true); setError(''); setNotice(''); try {
                return await fn();
            }
            catch (e) {
                setError(e);
                setConflict(e.status === 409);
            }
            finally {
                busyRef.current = false;
                setBusy(false);
            } }
```

</details>

**依据 11 · 源码核查**：[templates/client.js:274-279](https://github.com/STARDUSTLC666/dsh-hyperframes/blob/17e55123d92416f7b6a7315135e9966d5cc15ad2/templates/client.js#L274-L279)

带修订保存和更新本地状态。

```text
                await refresh();
            }
            else
                await open(target); setDirty(false); setPending(null); }
            async function save() { const next = await api(project ? { action: 'update', id: project.id, revision: project.revision, fields } : { action: 'create', fields }); setProject(next); syncFields(fieldsOf(next)); setCreating(false); setDirty(false); setConflict(false); setNotice(t('工程已保存。', 'Project saved.')); await refresh(); return next; }
            async function upload(event) {
```

**依据 12 · 源码核查**：[templates/client.js:308-309](https://github.com/STARDUSTLC666/dsh-hyperframes/blob/17e55123d92416f7b6a7315135e9966d5cc15ad2/templates/client.js#L308-L309)

dirty 阻止启动，已保存修订进入 API。

```text
            async function start(action) { await perform(async () => { if (action !== 'prepare' && dirty)
                throw new Error(t('请先保存修改。', 'Save changes first.')); setJob(await api({ action, id: project?.id, revision: project?.revision })); }); }
```

**依据 13 · 源码核查**：[templates/panels/video.js:420-429](https://github.com/STARDUSTLC666/dsh-hyperframes/blob/17e55123d92416f7b6a7315135e9966d5cc15ad2/templates/panels/video.js#L420-L429)

Studio 门槛与独立页面，回放显示成片来源修订。

<details>
<summary>查看原文（10行）</summary>

```text
  return h('div', { className: 'media-preview-workspace', 'data-tour': 'media-preview' },
    h('div', { className: 'w-toolbar' },
      h(W.Button, { icon: 'play', disabled: !project || running || dirty || !ready, title: !ready ? t('先在“环境”页准备渲染工具。', 'Prepare the renderer in Environment first.') : undefined, onClick: () => start('preview') }, t('启动 Studio 预览', 'Start Studio preview')),
      h(W.Button, { icon: 'close', disabled: busy || !previewing, onClick: () => perform(async () => { await api({ action: 'cancel', job: job.id }); setNotice(t('已请求停止；正在关闭本次任务。', 'Stopping this job.')); }) }, t('停止预览', 'Stop preview')),
      previewing && job.url ? h('a', { className: 'w-button', href: job.url, target: '_blank', rel: 'noopener noreferrer' }, h(W.Icon, { name: 'external', size: 16 }), t('打开 Studio', 'Open Studio')) : null),
    render ? h('div', { className: 'media-player-wrap', 'data-dsh-card': '' }, h('video', { key: render.id, controls: true, preload: 'metadata', width: videoWidth, height: videoHeight, src: urlFor(project, 'mp4', { render: render.id }), 'aria-label': t('已导出视频', 'Exported video') })) :
      job?.state === 'running' ? h('div', { className: 'w-preview-empty media-empty-preview', 'data-dsh-card': '', style: { aspectRatio: ratio, width: fields.format === 'portrait' ? 'min(100%, 240px)' : fields.format === 'square' ? 'min(100%, 440px)' : 'min(100%, 960px)', maxHeight: 'none', minHeight: '0px', alignSelf: 'center' } }, h(W.Skeleton, { variant: 'card', label: t('正在准备预览或渲染视频…', 'Preparing preview or rendering video…'), style: { width: '100%', maxWidth: '380px' } }), h('p', { className: 'w-muted' }, t('任务运行中，完成后可在此播放 MP4。', 'Job in progress. Play the MP4 here once complete.'))) :
      h('div', { className: 'w-preview-empty media-empty-preview', 'data-dsh-card': '', style: { aspectRatio: ratio, width: fields.format === 'portrait' ? 'min(100%, 240px)' : fields.format === 'square' ? 'min(100%, 440px)' : 'min(100%, 960px)', maxHeight: 'none', minHeight: '0px', alignSelf: 'center' } }, h(W.Icon, { name: 'video', size: 32 }), h('strong', { 'data-dsh-serif': '' }, t('导出 MP4 后可在这里播放', 'Play the MP4 here after exporting')), h('p', { className: 'w-muted' }, t('Studio 预览会在单独页面打开。', 'Studio preview opens in a separate page.'))),
    h('p', { className: 'w-muted media-render-caption' }, render ? dirty ? t('此 MP4 反映已保存修订；当前编辑尚未保存。', 'This MP4 reflects a saved revision. Current edits are not saved.') : t('此 MP4 来自修订 ', 'This MP4 uses revision ') + render.revision + (stale ? t('，工程已有更新，请重新导出。', '; your project has newer changes. Export again.') : t('，请播放检查最终画面。', '. Play it to check the final output.')) : t('尚未导出本次修改。', 'No export for these changes yet.')),
    render ? h('a', { className: 'w-button', href: urlFor(project, 'mp4', { render: render.id, download: '1' }), download: '' }, h(W.Icon, { name: 'download', size: 16 }), t('下载这份 MP4', 'Download this MP4')) : null);
```

</details>

#### 缺口

- 无同任务审稿对照
  **影响**：无法估算重复制作收益
  **进一步探讨**：用同一素材做一次 CLI 和工作台审稿对照。

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 首次准备、安装与预览就绪分别由哪些信号确认？

**研究主题**：依赖、兼容与流程、工程质量与复用

#### 完整回答

准备任务先撤掉旧的 ready 标志并检查 FFmpeg 和 FFprobe，再用固定依赖清单调用 npm，禁用生命周期脚本，运行 CLI 核对版本。Chrome 可通过显式配置路径验证，未指定时有探测或获取分支。预览另选择 loopback 端口，只有探测到实际响应才给用户 URL；进程先退出或超时则不会宣称 ready。外部渲染依然在本机进程中执行，网络和机器资源取决于环境，不从命令旗标推断系统隔离性。多个调用通过实例内的任务保留和文件锁限制同时运行。

#### 证据与依据

**依据 1 · 源码核查**：[src/media-workbench.ts:184-212](https://github.com/STARDUSTLC666/dsh-hyperframes/blob/17e55123d92416f7b6a7315135e9966d5cc15ad2/src/media-workbench.ts#L184-L212)

异步预检前保留启动名额并绑定修订。

<details>
<summary>查看原文（29行）</summary>

```text
  async start(kind: MediaJob['kind'], id?: string, revision?: unknown): Promise<MediaJob> {
    if (this.disposed) throw new MediaError('插件已卸载，请重新加载。', 'PLUGIN_DISPOSED')
    const conflicts = (other: MediaJob['kind']) => other === kind || other === 'prepare' || kind === 'prepare'
    if ([...this.starting].some(conflicts) || [...this.jobs.values()].some(j => j.view.state === 'running' && conflicts(j.view.kind))) throw new MediaError('已有同类任务运行，请等待完成或明确取消。', 'JOB_CONFLICT', 409)
    // Reserve before asynchronous checks so competing requests cannot both start.
    this.starting.add(kind)
    try {
      if (kind !== 'prepare' && !(await this.environment()).ready) throw new MediaError('请先点击“准备渲染环境”，完成首次下载。', 'ENV_NOT_READY')
      const snapshot = kind === 'prepare' ? undefined : await this.store.snapshot(mediaId(id), revision)
      if (snapshot) projectSources(snapshot.project, this.engine)
      if (this.disposed) throw new MediaError('插件已卸载，请重新加载。', 'PLUGIN_DISPOSED')
      const job: RunningJob = {
        view: {
          id: randomUUID(),
          kind,
          projectId: snapshot?.project.id,
          revision: snapshot?.project.revision,
          state: 'running',
          stage: kind === 'prepare' ? '下载环境' : '准备修订快照',
          stageCode: kind === 'prepare' ? 'init' : 'snapshot',
          lines: [],
        },
        controller: new AbortController(),
      }
      if (this.jobs.size >= 30) { const old = [...this.jobs.values()].find(j => j.view.state !== 'running'); if (old) this.jobs.delete(old.view.id); else throw new MediaError('运行任务过多。', 'JOB_LIMIT') }
      this.jobs.set(job.view.id, job)
      void this.execute(job, snapshot)
      return structuredClone(job.view)
    } finally { this.starting.delete(kind) }
```

</details>

**依据 2 · 源码核查**：[src/media-workbench.ts:221-247](https://github.com/STARDUSTLC666/dsh-hyperframes/blob/17e55123d92416f7b6a7315135e9966d5cc15ad2/src/media-workbench.ts#L221-L247)

文件锁、两项诊断、固定依赖和浏览器检查。

<details>
<summary>查看原文（27行）</summary>

```text
    const timeout = setTimeout(() => { job.abortReason ??= 'timeout'; job.controller.abort() }, job.view.kind === 'preview' ? 30 * 60000 : 20 * 60000); timeout.unref()
    try {
      await this.store.init(); await mkdir(this.runtime, { recursive: true })
      const slot = join(this.store.root, 'workbench-slot'); await mkdir(slot, { recursive: true })
      unlock = await lockfile.lock(slot, { retries: 0, stale: 30000, update: 10000, onCompromised: () => { job.abortReason ??= 'lock-lost'; job.controller.abort() } })
      if (job.view.kind === 'prepare') {
        await unlink(join(this.runtime, 'ready.json')).catch(() => {})
        if (this.engine === 'hyperframes') {
          this.setStage(job, 'ffmpeg', '检查 FFmpeg'); await this.run(job, 'ffmpeg', ['-version'], this.runtime)
          this.setStage(job, 'ffprobe', '检查 FFprobe'); await this.run(job, 'ffprobe', ['-version'], this.runtime)
        }
        const dependencies = this.engine === 'hyperframes' ? { hyperframes: MEDIA_VERSIONS.hyperframes, gsap: MEDIA_VERSIONS.gsap } : { '@remotion/cli': MEDIA_VERSIONS.remotion, remotion: MEDIA_VERSIONS.remotion, react: '18.3.1', 'react-dom': '18.3.1' }
        await writeFile(join(this.runtime, 'package.json'), JSON.stringify({ private: true, dependencies }))
        this.setStage(job, 'install', '下载官方依赖')
        await this.run(job, process.execPath, [resolveNpmCli(), 'install', '--ignore-scripts', '--no-audit', '--no-fund', '--registry=https://registry.npmjs.org'], this.runtime)
        this.setStage(job, 'verify-cli', '检查官方环境')
        await this.run(job, process.execPath, [this.cli(), ...(this.engine === 'hyperframes' ? ['--version'] : ['versions'])], this.runtime)
        this.setStage(job, 'browser', '检查或下载 Chrome')
        let resolvedBrowser = ''
        if (this.engine === 'hyperframes') {
          const configured = this.explicitBrowserEnv()
          if (configured) {
            // An explicit operator path is validated before use, never downloaded over.
            resolvedBrowser = await this.browserFile(configured)
            job.view.lines.push(resolvedBrowser)
          } else {
            let available = ''
```

</details>

**依据 3 · 源码核查**：[src/media-workbench.ts:287-305](https://github.com/STARDUSTLC666/dsh-hyperframes/blob/17e55123d92416f7b6a7315135e9966d5cc15ad2/src/media-workbench.ts#L287-L305)

HTTP 响应探测后才公开预览地址。

<details>
<summary>查看原文（19行）</summary>

```text
        if (job.view.kind === 'preview') {
          const port = await freePort(), url = `http://127.0.0.1:${port}/`
          this.setStage(job, 'preview-start', '启动官方预览')
          const args = this.engine === 'hyperframes' ? ['preview', '.', '--port', String(port), '--no-open', '--foreground'] : ['studio', 'src/index.jsx', '--port', String(port), '--no-open', '--ipv4', '--disable-ask-ai']
          let exited = false
          const running = this.run(job, process.execPath, ['--require', join(dir, 'loopback.cjs'), this.cli(), ...args], dir).finally(() => { exited = true })
          // Poll the actual server; a chosen port or spawned process is not readiness.
          const poll = async () => {
            const ready = await waitForPreview(url, job.controller.signal, () => exited)
            if (ready) {
              job.view.url = this.engine === 'hyperframes' ? url + '#project/' + job.view.id : url
              this.setStage(job, 'preview-ready', '官方预览已就绪')
            } else if (!exited && !job.controller.signal.aborted) {
              job.abortReason ??= 'startup-timeout'
              job.controller.abort()
            }
          }
          await Promise.all([running, poll()])
        } else {
```

</details>

#### 缺口

- 特定宿主与浏览器组合没有实际运行
  **影响**：安装及预览兼容性未证
  **进一步探讨**：固定操作系统、PATH 和浏览器版本记录准备与预演结果。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 拿到渲染完成后，如何判断成片属于需要交付的版本？

**研究主题**：缺陷与关键质疑、功能与机制

#### 完整回答

导出任务先取工程修订快照和素材，结果用 job ID 和输入修订登记。如果继续编辑新修订，旧渲染仍可登记且不推进当前工程修订，所以应比对版本再交付。导出由 lint、固定参数的 24 fps 渲染和轻量文件检查组成，文件大小只允许 100 B 到 200 MiB 并检查 ftyp。FFprobe 在准备阶段检查可执行性，发布代码未对每段成片探音轨、时长或完整解码。最多保留五笔渲染，项目回退不能视为完整成片保留策略。 “工程 ZIP”每次读取当前已保存工程的修订，并在锁内要求该修订未被更新，后端没有按 render id 提取同版本 ZIP 的分支。若另选旧 MP4，文件可下载却与当前 ZIP 不同修订。预览区已有来源修订与陈旧提醒，因此交付前不仅要查出片记录，还需确认 ZIP 取到了同一份已保存修订。

#### 证据与依据

**依据 1 · 源码核查**：[src/media-workbench.ts:184-210](https://github.com/STARDUSTLC666/dsh-hyperframes/blob/17e55123d92416f7b6a7315135e9966d5cc15ad2/src/media-workbench.ts#L184-L210)

快照修订写入任务视图。

<details>
<summary>查看原文（27行）</summary>

```text
  async start(kind: MediaJob['kind'], id?: string, revision?: unknown): Promise<MediaJob> {
    if (this.disposed) throw new MediaError('插件已卸载，请重新加载。', 'PLUGIN_DISPOSED')
    const conflicts = (other: MediaJob['kind']) => other === kind || other === 'prepare' || kind === 'prepare'
    if ([...this.starting].some(conflicts) || [...this.jobs.values()].some(j => j.view.state === 'running' && conflicts(j.view.kind))) throw new MediaError('已有同类任务运行，请等待完成或明确取消。', 'JOB_CONFLICT', 409)
    // Reserve before asynchronous checks so competing requests cannot both start.
    this.starting.add(kind)
    try {
      if (kind !== 'prepare' && !(await this.environment()).ready) throw new MediaError('请先点击“准备渲染环境”，完成首次下载。', 'ENV_NOT_READY')
      const snapshot = kind === 'prepare' ? undefined : await this.store.snapshot(mediaId(id), revision)
      if (snapshot) projectSources(snapshot.project, this.engine)
      if (this.disposed) throw new MediaError('插件已卸载，请重新加载。', 'PLUGIN_DISPOSED')
      const job: RunningJob = {
        view: {
          id: randomUUID(),
          kind,
          projectId: snapshot?.project.id,
          revision: snapshot?.project.revision,
          state: 'running',
          stage: kind === 'prepare' ? '下载环境' : '准备修订快照',
          stageCode: kind === 'prepare' ? 'init' : 'snapshot',
          lines: [],
        },
        controller: new AbortController(),
      }
      if (this.jobs.size >= 30) { const old = [...this.jobs.values()].find(j => j.view.state !== 'running'); if (old) this.jobs.delete(old.view.id); else throw new MediaError('运行任务过多。', 'JOB_LIMIT') }
      this.jobs.set(job.view.id, job)
      void this.execute(job, snapshot)
```

</details>

**依据 2 · 源码核查**：[src/media-workbench.ts:306-331](https://github.com/STARDUSTLC666/dsh-hyperframes/blob/17e55123d92416f7b6a7315135e9966d5cc15ad2/src/media-workbench.ts#L306-L331)

只检查字节数和文件头；写入修订并清理旧渲染。

<details>
<summary>查看原文（26行）</summary>

```text
          if (this.engine === 'hyperframes') { this.setStage(job, 'lint', '检查合成'); await this.run(job, process.execPath, [this.cli(), 'lint', '.', '--json'], dir) }
          this.setStage(job, 'render', '渲染 MP4')
          const output = join(dir, 'final.mp4')
          const browserFile = await this.browserFile(JSON.parse(await readFile(join(this.runtime, 'ready.json'), 'utf8')).browserPath)
          const browserPath = browserFile.length >= 240 ? toNamespacedPath(browserFile) : browserFile
          const chromeMode = /^chrome-headless-shell(?:\.exe)?$/i.test(basename(browserFile)) ? 'headless-shell' : 'chrome-for-testing'
          const args = this.engine === 'hyperframes'
            ? ['render', '.', '--output', output, '--fps', '24', '--quality', 'draft', '--workers', '1', '--strict', '--no-best-effort', '--no-browser-gpu']
            : ['render', 'src/index.jsx', 'ManagedVideo', output, '--codec', 'h264', '--concurrency', String(remotionConcurrency()), '--browser-executable', browserPath, '--chrome-mode', chromeMode]
          await this.run(job, process.execPath, ['--require', join(dir, 'loopback.cjs'), this.cli(), ...args], dir, this.engine === 'hyperframes' ? { HYPERFRAMES_BROWSER_PATH: browserPath } : {})
          const bytes = (await stat(output)).size
          if (bytes < 100 || bytes > 200 * 1024 * 1024) throw new MediaError('MP4 输出为空或超过 200 MB，请检查运行记录。原工程已保留。', 'OUTPUT_INVALID')
          const handle = await open(output, 'r'), header = Buffer.alloc(12)
          try { await handle.read(header, 0, 12, 0) } finally { await handle.close() }
          if (header.toString('ascii', 4, 8) !== 'ftyp') throw new MediaError('渲染器输出不是 MP4 文件，原工程已保留。', 'OUTPUT_INVALID')
          job.controller.signal.throwIfAborted()
          let evictedIds: string[] = []
          await this.store.edit(p.id, undefined, current => {
            const next = [{ id: job.view.id, revision: p.revision, bytes, created: new Date().toISOString() }, ...current.renders]
            const kept = new Set(next.slice(0, 5).map(r => r.id))
            evictedIds = next.slice(5).map(r => r.id).filter(id => !kept.has(id))
            current.renders = next.slice(0, 5)
          }, false)
          job.view.output = job.view.id
          await this.pruneRunWorkdir(dir)
          for (const oldId of evictedIds) await this.safeRemoveRunDir(projectDir, oldId)
```

</details>

**依据 3 · 源码核查**：[src/media-workbench.ts:338-351](https://github.com/STARDUSTLC666/dsh-hyperframes/blob/17e55123d92416f7b6a7315135e9966d5cc15ad2/src/media-workbench.ts#L338-L351)

失败、取消与工程保留提示。

<details>
<summary>查看原文（14行）</summary>

```text
    } catch (e) {
      const message = (e as any)?.code === 'ELOCKED' ? '另一个 DSH 实例正在运行本插件任务，请等待完成或在那个实例中停止任务。' : errorMessage(e)
      const isUserCancel = job.controller.signal.aborted && (job.abortReason === 'user' || job.abortReason === 'dispose' || !job.abortReason)
      finalState = isUserCancel ? 'cancelled' : 'failed'
      finalStageCode = isUserCancel ? 'cancelled' : (job.abortReason || 'failed')
      finalStage = isUserCancel
        ? '已取消；工程已保留'
        : /^官方 .*命令未完成/.test(message)
          ? '官方任务未完成，请展开运行记录后重试。工程已保留。'
          : /spawn ffprobe ENOENT/.test(message)
            ? '未找到 FFprobe。请安装包含 FFmpeg 和 FFprobe 的完整工具包并加入 PATH，重启 DSH 后重新准备环境。工程已保留。'
            : /spawn ffmpeg ENOENT/.test(message)
              ? '未找到 FFmpeg，请安装并加入 PATH，重启 DSH 后重试。工程已保留。'
              : message
```

</details>

**依据 4 · 源码核查**：[src/media-workbench.ts:392-408](https://github.com/STARDUSTLC666/dsh-hyperframes/blob/17e55123d92416f7b6a7315135e9966d5cc15ad2/src/media-workbench.ts#L392-L408)

ZIP 从当前工程生成，而 MP4 依 render id 选择。

<details>
<summary>查看原文（17行）</summary>

```text
      if (request.method === 'GET') {
        const id = mediaId(url.searchParams.get('id')), p = await this.store.get(id), kind = url.searchParams.get('kind')
        if (kind === 'source') {
          const snapshot = await this.store.snapshot(id, p.revision), files: AsyncZippable = {}
          for (const [file, content] of Object.entries(projectSources(p, this.engine))) files[file] = [strToU8(content), { level: 6 }]
          for (const [file, bytes] of snapshot.assets) files['public/assets/' + file] = [bytes, { level: PRECOMPRESSED_ASSET_RE.test(file) ? 0 : 1 }]
          const bytes = await zipAsync(files)
          return new Response(bytes as any, { headers: { 'content-type': 'application/zip', 'content-disposition': `attachment; filename="${this.engine}-${id}.zip"`, 'cache-control': 'no-store', 'x-content-type-options': 'nosniff' } })
        }
        let file: string, type: string
        if (kind === 'asset') {
          const a = p.assets.find(a => a.id === mediaId(url.searchParams.get('asset'))); if (!a) throw new MediaError('素材不存在。', 'ASSET_NOT_FOUND')
          file = join(await this.store.path(id), 'assets', a.file); type = mime[a.file.split('.').at(-1) || ''] || 'application/octet-stream'
        } else if (kind === 'mp4') {
          const r = p.renders.find(r => r.id === mediaId(url.searchParams.get('render'))); if (!r) throw new MediaError('成品不存在。', 'RENDER_NOT_FOUND')
          file = join(await this.store.path(id), 'runs', r.id, 'final.mp4'); type = mime.mp4
        } else throw new MediaError('下载类型无效。', 'DOWNLOAD_INVALID')
```

</details>

**依据 5 · 源码核查**：[src/media-store.ts:345-348](https://github.com/STARDUSTLC666/dsh-hyperframes/blob/17e55123d92416f7b6a7315135e9966d5cc15ad2/src/media-store.ts#L345-L348)

在锁内读取快照并拒绝较旧修订。

```text
  async snapshot(id: string, revision: unknown): Promise<{ project: MediaProject; assets: Map<string, Buffer> }> {
    const dir = await this.path(id), unlock = await lockfile.lock(dir, { retries: { retries: 8, minTimeout: 30, maxTimeout: 60 } })
    try { const project = await this.get(id); if (project.revision !== revision) throw new MediaConflict('项目已更新，请保存并重新预览。'); const assets = new Map<string, Buffer>(); for (const a of project.assets) assets.set(a.file, await this.assetBytes(id, a)); return { project, assets } }
    finally { await unlock() }
```

**依据 6 · 源码核查**：[templates/panels/video.js:425-429](https://github.com/STARDUSTLC666/dsh-hyperframes/blob/17e55123d92416f7b6a7315135e9966d5cc15ad2/templates/panels/video.js#L425-L429)

回放时陈旧提示已存在。

```text
    render ? h('div', { className: 'media-player-wrap', 'data-dsh-card': '' }, h('video', { key: render.id, controls: true, preload: 'metadata', width: videoWidth, height: videoHeight, src: urlFor(project, 'mp4', { render: render.id }), 'aria-label': t('已导出视频', 'Exported video') })) :
      job?.state === 'running' ? h('div', { className: 'w-preview-empty media-empty-preview', 'data-dsh-card': '', style: { aspectRatio: ratio, width: fields.format === 'portrait' ? 'min(100%, 240px)' : fields.format === 'square' ? 'min(100%, 440px)' : 'min(100%, 960px)', maxHeight: 'none', minHeight: '0px', alignSelf: 'center' } }, h(W.Skeleton, { variant: 'card', label: t('正在准备预览或渲染视频…', 'Preparing preview or rendering video…'), style: { width: '100%', maxWidth: '380px' } }), h('p', { className: 'w-muted' }, t('任务运行中，完成后可在此播放 MP4。', 'Job in progress. Play the MP4 here once complete.'))) :
      h('div', { className: 'w-preview-empty media-empty-preview', 'data-dsh-card': '', style: { aspectRatio: ratio, width: fields.format === 'portrait' ? 'min(100%, 240px)' : fields.format === 'square' ? 'min(100%, 440px)' : 'min(100%, 960px)', maxHeight: 'none', minHeight: '0px', alignSelf: 'center' } }, h(W.Icon, { name: 'video', size: 32 }), h('strong', { 'data-dsh-serif': '' }, t('导出 MP4 后可在这里播放', 'Play the MP4 here after exporting')), h('p', { className: 'w-muted' }, t('Studio 预览会在单独页面打开。', 'Studio preview opens in a separate page.'))),
    h('p', { className: 'w-muted media-render-caption' }, render ? dirty ? t('此 MP4 反映已保存修订；当前编辑尚未保存。', 'This MP4 reflects a saved revision. Current edits are not saved.') : t('此 MP4 来自修订 ', 'This MP4 uses revision ') + render.revision + (stale ? t('，工程已有更新，请重新导出。', '; your project has newer changes. Export again.') : t('，请播放检查最终画面。', '. Play it to check the final output.')) : t('尚未导出本次修改。', 'No export for these changes yet.')),
    render ? h('a', { className: 'w-button', href: urlFor(project, 'mp4', { render: render.id, download: '1' }), download: '' }, h(W.Icon, { name: 'download', size: 16 }), t('下载这份 MP4', 'Download this MP4')) : null);
```

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 归档、系统回收站与常规退出会影响哪些资产？

**研究主题**：效果与总成本、采用判断、工程质量与复用

#### 完整回答

初次需预留依赖下载和渲染环境排障时间，持续消耗本机磁盘和计算。一旦更换工具，可先导出工程包和最终 MP4。归档与送回收站在 UI 中二次确认；归档列表的恢复按钮一次点击就送 confirmed:true，没有额外确认弹窗。后端两者都检查确认、修订、工作锁；恢复还检查当前 30 个工程上限与目标目录冲突。冲突时关闭预演或取消任务，必要时先保存并刷新。系统回收站是依赖平台的退出途径，新版增加恢复操作不意味着所有已删除项目可从插件内恢复。正式资产应在尝试清除前另存；试用仅用非关键素材，确认播放和修订再推广。

#### 证据与依据

**依据 1 · 作者声明**：[README.md:48-64](https://github.com/STARDUSTLC666/dsh-hyperframes/blob/17e55123d92416f7b6a7315135e9966d5cc15ad2/README.md#L48-L64)

作者说明备份、恢复和 PATH 条件。

<details>
<summary>查看原文（17行）</summary>

```text
## 开始使用

1. **新建或打开工程**：从左侧栏打开 HyperFrames，默认进入 **OP-DSH 实体导演台**（右上角随时切回「表单」视图）。
2. **调参与擦洗分镜**：选择画幅、模板与 3–30s 时长，展开「分镜脚本」逐行编辑字幕；点 `▶ 播放` 或拖动 `画面轨 / 字幕轨 / 节奏轨` 实时预演。
3. **整理素材**：保存工程后在「素材」页上传图片/音频/背景视频并调整轮播顺序，原文件保持不变。
4. **环境与 Studio 预览**：首次在「环境」页一键准备官方渲染器，随后启动官方 Studio 检查实际动效。
5. **导出 MP4 与备份**：核对摘要后渲染高清 MP4，直接在监看屏回放下载，工程库支持检索、排序与归档恢复。

### 常用对话示例

> 制作一个 HTML 产品介绍视频，先确认文案与结构，再预览和导出 MP4。

## 开始前要知道

- 首次使用需在「环境」页显式准备官方渲染环境；工程修改后需重新导出成片。
- **技能与环境版本**：内置技能与受管理渲染器固定为 `0.9.77`（9 个当前技能 + 14 个兼容名称，含视频反推与风格采样）；插件更新不会改写已有用户工程及其依赖。
- 若桌面端已装 Node/npm 仍提示缺失，请检查启动 `PATH`（macOS Homebrew 常见 `/opt/homebrew/bin` 或 `/usr/local/bin`）后重启 DSH；详见 [使用说明](docs/USAGE.md) 与 [技能同步](docs/SKILL-SYNC.md)。
```

</details>

**依据 2 · 源码核查**：[src/media-workbench.ts:474-498](https://github.com/STARDUSTLC666/dsh-hyperframes/blob/17e55123d92416f7b6a7315135e9966d5cc15ad2/src/media-workbench.ts#L474-L498)

确认与跨进程工作台锁。

<details>
<summary>查看原文（25行）</summary>

```text
          case 'archive': case 'restore': {
            if (v.confirmed !== true) throw new MediaError('请明确确认归档或恢复。', 'CONFIRM_REQUIRED')
            // The same slot covers jobs from another DSH process, so a project
            // cannot move while its render or preview still writes into it.
            const slot = join(this.store.root, 'workbench-slot'); await this.store.init(); await mkdir(slot, { recursive: true })
            const unlock = await lockfile.lock(slot, { retries: 0, stale: 30000, update: 10000 }).catch(error => {
              if (error.code === 'ELOCKED') throw new MediaConflict('已有预览或渲染正在运行，请先关闭预览或取消渲染，再归档或恢复工程。')
              throw error
            })
            try { value = await this.store.archive(mediaId(v.id), v.revision, v.action === 'restore') } finally { await unlock() }
            break
          }
          case 'trash': {
            if (v.confirmed !== true) throw new MediaError('请明确确认移入系统回收站。', 'CONFIRM_REQUIRED')
            const id = mediaId(v.id)
            const archived = v.archived !== false
            if ([...this.jobs.values()].some(j => j.view.state === 'running' && (j.view.kind === 'prepare' || j.view.projectId === id))) {
              throw new MediaConflict('已有预览或渲染正在运行，请先关闭预览或取消渲染，再移入系统回收站。')
            }
            const slot = join(this.store.root, 'workbench-slot'); await this.store.init(); await mkdir(slot, { recursive: true })
            const unlock = await lockfile.lock(slot, { retries: 0, stale: 30000, update: 10000 }).catch(error => {
              if (error.code === 'ELOCKED') throw new MediaConflict('已有预览或渲染正在运行，请先关闭预览或取消渲染，再移入系统回收站。')
              throw error
            })
            try { value = await this.store.trash(id, v.revision, archived) } finally { await unlock() }
```

</details>

**依据 3 · 源码核查**：[src/media-workbench.ts:501-525](https://github.com/STARDUSTLC666/dsh-hyperframes/blob/17e55123d92416f7b6a7315135e9966d5cc15ad2/src/media-workbench.ts#L501-L525)

批量清理同样要求确认与任务静止。

<details>
<summary>查看原文（25行）</summary>

```text
          case 'trashArchived': {
            if (v.confirmed !== true) throw new MediaError('请明确确认清空已归档工程。', 'CONFIRM_REQUIRED')
            if ([...this.jobs.values()].some(j => j.view.state === 'running')) {
              throw new MediaConflict('已有预览或渲染正在运行，请先关闭预览或取消渲染，再清空已归档工程。')
            }
            const slot = join(this.store.root, 'workbench-slot'); await this.store.init(); await mkdir(slot, { recursive: true })
            const unlock = await lockfile.lock(slot, { retries: 0, stale: 30000, update: 10000 }).catch(error => {
              if (error.code === 'ELOCKED') throw new MediaConflict('已有预览或渲染正在运行，请先关闭预览或取消渲染，再清空已归档工程。')
              throw error
            })
            try { value = await this.store.trashArchived() } finally { await unlock() }
            break
          }
          case 'trashCorrupted': {
            if (v.confirmed !== true) throw new MediaError('请明确确认清理损坏工程目录。', 'CONFIRM_REQUIRED')
            if (v.items !== undefined && !Array.isArray(v.items)) throw new MediaError('损坏工程列表格式无效。', 'BAD_REQUEST')
            if ([...this.jobs.values()].some(j => j.view.state === 'running')) {
              throw new MediaConflict('已有预览或渲染正在运行，请先关闭预览或取消渲染，再清理损坏工程目录。')
            }
            const slot = join(this.store.root, 'workbench-slot'); await this.store.init(); await mkdir(slot, { recursive: true })
            const unlock = await lockfile.lock(slot, { retries: 0, stale: 30000, update: 10000 }).catch(error => {
              if (error.code === 'ELOCKED') throw new MediaConflict('已有预览或渲染正在运行，请先关闭预览或取消渲染，再清理损坏工程目录。')
              throw error
            })
            try { value = await this.store.trashCorrupted(v.items) } finally { await unlock() }
```

</details>

**依据 4 · 源码核查**：[templates/client.js:312-318](https://github.com/STARDUSTLC666/dsh-hyperframes/blob/17e55123d92416f7b6a7315135e9966d5cc15ad2/templates/client.js#L312-L318)

确认后归档 API 路径。

```text
                try {
                    await api({ action: 'archive', id: target.id, revision: target.revision, confirmed: true });
                } catch (e) {
                    if (e?.status === 404 || e?.code === 'PROJECT_NOT_FOUND') {
                        setArchiveReview(false); setArchiveTarget(null);
                        if (project?.id === target.id) { setProject(null); setCreating(false); setDirty(false); }
                        await refresh().catch(() => {});
```

**依据 5 · 源码核查**：[templates/client.js:528-530](https://github.com/STARDUSTLC666/dsh-hyperframes/blob/17e55123d92416f7b6a7315135e9966d5cc15ad2/templates/client.js#L528-L530)

归档明确使用确认弹窗。

```text
 (archiveTarget || (project && archiveReview)) ? h(W.Dialog,{className:'dmw media-dialog',title:t('归档此工程','Archive this project'),closeLabel:t('取消归档','Cancel archive'),busy:busy || activeJob,onClose:()=>{setArchiveReview(false);setArchiveTarget(null);}},h('p', null, t('归档后将从当前项目列表移走；工程、上传素材和已导出 MP4 全部保留，可随时恢复。未保存修改需先处理。', 'Archiving removes this project from the active list. The project, uploaded media and exported MP4s are preserved and can be restored. Save or discard pending edits first.')),
h('div', { className: 'w-toolbar' }, h(W.Button, { variant: 'primary', icon: 'folder', disabled: busy || dirty || activeJob, onClick: () => perform(() => archiveProject(archiveTarget || project)) }, t('确认归档', 'Confirm archive')), h(W.Button, { disabled: busy, onClick: () => {setArchiveReview(false);setArchiveTarget(null);} }, t('取消归档', 'Cancel archive')))) : null,
 trashTarget ? h(W.Dialog,{className:'dmw media-dialog',title:t('移入系统回收站','Move project to Recycle Bin'),closeLabel:t('取消','Cancel'),busy:busy || activeJob,onClose:()=>setTrashTarget(null)},
```

**依据 6 · 源码核查**：[templates/client.js:491-492](https://github.com/STARDUSTLC666/dsh-hyperframes/blob/17e55123d92416f7b6a7315135e9966d5cc15ad2/templates/client.js#L491-L492)

恢复按钮直接发送 confirmed:true。

```text
 !project && !creating ? libraryTab === 'environment' ? h(MediaEnvironment,{engine,environment,activeJob,job,busy,start,t}) : libraryTab === 'archives' ? archived.length ? h('section',{className:'media-project-list'},h('div', { className: 'bar', style: { justifyContent: 'space-between' } }, h('p', { className: 'muted', style: { margin: 0 } }, t('归档保留素材与成品，不占当前 30 个工程名额。恢复后可以继续编辑。', 'Archives retain media and output, freeing an active project slot. Restore to edit again.')), h(W.Button, { variant: 'danger', icon: 'trash', disabled: busy || dirty || activeJob, onClick: () => { setError(''); setClearArchivedDialog(true); } }, t('清空已归档（全部移入回收站）', 'Clear archived (Recycle Bin)'))),
h(ProjectLibrary,{items:archived,scope:'archives',language:lang,t,searchHint:t('搜索归档工程','Search archived projects'),searchText:p=>[p.title,p.body,p.template].join(' '),updatedAt:p=>p.updated,renderItem:p=>h('div', { className: 'bar dsh-row', 'data-dsh-row': '', 'data-dsh-card': '', key: p.id }, h('strong', { 'data-dsh-serif': '' }, p.title), h('div', { className: 'dsh-row-actions', 'data-window-drag-exclude': '' }, h(W.Button, { icon: 'reply', disabled: busy || dirty || activeJob, onClick: () => perform(async () => { try { await api({ action: 'restore', id: p.id, revision: p.revision, confirmed: true }); } catch (e) { if (e?.status === 404 || e?.code === 'PROJECT_NOT_FOUND') await refresh().catch(() => {}); throw e; } await refresh(); await open(p.id); setNotice(t('工程已恢复。', 'Project restored.')); }) }, t('恢复工程', 'Restore project')), h(W.Button, { variant: 'danger', icon: 'trash', disabled: busy || dirty || activeJob, onClick: () => setTrashTarget({ project: p, archived: true }) }, t('移入回收站', 'Move to Recycle Bin'))))})) : h(W.Empty,{title:t('没有归档工程','No archived projects'),icon:'folder'}) : projects.length ? h('div',{className:'media-project-list','data-tour':'media-projects'},h(ProjectLibrary,{items:projects,language:lang,t,searchHint:t('搜索标题、正文或模板','Search titles, text or templates'),searchText:p=>[p.title,p.body,p.template,templates.find(row=>row.id===p.template)?.[lang==='en'?'en':'zh']].join(' '),updatedAt:p=>p.updated,renderItem:p=>h(W.Row,{key:p.id,title:p.title,disabled:running,meta:p.duration+t(' 秒 · 修订 ',' sec · revision ')+p.revision,description:(templates.find(row=>row.id===p.template)?.[lang==='en'?'en':'zh'] || p.template),actions:h(React.Fragment,null,h(W.Button,{size:'sm',icon:'edit',disabled:running,onClick:()=>{setEditorTab('content');navigate(p.id);}},t('编辑','Open')),h(W.Button,{size:'sm',variant:'ghost',icon:'folder',disabled:busy||dirty||activeJob,onClick:()=>setArchiveTarget(p)},t('归档','Archive')),h(W.Button,{size:'sm',variant:'ghost',icon:'trash',disabled:busy||dirty||activeJob,onClick:()=>setTrashTarget({project:p,archived:false})},t('移入回收站','Trash'))),onClick:()=>{setEditorTab('content');navigate(p.id);}})})) : h(W.Empty,{title:t('还没有视频工程','No video projects yet'),icon:'video',action:h(W.Button,{variant:'primary',icon:'plus',disabled:running,onClick:()=>navigate('new')},t('新建视频','New video'))},t('点击“新建视频”，选择模板并保存。环境可以稍后准备。','Choose New video, select a template and save. The renderer can be prepared later.')) :
```

**依据 7 · 源码核查**：[src/media-store.ts:129-146](https://github.com/STARDUSTLC666/dsh-hyperframes/blob/17e55123d92416f7b6a7315135e9966d5cc15ad2/src/media-store.ts#L129-L146)

移动目录持锁、验证目标和恢复上限。

<details>
<summary>查看原文（18行）</summary>

```text
  async archive(id: string, revision: unknown, restore = false): Promise<MediaProject> {
    await this.init()
    const unlock = await lockfile.lock(join(this.root, 'projects'), { retries: { retries: 8, minTimeout: 30, maxTimeout: 60 } })
    let release: (() => Promise<void>) | undefined
    try {
      const source = await this.path(id, restore)
      release = await lockfile.lock(source, { retries: { retries: 8, minTimeout: 30, maxTimeout: 60 } })
      const p = await this.get(id, restore)
      if (revision !== p.revision) throw new MediaConflict('工程已更新，请重新读取后再归档或恢复。')
      if (restore && (await this.list()).length >= 30) throw new MediaConflict('当前项目已达 30 个，请先归档其他项目再恢复。')
      const folder = join(this.root, restore ? 'projects' : 'archives')
      await mkdir(folder, { recursive: true }); await this.checkPath(folder)
      const target = join(folder, mediaId(id))
      if (await lstat(target).then(() => true, error => { if (error.code === 'ENOENT') return false; throw error })) throw new MediaError('目标已有同编号工程，已保留两份文件，请先备份检查。', 'PROJECT_EXISTS')
      await rename(source, target)
      return p
    } finally { if (release) await release(); await unlock() }
  }
```

</details>

#### 缺口

- 跨平台系统回收站和恢复行为未验证
  **影响**：用户仍需独立备份
  **进一步探讨**：以测试项目核对导出包、移入系统回收站和恢复操作。

<a id="research-q05"></a>

<a id="detail-section-15"></a>

### Q05 · 怎样验证导出前的修订对照与媒体诊断是否值得增加？

**研究主题**：新假设与验证

#### 完整回答

在既有成片来源修订和过期提示基础上，可以验证导出组合前将已保存工程 ZIP 修订、成片修订与媒体诊断并列的设计。当前 ZIP 按最新工程生成，选择历史 MP4 时不一定成对。未来对照包含旧渲染、错误音轨、缺失字幕、正常结果四类任务，检查误交不同修订、漏判媒体瑕疵与额外等待时间。若既有提示已足以降低错交且新增探测拖慢流程，则无需强化。

#### 证据与依据

**依据 1 · 源码核查**：[src/media-workbench.ts:305-329](https://github.com/STARDUSTLC666/dsh-hyperframes/blob/17e55123d92416f7b6a7315135e9966d5cc15ad2/src/media-workbench.ts#L305-L329)

后端保留输出来源修订，未进行最终流诊断。

<details>
<summary>查看原文（25行）</summary>

```text
        } else {
          if (this.engine === 'hyperframes') { this.setStage(job, 'lint', '检查合成'); await this.run(job, process.execPath, [this.cli(), 'lint', '.', '--json'], dir) }
          this.setStage(job, 'render', '渲染 MP4')
          const output = join(dir, 'final.mp4')
          const browserFile = await this.browserFile(JSON.parse(await readFile(join(this.runtime, 'ready.json'), 'utf8')).browserPath)
          const browserPath = browserFile.length >= 240 ? toNamespacedPath(browserFile) : browserFile
          const chromeMode = /^chrome-headless-shell(?:\.exe)?$/i.test(basename(browserFile)) ? 'headless-shell' : 'chrome-for-testing'
          const args = this.engine === 'hyperframes'
            ? ['render', '.', '--output', output, '--fps', '24', '--quality', 'draft', '--workers', '1', '--strict', '--no-best-effort', '--no-browser-gpu']
            : ['render', 'src/index.jsx', 'ManagedVideo', output, '--codec', 'h264', '--concurrency', String(remotionConcurrency()), '--browser-executable', browserPath, '--chrome-mode', chromeMode]
          await this.run(job, process.execPath, ['--require', join(dir, 'loopback.cjs'), this.cli(), ...args], dir, this.engine === 'hyperframes' ? { HYPERFRAMES_BROWSER_PATH: browserPath } : {})
          const bytes = (await stat(output)).size
          if (bytes < 100 || bytes > 200 * 1024 * 1024) throw new MediaError('MP4 输出为空或超过 200 MB，请检查运行记录。原工程已保留。', 'OUTPUT_INVALID')
          const handle = await open(output, 'r'), header = Buffer.alloc(12)
          try { await handle.read(header, 0, 12, 0) } finally { await handle.close() }
          if (header.toString('ascii', 4, 8) !== 'ftyp') throw new MediaError('渲染器输出不是 MP4 文件，原工程已保留。', 'OUTPUT_INVALID')
          job.controller.signal.throwIfAborted()
          let evictedIds: string[] = []
          await this.store.edit(p.id, undefined, current => {
            const next = [{ id: job.view.id, revision: p.revision, bytes, created: new Date().toISOString() }, ...current.renders]
            const kept = new Set(next.slice(0, 5).map(r => r.id))
            evictedIds = next.slice(5).map(r => r.id).filter(id => !kept.has(id))
            current.renders = next.slice(0, 5)
          }, false)
          job.view.output = job.view.id
```

</details>

**依据 2 · 作者声明**：[README.md:49-54](https://github.com/STARDUSTLC666/dsh-hyperframes/blob/17e55123d92416f7b6a7315135e9966d5cc15ad2/README.md#L49-L54)

回放和下载入口由作者说明。

```text

1. **新建或打开工程**：从左侧栏打开 HyperFrames，默认进入 **OP-DSH 实体导演台**（右上角随时切回「表单」视图）。
2. **调参与擦洗分镜**：选择画幅、模板与 3–30s 时长，展开「分镜脚本」逐行编辑字幕；点 `▶ 播放` 或拖动 `画面轨 / 字幕轨 / 节奏轨` 实时预演。
3. **整理素材**：保存工程后在「素材」页上传图片/音频/背景视频并调整轮播顺序，原文件保持不变。
4. **环境与 Studio 预览**：首次在「环境」页一键准备官方渲染器，随后启动官方 Studio 检查实际动效。
5. **导出 MP4 与备份**：核对摘要后渲染高清 MP4，直接在监看屏回放下载，工程库支持检索、排序与归档恢复。
```

**依据 3 · 源码核查**：[src/media-workbench.ts:392-408](https://github.com/STARDUSTLC666/dsh-hyperframes/blob/17e55123d92416f7b6a7315135e9966d5cc15ad2/src/media-workbench.ts#L392-L408)

ZIP 与旧 MP4 按不同方式选择版本。

<details>
<summary>查看原文（17行）</summary>

```text
      if (request.method === 'GET') {
        const id = mediaId(url.searchParams.get('id')), p = await this.store.get(id), kind = url.searchParams.get('kind')
        if (kind === 'source') {
          const snapshot = await this.store.snapshot(id, p.revision), files: AsyncZippable = {}
          for (const [file, content] of Object.entries(projectSources(p, this.engine))) files[file] = [strToU8(content), { level: 6 }]
          for (const [file, bytes] of snapshot.assets) files['public/assets/' + file] = [bytes, { level: PRECOMPRESSED_ASSET_RE.test(file) ? 0 : 1 }]
          const bytes = await zipAsync(files)
          return new Response(bytes as any, { headers: { 'content-type': 'application/zip', 'content-disposition': `attachment; filename="${this.engine}-${id}.zip"`, 'cache-control': 'no-store', 'x-content-type-options': 'nosniff' } })
        }
        let file: string, type: string
        if (kind === 'asset') {
          const a = p.assets.find(a => a.id === mediaId(url.searchParams.get('asset'))); if (!a) throw new MediaError('素材不存在。', 'ASSET_NOT_FOUND')
          file = join(await this.store.path(id), 'assets', a.file); type = mime[a.file.split('.').at(-1) || ''] || 'application/octet-stream'
        } else if (kind === 'mp4') {
          const r = p.renders.find(r => r.id === mediaId(url.searchParams.get('render'))); if (!r) throw new MediaError('成品不存在。', 'RENDER_NOT_FOUND')
          file = join(await this.store.path(id), 'runs', r.id, 'final.mp4'); type = mime.mp4
        } else throw new MediaError('下载类型无效。', 'DOWNLOAD_INVALID')
```

</details>

**依据 4 · 源码核查**：[templates/panels/video.js:425-429](https://github.com/STARDUSTLC666/dsh-hyperframes/blob/17e55123d92416f7b6a7315135e9966d5cc15ad2/templates/panels/video.js#L425-L429)

已有来源修订和过期提示是对照基线。

```text
    render ? h('div', { className: 'media-player-wrap', 'data-dsh-card': '' }, h('video', { key: render.id, controls: true, preload: 'metadata', width: videoWidth, height: videoHeight, src: urlFor(project, 'mp4', { render: render.id }), 'aria-label': t('已导出视频', 'Exported video') })) :
      job?.state === 'running' ? h('div', { className: 'w-preview-empty media-empty-preview', 'data-dsh-card': '', style: { aspectRatio: ratio, width: fields.format === 'portrait' ? 'min(100%, 240px)' : fields.format === 'square' ? 'min(100%, 440px)' : 'min(100%, 960px)', maxHeight: 'none', minHeight: '0px', alignSelf: 'center' } }, h(W.Skeleton, { variant: 'card', label: t('正在准备预览或渲染视频…', 'Preparing preview or rendering video…'), style: { width: '100%', maxWidth: '380px' } }), h('p', { className: 'w-muted' }, t('任务运行中，完成后可在此播放 MP4。', 'Job in progress. Play the MP4 here once complete.'))) :
      h('div', { className: 'w-preview-empty media-empty-preview', 'data-dsh-card': '', style: { aspectRatio: ratio, width: fields.format === 'portrait' ? 'min(100%, 240px)' : fields.format === 'square' ? 'min(100%, 440px)' : 'min(100%, 960px)', maxHeight: 'none', minHeight: '0px', alignSelf: 'center' } }, h(W.Icon, { name: 'video', size: 32 }), h('strong', { 'data-dsh-serif': '' }, t('导出 MP4 后可在这里播放', 'Play the MP4 here after exporting')), h('p', { className: 'w-muted' }, t('Studio 预览会在单独页面打开。', 'Studio preview opens in a separate page.'))),
    h('p', { className: 'w-muted media-render-caption' }, render ? dirty ? t('此 MP4 反映已保存修订；当前编辑尚未保存。', 'This MP4 reflects a saved revision. Current edits are not saved.') : t('此 MP4 来自修订 ', 'This MP4 uses revision ') + render.revision + (stale ? t('，工程已有更新，请重新导出。', '; your project has newer changes. Export again.') : t('，请播放检查最终画面。', '. Play it to check the final output.')) : t('尚未导出本次修改。', 'No export for these changes yet.')),
    render ? h('a', { className: 'w-button', href: urlFor(project, 'mp4', { render: render.id, download: '1' }), download: '' }, h(W.Icon, { name: 'download', size: 16 }), t('下载这份 MP4', 'Download this MP4')) : null);
```

[返回分类](../../views/categories/CONTENT-CREATION.md) · [返回首页](../../../README.md)
