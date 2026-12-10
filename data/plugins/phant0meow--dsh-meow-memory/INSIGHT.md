# Meow Memory

[返回分类](../../views/categories/RESEARCH-KNOWLEDGE.md) · [返回首页](../../../README.md)

源码版本：[1c49db2](https://github.com/Phant0Meow/dsh-meow-memory/tree/1c49db2bb397ec8e1576a9fdd37b0cacc3e6f37d)

<!-- BEGIN META -->
[![GitHub ★ 419](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=419&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/Phant0Meow/dsh-meow-memory) [![npm 30d 30,881](https://img.shields.io/static/v1?label=npm+30d&message=30%2C881&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/meow-memory) [![最新发布 2026-11-24](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-24&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/meow-memory)
<!-- END META -->

> **功能**：为 DSH 工作区保存跨会话记忆，按项目和关键词提取，并可控制压缩后的快照重注入。

> **亮点**：[Q01](#research-q01) 和 [Q03](#research-q03) 显示记忆提取可减少重复手工查找，新增重注入开关允许在高频压缩中选择是否重新带入长记忆，后台整理也缩减退役条目。

> **主要限制**：[Q03](#research-q03) 显示重注入开关只阻止新增待办。已置位的快照和普通命中仍可能发生，关闭后压缩过头可能缺失关键事实。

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

> **用途**：反复续接同一工作区项目，希望主动保存事实与决策，并在新会话或长会话恢复时找回依据。

手工维护项目交接笔记，每次续接主动粘贴并校对原文。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

**能力**

#### 可用能力

| 能力 | 用途 | 边界 |
| --- | --- | --- |
| 工作区记忆 | 保存、按项目查询与写入 | 信任和读写状态独立 |
| 注入 | 首轮、普通命中或压缩恢复 | 关闭新待办仍可能普通命中 |
| 整理 | 按状态分组筛选并操作 | 保留 activity/seen/written 约束，模型需实测 |

**流程与依赖**

#### 启动与依赖

| 条件 | 作用 | 缺失时 |
| --- | --- | --- |
| DSH 宿主、记忆工具与会话钩子 | 记忆落库和快照 | 检查宿主兼容 |
| 可信工作区可写 SQLite | 材料隔离与持久化 | 落库或读入跳过 |
| 压缩事件语义和真实用户消息 | 触发可选重注入 | 不生成或消费待办 |
| 可用整理模型 | 后台复核与恢复 | 错误可能导致延期或封存 |

#### 启动步骤

| 步骤 | 动作 | 验收 |
| --- | --- | --- |
| 准备 | 在非敏感项目备份样本库 | 记忆能逐项对照原文 |
| 测注入 | 对照压缩前、开关关闭后和下一请求 | 区分快照、普通命中与遗漏 |
| 测整理 | 比对活动和归档输入并看实际模型 | 分组与路由可核对 |

**效果与成本**

#### 成本

| 阶段 | 资源 | 人工与未知 |
| --- | --- | --- |
| 初设 | 工作区、SQLite 与初始样本 | 信任与样本整理 |
| 持续 | 词频查询、快照与整理模型输入 | 抽查误召和复核正确信息 |
| 退出 | 保留备份及显式项目笔记 | 按范围停用，核查待办和整理 |

#### 效果

| 结果 | 源码依据 | 未知 |
| --- | --- | --- |
| 跨会话提取 | 首轮快照、当前项目命中 | 真实相关性 |
| 减少不必要的重复快照 | 可关闭新压缩待办 | 对实际 token 和漏召的影响 |
| 整理缩减 | active 状态过滤 | 端到端耗时、上下文和内容正确性 |

> **思考**：[Q03](#research-q03) 显示重注入开关只阻止新增待办。已置位的快照和普通命中仍可能发生，关闭后压缩过头可能缺失关键事实。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01) 和 [Q03](#research-q03) 显示记忆提取可减少重复手工查找，新增重注入开关允许在高频压缩中选择是否重新带入长记忆，后台整理也缩减退役条目。

[Q02](#research-q02) 的写入提示与实际 schema 各自独立，[Q03](#research-q03) 的压缩武装与后续消费分开，整理通过候选状态控制常规输入。

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q03](#research-q03) 显示重注入开关只阻止新增待办。已置位的快照和普通命中仍可能发生，关闭后压缩过头可能缺失关键事实。

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q04](#research-q04) 维持小范围试用建议。先对照非敏感项目的旧版、新版和显式笔记，再以真实压缩器测开关与模型恢复。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定源码从 0.33.4 更新至 0.33.6。本轮核清压缩待办门控、active 整理范围与工具提示，普通关键词门槛、写入与模型恢复结论保留。未实测相关性、费用与当前宿主。

- 已检查：作者 README、包清单、源码路径 cordis.patch.yml、package.json、src/inject.ts、src/bm25.ts、src/index.ts、src/tools.ts、src/db.ts、src/prompts/zh/tools.md、src/dream.ts、CHANGELOG.md、test.mjs 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：对照最后成功源码 db18b7cbfcf5c11fd6c01bf2fb8d2880e0d5416a。未运行插件及作者测试，未实际访问用户数据库、第三方压缩器、模型或供应商。
- 下一步：用同一非敏感数据库测试开关先后、压缩结果和整理输入，观察实际请求内容、模型、费用及错误后果。

**分析版本**

- **仓库**：[Phant0Meow/dsh-meow-memory](https://github.com/Phant0Meow/dsh-meow-memory)
- **版本号**：0.33.6（[固定提交 1c49db2](https://github.com/Phant0Meow/dsh-meow-memory/tree/1c49db2bb397ec8e1576a9fdd37b0cacc3e6f37d)）
- **版本日期**：2026-12-05（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q04](#research-q04) 提出让注入来源呈现命中规则和是否为压缩恢复，整理前后分别记录实际模型，然后验证能否减少误注和错误信任。

用同一非敏感数据库测试开关先后、压缩结果和整理输入，观察实际请求内容、模型、费用及错误后果。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .cjs | source | 1 | 42 | 39 | 3 | — |
| .mjs | source | 14 | 4070 | 3298 | 549 | — |
| .md | source | 47 | 3979 | — | — | 70445 |
| .ts | source | 34 | 13525 | 9543 | 3377 | — |
| .mjs | test | 18 | 4225 | 3634 | 425 | — |

</details>

**活跃度**

[![Issue 未关闭 6](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=6&color=737b86&logo=github)](https://github.com/Phant0Meow/dsh-meow-memory/issues?q=is%3Aissue+is%3Aopen)

暂未获取：近30天新建、近30天关闭。

统计日期：2026-12-10。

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

从 0.33.4 到 0.33.6，固定版本直接比对确认普通关键词评分与注入核心文件未变，保留此前减少碰撞与漏召的结论。新增重注入开关改变的是压缩成功时是否置位。压缩 summary/start 仍释放已见记录，因此关闭开关后，普通命中仍可能选中此前已见的相关条目，不能把开关当成停止一切记忆注入。

#### 证据与依据

**依据 1 · 源码核查**：[src/inject.ts:564-600](https://github.com/Phant0Meow/dsh-meow-memory/blob/1c49db2bb397ec8e1576a9fdd37b0cacc3e6f37d/src/inject.ts#L564-L600)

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

**依据 2 · 源码核查**：[src/bm25.ts:139-147](https://github.com/Phant0Meow/dsh-meow-memory/blob/1c49db2bb397ec8e1576a9fdd37b0cacc3e6f37d/src/bm25.ts#L139-L147)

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

**依据 3 · 源码核查**：[src/bm25.ts:409-443](https://github.com/Phant0Meow/dsh-meow-memory/blob/1c49db2bb397ec8e1576a9fdd37b0cacc3e6f37d/src/bm25.ts#L409-L443)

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

**依据 4 · 源码核查**：[src/index.ts:1772-1795](https://github.com/Phant0Meow/dsh-meow-memory/blob/1c49db2bb397ec8e1576a9fdd37b0cacc3e6f37d/src/index.ts#L1772-L1795)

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

**依据 5 · 源码核查**：[src/index.ts:1408-1430](https://github.com/Phant0Meow/dsh-meow-memory/blob/1c49db2bb397ec8e1576a9fdd37b0cacc3e6f37d/src/index.ts#L1408-L1430)

已见记录和重注入标记是两个机制。

<details>
<summary>查看原文（23行）</summary>

```text
    // 压缩信号：会话历史被压缩（内容已不在上下文）→ 释放本会话已见记录，
    // 允许之前注入/检索过的记忆被再次命中提取。
    if (t === 'compaction/summary' || t === 'compaction/start') {
      if (typeof sid === 'string' && typeof cwd === 'string') {
        releaseSeen(cwd, sid, resolved.projectDir)
        ctx.logger.info(`meow-memory: compaction signal, released seen memory for session ${shortSessionId(sid)}`)
      }
      return
    }
    // 压缩成功落地（compaction/end 无 error = 表层已替换，v0.21.0）：置重注入待办——
    // 下一个含真实用户消息的 pre-step 重新注入「长期记忆快照 + 本会话查阅过的项目全景」。
    // /compact 手动压缩与 token 压力自动压缩走同一生命周期，都覆盖。
    // 带 error 的 end = 压缩失败、表层未变（原上下文还在），不打标记。
    if (t === 'compaction/end') {
      const err = (event.data as { error?: unknown } | undefined)?.error
      // #127：reinject 开关（默认开，热生效）——关闭后压缩不再武装重注入，第三方高频
      // 压缩插件的止损旋钮。上方 compaction/summary|start 分支的 releaseSeen（检索再
      // 命中机制，本身不注 token）不受此开关影响。
      if (resolved.reinject && (err === undefined || err === null || err === '') && typeof sid === 'string' && typeof cwd === 'string') {
        markReinjectPending(cwd, sid, resolved.projectDir)
        ctx.logger.info(`meow-memory: compaction finished, memory re-injection armed for session ${shortSessionId(sid)}`)
      }
      return
```

</details>

#### 缺口

- 没有同项目带相关度标注的对照结果
  **影响**：目前无法断言误召率降低多少或不会伤害召回
  **进一步探讨**：固定新旧版本及记忆样本，标注短词、共享片段、标识符及同义改写案例
- 未运行 0.33.6 或做受控宿主对照
  **影响**：固定源码可定位分支，但实际压缩事件与模型输入、用户节约或误召未知
  **进一步探讨**：使用非敏感对照样本核查本题的实况与读取回执

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 写入高频词提示会怎样改变实际写入和排查成本？

**研究主题**：工程质量与复用、效果与总成本、缺陷与关键质疑

#### 完整回答

写入时从同一工作区数据库统计四层活动条目总数。达到 50 条才作词频提示，达到 3% 的关键词最多选最高 3 个，查询失败继续写入。查询用带引号模式匹配存储关键词 JSON，可以避开常见子字符串差异，但参数作为 SQL LIKE 的匹配模式，不能将所有特殊字符视作字面全词匹配。统计范围覆盖活动数据库四层，普通注入还会按当前项目裁剪，因此提示只能帮助发现可能太泛的词。

该提示先计算、后进入写入，并随写入结果附带；没有替用户拒绝或自动改写关键词。正常写入先找同层活动相似条目，合并更新仅限活动记录，归档项需要显式恢复。它把检查时机提前到写入，有可能减少反复手调停用词的工作，但用户仍须看回执、修正关键词并复测，写入涉及多组计数请求且真实延迟未测。相比手工标签，优势在能及时看到库内频次，代价是需要理解提示与实际注入范围不同。

写入前会先归一关键词。缺省、空字符串或空数组触发根据正文抽取，抽取仍为空才拒绝；传入非空但解析完无关键词维持错误提醒。自动关键词会进入同一词频提醒与持久记录，不能因写入成功断言它比手写更具体。同前缀条目在 memory_read 返回候选级别、完整 ID 和标题而省略正文，不标记为使用过的记忆；相似查询直接拒绝碰撞，写入工具在修改之前拒绝并提示完整 ID。这修复了读首条的歧义，仍需要用户或模型识别目标，且歧义列表会展示标题或错误中的内容片段。

0.33.5 将三语写入提示的 keywords 与必填条件对齐。中文版 memory_remember 建议模型使用合法 JSON 数组，省略会自动提取；tools.ts 未改，schema 兼容数组和字符串，词频提示、短 ID 守卫及持久路径继续适用。模型生成的裸列表仍会在宿主 JSON 解析失败，不能视为修好了整批工具调用。memory_update 参数仍记录支持逗号分隔字符串。

#### 证据与依据

**依据 1 · 源码核查**：[src/tools.ts:434-467](https://github.com/Phant0Meow/dsh-meow-memory/blob/1c49db2bb397ec8e1576a9fdd37b0cacc3e6f37d/src/tools.ts#L434-L467)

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

**依据 2 · 源码核查**：[src/db.ts:449-466](https://github.com/Phant0Meow/dsh-meow-memory/blob/1c49db2bb397ec8e1576a9fdd37b0cacc3e6f37d/src/db.ts#L449-L466)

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

**依据 3 · 源码核查**：[src/tools.ts:485-519](https://github.com/Phant0Meow/dsh-meow-memory/blob/1c49db2bb397ec8e1576a9fdd37b0cacc3e6f37d/src/tools.ts#L485-L519)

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

**依据 4 · 源码核查**：[src/tools.ts:395-419](https://github.com/Phant0Meow/dsh-meow-memory/blob/1c49db2bb397ec8e1576a9fdd37b0cacc3e6f37d/src/tools.ts#L395-L419)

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

**依据 5 · 源码核查**：[src/tools.ts:775-785](https://github.com/Phant0Meow/dsh-meow-memory/blob/1c49db2bb397ec8e1576a9fdd37b0cacc3e6f37d/src/tools.ts#L775-L785)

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

**依据 6 · 源码核查**：[src/tools.ts:895-917](https://github.com/Phant0Meow/dsh-meow-memory/blob/1c49db2bb397ec8e1576a9fdd37b0cacc3e6f37d/src/tools.ts#L895-L917)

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

**依据 7 · 源码核查**：[src/tools.ts:976-997](https://github.com/Phant0Meow/dsh-meow-memory/blob/1c49db2bb397ec8e1576a9fdd37b0cacc3e6f37d/src/tools.ts#L976-L997)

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

**依据 8 · 源码核查**：[src/prompts/zh/tools.md:6-15](https://github.com/Phant0Meow/dsh-meow-memory/blob/1c49db2bb397ec8e1576a9fdd37b0cacc3e6f37d/src/prompts/zh/tools.md#L6-L15)

记忆写入提示说明关键词可省略并建议数组。

<details>
<summary>查看原文（10行）</summary>

```text
- memory_remember.description: 把一条值得跨会话记住的信息写入当前工作区的记忆库（SQLite，按 level 分表）。 必填参数：content（内容）/ project（归属："全局"或项目名，多项目用英文逗号分隔）/ importance（重要性评估）。缺失会报错并提示重填。 keywords 可省略（省略时自动提取；提供时必须是 JSON 数组，例如 "keywords": ["登录", "鉴权"]，绝不要写成逗号串或裸列表）。 level 分类：soul=AI 自身（少用）；user=用户基本信息与基础偏好； project=项目（项目名如 femo/meow-memory/meow-eyes/dsh）； rules=设计原则/行为准则（全局准则 project 填"全局"且 importance≥2 会全量注入到首轮；  项目特定准则填 project 参数，随 memory_project 注入；其余走检索）； fact=细碎原子事实（一句话直陈 ≤60 字）；lesson=你学到的经验（被纠正的一定记这里）； topic=话题（建议 goal 目标句，用 keywords 检索）。 铁律：用户介绍项目设计思路/框架/决策理由时，content 必须保留用户原话措辞，不要转述总结。 与已有条目高度重复会自动合并（更新而非新增）。调用成功后工具会返回确认，无需重复调用本工具。
- memory_remember.param.content: 要记住的内容；fact/lesson 一句话 ≤60 字；topic ≤300 字；涉及用户原话必须保留措辞。
- memory_remember.param.level: 记忆层级，默认 fact。
- memory_remember.param.project: 必填。项目名（level=project 时必须是具体项目名）；全局适用的信息填"全局"；同时适用于多个项目时用英文逗号分隔，如"dsh,femo"。
- memory_remember.param.subcategory: project 子类：overview=目标概述/structure=项目结构/decisions=技术决策/quotes=用户原话/ops=部署与数据/todo=进行中。
- memory_remember.param.goal: 话题目标句（level=topic 建议填，如"让 femGen 集成可用"）。
- memory_remember.param.importance: 重要性（数字即可，不设上限；软引导 1-4：4=致命红线/健康安全，3=用户强调/全局适用，2=用户决策抽象总结，1=琐碎）。
- memory_remember.param.corrected: 是否为用户纠正的内容（level=lesson 时）。
- memory_remember.param.keywords: 手动指定关键词（反思/dream 轮要求提取 8-13 个内容词；不传则自动 bigram 提取）。必须是 JSON 数组（例如 "keywords": ["登录", "鉴权"]）；绝不要写成逗号串或裸列表。
- memory_remember.out.keywords: 实际存储的关键词（自动提取；合并后为最新值）。
```

</details>

**依据 9 · 源码核查**：[src/prompts/zh/tools.md:54-60](https://github.com/Phant0Meow/dsh-meow-memory/blob/1c49db2bb397ec8e1576a9fdd37b0cacc3e6f37d/src/prompts/zh/tools.md#L54-L60)

更新参数保留兼容输入说明。

```text
- memory_update.param.status: 新状态。
- memory_update.param.importance: 新重要性（数字即可，不设上限；软引导 1-4：4=致命红线/健康安全，3=用户强调/全局适用，2=用户决策抽象总结，1=琐碎）。
- memory_update.param.goal: 新目标句（topic）。
- memory_update.param.project: 新项目名（project/fact/lesson/rules/topic）；全局信息填"全局"；多个项目用英文逗号分隔；传空字符串 = 清空归属（未标记）。
- memory_update.param.keywords: 手动指定关键词（发现不准时主动修正/补充；不传或空数组 = 不更新关键词）。JSON 数组或逗号分隔字符串均可。

### memory_project
```

**依据 10 · 源码核查**：[src/tools.ts:348-370](https://github.com/Phant0Meow/dsh-meow-memory/blob/1c49db2bb397ec8e1576a9fdd37b0cacc3e6f37d/src/tools.ts#L348-L370)

schema 实际允许数组与字符串。

<details>
<summary>查看原文（23行）</summary>

```text
        goal: { type: 'string', description: T('memory_remember.param.goal') },
        importance: { type: 'integer', default: 1, description: T('memory_remember.param.importance') },
        corrected: { type: 'boolean', default: false, description: T('memory_remember.param.corrected') },
        // #124：keywords 不再 required（缺失时 execute 自动 bigram 提取），且类型放宽
        // anyOf [array, string]——deepseek-v4.1-flash 实测 9 次调用 0 次写出合法数组
        //（5 次裸逗号列表/4 次逗号串），逗号串形态 normalizeKeywords 本就支持，schema
        // 却只允许数组（实现宽容、schema 严格），参数在宿主 JSON.parse/校验阶段就判死。
        // 注：裸逗号列表（非法 JSON）死在宿主解析层，schema 修不到——本放宽对它是
        // 间接引导（string 合法 → 模型更可能写出带引号的合法形态）。
        keywords: {
          anyOf: [
            { type: 'array', items: { type: 'string' } },
            { type: 'string' },
          ],
          description: T('memory_remember.param.keywords'),
        },
      },
    },
    output: {
      schema: {
        type: 'object',
        additionalProperties: false,
        required: ['ok'],
```

</details>

#### 缺口

- 没有大项目真实写入请求耗时或提示治理结果
  **影响**：不能证明提示减少维护工时
  **进一步探讨**：隔离库分别设置低于与高于 50 条，统计触发前后写入耗时并人工检查建议适用率
- 未运行 0.33.6 或做受控宿主对照
  **影响**：固定源码可定位分支，但实际压缩事件与模型输入、用户节约或误召未知
  **进一步探讨**：使用非敏感对照样本核查本题的实况与读取回执

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 压缩后的记忆恢复与整理后的选模，依赖哪些宿主能力和状态？

**研究主题**：依赖、兼容与流程、功能与机制、缺陷与关键质疑

#### 完整回答

工作区或会话读入关闭时直接跳过快照、命中和重注入。压缩后的会话若有重注入待办，插件读取数据库和此前查阅的项目，清待办，按结果在最新用户消息之前补回快照；无内容也消耗待办。工具读写各自受工作区停用和外部库信任检查，普通写入关闭在整理轮有豁免，因此隐私验证要同时检查整理参与状态。

整理选模仍有两代路径。新宿主用 model.select 在请求准备前选择，旧宿主靠请求配置返回改写；子代理放行。较 0.32.7，当前在 turn-stopping 就尝试恢复主模型，先登记活代理，再以当前 provider/model 仍等于所覆盖的 delegate 路由为判据，成功恢复后清除记录。当前已偏离 delegate 或 select 抛错时保留配对，由下一普通请求的能力分支兜底并再检查用户显式选择；会话被切到其他模型不覆盖。旧宿主仍靠请求级恢复，缺活代理、进程重启或本地配对不存在时不能据此保证恢复。

若首步返回 context-window/egress 失败，session/event 的 turn/end error 在整理轮或本轮没有消息且有数据库时按结构化错误码或文本归类，尝试通过活代理立刻恢复原模型，再走租约失败计数。turn-stopping 的错误分支也会处理这类失败；租约已释放后另一条路径返回 none，意在对同一失败只计一次。普通传输或网络失败则释放租约等下一轮扫描，未计在这次会封存的持续错误预算中；三次持续失败会封存。另有前置步数保护，整理轮第 31 步向当前请求插入只在该请求生效的收尾提示，第 37 步前拒绝调用宿主 next，释放或封存依失败结算。成功、显式中止与未完成恢复在数据库执行不同的结算，但记录的封存数和可选备份日志不能证明内容准确或已完成持久备份。

新版热停用把工具、路由和命令的注销同时接到 fiber effect 解卷和 dispose 事件，相关注销失败吞掉以便继续处理其它对象。计时器、心跳、整理计数和数据库关闭另在 dispose 回调中，因此只能确认这两条清理路径分别存在，不能将仅 fiber 解卷等同于全部后台状态都停止。

0.33.6 新增默认开的 reinject，并纳入热读取。成功 compaction/end 时才按开关武装待办；后续真正消费待办只检查已存标记和通用读开关，没有重新查 reinject。因此关闭前已武装的待办可以继续执行一次；失败结束不武装；首轮与普通命中原逻辑仍适用。0.33.5 整理候选新筛 active，仍限制来源会话、已见和已写，rules 的时间窗保留。归档与 stale 不再通过该候选构建重读，也可能令这次候选关联的项目总结减少；正常启动快照和缺快照重算仍有差别。模型还原和预算没有发现新版变更。设置页已覆盖徽标的空字段处理为 UI 差异，不可据此证明运行路由发生变化。

#### 证据与依据

**依据 1 · 源码核查**：[src/index.ts:1300-1336](https://github.com/Phant0Meow/dsh-meow-memory/blob/1c49db2bb397ec8e1576a9fdd37b0cacc3e6f37d/src/index.ts#L1300-L1336)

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

**依据 2 · 源码核查**：[src/index.ts:1666-1689](https://github.com/Phant0Meow/dsh-meow-memory/blob/1c49db2bb397ec8e1576a9fdd37b0cacc3e6f37d/src/index.ts#L1666-L1689)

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

**依据 3 · 源码核查**：[src/index.ts:2020-2067](https://github.com/Phant0Meow/dsh-meow-memory/blob/1c49db2bb397ec8e1576a9fdd37b0cacc3e6f37d/src/index.ts#L2020-L2067)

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

**依据 4 · 源码核查**：[src/index.ts:2068-2094](https://github.com/Phant0Meow/dsh-meow-memory/blob/1c49db2bb397ec8e1576a9fdd37b0cacc3e6f37d/src/index.ts#L2068-L2094)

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

**依据 5 · 源码核查**：[src/dream.ts:487-514](https://github.com/Phant0Meow/dsh-meow-memory/blob/1c49db2bb397ec8e1576a9fdd37b0cacc3e6f37d/src/dream.ts#L487-L514)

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

**依据 6 · 源码核查**：[src/dream.ts:648-664](https://github.com/Phant0Meow/dsh-meow-memory/blob/1c49db2bb397ec8e1576a9fdd37b0cacc3e6f37d/src/dream.ts#L648-L664)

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

**依据 7 · 源码核查**：[src/index.ts:1398-1399](https://github.com/Phant0Meow/dsh-meow-memory/blob/1c49db2bb397ec8e1576a9fdd37b0cacc3e6f37d/src/index.ts#L1398-L1399)

整理预算为 30 步与 6 步宽限。

```text
  const PLUGIN_TURN_STEP_CAP = 30
  const PLUGIN_TURN_STEP_CAP_GRACE = 6
```

**依据 8 · 源码核查**：[src/index.ts:1483-1516](https://github.com/Phant0Meow/dsh-meow-memory/blob/1c49db2bb397ec8e1576a9fdd37b0cacc3e6f37d/src/index.ts#L1483-L1516)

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

**依据 9 · 源码核查**：[src/index.ts:1565-1610](https://github.com/Phant0Meow/dsh-meow-memory/blob/1c49db2bb397ec8e1576a9fdd37b0cacc3e6f37d/src/index.ts#L1565-L1610)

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

**依据 10 · 源码核查**：[src/index.ts:1827-1851](https://github.com/Phant0Meow/dsh-meow-memory/blob/1c49db2bb397ec8e1576a9fdd37b0cacc3e6f37d/src/index.ts#L1827-L1851)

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

**依据 11 · 源码核查**：[src/index.ts:1869-1881](https://github.com/Phant0Meow/dsh-meow-memory/blob/1c49db2bb397ec8e1576a9fdd37b0cacc3e6f37d/src/index.ts#L1869-L1881)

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

**依据 12 · 源码核查**：[src/index.ts:1979-1997](https://github.com/Phant0Meow/dsh-meow-memory/blob/1c49db2bb397ec8e1576a9fdd37b0cacc3e6f37d/src/index.ts#L1979-L1997)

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

**依据 13 · 源码核查**：[src/dream.ts:682-696](https://github.com/Phant0Meow/dsh-meow-memory/blob/1c49db2bb397ec8e1576a9fdd37b0cacc3e6f37d/src/dream.ts#L682-L696)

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

**依据 14 · 源码核查**：[src/index.ts:2275-2307](https://github.com/Phant0Meow/dsh-meow-memory/blob/1c49db2bb397ec8e1576a9fdd37b0cacc3e6f37d/src/index.ts#L2275-L2307)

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

**依据 15 · 源码核查**：[src/index.ts:785-789](https://github.com/Phant0Meow/dsh-meow-memory/blob/1c49db2bb397ec8e1576a9fdd37b0cacc3e6f37d/src/index.ts#L785-L789)

列入热配置字段。

```text
// 注册期消费的字段（projectDir/homeDir/enabled/delegate.modelSpec + setPromptLang 的
// 启动调用）保持冻结：热改需要 dispose+重入，设置页按「需重载」语义对待（#26 同口径）。

const LIVE_CONFIG_KEYS = ['hitTopK', 'hitStopwords', 'titleMax', 'reflect', 'reinject', 'reflectTurns', 'autoMigrate', 'promptLang', 'disabledWorkspaces'] as const
const LIVE_DREAM_KEYS = ['enabled', 'idleMinutes', 'suppressWindows', 'suppressLeadMinutes', 'checkMinutes', 'timeZone', 'rulesReviewDays'] as const
```

**依据 16 · 源码核查**：[src/index.ts:1421-1430](https://github.com/Phant0Meow/dsh-meow-memory/blob/1c49db2bb397ec8e1576a9fdd37b0cacc3e6f37d/src/index.ts#L1421-L1430)

只拦新增待办。

<details>
<summary>查看原文（10行）</summary>

```text
    if (t === 'compaction/end') {
      const err = (event.data as { error?: unknown } | undefined)?.error
      // #127：reinject 开关（默认开，热生效）——关闭后压缩不再武装重注入，第三方高频
      // 压缩插件的止损旋钮。上方 compaction/summary|start 分支的 releaseSeen（检索再
      // 命中机制，本身不注 token）不受此开关影响。
      if (resolved.reinject && (err === undefined || err === null || err === '') && typeof sid === 'string' && typeof cwd === 'string') {
        markReinjectPending(cwd, sid, resolved.projectDir)
        ctx.logger.info(`meow-memory: compaction finished, memory re-injection armed for session ${shortSessionId(sid)}`)
      }
      return
```

</details>

**依据 17 · 源码核查**：[src/index.ts:1668-1689](https://github.com/Phant0Meow/dsh-meow-memory/blob/1c49db2bb397ec8e1576a9fdd37b0cacc3e6f37d/src/index.ts#L1668-L1689)

消费已经存在的标记，不读 reinject。

<details>
<summary>查看原文（22行）</summary>

```text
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

**依据 18 · 源码核查**：[src/dream.ts:122-159](https://github.com/Phant0Meow/dsh-meow-memory/blob/1c49db2bb397ec8e1576a9fdd37b0cacc3e6f37d/src/dream.ts#L122-L159)

整理的状态过滤、规则窗口及项目集合。

<details>
<summary>查看原文（38行）</summary>

```text
export function collectDreamRounds(
  db: ReturnType<typeof getDb>,
  sessionId: string,
  workspace: string,
  dir = '.dsh-meow',
  rulesReviewDays: number = DEFAULT_RULES_REVIEW_DAYS,
): DreamRound[] {
  // 清单范围 = 本窗口建立（source_session）∪ 注入/检索/查阅（seen）∪ 写过（written，
  // v0.23.0——经 memory_project 全景看到条目后 update 它，不落任何旧痕迹（全景刻意不标记），
  // written 补上这个漏记口子：凡本窗口写工具落库过的条目必进复查清单）。
  const seen = new Set([...readSeen(workspace, sessionId, dir), ...readWritten(workspace, sessionId, dir)])
  const atomic: MemoryRow[] = []
  const topic: MemoryRow[] = []
  for (const level of ['project', 'fact', 'lesson', 'rules', 'soul', 'user'] as const) {
    // #134：只取 active——archived/stale 是已作废/已完结的条目，prompt 无「复活归档」
    // 流程（归档只在产生新条目时产生），重读全文只会白烧 dream 输入 token（报告实测
    // 长期库 79.7 万字/轮，一半是死条目）。清单范围（source_session ∪ seen ∪ written）
    // 与 rulesReviewDays 过滤不变。
    for (const r of db.list(level, { status: 'active' })) {
      if (!(r.source_session === sessionId || seen.has(r.id))) continue
      if (level === 'rules' && rulesReviewDays > 0 && Date.now() - r.updated_at > rulesReviewDays * 86_400_000) continue
      atomic.push(r)
    }
  }
  for (const r of db.list('topic', { status: 'active' })) {
    if (r.source_session === sessionId || seen.has(r.id)) topic.push(r)
  }
  const rounds: DreamRound[] = []
  if (atomic.length > 0) rounds.push({ kind: 'atomic', groups: groupByProject(atomic) })
  rounds.push({ kind: 'topic', groups: groupByProject(topic) }) // topic 轮默认触发（空轮也让 AI 回顾建新 topic）
  // 第 3 轮=项目总结：项目集合=候选条目 project 并集（projectList 自动排除 全局/未标记）。
  // #134 后清单只含 active：正常路径轮次计划在 start 时快照（#69），前序轮归档不会让
  // 轮数中途变化；快照缺失的降级重算路径下，前序轮刚归档的条目不再出现在后续清单里
  // ——死条目本就无需复查，可接受。没碰过任何项目就不发这一轮。
  const projects = new Set<string>()
  for (const r of [...atomic, ...topic]) for (const p of projectList(r.project)) projects.add(p)
  if (projects.size > 0) rounds.push({ kind: 'project-summary', groups: [], projects: [...projects].sort() })
  return rounds
```

</details>

**依据 19 · 作者声明**：[CHANGELOG.md:18-26](https://github.com/Phant0Meow/dsh-meow-memory/blob/1c49db2bb397ec8e1576a9fdd37b0cacc3e6f37d/CHANGELOG.md#L18-L26)

维护者说明设置徽标和工具提示的改变。

```text
### 修复：设置页「换用模型的思考档位」徽标恒「已覆盖」、「恢复默认」无反应（#132）

- 根因（报告人源码定位）：delegate.model/effort 出厂默认是 `""`，宿主 resolveConfig 归一化把空串读成 undefined，与默认值字面比较恒不等 → 徽标恒「已覆盖」；「恢复默认」写回 `""` 又被归一化吃掉，死循环。
- 修法：resolved 视图缺字段 = 未设置 = 出厂默认，raw 缺席时按出厂默认参与比较——比报告建议的「undefined 与空串等同」更一般，宿主快照缺任何字段都不再误判覆盖。功能本身（#98 effort 三态）不受影响。

### 修复：工具文案与 schema 矛盾，引导模型写出非法 keywords（#130，压低 #131 形态发生率）

- keywords 移出三语 tools.md / system-guide.md 的「必填」清单（与 #124 后的 schema 对齐：required 只有 content/project/importance），删除逗号串示范，明确「提供时必须是 JSON 数组，绝不要写成逗号串或裸列表」——裸列表死在宿主 JSON.parse 层，任何 schema 都拦不住，文案不能再教模型往沟里写。schema 的 anyOf 宽容保留（逗号串合法形态不判死，normalizeKeywords 照常归一）。
- #131 本体（一条坏参数 → 同批合法调用连坐不执行 → 整轮 MALFORMED_RESPONSE）在宿主 agent-loop 批解析层，非本仓库能修，已转宿主渠道口径回复。
```

#### 缺口

- 没有各宿主的真实选模、短窗口首步故障、热停用重挂和一轮内同时收到两事件的证据
  **影响**：不能确认失败临界点最多计一次、重启后仍使用用户原模型或仅解卷时后台工作已全部退出
  **进一步探讨**：对照两代选模接口，依次做主动选模、网络短断、上下文拒绝、硬上限与禁用启用，捕捉事件、租约、模型路由及工具/路由注册状态
- 未运行 0.33.6 或做受控宿主对照
  **影响**：固定源码可定位分支，但实际压缩事件与模型输入、用户节约或误召未知
  **进一步探讨**：使用非敏感对照样本核查本题的实况与读取回执

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 什么条件下适合试用，如何验证相关性收益而非只观察命中数？

**研究主题**：采用判断、新假设与验证

#### 完整回答

先在隔离配置、非敏感工作区复制少量已核实的样本，保留独立 SQLite 副本。让人工看项目交接笔记作为参照，平行记录新旧两版的首轮和后续提示中实际出现的条目、遗漏事实、误注及人工纠正成本。默认先把整理和代理选模留到单独检验。把工作区信任、会话读入、写入、整理分别检查，切换和导入后读回数据库，避免以注入退出按钮推断停机。若误召依旧频繁、丢掉影响任务的记忆，或进程中断后路由无法确认，应停用相关档并改回人工原件。

后续假设是在来源说明中呈现具体放行规则、词项和主题范围，以及整理前后的实际模型，从而让用户能解释误召并确认下一任务路由。现有快照已附带条目 ID，模型恢复分支只在日志且依进程状态；把两种可核对的证据出具给读者可能改善判断。以同一组项目、同一小套测试提问对照看见提示与否是否减少错误信任，若只增加阅读或提升自信而不减错误则应放弃。

把整理模型恢复放到隔离测试后半段：先在短会话观察一次轮尾恢复，再用长度超过代理模型限制的旧会话模拟持续拒绝，和暂时中断的网络行为对照，分别核对马上恢复主模型、重试预算是否前进以及实际下一请求的路由。因故障被封存的记录应抽查内容，不可凭月亮状态跳过。禁用再启用时至少核工具及路由是否重新出现，以及整理是否还在运行。

保留对非敏感工作区的小样试用。新版新增对照维度，固定项目和同一套压缩器，用成功与失败事件分别测实际快照、普通命中和遗漏事实；另做开后压缩、关再发消息的交叉顺序，确认已有待办是否消费。整理另用同库的活动、归档、完结条目观察是否进入各组，检查项目边界；把输入 token、遗漏、人工纠正和下一轮的真实模型一起记录。不能从报告人的高频压缩样本推断自己的节约。若关闭后遗漏执行依据或整理漏了应保留的信息，恢复默认或用人工交接。

#### 证据与依据

**依据 1 · 源码核查**：[src/index.ts:1782-1794](https://github.com/Phant0Meow/dsh-meow-memory/blob/1c49db2bb397ec8e1576a9fdd37b0cacc3e6f37d/src/index.ts#L1782-L1794)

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

**依据 2 · 源码核查**：[src/index.ts:2048-2059](https://github.com/Phant0Meow/dsh-meow-memory/blob/1c49db2bb397ec8e1576a9fdd37b0cacc3e6f37d/src/index.ts#L2048-L2059)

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

**依据 3 · 源码核查**：[src/index.ts:1302-1316](https://github.com/Phant0Meow/dsh-meow-memory/blob/1c49db2bb397ec8e1576a9fdd37b0cacc3e6f37d/src/index.ts#L1302-L1316)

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

**依据 4 · 源码核查**：[src/index.ts:1492-1515](https://github.com/Phant0Meow/dsh-meow-memory/blob/1c49db2bb397ec8e1576a9fdd37b0cacc3e6f37d/src/index.ts#L1492-L1515)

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

**依据 5 · 源码核查**：[src/index.ts:2292-2307](https://github.com/Phant0Meow/dsh-meow-memory/blob/1c49db2bb397ec8e1576a9fdd37b0cacc3e6f37d/src/index.ts#L2292-L2307)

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

**依据 6 · 源码核查**：[test.mjs:1778-1794](https://github.com/Phant0Meow/dsh-meow-memory/blob/1c49db2bb397ec8e1576a9fdd37b0cacc3e6f37d/test.mjs#L1778-L1794)

已提交测试为关闭后新压缩事件不武装。

<details>
<summary>查看原文（17行）</summary>

```text
await handlers['session/event']({ id: 's-reinj2', header: { cwd: wsReinj } }, { type: 'compaction/end', time: Date.now(), data: { compactionId: 'c2', turn: null, error: 'provider failed' } })
check('compaction/end with error does not arm', isReinjectPending(wsReinj, 's-reinj2', '.dsh-meow') === false)
// #127：reinject 开关（默认开，热生效）——关闭后 compaction/end 不再武装重注入。
// 默认武装已由上方 s-reinj（主 apply，未配置 reinject）覆盖。
{
  const t127 = makeCtx()
  await applyGateOff(t127.ctx, { enabled: true, projectDir: '.dsh-meow', promptLang: 'zh', reinject: false })
  await t127.handlers['session/event']({ id: 's-reinj-off', header: { cwd: wsReinj } }, { type: 'compaction/end', time: Date.now(), data: { compactionId: 'c3', turn: null } })
  check('#127 reinject:false → compaction/end does not arm', isReinjectPending(wsReinj, 's-reinj-off', '.dsh-meow') === false)
}

// ── 写痕迹（v0.23.0）：memory_remember/memory_update 落库记 written；LRU / releaseSeen 保留 ──
const wsWritten = mkdtempSync(join(tmpdir(), 'mm-written-'))
const dbWritten = new MemoryDb(memoryDbPath(wsWritten))
const rememberToolW = tools.find((t) => t.name === 'memory_remember')
const updateToolW = tools.find((t) => t.name === 'memory_update')
const writtenCtx = { agent: { session: { header: { cwd: wsWritten, id: 's-w' } } } }
```

</details>

**依据 7 · 源码核查**：[src/dream.ts:135-159](https://github.com/Phant0Meow/dsh-meow-memory/blob/1c49db2bb397ec8e1576a9fdd37b0cacc3e6f37d/src/dream.ts#L135-L159)

归档和完结从整理候选及关联集合中退出。

<details>
<summary>查看原文（25行）</summary>

```text
  for (const level of ['project', 'fact', 'lesson', 'rules', 'soul', 'user'] as const) {
    // #134：只取 active——archived/stale 是已作废/已完结的条目，prompt 无「复活归档」
    // 流程（归档只在产生新条目时产生），重读全文只会白烧 dream 输入 token（报告实测
    // 长期库 79.7 万字/轮，一半是死条目）。清单范围（source_session ∪ seen ∪ written）
    // 与 rulesReviewDays 过滤不变。
    for (const r of db.list(level, { status: 'active' })) {
      if (!(r.source_session === sessionId || seen.has(r.id))) continue
      if (level === 'rules' && rulesReviewDays > 0 && Date.now() - r.updated_at > rulesReviewDays * 86_400_000) continue
      atomic.push(r)
    }
  }
  for (const r of db.list('topic', { status: 'active' })) {
    if (r.source_session === sessionId || seen.has(r.id)) topic.push(r)
  }
  const rounds: DreamRound[] = []
  if (atomic.length > 0) rounds.push({ kind: 'atomic', groups: groupByProject(atomic) })
  rounds.push({ kind: 'topic', groups: groupByProject(topic) }) // topic 轮默认触发（空轮也让 AI 回顾建新 topic）
  // 第 3 轮=项目总结：项目集合=候选条目 project 并集（projectList 自动排除 全局/未标记）。
  // #134 后清单只含 active：正常路径轮次计划在 start 时快照（#69），前序轮归档不会让
  // 轮数中途变化；快照缺失的降级重算路径下，前序轮刚归档的条目不再出现在后续清单里
  // ——死条目本就无需复查，可接受。没碰过任何项目就不发这一轮。
  const projects = new Set<string>()
  for (const r of [...atomic, ...topic]) for (const p of projectList(r.project)) projects.add(p)
  if (projects.size > 0) rounds.push({ kind: 'project-summary', groups: [], projects: [...projects].sort() })
  return rounds
```

</details>

**依据 8 · 作者声明**：[CHANGELOG.md:3-16](https://github.com/Phant0Meow/dsh-meow-memory/blob/1c49db2bb397ec8e1576a9fdd37b0cacc3e6f37d/CHANGELOG.md#L3-L16)

作者个案与新版变更。

<details>
<summary>查看原文（14行）</summary>

```text
## v0.33.6 (2026-12-05)

### 新增：压缩后重注入开关（#127）

- 设置页新增「压缩后重新注入记忆」（`reinject`，默认开，**热生效**——加进 LIVE_CONFIG_KEYS，改动即时生效无需重启）：关闭后 `compaction/end` 不再武装重注入。面向第三方高频压缩插件用户（#127 实测 31 刀省 7 万 token、重注入倒贴 24.8 万，净亏 17.7 万）：压缩插件若已保留重要信息、压缩后上下文本身仍有信息量，重注入即纯开销，设置页关掉即可；官方压缩（盲压，可能压掉记忆块）用户保持默认开。
- 门控只作用于 `compaction/end` 的 markReinjectPending；上方 `compaction/summary|start` 分支的 releaseSeen（检索再命中机制，本身不注 token）不受此开关影响。
- 三语设置项 hint 均写明代价：关闭后官方大压缩把已注入记忆块压掉的场景也不再补。配置参考（zh/en）同步；回归测试 1 例（关=不武装，默认开=武装由既有用例覆盖）。

## v0.33.5 (2026-12-05)

### 修复：dream 清单不筛 status，归档/完结条目每轮全文重读（#134，#127 后半同源）

- `collectDreamRounds` 两处 `db.list()` 加 `{ status: 'active' }`——归档（archived）/完结（stale）条目是已作废/已完结的死条目，prompt 无「复活归档」流程（归档只在产生新条目时产生），每轮全文重读只烧 dream 输入 token（报告实测长期库一轮 79.7 万字 ≈ 55 万 token，其中 36.8 万字是死条目，且归档越多读得越重）。清单范围（本窗口建立 ∪ seen ∪ written）与 rulesReviewDays 过滤不变。
- 轮次稳定性不受影响：正常路径轮次计划在 dream start 时快照（#69），前序轮归档不会让轮数中途变化；快照缺失的降级重算路径下，前序轮刚归档的条目不再出现在后续清单——死条目本就无需复查。
```

</details>

#### 缺口

- 尚未验证来源说明的增益
  **影响**：不可将设计假设计入采用分
  **进一步探讨**：进行盲标注对照，记录误注识别率与额外审阅时间
- 未运行 0.33.6 或做受控宿主对照
  **影响**：固定源码可定位分支，但实际压缩事件与模型输入、用户节约或误召未知
  **进一步探讨**：使用非敏感对照样本核查本题的实况与读取回执

[返回分类](../../views/categories/RESEARCH-KNOWLEDGE.md) · [返回首页](../../../README.md)
