# dsh-memewiki

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)

源码版本：[588ec31](https://github.com/thawline/dsh-memewiki/tree/588ec315a3c231e38e59ee00a79316d8eea2b3cb)

<!-- BEGIN META -->
[![GitHub ★ 146](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=146&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/thawline/dsh-memewiki)
<!-- END META -->

> **功能**：将中文网络梗词库接入 DSH，提供离线查询、会话预查、词条维护和社区反馈。

> **亮点**：[Q01](#research-q01) 单记录离线词库把判断和可核查条目带入宿主，减少为常用词切到浏览器查找的步骤。[Q02](#research-q02) 明确分开查词与更新，默认的同步方式尽量保留本地修改。

> **主要限制**：[Q01](#research-q01) 近似匹配可能挑错词并直接写入提示。[Q03](#research-q03) 同意提示无法代替执行时授权，宿主访问控制和实际外发内容需独立核对。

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
  - [Q01 · 离线查询、预查和模型工具各如何命中？](#detail-section-11)
  - [Q02 · 编辑与同步怎样改变本地词库？](#detail-section-12)
  - [Q03 · 反馈和设置会把哪些内容带出宿主？](#detail-section-13)
  - [Q04 · 怎样判断检索有价值，何时暂缓采用？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：中文会话中的助手需要识别梗名、缩写和来源，用户希望在会话中先查出处并减少模型自行补全的解释。

人工打开公开词条可以核对来源，模型原生回答可能已经知道一些词。插件把查找放进会话，并在典型问句提供词条提示；匹配仍是规则与本地字符串检索。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 本地查词 | 按标题和别名找用法或出处 | 词库有限，近似命中需人工核对 |
| 会话预查 | 在指定问法向提示加入一条词库记录 | 依赖宿主会话接口与开关，误匹配可能影响回答 |
| 词库维护 | 编辑本地记录并按需同步站点新词 | 需要写权限，部分拉取可失败 |
| 社区反馈 | 将明确审核的词条建议送往维护站点 | 需要单独确认授权和联系凭据，收到请求不等于审核通过 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| Node 内置 SQLite 与随包数据 | 查词需要 | 查询本地词条 | 无结果或工具为空 |
| DSH 提示与会话事件服务 | 自动预查需要 | 读取最近用户词语并组装提示 | 仍可手工核对词条 |
| 宿主 Web 管理鉴权 | 管理前提 | 限制本地修改和对外操作 | 暂缓采用 |
| 词库外部服务 | 下载和反馈需要 | 更新公开词库及提交审核 | 保留离线词库 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 检查 | 核对隔离环境、固定词库和宿主授权 | 无真实反馈凭据 |
| 对照 | 先人工查询已知词、歧义词及普通语句 | 能回查实际词条，没命中有明确提示 |
| 退出 | 发现语义错误或权限不明就暂停 | 用原始词条来源或关自动预查 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次 | 固定数据库随包安装占磁盘 | 核权限与查词覆盖 | 实际安装耗时未知 |
| 持续 | SQLite 与同步备份，外部服务仅在对应功能 | 复核近似命中、维护词条和解释 | 更新成本及模型增量未测 |
| 恢复 | 备份占空间 | 恢复词库和检查反馈请求 | 不知道具体失败比例及恢复耗时 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 提前查词 | 条件性本地检索并注入一条词条 | 实际回答质量和误报 |
| 词库更新 | 子进程和备份事务 | 全量新条目是否成功 |
| 明确反馈 | 可产生外部审核请求 | 同意执行边界和实际公开结果 |

> **思考**：[Q01](#research-q01) 近似匹配可能挑错词并直接写入提示。[Q03](#research-q03) 同意提示无法代替执行时授权，宿主访问控制和实际外发内容需独立核对。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01) 单记录离线词库把判断和可核查条目带入宿主，减少为常用词切到浏览器查找的步骤。[Q02](#research-q02) 明确分开查词与更新，默认的同步方式尽量保留本地修改。

自动触发、主动查询与同步分层处理。SQLite 只读与读写连接分离，写库前备份。外部反馈有本地凭据和精确标题约束；用户同意未见执行层回执。

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q01](#research-q01) 近似匹配可能挑错词并直接写入提示。[Q03](#research-q03) 同意提示无法代替执行时授权，宿主访问控制和实际外发内容需独立核对。

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q04](#research-q04) 先观察个人隔离环境的本地查询，并保持外部反馈不连接。近似命中无法用原出处核对或宿主授权不明时，暂缓安装使用。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定源码与随包数据库静态核查，未执行目标插件或任何外部反馈。

- 已检查：作者 README、包清单、源码路径 package.json、README.md、CHANGELOG.md、cordis.patch.yml、lib/index.js、scripts/sync-cnmeme.mjs、lib/client.js 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：首次独立研究，固定根包实现、随包 SQLite 文件头及条目统计、仓库来源和发行边界。二进制词库不作为本报告的嵌入源码正文。
- 下一步：固定 Git 词库 SHA-1 blob 359045aa0797a3a1c47880488acdb73a5a6bad2e 通过独立 SQLite 内存只读统计验证 6792 条和 6792 个不同标题。未启动插件或宿主，未同步、联系站点或提交反馈。

**分析版本**

- **仓库**：[thawline/dsh-memewiki](https://github.com/thawline/dsh-memewiki)
- **版本号**：0.1.20（[固定提交 588ec31](https://github.com/thawline/dsh-memewiki/tree/588ec315a3c231e38e59ee00a79316d8eea2b3cb)）
- **版本日期**：2026-11-07（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q04](#research-q04) 显示匹配类型、目标条目身份和拟反馈正文，或可让用户更早发现误判或外发歧义。用人工标注的真实词与合成语句对照判断。

固定 Git 词库 SHA-1 blob 359045aa0797a3a1c47880488acdb73a5a6bad2e 通过独立 SQLite 内存只读统计验证 6792 条和 6792 个不同标题。未启动插件或宿主，未同步、联系站点或提交反馈。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 2 | 354 | — | — | 5584 |
| .js | source | 2 | 1992 | 1737 | 110 | — |
| .mjs | source | 1 | 299 | 244 | 30 | — |

</details>

**活跃度**

[![Issue 未关闭 1](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=1&color=737b86&logo=github)](https://github.com/thawline/dsh-memewiki/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 3](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=3&color=737b86&logo=github)](https://github.com/thawline/dsh-memewiki/issues?q=is%3Aissue+created%3A2026-11-09T02%3A26%3A15.955Z..2026-12-09T02%3A26%3A15.955Z) [![近30天关闭 2](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=2&color=737b86&logo=github)](https://github.com/thawline/dsh-memewiki/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-09T02%3A26%3A15.955Z..2026-12-09T02%3A26%3A15.955Z)



统计日期：2026-12-09。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：本地梗词库怎样为 DSH 提供可核查的解释，哪些边界决定可安全采用？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 离线查询、预查和模型工具各如何命中？

**研究主题**：场景与需求、功能与机制、贡献与相对优势、依赖、兼容与流程

#### 完整回答

中文会话中的助手遇到不熟悉的梗名、缩写或出处，可先查固定本地词库再回答。自动预查要求宿主暴露会话事件快照，逆序读取最近用户消息、跳过有其他来源标记的内容。规则以常见问梗句尾、裸词长度和停用词筛选，有命中后将单一词条的标签、用法、摘要或来源裁短并注入系统提示。用户明确教梗时走特殊反馈引导，即便词库未命中也可出现询问。手工关闭预查后，模型查词工具仍单独注册。没词条或 DB 查找异常返回空结果，工具文案提出承认不知道；宿主未实现相应会话接口时预查也为空。用户是否看到较少的错误解释，需分别检查命中与最终回答。

词库优先精确标题、整项别名，再尝试标题前缀、用户问题包含标题和满足长度条件的反向包含。近似匹配只取一个候选，可能把同前缀的另一个词当成正确来源。相对让模型自行解释或手工搜网页，实际增加的是在会话内查询本地记录的途径。由固定 Git blob 只读载入内存 SQLite，本次实际查询到 6,792 行、6,792 个不同标题，元数据构建时间是 2026-11-05 12:48:06。这是固定分发数据的覆盖数量，不代表词条准确、当前或社区授权完整。查询本身不请求词库站点，模型后续如何处理上下文仍依赖宿主部署。

#### 证据与依据

**依据 1 · 源码核查**：[lib/index.js:524-536](https://github.com/thawline/dsh-memewiki/blob/588ec315a3c231e38e59ee00a79316d8eea2b3cb/lib/index.js#L524-L536)

懒打开随包 SQLite 的只读连接。

<details>
<summary>查看原文（13行）</summary>

```text
function 开词库() {
  if (词库加载过) return db
  词库加载过 = true
  try {
    if (!existsSync(词库文件)) return db
    if (!DatabaseSync) return db
    // 只读打开；Node 24 自带 node:sqlite，不用装驱动
    db = new DatabaseSync(词库文件, { readOnly: true })
  } catch (e) {
    console.warn('[memewiki] 打开词库失败：' + (e && e.message))
    db = null
  }
  return db
```

</details>

**依据 2 · 源码核查**：[lib/index.js:557-595](https://github.com/thawline/dsh-memewiki/blob/588ec315a3c231e38e59ee00a79316d8eea2b3cb/lib/index.js#L557-L595)

精确、别名、前缀与包含路径依次选择单一候选。

<details>
<summary>查看原文（39行）</summary>

```text
function 查词库(query) {
  const q = String(query || '').trim()
  if (!q) return null
  const conn = 开词库()
  if (!conn) return null
  try {
    // 1) 完全一样
    const exact = conn.prepare('SELECT * FROM memes WHERE title = ?').get(q)
    if (exact) return exact
    // 1.5) 别名（缩写/俗称：「kskbl」→「康神开播了」）。别名逗号分隔，整项精确比对。
    const 别名 = conn.prepare(
      "SELECT * FROM memes WHERE aliases IS NOT NULL AND instr(',' || lower(aliases) || ',', ',' || lower(?) || ',') > 0 LIMIT 1",
    ).get(q)
    if (别名) return 别名
    // 2) 标题以查询词开头（「48」→「48上单」、「tes」→「TES48」）。
    //    前缀比"包含"更精确，不会像两字中文那样乱中；取最短的那条，最接近。
    const 前缀 = conn.prepare(
      "SELECT * FROM memes WHERE lower(title) LIKE lower(?) || '%' ORDER BY length(title) ASC LIMIT 1",
    ).get(q)
    if (前缀) return 前缀
    // 3) 查询词里包含标题（问「去码头整点薯条是什么梗」）——取最长标题，最具体
    const 反查 = conn.prepare(
      'SELECT * FROM memes WHERE length(title) >= 2 AND instr(?, title) > 0 ORDER BY length(title) DESC LIMIT 1',
    ).get(q)
    if (反查) return 反查
    // 4) 标题里包含查询词（短着问「码头整」）。
    //    中文至少 3 个字才做，否则「码头」「典」这种随手两字会乱中；
    //    纯数字/字母（「48」「233」）两字也放宽——它们够specific，不放开就查不到「48上单」。
    const 短词放宽 = q.length >= 2 && /^[0-9a-z]+$/i.test(q)
    if (q.length >= 3 || 短词放宽) {
      const 正查 = conn.prepare(
        'SELECT * FROM memes WHERE instr(title, ?) > 0 ORDER BY length(title) ASC LIMIT 1',
      ).get(q)
      if (正查) return 正查
    }
    return null
  } catch (e) {
    console.warn('[memewiki] 查词库失败：' + (e && e.message))
    return null
```

</details>

**依据 3 · 源码核查**：[lib/index.js:637-647](https://github.com/thawline/dsh-memewiki/blob/588ec315a3c231e38e59ee00a79316d8eea2b3cb/lib/index.js#L637-L647)

命中词条字段限定及长度裁剪。

<details>
<summary>查看原文（11行）</summary>

```text
function 词条文本(row) {
  if (!row) return ''
  const 标题 = String(row.title || '')
  const 用法 = 截断(row.usage, 700)
  const 解释 = 截断(row.summary || row.origin || '', 500)
  const 标签 = 截断(row.tags, 120)
  const lines = [`[梗百科]「${标题}」`]
  if (标签) lines.push(`标签：${标签}`)
  if (用法) lines.push(`怎么用 / 怎么接：\n${用法}`)
  if (解释) lines.push(`出处与含义：\n${解释}`)
  return lines.join('\n')
```

</details>

**依据 4 · 源码核查**：[lib/index.js:688-706](https://github.com/thawline/dsh-memewiki/blob/588ec315a3c231e38e59ee00a79316d8eea2b3cb/lib/index.js#L688-L706)

问句或裸词筛选与拒绝条件。

<details>
<summary>查看原文（19行）</summary>

```text
function 提取查询(text) {
  const t = 清文本(text)
  if (!t) return null
  const m = 问梗模式.exec(t)
  if (m) {
    let head = t.slice(0, m.index).replace(/^[ ，,。.！!？?]+|[ ，,。.！!？?]+$/g, '')
    head = head.replace(/^[是]+|[是]+$/g, '').trim()
    head = head.replace(/(这个梗|那个梗|这梗|那梗|这个|那个)$/, '').trim()
    head = head.replace(/(到底|究竟)$/, '').trim()
    if (无语义词.has(head)) return null
    if (head.length <= 2 && '这那它他她'.includes(head[0])) return null
    if (head.length > 1 && head.length <= 12) return head
    return null
  }
  if (裸词模式.test(t) && !停用词.has(t) && !闲聊短语.has(t)) {
    if (句子成分.test(t)) return null
    return t
  }
  return null
```

</details>

**依据 5 · 源码核查**：[lib/index.js:747-763](https://github.com/thawline/dsh-memewiki/blob/588ec315a3c231e38e59ee00a79316d8eea2b3cb/lib/index.js#L747-L763)

依赖宿主快照并检查最近用户事件。

<details>
<summary>查看原文（17行）</summary>

```text
function 最后用户消息(session) {
  try {
    if (!session || typeof session.snapshotEvents !== 'function') return ''
    const events = session.snapshotEvents() || []
    for (let i = events.length - 1; i >= 0; i--) {
      const e = events[i]
      const kind = e && (e.type || e.kind)
      if (kind !== 'user/message') continue
      const payload = e.payload !== undefined ? e.payload : e.data
      // 跳过宿主/其它插件注入的上下文
      const src = payload && payload.source && payload.source.kind ? String(payload.source.kind) : ''
      if (src && src !== 'user') continue
      const txt = 取文本(payload)
      if (txt) return txt
    }
  } catch (e) { /* ignore */ }
  return ''
```

</details>

**依据 6 · 源码核查**：[lib/index.js:830-847](https://github.com/thawline/dsh-memewiki/blob/588ec315a3c231e38e59ee00a79316d8eea2b3cb/lib/index.js#L830-L847)

主动工具独立登记，未命中时给出明确反馈。

<details>
<summary>查看原文（18行）</summary>

```text
    ctx.tools.register(defineTool({
      name: 'search_meme_wiki',
      description: '查网络梗、缩写、黑话的意思。内置 6792 条词库，本地毫秒级返回。\n'
        + '⚠️ 看到没有十足把握的新词/梗/缩写，先查它，别硬猜、别编。',
      parameters: {
        query: { type: 'string', description: '要查的词（梗名、缩写、黑话）' },
      },
      output: {
        schema: { type: 'string' },
        render: (_args, value) => [{ type: 'text', text: typeof value === 'string' ? value : JSON.stringify(value, null, 2) }],
      },
      async execute(args) {
        const q = String(args?.query || '').trim()
        if (!q) return '要查什么？给我一个词。'
        const row = 查词库(q)
        if (!row) return `词库里没收录「${q}」。别硬解释——说不知道，或者反问一句「这什么梗」。`
        return 接梗规则 + '\n' + 串子文案() + '\n' + 词条文本(row)
      },
```

</details>

**依据 7 · 源码核查**：[lib/index.js:883-906](https://github.com/thawline/dsh-memewiki/blob/588ec315a3c231e38e59ee00a79316d8eea2b3cb/lib/index.js#L883-L906)

自动开关、教梗分支、查询与动态提示接线。

<details>
<summary>查看原文（24行）</summary>

```text
    ctx.effect(() => ctx.systemPrompt.context({
      name: 'memewiki:prefetch',
      order: 950,
      text: (context) => {
        try {
          if (!读配置().自动思考梗) return ''
          const session = context?.agent?.session
          const 文本 = 最后用户消息(session)
          if (!文本) return ''
          // 用户主动讲了一个梗的来历：先接住、再问要不要反馈
          const 教梗 = 提取教梗(文本)
          if (教梗) {
            日志('教梗命中：' + 教梗.slice(0, 40))
            return 教梗提示(教梗)
          }
          const q = 提取查询(文本)
          if (!q) return ''
          const row = 查词库(q)
          if (!row) return ''
          日志(`预查命中：${q}`)
          return 接梗规则 + '\n' + 串子文案() + '\n' + 词条文本(row)
        } catch (e) {
          自检('预查出错：' + (e && e.message))
          return ''
```

</details>

**依据 8 · 作者声明**：[README.md:75-92](https://github.com/thawline/dsh-memewiki/blob/588ec315a3c231e38e59ee00a79316d8eea2b3cb/README.md#L75-L92)

作者说明词库结构、来源和发布数量。

<details>
<summary>查看原文（18行）</summary>

````text
## 词条数据

`data/memes.db` 是 SQLite 数据库，表结构：

```sql
CREATE TABLE memes (
  title   TEXT PRIMARY KEY,  -- 词条名
  slug    TEXT,              -- 拼音/英文别名
  tags    TEXT,              -- 标签，逗号分隔
  usage   TEXT,              -- 怎么用 / 怎么接
  origin  TEXT,              -- 出处
  other   TEXT,              -- 其他分节（演化 / 相关 / 备注等）
  summary TEXT,              -- 释义
  aliases TEXT               -- 别名，逗号分隔
);
```

词库来自 [cnmeme.wiki](https://cnmeme.wiki) 的公开 API（来源、用法、标签、别名与摘要），2026-11-05 同步至 **6792 条**，对应站点当前的公开词条。最初 6668 条来自原版插件随包分发的 `data/memes.db`（2026-10-26 构建）。
````

</details>

#### 缺口

- 未在真实 DSH 观测歧义词、隐晦表述和不同宿主版本的回答
  **影响**：不能得出正确率、对话风格或减少编造的结论
  **进一步探讨**：用合成问法构造精确、同前缀和非梗对照，记录预查、最终引用和误报

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 编辑与同步怎样改变本地词库？

**研究主题**：工程质量与复用、缺陷与关键质疑、依赖、兼容与流程、效果与总成本

#### 完整回答

读取和编辑分连 SQLite，开发者设置面可以修改或新建词条。数据库连接位于随包数据位置，包文件不可写会使编辑不可用而查找仍可能正常。编辑会保留未传入的 slug、别名与扩展小节，改名会先确认不存在同标题。其他字段若缺失一般写空，维护时应保存完整现有记录。词条删除与同步新建是不同操作，不应从一次版本检查推断已更新数据库。

设置面的词库更新启动固定脚本子进程，只要求增加远端未见的词条，以站点标题或 slug 去重；站点不存在的本机条目仅报告保留。脚本拉到详情后先做备份，再在单一 SQLite 事务写入记录和元信息，写失败回滚。不过详情拉取失败会统计后继续，成功处理的子集可以提交并正常退出，因此「完成」和最新构建时间不能证明远端全部词条都已到位。用户要看失败数、实际新增及备份情况。进程互斥仅在当前宿主实例使用，跨实例运行和实际文件系统权限需另验。

#### 证据与依据

**依据 1 · 源码核查**：[lib/index.js:539-554](https://github.com/thawline/dsh-memewiki/blob/588ec315a3c231e38e59ee00a79316d8eea2b3cb/lib/index.js#L539-L554)

独立可写连接失败不妨碍读路径。

<details>
<summary>查看原文（16行）</summary>

```text
// 设置页要能往里加/改词条，需要一条可写连接（懒开、失败不影响只读查询）
let 写库连接 = null
let 写库开过 = false

function 开写库() {
  if (写库开过) return 写库连接
  写库开过 = true
  try {
    if (!existsSync(词库文件) || !DatabaseSync) return null
    写库连接 = new DatabaseSync(词库文件)
  } catch (e) {
    console.warn('[memewiki] 打开可写词库失败：' + (e && e.message))
    写库连接 = null
  }
  return 写库连接
}
```

</details>

**依据 2 · 源码核查**：[lib/index.js:1088-1114](https://github.com/thawline/dsh-memewiki/blob/588ec315a3c231e38e59ee00a79316d8eea2b3cb/lib/index.js#L1088-L1114)

保存前核对标题、改名冲突和字段继承。

<details>
<summary>查看原文（27行）</summary>

```text
          if (route === '/save' && req.method === 'POST') {
            const conn = 开写库()
            if (!conn) return 发JSON(res, 500, { ok: false, error: '词库不可写' })
            const b = await 读请求体(req)
            const title = String(b.title || '').trim()
            if (!title) return 发JSON(res, 400, { ok: false, error: '标题不能空' })
            if (title.length > 60) return 发JSON(res, 400, { ok: false, error: '标题太长了（≤60 字）' })
            const 原标题 = String(b.原标题 || b.oldTitle || '').trim()
            const 改名 = 原标题 !== '' && 原标题 !== title
            const 旧行 = conn.prepare('SELECT * FROM memes WHERE title = ?').get(改名 ? 原标题 : title)
            if (改名 && !旧行) return 发JSON(res, 404, { ok: false, error: '原词条不存在，改不了标题' })
            if (改名 && conn.prepare('SELECT title FROM memes WHERE title = ?').get(title)) {
              return 发JSON(res, 409, { ok: false, error: `已经有「${title}」这个词条了，换个名字` })
            }
            // 设置页没传的字段沿用库里的（INSERT OR REPLACE / UPDATE 都会整行重建，别把 slug、other 冲掉）
            const aliases = b.aliases !== undefined
              ? String(b.aliases || '')
              : String((旧行 && 旧行.aliases) || '')
            let slug
            if (b.slug !== undefined) slug = String(b.slug || '')
            else {
              const 旧slug = 旧行 && 旧行.slug ? String(旧行.slug) : ''
              slug = 旧slug === '' || 旧slug === 原标题 ? title : 旧slug
            }
            const other = b.other !== undefined
              ? String(b.other || '')
              : String((旧行 && 旧行.other) || '')
```

</details>

**依据 3 · 源码核查**：[lib/index.js:1115-1143](https://github.com/thawline/dsh-memewiki/blob/588ec315a3c231e38e59ee00a79316d8eea2b3cb/lib/index.js#L1115-L1143)

改名和整行新建写入字段的差别。

<details>
<summary>查看原文（29行）</summary>

```text
            if (改名) {
              conn.prepare(
                'UPDATE memes SET title = ?, slug = ?, tags = ?, usage = ?, origin = ?, other = ?, summary = ?, aliases = ? WHERE title = ?',
              ).run(
                title,
                slug,
                String(b.tags || ''),
                String(b.usage || ''),
                String(b.origin || ''),
                other,
                String(b.summary || ''),
                aliases,
                原标题,
              )
            } else {
              conn.prepare(
                'INSERT OR REPLACE INTO memes (title, slug, tags, usage, origin, other, summary, aliases) VALUES (?, ?, ?, ?, ?, ?, ?, ?)',
              ).run(
                title,
                slug,
                String(b.tags || ''),
                String(b.usage || ''),
                String(b.origin || ''),
                other,
                String(b.summary || ''),
                aliases,
              )
            }
            return 发JSON(res, 200, { ok: true, title, 原标题: 改名 ? 原标题 : undefined })
```

</details>

**依据 4 · 源码核查**：[lib/index.js:143-161](https://github.com/thawline/dsh-memewiki/blob/588ec315a3c231e38e59ee00a79316d8eea2b3cb/lib/index.js#L143-L161)

设置页触发固定同步脚本并限制同时启动。

<details>
<summary>查看原文（19行）</summary>

```text
function 启动同步() {
  if (同步子进程 || 同步状态.状态 === 'running') return { ok: false, error: '已经在同步了，等它跑完' }
  const 脚本 = join(插件根, 'scripts', 'sync-cnmeme.mjs')
  if (!existsSync(脚本)) return { ok: false, error: '找不到同步脚本：' + 脚本 }
  const 解释器 = 找独立Node()
  const 环境 = { ...process.env }
  if (!解释器) 环境.ELECTRON_RUN_AS_NODE = '1'

  同步状态.状态 = 'running'
  同步状态.开始于 = 现在文本()
  同步状态.结束于 = ''
  同步状态.输出 = []
  同步状态.新增 = 0
  同步状态.更新 = 0
  同步状态.总数 = 0
  同步状态.错误 = ''

  try {
    同步子进程 = spawn(解释器 || process.execPath, [脚本, '--no-existing'], {
```

</details>

**依据 5 · 源码核查**：[lib/index.js:174-193](https://github.com/thawline/dsh-memewiki/blob/588ec315a3c231e38e59ee00a79316d8eea2b3cb/lib/index.js#L174-L193)

子进程状态、退出码及看门狗。

<details>
<summary>查看原文（20行）</summary>

```text
  const 收 = (块) => {
    for (const 行 of String(块).split(/\r?\n/)) {
      推同步输出(行)
      读同步输出(行)
    }
  }
  同步子进程.stdout.on('data', 收)
  同步子进程.stderr.on('data', 收)
  同步子进程.on('error', (e) => {
    推同步输出('进程错误：' + ((e && e.message) || e))
    结束同步(-1, '同步进程出错：' + ((e && e.message) || e))
  })
  同步子进程.on('close', (码) => { 结束同步(码, 码 === 0 ? '' : `同步进程退出码 ${码}`) })
  同步看门狗 = setTimeout(() => {
    if (同步子进程) {
      推同步输出('超过 15 分钟还没跑完，掐掉。')
      try { 同步子进程.kill() } catch (e) { /* ignore */ }
      结束同步(-2, '同步超时（15 分钟）')
    }
  }, 15 * 60 * 1000)
```

</details>

**依据 6 · 源码核查**：[scripts/sync-cnmeme.mjs:185-204](https://github.com/thawline/dsh-memewiki/blob/588ec315a3c231e38e59ee00a79316d8eea2b3cb/scripts/sync-cnmeme.mjs#L185-L204)

按标题和 slug 区分新增，远端消失只报告。

<details>
<summary>查看原文（20行）</summary>

```text
const 站点 = await 扫列表()
console.log(`站点公开词条 ${站点.length} 条`)

const 站点slug = new Set(站点.map((x) => x.slug))
const 新增 = []
const 待更新 = []
for (const it of 站点) {
  const 已有 = 本地标题.has(it.title) || 本地slug.has(it.slug)
  if (!已有) {
    新增.push(it)
  } else if (!只加新条 && 截止 && it.updated_at && Date.parse(it.updated_at) > 截止) {
    待更新.push(it)
  }
}

// 本地有、站点没有的（下架/改名），只报告不动
const 下架 = 本地.filter((r) => !站点slug.has(r.slug)).map((r) => r.title)

console.log(`新增 ${新增.length} 条，需更新 ${待更新.length} 条${下架.length ? `，站点已无 ${下架.length} 条（保留）` : ''}`)
if (!新增.length && !待更新.length) {
```

</details>

**依据 7 · 源码核查**：[scripts/sync-cnmeme.mjs:211-225](https://github.com/thawline/dsh-memewiki/blob/588ec315a3c231e38e59ee00a79316d8eea2b3cb/scripts/sync-cnmeme.mjs#L211-L225)

详情失败计数而继续。

<details>
<summary>查看原文（15行）</summary>

```text
const 详情 = []
let 失败 = 0
for (let i = 0; i < 目标.length; i++) {
  const it = 目标[i]
  try {
    // 详情接口有两种形状：老的扁平词条，新的 { schema_version, item }——统一取 item
    const 体 = await 取JSON('/' + encodeURIComponent(it.slug))
    详情.push(体 && 体.item && typeof 体.item === 'object' ? 体.item : 体)
  } catch (e) {
    失败++
    console.log(`  失败：${it.title}（${e.message}）`)
  }
  if ((i + 1) % 10 === 0) console.log(`  详情 ${i + 1}/${目标.length}`)
  await 等待(250)
}
```

</details>

**依据 8 · 源码核查**：[scripts/sync-cnmeme.mjs:237-259](https://github.com/thawline/dsh-memewiki/blob/588ec315a3c231e38e59ee00a79316d8eea2b3cb/scripts/sync-cnmeme.mjs#L237-L259)

写库前复制备份，随后开启事务。

<details>
<summary>查看原文（23行）</summary>

```text
// 写库前备份
const 时间戳 = new Date(Date.now() - new Date().getTimezoneOffset() * 60000)
  .toISOString().replace(/[-:T]/g, '').slice(0, 14)
const 备份 = join(根目录, 'data', `memes.db.bak-${时间戳}`)
copyFileSync(词库文件, 备份)

let 插入数 = 0
let 更新数 = 0
const 更新过的 = []

db.exec('BEGIN')
try {
  for (const item of 详情) {
    const 行 = 转行(item)
    if (!行.title) {
      console.log('跳过没有标题的详情：' + JSON.stringify(item).slice(0, 160))
      continue
    }
    const 旧 = db.prepare('SELECT * FROM memes WHERE title = ?').get(行.title)
    if (!旧) {
      db.prepare(
        'INSERT OR REPLACE INTO memes (title, slug, tags, usage, origin, other, summary, aliases) VALUES (?,?,?,?,?,?,?,?)',
      ).run(行.title, 行.slug, 行.tags, 行.usage, 行.origin, 行.other, 行.summary, 行.aliases)
```

</details>

**依据 9 · 源码核查**：[scripts/sync-cnmeme.mjs:282-298](https://github.com/thawline/dsh-memewiki/blob/588ec315a3c231e38e59ee00a79316d8eea2b3cb/scripts/sync-cnmeme.mjs#L282-L298)

提交统计和元数据，写异常走回滚。

<details>
<summary>查看原文（17行）</summary>

```text
  const 总数 = db.prepare('SELECT COUNT(*) AS n FROM memes').get().n
  const 时间 = new Date(Date.now() - new Date().getTimezoneOffset() * 60000)
    .toISOString().replace('T', ' ').slice(0, 19)
  db.prepare("INSERT OR REPLACE INTO meta (key, value) VALUES ('built_at', ?)").run(时间)
  db.prepare("INSERT OR REPLACE INTO meta (key, value) VALUES ('count', ?)").run(String(总数))
  db.prepare("INSERT OR REPLACE INTO meta (key, value) VALUES ('source', ?)").run('cnmeme.wiki /api/v1/public/memes')
  db.exec('COMMIT')
  console.log(`\n完成：${本地数} → ${总数} 条（新增 ${插入数}，更新 ${更新数}${失败 ? `，失败 ${失败}` : ''}）`)
  if (更新过的.length) console.log('更新：' + 更新过的.join('、'))
  console.log('备份：' + 备份)
  console.log(`耗时 ${((Date.now() - 开始时间) / 1000).toFixed(0)} 秒`)
} catch (e) {
  db.exec('ROLLBACK')
  console.error('写库失败，已回滚：' + (e && e.message))
  process.exitCode = 1
} finally {
  db.close()
```

</details>

#### 缺口

- 未运行真实同步或故障恢复
  **影响**：不能确认安装布局下可写、部分失败后的重试一致以及跨实例写入行为
  **进一步探讨**：在断网单用户副本用模拟数据验证保留本地编辑、部分结果及备份恢复

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 反馈和设置会把哪些内容带出宿主？

**研究主题**：功能与机制、缺陷与关键质疑、依赖、兼容与流程

#### 完整回答

主动联网功能区分版本检查、下载公开词库和外部反馈。领取反馈凭证会发送本机配置的联系方式、显示昵称和插件实例信息，返回的数据保存在本机反馈文件。反馈提交前需要精确匹配本地标题与远端词条身份。短建议会与远端正文合成，再作为审核请求发送；从设置页上传的现成正文也可走同一提交。站点接受只代表产生请求，审核结果仍独立。外部服务可用性、隐私用途和审核约束仅看客户端或作者说明不能证实。

工具和系统提示明确写有用户同意要求，所见工具执行和提交函数只是按输入与已领凭据发往外部站点，未见绑定当前同意事件的执行层检查。设置页把本地编辑、同步与反馈挂同一宿主前缀处理器，源码未显示由插件独立验证登录或来源。依赖真实宿主是否自动适用认证与浏览器边界，不能以同源客户端请求作为授权证明。仅在可丢弃、无真实外发凭据的单用户配置观察离线查词；确认明确人机授权和宿主访问政策前，不把外部反馈作为日常能力。

#### 证据与依据

**依据 1 · 源码核查**：[lib/index.js:248-264](https://github.com/thawline/dsh-memewiki/blob/588ec315a3c231e38e59ee00a79316d8eea2b3cb/lib/index.js#L248-L264)

凭据与提交状态保存在反馈文件。

<details>
<summary>查看原文（17行）</summary>

```text
const 反馈根 = 'https://cnmeme.wiki/api/v1/integrations'
const 反馈文件 = join(配置目录, 'memewiki-feedback.json')

function 读反馈() {
  try {
    if (existsSync(反馈文件)) {
      const 原文 = JSON.parse(readFileSync(反馈文件, 'utf8'))
      if (原文 && typeof 原文 === 'object' && !Array.isArray(原文)) return 原文
    }
  } catch (e) { 自检('读反馈文件失败：' + (e && e.message)) }
  return { 凭证: null, 提交记录: [], 实例id: '' }
}

function 写反馈(数据) {
  try {
    writeFileSync(反馈文件, JSON.stringify(数据, null, 2), 'utf8')
  } catch (e) { 自检('写反馈文件失败：' + (e && e.message)) }
```

</details>

**依据 2 · 源码核查**：[lib/index.js:293-325](https://github.com/thawline/dsh-memewiki/blob/588ec315a3c231e38e59ee00a79316d8eea2b3cb/lib/index.js#L293-L325)

领取凭证时向外部发送联系及实例数据。

<details>
<summary>查看原文（33行）</summary>

```text
async function 领反馈凭证() {
  const 配置 = 读配置()
  const 联系方式 = String(配置.联系方式 || '').trim()
  if (!联系方式) return { ok: false, error: '先在设置页填一个联系方式（只用于领凭证，不公开）' }

  const 反馈 = 读反馈()
  if (!反馈.实例id) 反馈.实例id = 'dsh-' + Math.random().toString(36).slice(2, 10)

  const r = await 反馈请求('/clients', {
    method: 'POST',
    headers: { 'content-type': 'application/json' },
    body: JSON.stringify({
      platform: 'dsh',
      client_id: 反馈.实例id,
      name: String(配置.提交昵称 || '大肥鱼').trim().slice(0, 100) || '大肥鱼',
      contact: 联系方式.slice(0, 200),
      plugin_name: 'dsh-memewiki',
      plugin_version: 当前版本,
      homepage: 仓库地址,
    }),
  })

  if (r.状态 !== 201 || !r.数据 || !r.数据.token) {
    return { ok: false, error: '领凭证失败：' + 反馈错误说明(r) }
  }

  反馈.凭证 = {
    token: r.数据.token,
    client_id: r.数据.client_id,
    expires_at: r.数据.expires_at,
    领证于: 现在文本(),
  }
  写反馈(反馈)
```

</details>

**依据 3 · 源码核查**：[lib/index.js:418-446](https://github.com/thawline/dsh-memewiki/blob/588ec315a3c231e38e59ee00a79316d8eea2b3cb/lib/index.js#L418-L446)

提交需要现存凭据、精确词条与有效正文。

<details>
<summary>查看原文（29行）</summary>

```text
async function 提交反馈(参数) {
  const 反馈 = 读反馈()
  const 凭证 = 反馈.凭证
  if (!凭证 || !凭证.token) return { ok: false, error: '还没领凭证：先去设置页点「连接梗维基」' }

  const 标题 = String(参数?.title || '').trim()
  const 理由 = String(参数?.reason || '').trim()
  const 追加 = String(参数?.addition || '').trim()
  const 整篇 = String(参数?.content_md || '').trim()
  if (!标题) return { ok: false, error: '缺梗名（title）' }
  if (!理由) return { ok: false, error: '缺理由（reason）' }
  if (!追加 && !整篇) return { ok: false, error: '缺要加的内容（addition）' }

  // 只认精确标题：模糊匹配可能落到别的词条上，改错东西比不提交更糟
  const conn = 开词库()
  if (!conn) return { ok: false, error: '词库打不开' }
  const 行 = conn.prepare('SELECT * FROM memes WHERE title = ?').get(标题)
  if (!行) return { ok: false, error: `词库里没有「${标题}」（标题要跟词库完全一致）` }
  const slug = String(行.slug || '').trim()
  if (!slug) return { ok: false, error: '这条词条没有 slug，提交不了（可能不是从梗维基同步来的）' }

  // 正文：给了整篇就直接用；否则拉原文、只把 addition 追加到指定小节
  let 新正文 = 整篇
  if (!新正文) {
    const 详情 = await 拉词条详情(slug)
    if (!详情 || !详情.content_html) return { ok: false, error: '拉不到梗维基上的原文，没法在原文上追加' }
    const 原正文 = html转Markdown(详情.content_html)
    const 小节名 = String(参数?.section || '用法').trim() || '用法'
    新正文 = 追加小节(原正文, 小节名, 追加)
```

</details>

**依据 4 · 源码核查**：[lib/index.js:449-478](https://github.com/thawline/dsh-memewiki/blob/588ec315a3c231e38e59ee00a79316d8eea2b3cb/lib/index.js#L449-L478)

对外提交包含待审核文本，不以本地写入成功代替请求状态。

<details>
<summary>查看原文（30行）</summary>

```text
  const changes = { content_md: 新正文.slice(0, 20000) }
  if (Array.isArray(参数.aliases) && 参数.aliases.length) {
    changes.aliases = 参数.aliases.slice(0, 30).map((x) => String(x))
  }
  if (Array.isArray(参数.keywords) && 参数.keywords.length) {
    changes.keywords = 参数.keywords.slice(0, 30).map((x) => String(x))
  }

  const r = await 反馈请求('/entry-requests', {
    method: 'POST',
    headers: {
      'content-type': 'application/json',
      authorization: 'Bearer ' + 凭证.token,
      'idempotency-key': 'dsh-' + Date.now().toString(36) + '-' + Math.random().toString(36).slice(2, 8),
    },
    body: JSON.stringify({
      kind: 'edit',
      entry_slug: slug,
      changes,
      reason: 理由.slice(0, 2000),
    }),
  })

  if (r.状态 !== 202 || !r.数据) {
    if (r.状态 === 401) {
      反馈.凭证 = null
      写反馈(反馈)
      return { ok: false, error: '凭证失效了（或过期），去设置页点「连接梗维基」重新领一个' }
    }
    return { ok: false, error: '提交失败：' + 反馈错误说明(r) }
```

</details>

**依据 5 · 源码核查**：[lib/index.js:854-874](https://github.com/thawline/dsh-memewiki/blob/588ec315a3c231e38e59ee00a79316d8eea2b3cb/lib/index.js#L854-L874)

同意写在工具描述，执行参数直接进入提交生产路径。

<details>
<summary>查看原文（21行）</summary>

```text
  // 工具：把用户对梗的纠正反馈给梗维基（用户亲口同意后才调）
  try {
    ctx.tools.register(defineTool({
      name: 'feedback_meme_wiki',
      description: '把用户对某条梗的纠正反馈给梗维基（cnmeme.wiki），站内有 AI 和真人审核。\n'
        + '⚠️ 只在用户明确同意后调用，别自己偷偷发。只给要补的那一小段话（addition），插件自己去拉原文、拼好整篇再提交——不用贴全文。',
      parameters: {
        title: { type: 'string', description: '梗名（词库里的标题）' },
        addition: { type: 'string', description: '要补进词条的那段话（Markdown，一段就行，会加在指定小节末尾）' },
        reason: { type: 'string', description: '为什么补，1–2000 字' },
        section: { type: 'string', description: '加到哪个小节，默认「用法」；常见还有「来源」「演化」' },
      },
      output: {
        schema: { type: 'string' },
        render: (_args, value) => [{ type: 'text', text: typeof value === 'string' ? value : JSON.stringify(value, null, 2) }],
      },
      async execute(args) {
        const r = await 提交反馈(args || {})
        if (!r.ok) return '没提交上：' + r.error
        return `提交好了，梗维基已收下（请求号 ${r.请求id}）。这段会加到「${String(args?.section || '用法').trim() || '用法'}」小节末尾，正文其它地方不动。站内先过 AI 审核，拿不准的转人工，结果不一定马上出来。`
      },
```

</details>

**依据 6 · 源码核查**：[lib/index.js:915-925](https://github.com/thawline/dsh-memewiki/blob/588ec315a3c231e38e59ee00a79316d8eea2b3cb/lib/index.js#L915-L925)

由 WebServer 登记统一前缀，处理器直接进入路由分派。

<details>
<summary>查看原文（11行）</summary>

```text
  // ---- 设置页的同源 API（/api/memewiki/*）-------------------------------
  try {
    ctx.webServer.register({
      kind: 'prefix',
      path: '/api/memewiki',
      handler: async (req, res) => {
        const route = (req.url ?? '').split('?')[0].slice('/api/memewiki'.length) || '/'
        try {
          const u = new URL(req.url ?? '/', 'http://localhost')

          if (route === '/state' && req.method === 'GET') {
```

</details>

**依据 7 · 源码核查**：[lib/client.js:43-51](https://github.com/thawline/dsh-memewiki/blob/588ec315a3c231e38e59ee00a79316d8eea2b3cb/lib/client.js#L43-L51)

客户端使用同源请求，本段无法证明宿主如何认证。

```text
    function apiGet(path) {
      return fetch(API + path, { cache: 'no-store' }).then(readJson)
    }
    function apiPost(path, body) {
      return fetch(API + path, {
        method: 'POST',
        headers: { 'content-type': 'application/json' },
        body: JSON.stringify(body || {}),
      }).then(readJson)
```

#### 缺口

- 未核真实宿主的统一授权、用户同意回执或外部审核生命周期
  **影响**：不能确认谁能修改本机库和触发外部反馈，也不能证明反馈在站点最终发布
  **进一步探讨**：由维护者在隔离测试配置核实宿主权限和明确授权的可审计边界；线上站点保持无写入

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 怎样判断检索有价值，何时暂缓采用？

**研究主题**：效果与总成本、新假设与验证、采用判断

#### 完整回答

反复需要翻查中文网络梗的个人用户，在隔离环境可先观察本地工具，用已知词、歧义前缀、未收录词与普通闲聊对照，检查是否给回正确条目、清楚承认未查到以及是否错误改写答复口吻。使用本地测试素材，无需连接外部反馈。若解释来自相似但非所问词条，或本地变更不能被用户核对，就回到直接读原始出处和关闭自动预查。持续维护代价是词库出处与新词核对，外部反馈另涉及联系信息、用户授权和审核等待。

可检验的设计是向用户标注匹配类型、词条标题和外部提交预览。与现有只回单一命中的方案对照，记录用户能否及时纠正误匹配和识别出提交了哪些正文。若加入证据及确认也不能降低错误或会话中断更多，设计不成立。固定词库不是语言事实的真相源，也不能根据条数推算实际有效覆盖。

#### 证据与依据

**依据 1 · 源码核查**：[lib/index.js:563-595](https://github.com/thawline/dsh-memewiki/blob/588ec315a3c231e38e59ee00a79316d8eea2b3cb/lib/index.js#L563-L595)

目前工具返回单一结果，支持以同前缀误命中做对照。

<details>
<summary>查看原文（33行）</summary>

```text
    // 1) 完全一样
    const exact = conn.prepare('SELECT * FROM memes WHERE title = ?').get(q)
    if (exact) return exact
    // 1.5) 别名（缩写/俗称：「kskbl」→「康神开播了」）。别名逗号分隔，整项精确比对。
    const 别名 = conn.prepare(
      "SELECT * FROM memes WHERE aliases IS NOT NULL AND instr(',' || lower(aliases) || ',', ',' || lower(?) || ',') > 0 LIMIT 1",
    ).get(q)
    if (别名) return 别名
    // 2) 标题以查询词开头（「48」→「48上单」、「tes」→「TES48」）。
    //    前缀比"包含"更精确，不会像两字中文那样乱中；取最短的那条，最接近。
    const 前缀 = conn.prepare(
      "SELECT * FROM memes WHERE lower(title) LIKE lower(?) || '%' ORDER BY length(title) ASC LIMIT 1",
    ).get(q)
    if (前缀) return 前缀
    // 3) 查询词里包含标题（问「去码头整点薯条是什么梗」）——取最长标题，最具体
    const 反查 = conn.prepare(
      'SELECT * FROM memes WHERE length(title) >= 2 AND instr(?, title) > 0 ORDER BY length(title) DESC LIMIT 1',
    ).get(q)
    if (反查) return 反查
    // 4) 标题里包含查询词（短着问「码头整」）。
    //    中文至少 3 个字才做，否则「码头」「典」这种随手两字会乱中；
    //    纯数字/字母（「48」「233」）两字也放宽——它们够specific，不放开就查不到「48上单」。
    const 短词放宽 = q.length >= 2 && /^[0-9a-z]+$/i.test(q)
    if (q.length >= 3 || 短词放宽) {
      const 正查 = conn.prepare(
        'SELECT * FROM memes WHERE instr(title, ?) > 0 ORDER BY length(title) ASC LIMIT 1',
      ).get(q)
      if (正查) return 正查
    }
    return null
  } catch (e) {
    console.warn('[memewiki] 查词库失败：' + (e && e.message))
    return null
```

</details>

**依据 2 · 源码核查**：[lib/index.js:637-647](https://github.com/thawline/dsh-memewiki/blob/588ec315a3c231e38e59ee00a79316d8eea2b3cb/lib/index.js#L637-L647)

随提示返回字段，没有匹配类型解释。

<details>
<summary>查看原文（11行）</summary>

```text
function 词条文本(row) {
  if (!row) return ''
  const 标题 = String(row.title || '')
  const 用法 = 截断(row.usage, 700)
  const 解释 = 截断(row.summary || row.origin || '', 500)
  const 标签 = 截断(row.tags, 120)
  const lines = [`[梗百科]「${标题}」`]
  if (标签) lines.push(`标签：${标签}`)
  if (用法) lines.push(`怎么用 / 怎么接：\n${用法}`)
  if (解释) lines.push(`出处与含义：\n${解释}`)
  return lines.join('\n')
```

</details>

**依据 3 · 源码核查**：[lib/index.js:883-904](https://github.com/thawline/dsh-memewiki/blob/588ec315a3c231e38e59ee00a79316d8eea2b3cb/lib/index.js#L883-L904)

自动方式可关闭且会影响答复行为。

<details>
<summary>查看原文（22行）</summary>

```text
    ctx.effect(() => ctx.systemPrompt.context({
      name: 'memewiki:prefetch',
      order: 950,
      text: (context) => {
        try {
          if (!读配置().自动思考梗) return ''
          const session = context?.agent?.session
          const 文本 = 最后用户消息(session)
          if (!文本) return ''
          // 用户主动讲了一个梗的来历：先接住、再问要不要反馈
          const 教梗 = 提取教梗(文本)
          if (教梗) {
            日志('教梗命中：' + 教梗.slice(0, 40))
            return 教梗提示(教梗)
          }
          const q = 提取查询(文本)
          if (!q) return ''
          const row = 查词库(q)
          if (!row) return ''
          日志(`预查命中：${q}`)
          return 接梗规则 + '\n' + 串子文案() + '\n' + 词条文本(row)
        } catch (e) {
```

</details>

**依据 4 · 作者声明**：[README.md:129-145](https://github.com/thawline/dsh-memewiki/blob/588ec315a3c231e38e59ee00a79316d8eea2b3cb/README.md#L129-L145)

作者明确预查不联网、词库与规则的范围。

<details>
<summary>查看原文（17行）</summary>

```text
### 关于联网

**预查注入永远不联网。** 原版在本地查不到时会去 cnmeme.wiki 搜；这里没有做，原因：

1. **隐私**：联网意味着把用户的聊天片段发到第三方，梗查询往往带着上下文；
2. **稳定**：外部 API 挂了就多一次失败路径，还要处理超时、缓存、节流；
3. **够用**：6792 条覆盖了绝大多数常见梗，查不到时模型说「不知道」比编一个更安全。

需要联网版的话，可以在设置页把「自动思考梗」关掉，改用 `search_meme_wiki` 工具自行决定何时查（工具同样只查本地库）。

另外有两个**显式**的联网动作：设置页的「更新词库」和「提交新词条」。这两个只在你点了之后才连一次 cnmeme.wiki，平时不跑。

## 已知限制

- 只有**本地词库**，生僻梗、新梗查不到（例如「蚌埠住了」当前词库就没有）。
- 预查判断靠句式与停用词表，不是分类模型；宁可漏查，不硬塞。
- 没有图片卡片、没有命令系统（DSH 的设置页替代了 `/黑话`）。
```

</details>

#### 缺口

- 没有人工标注的语境样本、准确率或用户时长实测
  **影响**：无法判定确切语境下会少问多少次或减少多少幻觉
  **进一步探讨**：比较宿主原回答、手工查来源和本地检索的命中出处、错误及人工步骤

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)
