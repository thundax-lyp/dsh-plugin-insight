# DrawAI

[返回分类](../../views/categories/CONTENT-CREATION.md) · [返回首页](../../../README.md)

源码版本：[e672a7a](https://github.com/fourzkw/dsh-drawai/tree/e672a7a780f97861696c1722768d30c09ea6e660)

<!-- BEGIN META -->
[![GitHub ★ 947](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=947&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/fourzkw/dsh-drawai) [![npm 30d 23,036](https://img.shields.io/static/v1?label=npm+30d&message=23%2C036&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-drawai) [![最新发布 2026-11-24](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-24&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-drawai)
<!-- END META -->

> **功能**：在 DSH 工作区共同编辑流程画布，宿主也可直接读写结构和导出检视图。

> **亮点**：工作区中的同一图允许人工和模型按结构交替编辑。新版宿主导出可在未打开浏览器时由落盘页生成检视图，见 [Q01](#research-q01)、[Q02](#research-q02)。

> **主要限制**：普通模型编辑可带版本前提，历史快照撤销可覆盖之后的普通编辑。工作副本仍是安全恢复的前提，见 [Q03](#research-q03)。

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
  - [Q01 · 维护者如何在原稿与评审图之间少做重复操作？](#detail-section-11)
  - [Q02 · 模型编辑如何保留可编辑文档？](#detail-section-12)
  - [Q03 · 普通保存、撤销和迁移何处需要人工保护？](#detail-section-13)
  - [Q04 · 可选视频会不会在只改图时隐式准备重环境？](#detail-section-14)
  - [Q05 · 宿主直接导出能否替代打开画布导出？](#detail-section-15)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：在 DSH 反复整理发布或故障处置流程，需要把可编辑原稿留在工作区，并交付给评审当前页图像。

在独立 draw.io 编辑器中手工改图并导出，独立保存源文件与评审图。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 | 
 | --- | --- | --- | 
 | 结构编辑 | 追踪已有节点、标签和边 | 带版本修改指定页 | 
 | 直接导出 | 输出当前落盘页图像 | 近似渲染，核查工作区范围 | 
 | 视频 | 预览和渲染工程 | 显式准备环境后才可使用 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 | 
 | --- | --- | --- | --- | 
 | Node 20+、匹配的 DSH 工具、文件及会话接口 | 基础 | 挂载工具并解析工作区路径 | 入口不能完整使用 | 
 | Web 侧栏与工作区文件接口 | 人工画布入口 | 打开或人工编辑原稿 | 宿主新导出无需浏览器实例 | 
 | Remotion 运行时和 FFmpeg | 视频功能 | 预览、渲染与检查 | 环境检查拒绝，需按可选子流程准备 | 

#### 启动步骤

 | 步骤 | 执行者与动作 | 成功判据或失败处理 | 
 | --- | --- | --- | 
 | 准备 | 复制原稿与必要媒体 | 记录活动路径、页和版本 | 
 | 编辑 | 读回一页并保留版本，只改一个步骤或连线 | 冲突即重读，不覆盖 | 
 | 交付 | 对照可编辑原稿与宿主导出的副本 | 人工核对指定页，图像失真改从原编辑器导出 | 
 | 恢复 | 保留冲突后的两个文件，手工恢复特定改动 | 以原稿独立副本为恢复点 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 | 
 | --- | --- | --- | --- | 
 | 首次 | 现有宿主与文件副本 | 核对版本、格式和工作区 | 不同宿主组合未运行 | 
 | 持续 | 模型调用与导出文件 | 人工点验关键节点及样式 | 复杂图返工未知 | 
 | 恢复 | 原图、媒体与独立编辑器 | 冲突时恢复副本 | 后续编辑不可依赖快照撤销 | 
 | 视频可选 | 运行时和 FFmpeg | 看配额和准备进度 | 工具文本估计首次下载约 370MB，实际依环境 | 

#### 效果

 | 效果项 | 当前证据支持 | 尚不能确定 | 
 | --- | --- | --- | 
 | 画布与模型操作 | 同一文件的语义工具和侧栏 | 跨进程同步风险 | 
 | 评审产物 | 宿主写入 SVG／PNG并返回图像信息 | 复杂样式是否一致 | 
 | 视频环境 | 查询与显式准备的分界 | 首次下载、取消清理和渲染耗时 |

> **思考**：普通模型编辑可带版本前提，历史快照撤销可覆盖之后的普通编辑。工作副本仍是安全恢复的前提，见 [Q03](#research-q03)。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：工作区中的同一图允许人工和模型按结构交替编辑。新版宿主导出可在未打开浏览器时由落盘页生成检视图，见 [Q01](#research-q01)、[Q02](#research-q02)。

把编辑、宿主图像生成和视频依赖准备分开。宿主返回导出降级提示，使交付效果可逐项核查。

<a id="detail-section-5"></a>

### 1.4 主要限制

普通模型编辑可带版本前提，历史快照撤销可覆盖之后的普通编辑。工作副本仍是安全恢复的前提，见 [Q03](#research-q03)。

<a id="detail-section-6"></a>

### 1.5 使用建议

有原稿副本的流程维护者先在指定页改一处并导出检查图。[Q03](#research-q03) 遇冲突保留两个版本，由维护者核对，不把快照撤销当作恢复。[Q05](#research-q05) 检视图存在视觉差异时改用独立编辑器。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

已确认固定版本工具接线、宿主导出和修订边界。真实宿主、复杂文件导出与视频性能未实测。

- 已检查：作者 README、包清单、源码路径 cordis.patch.yml、lib/client.js、lib/index.js、package.json 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：读根包、实际 lib 入口、Web 客户端接线、迁移及撤销、宿主直接导出和视频环境分流。
- 下一步：在获授权 DSH 用带文字和连线的副本测试编辑、冲突和近似导出，不把静态材料视为宿主验收。

**分析版本**

- **仓库**：[fourzkw/dsh-drawai](https://github.com/fourzkw/dsh-drawai)
- **版本号**：0.4.9（[固定提交 e672a7a](https://github.com/fourzkw/dsh-drawai/tree/e672a7a780f97861696c1722768d30c09ea6e660)）
- **版本日期**：2026-11-20（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

以人工编辑器导出的成品和宿主 SVG／PNG 对照复杂节点、连接线、字体与分页，验证近似导出的可交付范围，见 [Q05](#research-q05)。

在获授权 DSH 用带文字和连线的副本测试编辑、冲突和近似导出，不把静态材料视为宿主验收。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 581 | 44497 | — | — | 832743 |
| .js | source | 307 | 141869 | 118708 | 19461 | — |
| .mjs | source | 138 | 32028 | 27631 | 2775 | — |
| .jsx | source | 6 | 249 | 225 | 15 | — |
| .tsx | source | 549 | 132882 | 110547 | 21846 | — |
| .ts | source | 21 | 924 | 741 | 144 | — |
| .md | example | 1 | 5 | — | — | 193 |

</details>

**活跃度**

[![近30天新建 27](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=27&color=737b86&logo=github)](https://github.com/fourzkw/dsh-drawai/issues?q=is%3Aissue+created%3A2026-11-02T03%3A14%3A18.784Z..2026-12-02T03%3A14%3A18.784Z) [![近30天关闭 26](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=26&color=737b86&logo=github)](https://github.com/fourzkw/dsh-drawai/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-02T03%3A14%3A18.784Z..2026-12-02T03%3A14%3A18.784Z)

暂未获取：Issue 未关闭。

统计日期：2026-12-02。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：维护者能否保留流程图的可编辑原稿，同时把检查图交给评审，并在冲突时保护人工改动？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 维护者如何在原稿与评审图之间少做重复操作？

**研究主题**：场景与需求、贡献与相对优势

#### 完整回答

可以在能留住原稿的维护流程中限定使用。软件维护者通常先从会话产出发布或故障步骤，然后在工作区按页开图。Web 注册右侧栏页签，宿主的读工具返回节点、边及当前焦点信息。先读目标页后改一个节点，保留原文件让维护者接着调整。指定页和修订均需能读回核查，评审用导出另见 Q05。独立 draw.io 仍可完成整项流程，差异来自省去跨编辑器搬运同一个步骤，尚未量化时间。

#### 证据与依据

**依据 1 · 源码核查**：[package.json:72-86](https://github.com/fourzkw/dsh-drawai/blob/e672a7a780f97861696c1722768d30c09ea6e660/package.json#L72-L86)

宿主 peer、bundle 及 Web 注入。

<details>
<summary>查看原文（15行）</summary>

```text
  "peerDependencies": {
    "@deepseek-ai/dsh-tools": ">=0.1.0-rc.1 <0.1.0 || >=0.1.5-rc.1 <0.2.0-0 || >=0.2.0-rc.1 <0.3.0-0"
  },
  "dsh": {
    "bundle": {
      "patch": "./cordis.patch.yml"
    },
    "client": {
      "platform": "web",
      "inject": [
        "@deepseek-ai/dsh-client-ui-slots",
        "@deepseek-ai/dsh-client-ui-sidebar-right",
        "@deepseek-ai/dsh-api-workspace-files"
      ]
    }
```

</details>

**依据 2 · 源码核查**：[lib/client.js:21082-21101](https://github.com/fourzkw/dsh-drawai/blob/e672a7a780f97861696c1722768d30c09ea6e660/lib/client.js#L21082-L21101)

客户端侧栏实际注册。

<details>
<summary>查看原文（20行）</summary>

```text
        ctx.sidebarRightTabs.register({
          id: ID,
          kind: KIND,
          patterns: ['**/*.drawai', '**/*.drawio'],
          title: (address) => {
            const name = basename(address)
            return name.length > 0 && name !== KIND ? name : 'DrawAI 画布'
          },
          guide: [
            {
              order: 30,
              title: () => 'DrawAI 画布',
              description: () => '打开 .drawai / .drawio 画布；AI 与用户共同编辑，旧画布自动迁移',
            },
          ],
        }),
      )

      ctx.effect(() => ctx.slots.inject('sidebar.right.pane.tab', () => ctx.slots.register({ name: 'sidebar.right.pane.tab', key: ID }, CanvasBody)))
      ctx.effect(() => ctx.slots.inject('sidebar.right.pane.tab.title', () => ctx.slots.register({ name: 'sidebar.right.pane.tab.title', key: ID }, CanvasTitle)))
```

</details>

**依据 3 · 源码核查**：[lib/index.js:3198-3224](https://github.com/fourzkw/dsh-drawai/blob/e672a7a780f97861696c1722768d30c09ea6e660/lib/index.js#L3198-L3224)

读取结构、聚焦路径和分页。

<details>
<summary>查看原文（27行）</summary>

```text
  const readTool = defineTool({
    name: 'diagram_read',
    description:
      '读回工作区里的 DrawAI 画布（.drawio，就是 drawio 自己的 mxfile 格式）：节点 id/标签/形状/style 键，边 id/起点/终点/标签/画法/折点。做任何修改前先用它确认当前图。' +
      '文档存的是 drawio 的 style 键（dashed/dashPattern/edgeStyle/jettySize/libavoidRouting/exitX…/endArrow/strokeColor/shape=…），默认值省略；' +
      '返回体的 shape/dash/arrow/color/exit/entry/fontColor 是**从 style 串推导出来的便于阅读的名字**，改图请改 style 或对应 op 参数；' +
      'shape 为 svg 的节点（内容是一段内嵌 SVG 图形）额外带 svg 字段 = 那段标记，' +
      '而它 style 里的 image= 被省略成 «svg N 字符»（**别把省略后的 style 原样写回**，会被拦下；改内容用 diagram_apply 的 svg 参数）。' +
      'shape 为 image 的节点是用户粘贴/拖入的位图（png/jpeg/gif/webp），带 image:true，style 里的 image= 省略成 «image N 字符»。' +
      'notes 是这个文件里画布表示不了、但会原样保留的东西（多页、分组层级、外链图片…）。' +
      'layers 是图层表（顺序 = 叠放顺序；visible:false 的层在画布上不画，但里面的单元照旧读得到它们带 layer 字段）；加层/移层/改名/显示隐藏用 addLayer、setLayer、setLayerProps。' +
      '节点带 parent 说明它在某个容器（分组）里 —— 画布按绝对位置显示，所以移动容器不会带走子单元，要整组动就把它们一起写进 ids。' +
      'selection 是**用户此刻在画布上选中的单元 id**（按文件配对、按存在过滤；没人选就是空数组）—— 用户说"把这几个挪一下/换个颜色"时，"这几个"就是它们，别靠坐标猜。' +
      '返回的 revision 可以直接当 diagram_apply 的 expectRevision 用（读→改之间被别人动过就会被拦下）。' +
      '不传 path 时读的是**用户当前打开的那张画布**（返回里的 path 就是它）。' +
      '多页文件用 page（0 起）指定页；不传 = 用户正在看的那一页（没上报过则 0）。' +
      '返回里的 pageIndex / pageCount / pageNames 说明当前读到哪一页；page 字段仍是纸张尺寸 {w,h}（有写才有）。',
    parameters: {
      path: {
        type: 'string',
        description:
          '工作区相对路径或绝对路径。不传时读取当前会话明确聚焦的画布；没有焦点时请指定 path。',
      },
      page: {
        type: 'number',
        description:
          '多页文件里要读的页下标（从 0 起）。不传 = 用户画布当前页（聚焦上报）；越界会夹到合法范围。单页文件忽略。',
```

</details>

#### 缺口

- 真实宿主没有验收
  **影响**：安装和浏览器打开体验待证
  **进一步探讨**：在隔离 profile 核对实际侧栏和活动路径

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 模型编辑如何保留可编辑文档？

**研究主题**：功能与机制、工程质量与复用

#### 完整回答

结构输入支持改已有标签、移动和连线等操作。它明确要求目标路径，按页读现有文档，支持内容指纹前提；有旧基准则停止，进一步回读。布局按模式进行，有明确人为布局时不宜让模型重排。写回在现有文档上更新本次操纵的单元，代码另处更新路由并可能报告缺引擎降级。多页、多层、扩展样式和外部编辑器兼容依实际输入确认。

#### 证据与依据

**依据 1 · 源码核查**：[lib/index.js:3804-3836](https://github.com/fourzkw/dsh-drawai/blob/e672a7a780f97861696c1722768d30c09ea6e660/lib/index.js#L3804-L3836)

结构操作、地址与导出旧入口说明。

<details>
<summary>查看原文（33行）</summary>

```text
  const applyTool = defineTool({
    name: 'diagram_apply',
    description:
      '对工作区里的 DrawAI 画布文档施加一组结构化编辑（加节点/连边/改标签/改样式/移动/删除/高亮），然后自动布局并写回文件。布局默认由这里算；ops 里一旦自带几何（addNode 给了 x/y，或有 move）就不再重排，想重排请显式给 layout。' +
      'ops 的每一项形如 {op:"addNode", label?, as?, shape?, svg?, style?, keys?, data?, w?, h?, x?, y?, fontColor?} / ' +
      '{op:"addEdge", from?, to?, fromPoint?, toPoint?, as?, label?, points?, style?, dash?, arrow?, color?, exit?, entry?, jettySize?, edgeStyle?, line?, avoid?, fontSize?, fontColor?, keys?} / ' +
      '{op:"setLabel", id|ids, label} / {op:"setLabelPos", id, x?, y?, dx?, dy?, center?} / {op:"setStyle", id|ids, shape?, svg?, style?, keys?, w?, h?, dash?, arrow?, color?, exit?, entry?, jettySize?, edgeStyle?, line?, avoid?, fontSize?, fontColor?, clearPoints?} / ' +
      '{op:"setEdge", id, from?, to?, fromPoint?, toPoint?, points?} / {op:"order", id|ids, to:"front"|"back"|"up"|"down"} / ' +
      '{op:"duplicate", id|ids, dx?, dy?, withEdges?, layer?, as?} / {op:"addLayer", name?, as?} / {op:"setLayer", id|ids, layer} / {op:"setLayerProps", layer, name?, visible?, locked?} / ' +
      '{op:"export", format?:"svg"|"png", name?} / ' +
      '{op:"traceImage", image, removeBg, preset?, w?, h?, x?, y?, colors?, colorsDark?, colorsFill?, grid?, gridH?, scale?, epsilon?, minArea?, minRegionArea?, protectLuma?, majorityContrast?, bgColor?, as?, layer?} / ' +
      '{op:"move", id|ids, dx?, dy?, x?, y?} / {op:"remove", id|ids} / {op:"highlight", ids:[...]}；节点 id 省略时自动分配。' +
      '**改接一条边**用 setEdge（换 from/to 或某一端改成自由点）—— id、标签、标签位置、折点、端点约束全都留着；' +
      '不要 remove + addEdge 重画（那会把这些丢掉）。' +
      '**边上的文字压住线**时用 setLabelPos {id, center:true} 放回弧长中点，或用 {id, dy:12} 把它往上/下挪 12px' +
      '（x 是沿边比例 -1..1，0 = 中点；diagram_read 回 labelX/labelY 告诉你它现在在哪）。' +
      '**顺序**用 order（front 到最上面 / back / up / down，与画布右键同一套；它改的是文件里单元的先后）。' +
      '**再复制一份**用 duplicate（新 id + 整体平移两格，折点/端点约束/标签位置都带过去；默认连"两端都在复制范围内的边"一起复制）。' +
      '**图层**用 addLayer/setLayer/setLayerProps（加层、把单元移到别的层、改名/显示/隐藏/锁定；隐藏≠删除）。' +
      '**导出**用 export：format:"svg" 会让画布渲染一张 SVG 落在 .drawio 旁边、format:"png" 是浏览器下载；' +
      '这一步由画布执行，返回值里的 export.status 是 pending/done/downloaded/failed（pending = 画布还没刷新）。' +
      '**照着一张位图描矢量图**用 traceImage：{op:"traceImage", image:"ref.png", removeBg:false, x, y} 会真的读像素建成 svg 节点，' +
      '**不是凭印象重画**。默认 w/h = 原图像素尺寸（1:1）。' +
      '**removeBg 必填**（无 auto）：true=抠背景（先识纯色底，否则近白泛洪）；false=整图保留。' +
      '白底/纯色底图标通常 true；风景/照片/场景背景通常 false。' +
      '**调参**：先选 preset（' + TRACE_PRESET_NAMES.join('|') + '；lineart=插画线稿、photo=照片、simple=省字符、default=默认），' +
      '再按需覆盖 colors/colorsDark/scale/epsilon/grid/gridH/minArea/minRegionArea/protectLuma/majorityContrast/bgColor 等。' +
      '合并顺序：默认 ← preset ← 显式字段。' +
      '返回值里的 **trace[]** 是结构化指标（svgChars/bgRemoved/bgDetect/options/hint 等）；' +
      '质量不够就根据 hint remove 旧节点再 trace（改 preset 或字段）。' +
      '字符紧→scale:2/加大epsilon/preset:simple；线糊断→preset:lineart 或提高 protectLuma/colorsDark。' +
      '**一次改一组**就写 ids:[...]（setStyle/setLabel/move/remove 都收，move 的批量只收 dx/dy 相对位移）—— 用户说"把这几个换成绿色"时不要逐个发 op。' +
      '**引用刚建的那个**用 as:"名字"：{op:"addNode", label:"开始", as:"start"} 之后同一个 ops 数组里 from/to/id 可以直接写 "start"，不必猜自动分配的 n7。' +
```

</details>

**依据 2 · 源码核查**：[lib/index.js:4066-4088](https://github.com/fourzkw/dsh-drawai/blob/e672a7a780f97861696c1722768d30c09ea6e660/lib/index.js#L4066-L4088)

读指定文件、页和版本比较。

<details>
<summary>查看原文（23行）</summary>

```text
      const ops = Array.isArray(args.ops) ? args.ops.slice() : []
      if (ops.length === 0) throw new Error('ops must contain at least one operation')

      const sessionId = sessionIdOf(exec)
      assertCanvasPath(path)
      const pageArg = Number.isFinite(Number(args.page)) ? Number(args.page) : focusedPageFor(sessionId)
      const loaded = await loadDoc(path, sessionId, pageArg)
      const doc = loaded.doc

      // 乐观锁：`revision` 是**文件内容指纹**（见 loadDoc），把它传给 expectRevision 就能保证
      // "我读到的那一版"和"我现在要改的那一版"是同一份。
      //
      // 为什么需要：read 返回的 revision 原来在 AI 侧**没有任何用处**（409 只存在于画布保存那条
      // 路由上），于是"AI 读 → 用户在 drawio 里改 → AI 写"这条时序会把用户的改动**静默**覆盖掉。
      // 现在基线对不上就直接报错、**一个字节都不写**，让模型重读一次再改。
      const expect = typeof args.expectRevision === 'string' && args.expectRevision.length > 0 ? args.expectRevision : undefined
      if (expect !== undefined && expect !== doc.revision) {
        throw new Error(
          'revision conflict：你给的是 ' + expect + '，"' + loaded.absolute + '" 现在是 ' +
            (loaded.exists === true ? doc.revision : '(文件不存在)') +
            ' —— 别覆盖别人的改动。重新 diagram_read 一次，拿新的 revision 再改。',
        )
      }
```

</details>

**依据 3 · 源码核查**：[lib/index.js:4237-4276](https://github.com/fourzkw/dsh-drawai/blob/e672a7a780f97861696c1722768d30c09ea6e660/lib/index.js#L4237-L4276)

布局、路由与写回。

<details>
<summary>查看原文（40行）</summary>

```text
      if (mode === 'none') placeMissing(doc)
      else {
        const before = nodePositions(doc)
        autoLayout(doc, mode)
        const dropped = invalidateStalePoints(doc, before)
        if (dropped > 0) notes.push('~ 重排后端点位置变了，将重算 ' + dropped + ' 条自动路线')
      }
      // 写回：**在原文件上做无损写回**（只改我们拥有的单元，其余原文逐字节保留）。
      // revision 由文件内容算出来，不再是"我们自己 +1"—— 载体即真相，没有第二个计数器。
      // meta.pinned 的合并规则见下面那句注释。
      //
      // 这里曾经写的是 doc.meta = { engine, layout }，于是**第一次 AI 改图就把 pinned 擦掉了**：
      // 那一次没事（mode 已经是 'none'，人不人的位置都保住了），但从第二次起 pinned 读不到，
      // mode 回落到 'dagre-tb'，人手工摆好的版面被整张重排 —— 正是上面那个判断要防的事。
      // 教训：用整体赋值覆盖 meta 时，"没被显式处理"的字段会静默消失；新增 meta 字段时先看这里。
      const routingResult = documentRouter.update(routingBefore, doc)
      if (routingResult.unavailable !== undefined) {
        // 引擎整体不可用（最常见：从 git 装的包少了 lib/routing/vendor/*）时，写回照常进行，
        // 只是这次没有自动路线。回执里必须说清楚，否则模型会以为"改完就是没走线"。
        notes.push('~ 自动避障不可用（' + routingResult.unavailable + '）：这次保留现有折点，新画的边按直线写回')
      } else if (routingResult.failed.length) notes.push('~ 自动避障暂无可用通道：' + routingResult.failed.join(', '))
      doc.meta = Object.assign({}, doc.meta, { layout: mode }, pinned ? { pinned: true } : {})
      const rendered = renderDocText(loaded.text, doc, { page: loaded.pageIndex, format: isNativeCanvasPath(loaded.absolute) ? 'drawai' : 'drawio' })
      doc.revision = rendered.revision
      if (rendered.dropped.length > 0) notes.push('~ ' + rendered.dropped.length + ' 条边的两端都没有落点，已略过：' + rendered.dropped.join(', '))
      const policy = policyFor(sessionId)
      // 落盘前留一份"上一版"：AI 的改动**不在客户端的撤销历史里**（服务端推新版本时
      // 客户端会清空本地历史，免得一次 Ctrl+Z 把 AI 的改动悄悄顶掉），
      // 所以这边给一个一层的回退点，界面上对应「编辑 → 撤销 AI 改动」。
      if (loaded.exists === true && typeof loaded.text === 'string') {
        pushRevertSnapshot(snapshotKey(sessionId, loaded.absolute), { text: loaded.text, revision: doc.revision })
      }
      try {
        if (policy === undefined) await ctx.fs.writeText(loaded.target, rendered.text)
        else await ctx.fs.writeText(loaded.target, rendered.text, undefined, undefined, policy)
      } catch (error) {
        const scope = policy === undefined ? 'unresolved policy' : policy.mode + ' @ ' + String(policy.workspaceRoot)
        throw new Error('write "' + loaded.absolute + '" failed: ' + messageOf(error) + ' [sandbox: ' + scope + ']')
      }
      if (revertDepth(snapshotKey(sessionId, loaded.absolute)) > 0) {
```

</details>

#### 缺口

- 完整保真和进程外竞争未知
  **影响**：部分样式或次序可能需要原编辑器修复
  **进一步探讨**：用非临界样本往返一次，对两份图和原始文件

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 普通保存、撤销和迁移何处需要人工保护？

**研究主题**：缺陷与关键质疑、采用判断

#### 完整回答

普通模型写入带 expectRevision 时有明确冲突拒绝，参数缺省没有这个保护。普通撤销对快照版本不同时先比较后台任务节点，随后仍可把全部快照文本写回，普通人工改动可能被盖掉。后台任务自己的撤销更窄，只操作其创建的节点且检查后续编辑和连接。迁移检查会话策略、工作区目标及后台任务状态，满足条件才转原生路径。维护者应保留原件和媒体，冲突时保留不同文件并核对，迁移后记录活动路径。

#### 证据与依据

**依据 1 · 源码核查**：[lib/index.js:4075-4088](https://github.com/fourzkw/dsh-drawai/blob/e672a7a780f97861696c1722768d30c09ea6e660/lib/index.js#L4075-L4088)

冲突检查在 expectRevision 给出时执行。

<details>
<summary>查看原文（14行）</summary>

```text
      // 乐观锁：`revision` 是**文件内容指纹**（见 loadDoc），把它传给 expectRevision 就能保证
      // "我读到的那一版"和"我现在要改的那一版"是同一份。
      //
      // 为什么需要：read 返回的 revision 原来在 AI 侧**没有任何用处**（409 只存在于画布保存那条
      // 路由上），于是"AI 读 → 用户在 drawio 里改 → AI 写"这条时序会把用户的改动**静默**覆盖掉。
      // 现在基线对不上就直接报错、**一个字节都不写**，让模型重读一次再改。
      const expect = typeof args.expectRevision === 'string' && args.expectRevision.length > 0 ? args.expectRevision : undefined
      if (expect !== undefined && expect !== doc.revision) {
        throw new Error(
          'revision conflict：你给的是 ' + expect + '，"' + loaded.absolute + '" 现在是 ' +
            (loaded.exists === true ? doc.revision : '(文件不存在)') +
            ' —— 别覆盖别人的改动。重新 diagram_read 一次，拿新的 revision 再改。',
        )
      }
```

</details>

**依据 2 · 源码核查**：[lib/index.js:5011-5021](https://github.com/fourzkw/dsh-drawai/blob/e672a7a780f97861696c1722768d30c09ea6e660/lib/index.js#L5011-L5021)

后台任务撤销限于未修改未连接节点。

<details>
<summary>查看原文（11行）</summary>

```text
  async function undoDrawingTask(job) {
    return documents.run(job.scope.drawioAbs, async () => {
      const loaded = await loadTaskDocument(job)
      const node = loaded.doc.nodes.find((item) => item.data?.drawaiTaskId === job.id)
      if (!node) return
      if (stableValue(node) !== stableValue(job.createdNode)) throw new Error('生成节点已被修改，请在画布中撤销或删除，避免丢失后续编辑')
      if (loaded.doc.edges.some((edge) => edge.from === node.id || edge.to === node.id)) throw new Error('生成节点已连接新连线，请在画布中处理')
      loaded.doc.nodes = loaded.doc.nodes.filter((item) => item.id !== node.id)
      loaded.doc.drawOrder = (loaded.doc.drawOrder || []).filter((id) => id !== node.id)
      await writeTaskDocument(job, loaded, null, [node.id])
    })
```

</details>

**依据 3 · 源码核查**：[lib/index.js:5454-5479](https://github.com/fourzkw/dsh-drawai/blob/e672a7a780f97861696c1722768d30c09ea6e660/lib/index.js#L5454-L5479)

迁移保护及活动路径变化。

<details>
<summary>查看原文（26行）</summary>

```text
        let openPath = rawPath
        let migratedTo
        if (body.autoMigrate === true && policyFor(sessionId)?.mode !== 'read-only' && /\.drawio$/i.test(rawPath)) {
          const sourceAbsolute = absoluteHint(readTarget, rawPath)
          const destination = await resolveTarget(nativeCanvasPath(rawPath), sessionId)
          const rootTarget = await ctx.fs.resolve(readRoot)
          if (!ctx.fs.contains(rootTarget, destination)) throw new Error('迁移目标超出工作区')
          const destinationAbsolute = absoluteHint(destination, nativeCanvasPath(rawPath))
          const scope = { sessionId, workspaceRoot: readRoot, path: rawPath, drawioAbs: sourceAbsolute }
          await documents.run(sourceAbsolute, () => documents.run(destinationAbsolute, async () => {
            if (existsSync(sourceAbsolute)) {
              if (!drawingTasks.canMigrateCanvas(scope, sourceAbsolute) || !videoExports.canMigrateCanvas(scope)) {
                return
              }
            }
            await migrateCanvasFile({ fs: ctx.fs, source: readTarget, destination,
              sourcePath: sourceAbsolute, destinationPath: destinationAbsolute, policy: policyFor(sessionId) })
            if (existsSync(sourceAbsolute)) {
              drawingTasks.migrateCanvas(scope, sourceAbsolute, destinationAbsolute)
              videoExports.migrateCanvas(scope, destinationAbsolute)
            }
            openPath = nativeCanvasPath(rawPath)
            migratedTo = destinationAbsolute
          }))
        }
        const loaded = await loadDoc(openPath, sessionId, body.page)
```

</details>

**依据 4 · 源码核查**：[lib/index.js:5653-5681](https://github.com/fourzkw/dsh-drawai/blob/e672a7a780f97861696c1722768d30c09ea6e660/lib/index.js#L5653-L5681)

快照整文本回写。

<details>
<summary>查看原文（29行）</summary>

```text
      const key = snapshotKey(sessionId, revertAbsolute)
      const stack = revertSnapshots.get(key)
      const snapshot = stack === undefined || stack.length === 0 ? undefined : stack[stack.length - 1]
      if (snapshot === undefined) {
        sendJson(res, 200, { ok: false, error: '这张画布没有可退回的 AI 改动了' })
        return
      }
      if (contentHash(revertCurrent) !== snapshot.revision) {
        const taskNodes = (text) => {
          const first = parseMxfile(text), nodes = []
          for (let page = 0; page < first.pageCount; page++) nodes.push(...parseMxfile(text, { page }).doc.nodes.filter((node) => node.data?.drawaiTaskId))
          return nodes
        }
        if (stableValue(taskNodes(revertCurrent)) !== stableValue(taskNodes(snapshot.text))) {
          sendJson(res, 409, { ok: false, error: 'AI 改动后已有后台生成或编辑的结果，请先在任务队列中撤销生成，避免整页回退丢失结果' }); return
        }
      }
      const policy = policyFor(sessionId)
      try {
        if (policy === undefined) await ctx.fs.writeText(revertTarget, snapshot.text)
        else await ctx.fs.writeText(revertTarget, snapshot.text, undefined, undefined, policy)
      } catch (error) {
        sendJson(res, 500, { ok: false, error: 'write failed: ' + messageOf(error) })
        return
      }
      // 退一步：把这一层弹掉（界面上的「撤销 AI 改动」可以接着按，read 的 revertSteps 是剩余步数）。
      stack.pop()
      if (stack.length === 0) revertSnapshots.delete(key)
      sendJson(res, 200, { ok: true, revision: contentHash(snapshot.text), path: revertAbsolute, stepsLeft: revertDepth(key) })
```

</details>

#### 缺口

- 实际人工编辑碰撞窗口未运行
  **影响**：可能丢普通后续改动
  **进一步探讨**：用独立工作副本测过期版本及同一页冲突，保留两份文件

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 可选视频会不会在只改图时隐式准备重环境？

**研究主题**：依赖、兼容与流程、效果与总成本

#### 完整回答

当前根包启动画布仍依赖 Node、宿主接口和必要时的 Web 侧栏。视频相关入口另设环境检查，在所查分支以不允许下载的方式确认 FFmpeg 和运行时；缺件报错指向 motion_setup。status 检查状态，prepare 依序准备运行时及 FFmpeg 并传递中止信号。工具描述的约 260MB 和 110MB 是估计，缓存、实际流量、重试和取消后的残留仍需核对。视频 render 对任务有工程绑定并返回任务状态，样片成品仍可能需要显式应用至节点。只试流程画布就可把视频排除。

#### 证据与依据

**依据 1 · 源码核查**：[package.json:61-86](https://github.com/fourzkw/dsh-drawai/blob/e672a7a780f97861696c1722768d30c09ea6e660/package.json#L61-L86)

基础版本、依赖及客户接线。

<details>
<summary>查看原文（26行）</summary>

```text
  "engines": {
    "node": ">=20"
  },
  "dependencies": {
    "@babel/parser": "7.28.5",
    "@babel/traverse": "7.28.5",
    "@resvg/resvg-js": "^2.6.2",
    "parse5": "7.3.0",
    "postcss": "8.5.32",
    "npm": "10.9.4"
  },
  "peerDependencies": {
    "@deepseek-ai/dsh-tools": ">=0.1.0-rc.1 <0.1.0 || >=0.1.5-rc.1 <0.2.0-0 || >=0.2.0-rc.1 <0.3.0-0"
  },
  "dsh": {
    "bundle": {
      "patch": "./cordis.patch.yml"
    },
    "client": {
      "platform": "web",
      "inject": [
        "@deepseek-ai/dsh-client-ui-slots",
        "@deepseek-ai/dsh-client-ui-sidebar-right",
        "@deepseek-ai/dsh-api-workspace-files"
      ]
    }
```

</details>

**依据 2 · 源码核查**：[lib/index.js:7228-7249](https://github.com/fourzkw/dsh-drawai/blob/e672a7a780f97861696c1722768d30c09ea6e660/lib/index.js#L7228-L7249)

视频可用性检查不下载。

<details>
<summary>查看原文（22行）</summary>

```text
  // 以前第一次 motion_preview 会在拼图时**静默下载** 110MB FFmpeg（motion_render 更早还要装 259MB 运行时），
  // 而下载发生在一次工具调用的 await 里：没有进度、宿主不能中止、慢网络下能卡几十分钟。
  // 现在安装归 motion_setup 显式执行，其它工具在环境没就绪时立刻给出可操作提示。
  async function assertMotionEnvironment(exec, options = {}) {
    const need = options.need || ['runtime', 'ffmpeg']
    const problems = []
    if (need.includes('runtime')) {
      const runtime = videoRuntimeState()
      if (!runtime.ready) problems.push('视频运行时未安装（' + runtime.directory + '）')
    }
    if (need.includes('ffmpeg')) {
      try {
        await ensureFfmpeg({ allowDownload: false, signal: exec?.signal })
      } catch (error) {
        exec?.signal?.throwIfAborted()
        const detail = String(error?.message || '').split('\n')[0].slice(0, 160)
        problems.push('FFmpeg 不可用' + (detail ? '（' + detail + '）' : ''))
      }
    }
    if (problems.length === 0) return
    throw new Error('视频环境未就绪：' + problems.join('；')
      + '。请先调用 motion_setup（action: "prepare"）准备环境（首次约需下载 260MB 视频运行时与 110MB FFmpeg，可随时取消），完成后再重试当前操作。')
```

</details>

**依据 3 · 源码核查**：[lib/index.js:7253-7300](https://github.com/fourzkw/dsh-drawai/blob/e672a7a780f97861696c1722768d30c09ea6e660/lib/index.js#L7253-L7300)

status 和 prepare 分流与下载提示。

<details>
<summary>查看原文（48行）</summary>

```text
  ctx.effect(() => registerHostTool(defineTool({
    name: 'motion_setup',
    description: '检查或准备视频环境（独立的 Remotion 运行时 + FFmpeg），**不渲染、不改工程**。status 只读：报两件组件是否就绪、装在哪、缺什么；prepare 联网补齐缺失部分（首次约 260MB 运行时 + 110MB FFmpeg），返回每一步进度与最终版本，可随时取消。motion_preview / motion_render / motion_qa / motion_export 在环境未就绪时会直接拒绝并提示先跑这里——不再在工具调用里静默下载大文件（issue #57）。',
    parameters: { action: { type: 'string', enum: ['status', 'prepare'], required: true } },
    output: { schema: { type: 'object', additionalProperties: false, properties: { summary: { type: 'string', required: true }, details: { type: 'string', required: true } } },
      render: (_args, value) => [{ type: 'text', text: value.summary + '\n' + value.details }] },
    async execute(args, exec) {
      const action = args.action === 'prepare' ? 'prepare' : 'status'
      const runtime = videoRuntimeState()
      if (action === 'status') {
        let ffmpegError = null
        try {
          await ensureFfmpeg({ allowDownload: false, signal: exec.signal })
        } catch (error) {
          exec.signal?.throwIfAborted()
          ffmpegError = String(error?.message || '').split('\n')[0].slice(0, 200)
        }
        const state = ffmpegState()
        const ffmpeg = state.status === 'ready'
          ? { ready: true, path: state.path, source: state.source, version: state.version }
          : { ready: false, error: ffmpegError || state.error || '未找到可用的 FFmpeg' }
        const ready = runtime.ready && ffmpeg.ready
        return { summary: ready ? '视频环境已就绪' : '视频环境未就绪',
          details: JSON.stringify({
            ready,
            runtime: { ready: runtime.ready, directory: runtime.directory },
            ffmpeg,
            cache: { runtime: videoRuntimeDirectory(), ffmpeg: ffmpegCacheDirectory() },
            next: ready ? undefined : '调用 motion_setup {action:"prepare"} 准备缺失组件；本机已有 FFmpeg 时优先用 DRAWAI_FFMPEG_PATH 指定（需 5.1+），离线安装运行时可用 DRAWAI_RUNTIME_REGISTRY 设置镜像',
          }) }
      }
      const started = Date.now()
      const steps = []
      // 进度只留最近 50 条，同时写 stderr：宿主拿不到工具内进度，日志至少能用于事后排查。
      const onProgress = (event) => {
        const message = typeof event?.message === 'string' ? event.message : ''
        if (!message || steps[steps.length - 1] === message) return
        steps.push(message)
        if (steps.length > 50) steps.splice(0, steps.length - 50)
        console.error('[drawai] ' + message)
      }
      const directory = await ensureVideoRuntime({ signal: exec.signal, onProgress })
      const binary = await ensureFfmpeg({ signal: exec.signal, onProgress })
      const state = ffmpegState()
      const seconds = Math.round((Date.now() - started) / 1000)
      return { summary: '视频环境已就绪（用时 ' + seconds + ' 秒）',
        details: JSON.stringify({ runtime: { ready: true, directory },
          ffmpeg: { ready: true, path: binary, source: state.source, version: state.version }, steps }) }
```

</details>

**依据 4 · 源码核查**：[lib/index.js:7381-7395](https://github.com/fourzkw/dsh-drawai/blob/e672a7a780f97861696c1722768d30c09ea6e660/lib/index.js#L7381-L7395)

任务绑定、状态和取消。

<details>
<summary>查看原文（15行）</summary>

```text
      let dir = projectDirOf(node, scope)
      if (args.action === 'status') {
        const job = motionJobs.get(args.jobId)
        if (!job || job.dir !== dir) throw new Error('找不到当前工程的任务 ' + args.jobId)
        const mix = job.mix ? describeMix(job.mix) : (job.mixError ? '响度归一失败：' + job.mixError : '')
        const next = job.kind === 'pilot' && job.status === 'done'
          ? '样片文件不会自动显示在画布：在当前画布页创建或复用独立「样片」视频节点，记下其 ID，然后调用 motion_render {action:"apply",nodeId:"样片节点 ID",jobId:"' + job.id + '",source:"pilot"}；核对结果并告知用户。'
          : undefined
        return { summary: '渲染任务：' + job.status + (job.message ? ' · ' + job.message : '') + (mix ? ' · ' + mix : '') + (job.browser?.version ? ' · 浏览器 ' + job.browser.version : ''), details: JSON.stringify({ ...job, ...(next ? { next } : {}) }) }
      }
      if (args.action === 'cancel') {
        if (policyFor(scope.sessionId)?.mode === 'read-only') throw new Error('当前会话为只读')
        const job = motionJobs.get(args.jobId)
        if (!job || job.dir !== dir) throw new Error('找不到当前工程的任务 ' + args.jobId)
        motionJobs.cancel(args.jobId); return { summary: '已请求取消', details: JSON.stringify({ jobId: args.jobId }) }
```

</details>

#### 缺口

- 真实耗时与取消清理未知
  **影响**：选择视频会增加空间和维护
  **进一步探讨**：在隔离环境只读核查依赖状态，再决定是否准备

<a id="research-q05"></a>

<a id="detail-section-15"></a>

### Q05 · 宿主直接导出能否替代打开画布导出？

**研究主题**：采用判断、贡献与相对优势、缺陷与关键质疑、新假设与验证

#### 完整回答

新版 diagram_export 可以读取已落盘的指定页构建 SVG 或栅格化成 PNG，需可写会话。它拦画布后缀，使用宿主文件句柄核对工作区目标，写入文件后返回尺寸、字节、近似样式及部分告警。旧 diagram_apply 的 export 操作仍另有画布回执：执行依赖客户端，pending 不能视作文件存在。新路径适合简明评审图，在字体、复杂节点或外链媒体敏感时应保留原文件并逐处比对。

#### 证据与依据

**依据 1 · 源码核查**：[lib/index.js:3820-3824](https://github.com/fourzkw/dsh-drawai/blob/e672a7a780f97861696c1722768d30c09ea6e660/lib/index.js#L3820-L3824)

客户端 export 操作的回执语义。

```text
      '**顺序**用 order（front 到最上面 / back / up / down，与画布右键同一套；它改的是文件里单元的先后）。' +
      '**再复制一份**用 duplicate（新 id + 整体平移两格，折点/端点约束/标签位置都带过去；默认连"两端都在复制范围内的边"一起复制）。' +
      '**图层**用 addLayer/setLayer/setLayerProps（加层、把单元移到别的层、改名/显示/隐藏/锁定；隐藏≠删除）。' +
      '**导出**用 export：format:"svg" 会让画布渲染一张 SVG 落在 .drawio 旁边、format:"png" 是浏览器下载；' +
      '这一步由画布执行，返回值里的 export.status 是 pending/done/downloaded/failed（pending = 画布还没刷新）。' +
```

**依据 2 · 源码核查**：[lib/index.js:4400-4437](https://github.com/fourzkw/dsh-drawai/blob/e672a7a780f97861696c1722768d30c09ea6e660/lib/index.js#L4400-L4437)

宿主渲染、权限和目标校验。

<details>
<summary>查看原文（38行）</summary>

```text
      const sessionId = sessionIdOf(exec)
      const path =
        typeof args.path === 'string' && args.path.trim().length > 0 ? args.path : focusedPathFor(sessionId)
      if (!path) throw new Error('未指定画布路径且当前会话没有聚焦画布，请传入 path 或先打开目标画布')
      assertCanvasPath(path)
      // 导出会往工作区写文件：只读会话里不放行（与其它会写盘的工具同一道闸）。
      if (policyFor(sessionId)?.mode === 'read-only') throw new Error('当前会话为只读，不能导出文件')
      const pageArg = Number.isFinite(Number(args.page)) ? Number(args.page) : focusedPageFor(sessionId)
      const loaded = await loadDoc(path, sessionId, pageArg)
      if (!loaded.exists) throw new Error('画布不存在：' + loaded.absolute)
      const format = String(args.format || 'svg').toLowerCase() === 'png' ? 'png' : 'svg'

      const built = buildExportSvg(loaded.doc, {
        theme: args.theme,
        background: args.background,
        padding: args.padding,
      })
      if (built.stats.nodes === 0 && built.stats.edges === 0) {
        throw new Error('画布是空的（0 个节点、0 条连线），没有可导出的内容')
      }

      // 输出位置：缺省落在画布旁边、同名换扩展名 —— 用户找得到，也不污染工作区根目录。
      const dir = dirnamePath(loaded.absolute)
      const base = basenamePath(loaded.absolute).replace(/\.(drawio|drawai)$/i, '')
      const outArg = typeof args.out === 'string' && args.out.trim().length > 0 ? args.out.trim() : ''
      const target =
        outArg.length === 0 ? joinPath(dir, base + '.' + format) : isAbsolute(outArg) ? outArg : resolvePath(dir, outArg)
      // 导出写的是成品图：out 指到画布文件上等于把图覆盖掉（svg 覆盖 .drawio 之后画布就打不开了）。
      if (/\.(drawio|drawai)$/i.test(target)) {
        throw new Error('导出不能覆盖画布文件：' + target + '；out 请用 .svg / .png 结尾')
      }
      // contains()/processPath() 吃的是**目标句柄**，不是路径串：传裸字符串时 processPath
      // 会退化成字面量 "undefined"，relative() 于是永远判成越界 —— 任何路径都导不出去（issue #40）。
      // 所以闸门用句柄，下面 relativePath() 要的字符串单独从 rootTarget 取。
      const rootTarget = await ctx.fs.resolve(workspaceRootOf(sessionId))
      const root = ctx.fs.processPath(rootTarget)
      const outTarget = await ctx.fs.resolve(target)
      if (!ctx.fs.contains(rootTarget, outTarget)) throw new Error('导出路径超出工作区：' + target)
```

</details>

**依据 3 · 源码核查**：[lib/index.js:4438-4472](https://github.com/fourzkw/dsh-drawai/blob/e672a7a780f97861696c1722768d30c09ea6e660/lib/index.js#L4438-L4472)

写盘和近似保真回执。

<details>
<summary>查看原文（35行）</summary>

```text
      await mkdir(dirnamePath(target), { recursive: true })

      let width = built.width
      let height = built.height
      let bytes = 0
      if (format === 'svg') {
        await writeFile(target, built.svg, 'utf8')
        bytes = Buffer.byteLength(built.svg, 'utf8')
      } else {
        const raster = await rasterizeSvgToPng(built.svg, { scale: args.scale })
        await writeFile(target, raster.png)
        width = raster.width
        height = raster.height
        bytes = raster.png.length
      }

      const rel = relativePath(root, target)
      const warnings = built.warnings.slice(0, 20)
      const warningCount = built.warnings.length
      return {
        summary:
          '已导出 ' + format.toUpperCase() + '：' + rel + '（' + Math.round(width) + '×' + Math.round(height) + '）' +
          (warningCount > 0
            ? '，' + warningCount + ' 条降级提示见 details' + (warningCount > warnings.length ? '（只列前 ' + warnings.length + ' 条）' : '')
            : ''),
        details: JSON.stringify({
          path: rel,
          absolute: target,
          format: format,
          width: Math.round(width),
          height: Math.round(height),
          bytes: bytes,
          fidelity: 'approximate',
          nodes: built.stats.nodes,
          edges: built.stats.edges,
```

</details>

#### 缺口

- 复杂图像输出未对照
  **影响**：可能失真且回执不能替代人工查看
  **进一步探讨**：同页比对标签、连线、字体和自定义节点

[返回分类](../../views/categories/CONTENT-CREATION.md) · [返回首页](../../../README.md)
