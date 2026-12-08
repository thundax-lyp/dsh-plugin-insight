# 歸藏设计

[返回分类](../../views/categories/CONTENT-CREATION.md) · [返回首页](../../../README.md)

源码版本：[579c8e3](https://github.com/op7418/dsh-guizang-design/tree/579c8e3441a88765224b0c2bfbaf50cf5614a225)

<!-- BEGIN META -->
[![GitHub ★ 1,220](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=1%2C220&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/op7418/dsh-guizang-design) [![npm 30d 25,183](https://img.shields.io/static/v1?label=npm+30d&message=25%2C183&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-guizang-design) [![最新发布 2026-11-05](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-05&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-guizang-design)
<!-- END META -->

> **功能**：在 DSH 里制作网页演示、图文卡和排版网页，登记作品并生成同风格下一份的提示。

> **亮点**：[Q01](#research-q01) 将独立 Skill 接成宿主工作流，[Q02](#research-q02) 增加已交付作品和下一期提示的关联。

> **主要限制**：[Q02](#research-q02) 的参考是可变化的文件路径，启动有替换草稿的策略；[Q03](#research-q03) 涉及真实历史时另有语料与模型交接边界。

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
  - [Q01 · 插件怎样把独立 Skill 接入 DSH 作品生产？](#detail-section-11)
  - [Q02 · 作品登记和做同款保留了哪些状态？](#detail-section-12)
  - [Q03 · 语气档案的采集和复用有什么数据边界？](#detail-section-13)
  - [Q04 · 怎样检验一份合成新稿是否值得用作品库接续？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：持续制作同样式栏目和演示的内容作者，希望减少重新寻找版式、主题和旧成品。

单独安装或调用上游 Skill，选定参考文件后手工复制主题与提示。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 固定设计 Skill | 完成指定类型的初稿 | 本地渲染需满足浏览器依赖 |
| 作品登记 | 把原文件或成图加到侧栏 | 索引不备份原件 |
| 同款与系列提示 | 复用参考和主题开展下一份 | 先保留原草稿 |
| 语气档案 | 整理写作特征 | 涉及本机语料和后续模型边界 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| 版本相容的 DSH Host 和 Client | 必需 | 显示作品页与新会话 | 回独立 Skill 或原模板 |
| 可读的参考文件与浏览器 | 不同产物需要 | 找版式并渲染 | 保留可读路径，回手工导出 |
| 经授权的写作样本 | 语气功能所需 | 建立语气档案 | 跳过历史采集 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 准备 | 作者保存原备选草稿 | 先用合成文稿、记录主题 |
| 复用 | 登记上一期并打开下一期提示 | 确认提示真的引用预期作品 |
| 复核 | 比较导出、图序和原始素材 | 不一致使用手工模板 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次 | 本地浏览器与模型服务 | 核装配和素材来源 | 耗时未知 |
| 持续 | 模型调用和预览空间 | 审查主题、排版与实际交付 | 成本未量化 |
| 恢复 | 备份和重复渲染资源 | 恢复草稿或改用原模板 | 恢复成本未知 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 系列内容复用 | 登记路径、主题与新会话提示 | 模型对版式的复刻率 |
| 个人语气辅助 | 用户消息整理本机语料 | 模型实际发送与后端保留条件 |

> **思考**：[Q02](#research-q02) 的参考是可变化的文件路径，启动有替换草稿的策略；[Q03](#research-q03) 涉及真实历史时另有语料与模型交接边界。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01) 将独立 Skill 接成宿主工作流，[Q02](#research-q02) 增加已交付作品和下一期提示的关联。

登记与缩略图处理分离，前者成功后仍可展示无缩略图。文件记录和提示不是决定性素材快照。[Q02](#research-q02)

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q02](#research-q02) 的参考是可变化的文件路径，启动有替换草稿的策略；[Q03](#research-q03) 涉及真实历史时另有语料与模型交接边界。

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q04](#research-q04) 用合成副本对照两期，先备份旧草稿，试用不读取真实历史。参考缺失或导出失真时从原模板走。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定源码确认实际工具、作品索引和浏览器入口。未验证渲染、业务质量或模型数据策略。

- 已检查：作者 README、包清单、源码路径 README.md、lib/index.js、lib/skills.js、lib/client.js、lib/tools.js、lib/library.js、lib/recipes.js、lib/history.js、gallery/app.js 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定 Host、Client、Skill 接入、作品库及语气资料。未实测发布物或独立宿主。
- 下一步：未执行目标插件。以相同题目、版式和合成文稿核对输出、旧草稿及费用。

**分析版本**

- **仓库**：[op7418/dsh-guizang-design](https://github.com/op7418/dsh-guizang-design)
- **版本号**：0.1.4（[固定提交 579c8e3](https://github.com/op7418/dsh-guizang-design/tree/579c8e3441a88765224b0c2bfbaf50cf5614a225)）
- **版本日期**：2026-11-30（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q04](#research-q04) 以稳定参考材料和显式保留旧草稿帮助做同款，在路径变化场景对照错误及重做成本。

未执行目标插件。以相同题目、版式和合成文稿核对输出、旧草稿及费用。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .mjs | source | 21 | 6713 | 5710 | 547 | — |
| .md | source | 43 | 10966 | — | — | 112894 |
| .js | source | 14 | 1684 | 1475 | 110 | — |
| .mjs | test | 2 | 475 | 423 | 13 | — |

</details>

**活跃度**

[![Issue 未关闭 6](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=6&color=737b86&logo=github)](https://github.com/op7418/dsh-guizang-design/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 5](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=5&color=737b86&logo=github)](https://github.com/op7418/dsh-guizang-design/issues?q=is%3Aissue+created%3A2026-11-08T02%3A40%3A01.776Z..2026-12-08T02%3A40%3A01.776Z) [![近30天关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/op7418/dsh-guizang-design/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-08T02%3A40%3A01.776Z..2026-12-08T02%3A40%3A01.776Z)



统计日期：2026-12-08。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：重复制作同主题图文时，DSH 中的作品库和提示草稿能否让作者复用已审核版式并保留内容控制？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 插件怎样把独立 Skill 接入 DSH 作品生产？

**研究主题**：场景与需求、功能与机制、贡献与相对优势、依赖、兼容与流程

#### 完整回答

持续做文章图文卡、长页和演示稿的作者，通常得自己寻找上一版版式，再把规则复制到新会话。这一插件的贡献是把分立 Skill 与同一作品界面接起来。Host provider 枚举固定 Skill 目录，读取时按载入方式替换个别上游说明并追加登记与语气约定。浏览器侧栏访问同一 Host 的作品页。独立 Skill 带来的排版知识、素材和脚本不因此成为插件原创；轮次与宿主版本适合按作者声明先核，卡片成图和网页导出还需要不同浏览器条件。

#### 证据与依据

**依据 1 · 作者声明**：[README.md:19-23](https://github.com/op7418/dsh-guizang-design/blob/579c8e3441a88765224b0c2bfbaf50cf5614a225/README.md#L19-L23)

项目自述实际目标类型。

```text
| 网页 PPT | `/guizang-ppt-skill` | 横向翻页的演示稿，杂志风或瑞士风；WebGL 背景、演讲者视图、讲稿备注、数据大字报 | 单个 HTML 文件 |
| 图文卡片 | `/guizang-social-card-skill` | 小红书 3:4 组图、公众号 21:9 头图和 1:1 分享卡，一条命令出图并核对尺寸 | PNG |
| 网页排版 | `/guizang-page-skill` | 把文章、笔记排成精排单页网页，忠实模式或解释模式；可导出 PDF 和长图 | HTML / PDF / 长图 |
| 去 AI 味 | `/humanizer-zh` | 删掉中文里的空话、重复和模板化表达，保留事实、确定程度和作者自己的语气 | 改好的文字 |
| 语气档案 | `/guizang-voice` | 从你在 DeepSeek 里发过的消息和你写过的文章学出你的写作习惯，存成本机的一份档案 | 一份 Markdown 档案 |
```

**依据 2 · 作者声明**：[README.md:173-182](https://github.com/op7418/dsh-guizang-design/blob/579c8e3441a88765224b0c2bfbaf50cf5614a225/README.md#L173-L182)

四个 Skill 的独立上游及固定快照来源。

<details>
<summary>查看原文（10行）</summary>

```text
## 和独立 skill 仓库的关系

四个 skill 都有自己的独立仓库，在 Claude Code、Codex 等其他 agent 里也能单独用：

- [guizang-ppt-skill](https://github.com/op7418/guizang-ppt-skill)
- [guizang-social-card-skill](https://github.com/op7418/guizang-social-card-skill)
- [guizang-pages-skill](https://github.com/op7418/guizang-pages-skill)
- [Humanizer-zh](https://github.com/op7418/Humanizer-zh)

插件里的 `skills/` 是这些仓库在固定提交上的快照，版本记在 [`skills/manifest.json`](skills/manifest.json)，插件页面左下角也会显示。加载时插件会做两处调整：去掉只适用于 git clone 安装的步骤（PPT skill 开头的「检查更新」，插件里的 skill 随插件版本更新）；在末尾补几条插件环境下的说明（依赖已装好、交付后登记作品、写文案前读语气档案）。
```

</details>

**依据 3 · 源码核查**：[lib/index.js:122-133](https://github.com/op7418/dsh-guizang-design/blob/579c8e3441a88765224b0c2bfbaf50cf5614a225/lib/index.js#L122-L133)

Host provider、模型工具与展示路由实际挂载。

<details>
<summary>查看原文（12行）</summary>

```text
export function apply(ctx) {
  ctx.effect(() => ctx.skills.registerProvider(() => createSkillProvider(SKILL_DIRS, ROOT)))
  for (const tool of TOOLS) ctx.tools.register(tool)

  ctx.effect(() =>
    ctx.webServer.register({
      kind: 'prefix',
      path: BASE,
      async handler(req, res) {
        const url = new URL(req.url || '/', 'http://x')
        const rest = decodeURIComponent(url.pathname.slice(BASE.length)) || '/'
        if (rest === '/api/catalog') return sendJson(res, 200, catalog(url.searchParams.get('lang') === 'en' ? 'en' : 'zh'))
```

</details>

**依据 4 · 源码核查**：[lib/skills.js:69-85](https://github.com/op7418/dsh-guizang-design/blob/579c8e3441a88765224b0c2bfbaf50cf5614a225/lib/skills.js#L69-L85)

加载时改写内容并附加环境规则。

<details>
<summary>查看原文（17行）</summary>

```text
export function createSkillProvider(dir, pluginRoot) {
  const candidate = (s) => ({
    name: s.name, description: s.description, path: s.file,
    invocation: INVOCATION, source: 'bundled', provider: 'guizang-design', rank: RANK, locator: s.dir,
    resourceBase: { kind: 'directory', path: s.dir },
  })
  return {
    name: 'guizang-design',
    async list() {
      return readSkills(dir).map(candidate)
    },
    async get(c) {
      const s = readSkills(dir).find((x) => x.dir === c.locator && x.name === c.name)
      if (!s) return undefined
      const content = rewrite(s).replaceAll('<SKILL_ROOT>', s.dir).replaceAll('<PLUGIN_ROOT>', pluginRoot) + addendum(s)
      const { rank, locator, ...summary } = candidate(s)
      return { ...summary, content }
```

</details>

**依据 5 · 源码核查**：[lib/client.js:68-77](https://github.com/op7418/dsh-guizang-design/blob/579c8e3441a88765224b0c2bfbaf50cf5614a225/lib/client.js#L68-L77)

侧栏、实际面板与依赖服务。

<details>
<summary>查看原文（10行）</summary>

```text
        return h('iframe', { ref, src, title: LABEL[lang], allow: 'fullscreen', onLoad: (e) => { post(e.currentTarget); postLang(e.currentTarget) }, style: { width: '100%', height: '100%', border: 0, display: 'block' } })
      }
      ctx.slots.inject('sidebar.panellist', () =>
        ctx.slots.register({ name: 'sidebar.panellist', id: PANEL, order: 6, label: () => LABEL[lang] }, StudioIcon))
      ctx.slots.inject('main', () => ctx.slots.register({ name: 'main', key: PANEL }, StudioPanel))
    }

    exports.isPlugin = true
    exports.inject = ['slots', 'uiWorkspace']
    exports.apply = apply
```

</details>

#### 缺口

- 未运行实际宿主披露与 Skill 任一渲染路径。
  **影响**：不能从注册证明安装包及生成物完整。
  **进一步探讨**：先在隔离宿主用公开合成文本完成一项普通网页。

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 作品登记和做同款保留了哪些状态？

**研究主题**：功能与机制、缺陷与关键质疑、工程质量与复用

#### 完整回答

登记工具检查参数、找到实际本地文件或卡片目录并保存索引，重复登记可以复用标识。缩略图失败不挡登记，索引里只留路径、标题、主题及交付文件名。源文件移走会标缺失，移除索引不等于删除作品。做同款把上一份路径和主题写入一份新内容未填写的提示，侧栏调用宿主开启对话；当前选择已有草稿时使用替换策略。故参考对象和意图可以传递，但不会按快照固定原版，也不会自动验证版式重现。切换前应手工保留既有草稿。

#### 证据与依据

**依据 1 · 源码核查**：[lib/tools.js:54-62](https://github.com/op7418/dsh-guizang-design/blob/579c8e3441a88765224b0c2bfbaf50cf5614a225/lib/tools.js#L54-L62)

登记与可选缩略图分别反馈。

```text
    render: (_args, v) => text(`已登记：${v.title}（${v.id}，${v.files} 个文件）。用户可以在侧栏「歸藏设计 → 我的作品」里看到它。${v.thumb ? '' : '（没能截缩略图，作品库会用实时预览）'}`),
  },
  async execute(args) {
    check(args, LIBRARY_PARAMS)
    if (!isAbsolute(args.path)) throw new Error('path 要用绝对路径')
    const w = addWork(args.path, { skill: args.skill, title: args.title, theme: args.theme, column: args.column, note: args.note })
    const thumb = w.kind === 'html' ? await makeThumb(join(w.root, w.entry), join(dataDir(), 'thumbs', `${w.id}.jpg`)).catch(() => false) : true
    return { id: w.id, title: w.title, files: w.files.length, thumb: Boolean(thumb) }
  },
```

**依据 2 · 源码核查**：[lib/library.js:47-73](https://github.com/op7418/dsh-guizang-design/blob/579c8e3441a88765224b0c2bfbaf50cf5614a225/lib/library.js#L47-L73)

索引更新、移除及源文件缺失处理。

<details>
<summary>查看原文（27行）</summary>

```text
export function addWork(target, { skill = '', title = '', theme = '', column = '', note = '' } = {}) {
  const { root, entry, files } = collect(target)
  const works = readLibrary()
  // 重复登记：更新，不新增（改了一版再登记很常见）。登记的是目录（卡片任务）时同一个目录算同一份作品
  const isDir = statSync(resolve(target)).isDirectory()
  const old = works.find((w) => w.root === root && (w.entry === entry || (isDir && w.files.length > 1)))
  const work = {
    id: old?.id || randomUUID().slice(0, 8),
    skill, title: title || old?.title || basename(root), theme, column, note,
    root, entry, files, kind: kindOf(entry),
    createdAt: old?.createdAt || new Date().toISOString(),
    updatedAt: new Date().toISOString(),
  }
  writeLibrary([work, ...works.filter((w) => w !== old)])
  return work
}

export function removeWork(id) {
  const works = readLibrary()
  const next = works.filter((w) => w.id !== id)
  if (next.length === works.length) return false
  writeLibrary(next)
  return true
}

// 展示用：标出文件是否还在（用户可能删了或挪了任务目录）
export const listWorks = () => readLibrary().map((w) => ({ ...w, missing: !existsSync(join(w.root, w.entry)) }))
```

</details>

**依据 3 · 源码核查**：[lib/recipes.js:152-159](https://github.com/op7418/dsh-guizang-design/blob/579c8e3441a88765224b0c2bfbaf50cf5614a225/lib/recipes.js#L152-L159)

同款提示内含历史路径与主题。

```text
export function nextOfWork(work, lang = 'zh') {
  const skill = work.skill || 'guizang-page-skill'
  if (lang === 'en') {
    const theme = work.theme ? `, using the theme ${work.theme}` : ''
    return `/${skill} Make a new one in the style and layout of "${work.title}" from the works library (${work.root}/${work.entry})${theme}. Look at that work before you start.\n\nNew content:\n`
  }
  const theme = work.theme ? `，主题用 ${work.theme}` : ''
  return `/${skill} 参考作品库里的「${work.title}」（${work.root}/${work.entry}）的风格和版式${theme}，做一份新的。先看一下这份作品，再开始。\n\n新内容：\n`
```

**依据 4 · 源码核查**：[lib/client.js:53-66](https://github.com/op7418/dsh-guizang-design/blob/579c8e3441a88765224b0c2bfbaf50cf5614a225/lib/client.js#L53-L66)

通过宿主会话入口处理新草稿和失败。

<details>
<summary>查看原文（14行）</summary>

```text
          function onMessage(e) {
            const frame = ref.current
            if (!frame || e.source !== frame.contentWindow || e.origin !== location.origin) return
            const m = e.data
            if (!m || m.type !== 'guizang-design:start' || typeof m.prompt !== 'string') return
            try {
              ctx.uiWorkspace.startSession(undefined, { prompt: m.prompt, whenDraftExists: 'replace' })
            } catch (err) {
              console.error('[guizang-design] 开新对话失败', err)
              frame.contentWindow.postMessage({ type: 'guizang-design:start-failed', message: String(err && err.message || err) }, location.origin)
            }
          }
          addEventListener('message', onMessage)
          return () => { removeEventListener('message', onMessage); frames.delete(self) }
```

</details>

#### 缺口

- 宿主在有既有草稿时的界面行为未执行。
  **影响**：需要保留草稿，且实际版式一致性只能通过对照检查。
  **进一步探讨**：以有内容的合成草稿和已知主题测试，核对新旧会话草稿。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 语气档案的采集和复用有什么数据边界？

**研究主题**：依赖、兼容与流程、缺陷与关键质疑、功能与机制

#### 完整回答

语气工具可读、记笔记、保存整份档案，也能从本机历史提取语料。源码按用户消息筛选，将较长、去重的文本整理到本地 Markdown，提取过程跨多个可读会话，可将本不想复用的内容带入语料。UI 采集成功后转成提示，交给后续会话分析。文件留本机不等于模型推理无传输；只有在不采集历史或用户明确选定可传输的合成材料时，本研究的低风险试用建议成立。

#### 证据与依据

**依据 1 · 源码核查**：[lib/tools.js:83-94](https://github.com/op7418/dsh-guizang-design/blob/579c8e3441a88765224b0c2bfbaf50cf5614a225/lib/tools.js#L83-L94)

语气工具各项本地资料操作。

<details>
<summary>查看原文（12行）</summary>

```text
  async execute(args) {
    check(args, VOICE_PARAMS)
    if (args.action === 'show') return { text: readProfile() ?? NO_PROFILE }
    if (!args.text && (args.action === 'note' || args.action === 'save')) throw new Error(`${args.action} 需要 text`)
    if (args.action === 'note') return { text: `已记下（${addNote(args.text)}）` }
    if (args.action === 'save') {
      if (!/^# /.test(args.text.trimStart())) throw new Error('档案要以「# 语气档案」这样的一级标题开头')
      return { text: `已保存（${saveProfile(args.text)}）。把档案内容给用户过目。` }
    }
    const r = writeCorpus(corpusPath())
    return { text: r.messages ? `从 ${r.sessions} 个会话里整理了 ${r.messages} 条消息（约 ${r.chars} 字），素材在 ${corpusPath()}，读这个文件建档。` : `${r.sessions} 个会话里还没有 30 字以上的用户消息。请用户给几篇自己写过的文章。` }
  },
```

</details>

**依据 2 · 源码核查**：[lib/history.js:41-56](https://github.com/op7418/dsh-guizang-design/blob/579c8e3441a88765224b0c2bfbaf50cf5614a225/lib/history.js#L41-L56)

按用户来源事件抽取多会话历史。

<details>
<summary>查看原文（16行）</summary>

```text
export function userMessages() {
  const out = []
  for (const file of sessionFiles()) {
    let text
    try { text = file.endsWith('.zstd') ? unzstd(readFileSync(file)) : readFileSync(file, 'utf8') } catch { continue }
    let title = ''
    for (const line of text.split('\n')) {
      if (!line.startsWith('{')) continue
      let e
      try { e = JSON.parse(line) } catch { continue }
      if (e.type === 'session/title' && e.data?.title) title = e.data.title
      if (e.type !== 'user/message' || e.data?.source?.kind !== 'user' || !Array.isArray(e.data.content)) continue
      // 去掉开头的 /skill 命令：那是调用方式，不是用户的文字
      const t = e.data.content.filter((b) => b.type === 'text').map((b) => b.text).join('\n').replace(/^\/[a-z0-9-]+\s*/, '').trim()
      if (t) out.push({ text: t, time: e.time || 0, title, file })
    }
```

</details>

**依据 3 · 源码核查**：[lib/history.js:61-74](https://github.com/op7418/dsh-guizang-design/blob/579c8e3441a88765224b0c2bfbaf50cf5614a225/lib/history.js#L61-L74)

过滤、排序并保存字数受限的本地文本。

<details>
<summary>查看原文（14行）</summary>

```text
// 写一份学习素材：长消息优先（大段内容最能体现写作习惯），去重，总量封顶，交给 guizang-voice skill 读
export function writeCorpus(outFile, { minChars = 30, maxChars = 80000 } = {}) {
  const seen = new Set()
  const msgs = userMessages().filter((m) => m.text.length >= minChars && !seen.has(m.text) && seen.add(m.text))
  msgs.sort((a, b) => b.text.length - a.text.length)
  let total = 0
  const picked = []
  for (const m of msgs) { if (total + m.text.length > maxChars && picked.length) continue; picked.push(m); total += m.text.length }
  picked.sort((a, b) => a.time - b.time)
  const md = [`# 用户在 DeepSeek Harness 里发过的消息`, '', `${picked.length} 条（共收集到 ${msgs.length} 条 ${minChars} 字以上的消息，长消息优先，总量约 ${total} 字）。这是语气档案的学习素材，只在本机。`, '']
  for (const m of picked) md.push(`## ${m.time ? new Date(m.time).toISOString().slice(0, 10) : ''}${m.title ? ' · ' + m.title : ''}`, '', m.text, '')
  mkdirSync(join(outFile, '..'), { recursive: true })
  writeFileSync(outFile, md.join('\n'))
  return { messages: picked.length, found: msgs.length, chars: total, sessions: sessionFiles().length }
```

</details>

**依据 4 · 源码核查**：[gallery/app.js:332-339](https://github.com/op7418/dsh-guizang-design/blob/579c8e3441a88765224b0c2bfbaf50cf5614a225/gallery/app.js#L332-L339)

界面将采集结果转成后续提示。

```text
  else if (b.dataset.voice) start(data.voice.prompts[b.dataset.voice])
  else if ('voiceHistory' in b.dataset) {
    b.disabled = true
    const r = await fetch('api/voice/collect', { method: 'POST', headers: { 'content-type': 'application/json' }, body: JSON.stringify({ lang: i18n.lang }) }).then((x) => x.json()).catch((err) => ({ ok: false, error: err.message }))
    b.disabled = false
    if (!r.ok) toast(t('voice.collectFailed', r.error))
    else if (!r.prompt) toast(t('voice.collectEmpty', r.sessions))
    else { toast(t('voice.collected', r.messages)); start(r.prompt) }
```

#### 缺口

- 当前模型提供方的实际处理和保留方式未核实。
  **影响**：不能从本地文档推断后端隐私。
  **进一步探讨**：试用只用合成内容并跳过历史采集，另核模型数据策略。

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 怎样检验一份合成新稿是否值得用作品库接续？

**研究主题**：效果与总成本、采用判断、新假设与验证

#### 完整回答

以两期结构相同的虚构栏目为任务，第一期手工保证版式合格，第二期对照手工复制和做同款草稿。检查新旧标题、图序、尺寸和已提交文件，分别计搭建浏览器、审稿时间、模型调用与失败重做。若参考丢失、草稿被替换或第二期不一致应回手工基线。可以验证在索引增加指向稳定版本的参考材料及待保留草稿提示，相对只存路径能降低因旧文件被改动而重做的次数；新增备份的存储和维护要单算，若同款误用不降则终止。

#### 证据与依据

**依据 1 · 源码核查**：[lib/library.js:52-73](https://github.com/op7418/dsh-guizang-design/blob/579c8e3441a88765224b0c2bfbaf50cf5614a225/lib/library.js#L52-L73)

当前参考按路径和条目记录，不保存文件快照。

<details>
<summary>查看原文（22行）</summary>

```text
  const old = works.find((w) => w.root === root && (w.entry === entry || (isDir && w.files.length > 1)))
  const work = {
    id: old?.id || randomUUID().slice(0, 8),
    skill, title: title || old?.title || basename(root), theme, column, note,
    root, entry, files, kind: kindOf(entry),
    createdAt: old?.createdAt || new Date().toISOString(),
    updatedAt: new Date().toISOString(),
  }
  writeLibrary([work, ...works.filter((w) => w !== old)])
  return work
}

export function removeWork(id) {
  const works = readLibrary()
  const next = works.filter((w) => w.id !== id)
  if (next.length === works.length) return false
  writeLibrary(next)
  return true
}

// 展示用：标出文件是否还在（用户可能删了或挪了任务目录）
export const listWorks = () => readLibrary().map((w) => ({ ...w, missing: !existsSync(join(w.root, w.entry)) }))
```

</details>

**依据 2 · 源码核查**：[lib/client.js:53-66](https://github.com/op7418/dsh-guizang-design/blob/579c8e3441a88765224b0c2bfbaf50cf5614a225/lib/client.js#L53-L66)

已有草稿替换及启动失败可以纳入验收。

<details>
<summary>查看原文（14行）</summary>

```text
          function onMessage(e) {
            const frame = ref.current
            if (!frame || e.source !== frame.contentWindow || e.origin !== location.origin) return
            const m = e.data
            if (!m || m.type !== 'guizang-design:start' || typeof m.prompt !== 'string') return
            try {
              ctx.uiWorkspace.startSession(undefined, { prompt: m.prompt, whenDraftExists: 'replace' })
            } catch (err) {
              console.error('[guizang-design] 开新对话失败', err)
              frame.contentWindow.postMessage({ type: 'guizang-design:start-failed', message: String(err && err.message || err) }, location.origin)
            }
          }
          addEventListener('message', onMessage)
          return () => { removeEventListener('message', onMessage); frames.delete(self) }
```

</details>

**依据 3 · 作者声明**：[README.md:129-132](https://github.com/op7418/dsh-guizang-design/blob/579c8e3441a88765224b0c2bfbaf50cf5614a225/README.md#L129-L132)

作者说明两类渲染依赖。

```text
### 按需准备

- **卡片出图**用 Playwright 的 Chromium。第一次出图如果提示缺少浏览器，运行 `npx playwright install chromium`。
- **网页导出 PDF / 长图**用本机的 Chrome（或用 `CHROME_PATH` 指定）。
```

#### 缺口

- 同款一致性、实际模型费用和总人工时间没有同题验证。
  **影响**：只能判断是否值得小样本试。
  **进一步探讨**：一次测试前后路径不变，一次移动历史源件，再核成品与恢复耗时。

[返回分类](../../views/categories/CONTENT-CREATION.md) · [返回首页](../../../README.md)
