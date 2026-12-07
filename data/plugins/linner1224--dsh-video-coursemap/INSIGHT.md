# 视频课程知识地图

[返回分类](../../views/categories/RESEARCH-KNOWLEDGE.md) · [返回首页](../../../README.md)

源码版本：[9daf368](https://github.com/linner1224/dsh-video-coursemap/tree/9daf368cc945420835af1c8faca7cccd5f8736e3)

<!-- BEGIN META -->
[![GitHub ★ 30](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=30&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/linner1224/dsh-video-coursemap) [![npm 30d 3,231](https://img.shields.io/static/v1?label=npm+30d&message=3%2C231&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-video-coursemap) [![最新发布 2026-11-15](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-15&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-video-coursemap)
<!-- END META -->

> **功能**：从 Windows 前台视频标题发现课程，调用 DSH 模型整理学科手册和 Word 文件。

> **亮点**：宿主能把视频出现、分类、聚合和成稿链路连起来。[Q01](#research-q01) [Q04](#research-q04)

> **主要限制**：只有选段参与摘要，扫描工具还可能误报 Word 已生成。[Q02](#research-q02) [Q03](#research-q03)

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
  - [Q01 · 它在什么情况下开始整理课程？](#detail-section-11)
  - [Q02 · 摘要能否覆盖完整教学内容？](#detail-section-12)
  - [Q03 · 扫描返回成功等于 Word 已生成吗？](#detail-section-13)
  - [Q04 · Word 阶段需要哪些运行条件？](#detail-section-14)
  - [Q05 · 怎么判断值得替代手工做课后笔记？](#detail-section-15)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：在 Windows 看 B 站课程并需要按学科归档的人可尝试自动记录候选。[Q01](#research-q01)

按讲义或完整字幕先人工做 Markdown 笔记，再出 Word。[Q05](#research-q05)

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

**能力**

| 能力 | 用途 | 条件 |
| --- | --- | --- |
| 前台追踪 | 发现候选课程 | Windows 可被读窗口 |
| 课程整理 | 生成学科 Markdown | 依赖模型和资料 |
| Word 转换 | 形成学习手册 | Python 与模块，需打开验收 |

**流程与依赖**

| 条件 | 是否必需 | 用途 | 缺失时 |
| --- | --- | --- | --- |
| Windows 前台和 PowerShell | 自动路径需要 | 标题跟踪 | 使用手动候选 |
| DSH 模型、可访问的视频资料 | 分类与材料需要 | 得到课程内容 | 可能降级为标题 |
| Python 与 python-docx | Word 需要 | 转换文稿 | 生成链失败 |

| 步骤 | 执行者或动作 | 成功判据 |
| --- | --- | --- |
| 录入 | 用户前台或传标题 | 命中相关课程 |
| 生成 | 插件分类并写资料 | 材料范围可复查 |
| 验收 | 用户打开 Word 并核源 | 文件有新章节且事实能追查 |

**效果与成本**

| 阶段 | 资源 | 人工 | 限制 |
| --- | --- | --- | --- |
| 首次 | 宿主、Python、模块 | 设隔离目录 | 依赖未验证 |
| 持续 | 模型和文本查询 | 纠正课程结论 | 费用与正文质量未知 |
| 恢复 | 保留 Markdown 和状态 | 核查重复章节 | 恢复未测试 |

| 效果项 | 当前证据支持 | 尚待确定 |
| --- | --- | --- |
| 自动开课 | 稳定标题与手动入口 | 实际命中 |
| 文稿 | Python 转换路径 | 一致的真实产物 |
| 学习耗时 | 可比较相同样本 | 实际节省 |

> **思考**：只有选段参与摘要，扫描工具还可能误报 Word 已生成。[Q02](#research-q02) [Q03](#research-q03)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：宿主能把视频出现、分类、聚合和成稿链路连起来。[Q01](#research-q01) [Q04](#research-q04)

拆开课程判断、生成、转换、状态及回执验收。[Q02](#research-q02) [Q03](#research-q03) [Q04](#research-q04)

<a id="detail-section-5"></a>

### 1.4 主要限制

只有选段参与摘要，扫描工具还可能误报 Word 已生成。[Q02](#research-q02) [Q03](#research-q03)

<a id="detail-section-6"></a>

### 1.5 使用建议

先观察文件真实生成和已有内容覆盖，保留人工笔记流程。[Q03](#research-q03) [Q05](#research-q05)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

静态确认接线、内容局限及工具成功误报逻辑。未生成 Word。

- 已检查：作者 README、包清单、源码路径 cordis.patch.yml、lib/index.js、package.json、scripts/md2docx.py 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定根包的宿主注册、标题候选、节选输入与 Word 转换。
- 下一步：只查源码，未读取真实窗口、请求视频资料或运行模型。

**分析版本**

- **仓库**：[linner1224/dsh-video-coursemap](https://github.com/linner1224/dsh-video-coursemap)
- **版本号**：2.0.0（[固定提交 9daf368](https://github.com/linner1224/dsh-video-coursemap/tree/9daf368cc945420835af1c8faca7cccd5f8736e3)）
- **版本日期**：2026-11-03（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

有可靠字幕与可回读产物时可能减少整理时间；出现大量事实错误或修订时否决。[Q05](#research-q05)

只查源码，未读取真实窗口、请求视频资料或运行模型。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .js | source | 1 | 774 | 568 | 174 | — |
| .md | source | 2 | 259 | — | — | 2740 |

</details>

**活跃度**

[![Issue 未关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/linner1224/dsh-video-coursemap/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=0&color=737b86&logo=github)](https://github.com/linner1224/dsh-video-coursemap/issues?q=is%3Aissue+created%3A2026-11-07T02%3A09%3A08.030Z..2026-12-07T02%3A09%3A08.030Z) [![近30天关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/linner1224/dsh-video-coursemap/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-07T02%3A09%3A08.030Z..2026-12-07T02%3A09%3A08.030Z)



统计日期：2026-12-07。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：核查 Windows 用户从课程视频标题生成可回查的 Word 学习手册时，实际输入覆盖和产物状态。

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 它在什么情况下开始整理课程？

**研究主题**：场景与需求、贡献与相对优势

#### 完整回答

习惯在 Windows 前台看 B 站课程的人，可以让 DSH 定期读取窗口，标题稳定后分类并尝试写到学科手册。也有手动指定标题的工具。相比手工把讲义或字幕放到对话，自动入口减少抄标题的操作，但前台标题会被当作课程候选，需要能确认真实视频。

#### 证据与依据

**依据 1 · 源码核查**：[cordis.patch.yml:4-6](https://github.com/linner1224/dsh-video-coursemap/blob/9daf368cc945420835af1c8faca7cccd5f8736e3/cordis.patch.yml#L4-L6)

DSH 装配实际入口

```text
- insert:
    - id: dsh-video-coursemap
      name: 'dsh-video-coursemap'
```

**依据 2 · 源码核查**：[lib/index.js:677-694](https://github.com/linner1224/dsh-video-coursemap/blob/9daf368cc945420835af1c8faca7cccd5f8736e3/lib/index.js#L677-L694)

前台标题滤选、去重与稳定判定

<details>
<summary>查看原文（18行）</summary>

```text
  async function observeOnce() {
    if (!config.enabled) return
    const fg = await pollForeground()
    if (!fg) return
    logObservation(fg.proc, fg.title)
    if (!isBrowserProc(fg.proc)) return
    const title = cleanTitle(fg.title)
    if (title.length < config.titleMinLen) return
    if (/哔哩哔哩|bilibili/i.test(title)) return // 搜索页/分类页/首页（标题仍含平台名，非具体视频）
    if (Object.hasOwn(state.seen, title)) { pending = null; return }
    logLine(`browser proc=${fg.proc} cleaned=${JSON.stringify(title)}`)
    if (!pending || pending.title !== title) pending = { title, count: 1 }
    else pending.count += 1
    if (pending.count >= config.stablePolls) {
      const t = pending.title
      pending = null
      await processTitle(t)
    }
```

</details>

**依据 3 · 源码核查**：[lib/index.js:748-770](https://github.com/linner1224/dsh-video-coursemap/blob/9daf368cc945420835af1c8faca7cccd5f8736e3/lib/index.js#L748-L770)

手动扫描或后台定时

<details>
<summary>查看原文（23行）</summary>

```text
    async execute(args) {
      if (!config.enabled) return { ok: false, message: 'Agent 未启用（config.enabled=false）' }
      let title = null
      if (args && typeof args.title === 'string' && args.title.trim()) {
        title = cleanTitle(args.title)
      } else {
        const fg = await pollForeground()
        if (!fg) return { ok: false, message: '无法读取前台窗口' }
        if (!isBrowserProc(fg.proc)) return { ok: false, message: `前台窗口不是浏览器/视频客户端（进程 ${fg.proc || '未知'}）：${fg.title}` }
        title = cleanTitle(fg.title)
      }
      // 若另有处理在进行，等待其结束（最多 90 秒），避免被静默丢弃
      let waited = 0
      while (running && waited < 90000) { await sleep(1000); waited += 1000 }
      await processTitle(title)
      return { ok: true, message: `已处理「${title}」，已生成 Word 文档。输出目录：${config.outputDir}` }
    },
  }), 'dsh-video-coursemap: scan tool')

  // 轮询定时器
  ctx.effect(() => {
    const id = setInterval(() => { observeOnce().catch((e) => console.error('[dsh-video-coursemap] 观察异常：', e)) }, config.pollIntervalMs)
    return () => clearInterval(id)
```

</details>

#### 缺口

- 真实 Windows 前台探测未重放。
  **影响**：窗口状态会影响识别。
  **进一步探讨**：对相同短课分别验证手动和前台路径。

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 摘要能否覆盖完整教学内容？

**研究主题**：功能与机制、缺陷与关键质疑

#### 完整回答

按标题查询后，插件尝试读简介、标签、字幕、弹幕和评论，任一来源失败可能留下空字符串或空列表。给模型的字幕只取前 1500 字符，弹幕与评论有限。若查不到视频或字幕，仍可以凭已有标题等生成。没有音视频转录和全量覆盖证据，因此结果应当以选中视频、可实际取得的材料和样例知识点核对。

#### 证据与依据

**依据 1 · 源码核查**：[lib/index.js:352-385](https://github.com/linner1224/dsh-video-coursemap/blob/9daf368cc945420835af1c8faca7cccd5f8736e3/lib/index.js#L352-L385)

字幕和抓取失败降级

<details>
<summary>查看原文（34行）</summary>

```text
  const list = view?.subtitle ?? []
  if (!list.length) return ''
  let u = list[0]?.subtitle_url
  if (!u) return ''
  if (u.startsWith('//')) u = 'https:' + u
  const data = await biliFetch(u, { json: true })
  return (data?.body ?? []).map((b) => String(b?.content || '').trim()).filter(Boolean).join(' ')
}

// 综合抓取：返回 null 表示未能识别（静默降级为仅标题总结）
async function fetchBiliContent(title) {
  const s = await searchBili(title)
  if (!s) return null
  let view = null
  try { view = await viewBili(s.bvid) } catch { /* 忽略 */ }
  const cid = view?.cid
  const aid = view?.aid || s.aid
  const [danmaku, comments] = await Promise.allSettled([
    cid ? fetchDanmaku(cid) : Promise.resolve([]),
    aid ? fetchComments(aid) : Promise.resolve([]),
  ])
  let transcript = ''
  try { transcript = await fetchSubtitle(view) } catch { /* 忽略 */ }
  return {
    bvid: s.bvid,
    aid,
    cid,
    desc: String(view?.desc || s.desc || '').trim(),
    tags: s.tags || [],
    owner: view?.owner || '',
    stat: view?.stat || {},
    transcript,
    danmaku: danmaku.status === 'fulfilled' ? danmaku.value : [],
    comments: comments.status === 'fulfilled' ? comments.value : [],
```

</details>

**依据 2 · 源码核查**：[lib/index.js:414-429](https://github.com/linner1224/dsh-video-coursemap/blob/9daf368cc945420835af1c8faca7cccd5f8736e3/lib/index.js#L414-L429)

详细内容截断后用于提示

<details>
<summary>查看原文（16行）</summary>

```text
async function generate(ctx, config, { title, subject, keywords, content }) {
  const system = '你是学习笔记整理专家，为视频课程生成「知识地图」（Markdown + Mermaid 思维导图）。'
  const safeTitle = mermaidSafe(title)
  let srcBlock = ''
  if (content) {
    const parts = []
    if (content.desc) parts.push('【视频简介】\n' + content.desc.slice(0, 800))
    if (content.tags?.length) parts.push('【视频标签】\n' + content.tags.join('、'))
    if (content.transcript) parts.push('【字幕/讲解文本（节选）】\n' + content.transcript.slice(0, 1500))
    if (content.danmaku?.length) parts.push('【弹幕（节选 ' + content.danmaku.length + ' 条）】\n' + content.danmaku.slice(0, 120).join('\n'))
    if (content.comments?.length) parts.push('【评论区热评（节选 ' + content.comments.length + ' 条）】\n' + content.comments.slice(0, 20).join('\n'))
    if (parts.length) srcBlock = '\n\n已抓取到以下视频真实内容/弹幕/评论，请基于它们总结（不要凭空编造）：\n\n' + parts.join('\n\n')
  }
  const user = `视频标题：${title}
学科：${subject}
关键词：${keywords.join('、')}${srcBlock}
```

</details>

**依据 3 · 源码核查**：[lib/index.js:632-645](https://github.com/linner1224/dsh-video-coursemap/blob/9daf368cc945420835af1c8faca7cccd5f8736e3/lib/index.js#L632-L645)

抓取异常后仍调用生成

<details>
<summary>查看原文（14行）</summary>

```text
      // 抓取 B 站真实内容（简介/字幕/弹幕/评论），失败则静默降级为仅标题总结
      let content = null
      if (config.fetchContent) {
        try {
          content = await fetchBiliContent(clean)
          if (content?.tags?.length) {
            for (const t of content.tags) if (t && !keywords.includes(t) && keywords.length < 10) keywords.push(t)
          }
          logLine(`bili content title=${JSON.stringify(clean)} bvid=${content?.bvid ?? 'none'} danmaku=${content?.danmaku?.length ?? 0} comments=${content?.comments?.length ?? 0} transcript=${content?.transcript?.length || 0}`)
        } catch (e) {
          logLine(`bili fetch error title=${JSON.stringify(clean)} msg=${e?.message ?? e}`)
        }
      }
      const md = await generate(ctx, config, { title: clean, subject, keywords, content })
```

</details>

#### 缺口

- 同名或无字幕样本的事实准确率。
  **影响**：生成内容可能偏离实际课程。
  **进一步探讨**：选三个标题对照讲义与可取得字幕。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 扫描返回成功等于 Word 已生成吗？

**研究主题**：缺陷与关键质疑、工程质量与复用

#### 完整回答

当前 tool execute 等待运行中的任务后调用 processTitle，但无条件返回 ok:true 和已生成 Word。processTitle 对正在运行、分类否定都有无输出返回，内部异常也只记日志。结果存在可定位的误报分支，不能把工具回复当作写入回执。实际验收要同时读取文件、时间和章节，排除旧文件被当作新结果。

#### 证据与依据

**依据 1 · 源码核查**：[lib/index.js:615-628](https://github.com/linner1224/dsh-video-coursemap/blob/9daf368cc945420835af1c8faca7cccd5f8736e3/lib/index.js#L615-L628)

忙碌或非课程静默返回

<details>
<summary>查看原文（14行）</summary>

```text
  async function processTitle(title) {
    if (running) return
    running = true
    try {
      const existing = Object.keys(state.subjects)
      const cls = await classify(ctx, config, title, existing)
      logLine(`classify title=${JSON.stringify(title)} result=${JSON.stringify(cls)}`)
      if (!cls || cls.isCourse === false) {
        state.seen[title] = Date.now()
        state.lastTitle = title
        pruneSeen()
        saveState(statePath, state)
        return
      }
```

</details>

**依据 2 · 源码核查**：[lib/index.js:651-667](https://github.com/linner1224/dsh-video-coursemap/blob/9daf368cc945420835af1c8faca7cccd5f8736e3/lib/index.js#L651-L667)

写入顺序以及内部异常记录

<details>
<summary>查看原文（17行）</summary>

```text
      appendVideo(subject, clean, md)
      if (!state.subjects[subject].videos.includes(clean)) state.subjects[subject].videos.push(clean)
      regenerateOverview(subject)
      convertSubject(subject)
      regenerateIndex()
      state.seen[title] = Date.now()
      state.lastTitle = title
      state.lastRunAt = Date.now()
      pruneSeen()
      saveState(statePath, state)
      console.log(`[dsh-video-coursemap] ${isNew ? '新学科' : '更新学科'}「${subject}」 ← ${clean}`)
    } catch (error) {
      logLine(`error title=${JSON.stringify(title)} msg=${error?.message ?? error}`)
      console.error('[dsh-video-coursemap] 处理失败（不影响后续轮询）：', error)
    } finally {
      running = false
    }
```

</details>

**依据 3 · 源码核查**：[lib/index.js:759-764](https://github.com/linner1224/dsh-video-coursemap/blob/9daf368cc945420835af1c8faca7cccd5f8736e3/lib/index.js#L759-L764)

外层不区分结果而直接发成功

```text
      // 若另有处理在进行，等待其结束（最多 90 秒），避免被静默丢弃
      let waited = 0
      while (running && waited < 90000) { await sleep(1000); waited += 1000 }
      await processTitle(title)
      return { ok: true, message: `已处理「${title}」，已生成 Word 文档。输出目录：${config.outputDir}` }
    },
```

#### 缺口

- 各分支未实际运行。
  **影响**：调用方可能误用缺失或旧文稿作为新输出。
  **进一步探讨**：先用可丢输出目录检查成功、跳过和失败的文件差异。

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · Word 阶段需要哪些运行条件？

**研究主题**：依赖、兼容与流程、效果与总成本、工程质量与复用

#### 完整回答

Host 会找 DSH 捆绑 Python 或 PATH Python，并以子进程调用 md2docx。脚本实际 import docx，所以 Python 存在还要依赖模块存在。流程先追加 Markdown，再多次转换 Word 和更新状态，失败后可有中间文件。要核对模型调用和重试开销、Word 产物以及状态一致性。

#### 证据与依据

**依据 1 · 源码核查**：[lib/index.js:460-476](https://github.com/linner1224/dsh-video-coursemap/blob/9daf368cc945420835af1c8faca7cccd5f8736e3/lib/index.js#L460-L476)

查可执行 Python，未在此验证模块

<details>
<summary>查看原文（17行）</summary>

```text
/** 找一个可用的 Python（优先 DSH 捆绑运行时，其次 PATH）。 */
function findPython() {
  const cands = []
  const runtimesDir = join(homedir(), '.dsh', 'dsh-runtimes')
  try {
    for (const rt of readdirSync(runtimesDir)) {
      cands.push(join(runtimesDir, rt, 'dependencies', 'python', 'python.exe'))
    }
  } catch { /* 忽略 */ }
  cands.push('python', 'python3')
  for (const c of cands) {
    try {
      const r = spawnSync(c, ['--version'], { timeout: 8000, windowsHide: true })
      if (r.status === 0) return c
    } catch { /* 忽略 */ }
  }
  return 'python'
```

</details>

**依据 2 · 源码核查**：[lib/index.js:565-571](https://github.com/linner1224/dsh-video-coursemap/blob/9daf368cc945420835af1c8faca7cccd5f8736e3/lib/index.js#L565-L571)

启动转换子进程和失败处理

```text
  // 用捆绑 Python + python-docx 把 Markdown 转成 Word（.docx）
  function convertToDocx(mdPath, docxPath) {
    ensureDir(dirname(docxPath))
    const r = spawnSync(pythonPath, [MD2DOCX_PATH, mdPath, docxPath], { timeout: 60000, windowsHide: true, encoding: 'utf8' })
    if (r.status !== 0) {
      throw new Error(`md2docx 转换失败（${pythonPath}）：${String(r.stderr || r.stdout || '').trim().slice(0, 500)}`)
    }
```

**依据 3 · 源码核查**：[scripts/md2docx.py:12-17](https://github.com/linner1224/dsh-video-coursemap/blob/9daf368cc945420835af1c8faca7cccd5f8736e3/scripts/md2docx.py#L12-L17)

实际导入 python-docx

```text
import re
import sys

from docx import Document
from docx.shared import Pt, RGBColor
from docx.oxml.ns import qn
```

**依据 4 · 源码核查**：[lib/index.js:647-660](https://github.com/linner1224/dsh-video-coursemap/blob/9daf368cc945420835af1c8faca7cccd5f8736e3/lib/index.js#L647-L660)

多文件写入及最后状态更新

<details>
<summary>查看原文（14行）</summary>

```text
      if (isNew) {
        state.subjects[subject] = { createdAt: Date.now(), videos: [] }
        createSubjectManual(subject)
      }
      appendVideo(subject, clean, md)
      if (!state.subjects[subject].videos.includes(clean)) state.subjects[subject].videos.push(clean)
      regenerateOverview(subject)
      convertSubject(subject)
      regenerateIndex()
      state.seen[title] = Date.now()
      state.lastTitle = title
      state.lastRunAt = Date.now()
      pruneSeen()
      saveState(statePath, state)
```

</details>

#### 缺口

- 重复转换期间是否产生重复章节或滞后总览未测。
  **影响**：用户需要回索源 Markdown 和 Word。
  **进一步探讨**：首次在全新输出目录检查依赖、重试与两种格式。

<a id="research-q05"></a>

<a id="detail-section-15"></a>

### Q05 · 怎么判断值得替代手工做课后笔记？

**研究主题**：采用判断、新假设与验证、效果与总成本

#### 完整回答

用同一标题与字幕资料跑手工笔记和自动目录。在每个样本记录是否命中正确视频、章节准确、Word 生成时间及手工修订量。假设有准确字幕和真实文件回执时可以减少整理时间；若无字幕时错误率高、回执同文件不一致或需要返工，即保留原流程。当前优先观望，调试应先验收单个公开课程。

#### 证据与依据

**依据 1 · 源码核查**：[lib/index.js:414-429](https://github.com/linner1224/dsh-video-coursemap/blob/9daf368cc945420835af1c8faca7cccd5f8736e3/lib/index.js#L414-L429)

输入覆盖可用于样本分组

<details>
<summary>查看原文（16行）</summary>

```text
async function generate(ctx, config, { title, subject, keywords, content }) {
  const system = '你是学习笔记整理专家，为视频课程生成「知识地图」（Markdown + Mermaid 思维导图）。'
  const safeTitle = mermaidSafe(title)
  let srcBlock = ''
  if (content) {
    const parts = []
    if (content.desc) parts.push('【视频简介】\n' + content.desc.slice(0, 800))
    if (content.tags?.length) parts.push('【视频标签】\n' + content.tags.join('、'))
    if (content.transcript) parts.push('【字幕/讲解文本（节选）】\n' + content.transcript.slice(0, 1500))
    if (content.danmaku?.length) parts.push('【弹幕（节选 ' + content.danmaku.length + ' 条）】\n' + content.danmaku.slice(0, 120).join('\n'))
    if (content.comments?.length) parts.push('【评论区热评（节选 ' + content.comments.length + ' 条）】\n' + content.comments.slice(0, 20).join('\n'))
    if (parts.length) srcBlock = '\n\n已抓取到以下视频真实内容/弹幕/评论，请基于它们总结（不要凭空编造）：\n\n' + parts.join('\n\n')
  }
  const user = `视频标题：${title}
学科：${subject}
关键词：${keywords.join('、')}${srcBlock}
```

</details>

**依据 2 · 源码核查**：[lib/index.js:651-667](https://github.com/linner1224/dsh-video-coursemap/blob/9daf368cc945420835af1c8faca7cccd5f8736e3/lib/index.js#L651-L667)

文件与状态结果分开

<details>
<summary>查看原文（17行）</summary>

```text
      appendVideo(subject, clean, md)
      if (!state.subjects[subject].videos.includes(clean)) state.subjects[subject].videos.push(clean)
      regenerateOverview(subject)
      convertSubject(subject)
      regenerateIndex()
      state.seen[title] = Date.now()
      state.lastTitle = title
      state.lastRunAt = Date.now()
      pruneSeen()
      saveState(statePath, state)
      console.log(`[dsh-video-coursemap] ${isNew ? '新学科' : '更新学科'}「${subject}」 ← ${clean}`)
    } catch (error) {
      logLine(`error title=${JSON.stringify(title)} msg=${error?.message ?? error}`)
      console.error('[dsh-video-coursemap] 处理失败（不影响后续轮询）：', error)
    } finally {
      running = false
    }
```

</details>

**依据 3 · 源码核查**：[lib/index.js:759-764](https://github.com/linner1224/dsh-video-coursemap/blob/9daf368cc945420835af1c8faca7cccd5f8736e3/lib/index.js#L759-L764)

可复核的误报机制

```text
      // 若另有处理在进行，等待其结束（最多 90 秒），避免被静默丢弃
      let waited = 0
      while (running && waited < 90000) { await sleep(1000); waited += 1000 }
      await processTitle(title)
      return { ok: true, message: `已处理「${title}」，已生成 Word 文档。输出目录：${config.outputDir}` }
    },
```

#### 缺口

- 缺接受端文件和内容的同项对照。
  **影响**：无据扩大到后台学习自动化。
  **进一步探讨**：先以可重复的三个公开样本试验。

[返回分类](../../views/categories/RESEARCH-KNOWLEDGE.md) · [返回首页](../../../README.md)
