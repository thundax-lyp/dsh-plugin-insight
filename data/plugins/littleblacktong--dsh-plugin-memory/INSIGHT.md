# DSH Plugin Memory

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)

源码版本：[7807c3a](https://github.com/LittleBlackTong/dsh-plugin-memory/tree/7807c3ae23cb8ae63fb7844080d94250a1d72d5e)

<!-- BEGIN META -->
[![GitHub ★ 48](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=48&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/LittleBlackTong/dsh-plugin-memory) [![npm 30d 40,837](https://img.shields.io/static/v1?label=npm+30d&message=40%2C837&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-plugin-memory) [![最新发布 2026-11-30](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-30&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-plugin-memory)
<!-- END META -->

> **功能**：用 Markdown 保存 DSH 跨会话记忆，提供启动注入、检索、回顾和整理。

> **亮点**：[Q01](#research-q01) 保留启动快照和近期日志分层，[Q02](#research-q02) 增加按最近问题排序的短片段，是从固定背景走到有选择回忆的具体增量。

> **主要限制**：[Q03](#research-q03) 的会话关闭可能过期且不等于搜索或存储关闭。[Q04](#research-q04) 的 Git 保存与停用也需分别核对。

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
  - [Q01 · 跨会话连续性原有哪几层，新版本能多召回什么？](#detail-section-11)
  - [Q02 · 查询怎样从最后用户消息变成有界的记忆结果？](#detail-section-12)
  - [Q03 · 关闭会话是否也能关闭搜索、预览和历史留存？](#detail-section-13)
  - [Q04 · 从记忆库维护到退出，需要核对哪些实际状态？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：[Q01](#research-q01) 的用户反复回到已有项目，希望不用重复解释决定和术语。

手工记录或把同一段背景贴入每个会话。插件提供预算化自动注入及按需召回，但需要维护文件内容和范围。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 启动注入 | 复用背景、近期日志 | 受会话与宿主活动限制 |
| 按需检索 | 为最近问题选择片段 | 得分及长度不表示正确或授权 |
| 时间轴和整理 | 导航日志和发现候选 | 原始资料与历史独立管理 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| DSH System Prompt、Skill 与 Agent 服务 | 宿主必需 | 接线提示与生命周期 | 不能按插件运行 |
| 独立 Markdown 目录 | 必需 | 保存长期背景 | 无可召回资料 |
| Git 与独立仓库 | 仅自动提交 | 保存目录变更 | 跳过自动提交 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 准备 | 用户创建隔离测试库 | 提交前确认只含合成资料 |
| 对照 | 在宿主发两个有标注结果的请求 | 核对选中片段与对应页面 |
| 退出 | 停用并复核多层状态 | 无法确认时保留手工方案 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次 | 磁盘及本机测试资源 | 建立独立目录与资料 | 用时未知 |
| 持续 | 词项计算、提示预算与可选回顾 | 审查笔记、重复和权限 | 大库占用与付费均未知 |
| 失败恢复 | 可能要回看 Git 和模型日志 | 核对停用和历史 | 退出工时未知 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 背景延续 | 三类段在不同条件生成 | 实际任务回答更准确 |
| 记忆导航 | 日志时间轴与候选检索 | 错误匹配与延迟 |
| 数据退出 | 会话规则和插件释放路径 | 宿主真实路由与长久权限效果 |

> **思考**：[Q03](#research-q03) 的会话关闭可能过期且不等于搜索或存储关闭。[Q04](#research-q04) 的 Git 保存与停用也需分别核对。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01) 保留启动快照和近期日志分层，[Q02](#research-q02) 增加按最近问题排序的短片段，是从固定背景走到有选择回忆的具体增量。

[Q02](#research-q02) 分隔静态段与动态查询，[Q03](#research-q03) 的会话 TTL、路由与文件去向需要显式测试。

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q03](#research-q03) 的会话关闭可能过期且不等于搜索或存储关闭。[Q04](#research-q04) 的 Git 保存与停用也需分别核对。

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q04](#research-q04) 先使用无敏感资料的独立目录对照，检索结果或历史范围不明时保持手工查阅。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定源码支持注入、搜索和维护机制，未验证实际宿主、模型、检索收益或数据退出。

- 已检查：作者 README、包清单、源码路径 lib/activity-tracker.js、lib/autocommit.js、lib/client.js、lib/index.js、lib/retrieval.js、lib/session-gate.js、lib/timeline.js、package.json、scripts/memory.mjs 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定版本的运行时注入、目录检索、时间轴、会话控制、CLI 及本地提交源码。
- 下一步：用合成笔记核验检索与旧配置默认为开、会话到期、路由授权及热停。

**分析版本**

- **仓库**：[LittleBlackTong/dsh-plugin-memory](https://github.com/LittleBlackTong/dsh-plugin-memory)
- **版本号**：0.22.0（[固定提交 7807c3a](https://github.com/LittleBlackTong/dsh-plugin-memory/tree/7807c3ae23cb8ae63fb7844080d94250a1d72d5e)）
- **版本日期**：2026-11-30（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q04](#research-q04) 比较固定启动和查询段的正确引用及退出成本。若误召回或删除边界无法确认便保留手工笔记。

用合成笔记核验检索与旧配置默认为开、会话到期、路由授权及热停。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 15 | 2214 | — | — | 28637 |
| .js | source | 32 | 10266 | 7352 | 2310 | — |
| .mjs | source | 1 | 713 | 598 | 74 | — |
| .mjs | test | 47 | 8301 | 7190 | 411 | — |

</details>

**活跃度**

[![Issue 未关闭 5](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=5&color=737b86&logo=github)](https://github.com/LittleBlackTong/dsh-plugin-memory/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 10](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=10&color=737b86&logo=github)](https://github.com/LittleBlackTong/dsh-plugin-memory/issues?q=is%3Aissue+created%3A2026-11-02T03%3A14%3A18.784Z..2026-12-02T03%3A14%3A18.784Z) [![近30天关闭 6](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=6&color=737b86&logo=github)](https://github.com/LittleBlackTong/dsh-plugin-memory/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-02T03%3A14%3A18.784Z..2026-12-02T03%3A14%3A18.784Z)



统计日期：2026-12-02。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：上次正式研究固定于 5a3f94c59a8966565778ff01d24649558e0ca7f1。当前 0.22.0 的查询检索能否改善已有 Markdown 跨会话回忆，同时保持会话、搜索和历史边界可核查？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 跨会话连续性原有哪几层，新版本能多召回什么？

**研究主题**：场景与需求、贡献与相对优势、功能与机制

#### 完整回答

持续项目可把术语与长期决定放进独立 Markdown 目录。启动贡献在满足会话和活动条件后渲染预算内固定材料，session 模式可保留首次文本；近期日志另一个段落动态渲染。Skill 的注册带本地资源路径，但真正的写入、检索与整理仍依赖宿主的 Agent。相对每次手抄背景，这允许同一目录跨会话复用。0.22.0 加入按问题检索的第三个段，不改变已经选定的启动快照；旧模式仍可退回固定文档和手工查询。三类段出现于系统提示时会被所选模型看见，不能默认视作仅本机处理。

#### 证据与依据

**依据 1 · 源码核查**：[lib/index.js:487-528](https://github.com/LittleBlackTong/dsh-plugin-memory/blob/7807c3ae23cb8ae63fb7844080d94250a1d72d5e/lib/index.js#L487-L528)

启动段检查会话和活动条件并支持固定会话快照。

<details>
<summary>查看原文（42行）</summary>

```text
    if (wantBoot) {
      disposeBoot()
      bootDispose = ctx.systemPrompt.context({
        name: 'memory-boot',
        order: -200,
        text: (context) => {
          // A throwing runtime-context callback fails the whole prompt build and
          // makes every session unusable. Swallow errors: worst case memory is
          // not injected, the session keeps working.
          try {
            // Per-agent gate: no agent context (e.g. a global preview) injects
            // unconditionally; an agent injects only once it has spoken and is
            // the active session.
            const resolved = store.get()
            const agent = context?.agent
            // User intent first (the session switch), then the two polite gates.
            if (agent && !sessionEnabled(agent, resolved)) return ''
            if (agent && !tracker.shouldInject(agent.id, resolved)) return ''
            // Tone drift rides on the boot block (charged to its budget). Read
            // live from the store so the Settings select applies on the next
            // prompt build without a reload.
            const toneGuide = resolved.toneGuideEnabled
              ? buildToneGuide({ intensity: resolved.toneIntensity, language: 'zh' })
              : ''
            const options = {
              bootFiles,
              bootMaxChars,
              bootFileBudgets,
              toneGuide,
              // The volatile log tail is injected by `memory-recent` instead.
              includeRecentActivity: false,
            }
            if (agent && resolved.bootSnapshot === 'session') {
              const signature = snapshotSignature(resolved, memoryDir)
              const hit = bootSnapshots.get(agent.id)
              if (hit !== undefined && hit.signature === signature) return hit.text
              const text = renderBootBlock(memoryDir, options)
              bootSnapshots.set(agent.id, { text, signature })
              if (bootSnapshots.size > 64) bootSnapshots.delete(bootSnapshots.keys().next().value)
              return text
            }
            return renderBootBlock(memoryDir, options)
```

</details>

**依据 2 · 源码核查**：[lib/index.js:535-550](https://github.com/LittleBlackTong/dsh-plugin-memory/blob/7807c3ae23cb8ae63fb7844080d94250a1d72d5e/lib/index.js#L535-L550)

近期日志与启动段独立并受会话和活动条件。

<details>
<summary>查看原文（16行）</summary>

```text
      // The volatile tail (recent log entries) lives in its own segment with a
      // late order, so a mid-session digest changes only that suffix.
      recentDispose = ctx.systemPrompt.context({
        name: 'memory-recent',
        order: 900,
        text: (context) => {
          try {
            const resolved = store.get()
            const agent = context?.agent
            if (agent && !sessionEnabled(agent, resolved)) return ''
            if (agent && !tracker.shouldInject(agent.id, resolved)) return ''
            return renderRecentActivity(memoryDir)
          } catch (error) {
            ctx.logger?.warn?.(`memory: recent context failed: ${error instanceof Error ? error.message : String(error)}`)
            return ''
          }
```

</details>

**依据 3 · 源码核查**：[lib/index.js:557-578](https://github.com/LittleBlackTong/dsh-plugin-memory/blob/7807c3ae23cb8ae63fb7844080d94250a1d72d5e/lib/index.js#L557-L578)

按当前 Agent 最近用户消息取最多三项，有短缓存及失败降级。

<details>
<summary>查看原文（22行）</summary>

```text
      retrievalDispose = ctx.systemPrompt.context({
        name: 'memory-retrieval',
        order: 850,
        text: (context) => {
          try {
            const resolved = store.get()
            if (resolved.retrievalEnabled === false) return ''
            const agent = context?.agent
            if (agent === undefined) return ''
            if (!sessionEnabled(agent, resolved)) return ''
            if (!tracker.shouldInject(agent.id, resolved)) return ''
            const query = tracker.lastUserMessage(agent.id)
            if (typeof query !== 'string' || query.trim().length === 0) return ''
            const cached = retrievalCache.get(agent.id)
            if (cached !== undefined && cached.query === query && Date.now() - cached.at < 10_000) return cached.text
            const text = renderRetrievalBlock(searchMemory(currentMemoryDir, query, { limit: 3 }))
            retrievalCache.set(agent.id, { query, text, at: Date.now() })
            if (retrievalCache.size > 64) retrievalCache.delete(retrievalCache.keys().next().value)
            return text
          } catch (error) {
            ctx.logger?.warn?.(`memory: retrieval context failed: ${error instanceof Error ? error.message : String(error)}`)
            return ''
```

</details>

**依据 4 · 源码核查**：[lib/index.js:586-597](https://github.com/LittleBlackTong/dsh-plugin-memory/blob/7807c3ae23cb8ae63fb7844080d94250a1d72d5e/lib/index.js#L586-L597)

向宿主注册带资源路径的记忆 Skill。

<details>
<summary>查看原文（12行）</summary>

```text
    if (wantSkill) {
      disposeSkill()
      skillDispose = ctx.skills.register({
        name: MEMORY_SKILL_NAME,
        description: MEMORY_SKILL_DESCRIPTION,
        whenToUse: MEMORY_SKILL_WHEN_TO_USE,
        content: memorySkillContent(),
        source: 'dsh-plugin-memory',
        resourceBase: { kind: 'directory', path: memoryDir },
      })
    } else {
      disposeSkill()
```

</details>

#### 缺口

- 未实测真实宿主的模型输入和任务中正确引用率
  **影响**：不能从已注册上下文推断跨版本回忆正确
  **进一步探讨**：用含明确答案的合成术语比较只加载启动段和加入检索段的结果

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 查询怎样从最后用户消息变成有界的记忆结果？

**研究主题**：功能与机制、工程质量与复用、缺陷与关键质疑

#### 完整回答

宿主记录最新用户消息并限制前 2000 字符，检索需要有 Agent、会话与活动条件满足且开关有效。它以词项对标题、标签及正文加权，过滤 raw 和隐藏目录，按得分给出最多三个片段，各 Agent 同查询在短窗口内可复用。源码每次未命中缓存时按需要构建索引，库大或材料频繁修改值得查延迟与新鲜度。单次输出有长度控制，但得分和短摘录不能当成语义正确或授权。CLI 在排序无命中时还会逐行查普通 Markdown，范围可包含元文件和 raw，和宿主检索不完全一致。

#### 证据与依据

**依据 1 · 源码核查**：[lib/activity-tracker.js:75-94](https://github.com/LittleBlackTong/dsh-plugin-memory/blob/7807c3ae23cb8ae63fb7844080d94250a1d72d5e/lib/activity-tracker.js#L75-L94)

最近用户文本独立保存且截断。

<details>
<summary>查看原文（20行）</summary>

```text
   * @param {string} id
   * @param {string} [text] latest user text, used as the retrieval query
   */
  noteUserMessage(id, text) {
    const entry = this.states.get(id)
    if (!entry) return
    entry.hasUserSpoken = true
    entry.lastUserSeq = ++this.seq
    if (typeof text === 'string') entry.lastUserText = text.slice(0, 2000)
  }

  /**
   * Latest real user message text for one agent (empty string when unknown).
   * @param {string} id
   * @returns {string}
   */
  lastUserMessage(id) {
    const entry = this.states.get(id)
    return entry?.lastUserText ?? ''
  }
```

</details>

**依据 2 · 源码核查**：[lib/index.js:557-578](https://github.com/LittleBlackTong/dsh-plugin-memory/blob/7807c3ae23cb8ae63fb7844080d94250a1d72d5e/lib/index.js#L557-L578)

按当前 Agent 最近用户消息取最多三项，有短缓存及失败降级。

<details>
<summary>查看原文（22行）</summary>

```text
      retrievalDispose = ctx.systemPrompt.context({
        name: 'memory-retrieval',
        order: 850,
        text: (context) => {
          try {
            const resolved = store.get()
            if (resolved.retrievalEnabled === false) return ''
            const agent = context?.agent
            if (agent === undefined) return ''
            if (!sessionEnabled(agent, resolved)) return ''
            if (!tracker.shouldInject(agent.id, resolved)) return ''
            const query = tracker.lastUserMessage(agent.id)
            if (typeof query !== 'string' || query.trim().length === 0) return ''
            const cached = retrievalCache.get(agent.id)
            if (cached !== undefined && cached.query === query && Date.now() - cached.at < 10_000) return cached.text
            const text = renderRetrievalBlock(searchMemory(currentMemoryDir, query, { limit: 3 }))
            retrievalCache.set(agent.id, { query, text, at: Date.now() })
            if (retrievalCache.size > 64) retrievalCache.delete(retrievalCache.keys().next().value)
            return text
          } catch (error) {
            ctx.logger?.warn?.(`memory: retrieval context failed: ${error instanceof Error ? error.message : String(error)}`)
            return ''
```

</details>

**依据 3 · 源码核查**：[lib/retrieval.js:123-151](https://github.com/LittleBlackTong/dsh-plugin-memory/blob/7807c3ae23cb8ae63fb7844080d94250a1d72d5e/lib/retrieval.js#L123-L151)

词项检索遍历的目录和 Markdown 文件边界。

<details>
<summary>查看原文（29行）</summary>

```text
function readPages(memoryDir) {
  const docs = []
  const walk = (dir) => {
    let entries
    try {
      entries = readdirSync(dir, { withFileTypes: true })
    } catch {
      return
    }
    for (const entry of entries) {
      const absolute = join(dir, entry.name)
      if (entry.isDirectory()) {
        if (entry.name !== 'raw' && !entry.name.startsWith('.')) walk(absolute)
        continue
      }
      if (!entry.name.endsWith('.md') || META.has(entry.name)) continue
      let text
      try {
        text = readFileSync(absolute, 'utf8')
      } catch {
        continue
      }
      const frontmatter = /^---\r?\n([\s\S]*?)\r?\n---/.exec(text)
      const head = frontmatter?.[1] ?? ''
      const titleMatch = /^title:\s*(.+)$/m.exec(head)
      const tagsMatch = /^tags:\s*\[(.*)\]$/m.exec(head)
      const bodyStart = frontmatter === null ? 0 : frontmatter.index + frontmatter[0].length
      docs.push({
        path: relative(memoryDir, absolute).split(sep).join('/'),
```

</details>

**依据 4 · 源码核查**：[lib/retrieval.js:228-259](https://github.com/LittleBlackTong/dsh-plugin-memory/blob/7807c3ae23cb8ae63fb7844080d94250a1d72d5e/lib/retrieval.js#L228-L259)

按字段加权、排序并返回有限片段。

<details>
<summary>查看原文（32行）</summary>

```text
export function searchMemory(memoryDir, query, options = {}) {
  const limit = Number.isFinite(options.limit) && options.limit > 0 ? Math.trunc(options.limit) : 5
  const baseTokens = tokenize(String(query ?? ''))
  if (baseTokens.length === 0) return []
  const tokens = expandSynonyms(baseTokens)
  const index = options.index ?? buildMemoryIndex(memoryDir)
  const total = index.docs.length
  if (total === 0) return []
  const avgLen = index.avgLen || 1
  const includeSnippet = options.includeSnippet !== false

  const scored = []
  for (const doc of index.docs) {
    let score = 0
    for (const token of tokens) {
      const tfTitle = doc.tf.title.get(token) ?? 0
      const tfTags = doc.tf.tags.get(token) ?? 0
      const tfBody = doc.tf.body.get(token) ?? 0
      const tf = tfTitle * FIELD_WEIGHT.title + tfTags * FIELD_WEIGHT.tags + tfBody * FIELD_WEIGHT.body
      if (tf === 0) continue
      const lenNorm = 1 - B + B * (doc.fieldLen / avgLen)
      score += idf(index.df.get(token) ?? 0, total) * (tf * (K1 + 1)) / (K1 * lenNorm + tf)
    }
    if (score > 0) scored.push({ doc, score })
  }
  scored.sort((a, b) => b.score - a.score)
  return scored.slice(0, limit).map(({ doc, score }) => ({
    path: doc.path,
    title: doc.title,
    score: Math.round(score * 1000) / 1000,
    snippet: includeSnippet ? snippetFor(doc.body, tokens) : '',
  }))
```

</details>

**依据 5 · 源码核查**：[lib/index.js:228-242](https://github.com/LittleBlackTong/dsh-plugin-memory/blob/7807c3ae23cb8ae63fb7844080d94250a1d72d5e/lib/index.js#L228-L242)

用长度预算限制提示片段。

<details>
<summary>查看原文（15行）</summary>

```text
export function renderRetrievalBlock(hits) {
  if (!Array.isArray(hits) || hits.length === 0) return ''
  const lines = ['### 相关记忆（按当前问题检索）']
  let used = 0
  for (const hit of hits) {
    let line = `- ${hit.title}（${hit.path}）：${hit.snippet}`
    if (used + line.length > 900) {
      const room = 900 - used - 1
      if (room < 60) break
      line = `${Array.from(line).slice(0, room - 1).join('')}…`
    }
    lines.push(line)
    used += line.length
  }
  return used === 0 ? '' : lines.join('\n')
```

</details>

**依据 6 · 源码核查**：[scripts/memory.mjs:93-126](https://github.com/LittleBlackTong/dsh-plugin-memory/blob/7807c3ae23cb8ae63fb7844080d94250a1d72d5e/scripts/memory.mjs#L93-L126)

CLI 有字面回退，并明确区别主检索与回退。

<details>
<summary>查看原文（34行）</summary>

```text
function cmdSearch(store, query, touch = false) {
  if (!query) fail('search needs a query')
  const hits = searchMemory(store, query, { limit: 20 })
  if (hits.length > 0) {
    for (const hit of hits) console.log(`${hit.path}  ·  ${hit.title}  (${hit.score})`)
    console.log('')
    for (const hit of hits.slice(0, 5)) console.log(`${hit.path}: ${hit.snippet}`)
    if (touch) {
      const stamped = touchPages(store, hits.map((hit) => hit.path))
      console.log(`— last_access ${today()} stamped on ${stamped.length} page(s)`)
    }
    return
  }
  // 0.21 compatibility: literal grep over EVERY markdown file (meta + raw
  // included, line numbers kept) when the BM25 token search has no hit — e.g.
  // symbols ("C++", emoji) or text that only exists in SOUL/MEMORY/index/log.
  const needle = query.toLowerCase()
  const literal = []
  const hitPages = []
  for (const file of walk(store).filter((f) => f.endsWith('.md'))) {
    const text = readFileSync(file, 'utf8')
    for (const [index, line] of text.split('\n').entries()) {
      if (!line.toLowerCase().includes(needle)) continue
      const rel = relative(store, file).split(sep).join('/')
      literal.push(`${rel}:${index + 1}: ${line.trim().slice(0, 200)}`)
      if (!hitPages.includes(rel)) hitPages.push(rel)
    }
  }
  if (literal.length === 0) {
    console.log(`no matches for "${query}"`)
    return
  }
  console.log('(no BM25 hit; falling back to literal grep over the whole store, 0.21 behaviour)')
  console.log(literal.slice(0, 100).join('\n'))
```

</details>

#### 缺口

- 大库重建、混合中英与同义词误召回未测
  **影响**：不能承诺性能提升、补全或替代人工复核
  **进一步探讨**：用已知相关与无关的合成页面核对 Top 3、误召回及新鲜度

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 关闭会话是否也能关闭搜索、预览和历史留存？

**研究主题**：缺陷与关键质疑、依赖、兼容与流程

#### 完整回答

全局关闭优先于显式会话覆盖，再比较工作区默认。会话覆盖默认 7 天且旧记录读取时会被清理，落盘失败当前进程仍可能显示有效；重启或超期后需读回。无 Agent 的全局启动预览走另一条路，不使用该会话判定；新增按需注入反而要求 Agent。Web 会话操作需要确认实际目标会话。当前搜索处理器直接读取当前目录，时间轴也直接解析同一目录，与注入开关不是一层，应按宿主真实的路由授权另查。停注入不撤回过去模型输入，也不会擦除 Markdown 或 Git。

#### 证据与依据

**依据 1 · 源码核查**：[lib/session-gate.js:204-209](https://github.com/LittleBlackTong/dsh-plugin-memory/blob/7807c3ae23cb8ae63fb7844080d94250a1d72d5e/lib/session-gate.js#L204-L209)

全局关闭优先，显式会话覆盖先于工作区默认。

```text
  effectiveEnabled(sessionId, cwd, config = {}) {
    if (config.globalEnabled === false) return false
    const override = this.getOverride(sessionId)
    if (override !== undefined) return override
    if (matchesWorkspace(cwd, config.disabledWorkspaces)) return false
    return true
```

**依据 2 · 源码核查**：[lib/session-gate.js:32-40](https://github.com/LittleBlackTong/dsh-plugin-memory/blob/7807c3ae23cb8ae63fb7844080d94250a1d72d5e/lib/session-gate.js#L32-L40)

默认会话覆盖 TTL。

```text
/** File name of the session-override store, next to the plugin's memory.json. */
export const SESSION_STATE_FILENAME = 'memory-sessions.json'

/** Days an override stays valid before it is pruned. */
export const DEFAULT_TTL_DAYS = 7

/** Absolute path of the session-override store. */
export function defaultSessionStatePath() {
  return join(process.env.DSH_HOME || join(homedir(), '.dsh'), SESSION_STATE_FILENAME)
```

**依据 3 · 源码核查**：[lib/session-gate.js:146-172](https://github.com/LittleBlackTong/dsh-plugin-memory/blob/7807c3ae23cb8ae63fb7844080d94250a1d72d5e/lib/session-gate.js#L146-L172)

读取期限判断和本地覆盖写入。

<details>
<summary>查看原文（27行）</summary>

```text
  getOverride(sessionId) {
    const entry = this.sessions.get(sessionId)
    if (entry === undefined) return undefined
    const cutoff = this.now() - this.ttlDays * 24 * 60 * 60 * 1000
    if (entry.updatedAt < cutoff) {
      this.sessions.delete(sessionId)
      this.persist()
      return undefined
    }
    return entry.enabled
  }

  /**
   * Pin one session on/off.
   *
   * @param {string} sessionId
   * @param {boolean} enabled
   * @param {string} [cwd] session workspace, kept for debugging the state file
   */
  setOverride(sessionId, enabled, cwd) {
    if (typeof sessionId !== 'string' || sessionId.length === 0) return
    this.sessions.set(sessionId, {
      enabled: enabled === true,
      updatedAt: this.now(),
      ...(typeof cwd === 'string' && cwd.length > 0 ? { cwd } : {}),
    })
    this.persist()
```

</details>

**依据 4 · 源码核查**：[lib/session-gate.js:218-230](https://github.com/LittleBlackTong/dsh-plugin-memory/blob/7807c3ae23cb8ae63fb7844080d94250a1d72d5e/lib/session-gate.js#L218-L230)

保存失败保留进程内行为。

<details>
<summary>查看原文（13行）</summary>

```text
  persist() {
    try {
      mkdirSync(dirname(this.path), { recursive: true })
      const payload = {
        version: 1,
        sessions: Object.fromEntries(this.sessions),
      }
      const tmp = `${this.path}.tmp`
      writeFileSync(tmp, `${JSON.stringify(payload, null, 2)}\n`, 'utf8')
      renameSync(tmp, this.path)
    } catch {
      // best effort: the in-memory gate still works for this process
    }
```

</details>

**依据 5 · 源码核查**：[lib/index.js:496-504](https://github.com/LittleBlackTong/dsh-plugin-memory/blob/7807c3ae23cb8ae63fb7844080d94250a1d72d5e/lib/index.js#L496-L504)

无 Agent 启动预览与会话条件的区别。

```text
          try {
            // Per-agent gate: no agent context (e.g. a global preview) injects
            // unconditionally; an agent injects only once it has spoken and is
            // the active session.
            const resolved = store.get()
            const agent = context?.agent
            // User intent first (the session switch), then the two polite gates.
            if (agent && !sessionEnabled(agent, resolved)) return ''
            if (agent && !tracker.shouldInject(agent.id, resolved)) return ''
```

**依据 6 · 源码核查**：[lib/index.js:940-968](https://github.com/LittleBlackTong/dsh-plugin-memory/blob/7807c3ae23cb8ae63fb7844080d94250a1d72d5e/lib/index.js#L940-L968)

未指定会话时的候选回退及可读回配置。

<details>
<summary>查看原文（29行）</summary>

```text
            // mounted session, preferring one whose workspace contains the
            // memory store: the sidebar only opens `session/<id>/<relative>`
            // addresses, so a session from another project cannot preview it.
            const normalize = (value) => typeof value === 'string'
              ? value.replace(/\\/g, '/').replace(/\/+$/, '')
              : ''
            const memoryRoot = normalize(currentMemoryDir)
            const cwdOf = (agent) => normalize(agent.session?.header?.cwd)
            const insideStore = (agent) => {
              const dir = cwdOf(agent)
              return dir.length > 0 && (memoryRoot === dir || memoryRoot.startsWith(`${dir}/`))
            }
            return roots.find(insideStore)
              ?? roots.find((agent) => cwdOf(agent).length > 0)
              ?? roots[0]
          }
          const sendJson = (status, payload) => {
            res.writeHead(status, { 'content-type': 'application/json; charset=utf-8' })
            res.end(JSON.stringify(payload))
          }
          if (req.method === 'GET') {
            const agent = resolveAgent(url.searchParams.get('sessionId') ?? undefined)
            if (agent === undefined) {
              sendJson(200, { ok: false, reason: 'no-session' })
              return
            }
            // A gate change invalidates the frozen boot text for this agent.
            bootSnapshots.delete(agent.id)
            sendJson(200, { ok: true, ...describeSession(agent, store.get()) })
```

</details>

**依据 7 · 源码核查**：[lib/index.js:1209-1228](https://github.com/LittleBlackTong/dsh-plugin-memory/blob/7807c3ae23cb8ae63fb7844080d94250a1d72d5e/lib/index.js#L1209-L1228)

Web 搜索直接读取当前记忆库，异常降级为空。

<details>
<summary>查看原文（20行）</summary>

```text
    const disposeSearchRoute = webCtx.webServer.register({
      kind: 'exact',
      path: SEARCH_ROUTE_PATH,
      handler: (req, res) => {
        try {
          if (req.method !== 'GET') {
            res.writeHead(405, { 'content-type': 'application/json; charset=utf-8' })
            res.end(JSON.stringify({ error: 'method not allowed' }))
            return
          }
          const url = new URL(req.url ?? SEARCH_ROUTE_PATH, 'http://localhost')
          const query = url.searchParams.get('q') ?? ''
          const limit = Number(url.searchParams.get('k') ?? 5)
          const hits = searchMemory(currentMemoryDir, query, { limit: Number.isFinite(limit) ? limit : 5 })
          res.writeHead(200, { 'content-type': 'application/json; charset=utf-8' })
          res.end(JSON.stringify({ query, hits }))
        } catch (error) {
          ctx.logger?.warn?.(`memory: search route failed: ${error instanceof Error ? error.message : String(error)}`)
          res.writeHead(200, { 'content-type': 'application/json; charset=utf-8' })
          res.end(JSON.stringify({ query: '', hits: [] }))
```

</details>

**依据 8 · 源码核查**：[lib/index.js:1183-1199](https://github.com/LittleBlackTong/dsh-plugin-memory/blob/7807c3ae23cb8ae63fb7844080d94250a1d72d5e/lib/index.js#L1183-L1199)

时间轴直接读目录。

<details>
<summary>查看原文（17行）</summary>

```text
    const disposeTimelineRoute = webCtx.webServer.register({
      kind: 'exact',
      path: TIMELINE_ROUTE_PATH,
      handler: (req, res) => {
        try {
          if (req.method !== 'GET') {
            res.writeHead(405, { 'content-type': 'application/json; charset=utf-8' })
            res.end(JSON.stringify({ error: 'method not allowed' }))
            return
          }
          const payload = buildTimeline(currentMemoryDir)
          res.writeHead(200, { 'content-type': 'application/json; charset=utf-8' })
          res.end(JSON.stringify(payload))
        } catch (error) {
          ctx.logger?.warn?.(`memory: timeline route failed: ${error instanceof Error ? error.message : String(error)}`)
          res.writeHead(200, { 'content-type': 'application/json; charset=utf-8' })
          res.end(JSON.stringify({ events: [], stats: { events: 0, pages: 0 } }))
```

</details>

#### 缺口

- 真实路由访问控制、已发送资料和持久关闭未实测
  **影响**：不能用会话开关当作库的保密与删除机制
  **进一步探讨**：用无敏感测试库检查预览、会话读回与超期重启

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 从记忆库维护到退出，需要核对哪些实际状态？

**研究主题**：工程质量与复用、效果与总成本、采用判断、新假设与验证

#### 完整回答

新版从 log.md 派生可筛选日期和类型的时间轴，缺匹配页面可退回查看日志，侧栏打不开时尝试定位或复制路径。CLI 的 consolidate 只打印归档和近重复建议，不会执行整理；相似度条目需要用户审核。原有自动提交在独立 Git 目录且 Git 可用时保存本地改动，代码段没有推送；卸载会停提交器，但用户应独立核对热停、旧提交和模型已收内容。初次设置目录及权限，持续清理笔记和审阅相关片段，可选回顾可能增加模型调用，退出需核实实际文件、配置和历史。可用无敏感的分库比较固定启动和查询召回的正确引用、人工时间、停用后恢复，若误召回或保密边界不可核验就退回手工笔记。

#### 证据与依据

**依据 1 · 源码核查**：[lib/timeline.js:133-154](https://github.com/LittleBlackTong/dsh-plugin-memory/blob/7807c3ae23cb8ae63fb7844080d94250a1d72d5e/lib/timeline.js#L133-L154)

时间轴从原日志和页面匹配派生。

<details>
<summary>查看原文（22行）</summary>

```text
export function buildTimeline(memoryDir) {
  const pages = typeof memoryDir === 'string' && existsSync(memoryDir) ? readPageIndex(memoryDir) : []
  let text = ''
  try {
    const logPath = join(memoryDir, 'log.md')
    if (existsSync(logPath)) text = readFileSync(logPath, 'utf8')
  } catch {
    // unreadable log: empty timeline
  }

  const events = []
  for (const line of text.split(/\r?\n/)) {
    const match = LOG_LINE.exec(line)
    if (!match) continue
    const [, date, kind, rawTitle] = match
    const title = rawTitle.trim()
    /** @type {{ date: string, kind: string, group: string, title: string, path?: string }} */
    const event = { date, kind, group: groupOf(kind), title }
    const path = matchPath(title, pages)
    if (path !== undefined) event.path = path
    events.push(event)
  }
```

</details>

**依据 2 · 源码核查**：[lib/client.js:2739-2769](https://github.com/LittleBlackTong/dsh-plugin-memory/blob/7807c3ae23cb8ae63fb7844080d94250a1d72d5e/lib/client.js#L2739-L2769)

对应页面、日志与无法侧栏打开的具体回退。

<details>
<summary>查看原文（31行）</summary>

```text
    async function openTimelineEvent(event, options = {}) {
      const setNotice = typeof options.setNotice === 'function' ? options.setNotice : () => {}
      const t = typeof options.t === 'function' ? options.t : fallbackT
      let config
      try {
        config = await fetch(CONFIG_URL).then((response) => (response.ok ? response.json() : undefined))
      } catch {
        config = undefined
      }
      const memoryDir = typeof config?.memoryDir === 'string' && config.memoryDir.length > 0
        ? config.memoryDir.replace(/\\/g, '/').replace(/\/+$/, '')
        : undefined
      if (memoryDir === undefined) {
        setNotice(t('timelineNoMemoryDir'))
        return { ok: false, reason: 'no-memory-dir' }
      }
      const relative = typeof event?.path === 'string' && event.path.length > 0 ? event.path : 'log.md'
      const result = await openMemoryPath(`${memoryDir}/${relative}`)
      if (result.ok === true) {
        if (typeof event?.path !== 'string' || event.path.length === 0) setNotice(t('timelineNoPage'))
        return result
      }
      // The sidebar only previews files inside the session workspace and the
      // memory store usually lives elsewhere: reveal the file instead of
      // claiming success that never happened (same fallback as graph nodes).
      if (await revealMemoryPath(relative)) {
        setNotice(typeof event?.path === 'string' && event.path.length > 0 ? t('timelineRevealed') : t('timelineNoPage'))
        return result
      }
      setNotice((await copyMemoryPathToClipboard(relative)) ? t('graphRevealFallback') : t('timelineOpenError'))
      return result
```

</details>

**依据 3 · 源码核查**：[scripts/memory.mjs:174-184](https://github.com/LittleBlackTong/dsh-plugin-memory/blob/7807c3ae23cb8ae63fb7844080d94250a1d72d5e/scripts/memory.mjs#L174-L184)

整理命令只输出候选计划。

<details>
<summary>查看原文（11行）</summary>

```text
function cmdConsolidate(store) {
  const lines = []
  const pages = collectPagesWithSalience(store)
  const todayIso = today()
  const stale = pages.filter((page) => page.salience === 3 && page.lastAccess !== undefined && (Date.parse(todayIso) - Date.parse(page.lastAccess)) / 86400000 > 90)
  if (stale.length > 0) lines.push(`archive ${stale.length} cold page(s): ${stale.slice(0, 8).map((page) => page.path).join(', ')}`)
  const pairs = findDuplicatePages(store, { threshold: 0.5, limit: 8 })
  if (pairs.length > 0) lines.push(`merge/relink ${pairs.length} near-duplicate pair(s): ${pairs.slice(0, 4).map((pair) => `${pair.a} ≈ ${pair.b}`).join('; ')}`)
  console.log(lines.length === 0 ? 'nothing to consolidate' : lines.join('\n'))
  console.log('(dry run: no file was changed)')
}
```

</details>

**依据 4 · 源码核查**：[lib/index.js:471-484](https://github.com/LittleBlackTong/dsh-plugin-memory/blob/7807c3ae23cb8ae63fb7844080d94250a1d72d5e/lib/index.js#L471-L484)

记忆目录及自动提交器配置实际接线。

<details>
<summary>查看原文（14行）</summary>

```text
    // Auto-commit follows the store dir: create on first build, restart
    // when the dir changes. (The first rebuild must create it too — the
    // dir only "changes" on a later config edit.)
    if (committer === undefined || memoryDir !== currentMemoryDir) {
      currentMemoryDir = memoryDir
      disposeCommitter()
      if (resolved.enabled && config.autoCommit !== false) {
        committer = new AutoCommitter(memoryDir, {
          quietSeconds: config.autoCommitQuietSeconds,
          intervalSeconds: config.autoCommitIntervalSeconds,
          logger: ctx.logger,
        })
        committer.start()
      }
```

</details>

**依据 5 · 源码核查**：[lib/autocommit.js:100-111](https://github.com/LittleBlackTong/dsh-plugin-memory/blob/7807c3ae23cb8ae63fb7844080d94250a1d72d5e/lib/autocommit.js#L100-L111)

仅 Git 目录且二进制存在时启动。

<details>
<summary>查看原文（12行）</summary>

```text
  /** Begin polling; no-op when disabled or the store isn't a git repo. */
  start() {
    if (this.disposed || !this.enabled) return
    if (!existsSync(join(this.memoryDir, '.git'))) {
      this.logger?.info?.(`memory: auto-commit skipped — ${this.memoryDir} is not a git repository`)
      return
    }
    if (!gitAvailable()) {
      this.logger?.warn?.('memory: auto-commit skipped — git binary not found on PATH')
      return
    }
    this.gitOk = true
```

</details>

**依据 6 · 源码核查**：[lib/autocommit.js:143-166](https://github.com/LittleBlackTong/dsh-plugin-memory/blob/7807c3ae23cb8ae63fb7844080d94250a1d72d5e/lib/autocommit.js#L143-L166)

在记忆库内暂存改动并提交到本地历史。

<details>
<summary>查看原文（24行）</summary>

```text
    if (this.disposed || !this.gitOk || this.committing) return
    const dirty = this.isDirty()
    if (!dirty) {
      this.dirtySince = 0
      return
    }
    const now = Date.now()
    if (this.dirtySince === 0) this.dirtySince = now
    if (!initial && now - this.dirtySince < this.quietMs) return

    this.committing = true
    try {
      execFileSync('git', ['-C', this.memoryDir, 'add', '-A'], { stdio: 'pipe' })
      if (!this.hasStaged()) {
        // Everything changed is ignored (e.g. .DS_Store, tarballs): nothing
        // to commit — treat as clean so the poll loop stays quiet.
        this.dirtySince = 0
        return
      }
      const stamp = new Date().toISOString()
      execFileSync('git', ['-C', this.memoryDir, 'commit', '-m', `digest: auto-commit memory store ${stamp}`], { stdio: 'pipe' })
      this.dirtySince = 0
      this.logger?.info?.(`memory: auto-committed store at ${this.memoryDir}`)
    } catch (error) {
```

</details>

**依据 7 · 源码核查**：[lib/index.js:1236-1241](https://github.com/LittleBlackTong/dsh-plugin-memory/blob/7807c3ae23cb8ae63fb7844080d94250a1d72d5e/lib/index.js#L1236-L1241)

插件释放时明确停止提交器。

```text
  return () => {
    disposeBoot()
    disposeSkill()
    disposeCommitter()
    tracker.dispose()
  }
```

#### 缺口

- 无人维护是否累积误召回、真实模型和恢复成本均未知
  **影响**：只能在隔离目录观察，不将其当安全或备份方案
  **进一步探讨**：对合成材料检查误召回、配置热停、历史读取和手工退路

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)
