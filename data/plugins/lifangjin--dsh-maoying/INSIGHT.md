# 毛颖

[返回分类](../../views/categories/CONTENT-CREATION.md) · [返回首页](../../../README.md)

源码版本：[7184392](https://github.com/lifangjin/dsh-maoying/tree/7184392f8d8138e0cc4232f35d5c45b3d72be946)

<!-- BEGIN META -->
[![GitHub ★ 33](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=33&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/lifangjin/dsh-maoying) [![npm 30d 4,911](https://img.shields.io/static/v1?label=npm+30d&message=4%2C911&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-maoying) [![最新发布 2026-12-01](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-01&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-maoying)
<!-- END META -->

> **功能**：以本地文件维护连载的章纲、正文和伏笔账本，在 DSH 创作台审稿协作并导出作品。

> **亮点**：[Q01](#research-q01) 把章节、账本和协作批改放入可审计文件，面板对旧版本提交有防护。

> **主要限制**：[Q02](#research-q02) 作者写作归属是工作流约定，面板检查基线也依赖调用者传入指纹。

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
  - [Q01 · 作者已写好章纲时，如何进入连载章节工作？](#detail-section-11)
  - [Q02 · 人工在另一个编辑器修改正文后，面板怎样处理旧稿？](#detail-section-12)
  - [Q03 · 可独立保留什么产物，宿主挂载失败的影响是怎样？](#detail-section-13)
  - [Q04 · 什么时候值得将长篇手工目录交给毛颖？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：使用本地目录创作、需要章纲与伏笔连续性的连载作者。

使用普通 Markdown 文件、手工伏笔表格和单独的导出软件。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
|---|---|---|
| 创作台 | 组织章节和注记 | 需维护作者边界 |
| CLI 导出 | 生成独立成品 | 检查章节顺序 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
|---|---|---|---|
| 兼容 DSH | 创作台必要 | 预设和宿主界面 | 使用本地文件及 CLI |
| 本地作者稿件 | 必要 | 章纲和正文 | 准备授权样例 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
|---|---|---|
| 写作 | 读章纲和节拍，明确笔权 | 保留独立快照 |
| 审读 | 检查冲突和导出卷序 | 对照原文和版式 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
|---|---|---|---|
| 初次 | 兼容宿主和模型 | 整理本地目录 | 实际成本未知 |
| 持续 | 模型与文件资源 | 维护账本和审稿 | 无节时数据 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
|---|---|---|
| 章节改写 | 基线冲突与原子落盘 | 并行窗口实测 |
| 作品交付 | 导出三种本地格式 | 实际阅读器保真 |

> **思考**：[Q02](#research-q02) 作者写作归属是工作流约定，面板检查基线也依赖调用者传入指纹。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01) 把章节、账本和协作批改放入可审计文件，面板对旧版本提交有防护。

[Q02](#research-q02) 面板保存有基线校验，旧调用省略指纹时不享受该判断。

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q02](#research-q02) 作者写作归属是工作流约定，面板检查基线也依赖调用者传入指纹。

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q04](#research-q04) 用有权试用的短篇及人工副本检查章节与账本。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

已证条件写入和导出形态。未验证作者约定、审校质量或阅读器。

- 已检查：作者 README、包清单、源码路径 README.md、bin/maoying.mjs、cordis.patch.yml、index.mjs、lib/client.js、lib/panel-core.mjs、package.json 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定根包 v0.1.41 的章节创建、创作台编辑、并发保护和导出。作者可选的笔权约定按作者说明评估，未运行宿主或模型。
- 下一步：核对外部改写的冲突处理、两章导出和最终阅读。

**分析版本**

- **仓库**：[lifangjin/dsh-maoying](https://github.com/lifangjin/dsh-maoying)
- **版本号**：0.1.41（[固定提交 7184392](https://github.com/lifangjin/dsh-maoying/tree/7184392f8d8138e0cc4232f35d5c45b3d72be946)）
- **版本日期**：2026-12-01（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q04](#research-q04) 验证把账本更新关联到已验收正文章节版本，能否减少下章的设定错误。

核对外部改写的冲突处理、两章导出和最终阅读。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 14 | 1599 | — | — | 46420 |
| .mjs | source | 11 | 6768 | 4360 | 2071 | — |
| .js | source | 1 | 4244 | 3545 | 805 | — |
| .mjs | test | 14 | 6653 | 5244 | 832 | — |

</details>

**活跃度**

[![Issue 未关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/lifangjin/dsh-maoying/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 1](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=1&color=737b86&logo=github)](https://github.com/lifangjin/dsh-maoying/issues?q=is%3Aissue+created%3A2026-11-07T02%3A09%3A08.030Z..2026-12-07T02%3A09%3A08.030Z) [![近30天关闭 1](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=1&color=737b86&logo=github)](https://github.com/lifangjin/dsh-maoying/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-07T02%3A09%3A08.030Z..2026-12-07T02%3A09%3A08.030Z)



统计日期：2026-12-07。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：连载作者怎样以本地章节、章纲和伏笔账本协作，检查人工改稿没有被覆盖，并交付可读副本？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 作者已写好章纲时，如何进入连载章节工作？

**研究主题**：场景与需求、功能与机制、贡献与相对优势

#### 完整回答

作者把正文和提要组织为本地目录，配套角色、时间线、伏笔等账本。从章纲建章时，处理器确认章纲存在，拒绝覆盖已有章，从文件名生成卷号和序号并留下待写状态。作者说明可选择全由本人写，模型只协助审校和回填账本；这是一种工作流约定，当前题不证明其所有工具路径均能强制执行。相比在聊天里堆概述，清楚地有章节文件和稿件归属。

#### 证据与依据

**依据 1 · 源码核查**：[lib/panel-core.mjs:775-795](https://github.com/lifangjin/dsh-maoying/blob/7184392f8d8138e0cc4232f35d5c45b3d72be946/lib/panel-core.mjs#L775-L795)

找章纲、拒绝覆盖和生成待写章。

<details>
<summary>查看原文（21行）</summary>

```text
export function createChapterFromOutline(novelDir, file) {
  const stem = outlineStemOf(file)
  const key = chapterSortKey(stem)
  const target = path.join(path.resolve(novelDir), 'chapters', `${stem}.md`)
  if (existsSync(target)) fail(409, `章节已存在：chapters/${stem}.md——无需重复建章`)
  const outline = readOutline(novelDir, stem)
  if (outline === null) fail(404, `章纲不存在：outlines/${stem}.md`)
  const title = outlineTitleOf(outline.body)
  const lines = [
    '---',
    `volume: ${canonicalVolume(key.vol)}`,
    `num: ${key.num}`,
    `title: ${yamlScalar(title)}`,
    'status: pending',
    `summary: ${yamlScalar('')}`,
    ...FIVE_DIM_KEYS.map((k) => `${k}: ${yamlScalar('')}`),
    '---',
  ]
  mkdirSync(path.dirname(target), { recursive: true })
  writeAtomic(target, `${lines.join('\n')}\n`)
  return { ok: true, file: `${stem}.md`, title }
```

</details>

**依据 2 · 作者声明**：[README.md:89-99](https://github.com/lifangjin/dsh-maoying/blob/7184392f8d8138e0cc4232f35d5c45b3d72be946/README.md#L89-L99)

作者声明写作模式和账本工作内容。

<details>
<summary>查看原文（11行）</summary>

```text
## 共创模式（作者亲笔）

不是谁都想让 AI 代笔。project.yml 的 `mode` 键决定正文归谁写，三种模式一句话：`ai-draft`（默认）AI 代笔，走 Writing 六步法；`co-write` 逐章指派谁写，主编动笔前先问清本章归谁；`author-draft` 全书作者亲笔，毛颖只备料、审稿、记账，永不代写。

author-draft 下的协作循环——你只管写，交稿即接管杂务：

> 第 5 章写完了，贴给你。（正文直接粘进对话，或者说一声第 X 章写完、指个文件）

主编收稿后你会拿到三样东西：**审校意见清单**（只挑问题、不代改，改不改随你）、**账本回填**（伏笔/时间线/关系/记忆/线索五本账按你正文实际发生的记，计划外的改动也能认领，来源标 `backfill`）、**下一章章纲**（`novel/outlines/vXX-cXXX.md`，拿着就能写）。圣域纪律：`chapters/` 正文唯作者可改，agent 至多更新 frontmatter 的 summary 与五维字段，且先建议后动手。

配套命令：`maoying brief <dir> <章号>` 打包写作卡（章纲 + 前章结尾 + 角色卡 + 活跃伏笔，带去任意编辑器或其他 AI），`maoying check <dir>` 做零模型静态体检（frontmatter 完整性、伏笔章号引用与超期、章纲钩子小节、时间线乱序、AI 味统计（句式重复/比喻密度/句长节奏）、拍板账校验等，不调模型——LLM 审校走主编）。
```

</details>

**依据 3 · 作者声明**：[README.md:121-126](https://github.com/lifangjin/dsh-maoying/blob/7184392f8d8138e0cc4232f35d5c45b3d72be946/README.md#L121-L126)

作者说明本地小说数据文件。

```text
## novel/ 数据规范

`novel/` 目录是整个插件的数据库：project.yml（元信息与七阶段 phase）、style.md（写作风格基准）、volumes.yml、chapters/（frontmatter 五维叙事字段 + 正文）、characters/（角色卡）、world/、science/（三色设定）、relations.yml、foreshadows.yml（伏笔状态机）、timeline.yml、memories.yml（出场记录、承诺账、卷级梗概）、clue-board.yml、decisions.yml（拍板账）、research/、exports/。全部格式、示例与设计理由见：

- 速查版：项目初始化后的 `novel/README.md`（模板源 [templates/novel/README.md](templates/novel/README.md)）
- 完整版：[docs/spec.md](docs/spec.md)（为什么不用 SQLite、五维字段定义、伏笔状态机语义、出场记录约定）
```

#### 缺口

- 未跑长篇和交替创作。
  **影响**：无法确认模型一直尊重作者稿并复核所有账本。
  **进一步探讨**：用自己写的两章检查候选审稿和按人授权改动。

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 人工在另一个编辑器修改正文后，面板怎样处理旧稿？

**研究主题**：工程质量与复用、缺陷与关键质疑

#### 完整回答

面板提交显示时取得的 hash，服务读取当前磁盘内容比对。基线不一致就拒绝，提醒刷新按新版重改。提供有效基线时才有该判断，旧调用兼容允许不传，所以不能把它视为全局写锁。正文和可选标题随后一次写入并返回新 hash；用户需要人工合并两个独立改稿。

#### 证据与依据

**依据 1 · 源码核查**：[lib/client.js:2109-2118](https://github.com/lifangjin/dsh-maoying/blob/7184392f8d8138e0cc4232f35d5c45b3d72be946/lib/client.js#L2109-L2118)

常规面板发送载入的原文指纹。

<details>
<summary>查看原文（10行）</summary>

```text
        var bodyToSave = draft; // 调用点快照：在途期间继续打字的文本不该被误标已保存
        // 失败经卡内 bodyErr 呈现（silent 抑制 apiPost 同文 toast）；成功提示仍走 toast。
        apiPost("chapter-save", { path: wsPath, file: file, body: bodyToSave, base_hash: detail.data.hash, title: newTitle }, { silent: true }).then(function (res) {
          // 时序守卫：保存期间切了章——旧章结果不得覆写当前 detail（快照 reload 无害照做）。
          if (fileRef.current === file) {
            // 写后指纹即下一轮基线（连续保存不再被自家 409 拦住）；本地 data 同步
            // 为新正文/新标题，编辑器即时看到刚落盘的内容（不等重拉，防闪回旧文）。
            setDetail({ loading: false, data: Object.assign({}, detail.data, {
              body: bodyToSave,
              hash: res && typeof res.hash === "string" ? res.hash : detail.data.hash,
```

</details>

**依据 2 · 源码核查**：[lib/panel-core.mjs:818-833](https://github.com/lifangjin/dsh-maoying/blob/7184392f8d8138e0cc4232f35d5c45b3d72be946/lib/panel-core.mjs#L818-L833)

校验格式和基线不符拒绝。

<details>
<summary>查看原文（16行）</summary>

```text
export function mutateChapterBody(novelDir, file, body, options = {}) {
  if (typeof body !== 'string') fail(422, 'body 必须是字符串（章节正文全文）')
  // 可选 title（0.1.25）入口校验：非 string 或 trim 空串 422（先拒再读文件）。
  if (options.title !== undefined && (typeof options.title !== 'string' || options.title.trim() === '')) {
    fail(422, 'title 不能为空（章节标题）')
  }
  const newTitle = options.title === undefined ? undefined : options.title.trim()
  const { name, target } = locateChapter(novelDir, file)
  const text = readTarget(target, `章节 ${name}`)
  const fence = splitFrontmatter(text)
  if (fence.raw === null) fail(422, `章节 ${name} 缺少 frontmatter 围栏，请先补齐再在面板编辑正文`)
  // 旧版检测在读原文之后、落笔之前：指纹不一致就地 409，一个字节都不动。
  const baseHash = typeof options.baseHash === 'string' ? options.baseHash.trim().toLowerCase() : ''
  if (baseHash !== '' && baseHash !== sha256Hex(text)) {
    fail(409, `章节文件已被外部修改，请刷新后基于最新内容重改再存：${name}`)
  }
```

</details>

**依据 3 · 源码核查**：[lib/panel-core.mjs:837-856](https://github.com/lifangjin/dsh-maoying/blob/7184392f8d8138e0cc4232f35d5c45b3d72be946/lib/panel-core.mjs#L837-L856)

保留围栏并一次落盘与返回新 hash。

<details>
<summary>查看原文（20行）</summary>

```text
  let fenceText = fence.raw
  if (newTitle !== undefined) {
    fenceText = replaceLineOnce(
      fence.raw,
      /^title:[^\n]*?$/,
      (line) => rewriteValueKeepComment(line, /^(title:)/, flowScalar(newTitle)) ?? line,
      { what: `${name} frontmatter 的 title 行` },
    )
  }
  // 围栏闭合行从原文原样切出（与 splitFrontmatter 的闭合正则同形）——
  // CRLF/行尾空白等字节一字不动，改写它的刀不属于正文编辑。
  const cut = fence.index + fence.raw.length
  const closeM = /\r?\n---[ \t]*(?:\r?\n|$)/.exec(text.slice(cut))
  let preserved = text.slice(0, fence.index) + fenceText + text.slice(cut, cut + closeM[0].length)
  // 退化形状：闭合 --- 是文件末行且无换行（罕见），补一个换行防正文黏上围栏行。
  if (!preserved.endsWith('\n')) preserved += '\n'
  const next = preserved + (body.endsWith('\n') ? body : `${body}\n`)
  writeAtomic(target, next)
  // 返回写后指纹：客户端下一轮保存的 base_hash 直接取它，不必重拉章节。
  return { ok: true, hash: sha256Hex(next) }
```

</details>

#### 缺口

- 未实测多进程同时改写的极窄竞态。
  **影响**：条件检查不能保证操作期间所有外部进程有锁。
  **进一步探讨**：用两个独立编辑窗口回读变化、冲突和恢复。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 可独立保留什么产物，宿主挂载失败的影响是怎样？

**研究主题**：依赖、兼容与流程、效果与总成本

#### 完整回答

创作台依赖 DSH 偏好的宿主接口，注册失败会记警告，作者仍可使用本地结构和独立导出工具。CLI 可生成 Markdown、纯文本和 EPUB，按卷组织章节、同名时另存，目录无法写入则给出失败。文件生成只是部分验收，仍应检查章节顺序、正文段落和阅读器体验。

#### 证据与依据

**依据 1 · 源码核查**：[package.json:8-27](https://github.com/lifangjin/dsh-maoying/blob/7184392f8d8138e0cc4232f35d5c45b3d72be946/package.json#L8-L27)

宿主和独立 CLI 下载入口与版本范围。

<details>
<summary>查看原文（20行）</summary>

```text
  "main": "index.mjs",
  "exports": {
    ".": "./index.mjs",
    "./client": "./lib/client.js",
    "./package.json": "./package.json"
  },
  "bin": {
    "maoying": "bin/maoying.mjs"
  },
  "scripts": {
    "test": "node --test test/*.test.mjs",
    "smoke": "node scripts/smoke-client.mjs"
  },
  "engines": {
    "node": ">=18",
    "dsh": ">=0.1.7 <0.3"
  },
  "peerDependencies": {
    "@deepseek-ai/dsh": ">=0.1.7 <0.3"
  },
```

</details>

**依据 2 · 源码核查**：[index.mjs:1863-1869](https://github.com/lifangjin/dsh-maoying/blob/7184392f8d8138e0cc4232f35d5c45b3d72be946/index.mjs#L1863-L1869)

面板挂载失败和安装器分支独立。

```text
  // 创作台路由（三期）：与安装段彼此独立——注册失败只 warn，面板不可用不
  // 拖累安装器语义。registerCreatorRoutes 是 async 函数，同步阶段不可能 throw
  //（异常一律进 rejected promise），外层 try 对它是永假防御——只挂 .catch
  // 一条兜底通道即可，异常不会冒出 apply。
  registerCreatorRoutes(ctx).then(wireRouteDisposal, (error) => {
    logger.warn?.(`毛颖创作台路由注册失败（面板不可用，其余功能不受影响）: ${error?.message ?? error}`)
  })
```

**依据 3 · 源码核查**：[bin/maoying.mjs:324-352](https://github.com/lifangjin/dsh-maoying/blob/7184392f8d8138e0cc4232f35d5c45b3d72be946/bin/maoying.mjs#L324-L352)

按卷构造不同格式并避免无声覆盖。

<details>
<summary>查看原文（29行）</summary>

```text
  const groups = groupByVolume(chapters, volumeTitleMap(root))
  const now = new Date()
  const stamp = `${now.getFullYear()}${String(now.getMonth() + 1).padStart(2, '0')}${String(now.getDate()).padStart(2, '0')}`
  const outDir = path.resolve(outArg ?? path.join(root, 'exports'))
  const outPath = path.join(outDir, `${sanitizeTitleForFile(rawTitle)}-${stamp}.${format}`)
  // 同名输出不静默覆盖：目标已存在时自动加序号（书名-20250101-2.epub）并提示
  const target = dedupeWritePath(outPath)
  if (target.renamed) console.error(`提示：${outPath} 已存在，本次导出改写到 ${target.path}`)

  let content
  if (format === 'md') {
    content = renderMarkdown(title, groups)
  } else if (format === 'txt') {
    content = renderText(title, groups)
  } else {
    content = buildEpub({
      title,
      author,
      uuid: randomUUID(),
      chapters: groups.flatMap((group) => group.chapters),
    })
  }

  // 落盘点兜底：目录建不出 / 文件写不进（权限、只读盘等）报中文错，不甩英文栈
  try {
    mkdirSync(outDir, { recursive: true })
    writeFileSync(target.path, content)
  } catch (error) {
    fail(`写入失败：${target.path}（${error.message}）`)
```

</details>

#### 缺口

- 未在读书器中打开 EPUB。
  **影响**：不能判断跨阅读器版式。
  **进一步探讨**：先核对文本导出，再抽查实际 EPUB 的目录和段落。

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 什么时候值得将长篇手工目录交给毛颖？

**研究主题**：采用判断、新假设与验证

#### 完整回答

使用作者本人拥有授权的两章样稿，分别按手工目录和毛颖创作台维护章纲、伏笔和校对意见。记录输入材料与模型输出，验证写作归属、拒绝旧稿及最后卷序。没有必要时仍可直接用普通目录。待验证的改进是把账本每一处更新连接到已验收正文的版本，看能否减少下章沿用旧设定。

#### 证据与依据

**依据 1 · 作者声明**：[README.md:93-99](https://github.com/lifangjin/dsh-maoying/blob/7184392f8d8138e0cc4232f35d5c45b3d72be946/README.md#L93-L99)

作者约定章节、审校、账本和下一章衔接。

```text
author-draft 下的协作循环——你只管写，交稿即接管杂务：

> 第 5 章写完了，贴给你。（正文直接粘进对话，或者说一声第 X 章写完、指个文件）

主编收稿后你会拿到三样东西：**审校意见清单**（只挑问题、不代改，改不改随你）、**账本回填**（伏笔/时间线/关系/记忆/线索五本账按你正文实际发生的记，计划外的改动也能认领，来源标 `backfill`）、**下一章章纲**（`novel/outlines/vXX-cXXX.md`，拿着就能写）。圣域纪律：`chapters/` 正文唯作者可改，agent 至多更新 frontmatter 的 summary 与五维字段，且先建议后动手。

配套命令：`maoying brief <dir> <章号>` 打包写作卡（章纲 + 前章结尾 + 角色卡 + 活跃伏笔，带去任意编辑器或其他 AI），`maoying check <dir>` 做零模型静态体检（frontmatter 完整性、伏笔章号引用与超期、章纲钩子小节、时间线乱序、AI 味统计（句式重复/比喻密度/句长节奏）、拍板账校验等，不调模型——LLM 审校走主编）。
```

**依据 2 · 源码核查**：[lib/panel-core.mjs:825-856](https://github.com/lifangjin/dsh-maoying/blob/7184392f8d8138e0cc4232f35d5c45b3d72be946/lib/panel-core.mjs#L825-L856)

正文基线与更新后指纹的可核查依据。

<details>
<summary>查看原文（32行）</summary>

```text
  const { name, target } = locateChapter(novelDir, file)
  const text = readTarget(target, `章节 ${name}`)
  const fence = splitFrontmatter(text)
  if (fence.raw === null) fail(422, `章节 ${name} 缺少 frontmatter 围栏，请先补齐再在面板编辑正文`)
  // 旧版检测在读原文之后、落笔之前：指纹不一致就地 409，一个字节都不动。
  const baseHash = typeof options.baseHash === 'string' ? options.baseHash.trim().toLowerCase() : ''
  if (baseHash !== '' && baseHash !== sha256Hex(text)) {
    fail(409, `章节文件已被外部修改，请刷新后基于最新内容重改再存：${name}`)
  }
  // title 同刀手术（0.1.25，与 mutateChapterStatus 同款保注释刀）：只换值，
  // 行尾注释原样保留；标题可含空格/冒号，经 flowScalar 引号落值防类型漂移；
  // title 行缺失或多处由 replaceLineOnce 自带 409 拒写。
  let fenceText = fence.raw
  if (newTitle !== undefined) {
    fenceText = replaceLineOnce(
      fence.raw,
      /^title:[^\n]*?$/,
      (line) => rewriteValueKeepComment(line, /^(title:)/, flowScalar(newTitle)) ?? line,
      { what: `${name} frontmatter 的 title 行` },
    )
  }
  // 围栏闭合行从原文原样切出（与 splitFrontmatter 的闭合正则同形）——
  // CRLF/行尾空白等字节一字不动，改写它的刀不属于正文编辑。
  const cut = fence.index + fence.raw.length
  const closeM = /\r?\n---[ \t]*(?:\r?\n|$)/.exec(text.slice(cut))
  let preserved = text.slice(0, fence.index) + fenceText + text.slice(cut, cut + closeM[0].length)
  // 退化形状：闭合 --- 是文件末行且无换行（罕见），补一个换行防正文黏上围栏行。
  if (!preserved.endsWith('\n')) preserved += '\n'
  const next = preserved + (body.endsWith('\n') ? body : `${body}\n`)
  writeAtomic(target, next)
  // 返回写后指纹：客户端下一轮保存的 base_hash 直接取它，不必重拉章节。
  return { ok: true, hash: sha256Hex(next) }
```

</details>

#### 缺口

- 未度量连载质量、对齐和人工成本。
  **影响**：采用限制在小样。
  **进一步探讨**：记录保留的作者文字、漏改伏笔和交付章节次序。

[返回分类](../../views/categories/CONTENT-CREATION.md) · [返回首页](../../../README.md)
