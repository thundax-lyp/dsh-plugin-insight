# Meow Memory

[返回分类](../../views/categories/RESEARCH-KNOWLEDGE.md) · [返回首页](../../../README.md)

源码版本：[db18b7c](https://github.com/Phant0Meow/dsh-meow-memory/tree/db18b7cbfcf5c11fd6c01bf2fb8d2880e0d5416a)

<!-- BEGIN META -->
[![GitHub ★ 418](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=418&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/Phant0Meow/dsh-meow-memory) [![npm 30d 30,881](https://img.shields.io/static/v1?label=npm+30d&message=30%2C881&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/meow-memory) [![最新发布 2026-11-24](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-24&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/meow-memory)
<!-- END META -->

> **功能**：为 DeepSeek Harness 提供按工作区保存的分层记忆、会话上下文注入和后台整理。

> **亮点**：将工作区记忆接进请求与压缩恢复，0.33.4 将有关键词条目的准入从 token 重叠计数改成按命中词项，并增加写入时高频提醒。[Q01](#research-q01) [Q02](#research-q02)

> **主要限制**：按词面准入可能误伤只有一个双字可信术语的请求。持续上下文失败会计次并封存，选模恢复依赖实际宿主事件和内存状态，须分别核对。[Q01](#research-q01) [Q03](#research-q03)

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
  - [Q01 · 新关键词路径如何减少误召，还有哪些相关内容会漏？](#detail-section-11)
  - [Q02 · 写入高频词提示会怎样改变实际写入和排查成本？](#detail-section-12)
  - [Q03 · 压缩后的记忆恢复与整理后的选模，依赖哪些宿主能力和状态？](#detail-section-13)
  - [Q04 · 什么条件下适合试用，如何验证相关性收益而非只观察命中数？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：适合反复在新会话续接工程、希望核对已记录上下文与历史处理经验的 DSH 用户。

对照工作区可直接阅读的人工交接笔记与手工粘贴，保留能核对原文与修改来源的能力。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 分层记忆注入 | 在模型请求前补回可信项目资料 | 受信任、开关、项目和关键词范围限制 |
| 写入和搜索工具 | 管理 SQLite 记忆与回查历史 | 高频提示不会拒绝写入 |
| 整理与恢复 | 整理历史并提供回执 | 依赖可用模型和宿主接口，回执不保证内容正确 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| DSH 工具和事件接口、Node 及可用 SQLite | 核心 | 记忆状态与提示事件 | 回人工笔记 |
| 信任且可写的工作区 | 按读写操作需要 | 允许访问项目记忆库 | 禁用或未授信时暂停 |
| 宿主选模能力与可用模型 | 可选整理 | 切换整理模型 | 不试用代理选模 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 1 | 用户在隔离目录放入可复核样本 | 记忆和备份均可核对 |
| 2 | 用户经过一轮普通续接和压缩 | 记录实际注入事实和遗漏 |
| 3 | 用户单独观察一次整理及下轮请求 | 模型和备份证据齐全再持续使用 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次 | SQLite 和配置文件存储 | 建立可信范围与试验笔记 | 未核宿主安装时长 |
| 持续 | 请求上下文及可选整理模型 | 审核事实和关键词、维护备份 | token 与延迟均未测 |
| 恢复 | 数据副本和可能的重试 | 区分封存与有效内容，读回路由 | 重启实测缺失 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 续接 | 首轮、命中与压缩恢复有独立入口 | 准确率与净节时 |
| 写入反馈 | 在适用阈值内返回高频词提醒 | 工作量或误写降低 |
| 整理 | 具备选模与状态回执 | 实际路由恢复及内容质量 |

> **思考**：按词面准入可能误伤只有一个双字可信术语的请求。持续上下文失败会计次并封存，选模恢复依赖实际宿主事件和内存状态，须分别核对。[Q01](#research-q01) [Q03](#research-q03)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：将工作区记忆接进请求与压缩恢复，0.33.4 将有关键词条目的准入从 token 重叠计数改成按命中词项，并增加写入时高频提醒。[Q01](#research-q01) [Q02](#research-q02)

按新旧数据分门槛，缺关键词时自动抽取且短 ID 多命中停止读写。选模恢复在轮尾及持续失败路径加前置尝试，保留下步退路，fiber 解卷与 dispose 都可注销注册项。[Q01](#research-q01) [Q02](#research-q02) [Q03](#research-q03)

<a id="detail-section-5"></a>

### 1.4 主要限制

按词面准入可能误伤只有一个双字可信术语的请求。持续上下文失败会计次并封存，选模恢复依赖实际宿主事件和内存状态，须分别核对。[Q01](#research-q01) [Q03](#research-q03)

<a id="detail-section-6"></a>

### 1.5 使用建议

先在非敏感项目核对命中和短 ID 回执，再对照整理收尾、暂时断网及持续上下文失败，核请求路由与数据库。错路由或备份无法回读应停用整理和模型代选。[Q04](#research-q04)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定源码支持关键词准入、读写门控、压缩恢复与两代模型路径；无独立效果或宿主运行证据。

- 已检查：作者 README、包清单、源码路径 package.json、cordis.patch.yml、build.mjs、src/index.ts、src/inject.ts、src/bm25.ts、src/tools.ts、src/db.ts、src/dream.ts、src/client.ts 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：源码核查包含构建映射、查询、写入、注入与恢复。没有实机耗时、用量、数据质量或回切观测。
- 下一步：以短词碰撞、故意漏召、短 ID 歧义、整理轮收尾和上下文拒绝、用户覆盖选模、热停用再加载组成对照，保存实际请求和数据库结果。[Q04](#research-q04)

**分析版本**

- **仓库**：[Phant0Meow/dsh-meow-memory](https://github.com/Phant0Meow/dsh-meow-memory)
- **版本号**：0.33.4（[固定提交 db18b7c](https://github.com/Phant0Meow/dsh-meow-memory/tree/db18b7cbfcf5c11fd6c01bf2fb8d2880e0d5416a)）
- **版本日期**：2026-11-29（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

把放行的关键词来源与整理前后的实际模型分别公开给用户，可能减少把某条提示或界面状态当成真实依据的错误。[Q04](#research-q04)

以短词碰撞、故意漏召、短 ID 歧义、整理轮收尾和上下文拒绝、用户覆盖选模、热停用再加载组成对照，保存实际请求和数据库结果。[Q04](#research-q04)

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .cjs | source | 1 | 42 | 39 | 3 | — |
| .mjs | source | 14 | 4052 | 3285 | 544 | — |
| .md | source | 47 | 3941 | — | — | 69139 |
| .ts | source | 34 | 13491 | 9528 | 3358 | — |
| .mjs | test | 18 | 4191 | 3605 | 421 | — |

</details>

**活跃度**

[![Issue 未关闭 20](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=20&color=737b86&logo=github)](https://github.com/Phant0Meow/dsh-meow-memory/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 32](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=32&color=737b86&logo=github)](https://github.com/Phant0Meow/dsh-meow-memory/issues?q=is%3Aissue+created%3A2026-11-03T03%3A14%3A37.728Z..2026-12-03T03%3A14%3A37.728Z) [![近30天关闭 29](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=29&color=737b86&logo=github)](https://github.com/Phant0Meow/dsh-meow-memory/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-03T03%3A14%3A37.728Z..2026-12-03T03%3A14%3A37.728Z)



统计日期：2026-12-03。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：工作区注入怎样识别相关记忆，新关键词门槛如何影响采用，整理后的模型和数据恢复怎样核对？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 新关键词路径如何减少误召，还有哪些相关内容会漏？

**研究主题**：场景与需求、功能与机制、贡献与相对优势、缺陷与关键质疑

#### 完整回答

反复从短消息续接同一工程的人，可以让可信工作区的活动记忆先按项目关联，再进入模型请求，少手工贴交接笔记。首轮优先拿长期记忆快照，压缩恢复优先重注入，普通后续轮才按最新真实用户消息跑关键词链。因此一段内容是否出现必须同时看工作区权限、当前项目锚点和当次请求分支。普通命中限定活动的事实、经验、规则和话题，限定全局或覆盖当前项目，排除本会话自产和已注入条目，截取输入前 500 个字符。命中成功后把原始正文作为独立快照插到本轮用户消息之前。

这次修改将有关键词条目从数重叠 token 改成数匹配的关键词项。一个三字中文关键词即使产生两个相邻双字 token，也只增加一次；任意长度至少 3 的匹配 token 可放行标识符；无关键词旧条目仍对正文前 100 字用重叠 token 判定。配置中的停用词会展开成相符的 token。新版可减少单一普通词的片段碰撞，但两个不同关键词如果恰好共享片段仍可能过门，而只凭一个明确双字术语触发的有效关联会被拦；语义同义改写也可能不经过词面门槛。人工项目笔记用户拥有显式选择和原文校对，代价是每次续接多做一步。

#### 证据与依据

**依据 1 · 源码核查**：[src/inject.ts:564-600](https://github.com/Phant0Meow/dsh-meow-memory/blob/db18b7cbfcf5c11fd6c01bf2fb8d2880e0d5416a/src/inject.ts#L564-L600)

进入候选范围、旧条目正文回退与原文返回。

<details>
<summary>查看原文（37行）</summary>

```text
function hitQuery(
  db: MemoryDb,
  workspace: string,
  sessionId: string,
  userText: string,
  o: InjectOptions,
  dir: string,
): Array<{ id: string; level: string; content: string; updated_at: number | null }> {
  const seenState = readSeenFile(workspace, sessionId, dir)
  const currentProject = seenState.currentProject
  const hitRows = [
    ...db.list('fact', { status: 'active' }),
    ...db.list('lesson', { status: 'active' }),
    ...db.list('rules', { status: 'active' }),
    ...db.list('topic', { status: 'active' }),
  ].filter((r) =>
    (isGlobalScope(r.project) || (currentProject !== null && projectCovers(r.project, currentProject)))
    && r.source_session !== sessionId // 本 session 建立的记忆在上下文里，不命中
    && !seenState.injected.includes(r.id), // 已注入先排除再截断（#67）：先 hitTopK 后过滤，
  ) // top-K 被旧命中占满时本轮会颗粒无收，注入数恒低于上限
  if (hitRows.length === 0) return []
  const query = userText.slice(0, 500)
  const docs = toDocs(hitRows).map((d) => ({
    ...d,
    // 匹配面 = 条目关键词（LLM 提取或自动 bigram；无关键词的旧条目回退内容前 100 字）。
    content: d.keywords.length > 0 ? d.keywords.join(' ') : d.content.slice(0, 100),
  }))
  // 命中专用打分：交集×覆盖率×艾宾浩斯(updated_at)×importance×title 加成（艾宾浩斯开着）。
  const hits = keywordHitScore(query, docs, { k: o.hitTopK, stopwords: o.hitStopwords })
  const byId = new Map(hitRows.map((r) => [r.id, r]))
  // 展示/注入用原文 content（docs 的 content 只是 keywords 匹配面，不能当正文）。
  // 已注入的进入本函数前就排掉了（#67），这里不再二次过滤。
  return hits
    .map((h) => {
      const row = byId.get(h.id)
      return { id: h.id, level: h.level, content: row?.content ?? h.content, project: row?.project ?? null, updated_at: row?.updated_at ?? null }
    })
```

</details>

**依据 2 · 源码核查**：[src/bm25.ts:139-147](https://github.com/Phant0Meow/dsh-meow-memory/blob/db18b7cbfcf5c11fd6c01bf2fb8d2880e0d5416a/src/bm25.ts#L139-L147)

按配置词展开过滤 token。

```text
/** #122 命中链路专用过滤器：长度 <2（#103）∪ 1-2 位纯数字（参数/数量词，不是话题；
 *  ≥3 位是端口/版本/型号等标识符，保留）∪ 中文功能词 ∪ 配置扩展。
 *  #126：配置词按「词」写、内部展开成 bigram 集合（「看起来」→ 看起+起来）——用户
 *  不必知道分词是相邻 bigram；英文/数字词 tokenize 后原样入集，行为不变。 */
function makeHitKeep(stopwords: ReadonlySet<string>): (ts: string[]) => string[] {
  const expanded = new Set<string>(stopwords)
  for (const w of stopwords) for (const t of tokenize(w)) expanded.add(t)
  return (ts: string[]): string[] =>
    ts.filter((t) => t.length >= 2 && !/^\d{1,2}$/.test(t) && !ZH_HIT_STOPWORDS.has(t) && !expanded.has(t))
```

**依据 3 · 源码核查**：[src/bm25.ts:409-443](https://github.com/Phant0Meow/dsh-meow-memory/blob/db18b7cbfcf5c11fd6c01bf2fb8d2880e0d5416a/src/bm25.ts#L409-L443)

新老条目两套门槛和标识符例外。

<details>
<summary>查看原文（35行）</summary>

```text
  for (let di = 0; di < docs.length; di++) {
    if (raw[di] <= 0) continue
    // #122 准入门槛：「宁缺毋滥」——≥2 个多不同 token 命中；唯一 token 命中需是「强信号」：
    // 该 token 是记忆关键词的完整词项（2 字关键词全词命中，如「旋转」），或 token 本身
    // ≥3 字符（端口 3081/版本 10.11 拆出的 3 位数字段/英文标识符 ABBrobot——无关键词
    // 旧条目回退全文匹配时，标识符是唯一的强信号）。跨词假 bigram（格子本身×棋子本体
    // →「子本」，df=1、idf 极高也拦不住）与 1-2 位数字、功能词的单命中全部拦下；
    // 多字关键词全匹配自带 ≥2 个 bigram，走 ≥2 overlap 通道。
    let overlap = 0
    let anyLong = false
    for (const t of qTf.keys()) if (tf[di].has(t)) { overlap++; if (t.length >= 3) anyLong = true }
    const kws = docs[di].keywords ?? []
    // #126 规则 D（报告人与我们往返敲定的最终式）：门槛按「命中的不同关键词个数」计，
    // 不再数 token——中文 bigram 让一个三字词自带 2 个 token（看起来→看起+起来），
    // 数 token 等价于「撞上 1 个三字词」。「任一命中 token ≥3 字符」在中文里只可能由
    // ASCII/数字触发（CJK token 恒 2 字）——标识符锚（3081/dsh/LoRA）无论命中几个
    // token 都放行（「唯一」口径会误杀 暂停重启DSH×「重启dsh」这类混合命中，#126 第 2 节）。
    // 完整命中不单独构成放行通道（报告人确认建议 1 的 fullKwHit>=1 是洞 2 的复刻；
    // df/idf 分不出通用词与专有词的完整命中——四档阈值全零和，#126 第 4 节负结果）。
    let pass: boolean
    if (kws.length > 0) {
      let kwHit = 0
      for (const k of kws) {
        const ts = kwTokensOf(k)
        if (ts.length === 0) continue
        if (ts.some((t) => qTf.has(t))) kwHit++
      }
      pass = kwHit >= 2 || anyLong
    } else {
      // 无关键词旧条目（匹配面=正文前 100 字）：#122 原 token 门槛不动（#126 确认
      // 对它们无增量收益，不值得冒回归风险）。overlap>=2 || anyLong 与原式等价：
      // overlap===1 时 anyLong ⟺ 原来的 onlyToken.length >= 3。
      pass = overlap >= 2 || anyLong
    }
    if (!pass) continue
```

</details>

**依据 4 · 源码核查**：[src/index.ts:1760-1783](https://github.com/Phant0Meow/dsh-meow-memory/blob/db18b7cbfcf5c11fd6c01bf2fb8d2880e0d5416a/src/index.ts#L1760-L1783)

普通后续轮把快照接进真实请求消息。

<details>
<summary>查看原文（24行）</summary>

```text
    // 命中链路（从第二条用户消息起）：每条含真实用户消息的请求都跑关键词检索命中
    // （top-K）。工具轮/子步骤的请求消息不含真实用户消息 → 不触发；
    // 命中 id 记入已见，不再重复。
    if (ws) {
      const lastUser = [...decision.messages].reverse().find((m: { source?: { kind?: string } }) => m.source?.kind === 'user')
      if (lastUser !== undefined) {
        const text = lastUser.content
          .filter((b: { type?: string; text?: string }) => b.type === 'text' && typeof b.text === 'string')
          .map((b: { text?: string }) => b.text ?? '')
          .join(' ')
        const db = getDb(ws, resolved.projectDir)
        const hit = buildHitInjection(db, ws, sid, text, {
          hitTopK: resolved.hitTopK,
          hitStopwords: resolved.hitStopwords,
          titleMax: resolved.titleMax,
        }, resolved.projectDir)
        try {
          appendFileSync(join(ws, resolved.projectDir, 'dream-debug.log'), `[${new Date().toISOString()}] hit-chain pid=${process.pid} sid=${shortSessionId(sid)} textLen=${text.length} hit=${hit === null ? 'null' : 'yes'}\n`)
        } catch { /* 日志失败不阻塞 */ }
        if (hit !== null) {
          const rewritten = [...decision.messages]
          rewritten.splice(rewritten.indexOf(lastUser), 0, createMemorySnapshotMessage(hit.text, { kind: 'hit', ids: hit.injectedIds }))
          return { ...decision, messages: rewritten }
        }
```

</details>

#### 缺口

- 没有同项目带相关度标注的对照结果
  **影响**：目前无法断言误召率降低多少或不会伤害召回
  **进一步探讨**：固定新旧版本及记忆样本，标注短词、共享片段、标识符及同义改写案例

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 写入高频词提示会怎样改变实际写入和排查成本？

**研究主题**：工程质量与复用、效果与总成本、缺陷与关键质疑

#### 完整回答

写入时从同一工作区数据库统计四层活动条目总数。达到 50 条才作词频提示，达到 3% 的关键词最多选最高 3 个，查询失败继续写入。查询用带引号模式匹配存储关键词 JSON，可以避开常见子字符串差异，但参数作为 SQL LIKE 的匹配模式，不能将所有特殊字符视作字面全词匹配。统计范围覆盖活动数据库四层，普通注入还会按当前项目裁剪，因此提示只能帮助发现可能太泛的词。

该提示先计算、后进入写入，并随写入结果附带；没有替用户拒绝或自动改写关键词。正常写入先找同层活动相似条目，合并更新仅限活动记录，归档项需要显式恢复。它把检查时机提前到写入，有可能减少反复手调停用词的工作，但用户仍须看回执、修正关键词并复测，写入涉及多组计数请求且真实延迟未测。相比手工标签，优势在能及时看到库内频次，代价是需要理解提示与实际注入范围不同。

写入前会先归一关键词。缺省、空字符串或空数组触发根据正文抽取，抽取仍为空才拒绝；传入非空但解析完无关键词维持错误提醒。自动关键词会进入同一词频提醒与持久记录，不能因写入成功断言它比手写更具体。同前缀条目在 memory_read 返回候选级别、完整 ID 和标题而省略正文，不标记为使用过的记忆；相似查询直接拒绝碰撞，写入工具在修改之前拒绝并提示完整 ID。这修复了读首条的歧义，仍需要用户或模型识别目标，且歧义列表会展示标题或错误中的内容片段。

#### 证据与依据

**依据 1 · 源码核查**：[src/tools.ts:434-467](https://github.com/Phant0Meow/dsh-meow-memory/blob/db18b7cbfcf5c11fd6c01bf2fb8d2880e0d5416a/src/tools.ts#L434-L467)

定位工作区，阈值和异常仍允许进入去重及写入。

<details>
<summary>查看原文（34行）</summary>

```text
      if (!workspace) throw new Error('memory_remember: 无法确定工作区（会话无 cwd）——记忆工具需在有工作区 cwd 的会话内调用，外部/无会话调用链不受支持（#94）')
      const db = getDb(workspace, dir)
      const source_session = sessionIdOf(exec)
      // 锚定当前 project：带 project 参数的 memory 调用更新会话状态（命中检索用它）；"全局"与多项目（逗号分隔）不锚定。
      if (project && !isGlobalProject(project) && !project.includes(',')) setCurrentProject(workspace, source_session ?? 'unknown', project, dir)

      // #126 写入侧：高频词做关键词会让该记忆「任何相关话题都蹭得到」（token 面铺得
      // 开），读侧门槛拦不住（#126 第 6 节：过滤式之后仍留下的无关注入全是这类）——
      // 写入时按库内 df 提醒，从源头掐。阈值 3%：报告人实测「测试」6.8%/「交接」5.3%
      // 均无关、「重启」2.9% 沾边；小库（<50 条）df 噪音大，不提示。fail-open。
      let dfHint = ''
      try {
        const total = db.activeSearchableCount()
        if (total >= 50) {
          const hot = keywords
            .map((k) => ({ k, df: db.keywordDf(k) }))
            .filter((x) => x.df / total >= 0.03)
            .sort((a, b) => b.df - a.df)
          if (hot.length > 0) {
            dfHint = `⚠️ 关键词「${hot.slice(0, 3).map((x) => `${x.k}（库内 ${Math.round((x.df / total) * 100)}%）`).join('、')}」过于通用，命中注入容易字面撞车，建议改用更具体的词。`
          }
        }
      } catch { /* 提示失败不阻塞写入 */ }

      // 去重：同 level 找相似条目 → 合并更新。只认 active（#99）：archived/stale 是
      // 被 dream/用户有意降档的条目，新内容合进去会继承隐藏状态、注入检索都不可见
      // （=新记忆被吞）；想复活归档条目走 memory_update 显式操作。
      const editCtx = editContextOf(exec, workspace, dir)
      const existing = db.list(level, { status: 'active' })
      let merged: MemoryRow | undefined
      for (const r of existing) {
        if (similarity(r.content, content) >= DEDUP_THRESHOLD) {
          merged = r
          break
```

</details>

**依据 2 · 源码核查**：[src/db.ts:449-466](https://github.com/Phant0Meow/dsh-meow-memory/blob/db18b7cbfcf5c11fd6c01bf2fb8d2880e0d5416a/src/db.ts#L449-L466)

实际查询分母、范围和 LIKE 匹配。

<details>
<summary>查看原文（18行）</summary>

```text
  /** #126 写入侧：命中链路四层（fact/lesson/topic/rules）的活跃条目总数（df 占比分母）。 */
  activeSearchableCount(): number {
    let n = 0
    for (const level of SEARCHABLE_LEVELS) {
      n += (this.p(`SELECT COUNT(*) AS c FROM ${level} WHERE status = 'active'`).get() as { c: number } | undefined)?.c ?? 0
    }
    return n
  }

  /** #126 写入侧：关键词在活跃库中的文档频次（全词匹配：keywords JSON 里带引号定位，
   *  防子串误计——「测试」不计入「压力测试」）。 */
  keywordDf(term: string): number {
    const like = `%"${term.replace(/"/g, '')}"%`
    let n = 0
    for (const level of SEARCHABLE_LEVELS) {
      n += (this.p(`SELECT COUNT(*) AS c FROM ${level} WHERE status = 'active' AND keywords LIKE ?`).get(like) as { c: number } | undefined)?.c ?? 0
    }
    return n
```

</details>

**依据 3 · 源码核查**：[src/tools.ts:485-519](https://github.com/Phant0Meow/dsh-meow-memory/blob/db18b7cbfcf5c11fd6c01bf2fb8d2880e0d5416a/src/tools.ts#L485-L519)

合并与新建均返回 dfHint 作为回执。

<details>
<summary>查看原文（35行）</summary>

```text
        // 读回合并后的实际存储结果（关键词等），让模型知道最终落库形态。
        const after = db.findById(merged.id)?.row
        return {
          ok: true,
          id: merged.id,
          level,
          merged: true,
          keywords: after?.keywords ?? merged.keywords,
          ...(dfHint ? { dfHint } : {}),
          ...(after?.project ? { project: after.project } : {}),
        }
      }

      const row = db.insert({
        level,
        content,
        project,
        subcategory,
        goal,
        importance,
        corrected,
        keywords,
        source_session,
        // editHistory（建议三）：出生事件（拿不到坐标则整列 null）
        ...(editCtx ? { editHistory_infoFrom: editEventOf(editCtx, 'remember') } : {}),
      })
      // 写痕迹（v0.23.0）：新建落库记入 written——压缩重注入第三块回放本会话写过的记忆。
      markWritten(workspace, source_session ?? 'unknown', [row.id], dir)
      return {
        ok: true,
        id: row.id,
        level,
        merged: false,
        keywords: row.keywords,
        ...(dfHint ? { dfHint } : {}),
```

</details>

**依据 4 · 源码核查**：[src/tools.ts:395-419](https://github.com/Phant0Meow/dsh-meow-memory/blob/db18b7cbfcf5c11fd6c01bf2fb8d2880e0d5416a/src/tools.ts#L395-L419)

缺失和格式无效区分，只有缺失触发自动抽取。

<details>
<summary>查看原文（25行）</summary>

```text
      const parsed = args as { content?: unknown; level?: unknown; project?: unknown; subcategory?: unknown; goal?: unknown; importance?: unknown; corrected?: unknown; keywords?: unknown }
      const content = typeof parsed.content === 'string' ? parsed.content.trim() : ''
      // 四必填：缺失逐个报错并引导重填（用户拍板 2026-08-19）。
      if (content.length === 0) throw new Error(L('remember.error.content'))
      const project = typeof parsed.project === 'string' && parsed.project.trim() ? parsed.project.trim() : null
      if (project === null) throw new Error(L('remember.error.project', { global: globalProjectMarker() }))
      let keywords = normalizeKeywords(parsed.keywords)
      if (keywords.length === 0) {
        // 区分「压根没传」与「传了但解析不出任何关键词」（issue #24）：旧实现两者都
        // 报「必填」，用户明明带了 8-13 个关键词却被告知没填，排查方向被带偏。
        // #124：「压根没传」改为自动 bigram 提取兜底（tools.md 描述「不传则自动
        // bigram 提取」此前与实现不符——实现是抛错；现在让文档成真，消掉这个模型
        // 最容易写错的必填字段）；兜底也提不出（content 过短/无内容词）才报必填。
        // 「传了但归一为空」（如 "、"）→ 保留 keywordsEmpty 报错引导（issue #24 语义不动）。
        const missing = parsed.keywords === undefined || parsed.keywords === null
          || (typeof parsed.keywords === 'string' && parsed.keywords.trim() === '')
          || (Array.isArray(parsed.keywords) && parsed.keywords.length === 0)
        if (missing) {
          const auto = extractKeywords(content)
          if (auto.length === 0) throw new Error(L('remember.error.keywords'))
          keywords = auto
        } else {
          throw new Error(L('remember.error.keywordsEmpty', { received: describeArg(parsed.keywords) }))
        }
      }
```

</details>

**依据 5 · 源码核查**：[src/tools.ts:775-785](https://github.com/Phant0Meow/dsh-meow-memory/blob/db18b7cbfcf5c11fd6c01bf2fb8d2880e0d5416a/src/tools.ts#L775-L785)

相似读取的前缀歧义直接报错。

<details>
<summary>查看原文（11行）</summary>

```text
      const workspace = workspaceOf(exec)
      if (!workspace) throw new Error('memory_find_similar: 无法确定工作区（会话无 cwd）——记忆工具需在有工作区 cwd 的会话内调用，外部/无会话调用链不受支持（#94）')
      const db = getDb(workspace, dir)
      // #123：读路径歧义守卫（与 memory_update 同语义）——findById 前缀碰撞静默取
      // 首条（fact 排在 lesson 前，实测读错且不报错）。多命中 → 报错列全部候选完整 id。
      const matches = db.findByIdAll(id)
      if (matches.length === 0) throw new Error(`memory_find_similar: 未找到记忆 ${id.slice(0, 12)}`)
      if (matches.length > 1) {
        throw new Error(`memory_find_similar: 短 id "${id}" 唯一性不足，命中 ${matches.length} 条（${matches.map((m) => `${m.level}:${m.row.id}`).join('；')}），请改用完整 id`)
      }
      const found = matches[0]
```

</details>

**依据 6 · 源码核查**：[src/tools.ts:895-917](https://github.com/Phant0Meow/dsh-meow-memory/blob/db18b7cbfcf5c11fd6c01bf2fb8d2880e0d5416a/src/tools.ts#L895-L917)

memory_read 多命中不返回正文或标记使用。

<details>
<summary>查看原文（23行）</summary>

```text
      const workspace = workspaceOf(exec)
      if (!workspace) throw new Error('memory_read: 无法确定工作区（会话无 cwd）——记忆工具需在有工作区 cwd 的会话内调用，外部/无会话调用链不受支持（#94）')
      const db = getDb(workspace, dir)
      // #123 读路径歧义处理：findById 前缀碰撞静默取首条（fact 排在 lesson 前，实测
      // 读错且不报错）是 #123 最危险的一点。多命中 → 不猜内容：只回全部候选完整 id
      //（模型改用完整 id 重读，不必再跑 search）；单命中/完整 id → 原样返回。
      const matches = db.findByIdAll(id)
      if (matches.length === 0) return { found: false }
      if (matches.length > 1) {
        return {
          found: true,
          ambiguous: matches.map((m) => ({ id: m.row.id, level: m.level, title: m.row.title ?? '' })),
        }
      }
      const { row } = matches[0]
      // 查阅留痕（v0.17.0）：dream 第一轮清单的"查阅过"源（memory_project 全景不标记，第三轮专门复查）。
      markAccessed(workspace, sessionIdOf(exec) ?? 'unknown', [row.id], dir)
      return {
        found: true,
        id: row.id,
        level: row.level,
        title: row.title ?? '',
        content: row.content,
```

</details>

**依据 7 · 源码核查**：[src/tools.ts:976-997](https://github.com/Phant0Meow/dsh-meow-memory/blob/db18b7cbfcf5c11fd6c01bf2fb8d2880e0d5416a/src/tools.ts#L976-L997)

更新前拒绝多命中，提示完整 ID。

<details>
<summary>查看原文（22行）</summary>

```text
    async execute(args: unknown, exec: ToolRunContext) {
      refuseOrThrow('write', exec)
      const parsed = args as { id?: unknown; content?: unknown; status?: unknown; importance?: unknown; goal?: unknown; project?: unknown; keywords?: unknown }
      const id = typeof parsed.id === 'string' ? parsed.id.trim() : ''
      if (!id) throw new Error('memory_update: id 不能为空')
      const workspace = workspaceOf(exec)
      if (!workspace) throw new Error('memory_update: 无法确定工作区（会话无 cwd）——记忆工具需在有工作区 cwd 的会话内调用，外部/无会话调用链不受支持（#94）')
      const db = getDb(workspace, dir)
      const sessionId = sessionIdOf(exec)
      // 写路径必须歧义拒绝（#62）：findById 取首条 + 拿解析出的全 id 去 update，
      // 会绕过 db.update 内部的 LIKE 歧义守卫、静默改错条目。多命中 → 报错列候选。
      const matches = db.findByIdAll(id)
      if (matches.length > 1) {
        const list = matches
          .map((m) => `${m.level}:${m.row.id} ${m.row.title || m.row.content.slice(0, 40)}`)
          .join('；')
        throw new Error(`memory_update: 短 id "${id}" 命中 ${matches.length} 条（${list}），请改用完整 id`)
      }
      const found = matches[0]
      if (!found) return { ok: false, id, level: '' }
      const patch: MemoryPatch = {}
      if (typeof parsed.content === 'string' && parsed.content.trim()) patch.content = parsed.content.trim()
```

</details>

#### 缺口

- 没有大项目真实写入请求耗时或提示治理结果
  **影响**：不能证明提示减少维护工时
  **进一步探讨**：隔离库分别设置低于与高于 50 条，统计触发前后写入耗时并人工检查建议适用率

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 压缩后的记忆恢复与整理后的选模，依赖哪些宿主能力和状态？

**研究主题**：依赖、兼容与流程、功能与机制、缺陷与关键质疑

#### 完整回答

工作区或会话读入关闭时直接跳过快照、命中和重注入。压缩后的会话若有重注入待办，插件读取数据库和此前查阅的项目，清待办，按结果在最新用户消息之前补回快照；无内容也消耗待办。工具读写各自受工作区停用和外部库信任检查，普通写入关闭在整理轮有豁免，因此隐私验证要同时检查整理参与状态。

整理选模仍有两代路径。新宿主用 model.select 在请求准备前选择，旧宿主靠请求配置返回改写；子代理放行。较 0.32.7，当前在 turn-stopping 就尝试恢复主模型，先登记活代理，再以当前 provider/model 仍等于所覆盖的 delegate 路由为判据，成功恢复后清除记录。当前已偏离 delegate 或 select 抛错时保留配对，由下一普通请求的能力分支兜底并再检查用户显式选择；会话被切到其他模型不覆盖。旧宿主仍靠请求级恢复，缺活代理、进程重启或本地配对不存在时不能据此保证恢复。

若首步返回 context-window/egress 失败，session/event 的 turn/end error 在整理轮或本轮没有消息且有数据库时按结构化错误码或文本归类，尝试通过活代理立刻恢复原模型，再走租约失败计数。turn-stopping 的错误分支也会处理这类失败；租约已释放后另一条路径返回 none，意在对同一失败只计一次。普通传输或网络失败则释放租约等下一轮扫描，未计在这次会封存的持续错误预算中；三次持续失败会封存。另有前置步数保护，整理轮第 31 步向当前请求插入只在该请求生效的收尾提示，第 37 步前拒绝调用宿主 next，释放或封存依失败结算。成功、显式中止与未完成恢复在数据库执行不同的结算，但记录的封存数和可选备份日志不能证明内容准确或已完成持久备份。

新版热停用把工具、路由和命令的注销同时接到 fiber effect 解卷和 dispose 事件，相关注销失败吞掉以便继续处理其它对象。计时器、心跳、整理计数和数据库关闭另在 dispose 回调中，因此只能确认这两条清理路径分别存在，不能将仅 fiber 解卷等同于全部后台状态都停止。

#### 证据与依据

**依据 1 · 源码核查**：[src/index.ts:1291-1327](https://github.com/Phant0Meow/dsh-meow-memory/blob/db18b7cbfcf5c11fd6c01bf2fb8d2880e0d5416a/src/index.ts#L1291-L1327)

读写、整理豁免与备份只在合适条件下发生。

<details>
<summary>查看原文（37行）</summary>

```text
  const toolDisposers: Array<() => void> = []
  // 记忆门控判定器（issue #38/#28）：工具层经 setMemoryToolGate 读取（活配置闭包）。
  // 写档的整理轮豁免 = isPluginTurn（dream/reflect 指令轮的标记，本文件事件链维护）。
  setMemoryToolGate({
    refuseRead: (ws, sid) => {
      if (workspaceDisabled(ws)) return '记忆对该工作区已停用（disabledWorkspaces 名单）：memory 工具不可用，请更换工作区或调整配置。'
      if (isUntrustedMemoryWorkspace(ws)) return '此工作区自带未信任的外部记忆库（.dsh-meow 非本机创建，#64）：memory 工具已暂停。确认这是自己的项目，请让用户执行 /meow-trust 恢复。'
      if (sid === null || !existsSync(memoryDbPath(ws, resolved.projectDir))) return null
      return getDb(ws, resolved.projectDir).getMemoryScope(sid).inject ? '此窗口已停止读入记忆（记忆参与开关）：注入与检索均已关闭。' : null
    },
    refuseWrite: (ws, sid) => {
      if (workspaceDisabled(ws)) return '记忆对该工作区已停用（disabledWorkspaces 名单）：写入被拒绝。'
      if (isUntrustedMemoryWorkspace(ws)) return '此工作区自带未信任的外部记忆库（.dsh-meow 非本机创建，#64）：写入被拒绝。确认这是自己的项目，请让用户执行 /meow-trust 恢复。'
      if (sid === null || !existsSync(memoryDbPath(ws, resolved.projectDir))) return null
      if (isPluginTurn.get(sid) === true) return null // 整理轮豁免：整理轮写入跟随整理档（#38 联动）
      return getDb(ws, resolved.projectDir).getMemoryScope(sid).write ? '此窗口已停止写入记忆（记忆参与开关）。' : null
    },
  })
  registerMemoryTools((t) => {
    const dispose = ctx.tools.register(t)
    if (typeof dispose === 'function') toolDisposers.push(dispose)
  }, resolved.projectDir, { privacy: resolved.privacy.enabled })
  // 会话列表"已 dream"小月牙信号（用户拍板 2026-08-19）：dream 开始推 dreaming、
  // 完成推 dreamed、有新活动推 active。
  const broadcast = new DreamStateBroadcast(ctx.logger)
  // dream 收尾钩子（#37 增量②）：开启备份时把 memory.db 快照轮转到 .bak（mtime 判
  // 增量幂等；VACUUM INTO 失败静默——备份是兜底措施，绝不影响主流程）。
  const signalDreamState = (sessionId: string, state: 'dreaming' | 'dreamed' | 'active'): void => {
    broadcast.broadcast(sessionId, state)
    if (state === 'dreamed' && resolved.backup.enabled) {
      const wsB = windowIndex.get(sessionId)
      if (wsB !== undefined) {
        try {
          if (backupMemoryDb(wsB, resolved.projectDir)) ctx.logger.info(`meow-memory: memory.db 已备份（dream 收尾触发，${shortSessionId(sessionId)}）`)
        } catch { /* 备份失败不影响主流程 */ }
      }
    }
```

</details>

**依据 2 · 源码核查**：[src/index.ts:1654-1677](https://github.com/Phant0Meow/dsh-meow-memory/blob/db18b7cbfcf5c11fd6c01bf2fb8d2880e0d5416a/src/index.ts#L1654-L1677)

停用门控及压缩后补回的分支。

<details>
<summary>查看原文（24行）</summary>

```text
    // 记忆门控（issue #38/#28）：本窗口「停止读入」或工作区被配置停用 → 跳过全部
    // 注入路径（重注入/首轮快照/引导/命中链）。读的入口统一在此封口。
    if (ws !== null && memoryReadOff(ws, sid)) return decision

    // 压缩重注入（v0.21.0）：compaction/end 成功后置位的待办——下一个含真实用户
    // 消息的请求在消息前注入「长期记忆快照 + 本会话此前查阅过的项目全景」，然后清待办。
    // 本轮不跑命中链路（等同新首轮：快照先行，命中从下一轮起）。待办置位但无可注入
    // 内容（库空且项目全空）也一并清除，避免每个用户消息轮空转重查。
    if (ws && isReinjectPending(ws, sid, resolved.projectDir)) {
      const lastUser = userMsgs[userMsgs.length - 1]
      const db = getDb(ws, resolved.projectDir)
      const reinj = buildReinjection(db, ws, sid, readProjectQueried(ws, sid, resolved.projectDir), {
        hitTopK: resolved.hitTopK,
        titleMax: resolved.titleMax,
        profileMax: resolved.profileMax,
      }, resolved.projectDir)
      clearReinjectPending(ws, sid, resolved.projectDir)
      if (reinj !== null) {
        const rewritten = [...decision.messages]
        rewritten.splice(rewritten.indexOf(lastUser), 0, createMemorySnapshotMessage(reinj.text, { kind: 'reinjection', ids: reinj.injectedIds }))
        ctx.logger.info(`meow-memory: post-compaction memory re-injected (${reinj.text.length} chars)`)
        return { ...decision, messages: rewritten }
      }
      return decision
```

</details>

**依据 3 · 源码核查**：[src/index.ts:2008-2055](https://github.com/Phant0Meow/dsh-meow-memory/blob/db18b7cbfcf5c11fd6c01bf2fb8d2880e0d5416a/src/index.ts#L2008-L2055)

新版路由、主动选模条件及旧路由互斥。

<details>
<summary>查看原文（48行）</summary>

```text
    // #110（0.2.2+ 契约）：宿主把步骤的 provider/model 在准备阶段定死，agent/request
    // waterfall 改 route 直接抛错（"use agent.model.select() before step preparation"）。
    // 新通路：agent/pre-step 里用 agent.model.select() 记录 delegate 选择——payload 带
    // 当前 modelSelection（记主模型用），equal 选择是宿主侧 no-op，每步重选无害。
    ctx.on('agent/pre-step', async (payload: { agent?: { model?: { select?: unknown }; session?: { header?: SessionHeaderLike } }; modelSelection?: unknown }, next: () => Promise<unknown>) => {
      const agent = payload?.agent
      // 运行时能力检测：宿主没有 agent.model.select（≤0.2.1.x）→ 本 listener 不作为，
      // 覆盖由下方 agent/request waterfall 承担。两路互斥，同一宿主只走一条。
      if (agent === undefined || typeof (agent as { model?: { select?: unknown } }).model?.select !== 'function') return next()
      if (agent.session?.header?.origin === 'subagent') return next()
      const sel = payload.modelSelection as ModelRoute | undefined
      const sid = sessionIdOfAgent(agent as never)
      const events = sessionEventsOf(agent.session as never)
      if (isMemoryTaskTurn(events)) {
        const route: ModelRoute = { provider: spec.provider ?? sel?.provider, model: spec.model ?? sel?.model }
        rememberOverride(sid, mainRouteOf(sel ?? {}), route)
        ctx.logger.info(`meow-memory: memory task turn → model override ${route.provider}/${route.model}${delegateEffort === undefined ? ' (effort stripped)' : ` (effort ${delegateEffort})`}`)
        // #98 effort 语义映射到 select：strip=缺省（0.2.2 文档：omitted effort follows
        // adapter defaults，天然=剥离）；inherit=传主模型当前 effort；显式值原样传。
        ;(agent as unknown as { model: { select: (s: ModelRoute) => void } }).model.select(
          delegateEffort === 'inherit' && sel?.reasoningEffort !== undefined
            ? { provider: route.provider, model: route.model, reasoningEffort: String(sel.reasoningEffort) }
            : delegateEffort !== undefined && delegateEffort !== 'inherit'
              ? { provider: route.provider, model: route.model, reasoningEffort: delegateEffort }
              : { provider: route.provider, model: route.model },
        )
        return next()
      }
      const remembered = delegateRestore.get(sid)
      if (remembered === undefined) return next() // 没覆盖过 / 已还原：零开销放行
      delegateRestore.delete(sid)
      if (userSelectedAfterOverride(events, remembered.route)) return next()
      if (sel?.provider !== remembered.route.provider || sel?.model !== remembered.route.model) return next() // 用户换了别的模型：放行
      ctx.logger.info(`meow-memory: restore main model ${remembered.main.provider}/${remembered.main.model} after memory task turn`)
      ;(agent as unknown as { model: { select: (s: ModelRoute) => void } }).model.select({
        provider: remembered.main.provider,
        model: remembered.main.model,
        ...(remembered.main.reasoningEffort === undefined ? {} : { reasoningEffort: remembered.main.reasoningEffort }),
      })
      return next()
    })
    ctx.on('agent/request', async (payload: { agent?: { model?: { select?: unknown }; session?: { header?: SessionHeaderLike } } }, next: () => Promise<unknown>) => {
      const config = await next() as ModelRoute
      const agent = payload?.agent
      // #110：0.2.2+ 宿主（有 agent.model.select）禁止 waterfall 改 route——路由由
      // 上方 pre-step select 承担，此处只透传（改了会整轮失败）。
      if (agent === undefined || typeof (agent as { model?: { select?: unknown } }).model?.select === 'function') return config
      if (agent.session?.header?.origin === 'subagent') return config
```

</details>

**依据 4 · 源码核查**：[src/index.ts:2056-2082](https://github.com/Phant0Meow/dsh-meow-memory/blob/db18b7cbfcf5c11fd6c01bf2fb8d2880e0d5416a/src/index.ts#L2056-L2082)

旧宿主请求路由改写和恢复。

<details>
<summary>查看原文（27行）</summary>

```text
      const sid = sessionIdOfAgent(agent)
      const events = sessionEventsOf(agent.session as never)
      if (isMemoryTaskTurn(events)) {
        // 只在本会话还没记过时记：同一反思轮第 2 步起解析出的是我们写下的 delegate 路由，
        // 记错会把 delegate 存成主模型（真机日志一次反思有 2 个 header）。
        const route: ModelRoute = { provider: spec.provider ?? config.provider, model: spec.model ?? config.model }
        rememberOverride(sid, mainRouteOf(config), route)
        ctx.logger.info(`meow-memory: memory task turn → model override ${spec.provider ?? '(inherit)'}/${spec.model ?? ''}${resolved.delegate.effort === undefined ? ' (effort stripped)' : ` (effort ${resolved.delegate.effort})`}`)
        // #98：effort 随覆盖一并处理（ ReasoningEffortId 是模型声明的不透明值，无法
        // 在覆盖点探测目标模型支持什么——默认剥离，显式配置才下发）。
        const { reasoningEffort: _mainEffort, ...rest } = config
        return {
          ...rest,
          ...(spec.provider !== undefined ? { provider: spec.provider } : {}),
          ...(spec.model !== undefined ? { model: spec.model } : {}),
          ...(resolved.delegate.effort !== undefined && resolved.delegate.effort !== 'inherit' ? { reasoningEffort: resolved.delegate.effort } : resolved.delegate.effort === 'inherit' && _mainEffort !== undefined ? { reasoningEffort: String(_mainEffort) } : {}),
        }
      }
      const remembered = delegateRestore.get(sid)
      if (remembered === undefined) return config // 没覆盖过 / 已还原：零开销放行
      delegateRestore.delete(sid)
      if (userSelectedAfterOverride(events, remembered.route)) return config
      if (config.provider !== remembered.route.provider || config.model !== remembered.route.model) return config // 用户换了别的模型：放行
      ctx.logger.info(`meow-memory: restore main model ${remembered.main.provider}/${remembered.main.model} after memory task turn`)
      const { reasoningEffort: _inherited, ...rest } = config
      return { ...rest, provider: remembered.main.provider, model: remembered.main.model, ...(remembered.main.reasoningEffort === undefined ? {} : { reasoningEffort: remembered.main.reasoningEffort }) }
    })
```

</details>

**依据 5 · 源码核查**：[src/dream.ts:481-508](https://github.com/Phant0Meow/dsh-meow-memory/blob/db18b7cbfcf5c11fd6c01bf2fb8d2880e0d5416a/src/dream.ts#L481-L508)

完成与中止共用封存收尾，回执独立于事实质量。

<details>
<summary>查看原文（28行）</summary>

```text
function finalizeDream(db: ReturnType<typeof getDb>, sessionId: string, workspace: string, dir: string, T: number, reason: 'done' | 'aborted', groupsCount: number, onDreamState?: DreamStateCallback): void {
  stopDreamHeartbeat(sessionId) // 租约即清，心跳立刻退役（不等下一个 60s tick 自愈）
  try {
    const stamped = db.stampDream(sessionId, T)
    db.finishDream(sessionId, Date.now())
    db.logDream(
      `window dream ${reason}: ${shortSessionId(sessionId)} groups=${groupsCount} stamped=${stamped} T=${new Date(T).toISOString()}`,
      // #108：changes 落真实计数（此前两处调用硬编码 {before:undefined,after:undefined}
      // → JSON {}，查库的人会误读成"什么都没改"）。stamped=本轮封存/完结条目数。
      { stamped, groups: groupsCount },
    )
    dreamLog(workspace, dir, `dream ${reason} session=${shortSessionId(sessionId)} groups=${groupsCount} stamped=${stamped}`)
    onDreamState?.(sessionId, 'dreamed')
  } catch (e) {
    dreamLog(workspace, dir, `dream ${reason} finish error: ${String(e)}`)
  }
}

/** dream 轮被用户停止（aborted/interrupted）：立即收尾，不再推进下一组。
 *  与旧 currentDream 不同——这里没有会卡死的内存态，收尾后 DB 租约即清。 */
export function abortDream(agent: unknown, dir = '.dsh-meow', onDreamState?: DreamStateCallback): void {
  const sessionId = (agent as { session?: { header?: { id?: string } } })?.session?.header?.id
  const ws = (agent as { session?: { header?: { cwd?: string } } })?.session?.header?.cwd
  if (typeof sessionId !== 'string' || typeof ws !== 'string' || ws.length === 0) return
  const db = getDb(ws, dir)
  const lease = db.getDreamLease(sessionId)
  if (lease === null) return // 没有进行中 dream
  finalizeDream(db, sessionId, ws, dir, lease.T, 'aborted', lease.group_idx + 1, onDreamState)
```

</details>

**依据 6 · 源码核查**：[src/dream.ts:642-658](https://github.com/Phant0Meow/dsh-meow-memory/blob/db18b7cbfcf5c11fd6c01bf2fb8d2880e0d5416a/src/dream.ts#L642-L658)

无进展的有限重试及封存分支。

<details>
<summary>查看原文（17行）</summary>

```text
export function recoverInterruptedDream(db: ReturnType<typeof getDb>, sessionId: string, workspace: string, dir = '.dsh-meow'): number {
  const lease = db.getDreamLease(sessionId)
  const w = db.getWindow(sessionId)
  const T = lease ? lease.T : w && w.last_event_time > 0 ? w.last_event_time : Date.now()
  const progressed = lease !== null && lease.group_idx > 0
  if (!progressed) {
    const fails = db.recordDreamFailure(sessionId, T)
    if (fails < DREAM_MAX_ATTEMPTS) {
      db.releaseDream(sessionId)
      dreamLog(workspace, dir, `dream recovered zero-progress session=${shortSessionId(sessionId)} fails=${fails}/${DREAM_MAX_ATTEMPTS} -> released (retry next sweep)`)
      return 0
    }
    dreamLog(workspace, dir, `dream recovered zero-progress session=${shortSessionId(sessionId)} fails=${fails} -> sealed (cap reached)`)
    console.warn(`[meow-memory] dream 连续失败 ${fails} 次后中断（窗口 ${shortSessionId(sessionId)}），按封存收尾不再自动重试；该窗口正常对话产生新活动后可重新自动整理，或手动 /dream`)
  }
  const stamped = db.stampDream(sessionId, T)
  db.finishDream(sessionId, Date.now())
```

</details>

**依据 7 · 源码核查**：[src/index.ts:1389-1390](https://github.com/Phant0Meow/dsh-meow-memory/blob/db18b7cbfcf5c11fd6c01bf2fb8d2880e0d5416a/src/index.ts#L1389-L1390)

整理预算为 30 步与 6 步宽限。

```text
  const PLUGIN_TURN_STEP_CAP = 30
  const PLUGIN_TURN_STEP_CAP_GRACE = 6
```

**依据 8 · 源码核查**：[src/index.ts:1471-1504](https://github.com/Phant0Meow/dsh-meow-memory/blob/db18b7cbfcf5c11fd6c01bf2fb8d2880e0d5416a/src/index.ts#L1471-L1504)

区分传输重试与上下文持续失败，后者恢复模型并走失败计数。

<details>
<summary>查看原文（34行）</summary>

```text
      if (t === 'turn/end' && (event.data as { reason?: { kind?: string; error?: { code?: unknown; message?: unknown } } | undefined })?.reason?.kind === 'error') {
        const pluginTurn = isPluginTurn.get(sid) === true
        const nakedTurn = turnHadMessage.get(sid) === false // turn/start 已见、其后零消息
        if ((pluginTurn || nakedTurn) && typeof cwd === 'string' && existsSync(memoryDbPath(cwd, resolved.projectDir))) {
          // #106：TRANSPORT（断网/睡眠唤醒补发）是环境性失败，不该烧语义性重试预算
          //（3 次封存）——释放租约不计数，下个 sweep 自动重试（与 dream 轮
          // endReason==='error' 分支的 releaseDream 同语义，v0.26.0 断网教训）。
          // 宿主 dsh-llm-pi-ai 的 classifyPiAiError 把网络类失败统一归码 TRANSPORT；
          // message 正则兜底老宿主可能不填 code 的形状。
          const errCode = String((event.data as { reason?: { error?: { code?: unknown } } })?.reason?.error?.code ?? '')
          const errMsg = String((event.data as { reason?: { error?: { message?: unknown } } })?.reason?.error?.message ?? '')
          const cwFail = isContextWindowError(errCode, errMsg)
          if (errCode === 'TRANSPORT' || (!cwFail && /transport|network|connection|ECONN/i.test(errMsg))) {
            // TRANSPORT/网络类（#106）：瞬态——释放租约不计数，下个 sweep 自动重试
            try {
              getDb(cwd, resolved.projectDir).releaseDream(sid)
              appendFileSync(join(cwd, resolved.projectDir, 'dream-debug.log'), `[${new Date().toISOString()}] dream transport-fail sid=${shortSessionId(sid)} -> released (not counted, #106)\n`)
            } catch { /* 释放失败不阻塞 */ }
            broadcast.broadcast(sid, 'active')
          } else if (cwFail) {
            // #118：context-window/egress-fuse = 持续性环境失败（重试必然复现）。
            // #110 曾定「释放不计数」，#118 实测那是无限重试循环 + 会话卡死在 delegate
            // 模型上——改为计入封存预算（DREAM_MAX_ATTEMPTS 次止损封存），并立即还原
            // 主模型（不还原则普通轮全部 413，「原地卡死」）。
            const restored = restoreMainModelFor(sid)
            const outcome = handleMemoryTurnFailure(getDb(cwd, resolved.projectDir), sid, cwd, resolved.projectDir)
            try {
              appendFileSync(join(cwd, resolved.projectDir, 'dream-debug.log'), `[${new Date().toISOString()}] dream context-window-fail sid=${shortSessionId(sid)} restored=${restored} outcome=${outcome} (#118)\n`)
            } catch { /* 日志失败不阻塞 */ }
            broadcast.broadcast(sid, 'active')
          } else {
            const outcome = handleMemoryTurnFailure(getDb(cwd, resolved.projectDir), sid, cwd, resolved.projectDir)
            if (outcome !== 'none') broadcast.broadcast(sid, 'active') // 摘掉 dreaming 呼吸灯（重试/封存状态由后续 sweep 表达）
          }
```

</details>

**依据 9 · 源码核查**：[src/index.ts:1553-1598](https://github.com/Phant0Meow/dsh-meow-memory/blob/db18b7cbfcf5c11fd6c01bf2fb8d2880e0d5416a/src/index.ts#L1553-L1598)

步数执行限额与前置熔断，提醒只渲染至当前请求。

<details>
<summary>查看原文（46行）</summary>

```text
    let capN = 0
    if (capActive) {
      // 熔断闩：本组已硬熔断后（宿主理论上会因抛错结束 turn）若 pre-step 再次到达，
      // 继续拒绝每一步，不给退化循环重启预算的机会（重置只走 marker/turn-start）。
      if (pluginTurnCapAbort.get(capSid) === true) {
        throw new Error(`[meow-memory] 整理轮步数硬上限触发（${PLUGIN_TURN_STEP_CAP}+${PLUGIN_TURN_STEP_CAP_GRACE} 步）——提醒收尾后仍持续调用工具，判定模型退化循环，熔断本轮 (#120)`)
      }
      capN = (pluginTurnSteps.get(capSid) ?? 0) + 1
      pluginTurnSteps.set(capSid, capN)
      if (capN > PLUGIN_TURN_STEP_CAP + PLUGIN_TURN_STEP_CAP_GRACE) {
        // 硬熔断：第 cap+1 步已 request-scoped 提醒收尾，再超 GRACE 步仍持续调用工具
        // → 拒绝执行本步（turn error 收尾）。失败计数走 handleMemoryTurnFailure
        //（3 次止损封存）；抛错后宿主 turn/end error 分支会再调一次，无租约时 'none' 幂等。
        pluginTurnSteps.delete(capSid)
        pluginTurnCapAbort.set(capSid, true)
        let outcome: string = 'none'
        if (typeof capWs === 'string' && capWs.length > 0) {
          try { outcome = handleMemoryTurnFailure(getDb(capWs, resolved.projectDir), capSid, capWs, resolved.projectDir) } catch { /* 计数失败不阻塞熔断 */ }
          try {
            appendFileSync(join(capWs, resolved.projectDir, 'dream-debug.log'),
              `[${new Date().toISOString()}] dream step-cap abort sid=${shortSessionId(capSid)} steps=${PLUGIN_TURN_STEP_CAP}+${PLUGIN_TURN_STEP_CAP_GRACE} outcome=${outcome} (#120)\n`)
          } catch { /* 日志失败不阻塞 */ }
          broadcast.broadcast(capSid, 'active') // 摘掉 dreaming 呼吸灯（封存/重试状态由后续 sweep 表达）
        }
        ctx.logger.warn(`[meow-memory] 整理轮步数硬上限触发（${PLUGIN_TURN_STEP_CAP}+${PLUGIN_TURN_STEP_CAP_GRACE} 步）——提醒收尾后仍持续调用工具，判定模型退化循环，熔断本轮 (#120)`)
        throw new Error(`[meow-memory] 整理轮步数硬上限触发（${PLUGIN_TURN_STEP_CAP}+${PLUGIN_TURN_STEP_CAP_GRACE} 步）——提醒收尾后仍持续调用工具，判定模型退化循环，熔断本轮 (#120)`)
      }
    }
    const decision = await next()
    if (capActive && capN === PLUGIN_TURN_STEP_CAP + 1) {
      // 超限提醒（只在恰好第 cap+1 步注入一次；marker 重置后新组可再次触发）：
      // request-scoped 注入「立即收尾」指令（不落会话日志、不落库、不动计数）。
      // 合规模型本步即收尾 → dream 正常推进下一组；退化模型无视提醒 → GRACE 步后硬熔断。
      try {
        if (typeof capWs === 'string' && capWs.length > 0) {
          appendFileSync(join(capWs, resolved.projectDir, 'dream-debug.log'),
            `[${new Date().toISOString()}] dream step-cap steer sid=${shortSessionId(capSid)} step=${PLUGIN_TURN_STEP_CAP + 1}\n`)
        }
      } catch { /* 日志失败不阻塞 */ }
      if (decision?.kind === 'enter' && Array.isArray(decision.messages)) {
        const wrapUp = createUserMessage({
          content: [{ type: 'text', text: `（meow-memory 整理轮已达 ${PLUGIN_TURN_STEP_CAP} 步上限：请立即停止调用工具，直接给出一句简短收尾文本并结束本轮。）` }],
          source: PLUGIN_SOURCE,
        })
        return { ...decision, messages: [...decision.messages, wrapUp] } as typeof decision
      }
```

</details>

**依据 10 · 源码核查**：[src/index.ts:1815-1839](https://github.com/Phant0Meow/dsh-meow-memory/blob/db18b7cbfcf5c11fd6c01bf2fb8d2880e0d5416a/src/index.ts#L1815-L1839)

收尾窗口先行恢复及下步兜底。

<details>
<summary>查看原文（25行）</summary>

```text
  const turnStoppingCore = (agent: any, turn?: number): void => {
    const t0 = Date.now()
    if (agent.session.header.origin === 'subagent') return // 子代理不参与（origin 权威判定）
    registerLiveAgent(agent)
    const sidTs = sessionIdOfAgent(agent)
    // #110 复测问题 3 的根治之一：memory 任务轮**收尾时**就把主模型 select 回去——
    // 下一轮第 1 步的 current() 读到主模型，恢复不再晚一步（此前恢复只在下一个
    // 普通请求的 pre-step 里发生）。用户在轮内改选过模型（current ≠ delegate 路由）
    // 则不动，配对留给 pre-step 路径按 #71 守卫判断放行。
    if (delegateRestore.has(sidTs) && typeof (agent as { model?: { select?: unknown } }).model?.select === 'function') {
      try {
        const remembered = delegateRestore.get(sidTs)!
        const cur = mainRouteOf((agent as unknown as { model: { current: () => ModelRoute | undefined } }).model.current() ?? {})
        if (cur.provider === remembered.route.provider && cur.model === remembered.route.model) {
          ;(agent as unknown as { model: { select: (s: ModelRoute) => void } }).model.select({
            provider: remembered.main.provider,
            model: remembered.main.model,
            ...(remembered.main.reasoningEffort === undefined ? {} : { reasoningEffort: remembered.main.reasoningEffort }),
          })
          delegateRestore.delete(sidTs)
          ctx.logger.info(`meow-memory: restore main model ${remembered.main.provider}/${remembered.main.model} at memory turn end (#110)`)
        }
        // cur ≠ delegate 路由 = 用户轮内改选：不还原、配对保留，pre-step 路径按 #71 放行
      } catch { /* select 不可用：pre-step 路径兜底 */ }
    }
```

</details>

**依据 11 · 源码核查**：[src/index.ts:1857-1869](https://github.com/Phant0Meow/dsh-meow-memory/blob/db18b7cbfcf5c11fd6c01bf2fb8d2880e0d5416a/src/index.ts#L1857-L1869)

另一错误事件也识别持续失败，普通分支释放。

<details>
<summary>查看原文（13行）</summary>

```text
        // - TRANSPORT/网络类 = 瞬态：释放租约不计数，下个 sweep 自动重试（#106，
        //   2026-09-05 教训：断网封存会让一次故障永久吞掉窗口的 dream）；
        // - context-window/egress-fuse 类 = 持续性环境失败：计入封存预算（3 次止损），
        //   与 session/event error 分支同口径——双路径谁先到谁计数，另一方租约已放
        //   返回 'none'，恰好计一次。主模型还原在上方 #110 收尾块已完成。
        const err = lastTurnErrorInfo(sessionEventsOf(agent.session))
        if (wsTs && sidTs && err !== null && isContextWindowError(err.code, err.message)) {
          try { handleMemoryTurnFailure(getDb(wsTs, resolved.projectDir), sidTs, wsTs, resolved.projectDir) } catch { /* 兜底 */ }
          return
        }
        try {
          if (wsTs && sidTs) getDb(wsTs, resolved.projectDir).releaseDream(sidTs)
        } catch { /* 释放失败不阻塞（租约 30min 过期自愈兜底） */ }
```

</details>

**依据 12 · 源码核查**：[src/index.ts:1967-1985](https://github.com/Phant0Meow/dsh-meow-memory/blob/db18b7cbfcf5c11fd6c01bf2fb8d2880e0d5416a/src/index.ts#L1967-L1985)

首步失败恢复须有活代理、路由能力及匹配的当前模型。

<details>
<summary>查看原文（19行）</summary>

```text
  const restoreMainModelFor = (sid: string): boolean => {
    const agent = getLiveAgent(sid) as { model?: { current?: () => ModelRoute | undefined; select?: (s: ModelRoute) => void } } | undefined
    if (agent === undefined || typeof agent.model?.select !== 'function' || typeof agent.model?.current !== 'function') return false
    try {
      const remembered = delegateRestore.get(sid)
      if (remembered === undefined) return false
      const cur = mainRouteOf((agent.model as { current: () => ModelRoute | undefined }).current() ?? {})
      if (cur.provider === remembered.route.provider && cur.model === remembered.route.model) {
        ;(agent.model as { select: (s: ModelRoute) => void }).select({
          provider: remembered.main.provider,
          model: remembered.main.model,
          ...(remembered.main.reasoningEffort === undefined ? {} : { reasoningEffort: remembered.main.reasoningEffort }),
        })
        delegateRestore.delete(sid)
        ctx.logger.info(`meow-memory: restore main model ${remembered.main.provider}/${remembered.main.model} after memory-turn failure (#118)`)
        return true
      }
      return false // cur ≠ delegate 路由 = 用户轮内改选过：不还原（#71 守卫同款）
    } catch { return false }
```

</details>

**依据 13 · 源码核查**：[src/dream.ts:676-690](https://github.com/Phant0Meow/dsh-meow-memory/blob/db18b7cbfcf5c11fd6c01bf2fb8d2880e0d5416a/src/dream.ts#L676-L690)

失败按租约结算，未持锁时无操作，超限封存否则释放。

<details>
<summary>查看原文（15行）</summary>

```text
export function handleMemoryTurnFailure(db: ReturnType<typeof getDb>, sessionId: string, workspace: string, dir = '.dsh-meow'): 'released' | 'sealed' | 'none' {
  stopDreamHeartbeat(sessionId) // 无害：无心跳时空操作；有则立刻退役（release 后 touch 必 changes=0）
  const lease = db.getDreamLease(sessionId)
  if (lease === null) return 'none'
  const fails = db.recordDreamFailure(sessionId, lease.T)
  if (fails >= DREAM_MAX_ATTEMPTS) {
    const stamped = db.stampDream(sessionId, lease.T)
    db.finishDream(sessionId, Date.now())
    dreamLog(workspace, dir, `dream turn-failed cap sid=${shortSessionId(sessionId)} fails=${fails} -> sealed (stamped=${stamped})`)
    console.warn(`[meow-memory] dream 轮连续失败 ${fails} 次（窗口 ${shortSessionId(sessionId)}），已封存不再自动重试；详见 dream-debug.log`)
    return 'sealed'
  }
  db.releaseDream(sessionId)
  dreamLog(workspace, dir, `dream turn-failed sid=${shortSessionId(sessionId)} fails=${fails}/${DREAM_MAX_ATTEMPTS} -> released (retry next sweep)`)
  return 'released'
```

</details>

**依据 14 · 源码核查**：[src/index.ts:2263-2295](https://github.com/Phant0Meow/dsh-meow-memory/blob/db18b7cbfcf5c11fd6c01bf2fb8d2880e0d5416a/src/index.ts#L2263-L2295)

fiber 和 dispose 公共注销，额外资源关闭在后者。

<details>
<summary>查看原文（33行）</summary>

```text
  const drainLifecycleDisposers = (): void => {
    for (const dispose of toolDisposers) {
      try {
        dispose()
      } catch { /* 注销失败不阻塞 */ }
    }
    for (const dispose of routeDisposers) {
      try {
        dispose()
      } catch { /* 注销失败不阻塞 */ }
    }
    for (const dispose of commandDisposers) {
      try {
        dispose()
      } catch { /* 注销失败不阻塞 */ }
    }
  }
  ctx.effect(() => drainLifecycleDisposers)
  ctx.on('dispose', () => {
    drainLifecycleDisposers()
    clearTimeout(routeTimer)
    clearTimeout(commandTimer)
    stopDream()
    disposeDreamHeartbeats() // 热重载不残留 dream 租约心跳定时器
    pluginTurnSteps.clear() // #120：热重载不残留整理轮步数计数/熔断闩（新实例重新计数）
    pluginTurnCapAbort.clear()
    broadcast.dispose()
    try {
      closeAllDbs()
    } catch {
      /* 关库失败不阻塞清理链 */
    }
  })
```

</details>

#### 缺口

- 没有各宿主的真实选模、短窗口首步故障、热停用重挂和一轮内同时收到两事件的证据
  **影响**：不能确认失败临界点最多计一次、重启后仍使用用户原模型或仅解卷时后台工作已全部退出
  **进一步探讨**：对照两代选模接口，依次做主动选模、网络短断、上下文拒绝、硬上限与禁用启用，捕捉事件、租约、模型路由及工具/路由注册状态

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 什么条件下适合试用，如何验证相关性收益而非只观察命中数？

**研究主题**：采用判断、新假设与验证

#### 完整回答

先在隔离配置、非敏感工作区复制少量已核实的样本，保留独立 SQLite 副本。让人工看项目交接笔记作为参照，平行记录新旧两版的首轮和后续提示中实际出现的条目、遗漏事实、误注及人工纠正成本。默认先把整理和代理选模留到单独检验。把工作区信任、会话读入、写入、整理分别检查，切换和导入后读回数据库，避免以注入退出按钮推断停机。若误召依旧频繁、丢掉影响任务的记忆，或进程中断后路由无法确认，应停用相关档并改回人工原件。

后续假设是在来源说明中呈现具体放行规则、词项和主题范围，以及整理前后的实际模型，从而让用户能解释误召并确认下一任务路由。现有快照已附带条目 ID，模型恢复分支只在日志且依进程状态；把两种可核对的证据出具给读者可能改善判断。以同一组项目、同一小套测试提问对照看见提示与否是否减少错误信任，若只增加阅读或提升自信而不减错误则应放弃。

把整理模型恢复放到隔离测试后半段：先在短会话观察一次轮尾恢复，再用长度超过代理模型限制的旧会话模拟持续拒绝，和暂时中断的网络行为对照，分别核对马上恢复主模型、重试预算是否前进以及实际下一请求的路由。因故障被封存的记录应抽查内容，不可凭月亮状态跳过。禁用再启用时至少核工具及路由是否重新出现，以及整理是否还在运行。

#### 证据与依据

**依据 1 · 源码核查**：[src/index.ts:1770-1782](https://github.com/Phant0Meow/dsh-meow-memory/blob/db18b7cbfcf5c11fd6c01bf2fb8d2880e0d5416a/src/index.ts#L1770-L1782)

请求侧已有命中条目 ID。

<details>
<summary>查看原文（13行）</summary>

```text
        const db = getDb(ws, resolved.projectDir)
        const hit = buildHitInjection(db, ws, sid, text, {
          hitTopK: resolved.hitTopK,
          hitStopwords: resolved.hitStopwords,
          titleMax: resolved.titleMax,
        }, resolved.projectDir)
        try {
          appendFileSync(join(ws, resolved.projectDir, 'dream-debug.log'), `[${new Date().toISOString()}] hit-chain pid=${process.pid} sid=${shortSessionId(sid)} textLen=${text.length} hit=${hit === null ? 'null' : 'yes'}\n`)
        } catch { /* 日志失败不阻塞 */ }
        if (hit !== null) {
          const rewritten = [...decision.messages]
          rewritten.splice(rewritten.indexOf(lastUser), 0, createMemorySnapshotMessage(hit.text, { kind: 'hit', ids: hit.injectedIds }))
          return { ...decision, messages: rewritten }
```

</details>

**依据 2 · 源码核查**：[src/index.ts:2036-2047](https://github.com/Phant0Meow/dsh-meow-memory/blob/db18b7cbfcf5c11fd6c01bf2fb8d2880e0d5416a/src/index.ts#L2036-L2047)

恢复的前提与日志证据。

<details>
<summary>查看原文（12行）</summary>

```text
      const remembered = delegateRestore.get(sid)
      if (remembered === undefined) return next() // 没覆盖过 / 已还原：零开销放行
      delegateRestore.delete(sid)
      if (userSelectedAfterOverride(events, remembered.route)) return next()
      if (sel?.provider !== remembered.route.provider || sel?.model !== remembered.route.model) return next() // 用户换了别的模型：放行
      ctx.logger.info(`meow-memory: restore main model ${remembered.main.provider}/${remembered.main.model} after memory task turn`)
      ;(agent as unknown as { model: { select: (s: ModelRoute) => void } }).model.select({
        provider: remembered.main.provider,
        model: remembered.main.model,
        ...(remembered.main.reasoningEffort === undefined ? {} : { reasoningEffort: remembered.main.reasoningEffort }),
      })
      return next()
```

</details>

**依据 3 · 源码核查**：[src/index.ts:1293-1307](https://github.com/Phant0Meow/dsh-meow-memory/blob/db18b7cbfcf5c11fd6c01bf2fb8d2880e0d5416a/src/index.ts#L1293-L1307)

验证退出需覆盖工作区状态和不同操作开关。

<details>
<summary>查看原文（15行）</summary>

```text
  // 写档的整理轮豁免 = isPluginTurn（dream/reflect 指令轮的标记，本文件事件链维护）。
  setMemoryToolGate({
    refuseRead: (ws, sid) => {
      if (workspaceDisabled(ws)) return '记忆对该工作区已停用（disabledWorkspaces 名单）：memory 工具不可用，请更换工作区或调整配置。'
      if (isUntrustedMemoryWorkspace(ws)) return '此工作区自带未信任的外部记忆库（.dsh-meow 非本机创建，#64）：memory 工具已暂停。确认这是自己的项目，请让用户执行 /meow-trust 恢复。'
      if (sid === null || !existsSync(memoryDbPath(ws, resolved.projectDir))) return null
      return getDb(ws, resolved.projectDir).getMemoryScope(sid).inject ? '此窗口已停止读入记忆（记忆参与开关）：注入与检索均已关闭。' : null
    },
    refuseWrite: (ws, sid) => {
      if (workspaceDisabled(ws)) return '记忆对该工作区已停用（disabledWorkspaces 名单）：写入被拒绝。'
      if (isUntrustedMemoryWorkspace(ws)) return '此工作区自带未信任的外部记忆库（.dsh-meow 非本机创建，#64）：写入被拒绝。确认这是自己的项目，请让用户执行 /meow-trust 恢复。'
      if (sid === null || !existsSync(memoryDbPath(ws, resolved.projectDir))) return null
      if (isPluginTurn.get(sid) === true) return null // 整理轮豁免：整理轮写入跟随整理档（#38 联动）
      return getDb(ws, resolved.projectDir).getMemoryScope(sid).write ? '此窗口已停止写入记忆（记忆参与开关）。' : null
    },
```

</details>

**依据 4 · 源码核查**：[src/index.ts:1480-1503](https://github.com/Phant0Meow/dsh-meow-memory/blob/db18b7cbfcf5c11fd6c01bf2fb8d2880e0d5416a/src/index.ts#L1480-L1503)

两类失败的退出和重试条件不同。

<details>
<summary>查看原文（24行）</summary>

```text
          const errCode = String((event.data as { reason?: { error?: { code?: unknown } } })?.reason?.error?.code ?? '')
          const errMsg = String((event.data as { reason?: { error?: { message?: unknown } } })?.reason?.error?.message ?? '')
          const cwFail = isContextWindowError(errCode, errMsg)
          if (errCode === 'TRANSPORT' || (!cwFail && /transport|network|connection|ECONN/i.test(errMsg))) {
            // TRANSPORT/网络类（#106）：瞬态——释放租约不计数，下个 sweep 自动重试
            try {
              getDb(cwd, resolved.projectDir).releaseDream(sid)
              appendFileSync(join(cwd, resolved.projectDir, 'dream-debug.log'), `[${new Date().toISOString()}] dream transport-fail sid=${shortSessionId(sid)} -> released (not counted, #106)\n`)
            } catch { /* 释放失败不阻塞 */ }
            broadcast.broadcast(sid, 'active')
          } else if (cwFail) {
            // #118：context-window/egress-fuse = 持续性环境失败（重试必然复现）。
            // #110 曾定「释放不计数」，#118 实测那是无限重试循环 + 会话卡死在 delegate
            // 模型上——改为计入封存预算（DREAM_MAX_ATTEMPTS 次止损封存），并立即还原
            // 主模型（不还原则普通轮全部 413，「原地卡死」）。
            const restored = restoreMainModelFor(sid)
            const outcome = handleMemoryTurnFailure(getDb(cwd, resolved.projectDir), sid, cwd, resolved.projectDir)
            try {
              appendFileSync(join(cwd, resolved.projectDir, 'dream-debug.log'), `[${new Date().toISOString()}] dream context-window-fail sid=${shortSessionId(sid)} restored=${restored} outcome=${outcome} (#118)\n`)
            } catch { /* 日志失败不阻塞 */ }
            broadcast.broadcast(sid, 'active')
          } else {
            const outcome = handleMemoryTurnFailure(getDb(cwd, resolved.projectDir), sid, cwd, resolved.projectDir)
            if (outcome !== 'none') broadcast.broadcast(sid, 'active') // 摘掉 dreaming 呼吸灯（重试/封存状态由后续 sweep 表达）
```

</details>

**依据 5 · 源码核查**：[src/index.ts:2280-2295](https://github.com/Phant0Meow/dsh-meow-memory/blob/db18b7cbfcf5c11fd6c01bf2fb8d2880e0d5416a/src/index.ts#L2280-L2295)

退出时注册解绑与后台资源清理来自不同钩子。

<details>
<summary>查看原文（16行）</summary>

```text
  ctx.effect(() => drainLifecycleDisposers)
  ctx.on('dispose', () => {
    drainLifecycleDisposers()
    clearTimeout(routeTimer)
    clearTimeout(commandTimer)
    stopDream()
    disposeDreamHeartbeats() // 热重载不残留 dream 租约心跳定时器
    pluginTurnSteps.clear() // #120：热重载不残留整理轮步数计数/熔断闩（新实例重新计数）
    pluginTurnCapAbort.clear()
    broadcast.dispose()
    try {
      closeAllDbs()
    } catch {
      /* 关库失败不阻塞清理链 */
    }
  })
```

</details>

#### 缺口

- 尚未验证来源说明的增益
  **影响**：不可将设计假设计入采用分
  **进一步探讨**：进行盲标注对照，记录误注识别率与额外审阅时间

[返回分类](../../views/categories/RESEARCH-KNOWLEDGE.md) · [返回首页](../../../README.md)
