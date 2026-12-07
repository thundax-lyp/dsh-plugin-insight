# DrawAI

[返回分类](../../views/categories/CONTENT-CREATION.md) · [返回首页](../../../README.md)

源码版本：[9352c4f](https://github.com/fourzkw/dsh-drawai/tree/9352c4f4c4c6390c152c1405b9b3c8106941c2de)

<!-- BEGIN META -->
[![GitHub ★ 1,005](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=1%2C005&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/fourzkw/dsh-drawai) [![npm 30d 24,975](https://img.shields.io/static/v1?label=npm+30d&message=24%2C975&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-drawai) [![最新发布 2026-12-05](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-05&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-drawai)
<!-- END META -->

> **功能**：DSH 画布和剪辑工具共享文档关联的时间线，Web 与 Host 可导入、编辑和生成产物。

> **亮点**：使用者原先在画布和剪辑软件各存一份素材。[Q01](#research-q01)

> **主要限制**：工具执行先判会话只读和编辑 baseRevision，提交后另外写事务历史；记录历史出错可留下已保存时间线，只提示该次不能跨会话撤销。[Q02](#research-q02)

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
  - [Q01 · 同一份流程图怎样进入代表性的时间线交付？](#detail-section-11)
  - [Q02 · 时间线写入成功一定能跨会话撤销吗？](#detail-section-12)
  - [Q03 · MP4 与可交接草稿有哪些受限条件？](#detail-section-13)
  - [Q04 · 这套工作台有何可证伪的发布收益？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：研发人员反复更新流程图和录屏说明，需要可编辑的原稿及可以复核的短片。

用既有画布或图表编辑器产出 SVG，再在独立剪辑器人工更新素材。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 界面 | 编辑同一份画布和剪辑工程 | 兼容宿主 |
| 模型工具 | 时间线批次和产物 | 版本及媒体工具依赖 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失时 |
| --- | --- | --- | --- |
| 目标版本 DSH 与插件入口 | 是 | DSH 画布和剪辑工具共享文档关联的时间线，Web 与 Host 可导入、编辑和生成产物。 | 用原路径 |
| 隔离测试资料 | 验证需要 | 约束观察与变更范围 | 保持观察结论为待证 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 确定基准 | 用既有画布或图表编辑器产出 SVG，再在独立剪辑器人工更新素材。 | 确认原状态 |
| 检查代表路径 | 重复做流程演示的研发可用自制样图验证短片路径。 | 剪映导出任务与实际产物回执。 |
| 对照和恢复 | 对照同一小样本的素材变更与导出结果。 | 不能宣称比独立编辑器便宜或可用于正式视频。 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次 | 干净 DSH、素材与运行时 | 核环境与开工程 | 时间未测 |
| 持续 | 渲染资源、素材校验 | 对照时间线和回执 | 成本未知 |
| 恢复 | 原稿与独立剪辑器 | 重新制作样片 | 人工耗时未测 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 现有能力 | 使用者原先在画布和剪辑软件各存一份素材。 | 不能宣称比独立编辑器便宜或可用于正式视频。 |
| 假设目标 | 未验证假设：复用一份画布原稿能减少维护演示素材的来回更新。 | 没有渲染资源、修改次数和跨工具耗时样本。 |

> **思考**：工具执行先判会话只读和编辑 baseRevision，提交后另外写事务历史；记录历史出错可留下已保存时间线，只提示该次不能跨会话撤销。[Q02](#research-q02)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：使用者原先在画布和剪辑软件各存一份素材。[Q01](#research-q01)

只读、修订和时间线提交。 工具执行先判会话只读和编辑 baseRevision，提交后另外写事务历史；记录历史出错可留下已保存时间线，只提示该次不能跨会话撤销。

<a id="detail-section-5"></a>

### 1.4 主要限制

工具执行先判会话只读和编辑 baseRevision，提交后另外写事务历史；记录历史出错可留下已保存时间线，只提示该次不能跨会话撤销。[Q02](#research-q02)

<a id="detail-section-6"></a>

### 1.5 使用建议

重复做流程演示的研发可用自制样图验证短片路径。相比两套素材，工作台可从相关画布编排。导出、历史或字幕有缺口时回独立剪辑器。[Q04](#research-q04)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

已确认固定源码中的接线、处理条件和范围，实际运行及采用效果未验证。

- 已检查：作者 README、包清单、源码路径 cordis.patch.yml、lib/client.js、lib/index.js、README.md 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定源码，只读研究；未运行 CLI、渲染、录屏、网络素材或宿主。
- 下一步：对照同一小样本的素材变更与导出结果。

**分析版本**

- **仓库**：[fourzkw/dsh-drawai](https://github.com/fourzkw/dsh-drawai)
- **版本号**：0.5.0（[固定提交 9352c4f](https://github.com/fourzkw/dsh-drawai/tree/9352c4f4c4c6390c152c1405b9b3c8106941c2de)）
- **版本日期**：2026-12-06（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

未验证假设：复用一份画布原稿能减少维护演示素材的来回更新。[Q04](#research-q04)

对照同一小样本的素材变更与导出结果。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 582 | 45190 | — | — | 844315 |
| .js | source | 351 | 160780 | 135889 | 20170 | — |
| .mjs | source | 155 | 39880 | 34939 | 2926 | — |
| .jsx | source | 14 | 6813 | 6415 | 97 | — |
| .tsx | source | 549 | 132882 | 110547 | 21846 | — |
| .ts | source | 21 | 924 | 741 | 144 | — |
| .md | example | 1 | 5 | — | — | 193 |

</details>

**活跃度**

[![近30天新建 27](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=27&color=737b86&logo=github)](https://github.com/fourzkw/dsh-drawai/issues?q=is%3Aissue+created%3A2026-11-07T06%3A43%3A32.995Z..2026-12-07T06%3A43%3A32.995Z) [![近30天关闭 26](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=26&color=737b86&logo=github)](https://github.com/fourzkw/dsh-drawai/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-07T06%3A43%3A32.995Z..2026-12-07T06%3A43%3A32.995Z)

暂未获取：Issue 未关闭。

统计日期：2026-12-07。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：重复做故障流程演示的人能否从协作画布做可回查的短片，并保留可编辑原稿？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 同一份流程图怎样进入代表性的时间线交付？

**研究主题**：场景与需求、贡献与相对优势、功能与机制

#### 完整回答

使用者原先在画布和剪辑软件各存一份素材。当前画布同一文档持有剪辑工程，可在侧栏打开项目并从选择内容备素材。用一份合成流程图和两段自制镜头核对时间线、素材引用和导出目录。只有原稿可继续编辑、产物能按固定分镜打开才算通过。

#### 证据与依据

**依据 1 · 源码核查**：[cordis.patch.yml:12-14](https://github.com/fourzkw/dsh-drawai/blob/9352c4f4c4c6390c152c1405b9b3c8106941c2de/cordis.patch.yml#L12-L14)

Cordis 安装入口。

```text
- insert:
    - id: drawai
      name: 'dsh-drawai'
```

**依据 2 · 源码核查**：[lib/client.js:22350-22360](https://github.com/fourzkw/dsh-drawai/blob/9352c4f4c4c6390c152c1405b9b3c8106941c2de/lib/client.js#L22350-L22360)

右侧栏真实入口。

<details>
<summary>查看原文（11行）</summary>

```text
      )

      ctx.effect(() => ctx.slots.inject('sidebar.right.pane.tab', () => ctx.slots.register({ name: 'sidebar.right.pane.tab', key: ID }, CanvasBody)))
      ctx.effect(() => ctx.slots.inject('sidebar.right.pane.tab.title', () => ctx.slots.register({ name: 'sidebar.right.pane.tab.title', key: ID }, CanvasTitle)))
      ctx.effect(() => ctx.interval(() => { void pollMotionUiOpen(ctx) }, 1000))
      ctx.effect(() => {
        if (!ctx.sidebarRight || typeof ctx.sidebarRight.registerCloseHandler !== 'function') return undefined
        return ctx.sidebarRight.registerCloseHandler(KIND, (sessionId, tab) => {
          const guard = motionWorkbenchCloseGuardForTab(sessionId, tab)
          if (typeof guard === 'function' && guard() === false) {
            throw new Error('时间轴还有未保存的修改，已取消关闭')
```

</details>

**依据 3 · 源码核查**：[lib/index.js:8709-8726](https://github.com/fourzkw/dsh-drawai/blob/9352c4f4c4c6390c152c1405b9b3c8106941c2de/lib/index.js#L8709-L8726)

实际模型导出工具注册。

<details>
<summary>查看原文（18行）</summary>

```text
  ctx.effect(() => registerHostTool(defineTool({
    name: 'motion_export',
    description: '导出剪映工程或素材包。run 的 format:"jianying-project" 按工程时间线导出主轨、叠加、独立声音和字幕，立即返回任务 ID，用 motion_render status 查进度。默认 format:"materials" 仍会把成片切成无声镜头并附音频与字幕。list 查看历史导出。',
    parameters: {
      action: { type: 'string', enum: ['run', 'list'], required: true },
      path: { type: 'string' }, page: { type: 'number' },
      format: { type: 'string', enum: ['materials', 'jianying-project'], description: '剪映多轨工程或素材包，默认 materials' },
      name: { type: 'string', description: '导出名称' },
      draft: { type: 'boolean', description: '素材包附带实验性的 draft_content.json' },
      subtitles: {
        type: 'array',
        items: {
          type: 'object',
          additionalProperties: true,
          properties: { startFrame: { type: 'number' }, endFrame: { type: 'number' }, text: { type: 'string' } },
        },
        description: '字幕数组 [{startFrame,endFrame,text}]；工程 timeline 里有 subtitles 就不用传',
      },
```

</details>

**依据 4 · 作者声明**：[README.md:91-101](https://github.com/fourzkw/dsh-drawai/blob/9352c4f4c4c6390c152c1405b9b3c8106941c2de/README.md#L91-L101)

作者说明画布进工作台及同文档持久关联。

<details>
<summary>查看原文（11行）</summary>

```text
1. 点画布顶栏「剪辑工作台」进入当前文档唯一的剪辑工程；空白画布也能进入。
2. 在工作台素材区点「＋ 从画布添加」多选当前页元素；也可以回到画布选中图表、图片、视频或成组元素，点「加入剪辑素材」。图片和视频优先使用原文件，静态元素按选区边界导出透明快照；音频节点会直接进入对应音轨。
3. 在工作台素材区点「主轨」或「叠加轨」添加到播放头；同一素材可多次使用，每段独立保存裁入点、时长和变换。主轨片段改长会自动顺延后段，叠加冲突会自动分轨或换轨。按住 Ctrl/⌘ 或 Shift 可多选片段并编组；点任一成员选整组，纯叠加轨分组可整体平移，含主轨分组可整组删除但不能自由平移。未上轨、未被镜头参考占用的素材可从素材卡删除，画布原件不受影响。
4. 镜头卡可作为单镜动效参考；风格卡可设为整片默认风格，也可以在场景或片段的属性面板选局部风格，为相邻主轨片段加切点转场。
5. 在工作台预览并导出 MP4。要在剪映继续编辑，可选「导出剪映草稿」，保留画面分轨、独立音频和可编辑字幕；程序化场景与转场会预渲染，详见[导出与兼容说明](docs/motion-video.md#质量闭环与剪映导出)。导出不会回填或改写画布节点。

AI 通过 `motion_project` 建工程或导入素材后，默认会自动打开对应画布并进入剪辑工作台；`motion_edit` 可读取时间线并批量执行插入、分割、裁剪、移动、编组、解组、替换和删除，整批操作要么全部写入、要么全部不写。工作台 UI 与 AI 共用同一套底层时间线命令，避免两套剪辑语义；工作台保存普通片段编辑时也提交这批命令及 `baseRevision`，由宿主在工程锁内重放并原子写盘。已打开的工作台会轮询工程版本，自动同步 AI 写入的时间轴或新素材。多页画布会先切到 AI 指定的页面再打开工作台。

工程按画布文档的持久 ID 定位，翻页、改名、同工作区移动或重新打开都会回到同一工程。完整流程见[画布与剪辑工作台](docs/motion-video.md)。

### 本地视频、录屏与素材占位
```

</details>

**依据 5 · 源码核查**：[lib/index.js:8738-8757](https://github.com/fourzkw/dsh-drawai/blob/9352c4f4c4c6390c152c1405b9b3c8106941c2de/lib/index.js#L8738-L8757)

剪映导出任务与实际产物回执。

<details>
<summary>查看原文（20行）</summary>

```text
        const timeline = readTimeline(dir)
        const subtitles = jsonValue(args.subtitles)
        const job = await startJianyingJob(dir, projectId,
          Array.isArray(subtitles) ? normalizeTimeline({ ...timeline, subtitles }) : timeline,
          { exec, name: args.name, source: 'motion_export' })
        return { summary: '已提交剪映工程导出（' + job.id + '），用 motion_render status 查进度',
          details: JSON.stringify({ jobId: job.id, status: job.status, timelineRevision: job.timelineRevision }) }
      }
      await assertMotionEnvironment(exec, { need: ['ffmpeg'] })
      const timeline = readTimeline(dir)
      const latest = latestDoneFilm(dir)
      if (!args.file && !latest) throw new Error('还没有渲染完成的整片，先 motion_render start 出一版')
      const result = await exportPackage({ dir, timeline, name: args.name || 'jianying', draft: Boolean(args.draft),
        subtitles: jsonValue(args.subtitles), film: args.file
          ? workspacePath(scope, isAbsolute(args.file) ? args.file : joinPath(dir, args.file))
          : workspacePath(scope, latest.output) })
      return { summary: '已导出 ' + result.shots.length + ' 镜 / ' + result.stems.length + ' 条音轨到 ' + result.folder
        + (result.subtitles ? '（含字幕 ' + result.subtitles + ' 条）' : '')
        + (result.missing.length ? '，缺 ' + result.missing.length + ' 个音频文件' : ''),
        details: JSON.stringify(result) }
```

</details>

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 时间线写入成功一定能跨会话撤销吗？

**研究主题**：缺陷与关键质疑、依赖、兼容与流程、工程质量与复用

#### 完整回答

工具执行先判会话只读和编辑 baseRevision，提交后另外写事务历史；记录历史出错可留下已保存时间线，只提示该次不能跨会话撤销。静态画布历史与视频线采用各自状态，不能用此回执替代旧画布撤销和导出质量判断。

#### 证据与依据

**依据 1 · 源码核查**：[lib/index.js:8250-8267](https://github.com/fourzkw/dsh-drawai/blob/9352c4f4c4c6390c152c1405b9b3c8106941c2de/lib/index.js#L8250-L8267)

只读、修订和时间线提交。

<details>
<summary>查看原文（18行）</summary>

```text
      if (action !== 'apply') throw new Error('motion_edit.action 只能是 get / query / apply / validate / history / undo / redo')
      if (policyFor(scope.sessionId)?.mode === 'read-only') throw new Error('当前会话为只读，不能修改时间线')
      const operations = jsonArray(args.operations)
      if (!operations.length) throw new Error('apply 需要非空 operations')
      if (typeof args.baseRevision !== 'string' || !args.baseRevision) throw new Error('apply 需要 baseRevision：先调用 motion_edit {action:"get"}')
      if (operations.length > 200) throw new Error('一次最多执行 200 个时间线操作')

      let transaction = null
      let affected = null
      let historyWarning = null
      const committed = await commitTimeline(dir, {
        lockKey: project.lockKey,
        baseRevision: args.baseRevision,
        operations,
        dryRun: args.dryRun === true,
        afterCommit(saved, context) {
          if (context.revision === context.previousRevision) return
          affected = diffTimelines(context.current, saved)
```

</details>

**依据 2 · 源码核查**：[lib/index.js:8279-8298](https://github.com/fourzkw/dsh-drawai/blob/9352c4f4c4c6390c152c1405b9b3c8106941c2de/lib/index.js#L8279-L8298)

历史失败票据及签名冲突。

<details>
<summary>查看原文（20行）</summary>

```text
            })
          } catch (error) {
            historyWarning = {
              code: 'history_write_failed',
              message: '时间线已保存，但事务历史写入失败；本次修改暂时不能跨会话撤销：' + (error?.message || String(error)),
            }
            context.warnings.push(historyWarning)
          }
        },
      })
      if (committed.conflict) {
        throw new Error('revision conflict：baseRevision 是 ' + args.baseRevision + '，当前是 ' + committed.previousRevision
          + '。重新 motion_edit {action:"get"} 后再改，不能覆盖别人的修改。')
      }
      if (!affected) affected = diffTimelines(timeline, committed.timeline)
      const baseDetails = {
        success: true, dir, projectId, previousRevision: committed.previousRevision, revision: committed.revision,
        applied: committed.applied, warnings: committed.warnings, dryRun: args.dryRun === true,
        transactionId: args.dryRun === true ? null : transaction?.id || null,
        affected, historyWarning, timeline: summarizeTimeline(committed.timeline),
```

</details>

**依据 3 · 作者声明**：[README.md:60-71](https://github.com/fourzkw/dsh-drawai/blob/9352c4f4c4c6390c152c1405b9b3c8106941c2de/README.md#L60-L71)

作者描述画布存储、旧格式及导出。

<details>
<summary>查看原文（12行）</summary>

```text
画布文件保存在当前工作区。新建默认使用 `.drawai`；界面打开旧 `.drawio` 时会迁移到 `.drawai`，并保留原文件。格式、媒体目录和迁移限制见[原生画布与兼容说明](docs/native-canvas.md)。

## 常用工作流

### 画图和改图

画布支持形状、独立文字、表格、SVG 和位图节点，以及直线、折线、曲线、自环和悬空连线。可用多选、图层、顺序、对齐和页面切换整理内容；双击文字或表格编辑。

模型通过 `diagram_read` 读取结构、样式、选区与文件版本，通过 `diagram_apply` 增删或修改节点和边。对于并发编辑，`expectRevision` 可在文件版本不匹配时阻止写入。要成品图时用 `diagram_export` 在宿主侧直接导成 SVG / PNG —— 不需要打开画布，QQ、CLI 这类没有侧栏的通道也能用。

例如可以继续对话：

```

</details>

#### 缺口

- 本轮未实际制造事务历史失败并重开项目。
  **影响**：保存提示不能证明每次编辑均可恢复。
  **进一步探讨**：用合成副本分别核对过时修订、拒绝和历史异常。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · MP4 与可交接草稿有哪些受限条件？

**研究主题**：依赖、兼容与流程、缺陷与关键质疑

#### 完整回答

异步草稿需要查看任务状态；另一导出路线要求 FFmpeg 和已有整片或获准输入。独立轨道、字幕、预渲染与音频缺失以输出回执和编辑器打开结果核对。语音、Freesound 与录屏为可选外部素材，不在本轮代表任务；保留有授权的素材和原始文件。

#### 证据与依据

**依据 1 · 源码核查**：[lib/index.js:8738-8757](https://github.com/fourzkw/dsh-drawai/blob/9352c4f4c4c6390c152c1405b9b3c8106941c2de/lib/index.js#L8738-L8757)

任务与完成产物不混同，缺音频有回执。

<details>
<summary>查看原文（20行）</summary>

```text
        const timeline = readTimeline(dir)
        const subtitles = jsonValue(args.subtitles)
        const job = await startJianyingJob(dir, projectId,
          Array.isArray(subtitles) ? normalizeTimeline({ ...timeline, subtitles }) : timeline,
          { exec, name: args.name, source: 'motion_export' })
        return { summary: '已提交剪映工程导出（' + job.id + '），用 motion_render status 查进度',
          details: JSON.stringify({ jobId: job.id, status: job.status, timelineRevision: job.timelineRevision }) }
      }
      await assertMotionEnvironment(exec, { need: ['ffmpeg'] })
      const timeline = readTimeline(dir)
      const latest = latestDoneFilm(dir)
      if (!args.file && !latest) throw new Error('还没有渲染完成的整片，先 motion_render start 出一版')
      const result = await exportPackage({ dir, timeline, name: args.name || 'jianying', draft: Boolean(args.draft),
        subtitles: jsonValue(args.subtitles), film: args.file
          ? workspacePath(scope, isAbsolute(args.file) ? args.file : joinPath(dir, args.file))
          : workspacePath(scope, latest.output) })
      return { summary: '已导出 ' + result.shots.length + ' 镜 / ' + result.stems.length + ' 条音轨到 ' + result.folder
        + (result.subtitles ? '（含字幕 ' + result.subtitles + ' 条）' : '')
        + (result.missing.length ? '，缺 ' + result.missing.length + ' 个音频文件' : ''),
        details: JSON.stringify(result) }
```

</details>

**依据 2 · 作者声明**：[README.md:93-107](https://github.com/fourzkw/dsh-drawai/blob/9352c4f4c4c6390c152c1405b9b3c8106941c2de/README.md#L93-L107)

作者说明时间线和可选素材路径。

<details>
<summary>查看原文（15行）</summary>

```text
3. 在工作台素材区点「主轨」或「叠加轨」添加到播放头；同一素材可多次使用，每段独立保存裁入点、时长和变换。主轨片段改长会自动顺延后段，叠加冲突会自动分轨或换轨。按住 Ctrl/⌘ 或 Shift 可多选片段并编组；点任一成员选整组，纯叠加轨分组可整体平移，含主轨分组可整组删除但不能自由平移。未上轨、未被镜头参考占用的素材可从素材卡删除，画布原件不受影响。
4. 镜头卡可作为单镜动效参考；风格卡可设为整片默认风格，也可以在场景或片段的属性面板选局部风格，为相邻主轨片段加切点转场。
5. 在工作台预览并导出 MP4。要在剪映继续编辑，可选「导出剪映草稿」，保留画面分轨、独立音频和可编辑字幕；程序化场景与转场会预渲染，详见[导出与兼容说明](docs/motion-video.md#质量闭环与剪映导出)。导出不会回填或改写画布节点。

AI 通过 `motion_project` 建工程或导入素材后，默认会自动打开对应画布并进入剪辑工作台；`motion_edit` 可读取时间线并批量执行插入、分割、裁剪、移动、编组、解组、替换和删除，整批操作要么全部写入、要么全部不写。工作台 UI 与 AI 共用同一套底层时间线命令，避免两套剪辑语义；工作台保存普通片段编辑时也提交这批命令及 `baseRevision`，由宿主在工程锁内重放并原子写盘。已打开的工作台会轮询工程版本，自动同步 AI 写入的时间轴或新素材。多页画布会先切到 AI 指定的页面再打开工作台。

工程按画布文档的持久 ID 定位，翻页、改名、同工作区移动或重新打开都会回到同一工程。完整流程见[画布与剪辑工作台](docs/motion-video.md)。

### 本地视频、录屏与素材占位

在素材区点「导入本地视频」可导入 MP4、WebM、MOV 或 MKV。需要真实界面素材时，可让 AI 使用内置的 `drawai-screen-capture` 技能录制 Windows 界面，再把 MP4 导入同一工程。尚未拍摄的素材可以先在时间轴「加素材占位」，记录区间和采集要求，之后选中时间轴上的占位，在属性面板选择素材并点「填入空档」。详见[剪辑工作台指南](docs/motion-video.md#素材占位)。

### 配音与音效

画布音频节点负责保存和试听素材；从工作台「从画布添加」可把音频按播放头加入对应音轨，不需要连视频，时间轴再决定音量、淡入淡出等设置。`motion_voice` 可处理旁白，`motion_audio` 可分析节拍，`motion_audio_verify` 可回测成片音轨。
```

</details>

#### 缺口

- 无目标剪辑器、渲染环境及字幕/音频互操作测试。
  **影响**：路径由工具写出不能证明所交付草稿可继续编辑。
  **进一步探讨**：使用本地自制素材检查短片与副本草稿。

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 这套工作台有何可证伪的发布收益？

**研究主题**：效果与总成本、采用判断、新假设与验证

#### 完整回答

未验证假设：复用一份画布原稿能减少维护演示素材的来回更新。首次需准备兼容宿主与渲染组件；持续核资产、原稿、时间线和导出可用性；失败回用 SVG 和独立剪辑器。比较首次出片、二次修订和返工的耗时以及声画完整度，未实测。

#### 证据与依据

**依据 1 · 源码核查**：[lib/index.js:8738-8757](https://github.com/fourzkw/dsh-drawai/blob/9352c4f4c4c6390c152c1405b9b3c8106941c2de/lib/index.js#L8738-L8757)

实际后置验收可核对回执。

<details>
<summary>查看原文（20行）</summary>

```text
        const timeline = readTimeline(dir)
        const subtitles = jsonValue(args.subtitles)
        const job = await startJianyingJob(dir, projectId,
          Array.isArray(subtitles) ? normalizeTimeline({ ...timeline, subtitles }) : timeline,
          { exec, name: args.name, source: 'motion_export' })
        return { summary: '已提交剪映工程导出（' + job.id + '），用 motion_render status 查进度',
          details: JSON.stringify({ jobId: job.id, status: job.status, timelineRevision: job.timelineRevision }) }
      }
      await assertMotionEnvironment(exec, { need: ['ffmpeg'] })
      const timeline = readTimeline(dir)
      const latest = latestDoneFilm(dir)
      if (!args.file && !latest) throw new Error('还没有渲染完成的整片，先 motion_render start 出一版')
      const result = await exportPackage({ dir, timeline, name: args.name || 'jianying', draft: Boolean(args.draft),
        subtitles: jsonValue(args.subtitles), film: args.file
          ? workspacePath(scope, isAbsolute(args.file) ? args.file : joinPath(dir, args.file))
          : workspacePath(scope, latest.output) })
      return { summary: '已导出 ' + result.shots.length + ' 镜 / ' + result.stems.length + ' 条音轨到 ' + result.folder
        + (result.subtitles ? '（含字幕 ' + result.subtitles + ' 条）' : '')
        + (result.missing.length ? '，缺 ' + result.missing.length + ' 个音频文件' : ''),
        details: JSON.stringify(result) }
```

</details>

**依据 2 · 作者声明**：[README.md:91-99](https://github.com/fourzkw/dsh-drawai/blob/9352c4f4c4c6390c152c1405b9b3c8106941c2de/README.md#L91-L99)

作者给出基本工作流。

```text
1. 点画布顶栏「剪辑工作台」进入当前文档唯一的剪辑工程；空白画布也能进入。
2. 在工作台素材区点「＋ 从画布添加」多选当前页元素；也可以回到画布选中图表、图片、视频或成组元素，点「加入剪辑素材」。图片和视频优先使用原文件，静态元素按选区边界导出透明快照；音频节点会直接进入对应音轨。
3. 在工作台素材区点「主轨」或「叠加轨」添加到播放头；同一素材可多次使用，每段独立保存裁入点、时长和变换。主轨片段改长会自动顺延后段，叠加冲突会自动分轨或换轨。按住 Ctrl/⌘ 或 Shift 可多选片段并编组；点任一成员选整组，纯叠加轨分组可整体平移，含主轨分组可整组删除但不能自由平移。未上轨、未被镜头参考占用的素材可从素材卡删除，画布原件不受影响。
4. 镜头卡可作为单镜动效参考；风格卡可设为整片默认风格，也可以在场景或片段的属性面板选局部风格，为相邻主轨片段加切点转场。
5. 在工作台预览并导出 MP4。要在剪映继续编辑，可选「导出剪映草稿」，保留画面分轨、独立音频和可编辑字幕；程序化场景与转场会预渲染，详见[导出与兼容说明](docs/motion-video.md#质量闭环与剪映导出)。导出不会回填或改写画布节点。

AI 通过 `motion_project` 建工程或导入素材后，默认会自动打开对应画布并进入剪辑工作台；`motion_edit` 可读取时间线并批量执行插入、分割、裁剪、移动、编组、解组、替换和删除，整批操作要么全部写入、要么全部不写。工作台 UI 与 AI 共用同一套底层时间线命令，避免两套剪辑语义；工作台保存普通片段编辑时也提交这批命令及 `baseRevision`，由宿主在工程锁内重放并原子写盘。已打开的工作台会轮询工程版本，自动同步 AI 写入的时间轴或新素材。多页画布会先切到 AI 指定的页面再打开工作台。

工程按画布文档的持久 ID 定位，翻页、改名、同工作区移动或重新打开都会回到同一工程。完整流程见[画布与剪辑工作台](docs/motion-video.md)。
```

#### 缺口

- 没有渲染资源、修改次数和跨工具耗时样本。
  **影响**：不能宣称比独立编辑器便宜或可用于正式视频。
  **进一步探讨**：对照同一小样本的素材变更与导出结果。

[返回分类](../../views/categories/CONTENT-CREATION.md) · [返回首页](../../../README.md)
