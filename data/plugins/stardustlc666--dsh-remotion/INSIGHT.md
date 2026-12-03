# DSH Remotion

[返回分类](../../views/categories/CONTENT-CREATION.md) · [返回首页](../../../README.md)

源码版本：[2a1772e](https://github.com/STARDUSTLC666/dsh-remotion/tree/2a1772ee78cf39569ec60dbf24bd154f52a05def)

<!-- BEGIN META -->
[![GitHub ★ 46](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=46&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/STARDUSTLC666/dsh-remotion) [![npm 30d 21,551](https://img.shields.io/static/v1?label=npm+30d&message=21%2C551&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-remotion) [![最新发布 2026-11-28](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-28&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-remotion)
<!-- END META -->

> **功能**：在 DeepSeek Harness 中使用 Remotion 技能和视频工作台，管理模板工程、分镜和素材，预览并导出 MP4。

> **亮点**：[Q01](#research-q01) 把分镜与正式 Studio 预览放到同一条制作流程中；[Q02](#research-q02) 把 MP4 绑定到保存修订和工程目录。

> **主要限制**：[Q01](#research-q01) 的本地监看无法替代正式渲染验收；[Q04](#research-q04) 的源码包随当前修订变化，不能默认与某个历史成品配对。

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
  - [Q01 · 导演台快速预览与官方 Studio 各显示什么？](#detail-section-11)
  - [Q02 · 输出怎样绑定保存修订，取消或归档如何保护原工程？](#detail-section-12)
  - [Q03 · 首次渲染环境和范围下载分别要承担什么代价？](#detail-section-13)
  - [Q04 · 怎样试用并确认交付的视频和工程备份对应？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：制作短片的 DSH 用户可在同一个工作台保存模板工程、核对分镜，再交付视频和可编辑工程。

可直接使用 Remotion 命令与 React 工程，编辑自由度更高；受管工作台把模板编辑、素材和产物收在宿主中。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 导演台分镜 | 调整和浏览当前模板场景 | 以当前编辑字段预演，需另开正式预览 |
| 官方 Studio | 播放受管工程 | 依赖浏览器和准备成功的 CLI |
| MP4 导出 | 保存可交付成品 | 按编辑修订保存任务快照 |
| 工程备份 | 下载可继续编辑的源码及素材 | 按当前保存修订打包 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| 兼容 DSH 与 Node | 必需 | 加载宿主及工作台 | 按声明选隔离 profile |
| npm 与官方浏览器 | 首次准备及正式渲染必需 | 获取 CLI、启动 Studio 和编码 | 检查准备日志或可用浏览器路径 |
| 项目素材与许可 | 按任务所需 | 生成可分发短片 | 保留或替换成可用素材 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 建工程 | 操作者选模板并保存素材和文字 | 修订可读，预览前修正溢出 |
| 准备与预览 | 宿主显式准备 CLI 和浏览器并起 Studio | 回环服务就绪后核画幅和分镜 |
| 交付 | 操作者按同修订验收 MP4、保留工程备份 | 核对输出日志、成品修订与播放结果 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次 | npm 下载、浏览器和磁盘 | 准备环境及验证模板 | 时间和资源实测未知 |
| 持续 | 本地渲染处理器及磁盘 | 按迭代验收试听和错版 | 额外模型费用依使用方式 |
| 失败恢复 | 临时目录与可能再渲染 | 看日志、重启和核对原修订 | 硬退出后恢复未验证 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 出片 | 官方 CLI + 源文件与素材快照 | 视频主观质量与跨平台表现 |
| 当前工程退出 | 包含可编辑源码和资产的备份 | 历史产物和当前源码是否同修订 |
| 播放时定位 | 支持单段范围的文件流 | 大文件场景端到端内存与吞吐 |

> **思考**：[Q01](#research-q01) 的本地监看无法替代正式渲染验收；[Q04](#research-q04) 的源码包随当前修订变化，不能默认与某个历史成品配对。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01) 把分镜与正式 Studio 预览放到同一条制作流程中；[Q02](#research-q02) 把 MP4 绑定到保存修订和工程目录。

[Q02](#research-q02) 同一锁把任务与项目归档互斥，输出清单保存起始修订。[Q03](#research-q03) 对 MP4 采用区间读取，源码备份仍有独立的内存预算。

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q01](#research-q01) 的本地监看无法替代正式渲染验收；[Q04](#research-q04) 的源码包随当前修订变化，不能默认与某个历史成品配对。

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q04](#research-q04) 用公开素材试做短样，保留生成 MP4 前同修订的工程包，再比较播放结果。故障时将原工程移到可用的官方环境。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

源码支持模板、修订与渲染接线；最终视听效果和成对交付设想缺少运行证据。

- 已检查：作者 README、包清单、源码路径 README.md、cordis.patch.yml、package.json、scripts/build-client.mjs、src/index.ts、src/media-store.ts、src/media-templates.ts、src/media-workbench.ts、templates/panels/video.js 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：核查模板和导演台、宿主技能及工具、正式预览、导出、删除互斥和 HTTP 文件流。未执行任何目标任务。
- 下一步：用保存后的短片工程，对照有字节区间的 MP4 下载、同修订源码回看和跨进程取消后原工程状态。

**分析版本**

- **仓库**：[STARDUSTLC666/dsh-remotion](https://github.com/STARDUSTLC666/dsh-remotion)
- **版本号**：0.13.8（[固定提交 2a1772e](https://github.com/STARDUSTLC666/dsh-remotion/tree/2a1772ee78cf39569ec60dbf24bd154f52a05def)）
- **版本日期**：2026-12-03（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q04](#research-q04) 提议把 MP4 与同修订源码、素材及环境信息作为一次成对交付，价值尚待对照。

用保存后的短片工程，对照有字节区间的 MP4 下载、同修订源码回看和跨进程取消后原工程状态。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .mjs | source | 13 | 1151 | 1006 | 114 | — |
| .mjs | test | 20 | 2645 | 2445 | 60 | — |
| .md | source | 192 | 20544 | — | — | 113366 |
| .js | source | 14 | 15386 | 14470 | 379 | — |
| .tsx | source | 8 | 1244 | 1172 | 20 | — |
| .ts | source | 17 | 2056 | 1888 | 102 | — |

</details>

**活跃度**

[![近30天新建 1](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=1&color=737b86&logo=github)](https://github.com/STARDUSTLC666/dsh-remotion/issues?q=is%3Aissue+created%3A2026-11-03T03%3A14%3A37.728Z..2026-12-03T03%3A14%3A37.728Z) [![近30天关闭 1](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=1&color=737b86&logo=github)](https://github.com/STARDUSTLC666/dsh-remotion/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-03T03%3A14%3A37.728Z..2026-12-03T03%3A14%3A37.728Z)

暂未获取：Issue 未关闭。

统计日期：2026-12-03。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：模板短片用户能否从导演台分镜走到可核对的 MP4，官方预览、保存修订与下载的边界分别是什么？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 导演台快速预览与官方 Studio 各显示什么？

**研究主题**：场景与需求、功能与机制、贡献与相对优势

#### 完整回答

受管模板短片的操作者可从侧栏打开导演台，选择画幅和模板，调整文案与素材，擦洗分镜了解字幕和时序。客户端根据当前字段与素材生成场景，按 playhead 选取画面；这一步支持找分镜和做文案检查。对于轮播，模板实际渲染每张图对应一段，与文本行数、时长及安全区域校验配合。官方 Studio 预览另由已保存项目快照生成工程，再启动独立 CLI，轮询实际回环服务就绪。仅看导演台监看屏无法确认最终浏览器渲染产物。

相对手写 React 合成或直接调用 Remotion CLI，增量在于 DSH 内可重复保存、选择模板、监看、预览及导出。用户仍依赖官方播放器和渲染引擎；复杂时间轴、自定义剪辑和多场景素材控制超出这次验证的三个模板范围。

#### 证据与依据

**依据 1 · 作者声明**：[README.md:20-27](https://github.com/STARDUSTLC666/dsh-remotion/blob/2a1772ee78cf39569ec60dbf24bd154f52a05def/README.md#L20-L27)

作者描述导演台、模板与 Studio。

```text
## 核心能力

| 模块 | 核心特性 |
| :--- | :--- |
| **OP-DSH 实体导演台** | 暗色实时监看屏（`16:9`/`9:16`/`1:1` + 时间码 `TC` + 24-LED 矩阵）、右侧机械参数条与底部可擦洗三轨时间轴；1 键切回经典「表单」 |
| **官方技能与模板库** | 内置 13 个官方 Remotion 技能（固定版本 `4.0.545`）与多场景模板，支持工程检索、素材上传排序与归档恢复 |
| **预览与本地渲染** | 一键准备受管理渲染环境，启动官方 Remotion Studio 核对动效，本机导出高清 MP4 并保留可编辑源码备份 |
| **统一外观与字体** | 兼容修订面向 DSH `>=0.2.2-rc.1`（rc1/rc3 服务验证，完整 UI 见兼容矩阵），内置 13 套明亮风格主题与 8 套中英双层字体（默认跟随风格专属字），跨插件实时同步 |
```

**依据 2 · 源码核查**：[src/index.ts:37-54](https://github.com/STARDUSTLC666/dsh-remotion/blob/2a1772ee78cf39569ec60dbf24bd154f52a05def/src/index.ts#L37-L54)

宿主 apply 组织技能和工作台。

<details>
<summary>查看原文（18行）</summary>

```text
export function bundledSkillsDir(): string {
  return fileURLToPath(new URL('../skills/', import.meta.url))
}

const bundle = createSkillBundle({
  plugin: 'dsh-remotion',
  healthTool: 'remotion_health',
  names: SKILL_NAMES,
  directory: bundledSkillsDir,
})

/** Re-read and validate disk resources; runtime state is checked by the health tool. */
export function checkBundledSkills() { return bundle.checkFiles() }

/** Register this package's skills and its read-only health tool. */
export function apply(ctx: SkillsPluginContext): void {
  registerUpdates(ctx, { name: "dsh-remotion" })
 bundle.apply(ctx); installMediaWorkbench(ctx, 'remotion') }
```

</details>

**依据 3 · 源码核查**：[src/media-workbench.ts:553-576](https://github.com/STARDUSTLC666/dsh-remotion/blob/2a1772ee78cf39569ec60dbf24bd154f52a05def/src/media-workbench.ts#L553-L576)

请求与模型工具入口。

<details>
<summary>查看原文（24行）</summary>

```text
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

**依据 4 · 源码核查**：[templates/panels/video.js:39-55](https://github.com/STARDUSTLC666/dsh-remotion/blob/2a1772ee78cf39569ec60dbf24bd154f52a05def/templates/panels/video.js#L39-L55)

监看数据源是本地字段、素材和播放头。

<details>
<summary>查看原文（17行）</summary>

```text
  const [playhead, setPlayhead] = useState(0);
  const [playing, setPlaying] = useState(false);
  const [scriptOpen, setScriptOpen] = useState(false);
  const [stageView, setStageView] = useState('monitor');
  const [scrubbing, setScrubbing] = useState(false);
  const trackRef = useRef(null);

  const { duration, rawLines, scenes } = buildDirectorScenes(fields, project, t);
  const clampedPlayhead = Math.max(0, Math.min(duration, playhead));
  const activeScene = scenes.find(scene => clampedPlayhead >= scene.start && clampedPlayhead < scene.end) || scenes[scenes.length - 1];
  const progressRatio = duration > 0 ? Math.max(0, Math.min(1, clampedPlayhead / duration)) : 0;
  const activeLedIndex = Math.min(23, Math.floor(progressRatio * 24));
  const previewing = job?.kind === 'preview' && job.state === 'running';
  const ratioCss = fields.format === 'portrait' ? '9 / 16' : fields.format === 'square' ? '1 / 1' : '16 / 9';
  const [videoWidth, videoHeight] = fields.format === 'portrait' ? [720, 1280] : fields.format === 'square' ? [720, 720] : [1280, 720];
  const audioAsset = (project?.assets || []).find(asset => asset.kind === 'audio');
  const videoAsset = (project?.assets || []).find(asset => asset.kind === 'video');
```

</details>

**依据 5 · 源码核查**：[src/media-templates.ts:34-50](https://github.com/STARDUSTLC666/dsh-remotion/blob/2a1772ee78cf39569ec60dbf24bd154f52a05def/src/media-templates.ts#L34-L50)

模板生成拒绝时长、版面和字幕越界。

<details>
<summary>查看原文（17行）</summary>

```text
export function projectSources(p: MediaProject, engine: MediaEngine): Record<string, string> {
  const [width, height] = MEDIA_FORMATS[p.format]
  const images = p.assets.filter(a => a.kind === 'image'), audio = p.assets.find(a => a.kind === 'audio'), video = p.assets.find(a => a.kind === 'video')
  const count = p.template === 'slideshow' ? Math.max(images.length, 1) : 1
  if (p.duration < count * 2) throw new MediaError(`轮播 ${count} 张图片至少需要 ${count * 2} 秒，请增加时长。`, 'SLIDESHOW_DURATION')
  const dark = p.template === 'product', portrait = width <= height
  const copyWidth = (width - (portrait ? 96 : 128)) * (!portrait && images.length ? .51 : 1)
  const copyHeight = (height - (portrait ? 120 : 112)) * (portrait && images.length ? .55 : 1) - 36
  // Conservatively fit full-width CJK characters and explicit newlines in the safe area.
  const linesAt = (text: string, size: number) => text.split('\n').reduce((n, line) => n + Math.max(1, Math.ceil([...line].length / Math.max(1, Math.floor(copyWidth / size)))), 0)
  let titleSize = Math.round((portrait ? 52 : 68) * (p.title.length > 40 ? .72 : p.title.length > 24 ? .85 : 1))
  let bodySize = p.body.length > 200 ? 21 : 27
  const bodies = count > 1 ? p.body.split('\n').slice(0, count) : [p.body]
  const fits = () => 42 + linesAt(p.title, titleSize) * titleSize * 1.15 + 22 + Math.max(...bodies.map(body => linesAt(body, bodySize) * bodySize * 1.6)) <= copyHeight
  while (!fits() && (bodySize > 16 || titleSize > 28)) { if (bodySize > 16) bodySize--; else titleSize-- }
  if (!fits()) throw new MediaError('文字超过此画幅的可读空间。请缩短正文或分成轮播页后再导出。', 'TEXT_OVERFLOW')
  if (count > 1 && p.body.split('\n').length > count) throw new MediaError('正文行数多于轮播图片数，请增加图片或合并文字。', 'SLIDESHOW_LINES')
```

</details>

**依据 6 · 源码核查**：[src/media-workbench.ts:273-304](https://github.com/STARDUSTLC666/dsh-remotion/blob/2a1772ee78cf39569ec60dbf24bd154f52a05def/src/media-workbench.ts#L273-L304)

任务运行目录、官方预览命令与实际就绪判断。

<details>
<summary>查看原文（32行）</summary>

```text
      } else if (snapshot) {
        const p = snapshot.project
        projectDir = await this.store.path(p.id)
        const dir = join(projectDir, 'runs', job.view.id)
        runDir = dir
        await mkdir(dirname(dir), { recursive: true })
        if (this.engine === 'hyperframes') await this.run(job, process.execPath, [this.cli(), 'init', dir, '--example', 'blank', '--non-interactive', '--skip-transcribe'], dirname(dir))
        await mkdir(join(dir, 'public/assets'), { recursive: true })
        for (const [file, bytes] of snapshot.assets) await writeFile(join(dir, 'public/assets', file), bytes, { flag: 'wx' })
        for (const [file, content] of Object.entries(projectSources(p, this.engine))) { await mkdir(dirname(join(dir, file)), { recursive: true }); await writeFile(join(dir, file), content) }
        if (this.engine === 'hyperframes') await writeFile(join(dir, 'meta.json'), JSON.stringify({ id: job.view.id, name: p.title, createdAt: p.updated }))
        await writeFile(join(dir, 'loopback.cjs'), LOOPBACK)
        await symlink(join(this.runtime, 'node_modules'), join(dir, 'node_modules'), process.platform === 'win32' ? 'junction' : 'dir')
        if (this.engine === 'hyperframes') { await mkdir(join(dir, 'vendor'), { recursive: true }); await copyFile(join(this.runtime, 'node_modules/gsap/dist/gsap.min.js'), join(dir, 'vendor/gsap.min.js')) }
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
```

</details>

#### 缺口

- 导演台预演与最终渲染在不同字体、资产和宿主版本的视觉差异未实测
  **影响**：不能把监看画面当验收结果
  **进一步探讨**：在短片样本比对监看、Studio 和最终 MP4 的同一时间点

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 输出怎样绑定保存修订，取消或归档如何保护原工程？

**研究主题**：功能与机制、工程质量与复用、缺陷与关键质疑

#### 完整回答

开始任务先在同一进程预占任务类型以阻止同时启动；准备环境任务会与其他类型冲突。保存快照在项目锁内核对修订号并读取素材字节。运行目录以任务 UUID 分隔，快照素材和生成源码都写进去；随后渲染通过官方 CLI 生成 MP4。成功检查大小与 ftyp 头后，以输入快照的修订号把成品登记到当前项目，保留最近五条。原工程后续被编辑也可用成品修订辨识旧结果，但大小与文件头正常不能证明可播放或字幕正确。

归档与移入系统回收站先要求显式确认，且争用和任务相同的跨进程锁，避免正在写入的项目被移动。取消在 Unix 尝试终止进程组，在 Windows 调用 taskkill；清理运行目录及释放锁后才更新终态。代码可说明清理意图与顺序，进程逃逸、宿主硬崩溃和平台回收站恢复仍需要单独验收。工作台任务进度由内存记录，重启后用原工程与落盘成品核对。

#### 证据与依据

**依据 1 · 源码核查**：[src/media-workbench.ts:184-210](https://github.com/STARDUSTLC666/dsh-remotion/blob/2a1772ee78cf39569ec60dbf24bd154f52a05def/src/media-workbench.ts#L184-L210)

并发预占并把项目和修订存到任务视图。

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

**依据 2 · 源码核查**：[src/media-store.ts:345-348](https://github.com/STARDUSTLC666/dsh-remotion/blob/2a1772ee78cf39569ec60dbf24bd154f52a05def/src/media-store.ts#L345-L348)

快照读取在项目锁内验证当前修订。

```text
  async snapshot(id: string, revision: unknown): Promise<{ project: MediaProject; assets: Map<string, Buffer> }> {
    const dir = await this.path(id), unlock = await lockfile.lock(dir, { retries: { retries: 8, minTimeout: 30, maxTimeout: 60 } })
    try { const project = await this.get(id); if (project.revision !== revision) throw new MediaConflict('项目已更新，请保存并重新预览。'); const assets = new Map<string, Buffer>(); for (const a of project.assets) assets.set(a.file, await this.assetBytes(id, a)); return { project, assets } }
    finally { await unlock() }
```

**依据 3 · 源码核查**：[src/media-workbench.ts:307-331](https://github.com/STARDUSTLC666/dsh-remotion/blob/2a1772ee78cf39569ec60dbf24bd154f52a05def/src/media-workbench.ts#L307-L331)

官方 CLI、输出验证及修订绑定。

<details>
<summary>查看原文（25行）</summary>

```text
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

**依据 4 · 源码核查**：[src/media-workbench.ts:474-499](https://github.com/STARDUSTLC666/dsh-remotion/blob/2a1772ee78cf39569ec60dbf24bd154f52a05def/src/media-workbench.ts#L474-L499)

归档和回收站共用运行锁。

<details>
<summary>查看原文（26行）</summary>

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
            break
```

</details>

**依据 5 · 源码核查**：[src/media-workbench.ts:126-129](https://github.com/STARDUSTLC666/dsh-remotion/blob/2a1772ee78cf39569ec60dbf24bd154f52a05def/src/media-workbench.ts#L126-L129)

按系统尝试终止子进程树。

```text
  private stopChild(job: RunningJob): void {
    const child = job.child; if (!child?.pid || child.exitCode !== null || child.signalCode !== null) return
    if (process.platform === 'win32') execFile(join(process.env.SystemRoot || 'C:/Windows', 'System32/taskkill.exe'), ['/PID', String(child.pid), '/T', '/F'], { windowsHide: true }, () => {})
    else { try { process.kill(-child.pid, 'SIGKILL') } catch { child.kill('SIGKILL') } }
```

**依据 6 · 源码核查**：[src/media-workbench.ts:354-369](https://github.com/STARDUSTLC666/dsh-remotion/blob/2a1772ee78cf39569ec60dbf24bd154f52a05def/src/media-workbench.ts#L354-L369)

回收预览或无产物运行目录，最后更新状态。

<details>
<summary>查看原文（16行）</summary>

```text
    finally {
      clearTimeout(timeout)
      if (runDir && projectDir && (job.view.kind === 'preview' || !job.view.output)) {
        await this.safeRemoveRunDir(projectDir, job.view.id)
      }
      if (unlock) await unlock().catch(() => {})
      job.view.url = undefined
      this.setStage(job, finalStageCode, finalStage)
      job.view.state = finalState
    }
  }
  cancel(id: string): MediaJob {
    const job = this.jobs.get(mediaId(id))
    if (!job) throw new MediaError('任务不存在。', 'JOB_NOT_FOUND')
    if (job.view.state === 'running') { job.abortReason = 'user'; job.controller.abort() }
    return structuredClone(job.view)
```

</details>

**依据 7 · 源码核查**：[src/media-workbench.ts:110-114](https://github.com/STARDUSTLC666/dsh-remotion/blob/2a1772ee78cf39569ec60dbf24bd154f52a05def/src/media-workbench.ts#L110-L114)

任务重启后缺失提示保留工程。

```text
      ready = pkg.version === version && stamp.version === version && (this.engine !== 'hyperframes' || (stamp.prerequisites === 2 && (process.platform !== 'win32' || /^chrome-headless-shell\.exe$/i.test(basename(file)) || configured === file)))
    } catch {}
    return { ready, version, node: process.version, hint: this.engine === 'hyperframes' ? '首次下载官方 CLI；Windows 使用官方专用渲染浏览器，其他系统优先复用 Chrome。还需 PATH 中的 FFmpeg 和 FFprobe。可用 HYPERFRAMES_BROWSER_PATH 指定已有浏览器；下载代理沿用系统设置；浏览器下载受限时可先手动安装。' : '首次下载官方 CLI 与官方专用渲染浏览器（chrome-headless-shell）。可用 REMOTION_BROWSER_EXECUTABLE 指定本机浏览器。Remotion 使用官方许可证：https://www.remotion.dev/license' }
  }
  job(id: string): MediaJob { const job = this.jobs.get(mediaId(id)); if (!job) throw new MediaError('任务不存在或 DSH 已重启。工程仍保留，请检查成品后重新操作。', 'JOB_NOT_FOUND'); return structuredClone(job.view) }
```

#### 缺口

- 崩溃与跨进程终止、回收站能否恢复的操作系统差异
  **影响**：影响生产工程的撤销和清理可信度
  **进一步探讨**：用可丢弃工程分别验证任务取消、宿主强退与系统回收恢复

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 首次渲染环境和范围下载分别要承担什么代价？

**研究主题**：依赖、兼容与流程、效果与总成本、缺陷与关键质疑

#### 完整回答

当前包声明兼容 DSH 0.2.2-rc.1 起，具体宿主还需检查 Node 和运行环境。准备任务显式写依赖清单并运行 npm install --ignore-scripts，然后调用官方 CLI 检查版本；浏览器可从显式路径验证，未配置时会通过 Remotion renderer 准备并记录路径。开始预览或导出前检查环境 ready，因此离线、下载中断、npm 不可定位或浏览器不可用会阻止首轮产出；需要下载、磁盘和浏览器运行资源。

MP4 和受管资产下载先定位已登记文件，再解析单段字节范围，合法范围返回 206。HTTP 响应通过带 64 KiB 水位的文件可读流传送指定范围，请求取消绑定文件流，和之前先读取全部 MP4 的限制不同。该缓冲界限仅指该段 I/O 实现，浏览器、宿主连接层及其他模块的总体内存未测。源码备份路径仍积累素材 buffers 后整体压缩为 ZIP，上传也累积受限内容，不能把流式视频下载的好处外推给这些操作。

#### 证据与依据

**依据 1 · 作者声明**：[README.md:38-46](https://github.com/STARDUSTLC666/dsh-remotion/blob/2a1772ee78cf39569ec60dbf24bd154f52a05def/README.md#L38-L46)

作者给出 DSH 下界及相应 Node 条件。

````text
## 安装

在 DSH 桌面版「插件」面板安装 `dsh-remotion`，或使用命令行：

```bash
dsh plugin --profile desktop add dsh-remotion
```

网页版将 `desktop` 改为 `web`。从 0.13.8 起支持 DSH `>=0.2.2-rc.1`；rc.1/rc.3 宿主要求 Node `>=24.9.0`。安装、回滚与验收边界见 [升级指南](UPGRADE_GUIDE.md) 和 [兼容矩阵](COMPATIBILITY_MATRIX.md)。
````

**依据 2 · 源码核查**：[src/media-workbench.ts:222-238](https://github.com/STARDUSTLC666/dsh-remotion/blob/2a1772ee78cf39569ec60dbf24bd154f52a05def/src/media-workbench.ts#L222-L238)

环境任务单独上锁，显式安装并校验 CLI。

<details>
<summary>查看原文（17行）</summary>

```text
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
```

</details>

**依据 3 · 源码核查**：[src/media-workbench.ts:260-272](https://github.com/STARDUSTLC666/dsh-remotion/blob/2a1772ee78cf39569ec60dbf24bd154f52a05def/src/media-workbench.ts#L260-L272)

Remotion 解析或准备浏览器后写就绪记录。

<details>
<summary>查看原文（13行）</summary>

```text
        } else {
          const configured = this.explicitBrowserEnv()
          if (configured) {
            resolvedBrowser = await this.browserFile(configured)
            job.view.lines.push(resolvedBrowser)
          } else {
            const out = (await this.run(job, process.execPath, ['-e', "require('@remotion/renderer').ensureBrowser({logLevel:'error',browserExecutable:null}).then(v=>console.log('" + BROWSER_PATH_MARKER + "'+require('node:fs').realpathSync(v.path))).catch(e=>{console.error(e.message);process.exitCode=1})"], this.runtime, {}, { captureStdout: true })) ?? ''
            const markerLine = out.split(/\r?\n/).find(line => line.startsWith(BROWSER_PATH_MARKER))
            resolvedBrowser = markerLine ? markerLine.slice(BROWSER_PATH_MARKER.length).trim() : (job.view.lines.at(-1)?.trim() || '')
          }
        }
        const browserPath = await this.browserFile(resolvedBrowser)
        await writeFile(join(this.runtime, 'ready.json'), JSON.stringify({ version: MEDIA_VERSIONS[this.engine], browserPath, ...(this.engine === 'hyperframes' ? { prerequisites: 2 } : {}) }))
```

</details>

**依据 4 · 源码核查**：[src/media-workbench.ts:393-399](https://github.com/STARDUSTLC666/dsh-remotion/blob/2a1772ee78cf39569ec60dbf24bd154f52a05def/src/media-workbench.ts#L393-L399)

源码 ZIP 单独构组并整体压缩。

```text
        const id = mediaId(url.searchParams.get('id')), p = await this.store.get(id), kind = url.searchParams.get('kind')
        if (kind === 'source') {
          const snapshot = await this.store.snapshot(id, p.revision), files: AsyncZippable = {}
          for (const [file, content] of Object.entries(projectSources(p, this.engine))) files[file] = [strToU8(content), { level: 6 }]
          for (const [file, bytes] of snapshot.assets) files['public/assets/' + file] = [bytes, { level: PRECOMPRESSED_ASSET_RE.test(file) ? 0 : 1 }]
          const bytes = await zipAsync(files)
          return new Response(bytes as any, { headers: { 'content-type': 'application/zip', 'content-disposition': `attachment; filename="${this.engine}-${id}.zip"`, 'cache-control': 'no-store', 'x-content-type-options': 'nosniff' } })
```

**依据 5 · 源码核查**：[src/media-workbench.ts:405-437](https://github.com/STARDUSTLC666/dsh-remotion/blob/2a1772ee78cf39569ec60dbf24bd154f52a05def/src/media-workbench.ts#L405-L437)

产物文件验证、Range 解析和有界读取流。

<details>
<summary>查看原文（33行）</summary>

```text
        } else if (kind === 'mp4') {
          const r = p.renders.find(r => r.id === mediaId(url.searchParams.get('render'))); if (!r) throw new MediaError('成品不存在。', 'RENDER_NOT_FOUND')
          file = join(await this.store.path(id), 'runs', r.id, 'final.mp4'); type = mime.mp4
        } else throw new MediaError('下载类型无效。', 'DOWNLOAD_INVALID')
        await this.store.checkPath(file)
        const handle = await open(file, 'r')
        let streaming = false
        try {
          const info = await handle.stat(), size = info.size
          if (!info.isFile()) throw new MediaError('下载目标不是普通文件。', 'DOWNLOAD_INVALID')
          if (size > 200 * 1024 * 1024) throw new MediaError('成品过大，请从本地工程目录取回。', 'OUTPUT_TOO_LARGE')
          const range = request.headers.get('range'), headers: Record<string, string> = { 'content-type': type, 'cache-control': 'no-store', 'x-content-type-options': 'nosniff', 'accept-ranges': 'bytes' }
          if (url.searchParams.get('download') === '1') headers['content-disposition'] = `attachment; filename="${this.engine}-${id}.${kind === 'mp4' ? 'mp4' : file.split('.').at(-1)}"`
          let start = 0, end = size - 1
          if (range) {
            const match = /^bytes=(\d*)-(\d*)$/.exec(range)
            const invalid = () => new Response(null, { status: 416, headers: { ...headers, 'content-range': `bytes */${size}` } })
            if (!match || (!match[1] && !match[2]) || !size) return invalid()
            const first = Number(match[1]), last = Number(match[2])
            if (!Number.isSafeInteger(first) || !Number.isSafeInteger(last)) return invalid()
            if (!match[1]) { if (!last) return invalid(); start = Math.max(0, size - last) }
            else { start = first; if (match[2]) end = Math.min(last, end) }
            if (start > end || start >= size) return invalid()
            headers['content-range'] = `bytes ${start}-${end}/${size}`
          }
          headers['content-length'] = String(size ? end - start + 1 : 0)
          if (!size) return new Response(null, { headers })
          // The stream owns the handle and closes it on completion, abort or cancel.
          const body = Readable.toWeb(handle.createReadStream({ start, end, highWaterMark: 64 * 1024, signal: request.signal }), { strategy: { highWaterMark: 64 * 1024, size: chunk => chunk.byteLength } })
          const response = new Response(body as any, { status: range ? 206 : 200, headers })
          streaming = true
          return response
        } finally { if (!streaming) await handle.close() }
```

</details>

**依据 6 · 源码核查**：[src/media-workbench.ts:440-444](https://github.com/STARDUSTLC666/dsh-remotion/blob/2a1772ee78cf39569ec60dbf24bd154f52a05def/src/media-workbench.ts#L440-L444)

上传只设置单个素材尺寸限制且缓存块。

```text
      let value: unknown
      if (url.pathname.endsWith('/upload')) {
        const reader = request.body?.getReader(), chunks: Uint8Array[] = []; let size = 0
        if (!reader) throw new MediaError('请选择素材。', 'ASSET_REQUIRED')
        try { while (true) { const chunk = await reader.read(); if (chunk.done) break; size += chunk.value.length; if (size > 20 * 1024 * 1024) throw new MediaError('单个素材不能超过 20 MB。', 'ASSET_SIZE'); chunks.push(chunk.value) } } finally { await reader.cancel().catch(() => {}) }
```

#### 缺口

- 首用下载量、渲染资源和宿主传输层实际内存未知
  **影响**：影响受限网络、低内存和并发运行的投入
  **进一步探讨**：在同主机记录冷准备、一次本地渲染以及固定范围请求的实际资源

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 怎样试用并确认交付的视频和工程备份对应？

**研究主题**：采用判断、新假设与验证、效果与总成本

#### 完整回答

建议需要反复做标题卡、产品短片或图文轮播的 DSH 使用者，用可公开素材在兼容环境挑选一个最短样片。先导出保存的当前修订，在官方 Studio 核对文案、画幅、音画，再播放下载的 MP4 并比较导出记录中的修订号。保留相同时间点导出的源码 ZIP。之后若修改工程，ZIP 路由按当前修订重新生成，旧成品仍标记旧修订，二者即使从一个项目页下载，也有可能是不同编辑基线。任一素材错位、渲染失败或环境准备受阻时先保留工程文件，改用已有 Remotion 环境验证。

一个未验证的增量是为每次导出提供成对的成品和准确修订源码，附上素材指纹、渲染环境及人工验收记录。现有记录只有有限成品保留且最新 ZIP 独立取当前修订。可以让编辑者先完成一版，随后再迭代，再比较当前界面与这类成对交付是否降低误发。如果现有版本提示已足够，或对照确认新增交付占用明显更高却无误发改善，则不值得引入。

#### 证据与依据

**依据 1 · 作者声明**：[README.md:48-54](https://github.com/STARDUSTLC666/dsh-remotion/blob/2a1772ee78cf39569ec60dbf24bd154f52a05def/README.md#L48-L54)

作者说明从调参到 Studio、MP4 及可编辑工程的流程。

```text
## 开始使用

1. **新建或打开工程**：从左侧栏打开 Remotion，默认进入 **OP-DSH 实体导演台**（右上角随时切回「表单」视图）。
2. **调参与擦洗分镜**：选择画幅、模板与 3–30s 时长，在标题/产品模板编辑完整正文，图片轮播按图片逐行配字幕；点 `▶ 播放` 或拖动 `画面轨 / 字幕轨 / 节奏轨` 实时预演。
3. **整理素材**：保存工程后，在「素材」页上传图片、音频或静音背景视频并调整顺序。
4. **环境与 Studio 预览**：首次在「环境」页一键准备官方渲染器，随后启动 Remotion Studio 核对最终动效。
5. **导出 MP4 与备份**：核对摘要后本地渲染高清 MP4，直接在监看屏回放下载，并在「导出记录」获取可编辑工程备份。
```

**依据 2 · 源码核查**：[src/media-workbench.ts:323-331](https://github.com/STARDUSTLC666/dsh-remotion/blob/2a1772ee78cf39569ec60dbf24bd154f52a05def/src/media-workbench.ts#L323-L331)

MP4 登记旧快照修订并裁剪运行历史。

```text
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

**依据 3 · 源码核查**：[src/media-workbench.ts:393-399](https://github.com/STARDUSTLC666/dsh-remotion/blob/2a1772ee78cf39569ec60dbf24bd154f52a05def/src/media-workbench.ts#L393-L399)

ZIP 按当前项目修订生成。

```text
        const id = mediaId(url.searchParams.get('id')), p = await this.store.get(id), kind = url.searchParams.get('kind')
        if (kind === 'source') {
          const snapshot = await this.store.snapshot(id, p.revision), files: AsyncZippable = {}
          for (const [file, content] of Object.entries(projectSources(p, this.engine))) files[file] = [strToU8(content), { level: 6 }]
          for (const [file, bytes] of snapshot.assets) files['public/assets/' + file] = [bytes, { level: PRECOMPRESSED_ASSET_RE.test(file) ? 0 : 1 }]
          const bytes = await zipAsync(files)
          return new Response(bytes as any, { headers: { 'content-type': 'application/zip', 'content-disposition': `attachment; filename="${this.engine}-${id}.zip"`, 'cache-control': 'no-store', 'x-content-type-options': 'nosniff' } })
```

**依据 4 · 源码核查**：[templates/panels/video.js:452-467](https://github.com/STARDUSTLC666/dsh-remotion/blob/2a1772ee78cf39569ec60dbf24bd154f52a05def/templates/panels/video.js#L452-L467)

UI 提供按成品 ID 下载和独立源码备份入口。

<details>
<summary>查看原文（16行）</summary>

```text
          h(W.Button, { variant: 'ghost', icon: 'up', disabled: running || dirty || imageIds.indexOf(asset.id) === 0, 'aria-label': t('上移图片：', 'Move image up: ') + asset.name, onClick: () => move(asset, -1) }, t('上移', 'Move up')),
          h(W.Button, { variant: 'ghost', icon: 'down', disabled: running || dirty || imageIds.indexOf(asset.id) === imageIds.length - 1, 'aria-label': t('下移图片：', 'Move image down: ') + asset.name, onClick: () => move(asset, 1) }, t('下移', 'Move down'))) : null,
        h(W.Button, { variant: 'danger', icon: 'trash', disabled: running || dirty, onClick: () => setRemove(asset) }, t('移除上传副本', 'Remove uploaded copy')))))) : h(W.Empty, { title: t('还没有上传素材', 'No media uploaded yet'), icon: 'video' }, t('标题卡可以直接导出。需要图片或配乐时，再上传自己的素材。', 'Title cards can be exported as they are. Upload your own media when you need images or music.')),
    remove ? h(W.Dialog, { className: 'dmw media-dialog', title: t('移除素材副本', 'Remove media copy'), closeLabel: t('取消', 'Cancel'), busy: running, onClose: () => setRemove(null) }, h('p', null, remove.name), h('p', { className: 'w-muted' }, t('仅移除本工程中的上传副本，原文件保留。', 'Only the uploaded project copy is removed. Your original file is preserved.')), h('div', { className: 'w-toolbar' }, h(W.Button, { variant: 'danger', icon: 'trash', disabled: running || dirty, onClick: () => perform(async () => { setProject(await api({ action: 'removeAsset', id: project.id, revision: project.revision, asset: remove.id })); setRemove(null); }) }, t('确认移除副本', 'Confirm removal')), h(W.Button, { disabled: running, onClick: () => setRemove(null) }, t('取消', 'Cancel')))) : null);
}

function MediaExports({ project, dirty, running, activeJob, busy, setArchiveReview, onTrash, t }) {
  if (!project) return h(W.Empty, { title: t('工程尚未保存', 'Project not saved yet'), icon: 'video' }, t('保存后才能导出视频和可编辑工程。', 'Save the project to export video and editable source.'));
  return h('section', { className: 'media-exports-view' },
    h('h3', null, t('已导出成品', 'Exported videos')),
    h('p', { className: 'w-muted' }, t('每份 MP4 对应已保存的工程修订。修改内容后，需要重新导出。', 'Each MP4 corresponds to a saved project revision. Export again after editing.')),
    project.renders.length ? h('ul', { className: 'media-export-list' }, project.renders.map(render => h('li', { key: render.id, className: 'media-export-card dsh-row', 'data-dsh-row': '', 'data-dsh-card': '' },
      h('div', null, h('strong', { 'data-dsh-serif': '' }, t('修订 ', 'Revision ') + render.revision), h('p', { className: 'w-muted' }, new Date(render.created).toLocaleString() + ' · ' + Math.ceil(render.bytes / 1024) + ' KB'), render.revision === project.revision && !dirty ? h('span', { className: 'w-tag' }, t('当前已保存版本', 'Current saved version')) : null),
      h('div', { className: 'dsh-row-actions', 'data-window-drag-exclude': '' },
        h('a', { className: 'w-button', href: urlFor(project, 'mp4', { render: render.id, download: '1' }), download: '' }, h(W.Icon, { name: 'download', size: 16 }), t('下载 MP4', 'Download MP4')))))) : h(W.Empty, { title: t('尚无 MP4 成品', 'No MP4 yet'), icon: 'video' }, t('先准备环境、保存并预览工程，再点击“导出 MP4”。', 'Prepare the renderer, save and preview the project, then choose Export MP4.')),
    h('section', { className: 'w-section' }, h('h3', null, t('工程备份', 'Editable project backup')), h('a', { className: 'w-button', href: urlFor(project, 'source'), download: '' }, h(W.Icon, { name: 'download', size: 16 }), t('下载可编辑工程', 'Download editable project'))),
```

</details>

#### 缺口

- 没有真实样片或成对交付的对照
  **影响**：当前只能建议小范围试用
  **进一步探讨**：由使用者对同素材比较官方 CLI 与工作台的可读性、时间和错版交付

[返回分类](../../views/categories/CONTENT-CREATION.md) · [返回首页](../../../README.md)
